---
title: "陷阱、工具与信号（暂行索引）"
created: "2026-11-14"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 陷阱、工具与信号（暂行索引）

陷阱与地雷四件、木工台锯片、万圣南瓜雕刻刀、剃刀、针线包、牛角与幸运哨子、韦伯蜘蛛道具。耕地机（farm_plow、farm_plow_item）属农业设施，登记在 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]；放置器（trap_teeth_placer、beemine_placer、trap_bramble_placer）与麦斯威尔变体（trap_teeth_maxwell、beemine_maxwell）随各页正文承载。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/traps|陷阱与捕鸟陷阱（trap、birdtrap）]] | 共用一个 trap 组件：trap 认 `canbetrapped`＋目标侧 `trappable`，birdtrap 认 `bird` 并做 build 符号切换、`trappedbuild` 存读与离屏补捕；8 次耐久，捕获按目标类型换成掉落物，丢弃即布防、拾起即撤防，不走部署包 | 陷阱、捕鸟陷阱、兔子陷阱、抓兔子、捕鸟器、新捕鸟陷阱、篮子陷阱、不锈钢陷阱 / active |
| [[reference/prefabs/trap-teeth|犬牙陷阱（trap_teeth、trap_teeth_maxwell）]] | mine 组件伤害地雷：普通版 10 次、60 点单目标、半径 1.5、按玩家阵营过滤，触发即伤害并扣 1 次，耗尽留 3 秒残骸；麦斯威尔的犬牙陷阱 1 次、对齐全开、残骸约 4.25 秒，仅世界布景 | 犬牙陷阱、尖牙陷阱、麦斯威尔的犬牙陷阱、地雷陷阱、玫瑰尖刺陷阱、虎牙陷阱 / active |
| [[reference/prefabs/beemine|蜜蜂地雷（beemine、beemine_maxwell）]] | mine 组件阵营地雷：普通版半径 3、无耐久、两版都可锤拆且只引爆不掉材料；触发后 9 帧先判触发时捕获的目标，为空或失效则在 25 格内兜底，找到才尝试生成 4 只 bee；有选中目标就由地雷给目标发一次 coveredinbees（生成全失败或个体无 combat 也发），SetTarget 只逐只给生成成功且有 combat 的个体；找不到目标则既不生成也不发事件；布防/弹起后每 4~5 秒摇铃；麦斯威尔的蚊子陷阱改生成 mosquito、不可入栏 | 蜜蜂地雷、麦斯威尔的蚊子陷阱、蚊子陷阱、蜂雷、你要蜜蜂地雷吗？、爆炸蜜蜂罐 / active |
| [[reference/prefabs/bramble-trap|荆棘陷阱（trap_bramble）]] | 沃姆伍德专属：mine＋finiteuses 双组件，触发后以触发点快照为准，11 帧任务挂在陷阱实例上，实例仍存在才在快照点生成 bramblefx_trap 穿刺环结算 40 点（提前 Remove 会取消）；本体不直接扣血，10 次耐久每次触发扣 1，无锤拆路径 | 荆棘陷阱、沃姆伍德陷阱、荆棘地雷 / active |
| [[reference/prefabs/carpentry-blade|月光玻璃锯片（carpentry_blade_moonglass）]] | MakeBlade 为文件局部工厂、单注册：material 拼出注册名与 build_override，只作锯马刀片装配件；交入按 carpentry_blade 标签收件并整体替换科技树；取回或拒收退件时 prototyper 仍在才写回默认 CARPENTRY_STATION，prototyper 为 nil 只能清 build_override；不堆叠、不可装备、落水即沉，加材质需自带工厂与科技树 | carpentry_blade_moonglass、carpentry_blades、月光玻璃锯片、锯片、木工台刀片 / active |
| [[reference/prefabs/pumpkin-carvers|南瓜雕刻刀三件套（pumpkincarver1/2/3）]] | MakeCarver 循环工厂按 NUM_HALLOWEEN_PUMPKINCARVERS=3 展开为南瓜勺／南瓜刀／南瓜锯：共用动画包，实显名不同而检视台词共用 DESCRIBE 键，可雕图形按背包里的三件原版注册汇总；万圣夜只限制四种获取来源（猪王交易、鱼人王交易、掘坟、布景），无制作配方，拆解只返南瓜籽＋燧石，使用与拆解不查活动 | pumpkincarver1、pumpkincarver2、pumpkincarver3、南瓜勺、南瓜刀、南瓜锯、南瓜雕刻刀 / active |
| [[reference/prefabs/razor|剃刀（razor）]] | 只挂 shaver 组件当动作标记：对带 bearded 的对象出 SHAVE；候选除 bearded＋未骑乘外，蛛巢还要求操作者带 spiderwhisperer；执行门禁在目标侧（beard 先拒 bits==0；伍迪 bits>0 才进 CanShaveTest，自剃 REFUSE、剃他人无原因；牛需睡且无主或主人匹配；蛛巢拒死亡／着火／冰冻；海草需可收获）；自带 donotautopick、无耐久、可重复使用。剃刀皮肤与漂浮外观 | razor、剃刀、Razor、剃须刀、刮胡子、剃毛 / active |
| [[reference/prefabs/sewing-kit|针线包（sewing_kit）]] | 5 次 finiteuses 的手工缝补工具：对带 needssewing 的 fueled USAGE 目标提交 5 个游戏日燃料量，实际净回补受目标剩余空间封顶；末次仍提交完整增量、工具照常耗尽，扣 1 次并推 repair 事件与成就；获取含配方／蓝图／沉船宝箱（二选一后 0.66 给 1 件）／冬宴／花瓶／舞台猎犬；与可靠的胶布分工（次数 vs 堆叠） | sewing_kit、sewingkit、针线包、Sewing Kit、缝纫包、缝补工具 / active |
| [[reference/prefabs/horns-and-whistles|牛角与幸运哨子（horn／houndwhistle）]] | instrument→Hear 广播：牛角对半径内成年皮弗娄牛逐只（含同群成员）尝试加跟随并加忠诚时间，受 5 只上限与各牛 maxfollowtime 双重截断（净增＝结算后剩余−已有剩余，已有 25 秒加 20 秒、上限 30 只增 5 秒）；幸运哨子只对通过门禁的猎犬／座狼清目标、尝试加跟随并排 heardwhistle（lunar_aligned／statue 首层即退，无 SG 不排事件，跟随另受 follower／moonbeast／5 只上限约束；成年座狼无法跟随，进不进 howl 由 SG 判）；含演奏广播与跟随机制主章节 | horn、houndwhistle、牛角、幸运哨子、Beefalo Horn、Lucky Whistle、吹牛角、狗哨 / active |
| [[reference/prefabs/spider-items|韦伯的蜘蛛道具（spider_whistle／spider_repellent／spiderden_bedazzler）]] | 韦伯专属三件：口哨经 followerherder 翻转随从 hostile、召集半径 16 内带 spiderden／spidercocoon 的巢体（spiderden 三阶段、moonspiderden、dropperweb、spiderhole、海茧）并给睡眠蜘蛛与蜘蛛随从上 buff；驱赶盒子先对带 spider 标签的普通随从无距离限制地 StopFollowing（neverexpire 直接返回），再对物品周围 8 格内带 spider、有 combat、当前有目标且不在 ignore_tags（默认含 spiderqueen）的实体清空目标（硬编码 10 次，TUNING 常量零消费者）；装饰套装给单个蛛巢挂每秒安抚（离开范围只是不再续期）。三件都用默认 100 点耐久＋SetUseAmount，正常候选只对 spiderwhisperer 投放 | spider_whistle、spider_repellent、spiderden_bedazzler、韦伯口哨、驱赶盒子、蛛巢装饰套装 / active |

返回 [[index/reference/prefabs/index|Prefab 索引]]。
