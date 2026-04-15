# README.md Authoring Guide

> WHY: Claude uses README.md as the first entry point for understanding a project.
> When the README is incomplete, Claude guesses install commands or attempts to run non-existent scripts.
> Not following GitHub README standards (makeareadme.com) and shields.io badge conventions [E-IS-014]
> prevents the tech stack from being understood at a glance, and missing prerequisites cause repeated environment-setup failures.
> README.md is **a guide for humans**, serving a different role from CLAUDE.md which is for AI.

## SOURCE

| Evidence ID | Evidence | Type | Source |
|-------------|----------|------|--------|
| E-IS-014 | README.md authoring standard -- structured project description, installation, usage + shields.io badge convention | INDUSTRY_STD | GitHub README best practices, makeareadme.com, shields.io |

## Scope

- paths: `README.md`
- target: All tasks related to creating a new README.md or reviewing an existing one

## 1. Project Description

Describe the problem this project solves in 1-2 lines [E-IS-014].

Focus on user value rather than technical implementation. Place it just below the title so visitors read it first.

### CONSTRAINT

- Missing project description: visitors must guess the purpose from the repository name alone, and Claude generates only technical suggestions without business context
- Tech-centric description: "A Next.js-based application" does not convey what the project does -- domain understanding impossible

### Good

```markdown
# order-management

> A back-office API server managing e-commerce orders from creation to delivery tracking
```

### Bad

```markdown
# order-management

A full-stack web application built with Next.js.
```

-- Only explains "what it was built with", not "what it does". Impossible to tell whether it is an order management system, a blog, or a dashboard.

## 2. Tech Stack Badges

Use shields.io badges to visualize major technologies and versions, build status, and test coverage [E-IS-014].

Place badges just below the project description so visitors grasp the tech stack at a glance. Include both tech name and version in each badge.

### CONSTRAINT

- Missing tech stack: without knowing which language, framework, or runtime is used, one must infer from package.json or source code -- time waste and risk of omission
- Missing version: tech names without versions may cause code to be generated with outdated APIs or incompatible patterns

### Good

```markdown
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)
![Next.js](https://img.shields.io/badge/Next.js-15.2-black)
![License](https://img.shields.io/badge/License-MIT-green)
![CI](https://github.com/org/myapp/actions/workflows/ci.yml/badge.svg)
![Coverage](https://img.shields.io/badge/Coverage-87%25-brightgreen)
```

### Bad

```markdown
Uses React, TypeScript, Next.js.
```

-- No versions, no visual identification, no build/coverage status.

## 3. Step-by-Step Guide

Provide copy-paste-ready commands in the order prerequisites -> installation -> environment setup -> run -> test [E-IS-014].

Each step must be independently executable. List prerequisites first to prevent installation failures in unprepared environments.

### CONSTRAINT

- Missing prerequisites: without knowing Node.js version, DB, or runtime requirements, installation repeatedly fails -- time wasted solely on environment setup
- Missing installation guide: users must guess between `npm install`, `pnpm install`, or `yarn` -- wrong package manager causes lockfile conflicts
- Unclear run guide: "run it" alone forces users to try `npm start`, `npm run dev`, `next dev` via trial and error

### Good

````markdown
### Prerequisites

- Node.js >= 22
- pnpm >= 9.15
- PostgreSQL 16

### Installation

```bash
git clone https://github.com/org/myapp.git
cd myapp
pnpm install
```

### Environment Setup

```bash
cp .env.example .env.local
# Open .env.local and fill in DB connection details
```

### Run

```bash
pnpm dev          # Development server (http://localhost:3000)
pnpm build        # Production build
pnpm start        # Production server
```

### Test

```bash
pnpm test         # Unit tests
pnpm test:e2e     # E2E tests
pnpm test:cov     # Coverage report
```
````

### Bad

```markdown
## Usage

Download the code and run it.
```

-- No concrete commands. Package manager, run command, and prerequisites are all unknown.

## 4. Directory Structure

Show the project's key directories and each directory's role in tree format [E-IS-014].

Rather than listing every file, explain the purpose and responsibility of the key directories. Visitors should be able to quickly judge where to find code.

### CONSTRAINT

- Missing directory structure: new contributors do not know where to add files, and Claude must Glob the entire project every time -- token waste and response delay
- Missing role explanation: showing only a directory tree without explaining each directory's responsibility leads to files placed in the wrong location

### Good

```markdown
## Project Structure

src/
  app/            # Next.js App Router pages
  components/     # Shared UI components
  features/       # Feature modules
    orders/       # Order management
    products/     # Product management
  lib/            # Utilities, helpers
  server/         # API routers, DB schema
```

### Bad

```markdown
## Structure

It is organized into several folders.
```

-- Cannot tell which folders exist and what each is responsible for.

## 5. Contribution Guide

Provide guidance on issue reporting, branching strategy, PR rules, and code style [E-IS-014].

Essential for open-source projects; recommended for team projects to onboard new members. Split the detailed content into a `CONTRIBUTING.md` file and link to it from the README.

### CONSTRAINT

- Missing contribution guide: new contributors commit directly to main or use the wrong target branch for PRs -- code review chaos and merge conflicts
- Missing PR rules: without knowing commit message format or review process, contributors create PRs inconsistent with project conventions, triggering repeated rejection-rewrite cycles

