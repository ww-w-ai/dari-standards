# CC Skill Design Guide

> WHY: If Claude runs a skill without frontmatter, the tool scope cannot be restricted.
> Without an allowed-tools declaration, Write, Edit, and Bash are all permitted, allowing a read-only validation skill to modify code arbitrarily.
> If a skill changes code on its own judgment without a corresponding Rule, the judgment criterion is unclear and the result is unpredictable.
> Following the 1:1 Rule-Skill mapping principle creates a consistent quality loop: "add rule -> add skill -> automatic validation."

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-003 | CC recognizes 4 fields (name, description, triggers, allowed-tools) from SKILL.md YAML frontmatter. The user-invocable field supports direct `/skill-name` invocation | CC_OFFICIAL | Claude Code official docs -- Skills |
| E-EM-004 | Every validation skill must operate based on a corresponding Rule. A Skill without a Rule has unclear judgment criteria; a Rule without a Skill cannot be auto-validated | EMPIRICAL | dari team internal experience -- 1:1 Rule-Skill mapping principle |

## Scope

- paths: `.claude/skills/`
- target: All tasks related to creating or reviewing SKILL.md files in the CC skills directory

## 1. 1:1 Rule-Skill Mapping

Every validation Rule must have a corresponding Skill, and every validation Skill must reference a corresponding Rule.

If Rule `architecture.md` exists, skill `validate-architecture` corresponds (E-EM-004).
A Skill without a Rule means rule violations can only be found manually.
A Rule without a Skill means it cannot be tracked what the skill uses as judgment criteria.

Specify the reference in the SKILL.md body in the form `Corresponding rule: docs/specs/{rule-name}.md`.

### CONSTRAINT

- Skill without Rule: the skill makes judgments by its own criteria, producing different results per run -- if "optimization" criteria are not in a Rule, each skill applies different criteria
- Rule without Skill: rule violations can only be discovered manually -- without auto-validation, the rule gradually becomes dead letter

### Good

```
docs/specs/architecture.md          <->  skills/validate-architecture/SKILL.md
docs/specs/security.md              <->  skills/validate-security/SKILL.md
docs/specs/settings-design.md       <->  skills/validate-settings/SKILL.md
```

### Bad

```
docs/specs/architecture.md          <->  (no corresponding skill)
skills/auto-optimize/SKILL.md       <->  (no corresponding rule)
```

-- `architecture.md` violations can only be discovered manually. `auto-optimize` has no judgment basis, so results are unpredictable.

## 2. SKILL.md Frontmatter -- 4 Required Fields

Declare 4 fields in the YAML frontmatter: `name`, `description`, `triggers`, `allowed-tools`.

CC uses these 4 fields to recognize the skill and restrict the tool scope (E-CC-003).
Without frontmatter, CC does not recognize the skill. If the frontmatter is incomplete, tool-scope restriction does not work.

| Field | Role | Consequence if Missing |
|-------|------|------------------------|
| name | Skill unique identifier | CC cannot identify the skill |
| description | Summary of skill behavior | User cannot grasp the skill's purpose |
| triggers | Skill invocation trigger phrases | Cannot be invoked via natural-language matching |
| allowed-tools | List of tools the skill may use | All tools allowed -- violates least privilege |

### CONSTRAINT

- Missing frontmatter: CC does not recognize the skill, and `/skill-name` invocation fails
- Missing allowed-tools: all tools are allowed, and a read-only validation skill can execute Write/Edit

### Good

```yaml
---
name: validate-architecture
description: Detects import rule violations between Clean Architecture layers
triggers:
  - validate architecture
  - check architecture
allowed-tools:
  - Read
  - Grep
  - Glob
---
```

### Bad

```yaml
---
name: auto-optimize
description: Automatically optimizes code
triggers:
  - optimize
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - Bash
---
```

-- Write/Edit/Bash are included in allowed-tools, so a validation skill can arbitrarily modify code. No corresponding Rule, so the "optimization" criteria are unclear.

## 3. Input/Output Specification -- Input/Output Sections

Specify the inputs (target paths, configuration values, filters) the skill receives and the outputs (validation results, fix proposals, reports) it produces.

Include `## Input` and `## Output` sections in the SKILL.md body.
Describe defaults and exclusion patterns in Input, and result format (tables, checklists, JSON, etc.) in Output.

### CONSTRAINT

- Missing input specification: Claude determines the skill's execution scope arbitrarily -- searches the whole source tree or runs in the wrong directory
- Missing output specification: the result format differs each run, making post-processing automation impossible and result comparison impractical

### Good

```markdown
## Input
- Target directory: `src/` (default)
- Exclusion patterns: `**/*.test.ts`, `**/*.spec.ts`

## Output
Output validation results as a Markdown table:

| File | Violation | Severity |
|------|-----------|----------|
| `src/core/user.ts` | infrastructure layer import | ERROR |
| `src/application/auth.ts` | presentation layer import | ERROR |
```

### Bad

```markdown
Analyze the code and report the results.
```

-- Unclear what it receives as input and what format it outputs. Scope and format vary per run.

