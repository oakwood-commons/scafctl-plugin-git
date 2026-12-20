# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-git`, a scafctl provider plugin exposing the `git` provider for Git version control operations.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-git (CGO_ENABLED=0)
scafctl run action test          # Run unit tests with -race and -shuffle=on
scafctl run action test-cover    # Run tests with atomic coverage into cover/cover.out
scafctl run action format-check  # Fail if any Go file needs gofmt -s
scafctl run action lint          # Run golangci-lint run ./...
scafctl run action lint-fix      # Run golangci-lint run --fix ./...
scafctl run action bench         # Run benchmarks with memory allocation stats
scafctl run action clean         # Remove dist/, cover/, coverage.out
scafctl run action ci            # Full local gate: format-check, lint, test, build
~~~

Validate solution definitions after editing `actions.yaml` or `examples/solution.yaml`:

~~~bash
scafctl validate -f actions.yaml
scafctl validate -f examples/solution.yaml
~~~

To test `examples/solution.yaml` against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name git --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-git$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml --dry-run
~~~

## Package Layout

- `cmd/scafctl-plugin-git/main.go`: Plugin entrypoint calling `sdkplugin.Serve(git.NewPlugin())`.
- `internal/git/provider.go`: `git.Plugin` implementation of `ProviderPlugin`, input/output schemas, `DescribeWhatIf`, dry-run execution, `.netrc` credential handling, and Git operation handlers (`clone`, `pull`, `status`, `add`, `commit`, `push`, `checkout`, `branch`, `log`, `tag`, `remote`).
- `internal/git/diff_merge.go`: `diff` and `merge-check` operations with revision validation, external driver/filter safety checks, and NUL-delimited Git output parsing.
- `internal/git/url.go`: `ParseRemoteURL` for HTTPS, HTTP, SSH, and SCP-like remote URLs with credential redaction.
- `internal/git/proc_unix.go`, `internal/git/proc_windows.go`: Platform-specific subprocess cancellation and process-group cleanup.
- `internal/git/*_test.go`: Unit tests and benchmarks for `git.Plugin`.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `git` provider.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"git"`), supported operations, input schema, and `Capabilities` (`CapabilityAction`, `CapabilityFrom`). Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Subprocess safety and secret redaction**: Validate user-supplied Git revisions against flag and range injection, isolate read-only `diff` and `merge-check` invocations from hooks and external drivers/filters, pass HTTPS credentials via temporary `0600` `.netrc` files cleaned up immediately after use, and redact URL userinfo before returning or logging.
- **Side-effect-free and redacted WhatIf / dry-run**: `DescribeWhatIf` and dry-run mode must perform no repository, network, or filesystem mutations and must never expose raw credentials (`SensitiveFields: ["password"]`).
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
