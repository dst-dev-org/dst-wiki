---
title: "爬行恐惧、恐怖尖喙、潜伏梦魇与恐怖利爪"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查六种梦魇的理智、遗迹与石窟生成，恐怖尖喙和恐怖利爪的海陆换体，潜伏梦魇的裂隙强化，以及清场和掉落。"
aliases: [crawlinghorror, terrorbeak, ruinsnightmare, oceanhorror, crawlingnightmare, nightmarebeak, 爬行恐惧, 恐怖尖喙, 潜伏梦魇, 恐怖利爪, 爬行梦魇, 梦魇尖喙, 海洋梦魇, 梦魇怎么生成, 潜伏梦魇掉什么]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowcreature.lua, prefabs/nightmarecreature.lua, prefabs/oceanshadowcreature.lua, prefabs/nightmarelight.lua, prefabs/nightmarefissure.lua, prefabs/statueruins.lua, prefabs/atrium_statue.lua, prefabs/altar_prototyper.lua, components/grottowarmanager.lua, components/shadowcreaturespawner.lua, components/childspawner.lua, components/combat.lua, components/riftspawner.lua, components/lootdropper.lua, stategraphs/SGshadowcreature.lua, stategraphs/SGoceanshadowcreature.lua, brains/nightmarecreaturebrain.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 爬行恐惧、恐怖尖喙、潜伏梦魇与恐怖利爪

## 快速判断

| 注册与正式简中 | 主要来源 | 生命／基础伤害／攻击周期（秒） |
|---|---|---|
| `crawlinghorror` 爬行恐惧 | 理智人口的陆地分支 | 300／20／2.5 |
| `terrorbeak` 恐怖尖喙 | 理智人口的低理智陆地分支、恐怖利爪换体 | 400／50／1.5 |
| `ruinsnightmare` 潜伏梦魇 | 梦魇灯座与裂缝的稀有候选，已有实体随暗影裂隙状态强化或还原 | 850／50／1.5，强化加 25 位面伤害 |
| `oceanhorror` 恐怖利爪 | 低理智玩家在船旁的海面分支、恐怖尖喙换体 | 400／50／3 |
| `crawlingnightmare` 爬行梦魇 | 灯座／裂缝的默认子体，也可由遗迹雕像或远古祭坛生成 | 300／20／2.5 |
| `nightmarebeak` 梦魇尖喙 | 灯座／裂缝的稀有分支，也可由遗迹雕像、远古祭坛或石窟攻防生成 | 400／50／1.5 |

