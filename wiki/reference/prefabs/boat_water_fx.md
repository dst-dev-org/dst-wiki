---
title: "船尾航迹水花（boat_water_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "boat_water_fx 保留给旧调用，动画结束或 80 帧后删除。船、浪与海黾的本地水花路径绕过该注册。"
aliases: ["boat_water_fx", "船尾水花", "船航迹", "尾流特效", "boat wake fx"]
tags: [prefab, fx, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_water_fx.lua", "components/boattrail.lua", "components/boattrailmover.lua", "prefabs/boat.lua", "prefabs/wave.lua", "stategraphs/SGspider_water.lua", "prefabs/spider.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 船尾航迹水花（boat_water_fx）

## 快速判断

- 职责与适用：`boat_water_fx` 是已弃用但保留给模组的**水面航迹动画实体**，同时为船尾迹加载动画依赖（[兼容说明](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L1-L8)）：非联网（工厂无 AddNetwork，源码注释标明 Non-networked entity），只有 Transform＋AnimState＋boattrailmover，无任何玩法组件；地面层海洋着色显示。[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L10-L37)
- 优先使用：查"船尾水花／航迹／尾流"选本页；船与浪的本地池、生成节流与缩放配置在 [[reference/components/boattrail]]，漂移运动在 [[reference/components/boattrailmover]]。
- 重要副作用：两条移除路径并存——`animover` 即删＋80 帧（约 2.67 秒）兜底任务，寿命取二者先到；主动画 `idle_loop_1` 未显式传循环参数，池化水花另行选动画，不沿用 80 帧删除任务。[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L25-L34)、[池化播放](../../../raw/current/scripts/components/boattrail.lua#L105-L106)
- 修改边界：实体非联网、persists=false，直接生成只在本机可见；船与浪上的生成器只装在非专用机器（`TheNet:IsDedicated()` 为假）上。[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L16-L18)、[船](../../../raw/current/scripts/prefabs/boat.lua#L435-L448)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boat_water_fx` | fn：CreateEntity → FX／NOBLOCK／ignorewalkableplatforms 标签 → SetCanSleep(false)、persists=false → Transform＋AnimState（bank `boat_water_fx`、build `boat_water_fx2`、播 `idle_loop_1` 未显式传循环参数、BOAT_TRAIL 排序 OnGround 地下层、海洋着色）→ boattrailmover 组件 → animover Remove＋80 帧兜底 Remove | 单一注册；无 AddNetwork，生成方在本机直接 SpawnPrefab 即得本地实体。[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L10-L37)、[注册](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L39) |

注册名无 NAMES 条目；标题中文为已核验效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：boattrail（宿主侧） | 直接创建水花供船与浪复用，`animover` 回收并停止漂移。取用时按 `radius` 后移、三轴缩放、切换动画并启动 mover | 非专服的船（[[reference/prefabs/boat#注册与构造|boat 系·注册与构造]]）累计位移超过阈值才取用，默认阈值 1，休眠停更 | [[reference/components/boattrail]]、[创建与回收](../../../raw/current/scripts/components/boattrail.lua#L7-L36)、[配置与更新](../../../raw/current/scripts/components/boattrail.lua#L73-L134)、[船挂载](../../../raw/current/scripts/prefabs/boat.lua#L435-L448) |
| 组件：boattrailmover（本体） | Setup 存反向向量，按输入方向算舵角并转体。船路径初速 0.5、加速度 -0.125，起初向后漂并减速 | 实体自身组件，调 Setup 后开始更新 | [[reference/components/boattrailmover]]；[Setup](../../../raw/current/scripts/components/boattrailmover.lua#L7-L18)、[OnUpdate](../../../raw/current/scripts/components/boattrailmover.lua#L24-L34) |
| 共用尾迹池：浪（wave） | 浪实体挂 boattrail（rate 2.5、radius 1、scale 0.75）生成小号水花 | 仅非专用机器；水花在本机，浪本身有网络实体 | [浪挂载](../../../raw/current/scripts/prefabs/wave.lua#L122-L129) |
| 独立水花池：SGspider_water | `moving` 第 16 帧在水中冲刺时调 `PushWaterFx()`，主模拟推 `spider_water.waterfx` 事件，非专用主机也在本机取水花 | 远端按本地位置、朝向取水花，身后 0.5、高度 0、缩放 0.7，播完回池；不挂 mover | [冲刺](../../../raw/current/scripts/stategraphs/SGspider_water.lua#L232-L242)、[事件接线](../../../raw/current/scripts/prefabs/spider.lua#L1129-L1144)、[水花工厂](../../../raw/current/scripts/prefabs/spider.lua#L1004-L1032)、[定位与推送](../../../raw/current/scripts/prefabs/spider.lua#L1057-L1084) |
| 资源 | anim/boat_water_fx2.zip（bank `boat_water_fx`） | 声明与使用已核验，包内容未解包 | [资源声明](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L5-L8) |
| 关联 Prefab：wave_med | 同属海面表现的另一组注册：可升起的网络波浪与岸线 shimmer，中浪尾迹另用 boattrail 池 | 网络浪与本地表现分开 | [[reference/prefabs/wave_med]] |

## 典型接入

### 复用"反向漂移的水花"

- 前提与选择：以下为兼容旧注册的本地片段，需非专服环境、位置与单位行进方向。实体不联网，SpawnPrefab 后无需网络配置；要运动就调 `boattrailmover:Setup(dir_x, dir_z, velocity, acceleration)`，方向是行进方向，组件内部取反。
- 生效与撤销：寿命由动画播完或 80 帧兜底决定，无需手工清理；换更长动画或去掉 animover 监听仍受 80 帧兜底限制，超过该时长需在自有工厂中同时调整定时清理。
- 原版依据：直接调用仍可用，修改该注册的 PostInit 覆盖不到船与浪的 `boattrail` 水花，也覆盖不到海黾的独立水花池。[弃用说明](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L1-L3)

```lua
local fx = SpawnPrefab("boat_water_fx")
fx.Transform:SetPosition(x - dir_x * 2, 0, z - dir_z * 2)
fx.AnimState:PlayAnimation("idle_loop_2")            -- 可选：覆写动画
fx.components.boattrailmover:Setup(dir_x, dir_z, 0.5, -0.125) -- 反向漂移减速
```

- 调整与验证：velocity 单位为世界单位/秒，acceleration 为其每秒增量；示例本身没有专服守卫，调用方要限制执行端，验证入口见工厂移除双路径（[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L33-L34)）。

## 常见陷阱与限制

- **误区：动画名带 loop 就会循环**：`idle_loop_1` 经 `PlayAnimation` 单参播放，未显式传循环参数，实际是否重复未核验；实体寿命由 animover／80 帧兜底限制，不依赖动画循环。[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L25-L34)
- **边界：非联网实体不走存档与网络**：工厂无 AddNetwork 且 persists=false（[工厂](../../../raw/current/scripts/prefabs/boat_water_fx.lua#L16-L18)）。专服上直接调用不会让远端看到水花。海黾同步的是触发表现的事件，复用该状态图的水中冲刺分支还需宿主提供 `PushWaterFx`。
- **边界：boattrailmover 的 Setup 方向取反**：传入的 dir 是"行进方向"，组件内部存 `-dir` 并按 -舵角+90 转体；舵角按输入方向计算，传反会使水花起初往前跑。[Setup](../../../raw/current/scripts/components/boattrailmover.lua#L7-L18)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。保留旧注册和双重删除路径。船、浪共用尾迹池，海黾按网络事件在本机取另一池的水花。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496；36 行工厂全文、boattrail／boattrailmover 两组件全文、boat 与 wave 挂载分支、SGspider_water 尾流状态已核验；动画包内容、非专用机器上三生成源的实际表现未运行核验。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
