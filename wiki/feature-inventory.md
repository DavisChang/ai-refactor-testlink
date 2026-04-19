# Feature Inventory

Backlinks: [[source-testlink-code|Source TestLink Code]], [[architecture|Architecture]], [[domain-model|Domain Model]], [[migration-plan|Migration Plan]]

## Product Areas

### Authentication and Users

- Login/logout, first login, lost password.
- Local password auth.
- OAuth support, with Google/GitHub examples and generic OAuth client dependencies.
- LDAP support, including multiple LDAP server configuration.
- User CRUD and profile data.
- Global, project and test-plan role assignments.

### Test Project Management

- Create/edit/delete/activate/deactivate test projects.
- Configure test case prefix and counters.
- Enable/disable requirements and requirement manager integration.
- Manage project-level keywords, custom fields, platforms, issue tracker, code tracker, inventory and user roles.

### Test Specification

- Tree of test suites and test cases.
- Create/edit/copy/delete/reorder test suites.
- Create/edit/copy/delete test cases.
- Version test cases.
- Freeze/open/active workflow semantics for test case versions.
- Manage steps with actions, expected results and execution type.
- Assign keywords, custom fields, requirements, attachments and relations.
- Import/export test cases, including XML and Excel-related support.
- Search and list test cases.

### Requirements

- Requirement specification tree.
- Requirement specs and requirements with versions/revisions.
- Requirement import/export.
- Link requirements to test cases/test case versions.
- Requirement coverage reports.
- Requirement relationships.
- Requirement monitoring and notification.
- Integration with external requirement management systems.

### Test Planning

- Create/edit/delete test plans.
- Add/remove test cases and specific test case versions to/from plans.
- Update linked test case versions.
- Manage builds.
- Manage milestones.
- Manage platforms and plan-platform assignment.
- Assign execution work to users.
- Set urgency/priority for linked test cases.
- Import/export test plan links.

### Test Execution

- Execution navigator/workbench.
- Record execution result for test case version in test plan/build/platform context.
- Record notes and step-level results.
- Link or create external issues during execution.
- Edit/delete execution records subject to rights.
- Remote execution hooks through XML-RPC.
- Assigned-to-me execution views.

### Reporting and Metrics

- Metrics dashboard.
- Status by build, platform, priority, keyword, tester, test suite.
- Never-run and not-run reports.
- Results by status, test case, requirement, build and tester.
- Printable documents.
- Charts and timeline stats.
- Import result data.

### Administration

- Roles and rights.
- Custom field definitions and assignment.
- Events/audit viewer.
- Plugins.
- Issue tracker configuration.
- Code tracker configuration.
- Requirement management system configuration.
- Inventory.
- Attachments.
- Localization.

## High-Value Rewrite Workspaces

- Project dashboard.
- Test specification tree editor.
- Test case version editor with steps, custom fields, attachments, relations and requirements.
- Test plan planner.
- Execution workbench.
- Requirements coverage workspace.
- Reports dashboard.
- Admin/settings console.

## Backlog for Deeper Ingestion

- Map every `lib/<module>/*.php` controller to exact route/workflow.
- Extract all REST v3 routes.
- Extract all XML-RPC methods.
- Convert PostgreSQL schema into ERD-like wiki page.
- Identify all status constants and enum domains from `cfg/const.inc.php` and `config.inc.php`.
