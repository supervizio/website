<!-- updated: 2026-02-25T01:00:00Z -->
# GitHub Configuration

## Purpose

GitHub-specific configurations: workflows, templates, and instructions.

## Structure

```
.github/
├── workflows/          # GitHub Actions
│   ├── quick.yml, ci.yml, post-commit.yml
│   ├── pages.yml
│   ├── docker-images.yml, private-addresses.yml, release.yml
│   └── CLAUDE.md
└── CLAUDE.md           # This file
```

## Workflows

| Workflow | Trigger | Description |
|----------|---------|-------------|
| quick.yml | PR to develop | Cheap checks |
| ci.yml | promotion PR to main | Checks and image build |
| pages.yml | push to main (site/) | Put the site online |
| docker-images.yml | push to main, daily | Publish the devcontainer image |
| release.yml | push to main | Create release with claude-assets.tar.gz |

## Conventions

- Workflows use reusable actions where possible
- Secrets stored in GitHub repository settings
- Pull requests go to `develop`; `main` only receives promotions
