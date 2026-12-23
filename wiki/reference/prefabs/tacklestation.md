---
title: "钓具容器（tacklestation）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "钓具容器在普通制作菜单提供钓鱼科技 1 级，供浮标和常规假饵原型制作。原版钓具广告由玩家阅读学习，锤拆或烧尽会重发站体仍保存的旧广告。"
aliases: ["tacklestation", "tacklestation_placer", "钓具容器", "钓具工作台", "钓具容器解锁", "钓鱼科技", "鱼饵制作", "钓具广告旧档", "tackle_station_shell", "虫胶钓具容器"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tacklestation.lua", "prefabs/tacklesketch.lua", "components/craftingstation.lua", "components/prototyper.lua", "components/builder.lua", "components/teacher.lua", "components/tacklesketch.lua", "components/lootdropper.lua", "components/workable.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 钓具容器（tacklestation）

## 快速判断

- **设施与配方。** 用科学一级原型建造钓具容器，建成后提供钓鱼一级 `FISHING = 1`。普通制作菜单可原型制作八款浮标、三款勺饵和三款亮片饵。海钓竿本身使用科学一级配方。[建造](../../../raw/current/scripts/recipes.lua#L382-L387)、[钓具配方](../../../raw/current/scripts/recipes.lua#L642-L664)、[科技树](../../../raw/current/scripts/tuning.lua#L1399-L1401)
- **广告由谁学习。** 玩家对自己读具名广告，成功后配方进入人物学习表。拆除或烧尽工作台时，若有旧站内广告记录，会按当时仍存记录重新生成对应广告。[广告组件](../../../raw/current/scripts/prefabs/tacklesketch.lua#L79-L95)、[教师动作候选](../../../raw/current/scripts/componentactions.lua#L1840-L1851)、[站内掉落](../../../raw/current/scripts/prefabs/tacklestation.lua#L21-L25)
- **对象区分。** 钓具容器是在地面建造的原型机。可拾取的 [[reference/prefabs/tackle-containers|钓具箱和超级钓具箱]] 各有商店配方。[箱类配方](../../../raw/current/scripts/recipes.lua#L938-L949)、[站体构造](../../../raw/current/scripts/prefabs/tacklestation.lua#L139-L168)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 证据 |
|---|---|---|
| `tacklestation` 钓具容器 | `fn` 创建网络建筑，以 `tackle_station` 为动画 bank 和 build。`SetPristine` 前设 `prototyper`、`structure`、`tacklestation` 标签。主模拟接入站内配方表、钓鱼树、可燃、锤拆和作祟。 | [注册](../../../raw/current/scripts/prefabs/tacklestation.lua#L207-L208)、[同版简中](../../../raw/current/scripts/languages/chinese_s.po#L353025-L353027)、[构造](../../../raw/current/scripts/prefabs/tacklestation.lua#L139-L202) |
| `tacklestation_placer` | `MakePlacer` 返回的放置预览，使用同一资源的 `idle`。建造配方以 1 浮木桩、1 电子元件、1 骨头碎片预制建筑。 | [预览](../../../raw/current/scripts/prefabs/tacklestation.lua#L207-L208)、[配方](../../../raw/current/scripts/recipes.lua#L385) |
| `tackle_station_shell` 虫胶钓具容器 | `CreatePrefabSkin` 的 `base_prefab` 为 `tacklestation`，皮肤清单也归该宿主。皮肤初始化在主模拟或带 `placer` 的实例设 `tackle_station_shell` build。站体工厂继续设置原型机和钓鱼树。 | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12655-L12664)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1933-L1936)、[初始化](../../../raw/current/scripts/prefabskin.lua#L1526-L1527)、[共用入口](../../../raw/current/scripts/prefabskin.lua#L106-L111)、[站体行为](../../../raw/current/scripts/prefabs/tacklestation.lua#L182-L188)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L411205-L411207) |

## 原型制作与广告

- **选站与学习。** 默认选站扫描半径为 4，使用者只激活一台合格原型机。钓具容器的制作菜单定义为 `is_crafting_station = false`，因此在普通制作菜单按科技筛选制作。用它首次原型制作普通浮标或假饵，成功回调激活当前站并学习人物配方。已学配方可离站制作。四款隐士鱼饵为 `TECH.LOST`，钓鱼一级无法满足，需用相应广告教会人物，亦可向隐士买成品。[扫描](../../../raw/current/scripts/components/builder.lua#L235-L274)、[距离](../../../raw/current/scripts/tuning.lua#L341-L346)、[UI 登记](../../../raw/current/scripts/recipes.lua#L13-L15)、[学习](../../../raw/current/scripts/components/builder.lua#L1041-L1089)、[已学配方](../../../raw/current/scripts/components/builder.lua#L883-L888)、[四款配方](../../../raw/current/scripts/recipes.lua#L661-L664)、[商店](../../../raw/current/scripts/recipes.lua#L941-L944)
- **读广告。** 先对自己使用 `TEACH`，由 `teacher` 检查玩家已有配方及能否学习。学会后发学习事件并移除广告。具体物品、广告注册和获取入口见 [[reference/prefabs/sketches#关键流程两条学习链|雕塑草图与钓具广告]] 与 [[reference/prefabs/oceanfishing-accessories|海钓配件]]。[候选](../../../raw/current/scripts/componentactions.lua#L1848-L1852)、[结算](../../../raw/current/scripts/components/teacher.lua#L10-L28)、[广告事件](../../../raw/current/scripts/prefabs/tacklesketch.lua#L46-L48)
- **旧交付动作。** `GIVE_TACKLESKETCH` 的候选依赖物品的 `tacklesketch` 组件。原版广告工厂注释掉该组件的挂载，实际挂 `teacher`，同名标签不启用这个组件动作。若有外部接回旧组件，候选检查站标签、起火和阴燃状态。执行时要求目标仍有 `craftingstation`、未着火且未焦，已登记的广告会被拒绝。成功才由旧组件在站上 `LearnItem`、推 `onlearnednewtacklesketch` 并移除广告。站上保存的普通配方记录也不能取代人物学习，因为 `Builder` 只把 `nounlock` 的站内条目列为临时解锁。[组件注册](../../../raw/current/scripts/entityscript.lua#L655-L665)、[动作注册](../../../raw/current/scripts/componentactions.lua#L3192-L3198)、[旧候选](../../../raw/current/scripts/componentactions.lua#L1840-L1846)、[原版挂载](../../../raw/current/scripts/prefabs/tacklesketch.lua#L79-L89)、[旧动作](../../../raw/current/scripts/actions.lua#L5146-L5160)、[旧组件](../../../raw/current/scripts/components/tacklesketch.lua#L13-L18)、[临时解锁](../../../raw/current/scripts/components/builder.lua#L276-L298)

## 反馈、拆除与读档

- **启停与使用。** 第一个使用者和最后一个使用者触发原型机启停回调。站体在没有激活动画任务时才由该回调切换表现。`onactivate` 播放 `use` 并重排收尾任务，收尾按当时 `prototyper.on` 返回近旁循环或空闲。旧广告学习事件只播放收件表现。[使用者](../../../raw/current/scripts/components/prototyper.lua#L36-L65)、[站体回调](../../../raw/current/scripts/prefabs/tacklestation.lua#L53-L108)
- **完成锤拆。** 工作量初始 4。完成时先按建筑配方返料，再按站内物品键各生成一件，随后播放金属倒塌并移除站体。正常返 1 浮木桩、1 电子元件、1 骨头碎片，返料取各项折半后向上取整。[重发广告](../../../raw/current/scripts/prefabs/tacklestation.lua#L21-L25)、[完成回调](../../../raw/current/scripts/prefabs/tacklestation.lua#L33-L40)、[接线](../../../raw/current/scripts/prefabs/tacklestation.lua#L173-L188)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[配方](../../../raw/current/scripts/recipes.lua#L385)
- **烧尽及存档。** 烧尽先重发旧广告，再清空站内列表。默认焦化移除原型组件并把锤拆工作量设为 1。宿主在正燃或已焦时记 `burnt`，读档时组件先装回库存记录，随后焦化回调重发并清空记录。烧后再拆时，已经清空的广告列表不再发出物品。[焦化与存档](../../../raw/current/scripts/prefabs/tacklestation.lua#L120-L137)、[列表存档](../../../raw/current/scripts/components/craftingstation.lua#L80-L103)、[加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[焦架状态](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[移除组件](../../../raw/current/scripts/standardcomponents.lua#L110-L129)

## 关联机制导航

| 类型／对象 | 关系及条件 | Wiki／源码入口 |
|---|---|---|
| 组件 `prototyper`、`craftingstation` | 站体提供钓鱼树与可保存的旧记录。正常使用的菜单学习链见原型机共有机制。 | [[reference/components/prototyper]]、[[reference/components/craftingstation]]、[[reference/prefabs/researchlab#原型制作与学习|原型制作与学习]]、[构造](../../../raw/current/scripts/prefabs/tacklestation.lua#L182-L188) |
| 组件 `inspectable`、`workable`、`lootdropper` | 主模拟挂载检查、锤击和结算。锤击动画回调略过焦架。 | [锤击回调](../../../raw/current/scripts/prefabs/tacklestation.lua#L42-L51)、[挂载](../../../raw/current/scripts/prefabs/tacklestation.lua#L173-L180)、[工作量执行](../../../raw/current/scripts/components/workable.lua#L148-L164) |
| 组件 `burnable`、`propagator`、`hauntable` | 大型燃烧与蔓延。作祟时，未焦且正在启用则调用使用表现，否则只走抛动请求。 | [挂载](../../../raw/current/scripts/prefabs/tacklestation.lua#L190-L196)、[作祟](../../../raw/current/scripts/prefabs/tacklestation.lua#L110-L118) |
| 关联 Prefab `tacklesketch`、`collapse_small`、`small_puff` | 广告在站体掉落路径按记录键生成，锤拆生出倒塌。`small_puff` 出现在依赖表中。 | [[reference/prefabs/sketches]]、[[reference/prefabs/collapse_big]]、[依赖](../../../raw/current/scripts/prefabs/tacklestation.lua#L7-L11)、[实际生成](../../../raw/current/scripts/prefabs/tacklestation.lua#L21-L40) |

## 验证记录

- `dst_build` 记录 Steam build `26474873` 的整页核验基线，覆盖主体、预览、原型菜单、广告链、锤拆和烧尽读档。Steam build `26797476` 定向核对虫胶皮肤注册、宿主、简中名及外观初始化。
- 游戏运行：未运行。未覆盖界面和声音实机时序、旧广告存档实跑、逐款配件获取概率。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
