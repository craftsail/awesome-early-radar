# early-radar 选题雷达 · 2026-12-11

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 106 个，细查前 20 个 · 比上次 = 和 2026-12-10 那次比 · 生成于 2026-12-11 14:40 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 2 个 · Show HN ✅ 18 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 11 个 · 🟡 在降温 5 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 3 个
- **今天新出现 1 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) 平均每天 +3690，见 [爆发](#爆发)
- **复盘**：🚀 爆发 74/118 · 🔴 先核对 38/60 · 🟡 在降温 0/7 · 🔵 已被发现 4/7 · 💤 不活跃 0/1 · 🟢 窗口内 18/39（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [sai2fast/zword](https://github.com/sai2fast/zword) — The reverse engineering engine built for AI agents. Decompil…（近 7 天 +2443，刚发布一周内）
  - [xikhar/pixelcore](https://github.com/xikhar/pixelcore) — An Agent Skill for making pixel art games and animations（近 7 天 +2228，比前 7 天快 7.4 倍，在加速）
  - [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — Fast native Windows 10/11 command runner, smart web distille…（近 7 天 +1957，刚发布一周内）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 23070），代表：[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 546 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 3690 | 3690 | — | 1 | — | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 7072 | 3409 | +3346 | 2.1 | [517](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [larpcity/larp](https://github.com/larpcity/larp) | 15927 | 2591 | +719 | 6.1 | — | larp · larpcity larp | LarpCity main repository. Read-only mirror: git.larpcity.xyz… |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 18127 | 2047 | +1351 | 8.9 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| 🆕 [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 2638 | 558 | +1916 | 4.7 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 3239 | 1914 | +1146 | 1.7 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| 🆕 [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 2346 | 777 | +1873 | 3 | [738](https://news.ycombinator.com/item?id=50837516) | qwen svg · qwenlm qwen svg · qwen qwen svg |  |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4302 | 1362 | +177 | 3.2 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| 🆕 [anomalyco/tear](https://github.com/anomalyco/tear) | 1312 | 1312 | — | 1 | [3](https://news.ycombinator.com/item?id=36298350) | tear · anomalyco tear · anomaly tear | Deterministic simulation and model-based testing. Verify you… |
| 🆕 [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 1287 | 1287 | — | 1 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 2439 | 1162 | +1218 | 2.1 | [1](https://news.ycombinator.com/item?id=50849374) | langcore live2d studio · misakago langcore live2d studio · yang langcore live2d studio | Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Ban… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 6119 | 1134 | +503 | 5.4 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7055 | 763 | +239 | 9.3 | [153](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run macOS apps on Windows in their own windows. WSM manages… |
| [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain) | 1305 | 587 | +373 | 2.2 | [334](https://news.ycombinator.com/item?id=50832741) | universal brain · facebookresearch universal brain · meta universal brain | Universal Brain Model: a single foundation model for EEG, ME… |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 8000 | 582 | +109 | 13.7 | [2](https://news.ycombinator.com/item?id=50801974) | nvdriver · nvdriver nvdriver |  |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 93.6 | 🟢 窗口内 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 2442 | +426 | +2443 | +0 | `········▁▆█▄▄▂` | 4 | — | — |
| 2 | 92.5 | 🟢 窗口内 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 2530 | +172 | +2228 | +302 | `·····▂▃▃█▇▆▃▂▂` | 7 | — | — |
| 3 | 91 | 🟢 窗口内 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 1957 | +159 | +1957 | +0 | `········▁▃▇█▃▁` | 5 | — | — |
| 4 | 88.1 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1548 | +82 | +1547 | +1 | `······▁·█▆▄▃▂▁` | 7 | — | — |
| 5 | 87.4 | 🟢 窗口内 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | TypeScript | 1462 | +247 | +1460 | +2 | `·····▁▁▁▃▂▃█▁▃` | 9 | [3](https://news.ycombinator.com/item?id=15732269) | — |
| 6 | 87.2 | 🟢 窗口内 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 1433 | +9 | +1433 | +0 | `·········█▄█▁▁` | 4 | — | — |
| 7 | 85.6 | 🟢 窗口内 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1284 | +135 | +1250 | +34 | `·····▁▂▄▇█▅▃▅▂` | 8 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 8 | 84.7 | 🟢 窗口内 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1252 | +62 | +1159 | +93 | `·····▂▂▁▄█▄▃▂▁` | 7 | — | — |
| 9 | 82.2 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 940 | +138 | +940 | +0 | `········▃▅█▅▅▂` | 6 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 10 | 80.1 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 792 | +132 | +792 | +0 | `··········█▇▅▂` | 3 | — | — |
| 11 | 77 | 🟢 窗口内 | [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | Rust | 996 | +7 | +609 | +387 | `······█▅▄▂▂▂▁▁` | 7 | [3](https://news.ycombinator.com/item?id=50762327) | — |
| 12 | 69.3 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2963 | +11 | +1018 | +1944 | `█▄▄▃▃▁▂▄▃▃▃▁▁▁` | 14 | — | — |
| 13 | 67.7 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1963 | +102 | +874 | +1089 | `▁▂▄▄▂▃█▅▄▂▂▂▃▁` | 13 | — | — |
| 14 | 62.9 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2512 | +218 | +540 | +1703 | `▄█▃▂▁▁▂▁▁▂▂▁▂▂` | 18 | — | — |
| 15 | 62.5 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2756 | +37 | +516 | +567 | `▆▄▆▄▂▄▂▄▅█▃▃▂▁` | 18 | — | — |
| 16 | 60.2 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2381 | +35 | +410 | +1947 | `█▅▃▂▂▁▂▂▁▂▂▁▁▁` | 14 | — | — |
| 17 | 46.8 | 🔴 先核对 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | TypeScript | 2439 | +1218 | +2439 | +0 | `···········▆█▃` | 2 | [1](https://news.ycombinator.com/item?id=50849374) | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 40.1 | 🆕 🔴 先核对 | [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | Python | 802 | +442 | +802 | +0 | `···········▄█▃` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 39.4 | 🔴 先核对 | [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | TypeScript | 705 | +30 | +705 | +0 | `·········▃█▄▂▁` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 31.9 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1392 | +35 | +592 | +800 | `··▅█▅▆▆▅▇▄▃▃▃▁` | 10 | [158](https://news.ycombinator.com/item?id=50752625) | — |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 735 | 30 | 37917 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sai2fast/zword](https://github.com/sai2fast/zword) |
| `rust` | 293 | 30 | 40231 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `mcp` | 267 | 30 | 26578 | [sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) |
| `local-first` | 88 | 30 | 9290 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 23070 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) |
| `codex` | 24 | 18987 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) |
| `ai-agents` | 21 | 15718 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) |
| `windows` | 20 | 20240 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `agent-skills` | 15 | 14782 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) |
| `tauri` | 12 | 10293 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sol1560/Captae](https://github.com/sol1560/Captae)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |
| `llm` | 12 | 8541 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `desktop-app` | 12 | 8392 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `self-hosted` | 12 | 6649 | [hyscaler/HyScribe](https://github.com/hyscaler/HyScribe)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[ankurmans/caldrin-search-oss](https://github.com/ankurmans/caldrin-search-oss) |
| `open-source` | 12 | 5875 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `mcp-server` | 11 | 9702 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `typescript` | 11 | 8951 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |

**语言分布**：Rust 36 · TypeScript 22 · Python 16 · JavaScript 12 · HTML 5 · Go 4 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [sai2fast/zword](https://github.com/sai2fast/zword) · 🟢 窗口内 · 93.6 分

> The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2442 | +2443 | +0 | 290 | 19 | Rust | Apache-2.0 | 12-07（4 天前） | 今天 |

- **近 14 天每天新增**：`········▁▆█▄▄▂` 0 0 0 0 0 0 0 0 4 635 893 407 366 138
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://zword.to/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [xikhar/pixelcore](https://github.com/xikhar/pixelcore) · 🟢 窗口内 · 92.5 分

> An Agent Skill for making pixel art games and animations

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2530 | +2228 | +302 | 204 | 5 | JavaScript | MIT | 12-04（7 天前） | 5 天前 |

- **近 14 天每天新增**：`·····▂▃▃█▇▆▃▂▂` 0 0 0 0 0 96 206 169 650 525 436 231 123 94
- **势头**：比前 7 天快 7.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟢 窗口内 · 91 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1957 | +1957 | +0 | 121 | 33 | Rust | MIT | 12-06（5 天前） | 今天 |

- **近 14 天每天新增**：`········▁▃▇█▃▁` 0 0 0 0 0 0 0 0 33 251 695 767 178 33
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 88.1 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1548 | +1547 | +1 | 153 | 10 | Python | — | 12-04（7 天前） | 1 天前 |

- **近 14 天每天新增**：`······▁·█▆▄▃▂▁` 0 0 0 0 0 0 1 0 594 420 240 169 104 20
- **势头**：比前 7 天快 1547.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) · 🟢 窗口内 · 87.4 分

> There can be more than Notion, Miro and Microsoft Office. MRNote is a next-gen AI workspace that brings writing, drawing, planning and real Word, Excel, PowerPoint and PDF editing all together. Built on open-source editors, collaborative and ready to use. MRNote grew out of MR Office (5k+ stars on GitHub).

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1462 | +1460 | +2 | 126 | 0 | TypeScript | AGPL-3.0 | 12-02（9 天前） | 1 天前 |

- **近 14 天每天新增**：`·····▁▁▁▃▂▃█▁▃` 0 0 0 0 0 1 1 2 215 108 212 661 37 225
- **势头**：比前 7 天快 730.0 倍，在加速
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=15732269)）
- **topics**：`ai` `app` `crdt` `docx` `editor` `electron` `knowledge-base` `markdown` `mcp` `miro` `notes` `notion` `notion-alternative` `office-suite` `pptx` `table` `whiteboard` `wiki` `workspace` `xlsx`
- **主页**：<https://mr-note.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) · 🟢 窗口内 · 87.2 分

> AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and lights in your scene, and let external AI clients connect.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1433 | +1433 | +0 | 21 | 17 | — | MIT | 12-07（4 天前） | 今天 |

- **近 14 天每天新增**：`·········█▄█▁▁` 0 0 0 0 0 0 0 0 0 593 231 595 10 4
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d-modeling` `ai-3d` `ai-assistant` `automation` `blender` `blender-addon` `blender-extension` `creative-tools` `lighting` `llm` `local-llm` `materials` `mcp` `mcp-server` `model-context-protocol` `procedural-modeling` `scene-generation` `text-to-3d` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟢 窗口内 · 85.6 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1284 | +1250 | +34 | 64 | 51 | Rust | — | 12-03（8 天前） | 2 天前 |

- **近 14 天每天新增**：`·····▁▂▄▇█▅▃▅▂` 0 0 0 0 0 7 27 159 281 323 186 108 163 30
- **势头**：比前 7 天快 36.8 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) · 🟢 窗口内 · 84.7 分

> Blender MCP, in Rust. 20x faster tool calls.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1252 | +1159 | +93 | 93 | 2 | Rust | Apache-2.0 | 12-03（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▂▂▁▄█▄▃▂▁` 0 0 0 0 0 52 41 25 214 507 219 110 64 20
- **势头**：比前 7 天快 12.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `3d-modeling` `ai-agents` `blender` `blender-addon` `claude` `claude-code` `gamedev` `llm` `mcp` `mcp-server` `model-context-protocol` `pyo3` `rendering` `rust`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 82.2 分

> Nanolize any repository into a nano one. Half the code, and preserve all (selected) behaviors. Discord: https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 940 | +940 | +0 | 55 | 24 | Python | Apache-2.0 | 12-04（6 天前） | 今天 |

- **近 14 天每天新增**：`········▃▅█▅▅▂` 0 0 0 0 0 0 0 0 82 193 305 157 177 26
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 80.1 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 792 | +792 | +0 | 72 | 22 | Rust | MIT | 12-08（3 天前） | 今天 |

- **近 14 天每天新增**：`··········█▇▅▂` 0 0 0 0 0 0 0 0 0 0 317 281 166 28
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) — 一天进了一半以上的 star，但 HN 上没火过
- [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) — 一天进了一半以上的 star，但 HN 上没火过
- [DominikScholz/walzer](https://github.com/DominikScholz/walzer) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 546 | 113 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 351 | 174 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 196 | 33 | [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818) | [HN](https://news.ycombinator.com/item?id=50807506) |
| 176 | 20 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 156 | 52 | [Show HN: Low-Poly Version of Helsinki](https://helsinki.catjam.fi/) | [HN](https://news.ycombinator.com/item?id=50792969) |
| 133 | 101 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 99 | 33 | [Show HN: Clx 0.6 – Lua native compiler passes Lua 5.5.1 test suite](https://news.ycombinator.com/item?id=50782864) | [HN](https://news.ycombinator.com/item?id=50782864) |
| 98 | 31 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) | [HN](https://news.ycombinator.com/item?id=50772972) |
| 86 | 42 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 82 | 22 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 78 | 41 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 77 | 16 | [Show HN:GVX - Unprivileged Linux Containers via gVisor (macOS, Windows, Android)](https://github.com/gfire-sigs/gvx) | [HN](https://news.ycombinator.com/item?id=50774390) |
| 66 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 59 | 29 | [Show HN: FiiO Snowsky Disc player custom firmware](https://github.com/olegantonyan/discfw) | [HN](https://news.ycombinator.com/item?id=50777569) |
| 58 | 21 | [Show HN: Plastic disk force chain simulator](https://forcechains.jkool.dev/) | [HN](https://news.ycombinator.com/item?id=50765469) |
| 57 | 39 | [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) | [HN](https://news.ycombinator.com/item?id=50802246) |
| 55 | 35 | [Show HN: Minimail – A Gmail client for multiple accounts and AI agents](https://github.com/riseandignite/minimail) | [HN](https://news.ycombinator.com/item?id=50807502) |
| 50 | 18 | [Show HN: Muscle.fyi – a 3D atlas of muscles and the exercises that work them](https://muscle.fyi/) | [HN](https://news.ycombinator.com/item?id=50837739) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 119 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 10112★ |
| 197 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1275★ |
| 24 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | 💡 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 916★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27960★ |
| 14 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2027★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126065★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11923★ |
| 74 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct is a streaming, high-quality, interactive virtual try-on framework that combines multi-task training with event-guided streaming rei… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 255★ |
| 19 | [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684) | AmphionLive is an open-source full-duplex voice agent that pairs a fast spoken frontend with an asynchronous LLM backend to enable real-time… | 💡 [AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive) 227★ |
| 82 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 59 | [WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](https://huggingface.co/papers/2612.15097) | In this report, we present WeMM-Embedding-Omni, a family of universal omnimodal embedding models that advances the WeMM-Embedding series acr… | [Tencent/WeMM-Embedding](https://github.com/Tencent/WeMM-Embedding) 1924★ |
| 21 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 8747★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4410★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95346★ |
| 19 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94186★ |
| 2 | [Learning to Speak Before Learning to Read: Conversational Speech Pretraining for Text-to-Speech](https://huggingface.co/papers/2612.05410) | Most text-to-speech systems are trained on read speech and sound like it: even, clean and a little too perfect. | 💡 [Manifestro/caesura](https://github.com/Manifestro/caesura) 219★ |
| 86 | [ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://huggingface.co/papers/2612.09310) | ECOS stabilizes on-policy self-distillation by calibrating extrapolated targets to control generation entropy, improving task performance an… | 💡 [AMAP-ML/ECOS](https://github.com/AMAP-ML/ECOS) 78★ |
| 26 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7577★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 71830★ |
| 184 | [MinerU2.5: A Decoupled Vision-Language Model for Efficient High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186) | MinerU2.5, a 1.2B-parameter document parsing vision-language model, achieves state-of-the-art recognition accuracy with computational effici… | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 85075★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 39 | [qwen4 lookatmyquant 3.5 10.6gb](https://huggingface.co/shinmegamiboson/Qwen4-35B-A3B-LookAtMyQuant-3.5-10.6GB) | text-generation | 173 | 1 |
| 47 | [dexter 1](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | robotics | 131 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 19 | 6 | [1.111B Class .xyz domains](https://gowtham.dev/blog/1-111-class.html) | `networking` `web` | [讨论](https://lobste.rs/s/w2b0wx/1_111b_class_xyz_domains) |
| 40 | 12 | [A 10x faster Hebrew Date algorithm](https://www.benjoffe.com/fast-hebrew-date) | `c++` `performance` | [讨论](https://lobste.rs/s/kv2avv/10x_faster_hebrew_date_algorithm) |
| 28 | 5 | [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) | `security` | [讨论](https://lobste.rs/s/ujrfur/gitlab_pushes_prompt_injection_every) |
| 21 | 0 | [Servo 0.9.0 (or November in Servo)](https://servo.org/blog/2026/12/11/servo-0.9.0-release/) | `browsers` `release` `rust` | [讨论](https://lobste.rs/s/9jz5ix/servo_0_9_0_november_servo) |
| 33 | 4 | [Formal Methods Theater](https://buttondown.com/hillelwayne/archive/formal-methods-theater/) | `formalmethods` | [讨论](https://lobste.rs/s/dzwut4/formal_methods_theater) |
| 73 | 21 | [Cloudflare’s forced withdrawal of 1.1.1.1 from Belgium](https://blog.cloudflare.com/1111-withdrawal-from-belgium/) | `law` `networking` | [讨论](https://lobste.rs/s/ezlwzo/cloudflare_s_forced_withdrawal_1_1_1_1_from) |
| 51 | 12 | [The x86-64 levels do not match the hardware](https://lemire.me/blog/2026/12/09/the-x86-64-levels-do-not-match-the-hardware/) | `assembly` | [讨论](https://lobste.rs/s/bgxpyc/x86_64_levels_do_not_match_hardware) |
| 68 | 14 | [libexpat and Sorona.xyz are not on the same team](https://blog.hartwork.org/posts/libexpat-and-soronaxyz-are-not-on-the-same-team/) | `security` | [讨论](https://lobste.rs/s/dybvkn/libexpat_sorona_xyz_are_not_on_same_team) |
| 52 | 2 | [God Mode at the Border: Compromising Global Passport, Visa, and Immigration Systems](https://eaton-works.com/2026/12/10/god-mode-at-the-border/) | `security` | [讨论](https://lobste.rs/s/bxl8wi/god_mode_at_border_compromising_global) |
| 24 | 10 | [nix quiz](https://figsoda.github.io/nix-quiz/) | `nix` | [讨论](https://lobste.rs/s/lcytmk/nix_quiz) |
| 51 | 12 | [Unpatched critical vulnerabilities in orjson](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/) | `python` `security` | [讨论](https://lobste.rs/s/ovxbaa/unpatched_critical_vulnerabilities) |
| 5 | 8 | [What are you doing this weekend?](https://lobste.rs/s/ckfnrp) | `ask` `programming` | [讨论](https://lobste.rs/s/ckfnrp/what_are_you_doing_this_weekend) |
| 11 | 2 | [Austin, TX Lobsters meetup?](https://lobste.rs/s/wd9tvg) | `event` | [讨论](https://lobste.rs/s/wd9tvg/austin_tx_lobsters_meetup) |
| 26 | 5 | [VAGUE Desktop Project](https://vague-desktop.org/) | `unix` | [讨论](https://lobste.rs/s/loe1wi/vague_desktop_project) |
| 7 | 2 | [Breaking HDCP 2.x - Keys in the Firmware](https://binary.ninja/2026/12/10/breaking-hdcp-2x-keys-in-the-firmware.html) | `reversing` `security` | [讨论](https://lobste.rs/s/tzufw2/breaking_hdcp_2_x_keys_firmware) |
| 3 | 1 | [Keeping Flag Usage Synchronized with Package Comments](https://matttproud.com/blog/posts/go-flag-usage-and-package-comment.html) | `go` | [讨论](https://lobste.rs/s/yfxq71/keeping_flag_usage_synchronized_with) |
| 3 | 0 | [Why write engineering blog posts?](https://writethatblog.substack.com/p/why-write-engineering-blog-posts) | `practices` | [讨论](https://lobste.rs/s/pcvlmi/why_write_engineering_blog_posts) |
| 42 | 2 | [Rebuild What, Exactly?](https://samhenri.gold/blog/20261209-rebuild-what-exactly/) | `building-ai-tooling` `ios` `mac` | [讨论](https://lobste.rs/s/d11dew/rebuild_what_exactly) |
| 2 | 0 | [Simple Self-Sovereign OpenBadges (V2)](https://shkspr.mobi/blog/2026/12/simple-self-sovereign-openbadges/) | `web` | [讨论](https://lobste.rs/s/tedgs8/simple_self_sovereign_openbadges_v2) |
| 8 | 4 | [The More Dependencies, the Better](https://home.expurple.me/posts/the-more-dependencies-the-better/) | `practices` | [讨论](https://lobste.rs/s/6iac9q/more_dependencies_better) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 107 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 118 | 74 | 62% | 0 天 |
| 🔴 先核对 | 60 | 38 | 63% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 7 | 4 | 57% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 39 | 18 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [DoubleGhosty/cool_fox](https://github.com/DoubleGhosty/cool_fox) | 2026-11-27 | 🚀 爆发 | 752 | 0 | 0 | 仓库没了 |
| [Pixel679-cmyk/windows-titlebar-blur-customizer](https://github.com/Pixel679-cmyk/windows-titlebar-blur-customizer) | 2026-11-27 | 🚀 爆发 | 683 | 0 | 0 | 仓库没了 |
| [ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida) | 2026-11-27 | 🔴 先核对 | 521 | 0 | 0 | 仓库没了 |
| [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) | 2026-11-27 | 🔴 先核对 | 771 | 0 | 0 | 仓库没了 |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 2026-11-27 | 🔴 先核对 | 1506 | 6687 | 0 | ✅ 起来了 |
| [opensetlabs/openset-llm](https://github.com/opensetlabs/openset-llm) | 2026-11-27 | 🚀 爆发 | 1887 | 3672 | 0 | 没起来 |
| [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | 2026-11-27 | 🟢 窗口内 | 1589 | 3288 | 0 | ✅ 起来了 |
| [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | 2026-11-27 | 🔴 先核对 | 760 | 1673 | 0 | ✅ 起来了 |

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
