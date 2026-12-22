# 时代 5 · 铁器内容规格（第十五轮）

> 只读核对快照 2026-12-11 14:16；主线程并行施工，行号可能漂移，以符号名为准。本文是唯一改动文件。

## A 现状核对表

**A1 铁冶炼 iron-smelting（25，entry）**
- `Research.json:541-558` era5 entry，`sites:[]` → 科技本身不解锁任何建筑（`BuildingTechnology` 只认 sites，`ValleyResearch.cs:156-160`）。
- 冶炼炉 Smelter 是唯一金属建筑（`ValleyData.cs:252`）；铁锭 = 2 铁矿 + 3 炭 → 1 铁锭（`ValleyMetallurgy.cs:132-141`）✓。没有独立“精炼炉/铁匠铺”，工坊 Workshop 兼作铁匠铺（`ValleyData.cs:253`）。
- 铁刀有 `Goods`/`ItemDefinition`/配方三件套（`ValleyData.cs:14`、`ValleyItems.cs:48`、`ValleyRecipes.cs:57,93`），但旧产线 `WorkshopWork` 仍按 `MetalRecipe` 产泛化 `Goods.IronTools`（`ValleyMetallurgy.cs:143-163`），与新配方管线双轨并存。
- 铁工具**只是泛化 goods**：只有 `Goods.IronTools` + 旧 JSON 规则（`ValleyData.cs:9`、`People.json:14`），无 `ValleyItems` 定义、无配方；钢刀干脆没有 goods。
- 铁剑 tech 挂 `swordmaking`（era4，`Research.json:487-495`），而非“铁冶炼解锁全部铁制武器”。

**A2 炼钢 steelmaking（20）**
- “保存 10 年”**只在数据层实现**：钢剑 `years=10`（`ValleyItems.cs:50`）、钢工具 `years=10`（`People.json:15`）；`RuleFor → SyncEquipment` 按 `expires = day + years*YearDays` 过期移除（`ValleyEquipment.cs:36-47,83-117`）。机制通，但玩家看不到“10 年”提示。
- 产出面只有钢剑一条配方（`ValleyRecipes.cs:59,95`）；钢刀/钢工具无 goods、无配方。冶炼炉已有 Steel 档（`ValleyMetallurgy.cs:64-73,132-141`）✓。
- 门槛写成 `minimumBronzeTools:8`（`Research.json:552-558`），语义应为“铁工具 8 件”。

**A3 水力 hydropower（12）**
- **没有水磨建筑**：`Site` 枚举止于 Weaver（`ValleyData.cs:17`），`Catalog.Sites` 亦无（`:212-269`）。现状只是把 hydropower 做成烘烤炉 1.32×（`ValleyDay.cs:390-392`）和制革架 1.25×（`ValleyDay.cs:399`）的隐性乘数，后者无需求依据。
- `Research.json:567-576` `sites:[]`。

**A4 加固防御工事·铁 reinforced-fortifications-iron（12）**
- **零数值**：塔伤仅 1.35/1.55 两档（`ValleyRaids.cs:110-121`），无第三档；围墙/大门无铁加固参数；`Research.json:578-587` `sites:[]`，只有文案。

**A5 横切现状（era5 依赖）**
- 服装：`Goods.Clothing` 布尔制，冬季固定 -12 寒冷（`ValleyDay.cs:491-492`）；草衣/麻衣/棉衣 warmth 数据（`ValleyItems.cs:52-54`）未接保暖；`ReconcileWinterClothing` 只按库存数量发冬装（`ValleyPeople.cs:193-199`）。
- 运输：`TransportCapacity = 7 + DraftedCarts*6 + 冬 sledges*3 + min(6,DraftAnimals*2)`（`ValleyTransport.cs:37-40`），未用 `ValleyItems.BestVehicleBonus`（`ValleyItems.cs:110-119`）；驴车 goods 存在（`ValleyItems.cs:59`）但配方 era3（`ValleyRecipes.cs:60`），且 `Craft` 后不加 `State.carts`（`:170-176`）。
- 战斗：`MeleeDamage` 硬编码 5 类工具（`ValleyRaids.cs:232-253`），无 Knife/Sword/Bow 分支，铁剑/钢剑的 damage 当前**不生效**。

