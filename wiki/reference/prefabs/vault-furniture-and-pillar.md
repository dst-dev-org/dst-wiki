---
title: "圣殿遗物（宝库圆桌、矮凳）与宝库布景柱"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "宝库节目单房首次布置两张圆桌、六张矮凳，桌面分别摆剧目节目单和罗盘。清空圆桌后可再摆家具装饰，空凳可坐。大厅和虚室里的布景柱按布局换外观，部分虚室柱可生成附柱遗物。"
aliases: ["vault_stool", "vault_table_round", "vault_pillar", "宝库圣殿遗物", "圣殿圆桌", "圣殿矮凳", "宝库布景柱", "宝库圆桌怎么摆东西", "宝库矮凳怎么坐", "宝库节目单房家具"]
tags: [prefab, mechanism, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_furniture.lua", "prefabs/vault_pillar.lua", "prefabs/vaultroom_defs.lua", "map/static_layouts/vault_lobby.lua", "map/static_layout.lua", "maputil.lua", "prefabs/vaultrelic.lua", "prefabs/abysspillar_minion.lua", "components/furnituredecortaker.lua", "components/furnituredecor.lua", "components/virtualroomset.lua", "components/sittable.lua", "components/savedrotation.lua", "components/inspectable.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "stringutil.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿遗物（宝库圆桌、矮凳）与宝库布景柱

## 快速判断

- 宝库节目单房 `playbill1` 的圆桌与矮凳均显示「圣殿遗物」。桌子承担摆放功能，矮凳承担就座功能。可携带的同名物品见 [[reference/prefabs/vault-relics|圣殿遗物与戍卫塔零件]]。[房间摆设](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1038-L1067) [显示名回调](../../../raw/current/scripts/prefabs/vault_furniture.lua#L38-L40) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L353965-L353967)
- 宝库布景柱可呈完整、折断或两种柱帽造型。部分房间显式调用 `AttachRelic()` 生成附柱陈设。深渊石柱试炼还使用带帽布景柱作追随者座架。[柱身造型](../../../raw/current/scripts/prefabs/vault_pillar.lua#L33-L54) [房间装配](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L372-L374) [追随者布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L253-L267)

## 注册与构造

| 注册名 | 工厂与端分界 | 主要差异 |
|---|---|---|
| `vault_table_round` | `fn_table`，联网动画、音源，预置半径 0.7 的障碍；主模拟挂 `furnituredecortaker`、`inspectable`、`hauntable` | `vault_table_round` bank/build，默认无苔藓，另有两款苔藓；桌面收放接 `swap_object`。[构造](../../../raw/current/scripts/prefabs/vault_furniture.lua#L76-L123) |
| `vault_stool` | `fn_stool`，联网动画，预置半径 0.25 的障碍；主模拟挂 `inspectable`、`sittable`、`savedrotation`、`hauntable` | `vault_chair_stool` bank/build，默认无苔藓，另有三款苔藓；检查台词随占座切换。[构造](../../../raw/current/scripts/prefabs/vault_furniture.lua#L127-L184) |
| `vault_pillar` | `fn`，联网动画，`pillar_vault` bank、`pillar_vault_deep` build。非专服构造把本地、不持久化的下半截设为实体子体，在地面以下图层绘制。主模拟挂公开的造型与装配函数及存读档回调 | 工厂未挂物理或交互组件。布景柱为功能描述，精确译名键 `STRINGS.NAMES.VAULT_PILLAR` 未命中。[下半截](../../../raw/current/scripts/prefabs/vault_pillar.lua#L13-L31) [柱身构造与注册](../../../raw/current/scripts/prefabs/vault_pillar.lua#L103-L142) |

两件家具的 `displaynamefn` 直接读取 `STRINGS.NAMES.VAULTRELIC`。检查走另一条路径，桌子固定用 `relic`，矮凳空闲用 `relic`、占用用 `stone_chair`。这些值用于取检查台词，悬停显示名照常走 `displaynamefn`。[家具注册](../../../raw/current/scripts/prefabs/vault_furniture.lua#L188-L189) [名称选择](../../../raw/current/scripts/entityscript.lua#L687-L691) [桌凳检查键](../../../raw/current/scripts/prefabs/vault_furniture.lua#L107-L133) [检查回调](../../../raw/current/scripts/components/inspectable.lua#L67-L79) [检查台词取键](../../../raw/current/scripts/stringutil.lua#L374-L376) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L353965-L353967)

## 关联机制导航

| 对象 | 实际接线与入口 |
|---|---|
| 家具检查、作祟与物理 | 检查由 [[reference/components/inspectable|inspectable]] 提供。两件家具均调 `MakeHauntable` 挂 [[reference/components/hauntable|hauntable]]，使用默认冷却和作祟值，家具工厂未配专属作祟回调。障碍 helper 在早退前装胶囊，碰撞组 `OBSTACLES`，掩码含物品、角色与巨兽。[桌子](../../../raw/current/scripts/prefabs/vault_furniture.lua#L84-L115) [矮凳](../../../raw/current/scripts/prefabs/vault_furniture.lua#L143-L176) [两个 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669) [作祟默认值](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090) |
| 矮凳就座与朝向 | [[reference/components/sittable|sittable]] 以 `cansit` 跟随占用。候选要求 `cansit` 且无 `fire` 标签，执行时要求玩家在 `start_sitting` 且座位仍空闲。栅栏旋转工具为带 `faced_chair` 的目标提名时也查 `cansit`。[[reference/components/savedrotation|savedrotation]] 存非零朝向，矮凳启用回接后再延一 tick 应用朝向。[候选](../../../raw/current/scripts/componentactions.lua#L797-L801) [就座执行](../../../raw/current/scripts/actions.lua#L6017-L6028) [占用标签与回调](../../../raw/current/scripts/components/sittable.lua#L1-L43) [旋转候选](../../../raw/current/scripts/componentactions.lua#L2327-L2332) [朝向存读](../../../raw/current/scripts/components/savedrotation.lua#L7-L25) |
| 圆桌装饰 | [[reference/components/furnituredecortaker|furnituredecortaker]] 负责占用、接收和存档引用，[[reference/components/furnituredecor|furnituredecor]] 提供持物 GIVE 入口和摆上／取下回调。圆桌负责音效、家具挂点与物理切换，见下节。[桌子回调](../../../raw/current/scripts/prefabs/vault_furniture.lua#L48-L74) [装饰端回调](../../../raw/current/scripts/components/furnituredecor.lua#L36-L48) |
| 柱帽挂点与装配 | 附柱遗物与深渊试炼追随者均由各自实体跟随柱身的 `follow_cap`。前者保存柱的 GUID 并回接，后者用 `entitytracker` 跟踪对应侧的柱。参见 [[reference/prefabs/vault-relics#遗物附柱与存读|附柱遗物]]、[[reference/prefabs/abysspillar-trial#追随者|深渊试炼追随者]]。[遗物附柱和回接](../../../raw/current/scripts/prefabs/vaultrelic.lua#L99-L143) [追随者附柱和回接](../../../raw/current/scripts/prefabs/abysspillar_minion.lua#L72-L108) |

## 圆桌摆放与取回

1. 手持带 `furnituredecor` 组件的物品指向有 `furnituredecortaker` 标签的桌子时，该组件提名 GIVE。执行再查桌子的接收组件是否启用、有无物品；桌子的 `abletoaccepttest` 只要求物品非空。组件禁用期间不再接受玩家提交。[候选](../../../raw/current/scripts/componentactions.lua#L1331-L1335) [执行](../../../raw/current/scripts/actions.lua#L2334-L2340) [接收测试](../../../raw/current/scripts/components/furnituredecortaker.lua#L1-L7) [启用与非空检查](../../../raw/current/scripts/components/furnituredecortaker.lua#L65-L73) [桌子附加测试](../../../raw/current/scripts/prefabs/vault_furniture.lua#L48-L50)
2. 接收组件从堆叠拆出一件，或让单件离开持有者。桌子关闭摆件已有的物理，并在摆件具备 `Follower` 时让它跟随 `swap_object`。随后接收组件设为已占用、禁接新件并监听装饰事件。带 `furnituredecor` 的物品还会收到置于家具上的回调，例如手持式圣殿遗物暂时停掉 `workable`。[收下一件及监听](../../../raw/current/scripts/components/furnituredecortaker.lua#L75-L99) [摆放表现](../../../raw/current/scripts/prefabs/vault_furniture.lua#L52-L62) [遗物组件回调](../../../raw/current/scripts/prefabs/vaultrelic.lua#L51-L57)
3. 拾取、放入库存或删除装饰会解除占用。有存活物品传给取下回调时，桌子恢复该物品物理并停止跟随。存档写装饰 GUID，回接阶段找到对应实体才直接调用 `AcceptDecor` 重挂。[监听回调](../../../raw/current/scripts/components/furnituredecortaker.lua#L26-L47) [取下表现](../../../raw/current/scripts/prefabs/vault_furniture.lua#L64-L74) [存档回接](../../../raw/current/scripts/components/furnituredecortaker.lua#L123-L140)

## 布点与存档

- **节目单房家具。** `playbill1` 的 `CreateRoomEntities` 首次布两组家具。两张桌子分别置于虚室原点的对角相邻瓦，苔藓编号分别占 2、3。每张桌子旁半径 2.1 均布三凳，初始角随机，凳朝桌心。布置代码直接向两桌各 `AcceptDecor` 一件，一张是 [[reference/prefabs/playbill|一份忏悔的节目单]]，另一张是 [[reference/prefabs/vault_compass_visual#路标指针罗盘装备期的三层结构与方位判定|宝库罗盘]]。配桌的吊灯另见 [[reference/prefabs/archive_chandelier|档案馆与宝库吊灯]]。[首次布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1017-L1067)
- **大厅柱。** `Vault_Lobby` 的柱以 `data.random` 空字符串作为布局记录属性，运行时解析后随 `SpawnSaveRecord` 传给工厂的 `OnLoad`。该入口在没有 `capped` 或 `broken` 字段时给此柱 50% 播折断造型。柱的普通存档只保存 `capped`、`broken`，读档按已存造型恢复，正常的完整柱不会因这次读档重掷。[大厅柱布局示例](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L59-L80) [属性解析](../../../raw/current/scripts/map/static_layout.lua#L93-L110) [布局实例化](../../../raw/current/scripts/maputil.lua#L483-L497) [柱存读](../../../raw/current/scripts/prefabs/vault_pillar.lua#L84-L101)
- **虚室柱。** 虚室装配按各房布局调用 `MakeCapped` 或 `MakeBroken`，如 `playbill1` 的柱列和 `puzzle1` 的追随者柱。被布局另行调用 `AttachRelic()` 的柱才进入 40% 生成分支，函数直接造出遗物并挂柱，附柱后遗物由自身负责回接。[节目单房柱](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1070-L1092) [追随者柱](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L253-L267) [生成概率与附着](../../../raw/current/scripts/prefabs/vault_pillar.lua#L59-L82) [遗物回接](../../../raw/current/scripts/prefabs/vaultrelic.lua#L117-L143)
- **再次进入虚室。** 桌凳只把非默认苔藓编号记入保存数据，矮凳朝向另由组件保存。房间有记录时重建保存的实体并回接引用，圆桌恢复的是记录里的摆件，`playbill1` 的初摆陈设由首次布置分支创建。首次装配、复进与世界读档的关系见 [[reference/prefabs/vault-layout-and-passage#虚室的首次布置复进与读档|宝库虚室布置与读档]]。[苔藓存读](../../../raw/current/scripts/prefabs/vault_furniture.lua#L16-L36) [房间装载分流](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1195) [装饰回接](../../../raw/current/scripts/components/furnituredecortaker.lua#L123-L140)

## 验证记录

- Steam build 26797476 源码审阅覆盖三注册、家具显示和检查路径、坐凳与摆桌接线、房间内生成、柱形和附着物存读。
- 柱位按可定位的布局实例说明。未逐室绘制柱位，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
