---
title: "营火与吸热营火（campfire、coldfire）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两种临时地火的建造、添料与雨耗。营火放热、可烤制并能掉木炭，吸热营火降温并接受硝石，两者熄灭后都消失。"
aliases: ["campfire", "coldfire", "campfire_placer", "coldfire_placer", "quagmire_campfire", "营火", "吸热营火", "暴食营火", "临时营火", "营火怎么添燃料", "营火下雨", "营火雨耗", "营火烤制", "营火木炭", "吸热营火能烤吗", "吸热营火降温", "campfire_advent", "拐杖糖营火", "campfire_cabin", "幸存者营火"]
tags: [prefab, building, energy, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/campfire.lua", "prefabs/coldfire.lua", "prefabs/campfirefire.lua", "prefabs/coldfirefire.lua", "prefabs/firepit.lua", "prefabs/coldfirepit.lua", "prefabs/log.lua", "prefabs/nitre.lua", "prefabs/scienceprototyper.lua", "prefabutil.lua", "components/fuel.lua", "components/fueled.lua", "components/burnable.lua", "components/cooker.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "simutil.lua", "languages/chinese_s.po", "entityscript.lua", "map/layouts.lua", "map/startlocations.lua", "map/static_layouts/events/quagmire_kitchen.lua", "prefablist.lua", "prefabs/quagmire.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 营火与吸热营火（campfire、coldfire）

## 快速判断

- 营火和吸热营火建成即燃，分别照明并放热、照明并降温。普通营火可烤制，吸热营火额外接受硝石。添料应在火还燃着时操作。[营火组件](../../../raw/current/scripts/prefabs/campfire.lua#L160-L185)、[吸热营火组件](../../../raw/current/scripts/prefabs/coldfire.lua#L133-L156)、[吸热火焰](../../../raw/current/scripts/prefabs/coldfirefire.lua#L51-L58)
- 两种营火在雨中且火堆本体没有 `rainimmunity` 时耗料加快。燃料归零后，普通营火根据是否曾到第四档掉一份木炭或灰烬，吸热营火掉一份灰烬，随后火堆消失。熄灭后可再添料的是 [[reference/prefabs/firepit|火坑与吸热火坑]]。[雨耗常量](../../../raw/current/scripts/tuning.lua#L1697-L1703)、[营火归零](../../../raw/current/scripts/prefabs/campfire.lua#L46-L80)、[吸热营火归零](../../../raw/current/scripts/prefabs/coldfire.lua#L43-L66)、[火坑](../../../raw/current/scripts/prefabs/firepit.lua#L52-L69)、[吸热火坑](../../../raw/current/scripts/prefabs/coldfirepit.lua#L51-L60)
- 暴食起始布局另放置 [暴食营火](#暴食营火)，显示为营火。它复用普通构造，再在主模拟关闭普通最高档的木炭登记并进入活动初始化。[布局项](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L5344-L5353) [活动包装](../../../raw/current/scripts/prefabs/campfire.lua#L213-L226) [木炭登记](../../../raw/current/scripts/prefabs/campfire.lua#L74-L80)

## 注册与构造

### 营火

`campfire.lua` 返回的 `campfire` 使用本文件的 `fn`。公共端设置联网实体、障碍物和 `campfire`、`cooker` 标签，主模拟为它安装 `propagator`、`burnable`、`cooker` 与 `fueled`。建造耗费采下的草 ×3、木头 ×2，无科技要求（`TECH.NONE`）。[注册](../../../raw/current/scripts/prefabs/campfire.lua#L231-L233)、[工厂](../../../raw/current/scripts/prefabs/campfire.lua#L128-L185)、[配方](../../../raw/current/scripts/recipes.lua#L426)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L342815-L342817)

### 吸热营火

`coldfire.lua` 返回的 `coldfire` 使用另一个 `fn`。公共端设置 `campfire`、`blueflame`，主模拟添加挂冷焰的 `burnable`、可接受硝石的 `fueled` 和故事道具组件。建造耗费采下的草 ×3、硝石 ×2，需要科学机器一级科技（`TECH.SCIENCE_ONE`）。[注册](../../../raw/current/scripts/prefabs/coldfire.lua#L175-L176)、[工厂](../../../raw/current/scripts/prefabs/coldfire.lua#L104-L156)、[配方](../../../raw/current/scripts/recipes.lua#L428)、[科学机器](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L299-L300)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344340-L344342)

两种建造配方分别调用 `campfire_placer`、`coldfire_placer` 作放置预览。两键分别由营火与吸热营火工厂的 `MakePlacer` 返回注册，无独立简中名。[营火预览注册](../../../raw/current/scripts/prefabs/campfire.lua#L231-L233)、[吸热营火预览注册](../../../raw/current/scripts/prefabs/coldfire.lua#L175-L176)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L64)。运行时的 `campfirefire` 和 `coldfirefire` 由本体的 `burnable` 挂载，火光和冷热等级由火焰实体的 `firefx` 与 `heater` 负责。火光半径在四档配置中为 2、3、4、5，`heater` 的输入分别为 70／85／100／115 和 −10／−20／−30／−40。详见 [[reference/prefabs/fire|火焰、火光与烟雾特效族]]。[预览](../../../raw/current/scripts/recipes.lua#L426-L429)、[热焰接线](../../../raw/current/scripts/prefabs/campfire.lua#L160-L166)、[冷焰接线](../../../raw/current/scripts/prefabs/coldfire.lua#L132-L136)、[热焰档位](../../../raw/current/scripts/prefabs/campfirefire.lua#L15-L22)、[热焰组件](../../../raw/current/scripts/prefabs/campfirefire.lua#L67-L75)、[冷焰档位](../../../raw/current/scripts/prefabs/coldfirefire.lua#L13-L23)、[吸热组件](../../../raw/current/scripts/prefabs/coldfirefire.lua#L51-L58)

### 营火皮肤与火焰偏移

普通 `campfire` 的皮肤按表序为 `campfire_advent`（拐杖糖营火）与 `campfire_cabin`（幸存者营火），火焰偏移分别为 `(0, -10, 0)`、`(0, 0.25, 0)`。预览仅换外观后返回。实体初始化限主模拟，换肤时若有 `burnable.fxdata[1]`，便把偏移写进这条配置。未传偏移或清肤时将其归零。两种操作写入后都调用 `FixFX`，对已有 Follower 且匹配挂点配置的火焰重绑 `firefx`。即使当时没有火焰，后续 `SpawnFX` 也会读取该配置。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2987-L3006) [清单](../../../raw/current/scripts/prefabskins.lua#L423-L427) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L398255-L398262) [火焰挂点](../../../raw/current/scripts/prefabs/campfire.lua#L161-L165) [换皮与清除](../../../raw/current/scripts/prefabskin.lua#L2414-L2447) [生成与重新挂接](../../../raw/current/scripts/components/burnable.lua#L496-L558)

## 营火怎么添燃料与应对下雨

1. 用持有的木头等普通燃料对着仍可接受燃料的火堆添料。两者的默认燃料类型均为 `BURNABLE`，吸热营火还接受 `CHEMICAL`，硝石属于后者。主模拟取出一份物品交给 `fueled` 判定，类型不匹配则退回物品。普通木头基础加 45、硝石基础加 90。潮湿燃料按 0.75 倍折算，添料者的燃料专精还可修改最终加量。[动作候选](../../../raw/current/scripts/componentactions.lua#L1310-L1328)、[动作执行](../../../raw/current/scripts/actions.lua#L2189-L2214)、[燃料类型与结算](../../../raw/current/scripts/components/fueled.lua#L83-L104)、[接受检查](../../../raw/current/scripts/components/fueled.lua#L169-L174)、[添料结算](../../../raw/current/scripts/components/fueled.lua#L197-L225)、[冷火配置](../../../raw/current/scripts/prefabs/coldfire.lua#L145-L153)、[木头配置](../../../raw/current/scripts/prefabs/log.lua#L38-L39)、[默认普通燃料](../../../raw/current/scripts/components/fuel.lua#L10-L14)、[硝石配置](../../../raw/current/scripts/prefabs/nitre.lua#L41-L43)、[基础量和潮湿倍率](../../../raw/current/scripts/tuning.lua#L1681-L1687)
2. 两种营火基础上限均为 270，起始 135，即第三档。正燃料档位按 `floor(当前占比 × 4) + 1` 计算，最多四档，归零单列。第一档是余烬（`EMBERS`），还有燃料便可添料。第四档从 75%（202.5）开始，已经满槽也仍可能消耗投入物，燃料量保持在上限。[基础时长](../../../raw/current/scripts/tuning.lua#L19-L29)、[火堆上限与初值](../../../raw/current/scripts/tuning.lua#L1697-L1703)、[档位计算](../../../raw/current/scripts/components/fueled.lua#L177-L179)、[接收和消耗](../../../raw/current/scripts/components/fueled.lua#L197-L226)、[燃料上限](../../../raw/current/scripts/components/fueled.lua#L305-L316)、[营火档位名](../../../raw/current/scripts/prefabs/campfire.lua#L89-L98)、[吸热营火档位名](../../../raw/current/scripts/prefabs/coldfire.lua#L75-L84)
3. 未受修正时，两种火每秒消耗 1 单位。世界正在下雨且火堆本体无 `rainimmunity` 组件，基础倍率改为 `1 + 2.5 × precipitationrate`，其他情况为 1。周期回调先按当前倍率扣燃料，再刷新雨耗和火焰档内显示，雨耗与投入潮湿燃料的惩罚分别计算。[营火雨耗](../../../raw/current/scripts/prefabs/campfire.lua#L33-L41)、[吸热营火雨耗](../../../raw/current/scripts/prefabs/coldfire.lua#L32-L40)、[基础雨耗常量](../../../raw/current/scripts/tuning.lua#L1697-L1703)、[点火启动扣料](../../../raw/current/scripts/components/burnable.lua#L375-L385)、[基础周期](../../../raw/current/scripts/components/fueled.lua#L83-L101)、[扣料顺序](../../../raw/current/scripts/components/fueled.lua#L325-L337)

## 营火烤制与吸热营火降温

- 持可烤制物品对普通营火操作，目标的 `cooker` 标签与仍有燃料是动作候选条件。服务端取出一份原料并复查 `cookable`、燃料和物品状态，正在燃烧或已被掷出者不通过。最低余烬档仍有燃料，可以烤制。成功生成熟品后走物品栏接收，未通过服务端检查的原料交回。[动作候选](../../../raw/current/scripts/componentactions.lua#L1105-L1113)、[服务端条件](../../../raw/current/scripts/components/cooker.lua#L12-L28)、[动作执行](../../../raw/current/scripts/actions.lua#L2014-L2041)
- 吸热营火的火焰随档位加大降温，宿主既无 `cooker` 标签也无对应组件，常规 `COOK` 无法使用。[吸热营火工厂](../../../raw/current/scripts/prefabs/coldfire.lua#L112-L156)、[降温配置](../../../raw/current/scripts/prefabs/coldfirefire.lua#L13-L16)、[吸热接线](../../../raw/current/scripts/prefabs/coldfirefire.lua#L51-L58)

## 熄灭后的灰烬与木炭

- 普通营火进入第四档时登记木炭，降回低档仍保留标记。原厂会另存待结算标记。自然耗尽或被灭火动作扑灭，都可进入零档回调并兑现这个标记，掉一份木炭，否则掉一份灰烬。吸热营火的同类回调只掉一份灰烬。[营火灭火和归零](../../../raw/current/scripts/prefabs/campfire.lua#L23-L26)、[营火产物与登记](../../../raw/current/scripts/prefabs/campfire.lua#L46-L80)、[木炭标记存读](../../../raw/current/scripts/prefabs/campfire.lua#L118-L125)、[吸热灭火](../../../raw/current/scripts/prefabs/coldfire.lua#L22-L25)、[吸热产物](../../../raw/current/scripts/prefabs/coldfire.lua#L43-L58)、[灭火动作](../../../raw/current/scripts/actions.lua#L1853-L1857)、[灭火事件](../../../raw/current/scripts/components/burnable.lua#L484-L492)
- 进入零档即取消添料、撤去碰撞并标为不可点击。一秒后开始淡出，最终移除本体。普通营火也同时拆除烤制组件。想保留灭火后可续用的设施，参见 [[reference/prefabs/firepit|火坑与吸热火坑]]。[营火终止](../../../raw/current/scripts/prefabs/campfire.lua#L46-L65)、[吸热营火终止](../../../raw/current/scripts/prefabs/coldfire.lua#L43-L58)、[淡出移除](../../../raw/current/scripts/simutil.lua#L575-L596)、[火坑归零](../../../raw/current/scripts/prefabs/firepit.lua#L52-L69)、[吸热火坑归零](../../../raw/current/scripts/prefabs/coldfirepit.lua#L51-L60)

## 暴食营火

- **注册与显示。** `campfire.lua` 在公开加载清单，返回 `quagmire_campfire` 注册。包装工厂先调用普通营火的 `fn()`，再在公共路径把显示名覆盖键设为 `campfire`，简中显示取「营火」。[加载](../../../raw/current/scripts/prefablist.lua#L197) [包装及注册](../../../raw/current/scripts/prefabs/campfire.lua#L213-L233) [覆盖键与显示读取](../../../raw/current/scripts/entityscript.lua#L687-L692) [覆盖赋值](../../../raw/current/scripts/entityscript.lua#L846-L850) [简中](../../../raw/current/scripts/languages/chinese_s.po#L342815-L342817)
- **暴食布局与交互对象。** 暴食起始地点选择 `Quagmire_Kitchen`，布局列有该营火，世界 Prefab 声明它为依赖。烤架、烤箱的公开安装目标接线看 [[reference/prefabs/quagmire-cooking-stations#安装与木箱|暴食火坑与炊具]]，临时营火使用自己的构造。旧模式建房与进局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[起始地点](../../../raw/current/scripts/map/startlocations.lua#L140-L145) [布局注册](../../../raw/current/scripts/map/layouts.lua#L992-L997) [放置项](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L5344-L5353) [世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L85-L95)
- **燃料和归零边界。** 主模拟先装配普通营火的燃料组件与四档配置，然后设置 `disable_charcoal = true`，把查看状态用的档位表和雨耗更新函数传给活动 `master_postinit`。普通最高档回调在此标记为真时把 `queued_charcoal` 设为假。若仍执行普通归零分支且届时无有效 `queued_charcoal`，掉灰烬。活动回调是否替换燃料、烤制和归零行为待同版服务端核验。[普通初始化](../../../raw/current/scripts/prefabs/campfire.lua#L163-L185) [灰烬与木炭分支](../../../raw/current/scripts/prefabs/campfire.lua#L46-L80) [传入的雨耗函数](../../../raw/current/scripts/prefabs/campfire.lua#L33-L41) [档位表](../../../raw/current/scripts/prefabs/campfire.lua#L89-L99) [活动装配](../../../raw/current/scripts/prefabs/campfire.lua#L213-L226)

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对两款营火皮肤、预览、主模拟的火焰偏移与清除。
- 2026-11-21，Steam buildid 26474873。核验普通营火与吸热营火的注册、简中名称、配方、主模拟初始化、火焰挂载、燃料种类与分档、雨耗、烤制和归零回调。
- 2026-11-28，Steam buildid 26797476。核验暴食营火注册、显示名、起始布局和公开初始化。缺 `quagmire_event_server`，活动回调内的实际改动未核验。[活动数据加载](../../../raw/current/scripts/entityscript.lua#L77-L87)
- Steam build `26797476` 定向核对幸存者营火皮肤的注册、简中键，以及预览和首个火焰 FX 的分路。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
