# early-radar 选题雷达 · 2026-12-04

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 102 个，细查前 20 个 · 比上次 = 和 2026-12-02 那次比 · 生成于 2026-12-04 00:46 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 6 个 · Show HN ✅ 28 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 1 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 10 个 · 🟡 在降温 6 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 3 个
- **今天新出现 4 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [wrong-nebula/forma](https://github.com/wrong-nebula/forma) 平均每天 +3987，见 [爆发](#爆发)
- **复盘**：🚀 爆发 65/107 · 🔴 先核对 32/51 · 🟡 在降温 0/7 · 🔵 已被发现 3/6 · 💤 不活跃 0/1 · 🟢 窗口内 13/31（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) — Your app looks AI-generated. Vincent Van Gogh noticed. An ag…（近 7 天 +2189，比前 7 天快 11.5 倍，在加速）
  - [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) — A fast, resumable Telegram downloader, uploader and exporter…（近 7 天 +1856，比前 7 天快 1856.0 倍，在加速）
  - [sol1560/Captae](https://github.com/sol1560/Captae) — Local media downloader and library for macOS, Windows and Li…（近 7 天 +1805，比前 7 天快 75.2 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 32 个（star 合计 33303），代表：[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：6 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — 634 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 5087 | 3987 | — | 1.3 | [3](https://news.ycombinator.com/item?id=50745757) | forma · wrong-nebula forma · nebula forma | A 1.2 MB pure-Rust rewrite of headless Blender built for AI… |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 2199 | 1314 | +1581 | 1.7 | [3](https://news.ycombinator.com/item?id=50727711) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 6318 | 1024 | +795 | 6.2 | [950](https://news.ycombinator.com/item?id=50698903) | nvdriver · quixiai nvdriver · quixi nvdriver |  |
| 🆕 [isaac-btw/AmericasLauncher](https://github.com/isaac-btw/AmericasLauncher) | 1274 | 149 | +810 | 8.6 | — | americaslauncher · isaac-btw americaslauncher | A modern Windows launcher that automatically sets up, update… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 8359 | 693 | +195 | 12.1 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 5546 | 636 | +658 | 8.7 | [239](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB)… |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 5213 | 607 | +310 | 8.6 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 4373 | 600 | +336 | 7.3 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 4736 | 570 | +117 | 8.3 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | 2555 | 288 | +564 | 8.9 | [4](https://news.ycombinator.com/item?id=50711489) | unlimited svg · baidu unlimited svg | Unlimited SVG Works: Trace On — Projection of Visual Worlds… |
| 🆕 [luka0x12/Lyra](https://github.com/luka0x12/Lyra) | 570 | 490 | — | 1.2 | [3](https://news.ycombinator.com/item?id=50736541) | lyra · luka0x12 lyra · luka lyra | A 326M-parameter decoder-only Transformer trained from scrat… |
| [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) | 3408 | 477 | +174 | 7.1 | — | foxhound · readmet3xt-lab foxhound | A compatibility layer that runs Xbox Series (GDK) executable… |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 5823 | 469 | +295 | 12.4 | [215](https://news.ycombinator.com/item?id=50596155) | fast anything · el4cteo fast anything | Don't rewrite it in Rust. Rewrite the 5% that's slow: profil… |
| [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) | 1089 | 428 | +298 | 2.5 | — | uncensored nsfw ai zh · paipiange uncensored nsfw ai zh | 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+） |
| [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) | 5485 | 403 | +398 | 13.6 | [631](https://news.ycombinator.com/item?id=50607261) | xnulinux · afk-surf xnulinux · afk xnulinux | XNU as a loadable kernel module inside Linux (macOS personal… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 92.3 | 🟢 窗口内 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | JavaScript | 2651 | +285 | +2189 | +191 | `▁▁▁▁▁▁▂▁▂█▆▄▃·` | 24 | — | — |
| 2 | 90.3 | 🟢 窗口内 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 1857 | +114 | +1856 | +1 | `······▁█▄▄▃▃▁·` | 7 | — | — |
| 3 | 90 | 🟢 窗口内 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 1829 | +62 | +1805 | +24 | `······▁█▅▃▂▂▁·` | 7 | — | — |
| 4 | 89.4 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 2766 | +180 | +1721 | +1018 | `▂▄▄▃▂▃▄█▇▇▅▄▃·` | 13 | — | — |
| 5 | 88.8 | 🟢 窗口内 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 1913 | +42 | +1641 | +272 | `··▁▁▁▁▃▄█▃▂▁▁·` | 11 | — | — |
| 6 | 82.6 | 🟢 窗口内 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1310 | +203 | +971 | +339 | `·▁▂▂▂▂▃▂▃▃█▅▃·` | 11 | — | — |
| 7 | 82.4 | 🆕 🟢 窗口内 | [rokartur/vscrs](https://github.com/rokartur/vscrs) | Rust | 958 | — | +956 | +2 | `······▁···█▆▃·` | 8 | — | — |
| 8 | 75.8 | 🆕 🟢 窗口内 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 554 | +81 | +554 | +0 | `·······▁▃██▅▂·` | 5 | — | — |
| 9 | 75.3 | 🟢 窗口内 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 947 | +23 | +532 | +415 | `·····▁█▆▃▂▂▁▁·` | 6 | — | — |
| 10 | 75.2 | 🆕 🟢 窗口内 | [tshadofr/Leila](https://github.com/tshadofr/Leila) | TypeScript | 527 | +58 | +527 | +0 | `········▂▇█▄▃·` | 5 | — | — |
| 11 | 67.2 | 🟡 在降温 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2643 | +102 | +828 | +1815 | `▁▄▅▆▇█▅▄▄▄▃▃▂·` | 12 | — | — |
| 12 | 65.3 | 🟡 在降温 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1607 | +35 | +685 | +922 | `·····█▃▄▃▂▂▁▁·` | 10 | — | — |
| 13 | 61.9 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2165 | +39 | +485 | +1680 | `·▂▄█▅▄▃▃▂▂▂▁▁·` | 11 | — | — |
| 14 | 61.2 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 2149 | +87 | +454 | +906 | `▅█▄▃▃▃▂▂▂▄▄▃▂·` | 16 | — | — |
| 15 | 57.9 | 🟡 在降温 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1427 | +26 | +326 | +903 | `█▆▇▆▅▄▃▃▄▃▃▂▂·` | 13 | — | — |
| 16 | 56.5 | 🟡 在降温 | [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | JavaScript | 831 | +33 | +283 | +548 | `····█▆▃▂▃▂▂▂▁·` | 8 | — | — |
| 17 | 40.1 | 🔴 先核对 | [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) | TypeScript | 803 | +62 | +803 | +0 | `·········▄█▃▁·` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 39.6 | 🆕 🔵 已被发现 | [finiteloop/truss](https://github.com/finiteloop/truss) | Rust | 735 | +195 | +735 | +0 | `·········█▅▆▃·` | 3 | [129](https://news.ycombinator.com/item?id=50733838) | — |
| 19 | 38.4 | 🔴 先核对 | [mocasus/unprompted](https://github.com/mocasus/unprompted) | JavaScript | 599 | +75 | +599 | +0 | `········█▁▂▁▂·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 33.2 | 🔴 先核对 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) | TypeScript | 251 | +42 | +251 | +0 | `·········▃█▄▂·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 691 | 30 | 38079 | [xikhar/papercraft](https://github.com/xikhar/papercraft)、[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `rust` | 244 | 30 | 33736 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[voyager-so/vork](https://github.com/voyager-so/vork)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 198 | 30 | 26089 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `local-first` | 67 | 30 | 10697 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[JimLiu/open-artifact](https://github.com/JimLiu/open-artifact) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 32 | 33303 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `codex` | 24 | 21521 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `ai-agents` | 22 | 21273 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[voyager-so/vork](https://github.com/voyager-so/vork)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `windows` | 16 | 17425 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `agent-skills` | 15 | 16117 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[voyager-so/vork](https://github.com/voyager-so/vork)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) |
| `developer-tools` | 12 | 5303 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[devvmhq/devvm](https://github.com/devvmhq/devvm)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `mcp-server` | 11 | 6446 | [21stware/bowel](https://github.com/21stware/bowel)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[mocasus/unprompted](https://github.com/mocasus/unprompted) |
| `tauri` | 10 | 10737 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sol1560/Captae](https://github.com/sol1560/Captae) |
| `macos` | 10 | 9766 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[21stware/bowel](https://github.com/21stware/bowel) |
| `open-source` | 10 | 7717 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `llm` | 9 | 9392 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `cursor` | 9 | 8596 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |

**语言分布**：Rust 31 · TypeScript 24 · Python 19 · JavaScript 12 · Go 6 · HTML 4 · C# 2 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) · 🟢 窗口内 · 92.3 分

> Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2651 | +2189 | +191 | 221 | 52 | JavaScript | MIT | 11-09（24 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▁▁▁▂▁▂█▆▄▃·` 13 20 48 10 11 11 78 49 146 820 583 407 184 0
- **势头**：比前 7 天快 11.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`accessibility` `agent-skills` `agent-skills-tools` `agents` `agentskills` `ai-slop` `claude` `claude-code` `claude-skills` `expo` `flutter` `frontend` `ionic` `jetpack-compose` `mobile` `react-native` `swiftui` `ui` `ux` `vibe-coding`
- **主页**：<https://www.npmjs.com/package/unslop-anything>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟢 窗口内 · 90.3 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1857 | +1856 | +1 | 41 | 0 | Rust | AGPL-3.0 | 11-26（7 天前） | 2 天前 |

- **近 14 天每天新增**：`······▁█▄▄▃▃▁·` 0 0 0 0 0 0 1 740 315 266 260 260 15 0
- **势头**：比前 7 天快 1856.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟢 窗口内 · 90 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1829 | +1805 | +24 | 229 | 3 | Rust | AGPL-3.0 | 11-26（7 天前） | 1 天前 |

- **近 14 天每天新增**：`······▁█▅▃▂▂▁·` 0 0 0 0 0 0 24 844 494 225 128 84 30 0
- **势头**：比前 7 天快 75.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 89.4 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2766 | +1721 | +1018 | 250 | 6 | JavaScript | MIT | 11-21（13 天前） | 6 天前 |

- **近 14 天每天新增**：`▂▄▄▃▂▃▄█▇▇▅▄▃·` 84 171 219 137 93 122 192 457 383 364 235 166 116 0
- **势头**：比前 7 天快 1.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) · 🟢 窗口内 · 88.8 分

> The AI-native screen recorder. Record your screen and talk; the people you share it with and your AI agents both get it.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1913 | +1641 | +272 | 4280 | 184 | Rust | Apache-2.0 | 11-22（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁▁▁▁▃▄█▃▂▁▁·` 0 0 1 3 17 22 229 350 900 222 93 50 26 0
- **势头**：比前 7 天快 6.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-readable` `ai-agents` `arec` `claude-code` `codex` `cursor` `local-first` `macos` `privacy` `rust` `screen-recorder` `screen-recording` `tauri` `transcription` `typescript` `windows`
- **主页**：<https://clipy.online>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟢 窗口内 · 82.6 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1310 | +971 | +339 | 125 | 94 | Rust | GPL-3.0 | 11-22（11 天前） | 今天 |

- **近 14 天每天新增**：`·▁▂▂▂▂▃▂▃▃█▅▃·` 0 26 51 50 55 55 102 75 83 100 383 225 105 0
- **势头**：比前 7 天快 2.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. 🆕 [rokartur/vscrs](https://github.com/rokartur/vscrs) · 🟢 窗口内 · 82.4 分

> VS Code, rebuilt in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 958 | +956 | +2 | 48 | 44 | Rust | MIT | 11-25（8 天前） | 今天 |

- **近 14 天每天新增**：`······▁···█▆▃·` 0 0 0 0 0 0 2 0 0 0 459 354 143 0
- **势头**：比前 7 天快 478.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. 🆕 [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) · 🟢 窗口内 · 75.8 分

> Native desktop apps in Rust, rendered on the CPU.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 554 | +554 | +0 | 28 | 17 | Rust | Apache-2.0 | 11-28（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁▃██▅▂·` 0 0 0 0 0 0 0 11 50 182 176 97 38 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cpui` `framework` `gui` `icons` `immediate-mode` `rust` `ui`
- **主页**：<https://cpui.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [dazacode/vilauncher](https://github.com/dazacode/vilauncher) · 🟢 窗口内 · 75.3 分

> VILauncher: install, update and play community game projects. You bring your own game build.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 947 | +532 | +415 | 96 | 13 | Rust | GPL-3.0 | 11-27（6 天前） | 今天 |

- **近 14 天每天新增**：`·····▁█▆▃▂▂▁▁·` 0 0 0 0 0 21 394 302 98 59 39 20 14 0
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`game-tools` `gta` `launcher` `rockstar` `rockstar-games` `rockstargames` `rust` `tauri` `windows`
- **主页**：<https://fluxer.gg/U4KIVqnB>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. 🆕 [tshadofr/Leila](https://github.com/tshadofr/Leila) · 🟢 窗口内 · 75.2 分

> GTA 6 on PC with one click. All the public port work merged with my own, in one launcher.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 527 | +527 | +0 | 56 | 20 | TypeScript | GPL-3.0 | 11-28（5 天前） | 1 天前 |

- **近 14 天每天新增**：`········▂▇█▄▃·` 0 0 0 0 0 0 0 0 33 178 196 75 45 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dlss` `emulation` `gta-vi` `gta6` `launcher` `rust` `tauri` `xbox`
- **主页**：<https://discord.gg/5TTPDJ26z>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) — 一天进了一半以上的 star，但 HN 上没火过
- [mocasus/unprompted](https://github.com/mocasus/unprompted) — 一天进了一半以上的 star，但 HN 上没火过
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 634 | 187 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 432 | 150 | [Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) | [HN](https://news.ycombinator.com/item?id=50667726) |
| 258 | 83 | [Show HN: misa77 – Up to 3x faster decompression than zstd, with better ratios](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) | [HN](https://news.ycombinator.com/item?id=50742379) |
| 233 | 102 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 211 | 82 | [Show HN: Learn Japanese kanji by understanding their parts](https://p.migdal.pl/kanly/) | [HN](https://news.ycombinator.com/item?id=50690132) |
| 207 | 100 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 190 | 76 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 182 | 51 | [Show HN: DragDropMath – Learn math by feel](https://dragdropmath.com/) | [HN](https://news.ycombinator.com/item?id=50669673) |
| 178 | 57 | [Show HN: ArchLang – floor plans as code, compiled to SVG/DXF/PDF](https://playground.archlang.uk/) | [HN](https://news.ycombinator.com/item?id=50706368) |
| 175 | 53 | [Show HN: Open-source guitar practice studio with stem extraction and NAM rigs](https://guitarist.tools) | [HN](https://news.ycombinator.com/item?id=50735795) |
| 160 | 69 | [Show HN: Pryzmera – Fast PDF viewer fully rendering on the GPU](https://pryzmera.com/) | [HN](https://news.ycombinator.com/item?id=50730306) |
| 160 | 23 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 130 | 41 | [Show HN: Gully Cricket](https://varun.ca/gully-cricket/) | [HN](https://news.ycombinator.com/item?id=50693207) |
| 127 | 23 | [Show HN: Understanding FAT16 – an interactive filesystem explainer](https://fat16.asciitweezers.com/) | [HN](https://news.ycombinator.com/item?id=50678938) |
| 122 | 43 | [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) | [HN](https://news.ycombinator.com/item?id=50746009) |
| 114 | 43 | [Show HN: Simulating a 1975 dungeon board game to fix its class balance](https://github.com/someben/dungeon-bang) | [HN](https://news.ycombinator.com/item?id=50706875) |
| 102 | 19 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 93 | 30 | [Show HN: I restored Palm's last device, and brought its OS to other platforms](https://www.webosarchive.org/pivot/2026/11/27/the-story-so-far/) | [HN](https://news.ycombinator.com/item?id=50667452) |
| 92 | 19 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 88 | 74 | [Show HN: HyScribe – A drop-in replacement for WordPress, written in Rust](https://github.com/hyscaler/HyScribe) | [HN](https://news.ycombinator.com/item?id=50744619) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 166 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | 💡 [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 915★ |
| 80 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 26615★ |
| 45 | [Neso: Unlocking Robot-Use Capability in LLMs Efficiently via Reinforcement Learning](https://huggingface.co/papers/2612.02557) | We introduce Neso, a family of open-weight robot-use agent (RUA) with 4B and 27B variants for closed-loop robot manipulation. | 💡 [molinx-ai/Neso](https://github.com/molinx-ai/Neso) 84★ |
| 11 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93702★ |
| 173 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 124546★ |
| 26 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7193★ |
| 128 | [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428) | Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one ge… | 💡 [GenRender-Hub/Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) 116★ |
| 15 | [Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099) | A streaming reconstruction model can correct accumulated drift by periodically reprocessing selected keyframes with bidirectional attention… | 💡 [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 663★ |
| 79 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 35 | [PrevisWorld: Benchmarking Agentic Video Creation through Multi-Level 3D Previsualization](https://huggingface.co/papers/2612.02018) | A benchmark with three proxy levels evaluates how code agents and omni-reference video models interact in agentic 3D previsualization for co… | 💡 [PrevisWorld/PrevisWorld](https://github.com/PrevisWorld/PrevisWorld) 53★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 69991★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25372★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94822★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20374★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 37126★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 37127★ |
| 6 | [Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://huggingface.co/papers/2612.00985) | Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution… | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) 5848★ |
| 88 | [OpenGame: Open Agentic Coding for Games](https://huggingface.co/papers/2604.18394) | OpenGame is an open-source agentic framework for end-to-end web game creation that uses specialized code models and evaluation benchmarks to… | [leigest519/OpenGame](https://github.com/leigest519/OpenGame) 3550★ |
| 52 | [MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://huggingface.co/papers/2611.32172) | MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day… | 💡 [MediaStorm-Tech/MediaStormBench](https://github.com/MediaStorm-Tech/MediaStormBench) 111★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33073★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 15 | [minicpm5](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | text-generation | 353 | 2 |
| 28 | [flint v1.1](https://huggingface.co/RecursiveSI/flint-v1.1) | text-generation | 136 | 1 |
| 30 | [medgemma 2](https://huggingface.co/google/medgemma-2-26B-A4B-it) | image-text-to-text | 98 | 1 |
| 32 | [ming image 0.2 design layer](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer) | image-text-to-image | 118 | 1 |
| 35 | [paddleocr vl 1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | image-text-to-text | 359 | 1 |
| 38 | [medgemma 2 e4b](https://huggingface.co/google/medgemma-2-E4B-it) | any-to-any | 72 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 41 | 19 | [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) | `release` | [讨论](https://lobste.rs/s/hfgpx2/rex_is_now_available_everyone) |
| 38 | 12 | [1.1.1.1 is a palindrome](https://cachebag.sh/journal/palindrome/) | `linux` `networking` `rust` | [讨论](https://lobste.rs/s/fyhs2z/1_1_1_1_is_palindrome) |
| 72 | 8 | [NixOS 26.11 released](https://nixos.org/blog/announcements/2026/nixos-2611/) | `nix` `release` | [讨论](https://lobste.rs/s/pqbxd3/nixos_26_11_released) |
| 20 | 7 | [The Demise of Deno](https://kitsonkelly.com/posts/demise-of-deno) | `javascript` | [讨论](https://lobste.rs/s/ikt7eo/demise_deno) |
| 20 | 3 | [An interactive reading of the leaked Windows XP source code](https://lr0.org/blog/p/winxp/) | `historical` `windows` | [讨论](https://lobste.rs/s/9evvol/interactive_reading_leaked_windows_xp) |
| 171 | 106 | [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | `cryptography` `security` | [讨论](https://lobste.rs/s/ysw16u/nsa_advises_immediate_transition_post) |
| 18 | 6 | [I realized that Mitos looks like an appealing successor to Helix](https://ergaster.org/thoughts/mitos-helix-successor/) | `editors` | [讨论](https://lobste.rs/s/e17sb3/i_realized_mitos_looks_like_appealing) |
| 10 | 13 | [Why x86 is unfathomably bloated](https://oxetene.net/why-x86-is-unfathomably-bloated/) | `assembly` | [讨论](https://lobste.rs/s/q0vhdo/why_x86_is_unfathomably_bloated) |
| 83 | 6 | [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) | `cryptography` `security` | [讨论](https://lobste.rs/s/mvjmqo/post_quantum_wireguard_wireguard_v2) |
| 6 | 0 | [Interview with Dov Alperin from Materialize on (streaming) databases](https://theconsensus.dev/p/2026/12/02/interview-with-dov-alperin-of-materialize.html?focus=1) | `databases` `person` | [讨论](https://lobste.rs/s/0niwef/interview_with_dov_alperin_from) |
| 16 | 1 | [I can’t type Hindustani into my terminal emulator, and that makes me very sad](https://ankursethi.com/blog/terminal-emulators-complex-scripts/) | `a11y` `culture` | [讨论](https://lobste.rs/s/o2hrj6/i_can_t_type_hindustani_into_my_terminal) |
| 6 | 5 | [A Correctness Approach for Modern Systems Software](https://brooker.co.za/blog/2026/11/30/correctness) | `formalmethods` `rust` | [讨论](https://lobste.rs/s/mtfwut/correctness_approach_for_modern_systems) |
| 7 | 1 | [What Could Object Pascal Look Like in 2030?](https://blogs.remobjects.com/2026/12/02/a-vision-for-pascal-2030-at-ekon/) | `compilers` `haskell` `programming` `transcript` `video` | [讨论](https://lobste.rs/s/vqonc4/what_could_object_pascal_look_like_2030) |
| 19 | 2 | [tabnet: an intranet you join by opening a tab](https://fzakaria.com/2026/11/30/tabnet-an-intranet-you-join-by-opening-a-tab) | `networking` | [讨论](https://lobste.rs/s/zuymji/tabnet_intranet_you_join_by_opening_tab) |
| 38 | 2 | [Solving the 1 Billion Concurrent Connections (C1B) Problem On My Laptop](https://kyle.cascade.family/posts/solving-the-1-billion-concurrent-connections-c1b-problem-on-my-laptop/) | `networking` | [讨论](https://lobste.rs/s/cytisv/solving_1_billion_concurrent) |
| 5 | 0 | [How I almost found the eMudhra d=4 Private Key](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) | `cryptography` | [讨论](https://lobste.rs/s/rwi43l/how_i_almost_found_emudhra_d_4_private_key) |
| 28 | 12 | [NixOS specialisations](https://nobe4.fr/posts/nixos-specialisations/) | `nix` | [讨论](https://lobste.rs/s/7d5wao/nixos_specialisations) |
| 118 | 16 | [Take care redacting WebP images](https://octet-stream.net/b/scb/2026-11-29-take-care-redacting-webp-images.html) | `graphics` `privacy` | [讨论](https://lobste.rs/s/pyhph5/take_care_redacting_webp_images) |
| 7 | 2 | [An email, calendar, and contacts all-in-one engine is exciting, actually](https://ergaster.org/thoughts/pimalaya-first-stable-release/) | `email` `rust` | [讨论](https://lobste.rs/s/2uwktl/email_calendar_contacts_all_one_engine_is) |
| 9 | 0 | [Behind the tools that made Thief and System Shock](https://www.gamedeveloper.com/programming/behind-dromed-and-shocked-the-tools-that-made-thief-and-system-shock) | `games` `historical` | [讨论](https://lobste.rs/s/wdc2vi/behind_tools_made_thief_system_shock) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 108 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 107 | 65 | 60% | — |
| 🔴 先核对 | 51 | 32 | 62% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 6 | 3 | 50% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 31 | 13 | 41% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) | 2026-11-19 | 🔵 已被发现 | 913 | 1223 | 118 | 没起来 |
| [HolyArrs/HolyArrs](https://github.com/HolyArrs/HolyArrs) | 2026-11-19 | 🚀 爆发 | 2068 | 3220 | 172 | 没起来 |
| [Hut-hzf/ung220z-tool](https://github.com/Hut-hzf/ung220z-tool) | 2026-11-19 | 🚀 爆发 | 1452 | 7131 | 0 | ✅ 起来了 |
| [Illson/RustText](https://github.com/Illson/RustText) | 2026-11-19 | 🔴 先核对 | 639 | 427 | 0 | 没起来 |
| [Moh4696/cinematic-skill](https://github.com/Moh4696/cinematic-skill) | 2026-11-19 | 🟢 窗口内 | 785 | 1325 | 0 | 没起来 |
| [Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai) | 2026-11-19 | 🟢 窗口内 | 1475 | 2368 | 0 | 没起来 |
| [huami1314/GestaltX](https://github.com/huami1314/GestaltX) | 2026-11-19 | 🚀 爆发 | 8434 | 9287 | 0 | 没起来 |
| [huggingface/pybot](https://github.com/huggingface/pybot) | 2026-11-19 | 🟢 窗口内 | 861 | 1288 | 7 | 没起来 |
| [zephyr4123/snug](https://github.com/zephyr4123/snug) | 2026-11-19 | 🚀 爆发 | 1028 | 1796 | 0 | 没起来 |
| [0marContreras/gta6recomp](https://github.com/0marContreras/gta6recomp) | 2026-11-20 | 🚀 爆发 | 700 | 0 | 0 | 仓库没了 |
| [Bodila51/gtavi-claudecode](https://github.com/Bodila51/gtavi-claudecode) | 2026-11-20 | 🚀 爆发 | 1019 | 0 | 0 | 仓库没了 |
| [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | 2026-11-20 | 🔴 先核对 | 493 | 2149 | 0 | ✅ 起来了 |
| [MSNightmare/FastUnlock](https://github.com/MSNightmare/FastUnlock) | 2026-11-20 | 🚀 爆发 | 427 | 782 | 9 | 没起来 |
| [alexeyw/lot-map](https://github.com/alexeyw/lot-map) | 2026-11-20 | 🟡 在降温 | 1029 | 1245 | 0 | 没起来 |
| [bookwjitchieni1986/blender-ai-mcp-addon](https://github.com/bookwjitchieni1986/blender-ai-mcp-addon) | 2026-11-20 | 🔴 先核对 | 874 | 0 | 0 | 仓库没了 |
| [bothaggsigym1988/frameglide](https://github.com/bothaggsigym1988/frameglide) | 2026-11-20 | 🚀 爆发 | 1137 | 0 | 0 | 仓库没了 |
| [iamajmeena/neonclipping](https://github.com/iamajmeena/neonclipping) | 2026-11-20 | 🔴 先核对 | 595 | 3257 | 0 | ✅ 起来了 |
| [imxieyi/Kernarium](https://github.com/imxieyi/Kernarium) | 2026-11-20 | 🚀 爆发 | 1399 | 3365 | 1 | ✅ 起来了 |
| [simplexai-labs/linger](https://github.com/simplexai-labs/linger) | 2026-11-20 | 🔴 先核对 | 2108 | 6010 | 2 | ✅ 起来了 |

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
