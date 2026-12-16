# Changelog

All notable changes to this project are documented in this file.

## [Unreleased]

Targets version 1.4.0 in `release.yaml`.

### Changed

- **Breaking:** inherit `jovyan` as UID 1001 (GID 100 unchanged) from
  `iga-remote-desktop`. Build on `iga-remote-desktop:latest-dev` during
  development; pin the first `iga-remote-desktop` release with UID 1001
  (planned 1.4.0) before releasing. Run the main and init containers as UID
  1001; workspaces written as UID 1000 must be chowned to 1001.
- Fail the build if the base image does not resolve UID 1001 to `jovyan` with
  GID 100.

## [1.3.0] - 2026-12-02

This release is marked as a candidate in `release.yaml`.

### Added

- Native Ubuntu QGIS LTR installation based on QGIS 3.44
- QGIS Plugin Manager with STAC API Browser and GeoParquet Downloader plugins
- DuckDB and GDAL Parquet/FlatGeobuf support
- Nextcloud integration
- Docker Buildx image builds, Trivy scans, and SPDX SBOM generation
- Container image release validation and image tagging documentation

### Changed

- Migrated the QGIS environment from Conda/Mamba to Ubuntu system packages
- Added `uv` for isolated Python tooling
- Updated CI to publish OCI images with Skopeo
- Updated pull-request and branch image build behavior

## [1.2.0] - 2026-01-26

### Added

- QGIS 3.44.7 pinned in the container image
- `wmctrl` support for desktop window management
- QGIS desktop autostart integration
- Container release metadata in `release.yaml`

### Changed

- Refactored GitHub Actions image build and release workflows
- Updated container image build and release documentation

## [1.1.0] - 2024-10-01

### Changed

- Updated the remote-desktop base image to Python 3.11
- Updated QGIS to 3.38
- Updated the parent image and application version
- Added `wmctrl` to the container

### Fixed

- QGIS desktop integration configuration

## [1.0.0] - 2023-06-05

### Added

- Initial remote-desktop container image with QGIS support
- GitHub Actions build and CI configuration
