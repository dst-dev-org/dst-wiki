---
title: "熔炉野猪猩与外观变体（trails）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对野猪猩的三个注册、盔甲及嘴部符号覆盖、共享显示名和熔炉进度界面的公共消费。"
aliases: ["trails", "trails1", "trails2", "野猪猩", "熔炉野猪猩外观", "熔炉野猪猩解锁图标"]
tags: [prefab, creature, event, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_trails.lua", "prefabs/lavaarena.lua", "components/lavaarenamobtracker.lua", "standardcomponents.lua", "entityscript.lua", "prefablist.lua", "lavaarena_communityprogression.lua", "widgets/redux/lavaarena_communityprogression_panel.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 熔炉野猪猩与外观变体（trails）

## 快速判断

- 野猪猩是战斗单位。`trails`、`trails1`、`trails2` 共享外壳与活动后置，两个编号注册在工厂里分别覆盖 `armour` 与 `mouth`。无编号注册额外声明依赖两个编号体。[符号覆盖](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L33-L44) [动态注册与依赖](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L75-L92)
- 查询进度显示时，用无编号的 `trails` 查社区解锁条目。该条目有公开界面消费者，波次、刷怪选名及攻击接线仍需活动服务端实现。[解锁条目](../../../raw/current/scripts/lavaarena_communityprogression.lua#L24) [面板消费](../../../raw/current/scripts/widgets/redux/lavaarena_communityprogression_panel.lua#L149-L156) [活动后置](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L64-L70)

## 注册与构造

`PREFABFILES` 加载 `lavaarena_trails`。熔炉世界工厂的预载表只直接列无编号的 `trails`，两个编号体由 `trails` 自己的依赖表预载。[文件清单](../../../raw/current/scripts/prefablist.lua#L661) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L28-L36) [世界工厂](../../../raw/current/scripts/prefabs/lavaarena.lua#L158) [编号体依赖](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L84-L90)

`MakeTrails` 建立 Transform、AnimState、SoundEmitter、DynamicShadow、Network，使用四向、缩放 `1.2`、角色物理参数 `500 / 1.25`（质量／显式覆盖的胶囊半径），以 `trails` bank、`lavaarena_trails_basic` build 循环 `idle_loop`。三个注册都预置 `LA_mob`、`monster`、`hostile`、`largecreature` 与 `fossilizable` 标签，并添加 `fossilized` 覆盖 build。`SetPristine` 后非主模拟返回，主模拟调用同一路径 `master_postinit(inst)`。[公共物理与动画](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L20-L35) [角色物理](../../../raw/current/scripts/standardcomponents.lua#L411-L429) [标签](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L46-L54) [端分界和后置](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L64-L70)

| 注册名 | 生成注册名的表达式与外观差异 |
|---|---|
| `trails` | 显式 `MakeTrails("trails", nil, prefs)`，保留基本 build 的盔甲及嘴部符号。传入依赖表包含两个变体注册。[基础调用](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L75-L92) |
| `trails1` | `i = 1`，拼出 `trails1` 并传入字符串变体 `"1"`，覆盖为 `armour1`、`mouth1`。走基础依赖表，并令 `nameoverride` 为 `trails`。[循环上限](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L14) [拼名与调用](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L84-L90) [工厂分支](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L37-L44) |
| `trails2` | `i = 2`，同一循环拼出 `trails2`，覆盖为 `armour2`、`mouth2`，同样覆写为 `trails` 的显示名键。[拼名与调用](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L84-L90) [工厂分支](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L37-L44) |

三个对应的 `STRINGS.NAMES` 简中键均为「野猪猩」。编号体的 `SetPrefabNameOverride` 写 `nameoverride`，`GetBasicDisplayName` 读取这一字段，注册身份仍保留编号。[译名](../../../raw/current/scripts/languages/chinese_s.po#L353315-L353327) [覆写](../../../raw/current/scripts/entityscript.lua#L846-L849) [读取](../../../raw/current/scripts/entityscript.lua#L687-L691)

## 关联机制导航

| 类型／对象 | 公共接线、条件与依据 |
|---|---|
| 世界组件 `lavaarenamobtracker` | 世界公共回调挂载组件。三个注册的工厂在端分界前检查组件并登记，单位移除时注销。[世界挂载](../../../raw/current/scripts/prefabs/lavaarena.lua#L124) [登记](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L58-L70) [回收](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22) [[reference/components/lavaarenamobtracker#关键接口]] |
| 石化与出场依赖 | 三个注册都声明[[reference/prefabs/fossilized_break_fx#注册与构造|公共化石化特效]]及中型[[reference/prefabs/lavaarena_creature_teleport_small_fx#注册与构造|出场特效]]。公共化石化专题的审阅版次为 `26335394`，本页的依赖按 `26797476` 核对。实际生成需活动调用。[基础依赖](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L7-L11) [各注册依赖选择](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L75-L90) |
| 社区进度显示 | `trails` 作为进度数据中的 `creature` 条目，含 `trails.tex` 图标。进度面板按 `GetUnlockOrder` 逐项读取 `GetUnlockData` 组装解锁控件。该数据键支撑进度显示，实际何时选用两个编号体要查活动波次调度。[进度图标数据](../../../raw/current/scripts/lavaarena_communityprogression.lua#L24) [面板](../../../raw/current/scripts/widgets/redux/lavaarena_communityprogression_panel.lua#L149-L156) [[reference/prefabs/lavaarena-wave-stages#回合同步与结果消费]] |

## 常见陷阱与限制

- 基础注册的依赖表把两个编号体一起预载。公共工厂按注册的变体值初始化外观，运行时如何选用编号体，以及技能、命中和掉落，要从 `lavaarena_event_server/prefabs/lavaarena_trails` 的实现及调用核对。旧模式入口见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[动态工厂](../../../raw/current/scripts/prefabs/lavaarena_trails.lua#L75-L92) [加载路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam build `26797476`）覆盖三个动态注册、外观及名称覆盖、怪物跟踪与社区进度面板的公共消费。
- 公共 `scripts` 按注册名、生成调用及 SG／Brain 词根检索，未闭合刷怪和变体选择。缺 `lavaarena_event_server/`，技能、命中与掉落未核。动画包内容及帧长未核，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
