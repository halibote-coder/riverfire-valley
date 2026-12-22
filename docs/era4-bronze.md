# 时代 4 青铜 · 内容规格（第十五轮）

> 只读快照 2026-12-11 14:17（行号已逐一 grep 校验）。主线程正在并行改 ValleyData/ValleyItems/ValleyRecipes/ValleyCrafting，若行号漂移以符号名为准。本文件只写规格，未改任何 .cs/.json/.txt。数值可直接落地。

## A 现状核对表（era4 七项）

| 科技 | 应解锁（需求 570-610 / 计划 §4） | 代码现状 | 判定 |
|---|---|---|---|
| bronze-smelting 青铜冶炼 | 锡矿 + 青铜锭 + 全部青铜工具武器（矛斧镐刀镰） | 锡矿脉 `ValleyMetallurgy.cs:15`、门禁 `:21`、1锡+1铜+2炭→1锭 `:132-141`；工坊只产**泛化 BronzeTools** `:143-163`；无青铜剑/刀（问句答案：是，只产泛化 BronzeTools） | 半落地 |
| masonry 砌石建筑 | 仓库/圆屋/石墙 + 耐久与保质倍率 | 只有 Hut→StoneHut（床位5→8，4木8石2秸，工12，耐久70）`ValleyBuildings.cs:38`、Clinic 升级 `:80`；**仓库容量提升无实现**，容量判定走 stone-shelves（石器抛光，era1）`:232-243` | 半落地 |
| swordmaking 剑术制作 | 青铜剑/铁剑/钢剑 | 物品 `ValleyItems.cs:47`（dmg14/eff1.5）、配方骨架 `ValleyRecipes.cs:50,53`；但 MeleeDamage 按 role 硬编码、**忽略 item.damage** `ValleyRaids.cs:232`，dmg14 不生效 | 空壳 |
| composite-archery 复合弓术 | 复合弓（远程） | 仅狩猎 +20% 鲜食 `ValleyDay.cs:396`、受伤率 24/16 `:398`；物品 `ValleyItems.cs:44`（dmg12/eff1.3）哑；无远程战斗分支 | 半落地 |
| reinforced-fortifications 加固工事 | 加固大门、守卫塔（容纳更多守卫） | 塔伤系数仅 1.35/1.55 `ValleyRaids.cs:111-112`；升塔表只有 era1 +1 位 `ValleyBuildings.cs:68`；**无守卫数、无耐久加成、无守卫塔站点**（`ValleyData.cs:17` 无 GuardTower）；加固·铁（era5）只有 JSON `Research.json:578` 无代码 | 半落地 |
| baking 烘焙 | 烤箱、大幅加速面包 | Oven 由 grain-processing 解锁 `Research.json:206,215`，产出乘数 `hydropower?1.32:1.15` `ValleyDay.cs:404-406`；**全仓库零处 HasTechnology("baking")**（Oven 已存在≠烘焙已实现） | 空壳 |
| horse-domestication 马驯化 | 马（HP/寿命高于驴，挽畜运力提升） | 马可选 `ValleyBuildPanel.cs:7`、由该科技解锁 `ValleyLivestock.cs:54,62`、计入挽畜 `ValleyTransport.cs:21`；但寿命与驴同（除鸡鸭外统一 +117 天）`ValleyLivestock.cs:83-86`，无 HP 字段、无额外运力 | 半落地 |

**接线缺口（跨项，B 节一并修）**：`ValleyCrafting.CraftingWork` 全仓库无调用；`ValleyDay.cs:419` 工坊仍走旧 `WorkshopWork`；`ValleyDay.cs:181` 缺料原因仍 `MetalWorkBlocked`；Day 的 switch 无 Weaver/Tannery 分支（`ValleyRecipes.cs:46-47` 的配方当前无人消费）。Wagon 物品在但无产出、无运力接入；皮甲现为 3 皮直做、无科技门槛 `ValleyPeople.cs:152-175`。

## B 配方表（Recipe 3.2）

### B.1 需新增物品（追加到 `ValleyData.cs:6` Goods 尾部，Resources `:217` 与 DefaultLimits `:226-233` 同序追加；`ValleyItems` 追加定义）
| 物品 | 枚举 | 分类(ValleyItems) | 关键属性 |
|---|---|---|---|
| 青铜刀 | `Goods.BronzeKnife` | Tool/Weapon，role=Knife | dmg9、eff1.5、wear56、years6、tech=swordmaking |
| 皮甲 | `Goods.LeatherArmor` | Clothing | armorWoundFactor0.63（沿用 People.json）、御寒+3（`ValleyDay.cs:521`） |

