---
title: 沃比（大小形态）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查沃比长大与缩小的条件、背包与驮架交接、恶犬与赛犬在大小形态及月影阵营的皮肤，以及骑乘、呼唤和指令入口。
aliases: [wobysmall, wobybig, 沃比, 小沃比, 大沃比, 沃比变形, 沃比背包, 沃比骑乘, 沃比恶犬, 沃比赛犬, pupington_woby_baddog, pupington_woby_baddog_lunar, pupington_woby_baddog_shadow, pupington_woby_ribbon, pupington_woby_ribbon_lunar, pupington_woby_ribbon_shadow, woby_big_baddog, woby_big_baddog_lunar, woby_big_baddog_shadow, woby_big_ribbon, woby_big_ribbon_lunar, woby_big_ribbon_shadow]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wobysmall.lua, prefabs/wobybig.lua, prefabs/walter.lua, prefabs/wobycommon.lua, prefabs/woby_commands_classified.lua, stategraphs/SGwobybig.lua, components/hunger.lua, containers.lua, mainfunctions.lua, componentactions.lua, actions.lua, tuning.lua, languages/chinese_s.po, prefabs/skinprefabs.lua, skins_defs_data.lua, prefabskin.lua, item_blacklist.lua, skinsutils.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃比（大小形态）

## 快速判断

- 两种形态均为沃尔特的生物伙伴，简中名都是「沃比」。初次生成的是 `wobysmall`，饥饿值达到门槛时会长成可骑的 `wobybig`。[译名](../../../raw/current/scripts/languages/chinese_s.po#L355205-L355212)、[初始生成](../../../raw/current/scripts/prefabs/walter.lua#L578-L588)、[初始注册名](../../../raw/current/scripts/tuning.lua#L4954)、[小形态触发](../../../raw/current/scripts/prefabs/wobysmall.lua#L497-L514)、[大形态骑乘组件](../../../raw/current/scripts/prefabs/wobybig.lua#L988-L990)
- 换形通过生成另一个 prefab 并移除旧实体完成。背包和驮架各自尝试逐槽交接，失败的物品留在旧实体的位置；饥饿和指令界面继续使用原先两个 classified。[替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[小转大交接](../../../raw/current/scripts/prefabs/wobysmall.lua#L418-L490)、[大转小交接](../../../raw/current/scripts/prefabs/wobybig.lua#L803-L877)
- 动画帧、指令选中后的决策和动作结算分别查 [[reference/stategraphs/SGwobybig|大小沃比状态图]]、[[reference/mechanisms/ai/wobybigbrain|大小沃比行为树]]。喂食数值和晾晒产物分别查 [[reference/prefabs/woby-treat|沃比零食]]、[[reference/components/wobyrack|晾晒架组件]]。

## 注册与构造

| 注册名 | 主模拟装配 | 实际驱动 |
|---|---|---|
| `wobysmall` | `eater`、`hunger`、`container`、`follower`、`sleeper`、`crittertraits` 等。[注册](../../../raw/current/scripts/prefabs/wobysmall.lua#L851)、[组件](../../../raw/current/scripts/prefabs/wobysmall.lua#L743-L792) | `SGwobysmall`、`wobysmallbrain`。[Brain 模块](../../../raw/current/scripts/prefabs/wobysmall.lua#L38)、[挂载](../../../raw/current/scripts/prefabs/wobysmall.lua#L794-L797) |
| `wobybig` | `eater`、`hunger`、`container`、`follower`、`sleeper` 和 `rideable` 等；骑乘组件关闭独立保存。[注册](../../../raw/current/scripts/prefabs/wobybig.lua#L1087)、[组件](../../../raw/current/scripts/prefabs/wobybig.lua#L973-L1017) | `SGwobybig`、`wobybigbrain`。[Brain 模块](../../../raw/current/scripts/prefabs/wobybig.lua#L44)、[挂载及监听](../../../raw/current/scripts/prefabs/wobybig.lua#L1021-L1031) |

两种形态都在 `SetPristine` 前接入指令轮盘，实体行为、饥饿、容器和领袖在主模拟侧接线。两种背包使用同一个容器配置。[小形态构造边界](../../../raw/current/scripts/prefabs/wobysmall.lua#L714-L728)、[大形态构造边界](../../../raw/current/scripts/prefabs/wobybig.lua#L948-L971)、[容器配置](../../../raw/current/scripts/containers.lua#L144-L168)

### 皮肤注册与阵营

| 简中皮肤名 | 阵营 | 小沃比 `wobysmall` | 大沃比 `wobybig` |
|---|---|---|---|
| 恶犬 | 常态 | [`pupington_woby_baddog`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10078-L10088) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410025-L410027) | [`woby_big_baddog`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19310-L19319) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414115-L414117) |
| 恶犬 | 月阵营 | [`pupington_woby_baddog_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10090-L10099) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410030-L410032) | [`woby_big_baddog_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19321-L19330) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414120-L414122) |
| 恶犬 | 影阵营 | [`pupington_woby_baddog_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10101-L10110) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410035-L410037) | [`woby_big_baddog_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19332-L19341) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414125-L414127) |
| 赛犬 | 常态 | [`pupington_woby_ribbon`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10112-L10122) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410040-L410042) | [`woby_big_ribbon`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19343-L19352) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414130-L414132) |
| 赛犬 | 月阵营 | [`pupington_woby_ribbon_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10124-L10133) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410045-L410047) | [`woby_big_ribbon_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19354-L19363) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414135-L414137) |
| 赛犬 | 影阵营 | [`pupington_woby_ribbon_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10135-L10144) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L410050-L410052) | [`woby_big_ribbon_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19365-L19374) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L414140-L414142) |

