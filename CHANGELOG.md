# Changelog

All notable changes are listed here, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/) and the project uses [Semantic Versioning](https://semver.org/). Entries before 2.1.1 were written from the commit history when this file was added.

## [Unreleased]

## [2.1.1] - 2026-12-01

No change to the library; this release updates the package page on nuget.org.

### Changed
- The README has a Support section with links to GitHub Sponsors and Buy Me a Coffee.

## [2.1.0] - 2026-11-19

### Added
- A `net11.0` build alongside `net10.0`.

## [2.0.2] - 2026-10-26

### Changed
- The loss of the high bit is documented, and the native decrypt buffer is bounded.
- Dead native code was removed, and the `systemTime` seam is internal.
- The packed README shows the icon on nuget.org.

## [2.0.1] - 2026-10-15

### Changed
- The E2e4.Chess family icon with an OpenSeal (clock) badge, and repository links that point at the renamed repositories.
- Stricter analyzers, and decoder tests.

## [2.0.0] - 2026-10-14

### Changed
- **Breaking:** the `OpenSeal` class is renamed `OpenSealCipher`.

## [1.0.3] - 2026-10-13

### Changed
- The release tag sets the version (the project no longer fixes one), and the copyright names the GitHub handle with the E2e4 brand.

## [1.0.2] - 2026-10-13

### Added
- A package icon.

## [1.0.1] - 2026-10-13

First release on nuget.org: the C# implementation of the FICS timeseal/openseal handshake encoder, published from a version tag with Trusted Publishing.