## B 配方表（Recipe 3.2）

`work` = 工时段（1 段 ≈ 1 工作日 × 效率修正，`ValleyCrafting.cs:49-51`）。

| id | 产物 | 站点 | 科技/时代 | 材料 | work | 伤害 | 效率/耐久/寿命 | 处置 |
|---|---|---|---|---|---|---|---|---|
| iron-knife | 铁刀 IronKnife | Workshop | iron-smelting/5 | 铁锭1 | 5 | 13 | 1.72/84/8年 | 已有，保留（`ValleyItems.cs:48`） |
| iron-sword | 铁剑 IronSword | Workshop | **改** iron-smelting/5 | 木1+铁锭2 | 6 | 18 | 1.72/90/8年 | 改 tech（现 swordmaking） |
| steel-knife | **钢刀 SteelKnife** | Workshop | steelmaking/5 | 钢锭1+炭1 | 5 | 16 | 2.0/116/10年 | 新增 |
| steel-sword | 钢剑 SteelSword | Workshop | steelmaking/5 | 木1+炭1+钢锭2 | 7 | 24 | 2.0/120/10年 | 已有，保留（`:59,95`） |
| iron-tools | **铁工具 IronTools** | Workshop | iron-smelting/5 | 木1+铁锭1 | 6 | — | 1.50/88/8年 | 新增（通用斧/镐/镰） |
| steel-tools | **钢工具 SteelTools** | Workshop | steelmaking/5 | 木1+炭1+钢锭1 | 7 | — | 1.62/112/10年 | 新增（通用） |
| donkey-cart | 驴车 DonkeyCart | Workshop | donkey-domestication/3 | 木18+石6+青铜2 | 7 | — | 运力+10/10/20年 | 已有（`:60,96`），需接运力 |
| advanced-wool-coat | **高级棉衣 AdvancedWoolCoat** | Weaver | steelmaking/5（钢针缝制） | 羊毛2+亚麻1+单宁1+钢锭1 | 6 | — | 保暖0.90/100/6年 | 新增 |
| wool-coat | 棉衣 WoolCoat | Weaver | weaving/2 | 羊毛4+单宁1 | 4 | — | 保暖0.80/80/4年 | 已有（`:47`） |

前置改动（可一次做完）：`Goods` 末尾追加 `SteelKnife, AdvancedWoolCoat`（`ValleyData.cs:15` 之后，旧枚举值不变）；`ValleyItems.defs` 追加四行：钢刀（`:50` 后）、铁工具+钢工具（`:49` 后）、高级棉衣（`:54` 后），字段顺序照 `ItemDefinition(...)` 构造器（`ValleyItems.cs:24-28`）；`ValleyRecipes.all` 追加四行（`ValleyRecipes.cs:57-60` 区间）并在 `PartsTable` 同步（`:90-98`）。

## C 机制

**C1 炼钢耐久（钢 10 年 / 铁 8 年）**
不改 `DecayEquipment`/`ClampCondition`；`years` 数据驱动：钢刀/钢工具 `years=10`，铁刀/铁剑/铁工具 `years=8`，`SyncEquipment` 入库即 `expires=State.day + years*Catalog.YearDays`（`ValleyEquipment.cs:83-98`），到期 `RemoveTool`（`:100-117`）。UI 提示加一句“钢制工具保存 10 年”即可，不新增字段。

