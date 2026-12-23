---
title: "大理石雕像、竖琴雕像与麦斯威尔雕像"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "大理石雕像按外观掉草图，麦斯威尔雕像给固定草图，竖琴与麦斯威尔雕像可能因藤蔓预扣采掘量。荆棘密布的雕像放置和定时补充蔷薇，采到低档掉大理石后保留。"
aliases: ["statue_marble", "statue_marble_muse", "statue_marble_pawn", "statueharp", "statuemaxwell", "大理石雕像", "竖琴雕像", "麦斯威尔雕像", "挖雕像掉大理石", "大理石雕像掉什么草图", "雕像藤蔓", "statueharp_hedgespawner", "荆棘密布的雕像", "蔷薇刷新"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/statue_marble.lua", "prefabs/statueharp.lua", "prefabs/statuemaxwell.lua", "map/layouts.lua", "map/static_layouts/sculptures_1.lua", "map/static_layouts/maxwell_5.lua", "components/lootdropper.lua", "components/workable.lua", "components/chessunlocks.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/statueharp_hedgespawner.lua", "prefabs/hedgehound_bush.lua", "prefabs/hound.lua", "prefabs/forest.lua", "components/timer.lua", "components/retrofitforestmap_anr.lua", "map/rooms/forest/terrain_forest.lua", "map/maptags.lua", "map/static_layouts/charlie_2.lua", "map/storygen.lua", "map/graphnode.lua", "savefileupgrades.lua", "gamelogic.lua", "prefabs/world.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大理石雕像、竖琴雕像与麦斯威尔雕像

## 快速判断

- 大理石、普通竖琴与麦斯威尔雕像可用镐挖，挖尽会移除并给两件[[reference/prefabs/basic-mineral-materials#获取途径与入栏路径|大理石]]。第三件走概率判定，最后作业者仍有效时按其幸运值修正。对应的草图由雕像种类和外观决定。草图怎么交给陶轮见[[reference/prefabs/sculptingtable#草图材料与塑像结算|草图与塑像结算]]。[大理石雕像掉落](../../../raw/current/scripts/prefabs/statue_marble.lua#L42-L69) [竖琴雕像掉落](../../../raw/current/scripts/prefabs/statueharp.lua#L15-L20) [麦斯威尔雕像掉落](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L16-L22) [几率结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)
- [荆棘密布的雕像](#荆棘密布的雕像)留作蔷薇生成点。采到低档时一次性掉矿并停采，附近蔷薇开始变狼才触发补放计时。[采掘与计时](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L92-L115) [灌木发送事件](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L36-L52)

## 大理石雕像

三个注册共用工厂，并覆写显示名为 `statue_marble` 的「大理石雕像」。`statue_marble` 可随机取四个外观编号。专用注册 `statue_marble_muse` 新建时固定 1 号，`statue_marble_pawn` 新建时固定 4 号。`Sculptures_1` 直接摆放两种专用注册，`Sculptures_5` 有通用注册入口。保存外观编号，读档恢复 1 或 4 号时还将实例的 prefab 名改为相应专用注册。[覆写与读取](../../../raw/current/scripts/prefabs/statue_marble.lua#L134-L145) [显示名解析](../../../raw/current/scripts/entityscript.lua#L687-L692) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352845-L352847) [四外观](../../../raw/current/scripts/prefabs/statue_marble.lua#L83-L94) [存读档](../../../raw/current/scripts/prefabs/statue_marble.lua#L106-L119) [实例改名](../../../raw/current/scripts/entityscript.lua#L840-L843) [两专用工厂及注册](../../../raw/current/scripts/prefabs/statue_marble.lua#L180-L201) [专用布局](../../../raw/current/scripts/map/static_layouts/sculptures_1.lua#L120-L131) [通用布局](../../../raw/current/scripts/map/layouts.lua#L959-L964)

| 注册与外观 | 挖尽时额外草图 |
| --- | --- |
| `statue_marble_muse` 新建 1 号，通用 1 或 2 号 | `chesspiece_muse_sketch` |
| `statue_marble_pawn` 新建 4 号，通用 4 号 | `chesspiece_pawn_sketch` |
| 通用 3 号 | 无草图 |

默认 `MINE` 工作量为 10 点，保存剩余量并在读档时重算外观。挖尽给两块大理石，第三块基础概率 30%。有草图的外观同时发送 `ms_unlockchesspiece`，世界组件解除该外观对应草图的供给锁。雕像自身的草图由实时掉落设置写入固定表。[外观与采尽](../../../raw/current/scripts/prefabs/statue_marble.lua#L28-L77) [固定草图](../../../raw/current/scripts/prefabs/statue_marble.lua#L96-L102) [采掘装配](../../../raw/current/scripts/prefabs/statue_marble.lua#L153-L171) [工作量基准](../../../raw/current/scripts/tuning.lua#L861) [掉落设置时点](../../../raw/current/scripts/components/lootdropper.lua#L186-L191) [解锁配置](../../../raw/current/scripts/components/chessunlocks.lua#L13-L21) [世界解锁](../../../raw/current/scripts/components/chessunlocks.lua#L72-L93)

## 竖琴雕像

`statueharp` 实显「竖琴雕像」。例如与麦斯威尔雕像共同摆在 `maxwell_5` 布局。采矿基准 10 点，挖尽掉两块大理石，第三块的基础概率为 30%。剩余工作量存档，读档时按剩余量重算高、中、低档外观。相近的生成器变体见[荆棘密布的雕像](#荆棘密布的雕像)。[注册](../../../raw/current/scripts/prefabs/statueharp.lua#L133) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352830-L352832) [共同布局](../../../raw/current/scripts/map/static_layouts/maxwell_5.lua#L69-L80) [掉落](../../../raw/current/scripts/prefabs/statueharp.lua#L15-L20) [采尽与读档刷新](../../../raw/current/scripts/prefabs/statueharp.lua#L42-L59) [装配](../../../raw/current/scripts/prefabs/statueharp.lua#L110-L124)

## 荆棘密布的雕像

`statueharp_hedgespawner` 简中名为「荆棘密布的雕像」。公共端建联网障碍、藤蔓外观和地图图标，附 `statue`、`hedgespawner` 标签。主模拟接上 `lootdropper`、`inspectable`、`workable`、`timer` 及作祟与玫瑰 helper。[注册](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L216) [构造与端分界](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L150-L207) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352835-L352837)

- **新地图布局。** 普通地表森林房间带 `StatueHarp_HedgeSpawner` 标签。共享的标签状态首次消费时返回 `Charlie2` 静态布局，若 `stageplays=never` 则跳过。图节点消费标签生成的静态布局记录，具有该 prefab 的图层对象落为实体。[房间标签](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L2-L5) [一次性标签](../../../raw/current/scripts/map/maptags.lua#L149-L160) [布局映射](../../../raw/current/scripts/map/layouts.lua#L439-L440) [布局对象](../../../raw/current/scripts/map/static_layouts/charlie_2.lua#L49-L61) [标签写入布局](../../../raw/current/scripts/map/storygen.lua#L1175-L1186) [布局消费](../../../raw/current/scripts/map/graphnode.lua#L273-L276)
- **旧档补放。** 地表存档经过存档数据版本 5.13 的升级项时写入 A Little Drama 补放旗标，地表组件载入旗标并在世界 `PostInit` 阶段尝试放置。受 `stageplays=never` 和候选节点存在约束，雕像优先按指定地皮尝试，失败后在同批候选节点改用通用放置过滤。两轮均要求落点附近无实体和建筑，尝试耗尽只记失败；档案保存不继续携带此次旗标。[版本升级](../../../raw/current/scripts/gamelogic.lua#L1022-L1042) [地表旗标](../../../raw/current/scripts/savefileupgrades.lua#L2-L14) [5.13 项](../../../raw/current/scripts/savefileupgrades.lua#L1247-L1250) [读旗标](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1953-L1958) [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L673) [世界初始化分发](../../../raw/current/scripts/prefabs/world.lua#L335-L346) [初始化执行](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1595-L1598) [门禁与节点](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L923-L967) [地皮与回退](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L994-L1011) [放置消费](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L48-L88) [保存](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1929-L1931)
- **首次放株与定时补放。** 构造排零时长 `primehounds`，首次触发时写 `charlie_test` 并放一批。每批打乱服装配对取两行，按四件物品分别放四株，骑士祭坛激活时再加入公主服和面具各一株。按半径 4 的环形角取点，步行偏移查找失败则用同角度的原始偏移。原位持续保持蔷薇，变狼启动时向 6 单位内的生成器发事件；收到的雕像若还没有 `hedgerespawn`，排一天后放下一批。计时到点直接放新批次。灌木携带的服饰随变身交给蔷薇狼，狼死亡时才掉落。参见 [[reference/prefabs/hedgehound-bush]]。[批次内容与位置](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L44-L90) [计时链](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L111-L148) [构造接线](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L192-L202) [一天常量](../../../raw/current/scripts/tuning.lua#L6913) [变形通知和奖励移交](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L36-L69) [服饰结算](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)
- **采矿与恢复。** 初始采矿量 10，剩余量低于三分之一即掉两块大理石并掷第三块的 30% 基础机会，然后关闭采矿。雕像留场，补放接线仍有效。`workable` 保存剩余量，读档会重走外观及停采回调。宿主先用 `OnPreLoad` 恢复是否已结算矿物，再读组件数据，`OnLoad` 恢复 `charlie_test` 以跳过已完成的首次放株，`timer` 重建旧档记录的未完计时。[矿表](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L37-L42) [外观与停采](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L92-L109) [工作量](../../../raw/current/scripts/tuning.lua#L861) [存档接线](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L124-L140) [读档顺序](../../../raw/current/scripts/entityscript.lua#L1996-L2021) [计时读写](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 麦斯威尔雕像

`statuemaxwell` 实显「麦斯威尔雕像」。采矿基准 10 点。受击后若仍有工作量，会先播对应档位的命中动画。挖尽时播放碎裂特效并发送 `formal` 棋子的世界解锁事件，固定掉 `chesspiece_formal_sketch` 和两块大理石，第三块基础概率为 33%。该工厂未开启 `workable.savestate`，读档从构造的工作量起算，再经过藤蔓检测。[注册](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L133) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352840-L352842) [掉落](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L16-L22) [采尽与命中](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L44-L61) [工厂挂载](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L109-L124) [默认存档关闭](../../../raw/current/scripts/components/workable.lua#L33-L35) [组件存读档](../../../raw/current/scripts/components/workable.lua#L106-L120)

### 藤蔓与预损

竖琴和麦斯威尔雕像都在主模拟排零延时检测。首次检测有 50% 概率加藤蔓。命中这一步后，第二次以 50% 概率检测，通过且仍是满工作量时，才由世界作为作业者扣随机 1–8 点。存下的藤蔓会恢复。两工厂的读档条件都只在保存的 `charlie_test` 为假或空时才抄回它，已存的真值不会阻止构造任务重新检定。[竖琴检测](../../../raw/current/scripts/prefabs/statueharp.lua#L22-L40) [竖琴存读档](../../../raw/current/scripts/prefabs/statueharp.lua#L62-L79) [麦斯威尔检测](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L24-L42) [麦斯威尔存读档](../../../raw/current/scripts/prefabs/statuemaxwell.lua#L63-L80)

## 验证记录

- 已按 Steam build 26474873 核对五个注册、实显、布局、实际采矿和草图掉落、藤蔓检测与存读档。
- Steam build 26797476 核对 `statueharp_hedgespawner` 构造、简中名、新图布局、旧档补放、初次及后续放株、采矿和恢复顺序。既有 Lua 证据字节一致，既有简中锚的文字和行号一致。
- 未逐个核验其他世界雕像、饰品来源或制陶成品的激活。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
