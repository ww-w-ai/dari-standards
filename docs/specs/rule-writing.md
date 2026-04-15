# CC Rule Writing Standards

> WHY: When Claude receives unstructured natural-language instructions, it follows them only selectively.
> A rule without reasoning (WHY) has no basis for priority when conflicting with other rules, so it gets discarded.
> A rule without violation consequences (CONSTRAINT) cannot differentiate severity, weakening compliance motivation.
> A rule without scope is applied indiscriminately across the codebase or omitted where needed.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-002 | CC auto-recognizes `.md` files in the `.claude/rules/` directory and injects them into context | CC_OFFICIAL | Claude Code official docs -- Rules |
| E-AD-001 | Structured prompts (section headings, markers, hierarchy) achieve higher LLM instruction-compliance rates than unstructured text | ANTHROPIC_DOCS | Anthropic prompt engineering guidelines |
| E-EM-003 | Structured rule format (WHY+CONSTRAINT+examples) achieves higher agent compliance than free-form text | EMPIRICAL | dari team internal experience |

## Scope

- paths: `.claude/rules/*.md`, project-root rule files
- target: All tasks related to creating, modifying, or reviewing CC rule files

## 1. WHY -- Basis for the Rule's Existence

At the top of every rule file, describe "how Claude behaves without this rule, and what harm ensues."

Use the `> WHY:` block-quote format and include both:
- **CC's default behavior** -- "By default, Claude does X"
- **Consequence without the rule** -- "If X recurs without this rule, Y occurs"

### CONSTRAINT

- Missing WHY: when the project context changes, the rule is misjudged as "unnecessary" and ignored -- rule lifespan shortened
- Abstract WHY ("for code quality"): unmeasurable, so CC self-interprets compliance criteria -- inconsistent application

### Good

```markdown
> WHY: By default, Claude can push directly to protected branches.
> Without confirmation before push, CI/CD pipeline disruption and team branch conflicts occur simultaneously.
```

### Bad

```markdown
> Follow this rule for good code.
```

-- Unclear which CC default behavior is being controlled, and "good code" is not an auto-verifiable criterion.

## 2. CONSTRAINT -- Violation Consequence Specification

Directly below each rule item, describe "what measurable result occurs if this item is violated."

The result must be observable, such as "build failure", "circular dependency", or "secret exposure".
CONSTRAINT should not be aggregated at the bottom of the file; place it inline directly below the corresponding rule item.

### CONSTRAINT

- Missing CONSTRAINT: no perceived harm from violating it, so the rule gradually becomes dead letter
- Batch placement at the bottom of the file: impossible to trace which rule violation corresponds to which consequence

### Good

```markdown
## 3. Pre-Push Confirmation

Obtain user consent before push.

### CONSTRAINT

- Pushing without consent: incomplete code reaches remote, causing CI pipeline failure
- Pushing to the wrong branch: merge conflicts with other team members' work
```

### Bad

```markdown
## Rule 1
Confirm before push.

## Rule 2
Follow branch naming conventions.

## CONSTRAINT
Violating the above rules causes problems.
```

-- Cannot identify which specific problem results from violating Rule 1 vs Rule 2.

## 3. Scope -- Path Range Specification

Limit the files, directories, and task types the rule applies to using glob patterns or descriptions.

Specify `paths` and `target` in the `## Scope` section.
Without scope, CC either applies the rule indiscriminately to all files or cannot determine when to apply it.

### CONSTRAINT

- Missing scope: the rule is applied indiscriminately across the codebase, requiring manual judgment for every edge case
- Excessively broad scope ("all source code"): the target is too broad, exceptions multiply, and rule confidence drops

### Good

```markdown
## Scope

- paths: `src/core/**`, `src/application/**`
- target: Code changes related to Clean Architecture layer dependency direction
```

### Bad

```markdown
(No Scope section at all)
```

-- CC cannot determine which files to apply the rule to, causing over-application or omission.

## 4. DEPENDS -- Declare Inter-Rule Dependencies

Specify other rules that must be in place for this rule to work correctly.

State dependency rule filenames and reasons in the `## DEPENDS` section.
If there are no dependencies, explicitly state "None" to indicate the independence is intentional.

### CONSTRAINT

- Missing DEPENDS declaration: applying the current rule without the prerequisite rule leaves the precondition unmet -- incomplete verification result
- Circular DEPENDS (A->B->A): application order cannot be determined, so both rules remain unapplied or enter an infinite loop

## 5. Exceptions -- Enumerate Exception Conditions

Enumerate conditions under which the rule does not apply in the `## Exceptions` section.

Rules with no exceptions are virtually nonexistent in practice. If exceptions are not specified, CC enforces the rule even in exceptional situations, creating unnecessary overhead.

### CONSTRAINT

- Missing exceptions: CC enforces the rule even in exceptional cases like prototypes, tests, scripts -- reduces work efficiency
- More than 5 exceptions: when exceptions exceed the main body, it signals the rule itself needs redesign

## 6. Good/Bad Comparison Examples

Include at least one pair comparing correct application (Good) and incorrect application (Bad).

The Bad example **must include a concrete problem description**. Without explaining why it is bad, CC cannot judge and will repeat the same pattern.

### CONSTRAINT

- Missing examples: CC understands the principle but misapplies it -- unintended violations
- Missing problem description in Bad example: without reasoning for why it is bad, CC mistakes Bad patterns for Good

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| WHY section | Present in `> WHY:` or `## Why` format | Required |
| SOURCE table | Table containing evidence IDs present | Required |
| CONSTRAINT | Inline below each rule item, describing measurable results | Required |
| Scope | `## Scope` section specifies paths and target | Required |
| DEPENDS | Dependency rules referenced or "None" specified | Required |
| Exceptions | Exception conditions enumerated or "None" specified | Required |
| Good/Bad examples | At least 1 pair, Bad includes problem description | Required |

## Checklist

- [ ] Does WHY follow the "CC default behavior + consequence without rule" pattern?
- [ ] Does the SOURCE table include evidence IDs?
- [ ] Is CONSTRAINT placed inline directly below each item?
- [ ] Is the scope limited by glob patterns or concrete targets?
- [ ] Is DEPENDS declared? (If none, is "None" explicitly stated?)
- [ ] Are exceptions enumerated? (If none, is "None" explicitly stated?)
- [ ] Is there at least one Good/Bad pair, with a problem description in Bad?
- [ ] Does each rule file cover a single domain only?

## Exceptions

- Auto-generated rules (`.generated.*`): exempt from WHY/CONSTRAINT; include only a reference to the generating tool
- Direct adoption of external standards (Conventional Commits, etc.): WHY may be abbreviated to a single line "standard adoption"
- Prototype/PoC projects: the rule file itself is optional

## DEPENDS

- `skill-design.md` -- design criteria for Skills corresponding to each Rule
- `settings-design.md` -- relationship between rule scope and hook integration design
