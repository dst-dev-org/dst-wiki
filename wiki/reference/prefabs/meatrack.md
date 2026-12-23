---
title: "晾肉架与晾肉巨架（meatrack、meatrack_hermit、meatrack_hermit_multi）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "对照普通晾肉架、隐士单槽晾肉架和晾肉巨架的槽位、天气与晾干结算、盐晶副产、隐士收肉及装饰区门禁。"
aliases: ["meatrack", "meatrack_hermit", "meatrack_hermit_multi", "meatrack_placer", "meatrack_hermit_multi_placer", "晾肉架", "晾肉巨架", "海边废料", "晾晒", "晾肉架鲜度", "海带干产盐", "隐士收肉", "meatrack_ancient", "meatrack_butcher", "meatrack_circus", "meatrack_victorian", "meatrack_hermit_coral", "meatrack_hermit_yule", "meatrack_hermit_multi_coral", "meatrack_hermit_multi_yule"]
tags: [prefab, building, lifecycle, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/meatrack2.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "components/dryingrack.lua", "components/dryable.lua", "components/moisture.lua", "components/inventory.lua", "components/inventoryitem.lua", "bufferedaction.lua", "components/perishable.lua", "components/dryingracksaltcollector.lua", "components/pearldecorationscore.lua", "components/hermitcrab_relocation_manager.lua", "standardcomponents.lua", "prefabutil.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabs/veggies.lua", "prefabs/meats.lua", "prefabs/staff_common.lua", "prefabs/spoiledfood.lua", "prefabs/hermitcrab.lua", "prefabs/hermithouse.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "map/static_layouts/hermitcrab_01.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "entityscript.lua", "languages/chinese_s.po", "prefabskins.lua", "item_blacklist.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 晾肉架与晾肉巨架（meatrack、meatrack_hermit、meatrack_hermit_multi）

## 快速判断

- **职责与适用。** 普通晾肉架 3 格、隐士旧晾肉架 1 格、晾肉巨架 9 格。三种建筑都把可晾晒物放入容器逐槽处理，原料定义决定产物和时间。 [工厂返回](../../../raw/current/scripts/prefabs/meatrack2.lua#L584-L592) · [槽位定义](../../../raw/current/scripts/containers.lua#L213-L283)
- **优先使用。** 改某种原料的配方或用时，查 [[reference/components/dryable#关键接口|dryable]]。改晾晒宿主或天气响应，查 [[reference/components/dryingrack#关键接口|dryingrack]]。巨架出盐和装饰区限制在本页。
- **重要副作用。** 暴露于雨或酸雨会暂停计时。普通架和巨架烧毁时会把可转换的原料立刻换成产物并抛出。隐士在其标记附近也可能从玩家的架子收走肉干。 [天气](../../../raw/current/scripts/components/dryingrack.lua#L78-L94) · [烧毁](../../../raw/current/scripts/components/dryingrack.lua#L376-L391) · [隐士选架](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L326-L354)
- **修改边界。** 三架共用动画、图标、标签和网络实体的公共构造。主模拟创建容器和处理状态。放置预览由独立工厂返回。 [组装](../../../raw/current/scripts/prefabs/meatrack2.lua#L268-L365) · [预览](../../../raw/current/scripts/prefabutil.lua#L1-L31)

## 注册与构造

| 注册名 | 中文名、类别与来源 | 专属初始化与边界 |
|---|---|---|
| `meatrack` | 晾肉架，三格建筑。科学一级，3 树枝、2 木炭、3 绳子。 | 共用工厂的普通分支，HAMMER 工作量 4、可燃。 [配方](../../../raw/current/scripts/recipes.lua#L476) · [注册](../../../raw/current/scripts/prefabs/meatrack2.lua#L584) · [拆除接线](../../../raw/current/scripts/prefabs/meatrack2.lua#L336-L346) |
| `meatrack_hermit` | 晾肉架，隐士旧单槽建筑。珍珠岛布局放置，工厂向世界发迁居登记事件。 | `nodestroy` 分支加防蚁狮塌陷标签，跳过共用锤拆、燃烧及热传播组装。迁居管理器有目标槽位时移动已登记的原实体。 [布局](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L81-L136) · [构造](../../../raw/current/scripts/prefabs/meatrack2.lua#L268-L285) · [注册](../../../raw/current/scripts/prefabs/meatrack2.lua#L573-L590) · [迁居登记](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L460-L477) · [迁居执行](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L237-L244) · [分配目标](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L325) |
| `meatrack_hermit_multi` | 晾肉巨架，九格建筑。隐士工作站配方，3 浮木桩、4 藤壶、3 绳子。 | 共用可燃和锤拆组装，再追加盐晶记录、专用拆除回调和装饰区监听。废弃时显示“海边废料”。 [配方](../../../raw/current/scripts/recipes.lua#L977) · [注册](../../../raw/current/scripts/prefabs/meatrack2.lua#L590-L592) · [追加接线](../../../raw/current/scripts/prefabs/meatrack2.lua#L538-L568) |
| `meatrack_placer`、`meatrack_hermit_multi_placer` | 同厂另返回的放置预览，分别由普通架和巨架配方引用。 | 各用对应动画 bank/build，播放 `placer`。helper 创建非联网、无持久化的预览实体。 [返回](../../../raw/current/scripts/prefabs/meatrack2.lua#L584-L592) · [预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L31) · [helper 返回](../../../raw/current/scripts/prefabutil.lua#L57-L65) |

默认名称取各注册对应的 `STRINGS.NAMES.MEATRACK`、`MEATRACK_HERMIT`、`MEATRACK_HERMIT_MULTI`。巨架以自身 `abandoned` 标签触发 `MEATRACK_HERMIT_ABANDONED` 显示名。 [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L348050-L348067) · [默认名](../../../raw/current/scripts/entityscript.lua#L840-L844) · [覆盖优先级](../../../raw/current/scripts/entityscript.lua#L687-L691) · [巨架实显回调](../../../raw/current/scripts/prefabs/meatrack2.lua#L538-L548)

### 三种晾肉架的皮肤

Steam build `26797476` 的 8 个皮肤按架型登记。单槽隐士旧架与九槽晾肉巨架各有珊瑚与冬日盛宴皮肤，两个 `_yule` 的简中键均为 `n/a`。[三架注册](../../../raw/current/scripts/prefabs/meatrack2.lua#L584-L592) [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8252-L8336) [清单](../../../raw/current/scripts/prefabskins.lua#L1261-L1277) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L404540-L404577) [活动锁](../../../raw/current/scripts/item_blacklist.lua#L479-L480)

- `meatrack`：`meatrack_ancient` 古代晾肉架、`meatrack_butcher` 屠夫肉架、`meatrack_circus` 吊环单杠、`meatrack_victorian` 维多利亚晾肉架。
- `meatrack_hermit`：`meatrack_hermit_coral` 珊瑚晾肉架、`meatrack_hermit_yule`。
- `meatrack_hermit_multi`：`meatrack_hermit_multi_coral` 珊瑚晾肉巨架、`meatrack_hermit_multi_yule`。

三套应用与清除回调会根据当前每槽是否有物品，重新覆盖挂绳的 `swap_ropeN`。常规放入或取出则另由晾晒回调更新挂绳及 `swap_driedN` 内容图层，放入盐晶会走隐藏原料的分支。[换皮回调](../../../raw/current/scripts/prefabskin.lua#L1605-L1649) [槽位外观](../../../raw/current/scripts/prefabs/meatrack2.lua#L116-L168)

## 放入、转化与取出

1. 玩家走容器交互 `RUMMAGE`，打开后向槽位搬物。三个布局共用 `dryable` 标签过滤，每格一件。主模拟还接受刚生成的物品（涵盖腐坏替换与刚生成的晾晒成品），或允许同次搬运失败的物品返回原容器原槽。后一条要求物品上的临时记录同时匹配两者。 [动作入口](../../../raw/current/scripts/componentactions.lua#L291-L305) · [开关与门禁](../../../raw/current/scripts/actions.lua#L1085-L1104) · [执行打开](../../../raw/current/scripts/actions.lua#L1125-L1134) · [槽位测试](../../../raw/current/scripts/containers.lua#L213-L283) · [槽位拆堆](../../../raw/current/scripts/components/container.lua#L520-L547) · [返还记录](../../../raw/current/scripts/components/dryingrack.lua#L296-L308)
2. 容器发 `itemget`，主模拟 `dryingrack` 按物品的 `dryable` 组件读取产物和时长，两项都有才建立计时。以原版配置为例，生海带叶变海带干需 1/4 游戏日，小肉变小肉干需 1 日，大肉变肉干需 2 日。架型改变可同时处理的件数，计时读取同一原料参数。 [事件接线](../../../raw/current/scripts/components/dryingrack.lua#L15-L24) · [启动计时](../../../raw/current/scripts/components/dryingrack.lua#L236-L270) · [海带配置](../../../raw/current/scripts/prefabs/veggies.lua#L118-L121) · [海带接线](../../../raw/current/scripts/prefabs/veggies.lua#L632-L637) · [大肉](../../../raw/current/scripts/prefabs/meats.lua#L388) · [小肉](../../../raw/current/scripts/prefabs/meats.lua#L412) · [日数换算](../../../raw/current/scripts/tuning.lua#L2063-L2066)
3. 晾晒组件根据宿主的防雨状态及世界雨／酸雨标记暂停、恢复各件计时。晾晒未暂停时，`preserver` 对带 `dryable` 组件的物品返回 0 腐败倍率。无雨免疫的架子遇普通雨时暂停并使用默认腐败基数。架子进入酸雨状态时，对有腐败时长的架上物品（含干货）给出基数 `1 + 腐败时长 × 湿度变化速率 × TUNING.ACIDRAIN_PERISHABLE_ROT_PERCENT`。物品有 `moisture` 时，速率由降雨强度、防水和物品自己的雨免疫决定。没有 `moisture` 时取世界的 `precipitationrate`。最后由 `perishable` 再处理潮湿、温度及本地／全局修正。 [保鲜回调](../../../raw/current/scripts/components/dryingrack.lua#L26-L38) · [湿度速率](../../../raw/current/scripts/components/moisture.lua#L212-L236) · [天气和免疫](../../../raw/current/scripts/components/dryingrack.lua#L78-L124) · [判断与暂停／恢复](../../../raw/current/scripts/components/dryingrack.lua#L318-L373) · [腐败消费](../../../raw/current/scripts/components/perishable.lua#L63-L68) · [倍率修正](../../../raw/current/scripts/components/perishable.lua#L134-L154)、[扣减](../../../raw/current/scripts/components/perishable.lua#L190-L196)
4. 到时先确认原料仍有槽位且可生成产物。正常结算生成新产物，继承原料湿度和潮湿状态，移除原料，再把产物放回原槽。产物用自身初始化的新鲜度，可从容器取出。原料先腐坏时，腐败组件可用腐烂物替换原槽，已移走原料的计时会被清理。 [到时替换](../../../raw/current/scripts/components/dryingrack.lua#L198-L224) · [移出处理](../../../raw/current/scripts/components/dryingrack.lua#L280-L315) · [腐坏替换](../../../raw/current/scripts/components/perishable.lua#L352-L376)

取下尚未晒完的物品时，组件把剩余时间暂挂在物品上。掉地或堆量改变会清除。再次入架先读取再清掉记录，恢复用时按 `min(max(10 秒, 剩余时间), 原设时长)` 计算。组件存档按槽保存取整后的剩余秒数或外观 build，容器物品恢复后再重接。旧 `data.dryer` 的原料与成品由宿主迁到指定的第 2 槽调用，能恢复存下的剩余时间或成品 build。大步更新 `LongUpdate` 在组件启用时也会扣减已暂停而保存在 `drytime` 的时间，跨完成点会对产物补做超出的时间。 [取出与重挂](../../../raw/current/scripts/components/dryingrack.lua#L226-L264) · [离槽](../../../raw/current/scripts/components/dryingrack.lua#L280-L293) · [大步更新](../../../raw/current/scripts/components/dryingrack.lua#L393-L419) · [存读档](../../../raw/current/scripts/components/dryingrack.lua#L422-L483) · [旧档迁移](../../../raw/current/scripts/prefabs/meatrack2.lua#L170-L205)

已有食材入口见 [[reference/prefabs/kelp#干制链|海带叶的干制链]]、[[reference/prefabs/smallmeat|小肉和小肉干]]与[[reference/prefabs/dried-plants|干制植物]]。旧 `dryer` 的动作与存档对应 [[reference/components/dryer#旧存档如何进入现行架子|旧组件兼容]]。

## 晾肉巨架怎么产盐与失效

- **解锁与落点。** 隐士友好等级满且其小屋装饰评分启用时，分数达 90 才教会巨架配方，学会后保持到分数低于 80。前置条件失效会清掉该配方。放置另查位置，要求中心与半径 2.4 世界单位上的八个采样点都落在同一小屋的许可区。服务器用区域组件，客户端用轮廓网格。 [阈值](../../../raw/current/scripts/prefabs/hermithouse.lua#L13-L24) · [解锁与撤销](../../../raw/current/scripts/prefabs/hermithouse.lua#L224-L266) · [配方测试](../../../raw/current/scripts/recipes.lua#L958-L960) · [落点采样](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)
- **盐先记在槽。** 带 `driedsalticon.collects` 的成品入槽时，该槽记一份待取盐，`kelp_dried` 走此分支。槽已有盐时，带图标组件的内容物可显示盐图标，普通腐烂物带同一组件但本身不会登记新盐。 [监听](../../../raw/current/scripts/prefabs/meatrack2.lua#L395-L410) · [每槽一份](../../../raw/current/scripts/components/dryingracksaltcollector.lua#L12-L22) · [海带干](../../../raw/current/scripts/prefabs/veggies.lua#L779-L809) · [腐烂物图标](../../../raw/current/scripts/prefabs/spoiledfood.lua#L161-L166)
- **正常取物后的延迟结算。** 带待取盐的槽位失去仍有效的旧物时，巨架排零延时任务检查该槽。空槽放入一枚[[reference/prefabs/saltrock#获得路径|盐晶]]，被无盐图标组件的物品占住则在地上生成，被有该组件的物品接替则保留槽内盐记录。若旧物触发事件时已失效，直接清记录。存档保留各槽的待取盐状态，读档后按同样的占槽判定补发。完成锤拆、烧毁、绿杖解构或装饰区废弃也会卸出待取盐，按记录总数生成盐晶并移除收集组件。 [实时结算](../../../raw/current/scripts/prefabs/meatrack2.lua#L413-L441) · [槽位存档](../../../raw/current/scripts/components/dryingracksaltcollector.lua#L47-L68) · [读档补发](../../../raw/current/scripts/prefabs/meatrack2.lua#L517-L535) · [损坏清理](../../../raw/current/scripts/prefabs/meatrack2.lua#L445-L488)
- **离开装饰区。** 巨架监听小屋区域更新、评分状态、建造，以及特定的初次醒／睡检查。运行检查由当前珍珠小屋的评分组件判断巨架本体位置。区外先排短延迟再生成中型迁移特效，随后标为废弃、卸出盐晶和其余物品，移除晾晒、容器与集盐组件。已排废弃任务的巨架会存成废弃，读档直接执行；排程内没有再次验区或回区取消分支。单槽旧架走独立迁居登记。 [区域监听](../../../raw/current/scripts/standardcomponents.lua#L1768-L1798) · [本体位置](../../../raw/current/scripts/components/pearldecorationscore.lua#L430-L448) · [废弃流程](../../../raw/current/scripts/prefabs/meatrack2.lua#L445-L456) · [延迟与存档](../../../raw/current/scripts/prefabs/meatrack2.lua#L476-L515) · [旧架登记](../../../raw/current/scripts/prefabs/meatrack2.lua#L573-L591)

## 隐士怎样识别并收取肉干

- **任务计数读整片架区。** 含 `dryable` 组件的物品入架时触发世界事件 `CHEVO_starteddrying`。隐士在事件目标距 `CHEVO_marker` 小于 35 世界单位时扫描标记周围有晾晒组件的 `structure`。新架按槽内 `FOODTYPE.MEAT` 的总数统计，包含仍在晒的生肉，也包含已晒完的肉干。未在当前追踪周期且计数至少 6 时，隐士启动 `driedthings` 计数并调用填架任务的完成入口。 [入槽事件](../../../raw/current/scripts/prefabs/meatrack2.lua#L260-L265) · [半径与筛选](../../../raw/current/scripts/prefabs/hermitcrab.lua#L985-L1004) · [肉类统计](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1048-L1084) · [任务响应](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1283-L1303)
- **Brain 何时选肉。** 进入日间行为树的条件是白天，或黄昏时隐士住所的灯柱装饰档位为 `HIGH`，或已收到的黄昏与夜晚时段合计至少 16 段。行为树推进到空闲行动节点时，隐士才在标记附近找架。现行容器的候选物必须是 `FOODTYPE.MEAT` 且无 `dryable` 组件，海带干和盐晶不符合这项筛选。Brain 把选中物作为 `invobject`，把晾肉架作为 `target`，发起 `HARVEST`。 [日间行为树](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L687-L698) · [昼夜门禁](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1851-L1861) · [时段来源](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2093-L2095) · [空闲行动](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L732-L745) · [选槽和动作](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L326-L354)
- **状态图何时取出并消耗。** 隐士进入 `harvest` 后在超时结算缓冲动作。正常路径从目标容器取出选中的物品，再尝试交给隐士的物品栏。缓冲动作会检查物品和架是否有效，`HARVEST` 的容器分支未复查食物类别、`dryable` 或物品是否仍在该架。若物品已转到别处而仍有效，`RemoveItem` 找不到槽时仍返回该物，随后 `GiveItem` 可尝试从新的持有者处移走它。超时回调在尝试执行动作后总会扫描物品栏中的肉类并移除，每处理一件实体就为已有的 `driedthings` 计数加 1，达到 6 清掉计数。 [状态挂载](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2036-L2047) · [HARVEST 分发](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L302) · [动作有效性](../../../raw/current/scripts/bufferedaction.lua#L22-L46) · [取物动作](../../../raw/current/scripts/actions.lua#L2660-L2669) · [查询离槽物](../../../raw/current/scripts/components/container.lua#L1009-L1017) · [交付物品栏](../../../raw/current/scripts/components/inventory.lua#L1029-L1053) · [从原持有者移除](../../../raw/current/scripts/components/inventoryitem.lua#L475-L483) · [库存筛选](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L5-L7) · [状态结算](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2337-L2379)

## 关联机制导航

| 对象 | 关系与入口 |
|---|---|
| `inspectable` | 主模拟先判焦黑与容器缺失的废弃态，再按槽内肉类／非肉类、是否在晒、腐烂类别及盐库存选检查词。完工肉类优先于完工非肉类、盐和在晒物，在晒分支另按降雨与免雨状态选词。 [[reference/components/inspectable#关键接口|inspectable]] · [优先级](../../../raw/current/scripts/prefabs/meatrack2.lua#L207-L258) |
| `container`、容器 Replica／`container_classified` | 主模拟设同名布局，组件把配置同步交给 Replica，后者初始化 classified 的槽位。 [[reference/components/container#新容器的客户端布局|容器布局]] · [工厂](../../../raw/current/scripts/prefabs/meatrack2.lua#L322-L334) · [组件布局同步](../../../raw/current/scripts/components/container.lua#L86-L97) · [classified 构造](../../../raw/current/scripts/components/container_replica.lua#L10-L34) · [Replica 槽位](../../../raw/current/scripts/components/container_replica.lua#L232-L236) |
| `dryingrack`、`preserver` | 三种架先挂容器，再启用晾晒并设置挂绳／成品外观回调。启用和禁用晾晒时由组件增删保鲜。 [[reference/components/dryingrack#关键接口|dryingrack]] · [[reference/components/preserver#关键接口|preserver]] · [启用](../../../raw/current/scripts/components/dryingrack.lua#L96-L104) · [禁用](../../../raw/current/scripts/components/dryingrack.lua#L168-L172) |
| `dryingracksaltcollector`、`driedsalticon` | 巨架挂槽位记录组件，读内容物的图标组件。待取盐和已在容器里的盐晶共同决定架面盐堆外观档位。 [[reference/components/dryingracksaltcollector#关键接口|集盐状态]] · [[reference/components/driedsalticon#关键接口|盐图标]] · [外观](../../../raw/current/scripts/prefabs/meatrack2.lua#L370-L409) · [挂载](../../../raw/current/scripts/prefabs/meatrack2.lua#L550-L559) |
| `workable`、`lootdropper`、`burnable`、`propagator` | 普通架和巨架用于受锤、拆除、着火与热传播。巨架覆盖拆完及烧完回调，另监听绿杖解构事件以卸盐和再次卸货。 [构造](../../../raw/current/scripts/prefabs/meatrack2.lua#L336-L346) · [燃烧与热传播 helper](../../../raw/current/scripts/standardcomponents.lua#L178-L214) · [巨架接线](../../../raw/current/scripts/prefabs/meatrack2.lua#L445-L474) · [事件绑定](../../../raw/current/scripts/prefabs/meatrack2.lua#L550-L564) · [法杖先卸货](../../../raw/current/scripts/prefabs/staff_common.lua#L680-L682) · [解构事件](../../../raw/current/scripts/prefabs/staff_common.lua#L736) |
| `hauntable`、`lunarhailbuildup`、`placer` | 三个主体经 helper 挂作祟与月雹堆积组件，作祟回调返回 false，不推进工作。预览实体挂 `placer`。 [宿主调用](../../../raw/current/scripts/prefabs/meatrack2.lua#L318-L348) · [作祟](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) · [雪覆盖](../../../raw/current/scripts/standardcomponents.lua#L843-L863) · [月雹挂载](../../../raw/current/scripts/standardcomponents.lua#L895-L899) · [placer 构造](../../../raw/current/scripts/prefabutil.lua#L31-L36) |
| `collapse_small`、`hermitcrab_fx_med` | 锤拆生成木材倒塌特效，巨架废弃生成中型特效。归属沿用[[reference/prefabs/collapse_big#注册与构造|建筑倒塌特效]]和[[reference/prefabs/hermitcrab_fx_small#注册与构造|隐士迁移特效]]。 [锤拆](../../../raw/current/scripts/prefabs/meatrack2.lua#L74-L87) · [废弃起效](../../../raw/current/scripts/prefabs/meatrack2.lua#L491-L500) |
| 架面资源与皮肤回调 | 三种容器各有 UI 动画包。见[三种晾肉架的皮肤](#三种晾肉架的皮肤)及[资源声明](../../../raw/current/scripts/prefabs/meatrack2.lua#L3-L28) |

## 常见陷阱与限制

- **移除方式会改变收获。** 未烧焦的普通架／巨架挨锤时关容器，锤拆完成卸物、掉落并移除。巨架先结算待取盐。烧毁先调用晾晒组件的即时产物结算，生成成功的产物抛出架面，走这一分支的原料随后移除，此处没有通常晾干的湿度继承。剩余内容物随后卸出，容器移除，焦架的锤击工作量置为 1。 [锤击](../../../raw/current/scripts/prefabs/meatrack2.lua#L59-L88) · [巨架回调](../../../raw/current/scripts/prefabs/meatrack2.lua#L445-L474) · [火烧结算](../../../raw/current/scripts/components/dryingrack.lua#L376-L391) · [焦架处理](../../../raw/current/scripts/standardcomponents.lua#L52-L84)
- **注册名与文件名不同。** 三个主体和两个放置预览均由 `prefabs/meatrack2.lua` 的显式返回值确定。现行容器建成后由 `dryingrack` 管理，原料走 `dryable`。 [工厂返回](../../../raw/current/scripts/prefabs/meatrack2.lua#L584-L592) · [挂载](../../../raw/current/scripts/prefabs/meatrack2.lua#L325-L334)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- Steam build 26474873 静态核验三种主体与两种预览、译名、容器与天气、盐产出／回收、装饰区门禁、隐士填架与取肉调用链。
- Steam build `26797476` 定向核对三种架的八个皮肤注册、简中键、活动锁和挂绳更新。
- 未覆盖随机地图实际投放、逐款皮肤表现、旧存档迁移实跑与多人容器交互。
- 游戏运行未执行。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
