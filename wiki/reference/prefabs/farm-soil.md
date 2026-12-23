---
title: "耕种土堆与农田杂物（farm_soil、farm_soil_debris）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "区分锄地或钻孔生成的土堆、采挖留下的破土，以及犁地成功或犁地草产生的农田杂物。核对栽种门禁、耕地机存档引用、挖除掉落与作物压力。"
aliases: ["farm_soil", "farm_soil_debris", "耕种土堆", "锄地土堆", "破土", "农田杂物", "农田碎屑", "挖除农田杂物", "犁地草产生杂物"]
tags: [prefab, actions, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/farm_soil.lua, prefabs/farm_soil_debris.lua, components/farmtiller.lua, components/map.lua, componentactions.lua, actions.lua, components/farmplantable.lua, prefabs/farm_plow.lua, components/terraformer.lua, prefabs/farm_plants.lua, prefabs/weed_plants.lua, prefabs/weed_defs.lua, components/lootdropper.lua, componentutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 耕种土堆与农田杂物（farm_soil、farm_soil_debris）

## 快速判断

- 锄地、耕地机钻孔，以及农田上采摘作物或挖除杂草时，会经过不同入口生成 `farm_soil`。它是栽种动作的目标，破土变体保留 `soil`，由 `NOCLICK` 抑制普通种子的动作提示。可栽种地皮由 `WORLD_TILES.FARMING_SOIL` 表示。[锄地](../../../raw/current/scripts/components/farmtiller.lua#L5-L15)、[钻孔](../../../raw/current/scripts/prefabs/farm_plow.lua#L119-L128)、[作物采摘](../../../raw/current/scripts/prefabs/farm_plants.lua#L287-L293)、[杂草挖除](../../../raw/current/scripts/prefabs/weed_plants.lua#L60-L72)、[土堆动作](../../../raw/current/scripts/componentactions.lua#L1244-L1247)、[地皮判断](../../../raw/current/scripts/components/map.lua#L185-L187)
- 耕地机犁地成功和成熟犁地草的定时回调可以生成 `farm_soil_debris`（农田杂物）。杂物可挖除并尝试掉落一个物品，也计入附近作物的 `killjoys` 压力候选。[机器生成](../../../raw/current/scripts/prefabs/farm_plow.lua#L81-L94)、[杂草生成](../../../raw/current/scripts/prefabs/weed_defs.lua#L142-L169)、[掉落](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L15-L36)、[压力计数](../../../raw/current/scripts/prefabs/farm_plants.lua#L169-L176)

## 注册与构造

| 注册名 | 工厂与端分界 | 主要表现与证据 |
|---|---|---|
| `farm_soil` | `fn` 创建 Transform、AnimState、Network，设 `soil`、鼠标穿透和显示名；主模拟接 `breaksoil`／`collapsesoil`、犁地绑定与存读档 | `farm_soil` bank/build。公共构造播 `till_rise`，主模拟再排入 `till_idle`。视觉部署半径 0.5，物理半径覆盖值取 `FARM_PLANT_PHYSICS_RADIUS`。[工厂](../../../raw/current/scripts/prefabs/farm_soil.lua#L104-L140)、[注册](../../../raw/current/scripts/prefabs/farm_soil.lua#L145)、[半径](../../../raw/current/scripts/tuning.lua#L5777-L5780) |
| `farm_soil_debris` | `fn` 创建 Transform、AnimState、Network、`farm_debris`／`farm_plant_killjoy`。主模拟抽 `f1`～`f4`，挂 `inspectable`、`workable`、`lootdropper` | 用 `farm_soil_debris` bank/build，并取 `farm_soil` 的 `soil01`。简中 `NAMES.FARM_SOIL_DEBRIS` 为「农田杂物」。[工厂](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L61-L99)、[注册](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L104)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L345394-L345397) |

## 土堆

### 生成、栽种与破土

| 入口 | 前提与结果 |
|---|---|
| 园艺锄 `farmtiller:Till` | `CanTillSoilAtPoint(..., false)` 要求农田地皮及净空；成功时先 `CollapseSoilAtPoint`，再生成新土堆。[Till](../../../raw/current/scripts/components/farmtiller.lua#L5-L15)、[门禁](../../../raw/current/scripts/components/map.lua#L185-L212) |
| 耕地机 `dirt_anim` | 钻孔时抽取偏移，越过 0.75 半径且 `CanTillSoilAtPoint(..., true)` 通过才清点位、生成土堆并调用 `SetPlowing`。此选项允许可种植陆地，因而可早于地皮换成农田。[钻孔回调](../../../raw/current/scripts/prefabs/farm_plow.lua#L104-L128)、[地皮门禁](../../../raw/current/scripts/components/map.lua#L166-L175)、[锄地门禁](../../../raw/current/scripts/components/map.lua#L209-L212) |
| 作物 `OnPicked`、杂草 `dig_up` | 当位置仍是农田地皮时，在原坐标生成土堆并立刻推 `breaksoil`。[作物采摘](../../../raw/current/scripts/prefabs/farm_plants.lua#L287-L293)、[杂草挖除](../../../raw/current/scripts/prefabs/weed_plants.lua#L60-L72) |
| 有 `farmplantable` 的种子对土堆使用 `PLANTSOIL` | 动作收集检查 `soil` 且无 `NOCLICK`；执行动作与 `farmplantable:Plant` 各自检查 `soil`。解析出作物注册名后，组件先移除土堆，在原位生成作物并推 `on_planted`，随后移除已取出的种子。[动作收集](../../../raw/current/scripts/componentactions.lua#L1244-L1247)、[动作执行](../../../raw/current/scripts/actions.lua#L4735-L4752)、[栽种](../../../raw/current/scripts/components/farmplantable.lua#L7-L29) |

`CollapseSoilAtPoint` 在锄地间距内查 `soil` 实体，以源码的 `距离平方 < till_spacing × 0.5` 分配 `collapsesoil` 或 `breaksoil`。`breaksoil` 增加 `NOCLICK`／`NOBLOCK`、切 `collapse` → `collapse_idle` 并调背景层，保留 `soil` 和已有耕地机绑定。`collapsesoil` 先解绑，再摘 `soil`、停止保存，按是否已有 `NOBLOCK` 播 `collapse_remove` 或 `till_remove`，于 `animover` 移除。[范围判断](../../../raw/current/scripts/components/map.lua#L177-L183)、[事件实现](../../../raw/current/scripts/prefabs/farm_soil.lua#L22-L57)

### 耕地机绑定与读档

- `SetPlowing` 取消旧监听，向当前耕地机登记 `onremove` 与 `finishplowing`，并加 `NOCLICK`。`finishplowing` 取消两条监听，有 `NOBLOCK` 的破土仍不可点，其余土堆摘 `NOCLICK`。犁地成功和失败都可能经 `Finished` 发此事件。钻孔中被锤拆直接移除耕地机，仍绑定的土堆则走 `OnCollapse`。[绑定](../../../raw/current/scripts/prefabs/farm_soil.lua#L33-L74)、[锤拆](../../../raw/current/scripts/prefabs/farm_plow.lua#L28-L40)、[完成](../../../raw/current/scripts/prefabs/farm_plow.lua#L48-L68)、[成功路径](../../../raw/current/scripts/prefabs/farm_plow.lua#L81-L102)、[失败路径](../../../raw/current/scripts/prefabs/farm_plow.lua#L155-L165)
- `OnSave` 以 `NOBLOCK` 记 `broken`，有绑定时另保存耕地机 GUID 并返回该引用。`OnLoad` 恢复 `collapse_idle` 或 `till_idle`；`OnLoadPostPass` 仅对有旧 GUID 的存档追踪 `ents[GUID]`，找到则重新绑定，缺引用则走塌陷。已经走 `OnCollapse` 的实体停止保存。[存读档](../../../raw/current/scripts/prefabs/farm_soil.lua#L43-L55)、[引用恢复](../../../raw/current/scripts/prefabs/farm_soil.lua#L76-L102)

## 农田杂物

- **产生。** 耕地机 `Terraform` 通过门禁并换地皮后，`OnTerraform` 抽 2～4 次。距本轮已用落点小于 1 的抽取跳过，其余先处理附近土堆再生成杂物。成株犁地草启用 `make_debris`，相邻杂物数小于 5 时，在农田上最多抽 10 次找半径 0.5 内无实体的位置，成功最多生成一个。每次计时回调结束重排 0.75～1 天；离开成株阶段停止计时。[换地皮](../../../raw/current/scripts/components/terraformer.lua#L12-L29)、[机器抽点](../../../raw/current/scripts/prefabs/farm_plow.lua#L70-L94)、[杂草抽点](../../../raw/current/scripts/prefabs/weed_defs.lua#L142-L170)、[机器次数](../../../raw/current/scripts/tuning.lua#L5785-L5786)、[杂草常量](../../../raw/current/scripts/tuning.lua#L5847-L5849)
- **挖除与压力。** `workable` 配置 `DIG`、1 点工作量；完成先放 `dirt_puff`、移除杂物，再以 `TryLuckRoll` 按工作者和基础 25% 掷骰。命中后才按 `twigs:40`、`rocks:25`、`flint:20`、`nitre:10`、`goldnugget:5` 抽一个，由 `lootdropper:SpawnLootPrefab` 生成。作物按半径内 `farm_plant_killjoy` 的总数与自身容忍值比较，超出才记该压力。[配置](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L83-L92)、[挖除](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L13-L37)、[概率常量](../../../raw/current/scripts/tuning.lua#L5800)、[运气公式入口](../../../raw/current/scripts/componentutil.lua#L2237-L2250)、[产物生成](../../../raw/current/scripts/components/lootdropper.lua#L382-L409)、[压力条件](../../../raw/current/scripts/prefabs/farm_plants.lua#L169-L176)、[压力结算](../../../raw/current/scripts/prefabs/farm_plants.lua#L223-L227)
- **出现与读档。** 工厂开头隐藏实体；非 `POPULATING` 才安排零延迟 `OnSpawnIn` 显示并播对应的 `_pre` 再接常态。存档写 `anim`，读档有 `anim` 时直接播常态、显示并取消可能存在的入场任务。Lua 读档函数对缺少 `anim` 的 `POPULATING` 记录未提供补显示分支。[入场与保存](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L39-L59)、[初始化与调度](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L61-L99)

## 关联机制导航

| 类型／对象 | 用途与条件 | Wiki／源码入口及证据 |
|---|---|---|
| 动作／显示名：`PLANTSOIL` | 土堆鼠标左右键都无该动作时允许穿透；显示名在控制器连接时拼本地键位名与「栽种」，其余返回空串 | [显示实现](../../../raw/current/scripts/prefabs/farm_soil.lua#L6-L20)、[动作简中](../../../raw/current/scripts/languages/chinese_s.po#L1559-L1562) |
| 上游：园艺锄、耕地机与犁地草 | 锄地产土堆，钻孔中产绑定土堆，成功犁地或杂草定时产农田杂物 | [[reference/prefabs/farm-hoe#关联机制导航]]、[[reference/prefabs/farm-plow#关联机制导航]]、[[reference/prefabs/weeds#关联机制导航]] |
| 组件：`farmtiller`／`farmplantable` | 前者挂在锄头，后者在种子侧，分别生成土堆与替换土堆 | [[reference/components/farmtiller#关键接口]]、[[reference/components/farmplantable#关键接口]] |
| 组件：`inspectable`／`workable`／`lootdropper` | 杂物主模拟挂载，负责查看、挖除和掷骰后的战利品生成 | [挂载](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L83-L92) |
| 关联 Prefab：`dirt_puff` | `farm_soil_debris` 挖除完成时在原坐标生成 | [挖除回调](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L28-L36) |

## 常见陷阱与限制

- `NOCLICK` 限制的是普通种子的动作收集。直接调用 `farmplantable:Plant` 时，调用方须自行处理犁地中或破土状态，组件依然接受带 `soil` 的目标。[动作收集](../../../raw/current/scripts/componentactions.lua#L1244-L1247)、[组件判断](../../../raw/current/scripts/components/farmplantable.lua#L7-L17)
- `farm_soil_debris` 使用 `farm_soil` 的 `soil01` 美术符号。清理代码须认准角色，按 `soil` 发事件的 `CollapseSoilAtPoint` 会处理土堆，杂物由自己的 `DIG` 回调移除。[土堆过滤](../../../raw/current/scripts/components/map.lua#L177-L183)、[杂物标签和工作量](../../../raw/current/scripts/prefabs/farm_soil_debris.lua#L68-L92)

## 验证记录

- 源码审阅：2026-11-28，Steam build 26797476。核验两注册、生成条件、栽种门禁、犁地绑定与失联、杂物读档、挖除结算及压力消费者。
- 未覆盖：引擎移除后的战利品实测落点、异常存档及模组自定义生成。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮（暂行索引）]]。
