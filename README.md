<div align="center">

![Han — Write code as lightly as a sea breeze](assets/han-hero-en.svg)

**English** · **[简体中文](README.zh-CN.md)**

[![Latest Release](https://img.shields.io/badge/Release-v2.0.5-00D2C1?style=for-the-badge)](https://github.com/metarefine/han-release/releases/tag/v2.0.5)
[![Terminal-Bench 2.1](https://img.shields.io/badge/Terminal--Bench%202.1-91.01%25%20(81%2F89)-22C55E?style=for-the-badge)](https://www.tbench.ai/news/terminal-bench-2-1)
[![KV Cache](https://img.shields.io/badge/KV--Cache%20Hit-92.27%25-0FB6F1?style=for-the-badge)](#terminal-bench-21-results)
[![Cost](https://img.shields.io/badge/89%20Tasks%20Cost-%2411.17%20Peak%20%7C%20%245.59%20Off-F59E0B?style=for-the-badge)](#terminal-bench-21-results)

**Single-file, zero dependencies — bringing flagship-grade engineering performance to lightweight models.**

</div>

---

**Han** is a **single-file AI coding workbench** built for real-world software engineering — zero runtime dependencies, extract and run. Hand it an error log or a feature spec, and Han drives the full loop: **reproduce the issue → trace root causes across modules → apply targeted code changes → verify with regression tests**. Review diffs line by line in the native desktop workbench, or stay in your terminal or local browser.

Under the hood, Han's local **Short-Range State Kernel (DA)** runs with zero extra model calls, making millisecond decisions on long-horizon context retention, parallel exploration, and reasoning effort — unlocking flagship-grade delivery from lightweight open-weight models at a fraction of the API cost.

---

## Download Han v2.0.5

> No Node.js or Python environment required. Choose the download that matches your platform.

| Platform | Download | Launch |
| --- | --- | --- |
| **Windows x64 Desktop Workbench** | [Download ZIP · 10.4 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.zip) | Extract and double-click `han-gui-v2.0.5.exe` |
| **Windows x64 Desktop Workbench** | [Download EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.exe) | Double-click the EXE to launch the same app without extracting a ZIP |
| **Windows x64 CLI** | [Download EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-v2.0.5.exe) | Run `.\han-v2.0.5.exe chat` in PowerShell |
| **Linux x86_64 CLI** | [Download Binary · 20.2 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-linux-x86_64-v2.0.5) | `chmod +x han-linux-x86_64-v2.0.5 && ./han-linux-x86_64-v2.0.5 chat` |

[Release notes](https://github.com/metarefine/han-release/releases/tag/v2.0.5) · [SHA-256 checksums](https://github.com/metarefine/han-release/releases/download/v2.0.5/SHA256SUMS.txt) · [View all releases](https://github.com/metarefine/han-release/releases)

<details>
<summary><strong>What's new since 1.8.1</strong></summary>

- Redesigned the workbench to make sessions and files easier to navigate.
- Expanded 3D modeling with model previews, animation and web export.
- Improved how Han builds and checks 2D and 3D web pages and interactive scenes.
- Made questions and confirmations easier to handle during multi-step tasks.
- Fixed bugs and improved stability.

</details>

---

## Terminal-Bench 2.1 Results

**Han v1.8.0 × DeepSeek-V4.1-Flash** · Max effort · Full 89-task single-sweep evaluation

![Han v1.8.0 Terminal-Bench 2.1 Pass Rate & Cost-Efficiency Comparison](assets/tb21-benchmark-en.svg)

Across all 89 tasks in [Terminal-Bench 2.1](https://www.tbench.ai/news/terminal-bench-2-1), Han v1.8.0 paired with DeepSeek-V4.1-Flash achieved **81 / 89 (91.01%)** with 0 OOMs, 0 request-cap terminations, and a **92.27% KV-Cache hit rate**.

| Difficulty | Passed / Total | Pass Rate |
| --- | ---: | ---: |
| Easy | 4 / 4 | 100.0% |
| Medium | 51 / 55 | 92.7% |
| Hard | 26 / 30 | 86.7% |
| **Total** | **81 / 89** | **91.01%** |

9 out of 16 task domains passed at 100%; 82 tasks completed cleanly and 7 reached the wall-clock deadline.

### Comparison with Official Leaderboard

- **Accuracy & Ranking**: 91.01% exceeds the official leaderboard's top entry, GPT-6 Astra (high) + Codex at 87.4% (+3.61 pp), ranking #1 across all 22 official records — and outperforming the top open-weight entry, Muse Spark 1.1 + mini-SWE-agent (76.2%), by +14.81 pp.
- **Cost Efficiency**: Total API cost across all 89 tasks is **\$11.17** (peak) / **\$5.59** (off-peak, 50% off), or **\$0.138** / **\$0.069** per solved task — roughly **1/13.8** the cost of GPT-6 Astra + Codex (\$154.7) at peak pricing, and **1/27.7** off-peak.
- **Pareto Optimality**: Compared against all 22 official leaderboard records, Han v1.8.0 sits as the sole Pareto-optimal frontier point, strictly dominating every entry on both accuracy and cost.
- **Hard Tasks**: Solved 26 of 30 Hard tasks (86.7%), including OCaml garbage collector debugging, C path-tracing rendering and scene inversion, PyTorch tensor parallelism, MIPS interpreter implementation, LLM inference batching scheduler, and FEAL differential/linear cryptanalysis.

> Note: Han results reflect self-evaluation of v1.8.0 on all 89 Terminal-Bench 2.1 tasks (k=1, binomial SE ≈ ±3.0%). The [official leaderboard](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench-2-1/latest/leaderboard) reports k=5 averages and single-sweep normalized costs.

---

## Quick Start

1. **Connect a model.** Open **Settings** in the workbench, pick a provider, and add your API key. Han supports DeepSeek, OpenAI, Anthropic, OpenRouter, and local Ollama. CLI users can replace `chat` with `--web` to launch the local web workbench.
2. **Open a project.** Select any local repository. Use **read-only mode** while exploring the codebase, and switch to **workspace-writable mode** when you are ready for Han to make edits.
3. **Describe the goal.** State the symptom, expected behavior, and constraints to preserve:

> Chinese column headers turn into garbled characters when opening exported CSV files in Excel. Reproduce the issue with a sample record containing Chinese text, fix the root cause, add a regression test, and preserve existing column order and date formatting.

Review the clean line-by-line diff and test results in the workbench before merging. Reopen the project anytime to resume previous sessions seamlessly.
