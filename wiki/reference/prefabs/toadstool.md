---
title: "毒菌蟾蜍与悲惨的毒菌蟾蜍（toadstool、toadstool_dark）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "砍尽洞穴蘑菇帽后按出场时的暗态召出毒菌蟾蜍或悲惨的毒菌蟾蜍。查血量阶段、孢子帽强化与炸弹结算。原版洞穴正常击杀在死亡第 35 帧且实体仍可存档时直接掉落，留尸需额外接线。"
aliases: ["toadstool", "toadstool_dark", "toadstoolcorpse", "mushroombomb", "mushroombomb_dark", "mushroombomb_projectile", "mushroombomb_dark_projectile", "毒菌蟾蜍", "悲惨的毒菌蟾蜍", "毒菌蟾蜍血量阶段", "毒菌蟾蜍孢子帽强化", "毒菌蟾蜍掉落", "毒菌蟾蜍尸体", "炸弹蘑菇", "悲惨的炸弹蘑菇"]
tags: [prefab, creature, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/toadstool.lua", "prefabs/toadstool_cap.lua", "prefabs/mushroombomb.lua", "prefabs/sporebomb.lua", "prefabs/corpses_defs.lua", "prefabs/corpses.lua", "prefabs/cave.lua", "prefabs/forest.lua", "prefabs/world.lua", "stategraphs/SGtoadstool.lua", "brains/toadstoolbrain.lua", "components/healthtrigger.lua", "components/lootdropper.lua", "components/corpsepersistmanager.lua", "components/mutatedbuzzardmanager.lua", "components/complexprojectile.lua", "components/entitytracker.lua", "components/combat.lua", "entityscript.lua", "entityreplica.lua", "componentutil.lua", "standardcomponents.lua", "physics.lua", "stringutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 毒菌蟾蜍与悲惨的毒菌蟾蜍（toadstool、toadstool_dark）

## 快速判断

- 洞穴的[[reference/prefabs/toadstool-cap#毒菌蟾蜍帽|毒菌蟾蜍蘑菇帽]]砍尽后，首领实际出场时读取帽子的暗态。普通出毒菌蟾蜍，暗态出悲惨的毒菌蟾蜍。两者各自注册，出场后按各自工厂配置战斗。[召出](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L122-L143)、[双注册](../../../raw/current/scripts/prefabs/toadstool.lua#L1044-L1045)
- 要改技能执行帧或中断，查 [[reference/stategraphs/SGtoadstool#攻击选择与结算|SGtoadstool]]。要改回穴、追击或撤退的决策，查 [[reference/mechanisms/ai/toadstoolbrain#关键流程|toadstoolbrain]]。两个工厂装配相同的 SG 和 Brain，由主模拟运行。[装配](../../../raw/current/scripts/prefabs/toadstool.lua#L871-L875)、[安装](../../../raw/current/scripts/prefabs/toadstool.lua#L933-L947)
- 血量阶段控制攻击配置和阶段抛皮，孢子帽的有效链接数独立控制强化。[阶段赋值](../../../raw/current/scripts/prefabs/toadstool.lua#L676-L698)、[等级赋值](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L459)
- 原版洞穴正常击杀在死亡第 35 帧且 `persists` 仍为真时直接落地。额外接线使留尸初判成立后，实体休眠可提前切到尸体态，替换时重新判资格。首领死亡时，帽子的世界再生通知独立触发。见[死亡清单与留尸](#死亡清单与留尸)。[死亡帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L431-L468)、[结算分流](../../../raw/current/scripts/entityscript.lua#L2189-L2205)、[帽的死亡监听](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L104-L117)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| 毒菌蟾蜍 `toadstool` | `normal_fn` → `common_fn("toadstool_build")`。主模拟挂普通伤害、吸收率、40% 阶段回调和掉落表 | 最大生命 52,500。生成普通版炸弹蘑菇投射物与孢子帽。[工厂](../../../raw/current/scripts/prefabs/toadstool.lua#L994-L1014)、[生命值](../../../raw/current/scripts/tuning.lua#L2444)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L353225-L353227) |
| 悲惨的毒菌蟾蜍 `toadstool_dark` | `dark_fn` → `common_fn("toadstool_dark_build")`。主模拟设 `dark = true`，登记专用的 40% 和 20% 阶段回调及掉落配置 | 最大生命 99,999。生成悲惨版炸弹蘑菇投射物与孢子帽。`inspectable.nameoverride` 复用普通型检查描述键，显示名走自身 Prefab 名。[工厂](../../../raw/current/scripts/prefabs/toadstool.lua#L1017-L1045)、[生命值](../../../raw/current/scripts/tuning.lua#L2548)、[名称初始化](../../../raw/current/scripts/entityscript.lua#L840-L843)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L353240-L353242) |
| 尸体 `toadstoolcorpse` | 公共 `MakeCreatureCorpse` 按 `creature = "toadstool"` 拼接注册名。尸体本身的主模拟构造也安装 `SGtoadstool` | 两种首领成功走替换时共用此注册，转移原首领的 build、bank、尺寸及已缓存的战利品。默认显示名从 `creature` 读取「毒菌蟾蜍」，尸体是用途说明。[数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1107-L1117)、[名称派发](../../../raw/current/scripts/prefabs/corpses.lua#L60-L63)、[名称拼接](../../../raw/current/scripts/prefabs/corpses.lua#L589)、[状态图](../../../raw/current/scripts/prefabs/corpses.lua#L768)、[注册](../../../raw/current/scripts/prefabs/corpses.lua#L814)、[注册入口](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909)、[替换](../../../raw/current/scripts/componentutil.lua#L1563-L1599) |

`common_fn` 共享 `toadstool` 动画 bank、巨兽碰撞体、阴影、灯光和实体标签。动画基础与动作资源共用，普通和悲惨各有基础 build 及强化 build。网络壳过 `SetPristine` 后，非专服本地推音乐事件，非主模拟监听淡光同步并早退。主模拟继续装配技能、追踪回调和碰撞处理。[资源](../../../raw/current/scripts/prefabs/toadstool.lua#L5-L19)、[构造和端分界](../../../raw/current/scripts/prefabs/toadstool.lua#L825-L878)、[音乐事件](../../../raw/current/scripts/prefabs/toadstool.lua#L812-L820)

## 出场、阶段与孢子帽强化

帽子关掉继续砍伐后可等受击动画结束，随后生成对应首领、登记追踪，再把帽切回洞、定位首领并进 `surface`。这段等待中暗态若到期，生成回调读到的就是普通态。首领的逃脱或活体休眠移除可触发原地回长，死亡走[[reference/prefabs/toadstool-cap#再生与重新叫出首领|世界再生]]。[生成顺序](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L122-L143)、[暗态到期](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L163-L173)、[活体离场](../../../raw/current/scripts/prefabs/toadstool.lua#L634-L671)

| 当前阶段 | 触发条件与掉皮 | 技能变化 |
|---|---|---|
| 1，构造时 | 初始配置 | 孢子炸弹目标上限 1、技能冷却 14 秒，炸弹蘑菇候选基础 4。首次取得战斗目标会开孢子炸弹和孢子帽的起手计时，同时登记暂停中的震地起手计时。[初始字段](../../../raw/current/scripts/prefabs/toadstool.lua#L949-L973)、[首个目标](../../../raw/current/scripts/prefabs/toadstool.lua#L562-L572) |
| 2，两型 | 下穿或到达 70% 时，从尚未达到该阶段推进。仅当当时血量仍高于 40% 才抛 1 张蘑菇皮 | 孢子炸弹上限 2、冷却 10 秒，炸弹蘑菇基础 5。震地起手计时重建为暂停的 10 秒。[阶段更新](../../../raw/current/scripts/prefabs/toadstool.lua#L680-L707)、[共同登记](../../../raw/current/scripts/prefabs/toadstool.lua#L901-L902) |
| 3，两型 | 下穿或到达 40% 时推进。普通仍存活则抛 1 张，悲惨须血量仍高于 20% | 孢子炸弹维持上限 2 和 10 秒冷却，炸弹蘑菇基础 6。恢复已有震地计时，实际震地等计时消失后再选招。[阶段更新](../../../raw/current/scripts/prefabs/toadstool.lua#L680-L692)、[两型回调](../../../raw/current/scripts/prefabs/toadstool.lua#L710-L728)、[选招](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L97-L112) |
| 4，悲惨型 | 下穿或到达 20% 时推进，仍存活才抛 1 张 | 技能配置表沿用阶段 3，另开启震地冷却的随机缩短。[第四阶段](../../../raw/current/scripts/prefabs/toadstool.lua#L680-L692)、[回调](../../../raw/current/scripts/prefabs/toadstool.lua#L730-L737)、[震地冷却](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L868-L878) |

数值见[炸弹配置](../../../raw/current/scripts/tuning.lua#L2490-L2529)和[起手冷却](../../../raw/current/scripts/tuning.lua#L2545-L2546)。`healthtrigger` 下穿多档时按高到低回调，宿主按执行时血量决定抛皮。普通从 71% 一击到 39% 只抛一次，致死一击不抛阶段皮。抛皮直接生成，由最近玩家（如有）决定投掷方向，独立于击杀掉落。读档优先采用保存的 `phase`，旧档缺字段时按血量重推并更新技能配置，走不到这几条抛皮回调。[阈值分派](../../../raw/current/scripts/components/healthtrigger.lua#L25-L38)、[抛皮](../../../raw/current/scripts/prefabs/toadstool.lua#L695-L698)、[投掷方向](../../../raw/current/scripts/physics.lua#L114-L128)、[恢复阶段](../../../raw/current/scripts/prefabs/toadstool.lua#L740-L768)

孢子帽按**成功登记的实体链接数**计级，0／1–4／5–7／至少 8 个对应 0／1／2／3 级。关联登记去重，解绑或帽移除后重算。普通 3 级的基础伤害与伤害吸收率为 250 和 80%，悲惨 3 级为 300 和 99%。移速、攻击间隔、受击恢复和炸弹蘑菇追加数与连发门槛也随等级变动。冰冻或解冻时仍推 `toadstoollevel` 通知孢子帽，首领战斗字段和强化外观须等状态解除后重算。生成、落点及反向链接见[[reference/prefabs/mushroom-sprouts#生成与强化阶段|孢子帽与悲惨的孢子帽]]。[等级判定与监听](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L478)、[普通数值](../../../raw/current/scripts/tuning.lua#L2454-L2487)、[悲惨数值](../../../raw/current/scripts/tuning.lua#L2550-L2563)、[解除后重算](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L955-L977)

## 战斗产物与死亡结算

### 两种炸弹

- **孢子炸弹** `sporebomb`。首领把 debuff 挂到重新筛过的玩家。附着体的 3.5 秒计时结束会停止 debuff，实际由脱离回调在目标位置生成孢子云。附着和云各自的行为见[[reference/prefabs/scorchedground#给目标挂孢子炸弹|孢子炸弹]]和[[reference/prefabs/sleepcloud#玩法归属|孢子云]]。[重筛与挂载](../../../raw/current/scripts/prefabs/toadstool.lua#L197-L242)、[脱离](../../../raw/current/scripts/prefabs/sporebomb.lua#L70-L89)、[计时](../../../raw/current/scripts/prefabs/sporebomb.lua#L172-L179)、[计时值](../../../raw/current/scripts/tuning.lua#L2517)
- **炸弹蘑菇** 由首领抛出，落地后经生长才造成范围伤害。见[炸弹蘑菇的投射、存档与伤害](#炸弹蘑菇的投射存档与伤害)。

### 炸弹蘑菇的投射、存档与伤害

| 注册 | 工厂与用途 |
|---|---|
| `mushroombomb_projectile` | `MakeProjectile` 普通型，落地生成 `mushroombomb`。[注册](../../../raw/current/scripts/prefabs/mushroombomb.lua#L333) |
| `mushroombomb_dark_projectile` | `MakeProjectile` 悲惨型，使用暗型 build，落地生成 `mushroombomb_dark`。[注册](../../../raw/current/scripts/prefabs/mushroombomb.lua#L334) |
| `mushroombomb` | `MakeBomb` 普通型，落地实体显示为「炸弹蘑菇」。[注册](../../../raw/current/scripts/prefabs/mushroombomb.lua#L331) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348785-L348787) |
| `mushroombomb_dark` | `MakeBomb` 悲惨型，落地实体显示为「悲惨的炸弹蘑菇」。主模拟的 `inspectable.nameoverride` 复用普通炸弹的检视键，Wilson 两型均说「一朵蘑菇云正在生成！」。[注册](../../../raw/current/scripts/prefabs/mushroombomb.lua#L332) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L348790-L348792) · [覆盖](../../../raw/current/scripts/prefabs/mushroombomb.lua#L236-L239) · [检视键](../../../raw/current/scripts/stringutil.lua#L364-L376) · [台词](../../../raw/current/scripts/languages/chinese_s.po#L16275-L16277) |

1. 首领在 `mushroombomb` 状态第 14 帧请求投射。候选数取生命阶段基础数，强化追加上限大于零时再随机加 1 至上限。绕首领生成留有缺口的环状候选，附近带战斗与生命标签的非玩家达到目标组数量时可缩短半径。只保留 `FindWalkableOffset` 成功且通过 `NoHoles` 的点，首发及后续每颗各排一帧。首领实体移除会取消挂在它身上的未发任务。[状态帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L843-L855) · [选点和投射](../../../raw/current/scripts/prefabs/toadstool.lua#L251-L319) · [普通型选择](../../../raw/current/scripts/prefabs/toadstool.lua#L1011) · [悲惨型选择](../../../raw/current/scripts/prefabs/toadstool.lua#L1038) · [实体移除](../../../raw/current/scripts/entityscript.lua#L1747-L1754)
2. 飞行体带 `NOCLICK`，两型均无独立名称或检视键，均不存档。首领以自己的当时世界坐标创建飞行体，按水平距离重设速度。主模拟的 `complexprojectile:Launch` 将起点在该坐标上抬高 2.5 个世界单位，以世界 `y = 0` 为默认目标高度，按重力参数 −25 推进。下降且世界坐标 `y ≤ 0.05` 时触发 `Hit()`，移除飞行体并沿用触发时完整的 `(x, y, z)` 放下同型炸弹，接续可用的宿主引用。[构造](../../../raw/current/scripts/prefabs/mushroombomb.lua#L256-L328) · [初始坐标与投射速度](../../../raw/current/scripts/prefabs/toadstool.lua#L291-L307) · [偏移与重力配置](../../../raw/current/scripts/prefabs/mushroombomb.lua#L315-L319) · [发射与目标高度](../../../raw/current/scripts/components/complexprojectile.lua#L134-L159) · [落地条件](../../../raw/current/scripts/components/complexprojectile.lua#L198-L211) · [生成位置](../../../raw/current/scripts/prefabs/mushroombomb.lua#L270-L279)
3. 落地体按 `land`、`grow1`、`grow2`、`explode_pre` 推进，预爆延迟在该动画时长的 0.5 倍至 1 倍之间。爆炸前可存档，记录向下取整至 0.1 秒的在场时长，按所处阶段重排任务。读到预爆阶段会重抽随机延迟，扣掉该阶段的已用时间，剩余延迟最低为 0 秒。宿主引用只在保存 GUID 能解析时恢复。爆炸时关掉存档，播放动画和声音、推同步事件，再按爆炸动画时长移除。地面光效由客户端及非专服主机本地生成，播放完自删。[长成与读档](../../../raw/current/scripts/prefabs/mushroombomb.lua#L123-L185) · [引用存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [地面表现与爆炸清理](../../../raw/current/scripts/prefabs/mushroombomb.lua#L44-L86) · [远端监听](../../../raw/current/scripts/prefabs/mushroombomb.lua#L220-L248)
4. 爆炸扫描半径 3.5，要求 `_health`、`_combat`，排除 `INLIMBO`、`toadstool`；逐个再查实体有效、离场、`combat` 存在及生命未死。输入伤害读取爆炸当时还能追到的宿主 `combat.defaultdamage`，缺省回退普通 100、悲惨 150。攻击者是炸弹自身，直接调用目标 `GetAttacked`，目标仍可走护甲、回避等受击处理。`explosive` 在这里是标签，爆炸回调没有工作量结算。[爆炸回调](../../../raw/current/scripts/prefabs/mushroombomb.lua#L69-L104) · [半径](../../../raw/current/scripts/tuning.lua#L2492) · [普通调值](../../../raw/current/scripts/tuning.lua#L2461-L2467) · [悲惨调值](../../../raw/current/scripts/tuning.lua#L2550-L2556) · [标签及装配](../../../raw/current/scripts/prefabs/mushroombomb.lua#L220-L248) · [受击](../../../raw/current/scripts/components/combat.lua#L570-L632)

### 死亡清单与留尸

- **基础击杀清单。** 两型均登记 1 蛙腿、3 大肉、每色蘑菇各 1、毒菌蟾蜍雕塑草图 1，另有额外大肉与各色蘑菇的概率条目。普通登记 1 张蘑菇皮，实例初始化抽 1 种蘑菇帽蓝图、1 张灯蓝图（菌伞灯 33% 或蘑菇灯）。悲惨登记 2 张蘑菇皮、菌伞灯和睡袋蓝图各 1，实例初始化抽两种不同的蘑菇帽蓝图。两型的三色孢子允许重复抽色，前两颗进入名单，第三颗用基础 .5 概率判定。概率条目由 `lootdropper` 按有效击杀者的幸运修正，名单与落地结果须分别看。[实例配置](../../../raw/current/scripts/prefabs/toadstool.lua#L60-L86)、[共享表](../../../raw/current/scripts/prefabs/toadstool.lua#L88-L140)、[幸运与清单](../../../raw/current/scripts/components/lootdropper.lua#L163-L227)
- **第 35 帧才生成名单或落地。** 死亡第 35 帧先通知附近孢子云结束，然后在 `persists` 仍真时清除该标志并执行 `DropDeathLoot`。若死亡初判 `health.is_corpsing` 为假，当场生成并掉落，有燃烧状态时可能改写条目。若初判为真，本帧只缓存生成后的名单，尸体替换成功时才把已有名单传给尸体，后续由尸体 `DropCorpseLoot` 处理。阶段直接抛出的蘑菇皮独立，参见[[reference/prefabs/cave-drops|蘑菇皮的用途与掉表]]。[死亡帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L458-L467)、[结算分流](../../../raw/current/scripts/entityscript.lua#L2189-L2205)、[实际落地与改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)、[名单转移](../../../raw/current/scripts/componentutil.lua#L1571-L1579)、[尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)
- **原版洞穴的留尸资格。** 两型的图都提供普通 `corpse` 状态和共同的尸体注册。活体工厂未设 `forcecorpse`，图也未装两种月亮变异状态。洞穴通过公共世界工厂获得尸体管理器，原版的水晶冠秃鹫保留源只在森林装配。因此原版洞穴正常击杀初判走直接掉落。模组可额外设 `forcecorpse`，或在本洞穴注册适用的尸体保留源。后者需管理器尚未达尸体上限、来源谓词为真且首领当时不在燃烧。[活体装配](../../../raw/current/scripts/prefabs/toadstool.lua#L898-L940)、[两型工厂](../../../raw/current/scripts/prefabs/toadstool.lua#L994-L1045)、[实际状态扩展](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L979-L1010)、[普通尸体状态构造](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2636)、[资格门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1487)、[结算初判](../../../raw/current/scripts/componentutil.lua#L1546-L1566)、[世界管理器](../../../raw/current/scripts/prefabs/world.lua#L594)、[洞穴用公共工厂](../../../raw/current/scripts/prefabs/cave.lua#L584-L587)、[森林组件](../../../raw/current/scripts/prefabs/forest.lua#L745)、[原版保留源](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L409)、[保留源判定](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97)
- **留尸早切与复判。** 初判成立后，若首领已进入实体休眠或死亡过程中收到实体休眠事件，会立即切 `corpse` 并尝试替换。第 35 帧前切走会跳过清云和掉落名单生成。走完死亡动画才切换时，进入尸体态第 1 帧尝试替换。两条替换路径均再次判资格，失败后旧实体进入失效或消蚀流程，公共分支无补发掉落。见[[reference/stategraphs/SGtoadstool#死亡与尸体替换|休眠和替换过程]]。[初判与复判](../../../raw/current/scripts/componentutil.lua#L1546-L1566)

## 关联机制导航

下表的组件均属两型活体主模拟，单列网络壳的同步与实际消费入口。

| 类型／对象 | 首领接入 | 入口与证据 |
|---|---|---|
| `inspectable`、`lootdropper` | 检查 3 级时回 `RAGE`，记录查看。两型选择各自的掉落表与实例附加条目 | [[reference/components/inspectable#关键接口]]、[[reference/components/lootdropper#关键接口]]、[组件装配](../../../raw/current/scripts/prefabs/toadstool.lua#L880-L884)、[检查条件](../../../raw/current/scripts/prefabs/toadstool.lua#L808-L809) |
| `sleeper`、`locomotor`、`drownable` | 睡眠测试常假、唤醒测试常真，催眠阻力 4，开启重复催眠衰减。移动忽略墙的路径限制、步速按等级。挂载落水组件 | [[reference/components/sleeper#关键接口]]、[[reference/components/locomotor#关键接口]]、[[reference/components/drownable#关键接口]]、[装配](../../../raw/current/scripts/prefabs/toadstool.lua#L886-L896)、[测试](../../../raw/current/scripts/prefabs/toadstool.lua#L650-L656) |
| `health`、`healthtrigger`、`combat`、`explosiveresist` | 常规死亡淡出交图。阶段走血量监听。攻击距离 7，3 秒重选一次目标，并安装留敌回调。挂载爆炸抗性，走组件默认配置 | [[reference/components/health#关键接口]]、[[reference/components/healthtrigger#关键接口]]、[[reference/components/combat#关键接口]]、[[reference/components/explosiveresist#关键接口]]、[装配](../../../raw/current/scripts/prefabs/toadstool.lua#L898-L913)、[距离](../../../raw/current/scripts/tuning.lua#L2445-L2448) |
| `sanityaura`、`epicscare`、`timer` | 开始持续引导时设大额负精神光环，清理时归零。引导节拍和吼叫调用威吓，技能和引导用具名计时 | [[reference/components/sanityaura#关键接口]]、[[reference/components/epicscare#关键接口]]、[[reference/components/timer#关键接口]]、[装配](../../../raw/current/scripts/prefabs/toadstool.lua#L915-L920)、[引导消费者](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L115-L151)、[吼叫](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L499-L510) |
| `grouptargeter`、`knownlocations`、`groundpounder` | 以出生点刷新玩家候选和换目标。震地走环模式，3 圈都有伤害与破坏，推船圈设为 0 | [[reference/components/grouptargeter#关键接口]]、[[reference/components/knownlocations#关键接口]]、[[reference/components/groundpounder#关键接口]]、[玩家候选表](../../../raw/current/scripts/prefabs/toadstool.lua#L482-L519)、[装配](../../../raw/current/scripts/prefabs/toadstool.lua#L922-L933) |
| helper 带入 `burnable`、`propagator`、`freezable` | 大型角色燃烧效果，不传播接收的热，超大型冰冻效果，冻结阻力 4 且开启衰减 | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[[reference/components/freezable#关键接口]]、[宿主装配](../../../raw/current/scripts/prefabs/toadstool.lua#L935-L937)、[燃烧组件](../../../raw/current/scripts/standardcomponents.lua#L277-L287)、[冰冻组件](../../../raw/current/scripts/standardcomponents.lua#L370-L376) |
| `health`／`combat` Replica、`_fade` | 前两项随组件装配走复制注册。独立的 `net_smallbyte` 同步灯光淡变的进度，客户端监听 `fadedirty`。音乐事件在非专服本地按距离推送 | [复制名单](../../../raw/current/scripts/entityreplica.lua#L5-L16)、[淡光消费者](../../../raw/current/scripts/prefabs/toadstool.lua#L153-L193)、[网络壳与监听](../../../raw/current/scripts/prefabs/toadstool.lua#L861-L875) |
| `SGtoadstool`、`brains/toadstoolbrain` | 主模拟安装。状态图消费攻击／引导／离场请求，Brain 负责决策 | [[reference/stategraphs/SGtoadstool]]、[[reference/mechanisms/ai/toadstoolbrain]]、[加载](../../../raw/current/scripts/prefabs/toadstool.lua#L144)、[安装](../../../raw/current/scripts/prefabs/toadstool.lua#L939-L947) |

## 常见陷阱与限制

- 「砍帽召唤」指砍[[reference/prefabs/toadstool-cap#毒菌蟾蜍帽|洞穴蘑菇帽]]。战斗中砍掉已链接的孢子帽则降低强化计数，首领属性是否变化由阈值和冻结状态决定。[召唤](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L122-L154)、[解绑](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L478)
- 调战利品时区分掉落表、阶段直接抛出与尸体缓存。第一处控制正常击杀名单，第二处在相应血量回调自行投掷，第三处受死亡时间线与是否完成留尸替换影响。[阶段生成](../../../raw/current/scripts/prefabs/toadstool.lua#L695-L737)、[第 35 帧](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L458-L467)、[结算分流](../../../raw/current/scripts/entityscript.lua#L2189-L2205)

## 验证记录

- 2026-11-22，Steam buildid 26474873。核对双形态与附带尸体注册、帽子触发、阶段与强化、炸弹落地、掉落和留尸分支。
- 2026-11-29，Steam buildid 26797476。复核四个炸弹注册、投射与爆炸、存档、清理及译名。既有 Lua 来源与 26474873 逐文件一致，所引简中名称在两版一致。
- 未展开动画包、全量预载项、节日额外掉落、尸体被啃食后的全套处理和深层组件副作用。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
