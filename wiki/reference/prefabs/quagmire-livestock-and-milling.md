---
title: 暴食的老皮弗娄牛、屠宰工具、羊奶与碾磨
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 查老皮弗娄牛和屠宰工具的候选及执行门槛、玛姆茜的羊奶交易，以及碾磨石的面粉、盐和调料配方。
aliases: [quagmire_beefalo, quagmire_slaughtertool, quagmire_goatmilk, quagmire_flour, quagmire_mealingstone, 老皮弗娄牛, 屠宰工具, 羊奶, 面粉, 碾磨石, 暴食屠宰, 暴食磨面粉]
tags: [prefab, creature, item, building, recipe]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/builder.lua
  - components/playercontroller.lua
  - components/quagmire_recipebook.lua
  - componentutil.lua
  - constants.lua
  - containers.lua
  - entityscript.lua
  - languages/chinese_s.po
  - map/layouts.lua
  - map/static_layouts/events/quagmire_kitchen.lua
  - prefablist.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_beefalo.lua
  - prefabs/quagmire_flour.lua
  - prefabs/quagmire_goatmilk.lua
  - prefabs/quagmire_goatkid.lua
  - prefabs/quagmire_goatmum.lua
  - prefabs/quagmire_mealingstone.lua
  - prefabs/quagmire_slaughtertool.lua
  - prefabs/world.lua
  - recipe.lua
  - standardcomponents.lua
  - stategraphs/SGwilson.lua
  - widgets/crafttabs.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的老皮弗娄牛、屠宰工具、羊奶与碾磨

## 快速判断

