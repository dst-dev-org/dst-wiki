---
title: "蜘蛛与七种变体（spider 族）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "八种蜘蛛共用生物与库存接口，陷阱计时耗尽前检取会重建同种，耗尽则落战利品。洞穴垂丝网受蛛网触发时至多派出两只穴居悬蛛。喷吐蜘蛛用内部武器发射普通或酸液弹，酸液弹进入命中或落空回调后，在所取对象有效时生成烟尘。独立蛛网地皮生成后五秒删除，当前 scripts 中按注册名检索 Lua 只命中加载条目、依赖声明与注册。破碎蜘蛛的地刺在冒出和收回时各尝试攻击一次。"
aliases: ["spider", "spider_warrior", "spider_hider", "spider_spitter", "spider_dropper", "spider_moon", "spider_healer", "spider_water", "dropperweb", "spider_web_spit", "spider_web_spit_acidinfused", "spider_web_spit_creep", "moonspider_spike", "蜘蛛", "蜘蛛战士", "洞穴蜘蛛", "喷吐蜘蛛", "穴居悬蛛", "破碎蜘蛛", "护士蜘蛛", "海黾", "捕获蜘蛛", "蜘蛛入袋", "蜘蛛变体", "破碎蜘蛛地刺"]
tags: [prefab, creature, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spider.lua", "prefabs/dropperweb.lua", "prefabs/spider_web_spit.lua", "prefabs/spider_web_spit_creep.lua", "prefablist.lua", "prefabs/trap.lua", "prefabs/mushtree_webbed.lua", "map/rooms/cave/bluemush.lua", "map/caves_retrofit_land.lua", "map/layouts.lua", "map/static_layouts/retrofit_moonmush.lua", "stategraphs/SGspider.lua", "components/trap.lua", "components/perishable.lua", "componentactions.lua", "actions.lua", "components/follower.lua", "components/inventoryitem.lua", "components/childspawner.lua", "components/locomotor.lua", "components/combat.lua", "components/weapon.lua", "components/projectile.lua", "worldsettingsutil.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/moonspider_spike.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛与七种变体（spider 族）

## 快速判断

- 八种蜘蛛是世界生物，也挂有 `inventoryitem`。工厂默认关闭普通拾取，牵引开始时打开、结束时关闭。原版玩家的地面蜘蛛拾取候选另外要求 `spiderwhisperer` 与右键。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L694-L741)、[牵引](../../../raw/current/scripts/prefabs/spider.lua#L342-L362)、[动作发现](../../../raw/current/scripts/componentactions.lua#L479-L488)
- 普通陷阱落陷时记注册名并移除旧实体。饥饿计时耗尽前检取会新建同名蜘蛛，陷阱先耗尽则落出预取的战利品。地面直接拾取保留当前实体，拾取事件会让它与旧巢脱离。[落陷](../../../raw/current/scripts/components/trap.lua#L270-L305)、[检取](../../../raw/current/scripts/components/trap.lua#L350-L379)、[陷阱饥饿结算](../../../raw/current/scripts/components/trap.lua#L213-L257)、[拾取](../../../raw/current/scripts/prefabs/spider.lua#L512-L517)
- 收在库存时开始五天的基准饥饿计时，吃食可回满，放出停止计时并回到场景。库存饥饿耗尽可能触发生物掉落。[常量](../../../raw/current/scripts/tuning.lua#L6274)、[库存计时](../../../raw/current/scripts/standardcomponents.lua#L980-L1002)、[喂食与饥饿结算](../../../raw/current/scripts/standardcomponents.lua#L931-L973)
- [垂丝网与穴居悬蛛](#垂丝网与穴居悬蛛)说明洞穴巢的派出入口，[喷吐投射物与蛛网地皮](#喷吐投射物与蛛网地皮)说明武器换弹、命中和各实体的删除条件。
- [破碎蜘蛛的地刺](#破碎蜘蛛的地刺)由本体的远距攻击状态生成，起刺和收刺各自发起一次范围攻击。
- 变身、群疗与蛛巢道具分别从 [[reference/prefabs/spider-mutators|蜘蛛变身涂鸦]]、[[reference/prefabs/spider-remedies|蜘蛛腺与治疗黏团]]、[[reference/prefabs/spider-items|韦伯的蜘蛛道具]] 进入。[牵引与变身事件](../../../raw/current/scripts/prefabs/spider.lua#L342-L380)、[护士群疗](../../../raw/current/scripts/prefabs/spider.lua#L480-L510)

## 注册与构造

`prefablist.lua` 加载 `spider`，文件末尾返回八个生物。`create_common` 在客户端早退前创建角色物理、动画、标签和网络，主模拟装配 SG、Brain、战利品、生命战斗、随从、交易、库存及库存物品组件。每个变体再设置自己的差异，海黾向公共工厂传入水陆 SG 与 Brain。[加载](../../../raw/current/scripts/prefablist.lua#L1203)、[返回](../../../raw/current/scripts/prefabs/spider.lua#L1185-L1192)、[共享工厂](../../../raw/current/scripts/prefabs/spider.lua#L574-L755)、[水陆覆写](../../../raw/current/scripts/prefabs/spider.lua#L1096-L1103)

| 注册 | 简中名及差异 |
| --- | --- |
| `spider` | 蜘蛛。普通构造和普通换靶。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L758-L783)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352624-L352627) |
| `spider_warrior` | 蜘蛛战士。采用战士换靶与攻击距离配置，登记 `mutator_warrior` 为可随牵引解锁的配方。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L785-L813)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352699-L352702) |
| `spider_hider` | 洞穴蜘蛛。洞穴变体，登记 `mutator_hider`。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L815-L842)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352679-L352682) |
| `spider_spitter` | 喷吐蜘蛛。主模拟调用 `MakeWeapon`，配置酸液注入与撤销钩子，登记 `mutator_spitter`。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L844-L878)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352694-L352697) |
| `spider_dropper` | 穴居悬蛛。该变体登记 `mutator_dropper`，仍走公共地面拾取、陷阱与库存链。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L880-L907)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352664-L352667) |
| `spider_moon` | 破碎蜘蛛。月亮阵营、有[地刺](#破碎蜘蛛的地刺)及尸体数据恢复入口，登记 `mutator_moon`。巢的放出条件见 [[reference/prefabs/moonspiderden#放出蜘蛛|破碎蜘蛛洞]]。[工厂](../../../raw/current/scripts/prefabs/spider.lua#L910-L966)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352684-L352687) |
| `spider_healer` | 护士蜘蛛。群疗调用见本体 `DoHeal`，FX 由 [[reference/prefabs/spider_heal_fx|蜘蛛治疗 FX]] 登记，登记 `mutator_healer`。[群疗入口](../../../raw/current/scripts/prefabs/spider.lua#L480-L510)、[工厂](../../../raw/current/scripts/prefabs/spider.lua#L968-L997)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352669-L352672) |
| `spider_water` | 海黾。替换为 `SGspider_water` 和水陆 Brain，进出水更新跳跃距离与动画 build，库存物品的沉没配置覆写为 false，登记 `mutator_water`。[工厂和差异](../../../raw/current/scripts/prefabs/spider.lua#L1096-L1182)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352704-L352707) |

蜘蛛女王怎样从巢中生成、产出蜘蛛随从及重新结巢，见 [[reference/prefabs/spiderqueen|蜘蛛女王]]。

## 垂丝网与穴居悬蛛

- `dropperweb` 是洞穴派出穴居悬蛛的世界实体。原版在 `DropperDesolation` 等洞穴房间分布，洞穴扩建的 `retrofit_moonmush` 布局也有直接放置。工厂在客户端早退前创建网络、半径 5 的蛛网地皮和 `whitespider_den.png` 小地图标记。悬蛛下落的动画与声音由子体 `SGspider` 的 `dropper_enter` 播放。垂丝网是描述用语，简中 PO 无该注册名的 `NAMES` 键。[房间配置](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L79-L93)、[扩建](../../../raw/current/scripts/map/caves_retrofit_land.lua#L147)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L1273)、[布局内放置](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L1810-L1815)、[构造](../../../raw/current/scripts/prefabs/dropperweb.lua#L84-L105)、[注册](../../../raw/current/scripts/prefabs/dropperweb.lua#L134)、[下落状态](../../../raw/current/scripts/stategraphs/SGspider.lua#L560-L573)
- 主模拟以 `childspawner` 持有 `spider_dropper`，普通巢员容量出厂随机取 2 或 3。它接好世界设置控制的放员／补员计时并启动补员。关闭配置时构造清零普通库存。可触发蛛网地皮的对象初次踏入时，`locomotor` 给命中的蛛网来源发 `creepactivate`；砍蛛网树也向附近的 `spiderden` 实体发同一事件。垂丝网每次按普通库存至多尝试派出两只，实际成功还要通过 `SpawnChild` 的目标和宿主门禁，成功的子体进入 `dropper_enter`。韦伯口哨走 `SummonChildren`，存活的网巢尝试释放库存，给成功释放的子体加召集 buff 并进入同一状态。子体回巢前若戴帽子会丢在外面。[宿主接线](../../../raw/current/scripts/prefabs/dropperweb.lua#L103-L129)、[世界参数](../../../raw/current/scripts/tuning.lua#L6133-L6137)、[地皮触发](../../../raw/current/scripts/components/locomotor.lua#L621-L633)、[砍树触发](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L169-L181)、[派出](../../../raw/current/scripts/prefabs/dropperweb.lua#L13-L23)、[实际放出门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L630)、[宿主门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)、[回巢与口哨](../../../raw/current/scripts/prefabs/dropperweb.lua#L63-L82)
- 网巢唤醒时检查是否距上次记录严格超过一个世界日，满足门槛才按已过去的天数和周围名额，将带 `webbable` 的候选原地换成蛛网树，替换时删除旧实体。网巢构造将 `lastwebtime` 初始化为当前时间；读档预处理只迁移旧巢员计时，蛛网树替换的时间记录未在该 Prefab 的 Lua 工厂中存读。范围、名额和提前返回分支见 [[reference/prefabs/mushroom-trees#蛛网蓝蘑菇树|蘑菇树的蛛网变体]]。[替换](../../../raw/current/scripts/prefabs/dropperweb.lua#L25-L57)、[预载入](../../../raw/current/scripts/prefabs/dropperweb.lua#L59-L61)、[初始化](../../../raw/current/scripts/prefabs/dropperweb.lua#L125-L129)、[旧计时迁移](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85)

## 喷吐投射物与蛛网地皮

喷吐蜘蛛在主模拟创建独立的内部武器。普通武器指向 `spider_web_spit`；酸液注入钩子把后续发射改用 `spider_web_spit_acidinfused`，撤销钩子改回普通弹。`SGspider` 进入 `spitter_attack` 装上武器，第 21 帧有目标时调用 `combat:DoAttack`，由战斗组件的远程武器分支交 `weapon:LaunchProjectile` 生成当前弹体并投向目标。[武器](../../../raw/current/scripts/prefabs/spider.lua#L412-L435)、[注入与撤销](../../../raw/current/scripts/prefabs/spider.lua#L520-L534)、[安装钩子](../../../raw/current/scripts/prefabs/spider.lua#L844-L856)、[喷吐状态](../../../raw/current/scripts/stategraphs/SGspider.lua#L374-L430)、[远程分支](../../../raw/current/scripts/components/combat.lua#L1166-L1189)、[实际发射](../../../raw/current/scripts/components/weapon.lua#L123-L145)

两种弹体都播 `spider_spit` 的 `idle`，主模拟使用速度 20、非追踪、`hitdist=1` 的 `projectile`。非追踪分支用发射指定的有效、非 limbo 目标检查三维距离，小于目标碰撞半径加 `hitdist` 才进 `Hit`。该函数先把伤害结算交回攻击者战斗组件；若弹体仍有效，再调弹体的命中回调。投出时两者还监听 `entitysleep` 直接删除，均不随存档持久化。[公共工厂](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L18-L20)、[弹体配置](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L38-L74)、[投射目标](../../../raw/current/scripts/components/projectile.lua#L160-L187)、[命中判定](../../../raw/current/scripts/components/projectile.lua#L367-L392)、[命中结算](../../../raw/current/scripts/components/projectile.lua#L236-L265)

| 注册 | 回调与结束 |
|---|---|
| `spider_web_spit` | 普通弹。沿用组件默认未设最大飞行距离，命中和落空回调都直接删除弹体。[默认配置](../../../raw/current/scripts/components/projectile.lua#L11-L25)、[绑定](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L63-L71)、[注册](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L90-L92) |
| `spider_web_spit_acidinfused` | 酸液弹。设最大飞行距离 12，超过距离先走落空回调。命中回调取目标位置，有目标对象时须通过 `IsValid` 才生成一团 [[reference/prefabs/round_puff_fx_sm|烟尘]]；无目标对象时取弹体位置。落空回调始终取弹体位置。两个回调最后都删除弹体，烟尘是表现，伤害交前述战斗链。[爆裂回调](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L22-L36)、[距离及绑定](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L76-L92)、[超距判定](../../../raw/current/scripts/components/projectile.lua#L367-L374) |
| `spider_web_spit_creep` | 独立生成时创建蛛网地皮实体，主模拟设置半径 3，五秒后主动删除，不存档。普通弹和酸液弹的命中／落空回调均未生成它。在当前 `raw/current/scripts` 的 Lua 文件中按注册名精确检索，只命中加载条目、普通弹依赖和 Prefab 注册。普通弹的另一依赖 `splash_spiderweb` 的引用情况见 [[reference/prefabs/shatter|碎裂与溅射 FX]]。[加载](../../../raw/current/scripts/prefablist.lua#L1208-L1209)、[依赖](../../../raw/current/scripts/prefabs/spider_web_spit.lua#L6-L16)、[地皮、清理与注册](../../../raw/current/scripts/prefabs/spider_web_spit_creep.lua#L1-L21) |

表内三项均无独立简中 `NAMES` 键，表中的中文是行为描述。

## 破碎蜘蛛的地刺

- `moonspider_spike` 的简中 `NAMES` 同为「破碎蜘蛛」，这里用地刺指代该战斗实体。破碎蜘蛛收到攻击事件且存活、非忙，有效目标不在近战距离时进 `spike_attack`。入态记录目标位置，第 14 帧围绕该位置的随机偏移点取 2–4 个候选点，仅在可见地面且远离洞口判定通过的点生成地刺，并记录蜘蛛、当时的首领以及首领是否为玩家。[注册](../../../raw/current/scripts/prefabs/moonspider_spike.lua#L139) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L348480-L348482) · [分流](../../../raw/current/scripts/stategraphs/SGspider.lua#L46-L72) [近战距离](../../../raw/current/scripts/tuning.lua#L1026) · [入态与生成帧](../../../raw/current/scripts/stategraphs/SGspider.lua#L433-L455) · [择点](../../../raw/current/scripts/prefabs/spider.lua#L440-L467) [记录来源](../../../raw/current/scripts/prefabs/moonspider_spike.lua#L95-L99)
- 地刺在每次攻击时以半径 3.5 扫候选，再要求目标有效、未进 limbo、未死亡，并严格落在 `0.5 + 目标碰撞半径` 内且通过地刺自身的 `CanTarget`。它排除原蜘蛛；记录的首领为玩家且禁 PvP 时排除玩家及当前由玩家带领的随从；有首领时排除该首领和其当前随从，无首领时排除带 `spider_moon` 标签的目标。结算优先用仍有效的原蜘蛛，失效时用地刺自身。它临时设基础伤害 10 并绕过攻击者距离检查，目标仍须通过 `DoAttack` 的受击门；结束恢复原基础伤害并把忽略距离设回 false。[筛选与伤害接线](../../../raw/current/scripts/prefabs/moonspider_spike.lua#L17-L59) · [伤害常量](../../../raw/current/scripts/tuning.lua#L1052) · [最终受击门](../../../raw/current/scripts/components/combat.lua#L1059-L1074)
- 公共端先播 `empty`，带 `NOCLICK`、`notarget` 和 `groundspike`。主模拟在 0 到不足 0.25 秒后播 `spike_pre`、接 `spike_loop` 并首次攻击；再过 2 到不足 2.5 秒收刺，播 `spike_pst` 和破裂声，同时第二次攻击，于当前动画时长加两帧后移除。起刺前调用 `KillSpike` 会取消排队并直接移除。地刺不随存档保存；收刺时的灰烬依赖边界见 [[reference/prefabs/glass_fx|碎玻璃与灰烬 FX]]。[构造与计时](../../../raw/current/scripts/prefabs/moonspider_spike.lua#L101-L139) · [两次结算及清除](../../../raw/current/scripts/prefabs/moonspider_spike.lua#L61-L93)

## 捕获、拾取与放出

1. **普通陷阱。** [[reference/prefabs/traps|陷阱]] 查 `canbetrapped`，排除 `INLIMBO` 与 `untrappable`。蜘蛛家族有候选标签且使用 `inventoryitem` 默认允许的 `trappable`。落陷时保存原注册名与目标提供的自定义数据（若有），取目标剩余饥饿时间启动计时，并预取超时用的战利品。蜘蛛的 `ontrapped` 先丢出自有库存，随后陷阱删除该实体。计时先耗尽时，陷阱把预取战利品生成在地面并复位。耗尽前检取则按注册名新建，尝试交检取者的库存，或在无此库存时放到地面，再调用新件的 `LongUpdate(timeintrap)`。该调用只更新已运行的 `perishable`，按实际腐坏倍率结算。蜘蛛能在入袋时启动计时，无库存接收而直接落地的蜘蛛仍处于暂停。[陷阱接线](../../../raw/current/scripts/prefabs/trap.lua#L67-L88)、[候选及筛选](../../../raw/current/scripts/components/trap.lua#L180-L211)、[落陷数据](../../../raw/current/scripts/components/trap.lua#L270-L305)、[超时](../../../raw/current/scripts/components/trap.lua#L213-L257)、[检取](../../../raw/current/scripts/components/trap.lua#L350-L379)、[蜘蛛监听](../../../raw/current/scripts/prefabs/spider.lua#L364-L366)、[默认字段](../../../raw/current/scripts/components/inventoryitem.lua#L61-L75)、[计时启动](../../../raw/current/scripts/standardcomponents.lua#L980-L1002)、[长更新](../../../raw/current/scripts/components/perishable.lua#L310-L319)、[倍率与扣减](../../../raw/current/scripts/components/perishable.lua#L134-L154)、[扣时](../../../raw/current/scripts/components/perishable.lua#L190-L196)
2. **直接拾取。** `StartLeashing`、`StopLeashing` 发事件切换普通拾取。动作执行还有 limbo、着火等通用筛选，蜘蛛语者拾取蜘蛛时若已有其他首领则返回 `NOTMINE_SPIDER`。带自有库存的蜘蛛会先尝试把其库存转给拾取者。`onpickup` 使目标向巢侧发送 `detachchild` 并解除 `homeseeker`。[事件](../../../raw/current/scripts/components/follower.lua#L150-L180)、[蜘蛛回调](../../../raw/current/scripts/prefabs/spider.lua#L342-L362)、[执行](../../../raw/current/scripts/actions.lua#L894-L934)、[脱巢](../../../raw/current/scripts/prefabs/spider.lua#L512-L517)
3. **库存与放出。** `inventoryitem` 入袋将活体移出场景并休眠，库存回调开启基准计时。释放时先离开持有者、回到场景、唤醒，丢下回调停止计时并发 `ondropped`。蜘蛛根据唤醒或休眠条件转到 `idle` 或 `sleep`。库存 `eater` 回满饥饿计时的回调与 `oneat` 事件上的变身判断各自生效。[库存生命周期](../../../raw/current/scripts/components/inventoryitem.lua#L350-L397)、[计时](../../../raw/current/scripts/standardcomponents.lua#L931-L935)、[开停](../../../raw/current/scripts/standardcomponents.lua#L980-L1002)、[挂载](../../../raw/current/scripts/prefabs/spider.lua#L723-L741)、[丢下与变身](../../../raw/current/scripts/prefabs/spider.lua#L368-L380)

## 关联机制导航

| 入口 | 作用与边界 |
| --- | --- |
| [[reference/components/trap|trap]]、`inventoryitem`、`perishable` | 陷阱保存活体的注册名和超时战利品，直接拾取转交当前实体。库存饥饿耗尽由 helper 决定生成原战利品及持有者侧事件。[落陷](../../../raw/current/scripts/components/trap.lua#L270-L305)、[陷阱超时](../../../raw/current/scripts/components/trap.lua#L213-L257)、[库存饥饿耗尽](../../../raw/current/scripts/standardcomponents.lua#L937-L973) |
| `trader`、`eater`、`follower` 与 [[reference/prefabs/spider-items|韦伯的蜘蛛道具]] | 蜘蛛食谱用 `MEAT` 和 `HORRIBLE`，支持生肉与强健胃。接受的食物交 `eater:Eat`，对当前攻击的给予者清目标，否则满足条件可加入其首领。受牵引的变体仅在首领的 `builder` 可学、未学时解锁对应涂鸦配方。[食谱与组件](../../../raw/current/scripts/prefabs/spider.lua#L572-L581)、[eater 配置](../../../raw/current/scripts/prefabs/spider.lua#L683-L700)、[喂食与随从](../../../raw/current/scripts/prefabs/spider.lua#L122-L181)、[解锁](../../../raw/current/scripts/prefabs/spider.lua#L342-L351) |
| [[reference/prefabs/spider-mutators|变身涂鸦]] | `oneat` 只对带 `spidermutator` 且通过 `CanMutate` 的食物调用变身。各变体可在库存或自由状态接入，替换顺序与动作分支详见该页。[食用回调](../../../raw/current/scripts/prefabs/spider.lua#L368-L372)、[事件连接](../../../raw/current/scripts/prefabs/spider.lua#L730-L736) |
| [[reference/prefabs/spider-remedies|蜘蛛腺与治疗黏团]] | 共用战利品池抽一次，怪物肉权重 1、蛛丝和蜘蛛腺各 0.5，作祟池单列蜘蛛腺。护士的本体群疗和治疗黏团是各自的治疗入口。[掉落配置](../../../raw/current/scripts/prefabs/spider.lua#L647-L652)、[护士群疗](../../../raw/current/scripts/prefabs/spider.lua#L480-L510) |

## 常见陷阱与限制

- `canbepickedupalive` 的普通执行分支面向非玩家。原版玩家右键还要通过拾取候选和实际的 `canbepickedup` 等执行条件，陷阱则用 `trappable`。[候选](../../../raw/current/scripts/componentactions.lua#L479-L488)、[执行](../../../raw/current/scripts/actions.lua#L894-L925)、[陷阱](../../../raw/current/scripts/components/trap.lua#L180-L211)
- 陷阱饥饿计时耗尽前检取会新建同名蜘蛛。随从、巢与生命状态须另查数据传递，计时则仅在新件的 `perishable` 已启动时补算。陷阱先耗尽会掉出预取战利品。[落陷](../../../raw/current/scripts/components/trap.lua#L270-L305)、[检取](../../../raw/current/scripts/components/trap.lua#L350-L379)、[长更新](../../../raw/current/scripts/components/perishable.lua#L310-L319)、[陷阱超时](../../../raw/current/scripts/components/trap.lua#L213-L257)

## 验证记录

- 2026-11-29，Steam buildid 26797476。逐个核对垂丝网、两种弹体和独立地皮注册、简中键、实际生成入口、命中／落空及地皮清理。旧 `sources` 中只有简中 PO 整文件变化，原八个蜘蛛译名的实引锚及译文一致。未核验引擎内蛛网地皮碰撞和渲染、快照外的地皮生成点或游戏内触发。
- 2026-11-29，同版静态核对破碎蜘蛛地刺的独立注册和译名、择点、两次攻击的筛选与伤害归属、提前移除和自然退场。未实测地刺渲染或 PvP 与随从组合。
- Steam build 26474873 源码审阅，核对八个注册及简中名、陷阱与直接拾取、库存饥饿、掉落与放出接入。
- 未穷举战斗、世界生成和角色技能组合，未实测联机、读档或运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品]]。
