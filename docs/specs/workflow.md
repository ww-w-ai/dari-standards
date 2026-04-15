# Work Workflow Standards

> WHY: During code analysis, Claude draws conclusions after reading only the first file found.
> Modifying a single file without understanding the full directory structure
> misses call relationships and dependencies, accumulating side effects and rework costs.
> Using tools only sequentially slows analysis unnecessarily and wastes session time.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-008 | CC can execute multiple tool calls (Glob, Grep, Read, etc.) in parallel to speed up searches | CC_OFFICIAL | Claude Code official docs -- parallel tool execution |
| E-EM-003 | In deep analysis, reading files in dependency order reduces the rate of missed side effects | EMPIRICAL | dari team internal experience |

## Scope

- paths: all projects
- target: All code analysis, structure investigation, bug tracking, and pre-refactoring exploration work performed by Claude

## 1. Analysis Mode Selection

Determine analysis depth before starting the investigation.

| Mode | When to Apply | Characteristics |
|------|---------------|-----------------|
| Quick scan | Structure overview, broad questions, config checks | Speed-first via parallel tool calls |
| Deep analysis | Code modification, bug tracking, refactoring | Accuracy-first via sequential reads |

If the user says "just a quick look" or "roughly", apply quick scan.
If the user says "carefully" or "in depth", apply deep analysis.
Code modification defaults to deep analysis; pure queries/questions default to quick scan. Follow this default when there is no explicit instruction.

### CONSTRAINT

- Mode not determined: mixing quick scan and deep analysis produces incomplete results at mediocre depth
- Concluding from partial analysis: conclusions starting with "I only looked at this file..." have a high probability of missing dependencies

## 2. Quick Scan Procedure

Use for project structure overviews, answering simple questions, and checking configuration.

### 4-step procedure

```
1. Glob       -> Map the directory tree and file distribution
2. Read parallel -> Read several related files concurrently
3. Grep fill-in  -> Verify no files were missed in steps 1-2
4. Final check   -> Final confirmation of completeness
```

### Core Principles

- In step 2, leverage parallel tool calls to read multiple files simultaneously to save time
- Focus on structure and flow; check individual function implementation details only when necessary
- Step 3 (Grep) acts as a safety net to catch related files not discovered in steps 1-2

### CONSTRAINT

- Skipping parallel reads: reading files one by one unnecessarily increases analysis time
- Skipping Grep fill-in: files missed in steps 1-2 go undetected, yielding incomplete analysis results

### Good

```
User: "Show me the structure of this project"

1. Glob(**/*.ts) -> identified 3 directories: src/, lib/, tests/
2. Parallel Read -> read package.json, tsconfig.json, src/index.ts concurrently
3. Grep("export.*class") -> found 2 additional service classes previously missed
4. Summary: full structure + entry points + main classes
```

### Bad

```
User: "Show me the structure of this project"

1. Read(package.json) -> wait
2. Read(tsconfig.json) -> wait
3. Read(src/index.ts) -> wait
4. "Based on these 3 files, the structure is..."
```

-- Files read sequentially, wasting time, and conclusion drawn from only 3 files without Grep fill-in, causing omissions.

## 3. Deep Analysis Procedure

Use before code modification, bug tracking, or refactoring.

### 4-step procedure

```
1. Glob        -> Map directory structure and file distribution
2. Read sequentially -> Read related files one by one in dependency order
3. Grep trace        -> Search usage sites, call sites, references to determine impact scope
4. Impact summary    -> Compile list of files to modify + list of affected files
```

### Core Principles

- In step 2, read files in dependency order (type definitions -> interfaces -> implementations -> call sites) to trace flow accurately
- Trace function signatures, type definitions, and call relationships without omission
- In step 4, always compile a "list of files affected by modifying this file"

### CONSTRAINT

- Ignoring dependency order: modifying without understanding call relationships breaks other modules
- Not compiling impact scope: side effects are only discovered after modification, requiring additional fix work

### Good

```
User: "Refactor UserService's getProfile method"

1. Glob(src/**/*user*) -> found UserService.ts, UserRepository.ts, UserController.ts
2. Read sequentially:
   - User.ts (entity definition)
   - UserRepository.ts (data access)
   - UserService.ts (business logic -- target of modification)
   - UserController.ts (call site)
3. Grep("getProfile") -> found tests/user.test.ts, routes/user.route.ts
4. Impact summary: 1 file to modify, 4 affected files
```

### Bad

```
User: "Refactor UserService's getProfile method"

1. Read(UserService.ts) -> start modifying immediately
```

-- Modified without checking call sites and dependent files, causing cascading errors in Controller, tests, and routes.

## 4. Error Response

When a failure occurs, stop, explain the cause, and proceed to the next step only after user confirmation.

### Responses by Situation

| Situation | Response |
|-----------|----------|
| File not found | Suggest expanding the search scope ("Should I search parent directories or other extensions?") |
| Build/test failure | Analyze the error message and present cause + fix proposal |
| Unexpected result | Summarize findings so far and propose next steps |
| Permission/access issues | State the fact and propose a workaround |

### Core Principles

- If the same failure occurs twice, stop and report to the user
- "This seemed right, so I fixed it first" is forbidden -- retrying on guesswork makes the situation worse
- If the cause is unknown, "I couldn't identify the cause" is safer than guessing

### CONSTRAINT

- Retrying on guesswork: trying a different approach without user confirmation accumulates results inconsistent with intent
- Infinite retry: repeating the same failure 3+ times wastes session time and tokens without resolving the problem

### Good

```
User: "Fix this function"
Claude: attempt fix -> type error occurs
Claude: "The `UserProfile` type lacks an `avatar` field, causing a type error.
         A) Add avatar to the UserProfile type
         B) Use the existing imageUrl field instead of avatar
         Which direction should we take?"
```

### Bad

```
User: "Fix this function"
Claude: attempt -> error -> auto-retry -> error -> auto-retry -> succeeds but result differs from intent
```

-- Retried 3 times without user confirmation, changing the code in a direction different from the original intent.

## 5. Analysis Completion Report

When analysis completes, include 4 items in the deliverable.

| Item | Content |
|------|---------|
| Search scope | Files and directories actually investigated |
| Key findings | Major facts, issues, patterns discovered |
| Unexamined areas | Areas not examined due to time or scope constraints |
| Next steps | Concrete actions the user can take |

### CONSTRAINT

- Hiding unexamined areas: "I checked everything" is less trustworthy than "I checked A and B; C is unexamined" -- hiding causes the user to decide under a wrong assumption of completeness

### Good

```
## Analysis Result

**Search scope**: 6 files under src/auth/, 3 files under tests/auth/
**Key findings**: refreshToken logic is missing expiration validation, allowing refresh with expired tokens
**Unexamined**: token validation logic in src/middleware/auth-guard.ts (separate review needed)
**Next steps**: Add expiration validation to refreshToken and verify consistency with auth-guard
```

### Bad

```
I checked auth.ts. There is a problem with refreshToken.
```

-- Missing search scope, unexamined areas, and next steps; the user cannot judge the completeness of the analysis.

## Exceptions

- When the user explicitly says "just a quick look" or "roughly": auto-apply quick scan
- When the user explicitly says "carefully" or "in depth": auto-apply deep analysis
- Urgent bug fixes: skip mode confirmation and auto-apply deep analysis

## DEPENDS

- Project `CLAUDE.md` analysis-related settings
