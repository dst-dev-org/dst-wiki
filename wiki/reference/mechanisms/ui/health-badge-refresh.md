---
title: 远端玩家自己的生命徽章怎样建立和刷新
created: 2026-12-07
updated: "2026-12-20"
type: mechanism
summary: 查远端威尔逊自己的生命徽章如何创建、首次读值和受伤刷新，何时显示数字或红闪，以及右上角布局与 HUD 缩放怎样作用到徽章。
aliases: [生命徽章, 扣血后 HUD 没更新, 生命徽章不显示数字, HealthBadge, 生命徽章位置, HUD 缩放, tr_scale_root]
tags: [mechanism, ui, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wilson.lua, prefabs/player_common.lua, screens/playerhud.lua, widgets/controls.lua, widgets/statusdisplays.lua, widgets/healthbadge.lua, widgets/badge.lua, widgets/widget.lua, frontend.lua, entityscript.lua, components/health.lua, components/health_replica.lua, prefabs/player_classified.lua, prefabs/cactus.lua, components/combat.lua, components/hunger.lua, tuning.lua, constants.lua, screens/redux/pausescreen.lua, screens/redux/optionsscreen.lua, playerprofile.lua, easing.lua, widgets/screen.lua, widgets/menu.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 远端玩家自己的生命徽章怎样建立和刷新

## 快速判断

普通生存默认参数下，已入场的远端威尔逊在无生命惩罚、无减伤时满血采一株可采的普通仙人掌。若这次刺伤实际扣了 6 点，他自己的 HUD 生命徽章预期从满格降到 96%。平时先看红色填充，数字在徽章获焦或打开手柄物品栏时才按原版路径显示。排查旧值时，依次看主模拟生命、同一玩家的 `replica.health`、状态面板的事件与现有徽章。[[reference/components/health|生命结算]] · [刺伤入口](../../../../raw/current/scripts/prefabs/cactus.lua#L18-L27) · [伤害常量](../../../../raw/current/scripts/tuning.lua#L765-L768) · [显示更新](../../../../raw/current/scripts/widgets/badge.lua#L127-L151) · [数字焦点](../../../../raw/current/scripts/widgets/badge.lua#L100-L125) · [手柄物品栏](../../../../raw/current/scripts/screens/playerhud.lua#L1066-L1088)

徽章已创建但位置或大小异常时，先查 `heart` 相对状态面板的局部坐标，再沿父链找到负责右上锚点的 `side` 和接收 HUD 大小设置的 `tr_scale_root`。[徽章的父节点、局部坐标与缩放层](#徽章的父节点局部坐标与缩放层) · [改一次 HUD 大小验证响应](#改一次-hud-大小验证响应)

## 关键流程

### 创建徽章与首次读值

1. 普通入场时，玩家公共工厂监听 `setowner` 并接到 `OnSetOwner`。同版 Lua 中该事件名的字面命中均为监听，派发实现未定位。`inst == ThePlayer`、还没有 HUD 且并非无缝换角目标时，`ActivateHUD` 创建 `PlayerHud()`，推入屏幕栈，再调用 `SetMainCharacter(inst)`。后者把 HUD 存到该玩家的 `HUD` 字段，保存同一个 `owner` 并创建 `Controls`。远端客户端与监听主机都为各自的本机玩家走这一支。[事件监听](../../../../raw/current/scripts/prefabs/player_common.lua#L2480-L2484) · [本地身份与创建条件](../../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1057) · [推入屏幕栈](../../../../raw/current/scripts/prefabs/player_common.lua#L740-L750) · [绑定与创建 Controls](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936)
2. 非分屏的普通生存分支把 `StatusDisplays(self.owner)` 加到 `Controls.sidepanel`。`StatusDisplays` 保存该 `owner` 并创建子控件 `heart`。面板有 `owner.CreateHealthBadge` 时优先尝试该入口。普通威尔逊的角色初始化未设置该字段，因此走默认 `HealthBadge(owner, nil, "status_abigail")`。它派生自 `Badge`，心形图标 build 为 `status_health`。[Controls 的 owner](../../../../raw/current/scripts/widgets/controls.lua#L55-L60) · [状态面板挂载](../../../../raw/current/scripts/widgets/controls.lua#L201-L212) · [面板的 owner](../../../../raw/current/scripts/widgets/statusdisplays.lua#L286-L293) · [徽章创建](../../../../raw/current/scripts/widgets/statusdisplays.lua#L324-L333) · [心形外观](../../../../raw/current/scripts/widgets/healthbadge.lua#L12-L17) · [威尔逊共用初始化](../../../../raw/current/scripts/prefabs/wilson.lua#L68-L87) · [威尔逊主模拟初始化与工厂](../../../../raw/current/scripts/prefabs/wilson.lua#L145-L170)
3. 面板构造时安排零延时静态任务进入玩家模式。`OnSetPlayerMode` 尚未装 `onhealthdelta` 时，先监听该玩家的 `healthdelta`，随即主动读 `owner.replica.health:GetPercent()`。`SetHealthPercent` 再从同一 replica 读 `Max()` 与 `GetPenaltyPercent()` 交给 `heart:SetPercent`。任务直接使用已可读的值，例如 `144/150` 会设置 0.96 的填充比例与字符串 `144`。若任务前已有绘制，徽章沿用构造时启动的填充动画，数字默认隐藏，此时还未按玩家生命比例更新。[构造末段](../../../../raw/current/scripts/widgets/statusdisplays.lua#L391-L396) · [安排任务](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626) · [订阅后首读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L16-L28) · [取得上限和惩罚](../../../../raw/current/scripts/widgets/statusdisplays.lua#L629-L638) · [构造时的填充](../../../../raw/current/scripts/widgets/badge.lua#L49-L55) · [数字默认隐藏](../../../../raw/current/scripts/widgets/badge.lua#L100-L103)

`replica.health` 优先读实例的 `components.health`。独立客户端在已挂接 classified 时，从其 `currenthealth/maxhealth` 算比例，并分别读最大生命和惩罚。缺少权威组件和 classified 时，`GetPercent()`、`Max()`、`GetPenaltyPercent()` 分别回退到 `1`、`100`、`0`。遇到异常的满格或数字 `100`，先确认玩家模式任务已执行，再查 classified 的挂接与同步值。[远端载体挂接](../../../../raw/current/scripts/prefabs/player_classified.lua#L247-L255) · [读值分支](../../../../raw/current/scripts/components/health_replica.lua#L70-L117) · [载体字段初值](../../../../raw/current/scripts/prefabs/player_classified.lua#L1358-L1370)

### 已有徽章怎样收到下一次扣血

| 观察端 | 实际路径 |
|---|---|
| 远端受伤玩家自己的客户端 | 主模拟写 `currenthealth` 时，字段 setter 经 `replica.health:SetCurrent` 把向上取整后的整数写入该玩家的 classified。当前值、上限、惩罚和生命脉冲位共用 `healthdirty`。客户端该载体的 `OnHealthDirty` 读同步比例，在父玩家上派发本地 `healthdelta`。比例改变时，它比较缓存的旧比例，用变化方向和对应脉冲位推导 `overtime`。[[reference/prefabs/runtime-player-classified#生命值与脉冲|定向载体的生命字段与脉冲]] · [生命 setter](../../../../raw/current/scripts/components/health.lua#L18-L25) · [replica 写值](../../../../raw/current/scripts/components/health_replica.lua#L51-L61) · [取整](../../../../raw/current/scripts/prefabs/player_classified.lua#L11-L14) · [字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1358-L1367) · [远端监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1199-L1203) · [重发到玩家](../../../../raw/current/scripts/prefabs/player_classified.lua#L264-L290) |
| 监听主机自己的本地玩家 | 首读仍用同一 replica 接口，内部直接读权威 `health`。后续 `StatusDisplays` 收到 `health:DoDelta` 在该玩家身上直接发出的 `healthdelta`，其中比例和 `overtime` 来自结算，显示无需等远端 dirty 转发。本例扣血前后的生命值均为整数，两端读数一致。[权威读取分支](../../../../raw/current/scripts/components/health_replica.lua#L70-L117) · [权威比例](../../../../raw/current/scripts/components/health.lua#L478-L480) · [权威事件](../../../../raw/current/scripts/components/health.lua#L641-L643) · [载体两端接线](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1294) |

两端的 `StatusDisplays:HealthDelta` 都先用事件的 `data.newpercent` 更新已有徽章，再选择脉冲与声音。数字字符串取 `ceil(比例 × 最大生命)`。默认徽章的着色填充将 `1 - 比例` 传给 `status_meter` 的 `anim`，惩罚遮罩另用 `1 - 惩罚比例`。当惩罚未变、比例下降且 `overtime` 为 `nil` 或 `false`，默认分支调用 `PulseRed()` 播一次红色脉冲，再请求 `health_down` 音效。持续低血警告另由比例阈值控制，默认阈值为 0.33。[更新与反馈分支](../../../../raw/current/scripts/widgets/statusdisplays.lua#L629-L666) · [填充换算与数字计算](../../../../raw/current/scripts/widgets/badge.lua#L127-L151) · [惩罚遮罩](../../../../raw/current/scripts/widgets/healthbadge.lua#L371-L375) · [红脉冲](../../../../raw/current/scripts/widgets/badge.lua#L177-L188)

### 徽章的父节点、局部坐标与缩放层

沿用[创建徽章与首次读值](#创建徽章与首次读值)中的非分屏普通生存威尔逊。父链为 `PlayerHud → root → Controls → side → tr_scale_root → sidepanel → status → heart`。`AddChild` 同时登记 Lua 父节点、挂接实体。从 `ThePlayer.HUD.controls.status.heart` 用 `GetParent()` 逐层查。[HUD 根](../../../../raw/current/scripts/screens/playerhud.lua#L68-L76) · [挂载 Controls](../../../../raw/current/scripts/screens/playerhud.lua#L928-L936) · [查父节点](../../../../raw/current/scripts/widgets/widget.lua#L243-L245) · [建立父子关系](../../../../raw/current/scripts/widgets/widget.lua#L300-L309)

| 控件 | 原版布局设置 |
|---|---|
| `side` | 外层 Widget 设右锚 `ANCHOR_RIGHT`、上锚 `ANCHOR_TOP`，用 `SCALEMODE_PROPORTIONAL` 保持宽高比，自动放大上限为 `MAX_HUD_SCALE = 1.25`。[外层设置](../../../../raw/current/scripts/widgets/controls.lua#L524-L528) · [比例模式](../../../../raw/current/scripts/constants.lua#L83-L87) · [上限常量](../../../../raw/current/scripts/constants.lua#L42-L43) |
| `tr_scale_root` | `topright_root` 先存 `side`，再改指其子节点 `tr_scale_root`。`Controls` 构造时首次调用 `SetHUDSize()`，由 `TheFrontEnd:GetHUDScale()` 读取 `Profile:GetHUDSize()` 计算倍率，再对内层写三轴同值。[字段改指](../../../../raw/current/scripts/widgets/controls.lua#L554-L556) · [构造应用](../../../../raw/current/scripts/widgets/controls.lua#L417) · [读取并写入缩放](../../../../raw/current/scripts/widgets/controls.lua#L565-L570) · [倍率公式](../../../../raw/current/scripts/frontend.lua#L1239-L1252) · [读取档位](../../../../raw/current/scripts/playerprofile.lua#L569-L575) · [三轴封装](../../../../raw/current/scripts/widgets/widget.lua#L389-L395) |
| `sidepanel` → `status` → `heart` | 相对各自父节点依次为 `(-80, -60, 0)`、`(0, -110, 0)`、`(40, 20, 0)`。非分屏的 `column4` 为 `40`，默认 `Badge` 自身缩放初始为 `(1, 1, 1)`。[侧面板](../../../../raw/current/scripts/widgets/controls.lua#L133-L135) · [状态面板](../../../../raw/current/scripts/widgets/controls.lua#L201-L215) · [列坐标](../../../../raw/current/scripts/widgets/statusdisplays.lua#L295-L308) · [徽章位置](../../../../raw/current/scripts/widgets/statusdisplays.lua#L329-L333) · [初始缩放](../../../../raw/current/scripts/widgets/badge.lua#L6-L14) |

用 `GetPosition()` 查各层局部坐标。窗口位置还受祖先的锚点和缩放影响，可对照 `GetWorldPosition()` 和 `GetWorldScale()`。[读取变换](../../../../raw/current/scripts/widgets/widget.lua#L336-L350) · [锚点封装](../../../../raw/current/scripts/widgets/widget.lua#L416-L422)

## 典型接入

### 用一次仙人掌刺伤分段验收

选独立客户端的威尔逊，等入场、状态面板完成首读，确认无护甲、刺伤免疫、无敌、生命惩罚或其它伤害修正。在生命上限与当前值均为 150 时采一株可采的普通 `cactus`，隔离同时发生的生命事件。采集回调向采集者调用 `combat:GetAttacked`，本例的基础伤害为 `150 × 0.04 = 6`，正常结算到 `health:DoDelta` 时未带 `overtime`。[威尔逊基础上限](../../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2762) · [基础值](../../../../raw/current/scripts/tuning.lua#L37-L41) · [采集回调绑定](../../../../raw/current/scripts/prefabs/cactus.lua#L104-L110) · [刺伤条件](../../../../raw/current/scripts/prefabs/cactus.lua#L18-L27) · [刺伤常量](../../../../raw/current/scripts/tuning.lua#L765-L768) · [伤害传入生命组件](../../../../raw/current/scripts/components/combat.lua#L644-L678)

| 检查位置 | 受伤前 → 受伤后（源码预期） |
|---|---|
| 主模拟 `health` 与远端该玩家的 `replica.health` | 当前值 `150 → 144`，上限 `150 → 150`。同步整数同为 `150 → 144`，远端比例 `1 → 0.96`。 |
| 现有徽章 `heart` | 红色填充从满格降到 96%，`anim` 进度参数 `0 → 0.04`。惩罚遮罩保持原样，比例仍在低血警告阈值以上。远端处理 `healthdirty` 时，若旧比例仍为 `1` 且读到这次受击的向下脉冲位，另预期一次红闪和 `health_down` 音效。[主模拟写脉冲位](../../../../raw/current/scripts/prefabs/player_classified.lua#L37-L50) · [客户端判定](../../../../raw/current/scripts/prefabs/player_classified.lua#L279-L290) |
| 徽章的 `num` | 字符串已写成 `150 → 144`，按获焦或手柄显示条件观察可见文字。 |

鼠标模式下，前端追踪鼠标并更新命中控件的焦点。命中徽章或使焦点传到徽章时，`HealthBadge` 调用 `Badge:OnGainFocus` 显示 `num`，离焦时隐藏。手柄模式下，打开和关闭手柄物品栏分别走 `ShowStatusNumbers` 与 `HideStatusNumbers`。验收屏幕文字前确认 HUD 可见并满足对应显示条件。[鼠标焦点更新](../../../../raw/current/scripts/frontend.lua#L931-L944) · [父控件焦点](../../../../raw/current/scripts/widgets/widget.lua#L632-L679) · [HealthBadge 焦点回调](../../../../raw/current/scripts/widgets/healthbadge.lua#L357-L367) · [初始隐藏和焦点回调](../../../../raw/current/scripts/widgets/badge.lua#L100-L125) · [手柄物品栏开关](../../../../raw/current/scripts/screens/playerhud.lua#L1066-L1091) · [Controls 转发显示](../../../../raw/current/scripts/widgets/controls.lua#L435-L442) · [Controls 转发隐藏](../../../../raw/current/scripts/widgets/controls.lua#L479-L486) · [面板显示／隐藏数字](../../../../raw/current/scripts/widgets/statusdisplays.lua#L426-L448)

### 改一次 HUD 大小验证响应

PC 固定 `TheSim:GetScreenSize()` 为 `1920 × 1080`。在暂停菜单「设置」把 `HUD大小` 从 `5` 改到 `10`，先[写 `working.hudSize`](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1752-L1758)。单改此项时，[图形改动判定](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L835-L839)为假，[应用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L653-L660)走普通确认。[接受](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L690-L701)后经 [`Profile:SetHUDSize`](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L737-L749) 写入[本机设置](../../../../raw/current/scripts/playerprofile.lua#L561-L567)，再退出暂停。[[reference/api/ui/add-class-post-construct#给本地游戏内暂停菜单的选项加可见标记|暂停菜单]] · [设置按钮](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L96-L105) · [菜单译名](../../../../raw/current/scripts/languages/chinese_s.po#L441370-L441372) · [档位译名](../../../../raw/current/scripts/languages/chinese_s.po#L440220-L440222)

暂停界面的默认焦点是菜单。菜单项首次获焦，若焦点经尚未获焦的 `PauseScreen` 传到两屏共用的 `screenroot`，父控件就会清除已获焦的同级 HUD。[挂入共同父层](../../../../raw/current/scripts/frontend.lua#L982-L1002) · [暂停界面激活](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L253-L257) · [菜单设为默认焦点](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L142-L148) · [基类设置焦点](../../../../raw/current/scripts/widgets/screen.lua#L28-L43) · [菜单项获焦](../../../../raw/current/scripts/widgets/menu.lua#L74-L85) · [清除与向上传播](../../../../raw/current/scripts/widgets/widget.lua#L615-L680)

退出暂停后，前端移除暂停屏幕并对栈顶 HUD 调用 `SetFocus()`。若 HUD 的 `focus` 由假变真，`OnGainFocus` 会在 `controls` 已存在时调用 `Controls:SetHUDSize()`。标记已为真时跳过回调。若 `Controls:OnUpdate()` 检测到窗口尺寸变化，也会独立重算。[退出暂停](../../../../raw/current/scripts/screens/redux/pausescreen.lua#L196-L202) · [移除暂停屏幕](../../../../raw/current/scripts/frontend.lua#L1105-L1118) · [请求栈顶焦点](../../../../raw/current/scripts/frontend.lua#L1132-L1135) · [获焦重算](../../../../raw/current/scripts/screens/playerhud.lua#L290-L297) · [尺寸检测](../../../../raw/current/scripts/widgets/controls.lua#L607-L620)

此例分辨率修正因子为 `1`，重算后内层三轴倍率预期从 `0.925` 变成 `1.1`。可对照现有 `heart` 的显示尺寸和相对右上锚点的偏移，局部坐标仍为 `(40, 20, 0)`。[线性插值](../../../../raw/current/scripts/easing.lua#L40-L42)

## 常见陷阱与限制

- **读数已刷新却没有红闪。** 可用原版饥饿扣血对照。饥饿组件在饥饿值耗尽后按持续伤害调用 `health:DoDelta`，其第二个参数为 `true`。若惩罚未变、远端读数确实下降，且这次下降未混入其他扣血留下的脉冲位，`HealthDelta` 会更新填充与数字字符串，持续扣血分支会跳过红脉冲和 `health_down`。验收时可分别检查比例与短时反馈。[饥饿扣血](../../../../raw/current/scripts/components/hunger.lua#L153-L160) · [主模拟脉冲条件](../../../../raw/current/scripts/prefabs/player_classified.lua#L37-L50) · [远端恢复持续标记](../../../../raw/current/scripts/prefabs/player_classified.lua#L279-L290) · [先刷新、再判反馈](../../../../raw/current/scripts/widgets/statusdisplays.lua#L641-L666)
- **整套 HUD 看不到。** `PlayerHud:Hide()` 隐藏 `root`，子控件的有效可见性取决于祖先；已登记的玩家事件仍可更新隐藏控件。先区分 `heart:IsVisible()` 为假，还是只有 `num` 为隐藏状态。若 HUD 可见且远端 replica 已读到 0.96，徽章仍停在满格，再核对同一玩家上的本地 `healthdelta` 是否送到该面板以及其中的 `newpercent`。[HUD 显隐](../../../../raw/current/scripts/screens/playerhud.lua#L350-L363) · [祖先与显隐](../../../../raw/current/scripts/widgets/widget.lua#L101-L103) · [隐藏实现](../../../../raw/current/scripts/widgets/widget.lua#L311-L322) · [回调派发](../../../../raw/current/scripts/entityscript.lua#L1312-L1327) · [订阅与更新](../../../../raw/current/scripts/widgets/statusdisplays.lua#L24-L28)

玩家变鬼再复活时，见 [[reference/mechanisms/ui/ghost-status-displays|状态面板怎样接续]]。

## 验证记录

- 2026-12-07 按 Steam build `26797476` 核对非分屏、普通存活威尔逊的本地 HUD 归属、徽章首读、两端事件来源、仙人掌刺伤读数、数字显示条件及持续扣血对照。
- 同版核对生命徽章父链、锚点和局部坐标，以及构造、HUD 获焦、窗口尺寸变化对设置倍率的应用。
- 未运行游戏。扣血与设置变化为源码预期。未实测首绘、首包与玩家模式任务的先后，也未实测回栈顶后的获焦与缩放时序及窗口像素。未覆盖分屏、特殊模式、角色自定义徽章或复活时的状态切换。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。
