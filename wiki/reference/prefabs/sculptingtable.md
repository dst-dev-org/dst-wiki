---
title: "陶轮（sculptingtable）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "陶轮记住交入的雕塑草图。投入大理石、石砖或月亮碎片后将雕塑科技从 1 提至 2，制作时扣人物的石头并将台上材料换成对应材质的成品。草图记录与台上内容随设施保存。"
aliases: ["sculptingtable", "sculptingtable_placer", "sculptingtable_chess", "sculptingtable_gothic", "sculptingtable_swamp", "陶轮", "雕塑台", "棋子雕刻台", "哥特工匠桌", "原始陶轮", "雕塑材料", "陶轮投料", "陶轮学草图", "陶轮雕像自动掉落"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sculptingtable.lua", "prefabs/chesspieces.lua", "prefabs/sketch.lua", "prefabs/staff_common.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabutil.lua", "recipes.lua", "recipe.lua", "constants.lua", "tuning.lua", "components/builder.lua", "components/craftingstation.lua", "components/trader.lua", "components/pickable.lua", "components/lootdropper.lua", "components/corruption.lua", "stategraphs/SGshadow_chesspieces.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 陶轮（sculptingtable）

## 快速判断

- 陶轮是带专属制作筛选的原型台。交草图后由本机 `craftingstation` 记住配方，人物从当前选中的台子取得这些配方。丰饶角和烟斗的塑像配方走初始自带的科技门槛。[选站读表](../../../raw/current/scripts/components/builder.lua#L265-L299)、[专属筛选](../../../raw/current/scripts/recipes.lua#L22)、[自带配方](../../../raw/current/scripts/recipes.lua#L878-L883)
- 单一台面可放一件大理石、石砖或月亮碎片，单台的 `SCULPTING` 从初始 1 提到 2。制作时另从人物背包扣通常 2 石头，台上材料换成同材质成品。取走材料或成品会清空台面、恢复 1 级。[材质与科技](../../../raw/current/scripts/prefabs/sculptingtable.lua#L15-L20)、[放取](../../../raw/current/scripts/prefabs/sculptingtable.lua#L87-L127)、[配方](../../../raw/current/scripts/recipes.lua#L878-L887)、[雕出模型](../../../raw/current/scripts/prefabs/sculptingtable.lua#L215-L225)
- 满月或新月的地表检查以及 `shadowchessroar` 可震落台上符合条件的棋子成品。拆除可回收台上内容与按记录重发的草图。[震落](../../../raw/current/scripts/prefabs/sculptingtable.lua#L254-L265)、[监听](../../../raw/current/scripts/prefabs/sculptingtable.lua#L348-L360)、[拆除](../../../raw/current/scripts/prefabs/sculptingtable.lua#L50-L68)

## 注册与构造

| 注册名 | 类别与初始化 | 入口 |
|---|---|---|
| `sculptingtable` | 陶轮。配方需科学 1，石砖 2、木板 2、树枝 4，最小建造间距 2。网络建筑预置 `structure`、`trader`、`alltrader`、`prototyper`，主模拟再挂 `craftingstation`、原型机与材料/成品台面。站体复制 `SCULPTINGTABLE` 科技树后改本实例的等级。 | [配方](../../../raw/current/scripts/recipes.lua#L389)、[注册](../../../raw/current/scripts/prefabs/sculptingtable.lua#L365-L366)、[分端与接线](../../../raw/current/scripts/prefabs/sculptingtable.lua#L267-L324) |
| `sculptingtable_placer` | 同厂本地预览，`sculpting_station` bank/build 与 `idle` 动画。 | [预览](../../../raw/current/scripts/prefabs/sculptingtable.lua#L365-L366)、[工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) |
| `sculptingtable_chess`、`sculptingtable_gothic`、`sculptingtable_swamp` | 跨厂皮肤「棋子雕刻台」「哥特工匠桌」「原始陶轮」。皮肤的基础对象均为陶轮，沿用通用动画换皮。 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11338-L11369)、[陶轮皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1593-L1594)、[通用换皮](../../../raw/current/scripts/prefabskin.lua#L106-L131) |

简中名称取 `STRINGS.NAMES.SCULPTINGTABLE` 和三项 `STRINGS.SKIN_NAMES`。`sculptingtable_blueprint` 沿用 [[reference/prefabs/blueprints|蓝图族]]的精确入口。[简中](../../../raw/current/scripts/languages/chinese_s.po#L351799-L351802)、[皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L410614-L410627)

## 草图、材料与塑像结算

1. **教台子。** 左键给物可由 `alltrader` 提供 `GIVE` 候选，执行走 `trader:AcceptGift`。带 `sketch` 的物品先按具体草图注册名判重复，再分出并销毁所交物品，随后 `AddSketch` 将草图名与对应 `_builder` 配方名写入本机。草图通过独立分支受理，台面放了材料或成品也能教新草图。当前选中的台子经 `Builder:EvaluateTechTrees` 将已记的 `nounlock` 配方加入人物的临时站点表，草图对应的 `TECH.LOST` 配方因此在这台生效。草图名、属性、来源和另外的钓具广告见 [[reference/prefabs/sketches#关键流程两条学习链|草图的学习链]]。[候选](../../../raw/current/scripts/componentactions.lua#L1438-L1442)、[执行](../../../raw/current/scripts/actions.lua#L2304-L2324)、[交易前置门禁](../../../raw/current/scripts/components/trader.lua#L104-L112)、[拆叠、消耗与接收顺序](../../../raw/current/scripts/components/trader.lua#L129-L155)、[判断与学习](../../../raw/current/scripts/prefabs/sculptingtable.lua#L22-L31)、[分支](../../../raw/current/scripts/prefabs/sculptingtable.lua#L129-L156)、[草图的名称映射](../../../raw/current/scripts/prefabs/sketch.lua#L97-L102)、[读至人物](../../../raw/current/scripts/components/builder.lua#L276-L299)、[站点判已学](../../../raw/current/scripts/components/builder.lua#L869-L888)
2. **给材料。** 台面空时接收一件 `marble`、`cutstone` 或 `moonglass`，分别选大理石、石材、月亮碎片成品的注册后缀。台面已有对象则回 `SLOTFULL`。成功给料同样销毁交来的物品，随后用暂停再生的 `pickable.product` 记名字和可取状态，修改台面符号，`SCULPTING` 置 2。草图记忆与台面各自存在。[材料、显示与科技](../../../raw/current/scripts/prefabs/sculptingtable.lua#L15-L20)、[台面与准入](../../../raw/current/scripts/prefabs/sculptingtable.lua#L105-L156)、[组件初始接线](../../../raw/current/scripts/prefabs/sculptingtable.lua#L308-L324)、[停再生](../../../raw/current/scripts/components/pickable.lua#L179-L188)
3. **做成品。** 原版成品配方含技术材料 `sculpting_material ×2` 及普通石头 `rocks ×2`。技术材料进 `tech_ingredients`，核人物可达树的 `SCULPTING` 至少为 2，库存扣料走普通材料，以默认倍率扣两石头。建筑型的中转 `chesspiece_<x>_builder` 在实际制作的 `OnBuilt` 回调找届时的当前原型机。当前机有 `CreateItem` 时，由陶轮核台面仍有原料后把 `pickable.product` 改成指定材质的成品，并在台上生成石质倒塌特效。若届时无此机或接口，中转器另走脚边直接生成大理石像的后备，然后自身移除。[技术材料](../../../raw/current/scripts/constants.lua#L2139-L2144)、[材料分类](../../../raw/current/scripts/recipe.lua#L84-L96)、[配方](../../../raw/current/scripts/recipes.lua#L878-L887)、[技术查询](../../../raw/current/scripts/components/builder.lua#L621-L626)、[库存检查](../../../raw/current/scripts/components/builder.lua#L918-L944)、[取库存料](../../../raw/current/scripts/components/builder.lua#L500-L516)、[扣库存料](../../../raw/current/scripts/components/builder.lua#L546-L565)、[触发中转](../../../raw/current/scripts/components/builder.lua#L799-L833)、[中转工厂和后备](../../../raw/current/scripts/prefabs/chesspieces.lua#L388-L425)、[台面结算](../../../raw/current/scripts/prefabs/sculptingtable.lua#L215-L225)
4. **取走与恢复。** 取台面内容时先生成同名对象，`onitemtaken` 对成品尝试装备到拾取者，清台面符号并将科技恢复为 1。地表在满月／新月状态变化及设施休眠或唤醒时检查当时月相，符合 `chess_moonevent` 的台上成品会掉下来。该标签用于名字含 `rook`、`bishop` 或 `knight` 且不含 `moonglass` 的产品。`shadowchessroar` 事件另走相同掉落函数，洞穴也可受理。暗影棋子升级等状态会向邻近该标签实体发送事件，国王魔杖的 `corruption` 另有命中此标签后直接推事件的分支。陶轮只把物品释放到世界，离台棋子的后续挣扎与激活由自身工厂决定。[取物](../../../raw/current/scripts/components/pickable.lua#L493-L518)、[回调顺序](../../../raw/current/scripts/components/pickable.lua#L535-L559)、[清台与标签](../../../raw/current/scripts/prefabs/sculptingtable.lua#L87-L127)、[月相与监听](../../../raw/current/scripts/prefabs/sculptingtable.lua#L254-L265)、[地表与洞穴](../../../raw/current/scripts/prefabs/sculptingtable.lua#L353-L360)、[暗影棋子发送](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L74-L86)、[升级帧](../../../raw/current/scripts/stategraphs/SGshadow_chesspieces.lua#L181-L200)、[魔杖事件](../../../raw/current/scripts/components/corruption.lua#L153-L158)、[离台棋子](../../../raw/current/scripts/prefabs/chesspieces.lua#L138-L157)

## 拆除与持久化

- 主模拟保存当前台面名字与焦化标记，正燃也记作焦态，读档先重放内容，再调烧尽回调。`craftingstation` 独立保存草图与配方的映射，两列长度异常时清空。[设施存读档](../../../raw/current/scripts/prefabs/sculptingtable.lua#L234-L251)、[组件存读](../../../raw/current/scripts/components/craftingstation.lua#L86-L104)、[恢复顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2020)
- 台子点燃时停收材料与草图，灭火恢复。燃尽时先释放台面物、重发草图并清空两项记录，移除交易组件后才默认焦化。未焦陶轮初始为 4 点锤击工作量，拆完按配方的 50% 逐项向上取整返料，再放出台面物、重发草图并移除。焦化将剩余工作量设为 1，随后锤拆按配方的 25% 逐项向上取整，另有约 40% 概率掉一块木炭。烧尽已清空的台面与草图不会在后拆时再次放出。绿杖的 `ondeconstructstructure` 另接同一放物函数，草图均按原注册名新生成实体。[锤毁顺序](../../../raw/current/scripts/prefabs/sculptingtable.lua#L50-L68)、[点燃与焦化前清理](../../../raw/current/scripts/prefabs/sculptingtable.lua#L158-L188)、[初始锤击](../../../raw/current/scripts/prefabs/sculptingtable.lua#L326-L331)、[焦态工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返料算法](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[掉落入口](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[返料系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[解构事件](../../../raw/current/scripts/prefabs/sculptingtable.lua#L351)、[绿杖事件时机](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)

## 关联机制导航

| 对象 | 设施接线与范围 |
|---|---|
| `craftingstation`、`prototyper` | `LearnItem` 写本机记录，`prototyper.trees` 供人物读取单机科技，当前站与人物学配方的共用入口见 [[reference/prefabs/researchlab#原型制作与学习|原型制作与学习]]。陶轮的站点筛选来自 `PROTOTYPER_DEFS`。[记录](../../../raw/current/scripts/components/craftingstation.lua#L9-L29)、[站体接线](../../../raw/current/scripts/prefabs/sculptingtable.lua#L308-L314)、[界面定义](../../../raw/current/scripts/recipes.lua#L22) |
| `trader`、`pickable` 与塑像中转 | 主模拟收料、记台面并按常规采集取物。塑像中转器按工厂的形状和材质后缀选择，雕像族的外观与激活由 `prefabs/chesspieces.lua` 管理。[取物动作](../../../raw/current/scripts/actions.lua#L1934-L1944)、[台面接线](../../../raw/current/scripts/prefabs/sculptingtable.lua#L316-L324)、[材质工厂](../../../raw/current/scripts/prefabs/chesspieces.lua#L74-L82)、[注册循环](../../../raw/current/scripts/prefabs/chesspieces.lua#L429-L438) |
| `inspectable`、`workable`、`lootdropper`、`hauntable`、`burnable`、`propagator` 与月雹 | 管理检视、锤拆、返料、燃烧与积雹。检视报告空台、材料、成品或焦态。木／石倒塌特效沿用 [[reference/prefabs/collapse_big|建筑倒塌特效]]。[检视状态](../../../raw/current/scripts/prefabs/sculptingtable.lua#L227-L232)、[构造](../../../raw/current/scripts/prefabs/sculptingtable.lua#L303-L306)、[挂载](../../../raw/current/scripts/prefabs/sculptingtable.lua#L326-L343)、[积雹 helper](../../../raw/current/scripts/standardcomponents.lua#L850-L863) |

## 验证记录

- 2026-11-21，Steam buildid 26474873。核验主体、预览、皮肤与简中，草图与投料、配方执行、成品取出与震落，以及存读档和拆除。
- 未覆盖逐个塑像的掉落来源、离台后的复活细节、皮肤外观、多人界面与动作竞态的实机表现。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
