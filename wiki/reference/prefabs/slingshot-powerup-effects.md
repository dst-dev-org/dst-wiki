---
title: "弹弓连发提速亮效（徒步与骑乘）"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "SGwilson 在普通射击、特射与蓄力释放的发射门禁通过且有 chainspeedfx 时挂上射手亮效。slingshot_powerup_fx 与骑乘变体均在非专服端显示前后两层。"
aliases: [slingshot_powerup_fx, slingshot_powerup_mounted_fx, 弹弓连发提速亮效, 弹弓蓄力释放亮效, 骑乘弹弓强化特效, 弹弓连射闪光]
tags: [prefab, fx, network, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/slingshotaoefx.lua, prefablist.lua, prefabs/walter.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, prefabs/slingshot.lua, prefabs/slingshotammo.lua, components/aoecharging.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 弹弓连发提速亮效（徒步与骑乘）

## 快速判断

- 查询射手身上的连发提速亮效时，看 `SGwilson` 的 `chainspeedfx` 与 `MakePowerup` 工厂。徒步、骑乘名由发射帧的 `rider:IsRiding()` 选择，分别套用 `wilson` 和 `wilsonbeefalo` 动画 bank。[普通射击选名](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18551-L18563) [工厂](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L211-L260)
- 亮效在相应门禁通过、执行该次发射调用前生成。持续充能和充能倍率在 `aoecharging`／弹弓武器侧，命中判定和魔法范围圈在弹药侧。[特射与释放](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18708-L18754) [充能接线](../../../raw/current/scripts/prefabs/slingshot.lua#L657-L675) [命中圈](../../../raw/current/scripts/prefabs/slingshotammo.lua#L151-L183)
- 替换表现时保留人物父节点、骑乘朝向、渲染前后层和主模拟动画结束清理。落点圈的制作与选色见 [[reference/prefabs/slingshot_ice_aoe_fx|弹弓 AOE 命中圈]]。[前后层](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L183-L248)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `slingshot_powerup_fx` | `MakePowerup` 参数 `mounted=false`，前后两层使用 `wilson` bank，资源声明 `player_actions_slingshot.zip`。 | 普通和特射帧依据骑乘状态动态选该名。实际注册名由 `MakePowerup` 调用参数确定。[资源](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L8-L16) [bank](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L195-L205) [注册](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L253-L260) |
| `slingshot_powerup_mounted_fx` | `MakePowerup` 参数 `mounted=true`，前后两层均设六面向及 `wilsonbeefalo` bank，另声明 `player_mount_slingshot.zip`。 | 普通 `slingshot_shoot2` 在设父节点后对骑乘 FX 调 `MakeFacingDirty`，两处 `slingshot_special2` 的生成语句只设父节点。[骑乘后层](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L195-L205) [骑乘前层与注册](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L222-L260) [普通射击](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18552-L18561) [两处特射](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18738-L18754) |

加载清单使用 `slingshotaoefx` 一次载入工厂返回的实体。[加载项](../../../raw/current/scripts/prefablist.lua#L1171) 共用工厂在共享段建网络前层，隐藏 `back`，`FinalOffset` 为 2。专服以外另建本地后层，隐藏 `front`，偏移为 −2，并以网络前层为引擎父节点。两层同用 `player_actions_slingshot` build 和 `slingshot_powerup` 动画，透明度 0.6。客户端在完成这些表现初始化后返回。主模拟禁止存档并监听前层 `animover` 删除前层。后层构造没有独立移除回调，源码仅显式设置父节点。[前后层及主模拟清理](../../../raw/current/scripts/prefabs/slingshotaoefx.lua#L183-L250)

两名为内部表现注册，简中 `.po` 精确搜索两项 `STRINGS.NAMES` 未命中。标题是对触发与表现的描述。`slingshot` 本体官方译名为“可靠的弹弓”。[本体译名](../../../raw/current/scripts/languages/chinese_s.po#L352260-L352262)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `SGwilson` 普通射击 | `slingshot_shoot` 的连发提速路径在连发级数从 2 进到 3 时设 `chainspeedfx`。已在 3 时继续提速但该路径不再设闪光标志。`slingshot_shoot2` 第 4 帧会先排除空射，检查手持物、零件技能、武器有弹体、需要技能的弹药，再检查缓冲动作目标有效且 `CanTarget`。标志为真才在执行动作前挂亮效。 | 主模拟。徒步／骑乘均适用。 | [[reference/prefabs/ranged-weapons|弹弓与弹药]] [提速计数](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18418-L18449) [标志转移](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18475-L18482) [射击门禁和回退](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18514-L18574) |
| `SGwilson` 特射与蓄力转换 | `slingshot_special` 在提速连发级数升至 3 时设标志。`slingshot_charge` 使用相应的丝质或虚空布握把时直接预置 3 和闪光标志。手动释放要求 `canshoot` 已置真，另一路在第 90 帧超时且已记录的武器仍启用 `aoecharging` 时触发。两路都把充能计数和标志交给 `slingshot_special2`。 | 主模拟。脱装或取消瞄准可退出蓄力。 | [特射提速与转移](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18619-L18674) [蓄力置标](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18797-L18821) [手动放行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18847-L18849) [第 90 帧超时](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18859-L18870) [释放和取消](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18873-L18893) |
| `SGwilson` 特射发射帧 | `slingshot_special2` 进状态只在上一状态有 `aoecharging` 标签时读取 `chargeticks`，缺值按 0。第 4 帧检查手持物、零件技能、最后一格弹药和弹药技能。无计数时执行缓冲动作，有计数时还需手持物的 `aoecharging` 仍启用才调用释放。 | 主模拟。两处都在相应门禁通过且标志为真时，于发射调用前挂亮效。骑乘版与徒步版改变射手姿态表现。 | [进状态读计数](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18682-L18693) [发射帧门禁](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18708-L18762) |
| 武器充能与弹药结算 | 亮效工厂只处理角色表现。`ReleaseChargedAttack` 进入武器回调，另算 `chargedmult` 再发弹，弹弓发射回调才向弹体传递此倍率。魔法增幅特射则在武器发射间设置 `magicamplified`，按弹药分支产生落点表现。 | 相关玩法在主模拟执行。此处的前后两层随射手。 | [[reference/components/aoecharging]] [[reference/prefabs/slingshot_ice_aoe_fx|弹弓 AOE 命中圈]] [主模拟释放回调](../../../raw/current/scripts/components/aoecharging.lua#L219-L231) [蓄力发弹](../../../raw/current/scripts/prefabs/slingshot.lua#L657-L675) [向弹体传参](../../../raw/current/scripts/prefabs/slingshot.lua#L373-L377) [魔法增幅发弹](../../../raw/current/scripts/prefabs/slingshot.lua#L793-L805) |

## 常见陷阱与限制

- 在角色身上看见亮效，只能确认对应状态图分支已执行到发射调用之前。弹药命中、范围结算或动作结果仍要沿各自调用链核实。原版 Walter 依赖表声明两名，但生成来自状态图。`SGwilson_client` 的对应状态处理预测，两个注册名的实际生成语句在 `SGwilson`。[依赖](../../../raw/current/scripts/prefabs/walter.lua#L23-L29) [普通发射](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18551-L18566) [特射发射](../../../raw/current/scripts/stategraphs/SGwilson.lua#L18738-L18754) [普通预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L4853-L4858) [特射预测](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L4914-L4919)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。核验动态注册与挂载、普通连发与两类特射的标志和发射门禁、充能倍率与命中圈边界，以及网络层和显示层的构造与清理接线。
- 未覆盖：后加入对齐、移除前层后的本地后层实际回收时序、骑乘切换和动画包内容。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
