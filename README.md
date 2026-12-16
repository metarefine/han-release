# Han 2.0.5

**English** · [简体中文](README.zh-CN.md)　|　[Download](#download) · [What's new](#whats-new) · [Quick start](#quick-start)

Han is an AI coding workbench for Windows and Linux. Give it an error log or a feature request, then review the code changes and test results in one place. You can also build 3D models, preview animations and export them for the web.

## Download

Choose one file for your platform. Han runs without a separate Node.js or Python installation.

| Platform | Download | How to start |
| --- | --- | --- |
| Windows x64 desktop | [ZIP · 10.4 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.zip) | Extract the ZIP and open `han-gui-v2.0.5.exe`. |
| Windows x64 desktop | [Standalone EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.exe) | Open the EXE directly. It’s the same app as in the ZIP. |
| Windows x64 terminal | [CLI · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-v2.0.5.exe) | In PowerShell, run `.\han-v2.0.5.exe chat`. |
| Linux x86_64 terminal | [CLI · 20.2 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-linux-x86_64-v2.0.5) | Run `chmod +x han-linux-x86_64-v2.0.5`, then `./han-linux-x86_64-v2.0.5 chat`. |

[Release notes](https://github.com/metarefine/han-release/releases/tag/v2.0.5) · [SHA-256 checksums](https://github.com/metarefine/han-release/releases/download/v2.0.5/SHA256SUMS.txt)

## What's new

Since 1.8.1, Han has added the following improvements.

- Redesigned the workbench to make sessions and files easier to navigate.
- Expanded 3D modeling with model previews, animation and web export.
- Improved how Han builds and checks 2D and 3D web pages and interactive scenes.
- Made questions and confirmations easier to handle during multi-step tasks.
- Fixed bugs and improved stability.

## Quick start

1. **Connect a model.** Open Settings, choose a provider and enter your API key if required. To use the workbench in your browser, replace `chat` with `--web` in the command above and open the local address Han prints.
2. **Open a project.** Select a project folder. Use read-only mode to explore the code. Allow workspace edits when you want Han to make changes.
3. **Describe the goal.** Include the expected result and anything that must stay the same. For example, try this request.

   > Chinese column headers appear garbled when I open an exported CSV in Excel. Reproduce the issue, fix it and add a regression test. Keep the column order and date formatting unchanged.

Review the diff and test results before merging. Reopen the project to continue a previous session.

## Terminal-Bench 2.1 results

These results come from a **Han v1.8.0** self-evaluation with DeepSeek-V4.1-Flash on Max, using one run per task. The evaluation covered all 89 [Terminal-Bench 2.1](https://www.tbench.ai/news/terminal-bench-2-1) tasks.

| Difficulty | Passed / Total | Pass rate |
| --- | ---: | ---: |
| Easy | 4 / 4 | 100.0% |
| Medium | 51 / 55 | 92.7% |
| Hard | 26 / 30 | 86.7% |
| **Total** | **81 / 89** | **91.01%** |

Han completed 82 tasks before the deadline and timed out on 7. No run ended because of memory or request limits. The KV cache hit rate was 92.27%.

| API pricing | All 89 tasks | Per solved task (81) |
| --- | ---: | ---: |
| Peak | \$11.17 | \$0.138 |
| Off-peak | \$5.59 | \$0.069 |

<details>
<summary>How to read the historical comparison</summary>

Han solved every task in 9 of 16 domains. The [leaderboard](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench-2-1/latest/leaderboard) snapshot used for the comparison listed GPT-6 Astra (high) with Codex at 87.4% and Muse Spark 1.1 with mini-SWE-agent at 76.2%. Han’s single-run pass rate was 3.61 and 14.81 percentage points higher, respectively.

The reported GPT-6 Astra and Codex cost was \$154.7 for one sweep. Han’s estimated API cost was about 1/13.8 of that at peak pricing and 1/27.7 off-peak. The leaderboard averaged five runs per task. Han ran each task once, with an estimated binomial standard error of about 3.0 percentage points.

</details>
