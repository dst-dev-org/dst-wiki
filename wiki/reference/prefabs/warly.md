---
title: "沃利（warly）"
created: "2026-12-01"
updated: "2026-12-20"
type: prefab
summary: "沃利在主模拟设置三维、料理食性与重复进食倍率，厨师标签分别供制造、部署、开锅与烹饪读取。当前原版未注册沃利技能树。19 个角色皮肤键含默认外观，按生者或幽灵模式应用。"
aliases: ["warly", "沃利", "沃利基础属性", "沃利进食门禁", "沃利便携锅权限", "沃利重复进食", "沃利角色外观", "warly_candyman", "warly_carrat", "warly_carrat_d", "warly_carrat_p", "warly_chef", "warly_fisherman", "warly_formal", "warly_hazard", "warly_ice", "warly_lunar", "warly_masquerade", "warly_nature", "warly_none", "warly_pirate", "warly_rose", "warly_shadow", "warly_survivor", "warly_victorian", "warly_yule"]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/warly.lua", "prefabs/player_common.lua", "languages/chinese_s.po", "tuning.lua", "components/health.lua", "components/hunger.lua", "components/sanity.lua", "recipes.lua", "components/builder.lua", "components/deployable.lua", "prefabs/portablecookpot.lua", "prefabs/portableblender.lua", "prefabs/portablespicer.lua", "components/cooker.lua", "prefabs/lighter.lua", "componentactions.lua", "actions.lua", "containers.lua", "components/stewer.lua", "cooking.lua", "constants.lua", "components/eater.lua", "components/edible.lua", "prefabs/veggies.lua", "prefabs/preparedfoods.lua", "prefabs/hermitcrabtea.lua", "prefabs/hermitcrabtea_defs.lua", "components/foodmemory.lua", "spicedfoods.lua", "prefabs/skilltree_defs.lua", "widgets/redux/loadoutselect.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skinsutils.lua", "networking.lua", "components/skinner.lua", "components/wardrobe.lua", "prefabs/player_common_extensions.lua", "stategraphs/SGwilson.lua", "clothing.lua", "prefabs/carrat.lua", "prefabs/spicepack.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃利（warly）

## 基础属性与固有能力

