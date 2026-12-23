---
title: "栅栏击剑（fence_rotator）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "手持栅栏击剑通过右键动作旋转合格目标 45°，每次转动扣 1 次耐久，挥击也使用同一耐久。"
aliases: ["fence_rotator", "栅栏击剑", "Fencing Sword", "栅栏旋转工具", "栅栏击剑耐久"]
tags: [prefab, item, equipment, actions, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fence_rotator.lua", "components/fencerotator.lua", "components/equippable.lua", "components/finiteuses.lua", "components/weapon.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "prefabs/fence.lua", "fx.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 栅栏击剑（fence_rotator）

## 快速判断

- 职责与适用：用长矛 ×1、燧石 ×2 在 `SCIENCE_TWO` 科技制作的手持装备。装备后可右键旋转带 `rotatableobject` 的合格目标。官方简中名为「栅栏击剑」。[配方](../../../raw/current/scripts/recipes.lua#L606)、[装备槽](../../../raw/current/scripts/components/equippable.lua#L29)、[动作候选](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L345480-L345482)
- 优先使用：查目标条件看下文[旋转与耐久](#旋转与耐久)。给其他工具添加旋转能力时，调用与事件约定见 [[reference/components/fencerotator#关键接口]]。
- 重要副作用：默认加 45°；目标先转向，工具接到事件后扣 1 次，再在目标处生成旋转效果。初始 200 次，耗尽移除。[角度](../../../raw/current/scripts/tuning.lua#L6864)、[时序](../../../raw/current/scripts/components/fencerotator.lua#L5-L19)、[消耗](../../../raw/current/scripts/prefabs/fence_rotator.lua#L23-L27)、[耗尽回调](../../../raw/current/scripts/prefabs/fence_rotator.lua#L65-L69)、[初始次数](../../../raw/current/scripts/tuning.lua#L189)
- 修改边界：目标朝向由目标的 `SetOrientation`（若有）处理；右键候选、动作结算与工具耗损各有入口。[候选](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[执行](../../../raw/current/scripts/actions.lua#L5884-L5897)、[宿主回调](../../../raw/current/scripts/prefabs/fence_rotator.lua#L23-L27)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `fence_rotator` | `fn` 设置物品物理、漂浮、`fence_rotator` 与 `weapon` 等标签；`SetPristine` 后仅主模拟挂 `finiteuses`、`weapon`、`inspectable`、`inventoryitem`、`fencerotator`、`equippable` | 基础武器伤害 34，与 `wilson_attack` 共用基值。装备覆盖手持贴图，漂浮使用对应替换符号。[构造](../../../raw/current/scripts/prefabs/fence_rotator.lua#L29-L84)、[注册](../../../raw/current/scripts/prefabs/fence_rotator.lua#L87)、[伤害基值](../../../raw/current/scripts/tuning.lua#L31-L37)、[武器配置](../../../raw/current/scripts/tuning.lua#L381)、[手持](../../../raw/current/scripts/prefabs/fence_rotator.lua#L11-L21) |

## 旋转与耐久

- `EQUIPPED.fencerotator` 只为右键添动作：目标须带 `rotatableobject`，工具本身不能带 `fire` 或 `burnt`；有 `faced_chair` 标签的目标还须带 `cansit`。动作在玩家两端映射到 `doswipeaction`，结算时先处理拟态物揭露，再调用工具的 `fencerotator`。[候选](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[主模拟状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1692)、[客户端状态图](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L926)、[动作结算](../../../raw/current/scripts/actions.lua#L5884-L5897)
- 先检查目标是否提供 `SetOrientation`。组件会优先走围栏自身的方向处理，无此方法才直接改 `Transform`。直接调用 `Rotate` 时由调用方负责目标资格，组件只对空目标提前退出。[分派](../../../raw/current/scripts/components/fencerotator.lua#L5-L19)、[围栏转向](../../../raw/current/scripts/prefabs/fence.lua#L164-L194)
- 旋转的 `Use(1)` 由 `fencerotated` 的工具监听提交；挥击则由 `weapon` 的通用攻耗链提交同一 `finiteuses`（可受攻耗倍率与 `efficientuser` 影响）。末次旋转时目标已转向，耗尽回调移除工具，组件随后仍执行效果生成。[转向顺序](../../../raw/current/scripts/components/fencerotator.lua#L10-L19)、[旋转消耗](../../../raw/current/scripts/prefabs/fence_rotator.lua#L23-L27)、[耗尽回调](../../../raw/current/scripts/prefabs/fence_rotator.lua#L65-L69)、[零耐久处理](../../../raw/current/scripts/components/finiteuses.lua#L64-L86)、[攻击耗损](../../../raw/current/scripts/components/weapon.lua#L109-L120)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 入口 |
|---|---|---|
| 组件 `fencerotator`／`finiteuses` | 主模拟挂载。组件发事件，工具消费耐久 | [[reference/components/fencerotator]]、[[reference/components/finiteuses]]。[挂载与监听](../../../raw/current/scripts/prefabs/fence_rotator.lua#L65-L82) |
| 关联 Prefab `fence_rotator_fx` | 旋转后在目标位置生成 | [[reference/prefabs/junk_break_fx]]。[实际生成](../../../raw/current/scripts/components/fencerotator.lua#L17-L19)、[FX 定义](../../../raw/current/scripts/fx.lua#L2728-L2734) |

## 验证记录

- 源码审阅：Steam buildid 26797476，核对注册、译名、配方、端边界、右键条件、转向顺序及消耗。
- 未覆盖：各角色与技能对攻击耗损的具体修正，全部可旋转目标的清单。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/tools-field-index|装备·工具与野外实用]]。
