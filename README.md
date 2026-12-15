<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="AUDREY / CYBER LAB — Hardware is a suggestion, not a limitation." src="assets/banner-dark.svg" width="100%" />
</picture>

<br />

**English** · [**简体中文**](README.zh-CN.md)

<br />

[![AI AGENTS](https://img.shields.io/badge/AI_AGENTS-BYOC-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/Oria)
[![POCKET LINUX](https://img.shields.io/badge/POCKET_LINUX-~3_W-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/omarchy-android)
[![PS4 TO ARM64](https://img.shields.io/badge/PS4_→_ARM64-AOT-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/srwog-md-android)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
identity: Systems hacker · AI infrastructure builder · Hardware tinkerer

lab:
  agents:   Local-first AI desktops · Verifiable execution · Metal inference
  systems:  ~3 W pocket Linux servers · Hackintosh · Hardware enablement
  ports:    PS4 → ARM64 AOT · Vulkan · WebGL console ports

philosophy:
  - Own your compute and your data.
  - Benchmark on real hardware. Publish the caveats.
  - Make the unlikely feel native.

motto: "Hardware is a suggestion, not a limitation."
```

---

## `01 / SELECTED WORK`

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/Oria">
        <img src="https://raw.githubusercontent.com/Audrey-cn/Oria/master/docs/assets/oria-release-workbench.webp" alt="Oria Local-First AI Desktop" width="100%" />
      </a><br />
      <sub><code>01 / AGENTS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/Oria">Local-First AI Desktop</a></strong><br />
      <sub>BYOC · Multi-Agent · Bounded RSI</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/omarchy-android">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-dark.webp" />
          <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-light.webp" />
          <img src="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-dark.webp" alt="Omarchy Android ~3 W Pocket Server" width="100%" />
        </picture>
      </a><br />
      <sub><code>02 / SYSTEMS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/omarchy-android">~3 W Pocket Linux Server</a></strong><br />
      <sub>Rootless Ubuntu · Wayland · Android 17</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp" alt="SRW OG Moon Dwellers PS4 to Android ARM64 AOT" width="100%" />
      </a><br />
      <sub><code>03 / PORTS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">PS4 → ARM64 AOT Port</a></strong><br />
      <sub>Vulkan · Turnip · 14 MB APK</sub>
    </td>
  </tr>
</table>

---

## `02 / LAB BENCHES`

### `01` · AI Agent Infrastructure

| Project | What makes it different | Stack |
| :--- | :--- | :--- |
| [**Oria**](https://github.com/Audrey-cn/Oria) | Local-first BYOC multi-agent desktop orchestrating local, Docker, and pocket servers. | Electron · TS · Python |
| [**rpe-harness**](https://github.com/Audrey-cn/rpe-harness) | Zero-daemon verifiable execution kernel; **50/50 pass** on 10-step tasks (**−98% tokens**). | Python · MCP · SQLite |
| [**agent-dispatch**](https://github.com/Audrey-cn/agent-dispatch) | Local multi-protocol LLM gateway &amp; role-routed orchestrator with **95%+ cache** hygiene. | Electron · TS · MCP |
| [**splash-m1-turbo**](https://github.com/Audrey-cn/splash-m1-turbo) | M1 Max Qwen4-35B local inference fork; JSON throughput **26 → 97.2 tok/s**. | Metal 4 · ANE · MLX |
| [**universal-agent-embedding-kit**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | Model-agnostic agent kit for verification, effort routing, and red-teamed benchmarks. | Python · LLM · MCP |

### `02` · Systems &amp; Hardware

| Project | What makes it different | Stack |
| :--- | :--- | :--- |
| [**omarchy-android**](https://github.com/Audrey-cn/omarchy-android) | Rootless Ubuntu ARM64 Wayland workstation by day, **~3 W** battery-UPS server by night. | Kotlin · Ubuntu · Sway |
| [**cf-sv9-hackintosh**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | Panasonic CF-SV9 macOS Sonoma EFI with **SIP enabled**, S3 sleep, and Intel SST mic. | OpenCore · ACPI · C |
| [**sv1-hackintosh**](https://github.com/Audrey-cn/sv1-hackintosh) | Panasonic CF-SV1 Tiger Lake macOS research, WhateverXe tooling, and BIOS IFR extractor. | Python · OpenCore · ASL |

### `03` · Console Engineering &amp; Revival

| Project | What makes it different | Stack |
| :--- | :--- | :--- |
| [**srwog-md-android**](https://github.com/Audrey-cn/srwog-md-android) | PS4 x86-64 statically recompiled to Android ARM64; **14 MB APK**, **<0.1 ms** direct touch. | C++ · AOT · Vulkan |
| [**odin-sphere-port**](https://github.com/Audrey-cn/odin-sphere-port) | WebGL port preserving native Vanillaware UI rigs with 5-tap CAS clarity and touch UX. | JS · Three.js · WebGL2 |
| [**dqb-port**](https://github.com/Audrey-cn/dqb-port) | 60 FPS Three.js voxel port with Classic DQ Command UI and **1,018 passing tests**. | TS · Three.js · Vite |
| [**retro-android-revival**](https://github.com/Audrey-cn/retro-android-revival) | Android 17 legacy revival toolkit; XCOM 60 FPS power **9.53 W → 2.11 W (−78%)**. | Python · UE3 · IL2CPP |
| [**indie-game-lab**](https://github.com/Audrey-cn/indie-game-lab) · [Play](https://audrey-cn.github.io/indie-game-lab/) | Three zero-dependency, single-file offline browser games running purely in HTML5/WebGL2. | HTML5 · WebGL2 · Three.js |

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/synergy-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/synergy-light.svg" />
  <img alt="Cross-Bench Architecture: Oria Desktop -> RPE-Harness -> Omarchy Android -> 5 Porting Skills" src="assets/synergy-dark.svg" width="100%" />
</picture>

---

## `03 / FIELD NOTES`

- **`2023 – 2024`** · Explored structured reasoning, prompt architecture, and failure modes of LLM-only workflows.
- **`2025`** · Built private team agent infrastructure, deterministic evaluation harnesses, and cross-device prototypes.
- **`2026 – Present`** · Open-sourced verifiable kernels, BYOC desktops, M1 Metal 4 acceleration, ~3 W pocket servers, and PS4/WebGL console porting research.

---

## `04 / TOOLCHAIN`

- **Systems &amp; Graphics** — `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js`
- **Apps &amp; Automation** — `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell`
- **Platforms &amp; AI** — `Android ARM64` · `Linux / Wayland` · `macOS / OpenCore` · `MCP` · `MLX DFlash2` · `RPE`

---

<div align="center">
  <sub>Open for collaboration — Forks, Issues, and Pull Requests are always welcome.</sub>
</div>
