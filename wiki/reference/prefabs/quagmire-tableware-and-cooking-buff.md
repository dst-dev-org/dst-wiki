---
title: 暴食的银盘、银碗、烹饪特效与烧焦食材
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 暴食银盘与银碗的购买和换装条件，换装对菜品和库存的副作用，以及烹饪特效与烧焦食材的活动入口。
aliases: [quagmire_bowl_silver, quagmire_plate_silver, quagmire_cooking_buff, quagmire_burnt_ingredients, 银碗, 银盘, 暴食换盘子, 暴食粗细餐具, 暴食烹饪特效, 暴食烧焦食材]
tags: [prefab, item, fx, actions, recipe, network-sync]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - components/container.lua
  - components/inventory.lua
  - entityscript.lua
  - languages/chinese_s.po
  - prefablist.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_burnt_ingredients.lua
  - prefabs/quagmire_casseroledish.lua
  - prefabs/quagmire_cooking_buff.lua
  - prefabs/quagmire_food_burnt.lua
  - prefabs/quagmire_foods.lua
  - prefabs/quagmire_goatmum.lua
  - prefabs/quagmire_plates.lua
  - prefabs/quagmire_pot.lua
  - quagmire_recipebook.lua
  - stategraphs/SGwilson.lua
  - stategraphs/SGwilson_client.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的银盘、银碗、烹饪特效与烧焦食材

## 快速判断

