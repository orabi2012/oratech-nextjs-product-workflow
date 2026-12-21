# Oratech Next.js Product Workflow

A reusable agent skill for planning, scaffolding, building, and reviewing products that use Next.js, NestJS, and Prisma with PostgreSQL or MySQL. It also covers bilingual interfaces with RTL and LTR layouts.

License: [MIT](LICENSE). Last reviewed: 2026-12.

The current skill version is recorded in [SKILL.md](SKILL.md); see the [changelog](CHANGELOG.md) for release notes.

## Why use it?

The skill gives your agent a repeatable product workflow, from the first requirements conversation through implementation, review, and handover. It helps you:

- Turn an idea into an agreed plan with clear outcomes, decisions, roles, and evidence of completion.
- Build in manageable steps that follow the project's existing architecture and conventions.
- Account for security, Arabic RTL and English LTR, design, accessibility, integrations, and tests when they matter.
- Carry lessons from real product work into imports, exports, synchronization, deployment, and client handover.
- Keep the user in control of consequential product decisions while the agent implements directly by default.

The skill is guidance for the agent, not a guarantee of security or a replacement for project-specific review and testing.

## Installation

With Node.js/npm available, install from [this repository](https://github.com/orabi2012/oratech-nextjs-product-workflow), install the skill using the [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add orabi2012/oratech-nextjs-product-workflow -g
```

Choose Claude Code, Codex, or both when prompted. `-g` makes the skill available across projects. To install only in the current project, run the command from that project's root without `-g`:

```bash
npx skills add orabi2012/oratech-nextjs-product-workflow
```

The repository contains one skill at its root. The installed folder must contain `SKILL.md`, `references/`, and `assets/` (`examples/` is optional); check this after installing. If the repository is private, configure GitHub access for Git, GitHub CLI, or SSH.

### Optional: delegated implementation

The agent implements directly by default and delegates only when you explicitly request it. Delegation requires a compatible, separately installed `codex-delegate`, `claude-delegate`, or `copilot-delegate` skill and its implementer CLI.

**Version and trust.** Delegate skills are third-party code, and their CLIs can write to your working tree. Choose a source you trust, review the skill and its dependencies, and install a specific reviewed commit or version. Check the installed version and the CLI's requirements before use; review updates before installing them. Select the same host and scope as this workflow skill.

Install and sign in to the implementer CLI yourself. The agent does not install, update, or fetch delegate skills or CLIs; it checks the setup using the available read-only checks and asks you to finish any missing step. On native Windows, `claude-delegate` needs WSL2.

### Use

| Host | Invoke with |
| --- | --- |
| Claude Code | `/oratech-nextjs-product-workflow` |
| Codex | `$oratech-nextjs-product-workflow` |

If a new installation does not appear, restart the host application.

### How to update

For an installation managed by the Skills CLI, review the [changelog](CHANGELOG.md) and preserve any local edits before updating. To update the copy installed in a project, run this from that project's root:

```bash
npx skills update oratech-nextjs-product-workflow -p
```

For a global installation, use:

```bash
npx skills update oratech-nextjs-product-workflow -g
```

Follow the prompts and review any security assessment shown by the CLI. If your CLI version does not support these options, consult the [Skills CLI command reference](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) or re-run the appropriate installation command. Update an optional delegation skill separately.

To verify the installed version on Windows, run this PowerShell command from the project root for the shared project installation:

```powershell
Get-Content .agents/skills/oratech-nextjs-product-workflow/SKILL.md -TotalCount 8
```

For a global Codex installation, use:

```powershell
Get-Content "$HOME/.agents/skills/oratech-nextjs-product-workflow/SKILL.md" -TotalCount 8
```

Check `metadata.version` against the current version in this repository's `SKILL.md`. If the shared path is absent, check the installation location for your chosen agent, such as `.claude/skills/oratech-nextjs-product-workflow/SKILL.md` for a project-local Claude Code installation. Updating the installed skill does not necessarily refresh the public skills.sh page or its audit results immediately.

If you installed manually, review the new release and replace the copied skill's `SKILL.md`, `references/`, and `assets/` with the corresponding files from the reviewed release. Preserve your local customizations first, and update each project or global installation you use.

### Manual installation

If the Skills CLI is unavailable, copy the whole skill folder, including `SKILL.md`, `references/`, and `assets/`, to the appropriate location:

| Host | All projects | One project |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/oratech-nextjs-product-workflow/` | `<project>/.claude/skills/oratech-nextjs-product-workflow/` |
| Codex | `~/.agents/skills/oratech-nextjs-product-workflow/` | `<project>/.agents/skills/oratech-nextjs-product-workflow/` |

Keep the folder name and the `name` in `SKILL.md` identical. For a project installation, commit the copied files so teammates receive the skill with the project.

## When to use it

Use it for a product or substantial feature on this stack, especially when the work spans requirements, data, API, UI, permissions, or operations:

| Stage | Use it to |
| --- | --- |
| New idea | Interview you, identify decisions and risks, and prepare a technical plan. |
| Starting implementation | Create a scaffold from the approved plan. |
| Feature or fix | Scope, implement, and verify a development step in an existing product. |
| UI and UX | Design or review a screen in the context of the product, including responsive layouts, RTL/LTR, and motion when relevant. |
| Review | Check a feature or PR against its requirements, security boundaries, and relevant tests. |
| Release or handover | Plan deployment, migration, recovery, and the client operator's handover. |

For an isolated React question, a small CSS change, or a project on a different stack, use a more focused skill instead.

## How to use it

After [installation](#installation), invoke the skill in your agent and describe the outcome you want. You can write the request in Arabic or English.

For Codex:

```text
$oratech-nextjs-product-workflow

I want to build an event management product. Ask me the important
questions and prepare a technical plan before implementation.
```

For Claude Code:

```text
/oratech-nextjs-product-workflow

Review the project and implement the next agreed development step.
```

Other examples:

- **Scaffold:** “Create the base scaffold from the approved plan.”
- **Feature:** “Add an Excel import with a preview, error report, and role-based access.”
- **Design:** “Design the registration page for the existing brand and check mobile and RTL.”
- **Review:** “Review this feature for authorization, security, and relevant tests.”
- **Handover:** “Prepare a deployment and handover plan, including backup and restore verification.”

The agent implements directly unless you explicitly request delegation. For a new project or a step that requires a specification, approve the plan or step specification before implementation. Design and delegation skills are optional and used only when available and relevant.

## How it works

1. Inspect the repository and any existing brief or plan.
2. Ask focused questions about decisions that affect the architecture or next step, and scale the approach to the product's risks and operating environment.
3. Record the technical plan, including role and data boundaries, integration ownership, security controls, chosen packages, language behavior, and verifiable development steps.
4. When asked to start implementation, create a working scaffold or implement the selected step. For UI work, establish a visual direction and review the rendered result, including RTL/LTR and motion where relevant.
5. Run risk-appropriate verification and the project's required checks; update the plan to reflect what was built.

The workflow covers secure imports and role-scoped exports, session and outbound-connection security, resilient integration and migration decisions, and deployment or client handover when applicable. Complementary design skills may be used when already installed and relevant; they are optional.

Planning and scaffolding stop for your approval of the plan before any code is generated.

For a new project, the suggested plan location is `docs/technical-plan.md` in that project's repository. The templates here are starting points and can be adapted to its conventions.

## Contents

| Path | Purpose |
| --- | --- |
| [SKILL.md](SKILL.md) | Skill entry point and workflow routing |
| [references/technical-planning.md](references/technical-planning.md) | Planning interview and development-step guidance |
| [references/scaffolding.md](references/scaffolding.md) | Base scaffold guidance |
| [references/architecture.md](references/architecture.md) | Application, data, and integration decisions |
| [references/database.md](references/database.md) | PostgreSQL and MySQL selection, provider-specific behavior, migrations and recovery |
| [references/engineering-standards.md](references/engineering-standards.md) | Security, API, data, and operational standards |
| [references/web-ui.md](references/web-ui.md) | Next.js UI and bilingual RTL/LTR behavior |
| [references/design-motion.md](references/design-motion.md) | Visual direction, motion, visual review and optional complementary design skills |
| [references/testing.md](references/testing.md) | Guard tests that enforce cross-cutting rules, and Playwright run discipline |
| [references/in-app-help.md](references/in-app-help.md) | In-app practice demos built from captured screens, per role and page |
| [references/step-loop.md](references/step-loop.md) | Seven-stage cycle (plan, build, test, simplify, re-test, commit, next), spec rules, verification ladder |
| [references/delegation.md](references/delegation.md) | Choosing, installing, checking and using a `*-delegate` skill |
| [references/review.md](references/review.md) | Review workflow and report format |
| [references/security-checklist.md](references/security-checklist.md) | Checkable security items |
| [references/deployment.md](references/deployment.md) | Container, environment, release and client-handover decisions |
| [references/official-documentation.md](references/official-documentation.md) | Official documentation to check for version-sensitive choices |
| [assets/technical-plan-template.md](assets/technical-plan-template.md) | Technical plan template |
| [assets/step-spec-template.md](assets/step-spec-template.md) | Development-step specification template |
| [assets/implementer-brief-template.md](assets/implementer-brief-template.md) | Optional self-contained brief for a delegated implementer |
| [examples/technical-plan-bookshelf.md](examples/technical-plan-bookshelf.md) | Filled-in sample plan for a small bilingual product |

## Maintenance

Keep the folder name and the `name` in `SKILL.md` identical: `oratech-nextjs-product-workflow`. Update guidance when stack versions or project practices change, and verify version-sensitive decisions against the linked official documentation. Keep project-specific requirements and package versions in the project's technical plan rather than in this reusable skill.
