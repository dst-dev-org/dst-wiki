---
title: "远古守护者（minotaur）"
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: "定位遗迹迷宫的远古守护者生成与重置、受击变身和撞柱落石，区分本体掉落、休眠留尸和延迟装箱。"
aliases: ["minotaur", "minotaur_spawner", "minotaur_ruinsrespawner_inst", "minotaurchestspawner", "minotaurcorpse", "远古守护者", "远古守护者刷新", "远古守护者落石", "远古守护者掉落", "守护者宝箱生成", "远古守护者留尸"]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/minotaur.lua", "prefabs/ruinsrespawner.lua", "map/tasks/ruins.lua", "map/rooms/cave/ruins.lua", "map/layouts.lua", "map/static_layouts/walledgarden.lua", "components/objectspawner.lua", "components/retrofitcavemap_anr.lua", "prefabs/pillar.lua", "prefabs/ruins_cavein_obstacle.lua", "components/quaker.lua", "entityreplica.lua", "entityscript.lua", "standardcomponents.lua", "components/combat.lua", "components/health.lua", "components/corpsepersistmanager.lua", "components/mutatedbuzzardmanager.lua", "prefabs/world.lua", "prefabs/forest.lua", "prefabs/cave.lua", "componentutil.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "stategraphs/commonstates.lua", "stategraphs/SGminotaur.lua", "brains/minotaurbrain.lua", "components/lootdropper.lua", "tuning.lua", "mathutil.lua", "fx.lua", "prefabs/treasurechest.lua", "prefabs/winter_ornaments.lua", "containers.lua", "prefabs/atrium_key.lua", "prefabs/atrium_gate.lua", "util.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古守护者（minotaur）

## 快速判断

