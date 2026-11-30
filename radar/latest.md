# early-radar 选题雷达 · 2026-11-30

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 104 个，细查前 20 个 · 比上次 = 和 2026-11-29 那次比 · 生成于 2026-11-30 07:41 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 2 个 · Show HN ✅ 24 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ✅ 13 个

## 今日速览

- **细查 20 个仓库**：🟢 窗口内 9 个 · 🟡 在降温 6 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) 平均每天 +2277，见 [爆发](#爆发)
- **复盘**：🚀 爆发 59/93 · 🔴 先核对 27/45 · 🟡 在降温 0/6 · 🔵 已被发现 3/5 · 💤 不活跃 0/1 · 🟢 窗口内 12/27（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) — Non-invasive MCP accelerator plugin for Google Antigravity (…（近 7 天 +1986，比前 7 天快 2.4 倍，在加速）
  - [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) — Native PC port layer for an Xbox Series X/S title: the game'…（近 7 天 +1759，刚发布一周内）
  - [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) — KuroCat — Free open-source 3D/2D desktop typing cat & AI com…（近 7 天 +1737，比前 7 天快 3.8 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 31 个（star 合计 33578），代表：[sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — 595 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | 9876 | 2277 | +2421 | 4.3 | — | victory nvidia · trustno1-coder victory nvidia | VIctory (Xbox Series compatibility layer) tuned for NVIDIA R… |
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | 14472 | 2257 | +259 | 6.4 | [1](https://news.ycombinator.com/item?id=50622253) | victory · marvisak victory · marvis victory | An attempt at running GTA VI on PC |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 2447 | 684 | +972 | 3.6 | [260](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | 8895 | 938 | +78 | 9.5 | [49](https://news.ycombinator.com/item?id=44859763) | xcl · xcl-dev xcl · xcl xcl | Xbox Series compatibility layer for Windows - runs console g… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 7762 | 930 | +376 | 8.4 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| 🆕 [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | 1525 | 199 | +911 | 7.6 | — | clipy · clipy-recorder clipy · clipy clipy | The AI-native screen recorder. Record your screen and talk;… |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 11722 | 849 | +484 | 13.8 | [1](https://news.ycombinator.com/item?id=50558549) | rust anything · erkamyaman rust anything · erkam rust anything | Rewrite your app in Rust, piece by piece, checked against th… |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 3670 | 799 | +829 | 4.6 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 3839 | 787 | +742 | 4.9 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| 🆕 [AttilaHuff/roblox-executor-x64](https://github.com/AttilaHuff/roblox-executor-x64) | 780 | 780 | — | 1 | — | roblox executor x64 · attilahuff roblox executor x64 | Roblox — Luau script hub, auto-farm configuration, ESP visua… |
| 🆕 [syscall879/nsp-box-emulator-x64](https://github.com/syscall879/nsp-box-emulator-x64) | 770 | 770 | — | 1 | — | nsp box emulator x64 · syscall879 nsp box emulator x64 | NSP Box — Standalone Windows 10/11 (x64) portable workspace,… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 3847 | 768 | +658 | 5 | [238](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB)… |
| 🆕 [chunkbuffer/gemma-3-local-ai-win64](https://github.com/chunkbuffer/gemma-3-local-ai-win64) | 757 | 757 | — | 1 | — | gemma 3 local ai win64 · chunkbuffer gemma 3 local ai win64 | Gemma 3 — Standalone Windows 10/11 (x64) local CUDA 12.8 / F… |
| 🆕 [egretprairie62787/solana-bot-cli](https://github.com/egretprairie62787/solana-bot-cli) | 717 | 717 | — | 1 | — | solana bot cli · egretprairie62787 solana bot cli | Solana — Low-latency RPC execution engine, Jito MEV bundle s… |
| [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | 1888 | 705 | +88 | 2.7 | — | windows mica backdrop customizer · leaf82770 windows mica backdrop customizer | Free Windows 11 desktop app to customize Mica, Acrylic, and… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.1 | 🟢 窗口内 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 2804 | +296 | +1986 | +818 | `·▁▁▃▂▆▄█▄▄▅▇▅·` | 11 | — | — |
| 2 | 89.7 | 🟢 窗口内 | [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) | Rust | 1759 | +139 | +1759 | +0 | `·······▄▂▆█▄▃·` | 5 | — | — |
| 3 | 89.5 | 🟢 窗口内 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2193 | +199 | +1737 | +456 | `····▁▄▅▇▇█▅▄▄·` | 8 | — | — |
| 4 | 88.3 | 🟢 窗口内 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 1900 | +82 | +1567 | +333 | `·····▂▄█▅▄▃▃▂·` | 7 | — | — |
| 5 | 86.8 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 1887 | +394 | +1384 | +503 | `···▁▂▄▄▃▂▃▄█▇·` | 9 | — | — |
| 6 | 80.6 | 🟢 窗口内 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 827 | +98 | +827 | +0 | `·········▁█▆▃·` | 3 | — | — |
| 7 | 78.1 | 🆕 🟢 窗口内 | [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | JavaScript | 667 | +82 | +667 | +0 | `········█▆▃▂▃·` | 4 | — | — |
| 8 | 77.9 | 🟢 窗口内 | [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | Python | 658 | +71 | +658 | +0 | `········▂█▅▃▃·` | 5 | — | — |
| 9 | 76.6 | 🟢 窗口内 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat) | C++ | 886 | +58 | +593 | +293 | `·····▆█▇▇▅▄▃▃·` | 7 | — | — |
| 10 | 71.7 | 🟡 在降温 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | Python | 2881 | +138 | +1302 | +1562 | `▁▁▁▁▁█▆▄▄▂▂▂▂·` | 13 | [1](https://news.ycombinator.com/item?id=50655803) | — |
| 11 | 64.8 | 🟡 在降温 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | Python | 2982 | +50 | +650 | +1932 | `█▃▂▂▆▄▅▄▂▂▂▂▂·` | 13 | — | — |
| 12 | 63.2 | 🟡 在降温 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1257 | +94 | +555 | +702 | `···██▆▇▅▅▄▃▃▄·` | 9 | — | — |
| 13 | 59.9 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 1793 | +53 | +398 | +1395 | `▃▂█▇▅▇▃▃▃▃▂▂▂·` | 12 | — | — |
| 14 | 58.9 | 🟡 在降温 | [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | Rust | 892 | +33 | +359 | +534 | `·····▄█▃▃▂▂▁▂·` | 7 | — | — |
| 15 | 51.6 | 🟡 在降温 | [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2898 | +24 | +173 | +417 | `█▇▆▅▄▄▄▄▂▄▃▃▃·` | 23 | — | — |
| 16 | 46.8 | 🔵 已被发现 | [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | Python | 2447 | +972 | +2447 | +0 | `·········▄▄▅█·` | 3 | [260](https://news.ycombinator.com/item?id=50658191) | — |
| 17 | 44 | 🆕 🔴 先核对 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 1525 | +911 | +1524 | +1 | `······▁▁▁▁▃▄█·` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 43.5 | 🔴 先核对 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1415 | +210 | +1415 | +0 | `·········█▃▄▃·` | 6 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 43.3 | 🔴 先核对 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 1352 | +518 | +1352 | +0 | `··········▁█▅·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 41.8 | 🔴 先核对 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 1060 | +317 | +1060 | +0 | `··········▁█▄·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 701 | 30 | 39311 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) |
| `rust` | 242 | 30 | 33474 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[Koimsurai/Arke](https://github.com/Koimsurai/Arke) |
| `mcp` | 185 | 30 | 28865 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) |
| `local-first` | 61 | 30 | 9619 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[JimLiu/open-artifact](https://github.com/JimLiu/open-artifact) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 31 | 33578 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) |
| `windows` | 22 | 22799 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[Koimsurai/Arke](https://github.com/Koimsurai/Arke) |
| `codex` | 21 | 19188 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `ai-agents` | 20 | 21088 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `mcp-server` | 14 | 13524 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) |
| `llm` | 12 | 15523 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `agent-skills` | 12 | 10931 | [kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `macos` | 12 | 10016 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `self-hosted` | 10 | 5219 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[DuskBotAI/duskbot](https://github.com/DuskBotAI/duskbot) |
| `typescript` | 9 | 5190 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[meshy-dev/ThreeRT](https://github.com/meshy-dev/ThreeRT) |
| `android` | 8 | 10504 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |
| `open-source` | 8 | 6873 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |

**语言分布**：Rust 31 · TypeScript 24 · Python 21 · JavaScript 11 · Go 7 · HTML 5 · C# 1 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) · 🟢 窗口内 · 91.1 分

> Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2804 | +1986 | +818 | 144 | 26 | TypeScript | MIT | 11-19（11 天前） | 今天 |

- **近 14 天每天新增**：`·▁▁▃▂▆▄█▄▄▅▇▅·` 0 5 34 166 52 367 194 503 250 219 315 419 280 0
- **势头**：比前 7 天快 2.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `ai-coding` `antigravity` `antigravity-cli` `antigravity-ide` `antigravity-plugins` `coding-agent` `context-optimization` `developer-productivity` `developer-tools` `gemini` `google-antigravity` `latency-optimization` `mcp` `mcp-plugin` `mcp-server` `model-context-protocol` `performance` `plugin` `token-optimization`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) · 🟢 窗口内 · 89.7 分

> Native PC port layer for an Xbox Series X|S title: the game's x64 code runs on your CPU and its RDNA2 GPU code is recompiled for your graphics card. Bring your own files.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1759 | +1759 | +0 | 242 | 74 | Rust | — | 11-24（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▄▂▆█▄▃·` 0 0 0 0 0 0 0 278 78 403 624 237 139 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`amd` `compatibility-layer` `d3d12` `directx12` `dxil` `game-port` `native-port` `nvidia` `pc-port` `rust` `shader-recompiler` `shader-translation` `victory` `windows` `xbox` `xbox-series-s` `xbox-series-x`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟢 窗口内 · 89.5 分

> KuroCat — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android) 开源3D桌面打字小黑猫

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2193 | +1737 | +456 | 303 | 73 | Rust | MIT | 11-21（8 天前） | 今天 |

- **近 14 天每天新增**：`····▁▄▅▇▇█▅▄▄·` 0 0 0 0 17 205 234 330 383 419 233 181 191 0
- **势头**：比前 7 天快 3.8 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟢 窗口内 · 88.3 分

> Native YouTube client for Windows in Rust, with SponsorBlock, DeArrow and Return YouTube Dislike built in

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1900 | +1567 | +333 | 186 | 95 | Rust | MIT | 11-22（7 天前） | 1 天前 |

- **近 14 天每天新增**：`·····▂▄█▅▄▃▃▂·` 0 0 0 0 0 46 287 628 336 254 136 135 78 0
- **势头**：比前 7 天快 4.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 86.8 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1887 | +1384 | +503 | 174 | 2 | JavaScript | MIT | 11-21（9 天前） | 2 天前 |

- **近 14 天每天新增**：`···▁▂▄▄▃▂▃▄█▇·` 0 0 0 28 84 172 219 137 93 122 193 457 382 0
- **势头**：比前 7 天快 2.8 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [dazacode/vilauncher](https://github.com/dazacode/vilauncher) · 🟢 窗口内 · 80.6 分

> VILauncher by the VIPortLive team: install, update and play community game projects. You bring your own game build.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 827 | +827 | +0 | 91 | 14 | Rust | GPL-3.0 | 11-27（3 天前） | 今天 |

- **近 14 天每天新增**：`·········▁█▆▃·` 0 0 0 0 0 0 0 0 0 21 404 307 95 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`game-tools` `gta` `launcher` `rockstar` `rockstar-games` `rockstargames` `rust` `tauri` `windows`
- **主页**：<https://fluxer.gg/U4KIVqnB>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. 🆕 [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) · 🟢 窗口内 · 78.1 分

> Inkworks: an agent skill for interactive 3D how-it-works pages drawn like an engineering sheet.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 667 | +667 | +0 | 74 | 1 | JavaScript | MIT | 11-25（4 天前） | 4 天前 |

- **近 14 天每天新增**：`········█▆▃▂▃·` 0 0 0 0 0 0 0 0 293 189 66 41 78 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `agent-skills` `claude-code` `education` `explainer` `threejs`
- **主页**：<https://x.com/exploraX_>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) · 🟢 窗口内 · 77.9 分

> Experimental Xbox Series compatibility runtime for Windows x64, built in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 658 | +658 | +0 | 140 | 28 | Python | GPL-3.0 | 11-24（5 天前） | 1 天前 |

- **近 14 天每天新增**：`········▂█▅▃▃·` 0 0 0 0 0 0 0 0 37 312 163 71 75 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [chanke17/KuroCat](https://github.com/chanke17/KuroCat) · 🟢 窗口内 · 76.6 分

> KuroCat — Free open-source native desktop cat pet & OBS overlay (Bongo Cat alternative, Swift/C++, 802 KB)｜开源免费原生桌面萌猫（全平台 macOS·Win·Linux·UOS / 2.5D转头捕猎 / 数位板 / OBS透明绿幕 / 在线皮肤工坊 / 零按键上传）

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 886 | +593 | +293 | 99 | 20 | C++ | MIT | 11-23（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▆█▇▇▅▄▃▃·` 0 0 0 0 0 115 178 159 158 108 67 46 55 0
- **势头**：比前 7 天快 2.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`bongo-cat` `bongo-cat-alternative` `cpp` `desktop-companion` `desktop-pet` `drawing-tablet` `kurocat` `linux` `macos` `mcp` `mcp-server` `native-app` `obs` `obs-overlay` `open-source` `streamer-tools` `swift` `uos` `vtuber` `windows`
- **主页**：<https://kurocat.cc/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) · 🟡 在降温 · 71.7 分

> 20 AI testers on 20 different phones, in parallel, on GitHub's free runners: Claude Code agents on iOS Simulators and Android emulators that find broken flows, translation, layout and accessibility bugs

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2881 | +1302 | +1562 | 303 | 7 | Python | MIT | 11-16（13 天前） | 1 天前 |

- **近 14 天每天新增**：`▁▁▁▁▁█▆▄▄▂▂▂▂·` 14 11 4 3 8 864 658 391 418 155 98 104 136 0
- **势头**：只有前 7 天的 83%，在减速
- **HN**：发过 1 次，最高 1 分（[讨论](https://news.ycombinator.com/item?id=50655803)）
- **topics**：`accessibility-testing` `ai-agents` `ai-testing` `android` `android-emulator` `claude` `claude-code` `e2e-testing` `exploratory-testing` `expo` `flutter` `github-actions` `ios` `ios-simulator` `llm` `mobile-testing` `qa` `react-native` `test-automation` `ui-testing`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) — 一天进了一半以上的 star，但 HN 上没火过
- [zortos293/XSEmu](https://github.com/zortos293/XSEmu) — 一天进了一半以上的 star，但 HN 上没火过
- [sol1560/Captae](https://github.com/sol1560/Captae) — 一天进了一半以上的 star，但 HN 上没火过
- [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 595 | 180 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 427 | 147 | [Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) | [HN](https://news.ycombinator.com/item?id=50667726) |
| 358 | 80 | [Show HN: Old Nvidia and ATI tech demos, running again in the browser](https://gpu-demo-gallery.pages.dev/) | [HN](https://news.ycombinator.com/item?id=50638503) |
| 312 | 118 | [Show HN: I wrote an entire Vim manual over 4 years](http://themouseless.dev/vim/) | [HN](https://news.ycombinator.com/item?id=50655868) |
| 260 | 59 | [Show HN: Fuck_data_brokers.py](https://github.com/gary23w/f-ck_data_brokers) | [HN](https://news.ycombinator.com/item?id=50658191) |
| 183 | 73 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 177 | 51 | [Show HN: DragDropMath – Learn math by feel](https://dragdropmath.com/) | [HN](https://news.ycombinator.com/item?id=50669673) |
| 155 | 34 | [Show HN: Three Linux VMs in a browser tab, each running a different browser](https://michidk.github.io/sidebyside/) | [HN](https://news.ycombinator.com/item?id=50656036) |
| 151 | 31 | [Show HN: Synth Patch Hero](https://swarkentin.github.io/synth-patch-hero/) | [HN](https://news.ycombinator.com/item?id=50623232) |
| 150 | 20 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 136 | 15 | [Show HN: An agent skill that optimizes code with falsifiable hypotheses](https://chszlab.github.io/AgenticAlgorithmEngineering/) | [HN](https://news.ycombinator.com/item?id=50611593) |
| 129 | 71 | [Show HN: Olumino, a Markdown notes and spaced repetition app](https://olumino.app) | [HN](https://news.ycombinator.com/item?id=50651099) |
| 124 | 105 | [Show HN: Analysis of Hacker News predictions since 2008](https://hnpredictions.com/) | [HN](https://news.ycombinator.com/item?id=50633531) |
| 111 | 22 | [Show HN: Mason – A lightweight Postgres read-replica, built on columnar storage](https://masondata.ai/) | [HN](https://news.ycombinator.com/item?id=50630294) |
| 91 | 17 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 89 | 30 | [Show HN: I restored Palm's last device, and brought its OS to other platforms](https://www.webosarchive.org/pivot/2026/11/27/the-story-so-far/) | [HN](https://news.ycombinator.com/item?id=50667452) |
| 65 | 29 | [Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit](https://github.com/oxydizer/rediwm) | [HN](https://news.ycombinator.com/item?id=50693390) |
| 64 | 21 | [Show HN: SimDrop – Running iOS simulators in the macOS Finder sidebar](https://github.com/rxliuli/sim-drop) | [HN](https://news.ycombinator.com/item?id=50657070) |
| 64 | 15 | [Show HN: Getting 101 tok/s from Inkling 2 Mini in vLLM on one GB10](https://runtimenotes.com/blog/getting-101-tok-s-from-inkling-2-mini-in-vllm-on-one-gb10/) | [HN](https://news.ycombinator.com/item?id=50670443) |
| 60 | 23 | [Show HN: Venndetta, daily Venn diagram puzzles about real-world data](https://trost.co/venndetta/) | [HN](https://news.ycombinator.com/item?id=50682432) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 22 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 6877★ |
| 74 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 25692★ |
| 169 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 124136★ |
| 171 | [InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790) | InCoder-32B is a 32-billion-parameter code model trained on industrial datasets with extended context length and execution verification to i… | 💡 [CSJianYang/Industrial-Coder](https://github.com/CSJianYang/Industrial-Coder) 991★ |
| 78 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 32954★ |
| 118 | [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://huggingface.co/papers/2611.34232) | A live cross-platform benchmark evaluates computer-using agents on long-horizon workflows across Windows, Ubuntu, macOS, iOS, Android, and W… | 💡 [OS-Copilot/OS-Omni](https://github.com/OS-Copilot/OS-Omni) 119★ |
| 1 | [vMFCoOp: Towards Equilibrium on a Unified Hyperspherical Manifold for Prompting Biomedical VLMs](https://huggingface.co/papers/2511.09540) | vMFCoOp framework uses von Mises-Fisher distributions on a hyperspherical manifold to align semantic biases between LLMs and CLIP, improving… | 💡 [VinyehShaw/UniEqui](https://github.com/VinyehShaw/UniEqui) 34★ |
| 87 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94578★ |
| 158 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20103★ |
| 171 | [Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent](https://huggingface.co/papers/2611.18397) | Gamer is a generalist agent framework that integrates perception, memory, and multi-step reasoning, trained through continued pre-training,… | [RainBowLuoCS/Gamer](https://github.com/RainBowLuoCS/Gamer) 1690★ |
| 28 | [PaddleOCR-VL-1.6: Expanding the Frontier of Document Parsing with Under-Optimized Region Refinement…](https://huggingface.co/papers/2606.03264) | PaddleOCR-VL-1.6 enhances document parsing performance through targeted data optimization and progressive post-training techniques, achievin… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93471★ |
| 40 | [Geometric Context Transformer for Streaming 3D Reconstruction](https://huggingface.co/papers/2604.14141) | LingBot-Map is a feed-forward 3D foundation model that reconstructs scenes from video streams using a geometric context transformer architec… | [robbyant/lingbot-map](https://github.com/robbyant/lingbot-map) 19296★ |
| 0 | [Demonstrating Berkeley Humanoid Lite: An Open-source, Accessible, and Customizable 3D-printed Humano…](https://huggingface.co/papers/2504.17249) | Open-source humanoid robot design utilizing 3D-printed modular components and cycloidal gear systems demonstrates viability for research app… | [HybridRobotics/Berkeley-Humanoid-Lite](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite) 2265★ |
| 86 | [OpenGame: Open Agentic Coding for Games](https://huggingface.co/papers/2604.18394) | OpenGame is an open-source agentic framework for end-to-end web game creation that uses specialized code models and evaluation benchmarks to… | [leigest519/OpenGame](https://github.com/leigest519/OpenGame) 3336★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 36903★ |
| 42 | [Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://huggingface.co/papers/2611.26603) | A single scalable network estimates dense metric depth for images and video at native resolution, jointly improving metric accuracy, boundar… | 💡 [apple-aiml-research/ml-depth-pro-2](https://github.com/apple-aiml-research/ml-depth-pro-2) 832★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 36899★ |
| 21 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 8243★ |
| 184 | [MinerU2.5: A Decoupled Vision-Language Model for Efficient High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186) | MinerU2.5, a 1.2B-parameter document parsing vision-language model, achieves state-of-the-art recognition accuracy with computational effici… | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 84511★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 29 | [gigaam v4](https://huggingface.co/ai-sage/GigaAM-v4) | automatic-speech-recognition | 97 | 1 |
| 41 | [lfm3](https://huggingface.co/LiquidAI/LFM3-1.7B) | text-generation | 2017 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 87 | 4 | [Post-quantum cryptography is breaking government censors](https://xetera.dev/article/post-quantum-crypto-is-breaking-gov-censors) | `cryptography` `networking` | [讨论](https://lobste.rs/s/jjotej/post_quantum_cryptography_is_breaking) |
| 66 | 8 | [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) | `email` `law` | [讨论](https://lobste.rs/s/foohpo/why_i_can_t_sell_you_1_email_inbox) |
| 38 | 10 | [Would you reconsider your Tufte CSS sidenotes?](https://kyo.iroiro.party/en/posts/why-not-tufte-css/) | `a11y` `css` `design` | [讨论](https://lobste.rs/s/i4igjb/would_you_reconsider_your_tufte_css) |
| 26 | 1 | [A decades-old bug in Knuth's long division](https://kolja.rs/algorithm-d/) | `art` `compsci` `math` `programming` | [讨论](https://lobste.rs/s/jdzzdn/decades_old_bug_knuth_s_long_division) |
| 18 | 2 | [Gram 3.6.1 released](https://gram-editor.com/posts/release-3.6.1/) | `editors` `release` | [讨论](https://lobste.rs/s/6eokxr/gram_3_6_1_released) |
| 26 | 6 | [I wrote a (free) book on Quantum Computing for Software Engineers](https://leanpub.com/quantum-computing-for-software-engineers) | `compsci` | [讨论](https://lobste.rs/s/abzfxx/i_wrote_free_book_on_quantum_computing_for) |
| 15 | 0 | [I ported my Vulkan game engine to macOS in one day](https://gamesbymason.com/blog/2026/porting-nyc-to-macos/) | `games` `zig` | [讨论](https://lobste.rs/s/refvpj/i_ported_my_vulkan_game_engine_macos_one) |
| 28 | 3 | [Go proposal tracker](https://antonz.org/go-proposals/) | `go` | [讨论](https://lobste.rs/s/rrfyeb/go_proposal_tracker) |
| 93 | 20 | [Knuth: Moratorium on Bug Reports](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html) | `art` | [讨论](https://lobste.rs/s/xkvuyy/knuth_moratorium_on_bug_reports) |
| 5 | 4 | [A `fork(2)` in the road](https://brandur.org/fragments/fork-in-the-road) | `databases` | [讨论](https://lobste.rs/s/uxrpca/fork_2_road) |
| 6 | 0 | [“This message has been on the screen for almost two hours now.”](https://unsung.aresluna.org/this-message-has-been-on-the-screen-for-almost-two-hours-now/) | `historical` | [讨论](https://lobste.rs/s/thxyni/this_message_has_been_on_screen_for_almost) |
| 11 | 2 | [If you want failover to work, use it often](https://bencane.com/posts/2026-11-25-failover-often/) | `distributed` `practices` | [讨论](https://lobste.rs/s/ofk8po/if_you_want_failover_work_use_it_often) |
| 18 | 0 | [An exhaustive review of design tool hover areas](https://tldraw.dev/blog/a-review-of-design-tool-hover-areas) | `design` | [讨论](https://lobste.rs/s/2u2dbq/exhaustive_review_design_tool_hover) |
| 50 | 7 | [BugStage - Git web server and discussions board for single-maintainers](https://bugstage.dev) | `vcs` | [讨论](https://lobste.rs/s/eri4yk/bugstage_git_web_server_discussions) |
| 1 | 0 | [Refurb weekend: Silicon Graphics Fuel ... times two](http://oldvcr.blogspot.com/2026/11/refurb-weekend-silicon-graphics-fuel.html) | `hardware` `retrocomputing` | [讨论](https://lobste.rs/s/6ymvpf/refurb_weekend_silicon_graphics_fuel) |
| 21 | 1 | [Everyone Here Is a Person](https://fireborn.mataroa.blog/blog/everyone-here-is-a-person/) | `culture` | [讨论](https://lobste.rs/s/xth3j8/everyone_here_is_person) |
| 72 | 35 | [Atari Homebrew Awards Cancelled](https://forums.atariage.com/topic/394894-atari-homebrew-awards-cancelled/) | `games` `retrocomputing` | [讨论](https://lobste.rs/s/3dinjq/atari_homebrew_awards_cancelled) |
| 28 | 17 | [Verified Garbage: An experimental formally verified cryptography library](https://verified-garbage.dev/posts/announcing-verified-garbage/) | `assembly` `cryptography` `formalmethods` | [讨论](https://lobste.rs/s/jmjpzz/verified_garbage_experimental_formally) |
| 2 | 0 | [Re-Skilling rather than De-Skilling](https://www.youtube.com/watch?v=MuJ4iDO9v7w) | `programming` `video` | [讨论](https://lobste.rs/s/uw0ysw/re_skilling_rather_than_de_skilling) |
| 25 | 5 | [How I came to write THAT paper with Leslie Lamport](https://lawrencecpaulson.github.io/2026/08/21/Lamport.html) | `formalmethods` `plt` | [讨论](https://lobste.rs/s/h1pcxa/how_i_came_write_paper_with_leslie_lamport) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 113 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 93 | 59 | 63% | — |
| 🔴 先核对 | 45 | 27 | 60% | 0 天 |
| 🟡 在降温 | 6 | 0 | 0% | — |
| 🔵 已被发现 | 5 | 3 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 27 | 12 | 44% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [TurtleReside/Gemini-Config-Checker-](https://github.com/TurtleReside/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [Violetnyudress/Gemini-Config-Checker-](https://github.com/Violetnyudress/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [WerewolfEmuHub/Gemini-Config-Checker-](https://github.com/WerewolfEmuHub/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [WindGatorRise37/Gemini-Config-Checker-](https://github.com/WindGatorRise37/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [WindowStaffGate11/Gemini-Config-Checker-](https://github.com/WindowStaffGate11/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [WyrmClimberManacle/Gemini-Config-Checker-](https://github.com/WyrmClimberManacle/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |
| [YellowLaborerMarket/Gemini-Config-Checker-](https://github.com/YellowLaborerMarket/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 474 | 256 | 0 | 没起来 |
| [credoksopho1984/blender-ai-copilot-studio](https://github.com/credoksopho1984/blender-ai-copilot-studio) | 2026-11-16 | 🟢 窗口内 | 513 | 0 | 0 | 仓库没了 |
| [duwqijlk/muse-protocol](https://github.com/duwqijlk/muse-protocol) | 2026-11-16 | 🚀 爆发 | 1165 | 1879 | 0 | 没起来 |
| [hitkeeen/blender-ai-mcp-addon](https://github.com/hitkeeen/blender-ai-mcp-addon) | 2026-11-16 | 🔴 先核对 | 1714 | 0 | 0 | 仓库没了 |
| [racdeufindurch198812/Blender-AI-MCP-Studio](https://github.com/racdeufindurch198812/Blender-AI-MCP-Studio) | 2026-11-16 | 🟢 窗口内 | 511 | 0 | 0 | 仓库没了 |
| [tiobeharxi1987/blender-ai-copilot-flow](https://github.com/tiobeharxi1987/blender-ai-copilot-flow) | 2026-11-16 | 🟢 窗口内 | 510 | 0 | 0 | 仓库没了 |
| [weldbladesmithwharf/Gemini-Config-Checker-](https://github.com/weldbladesmithwharf/Gemini-Config-Checker-) | 2026-11-16 | 🚀 爆发 | 473 | 253 | 0 | 没起来 |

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
