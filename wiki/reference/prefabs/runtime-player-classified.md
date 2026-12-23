---
title: "玩家定向同步载体（player_classified）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪玩家 classified 的创建、所有权定向和清理，以及生命值与预警声如何从主模拟送到玩家界面。"
aliases: ["player_classified", "玩家定向同步载体", "玩家生命值同步", "玩家预警声音"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/player_classified.lua", "prefabs/player_common.lua", "components/health.lua", "components/health_replica.lua", "components/hounded.lua", "widgets/statusdisplays.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 玩家定向同步载体（player_classified）

## 快速判断

- **职责与适用。** `player_classified` 是挂在玩家下的隐藏联网实体。主模拟在玩家公共工厂中生成它，并在玩家收到 `setowner` 时把该玩家设为网络目标。[生成](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2650) · [指定目标](../../../raw/current/scripts/prefabs/player_common.lua#L1001-L1017) · [事件接线](../../../raw/current/scripts/prefabs/player_common.lua#L2480-L2482)
- **优先使用。** 读取生命值走 `replica.health`。有权威 `health` 组件时直接读组件，远端从已挂接的 classified 读 `currenthealth`／`maxhealth`。界面响应生命变化可从玩家的 `healthdelta` 入手。[读取分支](../../../raw/current/scripts/components/health_replica.lua#L90-L108) · [界面订阅](../../../raw/current/scripts/widgets/statusdisplays.lua#L19-L28)
- **重要副作用。** 数值型字段可驱动状态栏，预警类型字段也可充当即时通知。同一个 `houndwarningevent` 值再次写入时，服务端仍调用强制置脏路径，接收端有玩家 HUD 才派生本地预警声音实体。[强制置脏](../../../raw/current/scripts/prefabs/player_classified.lua#L16-L20) · [写预警类型](../../../raw/current/scripts/prefabs/player_classified.lua#L156-L162) · [声音消费](../../../raw/current/scripts/prefabs/player_classified.lua#L1048-L1074)
- **修改边界。** 主模拟删除玩家时显式删除载体。远端玩家或载体先移除时，玩家侧都清理其挂接引用。这里追踪载体和下面两条字段链，玩家公共控制与技能树接入留待 PC 先导。[解绑与移除](../../../raw/current/scripts/prefabs/player_common.lua#L1152-L1184)

## 注册与构造

| 注册名 | 工厂与端分界 | 玩家挂接与回收 |
|---|---|---|
| `player_classified` | `fn` 添加 Transform、MapExplorer 和 Network，隐藏实体并加 `CLASSIFIED`，两端初始化网络字段并排零延时静态任务接监听。在 `SetPristine` 后，远端接 `OnEntityReplicated`，主模拟提供 `SetValue` 等写入方法并设 `persists = false`。[加载名单](../../../raw/current/scripts/prefablist.lua#L933-L935) · [构造](../../../raw/current/scripts/prefabs/player_classified.lua#L1349-L1370) · [端接口与字面注册](../../../raw/current/scripts/prefabs/player_classified.lua#L1657-L1692) | 主模拟生成后保存到 `inst.player_classified`，通过 `entity:SetParent(inst.entity)` 挂到玩家；`setowner` 回调另行设置网络目标。远端从 `entity:GetParent()` 找玩家并调用 `AttachClassified`，尝试把同一实例交给 `health` 等 replica。主模拟在玩家移除时主动 `Remove()`；远端监听载体 `onremove`，玩家先移除时主动解除该监听、清 `classified._parent` 并解绑。[生成](../../../raw/current/scripts/prefabs/player_common.lua#L2646-L2650) · [定向](../../../raw/current/scripts/prefabs/player_common.lua#L1001-L1017) · [远端挂接](../../../raw/current/scripts/prefabs/player_classified.lua#L247-L261) · [回收](../../../raw/current/scripts/prefabs/player_common.lua#L1152-L1184) |

监听任务在主模拟从引擎父实体取得 `_parent` 并订阅玩家事件。远端在 `OnEntityReplicated` 取父实体，注册任务另外装入 `healthdirty` 等远端监听；`houndwarningdirty` 走两端均注册的公共监听。[远端取父](../../../raw/current/scripts/prefabs/player_classified.lua#L247-L255) · [主模拟接线](../../../raw/current/scripts/prefabs/player_classified.lua#L1174-L1194) · [远端监听](../../../raw/current/scripts/prefabs/player_classified.lua#L1199-L1203) · [公共监听与调度](../../../raw/current/scripts/prefabs/player_classified.lua#L1262-L1296)

## 代表字段的写入与消费

### 生命值与脉冲

1. 主模拟 `health` 的当前值和上限字段 setter 分别调用 `replica.health:SetCurrent` 与 `SetMax`。replica 用 `classified:SetValue` 写 `currenthealth`／`maxhealth`，这两个 `net_ushortint` 共用 `healthdirty`；`SetValue` 断言范围为 0–65535 并向上取整。[组件 setter](../../../raw/current/scripts/components/health.lua#L9-L22) · [字段绑定](../../../raw/current/scripts/components/health.lua#L104-L108) · [replica 写入](../../../raw/current/scripts/components/health_replica.lua#L51-L61) · [写值范围](../../../raw/current/scripts/prefabs/player_classified.lua#L11-L14) · [字段定义](../../../raw/current/scripts/prefabs/player_classified.lua#L1358-L1370)
2. 主模拟载体监听玩家 `healthdelta`，非 `overtime` 的比例升降强制写对应脉冲布尔值，另接 `forcehealthpulse`。远端的 `OnHealthDirty` 比较网络比例，给父玩家重发 `healthdelta` 并清本地脉冲位；比例相等也发 `healthdelta` 让界面刷新上限，并额外转发 `forcehealthpulse`。[主模拟脉冲](../../../raw/current/scripts/prefabs/player_classified.lua#L27-L50) · [服务端监听](../../../raw/current/scripts/prefabs/player_classified.lua#L1174-L1177) · [远端还原](../../../raw/current/scripts/prefabs/player_classified.lua#L264-L290)
3. `StatusDisplays` 启用玩家栏时从 `owner.replica.health` 取初始比例，之后消费玩家的 `healthdelta`，用当前比例与 replica 上限刷新心形状态。replica 有权威组件时走组件读取，远端有 classified 时走同步字段。[初始读取和监听](../../../raw/current/scripts/widgets/statusdisplays.lua#L16-L28) · [心形状态更新](../../../raw/current/scripts/widgets/statusdisplays.lua#L629-L645) · [远端读取](../../../raw/current/scripts/components/health_replica.lua#L81-L108)

### 预警类型与本地声音

以普通猎犬预警为例，主模拟 `hounded:DoWarningSound` 把当前警报类型发给符合条件的陆地玩家。载体的服务端监听把类型写进 `net_smallbyte` `houndwarningevent`，依次调用 `set_local`、`set` 强制走 `houndwarningdirty`。`OnHoundWarningDirty` 要求代理有父玩家且玩家有 HUD，再用识别出的类型生成对应的声音 prefab。类型映射包括普通猎犬、洞穴蠕虫和大蠕虫预警。[警报发起](../../../raw/current/scripts/components/hounded.lua#L891-L902) · [置脏](../../../raw/current/scripts/prefabs/player_classified.lua#L16-L20) · [写预警](../../../raw/current/scripts/prefabs/player_classified.lua#L156-L162) · [字段](../../../raw/current/scripts/prefabs/player_classified.lua#L1510-L1512) · [HUD 门禁和派生](../../../raw/current/scripts/prefabs/player_classified.lua#L1048-L1074)

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `health`／`health_replica` | 主模拟的 replica 构造取玩家字段，远端既可在构造时找到该字段，也可经载体的复制回调挂接。[[reference/components/health|生命组件]]。[replica 构造](../../../raw/current/scripts/components/health_replica.lua#L1-L9) · [挂接与解绑](../../../raw/current/scripts/components/health_replica.lua#L27-L36) |
| `houndwarning_lvl1` 等声音实体 | 警报载体选择并生成声音 prefab，声音播放与回收见 [[reference/prefabs/houndwarning_lvl1|本地预警声音]]。[选择与生成](../../../raw/current/scripts/prefabs/player_classified.lua#L1048-L1074) |

## 验证记录

- 源码审阅于 2026-11-29，Steam build `26797476`。核对内部注册、父子关系、网络目标与回收，以及生命值和预警的写入、接线及消费。精确简中名称键无匹配，标题使用职责描述。
- 未覆盖其它玩家字段、设置网络目标前的引擎复制范围、移动预测及技能树握手协议。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
