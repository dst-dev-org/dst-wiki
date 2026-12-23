---
title: "幻灵捕获机（gestalt_cage 与三级装载态）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "空的幻灵捕获机在近身捕获后换成独立的装载态。一级和二级能用于机体占据或在场地标记处部署无人机，三级纯粹虚影走瓦格斯塔夫的战场流程。"
aliases: ["gestalt_cage", "gestalt_cage_filled1", "gestalt_cage_filled2", "gestalt_cage_filled3", "gestalt_cage_filled1_placer", "gestalt_cage_filled2_placer", "gestalt_cage_filled_placerindicator", "幻灵捕获机", "Phasmo-Encapsulator", "装载虚影", "纯粹虚影装笼"]
tags: [prefab, item, equipment]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gestalt_cage.lua", "prefablist.lua", "recipes.lua", "tuning.lua", "components/gestaltcage.lua", "components/gestaltcapturable.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "prefabs/gestalt.lua", "prefabs/gestalt_guard.lua", "prefabs/corpse_gestalt.lua", "prefabs/alterguardian_phase1.lua", "stategraphs/SGalterguardian_phase1.lua", "prefabs/wx78_backupbody.lua", "components/wagpunk_arena_manager.lua", "brains/wagstaff_npcbrain.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 幻灵捕获机（gestalt_cage 与三级装载态）

## 快速判断

