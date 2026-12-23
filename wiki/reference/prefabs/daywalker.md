---
title: "梦魇疯猪与拾荒疯猪（daywalker、daywalker2）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查洞穴梦魇疯猪的场地标记、震柱与砸地地陷，地表拾荒疯猪的翻堆出场，以及在册已败个体移除后的分片轮转。"
aliases: ["daywalker", "daywalker2", "daywalkerspawningground", "daywalker_sinkhole", "梦魇疯猪", "拾荒疯猪", "梦魇疯猪怎么释放", "梦魇疯猪砸地", "拾荒疯猪怎么召唤", "疯猪洞穴地表轮转", "疯猪掉落", "拾荒疯猪武器存档"]
tags: [prefab, creature, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/daywalker.lua", "prefabs/daywalker2.lua", "prefabs/daywalker_pillar.lua", "prefabs/daywalkerspawningground.lua", "prefablist.lua", "map/rooms/cave/mud.lua", "map/terrain.lua", "components/retrofitcavemap_anr.lua", "prefabs/eyeofterror_sinkhole.lua", "components/workable.lua", "prefabs/junk_pile_big.lua", "prefabs/cave.lua", "prefabs/forest.lua", "prefabs/shard_network.lua", "prefabs/daywalker2_items.lua", "components/daywalkerspawner.lua", "components/forestdaywalkerspawner.lua", "components/shard_daywalkerspawner.lua", "components/despawnfader.lua", "components/health.lua", "components/lootdropper.lua", "components/wagpunk_manager.lua", "entityscript.lua", "mainfunctions.lua", "gamelogic.lua", "shardnetworking.lua", "simutil.lua", "componentutil.lua", "standardcomponents.lua", "stategraphs/SGdaywalker_imprisoned.lua", "stategraphs/SGdaywalker.lua", "stategraphs/SGdaywalker2_buried.lua", "stategraphs/SGdaywalker2.lua", "brains/daywalkerbrain.lua", "brains/daywalker2brain.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 梦魇疯猪与拾荒疯猪（daywalker、daywalker2）

## 快速判断

- 两个 Boss 注册共用跨分片遭遇进度。洞穴由世界组件布置囚禁场，地表在有资格时由大型垃圾堆生成埋伏实体。主分片在收到在册已败个体移除后的同步时切换下一站。[洞穴布场](../../../raw/current/scripts/components/daywalkerspawner.lua#L79-L122)、[地表生成](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L333)、[轮转监听](../../../raw/current/scripts/components/shard_daywalkerspawner.lua#L42-L77)
- 接入时分别保留场景宿主、实体阶段与世界记录。洞穴靠柱引用重接囚徒，地表靠垃圾堆重建埋伏；获释后的拾荒疯猪自行保存。战斗完整流程横跨生成、换场、战利品和清场，下面按这几个入口定位。[柱读档](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L624-L637)、[堆存读](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L412-L439)、[获释](../../../raw/current/scripts/prefabs/daywalker2.lua#L825-L854)

## 注册与构造

| 注册名 | 工厂与初始化 | 证据 |
|---|---|---|
| `daywalker` 梦魇疯猪 | 主模拟工厂默认已敌对，安装战斗图与 Brain。洞穴场景随后由柱子的 `SetPrisoner` 调用 `MakeChained`，设无敌、记牢房地点、切囚禁图并移除 Brain。 | [注册](../../../raw/current/scripts/prefabs/daywalker.lua#L1305)、[初始状态与加载](../../../raw/current/scripts/prefabs/daywalker.lua#L1245-L1256)、[安装](../../../raw/current/scripts/prefabs/daywalker.lua#L1298-L1300)、[柱回调](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L318-L334)、[囚禁](../../../raw/current/scripts/prefabs/daywalker.lua#L855-L895)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344730-L344732) |
| `daywalker2` 拾荒疯猪 | 主模拟工厂默认未敌对，安装战斗图与 Brain。垃圾堆绑定时调用 `MakeBuried`，设无敌、静态质量和 `persists = false`，撤掉 Brain 并切埋伏图。 | [注册](../../../raw/current/scripts/prefabs/daywalker2.lua#L1341-L1342)、[初始状态](../../../raw/current/scripts/prefabs/daywalker2.lua#L1236-L1245)、[加载](../../../raw/current/scripts/prefabs/daywalker2.lua#L1279-L1281)、[埋伏](../../../raw/current/scripts/prefabs/daywalker2.lua#L746-L821)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344735-L344737) |
| `daywalker2_buried_fx` | 同厂附带的联网埋伏垃圾分层 FX，复用 [[reference/prefabs/gestalt_trail#挂接跟随与清理|外围 FX 族的挂接、跟随与清理]]。埋伏时生成三个实例，各开一个符号层。实体父挂垃圾堆，`Follower` 跟随疯猪的对应符号。获释时显式移除这组 FX。 | [生成](../../../raw/current/scripts/prefabs/daywalker2.lua#L800-L815)、[移除](../../../raw/current/scripts/prefabs/daywalker2.lua#L856-L865)、[高亮与工厂](../../../raw/current/scripts/prefabs/daywalker2.lua#L1288-L1342) |

## 场景生成与释放

### 洞穴选址与震柱

`daywalkerspawningground` 是只加 Transform 的非联网场地标记。构造时立即向世界上报自己，洞穴的 `daywalkerspawner` 对同一实体去重，标记移除时从候选表注销。标记沿用实体默认的持久化，世界读档重建它时由工厂重新上报；生成器保存刷新天数、强度和遭遇首领引用，候选表由登记重建。简中 `.po` 的精确 `STRINGS.NAMES.DAYWALKERSPAWNINGGROUND` 无条目。[加载](../../../raw/current/scripts/prefablist.lua#L349)、[标记注册](../../../raw/current/scripts/prefabs/daywalkerspawningground.lua#L7-L22)、[洞穴资源](../../../raw/current/scripts/prefabs/cave.lua#L134)、[候选增删](../../../raw/current/scripts/components/daywalkerspawner.lua#L1-L37)、[持久化默认](../../../raw/current/scripts/entityscript.lua#L220-L224)、[保存门禁](../../../raw/current/scripts/mainfunctions.lua#L1113-L1120) · [读档重建 Prefab](../../../raw/current/scripts/mainfunctions.lua#L465-L469)、[生成器存读](../../../raw/current/scripts/components/daywalkerspawner.lua#L241-L275)

新洞穴的 `LightPlantField` 房间配置一个场地标记，常规放置只准 `MUD`。老洞穴在启用 `retrofit_daywalker_content` 且世界找不到已存在的标记时尝试补点，先搜 `LightPlantField`，失败后追加其他房间类型，仍找不到才进入允许所有地块类型的兜底。[房间配置](../../../raw/current/scripts/map/rooms/cave/mud.lua#L10-L19)、[地块限制](../../../raw/current/scripts/map/terrain.lua#L132-L138)、[旧图补点](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L860-L908)

1. 洞穴挂 `daywalkerspawner`，场地标记 `daywalkerspawningground` 上报候选。已登记且未移除的候选经打乱，优先试周边 3×3 格可用、严格小于 35 距离内无可见玩家、附近无塌陷阻挡物、结构与阻挡物计数为零的点。玩家检查未传存活筛选，可见的鬼魂也参与。其次选符合前三项且结构等计数最低的点。仍选不到时，在随机标记的 5、10、15 距离处尝试可走偏移。偏移检查地形和点对点传送许可，关闭视线检查，跳过首轮的玩家、结构和塌陷阻挡物复查。偏移也失败时保留原标记坐标；只要返回了坐标，外层会对齐到瓦片中心再布场。没有任何标记时返回空。[洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L552)、[标记上报](../../../raw/current/scripts/prefabs/daywalkerspawningground.lua#L7-L22)、[登记](../../../raw/current/scripts/components/daywalkerspawner.lua#L20-L37)、[半径与地形](../../../raw/current/scripts/components/daywalkerspawner.lua#L50-L76)、[候选及回退](../../../raw/current/scripts/components/daywalkerspawner.lua#L125-L190)、[玩家距离](../../../raw/current/scripts/simutil.lua#L159-L171)、[偏移过滤](../../../raw/current/scripts/simutil.lua#L330-L346)、[传送许可](../../../raw/current/scripts/componentutil.lua#L1390-L1407)
2. 布场先生成 `daywalker`，再在 2.5 格内按目标类别清场。带 `workable` 的结构和符合工作条件的目标走 `Destroy(daywalker)`，无 `workable` 的结构及落入植物／树分支的目标直接移除，特定工作摧毁后残留的树桩也移除。最后在半径 1.5 格的位置生成三根 [[reference/prefabs/daywalker-pillar|开裂的柱子]] 并绑定囚徒。[清场过滤](../../../raw/current/scripts/components/daywalkerspawner.lua#L39-L58)、[布场顺序](../../../raw/current/scripts/components/daywalkerspawner.lua#L79-L122)
3. 柱子的硬质挖掘与共振见 [[reference/prefabs/daywalker-pillar#挖掘降档与震柱释放|挖掘降档与震柱释放]]。囚禁图检查当前仍绑定囚徒的附近柱子，至少一根共振且闲置数为零后进入断链。动画中先通知柱子断链并生成寄生暗影，动画结束才切到获释的疲惫态。脱困后的受虫骚扰和敌对恢复见 [[reference/stategraphs/SGdaywalker#断链与恢复敌对|梦魇疯猪状态图]]。[计数](../../../raw/current/scripts/prefabs/daywalker.lua#L51-L65)、[断链判定](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L8-L11)、[断链顺序](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L395-L418)

### 地表翻堆与再埋

1. 地表 `forestdaywalkerspawner` 的周期逻辑可在地点和倒计时允许时向 `wagpunk_manager` 获取并标记大型垃圾堆。标记调用使堆待摇动，实际生成在首次合格的翻找完成回调中。已锁堆时，无参 `CanSpawnFromJunk` 直接放行，翻找发生的堆无须与锁定堆比对身份。尚无锁堆时还须无在册疯猪、分片位置为 `forestjunkpile` 且倒计时已归零。[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L721)、[锁堆与门禁](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L17-L79)、[待摇动](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L448-L475)、[翻找生成](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L312-L333)
2. 首次生成在离翻找者最近的一侧并登记世界移除监听。随后两次有效翻找推进埋伏档位。第 1 档变第 2 档，第 2 档释放。每名翻找者记开始时的档位，结束时若档位已变则忽略本次推进，避免并发翻找把两档一次结算。释放把疯猪挪到堆边，清堆的阶段引用，并在落点附近发击退；`MakeFreed` 恢复持久化、战斗组件、战斗图与 Brain。[开始记档](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L181-L198)、[释放](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L255-L287)、[翻找判定](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L333)、[恢复接线](../../../raw/current/scripts/prefabs/daywalker2.lua#L825-L867)
3. 获释后初始未敌对。受到攻击可改战斗目标，取得新目标才打开敌对与周期选敌。翻堆盗取也可触发威胁：活跃、未敌对、未埋、未败、未睡，且 2 秒节流期已过，才计一次；半天无后续计数归零，第 4 次有效计数改设盗取者为目标。传送事件另可在堆存在且状态允许时将获释个体重新埋下，或将埋伏个体直接释放。[受击与进入敌对](../../../raw/current/scripts/prefabs/daywalker2.lua#L580-L622)、[警告计数](../../../raw/current/scripts/prefabs/daywalker2.lua#L672-L709)、[传送分支](../../../raw/current/scripts/prefabs/daywalker2.lua#L977-L1016)、[堆端再埋与释放](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L492-L528)

## 分片轮转

- 主分片的 `shard_daywalkerspawner` 保存位置名，用网络变量维护 `cavejail` 和 `forestjunkpile`，初始为 `cavejail`。两侧世界生成组件各自监视在册疯猪；其 `onremove` 见 `defeated` 才提升该侧强度（最高 2）并发送同一个 `Shard_SyncBossDefeated("daywalker")`。主分片接事件切换位置，下一次遭遇从另一侧重新生成。洞穴强度档还会在囚禁图中选择再囚禁台词。[分片挂载](../../../raw/current/scripts/prefabs/shard_network.lua#L39)、[位置与事件](../../../raw/current/scripts/components/shard_daywalkerspawner.lua#L11-L37)、[切换、存档与初值](../../../raw/current/scripts/components/shard_daywalkerspawner.lua#L42-L89)、[同步入口](../../../raw/current/scripts/shardnetworking.lua#L222-L230)、[洞穴记录](../../../raw/current/scripts/components/daywalkerspawner.lua#L194-L229)、[地表记录](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L56-L90)、[再囚禁台词](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L44-L53)
- 开关 `SPAWN_DAYWALKER` 控制两侧注册世界周期监听和零计时的初始化尝试。洞穴计时初值为零，地表初值为 `DAYWALKER_RESPAWN_DAYS_COUNT`（当前为 10）。周期逻辑在前置条件允许时递减，调用开始时若仍大于零则减一并返回；零计时进入布场或锁堆尝试。洞穴布场成功或地表锁堆成功后重置各自计时。洞穴侧有分片组件时还要求位置为 `cavejail`。[洞穴初值及周期](../../../raw/current/scripts/components/daywalkerspawner.lua#L6-L17)、[洞穴尝试与开关](../../../raw/current/scripts/components/daywalkerspawner.lua#L194-L238)、[地表初值](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L1-L7)、[地表周期](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L56-L78)、[地表开关](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L97-L105)、[当前调参](../../../raw/current/scripts/tuning.lua#L6932-L6936)

## 战斗阶段与战利品

| 对象 | 生命比例与实际使用 |
|---|---|
| 梦魇疯猪 | 敌对且降到 99.9% 启用疲惫积累、关闭主动追踪，80% 恢复追踪并启用其冷却，50% 解锁落击并停追踪冷却，30% 可触发起身攻击且重新启用冷却。伤害／命中过程见 [[reference/stategraphs/SGdaywalker#扑击疲惫与落击|扑击、疲惫与落击]]。[宿主阶段](../../../raw/current/scripts/prefabs/daywalker.lua#L633-L697)、[阶段触发注册](../../../raw/current/scripts/prefabs/daywalker.lua#L1211-L1214) |
| 拾荒疯猪 | 至 75% 可多持，至 50% 可连翻；`GetNextItem` 还检查当前可用武器、`multiwield` 计时和堆是否有炮。垃圾堆在唤醒时检查天体英雄击败次数大于零，满足后开放炮候选。挑选与实际拾取分属 [[reference/mechanisms/ai/daywalkerbrain#拾荒疯猪的候选与重评|Brain]] 和 [[reference/stategraphs/SGdaywalker2#翻堆取武器与攻击执行|状态图]]。[阶段](../../../raw/current/scripts/prefabs/daywalker2.lua#L469-L508)、[候选](../../../raw/current/scripts/prefabs/daywalker2.lua#L247-L292)、[垃圾堆开放炮](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L477-L483) |

- 两个主工厂都设置生命下限 1。世界填充外，`minhealth` 回调只会让当前敌对、未被囚禁或埋伏且尚未败北的个体设 `defeated`。战斗图见该标记才进 `defeat`，随后第 36 帧在尚未掉落时设 `looted`、恢复先暂停的 `despawn` 并结算本体掉表。处于非敌对状态时，触及生命下限保留 1 点生命。[梦魇生命下限](../../../raw/current/scripts/prefabs/daywalker.lua#L1195-L1198)、[拾荒生命下限](../../../raw/current/scripts/prefabs/daywalker2.lua#L1178-L1182)、[生命实现](../../../raw/current/scripts/components/health.lua#L566-L592)、[事件派发](../../../raw/current/scripts/entityscript.lua#L1312-L1335)、[梦魇宿主](../../../raw/current/scripts/prefabs/daywalker.lua#L802-L806)、[囚禁摘除监听](../../../raw/current/scripts/prefabs/daywalker.lua#L855-L870)、[梦魇图事件](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L122-L126)、[梦魇计时](../../../raw/current/scripts/prefabs/daywalker.lua#L961-L979)、[拾荒宿主](../../../raw/current/scripts/prefabs/daywalker2.lua#L654-L658)、[埋伏摘除监听](../../../raw/current/scripts/prefabs/daywalker2.lua#L746-L781)、[拾荒图事件](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L112-L116)、[拾荒计时](../../../raw/current/scripts/prefabs/daywalker2.lua#L871-L893)、[梦魇第 36 帧](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1654-L1670)、[拾荒第 36 帧](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2285-L2327)
- 梦魇掉落表含四条必出的纯粹恐惧及额外概率条目、三件蓝图及雕像草图；掉表设置时若已无 `prison` 记忆，再加绝望石支柱脚手架蓝图。该记忆由囚禁时设置，柱移除事件查不到其余仍绑定的相关柱才清除。柱体的绝望石由 [[reference/prefabs/daywalker-pillar#绝望石掉落与柱体清理|柱体掉表]] 独立结算。[掉表](../../../raw/current/scripts/prefabs/daywalker.lua#L29-L44)、[纯粹恐惧简中](../../../raw/current/scripts/languages/chinese_s.po#L346720-L346722)、[牢房记忆](../../../raw/current/scripts/prefabs/daywalker.lua#L891-L895)、[清除条件](../../../raw/current/scripts/prefabs/daywalker.lua#L67-L82)、[动态追加](../../../raw/current/scripts/prefabs/daywalker.lua#L1100-L1103)
- 拾荒的常规掉表含四条必出废料、视界扩展器、雕像草图及概率条目。另抽一件：月裂隙启用时，以四种蓝图为基础池，有 16 距离内玩家尚未掌握的配方则等权缩到这些蓝图；否则按基础池抽。月裂隙未启用时，这次单抽给 `wagpunkbits_kit`，常规表照常结算。战斗图在败北时另处理装备掉落。[常规表](../../../raw/current/scripts/prefabs/daywalker2.lua#L46-L58)、[视界扩展器简中](../../../raw/current/scripts/languages/chinese_s.po#L351795-L351797)、[单抽设置](../../../raw/current/scripts/prefabs/daywalker2.lua#L1018-L1058)、[两表挂接](../../../raw/current/scripts/prefabs/daywalker2.lua#L1217-L1219)、[合并抽取](../../../raw/current/scripts/components/lootdropper.lua#L186-L226)

### 梦魇疯猪砸地

洞穴个体的 `attack_slam` 第 26 帧在自己当时的位置创建 `daywalker_sinkhole` 并立即发送 `docollapse`。同帧另按宿主战斗逻辑结算范围伤害，命中记录去掉仍有效的 `smallcreature` 后还有条目才作命中疲惫调整。简中 `.po` 的精确 `STRINGS.NAMES.DAYWALKER_SINKHOLE` 无条目。工作范围及存读见 [[reference/prefabs/eyeofterror#地陷与修复|三种地陷的共用机制]]。[注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L226) · [跨帧状态](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1429-L1448) · [第 26 帧](../../../raw/current/scripts/stategraphs/SGdaywalker.lua#L1531-L1553)

开裂的柱子在 `daywalker_sinkhole` 将工作量扣至零时跳过 `OnWorked` 里的保留 1 点工作量和震柱逻辑，接着由 `workable` 的完成路径调用柱子的倒塌和掉落回调。[摧毁入口](../../../raw/current/scripts/components/workable.lua#L73-L77) · [完成判定](../../../raw/current/scripts/components/workable.lua#L148-L169) · [柱工作回调](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L467-L477) · [柱工作完成](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L554-L570)

## 存读档与清场

| 阶段 | 恢复与清理 |
|---|---|
| 洞穴囚禁／获释 | 囚禁关系由柱的 `LoadPostPass` 找回囚徒并重跑 `SetPrisoner`；获释关联找回则订阅移除，两个引用均缺则移除柱。宿主保存敌对和掉落标志并在读档后重联可找到的寄生虫。仍未被重置为囚禁时，按寄生虫关联、敌对、击败状态走骚扰或疲惫恢复。[柱读档](../../../raw/current/scripts/prefabs/daywalker_pillar.lua#L624-L637)、[疯猪读档](../../../raw/current/scripts/prefabs/daywalker.lua#L989-L1035) |
| 地表埋伏／获释 | 埋伏实体关闭自身持久化，堆保存侧位、埋伏档和受伤时的生命比例；读档用同一注册工厂重建埋伏，只有侧位且档为空时保留已释放标记。埋伏时堆移除会移除疯猪，释放时撤该监听。获释后宿主自行保存敌对、已掉落、装备名与剩余次数，并用生命比例回设阶段。[埋伏挂接](../../../raw/current/scripts/prefabs/daywalker2.lua#L746-L755)、[堆绑定](../../../raw/current/scripts/prefabs/daywalker2.lua#L817-L821)、[释放撤线](../../../raw/current/scripts/prefabs/daywalker2.lua#L825-L867)、[堆重建](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L84-L104)、[堆存读](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L412-L439)、[宿主存读](../../../raw/current/scripts/prefabs/daywalker2.lua#L905-L951) |
| 地表装备恢复 | 敌对，或已败但还未掉落时，读档用正数剩余次数筛选应恢复的装备。实际 `SetEquip(action, item, uses)` 给每项写入当前 `DAYWALKER2_ITEM_USES`，所以成功恢复的装备回到配置次数。[恢复筛选](../../../raw/current/scripts/prefabs/daywalker2.lua#L941-L950)、[赋值](../../../raw/current/scripts/prefabs/daywalker2.lua#L295-L333)、[次数配置](../../../raw/current/scripts/tuning.lua#L6987) |
| 两侧世界记录 | 两侧分别存剩余日、强度和可能的实体 GUID，地表还记录待摇动的大堆 GUID。标准世界保存会跳过 `persists = false` 的埋伏实体，原 GUID 没有实体存档记录。堆读档另用 `SpawnPrefab` 重建埋伏对象，地表生成器的 `LoadPostPass` 只凭原 GUID 重挂监听，所以该路径不会把重建对象重新纳入移除监视。[洞穴存读](../../../raw/current/scripts/components/daywalkerspawner.lua#L241-L275)、[地表存读](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L107-L155)、[保存实体过滤](../../../raw/current/scripts/mainfunctions.lua#L1117-L1137)、[只登记可保存的 GUID](../../../raw/current/scripts/mainfunctions.lua#L1211-L1217)、[读档引用映射](../../../raw/current/scripts/mainfunctions.lua#L485-L491)、[世界读档后处理](../../../raw/current/scripts/gamelogic.lua#L613-L629) |
| 地表重建后的查询 | 上述重建路径下，生成器的 `daywalker` 仍为 `nil`，`HasDaywalker()` 与垃圾场管理器的 `IsWerepigInCharge()` 都返回假。此时 `CanSpawnFromJunk()` 不因该重建个体而拒绝生成。后续能否再生成仍取决于标记状态，或无标记时的位置与剩余天数，以及翻找的垃圾堆自身是否符合条件。[在册查询](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L93-L95)、[管理器消费](../../../raw/current/scripts/components/wagpunk_manager.lua#L319-L331)、[放行门禁](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L34-L54)、[堆端翻找](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L312-L333) |
| 击败标记与退场 | 宿主读档遇 `despawn` 计时就恢复已败分支。拾荒疯猪在本分支用 `MakeDefeated(true)`，允许从默认未敌对状态恢复标记。若已记掉落则进 `defeat_idle_pre`，否则重置暂停的退场计时（4 分钟）并重播 `defeat`。已掉落后实体休眠时另排 1 秒移除，及时唤醒可撤。计时到期时休眠者直接移除，醒着的实体走 `despawnfader` 并撤动态阴影。[梦魇时长](../../../raw/current/scripts/prefabs/daywalker.lua#L629)、[梦魇恢复](../../../raw/current/scripts/prefabs/daywalker.lua#L989-L1015)、[梦魇清场](../../../raw/current/scripts/prefabs/daywalker.lua#L808-L817)、[梦魇休眠／唤醒](../../../raw/current/scripts/prefabs/daywalker.lua#L1037-L1060)、[拾荒时长](../../../raw/current/scripts/prefabs/daywalker2.lua#L465)、[拾荒恢复](../../../raw/current/scripts/prefabs/daywalker2.lua#L922-L939)、[拾荒清场](../../../raw/current/scripts/prefabs/daywalker2.lua#L660-L669)、[拾荒休眠／唤醒](../../../raw/current/scripts/prefabs/daywalker2.lua#L954-L968)、[淡出移除](../../../raw/current/scripts/components/despawnfader.lua#L29-L49) |

## 关联机制导航

| 类型 | 接入方式与入口 |
|---|---|
| 状态图与 Brain | [[reference/stategraphs/SGdaywalker|梦魇疯猪囚禁与战斗图]]、[[reference/stategraphs/SGdaywalker2|拾荒疯猪埋伏与战斗图]]、[[reference/mechanisms/ai/daywalkerbrain|两种疯猪行为树]]。两者工厂装战斗图与各自决策，囚禁／埋伏状态换图并清 Brain。[梦魇关押](../../../raw/current/scripts/prefabs/daywalker.lua#L855-L895)、[梦魇工厂](../../../raw/current/scripts/prefabs/daywalker.lua#L1298-L1300)、[拾荒埋伏](../../../raw/current/scripts/prefabs/daywalker2.lua#L794-L821)、[拾荒工厂](../../../raw/current/scripts/prefabs/daywalker2.lua#L1279-L1281) |
| 公共端表现 | `talker` 与 [[reference/components/despawnfader|despawnfader]] 在 pristine 前挂载；头部追踪及盯梢目标用 netvar，梦魇另同步链与面向。客户端工厂注册相应 dirty 监听；非专服另驱动音乐，梦魇还生成本地眼焰。[梦魇公共构造](../../../raw/current/scripts/prefabs/daywalker.lua#L1139-L1174)、[拾荒公共构造](../../../raw/current/scripts/prefabs/daywalker2.lua#L1130-L1157) |
| 主模拟的基础组件 | `entitytracker` 跟踪双方的场景或关联实体；`knownlocations` 供牢房记忆与返位；`inspectable` 提供场景状态；`locomotor`、`drownable`、`health`、`combat`、`healthtrigger`、`grouptargeter`、`timer`、`explosiveresist` 用于移动与战斗；`sanityaura`、`epicscare` 承接光环和惊吓，`lootdropper` 结算奖励，`teleportedoverride` 自定义传送落点。[梦魇挂载和设置](../../../raw/current/scripts/prefabs/daywalker.lua#L1184-L1236)、[拾荒挂载和设置](../../../raw/current/scripts/prefabs/daywalker2.lua#L1167-L1229) |
| 阶段组件与差异 | 梦魇囚禁挂 `stalkerinspectable`，获释卸下。拾荒有 `stuckdetection`、`colouradder`、`bloomer`，工厂与获释挂 `burnable`、`propagator`、`freezable`、`sleeper`；埋伏与败北卸后三种状态效果对应组件及 `propagator`。[囚禁查视](../../../raw/current/scripts/prefabs/daywalker.lua#L875-L894)、[获释卸载](../../../raw/current/scripts/prefabs/daywalker.lua#L903-L921)、[拾荒基础补件](../../../raw/current/scripts/prefabs/daywalker2.lua#L1195-L1199)、[状态组件增删](../../../raw/current/scripts/prefabs/daywalker2.lua#L720-L742)、[调用](../../../raw/current/scripts/prefabs/daywalker2.lua#L777-L784)、[败北调用](../../../raw/current/scripts/prefabs/daywalker2.lua#L884-L890)、[helper 挂件](../../../raw/current/scripts/standardcomponents.lua#L277-L287)、[冰冻 helper](../../../raw/current/scripts/standardcomponents.lua#L361-L367) |
| 世界与关联实体 | [[reference/components/daywalkerspawner|洞穴生成器]]、[[reference/components/forestdaywalkerspawner|地表生成器]]、[[reference/components/shard_daywalkerspawner|分片轮转组件]]；[[reference/prefabs/daywalker-pillar|开裂的柱子]] 附着囚徒，[[reference/prefabs/wagpunk-junk-piles|垃圾堆]] 构造埋伏，[[reference/prefabs/shadow_leech|寄生暗影]] 在断链时生成。拾荒武器破碎或掉落由动态选名的 FX 承接，`daywalker2_swipe_fx` 用在战斗图横扫分支。[生成寄生虫](../../../raw/current/scripts/prefabs/daywalker.lua#L375-L393)、[武器效果选名](../../../raw/current/scripts/prefabs/daywalker2.lua#L365-L395)、[武器效果工厂](../../../raw/current/scripts/prefabs/daywalker2_items.lua#L71-L77)、[横扫效果](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L421-L429) |

## 验证记录

- Steam build 26797476 静态核对洞穴场地标记、补点与读档登记、梦魇疯猪砸地和柱体回调。26474873 的主工厂、埋伏 FX、分片换场、生命阶段、掉表与存读审阅按同一 Lua 源码和相同简中引文沿用。
- 未逐帧覆盖所有战斗状态、分片断线重连、读档重建后完整遭遇的运行表现及客户端资源。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
