# renovate-config

Shared Renovate presets for the Kehet repos.

| Preset | Use in | Does |
|---|---|---|
| `github>Kehet/renovate-config` | apps, libraries and sites with PR checks | `base`, plus automerge of GitHub Actions updates, patch updates and minor updates of dev dependencies |
| `github>Kehet/renovate-config:base` | repos where a merge is deployed by hand | weekend schedule, 3-day minimum release age, digest pinning, `fix(deps)` commits, no automerge |

Commits are `fix(deps)` rather than `chore(deps)`, so each merged update makes release-please open a release PR.

A repo's `renovate.json` extends one preset and keeps only what is its own: `ignorePaths`, `constraints`, `hostRules`, package groups and version holds.
