---
title: "格罗姆雕像（statueglommer）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "格罗姆雕像随满月夜状态管理可摘花和格罗姆。默认挖尽一次掉三块大理石，之后雕像留在原地，仍可放花。"
aliases: ["statueglommer", "格罗姆雕像", "格罗姆雕像怎么挖", "格罗姆雕像挖了还有花吗", "格罗姆雕像为什么不出花", "格罗姆雕像掉大理石"]
tags: [prefab, worldgen, loot, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/statueglommer.lua", "prefabs/glommer.lua", "map/static_layouts/deciduous_pond.lua", "components/worldstate.lua", "components/pickable.lua", "components/follower.lua", "components/leader.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 格罗姆雕像（statueglommer）

## 快速判断

- 挖尽格罗姆雕像会掉三块大理石。原雕像保留，满月夜的放花和采摘组件继续工作。[一次性采掘](../../../raw/current/scripts/prefabs/statueglommer.lua#L166-L177) [出产和挂载](../../../raw/current/scripts/prefabs/statueglommer.lua#L14-L20) [采掘与花位组件](../../../raw/current/scripts/prefabs/statueglommer.lua#L265-L282)

## 注册与采掘

`statueglommer` 实显「格罗姆雕像」，例如摆在落叶林池塘布局。雕像是带独立小地图标记的障碍。默认 `MINE` 工作量为 6 点，未挖尽且剩量小于一半时切换中档动画。挖尽固定掉三件[[reference/prefabs/basic-mineral-materials#获取途径与入栏路径|大理石]]，切到低档并移除 `workable` 与 `lootdropper`。雕像继续存在，检视 `EMPTY` 判断采掘组件是否已移除，花位由独立组件控制。[注册](../../../raw/current/scripts/prefabs/statueglommer.lua#L295) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352825-L352827) [布局](../../../raw/current/scripts/map/static_layouts/deciduous_pond.lua#L98) [障碍和地图](../../../raw/current/scripts/prefabs/statueglommer.lua#L216-L234) [基准工作量](../../../raw/current/scripts/tuning.lua#L856) [掉落表](../../../raw/current/scripts/prefabs/statueglommer.lua#L14-L20) [工作回调](../../../raw/current/scripts/prefabs/statueglommer.lua#L166-L177) [检视状态](../../../raw/current/scripts/prefabs/statueglommer.lua#L212-L214)

未挖尽时保存剩余工作量，读档刷新外观。完成态保存 `worked`，读档直接删去采掘与掉落组件，不重新发大理石。是否已处理本次满月另存 `spawned`。[完成标记与恢复](../../../raw/current/scripts/prefabs/statueglommer.lua#L179-L210) [组件存档开启](../../../raw/current/scripts/prefabs/statueglommer.lua#L274-L285)

## 满月夜的花与照明

- 雕像监听 `isfullmoon`，只有夜间且月相为满月时为真。满月入口见到已可摘的花会补灯并标记本次已处理。空架且尚未处理时，先记已处理再查本分片既有的 `glommerflower` 标签实体。找到就退回，因此即使该花随后消失，本次满月入口重复调用也不会重新放花。[世界条件](../../../raw/current/scripts/components/worldstate.lua#L72-L79) [月相变更](../../../raw/current/scripts/components/worldstate.lua#L89-L94) [满月入口](../../../raw/current/scripts/prefabs/statueglommer.lua#L84-L121) [初始化校正](../../../raw/current/scripts/prefabs/statueglommer.lua#L136-L152)
- 通过门槛后点灯，查首个 `glommer` 标签实体，未找到或它已死时尝试生成。新生格罗姆以雕像为跟随宿主，尝试落在半径基准 35 的可走偏移点，找不到落点就用雕像位置。复用已有格罗姆时维持原跟随关系。拿到格罗姆才清离场标记，接下来即使没有拿到也会调用 `Regen()` 让花位可采。正常采摘先生成花物品，找到格罗姆且其 `GetLeader()` 与花不同时，回调才转交跟随关系。花的携带和死态见[[reference/prefabs/glommer-flower|格罗姆花与格罗姆]]。[生成格罗姆](../../../raw/current/scripts/prefabs/statueglommer.lua#L70-L82) [补花](../../../raw/current/scripts/prefabs/statueglommer.lua#L101-L121) [采集物与回调](../../../raw/current/scripts/components/pickable.lua#L535-L557) [改绑](../../../raw/current/scripts/prefabs/statueglommer.lua#L158-L164)
- 满月夜结束会清空架上花、复位本次标记。只有查无带 `glommerflower` 标签的花时，才给找到的格罗姆写离场标记，实际移除还由格罗姆处理。雕像自身的跟随子体丢失也会清空花位。[收花与子体丢失](../../../raw/current/scripts/prefabs/statueglommer.lua#L123-L155) [格罗姆休眠离场](../../../raw/current/scripts/prefabs/glommer.lua#L43-L47)
- 照明使用 `lightval` 进度和 `islighton` 目标两个同步字段。变化时，两端各自在本地逐帧计算半径，在 6 帧内走完 0–0.75 的范围，主模拟同时控制灯的开关。`MakeEmpty()` 会走隐藏花和熄灯回调。采摘本身结算完将花位置为不可采，若转交的是登记在这座雕像上的跟随者，雕像的失去跟随者回调才会在采摘链中触发 `MakeEmpty()`。读档恢复已可摘的花时，会把照明补到亮端。[光半径更新和空花位](../../../raw/current/scripts/prefabs/statueglommer.lua#L22-L63) [清空花位](../../../raw/current/scripts/components/pickable.lua#L426-L436) [采摘结算](../../../raw/current/scripts/components/pickable.lua#L551-L581) [解除原跟随关系](../../../raw/current/scripts/components/follower.lua#L293-L314) [移除已登记跟随者](../../../raw/current/scripts/components/leader.lua#L170-L180) [雕像失去跟随者](../../../raw/current/scripts/prefabs/statueglommer.lua#L154-L164) [回调接线](../../../raw/current/scripts/prefabs/statueglommer.lua#L265-L272) [读档](../../../raw/current/scripts/prefabs/statueglommer.lua#L184-L198) [同步字段](../../../raw/current/scripts/prefabs/statueglommer.lua#L236-L257)

## 验证记录

- 已按 Steam build 26474873 核对注册、实显、一次性采掘、满月挂花、格罗姆跟随转交、照明和存读档。
- 未穷举多雕像并存时的查找先后，未复测花物品与跟随者的全部后续状态。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
