# early-radar 选题雷达 · 2026-12-14

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 106 个，细查前 20 个 · 比上次 = 和 2026-12-13 那次比 · 生成于 2026-12-14 13:36 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 22 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 10 个 · 🟡 在降温 8 个 · 🔵 已被发现 0 个 · 💤 不活跃 0 个 · 🔴 先核对 2 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) 平均每天 +2146，见 [爆发](#爆发)
- **复盘**：🚀 爆发 74/119 · 🔴 先核对 41/64 · 🟡 在降温 0/7 · 🔵 已被发现 5/8 · 💤 不活跃 0/1 · 🟢 窗口内 18/40（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) — There can be more than Notion, Miro and Microsoft Office. MR…（近 7 天 +2548，比前 7 天快 7.8 倍，在加速）
  - [sai2fast/zword](https://github.com/sai2fast/zword) — The reverse engineering engine built for AI agents. Decompil…（近 7 天 +2273，比前 7 天快 3.6 倍，在加速）
  - [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — Fast native Windows 10/11 command runner, smart web distille…（近 7 天 +1893，比前 7 天快 6.7 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 24204），代表：[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 554 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 25351 | 2146 | +3302 | 11.8 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| 🆕 [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | 3758 | 311 | +3008 | 12.1 | — | tailremote · lewisorton tailremote · lewis tailremote | 0.5 MB native remote desktop (mac+win+linux/omarchy), ultra-… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 12518 | 2489 | +1583 | 5 | [528](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 9129 | 1188 | +2129 | 7.7 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [larpcity/larp](https://github.com/larpcity/larp) | 16875 | 1854 | +275 | 9.1 | — | larp · larpcity larp | LarpCity main repository. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 6531 | 1682 | +478 | 3.9 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 7255 | 869 | +435 | 8.3 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 3866 | 832 | +158 | 4.6 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4549 | 744 | +56 | 6.1 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 2800 | 713 | +145 | 3.9 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 1724 | 688 | +389 | 2.5 | — | blood · anomalyco blood · anomaly blood | A safe systems programming language with zero unsafe, typed… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 2264 | 669 | +574 | 3.4 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| 🆕 [petergpt/cpp-3d-styles](https://github.com/petergpt/cpp-3d-styles) | 1528 | 531 | +643 | 2.9 | — | cpp 3d styles · petergpt cpp 3d styles · peter cpp 3d styles | Explore 630 animation styles and 15 longer films. Find a loo… |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 3218 | 637 | +196 | 5.1 | [1](https://news.ycombinator.com/item?id=50849374) | langcore live2d studio · misakago langcore live2d studio · yang langcore live2d studio | LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台 |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7401 | 606 | +134 | 12.2 | [154](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run macOS apps on Windows in their own windows. WSM manages… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 94.1 | 🟢 窗口内 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | TypeScript | 2874 | +236 | +2548 | +326 | `··▁▁▁▃▂▃▆▁█▅▃▂` | 12 | [3](https://news.ycombinator.com/item?id=15732269) | — |
| 2 | 92.8 | 🟢 窗口内 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 2911 | +180 | +2273 | +639 | `·····▁▆█▄▄▃▂▂▁` | 7 | — | — |
| 3 | 90.6 | 🟢 窗口内 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2177 | +79 | +1893 | +284 | `·····▁▃▇█▃▂▂▂▁` | 8 | — | — |
| 4 | 87 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 1409 | +272 | +1409 | +0 | `·······█▇▅▆▄▅▄` | 6 | — | — |
| 5 | 84.4 | 🟢 窗口内 | [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | Python | 1131 | +80 | +1131 | +0 | `········▄█▅▂▂▁` | 4 | — | — |
| 6 | 83.2 | 🟢 窗口内 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1027 | +76 | +1027 | +0 | `··········▇█▂▁` | 2 | — | — |
| 7 | 81.9 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 1197 | +160 | +922 | +275 | `·····▃▅█▅▅▃▂▄▂` | 9 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 8 | 81.9 | 🆕 🟢 窗口内 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 917 | +234 | +916 | +1 | `······▁▁▁█▅▄▇▂` | 7 | — | — |
| 9 | 81.1 | 🟢 窗口内 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 1453 | +15 | +860 | +593 | `······█▄█▁▁▁▁▁` | 7 | — | — |
| 10 | 78 | 🟢 窗口内 | [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | TypeScript | 796 | +27 | +666 | +130 | `······▃█▄▂▂▂▂▁` | 6 | — | — |
| 11 | 71.5 | 🟡 在降温 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 2915 | +153 | +1271 | +1644 | `··▂▃▃█▇▆▃▂▃▂▃▁` | 10 | — | — |
| 12 | 65.5 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1714 | +72 | +699 | +1015 | `···▁·█▆▄▃▂▂▁▂▁` | 10 | — | — |
| 13 | 65.5 | 🟡 在降温 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1491 | +69 | +696 | +795 | `··▁▂▄▇█▅▃▅▃▃▃▁` | 11 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 14 | 64.2 | 🟡 在降温 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1450 | +50 | +611 | +839 | `··▂▂▁▄█▄▃▂▃▂▂▁` | 10 | — | — |
| 15 | 62.7 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2125 | +86 | +527 | +1356 | `▄▂▃█▅▄▂▂▃▃▂▂▂▁` | 16 | — | — |
| 16 | 57.1 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2976 | +3 | +301 | +1372 | `▇▇▁▃█▅▆▆▂▁▁▁▁▁` | 17 | — | — |
| 17 | 55.9 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2871 | +72 | +266 | +591 | `▄▂▄▂▄▅█▃▃▂▂▂▃▂` | 21 | — | — |
| 18 | 54.9 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2443 | +19 | +242 | +622 | `█▆▄█▅▄▇▅▄▃▃▂▂▁` | 17 | — | — |
| 19 | 41.6 | 🆕 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1024 | — | +1024 | +0 | `·······▁▁▁▁▁█▂` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 39.7 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 748 | +115 | +748 | +0 | `··········▂█▃▁` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 648 | 30 | 37145 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore)、[sai2fast/zword](https://github.com/sai2fast/zword)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `rust` | 316 | 30 | 40413 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp` | 270 | 30 | 31112 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)、[sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| `local-first` | 95 | 30 | 8755 | [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 24204 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `codex` | 25 | 20355 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `windows` | 22 | 21394 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[zortos293/XSEmu](https://github.com/zortos293/XSEmu) |
| `ai-agents` | 21 | 17064 | [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `agent-skills` | 16 | 14731 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| `llm` | 13 | 10485 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `desktop-app` | 13 | 10406 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |
| `macos` | 12 | 9314 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `tauri` | 11 | 7808 | [sol1560/Captae](https://github.com/sol1560/Captae)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher) |
| `open-source` | 10 | 6308 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `cursor` | 9 | 8780 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) |
| `mcp-server` | 9 | 7258 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |

**语言分布**：Rust 38 · TypeScript 19 · Python 17 · JavaScript 12 · Go 5 · HTML 4 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) · 🟢 窗口内 · 94.1 分

> There can be more than Notion, Miro and Microsoft Office. MRNote is a next-gen AI workspace that brings writing, drawing, planning and real Word, Excel, PowerPoint and PDF editing all together. Built on open-source editors, collaborative and ready to use. MRNote grew out of MR Office (5k+ stars on GitHub).

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2874 | +2548 | +326 | 252 | 0 | TypeScript | AGPL-3.0 | 12-02（12 天前） | 1 天前 |

- **近 14 天每天新增**：`··▁▁▁▃▂▃▆▁█▅▃▂` 0 0 1 1 2 214 108 212 658 37 852 493 220 76
- **势头**：比前 7 天快 7.8 倍，在加速
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=15732269)）
- **topics**：`ai` `app` `crdt` `docx` `editor` `electron` `knowledge-base` `markdown` `mcp` `miro` `notes` `notion` `notion-alternative` `office-suite` `pptx` `table` `whiteboard` `wiki` `workspace` `xlsx`
- **主页**：<https://mr-note.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [sai2fast/zword](https://github.com/sai2fast/zword) · 🟢 窗口内 · 92.8 分

> The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2911 | +2273 | +639 | 365 | 19 | Rust | Apache-2.0 | 12-07（7 天前） | 1 天前 |

- **近 14 天每天新增**：`·····▁▆█▄▄▃▂▂▁` 0 0 0 0 0 4 635 892 407 366 257 154 144 53
- **势头**：比前 7 天快 3.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://zword.to/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟢 窗口内 · 90.6 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2177 | +1893 | +284 | 145 | 52 | Rust | MIT | 12-06（8 天前） | 3 天前 |

- **近 14 天每天新增**：`·····▁▃▇█▃▂▂▂▁` 0 0 0 0 0 33 251 694 765 178 84 73 85 14
- **势头**：比前 7 天快 6.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 87 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1409 | +1409 | +0 | 134 | 92 | Rust | MIT | 12-08（6 天前） | 今天 |

- **近 14 天每天新增**：`·······█▇▅▆▄▅▄` 0 0 0 0 0 0 0 317 281 165 211 133 170 132
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) · 🟢 窗口内 · 84.4 分

> Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native RGBA layer decomposition — real 3D depth, auto-inpainted occlusions, zero AI morphing. (Antigravity Agent Skill)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1131 | +1131 | +0 | 118 | 0 | Python | MIT | 12-09（4 天前） | 1 天前 |

- **近 14 天每天新增**：`········▄█▅▂▂▁` 0 0 0 0 0 0 0 0 180 486 287 80 83 15
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`2-5d` `agent-skills` `ai-video` `antigravity` `ffmpeg` `image-to-video` `nano-banana` `nano-banana-3` `opencv` `parallax` `rgba`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) · 🟢 窗口内 · 83.2 分

> Two paths in one repo: learn quant trading from zero, or trade now with a team of AI trading agents (Vibe-Trading, TradingAgents, OpenAI Agents SDK) and GPT-6.3 Astra as the brain. Backtests, a bull vs bear committee, paper and live trading on Alpaca. Works with ChatGPT and Codex.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1027 | +1027 | +0 | 119 | 3 | Python | — | 12-11（2 天前） | 2 天前 |

- **近 14 天每天新增**：`··········▇█▂▁` 0 0 0 0 0 0 0 0 0 0 428 492 89 18
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-trading` `algorithmic-trading` `alpaca` `backtesting` `chatgpt` `codex` `learn-trading` `llm` `multi-agent` `openai` `paper-trading` `python` `quant-trading` `quantitative-finance` `trading-agents` `trading-bot`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 81.9 分

> Rewrite any repo into a nano one. https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1197 | +922 | +275 | 72 | 19 | Python | Apache-2.0 | 12-04（9 天前） | 今天 |

- **近 14 天每天新增**：`·····▃▅█▅▅▃▂▄▂` 0 0 0 0 0 82 193 305 157 175 66 45 116 58
- **势头**：比前 7 天快 3.4 倍，在加速
- **HN**：发过 1 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. 🆕 [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟢 窗口内 · 81.9 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 917 | +916 | +1 | 74 | 3 | Rust | MIT | 12-07（7 天前） | 今天 |

- **近 14 天每天新增**：`······▁▁▁█▅▄▇▂` 0 0 0 0 0 0 1 16 14 301 155 144 244 42
- **势头**：比前 7 天快 916.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) · 🟢 窗口内 · 81.1 分

> AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and lights in your scene, and let external AI clients connect.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1453 | +860 | +593 | 28 | 17 | — | MIT | 12-07（7 天前） | 3 天前 |

- **近 14 天每天新增**：`······█▄█▁▁▁▁▁` 0 0 0 0 0 0 593 231 595 10 6 3 12 3
- **势头**：比前 7 天快 1.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d-modeling` `ai-3d` `ai-assistant` `automation` `blender` `blender-addon` `blender-extension` `creative-tools` `lighting` `llm` `local-llm` `materials` `mcp` `mcp-server` `model-context-protocol` `procedural-modeling` `scene-generation` `text-to-3d` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [DominikScholz/walzer](https://github.com/DominikScholz/walzer) · 🟢 窗口内 · 78 分

> The three.js of audio: write songs in a few lines of JavaScript in a live editor, then play them in any app with a small Rust/WASM engine. AI-first and MIT-licensed.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 796 | +666 | +130 | 67 | 12 | TypeScript | MIT | 12-07（6 天前） | 3 天前 |

- **近 14 天每天新增**：`······▃█▄▂▂▂▂▁` 0 0 0 0 0 0 130 382 152 35 30 29 35 3
- **势头**：比前 7 天快 5.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `audio` `game-audio` `live-coding` `music` `rust` `typescript` `wasm` `web-audio`
- **主页**：<https://dominikscholz.github.io/walzer/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 554 | 114 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 408 | 109 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) | [HN](https://news.ycombinator.com/item?id=50838363) |
| 234 | 144 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 205 | 135 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 198 | 33 | [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818) | [HN](https://news.ycombinator.com/item?id=50807506) |
| 138 | 84 | [Show HN: A logic puzzle game where you guide lasers with mirrors and portals](https://lasergrid.app/?from=rd-hn2) | [HN](https://news.ycombinator.com/item?id=50854572) |
| 133 | 102 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 130 | 50 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 112 | 53 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 111 | 40 | [Show HN: A mashup between array-oriented lang and Korean Hangul](https://garo-lang.interjectedfuture.com/) | [HN](https://news.ycombinator.com/item?id=50809004) |
| 107 | 54 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 100 | 42 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 99 | 40 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 84 | 22 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 82 | 50 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 71 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 65 | 9 | [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/) | [HN](https://news.ycombinator.com/item?id=50839235) |
| 59 | 38 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |
| 58 | 39 | [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) | [HN](https://news.ycombinator.com/item?id=50802246) |
| 58 | 36 | [Show HN: Minimail – A Gmail client for multiple accounts and AI agents](https://github.com/riseandignite/minimail) | [HN](https://news.ycombinator.com/item?id=50807502) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 78 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3142★ |
| 119 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 11622★ |
| 197 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1663★ |
| 0 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1221★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 28672★ |
| 26 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1176★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 49206★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126312★ |
| 15 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2143★ |
| 22 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9102★ |
| 23 | [Internal Safety Collapse in Frontier Large Language Models](https://huggingface.co/papers/2603.23509) | Frontier large language models exhibit Internal Safety Collapse, where they generate harmful content under specific task conditions, reveali… | [wuyoscar/ISC-Bench](https://github.com/wuyoscar/ISC-Bench) 2634★ |
| 82 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 44 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct is a streaming, high-quality, interactive virtual try-on framework that combines multi-task training with event-guided streaming rei… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 462★ |
| 20 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94425★ |
| 41 | [Code as Pixels: Language Model Programs for Better Image Diffusion](https://huggingface.co/papers/2612.17346) | A training-free framework uses language model programs to edit pixels at an intermediate diffusion step, enabling precise text-to-image gene… | 💡 [Hongyang-Du/code_as_pixels](https://github.com/Hongyang-Du/code_as_pixels) 283★ |
| 60 | [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](https://huggingface.co/papers/2612.01618) | WeGen2 is a unified foundation model for multimodal creation that combines an asymmetrical Mixture-of-Transformer with progressive heterogen… | 💡 [WeChatCV/WeGen2](https://github.com/WeChatCV/WeGen2) 529★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95505★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33585★ |
| 21 | [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684) | AmphionLive is an open-source full-duplex voice agent that pairs a fast spoken frontend with an asynchronous LLM backend to enable real-time… | 💡 [AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive) 288★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4511★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 6 | [deepseek v4.1 flash 1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | image-text-to-text | 744 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 31 | 11 | [A Language For Nobody](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) | `ai` | [讨论](https://lobste.rs/s/byrvks/language_for_nobody) |
| 8 | 3 | [goboscript is a text-based programming language that compiles to Scratch](https://aspiz.uk/goboscript/docs/getting-started/basic-examples.html) | `compilers` | [讨论](https://lobste.rs/s/ylj6dt/goboscript_is_text_based_programming) |
| 68 | 21 | [And now we are Rust](https://www.patreon.com/bcachefs/posts/and-now-we-are-178028089) | `release` `rust` | [讨论](https://lobste.rs/s/fo3c2p/now_we_are_rust) |
| 6 | 1 | [horb of the mivvel](https://dn42.burble.com/additional/horb/) | `ai` | [讨论](https://lobste.rs/s/bbxemn/horb_mivvel) |
| 85 | 14 | [Stop the STOP CSAM Act](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) | `law` `privacy` | [讨论](https://lobste.rs/s/uw6jqr/stop_stop_csam_act) |
| 19 | 5 | [Multiple Return Values, Without Boxing](https://jnkr.tech/blog/unboxed-multiple-returns) | `javascript` `performance` | [讨论](https://lobste.rs/s/gt11rp/multiple_return_values_without_boxing) |
| 3 | 1 | [Analyzing the Buildkite incident on Nov 11, 2026](https://surfingcomplexity.blog/2026/12/13/buildkite-incident-nov-11-2026/) | `databases` `practices` | [讨论](https://lobste.rs/s/b8yhoi/analyzing_buildkite_incident_on_nov_11) |
| 2 | 0 | [Let's Code Like It's 1995](https://www.htmhell.dev/adventcalendar/2026/11/) | `web` | [讨论](https://lobste.rs/s/emrmni/let_s_code_like_it_s_1995) |
| 4 | 1 | [Poor man’s dynamic derivations](https://fzakaria.com/2026/12/12/poor-mans-dynamic-derivations) | `nix` | [讨论](https://lobste.rs/s/6enx6f/poor_man_s_dynamic_derivations) |
| 32 | 15 | [Rust needs to decentralize](https://jyn.dev/rust-needs-to-decentralize/) | `culture` `rust` | [讨论](https://lobste.rs/s/y0zb5t/rust_needs_decentralize) |
| 1 | 0 | [No home](https://ethanmarcotte.com/wrote/no-home/) | `privacy` | [讨论](https://lobste.rs/s/ov9kqg/no_home) |
| 1 | 0 | [Optimizing Top-K Per Group Queries in Apache DataFusion](https://datafusion.apache.org/blog/2026/12/11/topk-per-partition/) | `databases` | [讨论](https://lobste.rs/s/y2qd5m/optimizing_top_k_per_group_queries_apache) |
| 89 | 6 | [JXL Art Gallery – JPEG XL](https://jpegxl.info/art/) | `art` | [讨论](https://lobste.rs/s/sc7ltz/jxl_art_gallery_jpeg_xl) |
| 7 | 0 | [Is xsync.Map Still Worth It After Go's sync.Map Rewrite?](https://puzpuzpuz.dev/is-xsync-map-still-worth-it-after-go-s-sync-map-rewrite) | `go` | [讨论](https://lobste.rs/s/cqd9nn/is_xsync_map_still_worth_it_after_go_s_sync) |
| 4 | 0 | [Starting WireGuard Interfaces Automatically with Launchd on macOS](https://blog.scottlowe.org/2021/08/04/starting-wireguard-interfaces-automatically-launchd-macos/) | `mac` | [讨论](https://lobste.rs/s/33opn4/starting_wireguard_interfaces) |
| 39 | 12 | [We can do better than realloc](https://belkadan.com/blog/2026/12/realloc/) | `rust` | [讨论](https://lobste.rs/s/6cvngk/we_can_do_better_than_realloc) |
| 4 | 2 | [PainterEngine](https://www.painterengine.com/) | `c` `design` `graphics` | [讨论](https://lobste.rs/s/cl4baz/painterengine) |
| 14 | 0 | [MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass, SAE key recovery, pre-auth DoS, and mor…](https://www.openwall.com/lists/oss-security/2026/12/12/5) | `networking` `security` | [讨论](https://lobste.rs/s/jcu79h/mediatek_mt_wifi_ap_driver_wpa2_wpa3) |
| 57 | 0 | [EmacsConf 2026](https://www.emacsconf.org/2026/) | `emacs` `event` | [讨论](https://lobste.rs/s/ocmtxq/emacsconf_2026) |
| 25 | 12 | [Common Lisp data structures](https://scotto.me/blog/2026-12-12-common-lisp-data-structures-v2/) | `lisp` | [讨论](https://lobste.rs/s/3pawso/common_lisp_data_structures) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 94 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 119 | 74 | 62% | 0 天 |
| 🔴 先核对 | 64 | 41 | 64% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 8 | 5 | 62% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 40 | 18 | 45% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | 2026-11-30 | 🚀 爆发 | 780 | 0 | 0 | 仓库没了 |
| [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | 2026-11-30 | 🟢 窗口内 | 667 | 1015 | 0 | 没起来 |
| [chunkbuffer/gemma-3-local-ai-win64](https://github.com/chunkbuffer/gemma-3-local-ai-win64) | 2026-11-30 | 🚀 爆发 | 757 | 0 | 0 | 仓库没了 |
| [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | 2026-11-30 | 🔴 先核对 | 1525 | 3501 | 0 | ✅ 起来了 |
| [egretprairie62787/solana-bot-cli](https://github.com/egretprairie62787/solana-bot-cli) | 2026-11-30 | 🚀 爆发 | 717 | 0 | 0 | 仓库没了 |
| [syscall879/nsp-box-emulator-x64](https://github.com/syscall879/nsp-box-emulator-x64) | 2026-11-30 | 🚀 爆发 | 770 | 0 | 0 | 仓库没了 |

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
