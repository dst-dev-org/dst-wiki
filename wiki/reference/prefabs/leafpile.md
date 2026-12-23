---
title: "落叶堆（leafpile）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "万圣夜落叶堆的秋季生成、小中大三档成长、留存与衰减。扫除整堆先选恶作剧、奖励或碎屑档，再按堆大小分配抽取次数。烧尽将抽出的每项产物换成灰烬。"
aliases: ["leafpile", "落叶堆", "万圣夜落叶堆", "扫落叶堆", "落叶堆掉落", "落叶堆灰烬"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/leafpile.lua", "prefabs/forest.lua", "components/leafpilemanager.lua", "components/sweepable.lua", "componentactions.lua", "actions.lua", "prefabs/witchbroom.lua", "prefabs/reskin_tool.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 落叶堆（leafpile）

## 快速判断

- 地表管理器在万圣夜活动开启且为秋季时启用补生，候选落点须在落叶林地皮上并通过占位、密度检查。已在场的堆可以留到冬季，扫除结算无需复查活动。[管理器宿主](../../../raw/current/scripts/prefabs/forest.lua#L692) [选点与放置](../../../raw/current/scripts/components/leafpilemanager.lua#L72-L99) [启用与衰减](../../../raw/current/scripts/components/leafpilemanager.lua#L127-L187) [扫除回调](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437)
- 可清扫的堆用带 `sweeper` 的工具扫出物品，地上产物随尺寸随机。烧尽则按同一抽取入口结算灰烬。[扫除](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437) [抽取](../../../raw/current/scripts/prefabs/leafpile.lua#L160-L214) [烧尽](../../../raw/current/scripts/prefabs/leafpile.lua#L272-L276)

## 注册与构造

`leafpile` 是地面实体，简中名「落叶堆」。工厂双端设置动画、小地图图标与雪层外观，在主模拟挂载 `inspectable`、`workable`、`sweepable`、`timer`、可燃与蔓延组件。散叶与碎裂表现另由 [[reference/prefabs/leafpile_spawn_fx|落叶堆特效族]] 承接。[注册](../../../raw/current/scripts/prefabs/leafpile.lua#L564-L567) [简中](../../../raw/current/scripts/languages/chinese_s.po#L347440-L347442) [公共端](../../../raw/current/scripts/prefabs/leafpile.lua#L480-L504) [组件](../../../raw/current/scripts/prefabs/leafpile.lua#L531-L554)

## 生成、成长与留存

- 活动与秋季由 `TryToEnable` 在初始化或秋季状态变化时共同判定。更新循环按缓存的 `enabled` 决定是否尝试放置，会试全图候选点与未在平台上的玩家附近。清扫和更新循环无逐次活动判定。停止补生且当前不是冬季时，管理器按间隔挑留存堆做 `Decay`。[放置路径](../../../raw/current/scripts/components/leafpilemanager.lua#L90-L125) [启用与更新](../../../raw/current/scripts/components/leafpilemanager.lua#L127-L187)
- 放置时若堆处于唤醒状态，会暂时隐藏并撤清扫标签。经过 59 帧的落叶视觉延时后显示并恢复标签。尺寸按小 → 中 → 大单向成长，前两段各在 `240±60` 秒范围内取新时长，到大档停止起表。尺寸也决定火焰档位和燃烧时长。[延时常量](../../../raw/current/scripts/prefabs/leafpile.lua#L71-L78) [显示](../../../raw/current/scripts/prefabs/leafpile.lua#L300-L327) [成长及起表](../../../raw/current/scripts/prefabs/leafpile.lua#L373-L425) [配置](../../../raw/current/scripts/tuning.lua#L9828-L9829) [计时基数](../../../raw/current/scripts/tuning.lua#L19-L20) [随机偏移](../../../raw/current/scripts/util.lua#L547-L549)
- 非落叶林地皮上的堆会被清理。`Decay` 对睡眠实体直接移除，对唤醒实体取消登记、撤清扫候选后播衰减动画。堆本身保存尺寸与造型，管理器保存登记引用，载入后按 GUID 重新登记。[地皮检查](../../../raw/current/scripts/prefabs/leafpile.lua#L278-L297) [改地皮监听](../../../raw/current/scripts/prefabs/leafpile.lua#L556-L562) [清理与衰减](../../../raw/current/scripts/prefabs/leafpile.lua#L343-L361) [堆的存读档](../../../raw/current/scripts/prefabs/leafpile.lua#L464-L478) [登记恢复](../../../raw/current/scripts/components/leafpilemanager.lua#L191-L215)

## 清扫与烧毁

右键动作在工具具备 `sweeper` 且目标带 `sweepable` 时提供 `SWEEP`。女巫扫帚挂载该组件，清洁扫把在万圣夜活动开启时构造才挂载。执行端进入 `Sweepable:Sweep` 后先触发工具回调，再由落叶堆结算掉落、播碎裂并移除。放置和衰减时撤掉标签会隐藏普通清扫候选，`Sweep()` 本身不以该标签拦截直接调用。[动作候选](../../../raw/current/scripts/componentactions.lua#L1834-L1838) [执行入口](../../../raw/current/scripts/actions.lua#L7134-L7139) [工具接线](../../../raw/current/scripts/prefabs/witchbroom.lua#L186-L190) [扫把活动条件](../../../raw/current/scripts/prefabs/reskin_tool.lua#L401-L405) [组件](../../../raw/current/scripts/components/sweepable.lua#L16-L31) [宿主回调](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437)

| 尺寸 | 恶作剧 `TRICK` | 奖励 `TREAT` | 碎屑 `DEBRIS` | 奖励或碎屑抽取次数 |
|---|---:|---:|---:|---|
| 小 | 25% | 60% | 15% | 1 |
| 中 | 15% | 60% | 25% | 1，另有一次 50% 追加机会 |
| 大 | 5% | 60% | 35% | 1，另有两次各 50% 的追加机会 |

整堆只选一档，每次从同一档的权重表抽取。恶作剧固定抽一次，蜘蛛巢或青蛙池启用会分别加入蜘蛛或青蛙项。有可受惊的清扫者时，恶作剧有 25% 机会尝试惊吓，成功则替代该次产物。奖励档包含 [[reference/prefabs/halloweencandy|糖果]]、南瓜炸弹、[[reference/prefabs/trinkets|万圣夜饰品]]与 [[reference/prefabs/halloween-ornaments|万圣夜装饰]]。[基础池](../../../raw/current/scripts/prefabs/leafpile.lua#L81-L102) [蜘蛛与青蛙](../../../raw/current/scripts/prefabs/leafpile.lua#L123-L149) [选档与抽取](../../../raw/current/scripts/prefabs/leafpile.lua#L160-L214) [惊吓替代](../../../raw/current/scripts/prefabs/leafpile.lua#L217-L247) [概率常量](../../../raw/current/scripts/tuning.lua#L9830-L9834)

烧尽时以 `doer=nil` 调同一个掉落函数，抽中的每项换成灰烬，再移除堆。若直接清扫一个正在燃烧的堆，仍先检查恶作剧的惊吓替代，其余抽中项转灰烬。通用工作完成回调只播碎裂并移除，无抽取环节。[烧毁分支](../../../raw/current/scripts/prefabs/leafpile.lua#L217-L249) [烧尽](../../../raw/current/scripts/prefabs/leafpile.lua#L272-L276) [工作完成](../../../raw/current/scripts/prefabs/leafpile.lua#L428-L437) [工作与清扫接线](../../../raw/current/scripts/prefabs/leafpile.lua#L533-L539)

## 验证记录

- Steam buildid 26474873 源码核验了生成和选点、尺寸、清扫动作、掉落结算、衰减和留存记录。
- 未核验活动热切换表现、特殊情景的布点成功率、全部怪物仇恨行为及月雹结算。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
