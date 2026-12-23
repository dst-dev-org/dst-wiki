---
title: "饼干切割机状态图（SGcookiecutter）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查饼干切割机的跳咬、上船钻孔、第 3 帧中漏、受击反咬、沉没及离场时序。"
aliases: ["SGcookiecutter", "饼干切割机状态图", "切割机跳船帧", "饼干切割机钻孔帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cookiecutter.lua", "stategraphs/SGcookiecutter.lua", "components/cookiecutterdrill.lua", "components/childspawner.lua", "components/combat.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 饼干切割机状态图（SGcookiecutter）

## 快速判断

[[reference/prefabs/cookiecutter|饼干切割机]]实装 `SGcookiecutter`，内部图名 `cookiecutter`，初态 `resurface`。`EAT` 是唯一缓冲动作映射，和[[reference/mechanisms/ai/cookiecutterbrain|行为树]]的登船请求汇到跳跃前摇。水陆演出以图记忆的 `in_water` 为准，普通走路和跳水后段也会写该标志。 [实装](../../../raw/current/scripts/prefabs/cookiecutter.lua#L204-L208) · [动作](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L3-L6) · [水陆记忆](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L101-L116) · [图定义](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L737)

## 跳跃与咬击

- 吃食缓冲读取目标当时的位置作为跳跃点，登船分支直接给船当前位置。入 `jump_pre` 面向记录点，第 10 帧溅水，播完把相距长度加不足 1 的随机量作为跳跃态的速度参数。跳跃第 15 帧绕自身查半径 1.5 的范围攻击，排同类、`INLIMBO`、不可攻击、飞行和指定暗影标签，仍经通用战斗目标门禁。两条碰撞／马达的计时写成 12、14 秒；跳跃通常在动画结束转场，离态立即清马达速度、恢复碰撞并清余下缓冲。 [前摇](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L401-L439) · [跳跃](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L442-L497) · [排除标签](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L118-L120) · [范围结算](../../../raw/current/scripts/components/combat.lua#L1325-L1336) · [半径](../../../raw/current/scripts/tuning.lua#L4106-L4112)
- 跳跃动画结束时有当前平台就走登船后段，未提交 `EAT`；离态清残余缓冲。没有当前平台才尝试提交当时的缓冲，再切回水后段。吃食执行另查当时的食物和食性组件。 [接船、提交与清理](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L476-L496) · [吃食动作](../../../raw/current/scripts/actions.lua#L799-L809)

## 钻孔、反击和收尾

| 入口 | 实际状态与结算 |
|---|---|
| 登船后段 | 入 `jump_pst_boat` 把进度归零，正常播完进 `drill`。电击入口若从该态切出，也先写入用于离态的未中断标志，使其仍保留船态记忆。 [电击入口](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L14-L33) · [登船](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L521-L545) |
| 钻孔循环 | `drill` 入态用**择定的木目标**检查仍有效且带船标签，成立才启动累积。失败直接进后摇。持续更新只问进度是否达标。离态停计时、声效和木屑／草或海带特效任务，保留未完成的进度。模拟休眠也会停掉组件更新，唤醒本身没有组件续钻回调。 [钻孔门、效果与退出](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L548-L607) · [组件进度](../../../raw/current/scripts/components/cookiecutterdrill.lua#L14-L33) |
| 钻孔后摇 | `drill_pst` 第 3 帧先写进食时间，再调用 `FinishDrilling`。该方法不重查进度阈值，清进度后只利用当时脚下的平台派中漏事件。`onsink` 要求存活且当前没有 `jumping`、`drilling_pst`、`electrocute` 状态标签。通过后，带 `drilling` 就进后摇，包括登船后段 `jump_pst_boat` 与反咬 `drill_hit`，无该标签就即刻切到 `gohome`。钻孔入态发现目标不合格也可提早进后摇。后摇播完隐藏，超时为动画长度再加 1 至不足 1.5 秒，转带迁位参数的出水状态，离态重新显示。 [沉船事件](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L50-L58) · [登船后段标签](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L521-L522) · [钻孔入态](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L549-L563) · [反咬标签](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L657-L658) · [钻孔后摇](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L611-L654) · [组件结算](../../../raw/current/scripts/components/cookiecutterdrill.lua#L35-L50) |
| 受击与反击 | 图端先试电击，普通反应要非 busy。水中停步并强制脑评估，非水态进 `drill_hit`，第 25 帧按半径 2.5 查范围伤害，动画队列播完重进钻孔。电击结束按回巢标记、水态记忆分别回巢、待机或回钻孔。 [受击分派](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L22-L49) · [反咬](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L657-L690) · [半径](../../../raw/current/scripts/tuning.lua#L4106-L4110) · [电击结束](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L706-L734) |

- 躲避的 `run_start`、`run`、`run_stop` 都入态加 `NOCLICK` 并对活体置无敌、离态还原。停跑第 9 帧回空闲，并有动画结束的后备。 [无敌写入](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L8-L12) · [跑态](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L316-L399)
- 带迁位参数的出水态入场时分三次查找远离平台的可游落点。都失败便立即调用 `DoReturnHome`，无需切到 `gohome` 等离开动画。有巢组件但名册不匹配时，本体可继续出水，第 9 帧清不可点及保护标签，动画结束进空闲。普通 `gohome` 则等离开动画结束才调用同一回收方法。死亡按水态记忆二选一，两态入场都调用掉落表。 [出水和归巢](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L139-L208) · [本体回收与移除](../../../raw/current/scripts/prefabs/cookiecutter.lua#L43-L50) · [在册门](../../../raw/current/scripts/components/childspawner.lua#L701-L715) · [死亡分派](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L68-L74) · [两种死亡](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L211-L252)

## 验证记录

- Steam build 26474873 静态核对跳船、钻孔和退场的关键时间线。未运行游戏，未采样船体碰撞和多事件打断。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
