# 时代 3 · 铜器（第十五轮）落地核对与配方设计

> 只读核对（代码快照 14:20，第十五轮 lead 正在并发改）。证据均为 `文件:行号`，行号以本快照为准。
> **一句话结论**：铜冶炼已能出铜锭，但"铜器"只落到 2 个泛化物品（铜刀/铜剑），且铜剑被 era4 的 `swordmaking` 卡住、伤害未接入战斗；车轮只做出可造物品 `Handcart` 却没有任何运力/模型；驴有品种无 UI 入口；酿酒 0 实现。

## A. 现状核对表（era3 七项科技）

| 科技 | 需求应有 | 代码现状 | 证据 | 判定 |
|---|---|---|---|---|
| copper-smelting 铜冶炼 | 铜矿/炭窑/坑炉/金属匠/工坊/全部铜制工具武器（开发需求.txt:563） | 只 `sites=["Kiln","Smelter"]`；Smelter 可 3 矿+2 炭→2 铜锭；工坊旧线只产 `Goods.Tools`；铜刀/铜剑靠新配方目录产出；**无金属匠建筑**（effect 文案已写"金属匠"） | Resources/Rules/Research.json:380-393、:382；ValleyMetallurgy.cs:106、:132-141、:143-163；ValleyRecipes.cs:49-51 | 部分落地 |
| fruit-tree 果树驯化 | 梨/樱桃/花楸/栗，果园长期收获 | 果园仅秋季产 `Goods.Fresh` 4.2×eff，无树种/无多年生收益 | Research.json:395-405；ValleyCrops.cs:119-126 | 只解锁建筑 |
| rye-domestication 黑麦驯化 | 黑麦作物 | `sites=[]`；`CropKind{Grain,Pulses,Flax}`，无 Rye；田块 UI 只列 2 种 | Research.json:408-416；ValleyCrops.cs:5；ValleyDevelopmentPanel.cs:58 | 未落地 |
| cattle-domestication 牛驯化 | 解锁牛，奶≈3×肉 | 品种与科技映射已在；牛可进畜栏，可作挽畜（+2 调运/头） | ValleyLivestock.cs:41、:52；ValleyTransport.cs:21-31 | 已落地 |
| donkey-domestication 驴驯化 | 解锁驴 + 二轮搬运车 | 品种/科技映射/挽畜计数都已认驴（Breed 有描述"二轮车靠它拉进村"），**但两处 UI 选择表都没有 Donkey**；且无野驴可捕获、无贸易动物 | ValleyLivestock.cs:43、:53；ValleyTransport.cs:26；ValleyBuildPanel.cs:7；ValleyLivestockPanel.cs:23；ValleyWildlife.cs:7、:62-78 | 半落地（买不到） |
| wheel 车轮 | 解锁二轮搬运车 | 旧路：`State.carts` 整数 + `CraftCart()` 旁路按钮（6 木 2 石）；新路：配方 `handcart`→`Goods.Handcart`。双轨并存，**容量公式不认车物品** | ValleyTransport.cs:13、:34-45、:63-92；ValleyGame.cs:1108-1109；ValleyRecipes.cs:51、:89；ValleyItems.cs:110-119（无调用方） | 双轨/无效果 |
| brewing 酿酒 | 酿酒坊 + 啤酒（士气恢复 + 额外需求棘轮） | `sites=[]`，无 `Goods.Beer`、无 `Site.Brewery`、无任何士气/口渴接线 | Research.json:452-461；ValleyData.cs:4-16、:17；ValleyPeople.cs:121-131 | 未落地 |

**横向核对（A 表结论）**：铜刀=有物品+有配方（`ValleyRecipes.cs:49`）；铜剑=有物品+配方但 tech 写成 era4 的 `swordmaking`（`Research.json:487-496`），且 `MeleeDamage` switch 没有 Sword/Knife 分支（`ValleyRaids.cs:231-252`），袭击时也只领 Spear（`:483`）→ 铜剑实际伤害仍为 3，**数值写了没人用**；铜斧/铜镐/铜镰/铜矛=**完全不存在**（Goods 枚举无、配方无、ToolRole 虽已有 Axe/Pick/Sickle/Spear）；二轮车=整数；驴=买不到；酒坊=不存在。

