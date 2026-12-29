# Changelog

All notable changes to HoverMods Vault DLL Injector are documented here. This project follows semantic versioning.

## [1.2.4]

### Fixed

- Rebuilt the minimize, maximize, restore, and close controls with vector icons, keyboard focus indicators, and accessible names.
- Used standard Windows window commands and let the existing window chrome handle dragging and double-clicking the title bar.

## [DLL - 1.3.1]

- Updated RVA adresses


## [1.2.3] - 2026-12-18

### Changed

- Updated the application version badge, assembly and Windows file version metadata, and HTTP user agent to 1.2.3.

## [DLL - 1.3.0]

- Initial reusable DLL → ABlock source synchronization system.
- Native PE metadata, SHA-256, ABlock RVA-table and exact-signature extraction.
- Fail-closed ambiguity handling with autonomous `.patchreq` generation.
- Versioned unified-diff `.patch` format with hashes, path allow-list and preconditions.
- Mandatory patch simulation, transactional backup, rollback and idempotent profile insertion.
- Source validation, optional MSBuild compilation, reports, knowledge base and tests.


## [1.2.2] - 2026-10-16

### Added

- a dedicated **Manifest** button that downloads the latest signed manifest from the repository;
- signature and publisher verification before a downloaded manifest can be saved;
- atomic manifest saving with a 1 MB response limit and a 15-second timeout.

### Fixed

- empty Windows tooltips caused by light tooltip backgrounds combined with the application's light global text style;
- tooltips now remain available for disabled target, DLL, and injection buttons.

## [1.2.1] - 2026-10-07

### Added

- a compact version badge in the title bar;
- a startup check against the latest public GitHub release tag;
- a contextual **GitHub** or glowing **UPDATE** shortcut that opens only fixed repository URLs.

### Changed

- successful injection locks DLL selection and repeated injection for the active PID until it exits or the injector restarts.

## [1.2.0] - 2026-10-07

### Added

- HoverMods Vault branding for the window, taskbar, and executable;
- an optional visual enhancement with a smooth transition;
- atomic bulk manifest generation from the Trusted DLLs directory;
- post-signing verification for every authorized DLL;
- GitHub documentation, usage instructions, and a security policy.

### Changed

- **Select EXE** is locked while the target PID is active;
- signing paths now use `B:\ChatGPT\HoverMods Vault`;
- manifest entries are sorted and deduplicated deterministically;
- source and release archives are now separated and cleaned;
- the optional background is brighter and content panels use balanced translucency;
- the title-bar logo now uses a dedicated 256 x 256 PNG resource for sharp rendering at every Windows scale factor;
- visual resources are limited to the PNG brand mark and the optimized JPEG background.
- after a successful injection, DLL selection and repeated injection are locked to the active target PID until that process exits or the injector is restarted.

## [1.1.0] - 2026-10-06

- replaced local SHA-256 references with an ECDSA-signed manifest;
- embedded the public key and rejected unauthorized DLLs;
- added embeddable native x64/x86 helpers for a single-EXE release;
- added PowerShell building and optional Authenticode support.

## [1.0.0] - 2026-10-06

- introduced the Graphite Control Panel interface;
- added EXE/DLL selection, architecture detection, and `LoadLibraryW` injection.
