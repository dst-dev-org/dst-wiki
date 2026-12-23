---
title: "便携储存单元（wx78_drone_delivery）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "WX-78 的三格与六格便携储存单元可地图投递，空箱可折回套件，锤击先卸货。两款皮肤分别关联两种尺寸的套件和部署箱，部署和回收传递同型皮肤。"
aliases: ["wx78_drone_delivery", "wx78_drone_delivery_item", "wx78_drone_delivery_item_placer", "wx78_drone_delivery_globalicon", "wx78_drone_delivery_revealableicon", "wx78_drone_delivery_small", "wx78_drone_delivery_small_item", "wx78_drone_delivery_small_item_placer", "wx78_drone_delivery_small_globalicon", "wx78_drone_delivery_small_revealableicon", "便携储存单元", "运输无人机", "地图投递", "便携储存单元皮肤", "暗黑配送无人机", "洛可可信使机", "wx78_dronedelivery_gothic", "wx78_dronedelivery_item_gothic", "wx78_dronedelivery_item_jewelbox", "wx78_dronedelivery_jewelbox", "wx78_dronedeliverysmall_gothic", "wx78_dronedeliverysmall_item_gothic", "wx78_dronedeliverysmall_item_jewelbox", "wx78_dronedeliverysmall_jewelbox"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_drone_delivery.lua", "prefabs/globalmapicon.lua", "prefabs/wx78.lua", "components/mapdeliverable.lua", "components/globaltrackingicon.lua", "components/playercontroller.lua", "components/deployable.lua", "componentactions.lua", "componentutil.lua", "actions.lua", "entityscript.lua", "containers.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "skins_defs_data.lua", "item_blacklist.lua", "skinsutils.lua", "widgets/redux/craftingmenu_skinselector.lua", "components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 便携储存单元（wx78_drone_delivery）

## 快速判断

- 职责与适用：同一工厂组装六格版、三格版及各自的套件、预览、地图图标；部署态是可开箱的世界设施，正在投递时进入飞行、关闭互动。[变体工厂](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L645-L673)、[切换](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L145-L178)
- 优先使用：查 [制作、部署和回收](#制作部署和回收) 的技能、容量和转回套件；查 [地图投递与落地](#地图投递与落地) 的候选、地图门禁和处理顺序。
- 重要副作用：锤击回调先将货物丢到地面，最后以同尺寸套件结束；投递时货物随箱体移动，落地完成后才恢复互动。[锤击回调](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L434-L472)、[落地回调](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L317-L355)
- 修改边界：地图动作与计时共享组件，实体的技能门和落地、动画及交互恢复由工厂自身处理。地图图标服务于跟踪，实际坐标由主模拟变更。[接线](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L600-L640)、[进度更新](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L249-L309)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `wx78_drone_delivery`／`wx78_drone_delivery_small` | `MakeDrone` 各调用一次。公共端装地图、动画、漂浮表现与同步状态；主模拟装容器、投递与锤击 | 六格（3×2）／三格（3×1）的部署态。[注册及参数](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L645-L673)、[控件与格位](../../../raw/current/scripts/containers.lua#L2165-L2199)、[端分界](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L548-L626) |
| `wx78_drone_delivery_item`／`wx78_drone_delivery_small_item` | 各由 `MakeDeployableKitItem` 用对应部署态作产物 | 可漂浮，部署间距配置为 `MEDIUM`，限制部署者带 `batteryuser`。堆叠上限 `STACK_SIZE_LARGEITEM`＝10。[注册](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L650-L667)、[上限](../../../raw/current/scripts/tuning.lua#L81) |
| `wx78_drone_delivery_item_placer`／`wx78_drone_delivery_small_item_placer` | 拼接对应世界名的 `_item_placer`，以 `closed_idle` 预览 | 放置预览。[放置预览和两次工厂调用](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L667-L673) |
| `wx78_drone_delivery_globalicon`／`wx78_drone_delivery_small_globalicon` | `MakeGlobalTrackingIcons` 以各部署态注册名派生 | 发件者全图追踪的地图对象。[调用](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L645-L649)、[注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L418-L419)、[机主同步](../../../raw/current/scripts/components/globaltrackingicon.lua#L27-L32) |
| `wx78_drone_delivery_revealableicon`／`wx78_drone_delivery_small_revealableicon` | 与全图图标成对注册 | 展示给其他玩家的图标，与揭示代理协作。[注册](../../../raw/current/scripts/prefabs/globalmapicon.lua#L418-L419)、[图标接线](../../../raw/current/scripts/components/globaltrackingicon.lua#L34-L50) |

简中 `STRINGS.NAMES.WX78_DRONE_DELIVERY` 为「便携储存单元」。小型部署态显式将名称覆盖到此键，两型套件也共用名称；配方栏由 `nameoverride` 指到同一名称。地图图标及预览为内部对象。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355515-L355517)、[小型覆盖](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L583-L590)、[套件覆盖](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L659-L664)、[配方名](../../../raw/current/scripts/recipes.lua#L786-L787)、[名称读取](../../../raw/current/scripts/entityscript.lua#L687-L691)

## 关联机制导航

| 对象 | 使用范围与接线 | 依据 |
| --- | --- | --- |
| `container`、`portablestructure`、`isempty` | 主模拟设置对应格位，容器事件更新空箱网络位；`candismantle` 供动作候选，折叠回调生成对应套件 | [交互门禁](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L476-L493)、[主模拟接线](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L600-L629) |
| `mapdeliverable`／`bufferedmapaction` | 主模拟挂起地图选点、开始计时、按进度移动、停飞和存读档 | [[reference/components/mapdeliverable#关键接口]]、[回调设置](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L612-L618)、[选点实体](../../../raw/current/scripts/components/mapdeliverable.lua#L68-L90) |
| `globaltrackingicon`、`maprevealable` | 起飞跟踪发件者，按默认注册名生成成对图标；成功完成落地后恢复普通图标 | [[reference/components/globaltrackingicon#关键接口]]、[跟踪装配](../../../raw/current/scripts/components/globaltrackingicon.lua#L20-L50)、[开始](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L212-L225)、[结束](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L329-L339) |
| `floater`、`spawnfader`、`showflyingshadow` | 实体双方建漂浮／渐变机制，飞行阶段由同步位更新影子；部署、落地与倒回套件分别通知漂浮或更新落地状态 | [共同构造](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L564-L598)、[起飞表现](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L249-L275)、[落地通知](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L317-L340) |
| `workable`、`inspectable` | 主模拟配置检视和两点锤击工作量，参与部署和飞行时的互动屏蔽 | [工作量及接线](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L600-L626)、[互动屏蔽](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L161-L178) |

## 制作、部署和回收

- 两型套件都消耗电子元件 ×1、木板 ×3。三格版制作要求 `wx78_deliverydrone_1` 且未激活进阶技能，六格版要求 `wx78_deliverydrone_2`；部署检查是另一层，套件由 `deployable` 检查 `batteryuser` 等条件。WX-78 公共实体带该标签。[配方](../../../raw/current/scripts/recipes.lua#L786-L787)、[套件设置](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L650-L667)、[部署者检查](../../../raw/current/scripts/components/deployable.lua#L89-L117)、[角色标签](../../../raw/current/scripts/prefabs/wx78.lua#L688-L692)
- 收起候选要求空箱、使用者带 `batteryuser` 标签、容器仍允许开启。动作执行还要求容器当前未打开。普通锤击工作回调会掉货并关箱；锤成时也经 `ChangeToItem` 确认卸货，生成对应的套件并移除原实体。两条路径共用同一转换；锤击走更短的表现起点。配方表也有两型的结构拆解记录，普通锤击的实现直接返套件。[候选和回调](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L434-L488)、[动作执行](../../../raw/current/scripts/actions.lua#L4577-L4589)、[拆解表](../../../raw/current/scripts/recipes.lua#L1758-L1759)

### 配送皮肤与部署传递

八个键都是 `item` 类型。简中按款式复用同一个译名，制作、部署、收回各用该形态自己的键。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2959-L2978) [逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21143-L21235) [精确译名](../../../raw/current/scripts/languages/chinese_s.po#L414830-L414867)

| 实际宿主 | 暗黑配送无人机 | 洛可可信使机 |
|---|---|---|
| 六格部署箱 `wx78_drone_delivery` | `wx78_dronedelivery_gothic` | `wx78_dronedelivery_jewelbox` |
| 六格套件 `wx78_drone_delivery_item` | `wx78_dronedelivery_item_gothic` | `wx78_dronedelivery_item_jewelbox` |
| 三格部署箱 `wx78_drone_delivery_small` | `wx78_dronedeliverysmall_gothic` | `wx78_dronedeliverysmall_jewelbox` |
| 三格套件 `wx78_drone_delivery_small_item` | `wx78_dronedeliverysmall_item_gothic` | `wx78_dronedeliverysmall_item_jewelbox` |

- **库存入口。** 每款以三格部署箱键作为收藏入口，`granted_items` 列出同款的两个套件键和六格部署箱键，库存关联也将这三个键指回三格部署箱键。三项派生键由收藏展示过滤。制作时，皮肤列表按配方产物筛选拥有的套件键，生成套件时传入所选皮肤。[库存配发](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21189-L21235) [库存关联](../../../raw/current/scripts/skins_defs_data.lua#L5119-L5124) [过滤表](../../../raw/current/scripts/item_blacklist.lua#L374-L379) [收藏过滤](../../../raw/current/scripts/skinsutils.lua#L1453-L1456) [制作选皮肤](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) [生成产物](../../../raw/current/scripts/components/builder.lua#L723)
- **部署与收回。** 套件复用同型部署箱的 build 并以套件键设置物品图标。部署预览取套件的动画 skin build，实际部署以 `linked_skinname` 和 `skin_id` 生成同型箱体。箱体回调把自己的 build 名改成对应套件皮肤键，并保存在 `linked_skinname`。折叠或锤击收回时以该键和 `skin_id` 生成套件。清除套件皮肤会恢复默认 build 和图标，清除箱体皮肤会恢复默认 build，两者均清除关联键。[两型皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1161-L1213) [预览](../../../raw/current/scripts/components/playercontroller.lua#L2907-L2915) [部署](../../../raw/current/scripts/prefabutil.lua#L67-L74) [生成与两种回收](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L434-L471)

## 地图投递与落地

1. 动作收集时，若已有属于该操作者的 `MAPDELIVER_MAP`，非右键走这条选点动作。新建右键 `STARTMAPDELIVER` 候选要求箱子非空、操作者带 `batteryuser`，且起点通过 `IsFlyingPermittedFromPoint`。服务端执行开始动作时会再检起点，随后查互动是否启用、对应技能、选点锁、是否有别人开箱及当前货物。成功时绑定发件人并关闭容器；选点操作取消或操作者移除时解除锁。[动作收集](../../../raw/current/scripts/componentactions.lua#L570-L585)、[候选和解锁](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L490-L526)、[锁和关闭](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L180-L199)、[玩家移除解除](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L628-L640)、[开始动作](../../../raw/current/scripts/actions.lua#L6861-L6868)、[选点实体](../../../raw/current/scripts/components/mapdeliverable.lua#L68-L90)
2. 常规地图界面要求可在小地图上看见的海面或可视地面，动作另检查起止点的飞行许可。普通许可检查起点或终点在圣殿虚室内或邻接处时拒绝，瓦格朋克竞技场屏障举起而起点位于场内时，该分支直接要求终点仍在场内。选点执行再跑飞行许可；组件检查未在飞行、存在候选时需匹配当前操作者。[地图重映射](../../../raw/current/scripts/components/playercontroller.lua#L5191-L5209)、[动作预检与执行](../../../raw/current/scripts/actions.lua#L6870-L6900)、[许可分支](../../../raw/current/scripts/componentutil.lua#L1197-L1220)、[开始投递](../../../raw/current/scripts/components/mapdeliverable.lua#L101-L129)
3. 起飞开始时先屏蔽箱体互动并关闭锤击，同时播放 `takeoff_ground`。清醒且可见时，在进度到达 2.5 秒减 1 秒后开始淡出，由 `spawnfaderout` 隐藏实体；进度更新时若已睡眠，或进入移动阶段时仍可见，则走显式隐藏分支。投递计时按水平距离计算，起飞 2.5 秒后，距离不超过 30 单位时另用 2 秒，超过则另加 `(距离 − 30) / 30` 秒。计时结束进入落地流程，落地动画结束后恢复互动。[起飞常量](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L7-L8)、[互动屏蔽](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L145-L178)、[计时及开始](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L201-L225)、[淡出和隐藏](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L249-L275)、[淡出监听](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L630-L633)、[速度](../../../raw/current/scripts/tuning.lua#L7556)、[结束互动门](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L317-L355)
4. 飞行插值每步检查当前位置到将移动位置的许可，使用跳过圣殿检查的版本（实体带 `staysthroughvirtualrooms`）。若场内屏障门拒绝下一步，调用 `Stop()`，从未跨过的当前坐标进入落地；顺利计时完成也走同一个落地回调。箱体动画结束时重开互动并停止发件者图标，睡眠路径可直接推进落地。[虚室标签](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L571-L573)、[飞行更新](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L277-L309)、[飞行许可](../../../raw/current/scripts/componentutil.lua#L1182-L1195)、[两种结束](../../../raw/current/scripts/components/mapdeliverable.lua#L132-L160)、[落地](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L317-L355)
5. 投递组件保存起点、终点与进度，读档经起飞回调或已有进度继续更新。发件者归属另存：宿主只用已取得的 `_sender` 实体写 userid。恢复飞行读到 userid 后会在 `AllPlayers` 中匹配，找不到就只在内存保留 `_senderid` 供后续飞行更新重试，匹配到才换绑图标。若重获前再次存档，当前只在内存的待匹配 ID 不会写入这次存档，投递进度仍由组件单独保存。收货仍要等箱体落地后开箱。[投递存读档](../../../raw/current/scripts/components/mapdeliverable.lua#L168-L207)、[发件者存取](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L358-L377)、[发件者反查](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L227-L247)、[更新中重试](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L300-L309)

## 常见陷阱与限制

- 起点飞行门可能直接让新建右键按钮不出现。按钮出现后，服务端仍在 `OnStartMapAction` 检查技能和占用。若复用投递组件，须接起飞、进度、停止及取消回调，保留取消路径的解锁和落地后开箱的时序。[动作收集](../../../raw/current/scripts/componentactions.lua#L570-L585)、[服务端技能及占用](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L513-L526)、[组件接线](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L612-L618)、[结束](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L317-L355)

## 验证记录

- 整页基线为 Steam build `26474873`，核验两型注册、配方与容量、部署和收起、地图动作与飞行门槛、到达／中途停止及飞行存档。本次用 `26797476` 定向核验配送皮肤的宿主、简中名、库存关联和套件往返。
- 未覆盖特殊地形的最终物理挤开位置、多客户端的地图代理表现和库存授权的实机结果。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]。