### B.2 配方行（直接改 `ValleyRecipes.cs`，材料表 `:68-99` 同步）
| id | 物品 | 站点 | 科技 | era | 工 | 材料（Parts） | 产出 | 数值 |
|---|---|---|---|---|---|---|---|---|
| bronze-sword | 青铜剑 | Workshop | swordmaking | 4 | 5 | 木1+青铜2（`:90` 现状即此） | 1 | dmg14/eff1.5/wear72/y7 `ValleyItems.cs:47` |
| **bronze-knife** | 青铜刀 | Workshop | swordmaking | 4 | 4 | 木1+青铜1 `P(1,0,0,0,0,0,0,0,Goods.Bronze,1)` | 1 | dmg9/eff1.5/wear56/y6 |
| composite-bow | 复合弓 | Workshop | composite-archery | 4 | 6 | **木3+筋2（骨2）+青铜1**：把 `:91` 的 coal2 改为 bone2 | 1 | dmg12/eff1.3/wear46/y6 `:44` |
| **leather-armor** | 皮甲 | Tannery | swordmaking | 4 | 6 | 皮4+青铜1 `P(0,0,4,0,0,0,0,0,Goods.Bronze,1)` | 1 | 护甲，伤口×0.63，御寒+3 |
| **bronze-tools** | 青铜工具 | Workshop | bronze-smelting | 4 | 4 | 青铜1（同旧口径 `ValleyMetallurgy.cs:155`） | 1 | eff1.5（People.json toolTypes 由 1.36 改 1.5，见 F7） |
| wagon | 四轮板车 | Workshop | masonry（+车轮门禁） | 4 | 6 | 木16+石4+铜2（`:92` 现状即此） | 1 | vehicleBonus7/wear10/y20 `ValleyItems.cs:58` |

- 满足计划 §5「每科技 ≥2 配方 + 1 服装 + 1 运输」：青铜线=剑/刀/工具；服装=皮甲；运输=Wagon。
- 皮甲替换现有「3 皮直接换甲」：`WardrobeBlock` 改判 `sim.Quantity(Goods.LeatherArmor) < 1`、`RequestWardrobe` 花 1 件皮甲（`ValleyPeople.cs:152-175`），科技门槛由配方 tech 承担。
- **青铜工具必须继续累加 `State.bronzeMade`**：铁器科技要求 minimumBronzeTools:8（`Research.json:552`），而 `ValleyRecipes.Craft` 只 `sim.Add` 不累加 → 铁器永久卡死。在 `Craft` 命中 `Goods.BronzeTools` 时 `State.bronzeMade++`（参照 `ValleyMetallurgy.cs:159`）。
- 配方接线：`ValleyDay.cs:419` 改为对 Workshop/Weaver/Tannery 调 `CraftingWork(b, person, efficiency)`；`Reason()`（`:181`）改为同源「缺料/无配方」原因；补 Weaver/Tannery 两个 case。

## C 塔防机制（第 15 轮新数值）

**现状**：每塔 14 dps × 系数（fortifications 1.35 / reinforced 1.55），射程 7.2，取最近目标 `ValleyRaids.cs:110-121`；袭击者砸塔 4.6/s `:190`（塔 100 血约 21.7s 破）；无守卫概念。**加固工事升塔数值**目前只有 `ValleyBuildings.cs:68` 的 era1 +1 位。

**新模型**（改 `ValleyRaids.cs:110-121` 与 `ValleyBuildings.cs` 升级表）：
```
guards  = 1 + b.slots                      // 基础塔 1 哨兵，slots=0
techMul = 1.0 / 1.35 / 1.55 / 1.90         // 无 / 防御工事 / 加固 / 加固·铁
dps     = 14 * techMul * (1 + 0.15*(guards-1))
dmgTakenMul = 1.0 / 1.0 / 0.75 / 0.60      // 塔受到的伤害系数
```
| 阶段 | 科技 | guards | 每塔 dps | 60 血袭击者击杀 | 塔可撑(100血) | 升级造价 |
|---|---|---|---|---|---|---|
| 瞭望塔 | — | 1 | 14.0 | 4.3s | 21.7s | 8木4石（`ValleyData.cs:259`） |
| 防御工事塔 | fortifications(era1) | 2 | 21.7 | 2.8s | 21.7s | 现表 `ValleyBuildings.cs:68`（+1 位，1.35） |
| **加固工事塔** | reinforced-fortifications(era4) | 3 | **28.2** | 2.1s | **29.0s** | 6木8石2青铜，工10，+1 位，MinCond70，effect 1.55/0.75 |
| **加固·铁塔** | reinforced-fortifications-iron(era5) | 4 | **38.6** | 1.6s | **36.2s** | 8石3青铜1铁，工12，+1 位，MinCond70，effect 1.90/0.60 |

