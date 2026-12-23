---
title: "海冰损伤标记（oceanice_damage）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "地表海冰管理器按瓦片血量生成并更新裂纹，满血或瓦片销毁时移除。修理回调读取固定修复值，普通冰块只有补鲜标签，无法通过右键修理候选。"
aliases: ["oceanice_damage", "海冰损伤标记", "海冰瓦片血量", "海冰损伤裂纹", "海冰修理"]
tags: [prefab, actions, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanice_damage.lua", "components/oceanicemanager.lua", "prefabs/forest.lua", "components/repairable.lua", "components/repairer.lua", "components/stackable.lua", "componentactions.lua", "actions.lua", "prefabs/inv_rocks_ice.lua", "constants.lua", "tuning.lua", "prefabs/crabking.lua", "components/sharkboimanager.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海冰损伤标记（oceanice_damage）

## 快速判断

- **职责与适用** `oceanice_damage` 是带生命修理入口的联网地面实体。它在海冰瓦片中心显示损伤，实际血量存在世界管理器网格中。原版没有向点伤害入口传入正伤害的调用方，`SpawnDamagePrefab` 是 `oceanice_damage` 的唯一字面生成点，结论见[损伤显示与移除](#损伤显示与移除)末段。[实体构造](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L26-L59) [管理器结算与显示](../../../raw/current/scripts/components/oceanicemanager.lua#L460-L502)
- **优先使用** 查单格的减血、恢复和移除时，沿 `oceanicemanager:DamageIceAtPoint` 进入[损伤显示与移除](#损伤显示与移除)。瓦片破裂预警另用 [[reference/prefabs/ice_crack_grid_fx|海冰网格裂纹]]。[瓦片换算](../../../raw/current/scripts/components/oceanicemanager.lua#L455-L458) [预警调度](../../../raw/current/scripts/components/oceanicemanager.lua#L418-L431)
- **重要副作用** 原版普通冰块只有补鲜标签。绕过候选而直接调用 `Repair` 时，动作成功扣料仍可能给瓦片恢复 0 点。查[修理候选与结算](#修理候选与结算)。[冰的修理材料配置](../../../raw/current/scripts/prefabs/inv_rocks_ice.lua#L111-L113) [扣料与回调](../../../raw/current/scripts/components/repairable.lua#L148-L183)
- **修改边界** 两端构造动画和网络实体，修理组件、损伤字段和动画更新方法在主模拟侧安装。手工生成只执行工厂，按瓦片定位、登记与清理由管理器接管。[工厂分界](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L26-L59) [管理器登记与清除](../../../raw/current/scripts/components/oceanicemanager.lua#L484-L502)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 分类与证据 |
|---|---|---|
| `oceanice_damage` | `fn` 添加 Transform、AnimState、Network 和 SoundEmitter。默认 `idle1`，铺地背景层，排序 3，开启动画包围盒射线测试。`SetPristine` 后非主模拟直接返回。主模拟设置 `persists = false`，挂 `repairable`，初始化 `damage = 0` 和 `setdamagepecent`。 | 可作为修理目标的瓦片损伤标记。损伤比例存于主模拟字段，更新方法按比例切换动画。[构造](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L26-L59) [比例与动画](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L6-L13) [注册](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L62) |

“海冰损伤标记”是用途描述。本版简中 PO 未命中精确键 `STRINGS.NAMES.OCEANICE_DAMAGE`，工厂也无额外命名设置。下文材料 `ice` 的简中游戏名为“冰”。[工厂](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L26-L59) [冰的译名](../../../raw/current/scripts/languages/chinese_s.po#L346810-L346812)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `repairable` | 材质 `MATERIALS.ICE`，启用 `healthrepairable`、`justrunonrepaired`，用 `OnRepaired` 转交所在瓦片。 | 主模拟侧挂载，材料由 `REPAIR` 动作传入。 | [[reference/components/repairable]] [配置](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L48-L57) [动作执行](../../../raw/current/scripts/actions.lua#L984-L1007) |
| 世界组件 `oceanicemanager` | 按索引创建、更新、删除损伤实体；接收修理回调传回的坐标和负伤害值。 | `forest` 安装世界组件并声明 `oceanice_damage` 为依赖，实际生成在管理器。 | [[reference/components/oceanicemanager#关键接口|海冰管理器]] [森林依赖](../../../raw/current/scripts/prefabs/forest.lua#L477-L483) [组件装配](../../../raw/current/scripts/prefabs/forest.lua#L711-L712) [生成与清除](../../../raw/current/scripts/components/oceanicemanager.lua#L484-L502) |
| 资源 `anim/oceanice_damage.zip` | 动画 bank 和 build 同为 `oceanice_damage`。 | 构造两端设置显示。 | [资源声明](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L1-L4) [动画配置](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L33-L41) |

## 损伤显示与移除

1. `DamageIceAtPoint` 将世界坐标换成瓦片坐标。`DamageIceAtTile` 从血量网格读当前值，无记录或已为 0 时提前返回。有非零记录时用当前值减传入的 `damage` 并夹在 0 到 `TUNING.OCEAN_ICE_HEALTH`（30）之间，再写回并更新标记。建成海冰时写入该满血值。此入口的门禁读网格，排队造冰已能在真正铺冰前写入占位值。[伤害入口和结算](../../../raw/current/scripts/components/oceanicemanager.lua#L455-L482) [建成时写入血量](../../../raw/current/scripts/components/oceanicemanager.lua#L153-L168) [排队造冰](../../../raw/current/scripts/components/oceanicemanager.lua#L230-L245) [满血配置](../../../raw/current/scripts/tuning.lua#L8169)
2. 血量低于 30 时，`SpawnDamagePrefab` 在格心生成并登记标记，已有标记则复用。传给 `setdamagepecent` 的比例为 `1 - 血量 / 满血`，小于 `0.33` 播 `idle1`，从 `0.33` 到不足 `0.66` 播 `idle2`，其余播 `idle3`。血量恢复到 30 时，管理器先清登记再移除标记。[格心生成、更新与清除](../../../raw/current/scripts/components/oceanicemanager.lua#L484-L502) [三档动画](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L6-L13)
3. 血量归零时，先更新到 `idle3`，再排队破坏冰面。队列默认在 70–80 帧后尝试销毁。竞技场有大霜鲨且距落点不足 4 单位时，延时回调会再次排程。真正销毁时 `DestroyIceAtPoint` 先确认该格仍为 `OCEAN_ICE`，再清除已有的损伤标记及其登记。`undertile` 有该格记录时清掉记录并恢复原瓦片，缺该组件或该格记录时改为 `WORLD_TILES.OCEAN_SWELL`（涌浪海域）。改地皮后清除待删标记和血量记录。外部调用 `QueueDestroyForIceAtPoint` 时，有非零血量记录的格子也能进入队列。若随后补满血量，损伤标记会移除，已排的销毁任务仍按大霜鲨距离和瓦片类型判定是否实毁。[血量结算与标记更新](../../../raw/current/scripts/components/oceanicemanager.lua#L460-L502) [排队](../../../raw/current/scripts/components/oceanicemanager.lua#L418-L431) [延时回调](../../../raw/current/scripts/components/oceanicemanager.lua#L75-L92) [瓦片销毁](../../../raw/current/scripts/components/oceanicemanager.lua#L247-L281)
4. 存档保留血量与待删标记，损伤实体自身 `persists = false`。读档把有血量记录的格子交回同一生成函数，仍按低于 30 的门槛重建。已标待拆的格子也会安排重新启动销毁。[实体持久化设置](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L48) [存取档](../../../raw/current/scripts/components/oceanicemanager.lua#L508-L548)

本版 `scripts` 中的 `.lua` 文件按 `oceanice_damage`、`DamageIceAtPoint`、`DamageIceAtTile` 定向检索，实查到的字面生成调用在 `SpawnDamagePrefab`。已定位的点伤害调用是实体的修理回调。这次检索未定位到原版传入正伤害的调用方，动态拼名和间接调用未核验。新铺冰从满血开始，帝王蟹移除冰面时直接销毁或排队，大霜鲨的竞技场瓦片销毁入口直接排队。这两处拆冰入口都跳过逐点扣血生成标记的流程。存档中已有低于满血的记录时，读档即可重建标记。**结论：** 本版原版没有向点伤害接口传入正伤害的调用方，`SpawnDamagePrefab` 是 `oceanice_damage` 的唯一字面生成点，故无模组时海冰不会被逐点打薄出裂纹，残血标记只在脚本或模组主动调用点伤害接口时新增。[标记生成](../../../raw/current/scripts/components/oceanicemanager.lua#L484-L495) [修理调用](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L15-L24) [新铺冰的血量](../../../raw/current/scripts/components/oceanicemanager.lua#L153-L168) [帝王蟹入口](../../../raw/current/scripts/prefabs/crabking.lua#L784-L799) [竞技场入口](../../../raw/current/scripts/components/sharkboimanager.lua#L677-L679) [读档重建](../../../raw/current/scripts/components/oceanicemanager.lua#L537-L548)

## 修理候选与结算

1. **右键候选。** `USEITEM.repairer` 先处理使用者状态。骑乘时目标必须是自己持有的物品。未骑乘时搬重物会提前退出。该地面标记由 `repairable` 生成 `repairable_ice` 和 `healthrepairable` 标签，材料需带 `health_ice` 才能与它配对。普通 [[reference/prefabs/ice|冰]] 设置的是 `perishrepairpercent = .25`，只给 `freshen_ice`。目标也没有 `fresh`、`stale` 或 `spoiled` 标签，这条候选分支会跳过它。[右键候选](../../../raw/current/scripts/componentactions.lua#L1688-L1709) [目标标签](../../../raw/current/scripts/components/repairable.lua#L1-L16) [目标工厂](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L26-L59) [材质键](../../../raw/current/scripts/constants.lua#L1948) [材料标签](../../../raw/current/scripts/components/repairer.lua#L8-L24) [冰的配置](../../../raw/current/scripts/prefabs/inv_rocks_ice.lua#L111-L113)
2. **动作执行。** `REPAIR` 把带 `repairer` 的材料交给目标的 `Repair`。组件复核材质，标记没有自身的 `health` 等修理资源，借 `justrunonrepaired` 让结算继续。组件先移除材料（可堆叠材料取一件），再执行 `OnRepaired` 并返回成功。[动作分派](../../../raw/current/scripts/actions.lua#L984-L999) [回调兜底、扣料与返回值](../../../raw/current/scripts/components/repairable.lua#L106-L183) [堆叠默认取量](../../../raw/current/scripts/components/stackable.lua#L109-L116)
3. **瓦片恢复。** `OnRepaired` 只读 `healthrepairvalue`。有管理器时取标记当时的位置，以该值的相反数调用 `DamageIceAtPoint`。固定修复值为正且格子仍有血时恢复血量并重新选动画。补满会清除损伤标记，已排的销毁任务仍有效，见[损伤显示与移除](#损伤显示与移除)。`healthrepairpercent` 可给材料打上 `health_ice`，但回调读取的固定值仍可为 0，普通冰的固定值就是 0。缺管理器、瓦片血量已归零或缺记录时，回调也不会退回已扣的材料。[材料标签](../../../raw/current/scripts/components/repairer.lua#L8-L24) [默认值](../../../raw/current/scripts/components/repairer.lua#L35-L54) [标记回调](../../../raw/current/scripts/prefabs/oceanice_damage.lua#L15-L24) [瓦片血量门禁](../../../raw/current/scripts/components/oceanicemanager.lua#L455-L482) [扣料顺序](../../../raw/current/scripts/components/repairable.lua#L168-L183)

## 验证记录

- 源码审阅覆盖 Steam buildid `26474873` 的注册与构造、常规修理候选与结算、按格生成与移除、读档重建，以及简中名称键。
- 动画资源包内容、联机表现及游戏内显示未实测。
- 游戏运行未执行。本页无 Lua 示例。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]
