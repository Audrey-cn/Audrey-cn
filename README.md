<div align="center">

# Audrey’s Cyber Lab · 赛博折腾实验室

**If it has a CPU, I’ll try something unreasonable.**

I bring console games to phones, give old devices another life with Linux, and build local-first workbenches for AI agents.<br>
Play the games. Read the notes. Try the parts you can reproduce.

[**Play the original games**][play] · [**Read a porting retrospective**][port-log] · [**Meet Oria**][oria]<br>
**English** · [简体中文](README.zh-CN.md)

<picture>
  <source media="(max-width: 600px)" srcset="assets/cyber-lab-mobile.svg">
  <img src="assets/cyber-lab.svg" alt="Three workbenches: devices, games, and agents" width="100%">
</picture>

</div>

---

## 01 / Games and console ports

**Play a round.** [Indie Game Lab][games] has three original single-file games: Lunar Field Station, Roomba Raid, and Meowball Rush. [Play online][play] or open the downloaded HTML offline.

**Then see how a console fit in a pocket.** In [SRW OG: The Moon Dwellers][srw], I brought PS4 execution to Android ARM64 and worked on tapping tactical tiles directly instead of covering the game with a virtual gamepad. The capture is from a device run. A playable build requires your own game data (BYOG).

[![The Moon Dwellers running on Android hardware][srw-shot]][port-log]

<details>
<summary>More from this bench: browser ports and Android game preservation</summary>

- [Odin Sphere][odin]: hand-painted console UI on the web, with touch, gamepad, and keyboard input.
- [Dragon Quest Builders][dqb]: predictable block placement and a crafting menu that feels at home on a console.
- [Retro Android Revival · source and documentation][retro]: compatibility, frame pacing, and power measurements for older games on newer Android hardware.

</details>

## 02 / Agent workbenches

I want agents whose work I can follow and verify: who ran the task, what changed, and where I need to approve an action.

- [**Oria**][oria] is the desktop I work from. Run agents side by side and inspect diffs, tests, and verification in one place.
- [**Mirage / Agent Dispatch**][dispatch] connects model providers, routes work, and brings back task receipts.
- [**RPE Harness**][rpe] verifies execution. The [benchmark and receipts][rpe-evidence] separate the paired comparison from the extended test set.

<details>
<summary>More from this bench: embeddable tools and local inference on M1</summary>

- [Universal Agent Embedding Kit][uaek]: embeddable context management, task routing, and evaluation.
- [Splash M1 Turbo][splash]: local inference on Apple M1. The [M1 Max measurements][splash-evidence] report JSON, 64K agent sessions, and other workloads separately.

</details>

## 03 / A second life for old hardware

[**Omarchy Android**][omarchy] puts a Linux workstation on an Android phone and can turn it into a pocket server after work. The [CF-SV1][sv1] and [CF-SV9][sv9] notebooks cover two Panasonic laptops, from trackpads to sleep and audio.

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey
rules:
  - Test on real hardware before drawing conclusions.
  - Keep the conditions with the measurements.
  - Keep local execution an option.
```

Have an idle device of your own? Bring the model, OS, and enough detail to reproduce what you found.

[play]: https://audrey-cn.github.io/indie-game-lab/
[port-log]: https://github.com/Audrey-cn/srwog-md-android/blob/main/docs/engineering/porting-retrospective.md
[oria]: https://github.com/Audrey-cn/Oria
[games]: https://github.com/Audrey-cn/indie-game-lab
[srw]: https://github.com/Audrey-cn/srwog-md-android
[srw-shot]: https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp
[odin]: https://github.com/Audrey-cn/odin-sphere-port
[dqb]: https://github.com/Audrey-cn/dqb-port
[retro]: https://github.com/Audrey-cn/retro-android-revival#readme
[dispatch]: https://github.com/Audrey-cn/agent-dispatch
[rpe]: https://github.com/Audrey-cn/rpe-harness
[rpe-evidence]: https://github.com/Audrey-cn/rpe-harness/blob/main/README.md#L92-L104
[uaek]: https://github.com/Audrey-cn/universal-agent-embedding-kit
[splash]: https://github.com/Audrey-cn/splash-m1-turbo
[splash-evidence]: https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/README.md#L20-L33
[omarchy]: https://github.com/Audrey-cn/omarchy-android
[sv1]: https://github.com/Audrey-cn/sv1-hackintosh
[sv9]: https://github.com/Audrey-cn/cf-sv9-hackintosh
