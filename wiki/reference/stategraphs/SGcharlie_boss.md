---
title: "藏影女王状态图（SGcharlie_boss）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查藏影女王的起身保护、咆哮与反射开关、受击反击和三路召唤帧，以及 death2 第 176 帧掉落和暗影憎恶生成。"
aliases: ["SGcharlie_boss", "藏影女王状态图", "藏影女王反射开关帧", "藏影女王藤蔓反击帧", "藏影女王三路攻击帧", "藏影女王死亡掉落帧"]
tags: [state-machine, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGcharlie_boss.lua", "stategraphs/commonstates.lua", "stategraphs/SGshrouden.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_boss_trial.lua", "prefabs/charlie_boss_minions.lua", "components/health.lua", "components/combat.lua", "components/charlie_tracker.lua", "entityscript.lua", "simutil.lua", "aoeutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 藏影女王状态图（SGcharlie_boss）

## 快速判断

- [[reference/prefabs/charlie_boss|藏影女王]]主模拟安装 `SGcharlie_boss`。图名 `charlie_boss`，初态 `init` 初始化近期施害者记录后进 `idle`。竞技场布局生成女王时另明确切到 `spawn`。恐怖猎手的图见[[reference/stategraphs/SGstage-performers#恐怖猎手的起跑扑击和移除|恐怖猎手的起跑、扑击和移除]]。[主模拟安装](../../../raw/current/scripts/prefabs/charlie_boss.lua#L937-L957) [SG 及 Brain 接线](../../../raw/current/scripts/prefabs/charlie_boss.lua#L994-L1000) [默认初态](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L162-L171) [图注册](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1242-L1244) [场地入口](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L175-L180)
- 女王的血量与模式资格由 Prefab 决定。图驱动咆哮、攻击和受击并消费资格，召唤载体各自结算命中。读帧数时从所在状态的入态起算。[模式切换](../../../raw/current/scripts/prefabs/charlie_boss.lua#L366-L413) [图的攻击和受击事件](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L31-L74) [召唤传参](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L91-L109)

## 起身与战斗事件

| 入口 | 门禁、时点和结果 | 证据 |
|---|---|---|
| `spawn → spawn_loop → spawn_pst` | 三态均带 `spawning`、`busy`、`noattack`、`temp_invincible`、`nointerrupt`，生命组件读取 `temp_invincible`。`spawn` 动画完结传 2 入循环。场内判定为真且中庭房间集无活玩家时，入循环就把轮数清到 0。轮数大于 3 且本轮还未拉仇时，近身查询从整个 `AllPlayers` 取最近的可见活玩家，距离严格小于 6 才记下尝试并调用 `SetTarget`。轮数达到 15 或本轮记过拉仇尝试时，在本轮超时后起身。 | [进场](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L210-L247) [轮数、拉仇与超时](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L251-L307) [最近玩家入口](../../../raw/current/scripts/entityscript.lua#L1457-L1460) [全玩家查询](../../../raw/current/scripts/simutil.lua#L64-L85) [暂时无敌消费](../../../raw/current/scripts/components/health.lua#L486-L490) |
| `spawn_pst` | 第 10 帧做范围工作、抛物并尝试熄灭被抛的燃烧物。第 17 帧另以普通、位面基础伤害暂设为 0 的范围攻击击退，再抛物和灭火。第 62 帧震屏、惊吓，第 108 帧退出到 `idle`，离态恢复音乐功用和相机等级。 | [起身全段](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L312-L377) |
| `locomote`／`doattack` | 通用走路处理允许 `walk`，正常攻击事件须存活且不忙，目标从事件参数或当前战斗目标取得且要有效。已请求咆哮时先进 `taunt`。反射已生效且咆哮冷却过后，另有 50% 分支改咆哮。其余进入 `attack`。 | [选择及事件](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L8-L74) [走路处理](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407) [公共步态定义](../../../raw/current/scripts/stategraphs/commonstates.lua#L678-L730) |
| `attacked → hit` | 反射中遇到伤害为 0 的远程事件会提前返回。还活着时优先尝试电击分支。藤蔓反击需有资格、能选中来源。距离须严格小于基准距离加来源的物理半径，远程武器的基准为 4，其他来源为 5。允许非忙、`caninterrupt`，或模式切换已启用且当前态有 `canforcecounter`。普通受击只在非忙或可打断并通过受击冷却时转 `hit`。 | [范围与门禁](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L31-L68) [严格距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441) |
| `hit` 中转 | 第 8 帧再查资格、待反击标志与强制咆哮，够条件跳 `vine_counterattack`。第 10 帧先处理强制咆哮，再尝试已排队的攻击，其次在攻击冷却许可时查近期施害者与场地侧别，均未转态才解除 `busy`。忙时有效的 `doattack` 先缓存目标。动画结束退回 `idle`。 | [帧与局部事件](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L558-L624) |

## 咆哮、三路召唤和藤蔓反击

| 状态 | 时间线与命中归属 | 证据 |
|---|---|---|
| `taunt` | 入态按模式及是否想反射选普通咆哮、空中咆哮或藤蔓咆哮。第 23 帧惊吓并将实际反射开关与当前资格对齐。离态也调用同一开关，两处都受有目标或待脱战条件限制。第 26 帧只在模式切换启用时派招，反射已开就排出 10 个生成偏移，每 3 帧周期从中取一个，按候选和点位回退生成反射表现。另一分支从本体周围生成 7 条藤蔓。第 70 帧可打断，第 75 帧解除忙态。 | [入态和弹位消费](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L381-L454) [帧及离态](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L466-L554) [藤蔓数量](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L142-L160) [反射资格开关](../../../raw/current/scripts/prefabs/charlie_boss.lua#L336-L364) |
| `attack` | 入态缓存有效目标与朝向。第 8 帧停止写回本体朝向，第 22 帧停止追踪目标。第 33／37／40 帧分别生中央和两侧的 minion，在每个位置同时放落焰。三只共用第 33 帧建出的目标表，已计入的目标在同轮跳过。载体初始化当场按基准半径 2.4 扫击，此后只要载体仍在且施法者有效，落地后仍继续检测，至落地帧 +3 的任务撤掉更新。落地回调只停移动并放落焰。第 33 帧取消 `canforcecounter` 并重启冷却，第 40 帧可打断，第 59 帧解除忙态。 | [目标跟踪](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L641-L682) [三次发射帧](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L696-L718) [生成与传表](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L91-L109) [范围更新](../../../raw/current/scripts/prefabs/charlie_boss_minions.lua#L56-L62) [落地与初始化](../../../raw/current/scripts/prefabs/charlie_boss_minions.lua#L70-L102) [停止检测的任务](../../../raw/current/scripts/prefabs/charlie_boss_minions.lua#L156-L161) [范围去重](../../../raw/current/scripts/aoeutil.lua#L95-L139) |
| `vine_counterattack` | 第 19 帧建基准半径 6 的 AOE 并执行一次工作和抛物。后续有效更新用同一个目标表结算范围攻击，数值命中记录以 0.65 秒为同目标重击间隔，过期后须重新通过范围与可选中门。第 39 帧撤掉检测数据。七条移动藤蔓另受模式切换已启用且藤蔓资格仍在的限制，命中由[[reference/prefabs/charlie_boss#竞技场投放与随从清退|藤蔓载体]]以武器方式处理。第 40 帧可打断，动画结束回 `idle`。 | [反击入态与时间线](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L732-L778) [范围参数和场地过滤](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L117-L131) [AOE 参数和重击](../../../raw/current/scripts/aoeutil.lua#L95-L146) |

## 死亡演出、掉落与交接

1. 通用 `death` 回调把女王图送入 `death`。若此前已记 `looted`，立即跳到 `death_spawn_shrouden`。普通路径播放名为 `death_beta` 的动画，完结进入 `death2`。源码中另有块注释内同名旧状态，其计时牌生成调用不运行。[公共死亡事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) [注释内旧状态和现行入口](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L782-L895)
2. `death2` 第 0、23、47 帧配合墙更新完成向出生锚移动。第 47、52 帧处理附近工作、抛物和灭火，第 52 帧击退前暂将普通与位面基础伤害置零。第 176 帧调用 `DropDeathLoot` 并置 `looted = true`。掉落表与读档边界见[[reference/prefabs/charlie_boss#死亡掉落与暗影憎恶交接|本体死亡与交接]]。[回出生锚](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L923-L1007) [范围效果及落物](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1009-L1039)
3. 动画完结时，只有竞技场内有 `charlie_tracker` 且其报告未击败才跳 `death_charlie`，否则跳 `death_no_charlie`。两路分别在各自第 102 帧、第 2 帧转入 `death_spawn_shrouden`。普通演出路径设图超时为 0。跳过演出的已落物路径隐藏女王并设超时为 1 帧。[演出门](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1044-L1055) [击败状态读取](../../../raw/current/scripts/components/charlie_tracker.lua#L18-L24) [含查理](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1099-L1109) [另一演出](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1149-L1153) [两种等待](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1170-L1187)
4. 超时后生成[[reference/prefabs/shrouden#生成与竞技场交接|暗影憎恶]]，优先用出生锚，缺锚时且在竞技场内才取场地中心，无可用位置再用女王当前位置。女王调用后继的范围筛选交接接口，再令其进入 `spawn`，在竞技场内另从自身发 `track_charlie_boss` 交给试炼。女王此时若仍有可见动画在播，则撤持久化并等动画队列结束移除。其余直接移除。最终击败事件由憎恶自己的图发出。[生成及清理](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1189-L1225) [最终事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1257-L1262)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核对实际宿主、出生保护、攻击／反击状态门、目标取得、投放、帧结算及场地交接。
- 未覆盖：逐帧资源、完整击退与 AI 分支、跨端画面一致性和第三方状态图替换。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
