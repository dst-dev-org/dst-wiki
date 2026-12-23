---
title: "剃刀（razor）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "razor.lua 单注册的手持剃刀：只挂 shaver 组件当动作标记，对带 bearded 标签的对象（玩家胡须、皮弗娄牛、蜘蛛巢、海草）出 SHAVE 候选，剃取条件与产物都在目标侧的 beard／shaveable 组件里；自带 donotautopick、可入栏、无耐久。"
aliases: ["razor", "剃刀", "Razor", "剃须刀", "刮胡子", "剃毛", "razor_barber", "razor_scissors", "razor_straight"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/razor.lua", "components/shaver.lua", "components/floater.lua", "components/beard.lua", "components/shaveable.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "standardcomponents.lua", "simutil.lua", "tuning.lua", "recipes.lua", "recipes_filter.lua", "prefabs/wilson.lua", "prefabs/webber.lua", "prefabs/woodie.lua", "prefabs/beefalo.lua", "prefabs/spiderden.lua", "prefabs/waterplant.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 剃刀（razor）

## 快速判断

- 职责与适用：`razor.lua` 只注册 `razor` 一件物品，全部行为都在"给使用者一个 SHAVE 动作"这一层——工厂在服务端加一个空的 `shaver` 组件，真正的剃取条件、掉落数量与副作用在**目标**的 `beard` 或 `shaveable` 组件里。想借鉴"物品只做身份标记、目标决定结果"的动作接线时读这里。[工厂](../../../raw/current/scripts/prefabs/razor.lua#L7-L39)、[空组件](../../../raw/current/scripts/components/shaver.lua#L1-L7)
- 优先使用：组件侧接口与门禁读 [[reference/components/shaver#关键接口]]；目标侧数据读 [[reference/components/beard]]、[[reference/components/shaveable]]；给已有物品加剃须能力见 [典型接入](#让堆叠物也能剃须的接线边界)。
- 重要副作用：剃取会消耗目标的"生长段"并按其 `prize` 掉毛（威尔逊掉胡须、韦伯掉蜘蛛丝、皮弗娄牛掉牛毛、蜘蛛巢掉蜘蛛丝、海草掉藤壶）；剃自己时额外加少量理智。剃刀本身**不扣任何耐久、不消耗件数**。[beard 剃取](../../../raw/current/scripts/components/beard.lua#L107-L166)、[shaveable 剃取](../../../raw/current/scripts/components/shaveable.lua#L39-L66)
- 修改边界：本页不展开 `beard` 的生长周期与保暖、也不展开 `shaveable` 宿主（海草）的产量同步；骑乘／包裹分支只在门禁处点名。[目标侧](../../../raw/current/scripts/components/beard.lua#L1-L61)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `razor` | `fn`：实体基础＋`MakeInventoryPhysics` → bank `razor`／build `swap_razor`、`PlayAnimation("idle")` → `MakeInventoryFloatable("small", 0.08, {0.9, 0.7, 0.9}, true, -2, { sym_build = "swap_razor" })`（`swap_bank=true`、`float_index=-2`、`swap_data` 指定符号 build）→ 标签 `donotautopick` → `SetPristine` 端分界 → 主模拟：`inspectable`、`inventoryitem`、`shaver`、`MakeHauntableLaunch` | 唯一实例；无 `finiteuses`／`stackable`／`equippable`／`weapon`／`tool`，所以不可无限次"用坏"也不可装备。[完整工厂](../../../raw/current/scripts/prefabs/razor.lua#L7-L39)、[`MakeInventoryFloatable`](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584) |

名称核验（简中 `.po` 的 `msgctxt`）：`STRINGS.NAMES.RAZOR`＝剃刀（Razor）；配方描述 `RECIPE_DESC.RAZOR`＝剃掉你脏脏的山羊胡子。；检视语 `DESCRIBE.RAZOR`＝绑在棍子上的磨利的石头。为了个人卫生！；动作台词 `ACTIONS.SHAVE.GENERIC`＝刮、`ACTIONS.SHAVE.SELF`＝给自己刮胡子。[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L351284-L351287)、[RECIPE_DESC](../../../raw/current/scripts/languages/chinese_s.po#L361270-L361272)、[DESCRIBE](../../../raw/current/scripts/languages/chinese_s.po#L18629-L18632)、[SHAVE 台词](../../../raw/current/scripts/languages/chinese_s.po#L1809-L1817)

获取途径：`Recipe2("razor")`＝树枝 2＋燧石 2，`TECH.SCIENCE_ONE`；挂在 `TOOLS` 制作分类。[配方](../../../raw/current/scripts/recipes.lua#L404)、[分类](../../../raw/current/scripts/recipes_filter.lua#L917)

## 目标侧条件（谁会被剃）

`bearded` 标签是候选的唯一入口，而它有两个来源：

| 宿主 | 标签来源 | 候选层（USEITEM） | 执行层（ShouldTryToShave／CanShave）与结果 |
|---|---|---|---|
| 威尔逊 | `beard` 组件构造即加 `bearded`（`OnRemoveFromEntity` 时摘掉），`prize = "beardhair"` | 带 `bearded` 且使用者未骑乘 | `bits == 0` 先拒（`NOBITS`）；否则掉胡须，自剃时 `doer == inst` 加 `TUNING.SANITY_SMALL` |
| 韦伯 | 同上，`prize = "silk"` | 同上 | 同上，掉蜘蛛丝 |
| 伍迪 | 同上，但 `EnableGrowth(false)`＋`canshavetest = CanShaveTest` | 带 `bearded` 仍会出候选（候选只认标签） | `beard` 先判 `bits == 0`（`NOBITS`）；bits>0 才进 `CanShaveTest`：自剃 `false, "REFUSE"`，剃他人 `false`（无原因），所以永不通过 |
| 皮弗娄牛 | 同上，`prize = "beefalowool"`；`canshavetest = CanShaveTest` | 带 `bearded` 且使用者未骑乘 | 先拒死亡；必须已入睡；无牛铃主人或主人就是剃者才通过，否则 `SOMEONEELSESBEEFALO`／`AWAKEBEEFALO`；掉牛毛 |
| 蜘蛛巢 | `shaveable` 按 `prize_count > 0` 加 `bearded`，`SetPrize("silk", 1)` | 带 `bearded`、使用者未骑乘，且必须是 `spiderwhisperer` | `CanShave` 要求 `spiderwhisperer`、未死亡、未着火、未冰冻；掉丝 |
| 海草（`waterplant`） | `shaveable`，按藤壶产量维护 `prize_count` | 带 `bearded` 且使用者未骑乘 | `can_shave` 要求 `harvestable:CanBeHarvested()`；掉藤壶并重置生长 |

`beard` 的 `ShouldTryToShave`／`Shave` 都先判 `bits == 0`（`NOBITS`），通过后才跑 `canshavetest`；自剃的理智奖励写在 `beard` 组件里，是所有可自剃 beard 宿主共用的组件逻辑，不是剃刀或威尔逊专属。[判定](../../../raw/current/scripts/components/beard.lua#L95-L115)、[理智](../../../raw/current/scripts/components/beard.lua#L157-L159)

[beard 标签](../../../raw/current/scripts/components/beard.lua#L42-L67)、[shaveable 标签](../../../raw/current/scripts/components/shaveable.lua#L1-L24)、[威尔逊](../../../raw/current/scripts/prefabs/wilson.lua#L152-L158)、[韦伯](../../../raw/current/scripts/prefabs/webber.lua#L132-L136)、[伍迪](../../../raw/current/scripts/prefabs/woodie.lua#L603-L608)、[皮弗娄牛](../../../raw/current/scripts/prefabs/beefalo.lua#L1135-L1143)、[牛门禁](../../../raw/current/scripts/prefabs/beefalo.lua#L445-L460)、[蜘蛛巢](../../../raw/current/scripts/prefabs/spiderden.lua#L812-L815)、[蛛巢门禁](../../../raw/current/scripts/prefabs/spiderden.lua#L632-L635)、[海草](../../../raw/current/scripts/prefabs/waterplant.lua#L444-L447)、[海草门禁](../../../raw/current/scripts/prefabs/waterplant.lua#L165-L178)

候选层与执行层分开看（有候选≠能剃）：

1. **候选层**：`USEITEM` 组 `shaver` 对目标要求 `bearded` 且使用者未骑乘；目标是 `spiderden` 时再加 `spiderwhisperer`。另一条分支让同一个组件还能对 `unwrappable + canpeek`、且未 `smolder`／未 `fire` 的包裹出 `PEEKBUNDLE`（不在剃须用途内）。[候选](../../../raw/current/scripts/componentactions.lua#L1725-L1736)
2. **自用候选**：`INVENTORY` 组允许对自己剃，条件是使用者 `bearded`；若该物品正是手持活动物品且正在骑乘，则不显示（避免误认为给坐骑剃毛）。[自用](../../../raw/current/scripts/componentactions.lua#L2893-L2903)
3. **执行层**：`ACTIONS.SHAVE.fn` 要求 `act.invobject.components.shaver ~= nil`，取 `act.target or act.doer`，优先 `beard:Shave`、否则 `shaveable:Shave`；玩家服务端 SG 的 `shave` 状态会先调 `ShouldTryToShave`／`CanShave`，不通过就推 `actionfailed` 并清动作。[执行](../../../raw/current/scripts/actions.lua#L2834-L2845)、[SG 预检](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9135-L9184)、[客户端预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L481)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：shaver | 主模拟挂载；组件只保存 `inst`，动作由 `componentactions` 按组件名自动注册 | 唯一宿主 | [[reference/components/shaver#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/razor.lua#L32)、[组件](../../../raw/current/scripts/components/shaver.lua#L1-L7) |
| 组件：beard（目标侧） | 提供 `bearded` 标签、`ShouldTryToShave`／`Shave`、`prize` 与 `canshavetest` | 玩家与皮弗娄牛；生长与保暖不属本页 | [[reference/components/beard]]；[剃取](../../../raw/current/scripts/components/beard.lua#L95-L166) |
| 组件：shaveable（目标侧） | 按 `prize_count` 维护 `bearded`，`SetPrize(prefab, count)`＋可选 `can_shave_test`／`on_shaved` | 蜘蛛巢、海草 | [[reference/components/shaveable]]；[实现](../../../raw/current/scripts/components/shaveable.lua#L26-L66) |
| 动作：`ACTIONS.SHAVE` | `mount_valid = true`（骑乘时动作本身合法，候选层另有限制）；`strfn` 在"目标为空或等于自己且接着手柄"时给 `SELF` 台词 | 服务端结算；客户端映射 `dolongaction` | [定义](../../../raw/current/scripts/actions.lua#L403)、[台词分支](../../../raw/current/scripts/actions.lua#L2827-L2832) |
| 标签：`donotautopick` | 公共端标签，把剃刀排除在自动拾取候选外 | 与 `sewing`／`equippable` 等组件的排除并列 | [标签](../../../raw/current/scripts/prefabs/razor.lua#L21)、[排除表](../../../raw/current/scripts/simutil.lua#L406-L418) |
| 组件：inventoryitem | 可入栏；未调用 `SetSinks`，`sinks` 保持默认 `false` | 主模拟 | [[reference/components/inventoryitem#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/razor.lua#L30)、[默认值](../../../raw/current/scripts/components/inventoryitem.lua#L75) |
| helper：漂浮与作祟 | `MakeInventoryFloatable("small", 0.08, {0.9, 0.7, 0.9}, true, -2, { sym_build = "swap_razor" })`；`MakeHauntableLaunch` | 漂浮时 bank 切到 `floating_item`；`swap_razor` 只是 `swap_data.sym_build`，覆盖到 `swap_spear` 符号上 | [[reference/components/floater]]、[[reference/components/hauntable]]；[接线](../../../raw/current/scripts/prefabs/razor.lua#L20-L34)、[切 bank](../../../raw/current/scripts/components/floater.lua#L144-L164) |
| 皮肤 | `razor_barber`（理发剃刀）、`razor_scissors`（剪刀）、`razor_straight`（折叠式剃刀）都绑定 `razor`；`razor_init_fn` 经 `basic_init_fn` 设置 build、图标，并刷新已漂浮的动画；清除时恢复 `swap_razor` 和默认图标 | 漂浮时 `floater` 用皮肤 build 的 `swap_razor` 覆盖漂浮模型的 `swap_spear`；宿主仍通过 `shaver` 接入 `SHAVE` | [归属列表](../../../raw/current/scripts/prefabskins.lua#L1587-L1592)、[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10344-L10375)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L410170-L410182)、[初始化／清除](../../../raw/current/scripts/prefabskin.lua#L911-L912)、[公共处理](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[漂浮](../../../raw/current/scripts/components/floater.lua#L144-L164) |
| 资源：`anim/razor.zip`＋`anim/swap_razor.zip` | 实体用 bank `razor`＋build `swap_razor` 播 `idle`；漂浮时 bank 换 `floating_item`，`swap_razor` 作为符号 build 使用 | 声明即使用  | [assets](../../../raw/current/scripts/prefabs/razor.lua#L1-L5)、[使用](../../../raw/current/scripts/prefabs/razor.lua#L16-L18) |

## 典型接入

### 让堆叠物也能剃须的接线边界

- 前提与选择：给任何物品加剃须能力只需在主模拟补 `shaver` 组件——`componentactions` 按组件名注册动作，不需要另加标签或实现 `Shave()`。原版剃刀就是这么做的。[最小接线](../../../raw/current/scripts/prefabs/razor.lua#L29-L34)
- 生效与撤销：`AddPrefabPostInit` 晚于原工厂；新生成／新载入的物品按新配置，已存在实体的组件表在存档中按实体重建，因此也会生效。停用后新实体恢复原配置。
- 原版依据：`shaver` 组件全文只有构造（保存 `inst`）与一条"动作在 componentactions 注册"的注释，没有 `OnRemoveFromEntity` 或独立移除回调，也从不扣件数，所以"重复使用"是组件语义自带的，不需要额外配置。[组件](../../../raw/current/scripts/components/shaver.lua#L1-L7)

```lua
-- modmain.lua（模组环境）：让燧石也兼作剃刀
AddPrefabPostInit("flint", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.shaver == nil then
        inst:AddComponent("shaver")
    end
end)
```

- 调整与验证：产物、数量与成功条件仍由目标的 `beard.prize`／`shaveable:SetPrize` 决定，工具侧改不了；若目标只有 `bearded` 标签而没有这两类组件，`ACTIONS.SHAVE.fn` 会走空返回（动作失败）。工具侧也不会自动消耗堆叠——想要"每次剃毛消耗一件"必须自己在 `ACTIONS.SHAVE` 之外另接逻辑，原版剃刀没有这个先例。

## 常见陷阱与限制

- **误区：`shaver` 组件带 `Shave()` 方法或可配置产量**。组件全文只有构造，保存 `inst`，注释写明"动作注册在 componentactions.lua"；没有 `SetOnShaveFn` 之类的入口。[组件全文](../../../raw/current/scripts/components/shaver.lua#L1-L7)
- **边界：出现候选不等于能剃**。候选为 `bearded`＋未骑乘；目标若是 `spiderden` 还要操作者带 `spiderwhisperer`。服务端 SG 对 `beard` 调 `ShouldTryToShave`、对 `shaveable` 调 `CanShave`；`beard` 的 `ShouldTryToShave`／`Shave` 都先拒 `bits == 0`，`shaveable` 的 `CanShave` 没有 bits 概念。伍迪的胡子对任何人都不过（`bits>0` 才进 `CanShaveTest`：自剃 `false, "REFUSE"`、剃他人 `false` 无原因）、皮弗娄牛要求已入睡且无主或主人就是剃者、蜘蛛巢拒死亡／着火／冰冻、海草要求可收获，都是"有候选、点了失败"的实际例子。[预检](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9145-L9163)、[伍迪](../../../raw/current/scripts/prefabs/woodie.lua#L603-L608)、[牛](../../../raw/current/scripts/prefabs/beefalo.lua#L445-L460)、[蛛巢](../../../raw/current/scripts/prefabs/spiderden.lua#L632-L635)、[海草](../../../raw/current/scripts/prefabs/waterplant.lua#L165-L178)
- **边界：剃刀不消耗**。没有 `finiteuses`／`stackable`，所以既不会用坏也不会少一件；`simutil` 的自动拾取排除表里"有 `sewing`／`equippable` 等组件"那一条与剃刀无关，剃刀被排除是因为自带 `donotautopick`。[排除表](../../../raw/current/scripts/simutil.lua#L429-L432)
- **边界：与 `toggleableitem` 无关**。`toggleableitem` 是"开关式物品"的独立组件（对应 `TOGGLE_DEPLOY_MODE` 一类的交互），`razor.lua` 没有挂它，两页不要互相当作前置；皮肤 `razor_barber` 等只换 build。[皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10344-L10375)
- **未核验**：多人同时剃同一目标、剃取瞬间目标死亡／被移除的清理顺序未逐条核。

## 验证记录

- 「关联机制导航」的皮肤条目按 Steam build `26797476` 核对归属、简中名、物品与漂浮外观。整页核验基线为 Steam build `26474873`。

- 源码审阅：2026-11-16，steam-buildid 26474873。逐行读完 `prefabs/razor.lua`（39 行）与 `components/shaver.lua` 全文；核验 `componentactions` 的 `USEITEM`／`INVENTORY` 两组 `shaver` 候选、`ACTIONS.SHAVE` 的定义／`strfn`／`fn`、SGwilson 的 `shave` 状态与 SGwilson_client 映射、`beard` 与 `shaveable` 全文（标签来源、`prize`、`canshavetest`／`can_shave_test`）、六个实际宿主的接线（威尔逊／韦伯／伍迪／皮弗娄牛／蜘蛛巢／海草）与各宿主执行门禁、`simutil` 的 `donotautopick` 排除表、`standardcomponents` 的 `MakeInventoryFloatable` 与 `floater` 的 `floating_item` bank、三款皮肤与 `razor_init_fn`。
- 名称核验：`chinese_s.po` 的 `STRINGS.NAMES.RAZOR`＝剃刀，三款皮肤名用 `STRINGS.SKIN_NAMES.<皮肤键>`。
- 否定断言范围："不是装备／无耐久／不堆叠"依据是 `fn`（L7-L37）完整读取无 `equippable`／`finiteuses`／`stackable`；"没有 `toggleableitem`"依据是全 `scripts/` 检索 `toggleableitem` 仅命中 `actions.lua`／`componentactions.lua` 的消费端，`razor.lua` 无该组件。
- 游戏运行：未运行。未覆盖：剃毛动画与音效、骑乘状态下的候选隐藏、包裹 `PEEKBUNDLE` 分支、皮肤实装外观。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件：[[reference/components/shaver]]、[[reference/components/beard]]、[[reference/components/shaveable]]、[[reference/components/inventoryitem]]、[[reference/components/toggleableitem]]
- 相邻页：[[index/reference/prefabs/tools-field-index]]
- 索引：[[index/reference/prefabs/index]]

返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]。
