# PostgreSQL and MySQL

Use the project's existing database and version unless the user explicitly requests a change. For a new product, ask the user to choose PostgreSQL or MySQL when the choice is not recorded; recommend based on hosting, team experience, required features, operations and existing integrations. Record the chosen provider, server version and Prisma version in the plan. Do not migrate providers as a side effect of normal work.

## Shared principles

- Confirm Prisma supports the selected database, hosting variant, driver and versions; use version-matched [official documentation](official-documentation.md). Configure the provider, connection, TLS verification and least-privilege application account for that deployment. Keep credentials out of source and logs.
- Specify character set and collation, case and accent sensitivity, Unicode behavior, date/time and time-zone conventions. Test representative Arabic and English data, uniqueness and search against the actual provider.
- Express invariants in the database where supported. Test constraints, concurrent writes, transaction isolation, deadlocks and retry behavior against the selected database, not only mocks. Raw SQL, locking, indexes, partial uniqueness and full-text search are not automatically portable.
- For an outbox or worker, verify the selected database version's locking and isolation behavior under multiple workers. Make processing idempotent and test concurrent claims; do not assume a query copied from another provider is safe.

## Migrations and operations

- Use the installed Prisma version's schema, client generation and migration workflow. Verify provider-specific support and hosting restrictions before proposing commands; Prisma major versions can use different configuration, commands and migration formats. Never edit applied migrations or reset valuable data to resolve drift.
- Review generated SQL and test on a disposable instance of the same provider and compatible version. Check DDL transaction, locking, table-rebuild and rollback behavior; do not assume a failed schema change rolls back atomically. Use expand/backfill/contract when needed.
- Choose backup, point-in-time recovery and restore procedures appropriate to the provider and host. Rehearse restore and upgrades with representative data; use provider-specific tools only for their matching database. Document the recovery point, responsibilities and compatibility with previous app versions.
- For MySQL, confirm a transactional storage engine such as InnoDB for tables requiring transactions and foreign keys, and verify the selected server's collation, time-zone configuration and managed-service limitations. For PostgreSQL, verify its own extensions, time-zone semantics and hosting limitations. Do not assume MariaDB or a MySQL-compatible hosted service behaves identically to every MySQL version.
