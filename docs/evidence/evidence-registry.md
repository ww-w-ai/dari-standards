# Evidence Registry -- Official CC Evidence Index

> This document records the sources of evidence referenced by dari rules/skills/agents.
> Each entry includes a type (CC_OFFICIAL, CC_SCHEMA, ANTHROPIC_DOCS, INDUSTRY_STD, EMPIRICAL, METHODOLOGY)
> and verification method.

## Evidence Type Classification

| Type | Meaning | Confidence |
|------|---------|:----------:|
| CC_OFFICIAL | Behavior/spec verified in Claude Code official docs | High |
| CC_SCHEMA | Fields/structure verified in Claude Code JSON schema | High |
| ANTHROPIC_DOCS | Anthropic official docs (prompt guides, model docs, etc.) | High |
| INDUSTRY_STD | Industry standards / best practices (OWASP, Conventional Commits, etc.) | Medium |
| EMPIRICAL | dari team internal experience -- no official source verified | Low |
| METHODOLOGY | dari methodology framework (for analysis/research) | Medium |

---

## CC_OFFICIAL -- Claude Code Official Documentation Evidence

### E-CC-001: CLAUDE.md Auto-Loading

- **Description**: CC automatically loads CLAUDE.md from the project root and parent directories at session start, including it in the system context
- **Hierarchical loading**: Recognizes and hierarchically merges CLAUDE.md from the project root, parent directories, and subdirectories
- **Verification**: `claude --help` or the "CLAUDE.md" section of CC official docs
- **Referenced rule**: `claude-md-design.md`

### E-CC-002: Auto-Recognition of Rules Directory

- **Description**: CC auto-loads `.md` files in the `.claude/rules/` directory and applies them as rules to every conversation
- **Scope**: Supports two levels -- global (`~/.claude/rules/`) and project (`.claude/rules/`)
- **Verification**: "Rules" section of CC official docs
- **Referenced rule**: `rule-writing.md`

### E-CC-003: Skill Frontmatter Recognition

- **Description**: CC recognizes the `name`, `description`, `triggers`, and `allowed-tools` fields in the YAML frontmatter of `.claude/skills/{name}/SKILL.md`
- **user-invocable**: When `user-invocable: true`, the skill can be invoked directly via `/skill-name`
- **Verification**: "Skills" section of CC official docs
- **Referenced rule**: `skill-design.md`

### E-CC-004: Commands Directory Recognition

- **Description**: CC recognizes `.claude/commands/{name}.md` files as commands callable via `/name`
- **$ARGUMENTS**: Arguments passed during command invocation are delivered via the `$ARGUMENTS` variable
- **frontmatter unnecessary**: Unlike skills, commands operate without frontmatter
- **Verification**: "Commands" section of CC official docs
- **Referenced rule**: `commands-design.md`

### E-CC-005: Agents Directory Recognition

- **Description**: CC recognizes `.claude/agents/{name}.md` files as agent definitions
- **frontmatter fields**: `model` (haiku/sonnet/opus), `allowed_tools` (tool restrictions), etc.
- **Agent tool**: Agents can be selected and invoked from code via the `subagent_type` parameter (confirmed: CC Agent tool uses `subagent_type` to specify which agent definition to load)
- **Verification**: "Agents" section of CC official docs
- **Referenced rule**: `agent-design.md`

### E-CC-006: Settings.json Permission Model

- **Description**: `.claude/settings.json` controls tool execution permissions via `permissions.allow` and `permissions.deny`
- **deny precedence**: deny is applied before allow -- if a pattern matches deny, it is rejected regardless of allow
- **Pattern syntax**: Tool(pattern) form such as `Bash(command:*)`, `Read(.env*)`
- **Verification**: "Permissions" section of CC official docs
- **Referenced rule**: `settings-design.md`

### E-CC-007: Hooks System

- **Description**: The `hooks` section of `settings.json` can bind shell commands to SessionStart, PreToolUse, and PostToolUse events
- **JSON output protocol**: When a hook script outputs `{"hookSpecificOutput": {"additionalContext": "..."}}` JSON to stdout, CC injects it into the context
- **Timeout**: Each hook can be assigned a timeout (ms); if exceeded, the script is force-terminated
- **Verification**: "Hooks" section of CC official docs
- **Referenced rule**: `settings-design.md`

### E-CC-008: Parallel Tool Execution

