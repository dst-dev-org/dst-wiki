---
title: "frostybreather"
created: "2026-10-23"
updated: "2026-12-20"
type: component
summary: "低温或服务端强制时启用白色呼气。网络布尔量同步强制开关，网络事件通知各端发射粒子。组件本身不改变体温。"
aliases: ["frostybreather", "低温呼气", "白色吐息", "寒气表现", "frostbreath"]
tags: [component, callback, lifecycle, event, network, server-client]
dst_build: "steam-buildid:27519578"
sources: ["components/frostybreather.lua", "components/temperatureoverrider.lua", "prefabs/frostbreath.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "prefabs/wx78_common.lua", "tuning.lua", "prefabs/hermitcrabtea_defs.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# frostybreather

## 快速判断

- 职责与适用：管理宿主的本地 `frostbreath` 子实体；低温时监听呼气时机，朝背面时不发粒子。完整组件只管理监听、偏移与特效，没有伤害、体温修改或冻结调用；需要这些效果分别查 [[reference/components/combat]]、[[reference/components/temperature]]、[[reference/components/freezable]]。[创建与销毁](../../../raw/current/scripts/components/frostybreather.lua#L59-L77) [朝向与发射](../../../raw/current/scripts/components/frostybreather.lua#L105-L112)
- 优先使用：原版玩家已有此组件；改嘴部位置用 `SetOffsetFn(fn)`，用 `IsForcedBreath()` 读强制状态，切换时由服务端调用 `ForceBreathOn()`／`ForceBreathOff()`，不要再给玩家重复添加组件。[玩家接线](../../../raw/current/scripts/prefabs/player_common.lua#L2491-L2492) [强制开关](../../../raw/current/scripts/components/frostybreather.lua#L117-L134) [偏移接口](../../../raw/current/scripts/components/frostybreather.lua#L136-L146)
- 重要副作用：服务端在宿主 `animover` 且 SG 带 `idle` 时推送 `frostybreather.breathevent` 并本地发射；客户端监听网络事件再发自己的粒子，特效实体本身不联网。[事件生产与分端监听](../../../raw/current/scripts/components/frostybreather.lua#L32-L47) [本地特效](../../../raw/current/scripts/prefabs/frostbreath.lua#L69-L82)
- 修改边界：组件构造创建 `net_event` 和 `net_bool`，原版在双方的 `SetPristine` 前添加；自定义宿主须有 Transform、AnimState、Network，以及服务端有效 SG／动画结束事件，不能仅在服务端 PostInit 动态补齐来代替双方构造。[网络变量](../../../raw/current/scripts/components/frostybreather.lua#L1-L25) [构造位置](../../../raw/current/scripts/prefabs/player_common.lua#L2491-L2492) [pristine 与端界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2615)

## 关键接口

| 接口／字段 | 参数／初值 | 条件、作用与证据 |
|---|---|---|
| `OnTemperatureChanged(temperature)` | 世界温度监听回调 | 实际忽略入参数值，读 `GetLocalTemperature(inst)`；未强制时，局部温度 `> TUNING.FROSTY_BREATH` 停止，否则创建。当前阈值为 -5。[判定](../../../raw/current/scripts/components/frostybreather.lua#L95-L103) [常量](../../../raw/current/scripts/tuning.lua#L1622) |
| `StartBreath()`／`StopBreath()` | 无参 | 幂等创建／移除 `frostbreath` 子实体；`enabled` 时同时装卸当前端监听。创建不立即发射。[实现](../../../raw/current/scripts/components/frostybreather.lua#L59-L77) |
| `Enable()`／`Disable()` | `enabled = true` | 开／关监听，不删除已有特效，不修改 `forcedbreath` 的值，也不阻止直接调用 `EmitOnce()`。[实现](../../../raw/current/scripts/components/frostybreather.lua#L81-L91) |
| `EmitOnce()` | 无参 | 只有 `breath` 已存在才工作；排除 `FACING_UP`／`UPRIGHT`／`UPLEFT`，重新取偏移再 `Emit()`；不检查 `enabled` 或 `idle`。[实现](../../../raw/current/scripts/components/frostybreather.lua#L105-L112) |
| `ForceBreathOn()`／`ForceBreathOff()` | 仅服务端调用，无参 | 只在目标值与当前值不同时写网络布尔量并在本端立即处理。开启时确保特效存在，解除时按局部温度重判。[实现](../../../raw/current/scripts/components/frostybreather.lua#L117-L134) |
| `IsForcedBreath()` | 无参，返回布尔值 | 读 `forcedbreath:value()`，表示是否强制，不代表已有粒子或已启用监听。[读取](../../../raw/current/scripts/components/frostybreather.lua#L117-L119) |
| `SetOffset(x, y, z)`／`SetOffsetFn(fn)` | 默认 `Vector3(0, 0, 0)` | `fn(inst)` 返回有 `Get()` 的向量，有有效返回值时优先于静态 offset，回调缺失或结果为 nil／false 时回退。不是返回三个裸数。[初值](../../../raw/current/scripts/components/frostybreather.lua#L15-L16) [实现](../../../raw/current/scripts/components/frostybreather.lua#L136-L146) |

### 温度触发与表现边界

- 温度部分在构造时订阅世界 `temperature` 并立即判断一次；本组件没有周期更新或位置监听。`GetLocalTemperature` 按宿主坐标读取最近覆盖区、局部火山温度或世界温度；只移动进出局部温度区，不保证立即触发本组件重判。[订阅](../../../raw/current/scripts/components/frostybreather.lua#L19-L24) [局部温度来源](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L36)
- **开关与单次发射分开同步。** `forcedbreath` 是 `net_bool`，接收端监听 `onforcedbreathdirty`，持有组件时按新值启动或重判温度。`enabled`、`offset` 和偏移回调仍由各端自行管理。发射用独立的 `breathevent`，本地没有 `breath` 时不会发射。[构造](../../../raw/current/scripts/components/frostybreather.lua#L1-L25) [客户端消费者](../../../raw/current/scripts/components/frostybreather.lua#L32-L47) [发射前提](../../../raw/current/scripts/components/frostybreather.lua#L105-L112)
- 专用服务器的 `frostbreath.Emit` 是空函数；非专用端初始化 VFX，并在每次 `Emit` 加入粒子。服务器无需渲染不等于可删服务端组件，它仍负责网络事件。[专用端分支](../../../raw/current/scripts/prefabs/frostbreath.lua#L78-L87) [粒子发射](../../../raw/current/scripts/prefabs/frostbreath.lua#L48-L63)

## 典型接入

### 玩家嘴部偏移与骑乘高度

原版 `player_common` 在公共构造添加组件并设置 `GetFrostyBreatherOffset`；回调读 `replica.rider:IsRiding()`，返回骑乘高度 `Vector3(.3, 3.75, 0)` 或普通高度 `Vector3(.3, 1.15, 0)`。自定义角色只改高度时，应在双方公共初始化保留同等骑乘分支；已有 `offset_fn` 会盖过单独的 `SetOffset`。[偏移选择](../../../raw/current/scripts/prefabs/player_common.lua#L185-L191) [挂接](../../../raw/current/scripts/prefabs/player_common.lua#L2491-L2492) [优先级](../../../raw/current/scripts/components/frostybreather.lua#L144-L146)

### WX 温控模块的强制低温表现

`wx78_common.AddTemperatureModuleLeaning` 在模块倾向为冷时调用 `ForceBreathOn`，热或中性时调用 `ForceBreathOff`；真实热源由同函数中的 `heater:SetThermics` 配置承担。该参照说明“白气”与温度作用分工，不能只调用呼气开关来获得制冷，模块开关与其他来源共用同一个强制位。[热／中性分支](../../../raw/current/scripts/prefabs/wx78_common.lua#L434-L461) [冷分支](../../../raw/current/scripts/prefabs/wx78_common.lua#L464-L473)

### 节日欢愉茶与其他强制来源

[[reference/prefabs/hermitcrab-tea|节日欢愉茶]] 附着时读取旧字段 `forced_breath`。组件已不维护该字段，即使其他来源先开了强制呼气，茶也可能漏记。解除时可能调用 `ForceBreathOff()`，使原来源的强制效果提前结束。模组应先用 `IsForcedBreath()` 查询。多种效果交错时还要维护各自的占用，最后一项解除后再恢复。[茶的判断](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L262-L269)、[解除](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L290-L297)、[开关](../../../raw/current/scripts/components/frostybreather.lua#L117-L134)

## 常见陷阱与限制

- **解除强制后仍呼气：** 从强制状态切回自动时，若局部温度仍不高于阈值，`ForceBreathOff()` 会保留／重建特效，这是恢复自动判断；需要停止自动动画触发时才考虑 `Disable()`，它仍不是粒子实体删除。[解除强制](../../../raw/current/scripts/components/frostybreather.lua#L129-L134) [禁用监听](../../../raw/current/scripts/components/frostybreather.lua#L88-L91)
- **强制后没有立即喷气：** `ForceBreathOn` 从关到开只确保子实体存在，仍等 `animover + idle`；背朝镜头被过滤，`Disable` 后也无自动事件。直接 `EmitOnce` 则绕过监听门禁，但不会替调用者自动推送网络事件。[创建](../../../raw/current/scripts/components/frostybreather.lua#L59-L65) [事件门禁](../../../raw/current/scripts/components/frostybreather.lua#L36-L39) [发射](../../../raw/current/scripts/components/frostybreather.lua#L105-L112)
- **把低温显示当角色体温：** 判定读局部环境温度，不读角色 `temperature.current`；保暖或角色体温与白气可不同，不据此判定冻伤。[温度判断](../../../raw/current/scripts/components/frostybreather.lua#L95-L103) [环境来源](../../../raw/current/scripts/components/temperatureoverrider.lua#L29-L36)
- **死亡与清理：** 原版变幽灵流程调用 `Disable`，复活调用 `Enable`；组件移除时停止温度监听并移除特效／当前有效监听。移除钩子未显式解绑 `onforcedbreathdirty`，该回调会先检查组件是否仍在。[脏事件处理](../../../raw/current/scripts/components/frostybreather.lua#L1-L10) 组件无存档方法，重建时重新判断；不要把强制状态当持久配置。[幽灵禁用](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L670) [复活启用](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L284) [移除清理](../../../raw/current/scripts/components/frostybreather.lua#L27-L29)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。强制呼气改由服务端切换网络布尔量，单次呼气仍靠事件。查旧字段会漏记原状态，冬茶解除可能影响 WX 等来源。仅静态核对，未实机测试。
- 版本增量复核 26148036（2026-10-25）：锚点重定位 4 处（tuning FROSTY_BREATH +4、player_common 组件挂接 -12／pristine 段 -14）；无结论修订，仅锚点迁移——FROSTY_BREATH=-5 值未变（tuning-hunk-map 5 改值键不含），frostybreather.lua、frostbreath.lua、temperatureoverrider.lua、wx78_common.lua 全部未变；player_common_extensions 的幽灵禁用／复活启用行（670/284）在 852 行插入点之前、未变。依据：tuning-hunk-map 键级审阅＋变更清单命中 prefabs/player_common.lua、prefabs/player_common_extensions.lua、tuning.lua。
- 源码审阅：2026-10-23，Steam buildid 25643519；完整核验 `frostybreather` 与 `frostbreath`，定向核验局部环境温度函数、玩家双方构造／偏移、幽灵与复活调用、WX 模块分工和阈值。上文引用对应实际核验范围。
- 结构检查：本页 `validate_page.py` 字段、大小与本地链接检查通过；`validate_source_links.py --strict` 源码锚点检查通过。不包含完整 Lua 示例，无语法检查项。
- 游戏运行：未运行；局部温度区进出刷新、跨端强制表现、幽灵与复活的实际可见效果待实测；未覆盖其他模组的特效替换。

相关：[[reference/components/temperatureoverrider]]；[[reference/components/temperature]]；[[reference/components/freezable]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。
