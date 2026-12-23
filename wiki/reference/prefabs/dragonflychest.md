---
title: "龙鳞宝箱（dragonflychest）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "十二格防火建筑容器。弹性空间制造器解除每格堆叠上限并切换宝箱外观。升级后的锤拆与解构分别处理超量物品，坍塌堆可翻找或重建。"
aliases: ["dragonflychest", "dragonflychest_placer", "collapsed_dragonflychest", "龙鳞宝箱", "龙鳞箱", "龙鳞宝箱无限堆叠", "龙鳞宝箱坍塌", "损坏的箱子", "龙鳞宝箱重建", "dragonflychest_fantasy", "dragonflychest_kraken", "dragonflychest_upgraded_fantasy", "dragonflychest_upgraded_kraken", "猛兽箱子", "利维坦箱子", "大型猛兽箱子", "大型利维坦箱子"]
tags: [prefab, building, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/dragonfly_chest.lua", "prefabs/collapsedchest.lua", "prefabs/chestupgrade_stacksize.lua", "prefabs/staff_common.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabutil.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "components/inventoryitem.lua", "components/workable.lua", "components/upgradeable.lua", "components/lootdropper.lua", "components/constructionsite.lua", "components/pickable.lua", "widgets/containerwidget.lua", "standardcomponents.lua", "entityscript.lua", "actions.lua", "tuning.lua", "recipes.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙鳞宝箱（dragonflychest）

## 快速判断

- 职责与适用。龙鳞宝箱是三乘四的储藏建筑，使用通用箱柜准入。原版工厂跳过燃烧组件，在主模拟挂上 CHEST 类型的升级接收端。[主模拟](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L239-L268)、[布局](../../../raw/current/scripts/containers.lua#L95-L114)、[绑定](../../../raw/current/scripts/containers.lua#L1254-L1257)
- 优先使用。查龙鳞宝箱如何接入无限堆叠，见[升级与读档](#升级与读档)；查升级件获取和动作门禁，见[[reference/prefabs/chestupgrade-stacksize#使用链|弹性空间制造器]]。
- 重要副作用。升级箱每次受锤击先逐槽卸货，锤完再按余货与落点决定是否成堆。若余货达到门槛但落点不可通行，锤完额外卸最多 15 个常规堆单位，最后仍在箱内的货物随箱移除。绿杖另走[解构回调](#锤拆与解构)。
- 修改边界。主模拟控制堆叠、掉落和坍塌，界面用 Replica 读取升级标志。坍塌堆由另一工厂创建，重建时将藏在堆中的箱实例放回场景。[同步](../../../raw/current/scripts/components/container_replica.lua#L301-L313)、[界面](../../../raw/current/scripts/widgets/containerwidget.lua#L29-L44)、[复原](../../../raw/current/scripts/prefabs/collapsedchest.lua#L54-L80)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `dragonflychest` | `prefabs/dragonfly_chest.lua` 的 `fn` 创建联网箱体，配置动画、小地图和雪层。客户端在 `SetPristine` 后返回，主模拟再接组件和事件。 | 简中“龙鳞宝箱”，默认动画 bank／build 为 `dragonfly_chest`。配方要求 `TECH.SCIENCE_TWO`，用 1 鳞片、4 木板、10 金块。[注册](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L273-L274)、[构造](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L210-L268)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L344955-L344957)、[配方](../../../raw/current/scripts/recipes.lua#L561) |
| `dragonflychest_placer` | 同文件 `MakePlacer` 返回非联网放置预览。 | 配方调用该注册，动画为普通形态的闭箱。[预览注册](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L274)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L32) |
| `collapsed_dragonflychest` | `prefabs/collapsedchest.lua` 的 `MakeCollapsedChest` 按指定的升级版 bank／build 构造独立堆实体，主模拟接施工、翻找、下沉与存读档。 | 由超堆坍塌分支生成，自身可承接重建施工。名称 override 取 `COLLAPSEDCHEST`，简中“损坏的箱子”。[独立注册](../../../raw/current/scripts/prefabs/collapsedchest.lua#L180-L184)、[堆工厂](../../../raw/current/scripts/prefabs/collapsedchest.lua#L124-L175)、[实际生成](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L50-L55)、[名称路径](../../../raw/current/scripts/entityscript.lua#L687-L692)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L344350-L344352) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 生效条件 | Wiki／源码入口 |
|---|---|---|---|
| `container`／Replica | `WidgetSetup("dragonflychest")` 复用 `shadowchester` 的十二格布局，无专属物品测试。开关播放箱体自身的动画与声音。 | 服务端与 Replica 共用定义，普通箱柜准入仍经容器校验。 | [[reference/components/container#新容器的客户端布局]]；[箱体绑定](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L241-L248)、[开关回调](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L58-L66)、[布局](../../../raw/current/scripts/containers.lua#L95-L114)、[覆盖项](../../../raw/current/scripts/containers.lua#L1254-L1257)、[通用准入](../../../raw/current/scripts/components/container.lua#L269-L295) |
| `inspectable`、`upgradeable` | 工厂以 `UPGRADETYPES.CHEST` 接入升级。首次升级设无限堆叠与检视状态 `UPGRADED_STACKSIZE`。 | 主模拟，物品升级与读档都调用宿主升级逻辑。 | [[reference/prefabs/chestupgrade-stacksize#升级效果|升级件]]；[接线](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L264-L268)、[检视与升级](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L136-L157) |
| `lootdropper`、`workable` | 设置 HAMMER 工作量 2，升级时改接工作回调和完成回调。 | 主模拟，绿杖走单独的 `ondeconstructstructure` 事件。 | [挂载与事件](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L250-L258)、[升级改接](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L171-L178) |
| `lunarhailbuildup`、`hauntable` | 雪层 helper 安装月雹积累。作祟 helper 注册返回 `false` 的空回调，不掉物也不锤击。 | 主模拟，月雹依赖 Network。 | [[reference/components/lunarhailbuildup#让建筑参与月雹堆积与清理]]；[调用](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L260-L262)、[雪层](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[月雹添加](../../../raw/current/scripts/standardcomponents.lua#L895-L899)、[空回调](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1368-L1372) |
| 升级皮肤与 FX | 两套皮肤各有普通和加高 build，具体名称和选择条件见[升级与读档](#升级与读档)。道具升级生成 `chestupgrade_stacksize_taller_fx`。 | 物品升级生成特效后延时换装，读档直接换装。 | [[reference/prefabs/junk_break_fx#注册与构造|改造特效]]；[升级时序](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L140-L169) |
| 坍塌堆的 `inspectable`、`constructionsite`、`pickable`、`hauntable` | 独立堆实体挂检视、重建施工与翻找，并设微量作祟值；辅助加入小档月雹。施工使用 `construction_rebuild_container`。 | 主模拟，堆保存被隐藏的龙鳞宝箱，见[坍塌后如何找回箱子](#坍塌后如何找回箱子)。 | [[reference/components/constructionsite#关键接口]]；[堆实体挂载](../../../raw/current/scripts/prefabs/collapsedchest.lua#L154-L175)、[联系原箱](../../../raw/current/scripts/prefabs/collapsedchest.lua#L54-L61) |

## 升级与读档

第一次道具升级将 `numupgrades` 加至 1，消费升级件并执行 `OnUpgrade`。龙鳞宝箱关闭所有打开者，给已有和以后放入的堆叠物启用无上限堆叠，槽位数仍由十二格布局决定。Replica 的标志用于选择升级版界面资源。箱体的道具升级先生成长高 FX，6 帧后换外观；加载升级计数再执行回调时直接换外观。最后清除 CHEST 升级类型，追加固定掉落，改接锤击与复原回调。[组件升级](../../../raw/current/scripts/components/upgradeable.lua#L75-L105)、[宿主回调](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L136-L185)、[容器已有槽](../../../raw/current/scripts/components/container.lua#L1573-L1585)、[新物品入槽](../../../raw/current/scripts/components/container.lua#L542-L547)、[界面资源选择](../../../raw/current/scripts/widgets/containerwidget.lua#L29-L44)

“猛兽箱子” `dragonflychest_fantasy` 对应“大型猛兽箱子” `dragonflychest_upgraded_fantasy`，“利维坦箱子” `dragonflychest_kraken` 对应“大型利维坦箱子” `dragonflychest_upgraded_kraken`。四个皮肤条目的 `base_prefab` 均为 `dragonflychest`，登记在同一宿主皮肤表。升级键也列入制作选择过滤表，放置预览用普通形态。[四个定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4337-L4379)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L696-L702)、[升级键过滤](../../../raw/current/scripts/prefabskins.lua#L3054-L3056)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L398850-L398867)

原版升级将当前皮肤 build 的前缀改为 `dragonflychest_upgraded_`，同时切换动画 bank。此后主模拟换皮或清除皮肤都根据 `_chestupgrade_stacksize` 选用普通或升级 build。箱体开关、建成及恢复继续使用宿主回调的固定音效。[升级外观](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L140-L157)、[换皮与清除](../../../raw/current/scripts/prefabskin.lua#L1561-L1584)、[开关](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L58-L66)、[建成与恢复](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L124-L134)

## 锤拆与解构

未升级箱体在锤击工作回调卸货并关箱。升级后的工作回调改用 `DropEverything(nil, true)`，在每个有货且可卸的槽位掉一叠，超量堆则按常规上限切一块，余下的继续保存在槽内。最后一锤也先执行工作回调，再进入完成回调。因此坍塌使用的是最后一锤卸货后的数量，折算为各剩余堆叠物的 `ceil(实际数量 / 原堆叠上限)` 之和。[普通和升级回调](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L68-L86)、[升级卸货](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L115-L122)、[工作顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[逐槽卸货](../../../raw/current/scripts/components/container.lua#L182-L205)、[拆块](../../../raw/current/scripts/components/container.lua#L1019-L1037)、[折算](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L19-L35)

| 入口 | 条件与结果 |
|---|---|
| 锤完，余货折算少于 15 组 | 卸掉剩余物品，走锤拆结算。生成木材质音效的 `collapse_small` 后移除箱体。[完成分支](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L88-L113)、[默认拆除](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L68-L77) |
| 锤完，至少 15 组，箱体落点可通行 | 再卸最多 6 组。仍有余货才生成 `collapsed_dragonflychest`，并将同一箱体移入堆内。锤拆返料仍落地。[门禁](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L88-L95)、[成堆与返料](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L37-L56)、[数量配置](../../../raw/current/scripts/tuning.lua#L8206-L8207) |
| 锤完，前置卸货后至少剩 15 组，箱体落点不可通行 | 最后一锤已先逐槽卸货。完成回调结算锤拆返料，从余货额外卸最多 15 个常规堆单位，随后移除箱体。此时仍在箱内的货物随箱移除。容器移除时关箱，未卸物品仍是箱体的子实体。[不可通行分支](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L98-L104)、[限额卸货](../../../raw/current/scripts/components/container.lua#L207-L218)、[移除容器](../../../raw/current/scripts/components/container.lua#L1086-L1087)、[物品入箱](../../../raw/current/scripts/components/inventoryitem.lua#L348-L353)、[移除子实体](../../../raw/current/scripts/entityscript.lua#L1787-L1791) |
| 绿杖解构 | 通用解构先按自身配方规则返料，再对箱内逐槽卸货并发 `ondeconstructstructure`。箱体收到事件时，若升级且仍有 `lootdropper`，另生 1 启迪碎片。余货达到 15 组即再卸最多 6 组，若仍有余货就成堆，并阻止绿杖移除箱体。宿主的事件回调不调用锤拆的地图可通行性判定。[解构返料与卸货](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L682)、[事件及移除门禁](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)、[宿主结算](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L187-L208) |

锤完由 `DropLoot` 统一结算。升级写入的 1 枚启迪碎片和启用的配方返料同进一张掉落表。成堆时锤拆返料发生在 `ConvertToCollapsed(inst, true)`，绿杖成堆传 `false`，由绿杖及其事件各自结算。[升级固定掉落](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L171-L178)、[掉落表合并](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)、[坍塌返料参数](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L37-L48)

## 坍塌后如何找回箱子

堆生成时关闭箱体、重置锤击工作量，并隐藏箱体和禁用锤击。界面翻找走 `PICK`，由 `pickable` 调用堆的翻找回调。回调从现有非空槽随机选一个，尝试把一叠交给翻找者的物品栏，翻找者没有物品栏时由槽位卸货。超量堆每次按原上限切一叠。取空就退还已投入的施工材料、播木坍塌特效、移除堆。堆下沉另走逐槽卸货加最多 6 组的清理，再退材料并移除。[保存箱体](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L50-L55)、[隐藏与禁用锤击](../../../raw/current/scripts/prefabs/collapsedchest.lua#L54-L61)、[动作](../../../raw/current/scripts/actions.lua#L1925-L1943)、[组件回调](../../../raw/current/scripts/components/pickable.lua#L535-L555)、[翻找和下沉](../../../raw/current/scripts/prefabs/collapsedchest.lua#L7-L52)、[拆块](../../../raw/current/scripts/components/container.lua#L1019-L1037)

重建要求 1 鳞片、4 木板、10 金块、1 启迪碎片。施工组件逐项检查材料完成量。完工时在堆的位置放回当前保存的箱体、重新启用锤击，发 `restoredfromcollapsed` 播重建动画和声音。物品和升级状态由箱体自身保留。跨存档时堆保存子箱记录并在加载时生成该记录，然后重新藏入堆中。[施工计划](../../../raw/current/scripts/recipes.lua#L1551-L1552)、[完成判定](../../../raw/current/scripts/components/constructionsite.lua#L203-L210)、[放回箱体](../../../raw/current/scripts/prefabs/collapsedchest.lua#L69-L80)、[重建表现](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L124-L128)、[存读档](../../../raw/current/scripts/prefabs/collapsedchest.lua#L93-L115)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。AddHauntableDropItemOrWork 设置小冷却并覆盖原回调。空回调返回假，不掉物也不推进拆除。仅静态核对，未实机测试。
- `dst_build` 记录 Steam build `26474873` 的整页核验基线，覆盖主体、预览与坍塌堆、容器准入、升级、余货、两条返料链、翻找与施工。Steam build `26797476` 定向复核四个皮肤键、名称、升级外观、槽位及音效接线。
- 未运行游戏。未实测皮肤或多人界面、各堆叠物和各地形上的落物位置、跨存档重建过程。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
