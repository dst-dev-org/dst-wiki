---
title: "洞穴巨虫头部状态图（SGworm_boss_head）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查普通与枯萎洞穴巨虫头部的露头吞食、咀嚼引爆与受控、头吐或送入虫身、潜地退出及腐化替换。"
aliases: ["SGworm_boss_head", "洞穴巨虫头部状态图", "洞穴巨虫吞食", "洞穴巨虫咀嚼炸弹", "洞穴巨虫怎么腐化", "洞穴巨虫钻地"]
tags: [state-machine, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGworm_boss_head.lua", "stategraphs/SGstalker.lua", "stategraphs/commonstates.lua", "prefabs/worm_boss.lua", "prefabs/worm_boss_util.lua", "components/corruption.lua", "entityscript.lua", "stategraph.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴巨虫头部状态图（SGworm_boss_head）

## 快速判断

- `worm_boss_head` 与 `worm_boss_shadow_head` 在主模拟安装 `SGworm_boss_head`，图内名 `worm_boss_head`，初态 `idle`。独立头负责动作和帧，血量、选敌、吞入物品与区段归控制器。头实际露出前的候选收集在控制器一侧，修改入口见 [露头与吞食](#露头与吞食)。[装配](../../../raw/current/scripts/prefabs/worm_boss.lua#L847-L863)、[图定义](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L847)、[生成接线](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L537-L573)
- 查炸弹与致晕食物，看 [咀嚼、吐出与送入虫身](#咀嚼吐出与送入虫身) 中 `eat` 的第 12 帧。查暗影变体的实际替换看 [腐化转换](#腐化转换) 中 `stalker_corruption_pre` 的动画完成分支。[咀嚼时点](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L222-L267)、[腐化替换](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L780-L801)
- 虫头可因 `worm_boss_move` 退出并让身体段接手。`attacked`、电击和死亡的处理按当前状态标记分别放行。读帧以当前状态进入起算，晕眩分支还读取经过的秒数。[全局事件](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L34-L84)、[第 7 帧交接](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L409-L440)、[受控计时](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L615-L643)

## 关键流程

### 露头与吞食

1. 主体的 `EmergeHead` 在存活且非 instant 时，先从起始土堆位置执行 `CollectThingsToEat`。普通物品按 2 加目标物理半径检查距离，受物品栏容量约束。生物路线还要求有 SG、当前未处于 `knockback` 且更近（1.5 加半径）。进入该近距分支时，先把原为 `nil` 的控制器字段 `inst.devoured` 初始化为空表，再判断是否插入条目。玩家或 `devourable` 收到即时 `devoured` 事件，最小生命原为 0 时临时提高到 1，靠 `newstate` 恢复。其余生物若可替代，则转移仍持久化的物品、移除实体并记空占位。带 `irreplaceable` 且同时缺少 `player`、`devourable` 标签的生物会被保留，跳过插入和击退，但仍置 `ate` 与本轮局部 `devoured`。因此若整轮只对这种生物进入近距分支，新建的表保持为空。整轮未进入生物近距分支时，原为 `nil` 的字段仍为 `nil`。[候选与消费](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L417-L501)、[生命下限恢复](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L400-L411)、[距离常量](../../../raw/current/scripts/tuning.lua#L8386-L8388)、[露头调用](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L537-L554)
2. 有食物或当前无需移动时，生成独立头并可进入 `emerge`。入场用 `{ ate, hasfood, dead, loading }` 分流。`ate` 为真即播 `emerge_eat`，包括上一步只置标记的近距分支。`ate` 为假但有食物播 `emerge_full`，空头播 `head_idle_pre`。加载且死亡会直接转 `death_loop`，正常重建且无食物直接用 `idle`。若应继续移动且无食物，区段继续走移动路径。[出头与续行](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L537-L605)、[状态入场](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L104-L127)
3. `emerge` 收到 `animqueueover` 后根据死亡、有食物或空头分别转 `death`、`eat` 或 `idle`，先标 `safeexit`。其它退出由 `onexit` 尝试从头吐出，已有的电击动画任务同时取消。空头在第 8 帧可启用全局电击切换，有食物的两套动画分别在第 12／28 帧放行状态内电击处理。[电击窗口与退出](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L129-L187)

### 咀嚼、吐出与送入虫身

| 状态／时点 | 读写对象及结果 |
|---|---|
| `eat` 第 12 帧 | 从头所在区段选起始或结束土堆为引爆目标，暂开控制器爆炸弱点并禁用各土堆的 `explosiveresist`。遍历主体物品栏，优先引爆燃烧中的 `explosive` 或有 `ExplodeOnChew` 的物品。普通型咀嚼 `mandrake`、`cookedmandrake` 或 `shroombait` 时消耗一份并置晕，枯萎型跳过这一食物分支。遍历结束关弱点，有爆炸才播附加效果。置晕转 `stun_pre`，`eat` 的非安全退出会尝试从头吐出。否则销毁非 `irreplaceable` 的入栏物，并用 `ChewAll` 处理仍由本虫吞噬的实体。[帧与退出](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L190-L268)、[易伤挂接](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1518-L1532)、[咀嚼判定](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L149-L189) |
| `eat` 动画队列完成 | `has_big_food` 取本次入状态时 `devoured` 有无条目，有条目的首次入场设三轮。轮数用尽后，`has_big_food` 为真且虫尾存在才转 `swallow`。否则，若 `has_big_food` 为真或队列结束时物品栏仍有东西，先转 `spit`。物品栏已空且本次入状态没有生物记录时，才按摄入热量产生的 `chews > 1` 继续循环。其余从嘲讽或待机中随机选一个。[循环与分支](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L190-L211)、[完成分派](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L285-L314)、[热量与轮数](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L426-L450)、[轮数计算](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L498-L501) |
| `spit`／`swallow` | 头吐第 22 帧调用 `SpitAll`，动画完转 `taunt`。吞入第 13、16、18、20 帧再 `ChewAll`，退出时把后续交给 `Digest`。`Digest` 找到离头最近、没有独立头的区段标为等待，之后区段按鼓包推进，最后向已有虫尾发送 `spit`。[头吐与吞入](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L319-L374)、[消化起点](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L299-L319)、[区段和尾部分派](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1141-L1177) |
| `stun_pre` 到 `stun_pst` | 开始先记 `stun_t0`，进入 `stun_idle` 后每段循环动画长检查一次。循环在经过时长达到 `GetStaggerTime() - 1` 后才转收尾，受击状态 `stun_hit` 用同一时钟决定回循环还是收尾。常量为 6 秒，已狂暴的枯萎型为 2 秒，实际窗口还经过动画与打断测试。[时钟和常量选择](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L4-L32)、[stun 状态](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L585-L725)、[普通常量](../../../raw/current/scripts/tuning.lua#L8391-L8392)、[枯萎常量](../../../raw/current/scripts/tuning.lua#L9698-L9701) |

### 潜地、受击与死亡

- `worm_boss_move` 仅在当前图没有 `busy` 或 `move` 时进入 `move`。第 7 帧清区段的独立头和起始土堆的腐化转发、改为移动状态，再以 `1/30` 秒步长预推进约 `0.3` 秒，随后清控制器的头并移除独立头。[事件门](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L73-L77)、[退场与预推进](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L409-L440)
- 土堆转伤时可给对应头派 `attacked`。头只在非 `busy` 或有 `caninterrupt` 时切入 `hit`／`stun_hit`。普通土堆电击可以派 `sync_electrocute`，全局处理在非忙，或有 `hit`／`canelectrocute` 且尚非 `electrocute` 时切状态；某些进食状态还在当前状态内处理该事件。电击循环计时结束播放退出动画，再回 `idle`。[土堆转发](../../../raw/current/scripts/prefabs/worm_boss.lua#L1207-L1250)、[受击与电击事件门](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L56-L71)、[受击与电击状态](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L443-L491)、[进食状态的电击](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L271-L284)
- 控制器死亡可以通知独立头播 `death`，或让新建的头进入 `death_loop`。普通缓冲 `PushEvent` 缺事件数据时，SG 会补事件表，头图据其中 `loop` 决定入口。`death` 尝试原地吐出被吞对象，再转 `death_loop`；动画完看到区段剩至多一块时进入 `death_ended` 并通知主体结算，头自己的末尾动画负责移除。主体也可从区段死亡进度先发收尾。[主体通知](../../../raw/current/scripts/prefabs/worm_boss.lua#L277-L295)、[重建与通知](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L912-L954)、[普通事件入队](../../../raw/current/scripts/entityscript.lua#L1330-L1348)、[补事件数据](../../../raw/current/scripts/stategraph.lua#L392-L399)、[头图死亡入口](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L36-L54)、[头图完成](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L494-L569)、[区段完成](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L1385-L1394)

### 腐化转换

1. 织影者 NPC 的 `SGstalker` 在 `perform_corrupt_pre` 解析土堆的重定向，向实际目标即时发 `stalker_corruption_stun` 并缓存该目标。进入 `perform_corrupt_loop` 后，第 19 帧在 `firstrevive` 为假且缓存目标仍有效时即时发 `startcorruption`。首轮或仍有对白时会延后执行。[NPC 事件](../../../raw/current/scripts/stategraphs/SGstalker.lua#L230-L237)、[NPC 定身与执行](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1704-L1779)、[土堆转发](../../../raw/current/scripts/prefabs/worm_boss_util.lua#L529-L573)
2. `corruption` 组件另有一条路径。选择和执行都检查资格并解析重定向，但取消时向选择阶段保存的原目标发 `interruptcorruption`。原目标为土堆时，取消事件发给土堆。头部的定身事件让原控制器无敌，只有头图处于定身状态且实际收到中断事件时，才经这一分支播退场、回待机并退出无敌。[组件选择、取消及执行](../../../raw/current/scripts/components/corruption.lua#L97-L135)、[共用定身事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L3014-L3022)、[头图定身、中断和继续](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L727-L756)
3. `stalker_corruption_pre` 重新设控制器无敌，第 26 帧触发换色。动画完成后以当时旧头的位置和朝向初始化 `worm_boss_shadow`，调用两边控制器自定义的 `OnSave`／`OnLoad`。有待生成落点则转交落点，原虫超过一个区段时才转交区段起终点。读到区段数组且无待生成落点时，末区段才重建独立头。只有这次加载已建出独立头，才立刻给新头进入 `stalker_corruption_pst`，该状态第 10 帧推进换色，完成后转 `taunt`。处理末尾移除普通控制器。两型生命与重建条件见 [[reference/prefabs/worm_boss#袭击波与腐化替换|控制器的腐化替换]]。[腐化前后状态](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L758-L844)、[保存字段](../../../raw/current/scripts/prefabs/worm_boss.lua#L359-L402)、[读档决定头部](../../../raw/current/scripts/prefabs/worm_boss.lua#L423-L469)

## 常见陷阱与限制

- 修改土堆的受击入口与修改虫头的受击状态作用不同。土堆负责把命中交给控制器，虫头帧随后决定动作表现与中断。直接给虫头发 `attacked` 只走其事件门，不触发主体生命结算。[土堆入口](../../../raw/current/scripts/prefabs/worm_boss.lua#L1274-L1300)、[头图事件](../../../raw/current/scripts/stategraphs/SGworm_boss_head.lua#L56-L71)

## 验证记录

- 源码审阅：Steam buildid 26474873，核对两个宿主、状态和事件、吞食至区段消化、伤害开关、潜地交接、尾部与死亡事件、腐化替换。
- 未覆盖：实际动画资源、存档时处于不同吞吐帧的运行表现，以及每个可吞实体自己的 `devoured` 消费实现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
