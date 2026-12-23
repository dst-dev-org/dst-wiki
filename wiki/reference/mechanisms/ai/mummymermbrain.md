---
title: "鱼人木乃伊行为树（mummymermbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查鱼人屋生成的鱼人木乃伊如何切换 Brain、先步行再冲刺，以及扑击与徘徊中心的来源。"
aliases: ["mummymermbrain", "鱼人木乃伊行为树", "鱼人木乃伊什么时候冲刺", "鱼人木乃伊怎么追玩家"]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["brains/mummymermbrain.lua", "prefabs/merm.lua", "prefabs/mermhouse.lua", "stategraphs/SGmerm.lua", "behaviourtree.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "components/combat.lua", "components/knownlocations.lua", "entityscript.lua", "brain.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 鱼人木乃伊行为树（mummymermbrain）

## 快速判断

- **适用宿主。** 木乃伊鱼人屋放出支持 `MakeMummyMerm` 的普通鱼人时，主模拟在原 [[reference/prefabs/merm#形态转换|鱼人实体]]改 Brain 和外观，设置 `inst.mummy`，沿用原 [[reference/stategraphs/SGmerm|SGmerm]]。同图的 [[reference/mechanisms/ai/mermguardbrain#关键流程|守卫 Brain]] 优先处理军械库与低血求治，本树依步行状态时钟选择追击。带标记的存档在万圣夜读入也可调用转换。[鱼人屋触发](../../../../raw/current/scripts/prefabs/mermhouse.lua#L134-L147) · [存档恢复](../../../../raw/current/scripts/prefabs/merm.lua#L710-L727) · [安装和标记](../../../../raw/current/scripts/prefabs/merm.lua#L1343-L1364) · [共享图分派](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L104)
- **查追人和扑击。** 找目标看宿主 `MummyRetargetFn`，决定是走、跑还是徘徊看 Brain，扑击尝试和退出清理看 SG。[主动索敌](../../../../raw/current/scripts/prefabs/merm.lua#L1334-L1341) · [树结构](../../../../raw/current/scripts/brains/mummymermbrain.lua#L21-L43) · [[reference/stategraphs/SGmerm#守卫木乃伊与暗影鱼人的战斗差异|扑击关键帧]]
- **切换边界。** `SetBrain` 停旧树，按实体睡眠、limbo 等门禁决定是否立即创建和启动新树。生效后 `OnInitializationComplete` 在尚无 `home` 坐标时记录当前位置，保留已知 `home` 用作徘徊中心。房屋的 `homeseeker` 归属另由管理住民的一端维护。[设置与启动](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [启动回调](../../../../raw/current/scripts/brain.lua#L205-L218) · [记住位置](../../../../raw/current/scripts/brains/mummymermbrain.lua#L45-L47) · [保留已有位置](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73)

## 关键流程

| 优先级 | 检查与结果 |
|---|---|
| 根门禁 | 带 `jumping` 状态标签时，外层 `WhileNode` 门禁挡住走／跑／徘徊子树。两层 `PriorityNode` 的重评参数是 `0.5` 秒，节点仍按调度决定实际访问时刻。[根与子树](../../../../raw/current/scripts/brains/mummymermbrain.lua#L21-L43) · [到时重选](../../../../raw/current/scripts/behaviourtree.lua#L533-L559) · [重选实现](../../../../raw/current/scripts/behaviourtree.lua#L582-L631) · [While 构造](../../../../raw/current/scripts/behaviourtree.lua#L767-L777) |
| 步行追击 | 有战斗目标、当前 SG 没有 `running` 且当前状态的 `hn_walk_t0` 未设或经过时间不超过 3 秒时，优先访问带 `walk=true` 的 `ChaseAndAttack`。计时由有目标时进入 `hn_walk` 初始化，走路循环传回时间戳。此窗口跟具体状态绑定。[决策资格](../../../../raw/current/scripts/brains/mummymermbrain.lua#L25-L34) · [状态时钟](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L1124-L1149) · [走跑参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) · [向目标移动](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L71-L96) |
| 奔跑追击 | 前一支未选中且战斗不在冷却时，访问另一 `ChaseAndAttack`，走跑参数留空，普通向目标移动按跑处理。两节点都给追击上限参数 30 秒、放弃距离参数 30。节点在未命中等情形另有停止条件，命中或未命中事件都会清掉追击时间记录。[追击配置](../../../../raw/current/scripts/brains/mummymermbrain.lua#L5-L15) · [奔跑条件](../../../../raw/current/scripts/brains/mummymermbrain.lua#L35-L38) · [命中和未命中监听](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L13-L18) · [重置回调](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L30-L34) · [追击与放弃](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L71-L117) · [冷却](../../../../raw/current/scripts/components/combat.lua#L126-L132) |
| 徘徊 | 两追击分支未选中时，围绕已知的 home 用距离参数 20 徘徊，步行时段按 4 秒加最多 1 秒随机值配置，不设置轮间等待。[徘徊配置](../../../../raw/current/scripts/brains/mummymermbrain.lua#L5-L15) · [节点与 home](../../../../raw/current/scripts/brains/mummymermbrain.lua#L35-L47) · [走停消费](../../../../raw/current/scripts/behaviours/wander.lua#L28-L70) · [步行时间](../../../../raw/current/scripts/behaviours/wander.lua#L192-L194) · [已知位置写入](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) |

## 常见陷阱与限制

- **步行门槛使用状态时钟。** 追击资格读取当前 `statemem`。即使战斗目标早已设定，步行窗口仍从有目标时进入 `hn_walk` 的状态起算，循环把该值传给下一轮。改步行动画或插入过渡状态前，检查时间戳是否仍被保留。[Brain 的读法](../../../../raw/current/scripts/brains/mummymermbrain.lua#L25-L34) · [状态进出](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L1100-L1149)
- **换树后再查击中。** 宿主把索敌改成最近活玩家与距离阈值检查，设置近战范围，清旧目标。图在 `inst.mummy` 时优先找扑击状态，进入后第 12 帧才尝试出手。[索敌条件](../../../../raw/current/scripts/prefabs/merm.lua#L1334-L1341) · [宿主战斗接线](../../../../raw/current/scripts/prefabs/merm.lua#L1374-L1383) · [索敌阈值配置](../../../../raw/current/scripts/tuning.lua#L9854) · [扑击分派](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L58) · [扑击时间线](../../../../raw/current/scripts/stategraphs/SGmerm.lua#L1237-L1309)

## 验证记录

- 源码审阅：2026-11-22，Steam build `26474873`。核对房屋和存档触发、Brain 安装、走跑门禁、SG 时钟与扑击入口。
- 未覆盖：活动启用配置、实际地图寻路和联机表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
