---
title: "弹簧秤（pocket_scale）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "原版一次性称重工具 pocket_scale：科学机器配方、100 次耐久，WEIGH_ITEM 称同持有者的 weighable_fish 物品并由玩家 SG 在动作第 30 帧按重量与比例播报；每次真正执行的称重扣 1 次、耗尽即删除。工具自身只做类型标签与回调委派，重量数据归 weighable。"
aliases: ["pocket_scale", "弹簧秤", "便携秤", "称重工具", "Pocket Scale", "称鱼"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pocket_scale.lua", "components/finiteuses.lua", "components/fuel.lua", "components/burnable.lua", "components/inventoryitem.lua", "standardcomponents.lua", "simutil.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "recipes.lua", "prefabs/blueprint.lua", "tuning.lua", "constants.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 弹簧秤（pocket_scale）

## 快速判断

- 职责与适用：`prefabs/pocket_scale.lua` 单文件单注册、单工厂 `fn()`，无变体、无 postinit、无皮肤分支（全文 63 行）。物品（inventoryitem）＋称重工具（itemweigher，`type=TROPHYSCALE_TYPES.FISH`）＋100 次耐久；不是装备、无 machine、无武器组件。[注册](../../../raw/current/scripts/prefabs/pocket_scale.lua#L63)、[工厂](../../../raw/current/scripts/prefabs/pocket_scale.lua#L13-L61)
- 优先使用：秤侧接口与回调语义（`type`、`SetOnDoWeighInFn`、`DoWeighIn`）读 [[reference/components/itemweigher]]；被称物的重量、比例与捕获者读 [[reference/components/weighable]]；建筑称重台是另一条动作，见 [[reference/components/trophyscale]]。本页只覆盖 prefab 侧：构造顺序、耐久、配方与获取。
- 重要副作用：每次真正执行的 `WEIGH_ITEM` 调 `doweight` 扣 1 次耐久并返回 true；耐久耗尽由 `SetOnFinished(inst.Remove)` **直接删除工具**，没有残件或修理入口。重量为 nil 时动作不执行，不扣耐久也不播报。
- 修改边界：`trophyscale_fish`／`donotautopick` 标签在 `SetPristine` 前加（客户端可见），组件全在主模拟；耐久上限、燃料值、烧毁时长与 `scrapbook_specialinfo` 都在构造时一次写入（读 TUNING 键或字面量），改 TUNING 只影响之后新建的实例，逐实例改要用 postinit 覆盖。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pocket_scale` | `fn()` 直接构造：实体组件（Transform／AnimState／Network）→ `MakeInventoryPhysics` → bank／build `pocket_scale`＋`idle` → `MakeInventoryFloatable("small", 0.0, 0.8)` → pristine 标签 `trophyscale_fish`／`donotautopick`＋`scrapbook_specialinfo="POCKETSCALE"` → `SetPristine`（非主模拟返回）→ 主模拟：inspectable → finiteuses → itemweigher → inventoryitem → fuel → `MakeSmallBurnable`＋`MakeSmallPropagator`＋`MakeHauntableLaunchAndIgnite` | 物品＋称重工具；`assets` 仅 `anim/pocket_scale.zip`。[工厂](../../../raw/current/scripts/prefabs/pocket_scale.lua#L13-L61)、[资源](../../../raw/current/scripts/prefabs/pocket_scale.lua#L1-L4) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.POCKET_SCALE`＝弹簧秤（Pocket Scale）。`便携秤` 是既有组件页沿用的需求措辞（见 aliases），不是 .po 官方名。[名称](../../../raw/current/scripts/languages/chinese_s.po#L349889-L349892)

数值（`seg_time`＝30 秒，[tuning.lua#L19-L29](../../../raw/current/scripts/tuning.lua#L19-L29)）：

| 项 | 键 | 实际值 |
|---|---|---|
| 耐久 | `TUNING.POCKETSCALE_USES` | 100 次，每次称重扣 1（[tuning.lua#L223](../../../raw/current/scripts/tuning.lua#L223)、[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L42-L45)） |
| 单次扣量 | `doweight` 内 `finiteuses:Use(1)` | 固定 1；`finiteuses` 存在才扣，回调恒 `return true`（[回调](../../../raw/current/scripts/prefabs/pocket_scale.lua#L6-L11)） |
| 耗尽行为 | `SetOnFinished(inst.Remove)` | 归零即删除物品（[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L45)、[SetUses 归零分支](../../../raw/current/scripts/components/finiteuses.lua#L64-L79)） |
| 重物阈值 | `TUNING.WEIGHABLE_HEAVY_WEIGHT_PERCENT` | 权重比例 ≥0.8 播重物台词（[tuning.lua#L337](../../../raw/current/scripts/tuning.lua#L337)、[播报](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10009-L10014)） |
| 作燃料 | `fuel.fuelvalue`＝`TUNING.TINY_FUEL` | 7.5；`fueltype` 未改＝BURNABLE（`FUELTYPE.BURNABLE`＝"BURNABLE"），标签为 `BURNABLE_fuel`（[tuning.lua#L1683](../../../raw/current/scripts/tuning.lua#L1683)、[常量](../../../raw/current/scripts/constants.lua#L1994-L1996)、[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L53-L54)） |
| 烧毁时长 | `MakeSmallBurnable(TUNING.SMALL_BURNTIME)` | 7.5 秒，烧完生成 `ash` 并 `Remove`（[tuning.lua#L1691](../../../raw/current/scripts/tuning.lua#L1691)、[成灰](../../../raw/current/scripts/standardcomponents.lua#L18-L44)） |
| 浮态 | `MakeInventoryFloatable("small", 0.0, 0.8)` | 小号浮态、纵向偏移 0、缩放 0.8；`sinks` 默认 false → 落水不沉（[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584)、[默认 sinks](../../../raw/current/scripts/components/inventoryitem.lua#L75)） |
| 作祟 | `MakeHauntableLaunchAndIgnite` | 回调不抽概率，传给 `Launch` 的基础速度为 3。作祟值 1，冷却 3 秒；回调返回 true，不点火（[helper](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[常量](../../../raw/current/scripts/tuning.lua#L3054-L3075)） |

获取途径：

| 途径 | 条件与证据 |
|---|---|
| 配方 | 木头 `log`×1＋石头 `cutstone`×1＋金块 `goldnugget`×1，`TECH.SCIENCE_ONE`＝`{SCIENCE=1}`；该档由科学机器 `PROTOTYPER_TREES.SCIENCEMACHINE` 提供（[recipes.lua#L643](../../../raw/current/scripts/recipes.lua#L643)、[科技](../../../raw/current/scripts/constants.lua#L1245)、[原型台](../../../raw/current/scripts/tuning.lua#L1270-L1275)） |
| 图纸 | 有：配方有科技等级且不带 `nounlock`，`blueprint.lua` 按配方表注册 `pocket_scale_blueprint`（[门禁](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[注册循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)） |
| 常驻加载 | `prefablist.lua` 直接列出（[L937](../../../raw/current/scripts/prefablist.lua#L937)） |
| 生成入口 | 全 scripts 按带引号字面量检索 `"pocket_scale"`，只命中 `prefablist`、`recipes_filter`、配方、图鉴与本文件注册，没有 `SpawnPrefab("pocket_scale")`；物品只能靠配方产出（检索范围 raw/current/scripts） |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：itemweigher | `type = TROPHYSCALE_TYPES.FISH`（属性 setter 挂 `trophyscale_fish` 标签）、`SetOnDoWeighInFn(doweight)` | 主模拟；类型标签是动作发现的配对依据 | [[reference/components/itemweigher#关键接口]]；[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L47-L49)、[常量](../../../raw/current/scripts/constants.lua#L2264-L2268) |
| 组件：finiteuses | `SetMaxUses/SetUses(POCKETSCALE_USES)`、`SetOnFinished(inst.Remove)` | 主模拟；不进 `consumption` 表（扣量由回调手写） | [[reference/components/finiteuses]]；[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L42-L45) |
| 组件：inventoryitem／inspectable | 无自定义回调（掉落／入袋不触发任何开关）；检视走通用描述 | 主模拟 | [[reference/components/inventoryitem#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/pocket_scale.lua#L40-L51) |
| 组件：fuel／burnable／propagator | 可燃可作燃料；`MakeSmallBurnable(SMALL_BURNTIME)`＋`MakeSmallPropagator`，点燃后 `persists=false`、烧完成灰删除 | 主模拟 | [[reference/components/burnable#关键接口]]、[[reference/components/fuel#关键接口]]；[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L53-L58)、[成灰](../../../raw/current/scripts/standardcomponents.lua#L18-L44) |
| 组件：hauntable | `MakeHauntableLaunchAndIgnite`：弹飞＋作祟值 1 | 主模拟 | [[reference/components/hauntable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/pocket_scale.lua#L58) |
| API／动作：`WEIGH_ITEM` | 秤侧发现：遍历 `TROPHYSCALE_TYPES`，`trophyscale_<v>` 对目标 `weighable_<v>` 且目标归使用者（`IsGrandOwner`）才给动作；执行端只复查秤的 `fire`／`burnt` 后调 `DoWeighIn` | 服务端执行；动作的物品侧方向见 [[reference/components/itemweigher#关键接口]] | [发现](../../../raw/current/scripts/componentactions.lua#L1459-L1466)、[执行](../../../raw/current/scripts/actions.lua#L4687-L4702) |
| 关联 Prefab：`pocket_scale_blueprint` | 配方对应的图纸实体（可学习后解锁），本身不参与称重 | 由 `blueprint.lua` 按 `AllRecipes` 动态注册 | [注册循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)；图纸机制见 [[reference/prefabs/blueprints]] |
| API／数据：`scrapbook_specialinfo = "POCKETSCALE"` | 图鉴页脚注标记；图鉴条目同时记录 `finiteuses=100`、`fuelvalue=7.5`、`specialinfo="POCKETSCALE"` | 静态声明 | [声明](../../../raw/current/scripts/prefabs/pocket_scale.lua#L32)、[图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1143) |
| API／数据：`donotautopick` 标签 | 排除在自动拾取候选之外（与 `irreplaceable`、`structure` 等同在 `PICKUP_CANT_TAGS`；另有一条检查只排除正在燃烧／阴燃的目标，未点燃的秤不受影响） | 标签在 pristine 前加，两端可读 | [标签](../../../raw/current/scripts/prefabs/pocket_scale.lua#L30)、[禁止表](../../../raw/current/scripts/simutil.lua#L407-L417)、[燃烧检查](../../../raw/current/scripts/simutil.lua#L433-L434) |
| 资源：anim／音效 | `anim/pocket_scale.zip`；玩家 SG 播 `action_uniqueitem_pre`＋`pocket_scale_weigh`、覆盖符号 `swap_pocket_scale_body`（取自 `pocket_scale` build 的 `pocket_scale_body`）、音效 `hookline/common/trophyscale_fish/pocket` 与 `pocket_pop`；寄居蟹的称鱼演出复用同一套动画与符号 | 静态声明；播放端是玩家／NPC 而非物品 | [SG 动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9988-L9992)、[收尾音](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10022-L10026)、[寄居蟹](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2486-L2496) |
| 消费者：寄居蟹称鱼演出 | 交付鱼的判定里尺寸档不足的鱼走 else 分支：读 `weighable:GetWeight()` 组拒收台词，推 `use_pocket_scale` 播 `pocket_scale_weigh`；她**不持有也不生成**口袋秤 | 服务端 NPC 事件，不是玩家动作 | [触发](../../../raw/current/scripts/prefabs/hermitcrab.lua#L294-L304)、[状态](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2486-L2501) |

### 称重链（宿主侧只接线，不搬组件实现）

1. 动作候选在 `itemweigher` 的 componentaction 里按类型标签配对并检查目标归属，秤自身不判断重量（[发现](../../../raw/current/scripts/componentactions.lua#L1459-L1466)）。
2. 玩家进入 `use_pocket_scale`：服务端第 30 帧先取目标 `weighable:GetWeight()`，非 nil 时才 `PerformBufferedAction()` —— 这一步才真正调用 `ACTIONS.WEIGH_ITEM.fn` → `DoWeighIn` → `doweight` 扣耐久并返回 true（[读取与执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10009-L10020)、[动作实现](../../../raw/current/scripts/actions.lua#L4687-L4702)）。
3. 播报由玩家 SG 组织：`GetWeightPercent() >= WEIGHABLE_HEAVY_WEIGHT_PERCENT` 选重物台词，重量按两位小数格式化；工具回调返回 true 只表示“动作成功”，不表示秤测过重量（[播报](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10009-L10014)）。

## 典型接入

### 提高弹簧秤耐久（不改变称重语义）

- 前提与选择：服务端 `modmain.lua`。耐久上限是工厂里的 `TUNING.POCKETSCALE_USES` 读取值，改 postinit 比改 TUNING 更局部（不影响其他读该键的逻辑）。`TheWorld` 须 `GLOBAL.` 前缀（[CreateEnvironment](../../../raw/current/scripts/mods.lua#L258-L292)）。
- 生效与撤销：postinit 在工厂返回后执行，只影响之后新建／读档重建的实例；耐久当前值随 `finiteuses` 存档保存：存档里记了已用次数的老秤读档后保留该次数、上限变为新值；满次存档不写次数（`OnSave` 仅在 `current ~= total` 时记录），读档即为新上限满次。停用模组后新造工具恢复 100 次。

```lua
-- modmain.lua：弹簧秤耐久 100 → 500 次，其余行为不变
AddPrefabPostInit("pocket_scale", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local finiteuses = inst.components.finiteuses
    if finiteuses ~= nil then
        finiteuses:SetMaxUses(500)
        finiteuses:SetUses(500)
    end
end)
```

- 调整与验证：单位是“次”，每次称重固定扣 1（[扣量](../../../raw/current/scripts/prefabs/pocket_scale.lua#L6-L11)）。只改上限不碰 `SetOnFinished`，归零仍删除；若把 onfinished 换成空函数，次数归零后工具不消失但仍停在 0 次（`SetUses` 只夹到 0），等于不限次，需自行决定是否接受这种副作用。

## 常见陷阱与限制

- **误区：秤负责测量与显示重量**：它不计算重量、不播报；台词由玩家 SG 在动作第 30 帧用 `weighable` 的字段组织，秤侧返回 true 只表示动作成功。[读取](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10009-L10014)、[回调](../../../raw/current/scripts/prefabs/pocket_scale.lua#L6-L11)
- **边界：重量为 nil 时不扣耐久**：`weight ~= nil and inst:PerformBufferedAction()` 短路，动作根本不执行，工具与目标都没变化。[门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10009-L10011)
- **边界：能被称的前提是“归你所有”**：动作发现要求目标 `weighable_fish` 标签且 `IsGrandOwner(doer)`，把别人的鱼丢在地上称不了；同时秤的类型标签必须与目标类型配对（`TROPHYSCALE_TYPES` 仅 fish／oversizedveggies）。[发现](../../../raw/current/scripts/componentactions.lua#L1459-L1466)、[常量](../../../raw/current/scripts/constants.lua#L2264-L2268)
- **边界：100 次后消失，且不可修**：无 `repairable`／`repairer`，耐久归零走 `Remove`；燃料与可燃组件让它可以被烧掉（7.5 秒成灰）或当燃料（7.5）。[删除](../../../raw/current/scripts/prefabs/pocket_scale.lua#L45)、[燃烧](../../../raw/current/scripts/prefabs/pocket_scale.lua#L53-L58)
- **边界：作祟只弹飞不点火**：`MakeHauntableLaunchAndIgnite` 注册的是抛飞回调，别按函数名推断会自燃。[helper](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **边界：与奖杯称重台是两条动作**：建筑侧的比较／留存纪录走 `trophyscale`，共用 `TROPHYSCALE_TYPES` 标签不代表行为相同，见 [[reference/components/trophyscale]]。
- **组件侧限制不在本页**：移除钩子、失败原因不透传、期望配置自动存档等归 [[reference/components/itemweigher#常见陷阱与限制]]。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。作祟直接调用 Launch，基础速度为 3，作祟值为 1，冷却 3 秒。回调返回真，不点火。仅静态核对，未实机测试。
- 源码审阅：2026-11-16，Steam buildid 26474873（`raw/current/BUILD.txt`）。逐行核对 `prefabs/pocket_scale.lua` 全文（63 行、单注册、工厂顺序、标签与回调）、`finiteuses` 的 `SetUses` 归零分支与 `SetOnFinished`、`fuel` 默认、`burnable` 结束成灰链、`inventoryitem` 默认 `sinks`、`simutil` 自动拾取禁止表、`componentactions` 秤侧发现与 `actions` 执行、`SGwilson` 第 30 帧读取与播报、配方与 `TECH.SCIENCE_ONE`、`blueprint` 注册门禁、`standardcomponents` 三个 helper 与作祟常量、图鉴条目、简中名称键。
- 未覆盖：多人同场同时称重与客户端表现、耐久上限改动后的旧存档实机行为、图纸在世界中的实际掉落来源；重量与比例语义归 [[reference/components/weighable]]。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/tools-field-index|装备·工具与野外实用]]、[[index/reference/prefabs/index|Prefab 索引]]；工具侧接口 [[reference/components/itemweigher]]，被称物数据 [[reference/components/weighable]]。
