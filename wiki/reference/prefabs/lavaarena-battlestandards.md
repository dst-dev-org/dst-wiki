---
title: "熔炉战旗与脉冲效果"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位熔炉战旗的三种旗帜、对应增益注册，以及脉冲动画的怪物筛选和清理。"
aliases: ["lavaarena_battlestandard_damager", "lavaarena_battlestandard_damagerbuff", "lavaarena_battlestandard_heal", "lavaarena_battlestandard_healbuff", "lavaarena_battlestandard_shield", "lavaarena_battlestandard_shieldbuff", "战旗", "熔炉战旗", "战旗脉冲", "战旗增益"]
tags: [prefab, fx, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_battlestandard.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "prefabs/lavaarena.lua", "prefabs/lavaarena_boarrior.lua", "prefabs/lavaarena_snapper.lua", "components/lavaarenamobtracker.lua", "componentutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 熔炉战旗与脉冲效果

## 快速判断

- 三种联网旗帜共享战旗名称、脉冲网络事件与公共动画流程，各传入自己的动画名和增益依赖。三个增益的实体由活动服务端工厂创建。[旗帜构造](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L56-L100) [六项注册](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L103-L118)
- 查脉冲覆盖，先看已登记怪物与 `debuffable` 筛选。公共动画遍历没有按距离缩小集合，实际战斗增益半径仍待活动包取证。[脉冲回调](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L24-L39) [遍历实现](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L84-L87)

## 注册与构造

`PREFABFILES` 列有 `lavaarena_battlestandard` 构造文件，标准加载循环登记下表六项。三种旗帜均设 `SetPrefabNameOverride("lavaarena_battlestandard")`，简中按 `STRINGS.NAMES.LAVAARENA_BATTLESTANDARD` 显示「战旗」。下表的伤害、护盾、治疗是根据工厂参数区分的用途描述。[加载项](../../../raw/current/scripts/prefablist.lua#L633) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [登记](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [名称覆盖](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L80-L84) [名称读取](../../../raw/current/scripts/entityscript.lua#L687-L691) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347290-L347292)

| 旗帜注册 | 公共资源差异 | 对应增益注册与工厂参数 |
|---|---|---|
| `lavaarena_battlestandard_damager` | 伤害型，覆盖 build `lavaarena_battlestandard_attack_build`，脉冲动画 `attack_fx3`。 | `lavaarena_battlestandard_damagerbuff`，`createbuff("damager")`。[注册](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L113-L116) |
| `lavaarena_battlestandard_shield` | 护盾型，保留共同 build，脉冲动画 `defend_fx`。 | `lavaarena_battlestandard_shieldbuff`，`createbuff("shield")`。[注册](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L114-L117) |
| `lavaarena_battlestandard_heal` | 治疗型，覆盖 build `lavaarena_battlestandard_heal_build`，脉冲动画 `heal_fx`。 | `lavaarena_battlestandard_healbuff`，`createbuff("heal")`。[注册](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L115-L118) |

`MakeBattleStandard` 添加 Transform、AnimState、SoundEmitter、Network，播放共同 `idle` 并添加 `battlestandard`、`LA_mob` 标签。它声明同一行的增益依赖。`MakeBuff` 的整个实体构造由 `createbuff(buffid)` 返回，公共包装内未展开组件或数值。[共同构造](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L42-L74) [增益包装](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L103-L108)

## 关联机制导航

### 脉冲动画的范围与清理

1. 三型共用网络事件名 `lavaarena_battlestandard_damager.pulse`。非专用服务器先造一个挂在旗身上的本地动画实体。`SetPristine` 后非主模拟端监听该事件；主模拟分支将 `debuffprefab` 与 `OnPulse` 存在旗身后交 `battlestandard_postinit`。触发频率和发信方的具体调用归活动包。[父子关系](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L1-L21) [网络与端分工](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L74-L95)
2. `OnPulse` 在动画名非空、旗身 FX 存在且有效时播放本体动画；世界有跟踪组件时，再用 `ForEachMob` 遍历已登记对象。候选需要有 `debuffable` 且 `IsEntityDead(ent)` 返回假。这个调用没有传 `require_health`，缺健康 Replica 的对象不会被该函数判死。距离和阵营均未在此遍历筛选。[回调](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L24-L39) [遍历](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L84-L87) [死亡判定](../../../raw/current/scripts/componentutil.lua#L6-L13)
3. 合格对象各建一个挂在其引擎实体上的本地、不存档的脉冲动画，`animover` 触发该实体自删。旗身则复用初始化时创建的 FX，公开构造未为它注册这条 `animover` 自删。怪物从跟踪集合退出由登记组件单独处理，见 [[reference/components/lavaarenamobtracker#关键接口|怪物跟踪组件]]。[脉冲实体](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L1-L29) [旗身复用](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L32-L35) [移除跟踪](../../../raw/current/scripts/components/lavaarenamobtracker.lua#L11-L22)

### 熔炉世界和怪物接线

- 熔炉世界在公共初始化挂 `lavaarenamobtracker`，依赖表列三旗。猪战士、`snapper` 声明伤害旗依赖，其放置时机仍需活动包。场地看台的 `lavaarena_teambanner` 另有工厂，见 [[reference/prefabs/lavaarena-arena-fixtures#看台尺寸与地面目标|看台与队旗]]。世界跟踪与波次入口见 [[reference/prefabs/lavaarena-wave-stages#熔炉传送门与场地数据|熔炉波次的场地数据]]。[世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L6-L16) [世界组件](../../../raw/current/scripts/prefabs/lavaarena.lua#L119-L124) [猪战士依赖](../../../raw/current/scripts/prefabs/lavaarena_boarrior.lua#L11-L18) [snapper 依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L19)

## 常见陷阱与限制

- **活动服务端边界。** 公共代码请求 `lavaarena_event_server/prefabs/lavaarena_battlestandard` 的 `battlestandard_postinit` 和 `createbuff`，本快照缺该模块。战旗的生成、实际施效范围、受益对象和数值、增益叠加、撤销与旗帜摧毁由该边界后的实现决定。开房条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[活动模块入口](../../../raw/current/scripts/entityscript.lua#L77-L86) [两种回调](../../../raw/current/scripts/prefabs/lavaarena_battlestandard.lua#L92-L108)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）：核对六项注册、旗帜显示名、公共动画、跟踪集合筛选和附着脉冲清理。
- 未覆盖：同版活动服务端的战旗生成、周期、实际增益与撤销。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
