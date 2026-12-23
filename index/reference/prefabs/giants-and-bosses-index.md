---
title: 巨兽与 Boss
created: 2026-11-22
updated: 2026-12-20
type: index
tags: [overview]
---

# 巨兽与 Boss

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/prefabs/leif|树精守卫（leif、leif_sparse）]] | 常青树砍倒抽签、作祟、雕像与惊喜树生成。实际被替换的常青树决定变体和体型，另查仇恨、安抚与死亡掉落 | leif、leif_sparse、树精守卫、树精、砍树刷树精、树精安抚、树精活木头 / active |
| [[reference/prefabs/spiderqueen|蜘蛛女王（spiderqueen）]] | 普通三级蜘蛛巢过门禁后生成女王，巢区密度决定旧巢去留。活女王可产蜘蛛随从并结一级巢，符合条件的尸体可变异成破碎蜘蛛洞 | spiderqueen、蜘蛛女王、spiderqueencorpse、蜘蛛女王怎么生成、蜘蛛女王掉落 / active |
| [[reference/prefabs/moose|麋鹿鹅（moose）]] | 查春季筑巢点两路生成、卵巢守护者、死亡清单与留尸结算、离季退场 | moose、春季巨兽刷新、麋鹿鹅产卵、麋鹿鹅掉落 / active |
| [[reference/prefabs/beequeen|蜂王（beequeen）]] | 查巨大蜂窝召出、生命阶段的召卫与号令条件，以及死亡战利品、条件留尸与巢再生 | beequeen、beequeencorpse、蜂王、蜂王血量阶段、蜂王掉落 / active |
| [[reference/prefabs/dragonfly|龙蝇（dragonfly）]] | 查场地生成、击杀重生、飞离回收和血量跨线吐虫。收到随从死亡类通知（含冻结，普通移除只注销）且待生成数和在册数均耗尽才请求发怒。另查倒地补鳞与死亡掉落／留尸分流 | dragonfly、dragonfly_spawner、dragonflycorpse、龙蝇重生、龙蝇吐虫、龙蝇发怒、龙蝇掉落 / active |
| [[reference/prefabs/klaus|克劳斯（klaus）]] | 普通鹿角可召出两只宝石鹿。带链半血求援，尚未狂暴且在册随从少于两只请求狂暴。死亡第 27 帧须脱链且仍可存档才掉钥，休眠留尸可跳过掉钥或带链复活时点 | klaus、klauscorpse、克劳斯、鹿角召唤克劳斯、克劳斯掉麋鹿茸 / active |
| [[reference/prefabs/bearger|熊獾与装甲熊獾（bearger、mutatedbearger）]] | 查森林秋季刷新及尸体阻挡、冬眠、月裂隙复苏和装甲后跳砸地。死亡第 48 帧才处理基础清单，留尸休眠可提前替换。装甲核化液取决于旺普进度 | bearger、mutatedbearger、bearger_sinkhole、熊獾冬眠、熊獾掉落、熊獾尸体复苏、装甲熊獾核化液 / active |
| [[reference/prefabs/deerclops|独眼巨鹿与晶体独眼巨鹿（deerclops、mutateddeerclops）]] | 查普通巨鹿季节袭击、留尸与裂隙附身生成晶体巨鹿，以及两种掉表。普通巨鹿休眠留尸会改变战利品结算时点 | deerclops、mutateddeerclops、deerclopscorpse、独眼巨鹿、晶体独眼巨鹿、巨鹿刷新、巨鹿掉落 / active |
| [[reference/prefabs/mutatedwarg|附身座狼（mutatedwarg）]] | 查座狼尸体经月裂隙附身的条件、季节召犬与随从变异、余焰判伤与位面受击踉跄，以及核化液的掉落门禁 | mutatedwarg、附身座狼、附身座狼怎么生成、附身座狼召犬、附身座狼瘫痪、附身座狼掉落 / active |
| [[reference/prefabs/antlion|蚁狮（antlion）]] | 绿洲沙漠随夏季干燥沙尘暴刷新，普通贡品延缓怒气并可换奖，特定温档可请求开战，切换须仍可存档且未挂战斗组件。另查死亡结算与秃鹫留尸资格 | antlion、antlion_spawner、antlioncorpse、蚁狮刷新、蚁狮上贡、蚁狮开战、蚁狮掉落 / active |
| [[reference/prefabs/minotaur|远古守护者（minotaur）]] | 查遗迹迷宫初生和重置刷新、撞柱落石、直接掉表与延迟装箱。额外启用留尸后，休眠早切可跳过本体掉表及排箱 | minotaur、minotaur_spawner、minotaur_ruinsrespawner_inst、minotaurchestspawner、minotaurcorpse、远古守护者刷新、远古守护者掉落 / active |
| [[reference/prefabs/toadstool|毒菌蟾蜍与悲惨的毒菌蟾蜍（toadstool、toadstool_dark）]] | 砍尽洞穴蘑菇帽后按出场时的暗态选形态。查血量阶段抛皮、孢子帽强化与炸弹结算。原版洞穴第 35 帧且仍可存档时直接掉落，留尸需额外接线 | toadstool、toadstool_dark、toadstoolcorpse、毒菌蟾蜍、悲惨的毒菌蟾蜍、毒菌蟾蜍掉落、mushroombomb、mushroombomb_dark、mushroombomb_projectile、mushroombomb_dark_projectile、炸弹蘑菇、悲惨的炸弹蘑菇 / active |
| [[reference/prefabs/malbatross|邪天翁（malbatross）]] | 查鱼群调度、收鱼仇恨、撞桅与飞离换区。死亡帧单独生成羽毛，肉、喙等战利品另按清单结算或条件留尸 | malbatross、邪天翁、malbatrosscorpse、邪天翁刷新、邪天翁拉仇恨、邪天翁掉落 / active |
| [[reference/prefabs/sharkboi|大霜鲨（sharkboi）]] | 冰钓洞累计收鱼召出，满足开战门禁才移洞并缩冰。1 点生命投降后可换出逃腿靴，最后一只在册大霜鲨移除时启动清场和冷却。另查外圈冰块采矿与融化、独立水上实体 | sharkboi、大霜鲨、大霜鲨怎么召唤、大霜鲨投降、大霜鲨换腿靴、大霜鲨怎么退场、sharkboi_ice_hazard、sharkboi_water / active |
| [[reference/prefabs/crabking|帝王蟹（crabking）]] | 查海域生成器的重刷、九件入槽唤醒、宝石加成与冰障破除。普通战利品入死亡态结算，第 26 帧先抛地图卷轴再返还入槽物，有完好珍珠时另出贡品并换成一颗开裂珍珠 | crabking、crabking_spawner、crabking_icewall、冰障、帝王蟹、蟹王、蟹王镶嵌宝石、蟹王冰场、帝王蟹掉落、crabking_geyserspawner、crabking_chip_high、crabking_chip_med、crabking_chip_low / active |
| [[reference/prefabs/eyeofterror|恐怖之眼与双子魔眼]] | 普通盒召单眼，红盒经协调器召双子。查生命变身门禁、啃咬落点与共用地陷修复、返场、跨天清场及双子额外掉落 | eyeofterror、twinofterror1、twinofterror2、twinmanager、eyeofterror_sinkhole、恐怖之眼、双子魔眼、激光眼、魔焰眼、恐怖盾牌掉落 / active |
| [[reference/prefabs/daywalker|梦魇疯猪与拾荒疯猪]] | 查洞穴场地标记、震柱与砸地地陷，地表翻堆与再埋、败北掉落，以及在册且已败个体移除后的跨分片轮转。埋伏由堆读档重建，获释者自行存档 | daywalker、daywalker2、daywalkerspawningground、daywalker_sinkhole、梦魇疯猪、拾荒疯猪、疯猪洞穴地表轮转、疯猪掉落 / active |
| [[reference/prefabs/shadowchesspieces|暗影棋子（暗影主教、暗影骑士、暗影战车）]] | 查采掘棋体、锤击陶轮成品和发条腐化生成。异型死亡通知经门禁登记来源，随后在变身帧应用晋阶。三级死亡清单含暗影心房、暗夜剑和暗夜甲 | shadow_bishop、shadow_knight、shadow_rook、暗影棋子召唤、暗影棋子升级、暗影棋子掉落 / active |
| [[reference/prefabs/stalker|复活的骨架与远古织影者]] | 按心房、世界与献心人区域选四种骨架。查地表催生植株、中庭看不见的手与护盾、四形态共享化石，以及击杀或衰亡后的本体与大门结算 | stalker、stalker_forest、stalker_atrium、stalker_npc、复活的骨架、远古织影者、骨魔、骨架献心复活、织影者衰亡掉落、织影者护盾、织影者心控、shadowchanneler、stalker_berry、stalker_bulb、stalker_bulb_double、stalker_fern、看不见的手、骨架催生植株 / active |
| [[reference/prefabs/worm_boss|巨大洞穴蠕虫与枯萎洞穴巨虫]] | 洞穴升级袭击有落点时可新建普通型或回放先前记录的形态和生命。查独立的腐化重建、土堆转伤、分段尖刺及死档掉落补发 | worm_boss、worm_boss_shadow、巨大洞穴蠕虫、枯萎洞穴巨虫、洞穴巨虫土堆、洞穴巨虫掉落 / active |
| [[reference/prefabs/bat_boss_shadow|枯萎猎犬蝙蝠（bat_boss_shadow）]] | 查猎犬蝙蝠的腐化换体、低血量分身、位面扑帽与库存腐坏，以及枯萎喉头完整死亡表的条件 | bat_boss_shadow、枯萎猎犬蝙蝠、枯萎猎犬蝙蝠怎么生成、枯萎猎犬蝙蝠分身、枯萎猎犬蝙蝠扑帽、枯萎猎犬蝙蝠掉落 / active |
| [[reference/prefabs/alterguardian_phase1|天体英雄、天体仇灵与天体后裔]] | 普通天体英雄由月亮虹吸器召出，逐阶段替换并留下剧情宝球，剧情收尾后转为可采残骸。天体仇灵须捕获纯粹虚影结算，天体后裔从战争瓦器人死亡演出接手 | alterguardian_phase1、alterguardian_phase2、alterguardian_phase3、alterguardian_phase1_lunarrift、alterguardian_phase4_lunarrift、alterguardian_phase2spike、alterguardian_phase2spiketrail、alterguardian_phase3circle、alterguardian_phase3dead、alterguardian_phase3deadorb、alterguardian_phase3trap、alterguardian_phase3trapprojectile、alterguardian_laser、alterguardian_laserempty、alterguardian_lunar_fissures、月光玻璃尖刺、被击败的天体英雄、启迪陷阱、天体英雄召唤、天体英雄掉落、天体仇灵怎么打、天体后裔怎么出现、天体后裔掉落 / active |
| [[reference/prefabs/wagboss_robot|战争瓦器人（wagboss_robot）]] | 查竞技场初次生成与底座重造、三级幻灵捕获机入槽、失控与生命阶段，以及死亡第 159 帧结算掉落并移交天体后裔 | wagboss_robot、战争瓦器人、未公开构造体、启迪战争瓦器人、战争瓦器人怎么启动、战争瓦器人血量阶段、战争瓦器人掉落、战争瓦器人天体后裔交接 / active |
| [[reference/prefabs/shrouden|暗影憎恶（shrouden）]] | 藏影女王退场生成，场内移交试炼跟踪。查血量阶段、脱战重置和两批掉落，踩踏水洼的最终演出结束后才结算试炼 | shrouden、暗影憎恶怎么召唤、暗影憎恶掉落、暗影憎恶踩水洼、暗影憎恶脱战重置 / active |
| [[reference/prefabs/charlie_boss|藏影女王（charlie_boss）]] | 中庭仪式切入竞技场且无房间存档时，试炼由新布局创建并生成女王。查血量、反射与随从，女王掉落后交接暗影憎恶，试炼收到后者的最终击败事件才开裂口 | charlie_boss、藏影女王、charlie_boss_trial、charlie_boss_vines、charliearena_lightray、charliearena_spike、绝望石矿苗、charliearena_teleporter、藏影女王血量阶段、竞技场裂口 / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
