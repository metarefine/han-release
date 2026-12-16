# Han 2.0.5

[English](README.md) · **简体中文**　|　[下载](#下载) · [更新说明](#相比-181-的主要更新) · [三步上手](#三步上手)

Han 是一款适用于 Windows 和 Linux 的 AI 编程工作台。把报错信息或功能需求交给 Han，就能在工作台里查看代码修改和测试结果。你也可以用它制作 3D 模型、预览动画，并将作品导出到网页。

## 下载

按平台选择一个文件即可，无需另行安装 Node.js 或 Python。

| 平台 | 下载 | 启动方式 |
| --- | --- | --- |
| Windows x64 桌面版 | [ZIP 压缩包 · 10.4 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.zip) | 解压后双击 `han-gui-v2.0.5.exe`。 |
| Windows x64 桌面版 | [单文件 EXE · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-gui-v2.0.5.exe) | 下载后直接双击，与压缩包内的程序相同。 |
| Windows x64 终端版 | [命令行程序 · 18.9 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-v2.0.5.exe) | 在 PowerShell 中运行 `.\han-v2.0.5.exe chat`。 |
| Linux x86_64 终端版 | [命令行程序 · 20.2 MiB](https://github.com/metarefine/han-release/releases/download/v2.0.5/han-linux-x86_64-v2.0.5) | 先执行 `chmod +x han-linux-x86_64-v2.0.5`，再运行 `./han-linux-x86_64-v2.0.5 chat`。 |

[查看 2.0.5 发布页](https://github.com/metarefine/han-release/releases/tag/v2.0.5) · [SHA-256 校验值](https://github.com/metarefine/han-release/releases/download/v2.0.5/SHA256SUMS.txt)

## 相比 1.8.1 的主要更新

- 工作台界面改版，优化会话管理和文件浏览。
- 增强 3D 建模，支持模型预览、动画制作和网页导出。
- 改进 2D、3D 网页和互动场景的生成与检查。
- 优化多步骤任务中的提问和确认体验。
- 修复多项问题，提升运行稳定性。

## 三步上手

1. **接入模型。** 打开工作台的「设置」，选择服务商，按需填写 API Key。要使用浏览器版工作台，将上方命令中的 `chat` 换成 `--web`，再打开终端显示的本地地址。
2. **打开项目。** 选择本地项目文件夹。浏览代码时可以使用只读模式，需要 Han 修改代码时切换到工作区可写模式。
3. **描述目标。** 说清楚要解决的问题、期望结果和需要保留的行为。可以试试下面的任务。

   > 导出的 CSV 用 Excel 打开后，中文列名变成了乱码。请先用一条含中文的记录复现问题，修复后补上回归测试，保留原有的列顺序和日期格式。

合并前，可以在工作台逐行检查代码差异和测试结果。重新打开项目后，可以接着上次的会话继续工作。

## Terminal-Bench 2.1 评测结果

以下为 **Han v1.8.0** 搭配 DeepSeek-V4.1-Flash 的历史自测结果。评测使用 Max 档，覆盖 [Terminal-Bench 2.1](https://www.tbench.ai/news/terminal-bench-2-1) 全部 89 项任务，每题运行一次。

| 难度 | 通过 / 总计 | 通过率 |
| --- | ---: | ---: |
| 简单 | 4 / 4 | 100.0% |
| 中等 | 51 / 55 | 92.7% |
| 困难 | 26 / 30 | 86.7% |
| **总计** | **81 / 89** | **91.01%** |

82 题在时限内完成，7 题超时。没有任务因内存不足或请求次数达到上限而中止。KV 缓存命中率为 92.27%。

| API 计价时段 | 89 题总费用 | 每道通过题目的平均费用（81 题） |
| --- | ---: | ---: |
| 高峰 | \$11.17 | \$0.138 |
| 低谷 | \$5.59 | \$0.069 |

<details>
<summary>历史对比与评测口径</summary>

16 个任务领域中，Han 有 9 个领域全部通过。当时的[榜单](https://hub.harborframework.com/orgs/terminal-bench/datasets/terminal-bench-2-1/latest/leaderboard)记录显示，GPT-6 Astra（high）搭配 Codex 的通过率为 87.4%，Muse Spark 1.1 搭配 mini-SWE-agent 的通过率为 76.2%。Han 的单轮通过率分别高出 3.61 和 14.81 个百分点。

GPT-6 Astra 搭配 Codex 的单轮折算费用为 \$154.7。按当时的 API 价格估算，Han 的高峰费用约为其 1/13.8，低谷费用约为其 1/27.7。榜单使用每题 5 轮的平均值，Han 每题运行 1 轮，二项标准误约为 3.0 个百分点。

</details>
