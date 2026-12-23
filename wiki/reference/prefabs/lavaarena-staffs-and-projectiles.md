---
title: "熔炉生命魔杖、地狱魔杖与弹体"
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: "12 项注册。核对生命魔杖、地狱魔杖、熔炉火球／生命花／黏液弹体及其表现；另列生存模式冰火弹体的实际命中、未命中与移除。"
aliases: [healingstaff, fireballstaff, blossom_cast_fx, fireball_cast_fx, fireball_projectile, blossom_projectile, gooball_projectile, fireball_hit_fx, blossom_hit_fx, gooball_hit_fx, ice_projectile, fire_projectile, 生命魔杖, 地狱魔杖, 熔炉施法门禁, 施放生命花, 召唤灾难流星, 熔炉黏液弹体, 生存冰火弹体]
tags: [prefab, item, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/healingstaff.lua, prefabs/fireballstaff.lua, prefabs/fireball_projectile.lua, prefabs/staff_projectile.lua, prefabs/lavaarena.lua, prefabs/lavaarena_elemental.lua, prefabs/lavaarena_snapper.lua, prefabs/lavaarena_blooms.lua, prefablist.lua, entityscript.lua, componentactions.lua, actions.lua, components/aoetargeting.lua, components/aoespell.lua, components/map.lua, components/playeractionpicker.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, prefabs/staff.lua, prefabs/staff_common.lua, prefabs/firepen.lua, components/combat.lua, components/projectile.lua, components/weapon.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 熔炉生命魔杖、地狱魔杖与弹体

## 快速判断

- 生命魔杖（`healingstaff`）与地狱魔杖（`fireballstaff`）共用地面盘的瞄准形态，各自声明弹体、施法 FX 与范围效果入口。鳄鱼指挥官的黏液弹体与两杖的弹体共用表现工厂。[生命杖依赖](../../../raw/current/scripts/prefabs/healingstaff.lua#L12-L20) [地狱杖依赖](../../../raw/current/scripts/prefabs/fireballstaff.lua#L13-L21) [弹体工厂与注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L223-L228) [鳄鱼依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L20)
- 要改通用地面施法，先核对预测侧和执行侧的门禁。要改某根熔炉法杖的攻防结果，查其主模拟后置。火球、生命花和黏液的尾迹公开可读，弹体何时命中和移除需活动实现。[[reference/components/aoetargeting#关键接口|瞄准组件]] [弹体分界](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L109-L124)
- 生存冰火弹体 `ice_projectile` 和 `fire_projectile` 具有公开的组件和回调，分别查冰魔杖系列和火魔杖／`firepen` 的攻击函数。[[reference/prefabs/staffs|生存法杖]] [生存弹体工厂](../../../raw/current/scripts/prefabs/staff_projectile.lua#L47-L111)

## 注册与构造

四个构造文件均在 `PREFABFILES`。两根熔炉法杖公共段有 Transform、AnimState、SoundEmitter、Network 和库存物理，设置 `rangedweapon`、`weapon`、`rechargeable`、`aoetargeting` 及 `projectiledelay = 4 * FRAMES`。过 `SetPristine` 后只有主模拟调用各自活动后置。[熔炉火球组加载](../../../raw/current/scripts/prefablist.lua#L428-L429) [生命杖加载](../../../raw/current/scripts/prefablist.lua#L550) [生存弹体加载](../../../raw/current/scripts/prefablist.lua#L1227) [生命杖配置](../../../raw/current/scripts/prefabs/healingstaff.lua#L22) [地狱杖配置](../../../raw/current/scripts/prefabs/fireballstaff.lua#L23)

| 注册名 | 公共构造与主模拟入口 |
|---|---|
| `healingstaff` | `fn` 同时使用 `healingstaff` 作 bank 和 build，绿瞄准圈，调用 `healingstaff_postinit`。[工厂](../../../raw/current/scripts/prefabs/healingstaff.lua#L42-L85) [注册](../../../raw/current/scripts/prefabs/healingstaff.lua#L118) |
| `blossom_cast_fx` | `castfxfn` 使用 `lavaarena_heal_projectile` 动画，初始隐藏，交该文件活动 `castfx_postinit`。[工厂](../../../raw/current/scripts/prefabs/healingstaff.lua#L89-L114) [注册](../../../raw/current/scripts/prefabs/healingstaff.lua#L119) |
| `fireballstaff` | `fn` 同时用 `fireballstaff` 作 bank 和 build，橙黄瞄准圈，另加 `firestaff` 和 `pyroweapon` 标签；调用 `fireballstaff_postinit`。[工厂](../../../raw/current/scripts/prefabs/fireballstaff.lua#L42-L87) [注册](../../../raw/current/scripts/prefabs/fireballstaff.lua#L122) |
| `fireball_cast_fx` | `castfxfn` 使用 `fireball_fx` bank 与 `deer_fire_charge` build，初始隐藏，交该文件活动 `castfx_postinit`。[工厂](../../../raw/current/scripts/prefabs/fireballstaff.lua#L91-L118) [注册](../../../raw/current/scripts/prefabs/fireballstaff.lua#L123) |
| `fireball_projectile` | `MakeProjectile` 接收 `fireball_fx`／`fireball_2_fx`、速度参数 15、亮度覆盖 1 和 `fireball_hit_fx`。[注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L223) |
| `blossom_projectile` | 同厂用 `lavaarena_heal_projectile`、速度参数 15、加色和 `blossom_hit_fx`。[注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L224) |
| `gooball_projectile` | 同厂用 `gooball_fx`、速度参数 20、绿色乘色和 `gooball_hit_fx`。[注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L225) |
| `fireball_hit_fx` | `fireballhit_fn` 建联网 `blast` 和 SoundEmitter，交 `fireballhit_postinit`。[工厂](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L132-L159) [注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L226) |
| `blossom_hit_fx` | `blossomhit_fn` 建联网 `hit` 和 SoundEmitter，交 `blossomhit_postinit`。[工厂](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L163-L189) [注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L227) |
| `gooball_hit_fx` | `gooballhit_fn` 建绿色联网 `blast` 和 SoundEmitter，交 `gooballhit_postinit`。[工厂](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L193-L219) [注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L228) |
| `ice_projectile` | `ice` 包装 `common("ice_spin_loop")`，主模拟设置 `OnHitIce`。[工厂](../../../raw/current/scripts/prefabs/staff_projectile.lua#L86-L96) [注册](../../../raw/current/scripts/prefabs/staff_projectile.lua#L110) |
| `fire_projectile` | `fire` 包装 `common("fire_spin_loop", …)`，增加 bloom 与亮度覆盖，主模拟设置 `OnHitFire`。[工厂](../../../raw/current/scripts/prefabs/staff_projectile.lua#L98-L108) [注册](../../../raw/current/scripts/prefabs/staff_projectile.lua#L111) |

两根熔炉法杖用各自 `STRINGS.NAMES` 简中名。默认 `CASTAOE` 动作名分别为「施放生命花」与「召唤灾难流星」，动作文本允许 `spellbook` 覆盖。[注册名取值](../../../raw/current/scripts/entityscript.lua#L840-L849) [生命魔杖](../../../raw/current/scripts/languages/chinese_s.po#L346510-L346512) [地狱魔杖](../../../raw/current/scripts/languages/chinese_s.po#L345525-L345527) [动作名入口](../../../raw/current/scripts/actions.lua#L4535-L4541) [生命花动作](../../../raw/current/scripts/languages/chinese_s.po#L420-L422) [流星动作](../../../raw/current/scripts/languages/chinese_s.po#L405-L407)

## 关联机制导航

### 公用施法门禁

- 公共侧 `aoetargeting` 管瞄准、`enabled` 同步、默认距离 8 和地面条件，`playeractionpicker` 将组件距离交给 `CASTAOE` 的缓冲动作。本批武器和书的公共工厂关闭骑乘施法。`SetAlwaysValid(true)` 只跳过地图通行和地面目标阻挡检查，正的部署半径仍会检查净空。[组件默认值](../../../raw/current/scripts/components/aoetargeting.lua#L32-L54) [距离消费者](../../../raw/current/scripts/components/playeractionpicker.lua#L167-L175) [地图条件](../../../raw/current/scripts/components/map.lua#L1101-L1106)
- `aoespell` 的 POINT 处理检查右键、HUD 瞄准、光标物品、组件启用、骑乘和地图，通过时加入 `CASTAOE` 候选。执行时还须存在已配置法术函数的 `aoespell`。道具有 `spellbook` 时，先检查 `CanBeUsedBy(doer)`；若同时有 `inventoryitem`，要求最终持有者为施法者，且有 `fueled` 时燃料未耗尽。无 `inventoryitem` 时只支持玩家宿主对自身施法。随后重查启用、骑乘与地图，拟态揭露也可能拦截动作。[候选收集](../../../raw/current/scripts/componentactions.lua#L2037-L2067) [动作执行](../../../raw/current/scripts/actions.lua#L4543-L4551) [施法门禁](../../../raw/current/scripts/components/aoespell.lua#L26-L68)
- `CastSpell` 将法术函数返回的 `(nil, nil)` 转为 `(true, nil)`，保留显式的 `false` 及返回原因。有效施法者收到 `oncastaoespell`，含 `item`、`pos` 和按结果写入的 `success`。若法术返回 `nil` 加原因，事件缺少 `success` 键，原因经动作返回。公开的熔炉工厂主要暴露瞄准和标签，活动包负责补接实际玩法。[结果与事件](../../../raw/current/scripts/components/aoespell.lua#L11-L24)
- 屏幕瞄准盘、ping 和联网目标 FX 为不同配置。状态图只有在 `SpawnTargetFXAt` 获得已配置的 `targetprefab` 与有效位置时才可能刷联网 FX。依赖表提供加载线索。[[reference/prefabs/reticuleaoe|瞄准圈和提示]] [目标 FX 生成](../../../raw/current/scripts/components/aoetargeting.lua#L123-L138)

[[reference/prefabs/lavaarena-darts-and-bombs#预瞄与动作提交|吹箭与炉火晶石的预瞄与动作提交]] · [[reference/prefabs/lavaarena-spellbooks#书本动作与施法产物|两本书的动作与施法产物]] · [[reference/prefabs/lavaarena-melee-weapons#关联机制导航|近战武器的关联机制]]

### 两根熔炉法杖

- 两杖禁骑乘施法，用 `reticuleaoe`／`reticuleaoeping`，默认前向选点从生命杖的 6、地狱杖的 7 以 .25 步长向 0 找可通行且无阻挡的点。找不到合格点时返回最后写入的 `pos`，即前向偏移为 0 的位置，后续动作仍须通过施法门禁。动作一旦加入玩家状态图，公共标签下两者走 `castspell` 的回退分支，主模拟在第 53 帧清落点 FX、释放对施法表现的取消控制并提交缓冲动作，提前退场移除还在跟踪的表现并重启控制器。4 帧字段是 `attack` 路线的提前量之一，可用于装备实际有普通 `weapon` 等状态条件时，`castspell` 提交时点见其自己的 timeline。[生命杖瞄准](../../../raw/current/scripts/prefabs/healingstaff.lua#L26-L39) [地狱杖瞄准](../../../raw/current/scripts/prefabs/fireballstaff.lua#L27-L39) [主模拟分流](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1322-L1337) [客户端分流](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L603-L618) [提交与清理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L16316-L16357) [攻击延迟与音效](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10911-L10937) [攻击提交](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10995-L11009)
- 生命魔杖声明生命花弹体、施法 FX、友方落点和 [[reference/prefabs/lavaarena-blooms|治疗花丛]]。地狱魔杖声明火球弹体、施法 FX、敌方落点和 [[reference/prefabs/lavaarena-lifts-and-meteors|流星]]。熔炉世界列两杖为依赖。具体生成、治疗、伤害、冷却与获取窗口由活动代码决定。[生命杖依赖](../../../raw/current/scripts/prefabs/healingstaff.lua#L12-L20) [花丛活动工厂](../../../raw/current/scripts/prefabs/lavaarena_blooms.lua#L67-L71) [地狱杖依赖](../../../raw/current/scripts/prefabs/fireballstaff.lua#L13-L21) [世界依赖](../../../raw/current/scripts/prefabs/lavaarena.lua#L41-L49)

### 熔炉共用弹体与尾迹

- 三种弹体共同设置联网 `idle_loop`、库存物理并移除碰撞体；主模拟将速度参数与命中特效名交给活动 `projectile_postinit`。熔炉岩浆傀儡也声明火球与火球施法 FX。实际武器发射、弹体速度和命中 FX 生成须核对应活动回调。[[reference/prefabs/lavaarena-summons|熔炉召唤物]] [共用工厂](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L77-L127) [傀儡依赖](../../../raw/current/scripts/prefabs/lavaarena_elemental.lua#L6-L10)
- 熔炉黏液弹体 `gooball_projectile` 由 `MakeProjectile` 注册，声明 `gooball_hit_fx` 依赖并把其名称和速度参数 20 传给活动后置。`gooball_hit_fx` 另用 `gooballhit_fn` 注册，这两个构造均见本页注册表。[[reference/prefabs/lavaarena-snappers-and-turtillus|鳄鱼指挥官]] 声明黏液弹体依赖，实际发射和命中特效生成仍待活动源码。[鳄鱼依赖](../../../raw/current/scripts/prefabs/lavaarena_snapper.lua#L12-L20) [后置入参](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L118-L122) [两项注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L225-L228)
- 非专用端在弹体可见时创建无网络的 `disappear` 尾迹，以传入速度乘随机 .2–.5 设置尾迹马达速度。尾迹各自监听 `animover` 移除，尾迹移除时从跟踪表清项；弹体移除会让各尾迹随机偏转，已有尾迹继续走自身清理。活动后置决定弹体和命中主体的清理。[本地尾迹工厂](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L19-L51) [更新与移除事件](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L53-L75) [非专用端分支](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L109-L124)

### 生存冰火弹体的发射与命中

- 生存火魔杖和 `firepen` 设置 `fire_projectile`，三种生存冰魔杖通过 `blue_common` 和 `stafffns.blue` 设置 `ice_projectile`。公共弹体在主模拟挂 `projectile`，速度 50、`persists = false`，双变体覆盖命中回调并保留未命中时直接移除。[生存武器工厂](../../../raw/current/scripts/prefabs/staff.lua#L117-L181) [注册](../../../raw/current/scripts/prefabs/staff.lua#L301-L304) [火杖接线](../../../raw/current/scripts/prefabs/staff_common.lua#L141-L156) [冰杖接线](../../../raw/current/scripts/prefabs/staff_common.lua#L228-L242) [firepen 接线](../../../raw/current/scripts/prefabs/firepen.lua#L112-L117) [弹体组件](../../../raw/current/scripts/prefabs/staff_projectile.lua#L67-L111)
- `combat` 的远程分支调用 `weapon:LaunchProjectile`，按名字生成弹体、放到发射位置后投向目标。命中时 `Projectile:Hit` 停止更新和运动，将物品持有者与发射武器交给攻击结算（满足对应条件时），随后才执行有效弹体的 `onhit`。火魔杖、三种冰魔杖与 `firepen` 的 `weapon` 基础伤害设为 0，点燃、降温等玩法来自这些武器的 `OnAttack`。弹体命中回调只处理下列附加表现和自身移除。[远程分流](../../../raw/current/scripts/components/combat.lua#L1185-L1189) [生成与发射](../../../raw/current/scripts/components/weapon.lua#L123-L142) [武器攻击消费](../../../raw/current/scripts/components/combat.lua#L1223-L1225) [回调顺序](../../../raw/current/scripts/components/weapon.lua#L105-L119) [弹体命中](../../../raw/current/scripts/components/projectile.lua#L236-L265) [火杖配置](../../../raw/current/scripts/prefabs/staff_common.lua#L150-L154) [冰杖配置](../../../raw/current/scripts/prefabs/staff_common.lua#L237-L240) [火杖效果](../../../raw/current/scripts/prefabs/staff_common.lua#L63-L105) [冰杖效果](../../../raw/current/scripts/prefabs/staff_common.lua#L161-L204) [firepen 配置](../../../raw/current/scripts/prefabs/firepen.lua#L112-L117) [firepen 效果](../../../raw/current/scripts/prefabs/firepen.lua#L17-L62)
- 冰弹命中仍有效且无 `freezable` 标签的目标时，在目标处生成 2 级 [[reference/prefabs/shatter|shatter]]。火弹命中仍有效而当前未燃烧的目标时，沿目标朝弹体方向偏移到物理半径加 .2 的位置，再加随机偏移生成 [[reference/prefabs/spell_fire_throw#注册与构造|fire_fail_fx]]；水平位置重合时略过半径偏移。两者正常回调结束都移除弹体，`Projectile:Miss` 停止后也调用移除。[冰弹命中](../../../raw/current/scripts/prefabs/staff_projectile.lua#L16-L23) [火弹命中](../../../raw/current/scripts/prefabs/staff_projectile.lua#L25-L45) [未命中链](../../../raw/current/scripts/components/projectile.lua#L205-L228) [未命中回调设置](../../../raw/current/scripts/prefabs/staff_projectile.lua#L76-L83)

## 常见陷阱与限制

- `fireball_projectile`、`fire_projectile` 对应不同工厂。熔炉活动服务端在本快照缺失，无法从生存武器的命中处理推导熔炉结算。生存火弹的失败 FX 在武器攻击处理后判断当前燃烧状态，适用范围是火弹自己的命中回调。[活动加载](../../../raw/current/scripts/entityscript.lua#L77-L86) [火球注册](../../../raw/current/scripts/prefabs/fireball_projectile.lua#L223) [生存火弹回调](../../../raw/current/scripts/prefabs/staff_projectile.lua#L25-L45)

## 验证记录

- 源码审阅（2026-11-28，Steam buildid 26797476）覆盖 12 项注册、译名、公共门禁、弹体与尾迹、实际生存冰火弹体的发射和回收。
- 未覆盖熔炉活动包的装备、出装、施效、命中、伤害和清理，以及引擎物理与联网执行。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lavaarena-index|熔炉]]。
