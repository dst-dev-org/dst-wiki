---
title: "暴食远古大门玩家出场与撒盐特效族（quagmire_portal_player_fx）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "暴食（The Gorge）活动的 5 个 fx.lua 通用表注册：远古大门玩家出场／滴水／出水水花与盘／碗撒盐特效；工厂行为面已逐项核验，脚本树内只有 3 个 quagmire 消费文件的依赖声明，事件包不在本快照，实际生成点未核验。"
aliases: ["quagmire_portal_player_fx", "quagmire_portal_playerdrip_fx", "quagmire_portal_player_splash_fx", "quagmire_salting_plate_fx", "quagmire_salting_bowl_fx", "暴食传送门特效", "暴食撒盐特效", "盐盘特效", "盐碗特效", "远古大门特效", "The Gorge 特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/quagmire_portal.lua", "prefabs/quagmire_foods.lua", "prefabs/quagmire_food_burnt.lua", "entityscript.lua", "actions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暴食远古大门玩家出场与撒盐特效族（quagmire_portal_player_fx）

## 快速判断

- 职责与适用：暴食（The Gorge）活动表现 FX，`fx.lua` 通用表相邻 5 注册——远古大门玩家出场 `quagmire_portal_player_fx`（anim `idle`＋出生声）、玩家滴水 `quagmire_portal_playerdrip_fx`（无声）、出场水花 `quagmire_portal_player_splash_fx`（anim `exit`＋企鹅水花声）、撒盐 `quagmire_salting_plate_fx`／`quagmire_salting_bowl_fx`（盐 shake 声，盘／碗仅 anim 不同）。代理与本地实体分工、清理边界见 [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂·关键流程]]。[5 条目](../../../raw/current/scripts/fx.lua#L1365-L1401)
- 优先使用：查"暴食玩家出场／滴水／撒盐表现"读本页；quagmire 事件包内的生成时机与触发窗口不可见，本页只保证工厂行为面与树内依赖关系。
- 重要副作用：5 条目均无 `nameoverride`／`description`，非专服端从[基础池](../../../raw/current/scripts/prefabs/fx.lua#L44-L62)取带 `FX` 的表现。滴水无声，另四款未设延时，在[本地启动](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)时直接播放。
- 修改边界：脚本树内无运行时生成点——in-tree 仅 3 个 quagmire 消费文件的依赖声明与 `event_server_data` 接线；专服不建本地表现。[事件数据加载](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

5 条目同走通用工厂，代理按[默认四向](../../../raw/current/scripts/prefabs/fx.lua#L189-L203)启动，主模拟约 1 秒后回池。五名都不加本地 `Follower`，通常按 [animover](../../../raw/current/scripts/prefabs/fx.lua#L159) [回池停声](../../../raw/current/scripts/prefabs/fx.lua#L3-L32)。实际调用方是否另设落点或父级，树内无法确认。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `quagmire_portal_player_fx` | 通用表条目：bank/build=`quagmire_portalspawn_fx`，anim=`idle`，声 `dontstarve/quagmire/common/portal/spawn`，fn=`fns.FinalOffset1`（`AnimState:SetFinalOffset(1)`） | 玩家出场段。[条目](../../../raw/current/scripts/fx.lua#L1365-L1371)、[fn](../../../raw/current/scripts/fx.lua#L22) |
| `quagmire_portal_playerdrip_fx` | 同协议：bank/build=`quagmire_portaldrip_fx`，anim=`idle` | 5 名中唯一无 sound、无 fn。[条目](../../../raw/current/scripts/fx.lua#L1373-L1376) |
| `quagmire_portal_player_splash_fx` | 同协议：bank/build=`quagmire_portalspawn_fx`（与出场共用），anim=`exit`，声 `dontstarve/creatures/pengull/splash`，fn=`fns.FinalOffset1` | 出场资源分 idle／exit 两段；水花声借用企鹅音效。[条目](../../../raw/current/scripts/fx.lua#L1379-L1385) |
| `quagmire_salting_plate_fx` | 同协议：bank/build=`quagmire_salting_fx`，anim=`plate`，声 `dontstarve/quagmire/common/cooking/salt_shake`，fn=`fns.FinalOffset1` | 撒盐·盘类菜品。[条目](../../../raw/current/scripts/fx.lua#L1387-L1393) |
| `quagmire_salting_bowl_fx` | 同协议：同 bank/build，anim=`bowl`，同声，fn=`fns.FinalOffset1` | 撒盐·碗类菜品；与盘仅 anim 之差。[条目](../../../raw/current/scripts/fx.lua#L1395-L1401) |

命名证据：暴食为官方简中（"Gorge Event curios"→"暴食活动珍宝"，[po](../../../raw/current/scripts/languages/chinese_s.po#L383864-L383867)）；同注册名宿主的 STRINGS.NAMES.QUAGMIRE_PORTAL 键译作"远古大门"（[po](../../../raw/current/scripts/languages/chinese_s.po#L350869-L350872)），本页标题以该词指代 portal 宿主。5 个 FX 本身无 STRINGS.NAMES 键，"玩家出场／滴水／水花／撒盐"为已核验效果描述，非官方 FX 译名；撒盐语义另见盐渍菜品显示名 QUAGMIRE_SALTED_FOOD_FMT"咸的{food}"（[po](../../../raw/current/scripts/languages/chinese_s.po#L350994-L350997)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 5 名由 `prefabs/fx.lua` 加载器批量注册，ANIM 资产按 build 派生 `anim/<build>.zip` | 代理＋各端本地实体；专服只有代理 | [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂·关键流程]]、[资产派生](../../../raw/current/scripts/prefabs/fx.lua#L206-L217) |
| 消费者（依赖声明） | 出场 3 名声明于 quagmire_portal.lua（该文件另返回 activefx／bubblefx），撒盐 2 名声明于 quagmire_foods.lua 与 quagmire_food_burnt.lua | 装配期文件级声明，证明加载关系、不证明生成 | [portal 声明](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L7-L13)、[foods 声明](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L1-L6)、[burnt 声明](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L15-L22) |
| 消费者（事件数据包） | 3 文件 master_postinit 经 `event_server_data("quagmire", ...)` 接线到 quagmire_event_server 数据包；实际是否调用 SpawnPrefab、触发窗口、父挂／落点与端均未核验 | requireeventfile 为引擎级加载器，快照只含 scripts | [portal 接线](../../../raw/current/scripts/prefabs/quagmire_portal.lua#L95)、[foods 接线](../../../raw/current/scripts/prefabs/quagmire_foods.lua#L102)、[burnt 接线](../../../raw/current/scripts/prefabs/quagmire_food_burnt.lua#L71)、[加载实现](../../../raw/current/scripts/entityscript.lua#L77-L87) |
| 盐渍玩法（树内线索） | in-tree 的 REPLATE 动作重建菜品时以 `quagmire_saltable:Salt(0, true)` 保留盐渍态；可见段未直接生成本族 FX。`Salt(0, true)` 内部是否生成、`true` 参数语义均在事件数据包，未核验 | quagmire_saltable／quagmire_replatable 组件定义也在事件数据包 | [REPLATE 盐渍保留](../../../raw/current/scripts/actions.lua#L5308-L5318) |
| 同族对照 | 熔炉 `lavaarena_portal_player_fx` 同位注册：单条目、bloom、无 fn，注释标 anim 前 6 空帧对齐音效；暴食拆 idle／drip／exit 三名且无 bloom | 两活动模式的传送门玩家 FX 均树内无生成点、仅依赖声明 | [熔炉条目](../../../raw/current/scripts/fx.lua#L858-L864)、[[reference/prefabs/lavaarena_creature_teleport_small_fx|熔炉生物传送出生特效]] |
| 资源 | 3 个 build：quagmire_portalspawn_fx（出场＋水花）、quagmire_portaldrip_fx（滴水）、quagmire_salting_fx（撒盐两 anim）；音效事件 3 个（portal/spawn、pengull splash、cooking/salt_shake） | zip 由加载器按 build 声明，实体不在脚本快照，内容未解包 | [条目](../../../raw/current/scripts/fx.lua#L1365-L1401)、[资产派生](../../../raw/current/scripts/prefabs/fx.lua#L206-L217) |

## 典型接入

### 复用暴食出场／撒盐特效

- 前提与选择：在模组主模拟分支对已加载的注册名 `SpawnPrefab` 后摆位或父挂即可，无需自备动画与音效；落点式／父挂式语义见 [[reference/mechanisms/generic-fx-factory#典型接入|通用 FX 工厂·典型接入]]。
- 生效与撤销：生成后立即设落点或父级，给非专服端的零延时任务取位。表现和代理各自回池，不要在延迟任务中删除旧代理。
- 原版依据：树内未见生成调用，示例仅演示工厂用法；撒盐盘／碗按菜品器形选名。

```lua
local fx = SpawnPrefab("quagmire_salting_bowl_fx")
fx.Transform:SetPosition(x, y, z)   -- 落点式；或 fx.entity:SetParent(host.entity) 父挂随宿主
```

- 调整与验证：两撒盐条目仅 anim 之差、出场与水花共用同一 bank 不同 anim；原版触发窗口须对齐事件数据包内调用，本快照不可见，接入后需自行运行验证。

## 常见陷阱与限制

- **边界：脚本树内查不到生成调用**：对 5 全名及拼名片段（`portal_player`／`salting`／`plate_fx`／`bowl_fx`／`playerdrip`／`player_splash`）在全 scripts 根（根级文件＋prefabs/＋components/＋stategraphs/）大小写不敏感检索，本族仅命中 fx.lua 数据和 3 个文件的声明。`salting_loop` 是其他生物的声音句柄，与本族无关。`quagmire_event_server` 由 `requireeventfile` 加载，不能据现有声明推断其中一定生成。
- **边界：依赖声明不证明生成**：3 文件的 `prefabs` 数组只证明加载关系；触发窗口、父挂／落点与端在本快照不可核验，别从声明反推表现时机。
- **边界：滴水条目无声**：`quagmire_portal_playerdrip_fx` 是 5 名中唯一无 sound 的条目；若滴水需配音，由生成方自行播放。
- **边界：动画时长未核验**：是否循环、单段时长由 anim zip 数据决定，zip 不在脚本快照；不要假设 `idle` 段即持续表现。
- **边界：特效不是撒盐结算**：5 条目无玩法字段；盐渍状态在 `quagmire_saltable`（事件数据包）维护，播放特效不等于完成撒盐。

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394。5 条目逐项（bank/build/anim/sound/fn 及相邻条目边界）、3 消费文件依赖声明与 event_server_data 接线、in-tree REPLATE 盐渍保留路径、po 定向核验（暴食／远古大门／咸的{food}；5 FX 无 NAMES 键）已核验；第 5 轮复核将“全程不生成 FX”收窄为“可见 REPLATE 段未直接生成”，`Salt`／`Replate` 内部行为保留为事件包缺口。负向检索为全 scripts 根大小写不敏感全名＋拼名片段（见上）。未覆盖：quagmire_event_server 数据包内实际生成点、触发窗口、父挂／落点与端；anim zip 内容与动画时长；音效实听。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-event-index|节庆、小游戏与事件模式]]、[[index/reference/prefabs/index|Prefab 索引]]。

- 2026-12-20 按 Steam buildid 27519578 核对。五名仍只见三处宿主文件声明。工厂分开回收代理与表现，滴水无声。REPLATE 的盐渍保留未直接生成 FX。修正暴食译名引文。仅静态核对，未实机测试。
