---
title: "基础肥料五件（堆肥 compost、鸟粪 guano、粪肥 poop、嗡嗡肥料 mosquitofertilizer、便便桶 fertilizer）"
created: "2026-11-10"
updated: "2026-11-16"
type: prefab
summary: "四个可堆叠、按件消耗的同壳肥料加一个独立工厂、按 10 次耐久消耗的便便桶：五件共用农田土壤部署与扑灭阴燃，四件另有 45 秒燃料链与只弹飞的作祟（差异在养分与旧农田参数、鸟粪的存档缩放与便便云落点、嗡嗡肥料的制作／使用双技能门槛），便便桶不可堆叠、不可燃、不作燃料，靠 finiteuses 记 10 次。"
aliases: ["compost", "guano", "poop", "mosquitofertilizer", "mosquitofertalizer", "fertilizer", "堆肥", "鸟粪", "粪肥", "嗡嗡肥料", "便便桶", "便便", "施肥"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/compost.lua", "prefabs/guano.lua", "prefabs/poop.lua", "prefabs/mosquitofertalizer.lua", "prefabs/fertilizer.lua", "prefabs/blueprint.lua", "components/fertilizer.lua", "components/fertilizerresearchable.lua", "components/smotherer.lua", "components/deployable.lua", "components/fuel.lua", "components/fueled.lua", "components/hauntable.lua", "components/savedscale.lua", "components/farming_manager.lua", "components/pickable.lua", "components/grower.lua", "components/crop.lua", "components/stackable.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "prefabs/poopcloud.lua", "prefabs/fertilizer_nutrient_defs.lua", "prefabs/compostingbin.lua", "prefabs/flies.lua", "prefabs/gridplacer.lua", "prefabs/bat.lua", "prefabs/bat_boss.lua", "prefabs/molebat.lua", "prefabs/beefalo.lua", "prefabs/babybeefalo.lua", "prefabs/koalefant.lua", "prefabs/pigman.lua", "prefabs/monkey.lua", "prefabs/grassgator.lua", "prefabs/leafpile.lua", "prefabs/winter_tree.lua", "prefabs/ipecacsyrup.lua", "prefabs/birdcage.lua", "prefabs/ash.lua", "prefabs/wormwood.lua", "plantregistrydata.lua", "recipes.lua", "tuning.lua", "skins_defs_data.lua", "prefabs/player_common.lua", "map/boons.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 基础肥料五件（堆肥 compost、鸟粪 guano、粪肥 poop、嗡嗡肥料 mosquitofertilizer、便便桶 fertilizer）

## 快速判断

- 职责与适用：五个物品。四件是可堆叠肥料，工厂体几乎同一份——两端先建成可漂浮物品并加 `deployable`／`tile_deploy`／`fertilizerresearchable` 标签，主模拟再装 fertilizer、smotherer、fuel、burnable、deployable、hauntable：[compost](../../../raw/current/scripts/prefabs/compost.lua#L34-L92)、[guano](../../../raw/current/scripts/prefabs/guano.lua#L49-L124)、[poop](../../../raw/current/scripts/prefabs/poop.lua#L56-L126)、[mosquitofertilizer](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L78-L138)。便便桶另走 [fertilizer.lua](../../../raw/current/scripts/prefabs/fertilizer.lua#L22-L74)：两端同样加那三个标签，主模拟改装 finiteuses（10 次）／fertilizer／smotherer／deployable／hauntable，没有 stackable／fuel／burnable。
- 优先使用：查养分与成功使用后的消耗读 [[reference/components/fertilizer]]；扑灭阴燃读 [[reference/components/smotherer]]；便便云表现（网络壳与本地代理）读 [[reference/prefabs/damp_trail]]；用同一套部署 helper 的催长物品读 [[reference/prefabs/treegrowthsolution]]。
- 重要副作用：五件的地面部署都只认农田土壤格（同一 `fertilizer_candeploy`）；四件另有燃料链——作为燃料被取用时在**用火处**生成 `poopcloud`（火焰 FX 缺失或无效时退回取用者坐标；quagmire 下 guano／poop 不再生成，但燃料值不变），作祟只弹飞、不点燃（`#HAUNTFIX` 注释掉附加段）。便便桶的差异只在按次扣费与没有燃料链：它按 10 次耐久计耗（部署施肥、扑灭阴燃各扣 1 次，第 10 次后整件消失），不可燃、不作燃料。
- 修改边界：本页覆盖五个注册的工厂、组装与直接消费者；养分落到地块后的消耗与压力归 [[reference/components/farming-manager]] 与作物／植株页；生成者只核验到下表的触发条件，未穷举全部持有 `"poop"`／`"guano"` 字面量的文件。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `compost`（堆肥） | `fn` 直接返回 `Prefab("compost", …)`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank+build `compost` 播 `idle` → `MakeInventoryFloatable("med", -0.08, 0.9)` → `MakeDeployableFertilizerPristine` → 加 `fertilizerresearchable` 标签与 `GetFertilizerKey` → `SetPristine` → 客户端早退 → 主模拟 push `idle`，再装 inspectable／inventoryitem／stackable／fertilizerresearchable／fertilizer／smotherer／fuel／burnable+propagator／deployable／hauntable | 唯一三项同时成立的：没有 `flies`、没有 `savedscale`、`FuelTaken` 无 quagmire 短路（三者合起来才唯一）；堆叠上限未写 `maxsize`，走默认 20。[工厂](../../../raw/current/scripts/prefabs/compost.lua#L34-L90)、[取用回调](../../../raw/current/scripts/prefabs/compost.lua#L15-L24) |
| `guano`（鸟粪） | 同一壳：bank+build `guano`，`dump` 后 push `idle`，`MakeInventoryFloatable("med", 0.1, 0.73)`；主模拟另装 `flies` 子实体、`inventoryitem` 的 dropped／putin 回调与 `savedscale` | 便便云不抬 `y`（[taker 世界坐标](../../../raw/current/scripts/prefabs/guano.lua#L24-L26)）；quagmire 模式把 `fuel.ontaken` 置 nil；`burnable` 的 `SetOnIgniteFn(OnBurn)` 烧起时连苍蝇一起删。[工厂](../../../raw/current/scripts/prefabs/guano.lua#L49-L122) |
| `poop`（粪肥） | 同 guano 的骨架，bank+build `poop`；主模拟同样装 `flies` 与 inventoryitem 回调 | 少了 `savedscale`，其余与 guano 同构；便便云抬 `y+1`。[工厂](../../../raw/current/scripts/prefabs/poop.lua#L56-L124)、[取用回调](../../../raw/current/scripts/prefabs/poop.lua#L24-L33) |
| `mosquitofertilizer`（嗡嗡肥料） | 文件名拼作 `mosquitofertalizer.lua`，注册名、bank／build 与 `FERTILIZER_DEFS` 键都是 `mosquitofertilizer`；`MakeInventoryFloatable("small", 0.2, 0.8)`；主模拟先 smotherer 再 stackable，末尾写 `inst.ondeployed_fertilzier_extra_fn` | 唯一有部署后追加养分回调的一件：基础三养分 12／12／12，配方只要沃特 `wurt_mosquito_craft_2`，部署时仅当 deployer 点亮 `wurt_mosquito_craft_3` 才各再加 `WURT_BONUS_FERT`＝8（同样受 0–100 夹）；四项旧参数直接复用 `POOP_*`，没有自己的 `MOSQUITOFERTILIZER_FERTILIZE`。[工厂](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L78-L136)、[部署加成](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L68-L74) |
| `fertilizer`（便便桶） | 独立工厂 `makefertilizer`（[全文](../../../raw/current/scripts/prefabs/fertilizer.lua#L22-L74)）：两端与四件同构——Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank+build `fertilizer` 播 `idle` → `MakeInventoryFloatable("small", 0.2, 0.95)` → `MakeDeployableFertilizerPristine` → 加 `fertilizerresearchable` 标签与 `GetFertilizerKey` → `SetPristine`；主模拟装 inspectable／inventoryitem／fertilizerresearchable／finiteuses（10 次，`SetOnFinished(inst.Remove)`）／fertilizer（`POOP_*`）／smotherer，再 `MakeDeployableFertilizer`＋`MakeHauntableLaunch` | 与四件的差异只在：无 `stackable`（单件占一格、不拆堆）、无 `fuel`／`burnable`／`propagator`（不可燃、不当燃料、无 `poopcloud`）、无 `flies`／`savedscale`；作祟走 `MakeHauntableLaunch`（必弹飞、返回 true）。部署门禁与三养分写法与四件相同（`MakeDeployableFertilizer`）。[独立注册](../../../raw/current/scripts/prefablist.lua#L425) |

名称：五条 `STRINGS.NAMES.*` 键在简中实显为 **堆肥**（`COMPOST`）、**鸟粪**（`GUANO`）、**粪肥**（`POOP`，英文 msgid 是 "Manure"）、**嗡嗡肥料**（`MOSQUITOFERTILIZER`，英文 msgid 是 "Fertilizzzer"）、**便便桶**（`FERTILIZER`，英文 msgid 是 "Bucket-o-poop"）。[compost](../../../raw/current/scripts/languages/chinese_s.po#L341695-L341697)、[guano](../../../raw/current/scripts/languages/chinese_s.po#L343570-L343572)、[poop](../../../raw/current/scripts/languages/chinese_s.po#L347260-L347262)、[mosquitofertilizer](../../../raw/current/scripts/languages/chinese_s.po#L346015-L346017)、[fertilizer](../../../raw/current/scripts/languages/chinese_s.po#L342819-L342822)。"便便"不是实显名，只作检索俗称留在 aliases。

### 数值（TUNING 原值）

| 注册名 | `fertilizervalue`（秒） | `soil_cycles` | `withered_cycles` | `nutrients`（催长素／堆肥／粪肥） |
|---|---:|---:|---:|---|
| `compost` | 300 | 10 | 1 | 0／24／0 |
| `guano` | 450 | 12 | 1 | 0／0／16 |
| `poop` | 300 | 10 | 1 | 0／0／8 |
| `mosquitofertilizer` | 300（`POOP_*`） | 10 | 1 | 12／12／12 |
| `fertilizer` | 300（`POOP_*`） | 10 | 1 | 0／0／16 |

[时间与轮次](../../../raw/current/scripts/tuning.lua#L1618-L1624)、[堆肥](../../../raw/current/scripts/tuning.lua#L5850-L5852)、[养分表](../../../raw/current/scripts/tuning.lua#L5858-L5876)、[`day_time`＝300 秒](../../../raw/current/scripts/tuning.lua#L19-L27)。`fertilizervalue` 只供旧作物路径按 `crop.rate` 折算成长百分比，单次夹到 1；`soil_cycles` 与 `withered_cycles` 分别供旧 `grower` 加轮次、`pickable` 加抗枯轮次，都不是“现代农田养分倍率”。便便桶另有 `FERTILIZER_USES`＝10 次（[tuning](../../../raw/current/scripts/tuning.lua#L3008)，养分见 [FERTILIZER_NUTRIENTS](../../../raw/current/scripts/tuning.lua#L5859)）——本页唯一按次数而非件数计耗的一项。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fertilizer | 提供 `nutrients`、三个旧参数、`fertilize_sound` 与 `OnApplied`（四件没有 `finiteuses`，`final_use` 恒为 true → 每次消耗 1 件：`stacksize>1` 时 `Get()` 拆出 1 件再删、净减 1，`==1` 时整件消失；便便桶有 10 次，每用扣 1，第 10 次才删，没有 `stackable` 时走 `inst:Remove()`）；构造时加 `fertilizer` 标签 | 服务端；五件都已 `AddComponent` | [[reference/components/fertilizer]]；[组件](../../../raw/current/scripts/components/fertilizer.lua#L2-L48)、[拆堆](../../../raw/current/scripts/components/stackable.lua#L109-L153)、[数值写入](../../../raw/current/scripts/prefabs/poop.lua#L95-L99) |
| 组件：deployable（＋两端 pristine helper） | `MakeDeployableFertilizerPristine` 在两端设 `_custom_candeploy_fn`、`overridedeployplacername = "gridplacer_farmablesoil"`，并加 `deployable`／`tile_deploy` 标签；主模拟再装组件：模式 `CUSTOM`、`SetUseGridPlacer(false)`、`keep_in_inventory_on_deploy = true` | 部署判定 `TheWorld.Map:IsFarmableSoilAtPoint`；落地后先加三养分再走 `OnApplied`，因此每次只消耗一份、不从物品栏先摘出（便便桶同样留在物品栏、只扣 1 次） | [pristine](../../../raw/current/scripts/standardcomponents.lua#L1816-L1821)、[组件与结算](../../../raw/current/scripts/standardcomponents.lua#L1797-L1831)、[DEPLOY 结算](../../../raw/current/scripts/actions.lua#L1607-L1641)、[[reference/components/deployable]] |
| API／数据：DEPLOY 动作名 | 物品带 `fertilizer` 标签时 `ACTIONS.DEPLOY.strfn` 返回 `"FERTILIZE_GROUND"` | 客户端显示；标签由 fertilizer 组件构造时加 | [strfn](../../../raw/current/scripts/actions.lua#L1657) |
| 组件：fertilizerresearchable | 两端标签 ＋ 主模拟组件，`SetResearchFn` 指到 `GetFertilizerKey`（返回 `inst.prefab`） | 研究候选要求戴 `plantinspector`，已知与否由 `ThePlantRegistry:KnowsFertilizer(key)` 判；这些键另在 `skins_defs_data.lua` 的 `TheInventory:AddPlantRegistryKey` 调用列表内（实现不在 `scripts/`，登记作用未核验） | [[reference/components/fertilizerresearchable]]；[组件](../../../raw/current/scripts/components/fertilizerresearchable.lua#L1-L22)、[键登记](../../../raw/current/scripts/skins_defs_data.lua#L5311-L5327)、[已知判定](../../../raw/current/scripts/plantregistrydata.lua#L64) |
| 组件：smotherer | 空标记组件，让物品成为 `SMOTHER`（目标带 `smolder`）与 `MANUALEXTINGUISH`（物品须 `frozen`）的动作提供者 | 服务端添加；`Burnable:SmotherSmolder` 先看 finiteuses：四件走 stackable 拆 1 件，便便桶扣 1 次（不拆堆） | [[reference/components/smotherer]]；[组件](../../../raw/current/scripts/components/smotherer.lua#L1-L6)、[动作提供](../../../raw/current/scripts/componentactions.lua#L1736-L1743)、[扑灭扣费](../../../raw/current/scripts/components/burnable.lua#L417-L427) |
| 组件：fuel ＋ `FuelTaken` | 四件（便便桶没有 `fuel`）：`fuelvalue = MED_FUEL`（45 秒）；`SetOnTakenFn` 在该物品被 fueled 实体当燃料取用时生成 `poopcloud`。compost／poop／mosquito 取 `burnable.fxchildren[1]`，**该 FX 为空或 `IsValid()` 为假时退回取用者坐标**再抬 `y+1`；guano 直接取用者坐标、不抬 `y` | 服务端；`Fueled:TakeFuelItem` 先结算燃料值、调 `Taken`，随后才 `item:Remove()`。`quagmire` 下 guano／poop 把该回调置 nil，**但 `fuelvalue` 不变、仍能当燃料**，只是不冒 cloud；compost／mosquito 不摘 | [[reference/components/fuel]]；[fuel.Taken](../../../raw/current/scripts/components/fuel.lua#L31-L36)、[取用处](../../../raw/current/scripts/components/fueled.lua#L197-L228)、[compost](../../../raw/current/scripts/prefabs/compost.lua#L15-L24)、[poop](../../../raw/current/scripts/prefabs/poop.lua#L24-L33)、[蚊](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L29-L41)、[quagmire 摘回调](../../../raw/current/scripts/prefabs/poop.lua#L112-L114) |
| 组件：burnable ＋ propagator | 四件：`MakeSmallBurnable(inst, MED_BURNTIME)`（15 秒、FX 级别 2）把 `DefaultBurnFn` 挂 OnIgniteFn、`DefaultBurntFn` 挂 OnBurntFn，另加 `MakeSmallPropagator` | 服务端。**点燃**：guano／poop／mosquito 把 OnIgniteFn 换成自身 `OnBurn`（先 `DefaultBurnFn` 再删 `flies`），`DefaultBurnFn` 只把非 tree／structure 的 `persists` 置 false。**烧尽**：`DefaultBurntFn` 移除 growable、清 `inventoryitemdata`，陆地上生成 1 件 `ash`（stack＝min(40, 原 stacksize)；本批上限 20，故整叠转成 1 件同数量灰）后 `Remove` 自身，海面上不产灰直接删 | [[reference/components/burnable]]；[MakeSmallBurnable](../../../raw/current/scripts/standardcomponents.lua#L164-L174)、[DefaultBurnFn](../../../raw/current/scripts/standardcomponents.lua#L12-L16)、[DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[ash 上限 40](../../../raw/current/scripts/prefabs/ash.lua#L69-L70)、[burntime](../../../raw/current/scripts/tuning.lua#L1682) |
| 组件：hauntable | `MakeHauntableLaunchAndIgnite`：`Launch` 一定执行（默认 `HAUNT_CHANCE_ALWAYS`），点燃段与末尾 `return true` 都被 `#HAUNTFIX` 注释，函数实际返回 false | 服务端；发射型 helper（`MakeHauntableLaunchAndIgnite`／`MakeHauntableLaunchAndSmash`）都在弹飞前先置 `hauntvalue = HAUNT_TINY`（1），本页四件走前者；便便桶走 `MakeHauntableLaunch`（必弹飞、返回 true、无点燃段）。四件返回 false 时 `DoHaunt` 仍进 `else` 分支设 `haunted` 与冷却，只是不 push `"haunted"`、也不清空已置的 1（清空只发生在成功且 doer 非空）；便便桶返回 true，正常 push 并清空 | [[reference/components/hauntable]]；[helper](../../../raw/current/scripts/standardcomponents.lua#L1191-L1217)、[MakeHauntableLaunch](../../../raw/current/scripts/standardcomponents.lua#L1053-L1068)、[失败分支](../../../raw/current/scripts/components/hauntable.lua#L82-L115) |
| 组件：stackable／inventoryitem／floater | 四件只用默认 `STACK_SIZE_MEDITEM`（20）；guano／poop／mosquito 走 `flies` 子实体与“入包删苍蝇”回调；guano 另用 `savedscale`；便便桶没有 `stackable`，单件占一格、不拆堆 | 服务端添加，floater 在工厂两端设尺寸与偏移 | [[reference/components/stackable]]；[默认上限](../../../raw/current/scripts/components/stackable.lua#L23-L34)、[缩放存档](../../../raw/current/scripts/components/savedscale.lua#L5-L19) |
| API／数据：`FERTILIZER_DEFS` | 五件都从 `TUNING.*_NUTRIENTS` 取三元组交给 `SetNutrients`；同文件的 `SORTED_FERTILIZERS` 决定图鉴排序 | 服务端读取；键名必须与注册名一致 | [定义](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L1-L20)、[排序](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L54-L77) |
| 关联 Prefab：`flies` | guano／poop 在工厂里就建一枚（[guano:100](../../../raw/current/scripts/prefabs/guano.lua#L100)、[poop:106](../../../raw/current/scripts/prefabs/poop.lua#L106)），mosquitofertilizer 只在落回地面时建（[mosquitofertalizer:45-49](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L45-L49)）；入包／烧起时删 | 主模拟；读档时 guano／poop 由工厂重建，嗡嗡肥料不会（它的 `flies` 只挂在 `inventoryitem` 的 OnDropped 上，读档不走该路径）。纯 FX（`NOCLICK`／`DECOR`＋`playerprox`） | [flies](../../../raw/current/scripts/prefabs/flies.lua#L38-L72) |
| 关联 Prefab：`poopcloud` | 燃料取用时的表现，网络壳 1 秒自删、本地代理 `animover` 自删 | 详见 damp_trail 页，不在此复制 | [[reference/prefabs/damp_trail]]；[工厂](../../../raw/current/scripts/prefabs/poopcloud.lua#L27-L52) |
| 关联 Prefab：`compostingbin`／`gridplacer_farmablesoil` | 前者是 compost 的唯一原版来源；后者是部署预览，只在农田土壤格显示图层 | 见下节与陷阱 | [产物](../../../raw/current/scripts/prefabs/compostingbin.lua#L264-L272)、[预览判定](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L160) |

### 获得与生成

| 生成／获得点 | 产物 | 触发条件 | 证据 |
|---|---|---|---|
| `compostingbin` 周期产物 | `compost` | 每完成一个周期 `numtoharvest + 1`，桶上最多积 4 份，超出时直接 `FlingItem` 到地上；锤碎先把已积攒的抛出来 | [onfinishcycle](../../../raw/current/scripts/prefabs/compostingbin.lua#L264-L272)、[上限](../../../raw/current/scripts/prefabs/compostingbin.lua#L47)、[产物注册](../../../raw/current/scripts/prefabs/compostingbin.lua#L398) |
| 放牧／群居生物的 `periodicspawner` | `poop` | 皮弗娄牛 40–60 秒，死亡／不可套绳／正被骑乘时不生成，落点在身后 1 单位、`y+0.8`；小牛 80–110 秒；考拉象 40–60 秒；猴子 200–400 秒、最小间隔 15 | [牛](../../../raw/current/scripts/prefabs/beefalo.lua#L1187-L1194)、[牛的门禁](../../../raw/current/scripts/prefabs/beefalo.lua#L971-L981)、[落点](../../../raw/current/scripts/prefabs/beefalo.lua#L1038-L1052)、[小牛](../../../raw/current/scripts/prefabs/babybeefalo.lua#L165-L170)、[考拉象](../../../raw/current/scripts/prefabs/koalefant.lua#L124-L129)、[猴子](../../../raw/current/scripts/prefabs/monkey.lua#L466-L471) |
| 猪人进食 | `poop` | 吃到 `FOODTYPE.VEGGIE` 时在自己位置直接生成（无概率、无冷却） | [OnEat](../../../raw/current/scripts/prefabs/pigman.lua#L136-L147) |
| 蝙蝠／巨型蝙蝠的 `periodicspawner` | `guano` | 120–240 秒、密度 30 内 2、最小间隔 8 | [bat](../../../raw/current/scripts/prefabs/bat.lua#L292-L297)、[bat_boss](../../../raw/current/scripts/prefabs/bat_boss.lua#L581-L586) |
| 生物掉落表 | `guano` | 蝙蝠 `bat` 表 15%、酸液变体 30%；裸鼹蝠 `molebat` 表 15% | [bat 表](../../../raw/current/scripts/prefabs/bat.lua#L22-L34)、[molebat 表](../../../raw/current/scripts/prefabs/molebat.lua#L18-L21) |
| 鸟笼消化后的兜底分支 | `guano` | 投喂须是种子／带 `<prefab>_seeds` 的食物／肉（`invalid_foods` 排除）；月变异鸟只收月亮碎片。消化分支：月变异鸟仅 `moonglass_charged` 且 `bird.do_drop_brilliance` 时给纯粹辉煌；肉走蛋（普通 `bird_egg`／变异鸟 `rottenegg`）；普通变异鸟非肉给 `spoiled_food`；普通鸟看 `Prefabs[<prefab>_seeds]`——有（多数作物）就出该种子，没有才按 `FEED_BIRD_POOP_CHANCE`＝0.33 经 `BirdPoopChanceAdditive` 按喂食者运气调整后抽鸟粪。通用 `seeds` 正落此支；抽中后缩放 0.33 并随 `savedscale` 存档 | [接受条件](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[消化分支](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L147)、[概率](../../../raw/current/scripts/tuning.lua#L9351)、[运气调整](../../../raw/current/scripts/prefabs/birdcage.lua#L100-L104) |
| 世界布点与其它战利品 | `guano`／`poop` | `map/boons.lua` 的奖励表、`winter_tree` 的 `loot`／`burntloot` 返回值里直接写名字；是否在当前世界流程启用、砍／烧链路是否走到未逐条核验 | [boons](../../../raw/current/scripts/map/boons.lua#L108)、[winter_tree](../../../raw/current/scripts/prefabs/winter_tree.lua#L6-L12) |
| 配方与 debuff | `poop`／`mosquitofertilizer` | `transmute_poop` 把 6 个 `spoiled_food` 转化（威尔逊炼金 10 技能）；`mosquitofertilizer`＝蚊囊×1＋硝石×2＋粪肥×1（沃特 `wurt_mosquito_craft_2`）；催吐药 debuff 每 tick 在目标位置生成一枚并扣血 | [炼金](../../../raw/current/scripts/recipes.lua#L1493)、[嗡嗡肥料](../../../raw/current/scripts/recipes.lua#L115)、[催吐](../../../raw/current/scripts/prefabs/ipecacsyrup.lua#L83-L110) |
| 配方 | `fertilizer` | `poop`×3＋`boneshard`×2＋`log`×4，`TECH.SCIENCE_TWO`，产出 1 件；同配方由蓝图工厂另造 `fertilizer_blueprint`（`TECH>0` 且无 `nounlock`／`builder_tag` 即生成 `<name>_blueprint`，独立注册，不并入主计数）。产物还作 `mushroom_light`／`mushroom_light2`（两配方是 `TECH.LOST`）与 `plantregistryhat` 的材料（各 1） | [配方](../../../raw/current/scripts/recipes.lua#L444)、[蓝图门槛](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[生成循环](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)、[材料](../../../raw/current/scripts/recipes.lua#L436-L448) |
| 落叶堆不给糖 | `poop` | `TRICK` 分支 5% | [掉落表](../../../raw/current/scripts/prefabs/leafpile.lua#L91-L96) |

### 落到地块之后

部署是三养分**按地块**写：`fertilizer_ondeploy` 用 `GetTileCoordsAtPoint` 取格，交 `farming_manager:AddTileNutrients`，后者对三类分别 `math.clamp(_n + x, 0, 100)`，格满时实际增量小于名义值。五件同走这里：便便桶也先写三养分再 `OnApplied`，只是扣 finiteuses 次数、不摘物品。[部署结算](../../../raw/current/scripts/standardcomponents.lua#L1797-L1810)、[加养分](../../../raw/current/scripts/components/farming_manager.lua#L394-L398)。旧路径（`ACTIONS.FERTILIZE`）走另一条分支：目标按 `notreadyforharvest`／`fertile`｜`infertile`／`barren`／`fertilizable` 分流，或对沃姆伍德等带 `self_fertilizable` 的目标自肥（`wormwood.lua` 加标签与 `fertilizable` 组件）；只有 `applied` 为真才调 `OnApplied` 扣一份。[动作候选](../../../raw/current/scripts/componentactions.lua#L1241-L1255)、[结算](../../../raw/current/scripts/actions.lua#L1812-L1842)、[沃姆伍德接线](../../../raw/current/scripts/prefabs/wormwood.lua#L755)、[fertilizable](../../../raw/current/scripts/prefabs/wormwood.lua#L845-L846)。旧作物在“冬季且温度 ≤ 0”时 `Crop:Fertilize` 会先 `StopSmoldering()`（若身上有 burnable）再落空返回 nil，因此不加速也不消耗。[crop](../../../raw/current/scripts/components/crop.lua#L84-L110)。

## 典型接入

### 给任意肥料注册加“部署时追加养分”

- 前提与选择：`fertilizer_ondeploy` 在扣掉一份之后，只要 `inst.ondeployed_fertilzier_extra_fn` 非空就调用它（没有其它条件），这是原版留给单个注册的扩展点。原版唯一用户是嗡嗡肥料：基础 12／12／12，`wurt_mosquito_craft_3` 点亮时再各加 `WURT_BONUS_FERT`＝8，而制作只要 `wurt_mosquito_craft_2`——**制作与加成是两个技能**。给别的肥料复制这个钩子即可，不必替换 `deployable.ondeploy`。
- 生效与撤销：写在目标模组 `modmain.lua`，只在主模拟赋值；撤销即删该字段（重开世界或重新 postinit）。已经写进地块的养分不回滚。
- 原版依据：[部署 helper](../../../raw/current/scripts/standardcomponents.lua#L1797-L1810)、[嗡嗡肥料的用法](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L68-L74)

```lua
-- modmain.lua：便便部署后在目标格额外给 8 点催长素（8 为示例自定义值；原版三阶沃特是三类各 +8）
local function extra_poop_nutrients(inst, pt, deployer)
    local tile_x, tile_z = GLOBAL.TheWorld.Map:GetTileCoordsAtPoint(pt:Get())
    GLOBAL.TheWorld.components.farming_manager:AddTileNutrients(tile_x, tile_z, 8, 0, 0)
end

AddPrefabPostInit("poop", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst.ondeployed_fertilzier_extra_fn = extra_poop_nutrients
end)
```

- 调整与验证：三个数值依序是催长素／堆肥／粪肥，单位是养分点，单格上限 100（额外值同样被夹）。示例给的单类 +8 是**自定义值**，不是原版数值；原版是「基础 12／12／12 ＋ 三阶技能各 +8」。回调在 `fertilizer:OnApplied` 之后执行，不要在这里再扣物品或再调 `OnApplied`。验收：分别用只点二阶与已点三阶的角色部署一次，比对额外三养分；示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：作祟会点燃或砸碎。** 四件调的都是 `MakeHauntableLaunchAndIgnite`，点燃段与末尾 `return true` 同被 `#HAUNTFIX` 注释，实际只有 `Launch`；又因为返回 false，`DoHaunt` 走的是失败分支——弹飞了却没 push `"haunted"`，弹飞前已置的 `hauntvalue`＝1 也不被清空（清空只发生在成功且 doer 非空）；便便桶用 `MakeHauntableLaunch`，返回 true，正常 push `"haunted"`。[helper](../../../raw/current/scripts/standardcomponents.lua#L1191-L1217)、[分支](../../../raw/current/scripts/components/hauntable.lua#L82-L115)
- **边界：部署只在农田土壤。** `fertilizer_candeploy` 只问 `IsFarmableSoilAtPoint`，普通草地／地板／船上都不成立；预览实体也只在这样的格上显示图层。[判定](../../../raw/current/scripts/standardcomponents.lua#L1812-L1814)、[预览](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L160)
- **边界：便便云落点与燃料例外。** compost／poop／mosquito 取用者（火堆等 fueled 实体）的 `burnable.fxchildren[1]`，该 FX 为空或 `IsValid()` 为假时退回取用者坐标，再抬 `y+1`；guano 直接取用者坐标、不抬 `y`。`quagmire` 下 guano 与 poop 把取用回调置 nil，`fuelvalue` 仍是 `MED_FUEL`、照样能烧，只是不冒 cloud；compost 与 mosquito 不摘。[compost](../../../raw/current/scripts/prefabs/compost.lua#L15-L24)、[guano](../../../raw/current/scripts/prefabs/guano.lua#L24-L26)、[poop](../../../raw/current/scripts/prefabs/poop.lua#L24-L33)、[quagmire](../../../raw/current/scripts/prefabs/poop.lua#L112-L114)
- **边界：便便桶不可燃、不当燃料、按次数消耗。** 工厂没有 `fuel`／`burnable`／`propagator`，丢进火里不会被取用、不烧成灰、没有 `FuelTaken` 回调；它靠 `finiteuses` 的 10 次（`FERTILIZER_USES`）计耗，部署施肥与扑灭阴燃各扣 1，扣到 0 由 `SetOnFinished(inst.Remove)` 删除。[工厂](../../../raw/current/scripts/prefabs/fertilizer.lua#L49-L71)、[OnApplied](../../../raw/current/scripts/components/fertilizer.lua#L30-L48)
- **边界：堆叠 20 不是工厂写的。** 四件都只调 `AddComponent("stackable")`，上限来自组件默认 `TUNING.STACK_SIZE_MEDITEM`；改上限要在 postinit 设 `maxsize`；便便桶根本没装 `stackable`，按单件算。[默认值](../../../raw/current/scripts/components/stackable.lua#L23-L34)
- **边界：客户端只有标签，没有组件。** `deployable`／`tile_deploy`／`fertilizerresearchable` 与 `GetFertilizerKey` 都在 `SetPristine` 之前加，客户端能读到这些；但 `components.fertilizer` 等只在主模拟存在，客户端按组件名取用会拿到 nil。
- **边界：研究键另有一份登记表。** 组件只提供键与事件；是否已知由 `ThePlantRegistry:KnowsFertilizer(key)` 决定（`plantregistrydata.lua`），而这五个键另外出现在 `skins_defs_data.lua` 的 `TheInventory:AddPlantRegistryKey` 调用列表里——该 API 的实现不在 `scripts/`，登记到底影响什么未核验，不要当成“不登记就一定认不出”。[判定](../../../raw/current/scripts/plantregistrydata.lua#L64)、[登记表](../../../raw/current/scripts/skins_defs_data.lua#L5311-L5327)
- **边界：嗡嗡肥料的加成不检查组件是否存在。** 回调直接写 `deployer.components.skilltreeupdater:IsActivated(...)`，只判了 `deployer` 非空；玩家都有该组件（[player_common](../../../raw/current/scripts/prefabs/player_common.lua#L2518)），非玩家实体触发的部署会在此报错。[回调](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L68-L74)
- **误区：草鳄会长粪。** 本 build 里 `grassgator` 的 `periodicspawner` 整段被注释，注释里的 `SetPrefab("poop")` 不产生任何生成。[草鳄](../../../raw/current/scripts/prefabs/grassgator.lua#L199-L206)

## 验证记录

- 源码审阅（2026-11-16，steam-buildid:26474873）：四个同壳工厂与 `prefabs/fertilizer.lua` 全文；组件 fertilizer／finiteuses／smotherer／fertilizerresearchable／hauntable／fuel／fueled／burnable／savedscale／deployable；部署 helper 与 `ACTIONS.DEPLOY`／`FERTILIZE`／`SMOTHER` 结算；旧 crop／grower／pickable；`fuel.ontaken`→`poopcloud`；`recipes.lua` 配方与 `prefabs/blueprint.lua` 生成循环；`skins_defs_data` 键登记。生成点按 `"poop"`／`"guano"` 字面量反查（含被注释的 `grassgator`）。
- 名称核验：按 `STRINGS.NAMES.COMPOST`／`GUANO`／`POOP`／`MOSQUITOFERTILIZER`／`FERTILIZER` 在 `chinese_s.po` 取到简中 堆肥／鸟粪／粪肥／嗡嗡肥料／便便桶；"便便"仅作俗称。
- 游戏运行：未运行；便便云在真实火堆上的可见位置、`flies` 的多人同步、作祟返回 false 的观感、便便桶 10 次扣减的手感均未实测。
- 未覆盖：`spat`、`powdermonkey`、`pigtorch`、`monkeybarrel`、`worm_boss_util`、`scenarios/chest_cavesupplies`、`tree_rocks` 等同样出现同名引用，只确认引用存在、未核验触发条件；旧农田 `crop`／`grower`／`pickable` 的完整生命周期未展开。

## 相关链接

- [[reference/prefabs/treegrowthsolution|树果酱（treegrowthsolution）]]（同一套部署 helper，另有催长与补船漏用途）
- [[reference/prefabs/damp_trail|地面痕迹与瞬时提示的外围 FX 族]]（`poopcloud` 的表现与清理）
- [[reference/prefabs/soil-amender|催长剂起子与超级催长剂]]、[[reference/prefabs/boat-patches|船体修补物]]（同为“肥料壳＋多消费者”的物品）
- [[reference/prefabs/compostwrap|肥料包（compostwrap）]]（同族异壳肥料：养分 {24, 32, 24}，另有沃姆木自我施肥触发的持续回血 debuff）
- [[reference/components/fertilizer|fertilizer]]、[[reference/components/smotherer|smotherer]]、[[reference/components/farming-manager|farming_manager]]

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
