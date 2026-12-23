---
title: "强大健身房（mighty_gym）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "沃尔夫冈的双槽配重训练站。配重和节拍动作共同决定体格增加，入场有饥饿门槛，会话另设消耗倍率。"
aliases: ["mighty_gym", "mighty_gym_placer", "mighty_gym_ancient", "强大健身房", "古代健身房", "沃尔夫冈举重", "健身房配重", "健身房完美举重", "健身房体格收益"]
tags: [prefab, building, recipe, state-machine, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mighty_gym.lua", "recipes.lua", "languages/chinese_s.po", "components/mightygym.lua", "components/strongman.lua", "components/mightiness.lua", "components/hunger.lua", "components/inventory.lua", "components/heavyobstacleusetarget.lua", "componentactions.lua", "actions.lua", "prefabs/potatosack.lua", "prefabs/wolfgang.lua", "prefabs/player_classified.lua", "stategraphs/SGmighty_gym.lua", "stategraphs/SGwilson_gymstates.lua", "stategraphs/SGwilson.lua", "tuning.lua", "components/workable.lua", "components/burnable.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 强大健身房（mighty_gym）

## 快速判断

- 沃尔夫冈用科学一级建造，落成装入两只马铃薯袋。右键可把身上扛的重物交给器械。满槽普通换片按 1、2 槽轮换，旧件落地。[配方](../../../raw/current/scripts/recipes.lua#L254)、[入槽](../../../raw/current/scripts/prefabs/mighty_gym.lua#L36-L58)、[轮换](../../../raw/current/scripts/components/mightygym.lua#L159-L179)
- 要开始训练，玩家需有 `strongman` 标签和 `mightiness` 组件，饥饿至少 12.5，器械空闲、两槽都装有东西、未着火或阴燃。双 `heavy` 重物总重达到 7 时，成功／完美每次分别按 `100/15` 和 `100/10` 加体格，最后仍受角色增长上限约束。[入场和收益](../../../raw/current/scripts/components/mightygym.lua#L231-L276)、[常量](../../../raw/current/scripts/tuning.lua#L6586-L6597)、[上限](../../../raw/current/scripts/components/mightiness.lua#L202-L222)
- 回合由角色的节拍和玩家状态图接续。进入时隐藏器械、换成角色承载的动画，暂停体格自然下降，并按进入时的配重增加持续饥饿消耗。卸重、锤拆与受打断退出有不同入口。[进入](../../../raw/current/scripts/components/mightygym.lua#L337-L395)、[消耗与收尾](../../../raw/current/scripts/components/mightygym.lua#L283-L320)、[暂停下降](../../../raw/current/scripts/components/strongman.lua#L6-L16)

## 注册与构造

| 注册名／简中 | 工厂与作用 | 证据 |
|---|---|---|
| `mighty_gym` 强大健身房 | 固定设施，本体带 `structure`、`gym`。主模拟挂 `SGmighty_gym` 和使用组件。配方木板 ×4、石砖 ×2、绳子 ×3，需科学一级与 `strongman` 建造者。 | [本体](../../../raw/current/scripts/prefabs/mighty_gym.lua#L69-L131)、[注册](../../../raw/current/scripts/prefabs/mighty_gym.lua#L136-L137)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348215-L348217)、[配方](../../../raw/current/scripts/recipes.lua#L254) |
| `mighty_gym_placer` | 同厂建造预览，`mighty_gym` build 的 `idle_empty` 动画。 | [预览](../../../raw/current/scripts/prefabs/mighty_gym.lua#L136-L137) |
| `mighty_gym_ancient` 古代健身房 | 皮肤工厂注册，换本体 build，并重算当前配重的表盘美术。 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8403-L8412)、[应用及清除](../../../raw/current/scripts/prefabskin.lua#L199-L210)、[皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L404600-L404602) |

## 关联机制导航

| 对象 | 本设施接线 | 入口 |
|---|---|---|
| `mightygym`、`inventory`、`heavyobstacleusetarget` | 主模拟两普通格，允许收通常不可进容器的配重。目标组件挂载时置 `can_use_heavy`，将动作转给 `OnUseHeavy`。 | [[reference/components/mightygym]]、[[reference/components/heavyobstacleusetarget]]、[挂载](../../../raw/current/scripts/prefabs/mighty_gym.lua#L50-L59)、[库存配置](../../../raw/current/scripts/prefabs/mighty_gym.lua#L116-L127)、[目标组件](../../../raw/current/scripts/components/heavyobstacleusetarget.lua#L1-L25) |
| `SGmighty_gym` 与玩家 SG、`strongman`／`mightiness`／`hunger` | 器械状态图处理装片与退场动画。实际入、举与离场由玩家和角色组件接续，饥饿采用该器械注册的倍率来源。 | [设施 SG](../../../raw/current/scripts/stategraphs/SGmighty_gym.lua#L27-L63)、[玩家状态挂接](../../../raw/current/scripts/stategraphs/SGwilson.lua#L29516-L29517)、[[reference/components/strongman]]、[[reference/components/mightiness]] |
| `inmightygym`、`gym_bell_start` | 玩家 classified 传净配重档和铃表启动事件，沃尔夫冈用该档启用输入覆写和本地铃表。 | [同步](../../../raw/current/scripts/prefabs/player_classified.lua#L1417-L1421)、[事件消费](../../../raw/current/scripts/prefabs/player_classified.lua#L434-L445)、[输入接管](../../../raw/current/scripts/prefabs/wolfgang.lua#L542-L565) |
| 雪盖、`inspectable`、`workable`、`lootdropper`、`burnable`、`propagator`、`hauntable` | 公共雪盖，主模拟查看、四点锤拆、标准结构烧尽与传播；`MakeHauntableWork` 只装返回 false 的 `_hauntempty`，作祟不推进工作。锤拆掉木质倒塌特效。 | [构造](../../../raw/current/scripts/prefabs/mighty_gym.lua#L92-L131)、[完成锤击](../../../raw/current/scripts/prefabs/mighty_gym.lua#L17-L25)、[[reference/prefabs/collapse_big]]、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |
| `potatosack`、`symbolswapdata`、南瓜雕刻代理 | `onbuilt` 生成马铃薯袋两只。配重的 `symbolswapdata` 供设施、练习者绘制，槽内带雕刻数据时生成换装表现。 | [[reference/prefabs/pouch-bags]]、[两袋](../../../raw/current/scripts/prefabs/mighty_gym.lua#L36-L42)、[袋重](../../../raw/current/scripts/prefabs/potatosack.lua#L47-L48)、[换装](../../../raw/current/scripts/components/mightygym.lua#L126-L157)、[[reference/prefabs/pumpkincarving_swap_fx]] |

## 配重、节拍和练习结果

- 挂片动作候选来自右键、身槽带 `heavy`、目标有 `can_use_heavy`。动作执行重新取身槽重物，然后由设施回调从人物库存移入器械。`loaded` 收第一件就置位，右键卸重由 `strongman` 且无人占用的候选分支提出。空槽／单槽时入场分别回 `NOWEIGHT`／`UNBALANCED`。[挂片候选](../../../raw/current/scripts/componentactions.lua#L425-L431)、[卸重与入场候选](../../../raw/current/scripts/componentactions.lua#L615-L625)、[执行](../../../raw/current/scripts/actions.lua#L5570-L5586)、[资格与动作](../../../raw/current/scripts/actions.lua#L5732-L5743)、[槽数／饥饿门槛](../../../raw/current/scripts/components/mightygym.lua#L231-L260)、[常量](../../../raw/current/scripts/tuning.lua#L2068-L2071)
- 两件 `heavy` 才会累计 `gymweight`，缺省每件 2，默认两只马铃薯袋各 1。入场时 `StartWorkout` 取现有配重的低、中、高档，分别给饥饿消耗设 ×4、×11、×22。区间依次为总重 ≤3、>3 且 ≤6、>6。每次加体格时会再计算总重。入场倍率按 `hunger` 的连续扣减式参与乘算，失败举重本身没有单发扣饥饿回调。[总重](../../../raw/current/scripts/components/mightygym.lua#L51-L69)、[马铃薯袋](../../../raw/current/scripts/prefabs/potatosack.lua#L47-L48)、[入场倍率](../../../raw/current/scripts/components/mightygym.lua#L283-L296)、[倍率值](../../../raw/current/scripts/tuning.lua#L6586-L6597)、[扣饥饿](../../../raw/current/scripts/components/hunger.lua#L151-L154)、[失败动作](../../../raw/current/scripts/actions.lua#L5745-L5757)
- 进入 `mighty_gym_workout_loop` 后发铃表启动事件。当前档按 `inmightygym + 1` 取得，写值来自 `max(0, 总重−1)`。本地手动输入先试完美区，再试普通区，忙或区间外选出失败动作，实际进入服务器状态仍由状态图处理。原版第 2、3 档仅有普通窗口，第 4～8 档另有完美窗口。启用 `wolfgang_autogym` 后，本地手动输入覆写不再产生举重动作，改由铃表更新自动提交。第 2、3 档等普通窗口，第 4～8 档等完美窗口。[启动事件](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L98-L112)、[配重档写值](../../../raw/current/scripts/components/mightygym.lua#L388-L395)、[选动作](../../../raw/current/scripts/prefabs/wolfgang.lua#L312-L330)、[自动输入](../../../raw/current/scripts/prefabs/wolfgang.lua#L343-L370)、[输入覆写](../../../raw/current/scripts/prefabs/wolfgang.lua#L430-L477)、[服务器动作门槛](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L30-L53)、[窗口](../../../raw/current/scripts/tuning.lua#L6549-L6584)
- 玩家 SG 在普通／完美成功状态入口落账，常规点击和自动提交均走对应状态。总重少于 7 的普通值为 4、完美值为 `100/15`。总重至少 7 时，普通值 `100/15`，完美值 10。`fromgym=true` 把正增量钳于 `max + GetOverMax()`，达该界后在动作动画队列结束时出场。失败路径播放失败动画后回准备状态。[收益选档](../../../raw/current/scripts/components/mightygym.lua#L262-L276)、[完美](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L129-L176)、[普通](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L179-L226)、[失败](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L230-L259)、[实际加点](../../../raw/current/scripts/components/mightiness.lua#L202-L222)

## 退出、拆除与读档

- 入场时盖掉角色外观、关闭真器械的物理并给器械加 `fireimmune`。正常离场走 `LEAVE_GYM`。移动、玩家被攻击／移除、器械被移除、状态流异常退出都有回收入口。退场恢复器械、清标签和消耗来源，停止练习后恢复体格自然下降。死亡走位移分支，活人遇冻结、昏倒或挂 `sleeper` 且未睡时也走位移，其他通常由 `jumpout` 表现退出。[入场与事件源](../../../raw/current/scripts/components/mightygym.lua#L326-L373)、[退出](../../../raw/current/scripts/components/mightygym.lua#L411-L482)、[停止练习](../../../raw/current/scripts/components/mightygym.lua#L309-L320)、[人物恢复体格更新](../../../raw/current/scripts/components/strongman.lua#L12-L16)、[直接离场](../../../raw/current/scripts/actions.lua#L5779-L5785)、[移动](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1833-L1840)、[器械移除](../../../raw/current/scripts/prefabs/mighty_gym.lua#L62-L65)
- 未焦时每次锤击都会调用整槽卸重。归零后熄灭仍在燃烧的火、出配方返料、生成木质倒塌并移除。烧尽先发 `onburnt`，宿主移除重物交付组件并卸重，随后通用结构烧尽留下 1 点工作量焦壳。按普通返料比例 50% 分别向上取整，焦架用 25% 并另掷木炭。双槽物品按库存存档，新实例的 `strongman` 初始为空。构造时排零延时任务，`CheckForWeight()` 检查槽内物品并恢复符号和 `loaded`，随后 `CalcWeight()` 重算总重并给 `SetLevelArt()` 刷新表盘。[锤与烧分支](../../../raw/current/scripts/prefabs/mighty_gym.lua#L17-L48)、[锤回调顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[烧尽顺序](../../../raw/current/scripts/components/burnable.lua#L291-L299)、[焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[库存保存](../../../raw/current/scripts/components/inventory.lua#L192-L215)、[库存读取](../../../raw/current/scripts/components/inventory.lua#L293-L313)、[构造与恢复](../../../raw/current/scripts/components/mightygym.lua#L1-L13)、[恢复槽位](../../../raw/current/scripts/components/mightygym.lua#L71-L84)

## 验证记录

- 同版源码核对注册、译名、配方、装卸、角色动作及正常加点、退出清理、拆烧和库存恢复。鼠年胡萝卜鼠的计时训练另见 [[reference/prefabs/rat-gym]]。
- 游戏未运行。未测多人同帧装卸、不同输入设备的节拍表现、焦架跨档实景和逐件自定义配重。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents hunk 复核，修正 `MakeHauntableWork` 可推进工作的表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
