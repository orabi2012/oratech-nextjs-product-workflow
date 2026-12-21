# Feature workflow

Every step runs the same seven-stage cycle, in this order, and no stage is skipped:

**plan -> build -> test -> simplify -> re-test -> commit -> next**

Use the depth this task needs inside each stage. A copy fix may need one focused edit and one check; a schema, permission, or API change needs a written spec and broader verification. The cycle itself does not shrink.

| Stage | Entry | Exit | Artifact |
| --- | --- | --- | --- |
| 1. Plan | A task or next plan step exists | Scope, affected surfaces, and blocking decisions are known; spec agreed when one is required | Notes, step spec |
| 2. Build | Plan agreed (or task is trivial) | Behavior works locally; focused tests written | Code, tests, migration |
| 3. Test | Build done | Diff reviewed; verification ladder passed or gaps stated | Check results |
| 4. Simplify | Test green | Dead code, duplication and needless abstraction removed; behavior unchanged | Smaller diff |
| 5. Re-test | Simplify done | The same ladder passes again on the simplified code | Check results |
| 6. Commit | Re-test green and docs match the code | One commit for the step, authored by the user's own git identity | Commit |
| 7. Next | Commit made | Report to the user, then the next step starts only when the user approves it | Report |

**Stop and ask** when a product or policy decision blocks the next stage, or when two fix attempts at the same failing check have not worked. Do not proceed on assumptions that change behavior.

## 1. Plan

### Orient

- Read repository instructions, the plan's **Current state**, the relevant plan section and code, nearby tests, package scripts, and `git status`.
- Separate planned from implemented behavior. Check nearby patterns before adding a new one.
- For a new project or major rebuild, follow [technical planning](technical-planning.md) first. For an existing plan, confirm the next step still matches the plan and the code.
- Identify external effects, data migrations, role changes, and decisions the user must make.

### Define the change

**A spec is required** for any schema or migration change, permission or role change, new or changed API contract, new dependency, or change touching more than one app. Otherwise a short note in the PR or report is enough. Use [the step spec template](../assets/step-spec-template.md) and omit irrelevant sections. Record rules in the spec, not only in an implementer's brief.

For genuine policy trade-offs give two or three options, consequences, and a recommendation. Do not silently choose for the user. Flag hidden effects on existing interactions before implementing.

## 2. Build

- Work in small, coherent increments. Write focused tests first when they clarify a rule or protect a regression.
- Reuse existing helpers and contracts. Keep migrations additive; never rewrite an applied migration.
- Use the implementation mode recorded in the plan. For delegated implementation, use the chosen `*-delegate` skill as set up in [delegation](delegation.md). Record the working-tree state first, give the spec and relevant files in [a brief](../assets/implementer-brief-template.md), and keep the delegated change distinguishable from earlier work. If delegation is unavailable, implement directly.
- Coordinate servers, ports, and browser runs with other active work; stop processes you started. Stop the dev server before `npm ci` or `npm install` (it holds files in `node_modules` open and a half-finished reinstall breaks the tree), and never run a production build or browser tests while the dev server shares the build folder.
- When a delegated implementer stops (usage limit, network), tell the user and ask before finishing the work inline. Delegated CLIs can leave servers running under their own account: give them ports other than the user's, and check the ports after each run.
- When a rule must hold for every route, page or query, add a guard test with it ([testing](testing.md#guard-tests-make-a-rule-fail-loudly-when-someone-forgets-it)).

## 3. Test

Review the complete diff against the spec. Check permissions, validation, data access, errors, UI states, and duplicated rules; remove dead code. For anything touching auth, input, secrets, uploads, or migrations, walk the [security checklist](security-checklist.md).

Run the project's own scripts first (`package.json`), in this order, stopping to fix at the first failure:

1. Focused tests for the change: `npm test -- <path>` (or the project's runner).
2. Types and lint: `npx tsc --noEmit` per app; `npm run lint`.
3. Prisma, when the schema changed: use the installed version's documented commands to validate, generate the client, create and inspect the migration on a disposable database, and check migration status. Never run a development reset or migration-creation command against valuable data. Use the documented deployment procedure for the installed version and provider; see [database choices](database.md).
4. Build: `npm run build` (`nest build`, `next build`).
5. Integration and E2E: API tests against a test database; browser tests (for example Playwright) in each locale and direction when the UI changed.
6. Dependencies, when `package.json` or the lockfile changed: `npm audit --omit=dev`. Report findings; do not auto-fix.

Use a safe test database. Treat a reported pass from another implementer as a lead, not verification. Record failures and skipped checks accurately. Skip a rung only when it is unaffected (for example, no Prisma step when the schema did not change), and say so.

For browser changes, test the affected flow at representative viewports and input modes, and check loading, empty, error, and success states. Use the existing browser harness and [testing](testing.md#browser-tests-playwright): run the specs of what changed in each step, and the full browser regression once before a merge or release. For a screen with multi-step or URL state, test empty states together with Back, Forward, Reload and a pasted address.

## 4. Simplify

After the first green test run, review the diff once more for reuse, duplication, over-long functions, dead code, needless abstraction, and anything beyond the spec. Simplify without changing behavior and without adding scope. Use the project's simplify or review skill when one is installed. If the diff is already minimal, say so and move on; do not invent work.

## 5. Re-test

Run the full ladder from stage 3 again on the simplified code, not only the tests you think are affected. A simplification that breaks a check is reverted or fixed here, before anything is committed. Record the final results; these are the ones the report quotes.

## 6. Commit

Only when stage 5 is green. First update what the change makes stale: setup instructions, the [in-app help](in-app-help.md) when the product has it, API or data model, the spec's **As built**, the plan's step status and requirement coverage, and the plan's **Current state** paragraph. Do not create documents just to satisfy a checklist.

Keep the repository instruction file (`CLAUDE.md`, `AGENTS.md`) for rules that span files, commands and lessons that would bite the next session. Step details belong in the spec's **As built**; a one-line pointer to the spec is enough in the instruction file. An instruction file that grows into a per-step log is loaded into every session and buries the rules. When a lesson is learned (a trap, a flaky cause, a tool quirk), record it once where the next agent will read it before repeating the mistake. Record decisions the user takes with their date, where the affected rule lives.

- One commit per step (or per agreed slice), made with the user's own git identity: use the configured `user.name` / `user.email`, never set or override the author, and never add a different identity. Add no `Co-Authored-By` trailer and no tool-attribution line unless the user asks for one.
- Stage files by name, review `git status` and the staged diff first, and leave out secrets (`.env`, credentials), build output, and unrelated local changes.
- Message: a short conventional subject (`feat(scope): ...`) and a body with what changed, what was verified, and known gaps. Follow the repository's branch flow; commit to the working branch only, never to protected branches.
- Do not push, merge, open a pull request, or deploy unless the user asks for it.
- A delegated implementer never commits; the orchestrator commits after stages 3 to 5.

## 7. Next

Report what changed, what was checked (final numbers from stage 5), decisions that were not in the spec, open issues, and any migration or operational step. Then name the next step and wait for the user's go-ahead before starting it when the project requires explicit approval per step. When the user has queued several steps, continue with the next one and repeat the cycle.
