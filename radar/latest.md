# early-radar 选题雷达 · 2026-12-19

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 100 个，细查前 20 个 · 比上次 = 和 2026-12-18 那次比 · 生成于 2026-12-19 04:46 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 5 个 · Show HN ✅ 23 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 9 个 · 🟡 在降温 5 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 5 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 平均每天 +7429，见 [爆发](#爆发)
- **复盘**：🚀 爆发 82/131 · 🔴 先核对 44/72 · 🟡 在降温 0/7 · 🔵 已被发现 6/10 · 💤 不活跃 0/1 · 🟢 窗口内 21/46（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [future-agi/omega](https://github.com/future-agi/omega) — Next-generation open-source framework for long-running, self…（近 7 天 +2007，比前 7 天快 29.5 倍，在加速）
  - [nexu-io/opentv](https://github.com/nexu-io/opentv) — 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh…（近 7 天 +1500，刚发布一周内）
  - [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) — Open-source Nano Banana 3 Agent Skill for true-pixel 2D game…（近 7 天 +1184，比前 7 天快 74.0 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 26151），代表：[danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 504 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 31177 | 7429 | +4351 | 4.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| 🆕 [anthropics/rattle](https://github.com/anthropics/rattle) | 11144 | 7114 | — | 1.6 | [607](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 16386 | 1696 | +705 | 9.7 | [529](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| 🆕 [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 2818 | 1540 | — | 1.8 | [674](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 5768 | 1352 | +776 | 4.3 | [607](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 14167 | 1150 | +748 | 12.3 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 3455 | 911 | +1046 | 3.8 | [36](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Open-source ~17 MB Rust alternative to OpenAI Skydive for Li… |
| 🆕 [stefaniaeth2/uncensored-ai-photo-video-generator](https://github.com/stefaniaeth2/uncensored-ai-photo-video-generator) | 960 | 960 | — | 1 | — | uncensored ai photo video generator · stefaniaeth2 uncensored ai photo video generator | Best AI For Generating Images And Videos For Free. Realistic… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 7981 | 937 | +436 | 8.5 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 4896 | 611 | +823 | 8 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | 2084 | 797 | +383 | 2.6 | — | siri llm · sirillm siri llm | Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型 |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 2500 | 709 | +767 | 3.5 | [4](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| 🆕 [51bodila/101-percent-of-astra-6.3](https://github.com/51bodila/101-percent-of-astra-6.3) | 1058 | 724 | — | 1.5 | — | 101 percent of astra 6 3 · 51bodila 101 percent of astra 6 3 · bodila 101 percent of astra 6 3 | unlock 101% of GPT-6.3 Astra, set up the way OpenAI's engine… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 8409 | 648 | +157 | 13 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 4098 | 442 | +27 | 9.3 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.3 | 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 2075 | +205 | +2007 | +68 | `···▁▁▁▁▂▅██▅▃·` | 8 | — | — |
| 2 | 87.8 | 🟢 窗口内 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 1500 | +343 | +1500 | +0 | `········▁▁█▆▄·` | 4 | — | — |
| 3 | 84.9 | 🟢 窗口内 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1200 | +113 | +1184 | +16 | `······▁█▇▄▃▃▃·` | 6 | — | — |
| 4 | 84.3 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2228 | +69 | +1123 | +1105 | `··█▇▄▅▄▄█▇▅▃▂·` | 10 | — | — |
| 5 | 82.5 | 🟢 窗口内 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1592 | +76 | +964 | +628 | `·▁▁▁█▅▄▇▅▇▄▄▃·` | 11 | — | — |
| 6 | 81.9 | 🆕 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 916 | +264 | +916 | +0 | `··········██▅·` | 2 | [1](https://news.ycombinator.com/item?id=50949600) | — |
| 7 | 80 | 🟢 窗口内 | [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) | Python | 856 | +29 | +784 | +72 | `······▂█▃▃▂▂▁·` | 6 | — | — |
| 8 | 79.8 | 🆕 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 772 | +298 | +772 | +0 | `··········▇██·` | 2 | — | — |
| 9 | 76.2 | 🟢 窗口内 | [xsser/agx](https://github.com/xsser/agx) | Python | 760 | +18 | +570 | +190 | `······▇█▆▄▂▂▂·` | 6 | — | — |
| 10 | 63.6 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2649 | +52 | +580 | +2069 | `▁▃▇█▃▂▂▂▂▃▂▂▁·` | 12 | — | — |
| 11 | 58.8 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2390 | +80 | +358 | +702 | `█▅▄▅▇▃▂▄▃▃▃▄▄·` | 20 | — | — |
| 12 | 56.7 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1908 | +20 | +288 | +1619 | `█▆▄▃▂▂▁▂▂▂▂▁▁·` | 14 | — | — |
| 13 | 55.9 | 🟡 在降温 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1185 | +19 | +266 | +919 | `·····▇█▂▂▂▁▁▁·` | 7 | — | — |
| 14 | 48.8 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2540 | +13 | +130 | +368 | `▅█▆▄▃▃▂▃▂▂▃▃▂·` | 22 | — | — |
| 15 | 42.8 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1367 | +52 | +1250 | +117 | `··▁▁▁▁▁█▃▂▂▂▁·` | 10 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 41.6 | 🔴 先核对 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 1022 | +58 | +1021 | +1 | `······▁█▃▂▂▂▂·` | 8 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.8 | 🔴 先核对 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 895 | +222 | +895 | +0 | `··········▅█▄·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 40.1 | 🆕 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 802 | — | +802 | +0 | `···········▄█·` | 2 | [280](https://news.ycombinator.com/item?id=50947359) | — |
| 19 | 38 | 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 561 | +4 | +561 | +0 | `·········█▂▂▁·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 29.1 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 911 | +17 | +338 | +573 | `·····▂█▃▂▁▂▁▁·` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 700 | 30 | 36927 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)、[future-agi/omega](https://github.com/future-agi/omega) |
| `rust` | 327 | 30 | 43000 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp` | 306 | 30 | 33834 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[future-agi/omega](https://github.com/future-agi/omega) |
| `local-first` | 110 | 30 | 11804 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[pibotspace/PiBot](https://github.com/pibotspace/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 26151 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `codex` | 24 | 22762 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `windows` | 23 | 24674 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) |
| `ai-agents` | 23 | 23410 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[future-agi/omega](https://github.com/future-agi/omega)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `desktop-app` | 14 | 13040 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `agent-skills` | 13 | 12358 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) |
| `macos` | 13 | 10201 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[nimbra-mail/desktop](https://github.com/nimbra-mail/desktop) |
| `mcp-server` | 12 | 9346 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[lumtekvn/lumreels](https://github.com/lumtekvn/lumreels) |
| `llm` | 11 | 11656 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `open-source` | 11 | 9974 | [future-agi/omega](https://github.com/future-agi/omega)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `tauri` | 11 | 7815 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `multi-agent` | 10 | 9167 | [future-agi/omega](https://github.com/future-agi/omega)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) |

**语言分布**：Rust 37 · Python 21 · TypeScript 20 · JavaScript 8 · Go 5 · Java 2 · C# 1 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 91.3 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2075 | +2007 | +68 | 69 | 71 | TypeScript | Apache-2.0 | 12-10（8 天前） | 今天 |

- **近 14 天每天新增**：`···▁▁▁▁▂▅██▅▃·` 0 0 0 12 20 14 22 88 296 567 562 319 175 0
- **势头**：比前 7 天快 29.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟢 窗口内 · 87.8 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1500 | +1500 | +0 | 312 | 37 | TypeScript | Apache-2.0 | 12-14（4 天前） | 今天 |

- **近 14 天每天新增**：`········▁▁█▆▄·` 0 0 0 0 0 0 0 0 4 3 694 534 265 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟢 窗口内 · 84.9 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1200 | +1184 | +16 | 141 | 3 | Python | — | 12-13（6 天前） | 今天 |

- **近 14 天每天新增**：`······▁█▇▄▃▃▃·` 0 0 0 0 0 0 16 377 311 161 122 124 89 0
- **势头**：比前 7 天快 74.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 84.3 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2228 | +1123 | +1105 | 216 | 29 | Rust | MIT | 12-08（10 天前） | 今天 |

- **近 14 天每天新增**：`··█▇▄▅▄▄█▇▅▃▂·` 0 0 316 281 165 210 133 169 339 273 174 105 63 0
- **势头**：和前 7 天差不多
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟢 窗口内 · 82.5 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1592 | +964 | +628 | 147 | 41 | Rust | MIT | 12-07（11 天前） | 今天 |

- **近 14 天每天新增**：`·▁▁▁█▅▄▇▅▇▄▄▃·` 0 1 16 14 299 155 143 241 159 250 127 119 68 0
- **势头**：比前 7 天快 1.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. 🆕 [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 81.9 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 916 | +916 | +0 | 69 | 0 | Python | MIT | 12-16（2 天前） | 今天 |

- **近 14 天每天新增**：`··········██▅·` 0 0 0 0 0 0 0 0 0 0 359 343 214 0
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 1 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) · 🟢 窗口内 · 80 分

> Autonomous multi-agent 0-day vulnerability research system for closed-source, self-hosted software — real deployment, live RCE verification, and full reasoning traces.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 856 | +784 | +72 | 291 | 2 | Python | Apache-2.0 | 12-12（6 天前） | 1 天前 |

- **近 14 天每天新增**：`······▂█▃▃▂▂▁·` 0 0 0 0 0 0 72 427 119 109 55 46 28 0
- **势头**：比前 7 天快 10.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`0day` `ai-penetration-testing` `ai-security` `appsec` `autonomous-agents` `codex` `cybersecurity` `exploit-development` `llm-agents` `multi-agent` `offensive-security` `pentesting` `rce` `red-team` `reverse-engineering` `security` `security-research` `security-tools` `vulnerability-research` `zero-day`
- **主页**：<https://0day-rubbish.com/blog>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. 🆕 [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 79.8 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 772 | +772 | +0 | 34 | 13 | Java | MIT | 12-16（2 天前） | 1 天前 |

- **近 14 天每天新增**：`··········▇██·` 0 0 0 0 0 0 0 0 0 0 236 269 267 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [xsser/agx](https://github.com/xsser/agx) · 🟢 窗口内 · 76.2 分

> 2x your Antigravity & Gemini quota — Bridge Gemini Web Agent (4 Carbon Deep Think) into Antigravity Subagents, Tailscale HTTPS MCP, Vertex AI SDK & Terminal TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 760 | +570 | +190 | 84 | 2 | Python | MIT | 12-12（6 天前） | 1 天前 |

- **近 14 天每天新增**：`······▇█▆▄▂▂▂·` 0 0 0 0 0 0 190 224 145 109 42 33 17 0
- **势头**：比前 7 天快 3.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`antigravity` `cli` `gemini` `mcp-server` `subagents` `tailscale` `tui` `vertex-ai`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟡 在降温 · 63.6 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2649 | +580 | +2069 | 180 | 6 | Rust | MIT | 12-06（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▃▇█▃▂▂▂▂▃▂▂▁·` 33 249 691 761 178 84 73 85 59 207 120 62 47 0
- **势头**：只有前 7 天的 28%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) — 一天进了一半以上的 star，但 HN 上没火过
- [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 504 | 152 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 246 | 82 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 236 | 145 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 231 | 29 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 221 | 146 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 202 | 60 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 137 | 53 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 130 | 62 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 125 | 34 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 119 | 60 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 103 | 41 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 97 | 17 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 80 | 15 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 77 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 67 | 79 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 65 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |
| 64 | 19 | [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/) | [HN](https://news.ycombinator.com/item?id=50936289) |
| 62 | 33 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 56 | 3 | [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake) | [HN](https://news.ycombinator.com/item?id=50890206) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 272 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | 💡 [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 867★ |
| 112 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 13309★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 29959★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3494★ |
| 15 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 222★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50150★ |
| 17 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1356★ |
| 8 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5710★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1736★ |
| 6 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 2135★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126670★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1853★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 40 | [PEAR-Go: Learning to Use Robots Efficiently](https://huggingface.co/papers/2612.29072) | PEAR-Go is an efficient post-training method that improves robot-use agents' success rates while cutting training and inference costs by usi… | 💡 [czg1225/PEAR-Go](https://github.com/czg1225/PEAR-Go) 50★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9464★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1487★ |
| 103 | [What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](https://huggingface.co/papers/2612.11568) | Anticipating the user's immediate focus within assistant replies remains difficult for current LLMs and related methods, though front-loadin… | 💡 [Linxi000/attention-misalignment](https://github.com/Linxi000/attention-misalignment) 57★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95839★ |
| 34 | [REMORY: Learning Residual Memory for Context Compaction](https://huggingface.co/papers/2610.11287) | REMORY enhances long-horizon agent memory by adding learnable soft tokens to textual summaries, improving decision accuracy with minimal con… | [1ring2rta/Remory](https://github.com/1ring2rta/Remory) 1566★ |
| 37 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 104★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 14 | [muse glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | image-text-to-text | 334 | 1 |
| 38 | [relic y2k](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | text-generation | 183 | 1 |
| 43 | [nemochonk nano](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | — | 181 | 1 |
| 44 | [mistral 5 nano basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | — | 163 | 1 |
| 49 | [smolswarm](https://huggingface.co/HuggingFaceSwarms/SmolSwarm-9B) | text-generation | 169 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 149 | 17 | [The irony behind Anna's Archive shutdown](https://carette.xyz/posts/money_vs_justice/) | `culture` | [讨论](https://lobste.rs/s/iqgmqg/irony_behind_anna_s_archive_shutdown) |
| 24 | 7 | [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) | `compilers` `programming` | [讨论](https://lobste.rs/s/22yiyc/three_bugs_anthropic_s_verified_rattle) |
| 27 | 3 | [What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html) | `a11y` | [讨论](https://lobste.rs/s/tqjdmp/what_code_looks_like_when_you_re_blind) |
| 57 | 22 | [The ADHD simulator](https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html) | `cogsci` | [讨论](https://lobste.rs/s/2epvs0/adhd_simulator) |
| 24 | 13 | [Git prepares for its 3.0 release](https://lwn.net/SubscriberLink/1113183/274435b7696666a2/) | `vcs` | [讨论](https://lobste.rs/s/irw4qu/git_prepares_for_its_3_0_release) |
| 201 | 25 | [Magnolia, a free post-quantum CA operated in Europe](https://blog.magnolia-ca.eu/hello/) | `cryptography` `merkle-trees` `web` | [讨论](https://lobste.rs/s/bkiyn5/magnolia_free_post_quantum_ca_operated) |
| 38 | 20 | [Using a Terminal Built in 1983 Showed Me systemd Is Hooking Into bash To Silently Reveal Machine Inf…](https://changelog.complete.org/archives/45354-using-a-terminal-built-in-1983-showed-me-systemd-is-hooking-into-bash-to-silently-reveal-machine-information) | `systemd` | [讨论](https://lobste.rs/s/xqvw36/using_terminal_built_1983_showed_me) |
| 51 | 3 | [8 years with Gleam](https://crowdhailer.me/2026-12-17/8-years-with-gleam/) | `gleam` | [讨论](https://lobste.rs/s/rhejhq/8_years_with_gleam) |
| 17 | 26 | [What are you doing this weekend?](https://lobste.rs/s/rdx7ps) | `ask` `programming` | [讨论](https://lobste.rs/s/rdx7ps/what_are_you_doing_this_weekend) |
| 6 | 0 | [It took me 13 years to build a successor to Excel VBA](https://www.xlwings.org/blog/it-took-me-13-years-to-build-a-vba-successor) | `python` `wasm` | [讨论](https://lobste.rs/s/dwawx9/it_took_me_13_years_build_successor_excel) |
| 13 | 2 | [The resurrection of StaLIN](http://www.call-with-current-continuation.org/articles/resurrection-of-stalin.txt) | `compilers` `lisp` | [讨论](https://lobste.rs/s/09vro8/resurrection_stalin) |
| 4 | 1 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) | `ai` | [讨论](https://lobste.rs/s/l5k7yc/expanding_our_safeguards_on_ai_research) |
| 56 | 23 | [Offpunk, an offline-first command-line browser](https://offpunk.net/index.html) | `browsers` | [讨论](https://lobste.rs/s/q7ksw3/offpunk_offline_first_command_line) |
| 8 | 3 | [I think City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again) | `culture` | [讨论](https://lobste.rs/s/htfge9/i_think_city_wikis_could_make_internet) |
| 3 | 0 | [OpenWrt: Changes to the Security Support Policy](https://forum.openwrt.org/t/openwrt-changes-to-the-security-support-policy/256452) | `security` | [讨论](https://lobste.rs/s/okzh0p/openwrt_changes_security_support_policy) |
| 60 | 14 | [Former VirtualBox Developers Looking At Creating A Fork](https://www.phoronix.com/news/VirtualBox-Fork-Likely) | `linux` `virtualization` | [讨论](https://lobste.rs/s/356p4z/former_virtualbox_developers_looking_at) |
| 10 | 2 | [Shed the Load: How Discord Sheds the Right Traffic When Things Go Wrong](https://discord.com/blog/how-discord-sheds-the-right-traffic-when-things-go-wrong) | `distributed` `performance` | [讨论](https://lobste.rs/s/fqd4br/shed_load_how_discord_sheds_right_traffic) |
| 19 | 2 | [With Zen 6, AMD remains the memory-level parallelism champion](https://lemire.me/blog/2026/12/18/with-zen-6-amd-remains-the-memory-level-parallelism-champion/) | `hardware` `performance` | [讨论](https://lobste.rs/s/oazf8s/with_zen_6_amd_remains_memory_level) |
| 2 | 0 | [What Was AlphaFold?](https://blog.cappnc.org/blog/alphafold-part-two/) | `ai` | [讨论](https://lobste.rs/s/rwmfbm/what_was_alphafold) |
| 41 | 4 | [macOS securityd hands the System keychain master key to any process](https://seriot.ch/security/macos_securityd_system.html) | `mac` `security` | [讨论](https://lobste.rs/s/qfliod/macos_securityd_hands_system_keychain) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 82 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 131 | 82 | 62% | 3 天 |
| 🔴 先核对 | 72 | 44 | 61% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 10 | 6 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 46 | 21 | 45% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4) | 2026-12-05 | 🚀 爆发 | 945 | 1346 | 571 | 没起来 |
| [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | 2026-12-05 | 🔵 已被发现 | 799 | 1598 | 158 | ✅ 起来了 |
| [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | 2026-12-05 | 🔴 先核对 | 486 | 1122 | 0 | ✅ 起来了 |
| [brickpigeonport/LocalSend-Connect](https://github.com/brickpigeonport/LocalSend-Connect) | 2026-12-05 | 🔴 先核对 | 209 | 197 | 0 | 没起来 |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 2026-12-05 | 🚀 爆发 | 6716 | 9483 | 2 | 没起来 |
| [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | 2026-12-05 | 🔴 先核对 | 463 | 0 | 0 | 仓库没了 |
| [openai/mcpfs](https://github.com/openai/mcpfs) | 2026-12-05 | 🔴 先核对 | 441 | 4091 | 140 | ✅ 起来了，比 HN 早 0 天 |
| [rinbayconra1977/mit-institute-free-ai-api](https://github.com/rinbayconra1977/mit-institute-free-ai-api) | 2026-12-05 | 🚀 爆发 | 469 | 0 | 0 | 仓库没了 |
| [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | 2026-12-05 | 🔴 先核对 | 753 | 1297 | 0 | 没起来 |
| [tyr0nsur/Darner](https://github.com/tyr0nsur/Darner) | 2026-12-05 | 🚀 爆发 | 1361 | 0 | 0 | 仓库没了 |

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