- 远古守护者是遗迹迷宫的首领。迷宫布局放置初始生成器，留在场地上的刷新器响应遗迹重置并追踪本体。[[reference/prefabs/minotaur#生成刷新与出生点|生成、刷新与出生点]]
- 普攻、冲刺挥击和跳砸的提交时点见 [[reference/stategraphs/SGminotaur#关键流程|状态图]]，选招门禁见 [[reference/mechanisms/ai/minotaurbrain#关键流程|行为树]]。受击变身和撞柱发起落石由本体回调处理。[[reference/prefabs/minotaur#受击阶段与场地碰撞|受击阶段与场地碰撞]]
- 原版洞穴的正常击杀走死亡态，处理掉表并排程出箱。若额外启用留尸，休眠早切可跳过死亡态，连出箱排程一并跳过。[[reference/prefabs/minotaur#死亡掉落留尸与奖励箱|死亡掉落、留尸与奖励箱]]

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `minotaur` | `fn` 预置动画、声音、动态阴影、小地图图标、网络及巨型生物物理，`SetPristine` 后客户端返回 | 主模拟安装组件、碰撞回调、`SGminotaur`、`minotaurbrain`。简中名对应 `STRINGS.NAMES.MINOTAUR`。[构造](../../../raw/current/scripts/prefabs/minotaur.lua#L488-L554) · [注册](../../../raw/current/scripts/prefabs/minotaur.lua#L731-L734) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L348265-L348267) |
| `minotaur_spawner` | `RuinsRespawner.WorldGen("minotaur")` 共用非联网生成器工厂，运行时将 prefab 名设为 `minotaur_ruinsrespawner_inst` | 置位 `resetruins`，排零延时生成。[工厂及派生名](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L52-L100) |
| `minotaur_ruinsrespawner_inst` | `RuinsRespawner.Inst("minotaur")` 安装 `objectspawner`，监听世界的 `resetruins` | 维护本体拥有清单和待重置标记，常规构造等待事件或读档标记。[构造及存读档](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L15-L85) |
| `minotaurchestspawner` | `chestfn` 创建非联网 `CLASSIFIED` 实体，正常等 3 秒，读档改为立即生成 | 本体死亡态创建该生成器。实际容器 `minotaurchest` 另有工厂，见 [[reference/prefabs/treasurechest#大号华丽箱子|大号华丽箱子]]。[生成器](../../../raw/current/scripts/prefabs/minotaur.lua#L668-L690) · [死亡接线](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L341-L361) |
| `minotaurcorpse` | 尸体表项由 `MakeCreatureCorpse` 派生 `creature.."corpse"`；共享工厂联网，主模拟装载表项指定的图 | 有 `epiccorpse` 标签，复用 `SGminotaur`，查 [[reference/prefabs/minotaur#死亡掉落留尸与奖励箱|留尸门禁]]。[定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1249-L1259) · [派生名](../../../raw/current/scripts/prefabs/corpses.lua#L589) · [端分界](../../../raw/current/scripts/prefabs/corpses.lua#L662-L685) · [装图与返回](../../../raw/current/scripts/prefabs/corpses.lua#L768-L814) · [登记](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909) |

同文件的 `minotaur_blood_big` 由 [[reference/prefabs/mushtree_tall_webbed_burntfx#混合项大血滴的伤害与生成归属|大血滴条目]] 管理。三个小血滴由 [[reference/prefabs/minotaur_blood1#注册与构造|通用 FX 血滴条目]] 管理。专属冬季盛宴挂饰 `winter_ornament_boss_minotaur` 属 [[reference/prefabs/winter-ornaments#注册与构造|挂饰工厂]]，按活动掉落消费者结算。 [小血滴注册表](../../../raw/current/scripts/fx.lua#L2317-L2342) · [挂饰工厂](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L249-L253) · [守护者款](../../../raw/current/scripts/prefabs/winter_ornaments.lua#L282)

## 关联机制导航

| 类型／对象 | 用法、端与生效条件 | Wiki／源码证据 |
|---|---|---|
| SG／Brain | 本体主模拟安装 `SGminotaur` 和 `minotaurbrain`；尸体使用同一图的尸体状态 | [[reference/stategraphs/SGminotaur]] · [[reference/mechanisms/ai/minotaurbrain]] · [本体装配](../../../raw/current/scripts/prefabs/minotaur.lua#L533-L543) |
| 组件：`locomotor`、`drownable`、`knownlocations` | 主模拟步速 5、跑速 17，安装落水组件，零延时记 `home` 供仇恨和 AI 读取 | [[reference/components/locomotor]] · [[reference/components/drownable]] · [[reference/components/knownlocations]] · [挂载](../../../raw/current/scripts/prefabs/minotaur.lua#L533-L537) · [记家](../../../raw/current/scripts/prefabs/minotaur.lua#L293-L295) · [回调安装](../../../raw/current/scripts/prefabs/minotaur.lua#L575-L584) · [数值](../../../raw/current/scripts/tuning.lua#L619-L625) |
| 组件／Replica：`combat`、`health` | 主模拟生命 10000、基础伤害 100、基础普攻间隔 2 秒，出招／命中基础范围 3.6／4.6；两组件进入公共 Replica 注册 | [[reference/components/combat#关键接口]] · [[reference/components/health#关键接口]] · [挂载](../../../raw/current/scripts/prefabs/minotaur.lua#L548-L567) · [数值](../../../raw/current/scripts/tuning.lua#L619-L625) · [Replica 表](../../../raw/current/scripts/entityreplica.lua#L5-L30) |
| 组件：`groundpounder`、`timer`、`sleeper` | 主模拟的跳砸震圈、招式与恢复计时、睡醒回调；两圈伤害，平台推力圈数为 0 | [[reference/components/groundpounder#关键接口]] · [[reference/components/timer]] · [[reference/components/sleeper]] · [睡醒测试及装配](../../../raw/current/scripts/prefabs/minotaur.lua#L111-L131) · [组件配置](../../../raw/current/scripts/prefabs/minotaur.lua#L543-L575) |
| 组件：`inspectable`、`maprevealable` | 主模拟安装检查与揭图；公共构造上小地图图标是 `atrium_key.png`，限制 `nightmaretracker`。初始化的零延时检查发现钥匙标签已置位时关闭图标并移除揭图组件 | [[reference/components/inspectable]] · [[reference/components/maprevealable]] · [公共构造](../../../raw/current/scripts/prefabs/minotaur.lua#L488-L502) · [挂载](../../../raw/current/scripts/prefabs/minotaur.lua#L575-L584) · [移除](../../../raw/current/scripts/prefabs/minotaur.lua#L459-L464) |
| Helper 组件：`burnable`、`propagator`、`freezable` | 主模拟先通过大号生物燃烧 helper 添挂前两者，再通过中型生物冻结 helper 添挂后者 | [[reference/components/burnable]] · [[reference/components/propagator]] · [[reference/components/freezable]] · [调用](../../../raw/current/scripts/prefabs/minotaur.lua#L586-L587) · [燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L287) · [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L352-L359) |
| 组件：`lootdropper`、`deathloothandler` | 主模拟挂共享表，死亡态调用 `DropDeathLoot` 时动态补 `deathloothandler`，按留尸标记决定存表或落地 | [[reference/components/lootdropper]] · [[reference/components/deathloothandler]] · [挂表](../../../raw/current/scripts/prefabs/minotaur.lua#L569-L570) · [结算](../../../raw/current/scripts/entityscript.lua#L2172-L2205) |
| 组件：`objectspawner` | 两个遗迹生成器用它登记和恢复所拥有的本体引用 | [[reference/components/objectspawner]] · [登记及恢复](../../../raw/current/scripts/components/objectspawner.lua#L7-L40) · [挂载](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L52-L75) |
| 关联 Prefab：血滴、块状废墟、柱 | 阶段任务发出血滴，碰撞回调发起震动与落石选点 | [[reference/prefabs/minotaur_blood1#关联机制导航|小血滴]] · [[reference/prefabs/cave-rock-obstacles#块状废墟|块状废墟]] · [大血滴、小血滴生成](../../../raw/current/scripts/prefabs/minotaur.lua#L306-L339) · [遗迹柱标签](../../../raw/current/scripts/prefabs/pillar.lua#L22-L29) |
| 关联 Prefab：奖励 | 直接掉表含守护者之角、支柱蓝图和雕塑草图；钥匙从奖励箱生成器进入容器；冬季盛宴挂饰由 `DropLoot` 消费活动表 | [[reference/prefabs/boss-parts#获得|守护者之角]] · [[reference/prefabs/support_pillar|支撑支柱]] · [[reference/prefabs/sketches|草图]] · [[reference/prefabs/atrium-key|远古钥匙]] · [直接表](../../../raw/current/scripts/prefabs/minotaur.lua#L49-L62) · [装箱](../../../raw/current/scripts/prefabs/minotaur.lua#L613-L639) · [活动](../../../raw/current/scripts/components/lootdropper.lua#L447-L465) |
| 资源：`rook`／`rook_rhino` | 公共端设 bank/build，二阶段换 `rook_rhino_damaged_build`；素材表另声明 `rook_attacks.zip` | [声明](../../../raw/current/scripts/prefabs/minotaur.lua#L3-L12) · [默认 bank/build](../../../raw/current/scripts/prefabs/minotaur.lua#L513-L514) · [换外观](../../../raw/current/scripts/prefabs/minotaur.lua#L180-L185) |

## 生成、刷新与出生点

遗迹迷宫任务 `TheLabyrinth` 选择一个 `RuinedGuarden` 房间。房间要求 `minotaur_spawner`，`WalledGarden` 静态布局实际放置生成器。生成器切换运行时名后，零延时走与复刷共用的 `tryspawn`。[任务](../../../raw/current/scripts/map/tasks/ruins.lua#L108-L120) · [房间](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L490-L501) · [布局接线](../../../raw/current/scripts/map/layouts.lua#L790-L799) · [摆放](../../../raw/current/scripts/map/static_layouts/walledgarden.lua#L85-L97) · [首次生成](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L88-L100)

遗迹大门重置链推送世界事件 `resetruins`。刷新器置标记，随机等待最多 0.75 秒，仅在拥有清单为空时清工作物、生成本体并为其设置 `spawnlocation`，随后清标记。清单由本体的 `onremove` 缩减，仍留在场上的死亡本体会继续占位。留尸替换移除旧本体，而这条工厂调用未传 `listenforprefabsawp` 选项，尸体可以与刷新后新生的本体共存。[重置广播](../../../raw/current/scripts/prefabs/atrium_gate.lua#L402-L422) · [标记、清单、复刷](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L34) · [事件与选项](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L65-L85) · [无选项注册](../../../raw/current/scripts/prefabs/minotaur.lua#L731-L734) · [尸体替换移除](../../../raw/current/scripts/componentutil.lua#L1593-L1601)

`home` 是本体零延时记录的 AI/仇恨位置，`spawnlocation` 是落石取样中心。本体保存和读取 `spawnlocation` 的回调虽有定义，实际挂上的是 `OnLoadPostPass`，缺值时从 `Ents` 取首个遍历命中的刷新器位置。旧档补齐刷新器的迁移分支见 [[reference/components/retrofitcavemap_anr#关键接口|遗迹补档]]。[记家](../../../raw/current/scripts/prefabs/minotaur.lua#L293-L295) · [读档后补](../../../raw/current/scripts/prefabs/minotaur.lua#L449-L477) · [接线](../../../raw/current/scripts/prefabs/minotaur.lua#L582-L606) · [旧档刷新器](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L314-L346)

## 受击阶段与场地碰撞

- 生命比例严格低于 0.6 时，`OnAttacked` 先锁存二阶段、换受损外观并加 `shadow_aligned`，再检查攻击者。棋子攻击者早退，其他情况设置目标并以基础距离 40 尝试向最多 5 个合格棋子分享，以低血量且尚无任务为条件开启 0.2 秒周期检查。工厂零延时也无参数调用同一回调。跳砸资格在 Brain 中独立检查，恰好 60% 即可继续判定。 [阶段与分享](../../../raw/current/scripts/prefabs/minotaur.lua#L105-L109) · [回调](../../../raw/current/scripts/prefabs/minotaur.lua#L166-L197) · [初始化](../../../raw/current/scripts/prefabs/minotaur.lua#L582-L589) · [分享消费者](../../../raw/current/scripts/components/combat.lua#L188-L222) · [跳砸判定](../../../raw/current/scripts/brains/minotaurbrain.lua#L97-L123)
- 周期检查按当前生命比例分别掷大、小血滴。比例从 60% 降至 0% 时，传给 `Remap` 的对应端点是大血滴 1% → 5%、小血滴 1% → 80%。大血滴门禁数的是距起点 5 范围内已经生成的 `bigshadowtentacle`，少于 5 时才在半径 4 上落血滴。触手由血滴自身在 21 帧回调生成，排队中的血滴可超过相同计数门槛。小血滴在本体位置生成，另随机旋转。[检查与生成](../../../raw/current/scripts/prefabs/minotaur.lua#L166-L177) · [映射](../../../raw/current/scripts/mathutil.lua#L19-L21) · [血滴位置与计数](../../../raw/current/scripts/prefabs/minotaur.lua#L298-L339) · [触手延时](../../../raw/current/scripts/prefabs/minotaur.lua#L716-L724)
- 碰撞入口跳过无效对象、已记为近期撞过的对象、`player` 和速度平方低于 42 的情况。2 帧后对仍有效且未记账的对象执行：`charge_barrier` 发眩晕事件；`quake_on_charge` 则发柱抖动并尝试触发小地震和落石。遗迹柱有两个标签，块状废墟有 `charge_barrier`。小震广播受被撞物自己的 20 秒 `ram_quake` 门禁约束；实际落石另需本体距 `spawnlocation` 严格小于 25、采样点可通行且 4 内无带 `quake_on_charge` 的柱。碰撞拆物与实际战斗命中分别见 [[reference/stategraphs/SGminotaur#关键流程|冲刺与跳砸]]。 [碰撞与地震](../../../raw/current/scripts/prefabs/minotaur.lua#L207-L291) · [落石选点](../../../raw/current/scripts/prefabs/minotaur.lua#L341-L383) · [柱标签](../../../raw/current/scripts/prefabs/pillar.lua#L22-L29) · [废墟标签](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L321-L333) · [世界地震监听](../../../raw/current/scripts/components/quaker.lua#L746-L751)

## 死亡掉落、留尸与奖励箱

原版洞穴宿主在本版默认走普通击杀。该图接通用尸体状态，月裂隙附身与裂隙前变异所需状态在此图均未安装。通用世界组件可收留尸规则，同版 scripts 中 `AddPersistSourceFn` 的原版调用来自地表森林挂载的晶冠秃鹫管理器。下表的留尸是在额外规则或 `forcecorpse` 启用时才可达的分支。 [通用尸体接线](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L762-L767) · [变异资格](../../../raw/current/scripts/componentutil.lua#L1472-L1487) · [世界组件](../../../raw/current/scripts/prefabs/world.lua#L594) · [森林安装](../../../raw/current/scripts/prefabs/forest.lua#L744-L748) · [洞穴工厂](../../../raw/current/scripts/prefabs/cave.lua#L584) · [留尸规则登记](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L395-L410)

实际进入 `death` 时，SG 先把本体设为不可存档，立即调用 `DropDeathLoot`，再创建 `minotaurchestspawner`。基础表为肉 ×8、`support_pillar_scaffold_blueprint`、守护者之角和 `chesspiece_minotaur_sketch` 各 ×1，每条概率 1.00。未走留尸时交 `DropLoot` 在本体位置出物，其燃烧改写仍生效。冬季盛宴开启且实际走到 `DropLoot` 时，`MINOTAUR` 表项增加普通挂饰 ×1 与专属挂饰 ×1；尸体发放保存的清单时按原生物名查活动表。[死亡态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L341-L361) · [共享表](../../../raw/current/scripts/prefabs/minotaur.lua#L49-L62) · [列表／出物分流](../../../raw/current/scripts/entityscript.lua#L2188-L2205) · [必进项](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) · [出物改写及活动](../../../raw/current/scripts/components/lootdropper.lua#L415-L465) · [挂饰表项](../../../raw/current/scripts/tuning.lua#L3613) · [尸体发放](../../../raw/current/scripts/prefabs/corpses.lua#L489-L495) · [尸体覆写名](../../../raw/current/scripts/prefabs/corpses.lua#L744-L745)

| 路径 | 清单及奖励箱的变化 | 同版证据 |
|---|---|---|
| 符合留尸条件且先进入 `death` | `DropDeathLoot` 写入已结算等级并把 `GenerateLoot` 结果存入 `deathloothandler`，箱生成器照常建立；死亡动画结束可进 `corpse`，期间休眠也可早切。替换成功将清单转给尸体，之后尸体退场等路径调用 `DropCorpseLoot` | [死亡态](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L341-L375) · [清单](../../../raw/current/scripts/entityscript.lua#L2172-L2205) · [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) · [转移](../../../raw/current/scripts/componentutil.lua#L1563-L1601) · [尸体退场](../../../raw/current/scripts/prefabs/corpses.lua#L158-L172) |
| 符合留尸条件，休眠早于 SG 消费 `death` | Health 可直进带 `dead` 的 `corpse` 并同步要求替换，同次死亡跳过本体的 `DropDeathLoot` 和排箱；仍然执行实体层的击杀成就回调 | [死亡发事件和早切](../../../raw/current/scripts/components/health.lua#L561-L608) · [监听先执行，SG 后入队](../../../raw/current/scripts/entityscript.lua#L1312-L1348) · [已处于 dead 的门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [成就](../../../raw/current/scripts/prefabs/minotaur.lua#L199-L201) · [监听安装](../../../raw/current/scripts/prefabs/minotaur.lua#L589-L590) |
| 已切 `corpse`，替换时再判条件 | SG 确认支持 `corpse` 后，通用 helper 再查强制留尸、燃烧与当前世界保留规则等。替换失败走移除碰撞和侵蚀，早切漏掉的清单和箱不会在该处分派 | [留尸及复判](../../../raw/current/scripts/componentutil.lua#L1472-L1475) · [实际门禁与替换](../../../raw/current/scripts/componentutil.lua#L1546-L1603) · [世界保留选择](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97) · [替换失败与时点](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2585) |

死亡态把箱生成器安排在本体位置，并按 `TILE_SCALE` 的 1 至 8 倍逐次尝试 `PutBackOnGround`。未找到可用位置仍留有生成器。常规 3 秒后创建容器并填货，读档路径取消延迟并立即创建；如果原本体在装箱时仍有效且带 `death` 状态标签，装箱函数同时关闭它的钥匙图标并移除揭图组件。 [找点与排箱](../../../raw/current/scripts/stategraphs/SGminotaur.lua#L345-L361) · [找点实现](../../../raw/current/scripts/entityscript.lua#L1915-L1934) · [生成与清理](../../../raw/current/scripts/prefabs/minotaur.lua#L613-L690)

装箱时先查世界标签 `ATRIUM_KEY_FOUND`。未置位便生成一把远古钥匙并交容器，钥匙构造本身随即置位。然后按十二格扣一格和九个候选条目取较小值，从九条中无放回抽七至九条，各条内部再选一种物品并单独掷堆量。因此有可能抽不到铥矿条目；抽到铥矿条目给 8～14，抽到铥矿碎片条目给 12～36。旧箱在遗迹重置时先关箱、丢出所存物，再移除。[[reference/prefabs/treasurechest#大号华丽箱子|容器工厂与重置]] · [候选表](../../../raw/current/scripts/prefabs/minotaur.lua#L64-L75) · [装箱](../../../raw/current/scripts/prefabs/minotaur.lua#L613-L639) · [钥匙工厂置位](../../../raw/current/scripts/prefabs/atrium_key.lua#L84-L92) · [格位](../../../raw/current/scripts/containers.lua#L95-L114) · [格位配置别名](../../../raw/current/scripts/containers.lua#L1254) · [抽取实现](../../../raw/current/scripts/util.lua#L301-L310) · [旧箱清理](../../../raw/current/scripts/prefabs/treasurechest.lua#L538-L555)

## 验证记录

- 2026-11-22，Steam buildid 26474873，核对工厂及译名、场地刷新和读档、组件接线、受击阶段与碰撞、直接掉落、休眠留尸和装箱条件。
- 未覆盖动画资源实际时长、地图工具覆盖布局、外部模组添加的留尸规则。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
