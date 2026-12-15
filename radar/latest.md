# early-radar 选题雷达 · 2026-12-15

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 105 个，细查前 20 个 · 比上次 = 和 2026-12-14 那次比 · 生成于 2026-12-15 19:16 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 3 个 · Show HN ✅ 19 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 8 个 · 🟡 在降温 7 个 · 🔵 已被发现 0 个 · 💤 不活跃 0 个 · 🔴 先核对 5 个
- **今天新出现 5 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) 平均每天 +4992，见 [爆发](#爆发)
- **复盘**：🚀 爆发 77/124 · 🔴 先核对 41/64 · 🟡 在降温 0/7 · 🔵 已被发现 5/8 · 💤 不活跃 0/1 · 🟢 窗口内 19/41（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) — Spends your leftover AI tokens while you sleep, turning the…（近 7 天 +1470，比前 7 天快 4.7 倍，在加速）
  - [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) — Fast native Windows 10/11 command runner, smart web distille…（近 7 天 +1332，比前 7 天快 1.4 倍，在加速）
  - [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) — A Dynamic Island and a glass dock (taskbar replacement) for…（近 7 天 +1129，比前 7 天快 66.4 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 24722），代表：[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) — 410 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 🆕 [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 4992 | 4992 | — | 1 | [6](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| [LewisOrton/tailremote](https://github.com/LewisOrton/tailremote) | 6817 | 512 | +3059 | 13.3 | — | tailremote · lewisorton tailremote · lewis tailremote | The fastest remote desktop. 0.5 MB native host (macOS · Wind… |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 28036 | 2149 | +2685 | 13 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 13853 | 2211 | +1335 | 6.3 | [528](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 11203 | 1256 | +2074 | 8.9 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 6961 | 1360 | +430 | 5.1 | [5](https://news.ycombinator.com/item?id=50874821) | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| 🆕 [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) | 1639 | 176 | +1115 | 9.3 | — | explainer video · doorlessai explainer video · doorless explainer video | Recreate the visual styles of 100+ viral YouTube 3D & animat… |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 7715 | 805 | +460 | 9.6 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| 🆕 [saadkamal/opensky](https://github.com/saadkamal/opensky) | 704 | 704 | — | 1 | [2](https://news.ycombinator.com/item?id=50902613) | opensky · saadkamal opensky · saad opensky | An experimental open-source alternative to OpenAI Skydive fo… |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 3974 | 675 | +108 | 5.9 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4622 | 629 | +73 | 7.3 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 2650 | 573 | +386 | 4.6 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 2932 | 568 | +132 | 5.2 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7527 | 560 | +126 | 13.4 | [154](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run Mac apps on Windows in their own windows, with Xcode, iO… |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 3426 | 545 | +208 | 6.3 | [1](https://news.ycombinator.com/item?id=50849374) | langcore live2d studio · misakago langcore live2d studio · yang langcore live2d studio | LangCore Live2D Studio · 语核酱公益站 · 开源 WebGL2 动画与本地面捕工作台 |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 87.5 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 1786 | +377 | +1470 | +316 | `······█▇▄▅▄▄█▅` | 7 | — | — |
| 2 | 86.3 | 🟢 窗口内 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2310 | +133 | +1332 | +978 | `····▁▃▇█▃▂▂▂▂▂` | 9 | — | — |
| 3 | 84.4 | 🟢 窗口内 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) | Rust | 1146 | +229 | +1129 | +17 | `·····▁▁▁█▅▄▇▅▄` | 8 | — | — |
| 4 | 84.2 | 🟢 窗口内 | [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) | Python | 1111 | +84 | +1111 | +0 | `·········▇█▂▂▁` | 3 | — | — |
| 5 | 80.5 | 🆕 🟢 窗口内 | [future-agi/omega](https://github.com/future-agi/omega) | TypeScript | 815 | — | +816 | +0 | `·······▁▁▁▁▃▇█` | 5 | — | — |
| 6 | 80.3 | 🆕 🟢 窗口内 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 806 | +285 | +806 | +0 | `··········▁█▇▃` | 2 | — | — |
| 7 | 79.6 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 1342 | +145 | +762 | +580 | `····▃▅█▅▅▃▂▄▅▂` | 11 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 8 | 77.5 | 🆕 🟢 窗口内 | [xsser/agx](https://github.com/xsser/agx) | Python | 635 | +168 | +635 | +0 | `··········▇█▆▃` | 3 | — | — |
| 9 | 63.2 | 🟡 在降温 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1535 | +44 | +555 | +980 | `·▁▂▄▇█▅▃▅▃▃▃▂▁` | 12 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 10 | 62.8 | 🟡 在降温 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1787 | +73 | +533 | +1254 | `··▁·█▆▄▃▂▂▁▂▂▁` | 11 | — | — |
| 11 | 62.3 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2189 | +64 | +507 | +1265 | `▂▃█▅▄▂▂▃▃▂▂▂▂▁` | 17 | — | — |
| 12 | 61.2 | 🟡 在降温 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1513 | +63 | +456 | +1057 | `·▂▂▁▄█▄▃▂▃▂▂▂▁` | 11 | — | — |
| 13 | 56.8 | 🟡 在降温 | [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | TypeScript | 804 | +8 | +292 | +512 | `·····▃█▄▂▂▂▂▁▁` | 7 | — | — |
| 14 | 55.6 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2912 | +41 | +259 | +566 | `▂▄▂▄▅█▃▃▂▂▂▃▃▂` | 23 | — | — |
| 15 | 52.3 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2466 | +23 | +186 | +575 | `▆▄█▅▄▇▅▄▃▃▂▂▂▁` | 19 | — | — |
| 16 | 42.3 | 🔴 先核对 | [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) | Python | 1168 | +144 | +1161 | +7 | `······▁▁▁▁▁█▃▁` | 7 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.1 | 🔴 先核对 | [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) | Python | 799 | +51 | +799 | +0 | `·········▂█▃▂▁` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 34.2 | 🆕 🔴 先核对 | [icodehq/icode-dive](https://github.com/icodehq/icode-dive) | Go | 299 | — | +299 | +0 | `·············█` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 30.9 | 🔴 先核对 | [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) | Python | 1296 | +468 | +481 | +815 | `·▁█▁▁▂▁▁▁▁▁·▁▅` | 12 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 19.9 | 🆕 🔴 先核对 | [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) | Python | 759 | +145 | +759 | +0 | `··········▁█▃▂` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1% |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 647 | 30 | 33759 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[ThreatDefence/agentic-attack-detections](https://github.com/ThreatDefence/agentic-attack-detections)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 319 | 30 | 39273 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| `mcp` | 277 | 30 | 29580 | [sol1560/Captae](https://github.com/sol1560/Captae)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `local-first` | 95 | 30 | 9285 | [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[codeWithNitish01/OpenUltron](https://github.com/codeWithNitish01/OpenUltron) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 24722 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `ai-agents` | 25 | 21378 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `codex` | 25 | 21251 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `windows` | 21 | 20276 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor)、[zortos293/XSEmu](https://github.com/zortos293/XSEmu) |
| `agent-skills` | 15 | 13650 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[PopostAI/popost](https://github.com/PopostAI/popost) |
| `desktop-app` | 13 | 11187 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) |
| `macos` | 12 | 8759 | [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[VRonGitHub/RustCord](https://github.com/VRonGitHub/RustCord) |
| `open-source` | 12 | 8164 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat) |
| `llm` | 11 | 8592 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `tauri` | 10 | 6744 | [sol1560/Captae](https://github.com/sol1560/Captae)、[dazacode/vilauncher](https://github.com/dazacode/vilauncher)、[tshadofr/Leila](https://github.com/tshadofr/Leila) |
| `cursor` | 9 | 9075 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) |
| `mcp-server` | 9 | 6590 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[chanke17/KuroCat](https://github.com/chanke17/KuroCat)、[lumtekvn/lumreels](https://github.com/lumtekvn/lumreels) |

**语言分布**：Rust 37 · TypeScript 21 · Python 17 · JavaScript 10 · Go 5 · HTML 5 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 87.5 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1786 | +1470 | +316 | 181 | 112 | Rust | MIT | 12-08（7 天前） | 今天 |

- **近 14 天每天新增**：`······█▇▄▅▄▄█▅` 0 0 0 0 0 0 316 281 165 210 133 169 339 173
- **势头**：比前 7 天快 4.7 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟢 窗口内 · 86.3 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2310 | +1332 | +978 | 152 | 34 | Rust | MIT | 12-06（9 天前） | 1 天前 |

- **近 14 天每天新增**：`····▁▃▇█▃▂▂▂▂▂` 0 0 0 0 33 251 694 763 178 84 73 85 59 90
- **势头**：比前 7 天快 1.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch) · 🟢 窗口内 · 84.4 分

> A Dynamic Island and a glass dock (taskbar replacement) for Windows 11: music, calendar, file shelf, clipboard and more. One small file, written in Rust.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1146 | +1129 | +17 | 102 | 11 | Rust | MIT | 12-07（8 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▁▁█▅▄▇▅▄` 0 0 0 0 0 1 16 14 299 155 144 243 159 115
- **势头**：比前 7 天快 66.4 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`customization` `desktop-app` `direct2d` `dock` `dynamic-island` `notch` `notch-app` `open-source` `productivity` `ricing` `rust` `taskbar` `taskbar-replacement` `windows` `windows-11` `windows-customization`
- **主页**：<https://apps.microsoft.com/detail/9P2959VB9726>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [51bodila/awesome-chatgpt-trading](https://github.com/51bodila/awesome-chatgpt-trading) · 🟢 窗口内 · 84.2 分

> Two paths in one repo: learn quant trading from zero, or trade now with a team of AI trading agents (Vibe-Trading, TradingAgents, OpenAI Agents SDK) and GPT-6.3 Astra as the brain. Backtests, a bull vs bear committee, paper and live trading on Alpaca. Works with ChatGPT and Codex.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1111 | +1111 | +0 | 134 | 3 | Python | — | 12-11（3 天前） | 今天 |

- **近 14 天每天新增**：`·········▇█▂▂▁` 0 0 0 0 0 0 0 0 0 428 492 89 76 26
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-trading` `algorithmic-trading` `alpaca` `backtesting` `chatgpt` `codex` `learn-trading` `llm` `multi-agent` `openai` `paper-trading` `python` `quant-trading` `quantitative-finance` `trading-agents` `trading-bot`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. 🆕 [future-agi/omega](https://github.com/future-agi/omega) · 🟢 窗口内 · 80.5 分

> Next-generation open-source framework for long-running, self-improving autonomous AI agents and agent teams (Apache-2.0)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 815 | +816 | +0 | 31 | 106 | TypeScript | Apache-2.0 | 12-10（5 天前） | 今天 |

- **近 14 天每天新增**：`·······▁▁▁▁▃▇█` 0 0 0 0 0 0 0 12 20 14 22 89 298 361
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-framework` `ai-agents` `autonomous-agents` `mcp` `multi-agent` `open-source` `python` `typescript`
- **主页**：<https://futureagi.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. 🆕 [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟢 窗口内 · 80.3 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 806 | +806 | +0 | 92 | 3 | Python | — | 12-13（2 天前） | 1 天前 |

- **近 14 天每天新增**：`··········▁█▇▃` 0 0 0 0 0 0 0 0 0 0 16 379 311 100
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 79.6 分

> Rewrite any repo into a nano one. https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1342 | +762 | +580 | 81 | 23 | Python | Apache-2.0 | 12-04（11 天前） | 1 天前 |

- **近 14 天每天新增**：`····▃▅█▅▅▃▂▄▅▂` 0 0 0 0 82 193 305 157 175 66 45 116 164 39
- **势头**：比前 7 天快 1.3 倍，在加速
- **HN**：发过 1 次，最高 4 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. 🆕 [xsser/agx](https://github.com/xsser/agx) · 🟢 窗口内 · 77.5 分

> 2x your Antigravity & Gemini quota — Bridge Gemini Web Agent (4 Carbon Deep Think) into Antigravity Subagents, Tailscale HTTPS MCP, Vertex AI SDK & Terminal TUI.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 635 | +635 | +0 | 74 | 2 | Python | MIT | 12-12（3 天前） | 今天 |

- **近 14 天每天新增**：`··········▇█▆▃` 0 0 0 0 0 0 0 0 0 0 192 225 145 73
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`antigravity` `cli` `gemini` `mcp-server` `subagents` `tailscale` `tui` `vertex-ai`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟡 在降温 · 63.2 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1535 | +555 | +980 | 81 | 82 | Rust | — | 12-03（12 天前） | 今天 |

- **近 14 天每天新增**：`·▁▂▄▇█▅▃▅▃▃▃▂▁` 0 7 27 159 281 321 185 107 161 74 77 77 48 11
- **势头**：只有前 7 天的 57%，在减速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟡 在降温 · 62.8 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1787 | +533 | +1254 | 185 | 10 | Python | — | 12-04（11 天前） | 今天 |

- **近 14 天每天新增**：`··▁·█▆▄▃▂▂▁▂▂▁` 0 0 1 0 594 420 239 169 103 52 42 67 70 30
- **势头**：只有前 7 天的 43%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [mikutyan4/P-Accept](https://github.com/mikutyan4/P-Accept) — 一天进了一半以上的 star，但 HN 上没火过
- [hejingzhouai/geminidock](https://github.com/hejingzhouai/geminidock) — 一天进了一半以上的 star，但 HN 上没火过
- [icodehq/icode-dive](https://github.com/icodehq/icode-dive) — 一天进了一半以上的 star，但 HN 上没火过
- [sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win) — 一天进了一半以上的 star，但 HN 上没火过
- [O2eg/prompt-and-agent-engineering](https://github.com/O2eg/prompt-and-agent-engineering) — 一天进了一半以上的 star，但 HN 上没火过；fork 不到 star 的 1%

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 410 | 111 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) | [HN](https://news.ycombinator.com/item?id=50838363) |
| 235 | 144 | [Show HN: Building a peer to peer "internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |
| 217 | 27 | [Show HN: Grad – open-source post-training stack for developers](https://github.com/gradiated/grad) | [HN](https://news.ycombinator.com/item?id=50893397) |
| 216 | 143 | [Show HN: No Slop UI](https://no-slop-ui.dev/) | [HN](https://news.ycombinator.com/item?id=50865101) |
| 182 | 110 | [Show HN: A logic puzzle game where you guide lasers with mirrors and portals](https://lasergrid.app/?from=rd-hn2) | [HN](https://news.ycombinator.com/item?id=50854572) |
| 137 | 51 | [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) | [HN](https://news.ycombinator.com/item?id=50868134) |
| 115 | 57 | [Show HN: Turning an old iPad into an always-on wall dashboard](https://hzqtc.github.io/2026/11/turn-an-old-ipad-into-a-wall-dashboard-with-glance.html) | [HN](https://news.ycombinator.com/item?id=50863119) |
| 108 | 54 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 103 | 41 | [Show HN: Egron, an open-source macOS firewall in the spirit of Little Snitch](https://github.com/Azzurriii/egron) | [HN](https://news.ycombinator.com/item?id=50865651) |
| 102 | 42 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 82 | 50 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 71 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 65 | 9 | [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/) | [HN](https://news.ycombinator.com/item?id=50839235) |
| 63 | 76 | [Show HN: Pomar – Small, fast compiling, system programming language](https://bbodi.github.io/pomarlang/) | [HN](https://news.ycombinator.com/item?id=50891170) |
| 60 | 19 | [Show HN: Muscle.fyi – a 3D atlas of muscles and the exercises that work them](https://muscle.fyi/) | [HN](https://news.ycombinator.com/item?id=50837739) |
| 59 | 38 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |
| 53 | 8 | [Show HN: Lightweight glTF Exports of Microsoft's Rocketbox Avatars for Three.js](https://github.com/ch-bas/rocketbox-threejs) | [HN](https://news.ycombinator.com/item?id=50868786) |
| 52 | 1 | [Show HN: TabRetake – Re-record app demos from JSON using Playwright and FFmpeg](https://github.com/gnawbit/tabretake) | [HN](https://news.ycombinator.com/item?id=50890206) |
| 51 | 9 | [Show HN: Polyhedron nets, rearrange and fold in SVG+JS](https://erdos.dev/polyhedra/#cuboctahedron) | [HN](https://news.ycombinator.com/item?id=50888309) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 120 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 12106★ |
| 88 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3285★ |
| 0 | [OTel: Building Domain-Specialized Telecom LLM Foundations for Intelligent Networks](https://huggingface.co/papers/2608.15436) | Open Telco provides open datasets and trained models for telecom AI tasks, improving retrieval, reranking, and language model performance. | [farbodtavakkoli/OTel](https://github.com/farbodtavakkoli/OTel) 1511★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 28928★ |
| 198 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1721★ |
| 29 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 1324★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 49292★ |
| 24 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 9237★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126401★ |
| 83 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 15 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2208★ |
| 20 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94485★ |
| 23 | [Internal Safety Collapse in Frontier Large Language Models](https://huggingface.co/papers/2603.23509) | Frontier large language models exhibit Internal Safety Collapse, where they generate harmful content under specific task conditions, reveali… | [wuyoscar/ISC-Bench](https://github.com/wuyoscar/ISC-Bench) 2628★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95598★ |
| 33 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct enables streaming, high-quality, interactive virtual try-on by combining multi-task training with event-guided streaming reinforceme… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 468★ |
| 44 | [Code as Pixels: Language Model Programs for Better Image Diffusion](https://huggingface.co/papers/2612.17346) | A training-free framework uses language model programs to edit pixels at an intermediate diffusion step, enabling precise text-to-image gene… | 💡 [Hongyang-Du/code_as_pixels](https://github.com/Hongyang-Du/code_as_pixels) 300★ |
| 114 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 33624★ |
| 60 | [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](https://huggingface.co/papers/2612.01618) | WeGen2 is a unified foundation model for multimodal creation that combines an asymmetrical Mixture-of-Transformer with progressive heterogen… | 💡 [WeChatCV/WeGen2](https://github.com/WeChatCV/WeGen2) 530★ |
| 48 | [A decoder-only foundation model for time-series forecasting](https://huggingface.co/papers/2310.10688) | A large language model adapted for time-series forecasting achieves near-optimal zero-shot performance on diverse datasets across different… | [google-research/timesfm](https://github.com/google-research/timesfm) 36384★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 72008★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 28 | [deepseek v4.1 flash 1214](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | image-text-to-text | 555 | 2 |
| 37 | [realtime1 mini thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | audio-text-to-text | 165 | 1 |
| 38 | [deepseek v4.1 flash 1214 gsq rco](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | text-generation | 279 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 51 | 14 | [MNT Research: AI Policy](https://mntre.com/media/reform_md/2026-12-12-mnt-ai-policy.html) | `practices` | [讨论](https://lobste.rs/s/jtfdpl/mnt_research_ai_policy) |
| 93 | 26 | [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) | `go` | [讨论](https://lobste.rs/s/3dxee8/go_contributions_llm_era) |
| 75 | 24 | [The Apparent End Of The Road For Oracle VirtualBox](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End) | `virtualization` | [讨论](https://lobste.rs/s/wmzyo6/apparent_end_road_for_oracle_virtualbox) |
| 128 | 32 | [No home](https://ethanmarcotte.com/wrote/no-home/) | `privacy` | [讨论](https://lobste.rs/s/ov9kqg/no_home) |
| 21 | 2 | [I Already Had OpenSSH](https://it-notes.dragas.net/2026/12/14/i-already-had-openssh/) | `devops` | [讨论](https://lobste.rs/s/ag8brs/i_already_had_openssh) |
| 11 | 0 | [building a query system](https://bal-e.org/speed/krabby/2026/building-a-query-system/) | `compilers` `rust` | [讨论](https://lobste.rs/s/yoxodf/building_query_system) |
| 43 | 2 | [Haiku Activity & Contract Report, November 2026](https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026/) | `osdev` | [讨论](https://lobste.rs/s/5ma13f/haiku_activity_contract_report_november) |
| 14 | 0 | [FreeBSD 15.2](https://www.freebsd.org/releases/15.2R/relnotes/) | `freebsd` `release` | [讨论](https://lobste.rs/s/1djqez/freebsd_15_2) |
| 2 | 2 | [NeonTerm - A new terminal emulator for DOS, with support for Unicode](https://luke8086.dev/neonterm/) | `retrocomputing` `unix` | [讨论](https://lobste.rs/s/palqwk/neonterm_new_terminal_emulator_for_dos) |
| 85 | 28 | [Let's Code Like It's 1995](https://www.htmhell.dev/adventcalendar/2026/11/) | `web` | [讨论](https://lobste.rs/s/emrmni/let_s_code_like_it_s_1995) |
| 14 | 3 | [Has TV firmware been optimised to illegitimately pass reviewer tests?](https://www.youtube.com/watch?v=1Lka-hNXP74) | `reversing` `video` | [讨论](https://lobste.rs/s/wagqkp/has_tv_firmware_been_optimised) |
| 50 | 3 | [RFD 801 Technical Review at Oxide](https://rfd.shared.oxide.computer/rfd/0801) | `practices` | [讨论](https://lobste.rs/s/eyhqyo/rfd_801_technical_review_at_oxide) |
| 25 | 4 | [apfmt: A Pretty Expressive Rust formatter](https://spirali.github.io/blog/apfmt/) | `rust` | [讨论](https://lobste.rs/s/cj2gt3/apfmt_pretty_expressive_rust_formatter) |
| 8 | 1 | [PSA: Upcoming changes to default text format in Qt](https://www.qt.io/blog/psa-upcoming-changes-to-default-text-format-in-qt) | `design` `graphics` `security` | [讨论](https://lobste.rs/s/esouei/psa_upcoming_changes_default_text_format) |
| 8 | 0 | [Fast Software Rendered 3D Graphics in an Interpreted Language](https://pointersgonewild.com/2026-12-15-fast-software-rendered-3d-graphics-in-an-interpreted-language/) | `games` `performance` | [讨论](https://lobste.rs/s/byaiiw/fast_software_rendered_3d_graphics) |
| 17 | 0 | [I Spent the Weekend Cloning IRC to the Gemini Protocol](https://wgx.gemlogger.com/spent-weekend-cloning-irc-to-gemini-protocol) | `retrocomputing` | [讨论](https://lobste.rs/s/o0mw1w/i_spent_weekend_cloning_irc_gemini) |
| 5 | 3 | [Better Software Conference 2026](https://bettersoftwareconference.com) | `event` `programming` | [讨论](https://lobste.rs/s/0cbxbg/better_software_conference_2026) |
| 4 | 0 | [T+973 by p01](http://www.p01.org/T%2B973/) | `graphics` `javascript` `web` | [讨论](https://lobste.rs/s/dm2el7/t_973_by_p01) |
| 37 | 11 | [Cube-root attacks](https://projectbullrun.org/statements/20261214-cuberoot.html) | `cryptography` | [讨论](https://lobste.rs/s/ur8sep/cube_root_attacks) |
| 26 | 5 | [Canvas: A New Foundation for Graphics in Emacs (EmacsConf 2026)](https://emacsconf.org/2026/talks/canvas/) | `emacs` `graphics` | [讨论](https://lobste.rs/s/fbk8hn/canvas_new_foundation_for_graphics_emacs) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 92 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 124 | 77 | 62% | 0 天 |
| 🔴 先核对 | 64 | 41 | 64% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 8 | 5 | 62% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 41 | 19 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [DeadInternetStudios/100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | 2026-12-01 | 🚀 爆发 | 3129 | 7298 | 0 | ✅ 起来了 |
| [Kite725/doom-engine-windows](https://github.com/Kite725/doom-engine-windows) | 2026-12-01 | 🚀 爆发 | 1295 | 0 | 0 | 仓库没了 |
| [Koimsurai/Arke](https://github.com/Koimsurai/Arke) | 2026-12-01 | 🟢 窗口内 | 2702 | 14979 | 2 | ✅ 起来了 |
| [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) | 2026-12-01 | 🚀 爆发 | 1371 | 4472 | 0 | ✅ 起来了 |
| [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 2026-12-01 | 🚀 爆发 | 3018 | 8793 | 957 | ✅ 起来了 |
| [Wangdev0/ebti](https://github.com/Wangdev0/ebti) | 2026-12-01 | 🚀 爆发 | 1137 | 1149 | 0 | 没起来 |
| [flux-3073/lua-code-formatter-windows](https://github.com/flux-3073/lua-code-formatter-windows) | 2026-12-01 | 🔴 先核对 | 1252 | 0 | 0 | 仓库没了 |
| [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) | 2026-12-01 | 🚀 爆发 | 2412 | 3304 | 0 | 没起来 |
| [rust504/pc-game-save-backup-manager](https://github.com/rust504/pc-game-save-backup-manager) | 2026-12-01 | 🔴 先核对 | 1243 | 0 | 0 | 仓库没了 |
| [stonemillkeystone33/nsp-box-emulator-x64](https://github.com/stonemillkeystone33/nsp-box-emulator-x64) | 2026-12-01 | 🚀 爆发 | 681 | 0 | 0 | 仓库没了 |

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
