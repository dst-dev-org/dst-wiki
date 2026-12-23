---
title: 暴食作物、种子与种子包
created: 2026-11-28
updated: "2026-12-20"
type: prefab
summary: 核对暴食种子包与作物的注册、商店配方、播种动作及产物例外，并定位事件服务端负责的转换。
aliases: [quagmire_carrot, quagmire_carrot_cooked, quagmire_carrot_leaf, quagmire_carrot_planted, quagmire_garlic, quagmire_garlic_cooked, quagmire_garlic_leaf, quagmire_garlic_planted, quagmire_onion, quagmire_onion_cooked, quagmire_onion_leaf, quagmire_onion_planted, quagmire_planted_soil_back, quagmire_planted_soil_front, quagmire_potato, quagmire_potato_cooked, quagmire_potato_leaf, quagmire_potato_planted, quagmire_seeds_1, quagmire_seeds_2, quagmire_seeds_3, quagmire_seeds_4, quagmire_seeds_5, quagmire_seeds_6, quagmire_seeds_7, quagmire_tomato, quagmire_tomato_cooked, quagmire_tomato_leaf, quagmire_tomato_planted, quagmire_turnip, quagmire_turnip_cooked, quagmire_turnip_leaf, quagmire_turnip_planted, quagmire_wheat, quagmire_wheat_leaf, quagmire_wheat_planted, quagmire_seedpacket, quagmire_seedpacket_1, quagmire_seedpacket_2, quagmire_seedpacket_3, quagmire_seedpacket_4, quagmire_seedpacket_5, quagmire_seedpacket_6, quagmire_seedpacket_7, quagmire_seedpacket_mix, 农作物, 腐烂的农作物, 蓝色种子包, 毛茸茸种子包, 带刺种子包, 尖形种子包, 圆形种子包, 椭圆形种子包, 种子荚包, 什锦种子包, 暴食播种, 暴食胡萝卜, 暴食大蒜, 暴食洋葱, 暴食土豆, 暴食番茄, 暴食大萝卜, 暴食小麦]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: [prefabs/quagmire_plantables.lua, prefabs/quagmire_seedpackets.lua, prefabs/plant_normal.lua, prefablist.lua, gamelogic.lua, entityscript.lua, mainfunctions.lua, constants.lua, languages/chinese_s.po, prefabs/quagmire.lua, prefabs/quagmire_traders.lua, prefabs/quagmire_mealingstone.lua, recipe.lua, components/builder.lua, components/playercontroller.lua, componentactions.lua, actions.lua, map/static_layout.lua, map/static_layouts/events/quagmire_kitchen.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食作物、种子与种子包

## 快速判断

- 暴食把种子包、散种、农作物本体、叶片和生熟食材注册为不同 Prefab。查包的配方与散种对应关系看[种子包与散种](#种子包与散种)，查小麦与胡萝卜的例外看[作物与产物](#作物与产物)。
- 播种入口 `PLANTSOIL` 先从背包取出种子，再按种子组件尝试种植，未成功则交还该物品。目标是带 `soil` 标签的实体，见[[reference/prefabs/quagmire-planting-tools#开垦与播种交接|暴食种植工具与土堆]]。[动作执行](../../../raw/current/scripts/actions.lua#L4735-L4751)
- 暴食世界初始化替换配方表。种子包交易、磨小麦和场景预置土豆有各自入口。种子实际拆包、播种转换、成长与收获由事件服务端接手，使用条件见[[reference/prefabs/event-dependencies#旧模式入口与世界选择]]和本页[事件服务端边界](#事件服务端边界)。[配方替换](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188) [服务端装配](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L175-L194)

## 注册与构造

两个加载文件列于 `PREFABFILES`，前端和后端的加载流程都包含从该表调用 `LoadPrefabFile` 的分支。以下为工厂返回的注册族，动作能否执行还取决于实体的主模拟装配。[加载文件](../../../raw/current/scripts/prefablist.lua#L1002) [种子包加载文件](../../../raw/current/scripts/prefablist.lua#L1014) [前端加载](../../../raw/current/scripts/gamelogic.lua#L234-L239) [后端加载](../../../raw/current/scripts/gamelogic.lua#L257-L262)

### 作物与产物

`PRODUCT_VALUES` 决定作物族，循环为每项构造植株、叶片、生料，且有 `cooked` 配置时才构造熟料。下表叶片／球茎栏是动画符号组编号，对应各工厂隐藏其他变体的规则。[变体选择](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L113-L129) [注册循环](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L413-L425)

| 产物简中名 | 生料／熟料 | 植株／叶片 | 叶片／球茎与名称证据 |
|---|---|---|---|
| 大萝卜／烤大萝卜 | `quagmire_turnip`／`quagmire_turnip_cooked` | `quagmire_turnip_planted`／`quagmire_turnip_leaf` | 1／1。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L15-L20) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351180-L351187) |
| 大蒜／烤大蒜 | `quagmire_garlic`／`quagmire_garlic_cooked` | `quagmire_garlic_planted`／`quagmire_garlic_leaf` | 1／1。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L23-L28) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350680-L350687) |
| 洋葱／烤洋葱 | `quagmire_onion`／`quagmire_onion_cooked` | `quagmire_onion_planted`／`quagmire_onion_leaf` | 1／1。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L31-L36) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350790-L350797) |
| 胡萝卜／烤胡萝卜 | `quagmire_carrot`／`quagmire_carrot_cooked` | `quagmire_carrot_planted`／`quagmire_carrot_leaf` | 1／1。生、熟料分别覆写显示名为 `carrot`、`carrot_cooked`，两个暴食注册名保留。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L39-L44) [译名](../../../raw/current/scripts/languages/chinese_s.po#L343390-L343397) |
| 土豆／烤土豆 | `quagmire_potato`／`quagmire_potato_cooked` | `quagmire_potato_planted`／`quagmire_potato_leaf` | 2／2。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L47-L52) [译名](../../../raw/current/scripts/languages/chinese_s.po#L350885-L350892) |
| 番茄／烤番茄 | `quagmire_tomato`／`quagmire_tomato_cooked` | `quagmire_tomato_planted`／`quagmire_tomato_leaf` | 2／2。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L55-L60) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351160-L351167) |
| 小麦 | `quagmire_wheat`（本族无熟料注册） | `quagmire_wheat_planted`／`quagmire_wheat_leaf` | 3／3。生料启用 `show_spoilage`，工厂的 `cancook` 为假。[数据](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L63-L68) [标签](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L323-L335) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351190-L351192) |

