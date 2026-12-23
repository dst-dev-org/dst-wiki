---
title: 恐怖之眼与双子魔眼行为树（eyeofterrorbrain）
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 恐怖之眼与双子的共享行为树，查补随从、点名、冲撞与啃咬的候选顺序，及拉位、转向和状态图执行门禁。
aliases: [eyeofterrorbrain, 恐怖之眼 AI, 双子魔眼 AI, 恐怖之眼召小眼条件, 双子招式优先级, 恐怖之眼选敌]
tags: [mechanism, ai, event]
dst_build: "steam-buildid:27519578"
sources: [brains/eyeofterrorbrain.lua, prefabs/eyeofterror.lua, stategraphs/SGeyeofterror.lua, behaviours/faceentity.lua, behaviours/leash.lua, behaviours/wander.lua, behaviourtree.lua, components/knownlocations.lua, brain.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 恐怖之眼与双子魔眼行为树（eyeofterrorbrain）

## 快速判断

- 三个主体分别安装同一 Brain。主模拟先安装 SG，再 `SetBrain`。Brain 运行时挑招并发事件，实际出招由 [[reference/stategraphs/SGeyeofterror#事件门禁与排队|SG 的事件门禁]] 决定。协调器管双子合计生命与入退场，见 [[reference/prefabs/eyeofterror|工厂与协调器]]。[装配](../../../../raw/current/scripts/prefabs/eyeofterror.lua#L443-L454) · [根节点](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L103-L129)
- 优先查 `ShouldUseSpecialMove`。按补蛋、随从点名、冲撞、嘴形啃咬依次试选。目标从宿主 combat 读取，队伍数量从各自 commander 读取。[候选顺序](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L21-L81)
- 派发招式会清上次缓存的拉位点。计算新拉位点时即起 `leash_cd`，即使没目标或已接近拉位点。[缓存](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L83-L120) · [Leash 的候选判断](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28)
- Brain 和 SG 的条件各有读取时点。替换变体配置时，首次出招还受工厂的初始计时影响，常规冷却由对应 SG 入态写入。[初始计时](../../../../raw/current/scripts/prefabs/eyeofterror.lua#L393-L399) · [状态门禁](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L42-L75)

## 关键流程

### 装配、启动与选敌

- `SetBrain` 保存构造器，实体当前入 limbo、休眠或待判休眠时推迟新建。实际启动走 `_Start_Internal → OnStart → BrainManager → OnInitializationComplete`。初始化把当前位置投到地平面，以不覆盖既有值的方式写入 `spawnpoint`。同一实体 `RemoveFromScene` 时停脑停图，`ReturnToScene` 按休眠检查尝试重新启用，`flyback` 入态另更新 `spawnpoint`。[安装](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) · [启停](../../../../raw/current/scripts/entityscript.lua#L348-L409) · [启动与登记](../../../../raw/current/scripts/brain.lua#L206-L235) · [位置记录](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L132-L137) · [不覆盖参数](../../../../raw/current/scripts/components/knownlocations.lua#L61-L69) · [返场位置](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L1069-L1076)
- 选敌来自宿主 combat。工厂设置 1 秒的重选回调，围绕 `spawnpoint` 搜筛合格玩家或史诗目标，在自身近处择目标；保持目标还要满足 combat 的可选性及距 `spawnpoint` 严格小于 20（没记录时略过距离检查）。挨打时，攻击者不在自家名册且旧目标缺失或离远时会尝试改追并给随从分享；冲撞卡住、原目标不在近距时有另一条尝试换目标路径。[挂载](../../../../raw/current/scripts/prefabs/eyeofterror.lua#L364-L374) · [候选及受击](../../../../raw/current/scripts/prefabs/eyeofterror.lua#L79-L170)

### 决策与事件执行

根和内部的 `PriorityNode` 都设 `0.5` 秒重评周期。优先节点按序找首个 `SUCCESS` 或 `RUNNING` 分支，后续访问可沿用正在运行的分支，因而这个周期是优先级重评参数。`WhileNode` 用并行节点的前置条件包住子树。宿主状态有 `charge` 时，该前置条件失败，该树的挑招和走位均让位给 SG。[树定义](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L103-L129) · [重评](../../../../raw/current/scripts/behaviourtree.lua#L533-L557) · [选中与续访](../../../../raw/current/scripts/behaviourtree.lua#L582-L638) · [条件组合](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) · [WhileNode](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)

| 优先级／动作 | Brain 提名条件 | 执行与继续条件 |
|---|---|---|
| 补蛋 `spawnminieyes` | 无 `spawneyes_cd`，commander 在册数小于宿主目标数。目标数为无 combat 目标 1，有目标眼形 2、有目标嘴形 4，三个变体共用。蛋在册时也占计数 | SG 依当时形态选落蛋或吐弹，忙时可记待办。嘴形循环每次投出后再核在册是否能继续，变体的 `_mouthspawncount` 另限制抽样次数。[提名](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L21-L28) · [名额](../../../../raw/current/scripts/prefabs/eyeofterror.lua#L204-L211) · [常量](../../../../raw/current/scripts/tuning.lua#L6408-L6410) · [实际登记和续投](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L603-L639) |
| 点名 `focustarget` | 无 `focustarget_cd`、有 combat 目标，名册至少 `EYEOFTERROR_MINGUARDS_PERSPAWN`（2） | 状态图可排队。动作第 10 帧重看当前目标和名册，只给具有 `FocusTarget` 的单位下达点名。[提名](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L59-L68) · [排队](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L69-L75) · [点名](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L697-L748) |
| 冲撞 `charge` | 无 `charge_cd` 且有目标，平方距离严格大于最小值、严格小于最大值，默认开区间 `(0, 196)` | 此处两形态都可选。SG 接收时读当时的目标、生命、冻结、睡眠和忙碌状态，入预备态才起常规冷却，再按形态分段。[提名](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L45-L57) · [平方参数](../../../../raw/current/scripts/tuning.lua#L6399-L6402) · [接招](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L60-L67) · [预备与分段](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L237-L292) |
| 啃咬 `chomp` | `sg.mem.transformed` 为真且有目标，平方距离严格小于 `EYEOFTERROR_ATTACK_RANGE² + 0.01`（默认 9.01） | 仅前面均未选中时提名。状态图再查当时能否入态，第 25 帧按施术者自身位置重新筛选可命中的目标。[提名](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L30-L43) · [接招](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L51-L58) · [实际范围](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L134-L159) · [命中帧](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L861-L874) |
| 拉开距离 `Leash` | 没选到招式且进入分支时无 `leash_cd`。首次取点用“目标位置＋朝自身方向 7 单位”，无目标则取自身位置，并起 3 秒计时 | `IfNode` 在子分支结束前无须再次通过前置计时门。`Leash` 初访目标点严格近于 0.5 时判失败，否则进入 `RUNNING`；之后仍超 0.5 则调用 locomotor 去该点，进入范围时 `SUCCESS`。内部还有清缓存后备动作。[缓存与树](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L83-L120) · [Leash 节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L60) · [IfNode](../../../../raw/current/scripts/behaviourtree.lua#L780-L789) |
| 转向与游荡 | 后备并行组先跑 `FaceEntity` 再跑 `Wander`。面向对象是当前 combat 目标，游荡围绕 `spawnpoint`，距离参数 30，最短等待参数 6 秒 | 面向要求目标仍有效且还是 combat 目标，仅 `canrotate` 态转向。并行节点遇首个子节点失败即返回，因此面向找不到目标时，同一次访问不会再启动后面的游荡节点。[宿主节点](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L9-L19) · [后备组](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L122-L129) · [面向](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L55) · [游荡参数](../../../../raw/current/scripts/behaviours/wander.lua#L8-L34) · [并行访问](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) |

招式分支中的两个 `ActionNode` 先清拉位缓存再 `PushEvent`，节点返回 `SUCCESS` 只表示动作函数执行过，事件仍须过 SG 门禁。冲撞和啃咬被拒时这次请求可落空；补蛋和点名另有状态图待办。[派发](../../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L103-L113) · [节点返回](../../../../raw/current/scripts/behaviourtree.lua#L259-L267) · [事件排入 SG](../../../../raw/current/scripts/entityscript.lua#L1312-L1345) · [接招与待办](../../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L42-L75)

## 验证记录

- 同版静态核对主模拟装配和启动、选敌与动作优先级、事件门禁、拉位及转向游荡的继续条件。
- 未覆盖引擎寻路质量、实测重评频率和所有受击换目标组合。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