断言口径：基础 14.0±0.05；加固 28.2±0.05（=14×1.55×1.3）；铁 38.6±0.05（=14×1.9×1.45）；`guards == 1 + slots`；塔受击 `condition -= 4.6*dmgTakenMul*seconds`。

## D 运输：四轮板车 Wagon 与 +7

1. **物品**：`ValleyData.cs:15` 已有 Goods.Wagon；`ValleyItems.cs:58` 已定义 vehicleBonus7、tech=masonry（wear/years 对载具无意义，保留不参与耐久）。
2. **产出**：`ValleyRecipes.cs:55` 已挂 masonry/era4/工6，材料 `:92` 木16+石4+铜2 ✔。补两点：`ForSite` 过滤加 `if (recipe.id=="wagon" && !sim.HasTechnology("wheel")) continue;`（车轮前置）；`CanCraft` 加 `if (recipe.goods==Goods.Wagon && sim.DraftAnimals()<1) return false;`（与 DonkeyCart `:151` 同法）。科技字段仍用 masonry，不新增第二 tech 字段。
3. **模型构成**（无美术资源，程序化生成，参照 ValleyTransport 现有雪橇/推车）：车斗 1.6×0.6×2.4m；4 轮 r=0.32m（2 轴，轴距 1.8m，轮距 1.4m）；2 根车辕长 2.2m；1 个挽畜挂点。按 `Quantity(Wagon)` 每辆生成 1 组，停靠仓库旁。
4. **运力落地**（改 `ValleyTransport.cs:37-39`）：
```
TransportCapacity = 7 + BestVehicleBonus(this) + (冬 ? sledges*3 : 0) + DraftCap
DraftCap   = Math.Min(6, DraftPower())            // 新增
DraftPower = 3*马 + 2*驴/牛                       // 马驯化后每马计 3，兑现“挽畜运力再提升”
BestVehicleBonus 非叠加取最高（ValleyItems.cs:110-119）
```
   断言：无车无畜 7；1 辆 Wagon 14；1 Wagon+1 马 17；1 Wagon+2 马 20；冬季 +1 雪橇 23。
5. **旧档迁移**：`State.carts` 与 Goods.Wagon 两套并存。载入时每辆 carts 补 1 件 Handcart（上限 2），并临时兜底 `vehicle = Math.Max(BestVehicleBonus, Math.Min(State.carts, DraftAnimals())*6)`；迁移完成后删除兜底。SaveFormat 升 3（见 F9）。
6. **前置链**：车轮(era3，`ValleyRecipes.cs:51` 已用于 handcart) → Wagon(era4，砌石+车轮)。注意 `donkey-cart`（+10）现为 era3 `:60`，出现「+10 早于 +7」的档位倒挂，建议改 era4（F）。

## E 验收断言清单（伪代码）
```csharp
A1 bronze-smelting: Research(bronze-smelting) ⇒ Era==4 && DepositUnlocked(TinOre)
   && Smelter(锡1+铜1+炭2) ⇒ Bronze+1；Find("bronze-sword") 在工坊可见
   && Craft(bronze-sword) 扣 木1+青铜2 ⇒ BronzeSword+1；MeleeDamage(持剑者)==14
A2 swordmaking: 持 BronzeSword 的村民 role==Sword；对 60 血袭击者击杀 ≈4.3s
   （当前硬编码 11，必须先改 MeleeDamage 读 item.damage，ValleyRaids.cs:232）
A3 composite-archery: 无科技狩猎鲜食 16/次，有科技 19.2（+20%，ValleyDay.cs:396）；
   CompositeBow role==Bow；近战伤害 12；狩猎受伤率 24→16 保持（:398）
A4 leather-armor: 制革架 craft 皮4+青铜1 ⇒ LeatherArmor+1；WardrobeBlock 通过；
   hasArmor==true；armorWoundFactor==0.63（ValleyDay.cs:450）；旧的「3 皮直做」路径不再可达
A5 masonry: Era4+masonry 时 Hut→StoneHut 扣 4木8石2秸、工12、床位 5→8；
   仓库：新增 masonry 分支后 Store 38→48（或与 stone-shelves 同值 50），且仅 masonry 升过级才生效
A6 fortifications: 塔 dps 依次 14.0/21.7/28.2/38.6；guards==1+slots；
   塔受伤 4.6→3.45(reinforced)→2.76(iron) per second
A7 baking: Oven 4 Grain ⇒ 4.6 Food（无烘焙）→ 5.29 Food（烘焙 +15%，叠加水电 +15%）
A8 horse: 未研究不可养；研究后可选；DraftPower(1马)==3；寿命 马30+130 天 vs 驴26+117；
   2 马 DraftCap=6 vs 2 驴=4
A9 wagon: 无 wheel 不显示配方；缺挽畜不可造；造出后运力 7→14（+7）；存档往返后 Quantity 保持
A10 legacy-save: format2 载入 → carts 转 Handcart，容量不低于旧值；SaveFormat==3
```

