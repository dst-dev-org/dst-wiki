---
title: "洞穴香蕉树、完全正常的树与针刺树"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "三种世界树木的采收、砍伐与烧毁分支。洞穴香蕉树采果后按季节重新结果，砍倒或烧尽分别换成独立的树桩或焦干。完全正常的树砍倒、挖桩合计保底 3 活木头，万圣夜初始化可换成熟活动树。针刺树焦干仍按原共享表掉树枝并掷木头，另掉木炭。"
aliases: ["cave_banana_tree", "cave_banana_burnt", "cave_banana_stump", "livingtree", "marsh_tree", "洞穴香蕉树", "洞穴香蕉树桩", "洞穴香蕉树焦干", "完全正常的树", "针刺树", "沼泽树", "洞穴香蕉树冬季再生", "活木头砍树", "烧焦的针刺树"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cave_banana_tree.lua", "prefabs/cave.lua", "prefabs/livingtree.lua", "prefabs/livingtree_halloween.lua", "prefabs/marsh_tree.lua", "map/rooms/cave/ruins.lua", "map/rooms/forest/terrain_forest.lua", "map/rooms/forest/terrain_marsh.lua", "map/layouts.lua", "map/static_layouts/livingtree.lua", "components/burnable.lua", "components/lootdropper.lua", "components/pickable.lua", "components/regrowthmanager.lua", "components/workable.lua", "entityscript.lua", "simutil.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴香蕉树、完全正常的树与针刺树

## 快速判断

- 洞穴香蕉树、完全正常的树和针刺树都是可砍伐的世界植物。查采果的季节与点燃门槛见[洞穴香蕉树](#洞穴香蕉树)，查活木头与万圣夜替换见[完全正常的树](#完全正常的树)，查普通与烧焦后的掉落见[针刺树](#针刺树)。
- 三棵树的普通砍倒工作量分别为 3、20、10。三种普通树桩挖掘的工作量均为 1，依次掉 1 木头、1 活木头、1 木头。[洞穴香蕉树工作量](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L154-L158)、[香蕉树桩](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L189-L192)、[香蕉树桩工作量](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L234-L237)、[完全正常的树工作量](../../../raw/current/scripts/prefabs/livingtree.lua#L194-L198)、[活木树桩](../../../raw/current/scripts/prefabs/livingtree.lua#L53-L79)、[针刺树工作量](../../../raw/current/scripts/prefabs/marsh_tree.lua#L176-L180)、[针刺树桩](../../../raw/current/scripts/prefabs/marsh_tree.lua#L50-L68)
- 洞穴香蕉树倒地动画结束才生成树桩，烧尽则直接换焦干。完全正常的树和针刺树在普通砍倒时由同一实例换成挖掘状态。[倒地或烧尽](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L51-L97)、[完全正常的树变桩](../../../raw/current/scripts/prefabs/livingtree.lua#L99-L118)、[针刺树变桩](../../../raw/current/scripts/prefabs/marsh_tree.lua#L50-L69)
- 采收、砍挖、燃烧和存档回调都在主模拟构造。活树根种出的同名树按种植页追踪，产物用途按物品页追踪。[[reference/prefabs/special-tree-planting#活树根的种植与本树苗]]、[[reference/prefabs/tropical-gathered-fruits]]、[[reference/prefabs/driftwood-livinglog]]

## 注册与构造

三棵树在 `SetPristine` 前设置动画与网络实体，完全正常的树和针刺树也在此阶段挂 `tree` 标签与覆雪初始标记。主模拟随后装配交互、燃烧及存档回调。简中基础显示名取对应 `STRINGS.NAMES`。焦干和树桩注册调用 `SetPrefabNameOverride("cave_banana_tree")`，查名时沿覆写键取得“洞穴香蕉树”。[洞穴香蕉树名](../../../raw/current/scripts/languages/chinese_s.po#L343460-L343462)、[完全正常的树名](../../../raw/current/scripts/languages/chinese_s.po#L347530-L347532)、[针刺树名](../../../raw/current/scripts/languages/chinese_s.po#L347850-L347852)、[名称解析](../../../raw/current/scripts/entityscript.lua#L687-L692)

| 注册名 | 工厂与形态 | 交互与证据 |
|---|---|---|
| `cave_banana_tree` | `tree_fn`，洞穴香蕉树，动画 bank／build 均为 `cave_banana_tree` | 主模拟挂 `pickable`、`workable(CHOP)`、`lootdropper`、`inspectable`，加中型燃烧、小型蔓延以及冬季暂停补果。[构造](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L118-L174)、[导出](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L313-L315) |
| `cave_banana_burnt` | `burnt_fn`，独立焦干，播放 `burnt` 并覆写名称 | 主模拟挂 `workable(CHOP)`、`lootdropper`、`inspectable`；`MakeHauntableWorkAndIgnite` 只注册返回 false 的 `_hauntempty`，作祟不推进工作。[构造](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L270-L308)、[导出](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L313-L315)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1110-L1114)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `cave_banana_stump` | `stump_fn`，独立树桩，播放 `idle_stump` 并覆写名称 | 主模拟挂 `workable(DIG)`、`lootdropper`、`inspectable` 和小型燃烧、蔓延 helper。[构造](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L205-L245)、[导出](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L313-L315) |
| `livingtree` | `fn`，完全正常的树，动画 bank／build 为 `evergreen_living_wood` | 主模拟初始化 CHOP、掉落、检视、燃烧、蔓延和作祟，树桩和焦干属于同一注册。[构造与导出](../../../raw/current/scripts/prefabs/livingtree.lua#L157-L219) |
| `marsh_tree` | `fn`，针刺树，动画 bank `marsh_tree`、build `tree_marsh` | 主模拟初始化 CHOP、共享掉落表、检视、燃烧、蔓延和作祟，树桩和焦干属于同一注册。[构造与导出](../../../raw/current/scripts/prefabs/marsh_tree.lua#L138-L199) |

## 洞穴香蕉树

- 世界生成可从洞穴 `CaveJungle` 等房间的 `distributeprefabs` 找到树。采收链的 `Pickable:SetUp` 把树初始化为可采摘，默认数量 1。执行采收需 `canbepicked`、`caninteractwith`、未卡住三个条件，采下后隐藏 `BANANA`，再生后重新显示。[房间配置](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L58-L71)、[采收配置](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L146-L152)、[采收与恢复动画](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L27-L48)、[数量默认](../../../raw/current/scripts/components/pickable.lua#L222-L228)、[执行条件](../../../raw/current/scripts/components/pickable.lua#L535-L568)
- 补果基础时间为 4 个世界日，排定计时或恢复剩余计时时经 `SpringGrowthMod`，春季系数 0.75。冬季只暂停重长计时，已经结出的果仍可摘。点燃把 `caninteractwith` 设为 false，所以这和冬季暂停分属两个门槛。熄火沿用默认回调，只处理持久化标记，鲜树的采收开关在这条熄火路径上保持关闭。[基础时间](../../../raw/current/scripts/tuning.lua#L2396)、[季节 helper](../../../raw/current/scripts/standardcomponents.lua#L830-L841)、[暂停与恢复](../../../raw/current/scripts/components/pickable.lua#L147-L189)、[计时](../../../raw/current/scripts/components/pickable.lua#L557-L571)、[春季函数](../../../raw/current/scripts/simutil.lua#L563-L565)、[春季系数](../../../raw/current/scripts/tuning.lua#L2294)、[点燃](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L84-L88)、[燃烧接线](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L164-L171)、[默认熄火](../../../raw/current/scripts/standardcomponents.lua#L46-L50)、[熄火触发](../../../raw/current/scripts/components/burnable.lua#L489-L493)
- 砍倒立即生成 1 木头、2 树枝，且仅当 `canbepicked` 为真才另给 1 香蕉。这项条件读取果实状态，和采摘开关 `caninteractwith` 分开。回调封锁采摘和继续砍伐，再等倒地动画结束生成树桩。[砍倒与换桩](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L51-L74)
- 正常树因砍倒替换或烧尽移除，`onremove` 向洞穴世界的再生管理器发出 `beginregrowth`。基准 5 个世界日，默认倍率 1，到期在原位置附近满足地块、空位和距离条件时尝试生成新树。树桩可在尝试发生时仍然存在，补种入口跟踪移除的鲜树。[接线](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L165-L174)、[事件来源](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639)、[洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L538)、[落点与玩家门槛](../../../raw/current/scripts/components/regrowthmanager.lua#L59-L105)、[计时登记](../../../raw/current/scripts/components/regrowthmanager.lua#L114-L129)、[注册](../../../raw/current/scripts/components/regrowthmanager.lua#L193-L195)、[时间与倍率](../../../raw/current/scripts/tuning.lua#L3191-L3192)

### 洞穴香蕉树焦干

鲜树烧尽在原位生成 `cave_banana_burnt`。它按烧尽时的果实状态保留或隐藏香蕉图层，读档也恢复该图层状态。焦干砍倒先禁工作，固定生成 1 木炭，并取消存档、延时删除。鲜树保存时若正在燃烧，会写入 `burnt` 和空果标记，读档时直接执行替换。[换焦干与鲜树存档](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L90-L115)、[焦干砍伐与存档](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L250-L267)、[焦干工作量](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L297-L308)

### 洞穴香蕉树桩

挖掘 1 点时产 1 木头并删除树桩；烧尽时在原位直接生成 1 灰烬并删除树桩。树桩存档若记录了正在燃烧，读档会走同一烧尽回调。[掉落与读档](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L184-L202)、[动作与燃烧接线](../../../raw/current/scripts/prefabs/cave_banana_tree.lua#L231-L245)

## 完全正常的树

- 世界生成入口之一是 `DeepForest` 房间的 `LivingTree` 静态布局，布局对象类型为 `livingtree`。万圣夜启用时，原版树的主模拟构造调度零延时任务，仅对当时未带 `stump`／`burnt` 标签的实例换为 `livingtree_halloween`，并置为该实体最后一个生长阶段。活树根种植则从同名活动树的幼龄阶段起步。[[reference/prefabs/special-tree-planting#长成的树]]、[布局条件](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L123-L131)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L276)、[布局对象](../../../raw/current/scripts/map/static_layouts/livingtree.lua#L169-L176)、[活动调度](../../../raw/current/scripts/prefabs/livingtree.lua#L209-L214)、[替换与阶段](../../../raw/current/scripts/prefabs/livingtree.lua#L120-L129)、[万圣夜树阶段表](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L55-L65)
- 普通体砍倒产 2 个活木头，按砍伐者相对镜头右向量决定掉落偏移。构造时若支持离线皮肤或联网模式，另外添加 0.25 基础概率的 `reskin_tool`，掉落组件可用有效的最后工作者计算运气。挖同实例树桩再出 1 活木头。[[reference/prefabs/driftwood-livinglog]]、[掉落表](../../../raw/current/scripts/prefabs/livingtree.lua#L186-L198)、[砍倒偏移](../../../raw/current/scripts/prefabs/livingtree.lua#L99-L118)、[挖桩](../../../raw/current/scripts/prefabs/livingtree.lua#L53-L79)、[运气结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[掉落掷点](../../../raw/current/scripts/components/lootdropper.lua#L202-L211)
- 烧尽先挂 `burnt` 标签，再排 0.5 秒延时清空常规掉落并切换为 1 点 CHOP。完成切换后砍焦干直接给 1 木炭，随后 `DropLoot()` 对 `burnt` 标签另掷 40% 木炭，动画结束删除实体。树桩改用中型燃烧 helper 的默认烧尽处理，陆上生成灰烬。烧着保存按烧毁读档，有树桩标记时先恢复桩状态，再结算烧尽。[焦干与延时](../../../raw/current/scripts/prefabs/livingtree.lua#L14-L51)、[树桩燃烧](../../../raw/current/scripts/prefabs/livingtree.lua#L58-L79)、[默认烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[中型燃烧接线](../../../raw/current/scripts/standardcomponents.lua#L178-L188)、[木炭掷点](../../../raw/current/scripts/components/lootdropper.lua#L252-L254)、[存档](../../../raw/current/scripts/prefabs/livingtree.lua#L132-L154)

## 针刺树

- `BGMarsh` 等房间的 `distributeprefabs` 登记树体。普通体砍倒即时换桩，调用共享表，保底 1 树枝并以 20% 概率掉 1 木头。砍倒回调先移除原 `workable` 再 `DropLoot()`，届时无最后工作者供掉落组件取运气。挖桩在独立回调直接给 1 木头。[房间配置](../../../raw/current/scripts/map/rooms/forest/terrain_marsh.lua#L2-L26)、[掉落表](../../../raw/current/scripts/prefabs/marsh_tree.lua#L16-L20)、[换桩与工作量](../../../raw/current/scripts/prefabs/marsh_tree.lua#L34-L68)、[工作者记录与完成回调](../../../raw/current/scripts/components/workable.lua#L145-L166)、[查运气对象](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[共享表掷点](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)
- 树体烧尽后切到 1 点 CHOP，设固定掉落 1 木炭并加 `burnt`。焦干砍倒时仍先移除 `workable`，随后 `DropLoot()` 读取保留的原共享表，因此仍掉 1 树枝并掷 20% 木头，另有保底 1 木炭与 40% 追加 1 木炭。树体保有 `tree`，普通树枝和木头在这里保留原物。[烧尽与砍焦干](../../../raw/current/scripts/prefabs/marsh_tree.lua#L71-L97)、[树标签](../../../raw/current/scripts/prefabs/marsh_tree.lua#L153-L154)、[共享表与固定表字段](../../../raw/current/scripts/components/lootdropper.lua#L26-L35)、[生成掉落表](../../../raw/current/scripts/components/lootdropper.lua#L213-L254)、[烧毁覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548)、[树木掉落的灰烬豁免](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)
- 焦干砍伐时播放碎裂动画并在结束时删除。普通树桩改用小型燃烧 helper 的默认烧尽处理，陆上生成灰烬。读档优先按 `stump` 复原树桩，若也有 `burnt` 直接结算烧尽，无 `stump` 的带烧毁标记树体则进焦干分支。[焦干删除](../../../raw/current/scripts/prefabs/marsh_tree.lua#L71-L81)、[桩燃烧](../../../raw/current/scripts/prefabs/marsh_tree.lua#L34-L48)、[存档分流](../../../raw/current/scripts/prefabs/marsh_tree.lua#L108-L136)、[小型燃烧接线](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[默认烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)

## 关联机制导航

| 类型／对象 | 本页用途 | 入口 |
|---|---|---|
| `workable`、`lootdropper` | 砍倒与挖桩切换动作。区分直接生成、默认列表和共享概率表 | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/prefabs/ashes-and-charcoal]] |
| `burnable`、`propagator`、`hauntable`、`inspectable` | 树体与桩分开配置燃烧、蔓延与作祟，针刺树检视按焦干、树桩、燃烧中取状态 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]、[[reference/components/inspectable]]、[针刺树检视](../../../raw/current/scripts/prefabs/marsh_tree.lua#L99-L106) |
| `pickable`、`regrowthmanager` | 洞穴香蕉树补果和世界补种各有计时 | [[reference/components/pickable]]、[[reference/components/regrowthmanager#原版注册与其季节倍率]] |

## 验证记录

- 源码审阅于 2026-11-21 按 Steam build `26474873` 核对五个注册、简中名称、构造分端、列举的世界生成入口、采果与再生、砍挖及燃烧结算。
- 未覆盖布局放置率实测、特殊道具或角色触发的所有动作组合，以及焦干切换延时内的交互竞争。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
