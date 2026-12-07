# early-radar 选题雷达 · 2026-12-07

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 105 个，细查前 20 个 · 比上次 = 和 2026-12-06 那次比 · 生成于 2026-12-07 07:36 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 20 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 2 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 6 个 · 🟡 在降温 7 个 · 🔵 已被发现 3 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [larpcity/larp](https://github.com/larpcity/larp) 平均每天 +3708，见 [爆发](#爆发)
- **复盘**：🚀 爆发 69/112 · 🔴 先核对 35/54 · 🟡 在降温 0/7 · 🔵 已被发现 4/7 · 💤 不活跃 0/1 · 🟢 窗口内 13/32（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [rokartur/vsrustium](https://github.com/rokartur/vsrustium) — Visual Studio Code, rebuilt in Rust（近 7 天 +1371，比前 7 天快 685.5 倍，在加速）
  - [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) — Native desktop apps in Rust, rendered on the CPU.（近 7 天 +1262，比前 7 天快 5.2 倍，在加速）
  - [Lemxy/WinRust](https://github.com/Lemxy/WinRust) — Windows shell replacement in Rust: taskbar, file manager, NT…（近 7 天 +1020，比前 7 天快 2.0 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 24574），代表：[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) — 348 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [larpcity/larp](https://github.com/larpcity/larp) | 6868 | 3708 | — | 1.9 | — | larp · larpcity larp | larp (CNF Build) - GPL-3.0-or-later Xbox Series to Windows D… |
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 11746 | 2576 | +1501 | 4.6 | [4](https://news.ycombinator.com/item?id=50758319) | forma · wrong-nebula forma · nebula forma | A 1.2 MB pure-Rust rewrite of headless Blender built for AI… |
| 🆕 [ibelick/skills](https://github.com/ibelick/skills) | 2057 | 295 | +1520 | 7 | [5](https://news.ycombinator.com/item?id=48928736) | skills · ibelick skills · julien skills | Making things with agents. |
| 🆕 [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 1203 | 1094 | — | 1.1 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 4642 | 936 | +759 | 5 | [3](https://news.ycombinator.com/item?id=50727711) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 7401 | 783 | +267 | 9.5 | — | nvdriver · nvdriver nvdriver |  |
| [openai/mcpfs](https://github.com/openai/mcpfs) | 2699 | 503 | +737 | 5.4 | [136](https://news.ycombinator.com/item?id=50773105) | mcpfs · openai mcpfs | MCP Filesystem Tools |
| 🆕 [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 1113 | 339 | +655 | 3.3 | — | pixelcore · xikhar pixelcore · shikhar pixelcore | An Agent Skill for making pixel art games and animations |
| 🆕 [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) | 1038 | 399 | +633 | 2.6 | [17](https://news.ycombinator.com/item?id=50776430) | formal papers · google-deepmind formal papers · google formal papers | Open collection of machine-checked mathematical and computer… |
| [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | 1580 | 590 | +374 | 2.7 | — | blender ai mcp addon · okimesem1983 blender ai mcp addon | AI assistant and MCP server for Blender: visual chat, scene… |
| 🆕 [atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows) | 689 | 570 | — | 1.2 | — | vphone windows · atomsprout vphone windows | Run full iOS as a windowed app on x86-64 Windows: an emulate… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 6461 | 538 | +271 | 12 | [240](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-… |
| [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | 3568 | 293 | +510 | 12.2 | [142](https://news.ycombinator.com/item?id=50717499) | unlimited svg · baidu unlimited svg | Unlimited SVG Works: Trace On — Projection of Visual Worlds… |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 5914 | 498 | +224 | 11.9 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 4859 | 460 | +138 | 10.6 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 86.7 | 🟢 窗口内 | [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | Rust | 1373 | +81 | +1371 | +2 | `···▁···█▆▄▄▂▂·` | 11 | — | — |
| 2 | 85.7 | 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1505 | +177 | +1262 | +243 | `····▁▂▄▄▂▃█▅▄·` | 8 | — | — |
| 3 | 83.1 | 🟢 窗口内 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 2921 | +205 | +1020 | +519 | `▂▂▂▂▁▂▃▃▂▂▁█▄·` | 19 | — | — |
| 4 | 83.1 | 🟢 窗口内 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1606 | +71 | +1015 | +514 | `▂▂▂▃▂▃▃█▅▄▃▃▂·` | 14 | — | — |
| 5 | 80.2 | 🟢 窗口内 | [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | Rust | 798 | +167 | +798 | +0 | `··········█▅▄·` | 2 | [3](https://news.ycombinator.com/item?id=50762327) | — |
| 6 | 77.7 | 🟢 窗口内 | [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | Rust | 647 | +74 | +647 | +0 | `·········██▃▃·` | 4 | — | — |
| 7 | 70.6 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2469 | +190 | +1159 | +1310 | `···▁█▄▃▃▃▁▂▄▃·` | 10 | — | — |
| 8 | 62.6 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2104 | +50 | +520 | +1584 | `···▁█▅▃▂▂▁▂▂▁·` | 10 | — | — |
| 9 | 60.1 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2431 | +115 | +406 | +1693 | `█▅▄▃▃▂▂▂▁▂▁▂▂·` | 14 | — | — |
| 10 | 58.4 | 🟡 在降温 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1659 | +153 | +342 | +618 | `▇▇▅▃▄▅▄▃▃▂▂▃█·` | 16 | — | — |
| 11 | 58.1 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2066 | +52 | +331 | +1734 | `▁▁▁▃▄█▃▂▁▁▂▁▁·` | 14 | — | — |
| 12 | 52.3 | 🟡 在降温 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 1047 | +26 | +185 | +862 | `··▁█▆▃▂▂▁▁▂▂▂·` | 10 | — | — |
| 13 | 51.5 | 🟡 在降温 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1655 | +8 | +172 | +1483 | `··█▃▄▃▂▂▁▁▁▁▁·` | 13 | — | — |
| 14 | 47.4 | 🔵 已被发现 | [openai/mcpfs](https://github.com/openai/mcpfs) | Rust | 2699 | +737 | +2699 | +0 | `·······▁▁▁▂█▄·` | 5 | [136](https://news.ycombinator.com/item?id=50773105) | — |
| 15 | 45.8 | 🆕 🔴 先核对 | [ibelick/skills](https://github.com/ibelick/skills) | Markdown | 2057 | +1520 | +2055 | +2 | `······▁▁▁▁▁▃█·` | 6 | [5](https://news.ycombinator.com/item?id=48928736) | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 44.2 | 🔴 先核对 | [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | — | 1580 | +374 | +1580 | +0 | `··········▆█▅·` | 2 | — | fork 不到 star 的 1% |
| 17 | 42.1 | 🆕 🔴 先核对 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 1113 | +655 | +1113 | +0 | `·········▂▃▃█·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 41.4 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1111 | +195 | +988 | +123 | `······▅█▅▆▆▅▇·` | 6 | [156](https://news.ycombinator.com/item?id=50752625) | — |
| 19 | 38 | 🔵 已被发现 | [finiteloop/truss](https://github.com/finiteloop/truss) | Rust | 861 | +11 | +559 | +302 | `······█▅▆▄▂▂▁·` | 7 | [131](https://news.ycombinator.com/item?id=50733838) | — |
| 20 | 19.9 | 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 758 | -1 | +758 | +0 | `·········▁█▁▁·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 682 | 30 | 35099 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ibelick/skills](https://github.com/ibelick/skills) |
| `rust` | 276 | 30 | 34925 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust)、[beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 231 | 30 | 26965 | [openai/mcpfs](https://github.com/openai/mcpfs)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `local-first` | 73 | 30 | 10749 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 24574 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `codex` | 24 | 20959 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `ai-agents` | 19 | 17020 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) |
| `windows` | 18 | 17269 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[zortos293/XSEmu](https://github.com/zortos293/XSEmu) |
| `agent-skills` | 14 | 13382 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `mcp-server` | 12 | 9996 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon)、[21stware/bowel](https://github.com/21stware/bowel) |
| `self-hosted` | 11 | 7045 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[hyscaler/HyScribe](https://github.com/hyscaler/HyScribe) |
| `tauri` | 10 | 9167 | [sol1560/Captae](https://github.com/sol1560/Captae)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher) |
| `open-source` | 10 | 3965 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[arwidcool/BetterSPICE](https://github.com/arwidcool/BetterSPICE) |
| `cursor` | 9 | 9518 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `llm` | 9 | 8774 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `desktop-app` | 9 | 7958 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |

**语言分布**：Rust 35 · TypeScript 25 · Python 16 · JavaScript 8 · Go 7 · HTML 5 · C++ 2 · C# 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [rokartur/vsrustium](https://github.com/rokartur/vsrustium) · 🟢 窗口内 · 86.7 分

> Visual Studio Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1373 | +1371 | +2 | 79 | 56 | Rust | Apache-2.0 | 11-25（11 天前） | 今天 |

- **近 14 天每天新增**：`···▁···█▆▄▄▂▂·` 0 0 0 2 0 0 0 455 351 209 187 92 77 0
- **势头**：比前 7 天快 685.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 85.7 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1505 | +1262 | +243 | 86 | 18 | Rust | Apache-2.0 | 11-28（8 天前） | 今天 |

- **近 14 天每天新增**：`····▁▂▄▄▂▃█▅▄·` 0 0 0 0 11 50 182 175 96 104 474 243 170 0
- **势头**：比前 7 天快 5.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [Lemxy/WinRust](https://github.com/Lemxy/WinRust) · 🟢 窗口内 · 83.1 分

> Windows shell replacement in Rust: taskbar, file manager, NTFS search, task manager, disk cleaner. One installer exe.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2921 | +1020 | +519 | 174 | 84 | Rust | Apache-2.0 | 11-17（19 天前） | 3 天前 |

- **近 14 天每天新增**：`▂▂▂▂▁▂▃▃▂▂▁█▄·` 90 82 73 58 27 61 128 115 83 60 35 521 206 0
- **势头**：比前 7 天快 2.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟢 窗口内 · 83.1 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1606 | +1015 | +514 | 143 | 87 | Rust | GPL-3.0 | 11-22（14 天前） | 今天 |

- **近 14 天每天新增**：`▂▂▂▃▂▃▃█▅▄▃▃▂·` 49 55 54 100 73 83 100 382 224 145 100 92 72 0
- **势头**：比前 7 天快 2.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) · 🟢 窗口内 · 80.2 分

> From-scratch arm64 OS in Rust with a desktop, written entirely by LLMs. Zero dependencies, 739 KiB kernel.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 798 | +798 | +0 | 91 | 2 | Rust | MIT | 12-04（2 天前） | 2 天前 |

- **近 14 天每天新增**：`··········█▅▄·` 0 0 0 0 0 0 0 0 0 0 388 248 162 0
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=50762327)）
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) · 🟢 窗口内 · 77.7 分

> Lightweight native Discord client for Windows, Linux and macOS, written in Rust. No Electron, no browser engine.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 647 | +647 | +0 | 79 | 86 | Rust | — | 12-02（4 天前） | 今天 |

- **近 14 天每天新增**：`·········██▃▃·` 0 0 0 0 0 0 0 0 0 239 247 83 78 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`desktop-app` `discord` `discord-client` `egui` `electron-alternative` `lightweight` `linux` `macos` `native-app` `rust` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟡 在降温 · 70.6 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2469 | +1159 | +1310 | 54 | 0 | Rust | AGPL-3.0 | 11-26（10 天前） | 今天 |

- **近 14 天每天新增**：`···▁█▄▃▃▃▁▂▄▃·` 0 0 0 1 735 312 262 259 258 18 106 330 188 0
- **势头**：只有前 7 天的 88%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟡 在降温 · 62.6 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2104 | +520 | +1584 | 264 | 7 | Rust | AGPL-3.0 | 11-26（10 天前） | 4 天前 |

- **近 14 天每天新增**：`···▁█▅▃▂▂▁▂▂▁·` 0 0 0 24 843 492 225 126 84 53 127 77 53 0
- **势头**：只有前 7 天的 33%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟡 在降温 · 60.1 分

> Native YouTube client for Windows, Linux and Android, with SponsorBlock, DeArrow and Return YouTube Dislike built in. No ads, no tracking.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2431 | +406 | +1693 | 255 | 135 | Rust | MIT | 11-22（14 天前） | 1 天前 |

- **近 14 天每天新增**：`█▅▄▃▃▂▂▂▁▂▁▂▂·` 626 336 250 135 135 80 131 75 38 73 39 68 113 0
- **势头**：只有前 7 天的 24%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) · 🟡 在降温 · 58.4 分

> Agent skill: turn four pixel art views into fake-3D sprites you can spin. Works with Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Pi.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1659 | +342 | +618 | 138 | 2 | HTML | MIT | 11-20（16 天前） | 8 天前 |

- **近 14 天每天新增**：`▇▇▅▃▄▅▄▃▃▂▂▃█·` 129 127 89 54 62 96 61 53 36 32 28 40 153 0
- **势头**：只有前 7 天的 55%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `claude-code` `codex` `cursor` `fake-3d` `gamedev` `pixel-art` `sprite-stacking` `voxel`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [ibelick/skills](https://github.com/ibelick/skills) — 一天进了一半以上的 star，但 HN 上没火过
- [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) — fork 不到 star 的 1%
- [xikhar/pixelcore](https://github.com/xikhar/pixelcore) — 一天进了一半以上的 star，但 HN 上没火过
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 348 | 168 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 287 | 95 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 272 | 70 | [Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF](https://playground.archlang.uk/) | [HN](https://news.ycombinator.com/item?id=50706368) |
| 237 | 102 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 208 | 100 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 189 | 60 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 178 | 74 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 178 | 28 | [Show HN: Scene.p10node – A handbook of camera angles, shots and film technique](https://scene.p10node.org/en) | [HN](https://news.ycombinator.com/item?id=50734761) |
| 151 | 52 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 127 | 47 | [Show HN: Simulating a 1975 dungeon board game to fix its class balance](https://github.com/someben/dungeon-bang) | [HN](https://news.ycombinator.com/item?id=50706875) |
| 117 | 10 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 109 | 19 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 94 | 81 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |
| 91 | 31 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) | [HN](https://news.ycombinator.com/item?id=50772972) |
| 68 | 39 | [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) | [HN](https://news.ycombinator.com/item?id=50715415) |
| 58 | 15 | [Show HN: Code like a Viking (Hávamál programming language)](https://joisig.com/code-like-a-viking) | [HN](https://news.ycombinator.com/item?id=50727375) |
| 55 | 56 | [Show HN: Custom X64-86 Operating System Written from Scratch](https://github.com/adriantips/boltossource) | [HN](https://news.ycombinator.com/item?id=50741720) |
| 52 | 33 | [Show HN: Self-hosted Docker image registry. One container, two simple accounts](https://github.com/dellarb/registreasy) | [HN](https://news.ycombinator.com/item?id=50740889) |
| 51 | 31 | [Show HN: ZAR – A new archive format with history, deduplication, encryption](https://github.com/brmmm3/zar-rs) | [HN](https://news.ycombinator.com/item?id=50701857) |
| 51 | 15 | [Show HN: ArkType 3.0 – Set-theoretic precompiled TS validator](https://arktype.io/docs/blog/3.0) | [HN](https://news.ycombinator.com/item?id=50749041) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 188 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 3990★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 125654★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27322★ |
| 37 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11407★ |
| 12 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | 💡 [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 891★ |
| 80 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 17 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93890★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7370★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95020★ |
| 46 | [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018) | A benchmark with three proxy levels evaluates how code agents and omni-reference video models interact in agentic 3D previsualization for co… | 💡 [PrevisWorld/PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) 202★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25515★ |
| 48 | [USDCraft v2: Self-Improving Physics-Typed Programmatic Modeling of Everyday Objects for Simulation](https://huggingface.co/papers/2612.03411) | Simulation-ready everyday objects are essential for robot learning in simulation, where policies must handle objects that combine physically… | 💡 [NVlabs/USDCraft](https://github.com/NVlabs/USDCraft) 247★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 70143★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33243★ |
| 50 | [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557) | We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. | 💡 [molinx-ai/Neso](https://github.com/molinx-ai/Neso) 130★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20502★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 71532★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4019★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 37247★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 37248★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 7 | [qwen4 gsq rco](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | text-generation | 654 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 48 | 16 | [The Last Human Release of SQLite](https://hackernoon.com/the-last-human-release-of-sqlite) | `databases` `person` | [讨论](https://lobste.rs/s/cljmxt/last_human_release_sqlite) |
| 18 | 11 | [What are the filter / map / reduce of error handling?](https://ryelang.org/blog/posts/filter-map-reduce-of-error-handling/) | `plt` | [讨论](https://lobste.rs/s/s0vewy/what_are_filter_map_reduce_error_handling) |
| 7 | 1 | [Create your own TLA+ tools](https://ahelwer.ca/post/2026-12-06-tla-tutorial/) | `formalmethods` | [讨论](https://lobste.rs/s/l0hqnc/create_your_own_tla_tools) |
| 21 | 5 | [Intel Xe3 vs Apple M2 bfloat16 gap](https://carette.xyz/posts/intel_xe3_vs_apple_m2_bf16_gap/) | `ai` `hardware` `linux` `mac` | [讨论](https://lobste.rs/s/k23mxz/intel_xe3_vs_apple_m2_bfloat16_gap) |
| 14 | 5 | [Intel Hyper-Threading bug in multiple Core CPU generations](https://www.notebookcheck.net/Intel-finds-Hyper-Threading-bug-affecting-multiple-Core-CPU-generations-but-has-no-fix-for-it.1468434.0.html) | `hardware` | [讨论](https://lobste.rs/s/kghacv/intel_hyper_threading_bug_multiple_core) |
| 39 | 9 | [Embedded Rust from Scratch](https://rodrigodd.github.io/2026/12/05/rust-embedded-from-scratch.html) | `hardware` `rust` | [讨论](https://lobste.rs/s/m5f4ly/embedded_rust_from_scratch) |
| 10 | 13 | [For random numbers on the GPU, encrypt a counter](https://klauria.tech/for-random-numbers-on-the-gpu-encrypt-a-counter/) | `programming` | [讨论](https://lobste.rs/s/hsfd0y/for_random_numbers_on_gpu_encrypt_counter) |
| 118 | 39 | [My second-hand 5G router came with a Tailscale backdoor named after me](https://blog.euhe.eu/posts/second-hand-router-backdoor/) | `security` | [讨论](https://lobste.rs/s/zr7ndo/my_second_hand_5g_router_came_with) |
| 72 | 9 | [Minisign 2 is here](https://00f.net/2026/12/04/minisign2/) | `cryptography` | [讨论](https://lobste.rs/s/iczq80/minisign_2_is_here) |
| 34 | 4 | [Aseprite Model Maker 3D](https://puszke.itch.io/asepritemodelmaker) | `art` `games` | [讨论](https://lobste.rs/s/lzzjns/aseprite_model_maker_3d) |
| 21 | 5 | [How we sped up Forester by 10x](https://www.forester-notes.org/K9UX/) | `ml` `performance` | [讨论](https://lobste.rs/s/e8pig6/how_we_sped_up_forester_by_10x) |
| 3 | 1 | [Avent of TinyGo: //go:inline](https://dave.cheney.net/2026/12/07/avent-of-tinygo-go-inline) | `go` | [讨论](https://lobste.rs/s/8cy20r/avent_tinygo_go_inline) |
| 6 | 0 | [Turning BIRD configuration language into NixOS modules through lexer and parser specifications](https://discourse.nixos.org/t/100-of-bird-configuration-in-nix/81302) | `networking` `nix` `plt` | [讨论](https://lobste.rs/s/qlrrtq/turning_bird_configuration_language) |
| 1 | 0 | [Anonymous Lean proof of resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) | `math` | [讨论](https://lobste.rs/s/fauedj/anonymous_lean_proof_resolution) |
| 4 | 1 | [Expert commentaries on AI-generated mathematical proofs](https://serfatysylvia.github.io/AI-proofs-commentary/AI-proofs-commentary.pdf) | `math` `pdf` | [讨论](https://lobste.rs/s/msspgy/expert_commentaries_on_ai_generated) |
| 13 | 0 | [Trickles: A Stateless Network Stack for Improved Scalability, Resilience, and Flexibility (2005)](https://www.usenix.org/legacy/publications/library/proceedings/nsdi05/tech/full_papers/shieh/shieh_html/index.html) | `networking` | [讨论](https://lobste.rs/s/17y91s/trickles_stateless_network_stack_for) |
| 22 | 14 | [addEventListener discards duplicates](https://devblogs.microsoft.com/oldnewthing/20261204-32/?p=112926/) | `javascript` `web` | [讨论](https://lobste.rs/s/oxoqmc/addeventlistener_discards_duplicates) |
| 19 | 11 | [NixOS deployment tool Colmena 0.6.0 released](https://discourse.nixos.org/t/colmena-0-6-0-released/81681) | `devops` `nix` `release` | [讨论](https://lobste.rs/s/z7o2fl/nixos_deployment_tool_colmena_0_6_0) |
| 60 | 15 | [Software purpose built for Nix](https://fzakaria.com/2026/12/04/software-purpose-built-for-nix) | `nix` | [讨论](https://lobste.rs/s/9brqxl/software_purpose_built_for_nix) |
| 37 | 1 | [Snapshot tests in Gleam: smarter testing, less work](https://youtu.be/0eosFpn0ywo?is=CDIjpVUtGJiHU2DW) | `gleam` `testing` `video` | [讨论](https://lobste.rs/s/xeds0u/snapshot_tests_gleam_smarter_testing) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 114 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 112 | 69 | 61% | 0 天 |
| 🔴 先核对 | 54 | 35 | 64% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 7 | 4 | 57% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 32 | 13 | 40% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 2026-11-23 | 🔵 已被发现 | 2290 | 6862 | 215 | ✅ 起来了 |
| [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | 2026-11-23 | 🔴 先核对 | 626 | 4464 | 0 | ✅ 起来了 |
| [os6/nospeaker](https://github.com/os6/nospeaker) | 2026-11-23 | 🚀 爆发 | 635 | 2255 | 335 | ✅ 起来了，比 HN 早 0 天 |
| [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | 2026-11-23 | 🔴 先核对 | 862 | 3899 | 1 | ✅ 起来了 |
| [pithings/unkernel](https://github.com/pithings/unkernel) | 2026-11-23 | 🚀 爆发 | 1189 | 6672 | 250 | ✅ 起来了 |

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
