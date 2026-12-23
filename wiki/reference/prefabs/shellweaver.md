---
title: "盐晶组合机（shellweaver）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "将开裂珍珠交还后，隐士蟹在站内提供盐晶组合机的建造配方。组合机有一级和三级科技树，三级受装饰区及评分约束。制造扣料后加工 6 秒，再尝试生成并抛出产物。"
aliases: ["shellweaver", "shellweaver_placer", "盐晶组合机", "盐晶组合机解锁", "盐晶组合机建造", "盐晶组合机升级", "盐晶组合机配方", "珍珠装饰分"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shellweaver.lua", "prefabs/hermitcrab.lua", "prefabs/hermithouse.lua", "components/pearldecorationscore.lua", "components/craftingstation.lua", "components/builder.lua", "components/prototyper.lua", "components/madsciencelab.lua", "components/lootdropper.lua", "components/workable.lua", "recipes.lua", "recipes_filter.lua", "constants.lua", "tuning.lua", "standardcomponents.lua", "physics.lua", "simutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 盐晶组合机（shellweaver）

## 快速判断

- **怎么解锁。** 把开裂珍珠交回隐士蟹，他在自身 `craftingstation` 中记录建筑配方并移除珍珠。靠该站内条目预制建筑，落点还要通过珍珠装饰区或珍珠岛条件。[受理](../../../raw/current/scripts/prefabs/hermitcrab.lua#L178-L182)、[交还](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331)、[建造配方](../../../raw/current/scripts/recipes.lua#L954-L975)
- **怎么升级。** 初始实体提供 `SHELLWEAVER = 1`，位于有效装饰区且高档状态成立时提供 `SHELLWEAVER = 3`。分数刷新通常达到 40 升档。已有高档的树在 30 及以上可维持。机器重建原型组件后重新按初次门槛评估。[门禁](../../../raw/current/scripts/prefabs/shellweaver.lua#L127-L170)、[科技树](../../../raw/current/scripts/tuning.lua#L1420-L1425)
- **何时出货。** 制造动作成功扣料后由机器启动 6 秒的加工，其间移除原型组件。加工结束尝试生成一件指定产物，只有生成成功且物理组件激活时才施加抛射。收尾动画结束再开放下单。[扣料](../../../raw/current/scripts/components/builder.lua#L670-L677)、[制造动作](../../../raw/current/scripts/components/builder.lua#L712-L721)、[计时与收尾](../../../raw/current/scripts/prefabs/shellweaver.lua#L85-L125)、[抛射门禁](../../../raw/current/scripts/physics.lua#L114-L125)、[秒数](../../../raw/current/scripts/tuning.lua#L9150)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 证据 |
|---|---|---|
| `shellweaver` 盐晶组合机 | `fn` 创建网络建筑，使用 `shellweaver` 动画，设 `structure` 与 `prototyper` 标签。主模拟挂载制造与工作组件，监听分数、区域和落成事件。 | [注册](../../../raw/current/scripts/prefabs/shellweaver.lua#L251-L252)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L352110-L352112)、[构造](../../../raw/current/scripts/prefabs/shellweaver.lua#L185-L245) |
| `shellweaver_placer` | `MakePlacer` 的放置预览。建筑配方耗饼干切割机壳 5、月光玻璃 5、月岩 3，配置 `TECH.LOST`、`nounlock`、`station_tag="hermitcrab"` 和 `always_allow_buffered_placer`。 | [预览](../../../raw/current/scripts/prefabs/shellweaver.lua#L251-L252)、[建筑配方](../../../raw/current/scripts/recipes.lua#L974) |

## 建造和科技分档

- **制造入口与落点。** 交还 [[reference/prefabs/hermit-pearl|开裂珍珠]] 后，临时配方由当前隐士蟹站的 `GetRecipes` 提供，`nounlock` 使玩家无需永久学习。建筑可先在站边预制。最终放置须通过通常间距和配方测试。后者接受中心和 1 格半径八个采样点都在同一有效装饰区，或者中心属于珍珠岛拓扑且不在瓦格朋克竞技场。[站内条目](../../../raw/current/scripts/components/builder.lua#L276-L298)、[预制／落点入口](../../../raw/current/scripts/components/builder.lua#L1113-L1158)、[交还](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331)、[地形条件](../../../raw/current/scripts/recipes.lua#L954-L975)、[区域取样](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)
- **高档与回差。** 树选择检查 `shellweaver_withinarea` 和 `istier2`。前者由珍珠小屋启用的 `pearldecorationscore` 判定设施所在点，据区域变化、落成和初次休眠／唤醒等事件刷新。岛拓扑允许建造的点仍可能在装饰区外。分数刷新只在站有 `prototyper` 时执行。回差用执行前的树判定：已经是三级树时以 30 为阈值，否则以 40 为阈值。离区会立即退到一级树，但当次区域更新不清 `istier2`，后续评分或重建组件可能再按 40 评估。[有效区域](../../../raw/current/scripts/standardcomponents.lua#L1768-L1799)、[装饰区启用](../../../raw/current/scripts/components/pearldecorationscore.lua#L430-L445)、[分数通知](../../../raw/current/scripts/components/pearldecorationscore.lua#L631-L662)、[树与回差](../../../raw/current/scripts/prefabs/shellweaver.lua#L127-L170)
- **制作菜单。** 组合机是 `is_crafting_station = true` 的专用菜单项。九条制造配方均 `nounlock`、`manufactured=true`，以 `SHELLWEAVER_ONE` 或 `SHELLWEAVER_THREE` 判准入，配方键与产物注册名分开。扩展时还要给实际站接入启动回调，让成功的下单能启动出货。[站点登记](../../../raw/current/scripts/recipes.lua#L29-L33)、[筛选清单](../../../raw/current/scripts/recipes_filter.lua#L542-L551)、[科技要求](../../../raw/current/scripts/constants.lua#L1298-L1299)、[九条配方](../../../raw/current/scripts/recipes.lua#L980-L989)、[实际制造入口](../../../raw/current/scripts/prefabs/shellweaver.lua#L85-L91)

| 实际科技 | 产物 | 配方依据 |
|---|---|---|
| 1 | 空瓶子 `messagebottleempty`、闪冻魔杖 `icestaff2`、[[reference/prefabs/nonslipgrit|防滑粉]] `nonslipgrit`、[[reference/prefabs/desiccant|小包干燥剂]] `desiccant`、咸狗帽 `salty_doghat`。 | [瓶与魔杖](../../../raw/current/scripts/recipes.lua#L981-L982)、[防滑粉](../../../raw/current/scripts/recipes.lua#L984)、[干燥剂](../../../raw/current/scripts/recipes.lua#L986)、[帽](../../../raw/current/scripts/recipes.lua#L988) |
| 3 | 深冻魔杖 `icestaff3`、防滑颗粒 `nonslipgritboosted`、大包干燥剂 `desiccantboosted`、[[reference/prefabs/hermitcrab-shell|搬运海螺]] `hermitcrab_shell`。 | [魔杖](../../../raw/current/scripts/recipes.lua#L983)、[防滑颗粒](../../../raw/current/scripts/recipes.lua#L985)、[大包干燥剂](../../../raw/current/scripts/recipes.lua#L987)、[海螺](../../../raw/current/scripts/recipes.lua#L989) |

## 加工、读档与拆除

- **下单与出货。** 执行制造时校验当前原型站仍存在，且其树满足配方或站有相应记录。`DoBuild` 成功分支只扣料，菜单的成功回调才激活站体。机器用配方的 `product` 和 `name` 开始单阶段加工，移除 `prototyper` 阻止继续下单。到期先清加工记录，主体调用 `SpawnPrefab(product)`，再把返回值交给 `LaunchAt`。产物存在且物理组件激活时才施加抛射。方向以当时最近的可见活玩家为可选目标，找不到该玩家时改用相机朝向作基准。回调使用场景生成与抛射函数，不经玩家库存。收尾结束后，未焦才恢复原型组件。[制造门禁和扣料](../../../raw/current/scripts/components/builder.lua#L670-L677)、[扣料成功分支](../../../raw/current/scripts/components/builder.lua#L712-L721)、[菜单成功回调](../../../raw/current/scripts/components/builder.lua#L1041-L1089)、[加工组件](../../../raw/current/scripts/components/madsciencelab.lua#L19-L51)、[机器出货](../../../raw/current/scripts/prefabs/shellweaver.lua#L85-L125)、[可见玩家](../../../raw/current/scripts/simutil.lua#L64-L85)、[抛物处理](../../../raw/current/scripts/physics.lua#L114-L137)
- **重载。** `madsciencelab` 只在保存了计时剩余量时重开该阶段，仍挂着的加工会继续计时。宿主保存 `istier2`，读档恢复标志而不直接写树，后续区域和分数刷新更新树。结束时记录已先清，动画收尾任务未单独持久化，读档不重发已经结算的产物。[加工读档](../../../raw/current/scripts/components/madsciencelab.lua#L23-L41)、[阶段存档](../../../raw/current/scripts/components/madsciencelab.lua#L53-L68)、[档位存档和监听](../../../raw/current/scripts/prefabs/shellweaver.lua#L165-L183)、[区域／评分监听](../../../raw/current/scripts/prefabs/shellweaver.lua#L238-L246)
- **锤拆。** 初始锤击工作量 3。正常拆除按配方退 3 饼干切割机壳、3 月光玻璃、2 月岩。加工计时尚在且保存的配方名有效时，另按该制造配方的固定材料数全量加入掉落表，随后仍会追加建筑配方返料。计时已经结算的收尾阶段无此加工退款。原版构造未接 `burnable` 或 `propagator`，火烧逻辑不作为正常拆除路线。[拆除回调](../../../raw/current/scripts/prefabs/shellweaver.lua#L52-L68)、[挂载](../../../raw/current/scripts/prefabs/shellweaver.lua#L214-L246)、[建筑配方](../../../raw/current/scripts/recipes.lua#L974)、[月岩简中名](../../../raw/current/scripts/languages/chinese_s.po#L348460-L348462)、[全量与折半取整](../../../raw/current/scripts/components/lootdropper.lua#L114-L160)、[合并两种掉落](../../../raw/current/scripts/components/lootdropper.lua#L236-L249)

## 关联机制导航

| 类型／对象 | 关系及条件 | Wiki／源码入口 |
|---|---|---|
| 组件 `prototyper`、`madsciencelab` | 动态开停原型入口和产物计时。装饰分变化更新常驻树，加工结束重建原型组件时重算档位。 | [[reference/components/prototyper]]、[[reference/components/madsciencelab]]、[重建与评分](../../../raw/current/scripts/prefabs/shellweaver.lua#L107-L163) |
| 组件 `inspectable`、`workable`、`lootdropper`、`hauntable` | 主模拟接入检查、锤击、掉落及微弱作祟，震击表现与启用／加工状态有关。 | [击中表现](../../../raw/current/scripts/prefabs/shellweaver.lua#L70-L83)、[挂载](../../../raw/current/scripts/prefabs/shellweaver.lua#L214-L236) |
| API／数据 `MakeSnowCovered`、`MakeHermitCrabAreaListener` | 设雪覆盖，监听区域与装饰状态并刷新高档门禁。 | [接线](../../../raw/current/scripts/prefabs/shellweaver.lua#L228-L246)、[区域监听](../../../raw/current/scripts/standardcomponents.lua#L1776-L1799) |
| 关联 Prefab `collapse_small` 与制造配方产物 | 结算加工才生成产品，锤拆生成石质倒塌特效。材料和产物各自沿已有主页。 | [[reference/prefabs/collapse_big]]、[[reference/prefabs/shell-materials]]、[倒塌](../../../raw/current/scripts/prefabs/shellweaver.lua#L63-L67)、[产品生成](../../../raw/current/scripts/prefabs/shellweaver.lua#L115-L124) |

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。核对实体注册、名称、建造条件、分档、制造入口和产品、计时、读档及拆除。
- 游戏运行：未运行。未覆盖多人同时下单、抛物落点、界面和音效、地图分区的实机表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
