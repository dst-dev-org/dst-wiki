---
title: "地热螨（cave_vent_mite）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查地热螨的房间生成器、壳防护、暗影裂隙变化与火腺掉落。"
aliases: [cave_vent_mite, cave_vent_mite_spawner, 地热螨, 洞穴螨, 地热螨生成, 地热螨火腺, 地热螨缩壳]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/cave_vent_mite.lua, prefabs/cave_vent_mite_spawner.lua, prefablist.lua, map/rooms/cave/vents.lua, map/caves_retrofit_land.lua, map/static_layouts/retrofit_fumarole.lua, components/areaaware.lua, components/childspawner.lua, components/worldsettingstimer.lua, worldsettingsutil.lua, worldsettings_overrides.lua, components/lootdropper.lua, stategraphs/SGcaveventmite.lua, entityscript.lua, stategraph.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 地热螨（cave_vent_mite）

## 快速判断

- 地热房间单独放置 `cave_vent_mite_spawner` 生成地热螨。[[reference/prefabs/cave-rock-obstacles#喷气孔|喷气孔]]在房间的另一张分布表里，采挖喷气孔走自己的掉落链。地热螨可缩壳，暗影裂隙状态改变同一实体的平面伤害、掉落与喷出瘴气的资格。[房间布置](../../../raw/current/scripts/map/rooms/cave/vents.lua#L43-L68)、[生成器](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L106-L127)、[裂隙更新](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L89-L106)

## 注册与生成

`cave_vent_mite` 简中名为地热螨。工厂先建联网动画和碰撞，添加 `monster`、`hostile`、`scarytoprey` 等标签。主模拟生命 400、基础伤害 25、攻击周期参数 4 秒，挂[[reference/stategraphs/SGcaveventmite|地热螨状态图]]和[[reference/mechanisms/ai/caveventmitebrain|地热螨行为树]]。另有夜行睡眠、可吃生肉与怪物肉的食性、落水和酸灌注组件。[注册](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L234)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L343500-L343502)、[分端](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L113-L148)、[主模拟](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L158-L207)、[数值](../../../raw/current/scripts/tuning.lua#L9014-L9024)

### 地热螨生成器

| 注册名 | 加载与构造 | 职责 |
|---|---|---|
| `cave_vent_mite_spawner` | [加载表](../../../raw/current/scripts/prefablist.lua#L260) · [同名工厂](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L99-L134) | 非联网的 `CLASSIFIED` 生成点，维护 `cave_vent_mite` 子代池。简中 PO 无此注册的精确 `NAMES` 键，「地热螨生成器」描述职责。 |

- 新地图的地热背景房间、普通房间和出口各有 `countprefabs` 布置。旧档地热改造找到可用区域时写入 `fumarolearea` 标签并放置含生成点的静态布局。[背景与普通房间](../../../raw/current/scripts/map/rooms/cave/vents.lua#L43-L84)、[出口](../../../raw/current/scripts/map/rooms/cave/vents.lua#L166-L176)、[改造入口](../../../raw/current/scripts/map/caves_retrofit_land.lua#L189-L198)、[改造布局](../../../raw/current/scripts/map/static_layouts/retrofit_fumarole.lua#L2368-L2390)
- 生成器每 10 秒查能否放出。`CanSpawn` 要求生成点有效、模拟醒着且池有巢内存量。若检查失败或 `TUNING.CAVE_MITE_ENABLED` 为假，立即取消 `_PeriodicSpawnTesting` 指向的任务、清空引用并返回，不再筛选玩家。休眠取消当前检查，唤醒、补入子代可以重启；`StartTesting` 先取消已有任务再重排，`OnAddMite` 仅在没有任务引用时启动。放出筛选 `AllPlayers`，要求玩家的 `areaaware` 当前节点带 `fumarolearea` 且距生成器不超过 16。没有候选时保留本轮周期任务；该玩家筛选只查区域和距离。[周期门禁](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L17-L49)、[启停](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L70-L93)、[装配](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L106-L127)、[组件门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)、[区域判断](../../../raw/current/scripts/components/areaaware.lua#L89-L94)
- `SpawnChild()` 无目标参数。组件先在生成点原位造螨，回调给子代投递 `spawn`，随后扣巢内数并接管。生成器再随机选一名合格玩家，按 10 到不足 16 的半径尝试可走偏移。找不到偏移时，子代留在生成点且仍占名额。子代状态图从队列处理 `spawn` 时，要求子代存活且满足两种状态之一：非忙碌，或非电击的受击态。[生成回调](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L8-L15)、[二段落点](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L42-L68)、[实际生成](../../../raw/current/scripts/components/childspawner.lua#L547-L573)、[扣数和接管](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[投递](../../../raw/current/scripts/entityscript.lua#L1330-L1345)、[状态图队列](../../../raw/current/scripts/stategraph.lua#L392-L399)、[状态图门禁](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L118-L123)
- 默认内外总上限 3，基础再生周期一整日。工厂只启动再生，组件的 `spawning` 保持初始的 `false`，外部 `ChildSpawner_SpawnPeriod` 据此以暂停状态启动。启用后，生成点自己的 10 秒检查找到合格玩家才直接调用 `SpawnChild()`。外部计时回调要放出，还要求 `spawning` 为真、没有排队放出且巢内有存量。关闭选项会禁用这两个计时器的配置并清构造时的巢内数。子代死亡或移除会释放巢外名额，让再生能补回存量。存档由 `childspawner` 保存巢内数及巢外 GUID，加载时恢复巢内数、对成功重建的子代重新接管；计时器独立保存剩余比例。即使读档恢复了巢内数，关闭选项仍会挡住 10 秒检查这条放出路径。读档可分别恢复组件的 `spawning`、`queued_spawn` 和外部计时的暂停状态，旧档须按这些字段判断放出入口。另有旧计时迁移风险：只有 `childspawner` 而无 `worldsettingstimer` 记录时，[预载](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L95-L97)把布尔值 `CAVE_MITE_ENABLED` 当成再生周期上限传给[转换函数](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85)，与其数值运算不兼容。[默认值](../../../raw/current/scripts/tuning.lua#L9048-L9053)、[世界选项](../../../raw/current/scripts/worldsettings_overrides.lua#L818-L849)、[工厂装配](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L106-L129)、[默认放出标志](../../../raw/current/scripts/components/childspawner.lua#L69-L76)、[放出启停](../../../raw/current/scripts/components/childspawner.lua#L234-L270)、[外部计时接线](../../../raw/current/scripts/worldsettingsutil.lua#L95-L106)、[计时回调](../../../raw/current/scripts/worldsettingsutil.lua#L34-L59)、[池容量与再生](../../../raw/current/scripts/components/childspawner.lua#L169-L193)、[子代监听](../../../raw/current/scripts/components/childspawner.lua#L38-L43)、[清退](../../../raw/current/scripts/components/childspawner.lua#L739-L755)、[存档](../../../raw/current/scripts/components/childspawner.lua#L332-L345)、[恢复组件状态](../../../raw/current/scripts/components/childspawner.lua#L434-L448)、[恢复接管](../../../raw/current/scripts/components/childspawner.lua#L483-L503)、[计时存读](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L200)

- 存档有 `childspawner` 而无 `worldsettingstimer` 时进入旧计时预加载。共用函数先换算 `timetonextspawn`，字段缺失或值无法用于数值计算时可在此中断。第一步通过后才读 `timetonextregen`。即使两个旧时间字段都是数值，第二次 `math.min` 所用的再生上限仍有类型不匹配：工厂第四参传的是 `CAVE_MITE_ENABLED` 布尔量。实际旧档的字段形状和报错位置尚无运行证据。[工厂传参](../../../raw/current/scripts/prefabs/cave_vent_mite_spawner.lua#L95-L97)、[迁移函数](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85)、[布尔定义](../../../raw/current/scripts/tuning.lua#L9051)

## 壳、裂隙和掉落

- 启用壳防护时熄火，暂停 `shield_cooldown`，给所受战斗伤害加 0.05 的乘数，添加 `electricdamageimmune`，检视状态变 `VENTING`。撤壳移除这一乘数，恢复计时并去免疫标签。定时与受击触发及每个状态的转换见两张机制页。[壳与状态](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L69-L87)、[检视](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L108-L111)、[倍率](../../../raw/current/scripts/tuning.lua#L9023)
- 构造和裂隙池增减事件都重查暗影传送门活动状态。活动时添加 `shadow_aligned`、平面实体和平面伤害 10，显示红色喷孔。关闭时拆除这些变更，继续使用原注册。瘴气生成由状态图的喷气与死亡分支执行。[事件接线](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L213-L222)、[平面变更](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L89-L106)、[平面伤害](../../../raw/current/scripts/tuning.lua#L9018)、[造瘴气](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L57-L67)
- 随机掉落表在怪物肉与[[reference/prefabs/mitegland|火腺]]中等权取一。额外石头在壳关闭时基础概率为 50%，壳开启时为 100%。平面实体再有基础 50% 的纯粹恐惧项。概率位可能受有效死因实体的运气修正。掉落发生在死亡入态。缩壳前摇、壳内静候、喷气和壳内受击均在离态时撤壳，从这些状态直接死亡按基础 50% 的石头项结算。出壳动画入态重新开壳，只在第 17 帧撤壳，离态无清理。若此前被死亡打断，仍按 100% 的石头项结算。[两选一](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L184-L187)、[追加表](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L59-L87)、[概率结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L207)、[四态离态](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L387-L489)、[出壳全态](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L492-L522)、[状态切换](../../../raw/current/scripts/stategraph.lua#L529-L540)、[死亡落物](../../../raw/current/scripts/stategraphs/SGcaveventmite.lua#L140-L150)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。地热螨生成点每 10 秒检查时，若不能放出或世界设置已关闭，就取消当前记录的任务并清空引用。仅静态核对，未实机测试。
- 源码审阅：Steam build 26797476 的生成点布置、放出与子代池存读，及宿主的壳、平面标志、掉落和驱动。
- 未覆盖：旧计时字段迁移的运行结果、洞穴随机布局的实际数量及游戏运行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