## B. 配方表（按现有 `Recipe {id,name,goods,site,tech,era,work,output, wood/stone/hide/tannin/flax/wool/coal,bone,ingot,ingotCount}`，ValleyRecipes.cs:8-30）

工时换算：`CraftingWork` 每工作段 `craftProgress += 1+(eff-1)*0.5`（ValleyCrafting.cs:48-50），即 **work=4 ≈ 无工具 4 个村民工作日**，配铜刀（eff 1.30）≈3.5 段；材料在完成时才扣（`Craft`, :170-175）。

| id | 名称 | Goods | site | tech | era | work | 材料（P 位） | 产出 | 角色/效率 | 伤害/加成 | 状态 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| copper-knife | 铜刀 | CopperKnife | Workshop | copper-smelting | 3 | 4 | 木1 + 铜锭1 | 1 | Knife / 1.30 | dmg 9 | 已实现 |
| copper-sword | 铜剑 | CopperSword | Workshop | **swordmaking(era4)** | 3 | 4 | 木1 + 铜锭2 | 1 | Sword / 1.30 | dmg 11 | 已实现·门禁错 |
| handcart | 三轮推车 | Handcart | Workshop | wheel | 3 | 5 | 木10 + 石2 | 1 | — | 运力 +4 | 已实现·无效果 |
| copper-axe | 铜斧 | **CopperAxe**（新增） | Workshop | copper-smelting | 3 | 4 | 木1 + 铜锭1 | 1 | Axe / 1.30 | dmg 8 | 建议 |
| copper-pick | 铜镐 | **CopperPick**（新增） | Workshop | copper-smelting | 3 | 4 | 木1 + 铜锭1 | 1 | Pick / 1.30 | dmg 7 | 建议 |
| copper-sickle | 铜镰 | **CopperSickle**（新增） | Workshop | copper-smelting | 3 | 3 | 木1 + 铜锭1 | 1 | Sickle / 1.30 | dmg 5 | 建议 |
| copper-spear | 铜矛 | **CopperSpear**（新增） | Workshop | copper-smelting | 3 | 4 | 木1 + 铜锭1 | 1 | Spear / 1.30 | dmg 10 | 建议 |
| copper-tool | 铜工具（兜底） | Tools | Workshop | copper-smelting | 3 | 3 | 铜锭1 | 1 | Unassigned / 1.15 | — | 保留旧线 |
| beer | 啤酒 | **Beer**（新增） | **Brewery** | brewing | 3 | 3 | 谷2 + 水1 | 1 | 消耗品 | 士气 +8/人/日 | 建议 |
| leather-armor | 皮甲 | **LeatherArmor**（新增） | Tannery | leather-armor | 3 | 5 | 皮4 + 单宁1 + 铜锭1 | 1 | Armor / 1.0 | 减伤 20%、保暖 1.2 | 建议（与计划冲突，见 F） |

材料/效率口径：铜锭=`Goods.Copper`（Smelter 3 矿+2 炭→2 锭，ValleyMetallurgy.cs:132-141）；效率/伤害沿用 `ValleyItems.cs:45-50` 的 Copper 档（1.30 / dmg 9·11，wear 52·58，6 年）；新铜器统一 wear 52 / 6 年，避免比铜刀更耐久。`parts` 用 `P(wood,stone,hide,tannin,flax,wool,coal,bone,ingot,ingotCount)`（ValleyRecipes.cs:74-92），啤酒需给 `Recipe/Parts` 增加 `water` 字段（当前无此位，只有 grass-cloak 特判秸秆，:129、:145、:158）。

## C. 建筑与机制

