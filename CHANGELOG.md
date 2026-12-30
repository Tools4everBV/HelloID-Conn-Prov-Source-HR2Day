# Change Log

All notable changes to this project will be documented in this file. The format is based on [Keep a Changelog](https://keepachangelog.com), and this project adheres to [Semantic Versioning](https://semver.org).

## [2.1.0] - 30-12-2026

### Added
- Support for multiple employers: `WG_Employees` and `WG_Departments` accept a comma-separated list
- When `YearRange` is set, contracts one year in the future are retrieved (extra batch in the `do`/`until` loop)

### Changed
- When `YearRange` is set, the end date of each yearly `arbeidsrelatie` batch is 1 January instead of 1 July

## [2.0.1] - 26-08-2026

### Fixed
- Use correct auth url for departments script

## [2.0.0] - 22-06-2026

### Changed
- The way of connecting to the API has been changed to client_credentials
- Connecting by Username and Password is deleted
- Connector now supports connection via the agent without the DLL files.

### Deprecated
- Usage of DLL files to connect to HR2Day by the agent

### Removed
- bin files for usage by agent

## [1.0.2] - 22-08-2023

This is the first official release of _HelloID-Conn-Prov-Source-HR2Day_.

### Added

### Changed

### Deprecated

### Removed
