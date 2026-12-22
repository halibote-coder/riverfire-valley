# 时代 1「中石器」内容规格（第十五轮）

> 快照：2026-12-11 14:00–14:25。主线程正并行改 `ValleyData.cs` / `ValleyRoutine.cs` / `ValleyRecipes.cs` / `ValleyCrafting.cs`，行号以此快照为准。
> 本文只读推导，未改任何代码。口径：**燧石统一记 `Goods.Stone`**（与现有 `flint-knife` `ValleyRecipes.cs:82`、`flint-spear` 一致）；配方字段以 `ValleyRecipes.cs:8-20`（id/name/goods/site/tech/era/work/output）+ `PartsTable` `P(wood,stone,hide,tannin,flax,wool,coal,bone,ingot,count)` `ValleyRecipes.cs:69-90` 为准；work=工作段数，每段进度 `1+max(0,eff-1)*0.5`（`ValleyCrafting.cs:49-50`，燧石工具 1.15 → 1.075/段）。

## A. 现状核对表（era1 九项科技）

| 科技（`Logs/tech-dump.txt:25-51`） | 需求应有落地（`开发需求.txt:523-531`） | 代码现场 | 判定 |
|---|---|---|---|
| pottery | 水井 + 水的运输/储存 | 水井 `ValleyData.cs:241`、产水 80（旱 48/64）`ValleyDay.cs:374-378`、L2 +3 `ValleyBuildings.cs:44-45`、被动蓄水 +9/座 `ValleyDay.cs:489-491`；储存仅营地库存上限（Water 140）`ValleyData.cs:226-231` + `Capacity()` `ValleySimulation.cs:687-698` | **半落地**：无陶器容器/黏土 |
| stone-polishing | 燧石镰刀、燧石刀 | 仅燧石刀配方 `ValleyRecipes.cs:42` + 物品 `ValleyItems.cs:42`（Knife 1.15/伤害 6）；**无燧石斧/镐/镰刀的 Goods**（`ValleyData.cs:8-15`） | **空壳 3/4** |
| archery | 弓 | 弓配方 `ValleyRecipes.cs:43`（木2+亚麻1），但**亚麻在 era1 无产出**（只有 era2 农田 `ValleyCrops.cs:36,108`）；物品 `ValleyItems.cs:43` 伤害 8 只进近战 `ValleyRaids.cs:255`；猎营只认复合弓 `ValleyDay.cs:389`；**别名错接**：`fish-weirs→archery` `ValleyResearch.cs:132` ⇒ 捕鱼 +15% `ValleyDay.cs:386`、渔台升级需 archery `ValleyBuildings.cs:54-55` | **错接 + 无机制** |
| grain-processing | 干草堆/臼/面粉/面包 | 烘烤炉 Grain→Food×1.15 `ValleyDay.cs:398-400`，但谷物只有农田产、农田 phase 2 `ValleyData.cs:248` ⇒ **era1 炉子无料**；effect 被挂到晒架 ×1.2 `ValleyDay.cs:394` | **空壳 + 错接** |
| pulse-processing | 野生豆类采集烹饪 | **全代码零引用**；豆类种植要 `winter-pulses` `ValleyCrops.cs:11,36`，产出直接 `Goods.Food` `ValleyCrops.cs:108` | **空壳** |
| goat-domestication | 畜栏 + 羊（肉/奶/皮） | 畜栏 `ValleyData.cs:249` 由 tech sites 解锁；L2 +2 头 `ValleyBuildings.cs:48-49`；物种门槛 `ValleyLivestock.cs:59-63,139`；Milk/Wool 枚举存在 `ValleyData.cs:10` | **基本落地** |
| underground-mining | 燧石/铜/锡/铁矿场 | 矿场 `ValleyData.cs:250`、`MineWork` 6.5/段 `ValleyMetallurgy.cs:30-34`；但 `DepositUnlocked` 要求铜矿 `State.metal`（仅 `copper-smelting` 置位 `ValleyResearch.cs:189`）、锡要 bronze、铁要 iron `ValleyMetallurgy.cs:19-21` ⇒ **era1 三种矿脉全建不出**（`ValleySimulation.cs:453`） | **死锁** |
| fortifications | 栅栏/大门/瞭望塔/围墙 | 塔/门/墙 `ValleyData.cs:262-264`；塔 14/s×1.35、射程 7.2 `ValleyRaids.cs:111-121`，gateDown `:109,:157`；**Wall 仅被排除作目标、无阻挡/迟滞** `ValleyRaids.cs:323-325`；**无栅栏** | **半落地** |
| thatching | 茅草屋/存储棚/粮仓/畜栏/织工坊/制衣坊/工坊/泥 | 茅草仓库 `ValleyData.cs:267`、仓棚→粮仓 `ValleyBuildings.cs:40-41`、茅草仓库→仓棚（26→38）`:42-43`；工坊 `ValleyData.cs:253`（phase1→由 thatching 解锁）；纺织厂 `:270`；**无茅草屋**（仅住棚→石屋 Era4 `ValleyBuildings.cs:38-39`）、**无制衣坊**、**无「泥」材料** | **半落地** |

