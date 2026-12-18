# early-radar 选题雷达 · 2026-12-18

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 101 个，细查前 20 个 · 比上次 = 和 2026-12-17 那次比 · 生成于 2026-12-18 04:54 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 3 个 · Show HN ✅ 24 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 7 个 · 🟡 在降温 5 个 · 🔵 已被发现 0 个 · 💤 不活跃 1 个 · 🔴 先核对 7 个
- **今天新出现 1 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 平均每天 +8377，见 [爆发](#爆发)
- **复盘**：🚀 爆发 82/129 · 🔴 先核对 42/68 · 🟡 在降温 0/7 · 🔵 已被发现 5/9 · 💤 不活跃 0/1 · 🟢 窗口内 21/46（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [future-agi/omega](https://github.com/future-agi/omega) — Next-generation open-source framework for long-running, self…（近 7 天 +1823，比前 7 天快 39.6 倍，在加速）
  - [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) — Spends your leftover AI tokens while you sleep, turning the…（近 7 天 +1187，比前 7 天快 1.2 倍，在加速）
  - [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) — Open-source Nano Banana 3 Agent Skill for true-pixel 2D game…（近 7 天 +1087，刚发布一周内）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 24398），代表：[danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 483 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 26826 | 8377 | +6464 | 3.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 15681 | 1809 | +813 | 8.7 | [528](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 4992 | 1526 | +1580 | 3.3 | [597](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 13419 | 1185 | +809 | 11.3 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | 1701 | 1050 | +1135 | 1.6 | — | siri llm · sirillm siri llm | Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型 |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 2409 | 861 | +1005 | 2.8 | [34](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Open-source ~17 MB Rust alternative to OpenAI Skydive for Li… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 7545 | 1003 | +357 | 7.5 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 1733 | 685 | +840 | 2.5 | [3](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 4073 | 580 | +740 | 7 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 8252 | 688 | +163 | 12 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [nexu-io/opentv](https://github.com/nexu-io/opentv) | 1157 | 329 | +545 | 3.5 | — | opentv · nexu-io opentv · opendesign opentv | 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh… |
| 🆕 [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | 673 | 520 | — | 1.3 | — | paperdraw · xzx34 paperdraw · zixiang paperdraw | PaperDraw is a harness for drawing the figures and tables of… |
| 🆕 [arkanapatrick/AI-Waifu-Generator](https://github.com/arkanapatrick/AI-Waifu-Generator) | 502 | 502 | — | 1 | — | ai waifu generator · arkanapatrick ai waifu generator | AI waifu generator: create an anime girlfriend (or husbando)… |
| 🆕 [anbianpatrick/AI-Manga-Girl-Generator](https://github.com/anbianpatrick/AI-Manga-Girl-Generator) | 495 | 495 | — | 1 | — | ai manga girl generator · anbianpatrick ai manga girl generator · bayu ai manga girl generator | AI manga girl generator: design your own manga or anime hero… |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 4071 | 491 | +16 | 8.3 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 90.1 | 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 1869 | +333 | +1823 | +46 | `····▁▁▁▁▂▅██▅·` | 7 | — | — |
| 2 | 85 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2159 | +106 | +1187 | +972 | `···█▇▄▅▄▄█▇▅▃·` | 9 | — | — |
| 3 | 83.9 | 🟢 窗口内 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1087 | +114 | +1087 | +0 | `·······▁█▇▄▃▃·` | 5 | — | — |
| 4 | 83.7 | 🟢 窗口内 | [anomalyco/baku](https://github.com/anomalyco/baku) | Rust | 1065 | +124 | +1065 | +0 | `·······█▅▄▄▄▄·` | 9 | — | — |
| 5 | 83.3 | 🟢 窗口内 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1516 | +117 | +1031 | +485 | `··▁▁▁█▅▄▇▅▇▄▄·` | 10 | — | — |
| 6 | 79.3 | 🟢 窗口内 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1166 | +12 | +738 | +428 | `······▇█▂▂▂▁▁·` | 6 | — | — |
| 7 | 79.3 | 🟢 窗口内 | [xsser/agx](https://github.com/xsser/agx) | Python | 742 | +32 | +742 | +0 | `·······▇█▆▄▂▂·` | 5 | — | — |
| 8 | 64 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2597 | +66 | +601 | +1996 | `·▁▃▇█▃▂▂▂▂▃▂▂·` | 11 | — | — |
| 9 | 59.8 | 🟡 在降温 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1717 | +58 | +396 | +1287 | `▄▇█▅▃▅▃▃▃▂▂▄▂·` | 15 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 10 | 57.5 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2310 | +49 | +313 | +909 | `█▆▄▃▄▅▃▂▃▃▂▂▂·` | 19 | — | — |
| 11 | 57.4 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1888 | +46 | +310 | +1577 | `·█▆▄▃▂▂▁▂▂▂▂▁·` | 13 | — | — |
| 12 | 53.7 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2978 | +22 | +213 | +531 | `▄▅█▃▃▂▂▂▃▃▂▂▂·` | 25 | — | — |
| 13 | 46.7 | 🔴 先核对 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | Rust | 2409 | +1005 | +2409 | +0 | `··········▂█▅·` | 2 | [34](https://news.ycombinator.com/item?id=50905062) | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 42.7 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1315 | +58 | +1224 | +91 | `···▁▁▁▁▁█▃▂▂▁·` | 9 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 42.3 | 🔴 先核对 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 1157 | +545 | +1157 | +0 | `·········▁▁█▆·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 41.2 | 🔴 先核对 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 964 | +88 | +964 | +0 | `·······▁█▃▂▂▂·` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.4 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 894 | +38 | +843 | +51 | `······▂█▃▂▁▂▁·` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 40.3 | 🆕 🔴 先核对 | [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) | Python | 827 | +51 | +827 | +0 | `·······▂█▃▃▂▂·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 37.9 | 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 557 | +41 | +557 | +0 | `··········█▂▂·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 24.7 | 💤 不活跃 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2527 | +26 | +139 | +423 | `▆▅█▆▄▃▃▂▃▂▂▃▂·` | 21 | — | — |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 672 | 30 | 36562 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 315 | 30 | 44113 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp` | 295 | 30 | 33977 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive) |
| `local-first` | 108 | 30 | 10337 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[pibotspace/PiBot](https://github.com/pibotspace/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 24398 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `codex` | 25 | 24193 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `ai-agents` | 24 | 22717 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[future-agi/omega](https://github.com/future-agi/omega)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `windows` | 22 | 24757 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `desktop-app` | 14 | 12538 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `macos` | 14 | 12366 | [lymvista/DeskDive](https://github.com/lymvista/DeskDive)、[sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `agent-skills` | 12 | 10804 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) |
| `open-source` | 12 | 10148 | [future-agi/omega](https://github.com/future-agi/omega)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `llm` | 11 | 11067 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `tauri` | 11 | 7695 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `typescript` | 10 | 8380 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[future-agi/omega](https://github.com/future-agi/omega)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `mcp-server` | 10 | 7648 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[lumtekvn/lumreels](https://github.com/lumtekvn/lumreels) |

**语言分布**：Rust 38 · TypeScript 22 · Python 20 · JavaScript 8 · Go 3 · Java 2 · C# 1 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 90.1 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1869 | +1823 | +46 | 63 | 67 | TypeScript | Apache-2.0 | 12-10（7 天前） | 今天 |

- **近 14 天每天新增**：`····▁▁▁▁▂▅██▅·` 0 0 0 0 12 20 14 22 89 296 567 563 286 0
- **势头**：比前 7 天快 39.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 85 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2159 | +1187 | +972 | 210 | 45 | Rust | MIT | 12-08（9 天前） | 今天 |

- **近 14 天每天新增**：`···█▇▄▅▄▄█▇▅▃·` 0 0 0 316 281 165 210 133 169 339 273 174 99 0
- **势头**：比前 7 天快 1.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟢 窗口内 · 83.9 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1087 | +1087 | +0 | 126 | 3 | Python | — | 12-13（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁█▇▄▃▃·` 0 0 0 0 0 0 0 16 377 311 161 122 100 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [anomalyco/baku](https://github.com/anomalyco/baku) · 🟢 窗口内 · 83.7 分

> Agent-first headless Blender: warm daemon, CLI + MCP, the bpy API in JavaScript (Psychoscript, no Python)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1065 | +1065 | +0 | 58 | 20 | Rust | — | 12-08（9 天前） | 今天 |

- **近 14 天每天新增**：`·······█▅▄▄▄▄·` 0 0 0 0 0 0 0 311 195 153 137 154 115 0
- **势头**：前 7 天没有新增，这周才开始涨
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟢 窗口内 · 83.3 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1516 | +1031 | +485 | 137 | 25 | Rust | MIT | 12-07（10 天前） | 今天 |

- **近 14 天每天新增**：`··▁▁▁█▅▄▇▅▇▄▄·` 0 0 1 16 14 299 155 143 242 159 250 128 109 0
- **势头**：比前 7 天快 2.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) · 🟢 窗口内 · 79.3 分

> Two paths in one repo: learn quant trading from zero, or trade now with a team of AI trading agents (Vibe-Trading, TradingAgents, OpenAI Agents SDK) and GPT-6.3 Astra as the brain. Backtests, a bull vs bear committee, paper and live trading on Alpaca. Works with ChatGPT and Codex.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1166 | +738 | +428 | 139 | 3 | Python | — | 12-11（6 天前） | 3 天前 |

- **近 14 天每天新增**：`······▇█▂▂▂▁▁·` 0 0 0 0 0 0 428 491 89 76 51 17 14 0
- **势头**：比前 7 天快 1.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-trading` `algorithmic-trading` `alpaca` `backtesting` `chatgpt` `codex` `learn-trading` `llm` `multi-agent` `openai` `paper-trading` `python` `quant-trading` `quantitative-finance` `trading-agents` `trading-bot`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [xsser/agx](https://github.com/xsser/agx) · 🟢 窗口内 · 79.3 分

> 2x your Antigravity & Gemini quota — Bridge Gemini Web Agent (4 Carbon Deep Think) into Antigravity Subagents, Tailscale HTTPS MCP, Vertex AI SDK & Terminal TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 742 | +742 | +0 | 81 | 1 | Python | MIT | 12-12（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▇█▆▄▂▂·` 0 0 0 0 0 0 0 190 224 145 110 42 31 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`antigravity` `cli` `gemini` `mcp-server` `subagents` `tailscale` `tui` `vertex-ai`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟡 在降温 · 64 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2597 | +601 | +1996 | 175 | 45 | Rust | MIT | 12-06（11 天前） | 3 天前 |

- **近 14 天每天新增**：`·▁▃▇█▃▂▂▂▂▃▂▂·` 0 33 249 691 761 178 84 73 85 59 208 120 56 0
- **势头**：只有前 7 天的 30%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟡 在降温 · 59.8 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1717 | +396 | +1287 | 98 | 96 | Rust | — | 12-03（15 天前） | 今天 |

- **近 14 天每天新增**：`▄▇█▅▃▅▃▃▃▂▂▄▂·` 159 281 321 184 107 161 74 77 77 48 31 115 48 0
- **势头**：只有前 7 天的 31%，在减速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟡 在降温 · 57.5 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2310 | +313 | +909 | 138 | 18 | Rust | Apache-2.0 | 11-28（19 天前） | 今天 |

- **近 14 天每天新增**：`█▆▄▃▄▅▃▂▃▃▂▂▂·` 242 171 96 84 101 155 60 36 70 60 51 51 45 0
- **势头**：只有前 7 天的 34%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [lymvista/DeskDive](https://github.com/lymvista/DeskDive) — 一天进了一半以上的 star，但 HN 上没火过
- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [nexu-io/opentv](https://github.com/nexu-io/opentv) — 一天进了一半以上的 star，但 HN 上没火过
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过
- [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 483 | 144 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 236 | 145 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 231 | 28 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 220 | 146 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 200 | 59 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 189 | 113 | [Show HN: A logic puzzle game where you guide lasers with mirrors and portals](https://lasergrid.app/?from=rd-hn2) | [HN](https://news.ycombinator.com/item?id=50854572) |
| 137 | 53 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 129 | 62 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 123 | 34 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 119 | 60 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 103 | 41 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 102 | 42 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 95 | 14 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 67 | 78 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 65 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |
| 62 | 16 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 59 | 38 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |
| 56 | 3 | [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake) | [HN](https://news.ycombinator.com/item?id=50890206) |
| 55 | 16 | [Show HN: QR Torture Lab – 112 simulated QR code stress tests](https://threedollarqrcode.com/qr-print-lab/) | [HN](https://news.ycombinator.com/item?id=50867706) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 124 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 12882★ |
| 95 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3465★ |
| 15 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 132★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50021★ |
| 16 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1293★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 29251★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1690★ |
| 8 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5584★ |
| 190 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1830★ |
| 99 | [What Matters Right Now? Unpacking Attention Misalignment in Multi-Turn Human-AI Interaction](https://huggingface.co/papers/2612.11568) | Anticipating the user's immediate focus within assistant replies remains difficult for current LLMs and related methods, though front-loadin… | 💡 [Linxi000/attention-misalignment](https://github.com/Linxi000/attention-misalignment) 55★ |
| 35 | [REMORY: Learning Residual Memory for Context Compaction](https://huggingface.co/papers/2610.11287) | REMORY enhances long-horizon agent memory by adding learnable soft tokens to textual summaries, improving decision accuracy with minimal con… | [1ring2rta/Remory](https://github.com/1ring2rta/Remory) 1565★ |
| 29 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1451★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126612★ |
| 83 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 238 | [HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Program…](https://huggingface.co/papers/2612.22396) | Video-generation intelligence depends not only on visual fidelity, but on faithful physical dynamics and causal consequences. | 💡 [HiDream-ai/API-World](https://github.com/HiDream-ai/API-World) 254★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9395★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95777★ |
| 35 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 45★ |
| 76 | [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](https://huggingface.co/papers/2612.22951) | JiT-World connects coding agents and a streaming video model through 2D boxes to enable on-demand, persistent, and continuously evolving int… | 💡 [TencentARC/JiT-World](https://github.com/TencentARC/JiT-World) 97★ |
| 23 | [Internal Safety Collapse in Frontier Large Language Models](https://huggingface.co/papers/2603.23509) | Frontier large language models exhibit Internal Safety Collapse, where they generate harmful content under specific task conditions, reveali… | [wuyoscar/ISC-Bench](https://github.com/wuyoscar/ISC-Bench) 2774★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 3 | [nemochonk nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | — | 933 | 1 |
| 16 | [nemochonk flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | — | 355 | 1 |
| 32 | [flito](https://huggingface.co/apple/FLiTo) | image-to-3d | 195 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 110 | 6 | [Magnolia, a free post-quantum CA operated in Europe](https://blog.magnolia-ca.eu/hello/) | `cryptography` `merkle-trees` `web` | [讨论](https://lobste.rs/s/bkiyn5/magnolia_free_post_quantum_ca_operated) |
| 37 | 7 | [Former VirtualBox Developers Looking At Creating A Fork](https://www.phoronix.com/news/VirtualBox-Fork-Likely) | `linux` `virtualization` | [讨论](https://lobste.rs/s/356p4z/former_virtualbox_developers_looking_at) |
| 62 | 0 | [Introducing HTC, The Haskell Typechecker](https://artingh.com/posts/introducing-htc/index.html) | `haskell` | [讨论](https://lobste.rs/s/epyska/introducing_htc_haskell_typechecker) |
| 626 | 112 | [Internet Friends](https://xkcd.com/3338/) | `culture` | [讨论](https://lobste.rs/s/zxir67/internet_friends) |
| 19 | 3 | [Offpunk, an offline-first command-line browser](https://offpunk.net/index.html) | `browsers` | [讨论](https://lobste.rs/s/q7ksw3/offpunk_offline_first_command_line) |
| 31 | 0 | [Devine Lu Linvega - Computers in Amber / Øredev 2026](https://www.youtube.com/watch?v=LctBimd4ewk) | `games` `retrocomputing` `video` | [讨论](https://lobste.rs/s/5dlyjb/devine_lu_linvega_computers_amber_oredev) |
| 64 | 30 | [Feed readers have design issues](https://dynomight.net/feed-readers/) | `design` | [讨论](https://lobste.rs/s/0tev1o/feed_readers_have_design_issues) |
| 197 | 24 | [The end of Anna's Archive](https://annas-archive.gl/) | `culture` | [讨论](https://lobste.rs/s/mpr6jg/end_anna_s_archive) |
| 12 | 0 | [5 years and 100Gb of offline web browsing](https://ploum.net/2026-12-17-5years-offpunk.html) | `browsers` `web` | [讨论](https://lobste.rs/s/fwhrhu/5_years_100gb_offline_web_browsing) |
| 4 | 0 | [Renovate celebrates its 10th anniversary](https://www.mend.io/blog/mend-renovate-10th-anniversary/) | `release` | [讨论](https://lobste.rs/s/u1kntt/renovate_celebrates_its_10th) |
| 6 | 3 | [Advent of Kludge](https://aoeu.us/advent-of-kludge/) | `programming` `satire` `show` | [讨论](https://lobste.rs/s/exmgsj/advent_kludge) |
| 115 | 10 | [Own Your Phone initiative](https://www.ownyourphone.org/) | `android` `hardware` `law` `security` | [讨论](https://lobste.rs/s/m1joiz/own_your_phone_initiative) |
| 48 | 20 | [CVE-2026-145930 "Dirty Wrap": Linux privilege escalation on every kernel from v4.20 (2018) to v7.4-r…](https://seclists.org/oss-sec/2026/q4/1214) | `linux` `security` | [讨论](https://lobste.rs/s/vimp76/cve_2026_145930_dirty_wrap_linux) |
| 12 | 0 | [Technical analysis of the November 2026 security incident](https://1password.com/blog/security-incident-technical-analysis-nov-2026) | `security` | [讨论](https://lobste.rs/s/ww4um6/technical_analysis_november_2026) |
| 6 | 0 | [Go, 256-bit ECC, and Post-Quantum Cryptography](https://go.dev/blog/go-256ecc-pqc) | `cryptography` `go` | [讨论](https://lobste.rs/s/svsxo4/go_256_bit_ecc_post_quantum_cryptography) |
| 59 | 5 | [RIP, Kovacs](https://aphyr.com/posts/432-rip-kovacs) | `culture` `linux` | [讨论](https://lobste.rs/s/ofn27w/rip_kovacs) |
| 5 | 1 | [Mojo v1.3.0](https://mojolang.org/releases/v1.3.0/) | `programming` | [讨论](https://lobste.rs/s/kzymf0/mojo_v1_3_0) |
| 92 | 7 | [Some final thoughts for the students in my grad PL class](https://decomposition.al/blog/2026/12/15/some-final-thoughts-for-the-students-in-my-grad-pl-class/) | `plt` | [讨论](https://lobste.rs/s/hsidpk/some_final_thoughts_for_students_my_grad) |
| 43 | 9 | [X.Org Server 26.1 Released (First Major In Five Years)](https://www.phoronix.com/news/X.Org-Server-26.1) | `linux` | [讨论](https://lobste.rs/s/magmwz/x_org_server_26_1_released_first_major_five) |
| 4 | 0 | [macOS securityd hands the System keychain master key to any process](https://seriot.ch/security/macos_securityd_system.html) | `mac` `security` | [讨论](https://lobste.rs/s/qfliod/macos_securityd_hands_system_keychain) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 85 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 129 | 82 | 63% | 3 天 |
| 🔴 先核对 | 68 | 42 | 61% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 9 | 5 | 55% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 46 | 21 | 45% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | 2026-12-04 | 🟢 窗口内 | 554 | 2310 | 0 | ✅ 起来了 |
| [finiteloop/truss](https://github.com/finiteloop/truss) | 2026-12-04 | 🔵 已被发现 | 735 | 938 | 132 | 没起来 |
| [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) | 2026-12-04 | 🚀 爆发 | 1274 | 3468 | 0 | ✅ 起来了 |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | 2026-12-04 | 🚀 爆发 | 570 | 2028 | 5 | ✅ 起来了 |
| [rokartur/vscrs](https://github.com/rokartur/vscrs) | 2026-12-04 | 🟢 窗口内 | 958 | 12888 | 0 | ✅ 起来了 |
| [tshadofr/Leila](https://github.com/tshadofr/Leila) | 2026-12-04 | 🟢 窗口内 | 527 | 808 | 0 | 没起来 |
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 2026-12-04 | 🚀 爆发 | 5087 | 31505 | 5 | ✅ 起来了 |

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
