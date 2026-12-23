---
title: "回血与回饥饿增益（healthregenbuff、hungerregenbuff）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "彩虹糖豆的计时回血能续期并重排下一跳；牛奶帽装备后按吸收率和食物记忆定期回复饥饿，卸帽或装到模型时清理。"
aliases: [healthregenbuff, hungerregenbuff, 彩虹糖豆周期回血, 牛奶帽回饥饿, 持续回血, 定时回复饥饿]
tags: [prefab, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/debuff.lua, components/debuffable.lua, components/eater.lua, components/edible.lua, components/equippable.lua, components/foodmemory.lua, components/health.lua, components/hunger.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/hats.lua, prefabs/healthregenbuff.lua, prefabs/hungerregenbuff.lua, preparedfoods.lua, tuning.lua, widgets/hungerbadge.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 回血与回饥饿增益（healthregenbuff、hungerregenbuff）

## 快速判断

- 彩虹糖豆由食用回调申请持续回血。牛奶帽由装备回调给装备者申请持续回饥饿。两者都以注册名为目标上的登记键。[糖豆回调](../../../raw/current/scripts/preparedfoods.lua#L457-L477)、[装备回调](../../../raw/current/scripts/prefabs/hats.lua#L3006-L3013)
- 糖豆重新施加时重置计时和跳数节奏；牛奶帽效果没有自身的结束计时或续期回调，其宿主负责移除。两者检测食者或戴帽者的死亡，并在周期回调检查目标组件和玩家鬼魂标签。[回血工厂](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L31)、[回饥饿工厂](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L1-L54)、[卸下与模型转移](../../../raw/current/scripts/prefabs/hats.lua#L3015-L3036)

## 注册与构造

| 注册名 | 工厂与初始化 | 施加与撤除 |
|---|---|---|
| `healthregenbuff` | 主模拟隐形非联网 `CLASSIFIED` 实体，含 `debuff`、`timer`；`keepondespawn = true`。在构造时启动 `regenover`，附着到食者后启动周期任务。 | 食用 [[reference/prefabs/crockpot-jellybeans-and-powdercake|彩虹糖豆]] 后申请。到期、死亡、周期检查失败或移除键时停止并移除；同键续期重开计时器及周期任务。[注册与构造](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L33-L65)、[计时及附着](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L31)、[食用回调](../../../raw/current/scripts/preparedfoods.lua#L470-L476) |
| `hungerregenbuff` | 主模拟隐形非联网 `CLASSIFIED` 实体。附着时启动周期任务，并给佩戴者加同名标签。标签由效果实体的 `onremove` 监听移除。 | [[reference/prefabs/hats-event|牛奶帽]]的装备回调为本次装备的 `owner` 申请状态。卸下或装备到带 `equipmentmodel` 标签的模型时，对各自回调收到的 `owner` 清除状态，其具有 `foodmemory` 时才登记。宿主死亡或周期检查失败也会停用。同键没有额外续期动作。[注册与构造](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L1-L54)、[装备顺序](../../../raw/current/scripts/components/equippable.lua#L92-L107)、[卸下回调](../../../raw/current/scripts/components/equippable.lua#L115-L123)、[牛奶帽回调](../../../raw/current/scripts/prefabs/hats.lua#L3006-L3037)、[续期分发](../../../raw/current/scripts/components/debuff.lua#L53-L56) |

载入由 `prefablist` 指定两个文件。非主模拟若直接构造，两者均安排 0 秒后移除；两种效果的简中名称以实际宿主为准，`NAMES` 键对应彩虹糖豆和牛奶帽，两个状态无独立译名项。[回血加载](../../../raw/current/scripts/prefablist.lua#L551)、[回饥饿加载](../../../raw/current/scripts/prefablist.lua#L581)、[糖豆名](../../../raw/current/scripts/languages/chinese_s.po#L346930-L346932)、[牛奶帽名](../../../raw/current/scripts/languages/chinese_s.po#L341855-L341857)

## 关联机制导航

| 对象 | 实际结果与条件 | 入口 |
|---|---|---|
| 食用与挂接 | 成功吃下彩虹糖豆先结算食物三维，再请求增益；牛奶帽的触发点是主模拟的装备回调。两种请求均经过启用、存活与非鬼魂门禁，首次同键才生成实体。 | [食用顺序](../../../raw/current/scripts/components/eater.lua#L244-L276)、[食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186)、[请求门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[同键分派](../../../raw/current/scripts/components/debuffable.lua#L95-L120) |
| 生命回复 | 默认每 2 秒请求治疗 2 点，超时配置 120 秒。目标要有 `health` 且活着、未成鬼魂。实收受生命组件结算和生命上限约束。 | [回血](../../../raw/current/scripts/prefabs/healthregenbuff.lua#L1-L23)、[时间配置](../../../raw/current/scripts/tuning.lua#L19-L20)、[回复参数](../../../raw/current/scripts/tuning.lua#L194-L196)、[生命变化](../../../raw/current/scripts/components/health.lua#L614-L643)、[上限](../../../raw/current/scripts/components/health.lua#L566-L575) |
| 饥饿回复 | 每 5 秒请求 `3.90625 × 饥饿吸收率 × 食物记忆倍率` 点（默认常量）。目标要有 `health` 和 `hunger`，且活着、未成鬼魂。吸收率取 `eater.hungerabsorption`，食物记忆以 `hungerregenbuff` 为键，两项缺省均为 1。实收由 `hunger` 结算。 | [周期回调](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L1-L15)、[常量基准](../../../raw/current/scripts/tuning.lua#L19-L47)、[回饥饿配置](../../../raw/current/scripts/tuning.lua#L5661-L5663)、[记忆倍率](../../../raw/current/scripts/components/foodmemory.lua#L25-L55)、[饥饿结算](../../../raw/current/scripts/components/hunger.lua#L128-L144) |
| 饥饿表显示 | 饥饿计读取角色的 `hungerregenbuff` 标签；仍有饥饿空间时可显示上升箭头，同时命中损耗分支时改以百分比的近期变化判定方向。 | [标签注册／清除](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L17-L27)、[UI 判定](../../../raw/current/scripts/widgets/hungerbadge.lua#L14-L88) |

## 常见陷阱与限制

- 牛奶帽 0.5 天是帽子的腐坏配置，穿脱回调控制腐坏是否运行。持续回饥饿本体不挂 `timer`。其它施加者若共用这个键，应同时考虑牛奶帽卸下会清除该键。[帽子回调与组件](../../../raw/current/scripts/prefabs/hats.lua#L3006-L3063)、[保质配置](../../../raw/current/scripts/tuning.lua#L5661-L5663)、[回饥饿工厂](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L39-L51)
- 回饥饿将自身 prefab 名传作 `hunger:DoDelta` 的第三参。有 `hunger.redirect` 时，组件先调用该回调并返回，由回调决定效果。走内建结算时，第三参为真值 `ignore_invincible`，绕过无敌检查，传送中仍直接返回。[调用](../../../raw/current/scripts/prefabs/hungerregenbuff.lua#L5-L11)、[重定向和内建结算](../../../raw/current/scripts/components/hunger.lua#L128-L144)

## 验证记录

- 源码审阅（Steam build 26797476）覆盖注册、施加／撤除、周期门禁、默认量、同键逻辑和饥饿表。
- 未覆盖到期同帧结算、跨存档行为及多客户端显示实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
