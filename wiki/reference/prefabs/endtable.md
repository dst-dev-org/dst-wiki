---
title: "茶几（endtable）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "茶几消耗一件插花材料并记录样式，发光花按新鲜度设定照明时长。末锤或法杖拆解按现有花记录结算腐烂食物，烧尽时若仍有花，清除花记录并产灰。"
aliases: ["endtable", "endtable_placer", "endtable_advent", "节日潘趣茶几", "endtable_carpet", "endtable_cawnival", "endtable_cawnival_alt", "endtable_chess", "endtable_dragonfly", "endtable_vintage", "茶几", "朴实茶几", "鸦年华茶几", "骑士边桌", "龙蝇茶几", "古董茶几", "茶几插花", "茶几照明", "茶几图纸", "茶几枯萎"]
tags: [prefab, building, actions, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/endtable.lua", "languages/chinese_s.po", "recipes.lua", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabs/stagehand.lua", "stategraphs/SGstagehand.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/vase.lua", "components/lootdropper.lua", "components/burnable.lua", "standardcomponents.lua", "prefabs/staff_common.lua", "prefabs/spoiledfood.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 茶几（endtable）

## 快速判断

- 茶几是带花瓶的固定建筑。插入一件映射内材料后，记录花样式并销毁该物品。更换会覆盖记录。有花时拆除会结算腐烂食物，烧尽时若仍有花，则清除花记录并产灰。需要展示并取回实际物品时，可用 [[reference/prefabs/furniture-tables|木石家具桌]]。[组件配置](../../../raw/current/scripts/prefabs/endtable.lua#L181-L201) [实际插花](../../../raw/current/scripts/components/vase.lua#L198-L228) [拆解](../../../raw/current/scripts/prefabs/endtable.lua#L37-L49) [烧尽和锤拆掉落接线](../../../raw/current/scripts/prefabs/endtable.lua#L92-L108)
- 荧光果、发光浆果、小发光浆果可让茶几照明。满鲜输入的默认时长是 10 个游戏日，剩余时间控制光源强弱。普通新鲜花不会启动灯光，也不会因新插一枝就回理智。[花种映射](../../../raw/current/scripts/tuning.lua#L8020-L8047) [计时](../../../raw/current/scripts/components/vase.lua#L119-L154) [理智门禁](../../../raw/current/scripts/prefabs/endtable.lua#L65-L74)

## 注册与构造

| 实际注册 | 构造 | 区别与证据 |
|---|---|---|
| `endtable` 茶几 | 使用 `stagehand` bank/build，构造实体 Light 初始关闭，隐藏 `swap_flower`，设置 `vase`、`structure`。主模拟挂 `vase`、锤击、检查、掉落、可燃／传播、积雪及月雹累积接线。 | 主体为建筑。与舞台之手共用造型资源，建造、花瓶和拆除均由本工厂管理。[注册](../../../raw/current/scripts/prefabs/endtable.lua#L217-L218) [构造](../../../raw/current/scripts/prefabs/endtable.lua#L146-L179) [主模拟](../../../raw/current/scripts/prefabs/endtable.lua#L181-L212) [译名](../../../raw/current/scripts/languages/chinese_s.po#L345235-L345237) |
| `endtable_placer` | `MakePlacer` 用同组 `idle` 并隐藏花朵符号。 | 本地放置预览由配方引用，最小间距 1.5，和主体智能半径 0.75 对应。[返回](../../../raw/current/scripts/prefabs/endtable.lua#L217-L218) [半径](../../../raw/current/scripts/prefabs/endtable.lua#L159-L163) [配方](../../../raw/current/scripts/recipes.lua#L591) |

茶几配方使用 `TECH.LOST`，大理石 2＋木板 2＋地毯地皮 2。[[reference/prefabs/stage-performers#舞台之手出没与蓝图|舞台之手]]的 `worked` 监听按事件次数递减，间隔超过 15 秒会重置，默认 86 次到 `giveup`。该状态在直接播放的第 14 帧或延迟分支的第 45 帧生成茶几蓝图。蓝图实体沿 [[reference/prefabs/blueprints|蓝图族]]。[配方](../../../raw/current/scripts/recipes.lua#L591) [舞台之手接线](../../../raw/current/scripts/prefabs/stagehand.lua#L106-L121) [锤击计数](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L3-L24) [时间常量](../../../raw/current/scripts/tuning.lua#L19-L20) [次数](../../../raw/current/scripts/tuning.lua#L340-L342) [生成帧](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L268-L302)

皮肤列表依次为 `endtable_advent`（节日潘趣茶几）、`endtable_carpet`（朴实茶几）、`endtable_cawnival` 与 `endtable_cawnival_alt`（鸦年华茶几，共用 build）、`endtable_chess`（骑士边桌）、`endtable_dragonfly`（龙蝇茶几）、`endtable_vintage`（古董茶几）。这些跨厂条目的宿主均为茶几，初始化用 `stagehand` 作基础 build。节日潘趣茶几的 `granted_items` 列出 `stagehand_advent`，见[[reference/prefabs/stage-performers#舞台之手的皮肤与茶几配对|舞台之手的皮肤与茶几配对]]。[皮肤组](../../../raw/current/scripts/prefabskins.lua#L741-L750) [实际声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4737-L4817) [简中实显](../../../raw/current/scripts/languages/chinese_s.po#L399350-L399382) [换皮回调](../../../raw/current/scripts/prefabskin.lua#L1596-L1597)

## 关联机制导航

| 对象 | 本设施如何接入 | 证据 |
|---|---|---|
| [[reference/components/vase]]、[[reference/components/vasedecoration]] | 花瓶用三回调处理花的符号、灯光与插入反馈。物品端通过插花标记提供可选动作。 | [挂接](../../../raw/current/scripts/prefabs/endtable.lua#L187-L190) [动作候选](../../../raw/current/scripts/componentactions.lua#L1925-L1933) |
| 玩家 `DECORATEVASE` | 主模拟选 `dolongaction`，默认等待 1 秒，在超时分支执行缓冲动作。变为在燃烧的不可接收宿主时，执行重验阻止插入。 | [状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1279-L1283) [默认等待](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8364-L8373) [超时](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8400-L8409) [重验](../../../raw/current/scripts/actions.lua#L2453-L2458) |
| `workable`、`lootdropper`、`burnable` 与 `collapse_small` | 4 点锤击工作量，带花掉落由宿主 `lootsetfn` 增加；倒塌表现用木质。点燃、熄火和烧尽各有回调。 | [锤与掉落](../../../raw/current/scripts/prefabs/endtable.lua#L43-L56) [建筑挂接](../../../raw/current/scripts/prefabs/endtable.lua#L181-L209) |

## 插花、照明和理智

- **准入。** 候选物需满足 `vasedecoration`，目标要有启用的 `vase` 标签。骑乘时，候选还要求目标在自己持有链中，固定茶几不满足。执行由启用的 `vase:Decorate` 查 `VASE_FLOWER_MAP`，原版接受花瓣 `petals`、荧光果 `lightbulb`、发光浆果 `wormlight`、小发光浆果 `wormlight_lesser`、必忘我 `forgetmelots` 与月树花 `moon_tree_blossom`。每次从该种样式表抽一项，拆一件或移出单件，取当前新鲜比例，随后删除该物品并写花样式。动作函数没有传递 `Decorate` 返回值，自定义映射拒绝时应以实际物品和花记录判断结果。[骑乘及候选](../../../raw/current/scripts/componentactions.lua#L1925-L1933) [执行返回](../../../raw/current/scripts/actions.lua#L2453-L2458) [映射](../../../raw/current/scripts/tuning.lua#L8039-L8047) [组件顺序](../../../raw/current/scripts/components/vase.lua#L198-L228)
- **计时与显示。** 有 `perishable` 时将新鲜比例乘 4800 秒作输入。零值优先标蔫。正值或缺值的花瓣、必忘我和月树花以新鲜非发光花显示，并不为鲜花开枯萎任务；发光材料打开枯萎定时，缺值用默认 4800 秒。发光时令 `p = 剩余秒数 / 4800`，半径为 `1.5 + 1.5*p`、光强为 `0.4 + 0.4*p`、衰减为 `min(1, 0.8 + (1-p))`。亮灯立即刷新一次，随后每个任务以 22.5 秒加一个 [0,1) 秒的随机偏移为周期。进入 limbo 的灯光刷新暂停，离开恢复，枯萎计时和跨时间更新由 `vase` 管理。检查状态依次含焦黑、空、蔫花以及有发光任务时的鲜／旧光，旧光阈值是剩余不足默认时长的十分之一。[天长](../../../raw/current/scripts/tuning.lua#L19-L20) [计时常量](../../../raw/current/scripts/tuning.lua#L340-L342) [花型与计时](../../../raw/current/scripts/components/vase.lua#L119-L154) [光计算](../../../raw/current/scripts/components/vase.lua#L5-L31) [宿主光与符号](../../../raw/current/scripts/prefabs/endtable.lua#L15-L35) [检查状态](../../../raw/current/scripts/prefabs/endtable.lua#L110-L124) [时间推进](../../../raw/current/scripts/components/vase.lua#L246-L259)
- **理智回调。** 茶几先写入新花，随后读取该样式的 `sanityboost`。必须样式值非零、有插花者的 `sanity` 组件且此时花不新鲜才请求加值。非发光样式配 +5，普通新鲜输入不会过最后一关；对非发光材料传入零枯萎时长时才会过这道新鲜门禁。发光样式的配置为 0。[调用前后](../../../raw/current/scripts/components/vase.lua#L215-L225) [新鲜状态](../../../raw/current/scripts/components/vase.lua#L130-L140) [茶几回调](../../../raw/current/scripts/prefabs/endtable.lua#L65-L74) [数值表](../../../raw/current/scripts/tuning.lua#L8020-L8037)

## 烧拆和加载

- **拆除。** 未燃未焦时，末锤按配方折半向上取整，返大理石、木板、地毯地皮各 1。花瓶仍有记录时，鲜花和蔫花都会给掉落表追加 1 份 `spoiled_food`。燃烧中完成末锤，蔫花仍按这条路径进入 `DropLoot` 的火态处理。本版 `spoiled_food` 无火态替换条目、无对应熟制注册，建筑的通用火态分支不把它换成灰。受控燃烧时，落地的腐烂食物还可开始阴燃。拆解杖先结算配方，再发 `ondeconstructstructure`，有花记录时由该回调单独生成腐烂食物。[锤毁与事件回调](../../../raw/current/scripts/prefabs/endtable.lua#L37-L49) [花的掉落表](../../../raw/current/scripts/prefabs/endtable.lua#L104-L108) [配方返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [掉落合并](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) [替换表](../../../raw/current/scripts/tuning.lua#L4529-L4548) [火态处理](../../../raw/current/scripts/components/lootdropper.lua#L415-L444) [受控落物](../../../raw/current/scripts/components/lootdropper.lua#L398-L407) [腐烂食物的可燃构造](../../../raw/current/scripts/prefabs/spoiledfood.lua#L133-L138) [法杖事件](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)
- **燃烧与读档。** 点燃禁用插花，使现有花萎蔫并保留花型记录。熄火只恢复接收。烧尽回调在仍有花时清除记录、产 1 份灰烬，随后移除 `vase`、播放焦化并切到 1 点工作量。之后锤击焦桌仍结算建筑掉落，花不再另产第二份掉落。正常存档的花型与整数剩余时间由组件保存，枯萎写 0、普通鲜花写无时间字段。恢复时先加载组件，宿主处理旧 `flowerid`／`wilttime` 字段，缺时间的旧字段按 0，最后处理 `burnt`。正在燃烧存档也写焦标记，恢复走烧尽回调。[着火及烧尽](../../../raw/current/scripts/prefabs/endtable.lua#L76-L102) [保留花型](../../../raw/current/scripts/components/vase.lua#L156-L175) [掉落接口](../../../raw/current/scripts/prefabs/endtable.lua#L104-L108) [焦态](../../../raw/current/scripts/standardcomponents.lua#L52-L70) [组件存档](../../../raw/current/scripts/components/vase.lua#L230-L244) [宿主兼容及回放](../../../raw/current/scripts/prefabs/endtable.lua#L126-L144) [加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对茶几七项皮肤注册、简中名及换肤回调。
- 源码审阅：2026-11-21，Steam build `26474873`。覆盖主体、预览、皮肤、图纸状态图，插花候选、实际删除、照明与理智，锤拆、烧尽和新旧存档字段。
- 游戏未运行。未实测引擎内亮度、多人同时插花、舞台之手时序重现或具体皮肤效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
