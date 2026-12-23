---
title: "wavemanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "客户端水面波纹装饰管理器：围绕本地玩家按地皮类型每秒生成浪花/波光特效，支持注册遮挡物抑制生成。"
aliases: ["波浪管理器", "wavemanager", "水面波纹", "浪花生成"]
tags: [component, callback]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["components/wavemanager.lua", "prefabs/forest.lua", "prefabs/oceanwhirlbigportal.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# wavemanager

## 快速判断

- 职责与适用：森林世界专用、**仅非专用端（含房主）安装**（`if not TheNet:IsDedicated()` 分支）的世界组件；构造即 `StartUpdatingComponent`，OnUpdate 只在 `ThePlayer` 存在时围绕其 30～75（随相机距离）半径撒波纹特效。[安装](../../../raw/current/scripts/prefabs/forest.lua#L630-L640) [构造](../../../raw/current/scripts/components/wavemanager.lua#L179-L201)
- 优先使用：抑制某区域波纹用 `RegisterBlocker(inst, dist)`／`UnregisterBlocker(inst)`——原版大漩涡传送门用它清空周围浪花。[注册](../../../raw/current/scripts/components/wavemanager.lua#L229-L235) [消费者](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L96-L104)
- 重要副作用：按地皮表 `shimmer` 每类地皮每秒约 80 次尝试，乘全局 `shimmer_per_sec_mod` 与相机距离倍率（1x～1.5x）；浅、中、深水波光与岸浪共用 `ClientSleepableEntityPool`。直接创建非联网实体，按样式重设旋转、朝向、build 和动画，`animover` 回收。只包装旧注册的 PostInit 不会命中。[池与波光](../../../raw/current/scripts/components/wavemanager.lua#L3-L39)、[岸浪](../../../raw/current/scripts/components/wavemanager.lua#L42-L77)、[生成选择](../../../raw/current/scripts/components/wavemanager.lua#L156-L177)
- 修改边界：生成物落点必须 `canSpawn` 通过（地皮匹配＋不在任何 blocker 距离内）；`shimmer_per_sec_mod <= 0` 时组件自停，再置正值需重新 StartUpdating。[门禁](../../../raw/current/scripts/components/wavemanager.lua#L215-L227) [自停](../../../raw/current/scripts/components/wavemanager.lua#L266-L268)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `RegisterBlocker(inst, dist)`／`UnregisterBlocker(inst)` | `dist: number（半径）` | blockers 表按实体记距离，落点进入任一 blocker 半径即拒绝；注册方自管生命周期（原版漩涡在 onremove 也注销）。[实现](../../../raw/current/scripts/components/wavemanager.lua#L229-L235) [注销](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L144) |
| `shimmer` | 地皮表 | 按 `WORLD_TILES.OCEAN_*`（COASTAL_SHORE/COASTAL/BRINEPOOL/WATERLOG 走岸浪分支，SWELL/ROUGH/HAZARDOUS 走中/深水波光），字段 `per_sec`/`spawn_rate`/`tryspawn`。[表](../../../raw/current/scripts/components/wavemanager.lua#L182-L191) |
| `shimmer_per_sec_mod` | `number，默认 1.0` | 全局生成速率乘数；≤0 触发自停。[使用](../../../raw/current/scripts/components/wavemanager.lua#L247-L248) |
| `ripple_per_sec`／`ripple_idle_time` | `10`／`5` | 构造赋值后在本文件内无任何读取，属未接线字段。[定义](../../../raw/current/scripts/components/wavemanager.lua#L193-L194) |

## 常见陷阱与限制

- **只管本地表现：** 专服没有该组件，非专用主机也不能把本地波光当作联网玩法实体。[安装分支](../../../raw/current/scripts/prefabs/forest.lua#L630-L640)
- **岸浪朝向来自地块邻居：** `GetWaveBearing` 检查周围两圈地块，两圈均无陆地时返回 true（用波光），陆地过近或未满足近岸条件时返回 false 跳过，其余返回岸浪角度；它操作的是 tile 坐标而非实体位置。[求向](../../../raw/current/scripts/components/wavemanager.lua#L79-L154)
- **OnUpdate 无 ThePlayer 直接返回：** 主视角缺失（过场/专用逻辑）时静默不生成，不报错也不重试。[门禁](../../../raw/current/scripts/components/wavemanager.lua#L237-L243)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。非专服森林的三类波光与岸浪共用本地实体池，动画结束回收，旧注册钩子无法覆盖。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取组件（202 行），核验 forest.lua 安装分支与 oceanwhirlbigportal 的 blocker 消费。
- 结构检查：2026-10-28 validate_page.py 通过（本页）；validate_source_links.py --strict 本批 16 页通过。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
