<div align="center">

# ⚡ Audrey's Cyber Lab · 赛博折腾实验室

**Turning idle Android phones into ~3 W Linux servers &amp; workstations, coaxing macOS onto a Panasonic laptop,<br />building local-first BYOC AI agent desktops, and shipping zero-dependency pocket games.**

*把完整 Linux 桌面与 24/7 口袋服务器塞进手机 · 给松下小本子装黑苹果 · 打造本地优先自有算力 AI 桌面 · 顺手写点单文件离线小游戏*

`🟢 Lab Status: Shipping` · `🤖 BYOC AI Agents` · `📱 Android & Linux` · `🍎 Hackintosh` · `🎮 Pocket Games`

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
vibe:     Curious tinkerer · Systems hacker · AI agent builder · Weekend game dev
now:      Oria · 光屿 (BYOC Agent Desktop) × splash-m1-turbo (M1 Max 97 tok/s Qwen4) × Omarchy Android (~3 W Pocket Server)
timeline: 2023–2024 Prompt Engineering → 2025 Private & Team R&D → 2026 Open-Source Extraction
motto: |
  "If a device has a CPU, it deserves an unreasonable OS —
   or at least a single-file game."
  # 只要有 CPU，就值得装点不讲道理的系统，或者跑一个单文件小游戏
lab_rules:
  - Zero-dependency when possible   # 能单文件搞定，绝不拉一整个宇宙的依赖
  - Evidence-first & honest caveats # 实测说话，自己红队自己的基准数据
  - Own your hardware & your data   # 盘活闲置硬件，算力与数据主权握在自己手里
