# Changelog

All notable changes to `ferrvault-cli` will be documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [1.1.4] - 2026-12-26

### Bug Fixes

- fix(deps): update rust crate zbus-secret-service-keyring-store to v2 (#426)

## [1.1.3] - 2026-12-26

### Bug Fixes

- fix(deps): update rust crate rpassword to v8 (#429)

## [1.1.2] - 2026-12-26

### Bug Fixes

- fix(cli): unbreak Check CLI on rustls 0.23.48 deprecation (#431)

## [1.1.1] - 2026-11-28

### Bug Fixes

- fix(cli): resolve identity endpoints through discovery and fall back to device login (#394)

## [1.1.0] - 2026-11-27

### Features

- feat(cli): OAuth login with browser PKCE, device flow and token refresh (#386)

## [1.0.0] - 2026-10-31

### Breaking Changes

- feat(mcp)!: serve @ferrvault/mcp from the FerrVault API (#305)

## [0.2.0] - 2026-10-03

### Features

- feat(client): suit le retrait du prefixe v1 de l'api (#209)

### Bug Fixes

- fix(cli): release the CLI on its own cli-v tags and let the action find them (#284)
- fix(deps): update rust crate base64 to 0.23 (#198)
- fix(cli): use keyring-core + native platform stores (drop keyring meta-crate) (#165)
- fix(deps): update rust crate keyring to v4 (#110)
- fix(deps): update rust crate reqwest to 0.13 (#108)
- fix(deps): update rust crate sha2 to 0.11 (#109)
- fix(deps): update rust crate webpki-roots to v1 (#111)
