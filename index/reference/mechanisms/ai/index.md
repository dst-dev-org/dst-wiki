---
title: 生物 AI 与行为树
created: 2026-11-22
updated: 2026-12-12
type: index
tags: [overview]
---

# 生物 AI 与行为树

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/ai/houndbrain|猎犬行为树]] | 查恐慌、咬墙、啃尸与追击的优先级，以及有家、随从和黏土形态的差异 | houndbrain、猎犬追击与跟随 / active |
| [[reference/mechanisms/ai/wargbrain|座狼行为树]] | 查座狼家族与青年座狼如何选择召唤、追击或其他动作，以及共享 Brain 怎样交给不同状态图执行 | wargbrain、座狼召唤间隔 / active |
| [[reference/mechanisms/ai/mermbrain|普通鱼人行为树]] | 查追击与闪避、劳动与回家的竞争条件及行为树实际挂载范围 | mermbrain、鱼人回家 / active |
| [[reference/mechanisms/ai/pigbrain|猪人家族行为树]] | 查普通猪砍树与回屋、守卫添柴、疯猪觅食与科学怪猪追击的条件 | pigbrain、pigguardbrain、werepigbrain、frankenpigbrain、猪人守卫添柴 / active |
| [[reference/mechanisms/ai/bunnymanbrain|兔人与吸血兔行为树]] | 查两棵树何时追击、撤退、按洞穴相位归巢，以及选中动作后怎样实际入屋 | bunnymanbrain、vampirebunnybrain、兔人回巢 / active |
| [[reference/mechanisms/ai/mermguardbrain|鱼人守卫行为树]] | 查守卫领盔、低血等援助、追击退避与王召守卫回收的优先级 | mermguardbrain、鱼人守卫怎么领头盔 / active |
| [[reference/mechanisms/ai/mummymermbrain|鱼人木乃伊行为树]] | 查鱼人屋如何切换 Brain，步行追击何时让位于奔跑追击 | mummymermbrain、鱼人木乃伊什么时候冲刺 / active |
| [[reference/mechanisms/ai/crittersbrain|领养小宠物行为树]] | 查跟随、避战、找玩伴、亲昵的选择顺序和动作门禁 | crittersbrain、小宠物跟随、小宠物玩伴 / active |
| [[reference/mechanisms/ai/kitcoonbrain|小浣猫行为树]] | 查命名停步、恐慌、跟随、玩伴候选和玩具临时占用 | kitcoonbrain、小浣猫不玩玩具 / active |
| [[reference/mechanisms/ai/catcoonbrain|浣猫行为树（catcoonbrain）]] | 查毛球与追击的优先顺序、地空玩具的选择及标签恢复、下雨与库存满的归巢候选 | catcoonbrain、浣猫吐毛球优先级、浣猫玩具怎么选 / active |
| [[reference/mechanisms/ai/abigailbrain|阿比盖尔行为树（abigailbrain）]] | 查透明撤离、待作祟、防御/主动追击，以及月灵已有目标且处于战斗冷却时的退避 | abigailbrain、阿比盖尔索敌、阿比盖尔作祟 / active |
| [[reference/mechanisms/ai/ghostbrain|幽灵与大惊吓行为树（ghostbrain、graveguard_ghostbrain）]] | 查两类幽灵的跟随候选、闲置寿命、守墓退场和玩耍 | ghostbrain、graveguard_ghostbrain、幽灵行为树、大惊吓行为树、守墓幽灵不消散 / active |
| [[reference/mechanisms/ai/smallghostbrain|小惊吓行为树（smallghostbrain）]] | 查按领队距离分流的拾取、搜寻与指路，以及避战和消散优先级 | smallghostbrain、小惊吓怎么找玩具、小惊吓指路、小惊吓避战 / active |
| [[reference/mechanisms/ai/shadowwaxwellbrain|暗影傀儡行为树]] | 查自动工作、拾取、交物和守卫驻防，以及旧工种跟随与空闲退场 | shadowwaxwellbrain、暗影仆人怎么工作、暗影仆人怎么搬运、暗影角斗士驻防 / active |
| [[reference/mechanisms/ai/wobybigbrain|大小沃比行为树]] | 查跟随、坐下避战和召回的优先级，以及觅食、拾物、弹药回收和协作门禁 | wobysmallbrain、wobybigbrain、沃比跟随、沃比拾物 / active |
| [[reference/mechanisms/ai/tallbirdbrain|高脚鸟成长家族行为树]] | 比较幼年觅食、追击与跟随，以及成鸟护巢、非白天回巢、补蛋与建巢优先级 | smallbirdbrain、tallbirdbrain、小鸟怎么跟随、高脚鸟怎么回巢 / active |
| [[reference/mechanisms/ai/buzzardbrain|秃鹫行为树（buzzardbrain）]] | 比较普通与变异分支的威胁、目标建议、尸体名额和飞离条件 | buzzardbrain、秃鹫护食、秃鹫飞离、秃鹫占尸 / active |
| [[reference/mechanisms/ai/perdbrain|火鸡行为树（perdbrain）]] | 查归巢重选、寻神龛、食物与威胁优先级 | perdbrain、火鸡吃什么、偷浆果、找神龛 / active |
| [[reference/mechanisms/ai/penguinbrain|企鸥行为树（penguinbrain）]] | 查追击回巢、取食、护蛋、放蛋和下蛋条件 | penguinbrain、企鸥下蛋、企鸥护蛋 / active |
| [[reference/mechanisms/ai/mosslingbrain|麋鹿鹅幼崽行为树（mosslingbrain）]] | 查发怒追敌、守护者优先级、觅食和离场门禁 | mosslingbrain、幼崽呼叫麋鹿鹅、小鹅偷菜 / active |
| [[reference/mechanisms/ai/koalefantbrain|考拉象行为树]] | 查面向玩家后另选撤离对象、受击追击的优先级和盐砖锚点 | koalefantbrain、考拉象怎么逃跑、考拉象盐砖 / active |
| [[reference/mechanisms/ai/spatbrain|钢羊行为树]] | 查可黏性与冷却如何决定换武器、追击或撤离 | spatbrain、钢羊什么时候吐鼻涕、钢羊黏住后攻击 / active |
| [[reference/mechanisms/ai/babybeefalobrain|小皮弗娄牛行为树]] | 查躲避、同平台领袖和群坐标游荡 | babybeefalobrain、幼牛跟随、幼牛避人 / active |
| [[reference/mechanisms/ai/deerbrain|无眼鹿与宝石鹿行为树]] | 查群体警戒、独行逃离、宝石鹿追击与失主计时 | deerbrain、deergemmedbrain、宝石鹿阵形 / active |
| [[reference/mechanisms/ai/walrusbrain|海象行为树]] | 查牵引、逃离、跟队、追击和夜返优先级 | walrusbrain、海象风筝、海象回营 / active |
| [[reference/mechanisms/ai/gingerbreadpigbrain|姜饼猪行为树]] | 查接近、逃离距离与首只和续追猪的绑定区别 | gingerbreadpigbrain、姜饼猪为什么不跑 / active |
| [[reference/mechanisms/ai/grassgekkobrain|草壁虎行为树]] | 查先躲威胁再躲玩家、逃离门槛与群体中心 | grassgekkobrain、草壁虎怎么逃跑、草壁虎聚群 / active |
| [[reference/mechanisms/ai/fruitdragonbrain|沙拉蝾螈行为树]] | 查输挑战后撤离、追击放弃距离、跟随和围热源游荡 | fruitdragonbrain、沙拉蝾螈跟热源、沙拉蝾螈争斗逃离 / active |
| [[reference/mechanisms/ai/mandrakebrain|曼德拉草行为树]] | 查惊慌优先、跟随距离、面对领袖和游荡 | mandrakebrain、曼德拉草跟随距离、活体曼德拉草 AI / active |
| [[reference/mechanisms/ai/birchnutdrakebrain|桦栗果精行为树]] | 查记点、先回点后追击与强制钻地 | birchnutdrakebrain、生成点、果精追击 / active |
| [[reference/mechanisms/ai/frogbrain|青蛙行为树]] | 查两类蛙的选敌、追击、归塘和昼夜游荡 | frogbrain、青蛙追击、青蛙归塘、明眼青蛙不睡 / active |
| [[reference/mechanisms/ai/grassgatorbrain|草鳄鱼行为树]] | 查受击追击、逃离与观察次序、水中围绕树干游荡 | grassgatorbrain、草鳄鱼逃跑、草鳄鱼回树 / active |
| [[reference/mechanisms/ai/molebatbrain|裸鼹蝠行为树]] | 查追击、冷却撤离、选丘、返家与地面食物门禁 | molebatbrain、裸鼹蝠吃什么、裸鼹蝠怎么找丘 / active |
| [[reference/mechanisms/ai/batbrain|洞穴蝙蝠行为树]] | 查队伍指令、吃食偷硝石、逃离与归巢 | batbrain、洞穴蝙蝠偷硝石、洞穴蝙蝠归巢 / active |
| [[reference/mechanisms/ai/bat_bossbrain|猎犬蝙蝠行为树]] | 查嚎叫节流、扑帽提议、偷硝石与两条归巢路 | bat_bossbrain、猎犬蝙蝠何时嚎叫、猎犬蝙蝠归巢、猎犬蝙蝠偷硝石 / active |
| [[reference/mechanisms/ai/slurtlebrain|洞穴龟行为树]] | 查两型缩壳阈值、追击与逃离、偷食及回巢 | slurtlebrain、蛞蝓龟行为树、蜗牛龟行为树、slurtlesnailbrain / active |
| [[reference/mechanisms/ai/slurperbrain|啜食者行为树]] | 查仇恨、家点、游荡与睡眠距离 | slurperbrain、啜食者行为树、啜食者追击距离、啜食者怎么睡 / active |
| [[reference/mechanisms/ai/dustmothbrain|尘蛾行为树]] | 查逃离、脱困、修巢、觅食和掸尘筛选 | dustmothbrain、尘蛾卡住、尘蛾不吃 / active |
| [[reference/mechanisms/ai/caveventmitebrain|地热螨行为树]] | 查主动及受击缩壳、出壳、觅食 | caveventmitebrain、地热螨为什么缩壳、地热螨索敌 / active |
| [[reference/mechanisms/ai/mushgnomebrain|蘑菇地精行为树]] | 查有目标无冷却的立定攻击、逃离交战对象和游荡 | mushgnomebrain、蘑菇地精逃跑、蘑菇地精反击 / active |
| [[reference/mechanisms/ai/rockybrain|石虾与岩石大师行为树]] | 查地震和受击护壳、普通跟随和围观、大师追击和冲刺请求 | rockybrain、rocky_bossbrain、石虾跟随、石虾地震缩壳、岩石大师何时冲刺 / active |
| [[reference/mechanisms/ai/wormbrain|洞穴蠕虫行为树]] | 查家点选址、返家与牵引差别、追击及找食顺序 | wormbrain、洞穴蠕虫行为树、洞穴蠕虫怎么选家、洞穴蠕虫返家伪装 / active |
| [[reference/mechanisms/ai/monkeybrain|穴居猴普通与梦魇行为树]] | 查普通穴居猴回家、避玩家与投掷优先级、跟随时如何抢物和偷窃，以及梦魇穴居猴的近战追击 | monkeybrain、nightmaremonkeybrain、穴居猴偷东西、穴居猴偷箱子 / active |
| [[reference/mechanisms/ai/powdermonkeybrain|火药猴行为树]] | 查地面拾取、搜箱、通行宽限和角色偷窃的先后，以及开炮和设施候选 | powdermonkeybrain、火药猴偷东西、火药猴回猴屋 / active |
| [[reference/mechanisms/ai/primematebrain|大副行为树]] | 查弃船、补漏、跨船追击和登记船划船的门禁 | primematebrain、大副补漏、大副跨船追击 / active |
| [[reference/mechanisms/ai/pollyrogerbrain|波莉·罗杰与咸狗行为树]] | 查避险、领袖附近拾物交付、跟随与咸狗近海游荡的门禁 | pollyrogerbrain、波莉代捡、咸狗近海游荡 / active |
| [[reference/mechanisms/ai/wanderingtraderbrain|流浪商人行为树]] | 查面向附近玩家、缺货台词与路线牵引、局部游荡的优先级 | wanderingtraderbrain、商人为什么停走、商人路线牵引 / active |
| [[reference/mechanisms/ai/unbound-brains|兔人与威尔逊同名 Brain]] | 查两份未见原版挂载的树与实际入口 | beardbunnymanbrain、wilsonbrain / active |
| [[reference/mechanisms/ai/chesterbrain|切斯特与哈奇行为树]] | 查跟随起止距离与面向领袖的条件 | chesterbrain、哈奇跟随 / active |
| [[index/reference/mechanisms/ai/behaviours-index|移动与追击行为节点]] | 查接近、定距、明暗和绕行节点的返回值与接入 | Behaviour / index |
| [[index/reference/mechanisms/ai/marine-index|海洋生物行为树]] | 查海洋生物的目标选择、趋避和船上行为优先级 | 海洋行为树、航海 AI / index |
| [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]] | 查首领随从的索敌、宿主和跟随优先级 | 首领随从 AI / index |
| [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]] | 查发条与机械单位的目标选择和行动优先级 | 机械生物 AI / index |
| [[index/reference/mechanisms/ai/lunar-creatures-index|月灵与裂隙生物行为树]] | 查月灵与裂隙生物的目标选择和活动门禁 | 月灵 AI / index |
| [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]] | 查梦魇与暗影生物的目标条件和行动顺序 | 暗影生物 AI / index |
| [[index/reference/mechanisms/ai/special-encounters-index|拟态与特殊遭遇行为树]] | 查拟态和舞台遭遇的目标与行动门禁 | 特殊遭遇 AI / index |
| [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]] | 查巨兽与 Boss 的行为优先级、目标条件和动作派发 | 巨兽行为树、Boss AI / index |

返回 [[index/reference/mechanisms/index|内部机制]]。
