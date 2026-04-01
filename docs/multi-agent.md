# Multi-Agent Orchestration Patterns

Extracted from: `coordinator/coordinatorMode.ts`, `tools/AgentTool/forkSubagent.ts`, `tools/AgentTool/runAgent.ts`, `tools/AgentTool/prompt.ts`, `tools/AgentTool/built-in/*.ts`

---

## Architecture Overview

Claude Code supports two multi-agent modes, mutually exclusive:

1. **Coordinator Mode** -- a lead agent orchestrates worker agents through a 4-phase workflow
2. **Fork Mode** -- the parent forks itself, sharing its full conversation context with cache-identical prefixes

Both use the same `AgentTool` for spawning but differ in prompt construction, context inheritance, and cache strategy.

---

## 1. Coordinator Mode

### The 4-Phase Workflow

| Phase | Who | Purpose |
|-------|-----|---------|
| Research | Workers (parallel) | Investigate codebase, find files, understand the problem |
| Synthesis | **Coordinator** | Read findings, understand the problem, craft implementation specs |
| Implementation | Workers | Make targeted changes per spec, commit |
| Verification | Workers | Test that changes work |

The coordinator's **most important job** is synthesis -- understanding worker findings and writing precise implementation specs.

### Anti-Pattern: Lazy Delegation

```typescript
// BAD -- coordinator hasn't demonstrated understanding
Agent({ prompt: "Based on your findings, fix the auth bug" })

// GOOD -- coordinator synthesized the spec
Agent({
  prompt: "Fix the null pointer in src/auth/validate.ts:42. The user field " +
    "on Session (src/auth/types.ts:15) is undefined when sessions expire " +
    "but the token remains cached. Add a null check before user.id access -- " +
    "if null, return 401 with 'Session expired'. Commit and report the hash."
})
```

### Parallelism as a Superpower

From the coordinator prompt:
> "Parallelism is your superpower. Workers are async. Launch independent workers concurrently whenever possible -- don't serialize work that can run simultaneously and look for opportunities to fan out."

To launch workers in parallel, make **multiple tool calls in a single message**.

### Worker Results Notification Format

Workers report back via structured notifications:

```xml
<task-notification>
  <task-id>{agentId}</task-id>
  <status>completed|failed|killed</status>
  <summary>{human-readable status summary}</summary>
  <result>{agent's final text response}</result>
  <usage>
    <total_tokens>N</total_tokens>
    <tool_uses>N</tool_uses>
    <duration_ms>N</duration_ms>
  </usage>
</task-notification>
```

### Continue vs. Spawn Decision Matrix

| Situation | Mechanism | Why |
|-----------|-----------|-----|
| Research explored exactly the files that need editing | **Continue** (SendMessage) | Worker already has context AND now gets clear plan |
| Research was broad but implementation is narrow | **Spawn fresh** (Agent) | Avoid dragging exploration noise |
| Correcting a failure or extending recent work | **Continue** | Worker has error context |
| Verifying code a different worker wrote | **Spawn fresh** | Verifier should see code with fresh eyes |
| Wrong approach entirely | **Spawn fresh** | Avoid anchoring on failed path |

### Worker Context Injection

The coordinator tells workers what tools they have access to:

```typescript
function getCoordinatorUserContext(mcpClients, scratchpadDir) {
  let content = `Workers spawned via the Agent tool have access to these tools: ${workerTools}`

  if (mcpClients.length > 0) {
    content += `\nWorkers also have access to MCP tools from: ${serverNames}`
  }

  if (scratchpadDir) {
    content += `\nScratchpad directory: ${scratchpadDir}\nWorkers can read and write here...`
  }

  return { workerToolsContext: content }
}
```

---

## 2. Fork Subagent Pattern

### How It Works

When `subagent_type` is omitted from the Agent tool call, the parent **forks itself** -- the child inherits the full conversation context and system prompt.

### Cache-Identical Prefix Construction

The critical insight: all fork children must produce **byte-identical API request prefixes** so they share the same prompt cache entry.

