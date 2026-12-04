# Changelog

All notable changes to this repository are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Tracing and export through `observability-starter`.

### Changed

- **Breaking:** Spring Boot 4.2 and Spring Cloud 2026.0; groupId changed to `io.github.positivinh.virtuoso`.
- Reusable CI workflows.

### Fixed

- Eureka client property names.

### Removed

- Spring Cloud compatibility-verifier configuration, IntelliJ IDEA configuration files.

## [1.1.0] - 2025-08-19

### Changed

- Parent upgraded to 1.1.0.

## [1.0.0] - 2025-04-15

### Added

- Eureka server.
- OCI image and docker-compose configuration.

[Unreleased]: https://github.com/positivinh/virtuoso-service-discovery/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/positivinh/virtuoso-service-discovery/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/positivinh/virtuoso-service-discovery/releases/tag/v1.0.0
