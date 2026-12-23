---
title: "绚丽之门与天体传送门"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "绚丽之门响应固定模式的新角色出生。传送门用具在原地开启施工，交紫色月眼和月岩后改成天体传送门。地表成品接收月岩雕像，保存指定角色数据并进入重选。"
aliases: ["multiplayer_portal", "multiplayer_portal_moonrock_constr", "multiplayer_portal_moonrock", "绚丽之门", "天体传送门", "绚丽之门施工态", "绚丽之门怎么升级", "天体传送门换角色", "出生门复活"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/multiplayer_portal.lua", "prefabs/constructionplans.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "stategraphs/SGmultiplayerportal.lua", "components/playerspawner.lua", "components/constructionplans.lua", "components/moontrader.lua", "components/hauntable.lua", "map/static_layouts/default_start.lua", "map/static_layouts/cave_start.lua", "entityscript.lua", "gamemodes.lua", "actions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 绚丽之门与天体传送门

## 快速判断

- 绚丽之门负责固定出生模式的新角色登场表现。用传送门用具开工并交齐一枚紫色月眼、二十块月岩后换成天体传送门。地表成品收月岩雕像后尝试放下玩家和追随者的物品，门只保存重选接口给出的字段。作祟复活由世界设置单独控制。[出生接线](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L99-L126) [施工表](../../../raw/current/scripts/recipes.lua#L1534) [成品替换](../../../raw/current/scripts/stategraphs/SGmultiplayerportal.lua#L265-L283) [重选](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L355-L389) [复活开关](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L45-L53)

## 绚丽之门与角色生成

`multiplayer_portal` 为「绚丽之门」，地表默认开局与洞穴开局布局均有布点。三种世界态都挂 `multiplayer_portal` 标签，共用状态图和主模拟的玩家事件监听。出生点由 `playerspawner` 选定并将玩家放到指定坐标，读档或非固定模式走该组件自己的临时特效，固定模式新角色则发送 `ms_newplayercharacterspawned`。门收到后把角色染黑、暂时隐藏并禁用控制。12 帧后显示，再等 60 帧开始 14 帧渐亮，渐亮完成才还控制。门自身在不带施工状态标签时播出场动画。[注册](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L456-L459) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348755-L348757) [地表布局](../../../raw/current/scripts/map/static_layouts/default_start.lua#L98) [洞穴布局](../../../raw/current/scripts/map/static_layouts/cave_start.lua#L103) [共用接线](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L56-L126) [出生点](../../../raw/current/scripts/components/playerspawner.lua#L44-L78) [生成和特效分支](../../../raw/current/scripts/components/playerspawner.lua#L264-L298)

## 绚丽之门施工态

`multiplayer_portal_moonrock_constr` 是独立的施工态注册，共用转换前的实显「绚丽之门」。使用 [[reference/prefabs/blueprints#注册与构造|传送门用具]] 后，计划组件在原址生成施工态，移除旧门并发开工事件，动作移除用具后尝试开启建造。工地材料表为一枚紫色月眼和二十块月岩，进度函数把单件与成组材料分别计算。材料齐全并推进到第四阶段后，门播放最终揭示，最终动画结束才在原址生成天体传送门并移除施工态。读档用已有材料重算目标阶段。[施工注册](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L457) [覆盖名称](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L189-L193) [名称取值](../../../raw/current/scripts/entityscript.lua#L840-L850) [实显译名](../../../raw/current/scripts/languages/chinese_s.po#L348755-L348767) [计划映射](../../../raw/current/scripts/prefabs/constructionplans.lua#L73) [替换规则](../../../raw/current/scripts/components/constructionplans.lua#L20-L35) [动作](../../../raw/current/scripts/actions.lua#L4443-L4462) [进料表](../../../raw/current/scripts/recipes.lua#L1534) [阶段与恢复](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L215-L285) [最终替换](../../../raw/current/scripts/stategraphs/SGmultiplayerportal.lua#L265-L283)

## 天体传送门

- `multiplayer_portal_moonrock` 为「天体传送门」。地表主模拟父挂 [[reference/prefabs/impact#生成点父挂与清理|门投影]]，唤醒时立即向 8 距离内带 `moonportalkey` 的实体发送感应事件，此后每秒发送，休眠时撤任务。洞穴成品仍挂 `moontrader`，接收检查对钥匙返回 `NOMOON`。[成品注册](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L458) [实显](../../../raw/current/scripts/languages/chinese_s.po#L348760-L348762) [外观与标签](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L307-L330) [感应和门禁](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L333-L362) [主模拟接线](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L399-L425)
- 交出一份 [[reference/prefabs/moonrockidol#交给传送门角色重塑|月岩雕像]] 后，门发重选事件，尝试放下玩家及追随者的物品。随后通过 `SaveForReroll` 将选择性数据按用户 ID 暂存，并请求 `ms_playerdespawnanddelete`，由 `playerspawner` 走删除旧角色会话的分支。门会保存待迁移的数据，收到该用户的 `ms_newplayerspawned` 就调用 `LoadForReroll` 并清条目。恢复字段包括年龄、建造记录、宠物、地图、无缝换角组件以及仍由重选接口记录的诅咒物品。普通加入事件也会清掉残留待转数据。[扣一份用具](../../../raw/current/scripts/components/moontrader.lua#L18-L38) [交出处理](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L364-L397) [移除请求](../../../raw/current/scripts/components/playerspawner.lua#L151-L153) [删除会话](../../../raw/current/scripts/components/playerspawner.lua#L81-L102) [恢复和清理](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L413-L425) [重选数据字段](../../../raw/current/scripts/prefabs/player_common.lua#L1837-L1891)

## 出生门复活

三种形态共用 `portal_rez` 世界设置，默认取假。启用时加 `hauntable` 和 `resurrector`，设置变更时重读，关闭时移除。玩家鬼魂成功作祟后，复活结算走玩家的 `multiplayer_portal` 标签分支，传入 0.25 的生命上限惩罚并进入门复活动画。另可查 [[reference/prefabs/resurrectionstone|试金石]] 的独立使用记录。[世界设置读取](../../../raw/current/scripts/gamemodes.lua#L294-L296) [组件与设置变化](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L45-L54) [监听](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L99-L105) [鬼魂作祟事件](../../../raw/current/scripts/components/hauntable.lua#L82-L99) [复活分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L383-L390) [惩罚参数](../../../raw/current/scripts/tuning.lua#L2177)

## 验证记录

- Steam build 26474873 源码核对三态注册和名称、两种出生动画路径、施工材料、替换时序、地表钥匙与重选数据。
- 未穷举世界生成布局、联机重连与联机动画表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
