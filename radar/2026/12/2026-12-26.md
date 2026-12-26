# early-radar 选题雷达 · 2026-12-26

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 93 个，细查前 20 个 · 比上次 = 和 2026-12-25 那次比 · 生成于 2026-12-26 05:29 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 26 条 · HF 论文 ✅ 20 篇 · Lobsters ❌ 解析失败：Failed to read JSON: invalid type: null, expected a str… · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：Lobsters、复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 6 个 · 🟡 在降温 8 个 · 🔵 已被发现 3 个 · 💤 不活跃 0 个 · 🔴 先核对 3 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 平均每天 +3902，见 [爆发](#爆发)
- **复盘**：🚀 爆发 92/152 · 🔴 先核对 50/84 · 🟡 在降温 0/7 · 🔵 已被发现 7/11 · 💤 不活跃 0/1 · 🟢 窗口内 25/50（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — Lightweight Windows 10/11 live wallpaper engine in Rust — su…（近 7 天 +1876，比前 7 天快 37.5 倍，在加速）
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1216，和前 7 天差不多）
  - [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — Talk to your Android phone: a single-binary Rust CLI that st…（近 7 天 +1165，刚发布一周内）
- **趋势信号**：带 `ai-agents` topic 的新仓库这批里有 26 个（star 合计 32565），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) — 493 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 43806 | 3902 | +881 | 11.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 33308 | 3875 | +271 | 8.6 | [815](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 24806 | 3719 | +544 | 6.7 | [2163](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [yetone/alma](https://github.com/yetone/alma) | 5284 | 3068 | +2967 | 1.7 | — | alma · yetone alma | AI agent harness and the GUI client for herdr on macOS, Wind… |
| 🆕 [fursonek/smooth](https://github.com/fursonek/smooth) | 3373 | 2611 | — | 1.3 | — | smooth · fursonek smooth · szymon smooth | A bar, home panel, Start and window switcher for Windows 11,… |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 12059 | 851 | +2029 | 14.2 | [627](https://news.ycombinator.com/item?id=51013015) | blood · anomalyco blood · anomaly blood | A stupidly fast language for building anything. |
| [cvhris144/uncensored-ai-photo-video-generators](https://github.com/cvhris144/uncensored-ai-photo-video-generators) | 2627 | 1399 | +473 | 1.9 | — | uncensored ai photo video generators · cvhris144 uncensored ai photo video generators | Completely uncensored AI image & video generator for adults… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 11721 | 1323 | +329 | 8.9 | [727](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [21ar/open-ui](https://github.com/21ar/open-ui) | 4728 | 952 | +409 | 5 | [1](https://news.ycombinator.com/item?id=51007226) | open ui · 21ar open ui · ar open ui | A curated collection of real-world UI interactions, motion p… |
| 🆕 [Symbolia-Assurance/hybrid-cls-v2](https://github.com/Symbolia-Assurance/hybrid-cls-v2) | 950 | 827 | — | 1.1 | [2](https://news.ycombinator.com/item?id=51050269) | hybrid cls v2 · symbolia-assurance hybrid cls v2 · symbolia hybrid cls v2 | Efficient KV-Cache & Fast-Weight Prefill for coding and lang… |
| 🆕 [anomalyco/bloodshot](https://github.com/anomalyco/bloodshot) | 761 | 761 | — | 1 | — | bloodshot · anomalyco bloodshot · anomaly bloodshot | A code-first film studio written in Blood |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 8578 | 759 | +349 | 11.3 | [615](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 7862 | 745 | +227 | 10.6 | [5](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| 🆕 [context-dot-dev/blood-browser](https://github.com/context-dot-dev/blood-browser) | 596 | 596 | — | 1 | [10](https://news.ycombinator.com/item?id=51055207) | blood browser · context-dot-dev blood browser | A headless browser written from scratch in Blood: HTML, Mark… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 6387 | 590 | +213 | 10.8 | [38](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Native Rust alternative to OpenAI Skydive (<= 21 MiB) for Li… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 90.4 | 🟢 窗口内 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 1926 | +170 | +1876 | +50 | `▁▁▁▁▁▁▁█▃▃▂▂▂·` | 12 | — | — |
| 2 | 85.2 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 2378 | +156 | +1216 | +1162 | `···▆▅▄▄█▄▃▂▃▃·` | 9 | [5](https://news.ycombinator.com/item?id=50949600) | — |
| 3 | 84.7 | 🟢 窗口内 | [qybaihe/skyphone](https://github.com/qybaihe/skyphone) | Rust | 1165 | +61 | +1165 | +0 | `·······▁█▅▃▂▂·` | 5 | — | — |
| 4 | 84.3 | 🟢 窗口内 | [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 1400 | +146 | +1123 | +277 | `··▁▄▃▃▂▃▆▆█▇▄·` | 9 | — | — |
| 5 | 82.4 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 1684 | +120 | +960 | +724 | `··▁·▇▇█▆▆▄▅▅▄·` | 11 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 6 | 77.6 | 🆕 🟢 窗口内 | [madriztra/Madify](https://github.com/madriztra/Madify) | — | 645 | +74 | +645 | +0 | `········██▄▃▃·` | 4 | — | — |
| 7 | 68.2 | 🟡 在降温 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 2571 | +90 | +914 | +1656 | `·▁▁█▆▄▂▃▃▃▂▂▂·` | 11 | — | — |
| 8 | 63.5 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 2236 | +74 | +569 | +1044 | `█▅█▅▄▃▃▄▆▄▃▄▃·` | 18 | — | — |
| 9 | 63 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1804 | +102 | +542 | +1246 | `█▇▄▃▃▃▂▂▂▄▃▂▃·` | 13 | — | — |
| 10 | 62.1 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2774 | +79 | +496 | +1180 | `▄█▇▅▃▃▂▃▃▃▃▃▂·` | 17 | — | — |
| 11 | 61.1 | 🟡 在降温 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | TypeScript | 1220 | +63 | +449 | +771 | `···▅▇█▆▄▂▄▃▃▃·` | 9 | — | — |
| 12 | 60.8 | 🟡 在降温 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 1063 | +91 | +436 | +627 | `···▆██▃▃▃▄▃▅▃·` | 9 | — | — |
| 13 | 54.6 | 🟡 在降温 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1195 | +25 | +233 | +962 | `···▅█▄▂▂▂▂▂▁▁·` | 9 | — | — |
| 14 | 53.3 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2886 | +52 | +206 | +623 | `▄▃█▅▃▃▂▃▂▂▂▂▃·` | 19 | — | — |
| 15 | 47.9 | 🔴 先核对 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | Swift | 2954 | +230 | +2953 | +1 | `······▁·▂▂█▃▂·` | 6 | [1](https://news.ycombinator.com/item?id=51027509) | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 44.9 | 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1809 | +10 | +1774 | +35 | `······▁█▃▁▁▁▁·` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 41.2 | 🆕 🔵 已被发现 | [thom-heinrich/piratecontextprotocol](https://github.com/thom-heinrich/piratecontextprotocol) | Python | 957 | +159 | +957 | +0 | `·········▇█▅▄·` | 5 | [197](https://news.ycombinator.com/item?id=51012583) | — |
| 18 | 41.1 | 🔴 先核对 | [Sujalx77/Rustyrar](https://github.com/Sujalx77/Rustyrar) | Rust | 937 | +97 | +937 | +0 | `·······▁▁▂█▅▂·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 40.1 | 🔵 已被发现 | [erfanzar/inferrax](https://github.com/erfanzar/inferrax) | Rust | 803 | +88 | +803 | +0 | `·········▁█▅▂·` | 3 | [336](https://news.ycombinator.com/item?id=51022963) | — |
| 20 | 30.4 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1483 | +41 | +436 | +1047 | `····▃█▄▂▂▂▂▁▁·` | 9 | [302](https://news.ycombinator.com/item?id=50947359) | — |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 775 | 30 | 45335 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 378 | 30 | 43171 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `mcp` | 341 | 30 | 40972 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `local-first` | 123 | 30 | 18305 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `ai-agents` | 26 | 32565 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| `claude-code` | 25 | 27126 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) |
| `codex` | 25 | 24616 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[mirabase/mirabase](https://github.com/mirabase/mirabase) |
| `windows` | 16 | 21463 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |
| `mcp-server` | 16 | 17488 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| `developer-tools` | 16 | 11344 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[chen9965/shift](https://github.com/chen9965/shift) |
| `llm` | 13 | 15969 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything)、[Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) |
| `cli` | 12 | 12082 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `macos` | 11 | 11726 | [daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup) |
| `ai-agent` | 11 | 8734 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `desktop-app` | 10 | 13200 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) |
| `typescript` | 10 | 8736 | [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[chen9965/shift](https://github.com/chen9965/shift)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |

**语言分布**：Rust 34 · Python 21 · TypeScript 14 · JavaScript 7 · Swift 4 · Go 3 · Java 3 · HTML 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) · 🟢 窗口内 · 90.4 分

> Lightweight Windows 10/11 live wallpaper engine in Rust — supports Wallpaper Engine scenes, Live2D (Cubism 3/4/5), video, web & apps with low RAM/GPU usage.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1926 | +1876 | +50 | 87 | 24 | Rust | GPL-3.0 | 12-13（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▁▁▁▁█▃▃▂▂▂·` 4 1 9 3 4 7 22 902 320 235 139 120 160 0
- **势头**：比前 7 天快 37.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`animated-wallpaper` `cubism` `desktop-app` `desktop-wallpaper` `directx12` `dx12` `live-wallpaper` `live2d` `rust` `video-wallpaper` `wallpaper` `wallpaper-engine` `webview2` `wgpu` `windows` `windows-11`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 85.2 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2378 | +1216 | +1162 | 198 | 3 | Python | MIT | 12-16（9 天前） | 1 天前 |

- **近 14 天每天新增**：`···▆▅▄▄█▄▃▂▃▃·` 0 0 0 359 342 227 234 536 193 135 89 147 116 0
- **势头**：和前 7 天差不多
- **HN**：发过 2 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [qybaihe/skyphone](https://github.com/qybaihe/skyphone) · 🟢 窗口内 · 84.7 分

> Talk to your Android phone: a single-binary Rust CLI that streams your phone screen to ChatGPT's Skydive realtime computer-use engine over WebRTC and executes voice or text commands in real time.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1165 | +1165 | +0 | 176 | 11 | Rust | MIT | 12-20（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁█▅▃▂▂·` 0 0 0 0 0 0 0 1 553 319 145 96 51 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`adb` `ai-agent` `android` `chatgpt` `cli` `computer-use` `desktop-app` `ios` `mcp` `rust` `scrcpy` `skydive` `tauri` `voice-control` `webrtc`
- **主页**：<https://skyphone.dev>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) · 🟢 窗口内 · 84.3 分

> ✨✨MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1400 | +1123 | +277 | 180 | 81 | Python | Apache-2.0 | 12-16（9 天前） | 今天 |

- **近 14 天每天新增**：`··▁▄▃▃▂▃▆▆█▇▄·` 0 0 1 102 65 76 33 88 208 187 282 253 105 0
- **势头**：比前 7 天快 4.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://miniskydive.github.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 82.4 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1684 | +960 | +724 | 160 | 60 | Rust | MIT | 12-14（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁·▇▇█▆▆▄▅▅▄·` 0 0 1 0 226 225 272 198 189 132 167 173 101 0
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. 🆕 [madriztra/Madify](https://github.com/madriztra/Madify) · 🟢 窗口内 · 77.6 分

> Lightweight web browser for Windows 10 and 11, written in Rust. About 1 MB, with 12 themes, encrypted DNS, ad blocking, and self-closing private tabs.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 645 | +645 | +0 | 35 | 21 | — | — | 12-21（4 天前） | 今天 |

- **近 14 天每天新增**：`········██▄▃▃·` 0 0 0 0 0 0 0 0 221 220 80 57 67 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`adblock` `browser` `browser-app` `chromium` `desktop-app` `dns-over-https` `lightweight` `privacy` `private-browser` `rust` `rust-lang` `themes` `web-browser` `webview2` `win32` `windows` `windows-10` `windows-11` `windows-app` `windows-desktop`
- **主页**：<https://getmadify.github.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟡 在降温 · 68.2 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2571 | +914 | +1656 | 506 | 30 | TypeScript | Apache-2.0 | 12-14（11 天前） | 今天 |

- **近 14 天每天新增**：`·▁▁█▆▄▂▃▃▃▂▂▂·` 0 4 3 693 534 286 136 215 198 192 131 100 78 0
- **势头**：只有前 7 天的 55%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **主页**：<https://open-design.ai/studio/short-drama>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 63.5 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11 and Windows 10, on x64 and ARM64: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2236 | +569 | +1044 | 219 | 21 | Rust | MIT | 12-07（18 天前） | 今天 |

- **近 14 天每天新增**：`█▅█▅▄▃▃▄▆▄▃▄▃·` 240 157 247 124 118 85 73 92 159 100 62 94 62 0
- **势头**：只有前 7 天的 55%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`arm64` `customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-10` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 63 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1804 | +542 | +1246 | 210 | 6 | Python | — | 12-13（13 天前） | 7 天前 |

- **近 14 天每天新增**：`█▇▄▃▃▃▂▂▂▄▃▂▃·` 377 311 161 122 124 102 49 62 54 154 112 71 89 0
- **势头**：只有前 7 天的 43%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟡 在降温 · 62.1 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2774 | +496 | +1180 | 254 | 23 | Rust | MIT | 12-08（17 天前） | 1 天前 |

- **近 14 天每天新增**：`▄█▇▅▃▃▂▃▃▃▃▃▂·` 168 339 272 172 104 73 52 88 101 86 73 79 69 0
- **势头**：只有前 7 天的 42%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [Sujalx77/Rustyrar](https://github.com/Sujalx77/Rustyrar) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 493 | 245 | [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) | [HN](https://news.ycombinator.com/item?id=51026332) |
| 485 | 216 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 336 | 109 | [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) | [HN](https://news.ycombinator.com/item?id=51022963) |
| 334 | 57 | [Show HN: Free EU stock prices API thanks to EU reg. MiFID II](https://sparcero.com/apis/eu-uk-exchanges/) | [HN](https://news.ycombinator.com/item?id=50987780) |
| 297 | 100 | [Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://mackgrenfell.com/berlin-wall) | [HN](https://news.ycombinator.com/item?id=51035998) |
| 269 | 143 | [Show HN: Say Sans – see how English sounds](https://adam.am/saysans/) | [HN](https://news.ycombinator.com/item?id=51028540) |
| 244 | 56 | [Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://mesmer.tools/free-tools/tts-generator) | [HN](https://news.ycombinator.com/item?id=51000025) |
| 197 | 7 | [Show HN: Give any Web-LLM read/write access to your stuff with just a link (PCP)](https://github.com/thom-heinrich/piratecontextprotocol) | [HN](https://news.ycombinator.com/item?id=51012583) |
| 157 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 155 | 15 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 143 | 27 | [Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals](https://github.com/day50-dev/unrefuse) | [HN](https://news.ycombinator.com/item?id=51001491) |
| 98 | 28 | [Show HN: Wikimile: Pokémon Go for Wikipedia](https://wikimile.com/) | [HN](https://news.ycombinator.com/item?id=51034656) |
| 96 | 56 | [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo) | [HN](https://news.ycombinator.com/item?id=51011192) |
| 94 | 27 | [Show HN: Native macOS Immich App](https://semblense.ricobeck.de) | [HN](https://news.ycombinator.com/item?id=51008514) |
| 92 | 68 | [Show HN: Rarewords – How rare is your voacbulary?](https://pzlgames.com/games/rarewords/) | [HN](https://news.ycombinator.com/item?id=51020168) |
| 89 | 30 | [Show HN: Random Earth – Spin the globe and zoom in on a random place on Earth](https://random.earth/) | [HN](https://news.ycombinator.com/item?id=51008513) |
| 83 | 37 | [Show HN: BUSE – Block Devices in Userspace](https://github.com/guilt/buse) | [HN](https://news.ycombinator.com/item?id=51037202) |
| 80 | 52 | [Show HN: Open-source Pixel Art games harness](https://pixelart.studio/) | [HN](https://news.ycombinator.com/item?id=51048456) |
| 77 | 22 | [Show HN: Rejigged - New Designs from Technic sets you already own](https://rejigged.app/) | [HN](https://news.ycombinator.com/item?id=51051252) |
| 76 | 39 | [Show HN: Endless focus music mixed with voices from Apollo 11 Mission Control](https://apollo.rokas.dev/) | [HN](https://news.ycombinator.com/item?id=51006898) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 13 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 9868★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 33342★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 3033★ |
| 92 | [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593) | Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. | [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) 1364★ |
| 120 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 14671★ |
| 290 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1295★ |
| 24 | [PixRenderer: VAE-Free Streaming Generative Reference Rendering](https://huggingface.co/papers/2612.41443) | PixRenderer is a VAE-free streaming generative renderer that uses structure conditioning and direct feature-to-pixel decoding to achieve fas… | 💡 [Enderfga/PixRenderer](https://github.com/Enderfga/PixRenderer) 55★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 127368★ |
| 12 | [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558) | ActionMeshV2 animates a 3D asset by separating its identity from pose and generating compact pose sequences with a video-conditioned motion… | 💡 [facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2) 372★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 18 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 844★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 2592★ |
| 30 | [Sharp Monocular View Synthesis in Less Than a Second](https://huggingface.co/papers/2512.10685) | SHARP synthesizes photorealistic views from a single image using a 3D Gaussian representation, achieving state-of-the-art results with rapid… | [apple/ml-sharp](https://github.com/apple/ml-sharp) 9867★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 96389★ |
| 67 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50663★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3922★ |
| 14 | [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://huggingface.co/papers/2612.06318) | Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. | 💡 [samynhn/LiteCa](https://github.com/samynhn/LiteCa) 409★ |
| 19 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1634★ |
| 15 | [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://huggingface.co/papers/2612.20556) | Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. | 💡 [vharness/veriDSH](https://github.com/vharness/veriDSH) 398★ |
| 28 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 8332★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 19 | [ling 3.3 flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | image-text-to-text | 235 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

_这次没拿到（解析失败：Failed to read JSON: invalid type: null, expected a string at line 1 column…），不代表没有。_

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 76 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 152 | 92 | 60% | 0 天 |
| 🔴 先核对 | 84 | 50 | 59% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 11 | 7 | 63% | 0 天 |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 50 | 25 | 50% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) | 2026-12-12 | 🔴 先核对 | 223 | 11 | 0 | 没起来 |
| [anshpay/simbox](https://github.com/anshpay/simbox) | 2026-12-12 | 🚀 爆发 | 2619 | 3787 | 5 | 没起来 |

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
