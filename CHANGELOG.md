# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-12-15

### Added
- **Zero-Config Native Engine (`native_engine`)**: Direct Export-Rebuild pipeline using locally installed Ansys AEDT (2019–2025+) and legacy HFSS 15.0 without requiring Python/PyAEDT setup.
- **Automatic Software & Project Detection**: Scans Windows Registry, environment variables, and standard install folders while filtering out uninstalled stale paths; auto-detects source `.aedt`/`.hfss` version, kernel, variables, and materials; supports persistent manual software paths.
- **Universal Intermediate Bundle (`.zip`)**: Exports ACIS v21 `.sat` (compatible from HFSS 15.0 through AEDT 2025+) or `.step` alongside JSON project/design variables, custom materials, object material/solve-inside properties, boundaries, excitations (WavePort / LumpedPort with integration lines and live face-center matching), mesh operations, and single/multi-frequency setups & sweeps.
- **Legacy HFSS 15.0 Support**: Dedicated VBScript COM rebuilder (`rebuild-hfss15` / `--target hfss15`) generating `.hfss` projects plus `rebuild_checklist.txt`.
- **Native Lossless Upgrade**: Opens and saves older `.aedt`/`.hfss` projects directly when targeting an equal or newer local AEDT version.
- **Zero-Learning-Curve Bilingual GUI & CLI**: One-Click Convert, Step 1 Export Bundle, Step 2 Rebuild from Bundle (including script-only generation for AEDT or HFSS 15), Inspect & Diff, and Strict Safety Offline AST mode.
- **Standalone Windows Executables**: Lightweight PyInstaller packaging producing `AEDT-Version-Converter.exe` and `aedt-convert.exe`.
