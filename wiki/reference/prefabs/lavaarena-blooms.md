---
title: "熔炉治疗花丛与回血提示"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位生命魔杖依赖的治疗花丛、花朵动画变体、睡眠减益和回血提示的登记与清理。"
aliases: ["lavaarena_healblooms", "lavaarena_bloom", "lavaarena_bloom1", "lavaarena_bloom2", "lavaarena_bloom3", "lavaarena_bloom4", "lavaarena_bloom5", "lavaarena_bloom6", "lavaarena_bloomhealbuff", "lavaarena_bloomsleepdebuff", "熔炉治疗花丛", "熔炉回血花", "熔炉睡眠花丛", "starthealthregen", "生命魔杖的花丛依赖"]
tags: [prefab, fx, ui, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_blooms.lua", "prefabs/healingstaff.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "widgets/controls.lua", "widgets/statusdisplays_lavaarena.lua", "widgets/healthbadge.lua", "components/healthsyncer.lua", "components/pethealthbar.lua", "prefabs/player_common.lua", "languages/chinese_s.po", "strings.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 熔炉治疗花丛与回血提示

## 快速判断

- 通过生命魔杖的依赖表定位 `lavaarena_healblooms`。公共花朵工厂负责六种开场动画和随机变体，回血附属实体在任务执行时找到父实体才发回血通知。治疗与睡眠施效的范围、持续时间和清理由活动服务端决定。[魔杖依赖](../../../raw/current/scripts/prefabs/healingstaff.lua#L12-L20) [花朵变体](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L15-L62) [效果包装](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L67-L111)
- 查血条为何显示回血趋势，从 `starthealthregen` 的接收对象和附属实体的 `onremove` 查起。事件登记的是回血来源，公开消费端据此更新提示。[公用事件](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L83-L106) [玩家血条消费](../../../raw/current/scripts/widgets/healthbadge.lua#L93-L102)

## 注册与构造

`PREFABFILES` 列出 `lavaarena_blooms`，标准加载循环登记工厂返回项，合计十个。页内的治疗花丛、花朵和附属效果为用途描述。`STRINGS.NAMES` 及同版简中表没有这些注册名或花朵名称覆盖键的精确条目。生命魔杖按 `STRINGS.NAMES.HEALINGSTAFF` 命名。[加载项](../../../raw/current/scripts/prefablist.lua#L636) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [登记](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [花朵名称覆盖](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L36-L39) [生命魔杖译文](../../../raw/current/scripts/languages/chinese_s.po#L346510-L346512)

花朵进入名称展示时，公共构造所用的编号注册名和覆盖键 `lavaarena_bloom` 均无名称条目。在没有其他命名设置的情况下，`SetPrefabName` 将 `self.name` 初始化为 `MISSING NAME`，`GetBasicDisplayName` 查不到覆盖键后回退到这个值。若另设的 `displaynamefn` 返回可用名称，该值优先。活动后置是否另设名称待核。[花朵命名](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L36-L39) [生成后写入注册名](../../../raw/current/scripts/mainfunctions.lua#L387-L392) [初始化名称](../../../raw/current/scripts/entityscript.lua#L840-L843) [基础名称选择](../../../raw/current/scripts/entityscript.lua#L687-L691)

| 注册名 | 构造与差异 |
|---|---|
| `lavaarena_bloom` | 随机花朵。`MakeBloom` 在 1 至 6 随机选变体，公共构造调用 `SetPrefabName(name..inst.variation)` 指向编号版本，同时把显示名来源覆盖为 `lavaarena_bloom`。依赖六个编号注册。[随机与改名](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L15-L39) [注册及依赖](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L55-L62) |
| `lavaarena_bloom1`、`lavaarena_bloom2`、`lavaarena_bloom3`、`lavaarena_bloom4`、`lavaarena_bloom5`、`lavaarena_bloom6` | 循环以对应编号注册固定变体。花朵公共段添加 Transform、AnimState、SoundEmitter、Network，设 `FX` 和 `lavaarena_bloom`，隐藏 `buffed_hide_layer` 后播 `in_<编号>`。`SetPristine` 后主模拟调用 `bloom_postinit`。[共同构造及后置](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L17-L52) [固定编号注册](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L55-L60) |
| `lavaarena_healblooms` | 治疗花丛入口，依赖 `lavaarena_bloom`、`lavaarena_bloomhealbuff`、`lavaarena_bloomsleepdebuff`。公共包装直接返回活动 `createhealblooms()`。[依赖](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L6-L11) [构造及注册](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L67-L71) |
| `lavaarena_bloomsleepdebuff` | 睡眠减益入口，公共包装直接返回活动 `createsleepdebuff()`。[包装及注册](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L75-L79) |
| `lavaarena_bloomhealbuff` | 联网回血附属实体，带 `CLASSIFIED` 标签，公共段排入零延时任务，主模拟再调用 `healbuff_postinit`。[构造与注册](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L83-L111) |

## 关联机制导航

### 魔杖依赖与瞄点归属

- 生命魔杖（`healingstaff`）声明 `lavaarena_healblooms` 依赖。魔杖的默认瞄点和施法接线见 [[reference/prefabs/lavaarena-staffs-and-projectiles#两根熔炉法杖|生命魔杖]]。花丛实际何时生成仍待活动包取证。场地阻挡实体见 [[reference/prefabs/lavaarena-arena-fixtures#看台尺寸与地面目标|看台尺寸与地面目标]]。[花丛依赖](../../../raw/current/scripts/prefabs/healingstaff.lua#L12-L20) [主模拟入口](../../../raw/current/scripts/prefabs/healingstaff.lua#L76-L82)

### 回血来源与血条清理

1. `lavaarena_bloomhealbuff` 在 `SetPristine` 和主模拟判断前排入零延时任务，主模拟和客户端的工厂都会排程。任务执行时读当时的 `inst.entity:GetParent()`。有父实体时，父实体在本端推送 `starthealthregen`，负载是附属实体。无父实体时本次任务结束，公共回调没有安排重试。父实体如何设置、何时在各端可见，需核对活动接线。[任务及主模拟后置](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L83-L106) [本地分发](../../../raw/current/scripts/entityscript.lua#L1312-L1344)
2. 熔炉 `Controls` 选 `Lavaarena_StatusDisplays`，其中玩家心形表用 `HealthBadge`。该 HUD 监听所属玩家在本端收到的 `starthealthregen`，按附属实体登记一次，并监听该实体的 `onremove` 清掉记录。涨血提示还要通过当前受伤和下降状态检查。[模式 UI](../../../raw/current/scripts/widgets/controls.lua#L201-L203) [心形表](../../../raw/current/scripts/widgets/statusdisplays_lavaarena.lua#L40-L49) [登记与清理](../../../raw/current/scripts/widgets/healthbadge.lua#L93-L102) [箭头条件](../../../raw/current/scripts/widgets/healthbadge.lua#L394-L418)
3. 熔炉玩家在公共段挂 `healthsyncer`。组件在主模拟登记回血来源与移除监听，按受伤和趋势状态同步，客户端监听状态变量更新。`pethealthbar` 则仅在主模拟为登记的宠物接 `starthealthregen`，附属实体移除或解除旧宠物接线时清理源记录。玩家侧的网络同步见 [[reference/components/healthsyncer#关键接口|生命同步组件]]，角色侧的公共接线见 [[reference/prefabs/lavaarena-summons#角色与施法物依赖|熔炉同伴]]。[玩家挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2528-L2532) [主客分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2614) [同步器主端门禁](../../../raw/current/scripts/components/healthsyncer.lua#L24-L30) [回血登记](../../../raw/current/scripts/components/healthsyncer.lua#L43-L52) [客户端监听](../../../raw/current/scripts/components/healthsyncer.lua#L73-L75) [同步趋势](../../../raw/current/scripts/components/healthsyncer.lua#L105-L121) [宠物登记](../../../raw/current/scripts/components/pethealthbar.lua#L123-L132) [宠物换绑](../../../raw/current/scripts/components/pethealthbar.lua#L257-L302)

## 常见陷阱与限制

- **活动服务端边界。** 本快照缺 `lavaarena_event_server`。花朵后置、治疗场和睡眠减益工厂、回血后置及生命魔杖施法后置都在该目录。回血每跳数值、范围、阵营与睡眠门禁、驱散、退出花丛后的撤销和花丛回收均待取证。开房条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86) [花朵后置](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L41-L49) [花丛与睡眠](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L67-L79) [回血后置](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L100-L108) [施法后置](../../../raw/current/scripts/prefabs/healingstaff.lua#L76-L84)

## 验证记录

- 源码审阅（Steam buildid 26797476）：核对十项注册、随机和固定花朵工厂、公共名称回退、魔杖依赖、回血通知排程及显示清理。
- 未覆盖：实际生成位置、回血附属实体的父实体设置、范围、治疗和睡眠门禁、持续时间、实际附属效果及花丛回收。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
