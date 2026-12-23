---
title: "中庭地标（远古大门、方尖碑、壁画与雕像）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古大门嵌钥后供电，围栏按距离与供电改变通行，柱体为查理仪式定位。仪式标记接收三类供物，竞技场中心标记切换战斗房间。正常击败远古织影者可触发遗迹重置。方尖碑、壁画及雕像各有独立展示规则。"
aliases: ["atrium_gate", "atrium_fence", "pillar_atrium", "atriummarker_gate_center", "atrium_ritual_marking", "atrium_idol", "atrium_overgrowth", "atrium_rubble", "atrium_statue", "atrium_statue_facing", "远古大门", "中庭围栏", "中庭柱体", "仪式标记", "竞技场中心标记", "远古方尖碑", "远古壁画", "远古雕像", "中庭大门怎么开启", "中庭复活远古织影者", "远古大门冷却", "中庭方尖碑怎么读"]
tags: [prefab, worldgen, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/atrium_gate.lua", "prefabs/atrium_fence.lua", "prefabs/fossil_mound.lua", "prefabs/atrium_ritual_marking.lua", "prefabs/atrium_markers.lua", "prefabs/atrium_overgrowth.lua", "prefabs/atrium_rubble.lua", "prefabs/atrium_statue.lua", "prefabs/hats.lua", "components/trader.lua", "components/charliecutscene.lua", "components/inspectable.lua", "actions.lua", "scheduler.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "worldsettings_overrides.lua", "map/static_layouts/rooms/atrium_end/atrium_end.lua", "map/static_layouts/rooms/atrium_hallway_two/one.lua", "map/static_layouts/rooms/atrium_start/atrium_start.lua", "languages/chinese_s.po", "prefabs/atrium_pillar.lua", "prefabs/atrium_ritual_organs.lua", "prefabs/atriumroom_defs.lua", "prefabs/charlie_boss_trial.lua", "prefabs/charlie_hand.lua", "components/virtualroommanager.lua", "components/virtualroomset.lua", "components/entitytracker.lua", "components/atriumritualorgantracker.lua", "components/map.lua", "standardcomponents.lua", "mainfunctions.lua", "map/tasks/ruins.lua", "map/maze_layouts.lua", "map/layouts.lua", "map/static_layouts/archivedoor.lua", "map/static_layouts/rooms/archive_fourblock/one.lua", "map/static_layouts/rooms/archive_start/archive_start.lua", "map/static_layouts/rooms/archive_end/archive_end.lua", "savefileupgrades.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 中庭地标（远古大门、方尖碑、壁画与雕像）

## 快速判断

- 要复活远古织影者，先给远古大门嵌入[[reference/prefabs/atrium-key|远古钥匙]]，夜间再向门附近已拼好的合格骨架献普通暗影心房。中庭的普通通行由[[reference/prefabs/tentacle-passages|巨型触手通道]]和过道障碍另行处理。[嵌入](../../../raw/current/scripts/prefabs/atrium_gate.lua#L177-L209) [献心](../../../raw/current/scripts/prefabs/fossil_mound.lua#L19-L59) [过道围栏](../../../raw/current/scripts/prefabs/atrium_fence.lua#L67-L87)
- 方尖碑可用带 `ancient_reader` 标签的装备解读，壁画按首次检视分配段号。中庭远古雕像是会随梦魇阶段换外观的可检视障碍。找铥矿时可查[[reference/prefabs/thulecite#获取|铥矿的可用来源]]。[方尖碑解读](../../../raw/current/scripts/prefabs/atrium_overgrowth.lua#L14-L29) [壁画段号](../../../raw/current/scripts/prefabs/atrium_rubble.lua#L16-L23) [雕像工厂](../../../raw/current/scripts/prefabs/atrium_statue.lua#L125-L148)

## 远古大门

`atrium_gate` 实显「远古大门」，位于中庭终点房间。门本体有半径 1 的障碍物理，并登记四个寻路阻挡点。主模拟用 `trader` 收钥、用 `pickable` 提供取回交互，再由世界设置计时器处理过载和冷却。[注册](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1494) [译名](../../../raw/current/scripts/languages/chinese_s.po#L341655-L341657) [布置](../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L139-L147) [障碍](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1300-L1310) [寻路](../../../raw/current/scripts/prefabs/atrium_gate.lua#L614-L628) [组件接线](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1371-L1388)

「远古大门」也是熔炉 `lavaarena_portal` 和暴食 `quagmire_portal` 的简中名。查这两处入口分别见 [[reference/prefabs/lavaarena-arena-fixtures#远古大门与场心|熔炉远古大门]] 与 [[reference/prefabs/quagmire-portal-and-keys#注册与构造|暴食远古大门]]。[熔炉译名](../../../raw/current/scripts/languages/chinese_s.po#L347365-L347367) [暴食译名](../../../raw/current/scripts/languages/chinese_s.po#L350870-L350872)

### 通电、取钥与复活

- 可交易时只接受 `atrium_key`，直接交 `vault_key` 会得到专门的拒绝原因。交入的远古钥匙由交易组件删除。通电后门停收物，开启产物为远古钥匙的采集位，广播 `atriumpowered=true`，发出锁梦魇阶段到 `wild` 及暂停地震、猎犬的请求。从门上取钥则恢复交易并发出反向世界事件。[接受与通电](../../../raw/current/scripts/prefabs/atrium_gate.lua#L177-L209) [取钥](../../../raw/current/scripts/prefabs/atrium_gate.lua#L220-L240) [本体接线](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1374-L1388) [交易结算](../../../raw/current/scripts/components/trader.lua#L129-L158)
- 在中庭献普通暗影心房时，要求夜间、正确骨架、管理器未登记现存织影者，并在骨架 8.5 范围内找到可见的待命大门。待命要求门处于可取钥的开机状态且仪式未达 `ACTIVE`。按该路线献心后从骨架生成「远古织影者」，门跟踪到活体后卡住钥匙。骨架拼接和其他献心路径见[[reference/prefabs/fossil-piece|化石碎片]]。[交易和生成](../../../raw/current/scripts/prefabs/fossil_mound.lua#L19-L59) [可见性门槛](../../../raw/current/scripts/simutil.lua#L31-L42) [生成位置](../../../raw/current/scripts/prefabs/fossil_mound.lua#L71-L81) [门状态](../../../raw/current/scripts/prefabs/atrium_gate.lua#L530-L547) [追踪上锁](../../../raw/current/scripts/prefabs/atrium_gate.lua#L475-L485) [敌人译名](../../../raw/current/scripts/languages/chinese_s.po#L352805-L352807)
- 大门供电同时改变[围栏与柱体](#围栏与柱体)的状态，并通知[仪式标记](#仪式标记)更新选取任务。[通电](../../../raw/current/scripts/prefabs/atrium_gate.lua#L202-L209) [取钥断电](../../../raw/current/scripts/prefabs/atrium_gate.lua#L228-L239) [过载断电](../../../raw/current/scripts/prefabs/atrium_gate.lua#L317-L331)

### 过载与冷却

- 门追踪的远古织影者非衰亡死亡且取钥位仍开启时，先排 12 秒延迟，再进入 240 秒不稳定期。不稳定开始才发中庭断电。追踪中的织影者异常移除或被判为衰亡时，只要取钥位仍开启，门就弹出新远古钥匙并复位。空闲且处于开机状态的大门休眠 10 秒仍开机时也走失败退钥，醒来会取消该任务。[排程与失败](../../../raw/current/scripts/prefabs/atrium_gate.lua#L317-L384) [死亡分流](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1434-L1458) [休眠与唤醒](../../../raw/current/scripts/prefabs/atrium_gate.lua#L540-L560) [基准时长](../../../raw/current/scripts/tuning.lua#L3429-L3433) [时间段单位](../../../raw/current/scripts/tuning.lua#L19-L20)
- 不稳定结束触发爆炸，门当场开始冷却并广播 `resetruins`，已有查理战胜标记时还广播 `resetvault`。新远古钥匙在爆炸后第 47 帧才生成并弹出。冷却默认持续 20 个世界日，期间禁止交易和取钥，计时结束重新开交易。读档还原活动阶段和未弹出的钥匙，其中恢复待过载延迟时重新安排完整的 12 秒。遗迹重置的实际消费者见[[reference/prefabs/ancient_altar#随机事件与遗迹重置|伪科学站重置]]，脉冲的光层和警示声见[[reference/prefabs/atrium_gate_activatedfx|远古大门表现]]。[爆炸、返钥与通知](../../../raw/current/scripts/prefabs/atrium_gate.lua#L391-L422) [冷却](../../../raw/current/scripts/prefabs/atrium_gate.lua#L447-L472) [计时分流](../../../raw/current/scripts/prefabs/atrium_gate.lua#L518-L527) [存读档](../../../raw/current/scripts/prefabs/atrium_gate.lua#L563-L612) [调值](../../../raw/current/scripts/worldsettings_overrides.lua#L3331-L3350)
- 不稳定期的周期警示首次等 16.5 秒，之后每 16.5 秒检查一次。初次延时读取的键没有赋值，调度器用周期作为缺省延时。进入不稳定时立即播放的过载声来自另一调用。[首次声与周期任务](../../../raw/current/scripts/prefabs/atrium_gate.lua#L329-L349) [调值键](../../../raw/current/scripts/tuning.lua#L3429-L3433) [周期任务转接](../../../raw/current/scripts/entityscript.lua#L1545-L1547) [首拍缺省](../../../raw/current/scripts/scheduler.lua#L295-L299)

### 钥石与供物

钥石建造交齐后，查理之手按是否已击败查理选择直接嵌入[[reference/prefabs/vault-key#大门嵌石与查理之手|钥石]]或启动嵌石演出。运行时嵌入会取消原冷却。嵌石演出先嵌钥石。大门的取钥位未开启时走双钥分支，另排 109 帧后装入普通远古钥匙并发供电。演出再于单独排定的时点启用[仪式标记](#仪式标记)。进入 `SUMMONED` 后，大门通知[竞技场中心标记](#竞技场中心标记)切房。切房回调生成国王魔杖与[[reference/prefabs/queen-torch|女王火炬]]，尚无查理战胜标记时再生成面具。回调同时销毁钥石，清它的世界进度标记，再把门的仪式状态退回 `ENABLED`。[建造回调](../../../raw/current/scripts/prefabs/charlie_hand.lua#L276-L291) [嵌石](../../../raw/current/scripts/prefabs/atrium_gate.lua#L242-L267) [时点常量](../../../raw/current/scripts/components/charliecutscene.lua#L24-L26) [演出排程](../../../raw/current/scripts/components/charliecutscene.lua#L442-L451) [切房回调](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826) [布景物品](../../../raw/current/scripts/prefabs/atrium_gate.lua#L698-L716) [国王魔杖译名](../../../raw/current/scripts/languages/chinese_s.po#L346980-L346982) [清除钥石](../../../raw/current/scripts/prefabs/atrium_gate.lua#L269-L275)

### 仪式标记

- `atrium_ritual_marking` 是联网地面布景。大门进入 `ENABLED` 或 `ACTIVE` 时检查三个 `ritualmarking1` 至 `ritualmarking3` 追踪位，缺失时才生成，按后柱确定起角、绕门相隔 120° 布置，初始化启用，并于地图填充之外触发 `onbuilt`。标记主模拟用 `savedrotation` 存朝向，`onbuilt` 临时挂 `colourtweener` 播出现效果。[注册与接线](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L150-L190) [着色](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L18-L37) [布置常量](../../../raw/current/scripts/prefabs/atrium_gate.lua#L754-L755) [生成、追踪与监听](../../../raw/current/scripts/prefabs/atrium_gate.lua#L849-L887)
- 标记清醒且启用时每 15 帧尝试选取半径 1.7 内的供物。供物须可见、带 `ritualitem`、无 `INLIMBO`、高度 `y < 0.1` 且未占标记。接有大门时，还要求已嵌钥石、未追踪织影者且待过载计时 `destabilizedelay` 未运行。`FindEntity` 取引擎返回顺序中首个合格实体，标记没有额外的距离或器官种类排序。通电可使空标记立即试选，断电停扫并解除当前物品。选中后绑定供物、抛向标记并停扫，供物脱离后若仍启用则等 1 秒开始复扫。休眠取消轮询，唤醒时仅为空且启用的标记重启。[常量](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L13-L14) [选取与任务](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L39-L97) [断电、通电与休眠](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L107-L148) [搜索实现](../../../raw/current/scripts/simutil.lua#L31-L42)
- 绑定、脱离都向标记自身发 `updateselectedritualitem`，实际监听者是大门。三个位置均有供物且注册名互异时排 0.5 秒后 `ACTIVE`，其间供物变化会取消原排程并重查。若先追踪到活织影者，门会让已绑定的器官退出标记。进入 `ACTIVE` 时先尝试消费供物并排 0.7 秒后 `SUMMONING`，进入 `SUMMONING` 再尝试消费。标记有供物才调用 `Consume` 并停用。另一路 `ms_atriumgate_ritualstatechanged` 由世界的[[reference/components/atriumritualorgantracker|仪式器官账本]]监听，它在门切态后、执行该态处理前收到通知，供物扫描以标记自身条件为准。[收齐与取消](../../../raw/current/scripts/prefabs/atrium_gate.lua#L1461-L1488) [追踪活体时解除](../../../raw/current/scripts/prefabs/atrium_gate.lua#L475-L497) [消费顺序](../../../raw/current/scripts/prefabs/atrium_gate.lua#L829-L860) [标记消费](../../../raw/current/scripts/prefabs/atrium_ritual_marking.lua#L99-L105) [世界通知](../../../raw/current/scripts/prefabs/atrium_gate.lua#L899-L923) [账本接线](../../../raw/current/scripts/components/atriumritualorgantracker.lua#L1-L26)
- 读档先由 `entitytracker` 接回已保存的标记实体，随后大门在 `OnLoadPostPass` 恢复仪式态。若保存时正在嵌石演出，则优先启用仪式。恢复到 `ENABLED` 或 `ACTIVE` 时接回 `marking.gate` 和事件监听，已存在的标记由供电处理进入选取。门读档时优先恢复不稳定或冷却。其余情况下，取钥位可交互或待过载计时仍在时，门会补发供电。标记和[[reference/prefabs/atrium-ritual-organs|枯萎器官]]没有保存彼此的选中关系，供物随扫描重新绑定。[组件先于实体回调](../../../raw/current/scripts/entityscript.lua#L1972-L1984) [追踪复原](../../../raw/current/scripts/components/entitytracker.lua#L44-L63) [嵌石读档](../../../raw/current/scripts/components/charliecutscene.lua#L531-L542) [门恢复顺序](../../../raw/current/scripts/prefabs/atrium_gate.lua#L583-L610) [标记回接](../../../raw/current/scripts/prefabs/atrium_gate.lua#L863-L887) [器官绑定](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L1-L34) [器官装配](../../../raw/current/scripts/prefabs/atrium_ritual_organs.lua#L64-L118)

## 围栏与柱体

中庭迷宫的世界生成任务选取入口、过道和终点的静态布置。`atrium_fence` 可见于中庭入口、过道及终点。终点布局还预放三根 `pillar_atrium`。中庭围栏、中庭柱体、仪式标记和竞技场中心标记均为效果描述名。[迷宫任务](../../../raw/current/scripts/map/tasks/ruins.lua#L226-L230) [布局装配](../../../raw/current/scripts/map/maze_layouts.lua#L168-L178) [入口围栏](../../../raw/current/scripts/map/static_layouts/rooms/atrium_start/atrium_start.lua#L205-L216) [过道围栏](../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/one.lua#L213-L224) [终点围栏](../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L197-L208) [终点三柱](../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L85-L113)

- `ArchiveDoor` 和 `archive_fourblock` 里也有 `pillar_atrium` 的布局记录。现版 Lua 中，`ArchiveDoor` 仅命中标为未使用的定义，`archive_fourblock` 未命中引用。原版档案馆迷宫接入的入口和终点实际布置的是 [[reference/prefabs/archive_props#档案馆柱|档案馆柱]] `archive_pillar`。[旧布局定义](../../../raw/current/scripts/map/layouts.lua#L1199-L1202) [旧布局柱](../../../raw/current/scripts/map/static_layouts/archivedoor.lua#L85) [未接入房间示例](../../../raw/current/scripts/map/static_layouts/rooms/archive_fourblock/one.lua#L81) [档案馆迷宫任务](../../../raw/current/scripts/map/tasks/ruins.lua#L247) [入口柱](../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L81-L92) [终点柱](../../../raw/current/scripts/map/static_layouts/rooms/archive_end/archive_end.lua#L81-L114)

- `atrium_fence` 初始缩下，主模拟约每 0.2 秒检查。围栏已抬起、未锁且有可见玩家距围栏小于 7 时排缩下；已缩下且锁定，或没有可见玩家距围栏小于 8 时排抬起，两种动作各有不足 1 秒的随机延迟。`atriumpowered` 更新锁与抬起态外观，触发当场检查。已排好的缩下动作可先于重新抬起执行，因为通电回调没有直接取消该任务。动画开始时同时切碰撞，抬起碰撞世界、物品、角色和巨物，缩下保留世界与物品。实例保存五种形状中的编号，开闭及锁定随检查和供电重新建立。[注册与初始化](../../../raw/current/scripts/prefabs/atrium_fence.lua#L100-L137) [距离与判定](../../../raw/current/scripts/prefabs/atrium_fence.lua#L7-L9) [距离函数](../../../raw/current/scripts/simutil.lua#L159-L168) [碰撞、排程与供电](../../../raw/current/scripts/prefabs/atrium_fence.lua#L11-L88) [存档](../../../raw/current/scripts/prefabs/atrium_fence.lua#L90-L98)
- `pillar_atrium` 有固定圆柱碰撞（半径 2.35、高 6），`atriumpowered` 只切换动画。`groundhole` 标签供地图的近洞查询，`pillar_atrium` 标签供大门的 [[reference/components/charliecutscene|查理演出组件]]在 50 距离内辨认背柱与两侧柱，用背柱方位算镜头和仪式起角。移动、增删终点柱时须保持这组定位关系。[注册、碰撞和供电](../../../raw/current/scripts/prefabs/atrium_pillar.lua#L6-L38) [障碍碰撞组](../../../raw/current/scripts/standardcomponents.lua#L658-L669) [近洞查询](../../../raw/current/scripts/components/map.lua#L206-L225) [搜索半径](../../../raw/current/scripts/components/charliecutscene.lua#L1-L2) [柱位分类](../../../raw/current/scripts/components/charliecutscene.lua#L100-L126) [镜头与仪式角](../../../raw/current/scripts/components/charliecutscene.lua#L259-L284)

## 竞技场中心标记

- `atriummarker_gate_center` 随中庭终点布局放在大门处。旧洞穴档升级 5.26 时用旧档中最后一座远古大门的坐标补放。它是无网络的主模拟实体，`virtualroomset` 提供 `ATRIUM` 房间组，禁止一般向外传送、不旋转布局、重置时保留物品。新建排静态零延时登记，读档会取消尚未执行的任务并立即登记。`virtualroommanager` 消费其登记和撤销事件，登记时移除该房间组与上下文中同注册名的旧实体。[布局标记](../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L433-L440) [档案补放](../../../raw/current/scripts/savefileupgrades.lua#L1580-L1603) [工厂与注册](../../../raw/current/scripts/prefabs/atrium_markers.lua#L190-L220) [登记与撤销](../../../raw/current/scripts/prefabs/atrium_markers.lua#L18-L30) [读档回调](../../../raw/current/scripts/prefabs/atrium_markers.lua#L155-L170) [挂接与注册名](../../../raw/current/scripts/prefabs/atrium_markers.lua#L251-L258) [管理器监听](../../../raw/current/scripts/components/virtualroommanager.lua#L36-L37) [登记消费者](../../../raw/current/scripts/components/virtualroommanager.lua#L62-L108)
- 大门发送 `ms_charliearena_morphatrium` 时，中心标记尝试启动 `charliearena_teleport` 后切 `boss1`。序列无法启动时（如没有玩家）直接切房，两路都在切房前调用大门所传回调。`boss1` 的新场布置在原点铺 7×7 格发光砖，并生成[[reference/prefabs/charlie_boss|藏影女王试炼]] `charlie_boss_trial`。处于战斗房时，标记每 0.5 秒检查内外边界，对非忙碌且符合判定的场外玩家、越界场内幽灵分别发入场和出场传送。[大门发事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826) [切房接收](../../../raw/current/scripts/prefabs/atrium_markers.lua#L223-L239) [序列回调顺序](../../../raw/current/scripts/components/virtualroomset.lua#L277-L300) [战斗房布置](../../../raw/current/scripts/prefabs/atriumroom_defs.lua#L45-L61) [运行期传送](../../../raw/current/scripts/prefabs/atrium_markers.lua#L82-L152)
- 试炼发 `ms_charliearena_expand` 时，标记把原点周围 9×9 格换成砖地并设 `unstable=true`，内圈边界由此放大。战斗试炼会保存 `_unstable`，读档恢复已扩场时重发该事件。中心标记的载入、回到大厅和房间重置回调均未清自己的 `unstable`。同一标记实例复战时，新场可先铺 7×7 格，但判断内圈时仍沿用扩场边界。[试炼保存与恢复](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L203-L239) [扩场通知](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L992-L1008) [扩场接收](../../../raw/current/scripts/prefabs/atrium_markers.lua#L241-L249) [内圈边界](../../../raw/current/scripts/prefabs/atrium_markers.lua#L39-L45) [标记载入与重置回调](../../../raw/current/scripts/prefabs/atrium_markers.lua#L155-L179)

## 远古方尖碑

`atrium_overgrowth` 实显「远古方尖碑」，是中庭过道可检视的固定障碍，带负理智光环。装备任一带 `ancient_reader` 的物品时，检视动作可显示阅读，并从方尖碑的五段专用台词中取本实例的段号。装备来源见[[reference/prefabs/hats-event#表c-万圣节无面南瓜与面具14-注册|远古面具]]。普通检视走状态回退时也会登记段号，显示角色的普通描述。未分配的实例取方尖碑族循环的下一段，读档恢复已存段号，并用它与该族当前计数的较大值更新进度。[译名](../../../raw/current/scripts/languages/chinese_s.po#L341670-L341672) [过道布置](../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/one.lua#L415-L421) [实体装配](../../../raw/current/scripts/prefabs/atrium_overgrowth.lua#L55-L82) [段号与读写](../../../raw/current/scripts/prefabs/atrium_overgrowth.lua#L11-L43) [检视回退](../../../raw/current/scripts/components/inspectable.lua#L67-L79) [阅读动作](../../../raw/current/scripts/actions.lua#L1219-L1223) [装备标签](../../../raw/current/scripts/prefabs/hats.lua#L2757-L2763) [五段台词](../../../raw/current/scripts/languages/chinese_s.po#L2620-L2642)

`atrium_idol` 是标为弃用的旧档兼容注册。读旧档按存档注册名实例化，兼容工厂复用方尖碑构造，当场把实例名设为 `atrium_overgrowth`。生成入口保留工厂设下的名称，显示和下一次存档均沿这个实例名。[注册与改名](../../../raw/current/scripts/prefabs/atrium_overgrowth.lua#L87-L100) [读档入口](../../../raw/current/scripts/mainfunctions.lua#L464-L474) [名称保留](../../../raw/current/scripts/mainfunctions.lua#L387-L395) [取名](../../../raw/current/scripts/entityscript.lua#L687-L692) [写入存档](../../../raw/current/scripts/entityscript.lua#L248-L252)

## 远古壁画

`atrium_rubble` 实显「远古壁画」，是中庭过道的固定障碍。检视给角色描述的 `LINE_1` 至 `LINE_5`，不要求装备解读物。第一次取状态时递增壁画族自己的循环计数，并把段号保存在本实例。实例初始随机选两种外观之一，读档分别恢复段号和外观。每加载一件已分配段号的壁画就把该族计数推进一格。[注册](../../../raw/current/scripts/prefabs/atrium_rubble.lua#L83) [译名](../../../raw/current/scripts/languages/chinese_s.po#L341690-L341692) [布置](../../../raw/current/scripts/map/static_layouts/rooms/atrium_hallway_two/one.lua#L367-L374) [段号与读写](../../../raw/current/scripts/prefabs/atrium_rubble.lua#L6-L39) [障碍和检视接线](../../../raw/current/scripts/prefabs/atrium_rubble.lua#L53-L78)

## 远古雕像

`atrium_statue` 简中实显「远古雕像」，中庭入口即有布置。工厂留有采掘函数及铥矿战利品表。`workable` 和 `lootdropper` 的挂载位于注释内，本版从中庭雕像无法挖出铥矿或暗影生物。世界状态监听在 `nightmarephase` 为 `wild` 时换夜态后缀，清醒时随机延迟不足 2 秒，休眠或初始化时立即更新。只在非即时更新且后缀确实翻转时播转换效果。[注册](../../../raw/current/scripts/prefabs/atrium_statue.lua#L156-L157) [译名](../../../raw/current/scripts/languages/chinese_s.po#L341695-L341697) [入口布置](../../../raw/current/scripts/map/static_layouts/rooms/atrium_start/atrium_start.lua#L95-L102) [未接线的旧回调和表](../../../raw/current/scripts/prefabs/atrium_statue.lua#L16-L43) [阶段变化](../../../raw/current/scripts/prefabs/atrium_statue.lua#L62-L91) [现行装配](../../../raw/current/scripts/prefabs/atrium_statue.lua#L125-L148)

### 带朝向的远古雕像

`atrium_statue_facing` 共用上述工厂，通过名称覆写同样实显「远古雕像」。它启用双朝向和 `savedrotation`，中庭终点房间的布局为这一注册传入保存角度。[注册](../../../raw/current/scripts/prefabs/atrium_statue.lua#L157) [构造差异](../../../raw/current/scripts/prefabs/atrium_statue.lua#L110-L117) [保存朝向组件](../../../raw/current/scripts/prefabs/atrium_statue.lua#L138-L140) [取名路径](../../../raw/current/scripts/entityscript.lua#L687-L692) [译名](../../../raw/current/scripts/languages/chinese_s.po#L341695-L341697) [布局角度](../../../raw/current/scripts/map/static_layouts/rooms/atrium_end/atrium_end.lua#L173-L181)

## 验证记录

- 已按 Steam build 26474873 静态核对五个注册、显示名、布局、门的交易和状态、仪式消费、文字段号及雕像现行装配。
- 2026-11-28，Steam build 26797476。核对围栏、柱体、中心标记、兼容方尖碑与仪式标记五个注册，核验场景布置、事件消费者、碰撞和存读档回接，复核原有译名。简中译名表的 `STRINGS.NAMES` 中未命中这五个精确注册键，旧方尖碑沿现用注册取名。
- 未穷举竞技场演出、所有重置消费者或世界计时与休眠的并发组合。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
