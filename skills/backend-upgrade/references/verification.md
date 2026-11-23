# Verification by scope

Choose the checks that provide evidence for the requested change. Do not run every test category automatically or create tests that merely mirror configuration text.

## Establish a safe target

Confirm the exact hostname, deployment, and environment. Inspect test scripts before use and classify their network calls. Import triggers, registration requests, replay endpoints, and message tests can change state even if their names sound diagnostic.

For an initial production check, prefer bounded public read requests. Avoid stress tests, unknown administrative endpoints, and authenticated mutations outside the agreed scope. Respect access rules for remote logs; copying them locally does not make them local application logs.

An old test client may still point to the previous backend. Verify its actual request destination. Isolate temporary hostname overrides from the real project, use available devices, and do not claim checks on unavailable platforms.

## API and client checks

Adapt the following to the public contract:

- HTTPS and certificate validation, expected redirect behavior, and applicable client-origin CORS.
- List and detail response shapes, ordering, filters, empty results, and query caps or pagination.
- Unknown identifiers and malformed inputs, with the expected status and safe error shape.
- Access protection on endpoints that can be checked without exposing private data or performing an action.
- Streaming connection establishment where relevant, without assuming that an open connection proves event delivery.
- Client rendering of real response data, opening the correct record, and preservation of local state across restarts where relevant.

Record actual loaded content as well as the URL. Frameworks such as Ionic retain hidden pages in the DOM; inspect the visible active page instead of the first matching component.

A local test suite and build do not prove that the deployed version, reverse proxy, configuration, and database work together. Conversely, a live smoke check does not replace behavior tests for changed logic.

## Data migration checks

For a historical dataset, sample multiple years, sources, and record shapes. Compare search or list results with details by stable identifier. Include important nullable fields, arrays, batches or relationships, links, and dates.

Distinguish these claims:

| Evidence | Supported conclusion |
| --- | --- |
| A historical record opens | That record is available |
| Multiple old records pass | The selected historical samples are usable |
| Counts match | The totals agree, but identity and content may differ |
| Source and target ID sets and relevant contents match within a defined snapshot | The compared migration scope is complete |

Without access to the source snapshot, do not claim full migration equivalence. The oldest observed sample is not necessarily the oldest database row. Account for source changes during migration when defining the comparison snapshot.

Check storage migration separately from application schema migration. Preserve backup and recovery artifacts until the agreed acceptance checks pass.

## External effects and end-to-end flows

Before sending messages or invoking another external action, confirm the actual recipient set and environment separation. Start with aggregate counts and known test identities; do not request a dump of tokens or credentials. A count alone does not prove ownership. Recheck after registering the test target and again after any migration that may import recipients.

When the user authorized the workflow, use the smallest controlled target set. If recipients or environment cannot be established, stop before sending and continue independent read-only checks. When direct credential use is prohibited, let the operator execute the protected request and return only sanitized results.

Distinguish provider acceptance, real device receipt, foreground handling, background notification display, and opening the correct record. A field called `delivered` is not proof of device receipt if the underlying state is only provider acceptance.

For an import-driven flow, verify the import event and persistence separately from automatic delivery. A notification-test endpoint alone does not exercise the importer. Manually triggering the regular importer exercises its pipeline but not its scheduling.

Do not delete a production row merely to force an event. Prefer a genuinely new test source item or an isolated environment. If a controlled reimport of existing data is specifically authorized, establish a restorable backup, the exact single-record scope, and recovery steps first. Do not restart into a backfill mode that suppresses the event being tested.

A client timeout does not establish that a server job stopped. Check existing evidence before retrying. Avoid duplicate imports, notifications, or other side effects.

## Evidence and cleanup

Store the target, date, tested version when available, checks, observed results, and limitations in a suitable temporary artifact or existing project reporting location. Keep repository content in the project's documentation language. Do not include credentials, private tokens, or unrelated device content.

Restore temporary filters and test records when appropriate, remove temporary port forwards, and stop services or emulators started by the task. Preserve user data and unrelated changes. Report what remains untested, including scheduling, migration equivalence, or hardware-specific behavior.
