# early-radar 选题雷达 · 2026-12-13

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 103 个，细查前 20 个 · 比上次 = 和 2026-12-12 那次比 · 生成于 2026-12-13 12:58 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 0 个 · Show HN ✅ 21 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 13 个 · 🟡 在降温 4 个 · 🔵 已被发现 0 个 · 💤 不活跃 0 个 · 🔴 先核对 3 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 平均每天 +2045，见 [爆发](#爆发)
- **复盘**：🚀 爆发 74/119 · 🔴 先核对 40/63 · 🟡 在降温 0/7 · 🔵 已被发现 5/8 · 💤 不活跃 0/1 · 🟢 窗口内 18/39（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [sai2fast/zword](https://github.com/sai2fast/zword) — The reverse engineering engine built for AI agents. Decompil…（近 7 天 +2728，比前 7 天快 682.0 倍，在加速）
  - [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) — There can be more than Notion, Miro and Microsoft Office. MR…（近 7 天 +2419，比前 7 天快 11.0 倍，在加速）
  - [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — Fast native Windows 10/11 command runner, smart web distille…（近 7 天 +2065，比前 7 天快 62.6 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 24456），代表：[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 553 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 22049 | 2045 | +3125 | 10.8 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 10935 | 2731 | +1487 | 4 | [528](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 7000 | 1052 | +2248 | 6.7 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 6053 | 2119 | +538 | 2.9 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [larpcity/larp](https://github.com/larpcity/larp) | 16600 | 2056 | +254 | 8.1 | — | larp · larpcity larp | LarpCity main repository. |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 3708 | 1024 | +102 | 3.6 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 6820 | 931 | +418 | 7.3 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 2655 | 915 | +251 | 2.9 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |
| 🆕 [anomalyco/blood](https://github.com/anomalyco/blood) | 1335 | 902 | +712 | 1.5 | — | blood · anomalyco blood · anomaly blood | A safe systems programming language with zero unsafe, typed… |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4493 | 883 | +94 | 5.1 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| 🆕 [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 1690 | 717 | +776 | 2.4 | [32](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 3022 | 750 | +194 | 4 | [1](https://news.ycombinator.com/item?id=50849374) | langcore live2d studio · misakago langcore live2d studio · yang langcore live2d studio | Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Ban… |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7267 | 650 | +96 | 11.2 | [154](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run macOS apps on Windows in their own windows. WSM manages… |
| [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 3030 | 612 | +213 | 4.9 | [756](https://news.ycombinator.com/item?id=50837516) | qwen svg · qwenlm qwen svg · qwen qwen svg |  |
| [anomalyco/tear](https://github.com/anomalyco/tear) | 1705 | 606 | +101 | 2.8 | [2](https://news.ycombinator.com/item?id=50857375) | tear · anomalyco tear · anomaly tear | Deterministic simulation and model-based testing. Verify you… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 94.9 | 🟢 窗口内 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 2731 | +114 | +2728 | +4 | `······▁▆█▄▄▃▂▁` | 6 | — | — |
| 2 | 93.5 | 🟢 窗口内 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | TypeScript | 2638 | +334 | +2419 | +219 | `···▁▁▁▃▂▃▆▁█▅▁` | 11 | [3](https://news.ycombinator.com/item?id=15732269) | — |
| 3 | 91.6 | 🟢 窗口内 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2098 | +71 | +2065 | +33 | `······▁▃▇█▃▂▂▁` | 7 | — | — |
| 4 | 88.8 | 🟢 窗口内 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 2762 | +104 | +1641 | +1121 | `···▂▃▃█▇▆▃▂▃▂▁` | 9 | — | — |
| 5 | 87.3 | 🟢 窗口内 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 1438 | +3 | +1438 | +0 | `·······█▄█▁▁▁·` | 6 | — | — |
| 6 | 87.3 | 🆕 🟢 窗口内 | [rokartur/rscode](https://github.com/rokartur/rscode) | Rust | 2809 | +1030 | +1440 | +1367 | `·▅▄▃▃▂▂▂▁▁▂▂▃█` | 18 | [93](https://news.ycombinator.com/item?id=50872936) | — |
| 7 | 84.4 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 1137 | +118 | +1137 | +0 | `········█▇▅▆▄▂` | 5 | — | — |
| 8 | 83.7 | 🟢 窗口内 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1400 | +41 | +1068 | +332 | `···▂▂▁▄█▄▃▂▃▂▁` | 9 | — | — |
| 9 | 83.5 | 🟢 窗口内 | [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | Python | 1051 | +69 | +1051 | +0 | `·········▄█▅▂▁` | 3 | — | — |
| 10 | 83.5 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1642 | +44 | +1047 | +595 | `····▁·█▆▄▃▂▂▁▁` | 9 | — | — |
| 11 | 82.3 | 🟢 窗口内 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1422 | +66 | +948 | +474 | `···▁▂▄▇█▅▃▅▃▃▁` | 10 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 12 | 79.8 | 🟢 窗口内 | [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | TypeScript | 769 | +30 | +769 | +0 | `·······▃█▄▂▂▂▁` | 5 | — | — |
| 13 | 76.9 | 🟢 窗口内 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2663 | +59 | +608 | +549 | `█▄▃▂▃▂▃▃▄▃▄▇▄▁` | 20 | — | — |
| 14 | 62.9 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2039 | +20 | +536 | +1442 | `▄▄▂▃█▅▄▂▂▂▃▂▂▁` | 15 | — | — |
| 15 | 62.4 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2973 | +6 | +511 | +1419 | `▇▇▇▁▃█▅▆▆▂▁▁▁▁` | 16 | — | — |
| 16 | 59.3 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2799 | +20 | +376 | +536 | `▆▄▂▄▂▄▅█▃▃▂▂▂▁` | 20 | — | — |
| 17 | 57.8 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2424 | +24 | +324 | +744 | `█▅▄▃▅▃▃▄▃▃▂▂▂▁` | 16 | — | — |
| 18 | 41.2 | 🆕 🔴 先核对 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 951 | +310 | +951 | +0 | `···········▇█▁` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 38.7 | 🆕 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 633 | — | +633 | +0 | `···········▂█▂` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 32.5 | 🔴 先核对 | [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) | CMake | 224 | +1 | +224 | +0 | `···········█▁·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 724 | 30 | 37443 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore)、[sai2fast/zword](https://github.com/sai2fast/zword)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `rust` | 305 | 30 | 42969 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[rokartur/rscode](https://github.com/rokartur/rscode)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 263 | 30 | 29804 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)、[sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| `local-first` | 88 | 30 | 11062 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 24456 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `codex` | 25 | 21275 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `ai-agents` | 23 | 18922 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `windows` | 22 | 22636 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `agent-skills` | 15 | 13492 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| `llm` | 14 | 10043 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| `macos` | 12 | 10904 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |
| `tauri` | 12 | 10703 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sol1560/Captae](https://github.com/sol1560/Captae)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |
| `desktop-app` | 12 | 8843 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |
| `cursor` | 11 | 11490 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `self-hosted` | 10 | 6016 | [hyscaler/HyScribe](https://github.com/hyscaler/HyScribe)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[ankurmans/caldrin-search-oss](https://github.com/ankurmans/caldrin-search-oss) |
| `open-source` | 10 | 5643 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |

**语言分布**：Rust 36 · TypeScript 20 · Python 16 · JavaScript 12 · Go 4 · HTML 4 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [sai2fast/zword](https://github.com/sai2fast/zword) · 🟢 窗口内 · 94.9 分

> The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2731 | +2728 | +4 | 340 | 13 | Rust | Apache-2.0 | 12-07（6 天前） | 今天 |

- **近 14 天每天新增**：`······▁▆█▄▄▃▂▁` 0 0 0 0 0 0 4 635 893 407 366 257 154 16
- **势头**：比前 7 天快 682.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://zword.to/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) · 🟢 窗口内 · 93.5 分

> There can be more than Notion, Miro and Microsoft Office. MRNote is a next-gen AI workspace that brings writing, drawing, planning and real Word, Excel, PowerPoint and PDF editing all together. Built on open-source editors, collaborative and ready to use. MRNote grew out of MR Office (5k+ stars on GitHub).

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2638 | +2419 | +219 | 248 | 0 | TypeScript | AGPL-3.0 | 12-02（11 天前） | 今天 |

- **近 14 天每天新增**：`···▁▁▁▃▂▃▆▁█▅▁` 0 0 0 1 1 2 215 108 212 659 37 857 495 51
- **势头**：比前 7 天快 11.0 倍，在加速
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=15732269)）
- **topics**：`ai` `app` `crdt` `docx` `editor` `electron` `knowledge-base` `markdown` `mcp` `miro` `notes` `notion` `notion-alternative` `office-suite` `pptx` `table` `whiteboard` `wiki` `workspace` `xlsx`
- **主页**：<https://mr-note.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟢 窗口内 · 91.6 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2098 | +2065 | +33 | 135 | 42 | Rust | MIT | 12-06（7 天前） | 2 天前 |

- **近 14 天每天新增**：`······▁▃▇█▃▂▂▁` 0 0 0 0 0 0 33 251 694 766 178 85 73 18
- **势头**：比前 7 天快 62.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xikhar/pixelcore](https://github.com/xikhar/pixelcore) · 🟢 窗口内 · 88.8 分

> An Agent Skill for making pixel art games and animations

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2762 | +1641 | +1121 | 216 | 5 | JavaScript | MIT | 12-04（9 天前） | 7 天前 |

- **近 14 天每天新增**：`···▂▃▃█▇▆▃▂▃▂▁` 0 0 0 96 206 169 650 523 435 231 123 183 116 30
- **势头**：比前 7 天快 1.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) · 🟢 窗口内 · 87.3 分

> AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and lights in your scene, and let external AI clients connect.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1438 | +1438 | +0 | 24 | 17 | — | MIT | 12-07（6 天前） | 2 天前 |

- **近 14 天每天新增**：`·······█▄█▁▁▁·` 0 0 0 0 0 0 0 593 231 595 10 6 3 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d-modeling` `ai-3d` `ai-assistant` `automation` `blender` `blender-addon` `blender-extension` `creative-tools` `lighting` `llm` `local-llm` `materials` `mcp` `mcp-server` `model-context-protocol` `procedural-modeling` `scene-generation` `text-to-3d` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. 🆕 [rokartur/rscode](https://github.com/rokartur/rscode) · 🟢 窗口内 · 87.3 分

> Visual Studio Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2809 | +1440 | +1367 | 155 | 59 | Rust | Apache-2.0 | 11-25（18 天前） | 今天 |

- **近 14 天每天新增**：`·▅▄▃▃▂▂▂▁▁▂▂▃█` 0 454 350 207 185 92 79 76 40 42 73 119 245 845
- **势头**：比前 7 天快 1.1 倍，在加速
- **HN**：发过 1 次，最高 93 分（[讨论](https://news.ycombinator.com/item?id=50872936)）
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 84.4 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1137 | +1137 | +0 | 107 | 38 | Rust | MIT | 12-08（5 天前） | 今天 |

- **近 14 天每天新增**：`········█▇▅▆▄▂` 0 0 0 0 0 0 0 0 317 281 166 211 134 28
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) · 🟢 窗口内 · 83.7 分

> Blender MCP, in Rust. 20x faster tool calls.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1400 | +1068 | +332 | 104 | 5 | Rust | Apache-2.0 | 12-03（9 天前） | 2 天前 |

- **近 14 天每天新增**：`···▂▂▁▄█▄▃▂▃▂▁` 0 0 0 52 41 25 214 507 219 110 64 112 45 11
- **势头**：比前 7 天快 3.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `3d-modeling` `ai-agents` `blender` `blender-addon` `claude` `claude-code` `gamedev` `llm` `mcp` `mcp-server` `model-context-protocol` `pyo3` `rendering` `rust`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) · 🟢 窗口内 · 83.5 分

> Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native RGBA layer decomposition — real 3D depth, auto-inpainted occlusions, zero AI morphing. (Antigravity Agent Skill)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1051 | +1051 | +0 | 109 | 0 | Python | MIT | 12-09（3 天前） | 今天 |

- **近 14 天每天新增**：`·········▄█▅▂▁` 0 0 0 0 0 0 0 0 0 180 486 288 80 17
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`2-5d` `agent-skills` `ai-video` `antigravity` `ffmpeg` `image-to-video` `nano-banana` `nano-banana-3` `opencv` `parallax` `rgba`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 83.5 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1642 | +1047 | +595 | 168 | 9 | Python | — | 12-04（9 天前） | 今天 |

- **近 14 天每天新增**：`····▁·█▆▄▃▂▂▁▁` 0 0 0 0 1 0 594 420 239 169 104 52 42 21
- **势头**：比前 7 天快 1.8 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过
- [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 553 | 114 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 400 | 106 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) | [HN](https://news.ycombinator.com/item?id=50838363) |
| 229 | 137 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 198 | 33 | [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818) | [HN](https://news.ycombinator.com/item?id=50807506) |
| 181 | 123 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 176 | 20 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 156 | 52 | [Show HN: Low-Poly Version of Helsinki](https://helsinki.catjam.fi/) | [HN](https://news.ycombinator.com/item?id=50792969) |
| 133 | 102 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 106 | 54 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 106 | 43 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 99 | 50 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 97 | 40 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 93 | 36 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 82 | 22 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 81 | 50 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 69 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 64 | 8 | [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/) | [HN](https://news.ycombinator.com/item?id=50839235) |
| 58 | 39 | [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) | [HN](https://news.ycombinator.com/item?id=50802246) |
| 58 | 38 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |
| 58 | 36 | [Show HN: Minimail – A Gmail client for multiple accounts and AI agents](https://github.com/riseandignite/minimail) | [HN](https://news.ycombinator.com/item?id=50807502) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 65 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 2973★ |
| 120 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 11161★ |
| 205 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1527★ |
| 0 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | 💡 [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 948★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 28372★ |
| 26 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1033★ |
| 15 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2102★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126215★ |
| 21 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9000★ |
| 61 | [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](https://huggingface.co/papers/2612.01618) | WeGen2 is a unified foundation model for multimodal creation that combines an asymmetrical Mixture-of-Transformer with progressive heterogen… | 💡 [WeChatCV/WeGen2](https://github.com/WeChatCV/WeGen2) 527★ |
| 37 | [Code as Pixels: Language Model Programs for Better Image Diffusion](https://huggingface.co/papers/2612.17346) | A training-free framework uses language model programs to edit pixels at an intermediate diffusion step, enabling precise text-to-image gene… | 💡 [Hongyang-Du/code_as_pixels](https://github.com/Hongyang-Du/code_as_pixels) 258★ |
| 82 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 60 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct is a streaming, high-quality, interactive virtual try-on framework that combines multi-task training with event-guided streaming rei… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 392★ |
| 19 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94335★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95440★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33527★ |
| 21 | [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684) | AmphionLive is an open-source full-duplex voice agent that pairs a fast spoken frontend with an asynchronous LLM backend to enable real-time… | 💡 [AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive) 267★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 48885★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11898★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4477★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

_这次没有（新上榜 0 个）。_

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 20 | 6 | [And now we are Rust](https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089) | `release` `rust` | [讨论](https://lobste.rs/s/fo3c2p/now_we_are_rust) |
| 29 | 0 | [Stop the STOP CSAM Act](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) | `law` `privacy` | [讨论](https://lobste.rs/s/uw6jqr/stop_stop_csam_act) |
| 48 | 0 | [JXL Art Gallery – JPEG XL](https://jpegxl.info/art/) | `art` | [讨论](https://lobste.rs/s/sc7ltz/jxl_art_gallery_jpeg_xl) |
| 28 | 4 | [We can do better than realloc](https://belkadan.com/blog/2026/12/realloc/) | `rust` | [讨论](https://lobste.rs/s/6cvngk/we_can_do_better_than_realloc) |
| 30 | 4 | [Miser: an economical Common Lisp](https://www.stylewarning.com/posts/miser/) | `lisp` | [讨论](https://lobste.rs/s/ya5mq2/miser_economical_common_lisp) |
| 47 | 21 | [Skyrocketing hardware costs: What this means for the Wikimedia communities in 2027 and beyond](https://diff.wikimedia.org/2026/12/11/skyrocketing-hardware-costs-what-this-means-for-the-wikimedia-communities-in-2027-and-beyond/) | `hardware` `web` | [讨论](https://lobste.rs/s/z9qzw8/skyrocketing_hardware_costs_what_this) |
| 32 | 0 | [EmacsConf 2026](https://www.emacsconf.org/2026/) | `emacs` `event` | [讨论](https://lobste.rs/s/ocmtxq/emacsconf_2026) |
| 19 | 5 | [An offline computer fed through a webcam data diode](https://dataswamp.org/~solene/2026-12-09-offline-computer-data-diode.html) | `networking` | [讨论](https://lobste.rs/s/3uabp6/offline_computer_fed_through_webcam_data) |
| 133 | 19 | [Hundreds of papers report randomly generated numbers as data](https://blacklight.science/posts/papers-report-rng-data) | `science` | [讨论](https://lobste.rs/s/jcvm3y/hundreds_papers_report_randomly) |
| 140 | 19 | [jank is being renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) | `c++` `clojure` `compilers` `lisp` `plt` | [讨论](https://lobste.rs/s/dghvwf/jank_is_being_renamed_clojurenative) |
| 14 | 1 | [Advent of NT 4](https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html) | `programming` | [讨论](https://lobste.rs/s/rqretg/advent_nt_4) |
| 13 | 3 | [Common Lisp data structures](https://scotto.me/blog/2026-12-12-common-lisp-data-structures-v2/) | `lisp` | [讨论](https://lobste.rs/s/3pawso/common_lisp_data_structures) |
| 13 | 1 | [How I compute: an opinionated nerd post for computer nerds](https://carette.xyz/posts/how_do_i_compute/) | `culture` `linux` | [讨论](https://lobste.rs/s/gfldx6/how_i_compute_opinionated_nerd_post_for) |
| 3 | 0 | [MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and mor…](https://www.openwall.com/lists/oss-security/2026/12/12/5) | `networking` `security` | [讨论](https://lobste.rs/s/jcu79h/mediatek_mt_wifi_ap_driver_wpa2_wpa3) |
| 119 | 48 | [Zellij: Our position on Rex and Superlogical](https://zellij.dev/news/rex-closed-source) | `culture` | [讨论](https://lobste.rs/s/bmza6p/zellij_our_position_on_rex_superlogical) |
| 9 | 2 | [There are two kinds of theorems](https://blog.plover.com/math/two-kinds-of-theorems.html) | `math` | [讨论](https://lobste.rs/s/lzmmd7/there_are_two_kinds_theorems) |
| 16 | 0 | [Reminder: London meetup tomorrow at 1pm](https://lobste.rs/s/yopuze) | `event` | [讨论](https://lobste.rs/s/yopuze/reminder_london_meetup_tomorrow_at_1pm) |
| 5 | 0 | [microecta: A lightweight library for enumerative program synthesis](https://www.linkedin.com/posts/tritlo_haskell-programsynthesis-functionalprogramming-share-7470176258899841025-FBz1/) | `haskell` `plt` | [讨论](https://lobste.rs/s/kyod9r/microecta_lightweight_library_for) |
| 4 | 0 | [SAEnguine: Wifi Auth Bypass (and more) on Mediatek Routers](https://subjective.work/blog/saenguine/en.html) | `networking` `security` | [讨论](https://lobste.rs/s/enevyf/saenguine_wifi_auth_bypass_more_on) |
| 42 | 0 | [L4 In Small Pieces](https://tk.inc/blog/l4-in-small-pieces/) | `osdev` | [讨论](https://lobste.rs/s/nfy9ny/l4_small_pieces) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 96 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 119 | 74 | 62% | 0 天 |
| 🔴 先核对 | 63 | 40 | 63% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 8 | 5 | 62% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 39 | 18 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Codelab781/windows-clipboard-sync-manager](https://github.com/Codelab781/windows-clipboard-sync-manager) | 2026-11-29 | 🚀 爆发 | 1725 | 0 | 0 | 仓库没了 |
| [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | 2026-11-29 | 🚀 爆发 | 1800 | 0 | 0 | 仓库没了 |
| [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) | 2026-11-29 | 🚀 爆发 | 1620 | 0 | 0 | 仓库没了 |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 2026-11-29 | 🚀 爆发 | 2841 | 5420 | 0 | 没起来 |
| [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | 2026-11-29 | 🔴 先核对 | 742 | 2973 | 0 | ✅ 起来了 |
| [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | 2026-11-29 | 🔴 先核对 | 729 | 1129 | 0 | 没起来 |
| [quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor) | 2026-11-29 | 🚀 爆发 | 1773 | 0 | 0 | 仓库没了 |
| [sol1560/Captae](https://github.com/sol1560/Captae) | 2026-11-29 | 🔴 先核对 | 834 | 2424 | 0 | ✅ 起来了 |

---

## 怎么读这份选题单

```text
分 = log(1 + 近 7 天新增) × 加速 × 没被写过 × 活着 × 可信 × 10

加速      近 7 天比前 7 天多 → ×1.2
没被写过  HN 最高分 ≥ 100 → ×0.5
活着      两周没提交 → ×0.5
可信      每个疑点 → ×0.5
```

| 判断 | 意思 |
| --- | --- |
| 🟢 窗口内 | 还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。 |
| 🟡 在降温 | 增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。 |
| 🔵 已被发现 | HN 上已经火过，懂行的人都看到了。要写，得有比「介绍一下」更深的角度。 |
| 💤 不活跃 | 两周没有提交，可能是一次性项目。写之前确认作者还在维护。 |
| 🔴 先核对 | 有疑点：看看 issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。 |

🆕 = 今天第一次出现在选题单里 · ✅ = 已经写过（`--known`）· 比上次 = 和上一次运行比多了多少 star

**接下来人做的事**：挑 1–2 个 → 在容器里装一下、跑一下、截图 → 用第一人称写你试出来的东西。自动化找和收，不自动化写和发。

每一节怎么读见 [awesome-early-radar](https://github.com/craftsail/awesome-early-radar)。分数只用来排序，不代表项目好或不好。
