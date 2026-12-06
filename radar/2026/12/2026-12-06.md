# early-radar 选题雷达 · 2026-12-06

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 104 个，细查前 20 个 · 比上次 = 和 2026-12-05 那次比 · 生成于 2026-12-06 06:59 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 2 个 · Show HN ✅ 22 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 2 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 8 个 · 🟡 在降温 5 个 · 🔵 已被发现 3 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) 平均每天 +3066，见 [爆发](#爆发)
- **复盘**：🚀 爆发 67/110 · 🔴 先核对 33/52 · 🟡 在降温 0/7 · 🔵 已被发现 3/6 · 💤 不活跃 0/1 · 🟢 窗口内 13/32（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [microsoft/FreeHand](https://github.com/microsoft/FreeHand) — Freehand is an agent harness that leaves the decisions to th…（近 7 天 +2693，比前 7 天快 2693.0 倍，在加速）
  - [rokartur/vsrustium](https://github.com/rokartur/vsrustium) — Visual Studio Code, rebuilt in Rust（近 7 天 +1290，比前 7 天快 645.0 倍，在加速）
  - [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) — Native desktop apps in Rust, rendered on the CPU.（近 7 天 +1267，比前 7 天快 20.8 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 29 个（star 合计 27351），代表：[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：7 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) — 345 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) | 3066 | 3066 | — | 1 | — | larp · gamingwithhomie larp | larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D… |
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 10245 | 2898 | +2084 | 3.5 | [4](https://news.ycombinator.com/item?id=50758319) | forma · wrong-nebula forma · nebula forma | A 1.2 MB pure-Rust rewrite of headless Blender built for AI… |
| [openai/mcpfs](https://github.com/openai/mcpfs) | 1962 | 452 | +1521 | 4.3 | [126](https://news.ycombinator.com/item?id=50773105) | mcpfs · openai mcpfs | MCP Filesystem Tools |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 3883 | 987 | +514 | 3.9 | [3](https://news.ycombinator.com/item?id=50727711) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 7134 | 846 | +418 | 8.4 | — | nvdriver · nvdriver nvdriver |  |
| [rinbayconra1977/mit-institute-free-ai-api](https://github.com/rinbayconra1977/mit-institute-free-ai-api) | 1224 | 735 | +755 | 1.7 | — | mit institute free ai api · rinbayconra1977 mit institute free ai api | Massachusetts Institute of Technology - Institute of AI. Fre… |
| [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | 1206 | 729 | +743 | 1.7 | — | blender ai mcp addon · okimesem1983 blender ai mcp addon | AI assistant and MCP server for Blender: visual chat, scene… |
| 🆕 [open-embodied/deephand](https://github.com/open-embodied/deephand) | 1078 | 99 | +573 | 10.9 | — | deephand · open-embodied deephand | DeepHand: 开源触觉灵巧手平台（UCLA RoMeLa MIDAS Hand 一比一复刻中文社区版）— 直驱低阻… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 6190 | 564 | +295 | 11 | [240](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-… |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 5690 | 524 | +149 | 10.8 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [tyr0nsur/Darner](https://github.com/tyr0nsur/Darner) | 1872 | 166 | +511 | 11.3 | — | darner · tyr0nsur darner | Darner: an emulator for Xbox Series X/S games on Windows PCs… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 4721 | 495 | +124 | 9.5 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | 1658 | 485 | +171 | 3.4 | [5](https://news.ycombinator.com/item?id=50736541) | lyra · luka0x12 lyra · luka lyra | A 326M-parameter decoder-only Transformer trained from scrat… |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 4937 | 467 | +66 | 10.6 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| 🆕 [GTA-Vl-Port-PC/.github](https://github.com/GTA-Vl-Port-PC/.github) | 713 | 427 | — | 1.7 | — | github · gta-vl-port-pc github · gta github | Grand Theft Auto VI takes players into the fictional state o… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 94.8 | 🆕 🟢 窗口内 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | Python | 2694 | +870 | +2693 | +1 | `·▁·····▁▁▅█▅█·` | 18 | [4](https://news.ycombinator.com/item?id=50736745) | — |
| 2 | 86 | 🟢 窗口内 | [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | Rust | 1292 | +88 | +1290 | +2 | `····▁···█▆▄▄▂·` | 10 | — | — |
| 3 | 85.7 | 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1328 | +244 | +1267 | +61 | `·····▁▂▄▄▂▃█▄·` | 7 | — | — |
| 4 | 85.3 | 🟢 窗口内 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2279 | +347 | +1224 | +1055 | `····▁█▄▄▃▃▁▂▄·` | 9 | — | — |
| 5 | 83.4 | 🟢 窗口内 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1535 | +94 | +1043 | +466 | `▂▂▂▂▃▂▃▃█▅▄▃▃·` | 13 | — | — |
| 6 | 82.2 | 🟢 窗口内 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 2716 | +514 | +940 | +514 | `▃▂▂▂▂▁▂▃▃▂▂▁█·` | 18 | — | — |
| 7 | 79.9 | 🟢 窗口内 | [tshadofr/Leila](https://github.com/tshadofr/Leila) | Rust | 808 | +152 | +776 | +32 | `······▂▇█▄▃▆▆·` | 7 | — | — |
| 8 | 76.2 | 🟢 窗口内 | [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | Rust | 573 | +87 | +573 | +0 | `··········██▃·` | 3 | — | — |
| 9 | 66.2 | 🟡 在降温 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2937 | +230 | +750 | +1967 | `▅▆▇█▅▄▄▄▃▃▂▂▅·` | 14 | — | — |
| 10 | 65.4 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2054 | +80 | +693 | +1361 | `····▁█▅▃▂▂▁▂▂·` | 9 | — | — |
| 11 | 62.2 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2014 | +32 | +501 | +1513 | `▁▁▁▁▃▄█▃▂▁▁▂▁·` | 13 | — | — |
| 12 | 60.5 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2316 | +68 | +422 | +1848 | `▄█▅▄▃▃▂▂▂▁▂▁▂·` | 13 | — | — |
| 13 | 55.4 | 🟡 在降温 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1647 | +20 | +253 | +1394 | `···█▃▄▃▂▂▁▁▁▁·` | 12 | — | — |
| 14 | 45.5 | 🔵 已被发现 | [openai/mcpfs](https://github.com/openai/mcpfs) | Rust | 1962 | +1521 | +1962 | +0 | `········▁▁▁▂█·` | 4 | [126](https://news.ycombinator.com/item?id=50773105) | — |
| 15 | 40.9 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 916 | +117 | +916 | +0 | `·······▅█▅▆▆▄·` | 5 | [152](https://news.ycombinator.com/item?id=50752625) | — |
| 16 | 40.5 | 🔵 已被发现 | [finiteloop/truss](https://github.com/finiteloop/truss) | Rust | 850 | +23 | +850 | +0 | `·······█▅▆▄▂▂·` | 6 | [130](https://news.ycombinator.com/item?id=50733838) | — |
| 17 | 38.7 | 🆕 🔴 先核对 | [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | Rust | 631 | +255 | +631 | +0 | `···········█▅·` | 1 | [3](https://news.ycombinator.com/item?id=50762327) | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 27.2 | 🔴 先核对 | [mocasus/unprompted](https://github.com/mocasus/unprompted) | JavaScript | 689 | +30 | +229 | +460 | `······█▁▂▁▂▂▁·` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 21.3 | 🔴 先核对 | [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | — | 1206 | +743 | +1206 | +0 | `···········▆█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |
| 20 | 19.9 | 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 759 | +6 | +759 | +0 | `··········▁█▁·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 699 | 30 | 34014 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `rust` | 265 | 30 | 35032 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Lemxy/WinRust](https://github.com/Lemxy/WinRust)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 230 | 30 | 27944 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `local-first` | 70 | 30 | 10564 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 29 | 27351 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `codex` | 26 | 23783 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `ai-agents` | 21 | 19864 | [microsoft/FreeHand](https://github.com/microsoft/FreeHand)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `windows` | 19 | 19936 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `agent-skills` | 14 | 12627 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `mcp-server` | 13 | 8461 | [21stware/bowel](https://github.com/21stware/bowel)、[okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `developer-tools` | 11 | 5071 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[devvmhq/devvm](https://github.com/devvmhq/devvm) |
| `tauri` | 10 | 11645 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[sol1560/Captae](https://github.com/sol1560/Captae)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `macos` | 10 | 10361 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[21stware/bowel](https://github.com/21stware/bowel) |
| `open-source` | 10 | 6416 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `self-hosted` | 10 | 6348 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[hyscaler/HyScribe](https://github.com/hyscaler/HyScribe) |
| `cursor` | 9 | 9070 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |

**语言分布**：Rust 34 · TypeScript 25 · Python 18 · JavaScript 10 · Go 7 · HTML 4 · C++ 2 · C# 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. 🆕 [microsoft/FreeHand](https://github.com/microsoft/FreeHand) · 🟢 窗口内 · 94.8 分

> Freehand is an agent harness that leaves the decisions to the model: a ~200-word prompt, one bash tool, a context the model edits itself, and a meter for context, cost and time. With frontier models it beats Codex, Claude Code, Gemini CLI, OpenCode, Pi and DeepSeek Harness, scoring highest at the lowest cost in every setting we ran.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2694 | +2693 | +1 | 206 | 71 | Python | MIT | 11-17（18 天前） | 今天 |

- **近 14 天每天新增**：`·▁·····▁▁▅█▅█·` 0 1 0 0 0 0 0 3 5 518 833 482 852 0
- **势头**：比前 7 天快 2693.0 倍，在加速
- **HN**：发过 4 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50736745)）
- **topics**：`agent-harness` `agentopt` `ai-agents` `cli` `coding-agent` `llm-agents` `terminal-agent`
- **主页**：<https://microsoft.github.io/FreeHand/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [rokartur/vsrustium](https://github.com/rokartur/vsrustium) · 🟢 窗口内 · 86 分

> Visual Studio Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1292 | +1290 | +2 | 74 | 54 | Rust | Apache-2.0 | 11-25（10 天前） | 今天 |

- **近 14 天每天新增**：`····▁···█▆▄▄▂·` 0 0 0 0 2 0 0 0 456 352 209 187 86 0
- **势头**：比前 7 天快 645.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 85.7 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1328 | +1267 | +61 | 77 | 9 | Rust | Apache-2.0 | 11-28（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▂▄▄▂▃█▄·` 0 0 0 0 0 11 50 182 176 96 104 475 234 0
- **势头**：比前 7 天快 20.8 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟢 窗口内 · 85.3 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2279 | +1224 | +1055 | 52 | 0 | Rust | AGPL-3.0 | 11-26（9 天前） | 今天 |

- **近 14 天每天新增**：`····▁█▄▄▃▃▁▂▄·` 0 0 0 0 1 739 315 266 259 259 18 107 315 0
- **势头**：比前 7 天快 1.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟢 窗口内 · 83.4 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1535 | +1043 | +466 | 140 | 84 | Rust | GPL-3.0 | 11-22（13 天前） | 今天 |

- **近 14 天每天新增**：`▂▂▂▂▃▂▃▃█▅▄▃▃·` 51 49 55 54 101 73 83 100 383 224 145 100 91 0
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [Lemxy/WinRust](https://github.com/Lemxy/WinRust) · 🟢 窗口内 · 82.2 分

> Windows shell replacement in Rust: taskbar, file manager, NTFS search, task manager, disk cleaner. One installer exe.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2716 | +940 | +514 | 161 | 68 | Rust | Apache-2.0 | 11-17（18 天前） | 2 天前 |

- **近 14 天每天新增**：`▃▂▂▂▂▁▂▃▃▂▂▁█·` 122 90 82 74 58 27 61 128 115 83 60 36 518 0
- **势头**：比前 7 天快 1.8 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [tshadofr/Leila](https://github.com/tshadofr/Leila) · 🟢 窗口内 · 79.9 分

> VI on PC with one click. All the public port work merged with my own, in one launcher.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 808 | +776 | +32 | 90 | 11 | Rust | GPL-3.0 | 11-28（7 天前） | 1 天前 |

- **近 14 天每天新增**：`······▂▇█▄▃▆▆·` 0 0 0 0 0 0 32 177 193 73 51 138 144 0
- **势头**：比前 7 天快 24.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dlss` `emulation` `launcher` `rust` `tauri` `xbox`
- **主页**：<https://discord.gg/5TTPDJ26z>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) · 🟢 窗口内 · 76.2 分

> Lightweight native Discord client for Windows, Linux and macOS, written in Rust. No Electron, no browser engine.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 573 | +573 | +0 | 65 | 113 | Rust | — | 12-02（3 天前） | 今天 |

- **近 14 天每天新增**：`··········██▃·` 0 0 0 0 0 0 0 0 0 0 240 248 85 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`desktop-app` `discord` `discord-client` `egui` `electron-alternative` `lightweight` `linux` `macos` `native-app` `rust` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟡 在降温 · 66.2 分

> KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2937 | +750 | +1967 | 382 | 87 | Rust | MIT | 11-21（14 天前） | 今天 |

- **近 14 天每天新增**：`▅▆▇█▅▄▄▄▃▃▂▂▅·` 234 329 381 419 232 180 192 184 122 109 65 45 225 0
- **势头**：只有前 7 天的 38%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟡 在降温 · 65.4 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2054 | +693 | +1361 | 256 | 6 | Rust | AGPL-3.0 | 11-26（9 天前） | 3 天前 |

- **近 14 天每天新增**：`····▁█▅▃▂▂▁▂▂·` 0 0 0 0 24 843 494 225 126 84 53 127 78 0
- **势头**：只有前 7 天的 51%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) — 一天进了一半以上的 star，但 HN 上没火过
- [mocasus/unprompted](https://github.com/mocasus/unprompted) — 一天进了一半以上的 star，但 HN 上没火过
- [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 345 | 161 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 284 | 93 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 270 | 69 | [Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF](https://playground.archlang.uk/) | [HN](https://news.ycombinator.com/item?id=50706368) |
| 235 | 102 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 214 | 82 | [Show HN: Learn Japanese kanji by understanding their parts](https://p.migdal.pl/kanly/) | [HN](https://news.ycombinator.com/item?id=50690132) |
| 208 | 100 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 187 | 59 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 178 | 71 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 158 | 20 | [Show HN: Scene.p10node – A handbook of camera angles, shots and film technique](https://scene.p10node.org/en) | [HN](https://news.ycombinator.com/item?id=50734761) |
| 150 | 52 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 130 | 41 | [Show HN: Gully Cricket](https://varun.ca/gully-cricket/) | [HN](https://news.ycombinator.com/item?id=50693207) |
| 127 | 47 | [Show HN: Simulating a 1975 dungeon board game to fix its class balance](https://github.com/someben/dungeon-bang) | [HN](https://news.ycombinator.com/item?id=50706875) |
| 109 | 19 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 94 | 80 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |
| 84 | 29 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) | [HN](https://news.ycombinator.com/item?id=50772972) |
| 68 | 39 | [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) | [HN](https://news.ycombinator.com/item?id=50715415) |
| 66 | 29 | [Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit](https://github.com/oxydizer/rediwm) | [HN](https://news.ycombinator.com/item?id=50693390) |
| 58 | 15 | [Show HN: Code like a Viking (Hávamál programming language)](https://joisig.com/code-like-a-viking) | [HN](https://news.ycombinator.com/item?id=50727375) |
| 55 | 42 | [Show HN: Custom X64-86 Operating System Written from Scratch](https://github.com/adriantips/boltossource) | [HN](https://news.ycombinator.com/item?id=50741720) |
| 51 | 33 | [Show HN: Self-hosted Docker image registry. One container, two simple accounts](https://github.com/dellarb/registreasy) | [HN](https://news.ycombinator.com/item?id=50740889) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 184 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 2670★ |
| 176 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 125483★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27194★ |
| 36 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11095★ |
| 79 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 16 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93854★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7325★ |
| 43 | [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018) | A benchmark with three proxy levels evaluates how code agents and omni-reference video models interact in agentic 3D previsualization for co… | 💡 [PrevisWorld/PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) 170★ |
| 49 | [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557) | We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. | 💡 [molinx-ai/Neso](https://github.com/molinx-ai/Neso) 122★ |
| 12 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | 💡 [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 653★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94946★ |
| 16 | [Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099) | A streaming reconstruction model can correct accumulated drift by periodically reprocessing selected keyframes with bidirectional attention… | 💡 [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 688★ |
| 123 | [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428) | Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one ge… | 💡 [GenRender-Hub/Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) 138★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25447★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 70100★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20470★ |
| 129 | [Recurloop Transformer: Superposition Across Depth and Tokens](https://huggingface.co/papers/2612.03907) | Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at… | 💡 [zgcagi/Recurloop](https://github.com/zgcagi/Recurloop) 77★ |
| 45 | [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://huggingface.co/papers/2612.03411) | Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically… | 💡 [NVlabs/USDCraft](https://github.com/NVlabs/USDCraft) 196★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33194★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 37216★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 17 | [looped qwen4](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | — | 194 | 1 |
| 44 | [qwen4 strata](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) | image-text-to-text | 146 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 76 | 24 | [My second-hand 5G router came with a Tailscale backdoor named after me](https://blog.euhe.eu/posts/second-hand-router-backdoor/) | `security` | [讨论](https://lobste.rs/s/zr7ndo/my_second_hand_5g_router_came_with) |
| 35 | 6 | [Minisign 2 is here](https://00f.net/2026/12/04/minisign2/) | `cryptography` | [讨论](https://lobste.rs/s/iczq80/minisign_2_is_here) |
| 13 | 3 | [addEventListener discards duplicates](https://devblogs.microsoft.com/oldnewthing/20261204-32/?p=112926/) | `javascript` `web` | [讨论](https://lobste.rs/s/oxoqmc/addeventlistener_discards_duplicates) |
| 36 | 8 | [Software purpose built for Nix](https://fzakaria.com/2026/12/04/software-purpose-built-for-nix) | `nix` | [讨论](https://lobste.rs/s/9brqxl/software_purpose_built_for_nix) |
| 29 | 0 | [Snapshot tests in Gleam: smarter testing, less work](https://youtu.be/0eosFpn0ywo?is=CDIjpVUtGJiHU2DW) | `gleam` `testing` `video` | [讨论](https://lobste.rs/s/xeds0u/snapshot_tests_gleam_smarter_testing) |
| 22 | 12 | [ASCII Validation from 2.5 to 114 GB/s with SIMD](https://modulovalue.com/blog/vectorizing-ascii-decoding/) | `performance` | [讨论](https://lobste.rs/s/1xfdnt/ascii_validation_from_2_5_114_gb_s_with_simd) |
| 6 | 3 | [NixOS deployment tool Colmena 0.6.0 released](https://discourse.nixos.org/t/colmena-0-6-0-released/81681) | `devops` `nix` | [讨论](https://lobste.rs/s/z7o2fl/nixos_deployment_tool_colmena_0_6_0) |
| 6 | 2 | [Metronomes in JavaScript (2019)](https://meowni.ca/posts/metronomes/) | `javascript` `web` | [讨论](https://lobste.rs/s/kywhgy/metronomes_javascript_2019) |
| 1 | 0 | [Embedded Rust from Scratch](https://rodrigodd.github.io/2026/12/05/rust-embedded-from-scratch.html) | `hardware` `rust` | [讨论](https://lobste.rs/s/m5f4ly/embedded_rust_from_scratch) |
| 1 | 0 | [Aseprite Model Maker 3D](https://puszke.itch.io/asepritemodelmaker) | `art` `games` | [讨论](https://lobste.rs/s/lzzjns/aseprite_model_maker_3d) |
| 9 | 0 | [Capitulation Address: Realise Software for Social Need](https://marewolf.me/posts/draupnir/26/realise-software-for-social-need.html) | `culture` | [讨论](https://lobste.rs/s/0ltzfu/capitulation_address_realise_software) |
| 51 | 30 | [An OS with no threads - The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) | `compsci` `osdev` `rust` | [讨论](https://lobste.rs/s/kr9sku/os_with_no_threads_actor_model) |
| 2 | 1 | [Steam, WebKit and the Road to Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9) | `mac` `retrocomputing` | [讨论](https://lobste.rs/s/wqbkt0/steam_webkit_road_mac_os_9) |
| 27 | 2 | [Package Conflict Management and Build System Documentation](https://ziglang.org/devlog/2026/#2026-12-04) | `zig` | [讨论](https://lobste.rs/s/m0ralg/package_conflict_management_build) |
| 1 | 0 | [Why we fail to build software](https://www.youtube.com/watch?v=vwCx2FraWYg) | `practices` `video` | [讨论](https://lobste.rs/s/q13ncs/why_we_fail_build_software) |
| 13 | 22 | [Easy Anti-Cheat for Linux v2 Brings Fortnite to Linux in Beta](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta) | `security` | [讨论](https://lobste.rs/s/3uef4o/easy_anti_cheat_for_linux_v2_brings) |
| 13 | 8 | [The future of Lume](https://lume.land/blog/posts/lume-4/) | `nodejs` `web` | [讨论](https://lobste.rs/s/nbq8tf/future_lume) |
| 16 | 0 | [luaj, an implementation of Lua for JVM/J2ME](http://luaj.org/luaj/3.0/README.html) | `compilers` `java` `lua` `mobile` | [讨论](https://lobste.rs/s/ynzpcm/luaj_implementation_lua_for_jvm_j2me) |
| 7 | 11 | [Towards Proof of Authorship](https://evancz.dev/towards-proof-of-authorship) | `hardware` `law` `plt` | [讨论](https://lobste.rs/s/emsxni/towards_proof_authorship) |
| 94 | 113 | [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) | `release` | [讨论](https://lobste.rs/s/hfgpx2/rex_is_now_available_everyone) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 113 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 110 | 67 | 60% | — |
| 🔴 先核对 | 52 | 33 | 63% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 6 | 3 | 50% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 32 | 13 | 40% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [ItsNotRexed/Leonida](https://github.com/ItsNotRexed/Leonida) | 2026-11-22 | 🚀 爆发 | 7430 | 0 | 404 | 仓库没了 |
| [R0Y00/Xbox2Windows](https://github.com/R0Y00/Xbox2Windows) | 2026-11-22 | 🚀 爆发 | 1015 | 0 | 0 | 仓库没了 |
| [omonkeyz/xbox-emulator](https://github.com/omonkeyz/xbox-emulator) | 2026-11-22 | 🚀 爆发 | 898 | 1833 | 0 | ✅ 起来了 |
| [opokukopoku/gta-6-pc-release](https://github.com/opokukopoku/gta-6-pc-release) | 2026-11-22 | 🚀 爆发 | 368 | 0 | 0 | 仓库没了 |
| [w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) | 2026-11-22 | 🔴 先核对 | 234 | 860 | 0 | ✅ 起来了 |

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
