# Security Patterns

Extracted from: `utils/hooks/ssrfGuard.ts`, `utils/permissions/permissions.ts`, `utils/permissions/dangerousPatterns.ts`, `tools/BashTool/bashSecurity.ts`, `tools/BashTool/bashPermissions.ts`, `utils/sanitization.ts`, `services/teamMemorySync/secretScanner.ts`, `utils/bash/shellQuote.ts`

---

## SSRF Guard

### Blocked IP Ranges

The SSRF guard validates all DNS-resolved IPs before allowing connections:

```typescript
function isBlockedV4(address: string): boolean {
  const [a, b] = address.split('.').map(Number)

  if (a === 127) return false    // Loopback ALLOWED (local dev)

  if (a === 0) return true       // 0.0.0.0/8 - "this" network
  if (a === 10) return true      // 10.0.0.0/8 - private
  if (a === 169 && b === 254) return true  // 169.254.0.0/16 - link-local (cloud metadata!)
  if (a === 172 && b >= 16 && b <= 31) return true  // 172.16.0.0/12 - private
  if (a === 100 && b >= 64 && b <= 127) return true  // 100.64.0.0/10 - CGNAT
  if (a === 192 && b === 168) return true  // 192.168.0.0/16 - private

  return false
}
```

**IPv6 blocked**: `::` (unspecified), `fc00::/7` (unique local), `fe80::/10` (link-local), `::ffff:<blocked-v4>` (mapped)

**DNS rebinding prevention**: Validation happens in the `lookup` callback, matching the validated IP to the actual socket connection.

---

## Permission System

### Rule Sources and Precedence

Permission rules come from multiple sources, evaluated in order:
1. CLI arguments
2. Config files (local, user, project, enterprise, managed)
3. Environment variables
4. Commands
5. Session-level

### Rule Behaviors

```typescript
type PermissionRule = {
  source: PermissionRuleSource
  ruleBehavior: 'allow' | 'deny' | 'ask'
  ruleValue: {
    toolName: string        // e.g., "Bash", "mcp__server1__tool1"
    ruleContent?: string    // e.g., "prefix:*" for Bash(prefix:*)
  }
}
```

**MCP tool matching**: rule `mcp__server1` matches ALL tools from that server.

### Denial Circuit Breaker

After 5 consecutive denials for the same tool/pattern combo, the system stops prompting to prevent infinite loops.

---

## Dangerous Command Detection

### Cross-Platform Code Execution Vectors

```typescript
const CROSS_PLATFORM_CODE_EXEC = [
  'python', 'python3', 'python2',
  'node', 'deno', 'tsx',
  'ruby', 'perl', 'php', 'lua',
  'npx', 'bunx',
  'npm run', 'yarn run', 'pnpm run', 'bun run',
  'bash', 'sh',
  'ssh',  // Remote arbitrary-command wrapper
]

const DANGEROUS_BASH_PATTERNS = [
  ...CROSS_PLATFORM_CODE_EXEC,
  'zsh', 'fish',
  'eval', 'exec', 'env', 'xargs', 'sudo',
]
```

### Anthropic-Internal Additional Patterns

For Anthropic employees, additional commands are blocked in auto-mode:
- `curl`, `wget` -- direct exfiltration
- `gh`, `gh api` -- network/exfil (includes gist creation, arbitrary HTTP)
- `git` -- arbitrary code via hooks
- `kubectl`, `aws`, `gcloud`, `gsutil` -- cloud resource writes

---

## Bash Security (Shell Injection Prevention)

### Command Substitution Pattern Detection

```typescript
const COMMAND_SUBSTITUTION_PATTERNS = [
  { pattern: /<\(/,   message: 'process substitution <()' },
  { pattern: />\(/,   message: 'process substitution >()' },
  { pattern: /=\(/,   message: 'Zsh process substitution =()' },
  { pattern: /\$\(/,  message: '$() command substitution' },
  { pattern: /\$\{/,  message: '${} parameter substitution' },
  { pattern: /\$\[/,  message: '$[] legacy arithmetic expansion' },
  { pattern: /\(e:/,  message: 'Zsh-style glob qualifiers' },
  { pattern: /\(\+/,  message: 'Zsh glob qualifier with command execution' },
]
```

### Zsh-Specific Dangerous Commands

