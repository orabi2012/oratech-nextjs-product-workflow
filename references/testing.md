# Testing: guard tests and browser checks

Use this when adding a cross-cutting rule, a route, a page or a browser test. The step loop's [verification ladder](step-loop.md#3-test) says which checks run; this file says how to make rules enforce themselves and how to run browser tests without false results.

## Choose coverage by risk

Map consequential journeys and permission boundaries to observable evidence: authentication, access to another user's or tenant's data, approvals, imports, and irreversible writes deserve positive, denial and failure-path checks where applicable. Exercise server-side authorization independently of hidden UI controls. For less risky surfaces, select representative combinations of locale, role, viewport and state; expand coverage for shared components, distinct layouts or known regressions. Record what was sampled and any remaining gaps. Run the repository's required checks and all applicable policy or contractual checks regardless of sampling.

For relevant security boundaries, test revoked or expired sessions, changed roles and memberships, upload limits and cleanup, unsafe spreadsheet cells, and outbound destinations including redirects and DNS changes. Use isolated test accounts, files and network fixtures; never probe real internal endpoints or expose real sensitive data in test artifacts.

Prefer behavioral tests at the boundary that enforces the rule; use inventory or source-scan guards when they reliably catch omissions that behavioral tests would miss. Avoid tests that merely reproduce implementation details. Add broader sweeps where risk, compliance or existing project policy warrants them.

## Guard tests: make a rule fail loudly when someone forgets it

A rule that every route, page or query must follow can be missed when a new item is added. Where the risk and maintenance cost justify it, write a guard that enumerates the real inventory and fails when a new item is not registered. The examples below are options to adapt to the project.

| Rule | Guard test |
| --- | --- |
| Every public read applies the visibility predicate (published, not expired, tenant) | Run every method of every public read service against a stub client; fail when any query's `where` lacks the predicate. Keep a registry of services and fail when a new public service is missing from it. |
| Routes are private unless deliberately public | Walk the API's route table; compare `@Public()` routes with an explicit allowlist. A new public route fails CI until it is added on purpose. |
| Personal responses follow the privacy cache policy | Test response headers and cross-user conditional requests; use a route inventory guard if the project maintains an explicit `no-store` list. |
| Object-level access on every ID route | A table with one IDOR case per owner-scoped route (second user, expect 404/403). Fail when the route inventory holds an ID route with no case. |
| Logs and error bodies carry no personal data | Send sentinel values (e-mail, password, search text, URL path, SQL fragment) through the flows and assert that no captured log line or response body contains them. |
| Accessibility and CSP coverage matches the chosen risk | Exercise critical flows and representative pages; use a complete route-inventory sweep where the product requires one. |
| A shared style or helper has one owner | A source scan that fails when a banned pattern appears outside its owner (a local `disabled:opacity`, a fixed colour class that does not adapt to dark theme, a hand-written plural of a count). |
| Public pages stay light | Assert that public routes do not download a large module (an icon map, an admin library); keep a browser check that watches network requests. |
| A security record stays honest | A script that checks each "met" row of the security record (for example OWASP ASVS) points at evidence paths that exist, and each "gap" row names a fix and an owner. |

Keep each guard small and next to the rule it protects. When a guard fails, register the new item deliberately; do not widen the guard.

## Browser tests (Playwright)

- **Build first.** `npx playwright test` does not build the app; run the project's build (or its `test:e2e` script that builds) before a run, or the test sees stale code.
- **Never build or run browser tests while a dev server uses the same build folder.** `next build` and `next dev` both write `.next`; running both breaks the dev server. Use a separate port for the test server and never reuse a running dev server.
- **One run at a time** when the suite owns fixed ports. An aborted run can leave servers listening; check the ports before the next run.
- **Test what changed per step; run the full regression once before a merge** or a release. Record known failures that predate the change separately from new ones.
- **Check CSP when applicable:** run relevant browser tests with the project's enforced policy and fail on unexpected violations; a shared fixture can make the check consistent.
- **Browser coverage:** exercise critical journeys and representative pages across relevant roles, locales and widths (for example 320, 390 and 1280 px). Check accessibility, horizontal overflow, visible keyboard focus and dialog behavior; expand to a full sweep when the risk or project requirements warrant it.
- **Per-IP rate limits:** give each test its own fake client address (the API must trust the proxy hops), or tests throttle each other.
- **Locators:** scope lists and alerts to the main landmark (`#main-content`), because navigation and Next.js's route announcer also match `ul` and `role="alert"`. Use `exact: true` when one accessible name is a prefix of another.
- **Time-dependent data** (an expired item, a past date): change the stored value in the test database. Do not type a past date into a form that refuses one.
- **Headed runs with slow motion** let the developer watch a new screen; a light slow-motion value suits a full regression. A test that passes only with slow motion has a timing bug; record it, do not hide it.
- Headed Chrome under screen scaling reports a 2px border as about 1.6px, and a window without focus never shows focus styles; emulate focus through CDP for focus checks and wait for transitions before reading computed styles.

## Generated files and the working tree

- `next build` may rewrite generated files such as `next-env.d.ts`; restore them before committing if they are tracked.
- A TypeScript project that imports a file outside its `rootDir` makes `tsc` write `.js` and `.map` files next to the sources. Check `git status` after a build for stray outputs.
