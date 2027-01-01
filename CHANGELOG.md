# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- chore: update github.com/bborbe/time to v1.27.33

## v0.6.18

- chore: update github.com/bborbe/time to v1.27.32, github.com/onsi/gomega to v1.45.0

## v0.6.17

- chore: update Go to 1.27.5 and github.com/bborbe/time to v1.27.31, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.6.16

- chore: update go module dependencies

## v0.6.15

- chore: update github.com/bborbe/time to v1.27.30

## v0.6.14

- chore: remove orphaned section comments left in `.trivyignore` by the stale-ignore sweep

## v0.6.13

- chore: remove 7 stale vulnerability ignores (withdrawn advisory, module absent from go.mod, or version outside the affected range)
- chore: install Trivy from a pinned release tarball in CI so the job no longer depends on the retired apt-key helper

## v0.6.12

- chore: update Go to 1.27.4 and github.com/bborbe/time to v1.27.28

## v0.6.11

- chore: update github.com/bborbe/time to v1.27.26, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.6.10

- chore: update github.com/bborbe/time to v1.27.25

## v0.6.9

- chore: bump golang.org/x/net to v0.62.0 (CVE-2026-97045)

## v0.6.8

- chore: update Go to 1.27.3 and github.com/bborbe/time to v1.27.17, github.com/onsi/ginkgo/v2 to v2.33.1

## v0.6.7

- chore: update github.com/bborbe/time to v1.27.16

## v0.6.6

- fix: bump `osv-scanner` to v2.6.0 and `golang.org/x/net` to v0.60.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. `x/net` v0.58.0 carries `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.

## v0.6.5

- chore: update Go to 1.27.2 and github.com/bborbe/time to v1.27.15, github.com/onsi/gomega to v1.44.0

## v0.6.4

- chore: update github.com/bborbe/time to v1.27.14, github.com/onsi/gomega to v1.43.0, github.com/prometheus/client_golang to v1.25.0

## v0.6.3

- chore: update Go to 1.27.1

## v0.6.2

- chore: update go module dependencies

## v0.6.1

- chore: update github.com/bborbe/time to v1.27.11

## v0.6.0

- chore: update go module dependencies
- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.5.15

- chore: update go module dependencies

## v0.5.14

- chore: update Go to 1.27.0 and github.com/bborbe/time to v1.27.10, github.com/onsi/ginkgo/v2 to v2.32.1

## v0.5.13

- chore: Run gofmt after golines in the format target so golines' wrapping is normalized before the gofmt lint check
- chore: Bump golangci-lint to v2.13.1 and errcheck to v1.20.0 for Go 1.27 toolchain compatibility

## v0.5.12

- update Go to 1.26.6 and update dependencies (fixes GO-2026-5026, GO-2026-5972, GO-2026-6090, GO-2026-6218)

## v0.5.11

- docs: add a License section to the README

## v0.5.10

- update Go to 1.26.5 and update dependencies

## v0.5.9

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852 — infinite loop on invalid input)

## v0.5.8

- Bump go toolchain to 1.26.5
- Update bborbe/time, collection, math, parse, run, validation deps
- Bump sentry-go to v0.47.0

## v0.5.7

- Bump github.com/bborbe/time to v1.27.4
- Bump github.com/bborbe/math to v1.3.11
- Bump github.com/bborbe/parse to v1.10.15
- Bump github.com/bborbe/validation to v1.4.15

## v0.5.6

- Bump github.com/bborbe/time to v1.27.3
- Bump github.com/bborbe/collection, errors, math, parse, run, validation transitive deps
- Bump github.com/getsentry/sentry-go to v0.46.2

## v0.5.5

- Bump github.com/bborbe/time from v1.27.0 to v1.27.1
- Bump github.com/onsi/ginkgo/v2 from v2.29.0 to v2.32.0
- Bump github.com/onsi/gomega from v1.41.0 to v1.42.1
- Bump golang.org/x/* indirect dependencies

## v0.5.4

- bump go toolchain to 1.26.4
- update bborbe/* deps (time, collection, errors, parse, validation)
- update onsi/ginkgo v2.29.0, gomega v1.41.0
- update golang.org/x/{net,sys,text} for security fixes
- simplify Makefile: drop standalone errcheck/gosec, improve vulncheck with ignore list

## v0.5.3

- bump Go toolchain to 1.26.3

## v0.5.2

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 453 to 43 lines

## v0.5.1

- Add unit tests for `BuildInfoMetrics` covering value set, nil no-op, distinct label series, overwrite, and `-dirty` version support

## v0.5.0

- Add `BuildInfoMetrics` interface for recording build provenance as Prometheus metric
- Add `build_info` GaugeVec with version/commit/timestamp labels
- Add `github.com/bborbe/time` dependency
- Bump `golang.org/x/vuln` to v1.3.0 and other stdlib deps

## v0.4.8

- Bump golangci-lint to v2.11.4
- Bump osv-scanner to v2.3.5
- Bump gosec to v2.25.0
- Update multiple indirect dependencies
- Add new OSV scanner vulnerability ignores

## v0.4.7

- Update numerous indirect dependencies (docker, containerd, opentelemetry, golang.org/x/*)
- Replace k8s.io/kube-openapi replace directive with charmbracelet/x/cellbuf, denis-tingaikin/go-header, opencontainers/runtime-spec
- Remove large exclude block for k8s.io and sigs.k8s.io packages
- Add new indirect deps: clipperhouse/displaywidth, clipperhouse/stringish, clipperhouse/uax29

## v0.4.6

- chore: verified project health — precommit passes with exit code 0, no issues found

## v0.4.5

- chore: verified project health — all tests pass, linting clean, precommit succeeds

## v0.4.4

- upgrade golangci-lint from v1 to v2
- standardize Makefile: add .PHONY declarations, multiline trivy, mocks mkdir
- update .golangci.yml to v2 format
- setup dark-factory config

## v0.4.3

- go mod update

## v0.4.2

- go mod update

## v0.4.1

- Update Go to 1.25.5
- Update golang.org/x/crypto to v0.47.0
- Update dependencies

## v0.4.0

- update go and deps

## v0.3.3
- Add package-level documentation (doc.go) with examples
- Enhance Pusher interface documentation with fluent API pattern explanation
- Update README example to demonstrate proper context propagation pattern

## v0.3.2
- Fix project name in Makefile (corrected from skeleton to metrics)

## v0.3.1
- Rename parameter from 'name' to 'jobName' in NewPusher for better clarity

## v0.3.0

- fix testsmak

## v0.2.0

- Add fluent API to Pusher with Gatherer, Collector, and Client methods
- Add comprehensive godoc comments to all exported types and functions
- Add test suite for Pusher with mock Pushgateway server
- Update README with complete usage examples and fluent API documentation
- Remove default gatherer from NewPusher, requiring explicit configuration

## v0.1.0

- Initial release with Name builder and Pusher
