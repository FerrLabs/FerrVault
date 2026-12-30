# Changelog

All notable changes to `ferrvault-operator` will be documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/). Releases are cut automatically from conventional commits by [FerrFlow](https://ferrflow.com).

## [7.0.6] - 2026-12-30

### Bug Fixes

- fix(cli): bump zbus to clear RUSTSEC-2026-0740 (#435)

## [7.0.5] - 2026-12-26

### Bug Fixes

- fix(deps): update rust crate zbus-secret-service-keyring-store to v2 (#426)

## [7.0.4] - 2026-12-26

### Bug Fixes

- fix(deps): update rust crate rpassword to v8 (#429)

## [7.0.3] - 2026-12-26

### Bug Fixes

- fix(cli): unbreak Check CLI on rustls 0.23.48 deprecation (#431)

## [7.0.2] - 2026-12-10

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.37.4 (#411)

## [7.0.1] - 2026-11-27

### Bug Fixes

- fix(sonar): treat test files as tests and cut fuzz test complexity (#391)

## [7.0.0] - 2026-11-27

### Breaking Changes

- fix(controller)!: restrict oidc token path and url to operator settings (#390)

## [6.2.0] - 2026-11-27

### Features

- feat(cli): OAuth login with browser PKCE, device flow and token refresh (#386)

## [6.1.11] - 2026-11-27

### Bug Fixes

- fix(deps): update module sigs.k8s.io/controller-runtime to v0.25.3 (#367)

## [6.1.10] - 2026-11-26

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.37.3 (#337)

## [6.1.9] - 2026-11-20

### Bug Fixes

- fix(action): unset empty optional env vars before running the CLI (#374)

## [6.1.8] - 2026-11-20

### Bug Fixes

- fix(action): fetch checksum from the real .sha256 asset name (#373)

## [6.1.7] - 2026-11-19

### Bug Fixes

- fix(action): drop the secrets expression from the token input description (#371)

## [6.1.6] - 2026-11-09

### Bug Fixes

- fix: sonar security and quick wins (#351)

## [6.1.5] - 2026-10-31

### Bug Fixes

- fix(action): pass inputs via env, verify the CLI checksum and fix cli-version docs (#342)

## [6.1.4] - 2026-10-28

### Bug Fixes

- fix(action): mask every line of multi-line secrets and randomize the env delimiter (#336)

## [6.1.3] - 2026-10-26

### Bug Fixes

- fix(deps): bump ctutils, rustls-webpki and webpki-root-certs (#331)

## [6.1.2] - 2026-10-25

### Bug Fixes

- fix(operator): refuse to overwrite a Secret the operator does not manage (#326)

## [6.1.1] - 2026-10-25

### Bug Fixes

- perf(operator): stop caching the content of every Secret in the cluster (#327)

## [6.1.0] - 2026-10-25

### Features

- feat(operator): render a namespaced Role when watchNamespace is set (#325)

## [6.0.1] - 2026-10-20

### Bug Fixes

- fix(deps): update module sigs.k8s.io/controller-runtime to v0.25.2 (#283)

## [6.0.0] - 2026-10-17

### Breaking Changes

- feat(mcp)!: serve @ferrvault/mcp from the FerrVault API (#305)

## [5.3.7] - 2026-10-16

### Bug Fixes

- fix(operator): write target Secret as Data so reconciles stop rewriting it (#303)

## [5.3.6] - 2026-10-11

### Bug Fixes

- fix(operator): probe a new connection on the reconcile that adds its finalizer (#295)

## [5.3.5] - 2026-10-11

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.37.1 (#279)

## [5.3.4] - 2026-10-11

### Bug Fixes

- fix(deps): update module github.com/prometheus/client_golang to v1.25.0 (#290)

## [5.3.3] - 2026-10-07

### Bug Fixes

- fix(operator): keep an existing target and the connection token intact when keys are missing (#287)

## [5.3.2] - 2026-10-03

### Bug Fixes

- fix(operator): make project and organization optional outside cloud mode (#285)

## [5.3.1] - 2026-10-03

### Bug Fixes

- fix(cli): release the CLI on its own cli-v tags and let the action find them (#284)

## [5.3.0] - 2026-09-22

### Features

- feat(operator): alert when reconciles stall, time out, go stale or fail to restart workloads (#273)
- feat(operator): cut stuck reconciles short and retry the rollouts they interrupt (#271)

## [5.2.11] - 2026-09-21

### Bug Fixes

- fix(operator): restart workloads with a patch instead of an update (#270)

## [5.2.10] - 2026-09-17

### Bug Fixes

- fix(deps): update module sigs.k8s.io/controller-runtime to v0.25.1 (#264)

## [5.2.9] - 2026-09-07

### Bug Fixes

- fix(operator): back off exponentially on 429 and fail liveness when the loop stalls (#258)

## [5.2.8] - 2026-09-06

### Bug Fixes

- fix(deps): update module sigs.k8s.io/controller-runtime to v0.25.0 (#251)

## [5.2.7] - 2026-09-06

### Bug Fixes

- fix(controller): un 429 sur la sonde ne marque plus la connexion en echec (#253)

## [5.2.6] - 2026-09-02

### Bug Fixes

- fix(operator): stop reconciling in a hot loop by filtering self-inflicted status updates (#250)

## [5.2.5] - 2026-09-02

### Bug Fixes

- fix(controller): un 429 est un report, pas un echec de synchronisation (#249)

## [5.2.4] - 2026-08-28

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.37.0 (#238)

## [5.2.3] - 2026-08-26

### Bug Fixes

- fix(manager): read workloads uncached so declared rbac suffices (#240)

## [5.2.2] - 2026-08-10

### Bug Fixes

- fix(ci): accorde pull-requests write au job appelant les reusables (#222)

## [5.2.1] - 2026-08-09

### Bug Fixes

- fix(client): sonde /healthz au lieu de /health (#220)

## [5.2.0] - 2026-08-07

### Features

- feat(client): suit le retrait du prefixe v1 de l'api (#209)

## [5.1.0] - 2026-07-29

### Features

- feat(ci): dispatch Renovate when the rebase box is ticked (#177)

## [5.0.6] - 2026-07-25

### Bug Fixes

- fix(deps): update module github.com/prometheus/client_golang to v1.24.1 (#199)

## [5.0.5] - 2026-07-24

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.36.3 (#197)

## [5.0.4] - 2026-07-24

### Bug Fixes

- fix(deps): update module github.com/prometheus/client_golang to v1.24.0 (#191)

## [5.0.3] - 2026-07-24

### Bug Fixes

- fix(deps): update rust crate base64 to 0.23 (#198)

## [5.0.2] - 2026-06-26

### Bug Fixes

- fix(cli): use keyring-core + native platform stores (drop keyring meta-crate) (#165)

## [5.0.1] - 2026-06-16

### Bug Fixes

- fix: correct FerrVault SAT prefix to fvsat_ and drop dead DefaultAudience const (#156)

## [5.0.0] - 2026-06-16

### Breaking Changes

- refactor!: remove legacy ferrflow.io API and ferrflow naming (#154)

## [4.0.1] - 2026-06-16

### Refactoring

- refactor: rename internal ferrflow client package to ferrvault (#152)

## [4.0.0] - 2026-06-16

### Breaking Changes

- refactor!: rename ferrflow-operator packaging to ferrvault-operator (#149)

## [3.0.14] - 2026-06-15

### Bug Fixes

- fix(deps): update rust crate keyring to v4 (#110)

## [3.0.13] - 2026-06-15

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.36.2 (#146)

## [3.0.12] - 2026-06-15

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.36.2 (#143)

## [3.0.11] - 2026-06-13

### Bug Fixes

- fix(deps): update rust crate reqwest to 0.13 (#108)

## [3.0.10] - 2026-06-13

### Bug Fixes

- fix(deps): update module sigs.k8s.io/controller-runtime to v0.24.1 (#87)

## [3.0.9] - 2026-06-13

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.36.1 (#86)

## [3.0.8] - 2026-06-13

### Bug Fixes

- fix(operator): make organization optional for FerrVaultConnection except in ferrflow mode (#139)

## [3.0.7] - 2026-06-12

### Bug Fixes

- fix(operator): inject one shared TokenBroker into all reconcilers so the OIDC cache persists (#141)

## [3.0.6] - 2026-06-12

### Bug Fixes

- fix(operator): point ferrvault-mode connection sample at api.ferrvault.com (#138)

## [3.0.5] - 2026-06-12

### Bug Fixes

- fix(operator): default FerrVaultConnection mode to ferrvault instead of reusing FerrFlow default (#137)

## [3.0.4] - 2026-06-12

### Bug Fixes

- fix(operator): trim whitespace from tokenSecretRef value before sending as Bearer (#136)

## [3.0.3] - 2026-06-08

### Bug Fixes

- fix: correct ghcr namespace, security contact, API repo link, and connection URL (#129)

## [3.0.2] - 2026-06-03

### Bug Fixes

- fix(deps): update rust crate webpki-roots to v1 (#111)

## [3.0.1] - 2026-06-03

## [3.0.0] - 2026-05-27

### Breaking Changes

- refactor!: rename API group ferrvault.io → ferrvault.com (#113)

## [2.0.0] - 2026-05-27

### Breaking Changes

- feat(api)!: add ferrvault.io/v1alpha1 CRDs alongside ferrflow.io (#94)

## [1.1.1] - 2026-05-26

### Bug Fixes

- fix(cli): linux-arm64 cross build via Cross.toml + action filters cli-v* tags (#102)

## [1.1.0] - 2026-05-26

### Features

- feat(cli): introduce ferrvault consumer CLI + GitHub Action (#89)
- feat: wire operator against FerrVault SaaS via mode=ferrvault (#92)

### Bug Fixes

- fix(deps): update kubernetes monorepo to v0.36.0 (#65)
- fix(deps): update module sigs.k8s.io/controller-runtime to v0.23.3 (#62)
- fix(deps): update module github.com/prometheus/client_golang to v1.23.2 (#61)
- fix(deps): update kubernetes monorepo to v0.35.4 (#60)

## [1.0.1] - 2026-04-21

### Bug Fixes

- fix(ci): rebrand GHCR + GitHub URLs from ferrflow-org to ferrlabs (#48)

## [1.0.0] - 2026-04-20

### Breaking Changes

- feat(crd)!: per-key value transforms (prefix, suffix, rename, base64Decode, jsonExpand) (#47)

## [0.10.0] - 2026-04-20

### Features

- feat(operator): finalizers for orderly FerrFlowSecret + FerrFlowConnection deletion (#44)

## [0.9.0] - 2026-04-20

### Features

- feat(operator): watch referenced token Secret + Connection on FerrFlowSecret reconciler (#36) (#43)

## [0.8.0] - 2026-04-19

### Features

- feat(operator): OIDC workload-identity auth via FerrFlow exchange endpoint (#46)

## [0.7.0] - 2026-04-18

### Features

- feat(metrics): custom Prometheus metrics for reconcile loop (#34)

## [0.6.0] - 2026-04-18

### Features

- feat(client): bounded retry with exponential backoff and jitter (#33)

## [0.5.0] - 2026-04-18

### Features

- feat(operator): FerrFlowConnection reconciler with health probe (#31)

## [0.4.0] - 2026-04-18

### Features

- feat(operator): implement rolloutRestart on FerrFlowSecret (#30)

## [0.3.0] - 2026-04-18

### Features

- feat(operator): consume cluster identity and inject X-FerrFlow-Namespace (#29)

## [0.2.4] - 2026-04-18

### Bug Fixes

- fix(ci): skip Publish on rolling major tag and quote chart version (#26)

## [0.2.3] - 2026-04-18

### Bug Fixes

- fix(deps): commit go.sum and revert to go mod download (#24)

## [0.2.2] - 2026-04-17

### Bug Fixes

- fix(docker): run go mod tidy in builder since go.sum is not committed (#13)

## [0.2.1] - 2026-04-17

### Bug Fixes

- fix(ci): enable publish on tag push and add CodeQL security scan (#12)

## [0.2.0] - 2026-04-17

### Features

- feat: add Helm chart + Docker/chart publish workflow (#10)

## [0.1.0] - 2026-04-17

### Features

- feat: MVP reconciler with FerrFlowConnection and FerrFlowSecret CRDs (#4)

## [Unreleased]

Pre-release scaffolding. See [issue #1](https://github.com/FerrFlow-Org/FerrVault-Operator/issues/1) for the roadmap.
