---
title: "农业、栽种与地皮（暂行索引）"
created: "2026-11-10"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 农业、栽种与地皮（暂行索引）

8 页，60 个物品注册＋10 个放置器（turfs 40 个物品注册；其余 7 页 20 个物品注册＋10 个放置器）；另有便便桶 `fertilizer`（同页第五件，不计入上述 60 个注册）。植物另有 5 页，现表 13 页。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/fertilizer-materials|基础肥料五件（堆肥、鸟粪、粪肥、嗡嗡肥料、便便桶）]] | 五件共用农田土壤部署门禁（三养分按格夹 0–100）与扑灭阴燃，作祟都只弹飞；四件另有 45 秒燃料链（quagmire 仅鸟粪／粪肥摘除取用回调但燃料值仍在；FX 缺失时堆肥／粪肥／嗡嗡肥料退回取用者坐标，鸟粪始终取用者坐标），差异为 300／450／300／300 秒与 0-24-0／0-0-16／0-0-8／12-12-12、鸟粪存档缩放与嗡嗡肥料制作二阶、部署后三阶另给三类各 8。便便桶按 10 次 finiteuses 计耗（部署／扑灭各扣 1）、不可堆叠、不可燃、无燃料链；配方 poop×3＋boneshard×2＋log×4（科学二），另生成 fertilizer_blueprint；来源含堆肥桶、牛／小牛／考拉象／猴子、蝙蝠族、鸟笼喂食（仅普通鸟无对应种子分支）与沃特技能配方 | 堆肥、鸟粪、粪肥、嗡嗡肥料、便便桶、施肥 / active |
| [[reference/prefabs/treegrowthsolution|树果酱（treegrowthsolution）]] | 四类用途／五个动作入口（催长、农田 DEPLOY、旧 FERTILIZE、补漏、直修）；三处主扣件＋一处兜底：对树 ADVANCE_TREE_GROWTH（挡 monster／fire／stump／leif／no_force_grow）、农田部署 +8／+32／+8、船漏补丁走 repaired_treegrowth（两次 animover 自删、不设到期）、WOOD 材质 20 点直修；不可燃无燃料；配方 fig×2＋glommerfuel×1 | 树果酱、树生长溶液 / active |
| [[reference/prefabs/tree-seeds|可种植的树种与四种地面苗]] | addcone 三注册与独立 marblebean。四件均查 PLANT 门禁（陆地非硬地、间距 2、禁建带与 IsDeployable）、四个放置器，堆叠 40。三个 addcone 15 秒燃料／7.5 秒燃尽，大理石豌豆无 fuel／burnable，棕榈松果树鳞片不可种。树苗 225±75 秒长成对应成树。大理石芽挖回豌豆，另三种苗挖取给树枝。种源含树、浣猫、托儿所与传送门 | 松果、多枝树种、棕榈松果树芽、大理石豌豆、种树、常青树苗、多枝树苗、棕榈松果树苗、大理石芽、pinecone_sapling、twiggy_nut_sapling、palmcone_sapling、marblebean_sapling / active |
| [[reference/prefabs/special-tree-planting|活树根种植与树精召唤（livingtree_root、leif_idol；附 lunar_seed）]] | 只有活树根能种（PLANT→livingtree_sapling→livingtree_halloween，挖苗时机决定回根／回活木）；树精雕像靠伍迪技能，烧毁按每件 2 的上限（2×当时堆叠）、当燃料固定 2 个上限；最多预约 N 棵，常青树变树精、桦栗树延迟怪物化；候选不足只耗尽遍历并返回剩余额度；天体珠宝无 deployable，戴满珠宝帽且宠物槽未满时用地面充能月玻璃（3 件） | 完全正常的树、树精守卫雕像、天体珠宝、活树根 / active |
| [[reference/prefabs/plant-spawners|可放置的植物与巢卵（lureplantbulb、spidereggsack）]] | 食人花种子放下后 960 秒才尝试出芽；蜘蛛卵固定生成一级蜘蛛巢，二、三级注册指定初始阶段，存档以 spiderden 记录注册名、另存 growable 阶段，阶段 4 读档重走女王门禁；船上停成长与补员。世纪之花与球茎的皮肤传递 | 食人花种子、蜘蛛卵、食人花、蜘蛛巢、spiderden_2、spiderden_3 / active |
| [[reference/prefabs/plantables-remaining|尖刺灌木、石果灌木丛与猴尾草的移栽件]] | 三件的 PLANT 间距、挖起产物与回种回调；龙蝇竞技场预置焦黑尖刺灌木，触摸延时掉灰并消散 | 尖刺灌木、焦黑尖刺灌木、burnt_marsh_bush、石果灌木丛、猴尾草、移植灌木 / active |
| [[reference/prefabs/turfs|地皮物品（turf_*，本版 40 个注册）]] | 40 条注册与地块键、TURF 模式＋gridplacer、只能铺在 DIRT（不做间距检查）、SetTile 后无条件扣件、Lua 不核实地块实际变化；堆叠 20／燃料 7.5／可燃 15／molebait；40 条同名配方＋沃特别名与天体 nounlock；叉子挖起来源 | 地皮、草皮、铺地皮、森林地皮、卵石路、棋盘地板 / active |
| [[reference/prefabs/waterplant-planter|海芽插穗（waterplant_planter）]] | upgrader（WATERPLANT）材料：升级海蚀柱／水草岩→原位海芽＋爆裂 FX；满月状态变化时，已满产且无待执行任务才预约；满月时长满也可预约（同样防重）；执行与读档重排不查月相；2 天重生后才产藤壶；无 deployable；唯一来源是击杀海草（燃尽回调不产） | 海芽插穗、海芽、在石柱上种植海草、barnacle_root / active |
| [[reference/prefabs/farm-plow|耕地机（farm_plow、farm_plow_item）]] | 三注册：本体钻孔 15 秒，期间生成并绑定 farm_soil。成功换地后抽点 2～4 次，采纳的杂物落点可先使附近土堆塌陷或破土；成功或失败收尾均解绑仍绑定的土堆，只有无 NOBLOCK 的恢复可点。提前锤拆使仍绑定的土堆塌陷。部署包 CUSTOM 按格门禁（标签豁免）、4 次且末次无返还，放置器预览 tile_outline；含部署三件套共享规则 | 耕地机、Garden Digamajig、犁地机、部署包、翻地 / active |
| [[reference/prefabs/farm-soil|耕种土堆与农田杂物（farm_soil、farm_soil_debris）]] | 锄地或钻孔产土堆，采挖农田作物或杂草可留破土。犁地成功的杂物落点可先使土堆塌陷或破土，收尾解绑仍绑定的土堆；提前锤拆或读档缺少已记录的耕地机引用也可触发塌陷。成功犁地和成熟犁地草可产农田杂物，挖除后按运气掷掉落，计入附近作物的 killjoys 压力候选 | 耕种土堆、农田杂物、农田碎屑、破土、锄地土堆、犁地草产生杂物、farm_soil、farm_soil_debris / active |
| [[reference/prefabs/nutrients-overlay|农田湿度覆盖层与养分标记（nutrients_overlay、nutrients_overlay_visual）]] | 农田管理器保存按格养分和水分，入田及读档缺层时新建覆盖层，离田移除。覆盖层同步三养分等级并更新湿度动画，非专服生成本地养分标记，读档水分仍相等时跳过湿度动画更新 | 农田湿度覆盖层、农田肥力显示、土壤养分标记、农田水分动画、养分视野、nutrients_overlay、nutrients_overlay_visual / active |
| [[reference/prefabs/legacy-farm-plots|旧式农场（基础农场、改良农场与放置预览）]] | 旧档实体分组补名、调试基地实生、两种本地放置预览。两农场各有一处种植点，肥力分别 20／30 轮。查烧毁清株、普通／烧焦锤拆和拆解魔杖返料 | slow_farmplot、fast_farmplot、slow_farmplot_placer、fast_farmplot_placer、基础农场、改良农场、旧农场读档、旧农场放置预览、旧农场拆解 / active |
| [[reference/prefabs/farm-decor|旧农场装饰（farm_decor 的 15 个注册）]] | 基础与改良农场在非专服端按档生成普通或烧毁装饰，放置预览复用普通布局。本体载入时按保存的烧毁状态重建。signright 已注册并列入依赖表，装饰表只在未注册的一档农场对应的普通布局中选用它，原版运行时生成入口待证 | 旧农场装饰、基础农场装饰、改良农场装饰、农场烧毁装饰、旧农场放置预览装饰、farm_decor、signright / active |
| [[reference/prefabs/legacy-farm-plants|旧式农作物与野生作物]] | 旧农场播种生成 plant_normal 并保存子株。野生作物有成熟腐烂计时与保鲜结算，原版活生成入口待核。查成熟、枯萎、挖起、收获和烧尽 | plant_normal、plant_normal_ground、农作物、野生作物、旧农场播种、旧作物生长、旧作物腐烂 / active |
| [[reference/prefabs/domestic-plant-herd|栽培植物群节点（domesticplantherd）]] | 现代农作物与符合条件的移栽植株经 herdmember 建群。森林世界登记节点，亮茄植物潮先按群评分，再从所选群成员筛本波目标 | domesticplantherd、栽培植物群、亮茄植物潮选目标、农作物入群、移栽植物入群 / active |
| [[reference/prefabs/cave-banana-living-marsh-trees|洞穴香蕉树、完全正常的树与针刺树]] | 洞穴香蕉树冬季暂停补果，砍倒换桩、烧尽换焦干；完全正常的树普通砍挖共得 3 活木头，万圣夜初始化可换成熟活动树；针刺树焦干保留树枝及 20% 木头，另掉 1 木炭并掷 40% 追加 | 洞穴香蕉树、洞穴香蕉树桩、洞穴香蕉树焦干、完全正常的树、针刺树、沼泽树、树木砍伐 / active |
| [[reference/prefabs/coastal-trees-and-roots|浮木、疙瘩树、棕榈松果树与大树根]] | 活浮木按大小给 2／4 浮木桩，大桩挖除再给 1；疙瘩树按实际阶段给 1／2／3 木头，完成高树四次树果酱冷却可换成高出平均值的树干；棕榈在大型阶段砍倒才给树芽与鳞片；大树根用砍伐或船撞结算浮木桩，额外浮木桩与树枝各按基础 30% 抽取 | 浮木、疙瘩树、棕榈松果树、大树根、船撞树根 / active |
| [[reference/prefabs/mushroom-trees|蘑菇树、月亮蘑菇树与蛛网蓝蘑菇树]] | 绿春、红夏、蓝冬开花喷孢子，砍倒在原实体留桩；月亮树未砍倒的一击启动喷发；蛛网蓝蘑菇树砍击触发附近蛛巢调查，倒地掉木头和 1–3 蜘蛛丝后删除 | 蘑菇树、绿蘑菇树、红蘑菇树、蓝蘑菇树、月亮蘑菇树、蛛网蓝蘑菇树、蘑菇树桩 / active |
| [[reference/prefabs/mushroom-sprouts|孢子帽与悲惨的孢子帽（mushroomsprout、mushroomsprout_dark）]] | 两种毒菌蟾蜍引导时尝试生成，按登记链接数计级，冰冻／解冻期间仍广播等级，首领属性待离开相应状态后重算。普通和悲惨型的初始砍伐工作量为 10 和 14，砍倒解除已有链接，仍可保存的孢子帽焚尽时生成孢子云 | 孢子帽、悲惨的孢子帽、毒菌蟾蜍孢子帽、蘑菇芽、孢子帽烧毁产物 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
