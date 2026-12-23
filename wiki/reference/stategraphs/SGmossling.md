---
title: "麋鹿鹅幼崽状态图（SGmossling）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查幼崽普通攻击和旋转的出手、落雷与眩晕时间，以及呼叫、孵化和飞离的提交时点。"
aliases: [SGmossling, 麋鹿鹅幼崽状态图, 麋鹿鹅幼崽旋转, 小鹅旋转落雷]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGmossling.lua, stategraphs/SGmooseegg.lua, stategraphs/commonstates.lua, prefabs/mossling.lua, prefabs/mossling_spin_fx.lua, components/combat.lua, components/sizetweener.lua, simutil.lua, actions.lua, brain.lua, behaviourtree.lua, bufferedaction.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅幼崽状态图（SGmossling）

## 快速判断

- [[reference/prefabs/mossling|麋鹿鹅幼崽]]主模拟挂 `SGmossling`。内部名 `mossling`，共用初始化状态让活体进入 `idle`。卵会显式送新孵的幼崽进 `hatch`。动作候选来自 [[reference/mechanisms/ai/mosslingbrain|幼崽行为树]]。[宿主挂载](../../../raw/current/scripts/prefabs/mossling.lua#L206-L212)、[图入口](../../../raw/current/scripts/stategraphs/SGmossling.lua#L485-L488)、[通用初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)、[卵送入孵化态](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L14-L19)
- `doattack` 通过存活与状态门禁后读 `mother_dead`。普通分支在第 20 帧尝试电属性攻击，发怒分支才转入旋转起手。[攻击分流](../../../raw/current/scripts/stategraphs/SGmossling.lua#L19-L28)、[普通出手](../../../raw/current/scripts/stategraphs/SGmossling.lua#L448-L457)

## 普通攻击和旋转

| 阶段 | 进入与结算 |
|---|---|
| 普通啄击 | 活着且非忙时接受攻击事件，另允许 `hit` 且未电击的情形。分流到普通攻击时没有把事件目标当参数传入。共用 `attack` 入态保存收到的目标，此处初始为空，第 20 帧结算时 combat 取当前战斗目标并收到显式 `electric` 属性。第 22 帧清攻击标记。[事件](../../../raw/current/scripts/stategraphs/SGmossling.lua#L19-L28)、[目标缓存](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444)、[出手](../../../raw/current/scripts/stategraphs/SGmossling.lua#L448-L457)、[默认取目标](../../../raw/current/scripts/components/combat.lua#L1120-L1131) |
| `spin_pre` 和 `spin_loop` | 起手停步、灭火并重置已转次数。动画结束转循环。循环入态放大影子，开始到 1.55 倍的 2 秒体型渐变，换发怒外观，生成并挂上独立电光 FX。循环走停由 locomote 改 `statemem.move`。第 0、35、70 帧调用 `DoAttack()`，每次由 combat 按当时目标判定命中。[移动](../../../raw/current/scripts/stategraphs/SGmossling.lua#L40-L61)、[起手和循环](../../../raw/current/scripts/stategraphs/SGmossling.lua#L303-L354)、[旋转出手](../../../raw/current/scripts/stategraphs/SGmossling.lua#L356-L366)、[目标与命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| 落雷 | 每次循环第 5 帧以 10% 概率在幼崽附近选点，向世界推雷击与强制降水事件。实际雷击由天气链处理，可查 [[reference/prefabs/lightning#关联机制导航|闪电的事件消费者]]。旋转电光自身另在动画结束时移除。[随机事件](../../../raw/current/scripts/stategraphs/SGmossling.lua#L76-L85)、[触发帧](../../../raw/current/scripts/stategraphs/SGmossling.lua#L356-L366)、[特效自删](../../../raw/current/scripts/prefabs/mossling_spin_fx.lua#L37-L44) |
| 停转与眩晕 | 每次循环动画结束将次数加 1。已经转满两次，或 7.5 范围内找不到可见存活玩家，就转入后摇。循环离态停音效和移动，眩晕循环另等 `4.5 + math.random()` 秒，离态停眩晕声，最后一段动画结束回空闲。这条后摇路径没有恢复体型、影子或外观的调用。[停转条件](../../../raw/current/scripts/stategraphs/SGmossling.lua#L67-L74)、[玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L81)、[循环离态](../../../raw/current/scripts/stategraphs/SGmossling.lua#L343-L354)、[计数和后摇](../../../raw/current/scripts/stategraphs/SGmossling.lua#L368-L431)、[体型组件](../../../raw/current/scripts/components/sizetweener.lua#L13-L51) |

## 其他动作和离场

- `PICKUP`、`HARVEST`、`PICK` 都进 `action`。第 10 帧先尝试提交缓冲动作，再撤 `busy`，有 Brain 时以 `ForceUpdate()` 请求后续更新重评，随后加 `wantstoeat`。这些标签操作不检查动作返回值。行为树在管理器更新时才实际访问节点。已有食物的 `EAT` 直接进 `eat_loop`，动画队列结束时提交，再转食后动作。[动作分流](../../../raw/current/scripts/stategraphs/SGmossling.lua#L5-L11)、[提交和标签](../../../raw/current/scripts/stategraphs/SGmossling.lua#L113-L146)、[请求更新](../../../raw/current/scripts/brain.lua#L170-L176)、[唤醒入表](../../../raw/current/scripts/brain.lua#L56-L60)、[管理器调用](../../../raw/current/scripts/brain.lua#L134-L147)、[Brain 更新入口](../../../raw/current/scripts/brain.lua#L228-L236)、[行为树重评](../../../raw/current/scripts/behaviourtree.lua#L17-L24)、[进食](../../../raw/current/scripts/stategraphs/SGmossling.lua#L148-L187)
- `SUMMONGUARDIAN` 进 `meep`，第 10 帧提交。有行动者，且目标仍有 `guardian` 时调用 `guardian:Call()`，不过动作函数结束时没有返回成功值，缓冲动作会走失败分支。幼崽孵出时进 `hatch`，第一帧播声，第 20 帧停物理移动，动画结束回空闲。[呼叫帧](../../../raw/current/scripts/stategraphs/SGmossling.lua#L217-L241)、[召唤动作](../../../raw/current/scripts/actions.lua#L1681-L1685)、[缓冲动作结果](../../../raw/current/scripts/bufferedaction.lua#L22-L37)、[孵化](../../../raw/current/scripts/stategraphs/SGmossling.lua#L278-L300)
- `GOHOME` 映射 `flyaway`，由动画状态自行处理离开。另有 `flyaway` 事件要求活体且非忙。飞离态第 9 帧开始飞行动画和物理移动，第 10 秒移除。死亡使用共用战斗状态，入态调用掉落与碰撞清理，死亡动画完成后可按尸体标记进入尸体态。[动作映射](../../../raw/current/scripts/stategraphs/SGmossling.lua#L5-L11)、[事件](../../../raw/current/scripts/stategraphs/SGmossling.lua#L34-L38)、[飞离](../../../raw/current/scripts/stategraphs/SGmossling.lua#L243-L276)、[死亡挂载](../../../raw/current/scripts/stategraphs/SGmossling.lua#L459-L468)、[共用死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471)、[尸体判断](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

## 验证记录

- Steam build 26474873 静态核对攻击分流、时间线、召唤、清理与特效边界。未验证动画资产内部帧长，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
