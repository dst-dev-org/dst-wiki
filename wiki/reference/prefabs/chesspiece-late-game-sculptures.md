---
title: "洞穴、裂隙与后期首领造型雕塑"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "查 13 款洞穴、裂隙与后期首领造型雕塑的草图来源、陶轮门槛和材质注册，包括枯萎猎犬蝙蝠的分身掉落、远古戍卫塔试炼的末位掉落，以及查理与瓦器人两组前后继首领的独立结算。"
aliases:
  - 枯萎猎犬蝙蝠雕塑
  - 藏影女王雕塑
  - 梦魇疯猪雕塑
  - 拾荒疯猪雕塑
  - 天体英雄雕塑
  - 枯萎岩石大师雕塑
  - 暗影憎恶雕塑
  - 远古织影者雕塑
  - 远古戍卫塔雕塑
  - 天体后裔雕塑
  - 战争瓦器人雕塑
  - 巨大洞穴蠕虫雕塑
  - 枯萎洞穴巨虫雕塑
  - 后期首领雕塑草图来源
  - 枯萎首领雕塑草图
  - 戍卫塔试炼雕塑草图
  - chesspiece_batboss_shadow
  - chesspiece_batboss_shadow_builder
  - chesspiece_batboss_shadow_marble
  - chesspiece_batboss_shadow_moonglass
  - chesspiece_batboss_shadow_stone
  - chesspiece_charlie_boss
  - chesspiece_charlie_boss_builder
  - chesspiece_charlie_boss_marble
  - chesspiece_charlie_boss_moonglass
  - chesspiece_charlie_boss_stone
  - chesspiece_daywalker
  - chesspiece_daywalker_builder
  - chesspiece_daywalker_marble
  - chesspiece_daywalker_moonglass
  - chesspiece_daywalker_stone
  - chesspiece_daywalker2
  - chesspiece_daywalker2_builder
  - chesspiece_daywalker2_marble
  - chesspiece_daywalker2_moonglass
  - chesspiece_daywalker2_stone
  - chesspiece_guardianphase3
  - chesspiece_guardianphase3_builder
  - chesspiece_guardianphase3_marble
  - chesspiece_guardianphase3_moonglass
  - chesspiece_guardianphase3_stone
  - chesspiece_rockyboss_shadow
  - chesspiece_rockyboss_shadow_builder
  - chesspiece_rockyboss_shadow_marble
  - chesspiece_rockyboss_shadow_moonglass
  - chesspiece_rockyboss_shadow_stone
  - chesspiece_shrouden
  - chesspiece_shrouden_builder
  - chesspiece_shrouden_marble
  - chesspiece_shrouden_moonglass
  - chesspiece_shrouden_stone
  - chesspiece_stalker
  - chesspiece_stalker_builder
  - chesspiece_stalker_marble
  - chesspiece_stalker_moonglass
  - chesspiece_stalker_stone
  - chesspiece_vault_pillar_guard
  - chesspiece_vault_pillar_guard_builder
  - chesspiece_vault_pillar_guard_marble
  - chesspiece_vault_pillar_guard_moonglass
  - chesspiece_vault_pillar_guard_stone
  - chesspiece_wagboss_lunar
  - chesspiece_wagboss_lunar_builder
  - chesspiece_wagboss_lunar_marble
  - chesspiece_wagboss_lunar_moonglass
  - chesspiece_wagboss_lunar_stone
  - chesspiece_wagboss_robot
  - chesspiece_wagboss_robot_builder
  - chesspiece_wagboss_robot_marble
  - chesspiece_wagboss_robot_moonglass
  - chesspiece_wagboss_robot_stone
  - chesspiece_wormboss
  - chesspiece_wormboss_builder
  - chesspiece_wormboss_marble
  - chesspiece_wormboss_moonglass
  - chesspiece_wormboss_stone
  - chesspiece_wormboss_shadow
  - chesspiece_wormboss_shadow_builder
  - chesspiece_wormboss_shadow_marble
  - chesspiece_wormboss_shadow_moonglass
  - chesspiece_wormboss_shadow_stone
