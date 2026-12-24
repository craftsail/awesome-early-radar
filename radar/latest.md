# early-radar 选题雷达 · 2026-12-24

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 96 个，细查前 20 个 · 比上次 = 和 2026-12-23 那次比 · 生成于 2026-12-24 05:43 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 2 个 · Show HN ✅ 26 条 · HF 论文 ✅ 20 篇 · Lobsters ❌ 解析失败：Failed to read JSON: invalid type: null, expected a str… · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：Lobsters、复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 7 个 · 🟡 在降温 6 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 6 个
- **今天新出现 1 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [the-shop/mitnc](https://github.com/the-shop/mitnc) 平均每天 +5049，见 [爆发](#爆发)
- **复盘**：🚀 爆发 90/147 · 🔴 先核对 50/82 · 🟡 在降温 0/7 · 🔵 已被发现 7/11 · 💤 不活跃 0/1 · 🟢 窗口内 25/50（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1400，比前 7 天快 2.0 倍，在加速）
  - [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) — Free, open-source app store and package manager for Rust app…（近 7 天 +1175，比前 7 天快 5.2 倍，在加速）
  - [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) — ✨✨MiniSkydive: Exploring Open-Source Full-Duplex Agents for…（近 7 天 +822，比前 7 天快 4.9 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 28385），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) — 483 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 23630 | 5049 | +1227 | 4.7 | [2162](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 32558 | 4928 | +830 | 6.6 | [814](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 41888 | 4535 | +1352 | 9.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 7875 | 647 | +3307 | 12.2 | [603](https://news.ycombinator.com/item?id=51013015) | blood · anomalyco blood · anomaly blood | A stupidly fast language for building anything. |
| [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | 2140 | 499 | +1731 | 4.3 | [1](https://news.ycombinator.com/item?id=51027509) | skyfall · pyckamil skyfall · kamil skyfall | A local-first macOS computer-use agent powered by Gemma and… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 11085 | 1614 | +398 | 6.9 | [727](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [21ar/open-ui](https://github.com/21ar/open-ui) | 3751 | 1259 | +899 | 3 | [1](https://news.ycombinator.com/item?id=51007226) | open ui · 21ar open ui · ar open ui | A curated collection of real-world UI interactions, motion p… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 7299 | 852 | +384 | 8.6 | [5](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 7917 | 851 | +384 | 9.3 | [615](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| 🆕 [southforemancrack/Lossless-Scaling-Desktop](https://github.com/southforemancrack/Lossless-Scaling-Desktop) | 727 | 727 | — | 1 | — | lossless scaling desktop · southforemancrack lossless scaling desktop | Lossless Scaling is a versatile application for resizing ima… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 5934 | 672 | +395 | 8.8 | [37](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Native Rust alternative to OpenAI Skydive (~14-17 MB) for Li… |
| [Bndrwe/bob](https://github.com/Bndrwe/bob) | 3569 | 665 | +409 | 5.4 | [1](https://news.ycombinator.com/item?id=50978105) | bob · bndrwe bob · andrew bob | A 3D modeling, lighting and rendering engine for AI agents.… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 8552 | 631 | +119 | 13.6 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| 🆕 [houlong-xiong/Harmonic-Reasoning](https://github.com/houlong-xiong/Harmonic-Reasoning) | 547 | 547 | — | 1 | — | harmonic reasoning · houlong-xiong harmonic reasoning · houlong harmonic reasoning | Think and act simultaneously — asynchronous continuous-time… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 7110 | 545 | -723 | 13.1 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 86.9 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 2101 | +95 | +1400 | +701 | `·····▆▅▄▄█▄▃▂·` | 7 | [5](https://news.ycombinator.com/item?id=50949600) | — |
| 2 | 84.8 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 1402 | +174 | +1175 | +227 | `····▁·▇▇█▆▆▄▅·` | 9 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 3 | 80.6 | 🆕 🟢 窗口内 | [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 990 | +259 | +822 | +168 | `····▁▄▃▃▂▄▇▇█·` | 7 | — | — |
| 4 | 79.4 | 🟢 窗口内 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | TypeScript | 1092 | +55 | +744 | +348 | `·····▅▇█▆▄▂▄▂·` | 7 | — | — |
| 5 | 79.1 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 2180 | +341 | +728 | +542 | `▂▂▄▅▂▂▂▂▂▂▃▆█·` | 19 | [5](https://news.ycombinator.com/item?id=50810048) | — |
| 6 | 74.5 | 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 862 | +48 | +496 | +366 | `·····▆██▃▃▃▄▂·` | 7 | — | — |
| 7 | 73.8 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 2358 | +60 | +469 | +365 | `▃▂▃▃▃▃▂▂▂█▅▃▃·` | 19 | — | — |
| 8 | 70.4 | 🟡 在降温 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 2379 | +133 | +1144 | +1235 | `···▁▁█▆▄▂▃▃▃▂·` | 9 | — | — |
| 9 | 63.5 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 2085 | +64 | +572 | +1184 | `▅▅█▅█▅▄▃▃▄▅▄▃·` | 16 | — | — |
| 10 | 62.7 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1635 | +127 | +525 | +1110 | `·▁█▇▄▃▃▃▂▂▂▄▃·` | 11 | — | — |
| 11 | 61.5 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2621 | +71 | +466 | +1396 | `▅▄▄█▇▅▃▃▂▃▃▃▂·` | 15 | — | — |
| 12 | 60.4 | 🟡 在降温 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1145 | +45 | +419 | +726 | `·····▅█▄▂▂▂▂▂·` | 7 | — | — |
| 13 | 54.2 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2812 | +14 | +226 | +685 | `▄▃▄▃█▅▃▃▂▃▂▂▂·` | 17 | — | — |
| 14 | 46 | 🔴 先核对 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | Swift | 2140 | +1731 | +2140 | +0 | `········▁·▂▂█·` | 4 | [1](https://news.ycombinator.com/item?id=51027509) | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 44.9 | 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1777 | +37 | +1777 | +0 | `········▁█▃▁▁·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 44.3 | 🔴 先核对 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 1641 | +145 | +1620 | +21 | `··▁▁▁▁▁▁▁█▃▃▂·` | 10 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 42.5 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1402 | +48 | +1191 | +211 | `······▃█▄▂▂▂▁·` | 7 | [302](https://news.ycombinator.com/item?id=50947359) | — |
| 18 | 41.5 | 🔴 先核对 | [qybaihe/skyphone](https://github.com/qybaihe/skyphone) | Rust | 1003 | +159 | +1003 | +0 | `·········▁█▅▃·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 40.6 | 🔴 先核对 | [openai/jillclimb](https://github.com/openai/jillclimb) | Rust | 867 | +60 | +867 | +0 | `··········█▃▂·` | 7 | [1](https://news.ycombinator.com/item?id=50990818) | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 36.5 | 🔴 先核对 | [adhikary97/RingScope](https://github.com/adhikary97/RingScope) | Swift | 439 | +66 | +439 | +0 | `··········█▆▃·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 797 | 30 | 41510 | [nexu-io/opentv](https://github.com/nexu-io/opentv)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic)、[PycKamil/skyfall](https://github.com/PycKamil/skyfall) |
| `rust` | 363 | 30 | 42094 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `mcp` | 353 | 30 | 40421 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `local-first` | 120 | 30 | 15640 | [nexu-io/opentv](https://github.com/nexu-io/opentv)、[PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 28385 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `ai-agents` | 25 | 29982 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `codex` | 25 | 23992 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `windows` | 16 | 18474 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak) |
| `mcp-server` | 16 | 16363 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chen9965/shift](https://github.com/chen9965/shift) |
| `typescript` | 13 | 8070 | [chen9965/shift](https://github.com/chen9965/shift)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `llm` | 11 | 15860 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| `cli` | 11 | 10363 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `ai-agent` | 11 | 8866 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `tauri` | 11 | 8688 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[qybaihe/skyphone](https://github.com/qybaihe/skyphone) |
| `developer-tools` | 11 | 7878 | [chen9965/shift](https://github.com/chen9965/shift)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[JJordan0C/owlr-ai](https://github.com/JJordan0C/owlr-ai) |
| `desktop-app` | 10 | 11322 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**语言分布**：Rust 34 · Python 23 · TypeScript 20 · JavaScript 9 · Java 3 · Swift 3 · Go 2 · C 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 86.9 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2101 | +1400 | +701 | 167 | 2 | Python | MIT | 12-16（7 天前） | 2 天前 |

- **近 14 天每天新增**：`·····▆▅▄▄█▄▃▂·` 0 0 0 0 0 359 342 227 234 536 193 135 75 0
- **势头**：比前 7 天快 2.0 倍，在加速
- **HN**：发过 2 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 84.8 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1402 | +1175 | +227 | 129 | 28 | Rust | MIT | 12-14（9 天前） | 今天 |

- **近 14 天每天新增**：`····▁·▇▇█▆▆▄▅·` 0 0 0 0 1 0 226 226 272 198 189 132 158 0
- **势头**：比前 7 天快 5.2 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. 🆕 [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) · 🟢 窗口内 · 80.6 分

> ✨✨MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 990 | +822 | +168 | 109 | 20 | Python | Apache-2.0 | 12-16（7 天前） | 今天 |

- **近 14 天每天新增**：`····▁▄▃▃▂▄▇▇█·` 0 0 0 0 1 102 65 76 33 89 208 190 226 0
- **势头**：比前 7 天快 4.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://miniskydive.github.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xuliang2024/lowb](https://github.com/xuliang2024/lowb) · 🟢 窗口内 · 79.4 分

> AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT Plus/Pro、Claude、Gemini、Grok、Cursor 有货最低价、90 天价格历史与 170+ API 中转站可用率，内置 AI Agent 采购 CLI。AI subscription & API relay price comparison tracker.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1092 | +744 | +348 | 123 | 3 | TypeScript | — | 12-16（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▅▇█▆▄▂▄▂·` 0 0 0 0 0 143 205 252 171 98 53 118 52 0
- **势头**：比前 7 天快 2.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agent` `ai-pricing` `ai-subscription` `api-relay` `chatgpt` `claude` `claude-code` `cli` `codex` `cursor` `gemini` `grok` `llms-txt` `openai` `price-comparison` `price-tracker` `react` `typescript` `vite`
- **主页**：<https://lowb.cc>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 79.1 分

> Start nano. Stay nano. https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2180 | +728 | +542 | 145 | 35 | Python | Apache-2.0 | 12-04（19 天前） | 今天 |

- **近 14 天每天新增**：`▂▂▄▅▂▂▂▂▂▂▃▆█·` 66 45 115 163 64 54 35 36 37 34 70 240 311 0
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：发过 1 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 74.5 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 862 | +496 | +366 | 37 | 14 | Java | MIT | 12-16（7 天前） | 1 天前 |

- **近 14 天每天新增**：`·····▆██▃▃▃▄▂·` 0 0 0 0 0 159 207 202 59 51 65 78 41 0
- **势头**：比前 7 天快 1.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **主页**：<https://github.com/huizhi-ai>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 73.8 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2358 | +469 | +365 | 260 | 12 | Python | — | 12-04（19 天前） | 1 天前 |

- **近 14 天每天新增**：`▃▂▃▃▃▃▂▂▂█▅▃▃·` 52 42 66 70 51 45 39 20 27 203 109 58 52 0
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟡 在降温 · 70.4 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2379 | +1144 | +1235 | 470 | 25 | TypeScript | Apache-2.0 | 12-14（9 天前） | 今天 |

- **近 14 天每天新增**：`···▁▁█▆▄▂▃▃▃▂·` 0 0 0 4 3 694 534 288 136 215 198 192 115 0
- **势头**：只有前 7 天的 93%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **主页**：<https://open-design.ai/studio/short-drama>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 63.5 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11 and Windows 10, on x64 and ARM64: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2085 | +572 | +1184 | 195 | 18 | Rust | MIT | 12-07（16 天前） | 今天 |

- **近 14 天每天新增**：`▅▅█▅█▅▄▃▃▄▅▄▃·` 155 140 240 157 249 125 118 86 73 92 159 100 62 0
- **势头**：只有前 7 天的 48%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`arm64` `customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-10` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 62.7 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1635 | +525 | +1110 | 195 | 4 | Python | — | 12-13（11 天前） | 5 天前 |

- **近 14 天每天新增**：`·▁█▇▄▃▃▃▂▂▂▄▃·` 0 16 377 311 161 121 124 102 49 62 54 154 104 0
- **势头**：只有前 7 天的 47%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — 一天进了一半以上的 star，但 HN 上没火过
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — 一天进了一半以上的 star，但 HN 上没火过
- [openai/jillclimb](https://github.com/openai/jillclimb) — 一天进了一半以上的 star，但 HN 上没火过
- [adhikary97/RingScope](https://github.com/adhikary97/RingScope) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 483 | 215 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 424 | 122 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 394 | 180 | [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) | [HN](https://news.ycombinator.com/item?id=51026332) |
| 332 | 57 | [Show HN: Free EU stock prices API thanks to EU reg. MiFID II](https://sparcero.com/apis/eu-uk-exchanges/) | [HN](https://news.ycombinator.com/item?id=50987780) |
| 315 | 96 | [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) | [HN](https://news.ycombinator.com/item?id=51022963) |
| 241 | 55 | [Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://mesmer.tools/free-tools/tts-generator) | [HN](https://news.ycombinator.com/item?id=51000025) |
| 232 | 77 | [Show HN: Tiny Camera with Lidar and SLAM for drones and robots](https://mightycamera.com/pro) | [HN](https://news.ycombinator.com/item?id=50939404) |
| 186 | 49 | [Show HN: Supergif – Rethinking GIF compression 38 years later](https://github.com/jordanful/supergif) | [HN](https://news.ycombinator.com/item?id=50950997) |
| 157 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 155 | 15 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 141 | 27 | [Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals](https://github.com/day50-dev/unrefuse) | [HN](https://news.ycombinator.com/item?id=51001491) |
| 92 | 26 | [Show HN: Native macOS Immich App](https://semblense.ricobeck.de) | [HN](https://news.ycombinator.com/item?id=51008514) |
| 88 | 60 | [Show HN: Which way should your coffee lid hole point?](https://suvakov.github.io/vibes/CoffeeCupNavigation/index.html) | [HN](https://news.ycombinator.com/item?id=50952125) |
| 85 | 16 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 84 | 27 | [Show HN: Random Earth – Spin the globe and zoom in on a random place on Earth](https://random.earth/) | [HN](https://news.ycombinator.com/item?id=51008513) |
| 82 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 80 | 26 | [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo) | [HN](https://news.ycombinator.com/item?id=51011192) |
| 74 | 37 | [Show HN: Endless focus music mixed with voices from Apollo 11 Mission Control](https://apollo.rokas.dev/) | [HN](https://news.ycombinator.com/item?id=51006898) |
| 69 | 38 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 69 | 12 | [Show HN: Paraph – Self-hosted Google Docs-style collaboration for Markdown](https://github.com/mr-karan/paraph) | [HN](https://news.ycombinator.com/item?id=51010129) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 12 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 9018★ |
| 84 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 32987★ |
| 87 | [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593) | Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. | 💡 [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) 974★ |
| 120 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 14387★ |
| 287 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1280★ |
| 31 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 2071★ |
| 11 | [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558) | ActionMeshV2 animates a 3D asset by separating its identity from pose and generating compact pose sequences with a video-conditioned motion… | 💡 [facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2) 297★ |
| 18 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 807★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 2552★ |
| 67 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50576★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3890★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 127180★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11646★ |
| 97 | [WorkX: A Privacy-first and Cost-efficient AI Assistant](https://huggingface.co/papers/2612.36899) | WorkX combines on-device and cloud inference for desktop agents, selecting models per turn and using shared context and device optimizations… | 💡 [AMAP-ML/WorkX](https://github.com/AMAP-ML/WorkX) 89★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 96225★ |
| 11 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 6046★ |
| 36 | [BeyondDRC: Stress-Testing LLM Agents Against Human Experts in Analog IC Layout](https://huggingface.co/papers/2612.35410) | A new benchmark evaluates LLM-generated analog circuit layouts beyond basic verification, showing that most passing layouts still degrade un… | 💡 [LiixTT/BeyondDRC](https://github.com/LiixTT/BeyondDRC) 44★ |
| 10 | [SAM 3D Body: Robust Full-Body Human Mesh Recovery](https://huggingface.co/papers/2602.15989) | A promptable 3D human mesh recovery model using a novel parametric representation and encoder-decoder architecture achieves state-of-the-art… | [facebookresearch/sam-3d-body](https://github.com/facebookresearch/sam-3d-body) 4109★ |
| 28 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 8214★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 9 | [glm 5.4](https://huggingface.co/zai-org/GLM-5.4) | text-generation | 638 | 1 |
| 40 | [nvidia nemotron labs dory2.0](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | text-generation | 169 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

_这次没拿到（解析失败：Failed to read JSON: invalid type: null, expected a string at line 1 column…），不代表没有。_

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 69 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 147 | 90 | 61% | 0 天 |
| 🔴 先核对 | 82 | 50 | 60% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 11 | 7 | 63% | 0 天 |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 50 | 25 | 50% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 2026-12-10 | 🚀 爆发 | 2093 | 4160 | 0 | 没起来 |
| [Covex-Code/covex-neuron](https://github.com/Covex-Code/covex-neuron) | 2026-12-10 | 🚀 爆发 | 2677 | 3444 | 0 | 没起来 |
| [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | 2026-12-10 | 🔴 先核对 | 675 | 1009 | 0 | 没起来 |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 2026-12-10 | 🔴 先核对 | 1221 | 3993 | 1 | ✅ 起来了 |
| [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | 2026-12-10 | 🟢 窗口内 | 660 | 2621 | 0 | ✅ 起来了 |
| [facebookresearch/universal-brain](https://github.com/facebookresearch/universal-brain) | 2026-12-10 | 🚀 爆发 | 932 | 1814 | 339 | ✅ 起来了，比 HN 早 0 天 |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 2026-12-10 | 🚀 爆发 | 3726 | 20096 | 529 | ✅ 起来了，比 HN 早 0 天 |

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
