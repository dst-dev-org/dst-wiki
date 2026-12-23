---
title: "月晷（moondial）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月晷未玻璃化时读取世界月相与盈亏更新倒影和照明，月亮风暴的世界状态可使它玻璃化并在解除时退回碎片。点出三级月亮姐妹情的温蒂可在地表夜间按月相转换已召出的阿比盖尔。"
aliases: ["moondial", "月晷", "月相仪", "月晷怎么看满月", "月晷为什么不变", "月晷玻璃化", "月晷掉月亮碎片", "温蒂月晷变虚影", "阿比盖尔怎么变回来", "moondial_placer", "moondial_an", "新月晷"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moondial.lua", "stategraphs/SGmoondial.lua", "prefabutil.lua", "entityscript.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabs/blueprint.lua", "prefabs/books.lua", "prefabs/moonglass.lua", "prefabs/skilltree_wendy.lua", "prefabs/abigail.lua", "stategraphs/SGabigail.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "components/clock.lua", "components/worldstate.lua", "components/moonstormmanager.lua", "components/moonstorms.lua", "components/ghostgestalter.lua", "components/lootdropper.lua", "components/stackable.lua", "standardcomponents.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月晷（moondial）

## 快速判断

- 职责与适用。月晷是读世界月相的建筑，未玻璃化时用倒影和光源体现五档月相与盈亏。正常月相更新中半月开始亮灯，满月半径为 5。实际改月相时钟的接入例是 [[reference/prefabs/books-weather-and-light|月之魔典]]。[月晷更新](../../../raw/current/scripts/prefabs/moondial.lua#L17-L49)、[时钟强设](../../../raw/current/scripts/components/clock.lua#L232-L248)、[魔典发出请求](../../../raw/current/scripts/prefabs/books.lua#L845-L865)
- 优先使用。查月相读数、洞穴检查与月暴解除看[世界月相与玻璃化](#世界月相与玻璃化)。温蒂技能和盈亏门禁看[阿比盖尔形态转换](#阿比盖尔形态转换)。
- 重要副作用。世界的月暴状态从真变假时，已玻璃化的月晷可能补半径 4 内首个合格候选堆的一枚，或弹一枚普通月亮碎片；取决于初始化／实体休眠与清醒的不同路径。玻璃化时直接锤毁也会额外掉落普通月亮碎片。[解除分支](../../../raw/current/scripts/prefabs/moondial.lua#L51-L73)、[清醒状态结算](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L146-L162)、[拆时掉落](../../../raw/current/scripts/prefabs/moondial.lua#L75-L79)、[掉落注入](../../../raw/current/scripts/prefabs/moondial.lua#L99-L103)
- 修改边界。外观状态由月晷 SG 消费，温蒂动作经玩家 SG 和月晷回调发请求，形态变化提交由阿比盖尔的 SG 负责。[月晷挂载](../../../raw/current/scripts/prefabs/moondial.lua#L198-L218)、[玩家动作映射](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1741)、[形态请求](../../../raw/current/scripts/prefabs/abigail.lua#L727-L737)、[阿比盖尔状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L844-L873)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moondial` | `fn` → Transform、AnimState、SoundEmitter、Network、MiniMapEntity、Light，半径 0.45 的障碍物理与 `structure` → Pristine → 主模拟挂工作、检查、掉落、幽灵形态交互、世界监听和 `SGmoondial` | 正式显示名「月晷」。普通倒影与玻璃化是同一注册的运行形态。初始光源关闭，实体读取世界当前 `isalterawake` 后开始按月晷规则显示。[构造](../../../raw/current/scripts/prefabs/moondial.lua#L150-L218)、[本体注册](../../../raw/current/scripts/prefabs/moondial.lua#L223)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L348415-L348417) |
| `moondial_placer` | 同文件返回 `MakePlacer`，使用 `moondial` bank、`moondial_build` build、`idle_new` 动画 | 配方的放置预览。[预览注册](../../../raw/current/scripts/prefabs/moondial.lua#L224)、[摆放 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[配方](../../../raw/current/scripts/recipes.lua#L570) |

## 世界月相与玻璃化

### 正常倒影与照明

- 世界时钟的正常月相循环含 `new`（新月）、`quarter`、`half`、`threequarter`、`full`（满月），盈亏由时钟循环位置决定。时钟推送 `moonphasechanged2`；地表的 `worldstate` 先写 `iswaxingmoon` 再写 `moonphase`，并结合昼夜写 `isfullmoon`、`isnewmoon`。世界按字段值变化通知监听者。月晷监听 `moonphase`，标记为未玻璃化时按盈亏和档位刷新倒影及照明。本次字段更新进入 `next`，转换动画完成后回 `idle`，满月待机有循环声。[循环与盈亏](../../../raw/current/scripts/components/clock.lua#L21-L48)、[周期推进](../../../raw/current/scripts/components/clock.lua#L351-L368)、[广播](../../../raw/current/scripts/components/clock.lua#L400-L409)、[世界状态](../../../raw/current/scripts/components/worldstate.lua#L72-L94)、[字段通知](../../../raw/current/scripts/components/worldstate.lua#L24-L34)、[月晷倒影](../../../raw/current/scripts/prefabs/moondial.lua#L26-L49)、[状态图循环](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L13-L64)
- 新月、`quarter` 关闭灯，`half` 和 `threequarter` 分别启用半径 0.7、1.5，满月半径 5。只要 `is_glassed` 仍为真，包括清醒解除后尚未到第 10 帧的窗口，月相回调就提前返回，跳过该次照明与盈亏符号重算。退晶清标记后，`idle` 按当前月相恢复动画和声音，照明与盈亏符号要等后续月相回调才会重算。检查文本在洞穴优先走 `CAVE`；地表依次可显示 `GLASSED`、满月档对带 `wereness` 标签者的专用台词、非夜间常态，以及夜间新月／满月／盈亏分支。[光参数与抑制](../../../raw/current/scripts/prefabs/moondial.lua#L17-L49)、[休眠清标](../../../raw/current/scripts/prefabs/moondial.lua#L58-L68)、[清醒清标](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L146-L162)、[待机逻辑](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L13-L41)、[检查优先级](../../../raw/current/scripts/prefabs/moondial.lua#L81-L90)
- **强制月相的入口在世界。** 地表可借符合条件的月之魔典发 `ms_setmoonphase` 置满月，白天读书时仅另播提示，不能令当前时间进入夜间。月暴剧情开始会另发全夜段、强制满月与锁相事件；结束时先请求新月及解锁，再停止当前月暴。时钟收到请求先改网络变量，在后续更新分支发月相事件。回调实际执行时的 `is_glassed` 决定是否更新月晷照明和盈亏符号。给温蒂的变形动作改的是阿比盖尔。[读书](../../../raw/current/scripts/prefabs/books.lua#L845-L865)、[时钟监听](../../../raw/current/scripts/components/clock.lua#L232-L251)、[月暴剧情启停](../../../raw/current/scripts/components/moonstormmanager.lua#L190-L213)、[时钟广播](../../../raw/current/scripts/components/clock.lua#L400-L405)、[月晷监听](../../../raw/current/scripts/prefabs/moondial.lua#L198-L216)、[变形回调](../../../raw/current/scripts/prefabs/moondial.lua#L116-L144)

### 月暴状态、退晶与建造

| 条件 | 月晷的实际处理 |
|---|---|
| `isalterawake` 由假变真 | 世界 `ms_stormchanged` 只在类型为 `MOONSTORM` 时更新此字段。月晷置 `is_glassed`，地图初始化／实体休眠直接进 `glassed_idle`，清醒先播 `glassed_pre` 再转玻璃态循环。月暴迁移的 `StopMoonstorm` 可继续发真，因而不会仅因节点清除就触发退晶。[世界字段](../../../raw/current/scripts/components/worldstate.lua#L97-L101)、[月暴发送](../../../raw/current/scripts/components/moonstorms.lua#L125-L133)、[变玻璃](../../../raw/current/scripts/prefabs/moondial.lua#L51-L58)、[SG](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L103-L144) |
| 已玻璃化，收到假，且 `POPULATING` 或未清醒 | 转 `idle`，查半径 4 内 `moonglass_piece` 查询结果的**首个**实体。首个堆未满时原堆加 1，普通和注能碎片都可命中。首个满或无结果时弹出一枚普通 `moonglass`，随后清标记，照明与盈亏符号由后续月相回调更新。[本体分支](../../../raw/current/scripts/prefabs/moondial.lua#L58-L68)、[写入堆叠数](../../../raw/current/scripts/components/stackable.lua#L103-L107)、[标签和堆叠](../../../raw/current/scripts/prefabs/moonglass.lua#L48-L68) |
| 已玻璃化，收到假，且非初始化、实体清醒 | 转 `glassed_pst`，到第 10 帧弹出一枚普通 `moonglass` 后清标记，动画完成回 `idle`。清标记前的月相回调仍走玻璃态提前返回。[状态切换](../../../raw/current/scripts/prefabs/moondial.lua#L68-L72)、[状态结算](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L146-L162) |
| 落成或读档 | 工厂设 `is_glassed` 初值取当前世界值，建成动画结束会按该标记进玻璃态。存档写布尔，读档先清，再对保存为真的档案尝试进入玻璃态。若存档发生在清醒退晶第 10 帧前，世界的月暴状态可能已为假，本体仍保存为真。读回遇到世界为假时，`glassed_pre`／`glassed_idle` 的分支尝试调用 `inst.GoToState("glassed_pst")`。原版 `SetStateGraph` 将状态实例放在 `inst.sg`，月晷工厂未赋直接方法。这条不同步读档边界尚未实测。[工厂和存读](../../../raw/current/scripts/prefabs/moondial.lua#L105-L114)、[初始化](../../../raw/current/scripts/prefabs/moondial.lua#L198-L218)、[清标记帧](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L146-L162)、[清醒入态分支](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L106-L112)、[休眠入态分支](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L132-L138)、[状态实例](../../../raw/current/scripts/entityscript.lua#L1174-L1187)、[建造状态](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L84-L101) |

建造需 `TECH.MAGIC_TWO`，蓝色月眼 1、月岩 2、冰 2，最小间距 2。普通锤毁的工作量为 4，掉落配方返料、生成岩石碎裂效果并移除；结算时若仍为 `is_glassed`，掉落设置额外加入一枚普通月亮碎片。普通返料比例 0.5，逐项向上取整为各 1。普通／注能碎片的来源和堆叠见 [[reference/prefabs/moonglass-materials|月亮碎片材料页]]。[配方](../../../raw/current/scripts/recipes.lua#L570)、[建材名](../../../raw/current/scripts/languages/chinese_s.po#L342275-L342277)、[月岩](../../../raw/current/scripts/languages/chinese_s.po#L348460-L348462)、[冰](../../../raw/current/scripts/languages/chinese_s.po#L346810-L346812)、[锤击挂载](../../../raw/current/scripts/prefabs/moondial.lua#L188-L199)、[移除与掉落设置](../../../raw/current/scripts/prefabs/moondial.lua#L75-L103)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[出掉落](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 阿比盖尔形态转换

1. `ghostgestalter` 为月晷设置右键强制动作标记。场景动作先检查玩家是否激活温蒂的「三级月亮姐妹情」`wendy_lunar_3`；候选不预检此刻夜晚或阿比盖尔是否已召出。`MUTATE` 走玩家的 `dolongaction`，主模拟再调用 `ghostgestalter:DoMutate` 转入月晷回调。[候选](../../../raw/current/scripts/componentactions.lua#L633-L637)、[技能](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L390-L399)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L370095-L370102)、[宿主配置](../../../raw/current/scripts/prefabs/moondial.lua#L204-L206)、[组件](../../../raw/current/scripts/components/ghostgestalter.lua#L9-L11)、[委托](../../../raw/current/scripts/components/ghostgestalter.lua#L43-L47)、[动作](../../../raw/current/scripts/actions.lua#L6255-L6270)、[SG](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1741)、[客户端映射](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L975)
2. 成功要求地表、夜间、具 `ghostlybond` 且阿比盖尔已召出。当前为幽灵时，**满月或非新月的盈月**可变虚影；当前有 `gestalt` 时，**新月或非满月的亏月**可还原。玻璃化标记不参与本回调门禁；先通过角色与时间，再按当前形态选分支。[实际判定](../../../raw/current/scripts/prefabs/moondial.lua#L116-L144)
3. `ChangeToGestalt` 发 `gestalt_mutate` 给阿比盖尔的状态图。阿比盖尔进入变形准备，在该状态退出时调用 `SetToGestalt` 或 `SetToNormal`，切换 `gestalt` 标签与相关能力。[阿比盖尔请求](../../../raw/current/scripts/prefabs/abigail.lua#L727-L737)、[事件](../../../raw/current/scripts/stategraphs/SGabigail.lua#L252-L254)、[变形提交](../../../raw/current/scripts/stategraphs/SGabigail.lua#L844-L873)、[实体配置](../../../raw/current/scripts/prefabs/abigail.lua#L662-L707)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `workable`、`inspectable`、`lootdropper` | 工作动作锤击，检查读取月晷状态；掉落执行时可按玻璃态加入碎片 | 主模拟，返料与退晶分别在拆除和月暴解除时触发 | [[reference/components/workable#关键接口]]、[[reference/components/inspectable#关键接口]]、[[reference/components/lootdropper#关键接口]]、[挂载](../../../raw/current/scripts/prefabs/moondial.lua#L188-L199) |
| 组件 `hauntable`、`ghostgestalter` | 前者由 `MakeHauntableWork` 挂载，只注册返回 false 的 `_hauntempty`，不推进工作；后者将玩家动作交给月晷门禁 | 主模拟。动作入口依赖 `activatable_forceright` 标签，实际变形见生效链 | [[reference/components/hauntable#关键接口]]、[[reference/components/ghostgestalter#典型接入]]、[工厂](../../../raw/current/scripts/prefabs/moondial.lua#L188-L209)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 世界组件／状态 `clock`、`worldstate`、`moonstorms` | 月相广播填 `moonphase` 与盈亏，月暴广播填 `isalterawake`；月晷订阅两个字段 | 主模拟的月晷回调更新展示状态。洞穴另有 `cavemoonphase` 字段，月晷的检查和温蒂动作分别走洞穴优先分支 | [[reference/components/clock#关键接口]]、[[reference/components/worldstate]]、[[reference/components/moonstorms]]、[字段写入](../../../raw/current/scripts/components/worldstate.lua#L84-L101)、[回调安装](../../../raw/current/scripts/prefabs/moondial.lua#L198-L209) |
| SG `SGmoondial`，以及玩家、阿比盖尔 SG | 月晷切正常、转相、受击、放置和玻璃诸态；变形动作由玩家、阿比盖尔各自图执行 | 本体没有 Brain 接线。世界/施工/挨锤触发本体状态变更 | [状态入口](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L7-L26)、[默认状态](../../../raw/current/scripts/stategraphs/SGmoondial.lua#L159-L166)、[本体加载](../../../raw/current/scripts/prefabs/moondial.lua#L195-L209) |
| 关联 Prefab `globalmapicon`、`rock_break_fx`、`moonglass`、`moondial_blueprint` | 0 秒任务生成地图代理追踪月晷；锤毁播放岩石碎裂效果；碎片按上节路径产生；配方专用蓝图另由蓝图工厂注册 | 主体存续地图图标跟随，掉落产生可拾取的碎片 | [图标](../../../raw/current/scripts/prefabs/moondial.lua#L92-L97)、[[reference/prefabs/rock_break_fx|岩石碎裂特效]]、[[reference/prefabs/moonglass-materials]]、[[reference/prefabs/blueprints]]、[蓝图注册与门禁](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244) |
| 资源与皮肤 `moondial_an`「新月晷」 | 跨厂皮肤的初始化只覆写月晷 `basin` 符号，清除移除覆写。普通盈亏倒影使用各自的资源 build | 主体的世界监听和变形回调共用，皮肤所述差异有初始化／清除链 | [月晷资源](../../../raw/current/scripts/prefabs/moondial.lua#L3-L8)、[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8765-L8774)、[皮肤接线](../../../raw/current/scripts/prefabskin.lua#L436-L441)、[皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404765-L404767) |

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核月晷与同厂预览、皮肤注册、世界列举与广播、玻璃化期间的月相回调、两条退晶分支、拆除及存读状态差异与温蒂到阿比盖尔的动作链。
- 未覆盖：未检查实际光照与动画表现、读档时世界和本体标记不同步、休眠和急速月暴反转的实机时序，未展开月暴全流程与阿比盖尔形态后的完整战斗。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
