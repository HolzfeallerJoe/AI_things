---
name: backend-upgrade
description: Use when the task plans or implements a backend rewrite,
 migration, dependency upgrade, or substantial backend change.
 Skip standalone testing, troubleshooting, and deployment verification.
---

# Backend rewrites and upgrades

Apply the shared conventions to the requested work while preserving the target project's architecture, language, hosting platform, and existing authorization boundaries. This skill does not authorize deployment, production writes, message delivery, remote pushes, or data deletion.

## When to use this skill

Apply this skill when the user asks to plan or implement a backend change.
Use the verification guidance when validating that change as part of the
same task.

Skip this skill when the user only asks to test, inspect, compare, or
diagnose an existing backend or deployment. Repeat tests against an
already deployed rewrite count as standalone verification.

## Establish scope and evidence

Read the applicable project instructions and inspect the working tree before editing. Distinguish a requested review, implementation, deployment validation, or migration. Do not turn a request to assess the backend into permission to rewrite it.

Determine from the actual repository and deployment information:

- Runtime, framework, compiler or generators, dependency manifests, and database drivers.
- Deployed service topology, database server versions, persistent volume identities or bind mounts, and external integrations.
- CI provider, branch roles, required checks, release-version source, artifact registry, and current publication behavior.
- Configuration selected at build time versus configuration supplied at runtime.
- Which environment is in scope, whether environments share databases or credentials, and which actions can contact real recipients.

Repository examples are not proof of the running deployment. Record unverified assumptions and ask only for information that affects the next decision. Request aggregate counts or non-secret metadata rather than credentials or complete configuration files.

Keep application upgrades, database server upgrades, schema changes, and infrastructure moves as distinct decisions. An application migration does not upgrade database server binaries. Preserve data and storage identities unless the authorized task includes a verified migration path.

## Choose the relevant conventions

Read [references/standards.md](references/standards.md) when configuring dependency automation, CI inputs, versioning, releases, or environment selection. It separates required user conventions from additional recommendations.

For GitLab CI or Renovate work, also read [references/gitlab-ci.md](references/gitlab-ci.md) and use the bundled canonical templates. This is the user's required configuration, not an optional example. Keep its job/input names, run modes, update policy and publication safeguards consistent across projects. Adapt only the documented project-specific values; do not request a reference repository or depend on one. Explicit user instructions can override this policy. Do not change an unrelated CI platform merely to apply the template.

Map branch roles and version files to the target project. Apply the required conventions only to areas covered by the request. Preserve existing explicit project choices; explain conflicts before changing them. Do not introduce containers, a new branch model, or a new hosting platform merely because examples mention them.

Before implementing provider-specific configuration, verify the installed version and relevant official documentation or schema. Do not transplant old tool options, image versions, regular expressions, or credentials from another project.

Prefer a supported LTS line where one exists, otherwise a current stable release. Verify compatibility across the runtime, build tools, drivers, and deployed services. Explain necessary exceptions. Do not represent prerelease exclusion or an even major number as a universal LTS policy.

## Implement within the chosen scope

Repair a failing baseline before relying on it to evaluate an upgrade. Keep changes reviewable and retain tests that exercise observable behavior. For rewrites, preserve externally consumed API contracts unless breaking changes are explicitly part of the task.

Keep one application-version source and update only its corresponding manifest or lockfile fields. Dependency version fields are separate. When adjusting CI, inspect the complete path from pipeline input through job rules to the commands that publish artifacts.

Treat application rollback and data rollback separately. A backup is not a verified recovery path until restoration has been exercised in an appropriate environment. Do not replace an existing database volume with an empty one to make a test pass.

Only the section titled "Additional recommendations" in the standards reference is optional. The canonical GitLab/Renovate policy is required within its stated scope. Neither section authorizes unrelated features or additional external actions.

## Verify the actual result

Read [references/verification.md](references/verification.md) for deployment, migration, or end-to-end validation. Select checks that match the changed behavior and available environment.

Use isolated local resources for test builds and generated artifacts. Do not silently repoint or modify a sibling application. Respect repository boundaries and hardware limits; distinguish API checks, emulator checks, physical-device checks, and untested platforms.

For a remote environment, classify requests by actual side effects before executing them. A script named smoke test may import data or send messages. Do not run such a script as a read-only check without inspecting it.

Recheck recipients and environment isolation after migrations. Do not carry forward a previous assumption that only test devices are registered. Never resend or rerun an import simply because the client timed out.

## Finish with a reviewable handoff

Report:

- What changed, where the version and environment selection now come from, and the resulting CI and artifact behavior.
- Evidence from tests against the relevant code and deployment, including sample coverage and its limits.
- Remaining work, accepted limitations, and any unverified deployment or recovery steps.
- Repository status, commits created, and whether anything still needs pushing or deploying.

Do not claim migration completeness from a few successful detail pages or complete system validation from a health endpoint. Keep diagnostic artifacts out of commits, restore temporary test settings, and stop services started for the task.
