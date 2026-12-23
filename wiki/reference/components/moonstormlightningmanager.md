---
title: "moonstormlightningmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "月风暴地面闪电的客户端表现管理器：按相机距离调节落雷密度，在世界节点内可视半径随机落 moonstorm_ground_lightning_fx。"
aliases: ["moonstormlightningmanager", "月风暴闪电管理器", "月风暴落雷"]
tags: [component, ui]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["components/moonstormlightningmanager.lua", "prefabs/forest.lua", "components/moonstorms.lua", "prefabs/moonstorm_ground_lightning_fx.lua", "util/pool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# moonstormlightningmanager

## 快速判断

- 职责与适用：森林世界的非专服组件（`forest.lua:629-637` 仅在 `not TheNet:IsDedicated()` 时挂载）。监听 `moonstorm_nodes_dirty_relay`：节点净值为真时开启更新，按累计次数在玩家周围随机取点，过地面与节点双重校验后落雷特效。[挂载](../../../raw/current/scripts/prefabs/forest.lua#L629-L637) [事件开关](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L47-L54)
- 优先使用：模组无需手动接入——组件挂在 forest 世界 prefab 上随月风暴状态自启停；要改变表现只覆盖其字段（如 `spark.checkfn`/`spawnfn`），不要重复 AddComponent。[字段注入点](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L39-L40)
- 重要副作用：落雷频率随相机距离缩放（30–100 距离映射半径 30–75、倍率 1–1.5），拉远时取点范围与尝试次数都增大；仅表现层，不造成伤害（伤害在 `moonstorm_lightning` 等实体）。[距离映射](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L57-L67)
- 修改边界：依赖 `ThePlayer`（OnUpdate 开头判空返回）与 `TheWorld.net.components.moonstorms` 的节点净值；洞穴等无 moonstorms 网络组件的世界读该路径会出错。[净值读取](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L15)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `spark` | `{per_sec=5, spawn_rate=0, checkfn, spawnfn}` | 核心配置：每秒基准 5 次、累计器、落点校验函数与生成函数，均可替换注入。[构造默认](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L39-L40) |
| `checkground(self, map, x, y, z)` | `-> true / false / nil` | `IsVisualGroundAtPoint` 且节点索引在 `moonstorms._moonstorm_nodes` 净值数组内才允许落雷。[实现](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L10-L21) |
| `SpawnLightning(self, x, y, z)` | `-> nil` | `spark.spawnfn` 默认首参为管理器组件。打印 x、z，从 `self.fxpool` 取特效，定位后调 `PlaySoundFx()`。池仅在新建时生成 `moonstorm_ground_lightning_fx` 并写回池引用（[取用](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L3-L8)、[建池](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L23-L34)、[[reference/prefabs/moonstorm_ground_lightning_fx|月风暴地面闪电]]）。 |
| `sparks_per_sec_mod` | number（默认 1.0） | 全局频率倍率；非正时执行到更新末尾才停更并清池。当前脚本库无外部写入者。[使用点](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L80-L93) |
| `sparks_per_sec` / `sparks_idle_time` | number（默认 1 / 5） | 已声明但未接入 OnUpdate 逻辑的预留字段。[声明](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L42-L43) |
| `OnUpdate(dt)` | 更新回调 | 累加 `spawn_rate += per_sec * mod * 相机倍率 * dt`，累计值大于 1 时循环掷点并按 checkfn 决定是否 spawnfn。[主循环](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L69-L94) |

## 典型接入

### 月风暴表现随净值启停（原版参照）

- 前提与选择：节点集合的权威在服务端 moonstorms 世界网络组件（`components/moonstorms.lua`）：其 L23-25 把净值 dirty 事件转发为世界事件 `moonstorm_nodes_dirty_relay`，本组件据此启停更新。[净值转发](../../../raw/current/scripts/components/moonstorms.lua#L23-L25)
- 生效与撤销：收到 relay 后按节点净值的 Lua 真值启停，不比较数组长度。假值停更或倍率非正导致停更时清除已回池对象（[事件](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L47-L54)、[倍率](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L90-L93)、[清池](../../../raw/current/scripts/util/pool.lua#L131-L138)）。
- 默认路径在构造及复用时由 `RestartFx` 随机选动画、朝向，再排 13 帧后的续生检查。`animover` 有池回收，取消未执行的任务，无池才删除。下面的替换示例直接创建独立实例，会绕过池和默认的定位后发声调用；只调频率时保留原回调（[复用回调](../../../raw/current/scripts/util/pool.lua#L86-L101)、[重启与回收](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L50-L72)、[初始化](../../../raw/current/scripts/prefabs/moonstorm_ground_lightning_fx.lua#L94-L104)）。

```lua
-- 客户端：换掉落雷表现的注入示例（在 forest 世界组件上操作）
local mgr = TheWorld.components.moonstormlightningmanager
if mgr then
    mgr.spark.spawnfn = function(inst, x, y, z)
        local fx = SpawnPrefab("moonstorm_ground_lightning_fx")
        fx.Transform:SetPosition(x, y, z)
    end
end
```

- 调整与验证：`spark.per_sec`（基准 5）与 `sparks_per_sec_mod` 相乘后仍受相机倍率（1–1.5）缩放；改频率优先调这两个字段。

## 常见陷阱与限制

- **非森林世界复用报错：** `checkground` 硬读 `TheWorld.net.components.moonstorms._moonstorm_nodes`，目标世界缺 moonstorms 网络组件时直接崩；移植必须连 `spark.checkfn` 一起换。[硬依赖](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L15)
- **落点不保证避开玩家：** 校验只有"可视地面 + 节点内"，半径内可能掷到玩家脚下；组件纯表现层，无伤害逻辑，别把它当战斗机制。
- **字段命名误导：** `sparks_per_sec`/`sparks_idle_time` 是未接线的预留字段，调它们没有效果；实际频率由 `spark.per_sec` 与 `sparks_per_sec_mod` 控制。[未使用字段](../../../raw/current/scripts/components/moonstormlightningmanager.lua#L42-L43)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。默认落雷按组件池取用，定位后发声。新建与复用都会重选朝向和动画，有池时播完回收。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取组件（82 行），核对 forest.lua:633 挂载条件、moonstorms 净值转发链、`moonstorm_ground_lightning_fx` prefab 存在（`prefabs/moonstorm_ground_lightning_fx.lua`）；全库 grep 确认组件无其他消费者、预留字段无写入者。
- 结构检查：2026-10-28 validate_page.py 通过；validate_source_links.py --strict 锚点通过（见批级记录）。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
