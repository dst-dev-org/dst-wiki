---
title: "薇诺娜的聚光灯（winona_spotlight）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇诺娜工程聚光灯的本体／物品／placer、照明范围与目标跟随，以及作为用电设备的供电接入与「先启用、后由电源 postpass 发现」的加载时序。"
aliases: ["winona_spotlight", "winona_spotlight_item", "winona_spotlight_item_placer", "薇诺娜的聚光灯", "薇诺娜聚光灯", "winona_spotlight_fancy", "winona_spotlight_item_fancy", "winona_spotlight_item_spike", "winona_spotlight_spike"]
tags: [prefab, building, item, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_spotlight.lua", "components/circuitnode.lua", "components/powerload.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "recipes.lua", "widgets/redux/craftingmenu_skinselector.lua", "item_blacklist.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 薇诺娜的聚光灯（winona_spotlight）

## 快速判断

- 职责与适用：可部署的工程照明设施，带 `engineering`／`engineeringbatterypowered`／`spotlight` 标签，靠电路送来的有时限电力在夜晚（或冬季且已加热）跟随玩家照明。官方名 `WINONA_SPOTLIGHT`＝「薇诺娜的聚光灯」（[po L354900-L354902](../../../raw/current/scripts/languages/chinese_s.po#L354900-L354902)）。[构造 L1032-L1055](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1032-L1055)
- 优先使用：查「电路怎么接／读档谁扫谁／负载怎么回算」读 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]；查「灯头实体／光柱层／wire 火花」的注册与清理读 [[reference/prefabs/winona_battery_high_shatterfx]]。本页只写本体侧如何驱动与接入。
- 重要副作用：本体把自己的 `light`／`light_tilt*`／`light_shaft*` 层全部 Hide，发光由灯头实体与内部灯光子实体承担；`EnableLight` 切灯时同步改 `powerload` 并广播电路变化。开／关负载为 0.5／0.05（后者带 idle=true）。[藏层 L1056-L1065](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1056-L1065)、[L561-L595](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L561-L595)
- 修改边界：覆盖本体／物品／placer、照明范围与跟随、供电与加载时序；灯头 `winona_spotlight_head` 的注册和表现归 FX 页，本页只说明本体如何生成／驱动它，不重复登记。未做游戏运行验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_spotlight` | `fn` 主模拟端生成灯头子实体、装 `portablestructure`／`workable`／`circuitnode`／`powerload`，挂 `OnInit` 零秒任务 | 本体无 `fueled`；隐藏自身发光层，仅留结构与逻辑。注册 [L1375](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1375)，工厂 [L1032-L1179](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1032-L1179) |
| `winona_spotlight_head` | `headfn` 独立工厂，本体 `SpawnPrefab` 后 `SetParent`，登记进 `highlightchildren` 并 `colouradder:AttachChild` | **注册与表现主归属在 [[reference/prefabs/winona_battery_high_shatterfx]]**，本页不算它的主要页。本体生成 [L1113-L1127](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1113-L1127)，注册 [L1376](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1376) |
| `winona_spotlight_item_placer` | `MakePlacer`＋`placer_postinit_fn`，叠接电池范围环与聚光灯预览 | 由 `MakePlacer` 注册；`deployhelper_key="winona_battery_engineering"`。[L1377](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1377) |
| `winona_spotlight_item` | `itemfn` 主模拟装 `inventoryitem`／`deployable`／`hauntable`；`OnDeploy` 生成结构后移除自身 | `restrictedtag="handyperson"`；本版 `MakeInventoryFloatable` 带 `swap_data={bank,anim}`（表现修复）。注册 [L1378](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1378)，部署 [L1316-L1326](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1316-L1326) |

### 聚光灯皮肤

| 简中名 | 结构皮肤（`winona_spotlight`） | 物品皮肤（`winona_spotlight_item`） |
|---|---|---|
| 绚丽聚光灯 | `winona_spotlight_fancy` | `winona_spotlight_item_fancy` |
| 锯齿聚光灯 | `winona_spotlight_spike` | `winona_spotlight_item_spike` |

两项结构皮肤各在 `granted_items` 登记配对物品皮肤，物品皮肤复用对应结构 build。物品项的 `AddSkinLinkInput` 指回结构皮肤，且列在藏品显示黑名单。配方按有无 `portableengineer` 选择产物，制作皮肤列表仍以产物和拥有状态筛选。[逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18919-L18965) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2691-L2700) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L413940-L413957) · [配方](../../../raw/current/scripts/recipes.lua#L304-L313) · [选择器](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) · [配对输入](../../../raw/current/scripts/skins_defs_data.lua#L5102-L5103) · [藏品条目](../../../raw/current/scripts/item_blacklist.lua#L362-L363) · [显示判定](../../../raw/current/scripts/skinsutils.lua#L1453-L1460)

部署和包装生成对应宿主时都传递 `GetSkinBuild()` 与 `skin_id`；物品侧用结构 build 和带 `_item` 的库存图。结构应用时覆写本体及 placer 的已链接部分，若有 `_headinst` 也向灯头写同组符号，清除回调同时清掉本体和现有灯头的覆盖。灯头由主模拟生成并挂到本体。未接线时结构以 `dummy` 藏线，接线后取当前皮肤 build 恢复线缆符号。[部署](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1316-L1325) · [回收生成](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L771-L778) · [符号与库存图](../../../raw/current/scripts/prefabskin.lua#L598-L663) · [灯头挂接](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1113-L1116) · [接线恢复](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L920-L927)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：circuitnode` | `SetRange(WINONA_BATTERY_RANGE)`／footprint／`rangeincludesfootprint=true`／`connectsacrossplatforms=false`；`ConnectTo("engineeringbattery")` 找电源 | 主模拟端；读档 `OnLoad` 只 `ConnectTo(nil)` | [[reference/components/circuitnode]]；[L1136-L1142](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1136-L1142)、[L1025-L1028](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1025-L1028)、[L1021](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1021) |
| `组件：powerload` | 初始化 OFF,true；`EnableLight` 开灯设 ON（清 idle）、关灯设 OFF,true，随后都调 `OnCircuitChanged` | 状态切换处赋值，只通知直接邻居 | [[reference/components/powerload]]；[L1144-L1145](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1144-L1145)、[L561-L595](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L561-L595)、[tuning L3719-L3720](../../../raw/current/scripts/tuning.lua#L3719-L3720) |
| `内部实体：CreateLight` | `fn` 内直接 `CreateLight()` 建带 `Light` 组件的非联网子实体（非 `SpawnPrefab`，未注册）；本体每帧写方向／距离／强度 | 所有端都会创建；开启受 `Light:Enable` 控制 | [L332-L359](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L332-L359)、[L1069-L1074](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1069-L1074)、[L452-L460](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L452-L460) |
| `API／数据：照明范围` | 默认（未激活 `winona_spotlight_range` 技能）时 `RADIUS=WINONA_SPOTLIGHT_RADIUS`、`MIN_RANGE=5.4`、`MAX_RANGE=24`；激活技能后整套换成 `SPOTLIGHT_RADIUS2=6.4`／`MIN_RANGE2=7.8`／`MAX_RANGE2=26`。强度为 `0.94 − 0.1×k²`，`k` 是把扰动后距离对 `[MIN_RANGE, MAX_RANGE]` 归一并裁剪到 `[0,1]` 的值 | 默认配置与技能覆盖是两套常量，由 `ApplySkillBonuses` 按 `_ranged` 切换；强度用 `k²`（非距离平方反比），`heater` 同步半径截止 | [ApplySkillBonuses L68-L85](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L68-L85)、[tuning 默认 L3716-L3718](../../../raw/current/scripts/tuning.lua#L3716-L3718)、[tuning 技能 L7282-L7284](../../../raw/current/scripts/tuning.lua#L7282-L7284)、[强度常量 L326-L327](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L326-L327)、[L458-L459](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L458-L459) |
| `关联 Prefab：winona_spotlight_head` | 本体每帧写 `Transform:SetRotation`／`SetHeadTilt` 三档；点亮切 bloom／LightOverride；LED 由本体符号层控制 | 服务端驱动，客户端按 netvar 同步；单独 Spawn 只会得到静止灯罩 | [[reference/prefabs/winona_battery_high_shatterfx]]；[L634-L643](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L634-L643)、[L583-L592](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L583-L592) |
| `关联 Prefab：winona_battery_sparks` | 连线／断线 `DoWireSparks` 生成火花跟随 `wire` 符号 | 非 `POPULATING` 才播；注册归 FX 页 | [[reference/prefabs/winona_battery_high_shatterfx]]；[L908-L945](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L908-L945) |

## 典型接入

### 照明范围与跟随

- 前提与选择：本体不直接照自己，而是把内部灯光子实体放到「目标方向 × 距离」处：`UpdateLightValues(inst, dir, dist)` 用 `_lightoffset` 对方向（`offs*15`）和距离（`offs`）抖动后算 theta 定位；强度取 `k = clamp((dist − MIN_RANGE)/(MAX_RANGE − MIN_RANGE), 0, 1)`，再按 `SetIntensity(0.94 − 0.1×k²)` 设置（[L452-L459](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L452-L459)、[常量 L326-L327](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L326-L327)）。这是归一距离平方的线性衰减（范围内从 0.94 降到 0.84），不是距离平方反比，也不是对原始距离直接平方。`MIN_RANGE`/`MAX_RANGE` 取默认还是技能覆盖值取决于 `_ranged`（[L68-L85](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L68-L85)）。开灯时 `_lightdist` 从 `MIN_RANGE` 起，之后随目标距离夹在 `MIN_RANGE`～`MAX_RANGE`（[L588/L628](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L588)）。
- 目标选择：`UpdateTarget` 只遍历 `AllPlayers`（先过 `IsVisible`，死亡或幽灵用 `health:IsDead()/playerghost` 标记），用 `GLOBAL_TARGETS` 的灯计数与 `HasOtherLight` 做**择优排序**——在可选范围内优先存活、且未被别的灯照的玩家，而不是把这两项当硬门禁。当本灯当前无目标时，一个可见的幽灵／已死玩家或已被别的灯照射的玩家也能在 L421-428 被选中；已锁定的有效目标死亡本身不会清空它，只有目标失效／不可见、或距离达到远端阈值 `MAX_RANGE+RADIUS+16` 才 `SetTarget(nil)`。存活与他灯状态只影响「换谁」的排序与是否保留当前目标。[SetTarget 计数 L363-L385](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L363-L385)、[HasOtherLight L387-L390](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L387-L390)、[排序与清空 L392-L449](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L392-L449)
- 生效条件：目标更新由 `EnableTargetSearch(true)` 启用，之后约每 `UPDATE_TARGET_PERIOD=0.5` 秒在 `OnUpdateLightServer` 里 `UpdateTarget` 并按 `_target~=nil` 决定 `EnableLight`；未启用搜寻时 `_updatedelay=nil`，不会重算（[L325](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L325)、[L614-L622](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L614-L622)、[EnableTargetSearch L646-L661](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L646-L661)）。此外世界状态门禁 `OnIsDarkOrCold` 要求夜晚且非满月，或冬季且 `_heated`（技能加热）；白天／满月且非加热冬季即使有电也会延迟关灯。[L664-L672](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L664-L672)
- 撤销与目标丢失：灯头转向／俯仰由本体每帧写入；这里只清「不再有效（`not IsValid()`）」的目标并 `SetTarget(nil)`＋`EnableLight(false)`，死亡／幽灵本身不触发这条（它们在本轮 `UpdateTarget` 里只参与择优，见上）。`EnableTargetSearch(false)` 会清目标、关灯、取消更新延迟。[L625-L633](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L625-L633)、[L646-L661](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L646-L661)

### 供电、加载时序与存读（接入主章节的例外）

- 设备带 `engineeringbatterypowered`，`OnInit` 用 `ConnectTo("engineeringbattery")`，方向与电源相反；`OnLoad` 取消 `_inittask` 后**只 `ConnectTo(nil)`**（启用本端、不扫描），注释明确「leave the initial connection to batteries' OnPostLoad」。完整门禁见 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]。[L1015-L1028](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1015-L1028)
- `AddBatteryPower` 直接转 `SetPowered(true,duration)`：首次上电才注册 `isnight`／`isfullmoon`／`iswinter` 监听并触发一次 `OnIsDarkOrCold`；到时 `SetPowered(false)` 取消 `power` 时限并停监听。这是「先启用、再由电源 postpass 发现」之外的**第二段时间链**，都在本体维护。[L674-L702](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L674-L702)、[L892-L894](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L892-L894)
- 存读：`OnSave` 记录 `lightdist`／`lightdir`／`power`（剩余 `_powertask` 毫秒）与技能字段；`OnLoad` 把 `power` 经 `AddBatteryPower` 还原，再据方向／距离回填灯头姿态，最后才执行上面的 `ConnectTo(nil)`。所以读档恢复的供电时限直接来自存档值，不是新连接即时给的。[L949-L1008](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L949-L1008)
- 调整与验证：改半径／负载应接入真实状态切换处，别只给工厂字段一次赋值（开／关灯经 `EnableLight` 的 `SetLoad` 赋值、靠 `OnCircuitChanged` 广播触发电源重算，见主章节第 3 节）。电源侧的 0.1 下限只在电源未开 `_noidledrain` 且正在 consuming 时兜底，开了 `_noidledrain` 则按实际负载（可为 0）。未做游戏运行验证。

## 常见陷阱与限制

- **加载时别指望设备在 OnLoad 自己扫电源。** 它只 `ConnectTo(nil)`；若电源尚未 postpass，这一刻没有连接，拓扑稍后才建立。[L1015-L1022](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1015-L1022)
- **灯头不要单独 Spawn。** 本体先把 `light*` 层全部 Hide，灯头才在视觉上成立；转向／俯仰每帧由本体写入，单独生成只会得到静止灯罩。灯头的注册与清理归 [[reference/prefabs/winona_battery_high_shatterfx]]。[L1056-L1065](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1056-L1065)、[L634-L643](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L634-L643)
- **有电也可能不亮。** 照明还要过 `OnIsDarkOrCold` 的夜晚／非满月／加热冬季门禁；关灯时 `SetLoad(OFF,true)` 但电路可能仍有其他负载。[L664-L672](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L664-L672)
- **`powerload` 的 idle 不是关机。** 关灯 `OFF,true`、初始化 `OFF,true`，开灯才清 idle；用 `IsIdle` 推断「实体停用」会误判。[[reference/components/powerload#不把待机误判为关机]]
- **别把内部灯光子实体当注册 FX。** `CreateLight` 是 `fn` 内直接创建的非联网子实体（未注册），灯柱层还在灯头工厂里；FX 注册只认 FX 页列出的 5 个。[L332-L359](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L332-L359)

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验聚光灯结构与物品皮肤的配对注册、简中名、部署回收、接线与灯头覆盖。
- 源码审阅：2026-11-16，Steam buildid 26474873；核验本体／灯头／物品／placer 的注册归属、照明半径与跟随门禁、供电时限与存读、读档只启用后由电源 postpass 发现；复用同版 [[reference/components/circuitnode]]／[[reference/components/powerload]] 及 [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]] 主章节。本版聚光灯文件仅有 `MakeInventoryFloatable` 的 `swap_data` 表现修补（见 build-26474873 更新说明 P-1），不触及机制结论。
- 未覆盖：技能加热／射程的完整数值与其他加成、灯柱／光柱动画资源、跨分片与平台场景、其他模组对目标／供电回调的组合、灯头实体回收是否已核验（归 FX 页待核验项）。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/winona-batteries#薇诺娜电路供电接入宿主侧顺序与门禁]]（供电主章节，本页引用）
- [[reference/prefabs/winona-catapult]]（同族用电设备，共享供电链）
- [[reference/prefabs/winona_battery_high_shatterfx]]（灯头／火花 FX 主归属）
- [[reference/components/circuitnode]]、[[reference/components/powerload]]
返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
