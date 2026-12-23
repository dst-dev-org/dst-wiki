---
title: "科学机器与炼金引擎（researchlab、researchlab2）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "科学机器提供科学 1、魔法 1，炼金引擎提供科学 2、魔法 1。玩家从当前一台原型机取得科技，首次原型制作可学习普通配方。两台也可作为开礼物的机器。"
aliases: ["researchlab", "researchlab2", "researchlab_placer", "researchlab2_placer", "科学机器", "炼金引擎", "科学一", "科学二", "科技树", "原型制作", "科技解锁", "研究站开礼物", "researchlab_chess", "researchlab_gothic", "researchlab_green", "researchlab_party", "researchlab_retro", "researchlab2_alchemytable", "researchlab2_chess", "researchlab2_crystal", "researchlab2_gothic", "researchlab2_pod", "researchlab2_science", "researchlab2_science_resurrected"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/scienceprototyper.lua", "tuning.lua", "techtree.lua", "constants.lua", "recipes.lua", "prefabutil.lua", "components/builder.lua", "components/prototyper.lua", "components/giftreceiver.lua", "components/wardrobe.lua", "stategraphs/SGwilson.lua", "widgets/widgetutil.lua", "widgets/redux/craftingmenu_widget.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabskins.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 科学机器与炼金引擎（researchlab、researchlab2）

## 快速判断

- 科学机器给予 `SCIENCE = 1、MAGIC = 1`。炼金引擎保留魔法 1，把科学提高到 2。需要魔法 2 或 3 时查看 [[reference/prefabs/researchlab3|灵子分解器与暗影操控器]]。[工厂传值](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L298-L302)、[科技树](../../../raw/current/scripts/tuning.lua#L1270-L1288)
- 建造机器、站点提供科技、人物学会配方是三个环节。普通配方在原型制作进入成功路径后写入人物配方列表。带摆放预览的建筑可在预制时已扣料、激活并学习，再进行实际落位。[物品原型](../../../raw/current/scripts/components/builder.lua#L1041-L1088)、[建筑预制](../../../raw/current/scripts/components/builder.lua#L1131-L1182)
- 两台都能随当前研究站选择参与开礼物。制作用途、礼物动画及拷贝科技树各有独立入口。[设施挂载](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L192-L247)、[人物选择](../../../raw/current/scripts/components/builder.lua#L311-L337)

## 注册与构造

| 注册名 | 简中与工厂 | 建造条件与设施自身科技 |
|---|---|---|
| `researchlab` | 科学机器。`createmachine(1, …)` 使用 `SCIENCEMACHINE`。[注册](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L298-L301) | `TECH.NONE`，金块 1、木头 4、石头 4。提供科学 1、魔法 1。[配方](../../../raw/current/scripts/recipes.lua#L382)、[树](../../../raw/current/scripts/tuning.lua#L1270-L1275) |
| `researchlab2` | 炼金引擎。`createmachine(2, …)` 使用 `ALCHEMYMACHINE`。[注册](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L299-L302) | `TECH.SCIENCE_ONE`，木板 4、石砖 2、电子元件 2。提供科学 2、魔法 1。[配方](../../../raw/current/scripts/recipes.lua#L383)、[树](../../../raw/current/scripts/tuning.lua#L1277-L1280) |
| `researchlab_placer`、`researchlab2_placer` | 各随本体配方使用同名 bank、build 及 `idle` 预览。`MakePlacer` 注册本地非持久化实体，主模拟建筑由普通建造链生成。[注册](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L301-L302)、[预览](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[配方](../../../raw/current/scripts/recipes.lua#L382-L383) | 预览本身不提供科技。 |

简中实显取 `STRINGS.NAMES.RESEARCHLAB` 与 `STRINGS.NAMES.RESEARCHLAB2`。同文件还注册 `researchlab2_pod_fx`，精确入口沿用 [[reference/prefabs/ruins_cavein_obstacle_rubble_fx|炼金打印舱皮肤特效]]。[名字](../../../raw/current/scripts/languages/chinese_s.po#L351385-L351392)、[FX 注册](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L298-L304)

两台先建网络实体、障碍物、地图标记及 `giftmachine`、`structure`、`level1` 或 `level2`、`prototyper` 标签。主模拟才加组件并给 `prototyper.trees` 赋工厂传入的共享树。等级标签记录机型，科技判断读取树。`TechTree.Create` 为缺省科技补零。[预置与接线](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L173-L222)、[科技扫描](../../../raw/current/scripts/components/builder.lua#L265-L274)、[补零](../../../raw/current/scripts/techtree.lua#L73-L78)

### 科学机器与炼金引擎皮肤

Steam buildid 26797476 中，下列皮肤的 `base_prefab` 与 `PREFAB_SKINS` 均指向相应机器。简中列取各注册的 `STRINGS.SKIN_NAMES.<注册名>`。

| 宿主 | 注册与简中名 | `rarity` 配置 |
|---|---|---|
| 科学机器 `researchlab` | `researchlab_chess` 国王科学机器、`researchlab_gothic` 哥特科学仪器、`researchlab_green` 恐怖漏液机器、`researchlab_party` 欢庆科学机器、`researchlab_retro` 实验仪器。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10805-L10856)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1605-L1612)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410385-L410407) | `Elegant`（国王科学机器、哥特科学仪器、实验仪器）和 `Loyal`（恐怖漏液机器、欢庆科学机器） |
| 炼金引擎 `researchlab2` | `researchlab2_alchemytable` 炼药桌、`researchlab2_chess` 皇家炼金引擎、`researchlab2_crystal` 神秘水晶、`researchlab2_gothic` 哥特炼金窖、`researchlab2_pod` 炼金打印舱、`researchlab2_science` 与 `researchlab2_science_resurrected` 均为全化学引擎。后一注册的 `build_name_override` 与 init 都用 `researchlab2_science`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10438-L10513)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1613-L1622)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L410215-L410247) | `Elegant`（炼药桌、皇家炼金引擎、哥特炼金窖、炼金打印舱）和 `Loyal`（神秘水晶）。`researchlab2_science` 为 `ProofOfPurchase`，`researchlab2_science_resurrected` 为 `Resurrected`。 |

科学机器五款共用 `researchlab_init_fn`。基础 helper 换皮肤 build，随后用默认 `researchlab` build 覆盖 `bolt_b`、`bolt_c`、`rayFX`、`glowFX`、`sparkleFX`、`shadow_plume`、`shadow_wisp`。卸下恢复默认 build 并逐一清除这些符号覆盖。[基础 helper](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[应用与清除](../../../raw/current/scripts/prefabskin.lua#L2127-L2152)

炼金引擎七款共用 `researchlab2_init_fn`。预览端换 build 后返回，主模拟本体另外从默认 build 保留 `shadow_plume`、`shadow_wisp`。炼金打印舱的 `fx_prefab` 经注册写入 `SKIN_FX_PREFAB`，本体在初始化时父挂 `researchlab2_pod_fx`，以 `_PlayAnimation`、`_PushAnimation` 同步子实体动画，接近或开礼接近循环各排两项周期闪光。卸下移除子实体、取消 `flashtasks` 表中仍在排程的周期任务，再清空该字段并恢复默认动画调用。已经排定的淡出任务 `flashfadetask` 和动画检查任务 `checkanimtask` 保留在宿主的独立字段中。FX 的实体注册独立见 [[reference/prefabs/ruins_cavein_obstacle_rubble_fx|炼金打印舱皮肤特效]]。[舱皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10481-L10492)、[登记表](../../../raw/current/scripts/prefabskin.lua#L4153-L4159)、[闪光与动画](../../../raw/current/scripts/prefabskin.lua#L3594-L3674)、[应用与清除](../../../raw/current/scripts/prefabskin.lua#L3676-L3725)、[FX 实体](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L257-L304)

## 原型制作与学习

1. 人物的 `builder` 更新时评估科技。制作启用状态下，先保留有效且通过标签和 `CanUsePrototyper` 检查的指定站。该接口默认检查距离 4，站体可自行覆盖判定。科学机器与炼金引擎沿用默认。常规路径单独查找半径 4 内、带 `prototyper` 的候选，排除 `INLIMBO`、`fire` 等。找到首个通过组件及角色限制的候选后拷贝其一台的树，其余机器针对该玩家关闭，再叠角色科技修正。共用入口见 [[reference/components/builder|Builder]] 与 [[reference/components/prototyper#关键接口|原型机组件]]。[更新](../../../raw/current/scripts/components/builder.lua#L128-L134)、[排除](../../../raw/current/scripts/components/builder.lua#L50-L61)、[查找](../../../raw/current/scripts/components/builder.lua#L234-L274)、[指定站距离接口](../../../raw/current/scripts/components/prototyper.lua#L68-L74)、[切换及修正](../../../raw/current/scripts/components/builder.lua#L301-L343)、[范围](../../../raw/current/scripts/tuning.lua#L344)
2. 科技按维度比较，配方另有角色、材料或皮肤条件。例如铲子要求科学 1，鼹鼠帽要求科学 2。炼金引擎满足两者，科学机器可供原型制作铲子。两机的 `PROTOTYPER_DEFS` 标记为普通科技机，普通制作界面有实际专用制作站才显示对应过滤按钮。[比较](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L24)、[例子](../../../raw/current/scripts/recipes.lua#L397)、[鼹鼠帽](../../../raw/current/scripts/recipes.lua#L432)、[科技常量](../../../raw/current/scripts/constants.lua#L1245-L1250)、[设施定义](../../../raw/current/scripts/recipes.lua#L5-L12)、[按钮](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L285)
3. 对尚未学会且无法凭角色科技加成直接制作的普通配方，材料和 `CanLearn` 通过且科技达标时，物品制作的成功回调激活当前研究机并尝试学习。带预览的建筑走 `BufferBuild`，同一首次学习分支先激活与学习，再扣材料并保存预制标记。离站后的普通已学配方由人物的 `KnowsRecipe` 检定，角色和材料条件仍有效。`nounlock` 使 `UnlockRecipe` 不写入已学列表。人物存档保存已学配方与预制标记。[激活](../../../raw/current/scripts/components/builder.lua#L68-L74)、[学习](../../../raw/current/scripts/components/builder.lua#L451-L472)、[已学门禁](../../../raw/current/scripts/components/builder.lua#L869-L888)、[物品与预制分支](../../../raw/current/scripts/components/builder.lua#L1079-L1088)、[建筑](../../../raw/current/scripts/components/builder.lua#L1131-L1182)、[存读档](../../../raw/current/scripts/components/builder.lua#L80-L112)

## 设施反馈与拆除

- `prototyper` 记录使用者集合。首人加入和末人离开时，组件分别调用宿主启停回调，随后更新 `prototyper.on`。回调只在 `_activetask` 为空且未烧焦时切换接近或待机表现。首次原型等调用 `Activate` 时，未烧焦的宿主播放 `use`，每次另排 1.5 秒的音效结算，并重新安排动画收尾。收尾清除 `_activetask`，此时若仍未烧焦，便按届时的 `prototyper.on` 选回接近或待机。[启停及激活](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[激活转发](../../../raw/current/scripts/components/prototyper.lua#L80-L86)、[宿主反馈](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L43-L59)、[动画](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L84-L145)
- 当前站有 `giftmachine`、玩家可见它且物品栏处于打开状态时，Builder 将它指给 `giftreceiver`。当站点使用者有待开礼物且指向本机，宿主换礼物接近循环。开礼物状态图通知组件，组件向本机发 `ms_giftopened`，机器播放 `gift`。机器的 `wardrobe` 禁用通用换装动作，礼物收尾可把机器作为衣柜交给玩家。[选礼物机器](../../../raw/current/scripts/components/builder.lua#L311-L320)、[外观门禁](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L11-L19)、[回调与监听](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L148-L157)、[挂载](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L219-L245)、[开礼入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6723-L6725)、[组件转发](../../../raw/current/scripts/components/giftreceiver.lua#L74-L105)、[衣柜动作标签](../../../raw/current/scripts/components/wardrobe.lua#L1-L8)
- 两台初始锤击工作量 4。完成时若正在燃烧先灭火，再按建筑配方返料、生成木质 `collapse_small` 并移除。本体燃烧完成则播放焦态、禁用小地图、锤击工作量设 1、移除原型机与衣柜。存档把正在燃烧或已焦记为焦态，读回调用烧尽回调。[锤毁](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L21-L40)、[工作量及燃烧](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L226-L241)、[存档](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L61-L70)、[焦态](../../../raw/current/scripts/standardcomponents.lua#L52-L69)、[组件移除](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[配方读取](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)

## 关联机制导航

| 对象 | 接线与入口 |
|---|---|
| `inspectable`、`prototyper` | 主模拟启用查看与原型机树。调整实例的树时先复制共享 `TUNING` 表，见 [[reference/components/prototyper#典型接入|科学机器改树例]]。[赋值](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L209-L217) |
| `wardrobe`、`giftreceiver`、玩家 SG | 建筑挂衣柜，人物组件负责开礼，`SGwilson` 的开礼状态在实际动画中调用组件。见 [[reference/components/wardrobe]]、[[reference/components/giftreceiver]]。[衣柜](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L219-L222)、[玩家调用](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6723-L6725) |
| `workable`、`lootdropper`、`burnable`、`propagator`、`hauntable`、`lunarhailbuildup` | 主模拟接锤击、返料、燃烧与蔓延，作祟强度为 `HAUNT_TINY`。带网络的建筑通过 `MakeSnowCovered` 间接接月雹。倒塌表现见 [[reference/prefabs/collapse_big]]。[宿主](../../../raw/current/scripts/prefabs/scienceprototyper.lua#L224-L245)、[积雹 helper](../../../raw/current/scripts/standardcomponents.lua#L850-L863) |
| `researchlab2_pod_fx` | 「炼金打印舱」主模拟本体所挂的皮肤装饰。应用及清除见[皮肤小节](#科学机器与炼金引擎皮肤)，实体入口为 [[reference/prefabs/ruins_cavein_obstacle_rubble_fx|皮肤 FX]]。[皮肤设置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10481-L10489)、[挂载](../../../raw/current/scripts/prefabskin.lua#L3676-L3709) |

## 验证记录

- 2026-11-21，Steam buildid 26474873。源码核验主体、预览、简中名、建造、科技与学习、多人使用和礼物、锤拆与烧焦。
- 2026-11-29 与 2026-12-01，Steam buildid 26797476。逐名核验十二个皮肤注册、宿主列表、简中键、稀有度配置、应用与清除，以及炼金打印舱子 FX 的挂载和动画反馈。
- 动画资源、玩家界面、礼物网络请求与异步建造竞态未实测。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
