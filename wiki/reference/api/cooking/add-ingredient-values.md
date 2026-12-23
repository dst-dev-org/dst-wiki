---
title: AddIngredientValues 注册烹饪食材
created: 2026-12-03
updated: 2026-12-20
type: api
summary: 在 modmain.lua 让已有或自定义 Prefab 下锅并贡献食材值，分别检查投料资格与开煮时的料理匹配。
aliases: [AddIngredientValues, 让自定义食材下锅, 自定义物品放进烹饪锅, 给物品添加锅料数值, 修改食材标签值, 锅不收自定义食材, 食材下锅但煮不出目标料理]
tags: [modding, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: [actions.lua, componentactions.lua, components/container.lua, components/container_replica.lua, components/stewer.lua, containers.lua, cooking.lua, languages/chinese_s.po, mods.lua, modutil.lua, prefabs/cookpot.lua, prefabs/cutgrass.lua, prefabs/meats.lua, prefabs/portablecookpot.lua, prefabs/preparedfoods.lua, preparedfoods.lua, preparednonfoods.lua, screens/consolescreen.lua, spicedfoods.lua, widgets/invslot.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddIngredientValues 注册烹饪食材

## 快速判断

- 在已启用模组的 `modmain.lua` 顶层直接调用 `AddIngredientValues`。它立即按烹饪食材键写入本进程的食材表，无需等世界实例创建。食材键通常为 Prefab 名，有原版烹饪别名时填映射目标。纯世界生成环境在注入该接口前返回，游戏运行时的模组装载才执行 `modmain.lua`。[环境注入](../../../../raw/current/scripts/mods.lua#L317) [加载顺序](../../../../raw/current/scripts/mods.lua#L539-L547) [世界生成分界](../../../../raw/current/scripts/modutil.lua#L430-L438) [公开入口](../../../../raw/current/scripts/modutil.lua#L636-L640) [写入键](../../../../raw/current/scripts/cooking.lua#L46-L59) [别名查询](../../../../raw/current/scripts/cooking.lua#L178-L187)
- 烹饪锅 `cookpot`、已部署的便携烹饪锅 `portablecookpot` 和远古窑 `archive_cookpot` 共用食材准入规则。联机时让服务端和参与玩家的客户端加载同一份登记，投料判断在两端都会读取本地食材表。模组声明见 [[reference/api/modinfo/fields#运行端与用户配置|运行端与用户配置]]。[锅具过滤](../../../../raw/current/scripts/containers.lua#L373-L390) [服务端投料](../../../../raw/current/scripts/components/container.lua#L447-L451) [客户端槽位](../../../../raw/current/scripts/widgets/invslot.lua#L116-L124) [副本过滤](../../../../raw/current/scripts/components/container_replica.lua#L340-L374)
- 食材登记决定锅的食材过滤与配方测试可读取的数据。要添加料理定义，用 [[reference/api/cooking/add-cooker-recipe|AddCookerRecipe]] 按锅名登记带 `test` 的配方，开煮时再从该锅的匹配项中选方。[食材写入](../../../../raw/current/scripts/cooking.lua#L45-L72) [料理写入](../../../../raw/current/scripts/modutil.lua#L642-L653) [按锅测试](../../../../raw/current/scripts/cooking.lua#L238-L265)

## 关键接口

`AddIngredientValues(names, tags, cancook, candry)` 直接登记食材数据，正常完成时无返回值。模组环境包装先加载 `cooking` 模块，再转交四个参数。[包装](../../../../raw/current/scripts/modutil.lua#L636-L640) [实现](../../../../raw/current/scripts/cooking.lua#L45-L72)

| 参数 | 传入方式与效果 |
|---|---|
| `names` | 烹饪食材键的数组，如 `{ "mymod_herb" }`。通常使用 Prefab 名，命中烹饪别名时使用映射目标。写入使用传入的键，别名转换发生在投料查询和开煮汇总时。重复登记同一个键会整项替换，先前的值不会合并。[建表与赋值](../../../../raw/current/scripts/cooking.lua#L46-L59) [投料查询](../../../../raw/current/scripts/cooking.lua#L178-L187) [开煮汇总](../../../../raw/current/scripts/cooking.lua#L217-L227) |
| `tags` | 类别名到数值的表，如 `{ veggie = 0.5 }`。每份食材的值按类别相加，传给配方 `test`。这是烹饪数据，物品实体上的 `AddTag` 与 `edible` 数据是独立设置。新类别需要配方主动读取才会影响匹配。[值的汇总](../../../../raw/current/scripts/cooking.lua#L217-L231) [配方测试](../../../../raw/current/scripts/cooking.lua#L238-L247) [蔬菜值实例](../../../../raw/current/scripts/preparedfoods.lua#L240-L249) |
| `cancook`、`candry` | 可省略。分别传 `true` 时额外建 `<name>_cooked`、`<name>_dried` 条目。复制类别值时分别写 `precook = 1`、`dried = 1`。标记在遍历 `tags` 时写入，因此空表时派生条目的标签也为空。传入与标记同名的类别时，复制值与自动值按遍历顺序互相覆盖。熟制或晾干的产物 Prefab 与转换方式需另行准备，实际查询键与派生键不同时按查询键单独登记。[派生与复制](../../../../raw/current/scripts/cooking.lua#L46-L72) [查询键](../../../../raw/current/scripts/cooking.lua#L178-L187) |

## 关键流程

1. **投料时查资格。** 三种锅将各自的 `WidgetSetup` 接到同一组 `containers` 参数。常规空槽放入先经过容器规则，再由锅的 `itemtestfn` 检查 Prefab 的 `IsCookingIngredient` 结果和锅是否带 `burnt` 标签。客户端的 `container_replica` 也按自身 Prefab 装载同一过滤配置。[固定锅接线](../../../../raw/current/scripts/prefabs/cookpot.lua#L251-L265) [便携锅接线](../../../../raw/current/scripts/prefabs/portablecookpot.lua#L271-L290) [配置装入及过滤](../../../../raw/current/scripts/containers.lua#L9-L17) [共享参数](../../../../raw/current/scripts/containers.lua#L373-L390) [容器规则](../../../../raw/current/scripts/components/container.lua#L269-L296) [客户端装入](../../../../raw/current/scripts/components/container_replica.lua#L44-L53) [食材查询](../../../../raw/current/scripts/cooking.lua#L178-L187)
2. **开煮时读食材值。** 烹饪按钮会发起 `COOK`，满足场景动作条件时对锅右键也会发起同一动作。主模拟的 `stewer` 动作分支会处理已在煮、别人占用和四格未满这几种情况。进入 `StartCooking` 后，每个占用槽取一个 `prefab`。`CalculateRecipe` 先应用别名映射，再汇总配方测试所需的 `names`（食材键到出现次数）与 `tags`（类别到合计值）。[按钮与格数](../../../../raw/current/scripts/containers.lua#L348-L386) [场景动作](../../../../raw/current/scripts/componentactions.lua#L846-L862) [主模拟动作](../../../../raw/current/scripts/actions.lua#L2042-L2054) [满格与取料](../../../../raw/current/scripts/components/stewer.lua#L122-L148) [别名](../../../../raw/current/scripts/cooking.lua#L178-L187) [汇总](../../../../raw/current/scripts/cooking.lua#L217-L231)
3. **按锅选出产物。** `StartCooking` 以锅实例的 `inst.prefab` 作锅名，`CalculateRecipe` 调用各候选的 `test(cooker, names, tags)`，保留最高优先级候选，再按权重选产物。三种锅共享食材数据，锅内配方表分别登记，例如原版沃利专属料理登记给 `portablecookpot`。锅启动计时时已存下 `stewer.product` 并清空原料，下一次开煮才会重新汇总食材值。[各锅配方登记](../../../../raw/current/scripts/cooking.lua#L189-L203) [匹配与选择](../../../../raw/current/scripts/cooking.lua#L238-L288) [记录产物](../../../../raw/current/scripts/components/stewer.lua#L130-L148) [计时与清料](../../../../raw/current/scripts/components/stewer.lua#L167-L176)

## 典型接入

### 让采下的草可以下锅并贡献蔬菜值

在已能载入的模组根目录，把下面一行放入 `modmain.lua` 顶层。联机测试按 [[reference/api/modinfo/fields#运行端与用户配置|需客户端加载的服务端模组]] 声明并让两端启用。示例复用原版物品 `cutgrass`，无需额外素材。应用到自定义物品时，先确保该物品已注册且可进容器，再按上表把 `cutgrass` 换成对应的烹饪食材键。[草的组件](../../../../raw/current/scripts/prefabs/cutgrass.lua#L27-L39) [草的注册](../../../../raw/current/scripts/prefabs/cutgrass.lua#L63) [简中名称](../../../../raw/current/scripts/languages/chinese_s.po#L344695-L344697) [容器准入](../../../../raw/current/scripts/components/container.lua#L269-L296)

```lua
AddIngredientValues({ "cutgrass" }, { veggie = 0.125 })
```

1. **先看登记。** 世界载入后，在服务端执行下方整行，预期打印 `true` 与 `0.125`。查双端差异时，再在远端客户端确认控制台处于本地（`Local`）模式后执行。远端管理员在世界内打开控制台时默认是远程（`Remote`），命令会发到服务端。如果显示远程，单按 `Ctrl` 切到本地再粘贴。第一项为 `false` 时，检查该进程的模组启用、加载报错和食材键。若第一项为 `true` 而数值缺失或不同，检查有没有其他登记替换了同一个键。如果两项正确但放不进去，再检查锅具、槽位和物品的容器限制。[默认模式](../../../../raw/current/scripts/screens/consolescreen.lua#L31-L34) [模式设置](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L77) [快捷键](../../../../raw/current/scripts/screens/consolescreen.lua#L149-L150) [命令分流](../../../../raw/current/scripts/screens/consolescreen.lua#L169-L174) [简中模式标记](../../../../raw/current/scripts/languages/chinese_s.po#L428215-L428222) [模组加载报错](../../../../raw/current/scripts/mods.lua#L550-L576) [登记与查询](../../../../raw/current/scripts/cooking.lua#L45-L59) [食材表导出](../../../../raw/current/scripts/cooking.lua#L324) [容器准入](../../../../raw/current/scripts/components/container.lua#L269-L296) [锅具过滤](../../../../raw/current/scripts/containers.lua#L373-L375)

   ```lua
   local cooking = require("cooking"); local data = cooking.ingredients.cutgrass; print(cooking.IsCookingIngredient("cutgrass"), data and data.tags.veggie)
   ```

2. **再看开煮。** 只启用示例模组，在正常的 `cookpot` 里放四份采下的草，每格一份。开煮时合计 `veggie = 0.5`，达到 `ratatouille` 的门槛，及时收取应得到蔬菜杂烩。把单份值改成 `0.0625`、重新加载世界，草仍可投料，但四格合计 `0.25`，这锅改出潮湿黏糊 `wetgoop`。停用示例并重新加载后，原版锅的食材表会拒收 `cutgrass`。[按槽收集](../../../../raw/current/scripts/components/stewer.lua#L130-L148) [蔬菜杂烩判定](../../../../raw/current/scripts/preparedfoods.lua#L240-L249) [潮湿黏糊判定](../../../../raw/current/scripts/preparedfoods.lua#L352-L363) [其他普通锅配方检查范围](../../../../raw/current/scripts/preparedfoods.lua#L3-L1107) [非食品配方](../../../../raw/current/scripts/preparednonfoods.lua#L3-L54) [成品注册](../../../../raw/current/scripts/prefabs/preparedfoods.lua#L165-L172) [收取成品](../../../../raw/current/scripts/components/stewer.lua#L276-L285) [原版食材登记范围](../../../../raw/current/scripts/cooking.lua#L85-L187) [蔬菜杂烩译名](../../../../raw/current/scripts/languages/chinese_s.po#L351280-L351282) [潮湿黏糊译名](../../../../raw/current/scripts/languages/chinese_s.po#L354800-L354802)

## 常见陷阱与限制

- 改原版熟肉的锅料值时，传 `{ "meat_cooked" }`。熟肉的 Prefab 名是 `cookedmeat`，投料和开煮都会把它映射到食材键 `meat_cooked`。重登生食材时，已存在的熟、干键各自保留原条目，只有再次写到对应键才替换。[熟肉 Prefab](../../../../raw/current/scripts/prefabs/meats.lua#L904) [写入键](../../../../raw/current/scripts/cooking.lua#L45-L72) [投料别名](../../../../raw/current/scripts/cooking.lua#L178-L187) [汇总别名](../../../../raw/current/scripts/cooking.lua#L217-L227)
- [[reference/prefabs/portable-spicer|便携香料站]]有独立的槽位过滤，接受具备相应标签的成品或香料，并排除 `wetgoop`。它也走 `stewer` 选方，但原版调味配方的 `test` 检查名称计数。只增加食材值无法让普通原料通过调味槽位。[调味槽位](../../../../raw/current/scripts/containers.lua#L425-L432) [调味配方登记](../../../../raw/current/scripts/cooking.lua#L205-L208) [调味测试](../../../../raw/current/scripts/spicedfoods.lua#L25-L35)

## 验证记录

- 2026-12-03，Steam buildid 26797476。核对模组环境、食材键与变体、三种锅的双端投料查询、主模拟开煮汇总和选方，以及控制台命令分流与普通锅示例的两组原版配方匹配结果。
- 未覆盖自定义容器过滤、模组间加载顺序冲突及配方改写，也未核验前端局部加载下调用此 API 的效果。
- 游戏运行未执行。示例的打印、投料和产物为同版源码推导的预期。

锅具与计时见 [[reference/prefabs/cookpot#从投料到取出|烹饪锅与远古窑]]、[[reference/prefabs/portable-cookpot|便携烹饪锅]]、[[reference/components/stewer|stewer]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/cooking/index|烹饪 API]]。
