<!-- updated: 2026-02-25T01:00:00Z -->
# GitHub Actions Workflows

## Purpose

CI/CD of the website. Pull requests go to `develop`; `main` only receives the
promotion of `develop` (kodflow/post-commit, version 2, `.github/flow-policy.json`).

## Workflows

| File | Description |
|------|-------------|
| `quick.yml` | Pull request to `develop`, when marked ready: the address scan, and `image-lint.yml` when the image changed; summary `ci-develop` |
| `ci.yml` | Promotion pull request to `main`: address scan, `image-lint.yml`, image built without publishing when `.github/select` says so; summary `ci-main` |
| `image-lint.yml` | hadolint, COPY sources, shell and JSON of `.devcontainer/images` (`.github/scripts/check-image.sh`) |
| `pages.yml` | Put the site online: push to `main` touching `site/**` or itself, or dispatch |
| `post-commit.yml` | History gate, rules in kodflow/post-commit |
| `docker-images.yml` | Build and push devcontainer images |
| `release.yml` | Create GitHub Release with claude-assets.tar.gz |
| `private-addresses.yml` | Fail if any tracked file holds an RFC 1918 address (`.github/scripts/check-private-addresses.sh`, no allowlist) |

## docker-images.yml

- **Trigger**: Push to main, call from `ci.yml` (build only), daily schedule (4AM UTC), dispatch
- **Registry**: ghcr.io
- **Tags**: latest, commit SHA
- **Platforms**: linux/amd64, linux/arm64
- **Cache busting**: Scheduled builds pass `CACHE_BUST_DYNAMIC=YYYY-MM-DD` to pull latest tool versions

## release.yml

- **Trigger**: Push to main, workflow_dispatch. Always skipped here: its guard names the template repository
- **Action**: Generates `claude-assets.tar.gz` and creates a GitHub Release
- **Tag format**: `vYYYY.MM.DD-<sha7>`
- **Latest**: Always marks as latest release (used by `install.sh`)

## Conventions

- Use `ubuntu-latest` runners
- Cache Docker layers for speed
- Action SHAs pinned with version comments
- Use GITHUB_TOKEN for authentication