## F 与《开发需求.txt》/计划的偏差表
| # | 位置 | 需求/计划 | 代码现状 | 建议 |
|---|---|---|---|---|
| 1 | `ValleyRecipes.cs:50` | 剑术制作 era4 只管青铜/铁/钢剑（需求 584） | 铜剑挂 swordmaking 且 era=3 → 铜器时代永远造不出 | 铜剑 tech 改 copper-smelting（需求 563 铜冶炼含铜武器），剑术只管青铜+ |
| 2 | `ValleyRecipes.cs:91` | 计划 §4：复合弓 = 木3+**筋2**+青铜1 | 现 coal2+青铜1，且无 Goods.Sinew | 改 bone2，文案写「筋 2（骨）」；如坚持新物品再加 Goods.Sinew |
| 3 | `Research.json:463/476/487/498/509/520/531` | 需求 610 交叉映射：砌石→仓库/圆屋/石墙、加固→大门/守卫塔、烘焙→烤箱、马→马 | 七项 sites 全为 []，`BuildingTechnology` 直接返回 null（`ValleyResearch.cs:156`），解锁全部空转 | 按 610 回填 sites（砌石 StoneHut/Wall/Store；加固 Watchtower/Gate/Wall；烘焙 Oven；马无站点属正常） |
| 4 | `ValleyBuildings.cs:232-243` | 需求 573「砌石提升仓库容量」 | 容量只认 stone-shelves（石器抛光 era1）与 Granary | 新增 masonry 分支（38→48 或同值 50），否则文案与代码不符 |
| 5 | `Research.json:578` | 需求 592「加固工事·铁」耐久再提升 | 仅 JSON，无代码引用 | 按 C 节 1.90/0.60/guards4 落地 |
| 6 | `ValleyMetallurgy.cs:159` | 铁器需 8 件青铜工具（`Research.json:552`） | 新配方路径不累加 bronzeMade → 铁器永久卡死 | 见 B.2 特判 |
| 7 | People.json toolTypes | 计划 §3.3 效率 青铜1.5/铁1.75/钢2.0 | 现 1.36/1.50/1.62 | 按计划上调 |
| 8 | `ValleyTransport.cs:37-39` | 计划 §3.5 雪橇 +2；运力取最高档车辆 | 雪橇 +3；carts +6/车与 Wagon 并存 | 按 D 节公式；雪橇 +2（或保留 +3 并在 UI 说明） |
| 9 | `ValleyData.cs:214` | 计划 §3.1 升 SaveFormat 3 | 仍为 2 | 升 3 以承载 carts→Handcart 迁移 |
| 10 | `ValleyPeople.cs:152-175` | 计划 §4 皮甲(皮4+青铜1) | 3 皮直接换甲、无科技门槛 | 按 B.2 改为物品配方，0.63 不变 |
| 11 | `ValleyData.cs:17` | 需求「守卫塔」可容纳更多人 | 无 GuardTower 站点，复用 Watchtower | 走三级升级（不动 Site 枚举，避免 sites 校验与旧档破坏）；确需独立站点则须升 SaveFormat |
| 12 | `ValleyLivestock.cs:83-86` | 需求 604「马 HP/寿命高于驴」 | 无 HP 字段；寿命统一 +117 | 马 Elder+130 天；若加 HP 需同步袭击逻辑并升档 |
