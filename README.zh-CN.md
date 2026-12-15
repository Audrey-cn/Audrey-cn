<div align="center">

<img src="https://github.com/Audrey-cn.png?size=128" width="84" height="84" style="border-radius: 50%;" alt="Audrey-cn" />

# ⚡ Audrey 的赛博折腾实验室

**只要有 CPU，就值得折腾点不讲道理的事。<br />把主机游戏搬上手机和浏览器，让旧手机跑 Linux，也给 AI Agent 搭自己的工作台。**

[**English**](README.md) · **简体中文**

<br />

[![Lab Status](https://img.shields.io/badge/实验室状态-持续出货中-10B981?style=for-the-badge)](#正在折腾的实验台)
[![PS4 AOT](https://img.shields.io/badge/PS4_→_ARM64-AOT_%2B_Turnip_Vulkan-AC162C?style=for-the-badge&logo=vulkan&logoColor=white)](https://github.com/Audrey-cn/srwog-md-android)
[![BYOC Agents](https://img.shields.io/badge/BYOC-自有算力_AI_栈-6366F1?style=for-the-badge)](https://github.com/Audrey-cn/Oria)
[![Pocket Linux](https://img.shields.io/badge/~3W-掌上_Linux_服务器-0EA5E9?style=for-the-badge&logo=ubuntu&logoColor=white)](https://github.com/Audrey-cn/omarchy-android)
[![Game Ports](https://img.shields.io/badge/主机移植-4_座公开仓-F59E0B?style=for-the-badge)](https://github.com/search?q=user%3AAudrey-cn+topic%3Agame-port&type=repositories)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
vibe:     系统极客 · 主机 AOT 移植 · AI Agent 架构师 · 硬件整活玩家
now:      PS4→Android ARM64 AOT（月之民）× WebGL 主机移植 × Oria 光屿桌面 × M1 本地推理
timeline: 2023–2024 提示词工程 → 2025 团队私仓工程化 → 2026 全面开源与跨平台主机移植
motto: |
  "只要有 CPU，就值得装点不讲道理的系统、
   跑个主机静态重编译，或者塞一个单文件小游戏。"
lab_rules:
  - 零模拟器味 UX       # 拒绝满屏虚拟十字键，还原主机级原生质感与指哪点哪直触
  - 证据优先与诚实边界  # 真机实测说话，自己红队自己的基准数据
  - 硬件与数据主权自持  # 盘活闲置硬件，本地优先，零云端锁定
```

---

## 🎮 近期主机移植 · 真机实拍直出

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="https://raw.githubusercontent.com/Audrey-cn/srwog-md-android/main/docs/showcase/00_hero_lunar_battle.webp" alt="机战OG：月之民 Android ARM64 AOT" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">机战 OG：月之民</a></strong><br />
      <sub>PS4 → Android ARM64 AOT · Turnip Vulkan · 14 MB 运行时 APK · BYOG</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/odin-sphere-port">
        <img src="https://raw.githubusercontent.com/Audrey-cn/odin-sphere-port/main/docs/showcase/01_storybook_desktop.webp" alt="奥丁领域 WebGL 移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/odin-sphere-port">奥丁领域 WebGL 版</a></strong><br />
      <sub>Three.js 60–120Hz · 原生香草社界面 · 5-tap CAS</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/dqb-port">
        <img src="https://raw.githubusercontent.com/Audrey-cn/dqb-port/main/docs/showcase/00_hero_daylight_3d.webp" alt="创世小玩家 WebGL 移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/dqb-port">创世小玩家 WebGL 版</a></strong><br />
      <sub>Three.js 60 帧体素光影 · 经典 DQ 命令窗 · 1,018 单测</sub>
    </td>
  </tr>
</table>

---

## 🧪 正在折腾的实验台

### 🎮 实验台 01 · 主机移植、静态重编译与老游戏复活

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT 静态重编译**（`M6.1` · 严格 BYOG）：魔改 `PS4Recomp` + `shadPS4` Vulkan，免 Root **Turnip 1.4.370** 双轨驱动、8 GiB 39-bit VA 内存空间、Zstd-19 `.zpsarc` + 720p 硬解 HEVC（自备游戏数据 `12 GB → 6.8 GB`，**14 MB** 运行时 APK）、`<0.1 ms` 3D 地面直触、7 翼做旧冷蓝钢轮盘，随仓附带 **5 套通用移植 Skill**。 | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **《奥丁领域》WebGL 高清跨端复刻**（`v2.5.2` · BYOG）：复用原版香草社 `Interface` 骨架制作 `INPUT` 页签、雕刻蓝宝石控制板、红蜡急救印章、5-tap CAS 画质增强与触屏/手柄/键鼠三态无缝切换。 | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **《创世小玩家》WebGL 60 帧复刻**（`v2.4` · BYOG）：3D 日光体素光影、单层羊皮纸工坊（触屏自动隐藏键位提示）、290px 经典 DQ 深蓝金框命令窗，本机 BYOG 验收通过 1,018 项测试。 | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 老手游复活与超低功耗工具箱**：**XCOM 1.7.0**（UE3 60/90 帧 + LTPO 智能降帧 **`9.53 W → 2.11 W`**、GLES2 CAS+ACES、体积 `-57%`）与 **Beat Da Beat 1.0.0**（零改库 IL2CPP 反射调试面板 **`2.29 W`**）—— 兼容性补丁、运行时覆盖层与 AXML/Perfetto 工具。 | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **在线试玩**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 单 HTML 文件、运行时不依赖 CDN 的离线原创游戏：**月面采集站**、**半夜扫地机**与**魔女猫球**。 | `HTML5` `WebGL2` `Three.js` `Single-File` |

### 🤖 实验台 02 · AI Agent 基础设施与本地推理

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria) | 🪐 **Oria · 光屿** —— 本地优先 AI 智能体桌面与**自有算力（BYOC）Bot 电脑环境**：5 槽多引擎工作台 × 持续心跳 3D WebGL 桌面伴侣、三层自有副主机（本机 / Docker / 安卓口袋服务器）与受控自主进化 RSI。 | `Electron` `TypeScript` `React` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple M1 全系 Metal 4 + ANE + 本地 MLX DFlash2 自蒸馏加速引擎**（`v1.8.0-m1-turbo`）：在 M1 Max 24 核上把 **Qwen4-35B-A3B（4.6-bit + 完整视觉 + 128K NVFP4 KV）** 跑出 **97.2 tok/s**（结构化 JSON）和 **65.7–72 tok/s**（64K Agent 会话）。[实测条件](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/README.md#L20-L33) | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage 桌面端 &amp; Agent Dispatch** —— 本地多协议大模型网关（OpenAI / Anthropic / Gemini）与独立 Agent 调度中心：5 大工程岗位专长派工、独立验收、内置 MCP 生图与 95%+ 缓存保护。 | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness) | ⚙️ **零常驻守护进程的可验证执行内核**（三端原生沙箱）：stdio MCP + 本地审批台、7 大内置合约；[v2.3.2 同题实测](https://github.com/Audrey-cn/rpe-harness/blob/main/README.md#L92-L104) **35/35 vs 原生 24/35**。 | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit) | 🧬 模型无关、证据优先的嵌入式 Agent 工具箱：独立验真、自适应上下文、推理深度路由、缓存成本模型与跨平台红队基准测试。 | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 实验台 03 · 跨界系统与硬件整活

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android) | 📱 **免 Root Ubuntu 24.04 ARM64 + Sway Wayland**：白天是装满 VS Code / Codex / Claude / Hermes 的随身 AI 工作站，夜间化身 **~3 W 静音、自带电池 UPS 的 24/7 口袋服务器**（Android 17 真机实测）。 | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 松下 **CF-SV9**（i5-10310U）**macOS 14.7.7 Sonoma** 日用完全体 OpenCore 1.0.8 EFI（`v1.6.0` · 开启 SIP）：圆盘触控防误触、Type-C 一线通、合盖 S3 睡眠与自编译 **Intel SST DMIC** 阵列麦全通。 | `OpenCore` `ACPI` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 松下 **CF-SV1**（i5-1135G7 / Iris Xe 80EU）macOS 26 Tahoe + WhateverXe 工程库、AMI BIOS IFR 提取器与底层显核调研。 | `Python` `OpenCore` `BIOS/IFR` `macOS` |

> 🔗 **跨实验台联动：** [`Oria`](https://github.com/Audrey-cn/Oria)（桌面端与多智能体编排） ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android)（~3 W 静音口袋服务器） + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness)（确定性独立验真内核） + **5 套开源主机移植 Agent Skills**（内置于 [`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)）。

---

## 🧭 演进脉络

- **`2023 – 2024` · 提示词工程研究** — 深入探索结构化推理、提示词架构与纯大模型工作流的边界。
- **`2025` · 团队私仓工程化研发** — 转向真实系统落地：内部 AI Agent 底座、自动化评测管线与跨端原型。
- **`2026 – 至今` · 全面开源、自有算力栈与主机 AOT 移植** — 提炼并开源可验证执行内核、本地优先 AI 桌面、M1 Metal 4 推理加速、掌上 Linux 服务器及 PS4/WebGL/Android 主机移植全套方法论。

---

## 🛠️ 常用装备

- **系统与图形：** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **应用与工程：** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **折腾平台：** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI 技术栈：** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">
  <sub>🤝 <strong>开放协作：</strong> 所有公开仓库均热烈欢迎 <strong>Fork 二次开发、提 Issue 交流与提交 PR</strong>，欢迎一起折腾 ✨</sub>
</div>