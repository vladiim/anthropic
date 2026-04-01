# Context Window Management

Extracted from: `context.ts`, `services/compact/autoCompact.ts`, `utils/messages.ts`, `utils/tokens.ts`, `utils/tokenBudget.ts`, `utils/thinking.ts`, `services/tokenEstimation.ts`

---

## Context Construction

The context prepended to each conversation has two memoized layers:

### System Context

```typescript
function getSystemContext() {
  return {
    gitStatus: getGitStatus(),  // Branch, default branch, user, file status, last 5 commits
    // Truncated at 2,000 chars with fallback message
    // Cached for conversation duration
    // Skipped when git instructions disabled
  }
}
```

### User Context

```typescript
function getUserContext() {
  return {
    claudeMd: getClaudeMarkdownFiles(),  // Auto-discovered from project/user dirs
    currentDate: new Date().toISOString(),
  }
}
```

Both are memoized -- computed once per conversation and reused across all API calls.

---

## Auto-Compaction

### Threshold Calculation

```typescript
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000
const AUTOCOMPACT_BUFFER_TOKENS = 13_000

function getEffectiveContextWindowSize(model) {
  const contextWindow = getContextWindowForModel(model)
  return contextWindow - MAX_OUTPUT_TOKENS_FOR_SUMMARY  // Reserve for compaction output
}

function getAutoCompactThreshold(model) {
  return getEffectiveContextWindowSize(model) - AUTOCOMPACT_BUFFER_TOKENS
}
```

**Example for 200K context window**:
- Effective context: 200K - 20K = 180K
- Auto-compact threshold: 180K - 13K = **167K** (92.7% of effective window)

### Warning State Levels

| Level | Buffer | Purpose |
|-------|--------|---------|
| Warning | 20,000 tokens from limit | User notification |
| Error | 20,000 tokens from limit | Error display |
| Auto-compact | 13,000 tokens from limit | Automatic compaction trigger |
| Blocking | 3,000 tokens from limit | Manual compact required |

### Compaction Decision Flow

```typescript
async function shouldAutoCompact(messages, model, querySource) {
  // 1. Guard against recursion
  if (querySource === 'session_memory' || querySource === 'compact') return false

  // 2. Feature gates
  if (!isAutoCompactEnabled()) return false
  if (isContextCollapseEnabled()) return false  // Collapse owns headroom

  // 3. Token counting
  const tokenCount = tokenCountWithEstimation(messages)
  return tokenCount >= getAutoCompactThreshold(model)
}
```

### Circuit Breaker

```typescript
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3

// After 3 consecutive failures: stop retrying
// Background: 1,279 sessions had 50+ consecutive failures
// (up to 3,272), wasting ~250K API calls/day globally
```

### Two-Phase Compaction

```typescript
async function autoCompactIfNeeded(messages, toolUseContext, ...) {
  // Phase 1: Try session memory compaction (lightweight)
  const sessionMemoryResult = await trySessionMemoryCompaction(messages, ...)
  if (sessionMemoryResult) return { wasCompacted: true }

  // Phase 2: Fall back to full conversation compaction
  const result = await compactConversation(messages, toolUseContext, ...)
  return { wasCompacted: true, consecutiveFailures: 0 }
}
```

Session memory compaction is cheaper -- it updates the structured memory file rather than summarizing the entire conversation.

---

## Token Counting Strategies

### Three-Tier Fallback

1. **API-based counting** (most accurate): `anthropic.beta.messages.countTokens()`
2. **Haiku fallback** (when primary API unavailable): lightweight model for counting
3. **Rough estimation** (when no API available): character-length heuristics

### Canonical Estimation Function

```typescript
function tokenCountWithEstimation(messages) {
  // Find last assistant message with API usage data
  let i = messages.length - 1
  while (i >= 0) {
    const usage = getTokenUsage(messages[i])
    if (usage) {
      // Handle parallel tool calls: walk back to FIRST sibling
      // with same message.id (includes ALL interleaved tool_results)
      const responseId = getAssistantMessageId(messages[i])
      // ... anchor to earliest sibling

      return (
        getTokenCountFromUsage(usage) +
        roughTokenCountEstimationForMessages(messages.slice(i + 1))
      )
    }
    i--
  }
  // No API response found -- estimate everything
  return roughTokenCountEstimationForMessages(messages)
}
```

Key insight: uses the **last API response's actual token count** as a known anchor, then estimates only the messages added since then.

### Rough Estimation Heuristics

```typescript
// Default: 4 bytes per token
function roughTokenCountEstimation(content, bytesPerToken = 4) {
  return Math.round(content.length / bytesPerToken)
}

// File-type aware:
function bytesPerTokenForFileType(extension) {
  switch (extension) {
    case 'json': case 'jsonl': case 'jsonc': return 2  // Dense syntax
    default: return 4
  }
}

// Per content block type:
// text:             length / 4
// image/document:   2,000 tokens (conservative flat estimate)
// tool_use:         (name.length + JSON.stringify(input).length) / 4
// thinking:         length / 4
// redacted_thinking: data.length / 4
```

