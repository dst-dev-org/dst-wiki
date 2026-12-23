---
title: "蚁狮行为树（antlionbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "战斗蚁狮先检查围墙冷却期间的高优先吃石，再尝试站立攻击、普通吃石与退战计时。攻击与回血请求由战斗状态图接收和执行。"
aliases: ["antlionbrain", "蚁狮 AI", "蚁狮吃石条件", "蚁狮退战条件", "蚁狮选敌", "蚁狮站立攻击"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: ["brains/antlionbrain.lua", "prefabs/antlion.lua", "entityscript.lua", "mainfunctions.lua", "brain.lua", "behaviourtree.lua", "behaviours/standandattack.lua", "components/combat.lua", "simutil.lua", "stategraphs/SGantlion_angry.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 蚁狮行为树（antlionbrain）

## 快速判断

- [[reference/prefabs/antlion|蚁狮]]只在进入战斗时装此 Brain，退战时卸下。Brain 决定请求何种动作，[[reference/stategraphs/SGantlion_angry|战斗状态图]]负责施法、回复和退战门禁。 [安装](../../../../raw/current/scripts/prefabs/antlion.lua#L284-L321) · [卸载](../../../../raw/current/scripts/prefabs/antlion.lua#L364-L376) · [树根](../../../../raw/current/scripts/brains/antlionbrain.lua#L20-L37) · [动作事件](../../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L122-L154)
- 根按 0.5 秒的设定周期重评优先级，站立攻击节点运行时请求 0.125 秒休眠。根等下一次全量重评期间，可以继续访问上次选中的运行节点。 [根配置](../../../../raw/current/scripts/brains/antlionbrain.lua#L20-L35) · [优先级实现](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) · [攻击节点节奏](../../../../raw/current/scripts/behaviours/standandattack.lua#L50-L79)

## 关键流程

| 优先级 | 进入条件 | 请求与继续条件 |
|---|---|---|
| 1. 高优先吃石 | 受伤、`wall_cd` 活跃、距最近一次受击严格大于 6 秒。 | `WhileNode` 条件成立后发 `eatrocks`，动作节点即报告 `SUCCESS`。状态图在忙时只登记请求，回到可执行状态后才吃。 [条件](../../../../raw/current/scripts/brains/antlionbrain.lua#L9-L24) · [受击时间读取](../../../../raw/current/scripts/components/combat.lua#L867-L869) · [节点返回](../../../../raw/current/scripts/behaviourtree.lua#L259-L267) · [状态图](../../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L127-L175) |
| 2. `StandAndAttack(self.inst)` | `READY` 先验证现有目标。宿主未向此节点传入寻敌回调或超时。 | 有目标发战吼并进 `RUNNING`，之后按当前目标尝试攻击。目标消失或失效则 `FAILED`、清目标，目标死亡则 `SUCCESS`、清目标。 [安装位置](../../../../raw/current/scripts/brains/antlionbrain.lua#L20-L26) · [节点](../../../../raw/current/scripts/behaviours/standandattack.lua#L1-L15) · [状态与行为](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L79) |
| 3. 普通吃石 | 前面分支让位，蚁狮受伤。 | 同样发 `eatrocks`。实际第 38、59 帧结算和可打断性见 [[reference/stategraphs/SGantlion_angry#受击吃石与退战|战斗图的吃石动作]]。 [低优先条件](../../../../raw/current/scripts/brains/antlionbrain.lua#L9-L11) · [分支位置](../../../../raw/current/scripts/brains/antlionbrain.lua#L20-L31) |
| 4. 退战序列 | 上述分支都让位。 | 重置攻击间隔到默认 4 秒，启动 10 秒等待，达到期限后发 `antlionstopfighting`。更高分支在重评时接管会重置此序列。 [等待及事件](../../../../raw/current/scripts/brains/antlionbrain.lua#L3-L7) · [序列](../../../../raw/current/scripts/brains/antlionbrain.lua#L27-L35) · [间隔配置](../../../../raw/current/scripts/tuning.lua#L3285-L3289) · [等待与重置](../../../../raw/current/scripts/behaviourtree.lua#L273-L336) · [优先级抢占](../../../../raw/current/scripts/behaviourtree.lua#L589-L623) |

### 选敌和施法分工

- `StandAndAttack` 消费已存在的目标。起手从战斗贡品的送礼者尝试设置，受击时宿主可尝试换成近处的攻击者。战斗组件另以 3 秒为周期重选目标，候选是距离小于默认 15 单位的最近存活可见玩家。不同于当前目标且无 `notarget` 的候选直接交给 `SetTarget`，实际切换还要过该方法的门禁。 [宿主重选与换目标](../../../../raw/current/scripts/prefabs/antlion.lua#L235-L258) · [定期注册](../../../../raw/current/scripts/prefabs/antlion.lua#L296-L301) · [贡品目标](../../../../raw/current/scripts/prefabs/antlion.lua#L331-L344) · [选人范围](../../../../raw/current/scripts/simutil.lua#L64-L81) · [默认范围](../../../../raw/current/scripts/tuning.lua#L3290) · [重选消费](../../../../raw/current/scripts/components/combat.lua#L248-L284) · [提交目标](../../../../raw/current/scripts/components/combat.lua#L471-L480)
- 节点在有效目标分支持续运行，即使一次 `TryAttack()` 因距离、冷却或忙碌尚未发出 `doattack`。组件处理是否发请求，状态图按当前目标与 `wall_cd` 选围墙或沙刺，生成物另行判伤。 [节点持续条件](../../../../raw/current/scripts/behaviours/standandattack.lua#L50-L79) · [发起条件](../../../../raw/current/scripts/components/combat.lua#L780-L795) · [TryAttack](../../../../raw/current/scripts/components/combat.lua#L829-L843) · [选招](../../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L19-L30)

### 实体休眠与卸载

`SetBrain` 记录构造器，实体在休眠、待休眠或 `INLIMBO` 时延后启用。正常启动由 `Brain:_Start_Internal` 调用 `OnStart` 建树。实体休眠停掉 Brain，唤醒后满足条件才重建；旧树停止时会注销 `StandAndAttack` 的打击与未命中事件监听。蚁狮休眠期间的回血和退战由宿主另排任务，唤醒取消。 [安装与禁启](../../../../raw/current/scripts/entityscript.lua#L1129-L1172) · [启动](../../../../raw/current/scripts/brain.lua#L205-L226) · [停树](../../../../raw/current/scripts/brain.lua#L245-L259) · [节点清理](../../../../raw/current/scripts/behaviours/standandattack.lua#L8-L24) · [实体休眠与唤醒](../../../../raw/current/scripts/mainfunctions.lua#L696-L709) · [唤醒门禁](../../../../raw/current/scripts/mainfunctions.lua#L725-L743) · [宿主任务](../../../../raw/current/scripts/prefabs/antlion.lua#L260-L282)

## 验证记录

- 源码审阅（2026-11-22 至 2026-11-23，Steam buildid 26474873）覆盖 Brain 装卸、四条优先分支、站立攻击与战斗组件重选的分工、状态图接收边界和实体休眠任务。
- 未覆盖引擎实际调度时间的帧级实测或模组自订目标选择。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
