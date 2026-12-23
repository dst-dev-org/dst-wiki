---
title: "冰钓洞（icefishing_hole）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "大霜鲨竞技场在铺冰后生成冰钓洞。虚拟海面让海钓浮子在洞中落成，由竞技场管理器尝试挂鱼和累计收鱼。洞口检测进入的玩家并将其推出。"
aliases: ["icefishing_hole", "冰钓洞", "大霜鲨钓鱼点", "冰钓洞怎么钓鱼"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/icefishing_hole.lua", "prefabs/forest.lua", "components/playerprox.lua", "components/sharkboimanager.lua", "prefabs/oceanfishingrod.lua", "prefabs/oceanfishingbobber.lua", "components/oceanfishingrod.lua", "componentactions.lua", "componentutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 冰钓洞（icefishing_hole）

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]

## 快速判断

- 冰钓洞是大霜鲨竞技场中央的联网实体。海钓竿借 `virtualocean` 在洞口抛竿，浮子落定后由竞技场管理器负责出鱼并累计收鱼。鱼竿及正常回收流程见 [[reference/prefabs/fishing-tools#海钓竿海洋钓鱼链|海钓竿]]。[竞技场接线](../../../raw/current/scripts/components/sharkboimanager.lua#L559-L589) [虚拟海面落浮子](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L58)
- 洞口有实体碰撞，玩家进入探测半径还会触发击退。竞技场开战时清掉冰钓洞，再开始缩冰。海冰瓦片的血量和裂纹另见 [[reference/prefabs/oceanice-damage|海冰损伤标记]]，首领阶段见 [[reference/prefabs/sharkboi#生成与缩冰|大霜鲨竞技场]]。[洞口排斥](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L55-L85) [开战清洞](../../../raw/current/scripts/components/sharkboimanager.lua#L215-L222)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 关系及证据 |
|---|---|---|
| `icefishing_hole` | 联网地面实体，播放循环 `idle`，带独立小地图图标和半径 1.7 的三角网格碰撞。共同初始化设 `NOCLICK`、`pond`、`oceanfishingfocus`、`virtualocean`、`groundhole` 等标签。主模拟挂 `playerprox`，以 `AllPlayers` 模式检测进洞，近、远阈值同为 1.7。 | [外观与碰撞](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L87-L115) [标签](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L117-L128) [端分界与注册](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L130-L146) |

## 放置与收鱼

1. 地表世界加载工厂并挂 `sharkboimanager`。管理器先铺冰，进入 `CREATEDARENA` 时在竞技场原点生成钓洞，再为它接 `startfishinginvirtualocean` 和移除事件。单独生成的洞自带 `virtualocean` 标签和物理碰撞，浮子命中其范围时也可生成并发出通知。竞技场中的周期挂鱼和收鱼累计依赖管理器为该洞接线。[地表依赖](../../../raw/current/scripts/prefabs/forest.lua#L480-L482) [挂载](../../../raw/current/scripts/prefabs/forest.lua#L711-L712) [铺冰和排阶段](../../../raw/current/scripts/components/sharkboimanager.lua#L681-L699) [阶段切换](../../../raw/current/scripts/components/sharkboimanager.lua#L195-L212) [造洞与接线](../../../raw/current/scripts/components/sharkboimanager.lua#L636-L671) [工厂标签](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L121-L125) [浮子通知](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L59) [管理器事件注册](../../../raw/current/scripts/components/sharkboimanager.lua#L569-L589)
2. 海钓竿的准星可吸附带 `oceanfishingfocus` 的点，右键点抛竿候选要离钓手严格超过 2 单位。浮子实际落点再找 `virtualocean`，用该实体的物理半径检测落点是否在圈内。命中后生成浮子并接钓竿，然后给洞发 `startfishinginvirtualocean`。[准星](../../../raw/current/scripts/prefabs/oceanfishingrod.lua#L70-L96) [最小距离](../../../raw/current/scripts/componentactions.lua#L4-L13) [右键候选](../../../raw/current/scripts/componentactions.lua#L2169-L2185) [虚拟海面检查](../../../raw/current/scripts/componentutil.lua#L48-L64) [浮子落点与事件](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L59)
3. 管理器收到事件后按钓手每秒排一次挂鱼判定。基础机会为 20%，禁用首领或首领已生成时改为 5%，均经过 `LuckFormulas.SharkBoiSpawn`。通过后复查手持海钓竿和带 `fishinghook` 的当前目标，才在洞处造鱼并直接接竿。收鱼事件先清该玩家的钓鱼监听并累计竞技场次数，默认首次满 3 条且启用首领、阶段仍为 `CREATEDARENA` 才召出大霜鲨。停止钓鱼也会取消任务并解监听。[频率与基础机会](../../../raw/current/scripts/tuning.lua#L7024-L7026) [挂鱼、收鱼与停钓](../../../raw/current/scripts/components/sharkboimanager.lua#L456-L529) [运气公式](../../../raw/current/scripts/componentutil.lua#L2167-L2170) [钓竿发收鱼事件](../../../raw/current/scripts/components/oceanfishingrod.lua#L337-L357)

## 洞口排斥与读档

- 玩家新进入探测范围时，主模拟在洞口放 `splash_green_large`，向玩家发送伤害字段为 0 的重定向 `attacked` 事件和 `knockback`。同一玩家旧纠正任务会取消，新任务在 1 秒后复查洞是否有效以及该玩家是否仍在半径内，满足才改位置。玩家正好在圆心时走单独的 X 偏移分支。[进入探测](../../../raw/current/scripts/components/playerprox.lua#L9-L41) [排斥与纠正](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L55-L85)
- 管理器存洞的 GUID，读档能找回时重接。旧档若保存的是已弃用的单只首领字段、找到该首领且阶段为 `BOSSSPAWNED`，缺洞时会挪开原点附近符合条件的实体并补建。开战和强制清场各有移除入口。[存引用](../../../raw/current/scripts/components/sharkboimanager.lua#L791-L819) [补建与重接](../../../raw/current/scripts/components/sharkboimanager.lua#L849-L900) [开战](../../../raw/current/scripts/components/sharkboimanager.lua#L215-L222) [清场](../../../raw/current/scripts/components/sharkboimanager.lua#L365-L383)

## 验证记录

- Steam build 26797476 核对注册、碰撞与探测、海钓落点、管理器挂鱼、收鱼、清场及旧档接线。简中名称表未命中 `ICEFISHING_HOLE` 精确名称键，冰钓洞为用途描述。
- 未运行游戏。未量测引擎返回的网格物理半径、联机击退或旧档实场。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。
