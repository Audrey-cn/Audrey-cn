<div align="center">

<img src="assets/lab/sunset.svg" width="30%" height="112" align="middle" alt="" /><a href="https://github.com/Audrey-cn"><img src="https://github.com/Audrey-cn.png?size=128" width="112" height="112" align="middle" alt="Audrey-cn" /></a><img src="assets/lab/workbench.svg" width="30%" height="112" align="middle" alt="" />

## ⚡ Audrey’s Cyber Lab

**Hardware is a suggestion, not a limitation.**

AI said “Done.” I wrote a test suite.<br />
My phone asked to retire. I installed Ubuntu.<br />
A PS4 game on Android? Nobody said I couldn’t.

<a href="#-active-lab-benches"><img src="assets/lab/tag-en0.svg" width="154" alt="Lab · Shipping" /></a>
<a href="https://github.com/Audrey-cn/Oria"><img src="assets/lab/tag-en1.svg" width="154" alt="BYOC · Local AI" /></a>
<a href="https://github.com/Audrey-cn/omarchy-android"><img src="assets/lab/tag-en2.svg" width="154" alt="ARM64 · Linux" /></a>
<a href="https://github.com/Audrey-cn/srwog-md-android"><img src="assets/lab/tag-en3.svg" width="154" alt="PS4 · AOT ports" /></a>

