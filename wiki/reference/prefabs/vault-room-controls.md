---
title: "宝库理智光环、远古哨所与华丽基座"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "宝库净化房和钥石房用隐形实体施加理智光环。宝库远古哨所按手持路标导航仪的玩家或附近附体目标放出警戒光球，发电机房的华丽基座是固定装饰。"
aliases: ["vault_sanity_adjuster", "vault_sanity_adjuster_alwaysdecreasing", "vault_sanity_adjuster_alwaysincreasing", "vault_security_desk", "vault_switch", "vault_switch_base", "宝库理智光环", "钥石房回理智", "宝库远古哨所", "宝库哨所怎么放光球", "宝库华丽基座", "发电机房基座", "宝库基座能取宝石吗"]
tags: [prefab, aura, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_sanity_adjuster.lua", "prefabs/vault_security_desk.lua", "prefabs/vault_switch.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "prefabs/vault_decon_switch.lua", "prefabs/archive_props.lua", "brains/archive_securitypulsebrain.lua", "components/childspawner.lua", "components/sanityaura.lua", "components/sanity.lua", "components/pickable.lua", "components/virtualroomset.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 宝库理智光环、远古哨所与华丽基座

## 快速判断

- 净化房中心的理智光环由主杠杆启雾和切门时管理。两处房型的固定正光环由布局生成，玩家经过时由自己的 `sanity` 按位置计算。[净化房和钥石房布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1153-L1168) · [钥石房九处布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1215-L1227) · [结算器](../../../raw/current/scripts/components/sanity.lua#L544-L575)
- 宝库远古哨所在清醒待机、有库存时，按玩家持路标导航仪或近处附体候选的资格放光球。[哨所检测](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L57-L97) · [库存检查](../../../raw/current/scripts/components/childspawner.lua#L717-L726)
- 发电机房的华丽基座保持满槽外观，采集动作提交会返回 `STUCK`。[基座构造](../../../raw/current/scripts/prefabs/vault_switch.lua#L46-L76) · [采集执行](../../../raw/current/scripts/actions.lua#L1934-L1945)

## 注册与构造

| 注册 | 工厂与端分界 | 角色与证据 |
|---|---|---|
| `vault_sanity_adjuster` | `fn` 创建仅有 Transform 的非网络实体，加 `NOBLOCK`。三个光环工厂都安排非主模拟副本在 0 秒移除。 | 主模拟初始无光环，提供 `StartIncreasing`、`StartDecreasing`、`TurnOff`。前两个复用或添加 `sanityaura`，后一个移除组件。[共用函数](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L1-L22) · [工厂](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L24-L42) · [注册](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L87) |
| `vault_sanity_adjuster_alwaysdecreasing` | `fn_decreasing` 在主模拟构造时加入负光环。 | 固定负光环变体。布局注册依赖表列出它，宝库房型的实际布置见下节。[工厂](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L68-L84) · [注册](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L89) · [依赖](../../../raw/current/scripts/prefabs/vault_markers.lua#L46-L48) |
| `vault_sanity_adjuster_alwaysincreasing` | `fn_increasing` 在主模拟构造时加入正光环。 | 固定正光环变体，净化房和钥石房均布点。[工厂](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L47-L63) · [注册](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L88) |
| `vault_security_desk` | `fn` 加 Transform、动画、声源、灯、网络和障碍物碰撞，以 `archive_security_desk` 覆盖名称，实显「远古哨所」。 | 主模拟挂 `inspectable` 和 `childspawner`。以 `archive_security_pulse` 为普通子实体，容量 1，设置生成条件及占满、腾空、睡眠和唤醒处理。[构造](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L118-L171) · [注册](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L174) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L341494-L341497) |
| `vault_switch` | `fn` 创建网络化饰柱，用 `archive_switch` 动画库播 `idle_full`，同名覆盖实显「华丽基座」。非专服每个柱下父挂本地踏板，踏板有 `NOCLICK` 且不保存。 | 主模拟 `inspectable` 固定返回 `VALID`，`pickable` 配置空产物并标为卡住。[踏板](../../../raw/current/scripts/prefabs/vault_switch.lua#L19-L39) · [饰柱](../../../raw/current/scripts/prefabs/vault_switch.lua#L42-L76) · [注册](../../../raw/current/scripts/prefabs/vault_switch.lua#L129) · [简中名](../../../raw/current/scripts/languages/chinese_s.po#L341499-L341502) |
| `vault_switch_base` | `basefn` 创建带 `NOCLICK` 的网络化地面动画，持续播放 `activate_loop`。 | 主模拟在半径 2.95 的三个方位生成并父挂饰柱，唤醒开始循环声，入睡停声。[工厂与声音](../../../raw/current/scripts/prefabs/vault_switch.lua#L81-L124) · [注册](../../../raw/current/scripts/prefabs/vault_switch.lua#L130) |

## 关联机制导航

| 对象 | 本页的挂载或消费 | 机制入口 |
|---|---|---|
| `sanityaura`、`sanity` | 光环实体计算范围内的原始变化率，玩家在 `Recalc` 处理免疫、同名去重和速率合计。 | [[reference/components/sanityaura|理智光环]] · [玩家消费](../../../raw/current/scripts/components/sanity.lua#L544-L590) |
| `childspawner`、`archive_security_pulse` | 哨所用子实体库存生成并登记光球，光球本体决定附体、跟随和清理。 | [[reference/components/childspawner|子实体生成器]] · [[reference/prefabs/archive_props#警戒光球与巡逻路点|警戒光球与巡逻路点]] · [光球行为装配](../../../raw/current/scripts/prefabs/archive_props.lua#L602-L632) |
| `vault_compass` | 手部装备是哨所放光球和光球追随玩家的各自检测条件。 | [[reference/prefabs/utility-and-throwables#路标导航仪三分支指针与清理|路标导航仪]] · [放出条件](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L75-L97) · [光球跟随条件](../../../raw/current/scripts/prefabs/archive_props.lua#L429-L446) |
| `inspectable`、`pickable` | 华丽基座饰柱的检查状态恒为 `VALID`。动作候选可由 `pickable` 标签提供，执行查 `IsStuck()` 返回 `STUCK`。 | [组件设置](../../../raw/current/scripts/prefabs/vault_switch.lua#L42-L44) · [挂载与配置](../../../raw/current/scripts/prefabs/vault_switch.lua#L69-L74) · [候选](../../../raw/current/scripts/componentactions.lua#L665-L668) · [提交](../../../raw/current/scripts/actions.lua#L1934-L1945) · [卡住字段](../../../raw/current/scripts/components/pickable.lua#L595-L601) |

## 理智光环的布点与结算

- **净化房 `decon1`。** 中心 `z + 0.8` 放可切换的调节器，连接主杠杆。四台净化器启雾时开启中心正光环，待最终门态提交，`ACTIVE` 维持它，`INACTIVE` 关闭它。离房读回时按主杠杆已保存的目标门态重设中心光环。靠 `key1` 一侧另放两处固定正光环。[布点和接线](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1153-L1168) · [启雾开光环](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L77-L85) · [门态控制](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L21-L44) · [读档后处理](../../../raw/current/scripts/prefabs/vault_decon_switch.lua#L170-L184) · [[reference/prefabs/vault-decon-and-exit#拉杆与两侧放行|完整净化房切换]]
- **钥石房 `key1`。** 布局初始化试炼后按中、右、左三列各放三处固定正光环，覆盖房内多处。固定负光环的构造可用，`vault_markers.lua` 将它列入依赖。本版对 `raw/current/scripts` 中该完整注册名反查只命中工厂注册与依赖声明，两处房型的生成调用用的是普通和固定正向变体。[钥石房布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1227) · [固定负光环注册](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L87-L89) · [依赖](../../../raw/current/scripts/prefabs/vault_markers.lua#L46-L48)
- **结算与越界。** 基础光环值为 `±TUNING.SANITYAURA_HUGE`，默认游戏日折算为 `±3200` 点。作用半径 10，范围内除数恒为 1。正、负光环各用一个共享的 `baseauraname`，所以同号实例在一次扫描里按名称占一个名额。玩家以半径 20 找候选，过滤免疫后先登记名称，再按水平距离取值。按 Lua 注释所述的 `TheSim:FindEntities` 距离顺序，原版布局中的同名源都在 `y = 0`、作用半径相同，范围内的合格源会排在范围外的源之前。复用同名但设置不同 `max_distsq` 时，较近的源可能因其半径更小而先登记零值，令较远但有效的源被去重。实际变化率还会合入其他理智来源。[正负名与除数](../../../raw/current/scripts/prefabs/vault_sanity_adjuster.lua#L1-L18) · [配置](../../../raw/current/scripts/tuning.lua#L2220) · [范围](../../../raw/current/scripts/tuning.lua#L2243-L2244) · [搜索顺序注释](../../../raw/current/scripts/simutil.lua#L44-L51) · [水平距离](../../../raw/current/scripts/entityscript.lua#L1432-L1436) · [有效距离与计算](../../../raw/current/scripts/components/sanityaura.lua#L25-L32) · [名称登记](../../../raw/current/scripts/components/sanity.lua#L488-L508) · [候选和实算顺序](../../../raw/current/scripts/components/sanity.lua#L544-L590)

## 宝库远古哨所的放出条件

`hall1`、`hall2`、`hall3` 的共用布置在正中各放一座哨所。`generator1` 在中心两侧放两座，附近额外生成一件路标导航仪。工厂直接启动哨所的子实体生成器。[安全走廊房型](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L388-L424) · [发电机房](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L853-L862) · [工厂接线](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L155-L169)

1. **待机与库存。** 哨所播 `idle`，且通用 `CanSpawn` 确认实体有效、未睡眠、还有库存时，才通过专属资格检测。若有存量，唤醒或重新占满会开灯或恢复循环音，并以约 0.2 秒间隔尝试 `SpawnChild`，首轮带随机延时。`childspawner` 同时维护自己的放出、补充和更新任务，配置基准是 `seg_time` / `4 * seg_time`。[唤醒与睡眠](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L104-L115) · [占用与轮询](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L11-L41) · [待机许可](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L75-L97) · [通用门槛](../../../raw/current/scripts/components/childspawner.lua#L717-L726) · [组件计时](../../../raw/current/scripts/components/childspawner.lua#L185-L244) · [周期配置](../../../raw/current/scripts/tuning.lua#L5735-L5740)
2. **两条放出资格。** 第一条找严格小于 6 单位的可见活玩家，玩家须有 `inventory` 与 `leader`，手持 `vault_compass`，当前带 `power_point` 的跟随者少于 4。此分支以坐标距离筛选玩家，不额外查询房型。第二条在半径 20 内找 `security_powerpoint`，排除 `INLIMBO` 与 `FX`，若带生命组件须达到 `MED_THRESHOLD_DOWN`（缺省 1），若设 `pulse_findrange` 再检查其自设半径。[玩家和附体目标资格](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L57-L97) · [跟随限额](../../../raw/current/scripts/tuning.lua#L9578)
3. **落点与库存。** 哨所调用 `SpawnChild()` 时只检查生成资格，零偏移使光球生在哨所位置。生成成功扣库存并登记在外子实体，库存清空后哨所熄灯、停循环音、取消快速尝试。光球开始跟随玩家时会从原哨所的在外名单移除，后续补位沿用组件的库存逻辑。[尝试调用](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L11-L23) · [腾空](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L44-L55) · [零偏移](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L100-L102) · [实际放出位置](../../../raw/current/scripts/components/childspawner.lua#L547-L568) · [扣库存及登记](../../../raw/current/scripts/components/childspawner.lua#L615-L632) · [跟随与解除原登记](../../../raw/current/scripts/prefabs/archive_props.lua#L476-L495)
4. **光球如何选择目标。** 光球每 0.25 秒以自身为中心查半径 0.2 内的 `security_powerpoint`，排除 `INLIMBO`、`FX` 和血量低于阈值的候选。向剩余结果的首项发送 `possess` 后本轮返回，这一步的距离门槛只取光球的附体半径。没有该候选且光球清醒时，优先保留仍通过手持导航仪和 `leader` 检查的现任领队，否则在严格小于 9 单位内找首个合格的可见活玩家。新领队除满足手持和组件要求外，跟随光球数还须低于上限。Brain 的移动分支在光球周围半径 20 内找目标，同样查标签及血量阈值，并检查 `pulse_findrange`。已有领队时，移动分支跳过带生命组件的目标。[附体半径与领队资格](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L446) · [附体和跟随判定](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L532) · [周期任务](../../../raw/current/scripts/prefabs/archive_props.lua#L612-L629) · [玩家搜索距离与状态](../../../raw/current/scripts/simutil.lua#L143-L152) · [移动目标](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L118-L138) · [Brain 接线](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L153-L168)
5. **离开与回来。** 入睡停快速任务和循环音。房间换出时实体可进入虚拟房间存档，`childspawner` 保存库存、计时与在外子实体引用，读回时按库存走占用或腾空的表现，已保存的在外子实体在后处理重连。此后由重新清醒、待机和当下资格继续决定放出。[睡眠](../../../raw/current/scripts/prefabs/vault_security_desk.lua#L113-L115) · [虚拟房间存读](../../../raw/current/scripts/components/virtualroomset.lua#L669-L713) · [子实体保存](../../../raw/current/scripts/components/childspawner.lua#L332-L377) · [库存读回](../../../raw/current/scripts/components/childspawner.lua#L434-L448) · [在外引用读回](../../../raw/current/scripts/components/childspawner.lua#L483-L502)

## 发电机房的华丽基座

`generator1` 在房间正中放一个 `vault_switch_base`，它生成三根等角分布的 `vault_switch`。布局用同样的三个方位和半径铺灯。饰柱直接以 `idle_full` 和 `VALID` 呈现，构造中 `SetStuck(true)` 让执行取回失败。底座自带循环画面，声音由唤醒／睡眠控制。底座读回时由构造重新生成饰柱，虚拟房间批量保存会跳过已有实体父级的饰柱。档案馆收宝石开启世界电源的入口见 [[reference/prefabs/archive_props#华丽基座的供电与取回|华丽基座的供电与取回]]。[基座布点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L853-L862) · [灯的同位布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L898-L903) · [饰柱生成与地面循环](../../../raw/current/scripts/prefabs/vault_switch.lua#L91-L124) · [卡住检查](../../../raw/current/scripts/actions.lua#L1934-L1941) · [换房跳过子实体](../../../raw/current/scripts/components/virtualroomset.lua#L974-L985) · [按存档重建](../../../raw/current/scripts/components/virtualroomset.lua#L1183-L1195)

## 验证记录

- Steam build 26797476，核对六注册工厂、布局布点、光环实算、哨所放出资格及光球选目标、子实体存读，以及基座的动作执行与父子构造。
- 基座整体移除时的原生父子清理与多玩家同时引走光球的实况待核。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
