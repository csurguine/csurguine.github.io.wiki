AGENTS.md: The README for AI Coding Agents

AI coding agents are moving from novelty to default. They can draft features, refactor, fix bugs, and open pull requests with minimal prompting. The upside is obvious: speed and leverage. The downside is also obvious: they guess.

When an agent guesses, it burns time in the same places humans do when they are new to a codebase, except it can do it faster and at scale. Wrong package. Wrong install command. Wrong test target. “Fixed” something that broke conventions. Opened a PR that looks plausible but fails CI.

That is the gap AGENTS.md is designed to close.

If README.md is the welcome sign for humans, AGENTS.md is the welcome sign for AI coding agents.

The README analogy that makes it click

Most teams already understand why README.md exists:
	•	What is this project
	•	How do I run it
	•	Where do I start
	•	What are the rules of the road

That is what a new human needs to stop guessing and start contributing.

An AI coding agent has the same need, but it cares less about mission statements and more about executable reality:
	•	Which package do I change
	•	Which install command actually works here
	•	Which test and lint commands are expected
	•	What will CI run
	•	What PR format is required
	•	What areas are off-limits

So the clean mental model is:
	•	README.md explains the project to humans
	•	AGENTS.md explains the workflow to agents

Both reduce friction. Both prevent expensive misunderstandings. They just target different readers.

What goes wrong without AGENTS.md

Even strong agents are limited by context. If the repo does not tell them how it works, they infer.

Common failure modes:
	1.	They run the wrong commands.
They try npm install in a pnpm repo, or they run a root test command that does not include package scoped checks.
	2.	They pick the wrong place to edit.
In monorepos, “the code” is rarely in one place. Agents may modify a shared library when the intent was to change a single package.
	3.	They waste cycles exploring.
Humans will ask someone. Agents will scan. That is time, tokens, and sometimes confusion.
	4.	They create PRs that do not match your standards.
Title formats, lint requirements, test expectations, and “add tests when changing code” are not universal defaults.

AGENTS.md is the lowest-friction way to codify these expectations in one file.

What AGENTS.md is, and what it is not

AGENTS.md is a Markdown file in your repo that gives AI coding agents instructions for working effectively in that repo.

It is not a replacement for:
	•	README.md (project overview, onboarding)
	•	CONTRIBUTING.md (human contribution process, philosophy, broader policies)
	•	Architecture docs (design rationale, decision records)

Instead, it complements them by being:
	•	Short
	•	Actionable
	•	Command-focused
	•	Opinionated about what must pass before a PR is ready

A helpful rule: if a sentence could be turned into a terminal command or a validation step, it belongs in AGENTS.md.

What a good AGENTS.md contains

A solid AGENTS.md usually answers these questions:

1) How do I navigate the repo quickly

Especially in monorepos, include shortcuts to locate the relevant package or app.

2) How do I install dependencies correctly

Agents frequently choose the wrong installation strategy, particularly with workspaces, filters, and lockfiles.

3) How do I run the same checks CI will run

This is the single highest ROI section. List the commands, and make it clear what must be green before opening a PR.

4) What are the PR rules

Title format, scope conventions, and required local checks before commit are easy to forget and expensive to enforce later.

5) What guardrails matter most

This can include “add or update tests” and “do not make sweeping refactors unless asked”.

A concrete example

Here is an example AGENTS.md for a React and Vite monorepo using pnpm and turbo. It is intentionally executable.

# AGENTS.md

## Dev environment tips
- Use `pnpm dlx turbo run where <project_name>` to jump to a package instead of scanning with `ls`.
- Run `pnpm install --filter <project_name>` to add the package to your workspace so Vite, ESLint, and TypeScript can see it.
- Use `pnpm create vite@latest <project_name> -- --template react-ts` to spin up a new React + Vite package with TypeScript checks ready.
- Check the name field inside each package's package.json to confirm the right name. Skip the top-level one.

