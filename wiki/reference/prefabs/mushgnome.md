---
title: "蘑菇地精（mushgnome）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查月亮洞穴森林的蘑菇地精怎样出现、喷发月亮孢子，以及睡眠存读和死亡掉落。"
aliases: [mushgnome, mushgnome_spawner, 蘑菇地精, 蘑菇地精生成, 蘑菇地精孢子, 蘑菇地精掉落]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mushgnome.lua, prefabs/mushgnome_spawner.lua, prefablist.lua, map/rooms/cave/bluemush.lua, map/rooms/cave/vents.lua, map/tasks/caves.lua, map/caves_retrofit_land.lua, map/static_layouts/retrofit_moonmush.lua, components/retrofitcavemap_anr.lua, components/areaaware.lua, components/childspawner.lua, components/worldsettingstimer.lua, worldsettingsutil.lua, worldsettings_overrides.lua, components/periodicspawner.lua, components/sleeper.lua, components/lootdropper.lua, prefabs/mushtree_moonspore.lua, stategraphs/SGmushgnome.lua, entityscript.lua, stategraph.lua, scheduler.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇地精（mushgnome）

## 快速判断

- 月亮洞穴森林的房间布置 `mushgnome_spawner`。蘑菇地精有周期、攻击和死亡三条[[reference/prefabs/mushtree-spores|月亮孢子]]来源。攻击造孢子的时点见[[reference/stategraphs/SGmushgnome|蘑菇地精状态图]]，什么时候攻击或逃离见[[reference/mechanisms/ai/mushgnomebrain|蘑菇地精行为树]]。[房间放置](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L127-L145)、[周期喷孢](../../../raw/current/scripts/prefabs/mushgnome.lua#L194-L199)、[攻击喷孢](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L199-L240)、[死亡表](../../../raw/current/scripts/prefabs/mushgnome.lua#L18-L29)

## 注册与生成

`mushgnome` 简中名为蘑菇地精。工厂先建联网动画与光源，预置 `lunar_aligned` 和 `moon_spore_protection`，非主模拟在 `SetPristine` 后返回。主模拟生命 600，走速 2，喷发请求所用的攻击周期参数为 8 秒。[注册](../../../raw/current/scripts/prefabs/mushgnome.lua#L210)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L348780-L348782)、[外观和标签](../../../raw/current/scripts/prefabs/mushgnome.lua#L87-L123)、[属性和驱动](../../../raw/current/scripts/prefabs/mushgnome.lua#L138-L174)、[Brain 接入](../../../raw/current/scripts/prefabs/mushgnome.lua#L194-L205)、[生命与攻击周期](../../../raw/current/scripts/tuning.lua#L5707-L5711)

### 蘑菇地精生成器

| 注册名 | 加载与构造 | 职责 |
|---|---|---|
| `mushgnome_spawner` | [加载表](../../../raw/current/scripts/prefablist.lua#L836) · [同名工厂](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L93-L127) | 非联网的 `CLASSIFIED` 生成点，维护 `mushgnome` 子代池。简中 PO 无此注册的精确 `NAMES` 键，「蘑菇地精生成器」描述职责。 |

- 月亮洞穴森林任务设 `MushGnomeSpawnArea`，可在林地及入口的房间布置生成点。旧档的月亮蘑菇静态布局也列有生成点。改造建图先给 `AncientArchivesRetrofit:2:MoonMush` 节点写入 `lunacyarea` 和 `GrottoWarEntrance`，由另一个旧档修补分支在启用 `retrofit_acientarchives_fixes` 时查该节点 ID 并补上 `MushGnomeSpawnArea`。[林地](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L127-L145)、[任务](../../../raw/current/scripts/map/tasks/caves.lua#L320-L326)、[入口房间](../../../raw/current/scripts/map/rooms/cave/vents.lua#L213-L222)、[改造放置及标签](../../../raw/current/scripts/map/caves_retrofit_land.lua#L147-L170)、[改造布局](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L1373-L1395)、[节点补标](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L795-L809)
- 自身任务每 10 秒查能否放出。`CanSpawn` 要求生成点有效、模拟醒着且池有巢内存量。若检查失败或 `TUNING.MUSHGNOME_ENABLED` 为假，立即取消 `_PeriodicSpawnTesting` 指向的任务、清空引用并返回，不再筛选玩家。模拟休眠也取消当前检查，唤醒或补员触发的 `onoccupied` 可重排；此生成器的 `StartTesting` 直接覆盖任务引用，未先取消旧任务。放出要求 `AllPlayers` 中至少一人的 `areaaware` 当前节点带目标标签且距生成点不超过 20。没有候选时仍继续周期检查；该玩家筛选只查区域和距离。[检查门禁](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L19-L48)、[启停与装配](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L72-L122)、[组件门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)、[补员回调](../../../raw/current/scripts/components/childspawner.lua#L795-L808)、[区域判断](../../../raw/current/scripts/components/areaaware.lua#L89-L94)、[半径平方](../../../raw/current/scripts/tuning.lua#L5711)
- `SpawnChild()` 无目标参数。组件先在生成点原位造地精，回调给子代投递 `spawn`，随后扣巢内数并接管。生成器再随机挑一个候选玩家，从其位置按 2 到不足 20 的半径寻找可走偏移。找不到时，地精留在生成点且仍占名额。子代状态图从队列处理 `spawn` 时，要求子代存活且满足两种状态之一：非忙碌，或非电击的受击态。[生成回调](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L10-L17)、[二段落点](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L44-L70)、[实际生成](../../../raw/current/scripts/components/childspawner.lua#L547-L573)、[扣数和接管](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[投递](../../../raw/current/scripts/entityscript.lua#L1330-L1345)、[状态图队列](../../../raw/current/scripts/stategraph.lua#L392-L399)、[状态图门禁](../../../raw/current/scripts/stategraphs/SGmushgnome.lua#L48-L53)
- 默认内外总上限一只、再生基础周期一整日。工厂只启动再生，组件的 `spawning` 保持初始的 `false`，外部 `ChildSpawner_SpawnPeriod` 据此以暂停状态启动。启用后，生成点自己的 10 秒检查找到合格玩家才直接调用 `SpawnChild()`。外部计时回调要放出，还要求 `spawning` 为真、没有排队放出且巢内有存量。关闭选项会禁用两个计时器的配置并清构造时的巢内数。子代死亡或移除释放巢外名额，让再生能补回存量。存档由 `childspawner` 保存巢内数和巢外 GUID，加载时恢复存量并接管成功重建的子代；计时器独立保存剩余比例。即使读档恢复了巢内数，关闭选项仍会挡住 10 秒检查这条放出路径。读档可分别恢复组件的 `spawning`、`queued_spawn` 和外部计时的暂停状态，旧档须按这些字段判断放出入口。[周期与上限](../../../raw/current/scripts/tuning.lua#L6091-L6094)、[世界选项](../../../raw/current/scripts/worldsettings_overrides.lua#L850-L878)、[工厂装配](../../../raw/current/scripts/prefabs/mushgnome_spawner.lua#L100-L122)、[默认放出标志](../../../raw/current/scripts/components/childspawner.lua#L69-L76)、[放出启停](../../../raw/current/scripts/components/childspawner.lua#L234-L270)、[外部计时接线](../../../raw/current/scripts/worldsettingsutil.lua#L95-L106)、[计时回调](../../../raw/current/scripts/worldsettingsutil.lua#L34-L59)、[池容量与再生](../../../raw/current/scripts/components/childspawner.lua#L169-L193)、[子代监听](../../../raw/current/scripts/components/childspawner.lua#L38-L43)、[清退](../../../raw/current/scripts/components/childspawner.lua#L739-L755)、[存档](../../../raw/current/scripts/components/childspawner.lua#L332-L345)、[恢复组件状态](../../../raw/current/scripts/components/childspawner.lua#L434-L448)、[恢复接管](../../../raw/current/scripts/components/childspawner.lua#L483-L503)、[计时存读](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L200)

## 孢子、掉落和睡眠

- 构造即启用 `periodicspawner`，默认每次排 2 至不足 6 秒。半径 20 内计入密度的同种孢子达到 10 枚时，这次不生成。周期生成后按地精和孢子的碰撞半径之和寻找可走偏移，失败就放到地精原位。攻击态另直接生成孢子，走自己的时序。[周期配置](../../../raw/current/scripts/prefabs/mushgnome.lua#L194-L199)、[周期与密度](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102)、[密度限制](../../../raw/current/scripts/components/periodicspawner.lua#L150-L180)、[半径与数量](../../../raw/current/scripts/tuning.lua#L833-L834)、[周期参数](../../../raw/current/scripts/tuning.lua#L5708-L5709)、[周期生成后的定位](../../../raw/current/scripts/prefabs/mushgnome.lua#L66-L79)
- 死亡基础表有两份[[reference/prefabs/mushrooms|月亮蘑菇]]、一根活木头和三枚月亮孢子。另有一根活木头和两枚孢子的独立判定位，各为基础 50%，可由有效死因的运气调整。地精带的 `moon_spore_protection` 同时被月亮孢子的邻近判定和爆炸目标筛选排除。[基础与概率表](../../../raw/current/scripts/prefabs/mushgnome.lua#L18-L29)、[概率修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[独立判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)、[保护标签](../../../raw/current/scripts/prefabs/mushgnome.lua#L108-L113)、[孢子筛选](../../../raw/current/scripts/prefabs/mushtree_moonspore.lua#L49-L77)
- 实体存档在睡着时记 `sleeping` 与测试周期，休眠另记 `hibernate`。加载先按字段恢复休眠标志，并把保存的测试周期写进 `sleeper.testtime`。若 `sleeping` 为真，则无参请求 `GoToSleep`。可见且存活时入睡并重抽 `testtime`、重排唤醒检查，首轮按新抽周期等待。可见或存活检查失败时，该次调用不重排。[存读档](../../../raw/current/scripts/prefabs/mushgnome.lua#L31-L54)、[睡眠入口](../../../raw/current/scripts/components/sleeper.lua#L279-L307)、[唤醒测试](../../../raw/current/scripts/components/sleeper.lua#L179-L182)、[重启测试](../../../raw/current/scripts/components/sleeper.lua#L201-L207)、[重抽周期](../../../raw/current/scripts/components/sleeper.lua#L310-L321)、[周期任务](../../../raw/current/scripts/entityscript.lua#L1545-L1553)、[首轮等待](../../../raw/current/scripts/scheduler.lua#L295-L301)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。蘑菇地精生成点每 10 秒检查时，若不能放出或世界设置已关闭，就取消当前记录的任务并清空引用。仅静态核对，未实机测试。
- 源码审阅：Steam build 26797476 的生成点布置、放出与子代池存读，及宿主的孢子、掉落、睡眠存读和装配。
- 未覆盖：生成检查任务重叠的运行结果、假设存在更旧计时字段的迁移结果、地图实际布点数量及游戏运行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
