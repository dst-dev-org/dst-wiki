---
title: "蜘蛛腺与治疗黏团（spidergland／spider_healer_item）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "蜘蛛阵营两件治疗物品：蜘蛛腺是通用 8 点治疗品与 6 条配方的材料（另蜘蛛帽拆解返还），也可直接对蜘蛛用药；治疗黏团是韦伯专属配方（spiderwhisperer 制作门禁），healer 组件治疗量置 0，实际回血全在回调——带 spiderwhisperer 标签的主目标 +8（原版即韦伯），以物品位置为圆心半径 5 内通过排除标签的合格蜘蛛各 +80（群疗不受主目标是否蜘蛛限制——主目标本身是范围内合格蜘蛛时同样吃到 +80）。两件均无新鲜度、默认堆叠 20。"
aliases: ["spidergland", "spider_healer_item", "蜘蛛腺", "治疗黏团", "Spider Gland", "Healing Glop", "蜘蛛腺体"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spidergland.lua", "prefabs/spider_healer_item.lua", "components/healer.lua", "components/inventoryitem.lua", "components/eater.lua", "components/lootdropper.lua", "components/stackable.lua", "components/health.lua", "prefabs/spider.lua", "prefabs/spiderhole.lua", "prefabs/moonspiderden.lua", "prefabs/webber.lua", "prefabs/skilltree_walter.lua", "entityscript.lua", "componentutil.lua", "prefabs/corpses.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "map/layouts.lua", "map/static_layouts/cave_base_1.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛腺与治疗黏团（spidergland／spider_healer_item）

## 快速判断

- 职责与适用：两件可拾取治疗物品（inventoryitem）。蜘蛛腺挂标准 `healer`（8 点）；治疗黏团挂 `healer` 但治疗量置 0，回血全部由 `SetOnHealFn` 回调手动执行：带 `spiderwhisperer` 标签的主目标 +8（原版即韦伯）、半径 5 内通过排除标签的合格蜘蛛各 +80（无论主目标是谁；主目标是范围内合格蜘蛛时同样吃到群疗 +80）。[蜘蛛腺组件](../../../raw/current/scripts/prefabs/spidergland.lua#L41-L42)、[黏团接线](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L71-L73)、[OnHealFn](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L25-L45)
- 优先使用：查"蜘蛛治疗／给蜘蛛回血／蜘蛛腺"到本页；healer 组件的通用结算与门禁读 [[reference/components/healer]]；表现层（三枚治疗 FX 与治疗声）归 [[reference/prefabs/spider_heal_fx]]。
- 重要副作用：蜘蛛腺同时是 6 条配方的材料（见「获得」）；两件都可燃、可传火、可浮水；作祟只弹飞；**无新鲜度**（见「燃烧与作祟」）。
- 修改边界：本页只写物品与治疗结算侧；护士蜘蛛（spider_healer）的 SG 群疗在 [[reference/prefabs/spider_heal_fx]]；蜘蛛本体的行为页 Wiki 待建。治疗音由 `OnHealFn` 播放、FX 三名生成也在此回调（[L26-L37](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L26-L37)），本页只记触点不展开表现细节。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `spidergland` | `fn` 单工厂：网络段（`MakeInventoryPhysics`；bank/build 均 `spider_gland`、播 `idle`；加 `cattoy` 标签；`MakeInventoryFloatable`）→ `SetPristine` → 客户端返回 → master 段（`MakeSmallBurnable(TINY_BURNTIME)`＋`MakeSmallPropagator`＋`MakeHauntableLaunchAndIgnite`；`inspectable`／`inventoryitem`／`stackable`／`tradable`／`healer`） | 无变体。整段没有 `edible`，**不可食用**。[构造全文](../../../raw/current/scripts/prefabs/spidergland.lua#L6-L45) |
| `spider_healer_item` | `fn` 单工厂：网络段（`MakeInventoryPhysics`；bank/build 均 `spider_healer_item`、播 `idle`；`MakeInventoryFloatable("small", 0.15, 0.9)`）→ `SetPristine` → 客户端返回 → master 段（`inventoryitem`／`inspectable`／`stackable`／`healer`（0＋OnHealFn）；`MakeSmallBurnable(SMALL_BURNTIME)`＋`MakeSmallPropagator`＋`MakeHauntableLaunch`） | 无变体。prefabs 依赖声明 `spider_heal_fx`、`spider_heal_target_fx`（`spider_heal_ground_fx` 由回调直接 SpawnPrefab，不在依赖表里）。[依赖 L6-L10](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L6-L10)、[构造 L47-L80](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L47-L80) |

- 名称键：`STRINGS.NAMES.SPIDERGLAND`＝蜘蛛腺、`STRINGS.NAMES.SPIDER_HEALER_ITEM`＝治疗黏团。[po L352645-L352647](../../../raw/current/scripts/languages/chinese_s.po#L352645-L352647)、[po L352675-L352677](../../../raw/current/scripts/languages/chinese_s.po#L352675-L352677)
- 两件都是默认 `stackable`（上限 `STACK_SIZE_MEDITEM`＝20，[stackable.lua L28](../../../raw/current/scripts/components/stackable.lua#L28)、[tuning L82](../../../raw/current/scripts/tuning.lua#L82)）；蜘蛛腺另有 `tradable`（参与交易类机制）与 `cattoy`（浣熊猫玩具检索标签，[spidergland L19](../../../raw/current/scripts/prefabs/spidergland.lua#L19)）。

## 治疗：healer 组件的接入与例外

通用结算复用 [[reference/components/healer]] 的结论：HEAL 动作候选要求目标有 health replica 且 `replica.health:CanHeal()`（或物品带 `healerbuffs`）；候选分两条入口——场景（USEITEM）候选查骑乘门禁（施用者未骑乘时骑乘目标无候选、施用者骑乘时仅当目标是其携带物品才有候选，[componentactions L1355-L1371](../../../raw/current/scripts/componentactions.lua#L1355-L1371)），自用（背包内物品对自己施用）候选只查 `CanHeal()`／healerbuffs、**不查骑乘**（[componentactions L2746-L2750](../../../raw/current/scripts/componentactions.lua#L2746-L2750)）；`HEAL.fn` 排除死亡与幽灵后按组件存在性调 `healer:Heal`（同物品带 maxhealer 时走 `elseif` 分流，不是 healer 失败后再试；本两件只有 healer）（[actions L3218-L3227](../../../raw/current/scripts/actions.lua#L3218-L3227)）；`Heal` 按顺序执行 canhealfn → 基础量×执行者 efficientuser 乘数 → `health.canheal` 才 DoDelta → onhealfn → 消耗一份（[healer.lua L21-L53](../../../raw/current/scripts/components/healer.lua#L21-L53)）。满血或未实际回血也照常回调并消耗。

- **蜘蛛腺＝标准接入**：`SetHealthAmount(TUNING.HEALING_MEDSMALL)`＝8 点（[spidergland L41-L42](../../../raw/current/scripts/prefabs/spidergland.lua#L41-L42)、[tuning L2033](../../../raw/current/scripts/tuning.lua#L2033)）。无 canhealfn／onhealfn，可对通过普通 HEAL 候选与执行门禁的目标使用（含蜘蛛与玩家；`cannotheal` 目标如 Wanda 连候选都没有）。沃尔特激活急救技能后 efficientuser 的 HEAL 倍率 1.5 使基础量变 12（[skilltree_walter L410-L413](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L410-L413)、[tuning L7387](../../../raw/current/scripts/tuning.lua#L7387)、[healer.lua L36](../../../raw/current/scripts/components/healer.lua#L36)），仍受目标 health 结算封顶。
- **治疗黏团＝例外接入**：`SetHealthAmount(0)`＋`SetOnHealFn(OnHealFn)`（[L72-L73](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L72-L73)）。组件自身 delta 为 0（0×乘数仍 0），实际回血全部在回调里：
  - 目标带 `spiderwhisperer` 标签 → 手动 `health:DoDelta(HEALING_MEDSMALL)`＝+8 并落 target 光（[L31-L34](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L31-L34)）。该标签是韦伯基础标签（[webber.lua L37-L38](../../../raw/current/scripts/prefabs/webber.lua#L37-L38)），非技能门禁。手动分支直连 DoDelta：**不乘 efficientuser（沃尔特技能不放大黏团）、不查 `health.canheal`**。
  - 无论目标是谁，都以**物品自身位置**为圆心（在背包中时＝持有者位置：入包即 `owner:AddChild`＋本地坐标归零，[inventoryitem.lua L348-L354](../../../raw/current/scripts/components/inventoryitem.lua#L348-L354)）找半径 `SPIDER_HEALING_ITEM_RADIUS`＝5 内 `spider` 标签实体（排除 FX／NOCLICK／DECOR／INLIMBO／creaturecorpse，[L12-L13](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L12-L13)），每只手动 `DoDelta(SPIDER_HEALING_ITEM_AMOUNT)`＝+80（[L38-L44](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L38-L44)、[tuning L6284-L6285](../../../raw/current/scripts/tuning.lua#L6284-L6285)）。蜘蛛 `health.canheal` 默认为真（[health.lua L96](../../../raw/current/scripts/components/health.lua#L96)），此处同样无门禁。
  - 治疗对象语义：源码注释（[L30](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L30)）说"手动治疗韦伯、因为只有韦伯应该被它治疗"——按代码事实，注释只描述**标签分支的选择键**（spiderwhisperer＝韦伯），不是使用限制：任何角色都可持黏团对通过普通 HEAL 候选与执行门禁的目标使用，半径 5 的蜘蛛群疗对谁都生效。
- 对"无 `spiderwhisperer` 标签"的目标使用黏团：主目标没有专属 +8，但回调照常生成两种 FX 并对半径 5 内通过排除标签的合格蜘蛛逐个 +80＋target 光——**主目标本身是范围内合格蜘蛛（如普通蜘蛛）时同样吃到群疗 +80**；音效依主目标有无 SoundEmitter 播放；仍消耗一份。[L25-L45](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L25-L45)

## 获得

### 蜘蛛腺来源

- **蜘蛛掉落**：8 种蜘蛛（spider／spider_warrior／spider_hider／spider_spitter／spider_dropper／spider_moon／spider_healer／spider_water，[spider.lua L1185-L1192](../../../raw/current/scripts/prefabs/spider.lua#L1185-L1192)）共用一套随机掉落池：monstermeat 权重 1／silk 0.5／spidergland 0.5，`numrandomloot = 1` → 每次 25% 出 1 个蜘蛛腺（[spider.lua L647-L652](../../../raw/current/scripts/prefabs/spider.lua#L647-L652)）。死亡瞬间掷定并存入 `deathloothandler`，随尸体保存、尸骸被销毁时掉出（[entityscript L2189-L2200](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[componentutil L1579](../../../raw/current/scripts/componentutil.lua#L1579)、[corpses.lua L489](../../../raw/current/scripts/prefabs/corpses.lua#L489)）。
- **作祟替换表**：蜘蛛身上注册了作祟专属随机表 `AddRandomHauntedLoot("spidergland", 1)`——作祟状态下 `GenerateLoot` 的随机表被整体替换为仅蜘蛛腺（权重 1，即必出），同样在死亡掷 Loot 时按 `hauntable.haunted` 生效（[spider.lua L651](../../../raw/current/scripts/prefabs/spider.lua#L651)、[lootdropper L57-L65](../../../raw/current/scripts/components/lootdropper.lua#L57-L65)、[L87-L88](../../../raw/current/scripts/components/lootdropper.lua#L87-L88)；蜘蛛可被作祟：[spider.lua L724](../../../raw/current/scripts/prefabs/spider.lua#L724)）。
- **巢穴摧毁**：蜘蛛洞 `spider_hole` 与月岩蜘蛛巢 `moon_spider_hole` 的共享掉落表各含 `spidergland 0.25`（摧毁时 25% 概率 1 个）（[spiderhole.lua L31-L36](../../../raw/current/scripts/prefabs/spiderhole.lua#L31-L36)、[moonspiderden.lua L28-L34](../../../raw/current/scripts/prefabs/moonspiderden.lua#L28-L34)）。
- **布景例外（不可达）**：洞穴基座布景 `CaveBase` 注册 `map/static_layouts/cave_base_1`（[layouts.lua L724](../../../raw/current/scripts/map/layouts.lua#L724)），布景内锚定 3 个蜘蛛腺（[cave_base_1.lua L130](../../../raw/current/scripts/map/static_layouts/cave_base_1.lua#L130)、[L152](../../../raw/current/scripts/map/static_layouts/cave_base_1.lua#L152)、[L163](../../../raw/current/scripts/map/static_layouts/cave_base_1.lua#L163)）；`CaveBase` 在 scripts 全树仅此一条注册引用，无任务／房间／等级引用，常规世界生成不可达，不计入获取途径。

### 配方消费（蜘蛛腺）

| 配方 | 材料（蜘蛛腺份数） | 门禁 | 证据 |
|---|---|---|---|
| `ghostlyelixir_slowregen`（缓愈灵液） | 1 | `builder_tag="elixirbrewer"` | [recipes L151](../../../raw/current/scripts/recipes.lua#L151) |
| `spidereggsack`（蜘蛛卵囊袋） | 4 | `builder_tag="spiderwhisperer"` | [recipes L324](../../../raw/current/scripts/recipes.lua#L324) |
| `healingsalve`（治疗药膏） | 1 | `TECH.SCIENCE_ONE` | [recipes L414](../../../raw/current/scripts/recipes.lua#L414) |
| `reviver`（复苏仪） | 1 | `TECH.NONE`＋生命上限材料 40 | [recipes L420](../../../raw/current/scripts/recipes.lua#L420) |
| `wx78module_maxhealth`／`wx78module_maxhealth2` | 1／2 | `TECH.ROBOTMODULECRAFT_ONE`＋`upgrademoduleowner` | [recipes L753-L754](../../../raw/current/scripts/recipes.lua#L753-L754) |

- 计数口径：正向 `Recipe2` 消费共 **6 条**（WX-78 两条在上表合并为一行，共 5 个表格行），不要把行数当成配方数。
- 拆解返还另列：蜘蛛帽 `DeconstructRecipe("spiderhat", ...)` 返还蜘蛛腺 2，属拆解产物、计入获取不计入上述正向消费（[recipes L1686](../../../raw/current/scripts/recipes.lua#L1686)）。

### 治疗黏团配方

- `spider_healer_item`＝蜂蜜 2＋灰 2＋蛛丝 2，`TECH.NONE`，`builder_tag="spiderwhisperer"`（[recipes L328](../../../raw/current/scripts/recipes.lua#L328)）；灰烬侧的材料链见 [[reference/prefabs/ashes-and-charcoal]]。全库无其他生成点（仅配方产物）。

## 燃烧与作祟（无新鲜度）

- **无新鲜度**：`spidergland.lua`、`spider_healer_item.lua` 全文均无 `perishable` 挂载（逐文件复核），两件不腐坏。
- 燃烧：蜘蛛腺 `MakeSmallBurnable(TINY_BURNTIME)`＝`seg_time×0.1`＝3 秒；黏团 `SMALL_BURNTIME`＝`seg_time×0.25`＝7.5 秒（[spidergland L29](../../../raw/current/scripts/prefabs/spidergland.lua#L29)、[spider_healer_item L75](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L75)、[tuning L1690-L1691](../../../raw/current/scripts/tuning.lua#L1690-L1691)）；两件都有 `MakeSmallPropagator` 可传火。
- 作祟：治疗黏团 `MakeHauntableLaunch` 只弹飞（[L78](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L78)、[helper L1064-L1096](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)）；蜘蛛腺 `MakeHauntableLaunchAndIgnite` 共用同一抛飞回调，返回 true，不点燃（[spidergland L31](../../../raw/current/scripts/prefabs/spidergland.lua#L31)、[helper L1064-L1131](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)）。

## 常见陷阱与限制

- **误区：治疗黏团只有韦伯能用**：使用门禁只有通用 HEAL 条件（持有者／目标可治疗）；韦伯分支只是回调里对 `spiderwhisperer` 标签的额外 +8，任何角色的黏团使用都会触发半径 5 的蜘蛛群疗。[L25-L45](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L25-L45)
- **边界：黏团的 0 治疗量不是"无治疗"**：healer 组件自身 DoDelta(0)，但回调手动 +8／+80 照常结算；对无 `spiderwhisperer` 标签的目标使用，主目标没有专属 +8、照常消耗，**但半径 5 内的蜘蛛群疗照常执行——主目标本身是范围内合格蜘蛛时也吃到 +80**（群疗不依赖主目标是否蜘蛛）。[healer.lua L36-L44](../../../raw/current/scripts/components/healer.lua#L36-L44)、[OnHealFn L36-L44](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L36-L44)
- **边界：沃尔特急救 ×1.5 只放大蜘蛛腺**：倍率乘在 healer 基础量上；黏团的回血是回调直连 DoDelta，不经过该乘数。[healer.lua L36](../../../raw/current/scripts/components/healer.lua#L36)、[OnHealFn L32/L42](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L31-L34)
- **边界：蜘蛛腺不可食用**：无 `edible` 组件，蜘蛛侧同样不能吃——FEED 候选与 `eater:CanEat` 都要求食材有 `edible` 组件（[eater.lua L288-L302](../../../raw/current/scripts/components/eater.lua#L288-L302)），蜘蛛腺没有；蜘蛛可喂的是怪物肉、变身涂鸦等带 `edible` 的物品。[构造 L35-L42](../../../raw/current/scripts/prefabs/spidergland.lua#L35-L42)
- **边界：作祟不会点燃**：`MakeHauntableLaunchAndIgnite` 注册的是 `OnHauntLaunch`，别按 helper 名推断。[helper L1064-L1131](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)
- **边界：群疗半径以持有者为圆心**：黏团在背包中时物品坐标即持有者坐标；原版两条 HEAL 候选都要求黏团在背包（[componentactions L1355](../../../raw/current/scripts/componentactions.lua#L1355)、[L2746](../../../raw/current/scripts/componentactions.lua#L2746)），手持用药时半径扫描即以持有者为圆心；仅当模组绕过动作直调组件时，才可能以地面坐标为中心。[inventoryitem.lua L348-L354](../../../raw/current/scripts/components/inventoryitem.lua#L348-L354)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`healer` | 蜘蛛腺标准 8 点；黏团 0＋OnHealFn 例外接入 | 服务端结算；动作候选两端生成 | [[reference/components/healer]]；[spidergland L41-L42](../../../raw/current/scripts/prefabs/spidergland.lua#L41-L42)、[黏团 L71-L73](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L71-L73) |
| 组件：`stackable`／`inventoryitem` | 默认堆叠 20；黏团回调用时消耗一份（堆叠取一） | 服务端 | [[reference/components/stackable]]；[healer.lua L46-L50](../../../raw/current/scripts/components/healer.lua#L46-L50) |
| 标签：`spiderwhisperer` | 黏团手动 +8 的选择键 | 韦伯基础标签，非技能门禁 | [webber.lua L37-L38](../../../raw/current/scripts/prefabs/webber.lua#L37-L38) |
| 调参：`SPIDER_HEALING_ITEM_AMOUNT`／`_RADIUS` | 黏团群疗量 80／半径 5 | 服务端 | [tuning L6284-L6285](../../../raw/current/scripts/tuning.lua#L6284-L6285) |
| 关联 Prefab：`spider` 等 8 种蜘蛛 | 蜘蛛腺的主要掉落源；也是黏团群疗对象（`spider` 标签） | 服务端掉落；群疗含通过排除标签（非 FX／NOCLICK／DECOR／INLIMBO／creaturecorpse）的 spider 标签实体 | [掉落池 L647-L652](../../../raw/current/scripts/prefabs/spider.lua#L647-L652)、[过滤标签 L12-L13](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L12-L13) |
| 关联 Prefab：`spider_heal_fx` 三名 | 黏团回调生成的表现（地面圈＋本体＋target 光） | 服务端生成；表现生命周期由 FX 注册定义，见 FX 页 | [[reference/prefabs/spider_heal_fx]]；[L33/L36-L37/L43](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L36-L37) |
| 数据：`recipes.lua` | 蜘蛛腺 6 条正向配方消费（WX-78 两条合一行）＋蜘蛛帽拆解返还＋黏团配方 | 制作端 | [L151/L324/L414/L420/L753-L754/L1674/L328](../../../raw/current/scripts/recipes.lua#L414) |
| 资源：`anim/spider_gland.zip`／`anim/spider_healer_item.zip` | 各自 bank/build 同名，`idle` | assets 声明 | [spidergland L1-L4/L15-L17](../../../raw/current/scripts/prefabs/spidergland.lua#L1-L4)、[黏团 L1-L4/L55-L57](../../../raw/current/scripts/prefabs/spider_healer_item.lua#L55-L57) |

## 常见接入：模组给蜘蛛治疗物品改量

- 前提与选择：改动蜘蛛腺的治疗点数用 `AddPrefabPostInit`，复用原版工厂与动作链，无需自建 healer。
- 生效与撤销：每次实例初始化生效，停用模组后回原值；不影响黏团（它走回调）。

```lua
AddPrefabPostInit("spidergland", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    inst.components.healer:SetHealthAmount(20)
end)
```

- 调整与验证：20 为基础 HP，仍乘执行者 efficientuser 倍率并受目标 health 结算封顶；黏团别用 `SetHealthAmount` 改量——组件量 0 时回调 +8／+80 照常执行，改成正数会在回调之外**叠加**一份基础回血（`Heal` 先按组件量 DoDelta 再调回调，[healer.lua L36-L44](../../../raw/current/scripts/components/healer.lua#L36-L44)）；要调黏团实际回血应覆盖 `OnHealFn`（注意自行承担主目标 +8 与蜘蛛群疗两段结算）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。蜘蛛腺和治疗黏团使用同一个抛飞回调，返回真且不点火。仅静态核对，未实机测试。
- 源码审阅：2026-11-10，steam-buildid:26474873（与 `raw/current/BUILD.txt` 一致）。覆盖两份 prefab 全文、`components/healer.lua` 全文、HEAL 动作定义与候选、`OnHealFn` 半径扫描与标签过滤、蜘蛛 8 注册掉落池与作祟替换表、两个巢穴掉落表、6＋1 条正向配方行（WX-78 两条）与蜘蛛帽拆解返还行、沃尔特 efficientuser 倍率、韦伯标签、`inventoryitem` 入包定位、`deathloothandler` 存取与尸骸掉落、燃烧／传火／作祟 helper、`chinese_s.po` 两名。
- 逐文件复核：`spidergland.lua`／`spider_healer_item.lua` 无 `perishable` 挂载；蜘蛛腺无 `edible`。
- 游戏运行：未运行；治疗数值与半径均为源码审阅值。
- 外部复检修订（2026-11-14，R02/R03/R06/R15）：黏团群疗改写为不受主目标是否蜘蛛限制（无标签主目标 0 回血但附近蜘蛛照常 +80），摘要／快速判断／正文／陷阱四处同步；共享 HEAL 门禁补 health replica、骑乘目标挡候选与 healer→maxhealer 组件分流；正向配方计数统一 6 条（5 个表格行）并另列蜘蛛帽拆解返还；`SetHealthAmount` 正数叠加表述修正；FX 表现持续时间表述删除、留给 FX 页。
- 二轮定向复验修订（2026-11-14，R03/R06）：群疗对象限为通过排除标签的合格蜘蛛，并补「主目标本身是范围内合格蜘蛛时也吃到群疗 +80」（非蜘蛛主目标与蜘蛛主目标两场景）；「任何带 health／任何健康目标」改为「通过普通 HEAL 候选与执行门禁的目标」（补 `cannotheal` 反例）；骑乘门禁限定场景路径、自用候选不查骑乘。
- 机械校验（页面、导航、严格链接、索引一致性）：2026-11-14 外部复检修订，随报告回执执行（见修订回执）。

相关：[[reference/components/healer]]、[[reference/prefabs/spider_heal_fx]]、[[reference/prefabs/silk]]、[[reference/prefabs/ashes-and-charcoal]]。

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
