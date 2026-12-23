---
title: "骷髅、玩家骷髅与易碎骷髅"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "骷髅和矮坟可锤取骨头碎片。矮坟分旧骷髅读档替代和玩家死亡遗骸，玩家矮坟纳入世界遗骸数量清扫，死因和头像取决于生成时取得的数据与存档记录。易碎骷髅锤毁另产灰烬。"
aliases: ["skeleton", "skeleton_notplayer", "skeleton_player", "scorched_skeleton", "骷髅", "生物骷髅", "玩家骷髅", "易碎骷髅", "烧焦骷髅", "骷髅怎么敲", "骷髅掉骨头碎片", "死亡遗骸", "玩家骷髅消失", "skeleton_notplayer_1", "skeleton_notplayer_2", "shallow_grave", "shallow_grave_player", "矮坟", "玩家矮坟", "敲矮坟"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/skeleton.lua", "prefabs/scorched_skeleton.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "prefabs/corpses_defs.lua", "components/skeletonsweeper.lua", "prefabs/world.lua", "map/static_layouts/abandonedboat.lua", "map/static_layouts/skeleton_notplayer.lua", "map/static_layouts/dragonfly_arena.lua", "components/lootdropper.lua", "tuning.lua", "languages/chinese_s.po", "actions.lua", "prefabs/shallow_grave.lua", "stategraphs/SGplayer_hosted.lua", "components/playeravatardata.lua", "components/inspectable.lua", "components/workable.lua", "entityscript.lua", "prefabs/wendy_recipe_gravestone.lua", "components/writeable.lua", "recipes.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 骷髅、玩家骷髅与易碎骷髅

## 快速判断

- 布景和生物骷髅、玩家骷髅、易碎骷髅及两种矮坟都可锤。主产物是骨头碎片，易碎骷髅另有灰烬。玩家遗骸另有数量清扫规则。[普通与玩家表](../../../raw/current/scripts/prefabs/skeleton.lua#L13-L24) [易碎表](../../../raw/current/scripts/prefabs/scorched_skeleton.lua#L14-L29) [矮坟挂载](../../../raw/current/scripts/prefabs/shallow_grave.lua#L135-L147) [清扫](../../../raw/current/scripts/components/skeletonsweeper.lua#L85-L104)
- [矮坟](#矮坟)的两项注册分别用于旧骷髅读档替代和玩家死亡遗骸，温蒂的墓碑配方可选这两类遗骸作为建造位置。[旧档替代](../../../raw/current/scripts/prefabs/skeleton.lua#L64-L75) [玩家死亡分流](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L116-L145) [温蒂配方](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L90-L108)

## 普通骷髅与生物骷髅

`skeleton` 和 `skeleton_notplayer` 都实显「骷髅」。前者可见于废船等布景，工厂随机选 1–6 号外观。后者从 7–8 中选，并共用 `skeleton_notplayer` 名称覆写。洞穴的双骷髅布景使用两个固定外观注册 `skeleton_notplayer_1` 和 `skeleton_notplayer_2`，分别选 7、8 号外观，均覆写显示名为 `skeleton_notplayer` 的「骷髅」。它们共享 3 点锤击工作量，工作结束结算两件[[reference/prefabs/boneshard|骨头碎片]]及一项基础 10% 的图鉴页机会，再播放碎裂效果并移除。Prefab 另保存外观编号。[注册](../../../raw/current/scripts/prefabs/skeleton.lua#L235-L240) [简中同名](../../../raw/current/scripts/languages/chinese_s.po#L352220-L352232) [废船布置](../../../raw/current/scripts/map/static_layouts/abandonedboat.lua#L139) [双骷髅布置](../../../raw/current/scripts/map/static_layouts/skeleton_notplayer.lua#L53-L64) [外观选择](../../../raw/current/scripts/prefabs/skeleton.lua#L178-L198) [锤击挂载](../../../raw/current/scripts/prefabs/skeleton.lua#L149-L167) [工作量](../../../raw/current/scripts/tuning.lua#L868) [普通掉落表](../../../raw/current/scripts/prefabs/skeleton.lua#L13-L18) [锤碎和存档](../../../raw/current/scripts/prefabs/skeleton.lua#L50-L75)

普通工厂若见 `TheSim:HasPlayerSkeletons()` 为假，会隐藏并排零延时自删。共享读档函数在该条件下另在原位生成 `shallow_grave`。此处说的是载入已有骷髅，和刚死亡时选择 `shallow_grave_player` 的分支分别结算。[创建门禁](../../../raw/current/scripts/prefabs/skeleton.lua#L169-L172) [读档替代](../../../raw/current/scripts/prefabs/skeleton.lua#L64-L75) [死亡分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L116-L145)

## 玩家骷髅

`skeleton_player` 仍实显「骷髅」。普通玩家工厂设定这一死亡产品。死亡产物流程通过留尸门禁时会生成独立的 [[reference/prefabs/corpses#玩家遗体与骷髅|玩家遗体（playercorpse）]]，否则按骷髅支持状态在原处建玩家骷髅或玩家矮坟。独立遗体走侵蚀回调时也按该开关选择遗骸，并传入角色、死因或击杀者和头像数据。游戏模式走可复活的留尸流程时，留在场上的是原玩家实体，`REVIVE_CORPSE` 的目标须有该模式为玩家安装的 `revivablecorpse`。玩家骷髅用同一锤击回调，掉落表固定两件骨头碎片。死因描述与遗骸年龄另有读写。[实际注册](../../../raw/current/scripts/prefabs/skeleton.lua#L237) [玩家名键](../../../raw/current/scripts/languages/chinese_s.po#L352235-L352237) [玩家配置](../../../raw/current/scripts/prefabs/player_common.lua#L2923) [死亡产物分流](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L104-L145) [尸体替换](../../../raw/current/scripts/prefabs/corpses_defs.lua#L148-L162) [模式组件](../../../raw/current/scripts/prefabs/player_common.lua#L2472-L2474) [原玩家留场](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L774-L793) [复活动作](../../../raw/current/scripts/actions.lua#L4132-L4139) [描述与头像](../../../raw/current/scripts/prefabs/skeleton.lua#L35-L45) [读写](../../../raw/current/scripts/prefabs/skeleton.lua#L77-L120) [玩家表](../../../raw/current/scripts/prefabs/skeleton.lua#L20-L24)

玩家骷髅生成会通知世界的遗骸清扫组件。启用清扫时，默认保留至多 100 个已登记遗骸，超额从较旧者起清理。走骷髅的 `Decay` 回调时删本体，在原址落 1 灰烬并播塌落，开服初始化超额清理则直接移除。[世界接线](../../../raw/current/scripts/prefabs/world.lua#L602) [登记与退化回调](../../../raw/current/scripts/prefabs/skeleton.lua#L218-L230) [排序和新增时清扫](../../../raw/current/scripts/components/skeletonsweeper.lua#L25-L50) [初始化与清理](../../../raw/current/scripts/components/skeletonsweeper.lua#L73-L104) [默认上限](../../../raw/current/scripts/tuning.lua#L3234) [退化](../../../raw/current/scripts/prefabs/skeleton.lua#L28-L33)

## 矮坟

`shallow_grave`、`shallow_grave_player` 同样显示「矮坟」。共用联网工厂，标记 `skeleton_standin`，主模拟加 `inspectable`、`lootdropper` 和 `workable`。玩家变体在端分界前安装 `playeravatardata`，主模拟额外用 `skeleton_player` 检视键，悬停名仍取各自的注册名称。[注册](../../../raw/current/scripts/prefabs/shallow_grave.lua#L201-L202) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L352085-L352092) [公共与玩家工厂](../../../raw/current/scripts/prefabs/shallow_grave.lua#L110-L199) [检视键](../../../raw/current/scripts/components/inspectable.lua#L1-L21) [名称写入](../../../raw/current/scripts/entityscript.lua#L840-L849) [悬停取名](../../../raw/current/scripts/entityscript.lua#L687-L692)

- **读旧骷髅与玩家死亡。** 骷髅不受支持时，旧骷髅与旧玩家骷髅读档都会经共享回调在原位生成普通矮坟，新坟只取得旧骷髅的坐标。玩家进入死亡产物流程后，通过留尸门禁会先造独立遗体，未通过时按骷髅支持状态选玩家骷髅或玩家矮坟，生成成功才写坐标、死因和头像。独立玩家遗体走侵蚀回调时也做同一选择，最后移除原遗体。被附身玩家的躯体死亡动画结束后另走状态图入口，位置须可通行且设有骷髅注册，拿不到该用户的客户端表时仍可能留坟但不写描述及头像。[读档替代](../../../raw/current/scripts/prefabs/skeleton.lua#L64-L75) [玩家骷髅读档](../../../raw/current/scripts/prefabs/skeleton.lua#L95-L99) [旧本体移除](../../../raw/current/scripts/prefabs/skeleton.lua#L167-L172) [清理玩家入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L148-L153) [转鬼入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L673-L689) [死亡产物](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L104-L145) [遗体侵蚀](../../../raw/current/scripts/prefabs/corpses_defs.lua#L148-L162) [附身躯体](../../../raw/current/scripts/stategraphs/SGplayer_hosted.lua#L125-L174)
- **锤击。** 两项共用 3 点 `HAMMER` 工作量，工作量耗尽后在原处掉两件骨头碎片，生成岩石材质的塌落效果并移除。普通矮坟使用名字为 `shallow_grave_player` 的共享掉落表，玩家矮坟则改用 `skeleton_player` 表，两表都固定两件骨头碎片。进度沿用 `workable` 的默认不保存行为。实际扣量须通过动作的同类工作门禁，`GRAVEDIG` 要求目标具有 `gravediggable`，两项工厂均未挂载。[工作接线](../../../raw/current/scripts/prefabs/shallow_grave.lua#L135-L147) [基准量](../../../raw/current/scripts/tuning.lua#L868) [普通表及完工](../../../raw/current/scripts/prefabs/shallow_grave.lua#L12-L16) [塌落](../../../raw/current/scripts/prefabs/shallow_grave.lua#L42-L50) [玩家表切换](../../../raw/current/scripts/prefabs/shallow_grave.lua#L186-L196) [玩家表](../../../raw/current/scripts/prefabs/skeleton.lua#L20-L24) [存档默认](../../../raw/current/scripts/components/workable.lua#L27-L36) [工作量存档分支](../../../raw/current/scripts/components/workable.lua#L106-L120) [工具动作门禁](../../../raw/current/scripts/actions.lua#L1694-L1699) [挖墓门禁](../../../raw/current/scripts/actions.lua#L6239-L6253)
- **温蒂立墓碑。** `wendy_makegravemounds` 解锁的配方预览会在 1 单位内寻找带 `skeleton` 或 `skeleton_standin` 的目标，剔除位于平台上的遗骸，吸附余下第一项。筛选后为空便拒绝放置。实际结束书写时，代理在自身附近重新查找遗骸，不再按平台筛选，若仍找到就直接移除，再在代理位置生成墓碑。附近遗骸已消失时仍继续立碑。有效书写提交和离开书写范围都会走结束回调，墓志铭只在有文字时设置；这条链直接移除遗骸，绕过矮坟锤击掉落。[配方](../../../raw/current/scripts/recipes.lua#L161) [吸附与放置](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L90-L125) [代理开启书写](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L13-L20) [结束并立碑](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L26-L54) [近处目标筛选](../../../raw/current/scripts/simutil.lua#L31-L42) [回调装配](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L77-L84) [提交与结束](../../../raw/current/scripts/components/writeable.lua#L187-L226) [离开范围](../../../raw/current/scripts/components/writeable.lua#L246-L254) · [[reference/prefabs/gravestone|墓碑]]
- **玩家数据与保留。** 玩家矮坟保存已有的死者、死因或击杀者数据，并在年龄为正时保存年龄。读档须有角色且至少有死因或击杀者，才恢复这组字段、正数年龄与旧 `avatar` 字段。正数年龄恢复为负的出生时刻，用于清扫排序。当前的 `playeravatardata` 数据由组件单独保存和读回。玩家矮坟在构造时便发 `ms_skeletonspawn` 登记世界遗骸队列，缺少描述数据的变体也会登记。启用清扫时，默认超 100 件按时间清旧者，正常清扫的退化回调会移除矮坟并留下灰烬与塌落效果，世界初始化清扫直接移除。普通矮坟沿用共享工厂的基础动画存档回调，不发该登记事件。[字段与读回条件](../../../raw/current/scripts/prefabs/shallow_grave.lua#L52-L106) [退化](../../../raw/current/scripts/prefabs/shallow_grave.lua#L20-L25) [头像持久化](../../../raw/current/scripts/components/playeravatardata.lua#L171-L233) [组件先读档](../../../raw/current/scripts/entityscript.lua#L2000-L2021) [登记](../../../raw/current/scripts/prefabs/shallow_grave.lua#L175-L196) [世界组件](../../../raw/current/scripts/prefabs/world.lua#L602) [队列维护](../../../raw/current/scripts/components/skeletonsweeper.lua#L25-L50) [初始化与清扫](../../../raw/current/scripts/components/skeletonsweeper.lua#L73-L104) [保留量](../../../raw/current/scripts/tuning.lua#L3234)

## 易碎骷髅

`scorched_skeleton` 实显「易碎骷髅」，例如可见于龙蝇场地布景。独立工厂随机六种外观并保存编号，3 点锤击完成后移除。固定掉 1 骨头碎片、1 [[reference/prefabs/ashes-and-charcoal#获得链|灰烬]]，另有 75% 的第二件骨材及 75%、50%、25% 三条各自掷骰的额外灰烬。列值为共享表基础概率，有实际幸运主体时会调整。它在不支持骷髅的环境同样隐去并排自删，读档回调只恢复外观。[注册与门禁](../../../raw/current/scripts/prefabs/scorched_skeleton.lua#L69-L88) [名称](../../../raw/current/scripts/languages/chinese_s.po#L351775-L351777) [布置样本](../../../raw/current/scripts/map/static_layouts/dragonfly_arena.lua#L690) [外观与存读](../../../raw/current/scripts/prefabs/scorched_skeleton.lua#L31-L58) [逐项表与锤碎](../../../raw/current/scripts/prefabs/scorched_skeleton.lua#L14-L29) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [共享表掷骰](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。温蒂墓碑预览剔除平台遗骸后吸附剩余首项，结束书写时的重查不做该筛选。仅静态核对，未实机测试。
- 已按 Steam build 26474873 核对四个主要注册、两种固定外观的独立注册、布景样本、玩家死亡分流与遗骸清扫、锤击和掉落表。未穷举角色各自的死亡覆盖、所有布景或联机显示。
- Steam build 26797476 核对两种矮坟的生成、简中名、锤击、温蒂立碑、读档和清扫。既有 Lua 证据字节一致，既有简中锚的文字和行号一致。各游戏模式的引擎开关配置、附身躯体的联机表现未实测。未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
