---
title: 领养小宠物行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查宠物何时跟随主人、躲避战斗、选玩伴和亲昵，以及候选怎样交给状态图执行。
aliases: [crittersbrain, 小宠物跟随, 小宠物避战, 小宠物玩伴, 宠物为什么不亲昵]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/critters.lua, brains/crittersbrain.lua, components/petleash.lua, components/crittertraits.lua, behaviours/follow.lua, behaviours/leash.lua, behaviours/runaway.lua, behaviours/doaction.lua, behaviourtree.lua, stategraphs/SGcritter_common.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 领养小宠物行为树

## 快速判断

- 职责与适用：十种领养宠物主模拟工厂都安装 `crittersbrain`。所有权决策查 `follower:GetLeader()`，正常由宠物池登记时通过 leader 建立。临时产物和实体见 [[reference/prefabs/critters|领养小宠物与制作载体]]。[宿主](../../../../raw/current/scripts/prefabs/critters.lua#L262-L274)、[当前主人](../../../../raw/current/scripts/brains/crittersbrain.lua#L22-L33)、[领袖接线](../../../../raw/current/scripts/components/petleash.lua#L160-L173)
- 优先使用：主人没跟上先查 `Follow` 的当前目标和距离，近处不玩查避战优先级与主人是否仍走动。抚摸或亲昵已经看来完成却没有积分，查 [[reference/stategraphs/SGcritter_common#关键流程|状态图的完成事件]]。
- 重要副作用：避战的候选过滤本身会记目标并发事件，供状态图选择避战表情。玩伴的候选选择只找到意向目标，之后还有接近与状态图接收门禁。[避战候选](../../../../raw/current/scripts/brains/crittersbrain.lua#L129-L138)、[玩伴分支](../../../../raw/current/scripts/brains/crittersbrain.lua#L209-L217)、[状态消费](../../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L380-L402)

## 关键流程

根优先节点重评周期设为 0.25 秒。跳跃时优先走等待，其他时段进入有主人的分支；无主人会落到根的 `StandStill`。有主人的顺序是观赛、避战、找玩伴、跟随、面向、亲昵、原地等候。优先节点重评时先看前面的分支，普通子节点返回 RUNNING 或 SUCCESS 后跳过后续覆盖。等待序列、实际走位以及动作回调各有自己的完成条件。[根树](../../../../raw/current/scripts/brains/crittersbrain.lua#L189-L231)、[优先调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L636)、[顺序节点](../../../../raw/current/scripts/behaviourtree.lua#L319-L336)

| 入口／条件 | 决策、执行或退出 |
|---|---|
| 观赛、跟随 | 主人处于小游戏的参与组件且取到比赛时，在早分支按比赛观察距离跟随、远离参与者或面向比赛。普通跟随的最小／目标／最大配置是 0／4／4.5；`Follow` 只有在宠物允许跳船时才比较实际平台，其他情况按距离判断。开始走近要求超最大距离或节点判为异平台；走近中，节点未判为异平台且距离严格小于 4 才以成功结束。主人的对象变更可让 Follow 重选；活体健康条件由节点检查。[观赛与根](../../../../raw/current/scripts/brains/crittersbrain.lua#L165-L179)、[距离常量](../../../../raw/current/scripts/brains/crittersbrain.lua#L6-L7)、[跟随入口](../../../../raw/current/scripts/brains/crittersbrain.lua#L190-L219)、[实际跟随](../../../../raw/current/scripts/behaviours/follow.lua#L75-L141) |
| 找危险 | `RunAway` 在宠物附近 5 单位搜索带 `_combat` 与 `_health` 的目标，排除墙和 limbo。候选需主人和该目标均有 combat，目标直接或群体锁定主人可通过；其他按主人至该目标的距离、近期攻防和该目标是否有战斗目标判断。通过时即记录 `runawayfrom`、发 `avoid=true`。逃离节点的安全距离参数为 8，到返距外可停止移动。[距离与时段](../../../../raw/current/scripts/brains/crittersbrain.lua#L9-L14)、[目标判定与记账](../../../../raw/current/scripts/brains/crittersbrain.lua#L94-L138)、[扫目标接入](../../../../raw/current/scripts/brains/crittersbrain.lua#L200-L207)、[搜索与移动完成](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L184) |
| 保留避战信息 | `ValidateCombatAvoidance` 在对象失效或在有效距离内复算不再危险时发 `avoid=false` 并清对象；若对象仍有效但宠物已不在 12 单位内，只返回该分支失败，保留对象与上次避战标记。状态图内存和行为树当下是否在避战分支，分别按各自条件判断。[复查分支](../../../../raw/current/scripts/brains/crittersbrain.lua#L140-L162)、[内存消费](../../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L15-L17) |
| 寻找或保留玩伴 | 宠物可玩且近主人时，先试保留有效的旧目标。只有找新目标才要求主人不想向前移动，并用玩伴标签、排除实体的 `busy` 标签；再查目标可玩、主人至目标的距离、目标睡眠和通行位置（飞行者跳过通行检查）。常态搜索距离 4、主人距离 6，主导 playful 时分别 6、9。宠物可玩取决于自己的饱食比例严格大于 20%。[玩伴选择](../../../../raw/current/scripts/brains/crittersbrain.lua#L16-L23)、[查询与保留](../../../../raw/current/scripts/brains/crittersbrain.lua#L51-L89)、[宿主的饱食门禁](../../../../raw/current/scripts/prefabs/critters.lua#L6-L7)、[可玩判据](../../../../raw/current/scripts/prefabs/critters.lua#L57-L67) |
| 玩伴确定之后 | 序列先等 6 秒，`Leash` 按 2 单位距离靠拢，再由动作节点向本宠物发 `start_playwithplaymate`。状态图要重查发起条件并通知目标，接收成功登记也要等 idle 消费排队表情。领养浣猫崽和小格罗姆分别在共用 `critter` 之外加 `kitcoon` 与 `glommer` 候选标签。[分支](../../../../raw/current/scripts/brains/crittersbrain.lua#L209-L217)、[靠拢节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)、[事件消费](../../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L380-L402)、[额外标签装配](../../../../raw/current/scripts/prefabs/critters.lua#L216-L219)、[两种宿主配置](../../../../raw/current/scripts/prefabs/critters.lua#L374-L382) |
| 亲昵 | 主人近且宠物可亲昵时，等待 4 秒再尝试取动作。候选取值时宠物不能处于 busy，主人存在且非玩家鬼魂，要超过上次亲昵时间门槛并通过幸运掷点。成功才给 locomotor 排 `ACTIONS.NUZZLE`；之后是否打开计分窗口看亲昵动画的完成事件。[亲昵节点](../../../../raw/current/scripts/brains/crittersbrain.lua#L218-L225)、[候选检查](../../../../raw/current/scripts/brains/crittersbrain.lua#L30-L47)、[时间及概率](../../../../raw/current/scripts/tuning.lua#L520)、[基础掷点](../../../../raw/current/scripts/tuning.lua#L9377)、[DoAction](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)、[动画完成](../../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L176-L216) |

## 常见陷阱与限制

- 改找新玩伴时不要把新候选门槛套进保留路径。主人开始移动或原目标后来加了实体 `busy` 标签，已有玩伴仍可通过保留检查。主动与互邀的计分结果依赖实际进 `playful` 时发的 `oncritterplaying`；光匹配标签就能列为候选，同伴自身响应还有独立的事件接收门槛。[分支顺序](../../../../raw/current/scripts/brains/crittersbrain.lua#L63-L89)、[接收与发事件](../../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L380-L427)、[性格计分](../../../../raw/current/scripts/components/crittertraits.lua#L119-L125)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验装配、拥有主人门槛、跟随／避战、玩伴保留与重新选择，以及亲昵动作的提交。
- 未覆盖：各种地图环境路径选择、其他玩伴自身的全状态图、联机竞态。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
