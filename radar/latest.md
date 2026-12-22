# early-radar 选题雷达 · 2026-12-22

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 95 个，细查前 20 个 · 比上次 = 和 2026-12-21 那次比 · 生成于 2026-12-22 06:20 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 0 个 · Show HN ✅ 21 条 · HF 论文 ✅ 20 篇 · Lobsters ❌ 解析失败：Failed to read JSON: invalid type: null, expected a str… · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：Lobsters、复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 7 个 · 🟡 在降温 7 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 5 个
- **今天新出现 2 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [the-shop/mitnc](https://github.com/the-shop/mitnc) 平均每天 +7502，见 [爆发](#爆发)
- **复盘**：🚀 爆发 87/141 · 🔴 先核对 48/79 · 🟡 在降温 0/7 · 🔵 已被发现 6/10 · 💤 不活跃 0/1 · 🟢 窗口内 23/48（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [nexu-io/opentv](https://github.com/nexu-io/opentv) — 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral sh…（近 7 天 +2054，比前 7 天快 293.4 倍，在加速）
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1885，刚发布一周内）
  - [future-agi/omega](https://github.com/future-agi/omega) — Next-generation open-source framework for long-running, self…（近 7 天 +1670，比前 7 天快 1.6 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 26066），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) — 510 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 20297 | 7502 | +5772 | 2.7 | [2150](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 30266 | 6534 | +3680 | 4.6 | [813](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 38945 | 5363 | +2295 | 7.3 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 9856 | 2013 | +1930 | 4.9 | [726](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| 🆕 [GuangYiDing/OPPO-Pad-Mini-macOS-Release](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release) | 2975 | 524 | +1931 | 5.7 | [1](https://news.ycombinator.com/item?id=50985445) | oppo pad mini macos release · guangyiding oppo pad mini macos release · xiaodingsiren oppo pad mini macos release | Native macOS 27.3 on OPPO Pad Mini (OPD2515, 8.8-inch 2.5K 1… |
| 🆕 [julianpatrick73/Anime-AI-Image-Video-Generator](https://github.com/julianpatrick73/Anime-AI-Image-Video-Generator) | 2226 | 497 | +1781 | 4.5 | — | anime ai image video generator · julianpatrick73 anime ai image video generator | Anime AI image & video generator: create anime characters, c… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 18389 | 1445 | +594 | 12.7 | [529](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| 🆕 [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) | 1742 | 265 | +1312 | 6.6 | — | ai girlfriend photo video generator · jasersandi ai girlfriend photo video generator | AI girlfriend photo & video generator: create your own AI gi… |
| 🆕 [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) | 1781 | 271 | +1292 | 6.6 | — | uncensored ai image video generator · kesnsandi uncensored ai image video generator | Uncensored AI image & video generator for adults (18+). Desi… |
| [saadkamal/opensky](https://github.com/saadkamal/opensky) | 7153 | 976 | +455 | 7.3 | [614](https://news.ycombinator.com/item?id=50920909) | opensky · saadkamal opensky · saad opensky | The best open-source alternative to OpenAI Skydive for macOS… |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 6386 | 969 | +796 | 6.6 | [5](https://news.ycombinator.com/item?id=50942393) | humanoit · azakhary humanoit · avetis humanoit | Open-source 3D character editor for body and face sculpting,… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 7471 | 674 | +881 | 11.1 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [Bndrwe/bob](https://github.com/Bndrwe/bob) | 2889 | 852 | +404 | 3.4 | [1](https://news.ycombinator.com/item?id=50978105) | bob · bndrwe bob · andrew bob | 3D modeling, lighting and path tracing for AI agents. 194x f… |
| [stencil-hq/tern](https://github.com/stencil-hq/tern) | 2646 | 199 | +809 | 13.3 | [4](https://news.ycombinator.com/item?id=50975282) | tern · stencil-hq tern · stencil tern | ⌥ Terminal with the workspace wired in. Built by Stencil Lab… |
| 🆕 [erlansandi76/AI-Futa-Manhwa-Generator](https://github.com/erlansandi76/AI-Futa-Manhwa-Generator) | 1302 | 289 | +801 | 4.5 | — | ai futa manhwa generator · erlansandi76 ai futa manhwa generator | Uncensored AI futa & manhwa character generator: trans and f… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 91.5 | 🟢 窗口内 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 2061 | +222 | +2054 | +7 | `·····▁▁█▆▄▂▃▃·` | 7 | — | — |
| 2 | 90.5 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 1885 | +230 | +1885 | +0 | `·······▆▅▄▄█▃·` | 5 | [4](https://news.ycombinator.com/item?id=50949600) | — |
| 3 | 89.1 | 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 2683 | +178 | +1670 | +1013 | `▁▁▁▁▂▅██▅▃▄▃▃·` | 11 | — | — |
| 4 | 84.1 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 1109 | +192 | +1108 | +1 | `······▁·▇▇█▆▆·` | 7 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 5 | 83.6 | 🟢 窗口内 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1062 | +54 | +1062 | +0 | `·······▅█▄▂▂▂·` | 5 | — | — |
| 6 | 81.8 | 🆕 🟢 窗口内 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | TypeScript | 911 | +37 | +911 | +0 | `·······▅▇█▆▄▂·` | 5 | — | — |
| 7 | 81 | 🟢 窗口内 | [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) | Java | 854 | -34 | +854 | +0 | `·······▇██▃▂▃·` | 5 | — | — |
| 8 | 64.7 | 🟡 在降温 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1917 | +157 | +643 | +1257 | `▁█▅▄▇▅▇▄▄▃▃▃▄·` | 14 | — | — |
| 9 | 63.7 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2467 | +105 | +585 | +1567 | `▇▄▅▄▄█▇▅▃▃▂▃▃·` | 13 | — | — |
| 10 | 62.3 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1373 | +61 | +508 | +865 | `···▁█▇▄▃▃▃▂▂▂·` | 9 | — | — |
| 11 | 60.7 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 2236 | +132 | +430 | +553 | `▇▅▃▂▃▃▃▃▂▂▂█▄·` | 17 | — | — |
| 12 | 59.3 | 🟡 在降温 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1567 | +69 | +374 | +1186 | `▁▁▁▁█▃▂▂▂▁▂▂▁·` | 13 | — | — |
| 13 | 59.2 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2783 | +44 | +370 | +1441 | `█▃▂▂▂▂▃▂▂▁▁▁▁·` | 15 | — | — |
| 14 | 47.8 | 🔴 先核对 | [Bndrwe/bob](https://github.com/Bndrwe/bob) | Python | 2889 | +404 | +2889 | +0 | `·········▁█▅▂·` | 3 | [1](https://news.ycombinator.com/item?id=50978105) | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 47.3 | 🔴 先核对 | [stencil-hq/tern](https://github.com/stencil-hq/tern) | Rust | 2645 | +808 | +2646 | +0 | `··········▂█▄·` | 13 | [4](https://news.ycombinator.com/item?id=50975282) | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 45.2 | 🟡 在降温 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1224 | +10 | +91 | +1133 | `··▇█▂▂▂▁▁▁▁▁▁·` | 10 | — | — |
| 17 | 44.6 | 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1688 | +558 | +1688 | +0 | `··········▁█▃·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 43 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1305 | +102 | +1305 | +0 | `········▄█▄▂▂·` | 5 | [302](https://news.ycombinator.com/item?id=50947359) | — |
| 19 | 42.8 | 🔴 先核对 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 1267 | +384 | +1253 | +14 | `····▁▁▁▁▁▁▁█▃·` | 8 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 31.8 | 🆕 🔴 先核对 | [adhikary97/RingScope](https://github.com/adhikary97/RingScope) | Swift | 200 | — | +200 | +0 | `············█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 730 | 30 | 41289 | [Bndrwe/bob](https://github.com/Bndrwe/bob)、[future-agi/omega](https://github.com/future-agi/omega)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 345 | 30 | 45844 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[stencil-hq/tern](https://github.com/stencil-hq/tern)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) |
| `mcp` | 335 | 30 | 42293 | [Bndrwe/bob](https://github.com/Bndrwe/bob)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[future-agi/omega](https://github.com/future-agi/omega) |
| `local-first` | 114 | 30 | 14500 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 26066 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) |
| `ai-agents` | 25 | 33677 | [Bndrwe/bob](https://github.com/Bndrwe/bob)、[future-agi/omega](https://github.com/future-agi/omega)、[stencil-hq/tern](https://github.com/stencil-hq/tern) |
| `codex` | 24 | 20854 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `windows` | 21 | 25511 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `mcp-server` | 16 | 15412 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chen9965/shift](https://github.com/chen9965/shift) |
| `llm` | 14 | 17522 | [codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| `macos` | 13 | 12378 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup) |
| `desktop-app` | 12 | 10210 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) |
| `tauri` | 12 | 8288 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[Aenvo/MuseLink](https://github.com/Aenvo/MuseLink) |
| `ai-agent` | 11 | 7382 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win)、[andrewngcanton-gif/MCP-SuperAssistant-G](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G) |
| `linux` | 10 | 10838 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox)、[web-casa/divemakeup](https://github.com/web-casa/divemakeup) |
| `developer-tools` | 10 | 8445 | [stencil-hq/tern](https://github.com/stencil-hq/tern)、[chen9965/shift](https://github.com/chen9965/shift)、[JJordan0C/owlr-ai](https://github.com/JJordan0C/owlr-ai) |

**语言分布**：Rust 37 · Python 21 · TypeScript 18 · JavaScript 8 · Java 3 · Go 2 · Swift 2 · C 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟢 窗口内 · 91.5 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2061 | +2054 | +7 | 415 | 41 | TypeScript | Apache-2.0 | 12-14（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▁█▆▄▂▃▃·` 0 0 0 0 0 4 3 694 534 290 137 215 184 0
- **势头**：比前 7 天快 293.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 90.5 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1885 | +1885 | +0 | 142 | 0 | Python | MIT | 12-16（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▆▅▄▄█▃·` 0 0 0 0 0 0 0 359 342 227 234 536 187 0
- **势头**：刚发布一周内
- **HN**：发过 2 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 89.1 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2683 | +1670 | +1013 | 90 | 115 | TypeScript | Apache-2.0 | 12-10（11 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▁▂▅██▅▃▄▃▃·` 12 20 14 22 87 295 563 561 317 196 236 199 161 0
- **势头**：比前 7 天快 1.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 84.1 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1109 | +1108 | +1 | 93 | 19 | Rust | MIT | 12-14（7 天前） | 今天 |

- **近 14 天每天新增**：`······▁·▇▇█▆▆·` 0 0 0 0 0 0 1 0 226 227 273 198 184 0
- **势头**：比前 7 天快 1108.0 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · 🟢 窗口内 · 83.6 分

> PaperDraw is a harness for drawing the figures and tables of research papers, operated by agents such as Claude Code and Codex

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1062 | +1062 | +0 | 61 | 1 | Python | Apache-2.0 | 12-16（5 天前） | 5 天前 |

- **近 14 天每天新增**：`·······▅█▄▂▂▂·` 0 0 0 0 0 0 0 274 452 179 58 60 39 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. 🆕 [xuliang2024/lowb](https://github.com/xuliang2024/lowb) · 🟢 窗口内 · 81.8 分

> AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT Plus/Pro、Claude、Gemini、Grok、Cursor 有货最低价、90 天价格历史与 170+ API 中转站可用率，内置 AI Agent 采购 CLI。AI subscription & API relay price comparison tracker.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 911 | +911 | +0 | 107 | 1 | TypeScript | — | 12-16（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▅▇█▆▄▂·` 0 0 0 0 0 0 0 146 205 255 171 98 36 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agent` `ai-pricing` `ai-subscription` `api-relay` `chatgpt` `claude` `claude-code` `cli` `codex` `cursor` `gemini` `grok` `llms-txt` `openai` `price-comparison` `price-tracker` `react` `typescript` `vite`
- **主页**：<https://lowb.cc>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [huizhi-ai/AI-IAM](https://github.com/huizhi-ai/AI-IAM) · 🟢 窗口内 · 81 分

> Enterprise Identity, RBAC & Gateway Governance for Humans and AI Agents (OIDC/JWT, Token Exchange, sk_live Keys, APISIX & MCP Gateway)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 854 | +854 | +0 | 40 | 13 | Java | MIT | 12-16（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▇██▃▂▃·` 0 0 0 0 0 0 0 205 240 242 59 51 57 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `apisix` `iam` `litellm` `mcp` `oauth2` `oidc` `rbac` `spring-boot` `vue3`
- **主页**：<https://github.com/huizhi-ai>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟡 在降温 · 64.7 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11 and Windows 10, on x64 and ARM64: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1917 | +643 | +1257 | 176 | 12 | Rust | MIT | 12-07（14 天前） | 今天 |

- **近 14 天每天新增**：`▁█▅▄▇▅▇▄▄▃▃▃▄·` 14 299 155 142 240 157 250 126 118 86 73 92 148 0
- **势头**：只有前 7 天的 51%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`arm64` `customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-10` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟡 在降温 · 63.7 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2467 | +585 | +1567 | 230 | 14 | Rust | MIT | 12-08（13 天前） | 今天 |

- **近 14 天每天新增**：`▇▄▅▄▄█▇▅▃▃▂▃▃·` 281 164 209 133 169 339 272 173 104 73 52 89 94 0
- **势头**：只有前 7 天的 37%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 62.3 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1373 | +508 | +865 | 150 | 3 | Python | — | 12-13（9 天前） | 3 天前 |

- **近 14 天每天新增**：`···▁█▇▄▃▃▃▂▂▂·` 0 0 0 16 377 311 161 122 124 102 49 62 49 0
- **势头**：只有前 7 天的 59%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [Bndrwe/bob](https://github.com/Bndrwe/bob) — 一天进了一半以上的 star，但 HN 上没火过
- [stencil-hq/tern](https://github.com/stencil-hq/tern) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — 一天进了一半以上的 star，但 HN 上没火过
- [adhikary97/RingScope](https://github.com/adhikary97/RingScope) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 510 | 158 | [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) | [HN](https://news.ycombinator.com/item?id=50927560) |
| 480 | 211 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 424 | 121 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 231 | 73 | [Show HN: Tiny Camera with Lidar and SLAM for drones and robots](https://mightycamera.com/pro) | [HN](https://news.ycombinator.com/item?id=50939404) |
| 204 | 60 | [Show HN: AMDA – Run CUDA Binaries on AMD GPUs Without ROCm (10 MB, Pure Rust)](https://github.com/cleett/amda) | [HN](https://news.ycombinator.com/item?id=50906026) |
| 181 | 48 | [Show HN: Supergif – Rethinking GIF compression 38 years later](https://github.com/jordanful/supergif) | [HN](https://news.ycombinator.com/item?id=50950997) |
| 156 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 155 | 15 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 131 | 63 | [Show HN: Dedalus Machines – Putting the E back in EC2](https://news.ycombinator.com/item?id=50905886) | [HN](https://news.ycombinator.com/item?id=50905886) |
| 128 | 42 | [Show HN: Undertone – Offline encrypted messaging using near-ultrasonic sound](https://sparkyniner.github.io/undertone/) | [HN](https://news.ycombinator.com/item?id=50914988) |
| 105 | 22 | [Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://mesmer.tools/free-tools/tts-generator) | [HN](https://news.ycombinator.com/item?id=51000025) |
| 105 | 6 | [Show HN: I made a Gmail extension that finds out the person behind an email](https://chromewebstore.google.com/detail/mailaccess-who-sent-this/jpjfljhokpccffgajgnmlakkcgmllcmd) | [HN](https://news.ycombinator.com/item?id=50919111) |
| 100 | 18 | [Show HN: A relief map you can pour water on](https://tactile.earth/cloudburst/) | [HN](https://news.ycombinator.com/item?id=50924255) |
| 85 | 16 | [Show HN: My DeepSeek Harness Plugins: Kanban, Handoff, Sidecar, YAML Workflows](https://lukstei.com/dsh-plugins/) | [HN](https://news.ycombinator.com/item?id=50943885) |
| 84 | 59 | [Show HN: Which way should your coffee lid hole point?](https://suvakov.github.io/vibes/CoffeeCupNavigation/index.html) | [HN](https://news.ycombinator.com/item?id=50952125) |
| 82 | 32 | [Show HN: Kitten Red – compression ratios close to zlib -9, LZ4-like decode speed](https://github.com/FedNazar/KittenRed) | [HN](https://news.ycombinator.com/item?id=50944081) |
| 71 | 11 | [Show HN: Free EU stock prices API thanks to EU reg. MiFID II](https://sparcero.com/apis/eu-uk-exchanges/) | [HN](https://news.ycombinator.com/item?id=50987780) |
| 69 | 38 | [Show HN: Whiteboard (YC W26) – code review for the 10k-line PR](https://whiteboard.build/) | [HN](https://news.ycombinator.com/item?id=50941287) |
| 64 | 18 | [Show HN: 99% compatible MIT-licensed cleanroom implementation of Apple IIe ROM](https://openii.gs/) | [HN](https://news.ycombinator.com/item?id=50936289) |
| 59 | 43 | [Show HN: Assert – A new way to review software](https://news.ycombinator.com/item?id=50957838) | [HN](https://news.ycombinator.com/item?id=50957838) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 9 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 6520★ |
| 84 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 31862★ |
| 117 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 14043★ |
| 285 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1240★ |
| 7 | [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558) | ActionMeshV2 animates a 3D asset by separating its identity from pose and generating compact pose sequences with a video-conditioned motion… | 💡 [facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2) 105★ |
| 18 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 650★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 2405★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3810★ |
| 67 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50477★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126969★ |
| 11 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 5933★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 27 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 8108★ |
| 17 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1444★ |
| 39 | [The Other Half of the Memory Wall: Serving 35B MoEs from SSD with Trained Routing Prediction](https://huggingface.co/papers/2609.18063) | Edge0 enables efficient mixture-of-experts inference on consumer hardware by predicting expert routing ahead of time and using recovery adap… | [Edge0-AI/edge0](https://github.com/Edge0-AI/edge0) 11422★ |
| 39 | [AuraWorld: An Agent Harness for Self-Evolving Code to World](https://huggingface.co/papers/2612.26709) | In code-driven world models, coding agents author a world as an executable program whose coarse proxy videos guide a video diffusion model t… | 💡 [NoizAI/AuraWorld](https://github.com/NoizAI/AuraWorld) 346★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 96044★ |
| 1 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1870★ |
| 13 | [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://huggingface.co/papers/2612.20556) | Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. | 💡 [vharness/veriDSH](https://github.com/vharness/veriDSH) 174★ |
| 25 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9586★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

_这次没有（新上榜 0 个）。_

## 七、Lobsters 热门

偏硬核的技术话题。

_这次没拿到（解析失败：Failed to read JSON: invalid type: null, expected a string at line 1 column…），不代表没有。_

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 73 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 141 | 87 | 61% | 3 天 |
| 🔴 先核对 | 79 | 48 | 60% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 10 | 6 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 48 | 23 | 47% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | 2026-12-08 | 🔴 先核对 | 873 | 1684 | 0 | 没起来 |
| [MiniMax-AI/MFlashKV](https://github.com/MiniMax-AI/MFlashKV) | 2026-12-08 | 🚀 爆发 | 2077 | 3403 | 36 | 没起来 |
| [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | 2026-12-08 | 🔴 先核对 | 428 | 2783 | 0 | ✅ 起来了 |
| [bigedpauprof1983/commonvault](https://github.com/bigedpauprof1983/commonvault) | 2026-12-08 | 🚀 爆发 | 508 | 681 | 0 | 没起来 |
| [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | 2026-12-08 | 🔴 先核对 | 1088 | 2236 | 0 | ✅ 起来了 |
| [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | 2026-12-08 | 🔴 先核对 | 659 | 0 | 0 | 仓库没了 |
| [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | 2026-12-08 | 🟢 窗口内 | 822 | 1877 | 2 | ✅ 起来了 |
| [onuncapca1973/patchmind-free-api-for-blender](https://github.com/onuncapca1973/patchmind-free-api-for-blender) | 2026-12-08 | 🚀 爆发 | 514 | 718 | 0 | 没起来 |
| [peroroti1973/biomewright](https://github.com/peroroti1973/biomewright) | 2026-12-08 | 🚀 爆发 | 514 | 0 | 0 | 仓库没了 |
| [sai2fast/zword](https://github.com/sai2fast/zword) | 2026-12-08 | 🔴 先核对 | 751 | 4887 | 0 | ✅ 起来了 |
| [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) | 2026-12-08 | 🚀 爆发 | 563 | 2435 | 2 | ✅ 起来了 |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 2026-12-08 | 🚀 爆发 | 13330 | 35455 | 4 | ✅ 起来了 |
| [zhojyu/nedo](https://github.com/zhojyu/nedo) | 2026-12-08 | 🚀 爆发 | 1255 | 2541 | 0 | ✅ 起来了 |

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
