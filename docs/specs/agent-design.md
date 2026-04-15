# CC Agent Design Guide

> WHY: Claude's agents have access to every tool by default unless explicitly restricted.
> CC recognizes files at `.claude/agents/{name}.md` as agents; they declare model and allowed_tools in frontmatter and are invoked via subagent_type [E-CC-005].
> Without concern separation, a code-analysis agent could modify files, producing unpredictable side effects.
> Bundling multiple concerns into one agent causes conflicts with specialized agents, making results untrustworthy [E-EM-005].
> Without applying least privilege to AI agents, unintended system changes occur [E-AD-003].

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-005 | `.claude/agents/{name}.md` path recognition, model/allowed_tools frontmatter, subagent_type invocation | CC_OFFICIAL | Claude Code official docs -- Agents |
| E-AD-003 | Least-privilege principle for AI agents -- allow only necessary tools to prevent unintended changes | INDUSTRY_STD | AI agent security best practices |
| E-EM-005 | 1 Agent = 1 Concern principle -- single-concern agents produce higher quality and more reliable results than multi-concern agents | EMPIRICAL | dari team internal experience |

## Scope

- paths: `.claude/agents/`
- target: All tasks related to designing new CC agents or reviewing existing agents

## 1. 1 Agent = 1 Concern

Dedicate each agent to exactly one concern [E-EM-005].

Separate DI wiring verification, security vulnerability detection, license compliance checks, etc. into independent agents. If one agent handles "code quality + security + architecture", the analytical depth in each area becomes shallow and conflicts with specialized agents.

### CONSTRAINT

- Multi-concern agent: if `general-reviewer` handles code style, security, and architecture, its judgments conflict with specialized agents, and the user cannot decide which result to trust
- Responsibility duplication: if two agents analyze the same file from the same perspective, they produce contradictory results -- one should be removed or the concerns redistributed

### Good

```markdown
# .claude/agents/di-wiring-auditor.md
-- Only the mismatch between DI container registration and actual injection usage

# .claude/agents/license-checker.md
-- Only license compatibility of dependency packages

# .claude/agents/naming-auditor.md
-- Only naming-convention compliance
```

### Bad

```markdown
# .claude/agents/general-reviewer.md
-- Handles code style + security vulnerabilities + architecture violations + performance analysis
-- 4 concerns mixed into one agent, leading to shallow analysis in every area
```

-- Impossible to judge which concern failed. Modifying one area requires redesigning the entire agent.

## 2. Minimize allowed_tools

Grant each agent only the minimum tools required for its task [E-AD-003].

CC recognizes the `allowed_tools` field in the agent frontmatter and restricts tool access at runtime [E-CC-005]. For read-only analysis agents, grant only `Read`, `Grep`, `Glob`. Include `Write`, `Edit`, `Bash` only when code generation or modification is the agent's explicit purpose.

> **Note**: The agent frontmatter uses `allowed_tools` (underscore) by CC agent convention [E-CC-005]. This differs from skill frontmatter's `allowed-tools` (hyphen). Be careful not to confuse them.

### CONSTRAINT

- Granting all tools: if a review agent has `Write` and `Edit`, it can modify code beyond analysis -- unintended file changes and debugging costs
- Unrestricted `Bash` access: the agent executes arbitrary shell commands, producing unpredictable side effects like file deletion, network requests, or system state changes

### Good

```yaml
---
name: di-wiring-auditor
model: sonnet
allowed_tools:
  - Read
  - Grep
  - Glob
---
```

-- Read-only analysis, so only 3 tools allowed. Code modification not possible.

### Bad

```yaml
---
name: general-reviewer
model: opus
allowed_tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
---
```

-- Despite being for review, Write/Edit/Bash are included, so the agent can directly modify code during review. Violates least privilege [E-AD-003].

## 3. Standardize Output Format

Unify agent output into structured formats such as Markdown tables, checklists, or JSON.

Free-form text is hard to parse or post-process by other agents/skills. Specifying the output format in the agent definition ensures a consistent result structure regardless of execution count.

### CONSTRAINT

- Free-form output: the result structure changes each run, making pipeline parsing impossible. A human must manually read results every time
- Undefined format: multiple runs of the same agent cannot be compared -- improvement cannot be tracked

### Good

```markdown
## Output Format

| Service | Registration | Usage | Status |
|---------|-------------|-------|--------|
| `UserRepository` | `di/repositories.ts:12` | `services/auth.ts:5` | OK |
| `LogService` | `di/services.ts:8` | None | UNUSED |
| `CacheManager` | None | `services/data.ts:23` | MISSING |
```

### Bad

```
UserRepository is correctly registered and used in auth.ts.
LogService appears registered but not used anywhere.
CacheManager is not registered but referenced in data.ts, which may cause issues.
```

-- Free-text narrative cannot be auto-parsed, and multiple run results cannot be compared.

## 4. Model Selection Criteria

Specify a model appropriate to the task complexity in the `model` field of the frontmatter [E-CC-005].