### Good

```markdown
## Contributing

1. First, register an issue
2. Create a `feature/*` or `fix/*` branch
3. Submit a PR against the `develop` branch
4. Merge after code review approval

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.
```

### Bad

```markdown
(No contribution guide section)
```

-- Without branching strategy and PR rules, each contributor works in their own way, destroying consistency.

## Required Patterns (Validation Items)

Items checked during validation:

| Item | Criterion | Required/Recommended |
|------|-----------|:--------------------:|
| Project description | 1-2 lines of purpose below the title [E-IS-014] | Required |
| Installation guide | Copy-paste-ready commands in `## Installation` or similar section | Required |
| Run guide | `## Usage` or `## Getting Started` section present | Required |
| Tech stack | List of technologies or badges present [E-IS-014] | Required |
| Directory structure | Main directories and their roles described | Recommended |
| Badges | Tech stack/build status visualized with shields.io badges [E-IS-014] | Recommended |
| License | License information or file reference present | Recommended |
| Contribution guide | CONTRIBUTING section or file reference present | Recommended |

## Good Example

> README.md is **a guide for humans**. Unlike CLAUDE.md, it focuses on the information humans need to use and contribute to the project, such as installation, usage, and contribution.

`````markdown
# order-management

> A back-office API server managing e-commerce orders from creation to delivery tracking

![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue)
![Next.js](https://img.shields.io/badge/Next.js-15.2-black)
![License](https://img.shields.io/badge/License-MIT-green)
![CI](https://github.com/org/order-management/actions/workflows/ci.yml/badge.svg)
![Coverage](https://img.shields.io/badge/Coverage-87%25-brightgreen)

## Key Features

- Order CRUD and status management (create -> payment -> shipping -> complete)
- Real-time shipping tracking integration
- Admin dashboard (sales statistics, order status)
- Webhook-based external system integration

## Tech Stack

| Area | Technology |
|------|------------|
| Runtime | Node.js 22 |
| Framework | Next.js 15.2 (App Router) |
| Language | TypeScript 5.7 |
| Database | PostgreSQL 16 + Drizzle ORM |
| Cache | Redis 7 |
| Test | Vitest + MSW |
| CI/CD | GitHub Actions |

## Getting Started

### Prerequisites

- Node.js >= 22
- pnpm >= 9.15
- PostgreSQL 16
- Redis 7

### Installation

```bash
git clone https://github.com/org/order-management.git
cd order-management
pnpm install
```

### Environment Setup

```bash
cp .env.example .env.local
# Open .env.local and fill in DB connection details
```

### Run

```bash
pnpm dev          # Development server (http://localhost:3000)
pnpm build        # Production build
pnpm start        # Production server
```

### Test

```bash
pnpm test         # Unit tests
pnpm test:e2e     # E2E tests
pnpm test:cov     # Coverage report
```

## Project Structure

```
src/
  app/            # Next.js App Router pages
  components/     # Shared UI components
  features/       # Feature modules
    orders/       # Order management
    products/     # Product management
  lib/            # Utilities
  server/         # API routers, DB schema
```

## Contributing

1. First, register an issue
2. Create a `feature/*` or `fix/*` branch
3. Submit a PR against the `develop` branch
4. Merge after code review approval

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details.

## License

MIT License - see the [LICENSE](./LICENSE) file.
`````

## Bad Example

```markdown
# order-management

A project that manages orders.

## Usage

Download the code and run it.
```

Problems with the above Bad example:
- **Insufficient project description** -- "manages orders" alone does not reveal the scope (creation, payment, delivery) handled
- **Missing tech stack** -- language, framework, runtime are entirely unknown, maximizing the barrier to code contribution
- **Missing installation guide** -- without concrete commands like `git clone`, `pnpm install`, the project cannot be started
- **Unclear run guide** -- "run it" does not indicate which command to use
- **Missing prerequisites** -- without knowing Node.js, DB, etc., installation failures repeat
- **Missing contribution guide** -- without branching strategy and PR rules, contributions go in wrong directions

## Checklist

- [ ] Is the problem the project solves stated clearly in 1-2 lines? [E-IS-014]
- [ ] Is the tech stack and versions visualized with shields.io badges? [E-IS-014]
- [ ] Are prerequisites (Node.js, DB, runtime, etc.) specified?
- [ ] Is the installation guide provided as copy-paste-ready commands?
- [ ] Are environment setup (.env, etc.) instructions included?
- [ ] Is the development server run command present?
- [ ] Is there a test execution method?
- [ ] Are the project directory structure and each directory's role described?
- [ ] Is contribution guidance (branching strategy, PR rules) provided?
- [ ] Is license information present?

## Exceptions

- Private internal tools: contribution guide and license may be omitted
- Libraries/packages: focus on API docs and usage examples rather than directory structure
- Monorepo sub-packages: if common information is inherited from the root README, each package's README need only state differences

## DEPENDS

- `claude-md-design.md` -- role distinction between CLAUDE.md and README.md (CLAUDE.md is AI orientation; README.md is a human guide)
- `git.md` -- branching strategy reference in the contribution guide
- `team.md` -- PR rules reference in the contribution guide
