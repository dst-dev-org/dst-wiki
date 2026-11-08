---
title: "货币、收藏与装饰（暂行索引）"
created: "2026-11-14"
updated: 2026-12-12
type: index
tags: [overview]
---

# 货币、收藏与装饰（暂行索引）

奇珍杂件家族与交易赏金、节庆活动货币、万圣夜与冬宴装饰两族、牛年玩偶链、图鉴与任务道具、隐士居所装饰。special 变体随图鉴页正文承载、风铃 FX 归既有 FX 页，lost_toy_N 是奇珍杂件页辨别的另一族（宿主 lost_toys.lua），17 个宿主共返回 156 个注册（155 个归 14 页、1 个风铃 FX 归既有 FX 页）、无 placer 返回。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/trinkets|奇珍杂件（trinket_1–46）]] | 单工厂循环家族：金价/贡值全表（猪王按金价每点吐 1 枚金块、贡值＝ceil(金价/3)）、trinket_1 弹弓弹药/8 浮标/17 勺饵、`bait` 走陷阱诱饵接口（鼹鼠自动选饵还要 `bait` 组件＋`molebait` 标签）；32–46 号的三个产出点门禁分别在活动撒点、`PickRandomTrinket` 池筛选与落叶堆生成端（整堆选档；已生成且可扫的堆活动外仍按表产出；落叶堆掉落只走清扫/烧毁）；坟墓/风滚草/漂浮物/垃圾堆/遗迹祭坛等九路获取 | 杂件、奇珍、trinket、坟掉落、万圣杂件 / active |
| [[reference/prefabs/antliontrinket|沙滩玩具（antliontrinket）]] | 低金价高贡值（贡值 9，位列全游戏第三，仅次于 vault 守卫件 18 与热石 12）：上贡蚁狮换传送门/蚁狮帽蓝图特判；蚁狮掉落池每次 1/9、整次 17/81＋湿袋获取；三条接线都不命中（无 `bait` 组件、无 `oceanfishingtackle`；鼹鼠自动选饵还要 `IsMoleBait`） | 沙滩玩具、蚁狮贡品（旧称）、antliontrinket / active |
| [[reference/prefabs/cotl-trinket|红眼冠（cotl_trinket）]] | 羔羊教团联动常驻杂件（非活动门禁）：金价 8、贡值 6 为直设（不走杂件族 ceil 折算），绿洲钓鱼湿袋可得，上贡换 COTL 三蓝图 | 红眼冠、COTL、羔羊教团联动 / active |
| [[reference/prefabs/horseshoe|幸运马蹄铁（horseshoe）]] | 发条骑士之年幸运值物品：活动 ×3 在物品层每件值、再乘堆叠后按源加法合计（5+5 与 10 同量），渐近 ×3 达不到；镀金骑士必掉 | 幸运马蹄铁、马蹄铁、幸运值、YOTH / active |
| [[reference/prefabs/pig-currency|猪王货币（pig_coin、pig_token）]] | tradable 换金主章节：金腰带开掷金小游戏（非猪年奖品＝每场固定总量、YOTP 按玩家数发包）、猪鼻铸币召出一名精英猪斗士并扣一枚；goldvalue/rocktribute 双口径对照 | 猪鼻铸币、金腰带、猪币、掷金小游戏 / active |
| [[reference/prefabs/carnival-tokens|鸦年华代币与奖票（carnival_gametoken、carnival_prizeticket）]] | 活动货币流向主章节：代币是小游戏入场费（新增货源＝良羽鸦 plaza 档商店条件这一路，另有 DIY 球场已付代币返还与小乌鸦投喂奖励，两条回调本身无活动门禁）；奖票按得分结算、奖品摊位 12-48 张兑换 | 鸦年华代币、奖票、嘉年华（旧称）、活动货币 / active |
| [[reference/prefabs/halloween-ornaments|万圣夜装饰（halloween_ornament_1..10）]] | 默认未开启万圣夜。十件装饰球：塞进万圣夜完全正常的树 3 格容器即挂树（容器可开性按实体构造/读档重建时的活动状态判定，与装饰是否保存无关）、糖果袋可收纳；六渠道门禁分散——撒点与落叶堆在生成端、坟/风滚草/漂浮物在各自回调内现判、三种变体怪在活动期初始化形态时加基础概率 10% 的专属 `chanceloot` 条目（同一实体死亡不重验，活动外读档不恢复）；留存落叶堆扫取不重验节日、treat 档按权重装饰约 11.11% | 万圣夜装饰、万圣夜挂饰（旧称）、糖果袋收纳 / active |
| [[reference/prefabs/winter-ornaments|冬宴挂饰（winter_ornaments.lua 70 注册）]] | 全族进冬季盛宴树 8 格容器（同标签收风铃）；灯饰是 160 天耐久的闪烁电池；Boss 挂饰按活动掉落表发放 | 冬宴挂饰、圣诞小玩意、圣诞灯、华丽的装饰、感伤装饰 / active |
| [[reference/prefabs/yotb-dolls|皮弗娄牛玩偶与款式碎片（9 玩偶＋3 碎片）]] | 牛年两条链：金块神龛换碎片、三碎片缝蓝图解锁皮肤＋附送玩偶，玩偶给裁判席鉴定，按玩偶固定 `category` 选出点评档位、三段台词各从该档列表随机取一条（主题档位固定，非下场比赛预告） | 皮弗娄牛玩偶、款式碎片、yotb_beefalo_doll、牛年神龛 / active |
| [[reference/prefabs/scrapbook-page|丢失的图鉴页面（scrapbook_page、special）]] | 读后最多抽 3~4 条未见条目、有几条符合类别就教几条（0 条提示并保留、1~2 条仍扣一页），远程客户端学习；五路获取；special 变体本 build 不可获得 | 图鉴页、采集册、scrapbook、教学物品 / active |
| [[reference/prefabs/stash-map|海盗地图（stash_map）]] | 海盗船长持有的一次性 READ 地图：向 piratespawner 当前藏身处推图钉（读图只是藏身处惰性创建的触发方之一）；洞穴在取目标段报 NOT_FOUND、无 classified 调用者到揭图段报 NO_MAP，两种失败经 READ 动作入口仍扣页（直接调用组件不扣） | 海盗地图、藏宝图（俗称）、stash_map / active |
| [[reference/prefabs/wagstaff-tools|瓦格斯塔夫工具（wagstaff_tool_1..5）]] | 月风暴实验撒落任务道具（文件名≠注册名）：不存档、点名上交有瓦实验体、无瓦侧收任意 | 瓦格斯塔夫工具、实验道具、网状缓冲器、怪异工具 / active |
| [[reference/prefabs/yotr-token|挑战手套（yotr_token）]] | 兔年活动货币，门禁三层（TECH.YOTR 门神龛建造→供胡萝卜才挂原型机→RABBITOFFERING_THREE 兑换，既有有效原型机活动结束仍可兑换）；交兔人预约枕头大战：忙碌预检拒收、无场地退款 | 挑战手套、兔年纪念币（旧称）、yotr_token / active |
| [[reference/prefabs/hermithouse-ornament|风铃（hermithouse_ornament）]] | 隐士居所装饰件：好感满级＋计分启用后随带容器的五级房屋解锁（无独立分数阈值），入 hermithouse2 四槽挂 SetParent 子实体 FX 并计珍珠装饰分；3/4 级房另有预置假装饰 FX。10 款风铃皮肤，4 款受冬日盛宴活动条件约束 | 风铃、隐士屋挂饰（旧称）、hermithouse_ornament / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
