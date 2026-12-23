---
title: "坠落云与线条（fallingswish_clouds 等）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "虚空坠落的普通云、快速云和线条三个通用表表现，以及公共状态、实体沉没和大霜鲨下沉各自的选名条件。"
aliases: ["fallingswish_clouds", "fallingswish_clouds_fast", "fallingswish_lines", "坠落云", "坠落线条", "虚空坠落特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "stategraphs/commonstates.lua", "ocean_util.lua", "prefabs/oceanwhirlbigportal.lua", "stategraphs/SGsharkboi.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 坠落云与线条（fallingswish_clouds 等）

## 快速判断

- 三名是通用表动画，普通云与线条可配对用于虚空落下，快速云用于 `abyss_drop` 状态；落下传送及伤害等状态不由 FX 自身实现。代理和本地实体的分工见 [[reference/mechanisms/generic-fx-factory#关键流程]]。
- 标题中文为按条目与调用语境核验的效果描述，非官方译名；`languages/chinese_s.po` 按三名检索无显示名键。

## 注册与构造

均用 bank `fallingswish`、build `falling_swish`，无 sound 字段。共同加载器见 [[reference/mechanisms/generic-fx-factory#关键接口]]。

| 注册名 | anim／fn 差异与证据 |
|---|---|
| `fallingswish_clouds` | anim `clouds`；fn `fns.FinalOffset1`。[条目](../../../raw/current/scripts/fx.lua#L3185-L3190)、[函数](../../../raw/current/scripts/fx.lua#L22) |
| `fallingswish_clouds_fast` | anim `clouds_fast`；fn `fns.FinalOffset1`。[条目](../../../raw/current/scripts/fx.lua#L3192-L3197) |
| `fallingswish_lines` | anim `lines`；fn 设 FinalOffset 1 与 `LAYER_BELOW_GROUND`。[条目](../../../raw/current/scripts/fx.lua#L3199-L3206) |

## 关联机制导航

| 生成者／触发 | 选名及落点 | 证据 |
|---|---|---|
| `CommonStates` 虚空下坠 | `abyss_fall` 有坠入动画时等 `animover` 且 `AnimDone()`，无动画时直接调 `DoVoidFall`。两路都受第五参数 `options.skip_vfx` 控制。入态传 `data.noanim` 为真还会跳过动画和这一步的普通云、线条。 | [生成](../../../raw/current/scripts/stategraphs/commonstates.lua#L2299-L2303)、[状态分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L2341-L2365) |
| `CommonStates` 的 `abyss_drop` | 停步、安排动画、停 Brain 后，仅在 `options.skip_vfx` 未启用时生成快速云。上一步的 `data.noanim` 不会单独屏蔽落地云。 | [进入](../../../raw/current/scripts/stategraphs/commonstates.lua#L2409-L2434) |
| `SinkEntity` 和旋涡 | `GetSinkEntityFXPrefabs` 在地图范围内先按 OceanTile 选水花，再对 `TileGroupManager:IsImpassableTile` 选 VOID 数组；`SinkEntity` 遍历生成普通云及线条，旋涡入口也用该选择器。地图外和其他瓦片回退旧海洋特效。 | [选择](../../../raw/current/scripts/ocean_util.lua#L188-L207)、[沉没](../../../raw/current/scripts/ocean_util.lua#L228-L232)、[旋涡](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L213-L221) |
| 大霜鲨 `TrySinking` | 所在点无可见地面且为非海洋无效地皮时，非鳍态在 y=0 生成普通云与线条后进入 `sink`。裸海面改用水花和涟漪。鳍态走 `fin_stop`，不走这两种落点分支。 | [地面判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L29)、[下沉](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L488-L508) |

## 常见陷阱与限制

- 三名均无条目 sound；屏幕、角色状态和声音的其他行为需查具体调用方。上述生成用落点坐标，不父挂；通用回收及服务端／本地边界见 [[reference/mechanisms/generic-fx-factory#常见陷阱与限制]]。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。坠入与落地都检查 options.skip_vfx，data.noanim 单独跳过坠入表现。大霜鲨非鳍态在无可见地面的非海洋无效地皮另生普通云和线。仅静态核对，未实机测试。
- 源码审阅：2026-11-01，Steam buildid 26335394。逐条核验 bank/build/anim/sound/fn；递归检索 `raw/current/scripts` 三个完整名及 `fallingswish` 前缀，追查 VOID 数组的消费者。未验证动画包与游戏中表现。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]。
