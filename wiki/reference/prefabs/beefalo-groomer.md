---
title: "皮弗娄牛美妆台（beefalo_groomer）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "原版从炼金引擎科技直接建皮弗娄牛美妆台，旧套装仍可部署。牛实际拴到台上且毛量达标后才可打开换装，提交检查服装差异后交状态图执行。解拴或点燃会结束仍打开的会话。"
aliases: ["beefalo_groomer", "beefalo_groomer_item", "beefalo_groomer_item_placer", "皮弗娄牛美妆台", "美妆台套装", "牛换装", "拴牛换装"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beefalo_groomer.lua", "components/groomer.lua", "components/hitcher.lua", "components/hitchable.lua", "components/lootdropper.lua", "stategraphs/SGBeefalo.lua", "stategraphs/SGwilson.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛美妆台（beefalo_groomer）

## 快速判断

- 职责与适用：为实际拴到台上的牛配置五个服装部位，登记的是世界设施、旧部署套装及放置预览三个注册。[工厂和注册](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L224-L277)
- 优先使用：选择 [建造和拆除](#建造和拆除) 查配方与旧套装，选择 [拴牛和换装](#拴牛和换装) 查 UI 与实际应用。牛本体和毛量见 [[reference/prefabs/beefalo|皮弗娄牛]]；服装的数据操作见 [[reference/components/skinner-beefalo#关键接口|skinner_beefalo]]。
- 重要副作用：正常解拴或点燃会结束仍打开的换装会话；已接受的提交由状态图回调执行，边界见 [拴牛和换装](#拴牛和换装)。保存时已点燃的台按烧毁记录，读档走烧焦壳回调。[解拴与保存](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L102-L132)、[会话关闭](../../../raw/current/scripts/components/groomer.lua#L81-L107)
- 修改边界：主模拟负责拴牛、换装接线和实际改装，界面开合、动画时点与写入皮肤是不同阶段。[接线](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L239-L264)、[写入](../../../raw/current/scripts/components/groomer.lua#L208-L244)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `beefalo_groomer` | `fn` 先建网络和动画、障碍物物理、小地图图标、雪覆盖、交互标签，主模拟挂拴牛与换装组件 | 世界设施，共用 `beefalo_wardrobe` bank/build。[基础工厂](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L192-L228)、[主模拟](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L230-L270) |
| `beefalo_groomer_item` | `MakeDeployableKitItem`，成功生成并布置设施后移除套装 | 工厂声明保留给已存在的世界和模组；可漂浮、可燃，有 `MED_FUEL` 燃料值。[旧套装声明](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L17-L21)、[套装注册](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L275-L277)、[布置](../../../raw/current/scripts/prefabutil.lua#L67-L74) |
| `beefalo_groomer_item_placer` | `MakePlacer` 用设施贴图和 `idle` 动画 | 放置预览，也由直接建造配方使用。[注册](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L275-L277)、[配方](../../../raw/current/scripts/recipes.lua#L688) |

简中 `STRINGS.NAMES.BEEFALO_GROOMER` 为「皮弗娄牛美妆台」，`BEEFALO_GROOMER_ITEM` 为「美妆台套装」。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342035-L342042)

## 关联机制导航

| 对象 | 使用范围与接线 | 依据 |
| --- | --- | --- |
| `hitcher`／牛侧 `hitchable` | 挂台后设置占用牛，解拴清占用并发出设施侧关闭信号 | [[reference/components/hitcher#关键接口]]、[[reference/components/hitchable#关键接口]]、[台侧回调](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L116-L134)、[关系建立与关闭信号](../../../raw/current/scripts/components/hitcher.lua#L33-L58) |
| `groomer`／牛侧 `skinner_beefalo` | 单用户换装、门槛与关闭，由宿主配置弹窗参数及皮肤提交 | [[reference/components/groomer#关键接口]]、[[reference/components/skinner-beefalo#关键接口]]、[宿主设置](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L239-L248) |
| `skinner`、`inspectable`、`workable`、`lootdropper` | 非玩家换肤数据、检视、锤击与配方返材 | [组件装配](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L230-L237)、[非玩家换肤设置](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L255-L264) |
| `burnable`、`propagator`、雪覆盖、月雹、`hauntable` | 中型燃烧与传播；烧尽走宿主覆写回调；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作 | [接线](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L250-L257)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 玩家与牛的状态图 | 玩家 `openwardrobe` 开弹窗、`dressupwardrobe` 执行提交；有状态图的牛走 `skin_change` | [弹窗入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6820-L6838)、[提交回调](../../../raw/current/scripts/components/groomer.lua#L208-L225)、[玩家提交状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6996-L7034)、[牛状态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L248-L281) |

## 拴牛和换装

1. `HITCHUP` 从操作者库存找有绑定对象的牛铃。目标台到牛距离平方须小于 400，发情状态拒绝召牛。该动作成功先发 `hitchto`，实际拴住经牛执行 `HITCH`、台仍有 `hitcher` 标签时才调用 `SetHitched`，并由台端设置 `groomer` 占用牛。[召牛](../../../raw/current/scripts/actions.lua#L2713-L2749)、[实际拴住](../../../raw/current/scripts/actions.lua#L2761-L2766)、[占用回调](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L116-L128)
2. 组件先检查可用状态、操作者状态图、燃烧和已有会话。台端要求占用牛存在；有 `beard` 的牛须满足 `bits >= BEEFALO_BEARD_BITS`（3）。开窗开始时清操作者 `player_classified.hasyotbskin`（若存在）。[组件门槛](../../../raw/current/scripts/components/groomer.lua#L122-L159)、[宿主门槛](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L142-L155)、[毛量常量](../../../raw/current/scripts/tuning.lua#L905)
3. `POPUPS.GROOMER` 数据按身体、角、头、脚、尾及取消位解析。关闭时未取消才尝试提交；此时操作者须仍在 `openwardrobe`、占用牛仍存在且 `skinner_beefalo` 检出服装差异。接受后操作者转入 `dressupwardrobe`，弹窗关闭处理随后结束原会话。玩家状态的回调到执行时才重新取当前占用牛：为空就跳过，有牛状态图时进入 `skin_change` 并把此时取得的牛交给后续回调，无牛状态图时直接应用。应用时分配用户服装、清旧装、逐部位设置，再发牛侧 `dressedup`。玩家超时和状态退出、牛的第 42 帧和状态退出均会执行尚未消费的对应回调。[关闭解析及实际应用](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L157-L187)、[关闭顺序](../../../raw/current/scripts/components/groomer.lua#L35-L48)、[提交及回调](../../../raw/current/scripts/components/groomer.lua#L208-L243)、[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6996-L7034)、[牛状态](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L248-L283)
4. 会话还会因距离超出 `groomer` 默认 3 单位或视线丢失而结束。解拴发设施侧 `unhitched`；点燃通过宿主回调解拴，并由组件的 `onignite` 监听清理操作。设施删除时如仍拴有牛，也调用 `Unhitch`。[范围与清理](../../../raw/current/scripts/components/groomer.lua#L20-L35)、[距离和视线](../../../raw/current/scripts/components/groomer.lua#L249-L275)、[解拴事件](../../../raw/current/scripts/components/hitcher.lua#L46-L58)、[点燃和拆除](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L65-L75)、[删除](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L130-L134)

## 建造和拆除

- 直接建造的配方产物为 `beefalo_groomer`，需要 `SCIENCE_TWO`、木板 ×4、牛毛 ×2，配方放置间距 2。旧套装另走可部署工厂，仍可在对应世界或模组得到时部署。[配方](../../../raw/current/scripts/recipes.lua#L688)、[两个实体入口](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L275-L277)
- 完整结构锤击工作量 6，按原配方退木板 ×2、牛毛 ×1。烧尽留壳，剩余锤击工作量改为 1，退木板 ×1、牛毛 ×1，另有 40% 木炭。台的 `OnSave` 将正在燃烧或已烧毁统一写为 `burnt`；读档直接走烧毁回调。拴牛的临时引用没有由双端组件的存取档实现恢复。[结构工作量](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L230-L237)、[锤拆](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L43-L49)、[烧毁保存](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L102-L114)、[烧焦壳](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返材比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[额外木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L253)、[柱侧存取](../../../raw/current/scripts/components/hitcher.lua#L64-L71)、[牛侧存取](../../../raw/current/scripts/components/hitchable.lua#L45-L52)

## 常见陷阱与限制

- 召牛成功先登记召唤请求，换装要等台端真正接到拴住回调。在关闭弹窗时选取消会结束会话且跳过提交；若已进入状态图的提交链，解拴后是否应用要看玩家回调取占用牛的时点，动画被打断时两个状态的 `onexit` 也可能执行尚未消费的回调。[召牛](../../../raw/current/scripts/actions.lua#L2727-L2749)、[拴住](../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L116-L128)、[关闭与取消](../../../raw/current/scripts/components/groomer.lua#L35-L48)、[提交链](../../../raw/current/scripts/components/groomer.lua#L208-L237)、[玩家中断时](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7029-L7034)、[牛中断时](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L279-L283)

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。核验建造与旧套装、拴牛动作到占用回调、换装校验及皮肤提交、会话终止和烧焦读档。
- 未覆盖皮肤资产本体、各客户端的界面渲染。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]。
