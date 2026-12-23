---
title: "暴食的泥沼鱼人与山羊商人"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位萨米、皮普顿、比利和玛姆茜的商品配方、可检查门禁和商店页签切换。公开工厂未装配检查能力，实际入口与商店开放仍需暴食事件服务端核验。"
aliases: ["quagmire_trader_merm", "quagmire_trader_merm2", "quagmire_goatkid", "quagmire_goatmum", "萨米", "皮普顿", "比利", "玛姆茜", "泥沼鱼人", "暴食商店", "暴食交易", "暴食商人"]
tags: [prefab, creature, event, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/quagmire_traders.lua", "prefabs/quagmire_goatkid.lua", "prefabs/quagmire_goatmum.lua", "prefabs/quagmire.lua", "prefabs/merm.lua", "prefabs/pigman.lua", "constants.lua", "entityscript.lua", "componentactions.lua", "components/playeractionpicker.lua", "components/playercontroller.lua", "widgets/crafttabs.lua", "widgets/controls.lua", "recipe.lua", "map/static_layouts/events/quagmire_kitchen.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的泥沼鱼人与山羊商人

## 快速判断

- 萨米、皮普顿、比利、玛姆茜是四个居民注册。查商品从居民的 `quagmire_shoptab` 对照同一页签下的世界配方，查界面从暴食的 `CraftTabs` 读取已可见的页签。[商店页签](../../../raw/current/scripts/constants.lua#L1585-L1589) [界面切换](../../../raw/current/scripts/widgets/crafttabs.lua#L314-L329)
- 鼠标左键须先选出 `LOOKAT`，随后才能请求切换已显示的匹配页签。普通场景检查走 `inspectable` 组件动作，强制检查要求同名标签。四位商人的公开工厂都未装配这两项，实际可检查性需事件服务端证据。[场景检查](../../../raw/current/scripts/componentactions.lua#L463-L477) [强制检查](../../../raw/current/scripts/components/playeractionpicker.lua#L447-L452) [动作分支](../../../raw/current/scripts/components/playercontroller.lua#L4880-L4891) [界面切换](../../../raw/current/scripts/widgets/crafttabs.lua#L314-L329)
- 居民在公共构造中写入页签并设置 `talker`；主模拟的交易装配进入事件服务端。暴食如何取得对应世界见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[主端模块加载](../../../raw/current/scripts/entityscript.lua#L77-L86)

## 注册与构造

两个泥沼鱼人共用 `commonfn`，基础动画 bank 为 `pigman`。各变体先在 `SetPristine` 前调用自己的 `common_init`。主模拟先执行共用的 `master_postinit(inst)`，再执行各自的主端扩展。两只山羊分别使用自己的动画 bank／build，四面朝向、循环 `idle_loop`、隐藏帽子，均用 `MakeCharacterPhysics(inst, 50, .4)`。[鱼人共用构造](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L31-L68) [比利公共构造](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L17-L48) [玛姆茜公共构造](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L17-L48)

| 注册名与简中名称 | 构造差异与事件服务端入口 |
|---|---|
| `quagmire_trader_merm` 萨米，头脑清晰的泥沼鱼人 | `mermfn`，build 为 `merm_trader1_build`，障碍半径 1，旋转 −90°。页签 `QUAGMIRE_TRADER_MERM1`，再调 `master_postinit_merm(inst, prefabs_merm)`。[变体](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L71-L84) [注册](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L103) |
| `quagmire_trader_merm2` 皮普顿，清醒的泥沼鱼人 | `merm2fn`，替换为 `merm_trader2_build`，障碍半径 .5。页签 `QUAGMIRE_TRADER_MERM2`，再调 `master_postinit_merm2(inst, prefabs_merm2)`。[变体](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L87-L100) [注册](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L104) |
| `quagmire_goatkid` 比利 | `fn`，`quagmire_goatkid_basic`，模型缩放 .8。页签 `QUAGMIRE_TRADER_KID`，主端调用自身模块的 `master_postinit(inst, prefabs)`。[构造与注册](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L26-L59) |
| `quagmire_goatmum` 玛姆茜 | `fn`，`quagmire_goatmom_basic`，模型缩放 1.3。页签 `QUAGMIRE_TRADER_MUM`，主端调用自身模块的 `master_postinit(inst, prefabs)`。[构造与注册](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L26-L59) |

简中游戏名按四个同名 `STRINGS.NAMES` 键核对。两只鱼人的名称各含一行描述。三个文件均在 `PREFABFILES` 中，其中 `quagmire_traders` 是加载文件名，实际返回上述两只鱼人。[山羊译文](../../../raw/current/scripts/languages/chinese_s.po#L350690-L350702) [鱼人译文](../../../raw/current/scripts/languages/chinese_s.po#L351170-L351177) [山羊加载](../../../raw/current/scripts/prefablist.lua#L987-L989) [鱼人加载](../../../raw/current/scripts/prefablist.lua#L1024)

四位商人使用上表的暴食工厂，并各自接入事件模块。鱼人共用的 `pigman` 字符串指定动画 bank。普通 [[reference/prefabs/merm#注册与构造|鱼人]] 由 `MakeMerm` 注册，普通 [[reference/prefabs/pigman#注册与构造|猪人]] 由 `normal` 注册，两者的招募和行为按各自的生存模式实现查询。[暴食鱼人动画](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L40-L43) [普通鱼人注册](../../../raw/current/scripts/prefabs/merm.lua#L1775) [普通猪人注册](../../../raw/current/scripts/prefabs/pigman.lua#L1047)

## 关联机制导航

| 入口 | 接线及边界 |
|---|---|
| `talker` | 四个居民都在主客端分界前设置字号 35、字体 `TALKINGFONT`、偏移 `(0, -400, 0)`，并调用 `MakeChatter()`。公共构造未给出具体台词或触发条件。[鱼人](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L48-L64) [比利](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L38-L54) [玛姆茜](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L38-L54) |
| 暴食世界与厨房布局 | 世界把四个注册列入依赖。厨房对象表各自含四个居民的静态记录，布局到读档的共用路径见 [[reference/prefabs/quagmire-world#地点厨房布局与实体生成|世界与厨房布局]]。[鱼人依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L49-L52) [山羊依赖](../../../raw/current/scripts/prefabs/quagmire.lua#L93-L94) [玛姆茜](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L202) [萨米](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L246) [皮普顿](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L2166) [比利](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L4136) |
| 商品依赖 | 鱼人把各自的种子包、钥匙或炊具等表交给变体主端扩展；山羊也各传一份依赖表。依赖表与配方表有差异，例如比利的鸽子依赖是注释，但世界配方指定 `quagmire_pigeon_shop_item` 产出 `quagmire_pigeon`。[鱼人依赖](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L9-L29) [山羊依赖](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L6-L15) [玛姆茜商品依赖](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L6-L15) [鸽子配方](../../../raw/current/scripts/prefabs/quagmire.lua#L210) |

### 商店页签与配方

世界回调登记商品。配方中的材料、产量和制作者标签各有字段，`*_cs` 配方可用另一配方名指向同一 `product`。表内成对价格的斜杠前后分别对应 `quagmire_shopper` 与 `quagmire_cheapskate` 配方的材料量。种子包和羊奶等商品使用单条配方。[配方登记入口](../../../raw/current/scripts/prefabs/quagmire.lua#L179-L191) [产物字段](../../../raw/current/scripts/recipe.lua#L98-L99) [数量和制作者标签字段](../../../raw/current/scripts/recipe.lua#L131-L138) [[reference/prefabs/quagmire-coins-and-safe#货币的配方消费者|货币种类与交易材料]]

| 居民 | 商品与配方定位 |
|---|---|
| 萨米 | 五款单品种种子包和什锦种子包各用 1 旧硬币，铁钥匙用 1 蓝宝石徽章。[萨米配方](../../../raw/current/scripts/prefabs/quagmire.lua#L226-L232) [[reference/prefabs/quagmire-crops-and-seeds#种子包与散种|种子包与散种]] [[reference/prefabs/quagmire-portal-and-keys#三种钥匙的配方与目标|铁钥匙用途]] |
| 皮普顿 | 种子荚包和带刺种子包各用 1 旧硬币。树液采集工具包、糖浆锅、大锅和大法国砂锅有两档配方，树液采集工具包的两档配方产量均为 3。大型烤架套装为 8／7 旧硬币。[皮普顿配方](../../../raw/current/scripts/prefabs/quagmire.lua#L235-L248) [炊具译文](../../../raw/current/scripts/languages/chinese_s.po#L350235-L350237) [种子包译文](../../../raw/current/scripts/languages/chinese_s.po#L351045-L351067) [工具包译文](../../../raw/current/scripts/languages/chinese_s.po#L351025-L351027) [[reference/prefabs/quagmire-sap-and-syrup#交易与在树上采集|树液工具]] [[reference/prefabs/quagmire-old-street-and-crates#炊具木箱与拆包|炊具套装]] |
| 比利 | 鸽子、盐架、淡水钓竿、陷阱和捕鸟陷阱有两档旧硬币配方；螃蟹陷阱和屠宰工具各用 1 红色马克硬币。[比利配方](../../../raw/current/scripts/prefabs/quagmire.lua#L210-L223) [[reference/prefabs/quagmire-crab-fishing#捕蟹与钓鱼|捕蟹与钓鱼]] [[reference/prefabs/quagmire-livestock-and-milling#屠宰候选与执行|屠宰候选与执行]] |
| 玛姆茜 | 锅具、烤箱和烤架套装各用 6／5 旧硬币，银盘、银碗各用 2／1 蓝宝石徽章。羊奶用 1 红色马克硬币、配方产量 3，远古钥匙用 3 饕餮的青睐。[玛姆茜配方](../../../raw/current/scripts/prefabs/quagmire.lua#L192-L207) [[reference/prefabs/quagmire-livestock-and-milling#羊奶交易与碾磨|羊奶交易]] [[reference/prefabs/quagmire-tableware-and-cooking-buff#粗细餐具与换装规则|银盘与银碗]] |

`CraftTabs` 把 `QUAGMIRE_RECIPETABS` 中的定义建立为暴食页签。刷新时用 `rec.tab` 定位页签，至少一条有效配方已知，或满足可学习且科技等级可原型制作，才使页签可见。材料充足与否另参与制作状态。[暴食页签数据](../../../raw/current/scripts/widgets/crafttabs.lua#L96-L114) [可见性计算](../../../raw/current/scripts/widgets/crafttabs.lua#L515-L531) [显隐](../../../raw/current/scripts/widgets/crafttabs.lua#L557-L562)

鼠标默认场景分支调用 `GetSceneActions`，由 `inspectable` 组件的场景收集器按 `CanExamine`、站定或引导状态等条件提供 `LOOKAT`。无活动物品时，按住强制检查键的独立分支用目标的 `inspectable` 标签和玩家状态生成该动作。四位商人的公开构造都设置 `character` 标签、对话及页签，仍未挂 `inspectable` 组件或设置同名标签。因此仅凭公开构造，默认场景检查与强制检查都过不了上述入口门禁。[默认与强制选择](../../../raw/current/scripts/components/playeractionpicker.lua#L445-L463) [场景动作收集](../../../raw/current/scripts/components/playeractionpicker.lua#L182-L195) [场景检查条件](../../../raw/current/scripts/componentactions.lua#L463-L477) [鱼人工厂](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L48-L68) [比利工厂](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L38-L56) [玛姆茜工厂](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L38-L56)

本地鼠标左键 `OnLeftClick` 走到 `LOOKAT` 分支后，需要同时有目标和本地 HUD。目标有 `playeravatardata` 组件时优先进入头像处理，即使组件未返回数据。目标没有该组件且带 `quagmire_shoptab` 字段时，才推送同名事件。暴食控件只在已显示的匹配页签上切换选中状态。沼泽猪长老的页签也走这段消费逻辑，其公开构造和交易材料见 [[reference/prefabs/quagmire-swamp-pigs#长老交易与村落布局|长老交易]]。[鼠标入口](../../../raw/current/scripts/components/playercontroller.lua#L4743-L4749) [LOOKAT 分支](../../../raw/current/scripts/components/playercontroller.lua#L4880-L4891) [切换监听](../../../raw/current/scripts/widgets/crafttabs.lua#L303-L329)

手柄检查键经 `GetInspectButtonAction` 选择 `LOOKAT` 时也要求目标有 `inspectable` 标签，并检查玩家是否可检查及其状态。拿到该动作后，`DoInspectButton` 处理头像、图鉴和动作派发，这条路径不推送 `quagmire_shoptab`。界面的打开制作栏提示独立检查目标页签是否已显示，显示 `CONTROL_OPEN_CRAFTING` 的按键和按页签 `.str` 查得的 `STRINGS.UI.CRAFTING.TABACTION` 文案。四位商人的简中标签是“购买”，长老是“交易”。[手柄检查](../../../raw/current/scripts/components/playercontroller.lua#L2373-L2423) [打开制作栏提示](../../../raw/current/scripts/widgets/controls.lua#L785-L793) [提示译文](../../../raw/current/scripts/languages/chinese_s.po#L430865-L430887)

## 待核验问题

当前快照缺少 `quagmire_event_server` 中的居民回调。商人是否由事件侧接入可检查组件、标签或专用动作，商店的开放和离开条件、配方临时授予或撤销、实际购买结算及 NPC 回应，均待核验。[模块路径](../../../raw/current/scripts/entityscript.lua#L77-L86) [鱼人共用回调](../../../raw/current/scripts/prefabs/quagmire_traders.lua#L66) [比利回调](../../../raw/current/scripts/prefabs/quagmire_goatkid.lua#L54) [玛姆茜回调](../../../raw/current/scripts/prefabs/quagmire_goatmum.lua#L54)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖四个注册及译名、构造和事件回调入口、商品配方、公共 UI 条件与静态布局。局部源码审阅（2026-11-29，同版）覆盖鼠标和手柄的检查门禁、制作栏提示及译文、普通鱼人与猪人的注册边界、成对价格与树液采集工具包的配方产量。
- 事件服务端的检查入口接入、商店开放、配方授予、结算及 NPC 回应未覆盖。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
