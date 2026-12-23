---
title: "雪球发射器（firesuppressor）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "核对雪球发射器的燃料、常开防火与停机应急布防，以及醒时雪球和睡眠时直接处理的实际效果。"
aliases: ["firesuppressor", "雪球发射器", "雪球发射机", "灭火器", "雪球发射器应急模式", "雪球发射器燃料", "雪球保护植物", "firesuppressor_placer", "snowball", "firesuppressor_circus", "firesuppressor_robot", "firesuppressor_shadow", "雪球杂耍器", "投掷电器4000", "血色灭火器"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/firesuppressor.lua", "prefabs/waterprojectiles.lua", "prefabs/skinprefabs.lua", "prefabs/nitre.lua", "prefabskins.lua", "prefabskin.lua", "prefabutil.lua", "components/machine.lua", "components/fueled.lua", "components/firedetector.lua", "components/wateryprotection.lua", "components/farming_manager.lua", "components/burnable.lua", "components/propagator.lua", "components/witherable.lua", "components/freezable.lua", "components/lootdropper.lua", "componentutil.lua", "stategraphs/SGfiresuppressor.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 雪球发射器（firesuppressor）

## 快速判断

- 职责与适用：建成时满料并开机，常开时耗料，在 15 单位内选取火、阴燃或需要保护的植物。手动关机暂停耗料，有余料就进入应急监视。[装配及开机](../../../raw/current/scripts/prefabs/firesuppressor.lua#L335-L386)、[启停](../../../raw/current/scripts/prefabs/firesuppressor.lua#L85-L110)、[扫描范围](../../../raw/current/scripts/tuning.lua#L2944-L2951)
- 优先使用：需要及时处理单个阴燃目标或保护作物时使用普通开启。关机应急先累计有效警情，达到计数和预警时长门槛且仍有可选火情后才自动开机。[普通扫描](../../../raw/current/scripts/components/firedetector.lua#L119-L170)、[应急升级](../../../raw/current/scripts/components/firedetector.lua#L215-L265)、[监视计数](../../../raw/current/scripts/components/firedetector.lua#L294-L307)
- 重要副作用：命中点附近 4 单位内按目标组件结算灭火、抗枯萎、降温和冷量。效果处理的范围以命中点为中心，扫描时的筛选标签仅决定瞄准目标。[雪球命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L95-L99)、[效果筛选和施加](../../../raw/current/scripts/components/wateryprotection.lua#L21-L51)
- 修改边界：醒着时由状态图发射雪球，睡眠时延迟对扫描时的位置直接施加相同配置的保护。持续喷洒、瞄准和预警的修改需同时考虑这两条路径。[宿主分流](../../../raw/current/scripts/prefabs/firesuppressor.lua#L43-L53)、[状态图入口](../../../raw/current/scripts/stategraphs/SGfiresuppressor.lua#L1-L11)、[发射节拍](../../../raw/current/scripts/stategraphs/SGfiresuppressor.lua#L214-L233)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `firesuppressor` | `fn` 建共享网络、地图图标、光照及动画，非专服装放置辅助。主模拟建燃料、机器、探测、保护和工作等组件，装 `SGfiresuppressor` | 雪球发射器。科学二级配方为齿轮 2、冰 15、电子元件 2。[共享初始化](../../../raw/current/scripts/prefabs/firesuppressor.lua#L278-L321)、[主模拟](../../../raw/current/scripts/prefabs/firesuppressor.lua#L325-L386)、[配方](../../../raw/current/scripts/recipes.lua#L569)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L345570-L345572) |
| `firesuppressor_placer` | `MakePlacer` 生成本地放置预览，回调再挂外形子预览给 placer 管理 | 配方选择的预览。范围地贴的表现缩放为 1.55，实际扫描范围取探测组件。[预览](../../../raw/current/scripts/prefabs/firesuppressor.lua#L459-L490)、[地贴缩放](../../../raw/current/scripts/prefabs/firesuppressor.lua#L239-L257)、[本地预览](../../../raw/current/scripts/prefabutil.lua#L1-L19) |
| `snowball` | 另厂 `snowball_fn` 组装网络投射物，主模拟装命中回调，设置为不保存 | 机器发射的灭火雪球。命中执行保护并删除自身，库存雪球见 [[reference/prefabs/throwables|投掷物]]。[生成与发射](../../../raw/current/scripts/prefabs/firesuppressor.lua#L25-L41)、[雪球配置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L170-L192)、[另厂注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L401) |
| `firesuppressor_glow` | 原厂 `glow_fn` 建 Follower、网络位与淡入淡出。宿主创建并清除 | 状态光晕沿用 [[reference/prefabs/gestalt_trail#注册与构造|外围 FX 族]]。[宿主生成](../../../raw/current/scripts/prefabs/firesuppressor.lua#L325-L330)、[跟随](../../../raw/current/scripts/prefabs/firesuppressor.lua#L230-L232)、[清理](../../../raw/current/scripts/prefabs/firesuppressor.lua#L205-L207)、[注册](../../../raw/current/scripts/prefabs/firesuppressor.lua#L488-L490) |

雪球杂耍器、投掷电器4000、血色灭火器三组皮肤分别用 `firesuppressor_circus`、`firesuppressor_robot`、`firesuppressor_shadow`。回调换设施外观和燃料刻度图层，预览改放置器关联的外形。[皮肤表](../../../raw/current/scripts/prefabskins.lua#L877-L882)、[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5851-L5881)、[显示路径](../../../raw/current/scripts/prefabskin.lua#L2335-L2352)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L400740-L400752)

## 关联机制导航

| 类型／对象 | 场景与接入 | 证据 |
|---|---|---|
| `machine`、`fueled`、`inspectable` | 主模拟的开关、耗料和检视。附加 `hasemergencymode` 供关机动作改写文案 | [[reference/components/machine#关键接口]]、[[reference/components/fueled#关键接口]]、[关机动作](../../../raw/current/scripts/actions.lua#L3294-L3305)、[组装](../../../raw/current/scripts/prefabs/firesuppressor.lua#L299-L349) |
| `firedetector`、`SGfiresuppressor` | 探测器接宿主的选靶、预警及应急回调。宿主状态图处理可见发射并接续扫描 | [[reference/components/firedetector#关键接口]]、[装配](../../../raw/current/scripts/prefabs/firesuppressor.lua#L351-L357)、[状态图安装](../../../raw/current/scripts/prefabs/firesuppressor.lua#L373-L374)、[接续扫描](../../../raw/current/scripts/stategraphs/SGfiresuppressor.lua#L224-L233) |
| `wateryprotection`、`complexprojectile` | 睡眠路径用宿主保护组件。醒时由 `snowball` 的投射和保护组件结算 | [[reference/components/wateryprotection#关键接口]]、[宿主参数](../../../raw/current/scripts/prefabs/firesuppressor.lua#L358-L364)、[投射物参数](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L170-L192) |
| `deployhelper`、`workable`、`lootdropper`、`hauntable` | 非专服启用现有设施的本地范围辅助。主模拟锤拆走工作量与掉落回调；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作 | [范围辅助](../../../raw/current/scripts/prefabs/firesuppressor.lua#L241-L274)、[非专服挂载](../../../raw/current/scripts/prefabs/firesuppressor.lua#L308-L312)、[主模拟工作](../../../raw/current/scripts/prefabs/firesuppressor.lua#L366-L386)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |

## 燃料、关机与应急

- 初始和上限均为 2400，按默认每秒 1 点等效连续开机 5 个游戏日。十个表盘燃料档之外，空料为 0 档。耗尽调用机器关机。存在冷却、空料或应急标签时不提供右键开关候选。宿主把操作冷却配置为 0.5 秒。[容量](../../../raw/current/scripts/tuning.lua#L2944-L2951)、[日长](../../../raw/current/scripts/tuning.lua#L19-L24)、[默认消耗](../../../raw/current/scripts/components/fueled.lua#L83-L98)、[消耗公式](../../../raw/current/scripts/components/fueled.lua#L325-L336)、[分档](../../../raw/current/scripts/components/fueled.lua#L177-L179)、[宿主回调](../../../raw/current/scripts/prefabs/firesuppressor.lua#L144-L165)、[右键候选](../../../raw/current/scripts/componentactions.lua#L535-L551)、[操作冷却](../../../raw/current/scripts/prefabs/firesuppressor.lua#L335-L349)
- 接受普通可燃料和化学燃料，例如硝石。单件按原燃料值乘宿主倍率 5，再受潮湿和供料者燃料专精修正，上限处截断。正确投料会促使原先处于关闭状态的机器开机。[普通燃料默认](../../../raw/current/scripts/components/fueled.lua#L83-L102)、[两类与倍率](../../../raw/current/scripts/prefabs/firesuppressor.lua#L341-L349)、[硝石燃料类型](../../../raw/current/scripts/prefabs/nitre.lua#L43)、[扣料和修正](../../../raw/current/scripts/components/fueled.lua#L197-L229)、[容量截断](../../../raw/current/scripts/components/fueled.lua#L305-L319)、[开机回调](../../../raw/current/scripts/prefabs/firesuppressor.lua#L148-L153)
- 普通模式每秒扫描，忙状态的定期扫描先跳过。同一探测器将已选目标记 2 秒。首个未被排除的燃烧实体立刻胜出，其次依次为阴燃、可枯萎和可复壮。植物保护标记影响后两类。[扫描参数](../../../raw/current/scripts/tuning.lua#L2944-L2945)、[排除标签](../../../raw/current/scripts/components/firedetector.lua#L1-L5)、[冷却与评分](../../../raw/current/scripts/components/firedetector.lua#L108-L136)、[普通扫描](../../../raw/current/scripts/components/firedetector.lua#L139-L170)
- 关机有料时重启应急监视。受监视对象烧毁时可增加一项警情。同时检测到至少 5 个正在燃烧的合格对象时，即使还没有烧毁也可记入首项并开启一级告警，之后可刷新一级的计时。有效警情达到 2 项可来自两次烧毁，也可来自预填的一项加随后一次烧毁。升级还要求预警已超过 3 秒，并仍找到未被近期选中的火目标。计数按 15 秒间距重排衰减。升级后只选火目标，没找到新可选火时开始 30 秒关机倒计时，发现新火则取消倒计时。[关机监听](../../../raw/current/scripts/prefabs/firesuppressor.lua#L85-L98)、[报警数值](../../../raw/current/scripts/tuning.lua#L2323-L2327)、[火目标与倒计时](../../../raw/current/scripts/components/firedetector.lua#L182-L212)、[升级门槛](../../../raw/current/scripts/components/firedetector.lua#L215-L265)、[应急监视](../../../raw/current/scripts/components/firedetector.lua#L268-L315)、[计数间距](../../../raw/current/scripts/components/firedetector.lua#L329-L340)

## 从选靶到保护

- 醒时发送目标当时的坐标。状态图要求开机，空闲转蓄势，连续发射中可直接进发射状态。发射状态第 6 帧放球，第 8 帧强制补扫。睡眠时排 1 到不足 2 秒的任务，直接在先前坐标施加保护；回调自身未重验开关、目标存活或新位置。先选靶再关机也可能执行已排的睡眠泼洒。[两条接线](../../../raw/current/scripts/prefabs/firesuppressor.lua#L43-L53)、[状态门禁](../../../raw/current/scripts/stategraphs/SGfiresuppressor.lua#L1-L11)、[蓄势和发射](../../../raw/current/scripts/stategraphs/SGfiresuppressor.lua#L197-L233)、[停机范围](../../../raw/current/scripts/prefabs/firesuppressor.lua#L85-L98)
- 醒时雪球落点另生成雪花溅，保护范围使用默认 4。施加时排除玩家、暗影火等标签。对可燃且可枯萎对象提供 60 秒保护并尝试复壮，对着火或阴燃对象调用灭火。目标具有相应能力时还会尝试减温 5 和加冷量 2。能否冻结由目标抗性和状态决定，灭火传给传播器的热量比例参数是 −4。[命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L95-L99)、[宿主与雪球的保护参数](../../../raw/current/scripts/prefabs/firesuppressor.lua#L358-L364)、[雪球设置](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L184-L189)、[数值](../../../raw/current/scripts/tuning.lua#L2948-L2951)、[范围和组件门槛](../../../raw/current/scripts/components/wateryprotection.lua#L1-L51)、[复壮](../../../raw/current/scripts/components/witherable.lua#L248-L258)、[冷量门](../../../raw/current/scripts/components/freezable.lua#L137-L160)、[减温消费者](../../../raw/current/scripts/componentutil.lua#L2416-L2424)、[灭火消费者](../../../raw/current/scripts/components/burnable.lua#L431-L479)、[传播器热量](../../../raw/current/scripts/components/propagator.lua#L104-L111)
- 普通保护的 `addwetness` 留在默认 0，农田湿度接口接到 0 直接不写湿度。把雪球用于作物防枯萎时仍需另行浇水。[默认值](../../../raw/current/scripts/components/wateryprotection.lua#L1-L12)、[农田调用](../../../raw/current/scripts/components/wateryprotection.lua#L43-L51)、[土壤接口](../../../raw/current/scripts/components/farming_manager.lua#L461-L470)

## 保存和拆除

- 机器存档保存开关，读档重跑启停。燃料未满时另存读余量，满料依构造值恢复。探测器没有保存预警目标、计数和应急倒计时的接口，重新开机默认走普通扫描。拆除时实体取消待执行任务，已独立发射的雪球仍由自身命中回调结束。[机器保存](../../../raw/current/scripts/components/machine.lua#L50-L61)、[燃料保存](../../../raw/current/scripts/components/fueled.lua#L133-L143)、[重新开机](../../../raw/current/scripts/prefabs/firesuppressor.lua#L100-L110)、[探测器清理](../../../raw/current/scripts/components/firedetector.lua#L78-L106)、[拆除清任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754)、[雪球命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L95-L99)
- 原版宿主的主模拟组装不挂可燃组件。普通锤拆以 4 工作量结束，按配方逐项半数上取整返齿轮 1、冰 8、电子元件 1，并出金属小型倒塌。检视低燃料取剩余比例不超过 25%，其它取 `ON`，检视词不代表实际开关。[锤拆和检视](../../../raw/current/scripts/prefabs/firesuppressor.lua#L172-L199)、[构造和工作量](../../../raw/current/scripts/prefabs/firesuppressor.lua#L325-L386)、[配方](../../../raw/current/scripts/recipes.lua#L569)、[返料公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[按宿主查表](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[返料比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 验证记录

- 源码审阅于 2026-11-21，Steam build `26474873`。核验主体、预览、皮肤、选靶、应急、醒与睡眠两条处理链、燃料与清理。
- 游戏未运行。未测发射实际落点、动画资源、预警多人交互与引擎睡眠状态切换。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
