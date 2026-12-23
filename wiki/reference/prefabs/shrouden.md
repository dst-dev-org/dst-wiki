---
title: "暗影憎恶（shrouden）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "藏影女王退场时生成暗影憎恶。查竞技场交接、血量解锁、脱战重置，以及掉落后踩踏水洼何时结算试炼。"
aliases: ["shrouden", "暗影憎恶", "暗影憎恶怎么召唤", "女王转暗影憎恶", "暗影憎恶掉落", "暗影憎恶踩水洼", "暗影憎恶脱战重置", "暗影憎恶阶段"]
tags: [prefab, creature, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shrouden.lua", "stategraphs/SGshrouden.lua", "brains/shroudenbrain.lua", "stategraphs/SGcharlie_boss.lua", "prefabs/atrium_gate.lua", "prefabs/atrium_markers.lua", "prefabs/atriumroom_defs.lua", "prefabs/charlie_boss_trial.lua", "prefabs/charliearena_spike.lua", "components/map.lua", "componentutil.lua", "components/healthtrigger.lua", "components/lootdropper.lua", "components/atriumritualorgantracker.lua", "entityreplica.lua", "entityscript.lua", "prefabs/shrouden_optic_blast.lua", "prefabs/honey_trail.lua", "prefabs/gelblob_attach_fx.lua", "prefabs/gelblob.lua", "prefabs/shadowthrall_hands.lua", "prefabs/shadowthrall_horns.lua", "prefabs/shadowthrall_mouth.lua", "prefabs/shadowthrall_wings.lua", "stategraphs/SGshadowthrall_wings.lua", "prefabs/shadowthrall_projectile_fx.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影憎恶（shrouden）

## 快速判断

- 暗影憎恶是中庭仪式竞技场中接续藏影女王的 Boss。女王的 `death_spawn_shrouden` 执行生成，女王在场内时才移交试炼跟踪。远古大门推动场景切换，试炼负责接管在册首领。[仪式场景](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826)、[实际生成与交接](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1189-L1210)、[试炼监听](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L76-L87)
- 查攻击和掉落时序用 [[reference/stategraphs/SGshrouden|暗影憎恶状态图]]，查普攻和远攻请求用 [[reference/mechanisms/ai/shroudenbrain|暗影憎恶行为树]]。生命耗尽后先掉两批战利品，之后需要踩水洼；最后状态超时才会在竞技场内触发试炼胜利事件。[两批掉落](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L918-L934)、[第二批](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L982-L987)、[踩踏门槛](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1135-L1169)、[最终事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1257-L1261)

## 注册与构造

| 注册名 | 工厂和端边界 | 用途 |
|---|---|---|
| `shrouden` | `prefabs/shrouden.lua` 的 `fn`。先建 Transform、AnimState、Light、SoundEmitter、Network 和巨型物理，设六向、`shrouden` bank、`shrouden_build` 和标记，再建表现同步。`SetPristine` 后非主模拟端绑定 dirty 事件并返回，主模拟端安装组件、`SGshrouden` 与 `shroudenbrain`。 | 中庭试炼第二个首领，默认生命 16000、移速 3、战斗伤害 225、基础位面 35、攻击距离 11，普通战斗伤害对玩家的系数 0.75。[注册](../../../raw/current/scripts/prefabs/shrouden.lua#L1621-L1622)、[联网和物理](../../../raw/current/scripts/prefabs/shrouden.lua#L1298-L1345)、[端分界](../../../raw/current/scripts/prefabs/shrouden.lua#L1369-L1407)、[位面与移动等装配](../../../raw/current/scripts/prefabs/shrouden.lua#L1409-L1446)、[调值](../../../raw/current/scripts/tuning.lua#L9753-L9772) |
| `shrouden_eye_fx` | 同文件由独立的 `eyefn` 返回。死亡状态以单槽生成、同步动画，并在退出水洼链或宿主移除时清理。 | 注册归 [[reference/prefabs/shrouden_eye_fx#死亡水洼中的出现与清理|死亡水洼眼睛]]。[同文件返回](../../../raw/current/scripts/prefabs/shrouden.lua#L1621-L1622)、[状态图的生成与清理](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L237-L256) |

简中 `STRINGS.NAMES.SHROUDEN` 为“暗影憎恶”。显示函数按本地 `ThePlayer` 的条件依次尝试 `shadowthrall_parasite_mask` → “暗域”、装备含 `ancient_reader` → “异者”、`player_shadow_aligned` → “藏”。未命中时显示函数返回 `nil`，走常规名称回退。[中译键](../../../raw/current/scripts/languages/chinese_s.po#L352155-L352172)、[覆写优先级](../../../raw/current/scripts/prefabs/shrouden.lua#L1210-L1222)、[显示名回退](../../../raw/current/scripts/entityscript.lua#L687-L692)

## 生成与竞技场交接

1. 大门仪式计时推进 `SUMMONED`，世界事件 `ms_charliearena_morphatrium` 由 `atrium_markers` 接收并尝试送入 ATRIUM 虚拟房间集的 `boss1`。传送序列未能启动时，事件回调仍先执行，随后直接切房间。`boss1` 布局在房间原点生成 `charlie_boss_trial` 并初始化，场地先生成藏影女王、进 `spawn`、挂跟踪监听。大门此时的仪式布景掉落另走回调。[[reference/prefabs/charlie_boss#竞技场生成跟踪与结算|试炼宿主与前段遭遇]]。[大门计时](../../../raw/current/scripts/prefabs/atrium_gate.lua#L746-L749)、[大门事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826)、[房间事件消费者](../../../raw/current/scripts/prefabs/atrium_markers.lua#L208-L239)、[布局](../../../raw/current/scripts/prefabs/atriumroom_defs.lua#L45-L62)、[首个 Boss](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L175-L180)
2. 藏影女王 `death_spawn_shrouden` 超时选择自记 `spawnpoint`，其次在场内尝试房间集中心，最后回退女王当前位置。它生成 `shrouden`、尝试传递模块级 AOE 标签集、设置坐标、进入 `spawn`。AOE 标签集只在憎恶模块尚未建立该集合且来源 prefab 为 `charlie_boss` 时继承；自行建立时排除已列出的暗影阵营类型。仅女王在场内才发 `track_charlie_boss`，试炼将监听从旧 Boss 切到新实例。[[reference/prefabs/charlie_boss#死亡掉落与暗影憎恶交接|女王的死亡交接]]。[生成顺序](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1169-L1216)、[AOE 标签集](../../../raw/current/scripts/prefabs/shrouden.lua#L74-L89)、[跟踪换绑](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L62-L87)、[换绑回调](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1076-L1086)
3. `spawn` 第 1 帧检查场内并发 `ms_charliearena_becomeunstable`。若此前存档保留 `changearena`，回读后也会补发。试炼收到后标记不稳定并发 `ms_charliearena_expand`，`atrium_markers` 扩竞技场地块。地图场内判定要求 ATRIUM 房间集已离开大厅，且位置在该房间集内。憎恶将首次 `IsInArena()` 的结果缓存，并据此设置 `epicscare` 距离。运行中迁移位置时需考虑该缓存。[生成帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L449-L480)、[读档补发](../../../raw/current/scripts/prefabs/shrouden.lua#L775-L788)、[试炼扩场](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L992-L1008)、[接线](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1122-L1123)、[地块更新](../../../raw/current/scripts/prefabs/atrium_markers.lua#L241-L247)、[地图判定](../../../raw/current/scripts/components/map.lua#L1588-L1600)、[宿主缓存](../../../raw/current/scripts/prefabs/shrouden.lua#L91-L109)

## 阶段与脱战重置

`healthtrigger` 在向下穿越阈值时按从高到低运行回调，向上穿越按从低到高；判断比较旧值及新值，阶段是回调写入的当前能力。工厂先配置满血阶段。读档再从最深阶段向上找首个满足 `healthpct <= hp` 的项。下表按常规掉血顺序列增量。[阶段表](../../../raw/current/scripts/prefabs/shrouden.lua#L521-L598)、[工厂安装](../../../raw/current/scripts/prefabs/shrouden.lua#L1477-L1484)、[过线逻辑](../../../raw/current/scripts/components/healthtrigger.lua#L25-L39)、[读档](../../../raw/current/scripts/prefabs/shrouden.lua#L739-L772)

| 阈值 | 首次掉至该阶段的增量 |
|---|---|
| 满血 | 传送、光束、强化召唤、出地自动接招、地刺调度均关闭。状态记下强制挑衅，启用战吼。 |
| `0.95` | 开放传送和场地地刺调度；发开启事件仍需场内且已有战斗目标。 |
| `5/6` | 开放普通光束。 |
| `2/3` | 开放加强召唤、双翼连光束、出地自动接招。 |
| `1/3` | 开放宽化请求。光束循环第 75 帧检查当前标志。 |

- `combat` 每秒调用重选。场内小组取场内活人，场外取距憎恶严格小于 30 且在场外的活人，候选要可见或处于 `devoured`。真正重选排除吞入者；当前目标的保留函数另允许 `devoured` 通过 `CanTarget` 的门，再查场内外与场外距离。小组目标还有威胁档用途，至多一人会将按 DPS 算出的档位下调一档。三个威胁档对应攻击周期 3／2.75／2.5 秒和门户冷却 5／4／3 秒。DPS 更新只应用不低于当前的档位并重排降档任务，20 秒降一档。[目标分组、重选与保留](../../../raw/current/scripts/prefabs/shrouden.lua#L337-L456)、[重选周期](../../../raw/current/scripts/prefabs/shrouden.lua#L1399-L1407)、[威胁档](../../../raw/current/scripts/prefabs/shrouden.lua#L600-L631)、[门户档位应用](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1390-L1402)、[调值](../../../raw/current/scripts/tuning.lua#L9753-L9772)
- 丢目标后每秒检查小组人数，有人就将计数置零。连续检查为空时先累计 9 次，下一次空检查执行脱战：关闭地刺请求，并启动每 3 秒复查的重置任务。新战斗目标会取消两类任务。场内正常重置要 ATRIUM 房间集报告玩家数为 0；场外会撤销该任务。重置走记忆出生点或房间中心，进入 `spawn_loop`，回满血、复原初始阶段并发 `resetboss`。本体存档保存 `changearena` 与掉落进度 `looted`；读档时存活、无战斗目标且无现成任务，满血安排零延时强制尝试重置，非满血的首个普通尝试延至 30 秒。强制仍受场内检查约束。[重置与新目标](../../../raw/current/scripts/prefabs/shrouden.lua#L635-L683)、[脱战与死亡](../../../raw/current/scripts/prefabs/shrouden.lua#L685-L731)、[存读](../../../raw/current/scripts/prefabs/shrouden.lua#L739-L772)、[房间集玩家查询](../../../raw/current/scripts/componentutil.lua#L2443-L2453)

## 掉落与试炼结算

| 时点 | 战利品与持久状态 |
|---|---|
| `death` 第 71 帧 | `shrouden` 表。纯粹恐惧 `horrorfuel` 保底 5，再掷基础概率 0.75 的 1 份；噩梦燃料 `nightmarefuel` 保底 2，再掷基础概率 0.75 的 1 份。调用 `DropDeathLoot` 后记 `looted=1`。冬季盛宴按 `SHROUDEN` 追加 2 件随机基础挂饰和 `winter_ornament_boss_shrouden`。[冬季盛宴配置](../../../raw/current/scripts/tuning.lua#L3642-L3659) [节日追加](../../../raw/current/scripts/components/lootdropper.lua#L447-L456)、[表](../../../raw/current/scripts/prefabs/shrouden.lua#L33-L45)、[纯粹恐惧](../../../raw/current/scripts/languages/chinese_s.po#L346720-L346722)、[噩梦燃料](../../../raw/current/scripts/languages/chinese_s.po#L348940-L348942)、[掉落帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L918-L934) |
| `death_fr94` 进入 | `shrouden2` 表。绝望石 `dreadstone` 与暗影碎布 `voidcloth` 各保底 4，各再掷基础概率 0.75、0.50 的各 1 份；暗影憎恶雕塑草图 `chesspiece_shrouden_sketch` 保底 1。将此批设为从本体内掉出，先设 `overridewinterlootprefabname = ""`，避开第一批的挂饰配置。空键不在排除表中，`monster` 标签仍可能触发通用随机挂饰或食物。[标签](../../../raw/current/scripts/prefabs/shrouden.lua#L1324)、[通用分支](../../../raw/current/scripts/components/lootdropper.lua#L447-L465)。调用 `DropLoot` 后记 `looted=true`。已有任一掉落标记的死亡入口跳向 `death_fr94`，标记为 `true` 则直接进 `death_loop`，避免重复掉落。[表](../../../raw/current/scripts/prefabs/shrouden.lua#L47-L64)、[绝望石](../../../raw/current/scripts/languages/chinese_s.po#L345010-L345012)、[暗影碎布](../../../raw/current/scripts/languages/chinese_s.po#L354145-L354147)、[草图](../../../raw/current/scripts/languages/chinese_s.po#L344110-L344112)、[恢复入口](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L880-L889)、[第二批](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L952-L987) |
| `death_final` 超时 | 完成第 12 次踩踏的第 7 帧进入最终演出。超时后，处于场内才向本体事件监听者发 `ms_charlie_boss_defeated`，随后移除本体。已跟踪该实例的试炼先解绑定，再发世界 `resetvault`、`ms_defeated_shrouden`，同步分片击败标志并开出口。器官跟踪器收到 `ms_defeated_shrouden` 会清表，已启用时另催蠕虫波。[[reference/stategraphs/SGshrouden#死亡踩踏与结算|踩踏时序与条件]]。[踩踏计数](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1135-L1169)、[最终超时](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1205-L1216)、[胜利事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1257-L1261)、[试炼接线](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1076-L1085)、[出入口](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L170-L173)、[器官表](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L12-L26) |

`lootdropper` 逐项处理共享掉落表，概率为 1 的项直接加入，其他项走 `GetChance`，允许幸运来源修正表内基础概率。[逐项实掷](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)、[幸运修正](../../../raw/current/scripts/components/lootdropper.lua#L173-L181)

## 关联机制导航

### 组件与同步

| 类别 | 装配与作用 |
|---|---|
| 表现 | 两端都有 [[reference/components/colouraddersync|colouraddersync]]；非专服安装 [[reference/components/updatelooper|updatelooper]]、创建本地石片和布层，父挂本体并按符号跟随。`portalopen` 控制本地门户环与三层风效。本地实体父挂、记入高亮列表，关门户时由表现回调放回本体池或移除，`music`／`lowhp` 控制音乐，`camerafocus` 控制镜头关注。主模拟写变量，非主模拟端收 dirty；非专服主机也直接调用表现回调。[本地层](../../../raw/current/scripts/prefabs/shrouden.lua#L1238-L1287)、[netvar 与分端](../../../raw/current/scripts/prefabs/shrouden.lua#L1334-L1379)、[门户与风效池](../../../raw/current/scripts/prefabs/shrouden.lua#L814-L929)、[门户同步](../../../raw/current/scripts/prefabs/shrouden.lua#L1021-L1071)、[镜头](../../../raw/current/scripts/prefabs/shrouden.lua#L793-L809)、[音乐](../../../raw/current/scripts/prefabs/shrouden.lua#L1149-L1206) |
| 生命和战斗 | 主模拟端挂 `health`（`nofadeout`）、`combat`、`planarentity`、`planardamage`、`explosiveresist`、`healthtrigger`，调整血量阶段和耐性。`health`、`combat` 使用引擎组件副本通路，状态图和行为树的安装在主模拟端。[工厂设置](../../../raw/current/scripts/prefabs/shrouden.lua#L1395-L1413)、[图与树](../../../raw/current/scripts/prefabs/shrouden.lua#L1442-L1452)、[阶段触发器](../../../raw/current/scripts/prefabs/shrouden.lua#L1477-L1484)、[副本白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[副本构造条件](../../../raw/current/scripts/entityreplica.lua#L34-L60)、[客户端标签反序列化](../../../raw/current/scripts/entityreplica.lua#L74-L85) |
| 行为与场景 | `knownlocations` 记出生点供游荡、重置与避边，`grouptargeter` 记玩家，`dpstracker` 回调威胁调节，`timer` 持有出招冷却，`locomotor` 的路径能力忽略墙。`teleportedoverride` 在场内返回本体当前位置；`epicscare` 和 `sanityaura` 分别调惊吓范围及同侧理智光环。[装配](../../../raw/current/scripts/prefabs/shrouden.lua#L1385-L1390)、[惊吓、目标与移动](../../../raw/current/scripts/prefabs/shrouden.lua#L1415-L1432)、[传送覆盖](../../../raw/current/scripts/prefabs/shrouden.lua#L99-L109)、[理智光环](../../../raw/current/scripts/prefabs/shrouden.lua#L499-L505)、[记出生点](../../../raw/current/scripts/brains/shroudenbrain.lua#L93-L95) |
| 检视和掉落 | 主模拟端加 `inspectable`、`colouradder`、`rainimmunity`（本体为来源）和 `lootdropper`。战斗图和行为树见 [[reference/stategraphs/SGshrouden|SGshrouden]]、[[reference/mechanisms/ai/shroudenbrain|shroudenbrain]]。[组件](../../../raw/current/scripts/prefabs/shrouden.lua#L1388-L1393)、[掉落配置](../../../raw/current/scripts/prefabs/shrouden.lua#L1434-L1440)、[真实安装](../../../raw/current/scripts/prefabs/shrouden.lua#L1442-L1446) |

### 附带实体与清理

| 对象与入口 | 生成／清理关系 |
|---|---|
| `shrouden_eye_fx`、`shrouden_optic_blast_fx` | 眼睛由死亡图复用，在退出或 Boss 移除时清掉。光束由 `optic_blast_appear` 生成，循环状态在传入光束失效时补建；图的正常收尾调用 `KillFx`，非正常提前离开由状态 `onexit` 移除；光束自己也监听 `resetboss`。光束玩法和表现归 [[reference/prefabs/shadow_despawn#挂接伤害归属与清理|附带光束]]。[眼睛](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L237-L256)、[光束生成](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2098-L2118)、[光束兜底](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2189-L2198)、[收尾与退出](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2262-L2306)、[自身重置监听](../../../raw/current/scripts/prefabs/shrouden_optic_blast.lua#L353-L367) |
| `gelblob_attach_fx`、`honey_trail_shrouden_fx` | 地下状态启用凝胶接触；检索到的碰撞范围内实体需未 `suspended` 才进入附着分支，由 Boss 追踪并在脱离范围、被筛掉或进入 `suspended` 时 `KillFX`，停用、休眠或移除时清仍登记的附着体。另按实际马达速度在可通行地块投放地面拖尾，已生成的拖尾由自己的持续时间和退场动画管理。[[reference/prefabs/gelblob_attach_fx|附着黏液]]、[[reference/prefabs/burntground#生成点与宿主调用|凝胶拖尾]]。[地下切换](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L211-L222)、[接触与拖尾生成](../../../raw/current/scripts/prefabs/shrouden.lua#L163-L230)、[附着体清理](../../../raw/current/scripts/prefabs/gelblob_attach_fx.lua#L310-L359)、[凝胶任务生灭](../../../raw/current/scripts/prefabs/shrouden.lua#L233-L285)、[移除清理](../../../raw/current/scripts/prefabs/shrouden.lua#L1224-L1234)、[拖尾自身状态](../../../raw/current/scripts/prefabs/honey_trail.lua#L37-L49) |
| `shadowthrall_hands`、`shadowthrall_horns`、`shadowthrall_mouth`、`shadowthrall_wings` | 门户实例调用 `OnShroudenSummon` 接入专用状态，四种均自己监听 Boss 的 `resetboss` 以移除。双翼生成的 `shadowthrall_projectile_fx` 也单独监听。[[reference/prefabs/shadowthrall_projectile_fx|双翼弹体]]。[[reference/prefabs/shadowthrall-hands-horns#暗影憎恶召唤的同注册个体|双手与犄角]]、[[reference/prefabs/shadowthrall-mouth-wings#裂隙编队与首领召唤|裂口与双翼]]。[共同调用](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L374-L389)、[双手](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L145-L161)、[犄角](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L125-L141)、[裂口](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L192-L210)、[双翼](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L131-L149)、[生成及弹体监听](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L458-L461)、[弹体注册](../../../raw/current/scripts/prefabs/shadowthrall_projectile_fx.lua#L122) |
| `charliearena_spike` | 试炼响应开启请求、周期布置并跟踪；关闭时试炼停止任务、解绑并安排在册刺摧毁。已生成的刺也监听 `resetboss`。憎恶在若干招式的落点调用 `RemoveSpawningArenaSpikes`，按可工作性走摧毁，或在暂不可工作且仍 `persists` 时直接移除。[[reference/prefabs/charlie_boss#竞技场生成跟踪与结算|场地与绝望石矿苗]]。[开关请求](../../../raw/current/scripts/prefabs/shrouden.lua#L509-L519)、[按点清理](../../../raw/current/scripts/prefabs/shrouden.lua#L111-L122)、[试炼生成](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L513-L548)、[试炼关闭处理](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L622-L641)、[刺的重置监听](../../../raw/current/scripts/prefabs/charliearena_spike.lua#L208-L220) |
| `gelblob_small_fx`、`ocean_splash_ripple1`、`ocean_splash_ripple2`、`collapse_small` | 最后踩踏演出抛出七个短寿命小黏块，小黏块落地后自行安排寿命和退场。凝胶落点不可通行且世界有海时从两种水波随机选一；走动碰到可砍／挖矿／锤的目标后延迟复查并摧毁，遇试炼地刺时略过通用倒塌 FX。[[reference/prefabs/eye_charge|小黏块]]、[[reference/prefabs/ocean_splash_med1|海面涟漪]]、[[reference/prefabs/collapse_big|倒塌 FX]]。[抛块](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1225-L1250)、[小黏块寿命](../../../raw/current/scripts/prefabs/gelblob.lua#L755-L787)、[回收检查](../../../raw/current/scripts/prefabs/gelblob.lua#L687-L692)、[小黏块注册](../../../raw/current/scripts/prefabs/gelblob.lua#L966-L970)、[水波生成](../../../raw/current/scripts/prefabs/shrouden.lua#L163-L172)、[碰撞处理](../../../raw/current/scripts/prefabs/shrouden.lua#L287-L333) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。暗影憎恶冬季盛宴第一批追加 2 件基础挂饰和专属挂饰，第二批按空键查表，仍可能随机掉落节日物品。仅静态核对，未实机测试。
- 源码审阅：2026-11-22，Steam buildid 26474873。核验工厂与分端装配、两处女王生成字面命中中的块注释与活动路径、竞技场交接、血量与威胁档、重置、掉落标记和清理所有权。
- 未覆盖：独立关联 Prefab 的其余消费者、实际资源帧长及联机表现。
- 游戏运行：未运行。本页用于追踪原版接入，没有可直接执行的接入示例。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss Prefab]]。
