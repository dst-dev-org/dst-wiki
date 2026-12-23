---
title: "奇珍杂件（trinket_1–trinket_46）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "46 个可堆叠杂件由 trinkets.lua 单工厂按序号循环注册：共用 molebait/cattoy 标签与 bait 组件、40 叠、猪王换金（TUNING 表只列到 37 号，38–46 回退 3）与蚁狮 rocktribute＝金价÷3 向上取整；特殊成员 trinket_1 弹弓弹药、trinket_8 浮标、trinket_17 勺形假饵，15/16/28/29/30/31 号递棋子草图；32–46 号另按构造时活动状态写万圣糖果值，三个产出点的门禁分别在活动撒点、随机池筛选与落叶堆生成端（已生成且可扫的堆在活动外仍按表产出）。"
aliases: ["trinket_1", "trinket_2", "trinket_3", "trinket_4", "trinket_5", "trinket_6", "trinket_7", "trinket_8", "trinket_9", "trinket_10", "trinket_11", "trinket_12", "trinket_13", "trinket_14", "trinket_15", "trinket_16", "trinket_17", "trinket_18", "trinket_19", "trinket_20", "trinket_21", "trinket_22", "trinket_23", "trinket_24", "trinket_25", "trinket_26", "trinket_27", "trinket_28", "trinket_29", "trinket_30", "trinket_31", "trinket_32", "trinket_33", "trinket_34", "trinket_35", "trinket_36", "trinket_37", "trinket_38", "trinket_39", "trinket_40", "trinket_41", "trinket_42", "trinket_43", "trinket_44", "trinket_45", "trinket_46", "奇珍杂件", "杂件", "Trinket", "熔化的弹珠", "硬化橡胶塞", "弯曲的叉子", "棋子杂件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trinkets.lua", "prefabs/cotl_trinket.lua", "components/trap.lua", "actions.lua", "brains/molebrain.lua", "brains/catcoonbrain.lua", "constants.lua", "tuning.lua", "prefabs/pigking.lua", "prefabs/antlion.lua", "prefabs/mound.lua", "prefabs/tumbleweed.lua", "prefabs/oceanfishableflotsam.lua", "prefabs/bundle.lua", "prefabs/chessjunk.lua", "prefabs/slingshotammo.lua", "prefabs/winter_tree.lua", "prefabs/altar_prototyper.lua", "map/static_layouts/altar.lua", "map/static_layouts/brokenaltar.lua", "map/static_layouts/rooms/room_armoury/one.lua", "components/retrofitcavemap_anr.lua", "prefabs/junk_pile.lua", "prefabs/junk_pile_big.lua", "prefabs/junk_pile_common.lua", "screens/redux/scrapbookdata.lua", "prefabs/leafpile.lua", "components/leafpilemanager.lua", "components/specialeventsetup.lua", "prefabs/oasislake.lua", "prefabs/lost_toys.lua", "scenarios/sunkenchest_oceanmonument.lua", "standardcomponents.lua", "languages/chinese_s.po", "prefabs/wintersfeaststocking.lua", "prefabs/wintersfeastcandle.lua", "components/wintersurprisespawner.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 奇珍杂件（trinket_1–trinket_46）

## 快速判断

- 职责与适用：`trinket_1`–`trinket_46` 是 46 个独立注册的玩家物品（"奇珍杂件"为家族主题标题，非单个官方名；各成员官方简中名见下表）。原版用**一个工厂函数＋序号循环**批量注册，特殊成员靠数据表分流。做"数字家族批量注册＋表驱动差异"参照本页组装。[工厂](../../../raw/current/scripts/prefabs/trinkets.lua#L87-L181)、[循环注册](../../../raw/current/scripts/prefabs/trinkets.lua#L183-L188)
- 优先使用：换金与糖果流向读[交易链](#关联机制导航)（主章节 [[reference/prefabs/pig-currency]]）；获取途径读[获取与入栏路径](#获取与入栏路径)；查单个成员定位用下表序号。
- 重要副作用：全家族可堆叠 40、带 `molebait`（鼹鼠诱饵）与 `cattoy`（猫玩具）标签；作祟回调只弹飞，不砸碎。普通实例不再写 `scrapbook_anim`，按 `inst.prefab` 识别编号。[标签](../../../raw/current/scripts/prefabs/trinkets.lua#L110-L111)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1064-L1102)、[动画](../../../raw/current/scripts/prefabs/trinkets.lua#L106-L108)、[图鉴字段](../../../raw/current/scripts/prefabs/trinkets.lua#L134-L136)
- 修改边界：本页只写杂件族工厂、数值与产出/消费入口；猪王交易结算归 [[reference/prefabs/pig-currency]]，蚁狮上贡归 [[reference/prefabs/townportaltalisman]]，弹弓/海钓机制归对应页。未运行游戏。

## 注册与构造

`MakeTrinket(num)` 单工厂：公共端实体＋物理＋bank/build `trinkets`＋按序号播放动画＋`molebait`/`cattoy` 标签＋按表加条件标签＋浮水 → `SetPristine` → 主模拟按 `EXTRA_DATA`/`OCEANFISHING_BOBBER`/`OCEANFISHING_LURE` 挂组件 → `Prefab("trinket_"..num, fn, assets, prefabs)`（[工厂](../../../raw/current/scripts/prefabs/trinkets.lua#L87-L181)、[注册](../../../raw/current/scripts/prefabs/trinkets.lua#L180-L181)、[循环](../../../raw/current/scripts/prefabs/trinkets.lua#L183-L188)）。循环 `for k = 1, NUM_TRINKETS`（`NUM_TRINKETS = 46`，[constants.lua#L1607](../../../raw/current/scripts/constants.lua#L1607)）插入返回表后 `unpack`。

| 注册名 | 官方简中名（.po） | 猪王金价／蚁狮贡值 | 特殊接线 |
|---|---|---|---|
| `trinket_1` | 熔化的弹珠 | 4／2 | `slingshotammo`＋`reloaditem_ammo` 标签＋`reloaditem` 组件，声明 `trinket_1_proj`（[[reference/prefabs/slingshot-ammo]]） |
| `trinket_8` | 硬化橡胶塞 | 8／3 | `oceanfishing_bobber` 标签＋`oceanfishingtackle`（`BOBBER_PLUG` 抛距 8），声明 `oceanfishingbobber_plug_projectile` |
| `trinket_17` | 弯曲的叉子 | 2／1 | `oceanfishing_lure` 标签＋`oceanfishingtackle`（`SPOON_SPORK` 勺形假饵） |
| `trinket_15`/`trinket_16` | 白色主教／黑色主教 | 4／2 | `tradefor`＝`chesspiece_bishop_sketch` |
| `trinket_28`/`trinket_29` | 白色战车／黑色战车 | 4／2 | `tradefor`＝`chesspiece_rook_sketch` |
| `trinket_30`/`trinket_31` | 白色骑士／黑色骑士 | 4／2 | `tradefor`＝`chesspiece_knight_sketch` |
| `trinket_32`–`trinket_46` | 立方氧化锆球…损坏的吹风机 | 1／1；38–46 号无表值、金价回退 3（贡值仍 1） | 万圣活动成员，见[陷阱](#常见陷阱与限制) |

全家族公共组件（主模拟）：`inspectable`＋`stackable`（`STACK_SIZE_SMALLITEM`＝40）＋`inventoryitem`＋`tradable`（`goldvalue`、`rocktribute`）＋`bait`；31 个成员另有专属浮水缩放/纵向偏移（`SMALLFLOATS`，[表](../../../raw/current/scripts/prefabs/trinkets.lua#L35-L68)），其余走 `MakeInventoryFloatable` 默认。[公共段](../../../raw/current/scripts/prefabs/trinkets.lua#L142-L166)

### 全 46 成员名称与数值表

名称经简中 .po `msgctxt "STRINGS.NAMES.TRINKET_1..TRINKET_46"` 逐键核验（[键组](../../../raw/current/scripts/languages/chinese_s.po#L353400-L353627)，po 键按文件序非编号序排列，区间非连续）；金价 `TUNING.GOLD_VALUES.TRINKETS`（[表](../../../raw/current/scripts/tuning.lua#L1964-L2003)），贡值＝`math.ceil(goldvalue/3)`（[trinkets.lua#L162](../../../raw/current/scripts/prefabs/trinkets.lua#L162)）。

| # | 注册名 | 简中名 | 金价／贡值 | | # | 注册名 | 简中名 | 金价／贡值 |
|---|---|---|---|---|---|---|---|---|
| 1 | `trinket_1` | 熔化的弹珠 | 4／2 | | 24 | `trinket_24` | 幸运猫扎尔 | 8／3 |
| 2 | `trinket_2` | 假卡祖笛 | 6／2 | | 25 | `trinket_25` | 臭气制造器 | 2／1 |
| 3 | `trinket_3` | 戈尔迪之结 | 4／2 | | 26 | `trinket_26` | 土豆杯 | 9／3 |
| 4 | `trinket_4` | 地精爷爷 | 5／2 | | 27 | `trinket_27` | 钢丝衣架 | 4／2 |
| 5 | `trinket_5` | 迷你火箭 | 4／2 | | 28 | `trinket_28` | 白色战车 | 4／2 |
| 6 | `trinket_6` | 烂电线 | 5／2 | | 29 | `trinket_29` | 黑色战车 | 4／2 |
| 7 | `trinket_7` | 杯子和球 | 4／2 | | 30 | `trinket_30` | 白色骑士 | 4／2 |
| 8 | `trinket_8` | 硬化橡胶塞 | 8／3 | | 31 | `trinket_31` | 黑色骑士 | 4／2 |
| 9 | `trinket_9` | 不搭的纽扣 | 7／3 | | 32 | `trinket_32` | 立方氧化锆球 | 1／1 |
| 10 | `trinket_10` | 二手假牙 | 2／1 | | 33 | `trinket_33` | 蜘蛛指环 | 1／1 |
| 11 | `trinket_11` | 机器人玩偶 | 5／2 | | 34 | `trinket_34` | 猴爪 | 1／1 |
| 12 | `trinket_12` | 干瘪的触手 | 8／3 | | 35 | `trinket_35` | 空的长生不老药 | 1／1 |
| 13 | `trinket_13` | 地精奶奶 | 5／2 | | 36 | `trinket_36` | 人造尖牙 | 1／1 |
| 14 | `trinket_14` | 漏水的茶杯 | 3／1 | | 37 | `trinket_37` | 断桩 | 1／1 |
| 15 | `trinket_15` | 白色主教 | 4／2 | | 38 | `trinket_38` | 双筒望远镜 | 回退 3／1 |
| 16 | `trinket_16` | 黑色主教 | 4／2 | | 39 | `trinket_39` | 单只手套 | 回退 3／1 |
| 17 | `trinket_17` | 弯曲的叉子 | 2／1 | | 40 | `trinket_40` | 蜗牛秤 | 回退 3／1 |
| 18 | `trinket_18` | 玩具木马 | 6／2 | | 41 | `trinket_41` | 黏液罐 | 回退 3／1 |
| 19 | `trinket_19` | 失衡陀螺 | 6／2 | | 42 | `trinket_42` | 玩具眼镜蛇 | 回退 3／1 |
| 20 | `trinket_20` | 痒痒挠 | 7／3 | | 43 | `trinket_43` | 鳄鱼玩具 | 回退 3／1 |
| 21 | `trinket_21` | 破搅拌器 | 5／2 | | 44 | `trinket_44` | 破碎的玻璃罐 | 回退 3／1 |
| 22 | `trinket_22` | 磨损的纱线 | 4／2 | | 45 | `trinket_45` | 奇怪的收音机 | 回退 3／1 |
| 23 | `trinket_23` | 鞋拔子 | 3／1 | | 46 | `trinket_46` | 损坏的吹风机 | 回退 3／1 |

## 获取与入栏路径

- **坟墓（mound）**：有作业者且本次未成功生成幽灵，才有 50% 机会调 `PickRandomTrinket()`，另一半抽 `LOOTS`（梦魇燃料、护符、齿轮、红蓝宝石）。`GHOST_ENABLED` 关闭时跳过出鬼，开启时还要没有已记录的幽灵，再按构造时取得的 `GHOST_MOUND_DIG_CHANCE` 和运气判定。杂件池排除锁定棋子，活动外另排除万圣区间。[出鬼与挖掘](../../../raw/current/scripts/prefabs/mound.lua#L57-L82)、[基础概率](../../../raw/current/scripts/prefabs/mound.lua#L205)、[抽取函数](../../../raw/current/scripts/prefabs/trinkets.lua#L2-L18)
- **风滚草**：3 抽加权池含 `trinket_3`(1)、`trinket_4`(0.5)、`trinket_6`(0.5)、`trinket_8`(1)；棋子杂件 15/16/28/29/30/31 在未锁定时各 0.1。[池](../../../raw/current/scripts/prefabs/tumbleweed.lua#L163-L177)、[棋子分支](../../../raw/current/scripts/prefabs/tumbleweed.lua#L204-L211)
- **海面漂浮物**：拾取陆上形态 `oceanfishableflotsam` 按 0.20 权重抽 `trinket_3,4,5,6,7,8,9,17,22,27`（2 抽）。[权重表](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L28-L38)、[抽取次数](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L56)、[拾取回调](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L182-L196)
- **湿袋（wetpouch，起皱的包裹）**：绿洲钓鱼按 `TryLuckRoll` 基率 0.6 获得；袋内杂件档抽 `trinket_1/3/8/9`（权重 1）或 `trinket_26`（0.1），同池另有 `cotl_trinket`（1）、`blueprint`（0.5）与按 `builder` 状态在蓝图／沙滩玩具间互换的两档（见 [[reference/prefabs/antliontrinket#上贡与获取|沙滩玩具]]）；冬季盛宴期**仅抽中 `trinket` 前缀且非 `trinket_26` 才开始再掷**——`math.random(6)` 中 3 档换成挂饰（普通/精美/灯各 1 档，另 3 档保留杂件），来源表见 [[reference/prefabs/winter-ornaments#获取渠道|冬宴挂饰获取渠道]]。[袋](../../../raw/current/scripts/prefabs/bundle.lua#L626-L658)、[注册](../../../raw/current/scripts/prefabs/bundle.lua#L698-L698)、[绿洲概率](../../../raw/current/scripts/prefabs/oasislake.lua#L195-L197)
- **蚁狮 Boss 掉落**：随机掉落池 `trinket_1/3/8/9` 权重 2、`antliontrinket` 权重 1，抽 2 项。[池](../../../raw/current/scripts/prefabs/antlion.lua#L475-L480)
- **棋子残骸（chessjunk）**：锤毁或修复完成都会调 `DropLoot`。共享表保证一件 `trinket_6`，再分别按基础概率 0.55 和 0.25 判定第二件 `trinket_6` 和一件 `trinket_1`，两项都可命中。有幸运来源时，低于 1 的概率会经过运气修正。[表](../../../raw/current/scripts/prefabs/chessjunk.lua#L30-L34)、[绑定](../../../raw/current/scripts/prefabs/chessjunk.lua#L199-L200)、[修复与锤毁](../../../raw/current/scripts/prefabs/chessjunk.lua#L80-L107)、[逐项判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)、[修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L183)
- **垃圾堆翻找（junk_pile／junk_pile_big）**：两种垃圾堆的翻找产出统一调 `junk_pile_common.SpawnJunkLoot`（[junk_pile.lua#L164-L166](../../../raw/current/scripts/prefabs/junk_pile.lua#L164-L166)、[junk_pile_big.lua#L32-L34](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L32-L34)）：每次触发从 ITEMS 加权表抽 1 件，`trinket_6` 权重 1（总 32，≈3.125%，[表](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L14-L26)），抽中即真实 `SpawnPrefab`，按拾取者状态 FlingItem 或直接入包（[生成](../../../raw/current/scripts/prefabs/junk_pile_common.lua#L64-L78)）；junk_pile_big 触发后有 0.25 天冷却（[计时](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L342-L345)）。trinket_6 的常驻来源之一，与棋子残骸并列。
- **海洋遗迹沉没宝箱**：`sunkenchest_oceanmonument` 场景脚本按 0.5 概率放 `trinket_4`。[场景](../../../raw/current/scripts/scenarios/sunkenchest_oceanmonument.lua#L80-L83)
- **冬季盛宴树礼物**：地面好礼固定 4 项。未挂满 8 格（`container:IsFull()`）时挂饰位出普通挂饰、并**另含一件杂件**（`PickRandomTrinket()`）；满 8 格时挂饰位为精美/节日各半、杂件位换成 `random_gift2` 高值表（[GetNiceWinterTreeGiftLoot](../../../raw/current/scripts/prefabs/winter_tree.lua#L360-L374)、[满格判定](../../../raw/current/scripts/prefabs/winter_tree.lua#L422)、[random_gift2](../../../raw/current/scripts/prefabs/winter_tree.lua#L340-L357)；来源表见 [[reference/prefabs/winter-ornaments#获取渠道|冬宴挂饰获取渠道]]）。
- **长袜与冬季盛宴蜡烛**：树发好礼时另逐只填空袜，每只袜子有一半机会调 `PickRandomTrinket()`，满树也能出。蜡烛结算成功且尚未到终奖时复用 `GetNiceWinterTreeGiftLoot(false)`，含一件杂件。终奖和冬宴惊喜树的真礼包传 `true`，改抽第二张表。[逐袜处理](../../../raw/current/scripts/prefabs/winter_tree.lua#L422-L440)、[空袜抽取](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L24-L50)、[蜡烛分档](../../../raw/current/scripts/prefabs/wintersfeastcandle.lua#L528-L541)、[蜡烛发奖](../../../raw/current/scripts/prefabs/wintersfeastcandle.lua#L343-L368)、[惊喜树](../../../raw/current/scripts/components/wintersurprisespawner.lua#L114-L124)
- **万圣落叶堆（leafpile）**：门禁在生成端——HN 活动＋秋季由 `leafpilemanager` 生成（关闭期逐步衰减、冬季跳过衰减）；**已生成的堆不重验活动**，秋转冬留存的堆仍按表掉落。扫整堆先按堆尺寸选一次档：trick 25%/15%/5%（随堆递减，`SIZE_ODDS_BIAS_PER_STAGE`）、treat 恒 60%、余数碎屑；treat 池权重 0.9（trinket 0.4、糖果 0.1、南瓜炸弹 0.3、挂饰 0.1）内 trinket 约 44.44%、挂饰约 11.11%，抽中即随机一枚 32–46 号；掉落只由清扫（`sweepable`→`OnSweepedFn`）与烧毁（`OnBurnt`，逐项产物统一换成灰烬）触发，`workable` 的完成回调 `OnWorkFinished` 只播碎裂并移除、不发掉落（`SetWorkAction(nil)` 不挂标准工作动作标签）。[生成门禁](../../../raw/current/scripts/components/leafpilemanager.lua#L136-L148)、[衰减与冬季](../../../raw/current/scripts/components/leafpilemanager.lua#L166-L179)、[整堆选档](../../../raw/current/scripts/prefabs/leafpile.lua#L160-L180)、[逐档概率](../../../raw/current/scripts/prefabs/leafpile.lua#L168-L183)、[概率表](../../../raw/current/scripts/tuning.lua#L9830-L9834)、[treat 池](../../../raw/current/scripts/prefabs/leafpile.lua#L81-L92)、[烧毁](../../../raw/current/scripts/prefabs/leafpile.lua#L272-L276)、[工作完成](../../../raw/current/scripts/prefabs/leafpile.lua#L428-L431)、[清扫入口](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437)
- **活动开启撒点补发**：HN 开启时 `specialeventsetup` 若世界内 32–46 号 ≤15 个（计数 `count > 15` 才跳过补发，[边界](../../../raw/current/scripts/components/specialeventsetup.lua#L47-L49)），每第 4 个地块（`i % 4 == 0`）各请求 5 个随机点位、逐点找空位落 1 枚即止——每地块最多补发 1 枚 HN 杂件/挂饰（跨年世界与首启都适用）。[撒点](../../../raw/current/scripts/components/specialeventsetup.lua#L35-L99)
- [[reference/prefabs/ancient_altar|遗迹祭坛（ancient_altar／ancient_altar_broken）]]：常驻产出路径，藏在拼名陷阱里——定义文件 altar_prototyper.lua 实际返回 `Prefab("ancient_altar")` 与 `Prefab("ancient_altar_broken")`（[返回](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L503-L504)），文件名≠实体名；祭坛由遗迹静态布局（[altar.lua#L130](../../../raw/current/scripts/map/static_layouts/altar.lua#L130-L130)、[brokenaltar.lua#L89](../../../raw/current/scripts/map/static_layouts/brokenaltar.lua#L89-L89)）与盔甲房房间布局（[room_armoury/one.lua#L114](../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/one.lua#L114-L114)）摆放，ANR 重造 retrofit 维护重生（[retrofitcavemap_anr.lua#L397-L410](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L397-L410)）。产出触发点三处、都进 `DoRandomThing`（[实现](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L167-L204)）：完整祭坛被锤（[complete_onhammered](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L327-L337)）、残破祭坛每次敲击（[broken_onworked](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L436-L441)、[SetOnWorkCallback](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L469-L469)）与残破祭坛敲毁（[broken_onhammered](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L423-L434)）——每次按 spawns 加权表抽项（`trinket` 权重 100，[L93](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L93-L93)），抽中按 `amt=4`（[actions](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L104-L104)）最多尝试 4 次。每次先找符合条件的可走落点，再取 `PickRandomTrinket()`，返回物名才经 `SpawnCritter` 排程落地（[落点与生成](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L192-L205)）；残破祭坛敲毁还走共享掉落表 `ancient_altar`（含 `trinket_6` 0.50，[表](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L55-L59)、[挂载](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L458-L459)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`tradable` | 金价链：猪王收 `goldvalue>0` 杂件后按值吐 `goldnugget`（每点 1 枚）并投 `tradefor` 清单（棋子草图）；糖果链见陷阱 | 主模拟；结算归主章节 | [[reference/prefabs/pig-currency]]（主章节）；[金价吐金](../../../raw/current/scripts/prefabs/pigking.lua#L74-L78)、[tradefor 投放](../../../raw/current/scripts/prefabs/pigking.lua#L80-L88) |
| 组件：`tradable`（蚁狮侧） | `rocktribute`＝`ceil(goldvalue/3)`（1–3）；蚁狮按贡值延长怒气计时（每点 `ANTLION_TRIBUTE_TO_RAGE_TIME`＝1/3 天，上限 6 天），`goldvalue>0` 的杂件谢礼是沙之石 | 主模拟；上贡链主章节 | [[reference/prefabs/townportaltalisman]]；[贡值结算](../../../raw/current/scripts/prefabs/antlion.lua#L141-L148)、[谢礼分支](../../../raw/current/scripts/prefabs/antlion.lua#L134-L139) |
| 组件：`reloaditem`＋`slingshotammo` 标签 | trinket_1 是弹弓弹药本体（弹体注册 `trinket_1_proj` 在 slingshotammo.lua，59.5 伤害） | 仅 trinket_1；主模拟挂组件 | [[reference/prefabs/slingshot-ammo]]；[EXTRA_DATA](../../../raw/current/scripts/prefabs/trinkets.lua#L80-L84)、[弹药定义](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1558-L1564) |
| 组件：`oceanfishingtackle` | trinket_8 作浮标（`BOBBER_PLUG`）、trinket_17 作勺形假饵（`SPOON_SPORK` 全时段） | 仅 8/17；主模拟 | [[reference/prefabs/oceanfishing-accessories]]；[浮标](../../../raw/current/scripts/prefabs/trinkets.lua#L70-L73)、[假饵](../../../raw/current/scripts/prefabs/trinkets.lua#L75-L78) |
| 组件：`bait` | 主模拟挂载；消费端是**陷阱**接口：`ACTIONS.BAIT` 经 `Trap:SetBait` 把诱饵绑到陷阱并摆到陷阱位置（[trap.lua L412-L425](../../../raw/current/scripts/components/trap.lua#L412-L425)、[动作](../../../raw/current/scripts/actions.lua#L1601-L1606)）；触发时先结算陷阱上绑定的诱饵（被吞或由偷饵者收走），否则在 2 格内找带 `bait` 的物品——目标是鼹鼠时认 `molebait`，未命中时再由 `eater:CanEat` 判可食——带 `eater` 的鼹鼠也走这层回退（[吞饵 L313-L336](../../../raw/current/scripts/components/trap.lua#L313-L336)）；海钓走 8/17 号的 `oceanfishingtackle`（见上行），与本组件无关 | 全家族 | [挂载](../../../raw/current/scripts/prefabs/trinkets.lua#L166) |
| 标签：`molebait` | 鼹鼠选饵还要 `IsMoleBait`（`bait` 组件或 `bell` 标签）——本族另挂 `bait` 组件，两个条件都满足；选中后经 `STEALMOLEBAIT` 把杂件偷进自己物品栏（已绑在陷阱上的先转 `Trap:BaitTaken`） | 全家族；鼹鼠 AI | 见 [[reference/prefabs/mole|鼹鼠]]；[选饵条件](../../../raw/current/scripts/brains/molebrain.lua#L56-L73)、[动作](../../../raw/current/scripts/actions.lua#L3733-L3739) |
| 标签：`cattoy` | 浣猫/小浣熊按 `PLAY_TAGS` 认作玩具互动 | 全家族；活动物 AI | 见 [[reference/prefabs/catcoon|浣猫]]；[消费](../../../raw/current/scripts/brains/catcoonbrain.lua#L24-L24) |
| 组件：`hauntable` | `MakeHauntableLaunchAndSmash(inst)` 设小冷却，复用 `OnHauntLaunch`。回调用 `LAUNCH_SPEED_SMALL` 弹飞、写 `HAUNT_TINY`，已落地时清落地状态，返回 `true` | 全家族；主模拟 | [挂载](../../../raw/current/scripts/prefabs/trinkets.lua#L164)、[工厂](../../../raw/current/scripts/standardcomponents.lua#L1098-L1102)、[共享回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| 数据：`scrapbook_anim` | 动画在公共端按序号播放，图鉴另记 `tostring(num)` | 仅主模拟且 `CREATING_SCRAPBOOK_DATA` 时写字段 | [动画](../../../raw/current/scripts/prefabs/trinkets.lua#L106-L108)、[图鉴字段](../../../raw/current/scripts/prefabs/trinkets.lua#L134-L136) |
| 资源：`anim/trinkets.zip` | 全家族共用 bank/build `trinkets`，动画名为序号字符串 | 单资源 | [声明](../../../raw/current/scripts/prefabs/trinkets.lua#L20-L23) |
| 关联 Prefab：cotl-trinket | 联动杂件：金价 8／贡值 6——独立文件直设两值（[cotl_trinket.lua L35-L37](../../../raw/current/scripts/prefabs/cotl_trinket.lua#L35-L37)），不走杂件族的 `ceil(金价/3)` 折算（按该式金价 8 只给 3）；上贡时 prefab 特判优先换三蓝图 | — | [[reference/prefabs/cotl-trinket]] |

## 常见陷阱与限制

- **金价表只有 37 项**：`TUNING.GOLD_VALUES.TRINKETS` 只定义 1–37 号，38–46 号取 `or 3` 回退——"所有杂件都有专属金价"不成立；猪王按实际金价每点恰吐 1 枚金块（[吐金循环](../../../raw/current/scripts/prefabs/pigking.lua#L74-L78)）：38–46 号（回退 3）、14 号（漏水的茶杯）与 23 号（鞋拔子）各 **3 枚**，17 号（弯曲的叉子）与 25 号（臭气制造器）各 **2 枚**（[表值](../../../raw/current/scripts/tuning.lua#L1979-L1990)、[回退](../../../raw/current/scripts/prefabs/trinkets.lua#L154)）。
- **万圣糖果是生成期条件值**：仅 32–46 号且**构造时**万圣活动开启才写 `halloweencandyvalue = 5`（活动期外生成的实体没有该值）；猪王也只在活动期结算糖果（`值 or 1 ＋ rand(2) ＋ 2`，穿戏服再加）。[写值](../../../raw/current/scripts/prefabs/trinkets.lua#L157-L161)、[结算](../../../raw/current/scripts/prefabs/pigking.lua#L90-L103)
- **32–46 号的三个产出点各自设门禁，可扫的留存堆可在活动外产出**：`PickRandomTrinket` 把 `[HALLOWEDNIGHTS_TINKET_START..END]`（32–46，[constants.lua#L1608-L1609](../../../raw/current/scripts/constants.lua#L1608-L1609)）在活动期外全部排除；固定表来源（漂浮物/湿袋等）也不含它们；脚本产出仅三路——落叶堆由 `leafpilemanager` 在 HN＋秋季生成（整堆选档；已生成且可扫的堆在活动外仍按表掉落，见[获取路径](#获取与入栏路径)）、活动开启撒点补发只在活动期、以及活动期的 `PickRandomTrinket` 池（坟墓、遗迹祭坛、冬树好礼函数和空长袜）。[排除](../../../raw/current/scripts/prefabs/trinkets.lua#L10-L11)
- **作祟不摔碎**：新版 `MakeHauntableLaunchAndSmash` 只收实体，旧的概率、速度和冷却实参不再生效。它和 `MakeHauntableLaunch` 注册同一个回调。[两个工厂](../../../raw/current/scripts/standardcomponents.lua#L1092-L1102)
- **图鉴 deps 不是产出证据（垃圾堆是例外）**：`scrapbookdata.lua` 的 `deps` 字段（如 sunkenchest 列出十余种杂件）是图鉴展示依赖，不是掉落表——实际场景脚本只放 `trinket_4`（[场景实值](../../../raw/current/scripts/scenarios/sunkenchest_oceanmonument.lua#L80-L83)）；但 junk_pile_big deps 的 `trinket_6`（[deps](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L741-L742)）恰好对应真实掉落（每次翻找约 3.125%，见[获取路径](#获取与入栏路径)垃圾堆条目）。
- [[reference/prefabs/lost-toys#十种遗失玩具|小惊吓的遗失玩具]] 有十个独立注册。`lost_toy_N` 的编号为 1、2、7、10、11、14、18、19、42、43，任务实体共用同号 `trinket_N` 的动画。[编号表](../../../raw/current/scripts/prefabs/lost_toys.lua#L6-L18)、[动画](../../../raw/current/scripts/prefabs/lost_toys.lua#L64-L71)、[注册](../../../raw/current/scripts/prefabs/lost_toys.lua#L99-L107)

## 验证记录

- 2026-11-21，Steam build 26474873。复核联动杂件独立配置的金价字段与贡值，补来源声明。

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `trinkets.lua` 全文（185 行）、`constants.lua` 事件与 NUM_TRINKETS、`tuning.lua` 金价表与堆叠/弹药数值、`pigking.lua` 交易结算与发奖段、`antlion.lua` 上贡与掉落段、`mound.lua`/`tumbleweed.lua`/`oceanfishableflotsam.lua`/`bundle.lua`（湿袋）/`chessjunk.lua`/`junk_pile_common.lua`/`winter_tree.lua`/`altar_prototyper.lua`/`leafpile.lua`/`leafpilemanager.lua`/`specialeventsetup.lua`/`sunkenchest_oceanmonument.lua` 产出段、`slingshotammo.lua` trinket_1 段、`trap.lua` 诱饵接口与 `actions.lua` `BAIT`/`STEALMOLEBAIT`、`molebrain.lua`/`catcoonbrain.lua` 标签消费行、`standardcomponents.lua` 作祟工厂；46 个名称键逐条读 po。`PickRandomTrinket` 调用方与 `"trinket_"` 动态拼名按全 scripts 检索（mound/altar_prototyper/winter_tree 三调用方＋leafpile/specialeventsetup 两活动产出点）；`ancient_altar`/`junk_pile` 两键另按拼名反查（altar_prototyper 注册 ancient_altar/ancient_altar_broken、三处布局落点与 retrofit 重生段）。 2026-11-21，Steam build `26474873`。复核损坏与完好伪科学站触发杂物时的抽取次数、有效偏移及非空选名门槛。
- 未覆盖：垃圾堆翻找的触发时机细节（junk_pile 分级 pickable 链）、图鉴 scrapbook 特殊字段、落叶堆尺寸成长与 trick spook 替换细节、各产出点完整概率展开（浮水默认参数等）。
- 游戏运行：未运行。金价/贡值/堆叠等均为源码值。

相关：[[reference/prefabs/pig-currency|猪王货币]]、[[reference/prefabs/townportaltalisman|沙之石（蚁狮上贡链）]]、[[reference/prefabs/antliontrinket|沙滩玩具]]、[[reference/prefabs/slingshot-ammo|弹弓弹药]]、[[reference/prefabs/oceanfishing-accessories|海钓具]]、[[reference/prefabs/cannonball|炮弹（B17 已引用 trinket_1）]]。

返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|Prefab 索引]]。

- 2026-12-20 按 Steam buildid 27519578 核对。编号动画仍共用，scrapbook_anim 仅在主模拟生成图鉴时写。作祟只弹飞。出鬼未成才抽坟墓物品，长袜另有一半机会出杂件，蜡烛终奖与惊喜树真包除外。仅静态核对，未实机测试。
