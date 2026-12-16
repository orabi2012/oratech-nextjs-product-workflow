---
name: oratech-nextjs-product-workflow
description: Use when planning, scaffolding, building a step of, or reviewing a product on Next.js + NestJS + Prisma/PostgreSQL, especially bilingual RTL/LTR (Arabic/English). Triggers include "plan a product", "technical plan", "scaffold the project", "implement the next step", "review this feature/PR", "add Arabic/RTL support", "add in-app help" or a user guide inside the product, "deploy to a server", "cut a release", "hand over to a client". Not for isolated Next.js/React questions or other stacks (Express, Angular, Drizzle, TypeORM, non-web).
metadata:
  version: "1.5.0"
---

# Next.js product workflow

Make a change understandable, testable, and ready for the project's own release process. Discover the repository's conventions first; the patterns here are starting points, not requirements to retrofit into an existing app.

## Start with the project

1. Read repository instructions, current docs, package scripts, relevant code, and the working tree. Compare plans with implemented behavior.
2. Identify the scope and any real product or policy decisions. Offer options with a recommendation when the choice is the user's.
3. Follow the existing architecture, locales, tests, deployment flow, and contribution rules. Do not infer a client-specific product, monorepo, or branch names from this skill.
4. **Ask the implementation mode once per project** unless the plan or repository instructions already record it: implement directly (the current agent only), or delegate implementation to Codex, Claude Code, or Copilot ([Delegation](#delegation-optional)). Recommend direct implementation when unsure. Record the answer in the plan's **Decisions and risks** and do not ask again each step; the user can change it at any time.

## Route by task

| Task | Do this |
| --- | --- |
| New project or major rebuild | Run [technical planning](references/technical-planning.md); write the plan from [the template](assets/technical-plan-template.md) |
| "Start the project" | Only after the plan is approved: [base scaffold](references/scaffolding.md) |
| Feature or fix | [Step workflow](references/step-loop.md): plan, build, test, simplify, re-test, commit, next; spec from [the template](assets/step-spec-template.md) when the rules there require one |
| In-app help: teaching users their tasks inside the product | [In-app help](references/in-app-help.md) |
| Review a feature, diff, or PR | [Review workflow](references/review.md) |
| Deploy, cut a release, or hand over to a client | [Deployment](references/deployment.md) (developer server, client package, rehearsal, workflow shape) |
| Delegated implementation (optional) | [Delegation](#delegation-optional), setup and use in [delegation](references/delegation.md) |

**Approval gate:** do not scaffold or implement until the user has approved the plan (status `agreed`) or the step spec. Keep working only on independent planning questions while waiting.

## Read when

- [Architecture](references/architecture.md): designing modules, shared rules, auth, data, workflows, integrations.
- [Engineering standards](references/engineering-standards.md): code structure, data, API, and error behavior.
- [Security checklist](references/security-checklist.md): implementing or reviewing anything that touches auth, input, secrets, uploads, headers, dependencies, or Prisma migrations.
- [Web UI](references/web-ui.md): Next.js screens, URL state, accessibility, bilingual RTL/LTR, dark theme, browser checks.
- [Testing](references/testing.md): adding a route, page, query or rule that must hold everywhere (guard tests), or writing and running browser tests.
- [Deployment](references/deployment.md): CI, containers, environment configuration, release and client-handover work only.
- [Official documentation](references/official-documentation.md): scaffolding, dependency changes, or version-sensitive Next.js, NestJS, Prisma, Docker, PostgreSQL behavior.

Apply a pattern only when its premise matches the project. Preserve established contracts; add no infrastructure for a hypothetical future use.

## Delegation (optional)

Follow the implementation mode chosen at project start (step 4 above); with no recorded choice, implement directly. When the developer chooses delegation, follow [delegation](references/delegation.md): confirm the matching `codex-delegate`, `claude-delegate`, or `copilot-delegate` skill the developer has reviewed and installed is present and its CLI is signed in, using read-only checks only. Never install, update, or fetch a delegate skill or CLI yourself; installation is the developer's step, described in the README. Then brief the implementer with [the implementer brief](assets/implementer-brief-template.md). If a check fails, say which one and offer to implement directly. Always review the diff and run the checks yourself ([review step](references/step-loop.md#3-test)). A delegated implementer never commits, pushes, or deploys; the orchestrator commits in stage 6, after the test, simplify and re-test stages.

## Use context efficiently

- Load only the reference for the current task; in an existing repo, find the relevant plan section, code, and tests rather than rereading everything.
- One source of truth per layer: plan holds cross-step decisions, a spec links to it, a brief links to the spec.
- Ask only questions that change the next decision; record the rest and proceed with independent work.
- Verify the changed behavior first, then the broader checks the repository or risk requires.

## Completion

Run the checks that exist and matter. State what passed, failed, or could not run; never call a change verified on an implementer's report alone. Every step ends with the cycle in the step workflow: plan, build, test, simplify, re-test, commit with the user's own git identity, then report and move to the next step. Do not push, merge, or deploy unless the user asks. Summarize changed behavior, decisions, and follow-up.
