---
title: "熔炉破甲与嗜血状态载体（sunderarmordebuff、wathgrithr_bloodlustbuff）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查询熔炉破甲与薇格弗德嗜血三个 Prefab 的注册、联网动画和 lavaarena 事件服接线。公共脚本可核对依赖和工厂参数。实际施加者、受影响对象、战斗数值和生命周期需要事件服实现取证。"
aliases: ["sunderarmordebuff", "wathgrithr_bloodlustbuff_self", "wathgrithr_bloodlustbuff_other", "熔炉破甲", "熔炉嗜血", "熔炉战斗状态"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sunderarmordebuff.lua", "prefabs/wathgrithr_bloodlustbuff.lua", "prefabs/hammer_mjolnir.lua", "prefabs/lavaarena_heavyblade.lua", "prefabs/lavaarena_lucy.lua", "prefabs/wathgrithr.lua", "prefablist.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 熔炉破甲与嗜血状态载体（sunderarmordebuff、wathgrithr_bloodlustbuff）

## 快速判断

- 职责与适用：三项注册提供熔炉战斗状态的联网外观。破甲载体预建 `Follower` 并播 `pre`，实际削弱字段待事件端核对。两种嗜血载体选择不同动画资源与比例，均播半透明的 `in`。[破甲工厂](../../../raw/current/scripts/prefabs/sunderarmordebuff.lua#L6-L25)、[嗜血工厂](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L7-L28)
- 优先使用：核对能否复用外观时看下表。追实际命中与状态结算时，从相应的 `lavaarena_event_server/prefabs/` 事件入口继续。[事件装载](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 重要副作用：完整构造在主模拟调用事件文件的 `master_postinit`。直接生成这些注册会触及该依赖，公开工厂保留的标签和初始动画不足以完成状态接入。[破甲委托](../../../raw/current/scripts/prefabs/sunderarmordebuff.lua#L27)、[嗜血委托](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L30)
- 修改边界：当前快照保留公共脚本与事件加载器。按三个精确注册名核对简中 `STRINGS.NAMES`，均未命中。「熔炉破甲」「熔炉嗜血」是效果主题描述。

## 注册与构造

公共段均创建 Transform、AnimState 与 Network，添加 `DECOR`／`NOCLICK`，调用 `SetPristine` 后客户端返回。加载清单使用文件名分别登记 [破甲](../../../raw/current/scripts/prefablist.lua#L1256)与[嗜血](../../../raw/current/scripts/prefablist.lua#L1424)。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sunderarmordebuff` | `fn` 公共段另建 `Follower`，用 `lavaarena_sunder_armor` 作 bank/build，播放 `pre` | 主模拟调用破甲事件入口。公共段仅创建跟随器，附着目标和符号待核。破甲究竟修改护甲数值、护甲吸收率还是其他字段，也须查事件实现。[工厂与注册](../../../raw/current/scripts/prefabs/sunderarmordebuff.lua#L6-L32) |
| `wathgrithr_bloodlustbuff_self` | `MakeBuff` 使用 `lavaarena_attack_buff_effect`，比例 1.4，alpha 0.5 | 向同一嗜血事件入口传 `offset=0`。该参数的用途与本变体接受者待核。[工厂](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L7-L35)、[传参与注册](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L38-L39) |
| `wathgrithr_bloodlustbuff_other` | 同工厂使用 `lavaarena_attack_buff_effect2`，比例 1，alpha 0.5 | 向同一嗜血事件入口传 `offset=1`。该参数的用途与本变体接受者筛选待核。[工厂](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L7-L35)、[传参与注册](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L38-L39) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 依赖声明：`hammer_mjolnir`、`lavaarena_heavyblade`、`lavaarena_lucy` | 三件武器把破甲载体列入依赖 | 施加动作与命中门禁须追事件服务端 | [锤](../../../raw/current/scripts/prefabs/hammer_mjolnir.lua#L20)、[重刃](../../../raw/current/scripts/prefabs/lavaarena_heavyblade.lua#L10)、[露西](../../../raw/current/scripts/prefabs/lavaarena_lucy.lua#L23) |
| 依赖声明：`wathgrithr` | 角色的 Prefab 依赖表列出两种嗜血载体 | 角色在服务端游戏模式为 `lavaarena` 时调用熔炉角色的事件服初始化 | [依赖](../../../raw/current/scripts/prefabs/wathgrithr.lua#L20-L21)、[角色端门禁](../../../raw/current/scripts/prefabs/wathgrithr.lua#L177-L178) |
| API：`event_server_data` | 用事件名拼装路径，经引擎 `requireeventfile` 加载并缓存 | 三个载体从主模拟端调用 | [[reference/prefabs/event-weapons#forge-分诊]]；[加载器](../../../raw/current/scripts/entityscript.lua#L77-L87) |

## 常见陷阱与限制

事件加载器传给 `requireeventfile` 的路径分别为 `lavaarena_event_server/prefabs/sunderarmordebuff` 和 `lavaarena_event_server/prefabs/wathgrithr_bloodlustbuff`。本版已见公开构造和上表依赖，两条事件服实现未随快照提供。依赖线索、变体后缀和传入数字都不足以确定效果施加对象。[路径拼接](../../../raw/current/scripts/entityscript.lua#L77-L87)、[破甲委托](../../../raw/current/scripts/prefabs/sunderarmordebuff.lua#L27)、[嗜血委托](../../../raw/current/scripts/prefabs/wathgrithr_bloodlustbuff.lua#L30)

- `sunderarmordebuff` 待核实际生成点、施加装备与动作、命中及接受者条件、被修改的护甲属性与数值、重复施加、持续时间和解除。护甲数值、护甲吸收率与最终伤害是不同的取证项。
- 两种嗜血载体均待核实际生成点、施加者、触发门禁、战斗加成属性与数值、持续时间、叠加或刷新、解除与清理。还需分别核实 `self` 的接受者是否就是施加者，以及 `other` 是否涉及队友、按哪些条件选人。

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。覆盖三项注册、公共网络构造、资源与变体参数、依赖声明、主模拟委托及精确简中名称键。
- 未覆盖：熔炉事件服实现中的实际施加、效果与生命周期。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|效果与标记]]。
