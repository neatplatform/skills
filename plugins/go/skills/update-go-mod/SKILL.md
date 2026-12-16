---
name: update-go-mod
description: >
  Update Go module dependencies in go.mod and go.sum (at any depth, one module at a time)
  to the latest version within each dependency's current major version,
  Use when the user asks to bump, update, upgrade, refresh, or check Go dependencies or Go modules,
  or asks "are our Go dependencies up-to-date" for this repo.
---

# Update Go module dependencies in go.mod and go.sum

A `require` line in `go.mod` pins a dependency in one of three ways in practice:

```
require (
	github.com/stretchr/testify v1.12.1
	github.com/jackc/pgx/v5 v5.7.2
	golang.org/x/exp v0.0.0-20250408133849-7e4ce0ab07d0
)
```

The first is a semver tag, the second is a semver tag on a `/vN` major-version module path,
and the third is a pseudo-version (a specific commit, used when a module has no suitable tag).

In Go, a new major version (v2 and up) is a *different module* with a different import path (`.../v5` → `.../v6`).
Moving to it means rewriting imports and usually adapting to API changes, so it is not a dependency bump.
This skill updates within the current major version only, and *reports* newer major versions without applying them.

Never hand-edit `go.sum`, and do not hand-edit `require` versions in `go.mod` either:
let `go get` and `go mod tidy` resolve the module graph,
so minimum version selection, indirect dependencies, and checksums all stay consistent.

## 1. Find the target(s)

  - If invoked with an argument that looks like a path or glob, scope to that module (or modules) only.
  - Otherwise, recursively find every `go.mod` under the current directory (any depth):

    ```
    find . -type f -name go.mod -not -path '*/vendor/*' -not -path '*/testdata/*' -not -path '*/.git/*'
    ```

    Each `go.mod` is its own module: run every command below from that module's directory.
    Confirm the list with the user before touching more than one module.

  - If a `go.work` file exists, set `GOWORK=off` on every command below,
    so each `go.mod` is resolved and updated on its own rather than through the workspace.
  - If an argument contains `--dry-run`, do the full analysis and report but skip step 4 (no file edits).
  - If an argument asks to include indirect dependencies (e.g. `--all` or "including indirect"),
    include them in step 2; otherwise update direct dependencies only and let indirect ones move as needed.

## 2. List available updates

From the module directory, ask the toolchain which dependencies have a newer version:

```
go list -m -u -json all | jq -s -r '
  .[] | select(.Main | not) | select(.Update)
  | [.Path, .Version, .Update.Version, (if .Indirect then "indirect" else "direct" end), (.Replace.Path // "")]
  | @tsv'
```

`go list -m -u` only reports updates within the same module path, which is exactly the "same major version" rule above.
It skips pre-releases when a newer stable release exists, and it respects `retract` directives.

For each listed dependency:

  - Skip it if it is `indirect` and the user did not ask for indirect dependencies.
  - Skip it if it has a `replace` directive (the last column is non-empty):
    the replacement decides what is built, so bumping the `require` line changes nothing.
    Report it as skipped, with the replacement target, so the user can update the `replace` line by hand if they want.
  - If the current version is a pseudo-version, the update may be a newer pseudo-version or a tagged release.
    Either is fine to apply, but note it in the report.
  - If the current version is `v0.x.y`, note in the report that a minor bump may break the API,
    since v0 modules make no compatibility promise.

Separately, check whether each direct dependency has a newer *major* version, for the report only.
Take the module path without any `/vN` suffix, add `/v<N+1>`, and ask the module proxy:

```
go list -m -json <module-path>/v<N+1>@latest
```

For `gopkg.in` modules the major version is a `.vN` suffix instead (`gopkg.in/yaml.v3` → `gopkg.in/yaml.v4`).
If that succeeds, note "v<N+1> available (import path change, not applied)" in the report.
If it fails, there is no newer major version (or the module is private): say nothing.

If `go list` fails for a module (a private module without `GOPRIVATE` or credentials, a network issue, a broken `go.mod`),
do not guess: leave that module untouched and note it in the report as needing manual review.

## 3. Note the current `go` and `toolchain` lines

Record the `go` directive (and the `toolchain` directive, if any) in `go.mod` before applying anything.
Do not change them yourself.

`go get` raises the `go` directive automatically when an updated dependency requires a newer Go version;
step 5 compares against what you recorded here so that change is called out, not buried in the diff.

## 4. Apply the change

Update every selected dependency in one `go get`, pinned to the exact versions from step 2,
so minimum version selection resolves them together and the report matches what was applied:

```
go get <module>@<new-version> <module>@<new-version> ...
go mod tidy
```

Then:

  - Run `go mod verify` to check the downloaded modules against `go.sum`.
  - Run `go build ./...` and `go vet ./...` to check the module still compiles.

If the build fails, do not rewrite application code to fix it.
Work out which update caused it (the compile error usually names the package),
roll that dependency back to its previous version with `go get <module>@<old-version>` and `go mod tidy`,
rebuild, and report it as held back along with the error.

Do not run `go test ./...` unless the user asks: tests may need services or credentials that are not available.
Suggest it in the report instead.

## 5. Report

Finish with a table per module like:

| Module | Dependency | Old version | New version | Notes |
|----|----|----|----|----|
| ./ | github.com/stretchr/testify | v1.11.1 | v1.12.1 | |
| ./ | github.com/jackc/pgx/v5 | v5.7.2 | v5.7.6 | v6 available (import path change, not applied) |
| ./ | golang.org/x/exp | v0.0.0-20250408133849-7e4ce0ab07d0 | v0.0.0-20251125195548-87e1e737ad39 | pseudo-version; v0, may break API |
| ./ | google.golang.org/grpc | v1.71.0 | v1.71.0 | skipped: replaced by ../third_party/grpc |
| ./ | github.com/redis/go-redis/v9 | v9.7.0 | v9.7.0 | held back: v9.8.0 failed to build (see below) |
| ./tools | github.com/golangci/golangci-lint/v2 | v2.1.6 | v2.1.6 | already latest |

Below the table, call out:

  - Any change to the `go` or `toolchain` directive, and which dependency required it.
  - Any dependency rolled back because the build failed, with the error.
  - Any module that couldn ot be checked, and why.

Then run `git diff` in the affected repo so the changes are visible, and stop.
Do not commit, push, or open a PR unless the user explicitly asks for that next.