**English** · [中文](README.zh-CN.md)　[AI](#-done-show-me-the-diff) · [Systems](#-no-days-off-for-my-phone-or-my-mac) · [Ports](#-i-play-ps4-games-on-my-phone) · [Lab](#-active-lab-benches) · [Log](#-how-this-got-out-of-hand)

</div>

## 🤖 Done? Show me the diff.

I built **[Oria](https://github.com/Audrey-cn/Oria)** so my agents can work in parallel, each in its own Git worktree. Back at my desktop, I have one question. **Which lines did you actually change?**

<table>
  <tr>
    <td align="center" width="58%">
      <a href="assets/live/oria-background-task.gif">
        <img title="Open early ParcelKit recording" src="assets/live/oria-background-task.gif" alt="Oria early Electron recording · ParcelKit background task and review" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/Oria">🪐 Oria · AI Agent Desktop</a></strong><br />
      <sub>BYOC · Multi-Agent Worktrees · <a href="https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069">Offline CI Replay</a></sub>
    </td>
    <td align="center" width="42%">
      <a href="https://github.com/Audrey-cn/agent-dispatch">
        <img src="assets/gallery/02_dispatch_en.webp" alt="Agent Dispatch" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/agent-dispatch">🌌 Dispatch</a></strong><br />
      <sub>Local model gateway</sub>
    </td>
  </tr>
</table>

**Why is attempt 3 celebrating when attempt 11 failed?**

In Oria’s offline demo, attempt 11 fails. Then a success message from attempt 3 finally shows up. The old code reads the last message and cheerfully paints the build green.

```text
Before  attempt 3  passed
After  attempt 11  failed
```

[**Replay it with Python 3 →**](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069)　Same simulated events, this time checked by attempt number. A very honest shade of red. No Oria install or API key required.

**Who promoted employee 007 to employee 7?**

Math is fine with it. Payroll might have questions. Keeping leading zeros during CSV deduplication is one task in the [RPE v2.3.2 benchmark](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md). Under their respective rules, RPE passed **35/35** checks and direct model output passed **24/35**.

<div align="center">
<a href="assets/live/rpe.gif">
<img src="assets/live/rpe.gif" width="480" alt="RPE v2.4.2 local approval inbox recording · Deduplicate CSV, keeping 007 and 7" title="RPE v2.4.2 local approval inbox recording · Deduplicate CSV, keeping 007 and 7" />
</a>
</div>

## ⚡ No days off for my phone or my Mac

**[Omarchy Android](https://github.com/Audrey-cn/omarchy-android)** · Linux desktop by day, ~3 W pocket server by night. Free electricity. No weekends.

<div align="center">
<a href="https://github.com/Audrey-cn/omarchy-android">
<img src="assets/live/omarchy.gif" alt="Omarchy Android Sway Wayland Desktop on Phone" width="480" />
</a>
</div>

**Can you SSH into a sleeping phone?**

Yes. [This Android phone](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) was plugged in and had been asleep for **623 seconds** when I opened a fresh SSH connection over USB. Got a phone with retirement plans? [Give it a Linux desktop. No root required.](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#english)

**[Splash M1 Turbo](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)** · While the phone takes the night shift, my M1 Max runs Qwen4-35B-A3B locally. Structured JSON generation peaked at **97.2 tok/s**.

## 🎮 I play PS4 games on my phone.

I got SRW OG running on Android. Then I misplaced the controller. On purpose.

Tap a tile and the cursor moves there and presses ○ for you. My thumbs can finally stop hunting for a D-pad on a sheet of glass.

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="assets/gallery/03_srwog.webp" alt="SRW OG Moon Dwellers PS4 to Android ARM64 AOT" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">🚀 SRW OG: Moon Dwellers</a></strong><br />
      <sub>ARM64 AOT · Vulkan</sub>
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

**[Under the hood of SRW OG →](https://github.com/Audrey-cn/srwog-md-android/blob/main/docs/engineering/porting-retrospective.md)**　I recompiled the PS4 x86-64 code to ARM64 ahead of time. Vulkan handles the graphics. The **14 MB** APK needs your own game data.

**A cooler phone.** I brought XCOM’s power draw down from 9.53 W to 2.11 W at 60 FPS.

| Compute | Game ports |
| :--- | :--- |
| ⚡ [**97.2 tok/s**](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)<br />M1 Max · JSON peak | 🚀 [**14 MB**](https://github.com/Audrey-cn/srwog-md-android)<br />SRW OG · APK |
| 📱 [**623 s**](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh)<br />Sleep before SSH | 🕹️ [**2.11 W**](https://github.com/Audrey-cn/retro-android-revival)<br />XCOM · 60 FPS |

## 🧰 Active Lab Benches

I give spare devices new jobs, and I write tests for an AI’s “done.”

```yaml
# $ cat ~/.audrey/config.yml
name: Audrey
occupation: Full-stack tinkerer
alignment: Chaotic Good

hardware:
  retired_devices: No such thing
  unsupported_platforms: On my list
  minimum_requirements: Suggestions

ai:
  trust_model: Run the tests
  favorite_phrase: "You sure?"

status: It works on my phone.
```

> Own your compute and your data. Make the unlikely feel native.

### 🤖 Bench 01 · AI Agent Infrastructure &amp; Local Inference

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** — Local-first AI Agent Desktop &amp; **BYOC Bot-Computer Workbench**: parallel Git worktrees, diff review, 3D WebGL Living Bots &amp; 3-tier self-owned runtimes (Local / Docker / Pocket Server). Includes an offline Python [CI retry replay](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069). | `Electron` `TypeScript` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple M1 Metal 4 + ANE + MLX DFlash2** inference fork (`v1.8.0-m1-turbo`): drives **Qwen4-35B-A3B** on a 24-core M1 Max up to **97.2 tok/s** JSON and **65.7–72.0 tok/s** in 64K Hermes sessions at 99.9% prompt cache hits ([Benchmarks &amp; caveats](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)). | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 [**Dispatch**](https://github.com/Audrey-cn/agent-dispatch/releases/latest) connects multiple model providers through one local gateway, repairs incompatible requests and shows usage. | `Electron` `TypeScript` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ **Zero-Daemon Verifiable Execution Kernel** ([v2.4.2](https://github.com/Audrey-cn/rpe-harness/releases/tag/v2.4.2)): stdio MCP + local Approval Inbox for deterministic file operations — **35/35 vs 24/35** direct output on shared long-horizon steps ([Benchmark](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md) · [SQLite lock fix](https://github.com/Audrey-cn/rpe-harness/pull/4)). Since [v2.4.1](https://github.com/Audrey-cn/rpe-harness/releases/tag/v2.4.1): host-selected CSV dedup / JSON format proposals with separate approval and execution. The `35/35` figure is from the v2.3.2 run. | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 Model-agnostic, embeddable agent kit: strict output verification, adaptive context, effort routing, cache-aware cost model &amp; recorded [capability runs](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json). | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 Bench 02 · Systems &amp; Hardware Tinkering

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **Rootless Ubuntu 24.04 ARM64 + Sway Wayland** workstation by day, **~3 W silent pocket Linux server** (built-in battery UPS, SSH / WayVNC / Tailscale) by night — verified with fresh USB SSH after **623s** asleep ([Device report](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) · [Install](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#english)). | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 **Near-Native MacBook Experience on Panasonic CF-SV9** (`macOS 14.7.7 & 15.6` · OpenCore 1.0.8 · **SIP enabled**): unlocked **true hardware S3 sleep** (breathing LED, 0 RPM fan, **only 4.1% drain over 14h** / `~0.29%/h`, **2.47s lid-wake**, 25/25 cycles) + full I/O (**USB-C DP/PD, HDMI, GbE, USB-A, native Wi-Fi/BT, circular touchpad &amp; custom Intel SST DMIC array mic**). | `OpenCore` `S3 Sleep` `Intel SST DMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 Panasonic Let's Note **CF-SV1** (i5-1135G7 / Iris Xe 80EU) macOS 26 Tahoe + WhateverXe engineering repo, AMI BIOS IFR extractor &amp; low-level display bring-up. | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🎮 Bench 03 · Console Porting, AOT Recompilation &amp; Browser Games

| Experiment | What's cooking | Tech |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT Port** (`M6.1` · BYOG): `PS4Recomp` + `shadPS4` Vulkan + rootless **Turnip 1.4.370**, 8 GiB 39-bit VA arena, Zstd-19 + 720p HEVC (**14 MB** APK), `<0.1 ms` 3D direct touch &amp; **5 bundled Agent Skills**. | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **Odin Sphere Leifthrasir — WebGL Port** (`v2.5.2` · BYOG): 100% native `Interface` rig `INPUT` tab, sculpted sapphire Controls plaque, red-wax emergency heal seal &amp; 5-tap CAS clarity. | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **Dragon Quest Builders — WebGL 60 FPS Port** (`v2.4` · BYOG): daylight 3D voxel lighting, single-layer parchment workbench, 290px Classic DQ Command Window &amp; **1,018 passing tests**. | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 Retro Revival Toolkit**: **XCOM: EW 1.7.0** (UE3 60/90 FPS, **`9.53 W → 2.11 W`**, GLES2 CAS+ACES) &amp; **Beat Da Beat 1.0.0** (zero-edit IL2CPP overlay, **`2.29 W`**) — source patches only, plus a shared community offline keystore for save-preserving upgrades. | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **Play Online**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 Zero-dependency, single-file offline browser games: [**Lunar Field Station**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/) (WebGL2 rover, mining &amp; cinema racing · [Render notes](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md)), **Roomba Raid** (2D hand-drawn roguelike) &amp; **Meowball Rush** (3D cel-shaded storybook marble racer). | `HTML5` `WebGL2` `Three.js` `Single-File` |

> 🔗 **Somehow, these all work together.** [`Oria`](https://github.com/Audrey-cn/Oria) (Desktop Workbench) ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android) (Pocket Linux Server) + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness) (Verifiable Execution) + **5 Open-Source Console Porting Skills** ([`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)).

---

## 🧭 How this got out of hand

- **`2023 – 2024`**　I worked on getting AI to follow instructions.
- **`2025`**　It said “Done.” I started writing automated checks.
- **`2026 – now`**　I put Ubuntu on an old phone, moved a PS4 game to Android and built an AI desktop. Now when it says “Done,” I can read the diff.

---

## 🛠️ Tools of the trade

- **Systems &amp; Graphics:** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **Apps &amp; Automation:** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **Playgrounds:** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI Stack:** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">

**“Omarchy won’t run on my phone.”**<br />
[Send the model, OS and steps to reproduce.](https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml) There goes my weekend.

</div>

```console
audrey@lab:~$ shutdown now
Permission denied: One more idea.
```
