---
title: "野生采集物与地貌"
created: "2026-11-21"
updated: 2026-12-12
type: index
tags: [overview]
---

# 野生采集物与地貌

本索引也收录用采集材料按配方制作、摆放的蕨类盆栽与多肉盆栽。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/marble-plants|大理石树与大理石灌木（marbletree、marbleshrub）]] | 大理石树采掘后结算大理石并移除。大理石芽长成灌木，矮、中、高三档循环并重设工作量，中、高档的抽签失败才掉豌豆 | 大理石树、大理石灌木、种大理石、挖大理石豌豆、大理石灌木生长、marbletree、marbleshrub / active |
| [[reference/prefabs/cave-ferns|蕨类植物与枯萎的蕨类（cave_fern、cave_fern_withered）]] | 普通蕨采摘产出蕨叶，枯萎蕨产出采下的草。两者正常采完移除原株，10 秒计时不会使它们恢复 | 蕨类植物、枯萎的蕨类、洞穴蕨、摘蕨叶、枯萎的蕨类掉落、cave_fern、cave_fern_withered / active |
| [[reference/prefabs/reeds|芦苇（reeds）]] | 采摘留株，按本地计时补长且冬季暂停，已有成熟株仍可采。整株移除后另排世界再生，默认只在春季推进 | 芦苇、芦苇采摘、芦苇再生、芦苇春季再生、芦苇冬季、挖芦苇、reeds / active |
| [[reference/prefabs/leafpile|落叶堆（leafpile）]] | 万圣夜与秋季同时满足时启用生成，更新读取启用标志。管理器冬季跳过衰减。扫除整堆先选恶作剧、奖励或碎屑，抽数随尺寸变化。烧尽将抽出的每项换成灰烬 | 落叶堆、扫落叶堆、落叶堆掉落、落叶堆灰烬、leafpile / active |
| [[reference/prefabs/potted-plants|蕨类盆栽与多肉盆栽（pottedfern、succulent_potted）]] | 两条配方都需科学科技 2 级，外形与放置预览各异。普通锤拆返两类原料各一件，珍珠装饰区两种都可计入盆栽类别。另收蕨类与多肉 11 个皮肤 | 蕨类盆栽、多肉盆栽、盆栽配方、盆栽拆除、珍珠盆栽装饰、pottedfern、pottedfern_placer、succulent_potted、succulent_potted_placer / active |
| [[reference/prefabs/tumbleweed|风滚草（tumbleweed）]] | 地表生成器补库存再放出，读档会尝试释放已恢复库存。本体预抽三项，采集在原地结算，万圣夜拾取时可加装饰，烧尽后生成灰烬 | 风滚草、捡风滚草、风滚草刷新、风滚草掉落、风滚草万圣夜装饰、tumbleweed、风滚草生成器、tumbleweedspawner / active |
| [[reference/prefabs/world-rocks|岩石、月光玻璃与石化树]] | 地表陨石雨和月亮虹吸器都生成流星，流星在有效地面结算掉落，可疑的岩石挖完另生天体宝球。岩石按矿表结算，石化树按尺寸改工作量和掉落。玄武岩及玄武岩柱是静态障碍，覆盖后可另清月雹积层 | 岩石、巨砾、硝石岩、金脉岩石、无燧石岩、可疑的岩石、陨石天体宝球、月光玻璃、月光玻璃矿、石化树、挖岩石掉落、玄武岩、玄武岩柱、玄武岩能挖吗、rock1、rock2、rock_flintless、rock_moon、rock_moon_shell、moonglass_rock、rock_petrified_tree、basalt、basalt_pillar、陨石生成器、地表流星雨、meteorspawner、shadowmeteor、流星 / active |
| [[reference/prefabs/stalagmites|石笋族（stalagmite、stalagmite_tall）]] | 普通和高形三种规格分别挂接 6／4／2 点工作量与掉落表。采掘损伤动画不换表，挖尽时每张表有一条基础 10% 化石碎片项 | 石笋、高石笋、挖石笋、石笋掉落、挖化石碎片、stalagmite、stalagmite_tall / active |
| [[reference/prefabs/cave-rock-obstacles|喷气孔与块状废墟（cave_vent_rock、ruins_cavein_obstacle）]] | 喷气孔可采掘，房间可预设工作量和掉落。活动暗影裂隙使它转入瘴气模式。块状废墟由远古守护者触发，合格落地后按目标类型处理并留下可挖障碍 | 喷气孔、喷气孔瘴气、挖喷气孔、块状废墟、远古守护者落石、遗迹落石障碍、cave_vent_rock、ruins_cavein_obstacle / active |
| [[reference/prefabs/cave_hole|遗迹地洞（cave_hole）]] | 遗迹地洞按条件补出加权物品，读档恢复物品关联。玩家持续停留才经历预警和击退尝试，离开最后一个计数地洞可取消待触发阶段 | 遗迹地洞、遗迹地洞掉落、地洞击退、cave_hole / active |
| [[reference/prefabs/cave-pillars|洞穴石柱与钟乳柱]] | 洞穴石柱经房间或布局放置，普通石柱和钟乳柱也随旧档补建布放。三种月光玻璃钟乳柱由洞穴房间加权布点，普通和月光玻璃钟乳柱均走 NOBLOCK。遗迹柱参与远古守护者撞击停顿及地震回调 | 洞穴石柱、洞穴钟乳柱、月光玻璃钟乳柱、洞穴石柱碰撞、石柱怎么挖、遗迹柱、远古守护者撞柱、pillar_algae、pillar_cave、pillar_cave_flintless、pillar_cave_rock、pillar_ruins、pillar_stalactite、moonglass_stalactite1、moonglass_stalactite2、moonglass_stalactite3 / active |
| [[reference/prefabs/cavein_boulder|岩石（cavein_boulder）]] | 洞穴地震落石及地图放置。地震撞击先结算；若落地时有距落点严格小于 1 单位的可见玩家，岩石碎裂移除，可见幽灵也计入。成阵用五块既有合格岩石，中心抬高时禁拾取和正常采掘，散石可搬运或采掘。巨石哑铃换肤时改地面符号，举起时覆盖身体符号。成阵可能重套默认岩石符号 | cavein_boulder、岩石、洞穴落石岩石、洞穴落石成阵、落石石阵 / active |
| [[reference/prefabs/shell_cluster|贝壳堆（shell_cluster）]] | 隐士岛重物，可搬运、沉海打捞或采掘。挖尽 3 点工作量保底给三音阶贝壳钟各一，额外各按可受幸运修正的基础 50% 单独判定 | shell_cluster、贝壳堆、贝壳簇、隐士岛贝壳堆、贝壳钟怎么挖、打捞贝壳堆 / active |
| [[reference/prefabs/antlion-terrain-hazards|蚁狮地陷、沙堡与沙刺（antlion_sinkhole、sandblock、sandspike）]] | 地陷选址后三段塌陷并按类结算，完整坑触发条件慢行并按计时修复。沙堡和沙刺各自生成，出土结算后形成短时障碍，成功点燃改走玻璃化 | 蚁狮地陷、坑、地陷修复、沙堡、沙刺、沙刺玻璃化、antlion_sinkhole、sandblock、sandspike / active |
| [[reference/prefabs/lava-pond-hazards|岩浆池与岩浆池岩石（lava_pond、lava_pond_rock）]] | 岩浆池分别处理合格目标的接触点燃、范围火伤与持物烤制。池边可检视岩石按保存的造型与位置重建 | 岩浆池、岩浆池岩石、龙蝇岩浆池、岩浆池点燃、岩浆池火伤、岩浆池烤制、lava_pond、lava_pond_rock、lava_pond_rock2、lava_pond_rock3、lava_pond_rock4、lava_pond_rock5、lava_pond_rock6、lava_pond_rock7 / active |
| [[reference/prefabs/rock-light-and-lavalight|熔岩坑与喷发火光（rock_light、lavalight）]] | 已实例化的熔岩坑按采矿工作量切档，达到喷发门槛生成独立火光与热源。地图与场景 Lua 以注册名检索无放置命中 | 熔岩坑、熔岩坑喷发火光、熔岩坑采矿、喷发热源、rock_light、lavalight / active |

返回 [[index/reference/prefabs/landmark-index|地标与世界物件]]。
