---
title: "锡鱼罐（fish_box）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "船与码头上的二十格海产容器，合格活物按腐败组件规则回鲜。拆除时处理罐内生物与船漏。"
aliases: ["fish_box", "fish_box_placer", "锡鱼罐", "鱼箱", "海鱼保鲜", "鱼箱回鲜", "船上存鱼", "拆鱼箱放鱼", "fishbox_nautical", "fishbox_pirate", "银金枪鱼罐", "海盗桶"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fish_box.lua", "prefabutil.lua", "recipes.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "components/preserver.lua", "components/perishable.lua", "components/workable.lua", "standardcomponents.lua", "prefabs/oceanfish.lua", "prefabs/wobster.lua", "brains/oceanfishbrain.lua", "stategraphs/SGoceanfish.lua", "brains/wobsterbrain.lua", "stategraphs/SGwobster.lua", "prefabs/boat.lua", "prefabs/boat_leak.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 锡鱼罐（fish_box）

## 快速判断

- 职责与适用：锡鱼罐是船或码头上的二十格建筑。格子接受带 `smalloceancreature` 标签并通过通用容器检查的物品，例如物品态海鱼。[配方放置](../../../raw/current/scripts/recipes.lua#L620) [格子与过滤](../../../raw/current/scripts/containers.lua#L1290-L1311) [通用检查](../../../raw/current/scripts/components/container.lua#L269-L295)
- 优先使用：活鱼回鲜借鉴主模拟上的 `preserver`。它给箱内正在腐败更新的物品提供 `−1/3` 的基础倍率，后续仍应用物品和环境分支。[接线](../../../raw/current/scripts/prefabs/fish_box.lua#L158-L166) [倍率](../../../raw/current/scripts/tuning.lua#L5175) [更新](../../../raw/current/scripts/components/perishable.lua#L166-L213)
- 重要副作用：拆除完成会移除带 `fish_def` 的槽中物，再从对应世界态名单随机生成最多五只。船上拆除还会向当前平台请求中漏。[拆除完成](../../../raw/current/scripts/prefabs/fish_box.lua#L56-L96)
- 修改边界：收物资格在 `containers.lua`，回鲜判定由物品组件读取直接持有者，拆除释放由锡鱼罐的工作完成回调决定。分别检查三处，尤其是给自定义活物增加标签时。[布局过滤](../../../raw/current/scripts/containers.lua#L1309-L1311) [持有者读取](../../../raw/current/scripts/components/perishable.lua#L157-L164) [锤击接线](../../../raw/current/scripts/prefabs/fish_box.lua#L168-L172)

## 注册与构造

| 注册名 | 工厂与端 | 差异与证据 |
|---|---|---|
| `fish_box` | `fn` 建立联网建筑，设置小地图与 `fish_box` 的 bank／build，初始 `closed`，再由主模拟安装交互组件。大小倍率 1.3 | 配方使用 1 个石砖和 3 根绳子，科技键 `TECH.SEAFARING_ONE`；放置额外要求指定点能查到平台或属于码头。配方最小间距 1.5、实体智能部署半径 0.75。[主体](../../../raw/current/scripts/prefabs/fish_box.lua#L122-L166) [比例](../../../raw/current/scripts/prefabs/fish_box.lua#L16) [配方](../../../raw/current/scripts/recipes.lua#L620) [返回](../../../raw/current/scripts/prefabs/fish_box.lua#L185) |
| `fish_box_placer` | 同厂 `MakePlacer`，用相同箱体外观、`closed` 动画和 1.3 倍比例 | 仅作本地放置预览。[调用](../../../raw/current/scripts/prefabs/fish_box.lua#L185-L186) [helper](../../../raw/current/scripts/prefabutil.lua#L1-L31) |

主体默认名称取 `STRINGS.NAMES.FISH_BOX`，简中为“锡鱼罐”。[名称赋值](../../../raw/current/scripts/entityscript.lua#L840-L843) [译名](../../../raw/current/scripts/languages/chinese_s.po#L345630-L345632)

## 关联机制导航

| 对象 | 接入与生效条件 | Wiki 或源码入口 |
|---|---|---|
| `inspectable`、`container` 与 Replica | 主模拟加载 `fish_box` 布局和过滤，布局也经 Replica 按同名参数建立。开关箱使用宿主动画和音效，关闭时取消水花任务。打开后每隔 3 秒加不足 3 秒的随机量尝试播放水花，仅在当前动画为 `opened` 时插播 | [[reference/components/inspectable]]、[[reference/components/container#新容器的客户端布局]]。[挂载和回调](../../../raw/current/scripts/prefabs/fish_box.lua#L155-L163) [动画任务](../../../raw/current/scripts/prefabs/fish_box.lua#L18-L53) [布局传递](../../../raw/current/scripts/components/container.lua#L86-L97) [Replica](../../../raw/current/scripts/components/container_replica.lua#L232-L239) |
| `preserver`、`perishable` | 罐体用 `preserver` 保存倍率，鱼等物品的 `perishable` 从直接持有者读取配置 | [[reference/components/preserver#关键接口]]、[[reference/components/perishable#关键接口]]。[宿主](../../../raw/current/scripts/prefabs/fish_box.lua#L165-L166) [倍率读写](../../../raw/current/scripts/components/preserver.lua#L8-L13) [消费](../../../raw/current/scripts/components/perishable.lua#L63-L68) |
| `lootdropper`、`workable`、`onsink` | 主模拟挂锤击动作和 2 点初始工作量。受击关箱，完成处理本体掉落、存货和平台事件。沉没事件另经平台与码头判定调用 `Destroy` | [[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]。[回调](../../../raw/current/scripts/prefabs/fish_box.lua#L56-L119) [接线](../../../raw/current/scripts/prefabs/fish_box.lua#L155-L180) |
| `lunarhailbuildup`、`hauntable` | `MakeSnowCovered` 间接安装月雹积累，锡鱼罐取小档工作量与月熠；作祟入口设置小冷却，注册的 `_hauntempty` 返回 `false`，不掉物也不执行工作 | [[reference/components/lunarhailbuildup]]、[[reference/components/hauntable]]。[调用](../../../raw/current/scripts/prefabs/fish_box.lua#L174-L177) [月雹挂载](../../../raw/current/scripts/standardcomponents.lua#L850-L863) [小档](../../../raw/current/scripts/standardcomponents.lua#L909-L913) [空回调](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) [作祟](../../../raw/current/scripts/standardcomponents.lua#L1368-L1372) |
| `collapse_small`、`boat_leak` | 罐本体直接生成金属坍塌特效；漏点由平台事件消费者决定。标准船可创建动态漏点，草筏分支按漏点大小查伤害。漏点实体还核查防漏状态 | [[reference/prefabs/collapse_big#注册与构造]]、[[reference/prefabs/boat#漏水生成与修补接入]]、[[reference/components/boatleak]]。[发起](../../../raw/current/scripts/prefabs/fish_box.lua#L87-L96) [标准与草筏分支](../../../raw/current/scripts/prefabs/boat.lua#L188-L230) [防漏检查](../../../raw/current/scripts/prefabs/boat_leak.lua#L47-L54) |
| 皮肤与外观 | “银金枪鱼罐” `fishbox_nautical` 和“海盗桶” `fishbox_pirate` 的 `base_prefab` 均为带下划线的 `fish_box`。主模拟和带 placer 的实例通过 `fish_box_init_fn` 设外观，罐体的二十格布局及回鲜仍由 `fish_box` 主体接入。 | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5883-L5902) [宿主清单](../../../raw/current/scripts/prefabskins.lua#L883-L887) [初始化](../../../raw/current/scripts/prefabskin.lua#L1590-L1591) [公共入口](../../../raw/current/scripts/prefabskin.lua#L106-L111) [罐体接线](../../../raw/current/scripts/prefabs/fish_box.lua#L158-L166) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L400765-L400772) |

## 典型接入

### 收纳与回鲜

布局是五列四行。`itemtestfn` 只看物品是否带 `smalloceancreature`，一般的可进容器、口袋限制、格位等检查先于该过滤。物品态海鱼和带此标签的陆地活龙虾形态走同一过滤，活龙虾仍需先经过各自的拾取路径。海鱼注册和龙虾拾取详见 [[reference/prefabs/ocean-fish#物品态]] 与 [[reference/prefabs/wobster#捕获与出水投射]]。[布局](../../../raw/current/scripts/containers.lua#L1290-L1311) [通用检查](../../../raw/current/scripts/components/container.lua#L269-L295) [海鱼标签](../../../raw/current/scripts/prefabs/oceanfish.lua#L461-L465) [活龙虾标签和拾取设置](../../../raw/current/scripts/prefabs/wobster.lua#L332-L372)

回鲜发生在物品的 `perishable` 更新时。更新从直接持有者取得倍率，箱给 `−1/3`，随后再应用潮湿、气温及局部／全局倍率分支，最后以 `perishtime` 封顶。对物品态海鱼，工厂置 `ignorewentness` 因而跳过潮湿修正。低于 0 度时通常乘 0.75，带 `frozen` 且未启用 `frozenfiremult` 的物品则取当前倍率与冻结倍率 0 的较小值，保留负倍率，仍能回鲜。环境温度超过 `OVERHEAT_TEMP` 时乘 1.25。在其他倍率均为 1 时，一次 `dt` 秒的更新增加 `dt/3` 秒剩余鲜度。[罐体配置](../../../raw/current/scripts/prefabs/fish_box.lua#L165-L166) [基础倍率](../../../raw/current/scripts/tuning.lua#L5175) [物品更新](../../../raw/current/scripts/components/perishable.lua#L166-L213)、[倍率分支](../../../raw/current/scripts/components/perishable.lua#L60-L154) [环境常量](../../../raw/current/scripts/tuning.lua#L2087-L2098) [海鱼设置](../../../raw/current/scripts/prefabs/oceanfish.lua#L499-L506)

### 拆罐放鱼与沉没

锤击的受击回调关闭容器，箱原本关着时另播受击动画。工作结束后先结算本体掉落，再按格检查。带 `fish_def` 的原物立即移除，每格收集一个 `fish_def.prefab`，其余格走普通掉落。收集结果打乱后最多生成五只，超出的原物也已经移除。生成体出现在罐原来的位置，设置 `leaving = true` 和 `persists = false`。[回调与顺序](../../../raw/current/scripts/prefabs/fish_box.lua#L56-L106) [工作消费](../../../raw/current/scripts/components/workable.lua#L145-L171)

海鱼世界态的 Brain 在允许时读取 `leaving`，走离场行为并发出 `doleave`。SG 在非忙碌且非跳跃时进入 `leave`，动画结束移除实体。[海鱼接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L400-L404) [Brain](../../../raw/current/scripts/brains/oceanfishbrain.lua#L177-L189) [SG 的事件](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L20-L23) [离场](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L95-L105)

两种陆地活龙虾也有 `fish_def`，拆罐抽中时分别生成 `wobster_sheller` 和 `wobster_moonglass`，同样赋 `leaving = true` 和 `persists = false`。两者后续由水中龙虾的 Brain／SG 决定。在这两套行为中，海鱼的 Brain／SG 才有 `leaving` 和 `doleave` 对应的离场分支。[罐体赋值](../../../raw/current/scripts/prefabs/fish_box.lua#L75-L84) [龙虾定义与接线](../../../raw/current/scripts/prefabs/wobster.lua#L215-L245) [槽内形态配置](../../../raw/current/scripts/prefabs/wobster.lua#L359-L360) [龙虾 Brain](../../../raw/current/scripts/brains/wobsterbrain.lua#L122-L191) [龙虾 SG 的动作与事件](../../../raw/current/scripts/stategraphs/SGwobster.lua#L3-L17)

收到 `onsink` 时，罐体已无当前平台且落点也没有码头地皮才调用 `workable:Destroy(inst)`。组件在可工作时以剩余工作量执行，经过同一拆除链。完成回调只在仍取得当前平台时向它发 `spawnnewboatleak`，请求中漏与音效。码头上的锤拆仍有鱼和本体结算，当前平台为空时不发船漏事件。[沉没处理](../../../raw/current/scripts/prefabs/fish_box.lua#L116-L119) [工作销毁](../../../raw/current/scripts/components/workable.lua#L73-L76) [船漏门禁](../../../raw/current/scripts/prefabs/fish_box.lua#L87-L96)

## 常见陷阱与限制

- 收纳标签与拆除释放分开配置。自定义物品只有 `smalloceancreature` 时，拆除走 `DropItemBySlot`；在确有世界态实体可生成时才为它提供正确的 `fish_def.prefab`。[过滤](../../../raw/current/scripts/containers.lua#L1309-L1311) [释放分流](../../../raw/current/scripts/prefabs/fish_box.lua#L62-L84)
- 想保留称重和个体数据时，先手动取出槽内活物。拆罐时通过世界态 Prefab 名新建实体，再设置位置和离场等标记，原实例数据随移除结束。[释放路径](../../../raw/current/scripts/prefabs/fish_box.lua#L62-L84)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。锡鱼罐的负倍率在低温冻结分支仍保留，作祟空回调不掉物、不工作。仅静态核对，未实机测试。
- `dst_build` 记录 Steam build `26474873` 的整页核验基线，覆盖主体和预览、配方门禁、准入与回鲜、拆除与沉没。Steam build `26797476` 定向复核两个皮肤键、宿主归属、简中名及外观和回鲜的接线。
- 未覆盖真实放置碰撞、不同水上平台的最终落点与鱼种表现、皮肤资源内容及模组自定义鱼种。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
