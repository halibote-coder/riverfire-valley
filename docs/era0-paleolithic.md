# 时代 0·旧石器 落地规格（第十五轮）

证据快照 2026-12-11 14:20。项目 `E:/human/河谷余火`，C#5。依据：`Docs/第十五轮-时代内容重构计划.md` §3.1-3.5、§4 era0 行；`开发需求.txt` 71-75/82-111/504-518/138/208/554。`Check` 目前不存在，最近骨架是 `Assets/Scripts/ValleyPlayerSmoke.cs:593 FailVerification`，建议新增 `Assets/Scripts/ValleyChecks.cs`。

## A 现状核对表（era0 八项科技）

| 科技 id | 名称 | 现状 | 缺口 |
|---|---|---|---|
| bone-tools | 骨制工具 | 已接：猎营兽皮 +1/段（`ValleyDay.cs:390`）、采集点/猎营升 2 级 +1 工位（`ValleyBuildings.cs:50-51,56-57`）；骨矛/骨鱼叉配方已录（`ValleyRecipes.cs:35-36`） | `Goods.Bone` 全局无产出：`ValleyCorpses.cs:77-87` 只产 Fresh/Hide，骨矛 2 骨不可得 |
| composite-tools | 复合工具 | 已接：伐木 20→23（`ValleyDay.cs:384` 经别名 coppice→composite-tools，`ValleyResearch.cs:133`）、石斧/燧石矛配方（`ValleyRecipes.cs:33,38`）、伐木点升 2 级（`ValleyBuildings.cs:52-53`） | 无燧石斧/燧石镐物品（`ValleyData.cs:6-16` 仅 StoneAxe/FlintSpear），需求 504-518 三件套只落两件 |
| slingmaking | 投石索制作 | 半壳：配方 Sling（`ValleyRecipes.cs:37`）、ToolRole.Sling 已入枚举（`ValleyEquipment.cs:8`） | `ValleyRaids.cs:242-247` 只按 Spear/Axe/Pick/Sickle/FishHook 取伤害，Sling 无战斗/狩猎效果 |
| food-drying | 食物干燥 | 已接：晒架 18 鲜食×0.86→干粮（`ValleyDay.cs:393-395`）、晒架升 2 级（`ValleyBuildings.cs:58-59`）；干粮永不腐（仅 Fresh 每日 -15%/仓棚 -6.5%，`ValleyDay.cs:455-457`） | 晒架 Phase=0（`ValleyData.cs:246`）→ `Simulation.Unlocked` 对 Phase0 恒真（`ValleySimulation.cs:415-420`），科技对建造零门槛 |
| dog | 驯狗 | 别名可通（`ValleyResearch.cs:127` dog-taming→dog，`ValleyDogs.cs:28`）；TameDog 手动驯养 hp45（`ValleyDogs.cs:61-82`） | effect 写"狼幼崽自行来到聚落"，实现是按钮驯养；HP 45 低于需求 82-111 的 125/112 |
| tanning | 制革 | 已接：制革架 Hide→Clothing 0.5×、单宁 0.6/皮（`ValleyDay.cs:400-414`）、制革架升 2 级（`ValleyBuildings.cs:60-61`） | 单宁采集不看科技（`ValleyDay.cs:382` 春季无条件）；制革架 Phase=0 不受门槛；皮衣错接到 `Goods.LinenRobe`（`ValleyRecipes.cs:44`）与麻衣同物 |
| spirituality | 精神信仰 | 已接：图腾每座士气 +0.38/日、上限 2 座（`ValleyPeople.cs:125-127`）、威望 +4（`ValleySimulation.cs:373`）；真正科技落点是议事堂升 2 级（`ValleyBuildings.cs:62-63`） | 图腾 Phase=0（`ValleyData.cs:258`），不研究也能建 |
| sledgemaking | 雪橇制作 | 旧路径：3 木造雪橇（`ValleyTransport.cs:55-81`），冬季每雪橇 +3 运力（`:37-40`）；木拖车配方已录（`ValleyRecipes.cs:39`） | `Goods.WoodCart` 无消费者：`WarmthOf`/`BestVehicleBonus`（`ValleyItems.cs:103-120`）零调用，运力仍是旧 7+6×车+3×雪橇 |

