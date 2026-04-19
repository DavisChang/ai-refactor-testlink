# Migration Plan

Backlinks: [[source-testlink-code|Source TestLink Code]], [[architecture|Architecture]], [[domain-model|Domain Model]], [[feature-inventory|Feature Inventory]], [[api-and-integrations|API and Integrations]]

## Target Stack

- Next.js with React for UI and route handlers/server actions.
- PostgreSQL as primary database.
- TypeScript for domain types, service contracts and validation.
- Server-side policy layer for rights.
- Background jobs for import/export, notifications and external sync.

## Guiding Principles

- Preserve product semantics before redesigning UI.
- Port workflows, not PHP files.
- Treat current PostgreSQL schema as authoritative input, but allow schema modernization with migration scripts.
- Keep versioned entities and execution history explicit.
- Build a compatibility layer only where users or integrations need it.

## Suggested Migration Phases

### Phase 1: Domain Extraction

- Convert PostgreSQL schema into typed entity map.
- Define enums for node types, execution statuses, importance, requirement status, role rights and custom field types.
- Write service contracts for projects, test specs, test plans, execution, requirements, reports and admin.
- Build a seed/migration pipeline from `install/sql/postgres`.

### Phase 2: Auth and Permissions

- Implement users, sessions and API keys.
- Port global/project/plan role inheritance.
- Implement policy checks equivalent to `tlUser::hasRight()`.
- Add audit/event logging.

### Phase 3: Test Project and Test Specification

- Project CRUD.
- Tree browsing and reordering using `nodes_hierarchy`.
- Test suite CRUD.
- Test case CRUD, versioning, steps, keywords, attachments and custom fields.
- Search.

### Phase 4: Test Planning

- Test plan CRUD.
- Build and milestone management.
- Add/remove test case versions to plans.
- Platform assignment.
- Execution assignment and urgency.

### Phase 5: Execution

- Execution navigator/workbench.
- Result submission with step results, notes, bugs and custom fields.
- Execution history.
- Assigned-to-me view.

### Phase 6: Requirements and Coverage

- Requirement spec tree.
- Requirement CRUD, versions and revisions.
- Requirement-to-test coverage.
- Requirement import/export.
- Monitors and notifications.

### Phase 7: Reporting

- Port `tlTestPlanMetrics` aggregates.
- Build dashboard and report pages.
- Add export/print workflows.

### Phase 8: Integrations and Compatibility

- Issue tracker adapters.
- Code tracker adapters.
- Requirement manager adapters.
- REST compatibility routes.
- XML-RPC compatibility only if required.
- Plugin migration strategy.

## UI Workbench Recommendations

- Test specification tree: split pane with tree, table and editor drawer.
- Test case editor: tabs for details, steps, versions, requirements, executions, attachments, relations.
- Test plan planner: candidate test cases, linked versions, builds, platforms and assignment controls.
- Execution workbench: fast status entry, step results, notes, defects and history.
- Reports: dense data tables with filters and export.
- Admin: role/right matrix, custom field builder, integration configuration.

## Data Migration Concerns

- Rich text content in summaries, preconditions, steps and requirement scopes.
- Attachments and inline images.
- Custom field values by context.
- Executed/frozen version behavior.
- Historical execution rows and linked external issue IDs.
- Prefix/external ID generation.
- Localization strings.

## Immediate Next Steps

1. Extract column-level relationships and foreign-key-like constraints into `wiki/database-schema.md`.
2. Extract REST v3 route payloads and responses into `wiki/rest-api-v3.md`.
3. Expand `wiki/workflow-map.md` with per-controller behavior and rights.
4. Inventory constants/enums from `cfg/const.inc.php` and `config.inc.php`.
5. Choose whether rewrite starts as clean reimplementation or compatibility-preserving replacement.