1. **金属匠/铁匠铺（缺口）**：`Catalog.Sites` 有 `Workshop/Tannery/Weaver/...` 但**没有 Metalsmith/Blacksmith**（ValleyData.cs:17、:255-269）。建筑解锁靠 `BuildingTechnology(site)` 反查研究表 sites（ValleySimulation.cs:415-420；ValleyResearch.cs:158），所以新增建筑必须同时改 Research.json。建议：`new Definition("金属匠","Metalsmith","冶炼铜锭并锻造铜制工具与武器",8,4,3,2,3,Talent.Artisan)`（构造签名 ValleyData.cs:199-206，phase=era 与 Orchard/StoneHut 一致）；Research.json:389-392 的 copper-smelting sites 追加 `"Metalsmith"`；`CraftSites`（ValleyCrafting.cs:10、:14）与 `AutoPick` 的 Workshop 分支（ValleyRecipes.cs:179-205）把铜器配方迁到 Metalsmith，Workshop 只留车与旧工具。铁匠铺留 era5（计划 4 行"铁匠铺"）。
2. **酿酒坊（该新增）**：`new Definition("酿酒坊","Brewery","用谷物与水酿啤酒，恢复士气并成为额外需求的棘轮",8,4,3,2,3,Talent.Artisan)`；`Site` 末尾追加 `Brewery`（枚举尾部追加，旧档安全，ValleyData.cs:17）；Research.json:452-461 的 brewing sites 改为 `["Brewery"]`；`Catalog.Resources` 尾部追加"啤酒"（:217-221）。士气钩子挂 `UpdateMorale`（ValleyPeople.cs:121-131）：`+8/人/日`（有啤酒且当日未饮），并加 `State.brewingEver` 布尔（需求.txt:37 棘轮：断供后 `-3/人/日`）。啤酒恢复口渴（需求.txt:105），走饮水结算而非 `Goods.Water`。
3. **车轮 → 从整数到物品**：把 `State.carts`（ValleyData.cs:187）迁成 `Goods.Handcart` 数量；`SaveFormat` 升 3（现为 2，ValleyData.cs:214），旧档迁移 `carts = n` → 发 n 件 Handcart。`TransportCapacity` 改为 `7 + ValleyItems.BestVehicleBonus(this) + min(6, DraftAnimals()*2) + 冬季雪橇*3`（现公式 ValleyTransport.cs:37-40；`BestVehicleBonus` 已写好但无调用方，ValleyItems.cs:110-119）；同时删掉旁路 `CraftCart/CanCraftCart`（ValleyTransport.cs:63-92）与 ValleyGame.cs:1108-1109 的按钮，避免双轨刷车。是否需挽畜：`Handcart` 建议 `requiresDraft=false`（人力三轮），把挽畜留给 era4 Wagon/驴车；若要贴合需求.txt:571/573，则 `requiresDraft=true` 且必须有驴/马/牛。
4. **驴解锁路径**：最短路径是 `AnimalChoices` 加 `Livestock.Donkey`（ValleyBuildPanel.cs:7、ValleyLivestockPanel.cs:23）——`SetLivestock` 只花石料就"引进 2 只"（ValleyLivestock.cs:133-166），不依赖野捕；`DraftAnimals` 已数为挽畜（ValleyTransport.cs:21-31）。若要贴合需求.txt:334"野马/野驴"，再加 `WildlifeKind.WildDonkey` + `DomesticationPossible/DomesticatedSpecies` 映射（ValleyWildlife.cs:7、:62-78），捕获流程复用现有幼兽回收。

## D. 运输模型（三轮推车 Handcart）——建议，不改代码

- **视图落点**：新建 `Assets/Scripts/ValleyVehicleView.cs`（partial 或静态工具），**父节点必须挂 `actor.root`**（`ActorView.root`，ValleyActionView.cs:25-44），不要挂 `body`（`body` 是步态/作业姿势节点，会随摆臂上下抖）。根节点旋转由 `actor.rotation = LookRotation(-facing)` 设定（ValleyActionView.cs:606）→ 模型正面朝 **local -z**（现有搬运物也在 z=-.24 前方，:99-101），所以**车挂在村民身后 = local +z**。
- 挂点：`localPosition (0, 0.02, +0.62)`、`localRotation identity`（村庄地面 y=0，root 已在瓦片世界坐标）。半径 ~0.30 m 的车斗不会与 0.62 m 后的村民穿插。
- 构成（全部程序化；`Part(parent,name,color,pos,size,pitch)` 见 ValleyVillageView.cs:300-306，底层 `Solid` 只造 Cube，ValleyActionView.cs:298-305）：
  - 轮：新增 `Cylinder(parent,mat)`（`GameObject.CreatePrimitive(PrimitiveType.Cylinder)`，轴 y 默认，`localRotation = Euler(0,0,90)` 转成绕 x）。后轮 2 只：半径 .30、厚 .06、`x=±.42, y=.30, z=+.06`；前轮 1 只（三轮）：半径 .14、`x=0, y=.14, z=-.34`。轮圈色取深木 `(92,62,38)`，轮毂 `(60,40,26)`。
  - 车斗：底 `(.74,.06,.42)` @ `(0,.34,+.02)`；左右板 `(.06,.22,.42)` @ `x=±.37, y=.45`；前后板 `(.74,.22,.06)` @ `z=+.23 / -.19, y=.45`；木色 `(147,98,57)`（与现有道具一致，ValleyVillageView.cs:255-260）。
  - 车辕 2 根：`(.05,.05,.56)` @ `x=±.26, y=.40, z=-.26`（朝村民方向伸出，顶端 -0.54 接近村民手部）；再补 1 根横撑 `(.62,.05,.06)` @ `y=.40, z=-.50`。
  - 车轮转动：仅视觉，`轮.localRotation *= Euler(speed*dt/radius*57.3,0,0)`，可省。
