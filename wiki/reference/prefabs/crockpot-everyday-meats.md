---
title: "肉丸与炖肉汤（meatballs、bonestew）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "辨认肉丸和炖肉汤的锅内候选条件、优先级与基础收益，并查锅料理共用的成品工厂、保质传递及调味。"
aliases: [meatballs, meatballs_spice_garlic, meatballs_spice_sugar, meatballs_spice_chili, meatballs_spice_salt, bonestew, bonestew_spice_garlic, bonestew_spice_sugar, bonestew_spice_chili, bonestew_spice_salt, 肉丸, 炖肉汤, 锅料理公共工厂, 调味料理保质]
tags: [prefab, item, food, recipe]
dst_build: "steam-buildid:27519578"
sources: [components/edible.lua, components/eater.lua, components/stewer.lua, containers.lua, cooking.lua, entityscript.lua, languages/chinese_s.po, prefablist.lua, prefabs/cookpot.lua, prefabs/portablecookpot.lua, prefabs/portablespicer.lua, prefabs/preparedfoods.lua, preparedfoods.lua, spicedfoods.lua, standardcomponents.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 肉丸与炖肉汤（meatballs、bonestew）

## 快速判断

- 肉丸、炖肉汤是库存食物，成品的 `edible.foodtype` 均为 `MEAT`。肉丸候选只需有肉类值且没有不可食值，炖肉汤另要求肉类值至少 3。两者同时进候选时，炖肉汤的优先级 0 高于肉丸的 −1，其他配方仍可竞争。[两道定义](../../../raw/current/scripts/preparedfoods.lua#L185-L209)、[候选决策](../../../raw/current/scripts/cooking.lua#L238-L265)
- 按基础饥饿收益选肉丸 62.5 或炖肉汤 150。两者的食物保质配置均为 10 个游戏日，新鲜度和实际进食者会影响结算。[配方数据](../../../raw/current/scripts/preparedfoods.lua#L185-L209)、[基础常量](../../../raw/current/scripts/tuning.lua#L2056-L2075)、[结算入口](../../../raw/current/scripts/components/eater.lua#L203-L246)
- 更改配料判定、成品三维或保质配置时，从原版食谱的 `test`、`priority`、数值字段找入口；共用成品工厂负责把数据组装成 Prefab。便携香料站使用已有成品和香料生成另一个注册名。[食谱注册](../../../raw/current/scripts/cooking.lua#L189-L208)、[组装](../../../raw/current/scripts/prefabs/preparedfoods.lua#L110-L147)、[调味生成](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

## 注册与构造

| 基础名与实际注册族 | 原版数据与译名 |
|---|---|
| 肉丸 `meatballs`、`meatballs_spice_garlic`、`meatballs_spice_sugar`、`meatballs_spice_chili`、`meatballs_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L185-L197)、[`STRINGS.NAMES.MEATBALLS`](../../../raw/current/scripts/languages/chinese_s.po#L348045-L348047) |
| 炖肉汤 `bonestew`、`bonestew_spice_garlic`、`bonestew_spice_sugar`、`bonestew_spice_chili`、`bonestew_spice_salt` | [基础条目](../../../raw/current/scripts/preparedfoods.lua#L198-L210)、[`STRINGS.NAMES.BONESTEW`](../../../raw/current/scripts/languages/chinese_s.po#L342575-L342577) |

基础表在末尾将键写为 `v.name`，补默认权重 1 与烹饪指南的锅料理类别。调味表以基础键和小写调味键拼接名称，两个表均经 `MakePreparedFood` 返回 `Prefab(data.name, ...)`。本页共归属 10 个注册。[基础表收尾](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)、[调味名](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[工厂返回](../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L182)、[加载清单](../../../raw/current/scripts/prefablist.lua#L960)

## 锅料理共用工厂

- 基础 `preparedfoods` 配方注册到普通烹饪锅 `cookpot`、便携烹饪锅 `portablecookpot` 和档案馆烹饪锅 `archive_cookpot`。便携锅另有 `preparedfoods_warly`，香料站 `portablespicer` 读独立的 `spicedfoods`。同一批材料在不同锅具可能面对不同候选表。[食谱分表](../../../raw/current/scripts/cooking.lua#L189-L208)
- `stewer` 取容器每个占用槽的 Prefab 一次。锅的配料名先走别名表，再累计名称次数和食材标签值。命中 `test` 后只保留最高优先级组；同组由权重抽选，基础表未指定的权重为 1。某道菜通过自身 `test` 只证明进入候选比较。[取材料](../../../raw/current/scripts/components/stewer.lua#L130-L148)、[别名与计数](../../../raw/current/scripts/cooking.lua#L177-L186)、[汇总](../../../raw/current/scripts/cooking.lua#L217-L231)、[优先级与抽选](../../../raw/current/scripts/cooking.lua#L238-L288)、[基础默认](../../../raw/current/scripts/preparedfoods.lua#L1099-L1105)
- 工厂在 `SetPristine` 前设置网络实体、库存物理、动画、`preparedfood` 标签及浮水；调味品另有 `spicedfood` 标签，使用餐盘和调味符号，食物底图／主体符号取基础菜。主模拟随后挂库存、食用及其他玩法组件，按数据初始化数值。两端外观与主模拟结算分开。[资产](../../../raw/current/scripts/prefabs/preparedfoods.lua#L7-L23)、[构造](../../../raw/current/scripts/prefabs/preparedfoods.lua#L39-L108)、[服务端](../../../raw/current/scripts/prefabs/preparedfoods.lua#L110-L157)

## 锅料理新鲜度与保质

- `StartCooking` 在成品 `perishtime > 0` 时取所有带 `perishable` 的槽位平均新鲜度 `P`；没有这类槽位时从 1 起算。默认锅回补一半损失，初始比例为 `1 - (1 - P) × 0.5`；便携香料站设 `keepspoilage=true`，保留该平均值。原料随后销毁，烹饪时长是 `BASE_COOK_TIME × cooktime × cooktimemult`。普通路径的组件默认倍率 1，便携锅用 0.8。[新鲜度与耗料](../../../raw/current/scripts/components/stewer.lua#L148-L176)、[默认倍率](../../../raw/current/scripts/components/stewer.lua#L34-L34)、[香料站配置](../../../raw/current/scripts/prefabs/portablespicer.lua#L272-L279)、[便携锅配置](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L282)、[便携锅常量](../../../raw/current/scripts/tuning.lua#L4632)
- 正常煮完后，所取的 `cookpot_perishtime`（缺省取 `perishtime`）为正时，按「所取时间 × 初始比例」启动锅内倒计时。倒计时未完且收获生成的产物带 `perishable` 时，将「初始比例 × 锅内剩余时间比例」写回成品。锅内倒计时到期时，`stewer` 先清计时再调宿主回调。未烧毁的普通锅、档案馆锅、便携锅和便携香料站把待领取产物改为 `spoiled_food`，此时收获无锅内鲜度比例可回写。收获后的食物另有自己的 `perishable` 计时，最大时长取工厂的 `data.perishtime`，腐坏时替换为 `spoiled_food`。[完成与到期](../../../raw/current/scripts/components/stewer.lua#L65-L99)、[出锅](../../../raw/current/scripts/components/stewer.lua#L276-L309)、[双锅工厂](../../../raw/current/scripts/prefabs/cookpot.lua#L310-L316)、[双锅注册](../../../raw/current/scripts/prefabs/cookpot.lua#L360-L362)、[锅的变质回调](../../../raw/current/scripts/prefabs/cookpot.lua#L128-L132)、[便携锅回调](../../../raw/current/scripts/prefabs/portablecookpot.lua#L143-L148)、[回调装配](../../../raw/current/scripts/prefabs/portablecookpot.lua#L283-L287)、[香料站回调](../../../raw/current/scripts/prefabs/portablespicer.lua#L125-L131)、[回调装配](../../../raw/current/scripts/prefabs/portablespicer.lua#L272-L279)、[成品腐败](../../../raw/current/scripts/prefabs/preparedfoods.lua#L139-L147)
- 例如一份仍符合槽位条件、鲜度 60% 的熟食单独提供新鲜度样本时，香料站出品从 60% 算起，锅内到期前等待收获会使比例继续下降。以相同平均鲜度进普通锅则从 80% 算起。配置的满鲜度天数和实际出锅剩余时间应分别读取。[取样](../../../raw/current/scripts/components/stewer.lua#L148-L165)、[出锅](../../../raw/current/scripts/components/stewer.lua#L296-L305)

## 锅料理调味变体

- 便携香料站在原版槽 1 过滤未调味的 `preparedfood`，槽 2 过滤 `spice`，并排除 `wetgoop` 及烧毁设备。除了 `wetgoop` 的兜底条目，调味配方按基础菜和香料的 Prefab 名匹配，优先级 100、时间系数 0.12，收获默认一份。站点与调味料的取得见 [[reference/prefabs/portable-spicer|便携香料站]]、[[reference/prefabs/spices|调味料]]。[过滤](../../../raw/current/scripts/containers.lua#L420-L432)、[配方派生](../../../raw/current/scripts/spicedfoods.lua#L25-L45)、[收获数量](../../../raw/current/scripts/components/stewer.lua#L296-L299)
- 变体浅复制基础配方，改拼接名、锅内匹配、时长、产量配置、表现和分类；基础料理的三维及 `perishtime` 保留在数据上。调味版的 `displaynamefn` 用 `SPICE_*_FOOD` 模板插入基础菜名，简中分别为蒜香、甜、辣、咸的前缀。在基本显示名计算中，`displaynamefn` 的结果优先，回调缺失或返回 `nil`／`false` 时才用 `nameoverride` 查基础菜名。此处核基础名称和格式化路径，湿度等外层显示前缀可能另叠。[派生](../../../raw/current/scripts/spicedfoods.lua#L25-L57)、[格式](../../../raw/current/scripts/prefabs/preparedfoods.lua#L35-L36)、[名称接线](../../../raw/current/scripts/prefabs/preparedfoods.lua#L81-L88)、[取基础显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[简中模板](../../../raw/current/scripts/languages/chinese_s.po#L352590-L352622)
- 蒜粉、蜂蜜水晶、辣椒碎分别接入 `buff_playerabsorption`、`buff_workeffectiveness`、`buff_attack`；附加效果请求发生于成品进食回调。食物原有回调存在时由调味回调先运行；能否加上增益仍由食用者的 Debuff 启用及死亡／鬼魂判定决定。[调味回调与组合](../../../raw/current/scripts/spicedfoods.lua#L5-L22)、[回调包装](../../../raw/current/scripts/spicedfoods.lua#L60-L74)、[进食调用](../../../raw/current/scripts/components/edible.lua#L183-L186)、[接收门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)
- 辣味另读基础菜的温度字段：缺省时填 40、15 秒及 `nochill`；原值为正时延长至至少 15 秒并设 `nochill`。食用者须有 `temperature` 组件，`edible` 温度分支还检查非零配置与 `chill < 1`，实际调用 `SetTemperatureInBelly`。这 40 是腹内温度输入值。[辣味条件](../../../raw/current/scripts/spicedfoods.lua#L47-L58)、[常量](../../../raw/current/scripts/tuning.lua#L2336-L2342)、[实际调用](../../../raw/current/scripts/components/edible.lua#L183-L208)
- 盐没有独立的附加效果回调。常规新鲜路径在 `GetHealth` 使用 `1 + 0.25`；陈旧路径使用食用者或食物的 `stale_health + 0.25`；进入 `IsSpoiled()` 分支时改用 `spoiled_health` 并清除本次计算的 `spice_source`。若 `CanProcessSpoiledItem` 成立，先把健康量钳到非负；食物设定不随腐坏衰减、此次读取的健康量为负或食用者忽略鲜度时，也会跳过鲜度分支。这些路径仍保留本次盐倍率相加。饱腹与理智按各自的计算链。[盐配置](../../../raw/current/scripts/tuning.lua#L4634-L4639)、[分支](../../../raw/current/scripts/components/edible.lua#L121-L143)、[其余收益](../../../raw/current/scripts/components/edible.lua#L72-L118)

## 两道肉料理的差异

表内三维顺序为血量／饥饿／理智，表示未加食用者倍率及新鲜度调整的基础配置。10 日由 `PERISH_MED` 给出，一游戏日为 480 秒。[三维常量](../../../raw/current/scripts/tuning.lua#L2031-L2075)、[日长](../../../raw/current/scripts/tuning.lua#L19-L23)、[配置倍率](../../../raw/current/scripts/tuning.lua#L41-L47)

| 料理 | 原版候选条件与优先级 | 基础三维／保质／烹饪时间系数 |
|---|---|---|
| 肉丸 | 存在 `tags.meat` 且没有 `tags.inedible`，优先级 −1。[定义](../../../raw/current/scripts/preparedfoods.lua#L185-L197) | 3／62.5／5；10 日；0.75 |
| 炖肉汤 | `tags.meat >= 3` 且没有 `tags.inedible`，优先级 0。[定义](../../../raw/current/scripts/preparedfoods.lua#L198-L210) | 12／150／5；10 日；0.75 |

辣味两道用共用的基础温度缺省分支；盐味两道在食物保持新鲜且没有其他食用者倍率时，对应 3.75 和 15 的血量收益。炖肉汤另配置浮水垂直偏移 0.1、缩放 0.8，肉丸走 `small` 的浮水默认偏移与缩放；调味后统一改用调味浮水参数。[两道数据](../../../raw/current/scripts/preparedfoods.lua#L185-L210)、[浮水 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583)、[调味覆盖](../../../raw/current/scripts/spicedfoods.lua#L37-L58)、[盐结算](../../../raw/current/scripts/components/edible.lua#L121-L143)

## 关联机制导航

| 类型／对象 | 本页物品的接入与条件 | 入口 |
|---|---|---|
| 组件：`floater` | `SetPristine` 之前由 helper 挂载，参数取各菜的 `floater` 或 helper 默认；调味版覆盖 | [[reference/components/floater]]；[调用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L90-L94)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583) |
| 组件：`edible` | 主模拟读取三维、食性、温度及调味回调；食用者执行时还查实际可食条件、偏好、记忆、吸收与自定义倍率 | [[reference/components/edible]]、[[reference/components/eater]]、[[reference/components/foodmemory]]、[[reference/components/foodaffinity]]；[装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L124)、[结算](../../../raw/current/scripts/components/eater.lua#L198-L256) |
| 组件：`inspectable`、`inventoryitem`、`stackable` | 主模拟补检视及库存能力，普通与调味品可堆到 40；调味品另设库存图层 | [[reference/components/inventoryitem]]、[[reference/components/stackable]]；[装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L126-L140)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L83-L83) |
| 组件：`perishable` | 主模拟，四款调味继承同菜的正保质时间，初始化即启动；出锅接收锅内比例 | [[reference/components/perishable]]；[初始化](../../../raw/current/scripts/prefabs/preparedfoods.lua#L142-L147)、[收获](../../../raw/current/scripts/components/stewer.lua#L301-L305) |
| 组件：`burnable`、`propagator`、`hauntable` | 主模拟工厂调用三个 helper；作祟只抛飞，不扣鲜度或改写冷却 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]；[调用](../../../raw/current/scripts/prefabs/preparedfoods.lua#L149-L151)、[燃烧](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[传播](../../../raw/current/scripts/standardcomponents.lua#L202-L212)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235)、[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| 组件：`bait`、`tradable` | 主模拟成品通用挂载，消费是否接受由对应宿主判断 | [[reference/components/bait]]、[[reference/components/tradable]]；[装配](../../../raw/current/scripts/prefabs/preparedfoods.lua#L154-L157) |
| 关联设施 | 锅具与香料站的 `stewer` 计算配方和生成成品 | [[reference/components/stewer]]、[[reference/prefabs/portable-cookpot]]、[[reference/prefabs/portable-spicer]]；[选中食谱](../../../raw/current/scripts/components/stewer.lua#L142-L148)、[收获](../../../raw/current/scripts/components/stewer.lua#L276-L305) |
| 关联锅料理 | 波兰水饺与培根煎蛋沿用同一工厂，分别有蛋、肉、菜的候选门槛 | [[reference/prefabs/crockpot-eggs-and-dumplings#候选条件与食用收益]]；[煎蛋定义](../../../raw/current/scripts/preparedfoods.lua#L172-L184)、[水饺定义](../../../raw/current/scripts/preparedfoods.lua#L211-L223) |
| 同批锅料理 | 料理页入口 | [[reference/prefabs/crockpot-honey-meats|蜜汁卤肉与蜜汁火腿]]、[[reference/prefabs/crockpot-skewers-and-poultry|肉串与火鸡正餐]]、[[reference/prefabs/crockpot-frog-dishes|蛙腿三明治与无花果蛙腿三明治]]、[[reference/prefabs/crockpot-rabbit-and-monster-meats|炖兔子与怪物千层饼]] |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndPerish 抛飞时不扣鲜度，保留已有冷却。未设值时成功冷却默认 5 秒。仅静态核对，未实机测试。
- 源码审阅：2026-11-19，Steam build 26474873。核对肉丸、炖肉汤的注册与简中显示、数据装配、候选权重、锅内新鲜度、调味与主模拟食用链。
- 未覆盖：所有四槽材料组合与模组食谱、每个食用者的饮食规则、完整温度和增益时程、动画与贴图资产实显。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/crockpot-foods-index|锅料理与调味变体（暂行索引）]]。
