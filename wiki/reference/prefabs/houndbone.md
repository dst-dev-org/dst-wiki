---
title: "犬骨（houndbone）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "犬骨是可用锤子敲碎的地面遗骨。敲碎固定掉一个骨头碎片，仅第三种外观额外以基础 50% 概率掉犬牙。"
aliases: ["houndbone", "犬骨", "犬骨怎么敲", "犬骨掉落", "犬骨掉犬牙", "锤犬骨"]
tags: [prefab, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/houndbone.lua", "components/lootdropper.lua", "components/workable.lua", "map/rooms/forest/blockers.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 犬骨（houndbone）

## 快速判断

- 犬骨有 1 点锤击工作量。敲碎固定获得一个 [[reference/prefabs/boneshard|骨头碎片]]，仅第三种外观另掷一次 [[reference/prefabs/houndstooth|犬牙]]，基础概率为 50%。[工作量](../../../raw/current/scripts/prefabs/houndbone.lua#L78-L86)、[掉落表](../../../raw/current/scripts/prefabs/houndbone.lua#L13-L29)
- `houndbone` 的简中名为犬骨。地表的 Trapfield 房间会把它作为散布候选之一，此处也可散布 [[reference/prefabs/trap-teeth|犬牙陷阱]]。[注册](../../../raw/current/scripts/prefabs/houndbone.lua#L99)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L346750-L346752)、[布点例](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L150-L164)

## 锤击与掉落

1. 主模拟用 `math.random` 从 `piece1`、`piece2`、`piece3` 三种外观中抽一种。所有外观共用 100% 骨头碎片表。设置外观时会清空单体额外掉落，只有 `piece3` 重加一次犬牙机会。[选型、掉落](../../../raw/current/scripts/prefabs/houndbone.lua#L13-L29)、[工厂](../../../raw/current/scripts/prefabs/houndbone.lua#L78-L91)、[独立掉落表](../../../raw/current/scripts/components/lootdropper.lua#L82-L85)
2. 锤击做完触发掉落、石质破碎效果并移除实体。犬牙机会经掉落组件的概率函数修正，结算可取最近有效工作者的运气，固定骨头碎片不吃这一修正。[锤击终点](../../../raw/current/scripts/prefabs/houndbone.lua#L46-L52)、[工作者与完成](../../../raw/current/scripts/components/workable.lua#L145-L166)、[运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L202-L227)
3. 存档保存外观编号，读档据此恢复外观和对应掉落几率。旧存档若有 `anim`，优先尝试按其末位数字恢复，末位转不成数字则取第一种。[存读档](../../../raw/current/scripts/prefabs/houndbone.lua#L31-L44)

## 验证记录

- 以 Steam build 26474873 核对注册、译名、锤击完成回调、三外观掉落及旧档兼容。未运行游戏。
- 布点只核了地表 Trapfield 一例，未统计各世界的生成量。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
