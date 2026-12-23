---
title: "冬季盛宴餐桌（table_winters_feast）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "冬季盛宴餐桌放入冬宴菜后可右键享用。相连桌组由世界组件统一扣菜，只给正在就餐的玩家发回血、饥饿与理智增益。冬季盛宴开放初次学习，已学玩家在非活动期间仍可建造。就餐取决于菜品、桌况和是否看得见桌。"
aliases: ["table_winters_feast", "冬季盛宴餐桌", "冬宴餐桌", "冬宴餐桌怎么用", "冬宴菜怎么吃", "冬季盛宴餐桌摆放连桌", "冬季盛宴餐桌回血回理智", "冬宴餐桌节日结束", "table_winters_feast_placer"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/table_winters_feast.lua", "recipes.lua", "recipe.lua", "components/builder.lua", "constants.lua", "simutil.lua", "gamelogic.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "components/wintersfeasttable.lua", "components/feasts.lua", "components/shelf.lua", "components/trader.lua", "components/lootdropper.lua", "prefabs/forest.lua", "prefabs/cave.lua", "prefabs/wintersfeastcookedfoods.lua", "prefabs/wintersfeastbuff.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季盛宴餐桌（table_winters_feast）

## 快速判断

- 职责与适用：盛放一份冬宴菜供玩家右键“享用”。同组有玩家进餐时，共享扣除该组各桌的菜品份数，只有实际进餐者获得盛宴增益。[桌面处理](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L201-L243)、[动作](../../../raw/current/scripts/componentactions.lua#L986-L990)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L2530-L2532)、[扣菜与效果](../../../raw/current/scripts/components/feasts.lua#L57-L101)
- 优先使用：未学玩家可在启用冬季盛宴时学习餐桌配方。已学配方会随玩家存档保留，之后仍可用木板 ×1、牛毛 ×1 在允许的地点建造。餐桌用的是烤出的 [[reference/prefabs/wintersfeast-foods|冬宴菜肴]]。节日欢愉用于做菜的配方链，桌面本身通过给食入架。[餐桌配方](../../../raw/current/scripts/recipes.lua#L1429)、[活动科技](../../../raw/current/scripts/simutil.lua#L624-L659)、[识别已学配方](../../../raw/current/scripts/components/builder.lua#L883-L907)、[建造前记配方](../../../raw/current/scripts/components/builder.lua#L1151-L1182)、[保存与恢复](../../../raw/current/scripts/components/builder.lua#L80-L113)、[菜配方示例](../../../raw/current/scripts/recipes.lua#L1440-L1444)、[接收](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L42-L53)
- 重要副作用：普通锅菜可能被交易入口收下，随后会被弹出。正在进餐时取走目标桌的菜、着火或作祟赶下菜会中止这张桌的就餐；玩家看不见目标桌也会退出。[收菜检查](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L42-L53)、[放置判别](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L201-L259)、[点火](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L281-L285)、[作祟](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L332-L340)、[中止与可见性](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22723-L22754)
- 修改边界：常规建造不允许船平台落点，摆放邻桌显示辅助圈。登记、扣份和增益在主模拟，客户端只预测进餐动作和做预览。[落点检测](../../../raw/current/scripts/recipes.lua#L88-L90)、[餐桌配方](../../../raw/current/scripts/recipes.lua#L1429)、[辅助圈](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L368-L441)、[客户端状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L6490-L6520)

## 注册与构造

| 注册名／形态 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `table_winters_feast` | `Prefab` → `fn` → 网络建筑、障碍物、地图图标，分端后在主模拟接线库存／菜架／交易／进餐与销毁 | 简中“冬季盛宴餐桌”。主模拟在零延时任务中将未烧毁的桌提交给世界 `feasts`。[注册](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L606)、[网络构造](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L444-L481)、[主模拟组件](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L485-L540)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L353005-L353007) |
| `table_winters_feast_placer` | `MakePlacer` 生成放置预览，后初始化挂内圈及桌子外观的本地展示实体 | 使用 `winona_battery_placement` 范围动画，外圈随 `TABLE_RANGE` 缩放；两展示子实体为非联网且不保存。预览无同名 `NAMES` 译项。[预览注册](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L607)、[本地预览](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L545-L604) |

- 同名配方的 `table_winters_feast_blueprint` 属于独立蓝图工厂，由 [[reference/prefabs/blueprints|蓝图页]] 持有注册和生成规则。

### 节日、上菜和拿取

- 活动启用会把 `TECH.WINTERS_FEAST.SCIENCE` 从默认 10 降到 0，世界设置的额外活动也可启用。正常准备建造用 `BufferBuild`，它会为无 `nounlock` 的餐桌配方记下已学状态，存档恢复时重新登记合法配方。餐桌配方无 `require_special_event`；在游戏模式仍允许该配方、材料与落点都合格时，已学玩家即使在冬季盛宴结束后也能再造。`KnowsRecipe` 先认可已学条目，再匹配科技。餐桌配方 `min_spacing = 2.8`，并用 `NoBoats_testfn` 检查船平台（查询参数 0.5）。[科技默认值](../../../raw/current/scripts/constants.lua#L1309-L1314)、[应用活动](../../../raw/current/scripts/simutil.lua#L624-L659)、[世界设置](../../../raw/current/scripts/gamelogic.lua#L364-L373)、[准备建造](../../../raw/current/scripts/components/builder.lua#L1131-L1182)、[存读](../../../raw/current/scripts/components/builder.lua#L80-L113)、[配方有效性](../../../raw/current/scripts/recipe.lua#L211-L220)、[已学与科技](../../../raw/current/scripts/components/builder.lua#L883-L907)、[配方](../../../raw/current/scripts/recipes.lua#L1429)、[船测试](../../../raw/current/scripts/recipes.lua#L88-L90)
- 地表和洞穴均挂 `feasts`。已摆餐桌的成品登记、常规右键候选和进餐状态都按桌况与玩家动作处理，冬宴结束后，已有合法菜肴仍可上桌享用。[地表](../../../raw/current/scripts/prefabs/forest.lua#L684-L694)、[洞穴](../../../raw/current/scripts/prefabs/cave.lua#L536-L541)、[登记](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L536-L540)、[给物](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L42-L53)、[就餐候选](../../../raw/current/scripts/componentactions.lua#L986-L990)、[就餐状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22680-L22754)
- `trader` 只在自身启用、桌没 `takeshelfitem`、`fire` 或 `burnt` 时收 `wintersfeastcookedfood` 或 `preparedfood` 物品。交易先转入一格库存，再设为架上物；合法冬宴菜开启 `canfeast`／`cantakeitem` 并禁用继续给物。普通锅菜或已在槽内变成腐烂食物的物品走拒收动画，排 31 帧后从桌上弹出，动画结束后重开交易。在架物腐坏会于下一次零延时任务重读该槽并重新判别。[入口](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L28-L53)、[转移](../../../raw/current/scripts/components/trader.lua#L129-L155)、[给食](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L136-L141)、[拒收弹出](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L94-L134)、[上菜／腐坏](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L192-L243)
- `shelf` 的 `cantakeitem` 置位且有架上物才出 `takeshelfitem`。正常取菜移出桌槽，并关此次进餐；熄火时只在非拒收动画下恢复，有架上物重开 `canfeast`，空桌重开交易。这个熄火回调检查的是架位有无物品。餐桌初始化没有燃料组件，`wintersfeastfuel`（节日欢愉）是食谱材料，见 [[reference/prefabs/wintersfeast-consumables|冬季节庆耗材]]。[架子](../../../raw/current/scripts/components/shelf.lua#L1-L20)、[取走](../../../raw/current/scripts/components/shelf.lua#L42-L65)、[收起菜](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L245-L259)、[熄火](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L281-L295)、[组件](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L485-L524)、[节日欢愉名](../../../raw/current/scripts/languages/chinese_s.po#L355045-L355047)

### 开宴与结算

1. **先组成桌组。** 新桌登记时搜索 3.5 世界单位内已登记的邻桌，并入遇到的组；一桌可连起原本分开的组，所以同组两端可以相距超过 3.5。新桌在平台时还要求邻桌和它同平台，普通配方排除船平台。桌烧毁或移除时注销，剩余桌按距离重新拆组。摆放高亮是本地预览，结算以世界组件的桌组为准。[距离](../../../raw/current/scripts/tuning.lua#L5187-L5193)、[登记与合并](../../../raw/current/scripts/components/feasts.lua#L217-L268)、[注销拆组](../../../raw/current/scripts/components/feasts.lua#L270-L308)、[预览显示](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L344-L394)
2. **选一张有菜的桌。** `canfeast` 置 `readyforfeast`，右键行动还排除 `fire` 与 `burnt`。服务端玩家 SG 在首轮动作推 `feasterstarted`，进入 `winters_feast_eat`；动作函数只返回成功，服务端真正进餐逻辑在 SG。第 21 帧和动画循环处检查 `readyforfeast`，更新时检查能否看见目标（如照明和风暴视野）。失去桌上菜、火起、桌退出或中断时，目标桌的玩家经 `feastinterrupted` 或状态检查退出，普通退吃发 `feasterfinished`。[标签与中断](../../../raw/current/scripts/components/wintersfeasttable.lua#L10-L38)、[动作候选](../../../raw/current/scripts/componentactions.lua#L986-L990)、[动作函数](../../../raw/current/scripts/actions.lua#L5225-L5228)、[开始](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1577-L1583)、[进餐／退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22680-L22754)、[中断事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2441-L2446)、[可见性](../../../raw/current/scripts/simutil.lua#L541-L558)
3. **每轮先扣份，再发或延长增益。** 有人吃时，世界每 1/3 秒对活跃桌组所有桌调用 `DepleteFood`，每个有耐久菜的槽用掉 1 份。人数参数不乘到耗量。原版冬宴菜默认 180 份，满份约需 60 秒连续扣除；一人和多人共享耗速，同时吃会扣邻桌，同组其他有菜的桌无需各坐一人。随后按仍在槽且带冬宴菜标签的总数与不同菜名种类数，为组内已登记的每位就餐者发增益并可延长它。靠近桌组但未启动进餐的玩家不在这次发放名单。末份回调先标菜不保存，延迟不足半秒再移出和删除，因此末轮统计仍可看见已耗尽但在槽里的菜。[世界任务](../../../raw/current/scripts/components/feasts.lua#L24)、[开始登记](../../../raw/current/scripts/components/feasts.lua#L130-L145)、[扣菜统计](../../../raw/current/scripts/components/feasts.lua#L57-L101)、[份数](../../../raw/current/scripts/components/wintersfeasttable.lua#L65-L81)、[原版菜耐久](../../../raw/current/scripts/prefabs/wintersfeastcookedfoods.lua#L51-L55)、[180 份](../../../raw/current/scripts/tuning.lua#L5194-L5205)、[延迟清桌](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L169-L190)
4. **离席后保留已发的增益。** `wintersfeastbuff` 初始 7 秒，进餐统计增加剩余时间。每 2 秒回 1 点生命及配置量的饥饿，附着期间将饥饿消耗倍率设为 0，加入理智持续修正。增益的计时到期、死亡等路径会撤销，两者与停止参与进餐结算分开。剩余时间至少 25 秒时死亡走掉落 1 个节日欢愉的分支（代码计算为 `50 × 0.5`，判定含等号）。[发放与延长入口](../../../raw/current/scripts/components/feasts.lua#L57-L78)、[退出登记](../../../raw/current/scripts/components/feasts.lua#L148-L177)、[持续收益](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L9-L22)、[挂载、死亡与撤销](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L37-L76)、[加时](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L78-L97)、[计时启动](../../../raw/current/scripts/prefabs/wintersfeastbuff.lua#L123-L132)、[数值](../../../raw/current/scripts/tuning.lua#L5194-L5205)

## 关联机制导航

| 对象 | 餐桌的使用方式 | 入口与证据 |
|---|---|---|
| `trader`、`inventory`、`shelf` | 主模拟分别接收物品、持有实际一格、同步架子状态和接手取物回调 | [[reference/components/trader]]、[[reference/components/inventory]]、[[reference/components/shelf]]。[挂载](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L494-L504) |
| `wintersfeasttable`、世界 `feasts` | 宿主控制 `readyforfeast`、当前直接在这桌吃的人和槽内扣份；世界跟踪可共享的桌组及实际进餐者，负责组内结算 | [[reference/components/wintersfeasttable]]（较早版本的接口入口）、[[reference/components/feasts#一轮聚餐如何处理|组的结算]]。[宿主接线](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L490-L492)、[异步注册](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L536-L540)、[世界处理](../../../raw/current/scripts/components/feasts.lua#L80-L101) |
| `inspectable`、`workable`、`lootdropper`、`hauntable` | 当前烧毁／拒收／有菜／空桌外观状态；主模拟锤拆、默认配方返料与作祟赶菜 | [[reference/components/inspectable]]、[[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/hauntable]]。[检查和作祟](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L325-L340)、[组件接线](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L485-L515)、[锤拆](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L68-L83)、[默认材料路径](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) |
| `burnable`、`propagator` | 主模拟采用大型可燃／中型传播 helper，事件分别处理中止、弹出桌上食物、注销与熄火恢复 | [[reference/components/burnable]]、[[reference/components/propagator]]。[接线](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L517-L524)、[三个火状态](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L268-L295) |
| `deployhelper`、`updatelooper`、`placer` | 非专服已有桌的本地辅助圈按配方开关。启用预览后给辅助实体挂更新循环跟踪当前位置，退出预览时移除辅助实体 | [[reference/components/deployhelper]]、[[reference/components/updatelooper]]、[[reference/components/placer]]。[辅助层](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L368-L441)、[端分界](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L468-L481)、[预览挂接](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L545-L604) |
| 玩家 SG、冬宴菜和表现资源 | 主模拟玩家 SG 登记进餐，客户端 SG 做本地预测。桌体用 `anim/table_winters_feast.zip`；余份时按同组就餐人数尝试随机闪粒，清桌生成耗尽特效，增益粒子由 buff 自己生成 | [[reference/prefabs/wintersfeast-foods|可入桌的冬宴菜]]、[[reference/prefabs/winters_feast_depletefood|清桌特效]]、[[reference/prefabs/wintersfeastbuff_fx|盛宴增益粒子]]。[桌资源](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L1-L26)、[余份与耗尽](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L142-L190)、[玩家预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L6490-L6520) |

## 常见陷阱与限制

- 冬宴菜耗尽后才排延时清桌。锤完桌时先灭正在燃烧的火，再把桌上现存物品移到桌位置，走默认锤拆返料与坍塌。烧毁路径把菜弹出并注销编组。保存将烧焦及仍燃烧的桌都记成烧焦，存档加载后先恢复桌面物品，再走所存的烧焦处理。[耗尽](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L169-L190)、[锤拆](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L68-L83)、[烧毁与存读](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L268-L323)
- 只有直接在失效桌上进餐、登记在这张桌 `current_feasters` 的玩家收到该桌 `CancelFeasting` 的打断。邻桌吃客仍由各自桌的状态决定；烧毁／移除注销后改用重新组成的桌组。[组件](../../../raw/current/scripts/components/wintersfeasttable.lua#L10-L19)、[目标吃客](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22684-L22705)、[中断派发](../../../raw/current/scripts/components/wintersfeasttable.lua#L55-L63)、[拆组](../../../raw/current/scripts/components/feasts.lua#L270-L308)

## 验证记录

- 源码审阅：2026-11-21，Steam buildid 26474873。核对主体、预览、活动科技、建造配方学习和存读、上菜、成组、扣菜和增益、离席及破坏读档。
- 未覆盖：模组换菜、多人网络延迟和帧取整、月岛能见度边缘、节日切换的实机界面。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