### Token Count from Usage

```typescript
function getTokenCountFromUsage(usage) {
  return (
    usage.input_tokens +
    (usage.cache_creation_input_tokens ?? 0) +
    (usage.cache_read_input_tokens ?? 0) +
    usage.output_tokens
  )
}

// For context window budget (server-side formula):
function finalContextTokensFromLastResponse(messages) {
  const iterations = usage.iterations
  if (iterations?.length > 0) {
    const last = iterations.at(-1)
    return last.input_tokens + last.output_tokens  // Server tool loops
  }
  return usage.input_tokens + usage.output_tokens  // No server tool loop
}
```

---

## Token Budget Parsing

Three specification formats (case-insensitive):

### Shorthand (Position-Anchored)

```
+500k        -- at start of message
... +1.5m.   -- at end of message
```

```typescript
const SHORTHAND_START_RE = /^\s*\+(\d+(?:\.\d+)?)\s*(k|m|b)\b/i
const SHORTHAND_END_RE = /\s\+(\d+(?:\.\d+)?)\s*(k|m|b)\s*[.!?]?\s*$/i
```

### Verbose (Anywhere in Message)

```
use 2M tokens
spend 500k tokens
```

```typescript
const VERBOSE_RE = /\b(?:use|spend)\s+(\d+(?:\.\d+)?)\s*(k|m|b)\s*tokens?\b/i
```

### Multipliers

```typescript
const MULTIPLIERS = { k: 1_000, m: 1_000_000, b: 1_000_000_000 }
```

### Budget Continuation

When budget is partially consumed:
```
Stopped at {pct}% of token target ({turnTokens} / {budget}). Keep working -- do not summarize.
```

---

## Extended Thinking Configuration

### Config Types

```typescript
type ThinkingConfig =
  | { type: 'adaptive' }           // Model decides thinking depth
  | { type: 'enabled'; budgetTokens: number }  // Fixed budget
  | { type: 'disabled' }           // No thinking
```

### Model Support Matrix

| Model | Thinking | Adaptive Thinking |
|-------|----------|-------------------|
| Opus 4.6+ | Yes | Yes |
| Sonnet 4.6+ | Yes | Yes |
| Haiku 4.5+ | Yes | No |
| Sonnet 4+ | Yes | No |
| Opus 4+ | Yes | No |
| 3P (Bedrock/Vertex) | Opus 4+, Sonnet 4+ only | Restrictive allowlist |

### Default Enablement

```typescript
function shouldEnableThinkingByDefault() {
  // 1. MAX_THINKING_TOKENS env var > 0: enabled
  // 2. User settings alwaysThinkingEnabled === false: disabled
  // 3. Default: enabled
}
```

### Ultrathink (Dual-Gate)

```typescript
function isUltrathinkEnabled() {
  return feature('ULTRATHINK') &&
    getFeatureValue_CACHED_MAY_BE_STALE('tengu_turtle_carbon', true)
}

function hasUltrathinkKeyword(text) {
  return /\bultrathink\b/i.test(text)
}
```

---

## Message Normalization

### Standard Messages

```typescript
const INTERRUPT_MESSAGE = '[Request interrupted by user]'
const CANCEL_MESSAGE = 'User does not want this action, STOP'
const REJECT_MESSAGE = 'Tool use was rejected (eg. file edit NOT applied)'
const SYNTHETIC_TOOL_RESULT_PLACEHOLDER = '[Tool result missing due to internal error]'
```

### Classifier Denial Messages

```typescript
const AUTO_MODE_REJECTION_PREFIX = 'Permission for this action has been denied. Reason: '

function buildYoloRejectionMessage(reason) {
  return AUTO_MODE_REJECTION_PREFIX + reason + DENIAL_WORKAROUND_GUIDANCE
}
```

### Message ID Derivation (for Snip Tool)

```typescript
function deriveShortMessageId(uuid) {
  // 6-character base36 string from UUID (deterministic)
  const hex = uuid.replace(/-/g, '').slice(0, 10)
  return parseInt(hex, 16).toString(36).slice(0, 6)
}
```

---

## Applying These Patterns

### Building Context-Aware Applications

1. **Memoize context construction** -- git status, project files, and environment don't change within a session
2. **Use a two-phase compaction strategy** -- try lightweight session memory first, fall back to full conversation summarization
3. **Implement a circuit breaker for compaction failures** -- 3 consecutive failures should stop retrying (prevents wasting API calls)
4. **Anchor token counts on known API responses** -- use the last response's actual usage as a baseline, estimate only new messages
5. **Use file-type-aware estimation** -- JSON is ~2 bytes/token, code is ~4 bytes/token
6. **Reserve tokens for max output** -- subtract 20K from context window for compaction/summary output
7. **Support multiple budget formats** -- shorthand (`+500k`), verbose (`use 2M tokens`), and positional anchoring
8. **Latch thinking config at session start** -- mid-session changes can cause cache breaks
9. **Parse token budgets from natural language** -- users specify budgets in conversation, not configuration
