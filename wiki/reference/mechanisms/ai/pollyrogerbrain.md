---
title: "波莉·罗杰与咸狗行为树（pollyrogerbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查两型伙伴避险、替领袖拾物交付、跟随及咸狗沿近海游荡的优先级和门禁。"
aliases: ["pollyrogerbrain", "波莉行为树", "咸狗跟随", "波莉代捡", "咸狗近海游荡"]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/polly_rogers.lua, brains/pollyrogerbrain.lua, brains/braincommon.lua, simutil.lua, behaviours/follow.lua, behaviours/wander.lua, stategraphs/SGpolly_rogers.lua, stategraphs/SGsalty_dog.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 波莉·罗杰与咸狗行为树（pollyrogerbrain）

## 快速判断

[[reference/prefabs/polly_rogers|两种帽子伙伴]]实装同一个 `pollyrogerbrain`，按实际 `salty_dog` 注册名分出满盐抖盐和近海游荡。拾物及交付的动作提交时点见[[reference/stategraphs/SGpolly_rogers|两型状态图]]。 [共同加载](../../../../raw/current/scripts/prefabs/polly_rogers.lua#L23) · [波莉装配](../../../../raw/current/scripts/prefabs/polly_rogers.lua#L106-L113) · [咸狗装配](../../../../raw/current/scripts/prefabs/polly_rogers.lua#L226-L242) · [树优先级](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L95-L155)

## 先避险，再帮领袖拾物

- 图态 `busy` 时整组停评。其他时候先试两类惊慌，再按 3／6 与 5／10 的启动和停止距离配置顺序跑两个避敌节点。威胁标签要有 `hostile`，排除 `NOCLICK`、`invisible` 及领袖带 `player` 的跟随者。其后只有咸狗处在非海水点且盐数满两枚才送 `saltshake`。 [威胁和距离](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L25-L53) · [执行顺序](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L110-L132) · [盐阈值](../../../../raw/current/scripts/tuning.lua#L9163-L9164)
- 领袖存在且伙伴距其严格小于 15 时，才接管帮手子树。拾取分支还要 `readytogather`、伙伴库存有空位、领袖有自己已打开的库存。通用构造可先接受单有容器的领袖，但本配置用的地面查找仍要领袖库存。查找以领袖为中心，半径 15，从 `FindEntities` 返回的结果表尾端向前遍历，取首个合格候选。物品需可拾、可进容器、未被持有且领袖能接收，装备工具、容器、冒烟或燃烧的物品、领袖已选为拾取目标的物件和空陷阱等也排除。这里未启用采摘 `pickable`，合格陷阱走 `CHECKTRAP`，其他物品走 `PICKUP`。 [距领袖门槛](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L31-L39) · [帮手参数与分支](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L99-L106) · [拾物配置](../../../../raw/current/scripts/tuning.lua#L6788) · [波莉标志](../../../../raw/current/scripts/stategraphs/SGpolly_rogers.lua#L391-L443) · [咸狗标志](../../../../raw/current/scripts/stategraphs/SGsalty_dog.lua#L181-L194) · [拾物构造](../../../../raw/current/scripts/brains/braincommon.lua#L463-L519) · [候选过滤及遍历](../../../../raw/current/scripts/simutil.lua#L419-L500)
- 拾取节点未接管时，下一分支先试交付。玩家领袖须有开启的库存且能收至少一件，构造 `GIVEALLTOPLAYER`。无法交付时可给已有库存物构造 `DROP`，请求整叠掉落。`readytogather` 只门控拾取分支，交付与掉落仍受共同近距和忙碌条件。 [交付与掉落](../../../../raw/current/scripts/brains/braincommon.lua#L521-L563) · [两支优先关系](../../../../raw/current/scripts/brains/braincommon.lua#L594-L615) · [外围条件](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L110-L141)

## 跟随与近海游荡

- 帮手分支之后跟随，按三维距离计算最小／期望／最大值 0／6／8。首次求值时，未判为异平台且三维距离未超过 8，便可交给低优先分支。两型中只有咸狗启用平台跳跃，`Follow` 才会查它与领袖的平台是否不同，判为异平台也会开始接近。咸狗若已记到近海锚点且领袖离它严格小于 16，跟随回调交回空目标，给游荡分支机会。 [数值](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L10-L23) · [特殊跟随](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L132-L146) · [共用移动](../../../../raw/current/scripts/prefabs/polly_rogers.lua#L69-L73) · [咸狗跳平台](../../../../raw/current/scripts/prefabs/polly_rogers.lua#L221-L235) · [Follow 距离与门禁](../../../../raw/current/scripts/behaviours/follow.lua#L65-L129)
- 近海锚点以领袖为中心，无领袖则以自身为中心，从半径 8、6、4、2 的候选圈找海点，先试当前方位，再扩至圈上其余方位。咸狗以该点、范围 6 和海洋落点校验游荡。游荡拿不到合格点或高优先条件变化时，剩余分支可站定。 [候选圈和角度](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L55-L92) · [游荡与后备](../../../../raw/current/scripts/brains/pollyrogerbrain.lua#L142-L151) · [游荡实现](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- Steam build 26474873 静态核对共有树、候选拾取和交付、跟随及咸狗近海锚点。未运行游戏，未采样地图落点或批量物品争抢。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|AI 行为树]]。
