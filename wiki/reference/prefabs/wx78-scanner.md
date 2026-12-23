---
title: "生物扫描分析仪（wx78_scanner 族）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "WX-78 的生物扫描分析仪，覆盖库存物、工作实体、待收获态、放置预览和扫描束五个注册。近距提示与工作扫描各自筛选目标，扫描数据在成功动画中按实际扣取量掉落。收获时有配方才尝试教学，教学成功会移除待收获实体，回调随后仍尝试生成库存扫描仪。"
aliases: ["wx78_scanner", "wx78_scanner_item", "wx78_scanner_succeeded", "wx78_scanner_item_placer", "生物扫描分析仪", "Bio Scanalyzer", "WX-78 扫描仪", "扫描仪", "扫描锥", "wx78_scanner_catcoon", "wx78_scanner_catcoon_item", "wx78_scanner_succeeded_catcoon", "wx78_scanner_fancy", "wx78_scanner_fancy_item", "wx78_scanner_succeeded_fancy", "wx78_scanner_gothic", "wx78_scanner_gothic_item", "wx78_scanner_succeeded_gothic", "wx78_scanner_jewelbox", "wx78_scanner_jewelbox_item", "wx78_scanner_succeeded_jewelbox", "wx78_scanner_junky", "wx78_scanner_junky_item", "wx78_scanner_succeeded_junky"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_scanner.lua", "wx78_moduledefs.lua", "prefabs/winona_holoitems.lua", "actions.lua", "languages/chinese_s.po", "components/teacher.lua", "stategraphs/SGwx78_scanner.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "recipes.lua", "widgets/redux/craftingmenu_skinselector.lua", "item_blacklist.lua", "skinsutils.lua", "components/builder.lua", "prefabs/wx78.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 生物扫描分析仪（wx78_scanner 族）

## 快速判断

- 职责与适用：生物扫描分析仪可从库存物部署为跟随宿主的工作实体。扫描成功后先记录待教配方与扫描 ID，在成功动画第 21 帧调用 `SpawnData()`，随后进入待收获态。收获时可尝试解锁配方和恢复库存扫描仪。[注册清单](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1221-L1225)、[成功帧](../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L200-L222)、[收获](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1038)
- 优先使用：查近距提示与工作扫描两条选目标路径、扫描判定与死亡分支看[扫描流程](#扫描流程)；查 FX 清理顺序看[扫描 FX 与锥体归属](#扫描-fx-与锥体归属)；查扫描目标→模块配方映射看 [[reference/prefabs/wx78-modules]] 的"定义表接口与扫描数据"（两页共用同一份 `wx78_moduledefs` 数据）。
- 重要副作用：`SpawnData` 在宿主及其 `dataanalyzer` 存在且已记录扫描 ID 时扣取数据，扣取量大于 0 才掉落 `scandata`。收获时有配方才尝试 `Teach`，成功教学会先移除待收获实体，收获回调随后仍尝试生成库存扫描仪。逐帧失败分支先停止扫描 FX，再调用 `OnScanFailed`。[数据](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L736-L755)、[教学](../../../raw/current/scripts/components/teacher.lua#L10-L26)、[回收](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1038)、[失败](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L420-L445)
- 修改边界：本页写五个注册的构造与宿主侧扫描顺序。打在目标身上的扫描束 `wx78_scanner_fx` 与照明光柱 `wx78_lightbeam` 已归 [[reference/prefabs/wx78_big_spark]]，本页只核归属不展开；技能树与 SG/Brain 内部不逐状态展开。`recipescanner` 组件不在本族，见[勘误](#常见陷阱与限制)。[FX 页](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1191-L1214)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wx78_scanner_item` | `itemfn()`：库存物可部署形态，服务端 `inspectable`／`inventoryitem`／`entitytracker`／`updatelooper`／`deployable` | 可放置；`item_prefabs` 声明部署产物。[组件段](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L323-L340)、[注册](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1221) |
| `wx78_scanner_item_placer` | `MakePlacer("wx78_scanner_item_placer", …)`，`placer_postinit_fn` 隐藏上下灯 | 放置预览，不是工作实体。[预览](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1216-L1222) |
| `wx78_scanner`（工作实体） | `scannerfn()`：`SetStateGraph("SGwx78_scanner")`＋`SetBrain(brain)`，服务端 `maprevealable`／`entitytracker`／`follower`／`inspectable`／`locomotor`／`timer`／`activatable`／`cattoy`／`updatelooper`，末了 `StartTimer("startproximityscan", 0)` | 跟随宿主、带 SG/Brain、近距扫描主体。[组件段](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L917-L954)、[SG/Brain](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L996-L1006) |
| `wx78_scanner_succeeded` | `scannersucceededfn()`：`inspectable`／`teacher`（`onteach=OnTeach`）／`harvestable`／`timer` | 有待教配方时尝试教学，教学成功会移除待收获实体。收获回调仍尝试生成 `wx78_scanner_item`，生成成功才 `GiveItem` 并执行回调自身的 `Remove()`。超时未收获会转回库存物形态。[组件](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1144-L1158)、[教学](../../../raw/current/scripts/components/teacher.lua#L21-L26)、[收获](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1038)、[超时](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1090-L1102) |
| `wx78_scanner_fx` | `scanfx_fn()`：bank `scanner`／build `wx_scanner`，动画 `scan_fx_pre`→`scan_fx_loop`，`FX` 标签、`LAYER_BACKGROUND`，服务端暴露 `goAway` | 打在目标身上的扫描束；归属 FX 页 [[reference/prefabs/wx78_big_spark]]。[工厂](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1191-L1214) |

简中名按 `chinese_s.po` 精确键核验：`STRINGS.NAMES.WX78_SCANNER` 与 `STRINGS.NAMES.WX78_SCANNER_ITEM` 均为"生物扫描分析仪"（Bio Scanalyzer）。[扫描仪 po](../../../raw/current/scripts/languages/chinese_s.po#L355570-L355577)

### 扫描仪皮肤与形态转换

| 简中名 | 库存皮肤（`wx78_scanner_item`） | 工作皮肤（`wx78_scanner`） | 待收获皮肤（`wx78_scanner_succeeded`） |
|---|---|---|---|
| 浣猫分析仪 | `wx78_scanner_catcoon_item` | `wx78_scanner_catcoon` | `wx78_scanner_succeeded_catcoon` |
| 浮夸扫描分析仪 | `wx78_scanner_fancy_item` | `wx78_scanner_fancy` | `wx78_scanner_succeeded_fancy` |
| 忧郁扫描分析仪 | `wx78_scanner_gothic_item` | `wx78_scanner_gothic` | `wx78_scanner_succeeded_gothic` |
| 奢华扫描分析仪 | `wx78_scanner_jewelbox_item` | `wx78_scanner_jewelbox` | `wx78_scanner_succeeded_jewelbox` |
| 实用扫描分析仪 | `wx78_scanner_junky_item` | `wx78_scanner_junky` | `wx78_scanner_succeeded_junky` |

十五项各有注册及对应宿主分表。库存和待收获态用同款工作皮肤的 build，`AddSkinLinkInput` 也配回该工作皮肤；工作态的 `granted_items` 列待收获皮肤。库存和待收获十项在藏品显示黑名单。配方产物为库存态 `wx78_scanner_item`，其 `builder_tag="upgrademoduleowner"` 要求常规制作者有该标签，WX-78 在构造时带此标签。选择制作皮肤时查库存态的 `PREFAB_SKINS` 与拥有状态。待收获态另由 `can_harvest` 检查操作者的同名组件。[库存与工作注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21584-L21702) · [待收获注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21704-L21761) · [三组宿主表](../../../raw/current/scripts/prefabskins.lua#L3001-L3024) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L415005-L415077) · [配对输入](../../../raw/current/scripts/skins_defs_data.lua#L5130-L5139) · [藏品条目](../../../raw/current/scripts/item_blacklist.lua#L384-L393) · [显示判定](../../../raw/current/scripts/skinsutils.lua#L1453-L1460) · [库存物配方](../../../raw/current/scripts/recipes.lua#L750) · [制作皮肤选择](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) · [制作入口](../../../raw/current/scripts/components/builder.lua#L1045-L1054) · [已知配方标签检查](../../../raw/current/scripts/components/builder.lua#L870-L874) · [学习配方标签检查](../../../raw/current/scripts/components/builder.lua#L954-L962) · [WX-78 标签](../../../raw/current/scripts/prefabs/wx78.lua#L691-L696) · [待收获态门禁](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1040-L1051)

三形态共用应用与清除函数，应用时把工作 build 存为 `linked_skinname`。库存部署时带 `linked_skinname` 与 `skin_id` 生成工作态、设置跟随部署者。成功动画结束后转 `turn_off`，关机动画结束才带同一对参数生成待收获态。关机动画的 `changetoitem` 分支、收获返还或待收获超时落地亦传这对参数。[公共回调](../../../raw/current/scripts/prefabskin.lua#L1127-L1146) · [部署与跟随](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L222-L235) · [成功切换条件](../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L199-L223) · [关机转换](../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L133-L157) · [收获返还](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1038) · [超时返还](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1090-L1102)

有库存组件时以工作 build 拼 `_item` 图；有持有者的近距提示再闪切 `_item_on`。浣猫款在库存和工作注册中配置 `locked_on` 与 `deactivate` 两个声音，应用回调在主模拟按当前皮肤读表，工作实体的锁定与关机代码实际读取这两项。[库存提示图](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L239-L255) · [浣猫声音配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21584-L21606) · [音效读表](../../../raw/current/scripts/prefabskin.lua#L20-L41) · [锁定](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L457-L459) · [关机](../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L111-L114)

## 扫描流程

`proximityscan`（库存形态与工作实体都挂）只是**近距提示路径**：宿主存在、有 `upgrademoduleowner` 且 `health` 未死时，以 `TUNING.WX78_SCANNER_DISTANCES` 最后一档 `maxdist + 5` 搜索，候选需命中 `SCAN_CAN`（animal/character/largecreature/monster/smallcreature/firefly/cage/trap/wagstaff_machine 等）且不命中 `SCAN_CANT`（DECOR/FX/INLIMBO/NOCLICK）；宿主有 builder 时只挑"尚未学会配方"的目标。命中后只发提示音并把目标记入 `currentscanlock`（供提示），不扣数据、也不把它锁成扫描目标；`recipename` 字段可为函数，由 `FunctionOrValue(scandata.recipename, owner)` 按 owner 求值。[搜索与提示](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L102-L174)

工作实体的**工作扫描**是另一条选目标路径：`TryFindTarget` 先要求 owner 存在且 `IsInRangeOfPlayer()`，再以独立半径 `TUNING.WX78_SCANNER_RANGE`（与上面的 `maxdist+5` 不同）和同样的 SCAN_CAN/CANT 找候选，并分成两份列表。普通列表 `potential_scans` 只保留有数据（`dataanalyzer:GetData(thing) > 0`）且有配方名的候选，配方已学也无妨；无数据或无配方名的会从这份列表移除。另一份 `blueprintable_things` 收的是 owner 有 builder、候选有配方名且该配方尚未学会的目标——这一支不检查数据余量，所以无数据但配方未学的候选也能进来；只要它非空就整体替换普通列表并优先扫这些目标。只有它没有候选、普通列表也被清空且确实遇到过无数据目标时才发"没有数据"提示。因此"没数据的候选一概被剔除"不成立：无数据但配方未学的目标可经 `blueprintable_things` 被优先选中；"已会配方"本身也不取消资格，只要有数据余量就留在普通列表可扫。[工作选目标](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L478-L548)

工作扫描经 `TryFindTarget` 命中目标后，`OnTargetFound` 锁定 `_showringfx = SCANNING`、`TrackEntity("scantarget")`、`ListenForEvent("onremove", _OnScanTargetRemoved, target)`，把 `OnUpdateScanCheck` 挂进 `updatelooper` 并按帧累计 `_scantime`（同时移除 proximityscan 的更新函数）。[锁定](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L457-L476)

`OnUpdateScanCheck` 每帧判定，失败条件与顺序如下（这是本页最高风险断言）：

1. 取 `target = entitytracker:GetEntity("scantarget")` 与 `owner = follower:GetLeader()`，算 `ent_scandata = GetCreatureScanData(target)`、`recipename = GetCreatureRecipeScan(...)`。[取数](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L420-L424)
2. 若 `owner == nil`、`target:IsValid()` 为假、带 `INLIMBO`/`NOCLICK`、`health:IsDead()` 为真，或 `dataanalyzer:GetData(target) <= 0` 且（无数据／无配方／已会配方）——先 `inst:StopScanFX()`，**再** `inst:OnScanFailed()`。"已会配方"单独不触发失败：必须数据也耗尽（`<= 0`）且配方条件命中才走这里。[失败分支](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L425-L434)
3. 若 `can_scan_target(inst)`：`_scantime += dt`，`StartScanFX(target)`；超过目标时长（`epic` 用专用 TUNING，否则用普通值）则 `OnSuccessfulScan()` 后 `StopScanFX()`。[成功分支](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L435-L445)
4. 否则仅 `StopScanFX()`，不累加 `_scantime`——`can_scan_target` 同时要求目标在 `GetScannerScanDistance()` 内、状态机不带 `noattack`（或带 `canwxscan`），距离／目标状态门禁只是暂停积累，不直接判失败。[中间态与门禁](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L398-L413)、[暂停](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L447-L447)

`OnScanFailed` 调 `StopAllScanning("fail")` 再 `StartProximityScan(inst)` 回到近距扫描；目标被删除时 `_OnScanTargetRemoved` 也直接走 `OnScanFailed`。`StopAllScanning` 收尾（含 `StopTimer`、`_showringfx` 置失败/成功态、隐藏灯）末了再 `StopScanFX()`。[失败收尾](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L452-L455)、[删除回调](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L986-L989)、[总收尾](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L610-L621)

成功态 `OnSuccessfulScan` 先记录 `_module_recipe_to_teach` 与 `_scanned_id`，移除 `onremove` 监听并 `ForgetEntity`，再 `StopAllScanning("succeed")`；数据扣取是在记录**之后**才于成功动画第 21 帧尝试 `SpawnData()`，。有宿主、`dataanalyzer` 和扫描 ID 才尝试扣取，扣取量大于 0 时才生成 `scandata`，与教学无关。工作实体经 `scan_success`→`turn_off` 的 `changetosuccess` 分支生成 `wx78_scanner_succeeded`；玩家用 `harvestable` 收获时，`can_harvest` 先要求操作者有 `upgrademoduleowner`，且仅当操作者带 `skilltreeupdater` 时才对 `_module_recipe == "wx78_drone_zap_remote"` 追加 `wx78_zapdrone_1` 技能门禁；`on_harvested` 要求 `picker` 有 `inventory`，仅当 `_module_recipe` 非空才 `SetRecipe`／`Teach(picker)`。`Teach` 解锁成功后先调用 `self.inst:Remove()`。收获回调不检查教学返回值，接着尝试生成 `wx78_scanner_item`，生成成功才调用 `GiveItem` 与该回调自身的 `inst:Remove()`；未在超时前收获则 `on_succeeded_timeout` 清空配方并退回 `wx78_scanner_item`。[成功](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L574-L592)、[数据扣取](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L736-L755)、[成功动画帧](../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L200-L222)、[收获门禁与返还](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1052)、[超时](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1090-L1102)、[teacher](../../../raw/current/scripts/components/teacher.lua#L10-L26)

## 扫描 FX 与锥体归属

| 对象 | 谁生成、挂到哪 | 清理方式 | 归属 |
|---|---|---|---|
| `wx78_scanner_fx`（扫描束） | `StartScanFX` 中 `SpawnPrefab("wx78_scanner_fx")` 后 `target:AddChild(inst.scan_fx)`，按目标物理半径缩放 | `StopScanFX` 调 `scan_fx:goAway()` 并置 nil、`KillSound("telemetry_lp")`；`OnRemove` 也调 `StopScanFX` | FX 自身负责渐隐；**不属于本页展开**，归 [[reference/prefabs/wx78_big_spark]]。[生成](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L554-L564)、[停止](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L566-L572)、[OnRemove](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L841-L843) |
| `prox_range`（扫描锥/环） | 本体 `CreateRingFX(inst)` 生成，`SCANNING` 时 `inst:AddChild(inst.prox_range)`，播 `scan_pre`→`scan_loop` | `NONE` 时 `prox_range:Remove()`；`FAILED/SUCCESS` 时新建环播 `scan_fail`/`scan_success`、`ListenForEvent("animover", Remove)`，旧环先 `Remove()` | 由 scanner 本体的 `OnShowRingFXDirty` 管理，**归本页**。[环工厂](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L65-L65)、[四态处理](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L626-L667) |
| `wx78_lightbeam`（照明光柱） | 由 `wx78_moduledefs` 的 light 模块 `light_skill_update` 生成并 `AttachToOwner` | 模块停用时 `Remove()` | 归 light 模块／[[reference/prefabs/wx78_big_spark]]，本页只核归属。[生成点](../../../raw/current/scripts/wx78_moduledefs.lua#L793-L805) |

死亡分支的两个易错点：其一，目标是"被扫描的生物"，检测到 `health:IsDead()` 只触发 `StopScanFX`＋`OnScanFailed`，**不调用目标的 `Remove()`**；其二，`StartScanFX` 用 `AddChild` 把 FX 挂到目标，清理走 FX 自身的 `goAway()`，不能写成先级联删 FX 再对已删对象调 `goAway`，也不能把死亡写成"目标替换成 Remove"。[失败分支](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L425-L434)、[FX 生成与停止](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L554-L572)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 数据：`scandata_definitions` | 扫描目标反查模块配方：`module` 拼 `wx78module_<module>`，`recipename` 存在则覆盖（可为按 owner 求值的函数） | 定义在 module 族页的接口；本页只读 | [[reference/prefabs/wx78-modules]]；[拼装](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L104-L110)、[定义](../../../raw/current/scripts/wx78_moduledefs.lua#L12-L18) |
| 组件：`entitytracker`／`follower`／`updatelooper`／`timer` | 跟踪目标、跟随宿主、按帧扫描与计时 | 工作实体服务端；库存形态也挂 tracker/looper | [工作实体](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L921-L954) |
| 组件：`teacher`／`harvestable` | 成功态教授配方、可收获并自毁 | 仅 `wx78_scanner_succeeded` | [组件段](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1144-L1158) |
| 组件：`dataanalyzer`／`builder`（宿主侧） | 读目标数据量、判断配方是否已会 | 在宿主上，不在扫描仪本体 | [判定](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L424-L431) |
| SG／Brain：`SGwx78_scanner`＋brain | 工作实体安装并运行状态/行为 | 仅 `wx78_scanner` | [安装](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L996-L997) |
| 关联 Prefab：`wx78_scanner_fx` | 打在目标身上的扫描束，AddChild 到目标、goAway 清理 | 归 FX 页，本页不展开 | [[reference/prefabs/wx78_big_spark]]；[生成](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L558-L559) |
| 资源：bank `scanner`／build `wx_scanner` | 工作实体与扫描束共用动画资源；预览隐藏上下灯 | 原版资源，不分发 | [资源使用](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1198-L1201) |

## 常见陷阱与限制

- **目标死亡时的清理顺序**：必须先 `StopScanFX()` 再 `OnScanFailed()`；`StopScanFX` 只对 FX 调 `goAway()`，不删目标实体，也不级联删 FX 后再调用已删对象的 `goAway`。[失败分支](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L425-L434)、[停止](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L566-L572)
- **本页没有 `recipescanner` 组件**：`wx78_scanner.lua` 全文未挂 `recipescanner`；配方反查由本文件 `GetCreatureRecipeScan`＋module 族定义表完成，有配方时尝试经 `teacher` 教学。`recipescanner` 组件实际宿主是 `prefabs/winona_holoitems.lua` 的 `recipescanner_master_postinit`，并由 `ACTIONS.TEACH` 读取。[本页拼装](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L104-L110)、[实际宿主](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L253-L254)、[TEACH](../../../raw/current/scripts/actions.lua#L3280-L3281)
- **扫描锥与扫描束不是同一个 FX**：`prox_range` 由本体 `CreateRingFX` 管理并 AddChild 到扫描仪；`wx78_scanner_fx` 才 AddChild 到目标，归 FX 页。[锥体](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L634-L640)、[扫描束](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L558-L559)
- **收获门禁与返还结果**：`can_harvest` 要求操作者有 `upgrademoduleowner`。待教配方为 `wx78_drone_zap_remote` 且操作者有 `skilltreeupdater` 时，还需激活 `wx78_zapdrone_1`。收获回调需要 `picker` 有 `inventory`。有配方才尝试 `Teach`，组件在解锁后移除待收获实体。回调继续尝试生成库存物，生成成功才调用 `GiveItem` 并执行回调自身的 `Remove()`。[收获与门禁](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1023-L1051)、[教师组件](../../../raw/current/scripts/components/teacher.lua#L10-L26)

## 验证记录

- 整页核验基线为 Steam build `26474873`。本次用 `26797476` 定向核验扫描仪三形态的十五项皮肤注册、简中名、库存物制作标签门禁、库存显示、转换及浣猫款声音。
- 源码审阅：build 26474873，核验 `wx78_scanner.lua` 全文（五注册工厂、SCAN_CAN/CANT、GetCreatureRecipeScan、proximityscan 提示路径与 TryFindTarget 工作选目标路径、OnUpdateScanCheck 失败/成功分支、StartScanFX/StopScanFX、OnShowRingFXDirty 四态、SpawnData 数据扣取、can_harvest/on_harvested/超时、scanfx_fn）、`SGwx78_scanner.lua` 的 `scan_success` 第 21 帧 `SpawnData` 与转 `changetosuccess`、`components/teacher.lua` 的 Teach 门禁、`wx78_moduledefs.lua` 的 scandata 接口、`winona_holoitems.lua` 与 `actions.lua` 中 `recipescanner` 的实际宿主；简中名按 `chinese_s.po` 精确键 `WX78_SCANNER`／`WX78_SCANNER_ITEM` 核验。
- 未覆盖项：`SGwx78_scanner` 与 brain 各状态、`can_scan_target` 内部、`wx78_scanner_fx`／`wx78_lightbeam` 的 FX 内部（按归属只核注册）、技能树/无人机链（`wx78_drone_zap_remote` 控制器归 [[reference/prefabs/character-gear-extra]]）、23 条模块的逐项增益未复核。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[reference/prefabs/wx78-modules|WX-78 模块族]]、[[index/reference/prefabs/index|Prefab 索引]]。
