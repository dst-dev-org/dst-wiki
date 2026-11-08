---
title: "功能结构部署包（暂行索引）"
created: "2026-11-19"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 功能结构部署包（暂行索引）

7 页、30 个注册，覆盖锻造、圣殿施工、皮弗娄牛换装、冰眼降温、恶液储存和地图投递。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/lunar-forge|辉煌铁匠铺（lunar_forge）]] | 套装由天体科技 3 级制作，部署后提供月亮锻造科技 2 级。制作站页签按标签筛选，普通锤毁返月岩 3、月亮碎片 3、纯粹辉煌 1 | 辉煌铁匠铺套装、月亮锻造台、`lunar_forge_kit` / active |
| [[reference/prefabs/shadow-forge|暗影术基座（shadow_forge）]] | 套装由远古科技 4 级制作，部署后提供暗影锻造科技 2 级。普通锤毁返噩梦燃料 3、绝望石 1、纯粹恐惧 1 | 暗影术基座套装、暗影锻造台、`shadow_forge_kit` / active |
| [[reference/prefabs/vault-pillar-guard|远古戍卫塔与部署套装]] | 圣殿锻台制作套装。圣殿虚室外通过部署判定后施工，基址在完工动画结束且仍满料时替换成休眠塔。满料基址读档只恢复施工料和外观。玩家造休眠塔可由脉冲或满火花柜唤醒，试炼守卫按跟踪位置掉零件 | 远古戍卫塔、戍卫塔套装、戍卫塔基址、远古之塔、`vault_pillar_guard_constr_plans` / active |
| [[reference/prefabs/beefalo-groomer|皮弗娄牛美妆台（beefalo_groomer）]] | 炼金引擎科技可直接建台，旧套装仍可布置；牛实际拴上且毛量达标后开放换装，提交校验服装差异 | 皮弗娄牛美妆台、美妆台套装、拴牛换装、beefalo_groomer / active |
| [[reference/prefabs/deerclops-sentryward|冰眼结晶器（deerclopseyeball_sentryward）]] | 收存眼球时覆温半径 35、环境温度 −10，近身冰圈单独作用，定期尝试生成小冰川；正常取回眼球时关闭这些效果 | 冰眼结晶器套装、局部降温、眼球降温设施、小冰川、deerclopseyeball_sentryward / active |
| [[reference/prefabs/gelblob-storage|恶液储存箱（gelblob_storage）]] | 单个持物位可加同种可兼容堆叠，入箱暂停腐烂，整叠取出按原状态恢复；制作套件按实耗恶液罐回收空瓶 | 恶液储存箱套件、单叠保鲜、食物保鲜、gelblob_storage / active |
| [[reference/prefabs/wx78-delivery-drone|便携储存单元（wx78_drone_delivery）]] | 三格与六格部署箱，非空且满足对应技能等条件才可打开选点投递；落地后恢复交互，锤击先卸货再返同型套件，两款配送外观覆盖两档部署箱和套件，部署与回收传递同型皮肤 | 便携储存单元、地图投递、运输无人机、wx78_drone_delivery_small、wx78_drone_delivery、便携储存单元皮肤、暗黑配送无人机、洛可可信使机 / active |
| [[reference/prefabs/eyeturret|眼睛炮塔（eyeturret、eyeturret_item）]] | 远古配方制作物品态，部署成功才换成发射眼弹的世界炮塔并挂底座；普通死亡掉铥矿与碎片，绿色法杖按映射返眼球、角和铥矿。精巧炮塔物品、预览与底座 | 眼睛炮塔、眼塔、eyeturret、eyeturret_item、眼睛炮塔拆解 / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