**六条硬结论**：① `ValleyCrafting.cs:43 CraftingWork` 全项目零调用，配方表是死代码，`ValleyDay.cs:400-426` 仍走旧产线；② 工坊 Phase=1 且只由 thatching 解锁（`ValleyData.cs:253`；`Rules/Research.json:271-284` sites 含 Workshop），era0 全部工坊配方在夯土建筑前不可造；③ 骨/秸秆 era0 无来源（Bone 无产出，Straw 仅谷物 `ValleyCrops.cs:89,103`），骨矛与草衣卡料；④ 建筑科技门槛对 Phase0 全部失效；⑤ 战斗伤害硬编码在角色上（`ValleyRaids.cs:242-247`），`ItemDefinition.damage` 未接；⑥ 保暖仍是布尔冬衣（`ValleyDay.cs:498,513-514`），新三档服装无效。

## B era0 配方表（可直接写 Recipes.json；`work`=工作段）

| id | 物品 | site | tech | era | 木 | 石 | 骨 | 皮 | 单宁 | 亚麻 | 羊毛 | 秸秆 | 工时 | 输出 | toolRole | 伤害 | 保暖 | 运力 | 需挽畜 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| stone-axe | 石斧 | Workshop | composite-tools | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | Axe | 8 | 0 | 0 | false |
| fishing-rod | 钓竿 | Workshop | composite-tools | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 1 | Rod | 0 | 0 | 0 | false |
| bone-spear | 骨矛 | Workshop | bone-tools | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | Spear | 6 | 0 | 0 | false |
| bone-harpoon | 骨鱼叉 | Workshop | bone-tools | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 0 | 0 | 2 | 1 | FishHook | 0 | 0 | 0 | false |
| sling | 投石索 | Workshop | slingmaking | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 1 | Sling | 4 | 0 | 0 | false |
| flint-spear | 燧石矛 | Workshop | composite-tools | 0 | 1 | 3 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | Spear | 7 | 0 | 0 | false |
| flint-knife | 燧石刀 | Workshop | stone-polishing | 1 | 1 | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 1 | Knife | 6 | 0 | 0 | false |
| grass-cloak | 草衣 | Workshop | （空） | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 3 | 2 | 1 | — | 0 | 0.35 | 0 | false |
| wood-cart | 木拖车 | Workshop | sledgemaking | 0 | 6 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 4 | 1 | — | 0 | 0 | 2 | false |
| leather-cloak | 皮衣 | Tannery | tanning | 1 | 0 | 0 | 0 | 3 | 1 | 0 | 0 | 0 | 3 | 1 | — | 0 | 0.50 | 0 | false |

**逐条用途与数值**（效率取计划 §3.3，空手 3）：
- 石斧：唯一伐木正效率入口——无 Axe 时伐木点效率 ×0.25（`ValleyDay.cs:346-363` 强制工具门槛）；效率 1.0、耐久 30 使用、4 年（`ValleyItems.cs:36` 已录 1.05/30/4）。
- 钓竿：渔台 FishHook 门槛；效率 1.10、耐久 26、3 年（`ValleyItems.cs:37`）。**用皮 1 代替计划的亚麻 1**：亚麻驯化 era=2（`Rules/Research.json:312-315`），era0 无亚麻来源（G5）。
- 骨矛/骨鱼叉：猎营 Spear、渔台 FishHook 门槛；效率 1.05/1.08、伤害 6、耐久 28/26、3 年。前置是骨：屠宰需在 `ValleyCorpses.cs:77-87` 增 `corpse.bone*keep` 产出（Corpse 类 `:7-15` 加 `public float bone`）。
- 投石索：伤害 4（低于骨矛 6、燧石矛 7），效率 1.0、耐久 20；须在 `ValleyRaids.cs:242-247` 增 `case ToolRole.Sling: damage = 4f`。
- 燧石矛：era0 最强近战，伤害 7、效率 1.15、耐久 40、5 年（`ValleyItems.cs:41`）。
- 燧石刀：era1（石器抛光），伤害 6、效率 1.15、耐久 34（`ValleyItems.cs:42`）。
- 草衣：era0 手工、无科技、不占工坊，秸秆 3、2 工作段、保暖 0.35；秸秆需 era0 来源（见 C）。
- 木拖车：木 6 + 皮 1（兽筋捆扎，替代计划"枝 2"），4 工作段、+2 运力、不需挽畜、可手拖。
- 皮衣：皮 3 + 单宁 1、保暖 0.50，制革架产；不得复用 `Goods.LinenRobe`（现 `ValleyRecipes.cs:44` 是错接）。

