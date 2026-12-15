<div align="center">

# Audrey 的赛博折腾实验室

[English](README.md) · **简体中文**

</div>

我在自己的设备上跑 AI 智能体。在桌面工作台上检查它交出的文件，用闲置手机跑 Linux，也在 Mac 上调推理速度。

## 两个可以亲自核对的问题

| [Oria 光屿](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md) · 构建失败了，报表为什么是绿的？ | [Omarchy Android](https://github.com/Audrey-cn/omarchy-android/blob/main/README.zh-CN.md) · 手机熄屏后还能连回来吗？ |
| --- | --- |
| [![Oria 开发工作台](assets/gallery/01_oria_zh.webp)](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069) | [![Android 上的 Sway 桌面](assets/gallery/02_omarchy.webp)](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh) |
| 第 11 次构建失败后，第 3 次的成功通知才送到。旧报表只认最后一条消息。**[用 Python 看这 11 条消息](https://github.com/Audrey-cn/Oria/blob/master/docs/demo/ci-retries/README.zh-CN.md#build-0069)**，离线比较补丁前后的结果。使用模拟数据，无需模型密钥。 | Redmi Note 12 Turbo 接电运行 Android 15，锁定并熄屏 **623 秒**后，仍能通过 USB 新建 SSH 连接。[查看三次连接记录](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/reports/two-device-20261215.md#usb-ssh)。这次使用独立验收包，测试服务只监听本机。 |

[下载 Oria](https://github.com/Audrey-cn/Oria/blob/master/README.zh-CN.md#下载) · [安装 Omarchy](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/initial-install.md#新用户首次安装) · [在自己的网络上测试锁屏重连](https://github.com/Audrey-cn/omarchy-android/blob/main/docs/always-on-home-server.md#锁屏重连测试)

## 我怎么验证结果

| 项目 | 可以核对的记录 |
| --- | --- |
| [RPE Harness](https://github.com/Audrey-cn/rpe-harness/blob/main/README.zh-CN.md) | 导出的文件可信吗？[五轮历史对照](https://github.com/Audrey-cn/rpe-harness/blob/main/reports/v2.3.2/long-horizon-benchmark/README.md)中，同样七步任务，RPE 通过 35/35，模型直接输出通过 24/35。两组判分规则有差异。另有[一次 SQLite 锁冲突的修复](https://github.com/Audrey-cn/rpe-harness/pull/4)。 |
| [Agent Dispatch](https://github.com/Audrey-cn/agent-dispatch) | 什么时候派工更贵？[一次三题试点](https://github.com/Audrey-cn/agent-dispatch/blob/main/docs/52-engineering-pilot.md#实际结果)中，自动派工合计节省 112 个 Token。单看第三题，算上协调和复核，消耗从 401 增至 980。 |
| [Splash](https://github.com/Audrey-cn/splash-m1-turbo) | M1 Max 上，结构化 JSON 的历史峰值为 97.2 tok/s。64K 的 Hermes 会话在提示缓存命中率 99.9% 时达到 65.7–72.0 tok/s。[查看测试条件和一次优化回退](https://github.com/Audrey-cn/splash-m1-turbo/blob/m1-turbo/M1_MAX_TURBO_GUIDE.md)。 |
| [UAEK](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/README.zh.md) | 十题过了九题算通过吗？[一次评测](https://github.com/Audrey-cn/universal-agent-embedding-kit/blob/main/benchmarks/results/capability-runs/mimo_code-capability-run.json)中，有一题超时，整轮仍标作 `partial`。 |

## 浏览器里的小实验

[**开车去月面采集站**](https://audrey-cn.github.io/indie-game-lab/projects/lunar-field-station/) · [渲染拆解](https://github.com/Audrey-cn/indie-game-lab/blob/main/projects/lunar-field-station/docs/RENDERING_BREAKDOWN.md) · [独立游戏实验室](https://github.com/Audrey-cn/indie-game-lab)

<details>
<summary><strong>更多系统、硬件和移植实验</strong></summary>

- 松下笔记本 [CF-SV9](https://github.com/Audrey-cn/cf-sv9-hackintosh) 和 [CF-SV1](https://github.com/Audrey-cn/sv1-hackintosh) 的 OpenCore、ACPI 与显示适配记录。
- [老游戏兼容性研究](https://github.com/Audrey-cn/retro-android-revival)提供 Android 补丁，解释短时电池功耗估算的局限。
- 需要自备游戏数据的移植研究包括 [ARM64 静态重编译](https://github.com/Audrey-cn/srwog-md-android)、[WebGL 界面](https://github.com/Audrey-cn/odin-sphere-port)和[存档保护与界面断言](https://github.com/Audrey-cn/dqb-port)。

| [Agent Dispatch](https://github.com/Audrey-cn/agent-dispatch) | [机战 OG](https://github.com/Audrey-cn/srwog-md-android) |
| --- | --- |
| ![Mirage 桌面](assets/gallery/02_dispatch_zh.webp) | ![Android 移植](assets/gallery/03_srwog.webp) |
| [奥丁领域](https://github.com/Audrey-cn/odin-sphere-port) | [创世小玩家](https://github.com/Audrey-cn/dqb-port) |
| ![WebGL 界面](assets/gallery/04_odin.webp) | ![指令菜单](assets/gallery/05_dqb.webp) |

</details>

## 一起复测

如果换台手机就失败，欢迎提交 [Omarchy 设备报告](https://github.com/Audrey-cn/omarchy-android/issues/new?template=device_report.yml)。写清机型、Android 版本、安装路径和最先卡住的一步就很有帮助。请删掉网络地址、凭据和个人通知。
