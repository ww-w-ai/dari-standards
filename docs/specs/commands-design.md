# CC Commands Design Guide

> WHY: Claude does not distinguish one-shot tasks from complex workflows.
> CC auto-recognizes Markdown files at `.claude/commands/{name}.md`, invokes them via `/name`, and passes arguments via `$ARGUMENTS` [E-CC-004].
> Without maintaining the simplicity of commands that operate as single files without frontmatter,
> branching/looping logic creeps in, making debugging difficult and blurring the boundary with skills.
> Conversely, turning simple lookups into skills adds unnecessary frontmatter management and directory-structure complexity [E-EM-006].

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-004 | `.claude/commands/{name}.md` path recognition, `/name` invocation, `$ARGUMENTS` argument delivery, frontmatter unnecessary | CC_OFFICIAL | Claude Code official docs -- Commands |
| E-EM-006 | Boundary principle: tasks expressible with a single verb are commands; complex workflows are skills | EMPIRICAL | dari team internal experience |

## Scope

- paths: `.claude/commands/`
- target: All tasks related to creating new CC command files or reviewing existing commands

## 1. One-Shot Action = Command

A command is used for one-shot tasks that end with execution-result-termination.

When CC recognizes a `.md` file in the `.claude/commands/` directory, the filename becomes the command name [E-CC-004]. Tasks requiring state, loops, or branching must be converted to skills instead of commands [E-EM-006].

### CONSTRAINT

- Implementing branching/loops in a command: conditional branches in a single `.md` file sharply increase debugging difficulty and lose the command's core advantage of simplicity
- Implementing one-shot tasks as skills: adds unnecessary management overhead (YAML frontmatter, allowed-tools declaration, directory structure), reducing overall team productivity

### Good

```markdown
# .claude/commands/check-env.md

Check and report the current development environment state.

## Execution
1. Check Node.js version
2. Check package manager version
3. Check DB connection state
4. Output results as a table
```

### Bad

```markdown
# .claude/commands/setup-and-verify.md

Set up the environment, auto-fix any issues found, and re-verify after fixing.

## Execution
1. Check the environment
2. If issues are found:
   a. Attempt auto-fix
   b. Search for alternatives if fix fails
3. Re-verify
4. Report to user if still failing
```

-- Setup, fix, and verify (3 actions) + conditional branching + re-verification loop mixed into a single command. Should be converted to a skill.

## 2. Command vs Skill Boundary

A command is a task expressible with a single verb [E-EM-006].

`/assign-me` (assign), `/daily-standup` (generate), `/check-env` (check) -- each explainable with one verb. If multiple verbs are needed ("analyze, compare, and generate a report"), it is skill territory. If the name contains "and", it is likely not a single action.

### CONSTRAINT

- Boundary confusion: putting multiple verbs into one command like `/review-and-deploy` requires branching logic for handling deployment when review fails, inevitably exceeding command scope
- Over-separation: turning simple lookups like `/check-env` into skills adds only frontmatter and directory management overhead without benefit

### Good

```
/assign-me    --> assign (1 verb)
/daily-standup --> generate (1 verb)
/check-env    --> check (1 verb)
```

### Bad

```
/review-and-deploy --> review + deploy (2 verbs) -- should be converted to a skill
/full-cycle       --> analyze + test + build + deploy (4 verbs) -- a pipeline skill
```

## 3. Keep Arguments Simple

A command receives all arguments as a single string via `$ARGUMENTS` [E-CC-004].

When CC invokes `/name argument-value`, "argument-value" is passed to `$ARGUMENTS`. Natural-language parsing within the prompt body is appropriate. If CLI-level parsing like `--flag` or `--option=value` is needed, convert to a skill.

### CONSTRAINT

- Complex argument parsing in a command: putting flag combinations and required/optional branching into the prompt sharply reduces readability and increases maintenance cost
- No guidance on missing arguments: if the command silently fails when the user runs it without `$ARGUMENTS`, usability drops significantly -- always include usage guidance

### Good

```markdown
## Input
- Issue key: $ARGUMENTS (e.g., DARI-123)

## Execution
1. If $ARGUMENTS is empty, output "Please provide an issue key. Example: /assign-me DARI-123" and terminate
2. Assign the issue
```

### Bad

```markdown
## Input
- --issue: issue key (required)
- --assignee: assignee (optional, default: me)
- --priority: priority change (optional)
- --label: add labels (multiple, comma-separated)
```

-- CLI-level option parsing exceeds command scope. Should be split into a skill or external script.

## 4. Single Prompt File

A command is self-contained in a single `.claude/commands/{name}.md` file [E-CC-004].

CC auto-recognizes Markdown files at this path, so no frontmatter or separate registration is needed. If auxiliary scripts are required, separate them into `.claude/hooks/` or `scripts/` directories.

### CONSTRAINT

