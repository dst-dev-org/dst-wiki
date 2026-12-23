---
title: "友善的稻草人（scarecrow）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "地表刷鸟选中乌鸦且预选生成点附近有稻草人时改选金丝雀；用右键给稻草人换装，衣服和署名分开保存。"
aliases: ["scarecrow", "scarecrow_placer", "友善的稻草人", "稻草人", "稻草人引金丝雀", "稻草人换装", "金丝雀生成条件"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/scarecrow.lua", "prefabutil.lua", "prefabs/forest.lua", "components/birdspawner.lua", "prefabs/birds.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "actions.lua", "componentactions.lua", "components/wardrobe.lua", "components/playeravatardata.lua", "components/skinner.lua", "stategraphs/SGwilson.lua", "popupmanager.lua", "screens/playerhud.lua", "screens/redux/scarecrowpopupgridloadout.lua", "standardcomponents.lua", "components/burnable.lua", "components/workable.lua", "components/lootdropper.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 友善的稻草人（scarecrow）

## 快速判断

- **引金丝雀。** 地表世界的 `birdspawner` 先按预选生成点所在的地皮选鸟。结果为 `crow` 时，点位半径 12 内有 `scarecrow` 标签就改选 `canary`。适合在有乌鸦候选的地皮附近布置。[世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L642-L649)、[选种](../../../raw/current/scripts/components/birdspawner.lua#L222-L249)、[半径](../../../raw/current/scripts/tuning.lua#L1803)
- **展示玩家服装。** 右键选装扮，进入稻草人服装界面。确认提交后给设施施加四槽服装，并同步操作者署名与服装数据。[动作候选](../../../raw/current/scripts/componentactions.lua#L968-L972)、[提交](../../../raw/current/scripts/components/wardrobe.lua#L235-L258)、[署名](../../../raw/current/scripts/prefabs/scarecrow.lua#L109-L122)
- **燃烧与停用。** 点燃会关闭正在使用的换装会话并改为尖叫脸。正常烧焦走结构残骸流程，移除引鸟标签和衣柜组件，留 1 点锤击工作量。[点火与烧焦](../../../raw/current/scripts/prefabs/scarecrow.lua#L72-L82)、[会话收尾](../../../raw/current/scripts/components/wardrobe.lua#L72-L98)、[结构清理](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[移除组件](../../../raw/current/scripts/standardcomponents.lua#L110-L129)

## 注册与构造

| 注册名 | 工厂、端与证据 |
|---|---|
| `scarecrow` | 网络建筑。Pristine 前设置障碍物物理、`structure`／`scarecrow` 标签、积雪符号与头像同步。主模拟追加交互、外观与燃烧组件，接入建成、装扮、唤醒和存读档回调。[注册](../../../raw/current/scripts/prefabs/scarecrow.lua#L228-L229)、[工厂](../../../raw/current/scripts/prefabs/scarecrow.lua#L150-L225) |
| `scarecrow_placer` | 同厂返回，配方选用的本地放置预览。用 `scarecrow` 的 bank／build 播 `idle`，无网络且不持久化。[预览注册](../../../raw/current/scripts/prefabs/scarecrow.lua#L228-L229)、[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L19) |

`STRINGS.NAMES.SCARECROW` 的简中为「友善的稻草人」。配方为 `TECH.SCIENCE_ONE`，用 1 南瓜、3 木板、3 采下的草，`min_spacing = 1.5`。主体可部署间距参数为 0.75，障碍物碰撞半径为 0.4。建成时播放放置动画与音效。[[reference/prefabs/blueprints#注册归属本页承接|稻草人蓝图]]沿用蓝图族入口。[译文](../../../raw/current/scripts/languages/chinese_s.po#L351770-L351772)、[配方](../../../raw/current/scripts/recipes.lua#L589)、[构造参数](../../../raw/current/scripts/prefabs/scarecrow.lua#L153-L164)、[建成事件](../../../raw/current/scripts/prefabs/scarecrow.lua#L66-L70)

## 关联机制导航

| 对象 | 使用边界与证据 |
|---|---|
| [[reference/components/birdspawner#诱饵恐吓与选鸟的边界|birdspawner]]、[[reference/prefabs/birds#生成入口|普通鸟]] | 世界组件消费 `scarecrow` 标签。`canary` 由 `birds.lua` 另行注册，飞行、着陆和受惊等后续动作交鸟自己的 Brain／SG。稻草人工厂中的 `scrapbook_adddeps` 仅把金丝雀列作图鉴关联。[选种与生成](../../../raw/current/scripts/components/birdspawner.lua#L220-L249)、[鸟安装 SG](../../../raw/current/scripts/prefabs/birds.lua#L310-L317)、[鸟安装 Brain](../../../raw/current/scripts/prefabs/birds.lua#L371-L381)、[金丝雀注册](../../../raw/current/scripts/prefabs/birds.lua#L439)、[图鉴关系](../../../raw/current/scripts/prefabs/scarecrow.lua#L183-L191) |
| [[reference/components/wardrobe#换目标宿主回调与皮肤分工|wardrobe]]、[[reference/components/skinner#非玩家和复制外观的边界|skinner]]、[[reference/components/playeravatardata#关键接口|playeravatardata]] | 主模拟衣柜把稻草人作为换装目标，`skinner` 用 `NON_PLAYER`／`NO_BASE`。头像同步在两端分配名字、角色和服装 net 字段，允许空名字。[构造接线](../../../raw/current/scripts/prefabs/scarecrow.lua#L176-L186)、[主模拟组件](../../../raw/current/scripts/prefabs/scarecrow.lua#L200-L216)、[非玩家设置](../../../raw/current/scripts/components/skinner.lua#L571-L575)、[头像字段](../../../raw/current/scripts/components/playeravatardata.lua#L30-L39)、[服装字段](../../../raw/current/scripts/components/playeravatardata.lua#L54-L67) |
| [[reference/components/inspectable]]、[[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/prefabs/collapse_big#注册与构造|collapse_big]] | 主模拟检视和锤击。工作量初始为 6，锤击仅在非装扮且未烧焦时播放受击换脸。锤完结算掉落，生成木材质倒塌特效后移除本体。[挂载](../../../raw/current/scripts/prefabs/scarecrow.lua#L189-L198)、[锤击](../../../raw/current/scripts/prefabs/scarecrow.lua#L50-L64) |
| [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/lunarhailbuildup]]、[[reference/components/hauntable]] | 主模拟用中型燃烧和传热 helper，积雪 helper 追加雹积累。`MakeHauntableWork` 挂上作祟组件，本版工作回调返回 `false`。[设施接线](../../../raw/current/scripts/prefabs/scarecrow.lua#L200-L213)、[燃烧](../../../raw/current/scripts/standardcomponents.lua#L178-L187)、[传热](../../../raw/current/scripts/standardcomponents.lua#L217-L229)、[积雪](../../../raw/current/scripts/standardcomponents.lua#L843-L863)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 动画与外观 | 主体用 `scarecrow` bank／build、脸符号 `swap_scarecrow_face`，并从 `shadow_skinchangefx` 覆盖换装演出符号。初建和唤醒调用 `ChangeFace`，燃烧期间换成尖叫脸组。[资源声明](../../../raw/current/scripts/prefabs/scarecrow.lua#L3-L8)、[换脸](../../../raw/current/scripts/prefabs/scarecrow.lua#L35-L48)、[符号覆盖](../../../raw/current/scripts/prefabs/scarecrow.lua#L166-L174)、[初始化和唤醒](../../../raw/current/scripts/prefabs/scarecrow.lua#L215-L225) |

## 金丝雀如何出现

1. 原版地表的自然活鸟任务按玩家运行，夜间停排程。每次先检查玩家附近 64 范围内带 `bird` 标签的实体数量，再找可用生成点。月雹期间排程可换到鸟尸任务。[计数与排程](../../../raw/current/scripts/components/birdspawner.lua#L154-L213)、[选点](../../../raw/current/scripts/components/birdspawner.lua#L461-L485)
2. `PickBird` 查的是**预选生成点**到稻草人，而非玩家到稻草人。岩石地、泥地和沼泽的地皮表只列乌鸦，草地表只列红雀，草原和森林会在两种之间选。暴食模式（`quagmire`）直接选择鸽子，嘉年华把非乌鸦候选改成乌鸦所走的分支不会接着执行稻草人判定。雹后若命中变异分支则可覆盖金丝雀候选。[地皮表](../../../raw/current/scripts/components/birdspawner.lua#L16-L35)、[选种顺序](../../../raw/current/scripts/components/birdspawner.lua#L220-L250)
3. 活鸟路径按结果调用 `SpawnPrefab`，随后仍可能把落点挪向可用诱饵或鸟陷阱。鸟尸路径同样读取选种，但生成 `birdcorpse`，以鸟种选择外观。活鸟落地及进鸟笼之后的用途分别见[[reference/prefabs/birds#生成入口|普通鸟]]与[[reference/prefabs/birdcage|鸟笼]]。[鸟尸与外观](../../../raw/current/scripts/components/birdspawner.lua#L487-L515)、[活鸟与诱饵](../../../raw/current/scripts/components/birdspawner.lua#L518-L565)

## 给稻草人换装与恢复

- **打开。** `dressable` 目标在通常的场景动作收集里从右键给 `CHANGEIN`。玩家 `usewardrobe` 第 13 帧执行动作，通过衣柜启用、燃烧和占用门禁且能看见目标时打开。会话默认不可共享，更新时以距离 3 和可见性检查退出。`openwardrobe` 将目标交给 `POPUPS.WARDROBE`，HUD 有目标时打开稻草人界面。[动作候选](../../../raw/current/scripts/componentactions.lua#L968-L972)、[动作执行](../../../raw/current/scripts/actions.lua#L2797-L2825)、[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6774-L6789)、[会话](../../../raw/current/scripts/components/wardrobe.lua#L18-L33)、[开始门禁](../../../raw/current/scripts/components/wardrobe.lua#L109-L148)、[退出](../../../raw/current/scripts/components/wardrobe.lua#L302-L317)、[弹窗入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6826-L6835)、[弹窗分发](../../../raw/current/scripts/popupmanager.lua#L109-L117)、[HUD](../../../raw/current/scripts/screens/playerhud.lua#L519-L542)
- **提交。** 选择界面确认时按五栏传服装数据，取消则不传皮肤列表。衣柜收到有效提交进入玩家的 `dressupwardrobe`，1 秒超时执行目标回调，提前退出也会尝试尚未消费的同一回调。此后稻草人播变身动画，停用衣柜并加 `NOCLICK`。从设施播放阶段起数 44 帧才更新四槽服装与头像数据，再过 6 帧解除停用及 `NOCLICK`。[界面提交](../../../raw/current/scripts/screens/redux/scarecrowpopupgridloadout.lua#L155-L175)、[关闭消息](../../../raw/current/scripts/components/wardrobe.lua#L35-L51)、[目标状态切换](../../../raw/current/scripts/components/wardrobe.lua#L186-L196)、[玩家状态回调](../../../raw/current/scripts/stategraphs/SGwilson.lua#L6996-L7047)、[设施计时](../../../raw/current/scripts/prefabs/scarecrow.lua#L84-L106)、[目标服装与事件](../../../raw/current/scripts/components/wardrobe.lua#L235-L258)、[头像写回](../../../raw/current/scripts/prefabs/scarecrow.lua#L109-L122)
- **存读档。** 头像同步组件保存名字和角色，服装由 `skinner` 保存。读档先恢复组件数据，设施未烧焦时再把两处信息合回头像同步。保存时仍在燃烧或已烧焦都会写 `burnt`，读档走烧焦回调。[头像保存](../../../raw/current/scripts/components/playeravatardata.lua#L171-L189)、[服装保存](../../../raw/current/scripts/components/skinner.lua#L811-L848)、[加载顺序](../../../raw/current/scripts/entityscript.lua#L2001-L2022)、[设施存读档](../../../raw/current/scripts/prefabs/scarecrow.lua#L125-L148)

## 常见陷阱与限制

- **火烧与结束任务。** 燃烧标签出现时，换装候选会消失，已有衣柜会话由 `onignite` 收尾，引鸟标签保留到烧焦回调。模组若让烧焦回调提前撞上尚存的 `_dressuptask`，原回调先用默认结构清理移除 `wardrobe`，接着 `CancelDressup` 仍会调用该组件。直接扩展该时序时需处理有效任务与组件次序。[燃烧标签](../../../raw/current/scripts/components/burnable.lua#L12-L15)、[点燃事件](../../../raw/current/scripts/components/burnable.lua#L369-L378)、[关闭会话](../../../raw/current/scripts/components/wardrobe.lua#L72-L98)、[设施回调顺序](../../../raw/current/scripts/prefabs/scarecrow.lua#L22-L29)、[烧焦](../../../raw/current/scripts/prefabs/scarecrow.lua#L72-L82)、[默认移除](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[组件清除顺序](../../../raw/current/scripts/entityscript.lua#L670-L684)
- **返料由锤完触发。** `workable` 归零后执行 `onhammered`。正常拆除按配方数量乘 0.5 后逐项向上取整，得到 1 南瓜、2 木板、2 采下的草。燃烧与烧焦路径由 `lootdropper` 继续判材料变化，烧焦按 0.25 计算配方量并另判木炭。[锤击结算](../../../raw/current/scripts/components/workable.lua#L148-L164)、[按配方生成](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[烧焦追加](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[掉落加工](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)、[返料比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 验证记录

- 源码审阅：Steam build `26474873`，核对主体与预览、简中显示、配方、引鸟选种与生成点、换装动作和状态链、烧拆与存读档。
- 未覆盖：不同皮肤的最终视觉、多玩家换装界面、地图上各地皮选点的实际频率。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
