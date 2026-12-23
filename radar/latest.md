# early-radar 选题雷达 · 2026-12-23

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 95 个，细查前 20 个 · 比上次 = 和 2026-12-22 那次比 · 生成于 2026-12-23 05:40 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 0 个 · Show HN ✅ 23 条 · HF 论文 ✅ 20 篇 · Lobsters ❌ 解析失败：Failed to read JSON: invalid type: null, expected a str… · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：Lobsters、复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 7 个 · 🟡 在降温 5 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 7 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [the-shop/mitnc](https://github.com/the-shop/mitnc) 平均每天 +6092，见 [爆发](#爆发)
- **复盘**：🚀 爆发 88/143 · 🔴 先核对 49/80 · 🟡 在降温 0/7 · 🔵 已被发现 7/11 · 💤 不活跃 0/1 · 🟢 窗口内 24/49（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1647，比前 7 天快 4.6 倍，在加速）
  - [nexu-io/opentv](https://github.com/nexu-io/opentv) — 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh…（近 7 天 +1545，比前 7 天快 2.2 倍，在加速）
  - [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) — Free, open-source app store and package manager for Rust app…（近 7 天 +1227，比前 7 天快 1227.0 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 26 个（star 合计 26617），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 511 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 22403 | 6092 | +2106 | 3.7 | [2156](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 31728 | 5662 | +1462 | 5.6 | [814](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 40536 | 4923 | +1591 | 8.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| 🆕 [21ar/open-ui](https://github.com/21ar/open-ui) | 2852 | 1443 | +2381 | 2 | [1](https://news.ycombinator.com/item?id=51007226) | open ui · 21ar open ui · ar open ui | A curated collection of real-world UI interactions, motion p… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 10687 | 1821 | +831 | 5.9 | [727](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 4568 | 409 | +1765 | 11.2 | [409](https://news.ycombinator.com/item?id=51013015) | blood · anomalyco blood · anomaly blood | A stupidly fast language for building anything. |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 19225 | 1403 | +836 | 13.7 | [529](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Run unmodified iOS natively on Android, in an ordinary app.… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 6915 | 914 | +529 | 7.6 | [5](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 7533 | 907 | +380 | 8.3 | [615](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [Bndrwe/bob](https://github.com/Bndrwe/bob) | 3160 | 724 | +271 | 4.4 | [1](https://news.ycombinator.com/item?id=50978105) | bob · bndrwe bob · andrew bob | A 3D modeling, lighting and rendering engine for AI agents.… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 5539 | 707 | +493 | 7.8 | [37](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Open-source ~10-14 MB Rust alternative to OpenAI Skydive for… |
| 🆕 [IA-pour-adultes/ai-best-video-tool](https://github.com/IA-pour-adultes/ai-best-video-tool) | 1938 | 218 | +701 | 8.9 | — | ai best video tool · ia-pour-adultes ai best video tool · hue ai best video tool | Create hot AI photos and videos without all the annoying lim… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 8433 | 672 | +73 | 12.6 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 7833 | 650 | +362 | 12.1 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [khanhduytran0/3uFPSync](https://github.com/khanhduytran0/3uFPSync) | 2053 | 538 | +46 | 3.8 | — | 3ufpsync · khanhduytran0 3ufpsync · duy 3ufpsync | Standalone script to install 3uTools' FairPlay creds to devi… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 88.9 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 2006 | +121 | +1647 | +359 | `······▆▅▄▄█▄▃·` | 6 | [5](https://news.ycombinator.com/item?id=50949600) | — |
| 2 | 88.1 | 🟢 窗口内 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 2246 | +185 | +1545 | +701 | `····▁▁█▆▄▂▃▃▃·` | 8 | — | — |
| 3 | 85.4 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 1228 | +119 | +1227 | +1 | `·····▁·▇▇█▆▆▄·` | 8 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 4 | 81.5 | 🟢 窗口内 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | TypeScript | 1037 | +126 | +891 | +146 | `······▅▇█▆▄▂▄·` | 6 | — | — |
| 5 | 80.6 | 🟢 窗口内 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1100 | +38 | +826 | +274 | `······▅█▄▂▂▂▁·` | 6 | — | — |
| 6 | 77.8 | 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 814 | -40 | +655 | +159 | `······▆██▃▃▃▃·` | 6 | — | — |
| 7 | 73.3 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 2298 | +62 | +448 | +429 | `▅▃▂▃▃▃▃▂▂▂█▅▃·` | 18 | — | — |
| 8 | 71.6 | 🟡 在降温 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 2856 | +173 | +1283 | +1561 | `▁▁▁▂▅██▅▃▄▃▃▃·` | 12 | — | — |
| 9 | 64.3 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 2021 | +104 | +622 | +1368 | `█▅▄▇▅▇▄▄▃▃▃▅▃·` | 15 | — | — |
| 10 | 62.6 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1508 | +135 | +521 | +987 | `··▁█▇▄▃▃▃▂▂▂▃·` | 10 | — | — |
| 11 | 62.1 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2550 | +83 | +497 | +1458 | `▄▅▄▄█▇▅▃▃▂▃▃▃·` | 14 | — | — |
| 12 | 55.9 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2798 | +15 | +268 | +800 | `▇▄▃▄▃█▅▃▃▂▃▂▂·` | 16 | — | — |
| 13 | 47.8 | 🔴 先核对 | [stencil-hq/tern](https://github.com/stencil-hq/tern) | Rust | 2896 | +250 | +2896 | +0 | `·········▂█▄▂·` | 14 | [4](https://news.ycombinator.com/item?id=50975282) | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 44.8 | 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1740 | +52 | +1740 | +0 | `·········▁█▃▁·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 43.8 | 🔴 先核对 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 1497 | +230 | +1480 | +17 | `···▁▁▁▁▁▁▁█▃▃·` | 9 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 43.3 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1354 | +49 | +1354 | +0 | `·······▃█▄▂▂▂·` | 6 | [302](https://news.ycombinator.com/item?id=50947359) | — |
| 17 | 40.4 | 🆕 🔴 先核对 | [qybaihe/skyphone](https://github.com/qybaihe/skyphone) | Rust | 844 | +340 | +844 | +0 | `··········▁█▅·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 40.2 | 🆕 🔴 先核对 | [openai/jillclimb](https://github.com/openai/jillclimb) | Rust | 807 | +202 | +807 | +0 | `···········█▃·` | 6 | [1](https://news.ycombinator.com/item?id=50990818) | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 36.1 | 🆕 🔴 先核对 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | Swift | 409 | — | +409 | +0 | `·········▁·▄█·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 35.5 | 🔴 先核对 | [adhikary97/RingScope](https://github.com/adhikary97/RingScope) | Swift | 373 | +173 | +373 | +0 | `···········█▆·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 741 | 30 | 41607 | [future-agi/omega](https://github.com/future-agi/omega)、[cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 354 | 30 | 44146 | [stencil-hq/tern](https://github.com/stencil-hq/tern)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) |
| `mcp` | 345 | 30 | 41202 | [future-agi/omega](https://github.com/future-agi/omega)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `local-first` | 114 | 30 | 13202 | [nexu-io/opentv](https://github.com/nexu-io/opentv)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[igorsyrbu/openboard](https://github.com/igorsyrbu/openboard) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 26 | 26617 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) |
| `codex` | 24 | 22390 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `ai-agents` | 23 | 31819 | [stencil-hq/tern](https://github.com/stencil-hq/tern)、[future-agi/omega](https://github.com/future-agi/omega)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `windows` | 18 | 19334 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[zortos293/XSEmu](https://github.com/zortos293/XSEmu) |
| `mcp-server` | 16 | 16061 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chen9965/shift](https://github.com/chen9965/shift) |
| `llm` | 13 | 15634 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| `desktop-app` | 13 | 11719 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |
| `tauri` | 13 | 9353 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `macos` | 12 | 10972 | [daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `ai-agent` | 12 | 8655 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `typescript` | 10 | 9296 | [future-agi/omega](https://github.com/future-agi/omega)、[chen9965/shift](https://github.com/chen9965/shift)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `developer-tools` | 10 | 9030 | [stencil-hq/tern](https://github.com/stencil-hq/tern)、[chen9965/shift](https://github.com/chen9965/shift)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |

**语言分布**：Rust 36 · Python 20 · TypeScript 19 · JavaScript 8 · Java 3 · Swift 3 · Go 2 · C 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 88.9 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2006 | +1647 | +359 | 155 | 0 | Python | MIT | 12-16（6 天前） | 1 天前 |

- **近 14 天每天新增**：`······▆▅▄▄█▄▃·` 0 0 0 0 0 0 359 342 227 234 536 193 115 0
- **势头**：比前 7 天快 4.6 倍，在加速
- **HN**：发过 2 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟢 窗口内 · 88.1 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2246 | +1545 | +701 | 449 | 44 | TypeScript | Apache-2.0 | 12-14（8 天前） | 今天 |

- **近 14 天每天新增**：`····▁▁█▆▄▂▃▃▃·` 0 0 0 0 4 3 694 534 290 137 215 198 171 0
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 85.4 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1228 | +1227 | +1 | 110 | 11 | Rust | MIT | 12-14（8 天前） | 今天 |

- **近 14 天每天新增**：`·····▁·▇▇█▆▆▄·` 0 0 0 0 0 1 0 226 227 273 198 189 114 0
- **势头**：比前 7 天快 1227.0 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xuliang2024/lowb](https://github.com/xuliang2024/lowb) · 🟢 窗口内 · 81.5 分

> AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT Plus/Pro、Claude、Gemini、Grok、Cursor 有货最低价、90 天价格历史与 170+ API 中转站可用率，内置 AI Agent 采购 CLI。AI subscription & API relay price comparison tracker.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1037 | +891 | +146 | 122 | 2 | TypeScript | — | 12-16（6 天前） | 今天 |

- **近 14 天每天新增**：`······▅▇█▆▄▂▄·` 0 0 0 0 0 0 146 205 255 171 98 54 108 0
- **势头**：比前 7 天快 6.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agent` `ai-pricing` `ai-subscription` `api-relay` `chatgpt` `claude` `claude-code` `cli` `codex` `cursor` `gemini` `grok` `llms-txt` `openai` `price-comparison` `price-tracker` `react` `typescript` `vite`
- **主页**：<https://lowb.cc>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · 🟢 窗口内 · 80.6 分

> PaperDraw is a harness for drawing the figures and tables of research papers, operated by agents such as Claude Code and Codex

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1100 | +826 | +274 | 62 | 0 | Python | Apache-2.0 | 12-16（6 天前） | 今天 |

- **近 14 天每天新增**：`······▅█▄▂▂▂▁·` 0 0 0 0 0 0 274 452 179 58 60 45 32 0
- **势头**：比前 7 天快 3.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 77.8 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 814 | +655 | +159 | 37 | 14 | Java | MIT | 12-16（6 天前） | 今天 |

- **近 14 天每天新增**：`······▆██▃▃▃▃·` 0 0 0 0 0 0 159 207 202 59 51 65 71 0
- **势头**：比前 7 天快 4.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **主页**：<https://github.com/huizhi-ai>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 73.3 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2298 | +448 | +429 | 250 | 12 | Python | — | 12-04（18 天前） | 今天 |

- **近 14 天每天新增**：`▅▃▂▃▃▃▃▂▂▂█▅▃·` 103 52 42 66 70 51 45 39 20 27 203 109 50 0
- **势头**：和前 7 天差不多
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [future-agi/omega](https://github.com/future-agi/omega) · 🟡 在降温 · 71.6 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2856 | +1283 | +1561 | 98 | 97 | TypeScript | Apache-2.0 | 12-10（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▂▅██▅▃▄▃▃▃·` 20 14 22 87 295 562 561 316 195 236 199 169 168 0
- **势头**：只有前 7 天的 82%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 64.3 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11 and Windows 10, on x64 and ARM64: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2021 | +622 | +1368 | 187 | 20 | Rust | MIT | 12-07（15 天前） | 今天 |

- **近 14 天每天新增**：`█▅▄▇▅▇▄▄▃▃▃▅▃·` 299 155 141 240 157 250 126 118 86 73 92 160 93 0
- **势头**：只有前 7 天的 45%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`arm64` `customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-10` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 62.6 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1508 | +521 | +987 | 170 | 4 | Python | — | 12-13（10 天前） | 4 天前 |

- **近 14 天每天新增**：`··▁█▇▄▃▃▃▂▂▂▃·` 0 0 16 377 311 161 122 124 102 49 62 54 130 0
- **势头**：只有前 7 天的 53%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [stencil-hq/tern](https://github.com/stencil-hq/tern) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — 一天进了一半以上的 star，但 HN 上没火过
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — 一天进了一半以上的 star，但 HN 上没火过
- [openai/jillclimb](https://github.com/openai/jillclimb) — 一天进了一半以上的 star，但 HN 上没火过
- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) — 一天进了一半以上的 star，但 HN 上没火过
- [adhikary97/RingScope](https://github.com/adhikary97/RingScope) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 511 | 166 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 483 | 213 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 424 | 122 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 323 | 56 | [Show HN: Free EU stock prices API thanks to EU reg. MiFID II](https://sparcero.com/apis/eu-uk-exchanges/) | [HN](https://news.ycombinator.com/item?id=50987780) |
| 236 | 54 | [Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://mesmer.tools/free-tools/tts-generator) | [HN](https://news.ycombinator.com/item?id=51000025) |
| 232 | 76 | [Show HN: Tiny Camera with Lidar and SLAM for drones and robots](https://mightycamera.com/pro) | [HN](https://news.ycombinator.com/item?id=50939404) |
| 184 | 49 | [Show HN: Supergif – Rethinking GIF compression 38 years later](https://github.com/jordanful/supergif) | [HN](https://news.ycombinator.com/item?id=50950997) |
| 157 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 155 | 15 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 138 | 25 | [Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals](https://github.com/day50-dev/unrefuse) | [HN](https://news.ycombinator.com/item?id=51001491) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 102 | 20 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 87 | 25 | [Show HN: Native macOS Immich App](https://semblense.ricobeck.de) | [HN](https://news.ycombinator.com/item?id=51008514) |
| 86 | 60 | [Show HN: Which way should your coffee lid hole point?](https://suvakov.github.io/vibes/CoffeeCupNavigation/index.html) | [HN](https://news.ycombinator.com/item?id=50952125) |
| 85 | 16 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 82 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 70 | 35 | [Show HN: Endless focus music mixed with voices from Apollo 11 Mission Control](https://apollo.rokas.dev/) | [HN](https://news.ycombinator.com/item?id=51006898) |
| 69 | 38 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 65 | 18 | [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/) | [HN](https://news.ycombinator.com/item?id=50936289) |
| 62 | 44 | [Show HN: Assert – A new way to review software](https://news.ycombinator.com/item?id=50957838) | [HN](https://news.ycombinator.com/item?id=50957838) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 11 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 8228★ |
| 84 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 32168★ |
| 118 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 14199★ |
| 286 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1264★ |
| 11 | [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558) | ActionMeshV2 animates a 3D asset by separating its identity from pose and generating compact pose sequences with a video-conditioned motion… | 💡 [facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2) 244★ |
| 18 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 749★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 2492★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3847★ |
| 67 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50494★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11613★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 127074★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1782★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 11 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5989★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 96145★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 8158★ |
| 14 | [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://huggingface.co/papers/2612.20556) | Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. | 💡 [vharness/veriDSH](https://github.com/vharness/veriDSH) 246★ |
| 18 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1456★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9623★ |
| 39 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 353★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

_这次没有（新上榜 0 个）。_

## 七、Lobsters 热门

偏硬核的技术话题。

_这次没拿到（解析失败：Failed to read JSON: invalid type: null, expected a string at line 1 column…），不代表没有。_

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 73 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 143 | 88 | 61% | 3 天 |
| 🔴 先核对 | 80 | 49 | 61% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 11 | 7 | 63% | 0 天 |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 49 | 24 | 48% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | 2026-12-09 | 🟢 窗口内 | 613 | 1839 | 5 | ✅ 起来了 |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 2026-12-09 | 🚀 爆发 | 2237 | 4795 | 1 | ✅ 起来了 |
| [bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api) | 2026-12-09 | 🚀 爆发 | 777 | 799 | 0 | 没起来 |
| [google/anneal](https://github.com/google/anneal) | 2026-12-09 | 🔵 已被发现 | 1729 | 4826 | 775 | ✅ 起来了，比 HN 早 0 天 |
| [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | 2026-12-09 | 🔴 先核对 | 1167 | 4095 | 3 | ✅ 起来了 |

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
