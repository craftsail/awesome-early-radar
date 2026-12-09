# early-radar 选题雷达 · 2026-12-09

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 105 个，细查前 20 个 · 比上次 = 和 2026-12-08 那次比 · 生成于 2026-12-09 10:52 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 3 个 · Show HN ✅ 23 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 2 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 8 个 · 🟡 在降温 4 个 · 🔵 已被发现 2 个 · 💤 不活跃 0 个 · 🔴 先核对 6 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [larpcity/larp](https://github.com/larpcity/larp) 平均每天 +3276，见 [爆发](#爆发)
- **复盘**：🚀 爆发 71/114 · 🔴 先核对 36/58 · 🟡 在降温 0/7 · 🔵 已被发现 4/7 · 💤 不活跃 0/1 · 🟢 窗口内 16/35（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [xikhar/pixelcore](https://github.com/xikhar/pixelcore) — An Agent Skill for making pixel art games and animations（近 7 天 +2126，刚发布一周内）
  - [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) — 📚 《从零开始设计智能体》（近 7 天 +1294，刚发布一周内）
  - [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) — Native desktop apps in Rust, rendered on the CPU.（近 7 天 +1178，比前 7 天快 2.3 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 26619），代表：[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 528 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [larpcity/larp](https://github.com/larpcity/larp) | 13064 | 3276 | +2658 | 4 | — | larp · larpcity larp | larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D… |
| 🆕 [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 2237 | 2237 | — | 1 | — | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 14637 | 2186 | +1307 | 6.7 | — | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 3858 | 1192 | +736 | 3.2 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 6198 | 874 | +786 | 7.1 | [121](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [sai2fast/zword](https://github.com/sai2fast/zword) | 1615 | 747 | +864 | 2.2 | — | zword · sai2fast zword · patrick zword | The reverse engineering engine built for AI agents. Decompil… |
| 🆕 [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | 1167 | 169 | +830 | 6.9 | [3](https://news.ycombinator.com/item?id=15732269) | mrnote · mrnote-ai mrnote | There can be more than Notion, Miro and Microsoft Office. MR… |
| 🆕 [bunnymarcus/nano-banana-3-api](https://github.com/bunnymarcus/nano-banana-3-api) | 777 | 777 | — | 1 | — | nano banana 3 api · bunnymarcus nano banana 3 api | 🍌👉 Nano Banana 3 API — Python, Node.js & cURL client for Gem… |
| [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | 1105 | 365 | +677 | 3 | — | fastsh · qwinkletee fastsh | Fast native Windows 10/11 command runner, smart web distille… |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 7788 | 672 | +131 | 11.6 | [2](https://news.ycombinator.com/item?id=50801974) | nvdriver · nvdriver nvdriver |  |
| [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | 2516 | 600 | +439 | 4.2 | [36](https://news.ycombinator.com/item?id=50792978) | mflashkv · minimax-ai mflashkv · minimax mflashkv |  |
| [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) | 1031 | 536 | +468 | 1.9 | [2](https://news.ycombinator.com/item?id=50807496) | vidu s3 · shengshu-ai vidu s3 · genspi vidu s3 | The open-source repository for Vidu S3: Real-Time Interactio… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 6789 | 480 | +138 | 14.1 | [240](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-… |
| [openai/mcpfs](https://github.com/openai/mcpfs) | 3455 | 461 | +365 | 7.5 | [140](https://news.ycombinator.com/item?id=50773105) | mcpfs · openai mcpfs | MCP Filesystem Tools |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 6403 | 457 | +230 | 14 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.9 | 🟢 窗口内 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 2126 | +413 | +2126 | +0 | `·······▂▃▃█▇▆▁` | 5 | — | — |
| 2 | 86 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1294 | +206 | +1294 | +0 | `········▁·█▆▄▁` | 4 | — | — |
| 3 | 84.9 | 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1691 | +75 | +1178 | +513 | `··▁▂▄▄▂▃█▅▄▂▂▁` | 11 | — | — |
| 4 | 83.8 | 🟢 窗口内 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1076 | +203 | +1076 | +0 | `·······▂▂▁▄█▄▁` | 5 | — | — |
| 5 | 82.9 | 🟢 窗口内 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 998 | +176 | +998 | +0 | `·······▁▂▄▇█▅▁` | 6 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 6 | 82 | 🟢 窗口内 | [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | Rust | 931 | +47 | +931 | +0 | `········█▅▄▂▂▁` | 5 | [3](https://news.ycombinator.com/item?id=50762327) | — |
| 7 | 79.4 | 🟢 窗口内 | [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | Rust | 746 | +38 | +746 | +0 | `·······██▃▃▃▂▁` | 6 | — | — |
| 8 | 77 | 🆕 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 613 | — | +613 | +0 | `··········▃▅█▂` | 4 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 9 | 70.2 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2944 | +224 | +1120 | +1824 | `·▁█▄▃▃▃▁▂▄▃▃▃▁` | 12 | — | — |
| 10 | 63 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2674 | +52 | +543 | +840 | `█▅▅▃▅▃▂▃▂▃▄▆▂▁` | 16 | — | — |
| 11 | 62.1 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2292 | +68 | +499 | +1793 | `·▁█▅▃▂▂▁▂▂▁▂▂▁` | 12 | — | — |
| 12 | 59 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2240 | +86 | +365 | +1854 | `▁▃▄█▃▂▁▁▂▁▁▂▂▁` | 16 | — | — |
| 13 | 47.5 | 🔴 先核对 | [ibelick/skills](https://github.com/ibelick/skills) | Markdown | 2848 | +184 | +2762 | +86 | `····▁▁▁▁▁▃█▄▂▁` | 9 | [5](https://news.ycombinator.com/item?id=48928736) | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 44.7 | 🆕 🔵 已被发现 | [google/anneal](https://github.com/google/anneal) | Lean | 1729 | — | +1723 | +6 | `·····▁▁▁▁▁▁·█▃` | 14 | [354](https://news.ycombinator.com/item?id=50818064) | — |
| 15 | 44.3 | 🔴 先核对 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 1615 | +864 | +1615 | +0 | `··········▁▆█▂` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 42.4 | 🆕 🔴 先核对 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | TypeScript | 1167 | +830 | +1167 | +0 | `·······▁▁▁▃▂▃█` | 6 | [3](https://news.ycombinator.com/item?id=15732269) | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 42 | 🔴 先核对 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 1104 | +676 | +1104 | +0 | `··········▁▄█▂` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 40.4 | 🔴 先核对 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 836 | +177 | +836 | +0 | `···········█▄▁` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 40.2 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1273 | +62 | +807 | +466 | `····▅█▅▆▆▅▇▄▃▁` | 8 | [157](https://news.ycombinator.com/item?id=50752625) | — |
| 20 | 20.1 | 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 820 | +2 | +820 | +0 | `·······▁█▁▁▂▁·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 688 | 30 | 39428 | [ibelick/skills](https://github.com/ibelick/skills)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `rust` | 280 | 30 | 38304 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp` | 241 | 30 | 27136 | [sol1560/Captae](https://github.com/sol1560/Captae)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `local-first` | 82 | 30 | 11335 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 26619 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `codex` | 24 | 21889 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `ai-agents` | 19 | 17232 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `windows` | 17 | 17613 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `agent-skills` | 13 | 13936 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) |
| `llm` | 13 | 10128 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `mcp-server` | 10 | 7988 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `self-hosted` | 10 | 7058 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[hyscaler/HyScribe](https://github.com/hyscaler/HyScribe) |
| `open-source` | 10 | 4636 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `developer-tools` | 10 | 4358 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[yungSNAT/reformed-agent](https://github.com/yungSNAT/reformed-agent) |
| `cursor` | 9 | 9649 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `tauri` | 9 | 8792 | [sol1560/Captae](https://github.com/sol1560/Captae)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |

**语言分布**：Rust 34 · TypeScript 23 · Python 16 · JavaScript 10 · Go 5 · HTML 5 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [xikhar/pixelcore](https://github.com/xikhar/pixelcore) · 🟢 窗口内 · 91.9 分

> An Agent Skill for making pixel art games and animations

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2126 | +2126 | +0 | 180 | 4 | JavaScript | MIT | 12-04（5 天前） | 3 天前 |

- **近 14 天每天新增**：`·······▂▃▃█▇▆▁` 0 0 0 0 0 0 0 96 206 169 650 526 436 43
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 86 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1294 | +1294 | +0 | 121 | 9 | Python | — | 12-04（4 天前） | 今天 |

- **近 14 天每天新增**：`········▁·█▆▄▁` 0 0 0 0 0 0 0 0 1 0 594 421 240 38
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 84.9 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1691 | +1178 | +513 | 93 | 4 | Rust | Apache-2.0 | 11-28（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁▂▄▄▂▃█▅▄▂▂▁` 0 0 11 50 181 175 96 104 472 242 171 96 84 9
- **势头**：比前 7 天快 2.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) · 🟢 窗口内 · 83.8 分

> Blender MCP, in Rust. 20x faster tool calls.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1076 | +1076 | +0 | 83 | 4 | Rust | Apache-2.0 | 12-03（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▂▂▁▄█▄▁` 0 0 0 0 0 0 0 53 41 25 214 507 220 16
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `3d-modeling` `ai-agents` `blender` `blender-addon` `claude` `claude-code` `gamedev` `llm` `mcp` `mcp-server` `model-context-protocol` `pyo3` `rendering` `rust`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟢 窗口内 · 82.9 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 998 | +998 | +0 | 52 | 45 | Rust | — | 12-03（6 天前） | 今天 |

- **近 14 天每天新增**：`·······▁▂▄▇█▅▁` 0 0 0 0 0 0 0 7 27 159 281 323 186 15
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) · 🟢 窗口内 · 82 分

> From-scratch arm64 OS in Rust with a desktop, written entirely by LLMs. Zero dependencies, 739 KiB kernel.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 931 | +931 | +0 | 111 | 7 | Rust | MIT | 12-04（5 天前） | 5 天前 |

- **近 14 天每天新增**：`········█▅▄▂▂▁` 0 0 0 0 0 0 0 0 388 248 164 77 43 11
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=50762327)）
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) · 🟢 窗口内 · 79.4 分

> Lightweight native Discord client for Windows, Linux and macOS, written in Rust. No Electron, no browser engine.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 746 | +746 | +0 | 92 | 129 | Rust | — | 12-02（6 天前） | 今天 |

- **近 14 天每天新增**：`·······██▃▃▃▂▁` 0 0 0 0 0 0 0 239 245 81 78 54 43 6
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`desktop-app` `discord` `discord-client` `egui` `electron-alternative` `lightweight` `linux` `macos` `native-app` `rust` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. 🆕 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 77 分

> Nanolize any repository into a nano one. Half the code, and preserve all (selected) behaviors. Discord: https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 613 | +613 | +0 | 36 | 18 | Python | Apache-2.0 | 12-04（4 天前） | 今天 |

- **近 14 天每天新增**：`··········▃▅█▂` 0 0 0 0 0 0 0 0 0 0 82 193 305 33
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟡 在降温 · 70.2 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2944 | +1120 | +1824 | 58 | 0 | Rust | AGPL-3.0 | 11-26（12 天前） | 今天 |

- **近 14 天每天新增**：`·▁█▄▃▃▃▁▂▄▃▃▃▁` 0 1 734 311 262 259 257 18 105 328 194 216 234 25
- **势头**：只有前 7 天的 61%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟡 在降温 · 63 分

> Native YouTube client for Windows, Linux and Android, with SponsorBlock, DeArrow and Return YouTube Dislike built in. No ads, no tracking.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2674 | +543 | +840 | 277 | 99 | Rust | MIT | 11-22（16 天前） | 今天 |

- **近 14 天每天新增**：`█▅▅▃▅▃▂▃▂▃▄▆▂▁` 248 135 135 80 129 75 38 73 38 68 117 185 50 12
- **势头**：只有前 7 天的 65%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [ibelick/skills](https://github.com/ibelick/skills) — 一天进了一半以上的 star，但 HN 上没火过
- [sai2fast/zword](https://github.com/sai2fast/zword) — 一天进了一半以上的 star，但 HN 上没火过
- [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) — 一天进了一半以上的 star，但 HN 上没火过
- [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — 一天进了一半以上的 star，但 HN 上没火过
- [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) — 一天进了一半以上的 star，但 HN 上没火过
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 528 | 105 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 351 | 174 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 292 | 96 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 190 | 62 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 187 | 33 | [Show HN: Scene.p10node – A handbook of camera angles, shots and film technique](https://scene.p10node.org/en) | [HN](https://news.ycombinator.com/item?id=50734761) |
| 179 | 31 | [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818) | [HN](https://news.ycombinator.com/item?id=50807506) |
| 178 | 76 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 172 | 18 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 153 | 52 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 152 | 47 | [Show HN: Low-Poly Version of Helsinki](https://helsinki.catjam.fi/) | [HN](https://news.ycombinator.com/item?id=50792969) |
| 123 | 97 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 110 | 20 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 98 | 31 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) | [HN](https://news.ycombinator.com/item?id=50772972) |
| 94 | 82 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |
| 92 | 32 | [Show HN: Clx 0.6 – Lua native compiler passes Lua 5.5.1 test suite](https://news.ycombinator.com/item?id=50782864) | [HN](https://news.ycombinator.com/item?id=50782864) |
| 80 | 20 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 73 | 16 | [Show HN:GVX - Unprivileged Linux Containers via gVisor (macOS, Windows, Android)](https://github.com/gfire-sigs/gvx) | [HN](https://news.ycombinator.com/item?id=50774390) |
| 58 | 21 | [Show HN: Plastic disk force chain simulator](https://forcechains.jkool.dev/) | [HN](https://news.ycombinator.com/item?id=50765469) |
| 55 | 58 | [Show HN: Custom X64-86 Operating System Written from Scratch](https://github.com/adriantips/boltossource) | [HN](https://news.ycombinator.com/item?id=50741720) |
| 55 | 36 | [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) | [HN](https://news.ycombinator.com/item?id=50802246) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 113 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 8735★ |
| 184 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | 💡 [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 905★ |
| 19 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | 💡 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 551★ |
| 14 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 1658★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11859★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 125870★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27543★ |
| 81 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 17 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94065★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95169★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4215★ |
| 20 | [BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation](https://huggingface.co/papers/2612.04855) | BLIP-3D unifies text-to-3D, image-to-3D, and multi-view-to-3D generation by conditioning a shared native 3D generator on vision-language and… | 💡 [SalesforceAIResearch/BLIP-3D](https://github.com/SalesforceAIResearch/BLIP-3D) 139★ |
| 26 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7461★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 71662★ |
| 113 | [Seoul Drive Model: Turning Real-World Streets into Programmable Driving Worlds](https://huggingface.co/papers/2612.11222) | A programmable driving world model couples city-scale traffic simulation with video generation to ground both streets and traffic, enabling… | 💡 [naver-ai/seoul-drive-model](https://github.com/naver-ai/seoul-drive-model) 48★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 70244★ |
| 162 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20600★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25577★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 37358★ |
| 68 | [LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://huggingface.co/papers/2612.11533) | LoopMax is a speculative decoding framework for looped Transformers that reuses pretrained weights and final-loop prefix KV cache to draft t… | 💡 [haiquanlu/LoopMax](https://github.com/haiquanlu/LoopMax) 43★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 30 | [qwen4 cyber](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | image-text-to-text | 129 | 1 |
| 34 | [theta](https://huggingface.co/weightspacelabs/theta-3B) | other | 128 | 1 |
| 40 | [qwen4 brilliance v2.0 200x neo](https://huggingface.co/DavidAU/Qwen4-35B-A3B-Turbo-Brilliance-V2.0-200x-NEO-GGUF) | image-text-to-text | 119 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 32 | 11 | [Making rustc faster with TPDE](https://technop.org/blog/tpde/) | `performance` `rust` | [讨论](https://lobste.rs/s/xtgdzi/making_rustc_faster_with_tpde) |
| 37 | 21 | [Zig, C, Rust and Go: Which One for Which Job](https://www.mtsoukalos.eu/2026/12/zig-c-rust-and-go-which-one-for-which-job/) | `c` `go` `rust` `zig` | [讨论](https://lobste.rs/s/3z3qdb/zig_c_rust_go_which_one_for_which_job) |
| 29 | 1 | [Who compiled the compiler? Verifying the OCaml bootstrap](https://www.lexifi.com/blog/ocaml/ocaml-bootstrap-check/) | `ml` `plt` | [讨论](https://lobste.rs/s/nx1gyj/who_compiled_compiler_verifying_ocaml) |
| 4 | 1 | [Goldilocks and Elliptic Curve Cryptography](https://www.johndcook.com/blog/2026/12/06/ed448/) | `cryptography` | [讨论](https://lobste.rs/s/nz3htz/goldilocks_elliptic_curve_cryptography) |
| 16 | 14 | [Anneal : Formal verification for Rust programs in Lean 4](https://anneal.rs/) | `formalmethods` | [讨论](https://lobste.rs/s/kyccuk/anneal_formal_verification_for_rust) |
| 16 | 11 | [Formatting code blocks in HTML](https://ratfactor.com/cards/html-code-blocks) | `browsers` `web` | [讨论](https://lobste.rs/s/1uvn7d/formatting_code_blocks_html) |
| 2 | 1 | [What is your personal infosec setup?](https://lobste.rs/s/l9iu1f) | `ask` `security` | [讨论](https://lobste.rs/s/l9iu1f/what_is_your_personal_infosec_setup) |
| 13 | 15 | [An open letter to web framework authors](https://open-letter-web-devs.stardustdb.com/) | `performance` `web` | [讨论](https://lobste.rs/s/cghdnp/open_letter_web_framework_authors) |
| 43 | 21 | [Gödel’s letter to von Neumann (1956)](https://www.cs.cmu.edu/~cdm/resources/GoedelvonNeumann.pdf) | `math` `pdf` | [讨论](https://lobste.rs/s/7v6byd/godel_s_letter_von_neumann_1956) |
| 12 | 0 | [Inside the Intel 8087 chip: logarithm algorithms](http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html) | `hardware` `historical` `reversing` | [讨论](https://lobste.rs/s/g2hqby/inside_intel_8087_chip_logarithm) |
| 2 | 0 | [NemesIIS: The Path to RCE in Microsoft IIS](https://www.slcyber.io/research/nemesiis-writeup) | `security` | [讨论](https://lobste.rs/s/dqqbh4/nemesiis_path_rce_microsoft_iis) |
| 57 | 29 | [The Tech Stack for My First Book](https://refactoringenglish.com/blog/tech-stack-first-book/) | `programming` | [讨论](https://lobste.rs/s/kffzv8/tech_stack_for_my_first_book) |
| 35 | 4 | [Finding a zero-day RCE in Zoom's custom video codec](https://mrbruh.com/zoom/) | `security` | [讨论](https://lobste.rs/s/8fy0mt/finding_zero_day_rce_zoom_s_custom_video) |
| 10 | 2 | [Incident Report: Ingestion Outage](https://www.honeycomb.io/blog/incident-report-ingestion-outage) | `distributed` | [讨论](https://lobste.rs/s/trcolx/incident_report_ingestion_outage) |
| 5 | 0 | [Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) | `ai` `cryptography` `law` `rant` | [讨论](https://lobste.rs/s/fibogi/un_cri_de_coeur_chiffre_why_restricting) |
| 48 | 18 | [Document Everything](https://gracefulliberty.com/articles/document-everything/) | `practices` | [讨论](https://lobste.rs/s/y9vqdq/document_everything) |
| 2 | 0 | [A homebrew 16K Sord M5 cartridge board](https://www.leadedsolder.com/2026/12/08/sord-m5-romcart-part-two.html) | `hardware` `retrocomputing` | [讨论](https://lobste.rs/s/99gsup/homebrew_16k_sord_m5_cartridge_board) |
| 70 | 31 | [Sans AI reads fine to AI. It doesn't read at all to me](https://xogium.me/sans-ai-reads-fine-to-ai) | `a11y` | [讨论](https://lobste.rs/s/zvdlk0/sans_ai_reads_fine_ai_it_doesn_t_read_at_all) |
| 23 | 12 | [If you use Tokio, you should override the default allocator](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/) | `performance` `rust` | [讨论](https://lobste.rs/s/vew2gy/if_you_use_tokio_you_should_override) |
| 7 | 1 | [From Sequential to Parallel Maximum Subarray Sum](https://liljedue.dk/blog/maximum-subarray-sum/) | `programming` | [讨论](https://lobste.rs/s/slm5p9/from_sequential_parallel_maximum) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 111 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 114 | 71 | 62% | 0 天 |
| 🔴 先核对 | 58 | 36 | 62% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 7 | 4 | 57% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 35 | 16 | 45% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | 2026-11-25 | 🔴 先核对 | 973 | 2674 | 0 | ✅ 起来了 |
| [Developing-Gamer/agent-sim](https://github.com/Developing-Gamer/agent-sim) | 2026-11-25 | 🔴 先核对 | 577 | 708 | 0 | 没起来 |
| [Indigo-0167/universal-game-mod-manager](https://github.com/Indigo-0167/universal-game-mod-manager) | 2026-11-25 | 🔴 先核对 | 1074 | 0 | 0 | 仓库没了 |
| [Umbra9179/clipboard-history-manager-windows](https://github.com/Umbra9179/clipboard-history-manager-windows) | 2026-11-25 | 🚀 爆发 | 1050 | 0 | 0 | 仓库没了 |
| [Zettrox/ztrx](https://github.com/Zettrox/ztrx) | 2026-11-25 | 🚀 爆发 | 982 | 0 | 0 | 仓库没了 |
| [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | 2026-11-25 | 🟢 窗口内 | 834 | 2084 | 0 | ✅ 起来了 |
| [fxceless/victory-fork](https://github.com/fxceless/victory-fork) | 2026-11-25 | 🚀 爆发 | 2407 | 0 | 0 | 仓库没了 |
| [kai415-debug/ffmpeg-video-audio-converter](https://github.com/kai415-debug/ffmpeg-video-audio-converter) | 2026-11-25 | 🚀 爆发 | 1024 | 0 | 0 | 仓库没了 |
| [solv4626/steam-achievement-manager-windows](https://github.com/solv4626/steam-achievement-manager-windows) | 2026-11-25 | 🚀 爆发 | 1048 | 0 | 0 | 仓库没了 |
| [tweak-for-me/impulse](https://github.com/tweak-for-me/impulse) | 2026-11-25 | 🟢 窗口内 | 418 | 1011 | 0 | ✅ 起来了 |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | 2026-11-25 | 🚀 爆发 | 8027 | 0 | 49 | 仓库没了 |
| [zero5122/offline-file-converter-windows](https://github.com/zero5122/offline-file-converter-windows) | 2026-11-25 | 🚀 爆发 | 1059 | 0 | 0 | 仓库没了 |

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
