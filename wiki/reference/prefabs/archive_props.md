---
title: "远古档案馆的月亮雕像、月符石、哨所与华丽基座"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古月亮雕像可采矿，远古月符石可借古代面具读铭文，原版洞穴的远古哨所通电待机且满足接近和库存门槛时放出警戒光球。华丽基座切换电源，封印门及附近柱用于定位回程吊绳，封路标记在世界生成阶段产生岩石。"
aliases: ["archive_moon_statue", "远古月亮雕像", "档案馆月亮雕像挖矿", "archive_rune_statue", "远古月符石", "档案馆石碑", "月符石怎么读", "archive_security_desk", "远古哨所", "哨所不出光球", "archive_security_pulse", "警戒光球", "archive_security_waypoint", "警戒光球怎么引", "archive_switch", "华丽基座", "档案馆怎么通电", "archive_portal", "封印的传送门", "档案馆传送门", "档案馆传送门怎么触发", "宝库大厅放绳", "archive_pillar", "档案馆柱", "rubble1", "rubble2", "档案馆封路标记"]
tags: [prefab, building, energy, loot, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_props.lua", "components/archivemanager.lua", "components/childspawner.lua", "components/playerprox.lua", "components/inspectable.lua", "components/inventory.lua", "components/lootdropper.lua", "components/workable.lua", "components/grottowarmanager.lua", "brains/archive_securitypulsebrain.lua", "prefabs/archive_centipede.lua", "prefabs/vault_key_activator.lua", "prefabs/vault_pillar_guard.lua", "prefabs/hats.lua", "prefabs/cave.lua", "map/static_layouts/rooms/archive_hallway/one.lua", "map/static_layouts/rooms/archive_end/archive_end.lua", "tuning.lua", "actions.lua", "simutil.lua", "languages/chinese_s.po", "components/virtualroommanager.lua", "prefabs/vault_markers.lua", "prefabs/vault_lobby_exit.lua", "prefabs/vault_teleporter.lua", "prefabs/vault_compass.lua", "prefabs/ceiling_rope.lua", "prefabs/rope.lua", "components/teleporter.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "map/static_layouts/rooms/archive_start/archive_start.lua", "prefabs/archive_pillar.lua", "standardcomponents.lua", "entityscript.lua", "mainfunctions.lua", "map/forest_map.lua", "map/bunches.lua", "map/bunch_spawner.lua", "map/caves_retrofit_land.lua", "map/retrofit_savedata.lua", "map/static_layouts/retrofit_moonmush.lua", "prefabs/atrium_gate.lua", "prefabs/ruinsrespawner.lua", "map/maze_layouts.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古档案馆的月亮雕像、月符石、哨所与华丽基座

## 快速判断

- 职责与适用：档案馆走廊布局同时放置远古月亮雕像、远古月符石与远古哨所。雕像是可采的矿点，符石是检查用的铭文设施，哨所是警戒光球的生成点。档案尽头的华丽基座负责供电。[走廊样本](../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/one.lua#L103-L135) · [尽头房间](../../../raw/current/scripts/map/static_layouts/rooms/archive_end/archive_end.lua#L169-L215)
- 优先使用：找采矿掉落看[远古月亮雕像](#远古月亮雕像)，看铭文需什么装备查[远古月符石](#远古月符石)，哨所与光球的不同条件见[远古哨所](#远古哨所)和[警戒光球与巡逻路点](#警戒光球与巡逻路点)。
- 重要副作用：将三颗彩虹宝石交给近邻华丽基座会触发档案馆供电检查，符合条件时也安排暗影战线事件。任一基座取回宝石直接关掉档案馆电源。远古哨所本身由当前世界电源和玩家接近驱动，不接收宝石。[供电检查](../../../raw/current/scripts/prefabs/archive_props.lua#L790-L815) · [取下](../../../raw/current/scripts/prefabs/archive_props.lua#L844-L863) · [哨所门禁](../../../raw/current/scripts/prefabs/archive_props.lua#L265-L292)
- [档案馆传送门怎么触发](#档案馆传送门怎么触发)从封印的传送门定位宝库。大厅裂口可以跳回档案馆，先在裂口系绳才会留下可攀回大厅的绳索。[布置](../../../raw/current/scripts/prefabs/cave.lua#L487-L516) · [裂口和绳](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L126-L152)
- [档案馆柱](#档案馆柱)是静态障碍，封印门旁的两根柱还可用于计算吊绳落点。[档案馆封路标记](#档案馆封路标记)指定新图入口附近的岩石簇。[柱体构造](../../../raw/current/scripts/prefabs/archive_pillar.lua#L42-L71) · [柱位消费者](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L96-L143) · [标记布点](../../../raw/current/scripts/map/forest_map.lua#L760-L790)
- 环绕声源、基座贴片和环境音见 [[reference/prefabs/archive_ambient_sfx|档案馆机关声画]]。

## 注册与构造

| 注册 | 简中实显与用途 | 主要接线 |
|---|---|---|
| `archive_moon_statue` | 远古月亮雕像，可开采 | 共用模型按随机 1–4 选外观，小地图选对应图标。主模拟挂检查、矿工工作量、掉落和 `hauntable`；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进采掘。[构造](../../../raw/current/scripts/prefabs/archive_props.lua#L115-L168) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1188) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341465-L341467) · [作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) · [_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `archive_rune_statue` | 远古月符石，可检查和读取文本 | 碰撞实体和小地图，挂 `ancient_text`，随机外观 1–3。主模拟给 `inspectable` 设置状态与描述回调，有独立读档处理。[构造](../../../raw/current/scripts/prefabs/archive_props.lua#L215-L262) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1189) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341490-L341492) |
| `archive_security_desk` | 远古哨所，放出警戒光球 | 构造初始熄灯和 `idle_leave`。主模拟挂 `childspawner`、逐更动画控制和 `playerprox`。[构造](../../../raw/current/scripts/prefabs/archive_props.lua#L317-L397) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1190) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341495-L341497) |
| `archive_security_pulse`／`archive_security_waypoint` | 警戒光球／巡逻路点，中文为作用描述 | 光球有发光、Brain 和 `power_point` 标签。路点只提供 `archive_waypoint` 定位标签，由布局布置，供 Brain 和供电的路径声效查询。[工厂](../../../raw/current/scripts/prefabs/archive_props.lua#L400-L416) · [光球](../../../raw/current/scripts/prefabs/archive_props.lua#L580-L635) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1191-L1194) · [路点实例](../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/one.lua#L224) |
| `archive_switch` | 华丽基座，接收或归还彩虹宝石 | 插槽本体主模拟挂交易和拾取，另有同名 `archive_switch_base` 大贴片与 `archive_switch_pad` 小贴片，各沿原主页。[工厂](../../../raw/current/scripts/prefabs/archive_props.lua#L908-L970) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1194-L1196) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341500-L341507) |
| `archive_pillar` | 档案馆柱，静态障碍及吊绳定位参照 | 公共构造提供小地图图标、碰撞及同名标签，主模拟挑选并保存外观。[构造](../../../raw/current/scripts/prefabs/archive_pillar.lua#L42-L73) · [注册](../../../raw/current/scripts/prefabs/archive_pillar.lua#L76) |
| `rubble1`／`rubble2` | 档案馆封路标记，分别指向 `rock1`／`cavein_boulder` 簇 | 共用临时工厂。读取配表和放置岩石的工作在世界生成阶段完成。[工厂](../../../raw/current/scripts/prefabs/archive_props.lua#L1170-L1185) · [注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1199-L1200) · [簇定义](../../../raw/current/scripts/map/bunches.lua#L83-L103) |

## 开采、读取与哨所放行

### 远古月亮雕像

矿工动作 `MINE` 消费 `workable`，初始 10 点。剩余工作量低于初值 2/3、1/3 分别切到中、低破损动画。挖完掉 1 铥矿、1 月岩，另判基础概率 5% 的第二个月岩，播岩石材质的小倒塌并移除。雕像保存外观随机号，工厂保留 `workable.savestate=false` 默认值，未挖完的工作进度不会写档。载入时以构造的 10 点余量恢复完整动画，并按保存的随机号恢复图标。[动作](../../../raw/current/scripts/actions.lua#L1768-L1770) · [工作与完成](../../../raw/current/scripts/prefabs/archive_props.lua#L79-L112) · [组件登记](../../../raw/current/scripts/prefabs/archive_props.lua#L149-L166) · [工作量](../../../raw/current/scripts/tuning.lua#L861) · [掉落表](../../../raw/current/scripts/prefabs/archive_props.lua#L60-L65) · [掉落消费者](../../../raw/current/scripts/components/lootdropper.lua#L213-L226) · [组件默认值](../../../raw/current/scripts/components/workable.lua#L27-L35) · [组件存读](../../../raw/current/scripts/components/workable.lua#L106-L121)

### 远古月符石

`inspectable` 在视线条件通过后调用描述函数。普通可用的阅读者装备带 `ancient_reader` 的衣物时，符石返回完整铭文；原版的鞘翅面具、远见者面具和工匠面具由同工厂给装备本体加此标签。未给完整描述时，或检查者是幽灵／哑剧角色时，通用检查回到按 `LINE_n` 查角色台词的分支。威尔逊的第一句普通检查表示自己看不懂。[描述与状态](../../../raw/current/scripts/prefabs/archive_props.lua#L174-L190) · [检查消费](../../../raw/current/scripts/components/inspectable.lua#L53-L84) · [装备扫描](../../../raw/current/scripts/components/inventory.lua#L384-L393) · [面具工厂](../../../raw/current/scripts/prefabs/hats.lua#L2757-L2769) · [三面具接入](../../../raw/current/scripts/prefabs/hats.lua#L7193-L7197) · [译文](../../../raw/current/scripts/languages/chinese_s.po#L2595-L2617) · [普通检查例](../../../raw/current/scripts/languages/chinese_s.po#L8460-L8462)

篇号按本分片工厂共享的计数 1–5 循环，首次请求该实例的状态或译文时分配。重复检查同一石碑仍取其已分配篇号。读档保存已分配的篇号及外观，加载已有石碑时用这些篇号的最大值推进共享计数，因此未读石碑仍可能重复取得某个篇号。[分配与存读](../../../raw/current/scripts/prefabs/archive_props.lua#L171-L211)

### 远古哨所

1. 洞穴主模拟挂有 `archivemanager`，初始断电。哨所每次更新读取电源。断电时进入离场动画、熄灯停循环声；通电且尚有内部库存时可先播显现、开灯并请求生成。由此开灯不等同于已经出光球。[洞穴组件](../../../raw/current/scripts/prefabs/cave.lua#L564-L565) · [初值](../../../raw/current/scripts/components/archivemanager.lua#L19-L23) · [表现状态](../../../raw/current/scripts/prefabs/archive_props.lua#L265-L312)
2. 原版洞穴有电源组件，哨所的生成回调要求通电、正播 `idle`，并有玩家接近标记。默认任意玩家检测要求引擎可见，严格小于 6 单位进入接近态，严格小于 7 单位仍有至少一名合格玩家就保持。它使用默认的不限生死模式，因此可见幽灵也可触发或维持。放在缺电源组件的世界时仅跳过电力和动画门槛，仍需玩家接近。通用 `SpawnChild` 还要有效哨所、库存大于 0、未休眠等条件。[哨所回调](../../../raw/current/scripts/prefabs/archive_props.lua#L265-L270) · [接线](../../../raw/current/scripts/prefabs/archive_props.lua#L369-L395) · [检测](../../../raw/current/scripts/components/playerprox.lua#L44-L59) · [默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L150) · [进距](../../../raw/current/scripts/simutil.lua#L64-L80) · [退距](../../../raw/current/scripts/simutil.lua#L159-L171) · [通用门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)
3. 哨所配置一个普通席位，成功生成扣内部库存并登记子体。普通生成周期值是 30 秒、补员周期值是 120 秒。每帧更新也会主动请求放出。原版有电源组件时，首球可在显现动画进入 `idle` 且其余门禁通过后生成。断电更改哨所表现和生成门禁，已有光球继续由自己的 Brain 驱动。[参数](../../../raw/current/scripts/tuning.lua#L19) · [哨所常量](../../../raw/current/scripts/tuning.lua#L5735-L5740) · [直接请求](../../../raw/current/scripts/prefabs/archive_props.lua#L284-L304) · [库存结算](../../../raw/current/scripts/components/childspawner.lua#L615-L632)

### 警戒光球与巡逻路点

- 每 0.25 秒检查注能和跟随。优先对 0.2 单位内带 `security_powerpoint` 且无排除标签的首个合格目标发 `possess`，有生命组件的目标须达自己的 `MED_THRESHOLD_DOWN` 或默认满血阈值。目标监听决定实际结果。未激活的蜈蚣壳可消耗光球并原地新建[[reference/prefabs/archive_centipede#光球附身活体与死壳|远古哨兵蜈蚣]]、进 `spawn` 状态，宝库的钥匙充能子体可消耗它并把结算交给父台，宝库室外的仿制休眠柱卫也可经此激活。远距寻路使用另一判断，已跟随玩家的光球在 Brain 远搜时跳过有生命组件的目标。[近距发事件](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L427) · [服务端检查](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L533) · [周期](../../../raw/current/scripts/prefabs/archive_props.lua#L611-L632) · [Brain 找点](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L118-L138) · [蜈蚣](../../../raw/current/scripts/prefabs/archive_centipede.lua#L408-L420) · [钥匙台](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L33-L51) · [柱卫充能](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L705-L727)
- 没有立即注能目标且光球清醒时，已有领队需仍手持 `vault_compass`。未保持有效领队时扫描 9 单位内的活玩家，需手正在装备该罗盘且有领队组件。最多新收 4 个，已有该光球的领队可继续保持它。成功跟随关巡逻、关闭持久化，并将它从原哨所的在外名单解绑；玩家失去资格时也不恢复巡逻。[领取条件与上限](../../../raw/current/scripts/prefabs/archive_props.lua#L429-L446) · [上限常量](../../../raw/current/scripts/tuning.lua#L9578) · [跟随与退回](../../../raw/current/scripts/prefabs/archive_props.lua#L476-L532) · [原座补员](../../../raw/current/scripts/components/childspawner.lua#L739-L750)
- Brain 按注能点、队形、巡逻、返座的顺序选行为。仍能巡逻时按 34 单位路点网络移动，要求两点中点为可见地块，多路可选时避开前一跳。返座先取 10 单位内查询返回的首个可见 `security_desk`，再检查该哨所有子体组件、内部库存为零且未死亡。首座不合格时，本次返座选择到此结束，即使范围里还有一座空哨所。执行 `GOHOME` 前 `startaction` 复查目标组件和库存，再取得归属、执行动作。组件接回后移除子体并恢复内部库存。上述行为都用不上时进入游荡与随机 12–16 秒等待的分支，等待结束后尝试退场，睡眠态直接移除。[巡逻](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L5-L72) · [首座查找](../../../raw/current/scripts/simutil.lua#L31-L41) · [返座筛选](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L104-L114) · [行为与退场计时](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L141-L179) · [动作复查与退场](../../../raw/current/scripts/prefabs/archive_props.lua#L549-L577) · [接回](../../../raw/current/scripts/components/childspawner.lua#L667-L709)

## 华丽基座的供电与取回

- 插槽只收 `opalpreciousgem`，即 [[reference/prefabs/gems|彩虹宝石]]。收下后禁交易、启用取回并标记有宝石。睡眠时立即检查，清醒时等插入动画完成后检查。以当前基座为中心 6 单位内查询同时带 `gemsocket`、`archive_switch` 且 `gem` 为真的实体，有档案管理组件且数目至少 3 才开电、播路径声、更新 10 单位内灯具。未开始战线且当前基座未排任务时，另排 7 秒后的 `ms_archivesbreached`。世界战线管理器首次收到它会布置战线、请求狂野噩梦阶段，实际出动还看其跟踪的区域玩家。[收物门禁](../../../raw/current/scripts/prefabs/archive_props.lua#L683-L689) · [安排战线事件](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L698) · [监听与结算](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L291) · [接线](../../../raw/current/scripts/components/grottowarmanager.lua#L343-L347) · [检查与插入](../../../raw/current/scripts/prefabs/archive_props.lua#L790-L842) · [动画结束](../../../raw/current/scripts/prefabs/archive_props.lua#L937-L958)
- 电源组件只在状态变化时更新 `ARCHIVES_ENERGIZED` 和推送 `arhivepoweron/off`，事件名按源码拼写。取走一颗立即清除该基座的满标记并请求关电。已经排下的 7 秒战线任务仍可在断电时发送事件，它发送前没有重新检查电源。电源由基座读档时按拾取组件的可交互状态重做插入或取走，另可处理布局的 `spawnopal` 字段。若基座保存时还有 `shadowwartask` 引用，只写 `startwar=true`。载入这一标记会再次调用排任务函数。若战线尚未开始且基座没有任务，新排完整的 7 秒，存档未记录余量。[电源事件](../../../raw/current/scripts/components/archivemanager.lua#L34-L48) · [取回](../../../raw/current/scripts/prefabs/archive_props.lua#L844-L863) · [任务回调](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L698) · [保存与恢复](../../../raw/current/scripts/prefabs/archive_props.lua#L880-L900) · [组件存档边界](../../../raw/current/scripts/components/archivemanager.lua#L65-L66) · [带初始宝石基座](../../../raw/current/scripts/map/static_layouts/rooms/archive_end/archive_end.lua#L169-L179)

[[reference/prefabs/archive-orchestrina#放箱与踩座|远古小合奏机的放箱与踩座]]使用同一份供电状态。主机和乐师座各自定时读取电力。

## 档案馆传送门怎么触发

`archive_portal` 实显「封印的传送门」，放在档案馆起始房并作为宝库大厅的 `LOBBYVAULT` 标记登记，管理器按标记组接收。档案馆缺电时，检查状态可为 `POWEROFF`。门的本体只有检查与标记接线，通电变化无打开门或令角色进入大厅的回调。[译名](../../../raw/current/scripts/languages/chinese_s.po#L341475-L341477) · [工厂注册](../../../raw/current/scripts/prefabs/archive_props.lua#L1197) · [房间放置](../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L103) · [检查状态](../../../raw/current/scripts/prefabs/archive_props.lua#L1086-L1090) · [门的组件与登记](../../../raw/current/scripts/prefabs/archive_props.lua#L1126-L1142) · [供电事件](../../../raw/current/scripts/components/archivemanager.lua#L34-L48) · [标记接收](../../../raw/current/scripts/components/virtualroommanager.lua#L62-L95)

1. 洞穴的宝库布局以登记的封印门地皮为锚，依次尝试放大厅和宝库，缺门、缺布局或任一放置失败都会让此函数返回失败。手持路标导航仪可以找门标记，接近时显示定位成功。[布局工作](../../../raw/current/scripts/prefabs/cave.lua#L487-L516) · [定位](../../../raw/current/scripts/prefabs/vault_compass.lua#L61-L79) · [[reference/prefabs/vault_compass_visual|导航仪指针]]
2. 标记校验同时找到大厅裂口 `vault_lobby_exit` 与封印门，令裂口指向封印门并启用裂口的传送组件。人在大厅时可对裂口发起跳入 `JUMPIN`，动作提交重查传送有效，跳入状态才实际调用 `Activate`。成功会以封印门坐标为基准寻找落点，档案馆门侧的到达表现由裂口自己的传送组件处理。[标记校验与配对](../../../raw/current/scripts/prefabs/vault_markers.lua#L321-L377) · [裂口启用](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L56-L70) · [自管到达状态](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L379-L387) · [跳入提交](../../../raw/current/scripts/actions.lua#L2983-L2995) · [动作生效](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15834-L15849) · [自管与传送](../../../raw/current/scripts/components/teleporter.lua#L96-L124) · [落点选择](../../../raw/current/scripts/components/teleporter.lua#L174-L234)
3. 想从门旁回大厅，可先在大厅下坐骑，用未使用中的绳子对带 `canrope` 的裂口执行系绳。裂口未系绳且有目标才生成 `ceiling_rope`，把它摆到档案馆门旁并将目标指回裂口，然后扣一份绳子。再到档案馆门旁攀爬吊绳，`CLIMB` 会重验传送有效，攀爬过程调用 `Activate` 才真正传送。此前看见封印门只是找到位置，正向可攀入口来自这一根绳。[系绳动词与目标](../../../raw/current/scripts/prefabs/rope.lua#L10-L31) · [动作候选](../../../raw/current/scripts/componentactions.lua#L1909-L1923) · [系绳提交](../../../raw/current/scripts/actions.lua#L3352-L3364) · [生成与扣料](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L114-L152) · [扣绳](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L176-L186) · [吊绳启用](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L21-L36) · [攀爬提交](../../../raw/current/scripts/actions.lua#L6996-L7008) · [攀爬生效](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16062-L16078)

大厅内通往宝库内层的 `IN` 路标只在宝库当前房号为 1 时按档案馆供电启用。首次从档案馆抵达大厅的途径尚未确认。[供电判定](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L428-L447) · [[reference/prefabs/vault-teleporter#供电门禁|圣殿路标的供电门禁]]。

## 档案馆柱

- **放置与碰撞。** 新图的档案馆起始房把两根 `archive_pillar` 布置在封印门旁，尽头房也有这一注册。档案馆旧图补建成功时也放置起始房和尽头房。公共工厂带 `blocker` 和 `archive_pillar` 标签、小地图图标 `pillar_archive.png`，共用障碍 helper 的静态分组和物品／角色／巨物碰撞掩码；调用 helper 后把形状改为半径 1.8、高 6 的圆柱。两种外观沿用此体积，工厂没有检查或采掘组件。[新图选择](../../../raw/current/scripts/map/forest_map.lua#L723-L739) · [布局映射](../../../raw/current/scripts/map/maze_layouts.lua#L180-L184) · [起始房两柱与门](../../../raw/current/scripts/map/static_layouts/rooms/archive_start/archive_start.lua#L78-L110) · [尽头房](../../../raw/current/scripts/map/static_layouts/rooms/archive_end/archive_end.lua#L81-L121) · [旧档放置](../../../raw/current/scripts/map/caves_retrofit_land.lua#L116-L133) · [障碍 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669) · [柱体构造](../../../raw/current/scripts/prefabs/archive_pillar.lua#L42-L76)
- **完好与破损。** 构造先播完好模型的 `idle`，主模拟再以 20% 概率切到破损 bank/build。它保存 `broken`，读档时以该字段重新调用外观函数。保存为 `true` 会设置破损资源；保存为 `false` 只清标志，若重建时已随机选中破损资源，当前读档回调不会把 bank/build 切回完好。旧记录缺此字段时沿用构造抽样。工厂里 `atriumpowered` 的监听行处于注释，档案馆电源变化和中庭发给世界的 `resetruins` 均未接到柱体。遗迹刷新器另有自己的重置监听。[外观选择与保存](../../../raw/current/scripts/prefabs/archive_pillar.lua#L8-L40) · [构造时抽样](../../../raw/current/scripts/prefabs/archive_pillar.lua#L55-L73) · [先构造再读状态](../../../raw/current/scripts/mainfunctions.lua#L464-L474) · [读档入口](../../../raw/current/scripts/mainfunctions.lua#L494-L503) · [档案馆供电事件](../../../raw/current/scripts/components/archivemanager.lua#L34-L48) · [遗迹重置事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L412-L417) · [刷新器监听](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L62-L75)
- **吊绳落点。** 大厅裂口已有传送目标且尚未系绳时，`AddRope` 以目标封印门为中心查 15 单位内带 `archive_pillar` 标签的实体。查询结果恰为两个时，按背离两柱的合成方向将绳摆至门外 5 单位。其它数量先以半径 5 和 8 次为参数请求可走偏移，失败回落为 `Vector3(1, 0, 0)`。绳不单独持久化。裂口读档会用 `hasrope` 尝试重建绳；目标尚未配好时，等大厅标记校验配对后再调 `AddRope`，沿用同一柱位查询。系绳与攀爬动作见 [[reference/prefabs/vault-decon-and-exit#跳回档案馆与系绳返回|大厅裂口的返回路线]]。[柱位和回退](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L96-L124) · [创建和偏移](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L126-L152) · [裂口存读档](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L263-L286) · [配对后重试](../../../raw/current/scripts/prefabs/vault_markers.lua#L364-L377)

## 档案馆封路标记

新图档案馆迷宫有多于两个格子时，生成器在迷宫入口的泥土连接路附近，为 `rubble1` 和 `rubble2` 各追加一条同坐标的世界实体记录。簇生成器按记录名查 `Bunches`，把实际产物写回世界实体表。[泥土路与标记](../../../raw/current/scripts/map/forest_map.lua#L741-L790) · [地图后处理调用](../../../raw/current/scripts/map/forest_map.lua#L931-L934) · [查表与循环](../../../raw/current/scripts/map/bunch_spawner.lua#L150-L183) · [产物写回](../../../raw/current/scripts/map/bunch_spawner.lua#L12-L28)

| 标记 | 实际产物 | 配置与放行 |
|---|---|---|
| `rubble1` | [[reference/prefabs/world-rocks|岩石]] `rock1` | 尝试 1000 次，抽样最大半径 25，泥土地块，批内间距重抽阈值 3。[簇参数](../../../raw/current/scripts/map/bunches.lua#L83-L92) |
| `rubble2` | [[reference/prefabs/cavein_boulder|岩石]] `cavein_boulder` | 尝试 500 次，抽样最大半径 25，泥土地块，批内间距重抽阈值 2。[簇参数](../../../raw/current/scripts/map/bunches.lua#L94-L103) |

每次放置最多抽样 20 个点来避开批内已记录的产物，最后一抽仍受地块和阻挡判断。尝试次数不保证实际数量，间距阈值也不保证最后一抽满足。运行时实例化标记时，共用工厂只建 Transform，主模拟设为不持久化，并在零延迟任务中移除。旧图的 `retrofit_acientarchives` 路径找到空地后直接从 `retrofit_moonmush` 布局写入真实岩石。档案馆柱和两种标记的中文称呼用于描述，三项的精确 `STRINGS.NAMES` 键在简中表无条目。[取点和放置](../../../raw/current/scripts/map/bunch_spawner.lua#L107-L148) · [标记移除](../../../raw/current/scripts/prefabs/archive_props.lua#L1170-L1185) · [旧档标记](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L205) · [补建入口](../../../raw/current/scripts/map/caves_retrofit_land.lua#L116-L147) · [补建中的岩石与巨砾](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L2876-L2895) · [简中译文表](../../../raw/current/scripts/languages/chinese_s.po)

## 关联机制导航

| 入口 | 关系 |
|---|---|
| [[reference/prefabs/hats-event|万圣节面具]] | 三顶古代面具提供符石阅读检查所读的装备标签。 |
| [[reference/prefabs/utility-and-throwables|路标导航仪]] | 手持 `vault_compass` 是光球更换或保留领队的门禁。 |
| [[reference/prefabs/archive-lockbox|知识饮水机与蒸馏知识]] | 饮水机参考同一档案馆电源，另有自身的供电例外。 |
| [[reference/prefabs/archive_ambient_sfx|档案馆机关声画]] · [[reference/prefabs/collapse_big|倒塌特效]] | 基座贴片、环绕声源、环境音和雕像矿碎的效果注册沿各自原页。 |

## 验证记录

- Steam build `26797476` 核对档案馆柱、吊绳位置及读档接续、两种封路标记的生成与清理。原有设施、供电和传送引用的 Lua 文件及本页采用的简中条目与 `26474873` 相同。
- 首次抵达大厅的其他路径、全地图房型投放概率、完整暗影战线、蜈蚣战斗、宝库后续机制和声画素材未核验。
- 未运行游戏。两柱齐备时的吊绳表现、柱体破损显示及封路覆盖均未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
