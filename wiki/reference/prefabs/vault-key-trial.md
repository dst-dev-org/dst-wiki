---
title: "钥石试炼（vault_key_trial）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "宝库钥石房的试炼宿主。四座托盘得电后排程唤醒戍卫塔、请求开启插槽并伸出放虫杠杆。四份送电和四个已占插槽达标后，中央圣匣或锻台才可显现。末位戍卫掉落与钥石进度分别结算。"
aliases: ["vault_key_trial", "钥石试炼", "宝库钥石房", "钥石试炼怎么启动", "钥石试炼进度", "钥石房怎么离开"]
tags: [prefab, mechanism, lifecycle, network-sync, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_key_trial.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "components/virtualroomset.lua", "components/entitytracker.lua", "entityscript.lua", "prefabs/vault_key_activator.lua", "prefabs/archive_props.lua", "prefabs/security_pulse_cage.lua", "prefabs/archive_chandelier.lua", "prefabs/vault_crawler.lua", "stategraphs/SGvault_crawler.lua", "prefabs/vault_pillar_guard.lua", "stategraphs/SGvault_pillar_guard.lua", "prefabs/vault_lobby_exit.lua", "components/map.lua", "simutil.lua", "languages/chinese_s.po", "tuning.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 钥石试炼（vault_key_trial）

## 快速判断

- `vault_key_trial` 是宝库 `key1` 房间的进度宿主。首次布置就挂好基座、吊灯、休眠戍卫柱、插槽、中央托盘和裂口。玩家为基座送电后才推进战斗和入槽阶段。[房间布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213) [宿主布置](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L277-L337) [启动判定](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L228-L253)
- 四份送电加四个已占插槽计为八项。中央内圈随进度点亮，显现圣匣或锻台还要等试炼的共用任务槽空闲。戍卫死亡另行计算追加掉落。[八项门槛与任务槽](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L71) [八项来源](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L97-L125) [死亡结算](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558)
- 锻台显现可打开钥石房自己的裂口，去往档案馆的远古小合奏机。房间另有南侧的普通圣殿路标，连回净化房。[裂口触发](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L43-L51) [裂口目标](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L223) [南侧连接](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1295-L1302)

## 注册与构造

| 注册名 | 工厂与运行端 | 表现与职责 |
|---|---|---|
| `vault_key_trial` | 文件末尾以 `fn` 注册。网络主体有 Transform、AnimState、SoundEmitter 和 `FX`／`NOCLICK` 标签。主模拟在 `SetPristine` 后安装 `entitytracker` 和试炼回调 | 大型地纹使用 `vault_ground_pattern_large`。非专用端额外创建四个父挂的本地进度地纹，使用 `vault_ground_pattern_socket`。`puzzle_progress` 是同步的 `net_ushortint`。已占插槽优先显示全亮，同位送电次之显示半亮，剩余显示常态。[资源](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L1-L15) [本地地纹](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L382-L414) [网络及主端分界](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L425-L465) [导出](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L560-L567) |

## 入场与首次布置

宝库中心标记将房间定义交给 `virtualroomset`。静态房间拓扑从 `decon1` 北边接入 `key1` 南边，反向仍走同一连接。路标的供电与传送操作见 [[reference/prefabs/vault-teleporter#供电门禁|圣殿路标]]。没有房间记录时，`LayoutNewRoom` 在 `POPULATING` 下执行 `CreateRoomEntities`，先建路标，再在原点生成试炼并调用 `InitializeLayout`。[房间表接入](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) [入口与布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213) [房间拓扑](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1295-L1302) [无记录分支](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1167)

宿主按槽位编号记录四盏吊灯、四座外围托盘和四组同址的休眠戍卫柱、插槽与柱环。外围托盘先开启为脉冲基座，中央托盘等待进度，房间另一端的退出裂口先调用 `SetCracks`。[生成并登记](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L277-L337) [裂缝初态](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L245-L261)

## 送电、唤塔与放虫

1. **送电事件推进宿主。** 空闲基座接收警戒光球的 `possess` 或满载[[reference/prefabs/security-pulse-cage#满柜定靶使用|火花柜]]发来的 `ms_depositspark`。基座确认处在 `activator_off_idle` 才播放得电动画并通知托盘。托盘首次置 `gotspark` 后发 `ms_vaultactivator_changed`，宿主重新统计。四座都得电且 `inst.task` 空闲时，正常运行下首轮唤柱检查等 3 秒，之后每 1.5 秒检查。[光球附体](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L514) [火花柜执行](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L166-L193) [基座门槛](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L33-L55) [托盘事件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L592-L605) [统计与排程](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L228-L266)
2. **唤醒与开槽请求。** 每次处理第一个仍在册的休眠柱，将其替换成活动戍卫塔，记录 `guardN` 并绑定监听，再对同槽发出 `TryOpenSocket`。插槽自行等待半径 2.6 内没有可见 `epic` 候选才开，包括仍占该区域的戍卫塔。休眠柱槽位都处理完后，宿主把任务换成检查杠杆，正常运行下先等 5 秒，再每 0.5 秒为仍有吊灯、尚未开成杠杆的托盘处理一处。[挨槽调度](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L161-L176) [唤塔、请求与换任务](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L225) [休眠塔替换](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L669-L688) [插槽自己的检查](../../../raw/current/scripts/prefabs/vault_crawler.lua#L410-L427) [可见性过滤](../../../raw/current/scripts/simutil.lua#L31-L42)
3. **玩家拉杆后吊灯放虫。** `lever_pull` 动画结束才从托盘发 `ms_vaultcrawlerlever_pulled`。宿主按对应编号让吊灯 `DropCrawler`，若拉杆者仍有效则向存活戍卫建议该目标。吊灯坠落动画结束才造虫并令其进入 `spawn`，随后发 `ms_vaultcrawler_dropped`，宿主取消 `lightN` 登记并跟踪 `crawlerN`。[杠杆动画](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L105-L136) [事件转发](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L599-L601) [宿主接线](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L141-L159) [坠落与实际生成](../../../raw/current/scripts/prefabs/archive_chandelier.lua#L477-L515) [转追踪](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L465-L482)

## 进度、清场与退出

### 八项进度与中央托盘

辉光象鼻虫在滚动状态碰到合格插槽时进入 `socketed`，插槽置位或撤销占位均发 `ms_vaultsocketed_changed`。宿主分别从四座托盘的 `GotSpark` 和四个插槽的 `IsSocketed` 累计八项并更新同步位。到八项时点亮中央内圈，任务槽空闲才安排 1 秒后 `RevealKey`，填充期间则立即调用。若任务槽仍被唤塔或开杠杆占用，本次进度检查只更新表现；开杠杆任务取消自身时也不重查八项。已排入的 `RevealKey` 只检查中央托盘仍存在且未挂上层实体，然后按当时的 `VAULT_KEY_FOUND` 选圣匣或锻台。[滚动查槽](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L565-L617) [占位与撤销通知](../../../raw/current/scripts/prefabs/vault_crawler.lua#L443-L475) [进度与显现](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L125) [任务槽清除](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L161-L176)

### 戍卫清场与追加掉落

宿主为活动戍卫塔和吊灯放出的象鼻虫登记试炼归属，监听受击以向其他活跃戍卫塔转交仇恨建议。攻击者带 `vault_key_trial_guardian` 标签且当前目标并非受击者时，回调跳过这次误伤。戍卫掉失目标时还会尝试接其他在册塔的目标，或从可见、存活的圣殿玩家中重新取目标。[归属与监听](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L178-L196) [受击与重选](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L484-L540) [圣殿坐标判定](../../../raw/current/scripts/components/map.lua#L1565-L1569)

每座在册戍卫收到死亡事件先标记本次死亡。四个槽里仍有休眠柱，或其他在册活动塔尚未标记死亡时，回调直接返回。通过这两项检查才标记本塔可追加掉落。死亡动画第 34 帧执行掉落，结算仍须在 `guardN` 找到本体，才给对应零件并按该标记追加远古戍卫塔草图。若加载脚本时冬季盛宴已开启，末塔表还含 `winter_ornament_boss_vault_guard`。活动期间每座活动态塔的 `DropLoot` 另给 1 件随机基础挂饰。[冬季盛宴配置](../../../raw/current/scripts/tuning.lua#L3637) [节日追加](../../../raw/current/scripts/components/lootdropper.lua#L447-L456) 八项进度单独读取基座与插槽。[死亡判定](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558) [掉落标记与槽位](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L350-L367) [草图](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L79-L93) [死亡帧](../../../raw/current/scripts/stategraphs/SGvault_pillar_guard.lua#L521-L524) [进度来源](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L97-L125)

### 锻台之后的裂口

采下[[reference/prefabs/vault-key#生成链从圣匣上采下|钥石]]后，圣匣退场并要求中央托盘换成[[reference/prefabs/vault_refiner_pedestal#圣匣与锻台的更换|圣殿锻台]]。锻台显现且能找到托盘时发 `ms_vaultrefiner_revealed`。宿主查到托盘的 `GetOpenPrefab()` 选中锻台且裂口还在，就对它调用 `Open`。该查询也可读到已经排队的上层注册名。正常运行先等 1 秒再播放开启动画，动画结束后解除裂缝的 `NOCLICK`。填充期间直接走开启态。戍卫仍有目标时可抑制聚焦镜头，裂口开启由上面的锻台条件触发。[换件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L217-L240) [显现事件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L379-L388) [托盘查询](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L588-L590) [裂口调用](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L43-L51) [镜头门槛](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L22-L37) [裂口开启动画与直接开启](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L188-L242)

宝库标记验证为该裂口查找远古小合奏机并绑定为目的地。裂口的交互门禁、传送和目的地接收见 [[reference/prefabs/vault-decon-and-exit#钥石试炼裂口|钥石试炼裂口]]。[标记补绑目标](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L227)

## 离房与读档恢复

- 经路标切房时，虚室保存符合条件的实体再卸载。通过裂口离开后，当有效标记下的虚室玩家数降到零，宝库中心会延迟一拍排程回到入口房，切房走同一保存路径。[无人时排回入口](../../../raw/current/scripts/prefabs/vault_markers.lua#L112-L142) [立即切房分支](../../../raw/current/scripts/components/virtualroomset.lua#L255-L275) [切房](../../../raw/current/scripts/components/virtualroomset.lua#L669-L713) [存后卸载](../../../raw/current/scripts/components/virtualroomset.lua#L1045-L1077)
- 有记录时重造存档实体、在 `POPULATING` 内做 post-pass。`entitytracker` 先用保存的槽名和 GUID 恢复有效引用，宿主的 `OnLoadPostPass` 再重绑插槽、基座、戍卫、吊灯、虫、中央托盘和裂口，按顺序调用 `CheckAllActivators`、`CheckAllSockets`、`CheckChasm`。首次 `InitializeLayout` 属于无记录布置分支，见[[reference/prefabs/vault-layout-and-passage#虚室的首次布置复进与读档|宝库虚室的布置和复进流程]]。[读档分支](../../../raw/current/scripts/components/virtualroomset.lua#L1163-L1195) [组件先于宿主](../../../raw/current/scripts/entityscript.lua#L1972-L1985) [引用表](../../../raw/current/scripts/components/entitytracker.lua#L39-L64) [宿主补检](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L339-L380)
- 恢复从各装置保存的状态重新推进。托盘保存得电和中央上层件的状态，插槽与虫按已占位记录重接。宿主重新检查待唤柱、待放虫杠杆及进度。填充时首轮唤柱可立即执行，已无柱的槽也会重新收到开槽请求；处理完唤柱后开杠杆检查可立即处理多个合格托盘。裂口再按托盘状态补检开口，目标仍由宝库标记回绑。恢复时根据现存装置和事件重新排程，原有任务的剩余时间和动画走到的帧数不在托盘或宿主记录里。[托盘保存与读回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L607-L638) [虫回接](../../../raw/current/scripts/prefabs/vault_crawler.lua#L159-L170) [槽回接](../../../raw/current/scripts/prefabs/vault_crawler.lua#L513-L533) [填充分支](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L161-L176) [唤柱和开槽](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L253) [裂口自存](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L263-L286) [裂口目标恢复](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L227)

## 关联机制导航

| 对象 | 宿主接线 | 继续查看 |
|---|---|---|
| `entitytracker` | 主模拟按名称追踪关键实体，实体移除就删除该项。保存房间时供引用重接 | [[reference/components/entitytracker#关键接口|按名称追踪实体]] · [源码](../../../raw/current/scripts/components/entitytracker.lua#L20-L64) |
| `puzzle_progress` | 送电四个同步位和占槽四个同步位驱动本地地纹，专用端跳过本地标记创建 | [写入](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L97-L125) [读出](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L405-L457) |
| 脉冲基座、杠杆、圣匣与锻台 | 外围托盘提供得电与拉杆事件，中央托盘提供显现事件 | [[reference/prefabs/vault_refiner_pedestal#脉冲基座与杠杆|圣殿锻台与试炼托盘]] |
| 吊灯、象鼻虫与插槽 | 吊灯放虫后换追踪对象，进度读取插槽本身的占位状态 | [[reference/prefabs/archive_chandelier#由机关触发天降蠕虫vaultkeytrial-结构|蠕虫吊灯]] · [[reference/prefabs/vault_crawler#吊灯生成与试炼登记|辉光象鼻虫]] · [[reference/prefabs/vault-fixtures-and-socket#辉光插槽|辉光插槽]] |
| 休眠戍卫柱与活动戍卫塔 | 替换后登记活动塔，管理共享索敌和末位追加标志 | [[reference/prefabs/vault-pillar-guard#唤醒与活动态|远古戍卫塔]] |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。冬季盛宴期间活动态塔各有 1 件基础挂饰。加载时已开启活动，末塔结算仍在槽且有追加标记才给专属挂饰。仅静态核对，未实机测试。
- 2026-11-28，Steam build 26797476。核验宿主注册、房间布置、启动事件、阶段排程、进度门槛、死亡结算、裂口开口与目标绑定、离房保存与恢复。简中译名表精确查找 `STRINGS.NAMES.VAULT_KEY_TRIAL` 无记录，「钥石试炼」为描述名。裂口和目标机的实显名称分别有对应键。[裂口译文](../../../raw/current/scripts/languages/chinese_s.po#L354035-L354037) [小合奏机译文](../../../raw/current/scripts/languages/chinese_s.po#L341470-L341472)
- 待核验拉杆与开槽任务同刻提交、活动戍卫退场期间切房及多人同时穿越裂口的游戏表现。未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
