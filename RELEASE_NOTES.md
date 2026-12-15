# AEDT / HFSS Version Converter v1.0.0

[中文说明](#中文发布说明) | [English](#english-release-notes)

---

## 中文发布说明

**无需配置 Python 或 PyAEDT 环境，下载即用。** 只要电脑上安装有对应版本的 **Ansys AEDT（2019–2025+）** 或 **HFSS 15.0**，即可通过极简「导出通用包 → 目标版本重建」流程实现 HFSS 工程跨版本降级、升级与跨电脑协作。

### 核心亮点
- **开箱即用**：提供独立打包的 `AEDT-Version-Converter.exe`（图形界面），双击即可运行；自动扫描本机已安装的 AEDT 与 HFSS 15 版本，选定源文件后自动识别工程版本与内核。
- **跨电脑通用中间包（`.zip`）**：默认导出 **ACIS v21 `.sat`**（同时兼容 HFSS 15.0 至 AEDT 2025+），并还原项目/设计变量、自定义材料、实体材料属性、常见边界（Radiation / PerfE / PerfH / FiniteCond）、波端口/集总端口（支持积分线与面中心坐标自动定位）、单频/多频自适应 Setup 及 Sweep 扫频；Optimetrics / 3D Component / 后处理报告会明确记录在 `unsupported.json` 与 `rebuild_checklist.txt`。
- **同机一键转换 & 原生无损升级**：本机装有多个版本时可一键转换；当目标版本 >= 源版本时自动采用原生打开另存为，100% 保留参数化特征。
- **锁文件隔离**：自动读取源工程临时副本，即使源工程正在 AEDT 中打开也不会发生 `.lock` 冲突。

### 下载文件说明
- **`AEDT-Version-Converter.exe`**：Windows 独立桌面图形界面（推荐普通用户直接下载双击使用）。
- **`aedt-version-converter-v1.0.0-windows-x64.zip`**：完整绿色免安装压缩包（含图形界面 `.exe`、命令行 `aedt-convert.exe` 与中英文说明文档）。

> **免责声明**：本工具为独立开源项目（MIT License），与 ANSYS, Inc. 无关。重建后的工程请对照 `rebuild_checklist.txt` 核对边界、端口与设置并重新求解验证。

---

## English Release Notes

**Zero Python or PyAEDT configuration required.** Convert Ansys HFSS projects across **HFSS 15.0** and **AEDT 2019–2025+** using only the simulation software already installed on your PC.

### Highlights
- **Standalone Windows GUI (`AEDT-Version-Converter.exe`)**: Double-click to launch; automatically detects locally installed AEDT / HFSS 15 executables and identifies source `.aedt` / `.hfss` project versions.
- **Universal Intermediate Bundle (`.zip`)**: Defaults to **ACIS v21 `.sat`** (compatible from HFSS 15.0 through AEDT 2025+), restoring variables, materials, object attributes, boundaries, ports (WavePort / LumpedPort with XYZ matching), mesh ops, and single/multi-frequency setups & sweeps. Non-migrated items (Optimetrics, 3D Components, post-processing reports) are documented in `unsupported.json` and `rebuild_checklist.txt`.
- **One-Click Same-PC Convert & Native Lossless Upgrade**: Automatically switches to native Open & Save As when Target >= Source.
- **Lock-Safe Export**: Reads a temporary copy so active `.lock` files on currently open projects never block export.

### Downloads
- **`AEDT-Version-Converter.exe`**: Standalone Windows desktop GUI (recommended for most users).
- **`aedt-version-converter-v1.0.0-windows-x64.zip`**: Full portable bundle containing the GUI `.exe`, `aedt-convert.exe` CLI, and bilingual documentation.

> **Disclaimer**: Independent open-source project under the MIT License; not affiliated with ANSYS, Inc. Always verify boundaries, ports, and solver results using `rebuild_checklist.txt`.
