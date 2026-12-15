# HFSS / AEDT Version Converter (`aedt-version-converter`)

[中文文档 (README_zh.md)](README_zh.md) | [Contributing](CONTRIBUTING.md)

**Zero complex Python / PyAEDT setup required.** As long as the target Ansys simulation software (AEDT 2019–2025+ and/or HFSS 15) is installed locally, convert HFSS projects across versions via a simple **Export Universal Bundle → Rebuild in Target Software** workflow.

Key highlights:
1. **Zero-Config Native Engine** — Drives your local `ansysedt.exe` / `hfss.exe` scripting engine directly alongside pure-Python AST inspection. No `pyaedt` or third-party runtime dependencies needed.
2. **Auto-Detection** — Automatically discovers installed Ansys AEDT / HFSS 15 executables via Windows Registry & environment variables, detects source project versions, and recommends matching software.
3. **Universal `.zip` Bundle (ACIS v21 default)** — Exports `.sat` (ACIS v21 compatible with **HFSS 15.0** through **AEDT 2025+**) or `.step`, preserving variables, custom materials, object properties, boundaries, ports (WavePort / LumpedPort with XYZ integration lines & face centers), mesh operations, and setups/sweeps. Unsupported advanced items are logged explicitly in `unsupported.json` and `rebuild_checklist.txt`.
4. **Native Lossless Upgrade** — When target >= source, opens and saves directly in the newer AEDT so 100% parametric history is preserved.
5. **Bilingual Desktop GUI + CLI** — Built for minimal learning curve; can also be packaged as standalone Windows `.exe` files via PyInstaller.

---

## Workflow

```mermaid
flowchart TD
    A["Select Source (.aedt / .hfss)"] --> B["Auto-Detect Project Version & Installed Software"]
    B --> C{"Same PC or Cross-Machine?"}
    C -->|"Same PC One-Click (Target < Source)"| D["Silent Export Bundle -> Rebuild in Target"]
    C -->|"Same PC Upgrade (Target >= Source)"| E["Native Open & Save As (100% Lossless)"]
    C -->|"Cross-Machine Handoff"| F["Step 1: Export Universal Bundle (.zip, ACIS v21 SAT)"]
    F --> G["Send .zip to Target PC"]
    G --> H["Step 2: Rebuild into Installed Target (.aedt / .hfss)"]
```

---

## Supported Scope

| Capability | Native Export-Rebuild (Default) | Offline Strict AST (Advanced) |
| --- | --- | --- |
| **Required Setup** | Local Ansys AEDT / HFSS 15 only | No Ansys installation required |
| **Target Versions** | **HFSS 15.0 (`.hfss`)** & **AEDT 2019–2025+ (`.aedt`)** | Same-kernel ACIS 2020–2024 (aborts safely on Parasolid) |
| **Geometry & Materials** | Universal **ACIS v21 `.sat`** / `.step` + material & `SolveInside` mapping | Preserved verbatim when ACIS compatible |
| **Variables** | Project & design variables preserved | Preserved verbatim |
| **Boundaries & Ports** | `Radiation`, `PerfE`, `PerfH`, `FiniteCond`, `PML`, `Symmetry`, `WavePort`, `LumpedPort` | Preserved when schema verified |
| **Setups & Mesh** | Single / Multi-frequency `Setup`, `Sweep` (LinearStep / LinearCount), Length/Skin mesh ops | Rule-transformed |
| **Advanced Items (Optimetrics / Reports / 3D Comp)** | Recorded explicitly in `unsupported.json` & checklist | Blocks conversion in Strict Mode |

---

## Installation & Launch

```bash
# Install (zero third-party runtime dependencies)
pip install -e .

# Launch the Bilingual Desktop GUI (Recommended)
aedt-convert-gui
# or:
python -m aedt_converter gui
```

---

## CLI Quick Reference

```bash
# 1. List auto-detected local Ansys AEDT / HFSS installations
aedt-convert detect

# 2. Same-machine One-Click Convert (auto-detects source & local software)
aedt-convert direct-convert project_2023.aedt --target hfss15 -o project_hfss15.hfss

# 3. Cross-Machine Workflow:
#    Machine A: export universal bundle (ACIS v21 SAT by default)
aedt-convert export-bundle project_2023.aedt -o project_bundle.zip
#    Machine B: rebuild into target version (e.g. 2020.2, 2023.1, or hfss15)
aedt-convert rebuild project_bundle.zip --target 2020.2 -o project_2020R2.aedt
aedt-convert rebuild project_bundle.zip --target hfss15 -o project_hfss15.hfss

# 4. Inspect or structurally diff projects
aedt-convert inspect project_2023.aedt
aedt-convert diff a_2020R2.aedt b_2023R1.aedt
```

---

## Building Standalone Windows `.exe`

```bash
pip install -e ".[dev]"
python scripts/build_exe.py
```
Outputs are written to `dist/` (`AEDT-Version-Converter.exe` and `aedt-convert.exe`).

---

## Disclaimer

This project is an independent open-source utility and is **not affiliated with, endorsed by, or sponsored by ANSYS, Inc.**
ANSYS, Ansys Electronics Desktop (AEDT), and HFSS are registered trademarks of ANSYS, Inc.
Always inspect geometry, materials, boundaries, excitations, and solver setups in your target version using `rebuild_checklist.txt` before trusting simulation results.

## License

[MIT License](LICENSE)
