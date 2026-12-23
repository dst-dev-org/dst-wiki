---
title: "尘蛾状态图（SGdustmoth）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查尘蛾进食、喷嚏蓝图、掸尘和修巢的状态切换及中断。"
aliases: [SGdustmoth, 尘蛾状态图, 尘蛾喷嚏帧, 尘蛾掸尘, 尘蛾修巢中断]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/dustmoth.lua, prefabs/dustmothden.lua, actions.lua, stategraphs/SGdustmoth.lua, stategraphs/commonstates.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 尘蛾状态图（SGdustmoth）

## 快速判断

[[reference/prefabs/dustmoth|尘蛾]]使用 `SGdustmoth`，图内名 `dustmoth`，由 `init` 进 `idle`。`PET` 和 `REPAIR` 将尘蛾带入自有掸尘和修巢状态，流程不执行这两个通用动作的结算。[挂载](../../../raw/current/scripts/prefabs/dustmoth.lua#L235-L240)、[图定义](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L547-L550)、[动作映射](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L3-L11)、[掸尘清缓冲](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L143-L161)、[修巢清缓冲](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L251-L260)

## 进食、喷嚏和掸尘

| 环节 | 状态与结算 |
|---|---|
| 拾取与进食 | `pickup` 第 16 帧提交缓冲动作，动画完清卡住累计。`eat` 第 5 帧只播声音，动画结束才清累计、提交 `EAT` 并进空闲。通用 `EAT` 由食物和执行者组件决定能否实际吃下。[拾取](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L381-L404)、[进食](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L409-L431)、[通用结算](../../../raw/current/scripts/actions.lua#L799-L810) |
| 喷嚏 | 有蓝图请求时，`idle` 先清实体标志再切 `sneeze`。第 36 帧清这次状态里的请求并尝试发放，提前离态可失去这次机会。喷嚏播完，如果缓冲动作仍有有效目标就转 `dustoff_pre`，该步骤不挑动作名。无目标则回空闲。[空闲消费](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L64-L72)、[时间线与后备](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L105-L135) |
| 掸尘 | `dustoff_pre` 初次入态有 20% 机会先喷嚏，这种喷嚏未携带蓝图请求。不走喷嚏时须缓冲目标有效且仍带 `dustable`。立即去掉标签，并在目标上排 60 至不足 90 秒后恢复，随后清缓冲、开始自身 4 至不足 10 秒的掸尘冷却。目标检查失败则清缓冲回空闲。动画通过后进入掸尘循环。[喷嚏常量](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L37-L43)、[掸尘前摇](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L139-L168)、[冷却任务](../../../raw/current/scripts/prefabs/dustmoth.lua#L74-L85)、[时长](../../../raw/current/scripts/tuning.lua#L5746-L5749)、[时段](../../../raw/current/scripts/tuning.lua#L19-L20) |

## 修巢与退场

- `repair_den_pre` 记录入态位置。动画结束时确认缓冲目标还有效才清缓冲并传目标和记录点给循环，否则去收尾。循环入态仍须蓄能，且目标提供修复入口时才调用巢的方法。它监听巢移除和修复完成。巢仍有效时，尘蛾水平偏离记录点严格超过 1.5 就去收尾。[前摇与循环](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L233-L309)、[完成事件](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L348-L350)
- 离开修巢循环时，巢还有效且提供暂停接口，就调用它暂停工时并忘记修复者。完成计时前的中断保留巢上剩余工时。通用死亡入态处理掉落，符合留尸门禁时再消费尸体动画回调。[离态清理](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L311-L326)、[累计工时](../../../raw/current/scripts/prefabs/dustmothden.lua#L25-L49)、[死亡接线](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L515-L540)、[死亡结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
