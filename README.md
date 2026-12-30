# renovate-config

Shared Renovate presets for `jwhumphries` repos.

## Presets

| Preset | Extend as | What it does |
|---|---|---|
| `default.json` | `github>jwhumphries/renovate-config` | `config:best-practices`, a `dependencies` label, majors assigned to `jwhumphries`. No schedule or grouping. Kept as is for repos that have not moved to `grouped`. |
| `grouped.json` | `github>jwhumphries/renovate-config:grouped` | Opens updates all day Monday, US Eastern. One automerging PR (`renovate/all-non-major`) for every minor, patch, pin and digest update. Majors get one PR each, are never automerged and are assigned to `jwhumphries`. Lock file maintenance on the first Monday of the month, automerged. Adds `customManagers:dockerfileVersions` and `customManagers:githubActionsVersions` and turns off rate limits. Turns off the `helm-values` manager for `chart/values.yaml` (at any depth), because the release workflow stamps `image.digest` there and Renovate would otherwise pin it to the digest of `:latest`. |
| `dagger.json` | `github>jwhumphries/renovate-config:dagger` | Reads `// renovate:` markers above Go constants in `dagger/` and `.dagger/`, `engineVersion` in `dagger.json` and `dagger-module.toml`, and remote modules in `dagger.json` (`source@tag` plus `pin`) and `dagger.toml` (`source@commit" # tag`). Engine, CLI, remote modules and Dagger module `go.mod` updates share one automerging `renovate/dagger` PR. Sets `goGetDirs` for Dagger module `go.mod` files, whose generated code is gitignored. Sets `ignorePaths`: Renovate's defaults without `**/test/**` and `**/tests/**` (a Dagger tests module lives in `dagger/tests`), plus Dagger's generated paths. A repo using it must not set `ignorePaths` itself, as that replaces the list. |
| `go.json` | `github>jwhumphries/renovate-config:go` | Go and golangci-lint version bumps share one automerging `renovate/go-toolchain` PR. |

### Go and golangci-lint move together

golangci-lint bundles the Go it type-checks with, and an older golangci-lint
cannot read code built for a newer Go. `go.json` keeps their version bumps in
one PR, apart from the weekly group, so a Go release the linter does not
support yet holds back only that PR. Digest-only refreshes of the images stay
in the weekly group.

## Using it in a repo

An app built from app-base, with `.github/renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>jwhumphries/renovate-config:grouped",
    "github>jwhumphries/renovate-config:dagger",
    "github>jwhumphries/renovate-config:go"
  ],
  "baseBranchPatterns": ["dev"]
}
```

Leave out `ignorePaths`, `prHourlyLimit`, `minimumReleaseAge`, automerge rules
and custom managers for Dagger; the presets cover them. Automerge needs
"Allow auto-merge" on in the repo and a required status check, or Renovate
merges on its next weekly run instead.

## Central run

`.github/workflows/renovate.yml` runs Renovate once a week (Monday 05:15 UTC,
early in the `grouped` window, because GitHub can start it many hours late) and on demand, for the repos listed in
`RENOVATE_REPOSITORIES`. It needs a `RENOVATE_TOKEN` secret in this repo. A
repo without a Renovate config file is skipped, and none is onboarded.

To add a repo:

1. Give it a `.github/renovate.json` that extends the presets.
2. Add `jwhumphries/<repo>` to `RENOVATE_REPOSITORIES` in the workflow.
3. Delete the repo's own `.github/workflows/renovate.yml` at the same time
   (merge both PRs together), so it is not run twice.

A run started by hand on any day but Monday (US Eastern) only automerges
for `grouped` repos; it opens and updates no branches.