| Complexity | Model | Suitable Tasks |
|------------|-------|----------------|
| Simple pattern matching | haiku | Code style checks, naming convention checks, file structure checks |
| Code analysis | sonnet | DI wiring verification, dependency analysis, test coverage review |
| Architecture judgment | opus | Design decisions, refactoring strategy, complex problem solving |

### CONSTRAINT

- Overusing opus: using the top-tier model for simple pattern matching such as naming rules wastes cost and increases response latency
- Misusing haiku: using a lightweight model for architecture judgment or design trade-off analysis greatly degrades judgment quality -- results untrustworthy

## 5. Timeout and Failure Handling

Clearly define each agent's execution time limit and behavior on failure.

Infinite execution and silent failure (returning empty results) are not permitted. If an agent terminates with an error, it must return the partial results collected up to that point and explicitly state the cause of failure.

### CONSTRAINT

- No timeout: in a large codebase the agent runs indefinitely, blocking the entire session -- no other work can proceed
- Silent failure: returning an empty result on error leads the user to misread it as "no issues" -- hidden problems

### Good

```markdown
## Failure Handling
- If target files exceed 1000, analyze only the top 500 and mark the rest as "unanalyzed"
- On file read failure, skip the file and add it to an error list
- Include "analysis scope" and "skipped file count" in the final result
```

### Bad

```markdown
## Execution
1. Analyze the entire src/ directory.
```

-- No file count limit, no failure handling. Could run indefinitely on tens of thousands of files or silently fail.

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| Concern stated | Agent description clearly states a single concern [E-EM-005] | Required |
| allowed_tools restricted | No wildcards (`*`); only necessary tools listed [E-AD-003] | Required |
| Output format defined | Result format (table/checklist/JSON) specified | Required |
| Prompt clarity | Agent prompt includes specific operational scope and instructions | Required |
| Model specified | Frontmatter selects a model appropriate to task complexity (haiku/sonnet/opus) [E-CC-005] | Recommended |
| Failure handling | Timeout and error behavior defined | Recommended |

## Good Example

````markdown
---
name: di-wiring-auditor
model: sonnet
allowed_tools:
  - Read
  - Grep
  - Glob
---

# DI Wiring Auditor

## Role
Validates consistency of Dependency Injection (DI) configuration. Detects mismatches between registered services and actual usage sites.

## Execution Instructions
1. Collect `src/di/**/*.ts` files via `Glob`
2. Extract service registration syntax from each file (`Grep`)
3. Cross-reference injection usages across `src/` (`Grep`)
4. Identify services that are registered but unused, and used but unregistered

## Output Format

| Service | Registration | Usage | Status |
|---------|-------------|-------|--------|
| `UserRepository` | `di/repositories.ts:12` | `services/auth.ts:5` | OK |
| `LogService` | `di/services.ts:8` | None | UNUSED |
| `CacheManager` | None | `services/data.ts:23` | MISSING |

## Failure Handling
- If target files exceed 500, prioritize files related to the di/ directory
- On file read failure, skip and add a "Skipped files" section to the final result
````

## Bad Example

```yaml
---
name: general-reviewer
model: opus
allowed_tools:
  - Read
  - Write
  - Edit
  - Bash
  - Grep
  - Glob
---
```

```markdown
# General Reviewer

Comprehensively reviews code quality, security vulnerabilities, and architecture compliance.
Detects every code-style issue, security vulnerability, and architecture violation, and writes fix proposals.
```

Problems with the above Bad example:
- **Multiple concerns** -- code style + security + architecture handled by one agent, conflicting with specialized agents [E-EM-005]
- **Overusing opus** -- code-style checks are fine with haiku, but the top-tier model is used -- wasted cost
- **All tools granted** -- Write/Edit/Bash included, so the agent can modify code beyond review [E-AD-003]
- **No output format** -- result structure differs per run, making parsing/comparison/automation impossible
- **No failure handling** -- risk of infinite execution or silent failure on large codebases

## Checklist

- [ ] Does the agent handle only a single concern? [E-EM-005]
- [ ] Does allowed_tools contain only the minimum necessary tools? [E-AD-003]
- [ ] For read-only analysis, are `Write`, `Edit`, `Bash` excluded?
- [ ] Is the model in frontmatter appropriate to the task complexity? [E-CC-005]
- [ ] Is the output format defined in a structured form (table/checklist/JSON)?
- [ ] Is the prompt specific and does it clearly limit the agent's operational scope?
- [ ] Are timeout and failure behavior defined?
- [ ] Does the agent's concern not overlap with other agents'?

## Exceptions

- Generic helper agents: may be used temporarily during prototyping before concern separation -- must be split into single-concern agents after stabilization
- Pipeline orchestrators: meta-agents that compose multiple specialized agents do not perform analysis themselves and only handle invocation -- exempt from the 1 Concern rule
- Solo projects: the number of agents may be reduced, but the allowed_tools minimization principle must be maintained

## DEPENDS

- `skill-design.md` -- role distinction between skills and agents (skills are invoked explicitly by the user; agents run automatically in the background)
- `settings-design.md` -- relationship between agent allowed_tools and global permissions settings
