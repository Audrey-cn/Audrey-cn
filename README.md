<div align="center">

# Audrey’s Cyber Lab

**English** · [简体中文](README.zh-CN.md)

</div>

I build tools for running AI agents on my own hardware. I work on the desktop where I review their output, the phone that runs Linux and the Mac that runs inference.

## Two things you can check

| [Oria](https://github.com/Audrey-cn/Oria) · Why did a failed build turn green? | [Omarchy Android](https://github.com/Audrey-cn/omarchy-android) · Can a sleeping phone still answer? |
| --- | --- |
| [![Oria desktop workbench](assets/gallery/01_oria_en.webp)](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069) | [![Sway desktop on Android](assets/gallery/02_omarchy.webp)](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) |
| Attempt 11 failed. Then a success from attempt 3 arrived. The old report trusted the last arrival. **[Trace the events with Python](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.md#build-0069)** using the saved patch and synthetic data. No API key required. | On a plugged-in Redmi Note 12 Turbo running Android 15, I opened a fresh SSH connection over USB after **623 seconds** asleep. [See all three checks](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh). This test used a separate build and a local SSH server. |

Want to try either project? [Download Oria](https://github.com/Audrey-cn/Oria#download) · [Install Omarchy](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#english) · [Test reconnection on your network](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/always-on-home-server.md#lock-screen-test)

## What I measure

| Project | What the records show |
| --- | --- |
| [RPE Harness](https://github.com/Audrey-cn/rpe-harness) | Can I trust the exported file? Across [five historical runs](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md), RPE passed 35/35 shared checks and direct output passed 24/35. The scoring rules differed. [A SQLite lock failure and its fix](https://github.com/Audrey-cn/rpe-harness/pull/4). |
| [Agent Dispatch](https://github.com/Audrey-cn/agent-dispatch) | When does delegation cost more? In [one three-task pilot](https://github.com/Audrey-cn/agent-dispatch/blob/main/docs/52-engineering-pilot.md#实际结果), automatic delegation used 112 fewer tokens overall. On task three, coordination and review pushed usage from 401 to 980. |
| [Splash](https://github.com/Audrey-cn/splash-m1-turbo) | On an M1 Max, structured JSON peaked at 97.2 tok/s. A 64K Hermes session reached 65.7–72.0 tok/s with a 99.9% prompt cache hit rate. [Workloads and a reverted optimization](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md). |
| [UAEK](https://github.com/Audrey-cn/universal-agent-embedding-kit) | What counts as a pass? [One recorded run](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json) passed nine of ten tasks. One timeout left the result at `partial`. |

## A browser experiment

[**Drive across Lunar Field Station**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/) · [How the scene is rendered](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md) · [Indie Game Lab](https://github.com/Audrey-cn/indie-game-lab)

<details>
<summary><strong>More systems work, ports and hardware notes</strong></summary>

- Panasonic laptops · [CF-SV9](https://github.com/Audrey-cn/cf-sv9-hackintosh) and [CF-SV1](https://github.com/Audrey-cn/sv1-hackintosh). OpenCore, ACPI and display bring-up.
- [Retro Android Revival](https://github.com/Audrey-cn/retro-android-revival) · Compatibility patches and the limits of short battery measurements.
- Porting research with user-supplied game data · [ARM64 ahead-of-time recompilation](https://github.com/Audrey-cn/srwog-md-android), [WebGL interfaces](https://github.com/Audrey-cn/odin-sphere-port) and [save integrity and UI checks](https://github.com/Audrey-cn/dqb-port).

| [Agent Dispatch](https://github.com/Audrey-cn/agent-dispatch) | [SRW OG](https://github.com/Audrey-cn/srwog-md-android) |
| --- | --- |
| ![Mirage desktop](assets/gallery/02_dispatch_en.webp) | ![Android port](assets/gallery/03_srwog.webp) |
| [Odin Sphere](https://github.com/Audrey-cn/odin-sphere-port) | [Dragon Quest Builders](https://github.com/Audrey-cn/dqb-port) |
| ![WebGL interface](assets/gallery/04_odin.webp) | ![Command menu](assets/gallery/05_dqb.webp) |

</details>

## Working together

A failed test on a different phone is useful. In an [Omarchy device report](https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml), include the model, Android version, install route and first step that failed. Remove addresses, credentials and personal notifications.
