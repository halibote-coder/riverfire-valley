# 时代 2 · 新石器 内容落地清单（era2-neolithic）

> 快照 2026-12-11 14:22。lead 正在并发改 ValleyData/ValleyCrafting/ValleyDay，行号以本快照为准。只读，未改任何 .cs/.json。
> 工作段口径：一次 Work 结算 = 一个工作段，约 1.25–1.97 秒（`ValleyRoutine.cs:859-881` default）。

## A. 现状核对表（era=2 八项科技）

| 科技 | 设计解锁 | 代码落点 | 状态 |
|---|---|---|---|
| cereal-domestication 谷物驯化 | 农田 | `Research.json:286-299`（sites=Field）、农田二级升级 `ValleyBuildings.cs:63-65`、播种/收获 `ValleyCrops.cs:71-92` | 部分：播种不耗种（F-04） |
| pulse-domestication 豆类驯化 | 豆类冬播 | `ValleyCrops.cs:36` 要求 `winter-pulses`，别名 `ValleyResearch.cs:123`；冬播 `ValleyCrops.cs:15` | 仅作物选择，无配方/建筑 |
| flax-domestication 亚麻驯化 | 亚麻田 | `ValleyCrops.cs:37` 要求 `flax`，别名 `ValleyResearch.cs:128`；产出 `Goods.Flax` `ValleyCrops.cs:108` | 半通：链尾卡在 Weaver 不可建 |
| sheep-domestication 绵羊驯化 | 羊/羊毛 | `ValleyLivestock.cs:50-51` 羊可养；羊毛 `ValleyLivestock.cs:183`（每成年母羊 1.1/工作段） | 通，羊毛已被棉衣配方使用 |
| pig-domestication 猪驯化 | 猪 | `ValleyLivestock.cs:50`、`:34-44` 肉 24/皮 2 | 通（无 era2 专属配方，可接受） |
| weaving 编织 | 织工坊/制衣 | 仅三处被引用：`ValleyItems.cs:53-54`（tech 字段）、`ValleyRecipes.cs:46-47`（tech 过滤）、`:121`（ForSite 过滤） | ❌ 无 `HasTechnology("weaving")` 分支；`Research.json:353` sites=[] |
| megalithism 巨石文化 | 墓冢 | `Research.json:356-366` sites=BurialMound；墓冢实体 `ValleyData.cs:259`、埋葬联动 `ValleyCorpses.cs:130-175` | 部分：只有解锁，无巨石加成 |
| stilting 桩基与架桥 | 桥/桩基 | `Research.json:369-377` sites=[]；全代码无 `stilting` | ❌ 纯空壳 |

三条关键判断：
1. **weaving 没有任何消费点**。它只作为配方 tech 字符串存活；而 Weaver 的建造依赖 `Simulation.Unlocked`（`ValleySimulation.cs:415-420`）：`BuildingTechnology(Weaver)` 由 `Research.json` 的 sites 匹配 `ValleyResearch.cs:156-166`，sites=[] → 恒为 null → 落到 `Phase==0`，Weaver phase=2 → **永远不可建** → 麻衣/棉衣实际不可产。
2. **羊毛已有产出链**（羊 → `Goods.Wool`），但旧 Tannery 兜底 `ValleyDay.cs:400-409`（羊毛→Clothing）被新接入的 `CraftingWork`（`ValleyDay.cs:366`、`ValleyCrafting.cs:38-58`）整体接管，成为死代码；Tannery 现只跑 tanning 配方。
3. **亚麻可用于制衣，但仅存在于配方表**（`ValleyRecipes.cs:46/85` 亚麻 4→麻衣），`Goods.Flax` 全代码无其他消费者（仅 `ValleyCrops.cs:108` 产出、`ValleyRecipes.cs:148/163` 消耗）。

## B. era2 配方表（可直接写入 `ValleyRecipes.cs`）

实际 schema 与计划 3.2 略有出入：`Recipe{id,name,goods,site,tech,era,work,output}`（`ValleyRecipes.cs:8-22`）+ 材料分离表 `Parts`（`:64-107`），材料字段 wood/stone/hide/tannin/flax/wool/coal/bone/ingot（`:101-107`）。

