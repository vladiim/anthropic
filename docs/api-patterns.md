# API Patterns: Caching, Retry, Betas, and Cost Tracking

Extracted from: `services/api/claude.ts`, `services/api/withRetry.ts`, `services/api/promptCacheBreakDetection.ts`, `utils/api.ts`, `constants/betas.ts`, `utils/betas.ts`, `cost-tracker.ts`

---

## Prompt Caching

### Cache Scope Strategy

Two cache scopes:

| Scope | Isolation | Usage |
|-------|-----------|-------|
| `global` | Cross-org, shared by all users | Static system prompt content (1P only) |
| `org` | Per-organization | Dynamic content, default |

The system prompt is split at the `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` marker:
- **Before boundary**: global scope (personality, rules, tool usage -- identical for all users)
- **After boundary**: org scope or no caching (environment, MCP, session state)

### Cache Control Configuration

```typescript
function getCacheControl({ scope, querySource }) {
  return {
    type: 'ephemeral',
    ...(should1hCacheTTL(querySource) && { ttl: '1h' }),
    ...(scope === 'global' && { scope }),
  }
}
```

### TTL Strategy

Three tiers of cache TTL eligibility:

1. **Bedrock 3P**: Opt-in via `ENABLE_PROMPT_CACHING_1H_BEDROCK` env var
2. **First-party eligible** (latched at session start to prevent mid-session flips):
   - Anthropic employees, OR
   - Subscribers not in overage
3. **GrowthBook allowlist**: Pattern matching on query source (e.g., `"repl_main_thread*"`, `"agent:*"`)

The latch is critical -- if eligibility flips mid-session, the TTL change itself busts the cache (~20K tokens per flip).

### Cache Break Detection

A two-phase system detects unintended cache breaks:

**Phase 1 (Pre-call)**: `recordPromptState()` hashes the current state:
- System prompt text
- Per-tool schema hashes (catches 77% of breaks -- tool description changes, not additions)
- Model, fast mode, cache scope, cache TTL
- Beta headers, extra body params

**Phase 2 (Post-call)**: `checkResponseForCacheBreak()` evaluates actual cache performance:

```typescript
// Thresholds
const MIN_CACHE_MISS_TOKENS = 2_000

// No break if: <5% drop OR <2K absolute token drop
if (cacheReadTokens >= prevCacheRead * 0.95 || tokenDrop < MIN_CACHE_MISS_TOKENS) {
  return  // Not a cache break
}
```

**Attribution algorithm** (priority-ordered):
1. Model change
2. System prompt change (+/- char count)
3. Tools changed (added/removed count)
4. Fast mode toggled
5. Global cache strategy changed
6. Cache control changed (scope/TTL flip)
7. Beta headers added/removed
8. Auto mode toggled
9. Effort value changed
10. Extra body params changed

**TTL-based reasoning**:
- Gap >1h + no client changes = "possible 1h TTL expiry"
- Gap >5min + no client changes = "possible 5min TTL expiry"
- Gap <5min + no client changes = "likely server-side"

### Beta Header Latching

Once a beta header is added, it stays for the entire session:

```typescript
// Sticky-on: prevents cache breaks from ephemeral feature toggles
// (AFK_MODE, effort, cache_editing)
```

---

## Retry Strategy

### Configuration Constants

```typescript
const DEFAULT_MAX_RETRIES = 10
const MAX_529_RETRIES = 3
const BASE_DELAY_MS = 500
const SHORT_RETRY_THRESHOLD_MS = 20_000      // 20 sec
const MIN_COOLDOWN_MS = 10 * 60 * 1000       // 10 min
const DEFAULT_FAST_MODE_FALLBACK_HOLD_MS = 30 * 60 * 1000  // 30 min
const PERSISTENT_MAX_BACKOFF_MS = 5 * 60 * 1000   // 5 min
const PERSISTENT_RESET_CAP_MS = 6 * 60 * 60 * 1000  // 6 hours
const HEARTBEAT_INTERVAL_MS = 30_000
```

### Exponential Backoff with Jitter

