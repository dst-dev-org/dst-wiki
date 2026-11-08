---
title: "大霜鲨（sharkboi）"
created: "2026-11-22"
updated: "2026-11-29"
type: prefab
summary: "查大霜鲨从冰钓洞召出、开战缩冰、1 点生命投降后换鱼和退场清理，以及竞技场外圈冰块与独立水上实体。"
aliases: ["sharkboi", "sharkboi_ice_hazard", "sharkboi_water", "大霜鲨", "Frostjaw", "大霜鲨怎么召唤", "大霜鲨怎么打", "大霜鲨投降", "大霜鲨换腿靴", "大霜鲨怎么退场", "大霜鲨外圈冰块", "大霜鲨水上实体"]
tags: [prefab, creature, loot, lifecycle]
dst_build: "steam-buildid:27075228"
sources: ["prefabs/sharkboi.lua", "components/sharkboimanager.lua", "prefabs/forest.lua", "prefabs/icefishing_hole.lua", "prefabs/oceanfishingbobber.lua", "stategraphs/SGsharkboi.lua", "brains/sharkboibrain.lua", "prefabs/sharkboi_icespike.lua", "prefabs/sharkboi_ice_hazard.lua", "prefabs/sharkboi_water.lua", "stategraphs/SGsharkboi_water.lua", "brains/sharkboi_waterbrain.lua", "prefabs/wake_small.lua", "components/boatphysics.lua", "components/health.lua", "components/combat.lua", "components/trader.lua", "components/named.lua", "components/named_replica.lua", "simutil.lua", "standardcomponents.lua", "strings.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 大霜鲨（sharkboi）

## 快速判断

- 大霜鲨是地表海冰竞技场的首领，原版从中心冰钓洞累计收鱼触发。查[生成与缩冰](#生成与缩冰)。[收鱼回调](../../../raw/current/scripts/components/sharkboimanager.lua#L440-L459)
- 查出刺与冲锋的伤害分工见[冰刺、冲锋与冰场装饰](#冰刺冲锋与冰场装饰)。出招门禁和执行帧在 [[reference/stategraphs/SGsharkboi|状态图]]，追击、面向与交易优先级在 [[reference/mechanisms/ai/sharkboibrain|行为树]]。[主模拟装配](../../../raw/current/scripts/prefabs/sharkboi.lua#L778-L787)
- 常规战斗以投降结束。商人继续使用原实体，每只默认可结算五次海鱼交易。竞技场清理等最后一只在册大霜鲨移除。查[投降、换鱼与结算](#投降换鱼与结算)和[退场与清场](#退场与清场)。[生命下限](../../../raw/current/scripts/prefabs/sharkboi.lua#L755-L758)、[商人装配](../../../raw/current/scripts/prefabs/sharkboi.lua#L316-L331)、[移除监听](../../../raw/current/scripts/components/sharkboimanager.lua#L534-L541)
- 管理器在建场时铺设可采矿的[竞技场外圈冰块](#竞技场外圈冰块)，战斗时由本体状态图召唤双列冰刺。[独立水上实体](#独立水上实体)使用自己的游水状态图和行为树。

## 注册与构造

| 注册名／形态 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sharkboi`（大霜鲨） | `fn` 先建联网实体、巨型生物碰撞、动画和 `talker`，再建 `finmode` 并 `SetPristine`。战斗、移动、动态交易及 SG／Brain 在主模拟处理。 | `STRINGS.NAMES.SHARKBOI` 为简中种名「大霜鲨」。主模拟另外从 `STRINGS.SHARKBOINAMES` 给个体抽名，例如「史蒂夫」。[注册](../../../raw/current/scripts/prefabs/sharkboi.lua#L804)、[共同构造与分端](../../../raw/current/scripts/prefabs/sharkboi.lua#L661-L725)、[种名](../../../raw/current/scripts/languages/chinese_s.po#L349395-L349397)、[名字池](../../../raw/current/scripts/strings.lua#L9428-L9436)、[个体译名例](../../../raw/current/scripts/languages/chinese_s.po#L364955-L364957) |
| 战斗鳍态与投降后的商人 | 鳍态由 `fin` 状态标签的进入与退出触发。投降后在原实体加 `trader` 并给 `notarget`。 | 鳍态切八面向、改变体型参数与移动速度、开启生命无敌并重启普攻冷却，离鳍态恢复站立参数。[切态](../../../raw/current/scripts/prefabs/sharkboi.lua#L76-L125)、[商人](../../../raw/current/scripts/prefabs/sharkboi.lua#L316-L331) |
| `sharkboi_ice_hazard` 竞技场外圈冰块 | 联网海上障碍，使用迷你冰川资源、碰撞和地图图标，主模拟安装计时、采矿与掉落组件。 | 工厂覆盖名称为 `rock_ice`，冰块可见时用简中名「迷你冰川」。同步显示逻辑对隐藏阶段改用「融化的迷你冰川」，主模拟实际退至隐藏阶段时立即移除。[显示分支](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L61-L87)、[隐藏阶段移除](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L147-L158)、[装配与注册](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L302-L411)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L348835-L348842) |
| `sharkboi_water` 独立水上实体 | 联网游水实体，客户端复用本体外观资源与气泡；主模拟装 `named`、`inspectable`、`locomotor` 和水上专用状态图与 Brain。 | 「独立水上实体」是职责描述，简中 PO 未命中独立种名键。实际可抽取与首领相同的 `STRINGS.SHARKBOINAMES` 个体名。[工厂与注册](../../../raw/current/scripts/prefabs/sharkboi_water.lua#L14-L87)、[个体译名例](../../../raw/current/scripts/languages/chinese_s.po#L364955-L364957) |

## 关联机制导航

| 类型／对象 | 本体如何使用 | Wiki／源码入口及证据 |
|---|---|---|
| `health`、`combat`、`grouptargeter`、`timer` | 8000 最大生命，生命下限 1。无武器战斗基础伤害 75，对适用目标乘玩家系数 0.5，再走相应战斗结算。普攻期 3 秒，战斗组件近战范围 4.5。`combat` 每 3 秒调用重选钩子，分组名单和冷却见行为树页的选敌与追击。 | [[reference/components/health#关键接口|生命组件]]、[[reference/components/combat#伤害与事件顺序|伤害结算]]、[[reference/mechanisms/ai/sharkboibrain#选敌与追击|选敌与追击]]。[构造](../../../raw/current/scripts/prefabs/sharkboi.lua#L755-L773)、[伤害系数消费](../../../raw/current/scripts/components/combat.lua#L876-L902)、[数值](../../../raw/current/scripts/tuning.lua#L6977-L6993) |
| `locomotor`、`sleeper`、`freezable`、`explosiveresist`、`teleportedoverride` | 移动交给 SG。`sleeper` 抗性 4，睡醒测试分别返回假和真。冻抗由大生物 helper 添加后设为 4。`explosiveresist` 使用组件默认构造，传送目标回调向竞技场管理器查可走偏移。 | [[reference/components/freezable#积累冻结与两段解冻|冻结流程]]、[[reference/components/teleportedoverride|传送目的地覆盖]]。[测试](../../../raw/current/scripts/prefabs/sharkboi.lua#L280-L286)、[挂载](../../../raw/current/scripts/prefabs/sharkboi.lua#L745-L780)、[冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L353-L359)、[传送回调](../../../raw/current/scripts/prefabs/sharkboi.lua#L128-L135) |
| `talker`、`named`、`inspectable`、`trader` | `talker` 先在共同段建聊天气泡，主模拟设置发声回调并随状态抑制对白。`named` 个体名通过同名 replica 同步。`inspectable` 为主模拟构造项，`trader` 由 `MakeTrader` 在败后按需加。 | [[reference/components/talker|对白组件]]、[[reference/components/named|命名组件]]、[[reference/components/trader|交易组件]]。[构造](../../../raw/current/scripts/prefabs/sharkboi.lua#L694-L735)、[命名写回](../../../raw/current/scripts/components/named.lua#L9-L19)、[副本接收](../../../raw/current/scripts/components/named_replica.lua#L1-L26)、[商人](../../../raw/current/scripts/prefabs/sharkboi.lua#L316-L331) |
| `finmode` 与战斗音乐 | 远端 `finmodedirty` 用于更新物理半径覆盖。非专用端每秒检查敌意与本地玩家位置，竞技场内经世界网络助手判双方是否同场，场外分支按距离管理触发。 | [[reference/components/sharkboimanagerhelper|竞技场网络助手]]。[半径](../../../raw/current/scripts/prefabs/sharkboi.lua#L45-L56)、[音乐消费者](../../../raw/current/scripts/prefabs/sharkboi.lua#L637-L657)、[分端接线](../../../raw/current/scripts/prefabs/sharkboi.lua#L704-L718) |
| SG／Brain 与资源 | `SetStateGraph("SGsharkboi")` 执行动画、判伤与投降，`brains/sharkboibrain` 提供行为选择。同一工厂用 `sharkboi` 动画 bank、`sharkboi_build` build，另声明眉、鬃和动作资源。 | [[reference/stategraphs/SGsharkboi|状态图]]、[[reference/mechanisms/ai/sharkboibrain|行为树]]。[装配](../../../raw/current/scripts/prefabs/sharkboi.lua#L778-L787)、[资源](../../../raw/current/scripts/prefabs/sharkboi.lua#L1-L9)、[动画初始化](../../../raw/current/scripts/prefabs/sharkboi.lua#L687-L692) |
| 海冰竞技场、出刺与攻击表现 | 管理器造冰钓洞 `icefishing_hole` 和[竞技场外圈冰块](#竞技场外圈冰块)。本体状态图召唤出刺排程和五种攻击表现。 | [[reference/components/sharkboimanager#关键流程|竞技场周期]]、[[reference/prefabs/icefishing-hole|冰钓洞]]、[[reference/prefabs/sharkboi-icespike|战斗冰刺]]、[[reference/prefabs/sharkboi_swipe_fx|攻击冰面特效]]。[场地布置](../../../raw/current/scripts/components/sharkboimanager.lua#L608-L637)、[冰钓洞工厂](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L117-L146)、[召刺](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1120-L1132)、[攻击表现调用](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L389-L442) |

## 生成与缩冰

1. 地表 `forest` 在主模拟安装 `oceanicemanager` 后安装 `sharkboimanager`。尺寸事件触发海面选址。管理器从找到的海上候选点选择场地，铺海冰并在完成布置时生成中心[[reference/prefabs/icefishing-hole#放置与收鱼|冰钓洞]]。竞技场初始半径按是否冬季取最大或最小。[世界装配](../../../raw/current/scripts/prefabs/forest.lua#L708-L709)、[尺寸入口](../../../raw/current/scripts/components/sharkboimanager.lua#L891-L894)、[候选与找点](../../../raw/current/scripts/components/sharkboimanager.lua#L696-L739)、[半径](../../../raw/current/scripts/components/sharkboimanager.lua#L130-L142)、[铺冰](../../../raw/current/scripts/components/sharkboimanager.lua#L647-L666)、[建冰洞](../../../raw/current/scripts/components/sharkboimanager.lua#L608-L612)
2. 海钓浮标的落点找到了冰洞这样的虚拟海面时，向该对象发送 `startfishinginvirtualocean`，管理器收到后监听钓手的 `fishcaught`。计数属于竞技场，默认达到 3 的倍数且允许生成、竞技场仍为 `CREATEDARENA` 时转 `BOSSSPAWNED`。在冰洞位置召出一只，无洞时用场地中心，直接进 `spawn`，登记在册并保留现有冰洞。`BOSSSPAWNED` 时再收足 3 条的追加召唤调用当前被注释。[起钓事件](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L39-L59)、[钓手接线](../../../raw/current/scripts/components/sharkboimanager.lua#L495-L505)、[计数与生成门禁](../../../raw/current/scripts/components/sharkboimanager.lua#L440-L459)、[默认配置](../../../raw/current/scripts/tuning.lua#L6998-L7008)、[登记与追踪](../../../raw/current/scripts/components/sharkboimanager.lua#L413-L429)、[出场入口](../../../raw/current/scripts/components/sharkboimanager.lua#L560-L565)
3. 在册首领的 `attacked` 带玩家或其跟随者作为攻击者，且场地仍是 `BOSSSPAWNED`，管理器才切 `BOSSFIGHTING`、移除冰洞并启动缩冰。战斗阶段默认每 2 秒尝试把半径减 0.1，最小为 `2.5 * TILE_SCALE`，实际冰瓦提交给 `oceanicemanager` 的破坏队列。本体还监听自己的 `attacked` 以决定敌意与战斗目标。[开战门禁](../../../raw/current/scripts/components/sharkboimanager.lua#L516-L532)、[场地副作用](../../../raw/current/scripts/components/sharkboimanager.lua#L199-L209)、[半径](../../../raw/current/scripts/components/sharkboimanager.lua#L40-L42)、[缩冰](../../../raw/current/scripts/components/sharkboimanager.lua#L130-L139)、[任务](../../../raw/current/scripts/components/sharkboimanager.lua#L228-L249)、[冰瓦队列](../../../raw/current/scripts/components/sharkboimanager.lua#L639-L645)、[本体受击](../../../raw/current/scripts/prefabs/sharkboi.lua#L249-L262)

## 冰刺、冲锋与冰场装饰

- 状态图 `ice_summon` 第 35 帧在身前生成 `sharkboi_icetunnel_fx`。排程实体分两列生成 `sharkboi_icespike`，冰刺自己的出地回调判玩家击退、场地物处理与散物抛射，对玩家不直接下达生命伤害。已经生成的冰刺各自持有采矿与掉落逻辑。详见 [[reference/prefabs/sharkboi-icespike#双列出刺排程|双列出刺排程]]。[召唤](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1120-L1132)、[出刺工厂链](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L386-L393)、[玩家与散物分支](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L104-L156)、[采矿接入](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L340-L352)
- 紧随召刺的鱼雷冲锋由大霜鲨自己的状态图逐次扫描合格实体，再交 `combat:DoAttack` 等分支处理，可破坏范围内已能采矿的冰刺。视觉冰犁、冰面拖尾和外圈独立的 `sharkboi_ice_hazard` 各有自己的工厂，外圈冰块由管理器在建场时生成。查 [[reference/stategraphs/SGsharkboi#召冰刺与鱼雷冲锋|冲锋结算与中断]]。[冲锋起跳](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1238-L1255)、[持续冲锋](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1306-L1324)、[作业与判伤](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L275-L298)、[实际攻击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L203-L222)、[外圈生成](../../../raw/current/scripts/components/sharkboimanager.lua#L614-L632)

### 竞技场外圈冰块

- `ArenaFinishCreating` 放好中心冰洞后，从竞技场中心向外分环抽样，候选点周围没有实体且地图判为海面才生成 `sharkboi_ice_hazard`。按环半径设高、中、矮三档，优先于工厂的季节默认档。海冰瓦片由 `oceanicemanager` 管理，见 [[reference/prefabs/oceanice-damage|海冰损伤标记]]。[建场与选档](../../../raw/current/scripts/components/sharkboimanager.lua#L608-L645)、[默认档](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L397-L406)
- 冰块可见三档均有采矿动作与水面障碍碰撞。工作量耗尽时，普通角色、暗影仆从或船的作业默认只降一档，单次工作量达到 1000 或其他类型作业者则可直接退至 `empty`，并按每个跨过的原档各掷一次出冰数。矮／中／高档各为 1–2／1–2／1–3 个冰。原版船的碰撞事件另走冰块的 `on_collide`，以速度与入射投影按最大船速归一，乘 0.5 后四舍五入，取到正值才安排作业，每单位折合 `TUNING.ICE_MINE` 工作量。[档位表](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L15-L49)、[掉落与碰撞装配](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L138-L183)、[采矿退档](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L194-L207)、[船碰撞事件](../../../raw/current/scripts/components/boatphysics.lua#L74-L107)、[碰撞折算](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L288-L300)、[常量](../../../raw/current/scripts/tuning.lua#L849)
- 平时每 10 个游戏日尝试长一档。若以 `grow` 从 `dryup` 起长，查询会排除带 `locomotor` 或 `FX` 的实体，半径 1.1 内若仍查到实体则中止本次增长。原版冰块退至 `empty` 等隐藏档时立即移除，常规生命周期走不到从 `dryup` 重长的分支。收到 `firemelt` 时排 4 秒任务融一档，提前收到 `stopfiremelt` 会取消。竞技场首次清场 tick 广播后，冰块取消增长计时并改为每 30 秒融一档，融到隐藏档立即移除，融化路径无采矿掉落。强制清场广播时，清醒冰块会先生成冰溅表现，再直接移除。工厂的存读档回调保存档位。[火融与档位存取](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L209-L237)、[重长门禁](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L89-L119)、[查询参数顺序](../../../raw/current/scripts/simutil.lua#L31-L35)、[生长与清理](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L243-L286)、[隐藏档与掉落门禁](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L138-L158)、[计时常量](../../../raw/current/scripts/tuning.lua#L7003-L7004)、[清场广播](../../../raw/current/scripts/components/sharkboimanager.lua#L258-L267)、[强制广播](../../../raw/current/scripts/components/sharkboimanager.lua#L349-L368)

### 独立水上实体

- `sharkboi_water` 工厂装 `SGsharkboi_water` 和 `sharkboi_waterbrain`，Brain 只排 `Wander`。移动组件配置可寻路到海面并忽略陆地，步行、奔跑速度分别为 2 和 7。已核的竞技场召唤生成 `sharkboi`，后续鳍态切换也留在原实体。本体依赖表列出 `sharkboi_water`，对本版 Lua 识别符定向查找未发现实际生成或替换调用。水上工厂没有本体的战斗、商人或竞技场登记接线。[工厂](../../../raw/current/scripts/prefabs/sharkboi_water.lua#L60-L87)、[Brain](../../../raw/current/scripts/brains/sharkboi_waterbrain.lua#L1-L15)、[速度](../../../raw/current/scripts/tuning.lua#L6988-L6989)、[竞技场召唤](../../../raw/current/scripts/components/sharkboimanager.lua#L560-L565)、[鳍态](../../../raw/current/scripts/prefabs/sharkboi.lua#L76-L125)、[依赖声明](../../../raw/current/scripts/prefabs/sharkboi.lua#L11-L25)
- 进入 `run` 时每 0.25 秒生成一次 [[reference/prefabs/wake_small#移动状态的调用|游水尾迹]]，位置在朝向前方 2 单位，Y 固定为 0。状态自循环时沿用任务，真正离开时取消任务，已生成的尾迹由各自的 `animover` 清除。[尾迹生成](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L7-L15)、[任务传递与取消](../../../raw/current/scripts/stategraphs/SGsharkboi_water.lua#L177-L207)、[尾迹自清](../../../raw/current/scripts/prefabs/wake_small.lua#L20-L32)

## 投降、换鱼与结算

- 原版 `health` 在下限 1 发出 `minhealth`，从正生命到 0 才走 `death`。状态图按当前状态的打断资格进入受击或投降流程，`defeat` 停敌意，正常投降收尾第 14 帧复判生命后 `MakeTrader`。本体工厂的默认掉落表和 `lootdropper` 安装都在注释内，常规战斗走活体投降及交易，无死亡掉落或留尸步骤。状态入口和退出例外见 [[reference/stategraphs/SGsharkboi#投降与发礼|投降与发礼]]。[生命结算](../../../raw/current/scripts/components/health.lua#L565-L591)、[宿主下限](../../../raw/current/scripts/prefabs/sharkboi.lua#L755-L758)、[投降入口](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L131-L143)、[收尾](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2243-L2279)、[掉落表注释](../../../raw/current/scripts/prefabs/sharkboi.lua#L29-L38)、[组件注释](../../../raw/current/scripts/prefabs/sharkboi.lua#L737-L743)
- `trader` 先检查可交易状态，`AcceptTest` 再检查无待发奖励、有库存、鱼带 `oceanfish` 标签和 `weighable`，且绝对重量至少 150。鱼被消费后，再按鱼种重量百分比是否至少 0.8 记待发奖励为 2／1 个出逃腿靴。进入 `give` 的第 12 帧才结算并扣 1 次库存，默认总库存 5。道具用途见 [[reference/prefabs/role-tools#鱼食出逃腿靴与清洁扫把chumluabootlegluareskintoollua|出逃腿靴]]。[交易组件门禁与消费](../../../raw/current/scripts/components/trader.lua#L104-L155)、[收鱼与分档](../../../raw/current/scripts/prefabs/sharkboi.lua#L290-L304)、[重鱼阈值](../../../raw/current/scripts/tuning.lua#L337)、[库存与档位](../../../raw/current/scripts/prefabs/sharkboi.lua#L36-L38)、[发礼帧](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L667-L683)、[结算](../../../raw/current/scripts/prefabs/sharkboi.lua#L352-L371)、[出逃腿靴译名](../../../raw/current/scripts/languages/chinese_s.po#L340040-L340042)
- 该个体的第一笔 2 件档奖励还会带特礼。平时抛出大霜鲨雕塑图纸，冬季盛宴活动期间改为把图纸、固定饰球和两格附物装入礼物。季节性铺冰与活动礼物各读自己的条件。普通交易和特礼状态详见 [[reference/prefabs/wintersfeast-consumables|冬宴小食与产出]]。[特礼与标记](../../../raw/current/scripts/prefabs/sharkboi.lua#L333-L371)、[冬天场地扩缩](../../../raw/current/scripts/components/sharkboimanager.lua#L896-L907)
- 存档记录敌意、待发奖励、特礼是否给过及已消耗的库存。读档时，若生命在下限即重建商人，再恢复相关字段。若仍在下限以上且保存有敌意，则走 `StartAggro`。[宿主存取](../../../raw/current/scripts/prefabs/sharkboi.lua#L562-L600)

## 退场与清场

- 实体休眠时先清敌意。若当前状态带 `fin`、`digging` 或 `busy`，先切入 `idle`，再在该分支内检查生命。生命已到下限且尚无 `trader` 时补建商人。休眠时已有 `trader` 且尚未安排移除的实体会排 60 秒移除任务，唤醒会取消。库存耗尽只改变交易资格与行为分支。[延时值](../../../raw/current/scripts/prefabs/sharkboi.lua#L36-L40)、[商人构造](../../../raw/current/scripts/prefabs/sharkboi.lua#L316-L331)、[休眠与唤醒](../../../raw/current/scripts/prefabs/sharkboi.lua#L602-L619)、[断货分支](../../../raw/current/scripts/brains/sharkboibrain.lua#L156-L163)
- 最后一只在册大霜鲨触发 `onremove` 时，管理器进入 `CLEANUP` 并同时排 20 天冷却。清场阶段逐格提交破冰，清场 tick 通知外圈冰块停止生长并改排融化。强制清场还请求破除剩余冰瓦，移除残余冰洞和在册首领，并广播通知外圈冰块移除。冷却结束再执行强制清场、重置场地并启动选址。[结算回调](../../../raw/current/scripts/components/sharkboimanager.lua#L534-L550)、[逐步清场](../../../raw/current/scripts/components/sharkboimanager.lua#L258-L275)、[强制与冷却](../../../raw/current/scripts/components/sharkboimanager.lua#L333-L368)、[默认时长](../../../raw/current/scripts/tuning.lua#L6998-L7004)、[外圈清理](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L269-L286)、[外圈监听](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L390-L393)
- 战斗双列冰刺走自己的采矿、存档与移除流程，竞技场清理事件接线属于外圈 `sharkboi_ice_hazard`。只改管理器的外圈清场回调时，已落地的双列冰刺仍按本身工厂和接触到的场地作业处理。[管理器强制清场](../../../raw/current/scripts/components/sharkboimanager.lua#L349-L368)、[外圈监听](../../../raw/current/scripts/prefabs/sharkboi_ice_hazard.lua#L390-L393)、[双列冰刺组件与存取接线](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L340-L356)

## 验证记录

- Steam build 26797476 静态核对外圈冰块的生成、命名、采矿、碰撞、融化和清理，以及水上实体构造、移动和尾迹。旧稿其余结论沿用 26474873 的源码审阅，所引脚本逐件同一，已引译文的锚点和内容一致。
- 未穷举动态生成调用、皮肤资源或联机表现。未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
