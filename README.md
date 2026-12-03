<p align="center">
  <img src="./assets/logo.png" alt="AMD Ross FPGA Workflow (EP04)" width="128" height="128" />
</p>

<h1 align="center">AMD Ross FPGA Workflow (EP04) — Antigravity Plugin</h1>

<p align="center">
  面向 Google Antigravity 的 AMD Ross FPGA 开发工作流插件：EP04 工程规约 + 49 个 AMD 官方 Skills + 2 个 Vitis AI 子代理
</p>

---

## 快速开始

- 📘 **详细图文步骤与排障手册**：请直接阅读 **[安装说明.md](./安装说明.md)**
- 🧩 **MCP 配置模板**：请参考 **[mcp_config.example.json](./mcp_config.example.json)**

三步极速安装：

```powershell
# 1. 克隆到 Antigravity 全局插件目录（Windows PowerShell）
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.gemini\config\plugins" | Out-Null
git clone https://github.com/lllllgnlla/amd-ross-fpga.git "$env:USERPROFILE\.gemini\config\plugins\amd-ross-fpga"
```

```bash
# macOS / Linux
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/lllllgnlla/amd-ross-fpga.git ~/.gemini/config/plugins/amd-ross-fpga
```

2. 参考 [mcp_config.example.json](./mcp_config.example.json) 将 `amd-vivado` 与 `amd-doc-search` 合并到 `~/.gemini/config/mcp_config.json`，并将路径改为你本机的 `vivado-mcp-server` 与 `vivado.bat` 路径。
3. 刷新或重启 Antigravity，在 **Customizations / Plugins** 中即可看到本插件与全部 49 个 Skills。

---

## 插件内容一览

| 分类 | 数量 / 文件 | 核心覆盖 |
| :--- | :---: | :--- |
| **工作流规则（Rules）** | `rules/AGENTS.md` + `references/vivado_fpga_development_prompt.md` | RTL 命名与三段式状态机规范 + EP04 19 节完整项目级规约（仅对新 FPGA 工程自动启用，保护既有旧工程） |
| **Vivado 核心设计验证** | 6 Skills | `vivado-ip-configurator`、`vivado-rtl-lint`、`vivado-rtl-elaboration-analysis`、`vivado-simulate-rtl`、`vivado-timing-methodology-checks`、`vivado-revision-control` |
| **硬件调试（Hardware Debug）** | 2 Skills | `hw-ila-debug`、`hw-vio-debug` |
| **Vitis HLS 设计与优化** | 21 Skills + `hls-scripts/` | `hls-architect`、`hls-pipeline`、`hls-dataflow`、`hls-burst-inference`、`hls-line-buffer`、`hls-matlab-to-cpp`、`hls-optimize`、`hls-ii-diagnose` 等 |
| **Versal 分段配置 / DFX** | 7 Skills | `segcfg-overview`、`segcfg-design-check`、`segcfg-design-considerations`、`segcfg-dfx`、`segcfg-hw-manager`、`segcfg-aie`、`segcfg-pl-reload` |
| **Vitis AI / AIE** | 13 Skills + 2 Subagents | `vai-aie-kernel-development`、`vai-aie-compiler-oriented-optimizations`、`vai-custom-op*`、`vai-quantization-guide`、`vai-perf-analysis` 等；子代理 `vai-custom-op-worker`、`vai-mixed-precision-worker` |

---

## 致谢与许可声明

- `skills/` 与 `agents/` 中的官方技能与子代理源自 AMD 官方发布的 **AMD Ross Agentic AI Assistant (`2026.9.1`)**（[Xilinx/ross-ai-assistant](https://github.com/Xilinx/ross-ai-assistant)），遵循原仓库 MIT / Apache-2.0 WITH LLVM-exception 许可协议（详见 [LICENSE](./LICENSE)）。
- EP04 工程规范与配置方法参考自公众号 **FPGA GO**《AMD Ross 专栏》EP01–EP04 与 [vivado_fpga_development_prompt.md](https://raw.githubusercontent.com/fpga-go/fpga-go-blog/develop/vivado_fpga_development_prompt.md)。
- 本仓库仅包含插件规范、模板、图标与官方开放技能文件，**不包含** `vivado-mcp-server` 二进制文件、本地知识库镜像或任何个人凭据。
