---
title: "节庆、角色与特殊食品（暂行索引）"
created: "2026-11-10"
updated: "2026-11-21"
type: index
tags: [overview]
---

# 节庆、角色与特殊食品（暂行索引）

14 页收录 53 个物品注册和 1 个鱼群注册。寄居蟹茶的 8 个关联 buff 由茶页说明。另有 4 页、45 个注册（含 8 个药水伴随 buff 实体）。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/carnival-food|玉米泥（carnivalfood_corntea）]] | 鸦年华奖品摊位饮料，可在小乌鸦通过交易门禁时作为零食换奖励 | 玉米泥、狂欢节玉米泥、小乌鸦零食 / active |
| [[reference/prefabs/yotp-food|贡品烤肉、八宝泥馅饼与鱼头串（yotp_food1～3）]] | 猪神龛供品与食性。烤肉和鱼头串有鲜度，八宝泥馅饼为 HORRIBLE 且无鲜度 | 贡品烤肉、八宝泥馅饼、鱼头串、猪年食物 / active |
| [[reference/prefabs/yotr-food|兔子卷、月饼、月冻与泡芙串（yotr_food1～4）]] | 兔人神龛供品，四件同工厂，均为 GOODIES，鲜度基准 15 天 | 兔子卷、月饼、月冻、泡芙串、兔年供品 / active |
| [[reference/prefabs/crumbs|饼干屑（crumbs）]] | 冬宴追猎踪迹及姜饼猪、屋、座狼来源。鲜度耗尽时直接删除，可作诱饵 | 饼干屑、姜饼屑、姜饼追猎 / active |
| [[reference/prefabs/wx78-foodbrick|营养砖（wx78_foodbrick）]] | 消化电路产物。干态 RAW 不符合默认玩家及 WX-78 食性，湿态转 GENERIC 并可施肥，干湿不可互叠 | 营养砖、受潮的营养砖、消化电路 / active |
| [[reference/prefabs/wintersfeast-foods|冬季盛宴菜肴（18 注册）]] | 冬宴烤炉制作，餐桌按份数消耗，归零后延迟清桌，也可作陷阱诱饵 | 冬宴菜、烤火鸡、南瓜派、冬宴烤炉、冬宴餐桌、wintercooking_*、烤炉配方占位 / active |
| [[reference/prefabs/hermitcrab-tea|寄居蟹茶（hermitcrabtea_*）]] | 柜台三档干叶配方，八瓶各 10 口，喝空退瓶。六种茶饮用时申请状态，同目标同键续期。多肉茶和火荨麻茶未绑定状态，对应两个状态注册均缺时长 | 寄居蟹茶、花瓣茶、月树花茶、必忘我茶、喝茶退瓶、寄居蟹茶效果 / active |
| [[reference/prefabs/antchovies|蚁头凤尾鱼与鱼群（antchovies、antchovies_group）]] | 围网按群结算，每群 0–3 条，单网可捕多群。当前新世界未检出自然生成入口，旧档迁移仍可生成 | 蚁头凤尾鱼、围网捕鱼、鱼群 / active |
| [[reference/prefabs/dried-plants|干制植物（8 个 *_dried）]] | 晾肉架有效计时一日，干叶供柜台茶。干必忘我还参与舒缓茶及 beefalotreat 的锅菜名称判定 | 干花瓣、干蕨叶、干必忘我、干叶、晾晒 / active |
| [[reference/prefabs/dustmeringue|琥珀美食（dustmeringue）]] | 满锅配方至少一份尘土块。可喂尘蛾尝试掉蓝图，入包事件也能触发烹饪书统计 | 琥珀美食、尘蛾食物、元素食物、尘土块锅料 / active |
| [[reference/prefabs/mandrake|曼德拉草与熟曼德拉草（mandrake、cookedmandrake）]] | 地面植株摘后先生成活体，若 26 帧后仍在场则读取当时昼相。天亮先到时，未冻结且未燃烧的活体可重植。地面株烧尽触发世界再生，生熟物品吃下及生件直接烤制可发出催眠判定，目标受筛选和自身状态门禁 | 曼德拉草、熟曼德拉草、曼德拉草催眠、mandrake_planted、地面曼德拉草、曼德拉草采摘、mandrake_active、活体曼德拉草、曼德拉草跟随 / active |
| [[reference/prefabs/phlegm|脓鼻涕（phlegm）]] | 砂砾兽掉落，GENERIC 食物，有负理智，也是冬宴南瓜派材料 | 脓鼻涕、砂砾兽掉落、冬宴南瓜派材料 / active |
| [[reference/prefabs/spoiled-food|腐烂物与变质的鱼（spoiled_food、spoiled_fish、spoiled_fish_small）]] | 三者可施肥，两种变质鱼的锤击掉落不同。腐烂物雨曝到期前可取消，再暴露时重抽延迟 | 腐烂物、变质的鱼、变质的小鱼块、锤鱼、海钓鱼饵 / active |
| [[reference/prefabs/woby-treat|沃比零食（woby_treat）]] | 沃尔特技能配方，沃比按物品注册名给正饥饿收益乘 3，零食标签另触发事件，鸟笼拒收 | 沃比零食、沃比点心、宠物零食 / active |
| [[reference/prefabs/halloweencandy|万圣节糖果（halloweencandy_1～14）]] | Hallowed Nights 活动物品：进食只有基础三维收益（实际结算再过公共 eater 规则）、永不腐坏，活动期经猪王／鱼人王掷糖（限进入掷糖结算的受礼；默认基值 1、无装扮时 4～5 颗，猪王令牌与鱼人王收食不掷糖）、活动怪物、落叶堆（活动期生成，已存堆扫除不复查活动；candy 权重 0.1 池总 0.9，每抽命中 1/9，燃烧时该位换灰）与 boon 布景产出，只有 VEGGIE 四颗能作地面诱饵引兔 | 糖果苹果、糖果玉米、葡萄干、熔岩椒、猪王掷糖、落叶堆 / active |
| [[reference/prefabs/wintersfeast-consumables|冬季节庆耗材（winter_food1～9、wintersfeastfuel）]] | 冬宴季九种节庆食品（除水果蛋糕外八种普通食性玩家可直食，收益为 edible 基础值；前五种兼作冬之树挂饰）＋「节日欢愉」实为冬宴烤炉固定配料非燃料；主要自然生成与若干奖励受 Winters Feast 活动控制，各产出按入口条件（现存非 burnt 姜饼屋、开餐 buff 等不实时查活动） | 小姜饼、拐杖糖、永远的水果蛋糕、热可可、节日欢愉、冬宴烤炉配料、冬之树挂饰 / active |
| [[reference/prefabs/halloween-potions|万圣夜药水（17 注册）]] | 疯狂科学家实验室的六项实验中有五项加权产出本族药剂；全族可作营火燃料（embers／sparks 给火堆 240 秒燃料减速 debuff），六种调饮食用挂同键续时恢复／惊吓免疫 debuff，月之药水尝试触发 halloweenmoonmutable 目标变异 | 万圣节药水、节庆药剂、月亮精华液、勇气药水、投火 debuff / active |
| [[reference/prefabs/spices|调味料（spice_garlic、spice_sugar、spice_chili、spice_salt）]] | 四件 Warly 专属配方成品（蒜粉／蜂蜜水晶／辣椒碎／调味盐），本体不可食不能进锅，唯一消费是便携调味设备香料槽，按 prefab 名生成调味变体 | 蒜粉、蜂蜜水晶、辣椒碎、调味盐、调味设备、Warly 加工 / active |
| [[reference/prefabs/wormlight-fruit|发光浆果、小发光浆果与神秘植物]] | 洞穴蠕虫掉普通果，神秘植物采小果后熄灯，基准 4 游戏日原地再生并延迟 8 帧开灯。两果基准保质 10 天，进食光配置 240／60 秒，同型号续期、异型号替换，可作慕斯食材与鼹鼠帽燃料 | 发光浆果、小发光浆果、神秘植物、wormlight_plant、神秘植物采摘、吃果照明、慕斯原料、鼹鼠帽燃料 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
