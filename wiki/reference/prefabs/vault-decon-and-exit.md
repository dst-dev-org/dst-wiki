---
title: "内殿屏障、圣殿净化器与宝库裂口"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "净化房主杠杆依次封门、喷雾、换侧放行，两侧复位杠杆分别请求各自的开门状态。大厅裂口通往档案馆封印门并可系绳，钥石试炼裂口在锻台显形后开启，通往远古小合奏机。"
aliases: ["vault_decon_door", "vault_decon_door_collision", "内殿屏障", "vault_decon_mister", "圣殿净化器", "vault_decon_switch", "vault_decon_switch_reset", "vault_decon_switch_reset2", "净化房杠杆", "vault_lobby_exit", "vault_key_exit", "ceiling_rope", "裂口", "宝库大厅裂口", "钥石试炼裂口", "大厅回程吊绳", "宝库净化房怎么过", "圣殿净化器有什么用", "宝库大厅怎么回档案馆", "宝库大厅裂口怎么系绳", "锻台出现后怎么离开宝库"]
tags: [prefab, building, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_decon_door.lua", "prefabs/vault_decon_mister.lua", "prefabs/vault_decon_switch.lua", "prefabs/vault_sanity_adjuster.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_lobby_exit.lua", "prefabs/vault_key_trial.lua", "prefabs/vault_markers.lua", "prefabs/ceiling_rope.lua", "prefabs/archive_props.lua", "prefabs/archive_orchestrina_main.lua", "prefabs/rope.lua", "prefabs/player_classified.lua", "map/static_layouts/vault_lobby.lua", "map/static_layouts/rooms/archive_keyroom/keyroom_1.lua", "components/activatable.lua", "components/entitytracker.lua", "components/playercontroller.lua", "components/teleporter.lua", "components/virtualroomset.lua", "components/wisecracker.lua", "stategraphs/SGshadowcreature.lua", "stategraphs/SGoceanshadowcreature.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilsonghost.lua", "componentactions.lua", "actions.lua", "physics.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 内殿屏障、圣殿净化器与宝库裂口

## 快速判断

- 净化房拉杆先令两边屏障都合上，约 1.5 秒后启雾。雾停后再换到另一侧放行。角色通行由屏障的父级碰撞体决定。
- 圣殿净化器每半秒处理一次范围内合格目标，玩家有独立台词事件，响应消散事件的影怪会消失。
- 大厅裂口配对封印的传送门后可跳回档案馆。要保留从档案馆回来的通道，先在大厅对裂口用绳子，档案馆门边才有可攀的绳子。
- 钥石试炼房中的裂口随锻台显形而开启，跳入后落到档案馆的远古小合奏机附近。

## 内殿屏障

`vault_decon_door` 实显「内殿屏障」，是会随开合变化的显示和检查子段。子段不单独保存。[注册](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L273)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354015-L354017)、[子段状态与保存](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L62-L78)

### 碰撞主体

