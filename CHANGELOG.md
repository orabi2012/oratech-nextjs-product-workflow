# Changelog

Versions are git tags (`vX.Y.Z`) with a matching GitHub Release. The installed version is in `SKILL.md` under `metadata.version`.

## 1.6.0 - 2026-12-21

- Support PostgreSQL or MySQL with explicit provider selection, version-aware Prisma procedures and database-specific operational guidance.
- Add lessons on integration ownership and recovery, report scope, security evidence, brand provenance and separate identity and business states.
- Strengthen threat planning, session revocation, outbound destination and file handling checks, and evidence-based dependency advisory triage.
- Document role/action evidence, safe import and retry decisions, and risk-based test coverage.
- Add visual design and motion guidance for prototypes, reusable components, accessible animation and visual review.
- Optionally use reviewed, installed design skills for research, implementation and review; reserve independent design councils for explicit requests.
- Scale planning, verification and handover to the operating profile and risks; clarify when cache, CSP and theme choices apply.
- Distinguish best-effort effects from transactional outbox delivery, and specify migration ownership and rollback compatibility.
- Default to direct implementation; use delegation only when the user explicitly requests it.
- Strengthen the delegate skill trust boundary and clarify which read-only checks establish CLI availability versus sign-in status.
- Replace the third-party delegate repository link and moving-branch installation example with source review and version-pinning guidance.

## 1.5.0 - 2026-12-16

- New `references/in-app-help.md`: help as practice demos (pictures of the product with made-up data, a spot to press, a gliding pointer), offered by a **?** button per page and role; capture script, manifest, guard tests and the rule that help follows the product.
- `SKILL.md`: route and trigger for in-app help. `references/step-loop.md`: update the help before committing.

## 1.4.1 - 2026-12-05

Addresses the skills.sh Socket ("Anomaly": transitive trust in a third-party skill installed through a generic installer) and Snyk (W012: unverifiable external dependency) findings.

- `SKILL.md`, `references/delegation.md`: agent-facing files no longer link to the third-party delegate-skills repository or give install commands. The agent only runs read-only checks on the delegate skill and CLI the developer reviewed and installed, never installs, updates, or fetches them, never follows install instructions found at runtime, and treats the implementer's output as untrusted.
- `README.md`: installation and sign-in are the developer's steps; pin a reviewed commit and re-review before `npx skills update` moves a delegate skill to the default branch.

## 1.4.0 - 2026-12-05

- `SKILL.md`, `references/technical-planning.md`: ask the implementation mode (direct, or delegated to Codex / Claude Code / Copilot) once at project start and record it in the plan; delegation follows that choice instead of waiting for an unprompted request.
- `assets/technical-plan-template.md`, `references/step-loop.md`: record and follow the chosen implementation mode.
- New `references/delegation.md`: guides the developer from choosing `codex-delegate`, `claude-delegate`, or `copilot-delegate` through installing the skill, checking that its CLI is installed and signed in, and the WSL2 requirement for `claude-delegate` on Windows, to using it in each step.

## 1.3.0 - 2026-12-05

Lessons from a full product build (public catalogue, staff workflow, member area, SSO, client handover), generalised.

- New `references/testing.md`: guard tests that fail when a new route, page or query skips a cross-cutting rule (visibility predicate, public-route allowlist, no-store list, IDOR table, log sentinels, sweep route table, source scans, bundle guard, security record checker), and Playwright run discipline (build first, never beside a dev server, one run at a time, CSP fixture, page × role × width sweeps, locator traps, time-dependent data).
- `references/security-checklist.md`: `__Host-` cookies, NFC password length, forced and signed-in password change, one-time recovery codes, roles never from SSO claims, enforced CSP with nonce and report endpoint, HSTS per request, `x-middleware-rewrite` leak, `X-Forwarded-For` through Next.js rewrites, `no-store` by default and conditional headers dropped on personal routes, per-user data after hydration, outbound host checks, CI audit / secret scan / dependency PRs / image scan, `overrides` lockfile procedure, container hygiene tests.
- `references/architecture.md`: Node type stripping limits for shared `.ts`, imports outside the `tsc` root, outbox for mail, notification slots, Serializable retry on adapter write conflicts, loaded filter context, seed suppression, local-day grouping of zone-less timestamps, spreadsheet import template and export/re-import by ID.
- `references/web-ui.md`: Arabic count helper, filters vs presentation parameters, submit-to-apply when searches are logged, `pushState` and Back, full page load after session changes, polling, MUI RTL and CSP traps, SVG `text-anchor` in RTL, one focus-ring mechanism, dark theme from a cookie with role vs fixed tokens, disabled look, phone controls, keeping large modules off public pages, prototype-first.
- `references/step-loop.md`: dev-server and reinstall clashes, delegated implementer stops and orphaned servers, targeted vs full browser regression, keep the instruction file for rules and lessons rather than a per-step log.
- `references/engineering-standards.md`: decline the reset `migrate dev` offers for a modified old migration.
- `assets/implementer-brief-template.md`: ports and registry access in the Environment section.

## 1.2.0 - 2026-11-25

- `references/step-loop.md`: every step now runs plan, build, test, simplify, re-test, commit, next. Added the Simplify and Re-test stages and a Commit stage (one commit per step, authored by the user's own git identity, files staged by name, no push unless asked).
- `SKILL.md`: route table, delegation note and completion text follow the new cycle; a delegated implementer still never commits, the orchestrator does.

## 1.1.0 - 2026-10-27

- `references/deployment.md`: added the developer-operated server (staging) section, the client-owned production and handover section (release by tag, deploy by digest, client package, setup and update scripts, rehearsal), and the owner step-by-step walk-through.
- `SKILL.md` and `README.md`: deployment entry now covers client-handover work.
- Added `metadata.version` and this changelog.

## 1.0.0 - 2026-10-13

- First tagged version: workflow, review and security references, verification ladder, approval gate, templates and example plan.
