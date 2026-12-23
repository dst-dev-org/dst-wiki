---
title: "机械机关、试炼与战斗派生物"
created: "2026-11-21"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 机械机关、试炼与战斗派生物

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/wagpunk-junk-piles|垃圾堆与摇摇欲坠的垃圾堆（junk_pile、junk_pile_big）]] | 普通堆常规翻找通常扣一档并结算一次共享战利品，耗尽移除。大堆可反复翻找，普通掉落有四分之一天冷却；埋伏中的拾荒疯猪须分阶段放出，后续翻找可取得麻刺节点蓝图 | 垃圾堆、摇摇欲坠的垃圾堆、翻找垃圾堆、垃圾堆废料、垃圾堆拾荒疯猪、麻刺节点蓝图、junk_pile、junk_pile_big / active |
| [[reference/prefabs/wagpunk-cage-controls|动能场扩展器与杠杆选择器（wagpunk_cagewall、wagpunk_lever）]] | 竞技场建造完成后伸出杠杆选择器，拉动通知管理器开启首领阶段。动能场扩展器呈现围栏升降，实际阻挡由独立屏障承担，主屏障生成时筛查清理边界带，首领结算时移除仍有效的屏障 | 动能场扩展器、杠杆选择器、竞技场拉杆、杠杆选择器怎么触发、竞技场围栏、竞技场屏障怎么解除、wagpunk_cagewall、wagpunk_lever、wagpunk_arena_collision、wagpunk_arena_collision_oneway / active |
| [[reference/prefabs/vault-decon-and-exit|内殿屏障、圣殿净化器与宝库裂口]] | 净化房主杠杆封门、喷雾并换侧放行，两侧复位杠杆请求固定门态。大厅裂口通往档案馆封印门，系绳后可攀回。钥石试炼裂口随锻台显形开启，通往远古小合奏机 | 内殿屏障、圣殿净化器、净化房杠杆、裂口、宝库大厅裂口、钥石试炼裂口、大厅回程吊绳、宝库净化房怎么过、圣殿净化器有什么用、宝库大厅怎么回档案馆、宝库大厅裂口怎么系绳、锻台出现后怎么离开宝库、vault_decon_door、vault_decon_door_collision、vault_decon_mister、vault_decon_switch、vault_decon_switch_reset、vault_decon_switch_reset2、vault_lobby_exit、vault_key_exit、ceiling_rope / active |
| [[reference/prefabs/vault-fixtures-and-socket|圣殿华灯、谜之火焰与辉光插槽]] | 落地圣殿华灯是布景障碍。谜之火焰参与灯阵，损坏态仍可由相邻格联动。辉光插槽收到试炼开槽请求后，附近无可见 `epic` 实体才开槽，滚动的辉光象鼻虫可占槽并计入钥石试炼进度 | 圣殿华灯、谜之火焰、辉光插槽、落地圣殿华灯、谜之火焰怎么开关、宝库点灯谜题、辉光插槽怎么打开、辉光象鼻虫怎么进插槽、vault_chandelier_broken、vault_torch、vault_crawler_socket、vault_chandelier_decor / active |
| [[reference/prefabs/vault-key-trial|钥石试炼（vault_key_trial）]] | 四座基座得电后排程唤塔、请求开槽和伸出放虫杠杆。四份送电和四个已占插槽达标且共用任务槽空闲时可显现圣匣或锻台。末位在册戍卫另结算草图和冬季盛宴专属挂饰 | vault_key_trial、钥石试炼、宝库钥石房、钥石试炼怎么启动、钥石试炼进度、钥石房怎么离开 / active |
| [[reference/prefabs/abysspillar-trial|深渊石柱试炼（石柱、杠杆与追随者）]] | 深渊石柱可预约、占位和坍塌。圣殿拉杠杆可撤柱并重建同题或换阵，参试者的移动驱动追随者。熄灯试炼复用柱身作窄桥 | abysspillar、abysspillar_trial、abysspillar_minion、深渊石柱、杠杆、追随者、深渊石柱试炼、圣殿柱阵、柱阵杠杆怎么用、追随者怎么移动、圣殿雕像追随者 / active |
| [[reference/prefabs/lightsout-trial|熄灯试炼（lightsout_trial）]] | 正常火炬开关联动横竖相邻格。九灯全亮后补出三向石柱桥，失解时撤桥，复进房间按已保存的灯态重算 | lightsout_trial、熄灯试炼、圣殿点灯试炼、宝库灯阵怎么联动、宝库灯阵怎么架桥、宝库灯阵暗影之手 / active |
| [[reference/prefabs/daywalker-pillar|开裂的柱子（daywalker_pillar）]] | 梦魇疯猪囚禁柱，挖掘降档出大理石。已在最低档的柱子受硬质击打后，本次扣量结算到 1 点可共振，附近仍连接的柱子全震后可挣脱。梦魇疯猪塌陷清空工作量后结算绝望石 | 开裂的柱子、梦魇疯猪柱子、震动柱子、梦魇疯猪怎么解锁、柱子掉绝望石、daywalker_pillar、开裂的柱子怎么挖 / active |
| [[reference/prefabs/vault-room-controls|宝库理智光环、远古哨所与华丽基座]] | 净化房和钥石房的光环按位置及名称结算。宝库远古哨所在清醒待机且有库存时，按手持路标导航仪的玩家或附近附体目标放出光球。发电机房的华丽基座保持满槽外观，采集执行返回 STUCK | 宝库理智光环、钥石房回理智、宝库远古哨所、宝库哨所怎么放光球、宝库华丽基座、发电机房基座、宝库基座能取宝石吗、vault_sanity_adjuster、vault_sanity_adjuster_alwaysdecreasing、vault_sanity_adjuster_alwaysincreasing、vault_security_desk、vault_switch、vault_switch_base / active |
| [[reference/prefabs/wagboss-combat-parts|热追踪导弹与战争瓦器人腿]] | 热追踪导弹每波三枚，按热目标或备用坐标飞行，本体结算爆炸。机体死亡退场时抛出的腿落地后可按位置和遮挡角阻挡超新星 | 热追踪导弹、战争瓦器人腿、热追踪导弹怎么锁定、热追踪导弹爆炸、机械腿挡超新星、wagboss_missile、wagboss_robot_leg / active |
| [[reference/prefabs/sharkboi-icespike|鲨鱼冰刺与出刺排程]] | 大霜鲨召唤两列冰刺，出刺击退玩家并处理附近物体。冰刺可采矿，末击来源分流掉落，排程每列最多二十根 | 鲨鱼冰刺、大霜鲨冰刺、鲨鱼冰刺掉冰、鲨鱼冰刺怎么挖、鲨鱼冰刺生成、双列出刺、sharkboi_icespike、sharkboi_icetunnel_fx / active |
| [[reference/prefabs/toadstool-cap|毒菌蟾蜍的蘑菇帽与洞]] | 帽长出后可砍出首领，空洞不吸毒，吸收中毒金丝雀爆毒可变暗一整日。实际出场读取当前暗态，死亡世界再生和直接移除局部回长分流 | 毒菌蟾蜍帽、毒菌蟾蜍洞、悲惨的毒菌蟾蜍帽、毒菌蟾蜍怎么召唤、蘑菇帽怎么变暗、悲惨的毒菌蟾蜍怎么召唤、toadstool_cap、毒菌蟾蜍的蘑菇帽 / active |
| [[reference/prefabs/wx78-scout-and-shadow-drones|旋翼测绘机、破绽放大机与自动抓取机]] | 旋翼测绘机按地图指令飞行，为机主揭图。破绽放大机标记目标，为机主对该目标的普通伤害乘算提供加成。自动抓取机按宿主调度拾取并交还。两种影子无人机的种类和名额受最高影子插座档位约束。两种影子无人机各两款制作皮肤，旋翼测绘机两款皮肤应用于机身与本地扫描表现 | 旋翼测绘机、破绽放大机、自动抓取机、旋翼测绘机怎么揭图、WX-78 地图探索无人机、破绽放大机怎么增伤、自动抓取机怎么拾取、影子无人机怎么退场、wx78_drone_scout、wx78_shadowdrone_debuffer、wx78_shadowdrone_harvester、旋翼测绘机皮肤、恐怖测绘机、洛可可侦察机 / active |

返回 [[index/reference/prefabs/landmark-index|地标与世界物件]]。
