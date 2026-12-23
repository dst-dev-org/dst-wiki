---
title: "WX-78 备份底盘的暗影卷须与拟态生成器"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追查备份底盘最高 SHADOW 插槽品质何时启用卷须与拟态蠕虫生成器，以及两者的落点、密度、读档重建和范围清退。"
aliases: ["wx78_heartveinspawner", "wx78_mimicspawner", "备份底盘卷须生成器", "备份底盘拟态生成器", "暗影插槽生成间隔", "移除暗影插座清退"]
tags: [prefab, lifecycle, tuning, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_heartveinspawner.lua", "prefabs/wx78_mimicspawner.lua", "prefabs/wx78_backupbody.lua", "prefabs/wx78_common.lua", "components/socket_shadow_heart.lua", "components/socket_shadow_mimicry.lua", "components/socketholder.lua", "components/periodicspawner.lua", "components/knownlocations.lua", "prefabs/shadow_heart_vein.lua", "prefabs/itemmimic_revealed.lua", "brains/itemmimic_revealedbrain.lua", "stategraphs/SGitemmimic_revealed.lua", "simutil.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# WX-78 备份底盘的暗影卷须与拟态生成器

## 快速判断

- 两个生成器是备份底盘的主模拟定时实体。暗影插槽最高品质为 `HIGH` 时启用卷须，为 `PERFECT` 时同时启用卷须和拟态。查底盘的归属和形态切换见 [[reference/prefabs/runtime-wx-bodies|备份底盘与附身底盘]]，查产物见 [[reference/prefabs/shadowhearts#暗影心房卷须|暗影心房卷须]] 与 [[reference/prefabs/mimics|拟态蠕虫]]。[品质表与刷新](../../../raw/current/scripts/prefabs/wx78_common.lua#L688-L737)
- 两者都使用 `periodicspawner`，分别配置候选落点与密度过滤。卷须要求附近陆地有空位，拟态在默认生成点上使用生成器坐标，并由生成后回调设定无掉落及活动锚点。[卷须落点](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L5-L25) [拟态筛选与回调](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L5-L15) [默认生成点](../../../raw/current/scripts/components/periodicspawner.lua#L138-L147)
- 清退按生成器当前坐标和产物特征扫描。同类备份底盘的范围重合时，撤下一边的插座也可能清退另一边范围内的同类产物。[卷须范围清退](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L28-L36) [拟态范围清退](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L17-L25)

## 注册与构造

| 注册名 | 创建入口与宿主条件 | 实例边界 |
|---|---|---|
| `wx78_heartveinspawner` | `socket_shadow_heart` 构造函数检测宿主为非玩家且 `prefab == "wx78_backupbody"`，再生成并用引擎 `SetParent` 父挂到底盘。 | 主模拟加 `Transform`、隐藏、打 `CLASSIFIED` 标签，配置并启动 `periodicspawner`。无 `Network`，`persists=false`；非主模拟直接构造时只排零延迟自删。[宿主接线](../../../raw/current/scripts/components/socket_shadow_heart.lua#L1-L13) [工厂](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L40-L65) [注册](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L70) |
| `wx78_mimicspawner` | `socket_shadow_mimicry` 构造函数仅在宿主 `prefab == "wx78_backupbody"` 时生成并用引擎 `SetParent` 父挂。刷新物品暂停状态是插座组件的另一条路径。 | 主模拟的隐藏、标签、无 `Network`、不入档和误在客户端构造时自删均与卷须生成器相同。它改用密度过滤与生成后回调。[宿主接线](../../../raw/current/scripts/components/socket_shadow_mimicry.lua#L5-L27) [工厂](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L29-L55) [注册](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L60) |

两个内部注册以职责描述检索。当前快照的 `chinese_s.po` 中，精确 `STRINGS.NAMES.WX78_HEARTVEINSPAWNER`、`STRINGS.NAMES.WX78_MIMICSPAWNER` 键均无匹配。

## 关联机制导航

| 类型／对象 | 配置与消费 |
|---|---|
| `socketholder`、`socket_shadow_heart`、`socket_shadow_mimicry` | 底盘主模拟初始化注册插入和移除回调，从 `socketholder` 读最高 SHADOW 品质，再加减两个插座组件。组件各自保存自己的 `spawner` 引用，生成器 `onremove` 后清空。[[reference/components/socketholder|插槽容器]]、[[reference/components/socket_shadow_heart|心房插座]]、[[reference/components/socket_shadow_mimicry|拟态插座]]。[插槽回调安装](../../../raw/current/scripts/prefabs/wx78_common.lua#L1188-L1207) [事件到品质刷新](../../../raw/current/scripts/prefabs/wx78_common.lua#L715-L767) [卷须引用](../../../raw/current/scripts/components/socket_shadow_heart.lua#L4-L18) [拟态引用](../../../raw/current/scripts/components/socket_shadow_mimicry.lua#L19-L35) |
| `periodicspawner`、调值 | 两者启动时用 `base + random() × variance`，常规重排也走该公式。默认每段 30 秒，每天 480 秒，所以卷须间隔为 120 至不足 150 秒，拟态为 480 至不足 540 秒。密度超限仍按常规间隔重排；卷须自定义点搜索失败时改为 15 秒后重试。[[reference/components/periodicspawner#关键接口]]。[时间单位](../../../raw/current/scripts/tuning.lua#L19-L24) [两组调值](../../../raw/current/scripts/tuning.lua#L7619-L7628) [启动](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) [落点重试值](../../../raw/current/scripts/components/periodicspawner.lua#L9-L10) [失败分支](../../../raw/current/scripts/components/periodicspawner.lua#L138-L177) [重排](../../../raw/current/scripts/components/periodicspawner.lua#L210-L214) |
| `shadow_heart_vein` | 卷须的生长、资源抽取、采收和掉落由产物实现。移除生成器时，卷须的 `ScheduleForDelete()` 仍先结算预抽掉落，再按醒睡状态立即或延后移除。[[reference/prefabs/shadowhearts#暗影心房卷须]]。[清退入口](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L28-L36) [卷须退场](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L139-L147) |
| `itemmimic_revealed`、`knownlocations` | 生成后写 `SetNoLoot(true)`，有 `knownlocations` 时记录生成器当时坐标为 `leash`，然后推送 `jump`（产物监听后启动五秒 `recently_spawned` 计时）。Brain 会读取该记录，以半个密度半径即 4 单位作为 leash 距离及拟态候选距离门。`SetNoLoot` 替换掉落表，成功伪装还会把该标记写入物品的 `itemmimic` 组件。[[reference/prefabs/mimics|拟态蠕虫]]。[回调](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L9-L15) [生成后事件与掉落](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L51-L84) [监听安装](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L169-L186) [距离调值](../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L7-L10) [Brain 消费](../../../raw/current/scripts/brains/itemmimic_revealedbrain.lua#L49-L89) [伪装成功](../../../raw/current/scripts/stategraphs/SGitemmimic_revealed.lua#L145-L150) |

## 落点与密度

| 判断 | 卷须生成器 | 拟态生成器 |
|---|---|---|
| 候选落点 | 最多尝试三轮，每轮在 2 至 6 世界单位间取随机半径，传 16 次尝试给 `FindWalkableOffset`。除可行走点检查，还要求 `IsSurroundedByLand(..., 1)` 成立，且落点平面半径 2 内剔除 `INLIMBO`、`NOBLOCK`、`FX` 后的实体计数为零。[候选检查](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L5-L25) [扇形搜点](../../../raw/current/scripts/simutil.lua#L327-L347) | 没有设置自定义落点，使用生成器的世界坐标。组件通用生成分支在有 `flotsamgenerator`、落点无可见地面且无船平台时委托它，其余情况调用 `SpawnPrefab` 并定位。[接线](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L45-L51) [落点默认](../../../raw/current/scripts/components/periodicspawner.lua#L138-L147) [通用生成](../../../raw/current/scripts/components/periodicspawner.lua#L189-L205) |
| 周围密度 | 从生成器世界坐标搜半径 6，排除 `INLIMBO`，四个同 Prefab 实例即跳过本次生成。 | 从生成器世界坐标搜半径 8，同样排除 `INLIMBO`。两个满足条件的实体即跳过本次生成，候选包括同 Prefab 或有 `components.itemmimic` 的实体。 |

密度判断在选点后执行。卷须即使找到离底盘较远的点，计数中心也仍是底盘侧的生成器坐标。[密度配置](../../../raw/current/scripts/tuning.lua#L7622-L7628) [拟态过滤](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L5-L7) [计数顺序](../../../raw/current/scripts/components/periodicspawner.lua#L138-L177)

## 清退与读档

- 降低插槽品质导致对应插座组件卸载时，`OnRemoveFromEntity` 显式移除生成器，引发它的 `OnRemoveEntity`。卷须扫描半径 6 内的有效 `shadow_heart_vein` 标签实体并调用 `ScheduleForDelete()`；拟态扫描半径 8 内的有效 `itemmimic_revealed` 标签实体，只向 `GetNoLoot()` 为真的实例调用 `health:Kill()`。两种清退均未记录生成者，拟态清退也不查密度过滤所计的伪装物品。[组件卸载](../../../raw/current/scripts/entityscript.lua#L670-L683) [卷须插座卸载](../../../raw/current/scripts/components/socket_shadow_heart.lua#L15-L18) [拟态插座卸载](../../../raw/current/scripts/components/socket_shadow_mimicry.lua#L30-L35) [实体移除回调](../../../raw/current/scripts/entityscript.lua#L1800-L1804) [卷须扫描](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L28-L36) [拟态扫描](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L17-L25)
- 生成器的定时剩余量随实例丢弃。底盘保存 `socketholder` 的插槽数据，非玩家宿主在组件 `LoadPostPass` 逐位重装并经相同的插槽回调重建所需生成器，每次新建从通常间隔开始。已生成的地上产物走自身存档，例如卷须保存预抽掉落与外观编号，显形拟态保存 `noloot`，`knownlocations` 有自己的位置表存读档。[插槽写读](../../../raw/current/scripts/components/socketholder.lua#L391-L420) [重装回调](../../../raw/current/scripts/components/socketholder.lua#L297-L307) [插入触发](../../../raw/current/scripts/prefabs/wx78_common.lua#L746-L757) [卷须生成器起跑](../../../raw/current/scripts/prefabs/wx78_heartveinspawner.lua#L56-L65) [拟态生成器起跑](../../../raw/current/scripts/prefabs/wx78_mimicspawner.lua#L45-L55) [卷须写读](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L151-L167) [拟态写读](../../../raw/current/scripts/prefabs/itemmimic_revealed.lua#L76-L84) [位置写读](../../../raw/current/scripts/components/knownlocations.lua#L49-L62)

## 验证记录

- 源码审阅（Steam buildid 26797476）覆盖两注册的宿主、构造、调度、产物读取、范围清退和插槽重载。
- 未覆盖技能树先导与公共预测、引擎父实体退场时的子实体回收时序、海上漂浮分支的实际表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