净化房 `decon1` 布置两个 `vault_decon_door_collision`。此注册没有独立简中名，创建横向碰撞网格及六个 `vault_decon_door` 子段。障壁收起后仍碰撞世界和物品，竖起时还碰撞角色与巨型生物。正常启闭由外向内播放三对子段，约 0.4 秒后才切碰撞。即时模式则同次更新子段与碰撞。[同厂注册](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L273-L274)、[碰撞](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L107-L127)、[升起](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L135-L172)、[收起](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L180-L217)、[组装](../../../raw/current/scripts/prefabs/vault_decon_door.lua#L219-L268)、[房间布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1148-L1168)

### 拉杆与两侧放行

`decon1` 从 `lore3` 与 `key1` 两侧接入。以房间中心为原点，`door1` 装在 `z = -2 * TILE_SCALE` 侧，`door2` 在 `z = +2 * TILE_SCALE` 侧。三种杠杆都用 `vault_switch` 动画与小地图图标，以 `abysspillar_trial` 为名称覆盖，实显「杠杆」，动作是「拉动」。主模拟挂 `inspectable`、站立式 `activatable` 和 `entitytracker`。[房间连接](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1288-L1302) · [屏障和拉杆布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1147-L1176) · [主杆工厂](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L186-L223) · [显示名](../../../raw/current/scripts/languages/chinese_s.po#L341209-L341212) · [动作名](../../../raw/current/scripts/languages/chinese_s.po#L109-L112)

| 注册 | 布置与作用 | 触发与证据 |
|---|---|---|
| `vault_decon_switch` | 房间内侧的主杠杆，追踪两道屏障、四台净化器和中心理智调节器。 | `OnActivate` 播动作和声音，立即切换目标状态。[接线](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1159-L1168) · [拉动入口](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L88-L107) · [注册](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L360) |
| `vault_decon_switch_reset` | `door1` 外侧的复位杠杆，追踪主杠杆。 | 拉动后等自身 `animqueueover`，恢复本杆可用，再请求主杆进入 `INACTIVE`，放行 `door1`。[回调与工厂](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L240-L294) · [注册](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L361) |
| `vault_decon_switch_reset2` | `door2` 外侧的复位杠杆，追踪主杠杆。 | 同样等待自身动画队列结束，恢复本杆可用，再请求主杆进入 `ACTIVE`，放行 `door2`。[回调与工厂](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L301-L355) · [注册](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L362) |

1. **初始化。** 主杆默认 `INACTIVE`。布局布置完毕后直接调用 `SetDoorStates(true)`，放行 `door1`、封住 `door2`，关闭中心理智光环。`ACTIVE` 放行 `door2`、封住 `door1`，并保留中心正光环。[布局初始化](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1198) · [两套门态](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L16-L46) · [默认状态](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L223-L233)
2. **执行一次切换。** 主杆在动作提交时由 `activatable` 暂时锁住。普通 `SetState` 先写目标状态并请求升起两屏障，等待 1.5 秒后启动四台净化器和中心正光环。4 秒后停雾，再等 0.75 秒提交最终门态并恢复主杆的动作许可。最终门态若为 `INACTIVE`，此时才关中心光环。屏障动画仍有自己的碰撞延时。[提交与锁定](../../../raw/current/scripts/actions.lua#L3096-L3106) · [组件许可](../../../raw/current/scripts/components/activatable.lua#L48-L69) · [时序和最终状态](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L11-L46) · [启停雾](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L48-L85) · [切目标门态](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L105-L163)
3. **复位杆在外侧独立可拉。** 它的回调直接调用主杆的 `SetState`。目标状态若已经相同，原任务继续。目标状态若相反，会取消主杆当前阶段的定时任务，再排新的 1.5 秒启雾等待。若旧雾已在喷，切目标时仅重排主杆任务，净化器的扫描会在下次 `StartMisting` 重新排程。[复位提交](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L240-L257) · [另一侧复位](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L301-L318) · [任务改排](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L105-L163) · [净化器扫描](../../../raw/current/scripts/prefabs/vault_decon_mister.lua#L31-L43)
4. **离房再进入或读档。** 换房时虚拟房间卸载并保存当时的实体，返回时按记录重建。主杆记下已经选定的目标状态，实体跟踪器在读档后重新连接各引用，主杆的 `OnLoadPostPass` 再直接提交最终门态和理智光环，喷雾从下一次拉动重新开始。[换房保存与恢复](../../../raw/current/scripts/components/virtualroomset.lua#L669-L713) · [重建与后处理](../../../raw/current/scripts/components/virtualroomset.lua#L1183-L1195) · [引用恢复](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [主杆存读](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L170-L184)

整套宝库若被标记重置，常规处理等房间集无人后清空房间记录，下次进入从头布置，净化房因而恢复布局默认门态。复位杠杆操作是在当前房间内请求改变主杆目标状态。[宝库重置接线](../../../raw/current/scripts/prefabs/vault_markers.lua#L291-L304) · [清空房间记录](../../../raw/current/scripts/components/virtualroomset.lua#L886-L907) · [无记录时新建布置](../../../raw/current/scripts/components/virtualroomset.lua#L1151-L1166)

光环的布点、范围和同名来源去重见 [[reference/prefabs/vault-room-controls#理智光环的布点与结算|宝库理智光环]]。

## 圣殿净化器

`vault_decon_mister` 实显「圣殿净化器」，净化房中四角各一台。启雾把首轮随机延到 0 至不足 0.5 秒，再每 0.5 秒扫半径 5.1。目标须有效并带 `_combat`、`locomotor`，还须带 `player` 或 `shadowcreature`。其中 `isplayer` 为真的实体收到 `got_decon_misted`，由台词组件处理。另一分支发 `dispelsanityshadowcreature`，陆地和海上的对应影怪状态图收到后进入消散。房间的理智光环来自拉杆控制的独立调节器 `vault_sanity_adjuster`。[注册](../../../raw/current/scripts/prefabs/vault_decon_mister.lua#L228)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354020-L354022)、[四台位置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1136-L1145)、[搜索与启雾](../../../raw/current/scripts/prefabs/vault_decon_mister.lua#L9-L45)、[玩家台词](../../../raw/current/scripts/components/wisecracker.lua#L458-L471)、[陆地影怪](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L28-L34)、[海上影怪](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L36-L42)、[理智调节](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L5-L22)、[理智调节器注册](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L87)、[拉杆切换与启雾](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L21-L44)、[启雾时的理智](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L77-L85)

停雾时立即取消扫描和续播启雾循环的动画监听，停止循环音，播放关闭音效，并移除仍有效的父挂粒子实体。若正在播启雾或喷雾循环动画，就把关闭动作和闭态动画排在后面。其余动画状态直接切到闭态。雾粒子的工厂与客户端表现见 [[reference/prefabs/vault_compass_visual|圣殿设施的跟随表现]]。[停雾](../../../raw/current/scripts/prefabs/vault_decon_mister.lua#L47-L67)

## 大厅裂口

`vault_lobby_exit` 的实显是「裂口」。大厅布景放置它，登记为大厅标记。标记校验把它指向档案馆的封印传送门并启用传送，目标被移除会清空目标并关闭。试炼裂口 `vault_key_exit` 与它同厂，使用另一组标记，只有大厅变体带系绳入口。档案馆的门在这条链里负责位置标记与回程落点，首次如何从档案馆进入大厅仍未确认。大厅通向宝库内层的路标见 [[reference/prefabs/vault-teleporter#供电门禁|圣殿路标供电门禁]]。[大厅静态布置](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L232-L239)、[大厅注册与变体](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L407-L422)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354045-L354047)、[标记配对](../../../raw/current/scripts/prefabs/vault_markers.lua#L321-L344)、[有效和失效回调](../../../raw/current/scripts/prefabs/vault_markers.lua#L351-L377)、[目标启停](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L56-L70)、[系绳标签](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L350-L359)、[移除目标回调](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L379-L392)、[档案馆门接线](../../../raw/current/scripts/prefabs/archive_props.lua#L1133-L1142)

### 跳回档案馆与系绳返回

1. **从大厅出去。** 对已配对的裂口选「跳入」。提交时重查传送组件，动画结束再尝试传送。以封印门坐标为中心按配置 3 搜索落点，必要时缩小半径或回用目标坐标。成功后由源裂口管理到达状态。[动作候选](../../../raw/current/scripts/componentactions.lua#L887-L897)、[跳入提交](../../../raw/current/scripts/actions.lua#L2983-L2995)、[跳入完成](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15816-L15850)、[传送接管](../../../raw/current/scripts/components/teleporter.lua#L96-L124)、[落点](../../../raw/current/scripts/components/teleporter.lua#L174-L213)、[跌落状态配置](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L379-L387)、[跳入简中](../../../raw/current/scripts/languages/chinese_s.po#L1190-L1192)
2. **开通返回的绳。** 下坐骑，用未占用的[[reference/prefabs/basic-refined-materials|绳子]]对带 `canrope` 的裂口选「绑牢」。裂口已有绳或没有目标时绑定失败，成功才生成 `ceiling_rope`、指回大厅裂口并消耗一份绳。档案馆一侧的生成位置与回退见 [[reference/prefabs/archive_props#档案馆柱|档案馆柱的吊绳落点]]。[候选与骑乘限制](../../../raw/current/scripts/componentactions.lua#L1909-L1923) · [系绳接口](../../../raw/current/scripts/prefabs/rope.lua#L10-L31) · [系绳提交](../../../raw/current/scripts/actions.lua#L3352-L3364) · [实际生成](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L126-L152) · [消耗](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L176-L186) · [绑牢简中](../../../raw/current/scripts/languages/chinese_s.po#L2430-L2432)
3. **从档案馆攀回去。** 吊绳有 `climbable`，传送组件可用时给它加 `teleporter`，两个标签齐全才提供「向上爬」。动作提交再次验证组件是否可传送。普通玩家在攀爬动画结束时调用 `Activate`，幽灵在进入 `climb` 状态时调用。普通攀爬提交时已不可用会回闲置，动画后激活失败会走 `jumpout`。激活成功以大厅裂口坐标为目的地，由 `offset = 0` 的吊绳自己管理到达流程。[动作候选](../../../raw/current/scripts/componentactions.lua#L887-L896) · [启用标签](../../../raw/current/scripts/components/teleporter.lua#L1-L44) · [提交](../../../raw/current/scripts/actions.lua#L6996-L7008) · [普通状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16043-L16080) · [幽灵状态](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L520-L541) · [激活与自管到达](../../../raw/current/scripts/components/teleporter.lua#L96-L124) · [坐标和偏移](../../../raw/current/scripts/components/teleporter.lua#L174-L191) · [向上爬简中](../../../raw/current/scripts/languages/chinese_s.po#L580-L582)

档案馆一侧的门和供电见 [[reference/prefabs/archive_props#档案馆传送门怎么触发|档案馆传送门怎么触发]]。

### 回程吊绳的构造与恢复

| 注册 | 工厂与接线 | 角色 |
|---|---|---|
| `ceiling_rope` | 公共构造加 Transform、AnimState、SoundEmitter、Network，以 `exitrope` bank 和 `cave_exit_rope` build 循环播放 `idle_loop`，带 `climbable`。主模拟才加 `inspectable` 和 `teleporter`；后者初始禁用。 | 简中实显「绳子」。大厅通过 `AddRope` 创建并指定裂口为目标。指定后启用传送并监听目标移除，目标消失时清空目标、禁用传送并播放 `up`。[构造与注册](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L49-L89) · [目标设置](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L21-L36) · [使用方](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L126-L152) · [吊绳简中](../../../raw/current/scripts/languages/chinese_s.po#L343510-L343512) |

- **旅行动画与声音。** 普通玩家的攀爬状态向绳发送 `starttravelsound`，吊绳播放入口声并给玩家发 `wormholetravel`。`player_classified` 将类型写入同步事件，客户端有 HUD 时播放 `VAULTLOBBYEXIT` 对应的本地旅行音。出声时机和传送激活分别由不同回调控制。[状态图发声](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16024-L16038) · [吊绳收发](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L5-L18) · [监听](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L69-L84) · [事件桥接](../../../raw/current/scripts/prefabs/player_classified.lua#L156-L158) · [客户端消费](../../../raw/current/scripts/prefabs/player_classified.lua#L1034-L1045) · [监听接线](../../../raw/current/scripts/prefabs/player_classified.lua#L1190) · [脏事件接线](../../../raw/current/scripts/prefabs/player_classified.lua#L1262)
- **保存与移除。** 大厅设置吊绳不单独保存，只在裂口存 `hasrope`。读档有该标志时尝试 `AddRope`；目标未配好则留下 `hadrope_fromload`，待标记校验配对后重试，无需再次扣绳。裂口收到绳移除事件会清状态；主动解除调用 `ScheduleForDelete` 时，休眠的绳立即移除，清醒的绳播 `up` 后移除。[创建与移除](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L138-L173) · [移除回调](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L394-L397) · [绳的清理](../../../raw/current/scripts/prefabs/ceiling_rope.lua#L38-L47) · [裂口存读](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L263-L285) · [延后恢复](../../../raw/current/scripts/prefabs/vault_markers.lua#L364-L377)

## 钥石试炼裂口

`vault_key_exit` 以 `MakeChasm("vault_key_exit", false)` 注册，实显「裂口」。同厂复用大厅裂口的地面动画、地图标记、障碍物碰撞和 `teleporter`，此变体另建灯和 `camerafocus` 同步值。主模拟把实体登记在 `VAULT` 的 `MARKER` 集合，`canrope` 为假的变体不提供系绳标签、同步值或绳梯外观。[注册与名称](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L418-L422) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L354034-L354037) · [公共构造及光照](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L295-L359) · [主模拟传送与标记](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L379-L413)

- **初始裂缝。** `key1` 布局初始化试炼，试炼在中心 `z + 4.75 * TILE_SCALE` 放置出口并调用 `SetCracks`，用 `exit` 追踪引用并回填 `exit.trial`。裂缝播放 `idle_crack`，带 `NOCLICK`，关闭碰撞、灯和传送。标记校验独立配对档案馆的[[reference/prefabs/archive-orchestrina|远古小合奏机]]。配对可预先启用传送组件，但 `NOCLICK` 仍挡住常规玩家选取，目标缺失时有效传送也不成立。[布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213) · [试炼回填](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L268-L281) · [位置与起态](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L334-L336) · [裂缝态](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L244-L261) · [标记配对](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L227) · [目标启停](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L56-L70) · [控制器拾取过滤](../../../raw/current/scripts/components/playercontroller.lua#L2090-L2115) · [可传送条件](../../../raw/current/scripts/components/teleporter.lua#L39-L45)
- **实际显形。** 试炼确认中央托盘当前开板是 `vault_refiner_pedestal` 且找到出口，才调用 `Open`。现场先延时 1 秒，亮灯、启碰撞并播放 `open`，抛开半径 1.8 内符合条件的物品。等 `animover` 才清掉 `NOCLICK`、改播 `idle`、启用传送。宝库内的镜头聚焦用同步值控制，柱卫仍有战斗目标时抑制聚焦。触发事件和锻台条件见 [[reference/prefabs/vault-key-trial#锻台之后的裂口|锻台之后的裂口]]。[试炼门槛](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L43-L51) · [显形时序](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L188-L241) · [抛物条件](../../../raw/current/scripts/physics.lua#L222-L233) · [镜头同步](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L10-L37) · [柱卫条件](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L416-L422)
- **跳入与读回。** 普通玩家在跳入动画结束时调用 `Activate`，由档案馆钥匙房所布置的远古小合奏机接收，使用其落点偏移配置 3 和 `abyss_drop` 到达态。出口保存 `cracks`，加载时若仍有此标志就恢复裂缝。试炼的读档后处理重新挂接出口，再查锻台是否已开。`POPULATING` 时 `Open` 直接提交打开态，可跳过保存前未播完的显形演出。[跳入的实际激活](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15816-L15850) · [接收方](../../../raw/current/scripts/components/teleporter.lua#L115-L123) · [落点选择](../../../raw/current/scripts/components/teleporter.lua#L174-L213) · [小合奏机布点](../../../raw/current/scripts/map/static_layouts/rooms/archive_keyroom/keyroom_1.lua#L136) · [小合奏机配置](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L424-L429) · [裂缝存读](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L263-L285) · [读档补检](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L367-L379) · [加载期间直接开口](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L232-L241)

## 验证记录

- 按 Steam build 26797476 核对净化房布点、三杆动作和门态恢复、试炼裂口的工厂与标记配对、开启和接收，以及大厅回程吊绳的创建、恢复、玩家状态、传送和音频消费端。
- 无绳时从档案馆首次进入大厅的路径仍待核验。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
