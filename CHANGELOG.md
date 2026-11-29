# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.6.0](https://github.com/edward-shen/MMM-pages/compare/v1.5.2...v1.6.0) (2026-11-29)

### Added

* **config:** add module config schema ([031ac32](https://github.com/edward-shen/MMM-pages/commit/031ac32ea6974000b3a91b914345179e1ca40e84))

### Chores

* convert changelog config to mjs ([61aca24](https://github.com/edward-shen/MMM-pages/commit/61aca24564697c0bb2745674c9a0cae98087dc38))
* simplify eslint config and apply new rules ([e6c991c](https://github.com/edward-shen/MMM-pages/commit/e6c991c0e89f336adf78e8b1153985c0eb4ce5f2))
* update devDependencies ([fe3a356](https://github.com/edward-shen/MMM-pages/commit/fe3a356bf159b1c61ff10a5adc66c6bd0f5eaed0))

## [1.5.2](https://github.com/edward-shen/MMM-pages/compare/v1.5.1...v1.5.2) (2026-10-03)

### Fixed

* stop rotation on pages without timing ([786329a](https://github.com/edward-shen/MMM-pages/commit/786329a0760a0c200c9f3303b069727f2f730890))

### Chores

* update devDependencies ([a24a2e2](https://github.com/edward-shen/MMM-pages/commit/a24a2e24ae7599c45c390ee8ebf04463b6ae0f9a))

### Code Refactoring

* use clearTimeout for delay timer ([25daa11](https://github.com/edward-shen/MMM-pages/commit/25daa11c83a50c4bdd54862d9bb2fa80019d516c))

## [1.5.1](https://github.com/edward-shen/MMM-pages/compare/v1.5.0...v1.5.1) (2026-08-12)

### Fixed

* validate hidden page before state change ([1891426](https://github.com/edward-shen/MMM-pages/commit/189142620e827d267f49dc580cdd1b3397f748ef))

### Documentation

* update "Developer commands" section ([a4e9fbb](https://github.com/edward-shen/MMM-pages/commit/a4e9fbb459efba4c2d5d974ddce78b7eabb54ac4))
* update "Project status" section ([54e5a7c](https://github.com/edward-shen/MMM-pages/commit/54e5a7c15a381082c36623d928ca42917555a4ff))

### Chores

* add allowScripts config for simple-git-hooks ([60dcb2f](https://github.com/edward-shen/MMM-pages/commit/60dcb2fbb12376902f882d77804156355ae6b206))
* update devDependencies ([b3dedf3](https://github.com/edward-shen/MMM-pages/commit/b3dedf3ccfab2a197268a85775101bc1c9435111))
* update Node.js setup action to v7 ([5a979c6](https://github.com/edward-shen/MMM-pages/commit/5a979c685eb2ae640c4544bbe50ebe45eb0ac66d))
## [1.5.0](https://github.com/edward-shen/MMM-pages/compare/v1.4.1...v1.5.0) (2026-07-19)

### Added

* validate config and reject invalid PAGE_SELECT payloads ([6053714](https://github.com/edward-shen/MMM-pages/commit/6053714d8e591bc355063b95566d6c0b03cdbaed))

### Fixed

* update PAGE_SELECT notification to use configured homePage ([807d033](https://github.com/edward-shen/MMM-pages/commit/807d033d0fb06ba26a375612b2c30199411da1ba))

### Chores

* update devDependencies ([00911e3](https://github.com/edward-shen/MMM-pages/commit/00911e33747e83cd43da4ac73193537aa256fd48))
## [1.4.1](https://github.com/edward-shen/MMM-pages/compare/v1.4.0...v1.4.1) (2026-07-02)


### Fixed

* prevent unintended 0ms rotation and clarify timings behavior ([221d645](https://github.com/edward-shen/MMM-pages/commit/221d645a6db271222a70a8bd835dbb058e55719c))


### Chores

* simplify prepare script ([146af72](https://github.com/edward-shen/MMM-pages/commit/146af729586778a1c25b06e141dd4e520d59fe7d))
* update actions/checkout to v7 ([95ab8fc](https://github.com/edward-shen/MMM-pages/commit/95ab8fc4bda5d1d573e6d37721407c432caa7c15))
* update devDependencies ([dd29e18](https://github.com/edward-shen/MMM-pages/commit/dd29e180abaf3552b5f1f2c4f3f64882ac115fd3))

## [1.4.0](https://github.com/edward-shen/MMM-pages/compare/v1.3.2...v1.4.0) (2026-02-23)


### Added

* add REGISTER_API for MMM-Remote-Control integration ([9413919](https://github.com/edward-shen/MMM-pages/commit/9413919d7b333aee42b5646e2111fdff291a7c5e))


### Chores

* update devDependencies ([d26ecb3](https://github.com/edward-shen/MMM-pages/commit/d26ecb3b79167bd12ef6a4037cbcf2f7b2142d1b))

## [1.3.2](https://github.com/edward-shen/MMM-pages/compare/v1.3.1...v1.3.2) (2026-02-01)


### Fixed

* respect hiddenOnStartup flag for modules on pages ([1a416dc](https://github.com/edward-shen/MMM-pages/commit/1a416dcd829eee2e91abde8241a7e65f0b3df473)), closes [#71](https://github.com/edward-shen/MMM-pages/issues/71)


### Chores

* add demo scripts and change package type from module to commonjs ([1592dc7](https://github.com/edward-shen/MMM-pages/commit/1592dc72e8e9f72688c0b4ef001d3cc1f550a634))
* add git hooks and lint-staged for pre-commit linting ([fe71823](https://github.com/edward-shen/MMM-pages/commit/fe71823c0a7ab260f76b97ceab84fa7bc65419ed))
* add JSDoc validation with eslint-plugin-jsdoc ([4b9033c](https://github.com/edward-shen/MMM-pages/commit/4b9033c7f3d0f6a5fd695e62fb1c5b1217ff76b0))
* add step to run unit tests in automated tests workflow ([4701684](https://github.com/edward-shen/MMM-pages/commit/4701684d42adafff43b8711a7c2ec7616ac84cf8))


### Code Refactoring

* improve error message clarity in updatePages() ([feba3ee](https://github.com/edward-shen/MMM-pages/commit/feba3eeacaad87c80bdf68da3d9535319632a7e1))


### Tests

* add comprehensive unit tests (67 tests) ([c7f1327](https://github.com/edward-shen/MMM-pages/commit/c7f1327545c4eaea9f633808c8d71f1364cf6598))
* add unit tests for animation and timer functionality in MMM-pages ([8461816](https://github.com/edward-shen/MMM-pages/commit/8461816af7d4e55844e3cc787067647ca697dceb))

## [1.3.1](https://github.com/edward-shen/MMM-pages/compare/v1.3.0...v1.3.1) (2026-01-31)


### Chores

* adapt stylistic plugin config to new pattern ([a4f7459](https://github.com/edward-shen/MMM-pages/commit/a4f74590239a7984351f2297ad94da04ea65a3c8))
* add changelog config and release script ([400100e](https://github.com/edward-shen/MMM-pages/commit/400100e761074473fa21304737869692adb615be))
* change CI environment to use ubuntu-slim ([f436afb](https://github.com/edward-shen/MMM-pages/commit/f436afbe46fd2887c52ad2e3631a00caf6748ecf))
* update actions/checkout to v6 in automated tests workflow ([d90e45f](https://github.com/edward-shen/MMM-pages/commit/d90e45ff95397d29267c05f8cdb26b4daf361b27))
* update devDependencies ([2b01a78](https://github.com/edward-shen/MMM-pages/commit/2b01a7818aad8c0b78dd3d87502a24139c34efec))

## [1.3.0](https://github.com/edward-shen/MMM-pages/compare/v1.2.1...v1.3.0) - 2025-11-11

### Added

- feat: add rotationHomePageHidden config for separate hidden page timeout - this solves issue [#67](https://github.com/edward-shen/MMM-pages/issues/67)

### Changed

- chore: remove deprecated 'excludes' config option (6 years after deprecation)
- chore: remove deprecated 'rotationFirstPage' config option (5 years after deprecation)
- refactor: introduce `clearTimers()` method to simplify timer management
- refactor: remove redundant 'const self = this' variables
- chore: update actions/setup-node to version 6 in automated tests workflow
- chore: update devDependencies

## [1.2.1](https://github.com/edward-shen/MMM-pages/compare/v1.2.0...v1.2.1) - 2025-09-01

### Added

- chore: add dependabot configuration for GitHub Actions and npm updates

### Changed

- chore: update actions/checkout to version 5 in automated tests workflow
- chore: update devDependencies

## [1.2.0](https://github.com/edward-shen/MMM-pages/compare/v1.1.2...v1.2.0) - 2025-07-26

### Added

- feat: implement automatic timeout for hidden pages (request [#90](https://github.com/edward-shen/MMM-pages/issues/90))

### Changed

- chore: update devDependencies
- refactor: simplify rotation control logic in `setRotation` method

### Fixed

- fix: correct rotation state check in `setRotation` method
- fix: use config value for rotation delay

## [1.1.2](https://github.com/edward-shen/MMM-pages/compare/v1.1.1...v1.1.2) - 2025-06-11 - Maintenance Release

### Changed

- chore: add "type": "module" to `package.json`
- chore: simplify ESLint config
- chore: switch to YAML issue templates
- chore: update devDependencies
- refactor: get rid of negated-conditions and add `no-negated-condition` rule to ESLint config

## [1.1.1](https://github.com/edward-shen/MMM-pages/compare/v1.1.0...v1.1.1) - 2025-03-26 - Maintenance Release

### Changed

- chore: review ESLint config and add markdown linting
- chore: update devDependencies
- chore: use `node --run` instead of `npm run` to run scripts

## [1.1.0](https://github.com/edward-shen/MMM-pages/compare/v1.0.1...v1.1.0) - 2025-03-25 - Feature Release

### Added

- feat: Add individual rotation time for each page (#88)
- docs: Add example configuration files in directory `example_configs`

## [1.0.1](https://github.com/edward-shen/MMM-pages/compare/v1.0.0...v1.0.1) - 2025-03-23 - Maintenance Release

### Changed

- chore: Run tests always with lts version of node
- chore: Switch license file to Markdown for better readability
- chore: Update devDependencies
- chore: Review ESLint configuration
- chore: Simplify ESLint calls in package.json
- chore: Remove unused CSS file

## [1.0.0](https://github.com/edward-shen/MMM-pages/releases/tag/v1.0.0) - 2024-12-16

Since there was no CHANGELOG.md before version 1.0.0, changes are only documented from this version on.
