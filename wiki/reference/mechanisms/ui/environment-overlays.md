---
title: 环境、伤害与状态遮罩的挂载和清理
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 定位玩家 HUD 的树冠、风暴、瘴气、冷热、火焰、月灼、坐骑受伤、寄生与传送画面，区分遮挡消退、停更、换父和销毁。
aliases: [全屏遮罩残留, 风暴尘层, 月亮风暴闪电, 树冠遮挡, 坐骑受伤红闪, 寄生遮罩, 传送触手, CreateOverlays, MoonstormDustOver, LunarBurnOver, ShroudenOver]
tags: [mechanism, ui, lifecycle, event, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - screens/playerhud.lua
  - widgets/widget.lua
  - widgets/screen.lua
  - widgets/leafcanopy.lua
  - widgets/sandover.lua
  - widgets/sanddustover.lua
  - widgets/moonstormover.lua
  - widgets/moonstormdustover.lua
  - widgets/moonstormover_lightning.lua
  - widgets/miasmaover.lua
  - widgets/miasmacloudsover.lua
  - widgets/iceover.lua
  - widgets/heatover.lua
  - widgets/fireover.lua
  - widgets/lunarburnover.lua
  - widgets/beefbloodover.lua
  - widgets/parasitethrallover.lua
  - widgets/shroudenover.lua
  - prefabs/player_common.lua
  - prefabs/player_classified.lua
  - prefabs/watertree_pillar.lua
  - prefabs/wx78_classified.lua
  - prefabs/wagboss_util.lua
  - prefabs/hud.lua
  - prefabs/fx.lua
  - components/stormwatcher.lua
  - components/miasmawatcher.lua
  - components/temperature.lua
  - components/health.lua
  - components/health_replica.lua
  - components/rider_replica.lua
  - stategraphs/SGwilson.lua
  - fx.lua
  - frontend.lua
  - entityscript.lua
reliability: verified
validation: source-reviewed
status: active
---

# 环境、伤害与状态遮罩的挂载和清理

## 快速判断

- 查本地玩家画面，先从 `PlayerHud:SetMainCharacter` 进入 `CreateOverlays`。`overlayroot` 放树冠、风暴遮挡和大部分伤害效果。风暴的尘、云、闪电起初在 `over_root` 下的另一棵子树，传送触手还会移到前端全局层。[绑定玩家](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [挂载顺序](../../../../raw/current/scripts/screens/playerhud.lua#L159-L210) · [传送换父](../../../../raw/current/scripts/widgets/shroudenover.lua#L33-L39)
- 排查某层没显示，分别确认监听者、事件来源和首值。`player_classified` 会把多种 dirty 通知转成父玩家事件，树冠则由 HUD 更新时直接读玩家字段。这里处理画面与音效，伤害判定要另查主模拟。[通知](../../../../raw/current/scripts/prefabs/player_classified.lua#L299-L329) · [树冠更新入口](../../../../raw/current/scripts/screens/playerhud.lua#L1030-L1032) · [读值](../../../../raw/current/scripts/widgets/leafcanopy.lua#L203-L214)
- 排查离场残留，分开看透明度、`shown`、是否仍登记更新、当前父节点和音效。`Widget:Hide` 改可见状态，`Kill` 才停前端更新、递归销毁子控件并移除自身实体。[控件操作](../../../../raw/current/scripts/widgets/widget.lua#L311-L333) · [前端更新表](../../../../raw/current/scripts/frontend.lua#L889-L897)

## 关键流程

### HUD 的创建、换人和销毁

1. 普通本地玩家没有 HUD 且不是无缝切换目标时，`ActivateHUD` 创建并压入 `screens/playerhud`，没有现有焦点才设 HUD 焦点，随后传入玩家。`SetMainCharacter` 先写玩家与 HUD 的相互引用，再建遮罩，最后才向 `root` 加 `Controls`。[模块](../../../../raw/current/scripts/prefabs/player_common.lua#L2) · [普通入口](../../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1043) · [创建](../../../../raw/current/scripts/prefabs/player_common.lua#L740-L750) · [绑定](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936)
2. `PlayerHud` 是 `Screen` 子类。它先后创建 `overlayroot`、`under_root`、`root`、`over_root`、`popupstats_root`。`CreateOverlays` 先清 `overlayroot`、`under_root` 和 `over_root` 的子控件。跨根的创建顺序不能单独确定最终遮盖关系。[建根](../../../../raw/current/scripts/screens/playerhud.lua#L68-L76) · [清旧子树](../../../../raw/current/scripts/screens/playerhud.lua#L112-L115)
3. 无缝切换时先注销旧玩家 HUD，再切换 `ThePlayer` 并创建新 HUD。移除指定屏幕时，前端在栈中找到它才调用 `OnDestroy`。`PlayerHud` 转入 `Screen.OnDestroy`，沿当时的子树执行 `Kill`。控件实体移除时先发自身 `onremove`，再清监听和待执行任务。这个范围取决于谁登记了事件，以及子控件是否还在树中。[注销与切换](../../../../raw/current/scripts/prefabs/player_common.lua#L781-L814) · [弹屏](../../../../raw/current/scripts/prefabs/player_common.lua#L753-L759) · [前端](../../../../raw/current/scripts/frontend.lua#L1105-L1118) · [HUD 销毁](../../../../raw/current/scripts/screens/playerhud.lua#L248-L257) · [屏幕销毁](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) · [子树](../../../../raw/current/scripts/widgets/widget.lua#L291-L308) · [实体清理](../../../../raw/current/scripts/entityscript.lua#L1747-L1754)

本页控件从 `widgets/` 导入。树冠用多行不可点击的 `UIAnim` 子控件，风暴控制器是 `Widget`，尘与云的动画封装返回 `UIAnim` 子类。输入沿基类焦点转发，画面由状态驱动。相关动画包可从 [HUD 资源表](../../../../raw/current/scripts/prefabs/hud.lua#L19-L24) 查声明。[HUD 导入](../../../../raw/current/scripts/screens/playerhud.lua#L8-L23) · [树冠构造](../../../../raw/current/scripts/widgets/leafcanopy.lua#L111-L121) · [叶片子控件](../../../../raw/current/scripts/widgets/leafcanopy.lua#L58-L72) · [沙暴控制器](../../../../raw/current/scripts/widgets/sandover.lua#L137-L142) · [焦点转发](../../../../raw/current/scripts/widgets/widget.lua#L124-L137)

### 风暴、瘴气和树冠

`stormwatcher` 将风暴强度按七等分取整写入 classified，类型另写。`stormleveldirty` 挂在强度字段上，回调才一起读出类型与强度除以 7，向父玩家发 `stormlevel`。仅改类型字段不能据此推断会立即收到新事件。`miasmawatcher` 在首个来源加入、来源清空时更新布尔值，由另一条监听发 `miasmalevel`，等级为 1 或 0。[玩家组件](../../../../raw/current/scripts/prefabs/player_common.lua#L2740-L2743) · [风暴取值](../../../../raw/current/scripts/components/stormwatcher.lua#L108-L126) · [字段写入](../../../../raw/current/scripts/components/stormwatcher.lua#L1-L10) · [写入接线](../../../../raw/current/scripts/components/stormwatcher.lua#L38-L39) · [瘴气来源](../../../../raw/current/scripts/components/miasmawatcher.lua#L19-L38) · [网络字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1462-L1466) · [父玩家通知](../../../../raw/current/scripts/prefabs/player_classified.lua#L724-L733)

两端都登记上述监听，初始处理也会调用它们。玩家的 `GetStormLevel(type)` 在类型不符或缺 classified 时返回 0。`IsInMiasma` 直接看 classified 布尔量。排查模拟事件时同时核实这两个查询，否则动画控制器会把目标强度改回零。[两端注册](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1296) · [公共监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1236-L1242) · [初始处理](../../../../raw/current/scripts/prefabs/player_classified.lua#L1324-L1325) · [玩家查询](../../../../raw/current/scripts/prefabs/player_common.lua#L264-L273)

| 层 | 创建和启动 | 切换与停止 |
|---|---|---|
| 沙尘 | `over_root → storm_root → storm_overlays` 先接 [SandDustOver](../../../../raw/current/scripts/widgets/sanddustover.lua#L3-L16)，其 `dust_loop` 交给 `overlayroot` 下的 `SandOver`。后者先隐藏尘层，监听玩家 `stormlevel`、`gogglevision`，构造时还查当前风暴与护目镜。[建组](../../../../raw/current/scripts/screens/playerhud.lua#L162-L164) · [传参](../../../../raw/current/scripts/screens/playerhud.lua#L186-L188) · [初始化](../../../../raw/current/scripts/widgets/sandover.lua#L159-L193) | 非沙暴按 0 处理，`FadeTo` 复查沙暴等级。`fade > 0` 时可显示沙尘并开循环音，退至零且尘层仍显示时隐藏并停音。当前和目标都为零时停更。[复查](../../../../raw/current/scripts/widgets/sandover.lua#L213-L228) · [显隐及音效](../../../../raw/current/scripts/widgets/sandover.lua#L232-L260) · [停更](../../../../raw/current/scripts/widgets/sandover.lua#L309-L311) |
| 月亮风暴尘层 | HUD 直接新建全屏 `Image`，用 `moonstorm.tex` 并启用第二组效果参数，传给 `MoonstormOver`。它补读本类型强度，其他类型事件按 0 处理，依护目镜切换 `moonstorm_goggles.ksh` 和 `moonstorm.ksh`。[实际实例](../../../../raw/current/scripts/screens/playerhud.lua#L166-L176) · [接收图片](../../../../raw/current/scripts/widgets/moonstormover.lua#L176-L181) · [监听与首值](../../../../raw/current/scripts/widgets/moonstormover.lua#L215-L247) | `FadeTo` 复查月亮风暴强度。显示尘层时写着色器参数并压入 `moonstorm` 混音，退至零且尘层仍显示时隐藏、弹混音并停循环音。当前和目标都归零才在更新末尾停更。[复查](../../../../raw/current/scripts/widgets/moonstormover.lua#L274-L289) · [着色与音效](../../../../raw/current/scripts/widgets/moonstormover.lua#L293-L340) · [停更](../../../../raw/current/scripts/widgets/moonstormover.lua#L427-L429) |
| 月亮风暴闪电 | 独立 `MoonstormOver_Lightning` 跟在尘图后。监听玩家 `stormlevel`，仅月亮风暴正等级从非活动转为活动时重置随机倒计时并开始更新。此构造函数没有尘图控制器那样的主动读值。[子动画及接线](../../../../raw/current/scripts/widgets/moonstormover_lightning.lua#L9-L52) | 服务器暂停时不倒计时。到时随机播放闪电并发声。子动画 `animover` 重排下一次，其他风暴类型或等级不大于零令活动层停更。这两处没有显式隐藏已播放的子动画。[倒计时](../../../../raw/current/scripts/widgets/moonstormover_lightning.lua#L56-L77) · [结束回调](../../../../raw/current/scripts/widgets/moonstormover_lightning.lua#L4-L5) |
| 瘴气云 | 闪电之后加 [MiasmaCloudsOver](../../../../raw/current/scripts/widgets/miasmacloudsover.lua#L3-L16)，交给 `MiasmaOver`。后者先隐藏云层，按 `IsInMiasma` 补读并监听 `miasmalevel` 与护目镜。[挂载](../../../../raw/current/scripts/screens/playerhud.lua#L176-L178) · [初始化](../../../../raw/current/scripts/widgets/miasmaover.lua#L157-L189) | 离开瘴气把淡化目标压为 0。云和遮挡分别显隐，当前与目标均为零时停更。[检查与遮挡](../../../../raw/current/scripts/widgets/miasmaover.lua#L209-L238) · [云层](../../../../raw/current/scripts/widgets/miasmaover.lua#L240-L252) · [停更](../../../../raw/current/scripts/widgets/miasmaover.lua#L303-L305) |

树冠在风暴组之前挂入 `overlayroot`。以 `watertree_pillar` 为例，靠近或离开时累加、扣减玩家的 `canopytrees`，把总数是否大于 0 发为 `onchangecanopyzone`，玩家写 `_underleafcanopy`。[接入距离回调](../../../../raw/current/scripts/prefabs/watertree_pillar.lua#L471-L472) · [计数](../../../../raw/current/scripts/prefabs/watertree_pillar.lua#L58-L71) · [玩家监听](../../../../raw/current/scripts/prefabs/player_common.lua#L2959) · [写值](../../../../raw/current/scripts/prefabs/player_common.lua#L2318-L2319) · [网络字段](../../../../raw/current/scripts/prefabs/player_common.lua#L2566)

前端调用栈顶屏幕 `OnUpdate`，轮到 HUD 时由其直接调用 `Leafcanopy:OnUpdate`。服务器暂停时提前返回。每次执行按当前布尔值把强度增减 `1/(30×2)` 并限制在 0 到 1，归零隐藏叶片。它按调用次数推进，不能由局部变量 `SEC = 2` 推定固定两秒结束。[栈顶更新](../../../../raw/current/scripts/frontend.lua#L765-L767) · [HUD 转调](../../../../raw/current/scripts/screens/playerhud.lua#L1030-L1032) · [树冠强度和镜距](../../../../raw/current/scripts/widgets/leafcanopy.lua#L185-L214)

### 冷热、火焰、月灼和坐骑受伤

`overlayroot` 在视镜和 `BloodOver` 后依次加入 `BeefBloodOver`、`IceOver`、`FireOver`、`LunarBurnOver`、`HeatOver`。这些控件以自己的 `inst` 监听玩家。非主模拟的 classified 注册火焰、月灼、受击和温度监听，初始化还会调用火焰、月灼、温度处理函数。回调是否发出事件仍看各自条件。[顺序](../../../../raw/current/scripts/screens/playerhud.lua#L195-L202) · [分端监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1199-L1204) · [温度监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1214) · [初始处理](../../../../raw/current/scripts/prefabs/player_classified.lua#L1305-L1309)

**冷热边缘。** 主模拟温度组件发 `temperaturedelta`，远端由 classified 在有父玩家且温度变化时转发。冰霜和过热控件忽略事件载荷，依次尝试温度组件的当前值、classified 的 `currenttemperature`、`TUNING.STARTING_TEMP`。效果屏蔽变化还可通过 `updateiceover`、`updateheatover` 触发重算。屏蔽检查优先看本地修改器，再看 WX 的 classified。[温度组件](../../../../raw/current/scripts/components/temperature.lua#L170-L178) · [远端变化](../../../../raw/current/scripts/prefabs/player_classified.lua#L528-L555) · [屏蔽设置与查询](../../../../raw/current/scripts/prefabs/player_common.lua#L1692-L1739) · [WX 转发](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L396-L405) · [远端接线](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L424-L425)

| 画面 | 进入更强一档 | 退档与隐藏 |
|---|---|---|
| 冰霜 | 未屏蔽时，温度严格小于下一档的 5、0、−5、−10。可一次跨多档。[监听与取值](../../../../raw/current/scripts/widgets/iceover.lua#L22-L36) · [档位](../../../../raw/current/scripts/widgets/iceover.lua#L46-L68) | 严格高于当前档线或屏蔽时退档。零档目标 `alpha_min_target` 为 1，插值后 `alpha_min ≥ 0.99` 隐藏并停更。[更新](../../../../raw/current/scripts/widgets/iceover.lua#L71-L93) |
| 过热 | 未屏蔽时，温度严格大于下一档的 65、70、75、80，升级时检查该档声音是否已播放。[监听与取值](../../../../raw/current/scripts/widgets/heatover.lua#L30-L45) · [档位](../../../../raw/current/scripts/widgets/heatover.lua#L62-L87) | 严格低于当前档线或屏蔽时退档。零档同样回到 1，达到隐藏阈值才停更。还会更新热扭曲参数。[目标](../../../../raw/current/scripts/widgets/heatover.lua#L90-L103) · [更新](../../../../raw/current/scripts/widgets/heatover.lua#L116-L134) |

等于某条档线时，未屏蔽的控件不会跨过这条线。实际档位还取决于上一次的 `laststep`。例如同为 5 度，刚从 6 度降到 5 度和从 4 度回升到 5 度可以保留不同冰霜档位。

**火焰。** 主模拟生命组件发 `startfiredamage`、`changefiredamage` 与 `stopfiredamage`，远端从两个 dirty 回调得到同名事件。`FireOver` 按 `low` 控制透明度倍率，低档初值为 0.25。切档要求 `burning` 正在播放。停止或自身移除时走 `TurnOff`，目标非零则先停循环音，正常更新中透明度退至零才隐藏停更。[生命组件](../../../../raw/current/scripts/components/health.lua#L200-L217) · [超时](../../../../raw/current/scripts/components/health.lua#L245-L251) · [远端](../../../../raw/current/scripts/prefabs/player_classified.lua#L299-L312) · [低档常量](../../../../raw/current/scripts/widgets/fireover.lua#L5-L7) · [监听与切档](../../../../raw/current/scripts/widgets/fireover.lua#L32-L76) · [淡出](../../../../raw/current/scripts/widgets/fireover.lua#L79-L96)

**月灼。** 生命组件按来源登记和撤销标志，远端看 `lunarburnflags`。`LunarBurnOver` 除了监听 `startlunarburn`、`stoplunarburn`，构造时还主动读生命副本。`GENERIC` 或 `SUPERNOVA` 命中伤害掩码，单有 `NEAR_SUPERNOVA` 仍会显示 `supernova_miss` 并调音，因此从边缘动画不能断言已扣生命。[来源变化](../../../../raw/current/scripts/components/health.lua#L268-L312) · [远端](../../../../raw/current/scripts/prefabs/player_classified.lua#L315-L323) · [副本取值](../../../../raw/current/scripts/components/health_replica.lua#L184-L188) · [标志掩码](../../../../raw/current/scripts/prefabs/wagboss_util.lua#L88-L104) · [补读与移除](../../../../raw/current/scripts/widgets/lunarburnover.lua#L32-L46) · [效果分支](../../../../raw/current/scripts/widgets/lunarburnover.lua#L49-L102)

**坐骑受伤。** `BeefBloodOver` 在玩家 `attacked` 带真值 `redirected` 且骑乘副本仍判定骑乘时闪到 1。持续底色走另一条路径。主模拟骑乘副本换坐骑时撤旧挂新、补读生命比例，坐骑生命变化也会刷新，低于 20% 才写受伤标志。classified 在父玩家有 HUD 时转发 `mounthurt`，控件重新查 `IsMountHurt`，构造时也排零延时查询。受伤把底色目标设为 0.5，解除则设为 0，更新降到零后隐藏停更。[骑乘监听](../../../../raw/current/scripts/components/rider_replica.lua#L6-L8) · [阈值和换乘](../../../../raw/current/scripts/components/rider_replica.lua#L169-L197) · [受击转发](../../../../raw/current/scripts/prefabs/player_classified.lua#L326-L329) · [坐骑转发](../../../../raw/current/scripts/prefabs/player_classified.lua#L963-L966) · [公共监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1254) · [控件两路入口](../../../../raw/current/scripts/widgets/beefbloodover.lua#L28-L59) · [更新与闪动](../../../../raw/current/scripts/widgets/beefbloodover.lua#L63-L98)

### 寄生与传送动画怎样收尾

- `ParasiteThrallOver` 在 `over_root` 中接在 `MindControlOver` 后。`death_hosted` 第 35 帧把 `_parasiteoverlay` 设真，退出置假。本地玩家的 dirty 回调发 `parasitethralllevel`。该 `UIAnim` 在值严格等于 true 且尚未处于 `in` 或 `loop` 时进入并循环。其他值在进入或循环期间触发 `out`，自身 `animover` 确认是 `out` 后隐藏并切回 `empty`。[挂载](../../../../raw/current/scripts/screens/playerhud.lua#L180-L181) · [状态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L3968-L3969) · [开启](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L4010-L4011) · [退出](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L4039-L4040) · [字段](../../../../raw/current/scripts/prefabs/player_common.lua#L2570-L2571) · [监听](../../../../raw/current/scripts/prefabs/player_common.lua#L2601) · [本地转发](../../../../raw/current/scripts/prefabs/player_common.lua#L1951-L1954) · [动画](../../../../raw/current/scripts/widgets/parasitethrallover.lua#L8-L49)
- `ShroudenOver` 初挂 `over_root`。以 `charliearena_teleport` 为例，状态生成 `atrium_portal_fx` 并设玩家为父。非专服安排本地 FX，复制代理父节点后跑配置回调。回调要求父节点正是 `ThePlayer` 才发 `shroudensummoned`。单把特效放在玩家坐标不能满足这项检查。[状态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L28849-L28851) · [设父](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L28878-L28880) · [安排本地 FX](../../../../raw/current/scripts/prefabs/fx.lua#L178-L187) · [继承父节点](../../../../raw/current/scripts/prefabs/fx.lua#L105-L108) · [执行配置](../../../../raw/current/scripts/prefabs/fx.lua#L161-L170) · [事件条件](../../../../raw/current/scripts/fx.lua#L3643-L3654)
- 该 `UIAnim` 收到玩家事件后显示，移到 `TheFrontEnd.overlayroot` 播前后两段。`animover` 在当前为后段且尚未完成时播退出音。`animqueueover` 才从全局根移除并隐藏。`RemoveChild` 清父关系，这里没有挂回 HUD 或调用 `Kill`。因此只遍历旧 HUD 子树可能找不到这层。[全局根](../../../../raw/current/scripts/frontend.lua#L50-L51) · [触发与收尾](../../../../raw/current/scripts/widgets/shroudenover.lua#L4-L39) · [移除和改挂](../../../../raw/current/scripts/widgets/widget.lua#L282-L308)

## 典型接入

### 戴护目镜后仍有尘，如何找对要改的层

沙暴、月亮风暴和瘴气的 `ApplyLevels` 都用 `max(0, fade × 1.5 − 0.5) × blind` 算主体遮挡。护目镜把 `blind` 的目标改成 0，尘和云仍按 `fade` 单独判断。先确认正在消退的是哪一层，再看 [[reference/mechanisms/ui/vision-and-character-overlays#关键接口|护目镜如何移动整个风暴组]]。要改月亮风暴尘的动态显示，沿 `MoonstormOver:UpdateAllShaderUniforms` 查图片参数。[沙暴](../../../../raw/current/scripts/widgets/sandover.lua#L232-L252) · [月亮风暴](../../../../raw/current/scripts/widgets/moonstormover.lua#L293-L330) · [瘴气](../../../../raw/current/scripts/widgets/miasmaover.lua#L228-L245)

## 常见陷阱与限制

- **同名尘层。** [MoonstormDustOver](../../../../raw/current/scripts/widgets/moonstormdustover.lua#L3-L19) 确实定义并返回播放 `dust_loop` 的 `UIAnim` 子类。本版 scripts 的 Lua 文件按模块名和类名检索仅命中该定义，当前 HUD 的 [创建与传参](../../../../raw/current/scripts/screens/playerhud.lua#L166-L187) 指向图片。改这个动画类不能替换该路径的图片。
- **透明不等于隐藏。** `LunarBurnOver:TurnOff` 将超新星声级降到零。调用时透明度为零才直接 `Hide`，否则靠更新向零逼近。更新会改动画颜色并在透明度和声音参数均达目标时停更，渐退分支没有再调用 `Hide`。自身移除另有撤混音、焦点实体有效时停两路音效的处理。[停止](../../../../raw/current/scripts/widgets/lunarburnover.lua#L107-L122) · [混音和停更](../../../../raw/current/scripts/widgets/lunarburnover.lua#L145-L169) · [渐变](../../../../raw/current/scripts/widgets/lunarburnover.lua#L192-L210) · [移除](../../../../raw/current/scripts/widgets/lunarburnover.lua#L40-L46)

## 验证记录

- 2026-12-12，Steam build 26797476。核对 HUD 接线、数据来源、分层显隐、音效清理、换父和离场路径。
- 未覆盖伤害结算、所有特效生成点、引擎绘制顺序及资源实际加载。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
