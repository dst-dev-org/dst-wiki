---
title: "活体伯尼状态图"
created: 2026-12-12
updated: "2026-12-20"
type: stategraph
summary: "查伯尼起身朝向、嘲讽解除忙碌的时点与退回装备态。"
aliases: [SGbernie, 伯尼嘲讽帧, 伯尼退场]
tags: [mechanism, state-machine, ai, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGbernie.lua, prefabs/bernie_active.lua, prefabs/bernie_big.lua, brains/berniebrain.lua, stategraphs/commonstates.lua, components/timer.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 活体伯尼状态图

## 快速判断

- 职责与适用：[[reference/prefabs/character-gear-extra|伯尼]] 的 `bernie_active` 主模拟挂 `SGbernie`，从 `activate` 起步。远端在装图前返回。`bernie_big` 另挂 `SGberniebig`。[分端与装配](../../../raw/current/scripts/prefabs/bernie_active.lua#L143-L169) · [注册](../../../raw/current/scripts/prefabs/bernie_active.lua#L179) · [图入口](../../../raw/current/scripts/stategraphs/SGbernie.lua#L231) · [大型态](../../../raw/current/scripts/prefabs/bernie_big.lua#L708)
- 优先使用：查嘲讽改目标看 Brain，查可被普通受击打断的时点看 `taunt` 第 20 帧。[改目标](../../../raw/current/scripts/brains/berniebrain.lua#L43-L55) · [解忙](../../../raw/current/scripts/stategraphs/SGbernie.lua#L65-L87)
- 重要副作用：`death` 与 `deactivate` 动画完成后都请求 `GoInactive`。[死亡](../../../raw/current/scripts/stategraphs/SGbernie.lua#L121-L143) · [停用](../../../raw/current/scripts/stategraphs/SGbernie.lua#L179-L205)
- 修改边界：`deactivating` 阻止全图死亡事件再次切入死亡态，`busy` 本身不阻止此事件。[事件表](../../../raw/current/scripts/stategraphs/SGbernie.lua#L5-L10)

## 关键流程

### 起身、朝向与行走

`activate` 停步并关闭朝向，第 5 帧播起身声。动画完成时写 `statemem.nodir` 再转 `idle_nodir`，保留无朝向效果。若提前离态，退出回调恢复四向。`idle_nodir` 到 0.5 秒时承接当前动画时间换回 `idle_loop`、恢复四向，提前退出也恢复。两种待机都带 `idle/canrotate`，按动画长度超时回 `idle`。[起身](../../../raw/current/scripts/stategraphs/SGbernie.lua#L147-L174) · [两种待机](../../../raw/current/scripts/stategraphs/SGbernie.lua#L17-L60)

`locomote` 采用只走不跑的通用分派。待机要求前进时入 `walk_start`，开始动画结束接 `walk`，停止意图切 `walk_stop`。步行循环第 10、30 帧和收步第 3 帧调用脚步与行走音效。[分派](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405) · [步态](../../../raw/current/scripts/stategraphs/commonstates.lua#L668-L757) · [时间线](../../../raw/current/scripts/stategraphs/SGbernie.lua#L209-L229)

### 嘲讽与受击

Brain 要求非忙碌且不存在 `taunt_cd` 才找目标。它先对合格对象调用 `SetTarget`，至少执行过一次才进 `taunt`。入态停步、开 4 秒计时器。第 3、12、21、30 帧播嘲讽声，第 20 帧移除 `busy`，动画完成才回待机。冷却与忙碌是两道独立检查。[行为门禁](../../../raw/current/scripts/brains/berniebrain.lua#L148-L158) · [计时](../../../raw/current/scripts/components/timer.lua#L27-L47) · [动作](../../../raw/current/scripts/stategraphs/SGbernie.lua#L65-L95)

通用 `attacked` 处理要求存活，先尝试电击。没有转电击且受击恢复门禁放行时，非忙碌或带 `caninterrupt/frozen` 之一才切 `hit`。本图 `hit` 停步并保持忙碌，动画完成回待机。[通用受击](../../../raw/current/scripts/stategraphs/commonstates.lua#L299-L319) · [受击态](../../../raw/current/scripts/stategraphs/SGbernie.lua#L101-L115)

### 死亡与停用

Brain 的无领袖分支要求非忙碌，转 `deactivate` 后第 5 帧播坐下声。它与 `death` 都停步、关闭朝向，在 `animover` 且 `AnimDone()` 时请求转换，若离态则恢复四向。宿主成功生成 `bernie_inactive` 才把生命比例转为燃料比例、转交仍存在的 `transform_cd` 并移除原实体。[无领袖](../../../raw/current/scripts/brains/berniebrain.lua#L160-L166) · [转换](../../../raw/current/scripts/prefabs/bernie_active.lua#L19-L36)

## 验证记录

- Steam build 26797476 核对活体绑定、朝向恢复、步态、嘲讽和两种停用路径。
- 未覆盖大型态战斗及拾取换装的完整库存流程。
- 未运行游戏。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 stategraphs/commonstates.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 3 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
