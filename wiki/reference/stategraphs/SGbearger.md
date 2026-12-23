---
title: "熊獾与装甲熊獾状态图（SGbearger）"
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: "查熊獾攻击选择、挥击和震地的命中帧，以及装甲熊獾的后跳连击、位面受击窗口与硬直恢复。"
aliases: ["SGbearger", "熊獾状态图", "熊獾挥击帧", "熊獾震地", "熊獾哈欠", "熊獾缴械", "熊獾死亡帧", "装甲熊獾连击", "装甲熊獾坐地", "装甲熊獾硬直"]
tags: [state-machine, creature, event]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGbearger.lua", "prefabs/bearger.lua", "prefabs/corpses_defs.lua", "prefabs/corpses.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/groundpounder.lua", "components/health.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 熊獾与装甲熊獾状态图（SGbearger）

## 快速判断

- 活体由主模拟工厂加载 `SGbearger`，图内部名为 `bearger`。独立的 `beargercorpse` 同样加载此图，`init` 按 `is_corpse` 分到 `corpse_idle` 或 `idle`。[活体安装](../../../raw/current/scripts/prefabs/bearger.lua#L544-L550) [图名](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2322-L2324) [初始分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919) [尸体选图](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216-L232) [尸体工厂](../../../raw/current/scripts/prefabs/corpses.lua#L679-L688) [安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)
- 查攻击起手见[入口与选招](#入口与选招)，查两形态的实际判伤见[普通熊獾挥击、震地和哈欠](#普通熊獾挥击震地和哈欠)与[装甲熊獾连击、砸地和硬直](#装甲熊獾连击砸地和硬直)。帧号取各状态的 timeline，四足经 `bi` 过渡时会在动画结束后重新进入原状态。[过渡](../../../raw/current/scripts/stategraphs/SGbearger.lua#L447-L452) [返入](../../../raw/current/scripts/stategraphs/SGbearger.lua#L520-L527)
- `cancombo`、`canbutt`、`canrunningbutt` 由装甲宿主承接。目标取得与追击由 [[reference/mechanisms/ai/beargerbrain|行为树]]和宿主战斗回调驱动，死亡留尸与清单由 [[reference/prefabs/bearger#死亡掉落与留尸|宿主死亡链]]接手。[装甲宿主](../../../raw/current/scripts/prefabs/bearger.lua#L805-L839)

## 关键流程

### 入口与选招

| 入口 | 判断与去向 |
|---|---|
| `doattack` → `ChooseAttack` | 忙碌或已死时由全局事件挡下。取显式目标或当前战斗目标，目标无效则结束。取得有效目标后会清理库存中可吃的物品。`beehive` 先跳 `attack`；其他目标依次判跑动、冬眠哈欠、震地冷却、挥击。跑动态有 `canrunningbutt` 时转身 180°、进 `running_butt_pre`，否则选 `pound`。未跑动时，普通形态有 `sleeper`、`hibernation` 且暂无 `Yawn` 冷却或打哈欠态才选 `yawn`，其后 `GroundPound` 未计时才选 `pound`。[事件](../../../raw/current/scripts/stategraphs/SGbearger.lua#L389-L403) [选招](../../../raw/current/scripts/stategraphs/SGbearger.lua#L39-L89) |
| `ACTIONS.ATTACK` | 动作表进 `attack_action`，从缓存动作取目标后直接去 `attack`。`attack` 再看 `cancombo` 决定普通挥击或进入 `attack_combo1`。[动作表](../../../raw/current/scripts/stategraphs/SGbearger.lua#L373-L386) [执行入口](../../../raw/current/scripts/stategraphs/SGbearger.lua#L778-L799) |
| 普通觅食动作 | `PICKUP`／`HARVEST`／`PICK` 进 `action`，第 15 帧尝试提交、置 `wantstoeat`、记进食时刻并请求 Brain 重评。`EAT` 进 `eat_loop` 到本状态超时才提交，蜂蜜类目标使等待加倍。`STEAL`／`HAMMER` 进 `steal`，第 32 帧提交缓存动作。[拾取与采收](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1577-L1604) [进食](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1615-L1646) [偷取与敲砸](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1681-L1706) |
| 全局 `attacked` | 活体先试电击逻辑。若空闲或有 `caninterrupt`／`frozen`，硬直态可进 `stagger_hit`，其他情况受通用硬直间隔挡控，按站姿进入 `hit`／`standing_hit`。砸地后段另有本状态的受击窗口。[全局受击](../../../raw/current/scripts/stategraphs/SGbearger.lua#L404-L420) [局部窗口](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1460-L1480) |

### 普通熊獾挥击、震地和哈欠

| 状态 | 帧、作用与边界 |
|---|---|
| `attack` | 第 10 帧结束对目标的转向追踪，第 29 帧生成挥击 FX，第 32／33 帧以当前位置前方偏移 1 为圆心扫弧，共用该次目标表。符合目标的范围用 `BEARGER_MELEE_RANGE`（6）加目标碰撞半径，弧角必须小于前向两侧各 90°。第 33 帧还做前方区域的 `DestroyStuff`，其工作物扫描是圆形并有自己的动作门禁。两帧目标表为空时对原目标发 `onmissother`。第 47 帧可打断，第 54 帧释放 `busy`，退出清理挥击 FX。[挥击帧](../../../raw/current/scripts/stategraphs/SGbearger.lua#L785-L852) [弧形判定](../../../raw/current/scripts/stategraphs/SGbearger.lua#L134-L192) [破坏 helper](../../../raw/current/scripts/stategraphs/SGbearger.lua#L93-L129) [范围常量](../../../raw/current/scripts/tuning.lua#L2659-L2664) |
| `pound` | 第 20 帧调用环式 `GroundPound`，重启 10 秒 `GroundPound` 冷却。环式组件排程分环判伤与破坏；进入该状态可来自两形态，跑动选招的普通震地分支在此处刷新冷却。[帧与冷却](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1152-L1188) [数值](../../../raw/current/scripts/tuning.lua#L2672-L2677) [分环任务](../../../raw/current/scripts/components/groundpounder.lua#L324-L361) |
| `yawn` | 第 22 帧开始 14 秒 `Yawn` 冷却，第 50 帧在半径 25 内查带 `sleeper` 或 `player` 标签且没有排除标签的候选。跳过自身、无效、冻结、被钉住或化石化的对象。有坐骑时先对坐骑发 `ridersleep`，再处理候选本身。对玩家发 `yawn`，其余依次查 `sleeper`、`grogginess` 组件并施加对应效果，前述分支使用 10 秒时长参数。两种组件都没有的非玩家候选收到无时长参数的 `knockedout` 事件。[时间线](../../../raw/current/scripts/stategraphs/SGbearger.lua#L735-L764) [受影响对象](../../../raw/current/scripts/stategraphs/SGbearger.lua#L8-L34) [数值](../../../raw/current/scripts/tuning.lua#L2676-L2678) |

弧形扫到对象只是进入判伤链。SG 在 `CanTarget` 后先记本段目标，再调用 `combat:DoAttack`，后者仍可拒绝命中。`weapontoss` 态收到实际 `onhitother` 才进入缴械，跳过重定向、`stronggrip`、防偷库存和 `nosteal` 手持装备。装甲连击也带此状态标签。[目标入表](../../../raw/current/scripts/stategraphs/SGbearger.lua#L152-L187) [战斗再判](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [命中通知](../../../raw/current/scripts/components/combat.lua#L715-L725) [缴械回调](../../../raw/current/scripts/prefabs/bearger.lua#L248-L279) [装甲连击标签](../../../raw/current/scripts/stategraphs/SGbearger.lua#L855-L867)

### 装甲熊獾连击、砸地和硬直

| 入口或阶段 | 帧、对象与后续 |
|---|---|
| `attack_combo1` → `attack_combo2` ↔ `attack_combo1a` | 首段第 32／33 帧扫弧，第 41 帧尝试续接；其后各段第 28／29 帧扫弧，第 37 帧尝试续接。每段两帧共用自己的目标表。续段只接同一个当前战斗目标，要求当时在计算攻击距离内、朝前夹角小于 90°。合格时后两段可交替，未续接则继续本段后续帧，按条件尝试硬直或后跳砸地。离开各段会恢复碰撞、清理速度覆写与 FX。[续段判定](../../../raw/current/scripts/stategraphs/SGbearger.lua#L301-L315) [首段](../../../raw/current/scripts/stategraphs/SGbearger.lua#L875-L952) [第二段](../../../raw/current/scripts/stategraphs/SGbearger.lua#L974-L1050) [第三段](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1072-L1135) |
| `butt_pre`／`running_butt_pre` | 连击后 `TryButt` 先挡恢复中，再选原目标或不同的当前战斗目标。目标须有效、未死亡或鬼魂化、位于后向两侧各小于 90°，且距离小于 8。跑动版由选招直接进入，前摇动画从第 22 帧播放。两种前摇动画结束后进 `butt`，有缓存目标位置才传给落击态。该态根据数据求后跳距离，缺省 3，限制 3～6。[后跳门禁](../../../raw/current/scripts/stategraphs/SGbearger.lua#L317-L345) [前摇转入](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1250-L1259) [跑动前摇](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1265-L1289) [跑动转入与落击位移](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1322-L1376) |
| `butt` → `butt_pst` | `butt` 第 8 帧在后方偏移 1 处震地并传入新目标表。第 9 帧用同表补半径 4 的圆形 AOE，已入表对象在范围内可被击退、此轮不重新判伤，未入表可新判伤。该帧另创建地陷并触发 `docollapse`。后段 `butt_pst` 进入时仍复用目标表再补一次 AOE，已入表跳过。延时的震地环也用该表，先后由各自实际执行时点决定。[落击帧](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1378-L1421) [后段入口](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1435-L1447) [AOE 查表](../../../raw/current/scripts/stategraphs/SGbearger.lua#L206-L241) [环查表](../../../raw/current/scripts/components/groundpounder.lua#L221-L234) [延时排程](../../../raw/current/scripts/components/groundpounder.lua#L324-L358) |
| `butt_pst` → `butt_face_hit` → `stagger_pre` | `butt_pst` 第 20 帧打开窗口，第 41 帧关闭。存活时，窗口内收到携带 `data.spdamage.planar` 的 `attacked` 事件则进 `butt_face_hit`。该态进场开放第二次受击窗口，第 28 帧关闭。同类事件在第 8 帧前到达会先记 `dostagger`，到第 8 帧执行，窗口内其后到达则立即进入硬直。两个事件处理都先试通用电击逻辑。检验对象是事件中的位面字段，并通过 `combat` 的伤害与事件处理取得。[两个窗口](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1460-L1535) [战斗处理](../../../raw/current/scripts/components/combat.lua#L652-L667) [事件载荷](../../../raw/current/scripts/components/combat.lua#L715-L723) |
| `stagger_pre`、`stagger_idle`、`stagger_hit` → `stagger_pst` | 进入 `stagger_pre` 时开始 6 秒 `stagger` 计时，起算包含硬直前摇。前摇动画结束后读计时器走 `stagger_idle` 或起身；硬直中被打可进 `stagger_hit`，再按计时是否已到返回硬直或起身。起身态第 67 帧以及离开起身态时都会调用 `StartButtRecovery()`。[起算及分流](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2037-L2119) [受击分流](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2125-L2163) [起身恢复](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2186-L2222) [6 秒常量](../../../raw/current/scripts/tuning.lua#L7964-L7972) |

后跳恢复以开始时的生命比例为快照。`healthdelta` 读取新生命比例，下降量**严格大于** `800 / 8000` 才解除恢复，满上限且无惩罚时相当于相对快照少了超过 800 生命。初生调用 `StartButtRecovery(true)`，首次解除仍禁用跑动版；解除时的 `canrunningbutt` 取最后传入的 `norunningbutt` 的反值。恢复中重复调用会更新这一参数，已有生命快照保留。[恢复回调](../../../raw/current/scripts/prefabs/bearger.lua#L707-L728) [初始接线](../../../raw/current/scripts/prefabs/bearger.lua#L809-L839) [阈值](../../../raw/current/scripts/tuning.lua#L7969-L7972)

### 死亡与月裂隙复苏状态

- `death` 的第 48 帧调用 `DropDeathLoot`。普通形态留尸时动画结束接通用 `corpse`，实体休眠可以提前要求替换。装甲形态 `nocorpse` 禁用留尸资格，实际运行到掉落帧时走地面掉落，见 [[reference/prefabs/bearger#死亡掉落与留尸|掉落与留尸链]]。[死亡帧](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1546-L1571) [休眠](../../../raw/current/scripts/components/health.lua#L556-L563) [通用动画尾](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) [装甲标记](../../../raw/current/scripts/prefabs/bearger.lua#L809-L818)
- 本图通过 `AddLunarRiftMutationStates` 注册尸体抽搐、变异与活体出场后段，并附上熊獾专用音效、胸肋符号和站姿。醒着的普通独立尸体走变异动画再生成装甲熊獾，直接替换分支见 [[reference/prefabs/bearger#普通尸体到装甲熊獾|复苏入口]]。[宿主覆写](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2276-L2319) [通用生成点](../../../raw/current/scripts/stategraphs/commonstates.lua#L2802-L2821)

## 常见陷阱与限制

- `GroundPound` 冷却限制 Brain 冲锋候选和未跑动时的 `ChooseAttack` 选招。`ChooseAttack` 的已跑动分支先于该冷却判断，所以脚本强派发的攻击事件仍应核对当时 SG 标签。[选招顺序](../../../raw/current/scripts/stategraphs/SGbearger.lua#L66-L87)
- 普通挥击扫两帧、装甲连击也每段扫两帧。判断重复受伤须区分同段共用表、跨段新建表以及砸地第 9 帧对已入表对象的额外击退。[普通挥击](../../../raw/current/scripts/stategraphs/SGbearger.lua#L812-L824) [装甲首段](../../../raw/current/scripts/stategraphs/SGbearger.lua#L883-L897) [砸地复用](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1381-L1406)

## 验证记录

- 源码审阅于 2026-11-22，Steam buildid 26474873。核对实际加载名、目标选择、普攻与环判伤、连击续招、砸地去重、硬直及死亡交接。
- 未覆盖全部冻、电、溺水、虚空状态的交叉优先级，也未核具体武器、护甲与网络表现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
