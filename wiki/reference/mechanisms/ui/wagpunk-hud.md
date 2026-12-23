---
title: W.A.R.B.I.S.头戴齿轮的目标与距离显示
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 排查瓦器头盔 HUD 有边框却没目标、距离环变化和卸帽后更新残留，区分佩戴、目标与阶段通知。
aliases: [瓦器头盔 HUD, 头戴齿轮距离环, 卸帽后仍在更新, WagpunkUI, wagpunkui_targetupdate, wagpunk_changelevel, crosshairDist]
tags: [mechanism, ui, event, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [screens/playerhud.lua, widgets/wagpunkui.lua, widgets/wagpunkui_overlay.lua, widgets/wagpunkui_crosshair.lua, widgets/wagpunkui_distmeter.lua, widgets/widget.lua, prefabs/hats.lua, prefabs/hud.lua, components/targettracker.lua, componentutil.lua, entityscript.lua, update.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# W.A.R.B.I.S.头戴齿轮的目标与距离显示

## 快速判断

- 本地玩家 HUD 在 `overlayroot` 的 `InkOver` 后、`DroneZapOver` 前构造 `WagpunkUI(owner)`，字段拼作 `HUD.Wagpunkui`。`wagpunkhat` 的简中名是 [W.A.R.B.I.S.头戴齿轮](../../../../raw/current/scripts/languages/chinese_s.po#L354250-L354252)。控件在装备前即可存在，初始五个动画子控件都隐藏。[挂载](../../../../raw/current/scripts/screens/playerhud.lua#L205-L208) · [初始状态](../../../../raw/current/scripts/widgets/wagpunkui.lua#L8-L51)
- 有边框却无目标，先查 `wagpunkui_worn` 和 `wagpunkui_targetupdate` 各自是否到达。`SetHat` 只存帽子并启动边框，`SetTarget` 收到非空目标才向玩家登记更新。[监听与目标](../../../../raw/current/scripts/widgets/wagpunkui.lua#L53-L91) · [佩戴](../../../../raw/current/scripts/widgets/wagpunkui.lua#L113-L117)
- 换帽时要分别看画面清空与更新注销。`HatRemoved` 以帽子实例判等，`SetTarget(nil)` 才调用玩家的 `StopUpdatingComponent`。[卸帽](../../../../raw/current/scripts/widgets/wagpunkui.lua#L120-L141) · [失去目标](../../../../raw/current/scripts/widgets/wagpunkui.lua#L86-L90)

## 关键流程

### 帽子和目标分别怎样到达 UI

`MakeHat("wagpunk")` 走 `fns.wagpunk`。帽子在主模拟分支之前建立 `_wearer`、`_target` 与 `_synch`。非专服监听前两项的 dirty，`OnSynchDirty` 的监听延至零延时任务安装。主模拟再建 classified、追踪组件并设置穿脱回调。追查画面信号应从这些字段和帽子 FX 入手。装备属性另见 [[reference/prefabs/hats-armor|防护帽]]。[注册](../../../../raw/current/scripts/prefabs/hats.lua#L8373) · [选厂](../../../../raw/current/scripts/prefabs/hats.lua#L7210-L7213) · [构造与分端](../../../../raw/current/scripts/prefabs/hats.lua#L4615-L4655)

| 通知 | 来源及条件 | 控件响应 |
|---|---|---|
| `wagpunkui_worn` / `wagpunkui_removed` | 装备时把 FX 挂到 owner，写阶段 1，再设 `_wearer`。佩戴者 dirty 回调在值等于 `ThePlayer` 时通知佩戴，否则本地玩家存在时向其发移除，参数均为帽子。[装备](../../../../raw/current/scripts/prefabs/hats.lua#L4464-L4473) · [分发](../../../../raw/current/scripts/prefabs/hats.lua#L4567-L4572) | 佩戴播 `hud_0_to_1` 接 `hud1`，不在此补读目标或赋 `self.level`。普通 `equip`、`unequip` 仅在已有帽子失效或其佩戴者不再是本地玩家时补做移除。[控件](../../../../raw/current/scripts/widgets/wagpunkui.lua#L101-L117) |
| `wagpunkui_targetupdate` | 追踪开始、结束分别写 `_target` 和 nil。dirty 回调先要求 `_wearer:value() == ThePlayer`。空目标直接发清除。非空还需物品副本判定由佩戴者持有，并满足以下任一条件（带 `broken` 标签或装备副本判定已装备）。[追踪事件](../../../../raw/current/scripts/components/targettracker.lua#L86-L108) · [写值与分发](../../../../raw/current/scripts/prefabs/hats.lua#L4545-L4564) | 载荷是目标本身或 nil，不带帽子。非空时分别排入距离环和目标环的开场、后续动画。清目标时隐藏独立距离表，两环播收尾。监听 `crosshair.inst` 的 `animover` 时检查的是 `crosshairDist` 是否在 `distance_meter_pst`，命中才一并隐藏。[动画回调](../../../../raw/current/scripts/widgets/wagpunkui.lua#L42-L47) · [更新入口](../../../../raw/current/scripts/widgets/wagpunkui.lua#L75-L91) |
| `wagpunk_changelevel` | `wagpunkhat_fx` 的 `level` 变化触发非专服监听，FX 有实体父节点时向它发 `{level = …}`。[FX 注册](../../../../raw/current/scripts/prefabs/hats.lua#L8428-L8430) · [通知](../../../../raw/current/scripts/prefabs/hats.lua#L7376-L7386) | `ChangeLevel` 上升时按新等级选动画。其余情况按旧等级 2–5 回落到 `hud1`，末尾记录传入等级。不要把动画名当作当前追踪结果。[等级消费](../../../../raw/current/scripts/widgets/wagpunkui.lua#L144-L193) |
| `wagpunkui_synch` | 追踪暂停回调推 `_synch`，dirty 时向当前佩戴者传帽子。[暂停回调](../../../../raw/current/scripts/components/targettracker.lua#L127-L132) · [触发](../../../../raw/current/scripts/prefabs/hats.lua#L4523-L4525) · [转发](../../../../raw/current/scripts/prefabs/hats.lua#L4602-L4605) · [回调接线](../../../../raw/current/scripts/prefabs/hats.lua#L4638-L4643) | 同帽才播 `wagpunk_sync`，自身 `animover` 且仍在该动画时隐藏。[判等](../../../../raw/current/scripts/widgets/wagpunkui.lua#L94-L98) · [收尾](../../../../raw/current/scripts/widgets/wagpunkui.lua#L31-L40) |

### 距离环如何更新

三个子模块都返回 `UIAnim` 子类，关闭点击和暂停时动画。`overlay` 用固定屏幕缩放的 [wagpunk_over](../../../../raw/current/scripts/widgets/wagpunkui_overlay.lua#L5-L18)。`crosshair`、`crosshairDist`、`synch` 是同一[目标动画类](../../../../raw/current/scripts/widgets/wagpunkui_crosshair.lua#L5-L18)的三个实例。另建的 [distmeter](../../../../raw/current/scripts/widgets/wagpunkui_distmeter.lua#L5-L18) 虽也用 `wagstaff_armor_target`，构造后隐藏。两套动画包见 [HUD 资源声明](../../../../raw/current/scripts/prefabs/hud.lua#L150-L151)。这条显示路径由玩家事件和更新驱动，基类控制输入按焦点转发。[装配](../../../../raw/current/scripts/widgets/wagpunkui.lua#L19-L51) · [Widget 输入](../../../../raw/current/scripts/widgets/widget.lua#L124-L137)

1. `owner:StartUpdatingComponent(self)` 把 UI 对象登记在玩家更新表，模拟更新遍历未标停的项调用 `OnUpdate(dt)`。[登记](../../../../raw/current/scripts/entityscript.lua#L439-L468) · [派发与延迟移除](../../../../raw/current/scripts/update.lua#L257-L281)
2. 目标存在且有效、帽子非空时，以目标 `(x, 0, z)` 投影到屏幕，减去半屏宽高，纵向再减 60，将两个环移到同一位置并显示。距离变大或变小的提示音按前次距离与冷却计时判定。[投影与音效](../../../../raw/current/scripts/widgets/wagpunkui.lua#L196-L226) · [定位与显示](../../../../raw/current/scripts/widgets/wagpunkui.lua#L228-L238)
3. 当 `crosshairDist` 正在播放 `distance_meter` 时，按 `clamp(玩家到目标的距离平方 / 范围平方, 0, 1)` 设置进度。因此距离为范围一半时传入 0.25。范围由 `GetArmorWagpunkRange` 计算，除基础值外，还检查模块计数接口、领队或本人技能和雷达模块数。[计算](../../../../raw/current/scripts/widgets/wagpunkui.lua#L203-L205) · [取范围](../../../../raw/current/scripts/componentutil.lua#L2367-L2379) · [写动画进度](../../../../raw/current/scripts/widgets/wagpunkui.lua#L228-L230)

## 典型接入

### 出现阶段变化却没有目标环

在主模拟的 `wagpunk_OnAttack` 检查当前候选。自身、重复待定或已经追踪的目标会提前返回。换到有效新目标时可先把 FX 等级改为 2，再安排 2 秒后的 `SetNewTarget`。届时还要复查 owner、装备组件、目标有效性和存活生命组件，失败会尝试将 FX 退回 1 并返回。成功则检查追踪组件和当前目标，再看开始追踪事件有没有写入网络字段。[筛选与延时](../../../../raw/current/scripts/prefabs/hats.lua#L4339-L4375) · [复查](../../../../raw/current/scripts/prefabs/hats.lua#L4291-L4319)

若是穿帽时继承身体装备的现有目标，追踪器已有计时与目标即可走复制和暂停路径，不要以攻击定时器作为唯一断点。客户端再查上表的佩戴者条件和两个环的 `Show`，修改 `distmeter` 不会替换 `crosshairDist`。[装备复制入口](../../../../raw/current/scripts/prefabs/hats.lua#L4450-L4458) · [复制条件](../../../../raw/current/scripts/components/targettracker.lua#L71-L81)

## 常见陷阱与限制

- **退出显示和停止计算分开核对。** 主模拟卸帽先撤攻击监听、取消候选任务、停止追踪，移除 FX 后才清佩戴者。此写值顺序不能证明远端 dirty 的到达次序。若处理目标清除时佩戴者已变，可能过不了本地玩家检查。`HatRemoved` 匹配后清帽、目标和等级并隐藏四个动画，未自行停玩家更新。仍在更新时，无效分支会隐藏两环和独立表、清距离与音效计时。该分支也没有申请停更。[卸帽顺序](../../../../raw/current/scripts/prefabs/hats.lua#L4485-L4520) · [佩戴者检查](../../../../raw/current/scripts/prefabs/hats.lua#L4553-L4564) · [清字段](../../../../raw/current/scripts/widgets/wagpunkui.lua#L120-L141) · [无效分支](../../../../raw/current/scripts/widgets/wagpunkui.lua#L241-L248)
- **同一玩家上重建控件时注意旧回调。** 七条玩家监听的监听者和事件源都是 `owner`。`Widget:Kill` 停的是前端控件更新，移除的是控件自己的 `inst`。若玩家仍在，不能依靠此操作解除玩家自监听或玩家更新表中的旧对象。自定义替换应保存回调并在拆除时对同一监听者和来源撤销，另向 owner 申请停止更新。[监听登记](../../../../raw/current/scripts/widgets/wagpunkui.lua#L53-L72) · [事件双向登记](../../../../raw/current/scripts/entityscript.lua#L1214-L1229) · [控件销毁](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) · [前端更新](../../../../raw/current/scripts/widgets/widget.lua#L485-L491) · [撤销回调](../../../../raw/current/scripts/entityscript.lua#L1249-L1255) · [清事件范围](../../../../raw/current/scripts/entityscript.lua#L1258-L1284) · [停更](../../../../raw/current/scripts/entityscript.lua#L475-L483)

## 验证记录

- 2026-12-12，Steam build 26797476。核对装备、目标与 FX 通知、显示层选择、进度计算和卸帽清理。
- 未覆盖引擎网络事件时序、资源实际加载及所有套装组合。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/hud-and-widgets-index|制作、状态与画面叠层]]。
