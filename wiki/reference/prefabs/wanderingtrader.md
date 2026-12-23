---
title: "流浪商人（wanderingtrader）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查怪皮弗娄牛何时露出商人身份、如何巡游，及商人货品、限额扣除、刷新和月雹补货。"
aliases: ["wanderingtrader", "流浪商人", "怪皮弗娄牛", "流浪商人路线", "流浪商人交换", "流浪商人库存刷新"]
tags: [prefab, creature, lifecycle, recipe]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wanderingtrader.lua, prefabs/forest.lua, prefabs/world.lua, prefabs/staff_common.lua, components/wanderingtraderspawner.lua, components/worldroutefollower.lua, components/playerspawner.lua, components/yotb_stagemanager.lua, components/teleportedoverride.lua, components/craftingstation.lua, components/prototyper.lua, components/builder.lua, components/timer.lua, stategraphs/SGwanderingtrader.lua, actions.lua, recipe.lua, recipes.lua, simutil.lua, constants.lua, tuning.lua, util.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 流浪商人（wanderingtrader）

## 快速判断

- `wanderingtrader` 伪装时显示「怪皮弗娄牛」。状态图带 `revealed` 时显示「流浪商人」，由[[reference/stategraphs/SGwanderingtrader|状态图]]切换露出与收摊。有库存时，露出可启用制作站交易。跟随路线、停步面向与缺货行为见[[reference/mechanisms/ai/wanderingtraderbrain|商人行为树]]。 [露出态标签](../../../raw/current/scripts/stategraphs/SGwanderingtrader.lua#L127-L133) · [注册](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L590) · [名称与露出](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L462-L478) · [换名译文](../../../raw/current/scripts/languages/chinese_s.po#L354540-L354547) · [实际挂载](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L551-L585)
- 地表[[reference/components/wanderingtraderspawner|流浪商人生成器]]保存世界的在册商人引用。按设置开关和出生点找人属于调度。商人实体持有货表、路线接入和交易暂停。 [地表接线](../../../raw/current/scripts/prefabs/forest.lua#L740) · [世界创建与移除](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L12-L50) · [存读引用](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L53-L69) · [世界就绪](../../../raw/current/scripts/components/wanderingtraderspawner.lua#L95-L106)

## 注册、巡游与显隐

- 共有构造有动画、物理、影子、联网及说话组件。主模拟建 `craftingstation`、`inspectable`、走速 1.5／跑速 4 的 `locomotor`、5 秒参数的 `stuckdetection`，另挂路线、传送覆写和货表计时。商店开闭动态增删 `prototyper`，实体没有生命和战斗组件。 [公共与主模拟构造](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L486-L585) · [动态工作站](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L130-L144)
- 世界[[reference/components/worldroutes|按名缓存路线]]。商人先跟已有 `wanderingtrader` 路线，取不到才看包含 `multiplayer_portal`、`pigking`、`charlie_stage_post` 等地标的拓扑节点。对每个地标，按其位置落入的首个多边形检查可见地皮、陆地和 `not_mainland`，打乱候选节点顺序后尝试逐段接成环。广度优先搜索只进入能采出有效陆地点的邻节点，找不通的段略过。 [世界挂载](../../../raw/current/scripts/prefabs/world.lua#L587) · [节点与路径](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L201-L207) · [地形与拓扑路线](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L224-L326) · [复用与创建](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L360-L384)
- 拓扑一个点都没给出时，取玩家出生点作中心，在半径 70 的八个方向找有效地面并尝试加偏移。一个都未成则保留出生点本身。`playerspawner:GetAnySpawnPoint()` 会改出生点队列。散点模式从开放列表抽一点移入已用列表。固定模式取缓存的主点，未设主点时先缓存首个开放点，主点仍在开放列表才移入已用列表。取完若开放列表耗尽便交换两个列表，调用开始时若已无开放点则直接返回原点。 [随机后备](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L327-L357) · [出生点选择与轮转](../../../raw/current/scripts/components/playerspawner.lua#L44-L78) · [出入口绑定](../../../raw/current/scripts/components/playerspawner.lua#L302)
- 路线跟随器在普通更新中尝试按到点阈值推进索引，成功即让商人挂 `arrivedwait` 暂停 10 至不足 18 秒，即使当时没有 `moving` 标签。传送到点则强制推进并送 `arrive`，不调用普通更新内的到点暂停回调。 [到点门](../../../raw/current/scripts/components/worldroutefollower.lua#L183-L205) · [普通更新](../../../raw/current/scripts/components/worldroutefollower.lua#L287-L309) · [等待回调](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L122-L128) · [区间参数](../../../raw/current/scripts/tuning.lua#L8783-L8785) · [抽样](../../../raw/current/scripts/util.lua#L547-L549) · [传送后推进](../../../raw/current/scripts/components/worldroutefollower.lua#L118-L142)
- [[reference/components/worldroutefollower|路线跟随器]]休眠使用 4 倍虚拟步行速度参数。交易、到点等待和隐藏分别设置暂停原因。暂停挡通常更新和脑端取路点，已排的休眠传送任务仍能直接尝试传送。跟随器的预传送钩子在清醒时把移动推迟到消失演出或休眠触发，休眠时交回组件立即处理。紫法杖取落点时可另随机选路线索引并请求同一传送链，找不到时返回默认落点流程。 [原因与暂停](../../../raw/current/scripts/components/worldroutefollower.lua#L175-L181) · [分原因设置](../../../raw/current/scripts/components/worldroutefollower.lua#L224-L232) · [休眠任务](../../../raw/current/scripts/components/worldroutefollower.lua#L274-L294) · [任务实际执行](../../../raw/current/scripts/components/worldroutefollower.lua#L169-L173) · [路线参数](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L556-L571) · [预传送](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L407-L427) · [紫法杖落点](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L209-L222) · [取覆写](../../../raw/current/scripts/components/teleportedoverride.lua#L15-L21) · [法杖默认路线](../../../raw/current/scripts/prefabs/staff_common.lua#L352-L366)
- [[reference/components/yotb_stagemanager|牛年舞台管理]]登记新商人。主持人出现时送 `wanderingtrader_hide`，商人暂停路线，醒着先演消失，休眠则直接移出场景。主持人退下时送 `wanderingtrader_show`，商人回到场景并演到达，再解除隐藏暂停。 [舞台登记和分流](../../../raw/current/scripts/components/yotb_stagemanager.lua#L25-L30) · [主持人显隐](../../../raw/current/scripts/components/yotb_stagemanager.lua#L109-L121) · [商人回调](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L429-L447) · [实际事件接线](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L577-L585)

## 货表、交换和时钟

| 货品 | 原版基准价（每次生成一件） | 进货来源 |
|---|---|---|
| 齿轮、燧石 | 齿轮 1 猪皮，燧石 1 灰烬 | 初次加入 1 齿轮后立即重抽，若再抽中可达上限 2。每轮固定补 1 至 2 燧石，上限 4。 [货表](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L11-L25) · [初始化](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L386-L391) · [配方](../../../raw/current/scripts/recipes.lua#L997-L1002) |
| 较少见组（含齿轮） | 金块 1 灰烬，猪皮、活木头、高脚鸟蛋各 1 牛毛，齿轮见上 | 每轮有 50% 概率从五项中等权抽一项。抽中时补金块 1 至 4、猪皮 1 至 3、活木头 1 至 2、高脚鸟蛋 1 或齿轮 1。 [货表](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L22-L38) · [抽选](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L159-L174) · [概率](../../../raw/current/scripts/tuning.lua#L8780-L8782) · [配方](../../../raw/current/scripts/recipes.lua#L997-L1006) |
| 稀有组 | 红／蓝宝石各 1 猪皮，曼德拉草 3 猪皮 | 每轮另有 25% 概率从这三项中等权抽一项，补 1。 [货表](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L39-L49) · [配方](../../../raw/current/scripts/recipes.lua#L1008-L1010) |
| 草、树枝、芦苇 | 各 1 灰烬 | 按当季表往既有额度上加指定区间，受各自上限。冬、夏只尝试草和枝。 [季节表](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L50-L69) · [草枝芦苇配方](../../../raw/current/scripts/recipes.lua#L999-L1002) |
| 月亮碎片 | 1 灰烬 | `islunarhailing` 新转为真时加 2 至 4，上限 8。停止月雹不移除已上架额度。 [月雹表](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L70-L75) · [状态回调](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L449-L460) · [配方](../../../raw/current/scripts/recipes.lua#L1012) |

- `AddWares` 算旧额度加随机数量，再按本次表项上限截住，只有正数且确有增长才登记。因此跨季的较低上限不会砍掉已有额度。重抽先忘掉所有没显式上限的表项，其他货保留余额。基础刷新间隔两日，计时到点若严格 40 范围内仍有可见活玩家，则改排 5 秒再查。工作站由第一位玩家启用时另暂停刷新与路线，最后一位结束使用或组件移除时恢复。 [补货和计时](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L146-L191) · [清除表生成](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L77-L88) · [世界间隔](../../../raw/current/scripts/tuning.lua#L8779-L8785) · [玩家范围](../../../raw/current/scripts/constants.lua#L26-L27) · [可见活玩家](../../../raw/current/scripts/simutil.lua#L159-L172) · [商人工作站回调](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L103-L119) · [启停与移除](../../../raw/current/scripts/components/prototyper.lua#L19-L66)
- 交易走[[reference/components/craftingstation|限量制作站]]。原版菜单检查玩家是否打开自己的库存、是否有材料以及当时是否已知配方，再排 `BUILD`，此时不预约额度。这些配方设 `limitedamount`，同时省略 `manufactured` 和 `getlimitedrecipecount`。实际执行因此不会走 `manufactured` 的站点门，`HasIngredients` 也不查本店余额。材料和其它执行条件仍须通过，`Builder:DoBuild` 生产物品、移除材料并尝试交给玩家库存。 [配方属性](../../../raw/current/scripts/recipes.lua#L997-L1012) · [读取属性](../../../raw/current/scripts/recipe.lua#L158-L170) · [菜单门禁](../../../raw/current/scripts/components/builder.lua#L1041-L1078) · [排动作](../../../raw/current/scripts/components/builder.lua#L629-L644) · [提交](../../../raw/current/scripts/actions.lua#L2623-L2627) · [执行门禁](../../../raw/current/scripts/components/builder.lua#L657-L688) · [材料门禁](../../../raw/current/scripts/components/builder.lua#L918-L944) · [生产与扣材料](../../../raw/current/scripts/components/builder.lua#L723-L745) · [交付](../../../raw/current/scripts/components/builder.lua#L646-L654) · [正常成功路径](../../../raw/current/scripts/components/builder.lua#L769-L793)
- 制作成功后才尝试激活玩家届时有效的 `current_prototyper`。有该配方的额度记录时，`craftingstation` 扣一份，归零忘掉配方，再由 `prototyper` 调商人的 `OnActivate`。如果前一笔已经清掉这一配方但商店还有其他货，先排好的动作若仍制作成功，可因额度记录已空而跳过扣额，站点仍有效就会发反馈。若工作站组件已经卸下，则激活也会跳过。激活时若商人已无货会拆掉工作站，再发 `dotrade` 演出事件。以上是源码路径，未验证多人同抢一份额度时的实机结果。 [成功回调](../../../raw/current/scripts/components/builder.lua#L1053-L1078) · [激活判断](../../../raw/current/scripts/components/builder.lua#L68-L74) · [扣减和忘掉](../../../raw/current/scripts/components/craftingstation.lua#L40-L55) · [清额度记录](../../../raw/current/scripts/components/craftingstation.lua#L69-L75) · [激活次序](../../../raw/current/scripts/components/prototyper.lua#L80-L87) · [商人反馈](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L113-L120)

## 读档与验证

- 组件保存配方余额、计时和路线名／索引。实体读档取消初始化补货任务，读入月雹标志后再接路线。源码有写 `islunarhailing` 的实体 `OnSave` 函数，工厂只挂读档回调；该函数不会在当前工厂保存里执行。世界就绪仍根据当前月雹状态进回调，若标志未恢复且世界正在月雹，可再走一次有上限的补货。 [实体入口](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L386-L405) · [工厂读档装配](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L524-L532) · [世界状态接线](../../../raw/current/scripts/prefabs/wanderingtrader.lua#L449-L460) · [余额](../../../raw/current/scripts/components/craftingstation.lua#L86-L104) · [路线索引](../../../raw/current/scripts/components/worldroutefollower.lua#L357-L374) · [计时](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。流浪商人新增金块、高脚鸟蛋和曼德拉草，更新各商品基准价、随机补货数量及齿轮上限 2。仅静态核对，未实机测试。
- Steam build 26474873 静态核对实体和世界生成、地标路线、显隐、货表、交易成功回调和读档。未运行多人交易、跨岸路线或舞台显隐的交错场景，也未采样随机生成点。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