tags: [prefab, item, recipe, loot]
dst_build: "steam-buildid:27519578"
sources:
  - prefabs/chesspieces.lua
  - entityscript.lua
  - languages/chinese_s.po
  - prefabs/sketch.lua
  - recipes.lua
  - prefabs/sculptingtable.lua
  - components/mightygym.lua
  - components/corruption.lua
  - components/lootdropper.lua
  - components/daywalkerspawner.lua
  - components/wagpunk_arena_manager.lua
  - prefabs/alterguardian_phase2.lua
  - prefabs/alterguardian_phase3.lua
  - prefabs/alterguardian_phase4_lunarrift.lua
  - prefabs/atrium_gate.lua
  - prefabs/atrium_ritual_organs.lua
  - prefabs/bat_boss.lua
  - prefabs/cave.lua
  - prefabs/charlie_boss.lua
  - prefabs/charlie_boss_trial.lua
  - prefabs/daywalker.lua
  - prefabs/daywalker2.lua
  - prefabs/daywalker_pillar.lua
  - prefabs/fossil_mound.lua
  - prefabs/junk_pile_big.lua
  - prefabs/rocky_boss.lua
  - prefabs/shrouden.lua
  - prefabs/stalker.lua
  - prefabs/vault_key_trial.lua
  - prefabs/vault_pillar_guard.lua
  - prefabs/vaultroom_defs.lua
  - prefabs/wagboss_robot.lua
  - prefabs/wagboss_robot_constructionsite.lua
  - prefabs/worm_boss.lua
  - stategraphs/commonstates.lua
  - stategraphs/SGalterguardian_phase1.lua
  - stategraphs/SGalterguardian_phase3.lua
  - stategraphs/SGalterguardian_phase4_lunarrift.lua
  - stategraphs/SGbat.lua
  - stategraphs/SGcharlie_boss.lua
  - stategraphs/SGdaywalker.lua
  - stategraphs/SGdaywalker2.lua
  - stategraphs/SGrocky.lua
  - stategraphs/SGshadow_chesspieces.lua
  - stategraphs/SGshrouden.lua
  - stategraphs/SGstalker.lua
  - stategraphs/SGvault_pillar_guard.lua
  - stategraphs/SGwagboss_robot.lua
  - stategraphs/SGworm_boss_head.lua
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴、裂隙与后期首领造型雕塑

## 快速判断

