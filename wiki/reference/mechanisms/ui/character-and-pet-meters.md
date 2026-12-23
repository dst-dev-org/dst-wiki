---
title: 角色与宠物徽章怎样刷新，动作进度环何时消失
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查普通生存 HUD 如何按角色挂载徽章、从玩家事件和宠物载体刷新数值，变鬼时保留哪些监听，以及动作进度环如何结束。
aliases: [理智徽章, 潮湿度仪表, WX78MoistureMeter, MightyBadge, InspirationBadge, BeaverBadge, AvengingGhostBadge, PetHealthBadge, PetHungerBadge, 沃比饥饿值, RingMeter, 动作进度环]
tags: [mechanism, ui, event, lifecycle, network-sync]
dst_build: "steam-buildid:27519578"
sources:
  - screens/playerhud.lua
  - widgets/controls.lua
  - widgets/statusdisplays.lua
  - widgets/widget.lua
  - widgets/badge.lua
  - widgets/sanitybadge.lua
  - widgets/moisturemeter.lua
  - widgets/wx78moisturemeter.lua
  - widgets/mightybadge.lua
  - widgets/inspirationbadge.lua
  - widgets/beaverbadge.lua
  - widgets/werebadge.lua
  - widgets/avengingghostbadge.lua
  - widgets/pethealthbadge.lua
  - widgets/pethungerbadge.lua
  - widgets/ringmeter.lua
  - prefabs/player_common.lua
  - prefabs/player_classified.lua
  - prefabs/wx78.lua
  - prefabs/wolfgang.lua
  - prefabs/wathgrithr.lua
  - prefabs/woodie.lua
  - prefabs/wendy.lua
  - prefabs/abigail.lua
  - prefabs/walter.lua
  - prefabs/pet_hunger_classified.lua
  - components/avengingghost.lua
  - components/pethealthbar.lua
  - stategraphs/SGwilson.lua
  - entityscript.lua
  - tuning.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 角色与宠物徽章怎样刷新，动作进度环何时消失

## 快速判断

