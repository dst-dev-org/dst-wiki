---
title: "远古大门的召唤之手与供奉容器"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "两种召唤之手分别处理绝望石供奉与钥石嵌门，施工动作按手的当前配置创建三个临时容器之一。修门过场结束后启用暗影裂隙，嵌石分支取决于大门供电和查理是否已被击败。"
aliases: ["charlie_hand", "charlie_hand_keystone", "enable_shadow_rift_construction_container", "socket_bothgatekeys_construction_container", "socket_keystone_construction_container", "召唤之手", "召唤之手（远古大门）", "远古大门献上绝望石", "钥石怎么嵌入远古大门", "暗影裂隙开启供奉"]
tags: [prefab, event, ui, network]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/charlie_hand.lua", "prefabs/atrium_gate.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_npc.lua", "components/charliecutscene.lua", "components/riftspawner.lua", "components/constructionsite.lua", "components/constructionbuilder.lua", "entityscript.lua", "containers.lua", "recipes.lua", "actions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古大门的召唤之手与供奉容器

## 快速判断

- 查**召唤之手**献祭绝望石、启用暗影裂隙，用 `charlie_hand` 跟进远古织影者死亡、供奉完成和修门过场。查[[reference/prefabs/vault-key#大门嵌石与查理之手|钥石嵌门]]，用 `charlie_hand_keystone` 跟进玩家靠近、钥石查找和门的供电状态。[第一种手的触发](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1442-L1459) [基石手的触发](../../../raw/current/scripts/prefabs/atrium_gate.lua#L632-L676) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L343565-L343567)
- 三个供奉容器是玩家开始施工时按 `constructionsite.constructionprefab` 生成的临时实体。门供电变化既能切换基石手的容器，也会改以该手注册名索引的全局材料表。门内对白见[[reference/prefabs/charlie-stage-actors#神龛嘲鸫与中庭对白|中庭对白]]。[容器生成](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L75) [供电切换](../../../raw/current/scripts/prefabs/charlie_hand.lua#L301-L336)
- 查竞技场战斗转到[[reference/prefabs/charlie_boss|藏影女王]]的注册 `charlie_boss`。战斗本体与过场 NPC 共用 `charlie_npc` 标签，用注册名识别各自的接入点。[战斗注册](../../../raw/current/scripts/prefabs/charlie_boss.lua#L1058-L1059) [战斗标签](../../../raw/current/scripts/prefabs/charlie_boss.lua#L904-L907) [过场标签](../../../raw/current/scripts/prefabs/charlie_npc.lua#L116-L117) [藏影女王译名](../../../raw/current/scripts/languages/chinese_s.po#L343550-L343552)

## 注册与构造

| 注册名 | 工厂和职责 | 初始化证据 |
|---|---|---|
| `charlie_hand` | `CharlieHandFn` 使用共用工厂，配绝望石供奉容器，供电时退回手臂，断电时现身。 | [工作回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L71-L77) [工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L262-L273) |
| `charlie_hand_keystone` | `CharlieHandKeyStoneFn` 使用共用工厂，默认双钥容器，供电时换单钥容器；休眠时移除。 | [切换](../../../raw/current/scripts/prefabs/charlie_hand.lua#L315-L328) [工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L330-L351) |
| `enable_shadow_rift_construction_container` | `EnableRiftContainerFn`，一格，用在绝望石供奉；UI 确认标题取「野心的代价」。 | [工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L356-L382) [格数](../../../raw/current/scripts/containers.lua#L553-L559) [确认分支](../../../raw/current/scripts/containers.lua#L615-L640) [译名](../../../raw/current/scripts/languages/chinese_s.po#L446430-L446432) |
| `socket_keystone_construction_container` | `GiveKeyStoneContainerFn`，一格，门已供电时接钥石。 | [工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L387-L413) [UI](../../../raw/current/scripts/containers.lua#L2297-L2315) |
| `socket_bothgatekeys_construction_container` | `GiveBothKeysContainerFn`，两格，门未供电时接远古钥匙和钥石。 | [工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L418-L444) [UI](../../../raw/current/scripts/containers.lua#L2321-L2339) |

两个手都用 `SetPrefabNameOverride("charlie_hand")` 显示召唤之手。主模拟共用 `entitytracker`、`knownlocations`、`inspectable`、`constructionsite`、`locomotor` 和负 `sanityaura`，监听由大门发到世界的 `atriumpowered`。三个容器都有联网实体和空白控制器提示名，主模拟挂 `container` 并设为不保存。钥石两容器均设置 `GIVE_KEY_STONE` 字符串，核验到的按钮代码直接提交 `APPLYCONSTRUCTION` 或发送 RPC，按钮可用性以容器填满为条件。[共用工厂](../../../raw/current/scripts/prefabs/charlie_hand.lua#L189-L257) [大门供电事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L203-L209) [大门断电事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L231-L239) [单钥按钮](../../../raw/current/scripts/containers.lua#L2305-L2315) [双钥按钮](../../../raw/current/scripts/containers.lua#L2329-L2339) [五项注册](../../../raw/current/scripts/prefabs/charlie_hand.lua#L449-L454)

## 两种手的出现与供奉结果

### 绝望石供奉与暗影裂隙

1. 大门收到所追踪远古织影者死亡后先处理失稳。死亡须非 `IsAtriumDecay()`，大门未追踪任何召唤之手，`TUNING.SPAWN_RIFTS == 1`，世界存在 `riftspawner` 且暗影裂隙尚未启用，才调用 `SpawnCharlieHand()`。组件生成手、双向追踪，并按三座柱子算出的落点初始化；手初始化时读取门的取钥交互状态或失稳延迟计时。[门的死亡回调](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1442-L1459) [生成与柱位](../../../raw/current/scripts/components/charliecutscene.lua#L389-L409) [初始供电判定](../../../raw/current/scripts/prefabs/charlie_hand.lua#L130-L150)
2. 施工计划需绝望石 `dreadstone` ×5。一格供奉 UI 在操作者有 HUD、容器非空且本次材料与已交材料合计达到计划时，弹出确认。取消只关闭确认框，原施工容器仍由施工系统管理。按钮无确认框时可以提交施工，服务端按材料表累计。[配方](../../../raw/current/scripts/recipes.lua#L1545) [合计与确认](../../../raw/current/scripts/containers.lua#L575-L640) [动作门禁](../../../raw/current/scripts/actions.lua#L4522-L4533) [材料结算](../../../raw/current/scripts/components/constructionsite.lua#L87-L120) [完成判定](../../../raw/current/scripts/components/constructionsite.lua#L203-L209)
3. 材料先入账再进入完成回调。确认齐备后，手追踪到拥有 `charliecutscene` 的大门才请求大门强制结束失稳、解除大门对手的追踪并排修门过场。若确实强制结束失稳则延后 2 秒，否则零延时。回调在材料齐备时总会调用 `OnGetMaterials` 让手退场。修门过场的 `Finish` 发 `shadowrift_opened`，`riftspawner` 收到后标记暗影裂隙已启用，并在模式及现有计时允许时启动生成计时。裂隙实际投放见[[reference/prefabs/rift-portals#投放池与分片|裂隙投放]]。[材料结算](../../../raw/current/scripts/components/constructionsite.lua#L87-L120) [供奉回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L84-L113) [强制失稳分支](../../../raw/current/scripts/prefabs/atrium_gate.lua#L425-L437) [过场收尾](../../../raw/current/scripts/components/charliecutscene.lua#L239-L255) [世界事件消费](../../../raw/current/scripts/components/riftspawner.lua#L37) [启用与计时](../../../raw/current/scripts/components/riftspawner.lua#L176-L196)

### 钥石供奉与过场

1. 门在玩家进入接近范围时先检查，再按 1 秒间隔检查。需要门已修好、未嵌钥石、无 `intense`、当下未播 `idle_fight` 且无 `destabilizing` 计时。门无在册召唤之手且范围内查到带 `irreplaceable` 的 `vault_key` 实体才生成基石手。查不到或门不再满足门禁时，已在场的持久化基石手进入退场。最后一名近处玩家离开时也安排退场并停止检查。[近人接线](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1393-L1397) [查找及出现](../../../raw/current/scripts/prefabs/atrium_gate.lua#L632-L667) [进出接近范围](../../../raw/current/scripts/prefabs/atrium_gate.lua#L669-L693) [实际生成](../../../raw/current/scripts/components/charliecutscene.lua#L413-L423)
2. 门供电时只需 `vault_key` ×1，断电时还需 `atrium_key` ×1。基石手的构造重置全局 `CONSTRUCTION_PLANS["charlie_hand_keystone"]` 为双钥计划。主模拟供电变化先换 `constructionprefab`，再更新网络布尔量及材料表。容器配置发生变化且有正在施工的玩家时，才尝试重开施工。客户端用 `atriumpowereddirty` 改同一键的本地表。材料计划按注册名共享，多实例复用会相互影响。[默认计划](../../../raw/current/scripts/recipes.lua#L1562) [全局配方与同步](../../../raw/current/scripts/prefabs/charlie_hand.lua#L301-L351) [施工计划读取](../../../raw/current/scripts/components/constructionsite.lua#L199-L209)
3. 材料入账且齐备后，回调总会调用 `OnGetMaterials`。只有手追踪到拥有 `charliecutscene` 的大门才解除门对手的追踪，并按查理击败记录选择调用 `SocketVaultKey` 或启动 `StartKeySocket`。过场会定时调用同一个 `SocketVaultKey`，另排仪式圈特效与仪式启用。[完成回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L276-L291) [过场定时任务](../../../raw/current/scripts/components/charliecutscene.lua#L431-L473)
4. 两路运行时嵌石都会点亮 `VAULT_KEY_FOUND`、记录门已嵌石、显示 `KEY`，停止冷却计时和循环音效。以嵌石当时的 `pickable.caninteractwith` 决定动画，允许取远古钥匙时走单钥动画，否则播双钥动画，并延迟 `109 * FRAMES` 调用 `OnKeyGiven` 补远古钥匙供电。大门本身的后续事件见[[reference/prefabs/atrium-landmarks#远古大门|远古大门]]。[嵌石与执行时门禁](../../../raw/current/scripts/prefabs/atrium_gate.lua#L242-L266) [供电执行](../../../raw/current/scripts/prefabs/atrium_gate.lua#L188-L209)

## 施工与退场清理

- `StartConstruction` 根据宿主配置实际生成容器，打开成功后将它挂到玩家实体并订阅宿主移除。停工、宿主移除和更换容器后重开，均经 `StopConstruction` 退回尚未提交的容器物品或落地，再移除容器。提交时 `OnConstruct` 将材料先计入工地，余料按单独分支返还或落地，再执行完成回调。因缺大门或 `charliecutscene` 而跳过过场或嵌石时，两种手仍执行收料退场，已入账材料没有回滚分支。[开工与重开](../../../raw/current/scripts/components/constructionbuilder.lua#L42-L75) [停工](../../../raw/current/scripts/components/constructionbuilder.lua#L80-L108) [提交](../../../raw/current/scripts/components/constructionbuilder.lua#L127-L146) [入账与余料](../../../raw/current/scripts/components/constructionsite.lua#L87-L120) [绝望石完成回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L99-L113) [钥石完成回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L276-L291)
- 两种手完成供奉都标记不再保存并走 `RunAway`。带手臂时，退场发起回到手臂位置的 `GOHOME`，该移动动作进入 `startaction` 时，已经标记不保存的手才移除；手移除会显式删掉 [[reference/prefabs/shadowhand_arm|伸缩手臂]]。读档时共用回调由保存的原点与门引用重建手臂、补检查供电，且在 `TUNING.SPAWN_RIFTS ~= 1` 时隐藏并排移除。过场正在运行时的读档收尾另由 `charliecutscene` 处理。[退场及动作回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L42-L69) [到达动作发事件](../../../raw/current/scripts/entityscript.lua#L1663-L1682) [完成退场](../../../raw/current/scripts/prefabs/charlie_hand.lua#L84-L92) [手臂生成](../../../raw/current/scripts/prefabs/charlie_hand.lua#L118-L127) [读档与移除](../../../raw/current/scripts/prefabs/charlie_hand.lua#L153-L185) [过场读档](../../../raw/current/scripts/components/charliecutscene.lua#L498-L527)
- 读档遇到 `runningkeysocket` 时，过场组件直接调用 `SocketVaultKey(true)` 和 `FinishKeySocket`。组件后置阶段取消冷却并在门仍不可取钥时调用 `OnKeyGiven` 补供电，门的后置阶段再启用仪式。[过场读档](../../../raw/current/scripts/components/charliecutscene.lua#L506-L542) [读取嵌石状态](../../../raw/current/scripts/prefabs/atrium_gate.lua#L242-L266) [启用仪式](../../../raw/current/scripts/prefabs/atrium_gate.lua#L583-L594)

## 验证记录

- 已审阅 Steam build 26797476 的五项注册、供奉名与容器配置、两条出现和完成路径、供电同步与清理。两种手均通过共用名称覆盖显示，容器的名称字段用于空白控制器提示。
- 未覆盖引擎寻路失败后的退场、读档时多个大门竞争全局施工计划。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/stage-performance-index|舞台与查理事件]]。
