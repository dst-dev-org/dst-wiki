---
title: "毒菌蟾蜍行为树（toadstoolbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "两种毒菌蟾蜍共用的行为树，按引导回穴、远距回巢、追击、游荡与撤退的顺序决策，引导和钻地交状态图执行。"
aliases: ["toadstoolbrain", "毒菌蟾蜍回穴", "毒菌蟾蜍引导条件", "毒菌蟾蜍仇恨范围", "毒菌蟾蜍逃跑"]
tags: [mechanism, ai, state-machine]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["brains/toadstoolbrain.lua", "brain.lua", "behaviourtree.lua", "behaviours/leash.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "prefabs/toadstool.lua", "prefabs/toadstool_cap.lua", "stategraphs/SGtoadstool.lua", "components/knownlocations.lua", "components/timer.lua", "components/combat.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 毒菌蟾蜍行为树（toadstoolbrain）

## 快速判断

- `brains/toadstoolbrain` 由[[reference/prefabs/toadstool|毒菌蟾蜍与悲惨的毒菌蟾蜍]]共用，活体主模拟安装。根节点优先处理引导，随后远距回巢、追击，最后在出生点附近游荡并等待撤退。[加载](../../../../raw/current/scripts/prefabs/toadstool.lua#L144)、[主模拟分界](../../../../raw/current/scripts/prefabs/toadstool.lua#L871-L875)、[安装](../../../../raw/current/scripts/prefabs/toadstool.lua#L933-L940)、[节点顺序](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L37-L62)
- 想改「什么时候发请求」看[关键流程](#关键流程)。引导请求由 [[reference/stategraphs/SGtoadstool#引导受击与离场|状态图]] 处理。活着且无 `busy` 时立即进前摇，其余情况查 `channeling`，已有该标签就忽略，未带该标签则登记待办。`idle` 按状态图自身的顺序消费待办，轮到引导时直接进前摇。[请求与消费](../../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L187-L225)
- `spawnpoint` 同时供移动与重新选敌使用。实体睡眠状态尚未初始化时，`SetBrain` 先登记类。Brain 启动后完成初始化时记录实体当前坐标，令 `y = 0`，用第三参 `true` 保留已记忆的位置，包括已恢复的存档坐标。[安装与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[初始化顺序](../../../../raw/current/scripts/brain.lua#L206-L218)、[出生点](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L65-L69)、[坐标存读](../../../../raw/current/scripts/components/knownlocations.lua#L43-L63)

## 关键流程

根优先节点配置的重评周期为 1 秒，按顺序选首个成功或运行中的普通子节点。重评前可继续访问当前运行中分支。`WhileNode` 用条件节点和子树并行，访问时重查条件，条件失败则该节点失败。优先节点重评后重置被更高优先分支遮住的普通子节点，包括撤退序列。[根参数](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L37-L62)、[优先调度](../../../../raw/current/scripts/behaviourtree.lua#L533-L557)、[选择、重置和续跑](../../../../raw/current/scripts/behaviourtree.lua#L582-L630)、[并行条件](../../../../raw/current/scripts/behaviourtree.lua#L661-L689)、[`WhileNode`](../../../../raw/current/scripts/behaviourtree.lua#L771-L777)

| 优先分支 | 门槛和结果 | 执行边界 |
|---|---|---|
| 引导 `Channel` | 已有 `channel` 计时即成立，暂停也算存在。新一轮则须 `engaged` 为真、首领等级低于 3，且没有 `mushroomsprout_cd` | 回穴条件首次评估时记 15 秒截止，嵌套优先节点配置的重评周期也是 1 秒。回穴用 `Leash(8, 6)`，距离达到外圈才开始回走，运行时到内圈即成功。没有可用回穴分支时 ActionNode 把回穴期限记为 0 并推 `startchanneling`，此时首领可能仍在外圈。引导条件转假时清期限，下次评估可再开窗口。[条件、回穴及请求](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L18-L48)、[Leash 距离和状态](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)、[比较边界](../../../../raw/current/scripts/behaviours/leash.lua#L39-L60)、[计时存在](../../../../raw/current/scripts/components/timer.lua#L27-L29)、[暂停](../../../../raw/current/scripts/components/timer.lua#L72-L82) |
| 远距回巢 | `Leash(30, 25)` 使用同一出生点，距出生点至少 30 世界单位可接管，运行到 25 世界单位内结束 | 这组阈值控制首领自身移动。战斗组件保留目标时另外查**目标**离出生点小于 25 世界单位及 `CanTarget`。[Brain 接线](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L49-L50)、[距离比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)、[留敌](../../../../raw/current/scripts/prefabs/toadstool.lua#L557-L559)、[脱战距离](../../../../raw/current/scripts/tuning.lua#L2447) |
| 追击 `ChaseAndAttack(self.inst)` | 读取并验证 `combat.target`。无目标则失败，有目标进入运行，并随目标位置调整移动、尝试 `combat:TryAttack()`。运行中目标消失则失败，目标死亡则成功，两者都清目标并停止移动 | 构造只传宿主，重选目标由 Prefab 的 `combat` 定时回调负责。`TryAttack` 返回真可表示已有攻击在执行或成功推送请求，实际选招与作用看图。[节点安装](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L49-L50)、[目标与状态](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L63)、[移动和请求](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L65-L117)、[战斗请求](../../../../raw/current/scripts/components/combat.lua#L829-L842) |
| 游荡与撤退 | `Wander` 以出生点和 5 世界单位为参数，保持运行。并行等待序列从获选时开始，先等 3.5 秒发 `fleewarning`，再等 10 秒发 `flee` | 经过的是各节点等待与调度时长。高优先分支接管并重置该分支后，重新进入时从头计时。等待完成与事件发出都不保证状态图当场开始钻地。[分支](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L5-L7)、[节点接线](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L51-L60)、[游荡状态](../../../../raw/current/scripts/behaviours/wander.lua#L43-L69)、[游荡范围](../../../../raw/current/scripts/behaviours/wander.lua#L95-L102)、[等待和序列](../../../../raw/current/scripts/behaviourtree.lua#L273-L336)、[离场门槛](../../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L194-L225) |

### 目标更新与进入战斗

- `combat` 安装 3 秒重选周期。组目标表围绕出生点在 25 世界单位内更新存活玩家。当前目标为玩家时，优先尝试组目标表换出近身玩家，当前玩家仍在近身范围时可保留。随后可从首领 7 世界单位内找存活玩家，另搜首领 15 世界单位内通过 `CanTarget` 和出生点脱战圈门槛的其他候选。较远的组表玩家与这一候选按距首领远近比较。候选给到战斗组件后仍要经过实际换目标门槛。[周期接线](../../../../raw/current/scripts/prefabs/toadstool.lua#L904-L909)、[名册和重选](../../../../raw/current/scripts/prefabs/toadstool.lua#L482-L555)、[战斗组件消费](../../../../raw/current/scripts/components/combat.lua#L248-L284)、[距离](../../../../raw/current/scripts/tuning.lua#L2445-L2448)
- 第一次收到非空的 `newcombattarget` 后注销该监听，设 `engaged` 并启动首轮技能计时。`engaged` 仍可因存档恢复，判断新一轮引导同时读技能冷却与当前等级。[首次交战](../../../../raw/current/scripts/prefabs/toadstool.lua#L562-L572)、[恢复](../../../../raw/current/scripts/prefabs/toadstool.lua#L740-L768)、[引导条件](../../../../raw/current/scripts/brains/toadstoolbrain.lua#L18-L26)

### 撤退提示与实际移除

`fleewarning` 由 Prefab 监听。首领活着且状态未带 `noattack` 时，从 40 世界单位内的近期攻击者选人安排延迟提示，攻击者记录保留 120 秒，重复攻击刷新。实际说话时复验玩家可见、存活、非鬼魂、具备 `talker`，并检查首领仍活着、无战斗目标、未带 `noattack`。`flee` 另交图处理。钻地动画完成才调用 `OnEscaped` 移除，活体因实体休眠 10 秒直接移除则走另一入口。两条移除都可让仍登记且为空洞的帽自行排程回长。[近期攻击与提示](../../../../raw/current/scripts/prefabs/toadstool.lua#L583-L623)、[监听](../../../../raw/current/scripts/prefabs/toadstool.lua#L972-L978)、[钻地完成](../../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L376-L386)、[两路移除](../../../../raw/current/scripts/prefabs/toadstool.lua#L625-L671)、[帽的移除监听](../../../../raw/current/scripts/prefabs/toadstool_cap.lua#L104-L117)

## 验证记录

- 2026-11-22，Steam buildid 26474873。核对两种宿主的安装、出生点、节点调度、同状态图的事件交接和两条活体离场路径。
- 未测实际调度帧和玩家提示的呈现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
