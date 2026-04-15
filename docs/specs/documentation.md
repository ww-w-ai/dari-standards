# Code Documentation Rules

> WHY: By default, Claude generates unnecessary comments on self-explanatory code ("// declare variable")
> while omitting the rationale behind complex business-logic decisions [E-IS-009].
> Without a comment prefix system [E-EM-007], meaningless comments repeating "what" accumulate,
> and essential "why" disappears from the codebase.
> TODO/FIXME markers without assignee and deadline [E-IS-010] cause temporary code to become permanent.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-009 | Principle that code comments should explain "why" | INDUSTRY_STD | Robert C. Martin, "Clean Code" (2008) |
| E-IS-010 | Convention of using TODO/FIXME/HACK markers | INDUSTRY_STD | Industry-common practice (recognized by most IDEs/linters) |
| E-EM-007 | Comment prefix classification system using WHY/CONSTRAINT/DEPENDS etc. | EMPIRICAL | dari team internal experience |

## Scope

- paths: All source code files
- target: Inline comments, block comments, TODO/FIXME/HACK markers

## 1. Comment Prefix System

Assign prefixes to meaningful comments so intent can be immediately classified [E-EM-007].

| Prefix | Intent | When to Use |
|--------|--------|-------------|
| `WHY` | Reason for a design decision | When documenting the rationale for choosing a specific approach among several alternatives |
| `CONSTRAINT` | External constraint | API limit, browser compatibility issue, library bug, etc. |
| `DEPENDS` | External dependency | When changes to another module/service require changes here |
| `SECURITY` | Security-related decision | Authentication, encryption, input validation, and other security-purpose handling |
| `PERF` | Intentional performance optimization | To prevent the next developer from "cleaning up" an intentional optimization |
| `MIGRATION` | Migration artifact | Temporary compatibility code, deprecated workarounds, with removal schedule |

### CONSTRAINT

- Comments without prefix: six months later, the intent of "why this comment is here" cannot be understood
- Prefix misuse (e.g., writing PERF content under WHY): prefix-based search/filtering becomes meaningless

### Good

```typescript
// WHY: Use Object over Map -- for keys under 100, V8 engine's
// Object lookup is 2x faster than Map (benchmark: 2024-03)
const cache: Record<string, User> = {};

// CONSTRAINT: Stripe API v2023-12 only accepts amounts in cents
// Must multiply by 100 when input is in dollars
const amountInCents = Math.round(dollars * 100);

// DEPENDS: If UserService.getProfile() return type changes,
// this mapping logic also needs updating
const displayName = user.profile?.name ?? user.email;

// SECURITY: Prevent SQL Injection -- parameter binding required
// Do not use raw queries (eslint rule: no-raw-query)
const result = await db.query('SELECT * FROM users WHERE id = $1', [userId]);

// PERF: Image list chunk loading -- full load would take
// 3s initial render, chunk loading reduces to 0.5s (FCP)
const chunk = images.slice(offset, offset + CHUNK_SIZE);

// MIGRATION: Legacy API compatibility -- use newEndpoint() in new code
/** @deprecated Use newEndpoint() instead */
function legacyEndpoint() { ... }
```

### Bad

```typescript
// Get user
const user = getUser(id);        // Repeats what the code already says

// Increment i by 1
i++;                              // Restates a self-evident operation

// Modified 2024-01-15
const tax = price * 0.1;          // Only date, no "why"

// TODO
function process() { ... }        // Unclear what needs to be done
```

-- Comments that only repeat "what" without explaining "why" only increase maintenance cost.

## 2. When to Comment and When Not To

### When a Comment Is Needed

- A business rule is embedded in the code logic
- There is a reason for choosing a non-intuitive implementation among several alternatives
- Abnormal handling is required due to external system constraints
- There are intentional decisions related to security or performance
- Documenting the reason for temporary code and the removal schedule

### When a Comment Is Unnecessary

- The function or variable name already sufficiently explains the behavior
- Restating basic programming language syntax
- Simple getter/setter methods
- When the type system already expresses the constraints

### Inline vs Block Comments

| Type | Use | Placement |
|------|-----|-----------|
| Inline (`//`) | One-line explanation, concise WHY | Directly above the code or on the same line |
| Block (`/** */`) | Function/class documentation, complex explanations | Immediately before the declaration |
| File header | Full-file purpose, license information | Top of the file |

### CONSTRAINT

- A false comment is more dangerous than no comment -- when code changes, the comment must be synchronized
- If comment and code disagree, the code is the truth -- update the comment

## 3. TODO/FIXME/HACK Markers

Always include assignee and deadline in temporary markers [E-IS-010].

### Format

```
// TODO(@username, YYYY-MM): description
// FIXME(@username, YYYY-MM): description
// HACK(@username, YYYY-MM): description -- removal condition
```

| Marker | Meaning | Required Info |
|--------|---------|---------------|
| `TODO` | Unimplemented feature, future work | Assignee, deadline, task description |
| `FIXME` | Known defect, workaround needed | Assignee, deadline, symptom description |
| `HACK` | Temporary workaround code | Assignee, deadline, removal condition |

### CONSTRAINT

- TODO without assignee/deadline: cannot track who will handle it or when -- remains in the codebase permanently
- HACK without removal condition: cannot distinguish temporary workaround from permanent code, becomes permanently embedded

### Good

```typescript
// TODO(@kim, 2026-06): Implement pagination -- post-MVP backlog
// FIXME(@lee, 2026-04): Safari 16 does not support flex gap -- polyfill or margin alternative
// HACK(@park, 2026-05): Remove after library v3.0 release -- workaround for upstream bug #1234
```

### Bad

```typescript
// TODO: fix later          # Who, when, and what are all unclear
// FIXME                    # No description at all
// HACK: don't touch        # Only instills fear without reason
```

-- Markers without assignee and deadline cannot be tracked, remaining in the codebase indefinitely.

## 4. Topics Not Covered by This Rule

The following topics each have a dedicated rule as a Single Source of Authority and are not covered in this document.

- Commit message authoring rules follow `git.md` Section 4 as the single source of authority.
- README authoring standards follow `readme-design.md` as the single source of authority.
- Document authoring language follows the language setting in `communication.md` Section 1.

## Exceptions

- Auto-generated code (`.generated.*`): comments unnecessary -- managed by the generator
- Test files: focus on "what is being tested" rather than WHY -- the test name serves as documentation
- Prototype/PoC code: indicate temporariness only with the MIGRATION prefix; detailed documentation exempt
- External library type declarations (`.d.ts`): include only a reference link to the original documentation

## DEPENDS

- `git.md` -- commit message format (single source of authority)
- `communication.md` -- document authoring language selection
- `readme-design.md` -- README authoring standards (single source of authority)
