# AGENTS.md in Practice  
A practical guide to documenting how AI coding agents should work in your repository

## Why this exists  
Most teams already maintain a `README.md`. It orients humans: what the repo is, how to run it, and how to contribute.

As AI coding agents become common, teams need the same kind of orientation for non-human contributors. `AGENTS.md` is a lightweight, repo-local instruction file that tells AI coding agents how to operate in your project without guessing.

A good mental model:

- `README.md` answers: What is this project and how do I get started?
- `AGENTS.md` answers: How should an agent make changes here safely and correctly?

This distinction matters because agents tend to fail in predictable ways:
- They run the wrong command in a monorepo and validate the wrong package  
- They skip important checks that CI will enforce anyway  
- They change files with hidden coupling, then break builds downstream  
- They open PRs that do not match your team conventions

`AGENTS.md` turns tribal knowledge into explicit, repeatable instructions.

## What an “agent” means in this context  
An AI coding agent is a tool that can read and modify code, run commands, and open pull requests. It might be integrated into an IDE, a CLI, or a hosted workflow. The point is consistent: it produces code changes, so it needs consistent operating instructions.

## What belongs in AGENTS.md  
`AGENTS.md` should be short, operational, and testable. Prefer instructions that can be executed or checked, not vague advice.

Good content types:
- Navigation shortcuts for monorepos  
- Correct dependency install commands  
- The exact lint, test, and typecheck commands CI expects  
- How to scope changes to one package or module  
- PR title conventions and required pre-commit steps  
- “Do not touch” boundaries, if they exist  
- Pointers to deeper docs, like `.github/workflows`, `CONTRIBUTING.md`, architecture docs

Avoid:
- Long narrative history  
- Full onboarding guides for humans  
- Philosophy or non-actionable guidance  
- Instructions that are rarely true, like “run all tests always” in huge repos

## Where to place it  
Common patterns:
- Repo root `AGENTS.md` for default rules  
- Additional `AGENTS.md` files inside packages for monorepos  
- A “nearest file wins” approach so package-level rules override global rules in that area

If you adopt package-level files, make sure the root `AGENTS.md` explicitly explains precedence so humans and agents do not disagree about which instructions apply.

## A worked example for a JavaScript monorepo  
Below is an example structure, based on a `pnpm` plus Turborepo setup. This is the kind of detail that prevents agents from thrashing.

### Dev environment tips  
- Use Turborepo discovery rather than scanning folders
- Install dependencies with filters so tooling resolves in the right workspace context
- Use a known-good scaffolding command for new packages

~~~bash
pnpm dlx turbo run where <project_name>
pnpm install --filter <project_name>
pnpm create vite@latest <project_name> -- --template react-ts
~~~

### Testing and validation  
Your goal is to give agents one reliable path to green CI:
- Where to find CI definitions  
- How to run the same checks locally  
- How to narrow to a single package  
- How to isolate a single test when debugging

~~~bash
# find CI expectations
ls .github/workflows

# run every check defined for a specific package
pnpm turbo run test --filter <project_name>

# from the package root, run the default test script
pnpm test

# run a targeted Vitest test by name
pnpm vitest run -t "<test name>"

# run lint and type checks for a package
pnpm lint --filter <project_name>
~~~

### PR instructions  
A small amount of process reduces PR churn:
- Title format and scope conventions  
- Minimum local checks before committing  
- Expectations about tests when code changes

Example rules:
- Title format: `[<project_name>] <Title>`
- Before committing: run `pnpm lint` and `pnpm test`
- Add or update tests for changed behavior, even if not requested

## Turning AGENTS.md into an operating contract  
You get the best results when `AGENTS.md` makes implicit expectations explicit.

### Make “definition of done” concrete  
Prefer this:
- “Run `pnpm turbo run test --filter <project_name>` and fix failures until green”

Over this:
- “Make sure tests pass”

Agents follow concrete instructions. Humans appreciate them too.

### State scope boundaries  
If an agent should avoid broad refactors, say so. Examples:
- “Do not reformat unrelated files”  
- “Do not upgrade dependencies unless requested”  
- “Avoid cross-package refactors unless the change requires it”  
- “Limit changes to the package under `<project_name>` unless tests fail outside it”

