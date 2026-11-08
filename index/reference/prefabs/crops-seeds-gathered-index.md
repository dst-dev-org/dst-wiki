---
title: "作物、种子与采集物（暂行索引）"
created: "2026-11-14"
updated: "2026-11-21"
type: index
tags: [overview]
---

# 作物、种子与采集物（暂行索引）

作物、种子与采集物 12 页（含刺针旋花共 13 页）：基础粮菜／蔬果／辛香三类作物、作物专用种子与通用种子、浆果、热带采集果、海带、蘑菇、苔藓蕨叶、花瓣与杂草。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/farm-crops-staple|基础粮菜作物（carrot、corn、pumpkin、potato 与各自 _cooked）]] | 同一 MakeVeggie 工厂：MakeVegStats 的 16 位参数、导出集合与端分界、生熟三维／10·6·15 天保质、堆叠 40 与南瓜生件默认 20、农田压力分档。正常采摘野生胡萝卜产出一件 `carrot` 并移除原株，夜间／冬季／有积雪暂停世界再生计时 | 胡萝卜、玉米、南瓜、土豆、烤胡萝卜、爆米花、烤南瓜、烤土豆、基础粮菜、carrot_planted、野生胡萝卜 / active |
| [[reference/prefabs/farm-crops-fruit|蔬果作物（eggplant、durian、pomegranate、dragonfruit、watermelon、tomato 与各自 _cooked）]] | 12 注册；三件生件叠 20、榴莲锅内 fruit＋monster 与可食侧 MONSTER、西瓜生食 −40／5 秒温差项、火龙果被月亮精华液变异、番茄换 Gorge 图标 | 茄子、榴莲、石榴、火龙果、西瓜、番茄及各熟件、蔬果作物 / active |
| [[reference/prefabs/farm-crops-spice|辛香作物（asparagus、onion、garlic、pepper 与各自 _cooked）]] | 8 注册；辣椒生 −20 生命／−15 理智、洋葱与大蒜生 −10 理智、芦笋熟制饥饿翻倍、洋葱无条件换 Gorge 图标、芦笋与辣椒可作雪人装饰 | 芦笋、洋葱、大蒜、辣椒、烤芦笋、烤洋葱、烤大蒜、烤辣椒、辛香作物 / active |
| [[reference/prefabs/farm-crop-seeds|农田作物专用种子（14 个 <作物>_seeds）]] | 14 注册＝VEGGIES 20−SEEDLESS 6；9.375 饥饿／0.5 生命／0 理智、堆叠 40、40 天保质、烤成通用 seeds_cooked、三条播种链（farmplantable／Wormwood／废弃 plantable）、笼中鸟产种 | 椭圆／簇状／尖种子、脆籽荚、作物种子 / active |
| [[reference/prefabs/generic-seeds|通用种子与烤种子（seeds、seeds_cooked）]] | common() 生熟分界 4.6875／0／0＋40 天 vs ＋1／0＋10 天；随机株两段生长＋20% 杂草＋权重抽 14 种作物；loot 空表不返种；鸟笼／果蝇／风滚草／种子包获得 | 种子、烤种子、随机种子、通用种子 / active |
| [[reference/prefabs/wild-berries|浆果与多汁浆果（berries、berries_juicy 与各自 _cooked）]] | 两个 SEEDLESS 键共导出 4 个注册；堆叠 40；保质 6／3 天与 2／1 天；两键写 BERRY 次级食性；生件可作 BERRY 档一次性海钓拟饵；多汁丛一次抛 3 个独立实体 | 浆果、烤浆果、多汁浆果、烤多汁浆果、浆果丛、多汁浆果丛 / active |
| [[reference/prefabs/tropical-gathered-fruits|香蕉、无花果与仙人掌肉（cave_banana、fig、cactus_meat 及熟态）]] | 6 注册；香蕉两态带 monkeyqueenbribe；无花果走 BERRY 次级食性＋hook_fig 拟饵（FIG 档无引用）；仙人掌肉生 −3／−5 → badfood、熟 +1／+15；香蕉树／香蕉丛／苔藓藤／仙人掌的采摘再生 | 香蕉、无花果、仙人掌肉及熟态 / active |
| [[reference/prefabs/kelp|海带叶三态（kelp、kelp_cooked、kelp_dried）]] | 3 注册；生 9.375／−1／−10、熟 9.375／0／−5、干 +1／+10；KELP 材质修补（草筏／保险杠每份 +10）；晾肉架 120 秒产干叶（20 天保质、不继承鲜度）；珍珠多格架 driedsalticon 收盐；鱼人供奉锅只收 kelp | 海带叶、熟海带叶、干海带叶、海带 / active |
| [[reference/prefabs/mushrooms|三色世界蘑菇与八种生熟蘑菇帽]] | 红昼、绿黄昏、蓝夜，切相时延后开合。采空靠雨计数原地恢复，挖满株给 2 帽、空株给 1 帽并移除。红生帽 −20 生命，绿生帽 −50 理智，蓝帽生食 +20 生命、烤熟 −3。八种帽保质 10 天、堆叠 40。农场产量上限 6／4，成功采收或积雪处理可采产物各扣一次，4 次耗尽后用 1 件活木修复。月亮蘑菇有昏睡与坐骑联动 | 红蘑菇、绿蘑菇、蓝蘑菇、red_mushroom、green_mushroom、blue_mushroom、蘑菇采摘时间、蘑菇挖掘、三色生熟帽、月亮蘑菇、蘑菇族 / active |
| [[reference/prefabs/lichen-foliage|洞穴苔藓、苔藓与蕨叶]] | 洞穴苔藓一次产 1 苔藓，原地再生基准 5 游戏日，冬季暂停、春季计时乘 0.75。苔藓 12.5／3／−5、2 天保质并触发 badfood。蕨叶 0／1／0、6 天、燃料 7.5，可在晾肉架用 480 秒干成 foliage_dried。熟蕨叶属 Gorge，事件数据未随快照提供 | lichen、洞穴苔藓、洞穴苔藓采摘、苔藓、蕨叶、熟蕨叶、蕨类 / active |
| [[reference/prefabs/petals|花瓣族（petals、petals_evil、cactus_flower）]] | 饥饿／生命／理智：花瓣 0／+1／0、深色花瓣 0／0／−5、仙人掌花 12.5／+8／+5；鲜度 6／6／3 天、堆叠 40、燃料 7.5／7.5／无；可干制、坟头装饰（Wendy tag 门禁）与花瓶／雪人装饰，作祟整叠 50% 转深色花瓣 | 花瓣、深色花瓣、仙人掌花、花瓣族、仙人掌开花 / active |
| [[reference/prefabs/weeds|杂草产物（forgetmelots、tillweed、firenettles）]] | 三维：必忘我 0／0／+1、犁地草 0／+1／0、火荨麻叶 0／−3／−5；鲜度 3／6／3 天、燃料 7.5／7.5／15。随机株 20% 抽杂草，季节播种 .05／.15。必忘我在抽薹时挖除且抽签命中才留下再生体，firenettle_toxin +60 度 60 秒可重置 | 必忘我、犁地草、火荨麻叶、杂草、必忘我挖除再生、weed_forgetmelots_respawner / active |
| [[reference/prefabs/weed-ivy|刺针旋花（weed_ivy）]] | 随机种子株与季节播种可出，成株蔓延首次或失败后 6–8 天、成功后 12–14 天；周围植株被挖时，合格成株可为非 plantkin 目标布缠绕根须并预约一次攻击；全阶段无采摘品，焚尽生成灰烬 | 刺针旋花、缠绕根须、ivy_snare、刺针旋花蔓延、挖杂草被缠住 / active |

巨型作物在田间腐烂、采下后腐烂时的产物，以及称重、打蜡与锤碎见 [[reference/prefabs/giant-crops|巨型作物三态]]。本索引的三类作物页用于查询普通生熟形态。

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
