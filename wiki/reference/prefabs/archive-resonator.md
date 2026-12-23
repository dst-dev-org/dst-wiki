---
title: "星象探测仪（archive_resonator）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "远古大门任务链的部署式探测装置：落地 5 秒后先按 9999 半径找未标记的星象标记，再靠本世界 calling_moon_relics 事件登记的首个合条件沉水件／岩石，前两段空时王冠或 cosmic 的登记只用于抑制蟹王兜底；命中目标且近距（<4）并带星象标记标签才钻探，其余命中一律打 beam 落点灯（带 1 天 timer）。10 次耐久用尽自毁，可锤拆或拆解。"
aliases: ["archive_resonator", "星象探测仪", "星象探测器", "archive_resonator_item", "archive_resonator_item_placer", "Astral Detector", "星象探测仪物品"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_resonator.lua", "prefabs/moon_altar_pieces.lua", "components/finiteuses.lua", "tuning.lua", "recipes.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 星象探测仪（archive_resonator）

## 快速判断

- 职责与适用：远古档案区的**可部署探测装置**。物品形态 `archive_resonator_item` 用 `deployable` 落地生成实体 `archive_resonator`，后者带 `finiteuses`（10 次）、`workable`（锤 3 下）、`portablestructure`（可拆解回物品）。本体在部署 5 秒后调用 `scanfordevice` 全球检索天体目标（[工厂](../../../raw/current/scripts/prefabs/archive_resonator.lua#L360-L453)、[检索](../../../raw/current/scripts/prefabs/archive_resonator.lua#L123-L240)）。
- 优先使用：查“天体部件怎么找回/水下部件怎么定位”→ `scanfordevice` 的 `calling_moon_relics` 检索；查“探测仪耐久/自毁”→ `finiteuses`＋`onfinisheduses`；查“beam 落点灯为何不消失”→ `archive_resonator_base` 的独立 timer（见 [[reference/prefabs/archive_ambient_sfx]]，**该注册不属本页**）。
- 重要副作用：钻探顺序是先 `SpawnPrefab(inst.product)` 掉出天体部件、再 `Use(1)` 扣耐久；若这一扣把 10 次用尽，`onfinisheduses` 的立即 `Remove()` 会先于后续 `ChangeToItem`／`FlingItem` 生效，交不出有效装备；只有扣后仍有余量，才把探测仪变回物品并抛出（[L179-L192](../../../raw/current/scripts/prefabs/archive_resonator.lua#L179-L192)、[耗尽](../../../raw/current/scripts/prefabs/archive_resonator.lua#L292-L297)、[FiniteUses](../../../raw/current/scripts/components/finiteuses.lua#L64-L87)）。beam 动画结束 `OnDismantle`＋`Use(1)`，最后一次扣尽时本体被立即删、等不到 `pack` 完成；无目标扫描也 `Use(1)`（[L223-L239](../../../raw/current/scripts/prefabs/archive_resonator.lua#L223-L239)）。读档只补产物并扣 1，余量大于零时保持本体、不变回物品（[L352-L358](../../../raw/current/scripts/prefabs/archive_resonator.lua#L352-L358)）。
- 修改边界：本页覆盖 `archive_resonator` 与同文件 `archive_resonator_item`／`archive_resonator_item_placer` 三注册；`archive_resonator_base` 由 [[reference/prefabs/archive_ambient_sfx]] 收为覆盖注册，本页只描述其被生成本分。天体部件本体见 [[reference/prefabs/moon-altar-pieces]]，完整任务链不在本页。客户端早退，玩法组件在主模拟（[L409-L413](../../../raw/current/scripts/prefabs/archive_resonator.lua#L409-L413)）。
- 名称：简中 `STRINGS.NAMES.ARCHIVE_RESONATOR`／`ARCHIVE_RESONATOR_ITEM` 均为“星象探测仪”（[po](../../../raw/current/scripts/languages/chinese_s.po#L341480-L341482)、[物品键](../../../raw/current/scripts/languages/chinese_s.po#L341485-L341487)）。候选名“archive_resonator”是注册名，简中名以 `.po` 实显为准；`archive_resonator_base` 无 NAMES 键。

## 注册与构造

`archive_resonator.lua` 一次返回 4 项（3 Prefab + 1 MakePlacer），首个实参 `archive_resonator` 为本页主注册：[注册区](../../../raw/current/scripts/prefabs/archive_resonator.lua#L557-L560)。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `archive_resonator`（主） | `mainfn`：Transform／AnimState／Network／SoundEmitter／DynamicShadow／Light → Light 渐变参数（`light_params` 的 on/off/beam/idle，支持 `EnableClientModulation`）→ `widthscale=1`、`SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2)`、`MakeObstaclePhysics(0.5)`、八面朝向 → bank/build `archive_resonator`、`idle_loop` → `SetPristine` → 客户端早退 → 主模拟 `inspectable`／`finiteuses`（`USES=10`）／`workable`／`portablestructure`／`lootdropper`，挂 `OnSave`/`OnLoadPostPass`、`OnDismantle`、`RegisterDevice`，监听 `onremove` 清目标 `marker_found`。 | 部署后的探测实体：光渐变靠 `OnUpdateLight` 逐帧插值，动画状态决定可否拆解/是否 IDLE（[主工厂](../../../raw/current/scripts/prefabs/archive_resonator.lua#L360-L453)、[光渐变](../../../raw/current/scripts/prefabs/archive_resonator.lua#L89-L109)）。 |
| `archive_resonator_item` | `itemfn`：`MakeInventoryPhysics` → 标签 `usedeploystring` → bank/build `archive_resonator`、`pack_loop` → `SetPristine` → 客户端早退 → 主模拟 `inspectable`／`inventoryitem`（`SetSinks(true)`）／`MakeHauntableLaunch`／`deployable`（`ondeploy`）／`finiteuses`（`OnFinished=Remove`）。 | 可持有、可沉水的物品形态；由钻探扣后有余量、beam 结束有余量或手动拆解（`OnDismantle`）回退生成，**读档不回退**（只补产物扣 1、余量>0 保持本体）；落地即 `ondeploy` 转本体并转移耐久百分比（[物品工厂](../../../raw/current/scripts/prefabs/archive_resonator.lua#L517-L555)、[读档](../../../raw/current/scripts/prefabs/archive_resonator.lua#L352-L358)）。 |
| `archive_resonator_item_placer` | `MakePlacer("archive_resonator_item_placer", "archive_resonator", "archive_resonator", "idle_place")`。 | 部署预览，非 Prefab 实体，不挂玩法（[注册](../../../raw/current/scripts/prefabs/archive_resonator.lua#L559)）。 |
| `archive_resonator_base` | `basefn`（**由 [[reference/prefabs/archive_ambient_sfx]] 覆盖**）：带 `FX`＋`NOCLICK` 的地面落点灯，起 `TUNING.TOTAL_DAY_TIME` 的 timer `expire`。 | 本页只在 `scanfordevice` 的 beam 分支生成它（[生成](../../../raw/current/scripts/prefabs/archive_resonator.lua#L200-L208)）；其 480 秒自删与持久存档归姊妹页，勿视为本页注册。 |

## 关联机制导航

### 检索链：scanfordevice 的目标优先级

部署后 5 秒由 `task2` 调 `scanfordevice`，目标按固定先后判定（[L269-L271](../../../raw/current/scripts/prefabs/archive_resonator.lua#L269-L271)、[L123-L240](../../../raw/current/scripts/prefabs/archive_resonator.lua#L123-L240)）：

1. **实体半径搜索**：`FindEntity(inst, 9999, nil, {"moon_altar_astral_marker"}, {"marker_found"})` 找未标记的星象标记；`FindEntity` 取 `TheSim:FindEntities` 中首个可见、非自身的匹配实体（[FindEntity](../../../raw/current/scripts/simutil.lua#L31-L41)）。
2. 上一步为空才推 `TheWorld:PushEvent("calling_moon_relics", {caller=inst})` 做**本世界事件登记**：清 `registered_devices` 后，天体部件与岩石在事件里各自回 `data.caller:RegisterDevice(inst)`（[部件监听](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L89-L91)、[岩石监听](../../../raw/current/scripts/prefabs/moon_altar_pieces.lua#L190-L192)）。随后按登记顺序**同一次遍历**取首个合条件者：带 `INLIMBO` 且有 `submersible:GetUnderwaterObject()` 的沉水件，或带 `boulder` 的岩石；两类之间以登记先后为准，无全表优先级。
3. 前两段都空时再推一次事件，扫 `registered_devices` 查 `moon_altar_crown`／`moon_altar_cosmic`：**它们只用来决定是否跳过螃蟹之王兜底，本身不会成为目标**——有任一登记就不做第 4 步。
4. 仅当第 3 步确认王冠/cosmic 都没登记，才 `FindEntity(inst, 9999, nil, {"crabking"})` 兜底；即蟹王兜底不是必走分支。

命中目标后按“**距离＋标签**”分支：只有距目标 `< 4`（`GetDistanceSqToInst < 4*4`）且目标带 `moon_altar_astral_marker` 标签才钻探（`drill`）：按 `ent.product` 切 `swap_body`（`moon_altar_icon`→`swap_altar_iconpiece`，其余→`swap_altar_wardpiece`），把 `ent.product` 赋给 `inst.product`、给目标打 `marker_found`（[L164-L179](../../../raw/current/scripts/prefabs/archive_resonator.lua#L164-L179)）。**其余一切命中**（包含近距但非标记的岩石、沉水件、蟹王，以及远距的星象标记）都走 `beam` 态——不是只有远距才 beam：30/30 秒后朝目标方向距 3 单位处生成 `archive_resonator_base`，播 `beam_marker`→`idle_marker`，本体播 `beam`＋beam 光，`beam` 动画结束 `OnDismantle`＋`Use(1)`（[beam 态](../../../raw/current/scripts/prefabs/archive_resonator.lua#L195-L221)、[L234-L239](../../../raw/current/scripts/prefabs/archive_resonator.lua#L234-L239)）。完全无目标 → 4 秒后 `idle_pre`→`idle_loop`、`Use(1)`（[L223-L231](../../../raw/current/scripts/prefabs/archive_resonator.lua#L223-L231)）。

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：finiteuses` | 本体 `USES=10`，`SetOnFinished(onfinisheduses)`；物品形态同值、`SetOnFinished(Remove)`。扫描失败/钻探/beam 结束各 `Use(1)`；部署与形态切换用 `SetPercent` 转移耐久。 | 主模拟；用尽 → `collapse_small`（stone）并移除。 | [耐久定义](../../../raw/current/scripts/prefabs/archive_resonator.lua#L420-L424)、[用尽](../../../raw/current/scripts/prefabs/archive_resonator.lua#L292-L297)、[TUNING](../../../raw/current/scripts/tuning.lua#L5769-L5772)、[[reference/components/finiteuses]] |
| `组件：workable／portablestructure` | 本体 `ACTIONS.HAMMER`、WorkLeft 3，`onhammered` 掉落后取消 5 个 task 并移除；`portablestructure.candismantle` 与本体 `candismantle` 都只在 `idle_loop` 动画为真，`OnDismantle` 播 `pack` 后 `ChangeToItem`。 | 仅 `idle_loop` 可拆；beam/drill/place 期间不可拆。 | [锤拆](../../../raw/current/scripts/prefabs/archive_resonator.lua#L299-L333)、[可拆条件](../../../raw/current/scripts/prefabs/archive_resonator.lua#L403-L407)、[拆解](../../../raw/current/scripts/prefabs/archive_resonator.lua#L277-L290) |
| `事件／API：calling_moon_relics` | 本体推事件、天体部件/岩石回 `RegisterDevice` 入 `registered_devices`；这是“全球检索”的真实接线，非部件定时上报。 | 主模拟，部署 5 秒后与无标记时触发。 | [检索](../../../raw/current/scripts/prefabs/archive_resonator.lua#L123-L150)、[[reference/prefabs/moon-altar-pieces]] |
| `关联 Prefab：archive_resonator_item` | `ondeploy` 由物品触发生成本体并转移耐久、移除物品；`ChangeToItem` 是逆向（生成物品并转移耐久）。 | 回物品形态的三条路径都有“耐久仍有余量”前提：钻探命中先产生产物再扣 1、扣尽直接 `Remove` 不产出物品；beam 结束扣尽先删本体；手动拆解（`OnDismantle`）才稳定回物品。**读档 `OnLoadPostPass` 不回物品**——只补产物并扣 1，余量>0 时保持本体。锤毁走 `onhammered` 的 `DropLoot`＋取消 task＋`Remove`，与打包另列。 | [部署](../../../raw/current/scripts/prefabs/archive_resonator.lua#L242-L275)、[回退](../../../raw/current/scripts/prefabs/archive_resonator.lua#L111-L117)、[钻探扣耐久](../../../raw/current/scripts/prefabs/archive_resonator.lua#L179-L192)、[读档](../../../raw/current/scripts/prefabs/archive_resonator.lua#L352-L358)、[锤毁](../../../raw/current/scripts/prefabs/archive_resonator.lua#L299-L333) |
| `API／数据：配方 archive_resonator_item` | `TECH.LOST`，材料 `moonrocknugget`＋`thulecite`；蓝图由“蒸馏的知识”发放。 | 需先学蓝图才能制作；不学则制作栏无此项。 | [配方](../../../raw/current/scripts/recipes.lua#L411)、[[reference/prefabs/archive-lockbox]]、[[reference/prefabs/blueprints]] |
| `作祟：MakeHauntableLaunch` | 仅物品形态调用 `MakeHauntableLaunch(inst)`。 | **只弹飞**，回调返回 true，不点燃也不砸碎。 | [调用](../../../raw/current/scripts/prefabs/archive_resonator.lua#L543)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[组合工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131) |

## 典型接入

### 给探测仪增加一个可被 beam 命中的候选

- 前提与选择：仅登记（`data.caller:RegisterDevice(inst)`）只能让目标进入 `registered_devices`；要**被 `scanfordevice` 选中**，普通占位 prefab 还必须满足两条之一——带 `boulder` 标签，或带 `INLIMBO` 且 `submersible:GetUnderwaterObject()` 非空。两者都不满足时即使登记了也会被遍历跳过。下面的示例给自定义物体补 `boulder` 标签并接登记，从而可被选中进入 beam（不是钻探）。
- 钻探是另一套门禁：只有目标带 `moon_altar_astral_marker` 且距探测仪 `<4` 才钻；此时产物取目标的 `ent.product` 赋给 `inst.product`，再由 `SpawnPrefab(inst.product)` 生成——所以若要示范钻探，须保证目标带该标签、`ent.product` 被填成可生成的产物 prefab 名，且产物 prefab 实际存在；仅登记一个普通 prefab 不会钻探。
- 生效与撤销：`registered_devices` 每次检索前清空重建，登记在当轮有效；被选中后走 beam 时，以探测仪的当前坐标为基点，沿目标方向偏移 3 单位生成 `archive_resonator_base`（[落点](../../../raw/current/scripts/prefabs/archive_resonator.lua#L195-L205)）。
- 原版依据：`RegisterDevice` 与检索消费（[L339-L341](../../../raw/current/scripts/prefabs/archive_resonator.lua#L339-L341)、[L128-L144](../../../raw/current/scripts/prefabs/archive_resonator.lua#L128-L144)、[钻探门禁](../../../raw/current/scripts/prefabs/archive_resonator.lua#L164-L179)）、[FindEntity](../../../raw/current/scripts/simutil.lua#L31-L41)；部件实现见 [[reference/prefabs/moon-altar-pieces]]。

```lua
-- modmain.lua 服务端：让自定义物体可被探测仪的 beam 分支命中
AddPrefabPostInit("my_boulder_relic", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end

    -- scanfordevice 的候选门：带 boulder（或沉水且 submersible 有水下对象）
    -- 仅 RegisterDevice 不带这两者之一，登记了也会被遍历跳过
    inst:AddTag("boulder")

    inst:ListenForEvent("calling_moon_relics", function(theworld, data)
        data.caller:RegisterDevice(inst)
    end, GLOBAL.TheWorld)
end)
```

- 调整与验证：这个示例让目标可被选中并进入 beam；它**不会**钻探——钻探另需 `moon_altar_astral_marker` 标签且距探测仪 `<4`，产物取目标 `ent.product`（须为可生成的 prefab）。不要把“登记成功”当成“能钻探出部件”。

## 常见陷阱与限制

- **“沉水就一定能被找回”是误区。** 检索依赖 `calling_moon_relics` 事件与 `registered_devices`，且对沉水对象额外要求 `HasTag("INLIMBO")` 且有 `submersible:GetUnderwaterObject()`；未登记或条件不符不进入候选（[L131-L144](../../../raw/current/scripts/prefabs/archive_resonator.lua#L131-L144)）。
- **无目标也要扣耐久，扣尽立即删。** 完全找不到目标时 4 秒后 `Use(1)`，beam 动画结束又 `Use(1)`；`Use` 把 10 次扣到 0 时 `onfinisheduses` 立即 `Remove()`，beam 最后一次扣尽会先删本体、等不到 `pack` 完成（[L223-L231](../../../raw/current/scripts/prefabs/archive_resonator.lua#L223-L231)、[L234-L239](../../../raw/current/scripts/prefabs/archive_resonator.lua#L234-L239)、[耗尽](../../../raw/current/scripts/prefabs/archive_resonator.lua#L292-L297)）。锤毁是另一条：走 `onhammered` 的 `DropLoot`＋取消 task＋`Remove`，不是打包。
- **beam 落点灯不受探测仪清理影响。** `archive_resonator_base` 有独立 `TUNING.TOTAL_DAY_TIME`（480 秒）timer，拆/耗尽探测仪都不连带删除它（生成点[L200-L208](../../../raw/current/scripts/prefabs/archive_resonator.lua#L200-L208)；归属见 [[reference/prefabs/archive_ambient_sfx]]）。
- **不是任何阶段都能拆。** `candismantle` 与 `portablestructure.candismantle` 都要求当前动画是 `idle_loop`；place/locating/beam/drill/pack 期间不可拆（[L403-L407](../../../raw/current/scripts/prefabs/archive_resonator.lua#L403-L407)、[L434-L438](../../../raw/current/scripts/prefabs/archive_resonator.lua#L434-L438)）。
- **读档只补产物并扣 1，不回物品。** `OnLoadPostPass` 若存了 `product`，直接 `SpawnPrefab(data.product)`＋`Use(1)`；扣后耐久仍大于零时保持本体、不会变回可部署物品，只有扣尽才触发 `Remove`（[L352-L358](../../../raw/current/scripts/prefabs/archive_resonator.lua#L352-L358)、[FiniteUses](../../../raw/current/scripts/components/finiteuses.lua#L64-L87)）。
- **作祟只有弹飞。** `MakeHauntableLaunch` 和 `MakeHauntableLaunchAndIgnite`、`MakeHauntableLaunchAndSmash` 共用抛飞回调，名字里的点燃或砸碎都不执行（[helper](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[组合工厂](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本体物品使用普通抛飞回调。点燃和砸碎组合也使用同一回调，不点燃或砸碎。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，build 26474873；核验 4 项注册（3 Prefab + placer，placer 已入 aliases）、`scanfordevice` 的 9999 实体搜索＋本世界事件登记与四段优先级、王冠/cosmic 只抑制蟹王兜底、`<4` 且带标记才钻探否则一律 beam、耐久扣尽立即 `Remove` 的钻探/beam/读档三分支、锤毁 DropLoot 与手动打包分列、`ondeploy`/`ChangeToItem` 耐久转移、落点灯归属、作祟 helper 注释段、简中名称 `.po` 实显。未覆盖：天体部件完整任务链、`archive_resonator_base` 工厂内部（归姊妹页）、游戏运行。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
