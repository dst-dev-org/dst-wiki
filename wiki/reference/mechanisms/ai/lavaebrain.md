---
title: "岩浆虫与宠物行为树（lavaebrain、lavaepetbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查随从何时回熔岩池、挡路时如何选行动，以及宠物随尖牙持有者、饿急找灰和亲昵的优先顺序。"
aliases: ["lavaebrain", "lavaepetbrain", "岩浆虫行为树", "宠物岩浆虫行为树", "岩浆虫回池", "宠物岩浆虫找灰"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavae.lua", "prefabs/lavae_pet.lua", "brains/lavaebrain.lua", "brains/lavaepetbrain.lua", "components/follower.lua", "componentutil.lua", "components/sleeper.lua", "entityscript.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩浆虫与宠物行为树（lavaebrain、lavaepetbrain）

## 快速判断

[[reference/prefabs/lavae|同族两个本体]]各自装配 `lavaebrain` 与 `lavaepetbrain`，两个根优先节点均传参数 1。动作落帧见[[reference/stategraphs/SGlavae|共享状态图]]。 [随从接入](../../../../raw/current/scripts/prefabs/lavae.lua#L138-L146) · [随从树](../../../../raw/current/scripts/brains/lavaebrain.lua#L34-L45) · [宠物接入](../../../../raw/current/scripts/prefabs/lavae_pet.lua#L131-L142) · [宠物树](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L97-L127)

## 龙蝇随从

- `reset` 才开启最高优先级的回家动作。以自己为中心查半径 50 内的 `lava` 标签对象并随机取一，找不到就对自身缓冲 `GOHOME`。该 `DoAction` 的超时参数是 10 秒。此分支之后依次处理惊慌、攻墙、追击、站住。单纯没有敌人不启用回家分支。 [回池条件、目标及顺序](../../../../raw/current/scripts/brains/lavaebrain.lua#L11-L45) · [动作移除兜底](../../../../raw/current/scripts/actions.lua#L2957-L2976)

## 宠物的主人、觅食和亲昵

- 脑读 `follower:GetLeader()`，有尖牙持有者时优先用持有者，否则回退登记的尖牙。若所得对象有 `pocketdimension_container`，脑将其当作无主人。普通跟随的最小、期望、最大距离参数为 0／5／8。睡醒检查另读 `IsNearLeader`，这个函数比较跟随者与登记的尖牙，不走上述脑端选主函数。默认睡眠门之外还要求非满月、离登记领袖严格小于 7、饥饿高于 25%；默认唤醒门、离得不够近于 14 或饥饿不高于 25% 均可唤醒。 [脑的读主](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L7-L27) · [两种领袖读取](../../../../raw/current/scripts/components/follower.lua#L59-L61) · [距离取实际领袖](../../../../raw/current/scripts/components/follower.lua#L412-L414) · [道具持有者接线](../../../../raw/current/scripts/componentutil.lua#L1805-L1839) · [专用睡醒门](../../../../raw/current/scripts/prefabs/lavae_pet.lua#L23-L39) · [通用睡醒门](../../../../raw/current/scripts/components/sleeper.lua#L94-L111) · [严格近距](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)
- 惊慌优先。饥饿严格低于 5% 时才在跟随之前吃库存可食物，再从 12 内拾可捡且在有效地面、带 `edible_BURNT` 与 `_inventoryitem` 的候选，最后选同范围内 `canlight`／`fire`／`smolder` 对象做 `NUZZLE` 并在序列中等 10 秒。后一筛选排装备、离场／够不着及各类真实燃料标签。亲昵动作本身遇到有效目标只报成功，点燃与否由另外的火热机制决定。 [三类找食](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L29-L72) · [饥饿顺序](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L97-L117) · [亲昵动作](../../../../raw/current/scripts/actions.lua#L4077-L4082)
- 跟随之后还会试吃库存，再尝试面向主人。严格近于 2.5 的主人可进入等 4 秒的亲昵序列，请求动作时还须非忙碌、主人是玩家、饥饿严格高于一半，并过主人的运气掷骰。 [亲昵所有门](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L74-L91) · [根的后半](../../../../raw/current/scripts/brains/lavaepetbrain.lua#L115-L126)

## 验证记录

- Steam build 26474873 静态核对优先级、领袖／持有者来源、回池候选及动作链。未实机运行，未核热传播将各对象烧成灰的持续时间。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/boss-minions-index|首领随从行为树]]。
