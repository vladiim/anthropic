# Tool Orchestration Patterns

Extracted from: `services/tools/toolOrchestration.ts`, `services/tools/toolExecution.ts`, `services/tools/StreamingToolExecutor.ts`, `query.ts`, `Tool.ts`, `tools.ts`

---

## Tool Registration & Discovery

Tools are registered centrally in `tools.ts` with conditional loading:

```typescript
function getAllBaseTools(): Tools {
  return [
    AgentTool,
    BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ...(SleepTool ? [SleepTool] : []),
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
    // ... feature-gated tools
  ]
}

function getTools(permissionContext): Tools {
  return filterToolsByDenyRules(getAllBaseTools(), permissionContext)
}
```

Discovery supports aliases for backward compatibility:

```typescript
function findToolByName(tools, name) {
  return tools.find(t => t.name === name || t.aliases?.includes(name))
}
```

---

## Tool Interface

Every tool implements this interface:

```typescript
type Tool<Input, Output> = {
  name: string
  aliases?: string[]
  inputSchema: ZodSchema          // Zod schema for input validation
  maxResultSizeChars: number

  // Core execution
  call(args, context, canUseTool, parentMessage, onProgress?): Promise<ToolResult>

  // Concurrency control
  isConcurrencySafe(input): boolean    // Can this run in parallel? Default: false
  isReadOnly(input): boolean
  isDestructive?(input): boolean

  // Permissions
  checkPermissions(input, context): Promise<PermissionResult>
  validateInput?(input, context): Promise<ValidationResult>

  // Description (can vary by input)
  description(input, options): Promise<string>

  // Lifecycle
  isEnabled(): boolean
  interruptBehavior?(): 'cancel' | 'block'
}
```

The fail-safe default for `isConcurrencySafe` is `false` -- tools must explicitly opt into parallel execution.

---

## Concurrency Model

### Batching Algorithm

Tools are partitioned into batches based on concurrency safety:

```typescript
function partitionToolCalls(toolUseMessages, toolUseContext): Batch[] {
  return toolUseMessages.reduce((acc, toolUse) => {
    const tool = findToolByName(tools, toolUse.name)
    const parsedInput = tool?.inputSchema.safeParse(toolUse.input)

    const isConcurrencySafe = parsedInput?.success
      ? (() => {
          try { return Boolean(tool?.isConcurrencySafe(parsedInput.data)) }
          catch { return false }  // Conservative: parsing failures are unsafe
        })()
      : false

    if (isConcurrencySafe && acc.at(-1)?.isConcurrencySafe) {
      acc.at(-1).blocks.push(toolUse)  // Add to current concurrent batch
    } else {
      acc.push({ isConcurrencySafe, blocks: [toolUse] })  // New batch
    }
    return acc
  }, [])
}
```

This produces batches like:
```
[Read, Read, Grep]  -- concurrent batch (all read-only)
[Write]             -- serial batch (single stateful tool)
[Read, Read]        -- concurrent batch
[Bash(git commit)]  -- serial batch
```

### Execution Paths

**Concurrent (read-only safe)** -- up to 10 tools in parallel:
```typescript
async function* runToolsConcurrently(toolUseMessages, ...) {
  yield* all(
    toolUseMessages.map(async function* (toolUse) {
      toolUseContext.setInProgressToolUseIDs(prev => new Set(prev).add(toolUse.id))
      yield* runToolUse(toolUse, ...)
      markToolUseAsComplete(toolUseContext, toolUse.id)
    }),
    getMaxToolUseConcurrency(),  // Default: 10, env: CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY
  )
}
```

**Serial (stateful)** -- one at a time with context propagation:
```typescript
async function* runToolsSerially(toolUseMessages, ...) {
  let currentContext = toolUseContext
  for (const toolUse of toolUseMessages) {
    for await (const update of runToolUse(toolUse, ...)) {
      if (update.contextModifier) {
        currentContext = update.contextModifier.modifyContext(currentContext)
      }
      yield { message: update.message, newContext: currentContext }
    }
  }
}
```

Key difference: serial execution applies **context modifiers** between tools, so each tool sees the effects of the previous one. Concurrent execution queues modifiers and applies them after the batch.

---

## Streaming Execution Pipeline

### StreamingToolExecutor

Handles real-time tool execution with buffered, ordered result delivery:

```typescript
class StreamingToolExecutor {
  private tools: TrackedTool[] = []
  private siblingAbortController: AbortController

  addTool(block, assistantMessage) {
    this.tools.push({
      id: block.id,
      status: 'queued',
      isConcurrencySafe,
      pendingProgress: [],
    })
    void this.processQueue()
  }
}
```

### Tool Lifecycle States

```
queued -> executing -> completed -> yielded
```

### Execution Gate

```typescript
canExecuteTool(isConcurrencySafe) {
  const executing = this.tools.filter(t => t.status === 'executing')
  return (
    executing.length === 0 ||  // Nothing running, OR
    (isConcurrencySafe && executing.every(t => t.isConcurrencySafe))  // All running are safe
  )
}
```

### Result Streaming Order

Results are yielded in **FIFO order** (insertion order), not completion order:

