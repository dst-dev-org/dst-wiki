---
title: "boattrailmover"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "船尾水花 FX 的直线漂移驱动：按传入方向的反向、初速与减速度逐帧移动特效实体，池化水花回收时停止更新。"
aliases: ["boattrailmover", "船尾水花移动器", "航迹特效漂移"]
tags: [component, callback]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["components/boattrailmover.lua", "components/boattrail.lua", "prefabs/boat_water_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# boattrailmover

## 快速判断

- 职责与适用：本地 FX 位移组件，挂在水花特效实体上；`Setup` 记录方向／初速／加速度后启动逐帧更新，`OnUpdate` 按取反后的方向与速度更新位移，原版参数下起初向后漂并减速。[Setup](../../../raw/current/scripts/components/boattrailmover.lua#L7-L18)
- 优先使用：船尾迹由 `boattrail` 从本地池取出，水花创建时就挂好组件，每次取出都调用 `Setup(dir_x, dir_z, 0.5, -0.125)`。[创建](../../../raw/current/scripts/components/boattrail.lua#L7-L31)、[取用](../../../raw/current/scripts/components/boattrail.lua#L99-L109)。另见 [[reference/prefabs/boat_water_fx|兼容注册]]。
- 重要副作用：`Setup` 会按传入方向算舵角并设置实体朝向（`-rudder_angle + 90`），随后 StartUpdatingComponent。存储的位移方向才取反。[朝向](../../../raw/current/scripts/components/boattrailmover.lua#L10-L17)
- 修改边界：池化水花在 `animover` 时回收并调 `Stop()`（[回收](../../../raw/current/scripts/components/boattrail.lua#L27-L36)）。直接生成的旧 `boat_water_fx` 播完动画或 80 帧后自我移除，组件随之消亡；不写存档、无网络变量。[宿主自清](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L31-L34)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `Setup(dir_x, dir_z, velocity, acceleration)` | `-> 无` | 方向取反存储；`velocity`、`acceleration` 原样记录；设置朝向后启动更新。原版参数 `(dir_x, dir_z, 0.5, -0.125)`，负加速度即逐渐减速。[实现](../../../raw/current/scripts/components/boattrailmover.lua#L7-L18) |
| `OnUpdate(dt)` | `-> 无` | `velocity = velocity + dt * acceleration`，再按 `dir * velocity * dt` 累加位移；速度不钳零，更新过久可能反向。[实现](../../../raw/current/scripts/components/boattrailmover.lua#L24-L34) |
| `Stop()` | `-> 无` | 只停本组件更新，不移除实体，也不重置 `track_boat_time`。[停止](../../../raw/current/scripts/components/boattrailmover.lua#L20-L22) |
| `track_boat_time` | `number`（初值 0.4） | 每帧递减，`Setup` 不重置。当前 scripts 的 Lua 文件中仅见初始化与递减，不能用来判断回收。[字段与更新](../../../raw/current/scripts/components/boattrailmover.lua#L4-L25) |

## 典型接入

### 复用船尾水花做自定义航迹（原版参照）

- 前提与选择：以下是非专服本地片段，需提供坐标与单位行进方向。直接生成仍保留的 `boat_water_fx`，需要漂移才调 `Setup`。非联网实体不会从专服复制给客户端。[兼容注册与组件](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L1-L34)
- 生效与撤销：Setup 启动逐帧更新；FX 由 animover／80 帧任务自删，无需手动清理。

```lua
-- 非专服本地：使用兼容注册，初始漂移方向与行进方向相反
local fx = SpawnPrefab("boat_water_fx")
fx.Transform:SetPosition(x, y, z)
fx.components.boattrailmover:Setup(dir_x, dir_z, 0.5, -0.125)
```

- 调整与验证：`velocity` 单位约等于每秒位移量、`acceleration` 为每秒增量；想要加速尾迹可传正加速度，但需自行确认 FX 生命周期足够长。

## 常见陷阱与限制

- **以为方向参数是"特效朝向"：** `Setup` 用原始方向算角度，取反后才存作位移方向；自行另设 Transform 旋转会被 Setup 覆盖。[朝向计算](../../../raw/current/scripts/components/boattrailmover.lua#L7-L15)
- **依赖 track_boat_time 判断寿命：** 该字段只减不读，组件不会因它停止；示例中的旧注册有超时删除，池化路径按动画结束回收。[宿主自清](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L33-L34)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本地池化水花每次取出调用 Setup，回收调用 Stop 停止更新，旧注册仍独立自删。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取组件（31 行），核对 boattrail 生成调用、boat_water_fx 挂载与自清路径，grep 确认 `track_boat_time` 无读取者。
- 结构检查：2026-10-28 validate_page.py 通过；validate_source_links.py --strict 锚点通过（见批级记录）。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。

## 相关链接

- [[reference/components/boattrail]]：按移动距离生成船尾水花 FX 的来源组件。
