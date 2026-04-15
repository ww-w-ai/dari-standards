# CC Settings Design Guide

> WHY: Setting `allow: ["*"]` in Claude Code's settings.json automatically approves every tool execution without confirmation.
> Reading `.env`, running `rm -rf`, and `git push --force` can all execute instantly without user consent.
> Conversely, if the configuration is too restrictive, the agent cannot perform even basic file reads and productivity plummets.
> You must understand CC's permission model where deny always takes precedence over allow, and design a balance of precise allow and explicit deny.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-006 | In the permissions field of settings.json, deny takes precedence over allow. If a pattern matches deny, it is blocked regardless of allow state | CC_OFFICIAL | Claude Code official docs -- Permissions |
| E-CC-007 | CC supports three hook types: SessionStart, PreToolUse, PostToolUse. JSON output on stdout from a hook script is injected into the agent context via hookSpecificOutput.additionalContext | CC_OFFICIAL | Claude Code official docs -- Hooks |
| E-CS-001 | hooks.json schema -- each event array entry supports matcher and once fields, plus a hooks array of {type, command, timeout} objects | CC_SCHEMA | hooks.json schema definition |
| E-CS-002 | settings.json structure -- composed of permissions.allow, permissions.deny arrays and hooks object | CC_SCHEMA | settings.json schema definition |

## Scope

- paths: `.claude/settings.json`, `.claude/settings.local.json`
- target: All tasks related to creating or reviewing CC configuration files

## 1. Precise Allow -- Command-Level Granularity

Describe allowed tools and commands as specifically as possible. Wildcard allows such as `Bash(*)` are prohibited.

Use individual command-level granularity such as `Bash(pnpm test:*)`, `Bash(git status)`, `Bash(git log:*)` so the agent performs only the required tasks and requests user confirmation for everything else.

### CONSTRAINT

- Using `Bash(*)`: the agent can execute arbitrary shell commands -- destructive operations like `rm -rf` or information exfiltration via `curl` can run without confirmation
- Using `allow: ["*"]`: all tools run without approval, completely removing the security boundary

### Good

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Bash(pnpm lint:*)",
      "Bash(pnpm build)",
      "Bash(git status)",
      "Bash(git log:*)",
      "Bash(git diff:*)",
      "Read",
      "Grep",
      "Glob"
    ]
  }
}
```

### Bad

```json
{
  "permissions": {
    "allow": ["*"]
  }
}
```

-- A blanket allow permits destructive operations such as `rm -rf /`, `git push --force origin main` to run without confirmation.

## 2. Explicit Deny -- Blocking Unrecoverable Actions

Explicitly list unrecoverable actions in the deny list. In CC, deny always takes precedence over allow (E-CC-006).

Register `.env` access, `rm -rf`, `git push --force`, `git reset --hard`, and secret-file access in deny so that dangerous operations remain blocked even if allow is accidentally configured too broadly.

### CONSTRAINT

- Missing deny list: no defense line against dangerous commands inadvertently permitted by a broad allow
- `.env` not blocked: the agent accesses sensitive information like API keys, DB passwords -- security incident
- `push --force` not blocked: remote history is destroyed, causing the entire team to lose work

### Good

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf:*)",
      "Bash(git push --force:*)",
      "Bash(git reset --hard:*)",
      "Bash(git push origin main)",
      "Bash(git push origin develop)",
      "Read(.env*)",
      "Read(**/credentials*)",
      "Read(**/secrets*)",
      "Write(.env*)",
      "Edit(.env*)"
    ]
  }
}
```

### Bad

```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Read",
      "Grep"
    ]
  }
}
```

-- Only allow, no deny. If the user accidentally approves an out-of-scope operation, there is no defense line.

## 3. PreToolUse Hook -- Pre-Execution Validation

Insert validation logic just before tool execution to prevent architecture-violating file edits and pushes to protected branches before they happen.

CC's PreToolUse hook invokes a script before tool execution (E-CC-007).
If the script exits abnormally (exit 1), the tool execution is canceled.

### CONSTRAINT

- No PreToolUse configured: architecture-layer-violating edits and direct pushes to protected branches are only discovered after execution -- rollback cost
- No timeout: if a hook script hangs indefinitely, the entire agent workflow is blocked

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/guard-protected-branch.sh",
            "timeout": 3000
          }
        ]
      }
    ]
  }
}
```

## 4. PostToolUse Hook -- Automatic Post-Execution Processing

Immediately after tool execution completes, automatically apply code formatting, lint checks, import sorting, etc.

CC's PostToolUse hook invokes a script after the tool execution completes (E-CC-007).
Use the `matcher` field to target specific tools (E-CS-001).

### CONSTRAINT

- No PostToolUse configured: code generated by the agent does not match the project's formatting rules -- manual formatting required each time
- No graceful degradation applied: if hook-script failures block the agent's main work, productivity drops

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/package-validator.sh $FILE_PATH",
            "timeout": 5000
          }
        ]
      },
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write $FILE_PATH",
            "timeout": 5000
          }
        ]
      }
    ]
  }
}
```

