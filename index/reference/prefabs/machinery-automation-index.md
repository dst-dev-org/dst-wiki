---
title: "机械、自动化与角色装备边界（暂行索引）"
created: "2026-11-16"
updated: 2026-12-12
type: index
tags: [overview]
---

# 机械、自动化与角色装备边界（暂行索引）

薇诺娜电力／照明／炮台与遥控／传送／两族储存机器人，以及 WX-78 与瓦格斯塔夫的角色库存物。薇诺娜设备共用「电路供电接入」宿主侧主章节（落在 [[reference/prefabs/winona-batteries|winona-batteries]]，双向标签发现、周期 AddBatteryPower 仅 consuming 时启动、负载回算由电路变化事件触发与 consuming 无关、读档由电源 postpass 重扫），炮台与聚光灯写明各自接入与例外；`storage_robot` 与 `winona_storage_robot` 是两族独立注册、共用 `storage_robot_common.lua` 工具模块与 `storage_robotbrain`（SG 分开），各占一页。WX-78 侧模块族由数据定义表拼名生成，`wagstaff_items`、`wx78_modules` 均为族／工厂名而非单个注册名。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/winona-batteries|薇诺娜发电机：宝石发电机与发电机]] | 两档工程电源的双形态、宝石槽与电路供电接入主章节：电源带 `engineeringbattery` 与设备 `engineeringbatterypowered` 双向 ConnectTo 发现，过滤只在发现入口；周期 AddBatteryPower 仅 consuming 时启动，负载回算由电路变化事件触发、与 consuming 无关，`_noidledrain` 关闭且 consuming 时才用 `max(total,0.1)` 兜底（开启时按实际 total_load、可为 0），读档设备只先启用、由电源 postpass 重扫；高级宝石插宝石时按宝石数/3 计算充填目标 newamt、`maxfuel` 固定不变，仅目标高于当前燃料时补齐。两档发电机共四款结构和物品配对皮肤 | winona_battery_high、winona_battery_low、薇诺娜的宝石发电机、薇诺娜的发电机、薇诺娜电路供电接入 / active |
| [[reference/prefabs/winona-catapult|薇诺娜的投石机]] | 本体/`_item`/placer 的部署与目标选择、发射与元素对齐；无 `fueled`，靠 `AddBatteryPower` 维护 `_powertask`、到时 PowerOff 移除 activatable，睡眠 0.05／主动 0.1 负载均 idle；目标分三路径——自动换靶（主动且未睡、候选 `_combat` 且关联玩家仇恨）、受击换靶（主动＋有效攻击者）、继续持有（主动＋CanTarget＋距离缓冲），PVP 门禁仅 ShouldAggro 对玩家目标生效、元素对齐不进 ShouldKeepTarget；进入 attack 先重查邻接电源定弹种与消耗、再由 OnStartAttack 写 `_element` 净变量，第 21 帧先 StartAttack 再生成发射、命中走投射物自身 OnHit；投射物 `winona_catapult_projectile` 是注册实体但表现走未注册内部工厂。两款结构和物品皮肤随部署、回收转换 | winona_catapult、winona_catapult_projectile、薇诺娜炮台、薇诺娜投石机、目标选择、齐射 / active |
| [[reference/prefabs/winona-spotlight|薇诺娜的聚光灯]] | 本体/`_item`/placer 的照明范围与跟随、供电与「先启用、后由电源 postpass 发现」加载时序：夜晚非满月或冬季且 `_heated` 才亮、启用搜寻后约 0.5 秒重算；`GLOBAL_TARGETS` 引用计数用于择优排序，存活／他灯非硬门禁、无目标时幽灵或已受他灯照的玩家也可入选、死亡本身不清空（仅失效／不可见／达远端阈值清空）；默认半径 6.4/1.5、跟随 5.4–24（技能 `winona_spotlight_range` 切另一套），强度 `0.94−0.1×k²`（k 为归一裁剪距离，非平方反比）；灯头 `winona_spotlight_head` 注册与表现归 FX 页。两款结构和物品皮肤，换皮同步覆盖已有灯头 | winona_spotlight、薇诺娜的聚光灯、照明范围、跟随玩家、灯头 / active |
| [[reference/prefabs/winona-remote|称手遥控器（winona_remote）]] | 法术书四招围绕落点逐台筛炮台。两种齐射另查最小距离，元素齐射还查技能与匹配电源。燃料非空时，任一单台回调返回真即成功并扣一次燃料，全部回调均未成功则返回 `NO_CATAPULTS`。两种齐射由投石机 SG 消费，唤醒／加速由宿主回调消费。落地接工程电路充能，手柄选点字段独立于施法动作距离。组件链用 spellbook、aoetargeting 和 aoespell。 | winona_remote、薇诺娜遥控器、称手遥控器、Handy Remote、遥控器 / active |
| [[reference/prefabs/winona-teleport-pad|传送运输站（winona_teleport_pad）]] | 本体/`_item`/placer 向世界注册表自报的工程传送落点，**非虫洞配对出口**、无 teleporter/remoteteleporter 组件、配对与选台语义在 remoteteleporter 页；三个触发含 `entitysleep`、可在从未唤醒时入表，入表≠落点可用（部署时先断电、8 帧后才去标签接电路，伞端选点还要求 `IsPowered` 为真，不直查 NOCLICK）；耗能先统计相连节点中有燃料且未过载的 share、share>0 才按距离算 fuelscale/shardscale，来源坐标缺省按最大档扣费；信标/红蓝线/火花是未注册内部表现 | winona_teleport_pad、薇诺娜传送台、传送垫、传送运输站、落点 / active |
| [[reference/prefabs/storage-robots|瓦器人（storage_robot）]] | 燃料驱动，用自动修理机修复。与薇机人共用出生点和搬运筛选，按平台、同类存货和余量选箱。机器人未被持有时才收手递头饰，自动拾物另走动作 | storage_robot、瓦器人、储存机器人、W.O.B.O.T.、storage_robot_common、机器人不捡物品 / active |
| [[reference/prefabs/winona-storage-robot|薇机人（winona_storage_robot）]] | 电路充电的储存机器人，部署时装 locomotor、SG 和 Brain。工厂满电初始化挂 `deployable`，旧档读到零电时由燃料段回调卸除。屏幕外延时 2 秒后尝试失活，传送后若唤醒则退出。失活后可启动周期观察，带最低电量等待标记时须达到第 3 段才开始。周期检查发现可搬运工作后再部署。读档时非空电且存有出生点则直接部署。 | winona_storage_robot、winona_storage_robot_placer、薇机人、薇诺娜储存机器人、W.I.N.bot / active |
| [[reference/prefabs/wagstaff-items|瓦格斯塔夫随身物品（wagstaff_item_1／2）]] | 两件个人库存物手套与剪贴板，同 `MakeItem` 工厂；`wagstaff_items` 是工厂文件名＋prefablist 加载项、**不是注册名**。只手套为装饰变体（带 `hermithouse_ornament` 标签、暴露 `CloneAsFx`）；裂隙生成分两处——prefabs 数组是依赖声明、`WAGSTAFF_LOOT` 是真实掉落池，由 `LootSetupFn` 在 `sg.statemem.wagstaff` 为真时才 `SetLoot`，详细时序未核 | wagstaff_item_1、wagstaff_item_2、手套、剪贴板、Glove、Clipboard、瓦格斯塔夫随身物品 / active |
| [[reference/prefabs/wx78-gestalttrapper|灵体传输模块（wx78_gestalttrapper）]] | WX-78 插槽物品：给宿主加 `possessable_chassis` 使虚影可占据机体，配合幻灵捕获机经 POUNCECAPTURE＋`gestaltcage:Capture` 参与捕获—装笼—释放转运；**本体不执行捕获**、无 gestaltcage 组件与 SG/Brain，捕获判定归组件页；释放时 `TryToSpawnPossessedBody` 可能失败（owner 空／快照会话／激活失败）而笼仍被消耗、闭环非必然；`possess_chassis` 事件推给虚影自身而非目标；`gestalt_cage` 族空笼与 filled1/2/3 各独立注册、本页只一层导航 | wx78_gestalttrapper、灵体传输模块、Spectral Transfer Module、虚影陷阱 / active |
| [[reference/prefabs/wx78-modules|WX-78 电路模块与电路提取器（wx78module_*）]] | 23 个 `wx78module_*` 由数据定义表 `MakeModule` 拼名生成，附电路提取器；`AddNewModuleDefinition` 只分配网络 ID，不新增可生成 Prefab／配方——模组须把定义项加入 `module_definitions`、在遍历前完成且各端同序以保 `inst._netid` 一致，扫描数据接口独立于模块注册。模块本体只管槽位/类型/耐久、增益在定义表回调侧；停机换电路（`IsSwapping()`）不扣耐久、拆卸技能半消耗且可来自 follower 的 leader；定义表同时供扫描仪反查配方。电路提取器两款皮肤 | wx78module_maxhealth、wx78module_taser、wx78module_light、wx78module_stacksize（另 19 项见页 aliases，共 23）、wx78_moduleremover、电路提取器、WX78 电路、模块族 / active |
| [[reference/prefabs/wx78-scanner|生物扫描分析仪（wx78_scanner 族）]] | 5 注册族，扫描按定义表查配方。近距提示查未学配方，工作扫描优先考虑未学配方，也能扫描配方已学且仍有数据的目标。成功动画第 21 帧调用 `SpawnData`，扣取量大于 0 才掉数据。收获有配方才尝试教学，成功教学可先移除待收获实体，回调随后尝试生成库存物。目标死亡先停扫描束再判失败。扫描束 `wx78_scanner_fx` 的精确归属在 `wx78_big_spark`。扫描仪五款库存、工作和待收获配对皮肤 | wx78_scanner、wx78_scanner_item、生物扫描分析仪、Bio Scanalyzer、WX-78 扫描仪、扫描锥 / active |
| [[reference/prefabs/gestalt-cage|幻灵捕获机（gestalt_cage 与三级装载态）]] | 手持空笼近身捕获后换级别装载态；一、二级可向机体尝试释放或按进度与地点部署无人机，三级用于瓦格斯塔夫战场装入 | 幻灵捕获机、gestalt_cage、gestalt_cage_filled1、gestalt_cage_filled2、gestalt_cage_filled3、纯粹虚影装笼 / active |
| [[reference/prefabs/wx78-inventorycontainer|扩展储存单元与坍缩储存单元（wx78_inventorycontainer）]] | 空间扩展电路生成锁槽单格超堆容器，断电关闭界面。卸下或槽位失配时掉出，达到 15 个普通堆先抛最多 6 堆，残余可翻找 | 扩展储存单元、坍缩储存单元、WX-78 单槽超堆、空间扩展电路的尾槽、坍缩储存单元翻找 / active |

返回 [[index/reference/prefabs/index|Prefab 索引]]。各页为源码审阅，未运行游戏。