## C 建筑与机制落点

| 机制 | 落点 | 建议数值/改法 |
|---|---|---|
| 食物干燥 | 晒架 `ValleyDay.cs:393-395`：18×效率 鲜食 → ×0.86 干粮；干粮零腐坏，鲜食 -15%/日（仓棚 -6.5%，`:455-457`） | 保留 0.86；晒架 Phase 1，门槛 food-drying；干粮容量不变 |
| 制革 | 制革架 `ValleyDay.cs:400-414`：Hide→Clothing 0.5×、单宁 0.6/皮；单宁采集 `:382` 春季 +0.9/段 | 产线切 `CraftingWork`（`ValleyCrafting.cs:43-63`）；单宁加 `HasTechnology("tanning")` 或产量 0.9→0.5；制革架 Phase 1 |
| 精神信仰 | 图腾士气 +0.38/日·座、上限 2（`ValleyPeople.cs:125-127`）；威望 +4/座（`ValleySimulation.cs:373`）；议事堂 2 级 +1 工位（`ValleyBuildings.cs:62-63`） | 图腾 Phase 1，门槛 spirituality；建材 木4+皮2（`ValleyData.cs:258`）不变；+0.38 合理（满 2 座 ≈ 冬衣级补正） |
| 驯狗 | 猎营 TameDog（`ValleyDogs.cs:61-82`）：2 鲜食+1 皮、2 日冷却、上限 `2+猎营等级+min(2,Era)` | 研究 dog 后猎营每 3 日自动来 1 犬（替代手动按钮）；HP 45→125/112（需求 82-111）；不占食物/床位 |
| 雪橇制作 | 旧 `State.sledges` + CraftSledge 3 木（`ValleyTransport.cs:55-81`）；容量 `7+DraftedCarts*6+冬 sledges*3+min(6,挽畜*2)`（`:37-40`） | 改 `7 + BestVehicleBonus + (冬? sledges*2:0) + min(6, 挽畜*2)`；木拖车 +2 走 BestVehicleBonus（不叠加） |
| 复合工具 | 石斧/燧石矛配方（B 表）+ 伐木 20→23 + 伐木点 2 级（`ValleyDay.cs:384`，`ValleyBuildings.cs:52-53`） | 追加 FlintAxe（效率 1.15）或明确 StoneAxe 即燧石斧；补 FlintPick（1.15），否则矿场 era0-2 无工具升级 |

## D 服装：草衣保暖 0.35 如何进冬季失温

