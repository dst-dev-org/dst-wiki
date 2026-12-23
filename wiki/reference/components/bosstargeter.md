---
title: "bosstargeter 空文件与引用边界"
created: 2026-12-12
updated: 2026-12-20
type: component
size_class: simple
summary: "bosstargeter.lua 是空文件，当前脚本未检出同名引用。查理试炼的地刺逻辑读取 grouptargeter。"
aliases: ["bosstargeter", "bosstargeter.lua", "Boss 选敌", "空组件文件"]
tags: [component, ai]
dst_build: "steam-buildid:27519578"
sources: ["components/bosstargeter.lua", "entityscript.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_boss_trial.lua", "components/grouptargeter.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# bosstargeter 空文件与引用边界

## 快速判断

- [components/bosstargeter.lua](../../../raw/current/scripts/components/bosstargeter.lua) 实测为 **0 字节**，没有可引用的源码行、组件构造函数或选敌逻辑。不能据文件名推定有可挂载的 Boss 组件。
- 查理试炼的地刺逻辑读取 [charlie_boss](../../../raw/current/scripts/prefabs/charlie_boss.lua#L1058) [实际挂载](../../../raw/current/scripts/prefabs/charlie_boss.lua#L954)的 `grouptargeter`。`OnDreadstoneSpikesTick` 检查 Boss、组件和生成状态，目标数大于零才遍历目标表。[消费端](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L560-L575) · [列表和计数接口](../../../raw/current/scripts/components/grouptargeter.lua#L105-L110)

## 常见陷阱与限制

- **文件存在不代表已挂载。** 对尚未挂载的组件，`AddComponent(name)` 经 `LoadComponent` 按名加载，再调用构造器并写入实例的 `components`。[按名加载](../../../raw/current/scripts/entityscript.lua#L52-L59) · [构造与登记](../../../raw/current/scripts/entityscript.lua#L632-L657)
- **检索边界。** 在本版整个 `scripts/` 下忽略大小写检索 `bosstargeter`、`boss_targeter`，未命中同名文本，包括直接 `AddComponent("bosstargeter")`、模块路径和字段访问。另查 Lua 中非常量参数的 `AddComponent`，读档时有按存档键 `k` 补挂的通用入口，要求组件缺失且相应表项设有 `add_component_if_missing`。这条路径本身没有指定该名字。[预加载和兼容分支](../../../raw/current/scripts/entityscript.lua#L1987-L2009)

## 验证记录

- 源码审阅：2026-12-12，Steam buildid 26797476。核对文件大小、全脚本同名引用、通用加载路径和查理试炼的实际目标组件。
- 未覆盖任意动态拼名、外部模组、实际存档及引擎内部调用。
- 游戏运行：未运行，未测试手动加载空文件的报错行为。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/components/topics/combat|装备战斗与投射物组件索引]]。
