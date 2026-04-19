# Source TestLink Code

Backlinks: [[architecture|Architecture]], [[domain-model|Domain Model]], [[feature-inventory|Feature Inventory]], [[api-and-integrations|API and Integrations]], [[migration-plan|Migration Plan]]

## Source Identity

- Path: `raw/testlink-code/`
- Product: TestLink 1.9.x family, README identifies 1.9.20 Raijin and says 1.9.20 is the last 1.9.x family release.
- Purpose: web-based test management and test execution system.
- License: GPL, per README.
- Runtime: Apache + PHP, historically PHP > 5.5; repository `composer.json` pins platform PHP 7.4.2 and README notes PHP 8.x compatibility work.
- Supported DBMS in docs: MySQL, MariaDB, PostgreSQL, incomplete MS-SQL.
- Rewrite target for this research: React / Next.js / PostgreSQL.

## Important Directories

- `config.inc.php`: large global configuration surface.
- `index.php`, `login.php`, `logout.php`, `firstLogin.php`, `lostPassword.php`: application bootstrap and auth entry points.
- `lib/functions/`: domain managers, DB wrapper, auth, roles, logging, email, attachments, custom fields, reporting, tree handling.
- `lib/testcases/`: test case page controllers and import/export logic.
- `lib/requirements/`: requirement and requirement spec page controllers.
- `lib/plan/`: test plan, build, milestone, platform assignment, test-case linking, execution assignment flows.
- `lib/execute/`: execution navigator, result entry, notes, bug link management, dashboard and export.
- `lib/results/`: reports, metrics dashboards, charts and printable documents.
- `lib/api/`: XML-RPC v1 and REST v1/v2/v3 APIs.
- `lib/issuetrackerintegration/`: issue tracker adapter implementations.
- `lib/codetrackerintegration/`: code tracker adapter implementations.
- `gui/templates/tl-classic/`: primary Smarty templates for the legacy UI.
- `gui/templates/dashio/`: experimental/new UX template assets mentioned in README.
- `install/sql/postgres/`: PostgreSQL schema and default data.
- `third_party/`, `vendor/`, `node_modules/`: vendored dependencies and legacy frontend libraries.

## Dependencies

Composer dependencies include Slim 4, Slim PSR-7, several PSR-7 implementations, ADODB, PHPMailer, Smarty, OAuth clients, PhpSpreadsheet, and Guzzle.

`package.json` only lists `tablednd`, so frontend dependency management is minimal and most UI dependencies are vendored under `third_party/` or `gui/`.

## Source Summary

The source is a traditional PHP web app organized around page controllers under `lib/<module>/`, a large set of manager classes under `lib/functions/`, Smarty templates, and a shared relational schema. It is not a modern layered application: controllers often initialize request args, check rights, call manager classes, mutate DB state, and render Smarty templates in the same file.

The codebase already contains a PostgreSQL schema, which should be treated as a valuable migration reference rather than a final application schema. The schema captures mature product semantics such as versioned test cases, requirement coverage, execution history, role inheritance, custom fields, and external integrations.

## First-Pass Risk Notes

- The product surface is broad; direct one-shot UI rewrite without preserving behavior will miss important flows.
- `nodes_hierarchy` is central and must be understood before changing entity modeling.
- Legacy rights are context-sensitive: global, test project, and test plan roles interact.
- Reports and execution metrics contain substantial domain SQL that should be ported carefully.
- Attachments, rich text, custom fields, imports/exports, and issue tracker integration are migration risk areas.
