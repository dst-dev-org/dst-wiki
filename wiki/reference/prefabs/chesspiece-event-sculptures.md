---
title: "动物、节庆与装饰棋型（chesspiece）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "13 款可搬运雕塑的草图来源：锚雕塑走航海科技，月蛾与“月亮” 雕塑走三级天体科技，其余十张在八座已供奉的专属神龛以幸运金块制作。把草图交给要使用的陶轮后，再选原料雕刻成品。"
aliases:
  - "chesspiece_anchor"
  - "chesspiece_anchor_builder"
  - "chesspiece_anchor_marble"
  - "chesspiece_anchor_moonglass"
  - "chesspiece_anchor_stone"
  - "chesspiece_beefalo"
  - "chesspiece_beefalo_builder"
  - "chesspiece_beefalo_marble"
  - "chesspiece_beefalo_moonglass"
  - "chesspiece_beefalo_stone"
  - "chesspiece_butterfly"
  - "chesspiece_butterfly_builder"
  - "chesspiece_butterfly_marble"
  - "chesspiece_butterfly_moonglass"
  - "chesspiece_butterfly_stone"
  - "chesspiece_carrat"
  - "chesspiece_carrat_builder"
  - "chesspiece_carrat_marble"
  - "chesspiece_carrat_moonglass"
  - "chesspiece_carrat_stone"
  - "chesspiece_catcoon"
  - "chesspiece_catcoon_builder"
  - "chesspiece_catcoon_marble"
  - "chesspiece_catcoon_moonglass"
  - "chesspiece_catcoon_stone"
  - "chesspiece_clayhound"
  - "chesspiece_clayhound_builder"
  - "chesspiece_clayhound_marble"
  - "chesspiece_clayhound_moonglass"
  - "chesspiece_clayhound_stone"
  - "chesspiece_claywarg"
  - "chesspiece_claywarg_builder"
  - "chesspiece_claywarg_marble"
  - "chesspiece_claywarg_moonglass"
  - "chesspiece_claywarg_stone"
  - "chesspiece_kitcoon"
  - "chesspiece_kitcoon_builder"
  - "chesspiece_kitcoon_marble"
  - "chesspiece_kitcoon_moonglass"
  - "chesspiece_kitcoon_stone"
  - "chesspiece_manrabbit"
  - "chesspiece_manrabbit_builder"
  - "chesspiece_manrabbit_marble"
  - "chesspiece_manrabbit_moonglass"
  - "chesspiece_manrabbit_stone"
  - "chesspiece_moon"
  - "chesspiece_moon_builder"
  - "chesspiece_moon_marble"
  - "chesspiece_moon_moonglass"
  - "chesspiece_moon_stone"
  - "chesspiece_yotd"
  - "chesspiece_yotd_builder"
  - "chesspiece_yotd_marble"
  - "chesspiece_yotd_moonglass"
  - "chesspiece_yotd_stone"
  - "chesspiece_yoth"
  - "chesspiece_yoth_builder"
  - "chesspiece_yoth_marble"
  - "chesspiece_yoth_moonglass"
  - "chesspiece_yoth_stone"
  - "chesspiece_yots"
  - "chesspiece_yots_builder"
  - "chesspiece_yots_marble"
  - "chesspiece_yots_moonglass"
  - "chesspiece_yots_stone"
  - "锚雕塑"
  - "皮弗娄牛雕塑"
  - "月蛾雕塑"
  - "胡萝卜鼠雕塑"
  - "浣猫雕塑"
  - "猎犬雕塑"
  - "座狼雕塑"
  - "小浣猫雕塑"
  - "兔人雕塑"
  - "“月亮” 雕塑"
  - "月亮雕塑"
  - "起点塔雕塑"
  - "镀金骑士雕塑"
  - "镀金洞穴蠕虫雕塑"
  - "动物雕塑"
  - "新年雕塑"
  - "神龛兑换雕塑草图"
