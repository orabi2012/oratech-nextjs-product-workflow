# Security checklist

Walk the sections the change touches, when implementing or reviewing. Apply controls according to the product's threat model, data and deployment; examples and implementation choices are not universal mandates. Each item is checkable: tick it, record an equivalent control, or state why it does not apply. Explain consequential omissions in the plan or PR.

For a formal security review or handover, maintain a proportionate evidence record: identify the standard and version if one is used, the requirement, status, supporting code or test, and owner and next action for each gap. Distinguish repository evidence from controls that depend on the client's identity provider, proxy or live environment; an unverified external setting remains a gap until confirmed. An evidence-path check can catch missing references, but does not prove that the evidence satisfies the requirement.

## Authentication and authorization

- [ ] Routes are protected by default (global guard such as `APP_GUARD`); public routes opt out explicitly (for example `@Public()`).
- [ ] Every read or write by ID checks ownership or tenant in the query (`where: { id, ownerId }`), not just that the user is logged in. A test uses a second user to prove access is denied.
- [ ] Role guards cover each role; tests cover unauthenticated, wrong role, and right role.
- [ ] The role/action matrix covers ownership, tenant and state restrictions where relevant; server-side tests verify allowed and denied operations, including access after a role or membership change.
- [ ] Request bodies are never spread into Prisma (`data: dto`) without a whitelist, so a client cannot set `role`, `ownerId`, or similar fields.
- [ ] Passwords use a slow hash (argon2id or bcrypt) with a sensible cost; recovery flows do not reveal whether an account exists; login and reset are throttled.
- [ ] JWT, if used: algorithm pinned, secret or key from configuration, short-lived access token, rotating refresh token, `exp` enforced, and a revocation path when credentials or privileges change.
- [ ] Tokens live in `HttpOnly`, `Secure`, `SameSite` cookies rather than `localStorage`. Cookie-authenticated writes have CSRF protection.
- [ ] Logout invalidates server-side state; sessions change on privilege change.
- [ ] Define and test expiry, logout and revocation after password, role or tenant-membership changes. Verify the next protected request is denied or reflects current privileges within the explicitly documented revocation window, including already-issued tokens and active sessions.
- [ ] Session cookie uses the `__Host-` prefix outside development (`Secure`, `Path=/`, no `Domain`); a narrow-path cookie such as an OIDC flow cookie uses `__Secure-`. Renaming the cookie signs everyone out once; say so in the release notes.
- [ ] Password length counts Unicode code points after NFC normalization, not UTF-16 units. A signed-in user can change their password; an administrator-created or reset password is flagged for change at next sign-in and the server refuses other routes until it is changed.
- [ ] A one-time recovery code is stored as an HMAC, expires in minutes, is single use, burns after a few wrong attempts, and every failure returns the same code. The request route always answers the same status whether or not the account exists, and does its work after responding.
- [ ] Roles live in the application database. An identity-provider claim never grants a role; linking an SSO identity to an existing account by e-mail requires the provider's verified-e-mail claim and is a recorded decision.

## Input and output

- [ ] NestJS: `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })` and class-validator DTOs on every body, query, and param.
- [ ] Next.js: Zod (or equivalent) validates server actions, route handlers, and form data. Share schemas with the API where possible, but never trust client validation alone.
- [ ] Database constraints enforce durable invariants (unique, FK, check) in addition to validation.
- [ ] No raw SQL built from strings; `$queryRaw` uses tagged templates or parameters.
- [ ] User-supplied HTML is sanitized, and `dangerouslySetInnerHTML` is absent or reviewed.
- [ ] Uploads: size limit, extension and MIME allowlist, magic-byte check, random server-side filenames, stored outside the web root.
- [ ] Imports enforce file, row and resource limits server-side; parse untrusted files safely, restrict access to temporary files and reports, and define retention and cleanup on success, failure and expiry. Exports and error reports neutralize spreadsheet formula injection in untrusted cells while preserving intended data; test in supported spreadsheet formats and applications.
- [ ] Server-side requests to user- or administrator-supplied destinations enforce an explicit scheme, host, port and IP policy, including loopback, private, link-local and metadata endpoints unless deliberately permitted. Reject redirects or validate every redirect target under the same policy, and limit redirects, response size and time.

## Transport, headers, and abuse

