---
title: 暴食的编号成品菜与配方本
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 查一块面包、肉饼、芝士蛋糕等 69 道暴食成品的编号和简中名，以及餐具显示和配方本接收的烹饪与估价数据。
aliases: [quagmire_food, quagmire_food_001, quagmire_food_002, quagmire_food_003, quagmire_food_004, quagmire_food_005, quagmire_food_006, quagmire_food_007, quagmire_food_008, quagmire_food_009, quagmire_food_010, quagmire_food_011, quagmire_food_012, quagmire_food_013, quagmire_food_014, quagmire_food_015, quagmire_food_016, quagmire_food_017, quagmire_food_018, quagmire_food_019, quagmire_food_020, quagmire_food_021, quagmire_food_022, quagmire_food_023, quagmire_food_024, quagmire_food_025, quagmire_food_026, quagmire_food_027, quagmire_food_028, quagmire_food_029, quagmire_food_030, quagmire_food_031, quagmire_food_032, quagmire_food_033, quagmire_food_034, quagmire_food_035, quagmire_food_036, quagmire_food_037, quagmire_food_038, quagmire_food_039, quagmire_food_040, quagmire_food_041, quagmire_food_042, quagmire_food_043, quagmire_food_044, quagmire_food_045, quagmire_food_046, quagmire_food_047, quagmire_food_048, quagmire_food_049, quagmire_food_050, quagmire_food_051, quagmire_food_052, quagmire_food_053, quagmire_food_054, quagmire_food_055, quagmire_food_056, quagmire_food_057, quagmire_food_058, quagmire_food_059, quagmire_food_060, quagmire_food_061, quagmire_food_062, quagmire_food_063, quagmire_food_064, quagmire_food_065, quagmire_food_066, quagmire_food_067, quagmire_food_068, quagmire_food_069, 一块面包, 薯片, 蔬菜汤, 果酱三明治, 炖鱼, 大萝卜蛋糕, 土豆煎饼, 土豆汤, 鱼丸串, 肉丸, 肉串, 石头汤, 炸肉饼, 烤蔬菜, 肉饼, 胡萝卜汤, 鱼饼, 鱼和薯条, 迷你汉堡, 果酱, 果冻卷, 胡萝卜蛋糕, 蒜茸土豆泥, 蒜蓉面包, 蕃茄汤, 香肠, 甘露煮鱼, 酿蘑菇, 蔬菜杂烩, 普切塔, 炖肉, 汉堡, 鱼肉汉堡, 蘑菇汉堡, 鱼排, 咖哩, 意粉和肉丸, 千层面, 水煮鱼, 牧羊人派, 糖果, 面包布丁, 华夫饼, 浆果挞, 通心粉和奶酪, 面包圈和鱼, 烤芝士, 奶油蘑菇汤, 波兰水饺, 番茄酱烙通心粉, 芝士汉堡, 奶油宽意面, 洋葱汤, 炸肉排, 奶油鱼片, 披萨, 锅烤美食, 螃蟹蛋糕, 牛排薯条, 射手三明治, 培根裹肉, 蟹肉卷, 惠灵顿牛排, 蟹肉意大利饺, 焦糖块, 司康饼, 奶油松糕, 芝士蛋糕, 暴食成品菜, 暴食配方本]
tags: [prefab, recipe, actions, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - prefablist.lua
  - gamelogic.lua
  - mainfunctions.lua
  - constants.lua
  - prefabs/quagmire_foods.lua
  - prefabs/quagmire_pot.lua
  - prefabs/quagmire_casseroledish.lua
  - prefabs/quagmire_grill.lua
  - prefabs/frontend.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_network.lua
  - entityscript.lua
  - components/quagmire_recipebook.lua
  - components/quagmire_recipeprices.lua
  - quagmire_recipebook.lua
  - widgets/redux/quagmire_recipebook.lua
  - widgets/itemtile.lua
  - containers.lua
  - actions.lua
  - componentactions.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的编号成品菜与配方本

## 快速判断

- **职责与适用。** `quagmire_food_001` 一块面包到 `quagmire_food_069` 芝士蛋糕共用成品工厂，`quagmire_food` 是它们的依赖组。遇到同名物品时用完整 Prefab 名区分。例如暴食的华夫饼是 `quagmire_food_044`，普通烹饪锅的华夫饼是 `waffles`。暴食注册 `quagmire_food_036` 与常规注册 `fishmeat_cooked` 的简中名均为「鱼排」。[注册循环](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L107-L118) [暴食华夫饼](../../../raw/current/scripts/languages/chinese_s.po#L350535-L350537) [[reference/prefabs/crockpot-trail-mix-and-waffles|普通锅华夫饼]] [暴食鱼排译名](../../../raw/current/scripts/languages/chinese_s.po#L350495-L350497) [fishmeat_cooked 的鱼排译名](../../../raw/current/scripts/languages/chinese_s.po#L345595-L345597) [[reference/prefabs/fishmeat#注册与构造|fishmeat_cooked 注册]]
- **优先使用。** 查名字或 Prefab 编号看[编号与简中菜名](#编号与简中菜名)。页级别名「肉饼」可找到本页，菜名表中有两条同译记录。定位单道菜时用 `quagmire_food_015`（Meatloaf）或 `quagmire_food_019`（Meat Pie）。实际盘／碗及普通／银器属于两个独立的显示维度，换装细节见 [[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|粗细餐具与换装规则]]。[015 译名](../../../raw/current/scripts/languages/chinese_s.po#L350390-L350392) [019 译名](../../../raw/current/scripts/languages/chinese_s.po#L350410-L350412)
- **重要副作用。** 换装和撒盐均有重建菜品的分支。撒盐查到最外层库存所有者时，以同一 Prefab 重建菜品并恢复已有鲜度。动作从原实例读取的餐具字段只有材质 `dishtype`，并将它传给 `Replate`。编号菜公开构造的盘／碗基型 `basedish` 初值为 `plate`，原来装碗的编号菜重建后是否仍用碗，须核对活动服务端。查完整执行条件见 [[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|银器换装]]、[[reference/prefabs/quagmire-salt-and-mushrooms#盐池与盐架|撒盐动作]]。[换装执行](../../../raw/current/scripts/actions.lua#L5280-L5346) [撒盐重建](../../../raw/current/scripts/actions.lua#L5357-L5375) [编号菜初值与活动回调](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L84-L104)
- **修改边界。** 标准加载路径会遍历 `PREFABFILES`。游戏模式、暴食世界及局内活动数据分别核对，见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。成品的主模拟初始化由 `quagmire_event_server` 接手。[文件名](../../../raw/current/scripts/prefablist.lua#L985-L986) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [注册](../../../raw/current/scripts/mainfunctions.lua#L188-L205) [成品回调](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L93-L104)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 证据 |
|---|---|---|
| `quagmire_food` | 空构造，依赖 `prefs` 收集的 69 个编号菜；锅及法国砂锅把它列入依赖。 | [返回列表](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L110-L118) [锅依赖](../../../raw/current/scripts/prefabs/quagmire_pot.lua#L1-L5) [砂锅依赖](../../../raw/current/scripts/prefabs/quagmire_casseroledish.lua#L1-L5) |
| `quagmire_food_001` 至 `quagmire_food_069` | `MakeFood(name)` 为每个编号注册实体。公开构造装库存物理、联网实体和普通盘初始显示，按菜名覆写 `swap_food`；预置 `preparedfood`、`quagmire_stewable`、`quagmire_replatable`、`quagmire_saltable`。`SetPristine` 后非主模拟仅挂显示监听，主模拟以 `name`、盘碗映射及刷新函数调用活动回调。 | [数量](../../../raw/current/scripts/constants.lua#L2662) [注册](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L107-L115) [公开构造与端分界](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L64-L104) |

## 编号与简中菜名

菜名按料理形式归组，供检索。祭坛口味、食材组合与炊具条件需要另查活动结算。每个键为 `STRINGS.NAMES.` 加大写注册名，实体基础命名从该键取值。表中为未加盐的简中名。[实体基础命名](../../../raw/current/scripts/entityscript.lua#L840-L844) [加盐覆写](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L37-L39)

| 料理形式 | 注册名 | 简中名与译名证据 |
|---|---|---|
| 汤、炖菜与咖哩 | `quagmire_food_003` | [蔬菜汤](../../../raw/current/scripts/languages/chinese_s.po#L350330-L350332) |
| 汤、炖菜与咖哩 | `quagmire_food_005` | [炖鱼](../../../raw/current/scripts/languages/chinese_s.po#L350340-L350342) |
| 汤、炖菜与咖哩 | `quagmire_food_008` | [土豆汤](../../../raw/current/scripts/languages/chinese_s.po#L350355-L350357) |
| 汤、炖菜与咖哩 | `quagmire_food_012` | [石头汤](../../../raw/current/scripts/languages/chinese_s.po#L350375-L350377) |
| 汤、炖菜与咖哩 | `quagmire_food_016` | [胡萝卜汤](../../../raw/current/scripts/languages/chinese_s.po#L350395-L350397) |
| 汤、炖菜与咖哩 | `quagmire_food_026` | [蕃茄汤](../../../raw/current/scripts/languages/chinese_s.po#L350445-L350447) |
| 汤、炖菜与咖哩 | `quagmire_food_032` | [炖肉](../../../raw/current/scripts/languages/chinese_s.po#L350475-L350477) |
| 汤、炖菜与咖哩 | `quagmire_food_037` | [咖哩](../../../raw/current/scripts/languages/chinese_s.po#L350500-L350502) |
| 汤、炖菜与咖哩 | `quagmire_food_049` | [奶油蘑菇汤](../../../raw/current/scripts/languages/chinese_s.po#L350560-L350562) |
| 汤、炖菜与咖哩 | `quagmire_food_054` | [洋葱汤](../../../raw/current/scripts/languages/chinese_s.po#L350585-L350587) |
| 蔬菜与小吃 | `quagmire_food_002` | [薯片](../../../raw/current/scripts/languages/chinese_s.po#L350325-L350327) |
| 蔬菜与小吃 | `quagmire_food_006` | [大萝卜蛋糕](../../../raw/current/scripts/languages/chinese_s.po#L350345-L350347) |
| 蔬菜与小吃 | `quagmire_food_007` | [土豆煎饼](../../../raw/current/scripts/languages/chinese_s.po#L350350-L350352) |
| 蔬菜与小吃 | `quagmire_food_014` | [烤蔬菜](../../../raw/current/scripts/languages/chinese_s.po#L350385-L350387) |
| 蔬菜与小吃 | `quagmire_food_024` | [蒜茸土豆泥](../../../raw/current/scripts/languages/chinese_s.po#L350435-L350437) |
| 蔬菜与小吃 | `quagmire_food_029` | [酿蘑菇](../../../raw/current/scripts/languages/chinese_s.po#L350460-L350462) |
| 蔬菜与小吃 | `quagmire_food_030` | [蔬菜杂烩](../../../raw/current/scripts/languages/chinese_s.po#L350465-L350467) |
| 面包、三明治与汉堡 | `quagmire_food_001` | [一块面包](../../../raw/current/scripts/languages/chinese_s.po#L350320-L350322) |
| 面包、三明治与汉堡 | `quagmire_food_004` | [果酱三明治](../../../raw/current/scripts/languages/chinese_s.po#L350335-L350337) |
| 面包、三明治与汉堡 | `quagmire_food_020` | [迷你汉堡](../../../raw/current/scripts/languages/chinese_s.po#L350415-L350417) |
| 面包、三明治与汉堡 | `quagmire_food_025` | [蒜蓉面包](../../../raw/current/scripts/languages/chinese_s.po#L350440-L350442) |
| 面包、三明治与汉堡 | `quagmire_food_031` | [普切塔](../../../raw/current/scripts/languages/chinese_s.po#L350470-L350472) |
| 面包、三明治与汉堡 | `quagmire_food_033` | [汉堡](../../../raw/current/scripts/languages/chinese_s.po#L350480-L350482) |
| 面包、三明治与汉堡 | `quagmire_food_034` | [鱼肉汉堡](../../../raw/current/scripts/languages/chinese_s.po#L350485-L350487) |
| 面包、三明治与汉堡 | `quagmire_food_035` | [蘑菇汉堡](../../../raw/current/scripts/languages/chinese_s.po#L350490-L350492) |
| 面包、三明治与汉堡 | `quagmire_food_047` | [面包圈和鱼](../../../raw/current/scripts/languages/chinese_s.po#L350550-L350552) |
| 面包、三明治与汉堡 | `quagmire_food_048` | [烤芝士](../../../raw/current/scripts/languages/chinese_s.po#L350555-L350557) |
| 面包、三明治与汉堡 | `quagmire_food_052` | [芝士汉堡](../../../raw/current/scripts/languages/chinese_s.po#L350575-L350577) |
| 面包、三明治与汉堡 | `quagmire_food_061` | [射手三明治](../../../raw/current/scripts/languages/chinese_s.po#L350620-L350622) |
| 肉、鱼与海鲜料理 | `quagmire_food_009` | [鱼丸串](../../../raw/current/scripts/languages/chinese_s.po#L350360-L350362) |
| 肉、鱼与海鲜料理 | `quagmire_food_010` | [肉丸](../../../raw/current/scripts/languages/chinese_s.po#L350365-L350367) |
| 肉、鱼与海鲜料理 | `quagmire_food_011` | [肉串](../../../raw/current/scripts/languages/chinese_s.po#L350370-L350372) |
| 肉、鱼与海鲜料理 | `quagmire_food_013` | [炸肉饼](../../../raw/current/scripts/languages/chinese_s.po#L350380-L350382) |
| 肉、鱼与海鲜料理 | `quagmire_food_015` | [肉饼](../../../raw/current/scripts/languages/chinese_s.po#L350390-L350392)（Meatloaf） |
| 肉、鱼与海鲜料理 | `quagmire_food_018` | [鱼和薯条](../../../raw/current/scripts/languages/chinese_s.po#L350405-L350407) |
| 肉、鱼与海鲜料理 | `quagmire_food_027` | [香肠](../../../raw/current/scripts/languages/chinese_s.po#L350450-L350452) |
| 肉、鱼与海鲜料理 | `quagmire_food_028` | [甘露煮鱼](../../../raw/current/scripts/languages/chinese_s.po#L350455-L350457) |
| 肉、鱼与海鲜料理 | `quagmire_food_036` | [鱼排](../../../raw/current/scripts/languages/chinese_s.po#L350495-L350497) |
| 肉、鱼与海鲜料理 | `quagmire_food_040` | [水煮鱼](../../../raw/current/scripts/languages/chinese_s.po#L350515-L350517) |
| 肉、鱼与海鲜料理 | `quagmire_food_055` | [炸肉排](../../../raw/current/scripts/languages/chinese_s.po#L350590-L350592) |
| 肉、鱼与海鲜料理 | `quagmire_food_056` | [奶油鱼片](../../../raw/current/scripts/languages/chinese_s.po#L350595-L350597) |
| 肉、鱼与海鲜料理 | `quagmire_food_058` | [锅烤美食](../../../raw/current/scripts/languages/chinese_s.po#L350605-L350607) |
| 肉、鱼与海鲜料理 | `quagmire_food_059` | [螃蟹蛋糕](../../../raw/current/scripts/languages/chinese_s.po#L350610-L350612) |
| 肉、鱼与海鲜料理 | `quagmire_food_060` | [牛排薯条](../../../raw/current/scripts/languages/chinese_s.po#L350615-L350617) |
| 肉、鱼与海鲜料理 | `quagmire_food_062` | [培根裹肉](../../../raw/current/scripts/languages/chinese_s.po#L350625-L350627) |
| 肉、鱼与海鲜料理 | `quagmire_food_063` | [蟹肉卷](../../../raw/current/scripts/languages/chinese_s.po#L350630-L350632) |
| 肉、鱼与海鲜料理 | `quagmire_food_064` | [惠灵顿牛排](../../../raw/current/scripts/languages/chinese_s.po#L350635-L350637) |
| 派、饺与面食 | `quagmire_food_017` | [鱼饼](../../../raw/current/scripts/languages/chinese_s.po#L350400-L350402) |
| 派、饺与面食 | `quagmire_food_019` | [肉饼](../../../raw/current/scripts/languages/chinese_s.po#L350410-L350412)（Meat Pie） |
| 派、饺与面食 | `quagmire_food_038` | [意粉和肉丸](../../../raw/current/scripts/languages/chinese_s.po#L350505-L350507) |
| 派、饺与面食 | `quagmire_food_039` | [千层面](../../../raw/current/scripts/languages/chinese_s.po#L350510-L350512) |
| 派、饺与面食 | `quagmire_food_041` | [牧羊人派](../../../raw/current/scripts/languages/chinese_s.po#L350520-L350522) |
| 派、饺与面食 | `quagmire_food_046` | [通心粉和奶酪](../../../raw/current/scripts/languages/chinese_s.po#L350545-L350547) |
| 派、饺与面食 | `quagmire_food_050` | [波兰水饺](../../../raw/current/scripts/languages/chinese_s.po#L350565-L350567) |
| 派、饺与面食 | `quagmire_food_051` | [番茄酱烙通心粉](../../../raw/current/scripts/languages/chinese_s.po#L350570-L350572) |
| 派、饺与面食 | `quagmire_food_053` | [奶油宽意面](../../../raw/current/scripts/languages/chinese_s.po#L350580-L350582) |
| 派、饺与面食 | `quagmire_food_057` | [披萨](../../../raw/current/scripts/languages/chinese_s.po#L350600-L350602) |
| 派、饺与面食 | `quagmire_food_065` | [蟹肉意大利饺](../../../raw/current/scripts/languages/chinese_s.po#L350640-L350642) |
| 甜点与糖果 | `quagmire_food_021` | [果酱](../../../raw/current/scripts/languages/chinese_s.po#L350420-L350422) |
| 甜点与糖果 | `quagmire_food_022` | [果冻卷](../../../raw/current/scripts/languages/chinese_s.po#L350425-L350427) |
| 甜点与糖果 | `quagmire_food_023` | [胡萝卜蛋糕](../../../raw/current/scripts/languages/chinese_s.po#L350430-L350432) |
| 甜点与糖果 | `quagmire_food_042` | [糖果](../../../raw/current/scripts/languages/chinese_s.po#L350525-L350527) |
| 甜点与糖果 | `quagmire_food_043` | [面包布丁](../../../raw/current/scripts/languages/chinese_s.po#L350530-L350532) |
| 甜点与糖果 | `quagmire_food_044` | [华夫饼](../../../raw/current/scripts/languages/chinese_s.po#L350535-L350537) |
| 甜点与糖果 | `quagmire_food_045` | [浆果挞](../../../raw/current/scripts/languages/chinese_s.po#L350540-L350542) |
| 甜点与糖果 | `quagmire_food_066` | [焦糖块](../../../raw/current/scripts/languages/chinese_s.po#L350645-L350647) |
| 甜点与糖果 | `quagmire_food_067` | [司康饼](../../../raw/current/scripts/languages/chinese_s.po#L350650-L350652) |
| 甜点与糖果 | `quagmire_food_068` | [奶油松糕](../../../raw/current/scripts/languages/chinese_s.po#L350655-L350657) |
| 甜点与糖果 | `quagmire_food_069` | [芝士蛋糕](../../../raw/current/scripts/languages/chinese_s.po#L350660-L350662) |

## 配方本记录的成品数据

1. **发现事件。** `quagmire_network` 装 `quagmire_recipebook` 和 `quagmire_recipeprices`，暴食世界注册 `TheRecipeBook` 的事件监听。发现组件监听主模拟的 `ms_quagmirerecipediscovered`，把 `data.recipe` 入队。餐具编码为盘／碗，炊具编码为锅／烤箱／烤架，原料走固定名称表，四个网络槽。主模拟处理队首直接调用 `OnRecipeDirty`，非主模拟监听 `recipedirty`；解码得到 `product`、`dish`、`station`、`overcooked`、`ingredients`，经 `quagmire_recipediscovered` 交给配方本。[网络装配](../../../raw/current/scripts/prefabs/quagmire_network.lua#L47-L57) [世界注册](../../../raw/current/scripts/prefabs/quagmire.lua#L148-L153) [编码表](../../../raw/current/scripts/components/quagmire_recipebook.lua#L11-L57) [网络槽](../../../raw/current/scripts/components/quagmire_recipebook.lua#L76-L84) [入队与两端入口](../../../raw/current/scripts/components/quagmire_recipebook.lua#L159-L202) [解码与队列](../../../raw/current/scripts/components/quagmire_recipebook.lua#L113-L153) [配方本监听](../../../raw/current/scripts/quagmire_recipebook.lua#L233-L236)
2. **历史组合。** 配方本跳过产品名尾缀为 `burnt` 或 `goop` 的记录写入，仍发出通知事件。其余产品按 Prefab 名建档，原料名剥去表示熟制的字符串后排序，最近使用的相同组合移到首位，新组合入列时最多保留三套。解锁或当前会话已发现的记录才进入 `GetValidRecipes`，界面按数字后缀填入编号栏，另留一格给糖浆。公开 `Recipe` 注册表在暴食世界另行重建，用于碾磨、交易等；上报队列与配方本消费的是烹饪结果。[配方本组合处理](../../../raw/current/scripts/quagmire_recipebook.lua#L86-L181) [组合上限](../../../raw/current/scripts/quagmire_recipebook.lua#L3) [解锁过滤](../../../raw/current/scripts/quagmire_recipebook.lua#L17-L33) [界面总栏位](../../../raw/current/scripts/widgets/redux/quagmire_recipebook.lua#L12) [编号和图标](../../../raw/current/scripts/widgets/redux/quagmire_recipebook.lua#L592-L628) [公开建造配方](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188) [[reference/prefabs/quagmire-sap-and-syrup|糖浆]]
3. **估价记录。** `quagmire_recipeprices` 将已上报的币数量、银器、口味命中与小吃惩罚等交给配方本。模块仅在已有产品记录时更新它，按 `silverdish` 分普通 `base_value` 和银器 `silver_value`；优先记录包含更多币种栏位的结果，相同栏位数时从高阶币到低阶币比较。该比较描述历史记录的覆盖条件。本版的祭坛发币计算仍待活动服务端核验。[估价事件](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L108-L116) [记录条件与比较](../../../raw/current/scripts/quagmire_recipebook.lua#L184-L229)

## 关联机制导航

| 入口 | 与编号成品的关系 |
|---|---|
| 餐具同步与图标 | `basedishid` 与 `replate` 共用 `dishdirty`，更新库存背景、发出 `imagechange` 给物品格刷新。`keydirty` 另刷新名称和图像，本版 `QUAGMIRE_USE_KLUMP = false`，资源走普通包引用，前端另声明编号菜的高清图。[[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|粗细餐具与换装规则]] [键与刷新](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L16-L35) [资源分支](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L41-L62) [网络定义](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L84-L97) [物品格](../../../raw/current/scripts/widgets/itemtile.lua#L188-L198) [本版开关](../../../raw/current/scripts/constants.lua#L2664) [前端资源](../../../raw/current/scripts/prefabs/frontend.lua#L352-L360) |
| 撒盐与失败产物 | 撒盐显示由 `quagmire_salted` 标签下的 `QUAGMIRE_SALTED_FOOD_FMT` 处理，简中为「咸的{food}」。编号菜工厂的依赖表仅列两种撒盐 FX 与盘、碗两种潮湿黏糊。大小烤架的场上工厂另声明盘装烧焦食物 `quagmire_food_plate_burnt`。实际 FX、替换调用和触发时机待活动包核验。[[reference/prefabs/quagmire_portal_player_fx#关联机制导航|撒盐 FX]] [[reference/prefabs/quagmire-burnt-foods|烧焦的食物与潮湿黏糊]] [编号菜依赖](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L1-L7) [烤架依赖](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L188-L192) [大小烤架](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L267-L269) [加盐名称](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L37-L39) [译文](../../../raw/current/scripts/languages/chinese_s.po#L350995-L350997) |
| 锅、法国砂锅与烤架重新入料 | 锅、法国砂锅和烤架的大小配置共用 `quagmire_pot.itemtestfn`。它先要求 `quagmire_stewable` 并排除鲜汁液。编号菜带 `preparedfood`，须经首个条件分支通过，即有 `inventoryitem` 组件且未被持有。实际投料见 [[reference/prefabs/quagmire-cooking-vessels#普通锅与法国砂锅的入料规则|入料规则]]。[标签](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L79-L82) [物品测试](../../../raw/current/scripts/containers.lua#L2365-L2370) [六项配置的共用关系](../../../raw/current/scripts/containers.lua#L2395-L2419) |
| 祭坛 `GIVE` | `quagmire_stewable` 的动作收集器检查祭坛标签。祭坛提示尝试读编号菜 `basedish` 选盘／碗文案，公共执行的祭坛分支调用目标组件 `AcceptFoodTribute(doer, invobject)`。已读代码止于这项调用，组件实际挂载、接收和结算须核活动数据。[[reference/prefabs/quagmire-altar-and-buried-park#关联机制导航|祭坛接线]] [候选](../../../raw/current/scripts/componentactions.lua#L1655-L1659) [交付提示](../../../raw/current/scripts/actions.lua#L2238-L2255) [执行分支](../../../raw/current/scripts/actions.lua#L2284-L2349) |

## 待核验问题

- 公开成品工厂的主模拟分支调用 `quagmire_event_server/prefabs/quagmire_foods`，快照缺该目录。未见编号菜实际生成、替换和事件上报方的完整逻辑。具体食材、食材权重与优先级、出锅炊具和盘碗、祭坛奖励、鲜度和食用组件仍待核。编号和检索用料理分组只确定身份。[主模拟回调](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L102) [活动加载器](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 快照也缺 `components/quagmire_replatable.lua` 和 `components/quagmire_saltable.lua`。公开动作可核到 `Replate`、`Salt` 调用，组件内部如何写入餐具或盐渍状态仍待核。[换装调用](../../../raw/current/scripts/actions.lua#L5316-L5318) [撒盐调用](../../../raw/current/scripts/actions.lua#L5371-L5378)

## 验证记录

- 2026-11-28，Steam buildid 26797476。核对 69 个编号菜及 1 个依赖组、逐名简中键、公开显示、锅测试与祭坛动作，以及发现和估价的数据消费者。检索公开 Lua 的编号名、格式化注册名与主模拟配方事件时，含动态生成的工厂以及显示路径可以回查，上报来源与活动组件内部仍待核。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
