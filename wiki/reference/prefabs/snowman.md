---
title: "雪人（snowman）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "核对雪人从库存雪球滚动或叠放成形的路径，区分冬季盛宴自然刷小雪球、积雪上滚大，以及叠放碎屑、蜡封与拆解的各自条件。"
aliases: ["snowman", "snowman_debris_fx", "雪人", "大雪球", "雪人叠放碎屑", "怎么堆雪人", "雪球怎么滚大", "雪人怎么蜡封", "雪人锤掉落"]
tags: [prefab, item, fx, actions, lifecycle, loot, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/snowman.lua", "prefabs/snowball_item.lua", "prefabs/forest.lua", "components/snowballmanager.lua", "components/snowmandecoratable.lua", "actions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 雪人（snowman）

## 快速判断

- 职责与适用。`snowman` 是可滚大、叠放、装饰的重物底座。未叠放时，`small` 的基础显示名为「雪球」，`med` 与 `large` 为「大雪球」，叠放后用注册名对应的「雪人」。[显示回调](../../../raw/current/scripts/prefabs/snowman.lua#L600-L607) [回退路径](../../../raw/current/scripts/entityscript.lua#L687-L692) [注册名取名](../../../raw/current/scripts/entityscript.lua#L840-L844) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L352500-L352512)
- 优先使用。查野外雪球从哪来，见[自然刷出与滚大](#自然刷出与滚大)；查堆雪人的上限与落屑，见[叠放与装饰](#叠放与装饰)。
- 重要副作用。摧毁、普通锤击和融化分支会经过拆解流程，先处理帽子、贴饰或叠层的具体路径见[蜡封、拆解与读档](#蜡封拆解与读档)。[锤击入口](../../../raw/current/scripts/prefabs/snowman.lua#L531-L562) [融化回调](../../../raw/current/scripts/prefabs/snowman.lua#L613-L625)
- 修改边界。雪人组件在 `SetPristine` 前建立同步数据。推动、堆叠结算、掉落以及叠放碎屑的生成由主模拟执行，非专服另用本地实体绘制叠在上面的雪球。[工厂](../../../raw/current/scripts/prefabs/snowman.lua#L627-L702) [叠放回调](../../../raw/current/scripts/prefabs/snowman.lua#L404-L472)

## 注册与构造

| 注册 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `snowman` | `fn` 建立网络实体、`snowball` 动画、重物物理和双端 `snowmandecoratable`，初始为 `large`；主模拟再挂推行、蜡封、拾取／装备、锤击、融化和存档逻辑 | 一份注册承载 `small`／`med`／`large` 底座及叠好后的雪人。[工厂](../../../raw/current/scripts/prefabs/snowman.lua#L627-L715) [默认尺寸](../../../raw/current/scripts/components/snowmandecoratable.lua#L345-L361) [注册](../../../raw/current/scripts/prefabs/snowman.lua#L849-L852) |
| `snowman_debris_fx` | `debrisfxfn` 建立带 `Follower` 的网络实体，默认 `debris_large`、`FX`、`NOCLICK`，主模拟监听 `animover` 移除且禁保存 | 「雪人叠放碎屑」是效果描述，作为雪人的附属 FX 并入本页，见[叠放与装饰](#叠放与装饰)。实际生成时改播新增顶部尺寸的 `debris_<size>`，用 Follower 跟随雪人的 `snowman_ball` 符号。[工厂](../../../raw/current/scripts/prefabs/snowman.lua#L773-L800) [生成](../../../raw/current/scripts/prefabs/snowman.lua#L404-L429) [注册](../../../raw/current/scripts/prefabs/snowman.lua#L849-L852) |

## 自然刷出与滚大

1. 地表世界 `forest` 安装 `snowballmanager`。冬季盛宴启用且 `issnowing` 和 `issnowcovered` 同时为真时，管理器定期尝试在世界随机点以及不在平台上的玩家附近刷 `snowball_item`。落点筛陆地、允许地表覆盖、无近处实体且局部未达密度上限。自然生成的是可投掷的[[reference/prefabs/throwables#注册与构造|雪球物品]]，推行可将其转换为 `snowman`。[世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L691) [活动门禁](../../../raw/current/scripts/components/snowballmanager.lua#L141-L169) [落点与生成](../../../raw/current/scripts/components/snowballmanager.lua#L75-L112) [玩家周边分支](../../../raw/current/scripts/components/snowballmanager.lua#L115-L125) [调度](../../../raw/current/scripts/components/snowballmanager.lua#L193-L197)
2. `snowball_item` 开始推行时，堆叠物品取走 1 个，单个则移除，原地创建 `small` 雪人并接管推行。停止时若仍是 `small`，会还原为 `snowball_item` 并转交已有积雪量。非小型保留原实体，停止成长和滚动表现。[转换](../../../raw/current/scripts/prefabs/snowball_item.lua#L125-L147) [停止](../../../raw/current/scripts/prefabs/snowman.lua#L80-L110)
3. 成长由推行回调每 0.25 秒检查。世界状态 `issnowcovered` 须为真，所在瓦片须允许地表覆盖（未列在 `GROUND_NOGROUNDOVERLAYS`）。满足条件且 `snowlevel > 0` 时，每次加 `sqrt(snowlevel)`。`small → med` 阈值 3，`med → large` 阈值 5，每次升级重置计数。成长检查发现没有积雪或瓦片禁止地表覆盖时，也会清零并关掉滚动拖影。[成长阈值](../../../raw/current/scripts/prefabs/snowman.lua#L39-L60) [成长与清零](../../../raw/current/scripts/prefabs/snowman.lua#L137-L193)

## 叠放与装饰

- `DECORATESNOWMAN` 在 `CanStack` 和可见性检查后执行。持普通雪球或 BODY 槽正举着雪球都可走叠放。底球若是非重物的 `snowball_item`，先取走底球，再原地生成并设尺寸，最后消费用于叠放的雪球。`CanStack` 按 `small`／`med`／`large` 分别计 1／2／3 点高度，上限 6。底座蜡封、已有帽子或正在由某人装饰时会拒绝。[动作结算](../../../raw/current/scripts/actions.lua#L6137-L6190) [高度表与上限](../../../raw/current/scripts/components/snowmandecoratable.lua#L51-L103) [检查与消费](../../../raw/current/scripts/components/snowmandecoratable.lua#L457-L512)
- 主模拟收到 `OnStacksChanged("addstack")` 后，用有效的底座尺寸和各层偏移定位顶部并生成 `snowman_debris_fx`。此 FX 只负责单次表现，动画结束时自行移除。持久叠层由非专服根据同步的尺寸与偏移维护本地 Follower，装饰、拆层、读档路径各有自己的刷新入口。[落屑与叠层绘制](../../../raw/current/scripts/prefabs/snowman.lua#L386-L472) [FX 清理](../../../raw/current/scripts/prefabs/snowman.lua#L773-L800) [拆层](../../../raw/current/scripts/components/snowmandecoratable.lua#L558-L578) [读档刷新](../../../raw/current/scripts/components/snowmandecoratable.lua#L804-L823)
- `snowmandecoratable` 的装饰会话、帽子、贴饰或叠层变化会重新评估举起与推行。身上有帽、贴饰、叠层，或仍在会话中、已蜡封时，宿主移除 `pushable` 并禁止拾起；其他情况下恢复 `pushable`，正在推动期间仍禁止拾起。帽子走[[reference/prefabs/staff_lunarplant_fx#注册与构造|雪人帽跟随实体]]，贴饰详细入口见[[reference/components/snowmandecoratable#一次装饰会话|一次装饰会话]]。[资格更新](../../../raw/current/scripts/prefabs/snowman.lua#L209-L233) [宿主回调](../../../raw/current/scripts/prefabs/snowman.lua#L662-L672) [帽子与装饰动作](../../../raw/current/scripts/actions.lua#L6118-L6134)

## 蜡封、拆解与读档

- 未蜡封且已叠放或尺寸非 `small` 的雪人会挂 `waxable` 并要求喷雾。正在推行、被持有或未叠放的小底球会拒绝执行。成功时结束装饰，播放喷雾 FX，去掉 `waxable`、加 `waxedplant`、停止融化并重算推动资格。[蜡封执行](../../../raw/current/scripts/prefabs/snowman.lua#L342-L384) [配置状态](../../../raw/current/scripts/prefabs/snowman.lua#L269-L273)
- 锤击剩余工作量为正时，按帽子 → 贴饰 → 叠层 → 裸球的顺序执行首个适用分支。普通拆层时，叠在上面的小球还原成物品，中／大球重建为对应大小。小底球也还原成物品。剩余工作量为零时先卸帽、掉贴饰、按摧毁方式拆层，再执行底座破裂。融化回调用 `WorkedBy(inst, 1)` 进入 `workable`，破裂时总会生成[[reference/prefabs/snowball_shatter_fx|雪球碎裂动画]]，处于融化态时跳过该次 `DoBreakApart` 的雪球战利品。非融化态按底座大小基数 1／3／5，基数大于 1 时普通裸球锤碎有 50% 加 1，工作量归零的摧毁有 70% 减 1。[锤击与破裂](../../../raw/current/scripts/prefabs/snowman.lua#L506-L562) [数量基数](../../../raw/current/scripts/prefabs/snowman.lua#L39-L44) [拆层差异](../../../raw/current/scripts/components/snowmandecoratable.lua#L535-L572) [融化回调](../../../raw/current/scripts/prefabs/snowman.lua#L613-L625)
- 宿主保存非默认尺寸和蜡封标志，装饰组件另存叠层及偏移、贴饰和帽子数据。载入先预设尺寸，再恢复组件，最后执行宿主 `OnLoad`。未叠放的 `small` 走物品替换，其他形态在宿主加载分支按标志恢复蜡封与推动资格。装饰组件用 `"load"` 刷新，叠放碎屑要求 `"addstack"`。[宿主读写](../../../raw/current/scripts/prefabs/snowman.lua#L564-L598) [组件读写](../../../raw/current/scripts/components/snowmandecoratable.lua#L769-L824) [加载次序](../../../raw/current/scripts/entityscript.lua#L1996-L2021) [FX 门禁](../../../raw/current/scripts/prefabs/snowman.lua#L404-L429)

## 关联机制导航

| 对象 | 本页关系与入口 |
|---|---|
| `snowmandecoratable` 与 `iswaxing` | 双端挂装饰组件，尺寸、叠层及贴饰由组件 netvar 同步；客户端另监听底座尺寸和蜡封事件。见[[reference/components/snowmandecoratable#关键接口|装饰组件]]。[挂接](../../../raw/current/scripts/prefabs/snowman.lua#L643-L660) [组件网络字段](../../../raw/current/scripts/components/snowmandecoratable.lua#L345-L361) |
| `pushable`、`heavyobstaclephysics` | 主模拟推动组件按尺寸更新间距，重物物理半径刷新写入实际胶囊半径和组件半径。见[[reference/components/pushable|推行]]与[[reference/components/heavyobstaclephysics|重物物理]]。[挂接与半径](../../../raw/current/scripts/prefabs/snowman.lua#L201-L259) [工厂](../../../raw/current/scripts/prefabs/snowman.lua#L662-L690) |
| `inventoryitem`、`equippable`、`submersible`、`symbolswapdata`、`inspectable` | 主模拟库存物体不能进容器、会沉水，走重物 BODY 槽并按体型切换手持模型符号；检查状态按是否叠放区分。[尺寸刷新](../../../raw/current/scripts/prefabs/snowman.lua#L475-L504) [状态](../../../raw/current/scripts/prefabs/snowman.lua#L609-L611) [挂接](../../../raw/current/scripts/prefabs/snowman.lua#L667-L691) |
| `waxable`、`colourtweener`、`updatelooper` | 主模拟蜡封及颜色过渡，客户端淡入通过 updatelooper 处理。见[[reference/components/waxable|蜡封]]。[客户端更新](../../../raw/current/scripts/prefabs/snowman.lua#L275-L324) [蜡封挂接](../../../raw/current/scripts/prefabs/snowman.lua#L342-L384) |
| `workable`、`snowballmelting`、`lootdropper` | 主模拟注册 HAMMER 回调，融化重复调用该工作入口；`lootdropper` 在非融化破裂时动态添加。见[[reference/components/snowballmelting|融化检查循环]]。[构造](../../../raw/current/scripts/prefabs/snowman.lua#L693-L702) [掉落](../../../raw/current/scripts/prefabs/snowman.lua#L506-L529) |
| `snowball_rolling_fx`、`snowmanhat_fx` | 分别表现滚动拖影和帽子跟随，详见[[reference/prefabs/staff_lunarplant_fx#注册与构造|外围 FX 族]]。[滚动生成与清理入口](../../../raw/current/scripts/prefabs/snowman.lua#L124-L183) [同厂注册](../../../raw/current/scripts/prefabs/snowman.lua#L849-L852) |

## 验证记录

- 源码审阅。2026-11-28，Steam build `26797476`。核对两项注册、地表自然刷球、滚动转换与积雪门禁、动作叠放与叠层表现、蜡封、锤击和融化共用入口、宿主与组件加载顺序。对 `snowman` 和 `snowman_debris_fx` 在 Lua 脚本定向反查，其余命中有依赖、图鉴和注册清单。精确检索简中 `NAMES` 键，碎屑无 `SNOWMAN_DEBRIS_FX` 键。世界地皮覆盖表的全部组成、贴饰界面操作与引擎动画资源未展开。
- 游戏运行。未运行游戏，未测专服晚加入的叠层表现或同时拆层与融化时的表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
