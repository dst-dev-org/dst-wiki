---
title: "容器、图纸与室内摆件（暂行索引）"
created: "2026-11-16"
updated: 2026-12-20
type: index
tags: [overview]
---

# 容器、图纸与室内摆件（暂行索引）

物品容器与组件承载（战斗号子罐、野餐盒、极地熊獾桶、钓具箱、弹药袋与弹弓部件）、学习／配方／图纸（蓝图与建造计划、烹饪指南与食谱卡、地图卷轴、雕塑草图与钓具广告、研究笔记）、可收放室内摆件与音频设备（餐桌花瓶、餐桌灯、空画框与展示摆件、留声机与唱片、B.U.D.D.Y.）。这 22 个宿主文件对应的知识页也附记相关皮肤与蓝图变体：`tacklecontainer` 的 shell／shiny、`decor_*` 的 6 套皮肤、`decor_phonograph_*` 的 6 个 phonograph 皮肤、`record` 的 4 首具名曲目皮肤均随主注册说明，不另计页。`beargerfur_sack_frost_fx` 归既有 [[reference/prefabs/beargerfur_sack_frost_fx|FX 页]]；`carnivaldecor_lamp`（盛夏夜灯）、`stash_map`（海盗地图）、`scrapbook_page`（丢失的图鉴页面）、`slingshot-ammo`（弹弓弹药族）是另一注册、只互链。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/character-containers|战斗号子罐与野餐盒（battlesong_container、elixir_container）]] | 两只角色专属随身容器：8 格号子罐（按 battlesong 过滤）与 9 格野餐盒（按 ghostlyelixir／ghostflower 过滤）；制作走 builder_skill、开启走 restrictedtag＋技能标签双门禁；燃烧走 DropEverything | 战斗号子罐、野餐盒、角色专属容器、号子收纳、灵药收纳 / active |
| [[reference/prefabs/beargerfur-sack|极地熊獾桶（beargerfur_sack）]] | 熊皮配方换来的 6 格随身桶：只收熟食、桶内 preserver 容器基础倍率 0.05；环境 <0、带 frozen 且未开 frozenfiremult 时与 0 取小，本桶停腐；酸雨附加扣减只在无 owner（落地）分支，桶内不参与；地面态开桶在动画末尾生成跟随 ground 的霜气，只要桶还有直接持有者（背包／箱子）开桶就不生霜；portablestorage 打开链写在本页。两款皮肤，开关桶切换库存图 | 极地熊獾桶、熊獾桶、熊皮桶、保鲜桶、开桶霜气 / active |
| [[reference/prefabs/tackle-containers|钓具箱与超级钓具箱（tacklecontainer、supertacklecontainer）]] | 同一工厂的 6 格与 15 格海钓收纳箱：只收 oceanfishing_bobber／oceanfishing_lure，隐士蟹商店兑换；两箱各有贝壳、珠光皮肤注册，挂对应基础箱，开箱库存图加 `_open` | 钓具箱、超级钓具箱、贝壳钓具箱、珠光钓具箱、浮标收纳、假饵收纳 / active |
| [[reference/prefabs/slingshot-accessories|弹药袋与弹弓部件（slingshotammo_container、slingshotparts）]] | 6 格弹药袋（slingshotammo 过滤、技能标签开门）与 11 件皮筋／框／手柄（三槽改装、框换弹弓注册名）；两条科技配方另生蓝图 | 弹药袋、弹弓皮筋、弹弓框、弹弓手柄、弹弓改装件 / active |
| [[reference/prefabs/blueprints|蓝图与建造计划（blueprint 等 364 注册：1 通用＋343 配方＋11 页签＋9 牛年，本族后缀 363）]] | 通用图纸生成时抽一张配方（未知池→回退池→unknown 三种结果）、具体图纸固定一张、等级 ≥10 产稀有版；读后写 builder.recipes，角色有 sanity 时 +15 理智并自毁，不写科技树；清单第 364 个后缀 junk_pile_blueprint 归垃圾堆 FX；建造计划、部署套件与地皮发放器另计 | 蓝图、稀有蓝图、建造计划、月石传送门、牛年礼服款式、地皮蓝图 / active |
| [[reference/prefabs/cookbook-and-recipe-cards|烹饪指南与食谱卡（cookbook、cookingrecipecard）]] | 指南读开客户端菜谱界面、不消耗、不可擦；食谱卡默认随机生成、字段可由 SetRecipe／OnLoad 重设（local 非公开）、可擦成莎纸；两件燃料差异 | 烹饪指南、食谱卡、菜谱、配料 / active |
| [[reference/prefabs/mapscroll|地图卷轴与漩涡地图（mapscroll、mapscroll_tricker、mapscroll_sharkboi、mapscroll_crabking、mapscroll_pirate）]] | 普通卷轴制作时尝试记图，同会话成功合并后自毁；伪装卷轴参与珍珠任务。完全无人岛地图只伪装显示层（检视名＋库存图标），真实 prefab 名不变、珍珠与瓦格斯塔夫准入仍读它；三种漩涡卷轴经 MakeWhirlpoolScroll 转换后改用 mapspotrevealer，按 whirlpoolscroll 标记读档并揭示启用的 oceanwhirlbigportal | 地图卷轴、完全无人岛地图、漩涡地图、危险巨型漩涡地图、mapscroll_sharkboi、mapscroll_crabking、mapscroll_pirate、制图、珍珠 / active |
| [[reference/prefabs/sketches|雕塑草图与钓具广告（sketch 50 张、tacklesketch 12 张）]] | 雕塑草图记在接收的陶轮上，选用已收录的陶轮并满足材料门槛可造相应塑像。另有 13 条制作草图本体的配方。广告用 teacher 直接写玩家配方。两族不堆叠、不可燃、可擦 | 雕塑草图、钓具广告、陶轮、雕塑台、浮漂、假饵 / active |
| [[reference/prefabs/chesspiece-sculptures|基础棋子雕塑与共享雕刻工厂（chesspiece）]] | 八款重物雕塑，陶轮台面原料决定大理石、石砖或月亮碎片成品。中转器按回调时的原型机结算。主教、骑士和战车的非月亮碎片成品可挣扎并在锤碎时活化。 | 主教雕塑、骑士雕塑、战车雕塑、卒子雕塑、女王雕塑、国王雕塑、泡泡烟斗雕塑、丰饶角雕塑、陶轮成品、雕塑材质、雕塑月相活化、`chesspiece_bishop_builder`、`chesspiece_bishop_marble` / active |
| [[reference/prefabs/chesspiece-event-sculptures|动物、节庆与装饰棋型（chesspiece）]] | 13 款可搬运雕塑。锚草图走二级航海科技，月蛾与“月亮” 草图走三级天体科技，其余十张在八座已供奉的专属神龛用幸运金块制作。草图须交给要使用的陶轮，才能开启对应雕刻配方。 | 锚雕塑、皮弗娄牛雕塑、月蛾雕塑、胡萝卜鼠雕塑、浣猫雕塑、猎犬雕塑、座狼雕塑、小浣猫雕塑、兔人雕塑、“月亮” 雕塑、起点塔雕塑、镀金骑士雕塑、镀金洞穴蠕虫雕塑、新年雕塑、神龛兑换雕塑草图 / active |
| [[reference/prefabs/chesspiece-boss-sculptures|巨兽雕塑与变异款（chesspiece）]] | 17 款重物雕塑，含装甲熊獾、晶体独眼巨鹿和附身座狼。草图按对应宿主的死亡结算、双子魔眼协调器补表或大霜鲨投降后首笔 2 件档奖励取得。交图后按陶轮台面材料选大理石、石砖或月亮碎片。 | 巨兽雕塑、Boss 雕塑、变异巨兽雕塑、装甲熊獾雕塑、晶体独眼巨鹿雕塑、附身座狼雕塑、双子魔眼雕塑草图、大霜鲨雕塑草图 / active |
| [[reference/prefabs/chesspiece-late-game-sculptures|洞穴、裂隙与后期首领造型雕塑（13 款，65 注册）]] | 查 13 款草图的实际掉落者、结算阶段和陶轮门槛。枯萎猎犬蝙蝠走完整死亡表才给草图，远古戍卫塔走试炼最后一座在册守卫的追加掉落，暗影憎恶在第二批结算。 | 枯萎猎犬蝙蝠雕塑、藏影女王雕塑、梦魇疯猪雕塑、拾荒疯猪雕塑、天体英雄雕塑、枯萎岩石大师雕塑、暗影憎恶雕塑、远古织影者雕塑、远古戍卫塔雕塑、天体后裔雕塑、战争瓦器人雕塑、巨大洞穴蠕虫雕塑、枯萎洞穴巨虫雕塑、后期首领雕塑草图来源 / active |
| [[reference/prefabs/scrapbook-notes|研究笔记（wagstaff_*_note 六注册）]] | 先尝试标记（不需 HUD，按条目与角色键），HUD 只决定开界面与选中；回执 true 不代表已记入；不消耗、可反复读；本 build 仅 wagstaff_mutations_note 有生成点 | 研究笔记、图鉴笔记、瓦格斯塔夫 / active |
| [[reference/prefabs/decor-tableware|餐桌花瓶与餐桌灯（decor_flowervase、decor_lamp）]] | 各含 6 皮肤：一只插花被消耗、花瓶保留（燃尽灰烬有花陆地 2／海洋 1，无花陆地 1／海洋 0），一只 CAVE 燃料、容量约 468 秒、有燃料且不在库存时自动亮；蓝图纸生成条件三页共用 | 餐桌花瓶、餐桌灯、插花、CAVE 燃料、餐桌摆件 / active |
| [[reference/prefabs/decor-art-objects|空画框与展示摆件（decor_pictureframe、decor_centerpiece、decor_portraitframe）]] | 空画框是原版 3 处 drawable 宿主之一，图样存读、点火锁绘制；中央摆件（艺术？）与画像（愉快画像）由同一工厂出两件；三族各 6 皮肤 | 空画框、相框、装裱的画、艺术？、愉快画像、中央摆件、展示摆件 / active |
| [[reference/prefabs/phonograph-and-records|留声机与唱片（phonograph、record）]] | 实际起播后 64 秒自动关停（定时上限；音频事件长度与是否循环未核）、每秒对 8 格内作物照护；5 首具名曲目是 record 皮肤、7 个本体皮肤；锤 1 下返配方材料 | 留声机、唱片、惊悚森林、D.R.风格、E.F.S.、万圣夜、播放音乐、姜饼留声机、decor_phonograph_advent、冬季盛宴唱片、record_advent / active |
| [[reference/prefabs/w-radio|B.U.D.D.Y. 收音机（w_radio）]] | 不设默认 build，必须选中 w_radio_basic 皮肤才可造（TECH.LOST 皮肤解锁、nounlock 故无蓝图）；以 loop 通道播放（是否循环取决于音频事件，未核）＋作物照护；锤 3 下返配方材料 | B.U.D.D.Y.、收音机、w_radio、废料、loop 播放 / active |
| [[reference/prefabs/giftsurprise|冬季惊喜礼物的机关载体（giftsurprise）]] | 冬宴季冬树将一件已配置机关与垫项写入礼物记录。拆包时机关替换为生物，垫项在掉落回调中删除 | 冬季惊喜礼物、礼物机关、礼物藏猎犬、冬宴季抖动礼物 / active |

返回 [[index/reference/prefabs/index|Prefab 索引]]。
