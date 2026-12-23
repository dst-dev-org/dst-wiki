---
title: "惊喜种子与种植链路（ancienttree_seed、ancienttree_seed_placer）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "ancienttree_seed 是唯一从第 1 阶段（种子阶段）起种出远古树的物品：构造时（非布景期）在主模拟随机定树种与 12–25 天果实再生参数，部署走默认 DEPLOYMODE.DEFAULT（不要求可种植地皮，但仍查部署者、平台边界、禁建区与间距），种下即消耗；此后两段**计时基值**为 3–7 天与 8–12 天（停表会延长、法术可缩短，故不是种下到成树的保证），成树以空果开局；另有两条部署入口：挖起的普通苗物品从第 2 阶段复种、蜡封苗物品只恢复不生长的陈设；种子不叠加、不燃烧，来源为海瓶／海盗箱沉船箱的额外判定（基础概率 clamp(cycles×0.004, 0.1, 0.6)，再按正幸运抬高）与海洋纪念碑布景战利品表的 0.1 条。"
aliases: ["ancienttree_seed", "ancienttree_seed_placer", "惊喜种子", "种下的惊喜种子", "远古树种子", "远古树种"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ancienttree_seed.lua", "prefabs/ancienttrees.lua", "prefabs/ancienttree_defs.lua", "gamelogic.lua", "prefabutil.lua", "components/deployable.lua", "components/growable.lua", "components/pickable.lua", "components/map.lua", "componentutil.lua", "actions.lua", "containers.lua", "messagebottletreasures.lua", "components/messagebottlemanager.lua", "components/piratespawner.lua", "scenarios/sunkenchest_oceanmonument.lua", "scenarios/chestfunctions.lua", "map/static_layouts/oceanmonument.lua", "screens/redux/scrapbookdata.lua", "widgets/uiclock.lua", "prefabs/waxed_plant_common.lua", "util.lua", "tuning.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 惊喜种子与种植链路（ancienttree_seed、ancienttree_seed_placer）

## 快速判断

- 职责与适用：`prefabs/ancienttree_seed.lua` 只返回两个注册——可种植物品 `ancienttree_seed`（惊喜种子）与它的预览 `ancienttree_seed_placer`（[注册](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L129-L131)）。它只负责把树苗放到**第 1 阶段（种子阶段）**并启动 `growable`（[部署](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L20-L38)、[阶段表](../../../raw/current/scripts/prefabs/ancienttrees.lua#L97-L110)）；另有两条部署入口不是本页物品：挖起的普通苗物品从第 2 阶段复种，蜡封苗物品只恢复不生长的蜡封陈设（三条入口的部署差别见下文「入栏、丢弃与部署」）。
- 优先使用：要调树种分布改 `ancienttree_defs.lua` 的 `TREE_DEFS` 键集（种子在构造时读一次，`OnDeploy` 仅在字段为 nil 时再读，见[关联机制导航](#关联机制导航)）；要调果实再生区间改 `PLANT_DATA.fruit_regen`（`RandomizePlantData` 在构造时读，部署兜底也会读）；两者与地块／季节门禁的完整口径见 [[reference/prefabs/ancient-trees]] 的「TREE_DEFS 公共口径」章节，本页只写种子自己接线与例外。
- 重要副作用：运行时生成的种子在**构造时**就定下树种（`inst.type`）与果实再生参数（`inst._plantdata`）并存档，部署时不重摇（布景／世界生成期造的是例外，见下文「种什么在构造时就定了」）；种下即消耗整件物品（不叠加，走 `inst:Remove()`），立即 `StartGrowing()`，所以这棵树会以**空果**开局（[部署](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L20-L38)、[成树化](../../../raw/current/scripts/prefabs/ancienttrees.lua#L65-L91)）。
- 修改边界：本页不重复树阶段门禁、成树采集／砍倒／蜡封（见 [[reference/prefabs/ancient-trees]]），也不写果实本体（见 [[reference/prefabs/ancient-fruit]]）。其他树种子（松果、活树根、月树种子）见 [[reference/prefabs/tree-seeds]]、[[reference/prefabs/special-tree-planting]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ancienttree_seed` | `fn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank／build `ancienttree_seed`、播 `idle` → 加 `treeseed`／`deployedplant` → `MakeInventoryFloatable("small", 0.25, {.75,.9,.9})` → `SetPristine` → 客户端返回 → 主模拟：装 4 个自定义方法、`if not POPULATING` 时定树种与参数、inspectable／inventoryitem／deployable、存读钩子、`MakeHauntableLaunch` | 物品；**没有** stackable／perishable／burnable／tradable，整段构造没有任何 `AddTag` 之外的别名词处理。[工厂](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L79-L127) |
| `ancienttree_seed_placer` | `MakePlacer("ancienttree_seed_placer", "ancienttree_seed", "ancienttree_seed", "idle_planted")` | 预览件：`CLASSIFIED`／`NOCLICK`／`placer` 标签、`persists = false`、播 `idle_planted`；不带 `onground`／吸附参数。[注册](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L131-L131)、[工厂](../../../raw/current/scripts/prefabutil.lua#L1-L19) |

依赖表只声明 `ancienttree_seed_placer`、`ancienttree_gem`、`ancienttree_nightvision`，资产只有 `anim/ancienttree_seed.zip` 与 `ancienttree_defs.lua`（[资产与依赖](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L7-L18)）。名称：`STRINGS.NAMES.ANCIENTTREE_SEED`＝惊喜种子、`ANCIENTTREE_SEED_PLANTED`＝种下的惊喜种子；放置器没有独立译名（[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L341379-L341387)）。物品没有 `displaynamefn`：`inst.name` 在 `SetPrefabName` 时已按 `STRINGS.NAMES[大写 prefab]` 预填，显示名顺着回退链落到它（[预填](../../../raw/current/scripts/entityscript.lua#L840-L844)、[回退顺序](../../../raw/current/scripts/entityscript.lua#L687-L692)）。

### 「种什么」在构造时就定了

`inst:SetType(GetRandomItemWithIndex(TREE_DEFS))`：`GetRandomItemWithIndex` 返回**键与值两个返回值**，赋值只取第一个，所以 `inst.type` 是 `"gem"`／`"nightvision"` 这样的名字而不是定义表（[调用](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L109-L112)、[取键](../../../raw/current/scripts/util.lua#L281-L295)）。同一段还调用 `RandomizePlantData`，把 `PLANT_DATA` 每个字段摇成一个随机值存进 `_plantdata`（当前只有 `fruit_regen`，12–25 天；[随机化](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L40-L46)、[定义](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L337-L340)）。

这层赋值被 `if not POPULATING` 包住，而 `POPULATING` 覆盖的不只是新图生成：`PopulateWorld` 一开始就置 true，旧档里的实体也在这段里用 `SpawnSaveRecord` 重建、`OnLoad` 也在这一段里跑（[作用域](../../../raw/current/scripts/gamelogic.lua#L358-L360)、[旧档重建](../../../raw/current/scripts/gamelogic.lua#L613-L621)、[关闭时机](../../../raw/current/scripts/gamelogic.lua#L652-L654)）。所以布景／世界生成期造的种子两项恒为 nil，它们的存档也确实写 nil，`OnLoad` 无从回填；`OnLoad` 只对非 `POPULATING` 期造的种子（砍树掉落、挖苗返还、控制台）有效。布景种子要到玩家部署时才在 `OnDeploy` 里兜底摇一次（[存档](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L56-L59)、[读档](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L61-L73)、[部署兜底](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L21-L28)）。

## 入栏、丢弃与部署

- 入栏：`inventoryitem` 无特殊配置，带 `treeseed` 标签，因此能被种子袋的 `itemtestfn` 收（`treeseed` 标签即通过；[判定](../../../raw/current/scripts/containers.lua#L1731-L1733)）。没有 `stackable`，所以不占叠、也不能拆叠。
- 丢弃：`deployable` 会让 `ACTIONS.DROP.strfn` **整段返回 nil**——带 `deployable` 动作组件的物品不会走 `SETTRAP`／`SETMINE`／`FREESOUL` 那些分支，掉落显示与文案都按普通物品处理（[分支](../../../raw/current/scripts/actions.lua#L1193-L1206)）。
- 部署门禁：`deployable` 没有调用过 `SetDeployMode`，用组件默认的 `DEPLOYMODE.DEFAULT`（[默认值](../../../raw/current/scripts/components/deployable.lua#L34-L35)）。它跳过 `CanPlantAtPoint`（**不要求可种植地皮**），但并非「任意可通行地面」，并且要分两层看：
  - 部署者层：先过 `IsDeployable`——骑乘时只允许 `complexprojectile`、手持浮具时只允许 `boatbuilder`；
  - 落点层：`Deploy(pt, deployer)` 调 `CanDeploy` 时 **mouseover 传 nil**，所以服务端只走「可通行（带平台半径偏置与禁建边界）＋ `IsDeployPointClear`（排除 Wagpunk 竞技场结界区、按间距检查邻近可见实体）」；客户端的放置预览会带上鼠标目标，那时才额外要求它带 `player`／`walkableplatform`／`walkableperipheral`（[门禁链](../../../raw/current/scripts/components/deployable.lua#L89-L117)、[Deploy 传 nil](../../../raw/current/scripts/components/deployable.lua#L132-L139)、[地图判定](../../../raw/current/scripts/components/map.lua#L263-L283)、[CanDeployAtPoint](../../../raw/current/scripts/components/map.lua#L316-L321)）；间距设为 `DEPLOYSPACING.PLACER_DEFAULT`（[接线](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L117-L118)）。
- 部署结果：种子自己的 `OnDeploy` 做四件事（不设阶段，与苗物品的 `Sapling_OnDeploy` 不同）——兜底补 `type`／`_plantdata`、生成 `"ancienttree_"..type.."_sapling"` 并定位＋放 `plant_tree` 音、`StartGrowing()`（此时 `growable.stage` 仍是默认 1，即**种子阶段**）、`TransferPlantData` 后自删（[全文](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L20-L38)）。因为 `deployedplant` 标签在 `SetPristine` 之前就加了，部署成功还会推 `itemplanted` 事件（[部署](../../../raw/current/scripts/components/deployable.lua#L132-L147)）。
- 与另两条部署入口的区别：挖起的普通苗物品走 `Sapling_OnDeploy`——先生成树苗、`SetStage(2)` 再 `StartGrowing()`，然后立即 `CheckGrowConstraints`，所以**跳过种子阶段**（[苗部署](../../../raw/current/scripts/prefabs/ancienttrees.lua#L139-L158)）；蜡封苗物品走 `DugWaxedPlant_OnDeploy`——只生成 `<type>_sapling_waxed` 并 `Configure(savedata)` 恢复外观，没有 `growable`，也不会长成成树（[蜡封部署](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L403)）。

## 从种下到成树

| 阶段 | 由谁切 | 计时基值（该阶段一次 `StartGrowing`） | 证据 |
|---|---|---:|---|
| 1 `seed`（`seedstage` 标签、`idle_planted`） | 树苗构造时 `SetStage(1)` | 3–7 天（5±2 天） | [阶段表](../../../raw/current/scripts/prefabs/ancienttrees.lua#L97-L110)、[常量](../../../raw/current/scripts/tuning.lua#L8274-L8278) |
| 2 `sprout`（`sprout_idle`） | `DoGrowth` → `SetStage(2)`，随后 `OnGrowth` 只做动画与音效 | 8–12 天（10±2 天） | [同上](../../../raw/current/scripts/prefabs/ancienttrees.lua#L97-L110) |
| 3 成树 | `DoGrowth` → `SetStage(3)` 的 `fn` 就是 `OnGrowthFull`：在原点生成 `ancienttree_<type>`、搬 `_plantdata`、写再生时长、`MakeEmpty()` 让成树以空果开局、自删并返回成树 | 立即 | [全文](../../../raw/current/scripts/prefabs/ancienttrees.lua#L65-L91) |

- 时长取值是 `GetRandomWithVariance(base, random)`，每次进入某阶段重新摇一次（[取值](../../../raw/current/scripts/prefabs/ancienttrees.lua#L93-L95)、[实现](../../../raw/current/scripts/util.lua#L547-L549)）；`StartGrowing` 在阶段数据没有 `time` 时回退 10 秒，所以改常量只影响「还没开始那一阶段」的实例（[读取时机](../../../raw/current/scripts/components/growable.lua#L42-L75)）。表中两项是**计时器数值**，不是种下到成树的保证：门禁停表会把剩余秒数存起来、延后总耗时，而门禁满足时法术推进可跳过一次等待、缩短总耗时。
- 生长会被 `growable:Pause(reason)` 停表（当前倒计时存进 `pausedremaining`），`Resume` 在原因清零后才用这个剩余秒数重排任务；法术推进（造林书）会先重判门禁、通过才 `DoGrowth` 一次，所以能跳过一段等待（[暂停/恢复](../../../raw/current/scripts/components/growable.lua#L155-L203)、[法术推进](../../../raw/current/scripts/prefabs/ancienttrees.lua#L192-L202)）；本族两个原因与「种子阶段只需地块或季节之一、幼苗阶段两者都要」的判据属于共用口径，见 [[reference/prefabs/ancient-trees]] 的「长成门禁（GROW_CONSTRAINT）」一节。
- 挖回去：树苗的 `DIG` 完成回调按 `growable.stage` 分叉——`<= 1` 返 `ancienttree_seed` 并 `SetType`（种子阶段挖回还是种子），否则返 `inst.prefab.."_item"`；两条路径都 `TransferPlantData`（[挖起](../../../raw/current/scripts/prefabs/ancienttrees.lua#L115-L137)）。所以「挖苗一定得苗物品」是错的。

## 来源与去向

| 途径 | 内容与证据 |
|---|---|
| 沉船箱（海瓶／漂流瓶寻宝） | `GenerateTreasure` 的额外种子只在「未请求空箱（`not spawn_as_empty`）＋宝藏带容器组件＋该 prefab 有战利品预设」且常规物品装完后**仍有空位**时才掷：`chance = clamp(TheWorld.state.cycles × 0.004, 0.1, 0.6)`（`cycles` 是已过天数计数，与 HUD 的「第 N 天」差 1，所以 `cycles = 150` 时到 0.6 **基础值上限**、HUD 显示第 151 天），再交 `TryLuckRoll(doer, chance, LuckFormulas.AncientTreeSeedTreasure)`；该公式为 `CommonChanceLuckAdditive(0.1)`，只有正幸运才把概率抬到 `chance + 0.1 × luck`，结果不再夹取上限（[前置条件](../../../raw/current/scripts/messagebottletreasures.lua#L178-L190)、[空位与掷点](../../../raw/current/scripts/messagebottletreasures.lua#L208-L227)、[公式](../../../raw/current/scripts/componentutil.lua#L2078-L2082)、[幸运入口](../../../raw/current/scripts/componentutil.lua#L2237-L2251)、[HUD 天数](../../../raw/current/scripts/widgets/uiclock.lua#L151-L154)、[调用点](../../../raw/current/scripts/components/messagebottlemanager.lua#L210-L211) |
| 沉船箱（海盗船战利品） | 同一 `GenerateTreasure` 入口，`piratespawner` 在沉船点直接调用，所以同样受上述前置条件、基础概率与正幸运修正约束。[调用](../../../raw/current/scripts/components/piratespawner.lua#L420-L420) |
| 海洋纪念碑布景 | 静态布景里那只 `sunkenchest` 挂了 `scenario = "sunkenchest_oceanmonument"`，其战利品表里 `ancienttree_seed` 是独立一项：数量 1、`chance = 0.1`。它走 `chestfunctions.AddChestItems` 的逐项 `math.random() <= chance`，**不经** `TryLuckRoll`，所以不吃幸运、也不随天数变化。[布景](../../../raw/current/scripts/map/static_layouts/oceanmonument.lua#L55-L68)、[条目](../../../raw/current/scripts/scenarios/sunkenchest_oceanmonument.lua#L70-L80)、[掷点](../../../raw/current/scripts/scenarios/chestfunctions.lua#L14-L40) |
| 砍树回收 | 成树完成回调里 `SpawnLootPrefab("ancienttree_seed")` 直接尝试生成 1 次（不走概率表），拿到实体才 `SetType`＋`TransferPlantData`；落点只有木系会沿镜头右向量偏到两侧，且各个掉落都只是**从该点投放**（有物理的会抛散）。细节归 [[reference/prefabs/ancient-trees]]。 |
| 无配方 | `recipes.lua` 里没有本物品；图鉴收录为 `type = "item"`。[图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L34-L34) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：inventoryitem | 入栏、拾取、随物品湿度 | 主模拟 | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L115-L115) |
| 组件：deployable | `ondeploy = OnDeploy`，模式默认 `DEFAULT`，间距 `PLACER_DEFAULT` | 主模拟；客户端用 `inventoryitem_replica` 的同类字段判断能否放 | [[reference/components/deployable]]；[接线](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L117-L119) |
| 组件：growable（消费方） | 种子自己不挂，交给生成的树苗；本页只关心 `StartGrowing` 与阶段时长 | 主模拟 | [[reference/components/growable]]；[树苗接线](../../../raw/current/scripts/prefabs/ancienttrees.lua#L590-L595) |
| 组件：pickable（下游） | 成树以空果开局，第一次再生用种子的 `_plantdata.fruit_regen` | 主模拟 | [[reference/components/pickable]]；[写入](../../../raw/current/scripts/prefabs/ancienttrees.lua#L374-L379) |
| API／数据：`TREE_DEFS`／`PLANT_DATA` | 树种键集与果实再生区间 | 构造时读一次；`OnDeploy` 在字段为 nil 时再读作兜底 | [[reference/prefabs/ancient-trees]]；[构造期赋值](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L109-L112)、[部署兜底](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L21-L28)、[定义](../../../raw/current/scripts/prefabs/ancienttree_defs.lua#L186-L340) |
| API／数据：`TUNING.ANCIENTTREE_GROW_TIME` | 两段生长时长基数与浮动 | 每阶段开始时读取 | [常量](../../../raw/current/scripts/tuning.lua#L8274-L8278) |
| 关联 Prefab：`ancienttree_<type>_sapling` | 部署产物；`type` 决定族 | 主模拟生成 | [[reference/prefabs/ancient-trees]]；[生成](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L30-L34) |
| 关联 Prefab：`ancienttree_<type>_sapling_item` | 幼苗阶段挖起后的返还物（不是本页物品） | 主模拟生成 | [[reference/prefabs/ancient-trees]]；[分叉](../../../raw/current/scripts/prefabs/ancienttrees.lua#L115-L137) |
| 资源：anim／放置预览 | `anim/ancienttree_seed.zip`，bank／build 同名，`idle`／`idle_planted` | 只声明，不验证包内符号 | [资产](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L7-L11)、[预览](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L131-L131) |

## 常见陷阱与限制

- **以为种下时才随机树种**：`type` 与 `_plantdata` 在构造时（非 `POPULATING`）就写入并随存档保存，`OnDeploy` 只在**为 nil** 时兜底重摇，正常路径不会重摇（[构造期赋值](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L109-L112)、[部署兜底](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L21-L28)）。
- **以为布景种子的字段会被读档补上**：布景／世界生成期造种子时 `POPULATING` 为真（旧档重建期也在其中），赋值被跳过，存档写的就是 nil，`OnLoad` 只能回填「存档里本来就有值」的种子；这类种子要到部署时才在 `OnDeploy` 兜底摇一次（[作用域](../../../raw/current/scripts/gamelogic.lua#L358-L360)、[读档](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L61-L73)、[兜底](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L21-L28)）。
- **把默认部署模式当成「任意地皮都行」**：`DEPLOYMODE.DEFAULT` 只是跳过了 `CanPlantAtPoint`（不要求可种植地皮），仍会过部署者条件（骑乘／手持浮具）、可通行与平台半径偏置、禁建边界与间距；「鼠标所指标签」只在**有鼠标目标**时才查（客户端预览），服务端 `Deploy` 传 nil、不查这层；地块是否合格另由树苗门禁判——种子阶段地块或季节满足其一即继续，两者都不满足才停表，幼苗阶段两者都必须满足（[门禁链](../../../raw/current/scripts/components/deployable.lua#L89-L117)、[Deploy 传 nil](../../../raw/current/scripts/components/deployable.lua#L132-L139)、[地图判定](../../../raw/current/scripts/components/map.lua#L316-L321)、[树苗门禁](../../../raw/current/scripts/prefabs/ancienttrees.lua#L169-L189)）。
- **以为种错地块一定长不出来**：种子阶段「地块或季节满足一个就继续」，只有进入幼苗阶段才要求两者同时满足（[判据](../../../raw/current/scripts/prefabs/ancienttrees.lua#L169-L189)）。
- **给种子找 `SETTRAP`／`SETMINE` 掉落分支**：带 `deployable` 的物品在 `DROP.strfn` 里整段短路返回 nil，这类分支对它不成立（[分支](../../../raw/current/scripts/actions.lua#L1193-L1206)）。
- **按叠数计算消耗**：种子没有 `stackable`，`OnDeploy` 末尾直接 `inst:Remove()`；挖起后再种的苗物品同样没有——`SaplingItemFn` 从未 `AddComponent("stackable")`，蜡封苗物品那条也被注释掉，所以 `Sapling_OnDeploy` 里的 `stackable:Get()` 分支对本族是死代码，恒走 `inst:Remove()`（[种子部署](../../../raw/current/scripts/prefabs/ancienttree_seed.lua#L34-L38)、[苗部署](../../../raw/current/scripts/prefabs/ancienttrees.lua#L151-L155)、[苗工厂](../../../raw/current/scripts/prefabs/ancienttrees.lua#L620-L663)、[蜡封苗](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L504-L506)）。
- **以为挖苗总返苗物品**：`stage <= 1`（还在种子阶段）挖回的是**惊喜种子**，只有 `stage >= 2` 才返 `ancienttree_<type>_sapling_item`（[分叉](../../../raw/current/scripts/prefabs/ancienttrees.lua#L115-L137)）。
- **中文名套用**：「惊喜种子」是官方名（Surprising Seed），不是「远古树种子」；放置器无译名（[NAMES](../../../raw/current/scripts/languages/chinese_s.po#L341379-L341387)）。

## 验证记录

- 源码审阅：2026-11-18，steam-buildid:26474873（与 `raw/current/BUILD.txt` 一致）。逐行读过 `ancienttree_seed.lua`（131 行），并核对 `ancienttrees.lua` 的树苗阶段表与挖起分支、`ancienttree_defs.lua` 的 `TREE_DEFS`／`PLANT_DATA`、`gamelogic.lua` 的 `POPULATING` 作用域，以及 deployable／growable／pickable、prefabutil、actions、containers、messagebottletreasures、messagebottlemanager、piratespawner、`scenarios/sunkenchest_oceanmonument`、chestfunctions、`map/static_layouts/oceanmonument`、util、tuning、entityscript 与 `chinese_s.po` 的对应行。
- 名称核验：`STRINGS.NAMES.ANCIENTTREE_SEED`＝惊喜种子、`ANCIENTTREE_SEED_PLANTED`＝种下的惊喜种子；`ancienttree_seed_placer` 无独立译名，也不是可显示实体。
- 未覆盖项：未实测 `TryLuckRoll` 的实际出货手感（本页只记基础概率公式与 `CommonChanceLuckAdditive(0.1)` 的加法形式）；未核对种子袋以外的容器过滤；未验证 `anim/ancienttree_seed.zip` 内的 `idle_planted` 是否同时供树苗与放置器复用。
- 游戏运行：未运行；两段计时基值的实际等待、跨季暂停的手感为源码推导。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/ancient-trees]]、[[reference/prefabs/ancient-fruit]]
- [[reference/components/deployable]]、[[reference/components/growable]]、[[reference/components/pickable]]
- [[reference/prefabs/tree-seeds]]、[[reference/prefabs/special-tree-planting]]

返回 [[index/reference/prefabs/special-planting-remedies-index|特殊种植、药剂与角色制品（暂行索引）]]
