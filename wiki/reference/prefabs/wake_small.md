---
title: "游水尾迹（wake_small）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "联网的一次性地面动画。岩石大白鲨、鱿鱼和大霜鲨的水上移动状态周期生成，各调用方设置位置、朝向和缩放，动画结束移除。"
aliases: ["wake_small", "游水尾迹", "游泳水波", "鲨鱼水面尾迹"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wake_small.lua", "stategraphs/SGshark.lua", "stategraphs/SGsquid.lua", "stategraphs/SGsharkboi_water.lua", "prefabs/squid.lua", "prefabs/sharkboi_water.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 游水尾迹（wake_small）

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]

## 快速判断

- `wake_small` 的工厂负责播放一次尾迹动画并在主模拟收到 `animover` 时自清。移动状态图负责何时重复生成、每个尾迹的位置和角度。[工厂](../../../raw/current/scripts/prefabs/wake_small.lua#L6-L32) [移动消费例](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L177-L207)
- 退出对应移动状态时取消后续生成任务。已经生成的尾迹走自身动画收尾，调用方示例见下表。[鲨鱼退场](../../../raw/current/scripts/stategraphs/SGshark.lua#L574-L585) [鱿鱼退场](../../../raw/current/scripts/stategraphs/SGsquid.lua#L1010-L1017) [大霜鲨退场](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L196-L207)

## 注册与构造

| 注册名 | 工厂与端分界 | 证据 |
|---|---|---|
| `wake_small` | 带 Transform、AnimState 和 Network。`water_squid_wake` 为动画 bank 和 build，随机单次播 `wake1` 至 `wake3`，采用贴地朝向、背景层、排序 3 和 `fx` 标签。`SetPristine` 后主模拟接 `animover` 清理。 | [资源](../../../raw/current/scripts/prefabs/wake_small.lua#L1-L4) [工厂](../../../raw/current/scripts/prefabs/wake_small.lua#L6-L29) [注册](../../../raw/current/scripts/prefabs/wake_small.lua#L32) |

## 移动状态的调用

| 消费者 | 排程和落点 | 证据 |
|---|---|---|
| [[reference/prefabs/shark|岩石大白鲨]] | 跑动时间线第 0 帧检查 `swimming` 后每 0.25 秒生成。相对当前朝向向前偏 1 单位，保留原 Y，尾迹旋转取角色旋转减 90°，缩放为 `(1.35, 1.36, 1.35)`。 | [生成与参数](../../../raw/current/scripts/stategraphs/SGshark.lua#L538-L565) [取消任务](../../../raw/current/scripts/stategraphs/SGshark.lua#L574-L585) |
| [[reference/prefabs/squid|鱿鱼]] | 进入 `run` 时带 `swimming` 才每 0.3 秒生成。向前偏 1 单位，保留原 Y，旋转减 90°，使用工厂默认缩放。 | [生成与参数](../../../raw/current/scripts/stategraphs/SGsquid.lua#L937-L961) [取消任务](../../../raw/current/scripts/stategraphs/SGsquid.lua#L1010-L1017) |
| `sharkboi_water`（[[reference/prefabs/sharkboi#注册与构造|大霜鲨的独立水上实体]]） | `run` 每 0.25 秒生成，向前偏 2 单位，固定 Y 为 0，旋转减 90°，缩放为 `(2, 1, 1.6)`。`run` 自循环传递原任务，实际退出时取消仍在状态内登记的任务。 | [生成参数](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L7-L15) [创建、传递与取消](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L177-L207) |

## 验证记录

- Steam build 26797476 核对工厂、资源声明、三处字面生成、位置参数及清理。简中名称表未命中 `WAKE_SMALL` 精确键，游水尾迹为用途描述。
- 未运行游戏。动画实际时长和客户端画面未测。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 languages/chinese_s.po 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：页内 0 条指向变更文件的 Markdown 源码链接，正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。
