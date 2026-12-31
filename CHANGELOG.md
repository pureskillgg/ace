# Change Log

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## 3.1.3

### Changed

- Test on Node.js 26 as well as 22 and 24, and use it to build and publish.

## 3.1.2

### Changed

- CI runs on pushes and PRs to master and `ver/**` only. Rename the workflows as they show on the Actions tab (CI, Format, Cut version, Publish) with readable run titles; one version cut at a time, with a required version input; the version tag is pushed only together with its branch (`git push --atomic`); format skips fork and Dependabot PRs.
- Pin workflow runners to `ubuntu-24.04`.
- Harden the deploy workflows.
- Update GitHub Actions to Node.js 24 runtimes.

## 3.1.1

### Fixed

- `ssmString` decryption of SecureString parameters.

## 3.1.0

### Changed

- Bump internal `@pureskillgg/*` dependencies to their current majors.
- Modernize the development toolchain (ESLint 9 flat config).

## 3.0.1

- Version bump; no code changes.

## 3.0.0

### Changed

- (**Breaking**) Require Node.js 22+.
- Upgrade the development toolchain to Node.js 22.

## 2.0.1 / 2026-06-08

- Version bump; no code changes.

## 2.0.0 / 2026-06-08

### Changed

- Migrate `@meltwater/*` dependencies to their `@pureskillgg/*` re-publications.

### Removed

- Drop support for Node.js v12.

## 1.6.0 / 2022-02-25

### Changed

- Update all dependencies.

## 1.5.1 / 2021-12-21

### Fixed

- CI steps.

## 1.5.0 / 2021-12-20

### Changed

- Release under the MIT license.

## 1.4.0 / 2021-10-09

### Added

- `ssmNonNegativeInt` and `localNonNegativeInt`.

## 1.3.1 / 2021-08-30

### Changed

- Update dependencies.

## 1.3.0 / 2021-07-30

### Added

- New factory `secretsManagerJson`.

## 1.2.1 / 2021-05-08

### Fixed

- Incorrect provider for `envString`.

## 1.2.0 / 2021-05-08

### Added

- New provider `EnvProvider` and factory `envString`.

### Fixed

- Handle missing parameter or secret errors.
- Validate after parsing.

## 1.1.0 / 2021-05-05

### Changed

- Fallback to key if alias is missing.

## 1.0.0 / 2021-05-05

- Initial release.
