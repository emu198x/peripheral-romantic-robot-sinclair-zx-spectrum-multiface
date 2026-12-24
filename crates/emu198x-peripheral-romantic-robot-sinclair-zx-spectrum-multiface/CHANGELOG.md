# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.3](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface/compare/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface-v0.1.2...emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface-v0.1.3) - 2026-12-24

### Added

- offer the crate under MIT or Apache-2.0

## [0.1.2](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface/compare/emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface-v0.1.1...emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface-v0.1.2) - 2026-12-24

### Fixed

- *(multiface)* follow the traced Multiface circuits

## [0.1.1] - 2026-12-02

### Changed

- Released from its own repository, [emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface](https://github.com/emu198x/peripheral-romantic-robot-sinclair-zx-spectrum-multiface), with its history. Since 0.1.0 only tests and internal refactors changed; behaviour is the same.

## 0.1.0

### Added

- Implements the `Peripheral` trait from `emu198x-bus-sinclair-zx-spectrum`,
  where it moved from the family's glue crate; the crate no longer depends on
  `common-sinclair-zx-spectrum`.
- First release under the `emu198x-peripheral-romantic-robot-sinclair-zx-spectrum-multiface` name. Until now the crate was
  `peripheral-multiface`, versioned with the Emu198x suite and unpublished.
