---
title: "称手遥控器（winona_remote）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇诺娜工程技能遥控器：以法术书选招、指向选点向投石机下达指令，靠电池电路充能；四招共用有电炮台筛选与最大范围，普通／元素齐射另设最小距离且元素齐射还查技能与元素电源，唤醒／加速无近距门槛；不是持续施法（channelcast）物品。"
aliases: ["winona_remote", "薇诺娜遥控器", "称手遥控器", "Handy Remote"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_remote.lua", "stategraphs/SGwinona_catapult.lua", "languages/chinese_s.po", "prefabs/winona_catapult.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 称手遥控器（winona_remote）

## 快速判断

- 职责与适用：物品态工程遥控器。公共端挂 `spellbook`／`aoetargeting`，主模拟端挂 `fueled`／`circuitnode`／`powerload`／`aoespell`；四个法术把目标点转成对投石机的事件指令。官方简中名「称手遥控器」取自 `STRINGS.NAMES.WINONA_REMOTE`＝「Handy Remote」的简中译文。[工厂](../../../raw/current/scripts/prefabs/winona_remote.lua#L650-L753)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L354895-L354897)
- 优先使用：需要「工程技能 + 手持遥控器 + 指向选点」控制投石机齐射／加速／唤醒／元素弹时用本工厂；持续施法／物品握手另见 [[reference/components/channelcastable]]、[[reference/components/channelcaster]]，本物品**没有**那两个组件。[法术表](../../../raw/current/scripts/prefabs/winona_remote.lua#L282-L417)
- 重要副作用：燃料非空时，四招都在落点周围逐台筛炮台。任一单台回调返回真，施法成功并扣一次 `WINONA_REMOTE_COST`。没有回调返回真时返回 `NO_CATAPULTS`。投石机 SG 消费 `dovolley`／`doelementalvolley`，先查启用、存活和目标点，再按状态立即开火或入队。`activewakeup`／`catapultspeedboost` 分别由宿主的唤醒和加速回调消费。遥控器落地时接电路，被持有或离地时断开。[筛选](../../../raw/current/scripts/prefabs/winona_remote.lua#L25-L39)、[扣费与返回](../../../raw/current/scripts/prefabs/winona_remote.lua#L81-L88)、[齐射 SG](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L30-L59)、[唤醒](../../../raw/current/scripts/prefabs/winona_catapult.lua#L887-L891)、[加速](../../../raw/current/scripts/prefabs/winona_catapult.lua#L709-L717)、[监听](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1132-L1133)、[接线](../../../raw/current/scripts/prefabs/winona_remote.lua#L504-L554)
- 修改边界：法术启用条件在客户端从 `skilltreeupdater` 读，实际 `SpellFn` 只在 `TheWorld.ismastersim` 设置；客户端没有其他服务端法术逻辑。本页不展开 WX78 模块与技能树细节。[分端](../../../raw/current/scripts/prefabs/winona_remote.lua#L294-L298)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_remote` | `Prefab("winona_remote", fn, assets, prefabs)`；`fn` 公共端建实体＋physics／anim／netvar 后挂 `spellbook`（`SetRequiredTag("portableengineer")`＋`SetItems(SPELLS)`）与 `aoetargeting` → `SetPristine` → 主模拟挂 `updatelooper`／`colouradder`／`inspectable`／`inventoryitem`／`fueled`／`circuitnode`／`powerload`／`aoespell`，最后 `DoTaskInTime(0, OnInit)` | 单一物品形态，无 placer／SG／Brain；`Prefab` 实参逐字取源码首个实参 [注册](../../../raw/current/scripts/prefabs/winona_remote.lua#L753)、[构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L650-L751) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`spellbook` | `SetRequiredTag("portableengineer")`、`SetItems(SPELLS)`、`SetBgData(SPELLBOOK_BG)`；四个法术各带 `label`／`onselect`／`execute`／图标与 `checkenabled` | 公共端挂载；`checkenabled` 客户端安全，读 `skilltreeupdater` 的 `winona_catapult_volley_1`／`winona_catapult_boost_1`／`winona_shadow_3`／`winona_lunar_3` | [构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L671-L682)、[法术表](../../../raw/current/scripts/prefabs/winona_remote.lua#L282-L417) |
| 组件：`aoetargeting`／`aoespell` | `SetAllowWater(true)`、`SetRange(TUNING.WINONA_REMOTE_RANGE)`，reticule 的 `targetfn` 为 `ReticuleTargetAllowWaterFn`；`execute` 统一 `StartAOETargeting` 走玩家 `StartAOETargetingUsing(inst)`，服务端再把具体 `SpellFn` 设到 `aoespell` | 公共端挂 `aoetargeting`，主模拟端挂 `aoespell`；`targetfn` 是准星默认落点函数，从玩家前方 10 每 0.25 递减找可通行且未阻挡点，全失败才返回最后一次坐标；手柄准星另有独立范围字段 `reticule.twinstickrange`，与本函数及 `SetRange` 都不同 | [构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L684-L693)、[选点](../../../raw/current/scripts/prefabs/winona_remote.lua#L220-L233) |
| 组件：`fueled`／`circuitnode`／`powerload` | `fueled` 为 `FUELTYPE.MAGIC`、`rate = 0`，初始 `WINONA_REMOTE_FUEL`；`AddBatteryPower` 调 `SetCharging` 临时把 `rate` 设为 `WINONA_REMOTE_RECHARGE_RATE`（乘 `quickcharge` 的 `QUICKCHARGE_MULT`），`powerload` 在充电时设 `WINONA_REMOTE_POWER_LOAD_CHARGING` | 仅主模拟；`circuitnode` 范围 `WINONA_BATTERY_RANGE`、footprint 0、`connectsacrossplatforms = false`、`rangeincludesfootprint = false`，接 `engineeringbattery` | [构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L713-L727)、[充能](../../../raw/current/scripts/prefabs/winona_remote.lua#L472-L502) |
| 事件／指令：`activewakeup` 等 | 四招共用 `ForEachCatapult`：在落点 `WINONA_CATAPULT_MAX_RANGE` 内找 `catapult`＋`engineering` 且非 `burnt` 的实体，逐台查 `IsPowered`（没有该方法视为可用）。唤醒只推 `activewakeup`；加速推 `activewakeup`＋`catapultspeedboost`；普通齐射推 `activewakeup`＋`dovolley`；元素齐射推 `activewakeup`＋`doelementalvolley`（带 `element`） | 仅服务端 `SpellFn`；燃料空返回 `NO_BATTERY`。燃料非空且没有单台回调返回真时，返回 `NO_CATAPULTS`。至少一个回调返回真则扣一次 `WINONA_REMOTE_COST`。落点就在有电炮台脚下时唤醒／加速可推事件，齐射／元素齐射会被最小距离挡下 | [检索](../../../raw/current/scripts/prefabs/winona_remote.lua#L25-L40)、[唤醒/加速](../../../raw/current/scripts/prefabs/winona_remote.lua#L176-L215) |
| 距离与元素门禁 | 普通齐射 `TryVolley`、元素齐射 `CanElementalVolley` 各自要求落点到炮台距离平方 ≥ `WINONA_CATAPULT_MIN_RANGE`²；唤醒 `TryWakeUp`、加速 `TryBoost` 没有此近距限制。元素齐射还要求施术者激活 `winona_shadow_3`／`winona_lunar_3`，且服务端经炮台 `circuitnode` 找到有燃料、未过载、`CheckElementalBattery` 匹配的元素电池；客户端改走 `catapult:HasPowerAlignment(...)` | 最小距离不是四招共享；元素校验是服务端独立门禁，客户端对应只读 `HasPowerAlignment`。元素对齐还需要技能已激活的内容在 `checkenabled`／图标侧另行判断 | [普通齐射](../../../raw/current/scripts/prefabs/winona_remote.lua#L63-L71)、[元素校验](../../../raw/current/scripts/prefabs/winona_remote.lua#L102-L136) |
| 状态／标签：`usesdepleted` | `ShouldRepeatCast` 返回 `not inst:HasTag("usesdepleted")`，决定指向是否可连发 | 运行期标签；法术选中时设到 `aoetargeting:SetShouldRepeatCastFn` | [连发](../../../raw/current/scripts/prefabs/winona_remote.lua#L21-L23) |
| 生命周期／落点接线 | `OnPutInInventory` 取消初始化任务，清 `_landed_owner`、把当前持有者写入 `_owner`、清 `_quickcharge` 并 `Disconnect`；`OnDropped` 把 `_owner` 转为候选落地 owner `_landed_owner` 并清 `_owner`，若落地则 `ConnectTo("engineeringbattery")` 并经 `OnUsedIndirectly` 通知电池后清 `_landed_owner`，未落地断开；`on_no_longer_landed` 断开、`on_landed` 同样通知后清 `_landed_owner` | 仅主模拟；入库存清的是 `_landed_owner` 而非「清 owner」——持有者被写进 `_owner`；放下才把 `_owner` 移交为落地 owner 并清除。三个字段各司其职 | [放下](../../../raw/current/scripts/prefabs/winona_remote.lua#L504-L554)、[监听](../../../raw/current/scripts/prefabs/winona_remote.lua#L729-L731) |
| 资源／FX：`winona_battery_sparks`、reticule 系列 | 接线火花 `SpawnPrefab("winona_battery_sparks")` 跟随 `wire` 符号；reticule／ping 由法术 `onselect` 指定 | 仅非 `POPULATING` 的接线触发火花；reticule 名称见 `prefabs` 列表 | [火花](../../../raw/current/scripts/prefabs/winona_remote.lua#L615-L625)、[资源](../../../raw/current/scripts/prefabs/winona_remote.lua#L9-L19) |
| 存读档 | `OnSave` 写剩余充电毫秒 `data.power` 与 `quickcharge`；`OnLoad` 取消初始化任务、恢复 `quickcharge`，有 power 则 `AddBatteryPower`，否则 `SetCharging(false)`，最后 `ConnectTo(nil)` 让电池 `OnPostLoad` 建链 | 仅主模拟；`power` 以 `GetTaskRemaining * 1000` 存，读回 `max(2*FRAMES, power/1000)` | [存读](../../../raw/current/scripts/prefabs/winona_remote.lua#L556-L579) |

无 SG／Brain；`engineeringcircuitchanged` 只在节点间转发通知，不是投石机指令。[电路通知](../../../raw/current/scripts/prefabs/winona_remote.lua#L463-L470)

## 典型接入

### 调整施法动作的接近距离（不调整手柄选点范围）

- 前提与选择：`aoetargeting` 在 `SetPristine` 之前挂，模组 Hook 在 `modmain.lua` 用 `AddPrefabPostInit` 两端一并修改即可；`SetRange` 只写 `aoetargeting.range`，`playeractionpicker` 把该值作为 `CASTAOE` 动作的接近距离传给 `BufferedAction`。范围单位是地图距离，原值来自 `TUNING.WINONA_REMOTE_RANGE`。
- 生效与撤销：改写实例上的指向设置，保留原 reticule、法术表与技能门槛；模组停用重载后按原工厂重建。
- 作用边界：本例**只改施法动作的接近距离，不改手柄准星的选点范围**。手柄选点范围来自工厂另设的 `reticule.twinstickrange`，由 `reticule` 组件在 twinstick 偏移夹紧时读取，与 `SetRange` 写的 `range` 是两个字段；准星默认落点函数（`ReticuleTargetAllowWaterFn` 从前方 10 递减找点）与炮台围绕落点的 `WINONA_CATAPULT_MAX_RANGE` 检索也都各自独立。要把手柄选点一并改大，须同步修改 `reticule.twinstickrange`。[SetRange](../../../raw/current/scripts/components/aoetargeting.lua#L74-L80)、[动作距离](../../../raw/current/scripts/components/playeractionpicker.lua#L166-L171)、[twinstick 读取](../../../raw/current/scripts/components/reticule.lua#L253-L265)、[工厂字段](../../../raw/current/scripts/prefabs/winona_remote.lua#L686-L695)

```lua
AddPrefabPostInit("winona_remote", function(inst)
    if inst.components.aoetargeting ~= nil then
        inst.components.aoetargeting:SetRange(40) -- 仅 CASTAOE 动作的接近距离
    end
end)
```

- 调整与验证：`40` 为示例世界距离，不改动投石机自己的 `WINONA_CATAPULT_MAX_RANGE`／`MIN_RANGE`，因此超出投石机射程依然不会有目标；它也不改变手柄选点能推到的最远距离（那是 `twinstickrange`）。实际范围与连发表现需运行验证。

## 常见陷阱与限制

- **把四个法术当持续施法／频道切换**：本文件只挂 `spellbook`／`aoetargeting`／`aoespell`，没有 `channelcastable`／`channelcaster`；启动与停止是玩家指向动作和法术执行，不是人物施法状态握手。持续施法组件的 `OnStart`／`OnStop`、活跃卸装时停止并移组件属于 [[reference/components/channelcastable]] 的打火机链路，不在此物品。[构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L671-L733)
- **把本物品与 WX-78 电刑机控制器混为一谈**：两者按注册名分开。本页 `winona_remote` 只覆盖称手遥控器（工厂 `winona_remote.lua#L650-L753`），挂 `spellbook`／`aoetargeting`／`aoespell` 与 `fueled`／`circuitnode`／`powerload`；WX-78 的 `wx78_drone_zap_remote`（工厂 `wx78_drone_zap.lua#L351-L418`）走 `batteryuser`、无人机启停与 `ms_drone_zap_fired` 扣次，已由 [[reference/prefabs/character-gear-extra]] 覆盖，不属本物品。[称手遥控器构造](../../../raw/current/scripts/prefabs/winona_remote.lua#L650-L753)、[WX-78 控制器](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L351-L418)
- **整体成功取决于单台回调**。通过标签、范围、未烧毁和供电筛选的炮台会进入本招回调。有电的唯一炮台在最小距离内时，普通齐射回调返回 false，施法以 `NO_CATAPULTS` 结束。若一台回调成功、另一台断电，施法仍成功且扣一次燃料。唤醒和加速各有宿主监听，两种齐射才由 SG 按自身状态执行或入队。[遍历](../../../raw/current/scripts/prefabs/winona_remote.lua#L28-L39)、[齐射反例](../../../raw/current/scripts/prefabs/winona_remote.lua#L63-L88)、[元素门禁](../../../raw/current/scripts/prefabs/winona_remote.lua#L102-L149)、[齐射监听](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L30-L59)、[宿主监听](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1132-L1133)
- **法术选择即服务端执行**：`onselect` 只在 `TheWorld.ismastersim` 给 `aoespell` 设 `SpellFn`；客户端只配置 reticule 与图标，改法术行为不能只改客户端。[分端](../../../raw/current/scripts/prefabs/winona_remote.lua#L294-L298)

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873；覆盖注册与工厂分界、四法术表与技能门槛、投石机逐台筛选与整体成功条件、事件及最小距离／元素门禁差异、两类事件消费者（齐射由 SG 门禁消费、唤醒与加速由宿主回调消费）、充能／落点接线与 owner 三字段、存读档及 reticule／twinstick／火花资源；未审校技能树各节点获取流程、声音 bank 与客户端预测时序。
- 游戏运行：未运行；技能门禁、指向选点、耗能、充电与断链待实测。

相关：[[reference/components/channelcastable]]、[[reference/components/channelcaster]]（仅作边界对照，本物品不挂这两组件）

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
