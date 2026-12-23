---
title: "月坛连接光效（moon_altar_link_fx）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "月坛连接移动生成器与月脉冲在地面生成的随机动画光效。"
aliases: ["moon_altar_link_fx", "moon_altar_link_fx_spawner", "月坛连接光效", "月脉冲光点"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/moon_altar.lua", "prefabs/moonpulse.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 月坛连接光效（moon_altar_link_fx）

## 快速判断

- 单一动画 FX，月坛连接线和月脉冲光点共同复用；连接与屏幕后处理由生成者负责。此页为单注册简单档；工厂端、播放和清理见 [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂流程]]。

## 注册与构造

| 注册名 | 工厂与差异 |
|---|---|
| `moon_altar_link_fx` | 通用表代理与本地动画实体；bank、build 均为 `moon_altar_link_fx`，`anim` 是无参函数，用 `math.random(3)` 拼出 `fx1` 至 `fx3`，无 `fn` 和 `sound`。[条目](../../../raw/current/scripts/fx.lua#L1956-L1960) |

简中 `.po` 定向检索未命中该注册名显示名键；中文为效果描述，非官方译名。

## 关联机制导航

| 生成者 | 触发与证据 |
|---|---|
| 月坛连接生成器 | 主模拟找到有效另一月坛时创建 `moon_altar_link_fx_spawner` 并设目标；生成器每 0.2 秒朝目标前进 3 单位，在新位置 y=0 生成 FX；距目标不大于 2 时移除生成器。FX 为落点式，不父挂。[触发](../../../raw/current/scripts/prefabs/moon_altar.lua#L392-L397)、[步进](../../../raw/current/scripts/prefabs/moon_altar.lua#L674-L696)、[端分界](../../../raw/current/scripts/prefabs/moon_altar.lua#L700-L709) |
| 月脉冲 | 非专用服本地后处理链的 `SpawnWisp` 在有效本地玩家周围以随机角度和 4～36 距离落点（y=0）；小波设 8 次，大波设 17 次，后续任务间隔为 0.04 加随机 0～0.07 秒。玩家不存在或失效时停止本次续排。[生成](../../../raw/current/scripts/prefabs/moonpulse.lua#L19-L35)、[波次](../../../raw/current/scripts/prefabs/moonpulse.lua#L44-L75)、[端分界](../../../raw/current/scripts/prefabs/moonpulse.lua#L191-L212) |

## 常见陷阱与限制

- 每次本地播放时通过 `FunctionOrValue` 取片段。旧版先播 `fx1` 再按阈值重播的逻辑已移除，不能把 `anim` 当作固定字符串，也不能依赖各端选中同一片段。[本地取值](../../../raw/current/scripts/prefabs/fx.lua#L140-L142)
- 月坛连接生成器是独立实体，不能将其到达后的移除误写成每个 FX 的移除；主模拟的代理约 1 秒后回池，本地光点正常在 `animover` 回池。月脉冲的非主模拟分支没有这项 1 秒任务。[分端](../../../raw/current/scripts/prefabs/fx.lua#L178-L204)，详见 [[reference/mechanisms/generic-fx-factory#关键流程|通用工厂流程]]。[生成器](../../../raw/current/scripts/prefabs/moon_altar.lua#L677-L696)

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394；核对注册字段、工厂与上述消费者；scripts 下按完整注册名及 `moon_altar_link` 检索，依赖声明不当生成点。未核验动画资源与模组动态生成。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-structure-index|建筑、装置与遗迹演出]]。

- 2026-12-20 按 Steam buildid 27519578 核对。月坛光点改由本地 anim 函数三选一。连接生成器自行移除，月脉冲还会在非专服端直接生成，代理的 1 秒任务只在主模拟安排。仅静态核对，未实机测试。
