# Profile

## Verify

Run by `/milestone-implement` (per task) and `/hotfix` (gate-lite). The hard
gate is lint + build; scanning is recommended-but-optional:
- After Dockerfile or build-context changes, before a task is checked off:
  `hadolint Dockerfile` clean and `docker build` succeeds.
- Recommended-but-optional (not a hard gate): a vulnerability scan
  (`trivy image` / `grype`) with no new high/critical findings, and a
  `container-structure-test` run when a structure spec exists.
- `/hotfix` gate-lite: `hadolint` clean + `docker build` succeeds; run the scan
  / structure test only if the repo already wires one.

Toolchain checks `/milestone-review` runs *in addition to* the universal
cairn-file checks (`cairn_validate`, coverage completeness, `cairn_impact`):
- `docker build` succeeds from a clean context and `hadolint Dockerfile` reports
  no violations.
- The base image is pinned (a digest `@sha256:…` or explicit version tag, never
  a bare `latest`) so the build is reproducible.
- No secrets are baked into layers (no credentials/tokens in `ENV`/`COPY`);
  build-time secrets use BuildKit `--secret` mounts (which never persist in the
  image), never `--build-arg` (visible in `docker history`) or committed files.
- A `.dockerignore` is present and excludes build-context noise (`.git`, local
  caches) — stray context is drift.
- The declared changelog (`## changelog` slot) has an entry for this milestone's
  user-visible changes (no milestone numbers in user-facing text).

## Changelog

The repo's changelog file, read by `/hotfix`, the release-walk, and the
consistency-gate: **none** as a file. Release notes live in the GitHub release
body for each `v<major>.<minor>.<patch>` tag (D-002); the README package list
is the roster of record. The release-walk writes the release notes from the
milestone's user-visible changes instead of consolidating a changelog file.

## Release

Followed by `/cairn-release` — a container-registry release (never self-pushes):
- Version decision (patch/minor/major) from the declared changelog; pre-1.0
  conventions per DESIGN.md.
- Changelog consolidation (the declared file): retitle the dev heading to the
  version; group entries; prune noise.
- Full local verification: `hadolint` clean and `docker build` succeeds; run the
  scan / structure test if wired.
- Build the release image and tag it `v<version>` (and the moving `:latest` if
  the repo publishes one); a multi-arch repo builds with `docker buildx
  --platform`.
- Handoff checklist (user runs): `docker push <registry>/<image>:v<version>`
  (GHCR / Docker Hub / the declared registry), confirm the pushed tag, then tag
  the git commit `v<version>` and cut the GitHub release. cairn pushes nothing.
