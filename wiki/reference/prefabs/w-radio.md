---
title: "B.U.D.D.Y. 收音机（w_radio）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "只有皮肤形态的原版收音机：本体没有默认 build，缺皮肤 build 的实例在初次皮肤检查时被移除；配方 TECH.LOST 且 unlocks_from_skin，制作时必须选中 w_radio_basic；开机以 loop 通道播放并照护周围作物，无燃料无耐久，锤 3 下拆除并按配方材料返还 50%（废料 3＋电子元件 1）。"
aliases: ["w_radio", "w_radio_basic", "B.U.D.D.Y.", "废料收音机", "收音机", "播音机"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/w_radio.lua", "components/builder.lua", "recipe.lua", "recipes.lua", "components/furnituredecor.lua", "components/machine.lua", "components/furnituredecortaker.lua", "prefabs/furniture_tables.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "widgets/redux/craftingmenu_skinselector.lua", "tuning.lua", "componentactions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# B.U.D.D.Y. 收音机（w_radio）

## 快速判断

- 职责与适用：`w_radio`（简中显示名 B.U.D.D.Y.）是"废料风"的可摆放音频摆件：丢在地上或摆上餐桌都行，右击开关即以 loop 通道播放并给周围作物上照护。**它没有"无皮肤形态"**—— 本体不设默认 build，缺皮肤 build 的实例会在首次皮肤检查（读档／唤醒／休眠）时被移除；制作侧另由配方门禁要求皮肤。
- 优先使用：音频播放链（声音通道、照护任务、开关语义）主章节在 [[reference/prefabs/phonograph-and-records]]，本页只写自身差异；它消耗的废料及其它用途见 [[reference/prefabs/wagpunk-bits]]。
- 重要副作用：开机后以 loop 通道播放（是否循环取决于音频事件本体，未核）；每秒给 8 格内 `tendable_farmplant` 上一次 `TendTo`；收进背包会自动关机；摆上餐桌后不能锤。
- 修改边界：外观部件（`plate`／`face`／`left_side`／`right_side`／`antenna`）由皮肤自定义数据决定，5×8 组合压进一个 `net_ushortint`；不接 `fueled`／`health`／`perishable`／`follower`。皮肤机制归 [[reference/prefabs/decor-tableware]] 的主章节。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `w_radio` | `Prefab("w_radio", fn, assets, prefabs)`（[L319](../../../raw/current/scripts/prefabs/w_radio.lua#L319-L319)）；「组件表很薄」：`inspectable`／`inventoryitem`／`furnituredecor`／`machine`／`workable`／`lootdropper`／`MakeHauntable`（[L282-L304](../../../raw/current/scripts/prefabs/w_radio.lua#L282-L304)） | **不设默认 build**：只 `SetBank("w_radio")` 后直接播 `idle`（[L256-L258](../../../raw/current/scripts/prefabs/w_radio.lua#L256-L258)）；pristine 前加 `furnituredecor`／`groundonlymachine` 标签（[L261-L264](../../../raw/current/scripts/prefabs/w_radio.lua#L261-L264)）；带部件同步字段 `net_ushortint` 与分层图标函数（[L268-L272](../../../raw/current/scripts/prefabs/w_radio.lua#L268-L272)） |
| `w_radio_basic` | 不是独立 prefab 文件：是 `w_radio` 的唯一皮肤，`base_prefab = "w_radio"`、`type = "item"`、`rarity = "Loyal"`（[skinprefabs.lua L13874-L13882](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13874-L13882)） | `init_fn = w_radio_init_fn`：先 `basic_init_fn(inst, build_name, "w_radio")`，再转 `OnWRadioSkinChanged`（[L3934-L3945](../../../raw/current/scripts/prefabskin.lua#L3934-L3945)）；`clear_fn` 刻意不调 `basic_clear_fn`，因为「本来就没有默认 build」（同处注释） |
| `w_radio_blueprint` | **不存在** | 配方带 `unlocks_from_skin`，`Recipe` 构造会把 `nounlock` 置真（[recipe.lua L124-L131](../../../raw/current/scripts/recipe.lua#L124-L131)），而蓝图纸生成明确排除 `nounlock` 配方（[blueprint.lua L62-L74](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)） |

名称核验：`STRINGS.NAMES.W_RADIO`＝B.U.D.D.Y.（[po:355594-355597](../../../raw/current/scripts/languages/chinese_s.po#L355594-L355597)）；皮肤名 `SKIN_NAMES.w_radio_basic` 同样是 B.U.D.D.Y.（[po:411734-411737](../../../raw/current/scripts/languages/chinese_s.po#L411734-L411737)）。中文不是音译，检索时直接用注册名或 B.U.D.D.Y.。

配方与科技：废料 5＋电子元件 2，`TECH.LOST`，并带 `unlocks_from_skin = true` 与自定义 `layeredimagefn`（按部件拼配方图标，[recipes.lua L1053-L1077](../../../raw/current/scripts/recipes.lua#L1053-L1077)）。配方没有 `placer`：造出来是物品，落地即"设施"。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`machine` | 开关：`turnonfn = TurnOn`／`turnofffn = TurnOff`、`cooldowntime = 0`、`SetGroundOnlyMachine(true)` | 仅 `w_radio`；手持或漂浮时不出候选（[候选](../../../raw/current/scripts/componentactions.lua#L2768-L2781)） | [[reference/components/machine]]；[接线](../../../raw/current/scripts/prefabs/w_radio.lua#L291-L295) |
| 组件：`workable` | 拆除：HAMMER 3 下；被摆上餐桌时整段关掉 | 仅 `w_radio`；服务端 | [[reference/components/workable]]；[接线](../../../raw/current/scripts/prefabs/w_radio.lua#L297-L300) |
| 组件：`furnituredecor` | 上桌关 `workable` 并加家具投影；取下恢复 | 两端（标签）／服务端（回调） | [[reference/components/furnituredecor]]；[回调](../../../raw/current/scripts/prefabs/w_radio.lua#L64-L72) |
| 组件：`inventoryitem` | 收进背包时 `ToPocket`：掐掉循环音、给持有者播结束音、关机 | 仅 `w_radio` | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/w_radio.lua#L235-L243) |
| 同步：`net_ushortint parts` | 5 个部件各 1..8，按 3 bit 一段编码；`partsdirty` 事件驱动图标重拼 | 两端；客户端只读 | [字段](../../../raw/current/scripts/prefabs/w_radio.lua#L268-L268)、[图标](../../../raw/current/scripts/prefabs/w_radio.lua#L31-L46) |
| 皮肤钩子：`OnWRadioSkinChanged`／`ReskinToolCustomDataDiffers`／`ReskinToolUpdateCustomData` | 皮肤切换与换装工具都走这三个入口改部件 | 服务端；`skin_custom` 是 JSON | [皮肤回调](../../../raw/current/scripts/prefabs/w_radio.lua#L137-L162)、[换装工具](../../../raw/current/scripts/prefabs/w_radio.lua#L164-L181) |
| 关联 Prefab：`collapse_small` | 锤掉时落金属碎屑 | 仅拆除路径 | [OnHammered](../../../raw/current/scripts/prefabs/w_radio.lua#L74-L80) |
| 关联机制：照护任务 | 开机期间每秒对 8 格内作物 `TendTo` | 与留声机同一张表、同一半径 | [[reference/prefabs/phonograph-and-records]]；[song_update](../../../raw/current/scripts/prefabs/w_radio.lua#L206-L213)、[常量](../../../raw/current/scripts/tuning.lua#L8049-L8050) |

## 关键流程

### 制作门禁：皮肤就是配方

1. **构造期**：`TECH.LOST` 级的 `unlocks_from_skin` 被转成"始终按皮肤解锁"的枚举，同时把 `nounlock` 置真（[L124-L131](../../../raw/current/scripts/recipe.lua#L124-L131)）。
2. **学没学会**：`Builder:KnowsRecipe` 对这种配方先遍历 `PREFAB_SKINS[recipe.product]`（这里只有 `w_radio_basic`），`TheInventory:CheckClientOwnership(userid, skin)` 任一命中才返回 true；否则即使科技够也返回 false（[L851-L867](../../../raw/current/scripts/components/builder.lua#L851-L867)）。
3. **做得出来吗**：`Builder:DoBuild` 有一条硬判定——`recipe.unlocks_from_skin` 且本次制作没带 `skin` 参数，直接 `return false`（[L657-L682](../../../raw/current/scripts/components/builder.lua#L657-L682)）。
4. **UI 侧**：`w_radio` 被登记进 `PREFAB_SKINS_SHOULD_NOT_SELECT`（[prefabskins.lua L3075](../../../raw/current/scripts/prefabskins.lua#L3075)），制作界面的"默认（无皮肤）"选项因此不出现（[L198-L209](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L198-L209)）。
5. **结论**：拥有并选中 `w_radio_basic` 是制作 `w_radio` 的必要条件，缺一不可。这也解释了为什么本页没有蓝图纸：图纸学不会一个"必须带皮肤"的配方。

### 生成与部件

1. **没有默认 build**：实体只设 bank、不设 build，build 由皮肤 `init_fn` 的 `basic_init_fn` 写进来（[L256-L258](../../../raw/current/scripts/prefabs/w_radio.lua#L256-L258)、[皮肤 init](../../../raw/current/scripts/prefabskin.lua#L3934-L3939)）。
2. **初次检查是一次性兜底**：`fn` 构造时**不检查** build；`OnSpawnCheckSkin` 挂在 `OnLoad`、`OnEntityWake`、`OnEntitySleep` 上，进门先 `inst.OnEntityWake = nil`／`inst.OnEntitySleep = nil` 再判断，所以每个实例最多被查一次；`GetSkinBuild()` 为空就 `persists = false` 并在下一静态帧移除（[L183-L191](../../../raw/current/scripts/prefabs/w_radio.lua#L183-L191)、[L193-L204](../../../raw/current/scripts/prefabs/w_radio.lua#L193-L204)、[L309-L312](../../../raw/current/scripts/prefabs/w_radio.lua#L309-L312)）。
3. **皮肤回调与后续移除**：`OnWRadioSkinChanged` 进门也卸掉这两个钩子；皮肤被清空（`skin_build` 为空）时直接 `persists = false` 并在下一静态帧移除（[L137-L162](../../../raw/current/scripts/prefabs/w_radio.lua#L137-L162)）。自定义构造只要带有效 skin（可带 `skin_custom` 部件表）就会正常保留并套用部件。
4. **部件编码**：`_EncodePart(variation, partnum)` 把 1..8 压成 3 bit 放在 `(partnum-1)*3` 位，五个部件拼成一个 16 位整数（[L17-L24](../../../raw/current/scripts/prefabs/w_radio.lua#L17-L24)）；解码后用 `OverrideItemSkinSymbol` 逐件换符号（[L97-L110](../../../raw/current/scripts/prefabs/w_radio.lua#L97-L110)）。
5. **皮肤自定义数据**：`skin_custom` 是 JSON，字段 `PLATE`／`FACE`／`LEFT`／`RIGHT`／`ANTENNA`，经 `_parse_skin_custom_data` 变成同一个 16 位整数（[L129-L135](../../../raw/current/scripts/prefabs/w_radio.lua#L129-L135)）；换装工具改的就是这份数据（[L164-L181](../../../raw/current/scripts/prefabs/w_radio.lua#L164-L181)）。
6. **图标**：`layeredinvimagefn` 用 6 层（`base`＋5 个部件）现拼库存图，配方图标也走同构的 `layeredimagefn`（[L31-L46](../../../raw/current/scripts/prefabs/w_radio.lua#L31-L46)、[recipes.lua L1056-L1076](../../../raw/current/scripts/recipes.lua#L1056-L1076)）。
7. **存读**：非 0 的部件值按十六进制字符串存 `parts`，读档时先查皮肤再回放（[L193-L204](../../../raw/current/scripts/prefabs/w_radio.lua#L193-L204)）。

### 开关与播放（与留声机的差异）

- **开**：`TurnOn` 在命名通道 `"loop"` 播 `dontstarve/music/w_radio`（已在该通道播放则不重播），并起每秒一次的 `song_update`（[L215-L222](../../../raw/current/scripts/prefabs/w_radio.lua#L215-L222)）。
- **关**：`TurnOff` 掐掉 `"loop"`、播 `gramaphone_end`、取消照护任务（[L224-L233](../../../raw/current/scripts/prefabs/w_radio.lua#L224-L233)）。
- **与留声机的三点差异**：没有唱片槽（也就没有"必须塞唱片"）、没有 64 秒上限（以 loop 通道播放到手动关；是否循环取决于音频事件，未核）、没有 `trader`／`inventory` 组件。播放与照护的完整语义（含半径与标签）见 [[reference/prefabs/phonograph-and-records]]，本页不复述。
- **收进背包**：`inventoryitem` 的入包回调 `ToPocket` 会先掐音、给持有者播结束音，再 `machine:TurnOff()`（[L235-L243](../../../raw/current/scripts/prefabs/w_radio.lua#L235-L243)）。

### 摆放与拆除

- **上桌**：`furnituredecor.onputonfurniture` 把 `workable` 关掉并加 `shadow02` 家具投影；`ontakeofffurniture` 反向恢复（[L53-L72](../../../raw/current/scripts/prefabs/w_radio.lua#L53-L72)）。
- **拆除**：3 下锤，落金属 `collapse_small`，`lootdropper:DropLoot()` 按配方材料返还 50%（废料 3＋电子元件 1）后移除（[L74-L80](../../../raw/current/scripts/prefabs/w_radio.lua#L74-L80)）。

## 典型接入

### 让摆件"上桌就不可锤"（限定：家具独占这道门禁）

- 前提与选择：只适用于**初始可锤、且这道门禁完全由家具承担**的摆件。`workable:SetWorkable` 是直接赋值（[L79-L81](../../../raw/current/scripts/components/workable.lua#L79-L81)）；要包原版收音机这类"原回调自己也会写 `workable`"的 prefab，快照必须在**调用原回调之前**取，否则保存到的是原回调刚写下的 `false`，取下时会把原回调恢复的 `true` 又覆回去。
- 生效与撤销：回调在服务端执行；`ontakeofffurniture` 先跑原回调，再用快照覆盖。**没有配对快照**（上桌回调没跑过、读档直接处于桌上、包装晚于上桌安装）时不写 `workable`，只让原回调按它自己的顺序生效，避免把未知状态强行放开或锁死。
- 原版依据：[w_radio 的两个回调](../../../raw/current/scripts/prefabs/w_radio.lua#L64-L72)、[furnituredecor 的进出门回调顺序](../../../raw/current/scripts/components/furnituredecor.lua#L36-L47)与[桌子端的收放链](../../../raw/current/scripts/components/furnituredecortaker.lua#L94-L120)。

```lua
-- 包装既有回调：快照在原回调之前取，取下时再覆盖回去
local furnituredecor = inst.components.furnituredecor
local prev_on = furnituredecor.onputonfurniture
local prev_off = furnituredecor.ontakeofffurniture
local saved_workable = nil
furnituredecor.onputonfurniture = function(decorinst, furniture)
	local workable = decorinst.components.workable
	saved_workable = workable.workable -- 先取：此时原回调还没把它改成 false
	if prev_on ~= nil then prev_on(decorinst, furniture) end
	workable:SetWorkable(false)
end
furnituredecor.ontakeofffurniture = function(decorinst, furniture)
	if prev_off ~= nil then prev_off(decorinst, furniture) end
	if saved_workable ~= nil then -- 无配对快照就保持原回调的结果，不写
		decorinst.components.workable:SetWorkable(saved_workable)
		saved_workable = nil
	end
end
```

- 调整与验证：用原版 `w_radio` 走一遍——上桌后 `workable` 为假，取下后回到上桌前状态，家具投影仍由原回调处理；再用"上桌前就因其它原因被禁锤"的对象验一次，确认快照恢复没有把它放开。要不要同时加投影取决于美术资源（`w_radio` 用 `OverrideItemSkinSymbol("shadow01", skin_build, "shadow02", …)`，[L53-L62](../../../raw/current/scripts/prefabs/w_radio.lua#L53-L62)）。示例按源码模式编写、未实际运行。

## 常见陷阱与限制

- **误区：`w_radio` 能像普通物品一样直接生出来**。它没有默认 build，脚本裸 `SpawnPrefab("w_radio")`（不带皮肤）**不会在构造当帧被拦**，而是在首次 `OnLoad`／`OnEntityWake`／`OnEntitySleep` 的皮肤检查里被标 `persists = false` 并移除（[L183-L204](../../../raw/current/scripts/prefabs/w_radio.lua#L183-L204)）；要保留请用带 skin 的生成入口。
- **误区：学会配方就能造**。配方是"皮肤解锁"型：没有 `w_radio_basic` 所有权时 `KnowsRecipe` 恒假，有所有权也必须制作时选中皮肤（[L851-L867](../../../raw/current/scripts/components/builder.lua#L851-L867)、[L657-L682](../../../raw/current/scripts/components/builder.lua#L657-L682)）。
- **边界：没有燃料、没有耐久**。`w_radio.lua` 全文没有 `fueled`／`health`／`perishable` 接线，开关不消耗任何资源，也没有"用完就坏"；唯一的寿命操作是锤 3 下（[组件表](../../../raw/current/scripts/prefabs/w_radio.lua#L282-L304)）。
- **边界：锤 3 下拆除，并按配方材料返还 50%**。`lootdropper` 确实没有 `SetLoot`，但它的 `droprecipeloot` 默认为真：`DropLoot()` 会把 `AllRecipes["w_radio"]` 的材料按 `ceil(数量 × 0.5)` 并入掉落（[L242-L250](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[取整](../../../raw/current/scripts/components/lootdropper.lua#L143-L148)、[HAMMER_LOOT_PERCENT](../../../raw/current/scripts/tuning.lua#L155-L155)），本配方即废料 3＋电子元件 1（[L1053](../../../raw/current/scripts/recipes.lua#L1053)）。「没设战利品表」只说明没有 `SetLoot` 的额外清单，**不代表不返料**。
- **边界：桌上锤不了**。上桌即 `SetWorkable(false)`，要拆先取下（[L64-L72](../../../raw/current/scripts/prefabs/w_radio.lua#L64-L72)）。
- **边界：不跟随玩家**。没有 `follower` 组件；实体上的 `Follower` 只是给承物家具做 `FollowSymbol` 用的（[L245-L252](../../../raw/current/scripts/prefabs/w_radio.lua#L245-L252)、[家具侧追随](../../../raw/current/scripts/prefabs/furniture_tables.lua#L12-L19)）。
- **待核验：部件外观的客户端表现**。部件值有网络字段、符号走 `OverrideItemSkinSymbol`，但"换装工具改完立刻在客户端可见"需要联机验证，本页未核。

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873。`w_radio.lua` 全文（生成兜底、部件编解码、三个皮肤钩子、开关、入包、上桌、锤击、存读）、`builder` 的解锁与制作门禁、`recipe` 的 `unlocks_from_skin` 构造、配方与分层图标、皮肤注册与 `w_radio_init_fn`、`PREFAB_SKINS_SHOULD_NOT_SELECT` 与制作界面的默认选项分支、po 两个名称键。
- 未覆盖：部件皮肤的实际外观；`reskin_tool` 联机表现；音频事件本体（`dontstarve/music/w_radio` 是否自带循环标志）未核，正文只写「以 loop 通道播放」；是否还有本文件之外的生成点（本页只核注册与配方两条入口）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/prefabs/phonograph-and-records]]、[[reference/prefabs/wagpunk-bits]]、[[reference/prefabs/decor-tableware]]、[[reference/components/machine]]、[[reference/components/workable]]、[[reference/components/furnituredecor]]。
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
