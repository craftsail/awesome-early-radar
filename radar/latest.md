# early-radar 选题雷达 · 2026-12-08

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 105 个，细查前 20 个 · 比上次 = 和 2026-12-07 那次比 · 生成于 2026-12-08 10:39 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 4 个 · Show HN ✅ 22 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 2 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 6 个 · 🟡 在降温 6 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 7 个
- **今天新出现 6 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [larpcity/larp](https://github.com/larpcity/larp) 平均每天 +3493，见 [爆发](#爆发)
- **复盘**：🚀 爆发 71/114 · 🔴 先核对 35/56 · 🟡 在降温 0/7 · 🔵 已被发现 4/7 · 💤 不活跃 0/1 · 🟢 窗口内 14/33（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [xikhar/pixelcore](https://github.com/xikhar/pixelcore) — An Agent Skill for making pixel art games and animations（近 7 天 +1713，刚发布一周内）
  - [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) — Native desktop apps in Rust, rendered on the CPU.（近 7 天 +1199，比前 7 天快 2.9 倍，在加速）
  - [rokartur/vsrustium](https://github.com/rokartur/vsrustium) — Visual Studio Code, rebuilt in Rust（近 7 天 +998，比前 7 天快 2.2 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 28 个（star 合计 26378），代表：[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 362 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [larpcity/larp](https://github.com/larpcity/larp) | 10406 | 3493 | +3538 | 3 | — | larp · larpcity larp | larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D… |
| 🆕 [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 13330 | 2344 | — | 5.7 | — | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust rewrite of headless Blender built for AI… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 3122 | 1402 | +1919 | 2.2 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| 🆕 [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | 2077 | 652 | +1504 | 3.2 | [35](https://news.ycombinator.com/item?id=50792978) | mflashkv · minimax-ai mflashkv · minimax mflashkv |  |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 5412 | 889 | +770 | 6.1 | [4](https://news.ycombinator.com/item?id=50792935) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 7657 | 724 | +256 | 10.6 | [2](https://news.ycombinator.com/item?id=50801974) | nvdriver · nvdriver nvdriver |  |
| 🆕 [sai2fast/zword](https://github.com/sai2fast/zword) | 751 | 651 | — | 1.2 | — | zword · sai2fast zword · patrick zword | The reverse engineering engine built for AI agents. Decompil… |
| [ibelick/skills](https://github.com/ibelick/skills) | 2664 | 329 | +607 | 8.1 | [5](https://news.ycombinator.com/item?id=48928736) | skills · ibelick skills · julien skills | Making things with agents. |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 1713 | 389 | +600 | 4.4 | — | pixelcore · xikhar pixelcore · shikhar pixelcore | An Agent Skill for making pixel art games and animations |
| 🆕 [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) | 563 | 563 | — | 1 | — | vidu s3 · shengshu-ai vidu s3 · genspi vidu s3 | The open-source repository for Vidu S3: Real-Time Interactio… |
| 🆕 [zhojyu/nedo](https://github.com/zhojyu/nedo) | 1255 | 114 | +535 | 11 | — | nedo · zhojyu nedo · zhou nedo | Implementation for Neural Deformable Optimizer (NeDO), a gen… |
| 🆕 [peroroti1973/biomewright](https://github.com/peroroti1973/biomewright) | 514 | 514 | — | 1 | — | biomewright · peroroti1973 biomewright | <p align="center"<img src="docs/banner.png" alt="Biomewright… |
| 🆕 [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) | 514 | 514 | — | 1 | — | patchmind free api for blender · onuncapca1973 patchmind free api for blender | Free AI for Blender that edits only what you select: draw a… |
| 🆕 [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | 1088 | 273 | +512 | 4 | — | how agentic · datawhalechina how agentic · datawhale how agentic | 📚 《从零开始设计智能体》 |
| 🆕 [bigedpauprof1983/commonvault](https://github.com/bigedpauprof1983/commonvault) | 508 | 508 | — | 1 | — | commonvault · bigedpauprof1983 commonvault | <p align="center"<img src="docs/banner.png" alt="Commonvault… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 89.4 | 🟢 窗口内 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 1713 | +600 | +1713 | +0 | `········▂▃▃█▇▂` | 4 | — | — |
| 2 | 85.1 | 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1616 | +111 | +1199 | +417 | `···▁▂▄▄▂▃█▅▄▂▁` | 10 | — | — |
| 3 | 82.9 | 🟢 窗口内 | [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | Rust | 1454 | +81 | +998 | +456 | `··▁···█▆▄▄▂▂▂▁` | 13 | — | — |
| 4 | 81.4 | 🟢 窗口内 | [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | Rust | 884 | +86 | +884 | +0 | `·········█▅▄▂▁` | 4 | [3](https://news.ycombinator.com/item?id=50762327) | — |
| 5 | 80.6 | 🆕 🟢 窗口内 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 822 | +350 | +822 | +0 | `········▁▂▄▇█▂` | 5 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 6 | 78.8 | 🟢 窗口内 | [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | Rust | 708 | +61 | +708 | +0 | `········██▃▃▃▁` | 5 | — | — |
| 7 | 70.5 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2720 | +251 | +1151 | +1569 | `··▁█▄▃▃▃▁▂▄▃▃▁` | 11 | — | — |
| 8 | 65.5 | 🟡 在降温 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1673 | +67 | +700 | +847 | `▂▂▃▂▃▃█▅▄▃▃▂▂▁` | 15 | — | — |
| 9 | 62.7 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2622 | +191 | +529 | +1135 | `█▆▄▄▃▄▃▂▃▂▂▃▅▁` | 15 | — | — |
| 10 | 62.5 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2224 | +120 | +515 | +1709 | `··▁█▅▃▂▂▁▂▂▁▂▁` | 11 | — | — |
| 11 | 57.9 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2154 | +88 | +327 | +1823 | `▁▁▃▄█▃▂▁▁▂▁▁▂▁` | 15 | — | — |
| 12 | 48 | 🟡 在降温 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1658 | +3 | +121 | +1537 | `·█▃▄▃▂▂▁▁▁▁▁▁·` | 14 | — | — |
| 13 | 47.3 | 🔴 先核对 | [ibelick/skills](https://github.com/ibelick/skills) | Markdown | 2664 | +607 | +2660 | +4 | `·····▁▁▁▁▁▃█▄▁` | 8 | [5](https://news.ycombinator.com/item?id=48928736) | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 42 | 🆕 🔴 先核对 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1088 | +512 | +1088 | +0 | `·········▁·█▆▂` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 40.6 | 🆕 🔴 先核对 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 873 | — | +873 | +0 | `········▂▂▁▄█▁` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 40.5 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1211 | +100 | +860 | +351 | `·····▅█▅▆▆▅▇▄▁` | 7 | [157](https://news.ycombinator.com/item?id=50752625) | — |
| 17 | 39.7 | 🆕 🔴 先核对 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 751 | — | +751 | +0 | `···········▁█▂` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 39 | 🆕 🔴 先核对 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 659 | — | +659 | +0 | `············█▂` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 36.4 | 🆕 🔴 先核对 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 428 | — | +428 | +0 | `···········▂█▅` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 20.1 | 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 818 | +60 | +818 | +0 | `········▁█▁▁▂·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 679 | 30 | 37117 | [ibelick/skills](https://github.com/ibelick/skills)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `rust` | 288 | 30 | 35053 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp` | 241 | 30 | 24489 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[sol1560/Captae](https://github.com/sol1560/Captae)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `local-first` | 75 | 30 | 10920 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 28 | 26378 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `codex` | 23 | 21445 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `ai-agents` | 19 | 16809 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `windows` | 18 | 17500 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `agent-skills` | 15 | 14559 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)、[Aaryan1524/Visualize](https://github.com/Aaryan1524/Visualize) |
| `self-hosted` | 12 | 7740 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[hyscaler/HyScribe](https://github.com/hyscaler/HyScribe) |
| `llm` | 11 | 9629 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| `open-source` | 11 | 4827 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) |
| `mcp-server` | 10 | 7804 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `typescript` | 10 | 6830 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `cursor` | 9 | 10112 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `developer-tools` | 9 | 4085 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[allswebtech/hoprig](https://github.com/allswebtech/hoprig) |

**语言分布**：Rust 36 · TypeScript 22 · Python 17 · JavaScript 11 · Go 5 · HTML 5 · C++ 2 · C# 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [xikhar/pixelcore](https://github.com/xikhar/pixelcore) · 🟢 窗口内 · 89.4 分

> An Agent Skill for making pixel art games and animations

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1713 | +1713 | +0 | 152 | 4 | JavaScript | MIT | 12-04（4 天前） | 2 天前 |

- **近 14 天每天新增**：`········▂▃▃█▇▂` 0 0 0 0 0 0 0 0 96 206 169 650 527 65
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 85.1 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1616 | +1199 | +417 | 90 | 5 | Rust | Apache-2.0 | 11-28（10 天前） | 今天 |

- **近 14 天每天新增**：`···▁▂▄▄▂▃█▅▄▂▁` 0 0 0 11 50 181 175 96 104 474 242 171 96 16
- **势头**：比前 7 天快 2.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [rokartur/vsrustium](https://github.com/rokartur/vsrustium) · 🟢 窗口内 · 82.9 分

> Visual Studio Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1454 | +998 | +456 | 85 | 47 | Rust | Apache-2.0 | 11-25（13 天前） | 今天 |

- **近 14 天每天新增**：`··▁···█▆▄▄▂▂▂▁` 0 0 2 0 0 0 454 350 208 187 91 79 76 7
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) · 🟢 窗口内 · 81.4 分

> From-scratch arm64 OS in Rust with a desktop, written entirely by LLMs. Zero dependencies, 739 KiB kernel.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 884 | +884 | +0 | 101 | 2 | Rust | MIT | 12-04（4 天前） | 4 天前 |

- **近 14 天每天新增**：`·········█▅▄▂▁` 0 0 0 0 0 0 0 0 0 388 248 164 77 7
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=50762327)）
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. 🆕 [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟢 窗口内 · 80.6 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 822 | +822 | +0 | 43 | 36 | Rust | — | 12-03（5 天前） | 今天 |

- **近 14 天每天新增**：`········▁▂▄▇█▂` 0 0 0 0 0 0 0 0 7 27 159 282 323 24
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) · 🟢 窗口内 · 78.8 分

> Lightweight native Discord client for Windows, Linux and macOS, written in Rust. No Electron, no browser engine.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 708 | +708 | +0 | 86 | 116 | Rust | — | 12-02（5 天前） | 今天 |

- **近 14 天每天新增**：`········██▃▃▃▁` 0 0 0 0 0 0 0 0 239 246 82 78 55 8
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`desktop-app` `discord` `discord-client` `egui` `electron-alternative` `lightweight` `linux` `macos` `native-app` `rust` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟡 在降温 · 70.5 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2720 | +1151 | +1569 | 58 | 0 | Rust | AGPL-3.0 | 11-26（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁█▄▃▃▃▁▂▄▃▃▁` 0 0 1 735 312 262 259 257 18 105 328 194 216 33
- **势头**：只有前 7 天的 73%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟡 在降温 · 65.5 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1673 | +700 | +847 | 148 | 97 | Rust | GPL-3.0 | 11-22（15 天前） | 今天 |

- **近 14 天每天新增**：`▂▂▃▂▃▃█▅▄▃▃▂▂▁` 55 54 100 73 83 100 382 224 145 100 92 74 57 8
- **势头**：只有前 7 天的 83%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟡 在降温 · 62.7 分

> Native YouTube client for Windows, Linux and Android, with SponsorBlock, DeArrow and Return YouTube Dislike built in. No ads, no tracking.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2622 | +529 | +1135 | 274 | 131 | Rust | MIT | 11-22（15 天前） | 今天 |

- **近 14 天每天新增**：`█▆▄▄▃▄▃▂▃▂▂▃▅▁` 333 248 135 135 80 129 75 38 73 38 68 118 185 9
- **势头**：只有前 7 天的 47%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟡 在降温 · 62.5 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2224 | +515 | +1709 | 278 | 10 | Rust | AGPL-3.0 | 11-26（11 天前） | 5 天前 |

- **近 14 天每天新增**：`··▁█▅▃▂▂▁▂▂▁▂▁` 0 0 24 842 492 225 126 84 53 127 77 54 104 16
- **势头**：只有前 7 天的 30%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [ibelick/skills](https://github.com/ibelick/skills) — 一天进了一半以上的 star，但 HN 上没火过
- [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) — 一天进了一半以上的 star，但 HN 上没火过
- [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) — 一天进了一半以上的 star，但 HN 上没火过
- [sai2fast/zword](https://github.com/sai2fast/zword) — 一天进了一半以上的 star，但 HN 上没火过
- [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) — 一天进了一半以上的 star，但 HN 上没火过
- [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — 一天进了一半以上的 star，但 HN 上没火过
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 362 | 80 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 350 | 174 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 290 | 96 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 238 | 102 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 189 | 61 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 186 | 33 | [Show HN: Scene.p10node – A handbook of camera angles, shots and film technique](https://scene.p10node.org/en) | [HN](https://news.ycombinator.com/item?id=50734761) |
| 178 | 76 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 169 | 17 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 152 | 52 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 141 | 44 | [Show HN: Low-Poly Version of Helsinki](https://helsinki.catjam.fi/) | [HN](https://news.ycombinator.com/item?id=50792969) |
| 109 | 20 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 103 | 78 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 96 | 31 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) | [HN](https://news.ycombinator.com/item?id=50772972) |
| 94 | 82 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |
| 70 | 16 | [Show HN:GVX - Unprivileged Linux Containers via gVisor (macOS, Windows, Android)](https://github.com/gfire-sigs/gvx) | [HN](https://news.ycombinator.com/item?id=50774390) |
| 69 | 39 | [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) | [HN](https://news.ycombinator.com/item?id=50715415) |
| 66 | 17 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 58 | 15 | [Show HN: Code like a Viking (Hávamál programming language)](https://joisig.com/code-like-a-viking) | [HN](https://news.ycombinator.com/item?id=50727375) |
| 55 | 56 | [Show HN: Custom X64-86 Operating System Written from Scratch](https://github.com/adriantips/boltossource) | [HN](https://news.ycombinator.com/item?id=50741720) |
| 55 | 19 | [Show HN: Plastic disk force chain simulator](https://forcechains.jkool.dev/) | [HN](https://news.ycombinator.com/item?id=50765469) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 107 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 6617★ |
| 13 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 1333★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 125759★ |
| 38 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11629★ |
| 81 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27434★ |
| 81 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 17 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93972★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95090★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4136★ |
| 26 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7414★ |
| 44 | [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018) | A benchmark with three proxy levels evaluates how code agents and omni-reference video models interact in agentic 3D previsualization for co… | 💡 [PrevisWorld/PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) 237★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 70188★ |
| 19 | [BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation](https://huggingface.co/papers/2612.04855) | BLIP-3D unifies text-to-3D, image-to-3D, and multi-view-to-3D generation by conditioning a shared native 3D generator on vision-language and… | 💡 [SalesforceAIResearch/BLIP-3D](https://github.com/SalesforceAIResearch/BLIP-3D) 34★ |
| 219 | [SkillOpt: Executive Strategy for Self-Evolving Agent Skills](https://huggingface.co/papers/2605.23904) | SkillOpt introduces a systematic text-space optimizer for agent skills that trains skills as external agent state with stable updates and ze… | [microsoft/SkillOpt](https://github.com/microsoft/SkillOpt) 19747★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25534★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 71608★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20551★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33279★ |
| 27 | [Inverse VFX: Recovering Executable Effect Trees from Text and Video](https://huggingface.co/papers/2612.03822) | Generative models now produce convincing 3D assets and 4D dynamics, yet the real-time visual effects (VFX) used throughout games and film re… | [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A) 1662★ |
| 46 | [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://huggingface.co/papers/2612.03411) | Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically… | 💡 [NVlabs/USDCraft](https://github.com/NVlabs/USDCraft) 275★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 9 | [cohere transcribe 2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | automatic-speech-recognition | 332 | 1 |
| 21 | [vidu s3](https://huggingface.co/GensPI/Vidu-S3) | image-to-video | 199 | 1 |
| 32 | [cohere transcribe 2.0 nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | automatic-speech-recognition | 145 | 1 |
| 47 | [vggt omega](https://huggingface.co/facebook/VGGT-Omega) | — | 1047 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 30 | 22 | [The Tech Stack for My First Book](https://refactoringenglish.com/blog/tech-stack-first-book/) | `programming` | [讨论](https://lobste.rs/s/kffzv8/tech_stack_for_my_first_book) |
| 28 | 10 | [Document Everything](https://gracefulliberty.com/articles/document-everything/) | `practices` | [讨论](https://lobste.rs/s/y9vqdq/document_everything) |
| 49 | 26 | [Sans AI reads fine to AI. It doesn't read at all to me](https://xogium.me/sans-ai-reads-fine-to-ai) | `a11y` | [讨论](https://lobste.rs/s/zvdlk0/sans_ai_reads_fine_ai_it_doesn_t_read_at_all) |
| 13 | 3 | [Gödel’s letter to von Neumann](https://www.cs.cmu.edu/~cdm/resources/GoedelvonNeumann.pdf) | `math` `pdf` | [讨论](https://lobste.rs/s/7v6byd/godel_s_letter_von_neumann) |
| 25 | 35 | [Economics be damned](https://blog.happyfellow.dev/economics-be-damned/) | `practices` | [讨论](https://lobste.rs/s/umppdv/economics_be_damned) |
| 17 | 0 | [Finding a zero-day RCE in Zoom's custom video codec](https://mrbruh.com/zoom/) | `security` | [讨论](https://lobste.rs/s/8fy0mt/finding_zero_day_rce_zoom_s_custom_video) |
| 17 | 3 | [Unprivileged Linux TCP port hijack (CVE-2026-143532)](https://agus.red/writeups/tcp-port-hijack/) | `linux` `security` | [讨论](https://lobste.rs/s/cwtdvk/unprivileged_linux_tcp_port_hijack_cve) |
| 11 | 13 | [Modern cryptography is fast, so you have no excuse for continuing to use C and Assembly](https://kerkour.com/rust-fast-cryptography) | `cryptography` `rust` | [讨论](https://lobste.rs/s/2rjlel/modern_cryptography_is_fast_so_you_have_no) |
| 11 | 4 | [If you use Tokio, you should override the default allocator](https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/) | `performance` `rust` | [讨论](https://lobste.rs/s/vew2gy/if_you_use_tokio_you_should_override) |
| 32 | 84 | [Yes, P-256 is probably cooked](https://www.int08h.com/post/how-cooked-are-your-keys/) | `security` | [讨论](https://lobste.rs/s/vjmkx5/yes_p_256_is_probably_cooked) |
| 29 | 3 | [Security incident follow-up](https://hex.pm/blog/security-incident-follow-up) | `elixir` `erlang` `gleam` `security` | [讨论](https://lobste.rs/s/kyajp0/security_incident_follow_up) |
| 2 | 0 | [Playing Whack-a-Mole with Syslinux](https://sigma-star.at/blog/2026/12/playing-whack-a-mole-with-syslinux/) | `linux` | [讨论](https://lobste.rs/s/rmsuoi/playing_whack_mole_with_syslinux) |
| 13 | 1 | [How to Stop Generic Type Explosion in Rust](https://edvong.com/stop-generic-type-explosion/) | `compilers` `rust` | [讨论](https://lobste.rs/s/gx3op0/how_stop_generic_type_explosion_rust) |
| 18 | 2 | [GitHub needs collective moderation primitives](https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) | `culture` | [讨论](https://lobste.rs/s/xjqjem/github_needs_collective_moderation) |
| 17 | 29 | [What are you doing this week?](https://lobste.rs/s/31am7r) | `ask` `programming` | [讨论](https://lobste.rs/s/31am7r/what_are_you_doing_this_week) |
| 4 | 1 | [Practical recommendations from the NSA cryptography advisory](https://hashman.ca/nsa-advisory/) | `cryptography` `security` | [讨论](https://lobste.rs/s/htwgu1/practical_recommendations_from_nsa) |
| 1 | 0 | [How is ARM so cheap??](https://blog.costgraph.ai/how-is-arm-so-cheap/) | `linux` | [讨论](https://lobste.rs/s/qstuhc/how_is_arm_so_cheap) |
| 5 | 1 | [What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) | `ai` `math` | [讨论](https://lobste.rs/s/hrz9tm/what_ai_math_is_like_look_into_sub_n_log_n) |
| 17 | 2 | [The CertiRocq Verified Compiler](https://zoep.github.io/blog/2026/12/04/certirocq-verified-compiler/) | `compilers` `formalmethods` | [讨论](https://lobste.rs/s/hcx5ym/certirocq_verified_compiler) |
| 18 | 2 | [How I Found an RCE on www.google.com](https://simonkoeck.com/writeups/google-formbox-django-template-rce) | `security` | [讨论](https://lobste.rs/s/nfuztb/how_i_found_rce_on_www_google_com) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 118 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 114 | 71 | 62% | 0 天 |
| 🔴 先核对 | 56 | 35 | 62% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 7 | 4 | 57% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 33 | 14 | 42% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 2026-11-24 | 🚀 爆发 | 1414 | 8881 | 0 | ✅ 起来了 |
| [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) | 2026-11-24 | 🚀 爆发 | 2686 | 5925 | 632 | ✅ 起来了 |
| [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) | 2026-11-24 | 🔴 先核对 | 628 | 1101 | 0 | 没起来 |
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | 2026-11-24 | 🚀 爆发 | 6883 | 0 | 1 | 仓库没了 |
| [RyanLebedev6104/robrun-cheat](https://github.com/RyanLebedev6104/robrun-cheat) | 2026-11-24 | 🚀 爆发 | 535 | 0 | 0 | 仓库没了 |
| [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | 2026-11-24 | 🔴 先核对 | 547 | 1064 | 0 | 没起来 |
| [ivall/xcl](https://github.com/ivall/xcl) | 2026-11-24 | 🚀 爆发 | 5630 | 0 | 0 | 仓库没了 |
| [qianyiai/kurocat](https://github.com/qianyiai/kurocat) | 2026-11-24 | 🟢 窗口内 | 503 | 3133 | 0 | ✅ 起来了 |
| [ubiquitarianism/leonida](https://github.com/ubiquitarianism/leonida) | 2026-11-24 | 🚀 爆发 | 829 | 0 | 0 | 仓库没了 |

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
