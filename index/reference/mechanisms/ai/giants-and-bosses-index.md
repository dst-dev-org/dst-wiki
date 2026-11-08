---
title: 巨兽与 Boss 行为树
created: 2026-11-22
updated: 2026-11-23
type: index
tags: [overview]
---

# 巨兽与 Boss 行为树

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/ai/leifbrain|树精守卫行为树（leifbrain）]] | 优先尝试攻击前方合格墙体，其次追已有战斗目标，最后徘徊。睡眠暂停决策 | leifbrain、树精砍墙、树精追击、树精仇恨 / active |
| [[reference/mechanisms/ai/spiderqueenbrain|蜘蛛女王行为树（spiderqueenbrain）]] | 恐慌后依次检查结巢、产仔、追击与游荡。结巢看实体年龄及周边间距，产仔另查忙碌和生产预算 | spiderqueenbrain、蜘蛛女王 AI、蜘蛛女王结巢条件、蜘蛛女王产仔门禁 / active |
| [[reference/mechanisms/ai/moosebrain|麋鹿鹅行为树（moosebrain）]] | 查无战斗目标时的离场、回拉与追击优先级，以及可产卵且无已追踪蛋的动作条件 | moosebrain、麋鹿鹅追击、麋鹿鹅产卵条件 / active |
| [[reference/mechanisms/ai/beequeenbrain|蜂王行为树（beequeenbrain）]] | 查闪避、尖叫、召卫与号令优先级。召卫检查名册与冷却，默认第 3、4 阶段才选用号令 | beequeenbrain、蜂王 AI、蜂王闪避、蜂王召卫条件、蜂王号令条件 / active |
| [[reference/mechanisms/ai/dragonflybrain|龙蝇行为树（dragonflybrain）]] | 先判越界或环水退场，再按待生成数择池吐虫，之后追击与拉回。吐虫移动中可检查卡住并试攻 | dragonflybrain、龙蝇 AI、龙蝇越界、龙蝇选池、龙蝇追击 / active |
| [[reference/mechanisms/ai/klausbrain|克劳斯行为树（klausbrain）]] | 尚未狂暴且在册随从少于两只时优先请求狂暴。脱链、有目标且无扑咬冷却时请求扑咬，追击让位后并行返袋游荡和脱战计时 | klausbrain、克劳斯 AI、克劳斯返袋、克劳斯脱战回血 / active |
| [[reference/mechanisms/ai/beargerbrain|熊獾与装甲熊獾行为树（beargerbrain）]] | 冲锋检查目标、跑动与冷却，普通形态另查觅食顺序、岸边追击与抢食仇恨 | beargerbrain、熊獾冲锋、熊獾岸边追击、熊獾觅食、熊獾抢食仇恨、装甲熊獾 AI / active |
| [[reference/mechanisms/ai/deerclopsbrain|独眼巨鹿行为树（deerclopsbrain）]] | 先查补冰，再试身前墙体、冷却追近和追击，随后拆基地或游荡。晶体形态略过基地记忆，仍可攻击身前墙体 | deerclopsbrain、独眼巨鹿 AI、巨鹿拆基地、巨鹿砸墙、巨鹿补冰条件、巨鹿追击、巨鹿离场 / active |
| [[reference/mechanisms/ai/antlionbrain|蚁狮行为树（antlionbrain）]] | 先检查围墙冷却中且受击已超过 6 秒的高优先吃石，再尝试站立攻击、普通吃石与退战计时 | antlionbrain、蚁狮 AI、蚁狮吃石条件、蚁狮退战条件、蚁狮选敌 / active |
| [[reference/mechanisms/ai/minotaurbrain|远古守护者行为树（minotaurbrain）]] | 查生命至多 60% 时的跳砸门禁，以及冲锋、步行追击、冷却站定和返家。跳砸计时存在时，普攻计算距离外仍可选跳砸 | minotaurbrain、远古守护者 AI、远古守护者跳砸条件、远古守护者冲锋条件、远古守护者返家 / active |
| [[reference/mechanisms/ai/toadstoolbrain|毒菌蟾蜍行为树（toadstoolbrain）]] | 查共用行为树的引导回穴门槛、远距回巢、追击与撤退序列。引导与钻地请求交状态图处理 | toadstoolbrain、毒菌蟾蜍 AI、毒菌蟾蜍回穴、毒菌蟾蜍引导条件、毒菌蟾蜍仇恨范围、毒菌蟾蜍逃跑 / active |
| [[reference/mechanisms/ai/malbatrossbrain|邪天翁行为树（malbatrossbrain）]] | 查退避节点怎样请求低血量俯冲或潜水、对峙和追击顺序，以及吃鱼与满载拖网的候选和后续动作 | malbatrossbrain、邪天翁 AI、邪天翁对峙、邪天翁潜水条件、邪天翁吃鱼、邪天翁攻击拖网 / active |
| [[reference/mechanisms/ai/sharkboibrain|大霜鲨行为树（sharkboibrain）]] | 查战斗目标、冷却走位和远距攻击尝试，以及交易意图在距离与库存门禁下的面向与对白 | sharkboibrain、大霜鲨 AI、大霜鲨追击、大霜鲨仇恨、大霜鲨交易面向、大霜鲨断货 / active |
| [[reference/mechanisms/ai/crabkingbrain|帝王蟹行为树（crabkingbrain）]] | 查修复、施法和召钳请求。施法候选检查累伤、九成血量和附近对象，25 内普通冰船可阻止本次置位 | crabkingbrain、蟹王 AI、帝王蟹开冰场条件、蟹王冰船阻止施法、帝王蟹召钳条件 / active |
| [[reference/mechanisms/ai/eyeofterrorbrain|恐怖之眼与双子魔眼行为树（eyeofterrorbrain）]] | 补蛋、点名、冲撞、嘴形啃咬依次试选，事件交给状态图复判。另查拉位计时、面向与游荡的访问门禁 | eyeofterrorbrain、恐怖之眼 AI、双子魔眼 AI、恐怖之眼召小眼条件、双子招式优先级 / active |
| [[reference/mechanisms/ai/daywalkerbrain|梦魇疯猪与拾荒疯猪行为树]] | 对照梦魇的迂回、盯梢与追击，以及拾荒的警告、翻堆候选重评和冲撞请求 | daywalkerbrain、daywalker2brain、梦魇疯猪 AI、拾荒疯猪 AI、拾荒疯猪翻堆条件、拾荒疯猪冲撞条件 / active |
| [[reference/mechanisms/ai/shadow_bishopbrain|暗影棋子行为树]] | 主教与战车有目标时按距离决定冷却期是否尝试追击，骑士可对当前目标后撤。查攻击请求门禁、游荡等待和休眠回收 | shadow_bishopbrain、shadow_knightbrain、shadow_rookbrain、暗影骑士后撤、暗影棋子退场 / active |
| [[reference/mechanisms/ai/stalkerbrain|复活的骨架与远古织影者行为树]] | 查中庭技能选择（当前生命严格低于 10000 为防御阶段）、战斗吞食与独立吞食、洞穴缠绕、地表游荡及 NPC 跟随检视与腐化候选 | stalkerbrain、织影者技能优先级、织影者心控条件、织影者 NPC 跟随 / active |
| [[reference/mechanisms/ai/alterguardian_phase1brain|天体英雄第一阶段与天体仇灵行为树]] | 未充能时优先评估累伤护盾，再试攻或游荡 | alterguardian_phase1brain、天体仇灵 AI、天体英雄开盾条件 / active |
| [[reference/mechanisms/ai/alterguardian_phase2brain|天体英雄第二阶段行为树]] | 旋转暂停主决策，其余时间先追目标，再面向附近玩家或绕出生点游荡 | alterguardian_phase2brain、天体英雄二阶段追击 / active |
| [[reference/mechanisms/ai/alterguardian_phase3brain|天体英雄第三阶段行为树]] | 依次试攻、回出生点、避让、面向和等待，回位与避让会影响受击恢复的记忆 | alterguardian_phase3brain、天体英雄三阶段回位、天体英雄三阶段闪避 / active |
| [[reference/mechanisms/ai/alterguardian_phase4_lunarriftbrain|天体后裔行为树]] | 非腾空、非死亡时并行试攻与追击，试攻仅临时放开战斗距离检查 | alterguardian_phase4_lunarriftbrain、天体后裔远程试攻、天体后裔追击 / active |
| [[reference/mechanisms/ai/wagboss_robotbrain|战争瓦器人行为树（wagboss_robotbrain）]] | 友好时先等状态图非忙，再在世界已记永久击败、机体当前不在升屏障的竞技场内，或等待满 14 秒时请求失控；敌对时优先复位，其余在非跳跃时试攻或追击 | wagboss_robotbrain、战争瓦器人 AI、战争瓦器人怎么失控、战争瓦器人远距试攻、战争瓦器人追击、战争瓦器人复位 / active |
| [[reference/mechanisms/ai/shroudenbrain|暗影憎恶行为树（shroudenbrain）]] | 先追击并按场内外距离提远攻请求，其次面向被吞入者并处理冷却，最后以出生点为参照游荡 | shroudenbrain、暗影憎恶 AI、暗影憎恶远攻距离、暗影憎恶吞入目标、暗影憎恶返出生点 / active |
| [[reference/mechanisms/ai/charlie_bossbrain|藏影女王行为树（charlie_bossbrain）]] | 查按已有目标优先追打、无目标时围绕出生锚游荡，以及出生锚在复位和死亡交接中的用途 | charlie_bossbrain、藏影女王行为树、藏影女王追敌、藏影女王游荡、藏影女王出生锚 / active |

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
