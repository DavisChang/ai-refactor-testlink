# Domain Model

Backlinks: [[source-testlink-code|Source TestLink Code]], [[architecture|Architecture]], [[feature-inventory|Feature Inventory]], [[migration-plan|Migration Plan]]

## Central Pattern

The PostgreSQL schema in `raw/testlink-code/install/sql/postgres/testlink_create_tables.sql` uses a generic hierarchy:

- `node_types`: type registry.
- `nodes_hierarchy`: tree node table with `parent_id`, `node_type_id`, `node_order`, `name`.

Default node types include:

- `testproject`
- `testsuite`
- `testcase`
- `testcase_version`
- `testplan`
- `requirement_spec`
- `requirement`
- `requirement_version`
- `testcase_step`
- `requirement_revision`
- `requirement_spec_revision`
- `build`
- `platform`
- `user`

This means many domain objects are both rows in specialized tables and nodes in the hierarchy.

## Core Entities

- Test project: `testprojects`, plus hierarchy node, options, prefix and counter.
- Test suite: `testsuites`, plus hierarchy node.
- Test case: hierarchy node plus `tcversions` rows for versioned content.
- Test case step: `tcsteps`, attached to a test case version.
- Test plan: `testplans`, linked to project.
- Build: `builds`, linked to test plan.
- Platform: `platforms`, linked to test plan through `testplan_platforms`.
- Execution: `executions`, with step-level result rows in `execution_tcsteps` and WIP rows in `execution_tcsteps_wip`.
- Requirement spec: `req_specs`, hierarchy node, revision support.
- Requirement: `requirements`, `req_versions`, `req_revisions`.
- Requirement coverage: `req_coverage`, linking requirement versions to test case versions.
- Custom fields: `custom_fields`, assignment tables, and value tables for design/execution/test plan/build contexts.
- Roles and rights: `roles`, `rights`, `role_rights`, `user_testproject_roles`, `user_testplan_roles`.
- Attachments: `attachments` keyed by `fk_id` and repository handling in PHP.
- Integrations: `issuetrackers`, `testproject_issuetracker`, `reqmgrsystems`, `codetrackers`, project link tables.
- Plugins: `plugins`, `plugins_configuration`.

## Execution Model

Execution results are contextual:

- Test plan
- Build
- Platform, optional depending on test plan platform setup
- Test case version
- Tester/user
- Status and timestamps
- Optional linked bugs/issues
- Optional custom field execution values
- Optional step-level results

This is reflected in `executions`, `execution_tcsteps`, `execution_bugs`, `cfield_execution_values`, and manager logic in `testcase`, `testplan`, and `tlTestPlanMetrics`.

## Versioning Model

Test cases and requirements are versioned:

- Test case identity is separate from `tcversions`.
- Requirement identity is separate from `req_versions` and `req_revisions`.
- Links often target version IDs, not only logical entity IDs.
- Deleting or editing executed/frozen versions has special rights and rules.

## Permission Model

Default rights include execution, test plan planning, metrics, test case management, requirement management, product/project management, users/roles, custom fields, events, platforms, integrations, plugins and execution assignment.

Effective role can come from:

1. Global user role.
2. Test project role.
3. Test plan role.

`tlUser::hasRight()` and `roles.inc.php` resolve contextual rights.

## Rewrite Implications

- Do not flatten `nodes_hierarchy` too early. It supports tree operations across test projects, suites, cases, requirements, builds and platforms.
- Preserve version IDs as first-class identifiers in APIs.
- Treat execution status as an append/history model, not a single mutable field.
- Implement rights as typed policy checks with explicit context: `{ userId, projectId?, planId? }`.
- Model custom fields as a platform feature, not as incidental form fields.
