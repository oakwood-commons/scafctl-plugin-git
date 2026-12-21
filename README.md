# scafctl-plugin-git

Git version control operations provider plugin for scafctl. Supports repository cloning, pulling, status inspection, staging, committing, pushing, branch and tag management, log inspection, remote URL parsing, structured diff statistics, and read-only 3-way merge conflict checks.

## Installation

~~~bash
# Install from catalog
scafctl plugins install git

# Or build from source using scafctl actions.yaml
scafctl run action build

# Or download from releases
gh release download --repo oakwood-commons/scafctl-plugin-git
~~~

## Usage

Declare the `git` plugin in `bundle.plugins` and reference the **git** provider in resolvers or workflow actions (see [examples/solution.yaml](examples/solution.yaml) for a complete runnable example):

~~~yaml
bundle:
  plugins:
    - name: git
      kind: provider
      version: ">=0.1.0"

spec:
  resolvers:
    branchInfo:
      resolve:
        with:
          - provider: git
            inputs:
              operation: branch
              path: "."

  workflow:
    actions:
      repo-status:
        provider: git
        inputs:
          operation: status
          path: "."
~~~

Validate and run the bundled example solution:

~~~bash
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
~~~

## Development

Tasks are defined in [actions.yaml](actions.yaml) and executed with `scafctl`:

~~~bash
# Run tests
scafctl run action test

# Run tests with coverage
scafctl run action test-cover

# Check formatting (gofmt -s)
scafctl run action format-check

# Run linter
scafctl run action lint

# Build plugin binary
scafctl run action build

# Run benchmarks
scafctl run action bench

# Clean build and coverage artifacts
scafctl run action clean

# Full local CI pipeline
scafctl run action ci
~~~

## Release

Pushing a signed `vX.Y.Z` tag triggers [.github/workflows/release.yaml](.github/workflows/release.yaml), which invokes the shared `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` workflow using the built-in `GITHUB_TOKEN`: it runs `-race` tests, builds multi-platform GoReleaser archives with keyless Cosign checksum signing, publishes and signs the OCI catalog artifact, and refreshes and verifies the catalog index.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Apache-2.0 -- see [LICENSE](LICENSE) for details.
