---
title: "boatrace_proximitychecker"
created: "2026-10-28"
updated: "2026-11-18"
type: component
summary: "船赛起点塔和检查点共用的信标扫描器：首次扫描记时，后续扫描满足时间比较时可反复通知，计分由宿主去重。"
aliases: ["boatrace_proximitychecker", "船赛接近检测", "船赛检查点"]
tags: [component, callback]
size_class: standard
dst_build: "steam-buildid:26335394"
sources: ["components/boatrace_proximitychecker.lua", "prefabs/boatrace_checkpoint.lua", "prefabs/boatrace_start.lua", "components/boatrace_proximitybeacon.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# boatrace_proximitychecker

## 快速判断

- 职责与适用：与 [[reference/components/boatrace_proximitybeacon]] 成对使用。检查器在 `OnStartRace` 后每 5 帧扫描 `range`（默认 `TUNING.BOATRACE_DEFAULT_PROXIMITY`，6.0）内带 `boatrace_proximitybeacon` 标签的实体。首次见到信标只记时，后续满足 `stored + found_delay > now`（默认时限 1.5 秒）时命中。[扫描](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L26-L47)
- 优先使用：起点塔与检查点各自配置 `on_found_beacon(inst, beacon)`，并在开赛计时结束后启动扫描。自定义宿主可用 `OnFinishRace()` 显式取消扫描和清表。[起点配置](../../../raw/current/scripts/prefabs/boatrace_start.lua#L882-L883) [检查点配置](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L222-L223) [启停](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L63-L81)
- 重要副作用：命中时把该信标的记录时间改写为当前时间加 20 游戏天，并向信标推 `found_by_boatrace_checker`。这个记录仍能满足后续扫描的比较，计分去重由检查点的 `_found_beacons` 和起点塔的 `beacon.finished` 负责。[命中](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L37-L45) [检查点](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L98-L113) [起点塔](../../../raw/current/scripts/prefabs/boatrace_start.lua#L657-L685)
- 修改边界：扫描由 `OnStartRace` 显式开启——没有比赛调用就不会有任何检测；构造只加 `boatrace_proximitychecker` 标签不起任务。[启动点](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L63-L67)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `on_found_beacon` | `fn(inst, beacon)` 或 nil | 命中回调，宿主必须赋值才有业务效果。[调用点](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L43-L45) |
| `range` | number（默认 6.0） | 扫描半径，初值取 `TUNING.BOATRACE_DEFAULT_PROXIMITY`。[初始化](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L9) |
| `found_delay` | number（默认 1.5） | 比较式中的秒数。首次见到信标只记 `now`，后续仍在范围内且 `stored + found_delay > now` 时命中；离开范围一次扫描即清掉记录。[判定与清理](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L34-L55) |
| `proximity_check_must_flags` | 标签数组（默认 `{"boatrace_proximitybeacon"}`） | FindEntities 的 must 条件，可覆盖以改目标集。[默认值](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L8) |
| `OnStartRace()` | `-> nil` | 无现成任务时用 `DoPeriodicTask(5*FRAMES)` 开启扫描。开赛计时结束时，塔通知检查点启动并启动自己的扫描。[实现](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L63-L67) [起点塔](../../../raw/current/scripts/prefabs/boatrace_start.lua#L460-L466) [检查点](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L117-L118) |
| `OnFinishRace()` | `-> nil` | 取消扫描任务并清空两份检测记录表。原版正常完赛走宿主 `boatrace_finish`，检查点收掉旗帜并清自己的 `_found_beacons` 与对起点的跟踪；在 26335394 的脚本内未检出对检测组件该方法的调用。[显式停止](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L69-L81) [完赛发出](../../../raw/current/scripts/prefabs/boatrace_start.lua#L127-L179) [检查点重置](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L126-L149) [监听](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L246-L249) |
| `found_by_boatrace_checker` | 实体事件（推给信标） | 命中通知，data 为检查器实体；信标侧可监听做反馈。[推送点](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L42) |

## 典型接入

### 自定义赛道检查点（原版参照）

- 前提与选择：目标（船/赛艇）需挂 boatrace_proximitybeacon（自动带标签），检查点实体挂本组件并赋 `on_found_beacon`；检查点在比赛开始时机调 `OnStartRace`。[检查点回调](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L222-L223)
- 生效与撤销：下方示例仅转发到点通知。计分时按本场保存的信标或完赛状态去重；自定义宿主要结束扫描时可显式调用 `OnFinishRace()`。[检测启停](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L63-L81) [计分宿主](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L98-L113)

```lua
-- 服务端：检查点实体接入
inst:AddComponent("boatrace_proximitychecker")
inst.components.boatrace_proximitychecker.on_found_beacon = function(inst, beacon)
    inst:PushEvent("beacon_reached_checkpoint", { beacon = beacon, checkpoint = inst })
end
-- 比赛开始时：
inst.components.boatrace_proximitychecker:OnStartRace()
```

- 调整与验证：同一信标持续在范围内时，观察到点通知与计分的次数；检测通知可能重复，计分次数取决于宿主的去重状态。比赛设施的到点、回塔和完赛流程见 [[reference/prefabs/boatrace-common]]。[判定](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L34-L47)

## 常见陷阱与限制

- **忘调 OnStartRace：** 组件不会自己开始扫描，比赛开始事件需宿主显式转发；未启动时一切回调静默不发生。[显式启动](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L63-L67)
- **区分比赛结束与停止扫描。** 原版 `boatrace_finish` 重置检查点的比赛状态；显式调用组件 `OnFinishRace()` 才会走该方法的取消任务和清表。自定义赛道复用时分别处理宿主计分重置和扫描启停。[结束回调](../../../raw/current/scripts/prefabs/boatrace_checkpoint.lua#L126-L149) [停止实现](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L69-L81)
- **替换目标标签。** 覆盖 `proximity_check_must_flags` 会改变 `FindEntities` 的必需标签；命中后仍会向目标推 `found_by_boatrace_checker` 并把它交给宿主回调，宿主须能处理该实体。[扫描与通知](../../../raw/current/scripts/components/boatrace_proximitychecker.lua#L26-L47)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26335394。按归档核对扫描比较、信标的标签与事件、宿主开赛和计分去重、正常完赛事件与显式停止方法的调用者。所列四份源码与 26474873 快照字节相同。
- 结构检查：2026-10-28 validate_page.py 通过；validate_source_links.py --strict 锚点通过（见批级记录）。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
