---
title: "暗夜剑（nightsword）"
created: "2026-11-06"
updated: "2026-12-20"
type: prefab
summary: "原版暗影操控器武器 nightsword：HANDS 槽近战武器，伤害 68、耐久 100 仅攻击磨损，装备期持续扣理智（魔法系，Maxwell 免疫），影子等级 2 供 Maxwell 影像随从增伤；耗尽整实体移除，六款皮肤各配装备跟随攻击爆发 FX。"
aliases: ["nightsword", "暗夜剑", "Dark Sword", "暗影武器", "nightsword_cotl", "咩咩之刃", "nightsword_curve", "扭曲匕首", "nightsword_dessert", "暗鳞军刀", "nightsword_lightsbane", "魔光剑", "nightsword_sharp", "腐败刀锋", "nightsword_wizard", "诅咒之剑"]
tags: [prefab, item, equipment]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightsword.lua", "prefabs/nightsword_cotl_fx.lua", "prefabs/shadowchesspieces.lua", "prefabs/skinprefabs.lua", "prefabs/magicprototyper.lua", "prefabs/waxwell.lua", "prefabs/wanda.lua", "prefabs/walter.lua", "prefabs/gestalt_guard.lua", "prefabs/hats.lua", "components/weapon.lua", "components/finiteuses.lua", "components/equippable.lua", "components/inspectable.lua", "components/inventoryitem.lua", "components/sanity.lua", "components/shadowlevel.lua", "components/combat.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "stategraphs/SGshadowwaxwell.lua", "standardcomponents.lua", "prefabskin.lua", "tuning.lua", "constants.lua", "recipes.lua", "recipes_filter.lua", "map/boons.lua", "worldgen_main.lua", "wx78_moduledefs.lua", "scenarios/chest_insanity.lua", "languages/chinese_s.po", "prefabskins.lua", "prefabs/nightsword_curve_fx.lua", "prefabs/nightsword_lightsbane_fx.lua", "prefabs/nightsword_sharp_fx.lua", "prefabs/nightsword_wizard_fx.lua", "prefabs/player_common.lua", "stringutil.lua", "prefabs/nightsword_dessert_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗夜剑（nightsword）

## 快速判断

