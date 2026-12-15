<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
  <img alt="AUDREY / CYBER LAB — 硬件规格是建议，不是限制。" src="assets/banner-dark.svg" width="100%" />
</picture>

<br />

[**English**](README.md) · **简体中文**

<br />

[![AI AGENTS](https://img.shields.io/badge/AI_AGENTS-BYOC-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/Oria)
[![POCKET LINUX](https://img.shields.io/badge/POCKET_LINUX-~3_W-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/omarchy-android)
[![PS4 TO ARM64](https://img.shields.io/badge/PS4_→_ARM64-AOT-0F766E?style=flat-square&labelColor=1F2328)](https://github.com/Audrey-cn/srwog-md-android)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
identity: 系统极客 · AI 基础设施开发者 · 硬件折腾玩家

lab:
  agents:   本地优先 AI 桌面 · 可验证执行 · Metal 推理加速
  systems:  ~3 W 口袋 Linux 服务器 · 黑苹果 · 硬件适配
  ports:    PS4 → ARM64 静态重编译 · Vulkan · WebGL 主机移植

philosophy:
  - 算力和数据，掌握在自己手里。
  - 真机实测，公开结果，也公开局限。
  - 把本不该跑起来的东西，做到像原生一样。

motto: "硬件规格是建议，不是限制。"
```

---

## `01 / 精选实验`

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/Oria">
        <img src="https://raw.githubusercontent.com/Audrey-cn/Oria/master/docs/assets/oria-release-workbench.webp" alt="Oria 光屿本地优先 AI 桌面" width="100%" />
      </a><br />
      <sub><code>01 / AGENTS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/Oria">本地优先 AI 桌面</a></strong><br />
      <sub>自有算力 · 多智能体 · 受控自主进化</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/omarchy-android">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-dark.webp" />
          <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-light.webp" />
          <img src="https://raw.githubusercontent.com/Audrey-cn/omarchy-android/main/docs/assets/omarchy-cover-dark.webp" alt="Omarchy Android ~3 W 口袋服务器" width="100%" />
        </picture>
      </a><br />
      <sub><code>02 / SYSTEMS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/omarchy-android">~3 W 口袋 Linux 服务器</a></strong><br />
      <sub>免 Root Ubuntu · Wayland · Android 17</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp" alt="机战 OG 月之民 PS4 静态重编译" width="100%" />
      </a><br />
      <sub><code>03 / PORTS</code></sub><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">PS4 → ARM64 静态重编译</a></strong><br />
      <sub>Vulkan · Turnip · 14 MB APK</sub>
    </td>
  </tr>
</table>

---

## `02 / 实验台`

### `01` · AI 智能体基础设施

| 项目 | 核心差异与结果 | 技术栈 |
| :--- | :--- | :--- |
| [**Oria**](https://github.com/Audrey-cn/Oria) | 自有算力驱动的多智能体桌面，统一编排本机、Docker 与口袋服务器。 | Electron · TS · Python |
| [**rpe-harness**](https://github.com/Audrey-cn/rpe-harness) | 零常驻可验证执行内核，10 步长线实测 **50/50 全绿（省 98% Token）**。 | Python · MCP · SQLite |
| [**agent-dispatch**](https://github.com/Audrey-cn/agent-dispatch) | 本地多协议大模型网关与分岗派工中心，提供 **95%+ 缓存保护**。 | Electron · TS · MCP |
| [**splash-m1-turbo**](https://github.com/Audrey-cn/splash-m1-turbo) | M1 Max 本地 Qwen4-35B 推理加速，JSON 吞吐 **26 → 97.2 tok/s**。 | Metal 4 · ANE · MLX |
| [**universal-agent-embedding-kit**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 模型无关的嵌入式 Agent 工具箱，内置验真、深度路由与红队基准。 | Python · LLM · MCP |

### `02` · 系统与硬件工程

| 项目 | 核心差异与结果 | 技术栈 |
| :--- | :--- | :--- |
| [**omarchy-android**](https://github.com/Audrey-cn/omarchy-android) | 免 Root 安卓 Linux 工作站，夜间化身 **~3 W** 自带电池 UPS 服务器。 | Kotlin · Ubuntu · Sway |
| [**cf-sv9-hackintosh**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 松下 CF-SV9 Sonoma 日用 EFI，**开启 SIP**、S3 睡眠与内置阵列麦全通。 | OpenCore · ACPI · C |
| [**sv1-hackintosh**](https://github.com/Audrey-cn/sv1-hackintosh) | 松下 CF-SV1 11 代黑苹果工程库、WhateverXe 与 BIOS IFR 提取工具。 | Python · OpenCore · ASL |

### `03` · 主机移植与老游戏复活

| 项目 | 核心差异与结果 | 技术栈 |
| :--- | :--- | :--- |
| [**srwog-md-android**](https://github.com/Audrey-cn/srwog-md-android) | PS4 x86-64 静态重编译至 Android ARM64，**14 MB APK**、**<0.1 ms** 直触。 | C++ · AOT · Vulkan |
| [**odin-sphere-port**](https://github.com/Audrey-cn/odin-sphere-port) | WebGL 复刻版，100% 复用原版香草社界面骨架并加入 5-tap CAS 增强。 | JS · Three.js · WebGL2 |
| [**dqb-port**](https://github.com/Audrey-cn/dqb-port) | 60 帧 Three.js 体素复刻，内置经典 DQ 命令窗与 **1,018 项全绿单测**。 | TS · Three.js · Vite |
| [**retro-android-revival**](https://github.com/Audrey-cn/retro-android-revival) | Android 17 老手游复活工具箱，XCOM 60 帧功耗 **9.53 W → 2.11 W（−78%）**。 | Python · UE3 · IL2CPP |
| [**indie-game-lab**](https://github.com/Audrey-cn/indie-game-lab) · [试玩](https://audrey-cn.github.io/indie-game-lab/) | 三款零依赖、单 HTML 文件、完全离线的原创浏览器小游戏。 | HTML5 · WebGL2 · Three.js |

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/synergy-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/synergy-light.svg" />
  <img alt="跨实验台架构：Oria 桌面 -> RPE-Harness -> Omarchy Android -> 5 套移植 Skills" src="assets/synergy-dark.svg" width="100%" />
</picture>

---

## `03 / 演进记录`

- **`2023 – 2024`** · 探索结构化推理、提示词架构与纯大模型工作流的边界。
- **`2025`** · 团队私仓工程化：搭建内部 Agent 底座、可验证评测管线与跨端原型。
- **`2026 – 至今`** · 全面开源可验证内核、自有算力桌面、M1 推理加速、~3 W 口袋服务器与主机 AOT 移植方法论。

---

## `04 / 工具链`

- **系统与图形** — `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js`
- **应用与工程** — `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell`
- **平台与 AI** — `Android ARM64` · `Linux / Wayland` · `macOS / OpenCore` · `MCP` · `MLX DFlash2` · `RPE`

---

<div align="center">
  <sub>开放协作 —— 欢迎对所有公开仓库 Fork、提 Issue 与提交 PR。</sub>
</div>
