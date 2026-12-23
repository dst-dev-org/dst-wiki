---
title: 暴食的烧焦食物与潮湿黏糊
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 对照「烧焦的食物」与「潮湿黏糊」的盘、碗四个注册，核对显示、换装和配方本失败提示。
aliases: [quagmire_food_plate_burnt, quagmire_food_plate_goop, quagmire_food_bowl_burnt, quagmire_food_bowl_goop, 烧焦的食物, 潮湿黏糊, 暴食烧焦菜, 暴食烹饪失败]
tags: [prefab, actions, network-sync, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources:
  - prefablist.lua
  - gamelogic.lua
  - prefabs/quagmire_food_burnt.lua
  - prefabs/quagmire_foods.lua
  - prefabs/quagmire_grill.lua
  - prefabs/quagmire_burnt_ingredients.lua
  - entityscript.lua
  - containers.lua
  - componentactions.lua
  - actions.lua
  - quagmire_recipebook.lua
  - widgets/controls.lua
  - widgets/quagmire_notificationwidget.lua
  - widgets/itemtile.lua
  - constants.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的烧焦食物与潮湿黏糊

## 快速判断

- **职责与适用。** `quagmire_food_*_burnt` 显示为「烧焦的食物」，`quagmire_food_*_goop` 显示为「潮湿黏糊」，各有盘与碗两种注册。`quagmire_burnt_ingredients` 是另一项烧焦食材注册，归 [[reference/prefabs/quagmire-tableware-and-cooking-buff|暴食餐具与烧焦食材]]。[显示覆写](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L56-L61) [四种注册](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L76-L82) [烧焦食材工厂](../../../raw/current/scripts/prefabs/quagmire_burnt_ingredients.lua#L1-L5)
- **优先使用。** 用完整注册名确定盘／碗与烧焦／黏糊。暴食的两种潮湿黏糊有各自的带餐具注册，共用普通烹饪锅 [[reference/prefabs/crockpot-wet-goop|`wetgoop`]] 的名称键。普通与银质背景由 `replate` 同步，换装条件和副作用见 [[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|粗细餐具与换装规则]]。[名称覆写](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L59-L61) [换装显示](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L29-L33)
- **重要副作用。** 四个变体都带 `show_spoiled` 和 `overcooked`。物品格读取前者选择腐坏背景，锅、法国砂锅与烤架的共用物品测试检查后者。配方失败通知另读事件字段。[标签](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L50-L54) [物品格](../../../raw/current/scripts/widgets/itemtile.lua#L101-L106) [物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [共用配置](../../../raw/current/scripts/containers.lua#L2395-L2419) [通知](../../../raw/current/scripts/widgets/quagmire_notificationwidget.lua#L34-L60)
- **修改边界。** 工厂文件随 `PREFABFILES` 载入，完整出锅和祭坛结算仍须进入相应模式及世界并具备活动数据。模式与房间条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[加载表](../../../raw/current/scripts/prefablist.lua#L985-L986) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [活动回调](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L71)

## 注册与构造

| 注册名 | 基型、菜面与简中名 | 入口 |
|---|---|---|
| `quagmire_food_plate_burnt` | 盘 `plate`，烧焦 `burnt`，烧焦的食物 | [工厂实参](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L79) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350670-L350672) |
| `quagmire_food_plate_goop` | 盘 `plate`，黏糊 `goop`，潮湿黏糊 | [工厂实参](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L80) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354800-L354802) |
| `quagmire_food_bowl_burnt` | 碗 `bowl`，烧焦 `burnt`，烧焦的食物 | [工厂实参](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L81) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350670-L350672) |
| `quagmire_food_bowl_goop` | 碗 `bowl`，黏糊 `goop`，潮湿黏糊 | [工厂实参](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L82) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354800-L354802) |

