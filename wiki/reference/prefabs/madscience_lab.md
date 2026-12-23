---
title: "疯狂科学家实验室（madscience_lab）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "用万圣夜科技档建实验室。六项实验由玩家制作动作扣材料和理智，站体分三段推进，完成后在场景中弹出结果。"
aliases: ["madscience_lab","madscience_lab_placer","halloween_experiment_bravery","halloween_experiment_health","halloween_experiment_sanity","halloween_experiment_volatile","halloween_experiment_moon","halloween_experiment_root","疯狂科学家实验室","疯狂科学实验室","万圣实验台","实验室实验配方","万圣药剂制作","疯狂科学家实验室实验时长","恐惧实验","乐观实验","精神病实验","硫化实验","月亮实验","树木园实验"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/madscience_lab.lua","components/madsciencelab.lua","prefabutil.lua","languages/chinese_s.po","recipes.lua","recipe.lua","recipes_filter.lua","constants.lua","simutil.lua","map/forest_map.lua","gamelogic.lua","tuning.lua","widgets/redux/craftingmenu_widget.lua","components/builder.lua","components/prototyper.lua","bufferedaction.lua","actions.lua","stategraphs/SGwilson.lua","physics.lua","util.lua","standardcomponents.lua","components/lootdropper.lua","entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 疯狂科学家实验室（madscience_lab）

## 快速判断

- 万圣夜科技档用于建站，配方用切石 ×2、电子元件 ×2。已有实验室启用时提供 `MADSCIENCE = 1`，六项实验配方各自走该科技档，未设独立的节日限定。实验由主模拟的制作动作扣料，再交站体计时并向场景弹出实物。[两类配方](../../../raw/current/scripts/recipes.lua#L1415-L1425)、[有效配方判定](../../../raw/current/scripts/recipe.lua#L213-L217)、[工作站科技](../../../raw/current/scripts/tuning.lua#L1379-L1381)、[扣料分支](../../../raw/current/scripts/components/builder.lua#L670-L677)、[712–721 行](../../../raw/current/scripts/components/builder.lua#L712-L721)、[宿主生产](../../../raw/current/scripts/prefabs/madscience_lab.lua#L186-L205)
- 站体默认三段各 2 秒。第一段开始就移除 `prototyper`，末段计时结束清掉忙碌任务并发产物，站体结束动画完成后才重新装回科技和制作入口。[时长和阶段表](../../../raw/current/scripts/prefabs/madscience_lab.lua#L16-L21)、[阶段机](../../../raw/current/scripts/components/madsciencelab.lua#L19-L41)、[占用和结束](../../../raw/current/scripts/prefabs/madscience_lab.lua#L150-L155)、[167–205 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L167-L205)

## 注册与构造

| 注册名 | 工厂、端与职责 | 证据 |
|---|---|---|
| `madscience_lab` | `fn` 造联网障碍和 minimap 图标，带 `structure`／`madsciencelab` 标签，灯光初始关闭。主模拟创建附属层并装实验、原型、检查、锤拆与作祟组件，监听建成表现。配方最小间距 2.5，与智能部署半径 1.25 对应 | [主体构造](../../../raw/current/scripts/prefabs/madscience_lab.lua#L245-L319)、[主体注册](../../../raw/current/scripts/prefabs/madscience_lab.lua#L436-L441)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L347720-L347722)、[间距与配方](../../../raw/current/scripts/recipes.lua#L1416) |
| `madscience_lab_placer` | 同厂本地无网络预览，复用站体 bank／build 和 `idle` | [注册](../../../raw/current/scripts/prefabs/madscience_lab.lua#L441)、[预览通则](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[57–64 行](../../../raw/current/scripts/prefabutil.lua#L57-L64) |
| `halloween_experiment_bravery`、`halloween_experiment_health`、`halloween_experiment_sanity`、`halloween_experiment_volatile`、`halloween_experiment_moon`、`halloween_experiment_root` | 结果表的六个键由 `dummy_fn` 注册，供配方 `product` 指向，也是实验结果查表键。占位实体没有网络和物品组件，主模拟派零延时移除。正常制造流程绕过 `SpawnPrefab(recipe.product)` | [实际键](../../../raw/current/scripts/prefabs/madscience_lab.lua#L23-L53)、[占位工厂和返回](../../../raw/current/scripts/prefabs/madscience_lab.lua#L418-L446)、[六个实验条目](../../../raw/current/scripts/recipes.lua#L1420-L1425)、[制造分支](../../../raw/current/scripts/components/builder.lua#L717-L723) |
| `madscience_lab_goop`／`madscience_lab_fire`／`madscience_lab_glow` | 同厂三层表现归 [[reference/prefabs/madscience_lab_goop#注册与构造|实验台三层特效]]。站体统一推本体／黏液／发光动画，阶段回调管理各段火焰 | [同厂注册](../../../raw/current/scripts/prefabs/madscience_lab.lua#L437-L440)、[联动与火焰](../../../raw/current/scripts/prefabs/madscience_lab.lua#L83-L93)、[129–148 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L129-L148)、[167–184 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L167-L184) |

## 关联机制导航

| 对象 | 本体接线与边界 | 入口 |
|---|---|---|
| `prototyper`／`builder`／玩家 SG | 空闲的站用原型组件挂 `StartMakingScience`，专用筛选由 UI 定义启用。制造动作执行时重验当前站和材料，成功分支才激活 | [[reference/components/prototyper#关键接口|原型站组件]]、[[reference/components/builder#关键接口|制作主体]]、[宿主接线](../../../raw/current/scripts/prefabs/madscience_lab.lua#L95-L127)、[菜单定义](../../../raw/current/scripts/recipes.lua#L43)、[菜单筛选](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L285)、[动作派发](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1181-L1189)、[BUILD 接口](../../../raw/current/scripts/actions.lua#L2623-L2627) |
| `madsciencelab` | 主模拟跟踪实验键、阶段与剩余时长，阶段开始与完成回调由宿主定义 | [[reference/components/madsciencelab#关键接口|阶段组件]]、[站体挂载](../../../raw/current/scripts/prefabs/madscience_lab.lua#L297-L305)、[计时与档案](../../../raw/current/scripts/components/madsciencelab.lua#L23-L41)、[53–68 行](../../../raw/current/scripts/components/madsciencelab.lua#L53-L68) |
| `workable`、`lootdropper`、`hauntable`、积雪 | 锤拆剩余工作量初值 4，完工发返料、出金属倒塌特效并移除。原生工厂没有可燃组件，`fire` 是实验表现，宿主附积雪及月雹 helper | [[reference/prefabs/collapse_big#注册与构造|倒塌特效]]、[锤击与移除](../../../raw/current/scripts/prefabs/madscience_lab.lua#L207-L232)、[307–319 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L307-L319)、[积雪入口](../../../raw/current/scripts/standardcomponents.lua#L843-L863) |

### 造站、扣料与停机

`TECH.HALLOWED_NIGHTS` 缺省用科学 10，原版主／附加活动应用 `ApplyEvent` 时把匹配档的科学值置零。造站走该配方档；实验配方另取 `TECH.MADSCIENCE_ONE`，并通过 `manufactured` 与 `nounlock` 走制造流程。已有普通站体的构造、激活与阶段完成均未另设万圣夜判断。活动档共用入口详见 [[reference/prefabs/candybag|糖果袋]]。[科技档](../../../raw/current/scripts/constants.lua#L1284)、[1311 行](../../../raw/current/scripts/constants.lua#L1311)、[活动档变化](../../../raw/current/scripts/simutil.lua#L624-L659)、[生成配置](../../../raw/current/scripts/map/forest_map.lua#L465-L468)、[存档配置](../../../raw/current/scripts/gamelogic.lua#L368-L372)、[配方](../../../raw/current/scripts/recipes.lua#L1416-L1425)、[站体接线](../../../raw/current/scripts/prefabs/madscience_lab.lua#L95-L127)、[167–205 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L167-L205)、[245–321 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L245-L321)

菜单安排 `BUILD`。六项实验均无 placer，主模拟在实际执行时要求材料足够、当前有效原型机仍有组件且满足配方树或该站登记。普通模式下 `DoBuild` 从玩家库存移除用料、从理智组件扣对应的理智，返回成功后，菜单注册的成功回调才调用当前有效站体的 `onactivate`。这一步只启动实验键的计时。自由建造有免扣材料分支。[菜单与成功回调](../../../raw/current/scripts/components/builder.lua#L1041-L1088)、[动作与成功时序](../../../raw/current/scripts/components/builder.lua#L629-L644)、[动作结算](../../../raw/current/scripts/bufferedaction.lua#L22-L36)、[74–88 行](../../../raw/current/scripts/bufferedaction.lua#L74-L88)、[执行时复查及制造](../../../raw/current/scripts/components/builder.lua#L657-L678)、[712–723 行](../../../raw/current/scripts/components/builder.lua#L712-L723)、[普通模式扣除](../../../raw/current/scripts/components/builder.lua#L546-L578)、[站体激活](../../../raw/current/scripts/prefabs/madscience_lab.lua#L95-L99)

进入任一阶段时移除原型组件，由宿主重建火焰并开启自身光源。忙碌检查显示 `MIXING`。实际结束时组件先清任务和产品键，再调用宿主；结束动画在未烧焦时重建原型组件并清除火焰。阶段进行中存档保存配方键、阶段、剩余秒数，读档继续同段。成品已发、动画仍在收尾时没有剩余任务，读档按新构造的空闲站恢复。普通锤拆按配方返切石和电子元件各 1；实验途中拆站移除宿主及其计时，已有结算的原料和理智没有退款分支。[保存和恢复](../../../raw/current/scripts/components/madsciencelab.lua#L23-L41)、[53–68 行](../../../raw/current/scripts/components/madsciencelab.lua#L53-L68)、[火焰与重建原型](../../../raw/current/scripts/prefabs/madscience_lab.lua#L129-L184)、[产出与相位](../../../raw/current/scripts/prefabs/madscience_lab.lua#L186-L205)、[234–237 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L234-L237)、[拆除与锤击](../../../raw/current/scripts/prefabs/madscience_lab.lua#L207-L232)、[307–312 行](../../../raw/current/scripts/prefabs/madscience_lab.lua#L307-L312)、[配方返料](../../../raw/current/scripts/components/lootdropper.lua#L13-L14)、[134–157 行](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[242–250 行](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[返料系数](../../../raw/current/scripts/tuning.lua#L153-L157)、[移除取消任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754)

### 六项实验的用料和产出

结果先按实验选择一种实物，再按该实物的数量表抽取批量。小档为 3／4／5 个，权重 0.2／0.6／0.2，大档为 1／2／3 个，权重相同。按抽中的数量逐个尝试生成，向实验完成当时最近的可见活玩家方向带随机散播；无目标则按 `LaunchAt` 的无目标分支抛出，不直接交库存。[结果表和数量权重](../../../raw/current/scripts/prefabs/madscience_lab.lua#L23-L75)、[加权选择](../../../raw/current/scripts/util.lua#L733-L744)、[发货](../../../raw/current/scripts/prefabs/madscience_lab.lua#L186-L195)、[最近玩家](../../../raw/current/scripts/simutil.lua#L64-L85)、[物理抛出](../../../raw/current/scripts/physics.lua#L114-L137)

| 站内实验 | 普通用料和理智 | 抽取结果 |
|---|---|---|
| 恐惧实验 | 蛙腿 ×1、金块 ×1、理智 ×10 | 减轻恐惧的药液（小档，权重 2）或终止恐惧的药液（大档，权重 1） |
| 乐观实验 | 蚊子 ×1、采摘的红蘑菇 ×1、理智 ×10 | 瓶装乐观混合剂（小档，权重 2）或壶装乐观混合剂（大档，权重 1） |
| 精神病实验 | 乌鸦 ×1、深色花瓣 ×1、理智 ×10 | 少许刚毅勇气（小档，权重 2）或杯装刚毅勇气（大档，权重 1） |
| 硫化实验 | 腐烂鸟蛋 ×1、木炭 ×1、理智 ×10 | 石灰硫化晶体与硝化硫酸晶体各权重 1，均走小档 |
| 月亮实验 | 月蛾翅膀 ×1、月树花 ×1、理智 ×10 | 月亮精华液，2／3／4 瓶的权重为 0.5／0.3／0.2 |
| 树木园实验 | 洞穴蝙蝠翅膀 ×1、活木 ×1、理智 ×20 | 完全正常的树根，数量走大档 |

实验名取 `STRINGS.NAMES.HALLOWEEN_EXPERIMENT_*`。药效、食用和作为燃料的后续路径见 [[reference/prefabs/halloween-potions#药剂本体机制|万圣夜药剂]]，树根用途见 [[reference/prefabs/special-tree-planting#活树根的种植与本树苗|活树根]]。[实验译名](../../../raw/current/scripts/languages/chinese_s.po#L346370-L346397)、[药剂译名](../../../raw/current/scripts/languages/chinese_s.po#L346325-L346367)、[树根译名](../../../raw/current/scripts/languages/chinese_s.po#L347535-L347537)、[专用栏清单](../../../raw/current/scripts/recipes_filter.lua#L689-L695)、[六条配方](../../../raw/current/scripts/recipes.lua#L1420-L1425)、[结果键](../../../raw/current/scripts/prefabs/madscience_lab.lua#L23-L53)

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核对主体、同厂占位键、组装、活动／制造门禁、阶段推进、结果分布、存档与锤拆。三层表现沿既有页。
- 游戏未运行。未覆盖多人同帧制造、跨旧档真实复现、随机产物的游戏内分布及音画资源。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