```

---

## 🧪 Active Lab Benches · 正在折腾的实验台

### 📱 Bench 01 · Systems & Hardware Tinkering（跨界系统与硬件整活）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **Rootless Ubuntu 24.04 ARM64 + Sway Wayland** desktop &amp; native AI workstation (VS Code, Codex, Claude + CC Switch, Hermes, Firefox) by day; **~3 W silent 24/7 Oria Pocket Server** (built-in battery UPS, pre-bundled SSH/WayVNC/Tailscale coexisting with Clash/FlClash) by night — `v1.0.3`, verified on Android 17 Rootless (Redmi K90 Pro Max). <br><sub>*白天是免 Root 的 ARM64 Linux/AI 随身工作站，夜间化身 ~3 W 静音、自带电池 UPS 的 24/7 Oria 口袋服务器（Android 17 真机实测闭环）。*</sub> | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 Panasonic Let's Note **CF-SV9** (i5-10310U / Comet Lake) **macOS 14.7.7 Sonoma** daily-driver OpenCore 1.0.8 EFI (`v1.6.0`, **SIP enabled**): tuned circular RMI4 touchpad, USB-C DP Alt Mode (`igfxagdc=0`), S3 lid sleep &amp; custom-built **Intel SST DMIC** built-in array mic. <br><sub>*松下 CF-SV9 黑苹果日用完全体（开启 SIP、圆盘触控防误触、Type-C 一线通、合盖 S3 睡眠与自编译 Intel SST DMIC 内置阵列麦全通）。*</sub> | `OpenCore` `ACPI` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; Tahoe tools. <br><sub>*松下 CF-SV1 黑苹果工程库、BIOS IFR 提取与显卡底层硬件调研。*</sub> | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🤖 Bench 02 · AI Agent Infrastructure（AI Agent 基础设施与实验）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — *Quiet Intelligence, Always in Focus.* Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Environment** (`Oria Core` + `RPE-Harness`): 5-slot multi-engine **Workbench** ↔ persistent-heartbeat **Living Bots** (8 museum-sculpted 3D WebGL companions, Desktop Companion 2.0 `⌥ Space`), 3-tier self-owned Bot Computers (Local / Docker Linux / Android Pocket Server with 16:10 frosted-standby remote desktop), 3-Bucket Prompt Cache, Cooling-Index Context Hygiene &amp; **Bounded RSI**. <br><sub>*光随念动，静默成事：本地优先 AI 智能体桌面与自有算力（BYOC）Bot 电脑环境（多引擎工作台 × 持续心跳 3D 伴侣、三层自有算力副主机、三桶缓存与冷却索引、受控自主进化 RSI）。*</sub> | `Electron` `TypeScript` `React` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple7 (M1 Series) Metal 4 + ANE + Local MLX DFlash2 Self-Distillation** fork of Splash (`v1.8.0-m1-turbo`): pushes **Qwen4-35B-A3B (4.6-bit + Full Vision + 128K NVFP4 KV)** on a 24-core M1 Max from 26 tok/s up to **97.2 tok/s** JSON / **68.4 tok/s** code / **65–72 tok/s** in 64K live Agent sessions (`0.2s` TTFT), with custom 4-row MoE `down`, in-place narrow MMA + Split-K2, ANE prefill offload &amp; 15-min local MLX on-policy `DFlash2` trainer (`+22.2%` acceptance, 100% lossless). <br><sub>*面向 Apple M1 全系的 Metal 4 + ANE + 本地 MLX DFlash2 自蒸馏加速引擎：在 M1 Max 24 核上无损保留 4.6-bit 智商与完整视觉、128K 上下文实战稳跑 65~72 tok/s（峰值 97.2 tok/s、首字 0.2s），附带预编译 Release 与 15 分钟同源草稿自蒸馏工具链。*</sub> | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agy-mirage`**](https://github.com/Audrey-cn/agy-mirage) | 🌌 **Mirage** — Universal GenAI Gateway &amp; Capability Completion Control Deck for Antigravity / Codex / Claude (`v0.3.0` · macOS / Windows / Linux): 1:1 drag-and-drop model slots, 4-tier Web Search + live weather/body extraction, built-in `/mcp` Image Sidecar with zero-residue restore, Vision Relay, deterministic Subagent Brain Routing (`browser` / `research` / `Fast-Tier`), Thought Guard &amp; 95%–98% Prompt Cache protection. <br><sub>*全协议本地大模型网关与能力补齐控制台：三端桌面应用、4 级联网搜索、内置 MCP 生图零残留联动、视觉接力、子代理大脑分流、思考防空转与 95%+ 缓存保护。*</sub> | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ Local-first, zero-daemon verifiable execution kernel for coding agents (`v2.3.2` · 3-OS native containment): stdio MCP + local Web/CLI Approval Inbox, 7 verified contracts + SDK, **5-family 10-step long-horizon: 50/50 pass vs 24/35 native, up to −98% tokens &amp; 13× faster**. <br><sub>*面向编程 Agent 的本地优先可验证执行内核（MCP + 本地审批台、7 大内置合约、五大家族 10 步大文件长线实测 50/50 全绿、最高省 98% Token、提速 13×）。*</sub> | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: verification, adaptive context, effort routing, cache-aware cost model &amp; graded benchmarks — **evidence-first**, every metric red-teamed. <br><sub>*模型无关、证据优先的嵌入式 Agent 工具箱与基准测试。*</sub> | `Python` `LLM` `MCP` `Benchmarks` |

> 🔗 **Cross-Bench Synergy · 跨实验台联动：** [`Oria`](https://github.com/Audrey-cn/Oria)（桌面端与多智能体编排） ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android)（旧手机 ~3 W 静音 24/7 口袋服务器） + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness)（确定性独立验真内核）—— 一套 100% 自有硬件、零云端锁定的个人 Agent 基础设施。

### 🎮 Bench 03 · Pocket Games & Retro Revival（离线游戏与老游戏复活实验室）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Legacy Android Game Preservation &amp; Ultra-Low-Power Lab** (verified on Android 17 / Redmi K90 Pro Max): **XCOM: Enemy Within 1.7.0** (UE3 60/90 FPS + `FRingBuffer` NOP + LTPO/smart-idle **`9.53 W → 2.11 W`**, GLES2 CAS+ACES Post-FX, 16:9 stretch-fill, full Simplified Chinese + 717 voice subtitles, `-57%` storage, holographic UI &amp; edge-snap `DEV` panel) &amp; **Beat Da Beat 1.0.0** (zero-edit Unity IL2CPP runtime reflection debug overlay, **`2.29 W`**) — source patches only, zero third-party assets. <br><sub>*面向 Android 17 旗舰机的老手游复活与超低功耗研究库：XCOM 60 FPS 战斗实测低至 2.11 W（−78%）、CAS+ACES 滤镜、全量汉化与无损瘦身 −57%；Beat Da Beat 零改库 IL2CPP 霓虹贴边调试面板（2.29 W）。严格合规，零游戏素材入库。*</sub> | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play Live**](https://audrey-cn.github.io/indie-game-lab/) | 🎮 Zero-dependency, single-file, 100% offline browser games: **Lunar Field Station** (WebGL2 lunar exploration), **Roomba Raid** `v0.9.0` (roguelite living-room extraction) &amp; **Meowball Rush** `v0.3.0` (cel-shaded 3D kitty hamsterball). <br><sub>*单 HTML 文件即点即玩、完全离线的三款原创小游戏：月面采集站、半夜扫地机与魔女猫球。*</sub> | `HTML5` `WebGL2` `Three.js` `Single-File` |

---

## 🧭 Lab Log · 演进脉络

- **`2023 – 2024` · Prompt Engineering Research** — Deep-dive into prompt architecture, structured reasoning, and failure modes of LLM-only workflows. *(提示词工程研究与大模型能力边界探索)*
- **`2025 (since Q1)` · Private &amp; Team Engineering** — Transitioned from prompts to real systems with my team: internal AI agent infrastructure, evaluation pipelines, and cross-device prototypes. *(与团队转入私仓工程化研发：Agent 底座、评测体系与跨端原型)*
- **`2026 – Present` · Open-Source Extraction &amp; BYOC Stack** — Sanitized and open-sourced verifiable kernels (`rpe-harness`), mobile Linux workstations (`omarchy-android`), local-first agent desktops (`Oria`), hardware dossiers, and pocket games for public collaboration. *(提炼脱敏通用内核、掌上 Linux 口袋服务器与自有算力 AI 桌面，全面转向开源与实测协作)*

---

## 🛠️ Lab Toolkit · 常用装备

- **Languages:** `TypeScript` · `Python` · `C++20 / Metal 4` · `Kotlin` · `HTML5 / WebGL2` · `Shell / Zsh`
- **Playgrounds:** `Electron Desktop` · `Android (proot / chroot)` · `Linux / Wayland` · `Docker` · `Tailscale` · `macOS / OpenCore`
- **AI Stack:** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `Bounded RSI` · `Eval & Benchmarks`

---

<div align="center">
  <sub>🤝 <strong>Open Collaboration:</strong> All public repositories here actively encourage <strong>Forks, Issues, and Pull Requests</strong> — feel free to remix, build on them, report bugs, or drop a PR!</sub><br />
  <sub>所有公开仓库均热烈欢迎 <strong>Fork 二次开发、提 Issue 交流与提交 PR</strong>，欢迎一起折腾 ✨</sub>
</div>
