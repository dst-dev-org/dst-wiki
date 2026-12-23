---
title: "装备台词的网络代理"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪露西斧、暗影槌、暗影收割者与 W.A.R.B.I.S. 头戴齿轮的台词索引、接收目标和清理时机。"
aliases: ["lucy_classified", "shadow_battleaxe_classified", "voidcloth_scythe_classified", "wagpunkhat_classified", "装备台词同步", "装备说话接收目标"]
tags: [prefab, network, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lucy_classified.lua", "prefabs/shadow_battleaxe_classified.lua", "prefabs/voidcloth_scythe_classified.lua", "prefabs/wagpunkhat_classified.lua", "prefabs/lucy.lua", "prefabs/shadow_battleaxe.lua", "prefabs/voidcloth_scythe.lua", "prefabs/hats.lua", "components/sentientaxe.lua", "components/talker.lua", "components/container.lua", "components/inventoryitem.lua", "stringutil.lua", "netvars.lua", "entityscript.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 装备台词的网络代理

## 快速判断

- **职责与适用。** 四个注册都是装备创建的隐藏网络实体。主模拟写台词和音效索引，收到代理的客户端通过父装备的 `talker` 显示台词。
- **优先使用。** 走具体宿主的选句入口以保留冷却、持有者或阵营条件。排查谁收到台词时，从各宿主调用 `SetTarget` 的位置查起。
- **重要副作用。** 四个代理都以装备为父实体，收件人由 `Network:SetClassifiedTarget` 单独设置。装备仍在同一个父子关系中时，收件人可以变化。
- **修改边界。** 拾放、穿脱与停止台词各用自己的入口。暗影收割者卸下只取消宿主的台词任务，W.A.R.B.I.S. 头戴齿轮卸下还显式调用代理的 `ShutUp`。

## 注册与构造

四个独立 Lua 文件各以 `Prefab(..., fn)` 注册。构造均添加 `SoundEmitter`、`Network` 和 `CLASSIFIED` 标签，再隐藏实体。仅主模拟添加用于跟随父实体休眠的 `Transform`，并设置 `persists = false`。宿主在主模拟的构造分支生成代理，将其 `entity` 挂到宿主、设置 `_parent`，以 `SetTarget(nil)` 初始化。

| 注册名 | 工厂与注册 | 宿主与生成位置 |
|---|---|---|
| `lucy_classified` | [构造与注册](../../../raw/current/scripts/prefabs/lucy_classified.lua#L97-L140) | 露西斧 `lucy` 在 `SetPristine` 和非主模拟早退后，经 `sentientaxe` 挂载之后生成。[宿主构造](../../../raw/current/scripts/prefabs/lucy.lua#L181-L192) |
| `shadow_battleaxe_classified` | [构造与注册](../../../raw/current/scripts/prefabs/shadow_battleaxe_classified.lua#L124-L170) | 暗影槌 `shadow_battleaxe` 在 `SetPristine` 和非主模拟早退后初始化等级，再生成代理。[宿主构造](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L764-L781) |
| `voidcloth_scythe_classified` | [构造与注册](../../../raw/current/scripts/prefabs/voidcloth_scythe_classified.lua#L99-L142) | 暗影收割者 `voidcloth_scythe` 在 `SetPristine` 和非主模拟早退后生成代理，随后另建持握特效。[宿主构造](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L427-L444) |
| `wagpunkhat_classified` | [构造与注册](../../../raw/current/scripts/prefabs/wagpunkhat_classified.lua#L103-L146) | `MakeHat("wagpunk")` 选用 `fns.wagpunk`。头戴齿轮 `wagpunkhat` 的 `talker` 在 `simple` 的公共初始化中挂载，代理由 `fns.wagpunk` 的主模拟分支生成。[帽子注册](../../../raw/current/scripts/prefabs/hats.lua#L8373) [工厂选择](../../../raw/current/scripts/prefabs/hats.lua#L7210-L7213) [公共初始化](../../../raw/current/scripts/prefabs/hats.lua#L205-L215) [生成](../../../raw/current/scripts/prefabs/hats.lua#L4608-L4636) |

表中的简中名来自宿主的 `STRINGS.NAMES.LUCY`、`SHADOW_BATTLEAXE`、`VOIDCLOTH_SCYTHE`、`WAGPUNKHAT`。本页标题描述代理的职责，代理自身用注册名定位。[露西斧](../../../raw/current/scripts/languages/chinese_s.po#L347620-L347622) [暗影槌](../../../raw/current/scripts/languages/chinese_s.po#L352040-L352042) [暗影收割者](../../../raw/current/scripts/languages/chinese_s.po#L354165-L354167) [头戴齿轮](../../../raw/current/scripts/languages/chinese_s.po#L354250-L354252)

## 台词写入、复制与消费

1. 露西斧、暗影槌、暗影收割者各写两个 `net_smallbyte`（`string_list`、`string_id`）和一个 `net_tinybyte`（`sound_override`）。头戴齿轮写单个 `net_smallbyte`（`string`）和 `sound_override`。四者都最后写 `sound_override` 触发 `saydirty`，未命中指定声音时写声音表长度加一作为非零标记。每句先在主模拟执行 `sound_override:set_local(0)`，取消旧超时并安排 1 秒后再次执行本地清理。该超时操作保留文本索引，也不发同步或 dirty 事件。 [露西写入](../../../raw/current/scripts/prefabs/lucy_classified.lua#L42-L59) [暗影槌写入](../../../raw/current/scripts/prefabs/shadow_battleaxe_classified.lua#L62-L82) [暗影收割者写入](../../../raw/current/scripts/prefabs/voidcloth_scythe_classified.lua#L44-L61) [头戴齿轮写入](../../../raw/current/scripts/prefabs/wagpunkhat_classified.lua#L45-L65) [netvar 语义](../../../raw/current/scripts/netvars.lua#L44-L57)
2. 非主模拟的 `OnEntityReplicated` 从 `entity:GetParent()` 找宿主并调用 `AttachClassified`，缺父实体时打印诊断。监听通过零延时静态任务注册，注册后立刻读一次当前值。主模拟在 `SetTarget` 中设置网络目标，同时按 `target == nil or target == ThePlayer` 决定本机是否监听。主机的本地监听因此能收到无定向台词和对本机玩家的台词，远程端走收到实体后的监听路径。 [露西路由](../../../raw/current/scripts/prefabs/lucy_classified.lua#L62-L92) [暗影槌路由](../../../raw/current/scripts/prefabs/shadow_battleaxe_classified.lua#L85-L119) [暗影收割者路由](../../../raw/current/scripts/prefabs/voidcloth_scythe_classified.lua#L64-L94) [头戴齿轮路由](../../../raw/current/scripts/prefabs/wagpunkhat_classified.lua#L68-L98)
3. 有父装备且解析出有效台词时，代理将 `nobroadcast` 设为 `true` 调用父装备的 `talker:Say`。`talker` 仍检查本端说话门禁，`ontalk` 和 `donetalking` 驱动宿主的本地声音。四个宿主仅在非专服构造时创建本地声音实体并订阅这两个事件。专服仍执行写入和网络 target 的逻辑，`nil` target 也满足主模拟的监听判断。 [说话门禁](../../../raw/current/scripts/components/talker.lua#L267-L294) [播放事件](../../../raw/current/scripts/components/talker.lua#L193-L218) [结束事件](../../../raw/current/scripts/components/talker.lua#L236-L245) [露西声音挂载](../../../raw/current/scripts/prefabs/lucy.lua#L165-L175) [暗影槌声音挂载](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L741-L757) [暗影收割者声音挂载](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L411-L422) [头戴齿轮声音挂载](../../../raw/current/scripts/prefabs/hats.lua#L4225-L4237)

### lucy_classified

主模拟的 `SentientAxe:Say` 接收 `STRINGS.LUCY` 子表，可先排延时任务，实际写入时选一个随机句号，并透传可选音效。客户端用两个索引查表，`GetTalkSound` 查不到覆盖值时，宿主使用自己的 `lucytalk_LP` 循环声。[发言入口](../../../raw/current/scripts/components/sentientaxe.lua#L148-L163) [解码与可选音效](../../../raw/current/scripts/prefabs/lucy_classified.lua#L20-L35) [宿主播放与结束](../../../raw/current/scripts/prefabs/lucy.lua#L107-L118)

入库存时，如果直接持有者有 `inventoryitem.owner`，就用那一层的主人作 target，否则回退到直接持有者。露西还监听当前容器的再次入库存、掉落和移除，前两类事件重算目标，移除清理监听。露西自身掉落时解除容器监听并将 target 恢复为 `nil`。迁移中的 owner 令宿主暂时忽略说话，0.2 秒后解除。[容器监听与切换](../../../raw/current/scripts/prefabs/lucy.lua#L43-L81) [宿主事件接线](../../../raw/current/scripts/prefabs/lucy.lua#L194-L205)

### shadow_battleaxe_classified

主模拟的常规说话按触发类型冷却，随后按情况和等级找子表。史诗击杀／升级走独立选句，两个入口都传当前等级的声效。代理解码后按本端 `ThePlayer` 替换 `mortal`，按 `max(3, #string/10)` 秒显示（`#string` 为 Lua 字符串字节数），饥饿台词的三个指定子表会用 `noanim` 参数触发宿主的抖字任务。声音索引查不到时代理随机选择声效，宿主在说话结束时停声并取消抖字。[主模拟选句](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L609-L654) [饥饿台词表](../../../raw/current/scripts/prefabs/shadow_battleaxe_classified.lua#L1-L17) [解码](../../../raw/current/scripts/prefabs/shadow_battleaxe_classified.lua#L40-L55) [文本替换依据](../../../raw/current/scripts/stringutil.lua#L645-L647) [本地播放与清理](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L556-L583)

入库存回调把收到的直接 `owner` 原样用作 target。放入容器时传的是该容器实体。宿主掉落时将 target 设回 `nil`。穿脱另外控制宿主的周期台词任务：装备时要求等级大于 1，卸下取消任务。 [回调接线](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L832-L833) [target 写入](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L685-L694) [容器传参](../../../raw/current/scripts/components/container.lua#L532-L547) [库存回调](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360) [穿脱调用](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L46-L75) [说话任务](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L657-L664)

### voidcloth_scythe_classified

装备给带 `player_shadow_aligned` 标签的持有者时，宿主将 target 指向该持有者并安排首句。周期台词和收割调用经过 `SayRandomLine`，写入前再次要求传入的持有者／执行者有该标签且代理存在。卸下时 `ToggleTalking(false, owner)` 取消宿主的待说任务，仍保留上次 target，也没有给当前台词发送终止。代理代入本端 `mortal`，无音效覆盖时从自己的声音表随机选择，宿主在说话完成时停声。[装备和定时入口](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L143-L198) [收割调用](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L225) [客户端解码](../../../raw/current/scripts/prefabs/voidcloth_scythe_classified.lua#L19-L37) [本地声音](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L40-L48)

### wagpunkhat_classified

宿主把 `STRINGS.WARBIS` 的单句排在 0.5 秒延时任务中，替换待说句时先取消旧任务。装备时将 target 设置为佩戴者。卸下调用 `ShutUp()`，取消待说任务并清 `_wearer`，代理的网络 target 仍保留。代理 `ShutUp()` 用 `sound_override:set(0)` 写入同步零值，收到零值的 dirty 回调令父装备的 `talker:ShutUp()`。非零值按单句索引查表，声音查表后备选为 W.A.R.B.I.S. 的循环声。帽体自身的 `_wearer`、`_target`、`_synch` 走另一条界面数据链。[排句与声音读取](../../../raw/current/scripts/prefabs/hats.lua#L4178-L4204) [装备写入](../../../raw/current/scripts/prefabs/hats.lua#L4471-L4473) [卸下收尾](../../../raw/current/scripts/prefabs/hats.lua#L4514-L4520) [解码与清零接口](../../../raw/current/scripts/prefabs/wagpunkhat_classified.lua#L23-L65) [Talker 停止](../../../raw/current/scripts/components/talker.lua#L298-L305) [独立界面数据](../../../raw/current/scripts/prefabs/hats.lua#L4618-L4625)

## 关联机制导航

| 对象 | 用途、端与条件 | 入口 |
|---|---|---|
| `talker` | 文本显示和说话事件在父装备上处理。台词代理的网络字段保存的是表索引。 | [[reference/components/talker#say-的输入门禁与消息路径|Talker 说话门禁]] |
| `sentientaxe` | 露西的主模拟选句与延时调度；代理负责把选出的句子传给消费端。 | [[reference/components/sentientaxe#关键接口|露西选句入口]] |
| 装备宿主 | 装备属性、获取和其余特效各归宿主页。 | [[reference/prefabs/lucy|露西斧]]、[[reference/prefabs/shadow-battleaxe|暗影槌]]、[[reference/prefabs/voidcloth_scythe|暗影收割者]]、[[reference/prefabs/hats-armor|防护与战斗帽]]、[[reference/prefabs/hats|帽子跟随层与帽灯]] |

## 清理与限制

- 主模拟移除宿主时明确移除代理；非主模拟移除宿主时把代理的 `_parent` 清空，解绑代理的 `onremove` 监听后清宿主引用。若客户端先失去代理，宿主收到代理的 `onremove` 时调用 `DetachClassified`。显式移除实例时还会清事件回调与待执行任务。 [露西](../../../raw/current/scripts/prefabs/lucy.lua#L19-L38) [暗影槌](../../../raw/current/scripts/prefabs/shadow_battleaxe.lua#L20-L39) [暗影收割者](../../../raw/current/scripts/prefabs/voidcloth_scythe.lua#L14-L33) [头戴齿轮](../../../raw/current/scripts/prefabs/hats.lua#L4154-L4174) [实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754)
- 台词超时清理、主动停止和切换网络目标各自走独立分支。确认新的接收对象时，先查该装备真正调用 `SetTarget` 的事件，再查该端是否能从索引取到文本。

## 验证记录

- 源码审阅。Steam buildid `26797476`，覆盖四个注册、宿主创建与挂接、台词写入与消费、目标切换和分端回收。定向核对 `strings.lua` 和简中 `.po` 的注册名称键及上述宿主简中名。
- 待先导。暗影阵营标签的技能树来源、玩家通用控制与预测。台词编码的跨语言运行与迁移观感留待实测。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
