# Architecture choices for Next.js + NestJS + Prisma

Use these as decision prompts. Match the existing repository before introducing a new package, layer, or service.

## Application shape

- A separate Next.js web app and NestJS API makes sense when mobile or other clients need the API, independent deployment is useful, or the repository already has that split. A smaller project may use a simpler structure.
- A shared package earns its place when web and API must use the same pure rules, types, or validators. Keep it independent of browser, HTTP, and database code. Avoid copying business rules across apps.
- Put tenant or client differences in configuration or data only when the product actually serves multiple clients. Decide whether each difference is build-time, deployment-time, or editable at runtime; never hard-code a client name throughout components.
- If the API loads a shared TypeScript package as raw `.ts` through Node's type stripping, that package may not use enums, namespaces or constructor parameter properties. Jest compiles everything and will not catch it; add a smoke check that `require`s the package with plain Node. A file that the API also loads (client copy, settings) must not import values from the shared package, or the two form a cycle.
- Never import a file outside an app's `tsc` root from that app; `tsc` then writes `.js` files into the other package's sources. Re-export the value through the shared package instead.

## Authentication and authorization

- Start protected routes from a deny-by-default posture. Make public access explicit and test role boundaries.
- Define the role hierarchy and authorization source for this product. Do not assume a fixed set of roles or trust an identity-provider claim as an application role without a deliberate mapping.
- For cookie sessions, use secure, HttpOnly cookies and CSRF protection on writes. Revoke affected sessions when credentials or privileges change, according to the product's policy.
- Rate-limit abuse-prone public routes ([security checklist](security-checklist.md)); proxy trust is covered in [deployment](deployment.md).

## Data and workflows

- Put persistent invariants in database constraints as well as boundary validation. Use transactions for writes that must succeed or fail together; choose an isolation level and retry strategy when races matter.
- If approved content must stay live while edits await review, use a published read model and immutable revisions. For simpler content, a single row may be enough.
- If values change without a deploy, store them as reference data. Use stable IDs in relationships; define rename, alias, and inactive-value behavior when imports or historical records depend on names.
- For stateful workflows, centralize allowed transitions in one pure function and the state changes in one service. Record an audit history when the domain requires it. Dispatch side effects after the transaction commits, fire-and-forget, so a failed notice never blocks the state change.
- For e-mail or other slow side effects, write an outbox row holding IDs only (no address or rendered text), drain it in the API process with `FOR UPDATE SKIP LOCKED`, a per-minute cap and bounded retries, re-check consent and visibility at send time, and drop rows that wait too long. Deduplicate in-app notices with a nullable unique "slot" column so a repeated event updates one unread row.
- With Serializable transactions, retry on the serialization error and also on the driver adapter's write-conflict error, which can arrive without a Prisma error code. Keep one retry helper for every such write.
- When a query builder gains optional arguments that only some filters need, replace them with one loaded context object, and throw when a filter arrives without the part it needs; a silently missing argument returns wrong results.
- Deleting reference data permanently must also stop seeds from refilling it (a suppression record the seed reads).
- Choose polling, server-sent events, or another update mechanism based on latency, scale, and replay needs; do not add live infrastructure solely because a screen changes over time.

## Public reads and search

- Centralize visibility rules when several queries must agree on what is public. Keep user-specific fields out of cacheable public responses. Return consistent responses for inaccessible resources when revealing their existence would be sensitive.
- Treat calendar dates in the product's configured time zone: compute "today" per request in that zone, store date-only values as `DATE`, and group a zone-less `timestamp` by local day with `(col AT TIME ZONE 'UTC') AT TIME ZONE '<zone>'`; the single `AT TIME ZONE` shifts the day for events near midnight.
- For multilingual search, define one normalization function used by indexing and querying, bound input size and token count, and test representative language cases. Arabic letter folding is one possible rule, not a default for every product.

## Bilingual content

- Decide which data is translated: interface strings, taxonomy labels, user-authored content, and SEO metadata may have different ownership and fallback rules. Keep locale and direction separate from identity and authorization.
- Store translated fields in a shape that supports the product's editing and querying needs (for example, a translation table keyed by entity and locale). Define a stable fallback when one translation is missing; do not silently replace user-authored content if that would mislead readers.
- Pass an explicit locale through web rendering and API reads where localized content is returned. Keep canonical IDs and business rules locale-independent.

## Imports and external systems

- For consequential imports, preview and validate before committing. Revalidate the exact input on confirmation, make retries safe, and test with a pinned representative fixture.
- Spreadsheet imports: offer a downloadable template whose dropdowns come from the database (a hidden lists sheet; the reader ignores hidden sheets); separate blocking reasons from non-blocking warnings; accept old column names through header aliases when a column is renamed; and when users must edit existing records in bulk, export them with a read-only ID column so a re-upload updates by ID through the normal review path instead of matching by name.
- Keep vendor APIs behind an adapter with a narrow internal type. Respect authoritative source values, surface discrepancies, and use idempotency keys or stable external IDs where retries are possible.
- Validate administrator-supplied network destinations before connecting; define whether private addresses are permitted in the deployment.
