# Team Collaboration Rules

> WHY: In a team environment, Claude commits without stating why the change was made
> or starts work without checking the latest remote state [E-CC-010].
> Inadequate PR descriptions force reviewers to read the entire diff from scratch [E-IS-011].
> Using different terms for the same concept makes search and refactoring impossible [E-IS-012].
> Without reviewer assignment, formal approvals by reviewers without relevant expertise repeat [E-IS-013].

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-011 | Best practice of including WHY/WHAT/test plan in PRs | INDUSTRY_STD | GitHub/GitLab PR guidelines |
| E-IS-012 | Principle of using only one term for one concept within a project | INDUSTRY_STD | Eric Evans, "Domain-Driven Design" (2003) |
| E-IS-013 | Assigning code owners per file/directory to automate reviewer assignment | INDUSTRY_STD | GitHub CODEOWNERS feature |
| E-CC-010 | CC's behavior of executing git commands through the Bash tool | CC_OFFICIAL | Claude Code official docs -- default system prompt |

## Scope

- paths: All projects (teams of 2 or more)
- target: Collaboration tasks Claude performs -- commits, PR creation, branch-related work

## 1. Change Briefing

When creating a commit or PR, state "who changed what and why" [E-IS-011].

> The commit message format (Conventional Commits, type, scope, etc.) follows `git.md` Section 4 as the single source of authority.

### PR Description Structure

| Item | Required | Content |
|------|:--------:|---------|
| Summary | Required | Why this change is needed (WHY) -- 1-3 lines |
| Changes | Required | Concretely what changed (WHAT) |
| Test plan | Required | How to verify the change is correct |
| Impact scope | Recommended | Other modules or services affected by this change |
| Screenshots | Recommended | Before/after captures for UI changes |

### CONSTRAINT

- Commit without WHY (`update auth.ts`): the reviewer must infer the change intent, increasing review time unnecessarily
- PR without WHAT (`auth-related fix`): the reviewer must read the entire diff from scratch and risks missing key changes

### Good

```
## Summary
Fix an issue where JWT token refresh triggered only after expiration, causing intermittent user logouts

## Changes
- Added auto-refresh interceptor 5 minutes before access token expiration
- Added logout handling and login page redirect on refresh token failure

## Test plan
- Verify auto-refresh 5 minutes before token expiration (unit test)
- Verify login page redirect on refresh failure (E2E)
```

### Bad

```
## Summary
Auth-related fix

## Changes
- Modified auth.ts
- Modified interceptor.ts
```

-- **Missing WHY**: "Auth-related fix" alone does not explain why the change is needed. **Insufficient WHAT**: "Modified" alone does not specify what actually changed. **Missing test plan**: reviewer has no way to verify correct behavior.

## 2. Reviewer Assignment

Code review is mandatory, and reviewers with expertise matching the change type must be assigned [E-IS-013].

### Assignment Criteria

| Change Type | Suitable Reviewer |
|-------------|-------------------|
| Architecture change | Tech lead or senior developer |
| Specific module modification | Module owner (see CODEOWNERS) |
| System-wide impact change | At least 2 reviewers (cross-validation) |
| Docs or configuration change | One team member |

### CONSTRAINT

- Merging without review: bugs, convention violations, and architecture erosion enter the codebase undetected
- Assigning an unsuitable reviewer: a reviewer without domain expertise only provides a formal approval, making review meaningless

## 3. Fetch + Pull Discipline

Always fetch the latest state from the remote before starting work.

### Protocol

```bash
# At session start (first step of every work session)
git fetch origin
git status            # Check current branch's state relative to remote

# When synchronization with a protected branch is needed
git pull origin {base-branch} --rebase
```

### When to Run

| Timing | Operation |
|--------|-----------|
| Session start | `git fetch origin` + `git status` |
| Before creating a new branch | `git fetch origin` + branch from latest base |
| Before creating a PR | `git fetch origin` + check for conflicts |
| Resuming work on a stale branch | `git pull origin {base} --rebase` |

### CONSTRAINT

- Starting work without fetch: working unaware of team members' changes increases merge-conflict frequency
- Branching from a stale base: working on code already deleted or modified wastes time

## 4. Unified Terminology

Do not use different terms for the same concept within a project [E-IS-012].

| Principle | Concrete Practice |
|-----------|-------------------|
| One concept = one term | Choose one of user/member/account and use consistently |
| Maintain a glossary | Define project terminology in CLAUDE.md or GLOSSARY.md |
| Code-document consistency | Explicitly map the code's `User` class to the document's "user" |

### CONSTRAINT

- Mixed terminology (`userId`, `memberId`, `accountId` for the same concept): codebase-wide search becomes impossible and refactoring scope cannot be determined
- Code-document mismatch (document says "order", code says `Purchase`): confuses new team members during onboarding, delays domain understanding

## 5. Related Rule References

- Permitted/forbidden operations on protected branches and dangerous command control follow `git.md` Sections 1 and 5.
- Response language and communication principles follow `communication.md` Section 1.

## Exceptions

- Solo projects: reviewer assignment rule relaxed (self-review allowed)
- Urgent hotfixes: proceed quickly after fetch/pull, but post-hoc PR creation is mandatory
- Open-source contributions: the target project's CONTRIBUTING.md takes precedence

## DEPENDS

- Project `CLAUDE.md` language setting
- Git safety rules (`git.md`)
- Communication rules (`communication.md`)
- CODEOWNERS file (project setting) -- automatic reviewer assignment
