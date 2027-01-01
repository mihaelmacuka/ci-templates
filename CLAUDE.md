# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose and current state

Shared GitHub CI templates, consumed by other service repositories. Templates prefixed `v1-` are for services deployed to K3S.

The repo was migrated from GitLab to GitHub in commit `33f0679`, which deleted all the GitLab templates. So far only `.github/workflows/v1-build-deploy.yaml` exists: it builds and pushes an image to `ghcr.io`, then restarts the same-named Deployment on K3S (chart `personal-app` in `personal-money-maker/infra`). Builds always run on GitHub-hosted runners, because they would starve the apps on the home server; only the deploy job runs on the in-cluster runner (`RUNNER_NAME` variable, skipped if unset). There is no build, lint or test tooling.

GitHub constraint that affects the layout: reusable workflows (`on: workflow_call`) are only callable from `.github/workflows/` directly, not from any subdirectory, so the version is a filename prefix (`v1-`) rather than a folder. Jobs run in the Alpine-based `docker:29-cli` container, so `run` steps must be POSIX `sh`, not bash.

## Legacy GitLab templates

The old templates are the reference for what service repos relied on. View them with:

```
git ls-tree -r --name-only c117544
git show c117544:v2/go-template.yml
```

The version directories meant something different then: old `v1/` was VM deployment (copy binaries over SSH, restart system services) and old `v2/` was Dockerized deployment (build and push an image, then `docker compose up -d` over SSH). Neither targeted K3S.

Behaviour spread across those files:

- **Services are driven by variables.** `SERVICE_NAME` is the central one: it determines the image name, the remote `/app/<service>` path and the default Flyway schema. `PROJECT_NAME` overrides it for the image and path in the v2 Docker template.
- **Go pipeline (v2):** `swagger` regenerates `docs/` with `swag` and commits it back with `[ci skip]`; `generate-models` generates API clients into `internal/external/<key>/` for each `SWAGGER_MODEL_<KEY>=<url>` variable; the Docker build runs after both.
- **Images** were tagged with both `latest` and the short commit SHA, with an optional `TAG_PREFIX`. Each line of `.env` was passed as a `--build-arg`.
- **Flyway:** migrations live in the service repo's `flyway/` directory, are checked for duplicate version prefixes, and run before deploy only when that directory changes.
- **Deploys** ran only on the default branch.