```typescript
function getRetryDelay(attempt, retryAfterHeader, maxDelayMs = 32000) {
  // Honor Retry-After header if present
  if (retryAfterHeader) {
    const seconds = parseInt(retryAfterHeader, 10)
    if (!isNaN(seconds)) return seconds * 1000
  }

  const baseDelay = Math.min(
    BASE_DELAY_MS * Math.pow(2, attempt - 1),  // 500, 1000, 2000, 4000...
    maxDelayMs,                                  // Capped at 32s
  )
  const jitter = Math.random() * 0.25 * baseDelay
  return baseDelay + jitter
}
```

Progression: 500ms -> 1s -> 2s -> 4s -> 8s -> 16s -> 32s (cap)

### Foreground vs. Background 529 Handling

**Foreground sources** (user is blocking -- retry up to 3 times):
- `repl_main_thread`, `sdk`, `agent:*`, `compact`, `verification_agent`
- Security classifiers: `auto_mode`, `bash_classifier`

**Background sources** (bail immediately -- no retry amplification):
- Telemetry, suggestions, non-critical classifiers

This prevents capacity cascades: when the API is overloaded, background requests don't pile on.

### 529 Fallback Strategy

```typescript
if (is529Error(error)) {
  consecutive529Errors++

  if (consecutive529Errors >= MAX_529_RETRIES) {
    if (options.fallbackModel) {
      throw new FallbackTriggeredError(originalModel, fallbackModel)
    }
    throw new CannotRetryError(REPEATED_529_ERROR_MESSAGE)
  }
}
```

After 3 consecutive 529s: fall back to `fallbackModel` (if configured) or surface the error.

### Fast Mode Cooldown

```typescript
if (wasFastModeActive && (error.status === 429 || is529Error(error))) {
  const retryAfterMs = getRetryAfterMs(error)

  if (retryAfterMs !== null && retryAfterMs < SHORT_RETRY_THRESHOLD_MS) {
    // Short retry-after (<20s): wait and retry WITH fast mode
    // Preserves prompt cache (same model name)
    await sleep(retryAfterMs)
    continue
  }

  // Long retry-after: enter cooldown (switch to standard speed)
  const cooldownMs = Math.max(
    retryAfterMs ?? DEFAULT_FAST_MODE_FALLBACK_HOLD_MS,
    MIN_COOLDOWN_MS,
  )
  triggerFastModeCooldown(Date.now() + cooldownMs)
}
```

### Persistent Retry Mode (Unattended Sessions)

For `CLAUDE_CODE_UNATTENDED_RETRY` (long-running, unattended sessions):

- Retries 429/529 **indefinitely** with higher backoff (5min max)
- Chunks long sleeps into 30-second heartbeat yields for keep-alive
- Respects rate limit reset timestamps from headers
- 6-hour total reset cap

### Max Tokens Overflow Recovery

When context window is exceeded (400 error):

```typescript
// Parse: "input length and max_tokens exceed context limit: 188059 + 20000 > 200000"
const safetyBuffer = 1000
const availableContext = Math.max(0, contextLimit - inputTokens - safetyBuffer)
const adjustedMaxTokens = Math.max(FLOOR_OUTPUT_TOKENS, availableContext)
// FLOOR_OUTPUT_TOKENS = 3000

retryContext.maxTokensOverride = adjustedMaxTokens
continue  // Retry with adjusted tokens
```

### Retryable Error Classification

| Status | Behavior |
|--------|----------|
| 408, 409 | Always retry (timeout, lock) |
| 429 | Retry for non-subscribers, enterprise; skip for subscribers |
| 401 | Clear API key cache, retry |
| 403 (revoked) | Refresh OAuth token, retry |
| 5xx | Always retry (unless `x-should-retry: false`) |
| ECONNRESET/EPIPE | Disable keep-alive, retry |

---

## Beta Header Management

### Active Beta Headers

```typescript
CLAUDE_CODE_20250219_BETA_HEADER       // Core Claude Code features
INTERLEAVED_THINKING_BETA_HEADER       // Extended thinking with interleaved output
CONTEXT_1M_BETA_HEADER                 // 1M context window
CONTEXT_MANAGEMENT_BETA_HEADER         // Task budgets, message truncation
STRUCTURED_OUTPUTS_BETA_HEADER         // JSON output format enforcement
PROMPT_CACHING_SCOPE_BETA_HEADER       // Global cache strategy
FAST_MODE_BETA_HEADER                  // Fast output mode
EFFORT_BETA_HEADER                     // Effort level control
TASK_BUDGETS_BETA_HEADER               // Token budgets for tasks
ADVISOR_BETA_HEADER                    // Advisor model for specialized queries
```