These guardrails are often the difference between a useful PR and a disruptive one.

### Call out high-risk areas  
If there are directories with security or compliance constraints, mark them clearly. Examples:
- “Do not modify authentication flows without explicit approval”  
- “Do not change database migrations without coordination”  
- “Do not touch production configuration files”  

If you have formal policies, link to them and keep `AGENTS.md` short.

## Recommended template  
You can use this as a starting point and tailor it to your repository.

~~~markdown
# AGENTS.md

## Scope and precedence
- This file applies to the entire repository unless a closer AGENTS.md exists in a subdirectory.
- If multiple files apply, the closest file to the working directory takes precedence.

## How to navigate the repo
- <How to locate packages, services, modules>
- <Any repo-specific shortcuts>

## Setup and install
- <Preferred package manager>
- <Workspace install patterns>
- <Environment setup constraints>

## Build, test, lint, typecheck
- CI is defined in: <path>
- Required checks before PR:
  - <lint command>
  - <test command>
  - <typecheck command>
- How to run checks for a single module:
  - <filtered commands>

## Change guidelines
- Prefer small, scoped PRs
- Avoid formatting unrelated files
- Avoid dependency upgrades unless requested
- Add or update tests when behavior changes

## PR conventions
- Title format: <format>
- PR description should include:
  - What changed
  - Why it changed
  - How it was validated
~~~

## Integration patterns that increase reliability  
`AGENTS.md` works best when it aligns with the same sources of truth your team already uses.

### Align with CI  
If your repo has CI workflows, point the agent to them and mirror key commands. A simple rule:
- If CI runs it, list how to run it

This reduces “works on my machine” differences between agent and CI.

### Encourage agents to report validation  
A practical convention is to ask agents to include the commands they ran in the PR description. Example:
- “Validation: `pnpm lint --filter foo` and `pnpm turbo run test --filter foo`”

This helps reviewers quickly judge quality, even if they do not trust the agent.

### Use package-level AGENTS.md for monorepos  
For monorepos, package-level files are often the highest leverage:
- Root file: global rules and shared tooling  
- Package file: package-specific commands, owners, known pitfalls

This keeps instructions accurate and avoids one giant doc that goes stale.

## Common anti-patterns  
### Overloading it with human onboarding  
If a section is primarily for humans, move it to `README.md` or `CONTRIBUTING.md` and link to it.

### Vague quality statements  
“Keep code clean” is not actionable. Replace it with specific patterns:
- “Run lint and tests”  
- “Do not change public API without updating docs”  
- “Add tests for new behavior”  

### Commands that do not work everywhere  
Agents will try what you write. If a command is conditional, say when it applies:
- “If you changed TypeScript types, run …”  
- “If you changed API schema, run …”  

## Rollout checklist  
If you are introducing `AGENTS.md` to an existing repo, this sequence usually works well:

1. Write the minimal version that covers navigation, install, and CI parity  
2. Run an agent against a small change and observe failure points  
3. Add only the missing instructions that would have prevented the failure  
4. Add package-level files where teams have different workflows  
5. Periodically prune it so it stays short and trustworthy

A short, correct `AGENTS.md` beats a comprehensive, outdated one.

## FAQ  
### Is AGENTS.md a replacement for README.md?  
No. `README.md` explains the project. `AGENTS.md` explains how an automated contributor should operate.

### Should it be machine-parseable?  
It can be, but it does not have to be. Clarity and correctness matter more than formal schema. If you want structure, use headings and bullet lists consistently.

### What if our workflow changes frequently?  
Keep `AGENTS.md` focused on stable commands and link to the real sources of truth, like CI workflows. Update it when you notice repeated agent failures.

### What if we do not use AI agents?  
It can still help. The content is often the same advice you give a new engineer, just written as explicit operational steps.

## Closing  
If you already maintain a `README.md` for humans, `AGENTS.md` is the next small investment that reduces friction when AI tools participate in your development workflow.