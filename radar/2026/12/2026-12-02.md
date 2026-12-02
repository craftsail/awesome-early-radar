# early-radar 选题雷达 · 2026-12-02

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 100 个，细查前 20 个 · 比上次 = 和 2026-12-01 那次比 · 生成于 2026-12-02 21:10 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 6 个 · Show HN ✅ 26 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 1 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 11 个 · 🟡 在降温 5 个 · 🔵 已被发现 0 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 6 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) 平均每天 +1100，见 [爆发](#爆发)
- **复盘**：🚀 爆发 63/101 · 🔴 先核对 29/47 · 🟡 在降温 0/6 · 🔵 已被发现 3/5 · 💤 不活跃 0/1 · 🟢 窗口内 13/28（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) — Your app looks AI-generated. Vincent Van Gogh noticed. An ag…（近 7 天 +1992，比前 7 天快 14.9 倍，在加速）
  - [xikhar/papercraft](https://github.com/xikhar/papercraft) — Agent skill to build games, interactive scenes, web pages an…（近 7 天 +1855，比前 7 天快 2.5 倍，在加速）
  - [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) — The AI-native screen recorder. Record your screen and talk;…（近 7 天 +1850，比前 7 天快 88.1 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 33 个（star 合计 35505），代表：[DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：5 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) — 628 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 5523 | 1100 | +2505 | 5 | [945](https://news.ycombinator.com/item?id=50698903) | nvdriver · quixiai nvdriver · quixi nvdriver |  |
| 🆕 [ProjectLeonida/mandy](https://github.com/ProjectLeonida/mandy) | 5121 | 576 | +1098 | 8.9 | — | mandy · projectleonida mandy · mandy mandy | A continuation of Leonida, the Xbox > PC port interface for… |
| 🆕 [lobomfz/VIctory-xmem](https://github.com/lobomfz/VIctory-xmem) | 1483 | 310 | +1001 | 4.8 | — | victory xmem · lobomfz victory xmem · lobo victory xmem |  |
| 🆕 [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | 1991 | 257 | +963 | 7.7 | [4](https://news.ycombinator.com/item?id=50711489) | unlimited svg · baidu unlimited svg | Unlimited SVG Works: Trace On — Projection of Visual Worlds… |
| [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) | 3234 | 540 | +822 | 6 | — | foxhound · readmet3xt-lab foxhound | A compatibility layer that runs Xbox Series (GDK) executable… |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | 9045 | 751 | +91 | 12 | [49](https://news.ycombinator.com/item?id=44859763) | xcl · xcl-dev xcl · xcl xcl | Xbox Series compatibility layer for Windows - runs console g… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 8164 | 748 | +135 | 10.9 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | 4903 | 659 | +456 | 7.4 | — | opengame · nexu-io opengame · opendesign opengame | The Super Game Agent — ship your first $100K game with AI. U… |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 4037 | 658 | +561 | 6.1 | [262](https://news.ycombinator.com/item?id=50658191) | f ck data brokers · gary23w f ck data brokers · garrett f ck data brokers | f*ck_data_brokers.py is a free, open-source Python script th… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 4888 | 646 | +412 | 7.6 | [239](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB)… |
| [Reukix/Reloc](https://github.com/Reukix/Reloc) | 4619 | 646 | +186 | 7.2 | — | reloc · reukix reloc | iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA) |
| 🆕 [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 618 | 618 | — | 1 | [3](https://news.ycombinator.com/item?id=50727711) | wsm · mxhm11cr wsm · leminos wsm | Run macOS applications on your Windows desktop, with a backg… |
| 🆕 [paipiange/uncensored-nsfw-ai-zh](https://github.com/paipiange/uncensored-nsfw-ai-zh) | 791 | 568 | — | 1.4 | — | uncensored nsfw ai zh · paipiange uncensored nsfw ai zh | 无审查 NSFW AI 图像与视频工具导航（简体中文汉化版，含 54 款工具与 8 款精选模型教程，18+） |
| [Wangdev0/ebti](https://github.com/Wangdev0/ebti) | 1161 | 526 | +24 | 2.2 | — | ebti · wangdev0 ebti · ebti ebti | Open-source market event engine. Solana, Robinhood Chain, an… |
| [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 5528 | 490 | +267 | 11.3 | [215](https://news.ycombinator.com/item?id=50596155) | fast anything · el4cteo fast anything | Don't rewrite it in Rust. Rewrite the 5% that's slow: profil… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.2 | 🆕 🟢 窗口内 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) | JavaScript | 2366 | +692 | +1992 | +134 | `▁▁▁▁▁▁▁▁▂▁▂█▆▄` | 23 | — | — |
| 2 | 90.3 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 2586 | +242 | +1855 | +731 | `·▁▂▄▄▃▂▃▄█▇▇▅▃` | 11 | — | — |
| 3 | 90.3 | 🟢 窗口内 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 1871 | +69 | +1850 | +21 | `····▁▁▁▁▃▄█▃▂▁` | 10 | — | — |
| 4 | 89.7 | 🟢 窗口内 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 1767 | +131 | +1767 | +0 | `········▁█▅▃▂▁` | 6 | — | — |
| 5 | 89.6 | 🟢 窗口内 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 1743 | +325 | +1743 | +0 | `········▁█▄▄▃▂` | 6 | — | — |
| 6 | 88.3 | 🟢 窗口内 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | C++ | 1572 | +46 | +1572 | +0 | `·······█▃▄▃▂▂▁` | 9 | — | — |
| 7 | 86.7 | 🟢 窗口内 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | Rust | 2541 | +106 | +1375 | +1166 | `··▁▄▅▆▇█▅▄▄▄▃▂` | 11 | — | — |
| 8 | 82 | 🟢 窗口内 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 924 | +29 | +924 | +0 | `·······▁█▆▃▂▂▁` | 5 | — | — |
| 9 | 82 | 🆕 🟢 窗口内 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) | Rust | 1107 | +298 | +925 | +182 | `···▁▂▂▂▂▃▂▃▃█▃` | 10 | — | — |
| 10 | 78.1 | 🟢 窗口内 | [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | Python | 704 | +8 | +669 | +35 | `······▂█▅▃▃▂▁▁` | 7 | — | — |
| 11 | 74.7 | 🟢 窗口内 | [Moh4696/inkworks-skill](https://github.com/Moh4696/inkworks-skill) | JavaScript | 798 | +66 | +505 | +293 | `······█▆▃▂▃▂▂▂` | 7 | — | — |
| 12 | 67.2 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2126 | +59 | +830 | +1296 | `···▂▄█▅▄▃▃▂▂▂▁` | 10 | — | — |
| 13 | 62.2 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 2062 | +88 | +501 | +1409 | `█▇▅▇▃▃▃▃▂▂▂▄▃▂` | 15 | — | — |
| 14 | 61 | 🟡 在降温 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1401 | +57 | +443 | +958 | `·██▆▇▆▅▄▃▃▄▃▃▂` | 12 | — | — |
| 15 | 59.1 | 🟡 在降温 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat) | C++ | 977 | +37 | +368 | +609 | `···▆█▇▇▅▄▃▃▃▂▂` | 9 | — | — |
| 16 | 52.6 | 🟡 在降温 | [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2972 | +29 | +192 | +303 | `█▆▅▅▆▅▃▅▃▄▃▅▃▃` | 26 | — | — |
| 17 | 39.7 | 🆕 🔴 先核对 | [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) | TypeScript | 741 | +295 | +741 | +0 | `···········▄█▃` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 39.3 | 🆕 🔴 先核对 | [rokartur/vsrustium](https://github.com/rokartur/vsrustium) | Rust | 699 | — | +699 | +0 | `········▁···█▅` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 37.6 | 🆕 🔴 先核对 | [mocasus/unprompted](https://github.com/mocasus/unprompted) | JavaScript | 524 | +43 | +524 | +0 | `··········█▁▂▁` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 32.1 | 🆕 🔴 先核对 | [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) | TypeScript | 209 | — | +209 | +0 | `···········▃█▃` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 733 | 30 | 40057 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[xikhar/papercraft](https://github.com/xikhar/papercraft)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `rust` | 253 | 30 | 34404 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[voyager-so/vork](https://github.com/voyager-so/vork) |
| `mcp` | 214 | 30 | 28091 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `local-first` | 70 | 30 | 10430 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[JimLiu/open-artifact](https://github.com/JimLiu/open-artifact) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 33 | 35505 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `codex` | 24 | 22367 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `ai-agents` | 21 | 20751 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[voyager-so/vork](https://github.com/voyager-so/vork)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `windows` | 19 | 19716 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `agent-skills` | 15 | 16309 | [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)、[voyager-so/vork](https://github.com/voyager-so/vork)、[kubai087/kubai-icons](https://github.com/kubai087/kubai-icons) |
| `mcp-server` | 13 | 9313 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[21stware/bowel](https://github.com/21stware/bowel)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `macos` | 12 | 9889 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[21stware/bowel](https://github.com/21stware/bowel) |
| `developer-tools` | 11 | 4669 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[devvmhq/devvm](https://github.com/devvmhq/devvm)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `llm` | 9 | 9274 | [JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `cursor` | 9 | 8327 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `open-source` | 9 | 7048 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `self-hosted` | 9 | 5513 | [agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[DuskBotAI/duskbot](https://github.com/DuskBotAI/duskbot) |

**语言分布**：Rust 29 · TypeScript 24 · Python 17 · JavaScript 11 · Go 7 · HTML 5 · C# 2 · C++ 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. 🆕 [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) · 🟢 窗口内 · 91.2 分

> Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2366 | +1992 | +134 | 205 | 31 | JavaScript | MIT | 11-09（23 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▁▁▁▁▁▂▁▂█▆▄` 15 16 13 21 48 10 11 11 78 49 146 820 583 305
- **势头**：比前 7 天快 14.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`accessibility` `agent-skills` `agent-skills-tools` `agents` `agentskills` `ai-slop` `claude` `claude-code` `claude-skills` `expo` `flutter` `frontend` `ionic` `jetpack-compose` `mobile` `react-native` `swiftui` `ui` `ux` `vibe-coding`
- **主页**：<https://www.npmjs.com/package/unslop-anything>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 90.3 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2586 | +1855 | +731 | 234 | 4 | JavaScript | MIT | 11-21（11 天前） | 4 天前 |

- **近 14 天每天新增**：`·▁▂▄▄▃▂▃▄█▇▇▅▃` 0 27 84 171 219 137 93 122 192 457 384 364 235 101
- **势头**：比前 7 天快 2.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) · 🟢 窗口内 · 90.3 分

> The AI-native screen recorder. Record your screen and talk; the people you share it with and your AI agents both get it.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1871 | +1850 | +21 | 4274 | 141 | Rust | Apache-2.0 | 11-22（10 天前） | 今天 |

- **近 14 天每天新增**：`····▁▁▁▁▃▄█▃▂▁` 0 0 0 0 1 3 17 22 229 352 900 223 93 31
- **势头**：比前 7 天快 88.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-readable` `ai-agents` `arec` `claude-code` `codex` `cursor` `local-first` `macos` `privacy` `rust` `screen-recorder` `screen-recording` `tauri` `transcription` `typescript` `windows`
- **主页**：<https://clipy.online>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [sol1560/Captae](https://github.com/sol1560/Captae) · 🟢 窗口内 · 89.7 分

> Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1767 | +1767 | +0 | 224 | 0 | Rust | AGPL-3.0 | 11-26（6 天前） | 今天 |

- **近 14 天每天新增**：`········▁█▅▃▂▁` 0 0 0 0 0 0 0 0 24 845 494 225 129 50
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`browser-extension` `downloader` `mcp` `media-library` `rust` `tauri` `video-downloader` `yt-dlp`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) · 🟢 窗口内 · 89.6 分

> A fast, resumable Telegram downloader, uploader and exporter, written in Rust. Command-line tool and full-screen TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1743 | +1743 | +0 | 35 | 0 | Rust | AGPL-3.0 | 11-26（6 天前） | 1 天前 |

- **近 14 天每天新增**：`········▁█▄▄▃▂` 0 0 0 0 0 0 0 0 1 742 315 266 262 157
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`cli` `downloader` `file-transfer` `mtproto` `ratatui` `resumable-download` `rust` `tdl` `telegram` `telegram-downloader` `telegram-export` `telegram-uploader` `tui` `uploader`
- **主页**：<https://www.npmjs.com/package/tdl-next>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [zortos293/XSEmu](https://github.com/zortos293/XSEmu) · 🟢 窗口内 · 88.3 分

> Experimental Xbox Series X|S (GDK) title runner for Windows, built on the XCL translation layer: D3D12.X to D3D12, RDNA2 shaders to DXIL.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1572 | +1572 | +0 | 116 | 54 | C++ | GPL-3.0 | 11-23（9 天前） | 今天 |

- **近 14 天每天新增**：`·······█▃▄▃▂▂▁` 0 0 0 0 0 0 0 752 173 272 206 95 58 16
- **势头**：前 7 天没有新增，这周才开始涨
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`compatibility-layer` `d3d12` `dxil` `emulator` `gdk` `hlsl` `rdna2` `rust` `shader-recompiler` `windows` `xbox` `xbox-series`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟢 窗口内 · 86.7 分

> KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2541 | +1375 | +1166 | 351 | 79 | Rust | MIT | 11-21（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁▄▅▆▇█▅▄▄▄▃▂` 0 0 17 203 234 329 383 419 232 180 192 184 122 46
- **势头**：比前 7 天快 1.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [dazacode/vilauncher](https://github.com/dazacode/vilauncher) · 🟢 窗口内 · 82 分

> VILauncher: install, update and play community game projects. You bring your own game build.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 924 | +924 | +0 | 95 | 23 | Rust | GPL-3.0 | 11-27（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁█▆▃▂▂▁` 0 0 0 0 0 0 0 21 395 303 98 59 39 9
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`game-tools` `gta` `launcher` `rockstar` `rockstar-games` `rockstargames` `rust` `tauri` `windows`
- **主页**：<https://fluxer.gg/U4KIVqnB>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. 🆕 [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) · 🟢 窗口内 · 82 分

> BatteryHub - Rewritten in Rust

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1107 | +925 | +182 | 110 | 83 | Rust | GPL-3.0 | 11-22（10 天前） | 今天 |

- **近 14 天每天新增**：`···▁▂▂▂▂▃▂▃▃█▃` 0 0 0 26 51 50 55 55 102 75 83 100 383 127
- **势头**：比前 7 天快 5.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`battery` `dualsense` `logitech` `razer` `rust` `steelseries` `taskbar` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) · 🟢 窗口内 · 78.1 分

> Experimental Xbox Series compatibility runtime for Windows x64, built in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 704 | +669 | +35 | 140 | 28 | Python | GPL-3.0 | 11-24（7 天前） | 1 天前 |

- **近 14 天每天新增**：`······▂█▅▃▃▂▁▁` 0 0 0 0 0 0 35 308 160 68 74 41 13 5
- **势头**：比前 7 天快 19.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) — 一天进了一半以上的 star，但 HN 上没火过
- [rokartur/vsrustium](https://github.com/rokartur/vsrustium) — 一天进了一半以上的 star，但 HN 上没火过
- [mocasus/unprompted](https://github.com/mocasus/unprompted) — 一天进了一半以上的 star，但 HN 上没火过
- [theNetworkChuck/the-burrow](https://github.com/theNetworkChuck/the-burrow) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 628 | 186 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 432 | 150 | [Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) | [HN](https://news.ycombinator.com/item?id=50667726) |
| 313 | 124 | [Show HN: I wrote an entire Vim manual over 4 years](http://themouseless.dev/vim/) | [HN](https://news.ycombinator.com/item?id=50655868) |
| 262 | 59 | [Show HN: Fuck_data_brokers.py](https://github.com/gary23w/f-ck_data_brokers) | [HN](https://news.ycombinator.com/item?id=50658191) |
| 224 | 100 | [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) | [HN](https://news.ycombinator.com/item?id=50713581) |
| 204 | 96 | [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/) | [HN](https://news.ycombinator.com/item?id=50704595) |
| 190 | 76 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 183 | 76 | [Show HN: Learn Japanese kanji by understanding their parts](https://p.migdal.pl/kanly/) | [HN](https://news.ycombinator.com/item?id=50690132) |
| 181 | 51 | [Show HN: DragDropMath – Learn math by feel](https://dragdropmath.com/) | [HN](https://news.ycombinator.com/item?id=50669673) |
| 160 | 23 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 155 | 34 | [Show HN: Three Linux VMs in a browser tab, each running a different browser](https://michidk.github.io/sidebyside/) | [HN](https://news.ycombinator.com/item?id=50656036) |
| 129 | 73 | [Show HN: Olumino, a Markdown notes and spaced repetition app](https://olumino.app) | [HN](https://news.ycombinator.com/item?id=50651099) |
| 126 | 23 | [Show HN: Understanding FAT16 – an interactive filesystem explainer](https://fat16.asciitweezers.com/) | [HN](https://news.ycombinator.com/item?id=50678938) |
| 124 | 39 | [Show HN: Gully Cricket](https://varun.ca/gully-cricket/) | [HN](https://news.ycombinator.com/item?id=50693207) |
| 93 | 30 | [Show HN: I restored Palm's last device, and brought its OS to other platforms](https://www.webosarchive.org/pivot/2026/11/27/the-story-so-far/) | [HN](https://news.ycombinator.com/item?id=50667452) |
| 92 | 19 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 72 | 8 | [Show HN: Warpspec – TLA+ model checking on a GPU, 4,600× faster than TLC](https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/) | [HN](https://news.ycombinator.com/item?id=50730725) |
| 65 | 36 | [Show HN: GoModel – an open-source AI gateway – LiteLLM alternative](https://gomodel.enterpilot.io/) | [HN](https://news.ycombinator.com/item?id=50715415) |
| 65 | 29 | [Show HN: A 300k-line Zig desktop environment with its own compositor,GUI toolkit](https://github.com/oxydizer/rediwm) | [HN](https://news.ycombinator.com/item?id=50693390) |
| 64 | 21 | [Show HN: SimDrop – Running iOS simulators in the macOS Finder sidebar](https://github.com/rxliuli/sim-drop) | [HN](https://news.ycombinator.com/item?id=50657070) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 76 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 26378★ |
| 14 | [Reconsolidatable Streaming 3D Reconstruction](https://huggingface.co/papers/2611.36099) | A streaming reconstruction model can correct accumulated drift by periodically reprocessing selected keyframes with bidirectional attention… | 💡 [Robbyant/lingbot-map-v2](https://github.com/Robbyant/lingbot-map-v2) 624★ |
| 139 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | 💡 [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 79★ |
| 118 | [Video Models as Generative Renderers: Foundations, Interfaces, Systems, and Beyond](https://huggingface.co/papers/2612.02428) | Computer graphics separates building a scene from rendering it into pixels, whereas early text-to-video models folded both tasks into one ge… | 💡 [GenRender-Hub/Awesome-Generative-Renderers](https://github.com/GenRender-Hub/Awesome-Generative-Renderers) 85★ |
| 25 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7129★ |
| 173 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 124398★ |
| 79 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 90 | [RAG-Anything: All-in-One RAG Framework](https://huggingface.co/papers/2510.12323) | RAG-Anything is a unified framework that enhances multimodal knowledge retrieval by integrating cross-modal relationships and semantic match… | [HKUDS/RAG-Anything](https://github.com/HKUDS/RAG-Anything) 25321★ |
| 79 | [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://huggingface.co/papers/2504.19413) | Mem0, a memory-centric architecture with graph-based memory, enhances long-term conversational coherence in LLMs by efficiently extracting,… | [mem0ai/mem0](https://github.com/mem0ai/mem0) 69927★ |
| 52 | [MediaStormBench-CameraLog: Can Multimodal Models Identify a Camera's Log Curve?](https://huggingface.co/papers/2611.32172) | MediaStormBench is a multimodal benchmark for real-world film and television production, with each subset drawn from MediaStorm's day-to-day… | 💡 [MediaStorm-Tech/MediaStormBench](https://github.com/MediaStorm-Tech/MediaStormBench) 107★ |
| 172 | [InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790) | InCoder-32B is a 32-billion-parameter code model trained on industrial datasets with extended context length and execution verification to i… | [CSJianYang/Industrial-Coder](https://github.com/CSJianYang/Industrial-Coder) 1126★ |
| 88 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94760★ |
| 161 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20293★ |
| 5 | [Manina-4B-HD-1.0: Single-Pass Mobile GUI Grounding at a 1,280-Token Visual Budget](https://huggingface.co/papers/2612.00985) | Graphical user interface (GUI) agents operating on real mobile devices require accurate visual grounding under tight compute and resolution… | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent) 5808★ |
| 41 | [Geometric Context Transformer for Streaming 3D Reconstruction](https://huggingface.co/papers/2604.14141) | LingBot-Map is a feed-forward 3D foundation model that reconstructs scenes from video streams using a geometric context transformer architec… | [robbyant/lingbot-map](https://github.com/robbyant/lingbot-map) 19468★ |
| 88 | [OpenGame: Open Agentic Coding for Games](https://huggingface.co/papers/2604.18394) | OpenGame is an open-source agentic framework for end-to-end web game creation that uses specialized code models and evaluation benchmarks to… | [leigest519/OpenGame](https://github.com/leigest519/OpenGame) 3502★ |
| 28 | [PaddleOCR-VL-1.6: Expanding the Frontier of Document Parsing with Under-Optimized Region Refinement…](https://huggingface.co/papers/2606.03264) | PaddleOCR-VL-1.6 enhances document parsing performance through targeted data optimization and progressive post-training techniques, achievin… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93624★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 37060★ |
| 20 | [FrontierVideo: Benchmarking Coding Agents for Professional Video Production](https://huggingface.co/papers/2611.39988) | Coding agents are extending digital artifact creation from documents and websites to video. | 💡 [FrontierVideo/FrontierVideo](https://github.com/FrontierVideo/FrontierVideo) 253★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 37056★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 1 | [ergo](https://huggingface.co/Amazon-FMR/Ergo) | text-generation | 1683 | 2 |
| 13 | [cellgemma e4b](https://huggingface.co/google/cellgemma-e4b) | text-generation | 305 | 1 |
| 26 | [looped qwen3.8 flash next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | — | 166 | 1 |
| 28 | [lumine2](https://huggingface.co/LumineResearch/Lumine2) | image-text-to-text | 174 | 1 |
| 48 | [ben3](https://huggingface.co/PramaLLC/BEN3) | image-segmentation | 118 | 1 |
| 49 | [libra tts](https://huggingface.co/Ekam/Libra-TTS) | text-to-speech | 123 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 44 | 12 | [NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) | `cryptography` `security` | [讨论](https://lobste.rs/s/ysw16u/nsa_advises_immediate_transition_post) |
| 87 | 11 | [Take care redacting WebP images](https://octet-stream.net/b/scb/2026-11-29-take-care-redacting-webp-images.html) | `graphics` `privacy` | [讨论](https://lobste.rs/s/pyhph5/take_care_redacting_webp_images) |
| 36 | 4 | [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory/) | `cryptography` | [讨论](https://lobste.rs/s/jz4gjm/what_make_nsa_advisory) |
| 156 | 36 | [The Big List of Slop](https://ohadravid.github.io/posts/2026-11-list-of-slop/) | `practices` | [讨论](https://lobste.rs/s/5kmyma/big_list_slop) |
| 28 | 0 | [Continuwuity v26.11.0](https://forgejo.ellis.link/continuwuation/continuwuity/releases/tag/v26.11.0) | `distributed` `release` | [讨论](https://lobste.rs/s/qn9kvg/continuwuity_v26_11_0) |
| 18 | 1 | [Implementing 128-bit atomics in Cranelift](https://trifectatech.org/blog/implementing-128-bit-atomics-in-cranelift/) | `compilers` `rust` | [讨论](https://lobste.rs/s/51e1sh/implementing_128_bit_atomics_cranelift) |
| 27 | 7 | [The Cabinet of Keyboard Curiosities](https://www.datagubbe.se/keycurcab/) | `hardware` | [讨论](https://lobste.rs/s/m91a8e/cabinet_keyboard_curiosities) |
| 9 | 0 | [counting large numbers of events in small floating point registers](https://dotat.at/@/2026-12-02-approx-count.html) | `compsci` | [讨论](https://lobste.rs/s/azufox/counting_large_numbers_events_small) |
| 6 | 2 | [Amber Eye: a Slay the Spire engine approaching top-level play](https://8e9f.github.io/amber_eye/) | `ai` `games` | [讨论](https://lobste.rs/s/bi3qf0/amber_eye_slay_spire_engine_approaching) |
| 50 | 23 | [Tecolot - Native terminal for macOS](https://tecolot.com/) | `mac` | [讨论](https://lobste.rs/s/ayjx8b/tecolot_native_terminal_for_macos) |
| 44 | 1 | [Hare 0.26.3 released](https://harelang.org/blog/2026-12-01-hare-0.26.3-released/) | `programming` `release` | [讨论](https://lobste.rs/s/ilslmt/hare_0_26_3_released) |
| 3 | 2 | [NPM crossed 1T monthly downloads in September](https://jonchurch.com/npm-global-trend/) | `javascript` | [讨论](https://lobste.rs/s/miqjpe/npm_crossed_1t_monthly_downloads) |
| 30 | 14 | [Killed any mutants lately?](https://entropicthoughts.com/killed-any-mutants-recently) | `testing` | [讨论](https://lobste.rs/s/t9cnft/killed_any_mutants_lately) |
| 75 | 22 | [“…and the proof is checked in Lean”](https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/) | `formalmethods` | [讨论](https://lobste.rs/s/bmrool/proof_is_checked_lean) |
| 65 | 8 | [ty 1.0: an extremely fast Python type checker and language server](https://astral.sh/blog/ty-1.0) | `python` `release` | [讨论](https://lobste.rs/s/iwhqyc/ty_1_0_extremely_fast_python_type_checker) |
| 22 | 15 | [Introducing Laravel Rust](https://laravel.com/blog/introducing-laravel-for-rust) | `rust` `web` | [讨论](https://lobste.rs/s/olmjh7/introducing_laravel_rust) |
| 6 | 3 | [Creating Beveled Corners with “corner-shape”](https://www.joshwcomeau.com/css/bevel-corners/) | `web` | [讨论](https://lobste.rs/s/0errbn/creating_beveled_corners_with_corner) |
| 17 | 7 | [NESDev Compo '26](https://itch.io/jam/nesdev-compo-2026) | `games` `retrocomputing` | [讨论](https://lobste.rs/s/lxrinx/nesdev_compo_26) |
| 67 | 7 | [age and post-quantum cryptography](https://age-encryption.org/pq-warning) | `cryptography` `security` | [讨论](https://lobste.rs/s/r3jksp/age_post_quantum_cryptography) |
| 1 | 0 | [Peer (to peer) Programming](https://meejah.ca/blog/peer-programming) | `networking` | [讨论](https://lobste.rs/s/mnzi2g/peer_peer_programming) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 120 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 101 | 63 | 62% | — |
| 🔴 先核对 | 47 | 29 | 61% | 0 天 |
| 🟡 在降温 | 6 | 0 | 0% | — |
| 🔵 已被发现 | 5 | 3 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 28 | 13 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [CzzzzzzJ/mdldm-maitian](https://github.com/CzzzzzzJ/mdldm-maitian) | 2026-11-18 | 🚀 爆发 | 1147 | 2604 | 0 | ✅ 起来了 |
| [Doug-218/blender-ai-copilot-forge](https://github.com/Doug-218/blender-ai-copilot-forge) | 2026-11-18 | 🟢 窗口内 | 510 | 0 | 0 | 仓库没了 |
| [Immortal-Protocols/lastbook](https://github.com/Immortal-Protocols/lastbook) | 2026-11-18 | 🚀 爆发 | 1900 | 3186 | 0 | 没起来 |
| [chuanqisun/spaceship](https://github.com/chuanqisun/spaceship) | 2026-11-18 | 🚀 爆发 | 774 | 1162 | 9 | 没起来 |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 2026-11-18 | 🔴 先核对 | 1878 | 13066 | 1 | ✅ 起来了 |
| [huami-dev/GestaltX](https://github.com/huami-dev/GestaltX) | 2026-11-18 | 🚀 爆发 | 8197 | 9250 | 0 | 没起来 |
| [mdiri-ai/SoduWork](https://github.com/mdiri-ai/SoduWork) | 2026-11-18 | 🟢 窗口内 | 2210 | 9572 | 0 | ✅ 起来了 |
| [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | 2026-11-18 | 🔴 先核对 | 978 | 3090 | 0 | ✅ 起来了 |
| [zovulrira1974/blender-ai-copilot-assets](https://github.com/zovulrira1974/blender-ai-copilot-assets) | 2026-11-18 | 🟢 窗口内 | 510 | 0 | 0 | 仓库没了 |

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
