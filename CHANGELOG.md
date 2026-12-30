# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [2.1.0] - 2026-12-30

### Added
- Support for multiple employers: `WG_Employees` and `WG_Departments` accept a comma-separated list
- When `YearRange` is set, contracts one year in the future are retrieved (extra batch in the `do`/`until` loop)

### Changed
- When `YearRange` is set, the end date of each yearly `arbeidsrelatie` batch is 1 January instead of 1 July
- A failed employer now fails the import instead of being skipped silently

### Fixed
- Persons import no longer fails for an employer with only one contract: the API result is wrapped in an array before `AddRange` and again after filtering and sorting
- Departments authentication works in Windows PowerShell 5.1 (`-Body` instead of `-Form`)
- Errors other than HTTP errors now include the exception message in the thrown error
- Departments error messages mention departments instead of employees

## [2.0.1] - 2026-08-26

### Fixed
- Use correct auth url for departments script

## [2.0.0] - 2026-06-22

### Changed
- The way of connecting to the API has been changed to client_credentials
- Connecting by Username and Password is deleted
- Connector now supports connection via the agent without the DLL files.

### Deprecated
- Usage of DLL files to connect to HR2Day by the agent

### Removed
- bin files for usage by agent

## [1.0.2] - 2023-08-22

This is the first official release of _HelloID-Conn-Prov-Source-HR2Day_.

### Added

### Changed

### Deprecated

### Removed
