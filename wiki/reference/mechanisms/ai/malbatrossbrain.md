---
title: "邪天翁行为树（malbatrossbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查邪天翁在飞离、低血量俯冲或潜水、对峙、追击与觅食之间如何选择，以及满载海洋拖网触发俯冲请求或锤击的条件。"
aliases: ["malbatrossbrain", "邪天翁 AI", "邪天翁行为树", "邪天翁对峙", "邪天翁潜水条件", "邪天翁吃鱼", "邪天翁攻击拖网"]
tags: [mechanism, ai, event]
dst_build: "steam-buildid:27519578"
sources: ["brains/malbatrossbrain.lua", "prefabs/malbatross.lua", "prefabs/ocean_trawler.lua", "brain.lua", "entityscript.lua", "behaviourtree.lua", "bufferedaction.lua", "behaviours/chaseandattack.lua", "behaviours/faceentity.lua", "behaviours/runaway.lua", "behaviours/doaction.lua", "behaviours/wander.lua", "stategraphs/SGmalbatross.lua", "components/combat.lua", "components/malbatrossspawner.lua", "simutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 邪天翁行为树（malbatrossbrain）

## 快速判断

- 职责与适用：[[reference/prefabs/malbatross|邪天翁]] 活体在主模拟装配 `brains/malbatrossbrain`，初始化完成时记 `spawnpoint`。世界生成器另记鱼群地点为 `home`。行为树选动作，[[reference/stategraphs/SGmalbatross|状态图]]决定事件能否入态与何时结算。[加载与安装](../../../../raw/current/scripts/prefabs/malbatross.lua#L1) [装配](../../../../raw/current/scripts/prefabs/malbatross.lua#L527-L531) [安装实现](../../../../raw/current/scripts/entityscript.lua#L1129-L1143) [启动回调](../../../../raw/current/scripts/brain.lua#L206-L218) [出生点](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L252-L282) [鱼群换位](../../../../raw/current/scripts/components/malbatrossspawner.lua#L39-L57)
- 优先使用：查低血量触发看[退避怎样请求俯冲或潜水](#退避怎样请求俯冲或潜水)，查近身对峙看[对峙与追击](#对峙与追击)，查捕鱼器看[捕鱼与攻击拖网](#捕鱼与攻击拖网)。
- 重要副作用：退避节点的目标查询会登记俯冲任务或送出潜水事件，随后才由 `RunAway` 检查是否有可用退避对象。[动作请求](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L149-L170) [退避节点](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L150)
- 修改边界：当 SG 带 `swoop` 状态标签时，整棵决策分支让位，包括入场和退场。已登记的实体任务与 SG 事件仍各自按对应门禁处理。[门禁](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L256-L273) [出入场](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L185-L237) [状态事件](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L91-L110)

## 关键流程

两层 `PriorityNode` 的重选周期均为 1 秒。到重选时按表中的顺序访问子节点，第一个 `RUNNING` 或 `SUCCESS` 的节点占用本轮，`FAILED` 让后续节点尝试。两次重选之间可以继续访问正在运行的节点，`WhileNode` 在被访问时检查 SG 门禁。[树结构](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L256-L276) [重选机制](../../../../raw/current/scripts/behaviourtree.lua#L582-L636) [外围条件](../../../../raw/current/scripts/behaviourtree.lua#L768-L789)

| 顺序 | 节点与条件 | 结果或让位 |
|---|---|---|
| 1 | `DoAction(ShouldLeaveLand)` | 视觉地面开始计时，再次检查时严格超过 5 秒则派发 `depart`。一次检查在非视觉地面清记录。回调始终返回空，节点失败后仍可向下评估，实际飞离由 SG 决定。[地面检查](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L236-L250) [节点返回规则](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43) [离场门禁](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L91-L95) |
| 2 | `RunAway(CheckForFleeAndDive)` | 有战斗目标时先尝试低血量俯冲，再检查潜水。事件或定时任务可以先成立，跑开还要求节点选到有效且够近的对象。[候选与副作用](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L149-L170) [执行](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L183) |
| 3 | `FaceEntity` | 对峙时尝试朝向战斗目标。接近 5 单位范围内的活玩家可让对峙让位，并尝试改目标，详见下文。[选与留](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L45-L94) [节点实现](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L56) |
| 4 | `ChaseAndAttack` | 用战斗组件已有的目标追击和试攻。超过距离或时间条件后放弃。见[对峙与追击](#对峙与追击)。[调用](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L264-L269) [追击](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L119) |
| 5 | `DoAction(GetEatAction)` | 饥饿时尝试对附近合格海鱼缓冲 `EAT`。[取食候选](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L172-L200) |
| 6 | `DoAction(LookForTrawlerAction)` | 饥饿时找满载的拖网，先转向，随机选俯冲请求或锤击动作。[选网和动作](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L202-L234) |
| 7 | `Wander` | 围绕已记录的 `home`，缺失才回退 `spawnpoint`。给节点半径 30 与最小等待 6 秒。[锚点](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L22-L28) [节点调用](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L268-L280) [徘徊节点参数](../../../../raw/current/scripts/behaviours/wander.lua#L1-L37) |

### 退避怎样请求俯冲或潜水

1. 本体收到 `healthdelta` 后，生命比例 ≤0.66 置 `willdive`，≤0.33 置 `willswoop`。受击还会在 `inst.divetask` 与 `readytodive` 都未设置时停止并重开 10 秒 `divetask` 计时器。这个计时器位于 `timer` 组件里，开表不会填 `inst.divetask`。正常构造下，间隔不足 10 秒的连续受击可以持续推迟准备完成。计时到点才置 `readytodive`。[阈值与受击](../../../../raw/current/scripts/prefabs/malbatross.lua#L133-L161) [计时](../../../../raw/current/scripts/prefabs/malbatross.lua#L217-L232) [初值](../../../../raw/current/scripts/prefabs/malbatross.lua#L553-L567)
2. 已有战斗目标，距离严格小于 5，且 `willswoop` 和 `readytoswoop` 同为真时，先清 `readytoswoop` 并登记 3 秒任务。任务执行时取当时的 `combat.target` 请求 `doswoop`，目标可能已换。SG 接受事件才登记 10–16 秒的准备恢复任务。Brain 留存的 `swooptask` 引用在任务回调后没有清空，主体死亡回调才取消并清空该字段。[退避条件与任务](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L149-L170) [SG 恢复](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L105-L110) [死亡清理](../../../../raw/current/scripts/prefabs/malbatross.lua#L167-L173)
3. 有目标且 `willdive`、`readytodive` 同为真，`willswoop` 或 `readytoswoop` 至少一项不成立，并且没有 `swooptask` 引用，才请求 `dosplash`。该分支送出事件前不检查目标距离，`RunAway` 后续才应用 5 单位探测范围；已开始退避的节点超过 6 单位会结束。实际潜水还要求本体处于开放海面、存活且未冻结、睡眠或触电。只在 SG 接受后清 `readytodive`。[请求和门槛](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L12-L19) [潜水分支](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L149-L170) [退避距离](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L123) [退避结束](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L183) [SG 验证](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L97-L104)

### 对峙与追击

- `combatdive_pst` 退出时置 `staredown`。选朝向对象要求已有战斗目标、仍在对峙，且本体离 `home` 未严格超过默认 40（最大追离距离 50 减 10），目标没有 `notarget`。续留时若有可见、存活玩家严格在 5 单位内，回调先尝试把战斗目标改为此人、清对峙并让位；否则再检查距离、有效性和玩家鬼魂等标签。`FaceEntity` 在待机时可先进入 `alert`，随后 `alert` 才自己选择是否拍浪。被攻击或丢失目标会清对峙。[出水状态](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L693-L714) [朝向条件](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L45-L94) [距离常量](../../../../raw/current/scripts/tuning.lua#L5083-L5088) [近人查找](../../../../raw/current/scripts/simutil.lua#L64-L89) [节点顺序](../../../../raw/current/scripts/behaviours/faceentity.lua#L33-L54) [警戒择招](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L751-L766) [本体清标志](../../../../raw/current/scripts/prefabs/malbatross.lua#L133-L136) [丢目标](../../../../raw/current/scripts/prefabs/malbatross.lua#L175-L186)
- `ChaseAndAttack` 未传搜新目标函数。节点对已有目标试攻，超过 20 秒或目标距离达到 32 单位时会调用 `GiveUp`。命中尝试产生的 `onattackother` 或 `onmissother` 都重置节点的计时起点，20 秒是节点的放弃条件，并非一次遭遇的总时长。`longattack` 时暂停该节点的移动／试攻更新，SG 自己继续出手。[参数](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L12-L13) [挂节点](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L266-L269) [计时重置](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) [节点执行](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L118) [丢目标](../../../../raw/current/scripts/components/combat.lua#L519-L533)

### 捕鱼与攻击拖网

- `IsHungry()` 读取 `satiated` 计时器是否存在。鱼候选需在 15 单位搜索范围内，同时带 `oceanfish`、`oceanfishable`，排除 `INLIMBO`、`outofreach`、`FX`，并且未被当物品持有且位于不可通行点。`EAT` 的缓冲动作带同样的持有／地形复查。SG 入态缓存鱼，最终的掷签与移除由 [[reference/stategraphs/SGmalbatross#关键流程|潜水捕鱼]] 执行。[饥饿](../../../../raw/current/scripts/prefabs/malbatross.lua#L129-L131) [候选和动作](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L172-L200) [动作有效性](../../../../raw/current/scripts/bufferedaction.lua#L39-L50) [缓存与掷签](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L246-L286)
- 鱼分支让位后，15 单位内的 `oceantrawler` 仅按标签和 `container:IsFull()` 选候选，未逐件查鱼种或查看放网状态。找到后先转向拖网。默认 33% 的分支请求 `doswoop`，传的是当时战斗目标，拖网没有作为 `data.target` 传入；通常无战斗目标时，`DoAction` 得空值而让位，已发的状态事件仍可执行。俯冲路径是否与拖网发生碰撞，要再看冲刺的候选标签。另一个分支返回以拖网为目标的 `HAMMER`，再次检查容器满载；SG 第 28 帧还须成功提交缓冲动作。[选网](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L202-L234) [节点推送](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55) [事件入态](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L105-L110) [候选标签](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L3-L4) [锤击帧](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L290-L315) [拖网构造](../../../../raw/current/scripts/prefabs/ocean_trawler.lua#L115-L159)

## 常见陷阱与限制

- 俯冲请求具有多条入口。血量与 `readytoswoop` 是退避节点的选招条件，满网分支也能发 `doswoop`，捕鱼结束后还可直接朝被追踪的鱼群进 `swoop_pre`。修改血量门槛只会改变退避节点的决策。[退避分支](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L149-L170) [满网分支](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L219-L232) [鱼群入口](../../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L136-L143)
- 只有 `BufferedAction` 接口符合 `DoAction` 的执行要求。满网俯冲分支的返回值是当前战斗目标或 `nil`，复用它作为自定义动作时应明确分开事件派发与缓冲动作。节点对真值返回会调用动作回调方法并提交给 `locomotor`。[满网返回](../../../../raw/current/scripts/brains/malbatrossbrain.lua#L219-L232) [节点约定](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L43)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核对活体安装与初始化、行为树重评、退避副作用与 SG 门禁、追击和对峙、两类觅食候选及执行接口。
- 未覆盖：导航与寻路的引擎结果、改动过的拖网及海鱼匹配条件、所有节点调度的实机相位。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/giants-and-bosses-index|巨兽与 Boss 行为树]]。
