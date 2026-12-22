# 河谷余火 · River Valley

> 一款以《人类黎明》为灵感的史前聚落生存经营游戏（Windows x64 可玩版）。
> 从旧石器的第一堆篝火开始，带着一群村民熬过冬天、打退袭击，一路走到铁器时代。

![版本](https://img.shields.io/badge/version-v0.19.0-3f7d4f)
![平台](https://img.shields.io/badge/platform-Windows%20x64-4a6fa5)
![引擎](https://img.shields.io/badge/Unity-6000.6.12f1-222c37)
![构建日期](https://img.shields.io/badge/build-2026--12--20-8a6d3b)
[![下载](https://img.shields.io/github/v/release/halibote-coder/riverfire-valley?label=download&color=2f6fb3)](https://github.com/halibote-coder/riverfire-valley/releases/latest)

![聚落总览](docs/screenshots/1-overview.jpg)

## 快速开始

1. 到 [Releases](https://github.com/halibote-coder/riverfire-valley/releases/latest) 下载 **`RiverValley-v0.19.0-win64.zip`**（约 39 MB），解压到任意目录；
   或者点右上角 **Code → Download ZIP** / `git clone` 本仓库，使用其中的 `game/` 目录。
2. 双击解压出来的 **`RiverValley.exe`** 即可开玩（绿色版，无需安装）。

> - 若 Windows 弹出「Windows 已保护你的电脑」：点 **更多信息 → 仍要运行**（游戏未购买数字签名，不是病毒）。
> - 若杀毒软件误报：把整个 `game/` 文件夹加入白名单。
> - **不要**在压缩包里直接双击 exe，必须先解压。
> - 移动游戏时请把 `game/` 整个文件夹一起移动。

推荐分辨率 **1600×900 或更高**（窗口/全屏均可，界面按 1600×900 基准等比缩放）。

## 版本

| 项目 | 内容 |
| --- | --- |
| 当前版本 | **v0.19.0**（中石器情景版 · Mesolithic Scenario） |
| 构建日期 | 2026-12-20 |
| 引擎 | Unity 6000.6.12f1，Direct3D 11 |
| 平台 | Windows 10 / 11 x64 |
| 包体 | 155 个文件，约 105.9 MB |
| 存档格式 | `river-valley-v1.json`（`format = 2`），旧档可继续读取 |

逐版本变更见 [CHANGELOG.md](CHANGELOG.md)。

## 操作

| 操作 | 按键 |
| --- | --- |
| 平移视角 | `WASD` / 方向键 |
| 缩放 | 鼠标滚轮 |
| 选择村民 / 建筑 / 动物 / 树木 | 鼠标左键 |
| 取消选择、退出当前工具 | 鼠标右键 / `Esc` |
| 暂停 / 继续 | `空格` |
| 镜头回村 | `G` |
| 窗口 / 全屏 | `F11` |
| 作业快捷键 | `1` 砍树、`2` 狩猎、`3` 采集菜单、`4` 划钓鱼区、`5` 手工区 |
| 面板 | `B` 建造、`P` 居民、`T` 科技、`F` 牧群、`J` 纪事、`M` 经营 |

## 内容概览

- **六个时代**：旧石器 → 中石器 → 新石器 → 铜器 → 青铜 → 铁器；每个时代有独立的货物链、建筑与科技分支。
- **43 项科技**：科技页是按时代分泳道的数据流视图，节点从左到右表示前置关系；先点时代科技（陶器、谷种驯育、铜/青铜/铁冶炼）再解锁分支。
- **建造**：按居住 / 生产 / 存储 / 防御 / 精神 / 加工分组；卡片显示建造成本与前置科技，右侧详情列出建造材料、施工工时、耐久、容量、维修材料与周期。同时最多两处工地施工，其余进入队列。
- **居民**：健康 / 营养 / 水分 / 温度 / 体力 / 疲劳 / 士气七项量表；头顶最多两枚状态标记（睡眠不足、缺水、饥饿、寒冷、疾病、士气低落），点击即选中并暂停，可直接吩咐喝水、进食、休息、取暖或照护。六格「随身」物品栏，远离水井/仓棚时会消耗随身补给，回营空闲自动补充。
- **牧群**：8 种家畜（鸡、猪、鸭、羊、牛、马、山羊等）图标换种，超限自动宰杀；幼兽可捕获驯化。
- **狩猎与野生动物**：物种配置驱动成熟、迁徙、灭绝与狩猎结算；动物尸体分新鲜 / 腐烂 / 风干三态，制革架自动处理新鲜尸体，腐烂尸体会传播疾病。
- **贸易**：商队由首领与护卫从河谷南侧步行到现存最老的火塘旁；四档交易每次到访各限一次，抽成随威望下降，磨损过度的工具不进入交易菜单。
- **袭击**：约每两年一波，规模随人口增长；袭击者是地图上的可见单位，会拆门、拆围墙、破门后追杀居民；瞭望塔射击、持矛村民就近回击，「拉响警报」提高火力但需要集结延迟。
- **生存细节**：取暖闭环（村民到达有效火源才恢复体温）、秋冬火塘供暖余量与燃料缺口预警、种子储备与青黄不接时的应急释放、作物日历与果园禁伐、冬季衣物与储粮准备。
- **结局**：熬过三个冬季、人口达到 30、累计生产 8 件铜工具即完成情景；通关后仍可继续研究青铜、铁与钢。

| 建造面板 | 科技数据流 |
| --- | --- |
| ![建造](docs/screenshots/2-build.jpg) | ![科技](docs/screenshots/3-technology.jpg) |

| 居民面板 | 纪事 |
| --- | --- |
| ![居民](docs/screenshots/4-people.jpg) | ![纪事](docs/screenshots/5-journal.jpg) |

## 存档

```
%USERPROFILE%\AppData\LocalLow\River Valley\河谷余火\river-valley-v1.json
```

- 游戏自动存档，升级游戏不会删档；存档不在游戏目录，覆盖/删除 `game/` 不影响存档。
- 想重新开档：删掉该文件（或改名备份）后再进游戏，也可在「经营」里选「开始新局」。
- 反馈问题时请附上同目录下的 `Player.log`。

## 仓库结构

```
├── game/                 可玩版（双击 game/RiverValley.exe）
│   ├── RiverValley.exe
│   ├── RiverValley_Data/  Unity 资源与脚本程序集
│   ├── MonoBleedingEdge/  Mono 运行时
│   └── D3D12/             D3D12 后端
├── docs/
│   ├── screenshots/       界面截图
│   ├── 需求规格说明书-全量重梳版.md
│   ├── 规格实现对照表.md
│   ├── 发包与更新说明.md
│   └── era0-paleolithic.md … era5-iron.md   六个时代的设计稿
├── 玩前必读.txt
├── CHANGELOG.md
└── VERSION
```

> 本仓库是**可玩构建 + 设计文档**的分发仓库，不包含 Unity 工程源码。

## 常见问题

**双击没反应 / 被杀软拦下？**
右键 `RiverValley.exe` → 属性 → 勾选「解除锁定」→ 确定；或把文件夹加入杀软白名单。

**黑屏 / 打不开？**
确认解压在本地磁盘（不要在只读目录或压缩包内运行），并查看 `%USERPROFILE%\AppData\LocalLow\River Valley\河谷余火\Player.log`。

**旧存档能读吗？**
可以。当前存档 `format = 2`，v0.19.0 未改动存档结构。

**可以提 issue 吗？**
可以。请附上版本号（根目录 [VERSION](VERSION)）、`Player.log` 与复现步骤。

---

<details>
<summary>English summary</summary>

**River Valley (河谷余火)** is a prehistoric settlement survival/management game for Windows x64, inspired by *Dawn of Man*. Lead a band of villagers from the first campfire of the Palaeolithic through the Mesolithic, Neolithic, Copper, Bronze and Iron ages: forage, hunt, craft, farm, herd animals, trade with caravans, and defend the settlement against raiders.

- **Play:** download the repo ZIP, extract, run `game/RiverValley.exe` (no install needed). SmartScreen may warn because the build is unsigned — choose *More info → Run anyway*.
- **Requirements:** Windows 10/11 x64, 1600×900 or higher. Built with Unity 6000.6.12f1 (D3D11).
- **Docs:** design docs under `docs/` (Chinese). This repository ships the playable build and documentation, not the Unity source project.

</details>