## 4. Single Responsibility -- One Skill, One Validation Task

Each skill performs only one validation or generation task.

If multiple rules are validated in one skill, identifying which validation failed becomes difficult and debugging time increases.
If composite validation is needed, create individual skills and invoke them sequentially via an orchestrator.

### CONSTRAINT

- Composite skill: running "architecture validation + security scan + lint check" in one skill makes it impossible to identify the cause of failure
- Excessive tool permissions: a composite skill must allow all tools, violating the least-privilege principle

### Good

```
skills/
  validate-architecture/SKILL.md   # Detects only architecture layer violations
  validate-security/SKILL.md       # Detects only security vulnerabilities
  validate-naming/SKILL.md         # Detects only naming convention violations
```

### Bad

```
skills/
  validate-all/SKILL.md            # Performs architecture + security + naming + lint together
```

-- If a single skill performs 4 validations, isolating which item failed is impossible. allowed-tools must also be excessively broad to cover all 4.

## 5. Execution Gate Protocol

Embed mandatory checkpoints in the skill execution flow so that AI does not skip verification depth.

Skills performing multi-step validation must include at least one execution gate. Gates use explicit blocking phrases ("Do not proceed") to enforce completeness.

Four gate types:
1. **Verification Matrix Gate**: Before proceeding, output a matrix containing every criteria item. Every row must include a Status value (PASS/NOT_APPLICABLE/SKIPPED/SHALLOW) and an Evidence summary (tools used, files searched, patterns matched). "Do not proceed until every cell is filled."
2. **Pre-Output Checklist**: Before writing the final report, verify completeness. "If any item is unchecked, go back and complete it."
3. **Schema Compliance Gate**: Verify that JSON output matches schema.json before persisting to `.ww-w-ai/standards/`.
4. **Inter-Skill Gate**: When an orchestration skill (e.g., /audit) runs multiple sub-skills sequentially, before proceeding to the next sub-skill verify that the current sub-skill's mandatory output matrix is fully complete (no empty Status or Evidence cells). "Do NOT proceed to the next skill until all steps are complete."

Detection patterns (for validate-cc):
- `"Do not proceed"` -- Verification Matrix Gate marker
- `"Mandatory Output"` -- Verification Matrix Gate header
- `"Pre-Output Checklist"` -- Pre-Output Checklist marker

### CONSTRAINT

- Missing gate: AI skips verification depth based on "efficiency" judgment -- criteria tables are treated as reference rather than specification (E-EM-009)
- Gate without "Do not proceed" phrasing: AI treats the gate as optional guidance, not a hard stop

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-EM-009 | Skills without execution gates allow AI to skip verification depth. /audit was confirmed to produce 60-70% depth despite complete criteria tables and templates | EMPIRICAL | dari team -- audit shallow-execution incident (2026-04-08) |
| E-EM-010 | Reporting PASS with 0 items checked is indistinguishable from NOT_APPLICABLE. "0 findings" without Status and Evidence columns disguises unexecuted validation as a clean result | EMPIRICAL | dari team -- audit status ambiguity analysis (2026-04-08) |

## 6. Verification Status Types

In a skill's mandatory output matrix, every verification category must report one of 4 status values. This prevents the ambiguity between "validation complete, clean" and "validation not performed" for "0 findings" (E-EM-010).

| Status | Meaning | Condition | Evidence Required |
|--------|---------|-----------|:-----------------:|
| PASS | Validation performed, no issues | Items checked > 0, findings = 0 | Yes -- tools used, files searched, patterns matched |
| NOT_APPLICABLE | No verification target exists | Target files/directories = 0 | Yes -- search attempted, 0 targets found |
| SKIPPED | Skill itself cannot execute | Plugin not installed, dependency missing | Yes -- reason for skipping |
| SHALLOW | Target resolution attempted but failed | Default path not found, fallback also failed | Yes -- attempted resolution steps |

### Key Distinction Between PASS and NOT_APPLICABLE

- **PASS (0 findings)**: "Searched 5 files for SQL injection patterns but found none." Evidence proves the validation was performed.
- **NOT_APPLICABLE**: "Searched for test files (*.test.*), found 0 files. No target to validate." Evidence proves the target's absence.

**PASS status with 0 items checked is invalid**. If there are no items to check, it must be one of NOT_APPLICABLE, SKIPPED, or SHALLOW.

### CONSTRAINT

- Reporting PASS without evidence: an unfalsifiable claim -- include a 1-line summary of tools, file count, and patterns
- Missing Status column: ambiguous whether "0 findings" is validation-complete clean or unvalidated
- SHALLOW without reason: impossible to judge whether the skill's target resolution is misconfigured or the project genuinely has no matching files

### Matrix Format

