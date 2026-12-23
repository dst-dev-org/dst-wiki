---
title: "波莉·罗杰与咸狗状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "对照波莉的滑翔飞走、咸狗出场返还、两型拾物交付的执行帧与抖盐动画的结算。"
aliases: ["SGpolly_rogers", "SGsalty_dog", "波莉状态图", "咸狗状态图", "咸狗抖盐帧", "波莉拾物帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/polly_rogers.lua, prefabs/hats.lua, stategraphs/SGpolly_rogers.lua, stategraphs/SGsalty_dog.lua, stategraphs/commonstates.lua, stategraph.lua, entityscript.lua, bufferedaction.lua, actions.lua, constants.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 波莉·罗杰与咸狗状态图

## 快速判断

[[reference/prefabs/polly_rogers|波莉·罗杰与咸狗]]共用行为树，各自挂不同的状态图。波莉初始化的活体分支进 `glide`，咸狗的初态是 `summon`。带物、交付与退场各有自己的时间点。 [波莉装配](../../../raw/current/scripts/prefabs/polly_rogers.lua#L106-L118) · [咸狗装配](../../../raw/current/scripts/prefabs/polly_rogers.lua#L231-L247) · [波莉图名和初态](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L626-L629) · [共用初始态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2918) · [咸狗初态](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L480)

## 拾物和交付的提交点

| 动作 | 波莉·罗杰 | 咸狗 |
|---|---|---|
| `PICKUP`／`CHECKTRAP` | 进 `take` 后第 7 帧提交。 [映射](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L3-L10) · [时点](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L86-L108) | `pickup` 从动画第 6 帧起播，入态读缓冲供瞄向和移动。状态起点后 15 帧（`21−6`）读取**当时**的缓冲目标，有效且水平距离不超过 1.75 才尝试提交。 [映射](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L4-L11) · [扑与执行门禁](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L231-L318) |
| `GIVE`／`GIVEALLTOPLAYER`／`DROP` | `give` 入态后第 4 帧提交。 [时点](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L110-L132) | `give` 入态后第 10 帧提交。离态仅在实体缓冲仍等于入态所记缓冲时清它。 [时点和离态](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L377-L409) |

- 咸狗扑物移动阶段若发现缓冲被换，按无目标处理并清当前缓冲。提交帧重新读目标，缺目标、引用失效或超距都会写 `missed`，只据该标志选失败或成功动画。调用提交仍要过通用动作校验，回演出成功动画不证明进了库存。两型 `PerformBufferedAction()` 实际执行实体上的缓冲，`GetBufferedAction()` 在该字段空时还可返回移动组件的缓冲。 [扑物逻辑](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L243-L318) · [读取与执行](../../../raw/current/scripts/entityscript.lua#L1687-L1724) · [动作校验](../../../raw/current/scripts/bufferedaction.lua#L22-L46) · [玩家接物执行](../../../raw/current/scripts/actions.lua#L2376-L2396)

## 波莉的落地演出和飞走

- `glide` 隐去点击并暂禁拾物，落到高度不超过 0.5 时归零高度、播落地并转 `idle_ground`，离开滑翔恢复拾物资格。地面待机每 1 至不足 2 秒可续待机、换姿势、啄、跳或叫。 [滑翔与落地](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L397-L443) · [地面随机](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L134-L167)
- 活体收到 `flyaway` 时若正在电击或击退，先记图级待飞，电击正常结束或击退回调可续作。`flyaway` 入态停止移动、清缓冲、关拾物并掉出库存。两秒时读取实体 `flyaway` 标志。仍标记且有帽则请求回帽，无帽则移除。标志已清则折回滑翔。重戴切换的旗标读取帽端。 [事件门](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L28-L36) · [起飞和两秒分流](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L333-L395) · [电击排队](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L560-L573) · [击退排队](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L585-L609) · [帽端改标志](../../../raw/current/scripts/prefabs/hats.lua#L2493-L2509) · [重戴](../../../raw/current/scripts/prefabs/hats.lua#L2517-L2534)

## 咸狗的召回与抖盐

- `summon` 先喷水花、隐藏，第三帧显形并开始跳跃，离态设 `readytogather`。`desummon` 入态禁拾物并掉库存。第六帧（入态后 0.2 秒）有帽且已记 `queueresummon` 才重走 `summon`，并尝试按帽重新定位。咸狗帽正常重戴的装备任务要等 0.7 秒，在常规时序下晚于该检查。有帽但未及时排队就请求回帽，无帽则移除。没有帽的 `desummon` 也可在离态直接删除。 [出场](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L149-L185) · [撤走](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L187-L229) · [帽端写入](../../../raw/current/scripts/prefabs/hats.lua#L2517-L2534) · [装备延时](../../../raw/current/scripts/prefabs/hats.lua#L2675) · [帧时长](../../../raw/current/scripts/constants.lua#L16)
- `saltshake` 事件检查图未忙碌，状态自身直接播可爱动作并停下。第 10、15、19、22、25、30 帧分别以 20%、50%、80%、60%、50%、40% 的概率尝试掉一枚，且每次都要当时有盐。第 34 帧排尽余量。播完回空闲，提前离态可能保留未掉盐。 [事件](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L39-L43) · [抖盐帧](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L87-L147) · [盐数消费](../../../raw/current/scripts/prefabs/polly_rogers.lua#L123-L151)

## 受击、死亡与玩家退场

- 两型活体受击都先试电击。咸狗普通受击用 `HasAnyStateTag` 查电击、击退，`caninterrupt` 可放行。波莉该处调用单参数 `HasStateTag` 却传两项，常规实现只读第一项 `electrocute`，开发分支则会断言参数数量。另一个 `flyaway` 入口确实用双标签判定。 [波莉受击](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L18-L36) · [咸狗受击](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L19-L28) · [两种标签接口](../../../raw/current/scripts/stategraph.lua#L616-L648)
- 死亡时波莉移除碰撞并调用 `DropDeathLoot`，有留尸时可转尸体态。咸狗死亡入态停下、移除碰撞并播动画，无抖盐结算。玩家退场的活体 `despawn` 另停拾物并排 0.8 秒移除，同时允许休眠移除，离态也排零延时移除。 [波莉死亡](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L311-L331) · [咸狗死亡](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L61-L70) · [波莉退场](../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L510-L528) · [咸狗退场](../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L411-L429)

## 验证记录

- Steam build 26474873 静态核对两图的出退场、演出、动作提交和抖盐时间轴。未运行游戏，未重放施加击退、重新装备或同帧换缓冲的组合。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