## B. era1 配方表（可直接落 `ValleyRecipes.cs`）

| id | 物品 | site | tech | era | work | 材料 `P(...)` | 数值/说明 |
|---|---|---|---|---|---|---|---|
| flint-axe | 燧石斧（**新增 Goods.FlintAxe**） | Workshop | stone-polishing | 1 | 3 | `P(1,2,0,0,0,0,0,0,Bone,0)` | Tool/Axe eff 1.15，磨损 34、寿命 4 年 |
| flint-pick | 燧石镐（**新增 Goods.FlintPick**） | Workshop | stone-polishing | 1 | 3 | `P(1,2,0,0,0,0,0,0,Bone,0)` | Pick eff 1.15（矿场 6.5→7.5/段） |
| flint-sickle | 燧石镰刀（**新增 Goods.FlintSickle**） | Workshop | stone-polishing | 1 | 2 | `P(1,2,0,0,0,0,0,0,Bone,0)` | Sickle eff 1.15（收割产出 ×1.15） |
| flint-knife | 燧石刀（已有） | Workshop | stone-polishing | 1 | 3 | `P(1,2,…)` 现表 `:82` | Knife 1.15、伤害 6（已在 `ValleyItems.cs:42`） |
| bow | 弓（已有，改料） | Workshop | archery | 1 | 3 | **`P(2,0,1,0,0,0,0,0,Bone,0)`**（木2+皮1，弦用皮条，删现亚麻1） | 远程 9 格、伤害 8、每发耗箭 1 |
| arrow | 箭（**新增 Goods.Arrow**） | Workshop | archery | 1 | 1 | `P(1,1,0,0,0,0,0,0,Bone,0)`，output 5 | 弹药；弓 8 / 复合弓 12 |
| hide-cloak | 皮衣（**新增 Goods.HideCloak**，替换现 `padded-cloak`→`Goods.Clothing` `:44`） | Tannery | stone-polishing | 1 | 3 | `P(0,0,3,1,0,0,0,0,Bone,0)` | 保暖 **0.45**（草衣 0.35 `ValleyItems.cs:52` / 麻衣 0.55 `:53` 之间），磨损 40、寿命 2 年 |
| pottery-jar | 陶罐（**新增 Goods.Clay + Goods.Jar**） | **Workshop**（Kiln 是 era3 `copper-smelting` 解锁，不能用） | pottery | 1 | 2 | `P(0,0,0,0,0,0,0,0,Bone,0)` + clay 2 | 每罐营地 Water 上限 **+3**（封顶 20 罐/+60），见 C-1 |
| sledge | 雪橇（沿用 `State.sledges` 特判，参照 grass-cloak 特判 `ValleyRecipes.cs:131,141`） | Workshop | sledgemaking | 1 | 2 | `P(3,0,0,0,0,0,0,0,Bone,0)` | 冬季每架 **+2** 运力（现为 +3 `ValleyTransport.cs:39`） |
| linen-robe | 麻衣 | Weaver | weaving | 2 | 3 | `P(0,0,0,0,4,0,0,0,Bone,0)` | 保暖 0.55；era2 内容，本轮只保留接口 |

配套（否则配方可制但物品不可用）：`ValleyItems.cs:36-59` 增 5 条 ItemDefinition；`ValleyEquipment.cs:28-33` ToolMaterials 增 FlintAxe/FlintPick/FlintSickle；`ValleyData.cs:226-231` DefaultLimits 按新 Goods 数量追加（断言 `Catalog.Resources.Length == DefaultLimits.Length`）。

## C. 建筑与机制（落点 + 缺口 + 方案）

