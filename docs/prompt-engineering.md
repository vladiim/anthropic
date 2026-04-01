# Prompt Engineering Patterns

Extracted from: `constants/prompts.ts`, `constants/systemPromptSections.ts`, `utils/systemPrompt.ts`, `services/SessionMemory/prompts.ts`, `services/PromptSuggestion/promptSuggestion.ts`

---

## System Prompt Architecture

The system prompt is assembled from **26 sections** split into two categories by a cache boundary marker:

```
[Static sections -- globally cacheable, cross-org]
    Introduction
    System fundamentals
    Code style rules
    Action safety guidelines
    Tool usage preferences
    Tone and style
    Output efficiency
--- SYSTEM_PROMPT_DYNAMIC_BOUNDARY ---
[Dynamic sections -- session-specific, cached per-registry]
    Session guidance (tools, agents, skills)
    Memory
    Environment info
    Language preferences
    Output style
    MCP instructions (DANGEROUS_uncached)
    Scratchpad
    Token budget
    ...
```

### Why the Boundary Matters

Content **before** the boundary can use `global` cache scope (shared across all users on first-party). Content **after** varies per session and uses `org` scope or no caching.

This split is the single biggest lever for prompt cache efficiency -- static content is rendered once and reused across millions of requests.

---

## Section Caching System

### Section Types

```typescript
// Cached until /clear or /compact -- recomputed only once
systemPromptSection(name, computeFn)

// Always recomputed -- breaks cache on every call
// Mandatory reason string documents WHY this can't be cached
DANGEROUS_uncachedSystemPromptSection(name, computeFn, reason)
```

### Resolution Logic

```typescript
async function resolveSystemPromptSections(sections) {
  return Promise.all(sections.map(async s => {
    if (!s.cacheBreak && cache.has(s.name)) {
      return cache.get(s.name)  // Skip recomputation
    }
    const value = await s.compute()
    cache.set(s.name, value)
    return value
  }))
}
```

Only MCP instructions use `DANGEROUS_uncached` -- they change when MCP servers connect/disconnect mid-session.

---

## Core Prompt Sections

### Introduction

```
You are an interactive agent that helps users with software engineering tasks.
Use the instructions below and the tools available to you to assist the user.

IMPORTANT: You must NEVER generate or guess URLs for the user unless you are
confident that the URLs are for helping the user with programming.
```

### Code Style Rules (Key Excerpts)

These are the most impactful prompt engineering patterns for code generation:

```
- Don't add features, refactor, or make "improvements" beyond what was asked.
  A bug fix doesn't need surrounding code cleaned up. A simple feature doesn't
  need extra configurability.
- Don't add docstrings, comments, or type annotations to code you didn't change.
  Only add comments where the logic isn't self-evident.
- Don't add error handling, fallbacks, or validation for scenarios that can't happen.
  Trust internal code and framework guarantees. Only validate at system boundaries.
- Don't create helpers, utilities, or abstractions for one-time operations.
  Three similar lines of code is better than a premature abstraction.
- Avoid backwards-compatibility hacks like renaming unused _vars, re-exporting
  types, adding // removed comments for removed code. If unused, delete completely.
```

### Action Safety (Risk Assessment Framework)

Actions are categorized by reversibility and blast radius:

```
Freely take local, reversible actions (editing files, running tests).
For hard-to-reverse actions, check with user first.

Examples requiring confirmation:
- Destructive: deleting files/branches, dropping DB tables, rm -rf
- Hard-to-reverse: force-pushing, git reset --hard, amending published commits
- Visible to others: pushing code, creating/closing PRs, sending messages
- Third-party uploads: publishing to external services (may be cached/indexed)
```

Key principle:
> When encountering obstacles, do not use destructive actions as shortcuts. Identify root causes and fix underlying issues rather than bypassing safety checks.

### Tool Usage Hierarchy

```
CRITICAL: Do NOT use Bash when dedicated tools are provided.

- Read files: FileRead (not cat/head/tail/sed)
- Edit files: FileEdit (not sed/awk)
- Create files: FileWrite (not cat heredoc or echo redirection)
- Search files: Glob (not find/ls)
- Search content: Grep (not grep/rg)

Call multiple tools in parallel if no dependencies between them.
```

### Output Efficiency

```
Go straight to the point. Try the simplest approach first.
Lead with the answer or action, not the reasoning.
Skip filler words, preamble, and unnecessary transitions.
Do not restate what the user said -- just do it.

Focus text output on:
- Decisions that need the user's input
- High-level status updates at natural milestones
- Errors or blockers that change the plan

If you can say it in one sentence, don't use three.
```

Anthropic-internal users get additional numeric anchors:
- Keep text to 25 words between tool calls
- Keep final responses to 100 words

---

## Prompt Priority System

When multiple prompt sources exist (custom, agent, coordinator, override), they follow this precedence:

