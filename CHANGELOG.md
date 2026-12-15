# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]


## [2.3.0] - 2026-12-15


### Fixed

- Restore serializing dates as numeric epoch timestamps in `DefaultRestClient`; Jackson 3 changed the `WRITE_DATES_AS_TIMESTAMPS` default to `false`, which broke clients that parse the timestamps as numbers [(#475)](https://github.com/wultra/java-core/issues/475)


## [2.2.0] - 2026-06-30


### Added

- Add `logging-support` module with `StructuredArgumentsConverter` for rendering `kv()` structured arguments in plain-text log patterns [(#453)](https://github.com/wultra/java-core/issues/453)


### Changed

- Migrate to Spring Boot 4.0 (Spring Framework 7, Jackson 3) [(#451)](https://github.com/wultra/java-core/issues/451)

[unreleased]: https://github.com/wultra/java-core/compare/2.3.0...HEAD
[2.3.0]: https://github.com/wultra/java-core/compare/2.2.0...2.3.0
[2.2.0]: https://github.com/wultra/java-core/compare/2.1.0...2.2.0
