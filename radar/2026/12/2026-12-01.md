# early-radar 选题雷达 · 2026-12-01

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 102 个，细查前 20 个 · 比上次 = 和 2026-11-30 那次比 · 生成于 2026-12-01 15:34 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 8 个 · Show HN ✅ 24 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ✅ 5 个

## 今日速览

- **细查 20 个仓库**：🟢 窗口内 11 个 · 🟡 在降温 5 个 · 🔵 已被发现 0 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) 平均每天 +507，见 [爆发](#爆发)
- **复盘**：🚀 爆发 62/97 · 🔴 先核对 27/45 · 🟡 在降温 0/6 · 🔵 已被发现 3/5 · 💤 不活跃 0/1 · 🟢 窗口内 12/27（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [Koimsurai/Arke](https://github.com/Koimsurai/Arke) — A fast, beautiful file explorer for Windows that never makes…（近 7 天 +1851，比前 7 天快 2.9 倍，在加速）
  - [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) — The AI-native screen recorder. Record your screen and talk;…（近 7 天 +1798，比前 7 天快 449.5 倍，在加速）
  - [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) — Native PC port layer for an Xbox Series X/S title: the game'…（近 7 天 +1777，比前 7 天快 6.4 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 29 个（star 合计 32409），代表：[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：6 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — 620 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) | 2412 | 507 | +2010 | 4.8 | — | foxhound · readmet3xt-lab foxhound | Xbox Series compatibility-layer fork tuned for NVIDIA RTX: D… |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | 11328 | 1999 | +1452 | 5.7 | — | victory nvidia · trustno1-coder victory nvidia | VIctory (Xbox Series compatibility layer) tuned for NVIDIA R… |
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | 14662 | 1894 | +190 | 7.7 | [1](https://news.ycombinator.com/item?id=50622253) | victory · marvisak victory · marvis victory | An attempt at running GTA VI on PC |
| 🆕 [Wangdev0/ebti](https://github.com/Wangdev0/ebti) | 1137 | 1137 | — | 1 | — | ebti · wangdev0 ebti · ebti ebti | Open-source market event engine. Solana, Robinhood Chain, an… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 3476 | 709 | +1029 | 4.9 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 8029 | 830 | +267 | 9.7 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | 8954 | 828 | +59 | 10.8 | [49](https://news.ycombinator.com/item?id=44859763) | xcl · xcl-dev xcl · xcl xcl | Xbox Series compatibility layer for Windows - runs console g… |
| 🆕 [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 3018 | 797 | — | 3.8 | [909](https://news.ycombinator.com/item?id=50698903) | nvdriver · quixiai nvdriver · quixi nvdriver |  |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 4433 | 749 | +763 | 5.9 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 4447 | 716 | +608 | 6.2 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 4476 | 706 | +629 | 6.3 | [239](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB)… |
| 🆕 [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) | 1371 | 428 | +697 | 3.2 | — | reims go · nwflower reims go | Portable GPU-accelerated macOS VM launcher for Windows. 在X86… |
| 🆕 [stonemillkeystone33/nsp-box-emulator-x64](https://github.com/stonemillkeystone33/nsp-box-emulator-x64) | 681 | 681 | — | 1 | — | nsp box emulator x64 · stonemillkeystone33 nsp box emulator x64 | NSP Box, NSP Box Download Free Windows x64, NSP Box Pro Port… |
| 🆕 [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 3129 | 382 | +630 | 8.2 | — | 100x engineer skill · deadinternetstudios 100x engineer skill · numbers 100x engineer skill | 100x is a skill by a former Cursor engineer that turns promp… |
| 🆕 [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) | 1295 | 594 | — | 2.2 | — | doom engine windows · kite725 doom engine windows | Free open-source DOOM engine port for Windows with OpenGL, V… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 90.3 | 🆕 🟢 窗口内 | [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | Rust | 2702 | +758 | +1851 | +638 | `▂▃▂▂▂▂▂▂▃▂▅▆█▃` | 22 | — | — |
| 2 | 89.9 | 🟢 窗口内 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 1802 | +277 | +1798 | +4 | `·····▁▁▁▁▃▄█▃▁` | 8 | — | — |
| 3 | 89.8 | 🟢 窗口内 | [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) | Rust | 2053 | +294 | +1777 | +277 | `······▄▂▆█▄▃▃▂` | 7 | — | — |
| 4 | 89.3 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 2344 | +457 | +1705 | +639 | `··▁▂▄▄▃▂▃▄█▇▇▂` | 10 | — | — |
| 5 | 88.9 | 🟢 窗口内 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2435 | +242 | +1651 | +784 | `···▁▄▅▇▇█▅▄▄▄▂` | 9 | — | — |
| 6 | 88 | 🟢 窗口内 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1526 | +111 | +1526 | +0 | `········█▃▄▃▂▁` | 8 | — | — |
| 7 | 84.1 | 🟢 窗口内 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2067 | +167 | +1106 | +961 | `····▂▄█▅▄▃▃▂▂▁` | 8 | — | — |
| 8 | 81.6 | 🟢 窗口内 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 895 | +68 | +895 | +0 | `········▁█▆▃▂▁` | 4 | — | — |
| 9 | 79.2 | 🟢 窗口内 | [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | JavaScript | 732 | +65 | +732 | +0 | `·······█▆▃▂▃▂▁` | 6 | — | — |
| 10 | 78.6 | 🟢 窗口内 | [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | Python | 696 | +38 | +696 | +0 | `·······▂█▅▃▃▂▁` | 6 | — | — |
| 11 | 74.3 | 🟢 窗口内 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat) | C++ | 940 | +54 | +489 | +451 | `····▆█▇▇▅▄▃▃▃▂` | 8 | — | — |
| 12 | 69.3 | 🟡 在降温 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | Python | 2988 | +107 | +1019 | +1938 | `▁▁▁▁█▆▄▄▂▂▂▂▂▁` | 14 | [1](https://news.ycombinator.com/item?id=50655803) | — |
| 13 | 62.4 | 🟡 在降温 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1344 | +87 | +514 | +830 | `··██▆▇▆▅▄▃▃▄▃▂` | 11 | — | — |
| 14 | 62 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 1974 | +181 | +492 | +1402 | `▂█▇▅▇▃▃▃▃▂▂▂▄▂` | 14 | — | — |
| 15 | 57 | 🟡 在降温 | [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | Rust | 946 | +53 | +299 | +647 | `····▄█▃▃▂▂▁▂▂▁` | 8 | — | — |
| 16 | 51.9 | 🟡 在降温 | [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2943 | +45 | +178 | +368 | `█▇▅▅▄▅▅▂▄▃▄▃▄▂` | 24 | — | — |
| 17 | 44.4 | 🔴 先核对 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 1636 | +284 | +1636 | +0 | `·········▁█▅▃▁` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 43.5 | 🔴 先核对 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 1418 | +358 | +1418 | +0 | `·········▁█▄▄▂` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 21.4 | 🆕 🔴 先核对 | [flux-3073/lua-code-formatter-windows](https://github.com/flux-3073/lua-code-formatter-windows) | Rust | 1252 | — | +1252 | +0 | `···········▃█▄` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |
| 20 | 21.4 | 🆕 🔴 先核对 | [rust504/pc-game-save-backup-manager](https://github.com/rust504/pc-game-save-backup-manager) | Rust | 1243 | — | +1243 | +0 | `···········▃█▃` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 722 | 30 | 40303 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `rust` | 256 | 30 | 39567 | [Koimsurai/Arke](https://github.com/Koimsurai/Arke)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| `mcp` | 200 | 30 | 26300 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `local-first` | 67 | 30 | 10197 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[JimLiu/open-artifact](https://github.com/JimLiu/open-artifact) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 29 | 32409 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |
| `windows` | 23 | 27964 | [Koimsurai/Arke](https://github.com/Koimsurai/Arke)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| `ai-agents` | 22 | 23093 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `codex` | 21 | 19880 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `agent-skills` | 12 | 12255 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `llm` | 11 | 12851 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `open-source` | 11 | 9927 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[flux-3073/lua-code-formatter-windows](https://github.com/flux-3073/lua-code-formatter-windows) |
| `mcp-server` | 11 | 8292 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[21stware/bowel](https://github.com/21stware/bowel)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `macos` | 10 | 10257 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `self-hosted` | 10 | 5404 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[DuskBotAI/duskbot](https://github.com/DuskBotAI/duskbot) |
| `developer-tools` | 10 | 5194 | [flux-3073/lua-code-formatter-windows](https://github.com/flux-3073/lua-code-formatter-windows)、[alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[devvmhq/devvm](https://github.com/devvmhq/devvm) |
| `typescript` | 9 | 5806 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[meshy-dev/ThreeRT](https://github.com/meshy-dev/ThreeRT) |

**语言分布**：Rust 33 · TypeScript 24 · Python 19 · JavaScript 11 · Go 6 · HTML 5 · C# 1 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. 🆕 [Koimsurai/Arke](https://github.com/Koimsurai/Arke) · 🟢 窗口内 · 90.3 分

> A fast, beautiful file explorer for Windows that never makes you wait. Built with Rust and GPUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2702 | +1851 | +638 | 136 | 200 | Rust | AGPL-3.0 | 11-08（22 天前） | 今天 |

- **近 14 天每天新增**：`▂▃▂▂▂▂▂▂▃▂▅▆█▃` 42 126 100 89 108 92 81 100 159 107 287 445 572 181
- **势头**：比前 7 天快 2.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`file-explorer` `file-manager` `gpui` `rust` `windows` `windows-11`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) · 🟢 窗口内 · 89.9 分

> The AI-native screen recorder. Record your screen and talk; the people you share it with and your AI agents both get it.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1802 | +1798 | +4 | 4257 | 159 | Rust | Apache-2.0 | 11-22（8 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▁▁▁▃▄█▃▁` 0 0 0 0 0 1 3 17 22 229 352 901 224 53
- **势头**：比前 7 天快 449.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-readable` `ai-agents` `arec` `claude-code` `codex` `cursor` `local-first` `macos` `privacy` `rust` `screen-recorder` `screen-recording` `tauri` `transcription` `typescript` `windows`
- **主页**：<https://clipy.online>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) · 🟢 窗口内 · 89.8 分

> Native PC port layer for an Xbox Series X|S title: the game's x64 code runs on your CPU and its RDNA2 GPU code is recompiled for your graphics card. Bring your own files.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2053 | +1777 | +277 | 277 | 16 | Rust | — | 11-24（7 天前） | 今天 |

- **近 14 天每天新增**：`······▄▂▆█▄▃▃▂` 0 0 0 0 0 0 277 78 399 617 236 139 205 103
- **势头**：比前 7 天快 6.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`amd` `compatibility-layer` `d3d12` `directx12` `dxil` `game-port` `native-port` `nvidia` `pc-port` `rust` `shader-recompiler` `shader-translation` `victory` `windows` `xbox` `xbox-series-s` `xbox-series-x`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 89.3 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2344 | +1705 | +639 | 218 | 4 | JavaScript | MIT | 11-21（10 天前） | 3 天前 |

- **近 14 天每天新增**：`··▁▂▄▄▃▂▃▄█▇▇▂` 0 0 28 84 171 219 137 93 122 192 457 384 365 92
- **势头**：比前 7 天快 2.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟢 窗口内 · 88.9 分

> KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2435 | +1651 | +784 | 335 | 89 | Rust | MIT | 11-21（9 天前） | 今天 |

- **近 14 天每天新增**：`···▁▄▅▇▇█▅▄▄▄▂` 0 0 0 17 203 234 330 383 419 232 181 193 185 58
- **势头**：比前 7 天快 2.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [zortos293/XSEmu](https://github.com/zortos293/XSEmu) · 🟢 窗口内 · 88 分

> Experimental Xbox Series X|S (GDK) title runner for Windows, built on the XCL translation layer: D3D12.X to D3D12, RDNA2 shaders to DXIL.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1526 | +1526 | +0 | 111 | 53 | Rust | GPL-3.0 | 11-23（8 天前） | 今天 |

- **近 14 天每天新增**：`········█▃▄▃▂▁` 0 0 0 0 0 0 0 0 754 175 274 207 95 21
- **势头**：前 7 天没有新增，这周才开始涨
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`compatibility-layer` `d3d12` `dxil` `emulator` `gdk` `hlsl` `rdna2` `rust` `shader-recompiler` `windows` `xbox` `xbox-series`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟢 窗口内 · 84.1 分

> Native YouTube client for Windows in Rust, with SponsorBlock, DeArrow and Return YouTube Dislike built in

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2067 | +1106 | +961 | 206 | 97 | Rust | MIT | 11-22（8 天前） | 今天 |

- **近 14 天每天新增**：`····▂▄█▅▄▃▃▂▂▁` 0 0 0 0 46 287 628 335 252 136 135 80 131 37
- **势头**：比前 7 天快 1.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [dazacode/vilauncher](https://github.com/dazacode/vilauncher) · 🟢 窗口内 · 81.6 分

> VILauncher: install, update and play community game projects. You bring your own game build.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 895 | +895 | +0 | 96 | 22 | Rust | GPL-3.0 | 11-27（4 天前） | 今天 |

- **近 14 天每天新增**：`········▁█▆▃▂▁` 0 0 0 0 0 0 0 0 21 399 304 98 60 13
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`game-tools` `gta` `launcher` `rockstar` `rockstar-games` `rockstargames` `rust` `tauri` `windows`
- **主页**：<https://fluxer.gg/U4KIVqnB>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) · 🟢 窗口内 · 79.2 分

> Inkworks: an agent skill for interactive 3D how-it-works pages drawn like an engineering sheet.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 732 | +732 | +0 | 89 | 1 | JavaScript | MIT | 11-25（6 天前） | 6 天前 |

- **近 14 天每天新增**：`·······█▆▃▂▃▂▁` 0 0 0 0 0 0 0 293 189 66 41 78 45 20
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `agent-skills` `claude-code` `education` `explainer` `threejs`
- **主页**：<https://x.com/exploraX_>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) · 🟢 窗口内 · 78.6 分

> Experimental Xbox Series compatibility runtime for Windows x64, built in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 696 | +696 | +0 | 142 | 28 | Python | GPL-3.0 | 11-24（6 天前） | 2 天前 |

- **近 14 天每天新增**：`·······▂█▅▃▃▂▁` 0 0 0 0 0 0 0 37 308 162 69 76 41 3
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [sol1560/Captae](https://github.com/sol1560/Captae) — 一天进了一半以上的 star，但 HN 上没火过
- [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) — 一天进了一半以上的 star，但 HN 上没火过
- [flux-3073/lua-code-formatter-windows](https://github.com/flux-3073/lua-code-formatter-windows) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%
- [rust504/pc-game-save-backup-manager](https://github.com/rust504/pc-game-save-backup-manager) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 620 | 185 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 430 | 149 | [Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) | [HN](https://news.ycombinator.com/item?id=50667726) |
| 358 | 80 | [Show HN: Old Nvidia and ATI tech demos, running again in the browser](https://gpu-demo-gallery.pages.dev/) | [HN](https://news.ycombinator.com/item?id=50638503) |
| 313 | 122 | [Show HN: I wrote an entire Vim manual over 4 years](http://themouseless.dev/vim/) | [HN](https://news.ycombinator.com/item?id=50655868) |
| 262 | 59 | [Show HN: Fuck_data_brokers.py](https://github.com/gary23w/f-ck_data_brokers) | [HN](https://news.ycombinator.com/item?id=50658191) |
| 190 | 76 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 183 | 87 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 180 | 51 | [Show HN: DragDropMath – Learn math by feel](https://dragdropmath.com/) | [HN](https://news.ycombinator.com/item?id=50669673) |
| 158 | 23 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 155 | 34 | [Show HN: Three Linux VMs in a browser tab, each running a different browser](https://michidk.github.io/sidebyside/) | [HN](https://news.ycombinator.com/item?id=50656036) |
| 129 | 72 | [Show HN: Olumino, a Markdown notes and spaced repetition app](https://olumino.app) | [HN](https://news.ycombinator.com/item?id=50651099) |
| 125 | 107 | [Show HN: Analysis of Hacker News predictions since 2008](https://hnpredictions.com/) | [HN](https://news.ycombinator.com/item?id=50633531) |
| 115 | 40 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 111 | 22 | [Show HN: Mason – A lightweight Postgres read-replica, built on columnar storage](https://masondata.ai/) | [HN](https://news.ycombinator.com/item?id=50630294) |
| 102 | 16 | [Show HN: Understanding FAT16 – an interactive filesystem explainer](https://fat16.asciitweezers.com/) | [HN](https://news.ycombinator.com/item?id=50678938) |
| 92 | 30 | [Show HN: I restored Palm's last device, and brought its OS to other platforms](https://www.webosarchive.org/pivot/2026/11/27/the-story-so-far/) | [HN](https://news.ycombinator.com/item?id=50667452) |
| 92 | 19 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 65 | 29 | [Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit](https://github.com/oxydizer/rediwm) | [HN](https://news.ycombinator.com/item?id=50693390) |
| 64 | 21 | [Show HN: SimDrop – Running iOS simulators in the macOS Finder sidebar](https://github.com/rxliuli/sim-drop) | [HN](https://news.ycombinator.com/item?id=50657070) |
| 64 | 15 | [Show HN: Getting 101 tok/s from Inkling 2 Mini in vLLM on one GB10](https://runtimenotes.com/blog/getting-101-tok-s-from-inkling-2-mini-in-vllm-on-one-gb10/) | [HN](https://news.ycombinator.com/item?id=50670443) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 74 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 26159★ |
| 11 | [Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099) | A streaming reconstruction model can correct accumulated drift by periodically reprocessing selected keyframes with bidirectional attention… | 💡 [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 590★ |
| 24 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7044★ |
| 171 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 124281★ |
| 172 | [InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790) | InCoder-32B is a 32-billion-parameter code model trained on industrial datasets with extended context length and execution verification to i… | [CSJianYang/Industrial-Coder](https://github.com/CSJianYang/Industrial-Coder) 1077★ |
| 51 | [MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://huggingface.co/papers/2611.32172) | MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day… | 💡 [MediaStorm-Tech/MediaStormBench](https://github.com/MediaStorm-Tech/MediaStormBench) 93★ |
| 78 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 87 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25189★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 69845★ |
| 159 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20238★ |
| 38 | [Native Scalable Memory Models with Transformers](https://huggingface.co/papers/2611.37432) | A hierarchical recurrent memory mechanism enables vision Transformers to scale memory capacity independently, improving video recognition ac… | 💡 [hustvl/MeT](https://github.com/hustvl/MeT) 47★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94649★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 32998★ |
| 5 | [PocketRL: Training a 7B Language Model with Reinforcement Learning on One RTX 5090](https://huggingface.co/papers/2611.37942) | PocketRL reduces the memory and cost of reinforcement learning with verifiable rewards for large language models by projecting gradients and… | 💡 [dualverse-ai/pocketrl](https://github.com/dualverse-ai/pocketrl) 63★ |
| 40 | [Geometric Context Transformer for Streaming 3D Reconstruction](https://huggingface.co/papers/2604.14141) | LingBot-Map is a feed-forward 3D foundation model that reconstructs scenes from video streams using a geometric context transformer architec… | [robbyant/lingbot-map](https://github.com/robbyant/lingbot-map) 19383★ |
| 86 | [OpenGame: Open Agentic Coding for Games](https://huggingface.co/papers/2604.18394) | OpenGame is an open-source agentic framework for end-to-end web game creation that uses specialized code models and evaluation benchmarks to… | [leigest519/OpenGame](https://github.com/leigest519/OpenGame) 3436★ |
| 1 | [vMFCoOp: Towards Equilibrium on a Unified Hyperspherical Manifold for Prompting Biomedical VLMs](https://huggingface.co/papers/2511.09540) | vMFCoOp framework uses von Mises-Fisher distributions on a hyperspherical manifold to align semantic biases between LLMs and CLIP, improving… | 💡 [VinyehShaw/UniEqui](https://github.com/VinyehShaw/UniEqui) 59★ |
| 28 | [PaddleOCR-VL-1.6: Expanding the Frontier of Document Parsing with Under-Optimized Region Refinement…](https://huggingface.co/papers/2606.03264) | PaddleOCR-VL-1.6 enhances document parsing performance through targeted data optimization and progressive post-training techniques, achievin… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93521★ |
| 124 | [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://huggingface.co/papers/2611.34232) | A live cross-platform benchmark evaluates computer-using agents on long-horizon workflows across Windows, Ubuntu, macOS, iOS, Android, and W… | 💡 [OS-Copilot/OS-Omni](https://github.com/OS-Copilot/OS-Omni) 125★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 36956★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 3 | [unlimited svg](https://huggingface.co/baidu/Unlimited-SVG) | image-text-to-text | 562 | 1 |
| 10 | [granite docling v2](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | image-text-to-text | 204 | 1 |
| 11 | [mistral multimodal embed](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | feature-extraction | 174 | 1 |
| 14 | [inkling 2 mini tweet v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | — | 131 | 1 |
| 18 | [inkling 2 mini pi adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted) | image-text-to-text | 141 | 1 |
| 21 | [looped qwen3.8](https://huggingface.co/sliderforthewin/Looped-Qwen3.8-27B) | — | 112 | 1 |
| 26 | [duplex v0](https://huggingface.co/RightNowAI/duplex-v0) | audio-to-audio | 101 | 1 |
| 47 | [magi 2 nvfp4](https://huggingface.co/colinb83/MAGI-2-preview-NVFP4) | — | 72 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 168 | 50 | [Roc version 0.1.0, eight years in the making](https://rtfeldman.com/roc-0.1.0) | `release` | [讨论](https://lobste.rs/s/bbo39t/roc_version_0_1_0_eight_years_making) |
| 23 | 2 | [“…and the proof is checked in Lean”](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/) | `formalmethods` | [讨论](https://lobste.rs/s/bmrool/proof_is_checked_lean) |
| 51 | 26 | [Now It Can Be Told](https://scottaaronson.blog/?p=10405) | `cryptography` | [讨论](https://lobste.rs/s/jm6vtf/now_it_can_be_told) |
| 9 | 6 | [Is RSA in Jeopardy?](https://lobste.rs/s/jsq2jy) | `ask` `cryptography` | [讨论](https://lobste.rs/s/jsq2jy/is_rsa_jeopardy) |
| 98 | 33 | [Advent of Code 2026](https://adventofcode.com/2026/) | `event` `programming` | [讨论](https://lobste.rs/s/ckfcg1/advent_code_2026) |
| 5 | 0 | [Trace a recursive DNS lookup in your browser](https://dunin.dundns.eu/) | `networking` | [讨论](https://lobste.rs/s/owumrh/trace_recursive_dns_lookup_your_browser) |
| 20 | 9 | [Initial Assessment of Anthropic’s Findings on Lattice Cryptography](https://cirg.org/statements/1/) | `cryptography` | [讨论](https://lobste.rs/s/zoulel/initial_assessment_anthropic_s_findings) |
| 61 | 3 | [A Better UTF-8 Automaton](https://orlp.net/blog/utf8-dfa/) | `c` `performance` | [讨论](https://lobste.rs/s/mcodii/better_utf_8_automaton) |
| 55 | 4 | [Carnegie Mellon's School of Computer Science is putting full classroom lectures from its faculty on…](https://www.cs.cmu.edu/learn/index) | `compsci` `education` | [讨论](https://lobste.rs/s/nahfmq/carnegie_mellon_s_school_computer) |
| 4 | 0 | [age and post-quantum cryptography](https://age-encryption.org/pq-warning) | `cryptography` `security` | [讨论](https://lobste.rs/s/r3jksp/age_post_quantum_cryptography) |
| 13 | 5 | [Advent of Proof 2026 Edition](https://typesig.pl/2026/11/21/advent-of-proof-2026.html) | `formalmethods` | [讨论](https://lobste.rs/s/k2tzvi/advent_proof_2026_edition) |
| 1 | 0 | [A Safer Setup for Vibe Coding](https://blog.baldassari.me/a-safer-setup-for-vibe-coding/) | `building-ai-tooling` | [讨论](https://lobste.rs/s/hg5c2h/safer_setup_for_vibe_coding) |
| 35 | 2 | [Uncovering Hidden TCP Throttling in the Linux Kernel](https://www.cdn77.com/blog/debugging-nginx-linux-contribution) | `linux` `networking` | [讨论](https://lobste.rs/s/5tvkbt/uncovering_hidden_tcp_throttling_linux) |
| 142 | 30 | [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) | `email` `law` | [讨论](https://lobste.rs/s/foohpo/why_i_can_t_sell_you_1_email_inbox) |
| 41 | 2 | [The Math Behind Counter-Strike Surfing](https://healeycodes.com/the-math-behind-counter-strike-surfing) | `games` `math` | [讨论](https://lobste.rs/s/8tyiy7/math_behind_counter_strike_surfing) |
| 2 | 0 | [The Microcontrôland project](https://www.microcontroland.org/en/projet.html) | `hardware` | [讨论](https://lobste.rs/s/ewbkdu/microcontroland_project) |
| 20 | 11 | [You can use Touch ID for sudo](https://modulovalue.com/blog/touch-id-for-sudo/) | `mac` | [讨论](https://lobste.rs/s/xsci5l/you_can_use_touch_id_for_sudo) |
| 2 | 0 | [A design for a mechanical computer](https://timhutton.github.io/2026/11/30/mechanical-computer.html) | `art` `hardware` | [讨论](https://lobste.rs/s/uxlier/design_for_mechanical_computer) |
| 74 | 13 | [“This message has been on the screen for almost two hours now.”](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/) | `historical` | [讨论](https://lobste.rs/s/thxyni/this_message_has_been_on_screen_for_almost) |
| 22 | 11 | [My website is now its own social media account](https://stephanhagemann.com/posts/2026-10-15-17-42-00-my-website-is-its-own-social-media-account) | `web` | [讨论](https://lobste.rs/s/qktfqs/my_website_is_now_its_own_social_media) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 118 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 97 | 62 | 63% | — |
| 🔴 先核对 | 45 | 27 | 60% | 0 天 |
| 🟡 在降温 | 6 | 0 | 0% | — |
| 🔵 已被发现 | 5 | 3 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 27 | 12 | 44% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Noniv/abyssal-garden](https://github.com/Noniv/abyssal-garden) | 2026-11-17 | 🚀 爆发 | 1872 | 3137 | 49 | 没起来 |
| [ZiChuanLan/freebie-radar](https://github.com/ZiChuanLan/freebie-radar) | 2026-11-17 | 🚀 爆发 | 1255 | 3390 | 0 | ✅ 起来了 |
| [ersinkoc/phonebox](https://github.com/ersinkoc/phonebox) | 2026-11-17 | 🚀 爆发 | 2086 | 9840 | 2 | ✅ 起来了 |
| [joshpuckett/allo](https://github.com/joshpuckett/allo) | 2026-11-17 | 🚀 爆发 | 506 | 1754 | 0 | ✅ 起来了 |
| [krisgfx9/Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) | 2026-11-17 | 🚀 爆发 | 506 | 0 | 1 | 仓库没了 |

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
