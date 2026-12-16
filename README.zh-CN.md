<div align="center">

![Han — 让写代码，像海风一样轻](assets/han-hero.svg)

**[English](README.md)** · **简体中文**

[![Latest Release](https://img.shields.io/badge/Release-v2.0.5-00D2C1?style=for-the-badge)](https://github.com/metarefine/han-release/releases/tag/v2.0.5)
[![Terminal-Bench 2.1](https://img.shields.io/badge/Terminal--Bench%202.1-91.01%25%20(81%2F89)-22C55E?style=for-the-badge)](https://www.tbench.ai/news/terminal-bench-2-1)
[![KV Cache](https://img.shields.io/badge/KV--Cache%20Hit-92.27%25-0FB6F1?style=for-the-badge)](#terminal-bench-21-评测结果)
[![Cost](https://img.shields.io/badge/89%20Tasks%20Cost-%2411.17%20Peak%20%7C%20%245.59%20Off-F59E0B?style=for-the-badge)](#terminal-bench-21-评测结果)

**单文件，零依赖，为轻量模型提供旗舰级工程能力。**

</div>

---

**Han** 是一款面向真实工程任务的**单文件 AI 编程工作台**，零依赖、解压即用。输入一条报错信息或一份需求，Han 会自动完成**问题复现 → 跨模块根因定位 → 代码修改 → 回归测试**的完整闭环。原生桌面工作台支持逐行审阅 Diff，也可在终端或本地浏览器中使用。

引擎内置本地**短程态核（DA）**，不增加额外模型调用，可在毫秒级完成长程任务的上下文保活、并行探索与算力调档，使轻量开源模型具备旗舰级工程交付能力，同时显著降低 API 成本。

---

## 下载 Han v2.0.5

> 无需安装 Node.js 或 Python，按平台选择一个文件即可。

| 平台与形态 | 下载链接 | 启动方式 |
| --- | --- | --- |
| **Windows x64 桌面工作台** | [下载 ZIP · 10.4 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.zip) | 解压后双击 `han-gui-v2.0.5.exe` 即开即用 |
| **Windows x64 桌面工作台** | [下载 EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.exe) | 直接双击运行，与 ZIP 包内的程序相同 |
| **Windows x64 终端 CLI** | [下载 EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-v2.0.5.exe) | 在 PowerShell 中运行 `.\han-v2.0.5.exe chat` |
| **Linux x86_64 终端 CLI** | [下载可执行文件 · 20.2 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-linux-x86_64-v2.0.5) | `chmod +x han-linux-x86_64-v2.0.5 && ./han-linux-x86_64-v2.0.5 chat` |

[查看 2.0.5 发布页](https://github.com/metarefine/han-release/releases/tag/v2.0.5) · [SHA-256 校验值](https://github.com/metarefine/han-release/releases/download/v2.0.5/SHA256SUMS.txt) · [查看全部历史版本（Releases）](https://github.com/metarefine/han-release/releases)

<details>
<summary><strong>相比 1.8.1 的主要更新</strong></summary>

- 工作台界面改版，优化会话管理和文件浏览。
- 增强 3D 建模，支持模型预览、动画制作和网页导出。
- 改进 2D、3D 网页和互动场景的生成与检查。
- 优化多步骤任务中的提问和确认体验。
- 修复多项问题，提升运行稳定性。

</details>

---

## Terminal-Bench 2.1 评测结果

**Han v1.8.0 × DeepSeek-V4.1-Flash** · Max 档 · 全量 89 题单轮实测

![Han v1.8.0 Terminal-Bench 2.1 通过率与成本效率对标](assets/tb21-benchmark.svg)

在 [Terminal-Bench 2.1](https://www.tbench.ai/news/terminal-bench-2-1) 全量 89 项任务中，Han v1.8.0 搭配 DeepSeek-V4.1-Flash 单轮通过 **81 / 89**，通过率 **91.01%**；全程 0 OOM、0 配额截停，KV-Cache 命中率 92.27%。

| 难度分层 | 通过 / 总计 | 通过率 |
| --- | ---: | ---: |
| Easy | 4 / 4 | 100.0% |
| Medium | 51 / 55 | 92.7% |
| Hard | 26 / 30 | 86.7% |
| **全量** | **81 / 89** | **91.01%** |

16 个任务领域中有 9 个全部通过（100%）；82 题正常完成，7 题到达实际耗时上限。

### 与官方榜单对比

- **通过率与排名**：91.01% 高于官方榜 GPT-6 Astra (high) + Codex 的 87.4%（+3.61 个百分点），在全部 22 项官方记录中排名第一；作为开源权重方案，领先原开源第一 Muse Spark 1.1 + mini-SWE-agent（76.2%）14.81 个百分点。
- **成本效率**：全量 89 题总费用为 **\$11.17**（约 ¥74.5，高峰价）/ **\$5.59**（约 ¥37.2，低谷 5 折）；单题通关成本 **\$0.138**（约 ¥0.92）/ **\$0.069**（约 ¥0.46）。总成本约为 GPT-6 Astra + Codex（\$154.7）的 1/13.8，低谷时段约为 1/27.7。
- **帕累托最优**：以官方榜 22 项记录为对照，Han v1.8.0 是唯一 Pareto 前沿点，以更低成本、更高通过率严格支配全部 22 项记录。
- **Hard 任务**：30 道 Hard 任务通过 26 道（86.7%），覆盖 OCaml GC 修复、路径追踪渲染与逆向、张量并行、MIPS 解释器、LLM 推理批处理调度、FEAL 差分/线性密码分析等任务。

> 注：Han 数据为 v1.8.0 在 Terminal-Bench 2.1 全量 89 题上的单轮（k=1）自测结果，二项标准误约 ±3.0%；[官方榜单](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench-2-1/latest/leaderboard)采用每题 5 轮（k=5）均值与单轮折算耗费口径。

---

## 三步上手

1. **接入模型。** 在工作台「设置」中选择服务商并填写 API Key，支持 DeepSeek、OpenAI、Anthropic、OpenRouter 以及本地 Ollama。终端用户将 `chat` 替换为 `--web`，即可启动本地图形工作台。
2. **打开项目。** 选择本地代码仓库即可开始。探索架构时可切换至**只读模式**；需要修改代码时切换至**工作区可写模式**。
3. **描述目标。** 直接说明问题现象、预期结果和需要保留的约束：

> 导出的 CSV 用 Excel 打开后，中文列名变成了乱码。请先用一条含中文的记录复现问题，修复后补上回归测试，保留现有的列顺序和日期格式。

完成后，可在桌面工作台逐行审阅 Diff 与测试报告并合并；再次打开项目时，历史会话可直接续跑。
