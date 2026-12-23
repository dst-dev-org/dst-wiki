---
title: "小触手状态图（SGtentacle_arm）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查小触手的出土门禁、两次抽打、普通缩回和彻底退场。"
aliases: ["SGtentacle_arm", "小触手状态图", "小触手出土", "小触手完全退场"]
tags: [mechanism, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/tentacle_arm.lua, prefabs/tentacle_pillar.lua, stategraphs/SGtentacle_arm.lua, stategraphs/commonstates.lua, components/combat.lua, components/health.lua, util.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 小触手状态图（SGtentacle_arm）

## 快速判断

[[reference/prefabs/tentacle-creatures|小触手]]主模拟实装 `SGtentacle_arm`，初态 `idle`。图内名虽和[[reference/stategraphs/SGtentacle|普通触手]]同为 `tentacle`，装配文件和接收事件各自独立。实体 `retracted` 是接近回调设置的标志，状态图的 `retracted`、`emerged` 标签则反映当前所处状态。 [工厂接入](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L163-L178) · [设标志](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L33-L45) · [状态门禁](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L32-L53) · [两种空闲标签](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L59-L91) · [内部图名](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L255)

## 出土与连击

- 缩回后的 `idle` 播地下探头循环并排 29 至不足 31 秒的自退场事件。`idle` 离态取消它。入态另排一次短延时复查组件的 `IsPlayerClose()`，可请求出土。直接 `emerge` 事件只在带 `retracted` 状态标签时切 `emerge`。 [入态和离态任务](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L59-L83) · [随机量](../../../raw/current/scripts/util.lua#L547-L549) · [出土门禁](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L32-L38)
- `emerge`、`attack_idle` 和 `attack` 各自在动画播完时依次按 `retreat`、`retracted`、有战斗目标来选完全退场、普通缩回、抽打，均无则进露出待机 `attack_idle`。单独收到 `newcombattarget` 时，有目标且处在 `attack_idle` 可直接进抽打，此事件不走上述动画收尾顺序。 [新目标](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L23-L28) · [露出和待机收尾](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L85-L128) · [攻击收尾](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L155-L166)
- 每次进入 `attack` 都调用 `StartAttack` 重置攻击冷却。第 7、17 帧分别无参 `DoAttack()`，读取当时的战斗目标并检查命中。第 18 帧撤 `attack` 标签。全局受击事件先查存活、再试电击。普通分支拦 `hit` 和 `attack`，没有 `busy` 门禁，所以 `retract` 或 `full_retreat` 播完前都可切 `hit`。`hit` 和电击收尾进入 `attack_idle`，随后由其动画收尾再读退场标志。解除冻结走共用的 `hit`。 [入态和攻击帧](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L130-L153) · [战斗冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [取战斗目标](../../../raw/current/scripts/components/combat.lua#L1120-L1153) · [命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1092) · [受击事件](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L14-L22) · [普通缩回标签](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L168-L170) · [完全退场标签](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L205-L208) · [恢复状态](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L228-L253) · [待机收尾](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L85-L103) · [解冻](../../../raw/current/scripts/stategraphs/commonstates.lua#L1271-L1273)

## 普通缩回、彻底退场与死亡

| 入口 | 收尾 |
|---|---|
| `retract` | 事件在带 `emerged` 标签时可切态，也可由其他动画收尾切入。留在 `retract` 播完时，若已有 `retreat` 则直接移除，否则按此时实体 `retracted` 回地下待机或再次出土。 [事件](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L39-L45) · [收招](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L168-L188) |
| `full_retreat` | 柱清扫或死亡、以及小触手地下待机到时都可送完全退场事件。休眠臂在实体回调直接移除，醒着先记 `retreat`。图侧只有地下待机或露出待机能立即切完全退场，其他状态可在各自收尾消费标志。留在 `full_retreat` 等动画队列播完，才由该状态移除。已标记退场的臂若进入休眠，另排 1 秒后移除，唤醒取消该任务。 [柱端命令](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L29-L47) · [同步接收与休眠任务](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L47-L65) · [图侧事件](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L46-L52) · [完全退场态](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L205-L226) |
| `death` | 实体死亡使父柱取消登记，图侧只播死亡表现，无战利品调用。生命组件处理普通死亡的延时淡出。 [父柱监听](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L49-L54) · [死亡事件](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L29-L31) · [死亡态](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L190-L203) · [淡出任务](../../../raw/current/scripts/components/health.lua#L584-L610) |

## 验证记录

- Steam build 26474873 静态核对实体标志、动画收尾、攻击执行与父柱退场事件。未运行近远接近切换，也未测量帧与任务遇到休眠时的实机时间。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
