---
title: "船用保险杠四族（boat_bumper_*）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "比较海带、贝壳、獠牙和帝王蟹保险杠的套装来源、船沿卡位、碰撞达到门槛并命中扇区后的承伤规则、修理和拆除。"
aliases: ["boat_bumper_kelp", "boat_bumper_kelp_kit", "boat_bumper_kelp_kit_placer", "boat_bumper_shell", "boat_bumper_shell_kit", "boat_bumper_shell_kit_placer", "boat_bumper_yotd", "boat_bumper_yotd_kit", "boat_bumper_yotd_kit_placer", "boat_bumper_crabking", "boat_bumper_crabking_kit", "boat_bumper_crabking_kit_placer", "海带保险杠", "贝壳保险杠", "獠牙保险杠", "帝王蟹保险杠", "船用防撞条", "船沿防撞", "boat_bumpers"]
tags: [prefab, building, item, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_bumpers.lua", "prefabutil.lua", "recipes.lua", "prefabs/crabking.lua", "prefabs/yotd_boats.lua", "tuning.lua", "components/deployable.lua", "components/inventoryitem_replica.lua", "components/map.lua", "util.lua", "components/boatring.lua", "components/hullhealth.lua", "components/boatphysics.lua", "components/repairable.lua", "prefabs/boat.lua", "prefabs/staff_common.lua", "stategraphs/SGboatbumper.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 船用保险杠四族（boat_bumper_*）

## 快速判断

- 海带、贝壳、獠牙、帝王蟹四型共用一个工厂。套装是可浮、可堆的库存物，部署成功后换成船沿设施。`_kit_placer` 是船沿放置预览。[三种形态](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L310-L337)、[拆包工厂](../../../raw/current/scripts/prefabutil.lua#L67-L73)
- 船壳碰撞通过方向筛选且碰撞分速严格大于 0.8 后，按**碰撞点所在扇区**选择已登记保险杠。选中有效保险杠后跳过本次船壳碰撞掉血和漏水累积。若选中帝王蟹型且 `data.other == TheWorld`，还会在保险杠自身扣血前返回。[船壳分支](../../../raw/current/scripts/components/hullhealth.lua#L158-L209)、[分速阈值](../../../raw/current/scripts/tuning.lua#L4232-L4240)、[帝王蟹型标签](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L376-L384)
- 改碰撞判定时从 [[reference/components/hullhealth#碰撞到伤害的顺序|hullhealth 碰撞顺序]] 进入，改船沿几何从 [[reference/components/boatring|boatring]] 进入。受击动画与四个 `boat_bumper_hit_*` 特效的生成归 [[reference/prefabs/boat_mast_sink_fx#防撞条受击四名sgboatbumper-动态拼名与触发窗口|船件沉没与受击特效]]。

## 注册与构造

`MakeBumperType` 将类型后缀同时拼入世界设施、套装和 placer，并由四条数据逐型加入返回表，共 12 个注册。显示名取简中 STRINGS.NAMES；表中每型的库存名为对应保险杠名称加“套装”。[工厂返回](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L310-L337)、[枚举与返回](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L342-L394)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L342435-L342472)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boat_bumper_kelp`、`boat_bumper_kelp_kit`、`boat_bumper_kelp_kit_placer` | 海带保险杠。20 耐久，`MATERIALS.KELP`，可燃 | 海带×3＋草×3，`TECH.NONE`。锤拆返海带，满耐久上限 2。[数据](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L345-L352)、[数值](../../../raw/current/scripts/tuning.lua#L4285-L4288)、[配方](../../../raw/current/scripts/recipes.lua#L627) |
| `boat_bumper_shell`、`boat_bumper_shell_kit`、`boat_bumper_shell_kit_placer` | 贝壳保险杠。40 耐久，`MATERIALS.SHELL`，可燃 | 外壳碎片×3＋绳子×1，`TECH.SEAFARING_ONE`。锤拆返外壳碎片，满耐久上限 2。[数据](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L355-L363)、[数值](../../../raw/current/scripts/tuning.lua#L4290-L4293)、[配方](../../../raw/current/scripts/recipes.lua#L628) |
| `boat_bumper_yotd`、`boat_bumper_yotd_kit`、`boat_bumper_yotd_kit_placer` | 獠牙保险杠。沿用贝壳型 40 耐久，`MATERIALS.WOOD`，火伤比例 0 | 龙年供奉 `TECH.DRAGONOFFERING_THREE`，幸运黄金×3 给 2 套装，`nounlock=true`。锤拆分支未配置材料。[数据](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L366-L373)、[抗火](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L279-L291)、[供奉](../../../raw/current/scripts/recipes.lua#L1120) |
| `boat_bumper_crabking`、`boat_bumper_crabking_kit`、`boat_bumper_crabking_kit_placer` | 帝王蟹保险杠。150 耐久，`MATERIALS.STONE`，火伤比例 0，有 `collision_world_safe` | 帝王蟹掉落表配置 1 个套装条目，概率为 `1.00`。套装第一次收到 `on_loot_dropped` 设为 8 件并撤监听。锤拆返石头，满耐久上限 3。[数据](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L376-L384)、[堆量](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L120-L135)、[掉落条目](../../../raw/current/scripts/prefabs/crabking.lua#L82-L86)、[设表](../../../raw/current/scripts/prefabs/crabking.lua#L1714)、[数值](../../../raw/current/scripts/tuning.lua#L4295-L4299) |

## 船沿部署与碰撞

套装公共栈上限取 `STACK_SIZE_MEDITEM`（20），世界设施仅在主模拟接入修理、血量、受击事件和 SG，placer 预览用 `snap_to_boat_edge`。四型都用 `DEPLOYMODE.CUSTOM` 和 `DEPLOYSPACING.MEDIUM`，可燃的海带型与贝壳型套装才传 `LARGE_FUEL` 给工厂。[套装参数](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L310-L337)、[栈上限](../../../raw/current/scripts/tuning.lua#L82)、[placer 设置](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L112-L118)、[端边界](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L246-L277)、[燃料组件](../../../raw/current/scripts/prefabutil.lua#L154-L157)

1. `CanDeployAtBoatEdge` 先看鼠标所指带 `boat` 的实体，再查落点平台，最后用 `MAX_WALKABLE_PLATFORM_RADIUS` 搜候选船。取得船后按其当前角度和分段求外沿检测点，半径用 `boatringdata:GetRadius() + 0.25`，地图净空检查针对 `walkableperipheral`。自定义测试接至实例 `_custom_candeploy_fn`，远端库存 replica 的 CUSTOM 分支也调用它。[部署测试](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L81-L110)、[工厂设置](../../../raw/current/scripts/prefabutil.lua#L101-L105)、[replica](../../../raw/current/scripts/components/inventoryitem_replica.lua#L347-L353)、[地图周边件检测](../../../raw/current/scripts/components/map.lua#L420-L426)
2. 主模拟执行部署会以 `mouseover=nil` 重验。套装成功生成设施后推 `onbuilt` 再移除此件，设施回调用落点平台或 `TUNING.BOAT.RADIUS` 候选船执行 `SnapToBoatEdge`，并调用 `boatring:AddBumper`。实际吸附半径为 `GetRadius() - 0.1`，与净空测试半径分开；吸附函数产生空 `snap_point` 时保留原落点。存档重进时船体 `OnLoadPostPass` 按 `boatring` 半径搜 `boatbumper`，重新登记并调整角度。[服务端重验](../../../raw/current/scripts/components/deployable.lua#L132-L146)、[换实体](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[部署回调](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L155-L179)、[吸附](../../../raw/current/scripts/util.lua#L1492-L1513)、[读档重建](../../../raw/current/scripts/prefabs/boat.lua#L163-L185)
3. `boatphysics` 计算撞击方向的速度点积并分发 `on_collide`，`hullhealth` 用 `abs(hit_dot_velocity)/(speed_damage_factor or 1) > 0.258` 通过方向筛选，再以**本船速率**乘 `abs(hit_dot_velocity)` 得到 `hit_adjacent_speed`。它须大于 `TUNING.BOAT.OARS.MALBATROSS.FORCE`（0.8），且本船有 `boatring`，才按撞点选择有效保险杠。`GetBumperAtPoint` 用船心外指角度与环分段宽度匹配，返回登记顺序中第一个有效命中项。[碰撞事件](../../../raw/current/scripts/components/boatphysics.lua#L49-L107)、[船壳监听](../../../raw/current/scripts/components/hullhealth.lua#L3-L12)、[碰撞伤害](../../../raw/current/scripts/components/hullhealth.lua#L136-L185)、[阈值](../../../raw/current/scripts/tuning.lua#L4232-L4240)、[扇区查询](../../../raw/current/scripts/components/boatring.lua#L83-L99)
4. 通过上述方向与分速门槛、选中带 `collision_world_safe` 的帝王蟹型，且 `data.other == TheWorld` 时，才在派发 `boatcollision` 和扣保险杠血量之前返回。其余选中保险杠的碰撞先推 `boatcollision` 再对保险杠扣 `floor(max_health_damage × min(hit_adjacent_speed / MAX_ALLOWED_VELOCITY, 1))`，然后返回，过量伤害不会在该分支转算船壳。该结算不撤销 `boatphysics` 另外处理的碰撞反推和摇屏。[承伤](../../../raw/current/scripts/components/hullhealth.lua#L158-L209)、[帝王蟹型标签](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L376-L384)、[反推](../../../raw/current/scripts/components/boatphysics.lua#L116-L134)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `deployable`／`inventoryitem`／`stackable`／`floater`／`inspectable` | 套装由公共工厂加库存、部署、堆叠与查看组件；漂浮构造在 pristine 前，共用小型烧燃／蔓延组件及 `fuel` 按参数安装 | 四型可漂浮；燃烧和燃料为海带／贝壳型配置 | [[reference/components/deployable]]、[[reference/components/inventoryitem]]、[[reference/components/stackable]]；[工厂](../../../raw/current/scripts/prefabutil.lua#L79-L167)、[参数](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L311-L327) |
| `inspectable`／`lootdropper`／`savedrotation`／`repairable`／`health`／`workable` | 世界设施可检查、修理、承伤和锤拆。`repairable` 按变体材料接线；锤拆完成直接生成 `max(1, floor(返料上限 × 当前血量比例))` 件所配返料，并生成坍塌特效后移除设施 | 主模拟；无返料配置的獠牙型仍坍塌并移除 | [[reference/components/repairable]]、[[reference/components/health]]、[[reference/components/workable]]；[接线](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L260-L302)、[锤拆](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L181-L196) |
| `burnable`／`propagator`／`hauntable` | 世界设施按型挂可燃和传播，海带的 `flashpoint` 单独随机化；世界设施 `MakeHauntableWork`，套装走工厂 `MakeHauntableLaunch` | 海带和贝壳型的设施着火逻辑相通，獠牙与帝王蟹型把 `health.fire_damage_scale` 设为 0 | [[reference/components/burnable]]、[[reference/components/propagator]]；[世界态](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L279-L305)、[套装](../../../raw/current/scripts/prefabutil.lua#L154-L167) |
| `SGboatbumper`／`boatcollision`／`death` | 非 busy 且存活时，受击回调进 `hit`。血量跨 67%／33% 切换外观级别，零血转死亡退场；死亡回调尝试从船环移除，死亡动画结束才移除实体 | 主模拟；`hit` 与 `changegrade` 的降级态可以生成动态拼名受击 FX，入死亡态不再生成该 FX | [[reference/prefabs/boat_mast_sink_fx|船件受击特效]]；[血量外观处理](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L4-L37)、[受击／死亡回调](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L198-L217)、[状态图](../../../raw/current/scripts/stategraphs/SGboatbumper.lua#L40-L107) |
| 资源：`boat_bumper` | 共用动画 bank，海带用基础 build，其余 `boat_bumper_` 拼型名选 build；placer、套装和设施播放各自构造或状态配置的动画 | 类型名同时传给 `sg.mem.bumpertype`，用于受击 FX 选名 | [资源选择](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L138-L148)、[设施动画](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L240-L246)、[SG 参数和 kit／placer](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L301-L337) |
| 关联 Prefab：龙蝇船族 | `yotd_boats.lua` 声明了 `boat_bumper_yotd` 依赖。套装船实际撒出的四件是桅杆、锚、方向盘和桨 | 查龙蝇船的套装与活动入口用船体页 | [[reference/prefabs/yotd-boats#部署与随身件|龙蝇船部署]]；[依赖](../../../raw/current/scripts/prefabs/yotd_boats.lua#L47-L52)、[四件生成](../../../raw/current/scripts/prefabs/yotd_boats.lua#L493-L531) |

## 常见陷阱与限制

- **命中扇区才分流**。保险杠改变碰撞结算；船件安装本身不能阻止其他系统直接推漏水事件。进入保险杠扣血流程时先发 `boatcollision`，死前可能已播 `hit`。伤害计算和状态反馈不要用特效数量反推。[分流顺序](../../../raw/current/scripts/components/hullhealth.lua#L167-L185)、[动态漏点入口](../../../raw/current/scripts/prefabs/boat.lua#L188-L206)
- **修理还受落点和材料约束**。实地地面通过本设施的地点测试；视觉地面上的同整数格若有附近、可见、无父实体且非 placer 的玩家，会拒绝。之后仍由修理组件根据材料和修理资格决定。[地点测试](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L58-L79)、[材料检查](../../../raw/current/scripts/components/repairable.lua#L148-L166)
- **锤拆和拆解杖是两条链**。锤拆按此设施的耐久返料规则，毁坏退场本身走死亡态。拆解杖查询设施同名配方，海带和贝壳型有原套装配料表，獠牙型表内只有绳子×1，帝王蟹型在同版配方表找不到同名入口。锤拆直接 `Remove`，扇区查询以 `IsValid()` 过滤无效项；碰撞死亡另有主动移除船环记录的回调。[锤拆与死亡](../../../raw/current/scripts/prefabs/boat_bumpers.lua#L181-L217)、[有效性过滤](../../../raw/current/scripts/components/boatring.lua#L83-L99)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1667-L1669)、[拆解杖门禁](../../../raw/current/scripts/prefabs/staff_common.lua#L765-L767)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。核对四型注册、简中名、配方和帝王蟹掉落事件、放置测试与吸附、碰撞分流、SG 阶段、修理入口、锤拆与拆解配置及读档重建。`boatring.lua` 的本页用法回核当前快照，既有组件页的版本只作入口定位。
- 未覆盖：引擎碰撞回调实测、岸边视觉重叠与部署交互、动画包观感、逐种修理物的材料映射、其它船型载入时的全部布局。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；相关：[[reference/prefabs/boat|船体本体]]、[[reference/prefabs/boat_mast_sink_fx|船件受击特效]]、[[reference/prefabs/yotd-boats|龙蝇船族]]。
