---
title: "编织暗影状态图（SGstalker_minion）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查编织暗影出土破坏和抛掷、两形的保护与步进时间、被吃与普通死亡退场。"
aliases: [SGstalker_minion, 编织暗影状态图, 织影者小兵出土, 编织暗影破坏抛掷, 编织暗影被吃]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/stalker_minions.lua, prefabs/stalker.lua, stategraphs/SGstalker_minion.lua, components/combat_replica.lua, stategraph.lua, componentutil.lua, physics.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 编织暗影状态图（SGstalker_minion）

## 快速判断

[[reference/prefabs/stalker-minions|编织暗影]]三种构造都用同一张图，初态 `idle`。宿主与原引用不同时，`OnSpawnedBy` 让兵面朝宿主并进入 `emerge`。出土首个时间点处理附近地物与物品。此图主要负责出土、步进及死亡，对应行为决策见[[reference/mechanisms/ai/stalker_minionbrain|编织暗影行为树]]。 [绑定与切图](../../../raw/current/scripts/prefabs/stalker_minions.lua#L39-L51) · [装配](../../../raw/current/scripts/prefabs/stalker_minions.lua#L233-L239) · [注册](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L284)

## 出土与地物

- `emerge` 加 `busy`、`noattack`，停步并藏影。定号 1／2 分别等 38／40 帧，再切到只保留 `busy` 的 `emerge2`；第二段以两段差值排开影，对应总计 81／49 帧。任一段动画已结束可提前回空闲，第一段非正常续接离态或第二段离态也恢复阴影。`noattack` 由图标签进入战斗可被攻击判定。 [形态参数](../../../raw/current/scripts/prefabs/stalker_minions.lua#L7-L22) · [两段状态](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L183-L244) · [图标签同步](../../../raw/current/scripts/stategraph.lua#L553-L566) · [可被攻击门](../../../raw/current/scripts/components/combat_replica.lua#L412-L420)
- 出土的零秒时间点先在 0.8 内查带战斗、采摘或所列工作标签的实体，剔除化石、飞行、影子、鬼魂及移动等排除标签，再查水平距离严格小于双方半径之和，目标缺物理半径时按 0.5。命中后优先尝试摧毁可工作的砍、铲、锤、挖对象；无工作动作但带 `NPC_workable` 也能走摧毁。否则尝试采可摘且非 `intense` 的植株，最后可击杀有战斗和生命组件的无移动组件活体，末门还要求出土者不带 `epic`。 [候选与分支](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L29-L79) · [派发时间点](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L194-L201)
- 另在同样半径内查地上的库存件候选，先执行通用解除入口，有 `mine` 组件就停用地雷，否则尝试调用物品自带的 `inventoryitem_DeactivateBeforeLaunch`。随后才判断无 `nobounce`、物理激活、水平距严格小于半径之和。通过才带速度抛出。移向发射点若不允许传送，会保留物品水平坐标并抬到最低起抛高度。 [库存件处理](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L81-L90) · [解除入口](../../../raw/current/scripts/componentutil.lua#L2384-L2392) · [抛掷与回退](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L6-L27) · [传送门](../../../raw/current/scripts/physics.lua#L55-L62)

## 步进和退场

- 空闲收到移动意图才入 `walk`。定号 1 立即走、第 6 帧停；定号 2 先停、第 16 帧才走。移动意图可切换移动和转向标签并停步；动画结束按意图缓存进空闲或开启下一段步进。 [形态参数](../../../raw/current/scripts/prefabs/stalker_minions.lua#L7-L22) · [移动入口](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L109-L127) · [步进状态](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L130-L180)
- `death` 和 `stalkerconsumed` 均检查是否已带图的 `dead` 标签，前者用受击动画，后者传 `eaten`。进入后立刻取消碰撞体活动、加 `NOCLICK`、停止持久化，第 4 帧藏影，动画确认播完才移除。吞食事件本身无扣血或掉落调用。 [事件分派](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L93-L105) · [两种退场](../../../raw/current/scripts/stategraphs/SGstalker_minion.lua#L247-L280)

## 验证记录

- Steam build 26474873 静态核对出土两段、工作和库存件分支、步进与退场。未运行游戏或核验动画文件的长度。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 componentutil.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 1 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/stategraphs/boss-minions-index|首领随从状态图]]。

