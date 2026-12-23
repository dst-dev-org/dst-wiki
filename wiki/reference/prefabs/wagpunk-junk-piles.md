---
title: "垃圾堆与摇摇欲坠的垃圾堆（junk_pile、junk_pile_big）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "垃圾场两种可翻找地标。普通垃圾堆翻到耗尽即消失，大堆可反复翻找，分别处理拾荒疯猪现身、普通产物冷却和麻刺节点蓝图。"
aliases: ["junk_pile", "junk_pile_big", "垃圾堆", "摇摇欲坠的垃圾堆", "翻找垃圾堆", "垃圾堆掉落", "垃圾堆废料", "垃圾堆拾荒疯猪", "麻刺节点蓝图"]
tags: [prefab, building, loot, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/junk_pile.lua", "prefabs/junk_pile_big.lua", "prefabs/junk_pile_common.lua", "components/forestdaywalkerspawner.lua", "components/wagpunk_arena_manager.lua", "components/pickable.lua", "components/workable.lua", "actions.lua", "tuning.lua", "map/static_layouts/junk_yard1.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 垃圾堆与摇摇欲坠的垃圾堆（junk_pile、junk_pile_big）

## 快速判断

- 两种堆都用「翻找」动作。普通垃圾堆每次由玩家翻找通常扣一档，耗尽便移除；大堆可以重复翻找，普通掉落有四分之一天的冷却。[动作文字和执行](../../../raw/current/scripts/actions.lua#L1927-L1943)、[普通堆翻找](../../../raw/current/scripts/prefabs/junk_pile.lua#L249-L251)、[耗尽移除](../../../raw/current/scripts/prefabs/junk_pile.lua#L113-L127)、[大堆普通掉落](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L342-L367)
- 大堆翻找可能走拾荒疯猪埋伏或释放流程。放出后出现麻刺节点蓝图提示，后续有效翻找独立计数，普通掉落在冷却中时也可给蓝图计数。[翻找分流](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L367)、[释放后提示](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L271-L285)

## 注册与构造

### 垃圾堆

`junk_pile` 自己的 `fn` 创建小地图标记和初始半径 1 的障碍。主模拟挂 `pickable` 和保存工作量的 `workable`，单次翻找回调调用 `WorkedBy(digger, 1)`。垃圾场静态布局含随机档位的普通堆，瓦格纳竞技场也会尝试在候选地面空位放普通堆。[注册](../../../raw/current/scripts/prefabs/junk_pile.lua#L328)、[公共端](../../../raw/current/scripts/prefabs/junk_pile.lua#L255-L280)、[主模拟](../../../raw/current/scripts/prefabs/junk_pile.lua#L299-L323)、[单次翻找](../../../raw/current/scripts/prefabs/junk_pile.lua#L249-L251)、[布局](../../../raw/current/scripts/map/static_layouts/junk_yard1.lua#L72-L82)、[竞技场放置条件](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L469-L489)、[放置执行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L514-L537)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L346935-L346937)

### 摇摇欲坠的垃圾堆

`junk_pile_big` 用另一 `fn`，地图标记不同，障碍半径为 3.6，并设 `noquickpick`。主模拟挂 `pickable`、`workable` 与 `timer`，造四侧表现并登记到世界。垃圾场布局有此固定类型。四侧和蓝图提示是附属表现，沿用 [[reference/prefabs/fence_gate_anim|宿主挂接的附属表现实体]] 的对应入口。[注册](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L711-L713)、[构造和登记](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L534-L612)、[四侧](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L50-L68)、[蓝图提示](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L231-L250)、[布局](../../../raw/current/scripts/map/static_layouts/junk_yard1.lua#L124-L132)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L346940-L346942)

## 翻找垃圾堆获得废料

两种堆的 `pickable` 都将固定产物设为 `nil`，基础恢复时间设为 0。翻找通过组件检查后调用各自回调，随后由组件排恢复任务。普通堆的工作回调在扣工作量后结算，大堆的掉落冷却不等于翻找动作冷却。[翻找与恢复](../../../raw/current/scripts/components/pickable.lua#L535-L572)、[扣工作量与回调顺序](../../../raw/current/scripts/components/workable.lua#L130-L153)、[普通堆设置](../../../raw/current/scripts/prefabs/junk_pile.lua#L302-L314)、[大堆设置](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L577-L587)

- 普通堆基础三档，垃圾场布局传入 `random` 时按 20%／20%／60% 从一至三档起步。玩家常规翻找传入 1 点工作量，通常扣一档并结算一次共享战利品。脚本批量调用时，掉落回调以 `ceil(min(扣后余量 + 本次有效工作量, 3))` 推算旧档，以 `ceil(扣后余量)` 为新档，按两档之差结算。例如余量 2 时传入有效工作量 3，组件先将余量归零，会结算三次。剩余工作量低于 2 时碰撞半径缩到 0.5，归零会移除堆。带 `junk` 标签的工作者走累积逻辑，最多加回三档，带 `junkmob` 标签的工作者触发翻堆时不走档位掉落。两厂的 `workable` 都没指定常规锤击动作，大堆的工作倍率恒为 0。[小堆档位数](../../../raw/current/scripts/tuning.lua#L8198)、[碰撞](../../../raw/current/scripts/prefabs/junk_pile.lua#L25-L43)、[翻找工作量](../../../raw/current/scripts/prefabs/junk_pile.lua#L249-L251)、[扣量及归零](../../../raw/current/scripts/components/workable.lua#L130-L152)、[掉落次数及例外](../../../raw/current/scripts/prefabs/junk_pile.lua#L64-L128)、[随机和加载](../../../raw/current/scripts/prefabs/junk_pile.lua#L130-L159)、[小堆工作配置](../../../raw/current/scripts/prefabs/junk_pile.lua#L302-L316)、[大堆工作回调](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L390-L409)、[大堆工作配置](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L577-L587)
- 共享物品池每次结算抽一个结果，空手与废料各为 8／32，烂电线为 1／32。实物易腐时从 25% 新鲜度起算，通常交给打开物品栏的翻找者，否则抛出。另有独立的动物抽选，基础机会 10%，会受运气和抽中物种的世界开关影响。[权重表](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L3-L37)、[动物分支](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L39-L62)、[物品分支](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L64-L78)、[废料名称](../../../raw/current/scripts/languages/chinese_s.po#L354255-L354257)、[烂电线名称](../../../raw/current/scripts/languages/chinese_s.po#L353610-L353612)
- 普通堆从自己的跨档回调进入共享池。大堆只有把这次翻找记为拿取垃圾且 `loot_spawn_cd` 未运行时才抽，触发同时启动四分之一天的计时。冷却期间仍能进行翻找，蓝图计数和惊动附近 `junkmob` 由另一段逻辑处理。[小堆的调用](../../../raw/current/scripts/prefabs/junk_pile.lua#L70-L75)、[小堆共用入口](../../../raw/current/scripts/prefabs/junk_pile.lua#L164-L166)、[大堆共用入口](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L32-L34)、[大堆计时及其他结果](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L342-L367)

## 放出拾荒疯猪与取得麻刺节点蓝图

1. 当大堆还没有记录疯猪所在的一侧且地表生成器允许时，翻找会在离玩家最近的一侧生成埋伏中的拾荒疯猪（`daywalker2`），初始为第 1 阶段。生成器正在观察垃圾堆时可放行，否则检查现有疯猪、分片登记的位置及剩余天数。[生成门禁](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L34-L54)、[大堆选择最近侧](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L312-L339)、[埋伏初始化](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L84-L103)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L344735-L344737)
2. 埋伏时翻找完成须和翻找开始时的阶段一致。第 1 阶段的有效翻找推进到第 2 阶段，再次有效翻找才放出疯猪。多名玩家从同一旧阶段开始时，先结算者已推进后，其余旧阶段的结算会被忽略。释放恢复对应的堆侧，开启蓝图提示，并对释放点附近符合条件的战斗目标发出击退。[开始时记阶段](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L181-L199)、[阶段核对](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L311)、[释放及击退](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L255-L287)
3. 提示开启后，记为拿取垃圾的翻找每次加一。达到 10 次，或此次结算发现生成器仍追踪的疯猪已被击败，便抛出 `fence_electric_item_blueprint` 并关闭提示。普通掉落能否触发不影响这一步，提示实体表示蓝图还可翻出。存读档保存阶段、蓝图计数并据保存值复建提示。[提示开启和关闭](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L231-L250)、[蓝图计数与分流](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L342-L367)、[所需次数](../../../raw/current/scripts/tuning.lua#L8862)、[实际抛出物](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L28-L46)、[麻刺节点名称](../../../raw/current/scripts/languages/chinese_s.po#L345455-L345457)、[大堆存读档](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L412-L445)

普通掉落的用途见 [[reference/prefabs/wagpunk-bits|废料]] 和 [[reference/prefabs/trinkets#获取与入栏路径|奇珍杂件]]。垃圾场事件投放的可锤拆残骸另见 [[reference/prefabs/wagstaff_machinery|被丢弃的垃圾]]。

## 验证记录

- 2026-11-21，Steam buildid 26474873。核验正式两厂、简中名、静态布局示例、竞技场普通堆来源、翻找、共享掉落、大堆计时和蓝图规则。未运行游戏，未覆盖拾荒疯猪放出后的战斗招式或世界生成的全部入口。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