## Testing instructions
- Find the CI plan in the `.github/workflows` folder.
- Run `pnpm turbo run test --filter <project_name>` to run every check defined for that package.
- From the package root you can just call `pnpm test`. The commit should pass all tests before you merge.
- To focus on one step, add the Vitest pattern: `pnpm vitest run -t "<test name>"`.
- Fix any test or type errors until the whole suite is green.
- After moving files or changing imports, run `pnpm lint --filter <project_name>` to be sure ESLint and TypeScript rules still pass.
- Add or update tests for the code you change, even if nobody asked.

## PR instructions
- Title format: [<project_name>] <Title>
- Always run `pnpm lint` and `pnpm test` before committing.

Why this works:
	•	It reduces repo exploration.
	•	It encodes the real workflow, not an aspirational one.
	•	It makes quality expectations explicit.

Monorepos: global vs local AGENTS.md

Monorepos are where agents most need help, and where AGENTS.md can be most effective.

A pattern that works well:
	•	Put a root AGENTS.md with global rules, shared tooling, and cross-cutting constraints.
	•	Put smaller AGENTS.md files inside packages that have unique commands, test entry points, or conventions.

Your goal is that an agent working inside packages/foo does not need to guess how foo differs from bar.

If you do this, keep the package-level file short and refer back to root rules rather than duplicating them.

Writing AGENTS.md that agents actually follow

Agents behave better when instructions are:
	1.	Specific
“Run tests” is vague. “Run pnpm turbo run test --filter <project_name>” is executable.
	2.	Ordered by workflow
Navigation, install, run checks, open PR.
	3.	Clear about must vs should
Use direct language for non-negotiables like “must pass CI” or “always run lint and tests before committing”.
	4.	Minimal
Do not turn it into a second contributing guide. Agents need the shortest path to correct behavior.
	5.	Updated when CI changes
The fastest way to make the file useless is to let it drift from reality.

Guardrails: preventing “helpful” damage

The best use of AGENTS.md is not only speed. It is also control.

Add guardrails where your team has the highest risk:
	•	“Do not refactor unrelated files”
	•	“Avoid broad formatting changes”
	•	“No dependency upgrades unless asked”
	•	“Do not change public APIs without updating docs and tests”
	•	“Prefer small PRs”

These are simple sentences that prevent hours of review churn.

How to roll it out without a big process change

A lightweight rollout plan:
	1.	Start with a 30 minute draft focused on commands and PR rules.
	2.	Use it with one agent-assisted task and watch where it still guesses.
	3.	Add one or two lines that would have prevented the guess.
	4.	Repeat for 2 to 3 tasks.
	5.	Share it with the team as the place to put “agent friction” fixes.

The file becomes a living “tribal knowledge capture” tool, but in a format that is directly useful to automation.

A simple template you can copy

# AGENTS.md

## Repository map
- <Where the main code lives>
- <How to find the right package or module>

## Setup
- Install: `<command>`
- Env vars: `<where they are documented>`
- Common pitfalls: `<one or two bullets>`

## Development workflow
- Run tests: `<command>`
- Run lint: `<command>`
- Typecheck or build: `<command>`
- CI reference: `<path to workflows>`

## PR rules
- Title format: `<format>`
- Required checks before commit: `<commands>`
- Testing expectations: `<add or update tests>`

## Guardrails
- Avoid: `<sweeping refactors, dependency bumps, mass formatting>`
- Do not touch: `<paths or files>`

The payoff

When AGENTS.md is good, you see it quickly:
	•	Higher CI pass rate on agent-authored PRs
	•	Less back-and-forth in code review
	•	Faster onboarding for new engineers who also benefit from “run this, not that”
	•	More predictable outcomes when you delegate work to an agent

Just like a good README.md, the goal is not documentation for its own sake. The goal is fewer wrong turns.

Q1: What is the single most expensive “guess” an agent makes in your repo today, wrong commands, wrong location, or wrong scope?
Q2: Which guardrail would save you the most review time: banning sweeping refactors, banning dependency bumps, or enforcing smaller PRs?
Q3: If your CI pipeline changed tomorrow, what is the minimum set of commands you would want an agent to run locally before opening a PR?
Q4: Where should truth live when there is a conflict: AGENTS.md, CONTRIBUTING.md, or the CI workflow itself?
Q5: What would you track to prove impact, CI pass rate, review iterations, time to merge, or regressions post-merge?