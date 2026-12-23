---
title: "暴食的暗影秘典与暗影傀儡"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位暴食暗影秘典、暗影傀儡的注册、名称覆写、斧子造型与麦斯威尔的模式回调。书的授予、施法、随从生成和退场仍需事件服务端核验。"
aliases: ["quagmire_book_shadow", "quagmire_shadowwaxwell", "暴食暗影秘典", "暴食暗影傀儡", "暴食麦斯威尔", "暴食暗影随从"]
tags: [prefab, creature, event, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_book_shadow.lua", "prefabs/quagmire_shadowwaxwell.lua", "prefabs/quagmire.lua", "prefabs/waxwell.lua", "standardcomponents.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的暗影秘典与暗影傀儡

## 快速判断

- 暴食有自己的暗影秘典（`quagmire_book_shadow`）和暗影傀儡（`quagmire_shadowwaxwell`）。两者沿用普通版的显示名键，原版标识仍分别来自各自的注册。[书工厂](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L23-L40) [傀儡工厂](../../../raw/current/scripts/prefabs/quagmire_shadowwaxwell.lua#L30-L47) [名称覆写](../../../raw/current/scripts/entityscript.lua#L846-L849)
- 书声明傀儡和 `shadow_despawn` 为依赖。公共脚本确认依赖与各自主端回调，具体召唤、跟随和消散条件要查暴食事件服务端。[书的依赖](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L7-L11) [模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86)
- 麦斯威尔按服务器游戏模式分支进入暴食主端模块。对应的世界与模式前提见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[角色分支](../../../raw/current/scripts/prefabs/waxwell.lua#L330-L340)

## 注册与构造

| 注册名与简中名 | 公共构造与主模拟分界 |
|---|---|
| `quagmire_book_shadow` 暗影秘典 | `fn` 使用物品物理、`book_maxwell` 的 `idle` 和 `waxwelljournal` 物品图声明，构造 `Transform`、`AnimState`、`SoundEmitter` 和网络，覆写名称为 `waxwelljournal`。主端调用书的 `master_postinit(inst)`。拾取、阅读和使用权限还须查组件装配。[资源](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L1-L5) [工厂与注册](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L13-L40) |
| `quagmire_shadowwaxwell` 暗影傀儡 | `fn` 联网，使用 `MakeGhostPhysics(inst, 1, .5)`，四面朝向，`wilson` bank、`waxwell_shadow_mod` build 和半透明黑色 `idle`。斧子来自 `swap_object` 的符号替换。公共分支预置 `scarytoprey`、`shadowminion`、`NOBLOCK` 并覆写名称为 `shadowwaxwell`，主端调用傀儡的 `master_postinit(inst)`。[工厂与注册](../../../raw/current/scripts/prefabs/quagmire_shadowwaxwell.lua#L8-L47) [幽灵物理](../../../raw/current/scripts/standardcomponents.lua#L485-L498) |

`GetBasicDisplayName` 读取覆写的 `STRINGS.NAMES`，对应 `WAXWELLJOURNAL` 的“暗影秘典”和 `SHADOWWAXWELL` 的“暗影傀儡”。[名称消费者](../../../raw/current/scripts/entityscript.lua#L687-L692) [秘典译文](../../../raw/current/scripts/languages/chinese_s.po#L354715-L354717) [傀儡译文](../../../raw/current/scripts/languages/chinese_s.po#L352035-L352037)

## 关联机制导航

| 入口 | 接线及边界 |
|---|---|
| 世界加载与书的依赖 | 两个暴食文件都在加载清单。暴食世界把书列为角色专属依赖，书声明傀儡及 `shadow_despawn`。实际生成要在对应 Lua 回调中继续查，FX 本体见 [[reference/prefabs/shadow_despawn#关联机制导航|暗影消散]]。[书加载](../../../raw/current/scripts/prefablist.lua#L973) [傀儡加载](../../../raw/current/scripts/prefablist.lua#L1015) [世界依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L98-L102) [书依赖](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L7-L11) |
| 麦斯威尔的模式接线 | 角色收集 `TUNING.GAMEMODE_STARTING_ITEMS`，公开 `QUAGMIRE.WAXWELL` 表为空。服务器模式是 `quagmire` 时，角色主端另调事件模块 `prefabs/waxwell` 的 `master_postinit`，授书的最终渠道待核验。[角色起始物品表读取](../../../raw/current/scripts/prefabs/waxwell.lua#L25-L30) [暴食配置](../../../raw/current/scripts/tuning.lua#L3505-L3518) [角色主端](../../../raw/current/scripts/prefabs/waxwell.lua#L330-L340) |
| 同名的普通生存玩法 | 普通版秘典的轮盘和傀儡的队伍逻辑见 [[reference/prefabs/waxwelljournal#轮盘法术与扣减|普通暗影秘典]] 和 [[reference/prefabs/shadowwaxwell#生成队伍与理智|普通暗影傀儡]]。暴食两工厂的公开入口分别接自己的事件模块。[秘典回调](../../../raw/current/scripts/prefabs/quagmire_book_shadow.lua#L29-L37) [傀儡回调](../../../raw/current/scripts/prefabs/quagmire_shadowwaxwell.lua#L36-L44) |

## 待核验问题

按两注册的完整标识符在公开 `scripts/` 的 Lua 文件反查，命中载入、依赖、事件模块调用路径和注册。快照缺 `quagmire_event_server` 的角色、书和傀儡实现，书如何授予、施法与费用、傀儡的跟随或砍树行为、退场与 FX 的实际触发仍待核验。斧子符号只确认外观。[斧子符号](../../../raw/current/scripts/prefabs/quagmire_shadowwaxwell.lua#L20-L28) [事件模块路径](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖两个注册、显示名覆写、依赖、公共构造和角色模式分支。
- 授书、召唤、随从行为和实际退场未覆盖。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
