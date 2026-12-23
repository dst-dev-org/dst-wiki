---
title: "姜饼猪屋（gingerbreadhouse）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "冬季盛宴姜饼追猎的终点之一，燃烧中存档按烧焦载入。未烧焦时锤拆掉落节日欢愉和饼干屑，额外运气判定还能叫出姜饼猪。"
aliases: ["gingerbreadhouse","姜饼猪屋","姜饼屋","Gingerbread Pig House","姜饼追猎","锤姜饼屋","姜饼屋掉落"]
tags: [prefab, building, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gingerbreadhouse.lua","languages/chinese_s.po","prefabs/forest.lua","components/gingerbreadhunter.lua","components/playerprox.lua","prefabs/gingerbreadpig.lua","brains/gingerbreadpigbrain.lua","stategraphs/SGgingerbreadpig.lua","standardcomponents.lua","tuning.lua","componentutil.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 姜饼猪屋（gingerbreadhouse）

## 快速判断

- 职责与适用：地表世界构造时检查冬季盛宴是否启用，再决定是否安装姜饼猎手。每次定期出场任务开始先清零共用追猎计数。在同一计数周期内完成第四段有效碎屑路线时，终点可能出现姜饼猪屋或姜饼座狼，结算后再次清零。[构造时活动检查](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)、[计数起点](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L102)、[有效路线](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L171)、[终点分流](../../../raw/current/scripts/components/gingerbreadhunter.lua#L186-L206)
- 优先使用：找追猎入口先确认地表世界是否装有猎手组件，结算看第四段有效线路及终点分流。[依据](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L206)
- 重要副作用：完成锤拆时，未烧焦的屋固定掉 1 个节日欢愉和 5 个饼干屑，并按完成者的运气判定额外姜饼猪和 1 个节日欢愉。已经烧焦的屋跳过奖励；仍在燃烧时直接锤拆先熄火，再检查是否烧焦。燃烧中存档并重载则会按烧焦处理。[存取](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L80-L93)、[掉落表](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L18-L26)、[锤拆](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L70)
- 修改边界：本页覆盖追猎触发到终点屋和屋体锤拆。四种外观共享注册，掉落由主模拟处理。[入口](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L80-L149)

## 注册与构造

| 注册 | 构造与外观 |
|---|---|
| `gingerbreadhouse`、姜饼猪屋 | 工厂唯一返回。四组随机外观共享这个注册，存档保存动画 bank/build 和烧焦标记，载入时先恢复外观。客户端有障碍碰撞、结构标签及覆雪外观准备，主模拟接检查、锤拆、战利品、燃烧与蔓延。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L346020-L346022)、[外观表](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L29-L49)、[存档和构造](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L80-L149) |

## 追踪怎样抵达姜饼屋

1. 世界组件每累计 3 天排一次出场任务。任务进入 `StartNewHunt` 就清零共用计数，接着从活跃玩家中选候选，尝试在玩家附近、又与任何玩家保持最小距离的合适位置生成姜饼猪。即使没成功生成新猪，计数也已经清零。玩家靠近可触发猪的受惊状态，状态图开始沿途撒饼干屑，退出受惊状态时设为已被追赶，行为树据此逃离。[周期与调度](../../../raw/current/scripts/components/gingerbreadhunter.lua#L33-L44)、[出场与清零](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L129)、[受惊与掉屑](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L90-L119)、[逃跑](../../../raw/current/scripts/brains/gingerbreadpigbrain.lua#L46-L54)
2. 近距感应取 15，远距取 45。已被追赶的猪须等感应范围内的合格活玩家全部离开；另一名玩家仍在范围内时，原追赶者独自离开不会触发远离回调。回调先清追赶标记，再找五个有效点。找齐才增加追猎计数：前四点铺屑，第五点用作终点，原猪另换成饼干屑。找点失败时本次不铺路，回调末尾仍清掉所记玩家。每次清零后的前三段有效路线，终点继续生成一只被追的猪，并沿用剩余时限。[多人远近检测](../../../raw/current/scripts/components/playerprox.lua#L44-L59)、[默认检测模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[感应距离](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L128-L132)、[远离回调](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L71)、[落点与计数](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L171)、[续追](../../../raw/current/scripts/components/gingerbreadhunter.lua#L208-L215)
3. 在下次清零前凑满第四段有效路线，计数超过 3，终点先执行面向姜饼座狼的运气骰，基础值为 20%。若骰未中，抽取 2～5 座屋的尝试数量，逐处仅在地表有效落点建屋，因此实际座数可能更少。终点如果没有任何屋出现，就生成姜饼座狼。屋或座狼结算后再次清零。[阈值与基础值](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L11)、[终点](../../../raw/current/scripts/components/gingerbreadhunter.lua#L186-L206)、[运气计算](../../../raw/current/scripts/componentutil.lua#L2146)、[判定](../../../raw/current/scripts/componentutil.lua#L2211-L2251)、[座狼简中](../../../raw/current/scripts/languages/chinese_s.po#L346030-L346032)

## 锤拆与着火

普通屋锤工量为 4。烧尽会走通用结构烧焦回调，添加 `burnt` 并把剩余锤工量改为 1。拆除两种屋都会播放木质倒塌效果并移除实体，只有未烧焦时才发放固定战利品，且以完成锤拆者做一次基础 30% 的运气判定。额外判定成功会在屋的位置生成 `gingerdeadpig` 和一个额外节日欢愉。现存屋的锤拆回调不再查询活动开关。[初始锤量和燃烧接线](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L126-L141)、[通用烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[回调选择](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[拆除结算](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L51-L70)、[额外基础值](../../../raw/current/scripts/tuning.lua#L9405)、[运气计算](../../../raw/current/scripts/componentutil.lua#L2151)

主模拟存档时，已带 `burnt` 或 `burnable:IsBurning()` 为真都写 `data.burnt = true`。读档有标记时直接调 `burnable.onburnt(inst)`，派 `burntup`、将剩余锤工量改为 1 并移除可燃组件，之后锤拆跳过全部奖励。旧记录没有该标记则跳过这条恢复分支。[存读](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L80-L93)、[回调接线](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L140-L144)、[烧焦事件与锤量](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[移除可燃组件](../../../raw/current/scripts/standardcomponents.lua#L124-L130)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `gingerbreadhunter`、`gingerbreadpig`、`gingerbreadwarg` | 世界追猎调度、铺路线及终点分流 | [[reference/components/gingerbreadhunter]]、[[reference/prefabs/gingerbreadpig#追逐与路线推进|姜饼猪]]、[[reference/prefabs/crumbs]]、[[reference/prefabs/warg|姜饼座狼]]。[分流源码](../../../raw/current/scripts/components/gingerbreadhunter.lua#L173-L218) |
| `crumbs`、`wintersfeastfuel`、`gingerdeadpig` | 未烧焦的屋锤拆时发固定掉落，额外判定可出猪和额外节日欢愉 | [[reference/prefabs/crumbs]]、[[reference/prefabs/wintersfeast-consumables]]。[固定掉落](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L18-L26)、[额外掉落](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L61-L67)、[额外猪注册](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L224-L225) |
| `workable`、`burnable`、`lootdropper` | 锤工量、烧焦状态及拆除奖励 | [[reference/components/workable]]、[[reference/components/burnable]]、[[reference/components/lootdropper]]。[宿主接线](../../../raw/current/scripts/prefabs/gingerbreadhouse.lua#L126-L144) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。燃烧中存档也写 burnt，载入后走烧焦回调，剩 1 次锤击且无奖励。燃烧时直接锤拆先熄火，旧记录缺标记则跳过新增恢复分支。仅静态核对，未实机测试。
- 核验唯一注册、简中、自然生成门禁、猪受惊到碎屑路线、终点落点和备选、四组外观及未烧焦与烧焦两种锤拆结果。
- 未覆盖追猎连续失败的实机表现、烧焦跨档或活动切换以及额外生成姜饼猪的后续行为。未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
