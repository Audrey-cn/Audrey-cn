<div align="center">

# Audrey’s Cyber Lab · 赛博折腾实验室

**只要有 CPU，就值得折腾点不讲道理的事。**

我把主机游戏搬上手机，让旧手机跑 Linux，也给 AI Agent 搭自己的工作台。<br>
好玩的可以试玩，能跑的留下复现步骤。

[**试玩原创游戏**][play] · [**看一次主机移植复盘**][port-log] · [**走进 Oria**][oria]<br>
[English](README.md) · **简体中文**

<picture>
  <source media="(max-width: 600px)" srcset="assets/cyber-lab-mobile.svg">
  <img src="assets/cyber-lab.svg" alt="三座实验台：设备、游戏、Agent" width="100%">
</picture>

</div>

---

## 01 / 游戏与主机移植

**先玩一局。** [Indie Game Lab][games] 是三款原创单文件游戏：月面采集站、半夜扫地机和魔女猫球。可[直接玩][play]，下载单文件也能离线打开。

**再看一台主机怎么装进口袋。** 在 [机战 OG：月之民][srw] 里，我把 PS4 游戏的执行路径移到 Android ARM64，试着让触摸能直接点中战术格，而不是在画面上盖一套手柄。下面是项目记录的实机画面；可玩构建另需自备游戏数据（BYOG）。

[![《月之民》在 Android 设备上的战斗画面][srw-shot]][port-log]

<details>
<summary>同一实验台：浏览器主机移植、老安卓游戏复活</summary>

- [奥丁领域][odin]：保留原生菜单的手绘层次，重做触控、手柄与键鼠切换。
- [勇者斗恶龙：建造者][dqb]：把建造与挖掘的落点对齐，也把制作菜单做得更像在用主机。
- [Retro Android Revival · 源码与文档][retro]：用真机功耗、帧率和昼夜场景做老游戏适配记录。

</details>

## 02 / Agent 工作台

我想让 Agent 的执行**看得见、验得了**：谁做了什么、结果是什么、哪里需要我点头。

- [**Oria · 光屿**][oria] 是我打开来工作的桌面。多个 Agent 可以并行，差异、测试和验证放在一起看。
- [**Mirage / Agent Dispatch**][dispatch] 是模型接入和派工中心：按任务选资源，把回执收回来。
- [**RPE Harness**][rpe] 做执行验收。[同题基准与原始记录][rpe-evidence]区分了配对题与扩展题。

<details>
<summary>同一实验台：可嵌入工具与 M1 本地推理</summary>

- [Universal Agent Embedding Kit][uaek]：把上下文、任务路由和评测做成可嵌入的能力模块。
- [Splash M1 Turbo][splash]：给 M1 上的本地推理做优化。[M1 Max 实测][splash-evidence]分别记录 JSON、64K Agent 会话与其他负载，不拿峰值代替实用速度。

</details>

## 03 / 旧硬件的新用法

[**Omarchy Android**][omarchy]：把完整的 Linux 工作环境塞进一部安卓手机，合上工作界面之后，还能试着让它当口袋服务器。[CF-SV1][sv1] 和 [CF-SV9][sv9] 则是两台松下小本子的兼容性笔记，从触摸板写到睡眠和音频。

---

```yaml
# $ cat ~/.audrey/lab_manifest.yml
operator: Audrey
rules:
  - 真机跑过，再下结论
  - 测量条件和结果一起留档
  - 能本地跑的，就把选择留给用户
```

手边也有一台闲置设备？带上型号、系统和复现步骤来聊。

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