- 空笼是可手持的装备。捕获成功就移除空笼，以目标登记的等级生成装载笼。已装载的笼具保留同一显示名，各级有各自的注册和用途。[构造](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L52-L97)、[捕获](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37)、[官名](../../../raw/current/scripts/languages/chinese_s.po#L345929-L345932)
- 需要改变捕获范围、等级或可捕时机时，分别查空笼的 [[reference/components/gestaltcage|gestaltcage]] 和目标的 [[reference/components/gestaltcapturable|gestaltcapturable]]。候选的 `gestaltcapturable` 标签与服务端最终校验分开。[候选](../../../raw/current/scripts/componentactions.lua#L2358-L2362)、[执行](../../../raw/current/scripts/actions.lua#L6588-L6600)、[近身门槛](../../../raw/current/scripts/components/gestaltcage.lua#L10-L17)
- 一级和二级可对具备接口的机体使用，或在战场进度和地点条件满足时部署无人机。三级的 `irreplaceable` 拦住机体释放，瓦格斯塔夫有独立的装入战争瓦器人流程。[机体释放](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L336)、[部署条件](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L421-L435)、[三级标签](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L601-L604)、[战场装入](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L145-L159)
- [[reference/prefabs/wx78-gestalttrapper|灵体传输模块]] 负责机体侧标签和插槽条件，机体激活的返回值不会决定笼具是否消耗。[调用](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L332)、[机体失败分支](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L166-L190)

## 注册与构造

`prefablist.lua` 加载本文件，工厂末尾实际返回八个注册。下表登记其中七个，换装表现 `gestalt_cage_swap_fx` 由 [[reference/prefabs/gestalt_trail|外围 FX 页]] 登记。三种装载笼都覆盖显示名指向 `gestalt_cage`。[文件加载](../../../raw/current/scripts/prefablist.lua#L493)、[返回](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L788-L795)、[名字覆盖](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L384-L395)、[二级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L505-L516)、[三级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L599-L604)

| 注册 | 工厂与职责 |
| --- | --- |
| `gestalt_cage` | `fn` 创建带动画和网络的库存物品，主模拟安装 `equippable`、`weapon`、`gestaltcage`，配置伤害为威尔逊基础攻击的 0.5 倍。空笼的穿脱回调独立生成、清理换装 FX。[设置](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L30-L97)、[常量](../../../raw/current/scripts/tuning.lua#L368) |
| `gestalt_cage_filled1` | `filledfn1` 为库存物品和指定目标使用件，部署产物是 `wagdrone_rolling`（螨地爬）。[一级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L366-L447)、[螨地爬译名](../../../raw/current/scripts/languages/chinese_s.po#L354239-L354242) |
| `gestalt_cage_filled2` | `filledfn2` 部署 `wagdrone_flying`（黄莺）。额外接 `SetIsPlanar`，切换图标及循环动画，并保存这项标记。[二级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L481-L574)、[位面状态存读档](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L449-L479)、[黄莺译名](../../../raw/current/scripts/languages/chinese_s.po#L354229-L354232) |
| `gestalt_cage_filled3` | `filledfn3` 有库存与指定目标使用组件，`irreplaceable` 标签使释放回调拒绝，构造没有加入 `deployable`。战场 NPC 可另行接收这一级笼具。[三级](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L576-L642)、[执行门禁](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L332)、[瓦格斯塔夫分支](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L145-L159) |
| `gestalt_cage_filled1_placer`、`gestalt_cage_filled2_placer` | 两个注册分别使用两种无人机动画资源，预览在标记邻域吸附到标记点，`override_build_point_fn` 采用吸附后的点。[预览](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L648-L674)、[注册](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L793-L794) |
| `gestalt_cage_filled_placerindicator` | 带网络与识别标签的场地点，保存旋转。非专用服务器接 `deployhelper` 显示本地地面图层，本地图层由 `CreateEntity` 构造。[指示点](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L707-L795) |

## 捕获、使用与部署

1. **获取空笼。** 配方要求 `TECH.WAGPUNK_WORKSTATION_TWO`，消耗铥矿捕虫网 1 和废料 2，配置 `nounlock=true`。[配方](../../../raw/current/scripts/recipes.lua#L1020)、[材料名](../../../raw/current/scripts/languages/chinese_s.po#L353184-L353187)、[废料名](../../../raw/current/scripts/languages/chinese_s.po#L354254-L354257)
2. **捕获并换笼。** `POUNCECAPTURE` 经玩家 SG、动作分发走 `Capture`。目标须仍有效，玩家须通过 `IsNear(target, 1)`，目标的捕获组件还须启用。通过后取等级和位面标记，先触发目标被捕获的回调，再记持有根的位置和朝向、删空笼，在原位置生成 `gestalt_cage_filledN`、挂可用的位面标记并播放捕获表现。笼具生成在地面，代码没有自动把它塞回库存。[玩家 SG](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25721-L25804)、[动作](../../../raw/current/scripts/actions.lua#L6588-L6600)、[替换顺序](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37)、[捕获表现](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L288-L319)
3. **释放至机体。** 指定目标用 `possessable_chassis` 作候选筛选。执行先拒绝带 `irreplaceable` 的笼具，再检查目标同时具备标签和 `TryToSpawnPossessedBody`。调用后删笼且返回成功，机体侧可能因所有者为空、快照会话或激活失败而返回失败。[预筛与执行](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L339)、[机体侧](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L166-L209)、[[reference/prefabs/wx78-gestalttrapper|模块与机体侧接线]]
4. **在场地部署。** 一级和二级构造要有世界 `wagboss_tracker`，已击败时直接加 `deployable`，否则等 `wagboss_defeated` 事件才加。自定义地点判断查 2 距离内的带标签标记。部署生成[[reference/prefabs/wagdrone#布置控制和释放|对应无人机]]，可用时交场地管理者追踪，并移除查到的一个指示点、移除笼具、推送构造事件。场地初始化也会在相应管理事件中尝试生成这些点。[一级事件](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L421-L435)、[二级事件](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L542-L556)、[地点与部署](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L346-L364)、[距离](../../../raw/current/scripts/tuning.lua#L8769)、[场地接线](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1853-L1867)

## 关联机制导航

| 入口 | 作用与边界 |
| --- | --- |
| [[reference/components/gestaltcage|捕获组件]] 与 [[reference/components/gestaltcapturable|目标组件]] | 瞄准时传递 `OnTargeted`，打断或移除时取消。[[reference/prefabs/gestalts|普通虚影]]配置一级，[[reference/prefabs/gestalts|大虚影]]配置二级，尸体虚影配置二级且带位面标记。天体仇灵流程中的纯粹虚影配置三级，构造时禁用捕获，SG 指定时机才启用。见 [[reference/prefabs/alterguardian-rift-gestalt#崩解读档与捕获窗口|纯粹虚影的捕获窗口]]。[瞄准](../../../raw/current/scripts/components/gestaltcage.lua#L40-L58)、[目标接口](../../../raw/current/scripts/components/gestaltcapturable.lua#L27-L61)、[普通虚影](../../../raw/current/scripts/prefabs/gestalt.lua#L205-L207)、[守卫](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L274-L276)、[尸体虚影](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L117-L120)、[纯粹虚影](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L737-L745)、[SG 启用](../../../raw/current/scripts/stategraphs/SGalterguardian_phase1.lua#L853-L867) |
| [[reference/prefabs/wagboss-constructionsite|战争瓦器人底座]] 与瓦格斯塔夫 | 战场 NPC 可把一级／二级用到无人机标记。对战争瓦器人用三级时，若机身处在遮蔽动画则先揭示，进入可装入的分支后才调用 `SocketCage`、移除笼具并推送构造事件。[NPC 分支](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L125-L159) |
| [[reference/prefabs/gestalt_trail|装备换装 FX]] 与装载态音光 | 空笼穿脱时挂接或删除换装 FX。装载态入袋或休眠时停止声音，落地且清醒时恢复。一级和二级还切换 LED 闪烁任务。[空笼](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L30-L50)、[声音与灯](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L191-L264) |

## 常见陷阱与限制

- 已装载的笼具显示名可相同。判断可部署性、位面状态与能否供 NPC 装入时，需要取实际注册、当前世界进度或目标状态。[注册](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L788-L795)、[部署门禁](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L421-L435)、[位面](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L449-L479)、[NPC](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L125-L159)
- 机体候选通过后仍可能释放失败并消耗笼。三级因笼具门禁提前返回，适用另一条战场装入路径。[执行](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L336)、[NPC](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L145-L159)

## 验证记录

- 2026-11-21，Steam build 26474873。核对天体仇灵所生纯粹虚影的捕获等级和启用时机。

- Steam build 26474873 源码审阅，核对八个工厂返回、工具制造、三级捕获与各用途、部署标记及位面状态保存。
- 未穷举全部可捕宿主或场地阶段，未实测联机、存读档和游戏运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界]]。
