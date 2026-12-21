# AGENTS.md

Agent guide for `oakwood-commons/scafctl-plugin-hcl`, a scafctl provider plugin exposing the `hcl` provider for parsing, formatting, validating, generating, and introspecting Terraform/OpenTofu HCL configuration.

## Commands

Repository tasks live in root `actions.yaml`. Run them with `scafctl run action <name>`:

~~~bash
scafctl run action build         # Build dist/scafctl-plugin-hcl (CGO_ENABLED=0)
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

To test `examples/solution.yaml` and the multi-provider example solutions against a locally built binary before publishing:

~~~bash
scafctl run action build
scafctl build plugin --force --name hcl --kind provider --version 99.0.0 --platform "$(go env GOOS)/$(go env GOARCH)=dist/scafctl-plugin-hcl$(go env GOEXE)"
scafctl validate -f examples/solution.yaml
scafctl run solution -f examples/solution.yaml
scafctl test functional -f examples/terraform-module-scaffold/solution.yaml --verbose
scafctl test functional -f examples/terraform-library-introspect/solution.yaml --verbose
~~~

## Package Layout

- `cmd/scafctl-plugin-hcl/main.go`: Plugin entrypoint calling `sdkplugin.Serve(hcl.NewPlugin())`.
- `internal/hcl/provider.go`: `hcl.Plugin` and `hcl.Provider` implementation of `ProviderPlugin`, `FileReader` interface, input/output schemas, and `DescribeWhatIf`.
- `internal/hcl/parser.go`, `internal/hcl/expr.go`, `internal/hcl/ctyhelpers.go`: `parse` operation extracting variables, resources, data sources, modules, outputs, locals, providers, terraform, moved, import, and check blocks.
- `internal/hcl/validate.go`: `validate` operation checking HCL syntax and deprecation diagnostics.
- `internal/hcl/generate.go`, `internal/hcl/generate_json.go`: `generate` operation producing canonical HCL (`.tf`) or Terraform JSON (`.tf.json`) from structured block data.
- `internal/hcl/introspect.go`: `introspect` and `introspect-tree` operations summarizing Terraform modules via `terraform-config-inspect`.
- `internal/hcl/mock.go`, `internal/hcl/*_test.go`: Unit tests, multi-file tests, descriptor example verification, `MockFileReader`, and benchmarks.
- `actions.yaml`: Root scafctl Solution defining local and CI tasks.
- `examples/solution.yaml`: Minimal runnable example solution exercising the `hcl` provider.
- `examples/terraform-module-scaffold/`, `examples/terraform-library-introspect/`: End-to-end module introspection and scaffolding examples with functional tests.
- `.github/workflows/ci.yaml`: Calls `oakwood-commons/.github/.github/workflows/go-ci.yml@v1` (`CI / DCO`, `CI / Lint`, `CI / Test`, `CI / Validate`).
- `.github/workflows/release.yaml`: Calls `oakwood-commons/.github/.github/workflows/plugin-release.yml@v1` using built-in `GITHUB_TOKEN`.
- `.github/workflows/benchmark.yaml`: Pull-request `Benchmark Comparison` workflow.

## Key Invariants

- **Provider contract coherence**: `GetProviders`, `GetProviderDescriptor`, `ExecuteProvider`, `DescribeWhatIf`, `ConfigureProvider`, `ExecuteProviderStream`, `ExtractDependencies`, and `StopProvider` must agree on `ProviderName` (`"hcl"`), operations (`parse`, `format`, `validate`, `generate`, `introspect`, `introspect-tree`), and capabilities (`CapabilityFrom`, `CapabilityTransform`). Every declared capability in `Descriptor.Capabilities` MUST have a matching entry in `Descriptor.OutputSchemas`.
- **Testable filesystem seam and deterministic output**: Access the filesystem through `FileReader` (`WithFileReader` for unit tests) and sort map-derived collections so parse, generate, and introspect outputs remain deterministic.
- **Dry-run and WhatIf safety**: Dry-run mode returns valid placeholder structures without filesystem writes; `DescribeWhatIf` must remain side-effect-free and never expose raw secrets.
- **Formatting, lint, and vulnerability hygiene**: Keep all Go code `gofmt -s` clean, pass `golangci-lint` (`.golangci.yml`), `go mod tidy` with zero diff, and `govulncheck ./...` with zero reachable vulnerabilities.
- **Testing**: Write table-driven tests using `testify`, keep tests `-race`-clean, and maintain 70%+ coverage on new or changed code.

## Commits and PRs

- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Every commit must include both DCO sign-off (`-s`) and a cryptographic signature (`-S`): `git commit -s -S`.
- Keep all code, comments, docs, and examples strictly public open-source content.
- Required pull request checks are `CI / DCO`, `CI / Lint`, `CI / Test`, and `CI / Validate`.
- Follow `REVIEW.md` for code review criteria.
