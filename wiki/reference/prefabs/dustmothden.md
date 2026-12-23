---
title: "整洁洞穴（dustmothden）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古档案馆里的尘蛾巢。尘蛾吃下琥珀美食后修复巢穴，工时积满才能开采铥矿碎片，采空后还可再次修复。"
aliases: ["dustmothden","整洁洞穴","Tidy Hidey-Hole","尘蛾巢","尘蛾洞穴","尘蛾修巢","整洁洞穴挖铥矿"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/dustmothden.lua","languages/chinese_s.po","map/maze_layouts.lua","map/static_layouts/rooms/archive_keyroom/keyroom_1.lua","tuning.lua","worldsettings_overrides.lua","worldsettingsutil.lua","components/childspawner.lua","prefabs/dustmoth.lua","prefabs/dustmeringue.lua","brains/dustmothbrain.lua","stategraphs/SGdustmoth.lua","components/workable.lua","components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 整洁洞穴（dustmothden）

## 快速判断

- 职责与适用：整洁洞穴自然出现于远古档案馆。默认巢里可容一只尘蛾；新巢的矿工量是 0，尘蛾实际吃下琥珀美食并完成修巢后才可采。[档案馆布局](../../../raw/current/scripts/map/maze_layouts.lua#L180-L184)、[巢与挖矿初态](../../../raw/current/scripts/prefabs/dustmothden.lua#L131-L158)、[吃下后充能](../../../raw/current/scripts/prefabs/dustmoth.lua#L41-L66)、[修完](../../../raw/current/scripts/prefabs/dustmothden.lua#L51-L72)
- 优先使用：无矿时先确认尘蛾是否实际吃下琥珀美食，再查累计有效工时。[依据](../../../raw/current/scripts/prefabs/dustmothden.lua#L25-L72)
- 重要副作用：修巢需要累计四分之三天的有效作业时间。采完触发掉落，巢会留在原地并重新变成待修。掉落表基础值为 3～7 个铥矿碎片，另有 1% 的整块铥矿判定。[工时默认](../../../raw/current/scripts/tuning.lua#L5753-L5758)、[修巢计时](../../../raw/current/scripts/prefabs/dustmothden.lua#L25-L49)、[掉落表](../../../raw/current/scripts/prefabs/dustmothden.lua#L13-L23)、[采完](../../../raw/current/scripts/prefabs/dustmothden.lua#L75-L95)
- 修改边界：巢体的挖矿、修复者追踪和战利品都由主模拟配置，客户端显示地图标记和碰撞。[入口](../../../raw/current/scripts/prefabs/dustmothden.lua#L101-L174)

## 注册与构造

| 注册 | 构造与落点 |
|---|---|
| `dustmothden`、整洁洞穴 | 工厂唯一返回。档案馆部分区域按布局抽取巢，`keyroom_1` 静态布局也有明确坐标对象。客户端可见小障碍、结构标签与地图图标。主模拟接子体生成、挖矿、计时、修复者追踪与战利品。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L345180-L345182)、[随机区域](../../../raw/current/scripts/map/maze_layouts.lua#L37-L46)、[静态物件](../../../raw/current/scripts/map/static_layouts/rooms/archive_keyroom/keyroom_1.lua#L482-L492)、[工厂](../../../raw/current/scripts/prefabs/dustmothden.lua#L101-L174) |

默认补充尘蛾周期为 10 天，放出基础周期为 1 个时段，最大池容量为 1。放出还经子体池与巢的活动条件；世界的 `dustmoths` 选项可改频率或容量。关闭时停用相应世界计时入口，新巢把初始巢内池压到零。[默认值](../../../raw/current/scripts/tuning.lua#L5753-L5758)、[设置覆盖](../../../raw/current/scripts/worldsettings_overrides.lua#L2266-L2294)、[巢体接线](../../../raw/current/scripts/prefabs/dustmothden.lua#L131-L142)、[世界计时](../../../raw/current/scripts/worldsettingsutil.lua#L31-L60)、[离屏门槛](../../../raw/current/scripts/components/childspawner.lua#L717-L719)

## 喂食、修复与复采

1. 给未充能、物品栏唯一一格为空的尘蛾送琥珀美食，食物先由尘蛾接收。只有实际进食的 `oneat` 才令它充能。行为树也能在符合条件时寻找地上的食物。修巢目标必须是它的有效住处，而且巢还不可开采；逃避威胁等高优先级行为可打断这条链。[尘蛾接收与充能](../../../raw/current/scripts/prefabs/dustmoth.lua#L41-L66)、[食物标签](../../../raw/current/scripts/prefabs/dustmeringue.lua#L20-L29)、[接线](../../../raw/current/scripts/prefabs/dustmoth.lua#L251-L277)、[目标选择](../../../raw/current/scripts/brains/dustmothbrain.lua#L44-L88)、[优先顺序](../../../raw/current/scripts/brains/dustmothbrain.lua#L109-L134)
2. 修巢状态通过目标检查后开始或恢复巢的 `repair` 计时，尘蛾离开修巢循环且巢仍有效时暂停并忘记当前修复者。到期切换为可采动画，将耗尽的工作量恢复到 5，并通知当时仍有效的修复者清除充能。读档会按保存的剩余挖矿工作量恢复外观和开采状态，已有修巢计时先暂停等待重新作业。[修巢状态](../../../raw/current/scripts/stategraphs/SGdustmoth.lua#L233-L317)、[计时和到期](../../../raw/current/scripts/prefabs/dustmothden.lua#L25-L72)、[尘蛾收尾](../../../raw/current/scripts/prefabs/dustmoth.lua#L58-L60)、[工作量默认](../../../raw/current/scripts/tuning.lua#L5753-L5758)、[读档](../../../raw/current/scripts/prefabs/dustmothden.lua#L84-L95)
3. 采完才调用 `DropLoot`。碎片有 3 个必出位和 0.75、0.5、0.25、0.25 四个额外判定位，基础期望 4.75 个。另有独立的铥矿位。概率位会读取最后施工者的运气。采完关掉可采状态并恢复待修外观，下一次修好能再次产出。[掉落表](../../../raw/current/scripts/prefabs/dustmothden.lua#L13-L23)、[概率结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)、[运气对象](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[施工者记录](../../../raw/current/scripts/components/workable.lua#L145-L165)、[采空](../../../raw/current/scripts/prefabs/dustmothden.lua#L75-L82)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `childspawner`、`worldsettingstimer` | 管尘蛾放出与补充，巢的新旧计时资料由世界设置接线维护 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[巢体接线](../../../raw/current/scripts/prefabs/dustmothden.lua#L97-L99)、[迁移与接管](../../../raw/current/scripts/worldsettingsutil.lua#L71-L121) |
| 尘蛾、`dustmeringue`、`refined_dust` | 尘蛾是巢的子体，琥珀美食负责启动修巢，尘土块用于烹饪；蓝图相关的喷嚏见食物页 | [[reference/prefabs/dustmoth#从喂食到修巢与喷嚏|尘蛾]]、[[reference/prefabs/dustmeringue]]、[[reference/prefabs/refined-dust]]。[尘蛾简中](../../../raw/current/scripts/languages/chinese_s.po#L345175-L345177)、[进食](../../../raw/current/scripts/prefabs/dustmoth.lua#L41-L66)、[子体](../../../raw/current/scripts/prefabs/dustmothden.lua#L131-L142) |
| 铥矿与铥矿碎片 | 用于远古设施和配方，巢矿位在采完时一起结算 | [[reference/prefabs/thulecite]]、[[reference/components/lootdropper]]。[掉落表](../../../raw/current/scripts/prefabs/dustmothden.lua#L13-L23) |

## 验证记录

- 核验唯一注册、简中、档案馆布局、世界设置、进食与修巢状态、暂停恢复、采矿掉落与复采。
- 未覆盖随机地图实际数量、尘蛾其他行为以及多只尘蛾同时修同一巢的表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
