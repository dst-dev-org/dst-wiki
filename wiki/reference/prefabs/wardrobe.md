---
title: "衣柜（wardrobe）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "打开玩家服装选择并修改人物皮肤。原版一次一名使用者，有效提交先应用皮肤，再进入 20 帧的柜内等待。"
aliases: ["wardrobe", "衣柜", "换装衣柜", "衣柜换装", "共享大衣橱", "wardrobe_placer", "wardrobe_armoire", "wardrobe_crystal", "wardrobe_gothic", "wardrobe_heart", "wardrobe_insect", "wardrobe_vine", "wardrobe_yule"]
tags: [prefab, building, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wardrobe.lua", "languages/chinese_s.po", "recipes.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/wardrobe.lua", "components/skinner.lua", "popupmanager.lua", "screens/playerhud.lua", "screens/redux/wardrobepopupgridloadout.lua", "networkclientrpc.lua", "standardcomponents.lua", "components/workable.lua", "components/lootdropper.lua", "prefabskin.lua", "prefabs/skinprefabs.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 衣柜（wardrobe）

## 快速判断

- **更换玩家外观。** 建好衣柜后通过 `CHANGEIN` 进入自己的外观界面，服装与角色底模写到使用者 `skinner`。原版会话独占，默认更新范围为 3。稻草人用带目标的装扮分支，假人用实物装备交换。[构造](../../../raw/current/scripts/prefabs/wardrobe.lua#L92-L118)、[会话默认](../../../raw/current/scripts/components/wardrobe.lua#L18-L33)、[玩家修改](../../../raw/current/scripts/components/wardrobe.lua#L198-L245)、[[reference/prefabs/scarecrow#给稻草人换装与恢复]]、[[reference/prefabs/sewing_mannequin|假人]]
- **提交和演出。** 有效差异先尝试写到人物身上，然后隐藏角色，在衣柜内等 20 帧再播跳出。中断可结束演出，已经完成的服装写入不会随会话撤销。[应用顺序](../../../raw/current/scripts/components/wardrobe.lua#L198-L233)、[宿主延迟](../../../raw/current/scripts/prefabs/wardrobe.lua#L113-L118)、[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6874-L6927)
- **停用。** 点燃和受锤会结束现有会话。真正烧焦后默认移除 `wardrobe` 和标签，留下可锤除的残架。[点燃监听](../../../raw/current/scripts/components/wardrobe.lua#L72-L99)、[受锤](../../../raw/current/scripts/prefabs/wardrobe.lua#L49-L58)、[烧焦清理](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[移除](../../../raw/current/scripts/components/wardrobe.lua#L321-L328)

## 注册与构造

| 注册名 | 工厂与端 | 名称、配方及差异 |
|---|---|---|
| `wardrobe` | `fn` 添加网络、地图图标、障碍物，`wardrobe` 动作标签在 `SetPristine` 前就有。主模拟装配单人衣柜组件与 `open`／`active`／`cancel` 演出，锤击 4 点，并接大型结构可燃、中型传火、覆雪与工作作祟 helper。[端分界](../../../raw/current/scripts/prefabs/wardrobe.lua#L79-L118)、[锤击与 helper](../../../raw/current/scripts/prefabs/wardrobe.lua#L120-L138)、[注册](../../../raw/current/scripts/prefabs/wardrobe.lua#L141-L142) | 简中「衣柜」。科学二，4 木板、3 草。[PO](../../../raw/current/scripts/languages/chinese_s.po#L354550-L354552)、[配方](../../../raw/current/scripts/recipes.lua#L687) |
| `wardrobe_placer` | 同厂建造预览，使用 `closed` 动画。[注册](../../../raw/current/scripts/prefabs/wardrobe.lua#L141-L142) | 蓝图沿 [[reference/prefabs/blueprints]]。 |

## 关联机制导航

| 对象 | 接入与边界 | 入口与证据 |
|---|---|---|
| `wardrobe`、`CHANGEIN` | 设施提供动作标签、20 帧延迟和三个演出回调，组件管理使用者集合。独占和目标装扮是各自组件配置，本体沿用独占且不设可装扮目标。 | [[reference/components/wardrobe#进入双端弹窗与提交]]、[动作筛选](../../../raw/current/scripts/componentactions.lua#L968-L972)、[执行](../../../raw/current/scripts/actions.lua#L2801-L2825)、[默认及宿主配置](../../../raw/current/scripts/components/wardrobe.lua#L18-L33)、[装配](../../../raw/current/scripts/prefabs/wardrobe.lua#L113-L118) |
| `POPUPS.WARDROBE` 与玩家 SG | `usewardrobe` 执行动作，`openwardrobe` 开 UI，`changeinwardrobe` 处理隐藏、跳出和控制恢复。HUD 无目标选择自己的服装界面，有目标才走稻草人式界面。 | [SG 执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6773-L6835)、[柜内状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6873-L6927)、[HUD 分派](../../../raw/current/scripts/screens/playerhud.lua#L519-L542) |
| 玩家 `skinner` | 角色底模和服装四栏保存在人物组件。衣柜实体自身的存档钩子只写焦化情况，会话依附本次交互。 | [[reference/components/skinner]]、[人物存档](../../../raw/current/scripts/components/skinner.lua#L811-L826)、[设施存读](../../../raw/current/scripts/prefabs/wardrobe.lua#L67-L77) |
| 七个皮肤注册 | `wardrobe_armoire`、`wardrobe_crystal`、`wardrobe_gothic`、`wardrobe_heart`、`wardrobe_insect`、`wardrobe_vine`、`wardrobe_yule` 都走同一外观初始化。`wardrobe_armoire` 的皮肤名「共享大衣橱」没有在初始化时改会话共享字段。 | [皮肤登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15140-L15211)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L412265-L412267)、[外观入口](../../../raw/current/scripts/prefabskin.lua#L1587-L1588)、[公共皮肤初始化](../../../raw/current/scripts/prefabskin.lua#L106-L134) |

## 打开衣柜与提交

- **开始与退出。** 普通衣柜无 `dressable`，场景筛选不强制右键，`fire` 标签屏蔽候选。玩家 `usewardrobe` 第 13 帧移除 `busy` 并执行。服务端拒绝禁用、燃烧、重复或独占占用等情况。不可见时动作可能返回真，实际会话并未开启。进入后更新检查 `IsNear` 和可见性，人物离开或不可见会结束会话。[动作筛选](../../../raw/current/scripts/componentactions.lua#L968-L972)、[执行及视线](../../../raw/current/scripts/actions.lua#L2801-L2825)、[第 13 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6773-L6789)、[启动门禁](../../../raw/current/scripts/components/wardrobe.lua#L109-L148)、[持续检查](../../../raw/current/scripts/components/wardrobe.lua#L302-L317)
- **选择和实际写入。** 玩家界面按可用模式、皮肤有效性与归属整理五栏值。弹窗 RPC 对该弹窗参数检查可选字符串，由在用会话消费关闭事件；服务端换装还查玩家的状态、组件与底模集合，再按玩家自身现状算差异。普通衣柜先 `ApplySkins`，再跳进 `changeinwardrobe`。具体服装槽清除、重设和检查边界见组件页。[界面提交](../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L202-L216)、[弹窗传送](../../../raw/current/scripts/popupmanager.lua#L11-L17)、[参数检查](../../../raw/current/scripts/popupmanager.lua#L105-L117)、[接收](../../../raw/current/scripts/networkclientrpc.lua#L1096-L1110)、[会话处理](../../../raw/current/scripts/components/wardrobe.lua#L35-L51)、[应用路径](../../../raw/current/scripts/components/wardrobe.lua#L198-L245)、[[reference/components/wardrobe#换自己差异应用检查与时间点]]
- **锤拆、火烧与读档。** 每次锤击先由 `onhit` 关闭所有会话，末锤走返料和木质倒塌。独占会话的点燃监听会提前关闭，燃尽的默认结构流程会删组件并把工作量设为 1。燃烧中的存档按焦架恢复。玩家原服装的数据持久化仍由人物处理。[锤击和落料](../../../raw/current/scripts/prefabs/wardrobe.lua#L37-L58)、[工作回调顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[点燃处理](../../../raw/current/scripts/components/wardrobe.lua#L72-L86)、[焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[烧焦卸组件](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[衣柜存读](../../../raw/current/scripts/prefabs/wardrobe.lua#L67-L77)、[人物存档](../../../raw/current/scripts/components/skinner.lua#L811-L826)

## 验证记录

- 源码审阅：Steam build `26474873`，核对主体和皮肤注册、制作、独占门禁、实际 UI 与状态图、服装写入和拆烧。
- 未覆盖：实机联网库存服务、部分模式的界面、多人同帧争用、皮肤与声音视觉表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
