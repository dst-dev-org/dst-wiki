---
title: "营地与生活设施"
created: "2026-11-21"
updated: 2026-12-12
type: index
tags: [overview]
---

# 营地与生活设施

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/firepit|火坑与吸热火坑（firepit、coldfirepit）]] | 固定四档火源，雨天且无 `rainimmunity` 时，耗料倍率为 1 + 2 × 降雨强度。火坑放热且可烤制，升至第四档后可在耗尽时掉木炭。吸热火坑降温并额外接受硝石 | 火坑、吸热火坑、火坑燃料、火坑烤制、火坑烧木炭、吸热火坑降温、firepit、coldfirepit、firepit_placer、coldfirepit_placer、节庆壁炉、firepit_advent、家用炉灶、firepit_baker / active |
| [[reference/prefabs/dragonflyfurnace|龙鳞火炉（dragonflyfurnace）]] | 持续供热和照明，可手持原料烤制。四格容器的摧毁先删合格内容，再短暂锁箱，水果蛋糕、不可替代物和装有内容的容器受保护 | 龙鳞火炉、龙鳞火炉焚烧、龙鳞火炉摧毁物品、龙鳞火炉取暖、dragonflyfurnace、dragonflyfurnace_placer、saladfurnace / active |
| [[reference/prefabs/nightlight|暗夜灯（nightlight）]] | 噩梦燃料或纯粹恐惧供四档照明，灭火清余料。近处另计负理智，陆上暗夜灯可登记为查理救援选点，余料不是选点门禁 | 暗夜灯、暗夜灯燃料、暗夜灯理智、查理复活点、nightlight、nightlight_placer / active |
| [[reference/prefabs/mushroom_light|蘑菇灯与菌伞灯（mushroom_light、mushroom_light2）]] | 四个单件槽供光，菌伞灯还可装三色孢子并染色。半径按合格槽数。启迪碎片使半径固定 5.5，并暂停直属槽内普通灯芯的自然衰败 | 蘑菇灯、菌伞灯、蘑菇灯灯芯、菌伞灯调色、菌伞灯孢子、蘑菇灯保鲜、mushroom_light、mushroom_light2、mushroom_light_placer、mushroom_light2_placer / active |
| [[reference/prefabs/rainometer|雨量计与温度测量仪（rainometer、winterometer）]] | 雨量计读本分片降水进度，降水类型生效时满格。温度测量仪就地取环境温度，以 0～70 反向映射表盘。未焦时主模拟每秒刷新，建成和受击动画后恢复 | 雨量计、温度测量仪、温度计、雨量计读数、温度仪读数、环境温度表、rainometer、winterometer、rainometer_placer、winterometer_placer / active |
| [[reference/prefabs/lightning_rod|避雷针（lightning_rod）]] | 从拟落点 40 范围参与截雷，先判断原落点挡雷，针位改道后看最终雷型。雷击后有一份可取电荷，未再次受击或取电时第三次天亮放空 | 避雷针、避雷针范围、落雷重定向、避雷针取电、避雷针充电、WX-78 避雷针充电、夜棍取电、lightning_rod、lightning_rod_placer / active |
| [[reference/prefabs/firesuppressor|雪球发射器（firesuppressor）]] | 常开耗料，在 15 单位内选取火、阴燃或需要保护的植物。关机有余料时监视火灾，满足警情才自动开。醒时投雪球，睡眠时延迟直接处理，灭火保护不增加农田湿度 | 雪球发射器、雪球发射机、灭火器、雪球发射器应急模式、雪球发射器燃料、雪球保护植物、firesuppressor、firesuppressor_placer、snowball / active |
| [[reference/prefabs/sentryward|月眼守卫（sentryward）]] | 主模拟自动按本分片玩家轮流揭示守卫位置周边地图，另有跟踪图标。烧焦停止揭图并清代理，拆除取消后续任务 | 月眼守卫、月眼守卫揭图、月眼守卫烧毁、Ocuvigil、sentryward、sentryward_placer / active |
| [[reference/prefabs/punchingbag|拳击袋族（punchingbag、punchingbag_lunar、punchingbag_shadow）]] | 能穿头部或身体装备，非正生命变化的事件量按绝对值取整显示，格挡也可写零。明亮与暗影型带对应阵营标签并压低普通伤害 | 拳击袋、明亮拳击袋、暗影拳击袋、伤害测试、拳击袋穿戴护甲、punchingbag、punchingbag_lunar、punchingbag_shadow / active |
| [[reference/prefabs/mighty_gym|强大健身房（mighty_gym）]] | 建成有两只马铃薯袋，双槽挂重后沃尔夫冈按节拍练体格。总重和普通／完美决定加值，入场配重另决定饥饿倍率 | 强大健身房、古代健身房、健身房配重、沃尔夫冈举重、健身房完美举重、mighty_gym、mighty_gym_placer、mighty_gym_ancient / active |
| [[reference/prefabs/trophyscale_fish|鱼类计重器与农产品秤]] | 两种秤按物品已有重量比较，提交成功收走一件，替换、拆毁或烧尽时按记录恢复展品。鱼秤显示原捕获者。农产品秤收下带 from_plant 标记的正重展品且有提交者时，可触发个人图鉴合照 | 鱼类计重器、农产品秤、奖杯秤、巨型作物称重、巨型作物合照、秤的展品怎么取回、trophyscale_fish、trophyscale_oversizedveggies / active |
| [[reference/prefabs/tent|帐篷与遮阳篷（tent、siestahut）]] | 帐篷按非白天入场，遮阳篷按白天。两者每秒尝试恢复生命和理智，按型扣饥饿并调体温，实际唤醒扣一次耐久 | 帐篷、遮阳篷、帐篷睡觉、遮阳篷降温、tent、siestahut、tent_placer、siestahut_placer / active |
| [[reference/prefabs/wardrobe|衣柜（wardrobe）]] | 独占式玩家外观界面。提交有效差异先写人物皮肤，再进行 20 帧柜内等待。点燃、距离或视线不合、受锤会结束会话 | 衣柜、衣柜换装、共享大衣橱、wardrobe、wardrobe_placer、wardrobe_armoire / active |
| [[reference/prefabs/sewing_mannequin|假人（sewing_mannequin）]] | 假人装手、头、身体三槽实物装备，未阴燃且未燃烧时可按槽尝试与玩家互换。未焦锤击尝试卸装备并跳过 keepondeath，烧尽按普通规则卸物 | 假人、装备假人、假人互换衣服、假人展示装备、sewing_mannequin、sewing_mannequin_placer、sewing_mannequin_an / active |
| [[reference/prefabs/furniture-tables|木石家具桌（木圆桌、木方桌、圆石桌、方石桌）]] | 木工 2／3 制作，各有一个装饰位，摆件作为实体保留，可直接拾回。隐士装饰评分空桌 2、有摆件 5，木桌烧尽会先抛出摆件 | 木石家具桌、木圆桌、木方桌、圆石桌、方石桌、桌面摆放装饰、珍珠桌椅装饰分、wood_table_round、wood_table_square、stone_table_round、stone_table_square / active |
| [[reference/prefabs/endtable|茶几（endtable）]] | 从舞台之手取得蓝图，插花消耗一件输入，发光材料按新鲜度计时。有花记录时末锤或法杖拆解结算腐烂食物。烧尽时若有花，清记录并产灰，后续锤焦桌无花掉落 | 茶几、茶几图纸、茶几插花、茶几照明、茶几枯萎、endtable、endtable_placer / active |
| [[reference/prefabs/homesign|木牌与指路木牌（homesign、arrowsign_post）]] | 两建筑各耗一块木板，建成时可题字，写后经检查显示，文本和作者随组件保存。指路木牌的八朝向可用栅栏击剑旋转，角度另存。烧焦停地图图标并转为一工作量残架 | 木牌、指路木牌、文字招牌、木牌题字、指路木牌旋转、指路木牌朝向存档、homesign、arrowsign_post、arrowsign_panel / active |
| [[reference/prefabs/campfires|营火与吸热营火（campfire、coldfire）]] | 两种临时地火都可在尚有燃料时续燃，下雨且火堆无防雨组件时耗料加快。营火可烤制，曾达第四档时燃料归零掉木炭，否则掉灰。吸热营火降温并可添硝石，燃料归零掉灰。两者随后消失。拐杖糖与幸存者营火改写火焰偏移并重绑已有火焰 | 营火、吸热营火、营火怎么添燃料、营火下雨、营火烤制、营火木炭、吸热营火降温、campfire、coldfire、campfire_placer、coldfire_placer、quagmire_campfire、暴食营火 / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
