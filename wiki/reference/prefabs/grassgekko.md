---
title: 草壁虎（grassgekko）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查草壁虎从草丛出现、受惊掉草、断尾再生，以及草壁虎群的建立、聚集和读档。
aliases: [grassgekko, grassgekkoherd, 草壁虎, 草蜥蜴, 草壁虎怎么掉草, 草壁虎断尾, 草壁虎尾巴再生]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: [prefabs/grassgekko.lua, prefabs/grass.lua, prefabs/grassgekkoherd.lua, stategraphs/SGgrassgekko.lua, brains/grassgekkobrain.lua, map/rooms/forest/DLCrooms.lua, components/playerprox.lua, components/herdmember.lua, components/herd.lua, components/timer.lua, entityscript.lua, tuning.lua, languages/chinese_s.po, prefablist.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 草壁虎（grassgekko）

## 快速判断

- 草壁虎受惊进入 `scare` 后，要到第 4 帧仍有尾巴才会尝试掉一份草。计时两天到点只标记待长，进入空闲后才真正长回。[掉草帧](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L139-L169)、[计时回调](../../../raw/current/scripts/prefabs/grassgekko.lua#L46-L50)、[时长](../../../raw/current/scripts/tuning.lua#L3004-L3007)、[恢复](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L56-L72)、[长尾](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L208-L228)
- 草丛的变体、移植和触发规则见[[reference/prefabs/grass-saplings|草与树苗]]，破土时复制旧株位置、朝向及颜色的效果见[[reference/prefabs/grasspartfx|草屑特效]]。逃离候选见[[reference/mechanisms/ai/grassgekkobrain|草壁虎行为树]]，掉尾和异常状态见[[reference/stategraphs/SGgrassgekko|草壁虎状态图]]。[草丛变形回调](../../../raw/current/scripts/prefabs/grass.lua#L138-L161)
- 草壁虎群节点 `grassgekkoherd` 收拢已有草壁虎，周期繁殖配置在源码注释中。见[草壁虎群](#草壁虎群)。[群构造](../../../raw/current/scripts/prefabs/grassgekkoherd.lua#L16-L47)

## 注册与构造

`grassgekko` 官方简中名为草壁虎。先构造四向外观、网络和 `smallcreature`、`animal`、`plantcreature`、`grassgekko` 及 `herdmember` 标签。主模拟在 pristine 之后挂 `SGgrassgekko`、`grassgekkobrain`、生命、计时、近距感应、睡眠及群体成员。生命 150，基础行走 1、跑速 10，受电后的状态图可点燃自身。[工厂](../../../raw/current/scripts/prefabs/grassgekko.lua#L84-L118)、[组件](../../../raw/current/scripts/prefabs/grassgekko.lua#L120-L169)、[常量](../../../raw/current/scripts/tuning.lua#L3004-L3007)、[注册](../../../raw/current/scripts/prefabs/grassgekko.lua#L176)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L346150-L346152)

`grassgekkoherd` 由独立工厂 `fn` 注册，加载条目在 `prefablist.lua`。只建 Transform，带 `herd`、`NOBLOCK`、`NOCLICK`，挂 `herd`，无 Network、Brain 或 SG。精确检索简中 `.po` 未找到 `STRINGS.NAMES.GRASSGEKKOHERD`，本页用“草壁虎群”说明其职责。[群工厂](../../../raw/current/scripts/prefabs/grassgekkoherd.lua#L16-L47)、[加载](../../../raw/current/scripts/prefablist.lua#L523)

## 生成、掉尾与恢复

1. 部分地图房间直接配置 `grassgekko`。已移植草的变形入口另查是否仍可变、附近 20 半径内草壁虎数少于 6。通过后在草原位生成草壁虎并进 `emerge`，同处生成草屑并移除原草。[地图分布例](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L5-L16)、[到期变形](../../../raw/current/scripts/prefabs/grass.lua#L138-L161)、[密度](../../../raw/current/scripts/tuning.lua#L3015-L3016)
2. 跑动意图会触发受惊；受惊第 4 帧若有尾巴，尝试掉 `cutgrass` 并设无尾，开的 `growTail` 计时为 2 个游戏日。野外空闲、苏醒、受击回到跑步各有状态入口，受击第 5 帧可直接进 `run`，这种转换本身不会过掉尾帧。[跑动分派](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L16-L46)、[掉尾](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L139-L169)、[受击转跑](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L274-L290)、[时长](../../../raw/current/scripts/tuning.lua#L3004-L3007)
3. 到期移除计时项，再置 `tailGrowthPending`；进空闲后的 `regrow_tail` 入态完成复原。读档先恢复组件计时，再由实体 `OnLoad` 查 `growTail`；存在时隐藏尾巴并设无尾。生成时 `hasTail=true`，该工厂没有写入待长尾标志的保存回调，因而计时已到但尚未转入长尾的窗口存读后会按有尾初始化。[计时到点](../../../raw/current/scripts/components/timer.lua#L27-L34)、[标志与读档](../../../raw/current/scripts/prefabs/grassgekko.lua#L46-L50)、[初始化](../../../raw/current/scripts/prefabs/grassgekko.lua#L76-L81)、[初始有尾](../../../raw/current/scripts/prefabs/grassgekko.lua#L116-L118)、[工厂结束](../../../raw/current/scripts/prefabs/grassgekko.lua#L165-L176)、[组件存读](../../../raw/current/scripts/components/timer.lua#L122-L142)、[读档顺序](../../../raw/current/scripts/entityscript.lua#L2013-L2022)、[实际长尾](../../../raw/current/scripts/stategraphs/SGgrassgekko.lua#L208-L228)

## 睡眠、聚群和掉落

- 自然打盹要求未忙、没有领袖或敌对目标、近距感应未报告玩家、雨天有防雨条件，且距离上次醒来满足 30～120 秒的随机间隔。打盹设 20～40 秒，达到时长或无防雨而开始下雨可醒。近距感应设近 3、远 4，靠近会直接叫醒已睡者；这处按组件默认的可见玩家规则，未指定活体过滤。[测试函数](../../../raw/current/scripts/prefabs/grassgekko.lua#L52-L74)、[近距和睡眠装配](../../../raw/current/scripts/prefabs/grassgekko.lua#L131-L152)、[默认感应](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[时间常量](../../../raw/current/scripts/tuning.lua#L2987-L2990)
- 聚群行为见[草壁虎群](#草壁虎群)。
- 死亡共享表给 1 份叶肉与两条各 75% 基础概率的草。表在工厂挂载，与惊吓时的当前尾巴标志无关。[共享表](../../../raw/current/scripts/prefabs/grassgekko.lua#L17-L22)、[装配](../../../raw/current/scripts/prefabs/grassgekko.lua#L125-L129)

## 草壁虎群

- 草壁虎的 [[reference/components/herdmember|herdmember]] 指向 `grassgekkoherd`。地图生成和草丛变形都先生成草壁虎本体。默认启用的成员组件会在 8.1 秒后检查活着且缺有效群的成员，随后在它所在位置建群并招募附近草壁虎。[成员接线](../../../raw/current/scripts/prefabs/grassgekko.lua#L139-L142)、[地图](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L5-L16)、[草丛变形](../../../raw/current/scripts/prefabs/grass.lua#L138-L161)、[初始任务](../../../raw/current/scripts/components/herdmember.lua#L9-L29)、[建群门禁](../../../raw/current/scripts/components/herdmember.lua#L51-L61)
- [[reference/components/herd|herd]] 按 `grassgekko` 与 `herdmember` 标签在 40 范围内收拢，采用默认容量 12，中心更新范围为 20。组件也会尝试合并附近同类小群。入群写入 `knownlocations.herd`，草壁虎 Brain 用它当游荡中心，退群时清空。群工厂的 `periodicspawner` 配置整段被注释，招募针对已有成员。[群构造](../../../raw/current/scripts/prefabs/grassgekkoherd.lua#L22-L44)、[默认容量](../../../raw/current/scripts/components/herd.lua#L15-L24)、[标签](../../../raw/current/scripts/components/herd.lua#L59-L65)、[招募与合并](../../../raw/current/scripts/components/herd.lua#L151-L193)、[入群与退群](../../../raw/current/scripts/components/herd.lua#L101-L148)、[游荡中心](../../../raw/current/scripts/brains/grassgekkobrain.lua#L42-L48)
- 成员死亡或移除时从群登记移出，最后一名退出时删除群节点。保存时群保存成员 GUID，读档后只重连找到的成员。[事件](../../../raw/current/scripts/components/herd.lua#L5-L12)、[空群回调](../../../raw/current/scripts/prefabs/grassgekkoherd.lua#L27-L31)、[存读](../../../raw/current/scripts/components/herd.lua#L243-L266)

## 验证记录

- 源码审阅：Steam build 26474873 的注册、地图和草丛生成、掉尾与回长、睡眠及群体接线。
- Steam buildid 26797476 核对草壁虎群的注册、动态建群、成员清退、读档和繁殖注释。既有来源除 `.po` 外与 26474873 字节相同，`GRASSGEKKO` 的译值和行号一致。
- 未覆盖：全部地图房间、草屑美术与尸体后续采肉、临界时刻实机存档。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