| id | 名称 | 站点 | tech | era | 材料 | workUnits | output | 时装数值 | 证据 |
|---|---|---|---|---|---|---|---|---|---|
| `grass-cloak` | 草衣 | Tannery | tanning | 0 | 秸秆 3 | 2 | 1 | 保暖 0.35、40 次、2 年 | `ValleyRecipes.cs:40/81/129`、`ValleyItems.cs:52` |
| `linen-robe` | 麻衣 | Weaver | weaving | 2 | 亚麻 4 | 3 | 1 | 保暖 0.55、60 次、3 年 | `ValleyRecipes.cs:46/85`、`ValleyItems.cs:53` |
| `wool-coat` | 棉衣 | Weaver | weaving | 2 | 羊毛 4 + 单宁 1 | 4 | 1 | 保暖 0.80、80 次、4 年 | `ValleyRecipes.cs:47/86`、`ValleyItems.cs:54` |
| `flint-spear-batch` | 燧石矛量产（新增） | Workshop | composite-tools | 2 | 木 1 + 石 3 | 5 | **2** | 效率 1.18、伤害 7 | 基线 `ValleyRecipes.cs:38/79`、`ValleyItems.cs:41` |
| `bow-batch` | 弓量产（新增） | Workshop | archery | 2 | 木 2 + 亚麻 1 | 5 | **2** | 效率 1.20、伤害 8 | 基线 `ValleyRecipes.cs:43/83`、`ValleyItems.cs:43` |
| `hide-armor`（可选） | 皮甲 | Tannery | tanning | 2 | 兽皮 3 | 2 | 1 | 保暖档 +3，减伤按 `People.json:8 armorHides=3` | `ValleyPeople.cs:156-169` |

- 量产只需把 `output` 设 2：`Craft` 已按 `recipe.output` 入库（`ValleyRecipes.cs:174`），`ForSite` 按 `era<=sim.Era` 过滤（`:121`），era1 不可见。
- 皮甲建议**不做成库存物品**（否则要新增 `Goods.HideArmor` + Attire 枚举）；维持 `Attire.Armor` 状态机（`ValleyData.cs:22`、`ValleyPeople.cs:156-169`），era2 只把保暖系数从 3 提到 6（见 D）。
- 数值自洽检查：棉衣 4 羊毛 → 4 只成年母羊 1 工作段（`ValleyLivestock.cs:183` 1.1/只）；单季 8 格亚麻满收约 40 亚麻（`ValleyCrops.cs:78` 5/格）≈ 10 件麻衣。

## C. 纺织厂 Weaver

**Definition 已存在（lead 已加）**：`ValleyData.cs:269` `new Definition("纺织厂","Weaver",...,8,2,2,2,2,Talent.Artisan)` → 木 8 / 石 2 / 工 2 / 工位 2 / phase 2 / 技能 Artisan，与计划 3.4 完全一致 ✔；枚举在 `ValleyData.cs:17` 末尾。`Definition` 构造签名见 `ValleyData.cs:199`，`Sites` 数组起于 `:238`。

必须补的四点：
1. **解锁（P0）**：`Research.json:353` 的 `weaving.sites` 由 `[]` 改为 `["Weaver"]`。校验器要求站点名是枚举名且全局唯一（`ValleyResearch.cs:69-71`）；Weaver 未被他处占用，可直接加。不加则 BuildPanel 显示"需研究 未知技术"（`ValleyBuildPanel.cs:73-78`）。
2. **制造接入**：`CraftingWork` 已由 `Work` 调用（`ValleyDay.cs:366`）。注意 `CraftingWork` 返回 true 表示"本段由配方接管"（`ValleyCrafting.cs:38-58`），Weaver 目前**不需要**在 `switch(b.type)` 里加产线 case；但应加兜底 `case Site.Weaver: b.status = "等待选择纺织品"; break;`，否则未选配方时静默无动作。
3. **配额**：`ValleyRoutine.cs:225` 已含 `case Site.Weaver: return 1;`（工位 2 但同段 1 人，与 Rack/Tannery/Workshop 一致）。
4. **表现层（当前是粉方块）**：`Assets/Resources/Models` 无 `Weaver.obj`，`ValleyWorld.cs:241-262` 会 `CreatePrimitive(Cube)` + Missing 材质；`ValleyPictogram.cs:69-75` 落到 default 图标。建议补 Weaver.obj，并在 `ValleyPictogram.Draw(Site)` 仿 `case Site.Tannery:`（`:342`）加一版"织机+线轴"。

**与 Tannery 分工**：Tannery=皮革/草编（tanning：草衣、皮革衣），Weaver=织物（weaving：麻衣、棉衣）。当前 `grass-cloak` 挂在 Tannery（`ValleyRecipes.cs:40`）与计划 3.4"草衣可工坊/手工"不符，建议移到 Workshop；另外 Tannery 的 `padded-cloak` 输出旧 `Goods.Clothing`（`:44`），绕过新的服装分级；建议改为输出 `GrassCloak` 或新增 `Goods.HideCoat`，否则 era1 的"皮革衣"仍是旧冬衣，D 项存档折算要一并处理。

