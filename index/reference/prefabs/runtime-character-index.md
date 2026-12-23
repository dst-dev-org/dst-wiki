---
title: "角色附属与装置代理"
created: "2026-11-29"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 角色附属与装置代理

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/runtime-player-classified|玩家定向同步载体（player_classified）]] | 1 注册。玩家公共工厂创建，`setowner` 定向，跟踪生命值和预警到玩家 HUD 的代表链路 | player_classified、玩家定向同步载体、玩家生命值同步、玩家预警声音 / active |
| [[reference/prefabs/runtime-woby-proxies|沃比饥饿、指令与晾晒架代理]] | 3 注册。查主人侧徽章、轮盘的写读和换形沿用，以及沃比挂架槽位的开启与界面 | pet_hunger_classified、woby_commands_classified、woby_rack_container、沃比饥饿徽章、沃比指令同步、沃比晾晒架容器、沃比换形代理 / active |
| [[reference/prefabs/runtime-gear-classifieds|装备台词的网络代理]] | 4 注册。按装备查台词索引、持有或佩戴期间的接收目标，以及超时、卸下和移除时的处理 | lucy_classified、shadow_battleaxe_classified、voidcloth_scythe_classified、wagpunkhat_classified / active |
| [[reference/prefabs/runtime-slingshot-mods-container|弹弓改装容器]] | 1 注册。按需建立三槽部件容器，核对打开门禁、打开者定向同步、换框转移与关闭行为 | slingshotmodscontainer、弹弓部件槽、改装界面打开者 / active |
| [[reference/prefabs/runtime-wendy-recipe-gravestone|温蒂的墓碑建造代理与预览]] | 2 注册。本地预览排除平台上的遗骸后吸附首项，主模拟生成书写代理，结束写入时重查遗骸并在代理位置立碑 | wendy_recipe_gravestone、wendy_recipe_gravestone_placer、温蒂墓碑、遗骸吸附、书写墓志铭 / active |
| [[reference/prefabs/runtime-abigail-forcefields|阿比盖尔的三种受击力场]] | 3 注册。阿比盖尔在 attacked 回调末尾按当前药剂选择吸收力场，反击检查受击时已有力场与当前药剂 | abigailforcefield、abigailforcefieldbuffed、abigailforcefieldretaliation、阿比盖尔受击护盾、不屈药剂力场、蒸馏复仇力场 / active |
| [[reference/prefabs/runtime-waxwell-shadowstriker|暗影（waxwell_shadowstriker）]] | 1 注册。查麦斯威尔的熔炉暗影依赖、初始隐藏的联网构造与主模拟事件接线，召唤与退场待活动包 | waxwell_shadowstriker、麦斯威尔熔炉暗影、熔炉暗影突袭 / active |
| [[reference/prefabs/runtime-webber-spider-minion|蜘蛛宝宝（webber_spider_minion）]] | 1 注册。查韦伯的熔炉蜘蛛宝宝依赖、单数注册／复数加载文件及联网工厂，召唤和跟随待活动包 | webber_spider_minion、蜘蛛宝宝、韦伯熔炉蜘蛛 / active |
| [[reference/prefabs/runtime-wormwood-mutants|沃姆伍德的月化伙伴与制作代理]] | 6 注册。查三种伙伴的制作扣料、延迟生成与名额复查、随从登记、寿命与变回材料 | wormwood_carrat、wormwood_fruitdragon、wormwood_lightflier、wormwood_mutantproxy_carrat、wormwood_mutantproxy_fruitdragon、wormwood_mutantproxy_lightflier、月化伙伴名额 / active |
| [[reference/prefabs/runtime-wormwood-vines|沃姆伍德的受击缠藤]] | 查亮茄盔甲向攻击者施加缠藤的门禁、定身来源、同键重施和提前解除 | wormwood_vined_debuff、亮茄盔甲定身、藤蔓定身、ms_escape_rooted / active |
| [[reference/prefabs/runtime-wurt-derivatives|沃特的临时沼泽、投泥冷却与触手预警]] | 3 注册。查投泥落地覆地与回滚、持有者冷却的存读档，以及本地触手标记的显示和清理 | wurt_swamp_terraformer、wurt_terraform_cast_debuff、wurt_tentacle_warning、沼泽地皮回滚、投泥带共享冷却、沃特触手预警 / active |
| [[reference/prefabs/runtime-wortox-soul-spawn|沃拓克斯的灵魂投射物]] | 查死亡、陷阱与排箫如何放魂，符合条件的来源如何优先接收，以及命中、未认领和魂矛如何结算 | wortox_soul_spawn、死亡掉魂、灵魂追踪、灵魂无人认领、魂矛伤害 / active |
| [[reference/prefabs/runtime-wx-bodies|WX-78 备份底盘、附身底盘与地图换身]] | 查领队绑定与认领、开箱门禁与末关复形、两种底盘的形态转换、放置预览与远程换身门禁 | wx78_backupbody、wx78_possessedbody、wx78_backupbody_globalicon、wx78_backupbody_revealableicon、wx78_backupbody_placer、地图换身 / active |
| [[reference/prefabs/runtime-wx-body-spawners|WX-78 备份底盘的暗影卷须与拟态生成器]] | 查最高 SHADOW 插槽品质启用的定时生成、密度过滤、读档重建和按范围清退 | wx78_heartveinspawner、wx78_mimicspawner、备份底盘卷须生成器、备份底盘拟态生成器 / active |
| [[reference/prefabs/runtime-wx-status-proxies|WX-78 的技能冷却、定向状态与暗影燃料效果]] | 查技能冷却按键定向、备份底盘代理何时改接收者、名额读取何时回退，以及暗影燃料满充能和撤销 | wx78_abilitycooldown、wx78_classified、wx78_shadow_fuel_debuff、WX-78 技能冷却实体、WX-78 定向状态、底盘模块状态同步、暗影燃料满充能 / active |
| [[reference/prefabs/runtime-wx-drone-markers|旋翼测绘机的全图与可揭示图标]] | 查机主全图选中、其他玩家的近／远侧标记，以及飞行直接揭图和周期任务重排的条件 | wx78_drone_scout_globalicon、wx78_drone_scout_revealableicon、旋翼测绘机地图图标、测绘机地图选中、测绘机私有揭图 / active |
| [[reference/prefabs/runtime-wagdrone-spot-marker|瓦格斯塔夫竞技场无人机装配点]] | 1 注册。永久击败前施工且没有在册无人机时布点，NPC 持一／二级装载笼用最近落点换螨地爬／黄莺 | wagdrone_spot_marker、瓦格斯塔夫无人机机位、竞技场无人机落点 / active |
| [[reference/prefabs/runtime-wagstaff-npcs|瓦格斯塔夫的颗粒状传输与月裂隙供奉]] | 6 注册。按月风暴、变异、战后、机械引路和竞技场查 NPC 创建与退场，并查启迪碎片如何经临时施工容器提交 | wagstaff_npc、wagstaff_npc_mutations、wagstaff_npc_pstboss、wagstaff_npc_wagpunk、wagstaff_npc_wagpunk_arena、enable_lunar_rift_construction_container、颗粒状传输、瓦格斯塔夫、沃格斯塔夫、启迪碎片供奉、竞技场交笼 / active |
| [[reference/prefabs/runtime-inspectacles-boxes|检查专用镜的藏物箱与高级藏物箱]] | 2 注册。查藏物箱如何定向给当前观测者、从激活转发到解题结算，以及两种箱子的抛货与配方偏向 | inspectaclesbox、inspectaclesbox2、藏物箱、高级藏物箱、检查专用镜藏物箱、勘探器具补给箱、藏物箱投影、薇诺娜解谜掉落 / active |

返回 [[index/reference/prefabs/runtime-index|运行实体、网络代理与角色附属]]。
