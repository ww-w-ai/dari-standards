# CLAUDE.md Authoring Guide

> WHY: Without CLAUDE.md, Claude guesses the project's tech stack, architecture, and conventions.
> It may generate Vue patterns in a React project or insert Pages Router code into an App Router project.
> Generating code without architecture information places files in the wrong layer and ignores conventions, breaking consistency.
> Because CC auto-loads CLAUDE.md at session start, the quality of this file directly determines the quality of the AI agent's context.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-CC-001 | CC auto-loads CLAUDE.md at session start from the project root and parent directories, including it in the system context. Supports hierarchical loading, enabling subdirectory-specific specialization | CC_OFFICIAL | Claude Code official docs -- CLAUDE.md |

## Scope

- paths: `CLAUDE.md`, subdirectory `CLAUDE.md` files
- target: All tasks related to creating or reviewing the project orientation document CC references

## 1. Project Identity Declaration

At the top of CLAUDE.md, describe in 1-2 lines "what this project is and what problem it solves".

Write as if verbally explaining to a new team member.
Business context must come before technical details so Claude correctly understands domain terms and business logic.

### CONSTRAINT

- Missing identity declaration: Claude generates code without knowing the project's purpose -- proposes generic implementations unrelated to the business context
- Abstract declaration ("management system"): impossible to judge which domain of what is being managed, causing domain-term mismatches

### Good

```markdown
# OrderHub -- E-commerce Order Management System

> A back-office application managing the full order lifecycle from order creation to delivery tracking
```

### Bad

```markdown
# MyApp

This project is a React app.
```

-- No information on what the app does or which domain it serves. Claude must guess the tech stack as well.

## 2. 5 Required Sections

Always include these 5 sections: Tech Stack, Architecture, Project Structure, Key Conventions, Getting Started.

Because CC auto-loads CLAUDE.md at session start (E-CC-001), these 5 sections determine the quality of the agent's initial context.
If any is missing, Claude must guess that area or repeatedly search with Glob/Grep.

| Section | Role | Consequence if Missing |
|---------|------|------------------------|
| Tech Stack | Provides technologies and versions | Wrong API, use of deprecated methods |
| Architecture | Defines layer structure and dependency direction | Files placed in wrong layers |
| Project Structure | Provides a directory map | Repeated file searches -- token waste, response delay |
| Key Conventions | Defines naming and file-structure rules | Inconsistent code generation |
| Getting Started | Provides build/test/run commands | Attempts to run non-existent scripts |

### CONSTRAINT

- Missing Tech Stack: Claude infers the stack -- applies React 18 patterns in a React 19 project or inserts Pages Router code in App Router
- Missing Architecture: without dependency direction knowledge, generates violating code that directly imports infrastructure from the domain layer
- Missing Getting Started: unsure whether `npm start` or `pnpm dev`, repeatedly attempts the wrong build commands

## 3. Tech Stack -- Versioned Table

In the Tech Stack section, record all major technologies with major.minor versions in a table format.

Available APIs differ by version, so a tech name without a version does not let Claude generate correct code.
The table has three columns: area, technology, version.

### CONSTRAINT

- Missing version: applies Next.js 14 APIs in a Next.js 15 project or uses deprecated methods
- List format ("React, TypeScript, Next.js"): cannot determine each technology's role and version, missing inter-technology compatibility issues

### Good

```markdown
## Tech Stack

| Area | Technology | Version |
|------|------------|---------|
| Framework | Next.js (App Router) | 15.2 |
| Language | TypeScript | 5.7 |
| UI | React | 19.0 |
| State | Zustand | 5.0 |
| DB | PostgreSQL + Drizzle ORM | 16 / 0.38 |
| Test | Vitest + Testing Library | 3.0 / 16.1 |
| Package Manager | pnpm | 9.15 |
```

### Bad

```markdown
## Tech Stack

React, TypeScript, Next.js
```

-- No versions. Unclear whether App Router or Pages Router. Package manager and test tools also missing.

## 4. Architecture -- Mermaid Diagram and Dependency Direction

In the Architecture section, visualize layer structure and dependency direction with a Mermaid diagram.

Text description alone cannot precisely convey inter-layer relationships.
Use Mermaid `graph TD` or `flowchart` to express layers and dependency arrows in a single diagram.

### CONSTRAINT

- Text only ("uses Clean Architecture"): "Clean Architecture" has varied interpretations -- Claude arbitrarily interprets and applies a layer structure differing from the project's intent
- Missing dependency direction: ambiguity about "which layer can reference which" leads to gradual accumulation of architecture violations

### Good

````markdown
## Architecture

```mermaid
graph TD
    P["Presentation<br/>(pages, components, hooks)"]
    A["Application<br/>(use-cases, services)"]
    D["Domain<br/>(entities, value-objects)"]
    I["Infrastructure<br/>(repositories, external APIs)"]

    P --> A
    A --> D
    I --> D
```
````

### Bad

```markdown
## Architecture

Uses Clean Architecture.
```

-- No concrete content on which layers exist and how dependencies flow.

## 5. Hierarchical CLAUDE.md Placement

As the project grows, place specialized CLAUDE.md files in subdirectories.

