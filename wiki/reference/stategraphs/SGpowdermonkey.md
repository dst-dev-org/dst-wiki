---
title: "火药猴状态图（SGpowdermonkey）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查火药猴砍击、偷取、开炮、毁船设施、划船与弃船的执行时点。"
aliases: ["SGpowdermonkey", "powdermonkey 状态图", "火药猴状态图", "火药猴开炮", "火药猴弃船"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/powdermonkey.lua", "stategraphs/SGpowdermonkey.lua", "stategraphs/commonstates.lua", "stategraph.lua", "components/combat.lua", "components/crewmember.lua", "components/boatcrew.lua", "components/piratespawner.lua", "components/inventory.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火药猴状态图（SGpowdermonkey）

## 快速判断

[[reference/prefabs/powder-monkeys|火药猴]]挂 `SGpowdermonkey`，图名为 `powdermonkey`，从 `init` 接入 `idle`。[[reference/mechanisms/ai/powdermonkeybrain|行为树]]负责挑动作与对象。图把偷取、敲毁、开箱与划船分给不同时间线，并装平台跳跃状态。大副使用[[reference/stategraphs/SGprimemate|自己的状态图]]。 [装配](../../../raw/current/scripts/prefabs/powdermonkey.lua#L313-L330) · [动作表](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L13-L32) · [跳跃与图名](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L559-L567)

文件辨析见 [[reference/stategraphs/SGpowdermonkey_test|火药猴测试状态图的挂载边界]]。

## 砍击、船炮与互动

| 入口 | 提交时点和目标 |
|---|---|
| `doattack`／`ATTACK` | 通用 `doattack` 要求有生命组件且存活。当前非 `busy` 即可进入，包括移动中。当前 `busy` 时则要求同时带 `hit` 且无 `electrocute`。入攻击态启动战斗时钟。第 14 帧查看当时的缓冲动作，若为有目标的 `ATTACK`，按其目标尝试命中并清缓冲，否则无参出手读当前战斗目标。持手部装备换动画和声音，实际伤害仍由战斗组件结算。 [事件门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1436) · [第 14 帧](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L513-L553) · [结算](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `PICKUP`、`GIVE`、锚帆操作、船炮等 | `action` 入态遇带船炮组件的缓冲目标先开 4 秒 `monkey_biz`，缺已装弹药时装石炮弹。第 6 帧若当前动作仍指船炮且猴保有炮引用，可先清炮手。随后清设施预约、尝试提交，船炮动作可直接要求目标船炮进 `shoot`。 [状态](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L107-L142) · [实际射击请求](../../../raw/current/scripts/actions.lua#L5093-L5115) |
| `HAMMER`、`EMPTY_CONTAINER`、`STEAL` | 敲毁第 17 帧先清设施预约再提交，搜箱第 15 帧、偷取第 14 帧提交。搜箱要求目标当时有 `container` 和 `workable`；动作调用可用的 `onwork`，由目标决定抖落效果。偷取交给 `thief` 分支，候选选中后仍可失败。 [敲毁与搜箱](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L145-L188) · [偷取](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L430-L449) · [两个动作](../../../raw/current/scripts/actions.lua#L812-L829) · [搜箱实现](../../../raw/current/scripts/actions.lua#L965-L973) |

普通受击状态第 1 帧尝试开 `hit` 计时器，参数从 2 到不足 4 秒。火药猴获得生或熟洞穴香蕉、海盗船被炮击后收到撤退公告，都可通过 `victory` 进入胜利态。带香蕉对象先播举物前导，撤退公告直接进后段。后段第 25 帧若有登记船与控制器，调用 `CrewCheer`。船给排程时尚未标记 `victory` 的成员各排 0.2 至不足 0.6 秒的任务，回调给仍有效的成员置标记并发 `cheer`。火药猴收到 `cheer` 转 `taunt`。本图两种事件入口均不查当前 `busy`。进食在离开 `eat` 时才尝试提交。 [香蕉触发](../../../raw/current/scripts/prefabs/powdermonkey.lua#L163-L169) · [撤退公告](../../../raw/current/scripts/components/piratespawner.lua#L75-L90) · [图端事件](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L48-L54) · [胜利与进食](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L192-L295) · [船员欢呼](../../../raw/current/scripts/components/boatcrew.lua#L70-L84) · [受击计时](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L533-L538)

## 划船、跳水和死亡

- 入 `row` 朝当前平台中心，第 7 帧直接尝试 `crewmember:Row()` 并清动作缓冲。动画队列结束再问 `Shouldrow`，仍可划时重入划船或以 10% 概率转挑衅。船员组件根据登记船的航向、目标与撤退状态推动船。 [划船](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L327-L364) · [船员门禁](../../../raw/current/scripts/components/crewmember.lua#L33-L56) · [推进](../../../raw/current/scripts/components/crewmember.lua#L93-L150)
- `ABANDON` 使其进入 `dive`，状态图本身完成跳船，不提交通用弃养动作。入态面向离开船心的方向，第 10 帧暂改碰撞并给速度 5，第 30 帧停下并溅水。离态恢复碰撞与地形移速。动画结束时脚下有视觉地面或站在平台上便进入落地后段，否则调用 `DropEverything(true)` 后直接移除。这个调用按死亡口径处理，保留 `keepondeath` 物品，主槽另跳过诅咒物品。锁在主槽的容器可尝试掉出内容，容器本身仍留在槽内。 [目的状态](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L27-L31) · [跳船](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L368-L427) · [库存筛选](../../../raw/current/scripts/components/inventory.lua#L1873-L1916) · [通用动作](../../../raw/current/scripts/actions.lua#L4220-L4236)
- 图表也自定义 `onsink`，要求仍活、当前非 drowning 且 `ShouldDrown`，随后溅水、调用同一 `DropEverything(true)` 并移除。同名通用监听和自定义并列，构造用 `pairs` 遍历并按事件名写一个槽位，只能确认最终保存一个 `onsink` 处理器。真正进死亡态时使用通用战利品处理，死亡动画完毕接尸体流程。 [同名处理器](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L40-L65) · [按名登记](../../../raw/current/scripts/stategraph.lua#L296-L304) · [死亡落物](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471) · [尸体状态](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L556-L567)

## 验证记录

- Steam build 26474873 静态核对动作表、关键帧、受击与退场。图表引用的通用冻结、电击、击退和尸体后续机制未逐帧展开，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
