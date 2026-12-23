---
title: "熔炉石化之书、召唤之书与石化碎屑"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "7 项注册。石化之书与召唤之书共用选点工厂，按公开读书状态提交，石化碎屑分联网代理与本地动画。实际石化和召唤由活动后置接线。"
aliases: [book_fossil, book_elemental, lavaarena_fossilizing, lavaarena_fossilizedebris, lavaarena_fossilizedebris1, lavaarena_fossilizedebris2, lavaarena_fossilizedebris3, 石化之书, 召唤之书, 石化碎屑, 召唤岩浆魔像, 熔炉读书]
tags: [prefab, item, fx, server-client]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: [prefabs/books_lavaarena.lua, prefabs/lavaarena_fossilizing.lua, prefabs/lavaarena.lua, prefablist.lua, entityscript.lua, actions.lua, stategraphs/SGwilson.lua, components/aoetargeting.lua, tuning.lua, prefabs/wickerbottom.lua, prefabs/waxwell.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉石化之书、召唤之书与石化碎屑

## 快速判断

- 石化之书（`book_fossil`）用普通地面瞄准盘，召唤之书（`book_elemental`）用召唤瞄准盘。两本书共用选点方式与 `book` 标签，活动后置按书型分开。[工厂与注册](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L34-L90)
- 复用石化碎屑的外观时，按固定变体、随机注册、石化控制实体区分入口。碎屑有独立的公共移除机制；石化控制实体交给活动后置。[代理工厂](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L51-L96) [石化入口](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L101-L121)
- 公共代码可查施法动作和角色初始配置。石化对象、效果持续、召唤物拥有者与实际施法消耗需要活动源码。[[reference/prefabs/event-dependencies#旧模式入口与世界选择|熔炉模式入口]] [活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

两份文件列在 `PREFABFILES`。书工厂 `MakeBook` 拼 `book_..booktype`，声明书身和手持交换动画，公共侧设置库存物理、`book`、`weapon`、`rechargeable` 和 `aoetargeting`。两个书型在端分界后调用对应活动后置。[书加载](../../../raw/current/scripts/prefablist.lua#L173) [石化加载](../../../raw/current/scripts/prefablist.lua#L647) [装配](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L34-L85)

| 注册名 | 工厂与变体差异 |
|---|---|
| `book_fossil` | `MakeBook("fossil", …)`，`reticuleaoe` 和拼接的 `reticuleaoeping`，主模拟走 `fossil_postinit`。依赖 `lavaarena_fossilizing` 和 `reticuleaoecctarget`。[依赖](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L1-L7) [调用与注册](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L76-L89) |
| `book_elemental` | `MakeBook("elemental", …)`，`reticuleaoesummon` 和 `reticuleaoesummonping`，主模拟走 `elemental_postinit`。依赖 `lavaarena_elemental` 和 `reticuleaoesummontarget`。[依赖](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L9-L15) [调用与注册](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L76-L90) |
| `lavaarena_fossilizing` | `fn` 建联网 Transform、SoundEmitter、`FX` 标签，主模拟调用活动 `master_postinit`。声明依赖随机碎屑注册。[依赖](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L6-L9) [构造与注册](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L101-L121) |
| `lavaarena_fossilizedebris` | `MakeFossilizeDebris` 接受空变体号并声明三个固定变体依赖；随机取 1–3 后把实例 prefab 名改为对应固定变体，覆盖显示键为 `lavaarena_fossilizedebris`。[命名](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L51-L65) [注册](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L91-L96) |
| `lavaarena_fossilizedebris1`、`lavaarena_fossilizedebris2`、`lavaarena_fossilizedebris3` | 同一工厂接收固定变体号；循环由 `NUM_DEBRIS_VARIATIONS = 3` 生成三项，最终 `unpack(ret)` 返回。[变体数](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L13) [注册循环](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L89-L96) [返回](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L121-L126) |

两件物品使用 `STRINGS.NAMES.BOOK_FOSSIL` 与 `BOOK_ELEMENTAL` 的简中译名。默认 `CASTAOE` 动作文本分别为「石化」和「召唤岩浆魔像」，实际界面可以由 `spellbook` 名称覆盖。[实体命名](../../../raw/current/scripts/entityscript.lua#L840-L849) [石化之书名](../../../raw/current/scripts/languages/chinese_s.po#L342615-L342617) [召唤之书名](../../../raw/current/scripts/languages/chinese_s.po#L342600-L342602) [动作名](../../../raw/current/scripts/languages/chinese_s.po#L395-L402) [动作键与覆盖](../../../raw/current/scripts/actions.lua#L4535-L4541)

## 关联机制导航

### 书本动作与施法产物

- 公共 `aoetargeting` 禁骑乘，手柄默认点从前方 7 向 0 每次退 .25，找到可通行且未阻挡的位置；若没找到，返回最后检查的点，交后续门禁判定。两书的联网落点 FX 名在依赖表，其实际生成需要组件设置 `targetprefab`。[[reference/prefabs/lavaarena-staffs-and-projectiles#公用施法门禁|公用施法门禁]] [选点](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L19-L31) [瞄准接线](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L64-L72) [目标 FX 门禁](../../../raw/current/scripts/components/aoetargeting.lua#L123-L132)
- 缓冲的 `CASTAOE` 进入主模拟状态图时，物品有 `book` 标签便进 `book`；施法者带 `canrepeatcast` 时经 `book_repeatcast` 进入。前置正常转入 `book2` 时传递书本特效 `book_fx` 和落点特效 `targetfx`，提前离场会清理有效特效。[动作分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1322-L1330) [读书前置](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10045-L10115) [特效接收](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10130-L10139)
- 读书道具有 `aoetargeting` 且未进已有 `spellbook` 法术函数分支时，`book2` 设置 `earlycast`，普通读书在该状态的第 19 帧、重复读书在第 13 帧调用 `PerformBufferedAction`。重施资格依赖组件的回调配置，动作失败会撤销资格。退场也清理仍由状态跟踪的有效特效。[提前施法与重施](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10195-L10252) [重施回调门禁](../../../raw/current/scripts/components/aoetargeting.lua#L90-L92) [退场](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10362-L10385)
- 石化之书声明石化控制实体依赖；召唤之书声明 [[reference/prefabs/lavaarena-summons#角色与施法物依赖|岩浆傀儡]] 依赖。每本书实际设置何种施法回调、是否生成声明中的对象和对象怎样退场，取决于各自活动后置。[依赖及选点](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L1-L31) [主模拟入口](../../../raw/current/scripts/prefabs/books_lavaarena.lua#L74-L82)

### 石化碎屑代理与本地清理

- 三个固定变体与随机注册共用联网代理工厂。非专用端排零延迟任务，从代理复制变换并建独立的本地 `sinkhole_spawn_fx` 动画，播放 `idle1` 至 `idle3` 之一，颜色恢复后取消着色任务，动画结束自删。主模拟的联网代理另设 `.3` 秒移除且不持久化。控制实体的持久化、生成碎屑和解除石化逻辑在活动后置待核。[着色与本地动画](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L15-L49) [代理调度与移除](../../../raw/current/scripts/prefabs/lavaarena_fossilizing.lua#L61-L83)

## 常见陷阱与限制

- 两本书都在熔炉世界依赖中。熔炉出生配置列石化之书给薇克巴顿和麦斯威尔，两角色分别按服务器模式设置 `starting_inventory`，新生成玩家才走发放；无库存槽时发放逻辑要求物品可装备并最终被持有。召唤之书的实际获取未在这条链证实。[世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L41-L42) [熔炉配置](../../../raw/current/scripts/tuning.lua#L3483-L3496) [薇克巴顿取表](../../../raw/current/scripts/prefabs/wickerbottom.lua#L20-L24) [薇克巴顿模式选择](../../../raw/current/scripts/prefabs/wickerbottom.lua#L67) [麦斯威尔取表](../../../raw/current/scripts/prefabs/waxwell.lua#L26-L30) [麦斯威尔模式选择](../../../raw/current/scripts/prefabs/waxwell.lua#L278) [新玩家](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1481) [发放逻辑](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L889)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 7 项注册、译名、选点和读书动作、碎屑本地表现与代理清理、石化之书发放入口。
- 未覆盖活动后置的命中、控制时长和抗性、召唤、冷却、掉落、存读档与清理。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
