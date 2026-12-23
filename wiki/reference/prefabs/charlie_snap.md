---
title: "暗影拍指（charlie_snap）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "玫瑰眼镜燃料呈现链的开场暗影拍指：黑剪影动画，工厂按 sounddelay 在本地启动后延迟 21 帧播放音效，提前回池会取消；升级或洞穴走实心变体，纯表现。"
aliases: ["charlie_snap", "charlie_snap_solid", "暗影拍指", "查理拍指", "夜手拍指", "拍指特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "componentutil.lua", "prefabs/charlieresidue.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影拍指（charlie_snap）

## 快速判断

- 职责与适用：温娜玫瑰眼镜的燃料呈现链开场表现（暗影之手"拍指"剪影），两注册；两款都用 `sounddelay = 21 * FRAMES` 延迟拍指声。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L247-L264)
- 优先使用：查"暗影拍指／查理拍指"选本页；呈现链全貌与 shadow_puff 步骤见 [[reference/prefabs/sand_puff|sand_puff 族]]。
- 重要副作用：本地表现复用池内的发声器。`sound` 指定 `meta4/shadow_snap/snap`，声音任务未执行就回池会被取消。[声音字段](../../../raw/current/scripts/fx.lua#L247-L255)、[调度](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[清理](../../../raw/current/scripts/prefabs/fx.lua#L11-L27)
- 修改边界：落点式（fuel 呈现时 y=2 高度）；动画是否重复未核验。[呈现链](../../../raw/current/scripts/componentutil.lua#L611-L615)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `charlie_snap` | 通用表，`sound` 和 `sounddelay` 交给本地工厂 | bank／build=`charliesnap`，anim=`snap`，共用 `Tint.BLACK`，`tintalpha=0.7`。[条目](../../../raw/current/scripts/fx.lua#L247-L255) |
| `charlie_snap_solid` | 同上协议 | 同资源、同延迟音效，**无 tintalpha**（全不透明黑）。[条目](../../../raw/current/scripts/fx.lua#L257-L264) |

两注册在简中 .po 均无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 通用表条目；差异仅 tintalpha | 同族同协议 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L247-L264) |
| 生成者：燃料呈现链 | 玫瑰眼镜残余物激活产出燃料后，`OnFuelPresentation1` 在对象周围 (x,2,z) 落点生成——**升级成功（激活 `winona_charlie_2` 且 `TryLuckRoll` 通过）或洞穴**选 `_solid`，否则普通版；25 帧后接 shadow_puff 步 | 服务端；呈现链完整语义见 sand_puff 族页 | [分派](../../../raw/current/scripts/componentutil.lua#L611-L615)、[升级判定](../../../raw/current/scripts/componentutil.lua#L617-L618)、[烟步](../../../raw/current/scripts/componentutil.lua#L606-L610)、[[reference/prefabs/sand_puff|sand_puff 族]] |
| 依赖声明 | charlieresidue（查理残余物）声明两注册 | 仅声明；快照内该文件无对应生成调用 | [声明](../../../raw/current/scripts/prefabs/charlieresidue.lua#L7-L8) |
| 资源 | bank／build=`charliesnap` | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L247-L264) |

## 典型接入

### 复用拍指表现

- 前提与选择：在主模拟按本次燃料是否升级及世界标签选名。工厂安排拍指声，无需在自定义回调中再加发声器。
- 生效与撤销：本地表现通常在 `animover` 回池并停声。主模拟约 1 秒后回收代理，燃料自身的下一步仍按 25 帧调度。[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[代理任务](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)
- 原版依据：[呈现链](../../../raw/current/scripts/componentutil.lua#L611-L615)。

```lua
local solid = upgraded or TheWorld:HasTag("cave")
local fx = SpawnPrefab(solid and "charlie_snap_solid" or "charlie_snap")
fx.Transform:SetPosition(x, 2, z)   -- 呈现高度 y=2
```

- 调整与验证：调整延迟要看 `sounddelay`，两款都已移除旧 `fn`。只改单款颜色时替换该项的 `tint`，避免原地改写共用向量。[共享黑色](../../../raw/current/scripts/fx.lua#L5-L8)

## 常见陷阱与限制

- **拍指声与下一段烟团分开计时。** 21 帧从本地表现启动算起，25 帧任务挂在燃料上。不能据此保证两段在所有客户端相隔 4 帧。[本地启动](../../../raw/current/scripts/prefabs/fx.lua#L178-L187)、[燃料任务](../../../raw/current/scripts/componentutil.lua#L606-L615)
- **边界：solid 选择含洞穴条件**：升级**或**洞穴世界都走实心变体；两条件是"或"不是叠加，别把洞穴条件套给 shadow_puff 步（那边仅升级，见 sand_puff 族页）。[分派](../../../raw/current/scripts/componentutil.lua#L611-L615)
- **边界：charlieresidue 仅有声明**：依赖声明不等于生成；快照内该文件未生成两注册。[声明](../../../raw/current/scripts/prefabs/charlieresidue.lua#L7-L8)
- **边界：动画是否重复未核验**：工厂按 `SetBankAndPlayAnimation` 播放 `snap`，未显式传循环参数。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。两款拍指声改由工厂按 sounddelay 延迟 21 帧，提前回池会取消。升级成功或洞穴选实色，后续烟团只看升级。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496。两注册配置（含 fn 延迟音效）、加载器协议、燃料呈现链分派与升级／洞穴条件、charlieresidue 声明辨析核验；.po 名称键定向核验无结果。未覆盖：`charliesnap` 动画资源内容、呈现链之外的潜在调用、晚加入时序。
- 游戏运行：未运行；拍指视觉与延迟音效未实测。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
