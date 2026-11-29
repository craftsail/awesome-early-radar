# early-radar 选题雷达 · 2026-11-29

> 从 GitHub、Hacker News、Hugging Face Papers、Lobsters 收来的候选选题，按「正在涨 × 还没被写烂 × 活着 × 可信」打分。
> 机器只负责找和收；选什么、怎么写、是不是真的好用，是人的事。

**参数**：关键词 `agent` `mcp` `rust` `local-first` · 最近 30 天新建 · star 50–3000 · 候选 103 个，细查前 20 个 · 比上次 = 和 2026-11-28 那次比 · 生成于 2026-11-29 06:55 UTC

**数据源**：GitHub 搜索 ✅ 4/4 个关键词 · star 历史 ✅ 20/20 · HN 覆盖 ✅ 20/20 · 爆发 ✅ 15 个 · HF 模型 ✅ 新上榜 2 个 · Show HN ✅ 22 条 · HF 论文 ✅ 20 篇 · Lobsters ✅ 20 条 · 复盘 ✅ 12 个

## 今日速览

- **细查 20 个仓库**：🟢 窗口内 10 个 · 🟡 在降温 3 个 · 🔵 已被发现 1 个 · 💤 不活跃 0 个 · 🔴 先核对 6 个
- **今天新出现 3 个**（🆕），其余之前报过
- **🚀 爆发 15 个**：最快的 [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) 平均每天 +2255，见 [爆发](#爆发)
- **复盘**：🚀 爆发 59/84 · 🔴 先核对 27/45 · 🟡 在降温 0/6 · 🔵 已被发现 3/5 · 💤 不活跃 0/1 · 🟢 窗口内 12/27（起来了 / 复盘了，最近 60 天）
- **最值得今天试的**：
  - [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) — Non-invasive MCP accelerator plugin for Google Antigravity (…（近 7 天 +1881，比前 7 天快 3.0 倍，在加速）
  - [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) — 20 AI testers on 20 different phones, in parallel, on GitHub…（近 7 天 +1822，比前 7 天快 2.0 倍，在加速）
  - [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) — Native YouTube client for Windows in Rust, with SponsorBlock…（近 7 天 +1772，比前 7 天快 38.5 倍，在加速）
- **趋势信号**：带 `claude-code` topic 的新仓库这批里有 27 个（star 合计 32497），代表：[caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram)、[sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky)。一个方向批量出现，比单个项目火不火更值得写
- **前沿论文**：3 篇热门论文带代码、但代码 star 还不到 1000，见 💡
- **Show HN 本周最高**：[Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) — 423 分

**目录**：[爆发](#爆发) · [GitHub 候选](#一github新还不太火有势头) · [趋势信号](#二趋势信号) · [逐个看](#三逐个看) · [需要人工核对](#四需要人工核对) · [Show HN](#五show-hn) · [HF 论文](#六hugging-face-热门论文) · [HF 新模型](#hugging-face-新上热门的模型) · [Lobsters](#七lobsters-热门) · [复盘](#复盘14-天前报的后来怎么样) · [怎么读](#怎么读这份选题单)

## 爆发

不看关键词、不设 star 上限：创建不到 14 天，平均每天涨 200 星以上，或者比上次多 400 星以上。关键词搜索有 star 上限，涨得最快的反而会掉出去，在这里补上。

| 仓库 | star | 每天 | 比上次 | 天数 | HN 最高分 | 怎么搜它 | 一句话 |
| --- | ---: | ---: | ---: | ---: | ---: | --- | --- |
| [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | 7455 | 2255 | +3117 | 3.3 | — | victory nvidia · trustno1-coder victory nvidia | VIctory (Xbox Series compatibility layer) tuned for NVIDIA R… |
| [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | 14213 | 2642 | +326 | 5.4 | [1](https://news.ycombinator.com/item?id=50622253) | victory · marvisak victory · marvis victory | An attempt at running GTA VI on PC |
| 🆕 [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer) | 1800 | 1093 | +919 | 1.6 | — | windows mica backdrop customizer · leaf82770 windows mica backdrop customizer | Free Windows 11 desktop app to customize Mica, Acrylic, and… |
| 🆕 [quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor) | 1773 | 1070 | +889 | 1.7 | — | windows pdf editor · quartzdev666 windows pdf editor | Free open-source Windows PDF editor to merge, split, rotate,… |
| 🆕 [Codelab781/windows-clipboard-sync-manager](https://github.com/Codelab781/windows-clipboard-sync-manager) | 1725 | 1050 | +848 | 1.6 | — | windows clipboard sync manager · codelab781 windows clipboard sync manager | Free open-source clipboard manager for Windows with cross-de… |
| [xcl-dev/xcl](https://github.com/xcl-dev/xcl) | 8817 | 1043 | +54 | 8.5 | [49](https://news.ycombinator.com/item?id=44859763) | xcl · xcl-dev xcl · xcl xcl | Xbox Series compatibility layer for Windows - runs console g… |
| [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 7386 | 1009 | +500 | 7.3 | — | portwatch vi · 4lwayz portwatch vi | Does GTA VI run on PC yet? A live tracker of community recom… |
| [hollow-445/windows-keyboard-manager](https://github.com/hollow-445/windows-keyboard-manager) | 1665 | 1008 | +768 | 1.7 | — | windows keyboard manager · hollow-445 windows keyboard manager | Free open-source keyboard remapping software for Windows wit… |
| 🆕 [Quill400/windows-image-viewer](https://github.com/Quill400/windows-image-viewer) | 1620 | 989 | +737 | 1.6 | — | windows image viewer · quill400 windows image viewer | Fast, free Windows image viewer with photo browsing, editing… |
| [riveran0226/windows-explorer-blur-mica](https://github.com/riveran0226/windows-explorer-blur-mica) | 1559 | 946 | +644 | 1.6 | — | windows explorer blur mica · riveran0226 windows explorer blur mica | Free Windows 10 & 11 Explorer customization tool for Acrylic… |
| 🆕 [Reukix/Reloc](https://github.com/Reukix/Reloc) | 2841 | 798 | +945 | 3.6 | — | reloc · reukix reloc | iOS accessory-level location simulator over local loopback (… |
| [mist-8659/windows-mouse-keyboard-sharing-kvm](https://github.com/mist-8659/windows-mouse-keyboard-sharing-kvm) | 1551 | 943 | +644 | 1.6 | — | windows mouse keyboard sharing kvm · mist-8659 windows mouse keyboard sharing kvm | Free open-source KVM software to share one keyboard and mous… |
| [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 11238 | 879 | +344 | 12.8 | [1](https://news.ycombinator.com/item?id=50558549) | rust anything · erkamyaman rust anything · erkam rust anything | Rewrite your app in Rust, piece by piece, checked against th… |
| [flint63-code/gitdesk-windows](https://github.com/flint63-code/gitdesk-windows) | 1425 | 862 | +517 | 1.7 | — | gitdesk windows · flint63-code gitdesk windows | Free open-source Git GUI client for Windows with visual comm… |
| [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 3189 | 802 | +819 | 4 | [236](https://news.ycombinator.com/item?id=50648365) | llm asm · alesha-pro llm asm · alexey llm asm | Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB)… |

「怎么搜它」拿去小红书、B站、抖音搜一下，看中文区有没有人写过。

## 一、GitHub：新、还不太火、有势头

| # | 分 | 判断 | 仓库 | 语言 | star | 比上次 | 近 7 天 | 前 7 天 | 近 14 天走势 | 天数 | HN 最高分 | 疑点 |
| ---: | ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- | ---: | ---: | --- |
| 1 | 90.5 | 🟢 窗口内 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) | TypeScript | 2508 | +412 | +1881 | +627 | `··▁▁▃▂▆▄█▄▄▅▇·` | 10 | — | — |
| 2 | 90.1 | 🟢 窗口内 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) | Python | 2743 | +101 | +1822 | +921 | `▁▁▁▁▁▁█▆▄▄▂▂▂·` | 12 | [1](https://news.ycombinator.com/item?id=50655803) | — |
| 3 | 89.8 | 🟢 窗口内 | [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) | Rust | 1818 | +127 | +1772 | +46 | `······▂▄█▅▄▃▂·` | 6 | — | — |
| 4 | 89.8 | 🟢 窗口内 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) | TypeScript | 1994 | +175 | +1771 | +223 | `·····▁▄▅▇▇█▅▄·` | 7 | — | — |
| 5 | 88.7 | 🟢 窗口内 | [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) | Rust | 1620 | +232 | +1620 | +0 | `········▄▂▆█▄·` | 4 | — | — |
| 6 | 85.2 | 🟢 窗口内 | [xikhar/papercraft](https://github.com/xikhar/papercraft) | JavaScript | 1493 | +462 | +1209 | +284 | `····▁▂▄▄▃▂▃▄█·` | 8 | — | — |
| 7 | 78.9 | 🟢 窗口内 | [chanke17/KuroCat](https://github.com/chanke17/KuroCat) | C++ | 828 | +48 | +713 | +115 | `······▆█▇▇▅▄▃·` | 6 | — | — |
| 8 | 78.5 | 🟢 窗口内 | [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) | Rust | 859 | +19 | +694 | +165 | `······▄█▃▃▂▂▁·` | 6 | — | — |
| 9 | 77.6 | 🟢 窗口内 | [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) | HTML | 885 | +35 | +640 | +245 | `·····▁▅█▃▂▂▂▂·` | 7 | — | — |
| 10 | 77.3 | 🟢 窗口内 | [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | HTML | 1163 | +57 | +626 | +537 | `····██▆▇▅▅▄▃▃·` | 8 | — | — |
| 11 | 68.4 | 🟡 在降温 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill) | Python | 2932 | +41 | +930 | +2002 | `▆█▃▂▂▆▄▅▄▂▂▂▁·` | 12 | — | — |
| 12 | 61.5 | 🟡 在降温 | [Lemxy/WinRust](https://github.com/Lemxy/WinRust) | Rust | 1740 | +29 | +467 | +1273 | `·▃▂█▇▅▇▄▃▃▃▂▂·` | 11 | — | — |
| 13 | 52.7 | 🟡 在降温 | [DIYgod/pinky](https://github.com/DIYgod/pinky) | Go | 2874 | +30 | +193 | +444 | `▆█▇▆▅▄▄▄▄▂▄▃▃·` | 22 | — | — |
| 14 | 43.8 | 🔵 已被发现 | [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) | Python | 1475 | +589 | +1475 | +0 | `··········▇▇█·` | 2 | [247](https://news.ycombinator.com/item?id=50658191) | — |
| 15 | 42.6 | 🔴 先核对 | [zortos293/XSEmu](https://github.com/zortos293/XSEmu) | Rust | 1205 | +266 | +1205 | +0 | `··········█▃▄·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 16 | 40.4 | 🆕 🔴 先核对 | [sol1560/Captae](https://github.com/sol1560/Captae) | Rust | 834 | — | +834 | +0 | `···········▁█·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 17 | 39.7 | 🆕 🔴 先核对 | [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) | Rust | 742 | — | +743 | +0 | `···········▁█·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 18 | 39.6 | 🆕 🔴 先核对 | [dazacode/vilauncher](https://github.com/dazacode/vilauncher) | Rust | 729 | +305 | +729 | +0 | `··········▁█▆·` | 2 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 19 | 38.3 | 🔴 先核对 | [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) | Python | 587 | +67 | +587 | +0 | `·········▂█▅▃·` | 4 | — | 一天进了一半以上的 star，但 HN 上没火过 |
| 20 | 38.3 | 🔴 先核对 | [ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida) | Rust | 586 | +28 | +586 | +0 | `·······▂█▂▂▂▂·` | 5 | — | 一天进了一半以上的 star，但 HN 上没火过 |

## 二、趋势信号

单个项目火不火是抽奖；**一个方向在短时间里冒出好几个项目**，本身就是信号。适合写成「这个月最值得装的 N 个 xxx」。

**按搜索关键词**：最近 30 天新建、star 在区间内的仓库一共有多少个

| 关键词 | GitHub 上总数 | 本批取到 | 取到的 star 合计 | 代表项目 |
| --- | ---: | ---: | ---: | --- |
| `agent` | 1041 | 30 | 40963 | [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram)、[sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky) |
| `rust` | 232 | 30 | 30284 | [Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `mcp` | 199 | 30 | 30525 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[atuizz/posewear](https://github.com/atuizz/posewear) |
| `local-first` | 62 | 30 | 8479 | [Ciao1019/ArcMD](https://github.com/Ciao1019/ArcMD)、[JimLiu/open-artifact](https://github.com/JimLiu/open-artifact)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |

**按 GitHub topic**：全部候选里 ≥ 2 个仓库共用的 topic（去掉搜索关键词本身）

| topic | 仓库数 | star 合计 | 代表项目 |
| --- | ---: | ---: | --- |
| `claude-code` | 27 | 32497 | [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram)、[sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[DIYgod/pinky](https://github.com/DIYgod/pinky) |
| `windows` | 22 | 20356 | [Renly1994/xiaotang-daozai](https://github.com/Renly1994/xiaotang-daozai)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) |
| `codex` | 20 | 19559 | [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)、[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) |
| `ai-agents` | 18 | 18660 | [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat) |
| `mcp-server` | 18 | 14580 | [DIYgod/pinky](https://github.com/DIYgod/pinky)、[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) |
| `llm` | 13 | 15732 | [sybil-solutions/inference-optimisation-skill](https://github.com/sybil-solutions/inference-optimisation-skill)、[pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki) |
| `macos` | 13 | 9236 | [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)、[simpsoka/zigzag](https://github.com/simpsoka/zigzag)、[gelenmedya/rustyfiles](https://github.com/gelenmedya/rustyfiles) |
| `model-context-protocol` | 12 | 10586 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[JosssphZhou/poki](https://github.com/JosssphZhou/poki)、[simpsoka/zigzag](https://github.com/simpsoka/zigzag) |
| `agent-skills` | 11 | 12332 | [caru-ini/stack-diagram](https://github.com/caru-ini/stack-diagram)、[kubai087/kubai-icons](https://github.com/kubai087/kubai-icons)、[Dodaios/ste80-humanizer](https://github.com/Dodaios/ste80-humanizer) |
| `developer-tools` | 9 | 5856 | [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)、[alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[devvmhq/devvm](https://github.com/devvmhq/devvm) |
| `3d-modeling` | 9 | 4230 | [credoksopho1984/blender-ai-copilot-studio](https://github.com/credoksopho1984/blender-ai-copilot-studio)、[tiobeharxi1987/blender-ai-copilot-flow](https://github.com/tiobeharxi1987/blender-ai-copilot-flow)、[Doug-218/blender-ai-copilot-forge](https://github.com/Doug-218/blender-ai-copilot-forge) |
| `typescript` | 9 | 4200 | [alexeyw/lot-map](https://github.com/alexeyw/lot-map)、[meshy-dev/ThreeRT](https://github.com/meshy-dev/ThreeRT)、[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot) |

**语言分布**：Rust 30 · TypeScript 23 · Python 21 · JavaScript 7 · HTML 5 · Go 4 · C++ 1 · Dart 1

## 三、逐个看

分数最高的 10 个，写之前该知道的都在这里。

### 1. [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) · 🟢 窗口内 · 90.5 分

> Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2508 | +1881 | +627 | 131 | 31 | TypeScript | MIT | 11-19（10 天前） | 今天 |

- **近 14 天每天新增**：`··▁▁▃▂▆▄█▄▄▅▇·` 0 0 5 34 166 52 370 195 503 250 219 318 396 0
- **势头**：比前 7 天快 3.0 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agent` `ai-coding` `antigravity` `antigravity-cli` `antigravity-ide` `antigravity-plugins` `coding-agent` `context-optimization` `developer-productivity` `developer-tools` `gemini` `google-antigravity` `latency-optimization` `mcp` `mcp-plugin` `mcp-server` `model-context-protocol` `performance` `plugin` `token-optimization`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 2. [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) · 🟢 窗口内 · 90.1 分

> 20 AI testers on 20 different phones, in parallel, on GitHub's free runners: Claude Code agents on iOS Simulators and Android emulators that find broken flows, translation, layout and accessibility bugs

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 2743 | +1822 | +921 | 284 | 7 | Python | MIT | 11-16（12 天前） | 今天 |

- **近 14 天每天新增**：`▁▁▁▁▁▁█▆▄▄▂▂▂·` 17 14 11 4 3 8 864 658 391 419 155 98 101 0
- **势头**：比前 7 天快 2.0 倍，在加速
- **HN**：发过 1 次，最高 1 分（[讨论](https://news.ycombinator.com/item?id=50655803)）
- **topics**：`accessibility-testing` `ai-agents` `ai-testing` `android` `android-emulator` `claude` `claude-code` `e2e-testing` `exploratory-testing` `expo` `flutter` `github-actions` `ios` `ios-simulator` `llm` `mobile-testing` `qa` `react-native` `test-automation` `ui-testing`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 3. [Avaneesh-Inamdar/Stream-Tube-Desktop](https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop) · 🟢 窗口内 · 89.8 分

> Native YouTube client for Windows in Rust, with SponsorBlock, DeArrow and Return YouTube Dislike built in

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1818 | +1772 | +46 | 174 | 62 | Rust | MIT | 11-22（6 天前） | 今天 |

- **近 14 天每天新增**：`······▂▄█▅▄▃▂·` 0 0 0 0 0 0 46 288 631 336 254 136 127 0
- **势头**：比前 7 天快 38.5 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`dearrow` `desktop-app` `gpui` `mpv` `rust` `sponsorblock` `windows` `youtube` `youtube-client`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 4. [qianyiai/KuroCat](https://github.com/qianyiai/KuroCat) · 🟢 窗口内 · 89.8 分

> KuroCat — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android) 开源3D桌面打字小黑猫

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1994 | +1771 | +223 | 281 | 62 | TypeScript | MIT | 11-21（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▄▅▇▇█▅▄·` 0 0 0 0 0 18 205 234 330 383 420 233 171 0
- **势头**：比前 7 天快 7.9 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`3d` `ai-companion` `android` `bongo-cat` `bongocat` `claude-code` `codex` `cross-platform` `desktop-pet` `keyboard-visualizer` `kurocat` `linux` `macos` `mcp` `obs-studio` `open-source` `rust` `tauri` `typing-cat` `windows`
- **主页**：<https://kurocat.org>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 5. [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort) · 🟢 窗口内 · 88.7 分

> Native PC port layer for an Xbox Series X|S title: the game's x64 code runs on your CPU and its RDNA2 GPU code is recompiled for your graphics card. Bring your own files.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1620 | +1620 | +0 | 226 | 6 | Rust | — | 11-24（4 天前） | 今天 |

- **近 14 天每天新增**：`········▄▂▆█▄·` 0 0 0 0 0 0 0 0 279 78 406 627 230 0
- **势头**：刚发布一周内
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`amd` `compatibility-layer` `d3d12` `directx12` `dxil` `game-port` `native-port` `nvidia` `pc-port` `rust` `shader-recompiler` `shader-translation` `victory` `windows` `xbox` `xbox-series-s` `xbox-series-x`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 6. [xikhar/papercraft](https://github.com/xikhar/papercraft) · 🟢 窗口内 · 85.2 分

> Agent skill to build games, interactive scenes, web pages and animations in a handcrafted pop-up papercraft style

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1493 | +1209 | +284 | 139 | 2 | JavaScript | MIT | 11-21（8 天前） | 1 天前 |

- **近 14 天每天新增**：`····▁▂▄▄▃▂▃▄█·` 0 0 0 0 28 84 172 219 137 93 122 193 445 0
- **势头**：比前 7 天快 4.3 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 7. [chanke17/KuroCat](https://github.com/chanke17/KuroCat) · 🟢 窗口内 · 78.9 分

> KuroCat — Free open-source native desktop cat pet & OBS overlay (Bongo Cat alternative, Swift/C++, 802 KB)｜开源免费原生桌面萌猫（全平台 macOS·Win·Linux·UOS / 2.5D转头捕猎 / 数位板 / OBS透明绿幕 / 在线皮肤工坊 / 零按键上传）

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 828 | +713 | +115 | 90 | 23 | C++ | MIT | 11-23（6 天前） | 今天 |

- **近 14 天每天新增**：`······▆█▇▇▅▄▃·` 0 0 0 0 0 0 115 178 159 158 108 67 43 0
- **势头**：比前 7 天快 6.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`bongo-cat` `bongo-cat-alternative` `cpp` `desktop-companion` `desktop-pet` `drawing-tablet` `kurocat` `linux` `macos` `mcp` `mcp-server` `native-app` `obs` `obs-overlay` `open-source` `streamer-tools` `swift` `uos` `vtuber` `windows`
- **主页**：<https://kurocat.cc/>
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 8. [erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything) · 🟢 窗口内 · 78.5 分

> Find the holes before someone else does. A fast, 100% Rust vulnerability scanner: XSS, SQL injection, leaked secrets, dependency CVEs and AI agent setups.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 859 | +694 | +165 | 102 | 8 | Rust | MIT | 11-22（6 天前） | 今天 |

- **近 14 天每天新增**：`······▄█▃▃▂▂▁·` 0 0 0 0 0 0 165 369 113 89 63 39 21 0
- **势头**：比前 7 天快 4.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`ai-agents` `claude-code` `claude-code-plugin` `cli` `codex` `cursor` `devsecops` `mcp` `osv` `owasp` `rust` `sast` `secret-scanning` `secrets` `security` `security-scanner` `sql-injection` `vulnerability` `vulnerability-scanner` `xss`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 9. [Ahmet-Dedeler/awesome-gta6-reverse-engineering](https://github.com/Ahmet-Dedeler/awesome-gta6-reverse-engineering) · 🟢 窗口内 · 77.6 分

> Curated list of open-source GTA VI (GTA 6) reverse engineering tools, RAGE 9 / RPF9 archive explorers, TTPF texture & ADAT/AWC audio decoders, format docs, and Xbox Series / PS5 translation layers.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 885 | +640 | +245 | 55 | 3 | HTML | — | 11-21（7 天前） | 今天 |

- **近 14 天每天新增**：`·····▁▅█▃▂▂▂▂·` 0 0 0 0 0 24 221 364 82 53 52 52 37 0
- **势头**：比前 7 天快 2.6 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`awesome` `awesome-list` `game-preservation` `grand-theft-auto-vi` `gta-6` `gta-vi` `gta6` `gtavi` `modding` `rage9` `rdna2` `recompilation` `reverse-engineering` `rpf9` `rust` `scarlett` `ttpf` `xbox-series`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

### 10. [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) · 🟢 窗口内 · 77.3 分

> Agent skill: turn four pixel art views into fake-3D sprites you can spin. Works with Claude Code, Codex, Cursor, OpenCode, Gemini CLI, Pi.

| star | 近 7 天 | 前 7 天 | fork | issue | 语言 | 许可 | 创建 | 最近提交 |
| ---: | ---: | ---: | ---: | ---: | --- | --- | --- | --- |
| 1163 | +626 | +537 | 92 | 0 | HTML | MIT | 11-20（8 天前） | 今天 |

- **近 14 天每天新增**：`····██▆▇▅▅▄▃▃·` 0 0 0 0 198 201 138 166 129 129 89 55 58 0
- **势头**：比前 7 天快 1.2 倍，在加速
- **HN**：还没人发过，你可能是最早写它的
- **topics**：`agent-skills` `claude-code` `codex` `cursor` `fake-3d` `gamedev` `pixel-art` `sprite-stacking` `voxel`
- **判断**：还在加速、HN 上没人发过、没有疑点。值得当天在容器里装一下试试。

## 四、需要人工核对

拿不到 star 名单以后只能看形状，下面这些**只是提醒你人工看一眼，不是结论**。也可能是被大号转了才一天爆发，或者作者真的在两天里发了一组项目。

- [zortos293/XSEmu](https://github.com/zortos293/XSEmu) — 一天进了一半以上的 star，但 HN 上没火过
- [sol1560/Captae](https://github.com/sol1560/Captae) — 一天进了一半以上的 star，但 HN 上没火过
- [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) — 一天进了一半以上的 star，但 HN 上没火过
- [dazacode/vilauncher](https://github.com/dazacode/vilauncher) — 一天进了一半以上的 star，但 HN 上没火过
- [stellarr-studio/kelvaroq](https://github.com/stellarr-studio/kelvaroq) — 一天进了一半以上的 star，但 HN 上没火过
- [ProjectLeonidaL/leonida](https://github.com/ProjectLeonidaL/leonida) — 一天进了一半以上的 star，但 HN 上没火过

核对时看：issue 和讨论是不是真人、作者有没有历史、README 是不是 AI 堆出来的。**有些刷星仓库本身就是恶意软件，只在容器或虚拟机里跑。**

## 五、Show HN

最近 7 天 50 分以上，按分数排。适合找「好玩」类选题。

| 分 | 评论 | 标题 | 讨论 |
| ---: | ---: | --- | --- |
| 423 | 146 | [Show HN: bouncemarket – a live prediction market game for a bouncing ball](https://bouncemarket.minhanhday.com/) | [HN](https://news.ycombinator.com/item?id=50667726) |
| 416 | 124 | [Show HN: I made a tiny live replica of SFO](https://tinysfo.com/) | [HN](https://news.ycombinator.com/item?id=50681616) |
| 362 | 90 | [Show HN: I built a game where you are an LLM's subagent](https://github.com/gulivan/worker755) | [HN](https://news.ycombinator.com/item?id=50599762) |
| 358 | 80 | [Show HN: Old Nvidia and ATI tech demos, running again in the browser](https://gpu-demo-gallery.pages.dev/) | [HN](https://news.ycombinator.com/item?id=50638503) |
| 311 | 118 | [Show HN: I wrote an entire Vim manual over 4 years](http://themouseless.dev/vim/) | [HN](https://news.ycombinator.com/item?id=50655868) |
| 247 | 55 | [Show HN: Fuck_data_brokers.py](https://github.com/gary23w/f-ck_data_brokers) | [HN](https://news.ycombinator.com/item?id=50658191) |
| 171 | 48 | [Show HN: DragDropMath – Learn math by feel](https://dragdropmath.com/) | [HN](https://news.ycombinator.com/item?id=50669673) |
| 167 | 66 | [Show HN: Luciole Mono – terminal font designed for legibility](https://scriptor-pro.github.io/luciole-mono/) | [HN](https://news.ycombinator.com/item?id=50677091) |
| 153 | 34 | [Show HN: Three Linux VMs in a browser tab, each running a different browser](https://michidk.github.io/sidebyside/) | [HN](https://news.ycombinator.com/item?id=50656036) |
| 151 | 31 | [Show HN: Synth Patch Hero](https://swarkentin.github.io/synth-patch-hero/) | [HN](https://news.ycombinator.com/item?id=50623232) |
| 136 | 14 | [Show HN: An agent skill that optimizes code with falsifiable hypotheses](https://chszlab.github.io/AgenticAlgorithmEngineering/) | [HN](https://news.ycombinator.com/item?id=50611593) |
| 125 | 69 | [Show HN: Olumino, a Markdown notes and spaced repetition app](https://olumino.app) | [HN](https://news.ycombinator.com/item?id=50651099) |
| 114 | 100 | [Show HN: Analysis of Hacker News predictions since 2008](https://hnpredictions.com/) | [HN](https://news.ycombinator.com/item?id=50633531) |
| 111 | 22 | [Show HN: Mason – A lightweight Postgres read-replica, built on columnar storage](https://masondata.ai/) | [HN](https://news.ycombinator.com/item?id=50630294) |
| 95 | 13 | [Show HN: Archive95, an independent archive of the early web](https://archive95.net/) | [HN](https://news.ycombinator.com/item?id=50682132) |
| 87 | 30 | [Show HN: I restored Palm's last device, and brought its OS to other platforms](https://www.webosarchive.org/pivot/2026/11/27/the-story-so-far/) | [HN](https://news.ycombinator.com/item?id=50667452) |
| 68 | 13 | [Show HN: Peat, a fork of Neon's serverless Postgres, on Postgres 18 and 19](https://github.com/Zabaca/peat) | [HN](https://news.ycombinator.com/item?id=50682897) |
| 64 | 21 | [Show HN: SimDrop – Running iOS simulators in the macOS Finder sidebar](https://github.com/rxliuli/sim-drop) | [HN](https://news.ycombinator.com/item?id=50657070) |
| 62 | 15 | [Show HN: Getting 101 tok/s from Inkling 2 Mini in vLLM on one GB10](https://runtimenotes.com/blog/getting-101-tok-s-from-inkling-2-mini-in-vllm-on-one-gb10/) | [HN](https://news.ycombinator.com/item?id=50670443) |
| 58 | 8 | [Show HN: Turned a $5 AliExpress clock into a desk Clawd pet(+usage)](https://github.com/click6067-ship-it/token-tv) | [HN](https://news.ycombinator.com/item?id=50642300) |

## 六、Hugging Face 热门论文

💡 = 带代码、但代码 star 还不到 1000：论文热度高、代码还冷，是「前沿技术」类选题的好来源。

| 赞 | 论文 | 一句话 | 代码 |
| ---: | --- | --- | --- |
| 21 | [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://huggingface.co/papers/2604.05018) | PaperOrchestra is a multi-agent framework that converts unstructured research materials into complete LaTeX manuscripts with literature synt… | [google-research/paper-orchestra](https://github.com/google-research/paper-orchestra) 6761★ |
| 74 | [Harness^2: Recursive Agent Harnessing for an Open World](https://huggingface.co/papers/2610.14224) | Harness² improves agent execution harnesses through recursive task-level refinement and continual harness-level learning, boosting performan… | [google-research/harness2](https://github.com/google-research/harness2) 25532★ |
| 113 | [Unlimited OCR Works](https://huggingface.co/papers/2606.23050) | Unlimited OCR introduces Reference Sliding Window Attention to eliminate growing memory consumption during long-sequence OCR tasks, enabling… | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) 32915★ |
| 171 | [InCoder-32B: Code Foundation Model for Industrial Scenarios](https://huggingface.co/papers/2603.16790) | InCoder-32B is a 32-billion-parameter code model trained on industrial datasets with extended context length and execution verification to i… | 💡 [CSJianYang/Industrial-Coder](https://github.com/CSJianYang/Industrial-Coder) 925★ |
| 169 | [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://huggingface.co/papers/2412.20138) | A multi-agent framework using large language models for stock trading simulates real-world trading firms, improving performance metrics like… | [tauricresearch/tradingagents](https://github.com/tauricresearch/tradingagents) 124055★ |
| 114 | [OS-Omni: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms](https://huggingface.co/papers/2611.34232) | A live cross-platform benchmark evaluates computer-using agents on long-horizon workflows across Windows, Ubuntu, macOS, iOS, Android, and W… | 💡 [OS-Copilot/OS-Omni](https://github.com/OS-Copilot/OS-Omni) 111★ |
| 78 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://huggingface.co/papers/2309.06180) | PagedAttention algorithm and vLLM system enhance the throughput of large language models by efficiently managing memory and reducing waste i… | [vllm-project/vllm](https://github.com/vllm-project/vllm) 86094★ |
| 87 | [OpenDevin: An Open Platform for AI Software Developers as Generalist Agents](https://huggingface.co/papers/2407.16741) | OpenDevin is a platform for developing AI agents that interact with the world by writing code, using command lines, and browsing the web, wi… | [opendevin/opendevin](https://github.com/opendevin/opendevin) 94523★ |
| 158 | [ARIS: Autonomous Research via Adversarial Multi-Agent Collaboration](https://huggingface.co/papers/2605.03042) | ARIS is an open-source research harness that uses cross-model adversarial collaboration to ensure reliable long-term research outcomes throu… | [wanshuiyin/Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep) 20050★ |
| 171 | [Gamer: A Generalist Vision-Language-Action Foundation Model for Long-Horizon Real-Time Game Agent](https://huggingface.co/papers/2611.18397) | Gamer is a generalist agent framework that integrates perception, memory, and multi-step reasoning, trained through continued pre-training,… | [RainBowLuoCS/Gamer](https://github.com/RainBowLuoCS/Gamer) 1658★ |
| 41 | [Depth Pro 2: Sharp and Temporally Consistent Metric Monocular Depth](https://huggingface.co/papers/2611.26603) | A single scalable network estimates dense metric depth for images and video at native resolution, jointly improving metric accuracy, boundar… | 💡 [apple-aiml-research/ml-depth-pro-2](https://github.com/apple-aiml-research/ml-depth-pro-2) 817★ |
| 28 | [PaddleOCR-VL-1.6: Expanding the Frontier of Document Parsing with Under-Optimized Region Refinement…](https://huggingface.co/papers/2606.03264) | PaddleOCR-VL-1.6 enhances document parsing performance through targeted data optimization and progressive post-training techniques, achievin… | [PaddlePaddle/PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) 93433★ |
| 38 | [Very Large-Scale Multi-Agent Simulation in AgentScope](https://huggingface.co/papers/2407.17789) | Enhancements to the AgentScope platform improve scalability, efficiency, and ease of use for large-scale multi-agent simulations through dis… | [modelscope/agentscope](https://github.com/modelscope/agentscope) 36859★ |
| 72 | [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://huggingface.co/papers/2508.16279) | AgentScope enhances agentic applications by providing flexible tool-based interactions, unified interfaces, and advanced infrastructure base… | [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) 36859★ |
| 21 | [TokenEconomizer: Experience-Driven Black-Box Cost Control for Coding Agents](https://huggingface.co/papers/2610.22732) | TokenEconomizer reduces recurring token costs of coding agents across sequential real-world tasks by pruning irrelevant tools, injecting mic… | [microsoft/TokenEconomizer](https://github.com/microsoft/TokenEconomizer) 8205★ |
| 184 | [MinerU2.5: A Decoupled Vision-Language Model for Efficient High-Resolution Document Parsing](https://huggingface.co/papers/2509.22186) | MinerU2.5, a 1.2B-parameter document parsing vision-language model, achieves state-of-the-art recognition accuracy with computational effici… | [opendatalab/MinerU](https://github.com/opendatalab/MinerU) 84474★ |
| 40 | [Geometric Context Transformer for Streaming 3D Reconstruction](https://huggingface.co/papers/2604.14141) | LingBot-Map is a feed-forward 3D foundation model that reconstructs scenes from video streams using a geometric context transformer architec… | [robbyant/lingbot-map](https://github.com/robbyant/lingbot-map) 19221★ |
| 24 | [Instruction-Following Evaluation for Large Language Models](https://huggingface.co/papers/2311.07911) | Instruction-Following Eval (IFEval) provides a standardized benchmark for evaluating Large Language Models' ability to follow natural langua… | [google-research/google-research](https://github.com/google-research/google-research) 39580★ |
| 178 | [SmolDocling: An ultra-compact vision-language model for end-to-end multi-modal document conversion](https://huggingface.co/papers/2503.11576) | SmolDocling is a compact vision-language model that performs end-to-end document conversion with robust performance across various document… | [docling-project/docling](https://github.com/docling-project/docling) 71181★ |
| 132 | [Has GPT-6-Astra Achieved Embodied Intelligence?](https://huggingface.co/papers/2610.22471) | GPT-6-Astra achieves high performance across diverse robotic tasks via in-context learning, yet real-world deployment reveals gaps in demons… | [OpenSenseNova/SenseNova-RoboRSI](https://github.com/OpenSenseNova/SenseNova-RoboRSI) 1166★ |

## Hugging Face 新上热门的模型

上次不在热门榜、这次进了前 50 的模型；量化版、微调版归到同一个名字下。模型先上榜，围绕它的工具和教程通常几天后才出来。

| 名次 | 模型 | 任务 | ♥ | 版本数 |
| ---: | --- | --- | ---: | ---: |
| 38 | [qwen3.8 flash next](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF) | image-text-to-text | 1999 | 1 |
| 45 | [indextts 2](https://huggingface.co/mlx-community/IndexTTS-2-fp16) | text-to-speech | 70 | 1 |

## 七、Lobsters 热门

偏硬核的技术话题。

| 分 | 评论 | 标题 | 标签 | 讨论 |
| ---: | ---: | --- | --- | --- |
| 40 | 4 | [Knuth: Moratorium on Bug Reports](https://www-cs-faculty.stanford.edu/~knuth/moratorium.html) | `art` | [讨论](https://lobste.rs/s/xkvuyy/knuth_moratorium_on_bug_reports) |
| 49 | 21 | [Atari Homebrew Awards Cancelled](https://forums.atariage.com/topic/394894-atari-homebrew-awards-cancelled/) | `games` `retrocomputing` | [讨论](https://lobste.rs/s/3dinjq/atari_homebrew_awards_cancelled) |
| 10 | 2 | [BugStage - Git web server and discussions board for single-maintainers](https://bugstage.dev) | `vcs` | [讨论](https://lobste.rs/s/eri4yk/bugstage_git_web_server_discussions) |
| 35 | 26 | [So, I rewrote my game in C3](https://www.madrigalgames.com/blog/so-i-rewrote-my-game-in-c3/) | `games` `zig` | [讨论](https://lobste.rs/s/8djplv/so_i_rewrote_my_game_c3) |
| 8 | 4 | [Native regions: a borrow-checked sublanguage inside Clojure](https://yogthos.net/posts/2026-11-28-native-regions.html) | `clojure` `programming` | [讨论](https://lobste.rs/s/vx6ovd/native_regions_borrow_checked) |
| 5 | 1 | [How I came to write THAT paper with Leslie Lamport](https://lawrencecpaulson.github.io/2026/08/21/Lamport.html) | `formalmethods` `plt` | [讨论](https://lobste.rs/s/h1pcxa/how_i_came_write_paper_with_leslie_lamport) |
| 22 | 3 | [Optimistic Update vs. Immediate Intent](https://romshark.github.io/ux-immediate-intent/) | `web` | [讨论](https://lobste.rs/s/brcqm7/optimistic_update_vs_immediate_intent) |
| 10 | 1 | [Memory Tagging Extension (MTE) exploit mitigation for Mastodon](https://yawn.net/blog/mte-for-mastodon/) | `security` | [讨论](https://lobste.rs/s/r2bzy3/memory_tagging_extension_mte_exploit) |
| 41 | 10 | [A story about Minecraft, Bukkit, and the GPL (2020)](https://jwheel.org/blog/2020/04/open-source-minecraft-bukkit-gpl/) | `culture` | [讨论](https://lobste.rs/s/rfgkyl/story_about_minecraft_bukkit_gpl_2020) |
| 5 | 0 | [Verified Garbage: An experimental formally verified cryptography library](https://verified-garbage.dev/posts/announcing-verified-garbage/) | `assembly` `cryptography` `formalmethods` | [讨论](https://lobste.rs/s/jmjpzz/verified_garbage_experimental_formally) |
| 85 | 29 | [Hard Drive pricing has gotten bad](https://blog.ktz.me/black-friday-hard-drive-prices-are-messed-up/) | `hardware` | [讨论](https://lobste.rs/s/96gu7o/hard_drive_pricing_has_gotten_bad) |
| 52 | 22 | [Why optimistic updates are corrosive](https://datastar-instant-intent.ndyg.cross.stream/corrosive/) | `web` | [讨论](https://lobste.rs/s/amjski/why_optimistic_updates_are_corrosive) |
| 60 | 18 | [Objections to .php application being published on ICANN site](https://pub.roddie.digital/3n3aavxi6hc2g) | `web` | [讨论](https://lobste.rs/s/d0phlt/objections_php_application_being) |
| 8 | 0 | [Rotating bios in Matrix](https://nexy.blog/2026/11/13/which-bio/) | `programming` | [讨论](https://lobste.rs/s/lxwds4/rotating_bios_matrix) |
| 11 | 0 | [Spotify September Outage: What we learnt](https://engineering.atspotify.com/2026/11/september-29-outage-incident-report-what-we-learnt) | `devops` | [讨论](https://lobste.rs/s/tz1uyv/spotify_september_outage_what_we_learnt) |
| 1 | 0 | [So You Want to Build a Mainstream Formally Verifiable Language](https://danilafe.com/blog/verifiable_language/) | `plt` | [讨论](https://lobste.rs/s/rybx0k/so_you_want_build_mainstream_formally) |
| 5 | 0 | [Subset Park: Shorthands](https://blog.zdsmith.com/series/shorthands.html) | `performance` | [讨论](https://lobste.rs/s/vvfww6/subset_park_shorthands) |
| 5 | 1 | [Classic Shift Ciphers with lens and finite-typelits](https://jackkelly.name/blog/archives/2026/11/26/classic_shift_ciphers_with_lens_and_finite-typelits/index.html) | `haskell` | [讨论](https://lobste.rs/s/obmxh1/classic_shift_ciphers_with_lens_finite) |
| 4 | 0 | [Odin's #soa Compared With ISPC](https://odin-lang.org/news/soa-and-ispc/) | `compilers` `performance` | [讨论](https://lobste.rs/s/k0bkyg/odin_s_soa_compared_with_ispc) |
| 66 | 2 | [The State of Allocators in 2026 - Finally Stabilised](https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/) | `rust` | [讨论](https://lobste.rs/s/u746hs/state_allocators_2026_finally) |

## 复盘：14 天前报的，后来怎么样

起来了 = 之后 star 翻倍且多了 500 以上，或者之后上了 HN 100 分。比 HN 早 = HN 那一帖比雷达晚几天。用来看哪种判断靠得住。

**最近 60 天**（还有 120 个没到 14 天）

| 当初的判断 | 复盘了 | 起来了 | 命中率 | 比 HN 早（中位数） |
| --- | ---: | ---: | ---: | ---: |
| 🚀 爆发 | 84 | 59 | 70% | — |
| 🔴 先核对 | 45 | 27 | 60% | 0 天 |
| 🟡 在降温 | 6 | 0 | 0% | — |
| 🔵 已被发现 | 5 | 3 | 60% | — |
| 💤 不活跃 | 1 | 0 | 0% | — |
| 🟢 窗口内 | 27 | 12 | 44% | 0 天 |

**今天复盘的**

| 仓库 | 第一次报 | 当初 | 那时 star | 现在 | HN 最高分 | 结论 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| [Outpostkrewhirl86/Capri-AI](https://github.com/Outpostkrewhirl86/Capri-AI) | 2026-11-15 | 🔴 先核对 | 345 | 0 | 0 | 仓库没了 |
| [Topkiflare74/ai--manus2.0](https://github.com/Topkiflare74/ai--manus2.0) | 2026-11-15 | 🚀 爆发 | 678 | 0 | 0 | 仓库没了 |
| [TrapAccountant/GitHub-Copilot-app](https://github.com/TrapAccountant/GitHub-Copilot-app) | 2026-11-15 | 🚀 爆发 | 670 | 0 | 0 | 仓库没了 |
| [Trapbraneedle/IPTV_Player_2.0](https://github.com/Trapbraneedle/IPTV_Player_2.0) | 2026-11-15 | 🚀 爆发 | 666 | 0 | 0 | 仓库没了 |
| [TurquoiseDetective/IPTV_Player_2.0](https://github.com/TurquoiseDetective/IPTV_Player_2.0) | 2026-11-15 | 🚀 爆发 | 669 | 0 | 0 | 仓库没了 |
| [WarriorRemember/IPTV_Player_2.0](https://github.com/WarriorRemember/IPTV_Player_2.0) | 2026-11-15 | 🚀 爆发 | 673 | 0 | 0 | 仓库没了 |
| [WattBeetleLearn/IPTV_Player_2.0](https://github.com/WattBeetleLearn/IPTV_Player_2.0) | 2026-11-15 | 🚀 爆发 | 667 | 0 | 0 | 仓库没了 |
| [makepad/relax](https://github.com/makepad/relax) | 2026-11-15 | 🟢 窗口内 | 549 | 688 | 0 | 没起来 |
| [topapothecarycanal/ai--manus2.0](https://github.com/topapothecarycanal/ai--manus2.0) | 2026-11-15 | 🚀 爆发 | 666 | 367 | 0 | 没起来 |
| [tornadonovicewhirl40/IPTV_Player_2.0](https://github.com/tornadonovicewhirl40/IPTV_Player_2.0) | 2026-11-15 | 🚀 爆发 | 669 | 0 | 0 | 仓库没了 |
| [trackboatwrightplan/GitHub-Copilot-app](https://github.com/trackboatwrightplan/GitHub-Copilot-app) | 2026-11-15 | 🚀 爆发 | 672 | 0 | 0 | 仓库没了 |
| [trackersnailgrip/GitHub-Copilot-app](https://github.com/trackersnailgrip/GitHub-Copilot-app) | 2026-11-15 | 🚀 爆发 | 666 | 371 | 0 | 没起来 |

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
