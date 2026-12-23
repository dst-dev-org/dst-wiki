---
title: "月风暴地面闪电（moonstorm_ground_lightning_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "月风暴的地面落雷表现：紫蓝色地面动画加电流声，13 帧后沿自身旋转加 90 度方向的 8 距离外尝试续生下一道（限可视地面、月风暴节点与玩家 30 距离内），动画播完有池回收、无池移除。"
aliases: ["moonstorm_ground_lightning_fx", "月风暴闪电", "月风暴落雷", "地面闪电特效"]
tags: [prefab, fx, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonstorm_ground_lightning_fx.lua", "components/moonstormlightningmanager.lua", "prefabs/forest.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 月风暴地面闪电（moonstorm_ground_lightning_fx）

## 快速判断

- 职责与适用：月风暴期间的**地面落雷表现实体**：非联网（无 AddNetwork），bank/build `moonstorm_groundlight`，50/50 播 strike/strike2，OnGround＋LAYER_BACKGROUND＋SortOrder 3，蓝紫色调 MultColour(0.5,0.5,1,1)＋bloom。[工厂](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L74-L107)
- 优先使用：查"月风暴背景落雷"选本页；主生成者是 forest 世界的 moonstormlightningmanager 组件（仅非专用机器挂载），本 fx 落雷链自身还会续生。[组件](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L3-L8)、[挂载](../../../raw/current/scripts/prefabs/forest.lua#L629-L637)
- 重要副作用：**自链式生成**——DoTaskInTime(13 帧) 后在"自身旋转 +90°±20°"方向 8 距离处尝试续生一道（须可视地面＋目标点在月风暴节点＋距 ThePlayer 30 内）；续生时优先从原池取用，定位后调 `PlaySoundFx()`。[链式](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L6-L55)
- 修改边界：纯表现层、无伤害组件；`fn()` 无参，链长取决于各次落点检查。[无参 fn](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L74-L107)、[注册](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L109)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moonstorm_ground_lightning_fx` | fn：CreateEntity → Transform＋AnimState＋SoundEmitter → bank/build → OnGround/背景层/排序 3 → 蓝紫 MultColour → bloom → FX/NOCLICK 标签 → animover 有池回收、无池移除 → persists=false → `RestartFx` 随机选动画与朝向、清偏角并安排 13 帧任务 | 单一注册；无 SetPristine/mastersim 分支——非联网实体仅在生成机本地存在。[工厂](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L74-L107) |

注册名无 NAMES 条目；标题中文为已核验效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：moonstormlightningmanager（生成者） | SpawnLightning（即 spark.spawnfn 默认值）从 `ClientSleepableEntityPool` 取落雷，定位后发声；OnUpdate 按相机距离在玩家周围可视半径（30-75）掷点，checkground 双重校验后生成 | forest 世界仅非专用挂载（[挂载](../../../raw/current/scripts/prefabs/forest.lua#L629-L637)）；各客户端各自生成自家落雷 | [[reference/components/moonstormlightningmanager]]；[SpawnLightning](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L3-L8)、[建池](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L23-L40)、[OnUpdate](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L69-L94) |
| 数据：moonstorms._moonstorm_nodes 净值 | 链式 checkspawn 与组件 checkground 都要求落点节点索引在活跃月风暴节点集合内 | 读 `TheWorld.net.components.moonstorms`；缺组件的世界该读取会出错 | [节点判定](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L25-L41) |
| 链式推进：checkspawn | 新 fx 继承 anglemod 并累加旋转（`新旋转 = 旧旋转 + anglemod * RADIANS`），同一偏移使整条链沿弧线推进；距玩家达到 30 即停止 | 仅生成它的本机（非联网；非专服主机也可生成）；新 fx 位置须 IsVisualGroundAtPoint | [checkspawn](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L6-L55) |
| 定位参照：ThePlayer | checkspawn 以 ThePlayer 距离（30²）做门槛 | ThePlayer 为空时直接返回（不链生） | [距离门槛](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L9-L11)、[L25-L28](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L25-L28) |
| 资源 | anim/moonstorm_groundlight.zip；音效 `moonstorm/common/moonstorm/electricity` 由 `PlaySoundFx` 播放。新建时该方法兼作醒、睡回调，调用会清除两回调，再显式调用仍会发声 | 声明与使用已核验，包内容未解包 | [资产声明](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L1-L4)、[PlaySoundFx](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L44-L48)、[醒睡回调](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L98-L100) |

## 典型接入

### 手动落一道地面闪电

- 前提与选择：非联网实体，本地 SpawnPrefab 即得；只在世界含月风暴节点数据的环境下链式条件才可能满足。
- 生效与撤销：下例直接创建，未接入池。动画播完（strike/strike2 单参播放、未显式传循环参数）animover 自删；不想要后续链雷就赶在其 13 帧任务前 Remove。
- 原版依据：管理器取用时，新建由工厂启动，复用由池调 `RestartFx`。回池时 `OnRecycleFx` 取消未执行的任务并清除醒、睡回调。下例若要主动发声，在定位后调 `fx:PlaySoundFx()`（[重启和回收](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L50-L72)、[实现](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L3-L8)）。

```lua
local fx = SpawnPrefab("moonstorm_ground_lightning_fx")
fx.Transform:SetPosition(x, 0, z)
fx.Transform:SetRotation(math.random() * 360)
-- 注意：13 帧后会尝试链式续生下一道（须月风暴节点与玩家距离条件满足）
```

- 调整与验证：密度与半径调整走组件页的 `spark.per_sec`/`sparks_per_sec_mod` 注入点，不在本 prefab 上。

## 常见陷阱与限制

- **边界：手动生成也会自链**：链式任务是工厂自带行为（[L50-L55](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L50-L55)＋[L33-L39](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L33-L39)），直接创建时只要满足条件就可沿弧线续生出一串雷。
- **边界：非联网、各机各自生成**：专用服务器上管理器不挂载、无此 fx；客户端各自生成与发声（[挂载](../../../raw/current/scripts/prefabs/forest.lua#L629-L637)）。
- **边界：checkspawn 硬依赖月风暴网络组件**：ThePlayer 判空返回，但 `TheWorld.net.components.moonstorms` 不判空（[L31](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L31)）；在无 moonstorms 组件的世界通过地面、距离检查后读节点会报错——移植前先换掉或清空链式任务。
- **误区：strike2 是落雷二段**：只是 50/50 随机二选一的开场动画（[L50-L55](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L50-L55)），与链式推进无关。
- **边界：纯表现无伤害**：本实体无 combat/health 等组件；落雷的伤害机制在别的实体，不要借本 prefab 做攻击。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。管理器与续生路径在定位后主动发声。闪电复用时重排链生任务，动画结束时有池回收，无池移除。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496；104 行工厂全文（含 checkspawn 链式全程）、moonstormlightningmanager 组件与 forest.lua 挂载分支、NAMES 检索（无命中）已核验；动画包内容、链式推进的实际路径形状、晚加入时序未核验。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-world-index|天气、地形与生态痕迹]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