`prefabs/warly.lua` 交给 `MakePlayerCharacter` 的名称为 `warly`，公共工厂用该名称建立 `Prefab`。简中实体名 `STRINGS.NAMES.WARLY` 与选角名 `STRINGS.CHARACTER_NAMES.warly` 都是「沃利」。[角色入口](../../../raw/current/scripts/prefabs/warly.lua#L45) [实际注册](../../../raw/current/scripts/prefabs/player_common.lua#L2972) [实体名](../../../raw/current/scripts/languages/chinese_s.po#L354570-L354572) [选角名](../../../raw/current/scripts/languages/chinese_s.po#L333390-L333392)

公共工厂装配主模拟组件并写入基础值，随后由沃利的 `master_postinit` 覆盖。只给沃利调整出生属性时，在该角色的主模拟初始化阶段调用对应 setter；对在玩的角色调用前三项 setter 也会把当前值设到新上限。下表按常规生存、新生且无其他修正的角色计算。[工厂默认](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [回调次序](../../../raw/current/scripts/prefabs/player_common.lua#L2925-L2927) [沃利设置](../../../raw/current/scripts/prefabs/warly.lua#L25-L38) [沃利常量](../../../raw/current/scripts/tuning.lua#L4626-L4631) [生命、理智与基础日耗](../../../raw/current/scripts/tuning.lua#L38-L41)

| 属性 | 新设上限／初始值或基础速率 | 实际写入与消费 |
|---|---|---|
| 生命 | 150／150 点 | `health:SetMaxHealth(TUNING.WARLY_HEALTH)` 同时写入上限与当前生命，随后刷新生命惩罚。[设置函数](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 250／250 点 | `hunger:SetMax(TUNING.WARLY_HUNGER)` 同时写入 `max` 和 `current`。[设置函数](../../../raw/current/scripts/components/hunger.lua#L48-L51) |
| 理智 | 200／200 点 | `sanity:SetMax(TUNING.WARLY_SANITY)` 同时写入上限与当前理智，再调用 `DoDelta(0)`。[设置函数](../../../raw/current/scripts/components/sanity.lua#L312-L316) |
| 饥饿消耗 | 沃利 0.1875 点／秒，即 90 点／游戏日 | 公共工厂先传入 `WILSON_HUNGER_RATE`，把公共基准 75 点／游戏日按默认日长 480 秒折算成 0.15625 点／秒。沃利的 `master_postinit` 将公共速率乘 `WARLY_HUNGER_RATE_MODIFIER`（1.2）后传给 `hunger:SetRate`。`DoDec` 在未暂停且仍有饥饿值时按经过秒数和当前消耗修正扣值。[日长](../../../raw/current/scripts/tuning.lua#L19-L20) [公共基准](../../../raw/current/scripts/tuning.lua#L41) [公共速率](../../../raw/current/scripts/tuning.lua#L121) [公共工厂设置](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2770) [沃利倍率](../../../raw/current/scripts/tuning.lua#L4629) [沃利设置](../../../raw/current/scripts/prefabs/warly.lua#L33) [设置函数](../../../raw/current/scripts/components/hunger.lua#L53-L55) [实际扣值](../../../raw/current/scripts/components/hunger.lua#L146-L154) |

`start_inv` 取各模式的 `WARLY` 清单，主模拟选择当前模式，缺项回退到 `default`。默认清单含一口便携烹饪锅（`portablecookpot_item`）、两个土豆和一个大蒜；实际物品由 `OnNewSpawn` 发放，该入口还处理符合条件的季节补给。[清单提取](../../../raw/current/scripts/prefabs/warly.lua#L10-L15) [选择模式](../../../raw/current/scripts/prefabs/warly.lua#L25-L26) [默认清单](../../../raw/current/scripts/tuning.lua#L3458-L3477) [发放入口](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1491)

### 厨师标签与便携烹饪锅

沃利在共同初始化回调中添加 `masterchef`、`professionalchef` 和 `expertchef`。公共工厂在非主模拟分流前调用该回调，动作查询与主模拟都能读这些标签。模组可按要开放的操作选择对应门禁。[标签写入](../../../raw/current/scripts/prefabs/warly.lua#L17-L23) [共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2538-L2540) [主模拟分流](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616)

| 想改变的权限 | 实际检查位置 |
|---|---|
| 制造和部署便携厨房设备 | 便携烹饪锅、便携研磨器、便携香料站的物品配方及厨师袋配方设 `builder_tag = "masterchef"`，由 `builder:KnowsRecipe` 在常规制造查询校验。三件设备的部署物品另设 `deployable.restrictedtag = "masterchef"`，部署时检查发起者标签。[配方](../../../raw/current/scripts/recipes.lua#L97-L100) [制造查询](../../../raw/current/scripts/components/builder.lua#L869-L874) [部署检查](../../../raw/current/scripts/components/deployable.lua#L89-L105) [锅](../../../raw/current/scripts/prefabs/portablecookpot.lua#L368-L370) [研磨器](../../../raw/current/scripts/prefabs/portableblender.lua#L240-L242) [香料站](../../../raw/current/scripts/prefabs/portablespicer.lua#L360-L362) |
| 打开便携烹饪锅 | 建筑态带 `mastercookware`。主模拟 `RUMMAGE` 尝试开容器时检查操作者 `masterchef`，缺少时返回 `NOTMASTERCHEF`。`STORE` 中由人物库存向容器存放物品的路径也调用此检查。[锅标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262) [角色检查](../../../raw/current/scripts/actions.lua#L1024-L1027) [开锅](../../../raw/current/scripts/actions.lua#L1085-L1103) [存放](../../../raw/current/scripts/actions.lua#L2512-L2519) |
| 启动烹饪 | 锅已满并由自己打开时，动作查询可提供右键 `COOK`。另一条发现分支要求已合盖的满锅带 `readytocook`，并在 `mastercookware` 时核对 `masterchef`。锅界面按钮按容器是否已满启用，提交的也是 `COOK`。服务端 `COOK` 的 `stewer` 分支对已经开煮直接返回成功，准备开煮时拒绝他人正打开的锅并检查是否装满，该分支本身无厨师标签检查。[就绪标签](../../../raw/current/scripts/components/stewer.lua#L11-L17) [动作查询](../../../raw/current/scripts/componentactions.lua#L846-L863) [按钮与锅参数](../../../raw/current/scripts/containers.lua#L377-L390) [服务端动作](../../../raw/current/scripts/actions.lua#L2042-L2054) [检查满锅](../../../raw/current/scripts/components/stewer.lua#L122-L124) |
| 收获成品 | 锅未烧毁、操作者未骑乘且锅标为 `donecooking` 时，动作查询提供 `HARVEST`。`stewer:Harvest` 在 `done` 时结算，其他角色也能常规收取。符合条件的料理书登记另查收获者是否为开煮者。[动作查询](../../../raw/current/scripts/componentactions.lua#L846-L861) [服务端动作](../../../raw/current/scripts/actions.lua#L2652-L2659) [记录开煮者](../../../raw/current/scripts/components/stewer.lua#L130-L133) [收成与料理书](../../../raw/current/scripts/components/stewer.lua#L276-L310) |
| 做调味料或用打火机烤制 | 四种调味料配方需要 `professionalchef` 和 `TECH.FOODPROCESSING_ONE`，研磨器的原型机资格也检查 `professionalchef`。单件烤制走 `cooker:CanCook`，烤具标为 `dangerouscooker` 时要求 `expertchef`，例如薇洛的打火机。[调味料配方](../../../raw/current/scripts/recipes.lua#L101-L104) [研磨器](../../../raw/current/scripts/prefabs/portableblender.lua#L153-L158) [原型机筛选](../../../raw/current/scripts/components/builder.lua#L265-L274) [烤制检查](../../../raw/current/scripts/components/cooker.lua#L12-L18) [打火机标签](../../../raw/current/scripts/prefabs/lighter.lua#L329-L336) |

要改某道菜能在哪口锅做，查 `cooking.lua` 的锅具食谱表与 `stewer:StartCooking` 的 `inst.prefab` 选表。`preparedfoods_warly` 只登记给 `portablecookpot`。便携锅的收回、构造与烹饪时长见 [[reference/prefabs/portable-cookpot|便携烹饪锅]]，专属菜见 [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]。[锅具食谱登记](../../../raw/current/scripts/cooking.lua#L189-L215) [实际选表](../../../raw/current/scripts/components/stewer.lua#L142-L148)

### 进食资格与重复料理记忆

有 `eater` 时，沃利的 `master_postinit` 向 `preferseatingtags` 追加 `preparedfood` 和 `pre-preparedfood`。`CanEat` 只测可尝试的食物类型，常规吃动作发现也依据食者和食物的类型标签。`EAT` 执行到 `eater:Eat` 后，`PrefersToEat` 才要求物品带两个偏好标签中的至少一个，并通过特殊食物、腐败限制和 `edible` 类型检查。给新食物接入沃利食性时，两类条件都要满足。玩家喂食可先通过 `CanEat`，但偏好不合时会触发 `wonteatfood`，保留食物。[角色设置](../../../raw/current/scripts/prefabs/warly.lua#L35-L38) [偏好配置](../../../raw/current/scripts/components/eater.lua#L85-L91) [动作发现](../../../raw/current/scripts/componentactions.lua#L2681-L2698) [吃动作](../../../raw/current/scripts/actions.lua#L799-L809) [进食入口](../../../raw/current/scripts/components/eater.lua#L198-L205) [食性检查](../../../raw/current/scripts/components/eater.lua#L288-L322) [喂食检查](../../../raw/current/scripts/actions.lua#L2414-L2427) [喂食被拒](../../../raw/current/scripts/actions.lua#L2447-L2448)

普通锅与便携锅的料理都可由成品工厂取得 `preparedfood`。花瓣茶 `hermitcrabtea_petals` 则带 `pre-preparedfood`，食物类型 `GOODIES` 属于沃利沿用的 `OMNI`，可通过这两项检查。土豆与烤土豆的类型都是 `VEGGIE`，符合 `OMNI` 并可成为吃动作候选，但缺少偏好标签，实际进食被拒。[料理标签](../../../raw/current/scripts/prefabs/preparedfoods.lua#L73) [花瓣茶定义](../../../raw/current/scripts/prefabs/hermitcrabtea_defs.lua#L1-L8) [茶的注册名与类型](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L54-L83) [茶的标签与组件](../../../raw/current/scripts/prefabs/hermitcrabtea.lua#L109-L139) [食者默认](../../../raw/current/scripts/components/eater.lua#L18-L24) [杂食组](../../../raw/current/scripts/constants.lua#L2048-L2062) [食物类型标签](../../../raw/current/scripts/components/edible.lua#L9-L17) [土豆配置](../../../raw/current/scripts/prefabs/veggies.lua#L128-L130) [原料实体](../../../raw/current/scripts/prefabs/veggies.lua#L539-L600) [烤制实体](../../../raw/current/scripts/prefabs/veggies.lua#L707-L750)

`foodmemory` 单独由主模拟装配。通过食性检查后，`Eat` 先读该料理的旧记忆，将倍率应用到生命、饥饿和理智的基础结算，再在进食处理末尾记一次（有 `potion` 标签则跳过写入）。同键持续未遗忘时，首次倍率为 `1`，第二至第五次为 `0.9`、`0.8`、`0.65`、`0.5`，第六次起为 `0.3`。每次记下料理时把该键的遗忘时间重计为两游戏日（默认 960 秒）。原味与已在 `spicedfoods` 登记 `basename` 的调味版共享这个键。[角色配置](../../../raw/current/scripts/prefabs/warly.lua#L40-L42) [时长与倍率](../../../raw/current/scripts/tuning.lua#L4630-L4631) [倍率进入三维结算](../../../raw/current/scripts/components/eater.lua#L203-L235) [回调与记忆写入](../../../raw/current/scripts/components/eater.lua#L270-L284) [记忆键、计时与倍率查表](../../../raw/current/scripts/components/foodmemory.lua#L24-L55) [调味版登记](../../../raw/current/scripts/spicedfoods.lua#L25-L45)

在沃利实例上用 `foodmemory:SetDuration` 改未来的记忆时长，用 `SetMultipliers` 改读取时的倍率表。已有计时任务保留剩余时长，存档也按剩余秒数恢复，下一次记下同菜才按新时长重计。接口和模组接入见 [[reference/components/foodmemory|食物记忆]]，食性配置见 [[reference/components/eater|eater]]。[设置函数](../../../raw/current/scripts/components/foodmemory.lua#L16-L22) [恢复逻辑](../../../raw/current/scripts/components/foodmemory.lua#L58-L85)

### 角色主体外观

以下 19 个注册由 `CreatePrefabSkin` 创建，`base_prefab` 均为 `warly`，类型均为 `base`，并列入 `PREFAB_SKINS.warly`。简中显示名取各键的 `STRINGS.SKIN_NAMES`。所有条目都指定 `ghost_skin = "ghost_warly_build"`。[皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4092) [宿主清单](../../../raw/current/scripts/prefabskins.lua#L2276-L2297) [显示名读取](../../../raw/current/scripts/skinsutils.lua#L959-L973)

| 主体皮肤键 | 简中名 | 生者 build | 注册 |
|---|---|---|---|
| `warly_candyman` | [糖果师](../../../raw/current/scripts/languages/chinese_s.po#L412310-L412312) | `warly_candyman` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15213-L15223) |
| `warly_carrat` | [胡萝卜鼠服装](../../../raw/current/scripts/languages/chinese_s.po#L412315-L412317) | `warly_carrat` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15225-L15234) |
| `warly_carrat_d` | [沃萝卜鼠头饰](../../../raw/current/scripts/languages/chinese_s.po#L412320-L412322) | `warly_carrat_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15236-L15246) |
| `warly_carrat_p` | [沃萝卜鼠头饰](../../../raw/current/scripts/languages/chinese_s.po#L412325-L412327) | `warly_carrat_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15248-L15259) |
| `warly_chef` | [主厨](../../../raw/current/scripts/languages/chinese_s.po#L412330-L412332) | `warly_chef` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15261-L15271) |
| `warly_fisherman` | [渔夫](../../../raw/current/scripts/languages/chinese_s.po#L412335-L412337) | `warly_fisherman` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15273-L15283) |
| `warly_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L412340-L412342) | `warly_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15285-L15295) |
| `warly_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L412345-L412347) | `warly_hazard` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15297-L15307) |
| `warly_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L412350-L412352) | `warly_ice` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15309-L15319) |
| `warly_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L412355-L412357) | `warly_lunar` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15321-L15331) |
| `warly_masquerade` | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L412360-L412362) | `warly_masquerade` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15333-L15343) |
| `warly_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L412365-L412367) | `warly_nature` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15345-L15355) |
| `warly_none` | [沃利](../../../raw/current/scripts/languages/chinese_s.po#L412370-L412372) | `warly` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15357-L15366) |
| `warly_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L412375-L412377) | `warly_pirate` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15368-L15378) |
| `warly_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L412380-L412382) | `warly_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15380-L15390) |
| `warly_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L412385-L412387) | `warly_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15392-L15402) |
| `warly_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L412390-L412392) | `warly_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15404-L15414) |
| `warly_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L412395-L412397) | `warly_victorian` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15416-L15426) |
| `warly_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L412400-L412402) | `warly_yule` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15428-L15438) |

- **选取与应用。** 服务端校验原版角色出生请求时直接接受默认键 `warly_none`，其他主体皮肤同时核对玩家所有权和角色的皮肤清单。新玩家的出生回调调用 `skinner:SetSkinName` 后设为 `normal_skin`。衣柜接到有效的 `diff.base` 时也调用 `SetSkinName`。该函数把空字符串换成角色默认键，从 `Prefabs[skin_name].skins` 取模式数据，再按当前模式把 build 应用到角色的 `AnimState`。[出生校验](../../../raw/current/scripts/networking.lua#L194-L223) [出生应用](../../../raw/current/scripts/networking.lua#L248-L259) [衣柜应用](../../../raw/current/scripts/components/wardrobe.lua#L260-L273) [读取皮肤](../../../raw/current/scripts/components/skinner.lua#L577-L611) [应用模式](../../../raw/current/scripts/components/skinner.lua#L459-L477) [动画入口](../../../raw/current/scripts/components/skinner.lua#L43-L45)
- **转为幽灵与恢复外观。** 常规转为幽灵时，玩家公用流程把动画 bank 设为 `ghost` 并调用 `SetSkinMode("ghost_skin")`，从同一皮肤键取幽灵 build。复活流程收到复活来源 `source` 或复活怀表时调用 `ApplySkinOverrides` 恢复生者外观。告密的心在 `reviver_rebirth` 状态调用同一函数。沃利使用该函数默认的 `normal_skin`。[幽灵外观](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) [复活来源分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L366) [怀表与告密的心](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [状态恢复](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15470-L15479) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1823-L1832)
- **胡萝卜鼠主题。** 三个胡萝卜鼠题材的键都替换沃利的主体外观。两个「沃萝卜鼠头饰」分别注册，共享 `warly_carrat_d` 生者 build 和 `warly_carrat` 肖像。`body_warly_carrat` 和 `body_warly_carratp` 由服饰表定义，换装时走衣柜的 body 槽。可交互的 [[reference/prefabs/carrat|胡萝卜鼠]] 由自身工厂另行注册。[三款主体皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15225-L15259) [服饰条目](../../../raw/current/scripts/clothing.lua#L1826-L1850) [衣柜槽位](../../../raw/current/scripts/components/wardrobe.lua#L260-L273) [生物注册](../../../raw/current/scripts/prefabs/carrat.lua#L941-L942)
- **装备与设备外观。** [[reference/prefabs/portable-cookpot#便携厨房设备的皮肤配对|便携烹饪锅]]、[[reference/prefabs/portable-blender|便携研磨器]]和[[reference/prefabs/portable-spicer|便携香料站]]的物品态、建筑态各有自己的皮肤键。便携锅部署和收回时把锅自己的 `linked_skinname` 与 `skin_id` 传给另一形态。[[reference/prefabs/pouch-bags|厨师袋]]则在装备时按袋子的皮肤覆盖穿戴者的背包符号，卸下时清除符号覆盖。[设备宿主](../../../raw/current/scripts/prefabskins.lua#L1492-L1533) [锅收回](../../../raw/current/scripts/prefabs/portablecookpot.lua#L39-L48) [锅部署](../../../raw/current/scripts/prefabs/portablecookpot.lua#L324-L332) [厨师袋皮肤](../../../raw/current/scripts/prefabskins.lua#L1846-L1852) [穿脱外观](../../../raw/current/scripts/prefabs/spicepack.lua#L13-L35)

## 技能树

Steam buildid 26797476 的原版沃利没有技能树。内置加载表的 `warly` 为注释，`BuildAllData` 只为表内角色加载 `skilltree_<角色>` 并注册数据。公共工厂会挂载 `skilltreeupdater`，选角界面是否显示技能树则取决于 `SKILLTREE_DEFS[角色名]`。上述厨师标签、食性与记忆均随角色初始化生效。[角色列表与注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L315) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2517-L2519) [选角界面条件](../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L240-L243) [沃利初始化](../../../raw/current/scripts/prefabs/warly.lua#L17-L43)

## 验证记录

- 依据 Steam buildid 26797476 静态核对沃利注册、简中名、基础属性、角色物品发放、便携锅的动作与执行条件、食性、记忆、技能树注册与界面条件，以及 19 个角色外观的注册、简中名和应用路径。
- 未覆盖活动模式下的完整角色行为、锅内候选食谱与香料效果、模组互相修改时的行为、皮肤发放条件及动画资源内容。
- 未运行游戏。锅具多人交互、重复进食时长和皮肤切换均据源码判定。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
