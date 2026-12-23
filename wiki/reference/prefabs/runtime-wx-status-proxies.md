---
title: "WX-78 的技能冷却、定向状态与暗影燃料效果"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查 WX-78 技能冷却的定向同步、备份底盘代理如何随首位打开者和最后一次关闭改目标，以及暗影燃料满充能何时退出。"
aliases: ["wx78_abilitycooldown", "wx78_classified", "wx78_shadow_fuel_debuff", "WX-78 技能冷却实体", "WX-78 定向状态", "底盘模块状态同步", "暗影燃料满充能", "shadow_energy"]
tags: [prefab, energy, network, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_abilitycooldown.lua", "prefabs/wx78_classified.lua", "prefabs/wx78_shadow_fuel_debuff.lua", "prefabs/wx78.lua", "prefabs/wx78_backupbody.lua", "prefabs/wx78_possessedbody.lua", "prefabs/wx78_common.lua", "prefabs/nightmarefuel.lua", "prefabs/horrorfuel.lua", "components/wx78_abilitycooldowns.lua", "components/upgrademoduleowner.lua", "components/wx78_shield.lua", "components/container.lua", "components/linkeditem.lua", "components/linkeditemmanager.lua", "components/debuffable.lua", "components/debuff.lua", "components/wisecracker.lua", "widgets/upgrademodulesdisplay.lua", "widgets/statusdisplays.lua", "stategraphs/SGwx78_common.lua", "actions.lua", "containers.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# WX-78 的技能冷却、定向状态与暗影燃料效果

## 快速判断

- `wx78_abilitycooldown` 按技能键建定向联网实体，WX-78 本地组件登记后供面板读取进度。`wx78_classified` 承载模块、电量、护盾和制作名额等状态。备份底盘代理定向给首位打开容器者，容器全部关闭后收回到底盘。 [冷却创建](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L51-L66) [整组状态](../../../raw/current/scripts/prefabs/wx78_classified.lua#L486-L539) [底盘重定向](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L589-L609) [首开回调](../../../raw/current/scripts/components/container.lua#L656-L659) [关闭回调](../../../raw/current/scripts/components/container.lua#L711-L712)
- `wx78_shadow_fuel_debuff` 在主模拟临时覆盖模块电量读取，经 `shadow_energy` 冷却单独传递倒计时。改时长要同时考虑效果 Timer 与 HUD 冷却。 [附加和续时](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L11-L42) [HUD 进度](../../../raw/current/scripts/widgets/upgrademodulesdisplay.lua#L654-L661)

## 注册与构造

| 注册名 | 工厂与端分界 | 直接组件与证据 |
|---|---|---|
| `wx78_abilitycooldown` | 隐藏的 `CLASSIFIED` 联网实体。主模拟额外加 `Transform` 以跟随父实体睡眠状态，提供初始化、重启与 `LongUpdate`，且 `persists = false`。客户端监听 `namedirty`、`pctdirty`。 | 两端都装 `updatelooper` 执行墙钟更新。 [构造及注册](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L76-L126) |
| `wx78_classified` | 隐藏的 `CLASSIFIED` 联网实体，两端建 `Transform`、网络字段及共用读取方法。静态零延迟任务等待初值反序列化后再接监听，客户端安装 `OnEntityReplicated`，主模拟提供数值写入和底盘登记，且 `persists = false`。 | 工厂直接接线为 netvar、net_event 和回调。 [构造及注册](../../../raw/current/scripts/prefabs/wx78_classified.lua#L469-L577) |
| `wx78_shadow_fuel_debuff` | 主模拟建隐藏、不持久的 `CLASSIFIED` 实体，构造没有 `Network`。误在客户端生成时安排零延迟自删。 | `debuff` 接附加、续时和分离，`timer` 在工厂先启动兜底计时。 [构造及注册](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L61-L90) |

三个注册的简中 `STRINGS.NAMES` 精确键均未命中。本文使用功能描述。暗影燃料效果发送的是 WX-78 的充能、解除超控台词键。 [通知键](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L1-L9) [简中台词](../../../raw/current/scripts/languages/chinese_s.po#L315870-L315877)

## 技能冷却实体的写入与读取

1. WX-78 在公共初始化装 `wx78_abilitycooldowns`，被附身躯体在主模拟装同一组件。屏障和尖啸的状态图回调会启动相应冷却，暗影燃料效果运行时使用 `shadow_energy`。主模拟 `RestartAbilityCooldown` 将技能名转为哈希，已有实例上重启，否则生成实例并把引擎父实体与 `SetClassifiedTarget` 都指向组件宿主，再写入技能哈希和时长并登记。 [玩家组件](../../../raw/current/scripts/prefabs/wx78.lua#L705-L715) [躯体组件](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L649-L658) [屏障调用](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L151-L159) [尖啸调用](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L1092-L1099) [哈希键](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L19-L21) [主模拟入口](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L51-L66)
2. `_len` 写入以十分之一秒为单位四舍五入的时长，限制在 `0` 到 `65535`。`_pct` 初值 `180` 代表 100%。两端墙钟更新将 `dt` 乘以 `TheSim:GetTimeScale()`，以 `dt / 时长` 递减。在主模拟 `syncdelay` 倒到零后，非零且未满的进度走 `set_local`，重启设满并重置同步延时。客户端收 `pctdirty` 时以 `_pct / 180` 刷新本地进度。 [取值、量化及墙钟更新](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L7-L74) [初值及延时](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L88-L119)
3. 客户端 `namedirty` 向 `ThePlayer.components.wx78_abilitycooldowns` 登记，前提是此时 `ThePlayer` 和组件均已存在。有效且未占用的技能键才入表并发 `wx78_abilitycooldowns_update`。模块面板用该事件刷新 `shadow_energy` 状态，每次更新读取倒计时，以及面板展开时各技能模块的冷却。 [客户端登记](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L1-L5) [事件与查询](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L26-L45) [面板事件](../../../raw/current/scripts/widgets/upgrademodulesdisplay.lua#L144-L157) [面板更新](../../../raw/current/scripts/widgets/upgrademodulesdisplay.lua#L654-L679)
4. 主模拟进度耗尽或接到 `StopAbilityCooldown` 调用时删除实体，组件的 `onremove` 回调注销技能键并再次发更新。客户端本地走到零先把进度置零，组件仍以表内是否有实体判断冷却，注销由对应实体的移除回调处理。 [零点分支](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L19-L28) [停止](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L68-L76) [注销](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L6-L16) [冷却判断](../../../raw/current/scripts/components/wx78_abilitycooldowns.lua#L26-L33)

## 定向状态代理的父实体与接收目标

| 主模拟宿主 | 父接、接收目标与读取条件 |
|---|---|
| WX-78 玩家 | `master_postinit` 生成并父接玩家，玩家 `setowner` 时设该玩家为 `Network` target。玩家移除时主模拟显式删除代理，客户端清代理的 `_parent`、取消监听并清宿主引用。 [生成](../../../raw/current/scripts/prefabs/wx78.lua#L734-L743) [目标、绑定与清理](../../../raw/current/scripts/prefabs/wx78.lua#L648-L683) |
| `wx78_backupbody` | 生成时父接底盘，target 初始为底盘。容器打开者计数从 0 变 1 时，`onopenfn` 把 target 改给首位打开者，计数归零时 `onclosefn` 恢复底盘。追加打开者或在还有其他打开者时退出，target 保持原值，父接始终保留。 [生成](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L905-L914) [挂回调](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L949-L952) [改目标](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L589-L609) [计数增加](../../../raw/current/scripts/components/container.lua#L632-L659) [计数减少](../../../raw/current/scripts/components/container.lua#L682-L712) |
| `wx78_possessedbody` | 生成时父接被附身躯体并以该躯体为 target。换回备份底盘的成功分支生成新底盘、最终删旧躯体，而新底盘走自己的代理构造。 [生成](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L565-L575) [替换分支](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L181-L212) |

备份底盘的容器配置未设 `openlimit`，组件在该值为空时放行打开者数量检查。领队为该底盘的随从可在交互判定中绕过机器人和底盘归属门禁，因此要按实际打开者计数判断代理何时改目标。 [底盘容器配置](../../../raw/current/scripts/containers.lua#L2138-L2149) [数量检查](../../../raw/current/scripts/components/container.lua#L735-L737) [打开权限](../../../raw/current/scripts/actions.lua#L1034-L1052)

主模拟的延迟初始化和客户端 `OnEntityReplicated` 分别从 `entity:GetParent()` 读 `_parent`。客户端有父实体时，由宿主 `AttachClassified_wx78` 保存引用、监听代理 `onremove` 清引用。 [初始化](../../../raw/current/scripts/prefabs/wx78_classified.lua#L439-L449) [客户端挂接](../../../raw/current/scripts/prefabs/wx78_classified.lua#L165-L174) [底盘解绑](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L574-L583) [躯体解绑](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L135-L144)

`GetOwningPlayer` 遇到玩家父实体便直接返回该玩家。底盘通过 `linkeditem:GetOwnerInst()` 读在线所有者，普通字段 `owner_inst` 由主模拟的 `linkeditemmanager` 填充。远端即使收到定向给自己的底盘代理或读到同步的所有者 UserID，这条路径也取不到底盘的在线所有者实例。`GetOwningWX78_Classified` 在读到所有者且该玩家已有 `wx78_classified` 时取玩家代理，缺少任一项则用当前代理，再由名额方法读取该代理。 [所有者与名额读取](../../../raw/current/scripts/prefabs/wx78_classified.lua#L90-L145) [同步字段](../../../raw/current/scripts/components/linkeditem.lua#L6-L14) [实例取值](../../../raw/current/scripts/components/linkeditem.lua#L55-L59) [实例写入](../../../raw/current/scripts/components/linkeditem.lua#L94-L108) [管理器主模拟守卫](../../../raw/current/scripts/components/linkeditemmanager.lua#L5-L6) [上线写入](../../../raw/current/scripts/components/linkeditemmanager.lua#L55-L66) [注册写入](../../../raw/current/scripts/components/linkeditemmanager.lua#L99-L109)

## 暗影燃料效果的附加、续时和结束

1. 噩梦燃料与纯粹恐惧的 WX-78 使用回调把时长分别设为 20 秒和 60 秒，向有 `upgrademoduleowner` 的目标发同名 `AddDebuff` 后扣一份。自用及暗影插槽资格见物品的使用判定。常规 `AddDebuff` 路径检查目标可以接受效果且未死亡或变成幽灵，`debuffable` 启用时首次生成并附加，同键已存在时走续时。 [噩梦燃料](../../../raw/current/scripts/prefabs/nightmarefuel.lua#L12-L35) [纯粹恐惧](../../../raw/current/scripts/prefabs/horrorfuel.lua#L153-L176) [时长](../../../raw/current/scripts/tuning.lua#L7603-L7604) [宿主入口](../../../raw/current/scripts/entityscript.lua#L2148-L2161) [组件登记与续时](../../../raw/current/scripts/components/debuffable.lua#L72-L108)
2. 附加时把实体父接到目标、置局部坐标为零，并发 `foodbuffattached`。有 `upgrademoduleowner` 时设 `overridefullcharge`，`GetChargeLevel()` 随后以最大电量为有效值。传入 `data.duration` 时重排效果 Timer，有冷却组件则同时重启 `shadow_energy`。首次附加缺时长时沿用工厂的 20 秒兜底 Timer，该分支不创建 `shadow_energy`。 [附加](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L11-L32) [工厂兜底](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L78-L85) [有效电量读取](../../../raw/current/scripts/components/upgrademoduleowner.lua#L335-L376)
3. 再次使用时重开计时，后一次的时长覆盖剩余时长。Timer 完成、目标死亡时调用 `debuff:Stop()`，拔出暗影插槽物也可由宿主 `RemoveDebuff`。分离回调关闭覆盖、停止 `shadow_energy`、发 `foodbuffdetached` 并移除自己。 [续时、死亡及到期](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L29-L58) [拔槽](../../../raw/current/scripts/prefabs/wx78_common.lua#L760-L768) [停止与分离转发](../../../raw/current/scripts/components/debuff.lua#L28-L50) [宿主移除流程](../../../raw/current/scripts/components/debuffable.lua#L110-L124)

## 关联机制导航

| 对象 | 本组用法与读取端 | 入口及证据 |
|---|---|---|
| `wx78_abilitycooldowns`／`updatelooper` | 宿主组件负责定向、索引与注销，实体通过墙钟回调递减并提供 `GetPercent()`。 | [[reference/components/wx78_abilitycooldowns#关键接口]]、[[reference/components/updatelooper]]。 [实体接线](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L97-L109) |
| `upgrademoduleowner`／模块面板 | `wx78_classified` 接收组件写入的真实电量、上限、满充能覆盖和检视开关，以及角色模块变更写入的模块 ID。远端在电量 dirty 时求有效电量、发 `energylevelupdate`，模块列表 dirty 时更新激活缓存并发通知，检视开关 dirty 时切换本地 HUD。 | [[reference/components/upgrademoduleowner#关键接口]]。 [组件写入](../../../raw/current/scripts/components/upgrademoduleowner.lua#L3-L41) [模块写入](../../../raw/current/scripts/prefabs/wx78.lua#L388-L394) [电量读取](../../../raw/current/scripts/prefabs/wx78_classified.lua#L270-L299) [组件列表与 HUD](../../../raw/current/scripts/prefabs/wx78_classified.lua#L347-L387) |
| `wx78_shield`／护盾 HUD | 护盾组件写当前值、上限、穿透阈值与能否充能。客户端代理 dirty 转发为父实体事件，护盾界面监听 `wxshielddelta` 和 `wx_canshieldcharge`。 | [[reference/components/wx78_shield]]。 [写入](../../../raw/current/scripts/components/wx78_shield.lua#L3-L26) [转发](../../../raw/current/scripts/prefabs/wx78_classified.lua#L316-L339) [HUD](../../../raw/current/scripts/widgets/statusdisplays.lua#L140-L146) |
| 制作名额、覆盖层与请求 | 角色追踪测绘机时增减 `numdronescouts`，客户端名额 dirty 在父实体有 HUD 时刷新制作界面。停机覆盖层有双端监听，冻结与过热通知、插槽请求转发见客户端接线。 | [测绘机写入](../../../raw/current/scripts/prefabs/wx78.lua#L553-L568) [制作读取](../../../raw/current/scripts/prefabs/wx78_classified.lua#L129-L145) [刷新与监听](../../../raw/current/scripts/prefabs/wx78_classified.lua#L390-L429) [覆盖层读取](../../../raw/current/scripts/prefabs/wx78_classified.lua#L147-L155) [插槽请求](../../../raw/current/scripts/prefabs/wx78_classified.lua#L161-L174) |
| `debuff`、`debuffable`、`timer` 与燃料 | 主模拟按同名键创建或续时，Timer 到期回到组件的移除路径。充能提示事件由 `wisecracker` 收集。 | [[reference/components/debuff]]、[[reference/components/debuffable]]、[[reference/components/timer]]、[[reference/prefabs/nightmare-fuel#wx78-充能]]。 [计时器接线](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L55-L85) [提示消费者](../../../raw/current/scripts/components/wisecracker.lua#L307-L319) |

## 常见陷阱与限制

- 有冷却组件时，续时回调即使已为 Timer 选好兜底 `duration`，重启冷却仍直接使用 `data.duration`。自定义调用若缺 `data`，访问字段就会失败。若传空表，则会在冷却长度计算处失败。原版两种燃料都传入数值时长。 [续时回调](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L34-L42) [长度计算](../../../raw/current/scripts/prefabs/wx78_abilitycooldown.lua#L66-L74)
- 要撤销效果时沿用 `RemoveDebuff`。直接 `Remove()` 触发的 `debuffable` 监听只清登记并发移除通知。恢复有效电量与停止 HUD 冷却的代码在分离回调里。 [直接移除监听](../../../raw/current/scripts/components/debuffable.lua#L72-L89) [显式分离](../../../raw/current/scripts/components/debuffable.lua#L110-L124) [恢复](../../../raw/current/scripts/prefabs/wx78_shadow_fuel_debuff.lua#L44-L53)

## 验证记录

- 源码审阅覆盖三项工厂，冷却登记和读端、三类状态代理宿主、燃料计时和撤销链。内部注册名在简中 `STRINGS.NAMES` 精确键查询未命中。
- 待核范围包括底盘父接的引擎退役行为、冷却与燃料效果的读档恢复。角色公共控制、SG 预测和技能树整体接入暂缓。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