**C2 水力磨坊（新建筑，替代隐性乘数）**
```csharp
// ValleyData.cs:17 枚举末尾追加（旧值不变）
public enum Site { ..., Weaver, WaterMill }
// ValleyData.cs:269 之后追加（Definition(名,模型,描述,木,石,工,位,阶段,技能)）
new Definition("水力磨坊","WaterMill","借河水驱动石磨，把谷物磨成干粮，效率远高于烘烤炉",8,4,6,2,3,Talent.Artisan)
// Research.json:567-576 hydropower 的 "sites" 改为 ["WaterMill"]
// ValleySimulation.cs:450 之后追加临水校验
if (site == Site.WaterMill && !AdjacentRiver(x,z)) return "水力磨坊必须紧邻河道";
// ValleyDay.cs:390-392 追加分支（10 谷物 → 15 干粮；烘烤炉同时改回 1.15）
case Site.WaterMill:
    float mill = Spend(Goods.Grain, Math.Min(10*efficiency,
        (Capacity(Goods.Food,camp)-Quantity(Goods.Food,camp))/1.5f), camp);
    Add(Goods.Food, mill*1.5f, camp); break;
```
`AdjacentRiver`：四邻 `Terrain(nx,nz)==Ground.River`。同时删 `ValleyDay.cs:392` 的 `hydropower?1.32f` 与 `:399` 的 `1.25f`（水力只经水磨生效，不再外溢到制革）。

**C3 驴车与挽畜（运力 +10，每车占 1 头挽畜）**
```csharp
// ValleyTransport.cs:37-40 替换
int per = 6;                                  // 旧二轮车兼容档
int best = ValleyItems.BestVehicleBonus(this); // ValleyItems.cs:110-119
if (best > per) per = best;                    // 驴车10 / 板车7 / 推车4
int drafted = Math.Min(State.carts, DraftAnimals()); // 1 车 = 1 头成年挽畜
return 7 + drafted * per + (Season == 3 ? State.sledges * 2 : 0) + Math.Min(6, DraftAnimals() * 2);
// ValleyRecipes.cs:170-176 Craft 末尾：车辆入库要计入车队
ItemDefinition made = ValleyItems.Find(recipe.goods);
if (made != null && made.category == ItemCategory.Vehicle) sim.State.carts++;
```
未套牲口的车（`IdleCarts>0`）不计运力；驴车建议再校验营地有驴（`Livestock.Donkey`），否则 `per=6`。旧 `CraftCart` 仍 `State.carts++`（`ValleyTransport.cs:89`），兼容。

**C4 高级棉衣 / 钢针缝制（保暖分级）**
```csharp
// ValleyItems.cs:54 后追加
new ItemDefinition(Goods.AdvancedWoolCoat,"高级棉衣",ItemCategory.Clothing,"steelmaking",
    ToolRole.Unassigned,1,0,0.90f,0,100,6)
// ValleyDay.cs:491-492 改为按最好衣物 warmth 折算保暖
int coat = (int)Math.Round(BestClothingWarmth(home) * 15f); // 草衣5 麻衣8 棉衣12 高级棉衣14
if (winter) cold -= (housed?8:0) + (dressed?coat:0) + (warmth[home]?14:0);
```
`BestClothingWarmth(camp)`：在 `Clothing`(0.8) 与草衣/麻衣/棉衣/高级棉衣库存 >0 的 `WarmthOf` 中取最大。老档无高级棉衣时结果与原 -12 完全一致。

**C5 铁剑/钢剑伤害接线（否则 B 表伤害无效）**
`EquipmentRule` 增 `damage` 字段，`RuleFor` 从 `ItemDefinition.damage` 填入（`ValleyEquipment.cs:36-47`）；`MeleeDamage`（`ValleyRaids.cs:232-253`）改为 `damage = RuleFor(tool.material).damage; if (damage<=0) damage = RoleBase(tool.role);`，`RoleBase` 补 Knife9/Sword14/Bow10/Sling5。验收目标：钢剑 24 > 铁剑 18 > 青铜剑 14。

## D 验收断言清单（伪代码）

