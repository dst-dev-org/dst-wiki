---
title: "蜘蛛女王状态图（SGspiderqueen）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "蜘蛛女王的近击、破巢入场、产仔循环与活体结巢，以及女王尸体在复苏启动时处于唤醒状态所走的变异流程。"
aliases: ["SGspiderqueen", "蜘蛛女王状态图", "蜘蛛女王攻击帧", "蜘蛛女王结巢动画"]
tags: [state-machine, creature, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGspiderqueen.lua", "stategraphs/commonstates.lua", "prefabs/spiderqueen.lua", "prefabs/spiderden.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "prefabs/moonspiderden.lua", "brains/spiderqueenbrain.lua", "components/incrementalproducer.lua", "components/combat.lua", "components/health.lua", "componentutil.lua", "mainfunctions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛女王状态图（SGspiderqueen）

## 快速判断

- 主模拟的活蜘蛛女王和独立尸体共用脚本 `SGspiderqueen`。构造请求这个加载名，脚本返回图名 `spiderqueen`、入口 `init`。公共入口按 `is_corpse` 分到 `corpse_idle` 或 `idle`。[活体接线](../../../raw/current/scripts/prefabs/spiderqueen.lua#L223-L224) [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L490-L509) [尸体接线](../../../raw/current/scripts/prefabs/corpses.lua#L679-L685) [安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) [图名](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L339-L341) [初始分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- 行为树决定何时尝试产仔或结巢，SG 决定具体帧和动画结束时的执行。近击以第 28 帧的 `DoAttack` 为结算入口。下面的帧数均从对应状态开始计。[行为入口](../../../raw/current/scripts/brains/spiderqueenbrain.lua#L51-L67) [攻击时间线](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L53-L74) [产仔结算](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L183-L218)

## 关键流程

### 战斗与受击

| 入口 | 状态与实际结果 |
| --- | --- |
| `combat:TryAttack()` → `doattack` | `TryAttack` 通过攻击条件后发事件。活体处于非 `busy`，或处于 `hit` 且无 `electrocute` 标签时，事件进入 `attack`。处理器不读取事件携带的目标。[动作发送](../../../raw/current/scripts/components/combat.lua#L829-L843) [事件门禁](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L17-L21) |
| `attack`（`attack`、`busy`） | 入场停物理、`StartAttack` 开始冷却、播 `atk`。第 0、25、28 帧分别调用 `PerformBufferedAction` 并播对应音效。第 28 帧另调无参数的 `combat:DoAttack()`，此刻读当前 `combat.target`，按目标有效性、防御和距离等检查尝试命中，普通动画结束回 `idle`。[攻击时间线](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L53-L75) [冷却入口](../../../raw/current/scripts/components/combat.lua#L763-L768) [目标与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1097) |
| `attacked` | 活体先尝试公共电击处理。电击未接管时，依次检查 `nointerrupt`、`attack`、`electrocute` 标签和 `HitRecoveryDelay(inst, nil, math.huge)`，通过则进入 `hit` 并刷新受击时间。原版这条硬直时间限制由投射物触发，具体时间见下文。`freeze` 等公共事件有各自的入口。[事件门禁](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L5-L25) [受击状态](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L77-L92) [电击入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L282-L297) [冰冻入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L51-L59) |

### 破巢、产仔与结巢

| 入口 | 状态与实际结果 |
| --- | --- |
| 普通蜘蛛巢生成女王 | 巢设置好新女王的位置后显式进入 `birth`。`birth` 带 `busy` 与 `nointerrupt`，播 `enter`，动画结束回 `idle`。[生成接入](../../../raw/current/scripts/prefabs/spiderden.lua#L232-L254) [入场状态](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L138-L159) |
| 行为树选中产仔 | `poop_pre` 动画结束进入 `poop_loop`，第 10 帧在组件仍存在时调 `TryProduce`，该方法再次检查预算。每轮动画结束重新调 `CanProduce`，有预算即再进 `poop_loop`，否则进 `poop_pst` 再回 `idle`。三段都带 `busy`、`nointerrupt`。`poop_loop` 和 `poop_pst` 进场以镜头朝向设旋转，产仔的位置随后由宿主回调根据当时朝向计算。[状态链](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L161-L236) [生产组件](../../../raw/current/scripts/components/incrementalproducer.lua#L20-L49) [落点函数](../../../raw/current/scripts/prefabs/spiderqueen.lua#L77-L96) |
| 行为树选中活体结巢 | `makenest` 带 `busy`、`nointerrupt`，入场停物理并播 `cocoon`，第 15 帧播放叫声。`animover` 时先清碰撞、移除女王，再生成新 `spiderden`、播放 `cocoon_small` 并用女王的世界位置定位。巢位门禁见 [[reference/mechanisms/ai/spiderqueenbrain#关键流程|行为树]]。[调用](../../../raw/current/scripts/brains/spiderqueenbrain.lua#L57-L61) [结巢状态](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L110-L135) [一级巢注册](../../../raw/current/scripts/prefabs/spiderden.lua#L838-L840) |

### 死亡与尸体状态

- 普通 `death` 事件进入 `death`，状态入场移除碰撞并调用 `DropDeathLoot`。死亡动画播放完且生命组件标记留尸时，进入公共 `corpse`，其中尝试替换成由图名拼出的 `spiderqueencorpse`。待转换的活体进入实体休眠时也可强制走这一步。独立尸体初始化后进 `corpse_idle`，啃咬事件可进入 `corpse_hit`。[死亡事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) [死亡状态](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L238-L254) [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899) [公共替换](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2582) [休眠转换](../../../raw/current/scripts/components/health.lua#L556-L564) [尸体事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2901-L2920)
- 仍可留存的女王尸体启动复苏时若处于唤醒状态，会进入 `corpse_prerift_mutate` 并播放 `spider_queen_reviving`。若状态持续到第 93 帧，便生成破碎蜘蛛洞，复制尸体位置和旋转，调用巢的 `OnMutatePost` 播放入场，再由尸体调用 `DropCorpseLoot`。此后尸体取消持久化，动画结束或实体休眠时移除。[启动](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279) [本图配置](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L332-L336) [公共状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2662-L2711) [巢入场回调](../../../raw/current/scripts/prefabs/moonspiderden.lua#L319-L333)
- 复苏启动时若已休眠，会直接替换并移除尸体，跳过 `OnMutatePost` 与 `DropCorpseLoot`。若已进入变异状态但在第 93 帧前休眠，尸体会排一个零延迟任务重新调用 `StartLunarMutation`。届时仍休眠就直接替换，期间唤醒则会取消未执行的任务。实体唤醒本身只处理任务取消，正常复苏由计时事件触发。详见 [[reference/prefabs/spiderqueen#死亡留尸与月亮变异|女王生命周期]]。[休眠和唤醒](../../../raw/current/scripts/prefabs/corpses.lua#L342-L357) [复苏计时](../../../raw/current/scripts/prefabs/corpses.lua#L359-L382) [分流](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279) [直接替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)
- 状态图还接入行走与睡眠、冻结与电击、沉没与落入虚空的公共分支。活体用的 `idle`、`hit`、`taunt` 则是本图自己定义的状态。[事件安装](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L22-L32) [状态定义](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L34-L51) [受击及挑衅](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L77-L108) [公共状态安装](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L257-L291)

## 常见陷阱与限制

- 本版活体工厂读成 `TUNING.SPIDERQEEN_HIT_RECOVERY`，实际定义为 `SPIDERQUEEN_HIT_RECOVERY`，因此公共 helper 取默认基础值 0.75 秒。在通过电击和状态标签门禁后，非投射受击在时间窗内仍可凭 `math.huge` 上限进入 `hit`。投射物的次数倍率为 0，会移除这项豁免。非带电投射物窗口为 1.5 秒，带电投射物对非电免疫的女王沿用 0.75 秒。即使在投射物窗口内，女王处于 `idle` 且自身攻击仍在冷却时也可出现受击反应。`hit` 和 `electrocute` 入场都会更新该窗口读取的时间戳。[工厂读键](../../../raw/current/scripts/prefabs/spiderqueen.lua#L226) [女王常量](../../../raw/current/scripts/tuning.lua#L2021) [公共常量](../../../raw/current/scripts/tuning.lua#L110-L112) [SG 参数](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L5-L14) [攻击类别](../../../raw/current/scripts/components/combat.lua#L591-L598) [免疫判定](../../../raw/current/scripts/componentutil.lua#L22-L24) [计数与时间窗](../../../raw/current/scripts/stategraphs/commonstates.lua#L93-L142) [更新时间戳](../../../raw/current/scripts/stategraphs/commonstates.lua#L160-L162) [电击入场](../../../raw/current/scripts/stategraphs/commonstates.lua#L1511-L1538)
- 要改变产仔次数和间隔，应先确认 [[reference/components/incrementalproducer#关键接口|生产组件的预算规则]]。动作可在旧预算尚存时连续循环，动画的第 10 帧只发起一次生产尝试。[重查与续轮](../../../raw/current/scripts/stategraphs/SGspiderqueen.lua#L196-L215) [预算](../../../raw/current/scripts/components/incrementalproducer.lua#L20-L49)

## 验证记录

- 源码审阅于 2026-11-22，Steam build 26474873。核对活体与尸体装配、攻击目标与实际帧、受击、破巢、产仔、结巢、死亡及变异链。
- 未穷举公共移动、睡眠、入水、读档和事件竞态，也未验证动画资源长度或运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
