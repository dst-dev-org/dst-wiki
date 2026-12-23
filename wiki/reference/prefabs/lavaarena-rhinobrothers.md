---
title: "熔炉犀牛兄弟、增益与冲撞特效"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对两种犀牛兄弟的共用工厂、增益等级的本地脉冲与镜头，以及 rhinobuff 和 rhinobumpfx 的公共表现入口。"
aliases: ["rhinodrill", "rhinodrill2", "rhinobuff", "rhinobumpfx", "犀牛兄弟", "后扣帽犀牛兄弟", "平檐帽犀牛兄弟", "熔炉犀牛冲撞特效", "熔炉犀牛增益脉冲"]
tags: [prefab, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_rhinodrill.lua", "prefabs/lavaarena_rhinobuff.lua", "prefabs/lavaarena_rhinobumpfx.lua", "prefabs/lavaarena.lua", "components/lavaarenamobtracker.lua", "components/focalpoint.lua", "standardcomponents.lua", "prefablist.lua", "entityscript.lua", "scheduler.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉犀牛兄弟、增益与冲撞特效

## 快速判断

- 后扣帽犀牛兄弟 `rhinodrill` 与平檐帽犀牛兄弟 `rhinodrill2` 共用 `MakeRhinoDrill`。`alt` 决定衣服覆盖、资产表及主模拟传给活动后置的变体参数。[变体返回](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L230-L231) [衣服覆盖](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L145-L151) [后置与资产选择](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L183-L191)
- 查增益表现时，从本体的 `SetBuffLevel` 和 `buffleveldirty` 找本地脉冲。另有两个独立注册 `rhinobuff` 与 `rhinobumpfx`，各自构造联网表现实体或代理。[脉冲接线](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L163-L186) [表现实体](../../../raw/current/scripts/prefabs/lavaarena_rhinobuff.lua#L9-L28) [冲撞代理](../../../raw/current/scripts/prefabs/lavaarena_rhinobumpfx.lua#L27-L51)
- 波次、增益的实际赋值、冲撞命中及双体协作需要活动服务端实现。模式入口见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[活动路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

三个加载文件列入 `PREFABFILES`。熔炉世界工厂的预载依赖另列两个本体注册 `rhinodrill` 和 `rhinodrill2`。`rhinobuff`、`rhinobumpfx` 的注册列在两只本体共用的依赖表中。犀牛兄弟用 `STRINGS.NAMES.RHINODRILL`、`STRINGS.NAMES.RHINODRILL2` 核名，两种 FX 的表内描述取自公共工厂。[文件清单](../../../raw/current/scripts/prefablist.lua#L656-L658) [世界预载](../../../raw/current/scripts/prefabs/lavaarena.lua#L28-L36) [世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [本体 FX 依赖](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L20-L28) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L351430-L351437)

| 注册名／工厂 | 公共构造、专属分支与依据 |
|---|---|
| `rhinodrill` → `MakeRhinoDrill("rhinodrill")` | 后扣帽犀牛兄弟。使用基础资产表、`rhinodrill` bank、`lavaarena_rhinodrill_basic` build。两只共用六向、缩放 `1.15`、角色物理的质量／胶囊参数 `400 / 1`（显式物理半径覆盖）、`idle_loop` 和石化覆盖 build。[共同工厂](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L128-L153) [注册](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L230) |
| `rhinodrill2` → `MakeRhinoDrill("rhinodrill2", true)` | 平檐帽犀牛兄弟。`alt = true` 时加载含 `lavaarena_rhinodrill_clothed_b_build` 的资产表，添加这一衣服覆盖，后置接收相同 `alt` 值。[资产](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L10-L17) [覆盖](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L145-L151) [后置与注册](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L183-L191) [注册调用](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L231) |
| `rhinobuff` → `fn` | 六向联网实体，`lavaarena_rhino_buff_effect` 播 `in`，预置 `DECOR`、`NOCLICK`。主模拟在端分界后调用自己的 `master_postinit`，活动侧决定后续接线。[工厂](../../../raw/current/scripts/prefabs/lavaarena_rhinobuff.lua#L9-L28) [注册](../../../raw/current/scripts/prefabs/lavaarena_rhinobuff.lua#L33) |
| `rhinobumpfx` → `fn` | 两向联网 `FX` 代理。非专用端在分界前调度零延时 `PlayImpactAnim`，创建另一个非联网动画实体。主模拟把代理设为不持久化，并在 `0.5` 秒后移除。[代理构造](../../../raw/current/scripts/prefabs/lavaarena_rhinobumpfx.lua#L27-L51) [注册](../../../raw/current/scripts/prefabs/lavaarena_rhinobumpfx.lua#L56) |

## 关联机制导航

### 本体的同步与本地脉冲

- 两种犀牛本体共用 `LA_mob`、`monster`、`hostile`、`largecreature`、`fossilizable` 标签。在 `SetPristine` 前查找并登记进世界组件 `lavaarenamobtracker`，移除时由组件注销。`MakeCharacterPhysics` 组装角色物理。主模拟装 `SetBuffLevel`、`EnableCameraFocus`，然后调用 `lavaarena_rhinodrill` 的 `master_postinit(inst, alt)`。非主模拟保留两个 dirty 监听后返回。[公共标签与接线](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L155-L186) [角色物理](../../../raw/current/scripts/standardcomponents.lua#L411-L429) [世界挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [组件收录及移除](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22) [[reference/components/lavaarenamobtracker#关键接口]]
- `SetBuffLevel` 对传入等级做 `0..7` 的钳制，变化时写 `_bufflevel` 并调用本地处理。非主模拟另监听 `buffleveldirty`。非专用端处理时把旧脉冲等级置 `0`，新值大于 `0` 才创建一个本地 `attack_fx3` 脉冲并挂到犀牛实体。这个脉冲用 `lavaarena_battlestandard` 动画资源，单独由 `CreatePulse` 创建。[同步与钳制](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L84-L104) [脉冲工厂](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L58-L81) [两端接线](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L163-L186)
- 新脉冲先隐藏，`1` 秒后按当前等级显示。动画结束时，等级 `7` 立即重播，`1..6` 先隐藏，延时 `3.5 - 0.5 × 等级` 秒再播放。等级为 `0` 的旧脉冲在其下一次动画结束或待执行的播放任务里移除。这个等级及节奏影响公共表现，战斗增益的触发与数值需要活动包另证。[周期及清理](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L33-L55) [初态与旧脉冲处理](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L76-L95)
- `EnableCameraFocus` 在值改变时写 `_camerafocus`，非专用服本地应用，客户端另按 `camerafocusdirty` 更新。启用把本体登记为聚焦源，距离参数 `60/60`、优先级 `2`，停用注销。[镜头回调](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L109-L123) [网络字段及两端接线](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L163-L186) [聚焦参数](../../../raw/current/scripts/components/focalpoint.lua#L23-L39) [[reference/components/focalpoint#关键接口]]

### 独立特效与活动依赖

- `rhinobumpfx` 的零延时任务由调度器排到当前 tick 之后。回调创建的非联网实体用 `SetFromProxy(proxy.GUID)` 初始化 Transform，以 `rhino_impact` 的 `anim` 播放表现，监听 `animover` 自行移除。代理和本地动画分别清理。此工厂只闭合表现链，从冲撞动作到代理生成仍待查活动调用。[代理调度](../../../raw/current/scripts/prefabs/lavaarena_rhinobumpfx.lua#L33-L51) [延时调度](../../../raw/current/scripts/entityscript.lua#L1555-L1562) [调度 tick](../../../raw/current/scripts/scheduler.lua#L276-L285) [本地动画](../../../raw/current/scripts/prefabs/lavaarena_rhinobumpfx.lua#L6-L24)
- 两只本体都声明 `rhinobuff`、`rhinobumpfx`、小型[[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|出场特效]]及三种[[reference/prefabs/lavaarena_beetletaur_fossilized_break_fx_right#注册与构造|犀牛化石碎裂特效]]。化石碎裂专题的审阅版次为 `26335394`，本页的依赖与同厂三个碎裂注册按 `26797476` 核对。实际生成与施效需查活动调用。[依赖](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L20-L28) [碎裂注册](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L227-L234)

## 常见陷阱与限制

- `rhinobuff` 表现实体和本体的 `CreatePulse` 走不同工厂。追查实际增益来源时要找到活动代码对 `SetBuffLevel` 的调用及战斗组件的修改。冲撞表现同理，`rhinobumpfx` 代理和动画的生命周期可以单独核对，命中、选目标与伤害仍需实际 SG／Brain 和命中代码。[表现实体后置](../../../raw/current/scripts/prefabs/lavaarena_rhinobuff.lua#L22-L28) [本体后置](../../../raw/current/scripts/prefabs/lavaarena_rhinodrill.lua#L174-L186)

## 验证记录

- 源码审阅（2026-11-28，Steam build `26797476`）覆盖四注册、犀牛变体资产、本地脉冲与镜头、冲撞特效代理以及已有化石碎裂归属。
- 按注册名、生成调用及 SG／Brain 词根检索公共 `scripts`。缺 `lavaarena_event_server/`，实际波次、双体协作、增益施效、攻击和掉落未核。动画包内容及帧长未核，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
