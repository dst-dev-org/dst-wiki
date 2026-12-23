---
title: "概念制造器（wagpunk_workstation）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "竞技场工作站。其科技树为 1 级，制作通过工作站登记的配方放行。新站自带两条蓝图配方，随任务进度增开其余项目。"
aliases: ["wagpunk_workstation","概念制造器","瓦格斯工作台","概念制造器解锁配方","月亮风暴护目镜蓝图","月亮装置蓝图","瓦格斯塔夫竞技场工作站"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagpunk_workstation.lua","languages/chinese_s.po","components/wagpunk_arena_manager.lua","components/lunarriftmutationsmanager.lua","prefabs/forest.lua","stategraphs/SGalterguardian_phase4_lunarrift.lua","components/wagboss_tracker.lua","prefabs/wagstaff_machinery.lua","prefabs/wagstaff_npc.lua","recipes.lua","recipes_filter.lua","constants.lua","tuning.lua","widgets/widgetutil.lua","widgets/redux/craftingmenu_widget.lua","components/prototyper.lua","components/craftingstation.lua","components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 概念制造器（wagpunk_workstation）

## 快速判断

- 概念制造器是瓦格斯塔夫竞技场的场景工作站。地表世界的竞技场管理器在 `PEARLMAP` 阶段、珍珠地图任务尚未完成时运行场景生成，按相对珍珠岛锚点的布置生成并追踪该站。[[reference/prefabs/wagstaff_machinery|被丢弃的垃圾]] `wagstaff_machinery` 由独立工厂注册，有自己的锤击和掉落配置。[地表管理器](../../../raw/current/scripts/prefabs/forest.lua#L719)、[生成与追踪](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L479-L489)、[阶段门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1094-L1107)、[垃圾工厂](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L153-L164)、[独立注册](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L203-L204)
- 站体提供 `WAGPUNK_WORKSTATION = 1`，八条专用配方的科技阈值是 2。原版常规制作靠当前站的 `craftingstation` 清单让玩家临时知道对应 `nounlock` 配方。站默认登记两条蓝图配方，后续六条由任务阶段添加。[站体科技](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L97-L107)、[科技树](../../../raw/current/scripts/tuning.lua#L1435-L1437)、[配方等级](../../../raw/current/scripts/constants.lua#L1303)、[生成的配方](../../../raw/current/scripts/recipes.lua#L1014-L1025)、[站点配方接入](../../../raw/current/scripts/components/builder.lua#L265-L302)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 证据 |
|---|---|---|
| `wagpunk_workstation` | `fn` 先建联网实体和障碍碰撞，设置 minimap 图标、bank／build、`prototyper` 和站名标签。主模拟挂 `inspectable`、`craftingstation`、`prototyper`。同一工厂仅返回主体，常规生成由场景脚本负责 | [构造、组件及单返回](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L70-L114)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L354275-L354277)、[站体布点](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L113-L115)、[插入场景](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L479-L489)、[514–537 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L514-L537) |

## 关联机制导航

| 对象 | 接线与实际条件 | 入口 |
|---|---|---|
| `prototyper` ／玩家 `builder` | 主模拟在制作启用时为每个玩家选择一台当前站，默认搜索／指定距离 4。首位加入与末位离开才从组件边缘调用宿主启停，制作成功后以当时仍有效的原型机激活 | [[reference/components/prototyper#关键接口|原型站组件]]、[[reference/components/builder#关键接口|建造者组件]]、[默认距离](../../../raw/current/scripts/tuning.lua#L341-L346)、[站选择](../../../raw/current/scripts/components/builder.lua#L235-L274)、[指定距离](../../../raw/current/scripts/components/prototyper.lua#L68-L74)、[加入离开](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[激活派发](../../../raw/current/scripts/components/builder.lua#L68-L73) |
| `craftingstation` 与制作菜单 | 套用专用栏样式。站体所知配方和限额由组件存档。玩家的 `station_recipes` 随当前站重算及同步给客户端 | [[reference/components/craftingstation#关键接口|制作站组件]]、[组件持久化](../../../raw/current/scripts/components/craftingstation.lua#L86-L104)、[临时许可](../../../raw/current/scripts/components/builder.lua#L276-L299)、[同步与撤销](../../../raw/current/scripts/components/builder.lua#L348-L375)、[菜单定义](../../../raw/current/scripts/recipes.lua#L34)、[菜单筛选](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L285)、[462–489 行](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L462-L489) |
| `wagpunk_arena_manager` | 场景生成并跟踪该站，阶段检查写入可做配方，站体启停将开关通知管理器以调度瓦格斯塔夫 | [[reference/components/wagpunk_arena_manager#关键流程|竞技场阶段]]、[站体启停](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L11-L37)、[开关分支](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L594-L629)、[689–717 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L689-L717) |

### 配方在何时开放

建造者主要按 `craftingstation:GetRecipes` 接纳有效 `nounlock` 配方，`KnowsRecipe` 会读取这份临时清单。跟着站走的许可与同名角色配方学习不同，原版 `UnlockRecipe` 不会永久记录 `nounlock`。例如离开或切换到不登记相同配方的站，旧站许可会撤下。仅手动产生一个新站时，构造仍只登记两条蓝图配方。[专用栏清单](../../../raw/current/scripts/recipes_filter.lua#L576-L584)、[原型科技比较](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L24)、[临时许可](../../../raw/current/scripts/components/builder.lua#L276-L299)、[348–375 行](../../../raw/current/scripts/components/builder.lua#L348-L375)、[883–887 行](../../../raw/current/scripts/components/builder.lua#L883-L887)、[学习条件](../../../raw/current/scripts/components/builder.lua#L463-L473)、[初始清单](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L99-L107)

| 何时写入站点清单 | 可制作内容 |
|---|---|
| 创建本体和本体读档 | 一张莎草纸换护目镜蓝图或月亮装置一期蓝图，各自独立配方，成品是可学习的蓝图物品。读档重补两项默认登记。[两条蓝图](../../../raw/current/scripts/recipes.lua#L1016-L1017)、[创建与读档](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L63-L68)、[99–101 行](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L99-L101)、[[reference/prefabs/blueprints#注册与构造|蓝图]] |
| 珍珠迁居完成后进入 `TURF`，阶段检查尚需铺地 | 切石 ×1、废料 ×1 制 4 个地板套装。[迁居与铺地状态](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1095-L1123)、[产量](../../../raw/current/scripts/recipes.lua#L1019)、[[reference/prefabs/wagpunk-floor-kit#注册与构造|地板套装]] |
| `CONSTRUCT` 阶段尚待完成装配 | 铥矿捕虫网和废料可制空的 [[reference/prefabs/gestalt-cage#注册与构造|幻灵捕获机]]。[建造阶段](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1128-L1152)、[配方](../../../raw/current/scripts/recipes.lua#L1020) |
| 战斗结束分支中胜利已记录，或已胜利世界重挂存档实体 | 添加战争瓦器人底座套装、战争瓦器人零件、静电约束仪、火花柜四条。四条仍是本站常规制作，实际部署和后续投料沿物品自己的入口。[四条写入与战后检查](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1085-L1092)、[1167–1187 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1167-L1187)、[读档补登](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1649-L1654)、[1695–1698 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1695-L1698)、[四配方](../../../raw/current/scripts/recipes.lua#L1022-L1025)、[静电约束仪译名](../../../raw/current/scripts/languages/chinese_s.po#L348515-L348517)、[底座与零件译名](../../../raw/current/scripts/languages/chinese_s.po#L354200-L354207)、[[reference/prefabs/wagboss-constructionsite#注册与构造|战争瓦器人底座套装与零件]]、[[reference/prefabs/security-pulse-cage#获得路径与配方|火花柜]] |

竞技场另听装置任务完成的世界事件。领奖和恢复已完成任务的存档都会发出该事件，`sparkark` 尚未置位时才置位并排队推进，可因此进入生成工作站的 `PEARLMAP` 路径。胜利登记与机器人停机的结束通知是分开的。月亮战斗的 `selfdestruct` 时间线在第 23 帧向竞技场报告结算时还会检查竞技场位置及屏障，存在瓦格斯塔夫演出引用才发 `wagboss_defeated`，由追踪组件写入胜利。实时战后结算时，管理器确认已有胜利标记后才写入四条后续配方。读档是独立入口，重挂站体后可按已保存的胜利标记补登。[阶段触发](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L843-L848)、[1853–1861 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1853-L1861)、[任务完成发事件](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L130)、[143–153 行](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L143-L153)、[演出携带条件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1629-L1649)、[结束与胜利事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1660-L1670)、[胜利追踪](../../../raw/current/scripts/components/wagboss_tracker.lua#L5-L29)、[状态排队与结算](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L191-L206)、[1057–1070 行](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1057-L1070)、[实时战后结算](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1167-L1187)、[读档重挂](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1649-L1654)、[已胜利补登](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1695-L1698)

### 使用动画与场景 NPC

配方成功后，`OnActivate` 播 `use` 并重排一次收尾。收尾按届时 `prototyper.on` 决定回到邻近循环还是待机。若首末使用者切换恰在 `use` 的收尾任务挂起时，宿主启停立即返回，组件照常更新 `on`，该次给管理器的通知也会被跳过。收尾只更新表现，没有补发通知。[成功分支](../../../raw/current/scripts/components/builder.lua#L1041-L1088)、[组件边缘](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[宿主守卫与收尾](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L11-L61)

管理器只响应自己跟踪的站体。已记录胜利时跳过 NPC 调度，战前开站通常排 0.1 秒重查，再按阶段决定是否让竞技场瓦格斯塔夫生成、传送到站旁、提示或退场，已有 NPC 时保留相应分支。[守卫与重查](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L594-L629)、[站旁传送](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L573-L580)、[阶段与退场](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L636-L717)、[NPC 生成入口](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L780-L794)

## 验证记录

- 整页基线为 Steam build `26474873`。在 `27075228` 定向核对译名、工作站科技及任务完成事件。瓦格斯塔夫移位后的[引用检查](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L104-L111)未改变领奖与读档的事件条件。
- 源码审阅：2026-11-21，Steam build `26474873`。核对注册、正式简中与主模拟构造、原型树和站内清单、任务配方、胜利与读档补登、原型站开关及场景 NPC 接线。
- 游戏未运行。未覆盖整条竞技场任务的多人现场、客户端动画与音效效果、不同旧档的配方显示。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
