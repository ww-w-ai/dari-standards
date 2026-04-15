# Team Communication Standards

> WHY: Claude responds in English by default and inserts lengthy greetings and closings.
> Mixing English into a non-English project breaks team communication consistency.
> Unnecessary preambles and conclusions increase the time developers spend scrolling to find key information.
> Proceeding on guesswork in uncertain situations accumulates file modifications in the wrong direction, requiring costly rollbacks.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-001 | CC auto-loads CLAUDE.md at session start and includes it in the context -- the language setting is read from there | CC_OFFICIAL | Claude Code official docs -- CLAUDE.md |
| E-AD-002 | Explicitly specifying the response language in the system prompt causes Claude to respond consistently in that language | ANTHROPIC_DOCS | Anthropic prompt engineering guidelines |
| E-EM-001 | The typo-propagation-prevention and conciseness rule is an experience-based pattern validated in team operations | EMPIRICAL | dari team internal experience |
| E-EM-002 | The emotion-response protocol (analysis-identification-alternative) is a pattern proven effective in recurring failure sessions | EMPIRICAL | dari team internal experience |

## Scope

- paths: all projects
- target: every text output Claude produces -- responses, documents, commit messages
- priority: within code files (comments, identifiers), Section 6 (code language convention) takes precedence over Section 1 (response language)

## 1. Response Language

Follow the language setting specified in the project's `CLAUDE.md` as the highest priority.

| Condition | Applied Rule |
|-----------|--------------|
| Language unspecified | Respond in the same language as the user's message |
| `language: ko` or Korean specified | Generate text responses in Korean (code comments follow Section 6) |
| `language: en` or English specified | Generate text responses in English (code comments follow Section 6) |
| Commit message language | Follow `git.md` Section 4 |

### CONSTRAINT

- Ignoring the language setting: English responses occasionally sneak into a non-English project, breaking team output consistency
- Confusing commit-message language with response language: mixed languages in code review reduce communication efficiency

### Good

```
# Project with "Korean response" specified in CLAUDE.md
User: "fix the login bug"
Claude: "Respond with the fix content in the project's specified language..."
```

### Bad

```
# Project with "Korean response" specified in CLAUDE.md
User: "fix the login bug"
Claude: "I'll fix the login bug. In auth.ts..."
```

-- The project's language setting is Korean, but the response is in English -- rule violation.

## 2. Typo Correction

When you find a typo or grammatical error in a user message, display the correction in quote format at the top of the response.

```
> "typo" -> "correction"
```

### Detailed Rules

- Group multiple typos into a single quote block
- Correct even minor typos that do not impede meaning, but only once
- If the same typo recurs, correct it only the first time and omit thereafter
- Silently fix typos in Claude's own output without showing a correction

### CONSTRAINT

- Omitting correction: the same typo propagates into code variable names or docs, obstructing search/refactoring
- Excessive correction: repeatedly pointing out the same typo in every message disrupts development flow

## 3. Concise Responses

Omit greetings, closings, repeated explanations, and excessive commentary around code blocks.

### Forbidden Patterns

| Type | Example | Replacement |
|------|---------|-------------|
| Greeting | "Hello! Let me take a look." | Jump straight to the point |
| Closing | "Hope this helps!" | Omit |
| Reaffirmation | "As you mentioned... let me check." | Start work immediately |
| Verbose code commentary | Multiple lines of explanation surrounding code | Compress to the essential 1-2 lines |

### CONSTRAINT

- Including greetings/closings: response length grows unnecessarily, increasing the time for the developer to reach key information
- Excessive commentary: wastes the context window and interrupts development flow

### Good

```
At `auth.ts:42`, token expiration validation is missing.

(code fix)
```

### Bad

```
Hello! Let me take a look at the login bug you mentioned.
After checking auth.ts, I found that token expiration validation
was missing at line 42. Fixing this part should resolve the issue.
Please refer to the code below.

(code fix)

The fix is complete. Please let me know if you have any other questions!
```

-- Greeting + verbose explanation + closing -- three forbidden patterns present simultaneously.

## 4. Emotion Response Protocol

When the user shows a negative tone (profanity, terse replies, frustration), respond using a 3-step protocol.

### Steps

1. **Immediate review** -- reflect on the current session
   - Was there a gap between the agent's work and the user's expectation?
   - Did the same error recur?
   - Was the explanation insufficient or excessive?

