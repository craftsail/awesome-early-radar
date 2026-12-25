# early-radar 选题雷达 · 2026-12-25

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 95 个，细查前 20 个 · 比上次 = 和 2026-12-24 那次比 · 生成于 2026-12-25 05:33 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 1 个 · Show HN ✅ 27 条 · HF 论文 ✅ 20 篇 · Lobsters ❌ 解析失败：Failed to read JSON: invalid type: null, expected a str… · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：Lobsters、复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 4 个 · 🟡 在降温 6 个 · 🔵 已被发现 2 个 · 💤 不活跃 0 个 · 🔴 先核对 8 个
- **今天新出现 4 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [anthropics/rattle](https://github.com/anthropics/rattle) 平均每天 +4348，见 [爆发](#爆发)
- **复盘**：🚀 爆发 92/151 · 🔴 先核对 50/83 · 🟡 在降温 0/7 · 🔵 已被发现 7/11 · 💤 不活跃 0/1 · 🟢 窗口内 25/50（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) — Film a place on your phone, get it back in Blender at real s…（近 7 天 +1294，比前 7 天快 1.4 倍，在加速）
  - [NVlabs/nanolize](https://github.com/NVlabs/nanolize) — Start nano. Stay nano. https://discord.com/invite/dfVuTAB4GD（近 7 天 +1140，比前 7 天快 2.2 倍，在加速）
  - [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) — Free, open-source app store and package manager for Rust app…（近 7 天 +1112，比前 7 天快 2.5 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 31021），代表：[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[nexu-io/opentv](https://github.com/nexu-io/opentv)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：4 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) — 487 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [anthropics/rattle](https://github.com/anthropics/rattle) | 33037 | 4348 | +479 | 7.6 | [815](https://news.ycombinator.com/item?id=50953345) | rattle · anthropics rattle · anthropic rattle |  |
| [the-shop/mitnc](https://github.com/the-shop/mitnc) | 24262 | 4277 | +632 | 5.7 | [2163](https://news.ycombinator.com/item?id=50966598) | mitnc · the-shop mitnc · the mitnc | MIT + NO CLAUDE License (MITNC-1.0): MIT-style permissive te… |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | 42925 | 4196 | +1037 | 10.2 | [9](https://news.ycombinator.com/item?id=50901733) | freefall · walidboulanouar freefall · boulanouar freefall | The #1 open-source alternative to OpenAI Skydive. Talk, it c… |
| 🆕 [yetone/alma](https://github.com/yetone/alma) | 2317 | 2317 | — | 1 | — | alma · yetone alma | AI agent harness and the GUI client for herdr on macOS, Wind… |
| [anomalyco/blood](https://github.com/anomalyco/blood) | 10030 | 762 | +2155 | 13.2 | [623](https://news.ycombinator.com/item?id=51013015) | blood · anomalyco blood · anomaly blood | A stupidly fast language for building anything. |
| 🆕 [cvhris144/uncensored-ai-photo-video-generators](https://github.com/cvhris144/uncensored-ai-photo-video-generators) | 2154 | 2154 | — | 1 | — | uncensored ai photo video generators · cvhris144 uncensored ai photo video generators | Completely uncensored AI image & video generator for adults… |
| 🆕 [Taichu-AI/ZDTaichu5.1-4B](https://github.com/Taichu-AI/ZDTaichu5.1-4B) | 2523 | 382 | +1727 | 6.6 | — | zdtaichu5 1 4b · taichu-ai zdtaichu5 1 4b | ZDTaichu5.1-4B: A Multimodal Foundation Model for Physical W… |
| [jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem) | 11392 | 1449 | +307 | 7.9 | [727](https://news.ycombinator.com/item?id=50947421) | nomodem · jonathanmuller nomodem | LTE on a $5 ESP32-S3: no modem chip, no SIM card. The Wi-Fi… |
| 🆕 [Cosmo/pectin](https://github.com/Cosmo/pectin) | 1760 | 194 | +1113 | 9.1 | [4](https://news.ycombinator.com/item?id=51035521) | pectin · cosmo pectin · devran pectin | Run macOS directly on Raspberry Pi 5, Compute Module 5 and R… |
| [21ar/open-ui](https://github.com/21ar/open-ui) | 4319 | 1088 | +568 | 4 | [1](https://news.ycombinator.com/item?id=51007226) | open ui · 21ar open ui · ar open ui | A curated collection of real-world UI interactions, motion p… |
| 🆕 [adaptyteam/paywall-expert](https://github.com/adaptyteam/paywall-expert) | 1132 | 961 | — | 1.2 | — | paywall expert · adaptyteam paywall expert · adapty paywall expert | Claude Code skill for paywall and pricing decisions: ship, h… |
| [kesnsandi/Uncensored-AI-Image-Video-Generator](https://github.com/kesnsandi/Uncensored-AI-Image-Video-Generator) | 2373 | 249 | +943 | 9.5 | — | uncensored ai image video generator · kesnsandi uncensored ai image video generator | Uncensored AI image & video generator for adults (18+). Desi… |
| [jasersandi/AI-Girlfriend-Photo-Video-Generator](https://github.com/jasersandi/AI-Girlfriend-Photo-Video-Generator) | 2362 | 247 | +938 | 9.6 | — | ai girlfriend photo video generator · jasersandi ai girlfriend photo video generator | AI girlfriend photo & video generator: create your own AI gi… |
| [ACE-Music/ACE-Music-V1-Flash](https://github.com/ACE-Music/ACE-Music-V1-Flash) | 8031 | 572 | +921 | 14 | [43](https://news.ycombinator.com/item?id=50874344) | ace music v1 flash · ace-music ace music v1 flash · ace ace music v1 flash | ACE Music V1 Flash: text to whole songs on your own computer… |
| 🆕 [farmerjiang/Cyber-Museum-Zihan-Meng](https://github.com/farmerjiang/Cyber-Museum-Zihan-Meng) | 823 | 823 | — | 1 | — | cyber museum zihan meng · farmerjiang cyber museum zihan meng | 赛博博物馆展品——孟子涵 |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 86 | 🟢 窗口内 | [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) | Python | 2222 | +121 | +1294 | +928 | `····▆▅▄▄█▄▃▂▂·` | 8 | [5](https://news.ycombinator.com/item?id=50949600) | — |
| 2 | 84.5 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 2628 | +448 | +1140 | +512 | `▂▃▄▂▂▂▂▂▂▂▅▇█·` | 20 | [5](https://news.ycombinator.com/item?id=50810048) | — |
| 3 | 84.2 | 🟢 窗口内 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) | Rust | 1564 | +162 | +1112 | +452 | `···▁·▇▇█▆▆▄▅▅·` | 10 | [2](https://news.ycombinator.com/item?id=50958797) | — |
| 4 | 83 | 🟢 窗口内 | [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) | Python | 1254 | +264 | +1010 | +244 | `···▁▄▃▃▂▃▆▆█▆·` | 8 | — | — |
| 5 | 68.7 | 🟡 在降温 | [nexu-io/opentv](https://github.com/nexu-io/opentv) | TypeScript | 2481 | +102 | +959 | +1521 | `··▁▁█▆▄▂▃▃▃▂▂·` | 10 | — | — |
| 6 | 63.2 | 🟡 在降温 | [xuliang2024/lowb](https://github.com/xuliang2024/lowb) | TypeScript | 1157 | +65 | +557 | +600 | `····▅▇█▆▄▂▄▃▃·` | 8 | — | — |
| 7 | 62 | 🟡 在降温 | [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) | Python | 1702 | +67 | +490 | +1212 | `▁█▇▄▃▃▃▂▂▂▄▃▂·` | 12 | — | — |
| 8 | 61.5 | 🟡 在降温 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 2695 | +74 | +468 | +1262 | `▄▄█▇▅▃▃▂▃▃▃▃▂·` | 16 | — | — |
| 9 | 55.8 | 🟡 在降温 | [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) | Python | 1170 | +25 | +265 | +905 | `····▅█▄▂▂▂▂▂▁·` | 8 | — | — |
| 10 | 52.8 | 🟡 在降温 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2834 | +22 | +195 | +654 | `▃▄▃█▅▃▃▂▃▂▂▂▂·` | 18 | — | — |
| 11 | 47.5 | 🔴 先核对 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall) | Swift | 2724 | +584 | +2724 | +0 | `·······▁·▂▂█▃·` | 5 | [1](https://news.ycombinator.com/item?id=51027509) | 一天进了一半以上的 star，但 HN 上没火过 |
| 12 | 46.5 | 🆕 🔴 先核对 | [yetone/alma](https://github.com/yetone/alma) | Go | 2314 | — | +2315 | +0 | `············█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 13 | 45 | 🔴 先核对 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) | TypeScript | 1799 | +22 | +1799 | +0 | `·······▁█▃▁▁▁·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 14 | 44.7 | 🔴 先核对 | [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) | Rust | 1756 | +115 | +1728 | +28 | `·▁▁▁▁▁▁▁█▃▃▂▂·` | 11 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 15 | 42.4 | 🆕 🔴 先核对 | [xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop) | TypeScript | 1177 | — | +1177 | +0 | `··········▁▁█·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 42 | 🔴 先核对 | [qybaihe/skyphone](https://github.com/qybaihe/skyphone) | Rust | 1104 | +101 | +1104 | +0 | `········▁█▅▃▂·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 40.4 | 🆕 🔴 先核对 | [Sujalx77/Rustyrar](https://github.com/Sujalx77/Rustyrar) | Rust | 840 | +279 | +840 | +0 | `········▁▁▂█▄·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 39.4 | 🆕 🔵 已被发现 | [erfanzar/inferrax](https://github.com/erfanzar/inferrax) | Rust | 715 | +280 | +715 | +0 | `··········▁█▄·` | 2 | [334](https://news.ycombinator.com/item?id=51022963) | — |
| 19 | 36.6 | 🔴 先核对 | [adhikary97/RingScope](https://github.com/adhikary97/RingScope) | Swift | 445 | +6 | +445 | +0 | `·········█▆▃▁·` | 3 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 32.3 | 🔵 已被发现 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup) | Go | 1442 | +40 | +636 | +806 | `·····▃█▄▂▂▂▂▁·` | 8 | [302](https://news.ycombinator.com/item?id=50947359) | — |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 785 | 30 | 45311 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) |
| `rust` | 363 | 30 | 42292 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui)、[erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) |
| `mcp` | 347 | 30 | 42641 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh)、[sol1560/Captae](https://github.com/sol1560/Captae)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize) |
| `local-first` | 121 | 30 | 16978 | [PycKamil/skyfall](https://github.com/PycKamil/skyfall)、[nexu-io/opentv](https://github.com/nexu-io/opentv)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 31021 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `ai-agents` | 25 | 32717 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `codex` | 25 | 26474 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[nexu-io/opentv](https://github.com/nexu-io/opentv) |
| `mcp-server` | 15 | 16187 | [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) |
| `developer-tools` | 15 | 9967 | [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[chen9965/shift](https://github.com/chen9965/shift)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `windows` | 13 | 18186 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows)、[Minglink/Antigravity-jailbreak](https://github.com/Minglink/Antigravity-jailbreak) |
| `cli` | 12 | 10861 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |
| `llm` | 11 | 16103 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)、[NVlabs/nanolize](https://github.com/NVlabs/nanolize)、[gogoymh/ontology-anything](https://github.com/gogoymh/ontology-anything) |
| `ai-agent` | 11 | 9302 | [web-casa/divemakeup](https://github.com/web-casa/divemakeup)、[sarvarbekabdupattoyev/dictator-win](https://github.com/sarvarbekabdupattoyev/dictator-win)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `typescript` | 11 | 8737 | [chen9965/shift](https://github.com/chen9965/shift)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)、[xuliang2024/lowb](https://github.com/xuliang2024/lowb) |
| `model-context-protocol` | 10 | 10675 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[rustyardorg/rustyard](https://github.com/rustyardorg/rustyard)、[chen9965/shift](https://github.com/chen9965/shift) |
| `desktop-app` | 9 | 11575 | [Rover1218/PixelPerch](https://github.com/Rover1218/PixelPerch)、[aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust)、[daedlock/hyperbox](https://github.com/daedlock/hyperbox) |

**语言分布**：Rust 35 · Python 19 · TypeScript 19 · JavaScript 8 · Go 4 · Java 3 · Swift 3 · HTML 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) · 🟢 窗口内 · 86 分

> Film a place on your phone, get it back in Blender at real size. An agent skill that measures first and labels its guesses.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2222 | +1294 | +928 | 182 | 3 | Python | MIT | 12-16（8 天前） | 今天 |

- **近 14 天每天新增**：`····▆▅▄▄█▄▃▂▂·` 0 0 0 0 359 342 227 234 536 193 135 89 107 0
- **势头**：比前 7 天快 1.4 倍，在加速
- **HN**：发过 2 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50949600)）
- **topics**：`3d-reconstruction` `agent-skills` `blender` `camera-tracking` `claude-code` `python`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [NVlabs/nanolize](https://github.com/NVlabs/nanolize) · 🟢 窗口内 · 84.5 分

> Start nano. Stay nano. https://discord.com/invite/dfVuTAB4GD

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2628 | +1140 | +512 | 186 | 14 | Python | Apache-2.0 | 12-04（20 天前） | 今天 |

- **近 14 天每天新增**：`▂▃▄▂▂▂▂▂▂▂▅▇█·` 45 115 163 64 54 35 36 37 33 70 240 347 413 0
- **势头**：比前 7 天快 2.2 倍，在加速
- **HN**：发过 1 次，最高 5 分（[讨论](https://news.ycombinator.com/item?id=50810048)）
- **topics**：`ai-agents` `claude-code` `codex` `coding-agents` `llm` `mcp` `token-efficiency`
- **主页**：<https://nvlabs.github.io/nanolize/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [rustyardorg/rustyard](https://github.com/rustyardorg/rustyard) · 🟢 窗口内 · 84.2 分

> Free, open-source app store and package manager for Rust apps. Includes an MCP server for AI agents, a REST API and an open registry.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1564 | +1112 | +452 | 145 | 35 | Rust | MIT | 12-14（10 天前） | 今天 |

- **近 14 天每天新增**：`···▁·▇▇█▆▆▄▅▅·` 0 0 0 1 0 226 225 272 198 189 132 167 154 0
- **势头**：比前 7 天快 2.5 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50958797)）
- **topics**：`ai-agents` `app-store` `cli` `cross-platform` `desktop-app` `developer-tools` `iced` `linux` `macos` `mcp` `mcp-server` `model-context-protocol` `openapi` `package-manager` `registry` `rest-api` `rust` `rust-alternatives` `rust-apps` `windows`
- **主页**：<https://rustyard.store/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) · 🟢 窗口内 · 83 分

> ✨✨MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1254 | +1010 | +244 | 164 | 62 | Python | Apache-2.0 | 12-16（8 天前） | 今天 |

- **近 14 天每天新增**：`···▁▄▃▃▂▃▆▆█▆·` 0 0 0 1 102 65 76 33 89 208 189 283 208 0
- **势头**：比前 7 天快 4.1 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://miniskydive.github.io>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [nexu-io/opentv](https://github.com/nexu-io/opentv) · 🟡 在降温 · 68.7 分

> 🎬 Open-source Higgsfield & LibTV alternative — 200+ viral short drama & motion comic templates with 1-click remixable workflows. 🤖 Built for 20+ coding agents (Claude Code, Codex, DeepSeek) with $0 local & 1/10-cost models. 🌍 Ship 1M-view & $100K dramas on ReelShort, DramaBox, ShortMax, PineDrama, 红果 & TikTok.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2481 | +959 | +1521 | 492 | 22 | TypeScript | Apache-2.0 | 12-14（10 天前） | 今天 |

- **近 14 天每天新增**：`··▁▁█▆▄▂▃▃▃▂▂·` 0 0 4 3 693 534 287 136 215 198 192 131 87 0
- **势头**：只有前 7 天的 63%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `ai-agents` `ai-video` `claude-code` `codex` `deepseek` `deepseek-harness` `dramabox` `dsh` `dsh-plugin` `ffmpeg` `higgsfield-alternative` `libtv-alternative` `local-first` `mcp` `minimax` `motion-comic` `reelshort` `short-drama` `video-generation`
- **主页**：<https://open-design.ai/studio/short-drama>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 6. [xuliang2024/lowb](https://github.com/xuliang2024/lowb) · 🟡 在降温 · 63.2 分

> AI 订阅卡网比价、自助小店行情与 API 中转站监控雷达（lowb.cc）：聚合 1,400+ 卡网/发卡站 39,500+ 商品报价，对比 ChatGPT Plus/Pro、Claude、Gemini、Grok、Cursor 有货最低价、90 天价格历史与 170+ API 中转站可用率，内置 AI Agent 采购 CLI。AI subscription & API relay price comparison tracker.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1157 | +557 | +600 | 132 | 3 | TypeScript | — | 12-16（8 天前） | 今天 |

- **近 14 天每天新增**：`····▅▇█▆▄▂▄▃▃·` 0 0 0 0 143 205 252 171 98 53 118 62 55 0
- **势头**：只有前 7 天的 93%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agent` `ai-pricing` `ai-subscription` `api-relay` `chatgpt` `claude` `claude-code` `cli` `codex` `cursor` `gemini` `grok` `llms-txt` `openai` `price-comparison` `price-tracker` `react` `typescript` `vite`
- **主页**：<https://lowb.cc>
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 7. [cayden970207/nb3-pixel-character-craft](https://github.com/cayden970207/nb3-pixel-character-craft) · 🟡 在降温 · 62 分

> Open-source Nano Banana 3 Agent Skill for true-pixel 2D game character sprites: 12 studio Style Starters + 100% CC0 2-Bone IK 8-dir Isometric & 4-dir Top-Down mannequins + lossless grid extractor & auto-mirror sheet assembler.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1702 | +490 | +1212 | 201 | 5 | Python | — | 12-13（12 天前） | 6 天前 |

- **近 14 天每天新增**：`▁█▇▄▃▃▃▂▂▂▄▃▂·` 16 377 311 161 121 124 102 49 62 54 154 112 59 0
- **势头**：只有前 7 天的 40%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skill` `cc0` `gamedev` `godot` `indie-game` `isometric` `nano-banana-3` `pixel-art` `sprite-sheet` `top-down`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 8. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟡 在降温 · 61.5 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2695 | +468 | +1262 | 249 | 13 | Rust | MIT | 12-08（16 天前） | 今天 |

- **近 14 天每天新增**：`▄▄█▇▅▃▃▂▃▃▃▃▂·` 133 168 339 272 173 104 73 52 88 101 86 74 67 0
- **势头**：只有前 7 天的 37%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 9. [xzx34/PaperDraw](https://github.com/xzx34/PaperDraw) · 🟡 在降温 · 55.8 分

> PaperDraw is a harness for drawing the figures and tables of research papers, operated by agents such as Claude Code and Codex

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1170 | +265 | +905 | 65 | 1 | Python | Apache-2.0 | 12-16（8 天前） | 2 天前 |

- **近 14 天每天新增**：`····▅█▄▂▂▂▂▂▁·` 0 0 0 0 274 452 179 58 59 45 38 45 20 0
- **势头**：只有前 7 天的 29%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

### 10. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟡 在降温 · 52.8 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2834 | +195 | +654 | 201 | 43 | Rust | MIT | 12-06（18 天前） | 1 天前 |

- **近 14 天每天新增**：`▃▄▃█▅▃▃▂▃▂▂▂▂·` 72 84 59 205 119 62 53 42 53 42 18 20 20 0
- **势头**：只有前 7 天的 30%，在减速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：增速在放缓，窗口可能快过了。要写就尽快，或者换一个更深的角度。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [PycKamil/skyfall](https://github.com/PycKamil/skyfall) — 一天进了一半以上的 star，但 HN 上没火过
- [yetone/alma](https://github.com/yetone/alma) — 一天进了一半以上的 star，但 HN 上没火过
- [Sudhendra/pretrain-index](https://github.com/Sudhendra/pretrain-index) — 一天进了一半以上的 star，但 HN 上没火过
- [aliumutidiz/frame-rust](https://github.com/aliumutidiz/frame-rust) — 一天进了一半以上的 star，但 HN 上没火过
- [xingrui7878-crypto/LokoSpace-AI-Desktop](https://github.com/xingrui7878-crypto/LokoSpace-AI-Desktop) — 一天进了一半以上的 star，但 HN 上没火过
- [qybaihe/skyphone](https://github.com/qybaihe/skyphone) — 一天进了一半以上的 star，但 HN 上没火过
- [Sujalx77/Rustyrar](https://github.com/Sujalx77/Rustyrar) — 一天进了一半以上的 star，但 HN 上没火过
- [adhikary97/RingScope](https://github.com/adhikary97/RingScope) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 487 | 241 | [Show HN: Tracking HN sentiment on AI labs and their models](https://www.adriankrebs.ch/hn-lab-sentiment/) | [HN](https://news.ycombinator.com/item?id=51026332) |
| 484 | 216 | [Show HN: A web browser for going down rabbit holes](https://news.ycombinator.com/item?id=50975131) | [HN](https://news.ycombinator.com/item?id=50975131) |
| 424 | 123 | [Show HN: 107.9 tok/s on one RTX 3090 with Mistral 5 Nano (95B)](https://github.com/V3sr/chonk.cpp) | [HN](https://news.ycombinator.com/item?id=50956530) |
| 334 | 108 | [Show HN: Inferrax – Rust and Metal 4.1 LLM engine running 95B MoE in 23 GiB](https://github.com/erfanzar/inferrex) | [HN](https://news.ycombinator.com/item?id=51022963) |
| 333 | 57 | [Show HN: Free EU stock prices API thanks to EU reg. MiFID II](https://sparcero.com/apis/eu-uk-exchanges/) | [HN](https://news.ycombinator.com/item?id=50987780) |
| 243 | 56 | [Show HN: 600-1200x realtime TTS, 0.7 MB. Distilled KokoroTTS](https://mesmer.tools/free-tools/tts-generator) | [HN](https://news.ycombinator.com/item?id=51000025) |
| 242 | 89 | [Show HN: I rebuilt 5.3 km of the Berlin Wall in 3D, with its 1984 graffiti](https://mackgrenfell.com/berlin-wall) | [HN](https://news.ycombinator.com/item?id=51035998) |
| 198 | 99 | [Show HN: Say Sans – see how English sounds](https://adam.am/saysans/) | [HN](https://news.ycombinator.com/item?id=51028540) |
| 197 | 7 | [Show HN: Give any Web-LLM read/write access to your stuff with just a link (PCP)](https://github.com/thom-heinrich/piratecontextprotocol) | [HN](https://news.ycombinator.com/item?id=51012583) |
| 186 | 49 | [Show HN: Supergif – Rethinking GIF compression 38 years later](https://github.com/jordanful/supergif) | [HN](https://news.ycombinator.com/item?id=50950997) |
| 157 | 52 | [Show HN: ESP-DECT, a DECT base station on a $5 ESP32-S3, no DECT chip](https://github.com/gianklug/esp-dect) | [HN](https://news.ycombinator.com/item?id=50972864) |
| 155 | 15 | [Show HN: Open list of 51 direct cancellation links and refund dispute scripts](https://github.com/hitxueliang/cancel-without-pain) | [HN](https://news.ycombinator.com/item?id=50977377) |
| 143 | 27 | [Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals](https://github.com/day50-dev/unrefuse) | [HN](https://news.ycombinator.com/item?id=51001491) |
| 96 | 48 | [Show HN: Dardo, a super fast open source Rust reimplementation of Skydive](https://github.com/manurueda/dardo) | [HN](https://news.ycombinator.com/item?id=51011192) |
| 94 | 27 | [Show HN: Native macOS Immich App](https://semblense.ricobeck.de) | [HN](https://news.ycombinator.com/item?id=51008514) |
| 88 | 60 | [Show HN: Which way should your coffee lid hole point?](https://suvakov.github.io/vibes/CoffeeCupNavigation/index.html) | [HN](https://news.ycombinator.com/item?id=50952125) |
| 86 | 30 | [Show HN: Random Earth – Spin the globe and zoom in on a random place on Earth](https://random.earth/) | [HN](https://news.ycombinator.com/item?id=51008513) |
| 78 | 59 | [Show HN: Rarewords – How rare is your voacbulary?](https://pzlgames.com/games/rarewords/) | [HN](https://news.ycombinator.com/item?id=51020168) |
| 76 | 37 | [Show HN: BUSE – Block Devices in Userspace](https://github.com/guilt/buse) | [HN](https://news.ycombinator.com/item?id=51037202) |
| 75 | 39 | [Show HN: Endless focus music mixed with voices from Apollo 11 Mission Control](https://apollo.rokas.dev/) | [HN](https://news.ycombinator.com/item?id=51006898) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 13 | [GNM Head: A Generative aNthropometric Model of the human head](https://huggingface.co/papers/2607.23687) | A new parametric human head model called GNM integrates high-resolution 3D scans with detailed ocular and intra-oral anatomy to improve geom… | [google/GNM](https://github.com/google/GNM) 9488★ |
| 83 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 33202★ |
| 92 | [MiniSkydive: Exploring Open-Source Full-Duplex Agents for Real-Time Computer Use and Interaction](https://huggingface.co/papers/2612.35593) | Computer-use agents (CUAs) are moving toward real-time human-AI desktop collaboration. | [MiG-NJU/MiniSkydive](https://github.com/MiG-NJU/MiniSkydive) 1252★ |
| 120 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 14542★ |
| 30 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 2470★ |
| 289 | [360°-JEPA: Latent Prediction Is All You Need](https://huggingface.co/papers/2612.22573) | A simple latent-prediction objective adapts frozen pretrained visual encoders to 360° panoramas, improving geometric and semantic performanc… | [DeepCybo-PhysAI/360-JEPA](https://github.com/DeepCybo-PhysAI/360-JEPA) 1286★ |
| 12 | [ActionMeshV2: Self-Supervised 3D Shape Factorization for Long 4D Generation](https://huggingface.co/papers/2612.29558) | ActionMeshV2 animates a 3D asset by separating its identity from pose and generating compact pose sequences with a video-conditioned motion… | 💡 [facebookresearch/ActionMeshV2](https://github.com/facebookresearch/ActionMeshV2) 344★ |
| 18 | [DeFormer: Latent-Based Music Source Separation Beyond Four Stems](https://huggingface.co/papers/2612.27220) | DeFormer separates a music mixture into 12 instrument-group stems and improves objective and subjective performance over baselines by combin… | 💡 [facebookresearch/DeFormer](https://github.com/facebookresearch/DeFormer) 831★ |
| 185 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 2577★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 127268★ |
| 67 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 50636★ |
| 97 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 3905★ |
| 84 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 90 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 96305★ |
| 19 | [INTACT: Isomorphic Intent-to-Action Learning for Search-Free World Models](https://huggingface.co/papers/2607.26056) | INTACT is an end-to-end JEPA that learns intent-to-action mappings from unlabeled trajectories, enabling fast, search-free policies via dist… | [zju3dv/INTACT-JEPA](https://github.com/zju3dv/INTACT-JEPA) 1590★ |
| 10 | [Unlimited SVG Works: Trace On - Projection of Visual Worlds into SVG-Anything](https://huggingface.co/papers/2612.24780) | Unlimited SVG is a 3B Mixture-of-Experts model with 0.5B active parameters that converts complex visual scenes into structured SVG represent… | [baidu/Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) 6095★ |
| 28 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 8283★ |
| 14 | [vHarness: Formally Verifying AI Agent Harnesses via a Microkernel Architecture](https://huggingface.co/papers/2612.20556) | Agent harnesses control what large language models (LLMs) see and what they can do on a user's machine. | 💡 [vharness/veriDSH](https://github.com/vharness/veriDSH) 344★ |
| 14 | [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](https://huggingface.co/papers/2612.06318) | Feature caching accelerates Diffusion Transformers (DiTs) by reusing intermediate features across timesteps. | 💡 [samynhn/LiteCa](https://github.com/samynhn/LiteCa) 327★ |
| 10 | [SAM 3D Body: Robust Full-Body Human Mesh Recovery](https://huggingface.co/papers/2602.15989) | A promptable 3D human mesh recovery model using a novel parametric representation and encoder-decoder architecture achieves state-of-the-art… | [facebookresearch/sam-3d-body](https://github.com/facebookresearch/sam-3d-body) 4148★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 44 | [daughter eim1](https://huggingface.co/Sauers/daughter-eim1) | text-generation | 167 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

_这次没拿到（解析失败：Failed to read JSON: invalid type: null, expected a string at line 1 column…），不代表没有。_

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 72 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 151 | 92 | 60% | 0 天 |
| 🔴 先核对 | 83 | 50 | 60% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 11 | 7 | 63% | 0 天 |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 50 | 25 | 50% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 2026-12-11 | 🚀 爆发 | 3690 | 8614 | 5 | ✅ 起来了 |
| [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 2026-12-11 | 🚀 爆发 | 2346 | 3912 | 769 | 没起来 |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 2026-12-11 | 🚀 爆发 | 1287 | 3387 | 0 | ✅ 起来了 |
| [anomalyco/tear](https://github.com/anomalyco/tear) | 2026-12-11 | 🚀 爆发 | 1312 | 2271 | 3 | 没起来 |
| [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | 2026-12-11 | 🔴 先核对 | 802 | 1407 | 0 | 没起来 |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 2026-12-11 | 🚀 爆发 | 2638 | 0 | 0 | 仓库没了 |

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
