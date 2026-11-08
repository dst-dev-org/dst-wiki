---
title: "捕获、养殖与伙伴物品（暂行索引）"
created: "2026-11-17"
updated: "2026-12-12"
type: index
tags: [overview]
---

# 捕获、养殖与伙伴物品（暂行索引）

格罗姆翅膀 1 页，绑定、随从与驯养 4 页、鸟类与野生可捕对象 5 页、兔王／胡萝卜鼠／岩浆虫卵 4 页，共 14 页。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/glommerwings|格罗姆翅膀（glommerwings）]] | 格罗姆正常死亡的掉落列表含 1 个翅膀；飞走或离屏自删不掉落。已存列表随成尸转移，持久化条件解除或尸体被啃空时释放；换尸失败时已存列表不补发。首次成尸判定通过且死亡时已休眠，可跳过列表生成。基础燃料值 90，投料时仍湿乘 0.75，实际增量受接收端容量与倍率限制。点燃后连续燃烧约 7.5 秒，海上烧尽无灰。作祟回调通过后才可能弹飞。无配方、烤制或锅料入口 | 格罗姆翅膀、格罗姆掉落、翅膀燃料 / active |
| [[reference/prefabs/beef-bell|皮弗娄牛铃（beef_bell）]] | 成年牛绑定与跟随。普通铃牛死即解绑；阴郁铃充能时保尸，未保尸则牛移除时解绑。复活后铃进入 15 天冷却，诅咒累加 50 个百分点的生命惩罚（上限 75%），存活者扣 100 理智。普通铃的扇形皮弗娄牛铃铛按绑定状态切换物品图 | 皮弗娄牛铃、阴郁皮弗娄牛铃、牛铃绑定、shadow_beef_bell_curse、阴郁牛铃诅咒、cowbell_round、扇形皮弗娄牛铃铛 / active |
| [[reference/prefabs/chester-hutch|切斯特与哈奇（眼骨、星空）]] | 眼骨／星空召唤切斯特与哈奇。召唤物创建时即安排 1 秒后的标签检查，入包时仅在没有待执行任务时安排。普通切斯特与地面眼骨从世界档一同恢复时，旧 ID 命中带 `follower` 的新切斯特，可在后置加载阶段重新登记随从。死亡后 480 秒重生；普通切斯特 9 格、雪切斯特 9 格＋0.5 倍腐坏、暗影切斯特 12 格共享口袋容器（死亡不掉出）；哈奇三形态 9 格。切斯特／眼骨四套、哈奇／星空两套皮肤，走新生成分支时传入召唤物关联的皮肤 | 眼骨、星空、切斯特、哈奇、伙伴容器 / active |
| [[reference/prefabs/saddles|鞍具族与鞍角（saddle_*）]] | 五鞍＋鞍角；耐久只在无执行者的强制甩落消耗；服从 <0.1 装不上、<0.4 会被甩鞍、0.5 才能骑；梦魇鞍具破损后用 voidcloth 修复。普通鞍的驭牛鞍与喜庆鞍具皮肤，两项喜庆注册共用动画 build。闪亮鞍具的猛冲者鞍具、战争鞍具的节日王座鞍具及其换肤回调 | 鞍具、闪亮鞍具、战争鞍具、战斗鞍具、梦魇鞍具、鞍角、saddle_basic_western、saddle_basic_yotb、saddle_basic_yotbalt、saddle_race_advent、saddle_war_advent、猛冲者鞍具、节日王座鞍具 / active |
| [[reference/prefabs/kitcoon-nametag|小浣猫项圈（kitcoon_nametag）]] | YOTC 祭坛 6 幸运金块；命名 20 字、确认才消耗（取消／目标消失保留）；项圈不建立跟随；9 个 kitcoon 变体＋hider／hide FX | 小浣猫项圈、小浣猫命名、猫猫祭坛 / active |
| [[reference/prefabs/birds|普通鸟族（crow、robin、robin_winter、canary、puffin）]] | 一个 makebird 工厂的六种普通鸟：按地皮／稻草人／季节／特殊模式选种，死亡单抽羽毛或小块肉，活鸟掉落慈悲物品并在起飞时 0.2 复查，入栏 5 天鲜度，捕鸟陷阱按 bird 标签选中 | 乌鸦、红雀、雪雀、金丝雀、海鹦鹉、鸽子、捕鸟陷阱 / active |
| [[reference/prefabs/mutant-birds|月亮变异鸟（bird_mutant、bird_mutant_spitter、mutatedbird）]] | 两文件三注册：月暴防波／月雹后刷鸟／月亮精华液／鸟尸体变异四条入口；两个文件各注册一张不同键的掉落表（bird_mutant／bird_mutant_rift，条目相同），消费端不同——两只敌对鸟直接打死不掉，靠陷阱饥饿、物品栏宰杀或取出后容器腐坏才出这一件，亮喙鸟走普通鸟死亡状态必掉并受燃烧改写；两只带 canbetrapped、亮喙鸟吃玻璃并在鸟笼产纯粹辉煌 | 月盲乌鸦、奇形鸟、亮喙鸟、变异鸟、变异鸟 掉落 / active |
| [[reference/prefabs/mole|鼹鼠（mole）]] | 地表穴居小动物：鼹鼠丘按昼夜刷出，偷带 molebait＋bait（或 bell 标签）的地面物品回家入库；带 canbetrapped 却两处 trappable=false，陷阱弹起还会销毁诱饵；固定掉 1 小块肉、不可燃、既是锅料也能直接烤 | 鼹鼠、鼹鼠丘、鼹鼠偷东西 / active |
| [[reference/prefabs/rabbit|兔子（rabbit）]] | 兔洞白天刷出、春季塌陷；一个 prefab 承载普通／冬兔／兔人化三态，掉落按击杀者理智或强制噩梦切成三套表，可抓且兔人化计时跨陷阱保留 | 兔子、兔人化、兔洞 / active |
| [[reference/prefabs/lightcrab|发光蟹（lightcrab）]] | 猴岛特产的自带常亮灯小猎物：布景与传送门两个入口，单抽掉落小鱼块／荧光果／外壳碎片；燃烧改写逐项进行——小鱼块先变小鱼块熟肉，荧光果与外壳碎片只在普通燃烧时退成灰烬、受控燃烧保持原件；兔子陷阱可抓成活蟹 | 发光蟹、Crustashine、发光蟹 掉落、发光蟹 燃烧 / active |
| [[reference/prefabs/rabbitking|兔王族（rabbitking_*）]] | 喂胡萝卜／杀兔孽值 13–16 根、21–30 点；三形态单向转换与幸运形态两处入口；警卫 3 只上限与 60 秒召唤冷却；固定／加权两套掉落；机缘兔子 canbetrapped 但 trappable=false | 兔王、和善兔王、暴戾兔王、机缘兔子、皇家兔子警卫 / active |
| [[reference/prefabs/rabbitkinghorn|挖洞兔号角、便携式巢穴与共享储藏]] | 吹号尝试照料半径 12 内作物，在有效地面吹奏扣 1 耐久。巢穴 150 秒到期、开启时暂停，代理访问当前分片的 12 格库存，库存拒收 irreplaceable | 挖洞兔号角、便携式巢穴、巢穴共享储藏、rabbitkinghorn、rabbitkinghorn_chest、rabbitkinghorn_container / active |
| [[reference/prefabs/carrat|胡萝卜鼠（carrat、carrat_planted）]] | 月化入口分别产出活鼠或植株（在叠只消耗一件、容器可能拒收）；出土超过 120 秒后的下一次 idle 检查才埋回并剥离组件；陷阱捕获带属性存档；plantmeat／carrot_seeds 掉落与燃烧转换为熟叶肉／烤种子；可烤、不是锅料、不能生吃 | 胡萝卜鼠、胡萝卜、月化胡萝卜 / active |
| [[reference/prefabs/lavae-items|岩浆虫卵族（lavae_egg、lavae_egg_cracked、lavae_cocoon、lavae_tooth）]] | 三份 prefab 文件的四个注册：完整卵加热 10 秒裂开、裂开态舒适 960 秒且需玩家靠近才出宠，产物是尖牙＋宠物岩浆虫；冷冻虫卵是宠物冻死掉物与孤儿院配方材料；两枚卵共用「岩浆虫卵」译名 | 岩浆虫卵、冷冻虫卵、岩浆虫尖牙 / active |
| [[reference/prefabs/spider-creatures|蜘蛛与七种变体（spider 族）]] | 同厂八种；陷阱计时耗尽前检取重建同种蜘蛛，先耗尽则落战利品。洞穴垂丝网受蛛网触发时至多派两只穴居悬蛛；喷吐武器随酸液注入换弹，弹体的命中与落空回调均未生成独立蛛网地皮。破碎蜘蛛地刺在冒出和收回时各尝试攻击一次 | 蜘蛛、蜘蛛战士、洞穴蜘蛛、喷吐蜘蛛、穴居悬蛛、破碎蜘蛛、护士蜘蛛、海黾、捕获蜘蛛、蜘蛛入袋、dropperweb、spider_web_spit、spider_web_spit_acidinfused、spider_web_spit_creep、moonspider_spike、破碎蜘蛛地刺 / active |
| [[reference/prefabs/cozy-bunnyman|舒适的兔人（cozy_bunnyman）]] | 兔年神龛供胡萝卜后延时按可行走落点生成。手套接收经忙碌预检，再按距离登记最近擂台，取枕抵达和敲钟开赛各走后续入口 | 舒适的兔人、兔年神龛出兔、挑战手套邀请兔人、兔人枕头大战 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
