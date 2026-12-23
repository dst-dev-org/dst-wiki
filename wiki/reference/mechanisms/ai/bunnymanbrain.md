---
title: "兔人与吸血兔行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "比较普通兔人和吸血兔何时追击、撤退、回兔屋及游荡，并区分选中 GOHOME 与实际入屋。"
aliases: ["bunnymanbrain", "vampirebunnybrain", "兔人回巢", "兔人低血撤退", "吸血兔追击"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/bunnymanbrain.lua", "brains/vampirebunnybrain.lua", "prefabs/bunnyman.lua", "stategraphs/SGbunnyman.lua", "entityscript.lua", "brain.lua", "behaviourtree.lua", "behaviours/chaseandattack.lua", "behaviours/doaction.lua", "components/spawner.lua", "components/knownlocations.lua", "bufferedaction.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔人与吸血兔行为树

## 快速判断

- **职责与适用**。[[reference/prefabs/bunnyman|兔人]]主模拟默认装 `bunnymanbrain`，万圣夜吸血形态换成 `vampirebunnybrain`。`SetBrain` 停止旧实例。休眠、待进入休眠或已被移出场景时先保存构造函数，实际启动后才走对应 `OnStart`。两种 Brain 将攻击和动作时序交给[[reference/stategraphs/SGbunnyman|兔人状态图]]。[装配](../../../../raw/current/scripts/prefabs/bunnyman.lua#L678-L686)、[切换](../../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L434)、[实例切换](../../../../raw/current/scripts/entityscript.lua#L1129-L1142)、[启动](../../../../raw/current/scripts/brain.lua#L206-L218)
- **优先入口**。普通兔人先处理恐慌和追击，再考虑酸雨、交易、觅食、跟随和白昼归巢。吸血兔在非白昼归巢，步行追击和跑步追击有各自门禁。[普通树](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L162-L196)、[吸血树](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L35-L58)

## 关键流程

### 普通兔人

| 从高到低 | 触发和行为 | 后续与证据 |
|---|---|---|
| 恐慌、低血撤退 | 先尝试受惊、被作祟、受火焰伤害、电栏回避。生命比例严格小于 `BUNNYMAN_PANIC_THRESH` 的 .333 时，还尝试从带 `scarytoprey` 标签的候选逃开。 | 低血仅开启这个逃跑分支。分支无法运行时，仍可继续评估追击。[恐慌与低血](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L162-L179)、[阈值](../../../../raw/current/scripts/tuning.lua#L2388-L2394) |
| 追击、躲避威吓、屋火 | `ChaseAndAttack` 排在装备威吓的逃跑节点和近处房屋着火恐慌之前。主动追击参数为 10 秒、30 距离单位。 | 追击节点尝试向当前 `combat.target` 移动和出手，达到距离或持续时间门槛会放弃。命中和未命中事件都会清除本轮追击计时起点。[配置](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L20-L30)、[顺序](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L176-L186)、[屋火](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L115-L122)、[追击节点](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L53)、[放弃条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L114) |
| 酸雨归巢 → 面向交易者 → 找食物 | 酸雨可在跟随之前尝试归巢。正尝试交易的玩家由 `trader` 检测，之后才看进食。先找库存中能吃的食物，无合适库存物品时再查最近进食时间与地面候选，排除曼德拉草、场景外或不可触及的食物，要求物品至少存在 8 秒且落在可通行点。 | 忙碌时不从觅食回调提交 `EAT`。有候选时返回缓冲动作，实际消费等状态图第 20 帧。[交易和觅食](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L26-L91)、[顺序](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L185-L189)、[进食帧](../../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L229-L251) |
| 跟随领袖 → 洞穴白昼归巢 → 限距、游荡 | 有领袖时尝试跟随。后面的白昼归巢额外要求没有 `beardlord` 标志。两条归巢共用 `GoHomeAction`，要无领袖、无当前战斗目标，且家有效、未着火、无 `burnt` 标签。 | `beardlord` 可以挡住白昼条目，酸雨条目依然会尝试共用归巢。无领袖且家有效时，最后的限距和游荡取这个家的位置。[有效归巢条件](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L94-L113)、[游荡中心](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L124-L134)、[优先级](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L185-L196) |

### 吸血兔

| 从高到低 | 触发和行为 | 后续与证据 |
|---|---|---|
| 评估入口 | 外层 `WhileNode` 在没有 `jumping` 状态标签时评估下面的子树。 | 扑击结束位移时会移除该标签，提前离开由状态的 `onexit` 管理物理覆盖。[Brain 门禁](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L35-L55)、[扑击清理](../../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L501-L533) |
| 走路／跑步追击 | 有目标、没有 `running` 状态标签且 `hn_walk_t0` 为空或年龄不超过 3 秒，先用允许走路的 `ChaseAndAttack`。它让位且战斗未冷却时尝试不带走路参数的追击节点，请求跑步。两者参数均为 30 秒、30 距离单位。 | `hn_walk_t0` 起于带战斗目标进入 `hn_walk`，运动状态超时重入时可继承。计时起点是带着目标进入步行循环。移动意图和是否实际扑到由状态图及战斗结算处理。[参数](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L5-L7)、[门禁](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L35-L51)、[时钟](../../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L326-L350)、[移动请求](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L84-L100) |
| 非白昼回屋 → 游荡 | 当 `iscaveday` 为假时尝试归巢，仍要求无战斗目标且房屋有效、未着火、无烧焦标签。剩下是取 `knownlocations` 中 `home` 点游荡。 | 初始化完成时仅在 `knownlocations` 尚未记录 `home` 坐标时写入自身位置，已有游荡参考坐标会保留。归巢动作从 `homeseeker.home` 取房屋实体。房门放出时机由[[reference/prefabs/rabbithouse#出门归巢与重生|兔屋]]负责。[回屋检查](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L17-L29)、[顺序与中心](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L49-L63)、[保留已有坐标](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) |

### 从候选到归巢

1. **优先级重评。** 普通根和吸血树的两个优先级节点都配置 .5 秒。重评从靠前的节点开始，首个运行或成功的分支获选。两次重评之间可以继续访问当前运行节点。`WhileNode` 在被访问时会重查条件。普通归巢写在 `WhileNode` 调用尾部的 `1` 是第四实参，当前构造只读取前三项，计时看根的 .5 秒。[普通配置](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L185-L196)、[吸血配置](../../../../raw/current/scripts/brains/vampirebunnybrain.lua#L35-L58)、[优先级实现](../../../../raw/current/scripts/behaviourtree.lua#L582-L633)、[WhileNode 构造](../../../../raw/current/scripts/behaviourtree.lua#L768-L777)
2. **提交动作。** `DoAction` 在 `READY` 时请求缓冲动作，空值代表本次节点失败。取得动作后交给 `locomotor` 推送，进入 `RUNNING`，由动作成功、失败回调或动作有效性变化更新节点结果。Brain 此时只提交了归巢请求。[DoAction](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)
3. **最后检查。** SG 到 `gohome` 第 4 帧才执行 `GOHOME`。目标失效会在缓冲动作校验处失败。目标仍有 `spawner` 时由组件核对住户及占用状态，失败返回后结束此次动作。通过校验的房屋若三种归巢接收组件全缺失，通用动作给房屋发 `onwenthome`，再移除行动者并返回成功。事件及先发给行动者的标记条件见[[reference/stategraphs/SGbunnyman#动作执行|状态图的动作执行]]。[状态时点](../../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L573-L582)、[缓冲有效性](../../../../raw/current/scripts/bufferedaction.lua#L22-L46)、[动作执行分派](../../../../raw/current/scripts/actions.lua#L2957-L2972)、[入住门禁](../../../../raw/current/scripts/components/spawner.lua#L295-L321)

## 常见陷阱与限制

- **观测标志只挡一条归家分支。** 在酸雨、无领袖、无战斗目标且有有效住所时，普通兔人即使因低理智观测而持有 `beardlord`，酸雨条目仍可选出 `GOHOME`。场景若只剩白昼条目，标志会让对应条件失败。[共用候选](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L94-L113)、[分支区别](../../../../raw/current/scripts/brains/bunnymanbrain.lua#L182-L193)

## 验证记录

- 源码审阅覆盖两棵行为树的实际挂载和启用、优先顺序、追击计时、觅食及归巢链。
- 未覆盖所有恐慌子节点、默认导航路径和找不到可行走路径的运行表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