```
| Category | Status | Items | Pass | Warn | Fail | Evidence |
|----------|:------:|:-----:|:----:|:----:|:----:|----------|
| TODO/FIXME | PASS | 5 | 5 | 0 | 0 | Grep dari/lib/*.js, 5 files, pattern: TODO|FIXME |
| Tests | NOT_APPLICABLE | 0 | - | - | - | Glob *.test.*, 0 files found |
| Security | SKIPPED | - | - | - | - | dari-devtools plugin not installed |
| Architecture | SHALLOW | 0 | - | - | - | src/ not found, CLAUDE.md fallback: no layer definition |
```

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| SKILL.md exists | SKILL.md file exists in the skill directory | Required |
| 4 frontmatter fields | name, description, triggers, allowed-tools all present | Required |
| Corresponding Rule reference | Corresponding Rule file path specified in SKILL.md body | Required |
| allowed-tools restriction | Only necessary tools listed (no blanket allow) | Required |
| Input/Output specification | Input/Output sections present | Recommended |
| Reference implementation | Example execution result included | Recommended |
| Single responsibility | Performs one validation/generation task only | Recommended |
| Execution gate | SKILL.md contains "Do not proceed" or "Mandatory Output" or "Pre-Output Checklist" | Recommended |

## Good Example

```
skills/
  validate-settings/
    SKILL.md
```

```markdown
---
name: validate-settings
description: Validates that CC settings.json allow/deny configuration meets security standards
triggers:
  - validate settings
  - check settings
allowed-tools:
  - Read
  - Grep
  - Glob
---

# validate-settings

Corresponding rule: `docs/specs/settings-design.md`

## Input
- Target files: `.claude/settings.json`, `.claude/settings.local.json`
- Validation items: allow granularity, deny list presence, .env protection, destructive git blocking

## Output
Output validation results as a Markdown table:

| Item | Status | Description |
|------|--------|-------------|
| Allow granularity | PASS | `Bash(*)` not used |
| Deny list present | FAIL | deny contains 2 items -- at least 3 required |
| .env protection | PASS | `Read(.env*)` included in deny |

## Execution Logic
1. `Glob` to collect `.claude/settings*.json` files
2. Parse `permissions.allow` and `permissions.deny` from each file (`Read`)
3. Validate against the required patterns in `settings-design.md`
4. Output violations as a table
```

## Bad Example

```markdown
---
name: auto-optimize
description: Automatically optimizes code
triggers:
  - optimize
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
---

# auto-optimize

Analyzes code and automatically optimizes areas with weak performance.
Detects and fixes unnecessary re-renders, duplicate API calls, and inefficient loops.
```

Problems with the above Bad example:
- **No corresponding Rule** -- without a rule defining "optimization" criteria, the skill modifies code based on its own judgment with unclear criteria
- **Write/Edit allowed** -- code can be arbitrarily modified without a rule basis -- unintended behavioral changes occur
- **No Input/Output** -- unclear what it takes as input and what it outputs; results unpredictable
- **Composite responsibility** -- handling rendering + API calls + loop optimization in one skill makes failure-cause identification impossible

## Checklist

- [ ] Does the corresponding Rule file exist and is it referenced in the SKILL.md body?
- [ ] Does SKILL.md have YAML frontmatter with 4 fields (name, description, triggers, allowed-tools)?
- [ ] Does allowed-tools contain only the minimum necessary tools?
- [ ] Are the triggers specific and non-conflicting with other skills?
- [ ] Does the Input section specify target paths, defaults, and exclusion patterns?
- [ ] Does the Output section specify the result format (table, checklist, JSON, etc.)?
- [ ] Is a reference implementation (example execution result) included?
- [ ] Does each skill perform only one validation/generation task?
- [ ] Is there a process to update the corresponding Skill when the Rule is added/modified?
- [ ] Does the skill include at least one execution gate (Verification Matrix, Pre-Output Checklist, Schema Compliance, Inter-Skill)?
- [ ] Does the mandatory output matrix include Status and Evidence columns?
- [ ] Is PASS with 0 items checked explicitly prohibited (use NOT_APPLICABLE or SHALLOW)?

## Exceptions

- Utility skills (daily-standup, git-summary, etc.): their purpose is information lookup/generation, not code modification, so they can be used independently without a corresponding Rule
- Prototype skills: may start without Input/Output specifications during initial development -- addition is required after stabilization
- External tool wrappers (Jira, Slack integrations): triggers may be named after external tools; exempt from 1:1 Rule mapping
- Methodology meta-rules (design guides) are design guidance and are exempt from 1:1 mapping with auto-validation skills. Validation is performed by the dari-standards plugin's validate/audit skills
- Complex workflow skills (Discovery, bypass-pdca, etc.) orchestrate multiple steps and are structurally exempt from the single-responsibility principle and the allowed-tools minimization
- Output persistence: validation skills may include Write in allowed-tools solely to save results to the `.ww-w-ai/standards/{skill}/` directory. Write must not be used to modify project source code.
- Read-only system queries: validation skills may include Bash in allowed-tools solely for read-only system queries (git log, git branch, wc, etc.). Bash must not be used for file modification or writing operations.

## DEPENDS

- `rule-writing.md` -- authoring standards for the rule corresponding to the skill
- `agent-design.md` -- role distinction between agents and skills (agents run automatically in the background; skills are explicitly invoked by the user)
