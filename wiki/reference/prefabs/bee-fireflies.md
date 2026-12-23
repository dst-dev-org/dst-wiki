---
title: "蜜蜂、杀人蜂与萤火虫（bee、killerbee、fireflies）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "prefabs/bee.lua 的两个注册（工蜂 bee、杀人蜂 killerbee）与 fireflies.lua 的萤火虫：捕虫网活捉、蜂巢／蜂箱出入口与遇袭／被网触发巢放杀人蜂的防御链、春季工蜂变脸与作祟真换杀人蜂、随身 2 天计时与 murder 结算、萤火虫发光窗口才可网捕（夜间或落地短暂复亮）与 CAVE 燃料／配方消费。"
aliases: ["bee", "killerbee", "fireflies", "蜜蜂", "杀人蜂", "萤火虫", "捉萤火虫", "捉蜜蜂", "捕蜂"]
tags: [prefab, creature, item]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/bee.lua", "prefabs/fireflies.lua", "prefabs/beebox.lua", "prefabs/beehive.lua", "prefabs/wasphive.lua", "prefabs/beequeenhive.lua", "prefabs/books.lua", "prefabs/hats.lua", "prefabs/pumpkin_lantern.lua", "prefabs/oasislake.lua", "prefabs/watertree_pillar.lua", "prefabs/tumbleweed.lua", "prefabs/mininglantern.lua", "prefabs/decor_lamp.lua", "prefabs/lightbulb.lua", "prefabs/corpses_defs.lua", "prefabs/wormwood.lua", "prefabs/skilltree_wormwood.lua", "prefabs/walter.lua", "prefabs/catcoon.lua", "brains/beecommon.lua", "brains/beebrain.lua", "brains/killerbeebrain.lua", "stategraphs/SGbee.lua", "stategraphs/commonstates.lua", "standardcomponents.lua", "components/combat.lua", "components/playerprox.lua", "components/stackable.lua", "components/eater.lua", "components/armor.lua", "components/lootdropper.lua", "componentutil.lua", "components/kramped.lua", "entityreplica.lua", "actions.lua", "componentactions.lua", "prefabs/bugnet.lua", "prefabs/balatro_machine.lua", "components/childspawner.lua", "recipes.lua", "wx78_moduledefs.lua", "map/forest_map.lua", "map/layouts.lua", "map/static_layouts/grotto.lua", "map/static_layouts/moonbaseone.lua", "map/static_layouts/adventure_portal_layout.lua", "map/static_layouts/deciduous_pond.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "screens/redux/scrapbookdata.lua", "simutil.lua", "components/mutatedbuzzardmanager.lua", "prefabs/beeguard.lua", "prefabs/wormwood_lightflier.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 蜜蜂、杀人蜂与萤火虫（bee、killerbee、fireflies）

本页覆盖三个注册：`bee`（工蜂）、`killerbee`（杀人蜂）——同一个文件 `bee.lua` 的两个导出——以及 `fireflies.lua` 的 `fireflies`（萤火虫）。蜂箱／蜂窝／蜂王巢等建筑只在"出入口"层面描述，建筑本体与蜂王归后续批次；蝴蝶本体页已收口，本页不展开。

## 快速判断

