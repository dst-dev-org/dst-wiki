---
title: "转向舵（boat_rotator）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "部署转向舵并控制船体持续原地旋转，区分操作候选、船体存档和末台注销后的转动。"
aliases: ["boat_rotator", "boat_rotator_kit", "boat_rotator_kit_placer", "转向舵", "转向舵套装", "船转向器", "船体旋转", "原地转船", "Rudder"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_rotator.lua", "prefabs/boat.lua", "prefabs/yotd_boats.lua", "prefabutil.lua", "components/deployable.lua", "components/map.lua", "components/boatrotator.lua", "components/boatring.lua", "components/boatringdata.lua", "components/lootdropper.lua", "entityscript.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "stategraphs/SGboatrotator.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 转向舵（boat_rotator）

## 快速判断

- 转向舵套装是库存物品，部署成 `boat_rotator` 世界设施。设施把顺／逆时针或停止指令交给船体 `boatring`，由后者逐次更新船体朝向。[套装注册](../../../raw/current/scripts/prefabs/boat_rotator.lua#L106-L108) · [指令发送](../../../raw/current/scripts/components/boatrotator.lua#L31-L42) · [旋转更新](../../../raw/current/scripts/components/boatring.lua#L105-L112)
- 默认部署的地图检查可接受合规陆地。转船要求目标当前所在平台带 `boat`，且主模拟平台有 `boatring`。交互候选另外查看 `boatringdata` 的同步转动状态和设施的火／烧毁标签。[地图门禁](../../../raw/current/scripts/components/map.lua#L316-L321) · [交互候选](../../../raw/current/scripts/componentactions.lua#L215-L226) · [执行检查](../../../raw/current/scripts/components/boatrotator.lua#L31-L42)
- 旋转方向存在船体。锤拆时，组件仍在的已登记转向舵会随实体移除而注销。最后一只注销后，若方向仍非零，船按等效一只继续转。烧毁时移掉的是组件，已登记项不经此路径注销。[移除路径](../../../raw/current/scripts/components/boatrotator.lua#L25-L29) · [注销](../../../raw/current/scripts/components/boatrotator.lua#L44-L58) · [持续转动](../../../raw/current/scripts/components/boatring.lua#L75-L81) · [速度回退](../../../raw/current/scripts/components/boatring.lua#L105-L125)
- 玩家持续操舵并设置目标航向用 [[reference/prefabs/steeringwheel|方向舵]]。船体承载与平台见 [[reference/prefabs/boat#承载与上船接入|船体接入]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boat_rotator` 转向舵 | `fn` 建联网实体。`SetPristine` 后由主模拟挂 `boatrotator`、`SGboatrotator` 及生产维护组件 | 世界设施。build、bank 都是 `boat_rotator`，部署占位配合 `LESS` 套装。[宿主构造](../../../raw/current/scripts/prefabs/boat_rotator.lua#L53-L103) |
| `boat_rotator_kit` 转向舵套装 | `MakeDeployableKitItem` → `boat_rotator` | `boat_accessory`，`med` 漂浮参数、缩放 `0.77`，`LARGE_FUEL`，`DEPLOYSPACING.LESS`。未传堆叠大小，工厂不挂 `stackable`。[套装参数](../../../raw/current/scripts/prefabs/boat_rotator.lua#L106-L108) · [工厂](../../../raw/current/scripts/prefabutil.lua#L86-L101) · [库存挂载](../../../raw/current/scripts/prefabutil.lua#L125-L145) |
| `boat_rotator_kit_placer` | `MakePlacer` | bank/build 同世界态，`idle` 放置预览。[返回块](../../../raw/current/scripts/prefabs/boat_rotator.lua#L106-L108) |

简中名称来自 [对应 `NAMES` 键](../../../raw/current/scripts/languages/chinese_s.po#L342530-L342537)。`TECH.SEAFARING_ONE` 的套装配方为木板 ×2、绳子 ×1、齿轮 ×1，另有设施注册名对应的拆解配方。[制作](../../../raw/current/scripts/recipes.lua#L626) · [拆解](../../../raw/current/scripts/recipes.lua#L1666)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 套装组件：`inventoryitem`、`deployable`、`inspectable`、`floater` | DEFAULT 模式，间距 `LESS`。生成设施成功后设坐标、推 `onbuilt` 并移除套装 | 漂浮 helper 在 `SetPristine` 前接入，部署执行在主模拟。地图层检查可通行陆地或可走平台与部署净空。实际动作另查骑乘与持漂浮物，并传 `mouseover=nil` | [部署 callback](../../../raw/current/scripts/prefabutil.lua#L67-L79) · [漂浮](../../../raw/current/scripts/prefabutil.lua#L86-L101) · [动作门禁与默认模式](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [悬停参数](../../../raw/current/scripts/actions.lua#L1608-L1614) · [地图](../../../raw/current/scripts/components/map.lua#L316-L321) |
| 设施 `boatrotator`、船体 `boatring`／`boatringdata` | 设施零帧尝试登记到平台 `boatring.rotators` 并读船体方向。船体管理转动方向和同步 `IsRotating()` | `boat_rotator` 在主模拟挂玩法组件；以普通木船与龙蝇船本体为参照，`boatringdata` 为同步层、`boatring` 为主模拟层 | [[reference/components/boatrotator|boatrotator]] · [[reference/components/boatring|boatring]] · [[reference/components/boatringdata|boatringdata]] · [安装](../../../raw/current/scripts/components/boatrotator.lua#L1-L16) · [注册和表现](../../../raw/current/scripts/components/boatrotator.lua#L44-L65) · [同步](../../../raw/current/scripts/components/boatringdata.lua#L1-L39) · [木船主模拟](../../../raw/current/scripts/prefabs/boat.lua#L576) · [龙蝇船主模拟](../../../raw/current/scripts/prefabs/yotd_boats.lua#L452) |
| 动作／SG：`ROTATE_BOAT_*`、`SGboatrotator` | 候选在转动时给停止，静止时右键顺时针、其它取逆时针。客户端玩家图与主模拟玩家图均将三动作映射到 `doshortaction` | 候选需船标记、`boatringdata`、无 `fire`／`burnt`；主模拟动作委托给 `boatrotator`。船体事件为已登记设施切换 on/off 表现 | [候选门](../../../raw/current/scripts/componentactions.lua#L215-L226) · [执行](../../../raw/current/scripts/actions.lua#L4980-L5003) · [客户端](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L743-L745) · [主模拟](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1484-L1486) · [表现分发](../../../raw/current/scripts/components/boatring.lua#L14-L35) · [设施 SG](../../../raw/current/scripts/stategraphs/SGboatrotator.lua#L69-L109) |
| 设施组件：`inspectable`、`lootdropper`、`workable`、`hauntable` | `HAMMER` 工作量 3，完工掉落、出现木质 `collapse_small` 后移除设施。`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作 | 主模拟；材料按实际设施配方查键 | [宿主接入](../../../raw/current/scripts/prefabs/boat_rotator.lua#L76-L98) · [锤拆](../../../raw/current/scripts/prefabs/boat_rotator.lua#L16-L24) · [查配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) |
| 两形态 `burnable`、`propagator`；套装 `fuel` | 小型燃烧、蔓延 helper，设施烧完移除 `boatrotator` 组件，已登记项留在船环。套装可作燃料 | 主模拟。设施正在燃烧时存为 `burnt`，加载烧毁存档时调用 `onburnt` | [套装](../../../raw/current/scripts/prefabutil.lua#L120-L123) · [燃料](../../../raw/current/scripts/prefabutil.lua#L154-L157) · [设施接入](../../../raw/current/scripts/prefabs/boat_rotator.lua#L87-L94) · [烧毁与加载](../../../raw/current/scripts/prefabs/boat_rotator.lua#L26-L51) |
| 资源／事件：`boat_rotator`、`onbuilt` | `anim/boat_rotator.zip` 承载套装／设施／placer。`onbuilt` 推设施进入 `place`，完成后按 SG 缓存方向进入 `on` 或 `idle` | SG 安装在主模拟。客户端表现按联网实体及动画调用记录 | [资源](../../../raw/current/scripts/prefabs/boat_rotator.lua#L1-L9) · [onbuilt](../../../raw/current/scripts/prefabs/boat_rotator.lua#L36-L39) · [place](../../../raw/current/scripts/stategraphs/SGboatrotator.lua#L26-L45) |

### 船体旋转、解除与读档

1. `ACTIONS.ROTATE_BOAT_CLOCKWISE`／`COUNTERCLOCKWISE`／`STOP` 把 `1`／`-1`／`0` 传给设施组件。组件重新取当前平台，要求 `boat` 标签和 `boatring`，再写船体方向并推 `rotationdirchanged`。动作函数返回 `true` 不足以证明方向已改。[执行](../../../raw/current/scripts/actions.lua#L4980-L5003) · [落地](../../../raw/current/scripts/components/boatrotator.lua#L31-L42)
2. `boatring` 同步转动布尔值，并按方向非零启动组件更新。每次 `OnUpdate` 给船体 `Transform` 增加 `direction × min(max(1, #rotators) × 0.5, 2)` 度，代码未乘 `dt`。设施收到船体通知后进 `on`／`off` 表现，动画与船体何时起停分开。[方向、同步和调度](../../../raw/current/scripts/components/boatring.lua#L46-L61) · [角度与默认值](../../../raw/current/scripts/components/boatring.lua#L5-L16) · [每次更新](../../../raw/current/scripts/components/boatring.lua#L105-L112)
3. 旋转方向保存于船体 `boatring`，读档通过 `SetRotationDirection` 恢复；已安装设施由零帧绑定取回当前方向并刷新空闲表现。设备自身的保存回调记录烧毁态。[船体存读档](../../../raw/current/scripts/components/boatring.lua#L114-L125) · [设施绑定](../../../raw/current/scripts/components/boatrotator.lua#L55-L65) · [烧毁存读档](../../../raw/current/scripts/prefabs/boat_rotator.lua#L41-L51)

## 常见陷阱与限制

- `boat_accessory` 标签不放宽部署门禁。陆地或可走平台须满足地图净空与间距要求。骑乘时物品须有 `complexprojectile`，持漂浮物时物品须有 `boatbuilder` 标签，此套装不满足这两项动作例外。执行转船另查 `boat`、`boatring`。[动作门禁](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [陆地／平台](../../../raw/current/scripts/components/map.lua#L44-L73) · [组件门禁](../../../raw/current/scripts/components/boatrotator.lua#L31-L42)
- 锤拆移除实体时，仍挂着的组件经 `OnRemoveEntity` → `SetBoat(nil)` 注销船环登记，方向保留。烧毁会先移掉组件，其 `OnRemoveFromEntity` 只取消待执行的零帧任务。此时若已经登记，船环列表仍留该项，烧后再锤拆也缺少该组件的实体移除钩子。[锤拆与烧毁](../../../raw/current/scripts/prefabs/boat_rotator.lua#L16-L34) · [组件移除](../../../raw/current/scripts/entityscript.lua#L670-L683) · [实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1760) · [两种钩子](../../../raw/current/scripts/components/boatrotator.lua#L18-L29) · [注销](../../../raw/current/scripts/components/boatrotator.lua#L44-L51)

## 验证记录

- 源码审阅（2026-11-18，Steam build 26474873）：核对三注册、简中名称、套装部署的动作和地图门禁、旋转条件、状态图接线、角度更新、锤拆和烧毁的两种移除钩子，以及设施／船体存读档分工。
- 待核验：动画包符号及表现、非玩家调用路径全集、烧毁残留船环项的游戏内表现、复合船只转动与推进同帧的实际观感。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
