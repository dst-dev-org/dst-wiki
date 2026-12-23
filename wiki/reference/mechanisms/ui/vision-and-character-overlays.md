---
title: 视镜、夜莓与角色专属遮罩的切换
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 追查护目镜移动风暴层、检查专用镜的方向提示、夜莓调色遮罩，以及温蒂花朵和 WX-78 关机画面的创建与撤销。
aliases: [护目镜风暴层, 视界扩展器遮罩, 检查专用镜方向提示, 玫瑰色眼镜遮罩, 夜莓遮罩, 温蒂花朵动画, WX-78 关机画面, scrapmonolevision, inspectaclesping, WendyFlowerOver, WxPowerOver]
tags: [mechanism, ui, event, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [screens/playerhud.lua, widgets/widget.lua, widgets/gogglesover.lua, widgets/scrapmonocleover.lua, widgets/roseglassesover.lua, widgets/inspectaclesover.lua, widgets/widgetutil.lua, widgets/nightvisionfruitover.lua, widgets/wendyflowerover.lua, widgets/wxpowerover.lua, components/playervision.lua, components/inventory_replica.lua, components/inventory.lua, components/inspectaclesparticipant.lua, components/pethealthbar.lua, prefabs/player_common.lua, prefabs/hats.lua, prefabs/hud.lua, prefabs/ancienttree_fruits.lua, prefabs/wendy.lua, prefabs/wx78.lua, prefabs/wx78_classified.lua, stategraphs/SGwilson.lua, entityscript.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 视镜、夜莓与角色专属遮罩的切换

## 快速判断

- 在 `PlayerHud:CreateOverlays` 中，`overlayroot` 先接沙暴、月亮风暴和瘴气控件，再依次挂 `GogglesOver`、`NutrientsOver`、`ScrapMonocleOver`、`NightVisionFruitOver`、`InspectaclesOver` 和 `RoseGlassesOver`。按 `over_root` 下直接子控件的初次挂载顺序，`WxPowerOver` 在 `ParasiteThrallOver` 之后、`ShroudenOver` 之前。源码在创建 `WxPowerOver` 的前一行把 `DroneZapOver` 挂到另一根节点 `overlayroot`。跨根的构造顺序不能确定画面遮挡关系。[视镜挂载](../../../../raw/current/scripts/screens/playerhud.lua#L186-L196) · [寄生层](../../../../raw/current/scripts/screens/playerhud.lua#L180-L181) · [分根挂载](../../../../raw/current/scripts/screens/playerhud.lua#L205-L210)
- 查镜框先看玩家的 `playervision` 和当前装备标签。查夜莓先看实际生效的调色表。护目镜还会把风暴组移到自己的子树，直接隐藏镜框会影响整组可见性。[视觉检测](../../../../raw/current/scripts/components/playervision.lua#L41-L79) · [调色选择](../../../../raw/current/scripts/components/playervision.lua#L175-L192) · [换父](../../../../raw/current/scripts/widgets/gogglesover.lua#L30-L39) · [祖先可见性](../../../../raw/current/scripts/widgets/widget.lua#L101-L103)
- 温蒂的花朵由玩家激活事件追加，WX-78 的关机遮罩由 classified 控制。两者都返回内含 `UIAnim` 的 `Widget` 类，入口不在装备回调。[温蒂激活](../../../../raw/current/scripts/prefabs/wendy.lua#L79-L90) · [关机通知](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L147-L154) · [花朵](../../../../raw/current/scripts/widgets/wendyflowerover.lua#L4-L18) · [关机层](../../../../raw/current/scripts/widgets/wxpowerover.lua#L5-L19)

## 关键接口

玩家加入 [playervision](../../../../raw/current/scripts/prefabs/player_common.lua#L2494) 后，组件排零延时初始化任务。它监听玩家的 `equip`、`unequip`，非主模拟另听 `inventoryclosed`。初始化还主动检查装备，非主模拟缺物品栏副本时跳过这次读取。`EquipHasTag` 通过本地组件遍历装备槽，或从 classified 读取装备。[调度](../../../../raw/current/scripts/components/playervision.lua#L128-L132) · [接线](../../../../raw/current/scripts/components/playervision.lua#L82-L95) · [副本查询](../../../../raw/current/scripts/components/inventory_replica.lua#L248-L257) · [组件查询](../../../../raw/current/scripts/components/inventory.lua#L384-L389)

下表四种镜框都由控件 `inst` 向玩家监听，读取 `data.enabled`，构造时也查 `Has…Vision()`。装备状态发生切换时，已有对应强制视觉会抑制该次装备通知。读取方法合并装备与强制标志，故卸下一件装备后还应核对其他装备和强制状态。[装备变化](../../../../raw/current/scripts/components/playervision.lua#L50-L79) · [读取方法](../../../../raw/current/scripts/components/playervision.lua#L147-L164) · [强制视觉入口](../../../../raw/current/scripts/components/playervision.lua#L288-L330)

| 画面 | 标签 → 玩家事件 | 控件入口及撤销 |
|---|---|---|
| [沙漠护目镜](../../../../raw/current/scripts/languages/chinese_s.po#L344865-L344867)等 | [goggles](../../../../raw/current/scripts/prefabs/hats.lua#L2208-L2216) → `gogglevision` | `GogglesOver` 是带全屏图片的 `Widget`，记住 `storm_overlays` 的原父节点。由关转开时显示并将整个组收为子节点、`MoveToBack`。由开转关时隐藏并把组挂回 `storm_root`。[构造与开关](../../../../raw/current/scripts/widgets/gogglesover.lua#L4-L39) · [AddChild 会改父节点](../../../../raw/current/scripts/widgets/widget.lua#L300-L308) |
| [视界扩展器](../../../../raw/current/scripts/languages/chinese_s.po#L351795-L351797) | [scrapmonolevision](../../../../raw/current/scripts/prefabs/hats.lua#L4680-L4682) → `scrapmonolevision` | 模块名带 `monocle`，事件和 `HasScrapMonoleVision` 却写 `monole`。镜框用 `scrap_monocle_over`，穿脱时额外镜距由帽子另行增减。[控件](../../../../raw/current/scripts/widgets/scrapmonocleover.lua#L3-L26) · [镜距](../../../../raw/current/scripts/prefabs/hats.lua#L4664-L4677) |
| [检查专用镜](../../../../raw/current/scripts/languages/chinese_s.po#L346900-L346902) | [inspectaclesvision](../../../../raw/current/scripts/prefabs/hats.lua#L4789-L4793) → `inspectaclesvision` | 父动画控制镜框，另有左下锚定的 `pinger` 子动画。关镜框也会停方向提示。[构造](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L3-L33) · [补读](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L49-L51) · [关闭](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L81-L93) |
| [玫瑰色眼镜](../../../../raw/current/scripts/languages/chinese_s.po#L351590-L351592) | [roseglassesvision](../../../../raw/current/scripts/prefabs/hats.lua#L5141-L5143) → `roseglassesvision` | 银行名 `roseglasshat_over` 和构建名 `roseglasseshat_over` 拼写不同。失去视觉时播放退出动画，重新启用会取消旧隐藏任务。[资源与监听](../../../../raw/current/scripts/widgets/roseglassesover.lua#L3-L26) · [切换](../../../../raw/current/scripts/widgets/roseglassesover.lua#L29-L59) |

后三者均返回 `UIAnim` 子类并关闭点击，`Toggle` 当次就写入 `shown`。关闭时的 `Hide()` 则排在 `over_pst` 动画时长加 `FRAMES` 之后。快速切回会取消旧任务再播 `over_pre` 和 `over_idle`。判断动画是否退完要看任务和实际调用，单看 `shown` 会过早得出结论。[视界扩展器](../../../../raw/current/scripts/widgets/scrapmonocleover.lua#L29-L60) · [检查专用镜](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L59-L93) · [玫瑰色眼镜](../../../../raw/current/scripts/widgets/roseglassesover.lua#L29-L59) · [HUD 动画声明](../../../../raw/current/scripts/prefabs/hud.lua#L153-L158)

## 关键流程

### 夜莓效果为何随调色表切换

1. [夜莓](../../../../raw/current/scripts/languages/chinese_s.po#L341340-L341342) 的食用回调在食用者有 `playervision` 时加 `nightvision_buff`。主模拟附着时压入带 `nightvision_fruit = true` 的自定义调色表，分离时对仍有效且有视觉组件的目标弹出，同时更新 `_enabled`。非主模拟监听该布尔量，父实体是本地玩家且有视觉组件时同步压入或弹出。[食用接线](../../../../raw/current/scripts/prefabs/ancienttree_fruits.lua#L451) · [标记与食用](../../../../raw/current/scripts/prefabs/ancienttree_fruits.lua#L321-L342) · [附着和分离](../../../../raw/current/scripts/prefabs/ancienttree_fruits.lua#L533-L548) · [两端注册](../../../../raw/current/scripts/prefabs/ancienttree_fruits.lua#L611-L645)
2. 强制夜视按来源替换、按优先级降序排列。栈顶变化会更新自定义表。`UpdateCCTable` 先取鬼魂视觉，再取自定义表、允许调色的普通或强制夜视、梦魇视觉。所选表与当前表不同时，玩家才发 `ccoverrides`。[压入与弹出](../../../../raw/current/scripts/components/playervision.lua#L229-L270) · [应用覆盖](../../../../raw/current/scripts/components/playervision.lua#L333-L338) · [选择和通知](../../../../raw/current/scripts/components/playervision.lua#L175-L192)
3. `NightVisionFruitOver` 是不可点击的 `UIAnim`。事件回调看表内标记的真值，构造补读则看标记是否非 nil。原版果实表给 true，自定义表若填 false，这两条路径会分歧。启用时取消待隐藏任务并开循环音，停用时安排隐藏并立即停音，自身 `onremove` 再请求关闭。[入口](../../../../raw/current/scripts/widgets/nightvisionfruitover.lua#L5-L34) · [动画与音效](../../../../raw/current/scripts/widgets/nightvisionfruitover.lua#L37-L74)

### 温蒂花朵何时会播放

- [温蒂](../../../../raw/current/scripts/languages/chinese_s.po#L354760-L354762) 监听自身 `playeractivated`。本地玩家有 `pethealthbar` 且尚无花朵控件时，向 `HUD.overlayroot` 追加 `WendyFlowerOver`，调用 `MoveToBack`，读取宠物皮肤。`clientpetskindirty` 也走皮肤回调。空皮肤名清掉缓存，`Play(level)` 才选皮肤或默认构建，播放 `over_stage` 加等级。[玩家接线](../../../../raw/current/scripts/prefabs/wendy.lua#L166-L171) · [创建及皮肤读取](../../../../raw/current/scripts/prefabs/wendy.lua#L72-L90) · [皮肤事件](../../../../raw/current/scripts/components/pethealthbar.lua#L33-L35) · [播放](../../../../raw/current/scripts/widgets/wendyflowerover.lua#L21-L37) · [资源](../../../../raw/current/scripts/prefabs/wendy.lua#L15)
- 激活时还主动跑一次 `OnBondLevelDirty`。有 HUD 时先更新物品栏图像标志，非鬼、等级大于 1 且已有控件才播放。此处没有比较新旧等级。非主模拟激活时另装 `_bondleveldirty`，停用时撤掉它和 `onremove` 回调。`clientpetskindirty` 属于角色初始化的另一条监听。[检查与解绑](../../../../raw/current/scripts/prefabs/wendy.lua#L47-L70) · [激活补读](../../../../raw/current/scripts/prefabs/wendy.lua#L86-L90)
- 主模拟的羁绊等级回调先写网络值。直接调用显示处理的分支还要求非加载、有 `talker` 且等级大于 1。不能把这个条件套到激活补读上。[羁绊接线](../../../../raw/current/scripts/prefabs/wendy.lua#L391-L393) · [等级回调](../../../../raw/current/scripts/prefabs/wendy.lua#L201-L207)

### WX-78 的关机画面如何撤回

[WX-78](../../../../raw/current/scripts/languages/chinese_s.po#L355380-L355382) 的 `wx_poweroff` 状态在第 28 帧有 classified 时把 `poweroffoverlay` 置真，54 帧的屏幕渐变单独调用。退出该状态时只要 classified 还在就置假，包括进入 `wx_poweron` 的重启路径。非重启退出才走上方单独的恢复分支。[状态](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L28328) · [时间线和退出](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L28372-L28417)

`wx78_classified` 通过零延时静态任务在两端安装 `poweroffoverlaydirty` 监听，父玩家和 HUD 都存在才调用控件。`PowerOff` 播音、播 `wx_turnoff`、移到前面并显示。`Clear` 播恢复音并隐藏。初始状态处理函数处理模块信息，未在此主动补播关机画面。[字段与调度](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L537-L542) · [监听与初始处理](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L427-L448) · [调用条件](../../../../raw/current/scripts/prefabs/wx78_classified.lua#L147-L154) · [显隐](../../../../raw/current/scripts/widgets/wxpowerover.lua#L22-L31) · [资源](../../../../raw/current/scripts/prefabs/wx78.lua#L21)

## 典型接入

### 有镜框却没有方向提示

1. 先查帽子装备后延迟安排的找游戏任务。`CreateNewAndOrShowCurrentGame` 失败会等 3 秒重试，成功后才在该路径安排周期脉冲。卸下时撤销查找和周期任务。[装备与卸下](../../../../raw/current/scripts/prefabs/hats.lua#L4956-L4985) · [重试与排程](../../../../raw/current/scripts/prefabs/hats.lua#L4925-L4938)
2. `inspectacles_tick` 推 `signalpulse`。非专服监听回调需能经物品副本和实体父节点找到参与组件。参与组件有 `CLIENT_game` 才向玩家发 `inspectaclesping`，载荷是缓存的 `tx`、`tz`。[脉冲](../../../../raw/current/scripts/prefabs/hats.lua#L4887-L4889) · [接线](../../../../raw/current/scripts/prefabs/hats.lua#L4793-L4798) · [找参与者](../../../../raw/current/scripts/prefabs/hats.lua#L4746-L4757) · [本地缓存与事件](../../../../raw/current/scripts/components/inspectaclesparticipant.lua#L133-L160)
3. 控件先更新目标坐标。玩家与目标在 XZ 平面的距离平方严格大于 `PLAYER_CAMERA_SEE_DISTANCE_SQ * 0.5` 且无待停任务才开始提示。已有任务时远处脉冲仅换坐标，近处脉冲会停提示。启动后依摄像机方向逐帧更新位置和角度，动画时长加一帧后停更、隐藏并清坐标。[距离门槛](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L30-L47) · [启动、停止与位置](../../../../raw/current/scripts/widgets/inspectaclesover.lua#L98-L130) · [方向计算](../../../../raw/current/scripts/widgets/widgetutil.lua#L201-L212)

## 常见陷阱与限制

- 护目镜开启期间替换控件，先按 `ToggleGoggles(false)` 归还风暴组。直接 `Kill` 会递归清子控件，直接 `Hide` 又只改可见状态，随后 `ToggleGoggles(false)` 可能因 `shown` 为假跳过归还。[切换条件](../../../../raw/current/scripts/widgets/gogglesover.lua#L30-L39) · [子树清理与显隐](../../../../raw/current/scripts/widgets/widget.lua#L291-L333)
- 镜框控件的玩家监听随其 `inst` 移除而清理，角色自己或 classified 持有的监听要看各自生命周期。这些遮罩的输入由事件或直接方法驱动，基类控制键按焦点转给子控件。[移除](../../../../raw/current/scripts/entityscript.lua#L1749-L1754) · [双向解绑](../../../../raw/current/scripts/entityscript.lua#L1258-L1284) · [焦点转发](../../../../raw/current/scripts/widgets/widget.lua#L124-L137)

## 验证记录

- 2026-12-12，Steam build 26797476。核对镜框视觉来源、风暴换父、夜莓调色、提示任务和两种角色控制路径。
- 未覆盖解谜提交、全部强制视觉组合、跨端通知时差或资源加载效果。
- 未运行游戏。

尘层和镜框分开显隐的原因见 [[reference/mechanisms/ui/environment-overlays#风暴瘴气和树冠|风暴、瘴气和树冠]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
