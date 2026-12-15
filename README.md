<div align="center">

<img src="https://github.com/Audrey-cn.png?size=128" width="84" height="84" style="border-radius: 50%;" alt="Audrey-cn" />

# ⚡ Audrey's Cyber Lab

**I run AI tools on my own hardware and write tests for the files they produce.<br />These projects cover Linux on Android, inference on the M1 Max and cross-platform ports.**

**English** · [**简体中文**](README.zh-CN.md)

<br />

[![Lab Status](https://img.shields.io/badge/Lab_Status-Shipping-10B981?style=for-the-badge)](#-active-lab-benches)
[![BYOC Agents](https://img.shields.io/badge/BYOC-AI_Agent_Stack-6366F1?style=for-the-badge)](https://github.com/Audrey-cn/Oria)
[![Pocket Linux](https://img.shields.io/badge/ARM64-Pocket_Linux_Server-0EA5E9?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/Audrey-cn/omarchy-android)
[![PS4 AOT](https://img.shields.io/badge/PS4_→_ARM64-AOT_%2B_Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](https://github.com/Audrey-cn/srwog-md-android)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
identity: Systems hacker · AI infrastructure builder · Hardware tinkerer

lab:
  agents:   Local-first AI desktops · Verifiable execution · M1 Metal 4 inference
  systems:  pocket Linux servers · Hackintosh · Hardware enablement
  ports:    PS4 → ARM64 AOT · Vulkan / Turnip · WebGL console ports

philosophy:
  - Own your compute and your data.
  - Benchmark on real hardware. Publish the caveats.
  - Make the unlikely feel native.

motto: "Hardware is a suggestion, not a limitation."
```

<div align="center">

| ⚡ [`JSON · 97.2 tok/s`](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md#1-historical-measurements) | 📱 [`SSH + VNC`](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/always-on-home-server.md#english) | 🚀 `14 MB APK` | 🕹️ `2.11 W` |
| :---: | :---: | :---: | :---: |
| **M1 Max · Qwen4-35B-A3B**<br /><sub>Recorded peak on structured JSON</sub> | **Android 17 · Rootless**<br /><sub>SSH login and VNC handshake tested</sub> | **PS4 → ARM64 AOT**<br /><sub>Turnip Vulkan · `<0.1 ms` Direct Touch</sub> | **XCOM 60 FPS Revival**<br /><sub>Android 17 · `−78%` Power vs Stock</sub> |

</div>

---

## ✨ Real-Hardware Showcase Gallery

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/Oria">
        <img src="assets/gallery/01_oria_en.webp" alt="Oria Local-First AI Desktop Companion" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/Oria">🪐 Oria · AI Agent Desktop</a></strong><br />
      <sub>BYOC · Multi-Agent · Desktop Companion</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/agent-dispatch">
        <img src="assets/gallery/02_dispatch_en.webp" alt="Mirage Desktop and Agent Dispatch Window" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/agent-dispatch">🌌 Mirage &amp; Agent Dispatch</a></strong><br />
      <sub>Multi-Protocol Gateway · Role-Routed Orchestrator</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/omarchy-android">
        <img src="assets/gallery/02_omarchy.webp" alt="Omarchy Android Sway Wayland Desktop on Phone" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/omarchy-android">📱 Omarchy Android</a></strong><br />
      <sub>Rootless Ubuntu · Sway Wayland · Optional remote access</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="assets/gallery/03_srwog.webp" alt="SRW OG Moon Dwellers PS4 to Android ARM64 AOT" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">🚀 SRW OG: Moon Dwellers</a></strong><br />
      <sub>PS4 → ARM64 AOT · Turnip Vulkan · 14 MB APK</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/odin-sphere-port">
        <img src="assets/gallery/04_odin.webp" alt="Odin Sphere Leifthrasir WebGL Port" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/odin-sphere-port">🎨 Odin Sphere WebGL</a></strong><br />
      <sub>Three.js 60–120Hz · Native Vanillaware UI · CAS</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/dqb-port">
        <img src="assets/gallery/05_dqb.webp" alt="Dragon Quest Builders WebGL 60FPS Port" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/dqb-port">🧱 Dragon Quest Builders</a></strong><br />
      <sub>Three.js 60 FPS · Classic DQ Command UI</sub>
    </td>
  </tr>
</table>

---

## 🧪 Active Lab Benches

### 🤖 Bench 01 · AI Agent Infrastructure &amp; Local Inference

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Environment**: 5-slot multi-engine Workbench ↔ persistent-heartbeat 3D WebGL Living Bots, 3-tier self-owned Bot Computers (Local / Docker / Pocket Server) &amp; Bounded RSI. | `Electron` `TypeScript` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ On a 24-core GPU M1 Max, structured JSON peaked at **97.2 tok/s**. A 64K Hermes session reached **65.7–72.0 tok/s** at 99.9% prompt cache hits. [Baselines and tile rollback](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md) | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage Desktop &amp; Agent Dispatch** — Local multi-protocol LLM gateway (OpenAI / Anthropic / Gemini) &amp; independent Agent orchestrator with 5 engineering role pools, MCP Image Sidecar &amp; **95%+ Prompt Cache** protection. | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ Review, run and verify file operations locally. Across seven shared steps in [five historical runs](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md), RPE passed 35/35 checks and direct output passed 24/35 under different scoring rules. [SQLite lock fix](https://github.com/Audrey-cn/rpe-harness/pull/4). | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: verification, adaptive context, effort routing, cache-aware cost model &amp; red-teamed cross-platform benchmarks. | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 Bench 02 · Systems &amp; Hardware Tinkering

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 Run Ubuntu and Sway on ARM64 Android without root. The K90 Pro Max test verified cross-network SSH and a tunneled VNC handshake from Oria. [Test reconnection and power](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/always-on-home-server.md#lock-screen-test) | `Kotlin` `Python` `Sway` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 Panasonic Let's Note **CF-SV9** (i5-10310U) **macOS 14.7.7 Sonoma** daily-driver OpenCore 1.0.8 EFI (`v1.6.0`, **SIP enabled**): circular RMI4 touchpad, USB-C DP Alt Mode, S3 lid sleep &amp; custom **Intel SST DMIC** array mic. | `OpenCore` `ACPI` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; low-level display tooling. | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🎮 Bench 03 · Console Porting, AOT Recompilation &amp; Retro Revival

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT Port** (`M6.1` · BYOG): `PS4Recomp` + `shadPS4` Vulkan + rootless **Turnip 1.4.370**, 8 GiB 39-bit VA arena, Zstd-19 + 720p HEVC (**14 MB** APK), `<0.1 ms` 3D direct touch &amp; **5 bundled Agent Skills**. | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **Odin Sphere Leifthrasir — WebGL Port** (`v2.5.2` · BYOG): 100% native `Interface` rig `INPUT` tab, sculpted sapphire Controls plaque, red-wax emergency heal seal &amp; 5-tap CAS clarity. | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **Dragon Quest Builders — WebGL 60 FPS Port** (`v2.4` · BYOG): daylight 3D voxel lighting, single-layer parchment workbench, 290px Classic DQ Command Window &amp; **1,018 passing tests**. | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 Retro Revival Toolkit**: **XCOM: EW 1.7.0** (UE3 60/90 FPS, **`9.53 W → 2.11 W`**, GLES2 CAS+ACES) &amp; **Beat Da Beat 1.0.0** (zero-edit IL2CPP overlay, **`2.29 W`**) — source patches only. | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 Zero-dependency, single-file offline browser games: **Lunar Field Station** (WebGL2), **Roomba Raid** `v0.9.0` &amp; **Meowball Rush** `v0.3.0`. | `HTML5` `WebGL2` `Three.js` `Single-File` |

> 🔗 **Cross-Bench Synergy:** [`Oria`](https://github.com/Audrey-cn/Oria) (Desktop Orchestration) ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android) (Android Linux desktop) + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness) (Verifiable Execution) + **5 Open-Source Console Porting Skills** ([`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)).

---

## 🧭 Lab Log

- **`2023 – 2024` · Prompt Engineering Research** — Structured reasoning, prompt architecture, and failure modes of LLM-only workflows.
- **`2025` · Private &amp; Team Engineering** — Built internal AI agent infrastructure, deterministic evaluation pipelines, and cross-device prototypes.
- **`2026 – Present` · Open-Source Extraction, BYOC Stack &amp; Console AOT Porting** — Open-sourced verifiable kernels, local-first desktops, M1 Metal 4 acceleration, pocket Linux servers, and PS4/WebGL console porting research.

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
