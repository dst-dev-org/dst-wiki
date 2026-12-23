---
title: "派对回智、幽影夜视、出生保护与瘴气状态"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位派对气球回智、夜影万金油的强制夜视、玩家出生保护和瘴气周期伤害。四种状态的施加者、解除条件和客户端表现各有独立接线。"
aliases: ["balloonparty_buff", "ghostvision_buff", "spawnprotectionbuff", "miasmadebuff", "派对气球回智", "夜影万金油夜视", "强制夜视", "出生保护", "瘴气伤害", "瘴气减速"]
tags: [prefab, fx, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/balloonparty.lua", "prefabs/ghostvision_buff.lua", "prefabs/spawnprotectionbuff.lua", "prefabs/miasmadebuff.lua", "prefablist.lua", "prefabs/ghostly_elixirs.lua", "prefabs/miasma_cloud_fx.lua", "prefabs/player_common.lua", "prefabs/player_classified.lua", "components/playerspawner.lua", "components/combat_replica.lua", "components/mine.lua", "components/cursable.lua", "components/sanity.lua", "components/playervision.lua", "components/miasmawatcher.lua", "components/debuff.lua", "components/debuffable.lua", "entityscript.lua", "widgets/miasmaover.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 派对回智、幽影夜视、出生保护与瘴气状态

## 快速判断

- 职责与适用：彩带云为附近玩家周期回智；夜影万金油给玩家加带幽影色表的强制夜视；出生保护由玩家生成器按世界配置施加；瘴气监视器在首个云源加入后挂周期扣血状态。四种载体通过宿主 `debuffable` 管理。
- 优先使用：查生成、作用对象与结束时机见下文。物品和云本体见 [[reference/prefabs/event-and-carnival-gear|派对气球]]、[[reference/prefabs/ghost-remedies|幽魂药剂]]、[[reference/prefabs/miasma_cloud|瘴气]]。
- 重要副作用：出生保护会变更碰撞与可被锁定条件；瘴气的减速与扣血分两条链，幽影夜视的强制夜视栈、鬼魂视觉开关也各有独立字段。[出生保护状态](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L83-L109)、[瘴气扣血](../../../raw/current/scripts/prefabs/miasmadebuff.lua#L1-L11)、[瘴气减速](../../../raw/current/scripts/components/miasmawatcher.lua#L102-L113)、[视觉开关与强制夜视](../../../raw/current/scripts/components/playervision.lua#L196-L248)
- 修改边界：四项精确简中 `STRINGS.NAMES` 键均未命中，标题采用效果描述。施加者的正式物品名见[派对气球](../../../raw/current/scripts/languages/chinese_s.po#L341735-L341737)和[夜影万金油](../../../raw/current/scripts/languages/chinese_s.po#L345960-L345962)。

## 注册与构造

四个文件分别由加载清单的 [balloonparty](../../../raw/current/scripts/prefablist.lua#L90)、[ghostvision_buff](../../../raw/current/scripts/prefablist.lua#L501)、[spawnprotectionbuff](../../../raw/current/scripts/prefablist.lua#L1194) 与 [miasmadebuff](../../../raw/current/scripts/prefablist.lua#L761) 引入。原版调用以注册名作为状态键，正常首次挂接由 `debuffable` 生成实体，重复调用发 Extend，具体行为取决于各工厂的回调。[施加门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[创建与复用](../../../raw/current/scripts/components/debuffable.lua#L72-L108)、[Extend 分流](../../../raw/current/scripts/components/debuff.lua#L53-L56)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `balloonparty_buff` | `buff_fn` 客户端零秒自删。主模拟加 Transform、隐藏、`confetti_buff`／`CLASSIFIED` 与 `debuff` | 父挂目标并开回智任务，脱离直接删，`keepondespawn=true`。[工厂](../../../raw/current/scripts/prefabs/balloonparty.lua#L215-L253)、[注册](../../../raw/current/scripts/prefabs/balloonparty.lua#L310) |
| `ghostvision_buff` | `fn_ghostvisionbuff` 的 Transform、Network、`CLASSIFIED` 与 `_enabled` 布尔同步在端分界前初始化 | 主模拟隐藏载体并配置附着、脱离、延长及存读档，`keepondespawn=true`；客户端订阅 `enableddirty`。[工厂](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L113-L149)、[注册](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L151) |
| `spawnprotectionbuff` | `fn` 的 Transform、AnimState 与 Network 在公共段，地面层播半透明 `buff_pre`／`buff_idle` | 挂 `DECOR`／`NOCLICK`，主模拟加 `CLASSIFIED` 和两条 debuff 回调，附着时父挂并另生提示特效，`keepondespawn` 未设置。[工厂与注册](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L111-L148)、[附着](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L47-L57) |
| `miasmadebuff` | `fn` 客户端零秒自删。主模拟加 Transform、隐藏、`CLASSIFIED` 与 `debuff` | 父挂目标并开扣血任务，`keepondespawn` 未设置。目标死亡时 Stop，脱离直接删。[挂接](../../../raw/current/scripts/prefabs/miasmadebuff.lua#L13-L20)、[工厂与注册](../../../raw/current/scripts/prefabs/miasmadebuff.lua#L22-L48) |

玩家移除流程在序列化或删除会话前调用 `OnDespawn`，随后由 `debuffable:RemoveOnDespawn()` 清掉未设置 `keepondespawn` 的瘴气与出生保护，略过设为 `true` 的彩带回智和幽影夜视。该字段控制这一步；死亡仍走载体的目标死亡回调，重进世界是否恢复由保存与加载路径决定。[玩家移除](../../../raw/current/scripts/components/playerspawner.lua#L81-L100)、[状态清理调用](../../../raw/current/scripts/prefabs/player_common.lua#L1434)、[标记消费](../../../raw/current/scripts/components/debuffable.lua#L39-L49)、[宿主存取](../../../raw/current/scripts/components/debuffable.lua#L126-L150)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| Prefab：`balloonparty_confetti_cloud` | 气球爆开 5 帧后生成于气球所在处。云首次在 0.5 秒时扫描，之后每秒给 XZ 距离严格小于 2.6 的玩家挂回智载体，播完动画队列后删除 | 云负责联网彩带及音效，非专服另生本地小气球；回智载体在主模拟关心身边是否仍有云 | [[reference/prefabs/balloon_held_child|手持气球与彩带]]；[爆炸](../../../raw/current/scripts/prefabs/balloonparty.lua#L53-L60)、[扫描](../../../raw/current/scripts/prefabs/balloonparty.lua#L121-L134)、[云构造](../../../raw/current/scripts/prefabs/balloonparty.lua#L136-L188) |
| 组件：`playervision` | 附着按载体来源压入优先级 1 的强制夜视，昼、昏、夜、满月均传 `ghost_cc.tex`，启用混合；脱离弹出该来源 | 主模拟要求目标有 `playervision` 才启用。客户端收到 dirty 后仅在网络父级为本机 `ThePlayer` 且其有组件时更新 | [色表与附着](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L2-L10)、[主模拟启停](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L23-L51)、[客户端](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L103-L111)、[组件栈规则](../../../raw/current/scripts/components/playervision.lua#L229-L275) |
| 组件：`playerspawner`／碰撞与标记消费者 | 玩家生成器通过门禁才给玩家挂保护；加 `notarget`／`spawnprotection`，清除与障碍、小障碍、角色和飞行实体四组的碰撞 | 普通战斗目标校验、地雷触发、诅咒及理智的常规重算分别消费标签或状态键 | [生成门禁](../../../raw/current/scripts/components/playerspawner.lua#L106-L128)、[挂接](../../../raw/current/scripts/components/playerspawner.lua#L277-L280)、[战斗](../../../raw/current/scripts/components/combat_replica.lua#L292-L309)、[地雷过滤](../../../raw/current/scripts/components/mine.lua#L9)、[诅咒门禁](../../../raw/current/scripts/components/cursable.lua#L57-L65)、[理智更新](../../../raw/current/scripts/components/sanity.lua#L437-L454) |
| 组件／同步：`miasmawatcher` 与 `player_classified` | 云把进入与离开换算为来源表，首源加入时挂扣血，最后一源移除时撤；同步 `isinmiasma` 并在目标侧转成 HUD 的 `miasmalevel` | 位于多块云之间仍由一个状态周期结算；减速由 watcher 写移速修正，屏幕遮罩另由 HUD 淡入／淡出 | [云检测](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L398-L409)、[进入](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L437-L457)、[退出或清理](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L487-L509)、[来源表](../../../raw/current/scripts/components/miasmawatcher.lua#L19-L43)、[减速](../../../raw/current/scripts/components/miasmawatcher.lua#L102-L113)、[同步事件](../../../raw/current/scripts/prefabs/player_classified.lua#L730-L734)、[遮罩](../../../raw/current/scripts/widgets/miasmaover.lua#L176-L189) |

## 生效、刷新与解除

### 彩带云回智

挂接后立刻结算一次并每 2 秒结算。每跳必须有存活的 health、sanity、无 `playerghost` 且距离 2.6 的实体查询还能找到云，任一失败就停止。以玩家为中心在半径 4 内统计带 `CLASSIFIED` 和 `confetti_buff` 的状态实体数，再加彩带云数，以总和查表 `0、1、2、3、3.5、4`，数量超 6 取末档。它按在场实体计数，云的周期重挂复用原实体及节拍。离开范围由下一次结算侦测；死亡事件也会主动结束。[计数与结算](../../../raw/current/scripts/prefabs/balloonparty.lua#L190-L223)、[回智调参](../../../raw/current/scripts/tuning.lua#L5949-L5958)、[回调配置](../../../raw/current/scripts/prefabs/balloonparty.lua#L244-L250)

### 万金油夜视

夜影万金油的药剂 buff 走玩家附着分支时挂夜视，第一次挂前还有台词；药剂脱离时移除夜视。基础时长取药剂玩家分支的 0.75 天，即 360 秒；技能时长乘数在药剂侧应用。同种药剂重施刷新原药剂计时；用另一普通药剂替换时先移除旧槽，旧药剂的脱离即撤夜视。夜视载体新建时没有安排自身到期任务，直接重复挂接会取消载体上已有的遗留任务（例如读档恢复的剩余任务）。载体也监听目标死亡；脱离发关同步后延迟 10 帧移除。[挂接与脱离](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L178-L190)、[药剂槽替换](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L348-L367)、[延长与技能](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L511-L569)、[时长与日长](../../../raw/current/scripts/tuning.lua#L8657)、[日长定义](../../../raw/current/scripts/tuning.lua#L19-L20)、[载体任务](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L37-L101)、[死亡解绑](../../../raw/current/scripts/prefabs/ghostvision_buff.lua#L23-L35)

### 出生保护

- 生成门禁：开发分支直接关闭。要有世界配置表且当前非读档生成，才检验 `spawnprotection` 的 `always`／`never`；其他取值要求世界循环数大于 1，并满足半径 16 内危险候选大于 1，或阻塞候选达到任一阈值（半径 12／18／24／32 对应 4／10／15／20）。[门禁](../../../raw/current/scripts/components/playerspawner.lua#L106-L128)
- 计时：挂上后记录出生点并先排 60 秒的闲置段，闲置结束再起 30 秒到期任务。每 0.25 秒检查距离：到达或超过 8 时取消距离检查、直接重起 30 秒；仍在半径内且世界在夜晚时重排闲置段。攻击相关事件（含未命中）、投掷、制作、进入健身房及死亡会提前解除；重复挂接无 Extend 回调。[计时与事件](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L20-L76)、[调参](../../../raw/current/scripts/tuning.lua#L3584-L3586)、[回调配置](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L139-L143)
- 表现与回收：附着让角色进入 Haunted 动画表现，并父挂一次 `battlesong_instant_panic_fx` 作为视觉提示。脱离立即还原标签、碰撞和 Haunted，播 `buff_pst`，1 秒后删载体。保护实现写入针对性的标签和碰撞条件，直接施加伤害要检查相应路径是否消费这些标签。[提示](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L11-L18)、[还原](../../../raw/current/scripts/prefabs/spawnprotectionbuff.lua#L78-L109)、[[reference/prefabs/wathgrithr_spirit|战歌特效复用]]

### 瘴气掉血

云扫描要求实体可见、带 `miasmawatcher` 且避开包括 `playerghost`、`notarget` 在内的排除标签。每 0.5 秒轮换进入／退出集合，遗漏一次检查尚有过渡窗口，云停用或移除也会清其来源。载体附着起每 2 秒一跳，对有活体 health 且非鬼魂的目标尝试 `health:DoDelta(-2, nil, "miasma")`。穿有 `miasmaimmune` 的装备时跳过该次扣血；失去有效 health、死亡或变鬼魂时停止。配戴护目、玩家的鬼魂视觉与骑乘则是 watcher 的移速分支条件。夜影万金油压入的是强制夜视，watcher 的 `HasGhostVision()` 读取独立的鬼魂视觉字段。[云候选](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L398-L401)、[云扫描](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L437-L457)、[退出](../../../raw/current/scripts/prefabs/miasma_cloud_fx.lua#L487-L509)、[扣血分支](../../../raw/current/scripts/prefabs/miasmadebuff.lua#L1-L20)、[伤害调参](../../../raw/current/scripts/tuning.lua#L7773-L7774)、[移速](../../../raw/current/scripts/components/miasmawatcher.lua#L102-L113)、[视觉读取](../../../raw/current/scripts/components/playervision.lua#L135-L145)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。覆盖四个注册、精确简中名称键、原版施加者与门禁、主要效果、续期、玩家移除前的状态清理及客户端入口。
- 未覆盖：远程客户端下强制夜视开关的实际送达时序、出生保护世界配置的实机场景和动画资源观感。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|效果与标记]]。
