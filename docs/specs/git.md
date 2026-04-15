# Git Safety Rules

> WHY: By default, Claude can execute git commands without confirmation via the Bash tool [E-CC-010].
> Direct push to a protected branch disrupts the CI/CD pipeline and propagates conflicts into team members' branches.
> Force push destroys remote history irreversibly, undermining the entire team's work base.
> Committing without Conventional Commits [E-IS-008] eliminates change traceability.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-008 | Conventional Commits commit message standard | INDUSTRY_STD | conventionalcommits.org v1.0.0 |
| E-CC-010 | CC's behavior of executing git commands through the Bash tool | CC_OFFICIAL | Claude Code official docs -- default system prompt |

## Scope

- paths: all Git repositories
- target: Every `git` command Claude executes via the Bash tool

## 1. Protected Branches

`main`, `master`, and `develop` branches are protected and direct modification is prohibited.

| Operation | Permitted | Reason |
|-----------|:---------:|--------|
| Direct commit | Forbidden | Work on feature branches and merge via PR |
| Direct push | Forbidden | The user must perform it directly |
| Force push | Strictly forbidden | Remote history unrecoverable |
| Branch deletion | Strictly forbidden | Entire team loses work base |
| Checkout (read) | Allowed | For diff comparison and code inspection |

### CONSTRAINT

- Direct push to protected branch: history team members depend on changes without notice, causing CI/CD pipeline failures and branch conflicts
- Force push: remote history is destroyed, causing all team members' local branches to diverge -- recovery takes hours

## 2. Working Branch Naming

Every task is performed on a branch with a prefix revealing its purpose.

```
feature/{feature-name}     -- new feature development
fix/{bug-description}      -- bug fix
hotfix/{urgent-fix}        -- production urgent patch
refactor/{target}          -- structural improvement with no behavior change
chore/{task}               -- build, configuration, dependencies, etc.
docs/{doc-name}            -- documentation addition or modification
```

### CONSTRAINT

- Branches without prefixes (`temp`, `my-work`, etc.): purpose cannot be understood at a glance from the branch list, confusing team members
- Working directly on protected branches: incomplete commits are shared immediately, risking broken builds for other members

### Good

```bash
git checkout -b feature/user-authentication
git checkout -b fix/login-token-expiry
git checkout -b hotfix/payment-null-pointer
```

### Bad

```bash
git checkout main && git commit -m "fix bug"  # Direct commit on protected branch
git checkout -b temp                           # Unclear purpose
git checkout -b my-work                        # No prefix
```

-- In all three cases, the branch's purpose cannot be inferred from `git branch` output.

## 3. Push Procedure

Before push, always summarize the content to the user and obtain confirmation.

### Protocol

1. Present a summary of commit content
2. State the target push branch
3. Execute only after user confirmation

```
About to push the following:
- Branch: feature/user-auth
- Commits: 3 (a1b2c3d, d4e5f6g, h7i8j9k)
- Changes: 4 files under src/auth/

Proceed?
```

### CONSTRAINT

- Pushing without confirmation: unintended changes are reflected in remote, causing CI failures and impact on other team members
- Pushing to the wrong branch: confuses PR targets, delays code review, increases merge-conflict probability

## 4. Commit Messages

By default, use the Conventional Commits [E-IS-008] format.
If the project's `CLAUDE.md` specifies a separate commit message rule, that rule takes precedence.

### Format

```
{type}({scope}): {subject}

{body -- optional}

{footer -- optional}
```

### Type List

| type | Use |
|------|-----|
| feat | Add new feature |
| fix | Fix a bug |
| refactor | Code structure improvement with no behavior change |
| docs | Documentation addition or modification |
| style | Formatting, semicolons, etc. -- no meaning change |
| test | Test addition or modification |
| chore | Build config, dependency management, non-functional tasks |
| perf | Performance improvement |

### Authoring Principles

- subject: focus on "why" the change was made, within 50 characters
- body: describe background and decision rationale in detail for complex changes
- breaking change: specify in footer with the `BREAKING CHANGE:` prefix
- language: follow the commit message language setting in the project's `CLAUDE.md` (default to the project language if unspecified)

### CONSTRAINT

- Messages containing only "what" (`update auth.ts`): reviewers cannot understand the change intent, increasing review time
- Missing scope (`feat: fix`): cannot tell which module is affected, making history unsearchable

### Good

```
feat(auth): add expiration validation during token refresh

Previously, expired tokens could still be refreshed, creating a security
vulnerability. Added expiration validation so that expired tokens trigger
a re-login flow.
```

### Bad

```
fixed stuff          # Both "what" and "why" unclear
update auth.ts       # Only "what", no "why"
feat: fix            # No scope, ambiguous subject
```

-- In all three cases, `git log --oneline` cannot reveal the reason for the change.

## 5. Dangerous Command Control

The following commands are unrecoverable or affect the whole team, so user confirmation is mandatory before execution.

| Command | Risk | Destroys |
|---------|:----:|----------|
| `git push --force` | Critical | Remote history |
| `git push --force-with-lease` | High | Remote history (conditional) |
| `git reset --hard` | High | Local changes (permanent) |
| `git clean -fd` | High | Untracked files |
| `git checkout -- .` | Medium | Unstaged changes |
| `git branch -D` | Medium | Unmerged branches |
| `git rebase` (after remote push) | High | Shared history |
| `git stash drop` | Medium | Stored stashes |

### CONSTRAINT

- Executing dangerous commands without confirmation: work loss or history corruption, recovery may take hours
- Combining `--force` with protected branches: destroys the whole team's work base

### Safer Alternatives

| Dangerous Command | Safer Approach |
|-------------------|----------------|
| `reset --hard` | Temporarily save with `git stash`, restore if needed |
| `push --force` | `push --force-with-lease` or add an amend commit |
| `branch -D` | Check merged status with `branch -d` before delete |
| `checkout -- .` | Per-file `checkout -- {file}` targeted restore |

## 6. Pre-Commit Verification

Before creating a commit, always verify the following:

1. `git status` -- confirm no unintended files are staged
2. `git diff --staged` -- confirm changes match the intended modifications
3. Check for `.env`, credential files (`credentials.*`), secret files (`*.pem`, `*.key`)
4. Check for large binary files (images, build artifacts, etc.)

### CONSTRAINT

- Committing secret files: permanently recorded in Git history -- cannot be fully removed even with `git rm`, key rotation required
- Committing binary files: repository size swells, gradually increasing clone and fetch times

## Exceptions

- When the user explicitly requests a dangerous command: execute after showing a single warning
- CI/CD pipeline automation scripts: not the target of this rule
- Initial repository setup (first commit right after `git init`): protected branch rule relaxed

## DEPENDS

- Project `CLAUDE.md` commit message language setting
- Per-project branching strategy (git-flow, trunk-based, etc.)
- `communication.md` -- upper-level policy on default commit message language
