# API and Integrations

Backlinks: [[source-testlink-code|Source TestLink Code]], [[architecture|Architecture]], [[feature-inventory|Feature Inventory]], [[migration-plan|Migration Plan]]

## REST APIs

The source contains REST implementations under:

- `lib/api/rest/v1/`
- `lib/api/rest/v2/`
- `lib/api/rest/v3/`

REST v3 uses Slim 4 via `lib/api/rest/v3/index.php`, `RestApi.class.php`, and `core/routes.php`. It supports custom API extension loading from `lib/api/rest/v3/custom/`.

Observed REST concerns:

- API key authentication through request headers.
- Test project, test plan, build, platform, keyword, test suite, test case and execution operations.
- Rights checks, especially `testplan_execute`.
- Validation around test plan API keys, build IDs, platform requirement and test case linkage.

## XML-RPC API

The XML-RPC API lives under `lib/api/xmlrpc/v1/`.

Important files:

- `xmlrpc.php`
- `xmlrpc.class.php`
- `APIErrors.php`
- `api.const.inc.php`

It is a large API surface and likely contains mature compatibility behavior. Migration should inventory exact methods before replacing or deprecating it.

## Issue Trackers

Issue tracker integrations are implemented under `lib/issuetrackerintegration/` with adapters for systems such as:

- Bugzilla
- FogBugz
- GitHub
- GitLab
- Jira
- Kaiten
- Mantis
- Redmine
- Trac
- Trello
- Tuleap
- YouTrack

Management UI and commands live under `lib/issuetrackers/`, with shared manager `tlIssueTracker` in `lib/functions/tlIssueTracker.class.php`.

## Code Trackers

Code tracker support lives under:

- `lib/codetrackerintegration/`
- `lib/codetrackers/`
- `lib/functions/tlCodeTracker.class.php`

Observed adapter: Stash REST.

## Requirement Management Systems

Requirement manager integration lives under:

- `lib/reqmgrsystemintegration/`
- `lib/reqmgrsystems/`
- `lib/functions/tlReqMgrSystem.class.php`

The interface includes project, baseline and requirement retrieval concepts.

## Authentication Integrations

Authentication includes:

- Local password auth through `doAuthorize.php`.
- LDAP support through `ldap_api.php` and config.
- OAuth support through `oauth_api.php`, login flow in `login.php`, and provider examples.

## Rewrite Implications

- Keep external issue tracker adapters server-side.
- Isolate integration credentials in encrypted/sealed storage.
- Introduce typed integration interfaces and background sync where possible.
- Preserve REST/XML-RPC behavior only after deciding compatibility requirements.
- For a new Next.js app, create a clean internal API first, then add compatibility adapters as separate route groups.