- 这 13 款是陶轮制作的可搬运重物雕塑。每款有本名、中转器、大理石、月亮碎片和石砖五个注册。查某款草图的取得条件见下方 [草图来源](#草图来源)。[共用构造](../../../raw/current/scripts/prefabs/chesspieces.lua#L287-L348) [注册循环](../../../raw/current/scripts/prefabs/chesspieces.lua#L429-L438)
- 先把对应草图交给要用的[[reference/prefabs/sculptingtable#草图材料与塑像结算|陶轮]]。这 13 条雕塑配方都用 `TECH.LOST` 和 `nounlock=true`，要求台面有认可的原料以提供 2 级 `SCULPTING`，默认另扣石头 `rocks ×2`。台面原料定成品材质，中转器选台和失败分支见[[reference/prefabs/chesspiece-sculptures#共享雕刻工厂|共享雕刻工厂]]。[配方一](../../../raw/current/scripts/recipes.lua#L897-L902) [配方二](../../../raw/current/scripts/recipes.lua#L912-L929) [学习](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L31) [台面科技](../../../raw/current/scripts/prefabs/sculptingtable.lua#L46-L47)
- 掉落要看实际结算分支。枯萎猎犬蝙蝠草图在完整死亡表里，远古戍卫塔草图在试炼最后一座跟踪守卫的追加掉落里，暗影憎恶草图在第二批。战争瓦器人和天体后裔、藏影女王和暗影憎恶各自结算自己的草图。[蝙蝠分流](../../../raw/current/scripts/prefabs/bat_boss.lua#L673-L684) [试炼末位](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558) [憎恶第二批](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L982-L987)

## 注册与构造

表中的每个完整本名加 `_builder`、`_marble`、`_moonglass`、`_stone` 即其余四个注册。工厂用 `makepiece` 构造本名和三种材质实体，由 `makebuilder` 构造一次性的 `CLASSIFIED` 中转器。材质实体在构造时用本名初始化显示名，配方与本名各有同文译键。草图实显由配方名加简中模板 `{item}草图` 组合，故 `stalker` 和 `wormboss` 即使没有各自的 `_SKETCH` 译键，也能显示对应草图名。[材质与注册](../../../raw/current/scripts/prefabs/chesspieces.lua#L76-L82) [显示名调用](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L311) [取名](../../../raw/current/scripts/entityscript.lua#L840-L843) [两工厂登记](../../../raw/current/scripts/prefabs/chesspieces.lua#L400-L438) [草图命名](../../../raw/current/scripts/prefabs/sketch.lua#L159-L175) [草图模板](../../../raw/current/scripts/languages/chinese_s.po#L352240-L352242)

| 注册本名 | 简中本名与造型数据 | 草图来源 |
|---|---|---|
| `chesspiece_batboss_shadow` | 枯萎猎犬蝙蝠雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L65) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343635-L343642) | [洞穴、腐化与中庭](#洞穴腐化与中庭) |
| `chesspiece_charlie_boss` | 藏影女王雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L68) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343755-L343762) | [查理竞技场与远古试炼](#查理竞技场与远古试炼) |
| `chesspiece_daywalker` | 梦魇疯猪雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L52) [本名](../../../raw/current/scripts/languages/chinese_s.po#L343815-L343817) [配方名](../../../raw/current/scripts/languages/chinese_s.po#L343835-L343837) | [两种疯猪](#两种疯猪) |
| `chesspiece_daywalker2` | 拾荒疯猪雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L59) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343820-L343827) | [两种疯猪](#两种疯猪) |
| `chesspiece_guardianphase3` | 天体英雄雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L46) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343900-L343907) | [天体英雄与瓦器人竞技场](#天体英雄与瓦器人竞技场) |
| `chesspiece_rockyboss_shadow` | 枯萎岩石大师雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L66) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344060-L344067) | [洞穴、腐化与中庭](#洞穴腐化与中庭) |
| `chesspiece_shrouden` | 暗影憎恶雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L69) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344100-L344107) | [查理竞技场与远古试炼](#查理竞技场与远古试炼) |
| `chesspiece_stalker` | 远古织影者雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L41) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344115-L344122) | [洞穴、腐化与中庭](#洞穴腐化与中庭) |
| `chesspiece_vault_pillar_guard` | 远古戍卫塔雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L64) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344145-L344152) | [查理竞技场与远古试炼](#查理竞技场与远古试炼) |
| `chesspiece_wagboss_lunar` | 天体后裔雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L62) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344160-L344167) | [天体英雄与瓦器人竞技场](#天体英雄与瓦器人竞技场) |
| `chesspiece_wagboss_robot` | 战争瓦器人雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L61) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344175-L344182) | [天体英雄与瓦器人竞技场](#天体英雄与瓦器人竞技场) |
| `chesspiece_wormboss` | 巨大洞穴蠕虫雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L58) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344220-L344227) | [洞穴、腐化与中庭](#洞穴腐化与中庭) |
| `chesspiece_wormboss_shadow` | 枯萎洞穴巨虫雕塑。[数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L67) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344230-L344237) | [洞穴、腐化与中庭](#洞穴腐化与中庭) |

## 草图来源

每款草图的注册为表中本名加 `_sketch`，指向同款 `_builder` 雕塑配方。用本组 13 个完整草图注册名检索 `recipes.lua` 无命中，取得条件见下表。其他可制作草图本体的配方归[[reference/prefabs/sketches#获取入口|草图的获取入口]]。以下固定一张指写入实际消费的掉落表中的 `1.00` 条目或固定清单项。[草图映射](../../../raw/current/scripts/prefabs/sketch.lua#L25-L56) [雕塑配方](../../../raw/current/scripts/recipes.lua#L897-L929) [结算概率](../../../raw/current/scripts/components/lootdropper.lua#L173-L183) [表消费](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)

### 洞穴、腐化与中庭

| 造型 | 实际供给与门禁 |
|---|---|
| 枯萎猎犬蝙蝠雕塑 | 普通 `bat_boss` 经腐化换为[[reference/prefabs/bat_boss_shadow#腐化入口与换体|枯萎猎犬蝙蝠 `bat_boss_shadow`]]。枯萎体进死亡态结算时，`cloneloot` 未设才用完整表并给一张。互相追踪期间，先结算的一只用燃料抽取表，存活伙伴收到死亡或移除事件并清除标记后才具备完整掉落条件。普通体的普通与酸浸表只给帽子。[腐化换体](../../../raw/current/scripts/stategraphs/commonstates.lua#L3069-L3080) [普通与枯萎掉落表](../../../raw/current/scripts/prefabs/bat_boss.lua#L46-L64) [分身掉落与解绑](../../../raw/current/scripts/prefabs/bat_boss.lua#L673-L712) [死亡分流](../../../raw/current/scripts/stategraphs/SGbat.lua#L151-L162) [进态结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L1599-L1615) |
| 枯萎岩石大师雕塑 | 普通 `rocky_boss` 经同一腐化换体路径成为 `rocky_boss_shadow`。枯萎分支装自己的掉落表，`death` 进态走 `DropDeathLoot` 时结算一张。共享死亡图中，寄生宿主死亡标记与世界寄生管理器同时存在时，进态跳过掉落、动画结束改走复活。普通岩石大师及其硝石形态用矿料和甲壳表。[腐化接线](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1513-L1537) [换体](../../../raw/current/scripts/stategraphs/commonstates.lua#L3069-L3080) [两类表](../../../raw/current/scripts/prefabs/rocky_boss.lua#L48-L60) [普通酸雨换表](../../../raw/current/scripts/prefabs/rocky_boss.lua#L108-L116) [枯萎装表](../../../raw/current/scripts/prefabs/rocky_boss.lua#L869) [死亡门禁](../../../raw/current/scripts/stategraphs/SGrocky.lua#L746-L754) [复活分流](../../../raw/current/scripts/stategraphs/SGrocky.lua#L767-L775) [[reference/prefabs/rocky#护壳硝石与死亡|普通岩石大师]] |
| 巨大洞穴蠕虫雕塑 | 洞穴袭击波升级可出 `worm_boss`。普通控制器用 `worm_boss` 表，死亡收尾在最后区段起始土堆处结算一张。[升级配置](../../../raw/current/scripts/prefabs/cave.lua#L243-L275) [表](../../../raw/current/scripts/prefabs/worm_boss.lua#L57-L67) [普通装配](../../../raw/current/scripts/prefabs/worm_boss.lua#L683-L687) [收尾](../../../raw/current/scripts/prefabs/worm_boss.lua#L336-L342) |
| 枯萎洞穴巨虫雕塑 | 腐化过场从虫头状态创建 `worm_boss_shadow` 控制器并移除旧体。新控制器换枯萎表，在同一死亡收尾结算另一款草图。两型控制器在死亡态且尚保有待结算坐标时，才把 `headlootdropped` 写入存档。现场结算后立即清除该记录并移除控制器。读档若带这项记录，则在记录的点补走对应控制器的掉落。头、尾、身体段及其分段抽取是独立路径。[换体](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L782-L800) [枯萎表](../../../raw/current/scripts/prefabs/worm_boss.lua#L69-L81) [枯萎装配](../../../raw/current/scripts/prefabs/worm_boss.lua#L1639-L1647) [记录坐标](../../../raw/current/scripts/prefabs/worm_boss.lua#L277-L284) [现场结算](../../../raw/current/scripts/prefabs/worm_boss.lua#L336-L342) [写入存档](../../../raw/current/scripts/prefabs/worm_boss.lua#L359-L366) [读档](../../../raw/current/scripts/prefabs/worm_boss.lua#L472-L494) [[reference/prefabs/worm_boss#死亡清场与存读档|控制器与分段掉落]] |
| 远古织影者雕塑 | 献心时命中中庭等待中的远古大门才走 `stalker_atrium`。非衰亡路线的动画掉落在 `death3_pst` 第 304 帧。死亡时已休眠或死后进入休眠，另排 1 秒的 `OnAtriumOffscreenDeath`。两个入口都在 `persists` 为真时先清该字段，再调 `DropLoot`，共用 `AtriumLootFn`。中庭型共享表固定给 8 枚化石碎片，回调按 `atriumdecay` 分流。衰亡追加 1 枚暗影心房并跳过草图，非衰亡追加 1 张草图及其余该分支战利品。洞穴普通 `stalker`、地表 `stalker_forest` 与 `stalker_npc` 各走自身的掉落配置。[献心分流](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L69) [四型注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799) [死亡分流](../../../raw/current/scripts/stategraphs/SGstalker.lua#L120-L130) [死亡帧](../../../raw/current/scripts/stategraphs/SGstalker.lua#L758-L767) [休眠结算](../../../raw/current/scripts/prefabs/stalker.lua#L1046-L1068) [死时已休眠](../../../raw/current/scripts/prefabs/stalker.lua#L1107-L1111) [中庭回调接线](../../../raw/current/scripts/prefabs/stalker.lua#L1628-L1629) [追加物品](../../../raw/current/scripts/prefabs/stalker.lua#L1010-L1032) [共享表](../../../raw/current/scripts/prefabs/stalker.lua#L82-L92) [共享表接线](../../../raw/current/scripts/prefabs/stalker.lua#L1441-L1442) [清理字段](../../../raw/current/scripts/components/lootdropper.lua#L26-L39) [两表合并](../../../raw/current/scripts/components/lootdropper.lua#L202-L225) [[reference/prefabs/stalker#死亡结算与大门|各形态结算]] |

### 两种疯猪

| 造型 | 实际供给与门禁 |
|---|---|
| 梦魇疯猪雕塑 | 洞穴生成器放出带囚柱的 `daywalker`，释放过程见[[reference/prefabs/daywalker#洞穴选址与震柱|洞穴选址与震柱]]。`defeat` 第 36 帧在 `defeated` 且尚未 `looted` 时掉出一张。掉落回调仅在 `prison` 记录为空时追加绝望石支柱脚手架蓝图，草图在常规共享表里。囚柱的独立掉落表给柱体资源。[设场](../../../raw/current/scripts/components/daywalkerspawner.lua#L79-L120) [草图表](../../../raw/current/scripts/prefabs/daywalker.lua#L29-L44) [动态追加](../../../raw/current/scripts/prefabs/daywalker.lua#L1100-L1103) [败北帧](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1661-L1668) [囚柱掉表](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L20-L27) |
| 拾荒疯猪雕塑 | 地表摇摇欲坠的垃圾堆在对应挖掘路径放出 `daywalker2`，见[[reference/prefabs/wagpunk-junk-piles#放出拾荒疯猪与取得麻刺节点蓝图|垃圾堆与释放门禁]]。`defeat` 第 36 帧同样检查 `defeated` 和 `looted`，使用 `daywalker2` 常规表，给另一款草图。额外单抽在月裂隙启用时给一张蓝图，未启用时给一件自动修理机（`wagpunkbits_kit`）。常规草图表在两路都生效。[垃圾堆建体](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L84-L104) [共享表](../../../raw/current/scripts/prefabs/daywalker2.lua#L46-L58) [追加单抽](../../../raw/current/scripts/prefabs/daywalker2.lua#L1018-L1058) [修理机译名](../../../raw/current/scripts/languages/chinese_s.po#L354245-L354247) [两表装配](../../../raw/current/scripts/prefabs/daywalker2.lua#L1217-L1224) [败北帧](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2285-L2326) |

### 查理竞技场与远古试炼

| 造型 | 实际供给与门禁 |
|---|---|
| 藏影女王雕塑 | 中庭仪式切房后，新建查理竞技场的试炼宿主生成 `charlie_boss`。女王首次死亡走到 `death2` 第 176 帧时从本体表结算一张并置 `looted`，已置位的死亡入口跳向生成后继的状态。[仪式事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826) [试炼建首领](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L175-L180) [女王表](../../../raw/current/scripts/prefabs/charlie_boss.lua#L28-L40) [结算帧](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1036-L1039) [恢复分支](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L857-L870) [[reference/prefabs/charlie_boss#死亡掉落与暗影憎恶交接|女王掉落与交接]] |
| 暗影憎恶雕塑 | 女王死亡收尾生成 `shrouden`，女王在竞技场内时试炼才转移跟踪。暗影憎恶第一批走 `shrouden` 表并写数值 `looted = 1`。进入 `death_fr94` 时，数值 `1` 仍会切换为 `shrouden2` 表，掉一张草图后写布尔值 `looted = true`。恢复死亡流程时用这个布尔值跳过第二批。掉落发生在试炼最终结算之前。[生成与跟踪](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1189-L1210) [两批表](../../../raw/current/scripts/prefabs/shrouden.lua#L33-L64) [第一批](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L919-L923) [第二批与门禁](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L952-L987) [存读掉落状态](../../../raw/current/scripts/prefabs/shrouden.lua#L747-L751) [[reference/prefabs/shrouden#掉落与试炼结算|憎恶掉落与试炼结算]] |
| 远古戍卫塔雕塑 | `key1` 房间建 `vault_key_trial`。试炼收到活动态守卫的死亡事件，先置 `_vault_death_triggered`，只在四个跟踪槽里都无仍在册的 `pillarN`、其余在册 `guardN` 也都已有死亡标记时，给当次守卫置 `_vault_death_loot`。其掉落回调还须在 `guardN` 找到自身，再把含草图的固定包加到按槽发的零件上。玩家建造的活动塔走公共掉表，拆玩家基址走施工返料。[场地建试炼](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213) [试炼末位](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558) [固定包](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L60-L93) [追加条件](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L350-L367) [死亡第 34 帧](../../../raw/current/scripts/stategraphs/SGvault_pillar_guard.lua#L521-L524) [[reference/prefabs/vault-pillar-guard#拆除与战利品|塔与基址的各路结算]] |

### 天体英雄与瓦器人竞技场

| 造型 | 实际供给与门禁 |
|---|---|
| 天体英雄雕塑 | 普通路线的二阶段换出 `alterguardian_phase3`，第三阶段死亡第 65 帧在 `_loot_dropped` 尚未置位时结算一张。前两阶段负责换相。月裂隙天体仇灵崩解时释放可捕获的纯粹虚影。瓦器人进入死亡态时另行生成天体后裔。[二至三阶段](../../../raw/current/scripts/prefabs/alterguardian_phase2.lua#L232-L245) [三阶段表](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L27-L30) [装表](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L439-L445) [结算帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L894-L908) [仇灵崩解](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L794-L829) [后裔生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1981-L2001) [[reference/prefabs/alterguardian_phase1#普通路线的换相掉落与残骸|天体英雄普通路线]] [[reference/prefabs/alterguardian-rift-gestalt#捕获结算与超时再生|仇灵的纯粹虚影]] [[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|天体后裔的交接]] |
| 战争瓦器人雕塑 | 首次由瓦器人竞技场管理器放置 `wagboss_robot`，永久击败后的再战路线可由施工底座换出新机体。瓦器人进死亡态先生成后裔，随后在第 159 帧结算自己的表并给一张，场地在同帧交接跟踪。[场地放置](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1133-L1146) [再战施工](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L42) [瓦器人表](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L25-L32) [装表](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1684-L1689) [生成后裔](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1981-L2001) [结算与交接](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2026-L2057) [[reference/prefabs/wagboss_robot#死亡掉落与后续首领|瓦器人死亡流程]] |
| 天体后裔雕塑 | 由瓦器人死亡生成的 `alterguardian_phase4_lunarrift` 死亡后，无论走短演出还是瓦格斯塔夫剧情，都在 `selfdestruct` 第 23 帧结算后裔的草图。该帧若有瓦格斯塔夫引用，会追加两件道具并发出永久击败事件 `wagboss_defeated`。场地事件 `ms_wagboss_alter_defeated` 另查后裔是否处于升起屏障的竞技场内。[后裔表](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L65-L75) [两路死亡](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1365-L1475) [统一自爆结算](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1654-L1670) [追加道具](../../../raw/current/scripts/prefabs/alterguardian_phase4_lunarrift.lua#L811-L814) [[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|天体后裔结算]] |

## 关联机制导航

| 对象 | 本组的接入与边界 |
|---|---|
| 草图和陶轮 | 交图时将草图注册名与配方成对录入接收的陶轮，制作链见[[reference/prefabs/chesspiece-sculptures#共享雕刻工厂|共享雕刻工厂]]。草图实体归[[reference/prefabs/sketches#注册归属本页承接|草图页]]。[映射](../../../raw/current/scripts/prefabs/sketch.lua#L25-L56) [台子接线](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L31) |
| 成品组件、同步与资源 | 共用重物物理、主模拟组件、存读档和材质资源，见[[reference/prefabs/chesspiece-sculptures#关联机制导航|共享工厂的关联机制]]。本组造型皆用表内默认工厂，无造型专属初始化回调，统一以 `chesspiece` bank 和造型、材质拼出的 build 组装。[造型数据](../../../raw/current/scripts/prefabs/chesspieces.lua#L41-L69) [资源](../../../raw/current/scripts/prefabs/chesspieces.lua#L253-L279) [组件与连接](../../../raw/current/scripts/prefabs/chesspieces.lua#L287-L377) |
| [[reference/components/mightygym#关键接口|强大健身房]] | 本组各款成品的 `gymweight=4`。健身房从自身库存筛带 `heavy` 的物品，超过一件时才求和，每件此组雕塑贡献 4。[成品字段](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L308) [计算](../../../raw/current/scripts/components/mightygym.lua#L51-L69) |
| [[reference/prefabs/atrium-ritual-organs|中庭仪式器官]] | 大师、蝙蝠和巨虫的完整枯萎表另有各自器官。器官入账与被仪式消耗走器官 Prefab 的回调，草图交陶轮学习。[蝙蝠表](../../../raw/current/scripts/prefabs/bat_boss.lua#L56-L64) [岩石表](../../../raw/current/scripts/prefabs/rocky_boss.lua#L48-L57) [巨虫表](../../../raw/current/scripts/prefabs/worm_boss.lua#L69-L81) [器官的消耗与入账](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L36-L58) |

## 常见陷阱与限制

- 这组造型的 `moonevent=false`。原版不会按月相使它们挣扎，暗影棋子的范围咆哮和国王魔杖分支都筛 `chess_moonevent`。虽然非月亮碎片的共用构造仍接 `shadowchessroar`，直接向实例派发此事件会绕过发送方筛选，触发共享处理器设置 `forcebreak`。原版重物的普通锤碎走材料掉落与崩塌。[构造与监听](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L308) [监听门](../../../raw/current/scripts/prefabs/chesspieces.lua#L356-L368) [范围发送者](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L75-L84) [魔杖发送者](../../../raw/current/scripts/components/corruption.lua#L145-L157) [锤碎与事件处理](../../../raw/current/scripts/prefabs/chesspieces.lua#L173-L228)

## 验证记录

- 源码审阅：Steam buildid 26474873，运行清单逐名对齐同一工厂的 65 个注册。核验造型、简中显示名、草图映射、配方门槛、13 款草图的供给及同场地或同名分支。共用制作链沿用已复验的共享章节。
- 未覆盖项：首领战斗与世界事件的完整状态机、生成资源文件的实显或动画效果、模组直接派发事件后的游戏表现。
- 游戏运行：本页未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]。