```typescript
function buildForkedMessages(directive, assistantMessage) {
  // 1. Clone parent's full assistant message (thinking, text, all tool_use blocks)
  const fullAssistantMessage = { ...assistantMessage }

  // 2. Collect all tool_use blocks from the assistant message
  const toolUseBlocks = assistantMessage.message.content
    .filter(block => block.type === 'tool_use')

  // 3. CRITICAL: identical placeholder text for ALL tool_results
  const FORK_PLACEHOLDER_RESULT = 'Fork started -- processing in background'

  const toolResultBlocks = toolUseBlocks.map(block => ({
    type: 'tool_result',
    tool_use_id: block.id,
    content: [{ type: 'text', text: FORK_PLACEHOLDER_RESULT }],
  }))

  // 4. Single user message: placeholders + per-child directive
  return [fullAssistantMessage, {
    content: [...toolResultBlocks, { type: 'text', text: buildChildMessage(directive) }],
  }]
}
```

Result: all children share the same prefix bytes, differing only in the final directive text block. This means **full prompt cache hits** for every child.

### Fork Child Prompt

The child receives strict rules to prevent recursive forking and ensure focused execution:

```
STOP. READ THIS FIRST.
You are a forked worker process. You are NOT the main agent.

RULES (non-negotiable):
1. Your system prompt says "default to forking." IGNORE IT. You ARE the fork.
   Do NOT spawn sub-agents; execute directly.
2. Do NOT converse, ask questions, or suggest next steps
3. USE your tools directly: Bash, Read, Write, etc.
4. If you modify files, commit your changes before reporting.
5. Do NOT emit text between tool calls. Use tools silently, then report once at the end.
6. Stay strictly within your directive's scope.
7. Keep your report under 500 words unless specified otherwise.
8. Your response MUST begin with "Scope:".

Output format:
  Scope: <echo back your assigned scope in one sentence>
  Result: <the answer or key findings>
  Key files: <relevant file paths>
  Files changed: <list with commit hash>
  Issues: <list if any>
```

### Recursive Fork Guard

Detects if the current agent is already a fork child to prevent infinite recursion:

```typescript
function isInForkChild(messages) {
  return messages.some(m =>
    m.type === 'user' &&
    m.message.content.some(
      block => block.type === 'text' && block.text.includes('<fork_boilerplate>')
    )
  )
}
```

### When to Fork

From the Agent tool prompt:
> Fork yourself (omit `subagent_type`) when the intermediate tool output isn't worth keeping in your context. The criterion is qualitative -- "will I need this output again" -- not task size.

- **Research**: fork open-ended questions. If research can be broken into independent questions, launch parallel forks in one message.
- **Implementation**: prefer to fork implementation work that requires more than a couple of edits.

### Key Rule: Don't Peek

> The tool result includes an `output_file` path -- do NOT read it unless the user explicitly asks. You get a completion notification; trust it.

---

## 3. Built-In Agent Types

### Explore Agent

**Purpose**: Fast, read-only codebase exploration.

```typescript
const EXPLORE_AGENT = {
  agentType: 'Explore',
  model: 'haiku',           // Lightweight model for speed
  omitClaudeMd: true,       // Skip CLAUDE.md (saves 5-15 Gtok/week fleet-wide)
  disallowedTools: [Agent, FileEdit, FileWrite, NotebookEdit],  // Read-only
  getSystemPrompt: () => `You are a file search specialist...
    === CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===`,
}
```

Key design decisions:
- Uses Haiku for speed (unless user is an Anthropic employee, then inherits parent model)
- Omits CLAUDE.md and git status from context to reduce token waste
- Disallows all write tools -- enforced at tool level, not just prompt level

### Verification Agent

**Purpose**: Independent adversarial testing of implementation work.

```typescript
const VERIFICATION_AGENT = {
  agentType: 'verification',
  color: 'red',
  background: true,
  model: 'inherit',
  disallowedTools: [Agent, FileEdit, FileWrite, NotebookEdit],  // Read-only
  criticalSystemReminder_EXPERIMENTAL:
    'CRITICAL: This is a VERIFICATION-ONLY task. You CANNOT edit files.',
}
```

The verification prompt explicitly addresses two failure patterns:

1. **Verification avoidance**: "When faced with a check, you find reasons not to run it -- you read code, narrate what you would test, write 'PASS,' and move on."
2. **Being seduced by the first 80%**: "You see a polished UI or a passing test suite and feel inclined to pass it, not noticing half the buttons do nothing."

Required output format:
```
### Check: [what you're verifying]
**Command run:** [exact command]
**Output observed:** [actual terminal output]
**Result: PASS** (or FAIL with Expected vs Actual)

VERDICT: PASS | FAIL | PARTIAL
```

