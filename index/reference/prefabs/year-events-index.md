---
title: "新年活动设施（暂行索引）"
created: "2026-11-19"
updated: "2026-11-29"
type: index
tags: [overview]
---

# 新年活动设施（暂行索引）

8 页、53 个注册：胡萝卜鼠赛道 10（3 结构＋3 套装＋3 预览＋终点线子灯 FX）、秤 3、小浣猫托儿所与玩具 9、健身房 12、拴牛评选桩 6、缝纫机 3、裁判席 4、兔灯 6。部署包工厂通则唯一维护在 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，裁判席套装为手写 itemfn 例外（无 stackable、无 fuel 组件、只走默认 CanDeployAtPoint）；赛道链路共享规则主章节在赛道页。**烧毁分族与嘉年华族不同，勿外推**：赛道三结构与秤 `structure=true` 留烧焦壳、健身房传参＋`SetOnBurntFn` 覆盖双写留壳、猫窝族未传参但构造段覆盖 `SetOnBurntFn` 留壳——三族烧焦 0.25 档与 40% 木炭可达；缝纫机焦壳流程仅 40% 可达（0.25 档无配方可折不生效）；拴牛评选桩与裁判席结构无 burnable 点不着；兔灯结构未设 SetBurnTime 永不烧毁；各族套装走 DefaultBurntFn（地面 1 ash、海面 0）。套装经 fuel 组件提供基础燃料值（兔灯与健身房 180、拴牛桩 90、缝纫机 45、猫窝 15），受体 fueled 按倍率／容量／消耗率结算，入料倍率均为 1、容量足够且实际消耗率为 1 时，基础燃料值才按秒数 1:1 换算；燃烧时长分属 burnable。神龛供品与活动开启门禁归各活动侧页面；本体页关系见 [[reference/prefabs/carrat|胡萝卜鼠]]、[[reference/prefabs/yotb-dolls|牛年玩偶链]]、[[reference/prefabs/kitcoon-nametag|小浣猫项圈]]。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/carrat-race-track|胡萝卜鼠赛道（起点／检查点／终点线）]] | 10 个注册＝起点/检查点/终点线 3 结构＋3 套装＋3 预览＋终点线子灯 FX（po 无 NAMES 键）；开赛四步时序（右键门禁→动画/幽灵鼠→0.4 秒锣声→`yotc_racebegun`，选手再随机 0–0.5 秒起跑），幽灵鼠只补单人局；选手 2 格内推送 `yotc_racer_at_checkpoint` 可重复、去重在结构侧 `taken`/`_active`；结果达当前在册数或无人剩余才结算——清空只 EndOfRace 不发奖、正常冲线与余人退出也可触发，发奖只交仍有效且有组件的选手（真人鼠领取才生成红包、幽灵鼠走退场回调），EndOfRace 只向已登记且仍有效节点推 `yotc_race_over`（起点等首鼠起跑才登记，两名选手首只起跑前全被移除时起点可残留 race_on）；本页载赛道链路共享规则主章节（常规候选搜索 20.1 格／计数超 5 剔除／40 格重找／75 秒弃赛；未计数终点线起评分 0.5，忘路分支可直达上一站；常规换站时只对新目标尚无计数的边累计距离）；套装不堆叠、漂浮、180 点基础燃料值；结构烧毁留壳（与嘉年华族相反），锤击/拆解杖返金块原料不返套装；检查点烧毁态不存档、留壳仍在登记表可收复位事件被覆盖动画。另有查理的胡萝卜鼠、起点与终点线的赛道地毯 | 起点、起点套装、检查点、检查点套装、终点线、终点线套装、胡萝卜鼠赛跑、胡萝卜鼠赛道、carrat_ghostracer、yotc_carrat_rug、查理的胡萝卜鼠、赛道地毯 / active |
| [[reference/prefabs/carrat-scale|胡萝卜鼠秤（yotc_carrat_scale）]] | 3 个注册＝结构＋套装＋预览；只收 carrat，有 `perishable` 时须鲜度 >13.75%（否则 `ANNOUNCE_WEAK_RAT`），鼠入秤的 1 格库存续起腐烂（2400 秒为满鲜度基准、按剩余鲜度折余）、烂后产物被 itemget 监听弹到秤旁地面；取回按训练者 userid 门禁（本人或其离线后任何玩家，系统路径无门禁）；属性显示只读（四 rod 符号＋空闲演示动画），夜间衰减由鼠端回调刷新；锤击每一下先弹鼠、点燃弹鼠（销毁不吞鼠）；`perished` 监听因 IsValid 守卫不可达（死代码）；非活动期读档 DropEverything 清鼠；套装不堆叠、烧毁留壳、锤击返 1 幸运金块 | 胡萝卜鼠秤、胡萝卜鼠秤套装、体重秤、查属性 / active |
| [[reference/prefabs/kitcoon-den|小浣猫托儿所与逗猫玩具（kitcoonden、kitcoondecor1、kitcoondecor2）]] | 9 注册（托儿所 3＋玩具 2×3）；浣猫神龛供品：托儿所套装 1 金块、玩具套装各 12；收容小浣猫（部署自动收 10 格内无主猫、「遣返」需玩家带 near_kitcoonden）并主持捉迷藏：≥3 只且每只每天一局、藏匿点按引擎距离升序从首个离窝超 5 格的点起收集（首个远点之前的合格近点不入池，池子确定）、池≥猫数×5、60 秒限时；活动期由玩家找到时向其抛 1 幸运金块红包、结算按找方数×找到数发 1/4 金块红包（零找到或活动外走加权杂项）；活动期计数恰 8 时向当前世界派发收集事件（kitcoon_yot 实例监听回填自身、无历史标记，实例不在时再凑 8 仍可生成）；锤击托儿所 1 金块／玩具 6（烧焦壳 0.25 档 1/3＋40% 木炭）、拆解杖 1/12；烧毁保留烧焦壳 | 小浣猫托儿所、猫窝、猫狸窝、火鸡不倒翁、逗猫小鱼、捉迷藏、红包 / active |
| [[reference/prefabs/rat-gym|胡萝卜鼠健身房（yotc_carrat_gym_direction／speed／reaction／stamina）]] | 12 注册（四台×本体/套装/placer）；`rat_gym` 不是注册名；胡萝卜鼠神龛各 4 金块供品；trader 仅活动期构造挂载，收鼠需 carrat 和空槽，有 `perishable` 时须鲜度 >13.75%，90 秒一回合、属性 +1 至上限 5（已满项仍计回合；取出再交连训，TRAINS_PER_DAY=4 非上限；低鲜度打断演出不暂停计时）；训主取鼠、点燃/锤击弹鼠；烂鼠即删、产物进健身房库存（第二件溢出落地）；锤 3 下返 2 金块（烧焦壳 1＋40% 木炭）、拆解杖 4；烧毁保留烧焦壳；套装不堆叠、180 点基础燃料值、部署 CUSTOM 只查地图 | 方向健身房、速度健身房、反应健身房、耐力健身房、鼠年健身房、rat_gym / active |
| [[reference/prefabs/yotb-post|皮弗娄牛舞台拴牛评选桩（yotb_post）]] | 6 注册＝本体/地毯/kit/丝带/聚光灯/placer（聚光灯 FX 消费在裁判席与兔年脑）；部署须裁判席 12 距离内且 5 距离内无同款；4 锤返 1 木板＋1 金块；本体点不着（burnt 死代码）；拴牛/铃铛投票（ribbon 编号池 1–8，池空时新的合格投票可在拼接符号名处报错）/丝带/聚光灯接线 | 皮弗娄牛舞台、拴牛柱、评选柱、Beefalo Stage、yotb_post_spotlight、yotb_post_ribbon / active |
| [[reference/prefabs/yotb-sewingmachine|牛年缝纫机（yotb_sewingmachine）]] | 3 注册；3 槽只收款式碎片、按 yotb_costumes 缝 9 种牛皮肤蓝图（约 20 秒、拒绝退料）；锤击零返还、拆解杖不可施放；烧毁走焦壳流程（structure=true，40% 木炭可达、0.25 档不生效）且拆容器不取消缝制任务（StopSewing 未接线）；产出未注册会在 dosew 内报错并锁死容器；货源＝皮弗娄牛神龛 | 缝纫机、缝纫机套装、yotb_sewer 宿主、yotb_pattern_fragment / active |
| [[reference/prefabs/yotb-stage|牛年时装赛裁判席（yotb_stage）]] | 4 注册；yotb_stager/timer/SGyotb_stage 宿主、`yotb_onstagebuilt`/`yotb_onstagedestroyed` 登记、appraiser 玩偶鉴定目标；开赛候选看 YOTB 活动期和 `yotb_conteststartable` 标签；动作执行通过世界组件与商人门槛后检查赛场，包括 12 距离内至少 4 根桩且至少 1 根拴牛；场地失败由裁判播报；手写套装部署（不堆叠、可燃不可作燃料）、结构点不着、锤击零返还 | 裁判席、Judge's Booth、牛年舞台、yotb_stage_voice / active |
| [[reference/prefabs/yotr-decor|兔年矮兔灯与高兔灯（yotr_decor_1／_2）]] | 6 注册＝DECO_DEFS 循环展开（两灯各本体/kit/placer）；火坑同源 fueled 分区装饰灯（maxfuel 360、270 入最高区即排队、到 0 区或扑灭兑现掉 1 木炭——普通营火／普通火坑同样兑现，仅 quagmire 变体关闭；最大雨强时消耗 3 倍）、结构未设 SetBurnTime 永不烧毁；Walter 营火故事目标（`campfire` 标签）、Willow 燃料加成；4 锤拆必掉 1 ash；套装不堆叠、180 点基础燃料值、套装各需 5 幸运金块并使用兔神龛的供奉科技；正常新建须先供奉胡萝卜 | 矮兔灯、高兔灯、兔年灯、YOTR、storytellingprop、campfire 标签 / active |
| [[reference/prefabs/year-shrines-offerings|火鸡、猪、座狼、浣猫与洞穴蠕虫神龛]] | 五座本体及各自 placer，共 10 注册。主活动或额外活动开放对应建造科技，正常落地再按各龛交供品。火鸡日出检查与座狼／洞穴蠕虫追猎分别另查活动门槛，两种追猎来源同时有效时等概率择一 | 火鸡神龛、猪神龛、座狼神龛、浣猫神龛、洞穴蠕虫神龛、神龛供品、神龛追猎 / active |
| [[reference/prefabs/year-shrines-contests|皮弗娄牛、胡萝卜鼠、龙蝇、发条骑士与兔人神龛]] | 五座本体及各自 placer，共 10 注册。对应活动开放建造，供品启用专属科技。牛、鼠、龙舟显示读取赛事或奖品经理，发条骑士联动舞台及树篱，兔人召出另查兔年和可走落点 | 皮弗娄牛神龛、胡萝卜鼠神龛、龙蝇神龛、发条骑士神龛、兔人神龛、赛事状态、兔年神龛放置 / active |
| [[reference/prefabs/year-pig-elite-contest|猪王摔跤赛精英猪与猪鼻铸币斗士]] | 八个同名两族注册。金腰带通过猪王的时间、场地和上局清场检查后开场召四名选手。猪王之年切换投掷物和奖品，活动外也可开赛。铸币另召一名，实际战斗与退场由行为树与状态图执行 | pigelite1、pigelite2、pigelite3、pigelite4、pigelitefighter1、pigelitefighter2、pigelitefighter3、pigelitefighter4、韦德、伊格内修斯、德米特里、索耶、猪王摔跤赛精英猪、精英猪斗士 / active |
| [[reference/prefabs/ticoon|大虎（ticoon）]] | 浣猫神龛供奉 1 幸运金块制成中转并召出大虎。配方检查当前随从计数，无 leader 时仍可制成扣料，跟踪任务无法开始。任务先收同世界的藏匿点，再添加随从，有点就领向最近一处。接近目标完成领路并解跟随，点位移除与放弃可触发退场 | ticoon、ticoon_builder、大虎、大虎供奉、小浣猫捉迷藏向导 / active |
| [[reference/prefabs/year-knight-princess-cooldown|公主套装召骑士冷却]] | 面具失去最后一名随从或令骑士转敌对时可给玩家加默认三天冷却，经宿主保存余时，死亡或到期解除。世界经理用它检查新骑士召唤，接管附近已有骑士另走周期任务 | yoth_princesscooldown_buff、公主套装召骑士冷却、公主面具冷却、镀金骑士召唤冷却 / active |
| [[reference/prefabs/year-snake-worm-lantern|蛇年假灯笼与生成器]] | 蛇年活动及神龛来源有效时，猎踪结算可选生成器。等待一帧尝试三个落点，实际生成 0～3 盏。假灯借红灯笼名，经操作、点燃或近身／相邻灯唤醒后换成镀金洞穴蠕虫 | yots_worm_lantern、yots_worm_lantern_spawner、蛇年假灯笼、蛇年虫灯生成器、猎踪虫灯 / active |

兔年枕头大战的套装部署、开赛钟与火炬见 [[reference/prefabs/yotr_fightring_torch#擂台套装与钟|枕头大战坑]]。

返回 [[index/reference/prefabs/index|Prefab 索引]]。各页为源码审阅，未运行游戏。