- **公开构造。** `MakeFood(dish, food, assets, prefabs)` 根据两段参数拼注册名。库存物理、联网实体和 `quagmire_generic_<dish>` 的 `idle` 动画共用一套构造，`swap_food` 按 `burnt` 或 `goop` 覆写。`SetPristine` 后，非主模拟监听 `replatedirty` 并返回，主模拟把 `dish`、`food` 和刷新回调交给活动包 `master_postinit`。[资源](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L1-L13) [构造](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L29-L76)
- **动态名称。** 工厂以 `quagmire_food_burnt` 或 `wetgoop` 为名称覆写键。`GetBasicDisplayName` 先查 `displaynamefn`，再查 `nameoverride`。加盐时，本族用 `QUAGMIRE_SALTY_FOOD_FMT`（`Salty {food}`）包裹覆写名，编号菜用 `QUAGMIRE_SALTED_FOOD_FMT`（`Salted {food}`）包裹自身菜名。两套模板的简中译文均为「咸的{food}」。[名字与加盐](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L25-L27) [覆写键](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L59-L61) [实体名称优先级](../../../raw/current/scripts/entityscript.lua#L687-L692) [编号菜加盐](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L37-L39) [本族模板](../../../raw/current/scripts/languages/chinese_s.po#L351005-L351007) [编号菜模板](../../../raw/current/scripts/languages/chinese_s.po#L350995-L350997)

## 关联机制导航

| 入口 | 与烧焦食物及潮湿黏糊的关系 |
|---|---|
| 餐具背景和换装提示 | 普通背景是 `<dish>.tex`，`replate` 非空时显示 `<dish>_<材质>.tex`，再发 `imagechange`。此工厂的背景直接取构造参数 `dish`。`REPLATE` 提示可从四个名称的额外下划线截出 `quagmire_food_plate` 或 `quagmire_food_bowl` 查本地化餐具名。实际换装仍检查两组件的基型及材质，见 [[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|粗细餐具与换装规则]]。[背景更新](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L29-L33) [换装提示](../../../raw/current/scripts/actions.lua#L4814-L4824) [执行门禁](../../../raw/current/scripts/actions.lua#L5280-L5289) |
| 撒盐与献祭候选 | 四个变体预置 `quagmire_stewable`、`quagmire_replatable`、`quagmire_saltable` 标签；实际 `SALT` 执行要求目标组件，祭坛 `GIVE` 的相应收集器由动作组件接入。见 [[reference/prefabs/quagmire-salt-and-mushrooms#盐池与盐架|撒盐]]、[[reference/prefabs/quagmire-altar-and-buried-park#关联机制导航|祭坛接线]]。[预置标签](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L50-L54) [撒盐动作](../../../raw/current/scripts/actions.lua#L5349-L5382) [献祭候选](../../../raw/current/scripts/componentactions.lua#L1655-L1659) |
| 锅、法国砂锅与烤架入料测试 | 锅、法国砂锅和烤架的大小配置共用 `quagmire_pot.itemtestfn`。`overcooked` 排除四项走第二条路径。具备 `quagmire_stewable` 标签、通过鲜汁液排除条件，且有 `inventoryitem` 组件而未被持有时，仍可从第一条路径通过测试。实际投料过程见 [[reference/prefabs/quagmire-cooking-vessels#普通锅与法国砂锅的入料规则|入料规则]]。[标签](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L50-L54) [物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [六项配置的共用关系](../../../raw/current/scripts/containers.lua#L2395-L2419) |
| 依赖与触发 | 编号菜工厂的依赖表仅列盘、碗两种潮湿黏糊和两种撒盐 FX。大小烤架的场上工厂声明的烧焦食物是盘装 `quagmire_food_plate_burnt`。此处四个变体按盘／碗各自声明撒盐 FX。依赖表可定位装载对象，触发条件待活动模块确认。[[reference/prefabs/quagmire-prepared-foods|编号成品菜]] [[reference/prefabs/quagmire-cooking-stations|烤架与烤箱]] [[reference/prefabs/quagmire_portal_player_fx#关联机制导航|撒盐 FX]] [成品依赖](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L1-L7) [烤架依赖](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L188-L197) [大小烤架](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L267-L269) [撒盐依赖](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L15-L23) |

## 配方失败的记录与通知

- 配方本发现流程用 `data.product` 的 `burnt` 或 `goop` 尾缀跳过历史写入，仍向世界发 `quagmire_notifyrecipeupdated`。发现事件与玩家记录见 [[reference/prefabs/quagmire-prepared-foods#配方本记录的成品数据|配方本记录的成品数据]]。[产品过滤](../../../raw/current/scripts/quagmire_recipebook.lua#L117-L124) [通知事件](../../../raw/current/scripts/quagmire_recipebook.lua#L176-L181)
- 暴食 HUD 构造通知组件。`OnRecipeMade` 收到有 `dish` 的结果后，图片可用判值默认为真，只有启用 `QUAGMIRE_USE_KLUMP` 才检查资源。本版开关为 `false`，解码后的 `ingredients` 非空时显示成品图，空表时显示失败图。失败文案取决于事件字段 `overcooked`。图标按 `station` 选前缀，锅用 `goop_`，其余用 `burnt_`，再接 `dish`。实际出锅 Prefab 需另查活动结算。[暴食 HUD 非分屏入口](../../../raw/current/scripts/widgets/controls.lua#L204-L209) [通知监听与渲染](../../../raw/current/scripts/widgets/quagmire_notificationwidget.lua#L28-L59) [本版开关](../../../raw/current/scripts/constants.lua#L2664) [失败译文](../../../raw/current/scripts/languages/chinese_s.po#L435480-L435482) [烧焦译文](../../../raw/current/scripts/languages/chinese_s.po#L435495-L435497)

## 待核验问题

- 快照缺少 `quagmire_event_server`。四个失败产物实际生成或替换的位置、烹饪条件与盘型选择、组件接入、鲜度与可食用性、祭坛接受或奖励仍待核。公开的依赖表、标签和通知消费只覆盖各自阶段。[主模拟回调](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L71) [活动加载器](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 快照也缺 `components/quagmire_replatable.lua` 和 `components/quagmire_saltable.lua`。换装与撒盐动作已有公开调用，组件内部如何写入餐具或盐渍状态仍待核。[换装调用](../../../raw/current/scripts/actions.lua#L5316-L5318) [撒盐调用](../../../raw/current/scripts/actions.lua#L5371-L5378)

## 验证记录

- 2026-11-28，Steam buildid 26797476。核对四个注册的工厂参数、覆写键与简中译名、标签与背景刷新、动作入口、依赖声明和失败通知。活动结算与组件内部仍待核。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
