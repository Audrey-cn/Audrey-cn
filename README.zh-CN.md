<div align="center">

<img src="assets/lab/sunset.svg" width="30%" height="112" align="middle" alt="" /><a href="https://github.com/Audrey-cn"><img src="https://github.com/Audrey-cn.png?size=128" width="112" height="112" align="middle" alt="Audrey-cn" /></a><img src="assets/lab/workbench.svg" width="30%" height="112" align="middle" alt="" />

## ⚡ Audrey 的赛博折腾实验室

**硬件规格是建议，不是限制。**

AI 说「搞定了」。我给它写了套验收系统。<br />
旧手机申请退休。我给它装了 Ubuntu。<br />
至于把 PS4 游戏搬上安卓？没人说不行啊。

<a href="#-正在折腾的实验台"><img src="assets/lab/tag-zh0.svg" width="154" alt="实验室 · 持续出货中" /></a>
<a href="https://github.com/Audrey-cn/Oria"><img src="assets/lab/tag-zh1.svg" width="154" alt="BYOC · 自有算力" /></a>
<a href="https://github.com/Audrey-cn/omarchy-android"><img src="assets/lab/tag-zh2.svg" width="154" alt="ARM64 · 掌上 Linux" /></a>
<a href="https://github.com/Audrey-cn/srwog-md-android"><img src="assets/lab/tag-zh3.svg" width="154" alt="PS4 · 静态重编译" /></a>