**C-1 陶器储水**：水上限 = `limits[Water]×人口系数` 与实际仓储取小 `ValleySimulation.cs:687-698`。方案：采集点岸边副产黏土 0.6/段（需 pottery）→ 工坊制陶罐 → `Capacity()` 增 `+3×Quantity(Jar)` 项（封顶 +60）；水井 L2 +3/日 保留。缺口：Clay/Jar 枚举、采集副产、Capacity 项。
**C-2 晒架升级**：现有 Rack L2 只 +1 工位 `ValleyBuildings.cs:58-59`。方案：era1 加第二档（Tech pottery，木3+石2，work7，Effect「干燥单次 18→24」），断言 `ValleyDay.cs:394` 的 18 系数。
**C-3 烘烤炉（谷物加工）**：让 era1 有料——采集点 +0.8 Grain/段（Tech grain-processing）；Oven 已 ×1.15 `ValleyDay.cs:398-400`；把晒架的 `grain-processing ×1.2` `:394` 改为 Oven 产能 ×1.2（语义对齐）。缺口：干草堆/臼/面粉/面包 → 顺延 era2（F-4）。
**C-4 矿场（地下采矿）**：`DepositUnlocked` 改 `ore==Goods.Ore && (State.metal || HasTechnology("underground-mining"))` `ValleyMetallurgy.cs:19-21`；`InitializeMine` `:24-28` 在 `!State.metal` 时 `oreProduct=Goods.Stone`（燧石矿，产出 **2.0 石/段**，避免 6.5/段 的铜量级），`copper-smelting` 后恢复 `Goods.Ore`。另注 `Mine` 的 `WorkCap=1` `ValleyRoutine.cs:219-220` 与 upgrade「工位+1」`ValleyBuildings.cs:76-77` 冲突，需一并改。
**C-5 防御工事**：塔 14/s、7.2 格 `ValleyRaids.cs:111-121`，L2 只 +1 工位 `ValleyBuildings.cs:68-69`。方案：塔 L2 射程→9、伤害→18/s；Wall 增「迟滞」：袭击者进入 Wall 相邻格移动耗时 +40%（或在 `gateDown` 语义中把 Wall 计为第二道门 `ValleyRaids.cs:109,157`）；「栅栏」用 Wall 低配档覆盖（木2、Slots 0、耐久 20），不新增 Site。
**C-6 仓棚/粮仓/工坊/茅草屋**：容量链 26（茅草仓库 ×0.62 `ValleySimulation.cs:690`）→38→44，腐烂 .15→.065→再×.7 `ValleyDay.cs:456-458`。缺口：①新增 `Site.ThatchHut` + `UpgradeSpec{Hut→ThatchHut, Era1, thatching, 木4+秸秆2, work8, Effect「床位 5→6，耐久 +20」}`；②「制衣坊」并入 Tannery（现名制革架 `ValleyData.cs:260`），勿新增 Site；③「泥」无 Goods，建议 plaster 作为升级材料延后。
**C-7 弓箭机制（最关键缺口）**：①狩猎——`Site.Hunt` 分支 `ValleyDay.cs:388-392` 加 `HasTechnology("archery")` ⇒ Fresh ×1.15、`Attack` 概率 ×0.6；`WorkTool/MandatoryRole` 现只认 Spear `ValleyEquipment.cs:168,182-192`，需扩为 Bow|Spear。②袭击射击——在 `ValleyRaids.cs:124-137` 前加远程循环：持 Bow/CompositeBow 且 `Stage==1` 的村民每 0.9s 对 6 格内最近 Raider 造成 `MeleeDamage`（8/12）并 `Spend(Goods.Arrow,1)`，无箭退回近战。③塔射击建议**不耗箭**（避免断箭停机），只村民耗箭。

## D. 派工证据（`ValleyRoutine.cs` 1154 行）

已修（主线程本轮重写）：预约表 `:151-196`（`RebuildReservations` `:154-174`、`ReservedWork` `:176-180`、`ReserveWork` `:188-190`）；同帧原子占位 `:282-284` + 硬上限检查 `:537` ⇒ **「同一帧多人抢同一站」已修**；`building.workers` 只统计生产、排除 transfer/haul `:745-757`（旧口径把搬运算工位的问题已消失）；搬运每堆 ≤2 人 `:650`；粘性 +10 `:552`。

