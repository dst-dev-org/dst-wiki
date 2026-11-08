---
title: "暴食"
created: "2026-11-28"
updated: "2026-11-29"
type: index
tags: [overview]
---

# 暴食

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/quagmire-world|暴食世界与网络实体（quagmire、quagmire_network）]] | 2 注册。地点与存档选世界、厨房起始布局、主客端网络装配和配方表替换 | quagmire、quagmire_network、暴食预设、Quagmire_Kitchen / active |
| [[reference/prefabs/quagmire-stages|暴食阶段 Prefab 与对局结算（quagmirestage_*）]] | 8 注册。追大厅生成许可、饥饿同步和结果消费，阶段顺序及胜负判定需事件包 | quagmirestage_cravings、quagmirestage_endofmatch、quagmirestage_resetgame、暴食开局、暴食结算 / active |
| [[reference/prefabs/quagmire-altar-and-buried-park|暴食饕餮祭坛、雕像与公园摆件]] | 13 注册。饕餮祭坛 GIVE 接线与 12 个场景物的碰撞、朝向和布局 | quagmire_altar、饥饿之兽、女王野兽、饕餮敬拜者、献祭 / active |
| [[reference/prefabs/quagmire-portal-and-keys|暴食远古大门、门特效与三种钥匙]] | 6 注册。远古钥匙交祭坛、公园铁门开锁消费、远古大门激活及离场待事件包核验 | quagmire_portal、quagmire_portal_key、quagmire_key_park、暴食远古大门、暴食远古钥匙、暴食离场 / active |
| [[reference/prefabs/quagmire-coins-and-safe|暴食货币、货币特效与保险箱]] | 6 注册。四种货币配方和估价计数、货币 FX 依赖、保险箱布局和锁住显示条件 | quagmire_coin1、quagmire_coin4、quagmire_safe、饕餮的青睐、保险箱 / active |
| [[reference/prefabs/quagmire-crops-and-seeds|暴食作物、种子与种子包]] | 七类作物、散种和种子包的注册及商店配方。小麦走碾磨石，具体拆包和种植转换由事件服务端接手 | quagmire_seeds、quagmire_seedpacket、什锦种子包、暴食播种、小麦 / active |
| [[reference/prefabs/quagmire-planting-tools|暴食种植工具与土堆]] | 锄头的开垦候选、土堆的播种交互及失败归还，应用园艺学的事件服务端装配入口 | quagmire_hoe、quagmire_soil、quagmire_book_fertilizer、暴食开垦、应用园艺学 / active |
| [[reference/prefabs/quagmire-trees-and-spices|暴食林木、斑点香料与蕨类]] | 臃肿常青树和糖木树的变体及起始布局、糖木接桶动作、碾磨石的斑点香料配方 | quagmire_evergreen、quagmire_sugarwoodtree、quagmire_spotspice_ground、quagmire_fern、暴食接桶 / active |
| [[reference/prefabs/quagmire-crab-fishing|暴食的螃蟹陷阱、石蟹与鱼鲜]] | 比利的螃蟹陷阱和淡水钓竿配方，石蟹布景、捕蟹与钓鱼的公共动作，以及蟹肉、三文鱼生熟形态的食材消费者 | 螃蟹陷阱、石蟹、蟹肉、熟蟹肉、三文鱼、熟三文鱼、暴食钓鱼、暴食捕蟹 / active |
| [[reference/prefabs/quagmire-salt-and-mushrooms|暴食的盐池、盐架与蘑菇]] | 盐池安装盐架时的组件条件，1 份盐晶磨 3 份盐、撒盐扣料与菜品更新，以及野生蘑菇布局和生熟食材入口 | 盐池、盐架、盐晶、盐、蘑菇、熟蘑菇、暴食取盐、暴食撒盐、暴食采蘑菇 / active |
| [[reference/prefabs/quagmire-sap-and-syrup|暴食的汁液、树液采集工具包与糖浆]] | 皮普顿两种价格的工具包配方，糖木树装拆与收汁动作，鲜败汁液与糖浆锅的物品测试 | 汁液、毁掉的汁液、树液采集工具包、糖浆、暴食树液、暴食采树液、暴食煮糖浆 / active |
| [[reference/prefabs/quagmire-livestock-and-milling|暴食的老皮弗娄牛、屠宰工具、羊奶与碾磨]] | 老皮弗娄牛与屠宰工具的候选和执行条件，玛姆茜的羊奶交易，以及碾磨石的面粉、盐和调料配方 | 老皮弗娄牛、屠宰工具、羊奶、面粉、碾磨石、暴食屠宰、暴食磨面粉 / active |
| [[reference/prefabs/quagmire-cooking-stations|暴食的大烤架、小烤架与烤箱]] | 7 注册。四格和三格烤架、火坑的公开安装条件及余烬、烧焦烟和烟囱火的同步 | quagmire_grill、quagmire_grill_small、quagmire_oven、大烤架、小烤架、烤箱 / active |
| [[reference/prefabs/quagmire-cooking-vessels|暴食的锅、法国砂锅与挂锅装置]] | 7 注册。大小锅与砂锅的格数及入料条件、糖浆锅的鲜汁液分支、投料时的容器落地尝试和存入失败处理 | quagmire_pot、quagmire_pot_syrup、quagmire_casseroledish、挂锅装置、糖浆锅 / active |
| [[reference/prefabs/quagmire-tableware-and-cooking-buff|暴食的银盘、银碗、烹饪特效与烧焦食材]] | 4 注册。银器交易、盘碗基型与换装副作用、烹饪特效同步和烧焦食材的活动入口 | quagmire_plate_silver、quagmire_bowl_silver、quagmire_cooking_buff、quagmire_burnt_ingredients、暴食换盘子 / active |
| [[reference/prefabs/quagmire-prepared-foods|暴食的编号成品菜与配方本]] | 70 注册。69 道菜加 1 个依赖组，逐名查编号及餐具显示、配方发现和估价记录 | quagmire_food、quagmire_food_001、quagmire_food_069、一块面包、肉饼、芝士蛋糕、暴食配方本 / active |
| [[reference/prefabs/quagmire-burnt-foods|暴食的烧焦食物与潮湿黏糊]] | 4 注册。盘碗两种基型、烧焦与黏糊的名称覆写、换装条件及烹饪失败通知 | quagmire_food_plate_burnt、quagmire_food_plate_goop、quagmire_food_bowl_burnt、quagmire_food_bowl_goop、烧焦的食物、潮湿黏糊 / active |
| [[reference/prefabs/quagmire-traders-and-goats|暴食的泥沼鱼人与山羊商人]] | 4 注册。四位商人的商品配方、鼠标检查门禁与页签切换。实际检查入口和商店开放待事件服务端核验 | 萨米、皮普顿、比利、玛姆茜、暴食商店、商店页签 / active |
| [[reference/prefabs/quagmire-swamp-pigs|暴食的沼泽猪、长老与猪屋]] | 4 注册。村落布局、长老的木头与盐交易配方，以及猪屋的检查、积雪和作祟接线 | 沼泽猪、沼泽猪长老、破烂的猪屋、房子碎石、长老交易 / active |
| [[reference/prefabs/quagmire-old-street-and-crates|暴食的炊具套装、旧街废墟与公园布景]] | 21 注册。炊具套装的购买配置与拆包门禁、客户端和非专用主机的本地碎石、街灯照明和铁栅栏的布局与寻路 | 锅具套装、烤箱套装、烤架套装、大型烤架套装、暴食炊具木箱、街灯、小街灯、铁栅栏 / active |
| [[reference/prefabs/quagmire-shadowwaxwell|暴食的暗影秘典与暗影傀儡]] | 2 注册。名称覆写、依赖与麦斯威尔模式回调，授书、召唤及退场待事件服务端核验 | quagmire_book_shadow、quagmire_shadowwaxwell、暴食暗影秘典、暴食暗影随从 / active |

[[reference/prefabs/campfires#暴食营火|暴食营火]]随营火家族登记。

返回 [[index/reference/prefabs/special-events-index|活动与特殊模式]]。
