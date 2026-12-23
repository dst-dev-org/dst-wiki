---
title: "水球溅落（waterballoon_splash）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "水球家族的水花表现：水球投射物命中（伴随加湿）与气球堆建成（给建造者加湿，基础值 20）两条生成路径；溅落本身纯表现无 fn。"
aliases: ["waterballoon_splash", "水球溅落", "水球水花", "水球命中表现"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "prefabs/waterprojectiles.lua", "prefabs/balloons_empty.lua", "languages/chinese_s.po", "componentutil.lua", "components/moisture.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 水球溅落（waterballoon_splash）

## 快速判断

- 职责与适用：水球家族共用的水花表现，单注册；两条生成路径（投射物命中／气球堆建成），加湿与建造收益在各自调用方。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L124-L129)
- 优先使用：查"水球命中／气球堆建成的水花"选本页；加湿协议选 [[reference/components/wateryprotection|wateryprotection]]。
- 重要副作用：无；配音效 `dontstarve/creatures/pengull/splash`，**无 fn**（不设 FinalOffset，与同批 ink／bile 不同）。[条目](../../../raw/current/scripts/fx.lua#L124-L129)
- 修改边界：两条路径都是一次性落点（不父挂）；动画是否重复未核验。[投射物落点](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L102-L102)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `waterballoon_splash` | 主模拟生成代理，非专服端启动本地表现，无 `fn` | bank／build=`waterballoon`，anim=`used`，音效企鹅跳水声。[条目](../../../raw/current/scripts/fx.lua#L124-L129) |

注册名在简中 .po 无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 工厂在本地启动时直接播放条目音效 | 回池会停声 | [[reference/mechanisms/generic-fx-factory]]、[声音](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[回收](../../../raw/current/scripts/prefabs/fx.lua#L24-L31)、[条目](../../../raw/current/scripts/fx.lua#L124-L129) |
| 生成者：水球弹命中 | `OnHitWater`：投射物位置落点生成，随后 `wateryprotection:SpreadProtection` 加湿并移除投射物 | 服务端；加湿在溅落之后 | [OnHitWater](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105) |
| 生成者：气球堆建成 | [[reference/prefabs/balloons-empty|气球堆]] `balloons_empty` 的 `onbuilt`：建造完成在堆位置生成，并对建造者 `DoDeltaMoistureToEntity(builder, 20)` | 服务端；20 是传入的基础值 | [onbuilt](../../../raw/current/scripts/prefabs/balloons_empty.lua#L57-L60) |
| 依赖声明 | waterprojectiles 的 waterballoon_prefabs 与 balloons_empty prefabs 各自声明本名 | 仅声明 | [投射物声明](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L17-L21) |
| 资源 | bank／build=`waterballoon`（与水球投射物同资源族） | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L124-L129) |

## 典型接入

### 复用溅落表现

- 前提与选择：只要水花可任意位置 Spawn；加湿需另行调 `wateryprotection:SpreadProtection` 或气球堆建成回调。
- 生效与撤销：在主模拟设置落点，代理约 1 秒后回池。本地水花收到 `animover` 时另行回池。[代理计时](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)、[结束监听](../../../raw/current/scripts/prefabs/fx.lua#L159)、[回收分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)
- 原版依据：[OnHitWater](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105)。

```lua
local fx = SpawnPrefab("waterballoon_splash")
fx.Transform:SetPosition(x, y, z)   -- 落点
```

- 调整与验证：两条原版路径的效果差异（加湿 vs 建造者沾湿）都在调用方，水花不承担加湿逻辑。

## 常见陷阱与限制

- **边界：同族三溅落配置不同**：ink／bile 有 `FinalOffset 1`，本条目无 fn，没有主动加这个偏移，不要按同文件推断一致。[对照](../../../raw/current/scripts/fx.lua#L100-L129)
- **气球堆的加湿量。** `onbuilt` 把 20 传给 `DoDeltaMoistureToEntity`。有 `moisture` 的建造者先按防水率折算，强制干燥时不加湿，实际增量还受湿度上限影响。[建成](../../../raw/current/scripts/prefabs/balloons_empty.lua#L57-L60)、[防水](../../../raw/current/scripts/componentutil.lua#L2399-L2403)、[湿度结算](../../../raw/current/scripts/components/moisture.lua#L132-L141)
- **边界：动画是否重复未核验**：工厂调用 `SetBankAndPlayAnimation`，未显式传循环参数，素材和实际循环性未核验。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。单注册配置、加载器协议、OnHitWater 与 onbuilt 两条生成路径、依赖声明、.po 名称键核验完毕。未覆盖：`waterballoon` 动画资源内容、晚加入时序。
- 游戏运行：未运行；溅落视觉未实测。

返回 [[index/reference/prefabs/fx-combat-index|攻击、弹道与落点]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

- 2026-12-20 按 Steam buildid 27519578 核对。投射物命中和气球堆建成各自落水花，均无绘制偏移回调。气球堆向建造者传入的湿度基础值为 20，实际增量看防水率、强制干燥和上限。仅静态核对，未实机测试。