实际出手、反击、退场和换体执行点见[[reference/stategraphs/SGnightmare-creatures|梦魇状态图]]，追击、服从与海陆选择见[[reference/mechanisms/ai/nightmare-creature-brains|梦魇行为树]]。[爬行恐惧译名](../../../raw/current/scripts/languages/chinese_s.po#L344560-L344562) [恐怖尖喙译名](../../../raw/current/scripts/languages/chinese_s.po#L353175-L353177) [潜伏梦魇译名](../../../raw/current/scripts/languages/chinese_s.po#L351615-L351617) [恐怖利爪译名](../../../raw/current/scripts/languages/chinese_s.po#L349350-L349352) [爬行梦魇译名](../../../raw/current/scripts/languages/chinese_s.po#L344565-L344567) [梦魇尖喙译名](../../../raw/current/scripts/languages/chinese_s.po#L348935-L348937) [陆地调值](../../../raw/current/scripts/tuning.lua#L1568-L1578) [海上调值](../../../raw/current/scripts/tuning.lua#L5603-L5614) [遗迹调值](../../../raw/current/scripts/tuning.lua#L8407-L8417)

## 理智人口与海陆换体

- [[reference/components/shadowcreaturespawner|暗影生物生成器]]按每名玩家的理智模式、理智比例与诱发状态调整目标人口。轮到补生时，陆地落点成功后，理智严格低于 10% 才按基础概率 50% 掷运选择恐怖尖喙，其余为爬行恐惧。低于 10% 且当前平台带 `boat` 时改抽船外点，海面生成恐怖利爪；连续海点失败计数达到 4 后，只有本次抽中可通行点才改出陆地种。计数是生成器共享计数，海面成功、陆地后备成功或进入普通陆地分支时归零。[人口和诱发](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L189-L237) [点位与选择](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L87-L142) [共享失败计数](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L32) [尖喙概率](../../../raw/current/scripts/tuning.lua#L6166)
- 恐怖尖喙仅在有海洋的世界接上换海体；恐怖利爪能换回尖喙。动画结束才重读当前战斗目标，并以 `IsVisualGroundAtPoint` 检查其所处的岸或海；沿朝目标方向逐次试点，偏移增量 2、4、6…累积加到上一点，到步变量 30 即判失败。成功创建另一注册，复制生命比例、令它出场并尝试设原目标，通知原生成器接入跟踪。它会先登记新体，再由旧体移除回调去旧条目，仅原体在其玩家名册中时接入。两边旧体动画完都直接移除，即使目标改变或找点失败也不掉战利品。[尖喙开关](../../../raw/current/scripts/prefabs/shadowcreature.lua#L340-L348) [陆转海](../../../raw/current/scripts/prefabs/shadowcreature.lua#L193-L223) [海转陆](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L286-L316) [名册](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L40-L85) [陆体退场](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L302-L309) [海体退场](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L364-L370)
- 恐怖利爪每帧尝试接近船缘，没有挂船时且未在传送、没有惊慌任务且未找到可用灯火，才找首个满足距离门的船。成功可以附到船心挂点，在船半径加 0.5 的外缘活动，挂船后碰撞半径由 1.5 改为 0.5，船移除时解除；拆挂与水纹归[[reference/prefabs/oceanhorror_ripples|涟漪与船只挂点]]。挂船后若外侧再加 0.4 的探点不在海面则请求随机换边。受击另有 3.5 到不足 5.5 秒门，门空闲时先开计时，再设敌、尝试向同类分享并请求换位，状态图仍可拒绝这次换位。[船和岸检查](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L41-L78) [挂船与解除](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L80-L139) [受击门](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L239-L252) [每帧任务](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L425-L435) [半径](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L28-L30) [冷却](../../../raw/current/scripts/tuning.lua#L5603-L5614)

## 潜伏梦魇的生成、强化和收尾

- [[reference/prefabs/nightmare-landmarks#梦魇灯座|梦魇灯座]]与梦魇裂缝在暴动／黎明相位可放出梦魇，回平静时关放出并清自己的在册外出者。其默认子体是 `crawlingnightmare`；生成时先过基础 35% 的稀有门，再由稀有回调按未激活时 40%、暗影门户激活时 90% 的基础概率掷运，成功出潜伏梦魇，落空出 `nightmarebeak`。两次掷运都可读取调用者传给组件的 `target`。这些是阶段调度和两层概率，裂隙激活本身只让活体换强化配置。[灯座相位](../../../raw/current/scripts/prefabs/nightmarelight.lua#L100-L168) [灯座出兵表](../../../raw/current/scripts/prefabs/nightmarelight.lua#L272-L289) [稀有选择](../../../raw/current/scripts/prefabs/nightmarelight.lua#L213-L220) [裂缝出兵表](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L528-L538) [裂缝稀有选择](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L445-L452) [裂缝阶段启停](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L113-L207) [两层消费](../../../raw/current/scripts/components/childspawner.lua#L517-L554) [常数](../../../raw/current/scripts/tuning.lua#L8416-L8417)
- 实体创建时查世界暗影门户池，之后监听裂隙入池、出池。由无位面组件切到强化时，加入位面实体及位面伤害 25、步速 6.5、显出红色符号并换用强化掉落；池内无暗影门户后移除两组件、还原步速 5、颜色和普通掉落。两种设定共用同一活体注册、状态图与行为树。其主动选敌不读玩家疯狂门，仍过滤鬼魂并要求能攻击。[强化及还原](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L141-L170) [安装与订阅](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L301-L330) [池内暗影亲和](../../../raw/current/scripts/components/riftspawner.lua#L316-L323) [主动重选](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L15-L44)
- 同厂监听收到梦魇黎明真值后，随机延后 `0` 到不足 `2 × SEG_TIME`，先清固定掉落表与机率表，再调用 `health:Kill()`。灯座回平静时对在册外出者先清战斗目标和掉落，再调用同一接口。`Kill()` 走 `DoDelta`，无敌或 `is_teleporting` 可挡下扣血，此时此前的清表仍已执行。裂缝对在册外出者清目标和掉落后调用 `SetPercent(0)`，先直接设定生命值。理智名册的离屏休眠清理走直接移除。[黎明清场](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L71-L83) [装配监听](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L256-L266) [黎明时段](../../../raw/current/scripts/tuning.lua#L2782-L2788) [灯座住户](../../../raw/current/scripts/prefabs/nightmarelight.lua#L63-L78) [裂缝住户](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L52-L65) [生命接口](../../../raw/current/scripts/components/health.lua#L529-L553) [扣血门](../../../raw/current/scripts/components/health.lua#L624-L627) [理智名册休眠](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L53-L72)

## 爬行梦魇与梦魇尖喙

- 两种名字分别由数据项传给 `MakeShadowCreature` 注册，沿用爬行恐惧／恐怖尖喙的相应战斗调值，步速分别为 3 和 7。它们共用 `SGshadowcreature` 与 `nightmarecreaturebrain`，并使用同厂的负理智光环和 `shadowsubmissive`。主模拟每 3 秒主动从可攻击的非鬼魂玩家中重选，不要求发疯。行为树按暗影支配判定追击或骚扰，攻击态第 16 帧尝试对入态目标出手。跨岸换体回调由恐怖尖喙工厂在有海洋时安装，裂隙强化及角攻击链属于潜伏梦魇。[两行数据](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L276-L299) [实际注册](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L273) [工厂返回](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L334-L339) [选敌](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L15-L44) [装配](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L234-L267) [行为树](../../../raw/current/scripts/brains/nightmarecreaturebrain.lua#L14-L30) [行为优先序](../../../raw/current/scripts/brains/nightmarecreaturebrain.lua#L42-L62) [出手](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L115-L142) [换海体安装](../../../raw/current/scripts/prefabs/shadowcreature.lua#L340-L348) [潜伏梦魇专用装配](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L301-L330)
- 灯座与裂缝沿用上节的两层稀有抽选，普通候选为爬行梦魇，通过第一门但未抽中潜伏梦魇时为梦魇尖喙。[[reference/prefabs/ruins-statues#采掘与掉落|遗迹雕像]]只在暴动相位挖尽且基础 30% 的生怪掷点通过时，另掷基础 50% 选尖喙或爬行梦魇。中庭雕像文件虽有同名生成回调，工厂中的 `workable` 接线处于注释内。[雕像完成回调](../../../raw/current/scripts/prefabs/statueruins.lua#L139-L150) [生怪基值](../../../raw/current/scripts/tuning.lua#L9424) [中庭旧回调](../../../raw/current/scripts/prefabs/atrium_statue.lua#L35-L44) [未接线](../../../raw/current/scripts/prefabs/atrium_statue.lua#L125-L136)
- 完整远古祭坛被砸成破损型、破损型被砸毁或触发普通锤击回调时会抽随机事件。两种梦魇各占候选权重 110。抽中还须找到避洞的可走点，随后由工作者身上的延迟任务生成并尝试设工作者为目标。石窟攻防按附近现有暗影人口尝试在玩家附近落点，只刷梦魇尖喙，有 25% 初始尝试锁定玩家，生成体不单独存档且休眠时直接移除。[祭坛权重](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L62-L97) [落点和延迟生成](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L147-L211) [完好祭坛锤击](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L327-L337) [破损祭坛锤击](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L422-L440) [石窟人群与落点](../../../raw/current/scripts/components/grottowarmanager.lua#L44-L115) [锁敌概率](../../../raw/current/scripts/tuning.lua#L4054)
- 两者沿用[同厂黎明监听与宿主清场](#潜伏梦魇的生成强化和收尾)。黎明延后清表后调用 `Kill()`，宿主回平静时只处理仍在册的外出者。普通战死由状态图落物，掉落见下节。石窟休眠直接移除，不触发死亡态落物。[监听装配](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L256-L267) [死亡落物](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L219-L235) [石窟移除](../../../raw/current/scripts/components/grottowarmanager.lua#L44-L58)

## 战斗掉落

- 爬行恐惧、恐怖尖喙、恐怖利爪平常各给 1 个[[reference/prefabs/nightmare-fuel|噩梦燃料]]，另抽基础 50%；带 `crazy` 的施害者击杀时只留 1 个。陆地两种在宝库 `key1` 房由非玩家或无施害者致死时另清表。潜伏梦魇普通态给 2 个噩梦燃料，另独立抽 50% 和 25%；强化态给 2 个纯粹恐惧和 1 个噩梦燃料，另分开抽 50% 纯粹恐惧和 67% 噩梦燃料。同厂 `crazy` 击杀限制只在还没有固定表时改为 1 个噩梦燃料；已有清场空表不会被补回。机率项可受有效施害者运气修正。[陆地表](../../../raw/current/scripts/prefabs/shadowcreature.lua#L147-L151) [陆地击杀覆盖](../../../raw/current/scripts/prefabs/shadowcreature.lua#L176-L190) [海上表](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L34-L38) [海上击杀覆盖](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L261-L267) [遗迹击杀覆盖](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L63-L69) [遗迹两表](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L123-L138) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [机率项结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)

- 爬行梦魇与梦魇尖喙共用 `nightmare_creature`，平常掉 1 个噩梦燃料，另抽基础 50%。带 `crazy` 的施害者击杀且尚无固定表时，改为只掉 1 个。黎明或宿主清场先清表，死亡结算不会补回。[共用表](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L46-L50) [覆盖与清理](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L63-L83) [组装](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L256-L267)

## 验证记录

- Steam build 26797476 静态核验六个注册的归属，定向追查两种遗迹梦魇的生成、状态图、行为树、清理与掉落。潜伏梦魇的双角投射见[[reference/prefabs/ruinsnightmare_horn_attack|穿地犄角]]。
- 未运行游戏，未覆盖其它事件的强制刷生、极端地块与跨区域重载。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
