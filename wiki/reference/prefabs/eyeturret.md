---
title: "眼睛炮塔（eyeturret、eyeturret_item）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "眼睛炮塔由远古配方制作物品态，部署后创建炮塔和同步动画的底座。主模拟装备隐藏武器并发射眼弹，普通战斗死亡与绿色法杖拆解使用不同的掉落入口。"
aliases: ["eyeturret", "eyeturret_item", "eyeturret_item_placer", "eyeturret_base", "眼睛炮塔", "Houndius Shootius", "眼塔", "眼睛炮塔拆解", "eyeturret_an", "eyeturret_anitem", "精巧炮塔"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/eyeturret.lua", "prefablist.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "stategraphs/SGeyeturret.lua", "brains/eyeturretbrain.lua", "prefabs/eye_charge.lua", "prefabs/staff_common.lua", "components/lootdropper.lua", "components/combat.lua", "simutil.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/builder.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 眼睛炮塔（eyeturret、eyeturret_item）

## 快速判断

- 配方实际制造物品态 `eyeturret_item`。部署回调生成 `eyeturret` 并移除原物品，炮塔构造时再挂联网底座。修改库存物品与修改落地炮塔的攻击分别走两个工厂。[配方](../../../raw/current/scripts/recipes.lua#L810)、[部署与物品态](../../../raw/current/scripts/prefabs/eyeturret.lua#L152-L207)、[底座接入](../../../raw/current/scripts/prefabs/eyeturret.lua#L253-L273)
- 需要调整瞄准与输出时查炮塔的 `combat`、`SGeyeturret` 和隐藏武器装配。需要调整弹体飞行与命中表现时查 [[reference/prefabs/eye_charge|眼弹]]。[目标与武器](../../../raw/current/scripts/prefabs/eyeturret.lua#L75-L149)、[攻击帧](../../../raw/current/scripts/stategraphs/SGeyeturret.lua#L71-L90)
- 战斗死亡掷铥矿和铥矿碎片。绿色法杖拆解单独读配方并返独眼巨鹿眼球、守护者之角和铥矿。[死亡](../../../raw/current/scripts/stategraphs/SGeyeturret.lua#L41-L55)、[普通掉落表](../../../raw/current/scripts/prefabs/eyeturret.lua#L16-L24)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1693)、[拆解结算](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L674)
- [[reference/prefabs/deerclops-sentryward|冰眼结晶器]] 接收贮存眼球。眼睛炮塔在制作时消耗眼球，部署后的职责是站定发射。[制作](../../../raw/current/scripts/recipes.lua#L810)、[炮塔脑](../../../raw/current/scripts/brains/eyeturretbrain.lua#L20-L27)

## 注册与构造

`prefablist.lua` 加载 `eyeturret` 文件，末尾返回四个注册。建筑和物品态的简中名称均为「眼睛炮塔」。[加载](../../../raw/current/scripts/prefablist.lua#L410)、[返回](../../../raw/current/scripts/prefabs/eyeturret.lua#L351-L354)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L345279-L345287)

| 注册 | 工厂与端 | 职责 |
| --- | --- | --- |
| `eyeturret` | `fn` 设置物理、灯光和 `net_smallbyte`，客户端监听 `lightdirty` 后早退。主模拟装配生命、战斗、库存、理智光环、掉落、SG 与 Brain。 | 世界炮塔，构造时生成并挂接底座，计划 1 秒后装备子武器。[构造](../../../raw/current/scripts/prefabs/eyeturret.lua#L218-L310) |
| `eyeturret_item` | `itemfn` 使用库存物理，主模拟装配 `inventoryitem` 和 `deployable`。 | 配方产出的可携带部署件，落水属性设为沉没。[物品工厂](../../../raw/current/scripts/prefabs/eyeturret.lua#L176-L207) |
| `eyeturret_item_placer` | `MakePlacer` 使用眼塔的 `idle_place`，预览后置函数覆盖角的图层。 | 放置预览。[预览注册](../../../raw/current/scripts/prefabs/eyeturret.lua#L347-L354) |
| `eyeturret_base` | `basefn` 建联网动画实体，加 `DECOR`，客户端复制后把自身列入炮塔的高亮子对象。 | 底座由炮塔生成、父挂，随主件同步播放或排队动画。旧皮肤角部图层及换肤目标回指炮塔。[同步](../../../raw/current/scripts/prefabs/eyeturret.lua#L166-L174)、[挂接](../../../raw/current/scripts/prefabs/eyeturret.lua#L265-L273)、[底座](../../../raw/current/scripts/prefabs/eyeturret.lua#L318-L345) |

### 精巧炮塔皮肤

`eyeturret_an` 的 `base_prefab` 是地面炮塔 `eyeturret`，`eyeturret_anitem` 的 `base_prefab` 是部署物 `eyeturret_item`，两个 `SKIN_NAMES` 键都译作「精巧炮塔」。制作把所选皮肤交给物品态。物品态初始化用 `eyeturret_an` build 并保存同名 `linked_skinname`，预览走物品动画的 skin build，实际生成炮塔走 `linked_skinname` 和 `skin_id`。[两条注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4906-L4927) · [两态列表](../../../raw/current/scripts/prefabskins.lua#L760-L767) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L399425-L399432) · [制作](../../../raw/current/scripts/components/builder.lua#L723-L727) · [物品钩子](../../../raw/current/scripts/prefabskin.lua#L428-L435) · [预览](../../../raw/current/scripts/components/playercontroller.lua#L2899-L2918) · [落成](../../../raw/current/scripts/prefabs/eyeturret.lua#L152-L164)

炮塔皮肤钩子在 placer 上清除默认 `horn` 覆写，并从默认 build 覆写 `click`、`glow`、`redeye` 等符号。地面炮塔有底座时调用 `FixupSkins`，底座从父炮塔的皮肤 build 取 `horn`，清皮后回到默认角，换肤工具对底座的操作回指炮塔。[炮塔皮肤钩子](../../../raw/current/scripts/prefabskin.lua#L399-L427) · [底座角](../../../raw/current/scripts/prefabs/eyeturret.lua#L209-L217) · [接线](../../../raw/current/scripts/prefabs/eyeturret.lua#L265-L270) · [默认预览角](../../../raw/current/scripts/prefabs/eyeturret.lua#L347-L354)

## 制作、部署与返材

- `TECH.ANCIENT_FOUR` 下用独眼巨鹿眼球 1 个、守护者之角 1 个、铥矿 5 个制造，配方明示 `nounlock=true`。材料来源见 [[reference/prefabs/boss-parts|独眼巨鹿眼球与守护者之角]]。[配方](../../../raw/current/scripts/recipes.lua#L810)
- 部署将物品皮肤传给新炮塔。生成成功才临时取消碰撞并传送到落点，恢复碰撞并处理与角色的碰撞，然后播放放置动画和声音、移除物品态。[部署回调](../../../raw/current/scripts/prefabs/eyeturret.lua#L152-L164)
- 炮塔构造不挂 `workable`，受致死伤害时由 SG 的死亡状态调用 `DropLoot`。普通掉落表给铥矿两次机会（100% 和 75%）及碎片四次机会（100%、75%、50%、25%），关闭配方掉落。这里列基准概率，非必出项逐条掷取。掉落器找到有效的致死来源时会查询该来源的幸运修正。[掉落表](../../../raw/current/scripts/prefabs/eyeturret.lua#L16-L24)、[装配](../../../raw/current/scripts/prefabs/eyeturret.lua#L293-L308)、[幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[逐条结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)、[死亡状态](../../../raw/current/scripts/stategraphs/SGeyeturret.lua#L41-L55)
- 可拆解的已部署 `eyeturret` 有显式拆解配方，`eyeturret_item` 使用原制作配方。拆解公式可取物品有限用途、燃料或护甲耐久比例，炮塔生命值没有进入该公式。两态各按其配方返原材料 1／1／5。[普通配方](../../../raw/current/scripts/recipes.lua#L810)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1693)、[返还公式](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L674)

## 关联机制导航

| 入口 | 作用与边界 |
| --- | --- |
| [[reference/components/combat|combat]] 与 `retargetfn` | 基础生命 1,000、每秒再生 12、伤害 65、攻击距离 15、攻击间隔 3 秒。每 1 秒检查换靶，自动搜索的距离为 18，筛掉玩家、其他炮塔、`engineering` 和 `INLIMBO`。候选还须可见、可攻击，且被玩家锁定、正锁定炮塔或正锁定玩家。保靶回调查 `CanTarget` 和 18 距离。受击时，helper 优先以有效的 `WINDSTAFF_CASTER` 作来源判断。若判为玩家，立即和零延时各检查一次，只有当前目标正是该玩家时才清除。通过门禁且有攻击者时，对原攻击者调用 `SetTarget` 和 `ShareTarget`，分享以 15 为基础搜索距离，经 `SpringCombatMod` 修正，最多计入 10 台接受目标建议的同类。[常量](../../../raw/current/scripts/tuning.lua#L2776-L2780)、[装配](../../../raw/current/scripts/prefabs/eyeturret.lua#L275-L285)、[换靶与受击](../../../raw/current/scripts/prefabs/eyeturret.lua#L75-L132)、[清目标 helper](../../../raw/current/scripts/standardcomponents.lua#L1534-L1551)、[分享目标](../../../raw/current/scripts/components/combat.lua#L188-L218)、[春季修正](../../../raw/current/scripts/simutil.lua#L560-L562) |
| `SGeyeturret` 与 `eyeturretbrain` | Brain 优先站定攻击，其次转向附近玩家。SG 进攻击状态触发蓄力灯光，22 帧位置执行 `StartAttack` 与 `DoAttack`。[脑](../../../raw/current/scripts/brains/eyeturretbrain.lua#L11-L27)、[状态](../../../raw/current/scripts/stategraphs/SGeyeturret.lua#L71-L91) |
| `EquipWeapon` 与 [[reference/prefabs/eye_charge|eye_charge]] | 主模拟在手部槽为空时用 `CreateEntity` 创建非联网、非持久武器，装备后按攻击距离至攻击距离加 4 设置远程范围，发射已注册的 `eye_charge`。武器被丢下会删除。眼弹与命中音壳由弹体页登记。[隐藏武器](../../../raw/current/scripts/prefabs/eyeturret.lua#L134-L149)、[启用时机](../../../raw/current/scripts/prefabs/eyeturret.lua#L293-L294)、[弹体注册](../../../raw/current/scripts/prefabs/eye_charge.lua#L100-L101) |
| `_lightframe` | 蓄力置帧为 0，`lightdirty` 启动本地逐帧更新。前 20 帧灯半径从 0 增至 3.5，随后回落，到 24 帧停止任务。[更新函数](../../../raw/current/scripts/prefabs/eyeturret.lua#L28-L73)、[同步注册](../../../raw/current/scripts/prefabs/eyeturret.lua#L243-L259) |

## 常见陷阱与限制

- `ShouldAggro` 给玩家目标查 PvP 开关。自主搜索按标签排除玩家，受击 helper 只在当前目标恰是其判定出的玩家来源时才清除该目标。[三条路线](../../../raw/current/scripts/prefabs/eyeturret.lua#L75-L132)、[清目标 helper](../../../raw/current/scripts/standardcomponents.lua#L1534-L1551)
- 基础攻击距离、可继续保留的目标距离、隐藏武器配置上限分别是 15、18、19。修改攻击行为时也要看装配任务何时读 `combat` 的参数。[换靶](../../../raw/current/scripts/prefabs/eyeturret.lua#L77-L113)、[武器参数](../../../raw/current/scripts/prefabs/eyeturret.lua#L134-L149)、[装配时机](../../../raw/current/scripts/prefabs/eyeturret.lua#L293-L294)

## 验证记录

- 整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对精巧炮塔的两态皮肤、简中键、制作、预览、落成和底座角。

- Steam build 26474873 源码审阅，核对四个注册、名称、配方、部署、回收、战斗装配与灯光同步。
- 未逐项复演 PvP、所有皮肤与战斗状态，也未实测联机、存读档或运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包]]。
