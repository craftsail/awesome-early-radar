# early-radar 选题雷达 · 2026-12-16

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 104 个，细查前 20 个 · 比上次 = 和 2026-12-15 那次比 · 生成于 2026-12-16 11:34 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 0 个 · Show HN ✅ 23 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 6 个 · 🟡 在降温 8 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 5 个
- **今天新出现 1 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 平均每天 +8731，见 [爆发](#爆发)
- **复盘**：🚀 爆发 79/126 · 🔴 先核对 42/68 · 🟡 在降温 0/7 · 🔵 已被发现 5/8 · 💤 不活跃 0/1 · 🟢 窗口内 19/43（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) — Spends your leftover AI tokens while you sleep, turning the…（近 7 天 +1318，比前 7 天快 2.2 倍，在加速）
  - [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) — A Dynamic Island and a glass dock (taskbar replacement) for…（近 7 天 +1281，比前 7 天快 41.3 倍，在加速）
  - [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) — Two paths in one repo: learn quant trading from zero, or tra…（近 7 天 +1140，刚发布一周内）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 30 个（star 合计 27294），代表：[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[PopostAI/popost](https://github.com/PopostAI/popost)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) — 410 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 12920 | 8731 | +7928 | 1.5 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 29230 | 2130 | +1194 | 13.7 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 14401 | 2073 | +548 | 6.9 | [528](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | 8262 | 590 | +1445 | 14 | — | tailremote · lewisorton tailremote · lewis tailremote | The fastest remote desktop. 0.5 MB native host (macOS · Wind… |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 11886 | 1238 | +683 | 9.6 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 7073 | 1220 | +112 | 5.8 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 1584 | 1022 | +880 | 1.5 | [2](https://news.ycombinator.com/item?id=50902613) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 7958 | 775 | +243 | 10.3 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 2275 | 227 | +636 | 10 | — | explainer video · doorlessai explainer video · doorless explainer video | Recreate the visual styles of 100+ viral YouTube 3D & animat… |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 4020 | 612 | +46 | 6.6 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4653 | 580 | +31 | 8 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| 🆕 [lostfnm/hotd0g](https://github.com/lostfnm/hotd0g) | 1537 | 334 | +575 | 4.6 | [2242](https://news.ycombinator.com/item?id=50906571) | hotd0g · lostfnm hotd0g · lost hotd0g |  |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7566 | 536 | +39 | 14.1 | [154](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run Mac apps on Windows in their own windows, with Xcode, iO… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 2834 | 535 | +184 | 5.3 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 3018 | 517 | +86 | 5.8 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 86.2 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 1915 | +129 | +1318 | +597 | `·····█▇▄▅▄▄█▇▂` | 8 | — | — |
| 2 | 85.9 | 🟢 窗口内 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1312 | +166 | +1281 | +31 | `····▁▁▁█▅▄▇▅▇▂` | 9 | — | — |
| 3 | 84.5 | 🟢 窗口内 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1140 | +29 | +1140 | +0 | `········▇█▂▂▂▁` | 4 | — | — |
| 4 | 81.4 | 🟢 窗口内 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 879 | +73 | +879 | +0 | `·········▁█▇▄▁` | 3 | — | — |
| 5 | 80.6 | 🆕 🟢 窗口内 | [anomalyco/baku](https://github.com/anomalyco/baku) | Rust | 824 | +102 | +824 | +0 | `·········█▅▄▄▂` | 7 | — | — |
| 6 | 78.3 | 🟢 窗口内 | [xsser/agx](https://github.com/xsser/agx) | Python | 679 | +44 | +679 | +0 | `·········▇█▆▄▁` | 4 | — | — |
| 7 | 65.9 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2465 | +155 | +726 | +1739 | `···▁▃▇█▃▂▂▂▂▃▁` | 10 | — | — |
| 8 | 64.5 | 🟡 在降温 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 1369 | +27 | +632 | +737 | `···▃▅█▅▅▃▂▄▅▂▁` | 11 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 9 | 61.8 | 🟡 在降温 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1569 | +34 | +483 | +1086 | `▁▂▄▇█▅▃▅▃▃▃▂▂▁` | 13 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 10 | 61 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2230 | +41 | +447 | +1270 | `▃█▅▄▂▂▃▃▂▂▂▂▂▁` | 18 | — | — |
| 11 | 59.9 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1822 | +35 | +399 | +1423 | `·▁·█▆▄▃▂▂▁▂▂▂▁` | 12 | — | — |
| 12 | 59 | 🟡 在降温 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1530 | +17 | +364 | +1166 | `▂▂▁▄█▄▃▂▃▂▂▂▁▁` | 12 | — | — |
| 13 | 54.5 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2933 | +21 | +231 | +578 | `▄▂▄▅█▃▃▂▂▂▃▃▂▁` | 23 | — | — |
| 14 | 50.4 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2480 | +14 | +153 | +540 | `▄█▅▄▇▅▄▃▃▂▂▂▂▁` | 19 | — | — |
| 15 | 42.5 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1213 | +45 | +1197 | +16 | `·····▁▁▁▁▁█▃▂▁` | 8 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 41.8 | 🔴 先核对 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 1080 | +264 | +1068 | +12 | `······▁▁▁▁▂▅█▂` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.3 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 822 | +23 | +822 | +0 | `········▂█▃▂▁▁` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 36.9 | 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 464 | +165 | +464 | +0 | `············█▁` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 26.3 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1523 | +21 | +193 | +864 | `█▇▆█▅▃▃▃▂▂▂▂▂▁` | 15 | [158](https://news.ycombinator.com/item?id=50752625) | — |
| 20 | 20.1 | 🔴 先核对 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 817 | +58 | +817 | +0 | `·········▁█▃▂▁` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 645 | 30 | 35636 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)、[PopostAI/popost](https://github.com/PopostAI/popost) |
| `rust` | 315 | 30 | 40280 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| `mcp` | 278 | 30 | 30527 | [sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `local-first` | 95 | 30 | 9778 | [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 30 | 27294 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[PopostAI/popost](https://github.com/PopostAI/popost)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `ai-agents` | 27 | 24436 | [PopostAI/popost](https://github.com/PopostAI/popost)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `codex` | 27 | 23526 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[PopostAI/popost](https://github.com/PopostAI/popost)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `windows` | 21 | 20895 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[zortos293/XSEmu](https://github.com/zortos293/XSEmu) |
| `agent-skills` | 15 | 14681 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[PopostAI/popost](https://github.com/PopostAI/popost)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `desktop-app` | 14 | 12258 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `open-source` | 13 | 9355 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `llm` | 12 | 9865 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `macos` | 12 | 9154 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[nimbra-mail/desktop](https://github.com/nimbra-mail/desktop) |
| `tauri` | 11 | 7448 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[tshadofr/Leila](https://github.com/tshadofr/Leila) |
| `mcp-server` | 10 | 7279 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[lumtekvn/lumreels](https://github.com/lumtekvn/lumreels) |
| `typescript` | 10 | 5355 | [future-agi/omega](https://github.com/future-agi/omega)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[DominikScholz/walzer](https://github.com/DominikScholz/walzer) |

**语言分布**：Rust 35 · TypeScript 22 · Python 18 · JavaScript 10 · HTML 5 · Go 4 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 86.2 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1915 | +1318 | +597 | 191 | 134 | Rust | MIT | 12-08（8 天前） | 1 天前 |

- **近 14 天每天新增**：`·····█▇▄▅▄▄█▇▂` 0 0 0 0 0 316 281 165 210 133 169 339 274 28
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟢 窗口内 · 85.9 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1312 | +1281 | +31 | 111 | 15 | Rust | MIT | 12-07（9 天前） | 今天 |

- **近 14 天每天新增**：`····▁▁▁█▅▄▇▅▇▂` 0 0 0 0 1 16 14 299 155 143 243 159 251 31
- **势头**：比前 7 天快 41.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) · 🟢 窗口内 · 84.5 分

> Two paths in one repo: learn quant trading from zero, or trade now with a team of AI trading agents (Vibe-Trading, TradingAgents, OpenAI Agents SDK) and GPT-6.3 Astra as the brain. Backtests, a bull vs bear committee, paper and live trading on Alpaca. Works with ChatGPT and Codex.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1140 | +1140 | +0 | 136 | 3 | Python | — | 12-11（4 天前） | 1 天前 |

- **近 14 天每天新增**：`········▇█▂▂▂▁` 0 0 0 0 0 0 0 0 428 492 89 76 52 3
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-trading` `algorithmic-trading` `alpaca` `backtesting` `chatgpt` `codex` `learn-trading` `llm` `multi-agent` `openai` `paper-trading` `python` `quant-trading` `quantitative-finance` `trading-agents` `trading-bot`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟢 窗口内 · 81.4 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 879 | +879 | +0 | 102 | 3 | Python | — | 12-13（3 天前） | 1 天前 |

- **近 14 天每天新增**：`·········▁█▇▄▁` 0 0 0 0 0 0 0 0 0 16 378 311 161 13
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. 🆕 [anomalyco/baku](https://github.com/anomalyco/baku) · 🟢 窗口内 · 80.6 分

> Agent-first headless Blender: warm daemon, CLI + MCP, the bpy API in JavaScript (Psychoscript, no Python)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 824 | +824 | +0 | 48 | 14 | Rust | — | 12-08（7 天前） | 今天 |

- **近 14 天每天新增**：`·········█▅▄▄▂` 0 0 0 0 0 0 0 0 0 311 195 153 137 28
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [xsser/agx](https://github.com/xsser/agx) · 🟢 窗口内 · 78.3 分

> 2x your Antigravity & Gemini quota — Bridge Gemini Web Agent (4 Carbon Deep Think) into Antigravity Subagents, Tailscale HTTPS MCP, Vertex AI SDK & Terminal TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 679 | +679 | +0 | 77 | 0 | Python | MIT | 12-12（4 天前） | 今天 |

- **近 14 天每天新增**：`·········▇█▆▄▁` 0 0 0 0 0 0 0 0 0 191 225 145 110 8
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`antigravity` `cli` `gemini` `mcp-server` `subagents` `tailscale` `tui` `vertex-ai`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟡 在降温 · 65.9 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2465 | +726 | +1739 | 161 | 39 | Rust | MIT | 12-06（10 天前） | 1 天前 |

- **近 14 天每天新增**：`···▁▃▇█▃▂▂▂▂▃▁` 0 0 0 33 250 694 762 178 84 73 85 59 209 38
- **势头**：只有前 7 天的 42%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟡 在降温 · 64.5 分

> Rewrite any repo into a nano one. https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1369 | +632 | +737 | 80 | 20 | Python | Apache-2.0 | 12-04（11 天前） | 1 天前 |

- **近 14 天每天新增**：`···▃▅█▅▅▃▂▄▅▂▁` 0 0 0 82 193 305 157 175 66 45 116 164 64 2
- **势头**：只有前 7 天的 86%，在减速
- **HN**：发过 1 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟡 在降温 · 61.8 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1569 | +483 | +1086 | 87 | 86 | Rust | — | 12-03（13 天前） | 今天 |

- **近 14 天每天新增**：`▁▂▄▇█▅▃▅▃▃▃▂▂▁` 7 27 159 281 321 184 107 161 74 77 77 48 31 15
- **势头**：只有前 7 天的 44%，在减速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟡 在降温 · 61 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2230 | +447 | +1270 | 131 | 4 | Rust | Apache-2.0 | 11-28（18 天前） | 今天 |

- **近 14 天每天新增**：`▃█▅▄▂▂▃▃▂▂▂▂▂▁` 104 471 243 171 96 84 101 155 60 36 71 60 51 14
- **势头**：只有前 7 天的 35%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [future-agi/omega](https://github.com/future-agi/omega) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 410 | 112 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) | [HN](https://news.ycombinator.com/item?id=50838363) |
| 236 | 144 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 224 | 28 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 219 | 144 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 185 | 113 | [Show HN: A logic puzzle game where you guide lasers with mirrors and portals](https://lasergrid.app/?from=rd-hn2) | [HN](https://news.ycombinator.com/item?id=50854572) |
| 174 | 52 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 137 | 53 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 124 | 58 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 117 | 60 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 108 | 54 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 103 | 41 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 102 | 42 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 82 | 50 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 72 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 66 | 15 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 65 | 9 | [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/) | [HN](https://news.ycombinator.com/item?id=50839235) |
| 64 | 77 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 61 | 19 | [Show HN: Muscle.fyi – a 3D atlas of muscles and the exercises that work them](https://muscle.fyi/) | [HN](https://news.ycombinator.com/item?id=50837739) |
| 61 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |
| 59 | 38 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 121 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 12319★ |
| 91 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3364★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 29008★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1533★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 49628★ |
| 198 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1780★ |
| 16 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | 💡 [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 845★ |
| 29 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1350★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9285★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126433★ |
| 83 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 15 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2227★ |
| 20 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94513★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95637★ |
| 58 | [HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Program…](https://huggingface.co/papers/2612.22396) | Video-generation intelligence depends not only on visual fidelity, but on faithful physical dynamics and causal consequences. | 💡 [HiDream-ai/API-World](https://github.com/HiDream-ai/API-World) 41★ |
| 33 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct enables streaming, high-quality, interactive virtual try-on by combining multi-task training with event-guided streaming reinforceme… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 513★ |
| 114 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33646★ |
| 23 | [Internal Safety Collapse in Frontier Large Language Models](https://huggingface.co/papers/2603.23509) | Frontier large language models exhibit Internal Safety Collapse, where they generate harmful content under specific task conditions, reveali… | [wuyoscar/ISC-Bench](https://github.com/wuyoscar/ISC-Bench) 2617★ |
| 48 | [A decoder-only foundation model for time-series forecasting](https://huggingface.co/papers/2310.10688) | A large language model adapted for time-series forecasting achieves near-optimal zero-shot performance on diverse datasets across different… | [google-research/timesfm](https://github.com/google-research/timesfm) 36440★ |
| 162 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20943★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

_这次没有（新上榜 0 个）。_

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 135 | 54 | [MNT Research: AI Policy](https://mntre.com/media/reform_md/2026-12-12-mnt-ai-policy.html) | `practices` | [讨论](https://lobste.rs/s/jtfdpl/mnt_research_ai_policy) |
| 24 | 12 | [NeonTerm - A new terminal emulator for DOS, with support for Unicode](https://luke8086.dev/neonterm/) | `retrocomputing` `unix` | [讨论](https://lobste.rs/s/palqwk/neonterm_new_terminal_emulator_for_dos) |
| 8 | 4 | [Even old CPUs are fast. Stop assuming cryptography is expensive](https://xpil.eu/even-old-cpus-are-fast-stop-assuming-cryptography-is-expensive/) | `cryptography` | [讨论](https://lobste.rs/s/bxzaiy/even_old_cpus_are_fast_stop_assuming) |
| 120 | 50 | [The Apparent End Of The Road For Oracle VirtualBox](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End) | `virtualization` | [讨论](https://lobste.rs/s/wmzyo6/apparent_end_road_for_oracle_virtualbox) |
| 128 | 34 | [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) | `go` | [讨论](https://lobste.rs/s/3dxee8/go_contributions_llm_era) |
| 31 | 1 | [building a query system](https://bal-e.org/speed/krabby/2026/building-a-query-system/) | `compilers` `rust` | [讨论](https://lobste.rs/s/yoxodf/building_query_system) |
| 9 | 9 | [The one ring](https://joeyh.name/blog/entry/the_one_ring/) | `practices` | [讨论](https://lobste.rs/s/yqtvak/one_ring) |
| 42 | 1 | [FreeBSD 15.2](https://www.freebsd.org/releases/15.2R/relnotes/) | `freebsd` `release` | [讨论](https://lobste.rs/s/1djqez/freebsd_15_2) |
| 9 | 1 | [Open Source, Inc: The World's Largest Company Doesn't Even Exist](https://maevyn.codes/open-source-inc) | `finance` `philosophy` | [讨论](https://lobste.rs/s/l8tuyr/open_source_inc_world_s_largest_company) |
| 41 | 8 | [I Already Had OpenSSH](https://it-notes.dragas.net/2026/12/14/i-already-had-openssh/) | `devops` | [讨论](https://lobste.rs/s/ag8brs/i_already_had_openssh) |
| 30 | 9 | [Has TV firmware been optimised to illegitimately pass reviewer tests?](https://www.youtube.com/watch?v=1Lka-hNXP74) | `reversing` `video` | [讨论](https://lobste.rs/s/wagqkp/has_tv_firmware_been_optimised) |
| 1 | 0 | [When OCaml can be "faster" than C in another virtual memory space](https://blog.robur.coop/articles/2026-12-14-mnet-offload.html) | `virtualization` | [讨论](https://lobste.rs/s/pm98lt/when_ocaml_can_be_faster_than_c_another) |
| 1 | 0 | [Rewriting Paperback in Rust, mostly by hand](https://quin.fyi/posts/paperback-rust.html) | `a11y` `ai` `android` `c++` `ios` `programming` `rust` `show` | [讨论](https://lobste.rs/s/vctghw/rewriting_paperback_rust_mostly_by_hand) |
| 15 | 2 | [T+973 by p01](http://www.p01.org/T%2B973/) | `graphics` `javascript` `web` | [讨论](https://lobste.rs/s/dm2el7/t_973_by_p01) |
| 19 | 4 | [PSA: Upcoming changes to default text format in Qt](https://www.qt.io/blog/psa-upcoming-changes-to-default-text-format-in-qt) | `design` `graphics` `security` | [讨论](https://lobste.rs/s/esouei/psa_upcoming_changes_default_text_format) |
| 13 | 6 | [Better Software Conference 2026](https://bettersoftwareconference.com) | `event` `programming` | [讨论](https://lobste.rs/s/0cbxbg/better_software_conference_2026) |
| 5 | 1 | [I built an alternative DB ranking](https://brandur.org/fragments/db-rankings) | `databases` `visualization` | [讨论](https://lobste.rs/s/8g76cz/i_built_alternative_db_ranking) |
| 18 | 2 | [Fast Software Rendered 3D Graphics in an Interpreted Language](https://pointersgonewild.com/2026-12-15-fast-software-rendered-3d-graphics-in-an-interpreted-language/) | `games` `performance` | [讨论](https://lobste.rs/s/byaiiw/fast_software_rendered_3d_graphics) |
| 5 | 1 | [Computing an inverse modulo a power of two](https://www.jeremykun.com/2026/12/15/computing-an-inverse-modulo-a-power-of-two/) | `math` | [讨论](https://lobste.rs/s/cahfpp/computing_inverse_modulo_power_two) |
| 140 | 37 | [No home](https://ethanmarcotte.com/wrote/no-home/) | `privacy` | [讨论](https://lobste.rs/s/ov9kqg/no_home) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 83 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 126 | 79 | 62% | 3 天 |
| 🔴 先核对 | 68 | 42 | 61% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 8 | 5 | 62% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 43 | 19 | 44% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy) | 2026-12-02 | 🚀 爆发 | 5121 | 0 | 0 | 仓库没了 |
| [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | 2026-12-02 | 🚀 爆发 | 1991 | 5430 | 160 | ✅ 起来了 |
| [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | 2026-12-02 | 🟢 窗口内 | 2366 | 3970 | 0 | 没起来 |
| [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | 2026-12-02 | 🟢 窗口内 | 1107 | 2126 | 0 | 没起来 |
| [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) | 2026-12-02 | 🚀 爆发 | 1483 | 0 | 0 | 仓库没了 |
| [mocasus/unprompted](https://github.com/mocasus/unprompted) | 2026-12-02 | 🔴 先核对 | 524 | 733 | 0 | 没起来 |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 2026-12-02 | 🚀 爆发 | 618 | 7566 | 154 | ✅ 起来了，比 HN 早 3 天 |
| [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) | 2026-12-02 | 🚀 爆发 | 791 | 0 | 0 | 仓库没了 |
| [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | 2026-12-02 | 🔴 先核对 | 699 | 11339 | 0 | ✅ 起来了 |
| [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) | 2026-12-02 | 🔴 先核对 | 741 | 1048 | 0 | 没起来 |
| [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) | 2026-12-02 | 🔴 先核对 | 209 | 468 | 0 | 没起来 |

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
