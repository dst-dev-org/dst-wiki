---
title: "植株、树木与移植件（暂行索引）"
created: "2026-11-14"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 植株、树木与移植件（暂行索引）

植株、树木与移植件 11 页：桦栗果与石果、移植草丛与浆果丛、农田植株、桦栗树与巨石枝、公牛海带、仙人掌、花与苔藓藤。另有 4 页，覆盖库存蜡封移栽件、可移植地面株、农田植株与杂草、树木与幼苗。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/acorn|桦栗果、巨石枝种子与两种树苗]] | 桦栗果 9.375／1／0、20 天，烤制改 SEEDS+ROUGHAGE 与 6 天。PLANT 拒硬地，巨石枝种子的 CUSTOM 不查 GROUND_HARD。两种树苗分别用 225±75／1200±300 秒，非燃烧时挖苗掉树枝。巨石枝树苗可由部署、成树扩散或兼容补生生成，长成两种短树之一，读档按保存的 grow 计时恢复。种子另有对应掉落 | 桦栗果、烤桦栗果、巨石枝种子、acorn_sapling、桦栗树树苗、桦栗树苗挖取、tree_rock_sapling、巨石枝树苗 / active |
| [[reference/prefabs/rock-avocado-fruit|石果与多肉植物（含落地石果苗）]] | 石果丛四阶段、外壳逐次采掘 65%／1%／34%。发芽石果有独立放置预览，实际种下生成苗，1500 秒后播成长动画并换丛，挖苗返还发芽石果。多肉地面态不可入栏，物品态可堆叠 40 和干制 | 成熟石果、熟石果、发芽的石果、rock_avocado_fruit_sprout_placer、rock_avocado_fruit_sprout_sapling、石果树苗、多肉植物 / active |
| [[reference/prefabs/grass-saplings|草丛、枯竭草与树苗的移植件]] | 草与树苗的挖起、PLANT 回种和再生；depleted_grass 构造即枯竭，可作为关卡草刷点替换，运行期补草视其为已有匹配；挖出再种生成普通草 | 草丛、枯竭草、depleted_grass、树苗、月树苗、移植件 / active |
| [[reference/prefabs/berry-bushes|浆果丛与香蕉丛的移植件（四种植株与八个挖出件）]] | 再生 3／9 天＋每轮 0.5＋0~2 天随机、春季 ×0.75；轮次只移植后递减、野生丛采不空；冬季暂停 `pickable` 非 `growable`、出冬未必春季；施肥只对枯死丛，枯萎或枯死挖起只给两把树枝；回种后 `MakeBarren` 需施肥；香蕉丛四段生长与读档 `ForceWither`。普通浆果丛挖起与回种传递皮肤 | 浆果丛、多汁浆果丛、香蕉丛、移植浆果丛 / active |
| [[reference/prefabs/farm-plants|农田植株（15 个 farm_plant_〈作物〉注册）]] | 六阶段与三段时长按压力点数插值、七类压力四个检查点（≤1／≤6／≤11 分档）、**巨型是最终压力 NONE 的确定判定而非掷骰**、好季节减半只管三段成长期、`long_life` 只乘成熟期、收获四档掉落与腐烂分支、随机株两段且抽到作物才置 no_oversized | 农田植株、作物植株、胡萝卜植株、南瓜植株、种下的种子 / active |
| [[reference/prefabs/lightflier-flower|光虫花（lightflier_flower）]] | 洞穴实体显示荧光花，采摘、照明计时或点燃可放出球状光虫。花可召回巢外光虫；采摘后的株内再生与整株移除后的世界补种各有设置 | lightflier_flower、光虫花、荧光花、球茎花、球状光虫的花 / active |
| [[reference/prefabs/deciduous-trees|桦栗树与怪物树根刺]] | 桦栗树的生长、换叶、砍伐、烧毁与树桩；怪物树按攻击条件发出根刺，移动后以根刺位置结算半径 3.7、基础伤害 30 的范围攻击 | 桦栗树、毒桦栗树、桦栗树怪、deciduous_root、桦栗树根刺 / active |
| [[reference/prefabs/tree-rocks|巨石枝（tree_rock 系列七注册）]] | build 与阶段双随机后统一名字；砍倒先换采掘组件、碰撞体暂缓切换（变石块后可采掘 6 次、记住进度），只给 1 根树枝＋最多 5 件按地形拓扑抽表的藤蔓；种子在正常采掘与崩落两套表里都出现；8 天再生且 skipCanPlantCheck 只跳硬地；砸击 200／100；烧完同样变石块；作祟不推进工作 | 巨石枝、巨石枝树 / active |
| [[reference/prefabs/bullkelp-plant|公牛海带与水下的叶片与冲岸根（bullkelp_plant、bullkelp_plant_leaves、bullkelp_beachedroot）]] | 3 天再生；被推上岸先过摘叶三道门禁（失败不掉叶）再原位换茎、不生成冲岸根；水下叶片为 DECOR 子实体、persists=false；冲岸根拾取或入包先移除原件，拿到接收容器才生成叶＋茎并继承湿度 | 公牛海带、海带丛、冲岸海带、海带叶片 / active |
| [[reference/prefabs/cactus|仙人掌（cactus、oasis_cactus）]] | 同工厂两注册、绿洲种改走名字覆盖；4 天再生；采摘刺 6 点且挡三类目标（无 combat、刺抗装备、暗影仆从）；花只在夏季由再生与唤醒置真、摘下追加给采摘者；无 workable 不可铲除移植；20 天世界再生与季节倍率 | 仙人掌、绿洲仙人掌、沙漠仙人掌 / active |
| [[reference/prefabs/flowers|花、邪恶花、荧光花与枯萎的花（flower 族十一注册）]] | 采摘即整株消失、1% 抽玫瑰变体、作祟 50% 转邪恶花；枯萎的花唯一来源是洞穴白天缺光；荧光花单／双／三株与枯萎版各有产光半径、产量与再生倍率，枯萎版产物是 spoiled_food；园艺再生要「不下雨且地面仍湿」；玫瑰与种下的花同工厂返回 | 花、花丛、邪恶花、荧光花、枯萎的花、玫瑰 / active |
| [[reference/prefabs/oceanvine|苔藓藤条、补丁与装饰藤]] | 可采藤的无花果 2.5 天再生，燃烧 2 秒内可扑灭，烧毁留 1 份灰。撞树补藤要求现存藤数严格小于随机阈值 4 或 5；补丁在本构建无已知生成入口。装饰藤由 Waterlogged 海上布局布点，不能采摘或检查 | 苔藓藤条、苔藓藤、藤条、Mossy Vine、装饰藤、oceanvine、oceanvine_patch、oceanvine_deco / active |
| [[reference/prefabs/waxed-plant-transplants|蜡封移栽件（十种 dug_*_waxed）]] | 本页十种蜡封植株正常挖起会掉出对应库存件，不可堆叠。复用普通放置器，PLANT 基础间距按品种为 1 或 2，成功部署后恢复对应蜡封地面实体的阶段外观。列库存到地面的注册表与喷蜡、挖起和复种的共用条件。蜡封浆果丛库存皮肤与回种 | 蜡封移栽件、挖起的蜡封株、蜡封植物怎么移植、被吓得一动不动 浆果丛 / active |
| [[reference/prefabs/waxed-transplanted-plants|可移植的地面蜡封植株（十种世界态）]] | 十种喷蜡后的地面形态按原株阶段配置外观，工作量 1 的 DIG 正常完成后掉出一一对应的蜡封移栽件，复种恢复相应阶段。列草和树苗的实显、浆果遮蔽、香蕉与石果的阶段区别及皮肤接线。普通浆果丛蜡封地面皮肤 | 地面蜡封植株、可挖回的蜡封植株、蜡封草、地面蜡封树苗、蜡封浆果丛 / active |
| [[reference/prefabs/waxed-farm-plants|蜡封农田植株与杂草]] | 15 种农田植株、4 种杂草，喷蜡后按原株阶段选外观，直接使用种属名，随机种子保留播种坑样式；19 种均用 1 点 DIG 清除并淡出，无对应库存件 | 蜡封农田植株、打蜡作物植株、蜡封杂草、未识别种子喷蜡 / active |
| [[reference/prefabs/waxed-trees-and-saplings|蜡封树木、大理石灌木与树苗]] | 防腐喷雾生成 15 种地面形态，固定树高、叶色、石形或海树芽态。大理石灌木采掘，幼苗及带桩态标记的树桩挖掘，蜡封疙瘩树桩仍砍伐。完成工作后淡出，海树读档重建根影和波纹 | 蜡封树木、蜡封幼苗、打蜡树桩、蜡封疙瘩树、蜡封树苗能挖回吗、蜡封大理石灌木 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