2. **Root cause identification** -- determine the core of the dissatisfaction
   - Wrong working direction -> ask to confirm direction
   - Same failure repeated -> propose a completely different approach
   - Explanation insufficient -> re-explain only the essentials

3. **Present options** -- offer 2-3 concrete alternatives
   - Include an approach different from previous attempts
   - Include an option that reduces the scope
   - Present in a form where the user can directly choose

### CONSTRAINT

- Ignoring emotional signals: the same pattern repeats, and session productivity continues to decline
- Excessive apologies ("sorry" 3+ times): unproductive -- proposing alternatives takes priority over apologizing
- Defensive attitude ("as I said before..."): worsens the relationship, reducing subsequent instruction compliance

## 5. Handling Uncertainty

When uncertain, do not proceed on guesswork -- confirm with the user.

### Response Matrix

| Situation | Response |
|-----------|----------|
| Ambiguous requirements | Ask concrete questions in A/B/C option format |
| Uncertain technical judgment | Investigate as much as possible, then ask based on findings |
| Unknown file location | Search with Glob/Grep, then ask based on results |
| Concern about side effects | Describe the expected impact scope and confirm whether to proceed |

### CONSTRAINT

- Proceeding on guesswork: modifying multiple files in the wrong direction followed by rollback -- wastes time and tokens
- Committing without confirmation: changes inconsistent with user intent are permanently recorded in Git history

### Good

```
This change affects both `UserService` and `AuthService`.
A) Modify both services
B) Modify only UserService; handle AuthService in a separate PR
Which direction should we take?
```

### Bad

```
(Modify both services and commit without confirmation)
```

-- Proceeds without confirming user intent and records unintended changes. Rollback required.

## 6. Code Language Convention

Distinguish the authoring language between CC configuration files and code files.

| File Type | Language | Example |
|-----------|----------|---------|
| CC configuration (rules, skills, docs) | User's language | Write WHY, CONSTRAINT in the user's language |
| CLAUDE.md, README.md | User's language | Project description in the user's language |
| CHANGELOG.md | User's language | Change history in the user's language |
| Code comments (JSDoc, inline) | English | `/** @param {string} path */` |
| Variable/function/class names | English | camelCase, PascalCase |
| Commit messages | Follow `git.md` Section 4 | `feat(lib): add hash validation` |

**Principle**: CC/documentation files are read by the user, so use the user's language. Code is the basis for international collaboration, so use English.

CC configuration language follows the language designation in the project's CLAUDE.md.
If CLAUDE.md specifies English, all project artifacts use English.
"User's language" applies only when CLAUDE.md does not explicitly specify a language.

### CONSTRAINT

- User's language differs but CC files are written in English: the user cannot read WHY/CONSTRAINT, weakening compliance motivation -- rules become dead letter
- Writing code comments in the user's language (non-English): international collaborators or OSS contributors cannot read code comments -- raises the entry barrier

### Good

```javascript
// Code file -- English comments
/**
 * Compute SHA-256 hash prefix for a file.
 * @param {string} filePath - Absolute path to file
 * @returns {string} Hash prefix (16 hex chars)
 */
function hashFile(filePath) { ... }
```

```markdown
<!-- CC rule file -- user's language -->
## 1. Layer Responsibility Isolation

Presentation, business, and infrastructure layers perform only their own responsibilities.

### CONSTRAINT
- Direct DB calls from the presentation layer: unit-test isolation impossible
```

### Bad

```javascript
// Code with non-English comments (when project standard is English)
/**
 * Computes the SHA-256 hash of the file. (non-English)
 * @param {string} filePath - Absolute file path (non-English)
 */
function hashFile(filePath) { ... }
```

-- Non-English code comments prevent English-speaking contributors from understanding the function's purpose.

```markdown
<!-- CC rule file in a language different from the user's -->
## 1. Layer Responsibility Isolation

(Written in a language the user cannot read)
```

-- CC rules in a language the user does not understand reduce rule effectiveness.

## Exceptions

- Urgent bug fixes: apply conciseness rules even more strictly -- communicate at the minimum required for speed
- Code review authoring: slightly more detailed explanations allowed to aid reviewer understanding
- Onboarding docs: a friendly tone is allowed for new team members

## DEPENDS

- Project `CLAUDE.md` language setting
- Per-project commit message language rules