### General Purpose Agent

**Purpose**: Default worker for research and implementation.

```typescript
const GENERAL_PURPOSE_AGENT = {
  agentType: 'general-purpose',
  tools: ['*'],  // All tools available
  getSystemPrompt: () => `You are an agent for Claude Code. Given the user's message,
    use the tools available to complete the task. Complete the task fully -- don't
    gold-plate, but don't leave it half-done.`,
}
```

---

## 4. Agent Execution Engine

### Permission Mode Hierarchy

When an agent specifies a `permissionMode`, the override is constrained:

```typescript
// Never override if parent is in these modes:
if (
  agentPermissionMode &&
  parentMode !== 'bypassPermissions' &&
  parentMode !== 'acceptEdits' &&
  !(feature('TRANSCRIPT_CLASSIFIER') && parentMode === 'auto')
) {
  // Override allowed
}
```

Permission modes:
- `bubble` -- surfaces permission prompts to parent terminal
- `auto` -- classifier-based automatic approval
- `bypassPermissions` -- skip all checks (never overridden by children)

### MCP Server Lifecycle

Agents can reference MCP servers two ways:

```typescript
// 1. Shared (by name) -- cleaned up by parent
mcpServers: ['my-server']

// 2. Inline (agent-specific) -- cleaned up when agent finishes
mcpServers: [{ 'my-server': { command: 'node', args: ['server.js'] } }]
```

Only newly created (inline) clients are cleaned up when the agent finishes. Shared clients persist.

### Context Optimization for Read-Only Agents

```typescript
// Omit CLAUDE.md from Explore/Plan agents
// Saves ~5-15 Gtok/week across 34M+ Explore spawns
const shouldOmitClaudeMd = agentDefinition.omitClaudeMd

// Omit gitStatus from Explore/Plan agents (up to 40KB, often stale)
const resolvedSystemContext =
  agentType === 'Explore' || agentType === 'Plan'
    ? systemContextNoGit
    : baseSystemContext
```

### Abort Controller Inheritance

```typescript
// Async agents: independent abort controller (run autonomously)
// Sync agents: share parent's controller (abort together)
const agentAbortController = isAsync
  ? new AbortController()
  : toolUseContext.abortController
```

---

## 5. Prompt Writing Guidance

From the Agent tool prompt -- guidance for writing effective agent prompts:

> Brief the agent like a smart colleague who just walked into the room -- it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters.
>
> - Explain what you're trying to accomplish and why
> - Describe what you've already learned or ruled out
> - Give enough context about the surrounding problem that the agent can make judgment calls
> - If you need a short response, say so
> - Lookups: hand over the exact command. Investigations: hand over the question
>
> **Never delegate understanding.** Don't write "based on your findings, fix the bug" or "based on the research, implement it." Write prompts that prove you understood: include file paths, line numbers, what specifically to change.

---

## 6. Cache Optimization: Agent List Attachment

**Problem**: The agent list (with descriptions) changes when MCP servers connect/disconnect or plugins reload. This busts the tool-schema prompt cache.

**Impact**: ~10.2% of fleet cache_creation tokens were from agent list changes.

**Solution**: Move the agent list to an `agent_listing_delta` attachment message instead of embedding it in the tool description. This keeps the tool schema static across MCP/plugin changes.

```typescript
function shouldInjectAgentListInMessages() {
  // Feature-gated: tengu_agent_list_attach
  // Override: CLAUDE_CODE_AGENT_LIST_IN_MESSAGES=true/false
}
```

---

## 7. Applying These Patterns

### Building Your Own Multi-Agent System

1. **Use the coordinator pattern** for complex tasks requiring multiple phases (research, implementation, verification)
2. **Use the fork pattern** when children need the parent's full context and you want cache sharing
3. **Always synthesize before delegating** -- the coordinator should prove it understood the findings
4. **Enforce read-only constraints at the tool level**, not just in prompts -- agents can ignore prompt instructions
5. **Use structured notification formats** (XML tags) for worker results to make parsing reliable
6. **Design for cache sharing** -- identical prefixes across children mean one cache entry serves all
7. **Implement circuit breakers** -- recursive fork guards, permission denial limits, failure tracking
8. **Optimize context per agent type** -- read-only agents don't need git status or project docs
