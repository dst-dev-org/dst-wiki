---
title: "龙蝇船族（dragonboat_*）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "prefabs/yotd_boats.lua 的 7 个 Prefab＋2 个 placer 注册全部是 dragonboat_* 前缀：龙蝇船本体与套装／豪华套装部署物、AI 竞速影船、部署封锁与双碰撞实体；与 boat.lua 同构的共享工厂，半径 3.0、漏位更靠中心，套装部署 1 秒后撒出桅杆锚舵桨四件套。"
aliases: ["dragonboat_body", "dragonboat_kit", "dragonboat_pack", "dragonboat_shadowboat", "dragonboat_shadowboat_deploy_blocker", "dragonboat_player_collision", "dragonboat_item_collision", "龙蝇船", "龙蝇船套装", "豪华龙蝇船套装", "龙年船", "狗年船", "龙舟", "dragonboat_kit_placer", "dragonboat_pack_placer"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotd_boats.lua", "prefabs/boat.lua", "prefabs/mast.lua", "components/hullhealth.lua", "recipes.lua", "tuning.lua", "prefabutil.lua", "components/playercontroller.lua", "components/inventoryitem_replica.lua", "components/deployable.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙蝇船族（dragonboat_*）

## 快速判断

- 职责与适用：`prefabs/yotd_boats.lua`（龙年活动船）注册 7 个 Prefab＋2 个 placer，全部为 `dragonboat_*` 前缀——**文件名与注册名不一致**，按 "yotd" 字面搜 prefab 注册会漏（[首个注册 `Prefab("dragonboat_body", body_fn, …)` L915](../../../raw/current/scripts/prefabs/yotd_boats.lua#L915)）。可借鉴点：不依赖 boat.lua 工厂的独立船体实现（`dragonboat_common`＋`dragonboat_server` 两段与 boat.lua 结构同构），以及 AI 竞速影船的生成模式。
- 优先使用：查各注册与差异读[注册与构造](#注册与构造)；查部署与四件套撒出读[部署与随身件](#部署与随身件)；查漏水／承载差异读[与船体本体的机制差异](#与船体本体的机制差异)。
- 重要副作用：套装（`dragonboat_pack`）部署成功后 1.0 秒在船上生成 `mast_yotd`／`yotd_anchor`／`yotd_steeringwheel`／`yotd_oar` 四个独立实体（[spawn_boat_pack_pieces L488-L527](../../../raw/current/scripts/prefabs/yotd_boats.lua#L488-L527)）；影船不存档（`persists = false`）且 0.5 秒后生成 AI 船长与部署封锁。
- 修改边界：本页只覆盖这 9 个注册及其工厂；`mast_yotd`／`yotd_anchor`／`yotd_steeringwheel`／`yotd_oar`／`boat_bumper_yotd` 是独立注册的设施（别处实现，本文件只声明依赖与生成），竞速玩法（`boatracecrew` 消费端）不在本页。

## 注册与构造

| 注册名 | 工厂（行） | 对象类别 | 差异与证据 |
|---|---|---|---|
| `dragonboat_body` | `body_fn`（[L536](../../../raw/current/scripts/prefabs/yotd_boats.lua#L536)） | 船体 | bank/build 均 `boat_yotd`；船缘 `boatlip_yotd`、踏板 `walkingplank_yotd`；`OnLoad` 取消可能未触发的撒件任务（[L529-L534](../../../raw/current/scripts/prefabs/yotd_boats.lua#L529-L534)） |
| `dragonboat_kit` | `item_fn` → `item_base_fn`（[L735](../../../raw/current/scripts/prefabs/yotd_boats.lua#L735)、[L665](../../../raw/current/scripts/prefabs/yotd_boats.lua#L665)） | 物品 | `deploy_product = "dragonboat_body"`；bank `seafarer_boat`／build `boat_yotd_kit`、图标 `boat_yotd_item`；`MakeInventoryFloatable(inst, "med", 0.25, 0.83)`（第 4 参是缩放） |
| `dragonboat_pack` | `pack_fn`（[L759](../../../raw/current/scripts/prefabs/yotd_boats.lua#L759)） | 物品 | 复用 kit 工厂后置 `is_pack = true`、bank/build `dragonboat_race_pack`、图标 `dragonboat_pack`；部署走同一 `on_dragonboat_kit_deployed` |
| `dragonboat_shadowboat` | `shadowboat_fn`（[L585](../../../raw/current/scripts/prefabs/yotd_boats.lua#L585)） | 船体（AI 竞速） | `SetPristine` 前两端加 `platformhopdelay`；master 段 `persists = false`、加 `boatracecrew`、0.5 秒后 `spawn_shadowboat_pieces`；数据与 body 相同 |
| `dragonboat_shadowboat_deploy_blocker` | [L896-L912](../../../raw/current/scripts/prefabs/yotd_boats.lua#L896-L912) | 封锁实体 | `SetDeployExtraSpacing(TUNING.DRAGON_BOAT_RADIUS + 0.1)` 禁止向影船位置部署；`persists = false` |
| `dragonboat_player_collision` | [L819-L851](../../../raw/current/scripts/prefabs/yotd_boats.lua#L819-L851) | 碰撞实体 | 非联网 CLASSIFIED；三角网格半径＋0.1、组 BOAT_LIMITS 对 CHARACTERS |
| `dragonboat_item_collision` | [L854-L893](../../../raw/current/scripts/prefabs/yotd_boats.lua#L854-L893) | 碰撞实体 | 半径＋0.2、质量 1000，对 ITEMS／FLYERS；物理唤醒时 `ConstrainTo` 船体（[L222-L231](../../../raw/current/scripts/prefabs/yotd_boats.lua#L222-L231)） |
| `dragonboat_kit_placer`／`dragonboat_pack_placer` | `MakePlacer`（[L917](../../../raw/current/scripts/prefabs/yotd_boats.lua#L917)、[L920](../../../raw/current/scripts/prefabs/yotd_boats.lua#L920)） | placer | 同参预览 `boat_yotd`，共享 `boat_placer_postinit`：背景层＋手柄寻位（`ControllerPlacer_Boat_SpotFinder`）；手持漂浮装置时只用 `math.min` 把 placer 偏移**上限**钳到 `TUNING.DRAGON_BOAT_RADIUS ＋ 1.98`＝4.98（`offset_range`＝跳距窗 1.99 再减 0.01 余量，[L739-L751](../../../raw/current/scripts/prefabs/yotd_boats.lua#L739-L751)）——**没有下限钳制**，落点实际的上下限与海面门都由部署函数 `CLIENT_CanDeployDragonBoat` 判（见[部署与随身件](#部署与随身件)）。两 placer 均为本文件注册的 kit／pack 预览；套装撒出的桅／锚／舵／桨若带自己的制作 placer（如 `mast_item_placer`／`mast_yotd_item_placer`），登记在各自实现文件 `prefabs/mast.lua`（[L613-L623](../../../raw/current/scripts/prefabs/mast.lua#L613-L623)），不归本文件 |

共享工厂：`dragonboat_common`（[L124-L207](../../../raw/current/scripts/prefabs/yotd_boats.lua#L124-L207)，两端）与 boat.lua 的 `create_common_pre` 同构——标签 `antlion_sinkhole_blocker`／`boat`／`ignorewalkableplatforms`／`wood`、圆柱物理（质量 500）、`walkableplatform`／`healthsyncer`／`waterphysics`／`reticule`／`boattrail`（非专用服务器）／`doplatformcamerazoom`；差异点见[与船体本体的机制差异](#与船体本体的机制差异)。`dragonboat_server`（[L386-L486](../../../raw/current/scripts/prefabs/yotd_boats.lua#L386-L486)，仅服务端）装 `hull`＋船缘踏板、5 个 `burnable_locator_medium`、`repairable`(WOOD)、`boatring`／`hullhealth`／`boatphysics`／`boatdrifter`／`savedrotation`、`health`、`SetStateGraph("SGboat")` 与沉没接口，漏点事件同 boat 系（[L299-L324](../../../raw/current/scripts/prefabs/yotd_boats.lua#L299-L324)）。

## 部署与随身件

**物品如何用到两个预览。** `dragonboat_kit` 和 `dragonboat_pack` 的供奉配方没有指定制作 placer。持物进入部署模式时，`playercontroller` 从物品 replica 取得 `GetDeployPlacerName()`，两套件默认由各自 prefab 名加 `_placer`，生成对应的本地非联网预览并把 `placer.testfn` 接到物品的 `CanDeploy`。两件物品均在 `SetPristine` 前设 `CLIENT_CanDeployDragonBoat`，服务端的 `deployable` 设 `DEPLOYMODE.CUSTOM`，远端 replica 与服务端都走 `CUSTOM` 的同一个海面检查。确认部署时，`DEPLOY` 与 `DEPLOY_FLOATING` 共用动作执行函数，由服务端 `deployable` 校验后调用换船回调。龙年设置及神龛的供奉入口见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]] 与 [[reference/prefabs/year-shrines-contests#活动建造与供奉科技|赛事神龛供奉科技]]。[配方](../../../raw/current/scripts/recipes.lua#L1110-L1115) · [部署预览消费者](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2926) · [预览名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369) · [非联网工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) · [自定义模式装配](../../../raw/current/scripts/prefabs/yotd_boats.lua#L665-L701) · [远端校验](../../../raw/current/scripts/components/inventoryitem_replica.lua#L327-L353) · [服务端校验及回调](../../../raw/current/scripts/components/deployable.lua#L123-L146) · [部署执行](../../../raw/current/scripts/actions.lua#L1608-L1642) · [漂浮时复用执行](../../../raw/current/scripts/actions.lua#L1674)

1. **部署门禁**：`CLIENT_CanDeployDragonBoat`（[L619-L636](../../../raw/current/scripts/prefabs/yotd_boats.lua#L619-L636)）与 boat 版同构——客户端预览与服务端部署校验执行同一函数（机制展开见 [[reference/prefabs/boat|船体本体]]）。距离窗只在部署者手持漂浮装置（`IsFloaterHeld`，HANDS 槽 `playerfloater` 物品）时生效：落点距持有者 3.0＋0.5＝3.5 到 3.0＋`FLOATING_HOP_DISTANCE_PLATFORM`−0.01＝4.99 之间（含端点）；不手持漂浮装置时不查距离。海面校验传船半径 3.0＋0.2＝3.2（boat 版传各 kit 的 `_boat_radius`——草筏 3、木船与古董船 4——半径参数未先加间距）、额外间距 0.2、离岸最小 0.2。
2. **换实体**：`on_dragonboat_kit_deployed`（[L638-L663](../../../raw/current/scripts/prefabs/yotd_boats.lua#L638-L663)）按 `deploy_product` 生成船体（带皮肤）、重贴 `walkingplank_yotd` 踏板皮肤、`Teleport(pt.x, 0, pt.z)`、`GoToState("place")`、`hull:OnDeployed()`、物品 Remove。
3. **套装撒件**：`is_pack` 时 `boat._spawn_boat_pieces_task = DoTaskInTime(1.0, spawn_boat_pack_pieces)`；撒件函数（[L488-L527](../../../raw/current/scripts/prefabs/yotd_boats.lua#L488-L527)）在船上生成：`mast_yotd`（船心）＋[[reference/prefabs/anchor|`yotd_anchor`]]（半径 20%–85% 环带随机角）＋[[reference/prefabs/steeringwheel|`yotd_steeringwheel`]]（相对锚位再转 135°–225°）＋`yotd_oar`（相对舵位偏转 72°–108°，方向随机）——前三个推 `onbuilt`，桨不推；三件散件的半径都在 20%–85% 环带。四件是独立设施实体，删除套装不会回收已撒出的件。
4. **kit 获取**：本文件只声明依赖与部署链；合成入口已核验在 `recipes.lua` 龙年供奉段——`dragonboat_kit` 3 金块（[recipes.lua L1110](../../../raw/current/scripts/recipes.lua#L1110)）、`dragonboat_pack` 16 幸运金块（[recipes.lua L1115](../../../raw/current/scripts/recipes.lua#L1115)），均为 `TECH.DRAGONOFFERING_THREE` 供奉配方（`nounlock`＋`actionstr="PERDOFFERING"`，走供奉动作获取、不占科技树解锁）；同段另有 `yotd_oar`／`yotd_steeringwheel_item`／`yotd_anchor_item`／`mast_yotd_item` 等配套供奉配方。供奉点交互与活动获取链归龙年活动页。

## 与船体本体的机制差异

- **半径与漏位**：半径 3.0（[tuning.lua L8174](../../../raw/current/scripts/tuning.lua#L8174)）vs 木质船 4；`hullhealth.leak_radius = 0.6 × 3.0 = 1.8`、方差 0.9（[L455-L457](../../../raw/current/scripts/prefabs/yotd_boats.lua#L455-L457)）——漏点显著更靠船心，而 boat 系漏位半径 2.5±1（[[reference/components/hullhealth]]）。
- **小地图与环段**：`dragonboat_common` 无条件加 MiniMapEntity（图标 `boat_yotd.png`，[L132-L134](../../../raw/current/scripts/prefabs/yotd_boats.lua#L132-L134)），`boatringdata` 4 段（[L198-L200](../../../raw/current/scripts/prefabs/yotd_boats.lua#L198-L200)）；boat 系按 data 可选、8 段。
- **踏板摆位**：龙蝇船踏板装在 135°（`0.75π`）、旋转 −45°、半径偏移 +0.05（[L296](../../../raw/current/scripts/prefabs/yotd_boats.lua#L296)、[L410-L421](../../../raw/current/scripts/prefabs/yotd_boats.lua#L410-L421)）；boat 系在正后方（0°）、偏移 −0.05、无预设旋转。
- **不休眠时机**：`Physics:SetDontRemoveOnSleep(true)` 在两端构造段就设（[L152](../../../raw/current/scripts/prefabs/yotd_boats.lua#L152)）；boat 系在 master 段才设。
- **其余链路相同**：漏点生成（动态事件 `spawnnewboatleak`，监听 [L394](../../../raw/current/scripts/prefabs/yotd_boats.lua#L394)）、`InstantlyBreakBoat`（[L326-L347](../../../raw/current/scripts/prefabs/yotd_boats.lua#L326-L347)）、SGboat 沉没、`walkableplatform` 承载与上船接入都复用与 [[reference/prefabs/boat|船体本体]]相同的组件链，不重复展开；船血同 `TUNING.BOAT.HEALTH` 200、修复材料 WOOD。
- **影船专属**：`platformhopdelay`（两端）、`boatracecrew` 成员登记；AI 船长 `boatrace_primemate` 加 `crewmember` 组件（搜寻半径 `BOATRACE_DEFAULT_PROXIMITY` 6.0 的平方−1，[L560-L566](../../../raw/current/scripts/prefabs/yotd_boats.lua#L560-L566)）后加入船队；影船本体 `persists = false`，只由[[reference/prefabs/boatrace-common|竞速玩法]]运行期生成（[tuning.lua L8184](../../../raw/current/scripts/tuning.lua#L8184)）。

## 常见陷阱与限制

- **文件名 ≠ 注册名**：`yotd_boats.lua` 的全部注册名是 `dragonboat_*`；按 "yotd" 或 "dog" 搜注册名找不到这批 prefab，`AddPrefabPostInit("dragonboat_body", …)` 才是正确目标。
- **边界：豪华套装的"自带设施"是延迟生成**：四件套在部署 1.0 秒后才生成；此窗口内上船的玩家看不到设施，模组在部署回调里立即引用 `mast_yotd` 等会拿不到实体。
- **边界：影船不存档**：`dragonboat_shadowboat` 与其封锁实体 `persists = false`，存读档后消失，只能由竞速管理端重新生成；把影船当持久设施会丢。
- **边界：[[reference/prefabs/boat-bumpers|`boat_bumper_yotd`]] 只是声明**：它出现在 `pack_prefabs` 依赖表（[L51](../../../raw/current/scripts/prefabs/yotd_boats.lua#L51)）但撒件函数不生成它——依赖声明不等于实际生成。

## 验证记录

- 源码审阅：2026-11-18，steam-buildid:26474873。`prefabs/yotd_boats.lua` 全文（7 Prefab＋2 placer、共享工厂、kit/pack/shadowboat 三条链、碰撞实体）；与 `prefabs/boat.lua` 共享工厂逐段比对；`components/hullhealth.lua` 漏位默认值；`recipes.lua` 龙年供奉段的 kit/pack 配方行（L1106/L1111）；tuning 数值核验（半径、竞速搜寻半径）。修订复验：`CLIENT_CanDeployDragonBoat` 距离窗与海面参数（L619-L636）、`boat_placer_postinit` 的 `IsFloaterHeld` 钳制（L739-L751）、`prefabs/mast.lua` placer 注册归属（L613-L623）、tuning `FLOATING_HOP_DISTANCE_PLATFORM = 2`。二轮修订复验（2026-11-19）：`boat_placer_postinit` 逐句核为"仅 `math.min` 钳偏移上限 4.98、无下限钳制"（L744-L748，`offset_range`＝(2−0.01)−0.01），上下限与海面门归 `CLIENT_CanDeployDragonBoat`（L619-L636）；boat 版对照核到 `common_item_fn_pre`／`grass_item_fn`／`ancient_item_fn` 的 `_boat_radius` 分档（boat.lua L1459-L1460、L1521）。
- 两套件在部署模式下生成和校验预览的接线按 26797476 核对，相关 Lua 文件与本页基准版逐字节相同。
- 未核验：`mast_yotd`／`yotd_anchor`／`yotd_steeringwheel`／`yotd_oar` 设施页（他处实现）、`boatracecrew` 组件内部、供奉点交互与龙年活动获取链（配方行已核验）、`SGboat` 归属复用（在 boat.md 已核验）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
