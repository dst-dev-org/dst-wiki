---
title: "拳击袋族"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "普通拳击袋、明亮拳击袋和暗影拳击袋共享护甲穿戴与四位伤害牌，后两者附加对应阵营标签和位面实体减伤。"
aliases: ["punchingbag", "punchingbag_lunar", "punchingbag_shadow", "punchingbag_placer", "punchingbag_lunar_placer", "punchingbag_shadow_placer", "拳击袋", "明亮拳击袋", "暗影拳击袋", "伤害测试", "拳击袋穿戴护甲", "拳击袋伤害数字"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/punchingbag.lua", "recipes.lua", "languages/chinese_s.po", "components/combat.lua", "components/health.lua", "components/inventory.lua", "components/planarentity.lua", "components/damagetypebonus.lua", "components/equippable.lua", "components/trader.lua", "components/workable.lua", "components/lootdropper.lua", "components/burnable.lua", "standardcomponents.lua", "entityscript.lua", "stringutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 拳击袋族

## 快速判断

- **测一次打击。** `healthdelta.amount` 小于或等于 0 时，标牌显示绝对值向下取整，最多 9999。`amount = 0` 和格挡都会写 0。牌上保留最近一次写值，正向回血不刷新。[数字与事件](../../../raw/current/scripts/prefabs/punchingbag.lua#L32-L56)
- **对照护甲或阵营。** 三袋可交头部或身体装备。进战斗结算的护甲会吸收伤害并耗耐久。明亮与暗影型分别加 `lunar_aligned`／`shadow_aligned`，各自挂位面实体组件，普通伤害结算还会被压低。[穿戴](../../../raw/current/scripts/prefabs/punchingbag.lua#L72-L87)、[变体](../../../raw/current/scripts/prefabs/punchingbag.lua#L275-L303)、[入伤](../../../raw/current/scripts/components/combat.lua#L624-L666)
- **设施拆除。** 三袋共用锤击、焦化和装备处理。锤击时调用清装备，工作归零再结算配方返料。烧尽会卸下装备，移除可交易和受击组件。[锤击与烧尽](../../../raw/current/scripts/prefabs/punchingbag.lua#L90-L105)、[烧尽清理](../../../raw/current/scripts/prefabs/punchingbag.lua#L121-L141)

## 注册与构造

| 注册名／简中 | 工厂形态 | 配方与差异 |
|---|---|---|
| `punchingbag` 拳击袋 | `defaultfn` 调 `basefn` | 科学一级，草 ×3、木板 ×1。普通袋使用公共健康、装备、数字反馈。[注册](../../../raw/current/scripts/prefabs/punchingbag.lua#L270-L272)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L350160-L350162) |
| `punchingbag_lunar` 明亮拳击袋 | `lunarfn` 调 `basefn`，换 build 并加 `lunar_aligned` | 魔法二级，在普通材料上加纯粹辉煌 ×1。主模拟再挂 `planarentity`。[工厂](../../../raw/current/scripts/prefabs/punchingbag.lua#L275-L287)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L350165-L350167) |
| `punchingbag_shadow` 暗影拳击袋 | `shadowfn` 调 `basefn`，换 build 并加 `shadow_aligned` | 魔法二级，在普通材料上加纯粹恐惧 ×1。主模拟再挂 `planarentity`。[工厂](../../../raw/current/scripts/prefabs/punchingbag.lua#L291-L303)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L350170-L350172) |
| `punchingbag_placer`、`punchingbag_lunar_placer`、`punchingbag_shadow_placer` | 同厂三个 `MakePlacer` 返回 | 分别用三种 build 的 `placer` 动画作建造预览。[配方](../../../raw/current/scripts/recipes.lua#L571-L573)、[六个返回](../../../raw/current/scripts/prefabs/punchingbag.lua#L306-L313) |

`basefn` 在 `SetPristine` 前添加碰撞、网络实体、`structure`／`wooden`／`equipmentmodel`／`canwearhat`、动画和初始 `0000`，主模拟再挂交互与计分组件。两种对齐袋的 `inspectable.nameoverride` 指向普通袋，影响查看台词选键。物件名按各注册的 `STRINGS.NAMES` 翻译。[公共构造](../../../raw/current/scripts/prefabs/punchingbag.lua#L160-L218)、[查看选键](../../../raw/current/scripts/stringutil.lua#L364-L376)、[物件名](../../../raw/current/scripts/entityscript.lua#L687-L692)

## 关联机制导航

| 对象 | 本设施的接线与范围 | 依据 |
|---|---|---|
| `combat`、`health`、`debuffable`、`colouradder`、`bloomer` | 主模拟的打击与状态宿主。最大生命 10009、下限 1、每 0.1 秒安排一次 10009 的回复。掉血事件写数，受击事件只播放反馈。 | [[reference/components/combat]]、[[reference/components/health]]、[挂载](../../../raw/current/scripts/prefabs/punchingbag.lua#L201-L218)、[回复调度](../../../raw/current/scripts/components/health.lua#L319-L345)、[监听](../../../raw/current/scripts/prefabs/punchingbag.lua#L251-L255) |
| `planarentity`、阵营伤害标签 | 两个对齐型挂该组件，普通伤害经过位面变换，攻击方或武器按目标标签配置的加成也可能命中。相应标签配置须在攻击方存在才有倍率。 | [[reference/components/planarentity]]、[攻击计入](../../../raw/current/scripts/components/combat.lua#L889-L896)、[标签取值](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L56)、[[reference/prefabs/planar_hit_fx|位面表现]] |
| `inventory`、`trader`、`equippable` | 普通库存格为 0，承载装备的槽独立。`trader` 自定义头身槽接收测试，设置非消耗、允许非 tradable。`equipmentmodel` 使支持该回调的装备走额外模型演出。 | [[reference/components/equippable]]、[实装](../../../raw/current/scripts/prefabs/punchingbag.lua#L221-L235)、[模型回调](../../../raw/current/scripts/components/equippable.lua#L92-L106) |
| `workable`、`lootdropper`、`hauntable`、`burnable`、`propagator` | 锤击初值 6，完成生成木质倒塌。中型建筑燃烧及传播，烧尽走定制清理再保留焦架。主模拟运行。 | [安装](../../../raw/current/scripts/prefabs/punchingbag.lua#L224-L248)、[[reference/prefabs/collapse_big|倒塌特效]] |

## 打击读数与装备边界

- 带装备时先走库存防护，包括有效抗性、装备伤害类型倍率、护甲吸收和相应耐久扣损。对齐袋还对进入该分支的正普通伤害应用 `4 × (sqrt(4 × damage + 64) − 8)`，再汇入剩余特殊伤害，最终交 `health:DoDelta`。因此同一武器在三袋上的读数会随目标标签、护甲及位面防护而变。[库存防护](../../../raw/current/scripts/components/inventory.lua#L408-L452)、[特殊防护与扣耐久](../../../raw/current/scripts/components/inventory.lua#L455-L499)、[位面公式](../../../raw/current/scripts/components/planarentity.lua#L7-L12)、[受击至生命](../../../raw/current/scripts/components/combat.lua#L624-L678)
- 战斗把结算后的伤害传给 `DoDelta`。生命组件先检查提前返回条件，再应用吸收、修改回调和单次伤害上限等当次适用的调整。`SetVal` 按上下限钳制实际生命，随后 `healthdelta.amount` 仍携带这些调整后的提议变化量。牌面取该事件量的非正值绝对值，故 `SetPercent` 触发的零变化事件也可清牌。`blocked` 写 0。`attacked` 播放 hit 和受击声，4 帧内仍在 hit 时跳过重播动画。[战斗入参](../../../raw/current/scripts/components/combat.lua#L652-L678)、[生命钳制](../../../raw/current/scripts/components/health.lua#L566-L582)、[零变化入口](../../../raw/current/scripts/components/health.lua#L551-L554)、[事件参数](../../../raw/current/scripts/components/health.lua#L624-L649)、[战斗分发](../../../raw/current/scripts/components/combat.lua#L715-L730)、[数字和受击](../../../raw/current/scripts/prefabs/punchingbag.lua#L32-L69)
- 接收测试检查 `equippable` 与 HEAD／BODY 槽。接收成功后默认取一件，回调先丢出该槽旧件，再尝试 `Inventory:Equip`。后者另查装备限制等条件，自定义交付通过和真正穿上要分别判定。[接收与替换](../../../raw/current/scripts/prefabs/punchingbag.lua#L72-L87)、[交付顺序](../../../raw/current/scripts/components/trader.lua#L104-L153)、[装备门槛](../../../raw/current/scripts/components/inventory.lua#L1266-L1281)
- 锤击回调用 `DropEverything(true)`，具有 `keepondeath` 的装备服从库存例外。归零时在该回调之后掉配方返料。普通按 50% 逐项上取整。烧尽时 `burnable` 先推 `onburnt` 事件，再调用宿主的烧尽回调。回调先移除存在的交易和活化组件，再调用 `DropEverything()`，随后移除战斗、生命与相关监听。默认焦架剩 1 点工作量，锤焦架按 25% 逐项上取整并另掷 40% 木炭。[工作顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[装备卸载](../../../raw/current/scripts/components/inventory.lua#L1906-L1916)、[宿主回调](../../../raw/current/scripts/prefabs/punchingbag.lua#L90-L105)、[烧尽分派](../../../raw/current/scripts/components/burnable.lua#L291-L299)、[焦化](../../../raw/current/scripts/prefabs/punchingbag.lua#L121-L141)、[焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)
- 保存时正燃和已焦都写 `data.burnt`。组件数据先载入，宿主随后重放烧尽清理，所以普通存档的装备经库存恢复，焦档会再走卸装备。数字在构造时置 0，宿主存档只记录烧焦条件。[装备载入](../../../raw/current/scripts/components/inventory.lua#L293-L313)、[读档顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[宿主存档](../../../raw/current/scripts/prefabs/punchingbag.lua#L144-L157)

## 验证记录

- 同版源码核对三工厂、译名、配方、目标标签与实际入伤、显示和装备处理、拆烧与读档。熔炉竞技场仅确认宿主发出伤害追踪登记事件，未沿活动统计结算。[活动接线](../../../raw/current/scripts/prefabs/punchingbag.lua#L258-L266)
- 游戏未运行。未核牌面视觉、多人同帧与引擎动画表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
