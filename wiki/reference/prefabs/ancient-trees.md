---
title: "远古树两族：萌芽石与阴郁之棘（ancienttree_gem／ancienttree_nightvision 各 7 注册）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: complex
summary: "prefabs/ancienttrees.lua 的 MakeAncientTree 按 TREE_DEFS 的键循环展开，每族产出成树、树苗、苗物品、放置器与蜡封苗物品五个注册，另有 waxed_plants.lua 补出成树与树苗的蜡封版；成树是 20 点工作量（MINE／CHOP）的可采障碍物，砍倒时按掉落表逐条掷点（1.0 条直接给，0.5 条为基准概率并可被工作者幸运修正）并另尝试生成 1 颗惊喜种子后留桩；果实再生的地块资格不看季节，但排新计时会过春季系数；阴郁之棘的可采窗口随昼夜切换：非洞穴、醒着且有果时的切换有 1–3 秒相位延迟（初始化／休眠即时；洞穴按模拟夜间处理）；给成树打蜡会得到无采集无掉落的摆设，给树苗打蜡则永久冻结成长。"
aliases: ["ancienttree_gem", "ancienttree_gem_waxed", "ancienttree_gem_sapling", "ancienttree_gem_sapling_waxed", "ancienttree_gem_sapling_item", "ancienttree_gem_sapling_item_placer", "ancienttree_gem_sapling_item_waxed", "ancienttree_nightvision", "ancienttree_nightvision_waxed", "ancienttree_nightvision_sapling", "ancienttree_nightvision_sapling_waxed", "ancienttree_nightvision_sapling_item", "ancienttree_nightvision_sapling_item_placer", "ancienttree_nightvision_sapling_item_waxed", "萌芽石", "年轻萌芽石", "萌芽石苗", "阴郁之棘", "年轻阴郁之棘", "阴郁之棘苗", "远古树", "远古树苗"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ancienttrees.lua", "prefabs/ancienttree_defs.lua", "prefabs/ancienttree_seed.lua", "prefabs/ancienttree_fruits.lua", "prefabs/waxed_plants.lua", "prefabs/waxed_plant_common.lua", "prefabs/veggies.lua", "components/growable.lua", "components/pickable.lua", "components/workable.lua", "components/lootdropper.lua", "components/waxable.lua", "components/wax.lua", "components/sheltered.lua", "components/deployable.lua", "components/map.lua", "components/treegrowthsolution.lua", "componentactions.lua", "componentutil.lua", "actions.lua", "prefabs/turfs.lua", "prefabs/beeswax_spray.lua", "prefabs/books.lua", "standardcomponents.lua", "simutil.lua", "tuning.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古树两族：萌芽石与阴郁之棘（ancienttree_gem／ancienttree_nightvision 各 7 注册）

## 快速判断

- 职责与适用：`prefabs/ancienttrees.lua` 不导出固定注册表，而是 `for name, data in pairs(TREE_DEFS)` 逐族调用 `MakeAncientTree(name, data)`，把名字拼成 `"ancienttree_"..name` 一整套（[循环](../../../raw/current/scripts/prefabs/ancienttrees.lua#L696-L698)、[返回的 5 个注册](../../../raw/current/scripts/prefabs/ancienttrees.lua#L672-L686)）；`prefabs/waxed_plants.lua` 再为每族补出成树与树苗的蜡封版（[接入](../../../raw/current/scripts/prefabs/waxed_plants.lua#L856-L859)）。当前 `TREE_DEFS` 只有 `gem`（萌芽石，石系，`MINE`）与 `nightvision`（阴郁之棘，木系，`CHOP`）两键，故全族 14 个注册（[定义](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L186-L335)）。
- 优先使用：要改一族的数值／掉落／门禁，改 `ancienttree_defs.lua` 的 `TREE_DEFS` 字段——但先分清命中的是哪一层：登记期（载入时的 prefab 名展开、资产表、掉落表引用、放置器参数）只在载入那一刻求值；工厂闭包在**每次构造**时重读同一 `data` 表的字段。对**已存在实例**又分三类：①构造时复制进组件的值——`pickable.product`／`baseregentime`／`numtoharvest`（`SetUp(data.fruit_prefab, PLANT_DATA.fruit_regen.max, data.numtoharvest)`）与 `workable` 的动作、工作量（`ACTIONS[data.workaction]`、`TUNING.ANCIENTTREE_WORK`）——改表**不回溯**，只能改组件字段；②表引用——`inst.sounds = TREE_DEFS[inst.type].sounds`，改表内字段会跟着变；③检查时按 `inst.type` 回查——下次检查树苗的地块／季节门禁或在成树再生回调中检查地块时，才会读取修改后的 `TREE_DEFS[inst.type].GROW_CONSTRAINT`。单改表不会触发检查，也不会重排当前计时（[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L502-L517)、[SetUp](../../../raw/current/scripts/components/pickable.lua#L222-L228)、[赋值](../../../raw/current/scripts/prefabs/ancienttrees.lua#L483-L485)、[门禁](../../../raw/current/scripts/prefabs/ancienttrees.lua#L160-L189)、[果实地块](../../../raw/current/scripts/prefabs/ancienttrees.lua#L347-L353)）。`AddPrefabPostInit` 只作用于**之后生成**的实例；要动已存在的实体，见[典型接入](#典型接入)与三层明细[往 TREE_DEFS 里加类型](#往-treedefs-里加类型)。树木生长节奏在 `TUNING.ANCIENTTREE_GROW_TIME`，工作量在 `TUNING.ANCIENTTREE_WORK`（[常量](../../../raw/current/scripts/tuning.lua#L8274-L8280)）。
- 重要副作用：砍倒时按掉落表逐条结算——`chance >= 1.0` 的条目直接给，其余按该条基础概率掷点，掷点时 `GetChance` 会先找 `health.causeofdeath`、再找 `workable.lastworker`，用其幸运修正概率；随后按 `numtoharvest` 把树上未采的果实补掉，最后 `SpawnLootPrefab` 尝试生成 1 颗 `ancienttree_seed`（拿到实体才 `SetType`／`TransferPlantData`）（[结算](../../../raw/current/scripts/prefabs/ancienttrees.lua#L290-L330)、[掷点](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)、[幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)）；果实再生的**地点判据**只看地块（不含季节），但排新计时会过春季系数（[判定](../../../raw/current/scripts/prefabs/ancienttrees.lua#L347-L353)、[系数](../../../raw/current/scripts/simutil.lua#L563-L565)）；只有树苗生长受地块／季节两组门禁，且门槛按阶段不同：种子阶段满足其一即继续，幼苗阶段两者都要。
- 修改边界：树种 `ancienttree_seed`／`ancienttree_seed_placer` 的入栏与部署链见 [[reference/prefabs/ancient-tree-seed]]，本页只写它们产出的对象；果实本体（开壳、夜视 buff）见 [[reference/prefabs/ancient-fruit]]，木／危险种子的通用种树链见 [[reference/prefabs/special-tree-planting]]、[[reference/prefabs/tree-seeds]]。本页不覆盖世界生成：按 `ancienttree` 检索整个 scripts 根，只有 `messagebottletreasures`（海瓶／海盗箱）与海洋纪念碑布景的沉船箱把种子作为容器战利品产出（本族自身的砍树与挖苗回收另见下文），其余命中是加载表（`prefablist`）、图鉴（`scrapbookdata`／`scrapbook_prefabs`）、皮肤表（`skins_defs_data`）与蜡封喷雾的依赖声明这类登记清单；没有任何房间或布局放置成树（[种子来源](../../../raw/current/scripts/messagebottletreasures.lua#L224-L227)、[加载表](../../../raw/current/scripts/prefablist.lua#L31-L33)、[图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L28-L34)）。

## 注册与构造

| 注册名／变体（每族各一） | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ancienttree_<type>` | `FullTreeFn`：Transform／AnimState／SoundEmitter／MiniMap／Network → `MakeObstaclePhysics`＋`SetDeploySmartRadius` → 标签与雪覆盖 → `common_postinit` → `SetPristine` → 客户端返回 → 主模拟接线 → `MakeWaxablePlant` → `master_postinit` | 成树：inspectable／lootdropper／pickable／workable（`TUNING.ANCIENTTREE_WORK`）＋`MakeHauntableWork`；`shadow_size` 只有木系设 4.5。[工厂](../../../raw/current/scripts/prefabs/ancienttrees.lua#L435-L538) |
| `ancienttree_<type>_sapling` | `SaplingFn`：bank／build 固定为 `ancienttree_seed`、播 `idle_planted`、`displaynamefn` 按阶段取名 → `SetPristine` → 主模拟建 growable／workable／`WatchWorldState("season")` | 世界里种下的树苗；资产表与成树共用（同一 `assets`），但工厂只加 Transform／AnimState／SoundEmitter／Network，**没有** MiniMapEntity。[工厂](../../../raw/current/scripts/prefabs/ancienttrees.lua#L541-L618) |
| `ancienttree_<type>_sapling_item` | `SaplingItemFn`：`MakeInventoryPhysics`＋`MakeInventoryFloatable("large",0.2,0.55)` → `SetPristine` → inventoryitem／inspectable／deployable | 挖起的苗；`ondeploy = Sapling_OnDeploy` 还原成**第 2 阶段**的树苗。[工厂](../../../raw/current/scripts/prefabs/ancienttrees.lua#L620-L663) |
| `ancienttree_<type>_sapling_item_placer` | `MakePlacer(name, data.bank, data.build, "sprout_idle")` | 放置预览只播 `sprout_idle`，与成树/苗的真实动画无关。[注册](../../../raw/current/scripts/prefabs/ancienttrees.lua#L675-L675) |
| `ancienttree_<type>_sapling_item_waxed` | `WAXED_PLANTS.CreateDugWaxedPlant`：inventoryitem（`imagename` ← 苗物品）＋inspectable＋**fuel** ＋deployable（先 `PLANT` 再被 `master_postinit` 改成 `DEFAULT`） | 蜡封苗物品；`master_postinit` 里 `RemoveComponent("fuel")`；传入的 `DEPLOYSPACING.PLCAER_DEFAULT` 是拼写错误（取值为 nil），所以根本没调到 `SetDeploySpacing`，间距停在 `DEPLOYSPACING.DEFAULT`。[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L676-L686)、[宿主改造](../../../raw/current/scripts/prefabs/ancienttrees.lua#L666-L670) |
| `ancienttree_<type>_waxed` | `CreateWaxedAncientTree` → `WAXED_PLANTS.CreateWaxedPlant`：只有 lootdropper／inspectable／workable（工作量 1）＋`MakeSnowCovered`＋`MakeHauntable` | 蜡封成树：**没有** pickable，也没有任何成长或再生；工作量固定 1。父株为树桩时 `WaxPlant` 取到的动画键是 `<type>_stump`，`Configure` 再把动作改成 `DIG` 并去掉碰撞。[工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L587-L619)、[动画键](../../../raw/current/scripts/prefabs/waxed_plants.lua#L563-L567)、[Configure](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L61-L68) |
| `ancienttree_<type>_sapling_waxed` | `CreateWaxedAncientTreeSapling`：同上，`action = "DIG"`，`getanim_fn` 按父株 `statedata` 选 `seed`／`sprout` | 蜡封树苗：**没有** growable，动画由父株阶段定格。[工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L652-L677) |

三份资产表统一用 `anim/<build>.zip`、`MINIMAP_IMAGE ancienttree_<name>_stump.png` 与 `SCRIPT ancienttree_defs.lua`，成树的依赖表另列果实、三种苗与放置器（[资产](../../../raw/current/scripts/prefabs/ancienttrees.lua#L416-L427)）。`SetSharedLootTable` 只是把表塞进全局 `LootTables` 字典，不会自动挂到同名 prefab：`lootdropper` 的 `chanceloottable` 构造时是 nil，只有显式 `SetChanceLootTable` 才赋值。成树在工厂里显式设置，蜡封成树的 `lootdropper` 从未调用，所以它连掷点表都没有（[注册](../../../raw/current/scripts/prefabs/ancienttrees.lua#L432-L433)、[构造默认](../../../raw/current/scripts/components/lootdropper.lua#L11-L11)、[赋值](../../../raw/current/scripts/components/lootdropper.lua#L26-L28)、[消费](../../../raw/current/scripts/components/lootdropper.lua#L213-L214)）。

### 两族的差异

| 项目 | `gem`（萌芽石） | `nightvision`（阴郁之棘） | 证据 |
|---|---|---|---|
| 显示名 | 萌芽石／年轻萌芽石／萌芽石苗 | 阴郁之棘／年轻阴郁之棘／阴郁之棘苗 | [NAMES](../../../raw/current/scripts/languages/chinese_s.po#L341349-L341377) |
| 工作量 | `MINE`，20 点 | `CHOP`，20 点 | [动作](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L206-L206)、[常量](../../../raw/current/scripts/tuning.lua#L8280) |
| 地块门禁 | ROCKY／UNDERROCK／VENT | MARSH／MUD | [地块](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L196-L204)、[木系](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L264-L271) |
| 季节门禁 | 夏 | 冬 | 同上 |
| 果实 | `ancientfruit_gem`，一次采 3 个 | `ancientfruit_nightvision`，一次采 4 个 | [果实](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L210-L211)、[木系果实](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L277-L278) |
| 砍倒掉落 | 3 岩＋1 燧石＋1 木炭为 `1.0` 条直接给，另 3 条各以基准概率 0.5 逐条掷 | 5 木＋1 树枝为 `1.0` 条，另 2 条各以基准概率 0.5 逐条掷 | [石系表](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L213-L230)、[木系表](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L280-L297)、[掷点与修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) |
| 树桩掉落 | 2 岩 | 2 木 | 同上 `stump` 段 |
| 遮蔽／雪／倒向 | 无 `shelter`、无雪覆盖、`directional_fall=false` | 有 `shelter`（雨天/过热遮蔽）、有雪覆盖与月雹堆积、按相对镜头方向倒下 | [字段](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L192-L194)、[木系字段](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L260-L262) |
| 碰撞／影子 | 半径 1，无 DynamicShadow | 半径 0.6，影子 4.5 | [石系](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L241-L241)、[木系](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L275-L275) |
| 光照小动作 | `slurtlepickable` 标签、`fire_loop`／`fire_glow` 提亮与 bloom | `fruit` 符号 0.4 提亮 | [石系 postinit](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L243-L249)、[木系 postinit](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L310-L313) |

## TREE_DEFS 公共口径

本节承接 [[reference/prefabs/ancient-tree-seed]] 与蜡封链对「树阶段／可采语义」的引用，是 `TREE_DEFS` 的主维护处。

| 字段 | 谁读它 | 语义与默认 | 证据 |
|---|---|---|---|
| `build`／`bank` | 成树 AnimState、资产表、放置器、蜡封工厂 | 既是动画包名也是 bank 名；两族同名 | [成树](../../../raw/current/scripts/prefabs/ancienttrees.lua#L455-L456) |
| `snowcovered` | 成树 | `true` 才 `MakeSnowCoveredPristine`＋`MakeSnowCovered`＋`SetLunarHailBuildupAmountLarge` | [分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L469-L471)、[主模拟分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L521-L524) |
| `shelter` | 成树 | `true` 时加 `shelter` 标签；玩家 `sheltered` 组件按 2 格内 `shelter` 实体判定遮蔽，树桩移除该标签 | [加标签](../../../raw/current/scripts/prefabs/ancienttrees.lua#L465-L467)、[判定](../../../raw/current/scripts/components/sheltered.lua#L63-L82)、[去标签](../../../raw/current/scripts/prefabs/ancienttrees.lua#L266-L267) |
| `directional_fall` | 成树 | 只有木系为 `true`：掉落与补果沿镜头右向量偏到两侧；石系 `false`，倒向动画仍随机左右，但两侧落点都是本体位置 | [分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L293-L303)、[投放](../../../raw/current/scripts/prefabs/ancienttrees.lua#L311-L321) |
| `GROW_CONSTRAINT.TILE`／`SEASON` | 树苗门禁、成树再生 | 地块可写表（多块）或单值；季节单值 | [判据](../../../raw/current/scripts/prefabs/ancienttrees.lua#L160-L190) |
| `workaction` | 成树 workable | 字符串键，`ACTIONS[data.workaction]` | [接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L513-L517) |
| `fruit_prefab`／`numtoharvest` | 成树 pickable | `SetUp(product, 25 天, numtoharvest)`；`numtoharvest` 同时是「采摘一次给几个」与「砍倒时补几个」 | [SetUp](../../../raw/current/scripts/prefabs/ancienttrees.lua#L508-L508)、[采摘](../../../raw/current/scripts/components/pickable.lua#L535-L560)、[砍倒补果](../../../raw/current/scripts/prefabs/ancienttrees.lua#L321-L326) |
| `LOOT.full`／`LOOT.stump` | 掉落表 | 逐条独立掷点：`chance >= 1.0` 直接加入，其余按 `math.random() <= GetChance(chance)`；`GetChance` 会取 `health.causeofdeath` 或 `workable.lastworker` 的幸运修正，所以表里的 0.5 是**基准概率**而非定值 | [掷点](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)、[修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) |
| `sounds` | 成树／树苗 | `grow`（生长音）、`onshowfruits`、`onpicked`、`onworkfinish`、`ambience` 五项，实例上存为 `inst.sounds` | [字段](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L232-L239)、[赋值](../../../raw/current/scripts/prefabs/ancienttrees.lua#L483-L485) |
| `shadow_size` | 成树 | 省略即不建 DynamicShadow | [分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L444-L447) |
| `physics_rad` | 成树 | `MakeObstaclePhysics(inst, rad)` | [接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L449-L450) |
| `common_postinit` | 双端 | 在 `SetPristine` **之前**执行，所以能加双端标签与光照覆盖 | [调用点](../../../raw/current/scripts/prefabs/ancienttrees.lua#L469-L473) |
| `master_postinit` | 仅主模拟 | 在 pickable／workable／waxable 全部接好之后执行，阴郁之棘用它替换三个 pickable 回调 | [调用点](../../../raw/current/scripts/prefabs/ancienttrees.lua#L532-L538)、[替换](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L315-L333) |

### 长成门禁（GROW_CONSTRAINT）

树苗的 `growable.pausereasons` 只有两个键：`WRONG_TILE`／`WRONG_SEASON`（[常量](../../../raw/current/scripts/prefabs/ancienttrees.lua#L11-L15)）。判定分两档，**这是最容易写错的一段**：

- 第 1 阶段（`statedata[1].name == "seed"`）：地块**或**季节任一满足就同时 `Resume` 两个原因并直接返回，即「有一个条件对就继续长」（[早退分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L169-L176)）。
- 第 2 阶段（`sprout`）：两个条件分别 `Resume`／`Pause`，任一不满足即停表（[双门禁](../../../raw/current/scripts/prefabs/ancienttrees.lua#L179-L189)）。`Pause` 会把剩余时间存进 `pausedremaining`，`Resume` 只有在没有任何原因残留时才重排任务（[暂停/恢复](../../../raw/current/scripts/components/growable.lua#L155-L203)）。
- 常规重判点有四处：树苗构造后第 0 帧、每阶段 `OnSetStage` 的下一帧、`WatchWorldState("season")`、苗物品部署时（[构造期](../../../raw/current/scripts/prefabs/ancienttrees.lua#L51-L51)、[部署](../../../raw/current/scripts/prefabs/ancienttrees.lua#L147-L147)、[季节监听](../../../raw/current/scripts/prefabs/ancienttrees.lua#L602-L604)）；法术推进另有一处 `Sapling_DoMagicGrowthFn`（[法术](../../../raw/current/scripts/prefabs/ancienttrees.lua#L195-L195)）。地块本身可以被铺地皮改写（`Map:SetTile` 会推 `onterraform`，[改写](../../../raw/current/scripts/components/map.lua#L3-L8)、[铺地皮](../../../raw/current/scripts/prefabs/turfs.lua#L8-L17)），但树苗不监听地形事件，换地或修改门禁表后，都要等上述入口下次执行检查，才会重新判定。

树苗被法术推进时走 `Sapling_DoMagicGrowthFn`：先重判门禁，**停表中就直接返回**，否则只 `DoGrowth()` 一次即一个阶段（[法术生长](../../../raw/current/scripts/prefabs/ancienttrees.lua#L192-L202)）。

### 果实再生时长的来源（PLANT_DATA）

`PLANT_DATA.fruit_regen` 是 12–25 天（`TUNING.TOTAL_DAY_TIME` 为 480 秒下的写法，[定义](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L337-L340)）。它不直接进 `pickable`：`SetUp` 只拿到 `PLANT_DATA.fruit_regen.max`（25 天）作初值（[初值](../../../raw/current/scripts/prefabs/ancienttrees.lua#L508-L508)），真正的随机值来自每颗种子的 `_plantdata`，沿「种子→树苗→成树→再掉出的种子」一路 `TransferPlantData` 复制（[复制点](../../../raw/current/scripts/prefabs/ancienttrees.lua#L221-L223)），成树在 `OnGrowthFull`／读档时用 `Full_UpdatePickableRegenTime` 把它写进 `regentime` 与 `baseregentime`（[写入](../../../raw/current/scripts/prefabs/ancienttrees.lua#L374-L379)、[读档](../../../raw/current/scripts/prefabs/ancienttrees.lua#L389-L398)）。没有 `_plantdata` 的实例（控制台刷的、老存档缺字段的）用的就是这个基础值 25 天，但它只是 `baseregentime`，实际排表仍会过春季系数。每次排新计时（采摘后与延迟置空时）都会经过 `SpringGrowthMod`（春季 ×0.75，[修正](../../../raw/current/scripts/simutil.lua#L563-L565)、[采摘排程](../../../raw/current/scripts/components/pickable.lua#L559-L560)、[置空排程](../../../raw/current/scripts/components/pickable.lua#L438-L447)）。

### 往 TREE_DEFS 里加类型

`TREE_DEFS` 挂了 `__newindex`，新增键时会把 `v.modded = true`（[元表](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L342-L346)）。它的读取方是 `ancienttrees.lua`（注册展开与工厂字段）、`ancienttree_seed.lua`（随机树种／部署兜底）、`waxed_plants.lua`（蜡封工厂与动画集）、`beeswax_spray.lua`（依赖声明）；`ancienttree_fruits.lua` 只 `require` 未读取，世界生成也不读这张表（[展开](../../../raw/current/scripts/prefabs/ancienttrees.lua#L696-L698)、[蜡封动画集](../../../raw/current/scripts/prefabs/waxed_plants.lua#L563-L567)、[蜡封工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L856-L859)、[喷雾依赖](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L62-L67)）。

注册只在 `ancienttrees.lua` 载入时按 `pairs` 展开一次；但同一张 `data` 表在不同阶段的读取时机不同，改表前先分清命中哪一层：

| 层 | 何时读取 | 改表后的效果 |
|---|---|---|
| 登记期（载入一次） | `pairs(TREE_DEFS)` 展名；`Asset("ANIM", "anim/"..data.build..".zip")`、`SetSharedLootTable(..., data.LOOT.full)`、`MakePlacer(..., data.bank, data.build, ...)` 均在此时求值（[展开](../../../raw/current/scripts/prefabs/ancienttrees.lua#L696-L698)、[资产与表](../../../raw/current/scripts/prefabs/ancienttrees.lua#L416-L433)） | 只影响该次载入造出的 prefab／资产清单；`SetSharedLootTable` 存的是**表引用**，事后改 `LOOT` 表内某条的数值仍生效，但把 `LOOT.full` 换成新表不会 |
| 构造期（每次 `SpawnPrefab` 跑工厂） | 闭包每次重读 `data` 字段：`build`／`bank`／`physics_rad`／`shadow_size`／`shelter`／`snowcovered`／`directional_fall`／`workaction`／`fruit_prefab`／`numtoharvest`／`sounds`／`common_postinit`／`master_postinit`（[读取点](../../../raw/current/scripts/prefabs/ancienttrees.lua#L449-L524)） | 对**之后构造**的成树／树苗／苗物品生效 |
| 已存在实例 | 实例和组件各自保留已复制的值；`inst.sounds` 保留声音表引用；门禁与果实地块判定在各自检查时回查 `TREE_DEFS[inst.type]`（[门禁](../../../raw/current/scripts/prefabs/ancienttrees.lua#L160-L161)、[果实地块](../../../raw/current/scripts/prefabs/ancienttrees.lua#L347-L348)、[sounds 赋值](../../../raw/current/scripts/prefabs/ancienttrees.lua#L483-L485)） | 下次检查才读新的 `GROW_CONSTRAINT`，使用 `inst.sounds` 的代码会读到该引用内的新值；改 `numtoharvest` 这类已复制字段要直接改组件；`AddPrefabPostInit` 不回溯 |

蜡封与果实的载入边界各算各的：`waxed_plants.lua` 在自己的载入期按同一张表建 `<name>_waxed`（[蜡封工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L856-L859)），`beeswax_spray.lua` 也在载入期把蜡封名塞进依赖表（[喷雾依赖](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L62-L67)）；`ancienttree_fruits.lua` 只 `require` 了这张表、正文没有读取（未使用的导入，[导入](../../../raw/current/scripts/prefabs/ancienttree_fruits.lua#L1-L1)）；`ancienttree_seed.lua` 则在构造与部署兜底时读（见下）。因此：

- 在它**之前**插入的键能拿到 `ancienttrees.lua` 当次登记的 5 项（成树／树苗／苗物品／放置器／苗物品蜡封），前提是自备 `anim/<build>.zip`、`ancienttree_<name>_stump.png` 与果实 prefab；另 2 项（`<name>_waxed` 成树与 `<name>_sapling_waxed`）由 `waxed_plants.lua` 载入时另行登记，要求它也看到该键；
- 在它**之后**插入的键不会得到成树／树苗／苗物品／放置器注册，但蜡封工厂与喷雾依赖若晚于插入点求值，仍会按同一张表造出指向不存在基座的 `<name>_waxed` prefab 与依赖声明，属于坏状态；
- 种子是最危险的一环：构造时从 `TREE_DEFS` 摇键，`OnDeploy` 里直接 `SpawnPrefab("ancienttree_"..type.."_sapling")` 并在没判空的情况下取字段，缺注册会当场报错（[取值](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L109-L112)、[种子部署](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L30-L32)、[苗部署](../../../raw/current/scripts/prefabs/ancienttrees.lua#L140-L142)）。

## 成树：采集、砍倒与树桩

### 果实与采集

- `pickable:SetUp(fruit_prefab, 25 天, numtoharvest)` 之后三个回调都被换成 `Full_OnRegenFn`／`Full_OnPickedFn`／`Full_OnMakeEmptyFn`，前两者只做动画与音效，真正的掉落由 `pickable` 自己用 `product`＋`numtoharvest` 生成（[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L506-L511)）。一次 `Pick` 给 `numtoharvest` 个果实，并立刻把 `canbepicked` 置 false、按 `baseregentime` 排下一次再生（[结算](../../../raw/current/scripts/components/pickable.lua#L535-L568)）。
- 再生到点时 `Pickable:Regen` **先把 `canbepicked` 置真再回调宿主**；宿主 `Full_OnRegenFn` 才判地块，不合格就 `DoTaskInTime(0, _MakeEmpty)` 预约下一帧置空——置空又按 `baseregentime` 排一整个新计时（同样过春季系数），所以表现是「延后重试」而不是「拒绝再生」（[Regen](../../../raw/current/scripts/components/pickable.lua#L386-L395)、[宿主分支](../../../raw/current/scripts/prefabs/ancienttrees.lua#L355-L372)、[置空](../../../raw/current/scripts/components/pickable.lua#L426-L447)）。
- 成树在 `SetPristine` 前就带了 `plant`／`tree`／`no_force_grow`／`ancienttree`／`event_trigger` 标签（[标签](../../../raw/current/scripts/prefabs/ancienttrees.lua#L459-L463)）；`no_force_grow` 让树生长溶液直接返回 false（[判定](../../../raw/current/scripts/components/treegrowthsolution.lua#L6-L12)），而 `book_silviculture` 的候选表把 `ancienttree` 与 `pickable` 都列进排除项，所以成树不属于造林书的目标（[候选表](../../../raw/current/scripts/prefabs/books.lua#L20-L20)、[筛选](../../../raw/current/scripts/prefabs/books.lua#L516-L533)）。
- 成树**没有** `burnable`／`propagator`，整段构造只挂 inspectable／lootdropper／pickable／workable／hauntable／waxable（[挂载清单](../../../raw/current/scripts/prefabs/ancienttrees.lua#L499-L538)）；`MakeHauntableWork` 注册返回 false 的空回调，不推进工作（[工厂](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)）。

### 阴郁之棘的昼夜切换

木系的 `master_postinit` 用一整套函数把「果实可见／可采」绑到世界状态上（[安装](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L315-L333)）：

- 非洞穴世界：`WatchWorldState("isnight")`，并在第 0 帧用当前昼夜先跑一次；洞穴世界不监听，直接以 `isnight = true` 初始化（[初始化](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L326-L331)）。
- 非洞穴世界里，醒着且有果时切换**不是瞬时**的：`OnIsNight` 先排一个 1–3 秒的相位任务（新一次切换会取消旧任务），`NightVision_HideFruits` 执行时才把 `caninteractwith` 置 false，果实层还要等 `retract_fruit_full` 播完（动画末减 1 帧）才隐藏；切到夜晚同样可能晚 1–3 秒才开放。只有初始化与 `IsAsleep()` 走即时分支，洞穴不监听世界状态、直接以 `isnight = true` 走同一条路径（[延迟任务](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L22-L30)、[关闭与隐藏](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L30-L45)、[打开](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L47-L70)、[相位判定](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L75-L114)、[初始化](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L315-L333)）。`caninteractwith = false` 期间 `Pick` 直接失败（[门禁](../../../raw/current/scripts/components/pickable.lua#L535-L536)），`pickable` 标签也随之消失（[标签同步](../../../raw/current/scripts/components/pickable.lua#L1-L6)）。
- 再生回调也换成木系版本：地块不对就延后一拍 `MakeEmpty`；地块对但**不是夜晚且不在洞穴**时只把 `caninteractwith` 关掉，果实保留着等下一个夜晚再显形（[再生](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L146-L181)、[条件](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L151-L161)）。

### 砍倒、掉落与树桩

`Full_OnWorkedFinish` 的顺序是：算倒向 → 隐藏 `fruit` → 播 `onworkfinish` 与 `fallleft`／`fallright` → `lootdropper:DropLoot(倒向侧)` → 若树上还有果实，在**对侧**补 `numtoharvest` 个果实（判据是 `pickable:CanBePicked()`，它只返回 `canbepicked`、不看 `caninteractwith`，所以白天不可交互的阴郁之棘照样补果）→ `SpawnLootPrefab("ancienttree_seed", 倒向侧)` 尝试生成 1 次，拿到实体才 `SetType(inst.type)`＋`TransferPlantData` → `MakeStump()` → 16 帧后震屏。两侧落点初值都是本体位置：只有 `directional_fall` 为真的木系会沿镜头右向量偏到两侧；石系的掉落、补果与种子都从本体位置投放——`SpawnLootPrefab`／`DropLoot` 先把实体放到该点，有物理体的再给一个随机水平速度抛散（[全文](../../../raw/current/scripts/prefabs/ancienttrees.lua#L290-L331)、[投放](../../../raw/current/scripts/components/lootdropper.lua#L321-L379)）。

`Full_MakeStump` 会按原 workable 的动作分叉：成树阶段木系是 `CHOP`、石系是 `MINE`，变桩时前者换 `DIG` 留 **1** 点、后者继续 `MINE` 留 **3** 点；同时移除 pickable／workable 后重建 workable、加 `stump`、去 `shelter`、收掉物理与影子、小地图换 `ancienttree_<type>_stump.png`（[树桩](../../../raw/current/scripts/prefabs/ancienttrees.lua#L257-L284)）。挖桩用 `ancienttree_<type>_stump` 掉落表后自删（[挖桩](../../../raw/current/scripts/prefabs/ancienttrees.lua#L250-L255)）。

存读：`data.plantdata` 保存 `_plantdata`，`data.stump` 为真时读档走 `MakeStump()` 并播 `stump` 动画（[存](../../../raw/current/scripts/prefabs/ancienttrees.lua#L381-L398)）。小地图初始图标是 `ancienttree_<type>.png`、优先级 3，树桩改优先级 1（[图标](../../../raw/current/scripts/prefabs/ancienttrees.lua#L452-L453)）。

## 蜡封变体

`waxed_plant_common` 是供宿主调用的模块，导出 `CreateWaxedPlant`、`CreateDugWaxedPlant` 和 `WaxPlant`。实际注册名来自工厂参数。`waxed_plants.lua` 调地面工厂拼 `data.prefab.."_waxed"`，其中包括月树及远古树两族。远古树的库存苗由 `ancienttrees.lua` 调挖出物工厂，拼 `parentprefab.."_waxed"`。对应的草丛／树苗和浆果丛挖出件见 [[reference/prefabs/grass-saplings#蜡封形态|草丛与树苗]]、[[reference/prefabs/berry-bushes|浆果丛]]。[模块出口](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L588-L593)、[地面注册](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L380)、[挖出物注册](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L538)、[成树与苗](../../../raw/current/scripts/prefabs/waxed_plants.lua#L587-L619)、[月树工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L798-L811)、[远古树的库存苗](../../../raw/current/scripts/prefabs/ancienttrees.lua#L666-L686)

地面工厂的存读档保存 `savedata` 并交 `Configure` 恢复。挖成库存件时复制这份数据，部署生成成功后才将它用在地面变体并消耗物品。[[reference/prefabs/giant-crops#打蜡换手与称重|巨型作物的打蜡]] 则在 `veggies.lua` 里通过自身的 `dowaxfn` 状态替换与工厂注册。[地面存读档](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L227-L237)、[挖出与复制](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L168)、[部署与存读档](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L415)、[作物替换](../../../raw/current/scripts/prefabs/veggies.lua#L290-L308)、[作物配置](../../../raw/current/scripts/prefabs/veggies.lua#L898)、[作物注册](../../../raw/current/scripts/prefabs/veggies.lua#L1089)

- 两族的成树与树苗都挂了 `MakeWaxablePlant`，即 `waxable`＋`WAXED_PLANTS.WaxPlant`＋`SetNeedsSpray()`（[宿主](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685)）。`needs_spray` 为真时普通蜂蜡会被 `Waxable:Wax` 拒绝，只有带 `wax` 且 `is_spray` 的道具（`beeswax_spray`）能生效（[拒绝](../../../raw/current/scripts/components/waxable.lua#L38-L41)、[喷雾标记](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L130-L131)）。
- `WaxPlant` 要求 `plant.prefab.."_waxed"` 已注册，然后按父株的 bank／build／当前帧／缩放／颜色配置新实体并把父株删掉（[替换](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L586)）。树苗的「当前阶段」由 `AncientTreeSapling_GetAnimFn` 读父株 `statedata` 映射成 `seed`／`sprout`（[映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L628-L634)）。
- 蜡封实体只挂 lootdropper／inspectable／workable（工作量 1），**没有** growable、pickable、waxable（[构造](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L349-L371)）：成树打蜡后不能采果、不再生长；树苗打蜡后成长被永久定格。
- 蜡封成树的工作量与掉落：构造时 `workaction` 沿用族字段（石系 `MINE`、木系 `CHOP`），父株是树桩时 `Configure` 会把它改成 `DIG`；敲／挖一次后走 `OnWorked`——它的 `dug_prefab` 是 `dug_ancienttree_<type>_waxed`，以 `dug_ancienttree` 为模式检索整个 scripts 根无任何注册或构造，于是走 `Disappear`（2 秒淡出＋`qol1/wax_spray/fade`），**不掉任何东西**（[判定](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L170-L176)、[淡出](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L102-L160)）。
- 蜡封树桩是独立一条：`Full_MakeStump` 只移除 workable／pickable，`waxable` 与 `needswaxspray` 都还在（[树桩](../../../raw/current/scripts/prefabs/ancienttrees.lua#L257-L267)、[宿主挂载点](../../../raw/current/scripts/prefabs/ancienttrees.lua#L532-L532)），喷蜡门槛（`waxable` 且 `needswaxspray`↔`waxspray`）也满足（[门槛](../../../raw/current/scripts/componentactions.lua#L1941-L1945)），于是能喷出 `<type>_stump` 形态的蜡封树：播 `stump`、小地图换 `ancienttree_<type>_stump.png`、去掉碰撞、动作改 `DIG`（[动画键](../../../raw/current/scripts/prefabs/waxed_plants.lua#L563-L567)、[取值](../../../raw/current/scripts/prefabs/waxed_plants.lua#L569-L572)、[Configure](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L68)）。它同样没有 pickable 与掷点表，挖掉只淡出——原本能挖出的 `_stump` 掉落表（石系 2 岩／木系 2 木）也随之丢失。
- 蜡封树苗的 `dug_prefab` 是函数：`seed` 阶段返回 nil（同样走 `Disappear`），`sprout` 阶段返回 `ancienttree_<type>_sapling_item_waxed`（[取值](../../../raw/current/scripts/prefabs/waxed_plants.lua#L642-L650)）。蜡封苗物品重新种下时只 `Configure` 恢复外观，不会还原成会长的树苗（[部署](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L400)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：growable | 只有树苗挂；三段 `GROWTH_STAGES`，`magicgrowable`＋`domagicgrowthfn` | 主模拟；第 3 段的 `fn` 就是 `OnGrowthFull` | [[reference/components/growable]]；[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L584-L599)、[阶段表](../../../raw/current/scripts/prefabs/ancienttrees.lua#L97-L110) |
| 组件：pickable | 成树挂；产物／再生回调／`numtoharvest` | 主模拟；木系由 `master_postinit` 换成昼夜版本 | [[reference/components/pickable]]；[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L506-L511) |
| 组件：workable | 成树 20 点；树桩 3（MINE）或 1（DIG）；蜡封版 1 点（父株是树桩时动作被 `Configure` 改成 `DIG`） | 主模拟；`SetWorkLeft` 在 `maxwork <= 0` 时只做下限 1 的夹取 | [[reference/components/workable]]；[工作量](../../../raw/current/scripts/components/workable.lua#L83-L86) |
| 组件：lootdropper | `SetChanceLootTable("ancienttree_<type>")`，树桩换成 `_stump` 表 | 主模拟；逐条独立掷点，0.5 条可被 `lastworker` 的幸运抬高 | [[reference/components/lootdropper]]；[接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L502-L503)、[修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) |
| 组件：inspectable | 成树 `getstatus` 返回 `STUMP`；树苗 `getstatus` 返回暂停原因；`SetNameOverride` 只影响检视台词 | 主模拟；显示名来自 `displaynamefn` | [[reference/components/inspectable]]；[成树](../../../raw/current/scripts/prefabs/ancienttrees.lua#L499-L500)、[树苗](../../../raw/current/scripts/prefabs/ancienttrees.lua#L586-L588) |
| 组件：waxable／wax | 成树与树苗都挂；`Full_MakeStump` 不去 `waxable`，所以树桩也能喷蜡；只接受喷雾 | 主模拟 | [[reference/components/waxable]]；[宿主](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685) |
| 组件：deployable／inventoryitem | 只属于苗物品（`SaplingItemFn` 与蜡封苗物品） | 主模拟；蜡封苗物品把模式从 `PLANT` 改回 `DEFAULT` | [[reference/components/deployable]]；[改造](../../../raw/current/scripts/prefabs/ancienttrees.lua#L666-L670)、[模式比较](../../../raw/current/scripts/components/deployable.lua#L104-L118) |
| 组件：sheltered（玩家侧） | 木系成树的 `shelter` 标签让 2 格内玩家进入遮蔽态 | 树桩移除标签后失效 | [[reference/components/sheltered]]；[判定](../../../raw/current/scripts/components/sheltered.lua#L63-L82) |
| 标签：`no_force_grow`／`ancienttree`／`silviculture` | 拒绝树生长溶液与造林书；树苗带 `silviculture` 反而可被造林书推进一阶段 | 双端可见，`ancienttree` 在成树、`silviculture` 只在树苗 | [树苗标签](../../../raw/current/scripts/prefabs/ancienttrees.lua#L555-L557)、[书](../../../raw/current/scripts/prefabs/books.lua#L66-L80) |
| API／数据：`TUNING.ANCIENTTREE_GROW_TIME`／`ANCIENTTREE_WORK` | 生长时长与工作量 | 生长时长在每次 `StartGrowing` 时读，改表对后续阶段生效 | [常量](../../../raw/current/scripts/tuning.lua#L8274-L8280)、[读取](../../../raw/current/scripts/prefabs/ancienttrees.lua#L93-L95) |
| 关联 Prefab：`ancienttree_seed` | 砍倒时直接尝试生成 1 次（不走概率表）；树苗挖回按阶段返还（第 1 阶段返种子、第 2 阶段返苗物品） | 主模拟生成，继承 `_plantdata` | [[reference/prefabs/ancient-tree-seed]]；[生成](../../../raw/current/scripts/prefabs/ancienttrees.lua#L321-L326)、[挖起](../../../raw/current/scripts/prefabs/ancienttrees.lua#L115-L136) |
| 关联 Prefab：`ancientfruit_gem`／`ancientfruit_nightvision` | `pickable.product` | 主模拟生成 | [[reference/prefabs/ancient-fruit]] |
| 资源：anim／minimap | `anim/ancienttree_gem.zip`／`ancienttree_nightvision.zip`、`ancienttree_<type>_stump.png`；树苗借用 `ancienttree_seed` 的 bank／build | 只声明，不验证包内符号 | [资产](../../../raw/current/scripts/prefabs/ancienttrees.lua#L416-L427)、[树苗动画](../../../raw/current/scripts/prefabs/ancienttrees.lua#L551-L553) |

## 典型接入

### 把萌芽石改成单果小矿点

- 前提与选择：服务端 `modmain.lua`，按具体注册名挂钩。选 `AddPrefabPostInit` 而不改 `TREE_DEFS`：字段虽然会被工厂闭包在**之后构造**时读到，但已生成的成树已把当时的 `numtoharvest` 复制进 `pickable`，示例改的工作量也是直接写进 `workable`，两者都不随改表回溯（[三层读取](#往-treedefs-里加类型)、[拾取读取](../../../raw/current/scripts/components/pickable.lua#L535-L560)、[工作量读取](../../../raw/current/scripts/components/workable.lua#L83-L94)）。本示例只挂普通成树 `ancienttree_gem`，不挂蜡封变体（原因见下条）。
- 生效与撤销：只影响之后构造的普通成树；已生成实例要等它变桩（`MakeStump` 重建 workable 并重设为树桩的固定 3 点，post-init 不会重新跑）或重新构造才有机会改值；已排定的再生任务不会回溯。删掉这段代码后新实例恢复原值。
- 原版依据：`numtoharvest` 同时决定采摘产出与砍倒补果（见[果实与采集](#果实与采集)）；`workable.workleft` 是「工作量点数」，单次动作扣多少由工具／角色效率与倍率决定。

```lua
-- modmain.lua：萌芽石一次只给 1 个果实，工作量改成 10 点
local function tune_sproutrock(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end

    if inst.components.pickable ~= nil then
        inst.components.pickable.numtoharvest = 1
    end

    if inst.components.workable ~= nil
        and inst.components.workable:GetWorkAction() == GLOBAL.ACTIONS.MINE then
        inst.components.workable:SetWorkLeft(10)
    end
end

AddPrefabPostInit("ancienttree_gem", tune_sproutrock)
```

- 调整与验证：`SetWorkLeft` 在 `maxwork <= 0`（本族默认）时只做「至少 1」的下限夹取，所以设的是 **10 点工作量**；实际几下落完看单次扣的量——普通镐对 `MINE` 是 1 点，角色／工具倍率更高就少几下，太弱的工具还会被 `ShouldRecoil` 减为 0（[动作内计算](../../../raw/current/scripts/actions.lua#L1704-L1725)、[扣减](../../../raw/current/scripts/components/workable.lua#L130-L146)）。不挂蜡封变体是因为蜡封实体在 `SpawnPrefab` 时先按 `MINE` 构造、post-init 跟着跑，`WaxPlant→Configure` 之后才可能把动作改成 `DIG`，而 `SetWorkAction` 不改 `workleft`——结果会出现「DIG 但 10 点」的蜡封树桩。示例不动再生：`numtoharvest` 只决定「一次采几个」，采完后的等待仍走 `baseregentime`（该树的 12–25 天）；要连等待一起改，就在同一函数里写 `inst.components.pickable.baseregentime = ...`，并注意已排定的任务不会重排（[重算](../../../raw/current/scripts/components/pickable.lua#L559-L560)）。

## 常见陷阱与限制

- **字面搜 `Prefab("ancienttree_...")` 会漏掉整族**：注册名全部由 `"ancienttree_"..name` 拼接，源码里只有 `MakeAncientTree` 一段；核对应按 `TREE_DEFS` 的键展开成 7 个后缀再逐个 grep（后缀集合见[注册与构造](#注册与构造)）。
- **把「树苗门禁」当成两段一致**：`seed` 阶段地块或季节任一满足即继续，`sprout` 阶段必须两者都满足（[判据](../../../raw/current/scripts/prefabs/ancienttrees.lua#L160-L190)）。
- **以为砍倒时先掉种子再掉果**：顺序是掉落表 → 补果 → 种子 → 变桩；「补果」的判据是 `CanBePicked()`（只返回 `canbepicked`），所以采空过的树不补果，而白天不可交互的阴郁之棘仍会补（[顺序](../../../raw/current/scripts/prefabs/ancienttrees.lua#L290-L331)、[判据](../../../raw/current/scripts/components/pickable.lua#L382-L384)）。
- **以为成树能烧或能靠作祟推进**：成树整段构造没有 burnable／propagator，`MakeHauntableWork` 的空回调返回 false（[挂载清单](../../../raw/current/scripts/prefabs/ancienttrees.lua#L499-L538)、[工厂](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)）。
- **把蜡封当成「保存生长进度」**：蜡封只复制外观（bank／build／当前帧／缩放／颜色），蜡封实体没有 growable 与 pickable，成树被敲／砍一次就直接淡出消失、蜡封苗物品重新种下也只恢复外观（[替换](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L586)、[淡出](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L170-L176)）。
- **把阴郁之棘的窗口当成「天黑才能采」的瞬时开关**：非洞穴、醒着且有果时，切换先排 1–3 秒任务；任务执行时就把 `caninteractwith` 关掉（开启侧同时置真），只有 `fruit` 符号的隐藏再等约一个动画长度减 1 帧。初始化与 `IsAsleep()` 走即时分支（[时序](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L21-L114)、[初始化](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L315-L333)）。
- **以为果实再生也看季节**：`CanRegenFruits` 的地块资格判据不含季节（季节只参与树苗门禁），但每次排新计时（采摘后、延迟置空后）会乘 `SpringGrowthMod`（春季 ×0.75），所以「12–25 天」在春季会缩短（[判定](../../../raw/current/scripts/prefabs/ancienttrees.lua#L347-L353)、[系数](../../../raw/current/scripts/simutil.lua#L563-L565)）。
- **把苗物品当 `DEPLOYMODE.PLANT`**：普通苗物品与蜡封苗物品最终都是 `DEFAULT` 模式，**不要求可种植地皮**，但不是「随便一块空地就能放」：先过 `IsDeployable`（骑乘时只允许 `complexprojectile`、手持浮具时只允许 `boatbuilder`），再过 `CanDeployAtPoint`：落点须可通行（带平台半径偏置与禁建边界），**有鼠标目标时**才额外要求它带 `player`／`walkableplatform`／`walkableperipheral`（服务端 `Deploy` 直接传 nil，不走这层），最后 `IsDeployPointClear` 还要排除 Wagpunk 结界区并按间距检查邻近可见实体；地块合格与否另由树苗门禁判定（[门禁链](../../../raw/current/scripts/components/deployable.lua#L89-L117)、[地图判定](../../../raw/current/scripts/components/map.lua#L263-L283)、[CanDeployAtPoint](../../../raw/current/scripts/components/map.lua#L316-L321)、[树苗门禁](../../../raw/current/scripts/prefabs/ancienttrees.lua#L169-L189)）。
- **中文名套用**：显示名走 `displaynamefn`／`STRINGS.NAMES[大写 prefab]` 这条回退链，本族**没有** `SetPrefabNameOverride` 借名；蜡封版没有独立译名，沿用父株名（[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L341349-L341377)、[回退链](../../../raw/current/scripts/entityscript.lua#L687-L692)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 源码审阅：2026-11-18，steam-buildid:26474873（与 `raw/current/BUILD.txt` 一致）。逐行读过 `ancienttrees.lua`（700 行）、`ancienttree_defs.lua`（350 行）、`waxed_plants.lua` 的远古树段与 `waxed_plant_common.lua` 的四个工厂，并核对这些文件：growable／pickable／workable／lootdropper／waxable／wax／sheltered／deployable／map、turfs、componentactions、componentutil（幸运公式）、actions（工作量计算）、standardcomponents、books、beeswax_spray、treegrowthsolution、simutil、util、tuning、constants、entityscript 与 `chinese_s.po` 的对应行。
- 名称核验：`STRINGS.NAMES.ANCIENTTREE_GEM`＝萌芽石、`..._GEM_SAPLING`＝年轻萌芽石、`..._GEM_SAPLING_ITEM`＝萌芽石苗、`..._NIGHTVISION`＝阴郁之棘、`..._NIGHTVISION_SAPLING`＝年轻阴郁之棘、`..._NIGHTVISION_SAPLING_ITEM`＝阴郁之棘苗；蜡封版与放置器无独立译名。
- 未覆盖项：未查 anim 包内符号与 `_stump` 小地图图是否齐全；未核对各族 `GROW_CONSTRAINT` 在真实房间里的可落点；世界生成不放置成树这一点按全目录 `ancienttree` 检索得出，未逐房间复核。
- Lua 示例：按 `modmain.lua` 边界单独解析通过（`parser_probe.exe --syntax-only`，520 B）；接入面按源码核对（post-init 在 `SpawnPrefab` 后执行、`GetWorkAction()` 在成树构造时确为 `MINE`、`SetWorkLeft` 只做「至少 1」的下限夹取、变桩会重建 workable 并设 3 点）；未在游戏内实际敲击计数。
- 游戏运行：未运行；蜡封淡出时长、昼夜切换的观感、`Pause`／`Resume` 的实际停表精度、幸运对掉落条目的实际提升均为源码推导。

## 相关链接

- [[reference/prefabs/ancient-fruit]]、[[reference/prefabs/ancient-tree-seed]]
- [[reference/components/growable]]、[[reference/components/pickable]]、[[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/waxable]]、[[reference/components/sheltered]]
- [[reference/prefabs/evergreen-trees]]、[[reference/prefabs/deciduous-trees]]、[[reference/prefabs/tree-seeds]]、[[reference/prefabs/special-tree-planting]]

返回 [[index/reference/prefabs/special-planting-remedies-index|特殊种植、药剂与角色制品（暂行索引）]]