表中的皮肤名取自常态注册，月影条目的简中值为 `n/a`。两种形态使用各自的皮肤初始化，主模拟侧进入 `OnWobySkinChanged`。[初始化](../../../raw/current/scripts/prefabskin.lua#L1320-L1341)

- **库存归属。** 每族的常态小沃比皮肤列出其余五个 `granted_items`。库存关联把小形态的两个阵营注册和大形态的三个注册都指回常态小形态。受限 build 表按家族和阵营把对应的大小 build 双向提交，收藏列表过滤这五个衍生条目。[小形态关联](../../../raw/current/scripts/skins_defs_data.lua#L4969-L4972)、[大形态关联](../../../raw/current/scripts/skins_defs_data.lua#L5108-L5113)、[小形态 build](../../../raw/current/scripts/skins_defs_data.lua#L3203-L3214)、[大形态 build](../../../raw/current/scripts/skins_defs_data.lua#L4091-L4102)、[小形态过滤表](../../../raw/current/scripts/item_blacklist.lua#L240-L243)、[大形态过滤表](../../../raw/current/scripts/item_blacklist.lua#L368-L373)、[收藏过滤](../../../raw/current/scripts/skinsutils.lua#L1453-L1456)
- **换形和换阵营。** 换形从 `GetSkinBuild()` 取名，在 `pupington_woby` 和 `woby_big` 间替换前缀，保留家族及现有阵营后缀，再把所得名称与原 `skin_id` 传给 `ReplacePrefab`。领袖技能刷新从 `walter_woby_lunar`／`walter_woby_shadow` 选阵营。阵营发生变化时，先去掉现有后缀，再按目标阵营补 `_lunar`／`_shadow`，并把 build 传给 `TheSim:ReskinEntity` 和 `OnWobySkinChanged`。[小转大](../../../raw/current/scripts/prefabs/wobysmall.lua#L413-L426)、[大转小](../../../raw/current/scripts/prefabs/wobybig.lua#L798-L812)、[小形态技能](../../../raw/current/scripts/prefabs/wobysmall.lua#L286-L294)、[大形态技能](../../../raw/current/scripts/prefabs/wobybig.lua#L671-L679)、[小形态应用](../../../raw/current/scripts/prefabs/wobysmall.lua#L125-L140)、[大形态应用](../../../raw/current/scripts/prefabs/wobybig.lua#L148-L163)

## 饥饿、变形与骑乘

| 场景 | 条件与结果 |
|---|---|
| 小形态长大 | 小沃比最大饥饿 50，构造时设为 0。收到 `hungerdelta` 且变更后达到 95% 时，关闭开启中的包，标记停止持久化、不可点击并发出 `transform`。大形态构造的 `SetMax` 把当前值设为上限 50，小转大交接没有还原旧值。[小形态饥饿](../../../raw/current/scripts/prefabs/wobysmall.lua#L766-L770)、[触发](../../../raw/current/scripts/prefabs/wobysmall.lua#L497-L514)、[大形态饥饿](../../../raw/current/scripts/prefabs/wobybig.lua#L997-L1002)、[上限设置](../../../raw/current/scripts/components/hunger.lua#L48-L51)、[数值](../../../raw/current/scripts/tuning.lua#L4958-L4971) |
| 大形态缩小 | 饥饿组件的缺食回调或 `SHRINK` 指令可以发起。触发时先关闭可骑状态和背包；如果仍被骑乘，调用 `Buck(true)`，骑手切换监听在标记仍有效或仍缺食时把事件排到零延时任务。缩小动画第 59 帧尝试扣大沃比的饥饿，基础 5 点，耐力技能按倍率扣除。换成小沃比后写入此时的饥饿比例，上限 `0.94999`。[入口](../../../raw/current/scripts/prefabs/wobybig.lua#L284-L304)、[缺食](../../../raw/current/scripts/prefabs/wobybig.lua#L433-L435)、[指令](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L339-L349)、[骑手变化](../../../raw/current/scripts/prefabs/wobybig.lua#L441-L462)、[扣除帧](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L299-L309)、[数值](../../../raw/current/scripts/tuning.lua#L4969-L4971)、[比例交接](../../../raw/current/scripts/prefabs/wobybig.lua#L810-L819) |
| 大形态骑行 | 平时通过轮盘生成 `MOUNT`；右键动作收集为重物搬运情形保留入口，并检查动作发起者的 `dogrider` 标签。挂着 `dogrider_only` 的沃比会在常规 `MOUNT` 结算中拒绝领袖以外的 `dogrider`。沃尔特骑上沃比后另开启骑乘指令；骑手切换会退出冲刺并关包。[沃比标签](../../../raw/current/scripts/prefabs/wobybig.lua#L936-L944)、[右键收集](../../../raw/current/scripts/componentactions.lua#L751-L769)、[轮盘入队](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L277-L283)、[指令映射](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L339-L349)、[结算门禁](../../../raw/current/scripts/actions.lua#L4142-L4166)、[骑乘指令切换](../../../raw/current/scripts/prefabs/walter.lua#L650-L669)、[骑手变化](../../../raw/current/scripts/prefabs/wobybig.lua#L441-L475) |

大沃比未冲刺时按饥饿比例选基础跑速，至少 70% 为 10，至少 33% 为 9，其余为 8；耐力技能另加速度。冲刺取单独速度和额外饥饿倍率。已启用月能且处于地表非新月夜，或已启用月能且领袖处于启蒙模式时，移除的是冲刺附加倍率。[饥饿分档与耐力](../../../raw/current/scripts/prefabs/wobybig.lua#L306-L347)、[冲刺倍率和速度](../../../raw/current/scripts/prefabs/wobybig.lua#L356-L389)、[进出冲刺](../../../raw/current/scripts/prefabs/wobybig.lua#L410-L430)、[跑速常量](../../../raw/current/scripts/tuning.lua#L4958-L4967)

## 换形时的物品与归属

1. 旧实体从普通包逐槽取出物品；有驮架时，先快照晾晒进度再取出架中各槽物品，同时记录普通包是否受限、玩家、皮肤与朝向。[小转大准备](../../../raw/current/scripts/prefabs/wobysmall.lua#L390-L427)、[大转小准备](../../../raw/current/scripts/prefabs/wobybig.lua#L775-L814)
2. 从旧实体解除两个 classified 的监听，再把它们接到新实体。普通包先尝试按原槽接收，失败时把物品移到原位置，有 `inventoryitem` 时调用 `OnDropped(true)`。随后转移计时器，绑定原玩家，并让沃尔特更新保存时使用的沃比引用和移除监听。[小转大](../../../raw/current/scripts/prefabs/wobysmall.lua#L418-L469)、[大转小](../../../raw/current/scripts/prefabs/wobybig.lua#L803-L856)、[沃尔特的引用](../../../raw/current/scripts/prefabs/walter.lua#L671-L683)
3. 重新绑定后立即检查新实体是否已有驮架，逐槽尝试接收旧架物品。新架尚未建立或拒收时物品会落地，快照只向此时已有的驮架应用。绑定时技能握手未完成会登记后续刷新事件。架的技能启停与读档见 [[reference/components/wobyrack|晾晒架组件]]。[小转大](../../../raw/current/scripts/prefabs/wobysmall.lua#L466-L490)、[大转小](../../../raw/current/scripts/prefabs/wobybig.lua#L853-L877)、[小形态技能握手](../../../raw/current/scripts/prefabs/wobysmall.lua#L344-L351)、[大形态技能握手](../../../raw/current/scripts/prefabs/wobybig.lua#L729-L736)

角色存档保存沃比的实体记录和指令状态；读档从记录生成、重绑玩家，再载入指令状态。跨世界迁移分支将沃比加入迁移宠物，并清除保存的坐下标志。换角调用强制掉包的离开入口。[角色存读档与换角](../../../raw/current/scripts/prefabs/walter.lua#L697-L752)、[小形态离开](../../../raw/current/scripts/prefabs/wobysmall.lua#L356-L388)、[大形态离开](../../../raw/current/scripts/prefabs/wobybig.lua#L741-L773)

## 日常指令与权限

- 轮盘要求用户的指令 classified 当前指向此沃比，且沃比未处于变形；HUD 首开距离检查为 15，已开为 18。打开还要通过 classified 的忙碌检查，条目按形态和技能刷新。挂上形态时，`LinkToPlayer` 设定跟随领袖并接入饥饿与指令 classified。[轮盘检查](../../../raw/current/scripts/prefabs/wobycommon.lua#L382-L429)、[刷新](../../../raw/current/scripts/prefabs/wobycommon.lua#L447-L488)、[小形态绑定](../../../raw/current/scripts/prefabs/wobysmall.lua#L309-L345)、[大形态绑定](../../../raw/current/scripts/prefabs/wobybig.lua#L694-L730)
- 坐下会撤掉配送，关闭跟随牵引并清理现有 Brain 动作与觅食队列；切回跟随会恢复牵引。口哨进入 `RecallWoby`，清配送，并取消坐下或清当前 Brain 动作，再由行为树优先向主人归队。[坐下与跟随](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L318-L374)、[口哨](../../../raw/current/scripts/actions.lua#L6468-L6476)、[召回](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L442-L467)
- 锁包给领袖加 `wobybag` 拼接其 GUID 的标签，设为容器的 `restrictedtag`，关闭其他打开者的容器。换形时用旧包的实际受限状态覆盖初始设置。[锁包指令](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L417-L430)、[限制实现](../../../raw/current/scripts/prefabs/wobycommon.lua#L636-L655)、[新小形态的覆盖](../../../raw/current/scripts/prefabs/wobysmall.lua#L338-L342)、[新大形态的覆盖](../../../raw/current/scripts/prefabs/wobybig.lua#L723-L727)

## 关联机制导航

- [[reference/stategraphs/SGwobybig|大小沃比状态图]]记录变形动画与实际实体替换的时序、拾取、交还、长动作和协作扑击。
- [[reference/mechanisms/ai/wobybigbrain|大小沃比行为树]]记录跟随、坐下、避战与技能动作的优先关系。
- [[reference/components/wobycourier|沃比快递组件]]记录沃尔特端的记箱、图标和地图指令。独立特效注册查 [[reference/prefabs/woby_dash_shadow_fx|沃比暗影冲刺特效]] 和 [[reference/prefabs/witchbroom_fx|沃比烘干架换装层]]。

## 验证记录

- 整页基线为 Steam buildid 26474873。2026-11-29 按 26797476 定向核对恶犬与赛犬的注册、库存关联、换形与阵营换皮。
- 源码审阅：2026-11-22，Steam build 26474873。静态核对两种注册、驱动挂载、双向变形、物品恢复与日常指令接线。动画资源、跨分片运行及多人同时交互未检。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
