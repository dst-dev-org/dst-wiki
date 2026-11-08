---
title: "读物、角色道具与便携设备（暂行索引）"
created: "2026-11-16"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 读物、角色道具与便携设备（暂行索引）

读物与卡牌（书 18 个注册分三页、战歌 10 个注册、牌堆与单牌）、伙伴与角色专用道具（阿比盖尔之花、气球堆、猫玩具、沃尔夫冈哨子、灵魂罐）、便携设备（五件可收放套件各含本体与 `_item`、漂浮灯笼、弹簧秤）。15 个宿主文件实际返回 78 个注册：47 个物品／建筑形态（书 18、战歌 10、卡牌 2、角色道具 5、便携 10、漂浮灯笼 1、弹簧秤 1）、1 个施法实体（`book_horticulture_spell`）、7 个战歌 buff、5 个放置器（`portable*_item_placer`）、18 个 FX（12 个书层 FX、阿比盖尔 5、漂浮灯笼附属光源 1）。书层与阿比盖尔 FX 的主要归属在既有 FX 页，漂浮灯笼附属光源归 wormlight，气球成品的爆裂、手持与外观共用函数见 [[reference/prefabs/role-tools#气球与共享回调|气球与共享回调]]。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/books-creature-and-web|触手、鸟、蜂、蛛网与鱼书（book_tentacles～book_fish）]] | 五本召怪／控场书＋书族共享主章节：`MakeBook` 工厂、READ／book_peruse 阅读链（正式阅读第 50 帧执行、翻阅第 98 帧；成功才扣次数）、物品属性（MED_FUEL 45／烧毁 15 秒）；触手 3 根、鸟最多 30 只（洞穴无 `birdspawner` 必失败）、守卫蜂 2 只（以读书时坐标 16 格内第一个蜂王为准，命中则归蜂王）、蛛网半径 6／0.25 倍速／1/4 天、鱼群 3 群；Wurt 走翻阅、Maxwell 正式阅读 ×2.5。蛛网书皮肤，书籍换肤与阅读、翻阅持书外观 | 触手书、鸟书、蜂书、蛛网书、鱼书、技能书、读书 / active |
| [[reference/prefabs/books-weather-and-light|天气、光与温度书八件]] | 八本世界事件型书：17 次雷击请求（落点与结果由天气组件处理；洞穴无 `weather` 必失败）、30 格催眠（候选为空才失败，全部被跳过仍扣次）、灭火并补火笔（阴燃算 0.5、上限 10）、把 16 格玩家与背包物品控到 35 度并解冻（`frozen` 是冰制物标签，不代表受冻）、两档光源（3 次／240 秒 vs 5 次／960 秒；地表读只有光源、不地震）、按读取前状态请求开关降雨（事件只改湿度、类型后续更新）并浇满农田、非洞穴非满月时强行满月；多数失败不扣次数。硫磺、睡眠与控温书皮肤 | 硫磺书、睡前故事、火书、控温书、光书、升级光书、雨书、月亮书 / active |
| [[reference/prefabs/books-farming-and-research|农业、造林与研究书]] | 五本成长／研究书：30 格内三套目标筛选（园艺两版认 plant／lichen／oceanvine／mushroom_farm／kelp 并排除树与 leif 等，造林认 leif／silviculture／tree／winter_tree 并排除 ancienttree 等，gardening 收 cant 外全体）、细筛后有人选即阅读成功且 10／15 只是成功推进上限（全没长成也扣次）、基础园艺 5 次 vs 扩展 3 次且扩展带 tending＋6 倍养分、树精被催眠 1000 秒、研究书 +2 三系临时科技只在依赖临时科技制作时消耗；扩展版读档丢 `maximize`；施法实体 `book_horticulture_spell` 随园艺书。造林与研究书皮肤 | 应用园艺学、园艺学简编版、扩展版园艺、应用造林学、万物百科、园艺施法实体 / active |
| [[reference/prefabs/battlesongs|薇格弗德战歌（battlesong 十注册）]] | 十首战歌的歌纸与隐身 buff：歌纸注册名取 `song_defs` 键、`NAME`＝键+`_buff`；七首常驻歌靠 0.5 秒重施加维持、计数归零才播退场，停唱约 2 秒掉层；三首立即歌不建 buff；非 INSTANT 全局上限 7 首；PVP 不纳入其他玩家；仍包含歌手自身的随从与库存 leader 物品的随从 | 战歌、战歌纸、歌纸、battlesong、battlesong_*_buff、战歌 buff、灵感槽位、battlesong_count、立即战歌 / active |
| [[reference/prefabs/deck-of-cards|牌堆与扑克牌（deck_of_cards、playing_card）]] | 牌堆与单张扑克牌：共用 bank／build 与牌面图集，抽牌／合牌／翻面走动作；撒牌不复原牌面；首击起 5.5 秒内打满 10 下改走撒牌、至少留 1 张，后续命中不重置计时；health 9999+10 与 0.1 秒再生使其打不死；唯一生成点是两张散牌合堆，空堆 0 秒自动补 1 张 | 牌堆、扑克牌、卡牌、deck_of_cards、playing_card、抽牌、发牌、撒牌、balatro / active |
| [[reference/prefabs/abigail-flower|阿比盖尔之花（abigail_flower）]] | 温蒂召唤道具：物品只提供标签与幽灵指令法术书，召唤／收回与改变行为经持有者 `ghostlybond`；逃跑／惊吓／两条选地指令由幽灵事件链执行；花不被消耗、无耐久；地面按附近玩家纽带等级换外观；兼作幽灵药剂宿主。皮肤与同套幽灵外观对应 | 阿比盖尔之花、温蒂的花、召唤阿比盖尔、幽灵指令花 / active |
| [[reference/prefabs/balloons-empty|气球堆（balloons_empty）]] | 维斯气球堆：4 个水球做成；作为数量 0 的工具材料参与五条气球配方（仍需带在身上、不扣减）。制作完成时（入包或背包满落地都算）在成品位置炸出水花并沾湿建造者；落到世界（含漂浮）才开始、入容器即停 3 天老化（到期掉 2 血囊后消散）；可作祟吹气球、落水漂浮；无 health／combat，无「引爆」实现 | 一堆气球、气球堆、空气球、气球束 / active |
| [[reference/prefabs/cattoy-mouse|发条鼠玩具（cattoy_mouse）]] | 浣猫献礼猫玩具：被逗玩后原地乱窜约 2 秒并叫，小猫狸短时跟随；无 `cattoyairborne` 标签，猫脑只给地面动作；可作少量燃料、可点燃传播、落水沉底；配方走 CATCOONOFFERING_THREE | 发条鼠玩具、发条老鼠、猫玩具、浣猫玩具 / active |
| [[reference/prefabs/wolfgang-whistle|训练哨（wolfgang_whistle）]] | 沃尔夫冈技能哨子：PLAY 演奏，仅 `wolfgang_coach` 标签＋普通力量形态切换鼓舞开关；瘦弱／强壮只给提示台词，非教练使用者只有 TWEET 文案；作祟只弹起不点火 | 训练哨、教练哨、沃尔夫冈哨子、鼓舞哨 / active |
| [[reference/prefabs/wortox-souljar|灵魂罐（wortox_souljar）]] | 沃拓克斯单格灵魂容器：只收 `soul` 且无 `nosouljar` 的魂（罐不能进普通箱与背包溢出栏）；容量按内容堆叠上限求和、`finiteuses` 仅作填充显示；无技能者携带或落地每 30 秒漏 1 枚（首漏 15–30 秒，只漏 prefab `wortox_soul`）；开罐需 `wortox_souljar_1`；通过容器限制／角色权限／INUSE 等前置门禁后，才尝试结算未完成的灵魂跳（`TryToPortalHop` 复查原版魂数，少于 1 即失败、未必结清）；之后的入槽或 GiveItem 失败不回滚，锤碎不返还罐 | 灵魂罐、魂罐、灵魂瓶、灵魂容器 / active |
| [[reference/prefabs/portable-cookpot|便携烹饪锅（portablecookpot）]] | Warly 4 格便携锅、烹饪倍率 0.8，承载「便携结构公共工厂」（本体与 `_item` 互转、部署／收回／拆解门禁、燃烧与掉落、存读档）；收起先 Harvest 成品再 DropEverything；烧毁时按状态先掉出材料或产物（空闲只留 1 灰）。四款皮肤各有建筑和物品态，含皮肤互转链 | 便携烹饪锅、便携锅、portablecookpot、拆解门禁、便携结构公共工厂 / active |
| [[reference/prefabs/portable-blender|便携研磨器（portableblender）]] | Warly 便携食品加工站，提供 FOODPROCESSING 一级，靠制作站出调味料；部署／原型机／配方三层角色门禁互相独立；无容器，不是投料等待的料理机。四款皮肤各有建筑和物品态 | 便携研磨器、研磨机、便携搅拌机、portableblender、食品加工站、professionalchef / active |
| [[reference/prefabs/portable-spicer|便携香料站（portablespicer）]] | 2 个专用格（未调味熟食＋香料，排除 wetgoop），`keepspoilage=true`（只对可腐成品、平均只统计可腐原料）、未设烹饪倍率（沿用默认 1）；调味中拒绝右键拆解、收起不带走成品。四款皮肤各有建筑和物品态 | 便携香料站、便携香料台、portablespicer、调味、spicedfoods / active |
| [[reference/prefabs/portable-firepit|便携营火（portablefirepit）]] | Walter 3 段燃料火源（fueled＋cooker），燃料百分比随包携带、部署 13 帧后补入，满段后低段收起掉木炭；无焦架分支、燃烧中可收回；本体无 NAMES 键、显示名走 `PORTABLEFIREPIT_ITEM` | 便携营火、便携火坑、portablefirepit、燃料、木炭 / active |
| [[reference/prefabs/portable-tent|宿营帐篷（portabletent）]] | Walter 10 次耐久睡袋，睡醒才扣次、耗尽播销毁动画、`animover` 后移除不返还帐篷卷；收起走异步 `ReplacePrefab` 并搬剩余次数；部署不限角色；烧毁不生成灰、走 `collapse_big` | 宿营帐篷、帐篷卷、便携帐篷、portabletent、ReplacePrefab、耐久 / active |
| [[reference/prefabs/mini-boat-lantern|漂浮灯笼（miniboatlantern）]] | 海面漂移照明物：放下即亮、入袋即灭；MAGIC 燃料不可补、不能开关；有燃料且在开阔海面时以 home 为圆心 6 单位内漂移；自燃倒计时 1,296–2,870 秒先于 2,880 秒燃料到期，1.7 秒烧毁（陆地成灰）后消失，灭火同样销毁；附属光源计注册、不计物品形态，参数与清理边界见 wormlight | miniboatlantern、漂浮灯笼、Floating Lantern、船用微灯、海上漂灯 / active |
| [[reference/prefabs/pocket-scale|弹簧秤（pocket_scale）]] | 一次性称重工具：科学机器配方、100 次耐久；`WEIGH_ITEM` 称同持有者的 `weighable_fish` 物品，玩家 SG 第 30 帧按重量与比例（≥0.8 重物台词）播报；重量为 nil 不扣耐久、归零即删；只报重量与比较，不生成重量 | pocket_scale、弹簧秤、便携秤、称重工具、Pocket Scale / active |
| [[reference/prefabs/waxwelljournal|暗影秘典（waxwelljournal）]] | 麦斯威尔默认物品。库存法术轮盘受 shadowmagic、归属和燃料限制，四项法术扣基准容量 5%，用噩梦燃料补；召唤另查最大理智惩罚 | 暗影秘典、麦斯威尔法术书、暗影仆人、暗影角斗士、暗影陷阱、暗影囚牢 / active |

返回 [[index/reference/prefabs/index|Prefab 索引]]。各页为源码审阅，未运行游戏。
