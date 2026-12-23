---
title: "编织暗影（stalker_minion）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查远古织影者召出编织暗影的两种形态、回收回血、碰撞破坏，以及离屏和宿主死亡后的清理。"
aliases: [stalker_minion, stalker_minion1, stalker_minion2, 编织暗影, 远古织影者小兵, 织影者吃小兵]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/stalker_minions.lua, prefabs/stalker.lua, stategraphs/SGstalker.lua, stategraphs/SGstalker_minion.lua, brains/stalkerbrain.lua, brains/stalker_minionbrain.lua, components/entitytracker.lua, components/health.lua, components/timer.lua, entityscript.lua, mainfunctions.lua, util.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 编织暗影（stalker_minion）

## 快速判断

「编织暗影」是[[reference/prefabs/stalker#战斗阶段与随从|中庭远古织影者]]的活体召唤物，生命 1，带中等负理智光环。三种构造共用[[reference/stategraphs/SGstalker_minion|编织暗影状态图]]与[[reference/mechanisms/ai/stalker_minionbrain|编织暗影行为树]]。编织暗影用 `entitytracker` 记录宿主，靠自己移动接近它。整体祭坛链见[[reference/prefabs/fossil_stalker|奇异的骨架]]、[[reference/components/stalkermanager|暗影任务管理器]]。宿主的[[reference/prefabs/stalker_shield1|骨盾]]、[[reference/prefabs/fossilspike_base|骨刺]]和引导者有各自的工厂与用途。 [名称](../../../raw/current/scripts/languages/chinese_s.po#L352809-L352812) · [主模拟装配](../../../raw/current/scripts/prefabs/stalker_minions.lua#L206-L254) · [接入宿主](../../../raw/current/scripts/prefabs/stalker_minions.lua#L39-L51) · [同宿主其它接入](../../../raw/current/scripts/prefabs/stalker.lua#L1638-L1651)

## 注册与定号

| 注册 | 工厂差异 |
|---|---|
| `stalker_minion` | 宿主实际请求的基名，工厂随机选一个定号参数并用 `SetPrefabName` 写实例的 `prefab`。存档记录这个定号，读档按已存的 Prefab 名直接走定号工厂。三个注册都用基名覆盖显示名称。 [请求](../../../raw/current/scripts/prefabs/stalker.lua#L752-L757) · [随机与名字](../../../raw/current/scripts/prefabs/stalker_minions.lua#L174-L194) · [注册](../../../raw/current/scripts/prefabs/stalker_minions.lua#L264-L271) · [实例名与显示名](../../../raw/current/scripts/entityscript.lua#L840-L849) · [存的名字](../../../raw/current/scripts/entityscript.lua#L248-L252) · [读档取名](../../../raw/current/scripts/mainfunctions.lua#L387-L396) · [按名生成](../../../raw/current/scripts/mainfunctions.lua#L464-L466) |
| `stalker_minion1` | 定号参数移速 3、步进第 6 帧停步，出土攻击保护计时 38 帧，阴影计时合计 81 帧。 [参数](../../../raw/current/scripts/prefabs/stalker_minions.lua#L7-L13) · [定号注册](../../../raw/current/scripts/prefabs/stalker_minions.lua#L264-L268) |
| `stalker_minion2` | 定号参数移速 1.5、步进第 16 帧起步，出土攻击保护计时 40 帧，阴影计时合计 49 帧。 [参数](../../../raw/current/scripts/prefabs/stalker_minions.lua#L16-L22) · [定号注册](../../../raw/current/scripts/prefabs/stalker_minions.lua#L264-L268) |

## 召唤、靠近和吞食

- `stalker_atrium` 的战斗能力选择到召唤时，要求当前生命严格小于 10000、无召唤冷却，且最近一次检查在传送门或宿主周围 8 内没有 `stalkerminion`。该缓存相隔超过两秒才刷新，统计附近同标签实体。非忙活体收到 `fossilminions` 进入前摇，前摇开始尝试短冷却，动画正常结束才请求布点。 [缓存间隔](../../../raw/current/scripts/brains/stalkerbrain.lua#L14) · [阶段与附近计数](../../../raw/current/scripts/brains/stalkerbrain.lua#L43-L58) · [召唤选择](../../../raw/current/scripts/brains/stalkerbrain.lua#L98-L102) · [战斗能力队列](../../../raw/current/scripts/brains/stalkerbrain.lua#L134-L148) · [阶段值](../../../raw/current/scripts/tuning.lua#L3402-L3403) · [事件门](../../../raw/current/scripts/stategraphs/SGstalker.lua#L151-L159) · [前摇及召唤点](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1036-L1055) · [短冷却](../../../raw/current/scripts/prefabs/stalker.lua#L471-L488)
- 普通召唤会按已消耗时间重算冷却，布点数量参数为 20。以门或宿主为中心向三个环分配数量、抖动后只留地面有效点。余点随机取用，首轮零延时、以后每 0.75 秒一只；同一时间只保留一个放出任务。新兵面朝宿主进出土态并监听宿主死亡。宿主死亡会取消未放出的点。读档时宿主仍活着、任务未运行且所存余点数大于零，就用这个数重新布点。三个环分别舍入，再筛无效地面，所以续批的数量和坐标都可能变化。例如余数 7 进入权重 1／4／9 的三个环，按环舍入后得到 1、2、5 个候选，之后才筛地面。 [冷却重算](../../../raw/current/scripts/prefabs/stalker.lua#L481-L488) · [布点与放出](../../../raw/current/scripts/prefabs/stalker.lua#L743-L803) · [数量与冷却参数](../../../raw/current/scripts/tuning.lua#L3414-L3419) · [宿主接线](../../../raw/current/scripts/prefabs/stalker_minions.lua#L39-L51) · [取消和记数](../../../raw/current/scripts/prefabs/stalker.lua#L1102-L1118) · [读档续批](../../../raw/current/scripts/prefabs/stalker.lua#L1156-L1163)
- 吞食循环第 9 帧按宿主物理半径再加 0.8 扫 `stalkerminion`，排 `NOCLICK`，不检查所属宿主。取得前至多三只便向它们发 `stalkerconsumed`，宿主仍活着时按取得数量每只回 400。回血在事件发出后立即尝试，没等待活体真正移除。活体收到吞食事件只进被吃动画，不调用生命组件击杀。 [范围与计数](../../../raw/current/scripts/prefabs/stalker.lua#L805-L821) · [循环触发](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1201-L1216) · [回血量](../../../raw/current/scripts/tuning.lua#L3414) · [图事件排队](../../../raw/current/scripts/entityscript.lua#L1330-L1344) · [被吃分支](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L93-L104)

## 清理与碰撞

- 刚生成排 40 至不足 50 秒的 `selfdestruct`。宿主带 `feasting` 且距离严格小于 3 时，到期改为 4 至不足 6 秒再试；否则离屏直接通知现有宿主并移除，清醒时调用 `health:Kill`。普通死亡若仍有宿主引用也发 `miniondeath`，该事件把宿主召唤冷却重开为 20 秒。正常死亡图、被吃图和直接移除均无战利品接线。 [装配](../../../raw/current/scripts/prefabs/stalker_minions.lua#L217-L239) · [寿命与通知](../../../raw/current/scripts/prefabs/stalker_minions.lua#L95-L109) · [普通死亡通知](../../../raw/current/scripts/prefabs/stalker_minions.lua#L32-L37) · [冷却消费](../../../raw/current/scripts/prefabs/stalker.lua#L824-L827) · [随机函数](../../../raw/current/scripts/util.lua#L547-L549) · [死亡图](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L247-L280)
- 离屏另排 10 秒移除，唤醒能取消。此任务若处理时本体与宿主都活着，会发同一事件；再要求宿主也离屏，且双方位于已激活的中庭门场地，才给宿主回 400。宿主死亡触发旧引用解绑并标 `stalkerdead`，已生成的兵走自身行为和计时清理；读档若跟踪到已死宿主也走该标志分支。 [离屏及回血门](../../../raw/current/scripts/prefabs/stalker_minions.lua#L66-L93) · [场地判断](../../../raw/current/scripts/prefabs/stalker.lua#L976-L981) · [宿主死亡监听](../../../raw/current/scripts/prefabs/stalker_minions.lua#L241-L254) · [跟踪恢复](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [读档判定](../../../raw/current/scripts/prefabs/stalker_minions.lua#L53-L64)
- 碰撞满足目标有效、可工作且动作非铲挖／捕网时，排两帧后重查。仍满足就放碎屑并尝试摧毁，同时仅对摧毁后仍有效可工作的对象记 3 秒防重复。出土首帧另有地物与散落物范围结算。生命扣减若传入带 `stalker` 或 `quakedebris` 的施害者，会被生命组件重定向拒绝。 [实体碰撞](../../../raw/current/scripts/prefabs/stalker_minions.lua#L113-L149) · [出土范围](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L29-L90) · [生命检查](../../../raw/current/scripts/components/health.lua#L614-L629)

## 验证记录

- 2026-11-22 源码审阅，Steam buildid 26474873。核对三注册、宿主召唤与吞食、寿命、离屏和碰撞。
- 未实测动画长度、寻路及几条清理链同刻发生的顺序。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boss-minions-index|首领随从与召唤部件]]。

