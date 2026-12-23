---
title: "幽灵与大惊吓（ghost、graveguard_ghost）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "比较普通幽灵和装饰墓碑的大惊吓如何生成、选择伤害对象及消散，查大惊吓与墓碑解绑和补生的时机。"
aliases: ["ghost", "graveguard_ghost", "幽灵", "大惊吓", "守墓幽灵", "挖坟幽灵"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ghost.lua", "prefabs/mound.lua", "components/decoratedgrave_ghostmanager.lua", "components/aura.lua", "tuning.lua", "simutil.lua", "languages/chinese_s.po", "components/combat.lua", "stategraphs/SGghost.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 幽灵与大惊吓（ghost、graveguard_ghost）

## 快速判断

- 挖坟出现的普通幽灵和装饰墓碑召来的大惊吓出自同一脚本。它们共用[[reference/stategraphs/SGghost|幽灵状态图]]，各用自己的[[reference/mechanisms/ai/ghostbrain|跟随与消散行为树]]。墓碑任务与寻物见[[reference/prefabs/smallghost|小惊吓]]。
- 查普通型和守墓型的实际伤害对象，见[光环与受击](#光环与受击)。查守墓型出场与补生，见[守墓绑定与退场](#守墓绑定与退场)。

## 注册与构造

| 注册名 | 工厂与分端 | 差异与证据 |
|---|---|---|
| `ghost` 幽灵 | `fn` 创建幽灵物理、同步动画与灯光。共同构造后客户端返回，主模拟挂 `SGghost` 和 `ghostbrain`，装战斗、生命、伤害光环和负理智光环。 | 普通型带 `monster`、`hostile`。墓堆挖掘完成且有作业者时，仅在 `inst.ghost` 为空且 `GHOST_ENABLED` 开启时走 `TryLuckRoll`。构造读取 `GHOST_MOUND_DIG_CHANCE`，默认 0.1，`ghosts` 的 `rare`／`often`／`always` 分别为 0.025／0.25／0.5，均为基础值。`never` 禁用出鬼，未出鬼仍走物品判定。幽灵移除清引用。 [构造](../../../raw/current/scripts/prefabs/ghost.lua#L41-L119) · [构造取值](../../../raw/current/scripts/prefabs/mound.lua#L205) · [默认值](../../../raw/current/scripts/tuning.lua#L781-L783) · [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L745-L771) · [墓堆调用](../../../raw/current/scripts/prefabs/mound.lua#L57-L82) · [中文名](../../../raw/current/scripts/languages/chinese_s.po#L345945-L345947) |
| `graveguard_ghost` 大惊吓 | `graveguard_fn` 用同动画资源和幽灵物理，额外换表情与色彩，带 `graveghost`。主模拟挂 `SGghost` 和 `graveguard_ghostbrain`，另有已知位置、玩耍计时和墓碑绑定。 | 检查时用 `ghost` 名称覆盖，实体自身 `persists = false`。调度由[[reference/components/decoratedgrave_ghostmanager|装饰墓碑幽灵管理器]]负责。 [构造](../../../raw/current/scripts/prefabs/ghost.lua#L206-L243) · [主模拟](../../../raw/current/scripts/prefabs/ghost.lua#L246-L304) · [双注册](../../../raw/current/scripts/prefabs/ghost.lua#L307-L308) · [中文名](../../../raw/current/scripts/languages/chinese_s.po#L346160-L346162) |

两种幽灵都配置交易拒收。递交复活之心一类带 `reviver` 的物品时，拒收会返回 `GHOSTHEART` 理由。 [拒收回调](../../../raw/current/scripts/prefabs/ghost.lua#L10-L12) · [普通装配](../../../raw/current/scripts/prefabs/ghost.lua#L105-L115) · [守墓装配](../../../raw/current/scripts/prefabs/ghost.lua#L283-L297)

## 光环与受击

伤害光环每 1.2 秒尝试一次范围攻击，普通半径 1.5，守墓型半径 2.5。实际结算还查组件通用排除标签及各型筛选，战斗目标也用于表现和跟随判断。 [普通参数](../../../raw/current/scripts/tuning.lua#L773-L779) · [守墓半径](../../../raw/current/scripts/tuning.lua#L8644) · [组件排除与结算](../../../raw/current/scripts/components/aura.lua#L1-L11) · [范围结算](../../../raw/current/scripts/components/aura.lua#L44-L65)

- 普通型只要任一方的战斗目标指向另一方，就通过本型筛选。未发生这类索敌时，带 `abigail`、`ghostlyfriend` 或 `ghost_ally` 的候选被本型筛选排除。通过后仍须符合实际范围攻击使用的通用有效性及标签门禁。 [普通光环筛选](../../../raw/current/scripts/prefabs/ghost.lua#L18-L22) · [通用排除标签](../../../raw/current/scripts/components/aura.lua#L9-L11) · [范围结算调用](../../../raw/current/scripts/components/aura.lua#L50-L59) · [范围目标判定](../../../raw/current/scripts/components/combat.lua#L1325-L1334)
- 守墓型首先要求候选带 `character`、`hostile`、`monster` 或 `smallcreature` 之一。当前战斗目标优先通过，后续才拒绝关闭 PvP 的玩家及 `abigail`/`ghostlyfriend`。其余候选已有战斗目标才继续，正在打守墓幽灵或关闭 PvP 下的玩家可直接通过，随后才检查对方战斗目标的领袖以及敌对/怪物标签。 [守墓筛选](../../../raw/current/scripts/prefabs/ghost.lua#L125-L167)
- 两型受击共用回调。无攻击者时清当前战斗目标。有攻击者且对方没有 `noauradamage` 时，调用 `SetTarget` 尝试设为目标，仍受战斗组件的索敌门禁约束。死亡监听先停光环。若状态图处理死亡事件时还在 `appear`，离态会重新启用光环，详见[[reference/stategraphs/SGghost#出现受击和消散|出现、受击和消散]]。 [受击与死亡](../../../raw/current/scripts/prefabs/ghost.lua#L14-L30) · [守墓监听](../../../raw/current/scripts/prefabs/ghost.lua#L295-L297) · [设置目标的门禁](../../../raw/current/scripts/components/combat.lua#L471-L480) · [出现离态](../../../raw/current/scripts/stategraphs/SGghost.lua#L97-L115)

## 守墓绑定与退场

[[reference/prefabs/gravestone|墓碑]]装饰时登记。管理器在有对应温蒂技能的玩家附近按附近墓碑和额度生成守墓型，生成后写墓碑引用并把该点覆写为幽灵的 `home`。实体移除时清墓碑引用。 [登记](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L131-L143) · [技能、额度与绑定](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L159-L180) · [实体绑定](../../../raw/current/scripts/prefabs/ghost.lua#L187-L199)

墓碑注销或无法在距离门槛内找到可见存活玩家时，管理器设 `_despawn_queued`，由行为树在跟随分支之后处理。死亡事件由状态图切入消散。管理器监听幽灵实际移除，对有效墓碑记录等待任务，存活退场等 5 秒，死亡等一个游戏日，任务结束且条目仍是任务状态才重置为无幽灵。 [注销](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L68-L83) · [距离与标记](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L203-L214) · [移除回调](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L181-L193) · [死亡冷却](../../../raw/current/scripts/tuning.lua#L8641-L8644) · [玩家候选](../../../raw/current/scripts/simutil.lua#L64-L85)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。挖墓出鬼须有作业者、同墓无记录且开启幽灵。基础概率默认 0.1，always 为 0.5，仍经运气判定。仅静态核对，未实机测试。
- 源码审阅：2026-11-22，Steam build 26474873。静态核对 `ghost` 和 `graveguard_ghost` 的注册与工厂、光环门、墓碑绑定、死亡和消散。动画资源和多幽灵在同帧受击的运行表现未检。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
