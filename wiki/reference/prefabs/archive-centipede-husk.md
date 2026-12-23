---
title: "哨兵蜈蚣壳（archive_centipede_husk）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "档案馆的哨兵蜈蚣壳可受击并缓慢回复。警戒光球接近时检查外壳至少有 66% 生命，成功附身会消耗光球并原处生成活蜈蚣。"
aliases: ["archive_centipede_husk", "哨兵蜈蚣壳", "哨兵蜈蚣壳怎么激活", "哨兵蜈蚣壳附身", "哨兵蜈蚣壳回血", "蜈蚣壳警戒光球"]
tags: [prefab, worldgen, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_centipede.lua", "prefabs/archive_props.lua", "brains/archive_securitypulsebrain.lua", "map/maze_layouts.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 哨兵蜈蚣壳（archive_centipede_husk）

## 快速判断

- 档案馆的哨兵蜈蚣壳是一具可受击、会回复的外壳。警戒光球靠近会尝试附身，通常只有生命比例至少 66% 的壳进入光球候选。[壳组件](../../../raw/current/scripts/prefabs/archive_centipede.lua#L481-L510)、[筛选](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L514)、[生命分档](../../../raw/current/scripts/prefabs/archive_centipede.lua#L351-L356)
- 附身事件消耗光球与旧壳，在原坐标生成新的[[reference/prefabs/archive_centipede#光球附身活体与死壳|远古哨兵蜈蚣]]。活体的死亡动画结束后又可在原处留下壳。[壳换活体](../../../raw/current/scripts/prefabs/archive_centipede.lua#L408-L421)、[活体换壳](../../../raw/current/scripts/prefabs/archive_centipede.lua#L319-L328)

## 外壳的生成与生命档位

`archive_centipede_husk` 实显「哨兵蜈蚣壳」。档案馆迷宫的 `creature_area` 放置函数每次以 20% 概率返回这一枚壳的候选。活体死亡动画回调另可生成，在原处保留朝向。[注册](../../../raw/current/scripts/prefabs/archive_centipede.lua#L519)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L341445-L341447)、[布置函数](../../../raw/current/scripts/map/maze_layouts.lua#L12-L18)、[死亡留壳](../../../raw/current/scripts/prefabs/archive_centipede.lua#L319-L328)

主模拟给壳挂 300 生命和每秒回复 1 点的计时。生命比例从高向低跨过 66%、33% 时切中、低外观，回升跨线时有对应恢复动画。伤害后的生命变动若低于 20% 会撤战斗组件，再低于 15% 才由该回调把生命拉回 15%。回升到至少 20% 会重新挂战斗组件。普通低血时可见的恢复与光球附身门禁是两处数值判断。[生命与回复](../../../raw/current/scripts/prefabs/archive_centipede.lua#L481-L510)、[默认生命](../../../raw/current/scripts/tuning.lua#L5730)、[外观和战斗组件](../../../raw/current/scripts/prefabs/archive_centipede.lua#L351-L406)

## 警戒光球的附身

1. 外壳带 `security_powerpoint`。巡行光球的大脑用这一标签与生命下限寻找引导目标。光球的实际附身检查再扫描自身半径 0.2 内，剔除生命比例低于候选阈值的对象，向剩余首个候选发 `possess`。手持路标导航仪可引导光球靠近，参见 [[reference/prefabs/archive_props#警戒光球与巡逻路点|警戒光球]]。[导航目标](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L118-L147)、[附身范围](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L427)、[范围接线](../../../raw/current/scripts/prefabs/archive_props.lua#L611-L612)、[筛选与事件](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L533)、[手持门禁](../../../raw/current/scripts/prefabs/archive_props.lua#L429-L446)、[导航仪译名](../../../raw/current/scripts/languages/chinese_s.po#L353995-L353997)
2. 外壳接收 `possess` 时只验来者存在且带 `power_point`，66% 门槛在普通光球的筛选侧。通过后移除来者，原位新建 `archive_centipede`（远古哨兵蜈蚣），令其进入 `spawn`，清掉壳的闲置任务后移除壳。[事件回调](../../../raw/current/scripts/prefabs/archive_centipede.lua#L408-L421)、[监听](../../../raw/current/scripts/prefabs/archive_centipede.lua#L501-L511)、[活体译名](../../../raw/current/scripts/languages/chinese_s.po#L341440-L341442)

## 验证记录

- 以 Steam build 26474873 核对外壳的注册、世界布置、受击回复、警戒光球筛选与原位换件。
- 未覆盖活体战斗全流程、外部强制移除或各地图概率叠加。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
