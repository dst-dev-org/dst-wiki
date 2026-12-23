---
title: "蜂王行为树（beequeenbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查蜂王先闪避还是出招，召卫和号令如何受名册与冷却限制，以及追击、面向目标、徘徊与飞离的条件。"
aliases: [beequeenbrain, 蜂王行为树, 蜂王 AI, 蜂王闪避, 蜂王召卫条件, 蜂王号令条件, 蜂王追击]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/beequeenbrain.lua, prefabs/beequeen.lua, stategraphs/SGbeequeen.lua, tuning.lua, brain.lua, entityscript.lua, mainfunctions.lua, behaviourtree.lua, behaviours/chaseandattack.lua, behaviours/faceentity.lua, behaviours/leash.lua, behaviours/wander.lua, components/combat.lua, components/knownlocations.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蜂王行为树（beequeenbrain）

## 快速判断

- [[reference/prefabs/beequeen|蜂王]]在主模拟用 `SetBrain` 安装 `require("brains/beequeenbrain")` 返回的类型。构造时睡眠状态待定，`SetBrain` 先记录工厂，实体唤醒再启用。Brain 启动时建行为树并记一次 `spawnpoint`，不覆盖已有记录。 [引入](../../../../raw/current/scripts/prefabs/beequeen.lua#L47) · [端分界](../../../../raw/current/scripts/prefabs/beequeen.lua#L396-L406) · [挂载](../../../../raw/current/scripts/prefabs/beequeen.lua#L462-L473) · [安装与启用](../../../../raw/current/scripts/entityscript.lua#L1129-L1169) · [唤醒](../../../../raw/current/scripts/mainfunctions.lua#L725-L745) · [启动回调](../../../../raw/current/scripts/brain.lua#L206-L218) · [初始位置](../../../../raw/current/scripts/brains/beequeenbrain.lua#L238-L244) · [禁止覆盖](../../../../raw/current/scripts/components/knownlocations.lua#L49-L69)
- 根节点按闪避、特殊招式、追击、面向目标、游荡兼退场的顺序筛选。根 `PriorityNode` 的重评参数为 0.5 秒，间隔内仍可续跑已选的 `RUNNING` 分支。特殊招式节点派发事件，动画、冷却、生成由 [[reference/stategraphs/SGbeequeen|蜂王状态图]]执行。 [节点顺序](../../../../raw/current/scripts/brains/beequeenbrain.lua#L209-L235) · [根节点重评](../../../../raw/current/scripts/behaviourtree.lua#L533-L557) · [重评与续跑](../../../../raw/current/scripts/behaviourtree.lua#L582-L636) · [决策与执行分界](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L101-L128)

## 特殊招式的判定顺序

| 候选 | 允许派发的条件 | 判定的副作用与执行位置 |
|---|---|---|
| `screech` | 持有战斗目标、尚未标记交战，距离最后一次记录无目标严格超过 2 秒。已有交战标记的情况下，持续无目标并超过最后有目标时间 5 秒后可清该标记。 | 判定本身更新最近有目标／无目标时间。另有控场状态留下的 `wantstoalert`，检查时先消费标志，仅仍有没警戒的在册蜂才因该标志发尖叫。 [判定](../../../../raw/current/scripts/brains/beequeenbrain.lua#L33-L53) · [标志写入](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L846-L850) · [冻结写入](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L868-L875) |
| `spawnguards` | 名为 `spawnguards_cd` 的计时器不存在。在册数严格低于门槛，无目标或第 1 阶段用 1，有目标的后续阶段用 8。 | 通过后派发召卫，数量与冷却等到状态图第 16 帧结算。门槛表见 [[reference/prefabs/beequeen#生命阶段与战斗配置|生命阶段与战斗配置]]。 [脑门禁](../../../../raw/current/scripts/brains/beequeenbrain.lua#L55-L60) · [门槛赋值](../../../../raw/current/scripts/prefabs/beequeen.lua#L261-L269) · [门槛配置](../../../../raw/current/scripts/tuning.lua#L2572-L2574) · [执行计数](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L508-L533) |
| `focustarget` | 当前阶段的号令冷却值大于零，拥有战斗目标，至少 4 名在册卫蜂，且名为 `focustarget_cd` 的计时器不存在。 | 默认只有第 3、4 阶段能选该招。状态图第 18 帧重新读取名册和候选。 [脑门禁](../../../../raw/current/scripts/brains/beequeenbrain.lua#L62-L69) · [最少人数](../../../../raw/current/scripts/tuning.lua#L2572-L2574) · [号令冷却配置](../../../../raw/current/scripts/tuning.lua#L2593-L2594) · [执行复读](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L590-L626) |

特殊招式按表内顺序短路，只派发第一个成立的事件并清持续追击标记。`ActionNode` 只要调用派发函数就返回 `SUCCESS`，状态图仍独立决定当场进态或记待办。 [分支与动作](../../../../raw/current/scripts/brains/beequeenbrain.lua#L71-L78) · [节点接线](../../../../raw/current/scripts/brains/beequeenbrain.lua#L221-L224) · [动作节点返回](../../../../raw/current/scripts/behaviourtree.lua#L259-L267) · [状态图门槛](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L101-L128)

## 闪避、追击与退场

| 优先分支 | 如何选择与继续 | 结束或失败 |
|---|---|---|
| 闪避 | 有闪避目的地就继续。未开始闪避时，睡眠或冻结留下的 `wantstododge` 可消费一次以跳过计时门槛。普通路径要求最近受击时间距今不超过 5 秒才保留闪避计时，计时起步后等待超过 5 秒。仇恨玩家池至少两人在攻击距离内时，等待缩为 2.5 秒。 | 在距记忆点严格小于 60 的候选中选危险分最低的落点，失败时把起算时间回拨 2.5 秒再试。成功将移速和受击恢复值写为 6、2 秒，抵达 2 单位以内、移动子节点终止或经过 3 秒后收尾，清目的地并恢复 4、1 秒。Brain 停止也走这份还原。 [计时与多人](../../../../raw/current/scripts/brains/beequeenbrain.lua#L103-L135) · [候选检查](../../../../raw/current/scripts/brains/beequeenbrain.lua#L136-L189) · [落点失败与还原](../../../../raw/current/scripts/brains/beequeenbrain.lua#L190-L220) · [时长配置](../../../../raw/current/scripts/brains/beequeenbrain.lua#L6-L8) · [速度与恢复配置](../../../../raw/current/scripts/tuning.lua#L2570-L2579) · [移动子节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [装饰节点](../../../../raw/current/scripts/behaviourtree.lua#L378-L423) · [并行结束条件](../../../../raw/current/scripts/behaviourtree.lua#L661-L695) · [Brain 停止](../../../../raw/current/scripts/brain.lua#L245-L258) |
| 追击 | 前两阶段在冷却中且目标已进攻击距离时让出追击。后两阶段须有有效目标，未在追踪时距离至少 11 才追，已在追踪时至少 8 即继续；其余距离中，攻击已就绪且目标够近（5 加目标物理半径）也选追击节点。 | `ChaseAndAttack` 起手会验证目标，未找到目标为 `FAILED`。持续时检查目标有效与存活，能攻击时走 `combat:TryAttack()` 把 `doattack` 交给状态图。 [追击判定](../../../../raw/current/scripts/brains/beequeenbrain.lua#L80-L101) · [距离配置](../../../../raw/current/scripts/tuning.lua#L2568-L2575) · [节点执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L62) · [攻击动作](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L102) · [攻击派发](../../../../raw/current/scripts/components/combat.lua#L829-L843) |
| 面向目标 | 取当前 `combat.target`，持续要求目标有效且仍是战斗目标。状态有 `canrotate` 时才转向。 | 持有合格目标时留在 `RUNNING`，失去目标改为 `FAILED` 并让出优先分支。 [回调](../../../../raw/current/scripts/brains/beequeenbrain.lua#L25-L31) · [节点状态](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) |
| 徘徊并等待退场 | 落入最后分支时同时运行 `Wander` 和等待任务。`Wander` 的回归中心来自 `spawnpoint`，距中心超过 5 单位进入返回的判断。 | 只有该分支持续运行达到 15 秒才派 `flee`，优先分支抢占并重置它时重新计时；处于忙碌状态时，状态图还会记待办。 [游荡与等待](../../../../raw/current/scripts/brains/beequeenbrain.lua#L209-L235) · [等待计时](../../../../raw/current/scripts/behaviourtree.lua#L273-L299) · [优先节点重置](../../../../raw/current/scripts/behaviourtree.lua#L598-L620) · [游荡回归](../../../../raw/current/scripts/behaviours/wander.lua#L86-L119) · [飞离事件](../../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L122-L128) |

## 验证记录

- 2026-11-22，Steam build `26474873`。静态核验活体装配、根节点和停启、招式判定与实际派发、闪避选择与还原、追击和无动作时退场的入口。
- 未覆盖寻路的引擎实现、选敌随机分布或控制并发时的体感。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