- **Description**: CC can execute independent tool calls in parallel within a single message
- **Condition**: Parallel execution is possible only when there are no dependencies between tool calls
- **Verification**: "Tool Use" section of CC official docs
- **Referenced rule**: `workflow.md`

### E-CC-009: Plugin System

- **Description**: CC plugins define metadata in `.claude-plugin/plugin.json` and register hooks via `hooks/hooks.json`
- **engines field**: `engines.claude-code` specifies the minimum compatible CC version
- **Verification**: CC plugin development docs
- **Reference**: `plugin.json` (.claude-plugin/plugin.json)

### E-CC-010: Git Command Execution

- **Description**: CC can execute git commands through the Bash tool, requesting user confirmation by default
- **Dangerous commands**: `git push`, `git reset --hard`, etc. require additional confirmation
- **Verification**: Git-related section of the CC default system prompt
- **Referenced rule**: `git.md`

---

## CC_SCHEMA -- Claude Code JSON Schema Evidence

### E-CS-001: hooks.json Schema

- **Description**: `$schema: https://json.schemastore.org/claude-code-hooks.json`
- **Structure**: `hooks.{EventName}[{once?, hooks[{type, command, timeout}]}]`
- **EventName**: SessionStart, PreToolUse, PostToolUse
- **Verification**: Direct reference to schema URL
- **Reference file**: `hooks/hooks.json`

### E-CS-002: settings.json Structure

- **Description**: Structure of `permissions.allow[]`, `permissions.deny[]`, `hooks.{EventName}[]`
- **Verification**: CC CLI `claude config` command or official docs
- **Referenced rule**: `settings-design.md`

### E-CS-003: plugin.json Fields

- **Description**: `name`, `version`, `displayName`, `description`, `author`, `repository`, `license`, `keywords`, `engines`
- **Verification**: CC plugin schema docs
- **Reference file**: `.claude-plugin/plugin.json`

---

## ANTHROPIC_DOCS -- Anthropic Official Documentation Evidence

### E-AD-001: Effectiveness of Structured Prompts

- **Description**: Structured prompts (titles, lists, clear instructions) produce more consistent LLM behavior than unstructured text
- **Verification**: Anthropic prompt engineering guide
- **Referenced rule**: `rule-writing.md`

### E-AD-002: System Prompt Language Control

- **Description**: Specifying the response language in the system prompt causes Claude to respond in that language
- **Verification**: "Language" section of Anthropic prompt guide
- **Referenced rule**: `communication.md`

### E-AD-003: AI Agent Security Considerations

- **Description**: When AI agents use tools, the principle of least privilege, input validation, and output restriction must be applied
- **Verification**: Anthropic security guidelines
- **Referenced rule**: `dari-devtools:security.md`, `agent-design.md`

---

## INDUSTRY_STD -- Industry Standard Evidence

### E-IS-001: Clean Architecture

- **Description**: Layer separation, Dependency Inversion Principle (DIP), prohibition of circular dependencies
- **Source**: Robert C. Martin, "Clean Architecture" (2017)
- **Referenced rule**: `dari-devtools:architecture.md`

### E-IS-002: SOLID Principles -- Dependency Inversion Principle

- **Description**: High-level modules must not depend on low-level modules; both must depend on abstractions
- **Source**: Robert C. Martin, SOLID Principles
- **Referenced rule**: `dari-devtools:architecture.md`

### E-IS-003: Acyclic Dependencies Principle

- **Description**: The dependency graph among modules must contain no cycles
- **Source**: Robert C. Martin, Acyclic Dependencies Principle (ADP)
- **Referenced rule**: `dari-devtools:architecture.md`

### E-IS-004: xUnit Test Patterns

- **Description**: Behavior testing (verifying public interfaces), Fresh Fixture (test isolation)
- **Source**: Gerard Meszaros, "xUnit Test Patterns" (2007)
- **Referenced rule**: `dari-devtools:testing.md`

### E-IS-005: Mocks Aren't Stubs

- **Description**: Mock only external dependencies; use real implementations for code within the same project
- **Source**: Martin Fowler, "Mocks Aren't Stubs" (2007)
- **Referenced rule**: `dari-devtools:testing.md`

### E-IS-006: BDD (Given-When-Then)

- **Description**: A pattern that specifies condition-behavior-outcome in the test name
- **Source**: Behavior-Driven Development
- **Referenced rule**: `dari-devtools:testing.md`

### E-IS-007: OWASP Top 10 (2021)

