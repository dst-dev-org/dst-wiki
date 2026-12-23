---
title: "远古守护者行为树（minotaurbrain）"
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: "查远古守护者优先跳砸的血量、距离、冷却与挡柱门禁，再查冲锋、步行追击、站定和返家条件。"
aliases: ["minotaurbrain", "远古守护者 AI", "远古守护者跳砸条件", "远古守护者冲锋条件", "远古守护者仇恨", "远古守护者返家"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/minotaurbrain.lua", "prefabs/minotaur.lua", "stategraphs/SGminotaur.lua", "entityscript.lua", "brain.lua", "behaviourtree.lua", "behaviours/chaseandram.lua", "behaviours/chaseandattack.lua", "behaviours/doaction.lua", "behaviours/faceentity.lua", "behaviours/standstill.lua", "brains/braincommon.lua", "components/combat.lua", "simutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 远古守护者行为树（minotaurbrain）

## 快速判断

- [[reference/prefabs/minotaur|远古守护者]] 主模拟工厂先加载 `brains/minotaurbrain` 后调用 `SetBrain`。实体未处于休眠、待休眠或离场而禁用 Brain 时才实例化；无停止理由时走 `_Start_Internal`，`OnStart` 构建行为树。[加载](../../../../raw/current/scripts/prefabs/minotaur.lua#L47) · [主模拟安装](../../../../raw/current/scripts/prefabs/minotaur.lua#L522-L543) · [实例化](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [启动](../../../../raw/current/scripts/brain.lua#L206-L235) · [树定义](../../../../raw/current/scripts/brains/minotaurbrain.lua#L152-L179)
- 优先尝试跳砸，其次冲锋，再步行追击、等冷却、恐慌、返家、面向和站定。跳砸条件通过时，Brain 发即时请求，实际取点、判伤、硬直与恢复见 [[reference/stategraphs/SGminotaur#关键流程|状态图]]。[优先级](../../../../raw/current/scripts/brains/minotaurbrain.lua#L144-L174)
- 外层优先节点参数为 0.25 秒，内层为 1 秒。到重评时从高优先分支尝试，周期之间可继续访问当前 `RUNNING` 分支；`WhileNode` 每次被访问时重查条件。整组选择外层受 `leapattack` 状态标签约束。[树定义](../../../../raw/current/scripts/brains/minotaurbrain.lua#L152-L176) · [优先节点调度](../../../../raw/current/scripts/behaviourtree.lua#L533-L562) · [重评与续跑](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) · [条件节点组装](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) · [WhileNode](../../../../raw/current/scripts/behaviourtree.lua#L771-L777)

## 关键流程

| 分支顺序 | 候选与动作 | 终止及实际执行 |
|---|---|---|
| 跳砸 | 生命至多 60%，无 `busy`、`running` 状态标签且无 `stunned` 定时器；战斗目标有效且水平距离严格小于 15。跳砸计时存在时，距离严格小于 `CalcAttackRangeSq` 对应范围才阻止。以本体为原点，距离比目标更近且方向夹角绝对值小于 90° 的 `quake_on_charge` 柱也会阻止 | 回调再次读当前战斗目标、面向它并即时发 `doleapattack`；没有返回缓冲动作，`DoAction` 节点报 `FAILED`，此时 SG 请求已提交。1 秒后的目标取点由 SG 自己读取。[候选](../../../../raw/current/scripts/brains/minotaurbrain.lua#L97-L142) · [出招范围含目标物理半径](../../../../raw/current/scripts/components/combat.lua#L1022-L1025) · [请求](../../../../raw/current/scripts/brains/minotaurbrain.lua#L144-L159) · [即时分派](../../../../raw/current/scripts/entityscript.lua#L1312-L1348) · [无动作分支](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42) · [状态与取点](../../../../raw/current/scripts/stategraphs/SGminotaur.lua#L449-L478) |
| 冲锋 | 有战斗目标。跳砸起手置 `hasrammed`，若仍有此标记且目标贴近到本体 `physicsradius + attackrange`，候选检查清标、构造但未提交 `BufferedAction` 后退出冲锋分支；其他情况须无阻断的 `rammed` 定时器、无 `leapattack` 且附近 4 范围无 `quake_on_charge` 柱。跑动中容许 `rammed` 仍在计时 | `ChaseAndRam` 进入时记冲锋起点，设置方向并在可转向状态更新它。当前目标方位角与记录角分别取绝对值后，其差的绝对值大于 60°，且（距目标至少 10 或本体位于平台）时，节点停跑、标为 `FAILED` 并调用 `ForceAttack`；距起点达 25 或追击计时超过 5 秒则失败、停跑并视平台分支尝试强制攻击。蓄力 `atk_pre` 结束后才走节点的常规 `TryAttack`。`READY` 时目标缺失或无效，节点标为 `FAILED` 并清冲锋向量与标签，保留战斗目标和移动状态；`RUNNING` 时目标缺失或无效则 `FAILED`，目标死亡则 `SUCCESS`，这两支均清战斗目标并停跑。[候选及阈值](../../../../raw/current/scripts/brains/minotaurbrain.lua#L7-L16) · [柱与门禁](../../../../raw/current/scripts/brains/minotaurbrain.lua#L60-L94) · [跳起手置标](../../../../raw/current/scripts/stategraphs/SGminotaur.lua#L449-L456) · [安装参数](../../../../raw/current/scripts/brains/minotaurbrain.lua#L161-L164) · [节点](../../../../raw/current/scripts/behaviours/chaseandram.lua#L40-L150) |
| 步行追击与冷却 | 用已有战斗目标走 `ChaseAndAttack`，传入 3 秒、30 距离和 `walk=true`，有目标时组织移动和 `TryAttack`。追击未占用决策时，有目标且在普攻冷却才可进入 Rest 站定 | 无有效目标失败，目标死亡成功；追击超时或离目标至少 30 则调用 `GiveUp` 并停。两个追击节点都会在攻击成功提交或打空的事件里把追击起始时钟清空，所列秒数用于尚在计时的分支。[树接线](../../../../raw/current/scripts/brains/minotaurbrain.lua#L161-L168) · [步追执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L120) · [节点的命中／落空订阅](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) · [冲锋订阅](../../../../raw/current/scripts/behaviours/chaseandram.lua#L10-L31) · [战斗事件](../../../../raw/current/scripts/components/combat.lua#L1147-L1166) |
| 恐慌、返家、面向、站定 | Rest 后接公共 `PanicTrigger`。有 `home` 且离家大于 40，或离家大于 10 且无战斗目标，才试返家；动作生成还要求当前无战斗目标，返回到 `home` 的 `WALKTO` 缓冲动作。再以 14 查最近活玩家，取得后以 16 为保持距离，检查 `notarget` 及本体未超出 40 的家范围；最后站定 | 返家以 `DoAction` 把有效缓冲动作交给 locomotor，无动作时可继续尝试后续分支。面向节点在有 `canrotate` 时转向，目标失效或保持检查失败就退出。默认站定的 `RUNNING` 分支持续停步。[恐慌 helper](../../../../raw/current/scripts/brains/braincommon.lua#L87-L95) · [返家／面向回调](../../../../raw/current/scripts/brains/minotaurbrain.lua#L22-L58) · [节点次序](../../../../raw/current/scripts/brains/minotaurbrain.lua#L166-L174) · [活玩家搜索](../../../../raw/current/scripts/simutil.lua#L64-L90) · [动作提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55) · [面向](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) · [站定](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L29) |

## 常见陷阱与限制

- 跳砸计时存在时，恰好在计算攻击范围边界或更远的目标仍可满足该项门禁；距离恰好 15 必退。柱判断是距离和夹角筛选，用于决定是否跳砸。Brain 查的 `stunned` 是定时器名，而 SG 的硬直回调设置 `endstun` 并暂停 Brain。[判断顺序](../../../../raw/current/scripts/brains/minotaurbrain.lua#L97-L142) · [硬直接线](../../../../raw/current/scripts/stategraphs/SGminotaur.lua#L569-L584) · [停止理由](../../../../raw/current/scripts/entityscript.lua#L1104-L1127)
- 仇恨由本体 Combat 管理。距 `home` 达 40 时停止给重选函数提供候选；较近时在 25 内从带 `_combat` 且符合 `character`／`monster` 的对象中筛，排除 `chess`、`INLIMBO`、本体的领袖（若有 follower 组件）及 `CanTarget` 失败者。保持目标时 `running` 优先放行，否则须有 `home` 且距家严格小于 40。即使返家候选成立，只要目标尚在，`GoHomeAction` 仍不提交移动。[目标回调](../../../../raw/current/scripts/prefabs/minotaur.lua#L105-L109) · [重选与保持](../../../../raw/current/scripts/prefabs/minotaur.lua#L133-L160) · [安装](../../../../raw/current/scripts/prefabs/minotaur.lua#L548-L554) · [重选消费者](../../../../raw/current/scripts/components/combat.lua#L248-L284) · [重选距离](../../../../raw/current/scripts/tuning.lua#L624) · [返家动作](../../../../raw/current/scripts/brains/minotaurbrain.lua#L22-L30)

## 验证记录

- 2026-11-22，Steam buildid 26474873，核对宿主与启动、节点调度、跳砸与冲锋候选、事件与缓冲动作消费者、追击和返家门禁。
- 未覆盖寻路成功率、帧间调度偏差或模组替换行为节点后的结果。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
