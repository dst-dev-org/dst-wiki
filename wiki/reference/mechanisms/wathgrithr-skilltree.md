---
title: 薇格弗德技能树
created: 2026-12-01
updated: 2026-12-20
type: mechanism
summary: 按薇格弗德的战歌、骑乘、武器装备、战斗和亲和节点，定位成就与配方门槛、装备与战斗消费者，以及生效和清理条件。
aliases: [薇格弗德技能树, skilltree_wathgrithr, 战斗之诵, 战斗号子罐, 返场表演, 神秘韧性, 奔雷矛突刺, 战斗圆盾反击, 统帅头盔修理]
tags: [mechanism, data, callback, recipe, tuning]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_wathgrithr.lua, prefabs/skilltree_defs.lua, components/skilltreeupdater.lua, languages/chinese_s.po, recipes.lua, tuning.lua, prefabs/wathgrithr.lua, components/builder.lua, prefabs/spear_wathgrithr.lua, components/aoeweapon_base.lua, prefabs/moonstorm_static.lua, components/upgrader.lua, prefabs/hats.lua, components/armor.lua, components/battleborn.lua, prefabs/wathgrithr_shield.lua, components/inventory.lua, prefabs/battlesong_container.lua, prefabs/battlesongs.lua, prefabs/battlesongdefs.lua, components/singinginspiration.lua, prefabs/horn.lua, components/instrument.lua, networkclientrpc.lua, actions.lua, components/rideable.lua, components/domesticatable.lua, prefabs/beefalo.lua, prefabs/saddle.lua, components/combat.lua, components/planardefense.lua, components/spdamageutil.lua, components/damagetyperesist.lua, components/damagetypebonus.lua, components/dynamicmusic.lua, constants.lua, prefabs/player_common.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 薇格弗德技能树

## 快速判断

