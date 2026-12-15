# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html) where applicable.

## [1.2.5] - 2026-12-15

### Added
- Bundled Hungarian locale (`lang/hun.yml`).
- Descriptive comments for the general, database, and Redis options in generated `config.yml` files.

### Changed
- Bumped the localization file version to 2.

### Fixed
- Corrected the plugin name in the English help title from **OpenHeads** to **YggraHeads**.

## [1.2.4] - 2026-12-15

### Changed
- Updated yggraLib to 0.1.4.

### Removed
- Removed an unused Slf4j annotation from the player event listener.

## [1.2.3] - 2026-12-10

### Changed
- Updated yggraLib to 0.1.3.
- Updated the GitHub Actions workflow to publish stable releases instead of pre-releases.

## [1.2.2] - 2026-12-09

### Changed
- Updated yggraLib to 0.1.2.
- Updated the plugin website URL to <https://tavstal.eu/>.

### Removed
- Removed the explicit SnakeYAML dependency; YAML handling is now provided via yggraLib/Spigot.

### Fixed
- Fixed the plugin version in `plugin.yml`, which still reported 1.2.0 instead of the current version.

## [1.2.1] - 2026-11-26

### Changed
- Migrated GUI handling to the yggraLib `IGuiService` interface.
- Reworked GUI page indicators to use action-based button lookup and the `gui.common.current-page` language key (renamed from `gui.common.page`).
- Reloading the plugin now performs a full disable/enable cycle (with a lifecycle shortcut on Paper/Folia) so configuration, localizations, commands, and GUI registrations are reloaded cleanly.
- Update checks now query the GitHub releases API for the latest release.
- Shaded yggraLib is now relocated inside the plugin JAR to avoid conflicts with other plugins.
- Updated the Shadow plugin to 9.3.1.
- Updated documented server compatibility to PaperMC and other Spigot/Paper-compatible servers on 1.8.8 – 26.x.

## [1.2.0] - 2026-11-17

### Added
- Optional Vault economy integration for purchasable heads/categories (configurable).
- Configurable storage backends: SQLite, MySQL/MariaDB, and PostgreSQL.
- Optional Redis cache support (with in-memory cache fallback).

### Changed
- Renamed the project/plugin from **OpenHeads** to **YggraHeads**.
- Migrated core functionality to **yggraLib** (plugin bootstrap, services, localization, database abstractions, caching, GUI framework integration).
- Refactored GUI implementation to use the yggraLib/triumph-gui-based menu system.
- Restructured configuration and category/head data handling with typed models.
- Updated build configuration for Spigot API/yggraLib-based workflow.

## [1.1.1] - 2025-10-29

### Added
- Plugin usage metrics/analytics support.

### Changed
- Improved command handling and help message formatting/functionality.
- Refactored player data management and configuration handling.
- Made GUI icon materials configurable.
- Updated dependencies/libraries (including MineCoreLib and sign GUI library updates during the 1.1.x line).
- Improved update status checking/logging.
- Refactored logging for consistency.

### Removed
- Removed ProtocolLib dependency.

### Fixed
- Fixed help navigation commands to use the correct help command.

## [1.0.0] - 2025-7-18

### Added
- Initial release of the heads menu plugin with GUI support for browsing and obtaining decorative/custom heads.

[1.2.5]: https://github.com/TavstalDev/yggraHeads/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/TavstalDev/yggraHeads/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/TavstalDev/yggraHeads/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/TavstalDev/yggraHeads/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/TavstalDev/yggraHeads/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/TavstalDev/yggraHeads/compare/v1.1.1...v1.2.0
[1.1.1]: https://github.com/TavstalDev/yggraHeads/compare/v1.0.0...v1.1.1
[1.0.0]: https://github.com/TavstalDev/yggraHeads/releases/tag/v1.0.0