- 职责与适用：蜂类是 100 点生命、可飞行、可被活捉进背包的小型生物（工蜂采粉产蜜、杀人蜂主动攻击）；萤火虫是无 health 的发光实体（暗态 `NOCLICK`），发光窗口可网捕、堆叠 40，是光源配方材料与 CAVE 燃料。[bee 工厂](../../../raw/current/scripts/prefabs/bee.lua#L139-L246)、[萤火虫工厂](../../../raw/current/scripts/prefabs/fireflies.lua#L168-L251)
- 优先使用：查注册与名称看[注册与构造](#注册与构造)；查蜂巢放蜂与防御看[蜂巢出入口与蜂群防御](#蜂巢出入口与蜂群防御)；查萤火虫为什么点不到、什么时候能网看[萤火虫的发光门禁](#萤火虫的发光门禁)；查抓进背包后怎么计时、死亡／murder 给什么看[捕获态](#捕获态入包叠放与随身计时)；查用途看[获得与消费](#获得与消费)。
- 重要副作用：攻击或网捕一只蜜蜂：尝试设目标后，若当前仍有战斗目标且有带 childspawner 的巢，则走巢释放分支、以杀人蜂形态放出在巢孩子（受门禁与失败保护），随后向 30 格（春季放大）内的其他蜜蜂共享目标（无家候选可响应，异巢排除只在双方都有 homeseeker 且候选确属异巢时生效）；春季工蜂只换杀人蜂外观并主动攻击 4 格内目标，作祟才会真换成 `killerbee` 注册；萤火虫只在发光时可交互（暗态 `NOCLICK`，白天落地也有短暂复亮窗口），抓进背包后不腐坏。[防御链](../../../raw/current/scripts/brains/beecommon.lua#L12-L34)、[春季换装](../../../raw/current/scripts/prefabs/bee.lua#L251-L259)、[作祟替换](../../../raw/current/scripts/standardcomponents.lua#L1186-L1201)、[GetOnHauntChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1170-L1184)、[DoChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1133-L1167)、[发光门禁](../../../raw/current/scripts/prefabs/fireflies.lua#L125-L131)
- 修改边界：养殖、产蜜与防卫设施见 [[reference/prefabs/beebox|蜂箱]]、[[reference/prefabs/beehive|蜂窝]]和[[reference/prefabs/wasphive|杀人蜂蜂窝]]。蜂王巢 `beequeenhive`、蜂王及守卫蜂 `beeguard` 的本体另行覆盖，蝴蝶 `butterfly` 已有独立页，蚊子与光飞者见 [[reference/prefabs/mosquito-lightflier]]。

## 注册与构造

`prefablist.lua` 按文件名登记 `"bee"` 与 `"fireflies"`；`bee.lua` 的 return 同时导出 `bee` 与 `killerbee` 两个 prefab（不是循环注册，是两个显式条目）。[登记](../../../raw/current/scripts/prefablist.lua#L115)、[fireflies 登记](../../../raw/current/scripts/prefablist.lua#L431)、[bee 导出](../../../raw/current/scripts/prefabs/bee.lua#L319-L320)、[fireflies 导出](../../../raw/current/scripts/prefabs/fireflies.lua#L253)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bee` | `commonfn("bee_build", { "worker", "pollinator" })` → `workerbee()`：pristine 前加公用标签＋`MakeInventoryFloatable`＋`MakeFeedableSmallLivestockPristine`（`small_livestock`／`show_spoilage` 标签），`SetPristine()` 后主模拟挂 locomotor→SG→stackable→inventoryitem→lootdropper→workable→可燃可冻→health／combat→sleeper→knownlocations→inspectable→tradable，再挂 `pollinator`、`beebrain`、工蜂音效，`MakeFeedableSmallLivestock`（960 秒） | 监听 `isspring`：春季换 build `bee_angry_build`、物品图标换 `killerbee`，否则还原。[构造](../../../raw/current/scripts/prefabs/bee.lua#L261-L289)、[春季换装](../../../raw/current/scripts/prefabs/bee.lua#L251-L259)、[公用工厂](../../../raw/current/scripts/prefabs/bee.lua#L139-L246)、[livestock 标签](../../../raw/current/scripts/standardcomponents.lua#L1026-L1029) |
| `killerbee` | 同一 `commonfn`，build `bee_angry_build`，附加标签 `killer`／`scarytoprey`；主模拟段同上，无 pollinator，Brain 换 `killerbeebrain`、音效换杀人蜂组，`MakeHauntablePanic` | 选敌半径 `SpringCombatMod(8)`（春季 ×1.33）；不做采粉，有巢且无目标时回家。[构造](../../../raw/current/scripts/prefabs/bee.lua#L297-L317)、[选敌](../../../raw/current/scripts/prefabs/bee.lua#L115-L124) |
| `fireflies` | `fn` 单工厂：Transform／AnimState／Physics／**Light**／Network → 光源参数（半径 1、色 `(180,195,150)/255`、强度上限 0.5、`EnableClientModulation`）→ 标签 `firefly`／`cattoyairborne`／`flying`／`NOBLOCK`／`NOCLICK` → 网络量 `_fadeval`／`_faderate` → `SetPristine` 后主模拟挂 playerprox→inspectable→workable→stackable→inventoryitem→tradable→fuel→hauntable | 无 health／combat／brain：不是战斗生物。`stackable` 显式 `STACK_SIZE_SMALLITEM`＝40 且 `forcedropsingle`；`fuel` 值 `LARGE_FUEL`＝180 秒、类型 `FUELTYPE.CAVE`；`workable` 构造后立刻 `SetWorkable(false)`（见[发光门禁](#萤火虫的发光门禁)）。[工厂](../../../raw/current/scripts/prefabs/fireflies.lua#L168-L251)、[堆叠与燃料](../../../raw/current/scripts/prefabs/fireflies.lua#L223-L237) |

主模拟组件顺序里 `locomotor` 先于 `SetStateGraph`（SGbee）；萤火虫没有 locomotor／SG／brain，全靠回调与世界事件驱动。蜂类两个注册共用 `beecommon` 的遇袭／被网回调（见[蜂巢出入口](#蜂巢出入口与蜂群防御)）。[监听](../../../raw/current/scripts/prefabs/bee.lua#L234-L235)

### 名称核验

实显名取自 `chinese_s.po` 的 NAMES 键：`NAMES.BEE`＝蜜蜂、`NAMES.KILLERBEE`＝杀人蜂、`NAMES.FIREFLIES`＝萤火虫；关联建筑的 `NAMES.BEEBOX`＝蜂箱。[BEE](../../../raw/current/scripts/languages/chinese_s.po#L341984-L341987)、[KILLERBEE](../../../raw/current/scripts/languages/chinese_s.po#L346974-L346977)、[FIREFLIES](../../../raw/current/scripts/languages/chinese_s.po#L345534-L345537)、[BEEBOX](../../../raw/current/scripts/languages/chinese_s.po#L341989-L341992)

## 蜂巢出入口与蜂群防御

| 出入口 | 行为 | 条件与证据 |
|---|---|---|
| 蜂箱 `beebox` 出蜂 | 默认普通池 4，春季取 `ceil(4×1.33)`＝6。后续放出与补充的默认非春季基准分别为 37.5 和 120 秒，组件周期有波动 | 构造时白天且非冬季才启动，随后由 `iscaveday` 和光照事件控制。启动会把外部放蜂时钟归零。详见[[reference/prefabs/beebox|蜂箱]]。[接线](../../../raw/current/scripts/prefabs/beebox.lua#L285-L303)、[启动重置时钟](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[季节](../../../raw/current/scripts/prefabs/beebox.lua#L223-L235)、[基准](../../../raw/current/scripts/tuning.lua#L1162-L1164) |
| 蜂箱产蜜 | 蜜蜂当前满粉回巢时触发 `Grow()` 加一，采收上限六份。实体休眠可开启基础 300 秒计时 | 唤醒暂停时可保留余时，随后回巢增长可续用，详见[[reference/prefabs/beebox#产蜜如何推进|产蜜时序]]。[回巢](../../../raw/current/scripts/prefabs/beebox.lua#L144-L152)、[设置](../../../raw/current/scripts/prefabs/beebox.lua#L280-L282) |
| 蜂箱收割放蜂 | 非冬季且采收者未激活 `wormwood_bugs` 时尝试释放巢内蜂 | 满足库存、有效性和落点等门禁才会实际生成。[收割](../../../raw/current/scripts/prefabs/beebox.lua#L122-L142)、[释放](../../../raw/current/scripts/components/childspawner.lua#L758-L792) |
| 野生蜂窝 `beehive` | 平时出工蜂，非致死的有效受击可令蜂池按显式 `killerbee` 释放 | 200 生命值，普通死亡固定掉三蜂蜜和一蜜脾。默认紧急池 8、统计半径 20，致死击先移除出蜂组件。详见[[reference/prefabs/beehive|蜂窝]]。[受击及死亡](../../../raw/current/scripts/prefabs/beehive.lua#L77-L97)、[配置](../../../raw/current/scripts/prefabs/beehive.lua#L182-L199)、[掉落](../../../raw/current/scripts/prefabs/beehive.lua#L205) |
| 杀人蜂蜂窝 `wasphive` | 普通池、紧急池在默认构造里各填 5、8。未启动常规放出，且写的 `childspawner` 字段未配置 `childname`。基础补充周期 20 秒，有默认波动 | 近端距离严格小于 10，远端维持距离严格小于 13。转近时选最近的可见活玩家，`wormwood_bugs` 可跳过该次放蜂。各释放入口和两池门禁见[[reference/prefabs/wasphive|杀人蜂蜂窝]]。[近端](../../../raw/current/scripts/prefabs/wasphive.lua#L33-L43)、[初始化](../../../raw/current/scripts/prefabs/wasphive.lua#L131-L158)、[迟滞](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[最近可见活玩家](../../../raw/current/scripts/simutil.lua#L64-L80)、[远端范围检测](../../../raw/current/scripts/simutil.lua#L159-L171)、[容量](../../../raw/current/scripts/components/childspawner.lua#L315-L329) |
| 蜂王巢 `beequeenhive` | 生长计时器到点变 `beequeenhivegrown`；蜂巢基座持有蜂王，蜂王被移除才重新计时；蜂王本体由 `SpawnPrefab("beequeen")` 生成 | 本页只定位：蜂王与蜂王巢战斗归后续批次。[蜂王移除重计时](../../../raw/current/scripts/prefabs/beequeenhive.lua#L125-L131)、[蜂王生成](../../../raw/current/scripts/prefabs/beequeenhive.lua#L137-L147)、[生长计时](../../../raw/current/scripts/prefabs/beequeenhive.lua#L313-L322) |

**防御链**（蜂类两注册共用）：蜜蜂监听 `attacked` 与 `worked` 两个事件，回调内分三段。**目标**：先尝试 `SetTarget(attacker)` 锁定攻击者。**巢释放**：仅当此时 `combat:HasTarget()` 成立、它有 homeseeker 家且巢上挂着 childspawner，才当场向巢调用 `ReleaseAllChildren(attacker, "killerbee")`——普通与紧急两池按各自门禁依次放出、扑向攻击者，连续 3 次生成失败即止；目标显式无敌（`health.invincible`）只让这次释放调用提前退出。**共享**：`ShareTarget` 在其后单独执行、自行做 `ShouldAggro` 检查（不受释放段的 HasTarget／无敌分支拦截）——基准 30 格经 `SpringCombatMod`（春季放大），限额从 10 扣除巢内在巢孩子数，**先扣再尝试释放**：扣减在进入巢释放分支后、调用 `ReleaseAllChildren` 前完成，释放因目标显式无敌直接返回或生成连续失败时扣减不回补；异巢排除只在共享者与候选**都有 homeseeker 且候选确属异巢**时生效（无家的候选不受此限）。[回调](../../../raw/current/scripts/brains/beecommon.lua#L12-L39)、[共享消费](../../../raw/current/scripts/components/combat.lua#L188-L214)、[放蜂门禁](../../../raw/current/scripts/components/childspawner.lua#L758-L792)、[监听](../../../raw/current/scripts/prefabs/bee.lua#L234-L235)

**春季变脸与作祟替换**：工蜂在春季只换外观（build 与物品图标）并启用 4 格主动选敌，注册名仍是 `bee`；与此外观切换不同，工蜂**作祟**按 `HAUNT_CHANCE_HALF` 掷运（`MakeHauntableChangePrefab(inst, "killerbee")`）真正替换成 `killerbee` 注册：原地生成新实体、继承适用状态（堆叠／湿度／腐坏进度等）与旧巢关系，随后移除原工蜂。真正以 `killerbee` 注册出场的有：工蜂作祟替换、巢防放出、杀人蜂窝、"angrybees"世界生成，以及[[reference/prefabs/balatro_machine#普通奖励惩罚与实体牌|小丑的 BEES 奖励]]。两组表分别请求 4／2 只，经过 `WASPHIVE_ENABLED` 门禁后，单只找到落点才生成。奖励回调把 `inst.doer` 传作目标，机器工厂未设置该字段。两套选敌都会跳过点亮 `wormwood_bugs` 技能的 Wormwood。[春季换装](../../../raw/current/scripts/prefabs/bee.lua#L251-L273)、[作祟替换接线](../../../raw/current/scripts/prefabs/bee.lua#L283-L284)、[替换实现](../../../raw/current/scripts/standardcomponents.lua#L1186-L1201)、[GetOnHauntChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1170-L1184)、[DoChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1133-L1167)、[春季选敌](../../../raw/current/scripts/prefabs/bee.lua#L126-L137)、[技能豁免](../../../raw/current/scripts/prefabs/skilltree_wormwood.lua#L350-L357)、[两组奖励](../../../raw/current/scripts/prefabs/balatro_machine.lua#L35-L57)、[刷出和门禁](../../../raw/current/scripts/prefabs/balatro_machine.lua#L154-L193)、[使用者字段](../../../raw/current/scripts/prefabs/balatro_machine.lua#L220-L237)

**行为侧**：工蜂白天在 30 格内找花采粉（`pollinator` 记账），夜里／冬季／采满 6 朵回巢消失；Wormwood 盛放（bloom 阶段 >0）时会带上 `beebeacon` 标签，工蜂改为在其 30 格内游荡不去采粉。杀人蜂追击半径 25、时长 10（春季 ×1.33），记住出生点为家。[工蜂行为树](../../../raw/current/scripts/brains/beebrain.lua#L70-L80)、[蜂招引](../../../raw/current/scripts/prefabs/wormwood.lua#L305-L315)、[招引接线](../../../raw/current/scripts/prefabs/wormwood.lua#L465-L469)、[杀人蜂行为树](../../../raw/current/scripts/brains/killerbeebrain.lua#L24-L35)

**针对性装备与伤害**：蜂类两注册都带 `bee` 标签，养蜂帽（`beehat`，配方丝绸 8＋绳 1）的 armor 挂 `{ "bee" }` 标签，耐久 1050（150×10×0.7）、对带该标签攻击者的减伤 80%——armor 只对"攻击者或武器带匹配标签"的目标生效。Walter 构造期自带 `allergictobees`，蜂类命中时额外 +10 点伤害（`BEE_ALLERGY_EXTRADAMAGE`）。[护甲标签判定](../../../raw/current/scripts/components/armor.lua#L126-L137)、[养蜂帽](../../../raw/current/scripts/prefabs/hats.lua#L282-L302)、[数值](../../../raw/current/scripts/tuning.lua#L1871-L1872)、[加伤](../../../raw/current/scripts/prefabs/bee.lua#L56-L58)、[Walter 标签](../../../raw/current/scripts/prefabs/walter.lua#L1138-L1138)

## 萤火虫的发光门禁

萤火虫的光与交互由同一组回调控制：稳态规则是夜里、玩家退出 5 格外且不在包内才 `fadein`，白天或玩家进入 3 格内则 `fadeout`（playerprox 近 3／远 5 迟滞，进近与退远两侧都回调 `updatelight`）。例外在落地：丢出后**当场**执行 `fadein`，约 2–3 秒另有**一次**按这条稳态规则的复查（邻近进出本身也会独立即时回调）。[updatelight](../../../raw/current/scripts/prefabs/fireflies.lua#L125-L131)、[playerprox 近3远5](../../../raw/current/scripts/prefabs/fireflies.lua#L239-L241)、[迟滞实现](../../../raw/current/scripts/components/playerprox.lua#L44-L59)、[落地回调](../../../raw/current/scripts/prefabs/fireflies.lua#L133-L139)

- **只有发光时能网**：`workable` 构造后立即 `SetWorkable(false)`；`fadein` 开始的同一帧解除 `NOCLICK`、恢复 workable 并开灯；渐暗归零时先加 `NOCLICK` 屏蔽点击，workable 再延后约 1.5–2.5 秒关闭。所以暗态萤火虫既点不中也不能网，但可网窗口不等于夜间——白天放生后的短暂复亮同样可网（见下条）。[初始禁用](../../../raw/current/scripts/prefabs/fireflies.lua#L217-L221)、[淡入恢复](../../../raw/current/scripts/prefabs/fireflies.lua#L69-L79)、[变暗处理](../../../raw/current/scripts/prefabs/fireflies.lua#L56-L67)、[延时禁用](../../../raw/current/scripts/prefabs/fireflies.lua#L29-L43)
- **入包即灭**：`onputininventory` 取消淡变任务、把强度清零并禁用 Light；捡起来不是光源——它是配方材料与燃料，不是随身照明。[入包](../../../raw/current/scripts/prefabs/fireflies.lua#L141-L150)
- **落地复亮**：被丢出后**当场**执行 `fadein`（重置 workable 为 1、解除 `NOCLICK`、开灯），白天落地同样立即可网；约 2–3 秒后另有**一次**按昼夜与靠近条件的复查，需要熄灭时走渐变 `fadeout`、亮度归零才加 `NOCLICK` 关交互。可网窗口不保证 2–3 秒：邻近进出 3／5 格两侧都会独立回调复查，可能提前结束或延长窗口；整叠萤火虫逐只弹出分开落地。[ondropped](../../../raw/current/scripts/prefabs/fireflies.lua#L133-L139)、[邻近回调](../../../raw/current/scripts/prefabs/fireflies.lua#L239-L241)、[淡出归零](../../../raw/current/scripts/prefabs/fireflies.lua#L50-L67)
- **客户端同步**：亮度走自定义 netvar `_fadeval`／`_faderate`＋`Light:EnableClientModulation`，客户端监听 `onfaderatedirty` 自行插值，不依赖 REPLICATABLE_COMPONENTS 白名单（其组件里只有 `inventoryitem`／`stackable` 在白名单）。[netvar](../../../raw/current/scripts/prefabs/fireflies.lua#L196-L197)、[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)
- 萤火虫**没有 `perishable`**：抓进背包不会"饿死"，是四类活体里唯一无限期存放的。

## 捕获态：入包、叠放与随身计时

**捕获（三注册同链）**：`inventoryitem.canbepickedup = false`——不能徒手捡，只能捕虫网；`canbepickedupalive = true` 表示允许以活体入包。捕虫网对 `workable`（动作 NET、工作次数 1）的目标执行 `WorkedBy`，回调里把**实体本体**塞进工人背包：蜜蜂播完音效进包后回到 idle 并停掉嗡嗡声，萤火虫入包即灭。[bee 标志位](../../../raw/current/scripts/prefabs/bee.lua#L187-L191)、[bee OnWorked](../../../raw/current/scripts/prefabs/bee.lua#L47-L54)、[fireflies OnWorked](../../../raw/current/scripts/prefabs/fireflies.lua#L152-L156)、[NET 动作](../../../raw/current/scripts/actions.lua#L1860-L1879)、[网具](../../../raw/current/scripts/prefabs/bugnet.lua#L56-L70)（10 耐久、每网 1 点、武器伤害 4.25）

**随身计时（仅蜂类）**：`MakeFeedableSmallLivestock(inst, TUNING.TOTAL_DAY_TIME*2, …)`＝960 秒＝2 天。机制上不是饥饿值：`perishable` 在**进容器**（背包、箱子等都会触发 `onputininventory`）才 `StartPerishing`，落地即 `StopPerishing`；图鉴同样记 960 秒。萤火虫没有这套组件。[接线](../../../raw/current/scripts/prefabs/bee.lua#L237)、[开关](../../../raw/current/scripts/standardcomponents.lua#L980-L1002)、[图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L140)

| 结算 | 触发 | 结果 | 证据 |
|---|---|---|---|
| 喂食续命 | 往活体上喂任意它 `eater` 接受的食物（蜂类 eater 是默认杂食组） | `oneat` 把 `perishable:SetPercent(1)` 重置为满鲜 | [oneat](../../../raw/current/scripts/standardcomponents.lua#L931-L935)、[默认食性](../../../raw/current/scripts/components/eater.lua#L22-L24) |
| 容器内到点 | 960 秒走完且还在容器里 | 给容器所属者推 `murdered` 事件（`negligent=true`）并按**叠内每只**抽好掉落，先 `Remove` 本体，再逐组 `GiveItem` 进容器（放不下落原地） | [onperish](../../../raw/current/scripts/standardcomponents.lua#L937-L974) |
| 玩家 murder | 对背包中活体执行 MURDER（health 未带 `cannotmurder` 标签即可，蜂类默认可 murder） | 本体先从背包取出放到执行者脚下，推 `murdered`／`killed` 事件，按叠内每只各抽一次掉落**直接塞进执行者背包**，然后 `Remove`；不走 SG 死亡状态、无尸体 | [候选](../../../raw/current/scripts/componentactions.lua#L2752-L2756)、[结算](../../../raw/current/scripts/actions.lua#L3167-L3202) |
| 落地放生 | 丢出（含从叠里拆分） | `OnDropped` 重置 workable 为 1、SG 回 catchbreath／idle，整叠逐只分离各自落地；春季外观不在这里刷新，只随 `isspring` 监听在换季时切换 | [bee OnDropped](../../../raw/current/scripts/prefabs/bee.lua#L60-L80)、[换季监听](../../../raw/current/scripts/prefabs/bee.lua#L270-L273)、[fireflies OnDropped](../../../raw/current/scripts/prefabs/fireflies.lua#L133-L139) |

**堆叠**：蜂类 `stackable` 未写上限，落组件默认 `STACK_SIZE_MEDITEM`＝20；萤火虫显式 40（`STACK_SIZE_SMALLITEM`）且 `forcedropsingle`。图鉴各行一致（蜂 20、萤火虫 40）。[默认](../../../raw/current/scripts/components/stackable.lua#L28-L28)、[常量](../../../raw/current/scripts/tuning.lua#L81-L83)、[蜂图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L140)、[萤火虫图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L517)

**死亡掉落（世界态被杀）**：SGbee 的 `death` 状态 `DropDeathLoot`，走随机表抽 1 件：蜂蜜权重 1、螫刺权重 5——即蜂蜜 1/6≈16.7%、螫刺 5/6≈83.3%（权重不是概率）。萤火虫无 health，不存在"击杀"结算；它离开世界的常规路径只有被网捕入包。[death 状态](../../../raw/current/scripts/stategraphs/SGbee.lua#L53-L75)、[随机表](../../../raw/current/scripts/prefabs/bee.lua#L195-L198)、[抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L112)

**尸体边界**：SGbee 挂了通用尸体状态（名字拼成 `beecorpse`），但替换成尸体要过 `CanEntityBecomeCorpse`：需要 forcecorpse、尸体保留系统或月裂变异之一，普通击杀都不满足，死蜂按默认 2 秒侵蚀消失；尸体保留链还显式排除带 `insect`＋`smallcreature` 标签的虫子。`beecorpse`／其 -tiny 理智光环定义存在（corpses_defs），但快照内没有常规生成入口。[corpse 状态](../../../raw/current/scripts/stategraphs/SGbee.lua#L378-L378)、[替换条件](../../../raw/current/scripts/componentutil.lua#L1546-L1563)、[替换入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2534)、[虫类排除](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L382-L385)、[定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L554-L569)

**作祟与淘气值**：工蜂作祟按 `HAUNT_CHANCE_HALF` 真正换成杀人蜂（`MakeHauntableChangePrefab`：成功后生成新 `killerbee`、继承适用状态与旧巢关系并移除原工蜂）、杀人蜂作祟惊慌；萤火虫只有 HAUNT_TINY 值没有自定义作祟效果。淘气值表 `NAUGHTY_VALUE` 里没有蜂类与萤火虫的键——杀它们不涨克劳斯值。[工蜂作祟](../../../raw/current/scripts/prefabs/bee.lua#L283-L284)、[替换实现](../../../raw/current/scripts/standardcomponents.lua#L1186-L1201)、[GetOnHauntChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1170-L1184)、[DoChangePrefab](../../../raw/current/scripts/standardcomponents.lua#L1133-L1167)、[萤火虫](../../../raw/current/scripts/prefabs/fireflies.lua#L243-L244)、[淘气查表](../../../raw/current/scripts/components/kramped.lua#L89-L89)、[表](../../../raw/current/scripts/constants.lua#L2270-L2298)

## 获得与消费

### 蜜蜂

| 环节 | 内容 | 证据 |
|---|---|---|
| 获得 | 蜂箱／野生蜂窝放出；世界生成 "bees" 档直接放 `beehive`＋散蜂；风滚开箱 0.1 概率出活蜂（带仇恨，受 `BEEHIVE_ENABLED` 世界设置门禁）；被驯养的猫猫好感礼物第 6 档含活蜂 | [世界生成](../../../raw/current/scripts/map/forest_map.lua#L187)、[风滚](../../../raw/current/scripts/prefabs/tumbleweed.lua#L197-L199)、[猫猫](../../../raw/current/scripts/prefabs/catcoon.lua#L167-L179) |
| 消费 | 配方材料：蜂箱（木板 2＋蜜脾 1＋蜂×4）、蜂雷（木板 1＋蜂×4＋燧石 1）；拆解蜂王冠返还蜂×4。蜂类不是 WX-78 扫描对象——"bee"电路的扫描数据来自蜂王（上限 10） | [蜂箱](../../../raw/current/scripts/recipes.lua#L450-L450)、[蜂雷](../../../raw/current/scripts/recipes.lua#L509-L509)、[拆解](../../../raw/current/scripts/recipes.lua#L1685)、[扫描源](../../../raw/current/scripts/wx78_moduledefs.lua#L1210) |
| 产出 | 死亡掉蜂蜜（≈16.7%）或螫刺（≈83.3%）；蜂箱产蜜链见 [[reference/prefabs/honey]] | [随机表](../../../raw/current/scripts/prefabs/bee.lua#L195-L198) |

### 萤火虫

| 环节 | 内容 | 证据 |
|---|---|---|
| 获得与世界生成 | 森林房间 "fireflies" 档放置；水浸林 `waterlogged_tree_area` 布局每处 0.4 概率放 1 只、最多 10 只；洞穴静置布局 grotto 2 处、月亮基地 moonbaseone 3 处、冒险之门 5+ 处、落叶塘 3 处；[[reference/prefabs/pond-and-oasis#绿洲湖的充水与干涸|绿洲湖]]在沙暴开启且有 `regrowth` 标记时尝试补到 3 只，此时湖仍可能因阻挡而等待充水；大树干（watertree_pillar）在相位切入白天时，若树中心半径 28 内萤火虫少于 10 只，有 70% 概率发起一次补充尝试。最多试 10 个落点，找到未受阻的位置才生成 1 只；南瓜灯死亡掉 1 只 | [翻译表](../../../raw/current/scripts/map/forest_map.lua#L198)、[水浸林](../../../raw/current/scripts/map/layouts.lua#L63-L67)、[grotto](../../../raw/current/scripts/map/static_layouts/grotto.lua#L274-L274)、[moonbaseone](../../../raw/current/scripts/map/static_layouts/moonbaseone.lua#L88-L88)、[冒险之门](../../../raw/current/scripts/map/static_layouts/adventure_portal_layout.lua#L430-L430)、[落叶塘](../../../raw/current/scripts/map/static_layouts/deciduous_pond.lua#L142-L142)、[绿洲](../../../raw/current/scripts/prefabs/oasislake.lua#L19-L53)、[补充门禁](../../../raw/current/scripts/prefabs/oasislake.lua#L145-L164)、[充水重试](../../../raw/current/scripts/prefabs/oasislake.lua#L113-L118)、[白天监听](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L502)、[大树干补充](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L372-L404)、[计数半径](../../../raw/current/scripts/tuning.lua#L6353)、[南瓜灯](../../../raw/current/scripts/prefabs/pumpkin_lantern.lua#L113-L125) |
| 配方消费 | 薇诺娜的聚光灯（缝纫带 1＋金 2＋萤火虫 1，两版）、南瓜灯（南瓜 1＋萤火虫 1）、矿工帽（草帽 1＋金 1＋萤火虫 1）、WX-78 强光电路（扫描数据 6＋萤火虫 1＋基础光电路 1）、隐者修屋一阶（贝壳 10＋木板 10＋萤火虫 1） | [探照灯](../../../raw/current/scripts/recipes.lua#L305-L305)、[聚光灯名](../../../raw/current/scripts/languages/chinese_s.po#L354899-L354902)、[便携版](../../../raw/current/scripts/recipes.lua#L311-L311)、[南瓜灯](../../../raw/current/scripts/recipes.lua#L430-L430)、[矿工帽](../../../raw/current/scripts/recipes.lua#L431-L431)、[强光电路](../../../raw/current/scripts/recipes.lua#L772-L772)、[修屋](../../../raw/current/scripts/recipes.lua#L1536) |
| 燃料消费 | `fuel` 值 180 秒、类型 CAVE：可喂给矿工帽（CAVE 型 fueled）、灯笼（`lantern`，CAVE 型）、餐桌灯（`decor_lamp`）。发光浆果的燃料值是 90 秒，萤火虫是它的两倍 | [fuel 侧](../../../raw/current/scripts/prefabs/fireflies.lua#L235-L237)、[LARGE_FUEL](../../../raw/current/scripts/tuning.lua#L1687)、[灯笼](../../../raw/current/scripts/prefabs/mininglantern.lua#L265-L278)、[矿工帽](../../../raw/current/scripts/prefabs/hats.lua#L772-L778)、[餐桌灯](../../../raw/current/scripts/prefabs/decor_lamp.lua#L74-L84)、[浆果对照](../../../raw/current/scripts/prefabs/lightbulb.lua#L56-L58)；[[reference/prefabs/decor-tableware|餐桌花瓶与餐桌灯]] |
| WX-78 扫描 | `fireflies` 是 light 电路的扫描源（上限 2 份） | [扫描定义](../../../raw/current/scripts/wx78_moduledefs.lua#L830-L830) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`workable` | NET 动作、1 次；萤火虫初始禁用、随光照开关；蜂掉落／入包后重置 | 主模拟；`workleft > 0` 才加 `NET_workable` 标签 | [[reference/components/workable]]；[bee 挂载](../../../raw/current/scripts/prefabs/bee.lua#L201-L204)、[fireflies 挂载](../../../raw/current/scripts/prefabs/fireflies.lua#L217-L221) |
| 组件：`inventoryitem`＋`stackable` | 只能网不能捡；蜂叠 20（默认）、萤火虫叠 40＋单只落地 | 主模拟；客户端可拾性走 inventoryitem replica | [[reference/components/inventoryitem]]；[标志位](../../../raw/current/scripts/prefabs/bee.lua#L187-L191)、[上限默认](../../../raw/current/scripts/components/stackable.lua#L28-L28) |
| 组件：`perishable` | 蜂类进容器 2 天；落地暂停；到点 murder 结算 | 只有 `MakeFeedableSmallLivestock` 这一份；萤火虫无 | [[reference/components/perishable]]；[开关](../../../raw/current/scripts/standardcomponents.lua#L980-L1002) |
| 组件：`eater` | 被喂食重置满鲜；蜂类默认杂食 | 主模拟（helper 挂载）；lightflier 的蔬菜限食见姊妹页 | [oneat](../../../raw/current/scripts/standardcomponents.lua#L931-L935) |
| 组件：`combat`／`health` | 蜂 100 血、伤 10、周期 2、距离 0.6；萤火虫无战斗组件 | 主模拟； combat 在 replica 白名单 | [数值](../../../raw/current/scripts/tuning.lua#L1104-L1109)、[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26) |
| 组件：`pollinator` | 工蜂采粉记账，满 6 朵回巢并触发蜂箱加蜜 | 仅 `bee`；`killerbee` 不挂 | [[reference/components/pollinator]]；[挂载](../../../raw/current/scripts/prefabs/bee.lua#L279) |
| 组件：`fuel` | 萤火虫当 CAVE 燃料（180 秒） | 仅 `fireflies`；蜂类无 | [配置](../../../raw/current/scripts/prefabs/fireflies.lua#L235-L237) |
| 组件：`playerprox` | 萤火虫 3/5 格玩家接近即熄灭 | 仅 `fireflies`，主模拟 | [配置](../../../raw/current/scripts/prefabs/fireflies.lua#L239-L241) |
| 组件：`armor`（帽侧） | 养蜂帽按 `bee` 标签吸收蜂类伤害 80% | 装备侧消费，仅对带匹配标签的攻击者 | [判定](../../../raw/current/scripts/components/armor.lua#L126-L137)、[养蜂帽](../../../raw/current/scripts/prefabs/hats.lua#L282-L302) |
| Replica／同步 | 蜂：combat／health／inventoryitem／stackable 在白名单；萤火虫：inventoryitem＋stackable＋自定义 fade netvar | 客户端判定与插值 | [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[netvar](../../../raw/current/scripts/prefabs/fireflies.lua#L196-L197) |
| SG／Brain：`SGbee`／`beebrain`／`killerbeebrain` | 飞行、采粉、回巢、死亡；杀人蜂追击 | 主模拟；共用 beecommon 回调 | [SG](../../../raw/current/scripts/stategraphs/SGbee.lua#L380-L380)、[工蜂](../../../raw/current/scripts/brains/beebrain.lua#L63-L89)、[杀人蜂](../../../raw/current/scripts/brains/killerbeebrain.lua#L24-L35) |
| API／数据：`ACTIONS.NET`／`MURDER` | 捕捉与处决入口 | NET 门禁在工作组件；MURDER 门禁在 health 标签 | [NET](../../../raw/current/scripts/actions.lua#L1860-L1879)、[MURDER](../../../raw/current/scripts/actions.lua#L3167-L3202) |
| API／数据：`NAUGHTY_VALUE` | 蜂类与萤火虫无键、不涨淘气 | 克劳斯结算按 prefab 查表 | [表](../../../raw/current/scripts/constants.lua#L2270-L2298)、[消费](../../../raw/current/scripts/components/kramped.lua#L89-L89) |
| 关联 Prefab：`butterfly` | 同属可网捕活体，含放生种花与月药变形 | **本体页已收口**：[[reference/prefabs/butterfly]]，本页不重复 | [[reference/prefabs/butterfly]] |
| 关联 Prefab：`honey`／`stinger` | 蜂的死亡掉落与蜂箱产物 | 物品侧各归其页 | [[reference/prefabs/honey]]；[掉落](../../../raw/current/scripts/prefabs/bee.lua#L195-L198) |
| 关联 Prefab：`beebox`／`beehive`／`wasphive`／`beequeenhive` | 蜂的三类巢与蜂王巢（出蜂／防御／产蜜宿主） | [[reference/prefabs/beebox]]、[[reference/prefabs/beehive]]、[[reference/prefabs/wasphive]]分别维护宿主，蜂王巢接线见源码 | [蜂王巢](../../../raw/current/scripts/prefabs/beequeenhive.lua#L137-L147) |
| 关联 Prefab：`beeguard` | 守卫蜂（嗡嗡蜜蜂）：独立注册，仅蜂王战斗与薇克巴顿 `book_bees` 召出 | 不归本页展开 | [书侧召出](../../../raw/current/scripts/prefabs/books.lua#L884-L928)、[注册](../../../raw/current/scripts/prefabs/beeguard.lua#L587-L587) |
| 关联 Prefab：`pumpkin_lantern` | 南瓜灯死亡固定掉 1 只萤火虫；萤火虫又是它的配方材料 | 互链 | [[reference/prefabs/pumpkin-lantern]]；[掉落](../../../raw/current/scripts/prefabs/pumpkin_lantern.lua#L113-L125) |
| 关联 Prefab：`wormwood_lightflier` | Wormwood 技能宠（独立注册） | 见 [[reference/prefabs/mosquito-lightflier]] | [注册](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L207-L207) |
| 资源：`anim/bee.zip` 等 | 蜂用 bank `bee`、build `bee_build`／`bee_angry_build`；萤火虫自用 bank/build `fireflies` | 工蜂春季只是换 build，不是换实体 | [assets](../../../raw/current/scripts/prefabs/bee.lua#L13-L20)、[fireflies assets](../../../raw/current/scripts/prefabs/fireflies.lua#L1-L4) |

## 常见陷阱与限制

- **误区：春季工蜂变成了杀人蜂**。春季只是换 build／图标并启用 4 格选敌，注册名与血量掉落仍是 `bee`；以 `killerbee` 注册出场的是工蜂作祟替换、巢防放出、杀人蜂窝（靠近／受击／点燃／作祟）、"angrybees"生成与"小丑"（balatro_machine）BEES 奖励。[换装](../../../raw/current/scripts/prefabs/bee.lua#L251-L259)、[作祟替换](../../../raw/current/scripts/prefabs/bee.lua#L283-L284)
- **边界：网一只带巢蜂会拉出巢内杀人蜂**。`worked` 事件与 `attacked` 同链：回调先 `SetTarget`，再向有效巢 `ReleaseAllChildren(attacker, "killerbee")`（受门禁与失败保护，目标显式无敌只让这次释放调用提前退出），随后单独执行共享——按 30 格（春季放大）向其他蜜蜂共享目标，无家候选可响应，异巢排除只在双方都有 homeseeker 且候选确属异巢时生效。[防御链](../../../raw/current/scripts/brains/beecommon.lua#L12-L39)
- **边界：杀人蜂蜂窝的近端放蜂依赖状态转换。** 有可见活玩家距巢小于 13 时就维持已进入的近态，后到的玩家不会重触发。通过近端、受击、点燃或作祟只是调用入口，最终还要过两池门禁。野外成群的杀人蜂亦有 `angrybees` 世界生成映射与小丑 BEES 奖励。[迟滞](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[远端范围检测](../../../raw/current/scripts/simutil.lua#L159-L171)、[[reference/prefabs/wasphive#两个蜂池怎样补充和释放|两池接线]]、[世界生成](../../../raw/current/scripts/map/forest_map.lua#L210)、[奖励表](../../../raw/current/scripts/prefabs/balatro_machine.lua#L38-L38)。
- **边界：萤火虫暗态点不到，但可网不限于夜间**。渐暗归零先加 `NOCLICK`、workable 再延后禁用；可网窗口有两类——夜间自然发光（进 3 格内触发熄灭、退出 5 格外恢复），或丢出落地后的短暂复亮（白天也有）。[门禁](../../../raw/current/scripts/prefabs/fireflies.lua#L56-L67)、[落地](../../../raw/current/scripts/prefabs/fireflies.lua#L133-L139)
- **边界：抓萤火虫没有保质期**。萤火虫没有 `perishable`，可以在包里无限存放；蜂类是 2 天，喂食重置。[接线对比](../../../raw/current/scripts/prefabs/bee.lua#L237)
- **边界：蜂死亡不留尸体**。常规击杀不满足 `CanEntityBecomeCorpse` 的任一分支，死蜂 2 秒侵蚀消失；`beecorpse` 定义存在但没有常规生成入口。[条件](../../../raw/current/scripts/componentutil.lua#L1546-L1563)
- **边界：蜂掉蜂蜜权重 1／螫刺权重 5**。总权重 6 归一化后蜂蜜约 16.7%，不是 10% 或 50%。[抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L112)
- **未核验**：`BEEBOX_*`／`BEEHIVE_*` 世界设置关闭时的完整行为；蜂箱烧毁后的掉落细节；FEED 动作在蜂类身上的候选可达性；皮肤。

## 验证记录

- 源码审阅：2026-11-14，Steam buildid 26474873。核对 `prefabs/bee.lua` 全文（两注册工厂、标签、组件序、NET／loot／livestock／春季／作祟接线）、`prefabs/fireflies.lua` 全文（光照门禁、捕获与入包出包、燃料、网络同步）、`brains/beecommon.lua`／`beebrain.lua`／`killerbeebrain.lua` 全文、`stategraphs/SGbee.lua` 全文（死亡与尸体状态）、`prefabs/beebox.lua`／`beehive.lua`／`wasphive.lua` 的出蜂／产蜜／防御链、`prefabs/beequeenhive.lua` 的蜂王生成与生长计时（只定位）、`prefabs/books.lua` 的 book_bees 召出段、`prefabs/hats.lua` 养蜂帽段、`components/armor.lua` 标签判定、`prefabs/wormwood.lua` 蜂招引段与 `skilltree_wormwood.lua` 技能定义、`prefabs/walter.lua` 过敏标签、`standardcomponents.lua` 的 livestock/perishable/murder 链、`components/stackable.lua` 默认上限、`components/lootdropper.lua` 抽取、`actions.lua` 的 NET／MURDER、`componentactions.lua` 候选、`prefabs/bugnet.lua` 网具、`prefabs/balatro_machine.lua` 的 BEES 奖励、`components/childspawner.lua` 释放链、`prefabs/pumpkin_lantern.lua` 死亡掉落、`prefabs/oasislake.lua`／`watertree_pillar.lua`／`map/layouts.lua`／`map/forest_map.lua` 的生成入口、`prefabs/tumbleweed.lua`／`catcoon.lua` 获得侧、`prefabs/mininglantern.lua`／`decor_lamp.lua`／`lightbulb.lua` 燃料消费、`recipes.lua` 相关条目、`wx78_moduledefs.lua` 扫描定义、`componentutil.lua`／`stategraphs/commonstates.lua`／`prefabs/corpses_defs.lua`／`components/mutatedbuzzardmanager.lua` 尸体链、`entityreplica.lua` 白名单、`tuning.lua`／`constants.lua` 数值、`chinese_s.po` 名称键、`scrapbookdata.lua` 三行。
  未覆盖：世界设置关闭分支的完整行为、蜂箱烧毁掉落、皮肤与音效资源内容、`beequeen`／`beeguard` 战斗本体。
- 修订复验：2026-11-15（B20 外部检视 R02–R04）。工蜂作祟替换（`MakeHauntableChangePrefab`／`DoChangePrefab` 继承与移除链）、萤火虫落地即时复亮与近 3／远 5 迟滞（`ondropped`／`fadein`／`updatefade`／playerprox 迟滞实现）、防御链 `HasTarget` 门禁／`ReleaseAllChildren` 门禁与失败保护／`ShareTarget` 的 SpringCombatMod 与限额扣除、杀人蜂窝近 10／远 13 迟滞。
- 游戏运行：未运行。百分比由权重表推导（1/6、5/6）；天数由 `total_day_time`＝480 秒推导（960 秒＝2 天）。
- 结构检查：`validate_page.py --check-indexes` 通过（见交付回报）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 捕捉与处决：[[reference/components/workable]]、[[reference/components/perishable]]
- 巢与产物：[[reference/prefabs/honey]]、[[reference/prefabs/pumpkin-lantern]]
- 同族页面：[[reference/prefabs/butterfly]]（本体已收口）、[[reference/prefabs/mosquito-lightflier]]
- 光源装备：[[reference/prefabs/lantern]]

返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|Prefab 索引]]。