- 银盘和银碗是暴食商店提供的空餐具。换装要求菜品与餐具的盘／碗基型一致、材质不同。空餐具在地上而菜品被持有时，动作尝试掉落菜品，随后继续消耗空餐具和换装。菜品和空餐具都被持有时会用同一 Prefab 重建菜品。[餐具工厂](../../../raw/current/scripts/prefabs/quagmire_plates.lua#L16-L40) [执行分支](../../../raw/current/scripts/actions.lua#L5280-L5347)
- 烹饪特效的主模拟接口切换联网显示状态。非专用主模拟直接刷新本地动画，非主模拟监听状态变更，专用主模拟只同步状态。烧焦食材的整个工厂转交活动服务端，其触发和产出由本快照缺少的实现处理。[特效同步](../../../raw/current/scripts/prefabs/quagmire_cooking_buff.lua#L38-L101) [烧焦食材工厂](../../../raw/current/scripts/prefabs/quagmire_burnt_ingredients.lua#L1-L5)
- 注册文件列在公开加载清单。银器购买条目由暴食世界的配方函数建立，餐具和烧焦食材的服务端依赖经 `event_server_data` 解析。进局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[文件加载](../../../raw/current/scripts/prefablist.lua#L974-L977) [餐具文件](../../../raw/current/scripts/prefablist.lua#L1003) [配方入口](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L204) [活动数据加载](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

| 注册名 | 工厂、职责与证据 |
|---|---|
| `quagmire_plate_silver` 银盘 | `MakePlate("plate", "silver")`。公开构造有库存物理、联网动画、`quagmire_replater` 标签，按盘基型替换银质贴图符号。主模拟把基型和材质交给活动 `master_postinit`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_plates.lua#L9-L40) [简中](../../../raw/current/scripts/languages/chinese_s.po#L350860-L350862) |
| `quagmire_bowl_silver` 银碗 | `MakePlate("bowl", "silver")`，同一工厂使用碗基型，主模拟回调收到 `bowl`、`silver`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_plates.lua#L16-L40) [简中](../../../raw/current/scripts/languages/chinese_s.po#L350230-L350232) |
| `quagmire_cooking_buff` | 联网 FX，`_show` 同步显示状态。主模拟设置不持久化并提供 `ShowFX`／`HideFX`。烹饪特效是效果描述。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_cooking_buff.lua#L76-L101) |
| `quagmire_burnt_ingredients` | 烧焦食材是对象描述。公开 `fn` 直接返回活动包同名模块 `fn()` 的结果，实际组件待核验。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_burnt_ingredients.lua#L1-L5) |

## 粗细餐具与换装规则

**基型和材质分别判断。** 本节用粗、细描述菜品盘／碗的材质状态。粗餐具指 `replate` 为空串时的普通外观，细餐具指银质外观。公开餐具工厂只注册银盘与银碗两种空餐具。它将盘 `plate` 或碗 `bowl` 作为基型，`silver` 作为材质实参传给活动后置初始化，组件实际赋值待核验。编号菜品的公开构造先初始化为普通盘的显示状态，客户端按 `basedishid` 选择盘／碗、按 `replate` 选择库存背景的材质。烧焦菜和湿糊的公开工厂把盘／碗写进各自注册名，按同步材质改变背景。具体编号菜品出锅时采用的基型仍须活动服务端核验。[银器参数](../../../raw/current/scripts/prefabs/quagmire_plates.lua#L18-L40) [编号菜的基型表](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L9-L14) [背景更新](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L31-L35) [编号菜网络初值和后置初始化](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L79-L104) [烧焦与湿糊背景](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L29-L33) [烧焦与湿糊注册](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L71-L82)

**候选和执行分两层。** 扫描菜品的 `quagmire_replatable` 或空餐具的 `quagmire_replater` 动作组件时，对端有相应标签即可提供 `REPLATE`。主模拟从目标或手中物品分别取这两个组件，须都有且二者不同。基型不同返回 `MISMATCH`，基型相同但材质相同返回 `SAMEDISH`，检查在任何移除之前。玩家状态图主客端均按 `quagmire_fasthands` 标签选择中动作或长动作。[候选](../../../raw/current/scripts/componentactions.lua#L1625-L1635) [检查与执行](../../../raw/current/scripts/actions.lua#L5280-L5293) [主模拟状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1560-L1563) [客端预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L818-L821)

| 执行时的菜品与空餐具 | 公开动作的副作用 |
|---|---|
| 菜品无最外层持有者 | 移除空餐具，在原菜品上调用 `Replate(dishtype)`。[分支](../../../raw/current/scripts/actions.lua#L5340-L5347) |
| 菜品有最外层持有者，空餐具无直接持有者 | 取菜品最外层持有者的 `inventory` 或 `container`，调用 `DropItem` 并传空餐具位置。物品栏掉落成功时使用传入位置，容器掉落接口只取物品参数，用容器自身位置。锁槽等条件可以拒绝掉落。动作在掉落调用正常返回后继续移除餐具，并在原菜品上调用 `Replate(dishtype, nil, doer)`，掉落结果不参与检查。[分支](../../../raw/current/scripts/actions.lua#L5291-L5300) [物品栏掉落](../../../raw/current/scripts/components/inventory.lua#L721-L743) [容器掉落位置](../../../raw/current/scripts/components/container.lua#L221-L226) [容器掉落门禁](../../../raw/current/scripts/components/container.lua#L247-L252) |
| 菜品有最外层持有者，空餐具有直接持有者 | 移除原菜品和空餐具，用同一菜品 Prefab 重建。原菜品有鲜度组件时复制百分比，已撒盐时调用新菜的 `Salt(0, true)`，随后 `Replate(dishtype, true, doer)`。手中物品是菜时调用空餐具原持有者的物品栏或容器，将原餐具槽位传给 `GiveItem`；否则调用菜品最外层持有者的物品栏或容器并传菜品槽位。动作未检查这两个 `GiveItem` 调用的返回值。[分支](../../../raw/current/scripts/actions.lua#L5301-L5344) |

`Replate` 内部的材质赋值、旧餐具处理和银器对祭坛回报的影响仍须活动服务端证据。公共配方本按传入的 `data.silverdish` 选择 `silver_value` 或 `base_value`，这是记录估价的消费规则。[换装调用](../../../raw/current/scripts/actions.lua#L5291-L5344) [配方本估价字段](../../../raw/current/scripts/quagmire_recipebook.lua#L184-L205)

## 关联机制导航

| 入口 | 与本页对象的关系 |
|---|---|
| 玛姆茜的银器交易 | `QUAGMIRE_TRADER_MUM` 两件都使用同一成本形式。建造者有 `quagmire_shopper` 时对应 2 枚蓝宝石徽章的条目，`quagmire_cheapskate` 对应 1 枚的折扣条目，折扣条目产出同一银器。玛姆茜绑定该配方栏。[配方](../../../raw/current/scripts/prefabs/quagmire.lua#L199-L204) [商店接线](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L46) [币名](../../../raw/current/scripts/languages/chinese_s.po#L350250-L350252) |
| `_show` → 本地烹饪特效 | 非主模拟监听 `showdirty`，非专用主模拟在设置布尔值后直接刷新。显示时创建或恢复本地动画，关闭时标记 `killed` 等本轮动画结束后移除；若在结束前重新显示，清标记并沿用原特效。移除本地实体时清空父对象保存的引用。专用主模拟只同步布尔值，不创建这一本地动画。[动画生命周期](../../../raw/current/scripts/prefabs/quagmire_cooking_buff.lua#L6-L35) [显示、隐藏和复制](../../../raw/current/scripts/prefabs/quagmire_cooking_buff.lua#L38-L98) |
| `quagmire_burnt_ingredients` | 锅与法国砂锅列为依赖。该工厂与另外四个带盘／碗的烧焦菜、湿糊注册各走独立活动入口；依赖表只证明加载关系。[锅依赖](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L1-L5) [砂锅依赖](../../../raw/current/scripts/prefabs/quagmire_casseroledish.lua#L1-L5) [食材工厂](../../../raw/current/scripts/prefabs/quagmire_burnt_ingredients.lua#L1-L5) [成品工厂](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L71-L82) [[reference/prefabs/quagmire-cooking-vessels|锅与砂锅]] |

## 验证记录

- 2026-11-28，Steam buildid 26797476。核验各注册、两件银器简中名及商店条件、换装候选与执行副作用、菜品库存背景和特效同步。
- 在公开脚本按 `quagmire_cooking_buff`、`quagmire_burnt_ingredients` 查询工厂与消费者，前者在世界声明依赖，后者在容器与食材声明依赖，实际生成条件和效果触发仍待活动包核验。缺 `quagmire_event_server`，换装组件内部及烧焦食材构造未验证。[世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L98-L102) [加载路径](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
