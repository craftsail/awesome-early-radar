# early-radar 选题雷达 · 2026-12-12

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 104 个，细查前 20 个 · 比上次 = 和 2026-12-11 那次比 · 生成于 2026-12-12 14:29 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 3 个 · Show HN ✅ 20 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ❌ 3 个没查到，下次再查

## 今日速览

- **有数据源没拿到**：复盘。下面对应的部分是空的或变薄了，不代表今天没有
- **细查 20 个仓库**：🟢 窗口内 12 个 · 🟡 在降温 5 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 2 个
- **今天新出现 1 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [tiann/iDroid](https://github.com/tiann/iDroid) 平均每天 +3081，见 [爆发](#爆发)
- **复盘**：🚀 爆发 74/118 · 🔴 先核对 38/60 · 🟡 在降温 0/7 · 🔵 已被发现 5/8 · 💤 不活跃 0/1 · 🟢 窗口内 18/39（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) — Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Ban…（近 7 天 +2828，刚发布一周内）
  - [sai2fast/zword](https://github.com/sai2fast/zword) — The reverse engineering engine built for AI agents. Decompil…（近 7 天 +2618，刚发布一周内）
  - [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) — There can be more than Notion, Miro and Microsoft Office. MR…（近 7 天 +2300，比前 7 天快 575.0 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 23468），代表：[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：6 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) — 552 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [tiann/iDroid](https://github.com/tiann/iDroid) | 9448 | 3081 | +2376 | 3.1 | [526](https://news.ycombinator.com/item?id=50833569) | idroid · tiann idroid · weishu idroid | Open an app. You're in iOS. |
| [51bodila/all-uncensored-ai](https://github.com/51bodila/all-uncensored-ai) | 5515 | 2873 | +1825 | 1.9 | — | all uncensored ai · 51bodila all uncensored ai · bodila all uncensored ai | Your own uncensored AI on your computer or phone. One comman… |
| [larpcity/larp](https://github.com/larpcity/larp) | 16346 | 2290 | +419 | 7.1 | — | larp · larpcity larp | LarpCity main repository. Read-only mirror: git.larpcity.xyz… |
| [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 4752 | 831 | +2114 | 5.7 | — | vodka · skuza-oss vodka · skuza vodka | VODKA — high-performance Windows D3D12 Xbox Series compatibi… |
| [wrong-nebula/sculta](https://github.com/wrong-nebula/sculta) | 18924 | 1922 | +797 | 9.8 | [4](https://news.ycombinator.com/item?id=50836105) | sculta · wrong-nebula sculta · nebula sculta | A 1.2 MB pure-Rust 3D modeling engine for AI agents, an inde… |
| [51bodila/quant-trading-math](https://github.com/51bodila/quant-trading-math) | 3606 | 1343 | +367 | 2.7 | — | quant trading math · 51bodila quant trading math · bodila quant trading math | The math behind quant trading bots: 10 levels, 50 formulas,… |
| [RitOnchain/awesome-free-ai-apis](https://github.com/RitOnchain/awesome-free-ai-apis) | 2404 | 1224 | +1117 | 2 | — | awesome free ai apis · ritonchain awesome free ai apis · venus awesome free ai apis | Curated factory of every free AI API : 89 verified providers… |
| 🆕 [anshpay/simbox](https://github.com/anshpay/simbox) | 2619 | 637 | +1128 | 4.1 | [5](https://news.ycombinator.com/item?id=50849504) | simbox · anshpay simbox · ansh simbox | Run Apple's ecosystem at near-native speed on Linux, zero-VM… |
| [RitOnchain/awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading) | 4399 | 1060 | +97 | 4.2 | [1](https://news.ycombinator.com/item?id=50836516) | awesome claude trading · ritonchain awesome claude trading · venus awesome claude trading | Curated list of awesome Claude trading resources. |
| [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 6402 | 1002 | +283 | 6.4 | — | game anything · hkuds game anything | Game-Anything: Play Games. Learn Anything |
| [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | 2828 | 915 | +389 | 3.1 | [1](https://news.ycombinator.com/item?id=50849374) | langcore live2d studio · misakago langcore live2d studio · yang langcore live2d studio | Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Ban… |
| [anomalyco/tear](https://github.com/anomalyco/tear) | 1604 | 855 | +292 | 1.9 | [3](https://news.ycombinator.com/item?id=36298350) | tear · anomalyco tear · anomaly tear | Deterministic simulation and model-based testing. Verify you… |
| [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | 2304 | 229 | +842 | 10.1 | [3](https://news.ycombinator.com/item?id=15732269) | mrnote · mrnote-ai mrnote | There can be more than Notion, Miro and Microsoft Office. MR… |
| [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) | 2817 | 702 | +471 | 4 | [753](https://news.ycombinator.com/item?id=50837516) | qwen svg · qwenlm qwen svg · qwen qwen svg |  |
| [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 7171 | 700 | +116 | 10.2 | [153](https://news.ycombinator.com/item?id=50778583) | wsm · mxhm11cr wsm · leminos wsm | Run macOS apps on Windows in their own windows. WSM manages… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 95.4 | 🟢 窗口内 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | TypeScript | 2828 | +389 | +2828 | +0 | `··········▆█▄▂` | 3 | [1](https://news.ycombinator.com/item?id=50849374) | — |
| 2 | 94.4 | 🟢 窗口内 | [sai2fast/zword](https://github.com/sai2fast/zword) | Rust | 2617 | +175 | +2618 | +0 | `·······▁▆█▄▄▃▁` | 5 | — | — |
| 3 | 92.9 | 🟢 窗口内 | [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) | TypeScript | 2304 | +842 | +2300 | +4 | `····▁▁▁▃▂▃▆▁█▃` | 10 | [3](https://news.ycombinator.com/item?id=15732269) | — |
| 4 | 92.3 | 🟢 窗口内 | [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | JavaScript | 2658 | +128 | +2187 | +471 | `····▂▃▃█▇▆▃▂▃▁` | 8 | — | — |
| 5 | 91.4 | 🟢 窗口内 | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) | Rust | 2027 | +70 | +2027 | +0 | `·······▁▃▇█▃▂▁` | 6 | — | — |
| 6 | 88.5 | 🟢 窗口内 | [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) | Python | 1598 | +50 | +1597 | +1 | `·····▁·█▆▄▃▂▂▁` | 8 | — | — |
| 7 | 87.2 | 🟢 窗口内 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) | — | 1435 | +2 | +1435 | +0 | `········█▄█▁▁·` | 5 | — | — |
| 8 | 85.5 | 🟢 窗口内 | [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) | Rust | 1359 | +107 | +1241 | +118 | `····▂▂▁▄█▄▃▂▃▁` | 8 | — | — |
| 9 | 84.7 | 🟢 窗口内 | [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) | Rust | 1356 | +72 | +1163 | +193 | `····▁▂▄▇█▅▃▅▃▂` | 9 | [2](https://news.ycombinator.com/item?id=50801974) | — |
| 10 | 83.1 | 🟢 窗口内 | [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) | Rust | 1019 | +226 | +1019 | +0 | `·········█▇▅▆▂` | 4 | — | — |
| 11 | 82.8 | 🟢 窗口内 | [NVlabs/nanolize](https://github.com/NVlabs/nanolize) | Python | 989 | +49 | +989 | +0 | `·······▃▅█▅▅▃▁` | 7 | [4](https://news.ycombinator.com/item?id=50810048) | — |
| 12 | 82.7 | 🟢 窗口内 | [maobao-ai/banana3-25d-parallax](https://github.com/maobao-ai/banana3-25d-parallax) | Python | 982 | +180 | +982 | +0 | `··········▄█▅▁` | 2 | — | — |
| 13 | 65.4 | 🟡 在降温 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 2967 | +4 | +694 | +1539 | `█▇▇▆▁▃█▅▆▆▂▁▁·` | 15 | — | — |
| 14 | 65.3 | 🟡 在降温 | [DEEIX-AI/cpui](https://github.com/DEEIX-AI/cpui) | Rust | 2019 | +56 | +687 | +1321 | `▂▄▄▂▃█▅▄▂▂▂▃▂▁` | 14 | — | — |
| 15 | 64 | 🟡 在降温 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) | Rust | 2604 | +92 | +601 | +1389 | `█▃▂▁▁▂▁▁▂▂▁▂▃▁` | 19 | — | — |
| 16 | 61.6 | 🟡 在降温 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 2779 | +23 | +472 | +500 | `▄▆▄▂▄▂▄▅█▃▃▂▂▁` | 19 | — | — |
| 17 | 58.7 | 🟡 在降温 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 2400 | +19 | +354 | +1180 | `█▄▃▂▂▃▂▂▂▂▂▂▁▁` | 15 | — | — |
| 18 | 39.6 | 🔴 先核对 | [DominikScholz/walzer](https://github.com/DominikScholz/walzer) | TypeScript | 739 | +34 | +739 | +0 | `········▃█▄▂▂▁` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 32.5 | 🆕 🔴 先核对 | [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) | — | 223 | — | +223 | +0 | `············█·` | 1 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 31 | 🔵 已被发现 | [NebuSec/ArtexPot](https://github.com/NebuSec/ArtexPot) | Python | 1409 | +17 | +487 | +922 | `·▅█▅▆▆▅▇▄▃▃▃▂▁` | 11 | [158](https://news.ycombinator.com/item?id=50752625) | — |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 734 | 30 | 39231 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)、[xikhar/pixelcore](https://github.com/xikhar/pixelcore)、[sai2fast/zword](https://github.com/sai2fast/zword) |
| `rust` | 304 | 30 | 42291 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) |
| `mcp` | 275 | 30 | 29091 | [sol1560/Captae](https://github.com/sol1560/Captae)、[mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote)、[QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| `local-first` | 89 | 30 | 10906 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 23468 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `codex` | 23 | 19214 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `ai-agents` | 22 | 17895 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `windows` | 20 | 21331 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) |
| `agent-skills` | 15 | 15262 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `llm` | 13 | 9202 | [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)、[mankidev/antialgorithm](https://github.com/mankidev/antialgorithm) |
| `mcp-server` | 11 | 9986 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse)、[EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) |
| `tauri` | 11 | 9822 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sol1560/Captae](https://github.com/sol1560/Captae)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |
| `desktop-app` | 11 | 7921 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)、[infinitary-labs/infinitary-apps](https://github.com/infinitary-labs/infinitary-apps) |
| `cursor` | 10 | 10707 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking)、[openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts) |
| `macos` | 10 | 9303 | [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird)、[crafter-station/Muelle](https://github.com/crafter-station/Muelle) |
| `typescript` | 10 | 9291 | [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio)、[clipy-recorder/clipy](https://github.com/clipy-recorder/clipy)、[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara) |

**语言分布**：Rust 37 · TypeScript 21 · Python 16 · JavaScript 11 · Go 4 · HTML 4 · C++ 2 · Java 2

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [Misakago/langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) · 🟢 窗口内 · 95.4 分

> Zero-SDK WebGL2 Live2D Studio for LangCore (47-part Nano Banana 3 rig, Physics3, local ARKit 52 privacy face tracking, 5-language desktop & mobile UI + Agent Skill)

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2828 | +2828 | +0 | 319 | 38 | TypeScript | AGPL-3.0 | 12-09（3 天前） | 今天 |

- **近 14 天每天新增**：`··········▆█▄▂` 0 0 0 0 0 0 0 0 0 0 862 1264 611 91
- **势头**：刚发布一周内
- **HN**：发过 1 次，最高 1 分（[讨论](https://news.ycombinator.com/item?id=50849374)）
- **topics**：`2d-animation` `agent-skills` `ai-agent` `anime` `arkit` `avatar` `cloudflare-workers` `face-tracking` `gemini` `live2d` `mediapipe` `nano-banana-3` `physics` `react` `typescript` `vtuber` `webgl2` `zero-sdk`
- **主页**：<https://langcore-live2d-studio.togetherconsider.workers.dev>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [sai2fast/zword](https://github.com/sai2fast/zword) · 🟢 窗口内 · 94.4 分

> The reverse engineering engine built for AI agents. Decompile whole binaries in seconds; every answer is backed by the original bytes.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2617 | +2618 | +0 | 322 | 30 | Rust | Apache-2.0 | 12-07（5 天前） | 1 天前 |

- **近 14 天每天新增**：`·······▁▆█▄▄▃▁` 0 0 0 0 0 0 0 4 635 893 407 366 257 56
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<https://zword.to/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [mrnote-ai/MRNote](https://github.com/mrnote-ai/MRNote) · 🟢 窗口内 · 92.9 分

> There can be more than Notion, Miro and Microsoft Office. MRNote is a next-gen AI workspace that brings writing, drawing, planning and real Word, Excel, PowerPoint and PDF editing all together. Built on open-source editors, collaborative and ready to use. MRNote grew out of MR Office (5k+ stars on GitHub).

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2304 | +2300 | +4 | 226 | 0 | TypeScript | AGPL-3.0 | 12-02（10 天前） | 2 天前 |

- **近 14 天每天新增**：`····▁▁▁▃▂▃▆▁█▃` 0 0 0 0 1 1 2 215 108 212 659 37 858 211
- **势头**：比前 7 天快 575.0 倍，在加速
- **HN**：发过 1 次，最高 3 分（[讨论](https://news.ycombinator.com/item?id=15732269)）
- **topics**：`ai` `app` `crdt` `docx` `editor` `electron` `knowledge-base` `markdown` `mcp` `miro` `notes` `notion` `notion-alternative` `office-suite` `pptx` `table` `whiteboard` `wiki` `workspace` `xlsx`
- **主页**：<https://mr-note.com>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [xikhar/pixelcore](https://github.com/xikhar/pixelcore) · 🟢 窗口内 · 92.3 分

> An Agent Skill for making pixel art games and animations

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2658 | +2187 | +471 | 208 | 5 | JavaScript | MIT | 12-04（8 天前） | 6 天前 |

- **近 14 天每天新增**：`····▂▃▃█▇▆▃▂▃▁` 0 0 0 0 96 206 169 650 524 435 231 123 183 41
- **势头**：比前 7 天快 4.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) · 🟢 窗口内 · 91.4 分

> Fast native Windows 10/11 command runner, smart web distiller, and MCP server in a standalone Rust .exe

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2027 | +2027 | +0 | 132 | 40 | Rust | MIT | 12-06（6 天前） | 1 天前 |

- **近 14 天每天新增**：`·······▁▃▇█▃▂▁` 0 0 0 0 0 0 0 33 251 694 767 178 85 19
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [datawhalechina/how-agentic](https://github.com/datawhalechina/how-agentic) · 🟢 窗口内 · 88.5 分

> 📚 《从零开始设计智能体》

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1598 | +1597 | +1 | 160 | 9 | Python | — | 12-04（8 天前） | 2 天前 |

- **近 14 天每天新增**：`·····▁·█▆▄▃▂▂▁` 0 0 0 0 0 1 0 594 420 239 169 104 52 19
- **势头**：比前 7 天快 1597.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **主页**：<http://datawhalechina.github.io/how-agentic/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [liebridunin1973/meshmuse](https://github.com/liebridunin1973/meshmuse) · 🟢 窗口内 · 87.2 分

> AI assistant and MCP bridge for Blender: chat with a local or cloud model that builds objects, materials and lights in your scene, and let external AI clients connect.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1435 | +1435 | +0 | 22 | 17 | — | MIT | 12-07（5 天前） | 1 天前 |

- **近 14 天每天新增**：`········█▄█▁▁·` 0 0 0 0 0 0 0 0 593 231 595 10 6 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d-modeling` `ai-3d` `ai-assistant` `automation` `blender` `blender-addon` `blender-extension` `creative-tools` `lighting` `llm` `local-llm` `materials` `mcp` `mcp-server` `model-context-protocol` `procedural-modeling` `scene-generation` `text-to-3d` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp) · 🟢 窗口内 · 85.5 分

> Blender MCP, in Rust. 20x faster tool calls.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1359 | +1241 | +118 | 100 | 3 | Rust | Apache-2.0 | 12-03（8 天前） | 1 天前 |

- **近 14 天每天新增**：`····▂▂▁▄█▄▃▂▃▁` 0 0 0 0 52 41 25 214 507 219 110 64 112 15
- **势头**：比前 7 天快 10.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `3d-modeling` `ai-agents` `blender` `blender-addon` `claude` `claude-code` `gamedev` `llm` `mcp` `mcp-server` `model-context-protocol` `pyo3` `rendering` `rust`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [nvdriver/nvdriver-windows](https://github.com/nvdriver/nvdriver-windows) · 🟢 窗口内 · 84.7 分

> The Official Unofficial NVIDIA Windows Driver — 100% Rust, clean-room, open-source driver for CUDA, Desktop & Gaming built on nvdriver

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1356 | +1163 | +193 | 70 | 52 | Rust | — | 12-03（9 天前） | 今天 |

- **近 14 天每天新增**：`····▁▂▄▇█▅▃▅▃▂` 0 0 0 0 7 27 159 281 323 185 108 163 74 29
- **势头**：比前 7 天快 6.0 倍，在加速
- **HN**：发过 1 次，最高 2 分（[讨论](https://news.ycombinator.com/item?id=50801974)）
- **topics**：`driver` `gpu` `no-std` `nvdriver` `open-source` `rust` `wddm` `windows`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) · 🟢 窗口内 · 83.1 分

> Spends your leftover AI tokens while you sleep, turning the ideas in your notes into projects.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1019 | +1019 | +0 | 91 | 36 | Rust | MIT | 12-08（4 天前） | 今天 |

- **近 14 天每天新增**：`·········█▇▅▆▂` 0 0 0 0 0 0 0 0 0 317 281 166 211 44
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai` `ai-agents` `automation` `claude-code` `cli` `codex` `coding-agents` `gemini-cli` `grok` `llm` `overnight` `productivity` `rust` `tokens`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [DominikScholz/walzer](https://github.com/DominikScholz/walzer) — 一天进了一半以上的 star，但 HN 上没火过
- [MANMAY01-bug/local-llm-chat-ui](https://github.com/MANMAY01-bug/local-llm-chat-ui) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 552 | 114 | [Show HN: I found a dead Microsoft URL on a $3 shirt and registered it](https://defyallchallenges.com/) | [HN](https://news.ycombinator.com/item?id=50799160) |
| 315 | 74 | [Show HN: I built a retro game console for my kids](https://simedw.com/2026/12/10/skiva-retro-console/) | [HN](https://news.ycombinator.com/item?id=50838363) |
| 196 | 33 | [Show HN: Gaussian Splat of a Blue Morpho Didius](https://superspl.at/scene/5a0f9818) | [HN](https://news.ycombinator.com/item?id=50807506) |
| 176 | 20 | [Show HN: German Enigma Machine Walkthrough](https://raemond.com/enigma/) | [HN](https://news.ycombinator.com/item?id=50788058) |
| 156 | 52 | [Show HN: Low-Poly Version of Helsinki](https://helsinki.catjam.fi/) | [HN](https://news.ycombinator.com/item?id=50792969) |
| 133 | 101 | [Show HN: A map of where your savings would last a lifetime](https://wheretoretire.app) | [HN](https://news.ycombinator.com/item?id=50798894) |
| 104 | 54 | [Show HN: Underlay, Arch Linux full screen on a Mac without dual booting](https://seg6.space/underlay/) | [HN](https://news.ycombinator.com/item?id=50848651) |
| 100 | 33 | [Show HN: Clx 0.6 – Lua native compiler passes Lua 5.5.1 test suite](https://news.ycombinator.com/item?id=50782864) | [HN](https://news.ycombinator.com/item?id=50782864) |
| 86 | 27 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | [HN](https://news.ycombinator.com/item?id=50861666) |
| 82 | 22 | [Show HN: Postbird – Lightweight Postgres GUI for Mac, Linux and Windows](https://postbirdapp.com/) | [HN](https://news.ycombinator.com/item?id=50803342) |
| 81 | 46 | [Show HN: Cekura – Benchmarking emotional intelligence in voice AI](https://news.ycombinator.com/item?id=50840628) | [HN](https://news.ycombinator.com/item?id=50840628) |
| 78 | 16 | [Show HN:GVX - Unprivileged Linux Containers via gVisor (macOS, Windows, Android)](https://github.com/gfire-sigs/gvx) | [HN](https://news.ycombinator.com/item?id=50774390) |
| 69 | 19 | [Show HN: Ultra-wideband pt. 1 – how it works](https://awill.co/uwb-pt1) | [HN](https://news.ycombinator.com/item?id=50833907) |
| 61 | 9 | [Show HN: Danish public transport isochrones computed in the browser](https://www.isochrone.dk/) | [HN](https://news.ycombinator.com/item?id=50839235) |
| 59 | 30 | [Show HN: FiiO Snowsky Disc player custom firmware](https://github.com/olegantonyan/discfw) | [HN](https://news.ycombinator.com/item?id=50777569) |
| 58 | 36 | [Show HN: Minimail – A Gmail client for multiple accounts and AI agents](https://github.com/riseandignite/minimail) | [HN](https://news.ycombinator.com/item?id=50807502) |
| 57 | 39 | [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) | [HN](https://news.ycombinator.com/item?id=50802246) |
| 57 | 35 | [Show HN: GitHub Unwrapped – any GitHub profile as an animated story, no login](https://github-unwrapped.netlify.app) | [HN](https://news.ycombinator.com/item?id=50854266) |
| 56 | 18 | [Show HN: Muscle.fyi – a 3D atlas of muscles and the exercises that work them](https://muscle.fyi/) | [HN](https://news.ycombinator.com/item?id=50837739) |
| 55 | 24 | [Show HN: Building a Peer to Peer "Internet"](https://github.com/plainprince/pwb) | [HN](https://news.ycombinator.com/item?id=50864434) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 54 | [Qwen-SVG: Unified Vision-Language-Audio Generation via Pure Code Representation](https://huggingface.co/papers/2612.15631) | Language conveys meaning through characters, images and videos capture appearance and motion in pixels, and audio records sound as a wavefor… | [QwenLM/Qwen-SVG](https://github.com/QwenLM/Qwen-SVG) 2667★ |
| 119 | [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442) | A general-purpose agent harness that gives models a shell, memory, and a meter while minimizing preset decisions outperforms first-party and… | [microsoft/FreeHand](https://github.com/microsoft/FreeHand) 10700★ |
| 196 | [Vidu S3: Real-Time Interaction, Editing, and Code-Driven Gaming](https://huggingface.co/papers/2612.05429) | Vidu S3 is a family of real-time 1080p video models for character interaction, video editing, and code-driven gaming, built on mixture-of-ex… | [shengshu-ai/Vidu-S3](https://github.com/shengshu-ai/Vidu-S3) 1469★ |
| 24 | [Nanolize Code with Agents](https://huggingface.co/papers/2612.10354) | Modern open-source libraries accumulate years of optional features, compatibility layers and scattered abstractions, and agent-written code… | 💡 [NVlabs/nanolize](https://github.com/NVlabs/nanolize) 983★ |
| 82 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 28118★ |
| 15 | [Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games](https://huggingface.co/papers/2612.02332) | We introduce Lumine 2, an open generalist agent that completes full-length modern AAA games in real time and generalizes across seen and uns… | [LumineResearch/Lumine2](https://github.com/LumineResearch/Lumine2) 2082★ |
| 61 | [WeGen2: Native Pixel-Space Modeling for Unified Multimodal Creation](https://huggingface.co/papers/2612.01618) | WeGen2 is a unified foundation model for multimodal creation that combines an asymmetrical Mixture-of-Transformer with progressive heterogen… | 💡 [WeChatCV/WeGen2](https://github.com/WeChatCV/WeGen2) 517★ |
| 35 | [Code as Pixels: Language Model Programs for Better Image Diffusion](https://huggingface.co/papers/2612.17346) | A training-free framework uses language model programs to edit pixels at an intermediate diffusion step, enabling precise text-to-image gene… | 💡 [Hongyang-Du/code_as_pixels](https://github.com/Hongyang-Du/code_as_pixels) 229★ |
| 177 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 126134★ |
| 56 | [WearAct: Streaming, High-Quality and Interactive Video Virtual Try-On](https://huggingface.co/papers/2612.13700) | WearAct is a streaming, high-quality, interactive virtual try-on framework that combines multi-task training with event-guided streaming rei… | 💡 [TaobaoTmall-AlgorithmProducts/WearAct](https://github.com/TaobaoTmall-AlgorithmProducts/WearAct) 332★ |
| 21 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 8888★ |
| 82 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 20 | [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](https://huggingface.co/papers/2612.13684) | AmphionLive is an open-source full-duplex voice agent that pairs a fast spoken frontend with an asynchronous LLM backend to enable real-time… | 💡 [AmphionTeam/AmphionLive](https://github.com/AmphionTeam/AmphionLive) 247★ |
| 103 | [nanoMuse: An Open-Source Personal Agent for Every Device You Own](https://huggingface.co/papers/2610.08699) | Assistants from 2011 answered and waited, and agents from 2023 did a task and stopped. | [nano-muse/nanoMuse](https://github.com/nano-muse/nanoMuse) 4453★ |
| 89 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 95409★ |
| 60 | [WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales](https://huggingface.co/papers/2612.15097) | In this report, we present WeMM-Embedding-Omni, a family of universal omnimodal embedding models that advances the WeMM-Embedding series acr… | [Tencent/WeMM-Embedding](https://github.com/Tencent/WeMM-Embedding) 1942★ |
| 19 | [PaddleOCR-VL-1.8: Higher Accuracy, Faster Inference and Broader Language Coverage for Document Parsi…](https://huggingface.co/papers/2612.04209) | PaddleOCR-VL-1.8 keeps the two-stage design and the 0.9B recognition model of the PaddleOCR-VL series and targets the errors that remain: la… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 94245★ |
| 230 | [PaperBanana: Automating Academic Illustration for AI Scientists](https://huggingface.co/papers/2601.23265) | _paperbanana is an agentic framework that automates the creation of publication-ready academic illustrations using advanced vision-language… | [dwzhu-pku/PaperBanana](https://github.com/dwzhu-pku/PaperBanana) 8031★ |
| 127 | [3D Coding: Foundations, Representations, Methods, Benchmarks, and Applications](https://huggingface.co/papers/2612.17181) | 3D coding unifies programmatic representations of spatial and dynamic content, surveys generation and evaluation methods, and outlines appli… | 💡 [Halley-Lab/Awesome-3D-Coding](https://github.com/Halley-Lab/Awesome-3D-Coding) 199★ |
| 66 | [Kronos: A Foundation Model for the Language of Financial Markets](https://huggingface.co/papers/2508.02739) | Kronos, a specialized pre-training framework for financial K-line data, outperforms existing models in forecasting and synthetic data genera… | [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) 48814★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 14 | [ace music v1 flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | text-to-audio | 337 | 1 |
| 22 | [swift qwen4](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | image-text-to-text | 239 | 1 |
| 40 | [inkling 2 mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | image-text-to-text | 161 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 113 | 11 | [jank is being renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) | `c++` `clojure` `compilers` `lisp` `plt` | [讨论](https://lobste.rs/s/dghvwf/jank_is_being_renamed_clojurenative) |
| 60 | 8 | [Hundreds of papers report randomly generated numbers as data](https://blacklight.science/posts/papers-report-rng-data) | `science` | [讨论](https://lobste.rs/s/jcvm3y/hundreds_papers_report_randomly) |
| 10 | 6 | [Skyrocketing hardware costs: What this means for the Wikimedia communities in 2027 and beyond](https://diff.wikimedia.org/2026/12/11/skyrocketing-hardware-costs-what-this-means-for-the-wikimedia-communities-in-2027-and-beyond/) | `hardware` `web` | [讨论](https://lobste.rs/s/z9qzw8/skyrocketing_hardware_costs_what_this) |
| 59 | 15 | [Zellij: Our position on Rex and Superlogical](https://zellij.dev/news/rex-closed-source) | `culture` | [讨论](https://lobste.rs/s/bmza6p/zellij_our_position_on_rex_superlogical) |
| 18 | 5 | [Sony's Camera BootROM Backdoor](https://www.da.vidbuchanan.co.uk/blog/sony-backdoor.html) | `reversing` `security` | [讨论](https://lobste.rs/s/ziszxd/sony_s_camera_bootrom_backdoor) |
| 43 | 16 | [1.111B Class .xyz domains](https://gowtham.dev/blog/1-111-class.html) | `networking` `web` | [讨论](https://lobste.rs/s/w2b0wx/1_111b_class_xyz_domains) |
| 11 | 2 | [An Agreement with André, and What's Next](https://rubycentral.org/news/an-agreement-and-whats-next/) | `ruby` | [讨论](https://lobste.rs/s/xhcahz/agreement_with_andre_what_s_next) |
| 75 | 1 | [Servo 0.9.0 (or November in Servo)](https://servo.org/blog/2026/12/11/servo-0.9.0-release/) | `browsers` `release` `rust` | [讨论](https://lobste.rs/s/9jz5ix/servo_0_9_0_november_servo) |
| 17 | 0 | [L4 In Small Pieces](https://tk.inc/blog/l4-in-small-pieces/) | `osdev` | [讨论](https://lobste.rs/s/nfy9ny/l4_small_pieces) |
| 36 | 3 | [A Statement from Cryptography Researchers](https://cryptography-letter.ai/) | `ai` `cryptography` | [讨论](https://lobste.rs/s/qtl2h5/statement_from_cryptography) |
| 27 | 7 | [Why write engineering blog posts?](https://writethatblog.substack.com/p/why-write-engineering-blog-posts) | `practices` | [讨论](https://lobste.rs/s/pcvlmi/why_write_engineering_blog_posts) |
| 27 | 7 | [Inko 0.22.0 released](https://inko-lang.org/news/inko-0-22-0-released/) | `plt` `release` | [讨论](https://lobste.rs/s/b6ajw0/inko_0_22_0_released) |
| 9 | 12 | [Portable Markdown – a PDF alternative](https://portablemarkdown.com) | `programming` | [讨论](https://lobste.rs/s/jqbcwk/portable_markdown_pdf_alternative) |
| 1 | 0 | [Common Lisp data structures](https://scotto.me/blog/2026-12-12-common-lisp-data-structures-v2/) | `lisp` | [讨论](https://lobste.rs/s/3pawso/common_lisp_data_structures) |
| 3 | 0 | [Reminder: London meetup tomorrow at 1pm](https://lobste.rs/s/yopuze) | `event` | [讨论](https://lobste.rs/s/yopuze/reminder_london_meetup_tomorrow_at_1pm) |
| 10 | 1 | [A Subexponential Time Algorithm for Elliptic Curve Discrete Logarithm](https://eprint.iacr.org/2026/3187) | `cryptography` | [讨论](https://lobste.rs/s/yatl0h/subexponential_time_algorithm_for) |
| 64 | 17 | [Formal Methods Theater](https://buttondown.com/hillelwayne/archive/formal-methods-theater/) | `formalmethods` | [讨论](https://lobste.rs/s/dzwut4/formal_methods_theater) |
| 9 | 0 | [Finding bugs in DuckDB with property-based testing](https://wyounas.github.io/2026/10/26/finding-bugs-in-duckdb-with-property-based-testing/) | `debugging` | [讨论](https://lobste.rs/s/oqhqk9/finding_bugs_duckdb_with_property_based) |
| 55 | 15 | [A 10x faster Hebrew Date algorithm](https://www.benjoffe.com/fast-hebrew-date) | `c++` `performance` | [讨论](https://lobste.rs/s/kv2avv/10x_faster_hebrew_date_algorithm) |
| 38 | 11 | [GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/) | `security` | [讨论](https://lobste.rs/s/ujrfur/gitlab_pushes_prompt_injection_every) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 99 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 118 | 74 | 62% | 0 天 |
| 🔴 先核对 | 60 | 38 | 63% | 0 天 |
| 🟡 在降温 | 7 | 0 | 0% | — |
| 🔵 已被发现 | 8 | 5 | 62% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 39 | 18 | 46% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Red2076-arch/waifu2x-image-upscaler-windows](https://github.com/Red2076-arch/waifu2x-image-upscaler-windows) | 2026-11-28 | 🚀 爆发 | 900 | 0 | 0 | 仓库没了 |
| [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows) | 2026-11-28 | 🚀 爆发 | 908 | 0 | 0 | 仓库没了 |
| [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | 2026-11-28 | 🔵 已被发现 | 886 | 5452 | 262 | ✅ 起来了 |
| [hollow-445/windows-keyboard-manager](https://github.com/hollow-445/windows-keyboard-manager) | 2026-11-28 | 🚀 爆发 | 897 | 0 | 0 | 仓库没了 |
| [leaf7684/windows-modern-media-player](https://github.com/leaf7684/windows-modern-media-player) | 2026-11-28 | 🚀 爆发 | 898 | 0 | 0 | 仓库没了 |
| [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) | 2026-11-28 | 🚀 爆发 | 907 | 0 | 0 | 仓库没了 |
| [nocta1554/windows-video-downloader-gui](https://github.com/nocta1554/windows-video-downloader-gui) | 2026-11-28 | 🚀 爆发 | 904 | 0 | 0 | 仓库没了 |
| [riveran0226/windows-explorer-blur-mica](https://github.com/riveran0226/windows-explorer-blur-mica) | 2026-11-28 | 🚀 爆发 | 915 | 0 | 0 | 仓库没了 |
| [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | 2026-11-28 | 🔴 先核对 | 520 | 0 | 0 | 仓库没了 |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | 2026-11-28 | 🚀 爆发 | 4338 | 0 | 0 | 仓库没了 |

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
