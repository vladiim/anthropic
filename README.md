# Claude Code CLI - Source Code Analysis

This repository contains the source code for **Claude Code**, Anthropic's official CLI for Claude. This document catalogs the patterns, techniques, and architectural decisions extracted from the codebase for reference and reuse.

## What This Is

A TypeScript/React (Ink) CLI application that serves as a client interface to Anthropic's cloud-based Claude models. It handles conversation management, tool orchestration, multi-agent coordination, prompt caching, and a full permission/safety system.

## What This Is NOT

- **No model weights or local inference** -- zero GGUF, ONNX, safetensors, or any ML artifacts
- **No offline mode** -- all inference happens via `api.anthropic.com`, Bedrock, or Vertex
- **No training data or RLHF configs** -- purely a client application

## Extracted Documentation

Each doc pulls specific patterns, code examples, thresholds, and architectural decisions from the source.

| Document | What You'll Learn |
|----------|-------------------|
| [Multi-Agent Orchestration](docs/multi-agent.md) | Coordinator mode, fork subagents, synthesis-first delegation, cache-identical prefixes, worker lifecycle |
| [Prompt Engineering](docs/prompt-engineering.md) | System prompt architecture, section caching, session memory templates, prompt suggestion system, anti-patterns |
| [Tool Orchestration](docs/tool-orchestration.md) | Concurrency model, streaming execution pipeline, tool registration, error cascading, query loop state machine |
| [API Patterns](docs/api-patterns.md) | Prompt caching (scope/TTL/break detection), retry strategy with thresholds, beta headers, cost tracking, effort/budget params |
| [Security Patterns](docs/security-patterns.md) | SSRF guard, bash security (shell-quote bugs, Zsh vectors), unicode sanitization, secret scanning regexes, permission system |
| [Context Management](docs/context-management.md) | Auto-compaction algorithm, token counting strategies, token budget parsing, thinking/reasoning config, message normalization |

## Key Source Files

### Prompts & Orchestration
- `constants/prompts.ts` -- Core system prompt generation (914 lines, 26 sections)
- `coordinator/coordinatorMode.ts` -- Multi-agent coordinator prompt and workflow
- `tools/AgentTool/prompt.ts` -- Agent delegation prompt with fork examples
- `tools/AgentTool/forkSubagent.ts` -- Fork subagent for cache-identical child spawning
- `tools/AgentTool/runAgent.ts` -- Agent execution engine with MCP init, permissions
- `services/SessionMemory/prompts.ts` -- Session memory templates (12K token budget)

### API & Caching
- `services/api/claude.ts` -- API client, cache scope/TTL, beta management (3,419 lines)
- `services/api/withRetry.ts` -- Retry logic (529 handling, exponential backoff, persistent mode)
- `services/api/promptCacheBreakDetection.ts` -- Cache break detection via hashing
- `cost-tracker.ts` -- Per-model token/cost tracking with session persistence

### Tool Execution
- `services/tools/toolOrchestration.ts` -- Concurrency batching (parallel read-only, serial writes)
- `services/tools/StreamingToolExecutor.ts` -- Streaming tool execution with buffered ordering
- `query.ts` -- Main query loop state machine (1,729 lines)
- `Tool.ts` -- Tool interface definition

### Security
- `utils/hooks/ssrfGuard.ts` -- SSRF protection (blocked IP ranges, DNS validation)
- `utils/permissions/dangerousPatterns.ts` -- Dangerous command detection
- `tools/BashTool/bashSecurity.ts` -- Shell injection prevention
- `utils/sanitization.ts` -- Unicode attack prevention (NFKC + category stripping)
- `services/teamMemorySync/secretScanner.ts` -- Gitleaks-style secret scanning

### Context Management
- `services/compact/autoCompact.ts` -- Auto-compaction at 97% threshold with circuit breaker
- `utils/tokens.ts` -- Token counting with API/Haiku/estimation fallbacks
- `utils/thinking.ts` -- Extended reasoning configuration (adaptive/enabled/disabled)

## Architecture Overview

```
User Input
    |
    v
[Query Loop] ──> [API Client] ──> Anthropic API / Bedrock / Vertex
    |                  |
    |           [Prompt Cache]
    |           [Retry Logic]
    |           [Beta Headers]
    |
    v
[Tool Orchestration]
    |
    ├── Concurrent batch (read-only tools, max 10)
    ├── Serial batch (stateful tools)
    └── Streaming results (FIFO ordered)
    |
    v
[Permission System]
    |
    ├── Rule evaluation (allow > deny > ask)
    ├── Classifier (auto mode)
    └── Circuit breaker (5 consecutive denials)
    |
    v
[Context Management]
    |
    ├── Token counting (API > Haiku fallback > estimation)
    ├── Auto-compaction (97% threshold, 3-failure circuit breaker)
    └── Session memory (12K token budget, 10 sections)
    |
    v
[Multi-Agent]
    |
    ├── Coordinator mode (research > synthesis > implementation > verification)
    ├── Fork subagent (cache-identical prefix sharing)
    ├── Built-in agents (Explore, Verification, General Purpose)
    └── Custom agents (~/.claude/agents/)
```

## Quick Reference: Key Thresholds

| Parameter | Value | Location |
|-----------|-------|----------|
| Max tool concurrency | 10 | `toolOrchestration.ts` |
| Auto-compact buffer | 13,000 tokens | `autoCompact.ts` |
| Warning buffer | 20,000 tokens | `autoCompact.ts` |
| Max compact failures | 3 consecutive | `autoCompact.ts` |
| Session memory budget | 12,000 tokens | `SessionMemory/prompts.ts` |
| Section memory limit | 2,000 tokens | `SessionMemory/prompts.ts` |
| Retry base delay | 500ms | `withRetry.ts` |
| Max retry delay | 32s | `withRetry.ts` |
| Max 529 retries | 3 | `withRetry.ts` |
| Permission denial limit | 5 consecutive | `permissions.ts` |
| Cache break threshold | 5% drop or 2K tokens | `promptCacheBreakDetection.ts` |
| Git status truncation | 2,000 chars | `context.ts` |
