---
title: "调味料本体（spice_garlic、spice_sugar、spice_chili、spice_salt）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "四件调味料成品共用 MakeSpice 工厂，是 Warly 专属加工链的中转物品：无 edible、不能进普通烹饪锅，获得端是四条 FOODPROCESSING 一级加 professionalchef 的配方（每次产出 2 份），唯一玩法消费是便携调味设备的香料槽，按 prefab 名把做好的料理调成 <food>_<spice> 变体。"
aliases: ["spice_garlic", "spice_sugar", "spice_chili", "spice_salt", "蒜粉", "蜂蜜水晶", "辣椒碎", "调味盐"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spices.lua", "recipes.lua", "recipes_filter.lua", "recipe.lua", "containers.lua", "cooking.lua", "spicedfoods.lua", "prefabs/foodbuffs.lua", "prefabs/warly.lua", "prefabs/portableblender.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 调味料本体（spice_garlic、spice_sugar、spice_chili、spice_salt）

## 快速判断

- 职责与适用：`prefabs/spices.lua` 用单一 `MakeSpice(name)` 工厂注册四件调味料成品（文件尾 return 四件），共用 `spices` bank/build 动画，靠按注册名覆盖 `swap_spice` 符号区分外观。对象类别是**不可食的库存物品**，处于「辛香作物原料 → 调味料成品 → 调味料理变体」加工链的中段，与原料页 [[reference/prefabs/farm-crops-spice]] 是原料到成品关系，互链。[工厂](../../../raw/current/scripts/prefabs/spices.lua#L6-L44)、[注册列表](../../../raw/current/scripts/prefabs/spices.lua#L46-L49)
- 优先使用：想给做好的料理加调味效果，把调味料放进便携调味设备（`portablespicer`）香料槽生成 `<food>_<spice>` 变体，本页四件自身不携带任何食用效果；想改获得门槛或产量，改 [recipes.lua 的四条配方](../../../raw/current/scripts/recipes.lua#L101-L104)。
- 重要副作用：本体无玩法副作用；无 `edible`、无 `perishable`，`spice` 标签的唯一消费分支是 portablespicer 槽位过滤（见关联机制导航）。
- 修改边界：本页覆盖四个调味料注册本体、获得配方与消费归属。站点流程及成品调味规则见关联机制导航，buff 效果数值见对应源码入口。

## 注册与构造

四件同一工厂、同一 `fn`：`SetPristine` 前挂 Transform／AnimState／Network、库存物理，写 `spices` bank／build 并播 `idle`，`OverrideSymbol("swap_spice", "spices", name)` 换香料色，`scrapbook_overridedata` 供采集册；打 `spice` 标签、挂浮水。主模拟端依次补 `stackable`（上限 40）→ `inspectable` → `inventoryitem` → `MakeHauntableLaunch`；**没有** `edible`、`perishable`、`cookable`。[构造](../../../raw/current/scripts/prefabs/spices.lua#L7-L41)、[符号与图鉴覆盖](../../../raw/current/scripts/prefabs/spices.lua#L19-L20)、[标签](../../../raw/current/scripts/prefabs/spices.lua#L22-L22)、[主模拟组件](../../../raw/current/scripts/prefabs/spices.lua#L32-L38)

四件差异只有两处：`swap_spice` 符号取注册名；浮水缩放 `spice_garlic` 用 0.85，其余三件用 0.7——`MakeInventoryFloatable` 的第四参 `scale` 按 `name == "spice_garlic"` 三目取值（第三参垂直偏移 `offset` 传 nil），按件复制工厂时不要把这个条件压平成常数。[浮水](../../../raw/current/scripts/prefabs/spices.lua#L24-L24)、[签名](../../../raw/current/scripts/standardcomponents.lua#L1565)

| 注册名 | 中文名 | 获得配方 |
|---|---|---|
| `spice_garlic` | 蒜粉[名](../../../raw/current/scripts/languages/chinese_s.po#L352595-L352597) | garlic ×3；配方 garlic 原料格的图标 override `quagmire_garlic.tex`（经 Ingredient 第五参存为原料 image，不改成品图标）[配方](../../../raw/current/scripts/recipes.lua#L101-L101)、[原料 image](../../../raw/current/scripts/recipe.lua#L5-L21) |
| `spice_sugar` | 蜂蜜水晶[名](../../../raw/current/scripts/languages/chinese_s.po#L352615-L352617) | honey ×3[配方](../../../raw/current/scripts/recipes.lua#L102-L102) |
| `spice_chili` | 辣椒碎[名](../../../raw/current/scripts/languages/chinese_s.po#L352585-L352587) | pepper ×3[配方](../../../raw/current/scripts/recipes.lua#L103-L103) |
| `spice_salt` | 调味盐[名](../../../raw/current/scripts/languages/chinese_s.po#L352605-L352607) | saltrock ×3；原料是独立注册的盐晶，见 [[reference/prefabs/saltrock]]，与本页是原料到成品关系[配方](../../../raw/current/scripts/recipes.lua#L104-L104) |

四条配方统一：`TECH.FOODPROCESSING_ONE`（等价 `FOODPROCESSING = 1` 的一级科技）＋`builder_tag="professionalchef"`＋`numtogive=2`（每次产出 2 件）＋`nounlock=true`（不进解锁树，满足门槛即常驻）。FOODPROCESSING 科技树由 portableblender 提供，其 prototyper 限 `professionalchef` 使用、deployable 限 `masterchef` 部署；官方角色里只有 Warly 同时挂这两个标签，builder 按 `recipe.builder_tag` 过滤制作者，所以整条获得链非 Warly 不可达。[门槛](../../../raw/current/scripts/recipes.lua#L101-L104)、[科技定义](../../../raw/current/scripts/constants.lua#L1289-L1289)、[科技树](../../../raw/current/scripts/tuning.lua#L1395-L1397)、[prototyper](../../../raw/current/scripts/prefabs/portableblender.lua#L154-L158)、[deployable](../../../raw/current/scripts/prefabs/portableblender.lua#L241-L241)、[Warly 标签](../../../raw/current/scripts/prefabs/warly.lua#L18-L19)、[builder 过滤](../../../raw/current/scripts/components/builder.lua#L869-L873)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`stackable` | 主模拟端挂载，`maxsize = TUNING.STACK_SIZE_SMALLITEM`（40，组件默认 20） | 四件同值，可叠 40 | [[reference/components/stackable#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/spices.lua#L32-L33)、[取值](../../../raw/current/scripts/tuning.lua#L83-L83) |
| 组件：`inventoryitem`／`inspectable`／hauntable | 可拾取、可检视、可被作祟抛出；无 imagename／overrideimage 覆盖，物品栏图片默认按各自注册名查 tex／图集（如 `spice_garlic.tex`），场景实体共用 `spices` 动画与 `swap_spice` 符号 | 三组件仅主模拟挂载；物品栏图片读取走 Replica，两端 HUD 通用 | [[reference/components/inventoryitem]]、[[reference/components/hauntable]]；[接线](../../../raw/current/scripts/prefabs/spices.lua#L35-L38)、[物品栏取图](../../../raw/current/scripts/widgets/itemtile.lua#L64-L72)、[缺省映射](../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L168) |
| 标签：`spice` | `SetPristine` 前打上，两端实体都有 | 全 scripts 检索 `"spice"` 的消费分支只有 portablespicer 槽位过滤一处；厨师袋 `spicepack` 无 itemtestfn、不按该标签过滤 | [打标签](../../../raw/current/scripts/prefabs/spices.lua#L22-L22)、[消费分支](../../../raw/current/scripts/containers.lua#L425-L432)、[spicepack 无过滤](../../../raw/current/scripts/containers.lua#L49-L61) |
| 关联 Prefab：`portablespicer`（含 `portablespicer_item`） | 唯一玩法消费者：槽 1 收未调味 `preparedfood`、槽 2 收 `spice` 标签物品、显式排除 `wetgoop`；`spicedfoods` 全表注册为其 cooker 配方 | 容器与 Replica 共用同一 itemtestfn（两端均拒 `wetgoop`、错位与已调味菜，并拒 `burnt` 宿主）；客户端槽位交互经 `CanTakeItemInSlot` 预判，烹饪结算在主模拟；按钮文本 `STRINGS.ACTIONS.SPICE` | [[reference/prefabs/portable-spicer#关联机制导航|便携香料站]]；[槽位与过滤](../../../raw/current/scripts/containers.lua#L396-L432)、[参数同步](../../../raw/current/scripts/components/container.lua#L86-L97)、[远端初始化](../../../raw/current/scripts/components/container_replica.lua#L47-L47)、[Replica 判定](../../../raw/current/scripts/components/container_replica.lua#L340-L384)、[客户端预判](../../../raw/current/scripts/widgets/invslot.lua#L108-L132)、[cooker 注册](../../../raw/current/scripts/cooking.lua#L205-L208) |
| 关联数据：`<food>_<spice>` 调味变体 | `GenerateSpicedFoods` 把 `preparedfoods`／`preparedfoods_warly` 与 SPICES 表笛卡尔积成调味配方，test 用 `names[spicename]`——调味料按 prefab 名参与判定、不依赖 edible；chili 有加热特例；SPICE_SALT 无 on-eaten buff | 主模拟烹饪判定；配方经 `AddCookerRecipe("portablespicer")` 注册 | [[reference/prefabs/crockpot-everyday-meats#锅料理调味变体|成品调味共用规则]]；[SPICES 表](../../../raw/current/scripts/spicedfoods.lua#L17-L22)、[生成](../../../raw/current/scripts/spicedfoods.lua#L25-L81)、[名字计数](../../../raw/current/scripts/spicedfoods.lua#L29-L34) |
| 关联 Prefab：`buff_attack`／`buff_playerabsorption`／`buff_workeffectiveness` | garlic→playerabsorption、sugar→workeffectiveness、chili→attack 的进食 debuff 挂在调味变体上；本体是独立注册的 buff prefab（`Prefab("buff_"..name)`） | 独立注册，效果数值归 buff 宿主页 | 源码入口（Wiki 待建）：[SPICES 挂接](../../../raw/current/scripts/spicedfoods.lua#L5-L22)、[注册](../../../raw/current/scripts/prefabs/foodbuffs.lua#L213-L225) |
| 数据：制作过滤器 | 四件在 `recipes_filter` 归 `-- portableblender` 组 | 只影响制作菜单分组 | [分组](../../../raw/current/scripts/recipes_filter.lua#L596-L600) |
| 资源：`anim/spices.zip` | 唯一资产声明；bank/build `spices`＋`swap_spice` 符号 | 四件共用 | [声明](../../../raw/current/scripts/prefabs/spices.lua#L1-L4)、[动画设置](../../../raw/current/scripts/prefabs/spices.lua#L16-L18) |
| 数据：简中名称 | NAMES 实显名见上表；变体名模板 `SPICE_*_FOOD`（辣{food}／蒜香{food}／咸的{food}／甜{food}），检视语在 DESCRIBE | 简中 | [变体名](../../../raw/current/scripts/languages/chinese_s.po#L352585-L352621)、[检视语](../../../raw/current/scripts/languages/chinese_s.po#L20019-L20037) |

## 常见陷阱与限制

- 误区：把调味料当可食食物或普通锅食材。工厂组件列表封闭、不挂 `edible`，进食与喂食动作只给带 `edible_<类型>` 标签的物品出 EAT／FEED 候选；普通烹饪锅 itemtestfn 只放行 `cooking.IsCookingIngredient` 通过的 prefab（portablecookpot／archive_cookpot 复用同一过滤），该函数查封闭表 `ingredients`，表只由 `AddIngredientValues` 调用清单填充，四个注册名都不在。检索范围：全 scripts 检索 `"spice"` 标签与四个注册名，除 portablespicer 槽位、配方表、制作过滤器与采集册／皮肤解锁外无其他消费分支。[EAT 分支](../../../raw/current/scripts/componentactions.lua#L2656-L2698)、[FEED 分支](../../../raw/current/scripts/componentactions.lua#L1155-L1194)、[标签来源](../../../raw/current/scripts/components/edible.lua#L15-L15)、[锅过滤](../../../raw/current/scripts/containers.lua#L373-L375)、[复用](../../../raw/current/scripts/containers.lua#L389-L390)、[封闭表](../../../raw/current/scripts/cooking.lua#L185-L186)、[填充清单](../../../raw/current/scripts/cooking.lua#L87-L175)
- 边界：浮水缩放 0.85 只在 `name == "spice_garlic"` 分支成立，其余三件是 0.7；同页变体调味食物统一用 `{"med", nil, {0.85, 0.7, 0.85}}`，与本体的单值缩放不是一套写法。[本体](../../../raw/current/scripts/prefabs/spices.lua#L24-L24)、[变体](../../../raw/current/scripts/spicedfoods.lua#L42-L42)

## 验证记录

- 源码审阅：2026-11-11，steam build 26474873。核验了 `spices.lua` 全文、四条配方与门槛（recipes／constants／tuning／warly／portableblender／builder）、`spice` 标签与四个注册名的全仓消费检索、spicedfoods 生成与 portablespicer 槽位过滤、cookpot 的 `IsCookingIngredient` 封闭表、三个 buff 的注册位置、简中 NAMES 实显名。未覆盖：portablespicer 烹饪流程与动作细节（设备页）、调味变体的生成展开与食用结算（变体页）、buff 效果数值与时长（buff 宿主页）、游戏运行。
- 结构检查：validate_page.py 通过（2026-11-11，simple 档，69 行／11.5 KiB，无问题；仅结构校验，不含源码锚点与语义）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/farm-crops-spice]]：辛香作物原料（garlic／pepper 及熟形态），本页调味料的来源侧。
- [[reference/prefabs/saltrock]]：`spice_salt` 的原料盐晶。
- 调味增益的独立 Prefab 页待建，源码入口见上表的 buff 行。

返回 [[index/reference/prefabs/special-food-index|节庆、角色与特殊食品索引]]、[[index/reference/prefabs/index|Prefab 索引]]。