现状：`ValleyDay.cs:481-484` 火塘仅布尔、`:498 dressed = p.attire==Attire.Winter`、`:513-514` 冬季 `cold = 15 - (housed?8:0) - (dressed?12:Armor?3:0) - (warmth?14:0)`，草衣/麻衣/棉衣全不参与。要改五处（仅建议）：
1. `ValleyPeople.cs:180-184 WinterClothingAvailable`：由只查 `Goods.Clothing` 改为 `Quantity(GrassCloak)+Quantity(LinenRobe)+Quantity(WoolCoat)+Quantity(Clothing) ≥ 已穿数+1`。
2. `ValleyPeople.cs:186-191 DesiredAttire`：按"可用最优件 warmth"决定穿衣，warmth<0.35 不穿、≥0.55 记 Winter。
3. `ValleyPeople.cs:193-199 ReconcileWinterClothing`：按 health 排序分配，`person.wardrobe` 记物品枚举。
4. `ValleyDay.cs:498` 删布尔 `dressed`，改 `float w = ValleyItems.WarmthOf(BestOwnedCloak(p))`（`ValleyItems.cs:103-108` 已有）。
5. `ValleyDay.cs:513-514` 改 `cold = 15 - (housed?8:0) - (火塘?14:0) - w*16`：草衣 5.6 / 麻衣 8.8 / 棉衣 12.8 / 旧 Clothing 8.0；草衣+火塘可过冬、单草衣仍掉温。`Villager.Warmth=100-cold`（`ValleyData.cs:62`）不用改。

## E 运输：木拖车/雪橇在 era0 的获得与装卸

- 获得：研究 `sledgemaking`（cost 5，`Rules/Research.json:162-170`）→ 工坊按 B 表 `wood-cart` 制 1 件 → 入 `Goods.WoodCart` 库存（须先解决 A② 工坊 era0 可建）。旧 `CraftSledge`（3 木）保留为雪橇快速路径，仅冬季生效。
- 容量：`TransportCapacity = 7 + ValleyItems.BestVehicleBonus(State) + (冬季 ? State.sledges*2 : 0) + Math.Min(6, 挽畜*2)`；`BestVehicleBonus` 取库存 ≥1 的最高一件、不叠加（`ValleyItems.cs:110-120`）；木拖车 +2、requiresDraft=false。
- 加载/卸载：新增 `State.vehicles`（`ValleyData.cs:187` 现只有 `carts, sledges` 两整数）与 `ValleyVehicleView` 程序化模型；采集点/伐木点产出先写"在途临时存储"（上限=车辆 bonus），回营入库；车辆拆除/损毁则在途物资掉原地（需求 71-75）。`ValleyTransport.cs` 不改公式则 +2 是死数据。

## F 验收断言清单（`Check("...", 条件)` 伪代码）

```
Check("era0 八科技均可研究且非入口", ResearchTable.technologies.Where(t=>t.era==0).All(t=>!t.entry && t.requires.Length==0 && t.cost>0));
Check("骨制工具解锁骨矛/骨鱼叉", sim.Research("bone-tools").Length==0 && sim.RecipesFor(workshop).Any(r=>r.id=="bone-spear") && sim.RecipesFor(workshop).Any(r=>r.id=="bone-harpoon"));
Check("屠宰产骨", ButcherOneCorpse(camp,1f) && sim.Quantity(Goods.Bone)>=1);
Check("复合工具：伐木 20→23 且解锁石斧/燧石矛", sim.Research("composite-tools").Length==0 && WoodPerSegment()==23 && sim.RecipesFor(workshop).Count(r=>r.tech=="composite-tools")>=2);
Check("投石索有战斗伤害", sim.Equip(Goods.Sling) && sim.MeleeDamage(holder)==4);
Check("食物干燥：18 鲜食→15.48 干粮且干粮不腐", sim.Stock(Goods.Fresh,18) && Work(Site.Rack)==1 && Math.Abs(sim.Quantity(Goods.Food)-15.48f)<.01f && !Spoils(Goods.Food));
Check("驯狗仅需 dog 科技", !sim.DogsUnlocked && sim.Research("dog").Length==0 && sim.DogsUnlocked);
Check("制革需 tanning 才可采单宁", Season==0 && !sim.HasTechnology("tanning") && sim.Quantity(Goods.Tannin)==0);
Check("精神信仰：图腾士气 +0.38/座上限 2", Build(Site.Totem,2) && Math.Abs(MoraleDeltaNight()-.76f)<.01f);
Check("雪橇：冬 +2/雪橇、夏 0", sim.Research("sledgemaking").Length==0 && CraftSledge() && Winter && sim.TransportCapacity()==base+2 && !Winter && sim.TransportCapacity()==base);
Check("木拖车 +2 且不叠加", sim.Add(Goods.WoodCart,1) && sim.TransportCapacity()==7+2+sledges*2 && sim.Add(Goods.WoodCart,1) && sim.TransportCapacity()==7+2+sledges*2);
Check("草衣保暖 0.35 进失温", sim.Wear(Goods.GrassCloak) && Winter && ColdLoss()==15-8-(warmth?14:0)-.35f*16);
Check("草衣 era0 可制（不需 tanning）", sim.Era==0 && !sim.HasTechnology("tanning") && sim.Quantity(Goods.Straw,3)>=3 && Craft(Goods.GrassCloak));
Check("工坊 era0 可建且只列 era<=0 配方", sim.Unlocked(Site.Workshop) && sim.RecipesFor(workshop).All(r=>r.era<=sim.Era));
```