- **找节点。** 公共注册器按角色名加载 `prefabs/skilltree_wathgrithr.lua`。文件返回五个面板组的 `ORDERS` 和按节点键索引的 `SKILLS`。基础三维、食性、战斗回复和原有灵感规则见 [[reference/prefabs/wathgrithr|薇格弗德本体]]。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L309) [分组](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L199-L206) [返回](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L495-L503)
- **找技能生效点。** 成就记录打开技能锁，激活节点后才开放相关配方或能力。普通制造读取配方的 `builder_skill`，佩戴装备还可能检查节点回调写入的实体标签。`CountSkillTag`／`HasSkillTag` 读取已激活节点的标签，例如武器的 `inspirationgain`。[节点标签计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [配方检查](../../../raw/current/scripts/components/builder.lua#L869-L887) [技能回调](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L93) [技能标签查询](../../../raw/current/scripts/components/skilltreeupdater.lua#L59-L65) [长矛读取](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L46-L64)
- **找技能清理点。** 装备在装备／卸下时刷新，并监听持有者的主模拟技能增删事件。位面防御和亲和直接由节点的激活／停用回调写入或清理；瞬时歌在每次尝试演唱时重新判定资格和消耗。[矛的监听](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L46-L77) [节点修正](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L126-L194) [瞬时歌资格](../../../raw/current/scripts/components/singinginspiration.lua#L179-L190) [付款分支](../../../raw/current/scripts/components/singinginspiration.lua#L241-L251)

## 关键接口

普通技能连线 `connects` 会为后继生成 `must_have_one_of`，显式 `locks` 则生成 `must_have_all_of`。例如战斗圆盾 1 从长矛 3 或头盔 3 任一路接入。下表各装备分支的数字是节点键尾号。三个战歌技能则各自接在单独的根锁之后。[连线与锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L77) [两条前置](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L233-L242) [头盔连线](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L280-L289) [战歌根锁](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L370-L415)

### 长矛、头盔与圆盾

| 节点 | 实际读取位置与边界 |
|---|---|
| `wathgrithr_arsenal_spear_1 → 2` | 战斗长矛系装备态按 `inspirationgain` 标签个数给持有者的灵感获取倍率写入 ×1.25 或 ×1.50，旧持有者移除该装备来源。该倍率由灵感组件的 `OnHitOther` 使用，受击和骑乘各有自己的计算。[节点](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L215-L229) [装备读取](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L46-L77) [倍率](../../../raw/current/scripts/tuning.lua#L7220-L7223) [灵感消费](../../../raw/current/scripts/components/singinginspiration.lua#L102-L152) |
| `wathgrithr_arsenal_spear_3 → 4` | 3 开放 `spear_wathgrithr_lightning`（奔雷矛）配方，并分别连至 4、5、圆盾 1。4 由奔雷矛系的 `aoetargeting` 读取，有技能且武器已充能才开放突刺瞄准。命中回调只给已升级型在目标通过角色 `IsValidVictim` 时修理，每个合格目标回 4 点，每次最多结算两次，突刺收尾清计数并放电。[连线](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L233-L249) [配方](../../../raw/current/scripts/recipes.lua#L192) [瞄准刷新](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L58-L64) [回调接线](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L484-L488) [命中回调与清理](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L174-L205) [命中调用](../../../raw/current/scripts/components/aoeweapon_base.lua#L120-L129) [修理量](../../../raw/current/scripts/tuning.lua#L8100-L8102) |
| `wathgrithr_arsenal_spear_5` | 添加 `spear_lightning_upgradeuser`。约束静电 `moonstorm_static_item` 的 `upgrader` 检查同类升级和操作者标签，普通奔雷矛还要求未装备才能升级。升级替换成 `spear_wathgrithr_lightning_charged`，转移原冷却进度和耐久百分比。充能矛的普通穿戴也检查相同标签，位面伤害基值 20 写在武器自己的配置中。[节点启停](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L252-L258) [标签前缀](../../../raw/current/scripts/constants.lua#L1974) [约束静电](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L311-L312) [执行门槛](../../../raw/current/scripts/components/upgrader.lua#L21-L29) [升级检查与替换](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L244-L269) [充能矛穿戴](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L531-L537) [武器位面配置](../../../raw/current/scripts/prefabs/spear_wathgrithr.lua#L569) [位面基值](../../../raw/current/scripts/tuning.lua#L8096-L8099) |
| `wathgrithr_arsenal_helmet_1 → 2 → 3` | 战斗头盔与统帅头盔按穿戴者的 `helmetcondition` 标签计数令耐久损耗乘 0.90 或 0.80，卸下后刷新掉修正。3 开放 `wathgrithr_improvedhat`（统帅头盔）的配方，再分别通向 4、5 和圆盾 1。[连线](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L263-L289) [耐久倍率](../../../raw/current/scripts/tuning.lua#L7225-L7228) [头盔刷新](../../../raw/current/scripts/prefabs/hats.lua#L1430-L1440) [穿戴与卸下](../../../raw/current/scripts/prefabs/hats.lua#L1457-L1485) [磨损消费](../../../raw/current/scripts/components/armor.lua#L156-L161) [配方](../../../raw/current/scripts/recipes.lua#L193) |
| `wathgrithr_arsenal_helmet_4`、`_5` | 统帅头盔单独检查两项。4 在头盔的 `planardefense` 加 8，受击从装备槽收集；5 给头盔加 `battleborn_repairable`，使角色满血且战斗回复余额达触发条件时可修损坏的头盔，修理量为余额 ×3.5。卸下或技能刷新失活时移除对应修改。[专属分支](../../../raw/current/scripts/prefabs/hats.lua#L1442-L1454) [防御值](../../../raw/current/scripts/tuning.lua#L7233-L7236) [装备特殊防御](../../../raw/current/scripts/components/inventory.lua#L458-L466) [满血结算](../../../raw/current/scripts/components/battleborn.lua#L104-L123) [修理公式](../../../raw/current/scripts/components/battleborn.lua#L1-L8) [修理倍率](../../../raw/current/scripts/tuning.lua#L5003-L5005) |
| `wathgrithr_arsenal_shield_1 → 2` | 1 开放 `wathgrithr_shield` 配方，并增删战斗圆盾装备需要的 `wathgrithrshielduser`。2 由盾牌施法读取，招架传入时长由 1 秒乘 2.5。盾的招架、充能和被动吸收详见 [[reference/prefabs/wathgrithr_shield|战斗圆盾]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L307-L324) [配方](../../../raw/current/scripts/recipes.lua#L196) [装备限制](../../../raw/current/scripts/prefabs/wathgrithr_shield.lua#L195-L201) [穿戴执行](../../../raw/current/scripts/components/inventory.lua#L1266-L1273) [施法](../../../raw/current/scripts/prefabs/wathgrithr_shield.lua#L85-L94) [时长](../../../raw/current/scripts/tuning.lua#L8114-L8117) [倍率](../../../raw/current/scripts/tuning.lua#L7235-L7236) |
| `wathgrithr_arsenal_shield_3` | 盾牌成功招架时记录时间和这次的加成 `clamp(被格挡伤害 × 0.5, 15, 30)`。盾自己的武器伤害函数在 5 秒窗口内把它加进基础伤害。下一次触发此盾的攻击回调就清记录，换用其他武器没有该盾的伤害函数。[盾牌招架、取值与清理](../../../raw/current/scripts/prefabs/wathgrithr_shield.lua#L96-L126) [比例、限值与时长](../../../raw/current/scripts/tuning.lua#L7238-L7240) |

### 骑乘 · `wathgrithr_beefalo_*`

| 节点 | 实际读取位置与边界 |
|---|---|
| 1 → 2 | 1 把正的驯化增量乘 1.15，查询指定操作者，缺省再查当前骑手。2 由皮弗娄牛计算甩人计时读取，把坐骑本次根据驯化、情绪等算出的时间再乘 1.30。[连线](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L335-L351) [正向驯化](../../../raw/current/scripts/components/domesticatable.lua#L110-L127) [甩人时长](../../../raw/current/scripts/prefabs/beefalo.lua#L638-L652) [两项倍率](../../../raw/current/scripts/tuning.lua#L7230-L7231) |
| 2 → 3 → `saddle` | 3 使坐骑 `rideable` 的骑乘任务每 6 秒向骑手送一次 `OnRidingTick(6)`，开始骑乘也会安排首拍。每拍按 0.35 点/秒换算加 2.1，最多补到 50，骑乘时即使已达上限也刷新衰减时钟。严格超过 50 才有第二常驻槽，单靠这支技能补到 50 时仍只有一槽。后继 `saddle` 开放 `saddle_wathgrithr`（战斗鞍具）配方，由鞍具配置承接伤害、速度与吸收。[节点](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L346-L365) [骑乘任务](../../../raw/current/scripts/components/rideable.lua#L17-L41) [骑手变更](../../../raw/current/scripts/components/rideable.lua#L183-L186) [灵感补充](../../../raw/current/scripts/components/singinginspiration.lua#L134-L153) [取值](../../../raw/current/scripts/tuning.lua#L4977-L4983) [槽位](../../../raw/current/scripts/prefabs/wathgrithr.lua#L88-L99) [配方](../../../raw/current/scripts/recipes.lua#L194) [鞍具数据](../../../raw/current/scripts/prefabs/saddle.lua#L350-L357) |

本地人物的骑乘表现还查组标签 `beefalo`。骑乘满足该标签时，角色周期发 `playrideofthevalkyrie`，退出骑乘时取消任务。一级的激活回调可让已经在骑乘的角色刷新判定。动态音乐监听该事件，危险或附近有海盗时跳过播放。[激活回调](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L133-L137) [组标签加入](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L470-L481) [角色周期事件](../../../raw/current/scripts/prefabs/wathgrithr.lua#L107-L127) [事件接线](../../../raw/current/scripts/prefabs/wathgrithr.lua#L154-L158) [音乐监听](../../../raw/current/scripts/components/dynamicmusic.lua#L787) [播放门槛](../../../raw/current/scripts/components/dynamicmusic.lua#L530-L535)

### 战斗与亲和

`wathgrithr_combat_defense`（神秘韧性）是普通根技能。激活时以本体为来源向人物 `planardefense` 增加 5，停用时移除该键。战斗计算把位面防御应用于相应的特殊伤害类型。统帅头盔的 8 点来自装备槽，神秘韧性的 5 点来自角色本体。[根节点](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L420-L426) [增减](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L126-L131) [清理](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L164-L169) [组件挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2700) [防御值计算](../../../raw/current/scripts/components/planardefense.lua#L18-L20) [实际常量](../../../raw/current/scripts/tuning.lua#L7233-L7236) [本体受击](../../../raw/current/scripts/components/combat.lua#L663-L666) [类型防御](../../../raw/current/scripts/components/spdamageutil.lua#L95-L105) [译名与说明](../../../raw/current/scripts/languages/chinese_s.po#L369930-L369937)

| 节点 | 学习前置 | 本体与战歌分别如何生效 |
|---|---|---|
| `wathgrithr_allegiance_shadow` | 已学节点至少 12，客户端成就 `fuelweaver_killed` 为 `"1"`，且已学节点中无 `lunar_favor`。[前置锁](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L430-L453) [击杀锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L159-L171) [互斥锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L231-L242) | 本体加 `player_shadow_aligned`，设对暗影来源受伤 ×0.9、对月亮目标伤害 ×1.1；停用移除标签与同来源修正。黑暗悲歌还需另行制作并唱出，受歌者得到相同方向的 ×0.9 与 ×1.05。[本体](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L139-L149) [停用](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L171-L180) [常量](../../../raw/current/scripts/tuning.lua#L7242-L7245) [歌的修正与技能](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L191-L218) [配方](../../../raw/current/scripts/recipes.lua#L191) |
| `wathgrithr_allegiance_lunar` | 已学节点至少 12，客户端成就 `celestialchampion_killed` 为 `"1"`，且已学节点中无 `shadow_favor`。[前置锁](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L430-L465) [击杀锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L207-L219) [互斥锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L183-L195) | 本体加 `player_lunar_aligned`，设对月亮来源受伤 ×0.9、对暗影目标伤害 ×1.1；停用移除标签与同来源修正。启迪摇篮曲须另行制作并唱出，向受歌者施加相同方向的 ×0.9 与 ×1.05。[本体](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L151-L161) [停用](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L183-L192) [歌曲修正与技能](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L162-L189) [配方](../../../raw/current/scripts/recipes.lua#L190) |

上述倍率由 `damagetyperesist` 对攻击者及其武器的标签查询、`damagetypebonus` 对目标的标签查询；输出取决于实际走入的战斗计算分支。本体亲和的修正来源为角色，战歌的修正来源为 buff 实体。[抗性取值](../../../raw/current/scripts/components/damagetyperesist.lua#L32-L41) [增伤取值](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L47) [受击](../../../raw/current/scripts/components/combat.lua#L644-L646) [持武器攻击](../../../raw/current/scripts/components/combat.lua#L889-L899)

## 关键流程

### 战歌锁怎样打开，学完后在哪里生效？

三把根锁用客户端 `TheGenericKV` 成就记录。在可编辑面板判断时，计数锁比较数值，另两把锁要求值为 `"1"`。只读查看返回 `"question"`。通过开锁条件的节点仍须主动学习。[锁实现](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L110-L122) [三组锁与节点](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L370-L415) [客户端写入](../../../raw/current/scripts/networkclientrpc.lua#L1500-L1512)

| 节点 | 成就写入的实际时机 | 激活后的消费者 |
|---|---|---|
| 战斗之诵 `wathgrithr_songs_instantsong_cd` | 未学该节点时，合格的瞬时歌先扣灵感，再发 `wathgrithr_instantsong_uses` 计数 RPC，计到 10 打开根锁。选目标比计数晚，候选为空也会计数。[扣费与上报](../../../raw/current/scripts/components/singinginspiration.lua#L241-L251) [要求次数](../../../raw/current/scripts/tuning.lua#L7213-L7218) | `CanAddSong` 仍要求达到这首歌的 `DELTA` 且歌纸有充能。通过后走歌纸 `Discharge`，插曲与独白 10 秒，重奏 150 秒。目标选择随后进行，PVP 下重奏可在资格通过后触发冷却，效果为空。[资格](../../../raw/current/scripts/components/singinginspiration.lua#L179-L190) [放电顺序](../../../raw/current/scripts/components/singinginspiration.lua#L241-L251) [即时成本及冷却定义](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L224-L281) [冷却时长](../../../raw/current/scripts/tuning.lua#L7213-L7215) |
| 战斗号子罐 `wathgrithr_songs_container` | 未学该节点的 `battlesinger` 接收歌纸时，歌纸回调扫描其库存里的 `battlesong` 物品，按 prefab 去重。至少六种才写 `wathgrithr_container_unlocked`。重复六张同曲只计一种。[进库存回调](../../../raw/current/scripts/prefabs/battlesongs.lua#L78-L102) [库存扫描](../../../raw/current/scripts/components/inventory.lua#L638-L665) [种类门槛](../../../raw/current/scripts/tuning.lua#L7218) | 配方读取该节点。技能增删 `battlesongcontaineruser`，普通打开动作读取罐的 `container.restrictedtag`，控制玩家使用。容器条目见 [[reference/prefabs/character-containers|角色专属容器]]。[配方](../../../raw/current/scripts/recipes.lua#L195) [标签](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L395-L400) [容器限制](../../../raw/current/scripts/prefabs/battlesong_container.lua#L110-L114) [打开门槛](../../../raw/current/scripts/actions.lua#L1090-L1099) |
| 返场表演 `wathgrithr_songs_revivewarrior` | 由薇格弗德吹响牛角时，`instrument:Play` 调用牛角的 `OnPlayHorn`。尚未学该节点的 `battlesinger` 才写 `wathgrithr_horn_played`。[乐器执行](../../../raw/current/scripts/components/instrument.lua#L34-L45) [牛角回调](../../../raw/current/scripts/prefabs/horn.lua#L51-L59) [接线](../../../raw/current/scripts/prefabs/horn.lua#L91-L93) | 同时开放战士重奏（`battlesong_instant_revive`）的制作和演唱资格。通过资格后的灵感消耗与目标筛选见 [[reference/prefabs/wathgrithr#灵感怎样获得和消耗|灵感怎样获得和消耗]]。[配方](../../../raw/current/scripts/recipes.lua#L188-L191) [演唱技能要求](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L278-L283) |

三个节点的简中名称见[战斗号子罐](../../../raw/current/scripts/languages/chinese_s.po#L369950-L369952)、[战斗之诵](../../../raw/current/scripts/languages/chinese_s.po#L369965-L369967)、[返场表演](../../../raw/current/scripts/languages/chinese_s.po#L369980-L369982)。装备名称见[奔雷矛](../../../raw/current/scripts/languages/chinese_s.po#L352570-L352577)、[统帅头盔与战斗圆盾](../../../raw/current/scripts/languages/chinese_s.po#L354690-L354697)、[战斗鞍具](../../../raw/current/scripts/languages/chinese_s.po#L351700-L351702)。

## 验证记录

- 源码审阅于 2026-12-01，Steam buildid 26797476。核对五组节点、前置与配方、成就上报、战歌支付、骑乘、装备效果和亲和修正的消费者。
- 未覆盖成就数据跨服务器迁移、不同存档下的重连时序、模组套用效果及活动模式。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制索引]]。