植株和叶片都是联网实体，主客端共用 `grow_small` 初始动画。植株带 `plantedsoil` 与 `fertilizable`，依据 `_rotten` 同步值用 `PLANT_NORMAL`（农作物）或 `QUAGMIRE_ROTTEN_CROP`（腐烂的农作物）作显示名。远端叶片复制后若父实体对应同植株名，把自身登记到父实体的 `highlightchildren`；叶片主端设置 `persists = false`。两个额外注册 `quagmire_planted_soil_front`、`quagmire_planted_soil_back` 用 `MakeSoilFn` 构造前后土层，带 `DECOR`、`NOCLICK` 且主端不持久化。[植株状态](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L133-L152) [植株构造](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L154-L189) [叶片构造](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L199-L240) [土层构造](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L250-L281) [土层注册](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L407-L410) [正常名](../../../raw/current/scripts/languages/chinese_s.po#L349790-L349792) [腐烂名](../../../raw/current/scripts/languages/chinese_s.po#L350915-L350917)

旧农场的 `plant_normal` 由独立工厂注册。暴食植株在未腐烂时借用其显示名键，各自保留表中的 `quagmire_*_planted` 注册名。[旧农场工厂](../../../raw/current/scripts/prefabs/plant_normal.lua#L287) [旧农场注册](../../../raw/current/scripts/prefabs/plant_normal.lua#L321) [暴食覆写](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L133-L135) [暴食注册](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L194)

生料的 `cookable`、`quagmire_stewable` 由熟料配置共同门控，熟料工厂始终预加 `quagmire_stewable`。生熟料各自在主模拟把作物键和显示名覆写参数交给事件回调，覆写的含义是改显示名及描述查找键。[生料](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L289-L307) [生料标签与后置](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L323-L349) [熟料后置](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L381-L402) [覆写语义](../../../raw/current/scripts/entityscript.lua#L846-L849)

### 种子包与散种

`QUAGMIRE_NUM_SEEDS_PREFABS = 7`。散种按编号调用 `MakeSeed`，七名共用植株依赖表。种子包按同一上限生成七个单一编号包，另有无参通用包 `quagmire_seedpacket` 和 `quagmire_seedpacket_mix`。通用包声明灰烬及开包特效，单一编号包声明通用包和同号散种，什锦包声明通用包及全部七种散种。[数量](../../../raw/current/scripts/constants.lua#L2663) [散种工厂](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L89-L108) [散种循环](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L413-L425) [种子包依赖](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L10-L28) [种子包注册](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L66-L77)

| 种子包 | 简中显示名 | 同号散种／包声明的候选 | 暴食配方标签页 |
|---|---|---|---|
| `quagmire_seedpacket_1` | 蓝色种子包 | `quagmire_seeds_1`（蓝色种子） | 鱼人商人 1 |
| `quagmire_seedpacket_2` | 毛茸茸种子包 | `quagmire_seeds_2`（毛茸茸的种子） | 鱼人商人 1 |
| `quagmire_seedpacket_3` | 带刺种子包 | `quagmire_seeds_3`（带刺的种子） | 鱼人商人 2 |
| `quagmire_seedpacket_4` | 尖形种子包 | `quagmire_seeds_4`（尖形种子） | 鱼人商人 1 |
| `quagmire_seedpacket_5` | 圆形种子包 | `quagmire_seeds_5`（圆形种子） | 鱼人商人 1 |
| `quagmire_seedpacket_6` | 椭圆形种子包 | `quagmire_seeds_6`（椭圆形种子） | 鱼人商人 1 |
| `quagmire_seedpacket_7` | 种子荚包 | `quagmire_seeds_7`（种子荚） | 鱼人商人 2 |
| `quagmire_seedpacket_mix` | 什锦种子包 | 上述七名 | 鱼人商人 1 |

表中包名称取 `displaynamefn` 动态读取的 `STRINGS.NAMES.QUAGMIRE_SEEDPACKET_*`（`_id > 0` 取编号，其他取 `MIX`），散种取各自注册名对应的名字键。各编号及什锦工厂在主客端分界前把实体 Prefab 名设成 `quagmire_seedpacket`，Lua 生成入口优先保留工厂写入的实体名。主模拟把注册时的 `id` 交事件回调，`_id` 的实际设值和读档恢复留给服务端取证。[名字与同步](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L6-L10) [通用实体名与后置](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L44-L63) [显示名回调](../../../raw/current/scripts/entityscript.lua#L687-L691) [生成入口](../../../raw/current/scripts/mainfunctions.lua#L387-L405) [包和散种译文](../../../raw/current/scripts/languages/chinese_s.po#L351035-L351107)

## 关联机制导航

| 类型／对象 | 本族的接线、消费者与条件 | 入口 |
|---|---|---|
| 配方／鱼人商人 | 暴食世界的 `common_postinit` 重建配方表。单一和什锦包的配方各用 1 枚 `quagmire_coin1`，默认产物为配方同名 Prefab。两种商人设置对应 `quagmire_shoptab`，玩家控制器处理查看目标的动作时可据此发出对应 UI 事件。通用包在这两组商店配方中无同名条目。 | [配方替换](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L188) [商人 1](../../../raw/current/scripts/prefabs/quagmire.lua#L226-L232) [商人 2](../../../raw/current/scripts/prefabs/quagmire.lua#L235-L238) [配方产物](../../../raw/current/scripts/recipe.lua#L98) [商人 1 装配](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L71-L84) [商人 2 装配](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L87-L98) [UI 入口](../../../raw/current/scripts/components/playercontroller.lua#L4880-L4889) |
| 配方执行／磨石 | 通过公共 `Builder:DoBuild` 校验并到达非 `manufactured` 的生成分支时，以 `recipe.product` 构造对应的包或加工产物。磨石同一配方页明确消费 2 个 `quagmire_wheat` 换 1 个 `quagmire_flour`，磨石工厂将该产物列入 `WARES` 并交事件后置。商人库存及磨石专有启用条件仍要查事件代码。 | [建造入口](../../../raw/current/scripts/components/builder.lua#L657-L677) [生成分流](../../../raw/current/scripts/components/builder.lua#L712-L727) [小麦配方](../../../raw/current/scripts/prefabs/quagmire.lua#L185-L188) [默认产量](../../../raw/current/scripts/recipe.lua#L131-L134) [磨石货品](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L11-L20) [磨石页签与后置](../../../raw/current/scripts/prefabs/quagmire_mealingstone.lua#L47-L55) |
| `UNWRAP`／`unwrappable`、开包 FX | 包在共用构造时预加 `bundle`、`unwrappable`。玩家开包动作在主模拟另要求 `unwrappable` 组件及 `canbeunwrapped` 后才调用 `Unwrap`。`quagmire_seedpacket_unwrap` 是工厂依赖声明。 | [标签与后置](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L44-L63) [动作](../../../raw/current/scripts/actions.lua#L4382-L4389) [[reference/components/unwrappable#关键接口]]、[[reference/prefabs/bundle_unwrap#注册与构造]] |
| `quagmire_plantable` 与 `quagmire_fertilizable` | 玩家活动播种候选要求持有对象注册对应组件动作。种下去时调用种子 `Plant`，失败归还种子。施肥候选可读植株的 `fertilizable`，执行仍要求施肥物及目标的实际组件。 | [[reference/prefabs/quagmire-planting-tools#开垦与播种交接]]、[[reference/prefabs/quagmire-planting-tools#施肥与读书]] |
| `cookable` 与 `quagmire_stewable` | 散种预加 `cookable`。公共烹调入口检查目标 `cooker` 和实际 `CanCook`，标签至多提供候选。炖煮容器动作另有读取 `quagmire_stewable` 的分支。 | [散种标签](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L89-L103) [烹调候选](../../../raw/current/scripts/componentactions.lua#L1105-L1112) [烹调执行](../../../raw/current/scripts/actions.lua#L2014-L2040) [容器候选](../../../raw/current/scripts/componentactions.lua#L1385-L1391) |
| 世界生成／`quagmire_potato_planted` | 暴食起始布局把土豆植株列为放置项。部分条目的 `data.worldgen_planted` 值为字符串 `"true"`，转换时写为嵌套的布尔值。通过布局放置、记录过滤与生成有效性检查的实体会收到这份数据。该字段如何影响实际成熟状态待事件服务端核验。 | [布局示例](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L5138-L5147) [属性转换](../../../raw/current/scripts/map/static_layout.lua#L93-L101) [[reference/prefabs/quagmire-trees-and-spices#起始布局与生成]] |

## 常见陷阱与限制

### 事件服务端边界

- 可见端的种子、植株、食材及种子包工厂在主模拟调用 `event_server_data`，它将模块路径拼成 `quagmire_event_server/<path>`，首次取用经 `requireeventfile` 加载并缓存。快照缺该目录。散种工厂拿到编号与全部植株依赖，植株工厂拿到作物键与该作物的产物依赖，生料工厂拿到作物键和能否熟制。具体挂载、`Plant` 的植株选名、成长结算、采摘回填及熟制回调位于服务端分界之后。[加载器](../../../raw/current/scripts/entityscript.lua#L77-L86) [种子后置](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L97-L108) [植株后置](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L144-L151) [作物转换入口](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L181-L194) [生料后置](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L338-L349)
- 植株工厂将两个土层和叶片列为依赖，主模拟调用植株事件后置。客户端复制叶片时若已有匹配的植株父级，回调会登记高亮。土层与叶片自身的主模拟构造均设 `persists = false`。主模拟在哪个回调生成子件、建立父子关系及销毁，仍待核验。[土层与叶片依赖](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L144-L152) [植株后置接口](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L181-L194) [叶片读取父级](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L199-L203) [叶片端分界](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L234-L240) [土层端分界](../../../raw/current/scripts/prefabs/quagmire_plantables.lua#L275-L281)
- 什锦配置列出七名为依赖，具体抽样、数量和开包特效的触发位置待事件服务端核验。[包依赖](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L10-L28) [后置调用](../../../raw/current/scripts/prefabs/quagmire_seedpackets.lua#L55-L63)

## 验证记录

- 源码审阅（Steam buildid 26797476）覆盖 45 个注册、简中名字路径、公共动作、种子包和小麦配方、预置土豆入口。
- 未覆盖事件服务端的种子编号到作物键映射、拆包数量、成长与腐烂计时、收割替换、保质／堆叠配置及实际结算。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
