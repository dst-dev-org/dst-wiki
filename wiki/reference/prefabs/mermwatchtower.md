---
title: "鱼人堡垒（mermwatchtower）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "沃特在沼泽建造的守卫站。追踪跨分片鱼人王、旗帜与常规放守卫、锤击应战、海带盘及冬季补充周期。"
aliases: ["mermwatchtower", "mermwatchtower_placer", "鱼人堡垒", "鱼人哨塔", "鱼人堡垒刷守卫", "没鱼人王鱼人堡垒", "鱼人堡垒旗帜", "鱼人堡垒冬天", "mermwatchtower_mystical", "mermwatchtower_swamp", "神秘鱼人哨站", "苔藓鱼人堡垒"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mermwatchtower.lua", "languages/chinese_s.po", "prefabutil.lua", "recipes.lua", "prefabs/wurt.lua", "tuning.lua", "worldsettings_overrides.lua", "components/childspawner.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua", "components/mermkingmanager.lua", "components/shard_mermkingwatcher.lua", "prefabs/merm.lua", "brains/mermguardbrain.lua", "stategraphs/SGmerm.lua", "prefabs/offering_pot.lua", "mathutil.lua", "components/workable.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人堡垒（mermwatchtower）

## 快速判断

- 职责与适用：堡垒开启常规放 `mermguard` 时检查鱼人王，其他分片的王也有效。旗帜和描述使用同一王状态。锤击、点燃和附近守卫应战可直接尝试释放现有名额中的守卫。普通鱼人的巢穴见 [[reference/prefabs/mermhouse|漏雨的小屋与鱼人工艺屋]]。[门禁和旗帜](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L36-L64)、[跨分片查询](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L296)、[点燃和描述](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L100-L125)、[守卫应战](../../../raw/current/scripts/prefabs/merm.lua#L194-L229)
- 优先使用：旗帜及普通放出先查鱼人王，补员计时见[守卫回巢与补充](#守卫回巢与补充)。[王门禁](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L15-L64)
- 重要副作用：默认 1 个普通守卫名额，基础放出间隔 10 秒，基础补充周期半个游戏日。海带盘改剩余补充计时及下一轮补充周期，冬季切换只改组件的后续补充周期。[堡垒配置](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L296-L307)、[默认值](../../../raw/current/scripts/tuning.lua#L4768-L4771)、[冬季切换](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L110-L118)、[海带盘倍率](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L217-L246)
- 修改边界：堡垒工厂的显示与摆放辅助在端分界前接入，守卫池、锤拆和王事件监听在主模拟端。[堡垒工厂](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L248-L340)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mermwatchtower` 鱼人堡垒 | `fn` 在端分界前装网络、障碍物理、地图标和旗帜隐藏，非专用端装海带盘的摆放提示，服务端装掉落、锤拆、守卫池、检查描述及事件监听 | 配方要求 `merm_builder`、`SCIENCE_ONE` 与沼泽地块。沃特带该标签，材料为木板 5、触手皮 1、[[reference/prefabs/spear|长矛]] 2。[注册](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L355-L356)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L348150-L348152)、[工厂](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L248-L340)、[配方](../../../raw/current/scripts/recipes.lua#L109)、[地块测试](../../../raw/current/scripts/recipes.lua#L61-L64)、[沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L408) |
| `mermwatchtower_placer` | 同文件以 `MakePlacer` 返回摆放预览 | 使用 `merm_guard_tower` 的 `idle`，无效摆放且鼠标未受阻时由回调尝试播放台词，配方负责判地块。[预览与台词](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L345-L356)、[摆放 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[配方测试](../../../raw/current/scripts/recipes.lua#L61-L64) |

## 鱼人王门禁与旗帜

1. **从王状态到设施。** `HasKingAnywhere()` 先查本分片是否有存活的王，再查 `shard_mermkingwatcher`。构造有王时尝试开启常规调度。收到跨分片建王事件，且堡垒未烧焦并保留子体组件，调度开启、显示旗帜。收到失王事件后停常规放出，降旗动画结束时隐藏旗帜。建成和受击也会直接按王状态刷新旗帜，检查描述选择相应的有王或无王台词。[查询](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L296)、[主分片事件](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L17-L36)、[分片同步事件](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L207-L214)、[调度和旗帜](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L15-L64)、[台词与旗动画](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L120-L141)、[监听及初值](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L310-L336)
2. **从调度到实体。** 常规到期看组件的 `spawning`、库存和唤醒条件，休眠可排队，随后尝试查找行走落点。到期回调本身不再查询王。出生成功才扣库存并登记巢外归属。白天放出的守卫无战斗目标且已有至少 1 只登记在外时，回调停常规放出。回巢回调在巢外数小于 1 时尝试按王门禁重新开启。两个回调分别在当前子体进入和移出巢外表之前执行。世界设置能改常规名额和补充基数，关闭时清空初始普通池并禁用两项计时器。[到期](../../../raw/current/scripts/worldsettingsutil.lua#L34-L48)、[落点与出生](../../../raw/current/scripts/components/childspawner.lua#L532-L573)、[排队](../../../raw/current/scripts/components/childspawner.lua#L579-L595)、[扣库存](../../../raw/current/scripts/components/childspawner.lua#L615-L633)、[接回顺序](../../../raw/current/scripts/components/childspawner.lua#L668-L684)、[堡垒回调](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L66-L86)、[开关和世界设置](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L296-L308)、[档位](../../../raw/current/scripts/worldsettings_overrides.lua#L1260-L1295)
3. **显式释放与战斗。** 未烧焦受锤时朝锤击者、点燃时无指定目标，调用 `ReleaseAllChildren`。附近已有战斗目标的守卫受击时也能请求堡垒放出同伴。这些入口按子体库存和落点等条件尝试放出，守卫出生时可接受传入的战斗目标。`mermguard` 装 `SGmerm` 和守卫 Brain，Brain 处理追击、冷却时闪避等行为。王消失时堡垒停常规放出，已在外的守卫在自身回调中降级为小型守卫。无王时经显式入口新放出的守卫也在初始化时走降级。[锤击](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L36-L45)、[点燃](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L100-L108)、[住户应战](../../../raw/current/scripts/prefabs/merm.lua#L194-L229)、[放出门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L737)、[释放](../../../raw/current/scripts/components/childspawner.lua#L758-L792)、[分配目标](../../../raw/current/scripts/components/childspawner.lua#L554-L573)、[工厂与战斗](../../../raw/current/scripts/prefabs/merm.lua#L1290-L1330)、[鱼人状态图](../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L62)、[守卫 Brain](../../../raw/current/scripts/brains/mermguardbrain.lua#L348-L364)、[失王与初始化](../../../raw/current/scripts/prefabs/merm.lua#L1218-L1239)、[降级](../../../raw/current/scripts/prefabs/merm.lua#L552-L565)

## 守卫回巢与补充

- 子体组件登记堡垒为守卫的家。守卫 Brain 可以无领主时绕记忆的家活动，Brain 中王座相关的移除分支针对 `return_to_king`，平日没有普通鱼人的白天 `GOHOME` 决策。守卫沿用鱼人失去随从关系后离屏归家的路径，实体休眠、无领主且能算出回家时间才排任务，唤醒会取消。完成时在家周围放下装备，再交子体组件接回，组件移除实体并补还名额。[登记归属](../../../raw/current/scripts/components/childspawner.lua#L457-L480)、[绕家](../../../raw/current/scripts/brains/mermguardbrain.lua#L259-L265)、[王座分支](../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L388)、[守卫活动](../../../raw/current/scripts/brains/mermguardbrain.lua#L400-L430)、[行程和随从标记](../../../raw/current/scripts/prefabs/merm.lua#L607-L666)、[事件接线](../../../raw/current/scripts/prefabs/merm.lua#L1140-L1150)、[接回结算](../../../raw/current/scripts/components/childspawner.lua#L668-L715)
- 默认补充基数是半天，名额有缺才补；定时器按组件周期及浮动安排下一轮。冬季状态变化把组件补充周期设为基数的 12 倍，离开冬季恢复基数，当前定时器不会为此重标。堡垒收到 7 距离内 [[reference/prefabs/offering_pot|食堂海带盘]] 状态事件时，取已登记的盘中占用格数最高的一个，0 至 6 格将基数倍率从 1 改到 0.5。新建堡垒的记录为空。先装盘后建堡垒，要等该盘新增或取走海带、发出合格的非零格数更新，才会计入加速。供奉事件既设组件周期，也按比例重标已启用的补充计时器。组件周期由最后生效的冬季或供奉事件设定，两者没有乘算叠加。[缺额补充](../../../raw/current/scripts/worldsettingsutil.lua#L50-L59)、[组件周期和浮动](../../../raw/current/scripts/components/childspawner.lua#L113-L119)、[冬季分支](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L110-L118)、[建成回调](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L127-L131)、[供奉监听](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L323-L336)、[供奉倍率](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L217-L246)、[海带盘发出的数量](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L148)、[海带盘的格数更新入口](../../../raw/current/scripts/prefabs/offering_pot.lua#L358-L359)、[基础参数](../../../raw/current/scripts/tuning.lua#L4768-L4771)、[距离参数](../../../raw/current/scripts/tuning.lua#L8309-L8310)、[换算](../../../raw/current/scripts/mathutil.lua#L18-L21)、[计时重标](../../../raw/current/scripts/components/worldsettingstimer.lua#L153-L167)

## 燃烧、作祟与拆除

- 常态锤击工作量为 2。末次锤击仍先走受击回调，拆除回调再熄火、移除生成组件、掉落并生成木质 `collapse_big`。正常返木板 3、触手皮 1、长矛 1。烧尽停用地图标、工作量降为 1，存在超过 5 秒时再尝试释放，随后移除子体组件。烧尽再拆按四分之一向上取整，返木板 2、触手皮 1、长矛 1，并有 40% 概率多出木炭。堡垒的作祟使用通用 `MakeHauntableWork`，本版 helper 只注册空回调，返回失败，不推进工作。[工作量与作祟接线](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L288-L321)、[回调顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[拆除](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L23-L45)、[配方](../../../raw/current/scripts/recipes.lua#L109)、[返料公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[返料系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[配方和木炭结算](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)、[通用烧尽](../../../raw/current/scripts/standardcomponents.lua#L52-L75)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)
- 燃烧或烧焦都存为 `burnt`，读档按烧焦恢复。常规和补充计时有旧档迁移，守卫池内外和 `spawning` 状态由子体组件保存。如果存档有已启动的 `spawning`，恢复池内外状态时可据此恢复调度，不经过堡垒的开启函数。[烧焦读写](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L88-L108)、[计时迁移](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L133-L135)、[组件存读档](../../../raw/current/scripts/components/childspawner.lua#L332-L454)、[读档重启调度](../../../raw/current/scripts/components/childspawner.lua#L483-L503)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `mermkingmanager`、`shard_mermkingwatcher` | 维护跨分片王状态，本页使用其当前版本的查询与事件接线 | [[reference/components/mermkingmanager]]、[[reference/components/shard_mermkingwatcher]]。[查询](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L296)、[监听](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L332-L334) |
| `childspawner`、`worldsettingstimer` | 管理守卫住户和两个计时，世界设置及供奉状态改变计时配置 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[堡垒接线](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L296-L308)、[供奉](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L217-L246) |
| `mermguard`、`collapse_big` | 组件实际尝试放守卫，拆除生成木质倒塌 | [[reference/prefabs/merm#招募与住处|鱼人守卫的招募与住处]]、[[reference/prefabs/collapse_big]]。[守卫工厂](../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780)、[放出配置](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L296-L302)、[倒塌](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L23-L34) |
| 鱼人堡垒皮肤 | 神秘鱼人哨站 `mermwatchtower_mystical` 和苔藓鱼人堡垒 `mermwatchtower_swamp` 均由皮肤工厂注册，换用堡垒的皮肤动画 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8381-L8403)、[映射](../../../raw/current/scripts/prefabskins.lua#L1288-L1291)、[皮肤初始化](../../../raw/current/scripts/prefabskin.lua#L1699-L1700)、[动画替换](../../../raw/current/scripts/prefabskin.lua#L106-L112)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L404590-L404597) |

## 验证记录

- 核验主体、预览、简中和皮肤归属，追踪王状态、普通调度、显式释放、守卫归巢、供奉、季节和烧拆。
- 未覆盖鱼人王获得过程、守卫全行为、皮肤逐款表现及跨分片实机同步。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
