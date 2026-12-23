---
title: "动物足迹与可疑的土堆"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "调查可疑的土堆，按动物足迹的方向找下一堆。说明土堆何时刷新或消失、何时生成猎物，以及雨湿和怪物分支对追踪的影响。"
aliases: ["animal_track", "dirtpile", "动物足迹", "可疑的土堆", "调查土堆", "动物追踪", "狩猎足迹", "足迹被冲走", "土堆找猎物"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/animal_track.lua", "prefabs/dirtpile.lua", "prefabs/forest.lua", "components/hunter.lua", "components/riftspawner.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 动物足迹与可疑的土堆

## 快速判断

- 调查可疑的土堆会消耗该土堆。若它属于正在进行的狩猎且前方有可走方向，会显出动物足迹并在前方放下一堆，最后一堆则尝试生成猎物。足迹可检查，沿朝向找土堆即可。[调查](../../../raw/current/scripts/prefabs/dirtpile.lua#L10-L30)、[推进](../../../raw/current/scripts/components/hunter.lua#L526-L567)、[足迹朝向](../../../raw/current/scripts/components/hunter.lua#L440-L455)
- 刚出现的首堆和已经调查过至少一堆的狩猎有不同的失效条件。后者的调查间隔受降雨或世界湿度影响。[超时与远离](../../../raw/current/scripts/components/hunter.lua#L303-L365)

## 调查土堆与显出足迹

| 注册名 | 简中名 | 交互 |
|---|---|---|
| `dirtpile` | 可疑的土堆 | 可检查，交互动词为调查。普通激活和作祟均调用同一调查函数。对象没有匹配的狩猎时仍会在原地冒烟并移除。[构造与调查](../../../raw/current/scripts/prefabs/dirtpile.lua#L10-L30)、[组件](../../../raw/current/scripts/prefabs/dirtpile.lua#L57-L70)、[注册](../../../raw/current/scripts/prefabs/dirtpile.lua#L73)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L344885-L344887) |
| `animal_track` | 动物足迹 | 地面指向标记，可检查。创建后安排在 30 秒开始渐隐，渐隐约 15 秒后移除。土堆和足迹实体都不随存档持久化。[渐隐](../../../raw/current/scripts/prefabs/animal_track.lua#L5-L20)、[组件](../../../raw/current/scripts/prefabs/animal_track.lua#L65-L73)、[土堆存档标记](../../../raw/current/scripts/prefabs/dirtpile.lua#L69)、[注册](../../../raw/current/scripts/prefabs/animal_track.lua#L78)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L341410-L341412) |

狩猎组件按调查坐标匹配某条狩猎当前最后一堆，并把本次操作者记为当前追踪者。产生足迹前先尝试一个指向可走点的方向，成功才计一个节点；这一方向用于下一堆或末端猎物。若此步找不到方向，狩猎重置。带爪痕的土堆周围还可能摆数个装饰性爪印，摆放时各自检查地块，这些印记不增加节点数。[位置匹配与推进](../../../raw/current/scripts/components/hunter.lua#L526-L567)、[方向](../../../raw/current/scripts/components/hunter.lua#L228-L244)、[计数与旋转](../../../raw/current/scripts/components/hunter.lua#L440-L455)、[爪印摆放](../../../raw/current/scripts/components/hunter.lua#L172-L199)

## 踪迹放置与中断

- 地表森林世界挂有 [[reference/components/hunter]]。冷却结束后按 2 秒周期尝试，随机从不在追踪、离其他狩猎足够远的合格玩家里挑选一人。候选所在点要有可见地面、存在当前区域，且区域没有 `nohunt` 或 `moonhunt` 标记。在该玩家附近找到可走方向才放首堆。这条链的调查节点数随机为 6–12。[世界接入](../../../raw/current/scripts/prefabs/forest.lua#L661)、[间隔与节点范围](../../../raw/current/scripts/components/hunter.lua#L19-L24)、[冷却后周期](../../../raw/current/scripts/components/hunter.lua#L81-L98)、[开始狩猎](../../../raw/current/scripts/components/hunter.lua#L246-L273)、[候选](../../../raw/current/scripts/components/hunter.lua#L275-L291)、[选择](../../../raw/current/scripts/components/hunter.lua#L334-L356)
- 已成功显出至少一枚主线足迹时，自上一堆放下起，正在下雨或世界湿度大于 15 时，超过 22.5 秒即达到失效条件，其余情形为超过 37.5 秒。实际移除发生在周期检查。首堆尚未推进时不走雨湿超时分支。有待查土堆但离它小于 200 单位的可见玩家实体一个也没有时，土堆会移除，保留的狩猎槽位短暂冷却后再找机会。[超时与距离检查](../../../raw/current/scripts/components/hunter.lua#L303-L365)、[移除与槽位](../../../raw/current/scripts/components/hunter.lua#L62-L79)、[短冷却](../../../raw/current/scripts/components/hunter.lua#L110-L128)、[30 秒时段](../../../raw/current/scripts/tuning.lua#L19-L23)、[时段定义](../../../raw/current/scripts/tuning.lua#L62)、[距离设置](../../../raw/current/scripts/tuning.lua#L981-L985)、[范围判断](../../../raw/current/scripts/simutil.lua#L159-L172)

## 最终猎物

通常生成[[reference/prefabs/koalefant#足迹末端与季节|考拉象]]，冬季用冬装变体。若开局抽中怪物分支，则通常在座狼和[[reference/prefabs/spat#足迹落点与假尸伏击|钢羊]]之间随机。有活跃的月亮裂隙传送门且尚未击败相应变异座狼时，强制从首堆开始给出怪物踪迹。末端进入普通怪物分支时若仍满足该条件，则选座狼。春季雨天、且猎物落点位于沙暴区域时，伏特羊优先于这些普通分支。有效节庆神龛可以更早决定猎物，例如选择黏土座狼或蛇年灯笼生成器。[月裂隙门禁](../../../raw/current/scripts/components/hunter.lua#L46-L50)、[活跃月裂隙判定](../../../raw/current/scripts/components/riftspawner.lua#L307-L314)、[起始分支](../../../raw/current/scripts/components/hunter.lua#L251-L259)、[猎物优先级](../../../raw/current/scripts/components/hunter.lua#L368-L392)、[神龛有效条件](../../../raw/current/scripts/components/hunter.lua#L569-L575)

怪物分支还按追踪耗时给出 `PROP`、`SLEEP` 或 `SUCCESS` 行为值。这里仍会创建选出的实体，再把行为值和分数交给猎物的 `spawnedforhunt` 事件处理。[计分与事件](../../../raw/current/scripts/components/hunter.lua#L400-L437)

## 验证记录

- 以 Steam build 26474873 核对两个注册、译名、调查推进、地表放置、中断条件及末端选择。未运行游戏。
- 未覆盖所有特殊布点、各猎物的末端表现或模组改写。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