```typescript
const ZSH_DANGEROUS_COMMANDS = new Set([
  'zmodload',     // Gateway to many dangerous modules
  'emulate',      // eval-equivalent
  'sysopen', 'sysread', 'syswrite', 'sysseek',  // File descriptor access
  'zpty',         // Pseudo-terminal execution
  'ztcp', 'zsocket',  // Network exfiltration
  'mapfile',      // Dangerous builtin
  'zf_rm', 'zf_mv', 'zf_ln', 'zf_chmod', 'zf_chown',  // Bypass normal commands
])
```

### Shell-Quote Vulnerability Patches

**HackerOne #3482049 -- Malformed Token Injection:**

The `shell-quote` library silently drops unterminated quotes, allowing payload hiding:

```typescript
function hasMalformedTokens(command, parsed) {
  // Check for unterminated quotes
  let doubleCount = 0, singleCount = 0
  for (let i = 0; i < command.length; i++) {
    const c = command[i]
    if (c === '\\' && !inSingle) { i++; continue }
    if (c === '"' && !inSingle) doubleCount++
    else if (c === "'" && !inDouble) singleCount++
  }
  if (doubleCount % 2 !== 0 || singleCount % 2 !== 0) return true

  // Check for unbalanced braces in tokens
  for (const entry of parsed) {
    if (typeof entry !== 'string') continue
    if ((entry.match(/{/g) || []).length !== (entry.match(/}/g) || []).length) return true
  }
  return false
}
```

**Shell-Quote Single Quote Bug:**

`shell-quote` incorrectly treats `\` as an escape character inside single quotes. In bash, single quotes preserve ALL characters literally -- no escapes. The pattern `'\' <payload> '\'` hides the payload from security checks:

```typescript
function hasShellQuoteSingleQuoteBug(command) {
  // Detects: odd trailing backslashes before single quotes
  // which shell-quote interprets as escaped quotes
  // but bash interprets as quote boundaries
  if (backslashCount > 0 && backslashCount % 2 === 1) return true
  if (backslashCount > 0 && backslashCount % 2 === 0 &&
      command.indexOf("'", i + 1) !== -1) return true
}
```

### Safe Wrapper Stripping

Before permission matching, safe wrappers are stripped from commands:

```typescript
const SAFE_WRAPPER_PATTERNS = [
  // timeout: allowlist [A-Za-z0-9_.+-] prevents $(id) injection
  /^timeout\s+(?:flags)*\d+[smhd]?\s+/,
  /^time\s+(?:--\s+)?/,
  /^nice(?:\s+-n\s+-?\d+|\s+-\d+)?\s+(?:--\s+)?/,
  /^stdbuf(?:\s+-[ioe][LN0-9]+)+\s+(?:--\s+)?/,
  /^nohup\s+(?:--\s+)?/,
]
```

Critical security notes:
- Uses `[ \t]` not `\s` -- `\s` matches newlines, which would strip the wrapper from one line and leave a different command on the next
- `(?:--[ \t]+)?` consumes the wrapper's own `--` separator

### Safe Environment Variable Pattern

```typescript
const ENV_VAR_PATTERN = /^([A-Za-z_][A-Za-z0-9_]*)=([A-Za-z0-9_./:-]+)[ \t]+/
```

Only matches safe characters in values -- prevents `$()`, backticks, semicolons in env var assignments.

---

## Unicode Attack Prevention

### Threat: ASCII Smuggling (HackerOne #3086545)

Invisible Unicode characters (Tag characters, format controls, private use areas) can hide malicious instructions that are invisible to human reviewers but interpreted by the model.

### Sanitization Strategy

```typescript
function partiallySanitizeUnicode(prompt) {
  let current = prompt
  const MAX_ITERATIONS = 10

  while (current !== previous && iterations < MAX_ITERATIONS) {
    // NFKC normalization (handles composed character sequences)
    current = current.normalize('NFKC')

    // Primary: strip dangerous Unicode property classes
    current = current.replace(/[\p{Cf}\p{Co}\p{Cn}]/gu, '')
    // Cf = Format characters (zero-width joiners, directional marks)
    // Co = Private Use characters
    // Cn = Unassigned/Noncharacters

    // Fallback: explicit character ranges
    current = current
      .replace(/[\u200B-\u200F]/g, '')   // Zero-width spaces, LTR/RTL marks
      .replace(/[\u202A-\u202E]/g, '')   // Directional formatting
      .replace(/[\u2066-\u2069]/g, '')   // Directional isolates
      .replace(/[\uFEFF]/g, '')          // Byte order mark
      .replace(/[\uE000-\uF8FF]/g, '')   // Private use area
  }
  return current
}
```