- Multi-file configuration: if a command depends on auxiliary files, the self-containment of the single `.md` file breaks, causing failures when files are moved or paths change
- Wrong path placement: placing command files outside `.claude/commands/` prevents CC from recognizing them, making `/name` invocation impossible

## 5. Self-Describing Names

The command name alone must allow instant inference of what action it performs.

Because the filename becomes the `/name` invocation name [E-CC-004], abbreviations or ambiguous names increase the whole team's learning cost.

### CONSTRAINT

- Abbreviated names: `/am`, `/ds`, etc. cannot be guessed by new team members, forcing them to open the file each time -- increases learning cost
- Generic names: `/run`, `/do`, `/exec` etc. cannot convey what they execute from the name alone -- confusion grows as the command list expands

### Good

```
/assign-me      -- "assign to me" is evident from the name
/daily-standup   -- "daily standup" is evident from the name
/check-env       -- "check environment" is evident from the name
```

### Bad

```
/am    -- assign-me? add-member? impossible to guess
/ds    -- daily-standup? deploy-staging? impossible to guess
/run   -- completely unclear what it executes
```

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| File location | Complies with `.claude/commands/{name}.md` path [E-CC-004] | Required |
| Single action | No branching (`if/else`) or looping (`for each`) logic in the prompt [E-EM-006] | Required |
| Argument handling | When using `$ARGUMENTS`, purpose and example are specified [E-CC-004] | Required |
| Self-describing name | Command name intuitively describes the action | Required |
| Tool restraint | Uses only necessary tools; no Bash overuse | Recommended |
| Error guidance | Includes usage guidance for missing/invalid arguments | Recommended |

## Good Examples

### `/assign-me` -- Automatic Jira Issue Assignment

```
.claude/commands/assign-me.md
```

```markdown
Assign a Jira issue to me.

## Input
- Issue key: $ARGUMENTS (e.g., DARI-123)

## Execution
1. If $ARGUMENTS is empty, output "Please provide an issue key. Example: /assign-me DARI-123" and terminate
2. Check issue status via Jira API
3. Assign the issue to the current user
4. Output assignment result: "Assigned DARI-123 to {user}. Status: {status}"
```

### `/daily-standup` -- Daily Report Generation

```
.claude/commands/daily-standup.md
```

```markdown
Generate today's daily standup report.

## Execution
1. Query commits since yesterday with `git log --since="yesterday" --author=$(git config user.name)`
2. Extract work summary from commit messages
3. Check in-progress branch list (`git branch --list "feature/*"`)
4. Output in the following format:

### Daily Standup -- {today's date}
**Yesterday:**
- {summary based on commits}

**Today:**
- {based on in-progress branches}

**Blockers:**
- (manual input required)
```

## Bad Example

```
.claude/commands/review-and-deploy.md
```

```markdown
Review the code, run tests, and if there are no issues, deploy to staging.

## Execution
1. Check the list of changed files
2. For each file:
   a. Code style check
   b. Security vulnerability scan
   c. Test coverage check
3. If all checks pass:
   a. Build Docker image
   b. Deploy to staging server
   c. Run health check
4. On failure:
   a. Analyze failure cause
   b. Attempt auto-fix
   c. Roll back if unfixable
```

Problems with the above Bad example:
- **Multiple actions** -- review, test, deploy (3 verbs) combined into one [E-EM-006]. Each should be split into a separate command or the whole flow composed as a skill
- **Branching logic** -- "if all pass / on failure" conditional branches exist in the command. State-dependent branching is skill territory
- **Looping logic** -- "for each file" iteration included
- **Auto-fix attempt** -- a command that modifies code without user confirmation risks unintended changes
- **Unclear name** -- the "and" in `review-and-deploy` signals it is not a single action

## Checklist

- [ ] Can the command be expressed as a single action (one verb)? [E-EM-006]
- [ ] Does the file path follow `.claude/commands/{name}.md`? [E-CC-004]
- [ ] Can the action be instantly inferred from the command name alone?
- [ ] Is the prompt free of branching (`if/else`) or looping (`for each`) logic?
- [ ] When using `$ARGUMENTS`, are the purpose and example specified? [E-CC-004]
- [ ] Is usage guidance included for missing arguments?
- [ ] Are complex workflows split into skills? [E-EM-006]
- [ ] Does the command avoid destructive actions without user confirmation?

## Exceptions

- Conditional guidance messages: outputting "usage" when `$ARGUMENTS` is missing is error handling, not branching logic -- allowed in commands
- Multi-step read operations: sequential read operations like "query git log + generate summary" are not branching, so they can remain as commands
- Team-shared commands: subdirectories under `.claude/commands/` can separate team-shared from personal commands

## DEPENDS

- `skill-design.md` -- role distinction between commands and skills (commands are one-shot actions; skills are complex workflows)
