# HFSS / AEDT 跨版本转换工具 (`aedt-version-converter`)

[English Documentation (README.md)](README.md) | [贡献指南 (CONTRIBUTING.md)](CONTRIBUTING.md)

**无需配置 Python / PyAEDT 等复杂环境，只要电脑上装有对应的仿真软件（AEDT 2019–2025+ 或 HFSS 15），即可通过「导出通用包 → 目标版本重建」完成 HFSS 工程跨版本转换。**

核心特点：
1. **零额外环境依赖（Zero-Config Native Engine）** — 直接调用本机已安装的 `ansysedt.exe` / `hfss.exe` 原生脚本引擎与纯 Python AST 解析，不依赖 `pyaedt` 等第三方包。
2. **自动识别软件与工程版本** — 启动后自动扫描注册表与环境，识别本机已安装的仿真软件版本；选定源文件后自动识别工程版本并推荐匹配导出版本。
3. **跨版本统一中间包（`.zip`）** — 默认导出 **ACIS v21 `.sat`** 几何（同时兼容 **HFSS 15.0** 及 **AEDT 2019–2025+**），并完整携带项目/设计变量、自定义材料、物体属性、常用边界与端口（WavePort/LumpedPort 积分线与面中心坐标）、网格操作及自适应求解设置/扫频。未自动迁移的高级项（如 Optimetrics、后处理报告）明确记录在 `unsupported.json` 与核对清单中。
4. **低版本升至高版本原生无损升级** — 目标版本高于或等于源版本时，直接调用目标 AEDT 原生「打开并另存为」，100% 保留参数化建模历史。
5. **图形界面优先 + CLI 命令行** — 极简中英双语桌面端，打开即用；也可通过 `scripts/build_exe.py` 打包成双击运行的 Windows `.exe`。

---

## 工作流程

```mermaid
flowchart TD
    A["选择源工程 (.aedt / .hfss)"] --> B["自动识别工程版本 & 本机可用仿真软件"]
    B --> C{"同机已装多版本 / 跨电脑?"}
    C -->|"同机一键转换 (且目标 < 源版本)"| D["后台静默：导出通用包 -> 目标版本重建"]
    C -->|"同机升级 (目标 >= 源版本)"| E["原生无损升级 (打开并另存为)"]
    C -->|"跨电脑协作"| F["步骤 1：电脑 A 导出通用包 (.zip, ACIS v21 SAT)"]
    F --> G["发送 .zip 到电脑 B"]
    G --> H["步骤 2：电脑 B 选择目标版本一键重建 (.aedt / .hfss)"]
```

---

## 支持范围

| 能力项 | 原生导出-重建模式（默认，推荐） | 离线严格 AST 模式（高级可选） |
| --- | --- | --- |
| **所需环境** | 只需对应版本 Ansys AEDT / HFSS 15 本体 | 无需安装仿真软件 |
| **支持目标版本** | **HFSS 15.0 (`.hfss`)** 及 **AEDT 2019–2025+ (`.aedt`)** | 同内核 ACIS 2020–2024 互转（遇 Parasolid 自动中止） |
| **3D 几何与材料** | 通用 **ACIS v21 `.sat`** / `.step` + 材料与 `SolveInside` | 同内核原样保留 |
| **变量与参数** | 项目变量 + 设计变量完整保留 | 原样保留 |
| **边界与激励** | `Radiation`、`PerfE`、`PerfH`、`FiniteCond`、`PML`、`Symmetry`、`WavePort`、`LumpedPort`（支持坐标自动定位面与去嵌） | 结构校验后原样保留 |
| **求解设置与网格** | 单频 / 多频自适应 `Setup`、扫频 `Sweep`（LinearStep / LinearCount）、长度/趋肤深度网格 | 依据版本规则清理字段 |
| **高级项（Optimetrics / 报告 / 3D Component）** | 明确写入 `unsupported.json` 与 `rebuild_checklist.txt` 提醒人工复核 | 严格模式遇到未知块时安全中止 |

---

## 安装与启动

```bash
# 直接安装（零第三方运行时依赖）
pip install -e .

# 启动图形界面（推荐）
aedt-convert-gui
# 或：
python -m aedt_converter gui
```

---

## 命令行快速参考（可选）

```bash
# 1. 查看本机自动检测到的仿真软件
aedt-convert detect

# 2. 同机一键转换（自动识别源工程与本地软件，例：2023 R1 -> HFSS 15）
aedt-convert direct-convert project_2023.aedt --target hfss15 -o project_hfss15.hfss

# 3. 跨电脑协作：
#    电脑 A 导出通用包（默认使用 ACIS v21 SAT，一次导出通用各方）
aedt-convert export-bundle project_2023.aedt -o project_bundle.zip
#    电脑 B 从通用包重建（支持 --target 2020.2 / 2023.1 / hfss15）
aedt-convert rebuild project_bundle.zip --target 2020.2 -o project_2020R2.aedt
aedt-convert rebuild project_bundle.zip --target hfss15 -o project_hfss15.hfss

# 4. 检测工程信息 / 对比两个版本结构差异
aedt-convert inspect project_2023.aedt
aedt-convert diff a_2020R2.aedt b_2023R1.aedt
```

> 如需旧版 `pyaedt` 引擎或离线严格模式，仍可通过 `--engine pyaedt` 或 `aedt-convert convert` 调用。

---

## 打包为独立 Windows `.exe`（免 Python 环境分发）

```bash
pip install -e ".[dev]"
python scripts/build_exe.py
```
生成的可执行文件位于 `dist/`：`AEDT-Version-Converter.exe`（图形界面）和 `aedt-convert.exe`（命令行）。

---

## 免责声明

本项目为独立开源工具，与 **ANSYS, Inc.** 无任何隶属、赞助或官方授权关系。
ANSYS、Ansys Electronics Desktop (AEDT) 与 HFSS 均为 ANSYS, Inc. 的注册商标。
跨版本重建完成后，请务必在目标软件中打开查看生成的 `rebuild_checklist.txt` 核对清单，检查边界、端口与设置并重新求解验证。

## 开源协议

[MIT License](LICENSE)