```typescript
*getCompletedResults() {
  for (const tool of this.tools) {
    // Progress messages yielded immediately (don't block on completion)
    while (tool.pendingProgress.length > 0) {
      yield tool.pendingProgress.shift()
    }

    // Completed results yielded in order
    if (tool.status === 'completed' && tool.results) {
      tool.status = 'yielded'
      for (const message of tool.results) yield message
    } else if (tool.status === 'executing' && !tool.isConcurrencySafe) {
      break  // Stop at first non-concurrent executing tool
    }
  }
}
```

This means: if Tool A (slow) and Tool B (fast) run concurrently, Tool B's results are **buffered** until Tool A completes. But progress messages (partial output) from both are yielded immediately.

---

## Error Cascading

### Bash Error Abort Pattern

When a Bash tool errors, it aborts all sibling tools in the same batch:

```typescript
if (isErrorResult && tool.block.name === BASH_TOOL_NAME) {
  this.hasErrored = true
  this.erroredToolDescription = this.getToolDescription(tool)
  this.siblingAbortController.abort('sibling_error')
}
```

Only Bash errors trigger sibling abort -- other tool errors are independent. This models the implicit dependency chains in shell workflows (e.g., `mkdir` failing should stop the `cp` that follows).

### Error Classification for Telemetry

```typescript
function classifyToolError(error) {
  if (error instanceof TelemetrySafeError) {
    return error.telemetryMessage.slice(0, 200)  // Pre-sanitized
  }
  if (error instanceof Error) {
    const errnoCode = getErrnoCode(error)
    if (errnoCode) return `Error:${errnoCode}`    // ENOENT, EACCES, etc.
    if (error.name !== 'Error') return error.name  // Named errors
    return 'Error'
  }
  return 'UnknownError'
}
```

Error messages are never sent to telemetry raw -- they might contain file paths or code.

---

## Query Loop State Machine

### Core Loop Structure

The query loop is an async generator that yields stream events, messages, and tool results:

```typescript
async function* queryLoop(params, consumedCommandUuids) {
  let state: State = {
    messages: params.messages,
    toolUseContext: params.toolUseContext,
    turnCount: 1,
    maxOutputTokensRecoveryCount: 0,
    hasAttemptedReactiveCompact: false,
    transition: undefined,  // Why previous iteration continued
  }

  while (true) {
    yield { type: 'stream_request_start' }

    // 1. Make API call with current messages
    // 2. Process streaming response
    // 3. Execute tool calls
    // 4. Decide: continue loop or return

    // Continue reasons:
    // - Tool calls need processing (main path)
    // - maxOutputTokens error recovery
    // - Reactive compaction (context overflow)
    // - Tool use summary pending
    // - Stop hook handling
  }
}
```

### Query Chain Tracking

Each iteration increments a `depth` counter within a persistent `chainId`:

```typescript
const queryTracking = toolUseContext.queryTracking
  ? { chainId: existing.chainId, depth: existing.depth + 1 }
  : { chainId: uuid(), depth: 0 }
```

This enables tracing a full tool-use conversation chain through telemetry.

### Budget Tracking Across Compaction

Token budgets survive compaction boundaries using cross-compaction state:

```typescript
const budgetTracker = feature('TOKEN_BUDGET')
  ? createBudgetTracker()  // Tracks cumulative spend
  : null

// After compaction, budget.remaining carries forward
```

---

## Tool Result Format

Tool results flow back as user messages containing `tool_result` blocks:

```typescript
// Success
{
  type: 'tool_result',
  tool_use_id: toolUse.id,
  content: 'file contents here...',
  is_error: false,
}

// Error
{
  type: 'tool_result',
  tool_use_id: toolUse.id,
  content: '<tool_use_error>Error: No such file</tool_use_error>',
  is_error: true,
}

// Cancellation (user interrupted or sibling abort)
{
  type: 'tool_result',
  tool_use_id: toolUse.id,
  content: CANCEL_MESSAGE,
}
```

### Context Modifiers

Tools can modify the execution context for subsequent tools:

```typescript
type ToolResult<T> = {
  data: T
  newMessages?: Message[]           // Additional messages to inject
  contextModifier?: (ctx) => ctx    // Modify context for next tool
  mcpMeta?: {                       // MCP-specific metadata
    _meta?: Record<string, unknown>
    structuredContent?: Record<string, unknown>
  }
}
```

---

## Applying These Patterns

### Designing a Tool Execution System

1. **Declare concurrency safety per-tool** -- default to `false` (serial) and opt in to parallel
2. **Batch consecutive safe tools** -- partition the tool call list, don't just run everything in parallel
3. **Buffer results in insertion order** -- users expect results in the order they were requested, not completion order
4. **Stream progress immediately** -- don't wait for completion to show partial output
5. **Cascade errors selectively** -- only abort siblings for tools with implicit dependencies (like shell commands)
6. **Propagate context modifications** -- serial tools see effects of previous tools; concurrent tools queue modifications
7. **Track query chains** -- assign a chain ID and increment depth for each tool-use loop iteration
8. **Classify errors for telemetry** -- never send raw error messages (may contain code/paths)
