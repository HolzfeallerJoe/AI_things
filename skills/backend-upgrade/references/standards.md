# Shared standards

These are required user conventions for configuration work within the requested scope. For GitLab CI and Renovate, use [the canonical configuration](gitlab-ci.md) and its bundled assets. Adapt project values, not the policy or pipeline structure. Explicit user instructions take precedence. These standards do not require every backend to adopt the same application stack.

## Dependency automation

- Run the dependency bot through the project's CI platform, with scheduled and manual entry points.
- Use the exact GitLab pipeline input `renovate-mode`, with `auto`, `run`, and `dry-run`, defaulting to `auto`. Auto runs only on the exact branch names `testing`, `main`, `master`, and `develop`; other branches skip the Renovate job entirely. Explicit `run` or `dry-run` enables a selected feature branch with the normal grouping and merge rules.
- Group minor and patch dependency updates into one merge request. Enable automerge after required checks succeed. Keep major updates in separate requests with manual merging.
- Use a repository-wide concurrency limit of five open update requests. Exempt the minor/patch group where the bot supports that override. The remaining requests still follow a repository-wide limit; this is not an independent quota of five major requests plus the group.
- For Renovate, use `rangeStrategy: "bump"` for supported managers such as npm, so manifest minimums and lockfiles advance together. Skip unstable prereleases by default.
- Add consistent labels such as `type:dependency` and `auto-update`. Enable the dependency dashboard and link to it from project documentation instead of synchronizing its content into the README.
- Use `Europe/Berlin` unless the user explicitly chooses another timezone. Configure the regular Monday 05:00 run in the GitLab schedule; do not add a second repository time window that prevents manual runs.
- Set `fetchChangeLogs: "off"` for GitLab so no GitHub token is required. Keep the dashboard enabled and use platform MR automerge only after successful required checks.
- Keep live and test-branch behavior equivalent except for explicitly selected dry-run behavior. Do not silently add a one-request test limit or disable automerge only for the test branch.

For Renovate, verify grouping, overrides, and the effective configuration with the current validator. A dry-run does not prove that the bot can create branches, open requests, or merge. Check actual platform merge permissions, protected-variable availability, and required checks before claiming automerge works. A successful pipeline that skips all relevant tests is insufficient evidence.

Prerelease exclusion is not LTS discovery. Do not invent a universal option for "newest LTS, otherwise stable" or maintain a hand-written LTS version list without a deliberate project decision. Resolve available support policies and bot capabilities for the dependencies involved.

## Version source and artifact publication

- Keep one application version in a version-controlled manifest or dedicated version file. Use that version for release artifacts.
- CI reads the version; it does not create extra version-bump commits.
- Dependency update requests bump the application's patch version and synchronize every file representing that same version. For example, update both root application-version fields in an npm lockfile, without modifying unrelated dependency versions.
- Follow semantic version arithmetic: `0.0.9` becomes `0.0.10` after a patch bump.
- Preserve the base version when moving a release from integration to production. Environment suffixes distinguish artifacts; they do not represent a separate application release counter.

| Environment role | Versioned identifier example | Moving alias example |
| --- | --- | --- |
| Development or integration | `1.2.3-dev` | `develop` |
| Production | `1.2.3` | `latest`, `production` |

Alias names are examples for the target artifact platform. Avoid redundant aliases with identical meaning. The development alias follows the latest successful integration publication. Production aliases may advance only to the highest stable version present in the relevant registry or release store, using semantic version comparison rather than lexical sorting. Publishing an older version must not move them backward.

Serialize the whole production publication decision, from checking existing versions through updating aliases. A lock only around the final push leaves a race. Separate development and production publication namespaces or identifiers, and keep manual publication paths consistent with the same rules.

## Build controls

- Use the exact GitLab pipeline input `image-build`, with string values `auto`, `true`, and `false`, defaulting to `auto`.
- `auto` enables application artifact publication on the designated integration and production branches.
- `true` explicitly enables the build for the selected branch. `false` explicitly skips it.
- Scheduled and merge-request pipelines skip application artifact publication even when the build input is enabled. Validation remains enabled for all pipeline types.
- Do not confuse container pull policy with application updates. Use only policies allowed by the runner or hosting platform; a repository setting cannot override runner restrictions.

## Environment isolation

Use separate persistent data stores and credentials for development and production. Separate external service projects or accounts where their effects must be isolated.

Make environment selection explicit. Missing development credentials must fail rather than falling back to production. A development image tag does not prove its contents or runtime configuration are for development.

Keep logical configuration names and paths consistent when feasible, while selecting the correct environment-specific values. Identify whether runtime mounts or variables override configuration included at build time. Do not prescribe baking secrets into artifacts as the default.

## Data and dependency upgrades

Prefer supported LTS versions, otherwise current stable versions. Validate the compatibility set, including compilers, generators, drivers, database servers, and deployment images. Record justified exceptions.

Retain database server majors and persistent volume or mount identities until an authorized upgrade includes backup, migration, and verification steps. Distinguish an application schema migration from a database server binary upgrade.

# Additional recommendations

Evaluate these when relevant to the requested work. They are not automatic requirements or claims about already implemented behavior.

- Keep published versioned release artifacts immutable and identifiable by commit and digest. Where possible, promote the same tested artifact. If environment-specific builds are required, do not describe separately rebuilt artifacts as identical. Explain how immutability interacts with any existing process that rebuilds the same version.
- Prefer runtime secret injection through a secret store or protected mounts. Use least-privilege service accounts and document rotation.
- Verify rollback compatibility with database schema changes and test backup restoration separately from application rollback.
- Run long imports or migrations as background jobs with a status endpoint, bounded concurrency, and idempotent retries. A quick `202 Accepted` response is useful when clients would otherwise wait for the entire job.
- Separate liveness from readiness. Include relevant dependency readiness rather than treating a fixed health response as a database check.
- Provide actionable, sanitized diagnostics and request correlation. Avoid registration tokens, keys, full user payloads, and unfiltered device notification dumps.
- Document API caps and pagination. A client filtering only its downloaded records cannot search an entire migrated history.