### Provider-Specific Routing

Some betas go to `extraBodyParams.anthropic_beta` instead of request headers (Bedrock requires this):
- `INTERLEAVED_THINKING_BETA_HEADER`
- `CONTEXT_1M_BETA_HEADER`
- `TOOL_SEARCH_BETA_HEADER_3P`

Tool search uses different header names per provider:
- 1P: `advanced-tool-use-2025-11-20`
- 3P (Bedrock/Vertex): `tool-search-tool-2025-10-19`

### Beta Composition

```typescript
function getAllModelBetas(model) {
  const betas = []
  if (!isHaiku) betas.push(CLAUDE_CODE_BETA)
  if (has1mContext(model)) betas.push(CONTEXT_1M_BETA)
  if (modelSupportsISP(model)) betas.push(INTERLEAVED_THINKING_BETA)
  if (isClaudeAISubscriber()) betas.push(OAUTH_BETA)
  // ... feature-gated betas, env var overrides
  return betas
}
```

SDK-provided betas are filtered through an allowlist -- only `CONTEXT_1M_BETA_HEADER` is allowed from external SDKs.

---

## Effort & Task Budget Parameters

### Effort Configuration

```typescript
function configureEffortParams(effortValue, outputConfig, extraBodyParams) {
  if (effortValue === undefined) {
    // Default effort (no value)
    betas.push(EFFORT_BETA_HEADER)
  } else if (typeof effortValue === 'string') {
    // String level: "medium", "high"
    outputConfig.effort = effortValue
  } else {
    // Numeric override (anthropic_internal, ant-only)
    extraBodyParams.anthropic_internal = {
      ...extraBodyParams.anthropic_internal,
      effort_override: effortValue,
    }
  }
}
```

### Task Budget

```typescript
function configureTaskBudgetParams(taskBudget, outputConfig) {
  outputConfig.task_budget = {
    type: 'tokens',
    total: taskBudget.total,
    ...(taskBudget.remaining !== undefined && {
      remaining: taskBudget.remaining,
    }),
  }
}
```

---

## Cost Tracking

### Per-Model Token Accumulation

```typescript
type ModelUsage = {
  inputTokens: number
  outputTokens: number
  cacheReadInputTokens: number
  cacheCreationInputTokens: number
  webSearchRequests: number
  costUSD: number
  contextWindow: number
  maxOutputTokens: number
}
```

### Session Persistence

Costs are saved to project config keyed by `sessionId` and restored on session resume:

```typescript
function getStoredSessionCosts(sessionId) {
  const config = getCurrentProjectConfig()
  if (config.lastSessionId !== sessionId) return undefined
  return {
    totalCostUSD: config.lastCost ?? 0,
    totalAPIDuration: config.lastAPIDuration ?? 0,
    modelUsage: config.lastModelUsage,
  }
}
```

### OpenTelemetry Integration

```typescript
getCostCounter()?.add(cost, { model, speed })
getTokenCounter()?.add(usage.input_tokens, { model, type: 'input' })
getTokenCounter()?.add(usage.output_tokens, { model, type: 'output' })
getTokenCounter()?.add(usage.cache_read_input_tokens, { model, type: 'cacheRead' })
getTokenCounter()?.add(usage.cache_creation_input_tokens, { model, type: 'cacheWrite' })
```

---

## Applying These Patterns

### Building a Robust API Client

1. **Split your system prompt at a cache boundary** -- static content (rules, personality) goes before; dynamic content (session state, environment) goes after
2. **Latch cache-affecting state at session start** -- don't let mid-session changes (eligibility, TTL) bust your cache
3. **Hash your prompt state before each call** -- compare with post-call cache read tokens to detect breaks
4. **Separate foreground and background retry** -- don't amplify load during capacity issues
5. **Use exponential backoff with jitter** -- 500ms base, 2x growth, random 25% jitter, 32s cap
6. **Implement fast mode cooldown** -- short retry-afters (<20s) preserve cache; long ones trigger cooldown
7. **Track costs per-model with session persistence** -- restore on resume so users see cumulative spend
8. **Route betas per-provider** -- some go in headers, some in extra body params, some are provider-specific
