---
title: "暴食饕餮祭坛、雕像与公园摆件"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "饕餮祭坛公开构造、献祭动作的服务端接线，以及 12 个同厂场景实体的碰撞、朝向和布局差异。"
aliases: ["quagmire_altar", "quagmire_altar_bollard", "quagmire_altar_ivy", "quagmire_altar_queen", "quagmire_altar_statue1", "quagmire_altar_statue2", "quagmire_merm_cart1", "quagmire_merm_cart2", "quagmire_park_angel", "quagmire_park_angel2", "quagmire_park_fountain", "quagmire_park_obelisk", "quagmire_park_urn", "饕餮祭坛", "献祭", "祭上菜品", "饥饿之兽", "女王野兽", "饕餮敬拜者", "萨米的货车", "皮普顿的马车", "暴食公园摆件"]
tags: [prefab, event, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_altar.lua", "prefabs/quagmire_altar_statue.lua", "prefabs/quagmire.lua", "prefabs/quagmire_foods.lua", "standardcomponents.lua", "components/focalpoint.lua", "components/savedrotation.lua", "components/quagmire_recipeprices.lua", "components/quagmire_hangriness.lua", "componentactions.lua", "actions.lua", "constants.lua", "entityscript.lua", "map/static_layouts/events/quagmire_kitchen.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食饕餮祭坛、雕像与公园摆件

## 快速判断

- 饕餮祭坛 `quagmire_altar` 是静态献祭设施。有合适的物品动作组件时，以祭坛标签给出 `GIVE`，执行分支交祭坛组件的 `AcceptFoodTribute`。菜品匹配、物品消耗、货币发放及开门条件属于服务端事件包。[动作候选](../../../raw/current/scripts/componentactions.lua#L1655-L1658) [执行分支](../../../raw/current/scripts/actions.lua#L2345-L2349) [主端接线](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L56-L64)
- 查柱子、常春藤、雕像、喷泉、骨灰瓮或两类货车用下表。十二个场景物件都由 `MakeStatue` 构造，主模拟均挂 `inspectable`，部分还保存朝向。[共用工厂](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L7-L36)
- 给祭坛插远古钥匙的动作名和状态分支见 [[reference/prefabs/quagmire-portal-and-keys#远古钥匙与离场证据|远古钥匙与离场]]。祭坛对四种币的依赖、货币配方及估价显示见 [[reference/prefabs/quagmire-coins-and-safe#货币的配方消费者|暴食货币]]。[祭坛货币依赖](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L6-L12)

## 注册与构造

`prefablist.lua` 分列 `quagmire_altar` 与 `quagmire_altar_statue` 两个加载文件。名称按 `STRINGS.NAMES` 对应的简中键核验。[加载文件](../../../raw/current/scripts/prefablist.lua#L969-L970) [常规实体名](../../../raw/current/scripts/entityscript.lua#L843)

| 注册名与简中名 | 初始外观和配置 | 注册与名称 |
|---|---|---|
| `quagmire_altar` 饕餮祭坛 | 独立工厂。联网，碰撞半径 0.5，播放 `idle_food` 并隐藏自身阴影符号。主模拟进入事件包；非主模拟增加 `keydirty` 监听。 | [构造](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L34-L64) [注册](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L69) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L350195-L350197) |
| `quagmire_altar_statue1`、`quagmire_altar_statue2` 饥饿之兽 | 各用注册名作 bank／build，`idle`，半径 0.5，双面朝向和 `savedrotation`。 | [两个注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L44-L45) [两组简中键](../../../raw/current/scripts/languages/chinese_s.po#L350215-L350222) |
| `quagmire_altar_queen` 女王野兽 | 同名 bank／build，`idle`，半径 1。 | [注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L46) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L350210-L350212) |
| `quagmire_altar_bollard` 柱子、`quagmire_altar_ivy` 常春藤 | 分别用 `quagmire_bollard`、`quagmire_ivy_topiary`，`idle`，半径 0.25、0.33。 | [两个注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L47-L48) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L350200-L350207) |
| `quagmire_park_fountain` 喷泉 | `quagmire_birdbath` 的 `idle`，半径 0.5，双面朝向和 `savedrotation`。 | [注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L49) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L350825-L350827) |
| `quagmire_park_angel`、`quagmire_park_angel2` 饕餮敬拜者，`quagmire_park_urn` 骨灰瓮，`quagmire_park_obelisk` 石柱 | 共用 `quagmire_cemetery`，依次播放 `angel`、`angel2`、`urn`、`obelisk`。半径均为 0.5，带双面朝向和 `savedrotation`。 | [四个注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L50-L53) [敬拜者简中键](../../../raw/current/scripts/languages/chinese_s.po#L350815-L350822) [石柱与骨灰瓮简中键](../../../raw/current/scripts/languages/chinese_s.po#L350840-L350847) |
| `quagmire_merm_cart1` 萨米的货车、`quagmire_merm_cart2` 皮普顿的马车 | 共用 `quagmire_mermcart`，分别用 `idle1`、`idle2` 及半径 1.5、0.5。 | [两个注册](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L54-L55) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L350765-L350772) |

`MakeStatue` 创建带 Transform、AnimState、Network 的实体，从各自 bank／build 取动画。传入半径为 0 才跳过障碍物构造，本页十二种均使用显式或默认半径。障碍物 helper 建静态胶囊并加 `blocker`。表中明确标出双面和 `savedrotation` 的变体在两端设置双面，在主模拟由组件保存和恢复朝向。主模拟为所有摆件加 `inspectable`。[共用工厂](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L1-L41) [障碍 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669) [朝向存读](../../../raw/current/scripts/components/savedrotation.lua#L7-L19) [[reference/components/inspectable#关键接口|inspectable]] [[reference/components/savedrotation#关键接口|savedrotation]]

## 关联机制导航

### 献祭动作与同步

| 类型／对象 | 调用与适用条件 | 证据 |
|---|---|---|
| 献祭物候选与提示 | 物品装有 `quagmire_stewable` 或 `quagmire_portalkey` 组件，且目标带 `quagmire_altar` 标签时，相应收集器给出 `GIVE` 候选。菜品本体预置了 `quagmire_stewable` 标签，候选收集依据已登记的动作组件。原版远古钥匙的实际挂载待事件包核验。进入祭坛文案分支时，按远古钥匙、识别到的盘碗和通用物品分流。 | [组件注册](../../../raw/current/scripts/entityscript.lua#L648-L665) [动作收集](../../../raw/current/scripts/componentactions.lua#L3245-L3254) [候选钥匙](../../../raw/current/scripts/componentactions.lua#L1619-L1623) [候选菜品](../../../raw/current/scripts/componentactions.lua#L1655-L1658) [菜品标签](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L74-L82) [动作提示](../../../raw/current/scripts/actions.lua#L2238-L2255) [简中文案](../../../raw/current/scripts/languages/chinese_s.po#L1015-L1027) [[reference/prefabs/quagmire-portal-and-keys#远古钥匙与离场证据|远古钥匙接线]] |
| 祭坛组件 | `ACTIONS.GIVE.fn` 先过通用阻挡与其他目标分支，命中祭坛组件时返回 `AcceptFoodTribute(doer, invobject)` 的结果。祭坛本体在主模拟调用 `quagmire_event_server/prefabs/quagmire_altar` 的 `master_postinit`。 | [执行入口](../../../raw/current/scripts/actions.lua#L2284-L2304) [祭坛分支](../../../raw/current/scripts/actions.lua#L2345-L2350) [事件包接线](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L56-L66) [路径规则](../../../raw/current/scripts/entityscript.lua#L77-L86) |
| 菜品资源同步 | `foodid`、`klumpkey` 共用 `keydirty`，非主模拟才加此监听。`QUAGMIRE_USE_KLUMP` 为真且编号大于 0、密钥非空时，按编号加载普通／高清菜品纹理、动态动画和名称。快照常量默认 `false`。 | [加载判断](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L14-L24) [网络字段及监听](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L51-L64) [常量](../../../raw/current/scripts/constants.lua#L2664) |
| 镜头焦点 | `camerafocusdirty` 根据祭坛自己的 net bool 增删镜头焦点，范围参数均为 30、优先级 2。`focalpoint` 登记源的 `onremove`，撤销时移除监听并按当前焦点状态复位。 | [祭坛回调](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L26-L32) [同步字段](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L51-L54) [焦点登记与撤销](../../../raw/current/scripts/components/focalpoint.lua#L23-L66) |
| 估价、饥饿与货币 | 祭坛声明四种币依赖。公开估价组件接收 `ms_quagmirerecipeappraised` 的 `coins` 序列，饥饿组件把匹配与不匹配交给各自回调后同步状态。按菜品发币、补充饥饿或决定成败的连接逻辑留给事件包核验。 | [依赖](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L6-L12) [估价接收](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L147-L163) [估价监听](../../../raw/current/scripts/components/quagmire_recipeprices.lua#L182-L191) [饥饿处理](../../../raw/current/scripts/components/quagmire_hangriness.lua#L87-L119) [[reference/prefabs/quagmire-stages#饥饿倒计时与献祭结果|饥饿倒计时]] |

### 厨房布局与场景变体

- [[reference/prefabs/quagmire-world#地点厨房布局与实体生成|暴食世界]] 的 `Quagmire_Kitchen` 记录祭坛，以及祭坛一带的双面雕像、女王野兽、柱子和常春藤。货车两种与公园的敬拜者、骨灰瓮及石柱也有布局记录。喷泉在世界依赖中有声明，在这份厨房布局中未找到相应条目，图内实际生成位置未核验。[祭坛](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L130-L137) [祭坛雕像](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L377-L437) [柱子和常春藤](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L468-L538) [萨米货车](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L354-L363) [公园与皮普顿马车](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2029-L2164) [喷泉依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L56-L62)

## 常见陷阱与限制

- 祭坛注册与其组件使用同样的标识符。实际献祭执行需要目标上的组件实例。可见工厂只展示主端回调接线，匹配规则、拒绝理由、扣除的物品、奖励落点和清理任务仍需事件包。[祭坛构造](../../../raw/current/scripts/prefabs/quagmire_altar.lua#L49-L69) [组件分支](../../../raw/current/scripts/actions.lua#L2345-L2350)
- 厨房布局给女王野兽写有 `data.savedrotation.rotation`。原厂该变体传 `save_rotation = false`，挂组件的分支因此不进入。这个布局字段本身不足以保证女王野兽使用通用 `savedrotation` 恢复朝向。[布局字段](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L403-L411) [组件分支与工厂实参](../../../raw/current/scripts/prefabs/quagmire_altar_statue.lua#L28-L46)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖祭坛与 12 个场景注册、简中名、共用工厂、布局、献祭候选与执行入口、客户端同步和镜头撤销。祭坛事件包、实际结算与喷泉生成时机待核验。
- 游戏未运行。献祭、镜头、纹理加载和摆件朝向均无本页运行记录。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
