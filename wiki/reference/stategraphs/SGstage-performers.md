---
title: "舞台之手、多刺舞台之手与恐怖猎手状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查舞台之手起身、灭火及掉图纸帧，多刺舞台之手发影手与返场，以及恐怖猎手短扑、长扑与三类图内退出。"
aliases: ["SGstagehand", "SGstageusher", "SGcharlie_boss_runner", "舞台之手掉图纸帧", "多刺舞台之手影手帧", "恐怖猎手扑击帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stagehand.lua", "prefabs/stageusher.lua", "prefabs/charlie_boss_runner.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_boss_trial.lua", "stategraphs/SGstagehand.lua", "stategraphs/SGstageusher.lua", "stategraphs/SGcharlie_boss_runner.lua", "stategraphs/commonstates.lua", "components/spawnfader.lua", "components/combat.lua", "aoeutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 舞台之手、多刺舞台之手与恐怖猎手状态图

## 快速判断

[[reference/prefabs/stage-performers|三个实体]]分别实装 `SGstagehand`、`SGstageusher`、`SGcharlie_boss_runner`，初态依次为 `initialstate`、`idle`、`walk`。引座者的站坐和发手由其图执行，影手本身走任务与更新回调。[舞台之手装配](../../../raw/current/scripts/prefabs/stagehand.lua#L118-L125) [图返回](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L343) [引座者装配](../../../raw/current/scripts/prefabs/stageusher.lua#L275-L280) [图返回](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L310) [猎手装配](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L159-L165) [图返回](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L432)

## 舞台之手的起身、熄火和蓝图帧

- 初态设置伪装并进隐藏待机。回到普通待机时先看燃烧，再查能否起身或是否有前进意图；隐藏待机的移动事件也可进起身。起身动画完成才清伪装、换人物物理并按届时移动意图走或停。藏回的物理切换发生在 `hide` 入态。[事件及初态](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L20-L58) [待机](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L80-L144) [藏回与起身](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L147-L199) [物理](../../../raw/current/scripts/prefabs/stagehand.lua#L41-L57)
- `onignite` 直进灭火；若还站着先蹲下播 `hide`，回待机再检查燃烧。已隐藏时在 `extinguish` 第 20 帧灭火。锤击图事件按事件次数更新独立计数，可改写普通或灭火中的当前状态。让步入态先关工作，同一入态按原姿态决定第 14／45 帧发蓝图，离态无条件回满计数和工作许可。若让步在生成帧前被点燃而切走，离态仍重设，原帧不结算。[事件](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L3-L25) [待机查火](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L80-L93) [灭火](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L235-L264) [让步](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L267-L317)

## 多刺舞台之手的姿态、发手和返场

- 忙碌时，起身或坐下事件只写相应待办标记。待机先查燃烧，再按当前姿态消费对应标记。起身或坐下动画结束才调用 `ChangeStanding`，实际坐回时补血和工作量。直接调用时留意，`ChangeStanding(false)` 用 `or` 回退为姿态切换，已坐着再调用可变成站立。图的灭火来自待机查火：坐姿第 20 帧，站姿连播睡下、灭火、起身，第 52 帧熄火，站姿路径保持站姿字段。[标记及待机](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L15-L74) [起坐转换](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L77-L130) [站坐改值](../../../raw/current/scripts/prefabs/stageusher.lua#L95-L114) [灭火](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L231-L283)
- 图收到 `doattack` 且非忙即进前摇，入态先 `StartAttack` 并缓存事件目标。第 15 帧只按缓存对象仍有效且本体生成调用成功决定是否发手。前摇结束失败便起身，成功进忙碌循环，影手移除发 `handfinished` 或循环满 10 秒均返起身；超时只切宿主状态，影手收尾由自身步进／移除钩子负责。通用受击监听在普通忙碌攻击两态不转受击。[分派](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L10-L19) [前摇和循环](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L134-L195) [通用受击门](../../../raw/current/scripts/stategraphs/commonstates.lua#L299-L321) [影手移除事件](../../../raw/current/scripts/prefabs/stageusher.lua#L72-L91) [影手收尾](../../../raw/current/scripts/prefabs/stageusher.lua#L339-L389)

## 恐怖猎手的起跑、扑击和移除

- 跑预备以步行速度起步，第 11 帧向跑速拉一档，跑循环每次进入再将当前与目标跑速平均。步行或跑循环入态，仅在当前位置位于查理竞技场且朝前 1 的瓦片无效时改走淡出。淡出入态开渐隐，0.5 秒清 `SANITY` 碰撞，`spawnfaderout` 移除，离态恢复该碰撞并结束渐隐组件的当前更新。[步行检查](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L104-L128) [起跑和循环](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L150-L204) [淡出](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L241-L267) [渐隐事件](../../../raw/current/scripts/components/spawnfader.lua#L53-L74) [结束更新](../../../raw/current/scripts/components/spawnfader.lua#L100-L110)
- 存活且非忙才接受攻击。扑击入态灭本体灯并启动攻击，按有效目标位置和物理速度预测 16 帧。以计划距离上限 8 算出的速度达 6 就走长扑，否则改用 11 帧预测和至少 1 的计划距离。入态面向目标当时位置，转向跟踪到第 6 帧结束；更新读取 `drot` 而写 `lastdrot`，源码这段通常每次按 ±6° 裁剪。短扑第 11 帧、长扑第 16 帧，对本体当时位置做范围攻击再停电机，动画完成直接移除。失效目标不再追瞄，但帧事件仍按长短分支触发。[攻击事件](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L5-L13) [入态计算](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L270-L305) [跟踪与时间线](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L307-L380)
- 范围击以 0.6 加对象物理半径判严格水平距离，过标签与 `CanTarget` 再用猎手自身 `DoAttack`。有效首领只提供筛选表，替代路径使用图中的默认暗影排除。结算期间临时设置拒绝别人把猎手当作仇恨候选的回调。单独的死亡态入态才调用 `DropLoot`，播完也会移除。[范围入口](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L16-L42) [首领标签表](../../../raw/current/scripts/prefabs/charlie_boss.lua#L45-L54) [范围命中](../../../raw/current/scripts/aoeutil.lua#L96-L139) [仇恨读取](../../../raw/current/scripts/components/combat.lua#L423-L429) [死亡结算](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L403-L428)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核三图的装配、派发、主要状态时序及退出。
- 未覆盖：动画文件实际长度、完整首领战状态图、通用组件其余接线。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/special-encounters-index|拟态与特殊遭遇状态图]]。