## G 与《开发需求.txt》/计划的偏差

| # | 文档写法 | 建议落地 | 理由 |
|---|---|---|---|
| G1 | 计划把 era0 配方全放 Workshop（`ValleyRecipes.cs:33-40`） | 工坊 Phase 1→0，或 era0 另设"石器作坊" | 工坊现只由 era1 的 thatching 解锁（`ValleyData.cs:253`），否则 era0 七件工具全不可造 |
| G2 | 计划 §3.2 字段仅 wood/stone/hide/tannin/flax/wool/metal/coal | 追加 `bone`、`straw`（实现 `ValleyRecipes.cs:64` Parts 已加 bone，草衣用特判 `:129,145`） | 骨矛需骨 2、草衣需秸秆 3，否则只能写死特判，违背通用配方目标 |
| G3 | 计划 §3.4 草衣"era0 手工" | tech 留空、site 仍 Workshop；同时给 era0 秸秆来源（采集点 +0.5 秸秆/工作日） | 现实现挂 `tanning`（`ValleyRecipes.cs:40`）且 Straw 仅谷物产出（era1），草衣当前档造不出 |
| G4 | 计划 §4 骨矛(骨2)/骨鱼叉(骨2) | 屠宰加骨：`Corpse.bone` 新字段，产出 `keep*corpse.bone` | 需求 82-111 写猛犸 4 骨，但 `ValleyCorpses.cs:7-15` 无骨字段，Bone 无任何产出 |
| G5 | 计划 §4 钓竿(木1亚麻1)、木拖车"枝2" | era0 实值改 皮 1（钓竿/拖车）；亚麻版留 era2 回填 | 亚麻驯化 era=2（`Rules/Research.json:312-315`），era0 无法获得亚麻 |
| G6 | 需求 504-518：复合工具解锁燧石矛/斧/镐 | 补 `FlintAxe`、`FlintPick`（各 木1石3、效率 1.15、工时 3） | Goods 只有 StoneAxe（1.05）与 FlintSpear，缺两件，"决定伐木和采矿"名不副实 |
| G7 | 需求 138 夏装、554 皮衣；计划三档 0.35/0.55/0.8 | 皮衣新 id（保暖 0.50，勿复用 LinenRobe）；旧 Clothing 兼容 tier1 | `ValleyRecipes.cs:44` "皮革衣"输出 LinenRobe，与麻衣同物，制革架产麻衣是错接 |
| G8 | 需求 71-75：运输工具带在途存储 | 新增 `State.vehicles` + 装卸规则 | 现 `ValleyData.cs:187` 只有 carts/sledges 计数，无实体、无在途 |
| G9 | 需求 82-111：狗 HP 125/112、坦克 | 狗 hp 45→125（雌 112） | `ValleyDogs.cs:75` 硬编码 45，狼一口就倒，起不到坦克作用 |
| G10 | 需求 158：石工具 4 年、石镐 4 年 | 石斧/镐 years=4，燧石斧镐 5 | 现 StoneAxe 4 年、FlintSpear 5 年（`ValleyItems.cs:36-46`），与文档一致，仅需补镐 |