```
assert CanCraft("iron-knife") && after Craft: IronKnife +1, Iron -1, Food/Coal 不变
assert after 5 工时段: person.duty == "制作铁刀"，building.craftProgress 归零
assert Craft("iron-tools"): Quantity(IronTools)+1 且 equipment 中新增 1 件
       rule = RuleFor(IronTools); rule.years==8 && rule.efficiency==1.50
assert Craft("steel-tools"): rule.years==10 && tool.expires == State.day + 10*YearDays
assert Craft("steel-knife"): Goods.SteelKnife +1, damage==16, years==10
assert 1 驴车 + 1 成年驴: TransportCapacity()==19   # 7+10+2
       0 挽畜: TransportCapacity()==7；驴车在库但 drafted==0 时运力不涨
assert HasTechnology("hydropower") 后 CanPlace(WaterMill) 在临河格返回 ""，离河格返回 "水力磨坊必须紧邻河道"
assert 水磨 1 工人 1 天: Grain -10, Food +15；无水磨时 Oven 仍 1.15（不再 1.32）
assert 铁加固研究后 towerTech==1.85（新增第三档），单塔 1 秒伤害 ≈ 14*1.85
assert 高级棉衣在营: 冬季 dressed 居民 cold 减 14（普通棉衣减 12）
assert MeleeDamage(持钢剑)==24 && MeleeDamage(持铁剑)==18 && 空手==3
assert 旧档加载: SaveFormat==3，旧枚举值 0..47 不变，WaterMill/SteelKnife/AdvancedWoolCoat 仅追加
```

## E 与《开发需求.txt》偏差表

| 需求/计划 | 现状 | 建议 |
|---|---|---|
| 597/610 铁冶炼解锁精炼炉、铁匠铺 | `sites:[]`，无新建筑 | `iron-smelting.sites += ["Smelter","Workshop"]`（复用为精炼炉/铁匠铺）；若坚持新建筑再加 IronRefinery |
| 597 铁冶炼解锁全部铁制工具武器 | 铁工具仅泛化 goods；铁剑挂 swordmaking(era4) | B 表新增 iron-tools 配方；iron-sword.tech 改 iron-smelting |
| 599 炼钢：钢制工具保存 10 年（青铜/铁 8 年） | 数据已对 SteelSword/SteelTools 生效，无钢工具/钢刀产出 | B 表 steel-tools/steel-knife + C1 提示文案 |
| 钢铁门槛 | steelmaking 用 `minimumBronzeTools:8` | `Technology` 增 `minimumIronTools`（`ValleyResearch.cs:10-16`）并改 JSON |
| 601 水力=水磨，大幅加速面粉 | 无水磨；Oven 1.32×、Tannery 1.25× 隐性乘数 | C2 新建筑 WaterMill；删除两处乘数（含无依据的制革 1.25） |
| 603 加固防御工事·铁为铁器时代防御升级 | 塔伤止于 1.55，无第三档 | `towerTech` 加 1.85 档；围墙/大门铁加固耐久 +50%（可选） |
| 第十五轮“运输分档（驴车）” | 驴车 goods/配方在，运输公式未用 `BestVehicleBonus`，Craft 不记账 | C3 公式 + `State.carts++` |
| 3.4 服装三级 + 高级棉衣 0.9 | 布尔 `Goods.Clothing`，固定 -12；warmth 未接 | C4 |
| 623 铁器耐久不足以补偿不可再生矿物 | 铁工具 88 次/8 年 vs 青铜 74/8 年，提升有限 | 铁工具 efficiency 1.50→1.55 或矿脉储量 +30%，二选一（需平衡验证） |
| 双产线 | `WorkshopWork`（`ValleyDay.cs:419`）与 `CraftingWork`（`ValleyCrafting.cs:45-65`）并存 | `Work()` 里先 `if (CraftingWork(...)) return;`，删除 WorkshopWork 的铁/钢分支（铜/青铜可保留） |
| 潜在崩溃 | `ValleyRecipes.AutoPick` 对无 `ValleyItems` 定义的产物直接 `def.category`（`ValleyRecipes.cs:196-205`） | 新增 IronTools/SteelTools 定义，或在 AutoPick 加 `def == null` 判空 |
