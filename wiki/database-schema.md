# Database Schema

Backlinks: [[domain-model|Domain Model]], [[migration-plan|Migration Plan]], [[source-testlink-code|Source TestLink Code]]

Source: `raw/testlink-code/install/sql/postgres/testlink_create_tables.sql` and `raw/testlink-code/install/sql/postgres/testlink_create_default_data.sql`.

## Table Groups

### Hierarchy and Audit

- `node_types`
- `nodes_hierarchy`
- `transactions`
- `events`
- `db_version`

These tables provide generic tree modeling and audit/event tracking.

### Users, Roles and Rights

- `users`
- `roles`
- `rights`
- `role_rights`
- `user_testproject_roles`
- `user_testplan_roles`
- `user_group`
- `user_group_assign`

These tables implement global, project and plan-level authorization.

### Test Projects and Test Specification

- `testprojects`
- `testsuites`
- `tcversions`
- `tcsteps`
- `testcase_keywords`
- `testcase_relations`
- `testcase_script_links`
- `testcase_platforms`
- `keywords`
- `object_keywords`

These tables represent test specification content, test case versions, steps, metadata and relations.

### Test Planning

- `testplans`
- `builds`
- `testplan_tcversions`
- `testplan_platforms`
- `platforms`
- `milestones`
- `risk_assignments`
- `user_assignments`
- `assignment_status`
- `assignment_types`
- `baseline_l1l2_context`
- `baseline_l1l2_details`

These tables represent planning context, build/platform coverage and work assignment.

### Execution

- `executions`
- `execution_tcsteps`
- `execution_tcsteps_wip`
- `execution_bugs`

Execution is historical and contextual. Do not model it as only the latest status.

### Requirements

- `req_specs`
- `requirements`
- `req_versions`
- `req_revisions`
- `req_specs_revisions`
- `req_coverage`
- `req_relations`
- `req_monitor`

Requirements support specs, versions, revisions, relationships, monitors and coverage links to test case versions.

### Custom Fields

- `custom_fields`
- `cfield_node_types`
- `cfield_testprojects`
- `cfield_design_values`
- `cfield_execution_values`
- `cfield_testplan_design_values`
- `cfield_build_design_values`

Custom fields are cross-cutting and context-specific. They need a dedicated service in the rewrite.

### Attachments, Templates and Inventory

- `attachments`
- `text_templates`
- `inventory`

These support uploaded files, reusable rich text and project inventory data.

### Integrations and Plugins

- `issuetrackers`
- `testproject_issuetracker`
- `reqmgrsystems`
- `testproject_reqmgrsystem`
- `codetrackers`
- `testproject_codetracker`
- `plugins`
- `plugins_configuration`

These tables store external system configuration and project links.

## Default Data

Default data seeds:

- DB version: `DB 1.9.20`.
- Node types for project, suite, case, versions, plan, requirements, build, platform and user.
- Roles including admin, leader, tester, senior tester, guest, test designer and no-rights.
- Rights including test plan execution/planning/metrics, test case management, requirement management, user/role management, custom fields, events, platforms, integrations, plugins and execution assignment.

## Rewrite Notes

- Some relationships are enforced by application logic rather than explicit foreign keys. Migration must infer constraints from manager classes and query patterns.
- Keep `nodes_hierarchy` operations transactional.
- Add database constraints cautiously after verifying legacy data quality.
- Consider preserving table names during early migration to reduce data migration risk, then introduce cleaned read models or views for Next.js services.
- Build explicit indexes for common dashboards and execution reports after porting `tlTestPlanMetrics`.
