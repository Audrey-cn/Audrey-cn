<div align="center">

<img src="https://github.com/Audrey-cn.png?size=128" width="84" height="84" style="border-radius: 50%;" alt="Audrey-cn" />

# ⚡ Audrey 的赛博折腾实验室

**我给旧设备找新工作，也给 AI 的“完成了”写测试。**<br />本地优先的 Agent 桌面 · ~3 W 手机变身 Linux 服务器 · 可验证执行 · 跑在安卓上的主机移植

[**English**](README.md) · **简体中文**

<br />

[**从这里开始 ↓**](#-十分钟上手) · [实测记录](#-数字背后的凭据) · [实验台](#-正在折腾的实验台) · [实验日志](#-实验日志) · [提交真机报告](https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml)

</div>

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey (Audrey-cn)
focus:    本地优先 AI 工具 · 可验证的 Agent 交付 · 旧硬件复活

rules:
  - 算力和数据，掌握在自己手里。
  - 每个数字都能点进去，复跑或核对。
  - 写清在什么硬件上测的、测了什么、没测什么。
```

## 🚀 十分钟上手

| 你手边有 | 这样做 | 你会看到 |
| :--- | :--- | :--- |
| **只有一台电脑** | 在 [**Oria**](https://github.com/Audrey-cn/Oria) 里跑离线的 [CI 重试回放](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md) | Agent 的“成功”如何对照它留下的证据被核对，无需 API 密钥 |
| **一套 Agent 工作流** | 读 [**RPE** 评测记录](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md) | 共享长程步骤 `35/35` 对 `24/35`，附方法与限制 |
| **一台闲置安卓手机** | 按 [**Omarchy** 安装指南](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md) 操作 | 免 Root 的 Ubuntu + Sway 桌面；[真机报告](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh)记录了熄屏 623 秒后重新 USB SSH 成功 |

---

## 🧾 数字背后的凭据

*每个数字都是在具名硬件上的一次实测，点进去看测试条件。*

<div align="center">

| ⚡ [`97.2 tok/s`](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md) | 📱 [`623s 熄屏 SSH`](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) | 🚀 [`14 MB APK`](https://github.com/Audrey-cn/srwog-md-android) | 🕹️ [`2.11 W`](https://github.com/Audrey-cn/retro-android-revival) |
| :---: | :---: | :---: | :---: |
| **M1 Max · Qwen4-35B**<br /><sub>Metal 4 + ANE · 64K `65–72 tok/s`</sub> | **掌上 Linux 服务器**<br /><sub>免 Root 安卓 · 锁屏实测重连</sub> | **PS4 → ARM64 AOT**<br /><sub>Turnip Vulkan · `<0.1 ms` 直触</sub> | **XCOM 60 帧复活**<br /><sub>Android 17 · 较原版降功耗 `78%`</sub> |

</div>

---

## ✨ 实机视觉画廊（六宫格直出）

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md">
        <img src="assets/gallery/01_oria_zh.webp" alt="Oria 光屿本地优先 AI 桌面伴侣" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md">🪐 Oria · 光屿 AI 桌面</a></strong><br />
      <sub>自有算力 · 多智能体并行 · <a href="https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069">离线复现演示</a></sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/agent-dispatch">
        <img src="assets/gallery/02_dispatch_zh.webp" alt="Mirage 桌面端与 Agent Dispatch 模型路由窗口" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/agent-dispatch">🌌 Mirage &amp; Agent Dispatch</a></strong><br />
      <sub>多协议本地网关 · 分岗派工编排</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md">
        <img src="assets/gallery/02_omarchy.webp" alt="Omarchy Android 手机实跑 Wayland Linux 桌面" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md">📱 Omarchy Android</a></strong><br />
      <sub>免 Root Ubuntu · Sway Wayland · <a href="https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh">实测记录</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="assets/gallery/03_srwog.webp" alt="机战 OG 月之民 PS4 静态重编译安卓真机画面" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">🚀 机战 OG：月之民</a></strong><br />
      <sub>PS4 → ARM64 AOT · Turnip Vulkan · 14 MB APK</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/odin-sphere-port">
        <img src="assets/gallery/04_odin.webp" alt="奥丁领域 WebGL 高清移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/odin-sphere-port">🎨 奥丁领域 WebGL 版</a></strong><br />
      <sub>Three.js 60–120Hz · 原生香草社界面 · CAS</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/dqb-port">
        <img src="assets/gallery/05_dqb.webp" alt="创世小玩家 WebGL 60 帧体素移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/dqb-port">🧱 创世小玩家 WebGL 版</a></strong><br />
      <sub>Three.js 60 帧体素光影 · 经典 DQ 命令窗</sub>
    </td>
  </tr>
</table>

---

## 🧪 正在折腾的实验台

### 🤖 实验台 01 · AI Agent 基础设施与本地推理

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md) | 🪐 **Oria · 光屿** —— 本地优先 AI 智能体桌面与**自有算力（BYOC）工作台**：并行 Git Worktree、Diff 审查、3D WebGL 桌面伴侣与三层自有运行环境（本机 / Docker / 口袋服务器）。附 Python 离线可复现 [CI 状态乱序案例](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069)。 | `Electron` `TypeScript` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple M1 全系 Metal 4 + ANE + 本地 MLX DFlash2 加速引擎**（`v1.8.0-m1-turbo`）：24 核 M1 Max 跑 **Qwen4-35B-A3B**，结构化 JSON 实测峰值 **97.2 tok/s**，64K Hermes 会话在 99.9% 提示缓存命中下稳定 **65.7–72.0 tok/s**（[实测与调优记录](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)）。 | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 **Mirage 桌面端 &amp; Agent Dispatch** —— 本地多协议大模型网关（OpenAI / Anthropic / Gemini）与分岗派工编排中心：支持交付结果核验、断线续跑与高命中提示缓存保护。最新版本：[**Mirage v0.6.4**](https://github.com/Audrey-cn/agent-dispatch/releases/tag/v0.6.4) · Agent Dispatch `0.10.0rc10`（[工程试点数据](https://github.com/Audrey-cn/agent-dispatch/blob/main/docs/52-engineering-pilot.md#实际结果)）。 | `Electron` `TypeScript` `React` `MCP` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness/blob/main/README.zh-CN.md) | ⚙️ **零常驻守护进程的可验证执行内核**（`v2.3.2`）：stdio MCP + 本地审批台，把文件操作变成可核对的确定性步骤；五轮共享步骤实测 **35/35 vs 原生 24/35**（[评测记录](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md) · [SQLite 锁冲突修复](https://github.com/Audrey-cn/rpe-harness/pull/4)）。开发中见 [`codex/uaek-rpe-decision`](https://github.com/Audrey-cn/rpe-harness/tree/codex/uaek-rpe-decision) 分支：由宿主选定文件，生成 CSV 去重 / JSON 格式化提案，审批与执行分离。 | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/README.zh.md) | 🧬 模型无关、证据优先的嵌入式 Agent 工具箱：严格结果验真、自适应上下文、推理深度路由、缓存成本模型与完整[评测日志](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json)。开发中见 [`codex/uaek-rpe-decision`](https://github.com/Audrey-cn/universal-agent-embedding-kit/tree/codex/uaek-rpe-decision) 分支：CSV 意图复用与可移植交接，并以 Hermes Desktop 作为可选的 RPE 验证宿主。 | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 实验台 02 · 跨界系统与硬件整活

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md) | 📱 **免 Root Ubuntu 24.04 ARM64 + Sway Wayland**：白天是随身 AI 工作站，夜间化身 **~3 W 静音、自带电池 UPS 的口袋 Linux 服务器**（SSH / WayVNC / Tailscale），实测锁屏熄屏 **623 秒**后仍可秒连 USB SSH（[实测报告](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) · [首次安装](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#新用户首次安装)）。 | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 **松下 CF-SV9 准白苹果日用完全体**（`macOS 14.7.7 &amp; 15.6` 双版全通 · OpenCore 1.0.8 · **全程开启 SIP**）：解锁**真·硬件 S3 深度睡眠**（合盖呼吸灯 + 风扇停转，**14 小时纯电池合盖仅掉电 4.1% / `~0.29%/h`**，开盖 **2.47s 秒醒**，25 次睡醒 0 崩溃），全接口满血（**Type-C 一线通视频/PD、HDMI、千兆网口、USB-A、原生系统 Wi-Fi/蓝牙、圆盘触控防误触与自编译 Intel SST DMIC 阵列麦**）。 | `OpenCore` `真 S3 睡眠` `IntelSSTDMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 松下 **CF-SV1**（i5-1135G7 / Iris Xe 80EU）macOS 26 Tahoe + WhateverXe 工程库、AMI BIOS IFR 提取器与底层显核适配。 | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🎮 实验台 03 · 主机移植、静态重编译与浏览器游戏实验室

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT 静态重编译**（`M6.1` · BYOG）：`PS4Recomp` + `shadPS4` Vulkan + 免 Root **Turnip 1.4.370**、8 GiB 39-bit VA、Zstd-19 + 720p 硬解 HEVC（**14 MB** APK）、`<0.1 ms` 3D 直触与 **5 套通用移植 Skill**。 | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **《奥丁领域》WebGL 高清跨端复刻**（`v2.5.2` · BYOG）：100% 复用原版香草社 `Interface` 菜单骨架、雕刻蓝宝石控制板、红蜡急救印章与 5-tap CAS 画质增强。 | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **《创世小玩家》WebGL 60 帧复刻**（`v2.4` · BYOG）：3D 日光体素光影、单层羊皮纸工坊、290px 经典 DQ 深蓝金框命令窗与 **1,018 项全绿单测**。 | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 老手游复活与超低功耗工具箱**：**XCOM 1.7.0**（UE3 60/90 帧 **`9.53 W → 2.11 W`**、GLES2 CAS+ACES）与 **Beat Da Beat 1.0.0**（零改库 IL2CPP 反射面板 **`2.29 W`**）—— 纯源码补丁，并提供社区共用的离线签名密钥，支持保留存档的覆盖升级。 | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **在线试玩**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 零依赖、单 HTML 文件、100% 离线原创游戏实验室：[**月面采集站**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/)（WebGL2 勘探采矿与电影感赛车 · [渲染拆解](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md)）、**扫地机大冒险**（2D 客厅手绘肉鸽）与 **魔女猫球**（吉卜力赛璐璐 3D 滚球竞速）。 | `HTML5` `WebGL2` `Three.js` `Single-File` |

> 🔗 **跨实验台联动：** [`Oria`](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md)（桌面端与多智能体编排） ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md)（~3 W 静音口袋服务器） + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness/blob/main/README.zh-CN.md)（确定性独立验真内核） + **5 套开源主机移植 Skills**（[`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)）。

---

## 🧭 演进脉络

- **`2023 – 2024` · 提示词工程研究** — 深入探索结构化推理、提示词架构与纯大模型工作流的边界。
- **`2025` · 团队私仓工程化研发** — 转向真实系统落地：内部 AI Agent 底座、自动化评测管线与跨端原型。
- **`2026 – 至今` · 全面开源、自有算力栈与主机 AOT 移植** — 提炼并开源可验证执行内核、本地优先 AI 桌面、M1 Metal 4 推理加速、掌上 Linux 服务器、PS4/WebGL 主机移植与单文件 WebGL2 独立游戏。

---

## 🛠️ 常用装备

- **系统与图形：** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **应用与工程：** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **折腾平台：** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI 技术栈：** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">
  <sub>🤝 <strong>开放协作：</strong> 所有公开仓库均欢迎 <strong>Fork 二次开发、提 Issue / PR</strong>，也欢迎提交 <a href="https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml">Omarchy 真机复测报告</a>，一起折腾 ✨</sub>
</div>
