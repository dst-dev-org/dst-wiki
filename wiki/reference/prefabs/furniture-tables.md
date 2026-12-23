---
title: "木石家具桌"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "木圆桌、木方桌、圆石桌和方石桌共享单件装饰位。装饰仍是独立物品，可拾回，桌毁时按路径抛出。木石版区别在木工门槛、朝向和燃烧。"
aliases: ["stone_table_round", "stone_table_square", "wood_table_round", "wood_table_square", "stone_table_round_placer", "stone_table_square_placer", "wood_table_round_placer", "wood_table_square_placer", "round_table_cawnival", "round_table_fantasy", "round_table_hallowed", "round_table_handmade", "round_table_rose", "round_table_western", "wood_table_cawnival", "wood_table_fantasy", "wood_table_hallowed", "wood_table_handmade", "wood_table_rose", "wood_table_western", "stonetable_round_shell", "stonetable_round_victorianblack", "stonetable_round_victorianbrass", "stonetable_round_victorianbronze", "stonetable_square_rose", "stonetable_square_shell", "stonetable_square_victorianblack", "stonetable_square_victorianbrass", "stonetable_square_victorianbronze", "木石家具桌", "木圆桌", "木方桌", "圆石桌", "方石桌", "桌面摆放装饰", "珍珠桌椅装饰分"]
tags: [prefab, building, actions, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/furniture_tables.lua", "languages/chinese_s.po", "recipes.lua", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/furnituredecortaker.lua", "components/furnituredecor.lua", "prefabs/decor_lamp.lua", "components/pearldecorationscore.lua", "components/savedrotation.lua", "entityscript.lua", "components/burnable.lua", "components/workable.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabs/staff_common.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 木石家具桌

## 快速判断

- 四张桌均为固定建筑，共用一个实体装饰位。用 `furnituredecor` 摆件触发 `GIVE`，成功后桌面显示该件实际物品，直接拾起摆件可释放槽位。[桌体接线](../../../raw/current/scripts/prefabs/furniture_tables.lua#L144-L164) [动作候选](../../../raw/current/scripts/componentactions.lua#L1331-L1335) [组件结算](../../../raw/current/scripts/components/furnituredecortaker.lua#L33-L47)
- 木桌要木工 2，石桌要木工 3。原始圆桌无面向，原始方桌四面向。桌面灯具可运行自身回调，桌的职责是承放实体。插入药草或荧光果要走 [[reference/prefabs/endtable|茶几]] 的插花链。[木制配方](../../../raw/current/scripts/recipes.lua#L1036-L1037) [石制配方](../../../raw/current/scripts/recipes.lua#L1045-L1046) [面向](../../../raw/current/scripts/prefabs/furniture_tables.lua#L131-L142) [摆放灯具](../../../raw/current/scripts/prefabs/decor_lamp.lua#L74-L85)

## 注册与构造

| 主体及简中名 | `AddTable` 传参 | 配方与燃烧 |
|---|---|---|
| `wood_table_round` 木圆桌 | `wood_table` bank、圆桌 build、无面向、检查键 `WOOD_TABLE`。[工厂参数](../../../raw/current/scripts/prefabs/furniture_tables.lua#L208-L218) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355255-L355257) | 木工 2，木板 2＋绳子 1，可燃。[配方](../../../raw/current/scripts/recipes.lua#L1036-L1037) |
| `wood_table_square` 木方桌 | 共用 bank、方桌 build、四面向、同检查键。[工厂参数](../../../raw/current/scripts/prefabs/furniture_tables.lua#L221-L230) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355260-L355262) | 同木圆桌。 |
| `stone_table_round` 圆石桌 | 共用 bank、石圆桌 build、无面向、检查键 `STONE_TABLE`。[工厂参数](../../../raw/current/scripts/prefabs/furniture_tables.lua#L233-L243) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352880-L352882) | 木工 3，切石 3＋绳子 2，工厂不挂可燃组件。[配方](../../../raw/current/scripts/recipes.lua#L1045-L1046) |
| `stone_table_square` 方石桌 | 共用 bank、石方桌 build、四面向、同检查键。[工厂参数](../../../raw/current/scripts/prefabs/furniture_tables.lua#L246-L255) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352885-L352887) | 同圆石桌。 |
| `wood_table_round_placer`、`wood_table_square_placer`、`stone_table_round_placer`、`stone_table_square_placer` | 工厂用主体名加 `_placer` 生成放置预览，四个配方分别引用。 | 预览用同组 bank/build 与 `idle`，无主体装饰槽。[返回](../../../raw/current/scripts/prefabs/furniture_tables.lua#L202-L204) |

工厂共用 0.7 障碍物理尺寸和 0.875 放置智能半径，配方落点最小间距为 1.75。桌体在 `SetPristine` 前设置 `decortable`、`structure` 标签；主模拟再挂单槽、状态检查、掉落、延迟读档应用的 `savedrotation` 与 5 点锤击工作量。木桌额外挂可燃与热传播。木工 2／3 的站点解锁和锯片切换归 [[reference/prefabs/carpentry_station#图纸和木工配方|锯马]]。[构造](../../../raw/current/scripts/prefabs/furniture_tables.lua#L119-L151) [主模拟](../../../raw/current/scripts/prefabs/furniture_tables.lua#L153-L197) [预制落点](../../../raw/current/scripts/recipes.lua#L1036-L1037)

跨厂皮肤分别沿各主体归属。木圆桌的 `round_table_cawnival`、`round_table_fantasy`、`round_table_hallowed`、`round_table_handmade`、`round_table_rose`、`round_table_western`；木方桌的 `wood_table_cawnival`、`wood_table_fantasy`、`wood_table_hallowed`、`wood_table_handmade`、`wood_table_rose`、`wood_table_western`；圆石桌的 `stonetable_round_shell`、`stonetable_round_victorianblack`、`stonetable_round_victorianbrass`、`stonetable_round_victorianbronze`；方石桌的 `stonetable_square_rose`、`stonetable_square_shell`、`stonetable_square_victorianblack`、`stonetable_square_victorianbrass`、`stonetable_square_victorianbronze`。两类圆桌皮肤的初始化还可用传入的面向参数，清皮肤回复无面向。[分组](../../../raw/current/scripts/prefabskins.lua#L1896-L1910) [木桌分组](../../../raw/current/scripts/prefabskins.lua#L2798-L2815) [木圆](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11062-L11126) [木方](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19797-L19861) [石桌](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12466-L12563) [皮肤回调](../../../raw/current/scripts/prefabskin.lua#L226-L235) [石桌回调](../../../raw/current/scripts/prefabskin.lua#L262-L271)

## 关联机制导航

| 对象 | 本设施如何接入 | 证据 |
|---|---|---|
| 组件 [[reference/components/furnituredecortaker]]、[[reference/components/furnituredecor]] | 桌体维护单件、接收标签和三个物品监听；物品端保存是否在家具上的状态并消费摆上／取下回调。 | [桌体回调](../../../raw/current/scripts/prefabs/furniture_tables.lua#L8-L27) [单槽接线](../../../raw/current/scripts/prefabs/furniture_tables.lua#L155-L159) [物品回调](../../../raw/current/scripts/components/furnituredecor.lua#L32-L48) |
| 玩家动作和 SG | 对空桌提供 `GIVE` 候选，主模拟执行重验；普通 `give` 第 13 帧执行已缓冲动作。 | [候选](../../../raw/current/scripts/componentactions.lua#L1331-L1335) [执行](../../../raw/current/scripts/actions.lua#L2334-L2340) [玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1269-L1278) [执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12383-L12397) |
| 组件 [[reference/components/savedrotation]]、[[reference/components/workable]]、[[reference/components/lootdropper]] 与 `collapse_small` | 保存桌身朝向；锤击播放反馈，末锤用木或石倒塌表现、结算建筑掉落、抛物并移除本体。 | [构造配置](../../../raw/current/scripts/prefabs/furniture_tables.lua#L167-L178) [锤毁回调](../../../raw/current/scripts/prefabs/furniture_tables.lua#L30-L52) [[reference/prefabs/collapse_big|建筑倒塌特效]]，见[依赖声明](../../../raw/current/scripts/prefabs/furniture_tables.lua#L114-L117) |

## 放上什么，放上后如何生效

- **准入与占用。** 常规候选从摆件侧的 `furnituredecor` 收集，查桌上的接收标签。执行时 `AbleToAcceptDecor` 查物品和 `enabled`；四桌的自定义测试只再检查物品非空，无第二张物品类型表。成功从堆叠拆一件，或将单件从持有者移出，随后记入 `decor_item`、取消接收标签。直接调 `AcceptDecor` 会绕过 `AbleToAcceptDecor`，程序布置应自行保持空槽约束。[候选与执行](../../../raw/current/scripts/actions.lua#L2334-L2340) [桌体测试](../../../raw/current/scripts/prefabs/furniture_tables.lua#L8-L10) [组件](../../../raw/current/scripts/components/furnituredecortaker.lua#L59-L99)
- **呈现与取回。** 桌回调令有 Physics 的摆件暂停物理，有 Follower 的摆件跟随桌的 `swap_object`，再由物品端 `PutOnFurniture` 执行自身效果。比如 `decor_lamp` 摆上时重启自身开关，仍要求有燃料且未被持有，消耗及灯光也由灯处理。摆件被拾起或进入库存会摘下跟随、恢复物理并释放桌位；摆件直接移除走无实例的回调分支。[桌回调](../../../raw/current/scripts/prefabs/furniture_tables.lua#L12-L27) [物品拾取与移除](../../../raw/current/scripts/components/furnituredecortaker.lua#L26-L47) [灯的开关](../../../raw/current/scripts/prefabs/decor_lamp.lua#L7-L41) [灯体挂接](../../../raw/current/scripts/prefabs/decor_lamp.lua#L73-L85)
- **隐士装饰。** 珍珠住处启用评分后，符合范围／扫描门禁的桌按 `furnituredecortaker` 计分，空桌 2 分，有实体记录 5 分，此类普通评分封顶 15。带 `furnituredecor` 的摆件仍在家具上时从杂物判断早退。这里只核验桌位计分，独特摆件自己的类别由评分器另行处理。[普通分值](../../../raw/current/scripts/tuning.lua#L9214-L9216) [桌位消费](../../../raw/current/scripts/components/pearldecorationscore.lua#L168-L175) [识别及排除](../../../raw/current/scripts/components/pearldecorationscore.lua#L402-L411) [范围和裁剪](../../../raw/current/scripts/components/pearldecorationscore.lua#L476-L512)

## 烧拆与读档

- **锤与拆解。** 普通锤击初始 5 点，末锤完成倒塌、配方返料，再取出并抛桌面物品。通常未焦未燃烧时，按配方逐项折半向上取整，木桌返木板 1＋绳子 1，石桌返切石 2＋绳子 1。拆解法杖先走其返料，再发 `ondeconstructstructure` 让桌子抛出摆件，随后处理宿主移除。[锤回调](../../../raw/current/scripts/prefabs/furniture_tables.lua#L30-L52) [拆解监听](../../../raw/current/scripts/prefabs/furniture_tables.lua#L174-L183) [配方掉落](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [法杖返料](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L674) [事件顺序](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)
- **木桌烧尽。** 点燃记录施用者或来源的 `controlled_burner`，正常熄火清记录。烧尽事件先取下并抛摆件，普通烧尽后会尝试点燃有 `burnable` 的摆件，受控燃烧分支跳过这次点火。取出暂时重开单槽，烧尽回调再禁用接收。结构焦化会把剩余锤击设成 1。[着火与烧尽](../../../raw/current/scripts/prefabs/furniture_tables.lua#L63-L104) [事件顺序](../../../raw/current/scripts/components/burnable.lua#L291-L299) [焦化工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70)
- **读档。** 单槽保存摆件 GUID 与实体引用，组件 `LoadPostPass` 能找到对应实体才重放接收，从而恢复跟随与物品回调。木桌正在燃烧或已焦时记焦化及受控燃烧字段。组件 postpass 先于宿主 postpass，因此读档先恢复摆件，随后焦档再发 `onburnt` 抛出并禁用，最后走默认焦化。桌身朝向由 `savedrotation` 另存并延迟应用。[槽位存档](../../../raw/current/scripts/components/furnituredecortaker.lua#L124-L140) [postpass 顺序](../../../raw/current/scripts/entityscript.lua#L1972-L1984) [桌体焦档](../../../raw/current/scripts/prefabs/furniture_tables.lua#L85-L104) [朝向](../../../raw/current/scripts/components/savedrotation.lua#L7-L25)

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。覆盖四张主体、四个本厂预览、皮肤归属和共同回调、桌面物品实际入口、评分、锤拆和焦档顺序。
- 游戏未运行。未实测多人抢放、皮肤视觉、不同平台的物品跟随落点及模组自定义装饰。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