- **显示时机**：在 `PoseRoutineCarry`（ValleyVillageView.cs:201-210）里按 `task.transfer || task.haul` 且 `sim.Quantity(Goods.Handcart) >= 1` 显示（transfer 走同一姿势分支，:203 已判 transfer）；`MakeRoutineEquipment` 旁的 `SetRoutineEquipment` 只切手上道具，车走独立开关，避免进 `routineProps` 字典（:236-260）。村民销毁/ActorView 回收时随 root 一起销毁（车为 root 子节点，无需额外清理）。
- 备选（更省事）：不建实体，只在 `TransportBreakdown` 文案里显示"三轮推车 ×n（+4）"；但任务要求"挂在村民身后"，推荐实体方案。

## E. 验收断言清单（伪代码，复用 ValleyPlayerSmoke 风格 :583-596）

```
// 1 铜冶炼链路
sim.Research("copper-smelting");  smelter = Fixture(Site.Smelter,15,12);
stock(Ore,12); stock(Coal,8);  AdvanceDays(4);
Assert(Quantity(Copper) >= 2, "冶炼炉 3 矿+2 炭应出 2 铜锭");
// 2 铜刀配方（材料/工时/产物）
ws = Fixture(Site.Workshop,18,12); stock(Copper,2); stock(Wood,2);
ws.recipeId = "copper-knife";  AdvanceWorkSegments(4);
Assert(Quantity(CopperKnife) == 1 && Wood == 1, "铜刀=木1+铜锭1，work=4");
// 3 铜剑门禁：era3 不应可选，研究 swordmaking 后才出现
Assert(!RecipesFor(ws).Exists(r => r.id=="copper-sword"), "铜剑不得早于 swordmaking 出现");
sim.Research("swordmaking"); Assert(RecipesFor(ws).Exists(r => r.id=="copper-sword"), "研究后铜剑出现");
// 4 铜剑伤害接入（现状断言会失败 → 修复目标）
Assert(MeleeDamage(swordOwner) == 11, "持铜剑近战伤害应为 11，不是 3");
// 5 车轮：可造物品 + 运力 +4 + 旧整数迁移
before = TransportCapacity();  sim.Add(Handcart,1);
Assert(TransportCapacity() == before + 4, "一辆三轮推车 +4 运力");
Assert(Quantity(Handcart) <= 0 || IdleCarts == 0, "不再出现 carts 与 Handcart 双计");
// 6 驴：研究后畜栏可引进，并计入挽畜
sim.Research("donkey-domestication"); barn = Fixture(Site.Barn,10,10);
Assert(SetLivestock(barn, Livestock.Donkey) == "", "驴驯化后应能引进驴");
Assert(DraftAnimals() >= 2, "2 头成年驴应被算作挽畜");
// 7 酿酒：建筑解锁 + 生产 + 士气 + 棘轮
Assert(Unlocked(Site.Brewery), "brewery 需在 brewing.sites 中登记");
stock(Grain,10); stock(Water,10); brew = Fixture(Site.Brewery,20,10);
AdvanceDays(2); Assert(Quantity(Beer) >= 1, "酿酒坊应产出啤酒");
m = MoraleBefore; Assert(MoraleAfter > m, "有啤酒时士气应上升");
sim.Spend(Beer, all); AdvanceDays(3); Assert(State.brewingEver && MoraleAfter2 < MoraleAfter, "断供后应因棘轮下降");
// 8 模型：拖运时车在身后
walker = WorkerHauling();  Assert(ActorHasVehicle(walker) && VehicleLocalZ(walker) > 0, "三轮推车应挂在村民身后 (+z)");
```

