# early-radar 选题雷达 · 2026-12-05

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 103 个，细查前 20 个 · 比上次 = 和 2026-12-04 那次比 · 生成于 2026-12-05 07:12 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 5 个 · Show HN ✅ 28 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 2 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 7 个 · 🟡 在降温 5 个 · 🔵 已被发现 2 个 · 💤 不活跃 0 个 · 🔴 先核对 6 个
- **今天新出现 6 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 平均每天 +3208，见 [爆发](#爆发)
- **复盘**：🚀 爆发 66/109 · 🔴 先核对 32/51 · 🟡 在降温 0/7 · 🔵 已被发现 3/6 · 💤 不活跃 0/1 · 🟢 窗口内 13/32（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [xikhar/papercraft](https://github.com/xikhar/papercraft) — Agent skill to build games, interactive scenes, web pages an…（近 7 天 +1430，和前 7 天差不多）
  - [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) — The AI-native screen recorder. Record your screen and talk;…（近 7 天 +1363，比前 7 天快 2.2 倍，在加速）
  - [rokartur/vsrustium](https://github.com/rokartur/vsrustium) — Visual Studio Code, rebuilt in Rust（近 7 天 +1202，比前 7 天快 601.0 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 31 个（star 合计 33960），代表：[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：7 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — 634 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 8161 | 3208 | +3074 | 2.5 | [3](https://news.ycombinator.com/item?id=50745757) | forma · wrong-nebula forma · nebula forma | A 1.2 MB pure-Rust rewrite of headless Blender built for AI… |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 3369 | 1145 | +1170 | 2.9 | [3](https://news.ycombinator.com/item?id=50727711) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | 1487 | 612 | +917 | 2.4 | [5](https://news.ycombinator.com/item?id=50736541) | lyra · luka0x12 lyra · luka lyra | A 326M-parameter decoder-only Transformer trained from scrat… |
| 🆕 [nvdriver/nvdriver](https://github.com/nvdriver/nvdriver) | 6716 | 903 | — | 7.4 | — | nvdriver · nvdriver nvdriver |  |
| 🆕 [tyr0nsur/Darner](https://github.com/tyr0nsur/Darner) | 1361 | 132 | +733 | 10.3 | — | darner · tyr0nsur darner | Darner: an emulator for Xbox Series X/S games on Windows PCs… |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 6520 | 476 | +697 | 13.7 | [215](https://news.ycombinator.com/item?id=50596155) | fast anything · el4cteo fast anything | Don't rewrite it in Rust. Rewrite the 5% that's slow: profil… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 8486 | 637 | +127 | 13.3 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 5895 | 590 | +349 | 10 | [240](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Beyond Linux, CUDA, and the OS: bare-metal UEFI Ring-0 self-… |
| 🆕 [MiniMax-AI/MiniMax-M4](https://github.com/MiniMax-AI/MiniMax-M4) | 945 | 471 | +584 | 2 | [564](https://news.ycombinator.com/item?id=50747624) | minimax m4 · minimax-ai minimax m4 · minimax minimax m4 |  |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 5541 | 562 | +328 | 9.9 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 4597 | 537 | +224 | 8.6 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | 1084 | 157 | +530 | 6.9 | — | cpui · deeix-ai cpui | Native desktop apps in Rust, rendered on the CPU. |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 4871 | 509 | +135 | 9.6 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) | 1780 | 181 | +506 | 9.8 | — | americaslauncher · isaac-btw americaslauncher | A modern Windows launcher that automatically sets up, update… |
| 🆕 [rinbayconra1977/mit-institute-free-ai-api](https://github.com/rinbayconra1977/mit-institute-free-ai-api) | 469 | 469 | — | 1 | — | mit institute free ai api · rinbayconra1977 mit institute free ai api | Massachusetts Institute of Technology - Institute of AI. Fre… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 87.2 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 2932 | +166 | +1430 | +1391 | `▄▄▃▂▃▄█▇▇▅▄▄▃·` | 14 | — | — |
| 2 | 86.6 | 🟢 窗口内 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 1982 | +69 | +1363 | +619 | `·▁▁▁▁▃▄█▃▂▁▁▂·` | 12 | — | — |
| 3 | 85.1 | 🟢 窗口内 | [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | Rust | 1204 | — | +1202 | +2 | `·····▁···█▆▄▄·` | 9 | — | — |
| 4 | 85 | 🟢 窗口内 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 1932 | +75 | +1192 | +740 | `·····▁█▄▄▃▃▁▂·` | 8 | — | — |
| 5 | 84.1 | 🟢 窗口内 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 1974 | +145 | +1106 | +868 | `·····▁█▅▃▂▂▁▂·` | 8 | — | — |
| 6 | 83.7 | 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 1084 | +530 | +1073 | +11 | `······▁▂▄▄▂▃█·` | 6 | — | — |
| 7 | 83.3 | 🟢 窗口内 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1441 | +131 | +1031 | +410 | `▁▂▂▂▂▃▂▃▃█▅▄▃·` | 12 | — | — |
| 8 | 65.7 | 🟡 在降温 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2707 | +64 | +712 | +1978 | `▄▅▆▇█▅▄▄▄▃▃▂▂·` | 13 | — | — |
| 9 | 61.8 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 2202 | +53 | +484 | +754 | `█▄▃▃▃▂▂▂▄▄▃▂▂·` | 17 | — | — |
| 10 | 60.8 | 🟡 在降温 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1627 | +20 | +434 | +1193 | `····█▃▄▃▂▂▁▁▁·` | 11 | — | — |
| 11 | 60.7 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2248 | +83 | +433 | +1815 | `▂▄█▅▄▃▃▂▂▂▁▂▁·` | 12 | — | — |
| 12 | 55.8 | 🟡 在降温 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 975 | +28 | +263 | +712 | `····▁█▆▃▂▂▁▁▂·` | 8 | — | — |
| 13 | 40.3 | 🔵 已被发现 | [finiteloop/truss](https://github.com/finiteloop/truss) | Rust | 827 | +92 | +827 | +0 | `········█▅▆▄▂·` | 5 | [130](https://news.ycombinator.com/item?id=50733838) | — |
| 14 | 40.1 | 🆕 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 799 | +246 | +799 | +0 | `········▅█▅▆▆·` | 4 | [148](https://news.ycombinator.com/item?id=50752625) | — |
| 15 | 39 | 🔴 先核对 | [mocasus/unprompted](https://github.com/mocasus/unprompted) | JavaScript | 659 | +60 | +659 | +0 | `·······█▁▂▁▂▂·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 37.1 | 🆕 🔴 先核对 | [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) | Rust | 486 | — | +486 | +0 | `···········██·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 36.8 | 🆕 🔴 先核对 | [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) | — | 463 | — | +463 | +0 | `············█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 36.5 | 🆕 🔴 先核对 | [openai/mcpfs](https://github.com/openai/mcpfs) | Rust | 441 | — | +441 | +0 | `·········▂▃▂█·` | 3 | [3](https://news.ycombinator.com/item?id=50747050) | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 32.1 | 🆕 🔴 先核对 | [brickpigeonport/LocalSend-Connect](https://github.com/brickpigeonport/LocalSend-Connect) | — | 209 | — | +209 | +0 | `···········█··` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 19.9 | 🆕 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 753 | — | +753 | +0 | `···········▁█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 706 | 30 | 39935 | [xikhar/papercraft](https://github.com/xikhar/papercraft)、[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `rust` | 258 | 30 | 33854 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[voyager-so/vork](https://github.com/voyager-so/vork)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 225 | 30 | 27143 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `local-first` | 70 | 30 | 11032 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 31 | 33960 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `codex` | 25 | 22302 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `ai-agents` | 22 | 22100 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[voyager-so/vork](https://github.com/voyager-so/vork)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `windows` | 20 | 19607 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `agent-skills` | 15 | 16861 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[voyager-so/vork](https://github.com/voyager-so/vork)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `macos` | 12 | 10864 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[21stware/bowel](https://github.com/21stware/bowel) |
| `developer-tools` | 12 | 5494 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[devvmhq/devvm](https://github.com/devvmhq/devvm) |
| `tauri` | 11 | 11606 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `mcp-server` | 11 | 6654 | [21stware/bowel](https://github.com/21stware/bowel)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[mocasus/unprompted](https://github.com/mocasus/unprompted) |
| `open-source` | 10 | 7905 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `desktop-app` | 10 | 7893 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |
| `self-hosted` | 10 | 6319 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[DuskBotAI/duskbot](https://github.com/DuskBotAI/duskbot) |

**语言分布**：Rust 32 · TypeScript 24 · Python 18 · JavaScript 12 · Go 6 · HTML 4 · C++ 2 · C# 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 87.2 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2932 | +1430 | +1391 | 273 | 8 | JavaScript | MIT | 11-21（14 天前） | 7 天前 |

- **近 14 天每天新增**：`▄▄▃▂▃▄█▇▇▅▄▄▃·` 171 219 137 93 122 192 457 383 364 235 165 176 107 0
- **势头**：和前 7 天差不多
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) · 🟢 窗口内 · 86.6 分

> The AI-native screen recorder. Record your screen and talk; the people you share it with and your AI agents both get it.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1982 | +1363 | +619 | 4294 | 187 | Rust | Apache-2.0 | 11-22（12 天前） | 今天 |

- **近 14 天每天新增**：`·▁▁▁▁▃▄█▃▂▁▁▂·` 0 1 3 17 22 227 349 897 222 93 50 36 65 0
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-readable` `ai-agents` `arec` `claude-code` `codex` `cursor` `local-first` `macos` `privacy` `rust` `screen-recorder` `screen-recording` `tauri` `transcription` `typescript` `windows`
- **主页**：<https://clipy.online>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [rokartur/vsrustium](https://github.com/rokartur/vsrustium) · 🟢 窗口内 · 85.1 分

> Visual Studio Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1204 | +1202 | +2 | 68 | 49 | Rust | Apache-2.0 | 11-25（9 天前） | 今天 |

- **近 14 天每天新增**：`·····▁···█▆▄▄·` 0 0 0 0 0 2 0 0 0 457 353 209 183 0
- **势头**：比前 7 天快 601.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟢 窗口内 · 85 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1932 | +1192 | +740 | 45 | 2 | Rust | AGPL-3.0 | 11-26（8 天前） | 今天 |

- **近 14 天每天新增**：`·····▁█▄▄▃▃▁▂·` 0 0 0 0 0 1 739 315 266 259 259 18 75 0
- **势头**：比前 7 天快 1.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟢 窗口内 · 84.1 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1974 | +1106 | +868 | 245 | 3 | Rust | AGPL-3.0 | 11-26（8 天前） | 2 天前 |

- **近 14 天每天新增**：`·····▁█▅▃▂▂▁▂·` 0 0 0 0 0 24 844 494 225 126 84 53 124 0
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 83.7 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1084 | +1073 | +11 | 57 | 16 | Rust | Apache-2.0 | 11-28（6 天前） | 今天 |

- **近 14 天每天新增**：`······▁▂▄▄▂▃█·` 0 0 0 0 0 0 11 50 182 176 96 104 465 0
- **势头**：比前 7 天快 97.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟢 窗口内 · 83.3 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1441 | +1031 | +410 | 133 | 91 | Rust | GPL-3.0 | 11-22（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▂▂▂▂▃▂▃▃█▅▄▃·` 26 51 49 55 55 101 73 83 100 383 224 145 96 0
- **势头**：比前 7 天快 2.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟡 在降温 · 65.7 分

> KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2707 | +712 | +1978 | 377 | 87 | Rust | MIT | 11-21（13 天前） | 今天 |

- **近 14 天每天新增**：`▄▅▆▇█▅▄▄▄▃▃▂▂·` 203 234 329 381 419 232 180 192 184 122 109 65 40 0
- **势头**：只有前 7 天的 36%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [Lemxy/WinRust](https://github.com/Lemxy/WinRust) · 🟡 在降温 · 61.8 分

> Windows shell replacement in Rust: taskbar, file manager, NTFS search, task manager, disk cleaner. One installer exe.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2202 | +484 | +754 | 150 | 58 | Rust | Apache-2.0 | 11-17（17 天前） | 1 天前 |

- **近 14 天每天新增**：`█▄▃▃▃▂▂▂▄▄▃▂▂·` 299 122 90 82 76 58 27 61 130 115 83 60 35 0
- **势头**：只有前 7 天的 64%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [zortos293/XSEmu](https://github.com/zortos293/XSEmu) · 🟡 在降温 · 60.8 分

> Experimental Xbox Series X|S (GDK) title runner for Windows, built on the XCL translation layer: D3D12.X to D3D12, RDNA2 shaders to DXIL.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1627 | +434 | +1193 | 123 | 53 | Rust | GPL-3.0 | 11-23（11 天前） | 今天 |

- **近 14 天每天新增**：`····█▃▄▃▂▂▁▁▁·` 0 0 0 0 750 172 271 206 95 57 30 29 17 0
- **势头**：只有前 7 天的 36%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`compatibility-layer` `d3d12` `dxil` `emulator` `gdk` `hlsl` `rdna2` `rust` `shader-recompiler` `windows` `xbox` `xbox-series`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [mocasus/unprompted](https://github.com/mocasus/unprompted) — 一天进了一半以上的 star，但 HN 上没火过
- [VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) — 一天进了一半以上的 star，但 HN 上没火过
- [okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon) — 一天进了一半以上的 star，但 HN 上没火过
- [openai/mcpfs](https://github.com/openai/mcpfs) — 一天进了一半以上的 star，但 HN 上没火过
- [brickpigeonport/LocalSend-Connect](https://github.com/brickpigeonport/LocalSend-Connect) — 一天进了一半以上的 star，但 HN 上没火过
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 634 | 188 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 281 | 92 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 268 | 68 | [Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF](https://playground.archlang.uk/) | [HN](https://news.ycombinator.com/item?id=50706368) |
| 267 | 123 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) | [HN](https://news.ycombinator.com/item?id=50762625) |
| 234 | 102 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 213 | 82 | [Show HN: Learn Japanese kanji by understanding their parts](https://p.migdal.pl/kanly/) | [HN](https://news.ycombinator.com/item?id=50690132) |
| 208 | 100 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 190 | 76 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 185 | 59 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 174 | 69 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 161 | 23 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 146 | 52 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 130 | 41 | [Show HN: Gully Cricket](https://varun.ca/gully-cricket/) | [HN](https://news.ycombinator.com/item?id=50693207) |
| 127 | 47 | [Show HN: Simulating a 1975 dungeon board game to fix its class balance](https://github.com/someben/dungeon-bang) | [HN](https://news.ycombinator.com/item?id=50706875) |
| 127 | 25 | [Show HN: Understanding FAT16 – an interactive filesystem explainer](https://fat16.asciitweezers.com/) | [HN](https://news.ycombinator.com/item?id=50678938) |
| 109 | 19 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 94 | 80 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |
| 92 | 19 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 68 | 38 | [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) | [HN](https://news.ycombinator.com/item?id=50715415) |
| 66 | 29 | [Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit](https://github.com/oxydizer/rediwm) | [HN](https://news.ycombinator.com/item?id=50693390) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 179 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 1783★ |
| 175 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 125248★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 27042★ |
| 16 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93805★ |
| 48 | [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557) | We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. | 💡 [molinx-ai/Neso](https://github.com/molinx-ai/Neso) 117★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7279★ |
| 79 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 43 | [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018) | A benchmark with three proxy levels evaluates how code agents and omni-reference video models interact in agentic 3D previsualization for co… | 💡 [PrevisWorld/PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) 115★ |
| 123 | [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428) | Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one ge… | 💡 [GenRender-Hub/Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) 132★ |
| 16 | [Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099) | A streaming reconstruction model can correct accumulated drift by periodically reprocessing selected keyframes with bidirectional attention… | 💡 [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 679★ |
| 12 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | 💡 [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 603★ |
| 117 | [Recurloop Transformer: Superposition Across Depth and Tokens](https://huggingface.co/papers/2612.03907) | Scaling large language models has relied on growing parameters, data, and compute together, leaving open how far efficiency can be pushed at… | 💡 [zgcagi/Recurloop](https://github.com/zgcagi/Recurloop) 61★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94890★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25414★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 70065★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 37184★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20418★ |
| 11 | [TensorLean: Formal Verification of Production GPU Kernels](https://huggingface.co/papers/2612.05654) | GPU kernels are the computational core of modern AI, yet a single correctness bug can silently corrupt frontier models and ML frameworks, pu… | 💡 [TensorLean/TensorLean](https://github.com/TensorLean/TensorLean) 229★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 37199★ |
| 6 | [Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://huggingface.co/papers/2612.00985) | Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution… | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) 5879★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 1 | [qwen4](https://huggingface.co/Qwen/Qwen4-35B-A3B) | image-text-to-text | 7388 | 6 |
| 28 | [flung](https://huggingface.co/black-forest-labs/flung-8b) | text-generation | 126 | 1 |
| 37 | [qwen4 obliterated](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | image-text-to-text | 156 | 1 |
| 41 | [qwen4 oq4e mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) | image-text-to-text | 105 | 1 |
| 44 | [qwen4 strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | text-generation | 80 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 67 | 13 | [Post-Quantum GitHub SSH](https://bauer.codes/post/2026/12/post-quantum-github-ssh/) | `security` | [讨论](https://lobste.rs/s/xibh7v/post_quantum_github_ssh) |
| 6 | 7 | [ASCII Validation from 2.5 to 114 GB/s with SIMD](https://modulovalue.com/blog/vectorizing-ascii-decoding/) | `performance` | [讨论](https://lobste.rs/s/1xfdnt/ascii_validation_from_2_5_114_gb_s_with_simd) |
| 36 | 21 | [An OS with no threads - The Actor Model](https://www.timdbg.com/posts/dbgos-actor-model/) | `compsci` `osdev` `rust` | [讨论](https://lobste.rs/s/kr9sku/os_with_no_threads_actor_model) |
| 13 | 0 | [Package Conflict Management and Build System Documentation](https://ziglang.org/devlog/2026/#2026-12-04) | `zig` | [讨论](https://lobste.rs/s/m0ralg/package_conflict_management_build) |
| 10 | 4 | [The future of Lume](https://lume.land/blog/posts/lume-4/) | `nodejs` `web` | [讨论](https://lobste.rs/s/nbq8tf/future_lume) |
| 5 | 5 | [Easy Anti-Cheat for Linux v2 Brings Fortnite to Linux in Beta](https://onlineservices.epicgames.com/news/eac-linux-v2-brings-fortnite-to-linux-in-beta) | `security` | [讨论](https://lobste.rs/s/3uef4o/easy_anti_cheat_for_linux_v2_brings) |
| 86 | 108 | [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) | `release` | [讨论](https://lobste.rs/s/hfgpx2/rex_is_now_available_everyone) |
| 67 | 10 | [Wax: A User-Friendly Syntax for WebAssembly](https://tarides.com/blog/2026-11-26-wax/) | `wasm` | [讨论](https://lobste.rs/s/qdmolf/wax_user_friendly_syntax_for_webassembly) |
| 16 | 36 | [What are you doing this weekend?](https://lobste.rs/s/igmf3e) | `ask` `programming` | [讨论](https://lobste.rs/s/igmf3e/what_are_you_doing_this_weekend) |
| 8 | 0 | [luaj, an implementation of Lua for JVM/J2ME](http://luaj.org/luaj/3.0/README.html) | `compilers` `java` `lua` `mobile` | [讨论](https://lobste.rs/s/ynzpcm/luaj_implementation_lua_for_jvm_j2me) |
| 4 | 3 | [Towards Proof of Authorship](https://evancz.dev/towards-proof-of-authorship) | `hardware` `law` `plt` | [讨论](https://lobste.rs/s/emsxni/towards_proof_authorship) |
| 5 | 1 | [A Statement on Replacing Ed25519, and on Quantum-Secure polyproto](https://polyproto.org/blog/2026/12/04/pqc-situation) | `distributed` `security` | [讨论](https://lobste.rs/s/uir4sf/statement_on_replacing_ed25519_on) |
| 53 | 8 | [How I almost found the eMudhra d=4 Private Key](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) | `cryptography` | [讨论](https://lobste.rs/s/rwi43l/how_i_almost_found_emudhra_d_4_private_key) |
| 43 | 9 | [An interactive reading of the leaked Windows XP source code](https://lr0.org/blog/p/winxp/) | `historical` `windows` | [讨论](https://lobste.rs/s/9evvol/interactive_reading_leaked_windows_xp) |
| 65 | 18 | [1.1.1.1 is a palindrome](https://cachebag.sh/journal/palindrome/) | `linux` `networking` `rust` | [讨论](https://lobste.rs/s/fyhs2z/1_1_1_1_is_palindrome) |
| 9 | 1 | [Odin Just Broke Its ABI (On Purpose)](https://youtu.be/OC0j7A2hn3A) | `plt` `video` | [讨论](https://lobste.rs/s/wqttkg/odin_just_broke_its_abi_on_purpose) |
| 98 | 13 | [NixOS 26.11 released](https://nixos.org/blog/announcements/2026/nixos-2611/) | `nix` `release` | [讨论](https://lobste.rs/s/pqbxd3/nixos_26_11_released) |
| 17 | 2 | [from paper to screen: HarfBuzz and the shaping of digital text](https://behdad.org/doc/from-paper-to-screen.pdf) | `design` `graphics` `pdf` | [讨论](https://lobste.rs/s/bvav1e/from_paper_screen_harfbuzz_shaping) |
| 16 | 2 | [Formally verifying Erlang/Elixir programs with embedded Lean proofs](https://dashbit.co/blog/formally-verifying-erlang-elixir-programs-with-lean) | `elixir` `erlang` `formalmethods` | [讨论](https://lobste.rs/s/xeu5xp/formally_verifying_erlang_elixir) |
| 64 | 15 | [I can’t type Hindustani into my terminal emulator, and that makes me very sad](https://ankursethi.com/blog/terminal-emulators-complex-scripts/) | `a11y` `culture` | [讨论](https://lobste.rs/s/o2hrj6/i_can_t_type_hindustani_into_my_terminal) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 113 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 109 | 66 | 60% | — |
| 🔴 先核对 | 51 | 32 | 62% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 6 | 3 | 50% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 32 | 13 | 40% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [sourmitocand1987/VividFrame-GPU](https://github.com/sourmitocand1987/VividFrame-GPU) | 2026-11-20 | 🚀 爆发 | 1184 | 0 | 0 | 仓库没了 |
| [CocoSgt/riemann-hypothesis-lean](https://github.com/CocoSgt/riemann-hypothesis-lean) | 2026-11-21 | 🚀 爆发 | 342 | 614 | 0 | 没起来 |
| [XinaTian/MROffice](https://github.com/XinaTian/MROffice) | 2026-11-21 | 🚀 爆发 | 1121 | 5052 | 4 | ✅ 起来了 |
| [boringmarketer/boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) | 2026-11-21 | 🟢 窗口内 | 750 | 973 | 0 | 没起来 |
| [prajwaljeevan50-web/openclaw-personal-workspace](https://github.com/prajwaljeevan50-web/openclaw-personal-workspace) | 2026-11-21 | 🔴 先核对 | 152 | 0 | 0 | 仓库没了 |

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
