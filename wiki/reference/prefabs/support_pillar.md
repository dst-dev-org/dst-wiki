---
title: "支柱、绝望石支柱及脚手架（support_pillar）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两种脚手架各需提交 40 份材料才换成加固支柱。有材料的主体可拦洞穴震落物，也能保护绳桥。区分地震和敲击耗料、绝望石自修、瓦砾阶段及拆除返料。"
aliases: ["support_pillar", "support_pillar_dreadstone", "support_pillar_dreadstone_scaffold", "support_pillar_scaffold", "support_pillar_dreadstone_scaffold_placer", "support_pillar_scaffold_placer", "支柱", "绝望石支柱", "支柱脚手架", "绝望石支柱脚手架", "支柱瓦砾", "绝望石支柱瓦砾", "加固支柱", "加固绝望石支柱", "洞穴支柱怎么做", "支柱防地震", "绳桥防震", "绝望石支柱自修", "支柱维修与返料"]
tags: [prefab, building, recipe, aura, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/support_pillar.lua", "prefabs/blueprint.lua", "prefabs/minotaur.lua", "prefabs/daywalker.lua", "prefabs/hammer.lua", "prefabs/bundle.lua", "prefabs/cave.lua", "prefabs/cave_network.lua", "prefabutil.lua", "recipe.lua", "recipes.lua", "constants.lua", "components/map.lua", "components/builder.lua", "components/playercontroller.lua", "components/constructionsite.lua", "components/constructionbuilder.lua", "components/workable.lua", "components/lootdropper.lua", "components/sanityaura.lua", "components/quaker.lua", "components/ropebridgemanager.lua", "components/sinkholespawner.lua", "tuning.lua", "actions.lua", "stategraphs/SGwilson.lua", "entityscript.lua", "mainfunctions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 支柱、绝望石支柱及脚手架（support_pillar）

## 快速判断

- 职责与适用：两种脚手架各提交 40 份对应材料，竣工时原位换成对应主体。主体有材料才挂防震标签。原版洞穴的 `quaker` 按候选落点检查震落物，绳桥管理器按一条桥线检查保护。[施工与换体](../../../raw/current/scripts/prefabs/support_pillar.lua#L622-L634) · [主体档位](../../../raw/current/scripts/prefabs/support_pillar.lua#L276-L299) · [落点](../../../raw/current/scripts/components/quaker.lua#L382-L407) · [绳桥](../../../raw/current/scripts/components/ropebridgemanager.lua#L39-L102)
- 优先使用：建造和蓝图看[放置脚手架与提交材料](#放置脚手架与提交材料)，查地震效果看[震落物与绳桥](#震落物与绳桥)，查补料、瓦砾及返料看[损耗、自修与拆除](#损耗自修与拆除)。
- 重要副作用：普通支柱用石头修，绝望石支柱用绝望石修。绝望石柱有材料且未满加固时可自修，自修期间若仍缺主体材料会产生负理智光环。减至零料后留瓦砾，可再人工补料。[计划](../../../raw/current/scripts/recipes.lua#L1548-L1549) · [再生](../../../raw/current/scripts/prefabs/support_pillar.lua#L158-L231) · [瓦砾回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L370-L390)
- 修改边界：船上放置检查、世界防震消费者和拆除返料分别走配方、世界组件和宿主回调。脚手架与主体都是独立实体，瓦砾和加固是主体的运行状态。[放置配方](../../../raw/current/scripts/recipes.lua#L575-L576) · [动态名](../../../raw/current/scripts/prefabs/support_pillar.lua#L146-L154) · [注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L787-L795)

## 注册与构造

| 实际注册 | 简中名 | 工厂与建造差异 |
|---|---|---|
| `support_pillar` | 支柱。0 料显示支柱瓦砾，40 料显示加固支柱 | 普通脚手架的成品，`MakePillar` 使用 `support_pillar` bank/build，施工槽用石头。[注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L791) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L352939-L352952) |
| `support_pillar_dreadstone` | 绝望石支柱。0 料显示绝望石支柱瓦砾，40 料显示加固绝望石支柱 | 绝望石脚手架的成品，`MakePillar` 用绝望石专用 bank/build，施工槽改用绝望石，并设置 tough 工作门和自修。[注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L795) · [专有层](../../../raw/current/scripts/prefabs/support_pillar.lua#L541-L548) · [工作门](../../../raw/current/scripts/prefabs/support_pillar.lua#L598-L603) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L352954-L352967) |
| `support_pillar_dreadstone_scaffold` | 绝望石支柱脚手架 | `MakeScaffold` 用绝望石 bank/build，覆用两套普通脚手架 symbol 并加红层发光。成品注册在提交完成后按去掉 `_scaffold` 的名称查找。[注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L793) · [覆层](../../../raw/current/scripts/prefabs/support_pillar.lua#L715-L729) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L352969-L352972) |
| `support_pillar_scaffold` | 支柱脚手架 | `MakeScaffold` 用普通 bank/build，提交 40 块石头后走共用换体逻辑。[注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L789) · [换体](../../../raw/current/scripts/prefabs/support_pillar.lua#L628-L634) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L352974-L352977) |
| `support_pillar_scaffold_placer`、`support_pillar_dreadstone_scaffold_placer` | 两种脚手架的放置预览 | `MakePlacer` 各用对应 bank/build，开吸附、八向，附本地防震圆，由主控把预览吸附后的位置交给建造请求。[两个注册](../../../raw/current/scripts/prefabs/support_pillar.lua#L787-L795) · [回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L770-L781) · [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L59) · [预览确认点](../../../raw/current/scripts/components/playercontroller.lua#L2325-L2328) |

两类设施壳均建 Transform、AnimState、SoundEmitter、MiniMapEntity、Network，碰撞半径 1.45，保留睡眠时物理，以零延迟登记 4×4 寻路障碍，移除时清理。主体初始档是瓦砾，主模拟和客户端都按 `_level` 应用相同名称覆盖。覆盖只影响名称与描述，崩损和加固沿用原主体注册。[参数](../../../raw/current/scripts/prefabs/support_pillar.lua#L77-L78) · [寻路](../../../raw/current/scripts/prefabs/support_pillar.lua#L1-L25) · [主体壳](../../../raw/current/scripts/prefabs/support_pillar.lua#L523-L581) · [脚手架壳](../../../raw/current/scripts/prefabs/support_pillar.lua#L697-L743) · [显示规则](../../../raw/current/scripts/entityscript.lua#L687-L692) · [名称覆盖接口](../../../raw/current/scripts/entityscript.lua#L846-L850)

## 放置脚手架与提交材料

### 支柱脚手架

普通配方是石砖 ×1、木板 ×2，`TECH.LOST`。对应蓝图在远古守护者的共享掉落表以 1.00 登记，并由其 `lootdropper` 使用。脚手架竣工提交的是石头 ×40，完成调用生成 `support_pillar`。[配方](../../../raw/current/scripts/recipes.lua#L575) · [施工计划](../../../raw/current/scripts/recipes.lua#L1548-L1549) · [脚手架计划映射](../../../raw/current/scripts/recipes.lua#L1565-L1566) · [科技定义](../../../raw/current/scripts/constants.lua#L1324) · [蓝图表](../../../raw/current/scripts/prefabs/minotaur.lua#L49-L62) · [挂表](../../../raw/current/scripts/prefabs/minotaur.lua#L569-L570)

### 绝望石支柱脚手架

配方为绝望石 ×4、木板 ×2，`TECH.LOST`。对应蓝图是 `daywalker` 掉落设置的额外一项，条件为其 `knownlocations:GetLocation("prison")` 为空。后续施工另交绝望石 ×40，完成换成 `support_pillar_dreadstone`。[配方](../../../raw/current/scripts/recipes.lua#L576) · [施工计划](../../../raw/current/scripts/recipes.lua#L1548-L1549) · [计划映射](../../../raw/current/scripts/recipes.lua#L1565-L1566) · [蓝图名](../../../raw/current/scripts/prefabs/daywalker.lua#L39-L44) · [掉落条件](../../../raw/current/scripts/prefabs/daywalker.lua#L1100-L1103) · [挂载](../../../raw/current/scripts/prefabs/daywalker.lua#L1227-L1229)

### 共同落地与竣工

1. 两配方用 `NoBoats_testfn` 排除命中可行走平台的落点。主模拟先要求建造者的物品栏已对本人打开，再查配方有 placer、`KnowsRecipe` 通过、预制已缓冲和点位合法。两个脚手架都未启用跳过配方知识检查的 `always_allow_buffered_placer`。点位仍须通过地图通行性、配方试验和建筑间距检查。配方自己的门禁未限定洞穴标签。[配方试验](../../../raw/current/scripts/recipes.lua#L88-L90) · [两个配方](../../../raw/current/scripts/recipes.lua#L575-L576) · [配方标志默认值](../../../raw/current/scripts/recipe.lua#L149) · [落地门禁](../../../raw/current/scripts/components/builder.lua#L1113-L1124) · [地图检查](../../../raw/current/scripts/components/map.lua#L624-L642) · [平台命中](../../../raw/current/scripts/components/map.lua#L824-L837)
2. 开始施工时，玩家须处于 `construct`，且没有既有施工容器或站点引用。动作还会用 `CanEntitySeeTarget` 检查可见性，看不见目标时静默结束。通过后，施工站须启用、无人占用且非烧焦，玩家才能打开临时施工容器并进入 `constructing`。点击提交后进 `construct_pst`，动画状态机触发实际交付。组件按施工计划材料与剩余容量逐项累加，超额优先退给玩家背包，缺玩家交还路径则在站点掉落。[动作门禁](../../../raw/current/scripts/actions.lua#L4434-L4447) · [调用开工](../../../raw/current/scripts/actions.lua#L4459-L4462) · [可开始状态](../../../raw/current/scripts/components/constructionbuilder.lua#L28-L32) · [施工容器](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L78) · [按钮与结算](../../../raw/current/scripts/components/constructionbuilder.lua#L110-L147) · [状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20152-L20170) · [计数与退料](../../../raw/current/scripts/components/constructionsite.lua#L87-L121)
3. 入料未满时重置脚手架的锤击工作量为 5。竣工时先同坐标生成主体、移除脚手架，再经 `MakeReinforced("build")` 给主体记 40 份材料和 10 层加固。建成动画暂时关掉锤击，结束恢复。[施工回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L628-L634) · [换体](../../../raw/current/scripts/mainfunctions.lua#L439-L448) · [加固](../../../raw/current/scripts/prefabs/support_pillar.lua#L470-L489) · [动画门](../../../raw/current/scripts/prefabs/support_pillar.lua#L370-L391) · [加固常量](../../../raw/current/scripts/tuning.lua#L7908-L7911)

## 主体档位与防护

### 支柱

普通柱用石头计施工槽量。档位 `_level` 的 0／1／2／3／4 对应 40／20–39／10–19／1–9／0 份，动画后缀为无／`_1`／`_2`／`_3`／`_4`。保留至少一份材料即挂 `quake_blocker`。满 40 份时关闭施工站，材料下降后按动画回调重新开放。加固层数单独跟踪，受损通常先扣加固。[材料](../../../raw/current/scripts/recipes.lua#L1548-L1549) · [档位与施工开关](../../../raw/current/scripts/prefabs/support_pillar.lua#L276-L299) · [扣除及动画](../../../raw/current/scripts/prefabs/support_pillar.lua#L338-L390)

### 绝望石支柱

绝望石柱与普通柱共用材料档位，施工槽改用绝望石。正常工具锤击时走 tough 工作判定。工人带 `toughworker` 或工具可做 tough 工作才通过组件的默认门。普通锤工厂只有 HAMMER 工具接入，未开启 tough，故无对应能力的工人通常只得到反弹与 0 工作量，此时主体的受击回调直接返回。地震从自己的受震回调扣层，能损伤绝望石柱。绝望石主体另有[自修与光环](#绝望石自修与光环)。[材质和 tough 设置](../../../raw/current/scripts/prefabs/support_pillar.lua#L598-L603) · [普通锤](../../../raw/current/scripts/prefabs/hammer.lua#L93-L103) · [工具动作](../../../raw/current/scripts/actions.lua#L1694-L1737) · [反弹](../../../raw/current/scripts/components/workable.lua#L189-L205) · [受击回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L394-L423) · [受震回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L233-L249)

### 震落物与绳桥

- 洞穴网络实体装 `quaker`。它先为符合地图区域条件的玩家调度落物，对候选点查周围 40 世界单位内的 `quake_blocker`，有标签实体则本次候选落点被拒。受保护的玩家仍可看到震屏。[洞穴接入](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L11) · [玩家门禁](../../../raw/current/scripts/components/quaker.lua#L88-L91) · [落点和震屏](../../../raw/current/scripts/components/quaker.lua#L382-L427) · [半径](../../../raw/current/scripts/tuning.lua#L7908)
- 洞穴另装 `ropebridgemanager`。这条链沿桥方向扫描，最多 6 格。该扫描段任一格中心在支柱 40 单位保护范围，扫描所得整段记为受保护，其余未保护的桥格扣 50。桥结算与柱损耗都从 `startquake` 排到 `debrisperiod` 后，各自运行时读标签或扣料。恰在本震掉最后一份材料时的同刻执行先后未实测。[洞穴安装](../../../raw/current/scripts/prefabs/cave.lua#L553-L556) · [桥保护与扣伤](../../../raw/current/scripts/components/ropebridgemanager.lua#L39-L112) · [格数与伤害](../../../raw/current/scripts/tuning.lua#L8498-L8501) · [开震事件](../../../raw/current/scripts/components/quaker.lua#L504-L519) · [支柱排程](../../../raw/current/scripts/prefabs/support_pillar.lua#L252-L273)
- 主体醒着且有料才持续监听新地震。睡眠撤监听却保留已排的受震任务，醒来时有料可再监听。保护标签随材料档位更新，睡眠分支只改监听。脚手架和瓦砾仍留 `antlion_sinkhole_blocker`，蚁狮地陷选点用该标签避让附近实体，基础检查距离为 `2.5 × 1.9`（4.75 世界单位），与洞穴落物的 40 单位各自结算。[柱的标签与眠醒](../../../raw/current/scripts/prefabs/support_pillar.lua#L252-L309) · [主体和脚手架标签](../../../raw/current/scripts/prefabs/support_pillar.lua#L550-L557) · [脚手架标签](../../../raw/current/scripts/prefabs/support_pillar.lua#L731-L735) · [地陷选点](../../../raw/current/scripts/components/sinkholespawner.lua#L142-L177) · [蚁狮常量](../../../raw/current/scripts/tuning.lua#L3298-L3301)

## 损耗、自修与拆除

| 情况 | 主模拟结算 | 同版入口 |
|---|---|---|
| 主体每次受震或有效敲击 | 受震先关施工站，工具敲击先打断在场施工者。常规一次先扣 1 层加固，耗尽后扣 1 份材料。若收到至少 1000 的工作量，清空加固并移除所有已有材料。普通柱跨档保证抛 1 件石头，大量移除时还能按该批数量抽额外石头。绝望石主体的这条扣料路径无抽抛。 | [受震](../../../raw/current/scripts/prefabs/support_pillar.lua#L233-L249) · [扣除及掉落](../../../raw/current/scripts/prefabs/support_pillar.lua#L338-L366) · [工具受击](../../../raw/current/scripts/prefabs/support_pillar.lua#L394-L423) |
| 主体归零与人工补料 | 零料变成瓦砾，留主体。崩落动画结束可再锤或交修复材料。每次有效损耗会在敲击回调中把工作量重置 5。交修复材料也重置为 5，补到 40 并跨入满档时，加固一并补到 10。 | [动画结束](../../../raw/current/scripts/prefabs/support_pillar.lua#L370-L391) · [敲击重置](../../../raw/current/scripts/prefabs/support_pillar.lua#L394-L423) · [人工修复](../../../raw/current/scripts/prefabs/support_pillar.lua#L453-L468) · [工作结算顺序](../../../raw/current/scripts/components/workable.lua#L130-L166) |
| 脚手架在施工中被锤 | 工地受击回调打断施工，移除 1 件已提交材料，有 30% 概率把这件抛出。若此击已将工作量耗至 0，但确实移除了材料，则重置到 1，从而推迟完工拆除。绝望石脚手架也走这一普通脚手架回调。 | [脚手架受击](../../../raw/current/scripts/prefabs/support_pillar.lua#L636-L658) · [注册回调](../../../raw/current/scripts/prefabs/support_pillar.lua#L745-L760) |
| 最终拆除或收到 `onsink` | 两工厂调用各自拆除回调，掉当前施工槽剩余材料，并生成 `collapse_big` 后移除。主体另按对应脚手架配方返非木板成本全数，即石砖 1 或绝望石 4。脚手架按自己的配方走普通 50% 向上取整返料，常态为石砖 1＋木板 1 或绝望石 2＋木板 1。 | [主体返料](../../../raw/current/scripts/prefabs/support_pillar.lua#L425-L451) · [脚手架返料](../../../raw/current/scripts/prefabs/support_pillar.lua#L660-L673) · [下沉监听](../../../raw/current/scripts/prefabs/support_pillar.lua#L605-L606) · [通用配方返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) · [掉落取配方](../../../raw/current/scripts/components/lootdropper.lua#L237-L249) · [半返常量](../../../raw/current/scripts/tuning.lua#L155-L156) · [施工余料](../../../raw/current/scripts/components/constructionsite.lua#L169-L193) |

### 绝望石自修与光环

绝望石主体仍有材料且未满 10 层加固时可排自修，每隔两游戏日补 1 份材料或在材料满后补 1 层加固。普通重开任务时首次延时为两游戏日加 `math.random()` 秒，随后按常量周期，`OnLongUpdate` 补经过的周期。修到满加固取消任务。施工槽还没满又有自修任务时，添加 8 单位范围内负 `SANITYAURA_MED` 光环，实际贡献按默认距离平方衰减。修到满材料后撤光环，即使加固仍在继续，瓦砾则要先由人工补料恢复。[自修与长时间更新](../../../raw/current/scripts/prefabs/support_pillar.lua#L158-L231) · [补料后再加固](../../../raw/current/scripts/prefabs/support_pillar.lua#L326-L335) · [常量](../../../raw/current/scripts/tuning.lua#L7908-L7911) · [光环强度及距离](../../../raw/current/scripts/components/sanityaura.lua#L26-L35)

### 存读档边界

两个工厂都由 `constructionsite` 序列化已提交材料。主体另记非零加固层及有效自修任务的剩余时间。加载先还原组件的材料槽，再由主体回调从槽量还原名称、动画、防护标签和可用的自修任务。锤击工作量没有启用 `workable.savestate`，通常读回工厂的 5 点，未提交的临时工位材料不是宿主施工进度。[组件存读](../../../raw/current/scripts/components/constructionsite.lua#L222-L247) · [组件先于宿主](../../../raw/current/scripts/entityscript.lua#L1987-L2021) · [主体存读](../../../raw/current/scripts/prefabs/support_pillar.lua#L492-L502) · [工作量保存开关](../../../raw/current/scripts/components/workable.lua#L27-L38) · [工作量存读](../../../raw/current/scripts/components/workable.lua#L106-L120)

## 关联机制导航

| 对象 | 在本族中的实际接入 | Wiki／源码入口 |
|---|---|---|
| `constructionsite`、`inspectable` | 两种工厂主模拟都挂施工站和检查。脚手架使用 `construction_container`，主体使用 `construction_repair_container` 并挂修理动作标签。两容器是实际交互时由施工者组件生成的临时实体。 | [[reference/components/constructionsite#关键接口]] · [[reference/prefabs/bundle#注册与构造]] · [主体](../../../raw/current/scripts/prefabs/support_pillar.lua#L589-L603) · [脚手架](../../../raw/current/scripts/prefabs/support_pillar.lua#L745-L757) · [容器注册](../../../raw/current/scripts/prefabs/bundle.lua#L673-L675) |
| `lootdropper`、`workable`、`sanityaura` | 两厂均用前两者处理 HAMMER 和掉落。绝望石柱在对应自修阶段动态添加或移除光环。 | [[reference/components/lootdropper]] · [[reference/components/workable]] · [[reference/components/sanityaura]] · [主体施工及锤击](../../../raw/current/scripts/prefabs/support_pillar.lua#L589-L603) · [脚手架施工及锤击](../../../raw/current/scripts/prefabs/support_pillar.lua#L745-L757) · [光环](../../../raw/current/scripts/prefabs/support_pillar.lua#L220-L229) |
| `deployhelper`、`placer`、同步量 | 非专用端的主体显示本地半径圈，已有主体的圈由 helper 回调按洞穴条件创建。两个放置预览自行附圈。主体 `_level` 客户端 dirty 改名，`_debrisfx` dirty 在本地创建无网络的碎屑表现，实际拆除另生成 `collapse_big`。 | [[reference/components/placer]] · [[reference/prefabs/collapse_big#注册与构造]] · [范围圈](../../../raw/current/scripts/prefabs/support_pillar.lua#L29-L73) · [同步](../../../raw/current/scripts/prefabs/support_pillar.lua#L559-L581) · [碎屑](../../../raw/current/scripts/prefabs/support_pillar.lua#L93-L144) · [预览圈](../../../raw/current/scripts/prefabs/support_pillar.lua#L770-L781) |
| `quaker`、`ropebridgemanager`、`sinkholespawner` | 世界组件读取防震或地陷标签。支柱工厂本身没有角色状态图；投料的动画与结算接到玩家状态图。 | [[reference/components/quaker#关键流程]] · [[reference/components/ropebridgemanager#关键接口]] · [[reference/components/sinkholespawner#关键接口]] · [投料状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20152-L20170) |
| 两张脚手架蓝图及材料 | `support_pillar_scaffold_blueprint`、`support_pillar_dreadstone_scaffold_blueprint` 沿用蓝图主页；绝望石作为脚手架配方和柱身施工料两次使用。 | [[reference/prefabs/blueprints#注册归属本页承接]] · [[reference/prefabs/dreadstone#作为材料]] · [动态蓝图注册](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244) · [配方与工料](../../../raw/current/scripts/recipes.lua#L575-L576) · [工料计划](../../../raw/current/scripts/recipes.lua#L1548-L1549) |

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。同版回查四个候选及两个放置预览的工厂与显示键、蓝图、放置与投料、主体各档和标签消费者、损耗修复、返料及存读档。运行注册清单确认六个同厂注册。
- 未覆盖：地形边缘和多人争抢的引擎行为、震落物与耗尽同刻的实际调度、换体与寻路的实机表现及视觉资源逐项检查。
- 游戏运行：未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
