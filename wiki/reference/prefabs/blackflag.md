---
title: "黑旗（blackflag）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "锤拆月亮码头海盗旗可得的海盗布料。可堆叠、交易与作燃料，可制作月亮码头海盗旗和波莉·罗杰的帽子。"
aliases: ["blackflag", "黑旗"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/blackflag.lua", "prefabs/pirate_flag_pole.lua", "components/piratespawner.lua", "components/lootdropper.lua", "prefabs/blueprint.lua", "components/builder.lua", "components/tradable.lua", "prefabs/catcoon.lua", "brains/catcoonbrain.lua", "brains/kitcoonbrain.lua", "map/monkeyisland_worldgen.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "constants.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 黑旗（blackflag）

## 快速判断

- 职责与适用。海盗主题布料，锤拆已生成的[[reference/prefabs/pirate_flag_pole|月亮码头海盗旗]]可得。用于两条专属蓝图配方（月亮码头海盗旗、波莉·罗杰的帽子）。[锤拆](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L14-L20)、[按配方返料](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[帽子配方](../../../raw/current/scripts/recipes.lua#L558)、[旗杆配方](../../../raw/current/scripts/recipes.lua#L639)
- 优先使用。找黑旗实物与两条配方蓝图时查[来源](#来源)。制作同类小材料物品可参照本页工厂。[工厂](../../../raw/current/scripts/prefabs/blackflag.lua#L6-L48)
- 重要副作用：仅物品侧行为——堆叠 40、作火燃料（SMALL_FUEL=15 秒）、燃烧 7.5 秒、漂浮外观、作祟只会被击飞，不会点火；无世界态形态、无装备/食用。[组件区](../../../raw/current/scripts/prefabs/blackflag.lua#L29-L43)
- 修改边界。本页覆盖 `blackflag` 实物的获取及消费。旗杆机制见[[reference/prefabs/pirate_flag_pole|月亮码头海盗旗]]，作祟通用语义见 [[reference/prefabs/turfs]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `blackflag` | `fn()`：实体（Transform／AnimState／Network）＋`MakeInventoryPhysics` → bank/build `blackflag` 播 `idle` → 打 `cattoy` 标签 → `MakeInventoryFloatable("med", 0.05, 0.68)` → SetPristine（非主模拟返回）→ 主模拟：inventoryitem → stackable（maxsize 40）→ inspectable → tradable → fuel（SMALL_FUEL）→ MakeSmallBurnable（SMALL_BURNTIME）→ MakeSmallPropagator → MakeHauntableLaunchAndIgnite | 纯物品形态，无 placer、无 SG／Brain、无皮肤条目；`cattoy` 标签供猫互动：递给大浣猫按收礼消耗（[收礼](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L301)），放在可通行地面是猫的玩耍候选（[玩耍](../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L60)）。[工厂](../../../raw/current/scripts/prefabs/blackflag.lua#L6-L48)、[标签](../../../raw/current/scripts/prefabs/blackflag.lua#L19)、[漂浮](../../../raw/current/scripts/prefabs/blackflag.lua#L21)、[组件区](../../../raw/current/scripts/prefabs/blackflag.lua#L29-L43) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.BLACKFLAG`＝"黑旗"。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L342230-L342232)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：inventoryitem／stackable／inspectable` | 常规拾取、堆叠 40（`STACK_SIZE_SMALLITEM`）与查看 | 主模拟 | [stackable 设置](../../../raw/current/scripts/prefabs/blackflag.lua#L31-L32)、[常量](../../../raw/current/scripts/tuning.lua#L83) |
| `组件：tradable` | 可交易物品；`goldvalue` 未覆写（组件默认 0，未设猪王换金数值） | 主模拟 | [默认值](../../../raw/current/scripts/components/tradable.lua#L3)、[挂载](../../../raw/current/scripts/prefabs/blackflag.lua#L35) |
| `组件：fuel／burnable／propagator` | 燃料值 `SMALL_FUEL`＝`seg_time×0.5`＝15 秒；燃尽 `SMALL_BURNTIME`＝7.5 秒；可被火蔓延点燃 | 主模拟；`seg_time=30` | [fuel](../../../raw/current/scripts/prefabs/blackflag.lua#L37-L38)、[burnable/propagator](../../../raw/current/scripts/prefabs/blackflag.lua#L40-L41)、[调参](../../../raw/current/scripts/tuning.lua#L1684)、[调参](../../../raw/current/scripts/tuning.lua#L1691-L1692) |
| `API／数据：MakeHauntableLaunchAndIgnite` | 作祟回调：以 `LAUNCH_SPEED_SMALL` 击飞，若物品已落地则重置落地状态，返回 true | 主模拟；不点火 | [调用](../../../raw/current/scripts/prefabs/blackflag.lua#L43)、[实现](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| `关联 Prefab：pirate_flag_pole`（月亮码头海盗旗） | 旗面用自身的动画符号。锤拆时按配方返 1 黑旗和 1 木头。 | 普通 3 点工作，烧焦剩 1 点，烧焦锤拆也返黑旗。 | [[reference/prefabs/pirate_flag_pole|月亮码头海盗旗]]；[旗面](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L59-L65)、[工作量](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L130-L135)、[锤拆](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L14-L20)、[烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) |
| `关联 Prefab：polly_rogershat`（波莉·罗杰的帽子） | 配方材料之一：船长的三角帽 1＋黄色羽毛 1＋黑旗 1，`TECH.LOST` | 隐士 Crab 无售、非活动配方（无 `require_special_event`） | [[reference/prefabs/polly_rogers#放出收回与替补|波莉·罗杰与帽子]]、[配方](../../../raw/current/scripts/recipes.lua#L558)、[帽子名](../../../raw/current/scripts/languages/chinese_s.po#L349905-L349907)、[羽毛名](../../../raw/current/scripts/languages/chinese_s.po#L345420-L345422) |
| `关联 Prefab：pirate_flag_pole 配方` | 材料：黑旗 1＋log 2，`TECH.LOST`，带 placer 的建造配方 | 同上 | [配方](../../../raw/current/scripts/recipes.lua#L639) |

## 来源

- **配方**：本页对象没有自己的配方——两条命中配方都以黑旗为**材料**（见上表）。[检索](../../../raw/current/scripts/recipes.lua#L558)
- **蓝图教授链**：两条配方的科技均为 `TECH.LOST`（SCIENCE／MAGIC／ANCIENT 各 10 级，任何常规制作站都提供不了，也不进通用蓝图池——通用蓝图在挑选时排除等级 ≥10 的配方）。专属蓝图 prefab 由工厂按配方动态登记（`CanBlueprintSpecificRecipe` 对 TECH.LOST 为真），实际生成点是海盗宝藏：`piratespawner` 生成 `pirate_stash` 时各以 50% 概率塞入 `pirate_flag_pole_blueprint`／`polly_rogershat_blueprint`。[TECH.LOST 常量](../../../raw/current/scripts/constants.lua#L1324)、[KnowsRecipe 分级判断](../../../raw/current/scripts/components/builder.lua#L841-L907)、[通用蓝图排除](../../../raw/current/scripts/prefabs/blueprint.lua#L44-L51)、[专属蓝图登记](../../../raw/current/scripts/prefabs/blueprint.lua#L241-L244)、[宝藏掉落](../../../raw/current/scripts/components/piratespawner.lua#L606-L612)
- **黑旗实物。** 拆已生成的旗杆可直接取得，无需先学造旗配方。可在含旗杆的月亮码头布局寻找，也可在延伸码头的随机附加物或生成的海盗船看到旗杆。延伸码头的 3% 只适用于成功铺设并执行附加物抽取的码头格。海盗船和旗杆在判定是否切到宝藏投递之前一起生成，普通袭击与宝藏投递两路都有旗杆。详见[[reference/prefabs/pirate_flag_pole#世界生成与学习建造|旗杆的世界生成]]。[码头格抽取](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L95-L133)、[概率表](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L362-L365)、[海盗船生成](../../../raw/current/scripts/components/piratespawner.lua#L283-L299)、[投递分流](../../../raw/current/scripts/components/piratespawner.lua#L396-L424)

## 典型接入

### 用 AddPrefabPostInit 调整黑旗的燃料与堆叠

- 前提与选择：`modmain.lua`，只想改已有注册名的组件参数而不重建实体时选 postinit；AddPrefabPostInit 在 prefab 构造后对每份实体回调。
- 生效与撤销：随实体构造常驻；组件仅在主模拟挂载，用非空判断区分端，客户端副本自动跳过。
- 原版依据：fuel 的 `fuelvalue` 与 stackable 的 `maxsize` 即上文组件区的消费点。

```lua
-- modmain.lua：把黑旗改成更耐烧的中型燃料
AddPrefabPostInit("blackflag", function(inst)
    if inst.components.fuel ~= nil then
        inst.components.fuel.fuelvalue = TUNING.MED_FUEL
    end
end)
```

- 调整与验证：`MED_FUEL`＝45 秒（[调参](../../../raw/current/scripts/tuning.lua#L1685)）；同文件工厂若整段复刻，注意补 `cattoy`／漂浮外观才会与原版行为一致；运行验证未做（本页 validation=source-reviewed）。

## 常见陷阱与限制

- **配方可成为世界结构的掉落表。** 旗杆锤拆调用 `DropLoot()`，默认按本体配方生成返料。黑旗的需求量为 1，普通的 50% 与烧焦的 25% 向上取整后均掉 1 件。实际黑旗生成发生在掉落组件中。[锤拆](../../../raw/current/scripts/prefabs/pirate_flag_pole.lua#L14-L20)、[配方](../../../raw/current/scripts/recipes.lua#L639)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[按项取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[默认返料](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[生成与抛出](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- **作祟不会点火**：回调直接调用 `Launch`，不会调用点火逻辑。[实现](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **边界**：`cattoy` 标签有两类猫类消费——递给大浣猫（catcoon）会被收下（trader 收礼并消耗，与狸猫无关）；放在可通行地面则是猫的玩耍候选：大浣猫 25 距离、狸猫 4 距离内 `IsOnPassablePoint` 的可见候选过标签与状态门禁后走 `CATPLAYGROUND`，玩耍时暂移 `cattoy` 标签、30 秒后恢复；不改变物品其余判定。[收礼](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L301)、[大浣猫玩耍](../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L60)、[狸猫玩耍](../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L230)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndIgnite 只抛飞、不点燃，抛飞回调的返回值由假改为真。仅静态核对，未实机测试。
- 源码审阅。Steam build 26474873。2026-11-11 核黑旗工厂、配方、蓝图与物品组件，2026-11-21 核旗杆来源、锤拆的普通及烧焦返料、简中名。
- simple 选档理由：单注册、纯物品侧、组件均为标准装配，无多状态与协作链。
- 游戏运行：未运行。
- 结构检查：未执行（交付时由主代理按需运行）。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]、[[reference/prefabs/basic-gathered-materials|常用采集材料]]。
