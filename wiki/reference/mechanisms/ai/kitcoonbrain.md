---
title: "小浣猫行为树（kitcoonbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查命名和恐慌何时抢占行为、主人与托儿所怎样影响跟随和玩伴选择，以及玩具何时被临时占用。"
aliases: ["kitcoonbrain", "小浣猫行为树", "小浣猫跟随", "小浣猫不玩玩具", "小浣猫选玩伴"]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["brains/kitcoonbrain.lua", "prefabs/kitcoon.lua", "prefabs/kitcoon_nametag.lua", "stategraphs/SGkitcoon.lua", "stategraph.lua", "entityscript.lua", "behaviourtree.lua", "simutil.lua", "behaviours/standstill.lua", "behaviours/follow.lua", "behaviours/leash.lua", "behaviours/doaction.lua", "behaviours/runaway.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小浣猫行为树（kitcoonbrain）

## 快速判断

- **适用宿主。** [[reference/prefabs/kitcoon|小浣猫九型]]主模拟装这一树和 [[reference/stategraphs/SGkitcoon|小浣猫状态图]]。领袖由 `follower` 决定，托儿所位置从 `entitytracker` 的 `home` 取得。藏身道具用藏点组件和声音任务。[安装](../../../../raw/current/scripts/prefabs/kitcoon.lua#L291-L306) · [主人和窝位置](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L30-L46)
- **先查优先级。** 根重评参数为 0.25 秒。命名冻结和恐慌最早，有主人时先查避战与观赛，再考虑玩伴和跟随。玩具与窝边漫游在有主分支之后。[根树](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L287-L322) · [重评先后和继续访问](../../../../raw/current/scripts/behaviourtree.lua#L582-L633)
- **重要副作用。** 玩具候选一旦选中就移走该类标签并排恢复任务，然后才创建缓冲动作。发现标签暂时消失时，继续确认实际到达和执行状态。[候选与保留](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L231)

## 关键流程

| 顺序 | 实际候选和后续 |
|---|---|
| 命名与恐慌 | 项圈开始写入后停住目标并设置 `is_being_named`，完成会话时清标记。树根 `StandStill` 在开始和维持两处都查这个标记。其后恐慌检查自身 `panic` 定时器或家正在烧。[命名接入和清除](../../../../raw/current/scripts/prefabs/kitcoon_nametag.lua#L38-L75) · [StandStill](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L29) · [恐慌门禁](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L138-L145) · [根顺序](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L287-L293) |
| 有主人，先避战与观赛 | 危险目标搜索围绕小浣猫，查 5 单位内带战斗和生命代理标签的目标，排除墙与 limbo。直接锁定主人或最近战斗条件合格时发避战事件并记危险源。跑开节点的安全距离为 8。之后复核以自己到危险源的严格小于 12 为门槛，失效或近处已不危险时清记忆，距离已出界则本次不继续该节点。之后查看玩家参加的小游戏，用比赛设定的观察距离跟随或面向比赛等。[距离参数](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L14-L19) · [战斗过滤与复核](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L68-L136) · [小游戏条件](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L245-L260) · [节点顺序](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L269-L275) · [跑开接线](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L293-L304) · [距离实现](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) |
| 有主人，再找玩伴、跟随和亲昵 | 寻找玩伴若不运行，尝试按 0／2.5／4.5 的最小／目标／最大参数跟主人。跟随节点按允许跳船的设置比较平台，开始靠近要超最大距离或异平台，已经靠近时须严格小于目标距离且未判异平台才成功。接下来有面向主人及在附近等待 4 秒再提交亲昵尝试的分支；本图通常无法从这条缓冲动作自动进亲昵，见状态图。[主从距离](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L8-L9) · [节点顺序](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L301-L310) · [平台和两类阈值](../../../../raw/current/scripts/behaviours/follow.lua#L75-L141) · [亲昵候选](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L30-L63) · [[reference/stategraphs/SGkitcoon#常见陷阱与限制|亲昵动作映射]] |
| 有主分支之后 | 依序尝试短时跟玩具、在窝附近约束、逃离带 `scarytoprey` 的非玩家、逗玩物品、选玩伴、窝附近和一般漫游。窝的 Leash 参数为最大 14、回到 5，漫游距离参数为 10。[窝距参数](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L23-L28) · [尾部树](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L313-L320) · [Leash](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) |

### 玩伴的两种距离

先查自身 `next_play_time`。有主人时还要求主人不想向前移动，且两者距离严格小于 4；这一门槛也会挡保留旧伙伴。保留时重查玩伴有效、可玩、到冷却时间、地面可通行、未睡，并在主人或自己为中心严格小于 8。重新选候选时使用同一中心搜索 4，限定 `kitcoon` 标签并额外排除实体 `busy` 标签。通用搜索只排除搜索中心，有主人时中心是主人，若其他筛选满足，发起者自己也可入候选。向所选目标靠近的 Leash 以 2 为两项距离参数。动作节点发 `start_playwithplaymate` 并清 Brain 的候选字段，实际互邀由图消费。[保留和新选](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L150-L188) · [严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [搜索候选](../../../../raw/current/scripts/simutil.lua#L31-L42) · [靠近和通知](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L276-L283) · [图的接收](../../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L4-L31)

### 玩具从占用到动作结算

1. 先检查玩法冷却，且图不在 `busy`。实际搜索以小浣猫为中心、半径 4；有窝时还要求玩具离窝严格小于 13。标签接受 `cattoy`、`cattoyairborne` 或 `catfood`，检查可通行，排除火、燃尽、不可点和场景外等标签。[搜索门槛](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L215) · [窝距](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L26-L28) · [严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)
2. 选中后立即从目标移去本次所选标签，安排 30 秒后向目标加回这个标签，同时更新小浣猫自己的逗玩冷却。随后才创建空中或地面动作。主树的 `DoAction` 超时参数为 5 秒，实际还可因动作无效或失败回调停止。动作没有到帧，先排的标签恢复任务仍由目标自己持有。[占用、冷却与动作](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L192-L230) · [冷却调参](../../../../raw/current/scripts/tuning.lua#L5280-L5282) · [DoAction 接线](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L313-L318) · [执行与超时](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)
3. 动作返回成功后发 `on_played_with`，目标带 `kitcoonfollowtoy` 时记录最多约 2 秒跟随的引用，树也会在对象无效或 limbo 时不再把它当候选。通用逗玩返回成功并不保证目标的玩具回调已播放。[动作成功事件](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L223-L237) · [两秒清理](../../../../raw/current/scripts/prefabs/kitcoon.lua#L176-L185) · [地面动作返回](../../../../raw/current/scripts/actions.lua#L3883-L3910) · [空中动作返回](../../../../raw/current/scripts/actions.lua#L3912-L3930)

## 常见陷阱与限制

- **玩伴门槛看实际宿主。** 领养宠物的玩伴分支可接受额外标签，现有小浣猫 Brain 搜的是 `kitcoon`。同样发生玩伴动作时分别核对双方接到哪种事件和哪一张图。[小浣猫搜索标签](../../../../raw/current/scripts/brains/kitcoonbrain.lua#L150-L188) · [小浣猫接收](../../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L4-L31) · [[reference/mechanisms/ai/crittersbrain#关键流程|领养宠物的玩伴分支]]

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验九种宿主、根优先级、候选与保留、玩具标签保留和状态消费边界。
- 未覆盖：地形路径轨迹、物理接触距离与多只并发选目标的游戏表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
