<div align="center">

<img src="https://github.com/Audrey-cn.png?size=128" width="84" height="84" style="border-radius: 50%;" alt="Audrey-cn" />

# ⚡ Audrey's Cyber Lab · 赛博折腾实验室

**Recompiling PS4 binaries to Android ARM64 Vulkan, turning idle phones into ~3 W Linux servers,<br />building local-first BYOC AI agent desktops, and reviving console classics in the browser &amp; pocket.**

*把 PS4 主机代码静态重编译进安卓手机 · 用旧手机搭 ~3 W 静音口袋服务器 · 打造自有算力 AI 桌面 · 用原生主机质感复活经典游戏*

<br />

[![Lab Status](https://img.shields.io/badge/Lab_Status-Shipping-10B981?style=for-the-badge)](#active-lab-benches--正在折腾的实验台)
[![PS4 AOT](https://img.shields.io/badge/PS4_→_ARM64-AOT_%2B_Turnip_Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](https://github.com/Audrey-cn/srwog-md-android)
[![BYOC Agents](https://img.shields.io/badge/BYOC-AI_Agent_Stack-6366F1?style=for-the-badge)](https://github.com/Audrey-cn/Oria)
[![Pocket Linux](https://img.shields.io/badge/~3W-Pocket_Linux_Server-0EA5E9?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/Audrey-cn/omarchy-android)
[![Game Ports](https://img.shields.io/badge/Game_Ports-4_Public_Repos-F59E0B?style=for-the-badge)](https://github.com/Audrey-cn?tab=repositories&q=game-port)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
vibe:     Systems hacker · Console AOT porter · AI agent architect · Hardware tinkerer
now:      PS4→Android ARM64 AOT (SRW OG: MD) × WebGL Console Ports × Oria BYOC Desktop × M1 Max 97 tok/s Qwen4
timeline: 2023–2024 Prompt Engineering → 2025 Private & Team R&D → 2026 Open-Source Extraction & Console Porting
motto: |
  "If a device has a CPU, it deserves an unreasonable OS —
   a PS4 AOT binary, or at least a single-file game."
  # 只要有 CPU，就值得装点不讲道理的系统、跑个主机静态重编译，或者塞一个单文件小游戏
lab_rules:
  - Zero-emulator-smell UX          # 拒绝满屏虚拟十字键，还原主机级原生质感与直触
  - Evidence-first & honest caveats # 真机实测说话，自己红队自己的基准数据
  - Own your hardware & your data   # 盘活闲置硬件，算力与数据主权握在自己手里
```

---

## 🎮 Featured Real-Hardware Captures · 近期主机移植实机直出

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp" alt="SRW OG: The Moon Dwellers Android ARM64 AOT" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">SRW OG: Moon Dwellers</a></strong><br />
      <sub>PS4 → Android ARM64 AOT · Turnip Vulkan · 14 MB APK</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/odin-sphere-port">
        <img src="https://raw.githubusercontent.com/Audrey-cn/odin-sphere-port/main/docs/showcase/01_storybook_desktop.webp" alt="Odin Sphere Leifthrasir WebGL Port" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/odin-sphere-port">Odin Sphere WebGL</a></strong><br />
      <sub>Three.js 60–120Hz · Native Vanillaware UI · 5-tap CAS</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/dqb-port">
        <img src="https://raw.githubusercontent.com/Audrey-cn/dqb-port/main/docs/showcase/00_hero_daylight_3d.webp" alt="Dragon Quest Builders WebGL Port" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/dqb-port">Dragon Quest Builders</a></strong><br />
      <sub>Three.js 60 FPS · Classic DQ Command UI · 1,018 Tests</sub>
    </td>
  </tr>
</table>

---

## 🧪 Active Lab Benches · 正在折腾的实验台

### 🎮 Bench 01 · Console Porting, AOT Recompilation & Retro Revival（主机移植、静态重编译与老游戏复活）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT Static Recompilation** (`M6.1` · BYOG Research): adapted `PS4Recomp` + `shadPS4` Vulkan with rootless **Turnip 1.4.370** dual-track ICD, 8 GiB 39-bit VA bounded arena, CPU-write vertex dirty-hash fix, seekable **Zstd-19 `.zpsarc`** + 720p hardware HEVC (`12 GB → 6.8 GB`, **14 MB** R8 APK), **`<0.1 ms` AOT Direct Touch** (3D ground-plane inverse projection + 7-wing aged steel rotary wheel), pure-C `SaveDataDialog` &amp; **5 bundled Agent Skills**. <br><sub>*无源码 PS4 主机游戏静态重编译到安卓 ARM64 真机（非 JIT 模拟器）：双轨 Turnip Vulkan、数据极限瘦身 43%、指哪点哪 0.04ms 直触、7 翼冷蓝钢轮盘与完整 5 套可复用移植 Skill。*</sub> | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **Odin Sphere Leifthrasir — WebGL / Three.js High-Clarity Port** (`v2.5.2` · BYOG Research): 100% native `Interface` rig `INPUT` tab &amp; sculpted sapphire Controls plaque, red-wax emergency heal seal, edge-protected 5-tap CAS + WebP/Opus compression &amp; 3-mode (Touch / Gamepad / Keyboard) ergonomics. <br><sub>*奥丁领域 Web 跨端复刻：100% 复用原版香草社界面骨架、蓝宝石操作面板、5-tap CAS 画质增强与零违和移动端手势交互。*</sub> | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **Dragon Quest Builders — WebGL / Three.js 60 FPS Port** (`v2.4` · BYOG Research): daylight 3D voxel rendering, single-layer parchment workbench with touch-aware keycap hiding, 290px Classic DQ deep-blue gold-frame Command Window &amp; 1,018/1,018 passing tests. <br><sub>*创世小玩家 Web 跨端复刻：60 帧体素光影、单层羊皮纸工坊与经典 DQ 深蓝金框命令窗，1,018 项单测全绿。*</sub> | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 Retro Mobile Game Revival Toolkit**: **XCOM: Enemy Within 1.7.0** (UE3 60/90 FPS + LTPO/smart-idle **`9.53 W → 2.11 W`**, GLES2 CAS+ACES, `-57%` storage, full ZH + 717 voice subtitles) &amp; **Beat Da Beat 1.0.0** (zero-edit Unity IL2CPP runtime reflection overlay, **`2.29 W`**) — source patches &amp; shared AXML/Perfetto toolkit only. <br><sub>*面向 Android 17 旗舰机的老手游复活与超低功耗工具箱：XCOM 战斗实测低至 2.11 W（−78%），Beat Da Beat 零改库 IL2CPP 反射调试面板（2.29 W），严格零游戏素材入库。*</sub> | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play Live**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 Zero-dependency, single-file, 100% offline original browser games: **Lunar Field Station** (WebGL2 lunar exploration), **Roomba Raid** `v0.9.0` (roguelite living-room extraction) &amp; **Meowball Rush** `v0.3.0` (cel-shaded 3D kitty hamsterball). <br><sub>*单 HTML 文件即点即玩、完全离线的三款原创小游戏：月面采集站、半夜扫地机与魔女猫球。*</sub> | `HTML5` `WebGL2` `Three.js` `Single-File` |

### 🤖 Bench 02 · AI Agent Infrastructure（AI Agent 基础设施与算力引擎）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — *Quiet Intelligence, Always in Focus.* Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Environment** (`Oria Core` + `RPE-Harness`): 5-slot multi-engine **Workbench** ↔ persistent-heartbeat **Living Bots** (8 museum-sculpted 3D WebGL companions, Desktop Companion 2.0 `⌥ Space`), 3-tier self-owned Bot Computers (Local / Docker Linux / Android Pocket Server), 3-Bucket Prompt Cache &amp; **Bounded RSI**. <br><sub>*光随念动，静默成事：本地优先 AI 智能体桌面与自有算力（BYOC）Bot 电脑环境（多引擎工作台 × 持续心跳 3D 伴侣、三层自有算力副主机、受控自主进化 RSI）。*</sub> | `Electron` `TypeScript` `React` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple7 (M1 Series) Metal 4 + ANE + Local MLX DFlash2 Self-Distillation** fork of Splash (`v1.8.0-m1-turbo`): pushes **Qwen4-35B-A3B (4.6-bit + Full Vision + 128K NVFP4 KV)** on a 24-core M1 Max from 26 tok/s up to **97.2 tok/s** JSON / **68.4 tok/s** code / **65–72 tok/s** in 64K live Agent sessions (`0.2s` TTFT), with custom 4-row MoE `down`, ANE prefill offload &amp; 15-min local MLX `DFlash2` trainer (`+22.2%` acceptance, 100% lossless). <br><sub>*面向 Apple M1 全系的 Metal 4 + ANE + 本地 MLX DFlash2 自蒸馏加速引擎：M1 Max 24 核 128K 上下文实战稳跑 65~72 tok/s（峰值 97.2 tok/s、首字 0.2s）。*</sub> | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage Desktop &amp; Agent Dispatch** — Universal Local Multi-Model Gateway &amp; Independent Agent Orchestrator: OpenAI / Anthropic / Gemini cross-protocol routing, 5 specialized engineering role pools, independent acceptance checks, built-in `/mcp` Image Sidecar, Vision Relay &amp; 95%+ Prompt Cache protection. <br><sub>*本地多模型网关与独立 Agent 调度中心：跨协议编排、5 大工程岗位专长派工、独立验收、内置 MCP 生图与 95%+ 缓存保护。*</sub> | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ Local-first, zero-daemon verifiable execution kernel for coding agents (`v2.3.2` · 3-OS native containment): stdio MCP + local Web/CLI Approval Inbox, 7 verified contracts + SDK, **5-family 10-step long-horizon: 50/50 pass vs 24/35 native, up to −98% tokens &amp; 13× faster**. <br><sub>*面向编程 Agent 的本地优先可验证执行内核：五大家族 10 步大文件长线实测 50/50 全绿、最高省 98% Token、提速 13×。*</sub> | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: verification, adaptive context, effort routing, cache-aware cost model &amp; graded benchmarks — **evidence-first**, every metric red-teamed. <br><sub>*模型无关、证据优先的嵌入式 Agent 工具箱与基准测试。*</sub> | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 Bench 03 · Systems & Hardware Tinkering（跨界系统与硬件整活）

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **Rootless Ubuntu 24.04 ARM64 + Sway Wayland** desktop &amp; native AI workstation (VS Code, Codex, Claude + CC Switch, Hermes, Firefox) by day; **~3 W silent 24/7 Oria Pocket Server** (built-in battery UPS, pre-bundled SSH/WayVNC/Tailscale) by night — `v1.0.3`, verified on Android 17 Rootless (Redmi K90 Pro Max). <br><sub>*白天是免 Root 的 ARM64 Linux/AI 随身工作站，夜间化身 ~3 W 静音、自带电池 UPS 的 24/7 口袋服务器。*</sub> | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 Panasonic Let's Note **CF-SV9** (i5-10310U / Comet Lake) **macOS 14.7.7 Sonoma** daily-driver OpenCore 1.0.8 EFI (`v1.6.0`, **SIP enabled**): tuned circular RMI4 touchpad, USB-C DP Alt Mode, S3 lid sleep &amp; custom-built **Intel SST DMIC** built-in array mic. <br><sub>*松下 CF-SV9 黑苹果日用完全体（开启 SIP、圆盘触控防误触、Type-C 一线通、合盖 S3 睡眠与自编译内置阵列麦全通）。*</sub> | `OpenCore` `ACPI` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; Tahoe tools. <br><sub>*松下 CF-SV1 黑苹果工程库、BIOS IFR 提取与显卡底层硬件调研。*</sub> | `Python` `OpenCore` `BIOS/IFR` `macOS` |

> 🔗 **Cross-Bench Synergy · 跨实验台联动：** [`Oria`](https://github.com/Audrey-cn/Oria)（桌面端与多智能体编排） ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android)（旧手机 ~3 W 静音口袋服务器） + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness)（确定性独立验真内核） + **5 套开源主机移植 Agent Skills**（内置于 [`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)）。

---

## 🧭 Lab Log · 演进脉络

- **`2023 – 2024` · Prompt Engineering Research** — Deep-dive into prompt architecture, structured reasoning, and failure modes of LLM-only workflows. *(提示词工程研究与大模型能力边界探索)*
- **`2025 (since Q1)` · Private &amp; Team Engineering** — Transitioned from prompts to real systems with my team: internal AI agent infrastructure, evaluation pipelines, and cross-device prototypes. *(与团队转入私仓工程化研发：Agent 底座、评测体系与跨端原型)*
- **`2026 – Present` · Open-Source Extraction, BYOC Stack &amp; Console AOT Porting** — Open-sourced verifiable agent kernels (`rpe-harness`), local-first desktops (`Oria`), mobile Linux servers (`omarchy-android`), M1 Metal 4 acceleration (`splash-m1-turbo`), and full PS4/WebGL/Android console porting research (`srwog-md-android`, `odin-sphere-port`, `dqb-port`, `retro-android-revival`). *(全面开源脱敏内核、自有算力 AI 桌面、M1 极限推理加速与跨平台主机移植方法论)*

---

## 🛠️ Lab Toolkit · 常用装备

- **Systems &amp; Graphics:** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **Apps &amp; Automation:** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **Playgrounds:** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI Stack:** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">
  <sub>🤝 <strong>Open Collaboration:</strong> All public repositories here actively encourage <strong>Forks, Issues, and Pull Requests</strong> — feel free to remix, build on them, report bugs, or drop a PR!</sub><br />
  <sub>所有公开仓库均热烈欢迎 <strong>Fork 二次开发、提 Issue 交流与提交 PR</strong>，欢迎一起折腾 ✨</sub>
</div>
