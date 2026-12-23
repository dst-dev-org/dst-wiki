---
title: "芦苇（reeds）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "芦苇正常采摘产出一件采下的芦苇，留株按 pickable 计时长回，冬季暂停。植株被移除则另走世界再生，默认仅春季推进计时，再生位置受落点门禁。"
aliases: ["reeds", "芦苇", "芦苇采摘", "芦苇再生", "芦苇春季再生", "芦苇冬季", "挖芦苇"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/reeds.lua", "components/pickable.lua", "components/regrowthmanager.lua", "standardcomponents.lua", "components/burnable.lua", "componentactions.lua", "prefabs/books.lua", "simutil.lua", "tuning.lua", "map/rooms/forest/terrain_marsh.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 芦苇（reeds）

## 快速判断

- **采下的芦苇**来自地面芦苇的 `pickable`，正常采一次得到一件 `cutreeds` 并保留植株。采后补长与整株消失后的世界再生是两个计时器。 [产物与回调](../../../raw/current/scripts/prefabs/reeds.lua#L59-L76) · [默认数量](../../../raw/current/scripts/components/pickable.lua#L222-L227) · [世界再生接入](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639)
- **冬季仍可摘已有的成熟芦苇**。`MakeNoGrowInWinter` 暂停的是长回任务，`Pick` 的采摘许可独立判断。春季开始普通补长计时会缩短。 [冬季 helper](../../../raw/current/scripts/standardcomponents.lua#L830-L841) · [采摘和起表](../../../raw/current/scripts/components/pickable.lua#L535-L573) · [春季折算](../../../raw/current/scripts/simutil.lua#L563-L565)

## 注册与构造

`MakeReeds("reeds", "reeds", "reeds.png")` 生成世界植株。简中名称键 `NAMES.REEDS` 显示「芦苇」。示例分布在地表 `BGMarsh` 沼泽背景房间。工厂公共段挂地图图标、用 `grass` bank 和 `reeds` build 执行 `idle`，并设 `plant` 和 `silviculture` 标签。主模拟才初始化检视、采摘、燃烧和世界再生。 [注册](../../../raw/current/scripts/prefabs/reeds.lua#L79-L85) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L351360-L351362) · [沼泽分布](../../../raw/current/scripts/map/rooms/forest/terrain_marsh.lua#L13-L23) · [端分界](../../../raw/current/scripts/prefabs/reeds.lua#L30-L53) · [主要组件](../../../raw/current/scripts/prefabs/reeds.lua#L59-L76)

## 采摘后原株补长

成功采摘播放 `picking`，接 `picked`；长回时播放 `grow`，接循环 `idle`。有采摘者时产出一件 [[reference/prefabs/basic-gathered-materials#获取途径与入栏路径|采下的芦苇]]。原株的基准补长时间是 3 个完整世界日（1440 秒）。在春季新起表时，`SpringGrowthMod` 乘 0.75，即 1080 秒。 [动画](../../../raw/current/scripts/prefabs/reeds.lua#L15-L28) · [采摘接线](../../../raw/current/scripts/prefabs/reeds.lua#L59-L64) · [采摘者、数量与产物](../../../raw/current/scripts/components/pickable.lua#L450-L457) · [单产物](../../../raw/current/scripts/components/pickable.lua#L493-L512) · [起表](../../../raw/current/scripts/components/pickable.lua#L535-L573) · [世界日](../../../raw/current/scripts/tuning.lua#L19-L20) · [补长常量](../../../raw/current/scripts/tuning.lua#L1794) · [春季倍率](../../../raw/current/scripts/tuning.lua#L2294) · [春季换算](../../../raw/current/scripts/simutil.lua#L563-L565)

过冬时，`Pause` 保存已起表任务的剩余时间并取消任务。冬季刚摘下时，`Pick` 跳过起表。解除暂停时，有已存剩余时间便用它经春季系数换算后续跑。尚未有任务时走 `MakeEmpty` 重建补长计时。 [冬季 helper](../../../raw/current/scripts/standardcomponents.lua#L830-L841) · [暂停与恢复](../../../raw/current/scripts/components/pickable.lua#L147-L189) · [重建计时](../../../raw/current/scripts/components/pickable.lua#L426-L448) · [采摘起表门禁](../../../raw/current/scripts/components/pickable.lua#L551-L573)

## 植株移除后的世界再生

保留原厂监听而移除时，`onremove` 向世界提交 `beginregrowth`。例如燃烧完成时，默认回调会删除植株。管理器基准阈值是 5 个完整世界日（2400 秒），默认春季倍率为 1、其他季节为 0。到期按原点附近的新候选位置查同地皮、可种植性、道路、周边实体和玩家距离。玩家太近时留队稍后再试，其他落点条件失败时重新排计时。 [芦苇燃烧与再生接线](../../../raw/current/scripts/prefabs/reeds.lua#L69-L76) · [烧尽回调顺序](../../../raw/current/scripts/components/burnable.lua#L291-L298) · [默认燃烧回调](../../../raw/current/scripts/standardcomponents.lua#L166-L176) · [删除](../../../raw/current/scripts/standardcomponents.lua#L31-L44) · [移除监听](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639) · [入队](../../../raw/current/scripts/components/regrowthmanager.lua#L114-L128) · [再生类型](../../../raw/current/scripts/components/regrowthmanager.lua#L177-L181) · [阈值](../../../raw/current/scripts/tuning.lua#L3187-L3188) · [季节倍率](../../../raw/current/scripts/tuning.lua#L6053-L6054) · [选点](../../../raw/current/scripts/components/regrowthmanager.lua#L59-L105) · [计时和重试](../../../raw/current/scripts/components/regrowthmanager.lua#L225-L258)

## 关联机制导航

| 对象 | 实际接线 |
|---|---|
| [[reference/components/pickable#关键接口|pickable]]、`inspectable` | 主模拟挂载；工厂没有工作组件提供普通铲起移植。 [构造](../../../raw/current/scripts/prefabs/reeds.lua#L59-L76) · [工具候选](../../../raw/current/scripts/componentactions.lua#L2516-L2530) · [工作目标门禁](../../../raw/current/scripts/componentactions.lua#L3134-L3137) |
| [[reference/components/regrowthmanager#落点判定与队列行为|regrowthmanager]] | 世界队列负责整株移除后的重新生成。 [移除监听](../../../raw/current/scripts/standardcomponents.lua#L1627-L1639) · [再生类型](../../../raw/current/scripts/components/regrowthmanager.lua#L177-L181) |
| `fuel`、`burnable`、`propagator`、`hauntable` | 植株的 fuel 值与传给小型可燃 helper 的燃烧时长都取 `SMALL_FUEL`（15），并接上普通传播。作祟 helper 当前回调直接返回 false。 [接线](../../../raw/current/scripts/prefabs/reeds.lua#L69-L76) · [时间基数](../../../raw/current/scripts/tuning.lua#L19) · [燃料值](../../../raw/current/scripts/tuning.lua#L1684) · [燃烧参数用法](../../../raw/current/scripts/standardcomponents.lua#L166-L176) · [传播](../../../raw/current/scripts/standardcomponents.lua#L202-L212) · [作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| [[reference/prefabs/books-farming-and-research|应用造林学]] | `silviculture` 使未成熟芦苇可进入造林书候选。执行仍需满足 `FinishGrowing` 的有效补长任务门禁，冬季已经暂停且取消任务的芦苇过不了该分支。 [标签](../../../raw/current/scripts/prefabs/reeds.lua#L42-L43) · [筛选](../../../raw/current/scripts/prefabs/books.lua#L19-L20) · [选择与施用](../../../raw/current/scripts/prefabs/books.lua#L521-L545) · [实际完成](../../../raw/current/scripts/prefabs/books.lua#L84-L91) · [任务门禁](../../../raw/current/scripts/components/pickable.lua#L129-L145) |

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：构造与简中名、沼泽生成样例、采摘、季节停长、整株世界再生、造林书候选及当前执行门禁。
- 未覆盖：完整世界分布、全部自定义世界设置组合与跨季节存档实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
