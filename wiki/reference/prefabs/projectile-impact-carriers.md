---
title: "熔炉爆炸表现、穴居猴投掷与加农炮塔迫击弹"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "explosivehit 提供本地爆炸声光，活动端结算待核。monkeyprojectile 的命中回调向目标理智组件请求减少 10，落空回调仍生成粪肥。mortarball 以弹体结算落点溅射，命中船时另请求半基础伤害及符合阈值的漏水事件。"
aliases: [explosivehit, monkeyprojectile, mortarball, 熔炉爆炸表现, 穴居猴投粪, 猴子粪肥投射物, 帝王蟹迫击弹, 炮塔溅射与船漏]
tags: [prefab, fx, network, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/explosivehit.lua, prefabs/blowdart_lava2.lua, prefabs/monkeyprojectile.lua, prefabs/monkey.lua, prefabs/powdermonkey.lua, prefabs/primemate.lua, prefabs/boatrace_primemate.lua, prefabs/mortarball.lua, prefablist.lua, brains/monkeybrain.lua, stategraphs/SGmonkey.lua, components/weapon.lua, components/inventory.lua, components/projectile.lua, components/complexprojectile.lua, components/combat.lua, components/sanity.lua, components/groundshadowhandler.lua, prefabs/crabking_cannontower.lua, prefabs/boat.lua, prefabs/world.lua, components/map.lua, entityscript.lua, physics.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉爆炸表现、穴居猴投掷与加农炮塔迫击弹

## 快速判断

- 查熔炉的爆炸声光用 `explosivehit`。熔化吹箭爆炸弹声明这一依赖，当前快照只包含代理及本地声光实现，实际生成、主模拟伤害和代理回收要查活动服务端模块。[弹体依赖](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L25-L28) [表现与活动接线](../../../raw/current/scripts/prefabs/explosivehit.lua#L6-L55)
- 查穴居猴投粪用 `monkeyprojectile`。原版投掷器的武器伤害配置为 0。弹体命中回调向目标理智组件请求减少 10，另派显式 0 伤害的 `attacked` 通知。命中和落空回调都生成粪肥，落空走落点检查。[发射器](../../../raw/current/scripts/prefabs/monkey.lua#L66-L91) [武器配置](../../../raw/current/scripts/tuning.lua#L2422-L2423) [命中与落空](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L12-L49) [理智处理](../../../raw/current/scripts/components/sanity.lua#L377-L387)
- 查帝王蟹炮塔炮弹用 `mortarball`。落点溅射按弹体 `combat` 结算。遇船时，红宝石数超过阈值会向船派漏水事件，随后单独请求扣除弹体基础伤害一半的船血。落点音画见 [[reference/prefabs/cannonball_used|船炮与迫击炮弹命中表现]]。[炮塔发射](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L85-L123) [炮弹结算](../../../raw/current/scripts/prefabs/mortarball.lua#L56-L163)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `explosivehit` | `fn` 建带 Transform、Network、`FX` 的代理。专服以外延后一帧创建本地动画和声源，主模拟进入 Lava Arena 的 `master_postinit`。 | 本地层设置 `SetFromProxy` 取位置，`explode` bank/build 播 `small_firecrackers` 并播放黑火药声，监听 `animover` 自行移除。[本地表现](../../../raw/current/scripts/prefabs/explosivehit.lua#L6-L29) [注册和端分界](../../../raw/current/scripts/prefabs/explosivehit.lua#L32-L58) |
| `monkeyprojectile` | `fn` 使用 `monkey_projectile` 四面向 `idle`，配物品物理并移除碰撞体。主模拟挂 `projectile` 和命中／落空回调，不存档。 | 穴居猴临时装备的 `Thrower` 的 `weapon` 选此注册名，发射组件按此生成。`powdermonkey`、`primemate` 与 `boatrace_primemate` 的同名项为依赖声明。[工厂与注册](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L51-L90) [选择弹体](../../../raw/current/scripts/prefabs/monkey.lua#L76-L91) [实际生成](../../../raw/current/scripts/components/weapon.lua#L123-L145) [火药猴依赖](../../../raw/current/scripts/prefabs/powdermonkey.lua#L15) [大副猴依赖](../../../raw/current/scripts/prefabs/primemate.lua#L21) [赛艇大副猴依赖](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L24) |
| `mortarball` | `mortar_fn` 经 `common_fn` 建联网弹体，关闭物理碰撞，`cannonball_rock` bank/build 播 `spin_loop`。主模拟挂 `locomotor`、`complexprojectile`、`combat`，配置落点回调，不存档。 | 加农炮塔 `LaunchProjectile` 默认生成此名。`setdamage` 改基础攻击并按红宝石数 >4、>7 依次更换外观 build，炮塔另设弹体缩放。[共用工厂](../../../raw/current/scripts/prefabs/mortarball.lua#L196-L266) [伤害与注册](../../../raw/current/scripts/prefabs/mortarball.lua#L271-L304) [炮塔生成与缩放](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L85-L123) |

三个内部名的 `STRINGS.NAMES` 精确键在本版简中 `.po` 均无结果，标题采用效果描述。宿主 `monkey` 译为“穴居猴”，`crabking_cannontower` 译为“加农炮塔”，产物 `poop` 译为“粪肥”。[穴居猴](../../../raw/current/scripts/languages/chinese_s.po#L348325-L348327) [加农炮塔](../../../raw/current/scripts/languages/chinese_s.po#L344535-L344537) [粪肥](../../../raw/current/scripts/languages/chinese_s.po#L349965-L349967)

## 关联机制导航

### 熔炉爆炸表现

- `blowdart_lava2_projectile_explosive` 将 `explosivehit` 列入依赖，并用 `alt=true` 进入爆炸弹体初始化。弹体的服务端 `projectile_postinit` 与效果代理的 `master_postinit` 都通过 `event_server_data` 转到 `lavaarena_event_server/`。本版 `scripts` 树缺所指模块。加载表列出 `explosivehit`。按注册名检索普通 Lua 文件所得证据支持依赖关系和本地声光，不足以确认爆炸弹何时实际生成代理、伤害由谁结算或代理何时回收。[依赖和变体](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L25-L28) [弹体活动接线](../../../raw/current/scripts/prefabs/blowdart_lava2.lua#L192-L222) [活动路径](../../../raw/current/scripts/entityscript.lua#L75-L87) [效果代理](../../../raw/current/scripts/prefabs/explosivehit.lua#L38-L55) [加载项](../../../raw/current/scripts/prefablist.lua#L401) [[reference/prefabs/lavaarena-darts-and-bombs|熔炉吹箭与投掷物]]

### 穴居猴投掷

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 宿主 `monkey`、`SGmonkey`、`monkeybrain`、`weapon` | 穴居猴脑的玩家战斗分支要求有粪肥，先装投掷器。`throw` 进状态查弹药，第 14 帧调用 `combat:DoAttack`。实际发射需持用投掷武器并通过 `DoAttack` 门禁。`LaunchProjectile` 先调发射回调尝试消费一份粪肥，随后按武器配置生成弹体。 | 主模拟。若进状态后才失去粪肥，消费结果不会拦下生成。状态图另有近战 `attack`。 | [[reference/prefabs/monkey|穴居猴]] [[reference/components/weapon]] [脑选择](../../../raw/current/scripts/brains/monkeybrain.lua#L297-L315) [装配](../../../raw/current/scripts/prefabs/monkey.lua#L492-L521) [动作](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L160-L180) [弹药](../../../raw/current/scripts/prefabs/monkey.lua#L66-L85) [默认消耗份数](../../../raw/current/scripts/components/inventory.lua#L1772-L1783) [近战状态选择](../../../raw/current/scripts/stategraphs/SGmonkey.lua#L25-L37) [攻击入口](../../../raw/current/scripts/components/combat.lua#L1170-L1189) [发弹顺序](../../../raw/current/scripts/components/weapon.lua#L123-L145) |
| `projectile` 命中判定与归因 | 速度 25、最大飞行距离参数 30、非追踪。飞行中对投掷时指定的有效且未进 `INLIMBO` 的目标测三维距离，阈值为物理半径加 1.5。超距或卡滞可进入落空。命中时组件用投掷器的 inventory owner 作为攻击者。攻击者有 `combat` 时先调用普通 `DoAttack`，使用投掷器伤害配置 0，弹体仍有效才继续到命中回调。 | 主模拟。回调向有 `sanity` 的目标请求 `DoDelta(-10)`，该请求可被转发或忽略，直接结算也受理智上下限约束。随后生成粪肥，另发携带攻击者和显式 `damage = 0` 的 `attacked` 事件，并移除弹体。 | [[reference/components/projectile]] [弹体参数](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L77-L85) [命中阈值及落空](../../../raw/current/scripts/components/projectile.lua#L367-L395) [来源还原和命中次序](../../../raw/current/scripts/components/projectile.lua#L236-L265) [理智和事件](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L37-L44) [理智值](../../../raw/current/scripts/tuning.lua#L2044) [理智处理](../../../raw/current/scripts/components/sanity.lua#L377-L387) |
| 产物 `poop` 与 `splash_ocean` | 生成一份粪肥并播 `poopsplat`。传入目标有效时，用目标位置作为 `LaunchAt` 起点，方向参考有效攻击者或弹体。落空回调不传目标，传入目标已失效时也走同一落点分支，把粪肥放在弹体位置。粪肥休眠就立即检查，否则延 8 帧。检查时粪肥未被持有，且「无视觉地面」或「接近洞」至少符合一项，才生成水花并删除粪肥。 | 主模拟。落空会生成产物并移除弹体，减理智与 `attacked` 通知在命中回调。 | [[reference/prefabs/splash|水花]] [生成与落点检查](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L12-L49) [起点和方向](../../../raw/current/scripts/physics.lua#L114-L135) [有效地面接口](../../../raw/current/scripts/entityscript.lua#L1847-L1853) |

### 加农炮塔迫击弹

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 加农炮塔与 `complexprojectile` | 炮塔装填后优先找船，找不到再找玩家或跟随玩家的生物。目标位置加不足 6 单位的随机平面偏移，炮口发射，按目标距离调整速度并设重力为 −25。组件默认从下降到地面阈值 `y <= 0.05` 触发 `Hit()`，故原版发射以落点作为结算中心，即使瞄准对象躲开也会按落点处理。 | 主模拟。`OnHit` 已装上，飞行 `OnUpdateProjectile` 的安装语句被注释，逐帧穿透、撞墙或破坏工作物分支未接通。 | [[reference/prefabs/crabking-combat-parts#加农炮塔的布置船体与弹道|炮塔发射与装填]] [[reference/components/complexprojectile]] [偏移与发射](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L74-L123) [开炮候选](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L149-L183) [回调装配](../../../raw/current/scripts/prefabs/mortarball.lua#L291-L299) [落地判定](../../../raw/current/scripts/components/complexprojectile.lua#L183-L210) |
| 溅射、攻击者与船伤 | `OnHit` 先走弹体 `combat:DoAreaAttack`，范围 3、倍率配置 0.6，查 `_combat`、排除 `crabking_ally` 等标签并验 `IsValidTarget`。组件传给受击方的攻击者为弹体。炮塔传给组件的 `attacker` 参数保留为炮塔，`OnHit` 未将它用于伤害。炮塔设置的基础伤害为 `20 + 5r`，红宝石数 `r >= 11` 再加 25。 | 组件常规落地调用没传目标，回调补查落点平台。遇 `boat` 时，按红宝石数发 `spawnnewboatleak`：`4 < r <= 7` 请求小漏，`r > 7` 请求中漏。处理事件后，弹体独立请求扣去基础伤害的一半船血。 | [[reference/components/combat]] [船与溅射分支](../../../raw/current/scripts/prefabs/mortarball.lua#L23-L29) [结算](../../../raw/current/scripts/prefabs/mortarball.lua#L56-L87) [弹体归因](../../../raw/current/scripts/components/combat.lua#L1311-L1335) [炮塔公式](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L106-L113) [数值](../../../raw/current/scripts/tuning.lua#L5433-L5435) [范围和倍率](../../../raw/current/scripts/tuning.lua#L6815-L6816) |
| 船端 `spawnnewboatleak` | 监听同步执行。常规漏点处理器生成动态 `boat_leak` 并绑定船体，普通木船接此处理器。草船与水獭巢船接同一个扣血处理器。小漏请求扣 15 船血，中漏请求扣 30 船血，处理器不创建漏点实体。 | 命中有相应事件接线的船且达漏水阈值时执行。在草船和水獭巢船，漏水事件的扣血请求与弹体自身的半基础伤害请求分别执行。 | [[reference/prefabs/boat|船端漏水处理]] [事件分发](../../../raw/current/scripts/entityscript.lua#L1312-L1327) [两个处理器](../../../raw/current/scripts/prefabs/boat.lua#L188-L233) [木船](../../../raw/current/scripts/prefabs/boat.lua#L777-L780) [草船](../../../raw/current/scripts/prefabs/boat.lua#L836-L838) [水獭巢船](../../../raw/current/scripts/prefabs/boat.lua#L1210-L1213) [漏型伤害](../../../raw/current/scripts/tuning.lua#L4205-L4207) |
| 落点额外对象与清理 | 另按落点扫鱼获、海带、库存物和浪。有掉落定义的鱼产出后移除。海带根据当时的可采摘状态可能产出可拾取物，并生成根后移除植株。一般库存物有物理体才抛飞，活跃浪可调用 `DoSplash()`。真落海生 `crab_king_waterspout`。其余落点先处理冰面选名及 `dockmanager` 的伤害调用，再生成对应 `mortarball_used*`，最终移除弹体。 | `IsOnOcean()` 默认排除船平台。落地分支只要有 `dockmanager` 就把表现选名覆盖为 `_wood`，本版原版世界工厂的主模拟路径挂有该组件。 | [[reference/prefabs/cannonball_used|落点表现分工]] [[reference/components/dockmanager]] [搜索与产物](../../../raw/current/scripts/prefabs/mortarball.lua#L89-L142) [落点清理](../../../raw/current/scripts/prefabs/mortarball.lua#L145-L163) [海面定义](../../../raw/current/scripts/components/map.lua#L105-L109) [世界组件](../../../raw/current/scripts/prefabs/world.lua#L572-L586) |
| 视觉层 `groundshadowhandler` | 专服以外在共享工厂排一帧后建组件。它持有不联网的地面阴影，依据弹体高度更新缩放，宿主移除或组件卸载时删除阴影。 | 非专服主模拟和客户端可构造阴影。弹体伤害、落点与船血处理在主模拟。 | [[reference/components/groundshadowhandler]] [挂载](../../../raw/current/scripts/prefabs/mortarball.lua#L216-L224) [阴影与清理](../../../raw/current/scripts/components/groundshadowhandler.lua#L19-L52) |

## 常见陷阱与限制

- `explosivehit` 的本地 `animover` 监听挂在另建的声光实体上。排查代理残留需查活动的主模拟后置文件，不能从本地动画回收推出代理销毁行为。[本地监听及活动主端](../../../raw/current/scripts/prefabs/explosivehit.lua#L27-L55)
- `mortarball` 的真海面和其他落点在表现分支才分流。伤害、船漏和周边对象扫描已经发生。改动落点动画的生成调用时，应保住前置落点结算及最后的弹体移除。[先结算](../../../raw/current/scripts/prefabs/mortarball.lua#L56-L93) [后表现和清理](../../../raw/current/scripts/prefabs/mortarball.lua#L145-L163)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核验三注册与依赖、Lua 命名与生成入口、猴弹命中和落空、迫击弹发动与落点归因、各端能确认的表现及删除路径。
- 未覆盖：当前脚本树未包含熔炉活动服务器模块，无法核验 `explosivehit` 的实际生成、伤害、代理寿命和该活动的实显。引擎物理、动画包及多人显示时序未实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
