---
title: "动能场扩展器与杠杆选择器（wagpunk_cagewall、wagpunk_lever）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "瓦格纳竞技场的围栏表现与拉杆。管理器在建造阶段完成后开放拉杆，拉动后进入首领阶段，由独立屏障实体实现阻挡和边界清理。"
aliases: ["wagpunk_cagewall", "wagpunk_lever", "wagpunk_arena_collision", "wagpunk_arena_collision_oneway", "动能场扩展器", "杠杆选择器", "竞技场拉杆", "杠杆选择器怎么触发", "竞技场围栏", "竞技场屏障怎么解除"]
tags: [prefab, building, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagpunk_cagewall.lua", "prefabs/wagpunk_lever.lua", "prefabs/wagpunk_arena_collision.lua", "components/wagpunk_arena_manager.lua", "components/activatable.lua", "componentactions.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 动能场扩展器与杠杆选择器（wagpunk_cagewall、wagpunk_lever）

## 快速判断

- 管理器确认竞技场建造完成后进入拉杆阶段，布置动能场扩展器并伸出杠杆选择器。玩家拉动可用的选择器后，世界事件通知管理器进入首领阶段。[建造门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L810-L835)、[状态转换](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1128-L1133)、[拉杆阶段](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1153-L1166)、[拉杆回调](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L5-L8)
- 动能场扩展器负责围栏升降、声音与检查入口。竞技场实际碰撞由两个单独生成的屏障实体承担，拉杆本身的障碍只随它自身的伸缩切换。[围栏构造](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L79-L110)、[拉杆伸缩](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L23-L65)、[管理器生成屏障](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1211-L1236)

## 注册与构造

### 动能场扩展器

`wagpunk_cagewall` 创建联网表现实体，初始隐藏交互（`NOCLICK`），主模拟挂 `inspectable` 并提供伸出、收回和带随机延迟的入口。管理器按围栏布局生成并定向各段，可为指定段开启循环音效。伸出后可检查，收回时恢复 `NOCLICK`。[注册](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L115)、[构造](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L79-L112)、[围栏伸出与收回](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L18-L68)、[布局、跟踪与音效](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L397-L419)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L354260-L354262)

### 杠杆选择器

`wagpunk_lever` 是单独联网实体，世界管理器的布景登记只含一个候选位置。初始为收回且无碰撞，主模拟使用 `activatable` 处理 `PULL`，伸出时恢复碰撞、允许激活并添加只检测活人的 `playerprox`，收回时关闭这三项。靠近和走远在 4 单位阈值通知管理器，供瓦格纳在拉杆旁的引导使用。[注册](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L115)、[初始构造](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L68-L110)、[靠近及伸缩回调](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L11-L65)、[距离常量](../../../raw/current/scripts/tuning.lua#L344)、[布点](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L110-L112)、[管理器承接靠近事件](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L722-L770)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L354270-L354272)

## 杠杆选择器怎么触发

1. 管理器在建造检查中要求两类摆放指示都已清除、已追踪首领实体且它的 `IsSocketed()` 成立，然后进入 `LEVER` 阶段伸出杠杆。这一步前的建造流程见 [[reference/prefabs/wagboss-constructionsite|战争瓦器人底座与建造套件]]。[检查](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L810-L835)、[建造状态](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1128-L1132)、[伸出杠杆](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1153-L1166)
2. 伸出的杠杆设置 `activatable.inactive = true`，因此有激活动作候选。主模拟的 `ACTIVATE` 复查组件是否允许激活，拉杆回调先发世界事件 `ms_wagpunk_lever_activated`，再收回拉杆。玩家靠近只通知引导逻辑，进度由拉动回调推进。[伸出时的标签状态](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L23-L36)、[动作候选](../../../raw/current/scripts/componentactions.lua#L142-L156)、[动作执行](../../../raw/current/scripts/actions.lua#L3096-L3108)、[组件判定](../../../raw/current/scripts/components/activatable.lua#L48-L68)、[拉动与靠近的回调](../../../raw/current/scripts/prefabs/wagpunk_lever.lua#L5-L20)
3. 世界管理器收到该事件时登记 `levered` 并排队检查。处于 `LEVER` 时这个标记推进到 `BOSS`，随后才安排围栏展开和生成碰撞、通知首领激活并登记场内玩家。完整状态与任务线见 [[reference/components/wagpunk_arena_manager#关键流程|竞技场管理器]]。[世界事件监听](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1853-L1859)、[拉杆结算](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1018-L1036)、[状态转换](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1153-L1166)、[首领开场](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1211-L1236)、[登记场内玩家](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1400-L1418)

## 竞技场屏障与清理

`wagpunk_arena_collision` 和 `wagpunk_arena_collision_oneway` 由另一个文件分别注册，作为主屏障和单向屏障使用。两者都由管理器在首领阶段按需生成，无独立简中名，也不单独存档。[双注册](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L374-L375)、[主屏障存档标记](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L244-L249)、[单向屏障存档标记](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L363-L369)、[管理器生成](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1217-L1229)

- 开打时，动能场扩展器各段至多延迟 0.4 秒播展开表现。独立的 `wagpunk_arena_collision` 提供静止碰撞网格，并在管理器创建它时检查边界带，处理命中条件的结构或墙。另一个 `wagpunk_arena_collision_oneway` 带碰撞后把对象尝试送入场内的回调。围栏的表现延迟和碰撞的生成是两条调用。[展开与碰撞的调用顺序](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1211-L1236)、[延迟](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L63-L68)、[筛查边界建筑](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L198-L214)、[碰撞网格](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L217-L232)、[进入场内逻辑](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L305-L339)、[另一屏障注册](../../../raw/current/scripts/prefabs/wagpunk_arena_collision.lua#L342-L375)
- 首领结算触发状态检查时，管理器安排场边各段收回，直接移除两个碰撞实体，并撤掉玩家战斗跟踪。原先伸缩不是两厂分别存下的状态，围栏只另存循环音效标记，管理器保存任务标记和实体 GUID，读档重挂后按竞技场进度检查。[关场处理](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1167-L1209)、[撤掉玩家跟踪](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1420-L1436)、[围栏存读档](../../../raw/current/scripts/prefabs/wagpunk_cagewall.lua#L71-L77)、[管理器保存](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1511-L1533)、[读档和重挂](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1627-L1647)

## 验证记录

- 2026-11-21，Steam buildid 26474873。核验两厂注册和简中名、拉杆装配与行动复查、世界事件、竞技场进入首领阶段与关闭时的对象清理。未运行游戏，未验证多人跨边界时的引擎碰撞和网络表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
