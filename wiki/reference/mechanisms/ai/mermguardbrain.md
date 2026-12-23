---
title: "鱼人守卫行为树（mermguardbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查鱼人守卫何时优先领盔、低血等待治疗、追击或后撤，以及鱼人王召出的守卫何时回收。"
aliases: ["mermguardbrain", "鱼人守卫行为树", "鱼人守卫怎么领头盔", "鱼人守卫低血等治疗", "鱼人王召卫怎么回收"]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["brains/mermguardbrain.lua", "prefabs/merm.lua", "prefabs/mermking.lua", "prefabs/merm_supply_structures.lua", "prefabs/offering_pot.lua", "stategraphs/SGmerm.lua", "behaviourtree.lua", "behaviours/doaction.lua", "behaviours/leash.lua", "components/combat.lua", "components/inventory.lua", "entityscript.lua", "brain.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人守卫行为树（mermguardbrain）

## 快速判断

- **适用宿主。** [[reference/prefabs/merm|鱼人守卫]]的普通、变异与暗影三型都经主模拟的 `guard_master` 安装此 Brain 和 [[reference/stategraphs/SGmerm|SGmerm]]，包括 [[reference/prefabs/mermking#召卫回收与存档|鱼人之王]]召出的 `mermguard`。鱼人屋的木乃伊形态沿用同一图，追击优先级见 [[reference/mechanisms/ai/mummymermbrain#关键流程|鱼人木乃伊行为树]]。技能、索敌和掉落的实际配置看宿主，动作时序看 SG。[守卫接入](../../../../raw/current/scripts/prefabs/merm.lua#L1290-L1311) · [六种注册](../../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780) · [王的召卫](../../../../raw/current/scripts/prefabs/mermking.lua#L416-L434)
- **优先查节点顺序。** 恐慌、电栏与治疗交互在前，装备补给先于低血机制和追击。未获更高优先级行为时，才考虑协助领主、吃食、跟随等。[上半树](../../../../raw/current/scripts/brains/mermguardbrain.lua#L328-L364) · [下半树](../../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L425)
- **修改边界。** 根、主优先级和几个子优先级使用 `0.25` 秒的重选参数，实际到时由 `PriorityNode` 结合访问时刻决定。图在 `jumping` 状态暂停此树分支。Brain 的安装还受实体休眠、limbo 和停止门禁影响。[根门禁](../../../../raw/current/scripts/brains/mermguardbrain.lua#L421-L428) · [到时及选中节点](../../../../raw/current/scripts/behaviourtree.lua#L533-L559) · [重选与运行](../../../../raw/current/scripts/behaviourtree.lua#L582-L631) · [安装与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [开始调度](../../../../raw/current/scripts/brain.lua#L205-L218)

## 关键流程

### 优先级与动作边界

| 分支顺序 | 候选与实际动作 |
|---|---|
| 恐慌、电栏、面对治疗者 | 高优先级的恐慌节点和电栏回避先于其他行为。可面对附近正在对自己做 `HEAL` 的玩家：玩家是当前领主或有 `merm` 标签，且并非守卫的当前战斗目标。候选查找范围 20，读取玩家缓冲动作或远程交互，维持时重查操作。[顺序](../../../../raw/current/scripts/brains/mermguardbrain.lua#L328-L338) · [检测与维持](../../../../raw/current/scripts/brains/mermguardbrain.lua#L23-L25) · [治疗交互](../../../../raw/current/scripts/brains/mermguardbrain.lua#L153-L184) |
| 头盔 | 先尝试捡地上头盔，再考虑军械库；已有任意头部装备，或背包有符合头部装备槽的物品，都会失去取新护甲的资格。具体结算见下节。[资格](../../../../raw/current/scripts/brains/mermguardbrain.lua#L41-L65) · [接线顺序](../../../../raw/current/scripts/brains/mermguardbrain.lua#L340-L346) |
| 低血等援助 | 宿主须有战斗目标、领主有 `wurt_merm_flee`，且当前生命比例不高于 `0.2`。所选分支先尝试保持与目标的距离，其目标距取默认 8 与敌方攻击距离加 5 的较大值（目标无战斗组件则用 8），再面对领主／近处玩家，最后尝试停住求治。[阈值](../../../../raw/current/scripts/prefabs/merm.lua#L112-L113) · [宿主门禁](../../../../raw/current/scripts/prefabs/merm.lua#L1241-L1252) · [目标距离](../../../../raw/current/scripts/brains/mermguardbrain.lua#L267-L284) · [节点顺序](../../../../raw/current/scripts/brains/mermguardbrain.lua#L348-L356) |
| 追击、攻击与冷却后退 | 无目标或当前未进攻击冷却时访问 `ChaseAndAttack`。有目标且攻击在冷却时，另一分支用 `RunAway`，传入启动与停止距离 5 与 8。实际能否开招、命中或触发王冠闪避各由战斗和 SG 消费。[距离参数](../../../../raw/current/scripts/brains/mermguardbrain.lua#L9-L18) · [冷却分派](../../../../raw/current/scripts/brains/mermguardbrain.lua#L358-L364) · [冷却计时](../../../../raw/current/scripts/components/combat.lua#L126-L132) · [[reference/stategraphs/SGmerm#普通攻击从追击到命中|普通攻击链]] |
| 返王与帮工 | 受王召来的个体有返王标记时可触发回收。随后才尝试协助领主砍树、采矿。[返王分支](../../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L388) · [两项帮工](../../../../raw/current/scripts/brains/mermguardbrain.lua#L390-L398) |
| 供品、交易与进食 | 无领主且无月亮／暗影标签，才从 30 范围内选有有效召集者且容器非空的供品箱。接近后回调仍查箱实体有效，`AnswerCall` 再找海带和召集者，转给守卫并尝试招募及进食。供品分支之后才试面对交易玩家、选择吃食。吃食先查库存的可食物或月亮碎片。库存无候选且无领主时，才查有效地面上的食物，并过滤附近有惊吓源的目标。[供品资格和到达](../../../../raw/current/scripts/brains/mermguardbrain.lua#L289-L324) · [结算](../../../../raw/current/scripts/prefabs/offering_pot.lua#L216-L237) · [后续顺序](../../../../raw/current/scripts/brains/mermguardbrain.lua#L400-L410) · [进食候选](../../../../raw/current/scripts/brains/mermguardbrain.lua#L230-L256) · [[reference/prefabs/offering_pot#充当召集点并由鱼人吃掉供品|供品箱]] |
| 跟随、看人与徘徊 | 后续尝试跟领主、面对领主或附近玩家、以无领主时的已知 home 为徘徊中心。随机跟随目标距离的波动随忠诚升高缩小，上船时再乘 `0.2`。面对行为的 `facetime` 计时触发宿主的 `dontfacetime`。[尾部顺序](../../../../raw/current/scripts/brains/mermguardbrain.lua#L412-L425) · [跟随公式与家园位置](../../../../raw/current/scripts/brains/mermguardbrain.lua#L259-L274) · [面对目标](../../../../raw/current/scripts/brains/mermguardbrain.lua#L201-L222) · [宿主计时回调](../../../../raw/current/scripts/prefabs/merm.lua#L601-L605) |

### 军械库取用从候选到入库

1. **地面优先。** `PickupArmor` 在非 `busy` 且确实缺甲时，查 15 范围内带鱼人头盔标签的非 limbo 实体，优先高级头盔，返回 `PICKUP` 缓冲动作。获得装备时宿主仍查当前头部槽未被占用，才按标签自动尝试穿戴。[查找与动作](../../../../raw/current/scripts/brains/mermguardbrain.lua#L124-L149) · [距离常量](../../../../raw/current/scripts/brains/mermguardbrain.lua#L23-L25) · [物品入库时自动穿戴](../../../../raw/current/scripts/prefabs/merm.lua#L765-L779)
2. **军械库候选重查。** `GetClosestArmory` 在 15 内筛能供给的设施，遍历时优先选升级设施。Leash 以设施邻接点为目标，初始距离参数 `2.1`，内圈返回参数 2。接着 `CollectArmor` 重新检查缺甲，按自身位置在 `2.5` 范围重新选设施，再直接发 `merm_use_building`。它没有返回缓冲动作，`DoAction` 仍将本次访问标成 `FAILED`。[搜库与近距离重查](../../../../raw/current/scripts/brains/mermguardbrain.lua#L67-L122) · [节点接线](../../../../raw/current/scripts/brains/mermguardbrain.lua#L342-L346) · [Leash 两个阈值](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29) · [DoAction 返回处理](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43)
3. **到帧才交付。** 图的事件入口检查未死亡与非 `busy`。进入取用动作后第 13 帧检查目标有效，调用设施 `OnSupply`。设施再查容器、燃烧与材料，其他守卫先领空时可使本次无货。通过供给检查后，直接生成头盔，调用 `inventory:GiveItem`，然后扣材料。此时没有重查守卫是否缺甲，也不按 `GiveItem` 的返回值决定扣料。背包满后可能落地，也可能进入活动槽等其他库存分支。入库事件仍按当前头部槽空闲及物品标签尝试穿戴。[收事件](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L182-L186) · [取用帧](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L621-L644) · [供给检查与扣料](../../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L280-L307) · [库存后备](../../../../raw/current/scripts/components/inventory.lua#L1171-L1216) · [穿戴门禁](../../../../raw/current/scripts/prefabs/merm.lua#L765-L779) · [[reference/prefabs/merm-supply-structures#鱼人何时领取和使用|军械库供给]]。

### 王召守卫的回收

鱼人王直接生成普通 `mermguard` 后把自身写入 `guard.king`。王放弃目标时尝试清掉这些守卫的战斗目标，并设 `return_to_king`。守卫树运行到返王分支时重查王。如果缺失、无效或已死，清回收标记，已有王引用时调用其 `OnGuardDeath` 去登记，然后清王引用。条件成立时用 Leash 向王走，进入近距动作后造水花并移除自己。王生成守卫或从存档恢复登记时，分别订阅守卫的 `death`、`onremove` 和 `enterlimbo`。守卫进入 limbo 时监听直接移除它。若 `onremove` 仍登记，王的可用名额增加 1，最多 4，然后注销这组监听。若先收到 `death`，或 Brain 检查到王失效且仍有引用而调用 `OnGuardDeath`，登记和监听已注销，之后移除不会返还名额。[生成、回收事件与名额](../../../../raw/current/scripts/prefabs/mermking.lua#L377-L455) · [读档重新挂接](../../../../raw/current/scripts/prefabs/mermking.lua#L534-L558) · [树上条件与副作用](../../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L388) · [Leash 状态](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)

## 常见陷阱与限制

- **冷却退避和受击闪避各有入口。** 这一棵树按 `InCooldown()` 选择跑离目标。命中伤害是否被闪避、是否播放后跳要检查 `attackdodger` 与事件进入状态图的条件。[Brain 退避](../../../../raw/current/scripts/brains/mermguardbrain.lua#L358-L364) · [SG 事件](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L118-L122) · [[reference/stategraphs/SGmerm#守卫木乃伊与暗影鱼人的战斗差异|守卫后跳]]
- **候选与运行中的复核分开。** `WhileNode` 把条件放在并行节点，树访问时可令分支失效。`IfNode` 用顺序节点，正在运行的后续节点走自己的检查；确认供品已扣、装备已发或守卫已回收时看实际消费者。[两个节点的区别](../../../../raw/current/scripts/behaviourtree.lua#L767-L789) · [供品消费](../../../../raw/current/scripts/prefabs/offering_pot.lua#L220-L237) · [供给消费](../../../../raw/current/scripts/prefabs/merm_supply_structures.lua#L298-L324)

## 验证记录

- 源码审阅：2026-11-22，Steam build `26474873`。核对三种守卫宿主、节点次序、取盔与低血门禁、供品和返王消费者。
- 未覆盖：电栏与帮工公共 helper 内部、物理寻路与联机运行时调度。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