## D. 服装分级落地（GrassCloak / LinenRobe / WoolCoat）

现状：物品侧已拆三档（`ValleyData.cs:12`、`ValleyItems.cs:52-54` 带 warmth 0.35/0.55/0.80），但**消费端仍全部读单物品 `Goods.Clothing`**，所以新产物对保暖零影响：
- `ValleyPeople.cs:180-184` `WinterClothingAvailable` 只看 `Quantity(Goods.Clothing, home)`；
- `ValleyPeople.cs:193-199` `ReconcileWinterClothing` 只扣 `Clothing` 计数；
- `ValleyDay.cs:498` `dressed = p.attire == Attire.Winter`、`:513-514` 保暖只有 `dressed?12:Armor?3` 布尔值；
- 福利 `ValleySimulation.cs:398`、era 目标 `ValleyEraCelebration.cs:96`、era2 贸易 `ValleyTrade.cs:48`、人物栏图标 `ValleyCharacterPanel.cs:85-92` 同样只认 `Clothing`。

建议改法（只给方案）：
1. 新增 `int WinterCoats(int camp) => Quantity(GrassCloak)+Quantity(LinenRobe)+Quantity(WoolCoat)`，替换 `:183`/`:193` 的 `Quantity(Clothing)`。
2. 新增 `float ClothingWarmth(int camp)`：取库存最高档 .35/.55/.80；把 `ValleyDay.cs:513` 的 `(dressed?12:...)` 改为 `(int)(12 * ClothingWarmth(home))`（草衣 4 / 麻衣 7 / 棉衣 10，皮甲维持 3）。`Attire/Wardrobe` 枚举（`ValleyData.cs:22-23`）不必扩，`Winter` 继续表示"已换冬装"。
3. 生产端已由 `CraftingWork` 产新物品（`ValleyCrafting.cs:52`→`ValleyRecipes.cs:174`）；旧 `ValleyDay.cs:400-409` 的 hide→Clothing 与 wool→Clothing 是死代码，应删除或改成兜底产出 `GrassCloak`。
4. 迁移：`SaveFormat` 2→3（`ValleyData.cs:214`，校验 `ValleyGame.cs:145/180`），旧 `Clothing` 库存按计划 3.4 折算为 `LinenRobe`，旧 `Attire.Winter` 保留。
5. 磨损：`ItemDefinition.wear/years`（`ValleyItems.cs:23-29`）目前只被 `ValleyEquipment` 的工具使用（`:94/104/285`），服装不磨损；建议冬衣每过一冬扣 1 件，形成"草衣→麻衣→棉衣"升级压力。

## E. 农业经济闭环（种子=收获留种）

现状：`ValleyCrops.cs:71-76` 播种只加 `field.crop`（+2/+3 格），**不扣任何物资** → `Docs/逻辑漏洞修复清单-合并版.md:57-62` 的 F-04 P0。收获侧 `ValleyCrops.cs:78` 每格 谷 7 / 亚麻 5 / 豆 3.5，且亚麻不产秸秆（`:89` 仅谷物）。
建议规则（可直接写断言）：
- 播种每工作段 +2/+3 格（不改 `:74`），但每段消耗 **2 单位种子**：谷田→`Goods.Grain`、亚麻田→`Goods.Flax`、豆田→`Goods.Food` 2。
- 种子不足：`FieldWorkBlock`（`ValleyCrops.cs:53-58`）返回"缺种子"，自然进入 `ComputeReason`（`ValleyDay.cs:155`）。
- 留种比例：单田 8 格（`ValleyCrops.cs:10`）播满 ≈ 8 种子（3–4 工作段），满收 8×7=56 谷 / 40 亚麻 / 28 豆 → 播/收 ≈ 7 倍；建议收获时自动预留 8 单位（`SeedReserve` 常量），净值 ≈6 倍，接近《人类黎明》的 3–6 倍种粮比。
- 断言：无种子时 `WorkField` 不增加 `field.crop`；有 2 种子时单次结算种子 -2、`crop` +2/+3。

## F. 验收断言（伪代码，可放 `ValleyPlayerSmoke` 或新增 `ValleyChecks.cs`）

