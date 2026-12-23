---
title: "boattrail"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "船与浪按位移从本地池取水花，由 boattrailmover 驱动漂移，宿主休眠停更，水花播完回池。"
aliases: ["船尾水花", "航行尾迹", "boattrail"]
tags: [component, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/boattrail.lua", "prefabs/boat.lua", "prefabs/wave.lua", "prefabs/yotd_boats.lua", "util/pool.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# boattrail

## 快速判断

- 职责与适用：宿主（船、浪）累计位移超过 `effect_spawn_rate` 时从本地池取水花，放在行进反方向；纯表现层，非专用服务器才安装（[boat 安装守卫](../../../raw/current/scripts/prefabs/boat.lua#L436-L448)）。
- 优先使用：船类 prefab 在 `not TheNet:IsDedicated()` 分支内 AddComponent 即可；与旧注册的区别见 [[reference/prefabs/boat_water_fx|船尾航迹水花]]，FX 漂移由 [[reference/components/boattrailmover]] 承担。
- 重要副作用：组件回调 `OnEntitySleep`／`OnEntityWake` 停更／续更，不能仅靠手动派发 `entitysleep`／`entitywake`，唤醒时重置累计距离与上次坐标（[睡醒回调](../../../raw/current/scripts/components/boattrail.lua#L86-L96)）。
- 修改边界：不写存档、无网络变量。`ClientSleepableEntityPool` 直接创建本地实体，`animover` 回收并停止漂移。组件或实体移除时只注销一次，最后一个组件注销 60 秒后清理已回池对象，期间新注册会取消清理。[创建与回收](../../../raw/current/scripts/components/boattrail.lua#L7-L36)、[登记与清池](../../../raw/current/scripts/components/boattrail.lua#L38-L84)、[Clear](../../../raw/current/scripts/util/pool.lua#L131-L138)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `effect_spawn_rate` | `number`，默认 `1` | 累计位移阈值（世界单位）；浪类宿主调成 2.5。[字段](../../../raw/current/scripts/components/boattrail.lua#L74) [浪配置](../../../raw/current/scripts/prefabs/wave.lua#L124) |
| `radius`／`scale_x`／`scale_y`／`scale_z` | `number`，默认 `3`／`1`／`1`／`1` | 水花相对行进方向的后置偏移与三轴缩放；冰船将尾迹半径乘 0.45，三轴各设 0.75。[字段](../../../raw/current/scripts/components/boattrail.lua#L75-L78) [冰船调整](../../../raw/current/scripts/prefabs/boat.lua#L1329-L1337) |
| `SpawnEffectPrefab(x, y, z, dir_x, dir_z)` | `number` ×5 | 取水花，动画索引随机前进或后退一格（三支循环选取），调 `boattrailmover:Setup(dir_x, dir_z, 0.5, -0.125)`。[实现](../../../raw/current/scripts/components/boattrail.lua#L99-L109) |
| `OnUpdate(dt)` | 组件更新循环 | 累计位移（单帧超过 rate 按上限计），超过阈值即生成水花并扣减；记录最后位置与方向。[实现](../../../raw/current/scripts/components/boattrail.lua#L111-L134) |

## 典型接入

### 自定义船体加尾迹

- 前提与选择：船 prefab 的 common 侧（非专用服务器分支）安装；需要与 boatringdata 等常规船组件并存，无顺序要求。
- 生效与撤销：唤醒后开始累计移动；宿主休眠自动停更，组件随宿主移除；已放出的水花播完回池。
- 原版依据：主船（[boat](../../../raw/current/scripts/prefabs/boat.lua#L447)）、浪（[wave](../../../raw/current/scripts/prefabs/wave.lua#L122-L129)）、周年活动船（[yotd_boats](../../../raw/current/scripts/prefabs/yotd_boats.lua#L195)）。

```lua
-- 自定义船 prefab 的 common 侧（非专用服务器分支）
if not TheNet:IsDedicated() then
    inst:AddComponent("boattrail")
    inst.components.boattrail.effect_spawn_rate = 1.5
    inst.components.boattrail.radius = 2.5
end
```

- 调整与验证：radius 单位与世界坐标一致；scale_x/scale_y/scale_z 直接传给 FX Transform 缩放。船速极快时单帧最多按 rate 记 1 个水花（min 截断），不会爆量。

## 常见陷阱与限制

- 只改 `boat_water_fx` 工厂不会影响这里的池化尾迹。要调整尺寸，在宿主上设三轴字段，`scale_y` 同样传给 Transform（[取用与定位](../../../raw/current/scripts/components/boattrail.lua#L99-L108)）。
- `OnEntityWake` 已记录当前位置并清零累计距离。唤醒后第一次更新会计入位移，但单帧计入距离有上限，第一次不会严格超过阈值，因此没有水花。仅在累计值尚未初始化时才直接记位置返回（[累计逻辑](../../../raw/current/scripts/components/boattrail.lua#L111-L129)）。

## 相关链接

- [[reference/components/boattrailmover]]：水花漂移与减速。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。船和浪按位移取本地水花，睡醒由组件回调控制。三轴缩放均生效，冰船另将尾迹半径乘 0.45。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，覆盖全部接口与 boat／wave／yotd_boats 消费链；未运行游戏。
- 结构检查：validate_page.py、validate_source_links.py 与 Lua 语法探针通过。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
