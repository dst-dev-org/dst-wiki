---
title: "烹饪指南与食谱卡（cookbook、cookingrecipecard）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "两件互不教学的食物资料纸品：烹饪指南（cookbook）走 READ＋simplebook 打开客户端烹饪指南界面，列出全部锅类菜谱槽位但只显示账号已解锁的内容，读后不消耗；食谱卡（cookingrecipecard）生成时随机锁定一道锅菜、名字按 {item}食谱卡 模板拼、检视时给出该菜配料，没有 teacher 也不消耗、可在制图桌擦成莎纸。"
aliases: ["cookbook", "cookingrecipecard", "烹饪指南", "食谱卡", "{item}食谱卡", "Cookbook", "Recipe Card"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cookbook.lua", "prefabs/cookingrecipecard.lua", "components/simplebook.lua", "components/erasablepaper.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "popupmanager.lua", "screens/cookbookpopupscreen.lua", "widgets/redux/cookbookwidget.lua", "widgets/redux/cookbookpage_crockpot.lua", "screens/redux/scrapbookdata.lua", "cooking.lua", "recipes.lua", "map/boons.lua", "messagebottletreasures.lua", "prefabs/tumbleweed.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 烹饪指南与食谱卡（cookbook、cookingrecipecard）

## 快速判断

- 职责与适用：两件都是可入栏纸品，但职责不同——`cookbook` 是"打开菜谱界面"的**可复用**工具书；`cookingrecipecard` 是"一张卡=一道锅菜"的**信息道具**，只在本体检视描述里给配料。要查"界面看到的是谁的菜谱数据"看[读指南](#关键流程读指南打开的是客户端图鉴)小节；要查单卡数据从哪来直接看 `recipe_cards`。[注册](../../../raw/current/scripts/prefabs/cookbook.lua#L58-L58)、[注册](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L97-L97)
- 优先使用：需要"随时翻全部菜谱"用 `cookbook`（配方可造、读不消耗）；需要"给玩家一条指向某道菜的线索"用 `cookingrecipecard`——默认在**生成时**随机定一张（`PickRandomRecipe`），但卡的两项字段由文件内 `SetRecipe` 写入、`OnLoad` 也会按存档 `r`／`c` 重设，并非锁死；`SetRecipe` 是 local 函数，模组没有可直接调用的公开接口。
- 重要副作用：指南读后只弹 `POPUPS.COOKBOOK`，不扣物品、不改配方、不给科技；食谱卡没有 `teacher`／`scrapbookable`，检视只走 `inspectable.getspecialdescription`，也不会解锁配方。食谱卡挂 `erasablepaper`，在制图桌可擦成 1 张莎纸；指南**没有** `erasablepaper`，制图桌不会对它出现擦除动作。
- 修改边界：锅类菜谱表（`preparedfoods`／`cooking`）、食用效果（`edible`／`perishable`）与界面控件内部不在本页展开；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cookbook` | `fn`：公共端 Transform/AnimState/SoundEmitter/Network＋`MakeInventoryPhysics`、bank/build `cookbook`、缩放 1.2、浮水、`simplebook` 与 `bookcabinet_item` 标签 → 主模拟加 `inspectable`／`inventoryitem`／`simplebook`（`onreadfn = OnReadBook`）／`fuel`(MED)＋中燃＋传播＋`hauntable` | 单注册；**不挂** `stackable`／`erasablepaper`／`teacher`；`OnReadBook` 只做 `doer:ShowPopUp(POPUPS.COOKBOOK, true)`。[工厂](../../../raw/current/scripts/prefabs/cookbook.lua#L10-L56) |
| `cookingrecipecard` | `fn`：公共端同上（无缩放）、bank/build `cookingrecipecard`、浮水、拾取音 `paper` → 主模拟加 `inspectable`（`getspecialdescription = getdesc`）／`named`／`inventoryitem`／`erasablepaper`／`fuel`(SMALL)＋小燃＋传播＋`hauntable`，最后 `PickRandomRecipe` | 单注册；**不挂** `stackable`／`teacher`；每实例在生成时从 `cooking.recipe_cards` 随机取一项写入 `recipe_name`／`cooker_name`，存档字段 `r`／`c`，读档时按存档重设名称。[工厂](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L48-L95)、[随机与存档](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L15-L46) |

**名称与描述**：指南有静态名称键 `STRINGS.NAMES.COOKBOOK`＝"烹饪指南"；食谱卡走模板 `STRINGS.NAMES.COOKINGRECIPECARD`＝"{item}食谱卡"，`item` 取 `STRINGS.NAMES[配方名大写]`（如 `MEATBALLS`＝"肉丸"→"肉丸食谱卡"），缺键时退回配方名原文；描述用 `STRINGS.COOKINGRECIPECARD_DESC.BASE`＝"{name}：\n{ingredients}。"，配料逐条按 `INGREDIENTS_FIRST`／`INGREDIENTS_MORE` 拼。[指南键](../../../raw/current/scripts/languages/chinese_s.po#L344374-L344377)、[模板键](../../../raw/current/scripts/languages/chinese_s.po#L344414-L344417)、[描述模板](../../../raw/current/scripts/languages/chinese_s.po#L333829-L333832)、[拼装](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L8-L35)

## 关键流程：读指南打开的是客户端图鉴

1. 物品栏里的指南带 `simplebook`，`componentactions` 的 `simplebook` 分支无条件挂 `ACTIONS.READ`；`ACTIONS.READ.fn` 对 `targ.components.simplebook` 调 `Read(doer)` 并返回 true——**没有扣物品步骤**，也不检查理智或站姿。[挂动作](../../../raw/current/scripts/componentactions.lua#L2905-L2907)、[执行](../../../raw/current/scripts/actions.lua#L1329-L1340)
2. `SimpleBook:Read` 先 `CanEntitySeeTarget`，再调 `onreadfn`；指南的 `onreadfn` 把 `POPUPS.COOKBOOK` 置真，`POPUPS.COOKBOOK.fn` 调 `HUD:OpenCookbookScreen()` 弹出 `CookbookPopupScreen`（构造时 `SetAutopaused(true)` 自动暂停；关闭时在 `OnDestroy` 里才 `TheCookbook:ClearNewFlags()` 并 `TheCookbook:Save()` 存过滤器设置）。[组件](../../../raw/current/scripts/components/simplebook.lua#L14-L22)、[弹窗](../../../raw/current/scripts/popupmanager.lua#L149-L157)、[屏幕](../../../raw/current/scripts/screens/cookbookpopupscreen.lua#L7-L43)
3. 界面内容来自**客户端** `TheCookbook`：`CookbookWidget` 先 `ApplyOnlineProfileData()` 拉账号档案，页签分 `烹饪锅`／`便携锅`／（有模组食物时）`mod`；每格用 `TheCookbook.preparedfoods[prefab]` 判断是否解锁。[数据源](../../../raw/current/scripts/widgets/redux/cookbookwidget.lua#L28-L42)、[解锁判定](../../../raw/current/scripts/widgets/redux/cookbookpage_crockpot.lua#L495-L515)
4. 未解锁的条目**仍在列表里**，只是标题换成 `STRINGS.UI.RECIPE_BOOK.UNKNOWN_RECIPE`＝"未知"、贴图换 `cookbook_unknown.tex`、详情区不显示配料——所以"指南列出全部锅类菜谱"指的是**槽位全集**，不是内容全集。[未解锁标题](../../../raw/current/scripts/widgets/redux/cookbookpage_crockpot.lua#L239-L265)、[未知键](../../../raw/current/scripts/languages/chinese_s.po#L443074-L443077)
5. 阅读姿态由 `SGwilson` 的 `cookbook_open` 分支处理，界面关闭或状态切换时收起弹窗；服务端只负责 `ShowPopUp` 的转发，不写任何菜谱数据。[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1053)、[收起](../../../raw/current/scripts/stategraphs/SGwilson.lua#L7079-L7086)

**食谱卡不参与这条链**：它没有 `simplebook`，也没有 `teacher`；`inspectable.getspecialdescription` 只在检视时按 `cooking.recipes[cooker][recipe].card_def` 临时拼配料串，`card_def` 缺失就返回 nil（面板退回普通检视文本）。[描述生成](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L20-L35)

## 获取入口

| 物品 | 来源 | 证据 |
|---|---|---|
| `cookbook` | 配方：莎草纸×1＋胡萝卜×1，`TECH.SCIENCE_ONE` | [配方](../../../raw/current/scripts/recipes.lua#L474-L474) |
| `cookbook` | 世界生成布景 `CookingBoon`：物品区固定 2 张食谱卡＋1 本指南＋3~4 份腐烂食物，资源区一口烹饪锅 | [布景](../../../raw/current/scripts/map/boons.lua#L80-L89) |
| `cookingrecipecard` | 沉船宝箱预设 `traveler`／`fisher` 各保底 1 张（`guaranteed_loot`） | [宝藏数据](../../../raw/current/scripts/messagebottletreasures.lua#L64-L104) |
| `cookingrecipecard` | 风滚草权重表 `chance = 0.25`（同表合计约 100.06，每次抽 3 项） | [表项](../../../raw/current/scripts/prefabs/tumbleweed.lua#L182-L183) |
| `cookingrecipecard` | 同上 `CookingBoon` 的 2 张 | [布景](../../../raw/current/scripts/map/boons.lua#L82-L83) |

**无其它制作入口**（`recipes.lua` 全表检索 `cookbook` 仅 1 条、`cookingrecipecard` 0 条）；食谱卡的候选池只收 `preparedfoods` 里带 `card_def` 的条目、`cooker` 固定为 `cookpot`，故 `preparedfoods_warly`／`spicedfoods` 不进池。[候选池](../../../raw/current/scripts/cooking.lua#L32-L35)、[装池](../../../raw/current/scripts/cooking.lua#L189-L198)

## 典型接入

### 复用已登记弹窗（以原版烹饪指南为例）

- 前提与选择：`simplebook` 只负责"读一下回调"，弹窗本身要**两端都登记**：`AddPopup(id)` 在 modmain 里执行一次（服务端与客户端各跑一遍），服务端从登记对象上取 `popup.code`／`mod_name` 发 RPC（`prefabs/player_common.lua#L1561-L1565`），客户端用同一对键在 `CLIENT_RPC.ShowPopup` 里查回（`networkclientrpc.lua#L1440-L1446`）。原版 `POPUPS.COOKBOOK` 已登记，直接复用最省事。
- 生效与撤销：`onreadfn(inst, doer)` 是唯一入口；`READ.fn` 返回 true 只表示"动作跑完"，面板弹不弹取决于客户端有没有对应登记。
- 原版依据：指南的 `onreadfn`、`AddPopup` 的登记（`modutil.lua#L483-L509`）与 `SimpleBook:Read` 的视线检查（`components/simplebook.lua#L14-L23`）。[依据](../../../raw/current/scripts/actions.lua#L1329-L1340)、[指南写法](../../../raw/current/scripts/prefabs/cookbook.lua#L6-L8)

```lua
-- modmain.lua（服务端与客户端各执行一次）：读一下弹出原版烹饪指南面板
AddPrefabPostInit("my_manual", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:AddTag("simplebook")
    inst:AddComponent("simplebook")
    inst.components.simplebook.onreadfn = function(item, doer)
        doer:ShowPopUp(GLOBAL.POPUPS.COOKBOOK, true) -- 复用已登记弹窗
    end
end)
```

自建面板要补两件事：用 `AddPopup` 的**返回对象**发起 `ShowPopUp`，并自己实现客户端 UI（原版没有 `HUD:OpenMyManualScreen`）。同一段 modmain 两端各执行一次：

```lua
-- 自建面板：AddPopup 的返回对象才是 ShowPopUp 的入参
local popup = AddPopup("MY_MANUAL") -- env 函数；服务端与客户端各执行一次
popup.fn = function(owner, show) -- 客户端消费者：RPC 取回同一对象后调它
    if owner.HUD == nil then
        return
    end
    if show then
        owner.HUD:OpenMyManualScreen() -- 模组自己给 HUD 加的方法
    else
        owner.HUD:CloseMyManualScreen()
    end
end

AddPrefabPostInit("my_manual", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:AddComponent("simplebook")
    inst.components.simplebook.onreadfn = function(item, doer)
        doer:ShowPopUp(popup, true) -- 传登记对象，不是字符串 id
    end
end)
```

- 调用链依据：`AddPopup` 返回 `POPUPS[id]` 并登记 `mod_name`→`code` 映射（`modutil.lua#L483-L509`）；服务端 `ShowPopUp` 只读 `popup.code`／`popup.mod_name` 发 RPC（`prefabs/player_common.lua#L1561-L1565`）；客户端 `CLIENT_RPC.ShowPopup` 用 `GetPopupFromPopupCode(code, mod_name)` 取回同一对象再调 `popup.fn(ThePlayer, show)`（`networkclientrpc.lua#L1440-L1446`）。
- 只登记客户端：服务端没有可发起对象，`ShowPopUp` 拿不到 `code`／`mod_name`；只登记服务端：客户端 RPC 查表缺项，弹不出来。两端必须同一段登记、同一个 `mod_name`。
- 消费者前提：`popup.fn` 里的 `HUD:OpenMyManualScreen`／`CloseMyManualScreen` 必须由模组自己实现（原版只有 `OpenCookbookScreen` 这类），且先判 `owner.HUD ~= nil`；否则登记成功但点了没反应。
- 调整与验证：`SimpleBook:Read` 还会先 `CanEntitySeeTarget`，黑暗或遮挡时读不出面板；别把"`READ.fn` 返回 true"当成"面板已弹出"。没有自有 UI 时直接复用上面的 `POPUPS.COOKBOOK` 示例。

## 常见陷阱与限制

- **误区："烹饪指南揭示全部菜谱"。** 它列的是全部锅类**槽位**；未解锁条目标题是"未知"、图不显示、详情无配料，判定源是客户端 `TheCookbook.preparedfoods`（账号档案），不是服务端配方表。换存档/换账号时同一本书看到的内容可能不同。[判定](../../../raw/current/scripts/widgets/redux/cookbookpage_crockpot.lua#L495-L515)、[档案](../../../raw/current/scripts/widgets/redux/cookbookwidget.lua#L28-L32)
- **"食谱卡解锁配方"是错的。** 它没有 `teacher`／`scrapbookable`，检视只拼描述；对照：真正教学的是 [[reference/prefabs/blueprints]]（`teacher`）与 [[reference/prefabs/sketches]]（雕塑台 `LearnItem` / 钓具广告 `teacher`）。[组件段](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L72-L87)
- **默认随机、但字段可重设**：`PickRandomRecipe` 只在 `fn` 末尾跑一次，之后随存档 `r`／`c` 恢复；`SetRecipe`（文件内 local）写入 `recipe_name`／`cooker_name` 并设名，`OnLoad` 也走同一函数——所以"不能指定"只对原版公开路径成立。没有"按菜注册"的 prefab（全 scripts 只有一个 `cookingrecipecard` 注册）；模组要在 postinit 里直接改这两项并自设 `named` 名称，且注意读档会按 `r`／`c` 覆盖。[随机](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L92-L92)、[设置与存档](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L8-L46)
- **可燃与燃料值不同档**：指南 `MakeSmallBurnable(MED_BURNTIME)`＝15 秒、`fuel`＝`MED_FUEL`＝45；食谱卡 `SMALL_BURNTIME`＝7.5 秒、`fuel`＝`SMALL_FUEL`＝15。两者都没有 `stackable`（组件段否定，检索范围：两个 prefab 文件的 `fn`）。[指南](../../../raw/current/scripts/prefabs/cookbook.lua#L47-L53)、[食谱卡](../../../raw/current/scripts/prefabs/cookingrecipecard.lua#L79-L87)、[数值](../../../raw/current/scripts/tuning.lua#L1684-L1692)
- **只有食谱卡可擦**：`cookingrecipecard` 挂 `erasablepaper`（默认 `erased_prefab = "papyrus"`、`stacksize = 1`），制图桌擦除换 1 张莎纸、不会退回卡上的信息；`cookbook` 组件段没有 `erasablepaper`（全 scripts 检索 `AddPrefabPostInit("cookbook")` 0 命中），对它不出现擦除动作。[默认值](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17)

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873。逐行实读 `cookbook.lua`／`cookingrecipecard.lua` 全文，`simplebook` 组件与 `ACTIONS.READ`、`componentactions.simplebook`、`popupmanager` 的 `COOKBOOK` 分支、`cookbookpopupscreen`／`cookbookwidget`／`cookbookpage_crockpot` 的数据读取与未解锁分支、`cooking.lua` 的 `recipe_cards` 装池、`recipes.lua` 与 `map/boons.lua`／`messagebottletreasures.lua`／`tumbleweed.lua` 的获取入口，以及 `chinese_s.po` 的名称／描述键；`erasablepaper` 逐文件核对（cookbook.lua 0 命中、cookingrecipecard.lua 1 命中）。
- 未覆盖项：`TheCookbook` 账号档案的落盘与跨平台同步细节；锅类菜谱全集与 `card_def` 覆盖比例；指南界面在模组菜谱下的完整行为。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 食物与菜谱数据：[[index/reference/prefabs/special-food-index]]、[[reference/components/edible]]
- 纸张共用机制：[[reference/components/erasablepaper|擦除与制图桌]]、[[reference/components/papereraser]]、[[reference/components/fuel]]、[[reference/components/burnable]]
- 同批同伴页：[[reference/prefabs/blueprints]]（配方教学链主章节）、[[reference/prefabs/sketches]]、[[reference/prefabs/mapscroll]]、[[reference/prefabs/scrapbook-notes]]

- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