```
// 1 科技→建筑解锁
Assert(!sim.HasTechnology("weaving")); Assert(!sim.Unlocked(Site.Weaver));
sim.Research("weaving"); Assert(sim.Unlocked(Site.Weaver));
Assert(ResearchTable.weaving.sites.Contains("Weaver"));      // Research.json:353
// 2 era2 科技不得为空壳
foreach (t in technologies where t.era == 2)
  Assert(t.sites.Length > 0 || ValleyRecipes.All.Any(r => r.tech == t.id));  // stilting 例外需白名单
// 3 配方可见性与成本
Recipe linen = ValleyRecipes.Find("linen-robe");
Assert(linen.site == Site.Weaver && linen.era == 2 && linen.work == 3);
Assert(Material(linen, Flax) == 4);
sim.State.camps[0].stock[(int)Goods.Flax] = 3;
Assert(!ValleyRecipes.CanCraft(sim, linen));
sim.State.camps[0].stock[(int)Goods.Flax] = 4; Assert(ValleyRecipes.CanCraft(sim, linen));
ValleyRecipes.Craft(sim, weaver, linen, 1f);
Assert(sim.Quantity(Goods.LinenRobe) == 1 && sim.Quantity(Goods.Flax) == 0);
// 4 棉衣：羊毛4+单宁1
Assert(Material(wool, Wool) == 4 && Material(wool, Tannin) == 1);
// 5 服装保暖分级
stock = {LinenRobe:1}; person.wardrobe = Wardrobe.Winter;
Assert(WinterClothingAvailable(person)); Assert(ClothingWarmth(home) == 0.55f);
Assert(cold(winter, dressed=LinenRobe) == cold(winter, dressed=WoolCoat) + 3);  // 7 vs 10
// 6 种子闭环
stock[Grain] = 0; WorkField(grainField, 1f, null); Assert(grainField.crop == 0 && Grain == 0);
stock[Grain] = 2; WorkField(grainField, 1f, null); Assert(Grain == 0 && grainField.crop in {2,3});
// 7 存档
Assert(Catalog.SaveFormat == 3);
```

## G. 与《开发需求.txt》偏差表

| 需求 | 原文要点 | 现状/本方案 | 处理 |
|---|---|---|---|
| `开发需求.txt:554` | 编织 7 解锁"织工坊、制衣坊、羊毛布、亚麻布" | 只有 1 个 Weaver，无布类中间品、无独立制衣坊 | 记偏差：Weaver 兼制衣，亚麻/羊毛直接入配方 |
| `开发需求.txt:612` | 织工坊/制衣坊 ← 夯土建筑（thatching） | 与 `:554` 自相矛盾 | 采用 weaving 解锁（计划 3.4），需求侧冲突需裁定 |
| `开发需求.txt:138` | 亚麻做夏装、弓、钓竿，余料高价出售 | 麻衣按计划作冬季档 .55；无"夏装"概念；era2 贸易仍卖 `Clothing`（`ValleyTrade.cs:48`） | 建议贸易改卖 `LinenRobe` 4 件，按 `:684` 每件 5 价值 |
| `开发需求.txt:17` | 服装变体：夏装/冬装/**皮甲** | 皮甲仅 `Attire.Armor` 状态（`People.json:8 armorHides=3`），无物品、无图标 | 记偏差；era2 可补 hide-armor 配方或维持状态机 |
| 计划 3.4 | 棉衣=羊毛 4 或棉花 4+单宁 1 | 本作无棉花作物 | 按用户口径固定羊毛 4+单宁 1（`ValleyRecipes.cs:86`） |
| 计划 3.4 | 草衣 era0 可工坊/手工 | 实际落 Tannery/tanning（`ValleyRecipes.cs:40`） | 建议迁 Workshop 或明确"制革架可编草绳" |
| 计划 3.4 末 | 旧 `Goods.Clothing` 视作麻衣 tier=1 | 存档仍 format 2（`ValleyData.cs:214`） | 升 3 时把 Clothing 折算 LinenRobe |
| 计划第五章 | 44 科技"空壳科技清 0" | stilting 无落点；megalithism 仅墓冢（`ValleyCorpses.cs:130-175`）；pulse/flax/sheep/pig 无 era2 配方 | 验收需白名单，或第十四轮补 Bridge/巨石加成 |

**行号漂移提示**：本快照 `CraftingWork` 只在生产入口 `ValleyDay.cs:366` 调用一次；若后续在 `ComputeReason`（`ValleyDay.cs:142`，理由 switch 从 `:152` 起）中复用，注意该函数作用域没有 `person`/`efficiency`，只能做只读判断（理由路径应直接查 `ValleyRecipes.CanCraft`）。