- **优先查宿主。** 非分屏普通生存中，玩家 HUD 把 `Controls` 放在 `root` 下，右上 `sidepanel` 再挂 `StatusDisplays(owner)`。面板按角色工厂、标签和组件选择徽章。`lavaarena` 与 `quagmire` 另选面板。[绑定玩家](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [右上父层与分屏分支](../../../../raw/current/scripts/widgets/controls.lua#L133-L139) · [模式选择](../../../../raw/current/scripts/widgets/controls.lua#L201-L214) · [[reference/mechanisms/ui/health-badge-refresh|生命徽章、布局与缩放]]
- **留意读值副作用。** 温蒂的面板刷新宠物生命后会重置脉冲。排查闪色时应在 `RefreshPetHealth` 传值前观察玩家的 `pethealthbar`。[消费顺序](../../../../raw/current/scripts/widgets/statusdisplays.lua#L975-L978) · [本地清零](../../../../raw/current/scripts/components/pethealthbar.lua#L209-L214)
- **区分修改位置。** 跟随世界坐标的动作进度环由 `PlayerHud` 在 `popupstats_root` 下按需创建，由状态图或网络通知收尾。改面板的徽章布局不会移动这个环。[创建与退出](../../../../raw/current/scripts/screens/playerhud.lua#L1771-L1787) · [坐标投影](../../../../raw/current/scripts/widgets/ringmeter.lua#L19-L28)

## 关键接口

### 理智和湿度的参数不同

`StatusDisplays` 模块返回 `Widget` 子类，构造时保存 `owner`。看数字刷新前先区分控件基类。例如理智徽章继承 `Badge`，两种湿度仪表都直接继承 `Widget`，各自实现 `SetValue`。远端玩家的载体在本地监听多个 dirty 事件，再向父玩家发送下述数值事件。[面板构造](../../../../raw/current/scripts/widgets/statusdisplays.lua#L286-L289) · [返回类](../../../../raw/current/scripts/widgets/statusdisplays.lua#L1023) · [理智](../../../../raw/current/scripts/widgets/sanitybadge.lua#L13-L14) · [普通湿度](../../../../raw/current/scripts/widgets/moisturemeter.lua#L5) · [专用湿度](../../../../raw/current/scripts/widgets/wx78moisturemeter.lua#L5) · [远端注册](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1294) · [事件映射](../../../../raw/current/scripts/prefabs/player_classified.lua#L1206-L1215)

面板先尝试 `owner.CreateSanityBadge(owner)`、`owner.CreateMoistureMeter(owner)`，没有工厂或结果为假时用默认类。玩家模式任务中，接收者是面板的 `inst`，事件源是 `owner`。首次安装回调时紧接着主动读当前值。[选择子控件](../../../../raw/current/scripts/widgets/statusdisplays.lua#L316-L337) · [订阅和首读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L36-L45) · [监听对象与来源](../../../../raw/current/scripts/entityscript.lua#L1214-L1228)

| 刷新对象 | 取值与画面 |
|---|---|
| `brain`，默认 `SanityBadge` | 首读 `replica.sanity:GetPercent()`，后续用 `sanitydelta.newpercent`，再取上限、惩罚以及疯狂或启蒙判定。徽章委托 `Badge.SetPercent` 画主值，惩罚另画遮罩。模式切换时，可见分支把转换任务排在玩家上，隐藏分支直接切换。更新箭头和幽灵消耗图标另走 `OnUpdate`，服务器暂停时跳过，睡眠时另算箭头。[面板](../../../../raw/current/scripts/widgets/statusdisplays.lua#L861-L875) · [主值与切换](../../../../raw/current/scripts/widgets/sanitybadge.lua#L96-L123) · [图标替换](../../../../raw/current/scripts/widgets/sanitybadge.lua#L61-L76) · [逐帧判定](../../../../raw/current/scripts/widgets/sanitybadge.lua#L158-L208) · [[reference/components/sanity|理智组件与同步字段]] |
| `moisturemeter`，默认 `MoistureMeter` | 首读 `GetMoisture()`，事件用 `moisturedelta.new` 的实际点数，面板再补最大值与速率档位。玩家方法优先读组件，再读 `player_classified`。正值时打开并送入 `1 - 当前值 / 最大值`，数字向上取整，已激活后降至非正值才关闭。开启动画缩放完成即停逐帧更新。[远端事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L514-L522) · [面板传参](../../../../raw/current/scripts/widgets/statusdisplays.lua#L963-L968) · [玩家读值](../../../../raw/current/scripts/prefabs/player_common.lua#L234-L261) · [开关与焦点](../../../../raw/current/scripts/widgets/moisturemeter.lua#L56-L81) · [填充与速率](../../../../raw/current/scripts/widgets/moisturemeter.lua#L94-L124) · [停更](../../../../raw/current/scripts/widgets/moisturemeter.lua#L128-L144) |

[WX-78](../../../../raw/current/scripts/languages/chinese_s.po#L355380-L355382) 在非 `quagmire` 且非专服时把工厂设为 `WX78MoistureMeter`。它也按湿度点数填充。另由仪表自己的 `inst` 监听玩家的 `do_robot_spark` 播火花，监听 `upgrademodulesdirty` 和 `energylevelupdate` 重读警戒线。标记位置使用可接受湿度除以 100，原版所查方法直接返回调参常量，收到模块更新本身不能说明阈值改变。[导入](../../../../raw/current/scripts/prefabs/wx78.lua#L4) · [工厂和方法](../../../../raw/current/scripts/prefabs/wx78.lua#L698-L720) · [阈值](../../../../raw/current/scripts/prefabs/wx78.lua#L253-L254) · [初始化与监听](../../../../raw/current/scripts/widgets/wx78moisturemeter.lua#L69-L76) · [标记和旋转](../../../../raw/current/scripts/widgets/wx78moisturemeter.lua#L93-L104) · [火花与焦点](../../../../raw/current/scripts/widgets/wx78moisturemeter.lua#L133-L145) · [数值](../../../../raw/current/scripts/widgets/wx78moisturemeter.lua#L158-L169)

### 角色数值、槽位与形态

- [沃尔夫冈](../../../../raw/current/scripts/languages/chinese_s.po#L355220-L355222) 的 `strongman` 触发 `AddMightiness`。创建时和首次订阅时读 `GetMightiness()`，后续 `mightinessdelta` 用 `newpercent`。超过 100 点后，填充改按超出量除以额外容量，容量看 `ThePlayer` 的 `wolfgang_overbuff_5` 到 `_2`，依次为 50、40、30、20，默认 10。数字仍为原比例乘 100 向上取整。边框形态和箭头逐帧读角色状态及速率。[标签和方法](../../../../raw/current/scripts/prefabs/wolfgang.lua#L598-L619) · [读值](../../../../raw/current/scripts/prefabs/wolfgang.lua#L273-L289) · [面板选择](../../../../raw/current/scripts/widgets/statusdisplays.lua#L417-L422) · [创建](../../../../raw/current/scripts/widgets/statusdisplays.lua#L531-L535) · [首读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L83-L86) · [远端派发](../../../../raw/current/scripts/prefabs/player_classified.lua#L460-L471) · [增量](../../../../raw/current/scripts/widgets/statusdisplays.lua#L935-L945) · [形态和箭头](../../../../raw/current/scripts/widgets/mightybadge.lua#L36-L74) · [超额换算](../../../../raw/current/scripts/widgets/mightybadge.lua#L79-L114)
- [薇格弗德](../../../../raw/current/scripts/languages/chinese_s.po#L354680-L354682) 的 `battlesinger` 触发 `AddInspiration`，同时移动湿度仪表。玩家模式首读灵感和三个歌槽。`inspirationdelta` 管填充与可用槽数，远端载体未给槽数时按比例**严格大于**相应阈值计算。`inspirationsongchanged` 另用槽号和歌曲的 `NAME` 更新图标。[角色接线](../../../../raw/current/scripts/prefabs/wathgrithr.lua#L132-L151) · [取值与比较](../../../../raw/current/scripts/prefabs/wathgrithr.lua#L68-L98) · [创建](../../../../raw/current/scripts/widgets/statusdisplays.lua#L521-L527) · [事件与首读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L70-L80) · [远端灵感](../../../../raw/current/scripts/prefabs/player_classified.lua#L411-L422) · [歌曲](../../../../raw/current/scripts/prefabs/player_classified.lua#L453-L456) · [槽位与图标](../../../../raw/current/scripts/widgets/inspirationbadge.lua#L35-L61)
- [伍迪](../../../../raw/current/scripts/languages/chinese_s.po#L355240-L355242) 在普通生存带 `wereness`。面板走 `AddWereness`，挂 `WereBadge`，听玩家 `werenessdelta`。显示时按标签切换形态，隐藏时停更。旧 `BeaverBadge` 定义了满月且值为正时的下降箭头，但当前面板的旧 `AddBeaverness` 等方法为空，改旧模块不会改变这条挂载路径。[角色标签](../../../../raw/current/scripts/prefabs/woodie.lua#L1757-L1763) · [面板选择](../../../../raw/current/scripts/widgets/statusdisplays.lua#L398-L399) · [导入](../../../../raw/current/scripts/widgets/statusdisplays.lua#L5) · [旧接口与实际子控件](../../../../raw/current/scripts/widgets/statusdisplays.lua#L467-L484) · [当前显隐](../../../../raw/current/scripts/widgets/werebadge.lua#L106-L119) · [旧类定义](../../../../raw/current/scripts/widgets/beaverbadge.lua#L9-L36)

灵感比例为正且 `draining` 为真时，面板让徽章预测下降。未暂停时，`OnUpdate` 把 `dt × INSPIRATION_DRAIN_RATE × 0.98 / 100` 加到显示比例，结果下限为零。该步只调用 `SetPercent`。若观察到槽位没有跟着预测变化，另查面板下一次 `SetInspiration` 对 `OnUpdateSlots` 的调用。[分流](../../../../raw/current/scripts/widgets/statusdisplays.lua#L921-L928) · [启停与预测](../../../../raw/current/scripts/widgets/inspirationbadge.lua#L66-L85) · [下降率](../../../../raw/current/scripts/tuning.lua#L4982)

## 关键流程

### 宠物与复仇计时

| 场景 | 创建和刷新路径 |
|---|---|
| [温蒂](../../../../raw/current/scripts/languages/chinese_s.po#L354760-L354762) 看[阿比盖尔](../../../../raw/current/scripts/languages/chinese_s.po#L341195-L341197)的生命 | 面板要求 `owner.components.pethealthbar` 存在且 `owner.prefab == "wendy"`。阿比盖尔关联玩家时调用 `SetPet`，主模拟由玩家组件换绑宠物的 `healthdelta` 等事件。客户端组件在玩家上发 `clientpethealthdirty` 等通知，面板从玩家组件重读符号、比例、箭头、上限、脉冲和加成，皮肤另走 `clientpetskindirty`。[温蒂组件](../../../../raw/current/scripts/prefabs/wendy.lua#L156-L160) · [关联](../../../../raw/current/scripts/prefabs/abigail.lua#L407-L418) · [解旧](../../../../raw/current/scripts/components/pethealthbar.lua#L257-L273) · [绑新](../../../../raw/current/scripts/components/pethealthbar.lua#L295-L306) · [主模拟与远端分支](../../../../raw/current/scripts/components/pethealthbar.lua#L103-L105) · [通知转换](../../../../raw/current/scripts/components/pethealthbar.lua#L145-L157) · [派发](../../../../raw/current/scripts/components/pethealthbar.lua#L1-L34) · [挂载](../../../../raw/current/scripts/widgets/statusdisplays.lua#L408-L413) · [数值监听](../../../../raw/current/scripts/widgets/statusdisplays.lua#L89-L98) · [皮肤监听](../../../../raw/current/scripts/widgets/statusdisplays.lua#L113-L116) |
| [沃尔特](../../../../raw/current/scripts/languages/chinese_s.po#L354525-L354527) 看[沃比](../../../../raw/current/scripts/languages/chinese_s.po#L355210-L355212)的饥饿值 | `dogrider` 触发创建并初始隐藏。面板监听玩家的 `show_pet_hunger`，首次也主动调同一回调。要求显示且有 `owner.pet_hunger_classified` 时才读比例、上限、标志和外观再显示，否则隐藏。随后 `pet_hungerdelta`、`pet_hunger_flags`、`pet_hunger_build` 分别更新这些信息。[标签](../../../../raw/current/scripts/prefabs/walter.lua#L1140) · [入口](../../../../raw/current/scripts/widgets/statusdisplays.lua#L324-L326) · [初始隐藏与数值](../../../../raw/current/scripts/widgets/statusdisplays.lua#L711-L725) · [监听与首读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L119-L137) · [载体通知与移除](../../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L264-L277) |
| 玩家变鬼后的复仇计时 | `avengingghost` 装在公共玩家工厂，面板按组件创建并初始隐藏。主模拟在变鬼事件中检查搜索范围内是否有玩家激活 `wendy_avenging_ghost`。鬼模式任务在玩家上监听 `clientavengetimedirty` 并立即刷新。剩余时间大于零才传给徽章，按时间除以上限显示。徽章自己的 `OnUpdate` 为空。[公共组件](../../../../raw/current/scripts/prefabs/player_common.lua#L2526) · [事件与变鬼](../../../../raw/current/scripts/components/avengingghost.lua#L1-L33) · [范围条件](../../../../raw/current/scripts/components/avengingghost.lua#L71-L87) · [挂载](../../../../raw/current/scripts/widgets/statusdisplays.lua#L402-L405) · [监听](../../../../raw/current/scripts/widgets/statusdisplays.lua#L220-L223) · [组件读值](../../../../raw/current/scripts/components/avengingghost.lua#L57-L66) · [重读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L985-L991) · [时间比例](../../../../raw/current/scripts/widgets/avengingghostbadge.lua#L27-L38) |

### 变鬼与复活的监听差异

`SetGhostMode` 先切换子控件显隐，再取消尚未执行的模式任务并安排零延时静态任务。以下指同一面板先后完成鬼模式和玩家模式任务。快速切回时先确认前一个任务是否执行。[即时显隐](../../../../raw/current/scripts/widgets/statusdisplays.lua#L539-L605) · [替换任务](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626) · [[reference/mechanisms/ui/ghost-status-displays|基础面板变鬼与复活]]

- 鬼模式任务移除理智、湿度、兽化值以及沃比饥饿四项事件对应的回调，复仇时间监听则在回到玩家模式时移除并再刷新一次。[基础项](../../../../raw/current/scripts/widgets/statusdisplays.lua#L169-L196) · [宠物饥饿](../../../../raw/current/scripts/widgets/statusdisplays.lua#L231-L240) · [退出复仇监听](../../../../raw/current/scripts/widgets/statusdisplays.lua#L107-L110)
- 对照 `OnSetGhostMode` 整段，`mightinessdelta` 仍留着，回到玩家模式时已有回调会挡住重复首读。灵感数值和宠物生命的主回调字段被清空，但 `inspirationsongchanged` 与 `clientpethealthpulsedirty` 未对应解绑。下次经过各自主字段的空值检查时可追加新回调。排查多次复活后的重复刷新时，可按这两个事件检查同一监听者的回调列表。[鬼模式处理](../../../../raw/current/scripts/widgets/statusdisplays.lua#L151-L247) · [玩家模式守卫](../../../../raw/current/scripts/widgets/statusdisplays.lua#L70-L98) · [追加回调](../../../../raw/current/scripts/entityscript.lua#L1198-L1228)
- 整体销毁时，`Widget:Kill` 停更、递归清理子控件并移除自己的 `inst`，实体移除时清理监听及自身任务。移植理智徽章还要留意前述挂在玩家上的转换任务。[显隐与销毁](../../../../raw/current/scripts/widgets/widget.lua#L291-L333) · [实体清理](../../../../raw/current/scripts/entityscript.lua#L1749-L1754) · [转换任务宿主](../../../../raw/current/scripts/widgets/sanitybadge.lua#L106-L121)

### 动作进度环结束的信号

1. 以 `SGwilson.dolongaction` 为例，有缓冲动作且动作标了 `actionmeter` 才启动。主模拟有本地 HUD 时直接显示，并写载体的时长和进度。远端 `actionmeterdirty` 回调在父玩家有 HUD 时解码，值至少为 2 则以 `actionmetertime × 0.1` 秒和 `(actionmeter - 2) × 0.1` 秒作为总时长与已过时间。[入口](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8364-L8386) · [启动与停止](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L419-L437) · [网络字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1609-L1610) · [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1227) · [解码](../../../../raw/current/scripts/prefabs/player_classified.lua#L824-L829)
2. `ShowRingMeter` 复用当前环并重设位置与计时。控件不可点击，未暂停时把保存的位置投影到屏幕，进度到顶后保持满圈。收到退出请求，值 1 走闪光，0 走淡出。HUD 立即清空引用，旧环在退出动画分支结束时才自行 `Kill`。[控件与计时](../../../../raw/current/scripts/widgets/ringmeter.lua#L6-L28) · [退出初始化](../../../../raw/current/scripts/widgets/ringmeter.lua#L31-L49) · [更新与销毁](../../../../raw/current/scripts/widgets/ringmeter.lua#L52-L81) · [HUD 引用](../../../../raw/current/scripts/screens/playerhud.lua#L1771-L1787)
3. 这个状态超时会先发闪光再调 `PerformBufferedAction`，提前退出且仍有计时标记时走淡出。因此不能用闪光确认动作结算成功。[超时顺序](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8400-L8408) · [中断](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8422-L8426)

## 典型接入

### 沃比饥饿数值正常，冲刺箭头却不动

先看面板的 `SetupWobyPetHunger`。通用 `PetHungerBadge` 留出标志和外观方法，面板给实例填入大小、阵营图层和外观切换逻辑，再安装箭头回调。只构造通用徽章会漏掉这部分。[通用接口与显隐](../../../../raw/current/scripts/widgets/pethungerbadge.lua#L18-L42) · [图层](../../../../raw/current/scripts/widgets/statusdisplays.lua#L769-L798) · [外观](../../../../raw/current/scripts/widgets/statusdisplays.lua#L805-L819)

玩家有状态图时检查 `sprint_woby` 及技能，月亮供能分支可返回空值。没有状态图才走载体标志位。箭头回调返回空值时，动画切换分支使用中性箭头。隐藏会停更，再显示且已有箭头时恢复。移除箭头回调用 `SetArrowAnimFn(nil)`，它会停更并销毁箭头。[预测与非预测路径](../../../../raw/current/scripts/widgets/statusdisplays.lua#L826-L858) · [箭头启停与回调](../../../../raw/current/scripts/widgets/pethungerbadge.lua#L38-L72)

## 常见陷阱与限制

- 宠物生命有加成时，基类 `Badge:SetPercent` 的 `self.percent` 优先缓存加成比例，数字仍按主比例和上限计算。宠物生命徽章对非零比例还设有 `1 / max_health` 的显示下限。要核真实比例，直接看玩家组件的 `GetPercent()`。[宠物显示值和脉冲](../../../../raw/current/scripts/widgets/pethealthbadge.lua#L76-L99) · [基类缓存](../../../../raw/current/scripts/widgets/badge.lua#L127-L151) · [组件区分主值和加成](../../../../raw/current/scripts/components/pethealthbar.lua#L196-L204)
- 焦点和面板批量显数是两个入口。基类获焦显示数字、失焦隐藏。面板的 `ShowStatusNumbers` 列出了宠物生命，未列宠物饥饿、力量和灵感，不能用前者推断其余徽章的手柄显示行为。[焦点](../../../../raw/current/scripts/widgets/badge.lua#L117-L124) · [面板名单](../../../../raw/current/scripts/widgets/statusdisplays.lua#L426-L443)

## 验证记录

- 源码审阅范围为普通生存非分屏的徽章创建、首读、事件和模式任务，另核对长动作进度环的本地及远端路径。
- 未覆盖分屏、活动专用面板、所有玩法结算与外部模组改写。
- 未运行游戏，动画、实际延迟和多次复活后的回调次数未实测。

排查手柄物品栏打开时左上角提示的显隐，见 [[reference/mechanisms/ui/hud-notifications|HUD 通知、网络指示器与地图按钮怎样响应]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
