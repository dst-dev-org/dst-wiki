---
title: AddCookerRecipe 注册锅料理配方
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 按锅具 Prefab 登记料理判定和成品，排查原料能下锅却煮不出目标料理的原因。
aliases: [AddCookerRecipe, 新增烹饪锅配方, 自定义锅料理, 修改原版锅料理配方, 让普通锅煮沃利专属料理, 配方登记了但煮不出料理, 模组料理不显示在烹饪指南]
tags: [modding, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, components/cookbookupdater.lua, components/stewer.lua, containers.lua, cookbookdata.lua, cooking.lua, languages/chinese_s.po, mods.lua, modutil.lua, networkclientrpc.lua, prefabs/cookpot.lua, prefabs/inv_rocks_ice.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparedfoods_warly.lua, preparednonfoods.lua, tuning.lua, widgets/redux/cookbookpage_crockpot.lua, widgets/redux/cookbookwidget.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddCookerRecipe 注册锅料理配方

## 快速判断

- 在启用模组的 `modmain.lua` 顶层调用 `AddCookerRecipe(cooker, recipe)`。`cooker` 填锅具实例的 Prefab 名。同锅同名的后一次登记替换整条配方。世界生成环境在注入该接口前返回。[模组环境](../../../../raw/current/scripts/mods.lua#L317) [运行时加载](../../../../raw/current/scripts/mods.lua#L539-L546) [世界生成分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [公开入口](../../../../raw/current/scripts/modutil.lua#L642-L653) [配方表写入](../../../../raw/current/scripts/cooking.lua#L17-L20)
- 让服务端加载模组，主模拟在开煮时选方，在收取时按成品名生成物品。联机时若还需要客户端烹饪指南显示模组条目，客户端也要加载该登记。模组加载范围见 [[reference/api/modinfo/fields#运行端与用户配置|运行端与用户配置]]。[锅的主模拟接线](../../../../raw/current/scripts/prefabs/cookpot.lua#L299-L316) [开煮](../../../../raw/current/scripts/components/stewer.lua#L130-L148) [收取](../../../../raw/current/scripts/components/stewer.lua#L276-L308) [客户端指南读取](../../../../raw/current/scripts/widgets/redux/cookbookpage_crockpot.lua#L495-L513)
- 要让新原料通过锅的槽位过滤，先用 [[reference/api/cooking/add-ingredient-values|AddIngredientValues]] 登记食材值。要在制作栏消耗材料生成物品，用 [[reference/api/recipes/add-recipe-2|AddRecipe2]]。[锅的投料门槛](../../../../raw/current/scripts/containers.lua#L373-L390) [开煮测试](../../../../raw/current/scripts/cooking.lua#L238-L247)

## 关键接口

`AddCookerRecipe(cooker, recipe)` 立即登记所传的表，正常完成时无返回值。包装先加载 `cooking` 及其中的原版登记，再转交模组配方。它另在当前模组环境记下锅名和配方名，普通锅展示成品时会查询这份记录来选择默认动画 build。[公开入口](../../../../raw/current/scripts/modutil.lua#L642-L653) [原版登记](../../../../raw/current/scripts/cooking.lua#L189-L215) [模组产物查询](../../../../raw/current/scripts/cooking.lua#L74-L83) [成品展示](../../../../raw/current/scripts/prefabs/cookpot.lua#L105-L125) [展示调用](../../../../raw/current/scripts/prefabs/cookpot.lua#L135-L146)

| 参数或字段 | 传法与效果 |
|---|---|
| `cooker` | 用具体锅具 Prefab 名，例如普通烹饪锅 `cookpot`、已部署的便携烹饪锅 `portablecookpot` 或远古窑 `archive_cookpot`。要覆盖多种锅，分别登记。原版普通菜登记到三种锅，沃利专属菜登记给 `portablecookpot`。[各锅原版登记](../../../../raw/current/scripts/cooking.lua#L189-L215) [固定锅注册](../../../../raw/current/scripts/prefabs/cookpot.lua#L357-L362) [便携锅接线](../../../../raw/current/scripts/prefabs/portablecookpot.lua#L271-L290) |
| `recipe.name` | 成品 Prefab 名，同时是该锅里的配方键。选中后 `stewer.product` 保存此名字，收取时传给 `SpawnPrefab`。新增自定义成品时，先准备能实际生成的同名 Prefab 及其资源。[写入键](../../../../raw/current/scripts/cooking.lua#L17-L20) [选方返回](../../../../raw/current/scripts/cooking.lua#L278-L287) [生成](../../../../raw/current/scripts/components/stewer.lua#L276-L285) |
| `recipe.test(cooker, names, tags)` | 每次开煮对该锅的配方逐个调用，返回真值才入候选。首参 `cooker` 是锅具 Prefab 名字符串（`inst.prefab`），如 `"cookpot"`。`names` 为烹饪食材键到槽位计数的表，先应用别名。`tags` 为类别到累计食材值的表。两表中未出现的键读作 `nil`。[逐槽取料及传入锅名](../../../../raw/current/scripts/components/stewer.lua#L130-L148) [熟肉等别名](../../../../raw/current/scripts/cooking.lua#L178-L183) [汇总及测试](../../../../raw/current/scripts/cooking.lua#L217-L247) |
| `recipe.priority`、`recipe.weight` | 先留最高优先级的候选，`priority` 缺省按 `0` 比较。再在同级内加权抽取，显式填写正数 `weight`（如 `1`）。排序和求和阶段虽然用 `or 1`，抽取时直接减原字段，进入该步的缺值候选会报算术错误。[优先级](../../../../raw/current/scripts/cooking.lua#L249-L262) [加权抽取](../../../../raw/current/scripts/cooking.lua#L268-L288) |
| `recipe.cooktime` | 基础烹饪时间的倍率，选方缺省返回 `1`。组件实际等待 `TUNING.BASE_COOK_TIME * cooktime * stewer.cooktimemult` 秒，便携烹饪锅另外设置了自己的组件倍率。[选方返回](../../../../raw/current/scripts/cooking.lua#L278-L287) [计时](../../../../raw/current/scripts/components/stewer.lua#L167-L176) [便携锅倍率](../../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L286) |
| `recipe.perishtime`、`recipe.cookpot_perishtime` | 单位为秒。开煮时 `perishtime` 缺省按 `0`，仅正值会根据原料计算产物的新鲜度系数。煮完后优先用 `cookpot_perishtime` 作为锅内腐坏时长的基数，省略时用 `perishtime`。两项都省略时，锅不安排腐坏计时，收取时沿用成品 Prefab 自身的新鲜度。对具有 `perishable` 组件的成品，设置正数 `cookpot_perishtime` 时也要填写正数 `perishtime`，收取时会把开煮计算的新鲜度系数乘以锅内保质剩余比例。[开煮计算](../../../../raw/current/scripts/components/stewer.lua#L147-L165) [锅内腐坏](../../../../raw/current/scripts/components/stewer.lua#L75-L100) [收取时的新鲜度](../../../../raw/current/scripts/components/stewer.lua#L301-L305) |
| `recipe.no_cookbook` | 传 `true` 时跳过本次指南条目录入，锅内选方和产物仍走同一套配方表。公开包装将所传表的 `cookbook_category` 设为 `"mod"`。详见下方指南说明。[公开入口](../../../../raw/current/scripts/modutil.lua#L642-L653) [分别写表](../../../../raw/current/scripts/cooking.lua#L9-L29) |

## 关键流程

1. **开煮。** 常规锅按满格门槛进入 `StartCooking`，每槽取一个 Prefab，以锅实例的 `inst.prefab` 查询配方。选中后先保存产物名、读取配方的保质参数，再计时和清空原料。[动作门槛](../../../../raw/current/scripts/actions.lua#L2042-L2054) [取料和计时](../../../../raw/current/scripts/components/stewer.lua#L122-L176)
2. **收取。** 计时完成后锅标为 `done`。及时取出时 `Harvest` 生成当前产物，按对应配方的 `stacksize` 和剩余新鲜度结算，再尝试交给操作者的物品栏。锅内成品腐坏时，锅的回调会先改写成品名。[计时完成](../../../../raw/current/scripts/components/stewer.lua#L75-L100) [锅内腐坏](../../../../raw/current/scripts/prefabs/cookpot.lua#L128-L132) [取出动作](../../../../raw/current/scripts/actions.lua#L2652-L2659) [生成与交付](../../../../raw/current/scripts/components/stewer.lua#L276-L310)

## 典型接入

### 让普通烹饪锅用四份冰煮芦笋冷汤

把下面完整代码放到已能加载的服务端模组根目录 `modmain.lua` 顶层。原版冰 `ice` 已可下锅，每份贡献 `frozen = 1`。示例复用原版芦笋冷汤 `gazpacho` 的成品 Prefab，在普通锅添加一个新键。保质参数沿用冷汤的 `TUNING.PERISH_SLOW`，从模组环境的 `GLOBAL` 访问。显式指定原版 `cook_pot_food` build，避免普通锅把模组登记的成品名当作默认 build。成品本体继续用原版工厂的属性。[冰的登记](../../../../raw/current/scripts/cooking.lua#L137) [冰的 Prefab](../../../../raw/current/scripts/prefabs/inv_rocks_ice.lua#L131) [冷汤原版数据](../../../../raw/current/scripts/preparedfoods_warly.lua#L129-L144) [便携锅专属登记](../../../../raw/current/scripts/cooking.lua#L200-L203) [模组全局](../../../../raw/current/scripts/mods.lua#L289) [保质参数](../../../../raw/current/scripts/tuning.lua#L2059) [成品资产](../../../../raw/current/scripts/prefabs/preparedfoods.lua#L7-L16) [成品工厂](../../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L176) [锅的展示](../../../../raw/current/scripts/prefabs/cookpot.lua#L105-L138) [冷汤译名](../../../../raw/current/scripts/languages/chinese_s.po#L345885-L345887)

```lua
AddCookerRecipe("cookpot", {
    name = "gazpacho",
    test = function(cooker, names, tags)
        return names.ice == 4
    end,
    priority = 30,
    weight = 1,
    cooktime = 0.5,
    perishtime = GLOBAL.TUNING.PERISH_SLOW,
    potlevel = "low",
    overridebuild = "cook_pot_food",
    no_cookbook = true,
})
```

- **核对结果。** 只启用示例模组，在未烧毁的普通烹饪锅四格各放一份冰。开煮后及时收取，预期得到一份芦笋冷汤。对照组是在已部署的便携烹饪锅里也放四份冰，用能操作该锅的角色开煮，预期得到潮湿黏糊 `wetgoop`。便携锅的原版芦笋冷汤还要求两份生或熟芦笋，纯冰缺这一条件。停用模组并重载世界后，用空的普通锅重做，四份冰也应出潮湿黏糊。[四格过滤](../../../../raw/current/scripts/containers.lua#L348-L390) [原版普通菜](../../../../raw/current/scripts/preparedfoods.lua#L3-L1107) [非食品候选](../../../../raw/current/scripts/preparednonfoods.lua#L3-L54) [沃利专属候选](../../../../raw/current/scripts/preparedfoods_warly.lua#L3-L235) [潮湿黏糊兜底](../../../../raw/current/scripts/preparedfoods.lua#L352-L363) [译名](../../../../raw/current/scripts/languages/chinese_s.po#L354800-L354802)
- **排查顺序。** 投料成功却没煮出目标料理时，先查服务端是否加载模组及实际锅具的 Prefab，再核对 `test` 读到的食材计数和类别值。目标配方已通过 `test` 时，检查同锅有哪些配方也通过。优先级更高的候选会排除当前目标，若多个候选并列最高，按 `weight` 加权抽取。根据预期调整重叠的配方条件、`priority` 或 `weight`。已经开煮的那一锅保存了产物名，重测要用空锅重新开煮。[加载](../../../../raw/current/scripts/mods.lua#L539-L553) [候选与抽取](../../../../raw/current/scripts/cooking.lua#L238-L288) [开煮保存产物名](../../../../raw/current/scripts/components/stewer.lua#L130-L148) [存读档恢复产物名](../../../../raw/current/scripts/components/stewer.lua#L204-L225)

## 常见陷阱与限制

### 重名与产物

- 在目标锅用已有的 `name` 登记会整条覆盖，旧 `test` 不再作为该锅的候选执行。给同一锅和同一产物增加一种原料组合时，把新旧条件合在一个 `test` 中。改原版规则时使用独立表，避免直接修改在多个锅及指南之间共用的原版配方对象。[写入与共享原版表](../../../../raw/current/scripts/cooking.lua#L17-L29) [多锅登记](../../../../raw/current/scripts/cooking.lua#L189-L198)
- 当前原料没有匹配项时，`CalculateRecipe` 返回空结果。随后 `StartCooking` 读取空配方的 `perishtime` 会报错，本次开煮在设置计时和清除原料之前中止。自定义锅若允许任意合法原料组合开煮，可登记低优先级、`test` 恒真的兜底配方。原版三种锅使用 `wetgoop` 兜底。[选方无候选和查表](../../../../raw/current/scripts/cooking.lua#L233-L288) [报错发生在计时和清料前](../../../../raw/current/scripts/components/stewer.lua#L142-L176) [原版三锅登记](../../../../raw/current/scripts/cooking.lua#L189-L193) [兜底测试](../../../../raw/current/scripts/preparedfoods.lua#L352-L363)
- 若 `SpawnPrefab` 返回 `nil`，普通收取在无掉落的情况下清掉该次产物状态。自定义成品应实际注册，锅中的显示资源可按锅具支持的字段另设，例如普通锅的 `overridebuild` 和 `overridesymbolname`。[生成与清状态](../../../../raw/current/scripts/components/stewer.lua#L276-L329) [显示字段](../../../../raw/current/scripts/prefabs/cookpot.lua#L105-L125)

### 烹饪指南的条目与解锁

- 指南按 `cookbook_category + name` 取首次录入的配方表，与锅内按 `cooker + name` 后次覆盖是两种写入规则。使用 `no_cookbook = true` 或向 `portablespicer` 登记会跳过当次指南录入，原有同名条目仍由原录入决定。客户端只有读到 `mod` 分类才建模组页签，页面再按产物名查 `TheCookbook.preparedfoods` 判断已解锁状态。[写入规则](../../../../raw/current/scripts/cooking.lua#L9-L29) [分类存在检查](../../../../raw/current/scripts/cooking.lua#L41-L43) [页签](../../../../raw/current/scripts/widgets/redux/cookbookwidget.lua#L34-L42) [页面条目与玩家记录](../../../../raw/current/scripts/widgets/redux/cookbookpage_crockpot.lua#L495-L519)
- 普通收取要实际生成成品、取出者的 `userid` 与开煮时记录的 `chef_id` 相同，并且当前配方的指南分类里有产物键，才触发配料记录事件。别的登记已录入同一指南键时，即使当前配方设置了 `no_cookbook`，仍可能触发这条事件。示例跳过新增模组槽位，原版便携锅分类中的芦笋冷汤条目保留。[烹饪者记录](../../../../raw/current/scripts/components/stewer.lua#L130-L144) [收取事件](../../../../raw/current/scripts/components/stewer.lua#L282-L294)
- 玩家监听该事件并交给 `cookbookupdater`。本地玩家激活时，组件改用 `TheCookbook` 并启用保存。组件先更新自身的记录。若 `AddRecipe` 返回 `updated` 为真，组件有玩家 `userid`，且当前是专用服务器或正在处理远端玩家的主模拟，就向该玩家发送 `LearnRecipe` RPC。远端客户端经本地玩家组件处理收到的配料，按产物名校验，任一已登记的指南分类里有该产物键即可。[玩家监听](../../../../raw/current/scripts/prefabs/player_common.lua#L687-L690) [转交更新组件](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L908-L913) [本地激活及远端发送](../../../../raw/current/scripts/components/cookbookupdater.lua#L1-L25) [客户端接收](../../../../raw/current/scripts/networkclientrpc.lua#L1456-L1462) [记录准入](../../../../raw/current/scripts/cookbookdata.lua#L131-L138) [配料更新入口](../../../../raw/current/scripts/cookbookdata.lua#L191-L205)
- 新增配料组合，或把原来排在第 3 位及以后的已有组合移到首位，都算 `updated`。在这条配料更新链中，`updated` 与 `save_enabled` 都为真时才调用 `Save(true)`，写入本地持久化数据 `cookbook`。[更新分支与保存条件](../../../../raw/current/scripts/cookbookdata.lua#L205-L237) [本地保存](../../../../raw/current/scripts/cookbookdata.lua#L18-L22)

## 验证记录

- 2026-12-03，Steam buildid 26797476。核对模组入口、锅具范围、候选与计时、锅内保质与收取、示例及对照组，以及指南的登记、读取、配料更新通知与本地保存。
- 未覆盖其他模组同时改表时的具体加载顺序、自定义成品资源实显、指南档案的在线同步策略及前端独立加载。
- 游戏运行未执行。示例的烹饪结果为同版源码推导的预期。

锅具与收取细节见 [[reference/prefabs/cookpot#从投料到取出|烹饪锅与远古窑]]、[[reference/components/stewer|stewer]]。指南物品与食谱卡见 [[reference/prefabs/cookbook-and-recipe-cards|烹饪指南与食谱卡]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/cooking/index|烹饪 API]]。