[English](README.md) · **中文**　[AI](#-ai-说搞定了让我看看) · [系统](#-旧手机没退休m1-也没闲着) · [移植](#-手机跑-ps4手柄呢) · [实验台](#-正在折腾的实验台) · [日志](#-事情是怎么逐渐失控的)

</div>

## 🤖 AI 说搞定了？让我看看。

**[Oria · 光屿](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md)** 是我给自己做的 AI 桌面。几个智能体可以同时改代码，各用一份 Git 工作区。我最后只问一句，**你到底改了哪几行？**

<table>
  <tr>
    <td align="center" width="58%">
      <a href="assets/live/oria-background-task-zh.gif">
        <img title="点击查看 ParcelKit 早期实机录屏" src="assets/live/oria-background-task-zh.gif" alt="Oria 早期 Electron 实录 · ParcelKit 后台测试与签收" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md">🪐 Oria · 光屿 AI 桌面</a></strong><br />
      <sub>自有算力 · 多智能体并行 · <a href="https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069">离线复现演示</a></sub>
    </td>
    <td align="center" width="42%">
      <a href="https://github.com/Audrey-cn/agent-dispatch">
        <img src="assets/gallery/02_dispatch_zh.webp" alt="Agent Dispatch 项目封面" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/agent-dispatch">🌌 Dispatch</a></strong><br />
      <sub>本地模型网关</sub>
    </td>
  </tr>
</table>

**第 11 次都挂了，第 3 次怎么还在报喜？**

Oria 的离线演示里，第 3 次重试的成功消息迟到了。旧代码只认最后收到的消息，硬是给失败的构建亮了绿灯。

```text
Before  attempt 3  passed
After  attempt 11  failed
```

[**用 Python 3 离线重放 →**](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069)　同一批模拟事件，改成按重试编号判断。红得很诚实。免装 Oria，也不用 API 密钥。

**CSV 去个重，顺手把我的工号改了？**

`007` 和 `7`，算术上没毛病，人事部可能有意见。保留前导零只是 [RPE v2.3.2 评测](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md)里的一项。按各自验收规则，RPE 通过 **35/35** 项，模型直接输出通过 **24/35** 项。

<div align="center">
<a href="assets/live/rpe.gif">
<img src="assets/live/rpe.gif" width="480" alt="RPE v2.4.2 本地审批台实录 · CSV 去重，保留 007 和 7" title="RPE v2.4.2 本地审批台实录 · CSV 去重，保留 007 和 7" />
</a>
</div>

## ⚡ 旧手机没退休，M1 也没闲着

**[Omarchy Android](https://github.com/Audrey-cn/omarchy-android)** · 白天是 Linux 桌面，晚上是约 3 W 的口袋服务器。包充电，不包双休。

<div align="center">
<a href="https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md">
<img src="assets/live/omarchy.gif" alt="Omarchy Android 手机实跑 Wayland Linux 桌面" width="480" />
</a>
</div>

**手机都睡了，还能 SSH 进去吗？**

能。[这台安卓机](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh)插着电，熄屏 **623 秒**后，我通过 USB 新开了一条 SSH 连接。手边也有台准备退休的？[免 Root，给它安排个 Linux 桌面。](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md)

**[Splash M1 Turbo](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)** · 旧手机忙着值夜班，我让 M1 Max 在本地跑 Qwen4-35B-A3B。生成结构化 JSON 时，峰值到了 **97.2 tok/s**。

## 🎮 手机跑 PS4，手柄呢？

有人在手机上玩手游，我把 PS4 的《机战 OG》搬了过来。

点一下格子，光标自己过去按 ○。两根大拇指终于不用在玻璃上摸十字键了。

<table>
  <tr>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/srwog-md-android">
        <img src="assets/gallery/03_srwog.webp" alt="机战 OG 月之民 PS4 静态重编译安卓真机画面" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/srwog-md-android">🚀 机战 OG</a></strong><br />
      <sub>ARM64 AOT · Vulkan</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/odin-sphere-port">
        <img src="assets/gallery/04_odin.webp" alt="奥丁领域 WebGL 高清移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/odin-sphere-port">🎨 奥丁领域</a></strong><br />
      <sub>WebGL · CAS</sub>
    </td>
    <td align="center" width="33.3%">
      <a href="https://github.com/Audrey-cn/dqb-port">
        <img src="assets/gallery/05_dqb.webp" alt="创世小玩家 WebGL 60 帧体素移植" width="100%" />
      </a><br />
      <strong><a href="https://github.com/Audrey-cn/dqb-port">🧱 创世小玩家</a></strong><br />
      <sub>WebGL · 体素光影</sub>
    </td>
  </tr>
</table>

**[拆开看看《机战 OG》怎么跑的 →](https://github.com/Audrey-cn/srwog-md-android/blob/main/docs/engineering/porting-retrospective.md)**　PS4 x86-64 静态重编译到 ARM64，画面交给 Vulkan。**14 MB** 是 APK 的大小，游戏数据请自备。

**给手机降降温。** XCOM 跑到 60 帧，功耗从 9.53 W 降到 2.11 W。

| 推理与系统 | 移植与功耗 |
| :--- | :--- |
| ⚡ [**97.2 tok/s**](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)<br />M1 Max · JSON 峰值 | 🚀 [**14 MB**](https://github.com/Audrey-cn/srwog-md-android)<br />机战 OG · APK |
| 📱 [**623 秒**](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh)<br />熄屏后新建 SSH | 🕹️ [**2.11 W**](https://github.com/Audrey-cn/retro-android-revival)<br />XCOM · 60 帧 |

## 🧰 正在折腾的实验台

我给旧设备找新工作，也给 AI 的“完成了”写测试。

```yaml
# $ cat ~/.audrey/config.yml
name: Audrey
occupation: 全栈折腾工程师
alignment: Chaotic Good

hardware:
  retired_devices: 不存在的
  unsupported_platforms: 待适配
  minimum_requirements: 仅供参考

ai:
  trust_model: 先跑测试
  favorite_phrase: "你确定？"

status: It works on my phone.
```

> 算力和数据，掌握在自己手里。把本不该跑起来的东西，做到像原生一样。

### 🤖 实验台 01 · AI Agent 基础设施与本地推理

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`Oria`**](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md) | 🪐 **Oria · 光屿** —— 本地优先 AI 智能体桌面与**自有算力（BYOC）工作台**：并行 Git Worktree、Diff 审查、3D WebGL 桌面伴侣与三层自有运行环境（本机 / Docker / 口袋服务器）。附 Python 离线可复现 [CI 状态乱序案例](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069)。 | `Electron` `TypeScript` `Python` `WebGL` |
| [**`splash-m1-turbo`**](https://github.com/Audrey-cn/splash-m1-turbo) | ⚡ **Apple M1 全系 Metal 4 + ANE + 本地 MLX DFlash2 加速引擎**（`v1.8.0-m1-turbo`）：24 核 M1 Max 跑 **Qwen4-35B-A3B**，结构化 JSON 实测峰值 **97.2 tok/s**，64K Hermes 会话在 99.9% 提示缓存命中下稳定 **65.7–72.0 tok/s**（[实测与调优记录](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)）。 | `Metal 4` `C++20` `ANE` `MLX` |
| [**`agent-dispatch`**](https://github.com/Audrey-cn/agent-dispatch) | 🌌 [**Dispatch**](https://github.com/Audrey-cn/agent-dispatch/releases/latest) 通过一个本地入口连接多个模型供应商，修复不兼容的请求参数，查看调用与用量。 | `Electron` `TypeScript` |
| [**`rpe-harness`**](https://github.com/Audrey-cn/rpe-harness/blob/main/README.zh-CN.md) | ⚙️ **零常驻守护进程的可验证执行内核**（[v2.4.2](https://github.com/Audrey-cn/rpe-harness/releases/tag/v2.4.2)）：stdio MCP + 本地审批台，把文件操作变成可核对的确定性步骤；五轮共享步骤实测 **35/35 vs 原生 24/35**（[评测记录](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md) · [SQLite 锁冲突修复](https://github.com/Audrey-cn/rpe-harness/pull/4)）。自 [v2.4.1](https://github.com/Audrey-cn/rpe-harness/releases/tag/v2.4.1) 起：由宿主选定文件，生成 CSV 去重 / JSON 格式化提案，审批与执行分离。`35/35` 为 v2.3.2 的实测。 | `Python` `MCP` `Node.js` `SQLite` |
| [**`universal-agent-embedding-kit`**](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/README.zh.md) | 🧬 模型无关、证据优先的嵌入式 Agent 工具箱：严格结果验真、自适应上下文、推理深度路由、缓存成本模型与完整[评测日志](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json)。 | `Python` `LLM` `MCP` `Benchmarks` |

### 📱 实验台 02 · 跨界系统与硬件整活

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`omarchy-android`**](https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md) | 📱 **免 Root Ubuntu 24.04 ARM64 + Sway Wayland**：白天是随身 AI 工作站，夜间化身 **~3 W 静音、自带电池 UPS 的口袋 Linux 服务器**（SSH / WayVNC / Tailscale），实测锁屏熄屏 **623 秒**后仍可秒连 USB SSH（[实测报告](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) · [首次安装](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#新用户首次安装)）。 | `Kotlin` `Ubuntu` `Wayland` `Tailscale` |
| [**`cf-sv9-hackintosh`**](https://github.com/Audrey-cn/cf-sv9-hackintosh) | 🍎 **松下 CF-SV9 准白苹果日用完全体**（`macOS 14.7.7 & 15.6` 双版全通 · OpenCore 1.0.8 · **全程开启 SIP**）：解锁**真·硬件 S3 深度睡眠**（合盖呼吸灯 + 风扇停转，**14 小时纯电池合盖仅掉电 4.1% / `~0.29%/h`**，开盖 **2.47s 秒醒**，25 次睡醒 0 崩溃），全接口满血（**Type-C 一线通视频/PD、HDMI、千兆网口、USB-A、原生系统 Wi-Fi/蓝牙、圆盘触控防误触与自编译 Intel SST DMIC 阵列麦**）。 | `OpenCore` `真 S3 睡眠` `Intel SST DMIC` `macOS` |
| [**`sv1-hackintosh`**](https://github.com/Audrey-cn/sv1-hackintosh) | 🍎 松下 **CF-SV1**（i5-1135G7 / Iris Xe 80EU）macOS 26 Tahoe + WhateverXe 工程库、AMI BIOS IFR 提取器与底层显核适配。 | `Python` `OpenCore` `BIOS/IFR` `macOS` |

### 🎮 实验台 03 · 主机移植、静态重编译与浏览器游戏实验室

| 仓库 | 核心亮点 | 技术栈 |
| :--- | :--- | :--- |
| [**`srwog-md-android`**](https://github.com/Audrey-cn/srwog-md-android) | 🚀 **PS4 x86-64 → Android ARM64 AOT 静态重编译**（`M6.1` · BYOG）：`PS4Recomp` + `shadPS4` Vulkan + 免 Root **Turnip 1.4.370**、8 GiB 39-bit VA、Zstd-19 + 720p 硬解 HEVC（**14 MB** APK）、`<0.1 ms` 3D 直触与 **5 套通用移植 Skill**。 | `C / C++` `ARM64 AOT` `Vulkan` `Turnip` |
| [**`odin-sphere-port`**](https://github.com/Audrey-cn/odin-sphere-port) | 🎨 **《奥丁领域》WebGL 高清跨端复刻**（`v2.5.2` · BYOG）：100% 复用原版香草社 `Interface` 菜单骨架、雕刻蓝宝石控制板、红蜡急救印章与 5-tap CAS 画质增强。 | `JavaScript` `Three.js` `WebGL2` `CAS` |
| [**`dqb-port`**](https://github.com/Audrey-cn/dqb-port) | 🧱 **《创世小玩家》WebGL 60 帧复刻**（`v2.4` · BYOG）：3D 日光体素光影、单层羊皮纸工坊、290px 经典 DQ 深蓝金框命令窗与 **1,018 项全绿单测**。 | `TypeScript` `Three.js` `Vite` `Vitest` |
| [**`retro-android-revival`**](https://github.com/Audrey-cn/retro-android-revival) | 🕹️ **Android 17 / Adreno 840 老手游复活与超低功耗工具箱**：**XCOM 1.7.0**（UE3 60/90 帧 **`9.53 W → 2.11 W`**、GLES2 CAS+ACES）与 **Beat Da Beat 1.0.0**（零改库 IL2CPP 反射面板 **`2.29 W`**）—— 纯源码补丁，并提供社区共用的离线签名密钥，支持保留存档的覆盖升级。 | `Android 17` `UE3 / IL2CPP` `GLES2` `Perfetto` |
| [**`indie-game-lab`**](https://github.com/Audrey-cn/indie-game-lab) · [▶ **在线试玩**](https://audrey-cn.github.io/indie-game-lab/) | 🎲 零依赖、单 HTML 文件、100% 离线原创游戏实验室：[**月面采集站**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/)（WebGL2 勘探采矿与电影感赛车 · [渲染拆解](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md)）、**扫地机大冒险**（2D 客厅手绘肉鸽）与 **魔女猫球**（吉卜力赛璐璐 3D 滚球竞速）。 | `HTML5` `WebGL2` `Three.js` `Single-File` |

> 🔗 **这些玩意儿居然能一起用。** [`Oria`](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md)（桌面端与多智能体编排） ↔ [`omarchy-android`](https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md)（~3 W 静音口袋服务器） + [`rpe-harness`](https://github.com/Audrey-cn/rpe-harness/blob/main/README.zh-CN.md)（确定性独立验真内核） + **5 套开源主机移植 Skills**（[`srwog-md-android/skills`](https://github.com/Audrey-cn/srwog-md-android/tree/main/skills)）。

---

## 🧭 事情是怎么逐渐失控的

- **`2023 – 2024`**　研究怎么让 AI 听话。
- **`2025`**　它说「好的，已完成」。我开始写自动化验收。
- **`2026 – 至今`**　给旧手机装了 Ubuntu，把 PS4 游戏搬上 Android，顺便给 AI 做了个桌面。现在它说「已完成」，我有地方看 Diff 了。

---

## 🛠️ 作案工具

- **系统与图形：** `C / C++20` · `ARM64 AOT` · `Vulkan / Turnip` · `Metal 4 / ANE` · `WebGL2 / Three.js` · `GLES2 / CAS`
- **应用与工程：** `TypeScript` · `Python` · `Kotlin` · `Electron` · `React` · `Shell / Zsh`
- **折腾平台：** `Android (ARM64 / proot / chroot)` · `Linux / Wayland` · `macOS / OpenCore` · `Docker` · `Tailscale`
- **AI 技术栈：** `AI Coding Agents` · `Verifiable Execution (RPE)` · `MCP` · `Prompt Caching` · `MLX DFlash2` · `Bounded RSI`

---

<div align="center">

**「我这台手机跑不了 Omarchy。」**<br />
[带上机型、系统和复现步骤来找我。](https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml) 又有得折腾了。

</div>

```console
audrey@lab:~$ shutdown now
Permission denied: 还有一个想法没试。
```
