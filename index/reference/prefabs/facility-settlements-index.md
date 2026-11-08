---
title: "聚落与巢穴设施"
created: "2026-11-21"
updated: "2026-11-21"
type: index
tags: [overview]
---

# 聚落与巢穴设施

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/pighouse|猪屋（pighouse）]] | 首住户直建，失去住户后由世界定时器重生。洞穴白昼事件看亮度排门，科学怪猪改在洞穴黄昏排门 | 猪屋、猪屋刷猪、猪人回家、猪屋开灯、pighouse、pighouse_placer / active |
| [[reference/prefabs/rabbithouse|兔屋（rabbithouse）]] | 洞穴白昼结束或洞穴非白昼时酸雨结束，屋有住户且未烧焦才排普通门任务。吸血兔人改在洞穴夜晚结束时排门任务 | 兔屋、兔屋刷兔人、酸雨结束兔人出门、兔人回巢、rabbithouse、rabbithouse_placer / active |
| [[reference/prefabs/monkeyhut|猴子小屋（monkeyhut）]] | 普通与应急池放出火药猴，未烧焦受锤或点燃可尝试显式释放。住户回巢且世界有当前海盗藏物点时转送可藏物品 | 猴子小屋、猴屋应急放猴、火药猴回家藏物、猴子小屋被锤、monkeyhut / active |
| [[reference/prefabs/catcoonden|空心树桩（catcoonden）]] | 浣猫出巢、回巢藏物，编号槽满后可先用暂存位。树桩可激活且未阴燃、未燃烧时，可洗劫首个存物编号槽。九次有效损失后等待期限经过并唤醒修复 | 空心树桩、浣猫树桩、洗劫空心树桩、浣猫藏物、catcoonden / active |
| [[reference/prefabs/houndmound|猎犬丘（houndmound）]] | 丘体苏醒启用定时放犬，活着受击或作祟找到合适目标时尝试批量应战。击破取得猎犬牙和骨头碎片 | 猎犬丘、猎犬巢、猎犬丘放犬、猎犬牙来源、houndmound / active |
| [[reference/prefabs/slurtlehole|蛞蝓龟窝（slurtlehole）]] | 地震结束后开启约 15 秒放龟，生成受库存和唤醒约束。击破延迟掉黏液和外壳碎片，烧尽立即爆炸并取消该掉落 | 蛞蝓龟窝、蜗牛龟窝、地震放龟、蛞蝓龟窝爆炸、龟窝外壳碎片、slurtlehole / active |
| [[reference/prefabs/critterlab|岩石巢穴（critterlab）]] | 地表领养站，配方科技、宠物槽与遗弃 | 岩石巢穴、critterlab、宠物领养、神秘洞穴、critterlab_fantasy、繁殖巢穴、critterlab_gothic / active |
| [[reference/prefabs/dustmothden|整洁洞穴（dustmothden）]] | 远古档案馆尘蛾巢，喂食、累计修巢和采矿复采 | 整洁洞穴、dustmothden、尘蛾巢、尘蛾修巢、整洁洞穴挖铥矿 / active |
| [[reference/prefabs/gingerbreadhouse|姜饼猪屋（gingerbreadhouse）]] | 冬季盛宴追猎终点之一，锤拆奖励受烧焦与运气影响 | 姜饼猪屋、gingerbreadhouse、姜饼屋、姜饼追猎、锤姜饼屋 / active |
| [[reference/prefabs/mermhouse|漏雨的小屋与鱼人工艺屋（mermhouse、mermhouse_crafted）]] | 两种鱼人屋按昼夜、冬季与应战放普通鱼人。天然屋有应急池，工艺屋收到食堂海带盘更新后可加快补员 | 漏雨的小屋、鱼人工艺屋、鱼人屋刷鱼人、木乃伊鱼人屋、拆鱼人屋掉鱼、mermhouse、mermhouse_crafted、mermhouse_placer、mermhouse_crafted_placer / active |
| [[reference/prefabs/mermwatchtower|鱼人堡垒（mermwatchtower）]] | 开启常规放守卫检查跨分片鱼人王。锤击和点燃可直接请求释放，冬季变化与食堂海带盘更新会改补充周期 | 鱼人堡垒、鱼人哨塔、鱼人堡垒刷守卫、鱼人堡垒旗帜、鱼人堡垒冬天、mermwatchtower、mermwatchtower_placer / active |
| [[reference/prefabs/merm-supply-structures|鱼人军械库与工具棚（merm_armory、merm_toolshed）]] | 普通鱼人领工具，鱼人守卫领头盔，补给按两格物料即时扣料，优先可供货的升级设施 | 鱼人军械库、高级鱼人军械库、劣质工具棚、不那么劣质的工具棚、鱼人装备补给、鱼人领头盔、鱼人取工具、merm_armory、merm_armory_upgraded、merm_toolshed、merm_toolshed_upgraded、merm_armory_placer、merm_armory_upgraded_placer、merm_toolshed_placer、merm_toolshed_upgraded_placer / active |
| [[reference/prefabs/offering_pot|食堂海带盘与高级食堂海带盘（offering_pot、offering_pot_upgraded）]] | 普通 4 格、高级 6 格，只收生海带叶。鱼人工艺屋和鱼人堡垒收到 7 世界单位内的盘库存事件后，按已登记最高格数缩短补员。沃特可召集鱼人取叶并招募 | 食堂海带盘、高级食堂海带盘、召集鱼人、海带盘招募鱼人、海带盘加速鱼人补员、offering_pot、offering_pot_upgraded、offering_pot_placer、offering_pot_upgraded_placer / active |
| [[reference/prefabs/stickheads|鱼人头与猪头（mermhead、pighead）]] | 未烧焦的头杆可在满月或成功作祟时苏醒。满月夜完成锤拆额外掉噩梦燃料，烧焦鱼人头返熟小鱼块 | 鱼人头、猪头、鱼人头杆、猪头杆、满月锤鱼人头、满月锤猪头、头杆拆解返料、mermhead、pighead / active |
| [[reference/prefabs/hermithouse|隐士之家与珍珠之家（hermithouse）]] | 五级房逐级交料和换屋。四级接计分，满好感且计分启用后可开放末级施工、茶店与温泉等配方，五级才有四格装饰槽 | 隐士之家、珍珠之家、珍珠修房、隐士之家升级、珍珠装饰分解锁、珍珠房屋装饰槽、hermithouse、hermithouse_construction1、hermithouse_construction2、hermithouse_construction3、hermithouse2 / active |
| [[reference/prefabs/hermithotspring|珍珠的温泉（hermithotspring）]] | 珍珠满好感且计分启用后，首次达 60 分开放工地。完工泉在装饰区蓄水，投入沐浴球才供玩家与珍珠泡澡 | 珍珠的温泉、干涸的温泉、温泉工地、珍珠温泉解锁、温泉蓄水、温泉沐浴球、珍珠温泉泡澡、hermithotspring、hermithotspring_constr、hermithotspring_constr_placer / active |
| [[reference/prefabs/hermitcrab_teashop|珍珠的茶店（hermitcrab_teashop）]] | 珍珠到店才开启茶饮委托。满好感且装饰评分启用后，25 分解锁建店，50／75 分降低茶价。正常完成泡茶时朝最近可见存活玩家方向抛出 | 珍珠的茶店、废弃的茶店、珍珠茶店怎么建、珍珠为什么不来茶店、珍珠茶店装饰分折扣、hermitcrab_teashop、hermitcrab_teashop_placer、hermitcrab_teashop_yule / active |
| [[reference/prefabs/table_winters_feast|冬季盛宴餐桌（table_winters_feast）]] | 冬季盛宴开放初次学习，已学玩家非活动期间仍可建造。放冬宴菜可右键享用，相连桌组共享扣份，只向实际就餐者发增益 | 冬季盛宴餐桌、冬宴餐桌、冬宴菜怎么吃、冬季盛宴餐桌摆放连桌、冬季盛宴餐桌回血回理智、冬宴餐桌节日结束、table_winters_feast、table_winters_feast_placer / active |
| [[reference/prefabs/pirate_flag_pole|月亮码头海盗旗（pirate_flag_pole）]] | 码头布局与海盗船可生成旗杆，海盗袭击和宝藏投递共用船旗生成。锤拆返黑旗和木头 | 月亮码头海盗旗、海盗旗杆、锤海盗旗、怎么获得黑旗、海盗旗蓝图、pirate_flag_pole、pirate_flag_pole_placer / active |
| [[reference/prefabs/cotl_tabernacle|咩咩雕像（cotl_tabernacle_level1、cotl_tabernacle_level2、cotl_tabernacle_level3）]] | 红眼冠换初级蓝图，施工两次升阶。三阶段可添燃料烤食物，三级进入最高火力分段后在熄灭时产木炭 | 低微咩咩雕像、有所改进咩咩雕像、完美无瑕咩咩雕像、羔羊教团雕像、咩咩雕像升级、咩咩雕像木炭、cotl_tabernacle_level1、cotl_tabernacle_level2、cotl_tabernacle_level3、cotl_tabernacle_level1_placer / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