- **屠宰。** 比利栏的屠宰工具配方收 1 枚红色马克硬币。老皮弗娄牛有 `canbeslaughtered` 标签。执行会查目标是否有效、带该标签并有存活的 `health` 组件。距离门要求水平距离严格小于 2 单位，Limbo 目标可绕过这一门。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L222-L223) [老牛标签](../../../raw/current/scripts/prefabs/quagmire_beefalo.lua#L35-L46) [执行](../../../raw/current/scripts/actions.lua#L4799-L4812) [水平距离](../../../raw/current/scripts/entityscript.lua#L1433-L1441) [币名](../../../raw/current/scripts/languages/chinese_s.po#L350255-L350257)
- **羊奶和面粉。** 玛姆茜栏的配方以 1 枚红色马克硬币给 3 份羊奶。碾磨石配方以 2 份小麦给 1 份面粉。同一组磨盐、磨调料配方见[羊奶交易与碾磨](#羊奶交易与碾磨)。[羊奶配方](../../../raw/current/scripts/prefabs/quagmire.lua#L205-L207) [碾磨配方](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L188) [默认产量](../../../raw/current/scripts/recipe.lua#L131-L136)
- **适用世界。** 注册文件列在 `PREFABFILES`。工厂调用 `SetPristine` 后，非主模拟返回，主模拟再经 `event_server_data` 请求活动模块。老牛和碾磨石在布局中配置，交易配方在世界初始化时登记。游戏模式和进局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[老牛加载项](../../../raw/current/scripts/prefablist.lua#L970-L972) [面粉加载项](../../../raw/current/scripts/prefablist.lua#L982-L988) [碾磨石加载项](../../../raw/current/scripts/prefablist.lua#L993-L996) [屠宰工具加载项](../../../raw/current/scripts/prefablist.lua#L1015-L1016) [活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87) [世界工厂](../../../raw/current/scripts/prefabs/quagmire.lua#L250-L264)

## 注册与构造

公开构造均建立网络实体，配方数值可从暴食世界公共初始化核对。简中名称取同版 `STRINGS.NAMES` 译文。 [名称消费](../../../raw/current/scripts/entityscript.lua#L840-L844) [公共初始化调用](../../../raw/current/scripts/prefabs/world.lua#L551-L569)

| 注册名／简中名 | 工厂、差异与证据 |
|---|---|
| `quagmire_beefalo` 老皮弗娄牛 | `beefalo` 工厂给角色物理、剃毛版牛 build 叠加暴食专用 build，播 `idle_loop`、隐藏 `HEAT`，设 `beefalo`、`animal`、`largecreature`、`canbeslaughtered`。主模拟调用本文件的 `master_postinit`。[依赖、构造与注册](../../../raw/current/scripts/prefabs/quagmire_beefalo.lua#L9-L51) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350225-L350227) |
| `quagmire_slaughtertool` 屠宰工具 | 物品态 `fn` 给库存物理与同名动画，公开装配 `GetSlaughterActionString`，动作文字按目标缓存并延后 0.1 秒刷新截止时间，主模拟调用本文件的 `master_postinit`。[构造与注册](../../../raw/current/scripts/prefabs/quagmire_slaughtertool.lua#L6-L42) [文字消费者](../../../raw/current/scripts/actions.lua#L4792-L4797) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351110-L351112) |
| `quagmire_goatmilk` 羊奶 | 食材物品 `fn` 用同名动画和库存物理，公开设 `catfood`、`quagmire_stewable`，列出烧焦食材和腐烂食物依赖，主模拟调用本文件的 `master_postinit`。[依赖、构造与注册](../../../raw/current/scripts/prefabs/quagmire_goatmilk.lua#L6-L39) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350695-L350697) |
| `quagmire_flour` 面粉 | 食材物品 `fn` 用同名动画和库存物理，公开设 `quagmire_stewable`，列出烧焦食材依赖，主模拟调用本文件的 `master_postinit`。[依赖、构造与注册](../../../raw/current/scripts/prefabs/quagmire_flour.lua#L6-L37) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350310-L350312) |
| `quagmire_mealingstone` 碾磨石 | 场上工位 `fn` 用障碍物理和地图图标，加 `structure`、`prototyper` 标签及藏起的雪层。公开设置 `quagmire_shoptab`，主模拟以 `WARES` 为参数调 `master_postinit`，面粉、盐及磨好的调料三项也加入 Prefab 依赖。[货品传递、构造和注册](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L6-L60) [雪层助手](../../../raw/current/scripts/standardcomponents.lua#L843-L848) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350750-L350752) |

## 屠宰候选与执行

老牛随暴食厨房布景放置，比利的交易栏提供屠宰工具。它与普通世界的 [[reference/prefabs/beefalo#注册与构造|皮弗娄牛]] 分属不同注册和工厂。老牛本文件只声明 `meat`、`poop` 依赖，实际掉落及数量待活动回调核验。[布局入口](../../../raw/current/scripts/map/layouts.lua#L992-L997) [老牛布局示例](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L736-L743) [比利交易栏](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L46) [工具配方](../../../raw/current/scripts/prefabs/quagmire.lua#L222-L223) [老牛依赖与注册](../../../raw/current/scripts/prefabs/quagmire_beefalo.lua#L9-L15)

| 阶段 | 实际条件和作用 |
|---|---|
| 候选 | `quagmire_slaughtertool` 收集器要求目标有 `canbeslaughtered`，并通过 `not IsEntityDead(target)`。该调用缺省 `require_health`，因此缺少健康 Replica 时也可能出现候选。[候选](../../../raw/current/scripts/componentactions.lua#L1649-L1653) [健康判定](../../../raw/current/scripts/componentutil.lua#L6-L13) |
| 执行 | 检查工具组件与工具、操作者的有效性。目标缺失报 `TOOFAR`，无效或无屠宰标签返回失败。水平距离须严格小于 2 单位。Limbo 只绕过距离条件，目标仍须有效、有 `canbeslaughtered` 标签并装有未死亡的 `health` 组件，才调用 `Slaughter(doer, target)`。动作层在调用后返回 `true`。实际扣耗、处死和掉落仍待组件实现核验。[执行](../../../raw/current/scripts/actions.lua#L4799-L4812) [水平距离](../../../raw/current/scripts/entityscript.lua#L1433-L1441) |
| 动作状态 | 主模拟玩家状态图按 `quagmire_fasthands` 在 `domediumaction` 与 `dolongaction` 间选，工具的短期随机文案供该动作显示使用。[状态路由](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1556-L1559) [文字读取](../../../raw/current/scripts/actions.lua#L4792-L4797) [工具文字回调](../../../raw/current/scripts/prefabs/quagmire_slaughtertool.lua#L6-L14) |

## 羊奶交易与碾磨

暴食世界 `common_postinit` 先清理既有配方，再登记活动配方。配方给定产物名时使用指定名，否则取配方名，数量缺省为 1。通用 `Builder:DoBuild` 的物品分支生成 `recipe.product`，再按 `numtogive` 和可堆叠性发放。具体暴食工位的主模拟挂载仍在活动数据内。[世界配方初始化](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L190) [世界公共回调入口](../../../raw/current/scripts/prefabs/world.lua#L551-L569) [产物字段](../../../raw/current/scripts/recipe.lua#L98-L99) [数量字段](../../../raw/current/scripts/recipe.lua#L131-L136) [生成入口](../../../raw/current/scripts/components/builder.lua#L723-L738) [配方发放](../../../raw/current/scripts/components/builder.lua#L745-L784)

| 栏位 | 配方与产物 |
|---|---|
| 玛姆茜 `QUAGMIRE_TRADER_MUM` | `quagmire_coin3` ×1 → 羊奶 ×3。玛姆茜的工厂给对应栏位且把羊奶列入自身货品依赖。[商品配方](../../../raw/current/scripts/prefabs/quagmire.lua#L205-L207) [栏位](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L46) [依赖](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L8-L15) [玛姆茜译名](../../../raw/current/scripts/languages/chinese_s.po#L350700-L350702) |
| 碾磨石 `QUAGMIRE_MEALINGSTONE` | 小麦 `quagmire_wheat` ×2 → 面粉 ×1。盐晶 `quagmire_saltrock` ×1 → 盐 ×3。另有 `quagmire_spotspice_sprig` ×3 → `quagmire_spotspice_ground` ×1。盐晶来源和磨好盐的去向见 [[reference/prefabs/quagmire-salt-and-mushrooms#盐池与盐架|盐池与盐架]]。[碾磨配方](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L188) [货品清单](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L11-L20) [小麦译名](../../../raw/current/scripts/languages/chinese_s.po#L351190-L351192) |

## 关联机制导航

| 对象 | 已核验的关系与范围 |
|---|---|
| 碾磨石与制作栏 | 起始布景直接包含碾磨石，工厂公开设置 `QUAGMIRE_RECIPETABS.QUAGMIRE_MEALINGSTONE`。该标签页是制作站。玩家的本地 `LOOKAT` 分支能发出 `quagmire_shoptab`，制作栏监听并切换当前已显示的相应栏位。主模拟进出站启用条件须另查活动数据。[布局实例](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L257-L264) [宿主接线](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L40-L55) [标签页定义](../../../raw/current/scripts/constants.lua#L1582-L1590) [控制器](../../../raw/current/scripts/components/playercontroller.lua#L4880-L4891) [制作栏](../../../raw/current/scripts/widgets/crafttabs.lua#L314-L325) |
| 通用暴食锅与配方本 | 羊奶和面粉带 `quagmire_stewable`，普通暴食锅物品测试读取此标签并继续检查。配方本的列表将两者映射到食材 ID。[暴食锅物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [配方本条目](../../../raw/current/scripts/components/quagmire_recipebook.lua#L19-L39) [配方本消费](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L171) |
| 屠宰组件与老牛 | 工具与老牛均在主模拟请求各自的活动模块。组件、SG／Brain 及复制接线的实际挂载仍待核。公开执行入口见[屠宰候选与执行](#屠宰候选与执行)，活动组件 Wiki 待建。[工具回调](../../../raw/current/scripts/prefabs/quagmire_slaughtertool.lua#L31-L37) [老牛回调](../../../raw/current/scripts/prefabs/quagmire_beefalo.lua#L38-L46) |

## 待核验问题

- 当前源码快照缺少相应 `quagmire_event_server/prefabs/` 模块。待核老牛健康值、行为和掉落清单、屠宰工具耗用、碾磨石工位的活动条件及羊奶和面粉的鲜度或食用组件。[活动数据入口](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 验证记录

- 源码审阅为 Steam buildid 26797476，核对 5 个注册和简中名称、布局、配方字段及消费者、屠宰的候选与执行、制作栏入口。活动数据和运行缺口见上节。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
