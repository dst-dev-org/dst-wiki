---
title: "小丑状态图"
created: 2026-12-12
updated: 2026-12-20
type: stategraph
summary: "查小丑招呼玩家的距离、冷却与奖励说话入口。"
aliases: [SGbalatro_machine, 小丑招呼冷却]
tags: [mechanism, state-machine, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGbalatro_machine.lua, prefabs/balatro_machine.lua, entityscript.lua, simutil.lua, components/timer.lua, components/talker.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 小丑状态图

## 快速判断

- 职责与适用：[[reference/prefabs/balatro_machine|小丑]] 的 `SGbalatro_machine` 从 `idle` 开始，处理机器待机与说话动画。[注册](../../../raw/current/scripts/prefabs/balatro_machine.lua#L752) · [图入口](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L57)
- 优先使用：查自动招呼从 `idle.ontimeout` 入手，查牌局反馈从宿主直接转 `talk` 的调用入手。[招呼](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L16-L29) · [牌奖励](../../../raw/current/scripts/prefabs/balatro_machine.lua#L131-L135)
- 重要副作用：符合条件时先开 20 秒 `beckon` 计时器，再转态并发起台词。[顺序](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L23-L27) · [计时](../../../raw/current/scripts/components/timer.lua#L27-L47)
- 修改边界：两端准备 `talker` 的聊天数据，远端在挂图前返回。主模拟挂图后才加 `timer`，初次进 `idle` 只排超时。[分端](../../../raw/current/scripts/prefabs/balatro_machine.lua#L708-L743) · [入态](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L10-L13)

## 关键流程

### 自动招呼与奖励说话

1. `idle` 每次入态播放待机并设 3–6 秒随机整数超时。到期若 `rewarding` 为真，直接重入。这个标记在玩家激活机器时已经置真。[待机](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L10-L20) · [激活](../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L225)
2. 其余情况取最近的可见存活玩家，要求水平距离平方严格小于 64 且 `beckon` 不存在。失败重入待机，成功转 `talk` 后调用 `Chatter`，从 `JIMBO_BECKON` 随机选序号。[选人](../../../raw/current/scripts/entityscript.lua#L1457-L1459) · [筛选](../../../raw/current/scripts/simutil.lua#L64-L84) · [距离](../../../raw/current/scripts/entityscript.lua#L1433-L1436) · [触发](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L23-L29) · [主模拟写值](../../../raw/current/scripts/components/talker.lua#L105-L122)
3. `talk` 随机播放 `talk1` 至 `talk3` 之一并发声，状态内 `animover` 返回待机。没有按帧发奖或离态清除 `beckon` 的回调。`DoDelayedRewards` 会直接转 `talk`，按奖励条目开关另行排程或提示无奖，绕开自动招呼检查。[说话](../../../raw/current/scripts/stategraphs/SGbalatro_machine.lua#L39-L49) · [奖励路径](../../../raw/current/scripts/prefabs/balatro_machine.lua#L172-L191)

## 验证记录

- Steam build 26797476 核对主模拟接线、招呼筛选、冷却和两种说话入口。
- 未覆盖具体牌局计分与客户端台词呈现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/structures-and-environment-index|设施、环境与仪表状态图]]。