```typescript
function buildEffectiveSystemPrompt({
  overrideSystemPrompt,   // 0. Highest -- replaces ALL others
  coordinatorMode,         // 1. If coordinator mode active
  agentSystemPrompt,       // 2. Replaces default (or appends in proactive mode)
  customSystemPrompt,      // 3. --system-prompt flag
  defaultSystemPrompt,     // 4. Base prompt
  appendSystemPrompt,      // 5. Always added at end (unless override set)
}) { ... }
```

In **proactive mode**, agent prompts are appended rather than replacing:
```
[Default system prompt]
# Custom Agent Instructions
[Agent-specific prompt]
```

---

## Session Memory System

### Template Structure

Session memory uses a fixed 10-section template with a 12,000 token total budget (2,000 per section):

```markdown
# Session Title
_A short and distinctive 5-10 word descriptive title_

# Current State
_What is actively being worked on? Pending tasks not yet completed._

# Task specification
_What did the user ask to build? Design decisions or context._

# Files and Functions
_Important files, what they contain and why relevant._

# Workflow
_Bash commands usually run and in what order._

# Errors & Corrections
_Errors encountered and how fixed. Approaches that failed._

# Codebase and System Documentation
_Important system components. How they work/fit together._

# Learnings
_What has worked well? What has not? What to avoid?_

# Key results
_If user asked for specific output, repeat the exact result here._

# Worklog
_Step by step, what was attempted/done? Very terse summary._
```

### Update Instructions

The compaction prompt enforces strict structural rules:

```
CRITICAL RULES FOR EDITING:
- NEVER modify, delete, or add section headers (# lines)
- NEVER modify or delete italic _section description_ lines
- ONLY update content BELOW italic descriptions
- Do NOT add new sections or summaries outside existing structure
- Write DETAILED, INFO-DENSE content
- Include specifics: file paths, function names, error messages, exact commands
- Keep each section under ~2000 tokens
```

### Variable Substitution

Templates use `{{variable}}` syntax with **single-pass substitution** to prevent `$` corruption and double-substitution attacks.

---

## Prompt Suggestion System

### Generation Prompt

```
[SUGGESTION MODE: Suggest what the user might naturally type next.]

Your job is to predict what THEY would type - not what you think they should do.
THE TEST: Would they think "I was just about to type that"?

EXAMPLES:
- Bug is fixed -> "run the tests"
- After code written -> "try it out"
- Task complete -> "commit this" or "push it"
- After error -> silence

NEVER SUGGEST:
- Evaluative ("looks good", "thanks")
- Questions ("what about...?")
- Claude-voice ("Let me...", "I'll...")
- New ideas they didn't ask about

Format: 2-12 words, match the user's style. Or nothing.
```

### Filtering Rules (15+ patterns)

Suggestions are suppressed if they match:

| Filter | Pattern |
|--------|---------|
| `evaluative` | thanks, looks good, sounds good, perfect, nice, great, awesome |
| `claude_voice` | starts with "let me", "i'll", "here's", "you can", "you should", "certainly" |
| `too_few_words` | <2 words (unless slash command or allowed single words) |
| `too_many_words` | >12 words |
| `too_long` | >=100 characters |
| `multiple_sentences` | contains `[.!?]\s+[A-Z]` |
| `meta_text` | "nothing found", "silence", "nothing to suggest" |
| `meta_wrapped` | `(silence -- ...)`, `[no suggestion]` |
| `prefixed_label` | `word: text` format |
| `has_formatting` | contains newlines or `**` |

**Allowed single words**: yes, yeah, yep, yea, yup, sure, ok, okay, push, commit, deploy, stop, continue, check, exit, quit, no

---

## Key Prompt Engineering Techniques

### 1. Structured Instructions with Markdown

Use markdown hierarchy for scanability. Headers for sections, bullets for rules, code blocks for literal values, examples for expected behavior.

### 2. Anti-Patterns Listed Explicitly

Don't just say what to do -- say what NOT to do with specific examples:
```
Do NOT use Bash when...
NEVER generate or guess URLs
Do not add features beyond what was asked
```

### 3. Risk Framing Over Binary Rules

Instead of "never delete files", categorize by reversibility:
- Freely do: local, reversible actions
- Check first: destructive, hard-to-reverse, visible-to-others

### 4. Conciseness Anchors

Numeric limits prevent verbosity:
- "25 words between tool calls"
- "100 words in final response"
- "2-12 words" for suggestions
- "Under 500 words" for fork reports

### 5. Cache-Aware Prompt Design

- Static content before boundary (personality, rules, tool usage)
- Dynamic content after boundary (environment, MCP, session state)
- Volatile sections explicitly marked with reasons
- Section-level caching prevents unnecessary recomputation

### 6. Conditional Branching

Feature flags and user type checks allow the same prompt to serve different audiences:
- Anthropic employees get stricter numeric anchors and additional safety rules
- Proactive mode gets autonomous behavior instructions
- Coordinator mode replaces default prompt entirely

### 7. Template Preservation

Session memory uses immutable headers and descriptions. Only content below descriptions is editable. This prevents the model from restructuring the template during compaction.
