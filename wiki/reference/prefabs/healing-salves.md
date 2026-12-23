---
title: "治疗药膏与绷带（healingsalve、bandage 族）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "治疗药膏、黏糊糊的药膏、避火膏、蜂蜜药膏与扑腾绷带五个治疗物品注册及其两个 buff：healer 链使用入口（候选／执行／回调三层门禁）、healerbuffs 标签语义（对 cannotheal 目标出动作但跳过回血，能否真挂 buff 另受 debuff 门禁）、治疗量与执行者倍率、配方与获取（含显眼箱子间接生成）、buff 挂接与存档恢复。"
aliases: ["healingsalve", "healingsalve_acid", "healingsalve_fumarole", "healingsalve_acidbuff", "healingsalve_fumarolebuff", "bandage", "bandage_butterflywings", "治疗药膏", "黏糊糊的药膏", "避火膏", "蜂蜜药膏", "扑腾绷带", "治疗药膏与绷带", "药膏回血"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/healingsalve.lua", "prefabs/bandage.lua", "prefabs/bandage_butterflywings.lua", "prefablist.lua", "components/healer.lua", "components/debuff.lua", "components/debuffable.lua", "components/health.lua", "components/health_replica.lua", "components/acidlevel.lua", "components/temperature.lua", "components/stackable.lua", "components/inventory.lua", "entityscript.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "containers.lua", "recipes.lua", "recipes_filter.lua", "prefabs/wanda.lua", "prefabs/skilltree_walter.lua", "prefabs/treasurechest.lua", "scenarios/chest_cavesupplies.lua", "scenarios/chest_cave.lua", "scenarios/chest_terrarium.lua", "scenarios/chest_terrarium_fire.lua", "scenarios/chest_terrarium_pigs.lua", "scenarios/chestfunctions.lua", "map/maptags.lua", "map/level.lua", "map/rooms/forest/terrain_forest.lua", "map/customize.lua", "map/static_layouts/chessy_3.lua", "map/static_layouts/cave_base_1.lua", "map/static_layouts/cave_test_start.lua", "map/static_layouts/cave_art_test_start.lua", "map/static_layouts/terrarium_forest_spiders.lua", "map/static_layouts/terrarium_forest_pigs.lua", "map/static_layouts/terrarium_forest_fire.lua", "map/layouts.lua", "map/levels/forest.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 治疗药膏与绷带（healingsalve、bandage 族）

## 快速判断

- 职责与适用：五个直接回血的**库存物品**注册——治疗药膏（healingsalve）、黏糊糊的药膏（healingsalve_acid）、避火膏（healingsalve_fumarole）出自 `healingsalve.lua` 的同一包装工厂，蜂蜜药膏（bandage）与扑腾绷带（bandage_butterflywings）各自独立文件；同文件还注册两个非联网 buff 实体（healingsalve_acidbuff、healingsalve_fumarolebuff），本页作关联注册说明。治疗动作的组件语义归 [[reference/components/healer]]，本页管**这些物品实际怎么接入**。
- 优先使用：查单件数值与配方看[注册与构造](#注册与构造)和[获得与消耗](#获得与消耗)；想复刻「用一次挂一个 buff」的药膏看 [healer 链共用规则](#healer-链共用规则族级主章节)（本批犁地草膏页及后续同链页从该节接入）。
- 重要副作用：healingsalve_acid／fumarole 带 `healerbuffs` 标签——对**不可常规治疗**的目标（如 Wanda、墙类）也会给出治疗动作，此时跳过回血、照跑挂 buff 回调并消耗物品，但回调执行不等于挂接成功（能否真挂上另受 `AddDebuff` 门禁，见[挂接小节](#buff-的挂接时长与存档)）；酸膏 buff 免的是宿主酸雨**生命伤害**，库存腐蚀与装备分摊照旧发生；火膏 buff 给火焰伤害 ×0 与夏季隔热（后者要求目标有 temperature 组件）。[healer.lua:38-50](../../../raw/current/scripts/components/healer.lua#L38-L50)、[acidlevel.lua:87-90](../../../raw/current/scripts/components/acidlevel.lua#L87-L90)、[healingsalve.lua:233-240](../../../raw/current/scripts/prefabs/healingsalve.lua#L233-L240)
- 修改边界：不展开 `healer`／`maxhealer` 组件接口语义与 health 结算（归组件页与 [[reference/components/health]]）；不展开酸雨机制本体（[[reference/components/acidlevel]]）；buff 存档只核验本 build 的挂接与恢复路径，未实测读档。

## 注册与构造

[healingsalve.lua 注册行](../../../raw/current/scripts/prefabs/healingsalve.lua#L268-L272)、[bandage](../../../raw/current/scripts/prefabs/bandage.lua#L42)、[bandage_butterflywings](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L89)；[prefablist 三个文件名登记](../../../raw/current/scripts/prefablist.lua#L95-L96)、[healingsalve](../../../raw/current/scripts/prefablist.lua#L549)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `healingsalve`（治疗药膏） | `MakeHealingSalve("healingsalve", nil, nil, nil, assets)`：bank/build `spider_gland_salve` → 主模拟挂 `inspectable`／`inventoryitem`／`stackable`(40)／`healer`(20) | 无标签、无 OnHealFn。[工厂](../../../raw/current/scripts/prefabs/healingsalve.lua#L21-L69)、[治疗量](../../../raw/current/scripts/prefabs/healingsalve.lua#L56-L57)、[工厂实参](../../../raw/current/scripts/prefabs/healingsalve.lua#L268) |
| `healingsalve_acid`（黏糊糊的药膏） | 同工厂＋`ACID_DATA`（bank/build `healingsalve_acid`）→ common `AddTag("healerbuffs")` → 主模拟 `SetOnHealFn(acid_OnHealFn)`：`AddDebuff("healingsalve_acidbuff","healingsalve_acidbuff")` | `prefabs` 数组声明 acidbuff（依赖声明，非生成）。[标签](../../../raw/current/scripts/prefabs/healingsalve.lua#L83-L85)、[OnHealFn](../../../raw/current/scripts/prefabs/healingsalve.lua#L79-L81)、[数据](../../../raw/current/scripts/prefabs/healingsalve.lua#L73-L77) |
| `healingsalve_fumarole`（避火膏） | 同工厂＋`FUMAROLE_DATA`（bank/build `healingsalve_fumarole`）→ common `AddTag("healerbuffs")` → 主模拟 `SetOnHealFn(fumarole_OnHealFn)`：挂 `healingsalve_fumarolebuff` | [标签](../../../raw/current/scripts/prefabs/healingsalve.lua#L103-L105)、[OnHealFn](../../../raw/current/scripts/prefabs/healingsalve.lua#L99-L101)、[工厂实参](../../../raw/current/scripts/prefabs/healingsalve.lua#L270) |
| `healingsalve_acidbuff` | `MakeHealingSalveBuff` 独立工厂：非联网、`Hide`、`CLASSIFIED`、`persists=false`、`debuff`(`keepondespawn=true`)；attach 时 `AddTag("acidrainimmune")` | 服务端实体，客户端生成即删。[工厂](../../../raw/current/scripts/prefabs/healingsalve.lua#L139-L204)、[实体](../../../raw/current/scripts/prefabs/healingsalve.lua#L171-L201)、[效果](../../../raw/current/scripts/prefabs/healingsalve.lua#L209-L211) |
| `healingsalve_fumarolebuff` | 同工厂；attach 时火焰伤害乘数置 0＋夏季隔热 +60（`INSULATION_SMALL`） | [效果](../../../raw/current/scripts/prefabs/healingsalve.lua#L233-L240) |
| `bandage`（蜂蜜药膏） | `fn`：bank/build `bandage` → 主模拟 `stackable`(40)／`inventoryitem`／`healer`(30, `HEALING_MEDLARGE`) | 无标签、无回调。[工厂](../../../raw/current/scripts/prefabs/bandage.lua#L6-L40) |
| `bandage_butterflywings`（扑腾绷带） | `fn`：bank/build `bandage_butterfly` → 模块级缓存翅量 → 主模拟 `healer`(8×翅量)＋`SetOnHealFn`（目标理智 +10，仅当**执行者**有 `walter_camp_firstaid`） | 治疗量随配方推导，见[常见陷阱](#常见陷阱与限制)。[治疗量](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L80-L82)、[OnHealFn](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L8-L18) |

- 两处共同点：五件都 `MakeInventoryFloatable` 并在服务端 `MakeHauntableLaunch`——本 build 该 helper 只注册「作祟时抛飞」回调，不含打碎或点燃分支。[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)
- 数值常量：`HEALING_MEDSMALL/MED/MEDLARGE`＝8/20/30，`SANITY_SMALL`＝10，`STACK_SIZE_SMALLITEM`＝40。[治疗档](../../../raw/current/scripts/tuning.lua#L2032-L2040)、[理智](../../../raw/current/scripts/tuning.lua#L2044)、[堆叠](../../../raw/current/scripts/tuning.lua#L83)
- 名称核验：五个注册名均有简中 `STRINGS.NAMES` 实显——蜂蜜药膏／扑腾绷带／治疗药膏／黏糊糊的药膏／避火膏；两个 buff 实体无 NAMES 条目（玩家不可见，仅到期台词）。[蜂蜜药膏](../../../raw/current/scripts/languages/chinese_s.po#L341770-L341772)、[扑腾绷带](../../../raw/current/scripts/languages/chinese_s.po#L341775-L341777)、[治疗药膏](../../../raw/current/scripts/languages/chinese_s.po#L346495-L346497)、[黏糊糊的药膏](../../../raw/current/scripts/languages/chinese_s.po#L346500-L346502)、[避火膏](../../../raw/current/scripts/languages/chinese_s.po#L346505-L346507)

## healer 链共用规则（族级主章节）

组件接口（`SetHealthAmount`／`SetCanHealFn`／`SetOnHealFn`／`Heal` 全签名与返回值）归 [[reference/components/healer#关键接口]]，本节只写**物品侧接入约定**。以下四条适用于所有挂 `healer` 的治疗物品（含本批 [[reference/prefabs/tillweedsalve]] 与后续 mosquitosack、spidergland、mosquitomermsalve、spider_healer_item 等同链页）：

1. **使用入口与三层门禁。** 治疗走 `ACTIONS.HEAL`（`mount_valid`，带 Brightshade 类补偿距离），三层条件相互独立、逐层把关。**候选层**（对场景目标用物品、对背包内物品右键自用两条路径）要求目标有 `health` replica 且 `CanHeal()`（即无 `cannotheal` 标签），healer 物品可凭 `healerbuffs` 标签放行（maxhealer 候选同构但无此例外）；`CanHeal` 只查标签，不检查是否缺血。**执行层**（`HEAL.fn`）要求目标有 `health` 组件且未死亡、非幽灵，并按**组件存在性**分派：挂 `healer` 走 `healer:Heal`，无 healer 才检查 `maxhealer`（`elseif`——同一物品同挂两组件时 healer 优先，不是 healer 失败后再试 maxhealer）。**回调层**：`onhealfn` 在组件 `Heal` 内执行，能否真挂上 buff 由回调内部的 `AddDebuff` 门禁另判（见第 3 条与[挂接小节](#buff-的挂接时长与存档)）。骑乘门禁属候选层、只作用于场景目标路径，healer／maxhealer 两处候选同构：施用者骑乘中只能对自己持有的库存物品目标出动作；施用者未骑乘时**目标骑乘中同样无动作**（两类组件都查目标骑乘）；背包右键自用不受骑乘限制——反例：步行玩家对一头骑在牛上的目标点选用药，场景路径不出 HEAL。[动作定义](../../../raw/current/scripts/actions.lua#L438)、[补偿距离](../../../raw/current/scripts/actions.lua#L246-L258)、[执行函数](../../../raw/current/scripts/actions.lua#L3218-L3227)、[场景候选](../../../raw/current/scripts/componentactions.lua#L1355-L1371)、[maxhealer 候选](../../../raw/current/scripts/componentactions.lua#L1501-L1517)、[背包候选](../../../raw/current/scripts/componentactions.lua#L2746-L2750)、[CanHeal 语义](../../../raw/current/scripts/components/health_replica.lua#L192-L202)。`cannotheal` 来源是 health 组件 `canheal` 字段经 netvar 同步成标签；Wanda 出厂即禁疗，墙类设 `canheal=false`。[同步](../../../raw/current/scripts/components/health.lua#L48-L49)、[Wanda](../../../raw/current/scripts/prefabs/wanda.lua#L234)、[墙例](../../../raw/current/scripts/prefabs/walls.lua#L345)
2. **治疗量与执行者倍率。** `SetHealthAmount` 的点数乘**执行者** `efficientuser` 的 `ACTIONS.HEAL` 倍率（无组件按 1）；当前 build 只有沃尔特技能 `walter_camp_firstaid` 设置该倍率 ×1.5（`fasthealer`）。倍率作用于每次用药，物品照常消耗一份。[乘法](../../../raw/current/scripts/components/healer.lua#L36)、[技能接线](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L409-L414)、[常量](../../../raw/current/scripts/tuning.lua#L7387)
3. **healerbuffs 型药膏（本族 acid/fumarole 的模式）。** 三件事配合：common 期（pristine 前）`AddTag("healerbuffs")`；主模拟 `SetOnHealFn` 里 `target:AddDebuff(...)`；文件尾部另注册非联网 buff 实体（`debuff` 组件三回调＋`keepondespawn`）。目标 `canheal=false` 时 `Heal` 跳过 `DoDelta` 但**照跑 onhealfn**——注意**回调执行不等于挂接成功**：`AddDebuff` 自己要求 `DebuffsEnabled()` 且目标未死非幽灵，不满足时静默返回 false，回调不读这个返回值，其后的物品消耗**照常执行**。反例：目标禁疗且禁用 debuff（`debuffable:IsEnabled()`＝false）时用酸膏——动作照出、不回血、无 buff、仍耗一份；对 Wanda／墙（debuff 正常）则是不回血但能挂上 buff，源码注释明言设计意图是「不按时间回血」。[标签位](../../../raw/current/scripts/prefabs/healingsalve.lua#L84)、[跳过回血仍跑回调与无条件消耗](../../../raw/current/scripts/components/healer.lua#L38-L50)、[挂接门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[注释](../../../raw/current/scripts/prefabs/healingsalve.lua#L208)
4. **本页例外接入点。** 同链页只需继承上面三条，在各自页写三处差异：治疗量数值、是否加 `healerbuffs`（加标签才有「对禁疗目标也出动作」）、`SetOnHealFn`／`SetCanHealFn` 里的门禁与副作用；持续回复（overtime）不走本节，参见 [[reference/prefabs/tillweedsalve]] 的 regen buff。

### buff 的挂接、时长与存档

- 挂接：`AddDebuff` 自动补 `debuffable` 组件，仅在 `DebuffsEnabled()`（组件不存在按允许，存在则看 `IsEnabled()`）且目标未死非幽灵时生成 buff 实体并 `AttachTo`；同名已有则走 `Extend`。这正是第 3 条「回调执行≠挂接成功」的门禁来源。[AddDebuff](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[注册](../../../raw/current/scripts/components/debuffable.lua#L72-L93)、[AttachTo](../../../raw/current/scripts/components/debuff.lua#L35-L41)
- 时长：两个 buff 的到期任务都用 `TUNING.HEALINGSALVE_ACIDBUFF_DURATION`（`total_day_time/2`＝240 秒），初始与 Extend 同一常量——工厂收下的 `data.duration`（fumarole 为 `HEALINGSALVE_FUMAROLEBUFF_DURATION`＝120 秒）赋给了局部变量 `duration` 但**从未被读取**，故 fumarolebuff 实际也是 240 秒。[任务](../../../raw/current/scripts/prefabs/healingsalve.lua#L165)、[未用局部变量](../../../raw/current/scripts/prefabs/healingsalve.lua#L140)、[常量](../../../raw/current/scripts/tuning.lua#L7789)、[未消费常量](../../../raw/current/scripts/tuning.lua#L9550)
- 效果：acidbuff 仅 `AddTag("acidrainimmune")`，detach 时移除并播 `ANNOUNCE_HEALINGSALVE_ACIDBUFF_DONE`；该标签在 `IsAcidSizzling` 与酸雨伤害结算处短路——但结算处查的是**宿主实体**的标签，只短路宿主生命伤害：同一 tick 的装备分摊与库存腐蚀在该检查之前已运行——穿戴中的防水装备（waterproofer 有效度 >0）仍被分摊：armor 扣甲、USAGE 燃料扣耐久，背包 perishable 照样腐烂，物品自身带该标签才免（逐物品检查）；装备槽内物品自带标签时（`EquipHasTag` 只查装备槽）当次 tick 的分摊与腐蚀才整体跳过。反例：酸 buff 挂在身上淋酸雨不扣血，但背包 perishable 照样掉新鲜度、穿在身上的防水装备照样被酸蚀。fumarolebuff 给 `health.externalfiredamagemultipliers` 置 0 乘数（火焰伤害 ×0，进 `GetFireDamageScale`）＋夏季隔热修正 +60——两段各自判组件存在：无 `temperature` 组件的目标只有火焰 ×0、没有隔热；detach 时撤回并播台词（需 `talker`）。[acid 效果](../../../raw/current/scripts/prefabs/healingsalve.lua#L209-L221)、[宿主短路](../../../raw/current/scripts/components/acidlevel.lua#L87-L90)、[装备分摊与库存腐蚀](../../../raw/current/scripts/components/acidlevel.lua#L159-L187)、[逐物品标签](../../../raw/current/scripts/components/acidlevel.lua#L40-L69)、[EquipHasTag](../../../raw/current/scripts/components/inventory.lua#L384-L390)、[fumarole 效果](../../../raw/current/scripts/prefabs/healingsalve.lua#L233-L240)、[火伤乘数](../../../raw/current/scripts/components/health.lua#L191-L192)、[隔热](../../../raw/current/scripts/components/temperature.lua#L231-L234)、[常量](../../../raw/current/scripts/tuning.lua#L2270)
- 存档：buff 实体自身不入档（`persists=false`）；`debuffable` 把每个 debuff 实体的 `GetSaveRecord` 嵌进宿主存档，读档经 `SpawnSaveRecord` 重生成并重新 attach；本族 buff 自定义 `OnSave`／`OnLoad` 只存到期任务剩余时间（恢复时取消满时长任务再按剩余重建）。[debuffable 存取](../../../raw/current/scripts/components/debuffable.lua#L126-L137)、[L139-L150](../../../raw/current/scripts/components/debuffable.lua#L139-L150)、[buff 存取](../../../raw/current/scripts/prefabs/healingsalve.lua#L119-L137)、[载入顺序 OnPreLoad→组件 OnLoad→实体 OnLoad](../../../raw/current/scripts/entityscript.lua#L1996-L2021)

## 获得与消耗

本族五配方均在 `recipes.lua`；五件物品全部登记在合成栏「恢复」（RESTORATION）过滤分类，避火膏另入「防暑」（SUMMER）。[配方过滤](../../../raw/current/scripts/recipes_filter.lua#L1160-L1177)、[SUMMER](../../../raw/current/scripts/recipes_filter.lua#L1535-L1549)

| 物品 | 配方（材料） | 科技 | 证据 |
|---|---|---|---|
| 治疗药膏 | 灰 2＋石 1＋蜘蛛腺体 1 | SCIENCE_ONE | [配方](../../../raw/current/scripts/recipes.lua#L414) |
| 黏糊糊的药膏 | 治疗药膏 1＋硝石 1＋大理石 1＋蛞蝓龟黏液 1 | SCIENCE_TWO | [配方](../../../raw/current/scripts/recipes.lua#L417)；源码注释逐字保留 `slurtleslime` 食材是为了「安抚 Snurtle/Slurtle 的副作用」（原文 passifying），机制归 slurtle 页，本页不展开。[NOTES](../../../raw/current/scripts/recipes.lua#L415-L416) |
| 蜂蜜药膏 | 纸 1＋蜂蜜 2 | SCIENCE_TWO | [配方](../../../raw/current/scripts/recipes.lua#L419) |
| 扑腾绷带 | 蝴蝶翅膀 3 | TECH.NONE＋`builder_skill="walter_camp_firstaid"` | [配方](../../../raw/current/scripts/recipes.lua#L249) |
| 避火膏 | 灰 2＋燧石 1＋火腺 1 | SCIENCE_TWO | [配方](../../../raw/current/scripts/recipes.lua#L1088) |

- 黏糊糊的药膏消耗治疗药膏本体——这是本族唯一的物品间消耗关系。全库检索七注册名无**字面** `SpawnPrefab("healingsalve…")`／`SpawnPrefab("bandage…")` 调用、无掉落表登记；治疗药膏另有一个间接生成点走场景条目变量装箱（见下例外一），检索范围见[验证记录](#验证记录)。
- 世界生成例外一（显眼箱子，已查常规路径与所引 forest 等级配置内治疗药膏唯一的世界生成来源，检索边界见[验证记录](#验证记录)）：森林房间 `BGForest` 带 `Terrarium_Spawner` 标签；世界设置「显眼箱子」（`terrariumchest`，是/否选项）不为 never 时，布景生成从三种布局（Spiders／Pigs／Fire）随机选一。蜘蛛型布景对象引用场景 `chest_terrarium`，猪人／火场两型的场景脚本复用其 `OnCreate`。装箱走 `chestfunctions.AddChestItems`：条目池先按箱容量处理（槽数不足才抽条目——本箱 3x3＝9 槽、条目表 9 项，抽取不触发），入选条目逐条掷自己的 chance；`healingsalve` 条目的 1/2 就是这一掷点，命中才生成 2–4 个（每件独立 SpawnPrefab），字面检索不可见。[房间标签](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L30)、[世界设置](../../../raw/current/scripts/map/customize.lua#L412)、[简中名显眼箱子](../../../raw/current/scripts/languages/chinese_s.po#L353170-L353172)、[三选一](../../../raw/current/scripts/map/maptags.lua#L98-L109)、[布局表](../../../raw/current/scripts/map/maptags.lua#L16-L21)、[蜘蛛型场景引用](../../../raw/current/scripts/map/static_layouts/terrarium_forest_spiders.lua#L87-L98)、[火场复用 OnCreate](../../../raw/current/scripts/scenarios/chest_terrarium_fire.lua#L18-L23)、[猪人复用 OnCreate](../../../raw/current/scripts/scenarios/chest_terrarium_pigs.lua#L29-L34)、[条目](../../../raw/current/scripts/scenarios/chest_terrarium.lua#L30-L33)、[条目表全量](../../../raw/current/scripts/scenarios/chest_terrarium.lua#L5-L49)、[抽样与掷概率](../../../raw/current/scripts/scenarios/chestfunctions.lua#L14-L47)、[槽位参数](../../../raw/current/scripts/containers.lua#L1209-L1233)、[槽数取 slotpos 数](../../../raw/current/scripts/containers.lua#L15)
- 世界生成例外二（蜂蜜药膏）：森林随机布景池中 `Chessy_3` 布局内含 1 个蜂蜜药膏（布局对象直接放置）。`numrandom_set_pieces=4` 是对整个随机布景列表（雕像、棋盘、Maxwell、战区在内共 19 项）的每局配额——整池独立抽 4 次、可重复抽中同一布景，且要求当局已选任务中有可承载布景的任务（剔除 `level_set_piece_blocker`），否则整段跳过；不是 Chessy 系列的「六选四」，Chessy_3 是否出现由全列表抽取与任务承载共同决定。[布局内 bandage](../../../raw/current/scripts/map/static_layouts/chessy_3.lua#L120)、[布景注册](../../../raw/current/scripts/map/layouts.lua#L854)、[随机布景列表与配额](../../../raw/current/scripts/map/levels/forest.lua#L13-L38)、[布景消费者](../../../raw/current/scripts/map/level.lua#L154-L184)
- 世界生成例外三（不可达布景，保留检索边界）：场景脚本 `chest_cavesupplies`（洞穴补给箱，内含治疗药膏 2–6 个）挂在 CaveBase／MushBase／SinkBase 静态布景上，但这三个布景名在本 build 的地图任务／房间／等级数据中未检索到引用——原版常规世界生成不可达，仅 mod 或场景复用时可出现。[场景内容](../../../raw/current/scripts/scenarios/chest_cavesupplies.lua#L49-L50)、[布景挂接](../../../raw/current/scripts/map/static_layouts/cave_base_1.lua#L125)、[布景注册](../../../raw/current/scripts/map/layouts.lua#L724-L726)
- 测试布景条目：`chest_cave` 场景含 `healingsalve` ×10、未设 `chance`；挂载布局键为 `CaveTestStart`（cave_test_start）与 `CaveArtTest`（cave_art_test_start）——开发用布景，不归入普通世界获取。[条目](../../../raw/current/scripts/scenarios/chest_cave.lua#L36-L38)、[引用一](../../../raw/current/scripts/map/static_layouts/cave_test_start.lua#L96)、[引用二](../../../raw/current/scripts/map/static_layouts/cave_art_test_start.lua#L144)、[注册一](../../../raw/current/scripts/map/layouts.lua#L398)、[注册二](../../../raw/current/scripts/map/layouts.lua#L729)
- 检索陷阱：`treasurechest.lua` 里的 `"healingsalve"` 出现在 `terrarium_scrapbook_adddeps`（图鉴展示依赖），**不是**掉落表。[上下文](../../../raw/current/scripts/prefabs/treasurechest.lua#L578-L592)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`healer` | 五件主体：治疗量、acid/fumarole 的 OnHealFn、绷带的理智回调 | 仅主模拟；语义归组件页 | [[reference/components/healer#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/healingsalve.lua#L56-L57) |
| 组件：`stackable` | 三处各设 `STACK_SIZE_SMALLITEM`=40；用药时拆一件消耗 | 主模拟 | [[reference/components/stackable#关键接口]]；[工厂](../../../raw/current/scripts/prefabs/healingsalve.lua#L53-L54) |
| 组件：`debuff`／`debuffable` | buff 三回调、`keepondespawn`、嵌套存档 | buff 仅服务端、非联网 | [[reference/components/debuff#关键接口]]、[[reference/components/debuffable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/healingsalve.lua#L189-L193) |
| 数据：`TUNING.HEALINGSALVE_*` | buff 时长常量（注意 fumarole 值未被消费） | 全局 | [黏糊糊的药膏](../../../raw/current/scripts/tuning.lua#L7789)、[避火（未用）](../../../raw/current/scripts/tuning.lua#L9550) |
| 关联 Prefab：`healingsalve_acidbuff`／`healingsalve_fumarolebuff` | 本页关联注册；`prefabs` 数组声明＋OnHealFn `AddDebuff` | acid/fumarole 用药即挂 | [声明](../../../raw/current/scripts/prefabs/healingsalve.lua#L9-L11)、[L17-L19](../../../raw/current/scripts/prefabs/healingsalve.lua#L17-L19) |
| 资源：`spider_gland_salve.zip`／`healingsalve_acid.zip`／`healingsalve_fumarole.zip`／`bandage.zip`／`bandage_butterfly.zip` | 五件动画 | 只核验声明 | [assets](../../../raw/current/scripts/prefabs/healingsalve.lua#L1-L15)、[bandage](../../../raw/current/scripts/prefabs/bandage.lua#L1-L4)、[蝴蝶](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L1-L4) |

- 配方材料侧页面（蜘蛛腺体、蝴蝶翅膀、火腺、灰、蛞蝓龟黏液、蜂刺、烂食物）只作材料引用，本体与获取不在本页范围；互链以 [[reference/prefabs/mitegland]]（火腺）为已落地示例，其余待对应批页落地后由主代理回补。

## 典型接入

### 复刻「用一次挂一个 buff」的药膏

- 前提与选择：新物品文件或 postinit 挂 `healer`；若希望对禁疗目标也生效，必须三件事齐备（见[共用规则第 3 条](#healer-链共用规则族级主章节)）——只加标签不写 OnHealFn 会变成「对 Wanda 白耗药」，只写 OnHealFn 不加标签则禁疗目标根本出不来动作。
- 生效与撤销：buff 实体独立注册（非 `prefabs` 数组生成）、`debuff` 组件接三回调、到期任务与存档剩余时间按本族写法；`keepondespawn=true` 与否决定宿主消失时 buff 是否随行（`RemoveOnDespawn` 只清未标记的）。
- 原版依据：[工厂](../../../raw/current/scripts/prefabs/healingsalve.lua#L21-L69)、[buff 工厂](../../../raw/current/scripts/prefabs/healingsalve.lua#L139-L204)、[注册行](../../../raw/current/scripts/prefabs/healingsalve.lua#L268-L272)；完整造物工程归 cookbook。

## 常见陷阱与限制

- **避火膏 buff 时长改常量不生效**：`TUNING.HEALINGSALVE_FUMAROLEBUFF_DURATION`（120 秒）在本 build 未被读取，实际时长走 `HEALINGSALVE_ACIDBUFF_DURATION`（240 秒）；调优须改后一个常量或重写工厂取值。[任务](../../../raw/current/scripts/prefabs/healingsalve.lua#L165)、[未用局部变量](../../../raw/current/scripts/prefabs/healingsalve.lua#L140)
- **扑腾绷带治疗量不是写死的**：首件实例生成时从 `AllRecipes.bandage_butterflywings` 累计纯蝴蝶翅膀食材数（非纯翅膀配方回退 `DEFAULT_COST=3`），当前 3 翅 → 8×3=24；模块级缓存后配方改动不影响已缓存值。[缓存](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L70-L72)、[推导](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L27-L43)
- **理智加成只看执行者**：OnHealFn 要求**使用药膏的人**已激活 `walter_camp_firstaid` 且目标有 `sanity` 组件；非沃尔特使用（postinit 放开配方或他人代用）只回血不给理智。[回调](../../../raw/current/scripts/prefabs/bandage_butterflywings.lua#L8-L18)
- **把 treasurechest 当获得来源**：该表的 `"healingsalve"` 是图鉴依赖数组元素，不是掉落。[上下文](../../../raw/current/scripts/prefabs/treasurechest.lua#L578-L592)
- **满血用药照样消耗**：`Heal` 不比较使用前后生命，动作候选也不检查缺血；这是组件级行为，本页沿用 [[reference/components/healer#常见陷阱与限制]] 的结论与门禁建议。
- **作祟只抛飞**：五件的 `MakeHauntableLaunch` 无打碎／点燃分支，不要按 helper 名推断会碎或着火。[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)

## 验证记录

- 源码审阅：2026-11-10，Steam buildid 26474873。核对 `healingsalve.lua` 全文件（双工厂、ACID/FUMAROLE 数据、buff 实体、表尾注册行）、`bandage.lua`／`bandage_butterflywings.lua` 全文件、`healer.lua` 全文件、`debuff.lua`／`debuffable.lua` 的 AttachTo 与存取段、`health.lua` canheal 字段与火伤乘数、`health_replica.lua` CanHeal、`actions.lua` HEAL 定义与执行函数、`componentactions.lua` healer／maxhealer 四处候选、`entityscript.lua` AddDebuff／IsAcidSizzling／载入顺序段、`acidlevel.lua` 酸雨伤害段、`temperature.lua` 隔热修正、`tuning.lua` 相关常量、`recipes.lua` 五配方及 NOTES、`recipes_filter.lua` 分类、`wanda.lua`／`walls.lua` 禁疗例、`skilltree_walter.lua` 倍率接线、`standardcomponents.lua` 作祟 helper、`treasurechest.lua` scrapbook 段、场景与地图四文件（chest_cavesupplies、cave_base_1、chessy_3、forest）、`prefablist.lua` 登记。
  2026-11-14 外部复检修订补审（同 build）：`componentactions.lua` healer／maxhealer 候选的骑乘分支与背包候选、`actions.lua` HEAL.fn 组件存在性分派、`entityscript.lua` AddDebuff 门禁与 `DebuffsEnabled`、`acidlevel.lua` DoAcidRainTick 全段（装备分摊→库存腐蚀→宿主短路的顺序）、`inventory.lua` EquipHasTag、`healingsalve.lua` fumarolebuff OnAttached 组件判空；场景与地图补审 `maptags.lua`（Terrarium_Spawners 与标签处理）、`map/rooms/forest/terrain_forest.lua`（BGForest 标签）、`map/customize.lua`（terrariumchest 选项）、`terrarium_forest_spiders/pigs/fire` 布局（场景引用）、`chest_terrarium.lua`／`chest_terrarium_fire.lua`／`chest_terrarium_pigs.lua`（OnCreate 复用）、`chestfunctions.lua`（AddChestItems 抽样与装箱）、`chest_cave.lua` 与 `cave_test_start.lua`（测试布景）、`map/levels/forest.lua`（随机布景池与配额）。
  2026-11-14 第二轮定向复验修订补审（同 build）：`containers.lua` treasurechest 槽位参数（3x3 slotpos，terrariumchest 共用）与 `widgetsetup` 槽数取 slotpos 数、`chest_terrarium.lua` 条目表全量（9 项）——9 槽对 9 项，`#loot > numloot` 不成立，显眼箱子不触发条目抽取、healingsalve 条目每箱参与掷点；`map/level.lua` ChooseSetPieces（整池独立抽 4 次、可重复，需有剔除 blocker 后非空的已选任务）；`cave_art_test_start.lua`（CaveArtTest 挂载引用）。
  生成点否定断言范围：对七注册名（五物品＋两 buff）做全 `scripts` 目录 `SpawnPrefab("healingsalve…`／`bandage…`／`lifeinjector`／`tillweedsalve` 模式与全名字符串检索（排除本族文件、语言、配方、图鉴、登记表后仅余 debugcommands、scenario 情景与 Chessy_3 布局）；**否定结论限于字面调用**——间接装箱链（显眼箱子 `chest_terrarium` 经 `AddChestItems` 的 `SpawnPrefab(itemToSpawn)`，见[获得与消耗](#获得与消耗)）与 `chest_cave` 测试布景条目按 2026-11-14 复检补查单独记载；动态拼名未检索。
  名称核验：五个物品名按 `languages/chinese_s.po` 的 `STRINGS.NAMES.*` msgctxt 实显核对（见[注册与构造](#注册与构造)）；buff 注册名无 po 条目，以到期台词汇总 `ANNOUNCE_HEALINGSALVE_*BUFF_DONE`（[po:6615](../../../raw/current/scripts/languages/chinese_s.po#L6615-L6622)）佐证其非物品属性。
  未覆盖：未审校全部角色禁疗位与皮肤；未实测读档、骑乘用药与作祟表现；CaveBase 三布景不可达结论基于布景名的字面检索。
- 游戏运行：未运行。治疗量、buff 时长与隔热值均由常量与工厂推导；240 秒 fumarole 时长结论依赖「`duration` 局部变量无其他读取点」的全文件检索（`healingsalve.lua` 内 `duration` 仅 L140 一处赋值）。
- 结构检查：2026-11-14 外部复检修订，机械校验随报告回执执行（见修订回执）；范围仍为 `validate_page.py` 与 `validate_source_links.py --strict`；27519578 引用迁移沿用（ALL）。

## 相关链接

- 组件语义：[[reference/components/healer]]、[[reference/components/maxhealer]]、[[reference/components/health]]、[[reference/components/debuff]]、[[reference/components/debuffable]]、[[reference/components/acidlevel]]、[[reference/components/temperature]]
- 同链物品页：[[reference/prefabs/tillweedsalve]]、[[reference/prefabs/lifeinjector]]
- 材料页（已落地）：[[reference/prefabs/mitegland]]

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|Prefab 索引]]。
