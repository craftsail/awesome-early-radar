# early-radar 选题雷达 · 2026-12-21

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 93 个，细查前 20 个 · 比上次 = 和 2026-12-20 那次比 · 生成于 2026-12-21 05:01 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 23 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 6 个 · 🟡 在降温 6 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 7 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [the-shop/mitnc](https://github.com/the-shop/mitnc) 平均每天 +8800，见 [爆发](#爆发)
- **复盘**：🚀 爆发 84/135 · 🔴 先核对 45/75 · 🟡 在降温 0/7 · 🔵 已被发现 6/10 · 💤 不活跃 0/1 · 🟢 窗口内 22/47（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [future-agi/omega](https://github.com/future-agi/omega) — Next-generation open-source framework for long-running, self…（近 7 天 +2055，比前 7 天快 4.6 倍，在加速）
  - [nexu-io/opentv](https://github.com/nexu-io/opentv) — 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh…（近 7 天 +1834，比前 7 天快 458.5 倍，在加速）
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1655，刚发布一周内）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 26 个（star 合计 25130），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 510 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 14525 | 8800 | +11414 | 1.7 | [2092](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 26586 | 7433 | +4877 | 3.6 | [810](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 36650 | 5905 | +2472 | 6.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| 🆕 [ChipBeeRegister/Lossless-Scaling-2026](https://github.com/ChipBeeRegister/Lossless-Scaling-2026) | 2865 | 2865 | — | 1 | — | lossless scaling 2026 · chipbeeregister lossless scaling 2026 | Lossless Scaling is a versatile application for resizing ima… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 7926 | 2064 | +2055 | 3.8 | [725](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 17795 | 1524 | +625 | 11.7 | [529](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 5590 | 1010 | +1253 | 5.5 | [5](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [khanhduytran0/3uFPSync](https://github.com/khanhduytran0/3uFPSync) | 1728 | 967 | +1077 | 1.8 | — | 3ufpsync · khanhduytran0 3ufpsync · duy 3ufpsync | Standalone script to install 3uTools' FairPlay creds to devi… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 6698 | 1067 | +445 | 6.3 | [613](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [Bndrwe/bob](https://github.com/Bndrwe/bob) | 2485 | 1063 | +1056 | 2.3 | [1](https://news.ycombinator.com/item?id=50978105) | bob · bndrwe bob · andrew bob | 3D modeling, lighting and path tracing for AI agents. One 1.… |
| [sai2fast/zword](https://github.com/sai2fast/zword) | 4622 | 332 | +989 | 13.9 | — | zword · sai2fast zword · patrick zword | The reverse engineering engine built for AI agents. Decompil… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 6590 | 657 | +871 | 10 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| 🆕 [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | 1130 | 853 | — | 1.3 | — | pretrain index · sudhendra pretrain index | Markdown-first pre-training knowledge base & lite-graph: 354… |
| [lymvista/DeskDive](https://github.com/lymvista/DeskDive) | 4605 | 794 | +522 | 5.8 | [36](https://news.ycombinator.com/item?id=50905062) | deskdive · lymvista deskdive | Open-source ~10-14 MB Rust alternative to OpenAI Skydive for… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 8277 | 786 | +118 | 10.5 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.5 | 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 2505 | +275 | +2055 | +450 | `·▁▁▁▁▂▅██▅▃▄▃·` | 10 | — | — |
| 2 | 90.2 | 🟢 窗口内 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 1838 | +195 | +1834 | +4 | `······▁▁█▆▄▂▃·` | 6 | — | — |
| 3 | 88.9 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 1655 | +560 | +1655 | +0 | `········▆▆▄▄█·` | 4 | [4](https://news.ycombinator.com/item?id=50949600) | — |
| 4 | 83 | 🟢 窗口内 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1008 | +51 | +1008 | +0 | `········▅█▄▂▂·` | 4 | — | — |
| 5 | 81.9 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 917 | +222 | +917 | +0 | `·······▁·▇▇█▆·` | 6 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 6 | 81.5 | 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 888 | +51 | +888 | +0 | `········▇██▂▂·` | 4 | — | — |
| 7 | 66.2 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2362 | +82 | +750 | +1612 | `█▇▄▅▄▄█▇▅▃▃▂▃·` | 12 | — | — |
| 8 | 66 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1760 | +91 | +734 | +1025 | `▁▁█▅▄▇▅▇▄▄▃▃▃·` | 13 | — | — |
| 9 | 64.1 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1312 | +54 | +608 | +704 | `····▁█▇▄▃▃▃▂▂·` | 8 | — | — |
| 10 | 62.7 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2739 | +47 | +527 | +1930 | `▇█▃▂▂▂▂▃▂▂▁▁▁·` | 14 | — | — |
| 11 | 58.6 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 2104 | +173 | +348 | +741 | `█▆▄▃▂▃▃▃▂▂▂▂▆·` | 16 | — | — |
| 12 | 48.8 | 🟡 在降温 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1214 | +20 | +131 | +1083 | `···▇█▂▂▂▁▁▁▁▁·` | 9 | — | — |
| 13 | 46.9 | 🔴 先核对 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | Python | 2485 | +1056 | +2485 | +0 | `··········▁█▄·` | 2 | [1](https://news.ycombinator.com/item?id=50978105) | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 45.1 | 🆕 🔴 先核对 | [stencil-hq/tern](https://github.com/stencil-hq/tern) | Rust | 1837 | — | +1837 | +0 | `···········▂█·` | 12 | [3](https://news.ycombinator.com/item?id=50975282) | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 42.6 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1203 | +130 | +1203 | +0 | `·········▄█▄▂·` | 4 | [301](https://news.ycombinator.com/item?id=50947359) | — |
| 16 | 42.2 | 🆕 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1129 | — | +1129 | +0 | `···········▁█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.7 | 🆕 🔴 先核对 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 883 | — | +877 | +6 | `·····▁▁▁▁▁▁▁█·` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 38.1 | 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 572 | +6 | +572 | +0 | `·······█▂▂▁▁▁·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 31.2 | 🔴 先核对 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 1207 | +86 | +516 | +691 | `····▁█▃▂▂▂▂▂▂·` | 10 | — | fork 不到 star 的 1% |
| 20 | 29.8 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1498 | +64 | +385 | +1113 | `▁▁▁▁▁█▃▂▂▂▁▂▁·` | 12 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 723 | 30 | 38455 | [future-agi/omega](https://github.com/future-agi/omega)、[Bndrwe/bob](https://github.com/Bndrwe/bob)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 333 | 30 | 43733 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) |
| `mcp` | 324 | 30 | 40035 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[future-agi/omega](https://github.com/future-agi/omega) |
| `local-first` | 109 | 30 | 14003 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 26 | 25130 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `ai-agents` | 24 | 29778 | [future-agi/omega](https://github.com/future-agi/omega)、[Bndrwe/bob](https://github.com/Bndrwe/bob)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `windows` | 22 | 24051 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) |
| `codex` | 22 | 19449 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `llm` | 13 | 15709 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `mcp-server` | 13 | 12448 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chen9965/shift](https://github.com/chen9965/shift)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup) |
| `macos` | 13 | 11722 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `desktop-app` | 13 | 10211 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |
| `developer-tools` | 11 | 8114 | [stencil-hq/tern](https://github.com/stencil-hq/tern)、[chen9965/shift](https://github.com/chen9965/shift)、[JJordan0C/owlr-ai](https://github.com/JJordan0C/owlr-ai) |
| `tauri` | 11 | 8006 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `linux` | 10 | 10227 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `typescript` | 10 | 7273 | [future-agi/omega](https://github.com/future-agi/omega)、[chen9965/shift](https://github.com/chen9965/shift)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |

**语言分布**：Rust 35 · Python 21 · TypeScript 18 · JavaScript 8 · Go 2 · Java 2 · C 1 · C++ 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 91.5 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2505 | +2055 | +450 | 90 | 97 | TypeScript | Apache-2.0 | 12-10（10 天前） | 今天 |

- **近 14 天每天新增**：`·▁▁▁▁▂▅██▅▃▄▃·` 0 12 20 14 22 87 295 566 561 319 198 237 174 0
- **势头**：比前 7 天快 4.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟢 窗口内 · 90.2 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1838 | +1834 | +4 | 383 | 44 | TypeScript | Apache-2.0 | 12-14（6 天前） | 今天 |

- **近 14 天每天新增**：`······▁▁█▆▄▂▃·` 0 0 0 0 0 0 4 3 694 534 290 137 176 0
- **势头**：比前 7 天快 458.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 88.9 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1655 | +1655 | +0 | 121 | 2 | Python | MIT | 12-16（4 天前） | 今天 |

- **近 14 天每天新增**：`········▆▆▄▄█·` 0 0 0 0 0 0 0 0 359 342 227 234 493 0
- **势头**：刚发布一周内
- **HN**：发过 2 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · 🟢 窗口内 · 83 分

> PaperDraw is a harness for drawing the figures and tables of research papers, operated by agents such as Claude Code and Codex

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1008 | +1008 | +0 | 57 | 1 | Python | Apache-2.0 | 12-16（4 天前） | 4 天前 |

- **近 14 天每天新增**：`········▅█▄▂▂·` 0 0 0 0 0 0 0 0 274 452 179 58 45 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 81.9 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 917 | +917 | +0 | 74 | 26 | Rust | MIT | 12-14（6 天前） | 今天 |

- **近 14 天每天新增**：`·······▁·▇▇█▆·` 0 0 0 0 0 0 0 1 0 229 227 273 187 0
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 81.5 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 888 | +888 | +0 | 40 | 13 | Java | MIT | 12-16（4 天前） | 3 天前 |

- **近 14 天每天新增**：`········▇██▂▂·` 0 0 0 0 0 0 0 0 236 269 285 59 39 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟡 在降温 · 66.2 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2362 | +750 | +1612 | 221 | 47 | Rust | MIT | 12-08（12 天前） | 今天 |

- **近 14 天每天新增**：`█▇▄▅▄▄█▇▅▃▃▂▃·` 316 281 164 210 133 169 339 273 173 104 73 52 75 0
- **势头**：只有前 7 天的 47%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 66 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1760 | +734 | +1025 | 160 | 21 | Rust | MIT | 12-07（13 天前） | 1 天前 |

- **近 14 天每天新增**：`▁▁█▅▄▇▅▇▄▄▃▃▃·` 16 14 299 155 143 240 158 250 126 118 86 73 81 0
- **势头**：只有前 7 天的 72%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 64.1 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1312 | +608 | +704 | 147 | 3 | Python | — | 12-13（8 天前） | 2 天前 |

- **近 14 天每天新增**：`····▁█▇▄▃▃▃▂▂·` 0 0 0 0 16 377 311 161 122 124 102 49 50 0
- **势头**：只有前 7 天的 86%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟡 在降温 · 62.7 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2739 | +527 | +1930 | 190 | 42 | Rust | MIT | 12-06（14 天前） | 2 天前 |

- **近 14 天每天新增**：`▇█▃▂▂▂▂▃▂▂▁▁▁·` 691 761 178 84 72 85 59 205 120 62 53 42 45 0
- **势头**：只有前 7 天的 27%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [Bndrwe/bob](https://github.com/Bndrwe/bob) — 一天进了一半以上的 star，但 HN 上没火过
- [stencil-hq/tern](https://github.com/stencil-hq/tern) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) — fork 不到 star 的 1%
- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 510 | 155 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 451 | 195 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 421 | 119 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 232 | 29 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 218 | 68 | [Show HN: Tiny Camera with Lidar and SLAM for drones and robots](https://mightycamera.com/pro) | [HN](https://news.ycombinator.com/item?id=50939404) |
| 204 | 60 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 171 | 44 | [Show HN: Supergif – Rethinking GIF compression 38 years later](https://github.com/jordanful/supergif) | [HN](https://news.ycombinator.com/item?id=50950997) |
| 150 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 145 | 14 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 131 | 63 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 128 | 42 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 99 | 18 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 84 | 16 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 82 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 68 | 79 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 67 | 37 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 65 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |
| 64 | 18 | [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/) | [HN](https://news.ycombinator.com/item?id=50936289) |
| 60 | 44 | [Show HN: Which way should your coffee lid hole point?](https://suvakov.github.io/vibes/CoffeeCupNavigation/index.html) | [HN](https://news.ycombinator.com/item?id=50952125) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 8 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 4090★ |
| 280 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1184★ |
| 116 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 13836★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 30673★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3700★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50414★ |
| 17 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 403★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1871★ |
| 10 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5850★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126870★ |
| 17 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1415★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 39 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 274★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1942★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95957★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9525★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1545★ |
| 20 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94737★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 7952★ |
| 49 | [PEAR-Go: Learning to Use Robots Efficiently](https://huggingface.co/papers/2612.29072) | PEAR-Go is an efficient post-training method that improves robot-use agents' success rates while cutting training and inference costs by usi… | 💡 [czg1225/PEAR-Go](https://github.com/czg1225/PEAR-Go) 65★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 50 | [minimax h3 singularity v3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | image-to-video | 149 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 20 | 3 | [We have protobuf at home](https://linkdd.github.io/blog/posts/2026-12-20-we-have-protobuf-at-home/) | `c` `programming` | [讨论](https://lobste.rs/s/ahbqfs/we_have_protobuf_at_home) |
| 59 | 4 | [The idea was so cool, I just had to try it](https://unsung.aresluna.org/the-idea-was-so-cool-i-just-had-to-try-it/) | `design` `historical` | [讨论](https://lobste.rs/s/ehd2d8/idea_was_so_cool_i_just_had_try_it) |
| 99 | 25 | [Adobe Must Die](https://www.youtube.com/watch?v=5Xhs11FMI0w) | `finance` `law` `video` | [讨论](https://lobste.rs/s/r0swnt/adobe_must_die) |
| 16 | 1 | [A 17 year old macOS bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) | `c` `osdev` | [讨论](https://lobste.rs/s/prxzq7/17_year_old_macos_bug) |
| 39 | 3 | [Postmortem on Compiler Explorer hacks 2026-12-17 through 2026-12-19](https://www.patreon.com/mattgodbolt/posts/postmortem-on-12-178783593) | `security` | [讨论](https://lobste.rs/s/bqr7fk/postmortem_on_compiler_explorer_hacks) |
| 11 | 0 | [yubikey-agent, Now with Post-Quantum SSH Keys](https://words.filippo.io/yubikey-agent-pqc/) | `release` `security` | [讨论](https://lobste.rs/s/l1bhmq/yubikey_agent_now_with_post_quantum_ssh) |
| 30 | 11 | [Ruby 4.1 Is the Most Memory Efficient Version of Ruby](https://railsatscale.com/2026-12-19-ruby-4-1-is-the-most-memory-efficient-version-of-ruby/) | `ruby` | [讨论](https://lobste.rs/s/scp6wz/ruby_4_1_is_most_memory_efficient_version) |
| 4 | 0 | [How I made a custom game engine and released my first indie game](https://www.youtube.com/watch?v=vgLJN18-FWI) | `c++` `games` `graphics` `video` | [讨论](https://lobste.rs/s/jwv7eq/how_i_made_custom_game_engine_released_my) |
| 29 | 0 | [Pwning the Wii: Contentbomb](https://layle.me/posts/contentbomb/) | `assembly` `hardware` `security` | [讨论](https://lobste.rs/s/fxzlvy/pwning_wii_contentbomb) |
| 5 | 8 | [Oxygen Labs Project Experimenting With New KDE Styling Concepts](https://www.phoronix.com/news/KDE-Oxygen-Labs-Styling) | `design` `linux` | [讨论](https://lobste.rs/s/k8cwwf/oxygen_labs_project_experimenting_with) |
| 51 | 53 | [Are we over Electron yet?](https://areweoverelectronyet.com) | `javascript` `web` | [讨论](https://lobste.rs/s/pxroda/are_we_over_electron_yet) |
| 4 | 3 | [We're probably looking at the end of running "stable versions"](https://utcc.utoronto.ca/~cks/space/blog/sysadmin/StableVersionsLikelyNoMore) | `culture` `programming` `security` | [讨论](https://lobste.rs/s/y0iwmd/we_re_probably_looking_at_end_running) |
| 207 | 43 | [What code looks like when you're blind](https://quin.fyi/posts/what-code-looks-like.html) | `a11y` | [讨论](https://lobste.rs/s/tqjdmp/what_code_looks_like_when_you_re_blind) |
| 36 | 1 | [Brilliant Computer Chip Diné Weaving](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) | `art` `hardware` `historical` | [讨论](https://lobste.rs/s/21rcfi/brilliant_computer_chip_dine_weaving) |
| 1 | 0 | [The Invisible Prison](https://www.youtube.com/watch?v=8v0lqe8j58Y) | `art` `video` | [讨论](https://lobste.rs/s/kwsiyu/invisible_prison) |
| 24 | 1 | [Is this a pigeon? (×300)](https://johnlian.net/posts/wingdex/) | `ai` `mobile` | [讨论](https://lobste.rs/s/4ipnyn/is_this_pigeon_x300) |
| 1 | 0 | [Unexpected goal drift during use of an internal model outside its approved safety case](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) | `ai` | [讨论](https://lobste.rs/s/zorod5/unexpected_goal_drift_during_use) |
| 108 | 39 | [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) | `compilers` `formalmethods` | [讨论](https://lobste.rs/s/22yiyc/three_bugs_anthropic_s_verified_rattle) |
| 29 | 4 | [Nitrokey is now FIDO Level 2 certified](https://www.nitrokey.com/blog/2026/nitrokey-3-firmware-v20) | `cryptography` `hardware` `security` | [讨论](https://lobste.rs/s/3miz8j/nitrokey_is_now_fido_level_2_certified) |
| 41 | 16 | [Now you can change GNOME default terminal](https://blogs.gnome.org/ignapk/2026/12/07/flatpak-stf-finalizing-terminal-intent/) | `linux` | [讨论](https://lobste.rs/s/ix3r0y/now_you_can_change_gnome_default_terminal) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 79 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 135 | 84 | 62% | 3 天 |
| 🔴 先核对 | 75 | 45 | 60% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 10 | 6 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 47 | 22 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 2026-12-07 | 🚀 爆发 | 1203 | 8727 | 0 | ✅ 起来了 |
| [atomsprout/vphone-windows](https://github.com/atomsprout/vphone-windows) | 2026-12-07 | 🚀 爆发 | 689 | 2423 | 1 | ✅ 起来了 |
| [google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers) | 2026-12-07 | 🚀 爆发 | 1038 | 1677 | 18 | 没起来 |
| [ibelick/skills](https://github.com/ibelick/skills) | 2026-12-07 | 🔴 先核对 | 2057 | 3538 | 5 | 没起来 |
| [larpcity/larp](https://github.com/larpcity/larp) | 2026-12-07 | 🚀 爆发 | 6868 | 0 | 0 | 仓库没了 |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 2026-12-07 | 🔴 先核对 | 1113 | 3327 | 0 | ✅ 起来了 |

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
