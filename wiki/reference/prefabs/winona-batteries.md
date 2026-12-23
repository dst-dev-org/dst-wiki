---
title: "薇诺娜发电机：宝石发电机与发电机（winona_battery_high / winona_battery_low）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "两档薇诺娜工程电源的结构／物品双形态、部署回收与宝石槽，并承载薇诺娜电路供电接入的宿主侧顺序与门禁主章节。"
aliases: ["winona_battery_high", "winona_battery_low", "winona_battery_high_item", "winona_battery_low_item", "winona_battery_high_item_placer", "winona_battery_low_item_placer", "薇诺娜的宝石发电机", "薇诺娜的发电机", "薇诺娜电路供电接入", "winonabattery_high_fancy", "winonabattery_high_item_fancy", "winonabattery_high_item_spike", "winonabattery_high_spike", "winonabattery_low_fancy", "winonabattery_low_item_fancy", "winonabattery_low_item_spike", "winonabattery_low_spike"]
tags: [prefab, building, item, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winona_battery_high.lua", "prefabs/winona_battery_low.lua", "components/circuitnode.lua", "components/powerload.lua", "components/battery.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "recipes.lua", "widgets/redux/craftingmenu_skinselector.lua", "item_blacklist.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 薇诺娜发电机：宝石发电机与发电机（winona_battery_high / winona_battery_low）

## 快速判断

- 职责与适用：两档都是「可携带物品 → 部署为工程电源」的双形态实体，官方名分别为「薇诺娜的宝石发电机」（`WINONA_BATTERY_HIGH`，[po L354855-L354857](../../../raw/current/scripts/languages/chinese_s.po#L354855-L354857)）与「薇诺娜的发电机」（`WINONA_BATTERY_LOW`，[po L354860-L354862](../../../raw/current/scripts/languages/chinese_s.po#L354860-L354862)）。低级 `winona_battery_low` 用化学／噩梦燃料；高级 `winona_battery_high` 用魔法燃料并有 3 个宝石槽（每槽 2 个燃料段，共 6 段）。高级的 `fueled.maxfuel` 在结构态与物品态都固定为 `TUNING.WINONA_BATTERY_HIGH_MAX_FUEL_TIME`，**不随宝石数变**；插宝石时先取该固定上限为充填目标 `newamt`，若未满 3 槽则按 `newamt = maxfuel × 宝石数／3 − 0.000001`（减极小量防等级抖动）压低目标，且仅当目标高于当前燃料时补到该目标（[L1202-L1209](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1202-L1209)、[构造态 maxfuel L1331-L1336](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1331-L1336)、[物品态 maxfuel L1547-L1550](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1547-L1550)）。所以缩放的是「插宝石后算出的充填目标」，不是组件容量或显示上限。两者都是电路里的供电源（带 `engineeringbattery` 标签），不是被供电设备。[低级工厂](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L864) [高级工厂](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1271)
- 优先使用：查「怎么把电送到聚光灯／投石机」读本页 [薇诺娜电路供电接入](#薇诺娜电路供电接入宿主侧顺序与门禁)；查「夜棍／WX-78 单次取电」读 [[reference/components/battery]]／[[reference/components/batteryuser]]；查「宝石碎裂／火花／符号跟随 FX」读 [[reference/prefabs/winona_battery_high_shatterfx]]。
- 重要副作用：电源每 0.5 秒向连接节点 `AddBatteryPower`，该周期任务在 `fueled.consuming` 时才启动；而燃料消耗率的回算由 `UpdateCircuitPower` 完成，它由电路变化事件经零秒任务触发，**与是否 consuming 无关**，内部才分 consuming（按负载算 rate）与非 consuming（把 rate 清零）两条。宝石碎裂会生成独立 FX 实体，掉落宝石另走 `FlingItem`。[供电](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L88-L109) [结算](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L111-L149) [碎裂](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L149-L162)
- 修改边界：只覆盖两档本体／物品／placer 与供电主章节；碎裂 FX、电线火花、纯粹辉煌符号跟随层的注册与清理归 FX 页，聚光灯和投石机本体归各自页面。未做游戏运行验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winona_battery_low` | `fn` 创建实体；主模拟端装 `fueled`／`workable`／`circuitnode`／`battery`，并在零秒任务 `OnInit` 里 `ConnectTo("engineeringbatterypowered")` | 化学燃料（副噩梦），6 段；`fueled` 初始 rate 为 `WINONA_BATTERY_MIN_LOAD`，另有 rescale 修正。注册 [L1134](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1134)，构造 [L911-L946](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L911-L946)，初始化 [L643-L646](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L643-L646) |
| `winona_battery_low_item` | `itemfn` 主模拟装 `inventoryitem`／`fueled`／`deployable`／`hauntable`；`OnDeploy` 生成结构、继承燃料百分比后移除自身 | `SetPrefabNameOverride("winona_battery_low")`；部署受 `handyperson` 标签限制。注册 [L1136](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1136)，部署 [L1023-L1035](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1023-L1035) |
| `winona_battery_low_item_placer` | `MakePlacer` 工厂＋`placer_postinit_fn`，把放置环叠在地面范围指示上 | `deployhelper_key = "winona_battery_engineering"`；此名由 `MakePlacer` 注册而非 `Prefab(…)`。[L1135](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1135) |
| `winona_battery_high` | `fn` 主模拟装 `fueled`／`timer`／`workable`／`circuitnode`／`battery`；宝石槽在两形态共用 `_gems`／`_gemsymfollowers` 表 | 魔法燃料、6 段、3 槽（每槽 2 段）；`GetGemSymbol(slot)="gem"..(4-slot)`。注册 [L1578](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1578)，挂载 [L1331-L1363](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1331-L1363)，槽位 [L166-L172](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L166-L172) |
| `winona_battery_high_item` | `itemfn` 同低级物品形态，额外初始化 `_gems`／`_brilliance_level`／`_shard_level`；`OnDeploy` 经 `CopyAllProperties` 把宝石与燃料带进结构 | 可插宝石（`ItemTradeTest` 门禁：gem 标签、非 precious，`purebrilliance` 要 `winona_lunar_2`、帽片要 `winona_lunar_1`）。注册 [L1581](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1581)，交易 [L1152-L1171](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1152-L1171)，部署 [L1467-L1480](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1467-L1480) |
| `winona_battery_high_item_placer` | `MakePlacer`＋`placer_postinit_fn` | 与低级同族的放置环。[L1579](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1579) |

碎裂 FX `winona_battery_high_shatterfx`、符号跟随 `purebrilliance_symbol_fx`、电线火花 `winona_battery_sparks` 的注册与生成链均在 [[reference/prefabs/winona_battery_high_shatterfx]]，本页只作关联，不重复登记。

### 发电机皮肤

| 简中名 | 结构皮肤及宿主 | 物品皮肤及宿主 |
|---|---|---|
| 文雅宝石发电机 | `winonabattery_high_fancy` → `winona_battery_high` | `winonabattery_high_item_fancy` → `winona_battery_high_item` |
| 锯齿宝石发电机 | `winonabattery_high_spike` → `winona_battery_high` | `winonabattery_high_item_spike` → `winona_battery_high_item` |
| 文雅发电机 | `winonabattery_low_fancy` → `winona_battery_low` | `winonabattery_low_item_fancy` → `winona_battery_low_item` |
| 锯齿发电机 | `winonabattery_low_spike` → `winona_battery_low` | `winonabattery_low_item_spike` → `winona_battery_low_item` |

注册键前缀写作 `winonabattery_`，实际宿主写作 `winona_battery_`。每项结构皮肤都有 `granted_items` 对应物品皮肤；物品项复用同档同款结构 build，`AddSkinLinkInput` 指回结构皮肤，且在藏品显示黑名单内。制作列表按产物和拥有状态筛选，`portableengineer` 决定使用物品配方还是直接建造配方。[逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19039-L19133) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2661-L2680) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L413990-L414027) · [配对输入](../../../raw/current/scripts/skins_defs_data.lua#L5104-L5107) · [藏品条目](../../../raw/current/scripts/item_blacklist.lua#L364-L367) · [显示判定](../../../raw/current/scripts/skinsutils.lua#L1453-L1460) · [配方](../../../raw/current/scripts/recipes.lua#L304-L313) · [选择器](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185)

两档的部署和包装都把现有 `GetSkinBuild()` 与 `skin_id` 传给对应形态。结构与 placer 以符号覆盖换外观，物品回调还归一库存图名。高级的燃料段回调重读当前皮肤 build 来恢复 `plug`，燃料耗空和进入过载各自重读 build 来设置 `plug_off`。解除过载时，计得的燃料段大于 0 才恢复 `plug`。低级放置演出先应用 `plug`，若 `fueled:IsEmpty()` 则换为 `plug_off`。[高级部署](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1467-L1479) · [高级回收生成](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L555-L562) · [低级部署](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1023-L1032) · [低级回收生成](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L342-L349) · [两档回调](../../../raw/current/scripts/prefabskin.lua#L449-L542) · [高级燃料段回调](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L820-L834) · [高级燃料耗空](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L795-L807) · [进入过载](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L744-L759) · [解除过载](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L706-L718) · [低级放置插头](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L722-L749)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：circuitnode` | 两档都设 `range=WINONA_BATTERY_RANGE`、`footprint=WINONA_ENGINEERING_FOOTPRINT`、`rangeincludesfootprint=true`、`connectsacrossplatforms=false`，接 `OnConnectCircuit`／`OnDisconnectCircuit` | 主模拟端；OnInit 用 `ConnectTo("engineeringbatterypowered")` 找设备 | [[reference/components/circuitnode]]；[低 L935-L941](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L935-L941)、[高 L1347-L1353](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1347-L1353) |
| `组件：powerload` | 本 Prefab 是电源，自身不装 powerload；读取连接设备的负载回算 `fueled.rate` | 回算由电路变化事件经零秒任务触发，与 consuming 无关：consuming 时按负载算 rate，否则清零 | [[reference/components/powerload]]；[低 L111-L148](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L111-L148)、[高 L350-L385](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L350-L385) |
| `组件：battery` | 单次取电入口：`CanBeUsedAsBattery`／`UseAsBattery`／`ResolvePartialChargeMult`，成本来自 `WINONA_WXBATTERY_COST` | 主模拟端；与周期电路供电是两条独立链 | [[reference/components/battery]]；[低 L943-L946](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L943-L946)、[高 L1355-L1358](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1355-L1358) |
| `组件：fueled` | 低：CHEMICAL（副 NIGHTMARE），`WINONA_BATTERY_LOW_MAX_FUEL_TIME`；高：MAGIC，`WINONA_BATTERY_HIGH_MAX_FUEL_TIME`，6 段 | 段位下降／耗尽驱动宝石碎裂 | [[reference/components/fueled]]；[低 L911-L926](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L911-L926)、[高 L1331-L1336](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1331-L1336) |
| `API／数据：TUNING` | `WINONA_BATTERY_RANGE=6.6`（含 footprint）、`WINONA_ENGINEERING_FOOTPRINT=1.6`、`WINONA_BATTERY_MIN_LOAD=0.1` | 此快照调参值，不是通用物理单位 | [tuning.lua L3681](../../../raw/current/scripts/tuning.lua#L3681)、[L3740-L3758](../../../raw/current/scripts/tuning.lua#L3740-L3758) |
| `关联 Prefab：winona_battery_*_item_placer` | 放置预览实体，由 `MakePlacer` 注册并叠接范围环 | 仅部署阶段存在，随预览清理 | [低 L1135](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L1135)、[高 L1579](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1579) |
| `关联 Prefab：FX 族` | 碎裂／火花／符号跟随由宿主生成，注册归 FX 页 | 两形态都会经同一 `SetGem` 生成符号层 | [[reference/prefabs/winona_battery_high_shatterfx]]；[SetGem L263-L292](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L263-L292) |
| `关联 Prefab：alterguardianhatshard`（启迪碎片） | 宝石之一，走 `SetGem` 专属分支：生成 `alterguardianhatshard_symbol_fx` 符号层并把燃料消耗切到 shard 充能条；trader 门禁要求给电者有 `winona_lunar_1` 技能 | 高级结构态 trader 接入；其余宝石走通用 `OverrideSymbol` 分支 | [[reference/prefabs/alterguardianhatshard]]；[SetGem 分支 L275-L287](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L275-L287)、[trader 门禁 L1152-L1165](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1152-L1165) |

## 薇诺娜电路供电接入（宿主侧顺序与门禁）

> 本节是三页共享主章节：`winona-batteries`（宿主）、`winona-catapult`、`winona-spotlight` 引用它。要改动本节须先改这里，再同步两页；不要并行改。

### 1. 双向发现：标签、范围与平台门禁

- 电源侧自身带 `engineeringbattery`，用 `ConnectTo("engineeringbatterypowered")` 找设备；用电设备（投石机、聚光灯）自身带 `engineeringbatterypowered`，用 `ConnectTo("engineeringbattery")` 找电源。方向相反，不能把一侧标签当另一侧。[电源低 L645/L864](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L645)、[电源高 L966/L1271](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L966)、[设备炮台 L372/L1029](../../../raw/current/scripts/prefabs/winona_catapult.lua#L372)、[设备聚光灯 L1027/L1049](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1027)
- 四个宿主的配置完全一致：`SetRange(WINONA_BATTERY_RANGE)`、`SetFootprint(WINONA_ENGINEERING_FOOTPRINT)`、`rangeincludesfootprint=true`、`connectsacrossplatforms=false`。`range` 与 footprint 过滤**只在 `ConnectTo` 发现入口**生效；`AddNode`／`RemoveNode` 不重查范围、标签、平台或可见性。[组件接口](../../../raw/current/scripts/components/circuitnode.lua#L32-L56)、[低 L935-L941](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L935-L941)
- `circuitnode` 不提供电量；`AddNode`／`RemoveNode` 先更新本端再递归对端，回调期间双方集合可能不一致；清理钩子先清本端 `ondisconnectfn` 再 `Disconnect`，所以**本端断开回调不会重放**，对端仍收到移除。不能只靠本端回调撤销宿主自己的周期任务。详见 [[reference/components/circuitnode]]。

### 2. 供电 tick：AddBatteryPower

- 两档电源同构：`PERIOD=0.5`，`StartBattery` 建立周期任务，每次 `ForEachNode` 给每个直接邻居 `node:AddBatteryPower(PERIOD + math.random(2,6)*FRAMES)`；时长带帧抖动，不是「电量格数」。`OnConnectCircuit` 在 `fueled.consuming` 时启动；`OnDisconnectCircuit` 在 `IsConnected()` 转假时 `StopBattery`。[低 L88-L109/L161-L173](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L88-L173)、[高 L327-L348](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L327-L348)
- 设备侧接收后各自维护有时限的 `_powertask`：聚光灯 `AddBatteryPower → SetPowered(inst,true,duration)`，到时 `SetPowered(false)` 并停世界状态监听；投石机 `AddBatteryPower` 在剩余时长不足时重排 `PowerOff`，`PowerOff` 会移除 `activatable`。[聚光灯 L674-L702/L892-L894](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L674-L702)、[投石机 L848-L873](../../../raw/current/scripts/prefabs/winona_catapult.lua#L848-L873)

### 3. 负载回算与重算通知

- `UpdateCircuitPower` 由电路变化事件经零秒任务触发，调用本身**不以 consuming 为前提**；进函数后先清 `_circuittask`，再按 `fueled.consuming` 分两条：不 consuming 时直接把 `rate` 置 0；consuming 时才遍历节点算负载。遍历中读 `powerload:GetLoad()`（无组件按 1；`_noidledrain` 且节点 idle 则跳过；`<=0` 跳过），用该设备相邻且正在耗电的电源数均摊得 `total_load`，最后 `rate = _noidledrain and total_load or math.max(total_load, WINONA_BATTERY_MIN_LOAD)`。因此 0.1 下限只在**未开 `_noidledrain` 且正在 consuming** 时兜底；开 `_noidledrain` 时直接用 `total_load`（可为 0，含跳过 idle 后的结果）。设备全为零负载是否导致零消耗取决于这两条分支。[低 L111-L148](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L111-L148)、[高 L350-L385](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L350-L385)
- `powerload:SetLoad` **只赋值、不通知电源**。真正触发重算的是设备状态变化处调用本宿主的 `OnCircuitChanged`：向直接邻居 `PushEvent("engineeringcircuitchanged")`，电源监听到后用零秒任务合并 `UpdateCircuitPower`。[聚光灯 L552-L559/L575-L593](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L552-L593)、[投石机 L732-L750](../../../raw/current/scripts/prefabs/winona_catapult.lua#L732-L750)、[电源监听 低 L949](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L949)
- 单次取电（`battery`／`batteryuser`）与电路供电互不替代：取电按 `WINONA_WXBATTERY_COST` 扣一次燃料，电路供电按上面 rate 持续扣。移除 `battery` 组件不停止电路任务。[tuning L3740](../../../raw/current/scripts/tuning.lua#L3740)、[[reference/components/battery#常见陷阱与限制]]

### 4. 加载时序：设备先只启用，再由电源 postpass 发现

- 新实体：设备零秒 `OnInit` 用 `ConnectTo(对应电源标签)` 主动找电源；电源零秒 `OnInit` 用 `ConnectTo("engineeringbatterypowered")` 主动找设备。[炮台 L370-L373](../../../raw/current/scripts/prefabs/winona_catapult.lua#L370-L373)、[聚光灯 L1025-L1028](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1025-L1028)
- 读档：设备 `OnLoad` 取消 `_inittask` 后**只调用 `ConnectTo(nil)`**（启用本端、不扫描），注释写明「leave the initial connection to batteries' OnPostLoad」；电源的 `OnLoadPostPass` 若发现 `_inittask` 仍在则取消并改走 `OnInit` 扫描。因此读档后拓扑由**电源侧 postpass** 建立，不能写成设备在 OnLoad 自行扫描。[聚光灯 L1015-L1022](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L1015-L1022)、[炮台 L329-L358](../../../raw/current/scripts/prefabs/winona_catapult.lua#L329-L358)、[电源低 L643-L652](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L643-L652)
- 连接／断开时的 wire 火花与遮罩显示由设备侧 `OnConnectCircuit`／`OnDisconnectCircuit` 负责，FX 生成链归 [[reference/prefabs/winona_battery_high_shatterfx]]，本节不重复。

## 典型接入

### 调整电源发现半径（只影响后续主动扫描）

- 前提与选择：模组根 `modmain.lua`，服务端实例；沿用原 `circuitnode` 与全套回调，不替换拓扑管理。
- 生效与撤销：`SetRange(10)` 只改这台电源**主动 `ConnectTo` 时 finder 的搜索上限**，不是两台设备之间「有效连线半径」的精确值——候选仍要对端有 `circuitnode` 且启用、可见、过 footprint 扣减（`rangeincludesfootprint` 时）与平台门禁，设备侧主动扫描仍用设备自己的 `range` 配置。它不删除已有边、不自动重连；要重建须保留宿主 `OnInit`／回调与门禁。停用并重载即恢复默认。本作读档**不保存连接图**：`OnSave` 只写燃料／技能等字段，拓扑由 `OnLoadPostPass` 重扫重建，因此不存在「已保存连接」被该赋值撤销或保留的说法。[finder 与门禁](../../../raw/current/scripts/components/circuitnode.lua#L32-L56)、[AddNode 双向建边](../../../raw/current/scripts/components/circuitnode.lua#L82-L90)、[电源 OnSave](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L599-L611)、[读档 postpass 重扫](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L643-L652)

```lua
AddPrefabPostInit("winona_battery_low", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    local node = inst.components.circuitnode
    if node ~= nil then
        node:SetRange(10)
    end
end)
```

- 调整与验证：`10` 是本端 finder 的世界单位搜索上限，替换按需；默认 `WINONA_BATTERY_RANGE=6.6` 含 footprint，半径与 footprint 的额外距离判定都只在下一次 `ConnectTo` 时用，且对端配置不因本端赋值改变。未做游戏运行验证。

## 常见陷阱与限制

- **误区：碎裂 FX 是同帧判重。** `LoseGem` 每次先 `SpawnPrefab("winona_battery_high_shatterfx")` 新壳（工厂默认 `redgem_shatter`），再比较所需 `gemname.."_shatter"` 是否已是当前动画、不同才重播；这是「新壳默认动画比较」，不是跨调用的同帧标记去重，也不限制同帧 FX 数量。[L149-L162](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L149-L162)、[[reference/prefabs/winona_battery_high_shatterfx#常见陷阱与限制]]
- **「连上节点」不等于「有电」／「有电」不等于「有燃料」。** 集合只给邻居，供电靠电源 tick 的 `AddBatteryPower`，扣量靠 `fueled`；仅在未开 `_noidledrain` 且 consuming 时 `powerload` 归零才被 `WINONA_BATTERY_MIN_LOAD` 兜底到 0.1，开 `_noidledrain` 时用实际 `total_load`（可为 0）。[供电](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L88-L109)、[结算](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L111-L148)
- **别把 finder 半径或对端满额标签当所有入口硬约束。** 范围／平台过滤只在发现入口；`ConnectTo(nil)` 不扫描，`AddNode` 不复查。[circuitnode](../../../raw/current/scripts/components/circuitnode.lua#L59-L107)
- **别用 `IsIdle` 判断设备是否关机。** 投石机睡眠与唤醒未锁目标时都 `SetLoad(...,true)`，idle 只是负载分类。[炮台 L758-L795](../../../raw/current/scripts/prefabs/winona_catapult.lua#L758-L795)、[[reference/components/powerload#不把待机误判为关机]]

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验两档发电机皮肤的实际宿主、简中名、结构物品配对、部署回收和插头覆盖。
- 源码审阅：2026-11-16，Steam buildid 26474873；核验两档注册／物品／placer、宝石槽与取电门禁、供电与负载结算、双向标签、加载时序；复用同版 [[reference/components/circuitnode]]／[[reference/components/powerload]]／[[reference/components/electricconnector]] 语义，battery／batteryuser 页基线为 26335394，但两张组件页的源码文件在此版未变动。
- 未覆盖：两档完整技能树效率与超载数值流程、宝石动画资源存在性、installed 模组对连接回调的组合、跨分片／平台场景。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/winona-catapult]]（供电主章节的引用方：用电设备之一）
- [[reference/prefabs/winona-spotlight]]（供电主章节的引用方：用电设备之一）
- [[reference/prefabs/winona_battery_high_shatterfx]]（碎裂／火花／符号跟随 FX 主归属）
- [[reference/components/circuitnode]]、[[reference/components/powerload]]、[[reference/components/battery]]、[[reference/components/batteryuser]]
返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