- [ ] Rate limiting (for example `@nestjs/throttler`) on login, reset, OTP, signup, and upload, with a stricter limit on auth routes. Trusted-proxy settings match the real network path.
- [ ] CORS uses an explicit origin allowlist; `*` is never combined with credentials.
- [ ] `helmet` (or equivalent) is on in the API. The Next.js app sets CSP (test in report-only mode first), `X-Content-Type-Options`, `Referrer-Policy`, `frame-ancestors`, and HSTS in production.
- [ ] Choose and document a CSP appropriate to the rendering and deployment model; enforce it after testing. A per-request nonce is one option for dynamic rendering, with trade-offs for caching and static pages. Test the actual policy against the chosen component libraries and supported browsers; do not assume a particular DOM styling technique bypasses CSP. If a report endpoint is used, rate-limit it and avoid logging sensitive URLs or query strings.
- [ ] HSTS is decided per request when the public origin is known only at container start (Next.js config and rewrites are frozen at build time).
- [ ] The host proxy hides `x-middleware-rewrite` (`proxy_hide_header` in Nginx): Next.js rewrites put the internal API address in that header.
- [ ] Next.js rewrites do not append to `X-Forwarded-For`; count the hops accordingly, and server-side fetches from the web app forward the visitor's `X-Forwarded-For` so per-IP limits count the visitor, not the web container.
- [ ] Define cache behavior per response and verify it across application, proxy and CDN. Default sensitive or personalized responses to `Cache-Control: no-store`; allow caching only where privacy, invalidation and freshness are understood. Test conditional requests and validators across users so a cached response cannot cross an authorization boundary.
- [ ] Public cacheable responses carry no per-user data; per-user parts of a public page (saved state, staff edit links) load in the browser after hydration from a private route.

## Secrets and configuration

- [ ] `.env*` files are gitignored; `.env.example` holds names and placeholders only.
- [ ] Environment variables are validated at startup (a schema in `@nestjs/config` or Zod) and the app fails fast when one is missing.
- [ ] No secret in source, client bundles (`NEXT_PUBLIC_*` holds public values only), logs, error responses, or CI output. A secret scan runs before commit or in CI.
- [ ] Stored third-party credentials are encrypted (for example AES-256-GCM with a key derived from a deployment secret); read APIs return only set or masked status.
- [ ] Outbound connections to configurable hosts validate every resolved address, connect only to a checked address, and prevent DNS rebinding or proxy-based bypasses. Enforce the product's TLS policy and verify certificates against the original hostname. Test allowed and blocked destinations, redirects and DNS changes against the actual client and deployment; explicitly document any private-network exceptions.
- [ ] Secrets can be rotated without code changes.

## Errors and logging

- [ ] A global exception filter returns one stable error shape with codes; stack traces and raw Prisma or driver errors never reach the client.
- [ ] Logs are structured, carry a correlation ID, and exclude passwords, tokens, personal content, and request bodies.
- [ ] 404 vs 403 follows the disclosure policy (do not reveal that a private resource exists).
- [ ] Cross-cutting rules (public visibility, private routes, no-store, IDOR, log hygiene) have guard tests that fail when a new route or query is not registered; see [testing](testing.md#guard-tests-make-a-rule-fail-loudly-when-someone-forgets-it).

## Prisma and the selected database

- [ ] Migrations are forward-only and applied through the deployment procedure supported by the installed Prisma version and database provider; an applied migration is never edited.
- [ ] Read the generated SQL for destructive operations (drop, rename, type change, new NOT NULL without default). Use expand/contract (add, backfill, switch, drop in a later step) for those.
- [ ] Back up before a risky migration, and write the rollback in the step spec.
- [ ] Related writes use `$transaction`; unique-violation and race conditions are handled explicitly.
- [ ] No N+1: use `include` or batched reads. Check query logging on list endpoints.
- [ ] Indexes exist for filters, sorts, joins, and foreign keys on real query paths.
- [ ] Pagination is bounded and done in the database; page size has a maximum.
- [ ] Responses use `select` (or DTO mapping) so sensitive columns such as password hashes are never returned.
- [ ] Soft delete is a recorded decision. If used, one place applies the `deletedAt` filter, and uniqueness and retention are defined. Personal data deletion requirements are met.
- [ ] The connection pool size fits the deployment's replica count and the database limit.

## Dependencies and supply chain

- [ ] The lockfile is committed; CI installs with `npm ci` (or the package manager's frozen equivalent).
- [ ] `npm audit --omit=dev` is reviewed for changed dependencies; findings are triaged, not blindly auto-fixed.
- [ ] Every new direct package is justified (need, maintenance, license, install scripts) and recorded in the plan's **Used packages**.
- [ ] Packages from unknown publishers or with `postinstall` scripts get a manual look before adoption.
- [ ] Third-party agent skills and CLIs (for example delegation tools) are reviewed and pinned before installation.
- [ ] CI runs a production audit that fails on advisories (`npm audit --omit=dev`) and only lists dev-tool advisories; a secret scan (for example gitleaks, pinned by commit) over the history with a narrow allowlist; grouped weekly dependency PRs that never auto-merge; and an image scan (for example Trivy) reported before it becomes a gate.
- [ ] Triage each advisory against the affected versions and actual exposure. Prefer a supported upgrade or replacement; use an override only when the selected version fixes the issue and compatibility is verified by tests and lockfile inspection. If no safe fix exists, document impact, compensating controls, owner and review date; do not mark the advisory resolved without evidence. Recheck decisions after upgrades.
- [ ] Tests pin container hygiene: non-root user, no secret-valued build arguments, third-party GitHub Actions pinned by commit SHA.