剩余 4 条（建议）：
1. **缺配额层**：`WorkCap` 只按库存阈值返 slots `:199-235`，无「缺口 ÷ 单人次产出」的每类目标人数；食物短缺时 Fish/Gather/Hunt 全拿 +8/+10 加成（`:553-555`、`:570-575`） ⇒ 多渔台同时满员，观感仍是扎堆。修复：`PlanRoutineWork` 开头算 `typeQuota[Site]`，`ChooseProduction` 内同类型已分配 ≥quota 即 `continue`。
2. **缺「同类型 8 格内并发 ≤2×站点数」**：`NearSameType` `:550,:608` 只是「靠近同类 −6」，不是并发计数；3 个相邻渔台可各 2 人。修复：复用 `buildingBuckets` `:52-71`，在 3×3 bucket 累计同类型 `ReservedWork`，超限跳过。
3. **legacy 路径未修**：`routinesEnabled=false` 时 `ValleyDay.cs:190-255` 仍逐人贪心（评分 `:228` 用 `b.workers`、上限 `:224`），无预约无配额 ⇒ 关闭 routine/旧档仍扎堆。修复：legacy 分支复用 `WorkCap`+`reservedWork`，或整体下线。
4. **修缮无独立预约**：`:536` 用 `RoutineWorkCount>=2`（把生产任务也算进去）限修缮，可能出现「2 生产 + 2 修缮」超 slots。修复：独立 `repairReserved` 字典。

## E. 验收断言清单（`ValleyPlayerSmoke` 风格伪代码）

1. 科技闭环：`foreach t in era1: Assert(HasSites(t) || ValleyRecipes.All.Any(r=>r.tech==t) || Whitelist(t))`；`archery` 不进白名单（必须 recipe+远程机制）；`Assert(Canonical("fish-weirs") != "archery")` 且 `Canonical("water-lining") != "pottery"`（`ValleyResearch.cs:126,132`）。
2. 配方可制：备足料 → 循环 `CraftingWork(b,p,1f)` ≥ work 次 ⇒ `Quantity(goods)` +output；缺料 ⇒ 返回 false 且回落旧线（不停机 `ValleyCrafting.cs:43-47`）。
3. 弓：1 猎人 + 弓 + 10 箭，模拟 10 段 ⇒ Arrow 减少、Hunt 产出 ≥ 无弓 ×1.15；0 箭 ⇒ 远程伤害 == 0。
4. 矿场：`era1 && underground-mining` ⇒ `CanPlace(Mine,矿脉格)==""`；`!State.metal` 时 `oreProduct==Goods.Stone` 且 `MineWork` 后 Stone↑；`copper-smelting` 后 == `Goods.Ore`。
5. 陶罐：20 Jar ⇒ `Capacity(Water)` 比无罐 +60；0 罐不变；`Jar` 上限 20。
6. 派工：1000 帧采样 `perBuilding.concurrent ≤ WorkCap`、`sameTypeWithin8Tiles ≤ 2×siteCount`、100 帧内无「同一帧新任务集中到单站」。
7. 时代推进：9 项全研究后 `Era>=1` 且 9 项 `HasTechnology` 全 true（`ValleyResearch.cs:101-111`）。

## F. 与《开发需求.txt》偏差表

| 需求（:行） | 代码现状 | 偏差/处置 |
|---|---|---|
| 陶器→水井+水的运输储存 :523 | 水井有、容器无 | 缺陶罐与黏土；B/C-1 补 |
| 石器抛光→燧石镰刀、燧石刀 :524 | 仅刀 `ValleyRecipes.cs:42` | 斧/镐/镰刀三件 Goods 与配方全缺 |
| 弓箭→弓 :525 | 配方材料亚麻 era1 无产出；弓无远程机制 | 改木2+皮1、加箭与远程（B/C-7） |
| 谷物加工→干草堆/臼/面粉/面包 :526 | 全缺；Oven era1 无料 | 本轮只落「野生谷物→烘烤」，Flour/Bread 顺延 era2 |
| 豆类加工 :527 | 零机制；豆类需 winter-pulses `ValleyCrops.cs:11` | 需新增 recipe 或并入谷物线 |
| 山羊 :528 | 畜栏+物种门槛 OK `ValleyLivestock.cs:59-63` | 奶/毛的配方级产出未核，需补断言 |
| 地下采矿 :529 | era1 建不出矿 `ValleyMetallurgy.cs:19-21` | 死锁，C-4 修 |
| 防御工事 :530 | 有塔/门/墙，无栅栏，墙无阻挡 | C-5 修 |
| 夯土建筑 :531 | 无茅草屋/制衣坊/泥 | C-6 修 |
| 工具配比：弓箭后弓 100% :164 | `ValleyEquipment.cs` 无按角色配额/优先装配 | 需在装备分配处加「弓优先」配额层 |
| 辅助发现 | 草衣需秸秆 3，秸秆仅谷物田产 `ValleyCrops.cs:89` ⇒ **era0 草衣也不可制**；亚麻同理 | 建议 era0/era1 采集点加「野生秸秆/亚麻」副产，否则物品链在时代边界断裂 |
