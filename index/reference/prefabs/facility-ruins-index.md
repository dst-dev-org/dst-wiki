---
title: "远古科技与遗迹设施"
created: "2026-11-21"
updated: "2026-11-21"
type: index
tags: [overview]
---

# 远古科技与遗迹设施

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/ancient_altar|远古伪科学站与损坏形态]] | 完好态供远古四级，损坏态供二级。破损初值与锤降初值不同，铥材补足即原位换回完好态。被锤可触发随机生成，遗迹重置补所属为空的原形态 | 远古伪科学站、损坏的远古伪科学站、远古祭坛、修复远古伪科学站、铥矿修祭坛、敲远古祭坛、遗迹重置伪科学站、ancient_altar、ancient_altar_broken、ancient_altar_spawner、ancient_altar_broken_spawner、ancient_altar_ruinsrespawner_inst、ancient_altar_broken_ruinsrespawner_inst / active |
| [[reference/prefabs/sacred_chest|远古宝箱（sacred_chest）]] | 末位关箱按六格次序比对物品，匹配则整格消耗并吐出仿制遗物蓝图。未匹配才尝试有在线与附近人数条件的分支 | 远古宝箱、远古宝箱配方、远古宝箱六格顺序、远古宝箱献祭、仿制遗物蓝图、远古宝箱锁定、远古宝箱吐出物品、sacred_chest / active |
| [[reference/prefabs/archive_props|远古档案馆的月亮雕像、月符石、哨所与华丽基座]] | 月亮雕像可采矿，古代面具可读月符石。近邻基座凑足宝石开启电源，原版洞穴的哨所满足通电待机、玩家接近及库存门槛时放光球。封印门及附近两柱用于回程吊绳定位，封路标记在世界生成阶段产生岩石 | 远古月亮雕像、远古月符石、远古哨所、华丽基座、档案馆怎么通电、月符石怎么读、哨所不出光球、警戒光球、archive_moon_statue、archive_rune_statue、archive_security_desk、archive_security_pulse、archive_security_waypoint、archive_switch、封印的传送门、档案馆传送门、档案馆传送门怎么触发、宝库大厅放绳、archive_portal、档案馆月亮雕像挖矿、档案馆石碑、警戒光球怎么引、archive_pillar、档案馆柱、rubble1、rubble2、档案馆封路标记 / active |
| [[reference/prefabs/ruins_chair|遗物家具（椅、碟、碗、盘、桌与花瓶）]] | 完整遗物受击降到半血以下变破损，石砖修满可恢复仿制配方扫描。碟碗盘、桌椅和花瓶死亡掉落各有规则；完整空椅在噩梦区域苏醒可生成休憩恐惧 | 遗物、破损遗物、遗物花瓶、遗物桌、遗物椅、遗物椅怎么修、遗物椅能坐吗、休憩恐惧怎么出现、遗物椅扫描、ruins_chair、ruins_rubble_chair、ruins_plate、ruins_bowl、ruins_chipbowl、ruins_vase、ruins_rubble_vase、ruins_table、ruins_rubble_table / active |
| [[reference/prefabs/ancient_husk|远古遗骸（ancient_husk）]] | 远古地窖 mask1 的三具遗骸共用注册，角色 ID 决定碰撞、外观和远古织影者 NPC 检视对话。三顶面具另在同房生成 | 远古遗骸、远古地窖三具遗骸、远古织影者检视遗骸、鞘翅遗骸、远见者遗骸、工匠遗骸、ancient_husk / active |
| [[reference/prefabs/fossil_stalker|奇异的骨架（fossil_stalker）]] | 一枚化石碎片部署，第五枚定形，垒满八枚且正确形态、夜间并通过区域与世界门禁可献心召唤。首次有效锤击按投入数量返料 | 奇异的骨架、化石堆、化石骨架拼装、化石堆第五枚、化石堆摆错、化石骨架锤掉返还、骨魔召唤、远古织影者召唤、fossil_stalker / active |
| [[reference/prefabs/support_pillar|支柱、绝望石支柱及脚手架]] | 两种脚手架各交 40 份对应材料才换体。主体有料时可拦洞穴震落物并保护绳桥。绝望石柱受损后有料时可自修 | 支柱、绝望石支柱、支柱脚手架、绝望石支柱脚手架、加固支柱、支柱瓦砾、支柱防地震、绳桥防震、绝望石支柱自修、支柱维修与返料、support_pillar、support_pillar_dreadstone、support_pillar_dreadstone_scaffold、support_pillar_scaffold、support_pillar_scaffold_placer、support_pillar_dreadstone_scaffold_placer / active |
| [[reference/prefabs/vault_refiner_pedestal|圣殿锻台与钥石试炼托盘]] | 四份送电和四个插槽达标可亮内圈，当次共享任务槽空闲才可显现中央物件。取钥后原位换台，显现后可精炼宝珠和制作戍卫塔套装 | 圣殿锻台、圣匣、脉冲基座、圣殿试炼杠杆、传送宝珠精炼、vault_refiner_pedestal、vault_key_activator、vault_crawler_lever、vault_key_pedestal、vault_key_activator_plate、vault_key_pedestal_plate / active |
| [[reference/prefabs/vault_rune|圣殿月符石（vault_rune）]] | 入口厅和六类房间的铭文由 ID 决定。佩戴古代面具后以检视读取谜题或叙事提示 | 圣殿月符石、圣殿铭文、圣殿月符石怎么读、宝库谜题提示、宝库铭文面具、vault_rune / active |
| [[reference/prefabs/vault_statue|圣殿雕像（vault_statue）]] | 三个叙事房布置王像、门像和戍卫像。外观、地图图标与场景文案分别取 ID 和场景，王像另判登记的远古织影者 NPC | 圣殿雕像、圣殿王像、圣殿戍卫像、圣殿门像、织影者在场台词、vault_statue / active |
| [[reference/prefabs/wagstaff_machinery|被丢弃的垃圾（wagstaff_machinery）]] | 地表垃圾场事件择机投放，锤尽 3 点工作量取得废料。四种蓝图按 4 世界单位内玩家的配方认知筛选，过机会判定才抽一张 | 被丢弃的垃圾、瓦格斯塔夫机械残骸、废料机械、瓦格斯塔夫垃圾场标记、垃圾场机械刷新、锤垃圾掉废料、垃圾场四种蓝图、弹性空间制造器蓝图来源、wagstaff_machinery、wagstaff_machinery_marker / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
