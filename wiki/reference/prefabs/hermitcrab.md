---
title: "寄居蟹隐士与珍珠（hermitcrab）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "寄居蟹隐士共享任务好感，8级起显示珍珠。好感奖励驱动商店和珍珠发放，交礼、制品采购和地图移居各有门禁。"
aliases: ["hermitcrab", "寄居蟹隐士", "珍珠", "隐士好感", "隐士贸易", "隐士重鱼", "珍珠怎么移居", "hermitcrab_coral", "hermitcrab_hairy", "hermitcrab_none", "hermitcrab_peacock", "hermitcrab_pointy"]
tags: [prefab, creature, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermitcrab.lua", "prefabs/hermithouse.lua", "map/static_layouts/hermitcrab_01.lua", "components/friendlevels.lua", "stategraphs/SGhermitcrab.lua", "brains/hermitcrabbrain.lua", "components/wagpunk_arena_manager.lua", "components/hermitcrab_relocation_manager.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/reskin_tool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 寄居蟹隐士与珍珠（hermitcrab）

## 快速判断

- 完成首次有效任务可提升所有玩家共用的隐士好感。8 级起显示「珍珠」。10 级且完成第三次修屋后，可在好感奖励结算时单独赠送一次珍珠。[好感结算](../../../raw/current/scripts/components/friendlevels.lua#L56-L75) [分段和切名](../../../raw/current/scripts/prefabs/hermitcrab.lua#L531-L535) [切名事件](../../../raw/current/scripts/prefabs/hermitcrab.lua#L735-L775) [送珍珠门禁](../../../raw/current/scripts/prefabs/hermitcrab.lua#L815-L846)
- 移居要求世界流程进入收图阶段，再交能显示目标岛地皮的 `mapscroll_tricker`。[收图与套装条件](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L849-L885) [合格地图的结算](../../../raw/current/scripts/prefabs/hermitcrab.lua#L332-L352)

## 房客与显示名

`hermitcrab` 是隐士岛上的房客。初始岛布局放置一级未完工的屋，屋通过 `spawner` 配置该房客。默认显示「寄居蟹隐士」，任务完成时好感进入高档（≥8）会加 `highfriendlevel`，从此显示「珍珠」。读档也恢复已达成的名称条件。出入屋与灯由 [[reference/prefabs/hermithouse#房客昼夜与灯|隐士之家]] 说明。[注册](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2175-L2178) [岛上初始屋](../../../raw/current/scripts/map/static_layouts/hermitcrab_01.lua#L70) [屋的生成器](../../../raw/current/scripts/prefabs/hermithouse.lua#L845) [名称取值](../../../raw/current/scripts/prefabs/hermitcrab.lua#L74-L77) [初始译名](../../../raw/current/scripts/languages/chinese_s.po#L346530-L346532) [高档译名](../../../raw/current/scripts/languages/chinese_s.po#L346595-L346597) [读档高档](../../../raw/current/scripts/prefabs/hermitcrab.lua#L452-L453) [档位](../../../raw/current/scripts/prefabs/hermitcrab.lua#L531-L535) [任务加标记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L770-L775)

### 珍珠的外观与更衣

Steam build `26797476` 的五项均是 `base_prefab = "hermitcrab"`、`type = "base"` 的 NPC 底皮：`hermitcrab_coral` 珍珠奶奶、`hermitcrab_hairy` 刺头珍珠、`hermitcrab_none` 珍珠、`hermitcrab_peacock` 美艳珍珠、`hermitcrab_pointy` 老壳珍珠。`hermitcrab_none` 的注册指向标准 `hermitcrab_build`，在更衣时选它会请求清皮。[珊瑚与刺头注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6870-L6890) [默认、美艳与老壳注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6902-L6935) [清单](../../../raw/current/scripts/prefabskins.lua#L1032-L1039) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L402195-L402222) [换皮与清除](../../../raw/current/scripts/prefabskin.lua#L3959-L3965)

五级房屋的 `groomer` 把选项写为 NPC 的换肤请求。NPC 已在 limbo 时当场处理，否则可由 Brain 回家、在房屋收纳它时处理。应用定制皮肤要求发起者仍有效，调用以其 userid 传给 `ReskinEntity`；选择 `hermitcrab_none` 会清掉皮肤及有效房屋的选择记录。普通清洁扫把的目标判定会挡下 NPC 本体。[五级更衣接线](../../../raw/current/scripts/prefabs/hermithouse.lua#L707-L736) [收纳](../../../raw/current/scripts/prefabs/hermithouse.lua#L394-L413) [回家请求](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L689-L697) [应用请求](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1780-L1804) [本体标记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1946-L1949) [扫把目标过滤](../../../raw/current/scripts/prefabs/reskin_tool.lua#L221-L223)

## 好感、赠礼与采购

- **任务与领奖。** 好感在隐士的 `friendlevels` 上维护，等级上限由十档奖励决定。修屋、种花、交礼和鱼等任务共用这份进度。已完成任务再次触发可按任务配置排奖励，等级只在首次有效完成且尚有档位时增加。任务完成后每 0.5 秒检查，等隐士出屋且有可见活玩家接近到距离小于 8，才从队列结算奖励。生成礼物后先准备抛出，抛赠动作到第 12 帧才执行实际掉出。[任务定义](../../../raw/current/scripts/prefabs/hermitcrab.lua#L49-L69) [修屋入口](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1159-L1174) [共享进度与队列](../../../raw/current/scripts/components/friendlevels.lua#L1-L12) [完成任务](../../../raw/current/scripts/components/friendlevels.lua#L56-L75) [十档](../../../raw/current/scripts/prefabs/hermitcrab.lua#L987-L998) [邻近门禁](../../../raw/current/scripts/prefabs/hermitcrab.lua#L733-L768) [活玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L90) [奖励入队待抛](../../../raw/current/scripts/prefabs/hermitcrab.lua#L716-L731) [抛赠时点](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2576-L2593)
- **交礼。** 海鱼和开裂珍珠可进入礼物分支。下雨且缺伞才接受伞，下雪且缺合格冬衣才接受符合身体槽、最低保暖和冬季保暖类型的外套。收下花沙拉就启动 10 个世界日冷却，发进食事件后移除沙拉。交回开裂珍珠会消耗它，并把 [[reference/prefabs/shellweaver|盐晶组合机]] 登记到制作站。[收礼分支](../../../raw/current/scripts/prefabs/hermitcrab.lua#L166-L210) [礼物结算](../../../raw/current/scripts/prefabs/hermitcrab.lua#L314-L331) [盐晶组合机译名](../../../raw/current/scripts/languages/chinese_s.po#L352110-L352112)
- **称重。** 海鱼以自身重量比 ≥70% 判重。四种指定重鱼各走对应季节任务和拟饵草图，其他重鱼累积五条触发重鱼任务。未达标的鱼排入待抛列表。重鱼完成标记由称重后的状态超时交给 `CompleteTask`。[阈值](../../../raw/current/scripts/tuning.lua#L5531) [鱼重与分类](../../../raw/current/scripts/prefabs/hermitcrab.lua#L247-L313) [称重结算](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2031-L2045)
- **采购和珍珠。** 处理好感 1、3、6、8 级奖励时，依次开放四档原型科技，采购使用配方入口。9 级另登记超级钓具箱配方。好感至少 10 级、第三次修屋任务完成且从未发过时，奖励结算会生成一颗独立的 [[reference/prefabs/hermit-pearl#获取与回交链|珍珠的珍珠]]，列入同批待抛赠礼。[原型科技和回调](../../../raw/current/scripts/prefabs/hermitcrab.lua#L368-L392) [1、3 级奖励](../../../raw/current/scripts/prefabs/hermitcrab.lua#L887-L911) [6、8、9 级奖励](../../../raw/current/scripts/prefabs/hermitcrab.lua#L935-L971) [钓具箱译名](../../../raw/current/scripts/languages/chinese_s.po#L352935-L352937) [首次珍珠](../../../raw/current/scripts/prefabs/hermitcrab.lua#L815-L846) [归入待抛赠礼](../../../raw/current/scripts/prefabs/hermitcrab.lua#L716-L725)

## 地图与移居

世界进入 `PEARLMAP` 且未交成时才开放地图交易。合格地图须为 `mapscroll_tricker`，带记录组件，并能在记录地图上看见目标猴岛坐标所在的地皮。合格图被消耗，触发世界流程的移居请求。不合格图排入待抛列表，行为树择机退回。[收图门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L883-L885) [指定地图与地皮](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L849-L869) [地图交付](../../../raw/current/scripts/prefabs/hermitcrab.lua#L332-L352) [待抛消费者](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L524-L528) [请求移居](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L986-L995)

世界移居器收集已登记的岛上对象，连同隐士、屋、指定设施和三个内部点位一起搬。有待搬对象时，若隐士处于实体休眠、已退入 `INLIMBO` 或缺席，移居可直接开始。她在场醒着时先标记待传送，由迁居动画发起切换。移居套装是后续商店配方，达到世界进度门槛后由商店原型器点亮时登记，部署细节见 [[reference/prefabs/hermitcrab-relocation-kit#传送接管|隐士迁居套装]]。[搬运集合与触发](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L315-L352) [动画发请求](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L991-L1002) [管理器接收](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L482-L486) [套装门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L877-L884) [商店登记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L373-L381)

## 验证记录

- 已按 Steam build 26474873 静态复核人物注册、译名、好感与送礼队列、采购层级及收图到移居的调用。各礼物和商店配方全表、住宿行为的逐状态，以及实际存档游玩未实测。
- Steam build `26797476` 定向核对五个 NPC 底皮的注册、简中键及房屋更衣、清皮和扫把目标门禁。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
