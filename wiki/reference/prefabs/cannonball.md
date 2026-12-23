---
title: "炮弹（cannonball_rock／cannonball_rock_item）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "船炮石弹的两个注册：物品态 cannonball_rock_item 堆叠 20、带 boatcannon_ammo 弹药标签，手持对空炮右键装弹即记下 projectileprefab（原版物品对已装弹船炮无递物候选，换弹递物需模组给弹药补 tradable）；世界态 cannonball_rock 是 NOCLICK 抛物线弹体，飞行直击 200、落地溅射 120 并炸船漏水/毁码头/炸飞杂物，配方由猴女王的稀有蓝图教授。"
aliases: ["cannonball_rock", "cannonball_rock_item", "炮弹", "Cannonball", "船炮弹药", "石弹"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cannonballs.lua", "prefabs/boat_cannon.lua", "components/boatcannon.lua", "components/combat.lua", "components/trader.lua", "actions.lua", "componentactions.lua", "stategraphs/SGmonkeyqueen.lua", "stategraphs/SGpowdermonkey.lua", "prefabs/crabking.lua", "prefabs/crabking_cannontower.lua", "stategraphs/SGcrabking_cannontower.lua", "components/lootdropper.lua", "prefabs/blueprint.lua", "easing.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 炮弹（cannonball_rock／cannonball_rock_item）

## 快速判断

- 职责与适用：船炮（boat_cannon）石弹的**世界态/物品态双注册**——`cannonball_rock_item` 是可堆叠物品（弹药），`cannonball_rock` 是发射后生成的 NOCLICK 弹体；命中结算（溅射、漏水、炸飞、码头）全在弹体侧。做"发射抛物线重弹"参照弹体工厂＋复杂投射组件；做"可装载弹药物品"参照物品工厂的 `projectileprefab` 指针＋弹药标签。[弹体工厂](../../../raw/current/scripts/prefabs/cannonballs.lua#L254-L268)、[物品工厂](../../../raw/current/scripts/prefabs/cannonballs.lua#L271-L305)
- 优先使用：查发射/装载/瞄准链走本页"消费端"再进[[reference/prefabs/boat-cannon#部署装填与发射|船炮]]；查命中表现走 [[reference/prefabs/cannonball_used]]；查溅射伤害规则读本页关键机制。
- 重要副作用：直击 200（1 秒缓冲防连击）、落地溅射 3 单位内 120（200×0.6）、命中船体 med 漏水＋船体 −100、落地对码头 200；溅射圈把杂物/鱼/海藻炸飞或炸死。[直击](../../../raw/current/scripts/prefabs/cannonballs.lua#L155-L158)、[溅射](../../../raw/current/scripts/prefabs/cannonballs.lua#L56-L56)
- 修改边界：弹体 `persists=false` 不入存档、不可回收；本页只写炮弹侧——船炮的瞄准 UI、操作与部署见 [[reference/prefabs/boat-cannon#部署装填与发射|船炮]]；FX `cannonball_used`、`crab_king_waterspout` 归表现页/源码，不在此展开。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cannonball_rock`（炮弹，Cannonball——弹体/世界态） | `common_fn("cannonball_rock","cannonball_rock","spin_loop","NOCLICK")` → 公共端物理（mass 1、只碰地面、`SetCollides(false)`，命中走 FindEntities）＋非专服延迟挂 `groundshadowhandler` → 主模拟 locomotor＋complexprojectile（水平速度 20、重力 −40、OnHit/OnUpdate）＋combat（default 200、`SetAreaDamage(3, 0.6)`） | `persists=false`、NOCLICK；无 inventoryitem。命中声按落海/落地分流。[弹体工厂](../../../raw/current/scripts/prefabs/cannonballs.lua#L254-L268)、[共用工厂](../../../raw/current/scripts/prefabs/cannonballs.lua#L179-L252)、[碰撞声明](../../../raw/current/scripts/prefabs/cannonballs.lua#L196-L197) |
| `cannonball_rock_item`（炮弹——物品态） | 独立工厂 `cannonball_item_fn`：公共端 inventory 物理＋idle 动画＋tag `boatcannon_ammo`＋`projectileprefab = "cannonball_rock"`＋scrapbook 伤害字段 → 主模拟 inspectable＋inventoryitem（`SetSinks(true)` 沉水）＋stackable(20, `STACK_SIZE_MEDITEM`) | 物品类别 `item`；无 hauntable、无 burnable、无配方外生成 AI。名称与弹体同 po 键族（两键同译"炮弹"）。[物品工厂](../../../raw/current/scripts/prefabs/cannonballs.lua#L271-L305)、[po](../../../raw/current/scripts/languages/chinese_s.po#L342840-L342847) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.CANNONBALL_ROCK`＝炮弹、`STRINGS.NAMES.CANNONBALL_ROCK_ITEM`＝炮弹（两注册同实显）；派发单原拟名「石弹」与实显不符，页面标题按实显（文件名维持 cannonball.md）。

## 关键机制

### 飞行段（OnUpdateProjectile，复杂投射组件每帧回调）

- 以弹体位置（y=0，即地面高度）半径 `CANNONBALL_RADIUS` 0.5 查实体，须带 `_combat`/`_health`/`blocker` 之一，排除 INLIMBO/notarget/noattack/invisible/playerghost；跳过 boatbumper 与发射者本体。[查询](../../../raw/current/scripts/prefabs/cannonballs.lua#L142-L149)
- 直击伤害 200 有 **1 秒缓冲**：目标 `lastwasattackedtime` 距今 ≤1 秒（`CANNONBALL_PASS_THROUGH_TIME_BUFFER`）则不再直击。[缓冲](../../../raw/current/scripts/prefabs/cannonballs.lua#L155-L159)
- 墙只在"不在发射者所在船"且带 health 时拦弹：可能发生的 200 直击（受 1 秒缓冲约束、可跳过）之后检查墙体存活——仍存活才结算一次范围溅射＋生成 `cannonball_used`＋移除弹体，直击已把墙打死则跳过溅射与移除（弹体继续飞）；因缓冲跳过直击时，存活墙同样拦弹。「墙且有 health」条件失败的非同船目标可进 workable 分支：`workable:Destroy` 不限非墙——只有 wall 标签、无 health 的可工作对象也走这里。非墙战斗目标与同船与否无关，都可进直击。[飞行分支](../../../raw/current/scripts/prefabs/cannonballs.lua#L142-L174)

### 命中段（OnHit）

1. 落点溅射：`combat:DoAreaAttack` 半径 3，面积伤害取 `SetAreaDamage(3, 0.6)`＝200×0.6=**120**；排除 INLIMBO/notarget/noattack/flight/invisible/playerghost。[溅射](../../../raw/current/scripts/prefabs/cannonballs.lua#L56-L56)、[面积参数](../../../raw/current/scripts/prefabs/cannonballs.lua#L248-L249)
2. 船体：落点平台是 `boat` 时推 `spawnnewboatleak`（med_leak，带声效，cause "cannonball"）并 `boat.health:DoDelta(−200/2)`。[漏水](../../../raw/current/scripts/prefabs/cannonballs.lua#L64-L69)
3. 溅射圈清理（半径 3，y=0）：海鱼（oceanfishable）仅在 `fish_def.loot` 存在时按 loot 表生成战利品弹飞并移除鱼本体（无 loot 表则留在原处）；bullkelp_plant 仅在可采（pickable 且 CanBePicked）时掉落可采产物（润湿、按采数成堆），无论可采与否都另生成 `bullkelp_root` 弹飞并移除植株；普通 `_inventoryitem` 走 `launch_away` 弹开（无 Physics 的实体静默跳过）；浪（waveactive）触发 `DoSplash`。[圈处理](../../../raw/current/scripts/prefabs/cannonballs.lua#L75-L124)、[弹飞参数](../../../raw/current/scripts/prefabs/cannonballs.lua#L27-L51)
4. 终点：落海生成 `crab_king_waterspout` 水柱（Wiki 待建，仅源码）；落地生成 `cannonball_used`（[[reference/prefabs/cannonball_used]]）并对码头 `DamageDockAtPoint` 200（[[reference/components/dockmanager]]）。弹体 Remove。[终点分流](../../../raw/current/scripts/prefabs/cannonballs.lua#L128-L139)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：complexprojectile | 抛物线弹道载体：`SetHorizontalSpeed(20)`、`SetGravity(-40)`、`Launch(目标点, 发射者)`；OnUpdate/OnHit 挂主模拟回调 | 主模拟；速度/重力键 `CANNONBALLS.ROCK` | [配置](../../../raw/current/scripts/prefabs/cannonballs.lua#L263-L266)、[键值](../../../raw/current/scripts/tuning.lua#L4320-L4325)、[[reference/components/complexprojectile]] |
| 组件：combat | 弹体自带战斗组件承载直击与溅射：default 200＋`SetAreaDamage(3, 0.6)`；`DoAreaAttack` 以弹体为攻击者 | 主模拟；伤害键 `CANNONBALL_DAMAGE`/`CANNONBALL_SPLASH_*` | [伤害](../../../raw/current/scripts/prefabs/cannonballs.lua#L247-L249)、[键值](../../../raw/current/scripts/tuning.lua#L6813-L6817)、[[reference/components/combat]] |
| 消费者：boat_cannon（[[reference/prefabs/boat-cannon#部署装填与发射|船炮]]） | 玩家路径只有**空炮装弹**：手持弹药右键 `BOAT_CANNON_LOAD_AMMO`（动作出列要求船炮未装弹；fn 校验 projectileprefab＋`boatcannon_ammo`，`LoadAmmo` 记弹体注册名并消耗 1 发；空手右键自动从背包找弹补装）——原版炮弹物品无 `tradable` 组件、船炮 trader 未开 `acceptnontradable`（无 `alltrader`），已装弹时无任何标准递物候选；**换弹种是模组扩展路径**：给弹药补 `tradable` 组件后持弹对已装弹船炮出 GIVE（tradable 组件动作命中 `trader` 标签），`abletoaccepttest` 校验 `boatcannon_ammo`＋IsAmmoLoaded、非空 projectileprefab 在收下回调才查，`ongivenitem` 覆盖注册名；粉猴（powdermonkey）SG 的 action 状态对空炮直接 `LoadAmmo("cannonball_rock")`——不消耗玩家物品的脚本装炮入口；开火 `Shoot` 时 `SpawnPrefab(loadedammo)` 生成弹体、记 `shooter` 引用、`Launch` 到目标点后清空弹舱 | 主模拟；船炮本体/操作/瞄准 UI 见 [[reference/prefabs/boat-cannon#部署装填与发射|船炮]] | [空炮动作出列](../../../raw/current/scripts/componentactions.lua#L1450-L1451)、[装弹动作 fn](../../../raw/current/scripts/actions.lua#L5048-L5071)、[tradable 出列](../../../raw/current/scripts/componentactions.lua#L1869-L1876)、[trader 默认值](../../../raw/current/scripts/components/trader.lua#L25-L44)、[船炮 trader 装配](../../../raw/current/scripts/prefabs/boat_cannon.lua#L325-L329)、[递物回调](../../../raw/current/scripts/prefabs/boat_cannon.lua#L125-L137)、[Shoot](../../../raw/current/scripts/components/boatcannon.lua#L83-L110)、[粉猴装炮](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L105-L115) |
| 生成方：[[reference/prefabs/crabking-combat-parts|帝王蟹加农炮塔]]（`crabking_cannontower`） | 普通破碎时掉落池含 `cannonball_rock_item`，基础概率 0.75，可受有效施害者运气修正 | 主模拟 | [共享池](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L29-L38)、[破碎掉落](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L285-L305)、[运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) |
| 关联 Prefab：crabking（蟹王本体） | `LaunchProjectile` 挂在蟹王上，但 `"cannonball_rock"` 只是**未传参时的兜底**、当前版本无实际调用——Boss 实战走 `LaunchCrabMob` 传蟹随从 prefab（`crabking_mob`／`crabking_mob_knight`），炮塔实际发射走 `mortarball`；兜底弹道速度＝15＋3×距离平方/参考距离平方（`easing.linear`，无 18 截断）、重力 −25、碰撞仅地面且 60 帧后恢复 | 主模拟；蟹王战机制归其页 | [LaunchCrabMob 调用](../../../raw/current/scripts/prefabs/crabking.lua#L966-L970)、[LaunchProjectile 兜底](../../../raw/current/scripts/prefabs/crabking.lua#L1531-L1558)、[easing.linear](../../../raw/current/scripts/easing.lua#L40-L42)、[炮塔 mortarball](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L85-L106) |
| 蓝图：`cannonball_rock_item_blueprint` | 配方 `TECH.LOST`（三系各 10 的"失落配方"标记，正常科技不可满足）→ 蓝图按"任一科技值>0 即可生成专属蓝图、≥10 即稀有蓝图"规则成立；使用经 teacher 组件解锁配方 | 蓝图是稀有（rare）外观 | [配方](../../../raw/current/scripts/recipes.lua#L630-L630)、[LOST 标记](../../../raw/current/scripts/constants.lua#L1324-L1324)、[专属蓝图生成](../../../raw/current/scripts/prefabs/blueprint.lua#L209-L243)、[判定函数](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74) |
| 生成方：monkeyqueen（猴女王） | 给香蕉先分流：赠礼者持猴咒（`cursable` 的 MONKEY 咒＞0，或异常存档遗留的 wonkey 标签）先走移除诅咒、不给蓝图；玩家路径按固定顺序送第一张未学且未被屏蔽的海航蓝图：boat_cannon_kit → **cannonball_rock_item** → dock_kit → dock_woodposts_item → turf_monkey_ground——附近 16 单位内 `prefab=="blueprint"` 且 `recipetouse` 命中序列的实体取最大索引，索引≤它的项即使未学也跳过；最大索引为最后一张时（玩家未学完也一样）进全序列随机 | 主模拟 SG；蓝图带 `nosteal` | [蓝图序列与附近索引](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L14-L40)、[赠礼分流](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L109-L133)、[蓝图回退](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L167-L188) |
| 资源：anim | `cannonball_rock.zip`（弹体 spin_loop／物品 idle／落点 used 共 bank） | 原版资源静态声明 | [资源声明](../../../raw/current/scripts/prefabs/cannonballs.lua#L3-L4) |

## 常见陷阱与限制

- **边界：弹体不可回收**：`cannonball_rock` NOCLICK＋`persists=false`，命中或飞完即 Remove；能捡起来的是 `cannonball_rock_item`，两者不是同一实体的两形态而是**发射时生成的独立注册**。[OnHit 移除](../../../raw/current/scripts/prefabs/cannonballs.lua#L139-L139)、[墙分支移除](../../../raw/current/scripts/prefabs/cannonballs.lua#L167-L167)、[不入存档](../../../raw/current/scripts/prefabs/cannonballs.lua#L261-L261)
- **边界：溅射 120 ≠ 直击 200**：溅射是 `SetAreaDamage` 的 0.6 折算；把"落地伤害"统一当 200 写会错。[面积参数](../../../raw/current/scripts/prefabs/cannonballs.lua#L248-L249)
- **边界：1 秒直击缓冲**：同一目标刚被攻击过（≤1 秒）时飞过头顶不再结算直击；落地时满足落点范围和溅射筛选仍可结算溅射——用炮弹连发时目标血量不是"每发都 200"。[缓冲](../../../raw/current/scripts/prefabs/cannonballs.lua#L155-L159)、[溅射筛选](../../../raw/current/scripts/components/combat.lua#L1325-L1335)
- **边界：墙与可工作目标按"是否同船"分流**：发射者船上的墙不拦弹（无溅射/移除）、可工作物不被 Destroy——但非墙战斗目标同船也吃 200 直击；异船/岸上带 health 的墙在可能发生的直击后检查存活，存活即拦弹（哪怕缓冲跳过了直击），被打死才跳过溅射与移除；「墙且有 health」失败的非同船目标还可进 workable 分支（含只有 wall 标签、无 health 的可工作对象）；把该逻辑当"碰到就炸"会误判船上自卫射击。[飞行分支](../../../raw/current/scripts/prefabs/cannonballs.lua#L142-L174)
- **误区：配方是常规科技产物**：`TECH.LOST` 是三系 10 级占位标记，任何原型台都无法满足；唯一的常规学习入口是猴女王送香蕉的稀有蓝图（分流与屏蔽规则见上表猴女王行；`cannonball_rock_item_blueprint` 在脚本内经 `SpawnPrefab(蓝图名.."_blueprint")` 动态生成、无其他生成点；随机蓝图池显式排除 ≥10 的科技值；蟹王炮塔只掉炮弹物品、不教配方）。[蓝图规则](../../../raw/current/scripts/prefabs/blueprint.lua#L209-L216)、[判定函数](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[动态拼名](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L185-L187)

## 验证记录

- 源码审阅：2026-11-11／2026-11-15 复核，Steam buildid 26474873。逐行实读 cannonballs.lua 全文（309 行）；boat_cannon 装弹动作与递物动作可达性（空炮出列、trader 默认值与 alltrader、tradable 组件路径）与 boatcannon 组件 Shoot、SGpowdermonkey 空炮脚本装弹、crabking LaunchProjectile 兜底与 LaunchCrabMob 实际调用（蟹随从 prefab）、crabking_cannontower mortarball 发射与掉落表、easing.linear 速度公式、SGmonkeyqueen 蓝图赠送分流（持咒解咒/附近索引屏蔽/回退随机）、blueprint 专属蓝图生成与稀有判定、constants TECH.LOST、tuning 炮弹五键、.po 两名称键；溅射/缓冲/飞行分支（含墙体存活与 workable 分支）逐行核对（2026-11-15 复核）。TECH.LOST 蓝图机制与 build 26335394 已有页（[[reference/prefabs/boss-materials]]）同口径复验。未覆盖：船炮部署/操作/瞄准（B30）、complexprojectile 组件内部（[[reference/components/complexprojectile]] 现有页）、蟹王战完整掉落、groundshadowhandler 表现细节。
- 游戏运行：未运行。200/120/100 等均为源码值。
- 结构检查：validate_page.py 通过（见交付回报）。

相关：[[reference/prefabs/cannonball_used|炮弹命中表现]]、[[reference/components/dockmanager]]、[[reference/prefabs/explode_small|explode_small 族（火药爆参照）]]、[[reference/prefabs/explosives|火药（炮弹配方食材）]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]。
