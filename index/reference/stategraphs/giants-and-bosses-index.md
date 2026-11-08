---
title: 巨兽与 Boss 状态图
created: 2026-11-22
updated: 2026-11-23
type: index
tags: [overview]
---

# 巨兽与 Boss 状态图

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/stategraphs/SGLeif|树精守卫状态图（SGLeif）]] | 查常青树和惊喜树的不同出场、睡醒与受击门禁，以及攻击第 25 帧尝试命中、进入死亡态即结算掉落 | SGLeif、树精攻击帧、树精出场、树精受击硬直 / active |
| [[reference/stategraphs/SGspiderqueen|蜘蛛女王状态图（SGspiderqueen）]] | 近击第 28 帧按当前目标尝试命中，产仔每轮第 10 帧尝试生产，活体结巢在动画结束时替换。复苏启动时，处于唤醒状态的尸体进入变异流程 | SGspiderqueen、蜘蛛女王攻击帧、蜘蛛女王结巢动画 / active |
| [[reference/stategraphs/SGmoose|麋鹿鹅状态图（SGmoose）]] | 查普攻第 20 帧、缴械第 15 帧、产卵第 50 帧，以及飞离、留尸时休眠直切与替换复判 | SGmoose、麋鹿鹅攻击帧、麋鹿鹅缴械 / active |
| [[reference/stategraphs/SGbeequeen|蜂王状态图（SGbeequeen）]] | 普攻第 14 帧尝试命中，召卫第 16 帧重读名册生成，号令第 18 帧重读名册分配目标。另查死亡结算与飞离 | SGbeequeen、蜂王攻击帧、蜂王召卫帧、蜂王号令、蜂王死亡结算 / active |
| [[reference/stategraphs/SGdragonfly|龙蝇状态图（SGdragonfly）]] | 普攻第 15 帧尝试命中，吐虫第 59 帧且 Brain 仍在时才提交，火形态攻击可选三段震地，另查变形、飞离与有条件的死亡结算帧 | SGdragonfly、龙蝇攻击帧、龙蝇吐虫帧、龙蝇三连震地 / active |
| [[reference/stategraphs/SGklaus|克劳斯状态图（SGklaus）]] | 双爪第 16、27 帧与扑咬第 35 帧尝试命中，另查宝石鹿号令与求援循环。死亡第 27 帧须脱链且仍可存档才掉钥，休眠留尸可跳过该帧或带链复活时点 | SGklaus、克劳斯攻击帧、克劳斯扑咬、克劳斯宝石鹿号令、克劳斯死亡帧 / active |
| [[reference/stategraphs/SGbearger|熊獾与装甲熊獾状态图（SGbearger）]] | 查挥击第 32／33 帧、震地第 20 帧，及装甲后跳砸地的分段判伤与击退、位面受击窗口和硬直恢复 | SGbearger、熊獾挥击帧、熊獾震地、装甲熊獾坐地、装甲熊獾硬直 / active |
| [[reference/stategraphs/SGdeerclops|独眼巨鹿状态图（SGdeerclops）]] | 普攻第 31 帧排程尖刺，冬季盛宴激光第 19 帧布点，晶体冰枪第 60–62 帧判伤。另查烧冰失衡、狂暴、补冰与休眠留尸重判 | SGdeerclops、独眼巨鹿攻击帧、巨鹿冰枪落点、巨鹿烧冰失衡、巨鹿狂暴、巨鹿留尸 / active |
| [[reference/stategraphs/SGantlion|蚁狮上贡状态图（SGantlion）]] | 带奖贡品第 80 帧抛礼。战斗贡品在吞咽动画完成后请求开战，仍可存档且未挂战斗组件才切图。另查出入场和地陷演出排队 | SGantlion、蚁狮上贡动画、蚁狮谢礼帧、蚁狮战斗贡品 / active |
| [[reference/stategraphs/SGantlion_angry|蚁狮战斗状态图（SGantlion_angry）]] | 围墙第 14 帧布点，沙刺第 3 帧按缓存位置布点。另查吃石回血、死亡第 42 帧结算与符合留尸资格时的休眠早切 | SGantlion_angry、蚁狮围墙帧、蚁狮沙刺落点、蚁狮吃石回血、蚁狮休眠留尸 / active |
| [[reference/stategraphs/SGminotaur|远古守护者状态图（SGminotaur）]] | 普攻第 16 帧、冲刺挥击第 1 帧尝试命中，跳砸主状态第 14 帧排程震圈。落地检查另判眩晕，死亡态进入即处理掉表与排箱 | SGminotaur、远古守护者攻击帧、远古守护者跳砸帧、远古守护者眩晕 / active |
| [[reference/stategraphs/SGtoadstool|毒菌蟾蜍状态图（SGtoadstool）]] | 孢子炸弹第 22 帧重筛，炸弹蘑菇第 14 帧选点，两次震地分别排圈。原版洞穴正常击杀第 35 帧清云，仍可存档时直接掉落。额外启用留尸时，实体休眠可能提前切过该帧 | SGtoadstool、毒菌蟾蜍攻击帧、毒菌蟾蜍震地、毒菌蟾蜍引导中断、毒菌蟾蜍死亡帧 / active |
| [[reference/stategraphs/SGmalbatross|邪天翁状态图（SGmalbatross）]] | 查第 29 帧扫击与拍浪的取目标差异、俯冲延时碰撞、潜水和海上／地表死亡帧 | SGmalbatross、邪天翁攻击帧、邪天翁俯冲撞桅、邪天翁死亡掉落帧 / active |
| [[reference/stategraphs/SGsharkboi|大霜鲨状态图（SGsharkboi）]] | 查近战三段各自的判伤帧、召冰刺第 35 帧、鱼雷冲锋和潜钻状态，以及投降收尾和发礼时点 | SGsharkboi、大霜鲨普攻帧、大霜鲨召冰刺、大霜鲨鱼雷冲锋、大霜鲨潜钻、大霜鲨发礼帧 / active |
| [[reference/stategraphs/SGcrabking|帝王蟹状态图（SGcrabking）]] | 查唤醒、召钳第 65 帧、施法时 14 内无船则起 2 秒计时，以及修复打断。死亡第 26 帧返还入槽物，有完好珍珠时同帧另出贡品并换成一颗开裂珍珠 | SGcrabking、蟹王唤醒动画、蟹王召钳帧、蟹王施法结束、蟹王修复打断、蟹王死亡帧 / active |
| [[reference/stategraphs/SGeyeofterror|恐怖之眼与双子魔眼状态图（SGeyeofterror）]] | 查变身排队、冲撞与吐蛋、啃咬第 25 帧判伤和第 50 帧处理落点、进出场无敌、死亡第 36 帧结算。符合留尸资格的普通眼可因实体休眠提前切换 | SGeyeofterror、恐怖之眼冲撞、恐怖之眼啃咬帧、双子何时无敌、双子死亡掉落帧 / active |
| [[reference/stategraphs/SGdaywalker|梦魇疯猪状态图]] | 查震柱复查、断链第 23 帧、暗影寄生虫与敌对恢复，以及扑击疲惫、落击生成塌陷和`defeat` 第 36 帧结算未掉落的本体奖励 | SGdaywalker、SGdaywalker_imprisoned、梦魇疯猪断链、梦魇疯猪疲惫、梦魇疯猪落击 / active |
| [[reference/stategraphs/SGdaywalker2|拾荒疯猪状态图]] | 查埋伏换图、翻堆装备结算、横扫与炮击。冲撞区分普通选招和直接事件，`defeat` 第 36 帧结算未掉落的本体奖励 | SGdaywalker2、SGdaywalker2_buried、拾荒疯猪翻堆、拾荒疯猪横扫、拾荒疯猪炮击、拾荒疯猪冲撞 / active |
| [[reference/stategraphs/SGshadow_bishop|暗影棋子状态图]] | 对照主教持续范围伤害、骑士长短挥击与战车传送态范围伤害，查三型晋阶帧和死亡通知及掉落时点 | SGshadow_bishop、SGshadow_knight、SGshadow_rook、暗影棋子攻击帧、暗影棋子死亡结算 / active |
| [[reference/stategraphs/SGstalker|复活的骨架与远古织影者状态图]] | 查四形态复活、攻击帧、召唤和心控执行、NPC 腐化，以及不同死亡状态的掉落时点 | SGstalker、骨架攻击帧、织影者吞食帧、织影者死亡掉落帧 / active |
| [[reference/stategraphs/SGworm_boss_head|洞穴巨虫头部状态图（SGworm_boss_head）]] | 查露头吞食标记、咀嚼第 12 帧引爆与分流、潜地退出，以及 NPC 腐化到新头的重建门 | SGworm_boss_head、洞穴巨虫吞食、洞穴巨虫咀嚼炸弹、洞穴巨虫怎么腐化 / active |
| [[reference/stategraphs/SGworm_boss_tail|洞穴巨虫尾部状态图（SGworm_boss_tail）]] | 区段消化派尾吐，第 14 帧结算，退态仍有吞入记录可补吐。另查枯萎占位产物、尾部受击及撤尾 | SGworm_boss_tail、洞穴巨虫尾部吐出帧、枯萎洞穴巨虫吐绝望螨、洞穴巨虫尾部退场 / active |
| [[reference/stategraphs/SGalterguardian_phase1|天体英雄第一阶段与天体仇灵状态图]] | 共用翻滚、震地和护盾，普通死亡第 26 帧结算，第 7 秒换相，仇灵最低生命走崩解、捕获或重组 | SGalterguardian_phase1、天体英雄翻滚、天体仇灵崩解帧 / active |
| [[reference/stategraphs/SGalterguardian_phase2|天体英雄第二阶段状态图]] | 根据地面、距离及冷却选择旋转、召唤、尖刺等招式。死亡第 44 帧掉落，第 10 秒换相 | SGalterguardian_phase2、天体英雄旋转、天体英雄尖刺帧 / active |
| [[reference/stategraphs/SGalterguardian_phase3|天体英雄第三阶段状态图]] | 召唤、陷阱、激光和近刺按门禁选择。激光第 21 帧记录仍有效的目标位置，死亡第 65 帧掉落，动画结束留下剧情宝球 | SGalterguardian_phase3、天体英雄激光锁点、天体英雄启迪陷阱 / active |
| [[reference/stategraphs/SGalterguardian_phase4_lunarrift|天体后裔状态图]] | 查连段、砸地和超新星。死亡按场地与进度分流，自爆第 23 帧结算 | SGalterguardian_phase4_lunarrift、天体后裔砸地帧、天体后裔超新星、天体后裔自爆帧 / active |
| [[reference/stategraphs/SGwagboss_robot|战争瓦器人状态图（SGwagboss_robot）]] | 查开机与失控、砸地判定帧、无热目标时仍发射的导弹、信号招式的执行复查，以及死亡第 159 帧的掉落和移交 | SGwagboss_robot、战争瓦器人失控帧、战争瓦器人攻击帧、战争瓦器人导弹齐射、战争瓦器人轨道打击、战争瓦器人死亡帧 / active |
| [[reference/stategraphs/SGshrouden|暗影憎恶状态图（SGshrouden）]] | 查门户随从、潜行出地与第 75 帧宽化请求的动画门禁。第 12 次踩踏进入最终演出，超时且处于场内才发试炼完成事件 | SGshrouden、暗影憎恶出招优先级、暗影憎恶召唤随从、暗影憎恶光束变宽、暗影憎恶踩踏次数 / active |
| [[reference/stategraphs/SGcharlie_boss|藏影女王状态图（SGcharlie_boss）]] | 查起身保护、咆哮反射开关、三路召唤和藤蔓反击帧。正常首次演出在 death2 第 176 帧落物，随后生成暗影憎恶 | SGcharlie_boss、藏影女王状态图、藏影女王反射开关帧、藏影女王藤蔓反击帧、藏影女王三路攻击帧、藏影女王死亡掉落帧 / active |

返回 [[index/reference/stategraphs/index|生物状态图]]。
