---
title: "实体身份代理与本地相机焦点"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位 entityproxy 的原实体标识字段，以及世界创建的 focalpoint 如何随本地玩家挂接、驱动镜头和提供音效发射器。"
aliases: ["entityproxy", "focalpoint", "TheFocalPoint", "回放代理实体", "本地相机焦点", "焦点音效发射器"]
tags: [prefab, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/entityproxy.lua", "prefabs/focalpoint.lua", "components/replayproxy.lua", "components/focalpoint.lua", "prefablist.lua", "prefabs/world.lua", "main.lua", "prefabs/player_common.lua", "cameras/followcamera.lua", "widgets/crafting.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 实体身份代理与本地相机焦点

## 快速判断

- `entityproxy` 是非联网的实体壳，有 `Transform`、`AnimState` 和 `replayproxy`。原实体 GUID／Prefab 名保存在组件字段，本工厂未配置动画、原实体绑定或销毁监听。 [工厂](../../../raw/current/scripts/prefabs/entityproxy.lua#L1-L17) [字段](../../../raw/current/scripts/components/replayproxy.lua#L1-L20)
- `focalpoint` 是世界初始化的本地相机目标，另提供音效发射器。它在玩家激活时父接到该玩家，同一实体在停用时解挂；世界卸载时显式移除。 [创建](../../../raw/current/scripts/prefabs/world.lua#L543-L549) [挂接与解挂](../../../raw/current/scripts/prefabs/focalpoint.lua#L6-L25) [销毁](../../../raw/current/scripts/prefabs/world.lua#L357-L365)
- 调整镜头用 `TheFocalPoint.components.focalpoint` 的焦点源接口，承载者属于本地表现。需要地图坐标和地图动作入口时查 [[reference/prefabs/runtime-global-map-icons#基础图标绑定与查询]]。 [焦点源接口](../../../raw/current/scripts/components/focalpoint.lua#L23-L45) [相机读取](../../../raw/current/scripts/cameras/followcamera.lua#L430-L437)

## 注册与构造

| 注册名 | 工厂与端边界 | 生命周期证据 |
|---|---|---|
| `entityproxy` | `fn` 禁止休眠，添加 Transform、AnimState、`replayproxy`，设 `persists=false` 并加 `entityproxy` 标签。工厂没有 Network 或主模拟分支。 | 所选 Lua 源码只在加载名单和世界依赖表中引用该注册，两处均为声明。按名检索未发现生成调用；引擎是否生成及其生命周期待核。 [构造与实际注册](../../../raw/current/scripts/prefabs/entityproxy.lua#L1-L17) [加载名单](../../../raw/current/scripts/prefablist.lua#L397) [世界依赖](../../../raw/current/scripts/prefabs/world.lua#L71) |
| `focalpoint` | `fn` 创建隐藏的非联网 `CLASSIFIED`，添加 Transform、SoundEmitter、`focalpoint` 组件，设 `persists=false`。创建位于世界的共用初始化，早于 `ismastersim` 返回门。 | `main.lua` 先把名字登记成全局并置 nil；`MakeWorld` 创建后设置 `TheCamera` 目标，世界销毁时移除并把 `TheFocalPoint` 清空。 [实际注册](../../../raw/current/scripts/prefabs/focalpoint.lua#L33) [构造](../../../raw/current/scripts/prefabs/focalpoint.lua#L11-L28) [全局初值](../../../raw/current/scripts/main.lua#L330-L331) [共用创建](../../../raw/current/scripts/prefabs/world.lua#L543-L569) [销毁](../../../raw/current/scripts/prefabs/world.lua#L357-L365) |

## 本地玩家与相机焦点

1. 本地玩家的 HUD 激活路径为 `inst == ThePlayer` 时安排 `ActivatePlayer`。激活和停用都向 `TheWorld` 发事件；`focalpoint` 监听这两个世界事件，把引擎父项设为 `player.entity` 或 nil。 [激活任务](../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1043) [世界激活事件](../../../raw/current/scripts/prefabs/player_common.lua#L817-L828) [世界停用事件](../../../raw/current/scripts/prefabs/player_common.lua#L769-L777) [父接](../../../raw/current/scripts/prefabs/focalpoint.lua#L6-L25)
2. 每次变更父项都会 `RemoveAllFocusSources()`。组件撤掉旧来源的监听并重置相机默认值，未传 `no_snap` 时还会 `Snap()`；停用这一步保留焦点实体供后续玩家挂接。 [重新挂接](../../../raw/current/scripts/prefabs/focalpoint.lua#L6-L9) [重置](../../../raw/current/scripts/components/focalpoint.lua#L11-L17) [清空](../../../raw/current/scripts/components/focalpoint.lua#L48-L74)
3. `followcamera` 读取目标坐标前，在相应更新分支调用目标组件 `CameraUpdate(dt)`；组件根据父实体与焦点源计算镜头偏移。SoundEmitter 也可供本地 UI 使用，例如制作栏上下翻动成功时播放提示声。 [相机消费](../../../raw/current/scripts/cameras/followcamera.lua#L430-L437) [焦点更新条件](../../../raw/current/scripts/components/focalpoint.lua#L105-L120) [提示音](../../../raw/current/scripts/widgets/crafting.lua#L320-L338)

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `replayproxy` | `entityproxy` 构造时添加。组件默认 GUID 为 nil、Prefab 名为空字符串；设置由调用方负责。 [[reference/components/replayproxy#关键接口]]。[挂载](../../../raw/current/scripts/prefabs/entityproxy.lua#L4-L12) [字段与 setter](../../../raw/current/scripts/components/replayproxy.lua#L1-L20) |
| `focalpoint` 组件 | Prefab 创建时添加，来源按 `(source, id)` 登记，首次注册监听来源移除；焦点选择和偏移接口归组件页。 [[reference/components/focalpoint#关键接口]]。[挂载](../../../raw/current/scripts/prefabs/focalpoint.lua#L22-L28) [登记与监听](../../../raw/current/scripts/components/focalpoint.lua#L23-L45) |
| 世界 Prefab | `MakeWorld` 统一初始化、设置相机 target 并撤销全局引用。 [[reference/prefabs/runtime-worlds#注册与构造]]。[创建](../../../raw/current/scripts/prefabs/world.lua#L543-L549) [销毁](../../../raw/current/scripts/prefabs/world.lua#L357-L365) |

## 常见陷阱与限制

- `inst:PushTempFocus(...)` 是旧包装；它调用的组件同名方法只打印弃用消息。新增焦点使用组件的 `StartFocusSource`／`StopFocusSource`，换玩家时由挂接流程清除。 [包装](../../../raw/current/scripts/prefabs/focalpoint.lua#L2-L8) [组件接口](../../../raw/current/scripts/components/focalpoint.lua#L23-L65) [弃用](../../../raw/current/scripts/components/focalpoint.lua#L78-L79)
- `replayproxy:GetRealEntityPrefabName()` 用 `%d - %s` 组合当前字段，读取格式化名称之前需给 GUID 有效数字；名称和标识字段本身只由组件本地存取。 [默认值与实现](../../../raw/current/scripts/components/replayproxy.lua#L1-L20)

## 验证记录

- 源码审阅 2026-11-29，Steam build `26797476`。核对两个内部注册、世界的本地焦点创建和卸载、玩家父接、相机及提示音消费。两个注册的 `STRINGS.NAMES` 精确简中键无匹配，页面用职责描述。
- 从所选快照根运行 `rg -n -i --hidden --no-ignore -g '*.lua' '\b(entityproxy|replayproxy|SetRealEntityGUID|SetRealEntityPrefabName|GetRealEntityGUID|GetRealEntityPrefabName|real_entity_guid|real_entity_prefab_name)\b' scripts`。除工厂、组件自身外，命中为加载名单和世界依赖；未检出字面 `SpawnPrefab` 调用或组件字段与方法的外部读写。此检索覆盖 Lua 源码中的具名引用；动态拼名和原生回放的创建、挂接、消费及销毁仍待核验。 [加载名单](../../../raw/current/scripts/prefablist.lua#L397) [世界依赖](../../../raw/current/scripts/prefabs/world.lua#L71) [字段与方法定义](../../../raw/current/scripts/components/replayproxy.lua#L1-L20)
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
