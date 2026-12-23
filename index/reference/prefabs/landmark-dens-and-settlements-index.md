---
title: "踪迹、巢穴与聚落"
created: "2026-11-21"
updated: "2026-12-20"
type: index
tags: [overview]
---

# 踪迹、巢穴与聚落

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/animal-tracking|动物足迹与可疑的土堆]] | 调查匹配的土堆并找到可走方向时，显出指向下一堆或末端猎物的足迹。狩猎随机 6–12 个调查节点，可受远离、雨湿超时或找不到方向中断。末端可遇考拉象、座狼、钢羊等 | 动物足迹、可疑的土堆、调查土堆、动物追踪、狩猎足迹、足迹被冲走、土堆找猎物、animal_track、dirtpile / active |
| [[reference/prefabs/houndbone|犬骨（houndbone）]] | 犬骨有 1 点锤击工作量，敲碎固定掉一个骨头碎片。只有第三种外观额外掷犬牙，基础概率 50%，可受工作者运气修正 | 犬骨、犬骨怎么敲、犬骨掉落、犬骨掉犬牙、锤犬骨、houndbone / active |
| [[reference/prefabs/ground-burrows|兔洞、鼹鼠丘与裸鼹蝠丘]] | 兔洞春雨后切换塌陷模式，挖除后的世界再生计时默认仅在夏季推进。鼹鼠丘可入库，挖除抛出洞内鼹鼠和丘库存。裸鼹蝠丘用来打盹，挖除加权掉两件并惊动邻近蝙蝠 | 兔洞、鼹鼠丘、裸鼹蝠丘、兔洞塌陷、兔洞再生、挖鼹鼠丘、挖裸鼹蝠丘、rabbithole、molehill、molebathill / active |
| [[reference/prefabs/walrus-camp|海象营地（walrus_camp）]] | 冬季占用时依日出、休眠或近营地交战检查补队。海象与小海象分别计刷新，两只寒冰猎犬共计，计时完成后仍需下一次触发。退季时可能等成员离场或休眠才恢复空址 | 海象营地、海象雪屋、海象营地刷新、海象营地冰猎犬、海象营地冬季、walrus_camp / active |
| [[reference/prefabs/bat-caves|蝙蝠洞与巨蝠洞（batcave、batbosscave）]] | 蝙蝠洞满巢才响应玩家靠近。巨蝠洞巢内有蝠就可近身或补员后尝试放出，也供腐化与酸雨蝠群调用 | 蝙蝠洞、巨蝠洞、蝙蝠洞放出、巨蝠洞怎么刷、巨蝠洞腐化、猎犬蝙蝠刷新、batcave、batbosscave / active |
| [[reference/prefabs/otterden|水獭掠夺者窝点（otterden）]] | 草筏生成窝点，归巢或非冬季休眠攒藏品。翻找先尝试放水獭，再取一件。死亡先掉可掉的藏品，直接烧尽移除留窝藏品。当前平台存在、有生命组件且未死亡时，才在原处生成拆毁态 | 水獭掠夺者窝点、拆毁的水獭掠夺者窝点、水獭窝搜索、水獭窝掉落、水獭窝惊动水獭、otterden、otterden_dead / active |
| [[reference/prefabs/spiderhole-rock|蛛网岩的巢穴与裸岩（spiderhole、spiderhole_rock）]] | 活蛛网岩有巢居蜘蛛，可由踩网、采掘或口哨尝试放出。活巢采尽换同名裸岩，裸岩再挖才结算化石等掉落 | 蛛网岩、蛛网岩裸岩、洞穴蛛网岩、蛛网岩挖掘、蛛网岩蜘蛛口哨、蛛网岩化石、spiderhole、spiderhole_rock / active |
| [[reference/prefabs/bee-queen-hive|巨大蜂窝与小块蜂蜜]] | 活玩家锤击，默认工作余量低于 12 时可随运气引出蜂王，未引出才掷蜂蜜或蜂巢。蜂王移除时，仍关联且无其他蜂王或蜂窝占用的基座按击杀标记排长再生或短恢复 | 巨大蜂窝、小块蜂蜜、有些巨大蜂窝、蜂王巢、蜂王怎么召唤、巨大蜂窝掉落、蜂王巢再生、beequeenhivegrown、beequeenhive / active |
| [[reference/prefabs/moose-egg|麋鹿鹅蛋与空巢（mooseegg）]] | 查地图筑巢点的春季抽选、靠近和等候到期两路生成，以及蛋的锤击、孵化和空巢 | 麋鹿鹅蛋、麋鹿鹅巢、麋鹿鹅蛋怎么孵化、麋鹿鹅蛋锤击、麋鹿鹅蛋电击、麋鹿鹅蛋多久孵化、mooseegg、麋鹿鹅筑巢点、moose_nesting_ground / active |
| [[reference/prefabs/oceanvine-cocoon|海黾巢穴（oceanvine_cocoon）]] | 采苔藓藤条、合格撞大树干或打击未死活巢可惊动海黾。杀活巢掉蛛丝和树枝并尝试通知大树干补巢，烧尽换壳后另打才掉灰烬和木炭 | 海黾巢穴、海上蛛茧、烧焦的海黾巢穴、海黾巢穴刷新、海黾巢穴掉落、采藤惊动海黾、oceanvine_cocoon、oceanvine_cocoon_burnt / active |
| [[reference/prefabs/hedgehound-bush|蔷薇与蔷薇狼（hedgehound_bush）]] | 闲置蔷薇可采或打醒并连动邻株。有物品栏时成功主动采摘可获得花瓣，有战斗组件且未抗刺时触发刺伤判定。舞台蔷薇可自发变狼，雕像蔷薇留在待机。所挂奖励随相应蔷薇狼死亡掉落 | 蔷薇、蔷薇灌木、蔷薇怎么摘、蔷薇狼唤醒、蔷薇舞台奖励、蔷薇狼奖励掉落、hedgehound_bush / active |
| [[reference/prefabs/mermthrone|皇家地毯与皇家手工套装]] | 沼泽工地有放置预览和失败提示，交齐材料后换成皇家地毯并登记。候选鱼人吃够食物、在地毯处且无并发变身才可选王，主王座禁锤并撤可燃组件 | 皇家地毯、皇家手工套装、鱼人王座、皇家地毯怎么建、鱼人选王、鱼人王座候选、鱼人王座拆除、mermthrone、mermthrone_construction、mermthrone_construction_placer / active |
| [[reference/prefabs/pigking|猪王（pigking）]] | 睡眠和小游戏激活期间停交易。普通受礼按金价值或万圣物品分支抛奖励，金腰带另走入夜时间、场地和危险门禁 | 猪王、猪王受礼、猪王换金、猪王不收礼、猪王睡觉、猪王金腰带、pigking / active |
| [[reference/prefabs/salt-licks|舔盐块与美味舔盐块]] | 两款各用配方预览，实际设施完工后通知附近动物。五类动物到期才按自身扣点，上限 240／480 点，耗尽留置，美味款用盐晶修复 | 舔盐块、美味舔盐块、盐舔块、舔盐块驯化、舔盐块用多久、美味舔盐块修复、saltlick、saltlick_improved、saltlick_placer、saltlick_improved_placer / active |
| [[reference/prefabs/hermitcrab|寄居蟹隐士与珍珠（hermitcrab）]] | 任务好感共用，8级起显示珍珠。好感奖励开放商店，10级且第三次修屋完成后，才可在好感奖励结算时单独赠送珍珠。移居须在收图阶段交能显示目标岛地皮的指定地图。五级房屋更换珍珠的 5 项底皮 | 寄居蟹隐士、珍珠、隐士好感、隐士贸易、隐士重鱼、珍珠怎么移居、hermitcrab / active |
| [[reference/prefabs/monkeyqueen|月亮码头女王（monkeyqueen）]] | 收带 monkeyqueenbribe 标签的礼物，优先除咒并可开启通行宽限。其余玩家交三种指定料理得漩涡地图，其他礼物换蓝图 | 月亮码头女王、猴女王、女王香蕉换蓝图、月亮码头女王去诅咒、女王通行宽限、monkeyqueen / active |

返回 [[index/reference/prefabs/landmark-index|地标与世界物件]]。