## 5. Per-Environment Settings

Configure different permission levels for development, staging, and production environments.

In production, additionally restrict write-capable tools including Write/Edit.
`settings.local.json` allows personal customization, but the deny list must be maintained.

### CONSTRAINT

- No environment separation: a loose development configuration is applied as-is in production -- incidents like direct production DB manipulation
- Allowing Write in production: the agent directly modifies production configuration files -- service outage risk

## Hook Script Patterns

CC's hook system (E-CC-007) runs scripts at three points: SessionStart, PreToolUse, and PostToolUse.
With proper design, you can achieve automatic context loading, code-quality automation, and architecture protection.

### Hook Types and Timeouts

| Hook | Timing | Recommended Timeout | Use |
|------|--------|:-------------------:|-----|
| SessionStart | Once at session start | 5s | Context loading, environment checks |
| PreToolUse | Just before tool execution | 3s | Input validation, access blocking |
| PostToolUse | Immediately after tool execution | 5s | Formatting, linting, post-processing |

### SessionStart Hook -- Automatic Context Loading

Collect project state at session start and auto-inject it into the agent context.

```json
{
  "hooks": {
    "SessionStart": [
      {
        "once": true,
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/scripts/session-context.sh",
            "timeout": 5000
          }
        ]
      }
    ]
  }
}
```

`session-context.sh` pattern:

```bash
#!/bin/bash
# Collect project state and pass it to the agent
BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
LAST_COMMIT=$(git log -1 --format="%h %s" 2>/dev/null || echo "none")

# JSON output -> injected into the agent via hookSpecificOutput.additionalContext
cat <<EOF
{
  "hookSpecificOutput": {
    "additionalContext": "Current branch: ${BRANCH}, Latest commit: ${LAST_COMMIT}"
  }
}
EOF
exit 0
```

### JSON Output Protocol

If a hook script emits JSON to stdout, CC parses it and injects it into the agent context (E-CC-007).

```json
{
  "hookSpecificOutput": {
    "additionalContext": "Context string to deliver to the agent"
  }
}
```

- `additionalContext`: injected as system context into the agent's next response
- Non-JSON stdout output is ignored
- stderr output is recorded for debugging

### Script Path Conventions

| Location | Purpose |
|----------|---------|
| `${CLAUDE_PLUGIN_ROOT}/scripts/` | Shared scripts provided by the plugin |
| `.claude/hooks/` | Project-specific custom scripts |

- Reference plugin scripts via the `${CLAUDE_PLUGIN_ROOT}` environment variable
- Reference project scripts with a relative path (`.claude/hooks/`)
- All scripts require execute permission (`chmod +x`)

### Graceful Degradation on Failure

**Scope**: PostToolUse and SessionStart hooks. PreToolUse hooks may intentionally block (exit 1).

Even if a hook script fails, it should not block the agent's main work.

```bash
#!/bin/bash
# Always exit 0 -- script failure must not block agent work
prettier --write "$1" 2>/dev/null || true
exit 0
```

Principles:
- All hook scripts exit with `exit 0`
- Absorb external tool failures with `|| true`
- When a timeout is exceeded, CC force-terminates the script -- main work continues even then
- Preserve hook failure logs for debugging but never interrupt the user's workflow

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| Deny list present | deny contains at least 3 dangerous operations | Required |
| Allow granularity | `Bash(*)` or `allow: ["*"]` not used | Required |
| .env protection | Access to `.env`-related files is in deny | Required |
| Destructive git blocked | `push --force`, `reset --hard`, etc. are in deny | Required |
| Hook configuration | At least one PreToolUse or PostToolUse hook | Recommended |
| Secret protection | Access to credentials, secrets, tokens files blocked | Recommended |
| SessionStart hook | Automatic context loading configured at session start | Recommended |

## Checklist

- [ ] Is there no blanket allow such as `allow: ["*"]` or `Bash(*)`?
- [ ] Does the allow list enumerate only the specific commands needed?
- [ ] Does the deny list include destructive git commands (`push --force`, `reset --hard`)?
- [ ] Does the deny list include access to `.env` and secret files?
- [ ] Does the deny list include destructive shell commands such as `rm -rf`?
- [ ] Are direct pushes to protected branches (main, develop) blocked?
- [ ] Is pre-execution validation via PreToolUse hook configured?
- [ ] Is code formatting/linting automated via PostToolUse hook?
- [ ] Is automatic context loading at session start configured via SessionStart hook?
- [ ] Is graceful degradation (exit 0, || true) applied in hook scripts?
- [ ] Are stricter restrictions applied in the production environment?

## Exceptions

- Initial project setup: `Bash(*)` may be temporarily allowed during scaffolding -- must be refined as soon as setup completes
- CI/CD environments: automation pipelines are managed with separate service-account permissions -- not the target of settings rules
- Local-only settings (`settings.local.json`): personal customization is allowed -- but the deny list must be maintained

## DEPENDS

- `rule-writing.md` -- relationship between rule application and settings permissions
- `agent-design.md` -- double-defense between agent allowed_tools design and settings deny
