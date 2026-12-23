---
title: "洞穴、远古、祭坛与影界任务物（暂行索引）"
created: "2026-11-17"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 洞穴、远古、祭坛与影界任务物（暂行索引）

档案馆与远古大门 4 页、遗迹与暗影阶段道具 5 页、墓碑与世界事件 4 页，共 13 页。文件名与注册名不符的条目（枯萎器官、传送机零件、节目单）按实际注册入 aliases、文件名只作检索入口。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/archive-lockbox|蒸馏的知识（archive_lockbox）]] | 乐师谜题解开后推 onteach，对半径严格小于 20 的可见活玩家按 builder 与逐配方已知状态判发、单人实得 0～3 张 TECH.LOST 蓝图（满包仍可能落地）；饮水机在电源允许（世界无 archivemanager 或 vault 产品放行）且未在播放使用动画时抛出 | 蒸馏的知识、档案保险箱、archive_lockbox、archive_lockbox_dispencer、知识饮水机、onteach、product_orchestrina、vaultpowered 例外、TECH.LOST 蓝图 / active |
| [[reference/prefabs/archive-resonator|星象探测仪（archive_resonator）]] | 落地 5 秒后 9999 半径实体搜索＋本世界 calling_moon_relics 登记按序检索，王冠／cosmic 仅抑制蟹王兜底；<4 且带星象标记才钻探、其余命中一律 beam，10 次耐久扣尽即删本体；archive_resonator_base 归档案声画页 | 星象探测仪、Astral Detector、archive_resonator、archive_resonator_item、archive_resonator_item_placer、calling_moon_relics、registered_devices、moon_altar_astral_marker / active |
| [[reference/prefabs/atrium-key|远古钥匙（atrium_key）]] | 带 irreplaceable（限定已核消费端）与 nonpotatable（teleportato 容器拒收，非入锅烧毁），随钥匙生成非持久小地图图标、跟随当前外层实体、受 nightmaretracker 可见性限制；用于嵌门／失稳补发／查理之手基石表项替换 | 远古钥匙、Ancient Key、atrium_key、ATRIUM_KEY_FOUND、irreplaceable、nonpotatable、teleportato_base、maprevealable、nightmaretracker、查理之手基石 / active |
| [[reference/prefabs/atrium-ritual-organs|枯萎器官族（atrium_ritual_organ_*）]] | 枯萎钳爪与内脏按对应枯萎首领的战利品表结算。喉头须走枯萎猎犬蝙蝠的完整死亡表。带 ritualitem 供地面标记检索（需高度小于 0.1／未占其他 marking／通过大门门禁，选物与账本独立）；仅原版蠕虫在「已启用且此前仍缺」时登记后触发重新排波、非保证 Boss；文件名非注册名 | 枯萎钳爪、枯萎喉头、枯萎内脏、atrium_ritual_organ_rocky／bat／worm、atrium_ritual_organs（文件名非注册） / active |
| [[reference/prefabs/nightmare-timepiece|铥矿徽章（nightmare_timepiece）]] | 外观随梦魇四阶段切换、非默认图标仅 warn／wild 两张；持有时给主人打 nightmaretracker 揭示地图，主人监听徽章自身 onremove、按剩余同名物品清标；作祟只弹飞、无腐坏无堆叠 | 铥矿徽章、噩梦怀表（旧称）、nightmare_timepiece、Thulecite Medallion、梦魇阶段饰品、地图揭示标签 / active |
| [[reference/prefabs/reviver|告密的心（reviver）]] | 可制作复活道具，幽灵玩家收下复活并默认施加 DeltaPenalty 生命上限惩罚、施救者得理智（制作另耗 40 HP）；ghost／小幽灵／阿比盖尔对它返回 `false, reason` 拒绝、不接收。丘比特共用 build、心跳粒子与生命水晶复活音 | 告密的心、复活心、reviver、Telltale Heart、幽灵复活、bloodpump / active |
| [[reference/prefabs/ruinsrelic|仿制遗物族（ruinsrelic_*）]] | 同一工厂出 6 件仿真家具＋2 placer：碟／碗／盘／花瓶为装饰，椅／桌为设施但仅椅子可坐并落成推隐士事件；原版未燃烧且未受外部改动时敲碎每件返 1 个 cutstone、仅椅子配方显式 min_spacing=2；`nameoverride` 是检查台词键覆盖、不改实显。仿制遗物椅另有 2 个皮肤 | 仿制遗物、ruinsrelic、遗迹家具、ruinsrelic_plate／bowl／chipbowl／vase／chair／table、ruinsrelic_chair_placer、ruinsrelic_table_placer / active |
| [[reference/prefabs/shadowhearts|暗影心房与附身暗影心房（shadowheart、shadowheart_infused）]] | 两态为 HIGH／PERFECT SHADOW 插槽材料。拟态箱死亡且首个可变形物恰为心房时灌注。中庭织影者失稳衰减才给心房。WX-78 备用机身插入任一态可驱动卷须生成 | 暗影心房、附身暗影心房、暗影心房卷须、暗影心脏（俗称）、注能暗影心脏、shadowheart、shadowheart_infused、shadow_heart_vein、灌注 / active |
| [[reference/prefabs/teleportato-parts|传送机零件族（teleportato_ring／box／crank／potato）]] | 同工厂四件，`teleportato_parts` 非注册名。按标签接受、按四精确名计件。齐套禁交易，首个 rodbase 带锁且仍锁着时等 powerup，否则 0.5 秒通电。旧确认选「是」会留下玩家传送标记，切关函数为空 | 传送机零件、环状装置、盒状装置、曲柄装置、金属土豆状装置、teleportato_ring／box／crank／potato、teleportato_parts（文件名非注册） / active |
| [[reference/prefabs/teleportato|木制装置与探测杖底座]] | 装置按四个精确名计件。齐套禁交易，首个 rodbase 带锁且仍锁着时等 powerup，否则 0.5 秒后通电。常规激活只播表现。手动触发旧确认并选「是」会留下玩家传送标记，切关函数为空。旧布局与房间预算未确认常规生成入口 | 木制装置、探测杖底座、传送机、传送机装配、传送机通电、传送机关卡切换、teleportato_base、diviningrodbase / active |
| [[reference/prefabs/gravestone|墓碑（gravestone）及挖出形态]] | 世界设施，日期变更过两道门（有玩家＋绑定失效可重试）按温蒂技能概率绑小幽灵、可装饰恶花墓；GRAVEDIG 先工具存档降阶再目标滑落销毁，两步都不产出 dug_gravestone（常规获得入口未核实）。地面和库存态各八个注册，部署传对应世界态 build | 墓碑、gravestone、dug_gravestone、小幽灵之家、装饰墓碑、恶花墓 / active |
| [[reference/prefabs/graveurn|灵魂容器（graveurn）]] | wendy_makegravemounds 制作、wendy_gravestone_1 赋予挖墓动作；GRAVEDIG 先存档降阶掉花瓣再销毁本体，不产出 dug_gravestone，收坟后可部署，拒绝平台落点、还原失败（记录缺失或返回 nil）降级新建 | 灵魂容器、graveurn、挖墓容器、墓碑容器、回收墓碑容器、灵瓮 / active |
| [[reference/prefabs/terrarium|盒中泰拉（terrarium）]] | 世界选项控制，白天激活等入夜召唤。取消警告或天亮常规回收不直接起冷却。仍持首领或协调器引用并收到监听的结束或移除事件时结算冷却，双子跨天重置也可触发。禁用世界计时会暂停计时，召唤光柱 terrarium_fx 另有专页 | 盒中泰拉、terrarium、泰拉盒、眼魔盒、双子盒、crimson terrarium / active |
| [[reference/prefabs/playbill|节目单／舞台剧（playbill 剧目族）]] | 同一工厂注册四部舞台剧节目单：GIVE 只调 SwapPlayBill 装载、AddPlay 配数据不演出、PERFORM 才开演；默认玩偶剧 setup 生成、公主剧近人回调生成带奖励 hedgehound_bush（祭坛活跃＋2 秒预约节流） | 节目单、playbill、舞台剧、附魔玩偶、黑罩、playbill_the_doll／the_veil／the_vault／the_princess_yoth / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
