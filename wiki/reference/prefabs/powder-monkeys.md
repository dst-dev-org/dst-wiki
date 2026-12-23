---
title: "海盗猴（火药猴与大副）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查火药猴从猴屋、猴岛传送门或海盗船出场的差别、大副的船只指令、受击索敌、香蕉交换与死亡掉落。"
aliases: ["powder_monkey", "prime_mate", "Powder Monkey", "Prime Mate", "火药猴", "大副", "海盗猴", "海盗猴掉落"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/powdermonkey.lua", "prefabs/primemate.lua", "prefabs/monkeyhut.lua", "prefabs/monkeyisland_portal.lua", "prefabs/boatrace_primemate.lua", "components/piratespawner.lua", "components/boatcrew.lua", "components/combat.lua", "components/lootdropper.lua", "brains/powdermonkeybrain.lua", "brains/primematebrain.lua", "stategraphs/SGpowdermonkey.lua", "stategraphs/SGprimemate.lua", "prefabs/corpses_defs.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海盗猴（火药猴与大副）

## 快速判断

- 火药猴 `powder_monkey` 是猴屋普通和应急住客，也可编入海盗船。主模拟装[[reference/stategraphs/SGpowdermonkey|火药猴状态图]]和[[reference/mechanisms/ai/powdermonkeybrain|火药猴行为树]]，另装 `embarker` 并允许平台跳跃。基础生命 200、伤害 20、步速 7，攻击距离参数 3、周期 2 秒。 [注册、装配](../../../raw/current/scripts/prefabs/powdermonkey.lua#L283-L358) · [猴屋接线](../../../raw/current/scripts/prefabs/monkeyhut.lua#L333-L346) · [基础数值](../../../raw/current/scripts/tuning.lua#L2420-L2424) · [共用数值](../../../raw/current/scripts/tuning.lua#L6715-L6719) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L350065-L350067)
- 大副 `prime_mate` 是海盗船长，使用自己的[[reference/stategraphs/SGprimemate|大副状态图]]和[[reference/mechanisms/ai/primematebrain|大副行为树]]。生命 350，步速为火药猴的一半，沿用距离参数 3，攻击周期 1 秒。构造后再次把默认攻击伤害设为 0，有武器时走通用武器伤害。竞速大副 `boatrace_primemate` 由另一个工厂注册。 [注册、装配](../../../raw/current/scripts/prefabs/primemate.lua#L345-L405) · [基础数值](../../../raw/current/scripts/tuning.lua#L2420-L2424) · [共用数值](../../../raw/current/scripts/tuning.lua#L6715-L6719) · [武器结算](../../../raw/current/scripts/components/combat.lua#L1059-L1090) · [竞速注册](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L264) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L350080-L350082)

## 火药猴的猴屋与礼物

- [[reference/prefabs/monkeyhut|猴屋]]的放出回调给火药猴一把[[reference/prefabs/cutless|弯刀]]，并独立抽取 30% 的海盗头巾。回调在落点无平台且住客也没有有效地面时溅水移除。归巢回调在猴屋未烧毁时请求世界生成器藏货。派送要求当前能取得[[reference/prefabs/pirate_stash|海盗藏匿处]]。处理时，普通的私人物品会被移除，带 `irreplaceable` 的物品从库存放到地面。 [放出装备和落点](../../../raw/current/scripts/prefabs/monkeyhut.lua#L68-L99) · [归巢](../../../raw/current/scripts/prefabs/monkeyhut.lua#L101-L115) · [藏货边界](../../../raw/current/scripts/components/piratespawner.lua#L21-L73) · [转交](../../../raw/current/scripts/components/piratespawner.lua#L549-L551)
- 没有船员组件的火药猴，可以从自己库存挑带 `monkeyqueenbribe` 的物品向[[reference/prefabs/monkeyqueen|月亮码头女王]]提出给予动作。女王端处理收礼及回礼。女王的 `right_of_passage` 只在行为树开始从角色背包选偷窃对象前查询，地面拾取及船员搜箱在它前面。火药猴收到生、熟洞穴香蕉会发出 `victory` 事件。火药猴吃素，进食时若找不到粪便，或找到的一堆少于 3，才尝试向库存放 1 个粪便。 [赠礼候选](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L471-L489) · [偷窃门禁](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L225-L289) · [香蕉事件](../../../raw/current/scripts/prefabs/powdermonkey.lua#L163-L169) · [进食奖励](../../../raw/current/scripts/prefabs/powdermonkey.lua#L33-L46) · [饮食接线](../../../raw/current/scripts/prefabs/powdermonkey.lua#L305-L307)

- [[reference/prefabs/monkey-island-landmarks|猴岛传送门]]可以在周期吐物时按权重直接生成火药猴，成功后加入周期产物表。突发事件清单只在 `TUNING.MONKEYISLAND_PORTAL_POWDERMONKEYWEIGHT > 0` 时排一次火药猴，不加入此表。火药猴有 `embarker`，两路都把它放到门上方，再令它朝门附近开始跳跃；此处没有猴屋配装或船员登记的接线。 [产物表](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L37-L46) · [周期门及添加](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L140-L157) · [周期到期分支](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L184-L194) · [事件生成和排程](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L205-L253) · [跳出](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L117-L138)

## 海盗船派生与大副发令

- [[reference/components/piratespawner|海盗生成器]]造 `boat_pirate` 后，给大副挂 `crewmember` 并在[[reference/components/boatcrew|boatcrew]]登记为船长。大副随身带两份树果酱 `treegrowthsolution`、战桨、船长的三角帽和[[reference/prefabs/stash-map|海盗地图]]。同行火药猴也会登记并发弯刀、海盗头巾。按平均玩家天数的 <15／15–<30／30–<60／≥60 档，火药猴基数分别为 2／2／3／4；第一项幸运检定四档都能添 1，第二项仅中间两档能再添 1。此处按船的出场配置，猴屋无需这个船员组件。 [装配船员](../../../raw/current/scripts/components/piratespawner.lua#L153-L175) · [建船与配装](../../../raw/current/scripts/components/piratespawner.lua#L283-L353) · [战桨译名](../../../raw/current/scripts/languages/chinese_s.po#L349020-L349022) · [两种帽子译名](../../../raw/current/scripts/languages/chinese_s.po#L348365-L348372) · [海盗地图译名](../../../raw/current/scripts/languages/chinese_s.po#L352819-L352822) · [登记实写](../../../raw/current/scripts/components/boatcrew.lua#L198-L225)
- 大副每秒尝试发令，要求自己当时确实站在登记的船上且该船仍有控制器。送达状态下船离目的地严格小于 4 才清目标并改为搜猎。搜猎先遍历周围 40 内的其他船，按平台上每个玩家标签计 10、物品标签计 1，选择首个得最高正分的候选，随后清旧目标，找到新船才设置并发 `command`。其余状态挑有己方船员的其他平台，比较距离时没有更新最小值，实际留下遍历中最后一个平方距离小于 999999 的候选。 [计分和命令](../../../raw/current/scripts/prefabs/primemate.lua#L160-L237) · [周期](../../../raw/current/scripts/prefabs/primemate.lua#L384-L400)
- 大副收到船的 `abandon_ship` 事件后排 0.3 至不足 1.8 秒才写弃船标记，行为树也另查它当前所在平台是否已死。海盗船消失回调可先尝试藏走平台上仍在的海盗携带物，再直接移除海盗。两种猴的跳船、溺水及死亡处理分见各自状态图。 [大副回调与接线](../../../raw/current/scripts/prefabs/primemate.lua#L239-L241) · [监听](../../../raw/current/scripts/prefabs/primemate.lua#L387-L393) · [平台检查](../../../raw/current/scripts/brains/primematebrain.lua#L157-L181) · [消失清理](../../../raw/current/scripts/components/piratespawner.lua#L93-L107)

## 仇恨、随身物品与掉落

- 两者受击都会先尝试把攻击者设为目标，并给半径 30 内每个有战斗组件的其他猴标签对象建议该目标。自己和每个接到建议的对象都各重排整数 55～65 秒的清目标任务，计时到点清的是届时持有的目标。火药猴的周期重选回调返回空，装了船员组件后其本体留敌回调放行。大副每秒搜半径 20 内与自己共处同一非空平台、可索敌的非猴候选，本体留敌回调恒真。两者都有战斗组件的外层有效性、进出场及可受击门禁。 [火药猴](../../../raw/current/scripts/prefabs/powdermonkey.lua#L48-L80) · [大副](../../../raw/current/scripts/prefabs/primemate.lua#L46-L96) · [大副时钟](../../../raw/current/scripts/prefabs/primemate.lua#L357-L365) · [建议](../../../raw/current/scripts/components/combat.lua#L232-L238) · [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 两者捡到头部装备且头槽当时为空，可排零延时佩戴，在回调中重查物品是否有效且已归自己。私人物品标签随匹配的库存和装备槽存读，收到 `dropitem` 会清掉物品上的该标签。火药猴的共享概率表给 1 份小肉。大副的共享概率表给 1 份肉，大副还以 20% 基础概率掉落香蕉奶昔，有效死亡施害者的运气可修正此概率。两者均在实体死亡回调另外生成并放落一枚诅咒饰品。退场时直接 `Remove` 的分支只执行其各自的库存处理。尸体由两图及通用尸体定义接手。 [火药猴物品](../../../raw/current/scripts/prefabs/powdermonkey.lua#L82-L143) · [火药猴表](../../../raw/current/scripts/prefabs/powdermonkey.lua#L28-L31) · [火药猴饰品](../../../raw/current/scripts/prefabs/powdermonkey.lua#L158-L161) · [大副物品](../../../raw/current/scripts/prefabs/primemate.lua#L98-L158) · [大副表](../../../raw/current/scripts/prefabs/primemate.lua#L40-L44) · [大副饰品](../../../raw/current/scripts/prefabs/primemate.lua#L275-L278) · [运气修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [概率抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) · [跳水处理](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L416-L426) · [大副跳水](../../../raw/current/scripts/stategraphs/SGprimemate.lua#L247-L258) · [火药猴尸体设置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L942-L952) · [大副尸体设置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L536-L547)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。传送门突发事件仅在火药猴权重为正时排一只，周期吐物另按权重抽取。仅静态核对，未实机测试。
- Steam build 26474873 静态核对两种注册、住客、传送门和船员派生、仇恨、个体库存、掉落与退场。竞速大副、女王完整回礼表、世界生成器的海盗袭击概率与藏货表由各自对象承接。本页未做实机验证。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
