---
title: "锅料理与调味变体（暂行索引）"
created: "2026-11-19"
updated: "2026-11-20"
type: index
tags: [overview]
---

# 锅料理与调味变体（暂行索引）

收录 12 道日常肉菜及 48 个调味变体，13 道鱼鲜与藤壶料理及 52 个调味变体，12 道农作物料理及 48 个调味变体，12 道水果、点心与饮品及 48 个调味变体，11 道特殊食材、蛋食与特殊配方及 44 个调味变体，8 个效果与例外料理的基础键及 32 个调味变体。共用入口见 [[reference/prefabs/crockpot-everyday-meats#锅料理共用工厂|料理工厂]]、[[reference/prefabs/crockpot-everyday-meats#锅料理新鲜度与保质|新鲜度与保质]]、[[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|调味变体]]。

便携烹饪锅的专属食谱见 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/crockpot-everyday-meats|肉丸与炖肉汤（meatballs、bonestew）]] | 两菜均为肉类食物，承载锅料理工厂、保质与调味公共规则。无不可食值时，肉丸有肉即可进候选，炖肉汤另需肉值至少 3 且优先级更高 | 肉丸、炖肉汤、锅料理公共工厂、调味料理保质 / active |
| [[reference/prefabs/crockpot-eggs-and-dumplings|波兰水饺与培根煎蛋（perogies、baconeggs）]] | 水饺需蛋、肉、至少 0.5 菜值且无不可食值；煎蛋蛋值和肉值均大于 1 且无菜标签。基础保质均 20 日，威尔逊的煎蛋偏好覆盖四种调味变体 | 波兰水饺、培根煎蛋、威尔逊煎蛋偏好 / active |
| [[reference/prefabs/crockpot-honey-meats|蜜汁卤肉与蜜汁火腿（honeynuggets、honeyham）]] | 实际蜂蜜、肉类值且无不可食值，两道以 1.5 肉类值分流，等号归卤肉。两者都具 `honeyed`，基础保质 15 日，火腿自带腹内升温配置 | 蜜汁卤肉、蜜汁火腿、蜂蜜肉菜、honeyed、honeynuggets、honeyham / active |
| [[reference/prefabs/crockpot-skewers-and-poultry|肉串与火鸡正餐（kabobs、turkeydinner）]] | 肉串查树枝名及不可食、怪物值上限。正餐查至少两份生鸟腿、总肉类值大于 1，以及果蔬条件。两菜均有腹内升温配置，正餐的薇格弗德偏好也匹配调味版 | 肉串、火鸡正餐、树枝入锅、生鸟腿、kabobs、turkeydinner / active |
| [[reference/prefabs/crockpot-frog-dishes|蛙腿三明治与无花果蛙腿三明治（frogglebunwich、frognewton）]] | 两道菜都接受生熟蛙腿。普通版查蔬菜值 ≥0.5，无花果版查生熟无花果的精确键。两者优先级均为 1，可能同为候选。无花果版另有腹内升温，受食物冷却影响 | 蛙腿三明治、无花果蛙腿三明治、蛙腿配方优先级 / active |
| [[reference/prefabs/crockpot-rabbit-and-monster-meats|炖兔子与怪物千层饼（bunnystew、monsterlasagna）]] | 炖兔子查肉值项存在且 <1、冷冻值 ≥2；千层饼查怪物值 ≥2，便携锅内被同判定的怪物鞑靼抢占。两道菜都排除不可食值项，强健胃会跳过千层饼的负生命和负理智 | 炖兔子、炖兔肉、怪物千层饼、冷冻值、怪物值 / active |
| [[reference/prefabs/crockpot-fishsticks-and-tacos|炸鱼排与鱼肉玉米卷（fishsticks、fishtacos）]] | 两菜查鱼类值，优先级均为 10。炸鱼排另查树枝与不可食上限，鱼肉玉米卷另查玉米、爆米花或两种指定海鱼物品键 | 炸鱼排、鱼肉玉米卷、鱼类值、爆米花鱼入锅、玉米鳕鱼入锅 / active |
| [[reference/prefabs/crockpot-eel-and-ceviche|鳗鱼料理与酸橘汁腌鱼（unagi、ceviche）]] | 鳗鱼料理查鳗鱼与苔藓或海带确切键。酸橘汁腌鱼查至少 2 点鱼类值及冻结项，排除不可食与蛋，辣味也保留腹内降温 | 鳗鱼料理、酸橘汁腌鱼、冻结值、冰鲷鱼入锅 / active |
| [[reference/prefabs/crockpot-seafood-roll-and-gumbo|加州卷与海鲜浓汤（californiaroll、seafoodgumbo）]] | 加州卷查三种海带叶名称合计恰好两份、鱼类值至少 1，优先级 20。海鲜浓汤查鱼类值严格大于 2，优先级 10。两菜基础保质 10 日 | 加州卷、海鲜浓汤、海带份数、鱼类值 / active |
| [[reference/prefabs/crockpot-surf-and-turf|海鲜牛排（surfnturf）]] | 肉类值至少 2.5、鱼类值至少 1.5，排除冷冻值项，优先级 30。薇克巴顿的饥饿偏好覆盖调味变体 | 海鲜牛排、肉鱼双标签、冷冻值、薇克巴顿食物偏好 / active |
| [[reference/prefabs/crockpot-lobster-dishes|龙虾汤与龙虾正餐（lobsterbisque、lobsterdinner）]] | 两菜都点名普通龙虾陆态。汤需冷冻值项，正餐需实际黄油、肉类和鱼类值各至少 1 且无冷冻值项；麦斯威尔的正餐偏好覆盖调味变体 | 龙虾汤、龙虾正餐、活龙虾入锅、黄油配方、冷冻值 / active |
| [[reference/prefabs/crockpot-barnacle-pita-and-sushi|藤壶皮塔饼与藤壶握寿司（barnaclepita、barnaclesushi）]] | 两菜查生熟藤壶。皮塔饼要菜值 ≥0.5，握寿司要生熟海带名和蛋值 ≥1，二者同中时握寿司优先 | 藤壶皮塔饼、藤壶握寿司、藤壶海带料理 / active |
| [[reference/prefabs/crockpot-barnacle-pasta-and-stuffed-fish|藤壶中细面与酿鱼头（barnaclinguine、barnaclestuffedfishhead）]] | 中细面合计生熟藤壶 ≥2、菜值 ≥2。酿鱼头查藤壶键与总鱼值 ≥1.25，藤壶每份计 0.25 鱼值。两菜基础饥饿收益均为 75 | 藤壶中细面、酿鱼头、藤壶鱼值门槛 / active |
| [[reference/prefabs/crockpot-ratatouille-and-eggplant|蔬菜杂烩与酿茄子（ratatouille、stuffedeggplant）]] | 杂烩查至少 0.5 点蔬菜值并排除肉与不可食项。酿茄子的候选条件为生熟茄子之一与超过 1 点蔬菜值，原味用于领养芽葱 | 蔬菜杂烩、酿茄子、芽葱领养食材 / active |
| [[reference/prefabs/crockpot-potato-dishes|奶油土豆泥与花式回旋块茎（mashedpotatoes、potatotornado）]] | 土豆泥要求至少两份生熟土豆及大蒜，排除肉与不可食项。回旋块茎要求生熟土豆之一与树枝，排除肉值，不可食值最多 2、怪物值最多 1。两道均登记到三种锅具 | 奶油土豆泥、花式回旋块茎、土豆料理配料 / active |
| [[reference/prefabs/crockpot-asparagus-soup-and-veg-stinger|芦笋汤与蔬菜鸡尾酒（asparagussoup、vegstinger）]] | 两菜均查蔬菜值大于 2；芦笋汤要芦笋，蔬菜鸡尾酒认芦笋或番茄、另需冻结值且无蛋，并有薇诺娜的食用饥饿倍率 | 芦笋汤、蔬菜鸡尾酒、冻结值、薇诺娜偏好 / active |
| [[reference/prefabs/crockpot-salsa-and-pepper-poppers|生鲜萨尔萨酱与爆炒填馅辣椒（salsa、pepperpopper）]] | 萨尔萨酱认番茄和洋葱并排除肉、不可食值和蛋；爆炒填馅辣椒认生熟辣椒，要求肉值存在且不超过 1.5，并排除不可食值，基础菜附腹内升温 | 生鲜萨尔萨酱、爆炒填馅辣椒、肉值上限、食用升温 / active |
| [[reference/prefabs/crockpot-dragonpie-and-pumpkin-cookie|火龙果派与南瓜饼干（dragonpie、pumpkincookie）]] | 火龙果派查生熟火龙果与无肉值，南瓜饼干查生熟南瓜和至少 2 甜味值；附候选优先级、腹温及四种调味变体 | 火龙果入锅、南瓜甜味值、太妃糖同分 / active |
| [[reference/prefabs/crockpot-guacamole-and-veggie-omlet|鳄梨酱与早餐锅（guacamole、veggieomlet）]] | 鳄梨酱必需鼹鼠，成熟石果或生仙人掌肉至少一种，整锅无果值；早餐锅查蛋值和菜值且排除肉值与乳制品值 | 鼹鼠入锅、乳制品门槛、小钢羊偏爱食物 / active |
| [[reference/prefabs/crockpot-jam-and-fruit-medley|果酱与水果圣代（jammypreserves、fruitmedley）]] | 果酱须有果值，排除肉值、菜值和不可食值。水果圣代须果值至少 3，排除肉值和菜值，允许不可食填料。两菜优先级均为 0，三种锅具均登记 | 果酱、水果圣代、果盘、果值、不可食填料 / active |
| [[reference/prefabs/crockpot-trail-mix-and-waffles|什锦干果与华夫饼（trailmix、waffles）]] | 什锦干果须有生熟桦栗果和生熟浆果，种子值与果值均至少 1，排除肉、菜、蛋、乳制品值。华夫饼须有黄油、生熟浆果和蛋值。两菜优先级均为 10，三种锅具均登记 | 什锦干果、华夫饼、桦栗果、浆果、黄油、蛋值 / active |
| [[reference/prefabs/crockpot-ice-cream-and-watermelonicle|冰淇淋与西瓜冰棍（icecream、watermelonicle）]] | 冰淇淋要冻结、乳制品和甜味剂值，排除肉、菜、蛋与不可食值。西瓜冰棍要生西瓜、树枝和冻结值，排除肉、菜与蛋值。三锅均登记，进食降温窗口分别为 15 秒和 10 秒 | 冰淇淋、西瓜冰棍、冷食降温 / active |
| [[reference/prefabs/crockpot-banana-frozen-desserts|香蕉冻与冰香蕉冻唇蜜（bananapop、frozenbananadaiquiri）]] | 两菜都接受生或熟香蕉，排除肉与鱼值。香蕉冻要树枝和冻结值，冰香蕉冻唇蜜要至少 1 点冻结值。三锅均登记，两菜同时满足时香蕉冻优先级更高 | 香蕉冻、冰香蕉冻唇蜜、香蕉冷食优先级 / active |
| [[reference/prefabs/crockpot-banana-juice-and-sweet-tea|香蕉奶昔与舒缓茶（bananajuice、sweettea）]] | 香蕉奶昔按生熟香蕉合计至少两件，排除肉、鱼和怪物值。舒缓茶需必忘我或干必忘我、甜味值和冰冻值，食用回调可施加可刷新的周期理智回复。两道基础菜均登记三种锅具 | 香蕉奶昔、生熟香蕉、舒缓茶、甜茶、必忘我、理智回复、sweettea_buff / active |
| [[reference/prefabs/crockpot-butterfly-muffin-and-taffy|蝴蝶松饼与太妃糖（butterflymuffin、taffy）]] | 蝴蝶松饼需任一蝶翅和至少 0.5 菜值，太妃糖需至少 3 甜味值，二者均排除肉值。盐味太妃糖在食物生命值结算中可放大基础扣血 | 蝴蝶松饼、月蛾翅膀、太妃糖、蜂王浆、盐味扣血 / active |
| [[reference/prefabs/crockpot-leafy-meat-loaf-and-burger|叶肉糕与素食堡（leafloaf、leafymeatburger）]] | 叶肉糕需生熟叶肉合计至少两件。素食堡需生熟叶肉之一、生熟洋葱之一和至少 2 点菜值。两道基础菜均登记三种锅具，成品均为肉类食物 | 叶肉糕、素食堡、叶肉件数、洋葱入锅 / active |
| [[reference/prefabs/crockpot-leafy-meat-souffle-and-salad|果冻沙拉与牛肉绿叶菜（leafymeatsouffle、meatysalad）]] | 果冻沙拉需生熟叶肉合计至少两件和至少 2 点甜味值。牛肉绿叶菜需生熟叶肉之一和至少 3 点菜值。两道基础菜均登记三种锅具，成品均为肉类食物 | 果冻沙拉、牛肉绿叶菜、蜂王浆、叶肉菜值 / active |
| [[reference/prefabs/crockpot-fig-dishes|无花果料理（koalefig_trunk、figatoni、figkabab）]] | 三菜都接受生或熟无花果。酿象鼻要三种象鼻之一，意面要至少 2 点蔬菜值且无肉值，烤串要树枝、至少 1 点肉值且怪物值最多 1 | 无花果酿象鼻、无花果意面、无花果烤串、树枝、腹内升温 / active |
| [[reference/prefabs/crockpot-egg-dishes|普通煎蛋与苏格兰高鸟蛋（justeggs、talleggs）]] | 普通煎蛋要至少 3 蛋值。苏格兰高鸟蛋点名生高脚鸟蛋，另要至少 1 菜值，优先级高于普通煎蛋。两道基础菜均登记到三种锅具 | 普通煎蛋、苏格兰高鸟蛋、高脚鸟蛋入锅、蛋值 / active |
| [[reference/prefabs/crockpot-flower-salad-and-hot-chili|花沙拉与辣椒炖肉（flowersalad、hotchili）]] | 花沙拉点名仙人掌花，要求至少 2 菜值并排除肉、不可食、蛋、甜味和果值。辣椒炖肉要肉值和菜值各至少 1.5，配方未点名辣椒，原味有腹内升温。两道基础菜均登记到三种锅具 | 花沙拉、辣椒炖肉、仙人掌花入锅、辣菜升温 / active |
| [[reference/prefabs/crockpot-jellybeans-and-powdercake|彩虹糖豆与粉末蛋糕（jellybean、powcake）]] | 彩虹糖豆点名蜂王浆，排除不可食值与怪物值，一锅三颗，无新鲜度，食用后定时回血。粉末蛋糕点名蜂蜜、树枝及玉米、爆米花或两种指定海鱼物品之一，基础保质 900 万秒 | 彩虹糖豆、粉末蛋糕、蜂王浆料理、持续回血、长保质期 / active |
| [[reference/prefabs/crockpot-wet-goop|潮湿黏糊（wetgoop）]] | 三种烹饪锅的潮湿黏糊恒真、优先级 −10。四种调味版各只匹配香料名、优先级 −10，原版香料站槽位拒收基础成品 | 潮湿黏糊、锅料理兜底、香料站兜底 / active |
| [[reference/prefabs/crockpot-beefalo-feed-and-treat|蒸树枝与皮弗娄牛零食（beefalofeed、beefalotreat）]] | 蒸树枝需不可食值，零食另需种子值和必忘我或干必忘我；两道均排除怪兽、肉、鱼、蛋、脂肪、乳制品和魔法。蒸树枝偏补饥，零食偏回血；服从分支按进食后饱食度 | 蒸树枝、皮弗娄牛零食、牛饲料、喂牛恢复、牛吃到全饱 / active |
| [[reference/prefabs/crockpot-mushroom-cake-and-bait|蘑菇蛋糕与酿夜帽（shroomcake、shroombait）]] | 蘑菇蛋糕点名四种生蘑菇，进食后请求困倦抗性与短时免疫。酿夜帽要至少两份生月亮蘑菇和生怪物肉，按食者组件请求睡眠或昏睡。两道基础菜均登记到三种锅具 | 蘑菇蛋糕、酿夜帽、月亮蘑菇入锅、怪物肉催眠料理、困倦抗性 / active |
| [[reference/prefabs/crockpot-mandrake-soup|曼德拉草汤（mandrakesoup）]] | 三种锅具均登记，配方点名生曼德拉草，优先级 10，满鲜度基础保质 6 天。煮汤和喝原味汤均不触发曼德拉草的范围催眠回调 | 曼德拉草汤、生曼德拉草入锅、高饥饿汤、曼德拉草汤会催眠吗 / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
