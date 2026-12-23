---
title: "海上漩涡与漂浮物"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "巨型漩涡在洞穴分片可用时开放，焦点处理玩家和物品的跨片迁移，并磨损船只。洞穴海洋漂浮物接收迁移物品。出逃腿靴生成的漩涡传送门成对转移整船，落点受阻时先搜索附近水面。"
aliases: ["oceanwhirlbigportal", "巨型漩涡", "oceanwhirlbigportalexit", "海洋漂浮物", "oceanwhirlportal", "漩涡传送门", "漩涡去洞穴", "小漩涡传船", "漩涡出口受阻"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanwhirlbigportal.lua", "prefabs/oceanwhirlportal.lua", "prefabs/bootleg.lua", "components/oceanwhirlportalphysics.lua", "components/worldmigrator.lua", "components/shardtransactionsteps.lua", "components/itemstore.lua", "components/playerspawner.lua", "components/complexprojectile.lua", "components/inventory.lua", "components/map.lua", "componentutil.lua", "shardnetworking.lua", "map/rooms/forest/terrain_ocean.lua", "map/static_layouts/oceanwhirlbigportal.lua", "map/static_layouts/vault_lobby.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海上漩涡与漂浮物

## 快速判断

- [[reference/prefabs/ocean-whirlpools#巨型漩涡|巨型漩涡]]由洞穴分片状态控制，焦点触发玩家迁移、物品转移或船体扣血。接入需保留分片匹配与开放事件。[入口](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L231-L259) [分片](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L341-L361)
- [[reference/prefabs/ocean-whirlpools#海洋漂浮物|海洋漂浮物]]是洞穴接收点，有缓存物品才可翻找。[[reference/prefabs/ocean-whirlpools#漩涡传送门|漩涡传送门]]是在同一世界内成对转移整船的临时实体。接入时须给两端分别设置对方为出口，并保留阻塞检查。[接收点](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L513-L530) [成对](../../../raw/current/scripts/prefabs/bootleg.lua#L11-L21) [阻塞](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L62-L132)

## 注册与构造

| 注册名 | 简中名 | 原版入口 |
|---|---|---|
| `oceanwhirlbigportal` | 巨型漩涡 | 海洋区域配置 `OceanWhirlBigPortal` 静态布局，由布局放置。[注册](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L582) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349385-L349387) [配置](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L73-L79) [对象](../../../raw/current/scripts/map/static_layouts/oceanwhirlbigportal.lua#L57-L67) |
| `oceanwhirlbigportalexit` | 海洋漂浮物 | `vault_lobby` 布局放置。[注册](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L583) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349390-L349392) [对象](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L118) |
| `oceanwhirlportal` | 漩涡传送门 | 出逃腿靴投掷命中海面时，在实际落点和投掷时记录的目标点各生成一个，同次生成的两端互设出口。[注册](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L264) [译名](../../../raw/current/scripts/languages/chinese_s.po#L349395-L349397) [目标参数](../../../raw/current/scripts/components/complexprojectile.lua#L174-L176) [记录](../../../raw/current/scripts/prefabs/bootleg.lua#L47) [命中](../../../raw/current/scripts/prefabs/bootleg.lua#L50-L68) [配对](../../../raw/current/scripts/prefabs/bootleg.lua#L11-L21) |

## 巨型漩涡

- **打开与目标。** 迁移器按 `Caves` 分片名绑定，固定门号 `oceanwhirlbigportal`，隐藏常规迁移动作。目标可用事件打开漩涡，醒着时等待开启动画完成再启用牵引，休眠时直接启用。目标不可用或已满的事件关闭牵引。配置半径 14、焦点半径 4，焦点命中用距离扣去对象半个物理半径后比较。[绑定](../../../raw/current/scripts/shardnetworking.lua#L101-L115) [新门](../../../raw/current/scripts/shardnetworking.lua#L123-L137) [状态](../../../raw/current/scripts/components/worldmigrator.lua#L104-L124) [开关](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L165-L211) [配置](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L341-L361) [焦点判定](../../../raw/current/scripts/components/oceanwhirlportalphysics.lua#L222-L243) [常量](../../../raw/current/scripts/tuning.lua#L9002-L9006)
- **焦点分流。** 对未处于焦点冷却的对象先施加水效，再对仍有效的对象调用迁移。目标分片已绑定时，尚未开始离场的玩家发送跨片请求。可迁移的库存物品提交分片事务，仍携带迁移宠物或带 `irreplaceable` 标签的物品被拒绝。返回成功后，此对象的焦点冷却为 3 秒。返回失败时，带生命组件且未死的船每次扣最大生命的 10%，扣死便立即拆船。返回失败的其他对象走 `SinkEntity`。[焦点回调](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L227-L259) [物品门禁](../../../raw/current/scripts/components/worldmigrator.lua#L165-L195) [迁移请求](../../../raw/current/scripts/components/worldmigrator.lua#L198-L233) [伤害比例](../../../raw/current/scripts/tuning.lua#L9006)

## 海洋漂浮物

- **单向接收。** 出口的迁移器仍使用同门号，匹配来源分片名 `Master`，其出发开关长期关闭。接收查找按来源分片 ID 和门号匹配。玩家找到出口时优先落于附近可行走偏移，找不到偏移则落在出口位置。没有匹配出口且没有目标坐标时，才回退到默认出生点。[出口](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L559-L562) [门号与匹配](../../../raw/current/scripts/components/worldmigrator.lua#L134-L147) [玩家入口](../../../raw/current/scripts/components/playerspawner.lua#L242-L246) [落点](../../../raw/current/scripts/componentutil.lua#L1097-L1140)
- **翻找缓存。** 分片事务命中该出口时，将物品记录写入 `itemstore`。空缓存关闭翻找，单次从记录队首取最多 3 条。拾取者的物品栏打开且可见时走直接给物，否则将物品抛出。缓存达 30 条切大堆动画，取物上限保持 3 条。[接收](../../../raw/current/scripts/components/shardtransactionsteps.lua#L141-L155) [队首](../../../raw/current/scripts/components/itemstore.lua#L11-L33) [取物与外观](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L485-L530) [物品栏门禁](../../../raw/current/scripts/components/inventory.lua#L2015-L2017) [上限](../../../raw/current/scripts/tuning.lua#L9008-L9009)

## 漩涡传送门

- **选船。** 每 0.5 秒扫描一次。入口跟踪的阻挡船仍在 `6 + MAX_PHYSICS_RADIUS` 范围内时早退。出口未登记或仍跟踪阻挡船也早退。通过门禁后，从半径 6 内的 `boat` 对象选中第一艘未带临时避让标志的船。[门禁](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L10-L23) [扫描](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L62-L93) [任务](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L251-L255)
- **选落点。** 默认取搭档门位置。该点船缘触陆或邻域有阻挡实体时，在出口周边以 1 至 9 的半径逐圈找可游水偏移，候选须避开带 `groundhole` 标签的实体所划定的地面洞区、岸与阻挡实体。找不到点便保留船的原位置。本体与船上物品的碰撞实体在成功时一起移动，两端同时跟踪该船为阻挡船。船上玩家收到行程事件，距离超过阈值时刷新视角。进出口水花的实际生成位置见 [[reference/prefabs/splash_sink|沉没与单点水花]]。[落点检查](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L95-L133) [洞区标签](../../../raw/current/scripts/components/map.lua#L206) [洞区判定](../../../raw/current/scripts/components/map.lua#L214-L225) [移船与玩家表现](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L135-L174)
- **关闭。** 各端构造时启动半个世界日的计时，到点停止扫描并退出保存，播完关闭动画移除。[计时设定](../../../raw/current/scripts/tuning.lua#L7030) [构造](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L251-L257) [清理](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L177-L195)

## 验证记录

- 源码核验覆盖 3 个注册及简中名、布局与投掷来源、跨片开关和接收落点、物品缓存、整船配对及落点门禁。
- 未展开客户端波浪表现、分片事务重试和宠物随玩家迁移规则。
- 未运行游戏。

相关链接：[[reference/prefabs/role-tools|出逃腿靴]]、[[reference/components/worldmigrator|世界迁移器]]、[[reference/components/oceanwhirlportalphysics|漩涡牵引组件]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
