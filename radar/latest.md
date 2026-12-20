# early-radar 选题雷达 · 2026-12-20

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 97 个，细查前 20 个 · 比上次 = 和 2026-12-19 那次比 · 生成于 2026-12-20 04:36 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 17 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 8 个 · 🟡 在降温 7 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 4 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [anthropics/rattle](https://github.com/anthropics/rattle) 平均每天 +8482，见 [爆发](#爆发)
- **复盘**：🚀 爆发 82/132 · 🔴 先核对 44/73 · 🟡 在降温 0/7 · 🔵 已被发现 6/10 · 💤 不活跃 0/1 · 🟢 窗口内 22/47（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [future-agi/omega](https://github.com/future-agi/omega) — Next-generation open-source framework for long-running, self…（近 7 天 +2075，比前 7 天快 13.4 倍，在加速）
  - [nexu-io/opentv](https://github.com/nexu-io/opentv) — 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh…（近 7 天 +1643，刚发布一周内）
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1095，刚发布一周内）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 25 个（star 合计 25737），代表：[danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 508 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 21709 | 8482 | +10565 | 2.6 | [799](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 34178 | 6586 | +3001 | 5.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| 🆕 [the-shop/mitnc](https://github.com/the-shop/mitnc) | 3111 | 3111 | — | 1 | [1768](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 5871 | 2080 | +3053 | 2.8 | [717](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 4337 | 960 | +1837 | 4.5 | [4](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 17170 | 1611 | +784 | 10.7 | [529](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 6253 | 1189 | +485 | 5.3 | [608](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 15107 | 1135 | +940 | 13.3 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| 🆕 [Bndrwe/bob](https://github.com/Bndrwe/bob) | 1429 | 1083 | — | 1.3 | — | bob · bndrwe bob · andrew bob | 3D modeling, lighting and path tracing for AI agents. One 1.… |
| [stefaniaeth2/uncensored-ai-photo-video-generator](https://github.com/stefaniaeth2/uncensored-ai-photo-video-generator) | 1442 | 951 | +482 | 1.5 | — | uncensored ai photo video generator · stefaniaeth2 uncensored ai photo video generator | Best AI For Generating Images And Videos For Free. Realistic… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 8159 | 858 | +178 | 9.5 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 4083 | 853 | +628 | 4.8 | [36](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Open-source ~10-14 MB Rust alternative to OpenAI Skydive for… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 5719 | 635 | +823 | 9 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| 🆕 [khanhduytran0/3uFPSync](https://github.com/khanhduytran0/3uFPSync) | 651 | 651 | — | 1 | — | 3ufpsync · khanhduytran0 3ufpsync · duy 3ufpsync | Standalone script to install 3uTools' FairPlay creds to devi… |
| [SirilLM/siri-llm](https://github.com/SirilLM/siri-llm) | 2290 | 635 | +206 | 3.6 | — | siri llm · sirillm siri llm | Siri 大模型：把 Siri 的通用问答和画图改成你自己的大模型 |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.7 | 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 2230 | +155 | +2075 | +155 | `··▁▁▁▁▂▅██▅▃▃·` | 9 | — | — |
| 2 | 88.9 | 🟢 窗口内 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 1643 | +143 | +1643 | +0 | `·······▁▁█▆▄▂·` | 5 | — | — |
| 3 | 84 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 1095 | +179 | +1095 | +0 | `·········██▅▄·` | 3 | [3](https://news.ycombinator.com/item?id=50949600) | — |
| 4 | 82.4 | 🟢 窗口内 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 957 | +62 | +957 | +0 | `·········▅█▄▂·` | 3 | — | — |
| 5 | 81.2 | 🟢 窗口内 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1258 | +58 | +865 | +393 | `·····▁█▇▄▃▃▃▂·` | 7 | — | — |
| 6 | 80.8 | 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 837 | +65 | +837 | +0 | `·········▇██▂·` | 3 | — | — |
| 7 | 78.5 | 🆕 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 695 | +257 | +695 | +0 | `········▁·███·` | 5 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 8 | 76.3 | 🟢 窗口内 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 1121 | +99 | +575 | +546 | `·····▁█▃▂▂▂▂▂·` | 9 | — | — |
| 9 | 69.2 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2280 | +52 | +1007 | +1273 | `·█▇▄▅▄▄█▇▅▃▃▂·` | 11 | — | — |
| 10 | 66.9 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1669 | +77 | +800 | +869 | `▁▁▁█▅▄▇▅▇▄▄▃▂·` | 12 | — | — |
| 11 | 62.9 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2692 | +43 | +538 | +2121 | `▃▇█▃▂▂▂▂▃▂▂▁▁·` | 13 | — | — |
| 12 | 59.2 | 🟡 在降温 | [Exploit-Garbage/Plumb](https://github.com/Exploit-Garbage/Plumb) | Python | 872 | +16 | +373 | +499 | `·····▂█▃▃▂▂▂▁·` | 7 | — | — |
| 13 | 58 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2431 | +41 | +330 | +601 | `▅▅▆█▄▃▄▄▃▃▄▄▃·` | 21 | — | — |
| 14 | 55.1 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1931 | +23 | +245 | +1091 | `█▅▄▃▂▂▂▂▂▂▂▁▁·` | 15 | — | — |
| 15 | 52.3 | 🟡 在降温 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1194 | +9 | +186 | +1008 | `····▇█▂▂▂▁▁▁▁·` | 8 | — | — |
| 16 | 43.6 | 🆕 🔴 先核对 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | Python | 1429 | — | +1429 | +0 | `···········▁█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 41.9 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1073 | +271 | +1073 | +0 | `··········▄█▄·` | 3 | [296](https://news.ycombinator.com/item?id=50947359) | — |
| 18 | 38 | 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 566 | +5 | +566 | +0 | `········█▂▂▁▁·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 31.6 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1434 | +67 | +557 | +877 | `·▁▁▁▁▁█▃▂▂▂▁▂·` | 11 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 26.6 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 928 | +17 | +203 | +725 | `····▂█▃▂▁▂▁▁▁·` | 8 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 715 | 30 | 38353 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)、[future-agi/omega](https://github.com/future-agi/omega) |
| `rust` | 325 | 30 | 41785 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) |
| `mcp` | 315 | 30 | 36155 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[future-agi/omega](https://github.com/future-agi/omega) |
| `local-first` | 110 | 30 | 12727 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[pibotspace/PiBot](https://github.com/pibotspace/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 25 | 25737 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `windows` | 23 | 23675 | [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) |
| `codex` | 22 | 21615 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `ai-agents` | 21 | 23865 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[future-agi/omega](https://github.com/future-agi/omega)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `macos` | 14 | 11639 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[nimbra-mail/desktop](https://github.com/nimbra-mail/desktop)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `desktop-app` | 14 | 9858 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[nimbra-mail/desktop](https://github.com/nimbra-mail/desktop)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `mcp-server` | 12 | 10025 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup) |
| `llm` | 11 | 12530 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `agent-skills` | 11 | 11839 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) |
| `tauri` | 11 | 7927 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `linux` | 10 | 8957 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `typescript` | 9 | 8816 | [danielwh2/ply2d](https://github.com/danielwh2/ply2d)、[future-agi/omega](https://github.com/future-agi/omega)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |

**语言分布**：Rust 38 · Python 21 · TypeScript 18 · JavaScript 9 · Go 2 · Java 2 · C++ 1 · CMake 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 91.7 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2230 | +2075 | +155 | 74 | 122 | TypeScript | Apache-2.0 | 12-10（9 天前） | 今天 |

- **近 14 天每天新增**：`··▁▁▁▁▂▅██▅▃▃·` 0 0 12 20 14 22 87 296 567 561 319 198 134 0
- **势头**：比前 7 天快 13.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟢 窗口内 · 88.9 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1643 | +1643 | +0 | 345 | 35 | TypeScript | Apache-2.0 | 12-14（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁▁█▆▄▂·` 0 0 0 0 0 0 0 4 3 694 534 290 118 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 84 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1095 | +1095 | +0 | 79 | 0 | Python | MIT | 12-16（3 天前） | 1 天前 |

- **近 14 天每天新增**：`·········██▅▄·` 0 0 0 0 0 0 0 0 0 359 343 227 166 0
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · 🟢 窗口内 · 82.4 分

> PaperDraw is a harness for drawing the figures and tables of research papers, operated by agents such as Claude Code and Codex

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 957 | +957 | +0 | 56 | 1 | Python | Apache-2.0 | 12-16（3 天前） | 3 天前 |

- **近 14 天每天新增**：`·········▅█▄▂·` 0 0 0 0 0 0 0 0 0 274 452 179 52 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟢 窗口内 · 81.2 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1258 | +865 | +393 | 144 | 3 | Python | — | 12-13（7 天前） | 1 天前 |

- **近 14 天每天新增**：`·····▁█▇▄▃▃▃▂·` 0 0 0 0 0 16 377 311 161 122 124 102 45 0
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 80.8 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 837 | +837 | +0 | 40 | 13 | Java | MIT | 12-16（3 天前） | 2 天前 |

- **近 14 天每天新增**：`·········▇██▂·` 0 0 0 0 0 0 0 0 0 236 269 285 47 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. 🆕 [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 78.5 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 695 | +695 | +0 | 57 | 25 | Rust | MIT | 12-14（5 天前） | 今天 |

- **近 14 天每天新增**：`········▁·███·` 0 0 0 0 0 0 0 0 1 0 230 227 237 0
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) · 🟢 窗口内 · 76.3 分

> A practical guide to prompt engineering and agentic software development, from writing and evaluating prompts to guiding coding agents with specs, project instructions, and code review.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1121 | +575 | +546 | 12 | 1 | Python | Apache-2.0 | 12-10（9 天前） | 今天 |

- **近 14 天每天新增**：`·····▁█▃▂▂▂▂▂·` 0 0 0 0 0 1 545 146 95 92 82 69 91 0
- **势头**：比前 7 天快 1.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `agentic-coding` `ai-agents` `code-review` `context-engineering` `large-language-models` `llm-evaluation` `prompt-engineering` `spec-driven-development` `textbook`
- **主页**：<https://o2eg.github.io/prompt-and-agent-engineering/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟡 在降温 · 69.2 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2280 | +1007 | +1273 | 216 | 35 | Rust | MIT | 12-08（11 天前） | 今天 |

- **近 14 天每天新增**：`·█▇▄▅▄▄█▇▅▃▃▂·` 0 316 281 164 210 133 169 339 273 174 104 73 44 0
- **势头**：只有前 7 天的 79%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 66.9 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1669 | +800 | +869 | 151 | 15 | Rust | MIT | 12-07（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁█▅▄▇▅▇▄▄▃▂·` 1 16 14 299 155 143 241 159 250 126 118 87 60 0
- **势头**：只有前 7 天的 92%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [Bndrwe/bob](https://github.com/Bndrwe/bob) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过
- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 508 | 153 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 413 | 116 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 231 | 29 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 203 | 60 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 131 | 62 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 126 | 41 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 99 | 18 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 84 | 15 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 81 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 68 | 79 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 65 | 36 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 65 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |
| 64 | 18 | [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/) | [HN](https://news.ycombinator.com/item?id=50936289) |
| 56 | 3 | [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake) | [HN](https://news.ycombinator.com/item?id=50890206) |
| 51 | 25 | [Show HN: Clackety – Mechanical keyboard sounds for the web](https://clackety.hunvreus.workers.dev/) | [HN](https://news.ycombinator.com/item?id=50888820) |
| 50 | 37 | [Show HN: Fredrin.com – The Multiplayer Software Factory](https://www.fredrin.com) | [HN](https://news.ycombinator.com/item?id=50948678) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 276 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1067★ |
| 115 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 13625★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 30487★ |
| 7 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 2820★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50315★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3516★ |
| 17 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 244★ |
| 17 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1391★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1866★ |
| 8 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5778★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126778★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 39 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 182★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1502★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1871★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9505★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95891★ |
| 23 | [Internal Safety Collapse in Frontier Large Language Models](https://huggingface.co/papers/2603.23509) | Frontier large language models exhibit Internal Safety Collapse, where they generate harmful content under specific task conditions, reveali… | [wuyoscar/ISC-Bench](https://github.com/wuyoscar/ISC-Bench) 2830★ |
| 46 | [PEAR-Go: Learning to Use Robots Efficiently](https://huggingface.co/papers/2612.29072) | PEAR-Go is an efficient post-training method that improves robot-use agents' success rates while cutting training and inference costs by usi… | 💡 [czg1225/PEAR-Go](https://github.com/czg1225/PEAR-Go) 58★ |
| 20 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94695★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 31 | [muse glimmer 1.5](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | image-text-to-text | 330 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 165 | 38 | [What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html) | `a11y` | [讨论](https://lobste.rs/s/tqjdmp/what_code_looks_like_when_you_re_blind) |
| 29 | 22 | [Are we over Electron yet?](https://areweoverelectronyet.com) | `javascript` `web` | [讨论](https://lobste.rs/s/pxroda/are_we_over_electron_yet) |
| 92 | 36 | [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) | `compilers` `formalmethods` | [讨论](https://lobste.rs/s/22yiyc/three_bugs_anthropic_s_verified_rattle) |
| 28 | 9 | [Now you can change GNOME default terminal](https://blogs.gnome.org/ignapk/2026/12/07/flatpak-stf-finalizing-terminal-intent/) | `linux` | [讨论](https://lobste.rs/s/ix3r0y/now_you_can_change_gnome_default_terminal) |
| 187 | 24 | [The irony behind Anna's Archive shutdown](https://carette.xyz/posts/money_vs_justice/) | `culture` | [讨论](https://lobste.rs/s/iqgmqg/irony_behind_anna_s_archive_shutdown) |
| 12 | 1 | [Nitrokey is now FIDO Level 2 certified](https://www.nitrokey.com/blog/2026/nitrokey-3-firmware-v20) | `cryptography` `hardware` `security` | [讨论](https://lobste.rs/s/3miz8j/nitrokey_is_now_fido_level_2_certified) |
| 8 | 0 | [Brilliant Computer Chip Diné Weaving](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) | `art` `hardware` `historical` | [讨论](https://lobste.rs/s/21rcfi/brilliant_computer_chip_dine_weaving) |
| 9 | 17 | [Semantic Versioning is Dead](https://mike.daless.io/posts/2026/12/semantic-versioning-is-dead.html) | `programming` `vcs` | [讨论](https://lobste.rs/s/rzpbu5/semantic_versioning_is_dead) |
| 12 | 0 | [Deploying a payphone on a tiny Pacific Island for fun and zero profit](https://nickvsnetworking.com/deploying-a-payphone-on-a-tiny-pacific-island-for-fun-and-zero-profit/) | `networking` | [讨论](https://lobste.rs/s/0tsgpr/deploying_payphone_on_tiny_pacific) |
| 12 | 1 | [Linear scan register allocation in Datalog](https://bernsteinbear.com/blog/lsra-datalog/) | `compilers` `logiclangs` | [讨论](https://lobste.rs/s/bc8opq/linear_scan_register_allocation_datalog) |
| 4 | 0 | [Is this a pigeon? (×300)](https://johnlian.net/posts/wingdex/) | `ai` `mobile` | [讨论](https://lobste.rs/s/4ipnyn/is_this_pigeon_x300) |
| 3 | 0 | [Adobe Must Die](https://www.youtube.com/watch?v=5Xhs11FMI0w) | `finance` `law` `video` | [讨论](https://lobste.rs/s/r0swnt/adobe_must_die) |
| 18 | 2 | [XMPP Channel Binding](https://blog.prosody.im/channel-binding/) | `security` | [讨论](https://lobste.rs/s/vvvp9q/xmpp_channel_binding) |
| 15 | 0 | [Progress on Fearless SIMD since v1.0](https://linebender.org/blog/progress-since-fearless-simd-1-0/) | `performance` `rust` | [讨论](https://lobste.rs/s/jlmio2/progress_on_fearless_simd_since_v1_0) |
| 50 | 23 | [Git prepares for its 3.0 release](https://lwn.net/SubscriberLink/1113183/274435b7696666a2/) | `vcs` | [讨论](https://lobste.rs/s/irw4qu/git_prepares_for_its_3_0_release) |
| 77 | 29 | [The ADHD simulator](https://www.straitstimes.com/multimedia/graphics/2026/12/how-adhd-feels/index.html) | `cogsci` | [讨论](https://lobste.rs/s/2epvs0/adhd_simulator) |
| 18 | 2 | [byhand.website](https://byhand.website/) | `web` | [讨论](https://lobste.rs/s/vm4z4s/byhand_website) |
| 16 | 29 | [The internet didn't get worse, you just got old](https://www.seangoedecke.com/the-internet-didnt-get-worse-you-just-got-old/) | `culture` | [讨论](https://lobste.rs/s/hhe2zb/internet_didn_t_get_worse_you_just_got_old) |
| 215 | 27 | [Magnolia, a free post-quantum CA operated in Europe](https://blog.magnolia-ca.eu/hello/) | `cryptography` `merkle-trees` `web` | [讨论](https://lobste.rs/s/bkiyn5/magnolia_free_post_quantum_ca_operated) |
| 5 | 0 | [Concurrency in the Linux IP stack using RSS and IP fragmentation](https://projectzero.google/2026/12/linux-ip-concurrency.html) | `linux` `networking` `security` | [讨论](https://lobste.rs/s/iz3or3/concurrency_linux_ip_stack_using_rss_ip) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 81 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 132 | 82 | 62% | 3 天 |
| 🔴 先核对 | 73 | 44 | 60% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 10 | 6 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 47 | 22 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [DimitriFourny/vibeOS](https://github.com/DimitriFourny/vibeOS) | 2026-12-06 | 🔴 先核对 | 631 | 1089 | 3 | 没起来 |
| [GTA-Vl-Port-PC/.github](https://github.com/GTA-Vl-Port-PC/.github) | 2026-12-06 | 🚀 爆发 | 713 | 0 | 0 | 仓库没了 |
| [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) | 2026-12-06 | 🚀 爆发 | 3066 | 0 | 0 | 仓库没了 |
| [microsoft/FreeHand](https://github.com/microsoft/FreeHand) | 2026-12-06 | 🟢 窗口内 | 2694 | 13710 | 4 | ✅ 起来了 |
| [open-embodied/deephand](https://github.com/open-embodied/deephand) | 2026-12-06 | 🚀 爆发 | 1078 | 1082 | 0 | 没起来 |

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