CC supports hierarchical CLAUDE.md loading (E-CC-001), so keep an overall overview at the root and area-specific rules in subdirectories.
Putting all information into the root CLAUDE.md unnecessarily consumes the context window.

### CONSTRAINT

- Concentrating everything at the root: hundreds of lines of CLAUDE.md excessively occupy the context window -- tokens available for actual code analysis decrease
- No subdirectory CLAUDE.md: understanding a specific module's rules requires reading the entire root file -- unnecessary information loading

### Good

```
project/
  CLAUDE.md              # Overall overview, 5 required sections
  src/
    features/
      orders/
        CLAUDE.md        # Orders module rules, type conventions
      payments/
        CLAUDE.md        # Payments module rules, external API constraints
```

### Bad

```
project/
  CLAUDE.md              # 500 lines -- all rules for the entire project in one file
```

-- All module rules concentrated in a single root file, wasting context and hindering navigation.

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| Project identity | 1-2 lines of description below the title | Required |
| Tech Stack section | Tech stack and versions specified in table format | Required |
| Architecture section | Mermaid diagram or layer-structure diagram present | Required |
| Project Structure | Main directories and their roles described | Required |
| Key Conventions | Naming rules and coding conventions present | Required |
| Getting Started | Install/run/test commands present | Required |
| Minimum line count | 50+ lines | Recommended |
| Version specified | Tech stack includes major.minor versions | Recommended |
| Dependency direction | Architecture section includes a dependency-direction summary | Recommended |

## Good Example

> CLAUDE.md is orientation for AI (Claude).
> Whereas README.md is a guide for humans, CLAUDE.md focuses on the context AI needs to understand and work with the code.

`````markdown
# OrderHub -- E-commerce Order Management System

> A back-office application managing the full order lifecycle from order creation to delivery tracking

## Tech Stack

| Area | Technology | Version |
|------|------------|---------|
| Framework | Next.js (App Router) | 15.2 |
| Language | TypeScript | 5.7 |
| UI | React | 19.0 |
| State | Zustand | 5.0 |
| API | tRPC | 11.0 |
| DB | PostgreSQL + Drizzle ORM | 16 / 0.38 |
| Test | Vitest + Testing Library | 3.0 / 16.1 |
| Package Manager | pnpm | 9.15 |

## Architecture

```mermaid
graph TD
    P["Presentation<br/>(pages, components, hooks)"]
    A["Application<br/>(use-cases, services)"]
    D["Domain<br/>(entities, value-objects)"]
    I["Infrastructure<br/>(repositories, external APIs)"]

    P --> A
    A --> D
    I --> D
```

## Project Structure

```
src/
  app/           # Next.js App Router pages
  components/    # Shared UI components
  features/      # Feature modules (orders, products, users)
    orders/
      components/   # Order-specific components
      hooks/        # Order-specific hooks
      services/     # Order business logic
      types/        # Order type definitions
  lib/           # Utilities, helpers
  server/        # tRPC routers, DB schema
```

## Key Conventions

- Components: PascalCase (`OrderList.tsx`)
- Hooks: camelCase with use prefix (`useOrderStatus.ts`)
- Services: camelCase (`orderService.ts`)
- Types: PascalCase with suffix (`OrderCreateInput`, `OrderListResponse`)
- Tests: `*.test.ts(x)` co-location

## Getting Started

```bash
pnpm install
cp .env.example .env.local
pnpm db:migrate
pnpm dev
```
`````

## Bad Example

```markdown
# MyApp

This project is React.
```

Problems with the above Bad example:
- **Missing Tech Stack** -- cannot tell what technologies besides React are used or what the versions are -- Claude uses outdated APIs
- **Missing Architecture** -- without project layer structure, files are placed in the wrong locations
- **Missing Project Structure** -- no directory map, so every task requires Glob/Grep searches -- token waste
- **Missing Key Conventions** -- inconsistent code is generated without naming rules
- **Missing Getting Started** -- unaware of build/test commands, attempts to run non-existent scripts

## Checklist

- [ ] Is the project's purpose clearly stated in 1-2 lines?
- [ ] Does the Tech Stack section list all major technologies with major.minor versions in a table?
- [ ] Does the Architecture section include a Mermaid diagram and dependency direction?
- [ ] Does the Project Structure section describe main directories and their roles in tree format?
- [ ] Does the Key Conventions section include naming rules and file-placement rules?
- [ ] Does the Getting Started section include install, environment setup, run, and test commands?
- [ ] Is it written in 50+ lines?
- [ ] Has the need for specialized subdirectory CLAUDE.md files been considered?
- [ ] Are per-project technology-choice rationales documented?

## Exceptions

- Libraries/packages: Getting Started may be replaced with a reference link to API docs
- Monorepo sub-packages: if common information is inherited from the root CLAUDE.md, each package's CLAUDE.md need only state differences
- Prototypes/PoCs: Architecture and Key Conventions may be abbreviated -- expansion required after stabilization

## DEPENDS

- `readme-design.md` -- role distinction between README.md and CLAUDE.md (README is a human guide; CLAUDE.md is AI orientation)
