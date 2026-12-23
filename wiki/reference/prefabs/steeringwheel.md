---
title: "方向舵与龙蝇船方向舵（steeringwheel、yotd_steeringwheel）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "核对方向舵套装的部署、操舵占用和玩家输入如何设置船体的目标舵向。含方向舵套装皮肤及玩家操舵符号。"
aliases: ["steeringwheel", "steeringwheel_item", "steeringwheel_item_placer", "yotd_steeringwheel", "yotd_steeringwheel_item", "yotd_steeringwheel_item_placer", "方向舵", "方向舵套装", "龙蝇船方向舵", "龙蝇船方向舵套装", "船舵", "操舵", "设定航向", "steeringwheel_nautical", "steeringwheel_nautical_item", "steeringwheel_shadow", "steeringwheel_shadow_item", "steeringwheel_tesla", "steeringwheel_tesla_item", "steeringwheel_wagstaff", "steeringwheel_wagstaff_item"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/steeringwheel.lua", "prefabs/yotd_boats.lua", "prefabs/player_common.lua", "prefabutil.lua", "standardcomponents.lua", "components/deployable.lua", "components/map.lua", "components/steeringwheel.lua", "components/steeringwheeluser.lua", "components/boatphysics.lua", "components/playercontroller.lua", "components/lootdropper.lua", "networkclientrpc.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "recipes.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 方向舵与龙蝇船方向舵（steeringwheel、yotd_steeringwheel）

## 快速判断

- 方向舵套装是可漂浮的库存物品，部署后成为可占用的舵轮设施。普通版与龙蝇版共用操舵组件和回调，舵轮 build 有别。[注册](../../../raw/current/scripts/prefabs/steeringwheel.lua#L151-L171) · [漂浮工厂](../../../raw/current/scripts/prefabutil.lua#L86-L101)
- 玩家开始占用时，`steeringwheeluser` 在传送到舵轮前缓存玩家当前平台。缓存有船体且收到后续方向输入时，才向 `boatphysics` 写目标舵向。若需要直接持续旋转船体 `Transform`，参照 [[reference/prefabs/boat-rotator|转向舵]] 的 `boatring` 链。[占用](../../../raw/current/scripts/components/steeringwheeluser.lua#L24-L70) · [舵向](../../../raw/current/scripts/components/steeringwheeluser.lua#L75-L101)
- 候选检查未占用且无 `fire` 标签，动作真正提交时还检查设施和玩家组件。方向控制另要求玩家组件已持有船体引用。点火会主动退出占用，锤拆则由设施与玩家侧的移除回调处理。[候选](../../../raw/current/scripts/componentactions.lua#L840-L844) · [主模拟动作](../../../raw/current/scripts/actions.lua#L4936-L4945) · [清理](../../../raw/current/scripts/prefabs/steeringwheel.lua#L47-L77)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `steeringwheel` 方向舵、`yotd_steeringwheel` 龙蝇船方向舵 | `fn`／`yotd_fn` → `common_fn(build)`，联网实体在 `SetPristine` 后由主模拟挂舵轮组件与维护组件 | `boat_wheel` bank，共用操作路径。普通版 `boat_wheel` build；龙蝇版 `yotd_steeringwheel` build 同时是非皮肤分支的玩家符号覆盖来源。[构造](../../../raw/current/scripts/prefabs/steeringwheel.lua#L97-L126) · [工厂](../../../raw/current/scripts/prefabs/steeringwheel.lua#L151-L166) · [操舵表现](../../../raw/current/scripts/prefabs/steeringwheel.lua#L20-L45) |
| `steeringwheel_item` 方向舵套装、`yotd_steeringwheel_item` 龙蝇船方向舵套装 | `MakeDeployableKitItem` 分别部署成 `steeringwheel` 与 `yotd_steeringwheel` | `boat_accessory`，`med` 漂浮、缩放 `0.77`，`DEPLOYSPACING.MEDIUM`。未传堆叠大小，工厂不挂 `stackable`。[注册参数](../../../raw/current/scripts/prefabs/steeringwheel.lua#L159-L171) · [工厂](../../../raw/current/scripts/prefabutil.lua#L125-L145) |
| `steeringwheel_item_placer`、`yotd_steeringwheel_item_placer` | `MakePlacer` | `boat_wheel` bank 与各自设施 build 的 `idle` 预览。[返回块](../../../raw/current/scripts/prefabs/steeringwheel.lua#L159-L171) |

简中名称见 [普通版](../../../raw/current/scripts/languages/chinese_s.po#L352855-L352862) 与 [龙蝇版](../../../raw/current/scripts/languages/chinese_s.po#L355835-L355842)。普通套装用木板 ×2、绳子 ×1，`TECH.SEAFARING_ONE`。龙蝇套装为幸运金块 `lucky_goldnugget` ×1 的 `TECH.DRAGONOFFERING_THREE` 供奉配方（`nounlock`、`PERDOFFERING`）。[[reference/prefabs/yotd-boats#部署与随身件|豪华龙蝇船套装]] 的撒件可直接生成设施 `yotd_steeringwheel` 并推 `onbuilt`。[普通配方](../../../raw/current/scripts/recipes.lua#L619) · [供奉配方](../../../raw/current/scripts/recipes.lua#L1116) · [撒件](../../../raw/current/scripts/prefabs/yotd_boats.lua#L508-L516)

### 方向舵与套装皮肤

Steam build 26797476 的四组皮肤均为 `type = "item"`，两列分别属于 `steeringwheel` 与 `steeringwheel_item`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12279-L12365) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L1867-L1880) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L411035-L411072)

| 设施皮肤 | 套装皮肤 | 简中名 |
|---|---|---|
| `steeringwheel_nautical` | `steeringwheel_nautical_item` | 鱿鱼方向舵 |
| `steeringwheel_shadow` | `steeringwheel_shadow_item` | 血色船舵 |
| `steeringwheel_tesla` | `steeringwheel_tesla_item` | 电弧焊接方向舵 |
| `steeringwheel_wagstaff` | `steeringwheel_wagstaff_item` | 液压转向系统 |

套装皮肤回调更新物品栏图像，并以 build 填 `linked_skinname`。和 [[reference/prefabs/anchor#生锈船锚皮肤|船锚套装]] 一样，部署预览取动画的皮肤 build，落位经通用部署回调传递 `linked_skinname` 和 `skin_id`，产物仍是普通方向舵。操舵起始按设施 `skinname` 找 build，给玩家覆盖轮盘和杆的符号，退出时清除这两处。龙蝇方向舵在无 `skinname` 时走自带 build 的分支。“液压”在这条路径上是皮肤名，舵向仍由下文的操舵流程设置。[换肤回调](../../../raw/current/scripts/prefabskin.lua#L2672-L2690) · [部署预览](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2918) · [部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L74) · [设施与产物](../../../raw/current/scripts/prefabs/steeringwheel.lua#L151-L171) · [build 解析](../../../raw/current/scripts/skinsutils.lua#L131-L138) · [玩家符号](../../../raw/current/scripts/prefabs/steeringwheel.lua#L20-L45)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 套装组件：`inventoryitem`、`deployable`、`inspectable`、`floater` | 默认回调成功生成设施后设世界坐标、推 `onbuilt`、移除套装 | `floater` 在 `SetPristine` 前接入。主模拟部署走默认模式与 `MEDIUM` 间距，地图层检查可通行陆地或可走平台与部署净空。实际动作另查骑乘与持漂浮物，并传 `mouseover=nil` | [部署工厂](../../../raw/current/scripts/prefabutil.lua#L67-L79) · [漂浮 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584) · [占位参数](../../../raw/current/scripts/prefabs/steeringwheel.lua#L159-L171) · [动作门禁与默认模式](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [悬停参数](../../../raw/current/scripts/actions.lua#L1608-L1614) · [地图](../../../raw/current/scripts/components/map.lua#L316-L321) |
| 设施组件：`steeringwheel`；玩家组件：`steeringwheeluser` | 组件构造时给舵轮加 `steeringwheel` 标签。开始操舵时在 `self.sailor` 保存玩家引用并加 `occupied` 标签。停止时移除 `occupied` 并清空引用。起停调用相应表现回调。玩家侧保存设施引用，在传送前缓存玩家当前平台，贴合舵轮位置，退出时清理 | 设施由主模拟挂载。预摆动画成功提交动作后进入操舵循环，离开带 `is_using_steering_wheel` 的状态时玩家组件退出 | [[reference/components/steeringwheel|steeringwheel]] · [[reference/components/steeringwheeluser#输入链路|steeringwheeluser 输入链]] · [构造](../../../raw/current/scripts/components/steeringwheel.lua#L1-L10) · [占用和释放](../../../raw/current/scripts/components/steeringwheel.lua#L21-L42) · [玩家挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2843) · [中断监控](../../../raw/current/scripts/components/steeringwheeluser.lua#L107-L120) |
| 设施组件：`inspectable`、`lootdropper`、`workable`、`hauntable` | `HAMMER` 工作量 3，结束结算掉落、木质 `collapse_small`，若舵上有人先停止操舵再删除设施 | 主模拟，按设施键查拆解材料。普通设施有拆解配方，龙蝇套装供奉配方是另一个键 | [组件接入](../../../raw/current/scripts/prefabs/steeringwheel.lua#L122-L143) · [回调](../../../raw/current/scripts/prefabs/steeringwheel.lua#L47-L59) · [掉落查键](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) · [普通设施拆解](../../../raw/current/scripts/recipes.lua#L1638) |
| 两形态：`burnable`、`propagator`；套装 `fuel` | 小型可燃和蔓延 helper。点火会让占用者退出，烧毁时移除 `steeringwheel`。套装燃料值 `TUNING.LARGE_FUEL` | 主模拟。保存时把正在燃烧也标为 `burnt`，加载时直接回调烧毁 | [套装](../../../raw/current/scripts/prefabutil.lua#L120-L123) · [燃料](../../../raw/current/scripts/prefabutil.lua#L154-L157) · [世界态接入](../../../raw/current/scripts/prefabs/steeringwheel.lua#L135-L146) · [烧毁和存读档](../../../raw/current/scripts/prefabs/steeringwheel.lua#L61-L95) |
| 表现：舵轮符号、`onbuilt` | 开始操舵时设施隐藏 `boat_wheel_round`／`boat_wheel_stick`，玩家优先用皮肤符号，其次用龙蝇版 build，普通默认加入 `player_boat` override build。停止时设施显示符号，清玩家的两处符号 override | 设施和玩家表现用起停回调联动。`onbuilt` 播部署声和 `place` → `idle` | [符号](../../../raw/current/scripts/prefabs/steeringwheel.lua#L20-L45) · [部署表现](../../../raw/current/scripts/prefabs/steeringwheel.lua#L79-L83) |

### 从动作候选到目标舵向

1. 候选 `STEER_BOAT` 检查 `occupied`、`fire` 标签。主模拟玩家图从 `steer_boat_idle_pre` 的动画结束点执行缓冲动作，成功后进操舵循环。动作函数另验目标存在、舵组件的 `sailor == nil`、`burnable` 存在且未燃烧、玩家有 `steeringwheeluser`。客户端图使用同名预测状态并调用 `PerformPreviewBufferedAction`。[候选](../../../raw/current/scripts/componentactions.lua#L840-L844) · [动作](../../../raw/current/scripts/actions.lua#L4936-L4945) · [主模拟状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13058-L13081) · [预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3713-L3740)
2. `SetSteeringWheel` 在传送至设施前读取**玩家当前平台**，给玩家加 `steeringboat`，启动设施 `StartSteering`。由保存的平台承接方向设置。`SET_HEADING` 把目标坐标换成从船心出发的方向，控制器方向输入则走 `DoBoatSteering`，远端客户端经 `RPC.SteerBoat` 交回主模拟。两路最终调用 `SteerInDir`，持有船体时写入 `boatphysics:SetTargetRudderDirection`。[占用顺序](../../../raw/current/scripts/components/steeringwheeluser.lua#L52-L65) · [坐标动作](../../../raw/current/scripts/actions.lua#L4947-L4953) · [控制器](../../../raw/current/scripts/components/playercontroller.lua#L4224-L4243) · [RPC](../../../raw/current/scripts/networkclientrpc.lua#L531-L541) · [舵向](../../../raw/current/scripts/components/steeringwheeluser.lua#L75-L101)
3. `boatphysics` 分别留存当前舵向和目标舵向。其 `steering_rotate` 默认为 `false`，这时把舵向交给已登记的桅杆。设为 `true` 后，该分支会直接更新船体 `Transform` 朝向。帆力和承载见 [[reference/components/boatphysics#每帧合成顺序|船体推进]] 与 [[reference/prefabs/mast#风帆驱动链mast-组件--boatphysics|桅杆接线]]。[默认值](../../../raw/current/scripts/components/boatphysics.lua#L163-L169) · [舵向更新](../../../raw/current/scripts/components/boatphysics.lua#L510-L542) · [船体与桅杆分支](../../../raw/current/scripts/components/boatphysics.lua#L622-L629)

## 常见陷阱与限制

- 默认模式地图层接受满足净空与间距要求的陆地或可走平台。骑乘时物品须有 `complexprojectile`，持漂浮物时物品须有 `boatbuilder` 标签，此族套装不满足这两项动作例外。[动作门禁](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [地图门禁](../../../raw/current/scripts/components/map.lua#L316-L321)
- 操舵候选和 `STEER_BOAT` 动作自身未把上船写作必要条件。方向命令生效还要有玩家缓存的船体。改接舵轮时核对玩家在 `SetSteeringWheel` 前的站位，陆上占用不会自动建立船体舵向连接。[动作](../../../raw/current/scripts/actions.lua#L4936-L4945) · [平台和舵向检查](../../../raw/current/scripts/components/steeringwheeluser.lua#L52-L92)
- 点燃有人占用的舵轮时，先停设施，再调用玩家组件的 `SetSteeringWheel(nil)` 并推 `stop_steering_boat`。锤拆有人占用的舵轮时，也先停设施，随后移除设施。玩家的 `onremove` 回调撤掉操舵标签、推停舵事件并清设施引用；该回调不走显式解绑中的旧平台监听撤销、重取玩家平台和舵向对齐。[点燃和锤拆](../../../raw/current/scripts/prefabs/steeringwheel.lua#L47-L77) · [移除监听](../../../raw/current/scripts/components/steeringwheeluser.lua#L5-L15) · [常规退出](../../../raw/current/scripts/components/steeringwheeluser.lua#L24-L72)

## 验证记录

- 整页基线 Steam build 26474873。“方向舵与套装皮肤”按 Steam build 26797476 定向核对注册、译名、套装传递和操舵者符号起停。

- 源码审阅（2026-11-18，Steam build 26474873）：核对普通／龙蝇三形态注册、简中键和配方，部署的动作和地图门禁、候选与主模拟占用、预测入口、后续输入写舵向及点火和锤拆的不同清理路径。
- 待核验：皮肤资源包内符号与实际显示、音画耗时、供奉摊位全链、全部输入设备和键位路径。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
