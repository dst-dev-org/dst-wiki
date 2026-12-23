---
title: "暗影棋子状态图（SGshadow_bishop、SGshadow_knight、SGshadow_rook）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "对照暗影主教持续羽群、骑士长短挥击、战车传送范围攻击的实际结算，并查三型的晋阶帧、死亡广播与退场。"
aliases: [SGshadow_bishop, SGshadow_knight, SGshadow_rook, SGshadow_chesspieces, 暗影棋子状态图, 暗影棋子攻击帧, 暗影棋子晋阶帧, 暗影棋子死亡结算]
tags: [state-machine, event, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowchesspieces.lua, stategraphs/SGshadow_bishop.lua, stategraphs/SGshadow_knight.lua, stategraphs/SGshadow_rook.lua, stategraphs/SGshadow_chesspieces.lua, stategraphs/commonstates.lua, components/combat.lua, entityscript.lua, stategraph.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影棋子状态图（SGshadow_bishop、SGshadow_knight、SGshadow_rook）

## 快速判断

- [[reference/prefabs/shadowchesspieces|三型暗影棋子]]在主模拟按 `"SG"..name` 各自加载图。三图共用事件、晋阶和死亡状态构造，实际命中和帧表分别定义。 [主模拟安装](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L379-L385) · [接线](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L424-L434) · [共用事件表](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L434-L446)
- 对照[三型攻击](#三型攻击)时，区分起手接收的目标、出招时重取的对象、实际供战斗组件查找命中的位置。Brain 负责追击请求，伤害时点由状态图消费。 [攻击请求门禁](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L109-L121) · [[reference/mechanisms/ai/shadow_bishopbrain|行为树对照]]
- 晋阶在各型变身状态的指定帧应用，死亡先按当前等级分流演出，再由各型结算帧广播并按持久化条件掉表。 [死亡分流](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L139-L145) · [变身时序](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L181-L209) · [结算](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L301-L316)

## 关键流程

### 加载名与宿主

| 实际加载名 | 宿主与图内名 | 初始状态与共用入口 |
|---|---|---|
| `SGshadow_bishop` | `shadow_bishop`，图内名 `shadow_bishop` | 默认 `appear`，使用 `ShadowChess.CommonEventList`。 [图返回](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L239-L245) |
| `SGshadow_knight` | `shadow_knight`，图内名 `shadow_knight` | 默认 `appear`，使用同一事件表。 [图返回](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L163-L169) |
| `SGshadow_rook` | `shadow_rook`，图内名 `shadow_rook` | 默认 `appear`，使用同一事件表。 [图返回](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L100-L106) |

各图 `require` 的 `SGshadow_chesspieces.lua` 返回事件与状态等辅助函数表。`SetStateGraph` 会进入实际图的默认态。雕像、成品和发条腐化生成链随后显式进 `taunt`，入口见[[reference/prefabs/shadowchesspieces#场景生成|场景生成]]。 [公共模块入口](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L1) · [公共模块返回](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L434-L446) · [进入默认态](../../../raw/current/scripts/entityscript.lua#L1174-L1185) · [出场入态与完播](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L411-L429)

### 共用状态与事件

| 请求或状态 | 执行与转交 |
|---|---|
| `doattack` | `combat:TryAttack()` 在已有 `attack` 状态标签时直接返回 `true`，跳过 `CanAttack` 和事件派发。其余情况通过 `CanAttack` 才发 `doattack`。全图处理器实际消费时检查存活且无 `busy`、`attack`、`taunt`、`levelup` 状态标签，再把请求目标传给 `attack`。 [发请求门禁](../../../raw/current/scripts/components/combat.lua#L780-L795) · [返回与派发](../../../raw/current/scripts/components/combat.lua#L829-L842) · [全图门禁](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L109-L121) |
| `attacked`、`hit` | 全图判断存活、空出 `busy`、无待晋阶且不在硬直冷却后进 `hit`。`hit` 的局部 `doattack` 保存请求目标，局部处理优先于全图。解忙帧与完播时都先查待晋阶，再查缓存目标有效且双方存活，符合则转攻击。 [受击门禁](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L124-L135) · [硬直与缓存](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L244-L295) · [图派发顺序](../../../raw/current/scripts/stategraph.lua#L463-L479) |
| `levelup`、`idle` | 普通 `PushEvent` 先跑 Prefab 的实体监听，登记来源后再把事件排入 SG。图在存活、非 `busy` 且仍欠等级时进 `levelup`，`idle` 入态也会检查待晋阶。变身状态在应用帧反复调用 `LevelUp()`，直到补齐当时的待处理等级。 [派发顺序](../../../raw/current/scripts/entityscript.lua#L1312-L1344) · [接收条件](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L149-L164) · [图事件](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L98-L106) · [空闲与变身](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L159-L209) |
| `taunt` | 主教和战车使用公共构造，咆哮分别在第 12、30 帧。骑士自己的 `taunt` 默认播两轮，每轮第 30 帧咆哮，第二轮入态会尝试随机换成另一名范围内可攻击玩家。所有咆哮以及晋阶应用帧会向 15 单位内带 `chess_moonevent` 的对象发 `shadowchessroar`。带 `epic` 时才另触发 `epicscare`。 [共用咆哮](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L74-L95) · [公共 taunt](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L214-L239) · [主教帧](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L221-L223) · [战车帧](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L91-L93) · [骑士两轮](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L108-L147) |
| `locomote`、`onsink` | 普通移动启用 `walk_start`、`walk`、`walk_stop`。落水处理在允许溺水且活着时进 `sink`，公共 helper 会暂停 Brain。冲上岸后恢复，主教／骑士用 `appear` 动画，战车用 `teleport_pre` 接 `teleport_pst`。 [共用事件](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L434-L443) · [走路处理](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L406) · [落水门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2109-L2116) · [停 Brain](../../../raw/current/scripts/stategraphs/commonstates.lua#L2138-L2168) · [上岸状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2223-L2279) · [主教](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L242-L245) [骑士](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L166-L169) [战车](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L103-L106) |

### 三型攻击

各帧从所述状态的入态开始计。三型起手均调用 `StartAttack`，从此刻重启战斗冷却。主教和战车的 `DoAreaAttack` 以自身为中心搜索各自 `combat.hitrange` 内的对象，使用两图相同的排除标签表，包括 `playerghost`、`shadowchesspiece`、`shadowcreature` 等；战斗组件还检查目标资格。 [起手冷却](../../../raw/current/scripts/components/combat.lua#L763-L768) · [范围伤害消费](../../../raw/current/scripts/components/combat.lua#L1312-L1339) · [主教标签](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L8-L11) · [战车标签](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L5)

| 棋型／状态链 | 命中、转移与退出 |
|---|---|
| 主教 `attack` → `attack_loop` → `attack_loop_pst` → `attack_pst` | 起手仅记录有效请求目标，并在仍有效时刷新末次位置。第 8 帧挂 `noattack`、开无敌并生羽群。循环入态有记录位置才传送，目标仍有效时尝试跟到 0.5 单位内。若目标在请求排队到入态之间已失效，起手无位置可记，便原位开启范围伤害与 FX。范围伤害在循环入态 0.2 秒后首次尝试，此后每 0.5 秒。独立羽群任务在入态 0.5 秒后起，每 1.2 秒。130 帧到时转循环尾段，离开循环取消两任务。尾段动画结束尝试跳到参照点外约 8–10 单位的可行走点，优先用附近查不到活玩家的抽样点。`attack_pst` 第 21 帧清无敌、`noattack` 与 `busy`，提前离态也清无敌。 [排队](../../../raw/current/scripts/entityscript.lua#L1330-L1335) · [起手](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L22-L70) · [循环](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L75-L137) · [伤害与 FX 中心](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L8-L17) · [秒数](../../../raw/current/scripts/tuning.lua#L1615-L1619) · [撤离与清理](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L142-L215) |
| 骑士 `attack` → `attack_short` 或 `attack_long` | 起手改八向。起手完播时重读 `combat.target`，有目标且距离平方严格大于 `CalcAttackRangeSq() × 0.8` 才走长挥，否则走短挥。比较用的攻击范围平方含目标物理半径。短挥第 3 帧、长挥第 5 帧调用无目标实参的 `DoAttack()`，再从战斗组件取当时目标并走命中判定。短挥第 13 帧、长挥第 17 帧解 `busy`，正常与打断退出均恢复四向。 [分路](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L11-L45) · [短长挥](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L49-L104) · [攻击范围平方](../../../raw/current/scripts/components/combat.lua#L1014-L1024) · [取目标](../../../raw/current/scripts/components/combat.lua#L1120-L1132) · [实际判伤](../../../raw/current/scripts/components/combat.lua#L1147-L1153) |
| 战车 `attack` → `attack_teleport` | 起手缓存请求目标，第 19 帧加 `noattack` 并开无敌。传送态入态再查该对象有效才用它的即时位置传送，随后第 17 帧解除 `noattack`、关无敌并按本体此刻位置尝试范围伤害。传送目标失效时仍走这一伤害帧。第 34 帧解 `busy`，离开传送态时也关无敌。 [起手](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L10-L44) · [传送与命中](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L49-L85) |

### 晋阶与死亡帧

| 棋型 | `levelup` 音效／实际晋阶／解除 `busy` | 一级 `death`／二三级 `evolved_death` 的结算帧 |
|---|---|---|
| 主教 | 22／58／95 | 20／25。 [帧表](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L221-L233) |
| 骑士 | 20／61／91 | 12／30。 [帧表](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L153-L161) |
| 战车 | 20／60／88 | 10／38。 [帧表](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L91-L98) |

死亡按 `level == 1` 选 `death`，其余选 `evolved_death`。两个状态入态即停移动、去碰撞、加 `NOCLICK`，到本型结算帧先通知 25 单位内其他仍存活、带 `shadowchesspiece` 的对象，再在 `persists` 为真时先置假后掉表。动画结束时若还有延长声效任务则隐藏，最后一个任务清空后移除，否则当时移除。 [[reference/prefabs/shadowchesspieces#晋阶与恢复|来源过滤]] · [[reference/prefabs/shadowchesspieces#死亡掉落|等级掉落表]] · [分流](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L139-L145) · [广播与掉落](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L301-L316) · [死亡状态](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L321-L375) · [声效与移除](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L11-L51)

活动时 Brain 可以发送 `despawn`。此事件只对存活者令其入 `despawn`，该状态关持久化并播放离场，复用动画与声音结束后移除的逻辑。死亡广播与掉落事件装在 `death`、`evolved_death` 的时间线上。 [退场门](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L148-L156) · [消失状态](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L381-L406)

## 常见陷阱与限制

- 骑士的长短门槛比较平方距离，且只决定播哪段动画和尝试攻击的帧。尝试攻击时才重取目标，`DoAttack` 根据 `CanHitTarget` 结果继续结算或处理落空。 [选择动画](../../../raw/current/scripts/stategraphs/SGshadow_knight.lua#L29-L37) · [起手时有效性与距离](../../../raw/current/scripts/components/combat.lua#L780-L795) · [实际命中](../../../raw/current/scripts/components/combat.lua#L1059-L1098) · [落空](../../../raw/current/scripts/components/combat.lua#L1147-L1153)
- `noattack` 是状态标签，`SetInvincible` 作用于生命组件。主教、战车显式切换两者，诊断打断时需分别追状态和生命。 [主教开无敌](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L48-L52) · [主教恢复](../../../raw/current/scripts/stategraphs/SGshadow_bishop.lua#L196-L215) · [战车恢复](../../../raw/current/scripts/stategraphs/SGshadow_rook.lua#L65-L85)

## 验证记录

- 源码审阅：2026-11-22，`steam-buildid:26474873`。核验三个实际加载名、公共辅助模块、攻击和中断分支、咆哮、晋阶、死亡和消失的调度入口。
- 未覆盖：动画资源实际时长、跨端观感、地形导致的特定传送结果、深渊坠落实际运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
