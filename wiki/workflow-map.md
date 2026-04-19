# Workflow Map

Backlinks: [[feature-inventory|Feature Inventory]], [[architecture|Architecture]], [[migration-plan|Migration Plan]]

This page maps legacy PHP module directories to product workflows. It should guide rewrite tickets and deeper ingestion.

## Root Entry Points

- `index.php`: bootstraps main app frame.
- `login.php`: local/OAuth login and AJAX login checks.
- `logout.php`: session logout.
- `firstLogin.php`: first-login flow.
- `lostPassword.php`: password recovery.
- `linkto.php`: deep links to test cases, requirements, requirement specs and test suites.
- `ltx.php`: execution deep links.
- `ltcp.php`: lightweight test case processing endpoint.

## Module Map

| Legacy module | Approx. PHP files | Product responsibility | Rewrite area |
| --- | ---: | --- | --- |
| `lib/testcases` | 19 | Test case CRUD, versions, steps, import/export, search, bulk operations, requirement assignment, execution assignment views | Test specification workspace |
| `lib/requirements` | 23 | Requirement specs, requirements, versions/revisions, import/export, coverage, monitors, search | Requirements workspace |
| `lib/plan` | 18 | Test plans, builds, milestones, linked test case versions, platforms, assignments, urgency | Test planning workspace |
| `lib/execute` | 11 | Execution navigation, result entry, notes, history, bug links, dashboard, export | Execution workbench |
| `lib/results` | 34 | Metrics, reports, charts, print/export, coverage and not-run views | Reporting dashboard |
| `lib/project` | 4 | Project CRUD and project requirement-spec management | Project settings |
| `lib/usermanagement` | 7 | Users, roles and group management | Admin console |
| `lib/cfields` | 5 | Custom field management, import/export and project assignment | Admin/custom-field builder |
| `lib/keywords` | 6 | Keyword CRUD, assignment, import/export | Test metadata |
| `lib/platforms` | 5 | Platform CRUD and project/test plan assignment | Planning/admin |
| `lib/attachments` | 3 | Upload, download, delete | Shared attachment service |
| `lib/search` | 4 | Cross-entity search | Search service/UI |
| `lib/ajax` | 17 | Tree loading, duplicate checks, drag/drop, summaries, config templates | API endpoints for interactive UI |
| `lib/issuetrackers` | 3 | Issue tracker admin UI | Integrations admin |
| `lib/issuetrackerintegration` | 21 | External issue tracker adapters | Server-side integration services |
| `lib/codetrackers` | 3 | Code tracker admin UI | Integrations admin |
| `lib/codetrackerintegration` | 2 | Code tracker adapters | Server-side integration services |
| `lib/reqmgrsystems` | 3 | Requirement manager admin UI | Integrations admin |
| `lib/reqmgrsystemintegration` | 1 | Requirement manager adapter interface | Server-side integration services |
| `lib/plugins` | 1 | Plugin administration | Extension strategy |
| `lib/events` | 2 | Event viewer/details | Audit UI |
| `lib/inventory` | 4 | Project inventory CRUD | Project inventory |
| `lib/general` | 5 | Main frame, nav bar, help/static pages | App shell |
| `lib/functions` | 77 | Shared domain managers, DB, auth, rights, email, logging, attachments, tree, reports | Domain/service layer |

## REST v3 Route Surface

Source: `raw/testlink-code/lib/api/rest/v3/core/routes.php`.

- `GET /whoAmI`
- `GET /testprojects`
- `GET /testprojects/{id}`
- `GET /testprojects/{id}/testcases`
- `GET /testprojects/{mixedID}/testplans`
- `GET /testplans/{tplanApiKey}/builds`
- `POST /executions`
- `POST /builds`
- `POST /keywords`
- `POST /testcases`
- `POST /testplans`
- `POST /testprojects`
- `POST /testsuites`
- `PUT /builds/{id}`
- `PUT /testplans/{id}`
- `PUT /testplans/{tplan_id}/platforms`

## Rewrite Ticket Grouping

1. Foundation: DB schema, auth, policy, audit, file storage.
2. Project and metadata: projects, keywords, platforms, custom fields.
3. Test specification: tree, suites, cases, versions, steps.
4. Planning: plans, builds, milestones, linked versions, assignments.
5. Execution: workbench, result submission, issue links, history.
6. Requirements: specs, requirements, coverage, monitors.
7. Reporting: metrics and exports.
8. Integrations: issue trackers, code trackers, requirement managers, API compatibility.