- **Description**: Top 10 web application security vulnerabilities -- A01: Broken Access Control, A02: Cryptographic Failures, A03: Injection, etc.
- **Source**: OWASP Foundation, "OWASP Top 10:2021" (https://owasp.org/Top10/)
- **Referenced rule**: `dari-devtools:security.md`

### E-IS-008: Conventional Commits

- **Description**: Commit message standard in the `{type}({scope}): {subject}` format
- **Source**: conventionalcommits.org v1.0.0 (https://www.conventionalcommits.org/)
- **Referenced rule**: `git.md`

### E-IS-009: Clean Code -- Comment Principles

- **Description**: Code comments should explain "why"; do not comment on "what" that the code already explains for itself
- **Source**: Robert C. Martin, "Clean Code" (2008)
- **Referenced rule**: `documentation.md`

### E-IS-010: TODO/FIXME Marker Convention

- **Description**: Industry-common convention of using TODO, FIXME, and HACK markers for temporary code
- **Source**: Industry common (recognized by most IDEs and linters)
- **Referenced rule**: `documentation.md`

### E-IS-011: PR Description Best Practices

- **Description**: Best practice of including WHY (reason for change), WHAT (content of change), and test plan in PRs
- **Source**: GitHub/GitLab PR guidelines
- **Referenced rule**: `team.md`

### E-IS-012: Ubiquitous Language

- **Description**: The principle of using only one term for the same concept within a project
- **Source**: Eric Evans, "Domain-Driven Design" (2003)
- **Referenced rule**: `team.md`

### E-IS-013: CODEOWNERS

- **Description**: Assign code owners per file/directory to automate reviewer assignment
- **Source**: GitHub CODEOWNERS feature
- **Referenced rule**: `team.md`

### E-IS-014: README.md Authoring Standard

- **Description**: README structure including project description, installation, usage, and contribution guide
- **Source**: GitHub README best practices, makeareadme.com
- **Referenced rule**: `readme-design.md`

### E-IS-015: Source Quality Tiers and Cross-Validation Standard

- **Description**: Hierarchical credibility classification of information sources (S/A/B/C/D/F tiers) and the requirement that a core claim be confirmed by 2+ independent sources to be treated as validated
- **Source**: Academic citation standards; IEEE, ACM peer-review practices; systematic review methodology
- **Referenced rule**: `research.md`

### E-IS-016: MECE Classification Framework

- **Description**: Mutually Exclusive, Collectively Exhaustive (MECE) -- a structured approach to classifying information without overlap or gaps
- **Source**: McKinsey & Company, "The Pyramid Principle" (Barbara Minto, 1987)
- **Referenced rule**: `question-principles.md`

### E-IS-017: Jobs-to-be-Done Framework

- **Description**: Framework focused on the "job" the customer hires a product to accomplish, rather than demographic classification
- **Source**: Clayton Christensen, "Competing Against Luck" (2016)
- **Referenced rule**: `question-principles.md`

### E-IS-018: 5 Whys Root Cause Analysis

- **Description**: Iterative questioning technique for exploring the causal chain of a problem
- **Source**: Toyota Production System (Taiichi Ohno, 1950s)
- **Referenced rule**: `question-principles.md`

### E-IS-019: Socratic Method

- **Description**: Systematic questioning technique to explore complex ideas, reveal assumptions, and distinguish knowledge from belief
- **Source**: Socratic method (classical philosophy); modern adaptation in critical thinking education
- **Referenced rule**: `question-principles.md`

---

## METHODOLOGY -- dari Methodology Evidence

> The METHODOLOGY type denotes methodology frameworks that dari rules use
> for structured analysis and research. They define how to perform analysis
> and research, not CC behavior constraints.

### E-MTH-CS-001: Multi-Perspective C-Suite Analysis Framework

- **Description**: A structured analysis framework that evaluates a project idea from multiple C-Suite perspectives (CEO, CTO, CFO, CMO, COO, CRO, CPO, CLO, CHRO, CSO) to ensure strategic coverage
- **Basis**: dari methodology -- analyze project ideas from every core business perspective before execution
- **Referenced rule**: `c-suite-analysis.md`

---

## EMPIRICAL -- dari Team Internal Experience Evidence

> The EMPIRICAL type covers patterns derived from the dari team's practical experience
> that have not been confirmed by official sources.
> The type is promoted once official evidence is identified.

### E-EM-001: Typo Correction Protocol

- **Description**: Display corrections to typos in user messages at the top of the response in the form `> "typo" -> "correction"`
- **Basis**: dari team internal communication experience -- prevents typos from propagating into code/docs. No official source verified
- **Referenced rule**: `communication.md`

### E-EM-002: Emotion Response Protocol

- **Description**: When the user shows a negative tone, respond in the order of immediate review -> root cause identification -> alternative proposal
- **Basis**: dari team internal experience. No official source verified
- **Referenced rule**: `communication.md`

### E-EM-003: Mode Selection (Quick Scan vs Deep Analysis)

- **Description**: Before starting analysis, select quick scan or deep analysis mode to work at the appropriate depth
- **Basis**: dari team internal experience -- prevents rework due to partial analysis. No official source verified
- **Referenced rule**: `workflow.md`

### E-EM-004: 1:1 Rule-Skill Mapping Principle

- **Description**: Every Rule must have a corresponding Skill for automatic validation
- **Basis**: dari team internal experience -- Rules without Skills become dead letter. No official source verified
- **Referenced rule**: `skill-design.md`

### E-EM-005: 1 Agent = 1 Concern Principle

- **Description**: Each agent handles only one concern to prevent responsibility conflicts
- **Basis**: dari team internal experience -- judgments from composite agents conflict with specialized agents. No official source verified
- **Referenced rule**: `agent-design.md`

### E-EM-006: Command vs Skill Boundary

- **Description**: A single action expressible with "one verb" is a command; complex workflows are skills
- **Basis**: dari team internal experience -- boundary confusion increases maintenance cost. No official source verified
- **Referenced rule**: `commands-design.md`

### E-EM-007: WHY/CONSTRAINT Comment Prefix System

- **Description**: Classify comment intent using prefixes: WHY, CONSTRAINT, DEPENDS, SECURITY, PERF, MIGRATION
- **Basis**: dari team internal experience -- TODO/FIXME is an industry standard (E-IS-010), but the rest is a custom system. No official source verified
- **Referenced rule**: `documentation.md`

### E-EM-008: English Code Comment Convention

- **Description**: Writing code comments in English lowers the barrier to entry for international collaboration and OSS contribution
- **Basis**: dari team internal experience. No official source verified
- **Referenced rule**: `communication.md` S6

---

## Cross-Reference Matrix

| Rule file | CC_OFFICIAL | CC_SCHEMA | ANTHROPIC_DOCS | INDUSTRY_STD | EMPIRICAL | METHODOLOGY |
|-----------|:-----------:|:---------:|:--------------:|:------------:|:---------:|:----------:|
| rule-writing.md | E-CC-002 | -- | E-AD-001 | -- | -- | -- |
| communication.md | E-CC-001 | -- | E-AD-002 | -- | E-EM-001, E-EM-002, E-EM-008 | -- |
| workflow.md | E-CC-008 | -- | -- | -- | E-EM-003 | -- |
| architecture.md (-> dari-devtools) | -- | -- | -- | E-IS-001~003 | -- | -- |
| testing.md (-> dari-devtools) | -- | -- | -- | E-IS-004~006 | -- | -- |
| security.md (-> dari-devtools) | E-CC-006 | -- | E-AD-003 | E-IS-007 | -- | -- |
| git.md | E-CC-010 | -- | -- | E-IS-008 | -- | -- |
| documentation.md | -- | -- | -- | E-IS-009~010 | E-EM-007 | -- |
| team.md | E-CC-010 | -- | -- | E-IS-011~013 | -- | -- |
| claude-md-design.md | E-CC-001 | -- | -- | -- | -- | -- |
| settings-design.md | E-CC-006~007 | E-CS-001~002 | -- | -- | -- | -- |
| skill-design.md | E-CC-003 | -- | -- | -- | E-EM-004 | -- |
| commands-design.md | E-CC-004 | -- | -- | -- | E-EM-006 | -- |
| agent-design.md | E-CC-005 | -- | E-AD-003 | -- | E-EM-005 | -- |
| readme-design.md | -- | -- | -- | E-IS-014 | -- | -- |
| c-suite-analysis.md | -- | -- | -- | -- | -- | E-MTH-CS-001 |
| question-principles.md | -- | -- | -- | E-IS-016~019 | -- | -- |
| research.md | -- | -- | E-AD-001 | E-IS-015 | E-EM-003 | -- |
