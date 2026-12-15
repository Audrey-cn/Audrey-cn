<div align="center">

<img src="https://github.com/Audrey-cn.png?size=128" width="84" height="84" style="border-radius: 50%;" alt="Audrey-cn" />

# ⚡ Audrey's Cyber Lab

**If it has a CPU, I’ll try something unreasonable.<br />I bring console games to phones and browsers, give old hardware another life, and build local-first tools for AI agents.**

**English** · [**简体中文**](README.zh-CN.md)

<br />

[![Lab Status](https://img.shields.io/badge/Lab_Status-Shipping-10B981?style=for-the-badge)](#active-lab-benches)
[![PS4 AOT](https://img.shields.io/badge/PS4_→_ARM64-AOT_%2B_Turnip_Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](https://github.com/Audrey-cn/srwog-md-android)
[![BYOC Agents](https://img.shields.io/badge/BYOC-AI_Agent_Stack-6366F1?style=for-the-badge)](https://github.com/Audrey-cn/Oria)
[![Pocket Linux](https://img.shields.io/badge/~3W-Pocket_Linux_Server-0EA5E9?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/Audrey-cn/omarchy-android)
[![Game Ports](https://img.shields.io/badge/Game_Ports-4_Public_Repos-F59E0B?style=for-the-badge)](https://github.com/search?q=user%3AAudrey-cn+topic%3Agame-port&type=repositories)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
vibe:     Systems hacker · Console AOT porter · AI agent architect · Hardware tinkerer
now:      PS4→Android ARM64 AOT (SRW OG: MD) × WebGL Console Ports × Oria BYOC Desktop × Local Inference on M1
timeline: 2023–2024 Prompt Engineering → 2025 Private & Team R&D → 2026 Open-Source Extraction & Console Porting
motto: |
  "If a device has a CPU, it deserves an unreasonable OS —
   a PS4 AOT binary, or at least a single-file game."
lab_rules:
  - Zero-emulator-smell UX          # Native console craft & direct touch over floating D-pads
  - Evidence-first & honest caveats # Real-hardware benchmarks, red-teamed by default
  - Own your hardware & your data   # Local-first compute, zero cloud lock-in
```

---

## 🎮 Featured Real-Hardware Captures

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp" alt="SRW OG: The Moon Dwellers Android ARM64 AOT" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">SRW OG: Moon Dwellers</a></strong><br />
      <sub>PS4 → Android ARM64 AOT · Turnip Vulkan · 14 MB runtime APK · BYOG</sub>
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

## 🧪 Active Lab Benches

### 🎮 Bench 01 · Console Porting, AOT Recompilation &amp; Retro Revival

| Repository | Highlights | Stack |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT Port** (`M6.1` · BYOG): `PS4Recomp` + `shadPS4` Vulkan + rootless **Turnip 1.4.370**, 8 GiB 39-bit VA arena, Zstd-19 `.zpsarc` + 720p HEVC (`12 GB → 6.8 GB` of BYOG data; **14 MB** runtime APK), `<0.1 ms` 3D direct touch, 7-wing aged steel rotary wheel &amp; **5 bundled Agent Skills**. | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **Odin Sphere Leifthrasir — WebGL Port** (`v2.5.2` · BYOG): Original `Interface` rig reused for the `INPUT` tab, sculpted sapphire Controls plaque, red-wax emergency heal seal, 5-tap CAS clarity &amp; 3-mode (Touch / Gamepad / Keyboard) UX. | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **Dragon Quest Builders — WebGL 60 FPS Port** (`v2.4` · BYOG): daylight 3D voxel lighting, single-layer parchment workbench with touch-aware keycap hiding, 290px Classic DQ Command Window &amp; 1,018 tests passed in local BYOG validation. | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 Retro Revival Toolkit**: **XCOM: EW 1.7.0** (UE3 60/90 FPS, **`9.53 W → 2.11 W`**, GLES2 CAS+ACES, `-57%` storage) &amp; **Beat Da Beat 1.0.0** (zero-edit IL2CPP reflection overlay, **`2.29 W`**) — compatibility patches, runtime overlays &amp; AXML/Perfetto tooling. | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 Single-file original games, playable offline without a CDN: **Lunar Field Station**, **Roomba Raid** &amp; **Meowball Rush**. | `HTML5` `WebGL2` `Three.js` `Single-File` |

### 🤖 Bench 02 · AI Agent Infrastructure &amp; Local Inference

| Repository | Highlights | Stack |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Environment**: 5-slot multi-engine Workbench ↔ persistent-heartbeat 3D WebGL Living Bots, 3-tier self-owned Bot Computers (Local / Docker / Android Pocket Server) &amp; Bounded RSI. | `Electron` `TypeScript` `React` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple7 (M1) Metal 4 + ANE + Local MLX DFlash2** fork (`v1.8.0-m1-turbo`): accelerates **Qwen4-35B-A3B (4.6-bit + Vision + 128K NVFP4 KV)** on 24-core M1 Max at **97.2 tok/s** for structured JSON and **65.7–72 tok/s** for 64K agent sessions ([test conditions](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/README.md#L20-L33)). | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage Desktop &amp; Agent Dispatch** — Local multi-protocol LLM gateway (OpenAI / Anthropic / Gemini) &amp; independent Agent orchestrator with 5 specialized engineering role pools, MCP Image Sidecar, Vision Relay &amp; 95%+ Prompt Cache protection. | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ **Zero-Daemon Verifiable Execution Kernel** (3-OS native containment): stdio MCP + Approval Inbox, 7 built-in contracts; **35/35 vs 24/35** on paired tasks in the [v2.3.2 benchmark](https://github.com/Audrey-cn/rpe-harness/blob/main/README.md#L92-L104). | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: verification, adaptive context, effort routing, cache-aware cost model &amp; red-teamed cross-platform benchmarks. | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 Bench 03 · Systems &amp; Hardware Tinkering

| Repository | Highlights | Stack |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **Rootless Ubuntu 24.04 ARM64 + Sway Wayland** workstation by day, **~3 W silent 24/7 Oria Pocket Server** (built-in battery UPS, SSH/WayVNC/Tailscale) by night — verified on Android 17 Rootless. | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 Panasonic Let's Note **CF-SV9** (i5-10310U) **macOS 14.7.7 Sonoma** daily-driver OpenCore 1.0.8 EFI (`v1.6.0`, SIP enabled): circular RMI4 touchpad, USB-C DP Alt Mode, S3 lid sleep &amp; custom **Intel SST DMIC** array mic. | `OpenCore` `ACPI` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; low-level display tooling. | `Python` `OpenCore` `BIOS/IFR` `macOS` |

> 🔗 **Cross-Bench Synergy:** [`Oria`](https://github.com/Audrey-cn/Oria) (Desktop Orchestration) ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android) (~3 W Pocket Server) + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness) (Verifiable Execution) + **5 Open-Source Console Porting Agent Skills** ([`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)).

---

## 🧭 Lab Log

- **`2023 – 2024` · Prompt Engineering Research** — Structured reasoning, prompt architecture, and failure modes of LLM-only workflows.
- **`2025` · Private &amp; Team Engineering** — Built internal AI agent infrastructure, evaluation pipelines, and cross-device prototypes.
- **`2026 – Present` · Open-Source Extraction, BYOC Stack &amp; Console AOT Porting** — Open-sourced verifiable agent kernels, local-first desktops, M1 Metal 4 acceleration, mobile Linux servers, and PS4/WebGL/Android console porting research.

---

## 🛠️ Lab Toolkit

- **Systems &amp; Graphics:** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **Apps &amp; Automation:** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **Playgrounds:** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI Stack:** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">
  <sub>🤝 <strong>Open Collaboration:</strong> Forks, Issues, and Pull Requests are warmly welcomed across all public repositories.</sub>
</div>
