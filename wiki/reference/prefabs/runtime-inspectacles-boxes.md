---
title: "检查专用镜的藏物箱与高级藏物箱"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查检查专用镜怎样创建藏物箱，谁能看见投影，激活后由谁判定解题，以及两种箱子如何生成和抛出奖励。"
aliases: ["inspectaclesbox", "inspectaclesbox2", "藏物箱", "高级藏物箱", "检查专用镜藏物箱", "勘探器具补给箱", "藏物箱投影", "薇诺娜解谜掉落"]
tags: [prefab, loot, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/inspectaclesbox.lua", "prefablist.lua", "prefabs/winona.lua", "prefabs/hats.lua", "components/inspectaclesparticipant.lua", "components/playervision.lua", "components/activatable.lua", "components/useableitem.lua", "components/projectedeffects.lua", "components/lootdropper.lua", "prefabs/winona_holoitems.lua", "componentactions.lua", "actions.lua", "componentutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 检查专用镜的藏物箱与高级藏物箱

## 快速判断

- **职责与适用。** 薇诺娜的 `inspectaclesparticipant` 在主模拟创建藏物箱或高级藏物箱，箱体是给当前观测者的 `CLASSIFIED` 交互与奖励载体。可见模型由收到投影状态的一端本地构造。[生成与观察者](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L283-L315) · [箱体与本地模型](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L136-L157)
- **优先使用。** 查检查专用镜摘戴后的可见与清理，看[观测者与本地投影](#观测者与本地投影)；查点击箱子时的解题和奖励，看[激活和结算](#激活和结算)。
- **重要副作用。** 进入奖励序列会先在主模拟生成全部物品并暂放到场景之外，移除箱体的激活组件，随后按时逐件抛出；此时关闭视觉不会终止该序列。[关投影处理](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L262-L286) · [预生成和回场](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L328-L390)
- **修改边界。** 箱体负责投影、激活转发与发奖。参与组件持有本轮题目、点位、升级标志、分片、隐藏和冷却数据。检查专用镜的角色装备资格、通用控制器交互和技能树进度另待核验。[参与组件存读](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L456-L491)

## 注册与构造

加载文件为 `prefabs/inspectaclesbox.lua`。`INSPECTACLESBOX`、`INSPECTACLESBOX2` 和 `INSPECTACLESHAT` 的实际简中译文分别为“藏物箱”“高级藏物箱”和“检查专用镜”。[加载清单](../../../raw/current/scripts/prefablist.lua#L598) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L346890-L346902)

| 注册名 | 工厂与变体 | 差异与证据 |
|---|---|---|
| `inspectaclesbox` 藏物箱 | `fn1` → `commonfn("inspectaclesbox")` | 主模拟挂对应的共享几率表及 `OnLootSetup`；普通箱的偏向表为空。使用 `inspectaclesbox` bank 和 build。[配置](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L12-L20) · [偏向表](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L80-L92) · [注册](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L445-L472) |
| `inspectaclesbox2` 高级藏物箱 | `fn2` → `commonfn("inspectaclesbox2_build")` | 共用 `inspectaclesbox` bank，换 `inspectaclesbox2_build`。主模拟用高级几率表和 `OnLootSetup2`，额外查两种配方的学习情况。[资源](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L1-L10) · [配置](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L21-L28) · [偏向表](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L86-L92) · [注册](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L458-L472) |

共同工厂先建立 Transform／Network，同步 `_isprojected`、`_animstate` 和 `_chuffsnd`。`SetPristine()` 后远程客户端接 dirty／音效事件；主模拟装 `inspectable`、`lootdropper`、`activatable` 和箱体方法，默认 `SetClassifiedTarget(inst)`，且 `persists=false`。[共同工厂](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L398-L443) · [本地模型 bank／build](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L107-L131)

## 生成、观测和奖励

### 生成与归属

1. 薇诺娜公共初始化挂 `inspectaclesparticipant`；检查专用镜装备时排任务调用 `CreateNewAndOrShowCurrentGame`。创建入口限制主模拟、无冷却和非洞穴；没有题目时选题、搜索落点并保存整数坐标。初创局时只有 `winona_wagstaff_2` 激活才做箱子升级幸运判定，基础概率 `0.25`；生成箱子读取已记的 `upgraded`，存读档也保留这项。[宿主](../../../raw/current/scripts/prefabs/winona.lua#L170-L186) · [装备和任务](../../../raw/current/scripts/prefabs/hats.lua#L4908-L4963) · [创建门禁与升级](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L318-L344) · [基础值](../../../raw/current/scripts/tuning.lua#L7252) · [幸运判定](../../../raw/current/scripts/componentutil.lua#L2237-L2247) · [升级存读](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L456-L491)
2. `UpdateBox` 仅在主模拟缺箱时调用 `CreateBox`，例如开始／显示本轮题、信号脉冲和发奖。箱子以记下的点位为基准，周围有指定阻挡物时最多尝试 10 次小范围随机移动，再使用最后位置；免解谜局调用 `SetRepaired()` 置已修复待机。参与组件存 `self.box`，调用 `SetViewingOwner(self.inst)` 并接双向移除监听，箱子移除清组件引用，玩家移除则由箱子排零延时移除。[信号回调](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L151-L162) · [选址与接线](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L280-L315) · [复建与发奖](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L341-L374) · [已修复状态](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L393-L396)

### 观测者与本地投影

- **联网目标。** `SetViewingOwner(owner)` 先把箱体的 classified 目标设为该玩家，传 `nil` 时改定向自身；摘掉旧观测者的 `inspectaclesvision` 监听，再记新观测者并接新监听。随后查询新目标的 `playervision:HasInspectaclesVision()`，后续读视觉事件的 `data.enabled`。该视觉值可来自已装备的 `inspectaclesvision` 标签物品或强制开关。[目标与监听](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L288-L307) · [装备视觉](../../../raw/current/scripts/components/playervision.lua#L68-L73) · [当前值](../../../raw/current/scripts/components/playervision.lua#L159-L161) · [强制视觉](../../../raw/current/scripts/components/playervision.lua#L315-L322)
- **本地显示与交互。** 客户端读 `isprojecteddirty`／`animstatedirty`，播放版本对应的 build 及状态动画，并读抛货音效事件。主模拟端给有 HUD 的当前观测者直接调用表现回调，支持房主画面；专用服务器路径不为远程观察者造本地模型。投影建立的非联网 `_anim` 父挂在箱体上，设置 `client_forward_target=箱体`，同时登记 `highlightchildren`。[本地子体](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L107-L143) · [动画读取](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L160-L221) · [视觉写读](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L225-L286) · [远程事件](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L398-L424)
- **撤投影。** 主模拟只允许两种 idle 状态关闭投影；从开变关时给箱体 `NOCLICK` 并排 0.5 秒移除。对应本地逻辑清高亮、鼠标转发和全息循环声，把子模型解绑、原地淡出，由 `projectedeffects` 完成时回调删除。开箱后段也会主动走这条本地清理，`open_pst` 将淡出设为 1.5 秒；主模拟 `open_pst` 给箱体排 0.5 秒移除，两条处理各自计时。[本地拆除](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L124-L157) · [开箱尾段](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L202-L244) · [撤投影门禁](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L262-L286) · [淡出结束](../../../raw/current/scripts/components/projectedeffects.lua#L76-L102)

### 激活和结算

1. **箱体转发到眼镜。** `activatable` 设 `quickaction`；交互候选检查 `inactive` 等标签，主模拟 `ACTIVATE` 到组件。箱体回调重新设 `inactive=true`，遍历操作者库存，命中**已装备**、有 `inspectaclesvision` 标签并挂 `useableitem` 的物品后尝试 `StartUsingItem()`。有任一成功时返回成功；箱体回调本身没有比对操作者与 `_inspectaclesowner`。原版眼镜的 `onuse` 再查所有者、其参与组件、对眼镜的可见性和距离。默认水平距离须严格小于 4 世界单位。已有箱体时以它当前的世界坐标为准，箱体生成时可能因避障偏离题点。缺箱时才读记录的题点坐标或客户端题点坐标。[交互候选](../../../raw/current/scripts/componentactions.lua#L142-L156) · [主模拟动作](../../../raw/current/scripts/actions.lua#L3096-L3108) · [箱体回调](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L309-L322) · [激活器](../../../raw/current/scripts/components/activatable.lua#L48-L69) · [物品使用转发](../../../raw/current/scripts/components/useableitem.lua#L37-L47) · [眼镜门禁](../../../raw/current/scripts/prefabs/hats.lua#L5004-L5028) · [接线](../../../raw/current/scripts/prefabs/hats.lua#L5070-L5076) · [距离](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L164-L181) · [箱体位置偏移](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L289-L305)
2. **完成本轮才发奖。** 免解谜局直接由眼镜通知 `FinishCurrentGame()`；其余进入 `inspectacles_open` 并打开 `POPUPS.INSPECTACLES`。参与组件处理该弹窗关闭消息时以 `solution == 0` 为当前服务端判定；结算函数仍要检查题目存在、未隐藏、同分片且为主模拟，之后才让箱子 `DoLootPinata`，清本轮题目并开始冷却。[眼镜分流](../../../raw/current/scripts/prefabs/hats.lua#L5004-L5028) · [关闭消息](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L57-L64) · [判定](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L122-L131) · [结算门禁](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L221-L223) · [结算顺序](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L346-L374)
3. **先生成、后抛出。** 箱体在原坐标生成所有掉落并 `RemoveFromScene()`；有 `SetItemClassifiedOwner` 的产物才被传入玩家观察者。移除 `activatable` 后，已修复箱直接进 `open_pre`，其余先播 37 帧 `repair`；`open_pre` 24 帧后进 `open_loop`，每 0.25 秒让一件有效物品回场，从 `y=1.5` 世界单位的发射点抛出并推音效。列表走完撤任务、清状态再关箱。[预生成](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L364-L390) · [发放序列](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L324-L362) · [高度常量](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L94) · [全息产物的目标写入](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L80-L92)

### 两种箱子的奖励表

| 奖励分支 | 藏物箱 | 高级藏物箱 |
|---|---|---|
| 共有材料 | `wagpunk_bits` 和 `transistor` 各有 0.75、0.5 两个独立表项。 | 对应两个表项为 1、0.75。 |
| 专属基础奖励 | `winona_machineparts_1`（小玩意，1、0.5）和 `winona_recipescanner`（校准观察机，1）。 | `winona_machineparts_2`（小机械，1、0.5）。 |
| 按配方偏向的奖励 | 普通箱偏向表为空。 | 观测者有 `builder` 时，从未学会的 `winona_teleport_pad_item`、`winona_telebrella` 对应产物中抽一件。两配方全会时尝试 `PickRandomLoot()`，此箱工厂没有配置随机表，原版这一路可返回空。 |

固定表项由 `GenerateLoot()` 逐项加入或以 `GetChance()` 抽取；`1` 直接加入，低于 `1` 的表项只有在掉落器找到有效击杀者／最后工作者时才经掉落幸运修正。箱体默认工厂无 `health`、`workable`，升级箱的 `TryLuckRoll` 则单独使用参加者。[两张奖励表](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L12-L28) · [偏向逻辑](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L51-L92) · [随机表默认和读取](../../../raw/current/scripts/components/lootdropper.lua#L1-L19) · [随机抽取](../../../raw/current/scripts/components/lootdropper.lua#L87-L112) · [基础表及幸运对象](../../../raw/current/scripts/components/lootdropper.lua#L163-L238) · [奖品译名](../../../raw/current/scripts/languages/chinese_s.po#L354880-L354892) · [[reference/prefabs/monkey-holo#使用与状态门禁|全息奖励的使用与可见性]]

## 关联机制导航

| 类型／对象 | 箱体的接入 | 入口 |
|---|---|---|
| 组件 `inspectaclesparticipant`／`playervision` | 参与组件决定题与箱、持有状态以及读档后的重建；视觉组件提供初始观测开关和变化事件。 | [[reference/components/inspectaclesparticipant#关键接口|勘探参与组件]] · [宿主账本](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L283-L315) · [视觉订阅](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L288-L307) |
| 组件 `inspectable`／`activatable`／`lootdropper` | 主模拟箱体内检视、转发激活和按变体发奖；进入开奖便撤 `activatable`。 | [主模拟挂载](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L426-L466) · [动态移除](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L364-L391) |
| 组件 `projectedeffects` | 仅本地 `_anim` 子体挂载，经状态动画和视觉事件构造、锁退或淡出；退出时自行消亡。 | [[reference/components/projectedeffects#关键接口|投影表现组件]] · [本地挂载](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L107-L157) |
| 同步 `CLASSIFIED`／`_isprojected`／`_animstate`／`_chuffsnd` | 网络箱体负责定向、投影开关、动画状态和发放音效；本地可见子体持有交互转发及高亮登记。 | [公共构造及远端消费](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L398-L443) · [本地接线](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L136-L157) |
| 关联 prefab `inspectacleshat`／`winona_holoitems` 的奖品 | 前者接管操作与解谜入口；部分奖品接收独立的 `SetItemClassifiedOwner` 并处理自身掉落表现。 | [眼镜使用](../../../raw/current/scripts/prefabs/hats.lua#L5004-L5028) · [奖品写入](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L376-L383) · [[reference/prefabs/monkey-holo#使用与状态门禁|全息物品]] |

## 常见陷阱与限制

- 存读档从参与组件复原题目和升级标记，再由创建入口补箱；箱体自己为临时实体。抛货序列一次预生成实体，后续使用临时数组的索引逐件恢复。跨保存／断线时掉落回场、客户端晚加入和异常移除时的投影片寿命仍待游戏实测。[参与组件存读](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L456-L491) · [箱体临时性](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L426-L442) · [掉落数组](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L328-L390)

## 验证记录

- 源码审阅。2026-11-29，Steam buildid 26797476。核对两种箱子的注册、名称、工厂、参与组件生成和清理、本地投影、眼镜局部激活门禁、结果回调及掉落。角色公共控制、玩家预测、技能树完整前置、解谜界面内部与跨端异常退场待核。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
