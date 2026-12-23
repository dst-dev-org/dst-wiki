---
title: "漂浮灯笼（miniboatlantern，附属光源 miniboatlanternlight）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "原版海面漂浮照明物 miniboatlantern：MAGIC 燃料且不可补，放下点亮、入袋熄灭；有燃料且在开阔海面时在出生点 6 单位内自主漂移，自燃倒计时（1,296–2,870 秒）到期自动点燃、1.7 秒烧毁后消失（陆上留灰、海面不留）；同文件另注册随灯生成的附属光源实体 miniboatlanternlight。"
aliases: ["miniboatlantern", "漂浮灯笼", "Floating Lantern", "船用微灯", "海上漂灯", "小舟灯"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/miniboatlantern.lua", "brains/miniboatlanternbrain.lua", "stategraphs/SGminiboatlantern.lua", "components/fueled.lua", "components/fuel.lua", "components/burnable.lua", "components/inventoryitem.lua", "components/timer.lua", "components/map.lua", "components/container.lua", "entityscript.lua", "mainfunctions.lua", "prefablist.lua", "mods.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "constants.lua", "prefabs/blueprint.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 漂浮灯笼（miniboatlantern，附属光源 miniboatlanternlight）

## 快速判断

- 职责与适用：`prefabs/miniboatlantern.lua` 注册两件——物品本体 `miniboatlantern`（可拾取、漂浮、可燃、可作燃料的照明物）与**附属光源** `miniboatlanternlight`（`TurnOn` 生成的纯光 FX；Lua 显式移除只见于 `TurnOff`，烧毁或灭火删除本体时不调用它，引擎父挂的随父删除效果待实测；不单独成页）。适用于“丢进海里会自己漂走并照亮的灯”。[注册](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L316-L317)
- 优先使用：灯具页对照 [[reference/prefabs/lantern|提灯]]；易混对照：[[reference/prefabs/floatinglantern|天灯]]（po 名“天灯”）是放飞天灯，与本页“漂浮灯笼”（miniboatlantern）为不同注册；本页光源实体的参数、同步与清理总表归 [[reference/prefabs/wormlight#注册与构造|灯具光源族]]；气球离场 FX 归 [[reference/prefabs/boat_mast_sink_fx]]；船件类目见 [[reference/prefabs/boat-patches]]。
- 重要副作用：放下即点亮、入袋即熄灭（燃料消耗与自燃倒计时同步暂停／恢复）；燃料**不可补**（`accepting` 保持 false，且 `fueltype=MAGIC` 无对应燃料物）；构造时自燃倒计时 1,296–2,870 秒总短于 2,880 秒燃料续航，因此放在地上／海面时通常**先被自己点燃**，1.7 秒烧毁：出烟（仍有燃料时另有气球）、陆地上生成灰烬，本体随即消失。灭火（`onextinguish`）同样直接删本体。
- 修改边界：标签、`no_wet_prefix`、6 面朝向与浮态在 `SetPristine` 前，其余组件全在主模拟；光源参数与闪烁硬编码在光源工厂与 `OnUpdateFlicker`（非 TUNING 键）；漂移由 brain（海面门禁）与 locomotor 共同决定，`OnInventoryLanded` 的加速分支只对可通行落点生效。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `miniboatlantern` | `fn()` 直接构造，无包装工厂：实体组件＋`MakeInventoryPhysics` → bank `lantern_boat`／build `yotc_lantern_boat` → `SetSixFaced` → `MakeInventoryFloatable("small", 0.165, 1)` → 公共端标签 `light`＋`no_wet_prefix` → `SetPristine`（非主模拟返回）→ 主模拟挂组件 → `TurnOn` → 事件监听与存读回调 | 物品＋照明＋漂移＋可燃四类职责；`assets` 仅 `anim/yotc_lantern_boat.zip`。[工厂](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L232-L314)、[资源](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L1-L4) |
| `miniboatlanternlight` | `lanternlightfn()`：Transform／Light／Network，`FX` 标签；0.1 秒闪烁任务在 `SetPristine` 前起、两端都跑；主模拟 `persists=false` | **附属光源**：同文件返回的第 2 个 Prefab——**计注册、不计物品形态**（批次与叶索引按“文件返回注册”口径计数），但不单独成页；参数与双端闪烁模型见 [[reference/prefabs/wormlight]]，本页只记宿主侧生成／清理。[构造](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L203-L230) |

主模拟组件顺序（[fn](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L257-L313)）：inspectable → inventoryitem（`nobounce`，`SetOnDroppedFn(OnDropped)`／`SetOnPutInInventoryFn(OnPutInInventory)`）→ locomotor（`EnableGroundSpeedMultiplier(false)`、`SetTriggersCreep(false)`、初速 0.4、`pathcaps={allowocean=true, ignoreLand=true}`）→ fueled → fuel → knownlocations → `SGminiboatlantern`＋brain → `MakeSmallBurnable(MINIBOATLANTERN_BURNTIME)`＋`MakeSmallPropagator`＋`burnable.ignorefuel=true` → timer＋`StartSelfCombustionTimer` → hauntable → `TurnOn` → 监听 `on_landed`／`onburnt`／`onextinguish`／`timerdone`。

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.MINIBOATLANTERN`＝漂浮灯笼（Floating Lantern）；`MINIBOATLANTERNLIGHT` 在该文件中无 NAMES 键（按精确键检索），光源实体只有注册名。[名称](../../../raw/current/scripts/languages/chinese_s.po#L348234-L348237)

数值（`seg_time`＝30 秒、`total_day_time`＝480 秒，[tuning.lua#L19-L29](../../../raw/current/scripts/tuning.lua#L19-L29)）：

| 项 | 键 | 实际值 |
|---|---|---|
| 燃料续航 | `TUNING.MINIBOATLANTERN_LIGHTTIME`＝`total_day_time`×6 | 2,880 燃料单位；`fueled.rate`＝1、`period`＝1 秒 → 2,880 秒＝6 个昼夜（[tuning.lua#L5264](../../../raw/current/scripts/tuning.lua#L5264)、[rate／period](../../../raw/current/scripts/components/fueled.lua#L89-L98)） |
| 自燃倒计时 | `StartSelfCombustionTimer`：`math.random(maxfuel*0.45, maxfuel)` 再与 `currentfuel-10` 取小 | 构造时 1,296–2,870 秒；到期由 `OnTimerDone` 点燃（未在烧且仍有燃料时）（[实现](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L53-L60)、[到期](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L45-L51)） |
| 点燃首扣 | `TURNON_FUELED_CONSUMPTION`／`TURNON_FULL_FUELED_CONSUMPTION` | 0.5 秒量／满燃料 1/60 秒量（[tuning.lua#L1678-L1679](../../../raw/current/scripts/tuning.lua#L1678-L1679)、[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L279)） |
| 烧毁时长 | `TUNING.MINIBOATLANTERN_BURNTIME` | 1.7 秒（[tuning.lua#L5265](../../../raw/current/scripts/tuning.lua#L5265)） |
| 作燃料 | `fuel.fuelvalue`＝`TUNING.SMALL_FUEL` | 15；`fueltype` 未改＝BURNABLE（`FUELTYPE.BURNABLE`＝"BURNABLE"），标签为 `BURNABLE_fuel`（[fuel 默认](../../../raw/current/scripts/components/fuel.lua#L10-L19)、[常量](../../../raw/current/scripts/constants.lua#L1994-L1996)、[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L281-L282)） |
| 漂移 | `MINIBOATLANTERN_SPEED`／`_ACCELERATION`／`_WANDER_DIST` | 0.4／每帧 +0.3×FRAMES（约 1.3 秒到顶速）／以 `home` 为圆心 6 单位（[tuning.lua#L5261-L5263](../../../raw/current/scripts/tuning.lua#L5261-L5263)） |
| 作祟 | `HAUNT_CHANCE_RARE`／`HAUNT_SMALL` | 10% 概率点燃、作祟值 3（[tuning.lua#L3063](../../../raw/current/scripts/tuning.lua#L3063)、[tuning.lua#L3068](../../../raw/current/scripts/tuning.lua#L3068)） |
| 浮态 | `MakeInventoryFloatable("small", 0.165, 1)` | 小号浮态、纵向偏移 0.165、缩放 1（[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584)） |

获取途径：

| 途径 | 条件与证据 |
|---|---|
| 配方 | 幸运金块 `lucky_goldnugget`×3，`TECH.PERDOFFERING_ONE`＝`{PERDOFFERING=1}`，`nounlock=true`、`actionstr="PERDOFFERING"`（供奉类配方）（[recipes.lua#L1191](../../../raw/current/scripts/recipes.lua#L1191)、[科技](../../../raw/current/scripts/constants.lua#L1272)） |
| 供奉科技来源 | 使用已启用原型台的年节神龛。各神龛的供品与科技见 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|活动建造与供奉科技]]。 |
| 图纸 | 无：`nounlock=true` 的配方被 `CanBlueprintSpecificRecipe` 排除，不注册 `miniboatlantern_blueprint`（[blueprint.lua#L62-L74](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[注册循环](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)） |
| 常驻加载 | `prefablist.lua` 直接列出（[L766](../../../raw/current/scripts/prefablist.lua#L766)） |
| 生成入口 | 全 scripts 按带引号字面量检索 `"miniboatlantern"`，只命中 `prefablist`、`recipes_filter`、配方、图鉴与本文件注册，没有 `SpawnPrefab("miniboatlantern")`；世界生成与掉落表也没有该 prefab（检索范围 raw/current/scripts） |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fueled | `fueltype=FUELTYPE.MAGIC`（源码注释：无关联燃料）、`InitializeFuelLevel(LIGHTTIME)`、`SetDepletedFn(nofuel)`、FirstPeriod；`accepting` 保持默认 false → `CanAcceptFuelItem` 恒 false | 主模拟；周期 1 秒、rate 1；`StartConsuming/StopConsuming` 由 TurnOn／TurnOff 控制 | [[reference/components/fueled#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L275-L279)、[拒收](../../../raw/current/scripts/components/fueled.lua#L169-L175)、[消耗](../../../raw/current/scripts/components/fueled.lua#L325-L337) |
| 组件：fuel | `fuelvalue = TUNING.SMALL_FUEL`（15）；空灯仍可当火堆燃料 | 主模拟；`fueltype` 默认 BURNABLE | [[reference/components/fuel#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L281-L282) |
| 组件：inventoryitem | `nobounce`；`SetOnDroppedFn(OnDropped)`→TurnOn、`SetOnPutInInventoryFn(OnPutInInventory)`→TurnOff；落地时推 `on_landed` | 主模拟回调；`sinks` 默认 false → 落水不沉 | [[reference/components/inventoryitem#关键接口]]；[回调](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L284-L285)、[落地事件](../../../raw/current/scripts/components/inventoryitem.lua#L513-L536)、[默认 sinks](../../../raw/current/scripts/components/inventoryitem.lua#L75) |
| 组件：locomotor | 初速 0.4、`allowocean`＋`ignoreLand` 路径能力、不跟随地面速度倍率、不惊扰生物 | 主模拟；走路动画由 SG 的 walk 状态承担 | [[reference/components/locomotor#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L269-L273) |
| 组件：knownlocations | `home` 两个写入点：brain 初始化时记出生点、每次 `on_landed` 用新落点覆盖 | 主模拟 | [落地](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L145-L147)、[brain](../../../raw/current/scripts/brains/miniboatlanternbrain.lua#L28-L30) |
| 组件：timer | `self_combustion` 单计时：TurnOn `ResumeTimer`、TurnOff `PauseTimer`、nofuel `StopTimer`；到期即删除该计时再由 `timerdone` 驱动 | 主模拟；存档保存剩余时间与暂停态 | [[reference/components/timer#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L296-L297)、[停止](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L120)、[存读](../../../raw/current/scripts/components/timer.lua#L122-L142) |
| 组件：burnable＋propagator | `MakeSmallBurnable(BURNTIME 1.7)`＋`MakeSmallPropagator`；`burnable.ignorefuel=true` → 点燃／熄灭不联动照明燃料；燃烧结束走 `DefaultBurntFn` | 主模拟；点燃后 `persists=false`（DefaultBurnFn） | [[reference/components/burnable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L292-L294)、[结束](../../../raw/current/scripts/components/burnable.lua#L291-L315)、[成灰](../../../raw/current/scripts/standardcomponents.lua#L18-L44) |
| 组件：inspectable／hauntable | 默认检视（无自定义描述）；`SetHauntValue(HAUNT_SMALL)`＋`SetOnHauntFn(OnHaunt)`：10% 点燃后返回 false | 主模拟；作祟值 3 | [[reference/components/hauntable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L299-L301)、[OnHaunt](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L180-L187) |
| SG／Brain：`SGminiboatlantern`＋`miniboatlanternbrain` | brain 只一个 WhileNode：`ShouldMove` 成立时以 `home` 为圆心、半径 6 随机游走；SG 只有 idle 与 walk，idle 按是否海面播 `idle`／`idle_ground` | 主模拟；`floater_stopfloating` 与 `onturnoff` 都回 idle | [SG](../../../raw/current/scripts/stategraphs/SGminiboatlantern.lua#L21-L36)、[brain](../../../raw/current/scripts/brains/miniboatlanternbrain.lua#L10-L30) |
| 关联 Prefab：`miniboatlanternlight` | 点亮时 `SpawnPrefab` 并 `SetParent` 到本体，已有则复用；Lua 显式移除只见于 `TurnOff`（拾取／入袋、缺燃料两条入口，`Remove` 并置 nil）；烧毁／灭火不调用 `TurnOff`，此时引擎父挂随父实体删除的效果待实测 | 主模拟生成、联网可见；`persists=false` 不入存档 | [生成](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L62-L76)、[清理](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L78-L82)；参数见 [[reference/prefabs/wormlight]] |
| 关联 Prefab：`miniboatlantern_loseballoon`／`small_puff` | 缺燃料与“烧毁且仍有燃料”时出气球离场 FX；烧毁时先出 `small_puff` | 气球生成受 `POPULATING` 抑制，详见 [[reference/prefabs/boat_mast_sink_fx]] | [气球](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L104-L115)、[烧毁](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L168-L173)、[烟团](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L169) |
| API／数据：`light` 标签 | pristine 前常驻；不含 `turnedon`（无 machine 组件） | 两端可读 | [标签](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L251)；对比消费端见 [[reference/prefabs/lantern]] |
| 资源：anim／音效 | `anim/yotc_lantern_boat.zip`（bank `lantern_boat`／build `yotc_lantern_boat`，含 `glow` 符号层）；点亮循环音 `dontstarve/wilson/lantern_LP`（`lp` 声道） | 静态声明；zip 内部内容未核验 | [资源](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L1-L4)、[音效表](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L20-L23) |

### miniboatlanternlight（附属光源，同页简述）

- 生成与父挂：`TurnOn` 在服务端 `SpawnPrefab` 后 `SetParent(inst.entity)`，并显示本体 `glow` 符号层、恢复自燃计时、播 `lp` 循环音；`TurnOff` 删除光源、隐藏 `glow`、停止移动与燃料消耗、暂停计时并推 `onturnoff`（[TurnOn／TurnOff](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L62-L102)）。Lua 显式移除只见于 `TurnOff`：入袋／放入容器（`SetOnPutInInventoryFn`→`TurnOff`）与缺燃料（`nofuel`→`TurnOff`）都会 `_light:Remove()` 并置 nil（[清理](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L78-L82)、[缺燃料](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L117-L123)、[容器入口](../../../raw/current/scripts/components/container.lua#L537)）；烧毁（`onburnt`）与灭火（`onextinguish`）不调用 `TurnOff`，只出烟／气球并删除本体。光源用的是引擎父挂 `_light.entity:SetParent(inst.entity)`，不经 `AddChild`，因此不在 `EntityScript:Remove` 遍历的 `self.children` 里（[AddChild](../../../raw/current/scripts/entityscript.lua#L921-L934)、[Remove 遍历](../../../raw/current/scripts/entityscript.lua#L1788-L1790)）——引擎父挂随父实体删除时是否连带删光源，Lua 侧无证据，待实测（已列入未覆盖）。
- 参数与同步不在本页：光强、衰减、闪烁半径／颜色算法、双端本地计算与无 netvar 的结论都归 [[reference/prefabs/wormlight#注册与构造]]。宿主不写 Light 参数——亮度与闪烁完全由光源工厂自带的常量与周期任务决定，因此单独生成一只也会按同一算法闪烁，但不会有任何父挂或开关联动。

## 典型接入

### 推迟漂浮灯笼的自燃（保留照明、漂移与可燃）

- 前提与选择：服务端 `modmain.lua`。自燃不是 TUNING 键也不是配置项，而是工厂里写死的 `timer` 计时；直接删 timer 组件会破坏 `TurnOff` 里的 `PauseTimer` 调用，因此沿用计时器、用 `SetTimeLeft` 把到期时间推到远期。`TheWorld` 必须 `GLOBAL.` 前缀（[CreateEnvironment](../../../raw/current/scripts/mods.lua#L258-L292)）。
- 生效与撤销：读档顺序决定“只在 postinit 改一次”不够——`SpawnSaveRecord` 先跑工厂与 postinit、再 `SetPersistData` 恢复数据（[spawn](../../../raw/current/scripts/mainfunctions.lua#L388-L411)、[恢复时机](../../../raw/current/scripts/mainfunctions.lua#L464-L503)），组件 `OnLoad` 又先于本体 `OnLoad`（[SetPersistData](../../../raw/current/scripts/entityscript.lua#L1987-L2020)），`timer:OnLoad` 会停掉同名计时并按存档剩余量重建（[timer OnLoad](../../../raw/current/scripts/components/timer.lua#L135-L139)）。本例因此分两步：新造灯在 postinit 里直接改写；读档灯包一层本体 `OnLoad`，等组件恢复完再改一次（`SetTimeLeft` 对暂停中的计时只改剩余量、保留暂停态）。改过并再次存档后倒计时按新值保存，装上模组后的首次读档即接管旧灯，停用模组后按存档剩余量继续；缺燃料读档的灯可能已被 `nofuel` 删掉计时（[读档缺燃料](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L196-L198)），`TimerExists` 检查会跳过，这类灯本就不再自燃。

```lua
-- modmain.lua：把自燃倒计时推到约一年后（等同取消自燃，兼容旧存档）
local FAR_FUTURE = 365 * 24 * 60 * 60

local function delay_self_combustion(inst)
    local timer = inst.components.timer
    if timer ~= nil and timer:TimerExists("self_combustion") then
        timer:SetTimeLeft("self_combustion", FAR_FUTURE)
    end
end

AddPrefabPostInit("miniboatlantern", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    -- 新造灯：工厂已起计时，直接改写
    delay_self_combustion(inst)
    -- 读档灯：持久数据在 postinit 之后才恢复，包一层本体 OnLoad 再改一次
    local old_onload = inst.OnLoad
    inst.OnLoad = function(inst_, data, newents)
        if old_onload ~= nil then
            old_onload(inst_, data, newents)
        end
        delay_self_combustion(inst_)
    end
end)
```

- 调整与验证：单位是秒，原版区间 1,296–2,870 秒（[计时设置](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L53-L60)、[SetTimeLeft](../../../raw/current/scripts/components/timer.lua#L104-L114)）。取消自燃后走燃料耗尽路径：2,880 秒后 `nofuel` 熄灭、出气球、停计时，空灯留在原地可当燃料（15），仍可被火源点燃；`TurnOn` 对已不存在的计时不重建（`ResumeTimer` 有 `IsPaused` 门禁）。若其他模组也替换 `inst.OnLoad` 且不调用旧函数，本例对读档灯失效、只剩新造灯生效；把 `FAR_FUTURE` 调小即可改为“只延后一段时间”。

## 常见陷阱与限制

- **误区：燃料耗尽才会灭**：构造时自燃倒计时上限 2,870 秒 < 燃料 2,880 秒，两者又同步启停，所以放在地面／海面的灯笼通常先自燃——1.7 秒后按“烧毁”处理并消失。`nofuel` 熄灭路径主要在燃料被外部提前耗掉、或读档恢复空灯（`OnSave` 写 `nofuel`）时走到。[计时](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L53-L60)、[耗尽](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L117-L124)、[存读](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L189-L201)
- **误区：能像提灯一样补燃料或开关**：无 machine 组件（不能右键开关）；`fueled.accepting` 默认 false 且未开启 → 加燃料动作恒被拒；且检索 raw/current/scripts/prefabs 内全部 `fueltype = FUELTYPE` 赋值，没有 MAGIC 类型的燃料物。[拒收](../../../raw/current/scripts/components/fueled.lua#L169-L175)、[接线](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L275-L279)
- **边界：灭火等于销毁**：`onextinguish` 回调先走 `OnBurnt`（出烟，有燃料则出气球）再 `inst:Remove()`，不是熄灯待点亮；只有背包存放才暂停燃烧。这条路径不调用 `TurnOff`，光源没有显式清理（见[附属光源](#miniboatlanternlight附属光源同页简述)）。[OnExtinguish](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L175-L178)、[事件源](../../../raw/current/scripts/components/burnable.lua#L489-L493)
- **边界：烧毁成灰但不掉回本体**：`MakeSmallBurnable` 用的是 `DefaultBurntFn`——陆地生成 `ash` 并 `Remove`，海面不出灰仍删除；本文件监听的 `onburnt` 只负责烟团与气球，先于 `DefaultBurntFn` 执行。[成灰](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[烧毁](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L168-L173)
- **边界：漂移只在开阔海面**：brain 的 `ShouldMove` 要求 `IsOceanAtPoint` 且燃料非空；船面有 `walkableplatform` 时不满足该判断，靠岸或上船即停，`home` 随每次落地改写，半径上限 6。[brain](../../../raw/current/scripts/brains/miniboatlanternbrain.lua#L10-L12)、[海面判定](../../../raw/current/scripts/components/map.lua#L105-L109)
- **边界：落地加速分支对水面落点无效**：`OnInventoryLanded` 在 `IsPassableAtPoint`（默认不允许水面，水面只有船面算可通行）为真时才把速度清零并逐帧加速；水面落点走 else 分支只取消加速任务、不复位速度：一般是构造值 0.4，若在加速途中被捡起再丢到水面，则保留当时的 0–0.4 值（`TurnOff` 也不复位）。[落地](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L145-L166)、[可通行判定](../../../raw/current/scripts/components/map.lua#L40-L73)
- **边界：气球 FX 有世界生成抑制**：`SpawnBalloonFX` 在 `POPULATING` 期间跳过生成，只做符号层隐藏，因此读档时“缺燃料”的灯笼不一定出现气球；详表见 [[reference/prefabs/boat_mast_sink_fx]]。[生成点](../../../raw/current/scripts/prefabs/miniboatlantern.lua#L104-L115)

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873（`raw/current/BUILD.txt`）。逐行核对 `prefabs/miniboatlantern.lua` 全文（两注册、工厂分界、TurnOn／TurnOff、nofuel、气球 FX、落地与加速、烧毁与灭火、存读）、`brains/miniboatlanternbrain.lua` 与 `stategraphs/SGminiboatlantern.lua` 全文；另核 `fueled`（rate／period／accepting／FirstPeriod／耗尽回调）、`fuel`、`burnable` 结束与灭火链、`inventoryitem` 落地事件与默认 `sinks`、`timer` 存读、`map` 可通行与海面判定、`standardcomponents` 三个 helper、配方与供奉科技、`blueprint` 注册门禁、`scrapbookdata` 条目、简中名称键；读档顺序按 `mainfunctions`（工厂→postinit→`SpawnSaveRecord` 的 `SetPersistData`）与 `entityscript.SetPersistData`（组件 `OnLoad` 先于本体 `OnLoad`）、`EntityScript:Remove` 只遍历 `AddChild` 维护的 `children` 复核。
- 未覆盖：光源实体的视觉参数与双端同步（归 [[reference/prefabs/wormlight]]）、气球 FX 的动画与音效（归 [[reference/prefabs/boat_mast_sink_fx]]）、烧毁／灭火后引擎父挂的光源是否随本体消失（Lua 侧无证据）、动画 zip 内部符号是否存在、自燃与漂移的实际观感。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/fx-light-index|FX · 灯光、火焰与音效代理]]、[[index/reference/prefabs/index|Prefab 索引]]；同族对照 [[reference/prefabs/redlantern|红灯笼]]（同为 MAGIC 燃料不可补）与 [[reference/prefabs/lantern|提灯]]（可开关可充能）。
