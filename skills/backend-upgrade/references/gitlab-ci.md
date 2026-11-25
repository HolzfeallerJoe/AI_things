# Canonical GitLab CI and Renovate configuration

Use this configuration whenever the requested backend modernization includes GitLab
CI or dependency automation. It is a user requirement. Do not substitute a different
pipeline layout, input interface or update policy based on another repository.
The bundled files are sufficient; no external project reference is needed.

## Files to install

| Bundled asset | Target file |
| --- | --- |
| [gitlab-ci.yml.template](../assets/gitlab-node/gitlab-ci.yml.template) | `.gitlab-ci.yml` |
| [renovate.json.template](../assets/gitlab-node/renovate.json.template) | `renovate.json` |
| [renovate.sh.template](../assets/gitlab-node/scripts/renovate.sh.template) | `scripts/renovate.sh` |
| [publish.mjs.template](../assets/gitlab-node/scripts/publish.mjs.template) | `scripts/publish.mjs` |

The assets implement the validated Node/Docker configuration. For another application
stack, retain the same CI contract and policy; adapt its test commands, database
services, dependency managers and application-version reader. Do not add MongoDB or
an npm application manifest to an unrelated stack merely to fit an example.

## Required pipeline contract

Use `spec:inputs`, followed by the YAML document separator. Do not replace these
inputs with ad hoc pipeline variables or change their names:

| Input | String options | Default |
| --- | --- | --- |
| `renovate-mode` | `auto`, `run`, `dry-run` | `auto` |
| `image-build` | `auto`, `true`, `false` | `auto` |

Use exactly these three job/stage names, in this order:

1. `validate`: run the application's syntax/build checks, unit and integration tests,
   and relevant dependency security checks. Include merge-request pipelines explicitly.
   Do not copy a narrower MR-only validation rule or allow a publishing pipeline to
   bypass required tests. Override test database settings inside the job so deployment
   variables cannot redirect tests to a live database.
2. `renovate`: run on scheduled and web pipelines with a branch, only after successful
   application validation. Validate `renovate.json` with
   `renovate-config-validator --strict`, then invoke the bot. The web job starts
   automatically; there is no second manual-job click.
3. `build_image`: run in a public Node LTS image with Docker CLI/buildx. Keep publication
   serialized across version inspection, build, push and moving-alias decisions.
   The bundled setup uses the runner's mounted `/var/run/docker.sock`. Explicitly
   select `unix:///var/run/docker.sock`, clear inherited Docker context/TLS variables,
   check that the socket exists and run `docker version` before publication.

Do not add `needs: []` or other dependencies that bypass successful validation for
the bot or image publication. Do not attach a Docker-in-Docker service to a runner
that mounts the host Docker socket: volume mounts also apply to service containers
and prevent DinD from creating its socket. If a different runner requires DinD,
verify privileged mode and shared TLS certificates before adapting the transport.
Do not fall back to unauthenticated TCP to bypass a failed TLS setup.

Do not add a separate `validate_renovate` job. Its strict validation belongs at the
start of `renovate`. Use the full Renovate image, `GIT_STRATEGY=fetch`, a resource group
and `interruptible=false`. Set `pull_policy=always` where the runner permits it.
If the runner forbids that policy, report the limitation rather than claiming the
repository setting can override runner policy.

## Run modes and image decisions

| Renovate input | `testing`, `main`, `master`, `develop` | Other branch |
| --- | --- | --- |
| `auto` | Regular run | Skip job entirely |
| `run` | Regular run | Regular run |
| `dry-run` | Full dry-run | Full dry-run |

An explicit `run` uses the same grouping and automerge policy on every selected
branch. Clear an inherited dry-run setting before selecting the requested mode.
Keep the exact four-name auto allowlist in both the job rules and shell script.
The job rules exclude auto runs on other branches before the runner starts. The
shell guard exits successfully before requiring a token or invoking Renovate if
called directly in auto mode on another branch. Explicit `run` and `dry-run`
remain available on any selected branch in web or scheduled pipelines.
Reject invalid modes, missing branch, missing bot token or missing project information
before invoking Renovate. Pass the selected branch as a JSON array, not a comma-split
string. Never silently process the repository default branch instead.

For `image-build`, `auto` publishes only on integration/production branches, `true`
also allows another explicitly selected branch, and `false` skips publication.
Scheduled and merge-request pipelines never publish, even with `true`. Keep these
exclusions ahead of all enabling rules. A bot-only web run uses `image-build=false`.

## Required Renovate policy

Preserve these settings and behaviors:

- Use `config:recommended`, `Europe/Berlin`, an enabled dependency dashboard and
  `addLabels` containing `type:dependency` and `auto-update`.
- Set `fetchChangeLogs=off`. GitLab operation must not require a GitHub token.
- Set `prConcurrentLimit=5` and `prHourlyLimit=0`. The single grouped minor/patch MR
  has `prConcurrentLimit=0`, exempting it from the repository cap.
- Use npm `rangeStrategy=bump`, updating manifest minimums and lockfiles together.
- Set root `automerge=false`, `platformAutomerge=true`, `automergeType=pr`,
  `ignoreTests=false`, `ignoreUnstable=true`, and `rebaseWhen=behind-base-branch`.
- Group only minor/patch updates in one MR and enable automerge for that group after
  successful required checks. Major, pin and digest updates are not automatically merged.
- Keep explicit support-policy review for Node major updates through dashboard approval.
- Bump the application's patch version within dependency MRs and synchronize the
  manifest and both npm lockfile root version fields. Do not enable a second
  independent version-bump mechanism or change dependency version fields by accident.
- Configure regular runs through a GitLab schedule on the integration branch,
  Monday 05:00 Europe/Berlin. Do not add a repository time window that blocks manual
  runs on other days. Configure remote schedules only when that action is authorized;
  otherwise hand off the required settings.

Load the checked-out `renovate.json` through `RENOVATE_CONFIG_FILE`, use
`RENOVATE_REQUIRE_CONFIG=ignored`, disable onboarding/autodiscovery, and explicitly
select the current GitLab project and branch. The supplied shell script implements
this behavior. Keep protected-token availability and bot MR/merge permissions as
server-side prerequisites; do not store credentials in the templates.

## Project substitutions

Resolve each role once and apply it consistently to all assets:

| Marker | Substitute |
| --- | --- |
| `__PROJECT_SLUG__` | Target project's resource-group prefix |
| `__INTEGRATION_BRANCH__` | Existing integration branch, such as `develop` or `testing` |
| `__PRODUCTION_BRANCH__` | Existing production branch, such as `main` or `master` |
| `__INTEGRATION_ALIAS__` | Existing development image alias, normally the integration branch |
| `__NPM_PACKAGE_REGEX__` | Actual npm package name, escaped for both regular expressions and its JSON string |

Do not rename branches to fit the template. For an npm name containing `.`, first
escape it as a regex literal, then JSON-escape that result before substituting into
the raw JSON template. Parse the resulting JSON and test its version matches.

Integration/production substitutions configure image publication roles. They do
not replace Renovate's exact `testing`/`main`/`master`/`develop` auto allowlist.

Other allowed adaptations are the pinned supported tool versions, application test
commands, isolated database services, actual Compose filenames and dependency-manager
list. Populate `ignorePaths` only for genuine archived/vendor/compatibility fixtures.
Keep those fixtures unchanged unless their update is part of the task.

The version pins in the assets are a tested baseline, not a perpetual claim of
latest support. Verify the current supported versions and relevant schema before
use; changing pins does not authorize changing the policy above. Use the dashboard
object form supported by the selected validator; do not copy deprecated syntax.

The publisher reads one application-version source. Preserve versioned development
tags, stable production tags and feature-branch preview tags without moving aliases.
The bundled production alias is `latest`; do not move it backward or overwrite an
existing version tag. It verifies registry pagination and allowed authentication
hosts and uses password-stdin. Adapt only the project roles, version reader and
existing registry scheme; do not replace it with an unguarded build/push loop.

No marker may remain in generated project files. Do not copy template files with
unresolved markers into an active pipeline.

## Verification and handoff

1. Materialize and parse both YAML documents and `renovate.json`. Run the pinned
   strict validator and shell/JavaScript syntax checks.
2. Test all mode/branch combinations, including explicit `run` on a feature branch,
   inherited dry-run state and literal commas in branch names. Missing inputs or
   credentials must stop before any real bot request.
3. Check image rules for push, web, schedule and MR pipelines with all three inputs.
   Schedule/MR exclusions must win; validation must remain enabled.
4. Verify version-bump matching changes exactly the application fields. Exercise
   semantic version ordering, previews, registry paging and failed authentication
   with synthetic responses. Do not publish images merely to verify configuration.
5. Identify required remote GitLab input support, runner socket binding, masked
   `RENOVATE_TOKEN`, merge permissions, required successful pipelines and schedule.
   Distinguish local validation from remote CI lint, real MR creation and automerge.

Do not run the real bot, push, publish, deploy or change remote project settings
unless the current task authorizes that action. Installing this skill or applying
its templates grants no additional execution permission.
