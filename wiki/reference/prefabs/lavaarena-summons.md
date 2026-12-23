---
title: "熔炉同伴与召唤物"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位熔炉阿比盖尔、阿比盖尔之花、伯尼和岩浆傀儡的公共工厂、角色依赖及伯尼复活门禁。"
aliases: ["lavaarena_abigail", "lavaarena_abigail_flower", "lavaarena_bernie", "lavaarena_elemental", "熔炉阿比盖尔", "熔炉阿比盖尔之花", "熔炉伯尼", "岩浆傀儡", "熔炉随从", "伯尼复活", "召唤之书的傀儡依赖"]
tags: [prefab, creature, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavaarena_abigail.lua", "prefabs/lavaarena_abigail_flower.lua", "prefabs/lavaarena_bernie.lua", "prefabs/lavaarena_elemental.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "prefabs/wendy.lua", "prefabs/willow.lua", "prefabs/books_lavaarena.lua", "components/revivablecorpse.lua", "componentactions.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉同伴与召唤物

## 快速判断

- 熔炉阿比盖尔、阿比盖尔之花、伯尼和岩浆傀儡各有独立的联网 Prefab。前三者公共构造时先 `Hide()`，主模拟何时令其出现由活动后置决定。[阿比盖尔](../../../raw/current/scripts/prefabs/lavaarena_abigail.lua#L48-L61) [花](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L20-L34) [伯尼](../../../raw/current/scripts/prefabs/lavaarena_bernie.lua#L36-L52) [岩浆傀儡](../../../raw/current/scripts/prefabs/lavaarena_elemental.lua#L53-L64)
- 查伯尼的复活资格，公共代码同时检查尸体状态和救助者标签。实际复活结果由 `respawnfromcorpse` 的宿主接线决定。[门禁](../../../raw/current/scripts/components/revivablecorpse.lua#L20-L27) [伯尼回调](../../../raw/current/scripts/prefabs/lavaarena_bernie.lua#L12-L14) [复活事件](../../../raw/current/scripts/components/revivablecorpse.lua#L75-L79)
- 查角色使用、召唤、作战与回收，以各宿主的活动服务端为入口。常规模式的 [[reference/prefabs/abigail#与温蒂绑定|阿比盖尔]]、[[reference/prefabs/abigail-flower#三个动作入口|阿比盖尔之花]] 和 [[reference/prefabs/character-gear-extra#伯尼限装燃料与两态转换|伯尼]] 分别有自己的构造与入口。[温蒂模式分支](../../../raw/current/scripts/prefabs/wendy.lua#L383-L398) [薇洛模式分支](../../../raw/current/scripts/prefabs/willow.lua#L186-L195)

## 注册与构造

四个构造文件在 `PREFABFILES`，加载循环登记其返回的 Prefab。四个公共工厂都在 `SetPristine` 后对非主模拟返回，主模拟进入各自的 `master_postinit`。[加载文件](../../../raw/current/scripts/prefablist.lua#L631-L643) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [登记](../../../raw/current/scripts/mainfunctions.lua#L188-L201)

| 注册名 | 简中名 | 公共构造与主模拟入口 |
|---|---|---|
| `lavaarena_abigail` | 阿比盖尔 | 添加 Transform、AnimState、SoundEmitter、Light、Network，使用幽灵物理和 `ghost_abigail_build`，打开浅蓝光并启动循环嚎叫。依赖 `lavaarena_abigail_flower`，显示名覆盖为 `abigail`。[依赖与构造](../../../raw/current/scripts/prefabs/lavaarena_abigail.lua#L8-L46) [隐藏与注册](../../../raw/current/scripts/prefabs/lavaarena_abigail.lua#L48-L66) |
| `lavaarena_abigail_flower` | 阿比盖尔之花 | 添加 Transform、AnimState、SoundEmitter、Network，播放 `abigail_flower` 的 `idle_1`。依赖熔炉阿比盖尔和 `redpouch_unwrap`，显示名覆盖为 `abigail_flower`。[依赖](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L6-L10) [构造与注册](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L12-L39) |
| `lavaarena_bernie` | 伯尼 | 添加 Transform、AnimState、SoundEmitter、DynamicShadow、Network 和角色物理，半径覆盖 `.35`，四面朝向，`TUNING.LAVAARENA_BERNIE_SCALE` 为 `1.2`。公共段挂 `revivablecorpse`，设置标签回调；声明 `small_puff` 依赖。[构造与注册](../../../raw/current/scripts/prefabs/lavaarena_bernie.lua#L7-L57) [比例](../../../raw/current/scripts/tuning.lua#L3580) |
| `lavaarena_elemental` | 岩浆傀儡 | 添加 Transform、AnimState、SoundEmitter、DynamicShadow、Physics、Network，四面朝向，隐藏 `head_spikes`。带 `companion`、`flying` 等标签，公共物理仍以 `COLLISION.CHARACTERS` 为组，并设置世界、障碍、角色、巨兽碰撞掩码。[构造](../../../raw/current/scripts/prefabs/lavaarena_elemental.lua#L12-L51) [主端与注册](../../../raw/current/scripts/prefabs/lavaarena_elemental.lua#L53-L64) |

阿比盖尔与花通过 `SetPrefabNameOverride` 走 `STRINGS.NAMES.ABIGAIL` 和 `STRINGS.NAMES.ABIGAIL_FLOWER`。伯尼与傀儡按注册名取 `STRINGS.NAMES.LAVAARENA_BERNIE` 和 `STRINGS.NAMES.LAVAARENA_ELEMENTAL`。[名称读取](../../../raw/current/scripts/entityscript.lua#L687-L691) [注册名及覆盖](../../../raw/current/scripts/entityscript.lua#L840-L849) [阿比盖尔与花译名](../../../raw/current/scripts/languages/chinese_s.po#L341195-L341202) [伯尼译名](../../../raw/current/scripts/languages/chinese_s.po#L347295-L347297) [傀儡译名](../../../raw/current/scripts/languages/chinese_s.po#L347310-L347312)

## 关联机制导航

### 角色与施法物依赖

| 对象 | 可见入口与实际接线 |
|---|---|
| 温蒂与熔炉阿比盖尔 | 温蒂的依赖表含 `lavaarena_abigail`，阿比盖尔和花互列依赖。温蒂在 `GetServerGameMode() == "lavaarena"` 时把 `inst, OnSave, OnLoad` 交给活动版 `wendy.master_postinit`。公开的 `ghostlybond:Init("abigail", …)` 在后续常规分支。[温蒂依赖](../../../raw/current/scripts/prefabs/wendy.lua#L24-L32) [模式分支](../../../raw/current/scripts/prefabs/wendy.lua#L383-L398) [阿比盖尔依赖](../../../raw/current/scripts/prefabs/lavaarena_abigail.lua#L8-L11) [花依赖](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L6-L10) |
| 薇洛与熔炉伯尼 | 薇洛声明伯尼依赖，公共段按熔炉模式加 `bernie_reviver` 与 `pethealthbar`，主模拟进入活动版薇洛后置。具体宠物绑定由宿主接线确定。[依赖](../../../raw/current/scripts/prefabs/willow.lua#L16-L23) [公共分支](../../../raw/current/scripts/prefabs/willow.lua#L143-L149) [主模拟分支](../../../raw/current/scripts/prefabs/willow.lua#L188-L195) |
| 召唤之书与岩浆傀儡 | `book_elemental` 的依赖表列岩浆傀儡，书的主模拟把调用交给 `elemental_postinit`。书的选点与施法见 [[reference/prefabs/lavaarena-spellbooks#书本动作与施法产物|召唤之书]]。傀儡声明 `fireball_projectile` 与 `fireball_cast_fx`，对应工厂见 [[reference/prefabs/lavaarena-staffs-and-projectiles#注册与构造|熔炉火球与施法特效]]，实际生成和施放调用待活动包取证。场地阻挡实体见 [[reference/prefabs/lavaarena-arena-fixtures#看台尺寸与地面目标|看台尺寸与地面目标]]。[书的依赖](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L9-L15) [书的后置与注册](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L74-L90) [召唤之书译名](../../../raw/current/scripts/languages/chinese_s.po#L342600-L342602) [傀儡依赖](../../../raw/current/scripts/prefabs/lavaarena_elemental.lua#L6-L10) |

花的 `redpouch_unwrap` 指向 [[reference/prefabs/bundle_unwrap#关联机制导航|开包烟雾]] 的依赖条目。华丽低语盔甲涉及阿比盖尔和伯尼的官方说明，见 [[reference/prefabs/lavaarena-armor-and-hats#华丽低语盔甲的同伴提示|同伴提示]]。[花依赖](../../../raw/current/scripts/prefabs/lavaarena_abigail_flower.lua#L6-L10)

### 伯尼的复活门禁

1. `revivablecorpse` 在公共工厂安装。组件的 `SetCorpse` 仅在主模拟添加或移除 `corpse`。伯尼公共工厂安装组件与资格回调，写入标签的宿主调用待查活动后置。`CanBeRevivedBy` 先检查伯尼有 `corpse`，再运行回调检查救助者的 `bernie_reviver`。熔炉薇洛的公共段会加上该标签。[伯尼回调](../../../raw/current/scripts/prefabs/lavaarena_bernie.lua#L12-L14) [组件安装与活动后置](../../../raw/current/scripts/prefabs/lavaarena_bernie.lua#L36-L52) [写入尸体标签](../../../raw/current/scripts/components/revivablecorpse.lua#L65-L70) [资格条件](../../../raw/current/scripts/components/revivablecorpse.lua#L20-L27) [薇洛标签](../../../raw/current/scripts/prefabs/willow.lua#L143-L146)
2. 动作收集只有通过门禁才加入 `REVIVE_CORPSE`；动作执行会重新检查，通过后 `Revive` 在主模拟向伯尼推送 `respawnfromcorpse`，`source` 和 `user` 都是救助者。动作函数在参数和组件存在时可以返回 `true`，所以确认结果要看是否走到事件及宿主处理。组件的通用链见 [[reference/components/revivablecorpse#关键接口]]。[动作候选](../../../raw/current/scripts/componentactions.lua#L745-L748) [动作执行](../../../raw/current/scripts/actions.lua#L4132-L4139) [事件发送](../../../raw/current/scripts/components/revivablecorpse.lua#L75-L79)

## 常见陷阱与限制

- **活动服务端边界。** 本快照缺 `lavaarena_event_server`，四个 Prefab 的后置及活动版角色和书的接入无法追入。待核项包括召唤时机、所有权与呼回、存档恢复、实际 SG／Brain、攻击和伤害、伯尼留尸和复活完成，以及结束或移除时如何清理。模式与入局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择]]。[加载路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）：核对四项公共构造、简中名、宿主和书的依赖、伯尼复活门禁与事件发送。
- 未覆盖：活动服务端的召唤生成、绑定、状态图、战斗和清理。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
