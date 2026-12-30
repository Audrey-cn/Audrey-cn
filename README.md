<div align="center">

<img src="assets/lab/sunset.svg" width="30%" height="112" align="middle" alt="" /><a href="https://github.com/Audrey-cn"><img src="https://github.com/Audrey-cn.png?size=128" width="112" height="112" align="middle" alt="Audrey-cn" /></a><img src="assets/lab/workbench.svg" width="30%" height="112" align="middle" alt="" />

# ⚡ Audrey's Cyber Lab

**Building local-first BYOC AI agent desktops, turning idle phones into ~3 W pocket Linux servers,<br />helping local agents reuse long code contexts on M1 Max, and recompiling PS4 classics to Android ARM64.**

**English** · [**简体中文**](README.zh-CN.md)

<br />

[![Lab Status](https://img.shields.io/badge/Lab_Status-Shipping-10B981?style=for-the-badge)](#-active-lab-benches)
[![X @Aubuildsag](https://img.shields.io/badge/X-@Aubuildsag-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Aubuildsag)
[![Hugging Face](https://img.shields.io/badge/Hugging_Face-auderoy-FFD21E?style=for-the-badge&logo=huggingface&logoColor=000)](https://huggingface.co/auderoy)
[![ModelScope](https://img.shields.io/badge/ModelScope-Audrey__cn-624AFF?style=for-the-badge)](https://www.modelscope.cn/profile/audreylee)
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
  systems:  ~3 W pocket Linux servers · Hackintosh · Hardware enablement
  ports:    PS4 → ARM64 AOT · Vulkan / Turnip · WebGL console & browser games

philosophy:
  - Own your compute and your data.
  - Benchmark on real hardware, link the receipts, and ship what survives contact.
  - Make the unlikely feel native.

motto: "Hardware is a suggestion, not a limitation."
```

<div align="center">

| ⚡ [`408.1 s → 2.0 s`](https://huggingface.co/spaces/auderoy/splash-m1-turbo) | 📱 [`623s Sleep SSH`](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) | 🚀 [`14 MB APK`](https://github.com/Audrey-cn/srwog-md-android) | 🕹️ [`2.11 W`](https://github.com/Audrey-cn/retro-android-revival) |
| :---: | :---: | :---: | :---: |
| **M1 Max · Near 128K**<br /><sub>Median wait for both answers after tools</sub> | **Pocket Linux Server**<br /><sub>Rootless Android · Measured Wake SSH</sub> | **PS4 → ARM64 AOT**<br /><sub>Turnip Vulkan · `<0.1 ms` Direct Touch</sub> | **XCOM 60 FPS Revival**<br /><sub>Android 17 · `−78%` Power vs Stock</sub> |

</div>

---

## ✨ Real-Hardware Showcase Gallery

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="assets/live/oria-background-task.gif" title="Oria early Electron recording · background task and review">
        <img src="assets/live/oria-background-task.gif" alt="Oria early Electron recording · background task and review" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/Oria">🪐 Oria · AI Agent Desktop</a></strong><br />
      <sub>BYOC · Multi-Agent Worktrees · <a href="https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069">Offline CI Replay</a></sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/agent-dispatch">
        <img src="assets/gallery/02_dispatch_en.webp" alt="Mirage Desktop and Agent Dispatch Window" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/agent-dispatch">🌌 Mirage &amp; Agent Dispatch</a></strong><br />
      <sub>Multi-Protocol Gateway · Role-Routed Orchestrator</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="assets/live/omarchy.gif" title="Omarchy on Android · app grid and menu">
        <img src="assets/live/omarchy.gif" alt="Omarchy on Android · app grid and menu" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/omarchy-android">📱 Omarchy Android</a></strong><br />
      <sub>Rootless Ubuntu · Sway Wayland · <a href="https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh">Device Report</a></sub>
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
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Workbench**: parallel Git worktrees, diff review, 3D WebGL Living Bots &amp; 3-tier self-owned runtimes (Local / Docker / Pocket Server). Includes an offline Python [CI retry replay](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069). | `Electron` `TypeScript` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Qwen4-35B-A3B · 64 GB M1 Max** · [`v1.9.0-m1-turbo`](https://github.com/Audrey-cn/splash-m1-turbo/releases/tag/v1.9.0-m1-turbo). Across [12 paired runs](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/docs/agent-performance.md) on three projects at 64K and near 128K, opt-in changes cut ten-task time by **45.5%** at the median, including startup and the first read. Strict completions rose from **73/120 to 109/120**. The [2.0 s follow-up](https://huggingface.co/spaces/auderoy/splash-m1-turbo) starts after tool results. Earlier JSON peak [97.2 tok/s](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md). | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage Desktop &amp; Agent Dispatch** — Local multi-protocol LLM gateway (OpenAI / Anthropic / Gemini) &amp; role-routed Agent orchestrator with resumable delivery checks &amp; prompt-cache protection ([Pilot data](https://github.com/Audrey-cn/agent-dispatch/blob/main/docs/52-engineering-pilot.md#实际结果)). | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ **Zero-Daemon Verifiable Execution Kernel** (`v2.3.2`): stdio MCP + local Approval Inbox for deterministic file operations — **35/35 vs 24/35** direct output on shared long-horizon steps ([Benchmark](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md) · [SQLite lock fix](https://github.com/Audrey-cn/rpe-harness/pull/4)). | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: strict output verification, adaptive context, effort routing, cache-aware cost model &amp; recorded [capability runs](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json). | `Python` `LLM` `MCP` `Benchmarks` |

<details>
<summary>⚙️ RPE v2.4.2 recording · Review and run CSV deduplication</summary>

<div align="center">
  <a href="assets/live/rpe.gif"><img src="assets/live/rpe.gif" width="820" alt="⚙️ RPE v2.4.2 recording · Review and run CSV deduplication" /></a>
</div>

</details>

### 📱 Bench 02 · Systems &amp; Hardware Tinkering

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **Rootless Ubuntu 24.04 ARM64 + Sway Wayland** workstation by day, **~3 W silent pocket Linux server** (built-in battery UPS, SSH / WayVNC / Tailscale) by night — verified with fresh USB SSH after **623s** asleep ([Device report](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) · [Install](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#english)). | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 **Near-Native MacBook Experience on Panasonic CF-SV9** (`macOS 14.7.7 &amp; 15.6` · OpenCore 1.0.8 · **SIP enabled**): unlocked **true hardware S3 sleep** (breathing LED, 0 RPM fan, **only 4.1% drain over 14h** / `~0.29%/h`, **2.47s lid-wake**, 25/25 cycles) + full I/O (**USB-C DP/PD, HDMI, GbE, USB-A, native Wi-Fi/BT, circular touchpad &amp; custom Intel SST DMIC array mic**). | `OpenCore` `S3 Sleep` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; low-level display bring-up. | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🎮 Bench 03 · Console Porting, AOT Recompilation &amp; Browser Games

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT Port** (`M6.1` · BYOG): `PS4Recomp` + `shadPS4` Vulkan + rootless **Turnip 1.4.370**, 8 GiB 39-bit VA arena, Zstd-19 + 720p HEVC (**14 MB** APK), `<0.1 ms` 3D direct touch &amp; **5 bundled Agent Skills**. | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **Odin Sphere Leifthrasir — WebGL Port** (`v2.5.2` · BYOG): 100% native `Interface` rig `INPUT` tab, sculpted sapphire Controls plaque, red-wax emergency heal seal &amp; 5-tap CAS clarity. | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **Dragon Quest Builders — WebGL 60 FPS Port** (`v2.4` · BYOG): daylight 3D voxel lighting, single-layer parchment workbench, 290px Classic DQ Command Window &amp; **1,018 passing tests**. | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 Retro Revival Toolkit**: **XCOM: EW 1.7.0** (UE3 60/90 FPS, **`9.53 W → 2.11 W`**, GLES2 CAS+ACES) &amp; **Beat Da Beat 1.0.0** (zero-edit IL2CPP overlay, **`2.29 W`**) — source patches only. | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play Online**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 Zero-dependency, single-file offline browser games: [**Lunar Field Station**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/) (WebGL2 rover, mining &amp; cinema racing · [Render notes](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md)), **Roomba Raid** (2D hand-drawn roguelike) &amp; **Meowball Rush** (3D cel-shaded storybook marble racer). | `HTML5` `WebGL2` `Three.js` `Single-File` |

> 🔗 **Cross-Bench Synergy:** [`Oria`](https://github.com/Audrey-cn/Oria) (Desktop Workbench) ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android) (Pocket Linux Server) + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness) (Verifiable Execution) + **5 Open-Source Console Porting Skills** ([`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)).

---

## 🧭 Lab Log

- **`2023 – 2024` · Prompt Engineering Research** — Structured reasoning, prompt architecture, and failure modes of LLM-only workflows.
- **`2025` · Private &amp; Team Engineering** — Built internal AI agent infrastructure, deterministic evaluation pipelines, and cross-device prototypes.
- **`2026 – Present` · Open-Source Extraction, BYOC Stack &amp; Console AOT Porting** — Open-sourced verifiable kernels, local-first desktops, M1 Metal 4 acceleration, pocket Linux servers, PS4/WebGL console ports, and single-file WebGL2 games.

---

## 🛠️ Lab Toolkit

- **Systems &amp; Graphics:** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **Apps &amp; Automation:** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **Playgrounds:** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI Stack:** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">
  <sub>🤝 <strong>Open Collaboration:</strong> Forks, Issues, PRs, and <a href="https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml">real-device test reports</a> are warmly welcomed across all public repositories.</sub>
</div>

### Open research

I oppose [Anthropic’s December 18, 2026 policy](https://www.anthropic.com/news/expanding-safeguards-ai-research). It restricts external researchers using the next Opus for language model pretraining research while exempting Anthropic’s internal research models. That distinction applies even to small experiments.

I support the [MIT + NO CLAUDE initiative](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE). Check the terms for the specific project, version, and files you use. I respect independent developers’ choice of tools.

```console
audrey@lab:~$ shutdown now
Permission denied: One more idea.
```