tags: [prefab, item, equipment, recipe, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/chesspieces.lua", "languages/chinese_s.po", "entityscript.lua", "prefabs/sketch.lua", "prefabs/sculptingtable.lua", "recipes.lua", "recipe.lua", "constants.lua", "tuning.lua", "simutil.lua", "gamelogic.lua", "components/builder.lua", "components/prototyper.lua", "components/inventory.lua", "components/container.lua", "actions.lua", "bufferedaction.lua", "prefabs/seafaring_prototyper.lua", "prefabs/books.lua", "prefabs/moonrockseed.lua", "prefabs/moon_altar.lua", "prefabs/wargshrine.lua", "prefabs/yotc_carratshrine.lua", "prefabs/yotb_beefaloshrine.lua", "prefabs/yot_catcoonshrine.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/yotd_dragonshrine.lua", "prefabs/yots_snakeshrine.lua", "prefabs/yoth_knightshrine.lua", "stategraphs/SGshadow_chesspieces.lua", "components/mightygym.lua", "widgets/redux/craftingmenu_details.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 动物、节庆与装饰棋型（chesspiece）

## 快速判断

- 本页 13 款造型的成品都为可搬运重物，以各自的草图开启陶轮配方。查锚、月蛾和“月亮” 雕塑见[航海与天体草图](#航海与天体草图)，查动物与节庆造型见[神龛供奉草图](#神龛供奉草图)。[重物构造](../../../raw/current/scripts/prefabs/chesspieces.lua#L326-L348) [草图映射示例](../../../raw/current/scripts/prefabs/sketch.lua#L18-L23)
- 制作草图时由建造者交付一件库存物品。再把草图交给准备使用的陶轮，陶轮才记住对应的 `_builder` 配方。雕刻中转、材质、取件与失败分支见 [[reference/prefabs/chesspiece-sculptures#共享雕刻工厂|共享雕刻工厂]]。[产物生成](../../../raw/current/scripts/components/builder.lua#L723-L743) [普通单件交付](../../../raw/current/scripts/components/builder.lua#L769-L771) [陶轮记配方](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L28)
- 本组造型均设 `moonevent=false`。原版按 `chess_moonevent` 标签选取咆哮目标，模组直接发事件会绕过该筛选，详见[关联机制导航](#关联机制导航)。[造型配置](../../../raw/current/scripts/prefabs/chesspieces.lua#L31-L37) [标签装配](../../../raw/current/scripts/prefabs/chesspieces.lua#L302-L311) [咆哮筛选](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L75-L83)

## 注册与构造

每行五个注册归同一造型。工厂逐造型返回本名 `makepiece(p)`、中转 `makebuilder(p)` 与三个指定材质的 `makepiece(p, m)`。本名及三种材质成品在 pristine 分界前使用同一个无材质后缀的实体名，从 `STRINGS.NAMES.CHESSPIECE_<造型>` 取得基础显示名。表中写的是成品名，草图的显示路径另见下节。[材质表](../../../raw/current/scripts/prefabs/chesspieces.lua#L76-L82) [成品命名](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L320) [基础显示名](../../../raw/current/scripts/entityscript.lua#L687-L691) [构造取名](../../../raw/current/scripts/entityscript.lua#L840-L843) [注册工厂](../../../raw/current/scripts/prefabs/chesspieces.lua#L382-L383) [注册循环](../../../raw/current/scripts/prefabs/chesspieces.lua#L424-L438)

| 成品名 | 本页承接的五个注册 | 造型数据与翻译键 |
|---|---|---|
| 锚雕塑 | `chesspiece_anchor`、`chesspiece_anchor_builder`、`chesspiece_anchor_marble`、`chesspiece_anchor_moonglass`、`chesspiece_anchor_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L34) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343610-L343617) |
| 皮弗娄牛雕塑 | `chesspiece_beefalo`、`chesspiece_beefalo_builder`、`chesspiece_beefalo_marble`、`chesspiece_beefalo_moonglass`、`chesspiece_beefalo_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L37) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343675-L343682) |
| 月蛾雕塑 | `chesspiece_butterfly`、`chesspiece_butterfly_builder`、`chesspiece_butterfly_marble`、`chesspiece_butterfly_moonglass`、`chesspiece_butterfly_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L33) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343710-L343717) |
| 胡萝卜鼠雕塑 | `chesspiece_carrat`、`chesspiece_carrat_builder`、`chesspiece_carrat_marble`、`chesspiece_carrat_moonglass`、`chesspiece_carrat_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L36) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343725-L343732) |
| 浣猫雕塑 | `chesspiece_catcoon`、`chesspiece_catcoon_builder`、`chesspiece_catcoon_marble`、`chesspiece_catcoon_moonglass`、`chesspiece_catcoon_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L50) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343740-L343747) |
| 猎犬雕塑 | `chesspiece_clayhound`、`chesspiece_clayhound_builder`、`chesspiece_clayhound_marble`、`chesspiece_clayhound_moonglass`、`chesspiece_clayhound_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L31) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343770-L343777) |
| 座狼雕塑 | `chesspiece_claywarg`、`chesspiece_claywarg_builder`、`chesspiece_claywarg_marble`、`chesspiece_claywarg_moonglass`、`chesspiece_claywarg_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L32) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343785-L343792) |
| 小浣猫雕塑 | `chesspiece_kitcoon`、`chesspiece_kitcoon_builder`、`chesspiece_kitcoon_marble`、`chesspiece_kitcoon_moonglass`、`chesspiece_kitcoon_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L49) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343925-L343932) |
| 兔人雕塑 | `chesspiece_manrabbit`、`chesspiece_manrabbit_builder`、`chesspiece_manrabbit_marble`、`chesspiece_manrabbit_moonglass`、`chesspiece_manrabbit_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L51) [简中](../../../raw/current/scripts/languages/chinese_s.po#L343975-L343982) |
| “月亮” 雕塑 | `chesspiece_moon`、`chesspiece_moon_builder`、`chesspiece_moon_marble`、`chesspiece_moon_moonglass`、`chesspiece_moon_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L35) [简中](../../../raw/current/scripts/languages/chinese_s.po#L344000-L344007) |
| 起点塔雕塑 | `chesspiece_yotd`、`chesspiece_yotd_builder`、`chesspiece_yotd_marble`、`chesspiece_yotd_moonglass`、`chesspiece_yotd_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L56) [简中](../../../raw/current/scripts/languages/chinese_s.po#L344245-L344252) |
| 镀金骑士雕塑 | `chesspiece_yoth`、`chesspiece_yoth_builder`、`chesspiece_yoth_marble`、`chesspiece_yoth_moonglass`、`chesspiece_yoth_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L63) [简中](../../../raw/current/scripts/languages/chinese_s.po#L344260-L344267) |
| 镀金洞穴蠕虫雕塑 | `chesspiece_yots`、`chesspiece_yots_builder`、`chesspiece_yots_marble`、`chesspiece_yots_moonglass`、`chesspiece_yots_stone` | [造型](../../../raw/current/scripts/prefabs/chesspieces.lua#L60) [简中](../../../raw/current/scripts/languages/chinese_s.po#L344275-L344282) |

## 航海与天体草图

| 草图注册 | 制作条件与变化 |
|---|---|
| `chesspiece_anchor_sketch` | 莎草纸 ×1。生效的是 `SEAFARING_TWO` 的旧式 `Recipe`。[[reference/prefabs/seafaring_prototyper#航海科技与学习|智囊团]]给 2 级航海科技。《万物百科》也能给受效玩家临时航海科技 2。此草图配方沿用 `nounlock=false`，成功学习后可在离开智囊团时重制。[实际配方](../../../raw/current/scripts/recipes.lua#L672) [默认锁定规则](../../../raw/current/scripts/recipe.lua#L131-L134) [智囊团装树](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L123-L127) [树等级](../../../raw/current/scripts/tuning.lua#L1318-L1320) [读书加成](../../../raw/current/scripts/prefabs/books.lua#L939-L951) |
| `chesspiece_butterfly_sketch`、`chesspiece_moon_sketch` | 各用莎草纸 ×1，要求 `CELESTIAL_THREE`。两条配方的 `nounlock=true` 使成功制作后不写入角色已学列表，普通制作每次都要有三级天体科技。[[reference/prefabs/moon_altar#原型锤拆与存档|完整天体设施]]或[[reference/prefabs/moonrockseed#原型机与科技树|已升级的天体宝球]]都能提供 3 级。初始宝球提供 1 级，未装完的天体祭坛达到中间阶段时也还未安装所需原型树。[两张草图配方](../../../raw/current/scripts/recipes.lua#L844-L845) [成功回调与制作门槛](../../../raw/current/scripts/components/builder.lua#L1053-L1087) [写入已学的条件](../../../raw/current/scripts/components/builder.lua#L463-L471) [等级定义](../../../raw/current/scripts/tuning.lua#L1298-L1308) [宝球默认](../../../raw/current/scripts/prefabs/moonrockseed.lua#L299-L303) [宝球升级](../../../raw/current/scripts/prefabs/moonrockseed.lua#L224-L226) [二段与三段设施条件](../../../raw/current/scripts/prefabs/moon_altar.lua#L164-L218) [天体贡品接线](../../../raw/current/scripts/prefabs/moon_altar.lua#L494-L499) |

**《万物百科》的结算时点。** 制作菜单在提交锚草图时先记下本次是否依赖临时科技。确实依赖时，由 `BUILD` 成功回调扣一次可用的临时科技次数，并把可学的草图配方加入角色列表。缺材料、角色状态拦住排队或执行失败时，两项都不发生。已学会配方或不用临时科技即可原型制作时，无需扣次。库存满后草图可走落地分支，`DoBuild` 仍可返回成功并触发回调。[临时次数扣减](../../../raw/current/scripts/components/builder.lua#L203-L220) [提交判定与回调](../../../raw/current/scripts/components/builder.lua#L1041-L1078) [排队门槛](../../../raw/current/scripts/components/builder.lua#L629-L643) [BUILD 执行](../../../raw/current/scripts/actions.lua#L2623-L2627) [成功派发](../../../raw/current/scripts/bufferedaction.lua#L22-L36) [运行成功回调](../../../raw/current/scripts/bufferedaction.lua#L78-L88) [交付后的成功返回](../../../raw/current/scripts/components/builder.lua#L769-L793) [满栏落地](../../../raw/current/scripts/components/inventory.lua#L1208-L1216)

## 神龛供奉草图

**首次备建。** 世界载入时，可用 `specialevent` 选择主活动，也可将对应活动键设为 `enabled` 作为额外活动。匹配项把该活动的神龛建造科技从默认 `SCIENCE=10` 降到 0，影响尚未取得配方的角色。八条建龛配方沿用 `nounlock=false`，均未设置 `require_special_event`。配方开放时，普通角色备建即可记入角色配方表，随后扣料并设成缓冲建造，无需等神龛落地才学习。[世界载入](../../../raw/current/scripts/gamelogic.lua#L364-L372) [主活动与额外活动](../../../raw/current/scripts/simutil.lua#L624-L658) [活动建造科技](../../../raw/current/scripts/constants.lua#L1314-L1322) [建龛配方](../../../raw/current/scripts/recipes.lua#L1461-L1469) [配方默认锁定](../../../raw/current/scripts/recipe.lua#L131-L134) [备建与扣料](../../../raw/current/scripts/components/builder.lua#L1151-L1181)

**已学与缓冲放置。** 存档以未开启该活动的设置重新载入时，建龛配方仍可通过常规配方有效性检查。角色存档能恢复有效的已学配方和缓冲记录。已学项可通过 `KnowsRecipe`，能再次备建。已有缓冲项在实际放置时仍须满足已知配方与合法落点等原有条件。[配方有效性](../../../raw/current/scripts/recipe.lua#L211-L216) [配方与缓冲存读](../../../raw/current/scripts/components/builder.lua#L80-L111) [已学判定](../../../raw/current/scripts/components/builder.lua#L883-L888) [缓冲放置](../../../raw/current/scripts/components/builder.lua#L1113-L1122)

**已建神龛读档。** 已有神龛成功恢复供物时，仍可提供专属科技，例如龙蝇、洞穴蠕虫与发条骑士三座神龛的加载分支。兔人神龛的活动判定在兔子生成检查上，供物恢复原型机另走 `SetOffering`。[龙龛读档](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L174-L180) [蠕虫龛读档](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L183-L189) [骑士龛读档](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L279-L285) [兔子生成门禁](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L149) [兔人龛恢复](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L340-L346)

**启龛再制作。** 正常建造完成的空龛进入 `MakeEmpty`，撤下原型机，由交易组件接收供物。收对供物后恢复专属原型树。制作功能启用且没有有效的指定台时，建造器在玩家周围 4 游戏距离单位内自动读取最近的合格原型机，无需交互。自动搜索会过滤排除标签，并跳过仅有 `prototyper` 标签但缺组件、或玩家不满足 `restrictedtag` 的候选。对合格的神龛执行打开制作动作可指定该台，指定仍须通过可用性检查，神龛沿用默认的 4 单位距离判断。[例：座狼空龛、收件与建造](../../../raw/current/scripts/prefabs/wargshrine.lua#L157-L219) [自动与指定台筛选](../../../raw/current/scripts/components/builder.lua#L235-L274) [搜索半径](../../../raw/current/scripts/tuning.lua#L344) [打开制作动作](../../../raw/current/scripts/actions.lua#L3130-L3138) [指定原型机](../../../raw/current/scripts/components/builder.lua#L428-L443) [默认距离判断](../../../raw/current/scripts/components/prototyper.lua#L68-L74)

下表十条草图配方花费幸运金块，要求对应神龛的 `*OFFERING_THREE`。浣猫与小浣猫共用 `CATCOONOFFERING_THREE`，猎犬与座狼共用 `WARGOFFERING_THREE`。通用 `PERDOFFERING` 属于另一科技项。草图配方均未设置 `require_special_event`，且设 `nounlock=true`，制作后仍按站点科技检查，不写入玩家已学列表。[两张浣猫草图配方](../../../raw/current/scripts/recipes.lua#L1155-L1156) [两张座狼神龛草图配方](../../../raw/current/scripts/recipes.lua#L1182-L1183) [专属科技等级](../../../raw/current/scripts/constants.lua#L1272-L1282) [神龛科技树](../../../raw/current/scripts/tuning.lua#L1330-L1376) [玩家配方解锁条件](../../../raw/current/scripts/components/builder.lua#L463-L471)

| 草图注册 | 供奉制作材料 | 神龛、建造开关与启龛供物 | 证据 |
|---|---|---|---|
| `chesspiece_beefalo_sketch` | 幸运金块 ×8 | `yotb_beefaloshrine`（`YOTB`），牛毛 `beefalowool` | [配方](../../../raw/current/scripts/recipes.lua#L1164) [树接线](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L30-L38) [供物](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L79-L87) |
| `chesspiece_carrat_sketch` | 幸运金块 ×8 | `yotc_carratshrine`（`YOTC`），胡萝卜 `carrot` 或带 `edible_SEEDS` 的物品 | [配方](../../../raw/current/scripts/recipes.lua#L1177) [树接线](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L31-L39) [供物](../../../raw/current/scripts/prefabs/yotc_carratshrine.lua#L86-L95) |
| `chesspiece_catcoon_sketch`、`chesspiece_kitcoon_sketch` | 各幸运金块 ×8 | `yot_catcoonshrine`（`YOT_CATCOON`），带 `birdfeather` 的物品 | [两张配方](../../../raw/current/scripts/recipes.lua#L1155-L1156) [树接线](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L27-L35) [供物](../../../raw/current/scripts/prefabs/yot_catcoonshrine.lua#L78-L86) |
| `chesspiece_clayhound_sketch`、`chesspiece_claywarg_sketch` | 猎犬 ×8，座狼 ×16 幸运金块 | `wargshrine`（`YOTV`），火把 `torch`。安装后点燃火把，火把移除会使神龛回空态。 | [两张配方](../../../raw/current/scripts/recipes.lua#L1182-L1183) [树接线](../../../raw/current/scripts/prefabs/wargshrine.lua#L96-L104) [供物与点燃](../../../raw/current/scripts/prefabs/wargshrine.lua#L154-L170) [移除回调](../../../raw/current/scripts/prefabs/wargshrine.lua#L333) |
| `chesspiece_manrabbit_sketch` | 幸运金块 ×8 | `yotr_rabbitshrine`（`YOTR`），胡萝卜 `carrot` | [配方](../../../raw/current/scripts/recipes.lua#L1135) [树接线](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L190-L198) [供物](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L238-L248) |
| `chesspiece_yotd_sketch` | 幸运金块 ×8 | `yotd_dragonshrine`（`YOTD`），木炭 `charcoal` | [配方](../../../raw/current/scripts/recipes.lua#L1122) [树接线](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L15-L23) [供物](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L64-L72) |
| `chesspiece_yoth_sketch` | 幸运金块 ×8 | `yoth_knightshrine`（`YOTH`），可用 `gears`、`trinket_6`、`transistor`。 | [配方](../../../raw/current/scripts/recipes.lua#L1105) [树接线](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L62-L71) [供物白名单](../../../raw/current/scripts/prefabs/yoth_knightshrine.lua#L142-L148) |
| `chesspiece_yots_sketch` | 幸运金块 ×8 | `yots_snakeshrine`（`YOTS`），怪物肉 `monstermeat` | [配方](../../../raw/current/scripts/recipes.lua#L1108) [树接线](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L16-L24) [供物](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L69-L77) |

## 草图交付与陶轮解锁

1. 草图配方按默认产物名生成一件同名 `_sketch`，走普通单件分支，经玩家的 `Inventory:GiveItem` 交付。未找到可用栏位时，还会尝试接收溢出的身体装备栏容器。该装备须带有可开启的容器组件，且库存未设 `ignoreoverflow`。容器拒收或已满时，交付仍可进入后续手持或落地分支。转入鼠标手持槽 `activeitem` 要求总栏位数至少为一、手持槽为空且客户端手柄未启用，并调用 `ValidateItemForOverflow(item, self)`。仅可进随身栏的物品（`canonlygoinpocket`）过不了该检查。若物品限于随身栏及可放入随身栏的容器（`canonlygoinpocketorpocketcontainers`），该函数要求库存宿主这里的玩家本身带有仅可入随身栏的 `inventoryitem`。常规剩余分支在允许掉落时将物品丢下。[配方默认值](../../../raw/current/scripts/recipe.lua#L98-L102) [默认数量](../../../raw/current/scripts/recipe.lua#L131-L134) [生成与扣料](../../../raw/current/scripts/components/builder.lua#L723-L743) [交付函数](../../../raw/current/scripts/components/builder.lua#L646-L654) [普通单件交付](../../../raw/current/scripts/components/builder.lua#L769-L771) [溢出容器来源](../../../raw/current/scripts/components/inventory.lua#L1459-L1467) [接收尝试](../../../raw/current/scripts/components/inventory.lua#L1167-L1168) [容器准入](../../../raw/current/scripts/components/container.lua#L447-L451) [容器空位](../../../raw/current/scripts/components/container.lua#L520-L530) [接收失败返回](../../../raw/current/scripts/components/container.lua#L558-L566) [物品限制](../../../raw/current/scripts/components/inventory.lua#L801-L809) [鼠标手持槽](../../../raw/current/scripts/components/inventory.lua#L1171-L1186) [剩余落地](../../../raw/current/scripts/components/inventory.lua#L1208-L1216)
2. 草图实体由 [[reference/prefabs/sketches#注册归属本页承接|草图页]]负责。脚本用 `STRINGS.NAMES.SKETCH` 的「{item}草图」套上 `_BUILDER` 译名作为实体基础显示名。座狼草图实体因此叫「座狼雕塑草图」。制作菜单详情按配方键读取独立的 `_SKETCH` 译名，显示「黏土座狼雕塑草图」。[草图映射](../../../raw/current/scripts/prefabs/sketch.lua#L18-L19) [动态命名](../../../raw/current/scripts/prefabs/sketch.lua#L159-L173) [菜单标题](../../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L249-L255) [两条座狼字符串](../../../raw/current/scripts/languages/chinese_s.po#L343790-L343797) [草图格式](../../../raw/current/scripts/languages/chinese_s.po#L352240-L352242)
3. 将草图交给 [[reference/prefabs/sculptingtable#草图材料与塑像结算|要使用的陶轮]]，由该台记住草图对应的 `_builder`。同台已知该草图会返回 `DUPLICATE`。这组 `_builder` 配方走 `TECH.LOST` 与 `nounlock`，仍需满足陶轮的台面原料、配方材料与结算条件。活动供奉科技用于拿草图，陶轮保存的是雕刻配方。[读取草图配方](../../../raw/current/scripts/prefabs/sketch.lua#L97-L103) [陶轮收图与材料限制](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L155) [陶轮记录](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L28) [锚中转配方](../../../raw/current/scripts/recipes.lua#L881) [月蛾至兔人中转配方](../../../raw/current/scripts/recipes.lua#L900-L911) [起点塔、蠕虫与骑士中转配方](../../../raw/current/scripts/recipes.lua#L917-L923)

## 关联机制导航

| 对象 | 本组接入与适用边界 | 入口 |
|---|---|---|
| 成品与中转器 | 主模拟重物、搬运装备、锤拆和沉底组件沿用共享 `makepiece`，`_builder` 沿用 `makebuilder`。资源按造型键和材质选择 `swap_chesspiece_*`；镀金是造型名，三种可选材质仍是大理石、月亮碎片、石砖。 | [[reference/prefabs/chesspiece-sculptures#共享雕刻工厂|共享雕刻工厂]]，[材质与资源名](../../../raw/current/scripts/prefabs/chesspieces.lua#L76-L106) [成品组件](../../../raw/current/scripts/prefabs/chesspieces.lua#L326-L351) |
| 月相与咆哮 | `moonevent=false` 使本组初建成品跳过专有月相接线，正常咆哮也按标签筛掉本组。无后缀、大理石与石砖构造仍装载 `shadowchessroar` 监听。模组直接派发事件时会启动强制暗影路径，按造型拼生物名，取不到实体或所需接口可出错。 | [[reference/prefabs/chesspiece-sculptures#月相咆哮与锤碎|月相、咆哮与锤碎]]，[接线](../../../raw/current/scripts/prefabs/chesspieces.lua#L356-L373) [接收回调](../../../raw/current/scripts/prefabs/chesspieces.lua#L225-L227) [破碎生成分支](../../../raw/current/scripts/prefabs/chesspieces.lua#L173-L195) |
| `gymweight` | “月亮” 雕塑为 4，其余 12 款为 3。沃尔夫冈健身房按自己的条件收集配重，合格物品多于一件时才累加该字段。 | [造型取值](#注册与构造) [构造写入](../../../raw/current/scripts/prefabs/chesspieces.lua#L298-L303) [健身房计算](../../../raw/current/scripts/components/mightygym.lua#L46-L68) |
| 同主题原版对象 | 查活动设施与生物行为走对应主页。起点塔雕塑使用龙蝇神龛草图，镀金洞穴蠕虫雕塑使用洞穴蠕虫神龛草图，镀金骑士雕塑使用发条骑士神龛草图。 | [[index/reference/prefabs/year-events-index|新年活动设施]]、[[reference/prefabs/yotd-boats#部署与随身件|龙蝇船活动设施]]、[[reference/prefabs/carrat#掉落与烤制|胡萝卜鼠掉落]]、[[reference/prefabs/kitcoon-den#关联机制导航|小浣猫设施]] |

## 验证记录

- 核验范围：Steam build `26474873` 的分片 1 对齐注册、成品与草图的基础命名、十三组配方、启用神龛的供物和科技接线，以及草图交付与陶轮学习。
- 未覆盖：活动奖励与幸运金块来源的全量清单、这十三张草图的额外非配方来源、世界切换活动后各神龛功能的运行实测、客户端语言差异与素材内容。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]。
