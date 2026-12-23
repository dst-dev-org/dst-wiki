---
title: "裁判席（yotb_stage）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "牛年时装赛的舞台与裁判台：yotb_stager／timer/SGyotb_stage 的宿主，开赛检查要求 12 距离内拴牛桩＞3；部署包是手写 item（非 MakeDeployableKitItem），不堆叠、可燃但不可作燃料，锤击与拆解杖都不返还；本体结构无 burnable。比赛链、报名门禁与玩偶鉴定归 yotb_stager／appraisable 等组件页。"
aliases: ["yotb_stage", "yotb_stage_item", "yotb_stage_voice", "yotb_stage_item_placer", "裁判席", "Judge's Booth", "牛年舞台", "时装比赛舞台", "舞台裁判席"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotb_stage.lua", "stategraphs/SGyotb_stage.lua", "components/yotb_stager.lua", "prefabs/yotb_placer_common.lua", "components/deployable.lua", "prefabutil.lua", "standardcomponents.lua", "recipes.lua", "componentactions.lua", "actions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 裁判席（yotb_stage）

## 快速判断

- 职责与适用：牛年（Year of the Beefalo）时装赛的舞台／裁判台，一个文件返回 4 个注册（舞台、代言人、套装、放置预览）。结构是 `yotb_stager` 比赛组件与 `timer` 的宿主，带 `appraiser` 标签接受玩偶 APPRAISE 鉴定；整套比赛演出（开赛检查、NPC 补位、宣布目标、投票、颁奖）由组件页承载，本页写设施装配与部署差异。官方简中名是"裁判席"，社区常说的"牛年舞台"也指它；注意官方名"皮弗娄牛舞台"反而是拴牛桩（见 [[reference/prefabs/yotb-post]]）。[返回块](../../../raw/current/scripts/prefabs/yotb_stage.lua#L230-L233)
- 优先使用：查比赛流程／开赛门禁／奖品直接看 [[reference/components/yotb_stager]] 与 [[reference/components/yotb_stagemanager]]；查玩偶鉴定看 [[reference/components/appraisable]]；查部署包差异看[注册与构造](#注册与构造)；查舞台状态机看[关联机制导航](#关联机制导航)。
- 重要副作用：建成 0 拍后向世界推 `yotb_onstagebuilt`（stagemanager 据此登记舞台），删除时推 `yotb_onstagedestroyed` 并停背景音乐；开赛期间 `workable:SetWorkable(false)`、结束时 SG 会随 `contestenabled`／`contestdisabled` 事件切换待赛／收工姿态。[建毁事件](../../../raw/current/scripts/prefabs/yotb_stage.lua#L61-L64)、[0 拍注册](../../../raw/current/scripts/prefabs/yotb_stage.lua#L125-L127)
- 修改边界：**套装不是工厂货**——`yotb_stage_item` 是手写 itemfn，不走 `MakeDeployableKitItem`，因此没有包侧燃烧燃料值、没有默认部署回调，部署是自定义 `ondeploy`；本体结构没有 burnable，点不着；本页不含台词表与奖品数值（归 [[reference/components/yotb_stager]]）。[套装](../../../raw/current/scripts/prefabs/yotb_stage.lua#L190-L228)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotb_stage`（结构，building） | `fn`：障碍物理半径 0.5、`structure`＋`yotb_stage`＋`appraiser` 标签、bank `stagebooth`／build `yotb_stagebooth`、pristine 阶段就装 talker（偏移 -700、`TALKINGFONT_TRADEIN`）与 `AddDeployHelper({"yotb_post"})` → 主模拟：inspectable／lootdropper／workable(HAMMER 4)／`yotb_stager`／timer／hauntable／雪覆盖 → `SetStateGraph("SGyotb_stage")` → 监听 onbuilt／onremove → 0 拍推 `yotb_onstagebuilt` | [fn](../../../raw/current/scripts/prefabs/yotb_stage.lua#L66-L130)、[pristine 装配](../../../raw/current/scripts/prefabs/yotb_stage.lua#L91-L95) |
| `yotb_stage_voice`（代言人 FX） | 无 assets、bank/build 为空串、`NOCLICK`＋`fx`；带 talker（偏移 -500、同字体）作台词替身：`ontalk`／`donetalking` 转发给 `inst.proxy`；`persists=false`。`proxy` 由 stager `StartContest` 指向舞台 | [voicefn](../../../raw/current/scripts/prefabs/yotb_stage.lua#L132-L168)、[proxy 指派](../../../raw/current/scripts/components/yotb_stager.lua#L506-L508) |
| `yotb_stage_item`（套装，item） | **手写 itemfn，非 `MakeDeployableKitItem`**：MakeInventoryPhysics、bank/build `yotb_stagebooth_item`、`deploykititem` 标签、`MakeInventoryFloatable("med", 0.05, 0.9)`、inventoryitem、deployable(`ondeploy` 自定义)＋hauntable＋`MakeMediumBurnable(inst)`＋`MakeSmallPropagator`；**没有 stackable → 不堆叠；没有 fuel 组件 → 不能当燃料投** | [itemfn](../../../raw/current/scripts/prefabs/yotb_stage.lua#L190-L228)；对比 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]] 的工厂默认行为 |
| `yotb_stage_item_placer` | `MakePlacer("stagebooth", "yotb_stagebooth", "idle_closed", …, placer_postinit_fn)`：`AddPlacerRing` 叠 `firefighter_placement` 环（scale 2）并设 `deployhelper_key = "yotb_stage"`（拴牛桩预览用 `yotb_post`，裁判席成品只过滤该键） | [placer](../../../raw/current/scripts/prefabs/yotb_stage.lua#L233)、[环数据](../../../raw/current/scripts/prefabs/yotb_stage.lua#L32-L38) |

名称经简中 `.po` 精确键核验：`YOTB_STAGE`＝裁判席、`YOTB_STAGE_ITEM`＝裁判席（物品与结构同名）。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355705-L355712)

**部署与放置表现**：套装的 `deployable` 未设模式，走组件默认 `DEPLOYMODE.DEFAULT`＝仅 `CanDeployAtPoint`，**没有**"附近必须有拴牛桩"之类的自定义门禁（与拴牛桩套装相反）；`ondeploy` 手动 `SpawnPrefab("yotb_stage")`＋`Physics:Teleport` 落点、播 place 动画音效后删包，并调 `PreventCharacterCollisionsWithPlacedObjects` 防卡人（[ondeploy](../../../raw/current/scripts/prefabs/yotb_stage.lua#L176-L188)、[默认模式](../../../raw/current/scripts/components/deployable.lua#L116-L117)）。放置预览的 `deployhelper_key = "yotb_stage"` 与拴牛桩 placer 的 `yotb_post` 键互不配对——拿着裁判席套装不会让已有裁判席高亮（键过滤器在裁判席结构上，过滤键是 `yotb_post`；全库没有任何结构登记 `yotb_stage` 键）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`yotb_stager` | 比赛执行组件：开赛（YOTB_STARTCONTEST）、检查、NPC 补位、评分颁奖全在这里 | 仅主模拟；无 OnSave，比赛进行态不落档 | [[reference/components/yotb_stager]]；[装配](../../../raw/current/scripts/prefabs/yotb_stage.lua#L111) |
| 组件：`timer` | stager 构造器监听 `prizedeadline`／`warndeadline` 两个 `timerdone`，但全库没有 `StartTimer` 启动点（死分支，见组件页陷阱）；组件上仅有的调用是中止这两个计时器 | 主模拟 | [[reference/components/timer]]；[装配](../../../raw/current/scripts/prefabs/yotb_stage.lua#L113)、[仅有的调用](../../../raw/current/scripts/components/yotb_stager.lua#L180-L181) |
| 组件：`workable` | HAMMER 4 下；`onhit` 按 SG 的 `ready` 标签分流 `hit_ready`／`hit_closed` | 主模拟；比赛期间 `SetWorkable(false)` | [onhit](../../../raw/current/scripts/prefabs/yotb_stage.lua#L49-L55) |
| SG：`SGyotb_stage` | 状态机承载待赛／开演／收工：`contestenabled` 事件切 `idle_closed_ready`（带 `ready` 标签，4–6 秒超时进闪光循环）、`trader_arrives`/`trader_leaves`、`ontalk`、`onflourishstart/end`、`yotb_throwprizes`；`place` 态结束后按 `IsContestEnabled()` 分流 | **仅主模拟构造**：`SetPristine` 后非主模拟提前返回、`SetStateGraph` 在其后（[fn 分界](../../../raw/current/scripts/prefabs/yotb_stage.lua#L97-L100)、[装配](../../../raw/current/scripts/prefabs/yotb_stage.lua#L123)）；talker 等 pristine 前装配的组件两端都有，但客户端没有状态图；`ready` 标签由 SG 在主模拟设置并被 workable 读取 | [事件表](../../../raw/current/scripts/stategraphs/SGyotb_stage.lua#L1-L23)、[place 态](../../../raw/current/scripts/stategraphs/SGyotb_stage.lua#L347-L365)、[ready 态](../../../raw/current/scripts/stategraphs/SGyotb_stage.lua#L69-L81) |
| API／事件：`yotb_onstagebuilt`／`yotb_onstagedestroyed` | 舞台登记协议：建成 0 拍推 built，删除推 destroyed；世界组件 `yotb_stagemanager` 监听前者维护舞台列表与单槽状态 | 仅主模拟语义；世界级事件 | [建](../../../raw/current/scripts/prefabs/yotb_stage.lua#L125-L127)、[毁](../../../raw/current/scripts/prefabs/yotb_stage.lua#L61-L64)；登记方见 [[reference/components/yotb_stagemanager]] |
| API／动作：`YOTB_STARTCONTEST` | 开赛入口；候选门禁＝`yotb_conteststartable` 标签（由 stager `EnableContest` 打上）＋**`IsSpecialEventActive(SPECIAL_EVENTS.YOTB)`**；动作实现过世界组件与商人门卫后调 `StartContest` 并**返回 true**——场地条件失败不改变动作结果，由 `StartContest` 排队说失败台词（见[常见陷阱与限制](#常见陷阱与限制)） | 主模拟结算；客户端按标签出候选 | [候选门禁](../../../raw/current/scripts/componentactions.lua#L1024-L1027)、[动作实现](../../../raw/current/scripts/actions.lua#L5607-L5626) |
| API／动作：`APPRAISE` | `appraiser` 标签让舞台成为鉴定目标：拿着牛玩偶对舞台 USEITEM 触发，委托 stager 的玩偶鉴定演出 | 主模拟结算；物品侧见玩偶页 | [候选](../../../raw/current/scripts/componentactions.lua#L1049-L1052)；鉴定语义见 [[reference/components/appraisable]]、[[reference/prefabs/yotb-dolls]] |
| 关联 Prefab：`yotb_stage_voice` | 台词替身：stager 生成并设 `proxy`，舞台 talker 说话时 SG `talk` 态播声；`donetalking` 回流舞台 | 比赛期间存在、不存档 | [voicefn](../../../raw/current/scripts/prefabs/yotb_stage.lua#L157-L166) |
| 关联 Prefab：`confetti_fx`／`yotb_pattern_fragment_1..3` | stager 颁奖时在评选桩处生成 `confetti_fx`。投掷碎片的分支随机取一件款式碎片 | 主模拟 | [撒花](../../../raw/current/scripts/components/yotb_stager.lua#L950-L956)、[抛碎片](../../../raw/current/scripts/components/yotb_stager.lua#L1029-L1030)；流程见 [[reference/components/yotb_stager]] |
| 资源：`anim/tent.zip`＋`anim/yotb_stagebooth.zip` | 结构共用两个动画包；套装另有 `yotb_stagebooth_item.zip` | 原版自带 | [assets](../../../raw/current/scripts/prefabs/yotb_stage.lua#L3-L9)、[item assets](../../../raw/current/scripts/prefabs/yotb_stage.lua#L22-L25) |

## 常见陷阱与限制

- **边界：锤击／拆解杖都不返材料**——结构无 `DeconstructRecipe`（`recipes.lua` 中牛年设施仅 `yotb_post` 有返还配方，[对照](../../../raw/current/scripts/recipes.lua#L1634)），4 锤拆除只播 `collapse_big`（metal）自删；拆解魔杖因目标不在 `AllRecipes` 无法施放（门槛见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]）。容器／奖品不在舞台上，没有散落物。
- **边界：结构点不着，套装点得着**——结构无 `Make*Burnable`；套装 `MakeMediumBurnable(inst)` 未传 `structure`，烧尽走 `DefaultBurntFn`：地面掉 1 个 ash、海面不掉，随后实体消失，不留焦壳、不返套装（[选择器](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L18-L44)）。套装烧 20 秒（Medium 默认），且因无 `fuel` 组件不能投入火源供能。
- **边界：开赛要活动期＋商人不在场＋周围干净，动作成功≠判定开赛**——行动候选要求 `IsSpecialEventActive(YOTB)`；动作实现还查 stagemanager：无组件报 `DOESNTWORK`、比赛已进行报 `ALREADYACTIVE`、漫游商人在场报 `RIGHTTHERE`／`NORESPONSE`；过了这层动作即调 `StartContest` 并**返回 true**。`StartContest` 先 `SetWorkable(false)`，再跑 `TestStartContest`（猎犬警报、敌对实体、距夜晚时间、**12 距离内拴牛桩＞3**、至少一头拴牛）；场地条件失败时不打断动作结果，而是排队 `Start_fail` 按失败原因说原版台词（`YOTB_START_FAIL_DANGER`／`_LATE`／`_NOT_ENOUGH_POSTS`／`_NO_CONTESTANTS`），4 秒后推 `trader_leaves` 并恢复 `workable`（[动作实现](../../../raw/current/scripts/actions.lua#L5607-L5626)、[StartContest](../../../raw/current/scripts/components/yotb_stager.lua#L495-L524)、[Start_fail](../../../raw/current/scripts/components/yotb_stager.lua#L476-L493)）。舞台本身建成不会自动开赛：`EnableContest` 由 stagemanager 按日与终局回调驱动（[候选](../../../raw/current/scripts/componentactions.lua#L1024-L1027)、[检查](../../../raw/current/scripts/components/yotb_stager.lua#L433-L474)）。注意装配分界：`yotb_stager` 组件与 `SGyotb_stage` 状态图都只在主模拟构造（`SetPristine` 后非主模拟提前返回、`SetStateGraph` 在其后），talker 等 pristine 前装配的组件两端都有（[fn 分界](../../../raw/current/scripts/prefabs/yotb_stage.lua#L97-L100)、[SG 装配](../../../raw/current/scripts/prefabs/yotb_stage.lua#L123)）。
- **边界：套装部署无桩检查**——裁判席套装只走 `CanDeployAtPoint`，可以在没有拴牛桩的地方独立部署；比赛需要桩时才被 `notenoughposts` 卡住。两件套装的部署门禁不对称，不要互相照抄。
- **边界：世界重建依赖 stagemanager**——舞台 GUID 列表由 `yotb_stagemanager` OnSave/LoadPostPass 重建；没有该世界组件（如自定义世界没装）时舞台仍存在，但 `yotb_onstagebuilt`／`YOTB_STARTCONTEST` 都会落空（动作返回 `DOESNTWORK`）。登记与存档语义见 [[reference/components/yotb_stagemanager]]。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。通读 `yotb_stage.lua`（233 行）与 `SGyotb_stage.lua`（367 行）全文；部署链核对手写 itemfn 与 `deployable` 默认模式；烧毁链核对 `MakeMediumBurnable` 未传 `structure` 的两分支；开赛链读 `componentactions` 候选、`actions` 实现、`yotb_stager` 的 `TestStartContest`／`StartContest`／voice proxy；返还配方以 `recipes.lua` 全文检索确认牛年设施仅 `yotb_post` 有 `DeconstructRecipe`；`.po` 两条精确键。外部复检增核：主模拟装配分界（`SetPristine` 后提前返回与 `SetStateGraph` 的先后）、`Start_fail` 的原版台词键与 4 秒 `trader_leaves`／恢复 workable 退出流程。未覆盖：比赛演出完整流程与台词（归 [[reference/components/yotb_stager]]）、stagemanager 单槽与存档细节（归其组件页）、漫游商人交互。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
