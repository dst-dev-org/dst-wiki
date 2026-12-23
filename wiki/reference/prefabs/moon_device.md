---
title: "月亮虹吸器及施工阶段（moon_device）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "用蓝图在三坛连线的就绪中心建工地，再按两个建设计划投料。月亮虹吸器竣工后倒计时清场，把命中的祭坛换回裂缝，并召出天体英雄。"
aliases: ["moon_device", "moon_device_construction1", "moon_device_construction2", "moon_device_construction1_placer", "moon_device_meteor_spawner", "月亮虹吸器", "月亮装置", "月之装置", "未完成的实验", "即将完成的实验", "月亮虹吸器怎么造", "月亮虹吸器材料", "召唤天体英雄", "月暴装置建造点"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moon_device.lua", "prefabs/moon_altar_link.lua", "prefabs/wagstaff_npc.lua", "prefabs/wagpunk_workstation.lua", "prefabs/alterguardian_phase1.lua", "stategraphs/SGalterguardian_phase1.lua", "stategraphs/SGwilson.lua", "mainfunctions.lua", "entityscript.lua", "actions.lua", "componentutil.lua", "components/builder.lua", "components/constructionsite.lua", "components/constructionbuilder.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月亮虹吸器及施工阶段（moon_device）

## 快速判断

- 职责与适用：月亮虹吸器是完成两段施工后的第 3 级实体。玩家先在就绪的三坛中心安装第一阶段，再分两次交满材料。完整装置短暂存在，随后清场并生成天体英雄第一阶段。[各级产品](../../../raw/current/scripts/prefabs/moon_device.lua#L52-L88) · [竣工结算](../../../raw/current/scripts/prefabs/moon_device.lua#L311-L335)
- 优先使用：查[落点与两轮施工](#落点与两轮施工)核资格和材料，查[竣工清场与召唤](#竣工清场与召唤)核倒计时、受影响对象和召唤时序。
- 重要副作用：初次合法落位消耗神秘能量实体。完工后清理 15 单位内筛中的祭坛、可工作目标等，祭坛会直接移除并换回天体裂缝。选择场地时考虑附近的工事、物品与活物。[替换落点](../../../raw/current/scripts/prefabs/moon_device.lua#L343-L359) · [清场门禁](../../../raw/current/scripts/prefabs/moon_device.lua#L239-L281)
- 修改边界：工地和本体共享建模及名称覆盖，注册名仍分别是两个 `construction` 和成品。支柱、顶盖、预览、破碎表现与流星调度有独立实体。[共同壳体](../../../raw/current/scripts/prefabs/moon_device.lua#L385-L442) · [名称覆盖](../../../raw/current/scripts/entityscript.lua#L840-L850) · [注册](../../../raw/current/scripts/prefabs/moon_device.lua#L632-L646)

## 注册与构造

`MakeDeviceStage` 给三种形态建联网壳、音效、小地图及 `moon_device`／`structure`／`nomagic` 标签，施工态另有 `constructionsite`，主模拟再接施工、子件、存读与生成校验。三阶段共用一个模块内的临时占用引用，其非空时新实例安排零延迟移除。[工厂](../../../raw/current/scripts/prefabs/moon_device.lua#L385-L451) · [主模拟接线](../../../raw/current/scripts/prefabs/moon_device.lua#L451-L503) · [共享引用](../../../raw/current/scripts/prefabs/moon_device.lua#L50)

| 注册名／阶段 | 主体职责和实际差异 | 证据 |
|---|---|---|
| `moon_device_construction1` | 第 1 级施工底座。独立简中键是「未完成的实验」，场景基本显示名按共用覆盖取「月亮虹吸器」，检查状态走 `CONSTRUCTION1`。挂施工组件，竣工产品是下一阶段。 | [注册数据](../../../raw/current/scripts/prefabs/moon_device.lua#L52-L55) · [检查状态](../../../raw/current/scripts/prefabs/moon_device.lua#L337-L341) · [注册循环](../../../raw/current/scripts/prefabs/moon_device.lua#L632-L636) |
| `moon_device_construction2` | 第 2 级工地。独立简中键是「即将完成的实验」，场景基本显示名仍为「月亮虹吸器」，检查状态走 `CONSTRUCTION2`。生成四根支柱，仍挂施工组件，竣工产品是 `moon_device`。 | [注册数据](../../../raw/current/scripts/prefabs/moon_device.lua#L52-L55) · [检查状态](../../../raw/current/scripts/prefabs/moon_device.lua#L337-L341) · [支柱与施工](../../../raw/current/scripts/prefabs/moon_device.lua#L451-L473) |
| `moon_device` 月亮虹吸器 | 第 3 级成品。加顶盖、按条件排流星，安排坠落、破裂与召唤。在 [竣工清场与召唤](#竣工清场与召唤) 看结算。 | [成品注册](../../../raw/current/scripts/prefabs/moon_device.lua#L632-L636) · [成品等级](../../../raw/current/scripts/prefabs/moon_device.lua#L398-L406) · [竣工计时](../../../raw/current/scripts/prefabs/moon_device.lua#L457-L469) |
| `moon_device_construction1_placer` | 同厂放置预览，把位置吸附到附近的神秘能量，状态取该中心的建造就绪标签。 | [注册](../../../raw/current/scripts/prefabs/moon_device.lua#L641) · [预览改写](../../../raw/current/scripts/prefabs/moon_device.lua#L511-L553) |
| `moon_device_meteor_spawner` | 同厂非联网、不存档的调度体，在半径 9 到不足 19 单位随机位置放 `shadowmeteor`。前四次排在破裂延迟的 0.49、0.58、0.65、0.72 倍，后两次排在 1.06、1.12 倍，末次生成后自删。 | [注册](../../../raw/current/scripts/prefabs/moon_device.lua#L644) · [落点参数](../../../raw/current/scripts/prefabs/moon_device.lua#L46-L58) · [调度函数](../../../raw/current/scripts/prefabs/moon_device.lua#L593-L629) |

三个主体译名键见 [chinese_s.po](../../../raw/current/scripts/languages/chinese_s.po#L348620-L348637)。显示名优先级和覆盖写入分别见 [基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[壳体覆盖](../../../raw/current/scripts/prefabs/moon_device.lua#L426-L432)。

## 落点与两轮施工

1. **读未完成的实验蓝图。** 月暴剧情中，瓦格斯塔夫检查严格小于 12 单位的玩家，对尚不懂该配方且无玩家蓝图冷却者抛出蓝图。另一条路径是 [[reference/prefabs/wagpunk_workstation|瓦格斯塔夫工作站]] 的二级科技配方，用莎草纸 1 张制作该蓝图。蓝图已有独立 [[reference/prefabs/blueprints|蓝图页]] 入口。[NPC 派发](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L168-L183) · [检测和冷却](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L209-L221) · [工作站学习](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L99-L103) · [蓝图配方](../../../raw/current/scripts/recipes.lua#L1017) · [蓝图名](../../../raw/current/scripts/languages/chinese_s.po#L348630-L348632)
2. **放下第 1 级。** 配方需废料 4、月熠 5、电子元件 2，科技为 `TECH.LOST`。[[reference/prefabs/moon_altar#三坛连线与月暴|三坛连线]] 的神秘能量取得 `can_build_moon_device` 后，预览可在 6 单位范围内吸附并接受落点。预览用吸附后坐标、用就绪标记替换其普通可建结果。主端常规建造仍通过建造器的已缓冲、已知配方与地图检查。通过模块占用检查且没有替换标记的实体，在零延迟校验时另于 6 单位内找有 `moon_altar_link` 标签的对象，移到其地面位置、删除该对象并记替换标记，找不到会自删。这个实体校验只查连线标签，和预览的就绪检查是两处逻辑。[底座配方](../../../raw/current/scripts/recipes.lua#L593) · [中心就绪](../../../raw/current/scripts/prefabs/moon_altar_link.lua#L27-L33) · [吸附与预览门禁](../../../raw/current/scripts/prefabs/moon_device.lua#L511-L554) · [建造动作](../../../raw/current/scripts/components/builder.lua#L1113-L1124) · [实体校验](../../../raw/current/scripts/prefabs/moon_device.lua#L343-L359)
3. **向当前工地提交建设计划。** 施工动作要求施工者和施工目标匹配、有可见目标，提交时还需容器非空。提交动作推进玩家进入 `construct_pst`，由该状态回调工地提交。施工组件把符合计划的件数累计到对应槽，剩余材料按持有者退回或落地。仅当该阶段每一种材料都达标，宿主才原地换为下一注册，并在新实体承继已换掉连线的标记。该标记与施工组装数量分别存读。[开工](../../../raw/current/scripts/actions.lua#L4434-L4464) · [提交](../../../raw/current/scripts/actions.lua#L4522-L4533) · [玩家结算状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20152-L20174) · [落到工地](../../../raw/current/scripts/components/constructionbuilder.lua#L120-L147) · [累计与剩余](../../../raw/current/scripts/components/constructionsite.lua#L87-L149) · [完成条件](../../../raw/current/scripts/prefabs/moon_device.lua#L60-L88) · [原位换实体](../../../raw/current/scripts/mainfunctions.lua#L439-L448) · [两处存读](../../../raw/current/scripts/prefabs/moon_device.lua#L375-L383)、[施工材料存读](../../../raw/current/scripts/components/constructionsite.lua#L222-L245)

**模块占用边界。** 换阶段先将引用清空，再构造新体、设原坐标、移除旧体。新体构造可以登记自己的引用，随后旧体的 `onremove` 回调会无条件清同一引用。当前阶段可能仍在场而引用已空，此后实体要按自己的替换与落点校验决定存留。[换级前重置](../../../raw/current/scripts/prefabs/moon_device.lua#L69-L72) · [替换顺序](../../../raw/current/scripts/mainfunctions.lua#L439-L448) · [占用与移除回调](../../../raw/current/scripts/prefabs/moon_device.lua#L478-L491) · [移除派发事件](../../../raw/current/scripts/entityscript.lua#L1738-L1754)

| 工地 | 该段须累计的材料 | 结果 |
|---|---|---|
| `moon_device_construction1` | 废料 `wagpunk_bits` ×4、月熠 `moonstorm_spark` ×10、注能月亮碎片 `moonglass_charged` ×10 | 变第 2 级工地、产生四根支柱。 |
| `moon_device_construction2` | 约束静电 `moonstorm_static_item` ×1、注能月亮碎片 ×20、天体宝球 `moonrockseed` ×1 | 变第 3 级月亮虹吸器、产生顶盖并启动计时。 |

此表取 [CONSTRUCTION_PLANS](../../../raw/current/scripts/recipes.lua#L1542-L1543)，已安装的底座配方另算。成品所需的天体宝球与天体祭坛补件 `moon_altar_seed` 分别见 [[reference/prefabs/moonrockseed|天体宝球]] 与 [[reference/prefabs/moon-altar-pieces|天体祭坛部件]]。第 2 级工地或成品构造时设置世界标记 `CELESTIAL_ORB_FOUND`，实际交料仍须通过该段材料计数。[世界标记](../../../raw/current/scripts/prefabs/moon_device.lua#L444-L448) · [材料检查](../../../raw/current/scripts/prefabs/moon_device.lua#L60-L72)

## 竣工清场与召唤

1. **成品构造即计时。** 第 3 级在非世界填充时额外创建落前落后流星的调度体，所有成品都会在 8.5 秒安排预警声、9.5 秒启动坠落表现。成品的破裂倒计时按构造重新安排，存档字段仅保存已替换连线标记。[延迟常量](../../../raw/current/scripts/prefabs/moon_device.lua#L48) · [装配计时](../../../raw/current/scripts/prefabs/moon_device.lua#L457-L468) · [存读](../../../raw/current/scripts/prefabs/moon_device.lua#L375-L383)
2. **坠落后 9 帧破裂。** 先放顶盖、四柱的破碎表现，再做底座清场和爆发。清场是以装置为中心 15 单位的标签筛选，排除 `FX`、`ghost`、`INLIMBO`、`NOCLICK`、`playerghost`，候选须带战斗、库存物品或对应工作标签之一。命中的三种祭坛直接移除、生成裂缝和各自 FX，组件判断之后才可能进入可破坏、可工作、受击或掉落物品的分支。[进入破裂](../../../raw/current/scripts/prefabs/moon_device.lua#L329-L335) · [顶盖和支柱](../../../raw/current/scripts/prefabs/moon_device.lua#L190-L205) · [底座](../../../raw/current/scripts/prefabs/moon_device.lua#L289-L305) · [清场名单与顺序](../../../raw/current/scripts/prefabs/moon_device.lua#L239-L281)
3. **命中效果分支。** 清场筛中的 `smashable` 生命体直接尝试击杀，可工作且动作非捕捉的实体接 `Destroy`。通过前面分支后仍存活的战斗目标只有严格小于 5.5 单位才接一次滚撞伤害（`ALTERGUARDIAN_PHASE1_ROLLDAMAGE=166.67` 的输入值）。落地物品走陨石弹飞逻辑，可触发容器散货、地雷或其他有回调的物品先失活或随机砸碎。组件抗性、`irreplaceable` 和容器分支会改变结果。[清场分支](../../../raw/current/scripts/prefabs/moon_device.lua#L251-L281) · [掉落物处理](../../../raw/current/scripts/prefabs/moon_device.lua#L207-L237) · [物品失活入口](../../../raw/current/scripts/componentutil.lua#L2384-L2392) · [滚撞数值](../../../raw/current/scripts/tuning.lua#L6173)
4. **装置离场后由 Boss 状态图接管。** 清场后再过 1 帧在装置位置生成天体英雄 `alterguardian_phase1`，立刻送入 `prespawn_idle` 并删除装置。该状态令 Boss 无敌并抑制战斗音乐，启动缺失的 6 秒 `gotospawn` 计时。实体计时器推 `startspawnanim` 后进 `spawn`，动画结束进常规状态。[召唤调用](../../../raw/current/scripts/prefabs/moon_device.lua#L311-L327) · [计时事件](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L364-L365) · [预生成及起身](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L242-L295)

## 关联机制导航

| 对象 | 本页接入点和已有入口 |
|---|---|
| 施工 | 工地挂 [[reference/components/constructionsite]]，玩家侧 [[reference/components/constructionbuilder]] 汇总提交。配方完整性由 `OnConstructed` 在施工确认回调时重查。[装配](../../../raw/current/scripts/prefabs/moon_device.lua#L467-L473) · [回调](../../../raw/current/scripts/prefabs/moon_device.lua#L60-L88) |
| 三坛中心 | 跨厂的 `moon_altar_link` 神秘能量见 [[reference/prefabs/moon_altar#三坛连线与月暴]]，被第 1 级成功替换。各阶段生成的内部演出件 `moon_altar_link_contained` 沿用 [[reference/prefabs/king_cane_fx|附属 FX 族]] 主入口。[替换](../../../raw/current/scripts/prefabs/moon_device.lua#L343-L359) · [内部 FX 父挂](../../../raw/current/scripts/prefabs/moon_device.lua#L181-L188) |
| 支柱、顶盖和破碎 | `moon_device_pillar`、`moon_device_top`、`moon_device_break_stage1` 继续由 [[reference/prefabs/moon_device_pillar|月装置支柱、顶盖与一阶段破碎]] 持有精确登记。第二、三阶段破碎沿用 [[reference/prefabs/moonstorm_glass_fx]]；被转换祭坛的表现沿用 [[reference/prefabs/moon_altar_break|月坛破碎演出]]。[同厂外围注册](../../../raw/current/scripts/prefabs/moon_device.lua#L638-L644) · [祭坛表现映射](../../../raw/current/scripts/prefabs/moon_device.lua#L239-L244) |
| 月熠与材料 | [[reference/prefabs/moonstorm-spark|月熠]] 单独记录月暴材料与其获取。[本体配方](../../../raw/current/scripts/recipes.lua#L593) · [建设计划](../../../raw/current/scripts/recipes.lua#L1542-L1543) |
| 天体英雄入场 | 坠落 FX 可从 [[reference/prefabs/alterguardian_spintrail_fx|天体英雄相关特效]] 查询。Boss 状态以本页所引 `SGalterguardian_phase1` 为入口，本设备产生的是常规第一阶段。[坠落效果](../../../raw/current/scripts/prefabs/moon_device.lua#L329-L335) · [召唤](../../../raw/current/scripts/prefabs/moon_device.lua#L311-L318) |

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核三个阶段和两个同厂附属、蓝图入口、落点与换阶段、施工回调及存读、清场先后和 Boss 入场状态。
- 未覆盖：比赛模式、模组直接生成、多人装填竞态、掉落物与各种护甲的全部结算、演出资源和完整 Boss 战。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-rituals-index|复活、传送与月相]]。
