# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-11-26

First public release.

### Added
- Calibrate a graph image with four reference points, with optional logarithmic X and/or Y axes.
- Manual point picking, with right-click delete, undo, and a magnifying loupe for precise clicks.
- Auto-extraction for lines/curves, scatter markers, and vertical or horizontal bars, by picking the series colour.
- Area tool to limit auto-extraction to the plot area (skips legends, axes and text).
- Multiple series, CSV copy and CSV download.

### Changed (from the development version)
- Removed a hook that only exists inside the Claude artifact sandbox; CSV download now always uses the standard browser download.

