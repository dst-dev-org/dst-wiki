---
title: "猴子小屋（monkeyhut）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月亮码头岛的猴子小屋通过普通池和应急池放出火药猴。追踪放猴、回巢藏物、作祟、燃烧和锤拆。"
aliases: ["monkeyhut", "猴子小屋", "猴子屋刷猴", "猴屋应急放猴", "火药猴回家藏物", "猴子小屋被锤"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/monkeyhut.lua", "languages/chinese_s.po", "map/layouts.lua", "map/static_layouts/monkeyisland_01.lua", "map/static_layouts/monkeyisland_01_small.lua", "tuning.lua", "components/childspawner.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua", "prefabs/powdermonkey.lua", "brains/powdermonkeybrain.lua", "stategraphs/SGpowdermonkey.lua", "actions.lua", "components/piratespawner.lua", "standardcomponents.lua", "components/workable.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 猴子小屋（monkeyhut）

## 快速判断

- 职责与适用：月亮码头岛的猴子小屋通过 `childspawner` 放出火药猴。默认普通池 1 只、应急池 1 只。常规调度与季节、夜晚和休眠有关，受到锤击、作祟或点燃时另走显式释放入口。[子体配置](../../../raw/current/scripts/prefabs/monkeyhut.lua#L333-L359)、[默认值](../../../raw/current/scripts/tuning.lua#L6697-L6703)、[开停和夜晚](../../../raw/current/scripts/prefabs/monkeyhut.lua#L55-L85)、[锤击](../../../raw/current/scripts/prefabs/monkeyhut.lua#L37-L53)、[点燃](../../../raw/current/scripts/prefabs/monkeyhut.lua#L129-L133)、[作祟](../../../raw/current/scripts/prefabs/monkeyhut.lua#L193-L209)
- 优先使用：区分常规调度和受击等显式释放，再查普通／应急池库存。[依据](../../../raw/current/scripts/prefabs/monkeyhut.lua#L37-L85)
- 重要副作用：火药猴进屋时，房屋可以把猴子身上的物品转交世界的海盗藏物机制，还会移除猴子实体并恢复对应池内名额。[进屋回调](../../../raw/current/scripts/prefabs/monkeyhut.lua#L101-L115)、[进屋结算](../../../raw/current/scripts/components/childspawner.lua#L668-L715)、[藏物处理](../../../raw/current/scripts/components/piratespawner.lua#L21-L73)
- 修改边界：非专用端处理本地窗，子体、燃烧及送藏物都在服务端。[入口](../../../raw/current/scripts/prefabs/monkeyhut.lua#L269-L382)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `monkeyhut` 猴子小屋 | 本文件仅返回 `fn` 主体。构造网络、窗灯、障碍物理、覆雪和地图图标，非专用端创建本地窗，服务端安装子体生成、燃烧和拆除等组件 | 月亮码头岛常规和小型静态布局均引用 `monkeyhut_area`，该布局回调返回 `monkeyhut`。[简中](../../../raw/current/scripts/languages/chinese_s.po#L348335-L348337)、[端分界和工厂](../../../raw/current/scripts/prefabs/monkeyhut.lua#L269-L382)、[布局回调](../../../raw/current/scripts/map/layouts.lua#L96-L106)、[常规布局](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L882-L895)、[小型布局](../../../raw/current/scripts/map/static_layouts/monkeyisland_01_small.lua#L873-L885) |

## 放猴、回巢与藏物

1. **普通计时和应急池。** 默认配置的常规放出间隔基数为 10 秒，补充为 3 个游戏日。应急的范围参数为 10，能放出的数量还受应急提交上限和巢穴是否醒着控制。放出和补充分开接到世界设置定时器。构造见 `MONKEYHUT_ENABLED` 关闭时将普通池清空，禁用应急释放并停走两个计时；旧档可恢复池内数量，显式普通释放再按组件自己的门禁判断。常规计时到期时若巢穴休眠，组件可排队。醒来执行队列时先清排队标记，只有常规放出仍开启（`spawning` 为真）才尝试放出。例如排队后入夜停放，若唤醒处理时仍未重开，就会跳过这次放出。[小屋配置](../../../raw/current/scripts/prefabs/monkeyhut.lua#L333-L359)、[默认参数](../../../raw/current/scripts/tuning.lua#L6697-L6703)、[世界设置到期和接线](../../../raw/current/scripts/worldsettingsutil.lua#L34-L121)、[计时门禁](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L100)、[池内恢复](../../../raw/current/scripts/components/childspawner.lua#L407-L454)、[排队与唤醒处理](../../../raw/current/scripts/components/childspawner.lua#L579-L595)、[放出门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L737)、[应急提交和释放](../../../raw/current/scripts/components/childspawner.lua#L758-L792)
2. **相位与灯。** `StartSpawning` 检查非冬季、生成组件存在以及屋未烧焦。初始化和离开夜晚都可调用它，进入夜晚会停下常规放出并在 1 至不足 3 秒后尝试点灯，离开夜晚也按同一延迟熄灯。夜里放出的猴子若没有战斗目标，且普通巢外子体有效数至少为 1，放出回调会再次停计时。放出回调执行在这只猴子登记巢外之前，读取的是先前已登记的普通猴数量。回家回调在普通巢外数小于 1 时尝试开计时，此时当前住户仍在原巢外表中，回家的普通猴仍计入该数字。[开停和放出回调](../../../raw/current/scripts/prefabs/monkeyhut.lua#L55-L99)、[回家回调](../../../raw/current/scripts/prefabs/monkeyhut.lua#L101-L115)、[夜晚监听和灯](../../../raw/current/scripts/prefabs/monkeyhut.lua#L146-L191)、[初始化接线](../../../raw/current/scripts/prefabs/monkeyhut.lua#L348-L359)、[普通子体统计](../../../raw/current/scripts/components/childspawner.lua#L305-L313)、[生成回调](../../../raw/current/scripts/components/childspawner.lua#L554-L573)、[登记巢外](../../../raw/current/scripts/components/childspawner.lua#L615-L645)、[回家顺序](../../../raw/current/scripts/components/childspawner.lua#L668-L684)
3. **身上的物品和出门落点。** 放出回调给火药猴装备 `cutless`，额外以 30% 概率给 `monkey_smallhat`，两者标为 `personal_possession`。落点没有平台且地面无效时，回调生成 `splash_sink` 并移除该猴。[装备和落点](../../../raw/current/scripts/prefabs/monkeyhut.lua#L68-L99)
4. **回家动作及物品去向。** 火药猴 Brain 在夜晚可尝试无战斗目标的回家分支，持有符合条件的物品也可触发回家。两个入口都检查有归属且屋未燃烧或烧焦。SG 执行 `GOHOME` 后交 `childspawner` 接收记录在普通或应急巢外表中的猴子。入屋回调若找到世界 `piratespawner` 就调用 `StashLoot`，有当前藏物点时才处理物品。普通可藏品交藏物点，`irreplaceable` 掉在原地，个人物品、受诅咒或不符合可收纳条件的物品在非 `irreplaceable` 时删除。回调后移除火药猴实体并恢复相应池内名额。[住户工厂](../../../raw/current/scripts/prefabs/powdermonkey.lua#L327-L358)、[归巢与藏物 Brain](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L439-L453)、[藏物筛选](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L492-L511)、[行为分支](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L647-L669)、[SG 动作](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L9-L18)、[SG 执行](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L107-L140)、[动作分派](../../../raw/current/scripts/actions.lua#L2957-L2967)、[接收入屋](../../../raw/current/scripts/components/childspawner.lua#L668-L715)、[房屋藏物派发](../../../raw/current/scripts/prefabs/monkeyhut.lua#L101-L115)、[藏物结算](../../../raw/current/scripts/components/piratespawner.lua#L21-L73)、[接口](../../../raw/current/scripts/components/piratespawner.lua#L549-L551)

## 作祟、拆除与燃烧

- 未烧焦时每次锤击都尝试朝锤击者释放普通和应急池。满足普通 `CanSpawn` 的屋受作祟时，以 50% 概率尝试查找 25 范围内的 `character`，排除火药猴、玩家幽灵和出场景实体，找到目标才复用锤击回调。冬季阻止的是房屋启用常规放出的入口，锤击和作祟仍走显式释放。[锤击](../../../raw/current/scripts/prefabs/monkeyhut.lua#L37-L60)、[作祟目标](../../../raw/current/scripts/prefabs/monkeyhut.lua#L193-L209)、[放出门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L737)、[依次释放](../../../raw/current/scripts/components/childspawner.lua#L758-L792)
- 常态锤击工作量为 5。末次仍先执行锤击回调，随后熄火、移除生成组件，掉落木板一份及石头一份并生成木质倒塌，最终移除小屋。点燃时也尝试释放两池，此时没有传入目标。烧尽端清窗和遮蔽标签，通用结构回调停灯、把工作量降到 1 并移除生成组件。保存的燃烧中状态在读档时按烧焦处理。[掉落和拆除](../../../raw/current/scripts/prefabs/monkeyhut.lua#L19-L53)、[默认工作量](../../../raw/current/scripts/tuning.lua#L6697-L6703)、[锤击顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[组件接线](../../../raw/current/scripts/prefabs/monkeyhut.lua#L312-L326)、[火与存档](../../../raw/current/scripts/prefabs/monkeyhut.lua#L117-L144)、[烧尽 helper](../../../raw/current/scripts/standardcomponents.lua#L52-L75)、[停灯](../../../raw/current/scripts/standardcomponents.lua#L124-L128)、[显式掉落](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `childspawner`、`worldsettingstimer` | 保存普通及应急池，接管归巢并兼容旧档放出和补充时长 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[存读档](../../../raw/current/scripts/components/childspawner.lua#L332-L454)、[旧档接线](../../../raw/current/scripts/prefabs/monkeyhut.lua#L211-L213)、[定时器迁移](../../../raw/current/scripts/worldsettingsutil.lua#L71-L121) |
| `piratespawner`、`powder_monkey` | 世界组件选择当前藏物点。住户的 Brain 负责回巢选择，设施负责入屋后的藏物时机 | [[reference/components/piratespawner]]、[[reference/prefabs/powder-monkeys#火药猴的猴屋与礼物|火药猴]]。[放猴注册名](../../../raw/current/scripts/prefabs/monkeyhut.lua#L333-L337)、[火药猴简中](../../../raw/current/scripts/languages/chinese_s.po#L350065-L350067)、[归巢回调](../../../raw/current/scripts/prefabs/monkeyhut.lua#L101-L115) |
| 结构燃烧、遮蔽、窗与倒塌 | 结构通过烧尽消息清除遮蔽和本地窗，使用建筑燃烧与传播 helper，锤拆生成木质 `collapse_big` | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/workable]]、[[reference/prefabs/collapse_big]]。[接线](../../../raw/current/scripts/prefabs/monkeyhut.lua#L355-L379)、[窗构造](../../../raw/current/scripts/prefabs/monkeyhut.lua#L217-L243)、[拆除](../../../raw/current/scripts/prefabs/monkeyhut.lua#L25-L35) |

## 验证记录

- 核验主体、简中名、岛布局入口、双池计时、放猴、进屋藏物、作祟及拆除、燃烧存读档。
- 未覆盖岛屿地形生成概率、火药猴全行为及藏物点生成的其他入口。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
