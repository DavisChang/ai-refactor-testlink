# Open Questions

Backlinks: [[source-testlink-code|Source TestLink Code]], [[architecture|Architecture]], [[domain-model|Domain Model]], [[feature-inventory|Feature Inventory]], [[migration-plan|Migration Plan]]

## Product Scope

- Which TestLink features must be preserved for the first React/Next.js version?
- Is XML-RPC API compatibility required?
- Is REST API compatibility required, or can the rewrite expose a new API?
- Which issue tracker adapters are actually needed?
- Is plugin compatibility required?

## Data Migration

- Will existing production databases be migrated?
- Which source DBMS is expected: MySQL/MariaDB/PostgreSQL?
- Are attachments stored only in DB/file repository, and where are real production files located?
- How much historical execution data must remain queryable?

## UX

- Should the rewrite follow TestLink classic workflows closely, or redesign core workflows?
- Should the `dashio` template direction be ignored, reused as reference, or replaced entirely?
- Which users are primary: testers, test leads, QA managers, admins, external automation clients?

## Technical

- Preferred ORM/query layer for PostgreSQL.
- Required authentication provider for the new system.
- Hosting target and background job infrastructure.
- Whether localization must be preserved from day one.