- 职责与适用：`prefabs/nightsword.lua` 顶层 `fn` 直接注册的单注册可拾取手持武器（物品＋装备）：weapon 伤害＋finiteuses 耐久＋equippable HANDS 槽，特色是 `equippable.dapperness`（装备期持续扣理智，标记魔法系）与 shadowlevel 影子等级 2；无 tool、无 onattack 定制、同文件无 quagmire 分支。[源文件](../../../raw/current/scripts/prefabs/nightsword.lua#L28-L87)
- 优先使用：复刻"伤害＋耐久＋理智代价"手持武器按[注册与构造](#注册与构造)组装；改伤害／耐久／理智惩罚查数值表与[典型接入](#典型接入)；从零造手持武器查 [[cookbook/equipment/hand]]；无耐久/耐久型/吸血型对照 [[reference/prefabs/hambat]]／[[reference/prefabs/spear]]／[[reference/prefabs/batbat]]。
- 重要副作用：装备期间按 `TUNING.CRAZINESS_MED` 每秒约 −0.333 理智（普通角色；Maxwell 免疫、Wanda 按年龄减免，见导航）；耐久耗尽 `SetOnFinished(inst.Remove)` 整个实体移除；影子等级 2 被 Maxwell 影像随从增伤消费。[dapperness 消费](../../../raw/current/scripts/components/sanity.lua#L513-L523)、[耗尽移除](../../../raw/current/scripts/prefabs/nightsword.lua#L69)
- 修改边界：标签与 floater 挂公共端、组件挂主模拟（[分界](../../../raw/current/scripts/prefabs/nightsword.lua#L55-L59)）；皮肤事件在装备回调内、皮肤 FX 由 prefabskin 事件接线；dapperness 无独立组件（是 equippable 字段，消费链按角色覆盖）；不覆盖皮肤贴图内容。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `nightsword` | 无包装工厂：`fn()` 直接构造，无 postinit | 物品＋装备；皮肤经 `nightsword_init_fn`（带 equipped 监听，见[皮肤](#皮肤装备跟随-fx)）。[注册](../../../raw/current/scripts/prefabs/nightsword.lua#L89)、[皮肤 init](../../../raw/current/scripts/prefabskin.lua#L3290-L3305) |

共同初始化（[nightsword.lua#L28-L87](../../../raw/current/scripts/prefabs/nightsword.lua#L28-L87)）：实体组件＋`MakeInventoryPhysics` → `SetBank("nightmaresword")`＋`SetBuild("nightmaresword")`＋`PlayAnimation("idle")` → 公共端标签 `shadow_item`／`shadow`／`sharp`／`weapon`（[pristine 镜像注释](../../../raw/current/scripts/prefabs/nightsword.lua#L46-L47)）／`shadowlevel`（[pristine 镜像注释](../../../raw/current/scripts/prefabs/nightsword.lua#L49-L50)）→ `MakeInventoryFloatable("med", 0.05, {1.0, 0.4, 1.0}, true, -17.5, {sym_build = "swap_nightmaresword", bank = "nightmaresword"})` → `SetPristine`（非主模拟返回）→ 主模拟依次 weapon → finiteuses → inspectable → inventoryitem → equippable → shadowlevel → `MakeHauntableLaunch`。装备槽不逐 prefab 设置，用组件默认 HANDS。[equippable 默认](../../../raw/current/scripts/components/equippable.lua#L29)、[EQUIPSLOTS.HANDS](../../../raw/current/scripts/constants.lua#L656)

名称键经简中 .po `msgctxt` 核验：`STRINGS.NAMES.NIGHTSWORD`＝暗夜剑（Dark Sword）。[.po](../../../raw/current/scripts/languages/chinese_s.po#L348969-L348972)

数值（tuning 键＋实际值；`wilson_attack`＝34×倍率 1，[tuning.lua#L31-L37](../../../raw/current/scripts/tuning.lua#L31-L37)）：

| 项 | 键 | 实际值 |
|---|---|---|
| 武器伤害 | `TUNING.NIGHTSWORD_DAMAGE`＝`wilson_attack`×2 | 68 生命值（源码推导，[tuning.lua#L347](../../../raw/current/scripts/tuning.lua#L347)） |
| 耐久上限 | `TUNING.NIGHTSWORD_USES` | 100（[tuning.lua#L174](../../../raw/current/scripts/tuning.lua#L174)） |
| 每次攻击磨损 | weapon `attackwear`（从未赋值） | 攻击磨损基值 1 耐久点/次，另受武器与攻击者倍率影响（无 tool、无 `SetConsumption`；[OnAttack 结算](../../../raw/current/scripts/components/weapon.lua#L111-L120)） |
| 装备理智变化 | `TUNING.CRAZINESS_MED`＝−100/`day_time`（＝−100/300） | ≈−0.333 理智/秒（源码推导；`is_magic_dapperness = true`，[tuning.lua#L2235](../../../raw/current/scripts/tuning.lua#L2235)、[接线](../../../raw/current/scripts/prefabs/nightsword.lua#L78-L79)） |
| 影子等级 | `TUNING.NIGHTSWORD_SHADOW_LEVEL` | 2（[tuning.lua#L2879](../../../raw/current/scripts/tuning.lua#L2879)） |

获取途径（均在快照内核验）：

| 途径 | 内容与证据 |
|---|---|
| 配方：噩梦燃料 5＋活木头 1，`TECH.MAGIC_THREE`（＝{MAGIC=3}，暗影操控器 researchlab3 档） | [配方](../../../raw/current/scripts/recipes.lua#L483)、[TECH](../../../raw/current/scripts/constants.lua#L1250)、[暗影操控器树](../../../raw/current/scripts/tuning.lua#L1286-L1288)、[researchlab3](../../../raw/current/scripts/prefabs/magicprototyper.lua#L219) |
| 影子棋子掉落：shadow_rook／shadow_knight／shadow_bishop 共用 `lootsetfn`，等级 ≥3 时追加 nightsword＋armor_sanity＋shadowheart＋噩梦燃料 | [lootsetfn](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L47-L68)、[挂接](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L402)、[三注册](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L552-L554) |
| 世界生成：Rare 组 `Level4Boon` 的 `item_area` 从 8 件物品随机抽 1（含 nightsword）；Rare 98% 概率被跳过 | [boons](../../../raw/current/scripts/map/boons.lua#L163-L166)、[Rare 跳过](../../../raw/current/scripts/worldgen_main.lua#L271)、[数量循环](../../../raw/current/scripts/worldgen_main.lua#L368-L372) |
| scenario 陷阱箱：`chest_insanity` 的 loot 含 nightsword×1（开箱触发陷阱时经 `AddChestItems` 装入）；仅对应 scenario 启用时生效 | [nightsword 条目](../../../raw/current/scripts/scenarios/chest_insanity.lua#L9-L11)、[装箱](../../../raw/current/scripts/scenarios/chest_insanity.lua#L29) |

配方过滤归 crafting 菜单 WEAPONS 与 MAGIC 两类。[WEAPONS](../../../raw/current/scripts/recipes_filter.lua#L1050)、[MAGIC](../../../raw/current/scripts/recipes_filter.lua#L1473)

配方原料中文名经 .po 核验：Nightmare Fuel=噩梦燃料（[L348940-L348942](../../../raw/current/scripts/languages/chinese_s.po#L348940-L348942)）、Living Log=活木头（[L347525-L347527](../../../raw/current/scripts/languages/chinese_s.po#L347525-L347527)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：weapon | 仅 `SetDamage(NIGHTSWORD_DAMAGE)`；无 onattack／射程／投射 | 主模拟；`OnAttack` 推 `weapononattack` 事件后按 `(attackwear or 1)×multipliers` 扣耐久 | [[reference/components/weapon#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/nightsword.lua#L61-L62)、[OnAttack](../../../raw/current/scripts/components/weapon.lua#L105-L121) |
| 组件：finiteuses | 上限＝当前＝100；`SetOnFinished(inst.Remove)`；未设 `SetConsumption` | 主模拟；耗尽先加 `usesdepleted` 标签再调回调 | [[reference/components/finiteuses#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/nightsword.lua#L66-L69)、[SetUses](../../../raw/current/scripts/components/finiteuses.lua#L64-L79) |
| 组件：equippable | `SetOnEquip`／`SetOnUnequip`：覆盖 `swap_object`、ARM_carry／ARM_normal 显隐、皮肤事件；`dapperness = CRAZINESS_MED`＋`is_magic_dapperness = true` | 主模拟；槽默认 HANDS；dapperness 在每次理智 Recalc 时读取（见下条） | [[reference/components/equippable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/nightsword.lua#L75-L79)、[onequip](../../../raw/current/scripts/prefabs/nightsword.lua#L7-L17) |
| 数据：dapperness 消费链 | 无独立 dapperness 组件：sanity `Recalc` 遍历装备槽逐件取 `GetDapperness`；`Wet_Item_Dapperness` 额外叠加湿装备修正 | 普通角色默认路径；Walter 仅认 `is_magic_dapperness`（本剑受影响）；Maxwell 对 `shadow_item` 负值 ×0；Wanda 按年龄 ×1／0.33／0；WX-78 理智电路只放大正值 | [[reference/components/sanity#关键接口]]；[Recalc](../../../raw/current/scripts/components/sanity.lua#L513-L523)、[Walter](../../../raw/current/scripts/prefabs/walter.lua#L754-L759)、[Maxwell](../../../raw/current/scripts/prefabs/waxwell.lua#L179-L183)、[Wanda](../../../raw/current/scripts/prefabs/wanda.lua#L201-L213)、[WX-78](../../../raw/current/scripts/wx78_moduledefs.lua#L224-L244) |
| 组件：shadowlevel | `SetDefaultLevel(TUNING.NIGHTSWORD_SHADOW_LEVEL)`＝2 | 主模拟；pristine 加同名标签镜像 | [[reference/components/shadowlevel#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/nightsword.lua#L81-L82) |
| 组件：inspectable／inventoryitem | 检视与拾取 | 主模拟 | [[reference/components/inspectable#关键接口]]、[[reference/components/inventoryitem#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/nightsword.lua#L71-L73) |
| 组件：floater | 公共端 `MakeInventoryFloatable("med", 0.05, {1.0, 0.4, 1.0}, true, -17.5, swap_data)`，浮水换 swap_nightmaresword | 公共端；`SetBankSwapOnFloat(true, -17.5, swap_data)` | [[reference/components/floater#关键接口]]；[调用](../../../raw/current/scripts/prefabs/nightsword.lua#L52-L53)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) |
| 组件：hauntable | `MakeHauntableLaunch(inst)` 固定小冷却，回调直接弹飞并返回 true，不抽概率 | 主模拟 | [[reference/components/hauntable#按效果选工厂]]；[调用](../../../raw/current/scripts/prefabs/nightsword.lua#L84)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096) |
| API／数据：`sharp` 标签 | `Combat:GetImpactSound` 按武器 `sharp` 切命中音效档 | 命中穿甲结算时读取 | [[reference/components/combat#关键接口]]；[消费](../../../raw/current/scripts/components/combat.lua#L745-L747) |
| API／数据：`shadow` 标签 | 装备态攻击呼啸音换 `dontstarve/wilson/attack_nightsword`（服务端 SG 与客户端预测各一处） | 持握攻击时读取 | [服务端](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10934)、[客户端](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L5205) |
| API／数据：`shadow_item` 标签 | 消费端：Maxwell／Wanda 理智减免（见上）；Wanda 装备 shadow_item 武器时攻击伤害乘年龄系数（老×1.75／中×1.2／青×1，经 `customdamagemultfn`，作用于武器伤害 68）＋命中影子 FX；gestalt_guard 对装备者仇恨升到 3 级；voidcloth 套装 buff 条件之一（另需 `planardamage` 组件，本剑不满足） | 各自消费时机判定 | [Wanda 乘数](../../../raw/current/scripts/prefabs/wanda.lua#L271-L285)、[乘数与 FX 接线](../../../raw/current/scripts/prefabs/wanda.lua#L431-L432)、[Wanda FX](../../../raw/current/scripts/prefabs/wanda.lua#L287-L305)、[gestalt_guard](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L63)、[voidcloth 条件](../../../raw/current/scripts/prefabs/hats.lua#L4006-L4011) |
| 关联 Prefab：[[reference/prefabs/shadowwaxwell|暗影傀儡]]系影像随从 | shadowlevel 消费：protector 形态伤害＝20＋4×领导者装备 shadowlevel 总和（本剑装备态贡献 2）；Maxwell 装备时按 level 播报 | Maxwell 专属；只统计装备槽内物品 | [protector 增伤](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L144-L160)、[20＋4/级](../../../raw/current/scripts/tuning.lua#L2815-L2816)、[装备播报](../../../raw/current/scripts/prefabs/waxwell.lua#L225-L241) |
| 关联 Prefab：shadow_rook／shadow_knight／shadow_bishop | 等级 ≥3 时 `lootsetfn` 把 nightsword 加入掉落 | 影子棋子被击杀时，主模拟 | [掉落分支](../../../raw/current/scripts/prefabs/shadowchesspieces.lua#L59-L61) |
| 皮肤 | 6 种 Elegant／Woven 皮肤，各配独立 `*_fx` 攻击爆发 FX；中文名与接线见下小节 | 装备态跟随宿主 | 见[皮肤小节](#皮肤装备跟随-fx) |
| 资源：anim／swap 动画包 | nightmaresword.zip（bank＋build）／swap_nightmaresword.zip（持握符号） | 静态声明 | [声明](../../../raw/current/scripts/prefabs/nightsword.lua#L1-L5) |

## 典型接入

### 调整暗夜剑的伤害、耐久与理智惩罚

- 前提与选择：服务端 `modmain.lua`；nightsword 无专属机制回调，`AddPrefabPostInit` 直接改组件字段。dapperness 不是组件而是 equippable 字段，直接赋值即可。
- 生效与撤销：postinit 在实体构造（含读档重建）时执行；dapperness 每次理智 Recalc 现读现算，装备态立即生效；耐久当前值仍按存档 `OnLoad` 恢复。停用模组后新实例恢复原上限，存档中的 `uses` 仍可能高于原上限。
- 原版依据：伤害在 weapon、耐久在 finiteuses、理智在 equippable.dapperness，三条独立接线（见[关联机制导航](#关联机制导航)）。

```lua
-- modmain.lua：暗夜剑伤害 80、耐久 150，基础 dapperness 设为 0（湿装备仍叠加湿度修正）
AddPrefabPostInit("nightsword", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    inst.components.weapon:SetDamage(80)
    inst.components.finiteuses:SetMaxUses(150)
    inst.components.finiteuses:SetUses(150)
    inst.components.equippable.dapperness = 0 -- 只清基础值；装备潮湿时 GetDapperness 仍加 WET_ITEM_DAPPERNESS
    -- 影子等级若要调整：inst.components.shadowlevel:SetDefaultLevel(2)
end)
```

- 调整与验证：伤害单位为生命值/击、耐久为点/次、dapperness 为理智/秒（负值扣减）。把 `dapperness` 设为 0 只清基础值；未忽略湿度时，潮湿装备的 [GetDapperness](../../../raw/current/scripts/components/equippable.lua#L196-L212) 仍叠加 `WET_ITEM_DAPPERNESS`，无法完全免除湿装惩罚。三项都在构造时读 `TUNING` 一次性赋入组件字段：`TUNING.NIGHTSWORD_DAMAGE`／`NIGHTSWORD_USES`／`CRAZINESS_MED` 运行时改动只影响新实例，已有实例需 postinit 改字段或等读档重建；sanity `Recalc` 每次读的是 equippable 字段，不会重读这里的三个初始化常量。未运行验证。

## 皮肤（装备跟随 FX）

六款皮肤均列于 `nightsword` 的皮肤表。装备时以 `swap_nightmaresword` 显示皮肤持握外观；主模拟监听武器上的 [equipped](../../../raw/current/scripts/components/equippable.lua#L99-L102)，从 `data.owner` 取装备者，生成或复用对应的 FX，跟随装备者的 `swap_object`，偏移 `(0, -100, 0)`，卸下或武器移除时清理。`nightsword_clear_fn` 另负责恢复外观和移除监听，未直接移除已生成的实例。六个 FX 的本地发射器共用动画门禁。回调在装备者当前播放 `atk`、已播放时间超过 0.13 秒且 `burst_state` 为 0 时触发一次爆发，状态随后记为 2；回调观察到非 `atk` 动画后才复位。发射器的端与骑乘条件见下文。[皮肤表](../../../raw/current/scripts/prefabskins.lua#L1386-L1394) [持握](../../../raw/current/scripts/prefabs/nightsword.lua#L7-L17) [跟随与清理](../../../raw/current/scripts/prefabskin.lua#L3272-L3313)

| 皮肤（官方简中名） | fx_prefab | 注册与名称证据 |
|---|---|---|
| 咩咩之刃 `nightsword_cotl` | `nightsword_cotl_fx` | [[reference/prefabs/nightsword_cotl_fx]]；[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8997-L9008)、[名](../../../raw/current/scripts/languages/chinese_s.po#L404995-L404997) [发射](../../../raw/current/scripts/prefabs/nightsword_cotl_fx.lua#L168-L185) |
| 扭曲匕首 `nightsword_curve` | `nightsword_curve_fx` | [[reference/prefabs/nightsword_curve_fx]]；[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9010-L9021)、[名](../../../raw/current/scripts/languages/chinese_s.po#L405000-L405002) [发射](../../../raw/current/scripts/prefabs/nightsword_curve_fx.lua#L243-L261) |
| 暗鳞军刀 `nightsword_dessert` | `nightsword_dessert_fx` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9023-L9034)、[名](../../../raw/current/scripts/languages/chinese_s.po#L405005-L405007) [联网与专服分界](../../../raw/current/scripts/prefabs/nightsword_dessert_fx.lua#L132-L147) [发射](../../../raw/current/scripts/prefabs/nightsword_dessert_fx.lua#L184-L249) |
| 魔光剑 `nightsword_lightsbane` | `nightsword_lightsbane_fx` | [[reference/prefabs/nightsword_lightsbane_fx]]；[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9036-L9047)、[名](../../../raw/current/scripts/languages/chinese_s.po#L405010-L405012) [发射](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L174-L191) |
| 腐败刀锋 `nightsword_sharp` | `nightsword_sharp_fx` | [[reference/prefabs/nightsword_sharp_fx]]；[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9049-L9060)、[名](../../../raw/current/scripts/languages/chinese_s.po#L405015-L405017) [发射](../../../raw/current/scripts/prefabs/nightsword_sharp_fx.lua#L233-L251) |
| 诅咒之剑 `nightsword_wizard` | `nightsword_wizard_fx` | [[reference/prefabs/nightsword_wizard_fx]]；[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9062-L9073)、[名](../../../raw/current/scripts/languages/chinese_s.po#L405020-L405022) [发射](../../../raw/current/scripts/prefabs/nightsword_wizard_fx.lua#L172-L189) |

暗鳞军刀的爆发取决于父实体动画。朝向 0、1、2、3 的鱼粒基础角依次为 270°、0°、90°、180°，再叠随机偏差与相机修正。朝向 2 另做垂直翻转，1 和 3 调整发射位置。四种朝向每次都发 10 粒烟和 1 条鱼，其他朝向只打印错误，本次不发粒子。[方向与数量](../../../raw/current/scripts/prefabs/nightsword_dessert_fx.lua#L206-L245)

## 常见陷阱与限制

- **误区：理智惩罚随时随地生效**：dapperness 只被 sanity `Recalc` 在装备槽内读取（遍历 `inventory.equipslots`），放背包／容器／地面无任何理智效果。[消费](../../../raw/current/scripts/components/sanity.lua#L513-L523)
- **边界：理智惩罚按角色覆盖**：Maxwell 对 `shadow_item` 负 dapperness ×0（`WAXWELL_SHADOW_ITEM_RESISTANCE`＝0，[tuning.lua#L2863](../../../raw/current/scripts/tuning.lua#L2863)）即完全免疫；Wanda 老年 ×0／中年 ×0.33／青年 ×1；Walter 只认魔法系 dapperness，本剑受影响；其余角色走默认路径。[Maxwell 端](../../../raw/current/scripts/prefabs/waxwell.lua#L179-L183)
- **边界：耐久耗尽即整个实体 Remove**：`SetOnFinished(inst.Remove)`，无残骸掉落；`OnSave` 只在当前数≠上限时存 `uses`。[回调](../../../raw/current/scripts/prefabs/nightsword.lua#L69)、[存档](../../../raw/current/scripts/components/finiteuses.lua#L48-L52)
- **边界：影子等级无普适加成**：`shadowlevel` 在快照内只被 Maxwell 影像随从增伤、装备播报与 `shadowmagic` 角色检视描述附加播报消费（[stringutil.lua#L343](../../../raw/current/scripts/stringutil.lua#L343)），普通角色装备无效果，不要当通用暗影伤害加成。[消费](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L154-L159)
- **边界：不触发暗影碎布（voidcloth）套装 buff**：套装条件要求 HANDS 槽武器带 `shadow_item` 标签**且**有 `planardamage` 组件，nightsword 无 planardamage，不满足。[条件](../../../raw/current/scripts/prefabs/hats.lua#L4006-L4011)
- **发射器构造与骑乘门禁。** 六个 FX 在专用服务器均提前返回，粒子由有发射器的端本地生成。回调要求存在父实体；父实体有 `components.rider` 且 `GetMount()` 返回坐骑时，跳过整段动画判断与发射。原版玩家只在主模拟挂载该组件，纯客户端的玩家实体仍按动画门禁判断。[专服分界（咩咩之刃）](../../../raw/current/scripts/prefabs/nightsword_cotl_fx.lua#L123-L130) [回调示例](../../../raw/current/scripts/prefabs/nightsword_cotl_fx.lua#L168-L185) [玩家端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [rider 挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2804-L2805)
- **边界：`weapon`／`shadowlevel` 标签是公共端手打的 pristine 镜像**（客户端优化用）；同文件无 `GetServerGameMode` 调用，quagmire 下组件照常挂载。[注释](../../../raw/current/scripts/prefabs/nightsword.lua#L46-L50)

## 验证记录

- 局部源码复核（2026-11-30）。原整页基线为 Steam build `26474873`，本次以 `26797476` 核对五款皮肤的登记、简中名称、装备跟随与本地发射器的动画、端及骑乘门禁。

- 源码审阅：2026-11-07（第三轮检视修订：复核 dapperness 湿装叠加，示例改为基础值归零）。早前 2026-11-06，Steam buildid 26335394（raw/current/BUILD.txt）。核验 prefabs/nightsword.lua 全文（fn 组装、onequip／onunequip 皮肤事件、五组件接线、floater／MakeHauntableLaunch 参数）；weapon／finiteuses／equippable／inspectable／inventoryitem／shadowlevel 关键方法；sanity Recalc 的装备 dapperness 消费与四角色覆盖（Walter／Waxwell／Wanda／WX-78 电路，含各自接线行）；shadowlevel 消费（SGshadowwaxwell protector 增伤、waxwell 装备播报、stringutil shadowmagic 检视附加）；`sharp`（GetImpactSound）／`shadow`（SGwilson 攻击音＋客户端）／`shadow_item`（Wanda 乘数与 FX、gestalt_guard 仇恨、voidcloth 套装条件）消费端；tuning 五键与 `wilson_attack`／`day_time` 基值；配方行、`TECH.MAGIC_THREE` 与暗影操控器（researchlab3）科技树；影子棋子掉落分支与三注册；Level4Boon 与 worldgen 放置链；`chest_insanity` scenario loot；5 皮肤注册、官方中文名与 prefabskin 事件接线（`nightsword_cotl_fx` 全文已核验，其余 4 个 FX 文件未逐行审阅，另有 5 个已建 FX 页互链）；recipes_filter 两分类。名称键以 chinese_s.po `msgctxt` 定向核验。同日独立复审修正三处：demo 补 `GLOBAL.TheWorld` 前缀、dapperness 运行时改 `TUNING` 只影响新实例、Wanda 影子武器伤害为乘数而非改写。
- 游戏运行：未运行。未覆盖：实机伤害与理智消耗速率、皮肤实装外观与粒子观感、影子棋子掉落实机概率与等级获取路径、boon 实际落点与频率；68／−0.333／20＋4×2 均为源码推导，非运行测量。
- 结构检查：validate_page.py 0 error（128 行／21743 字节，standard 档）与 validate_source_links.py --strict（88 条源码引用、29 个源文件，0 error 0 warning）实际执行通过；一个 lua 围栏语法完整。

返回 [[index/reference/prefabs/weapons-combat-index|武器与战斗]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-07）。

- 2026-12-20 按 Steam buildid 27519578 核对。暗夜剑六款均在主模拟通过武器 equipped 取得持有者。暗鳞军刀非专服按父级动画、骑乘与方向决定发射，方向 0–3 各发 10 烟和 1 鱼。清皮撤监听与卸装删实例分开。仅静态核对，未实机测试。