Recursive -- also sanitizes nested data structures (arrays, objects).

---

## Secret Scanning Patterns

Gitleaks-style regex patterns for detecting secrets before upload:

### Cloud Providers

```
AWS Access Key:   \b((?:A3T[A-Z0-9]|AKIA|ASIA|ABIA|ACCA)[A-Z2-7]{16})\b
GCP API Key:      \b(AIza[\w-]{35})(?:[\x60'"\\s;]|\\[nr]|$)
Azure Client:     ([a-zA-Z0-9_~.]{3}\dQ~[a-zA-Z0-9_~.-]{31,34})
DigitalOcean PAT: \b(dop_v1_[a-f0-9]{64})
```

### AI APIs

```
Anthropic:    \b(sk-ant03-[a-zA-Z0-9_\-]{93}AA)
OpenAI:       \b(sk-(?:proj|svcacct|admin)-...)
HuggingFace:  \b(hf_[a-zA-Z]{34})
```

### Version Control

```
GitHub PAT:          ghp_[0-9a-zA-Z]{36}
GitHub Fine-Grained: github_pat_\w{82}
GitHub OAuth:        gho_[0-9a-zA-Z]{36}
GitLab PAT:          glpat-[\w-]{20}
```

### Communication

```
Slack Bot:   xoxb-[0-9]{10,13}-[0-9]{10,13}[a-zA-Z0-9-]*
Slack User:  xox[pe](?:-[0-9]{10,13}){3}-[a-zA-Z0-9-]{28,34}
Twilio:      SK[0-9a-fA-F]{32}
```

### Dev Tooling

```
NPM Token:    \b(npm_[a-zA-Z0-9]{36})
PyPI:         pypi-AgEIcHlwaS5vcmc[\w-]{50,1000}
Databricks:   \b(dapi[a-f0-9]{32}(?:-\d)?)
Hashicorp TF: [a-zA-Z0-9]{14}\.atlasv1\.[a-zA-Z0-9\-_=]{60,70}
```

### Payment

```
Stripe:  \b((?:sk|rk)_(?:test|live|prod)_[a-zA-Z0-9]{10,99})
Shopify: shpat_[a-fA-F0-9]{32}
```

### Private Keys

```
-----BEGIN[ A-Z0-9_-]{0,100}PRIVATE KEY(?: BLOCK)?-----[\s\S-]{64,}?-----END
```

Key design: **never logs matched secret values** -- returns only rule ID and human-readable label.

---

## Shell Escaping

### Safe Shell Quoting

```typescript
function quote(args) {
  const result = tryQuoteShellArgs([...args])
  if (result.success) return result.quoted

  // Lenient fallback for edge cases
  const stringArgs = args.map(arg => {
    if (arg === null || arg === undefined) return String(arg)
    const type = typeof arg
    if (type === 'string' || type === 'number' || type === 'boolean') return String(arg)
    return jsonStringify(arg)  // Fallback for unsupported types
  })
  return shellQuoteQuote(stringArgs)
}
```

**Critical warning**: Never use `JSON.stringify` for shell quoting. JSON uses double quotes which don't prevent command substitution:
```bash
# JSON.stringify(['echo', '$(whoami)']) produces:
"echo" "$(whoami)"
# Bash EXECUTES the $(whoami) substitution inside double quotes!
```

---

## Applying These Patterns

### Building a Secure AI Tool Execution System

1. **Validate DNS-resolved IPs, not hostnames** -- SSRF guards must check after resolution to prevent DNS rebinding
2. **Allow loopback but block private ranges** -- local dev needs `127.0.0.1`, but `10.x.x.x` and `169.254.x.x` (cloud metadata) must be blocked
3. **Strip safe wrappers before permission checks** -- `timeout 5s ls` should be evaluated as `ls`, but use `[ \t]` not `\s` to prevent cross-line attacks
4. **Detect shell-quote library bugs** -- the library has known issues with single quotes and unterminated strings; add explicit checks
5. **Block Zsh-specific attack vectors** -- `zmodload`, `ztcp`, `zsocket`, `zpty` are not caught by standard bash security
6. **Sanitize Unicode iteratively** -- NFKC normalization can produce new format characters that need stripping; loop until stable
7. **Scan for secrets before any upload** -- use specific regex patterns per provider, never log matched values
8. **Implement permission denial circuit breakers** -- after N consecutive denials, stop prompting to prevent infinite loops
9. **Environment variable values need character allowlists** -- `=([A-Za-z0-9_./:-]+)` prevents injection via env var assignments
