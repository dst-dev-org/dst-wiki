---
title: "奖品摊位（carnival_prizebooth）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华奖品摊位：21 条奖票货架（12／18／24／36／48 张五档、树 TECH.CARNIVAL_PRIZESHOP_ONE）以 prototyper 制作站形式兑换；摊位本体带灯、循环 proximity 音效与鸦年华背景音乐，灯由服务端 builder 选站驱动：有效的显式选站优先，否则在 4 格内选最近的合格站；不要求打开制作栏，禁止制作时不收集，但仍会撤销该玩家在有效旧站的登记，多人共站时最后一个使用者离开才关；买一次播 use 动画；锤 1 下掉 1 个套装，拆解杖按 100% 返还 1 个。"
aliases: ["carnival_prizebooth", "carnival_prizebooth_kit", "carnival_prizebooth_kit_placer", "奖品摊位", "奖品摊位套装", "饰物馆", "Prize Booth", "Prize Booth Kit", "Trinket Trove"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_prizebooth.lua", "components/prototyper.lua", "components/builder.lua", "components/workable.lua", "components/lootdropper.lua", "components/carnivaldecor.lua", "components/activatable.lua", "prefabutil.lua", "recipes.lua", "recipes_filter.lua", "constants.lua", "tuning.lua", "actions.lua", "stategraphs/SGwilson.lua", "languages/chinese_s.po", "components/deployable.lua", "recipe.lua", "prefabs/player_classified.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 奖品摊位（carnival_prizebooth）

## 快速判断

- 职责与适用：`prefabs/carnival_prizebooth.lua` 注册三件——摊位本体 `carnival_prizebooth`（简中「奖品摊位」）、包体 `carnival_prizebooth_kit`（「奖品摊位套装」）、placer。本体不是 trader 而是**带 `prototyper` 的制作站**：选中摊位作为当前制作站后，用奖票「购买」货架条目；适合查「奖票能换什么、多少钱、怎么兑换、摊位灯为什么不亮」。[注册](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L168-L170)
- 优先使用：货架与分价见[奖品货架与分价](#奖品货架与分价)；点亮／兑换状态见[兑换交互与摊位状态](#兑换交互与摊位状态)；奖票与代币的获得与流向主章节在 [[reference/prefabs/carnival-tokens#货币流向]]，食物类奖品数值在 [[reference/prefabs/carnival-food]]。
- 重要副作用：本体**不检查活动事件**，也不要求挨着广场；套件由活动宿主售卖（活动外仍可用存下来的套件搭摊位）。灯默认关，由服务端 `builder` 每帧选站：优先使用有效的显式选站，否则从 4 格内选最近的合格站。选中摊位时登记该玩家，首次 `TurnOn` 点灯并循环 `prox_LP` 音效——`player_classified.iscraftingenabled`（默认 true，是「当前状态允许制作」的门，不是菜单开关）为假时不收集，但仍会对有效旧站调用 `TurnOff(doer)`；同一台被多人使用时逐个登记，最后一名使用者的登记移除才关灯；锤 1 下即拆，掉 1 个套装（拆解杖另按 100% 返还 1 个）。
- 修改边界：21 个奖品各自的本体行为、小游戏与宿主 AI、代币／奖票的产出不展开；本页未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnival_prizebooth`（奖品摊位） | 单工厂 `fn`：公共端 Transform／AnimState／**Light**／MiniMapEntity／SoundEmitter／Network，`SetDeploySmartRadius(DEPLOYSPACING_RADIUS[DEPLOYSPACING.DEFAULT] / 2)`、`MakeObstaclePhysics(.4)`、小地图 `carnival_prizebooth.png`（priority 5）、标签 `structure`＋`carnival_prizebooth`＋`carnivaldecor`＋`prototyper`、`MakeSnowCoveredPristine`；主模拟挂 `inspectable`（**无 `getstatus`**）、`carnivaldecor`、`lootdropper`、`prototyper`、`workable`（HAMMER 1）、`MakeSnowCovered`、`hauntable(HAUNT_TINY)`，并接管 `OnEntityWake`／`OnEntitySleep` | 灯参数：`Enable(false)`、radius 4、intensity 0.55、falloff 1.3、colour (251,240,218)/255，全部在 pristine 前设好。[构造](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L86-L153) |
| `carnival_prizebooth_kit`（奖品摊位套装） | `MakeDeployableKitItem` 第 11 形参（`stack_size`）**未传** → 无 `stackable` 组件，不可叠 | 动画 `kit_item`、bank／build 与本体同、漂浮 `{size = "med", scale = 0.77}`、燃料 `{fuelvalue = TUNING.MED_FUEL}`（`seg_time * 1.5`）；`deployable_data` 为 `DEPLOYMODE.CUSTOM`＋`custom_candeploy_fn`。[包体](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L169-L169)、[常量](../../../raw/current/scripts/tuning.lua#L1685) |
| `carnival_prizebooth_kit_placer` | `MakePlacer`（bank／build 同本体、`anim = "idle"`），`postinit_fn` 只设 `deployhelper_key = "carnival_plaza_decor"` | 摆摊位时同样会点亮附近广场树的部署辅助环；placer 不是物品。[placer](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L164-L170) |

套装由扩货后的 [[reference/prefabs/carnival-crows#良羽鸦开店与鸣铃|良羽鸦]] 出售。部署模式按套装名生成上述本地预览，玩家侧名称路由见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物]]。预览测试和主模拟复核分别接入套装的 `CUSTOM` 检查，该套装要求 `CanDeployAtPoint` 通过且落点在陆地。主模拟部署由通用回调生成摊位本体。[货源](../../../raw/current/scripts/recipes.lua#L1221) [套装专用检查](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L155-L170) [主模拟部署](../../../raw/current/scripts/components/deployable.lua#L123-L146) [生成摊位](../../../raw/current/scripts/prefabutil.lua#L67-L74)

部署限制比广场松：`custom_candeploy_fn` 只要求 `CanDeployAtPoint` 通过且落点在陆地上，**不检查广场与 `carnivalgame_part`**，因此摊位可以单独摆在任意落地位置；三件套与包体参数的通用口径见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，广场组的用例见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|本组差异]]。[限制](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L155-L162)

本体的 `prefabs` 表只声明 `carnival_prizebooth_kit`——这是加载依赖（包体由本文件同批返回），**不代表摊位会生成套件**。[依赖声明](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L10-L15)

## 兑换交互与摊位状态

兑换走「制作站」而不是 `trader`：本体的 `prototyper.trees = TUNING.PROTOTYPER_TREES.CARNIVAL_PRIZESHOP`（`CARNIVAL_PRIZESHOP = 1`），而 21 条货架配方的科技档是 `TECH.CARNIVAL_PRIZESHOP_ONE`（同样是 1 级）。摊位被选为该玩家的当前制作站时，`builder` 才采用这台摊位的科技树，满足这组货架的站台科技要求。4 格只限定默认收集的范围；若另一台合格站优先，靠近摊位不会额外获得它的科技。[选站与科技树](../../../raw/current/scripts/components/builder.lua#L254-L274) **看到不等于能买**：下单前 `builder:HasIngredients` 按配方原料逐项校验（唯一原料是奖票，12～48 张），不足时 `DoBuild` 不进入构建分支（条件不成立，函数走到底返回空值）、不走 `RemoveIngredients`，因此不扣费、也不发放奖品。[树](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L131-L135)、[科技树](../../../raw/current/scripts/tuning.lua#L1383-L1385)、[科技档](../../../raw/current/scripts/constants.lua#L1285-L1285)、[下单门禁](../../../raw/current/scripts/components/builder.lua#L657-L659)、[隐式返回](../../../raw/current/scripts/components/builder.lua#L835-L839)、[原料校验](../../../raw/current/scripts/components/builder.lua#L918-L948)、[配方区](../../../raw/current/scripts/recipes.lua#L1197-L1217)

服务端玩家 `builder` 每帧（`OnUpdate` → `EvaluateTechTrees`）评估制作站，`player_classified` 为 `nil` 时，`enabled` 直接为真。存在 `player_classified` 时，读取 `iscraftingenabled`（`net_bool`，默认 true，由 `ShowCrafting(true/false)` 维护，表示当前状态允许制作）。`enabled` 为真且没有有效 override 时，才以 `TUNING.RESEARCH_MACHINE_DIST`（4 格）`FindEntities` 收集带 `prototyper` 标签、且不带 `exclude_tags` 中任一标签的实体，结果按距离升序；随后循环取第一个**合格**者 `TurnOn` 并记为 `current_prototyper`、对余下合格站解除该玩家的登记——合格指带 `prototyper` 组件、且其 `restrictedtag` 为空或该玩家拥有该标签，缺组件、受限标签不匹配的候选被跳过而不占位，后面的候选照常接位；`enabled` 为假时根本不收集。下面几种情形要分开看：

- **不开菜单接近（无 override）**：判定不是「只看距离与 `iscraftingenabled`」，而是在本帧收集结果里取该玩家视角下首个**合格**站（跳过被 `exclude_tags` 排除、缺 `prototyper` 组件或 `restrictedtag` 不匹配的候选）；**「进入 4 格」只是必要条件**——还要它出现在本帧收集结果里、且是这个首个合格站才会 `TurnOn`。打开菜单走的是 `UsePrototyper`／`OpenCraftingMenu` 另一条链，不是 `TurnOn` 的前置。
- **附近另有一台**：没有有效 override 时，该玩家只选距离排序中的首个合格站；对余下合格站的 `TurnOff(doer)` 只撤销该玩家的登记。另一台站若仍有别的使用者，可以继续亮。这也是「进入 4 格≠一定点亮」的反例。
- **明确选站**：`builder:UsePrototyper` 把目标写进 `override_current_prototyper`，下一次评估时，需仍允许制作、目标有效且标签条件（包括限制玩家的 `restrictedtag`）通过，并通过 `CanUsePrototyper`（该摊位走默认的 4 格检查），才优先选它；任一条件不成立即清空 override，回落就近收集。
- **多人共用一台**：`prototyper.doers` 是按 doer 记的集合，第二个人 `TurnOn` 只登记、不再触发 `onturnon`；`TurnOff` 也只在 `next(self.doers) == nil` 时才真正关，所以最后一位使用者离开或换站才灭灯。
- **制作被禁**：`enabled` 为假时本轮不收集（`FindEntities` 不跑、`current_prototyper` 被清空），但收尾分支仍会因 `old_prototyper ~= self.current_prototyper` 对上一台调 `TurnOff(doer)`，把该 doer 从 `doers` 里摘掉；若它已是最后一个，`onturnoff` 当帧关灯。所以「禁止制作」不等于「什么也不做」。

`TurnOn`／`TurnOff` 分别落到本体的 `onturnon`／`onturnoff`：前者 `Light:Enable(true)`＋`SetLightOverride(0.8)`＋播 `proximity_loop`（已在 `proximity_loop`／`place`／`use` 时改为 push 一次，避免被压住的 idle 覆盖）并起 `summerevent/prizebooth/prox_LP` 循环音效名 `loop_sound`；后者关灯、还原 0、回 `idle` 并 `KillSound("loop_sound")`。[逐帧评估](../../../raw/current/scripts/components/builder.lua#L132-L134)、[enabled 取值](../../../raw/current/scripts/components/builder.lua#L236-L236)、[收集与开关](../../../raw/current/scripts/components/builder.lua#L235-L309)、[选站 override](../../../raw/current/scripts/components/builder.lua#L239-L252)、[旧站收尾 TurnOff](../../../raw/current/scripts/components/builder.lua#L339-L344)、[UsePrototyper](../../../raw/current/scripts/components/builder.lua#L428-L449)、[doers 集合](../../../raw/current/scripts/components/prototyper.lua#L36-L66)、[状态门](../../../raw/current/scripts/prefabs/player_classified.lua#L1157-L1160)、[默认 true](../../../raw/current/scripts/prefabs/player_classified.lua#L1542-L1543)、[开关实现](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L18-L43)

买成一次时 `prototyper:Activate` 回调本体的 `onactivate`：播 `use`→push `proximity_loop`，并放一次性 `summerevent/prizebooth/use`；玩家侧的动作动画由配方的 `sg_state = "give"` 决定（`ACTIONS.BUILD` 的 SG 映射取 `recipe.sg_state`）。[激活](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L45-L49)、[烘焙回调](../../../raw/current/scripts/components/prototyper.lua#L80-L87)、[sg_state](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1182-L1187)

动作动词与图标来自 `PROTOTYPER_DEFS.carnival_prizebooth`（`is_crafting_station = true`、`action_str = "TRADE"`、`filter_text = 饰物馆），`OPEN_CRAFTING` 从该表取 `action_str` 作为交互串。[站台定义](../../../raw/current/scripts/recipes.lua#L41-L41)、[取串](../../../raw/current/scripts/actions.lua#L3123-L3138)

其他状态：

- 落位 `onbuilt` 播 `place`→`idle` 并放 `summerevent/prizebooth/place`；本体没有 `savedrotation`，不记朝向。[落位](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L61-L65)
- 背景音乐：这条链只挂在**主模拟端、且只在非专服会话里成立**——构造在 L123-125 先对非主模拟端 `return inst`，到 L149-150 才把 `OnEntityWake`／`OnEntitySleep` 赋给实体；`OnEntityWake` 里再以 `not TheNet:IsDedicated()` 把专服排除，通过后起 1 秒周期任务，`UpdateGameMusic` 要求 `ThePlayer` 非空、有效且在其 `TUNING.CARNIVAL_THEME_MUSIC_RANGE`（12）内，才向 `ThePlayer` 推 `playcarnivalmusic, false`；`OnEntitySleep` 取消任务。所以纯客户端副本（提前 return）与专服（handler 内排除）都没有这条链，而且实体要先进入 wake 才起任务；任务只在这一端执行，`ThePlayer` 为空时该次什么也不推。广场的写法不同：它在客户端构造分支里直接排任务，并另在主模拟端监听 `entitywake`／`entitysleep`（[[reference/prefabs/carnival-plaza#关联机制导航]]）。[音乐](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L67-L84)、[端分界](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L123-L150)
- 装饰计分：本体只 `AddComponent("carnivaldecor")`、**没有设 `value`**，按组件默认 1 分参与广场树等级（对比礼炮 18），见 [[reference/prefabs/carnival-plaza#广场树的装饰等级]]。[计分](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L127-L129)、[默认值](../../../raw/current/scripts/components/carnivaldecor.lua#L22-L30)
- 拆除：HAMMER 1 下 → `collapse_small`（wood）＋`DropLoot()`＋`Remove()`；本体未设 `loot` 表，但默认 `droprecipeloot` 会读 `DeconstructRecipe("carnival_prizebooth", {carnival_prizebooth_kit×1})`，按 `ceil(1 × 0.5)`＝1 掉 1 个套装。[拆除](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L51-L58)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1601)

## 奖品货架与分价

21 条配方全部带 `nounlock = true`、`no_deconstruction = true`、`actionstr = "CARNIVAL_PRIZESHOP"`、`sg_state = "give"`，唯一原料是 `carnival_prizeticket`，按张数分五档。[配方区](../../../raw/current/scripts/recipes.lua#L1197-L1217)

| 张数 | 条目（注册名／配方名原文） |
|---:|---|
| 12 | `carnival_popcorn`、`carnival_seedpacket`、`carnivalfood_corntea`、`carnivaldecor_figure_kit`、`carnivaldecor_figure_kit_season2`、`carnivaldecor_figure_kit_season3` |
| 18 | `carnivalcannon_confetti_kit`、`carnivalcannon_sparkle_kit`、`carnivalcannon_streamer_kit` |
| 24 | `carnival_vest_a`、`carnivaldecor_plant_kit`、`carnivaldecor_banner_kit` |
| 36 | `carnivaldecor_eggride1_kit`～`carnivaldecor_eggride6_kit`（6 条） |
| 48 | `carnival_vest_b`、`carnival_vest_c`、`carnivaldecor_lamp_kit` |

两条需要注意的细节：

- **`carnival_popcorn` 是货架配方名。** 该配方设置 `product = "corn_cooked"` 和 `numtogive = 3`，`builder` 据此发放 3 个爆米花。查物品时用产物的注册名 `corn_cooked`。[条目](../../../raw/current/scripts/recipes.lua#L1197) [发放](../../../raw/current/scripts/components/builder.lua#L747-L784) [爆米花简中名](../../../raw/current/scripts/languages/chinese_s.po#L344445-L344447)
- 其余条目名为奖品本体或套件名（如 `carnival_seedpacket`、`carnivalfood_corntea`、`carnival_vest_a/b/c`、`carnivalcannon_*_kit`、`carnivaldecor_*_kit`），逐件行为归各物品页；食物类只有 `carnivalfood_corntea` 的数值在既有页 [[reference/prefabs/carnival-food|嘉年华食物]] 有详述。

`GetValidRecipe` 先要求 `TheNet` 存在、当前游戏模式允许该配方，再查登记表并排除 `is_deconstruction_recipe` 条目。活动门禁由 `require_special_event` 决定。21 条兑换配方都未设置该字段，鸦年华活动关闭后，既有摊位仍可在满足其余配方与兑换条件时使用。摊位套件由良羽鸦出售。活动外构造的良羽鸦会安排 0 延时移除，此检查发生在宿主构造时。[活动过滤](../../../raw/current/scripts/recipe.lua#L211-L217)、[无该字段](../../../raw/current/scripts/recipes.lua#L1197-L1217)、[宿主构造期自毁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)

`recipes_filter.lua` 把这 21 条按「summer carnival prize shop」分组登记，仅用于制作栏归类显示。[登记](../../../raw/current/scripts/recipes_filter.lua#L802-L823)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`prototyper` | 本体唯一的交互组件：`trees = CARNIVAL_PRIZESHOP`，接管 `onturnon`／`onturnoff`／`onactivate`；构造时自行加 `prototyper` 标签（本体 pristine 也补了） | 仅主模拟；玩家侧由 `builder` 每帧推动 | [[reference/components/prototyper]]；[接线](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L131-L135) |
| 组件：`builder`（玩家侧） | 允许制作且没有有效 override 时，在 4 格内选最近的合格 `prototyper`（与菜单开关无关）；购买时消耗奖票 | 主模拟玩家；没有 `player_classified` 时 `enabled` 为真，有 `player_classified` 且 `iscraftingenabled` 为假时不收集，`current_prototyper` 清空后仍可对有效旧站 `TurnOff(doer)`；有效 override 优先 | [[reference/components/builder]]；[收集](../../../raw/current/scripts/components/builder.lua#L254-L309)、[收尾](../../../raw/current/scripts/components/builder.lua#L339-L344) |
| 组件：`carnivaldecor` | 只登记不设值 → 1 分 | 主模拟，非 `POPULATING` 时 0 帧后向 8 格内广场树计数 | [[reference/components/carnivaldecor]]；[接线](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L127-L128) |
| 组件：`workable`／`lootdropper` | HAMMER 1 下拆除；未设 `loot`，默认 `droprecipeloot` 按拆解配方掉 1 个套装 | 主模拟 | [[reference/components/workable]]、[[reference/components/lootdropper]]；[拆除](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L139-L142) |
| Light（引擎） | radius 4／intensity 0.55／falloff 1.3／colour (251,240,218)，初始关；由 `onturnon`／`onturnoff` 开关 | 双端（Light 由引擎复制），驱动端在主模拟 | [参数](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L99-L103) |
| API：`PROTOTYPER_DEFS.carnival_prizebooth` | 决定 `action_str = "TRADE"`、`is_crafting_station = true`、`filter_text`（简中「饰物馆」） | 客户端 UI 读该表 | [定义](../../../raw/current/scripts/recipes.lua#L41-L41)、[取串](../../../raw/current/scripts/actions.lua#L3123-L3127) |
| API：`CARNIVAL_PRIZESHOP` 标签页 | `constants.lua` 的 TABS 条目（`crafting_station = true`、`shop = true`、图标 `tab_prizebooth.tex`） | 静态数据；制作栏 UI（Wiki 待建） | [TABS](../../../raw/current/scripts/constants.lua#L1552-L1552) |
| 关联 Prefab：`carnival_prizeticket` | 21 条货架的唯一原料（12～48 张） | 兑换时被 `ConsumeIngredients` 消耗 | [[reference/prefabs/carnival-tokens#货币流向]]；[配方区](../../../raw/current/scripts/recipes.lua#L1197-L1217) |
| 关联 Prefab：`carnival_plaza` | 摊位的 placer 设 `carnival_plaza_decor` 辅助键（**本体不带** `deployhelper_key`）；摊位只给广场贡献 1 装饰分 | 双端（辅助环在非专服端） | [[reference/prefabs/carnival-plaza#广场树的装饰等级]]；[placer](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L164-L166) |
| 关联 Prefab：`carnival_host` | 摊位套件的**商家**（货品是 `carnival_prizebooth_kit`，配方 `CARNIVAL_HOSTSHOP_THREE`，1 金块＋3 种子，无 `require_special_event`）；宿主只在**构造期**判定活动，活动外构造即排 0 帧自毁 | 主模拟；活动结束后已在世界的宿主不即时消失，读档重建时才消失 | [配方行](../../../raw/current/scripts/recipes.lua#L1221)、[自毁条件](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214) |
| 关联 Prefab：`collapse_small` | 拆除时落点生成并 `SetMaterial("wood")` | 主模拟 | [调用](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L52-L54) |
| 资源 | 本体与包体都声明 `anim/carnival_prizebooth.zip`（两个 assets 表内容相同）；音效 `summerevent/prizebooth/place|use|prox_LP` | 包内容未解包 | [assets](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L3-L13) |
| 名称 | `STRINGS.NAMES.CARNIVAL_PRIZEBOOTH`＝奖品摊位、`CARNIVAL_PRIZEBOOTH_KIT`＝奖品摊位套装 | 显示名按 prefab 名取 | [两键](../../../raw/current/scripts/languages/chinese_s.po#L343325-L343332) |

## 常见陷阱与限制

- **误区：摊位是 trader，「给票」换奖品**。本体没有 `trader` 组件，兑换走 `prototyper` 制作站（奖票是配方原料，由 `builder` 消耗）；把摊位按商人写会漏掉制作栏、科技树与 `sg_state` 整条链。[构造](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L127-L142)
- **误区：灯要靠打开制作栏才亮／灯一直亮**。`Light:Enable(false)` 起步，服务端 `builder` 在允许制作时优先选有效的显式站，否则在 4 格内选最近的合格站并调用 `TurnOn(doer)`；没有打开菜单不妨碍点亮，但距离达标也不保证选中摊位；强度 0.55、半径 4，是摊位照明而非可用光源。灯也不会因某一位玩家走开就立刻灭：`prototyper` 按 doer 记集合，最后一个使用者离开或换站才 `TurnOff` 回 `idle`；这盏是该玩家的选中站，别的玩家可能点亮另一台；制作被禁时虽然不收集，旧站仍会收到一次 `TurnOff(doer)`。[灯](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L18-L43)、[收集](../../../raw/current/scripts/components/builder.lua#L254-L309)、[收尾](../../../raw/current/scripts/components/builder.lua#L339-L344)、[doers](../../../raw/current/scripts/components/prototyper.lua#L52-L66)
- **边界：摊位不检查活动，活动后仍能兑换**。本页没有 `IsSpecialEventActive`，21 条货架配方也没有 `require_special_event`，所以活动结束后存下来的摊位照旧能兑换。门禁要分**货品**与**商家**：货品侧（21 条兑换）不看活动；商家侧是活动宿主，宿主只在**构造期**判活动——活动外构造的宿主排 0 延迟自毁，但活动结束后已在世界里的宿主不会被这条删掉，其货架配方同样没有活动过滤。奖票也另算：小乌鸦的投喂奖励回调没有活动门禁（见 [[reference/prefabs/carnival-cannons#常见陷阱与限制]]）。本页不承诺「活动外一定没票、一定不能买」。[构造](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L86-L153)、[活动过滤](../../../raw/current/scripts/recipe.lua#L211-L217)、[宿主构造期自毁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)
- **边界：摊位给广场只加 1 分**。`carnivaldecor` 的 `value` 未赋值，取组件默认 1；想升广场等级应当买礼炮（18）／装饰（24）／蛋骑（36）／灯（48）。[默认值](../../../raw/current/scripts/components/carnivaldecor.lua#L22-L30)
- **边界：包体不可堆叠，但拆除返还 1 个套装**。包体没传 `stack_size` → 没有堆叠组件；锤掉摊位出 `collapse_small`，并按默认 `droprecipeloot` 掉 1 个套装，拆解杖按 100% 返还 1 个，所以原地重摆不必再买。补买仍走宿主（1 金块＋3 种子，`CARNIVAL_HOSTSHOP_THREE`）。[包体](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L169-L169)、[拆除](../../../raw/current/scripts/prefabs/carnival_prizebooth.lua#L51-L58)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1601)
- **边界：货架条目名不都是物品注册名**。`carnival_popcorn` 无同名 prefab，产物是 3 个 `corn_cooked`；按条目名去查物品页会落空。[条目](../../../raw/current/scripts/recipes.lua#L1197)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行实读 carnival_prizebooth.lua 全文；核验三件套注册与包体参数、部署限制、Light 参数与开关分支、prototyper 树与回调、`PROTOTYPER_DEFS` 与 `OPEN_CRAFTING` 取串、`sg_state` 的 SG 映射、拆除的 `droprecipeloot` 返还路径、音乐推送、21 条配方逐条抄录与分价计数；跨文件核验 `builder:EvaluateTechTrees` 的收集与 `TurnOn`／`TurnOff`、`iscraftingenabled` 门控、`prototyper:Activate`、`numtogive` 发放、`GetValidRecipe` 的活动过滤与 TABS 静态项。另核：`builder:OnUpdate`→`EvaluateTechTrees` 的逐帧调用点、`iscraftingenabled` 的写入方（`player_classified.ShowCrafting`）、没有有效 override 时才取最近的合格站，货架使用实际选中站的科技树、`iscraftingenabled` 为假时不收集但收尾仍对旧站 `TurnOff(doer)`、`override_current_prototyper` 选站分支、`prototyper.doers` 的「最后一个使用者才关」语义，以及「货品侧无活动过滤／商家侧只在构造期判活动」的区分。未覆盖：奖品本体（雕塑／蛋骑／灯／围巾等）各自的行为、制作栏 UI 实际渲染、动画时长、活动结束到宿主消失后的实战路径、运行验证。
- Steam buildid 26797476 定向核验套装货源、placer 注册与消费、摊位专用的 `CUSTOM` 部署检查、配方过滤及制作门的 `nil` 回退。
- 游戏运行：未运行游戏；validation 保持 source-reviewed。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