## F. 与《开发需求.txt》偏差表

| # | 需求 | 现状 | 证据 |
|---|---|---|---|
| 1 | 铜冶炼解锁铜矛/铜斧/铜镐/铜刀/铜镰（:563） | 只有铜刀、铜剑；矛/斧/镐/镰 0 实现 | Research.json:382；ValleyData.cs:4-16；ValleyRecipes.cs:49-51 |
| 2 | 铜冶炼解锁"金属匠"（:563） | 文案有、建筑无、sites 无 | Research.json:382、:389-392；ValleyData.cs:255-269 |
| 3 | 车轮解锁二轮搬运车（:573） | 双轨：旧 `carts` 按钮 + 新 Handcart 物品；运力公式不认车物品，`BestVehicleBonus` 无调用方 | ValleyTransport.cs:37-45、:83-92；ValleyGame.cs:1108-1109；ValleyItems.cs:110-119 |
| 4 | 驴驯化解锁驴+二轮车（:571） | 品种/科技/挽畜已认驴，UI 选择表无驴，玩家无法引进 | ValleyLivestock.cs:43、:53；ValleyBuildPanel.cs:7；ValleyLivestockPanel.cs:23 |
| 5 | 酿酒坊+啤酒+士气+额外需求棘轮（:575、:35-37） | 0 实现（无 Good/Site/建筑/钩子） | Research.json:452-461；ValleyData.cs:4-17；ValleyPeople.cs:121-131 |
| 6 | 啤酒恢复水分、牛奶不恢复（:105） | 未见啤酒；牛奶是否进饮水结算需核 ValleyDay 饮水段 | ValleyData.cs:4-16（无 Beer） |
| 7 | 铜制武器形成伤害梯度（:563 与计划 3.3） | 铜剑 dmg11 只写在 ItemDefinition，战斗 switch 无 Sword/Knife 分支，实际 3 | ValleyItems.cs:46；ValleyRaids.cs:231-252、:483 |
| 8 | 皮甲（计划 3.4 将皮甲列 era4：皮4+青铜1） | 本轮要求"皮甲配方"，与计划时代冲突；若 era3 需铜锭替代青铜 | 计划 4 行矩阵；ValleyRecipes.cs:44（皮革衣现产 LinenRobe，属 bug） |
| 9 | 黑麦（:408-416 effect） | 无 CropKind、无配方/产出 | Research.json:408-416；ValleyCrops.cs:5 |
| 10 | 果树（:397） | 果园只产 Fresh，无果树品类/多年生机制 | ValleyCrops.cs:119-126 |
| 11 | 旧档格式号升 3（计划 5） | 仍为 2 | ValleyData.cs:214 |
| 12 | 纺织厂支撑麻衣/棉衣（计划 3.4） | Weaver 建筑已定义，但 weaving(era2) sites 为空 → `Unlocked(Weaver)` 恒 false，麻衣/棉衣无法造 | ValleyData.cs:269；Research.json:345-353；ValleySimulation.cs:415-420 |

## 落地优先级（给 lead）

- **P0 修错**：铜剑门禁改 `copper-smelting`（或把 swordmaking 提前到 era3 但别卡铜剑）；`MeleeDamage` 加 `Sword=11/Knife=9`；`BestVehicleBonus` 接进 `TransportCapacity`；删 `CraftCart` 旁路。
- **P1 补齐时代内容**：新增 CopperAxe/CopperPick/CopperSickle/CopperSpear 的 Goods+配方；`AnimalChoices` 加 Donkey；`CropKind.Rye` + 冬季田块；果园按果树年份给收益。
- **P2 新建筑**：Metalsmith（铜器产线）+ Brewery（啤酒/士气棘轮）；两者都要动 Research.json sites（否则 Unlocked 永假）；SaveFormat→3 做 carts→Handcart 迁移。
- **P3 表现层**：`ValleyVehicleView` 三轮车（+z 挂点），`ValleyVillageView.PoseRoutineCarry` 开关。
