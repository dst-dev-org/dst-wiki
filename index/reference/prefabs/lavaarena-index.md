---
title: "熔炉"
created: "2026-11-28"
updated: "2026-11-29"
type: index
tags: [overview]
---

# 熔炉

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/lavaarena-world|熔炉世界、网络实体与选角大厅]] | 2 注册。熔炉世界与固定场地生成、世界网络装配、选角就绪与玩家出生许可 | lavaarena、lavaarena_network、熔炉预设、LavaArenaLayout、熔炉选角大厅 / active |
| [[reference/prefabs/lavaarena-wave-stages|熔炉波次阶段与熔炉传送门]] | 12 注册。阶段名、三处刷怪点与回合结果消费，实际波次、掉落和重置需活动包 | lavaarenastage_attack、lavaarenastage_endofmatch、lavaarena_spawner、熔炉传送门、熔炉波次、熔炉结算 / active |
| [[reference/prefabs/lavaarena-arena-fixtures|熔炉远古大门、看台与场地设施]] | 10 注册。远古大门与远古锚、场心、看台点阻挡、格栅与掉落标记的公共接线 | lavaarena_portal、远古大门、远古锚、熔炉场心、熔炉看台、熔炉格栅、lavaarena_lootbeacon / active |
| [[reference/prefabs/lavaarena-boar-army|熔炉战猪、大熔炉猪战士、地狱独眼巨猪与普格纳]] | 4 注册。战斗单位的公共构造、巨猪增益及镜头表现、普格纳场地放置和 HUD 报幕 | boaron、boarrior、beetletaur、lavaarena_boarlord、地狱独眼巨猪、战斗大师普格纳、熔炉报幕 / active |
| [[reference/prefabs/lavaarena-peghook|熔炉酸蚀蝎与酸液（peghook）]] | 6 注册。酸液弹体、吐出与溅落 FX 清理、父实体酸蚀通知及 HUD 消费，发射和伤害需活动包 | peghook、peghook_projectile、peghook_spitfx、peghook_hitfx、peghook_splashfx、peghook_dot、酸蚀蝎酸液 / active |
| [[reference/prefabs/lavaarena-snappers-and-turtillus|熔炉鳄鱼指挥官与坦克龟]] | 3 注册。两单位的构造与跟踪、喷吐 FX 初态及黏液弹体依赖，攻击需活动包 | snapper、turtillus、goo_spit_fx、鳄鱼指挥官、坦克龟、鳄鱼指挥官的黏液弹体依赖 / active |
| [[reference/prefabs/lavaarena-rhinobrothers|熔炉犀牛兄弟、增益与冲撞特效]] | 4 注册。两种帽型、等级脉冲和镜头、冲撞动画代理，实际增益与命中需活动包 | rhinodrill、rhinodrill2、rhinobuff、rhinobumpfx、犀牛兄弟、熔炉犀牛增益脉冲 / active |
| [[reference/prefabs/lavaarena-trails|熔炉野猪猩与外观变体（trails）]] | 3 注册。两个编号体的动态注册、盔甲与嘴部覆盖、共享显示名与解锁图标 | trails、trails1、trails2、野猪猩、熔炉野猪猩外观 / active |
| [[reference/prefabs/lavaarena-armor-and-hats|熔炉护甲与头饰]] | 20 注册。芦苇外衣、华丽盔甲与头饰的公开属性提示、起始装备及大厅预览条件，实际战斗加成需活动包 | 熔炉防具、芦苇外衣、木质护甲、华丽低语盔甲、绽放花环、熔炉出生装备 / active |
| [[reference/prefabs/lavaarena-summons|熔炉同伴与召唤物]] | 4 注册。阿比盖尔、花、伯尼与岩浆傀儡的公开工厂、角色和法术依赖及伯尼复活门禁 | lavaarena_abigail、lavaarena_abigail_flower、lavaarena_bernie、lavaarena_elemental、岩浆傀儡、伯尼复活 / active |
| [[reference/prefabs/lavaarena-battlestandards|熔炉战旗与脉冲效果]] | 6 注册。三种战旗和对应增益，公共脉冲的怪物筛选、动画与清理，实际施效需活动包 | 战旗、战旗增益、战旗脉冲、lavaarena_battlestandard_damager / active |
| [[reference/prefabs/lavaarena-blooms|熔炉治疗花丛与回血提示]] | 10 注册。花朵变体、生命魔杖依赖及回血提示登记与清理，治疗和睡眠施效需活动包 | lavaarena_healblooms、lavaarena_bloom、lavaarena_bloomhealbuff、lavaarena_bloomsleepdebuff、starthealthregen、熔炉回血花 / active |
| [[reference/prefabs/lavaarena-darts-and-bombs|熔炉吹箭、熔化吹箭与炉火晶石]] | 11 注册。比较齐射与投掷的公开提交、联网弹体和本地尾迹；实际命中与爆炸需活动后置 | blowdart_lava、blowdart_lava2、lavaarena_firebomb、熔炉吹箭、熔化吹箭、炉火晶石、齐射、炉火炸弹 / active |
| [[reference/prefabs/lavaarena-spellbooks|熔炉石化之书、召唤之书与石化碎屑]] | 7 注册。对照两书的预瞄、读书动作和石化碎屑的两层清理；实际石化和召唤需活动后置 | book_fossil、book_elemental、lavaarena_fossilizing、石化之书、召唤之书、石化碎屑、召唤岩浆魔像 / active |
| [[reference/prefabs/lavaarena-staffs-and-projectiles|熔炉生命魔杖、地狱魔杖与弹体]] | 12 注册。两杖的公共施法门禁和火球、生命花、黏液的尾迹入口；另列生存冰火弹体的实际命中与移除 | healingstaff、fireballstaff、fireball_projectile、gooball_projectile、gooball_hit_fx、ice_projectile、fire_projectile、生命魔杖、地狱魔杖、熔炉黏液弹体 / active |
| [[reference/prefabs/lavaarena-lifts-and-meteors|熔炉地刺与流星表现]] | 9 注册。地刺预警与动画变体、流星溅射和地面投影；攻击、生成和清理需活动后置 | lavaarena_groundlift、lavaarena_groundliftwarning、lavaarena_meteor、熔炉地刺、流星溅射、流星地面投影 / active |
| [[reference/prefabs/lavaarena-melee-weapons|熔炉锻锤、铁匠的刀刃、暴怒的露西与双矛]] | 10 注册。跃击、超级跳、突刺、格挡和投掷的公共动作门禁与清理，实际攻击参数需活动后置 | hammer_mjolnir、lavaarena_heavyblade、lavaarena_lucy、spear_gungnir、spear_lance、锻锤、铁匠的刀刃、暴怒的露西、尖齿矛、螺旋矛 / active |

返回 [[index/reference/prefabs/special-events-index|活动与特殊模式]]。
