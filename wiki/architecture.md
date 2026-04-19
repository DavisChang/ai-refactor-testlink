# Architecture

Backlinks: [[source-testlink-code|Source TestLink Code]], [[domain-model|Domain Model]], [[feature-inventory|Feature Inventory]], [[migration-plan|Migration Plan]]

## Current System

TestLink uses a classic PHP architecture:

- PHP entry points and page controllers.
- Smarty templates in `gui/templates/tl-classic/`.
- Domain/data manager classes in `lib/functions/`.
- ADODB-based database access.
- Global configuration via `config.inc.php`.
- Session-based web authentication, plus API-key style access for APIs.
- Legacy JavaScript UI with ExtJS, jQuery, DataTables, TinyMCE/CKEditor and drag/drop helpers.

## Request Flow

Typical UI flow:

1. A PHP page under root or `lib/<module>/` receives a request.
2. The page includes common bootstrap/config/auth files.
3. It reads request parameters through local `init_args()` style functions.
4. It checks rights through `tlUser`, `roles.inc.php`, or module-specific `checkRights()`.
5. It calls manager classes such as `testcase`, `testplan`, `testproject`, `requirement_mgr`, `requirement_spec_mgr`, `cfield_mgr`, or `assignment_mgr`.
6. It builds a GUI object/array and renders a Smarty template.

Examples:

- `login.php` calls `doAuthorize()` from `lib/functions/doAuthorize.php`.
- `lib/testcases/tcEdit.php` handles test case edit/create/version UI.
- `lib/execute/execSetResults.php` handles execution result entry.
- `lib/results/*` builds metrics and reporting pages.

## Domain Managers

Important managers:

- `testcase` in `lib/functions/testcase.class.php`: create/update/delete/version/copy test cases, steps, keywords, execution status, custom fields, requirement coverage, relations, attachments.
- `testplan` in `lib/functions/testplan.class.php`: test plan CRUD, builds, linked test case versions, platforms, assignments and execution context.
- `testproject` in `lib/functions/testproject.class.php`: project CRUD, test case prefix/counter, keywords, requirement options, project roles, project-level settings.
- `requirement_mgr` and `requirement_spec_mgr`: requirement specs, requirements, versions, revisions, coverage, monitors, relations, import/export.
- `tlUser`, `tlRole`, `roles.inc.php`: users, roles, rights and effective permission resolution.
- `cfield_mgr`: custom field definition, assignment and values across design/execution/testplan/build contexts.
- `tlTestPlanMetrics`: execution/reporting aggregate queries.

## UI Architecture

The primary UI is `tl-classic`, with one Smarty template group per module:

- `testcases/`
- `requirements/`
- `plan/`
- `execute/`
- `results/`
- `project/`
- `keywords/`
- `platforms/`
- `cfields/`
- `issuetrackers/`
- `reqmgrsystems/`
- `codetrackers/`

`dashio/` exists as a newer Bootstrap admin template experiment, but current functional templates are still primarily `tl-classic`.

## Proposed Rewrite Shape

For Next.js:

- Use PostgreSQL as the system of record.
- Model domain entities explicitly with typed services.
- Implement auth and rights as a server-side policy layer, not scattered UI checks.
- Expose route handlers or server actions for domain operations.
- Build React workspaces for high-complexity flows: test specification tree, test plan management, execution workbench, reports.
- Keep imports/exports and integrations in server-side jobs/services.

推論：Because many PHP page controllers mix permissions, business rules, and rendering, migration should proceed by workflow rather than by file. Each workflow should be specified from current behavior, then rebuilt behind a typed API.
