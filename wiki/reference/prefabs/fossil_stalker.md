---
title: "奇异的骨架（fossil_stalker）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "部署一枚化石碎片立起骨架，逐件垒到八枚。第五枚决定形态，正确形态在夜晚通过世界、献心人区域及大门门禁后可献心召唤。首次有效锤击即可拆散并返还已垒碎片。"
aliases: ["fossil_stalker", "奇异的骨架", "化石堆", "化石骨架拼装", "化石堆第五枚", "化石堆摆错", "化石骨架锤掉返还", "骨魔召唤", "远古织影者召唤"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fossil_mound.lua", "prefabs/fossil_piece.lua", "prefabs/shadowheart.lua", "prefabs/shadowheart_infused.lua", "components/trader.lua", "components/deployable.lua", "components/repairable.lua", "components/workable.lua", "components/lootdropper.lua", "components/areaaware.lua", "components/stalkermanager.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "prefabs/world.lua", "prefabs/atrium_gate.lua", "prefabs/stalker.lua", "stategraphs/SGstalker.lua", "standardcomponents.lua", "simutil.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 奇异的骨架（fossil_stalker）

## 快速判断

- 职责与适用：用化石碎片先部署再拼装的世界设施。第八枚打开交易组件，第五枚决定骨架是否拼对。献普通或附身的暗影心房后，按献心条件召起特定 `stalker` 实体。[放置](../../../raw/current/scripts/prefabs/fossil_piece.lua#L35-L42) · [阶段与形态](../../../raw/current/scripts/prefabs/fossil_mound.lua#L93-L117) · [换体](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L82)
- 优先使用：找成形、摆错和返料看[部署拼装与拆解](#部署拼装与拆解)。查中庭、非中庭和附身心房看[献心与召唤](#献心与召唤)。
- 重要副作用：有效锤击触发每次工作的回调，按已投入的碎片数掉落并移除骨架。献心通过后由交易组件先消耗心房，生成成功才移除骨架、让生成物进入复活动画并请求扣理智。[锤拆](../../../raw/current/scripts/prefabs/fossil_mound.lua#L120-L136) · [交易消耗](../../../raw/current/scripts/components/trader.lua#L129-L157) · [唤起](../../../raw/current/scripts/prefabs/fossil_mound.lua#L71-L81)
- 修改边界：本文覆盖骨架的部署、修复、拆除、交易和唤醒接线。化石材料获取见[[reference/prefabs/fossil-piece|化石碎片]]，两态心房来源见[[reference/prefabs/shadowhearts|暗影心房]]。生成后的完整战斗与 NPC 行为超出本页范围。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `fossil_stalker` 奇异的骨架 | `makemound("fossil_stalker")` 把字面名称交给内层 `Prefab(name, fn, ...)`。Transform／AnimState／SoundEmitter／Network、半径 0.45 静态碰撞、智能部署间距半径 1.6、`structure`、初始动画 `1_1` 在 `SetPristine` 前。 | 主模拟挂玩家检视、掉落、锤击、修复、交易及作祟组件，初始化为形态 1、已装 1 枚、交易禁用。放置预览沿用化石碎片工厂的 `fossil_piece_placer`，本厂仅返回主体。 [工厂及唯一返回](../../../raw/current/scripts/prefabs/fossil_mound.lua#L162-L230) · [间距调值](../../../raw/current/scripts/constants.lua#L2253-L2262) · [预览](../../../raw/current/scripts/prefabs/fossil_piece.lua#L107-L109) · [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L345735-L345737) |

## 部署拼装与拆解

1. **放第一枚。** `DEPLOY` 在主模拟经 `deployable:CanDeploy` 检查落点，默认模式走地图的 `CanDeployAtPoint`。碎片用默认放置间距，回调在落点生成骨架、播放修复音与处理放置时的角色碰撞，然后移除一枚碎片。[动作执行](../../../raw/current/scripts/actions.lua#L1608-L1642) · [门禁](../../../raw/current/scripts/components/deployable.lua#L104-L117) · [物品部署设置](../../../raw/current/scripts/prefabs/fossil_piece.lua#L81-L89) · [部署回调](../../../raw/current/scripts/prefabs/fossil_piece.lua#L35-L42)
2. **逐枚修复。** 化石碎片用 `MATERIALS.FOSSIL` 和 1 点工作修复量。候选动作查同材质与可修复标签。主模拟 `REPAIR` 到 `repairable:Repair` 后再次检查材质与工作值是否仍低于上限 8。一次成功操作消耗一枚，宿主回调把实际拼装枚数加一、同步工作值与动画。满 8 枚启用交易，正确完成的普通检视状态为 `COMPLETE`，错形态为 `FUNNY`。[候选](../../../raw/current/scripts/componentactions.lua#L1697-L1708) · [修复动作](../../../raw/current/scripts/actions.lua#L984-L999) · [工作量门禁](../../../raw/current/scripts/components/repairable.lua#L117-L123) · [扣料及回调](../../../raw/current/scripts/components/repairable.lua#L148-L182) · [拼装结算](../../../raw/current/scripts/prefabs/fossil_mound.lua#L109-L117) · [计数与检视](../../../raw/current/scripts/prefabs/fossil_mound.lua#L138-L146)
3. **第五枚首次进入可错阶段。** 只在修复跨过 5 枚的当次，骨架以自身为中心在 8.5 单位范围计数两种心房标签。计数用 `TheSim:CountEntities`，不走带可见性过滤的 `FindEntity`。命中查找时固定正确形态 1，零命中时随机结果映射到 1／2／3，形态 1 概率 3/5，其余各 1/5。这次决定后加第六至八枚不会重掷，读档也不会重新抽形态。[范围与标签](../../../raw/current/scripts/prefabs/fossil_mound.lua#L16-L26) · [计数及形态抽取](../../../raw/current/scripts/prefabs/fossil_mound.lua#L84-L117) · [读档](../../../raw/current/scripts/prefabs/fossil_mound.lua#L149-L159)
4. **拆解和存档。** 锤拆挂的是 `SetOnWorkCallback`，一次工作即播放岩石倒塌并退回 `moundsize` 枚化石碎片，然后移除自身。工作值随装填设为同一个数，锤拆结果不等它减到零。存档仅写非默认枚数、形态，读档把枚数限在 1–8、形态限在 1–3，并把旧 `wrong` 布尔当作形态 2 的兼容输入。[工作回调安装](../../../raw/current/scripts/prefabs/fossil_mound.lua#L197-L209) · [工作执行](../../../raw/current/scripts/components/workable.lua#L130-L164) · [固定掉落与移除](../../../raw/current/scripts/prefabs/fossil_mound.lua#L120-L136) · [掉落表消费](../../../raw/current/scripts/components/lootdropper.lua#L236-L240) · [存读档](../../../raw/current/scripts/prefabs/fossil_mound.lua#L149-L159)

## 献心与召唤

### 交易资格与实际门禁

- **满八枚才出现交易候选。** `trader:Enable` 提供 `trader` 标签，两种暗影心房均带 `tradable` 组件，物品的场景动作据标签与骑乘条件提出 `GIVE`。原版该对象走玩家 `give` 状态，第 13 帧执行缓存动作。服务端会重新询问 `AbleToAccept`，因此满件出现候选并不保证献心成功。[启用开关](../../../raw/current/scripts/prefabs/fossil_mound.lua#L109-L117) · [标签](../../../raw/current/scripts/components/trader.lua#L1-L13) · [普通心房](../../../raw/current/scripts/prefabs/shadowheart.lua#L71) · [附身心房](../../../raw/current/scripts/prefabs/shadowheart_infused.lua#L130) · [动作候选](../../../raw/current/scripts/componentactions.lua#L1869-L1877) · [状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1269-L1278) · [第 13 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12383-L12396)
- **实际校验。** 物品须为 `shadowheart` 或 `shadowheart_infused`，献心人须有 `areaaware`。错形态先报 `WRONGSHADOWFORM`。其余不合格条件报 `CANTSHADOWREVIVE`：当前世界已有管理器登记的骨魔实例、附身心房处于非洞穴世界、世界非夜晚、或献心人被区域组件判在 `Atrium` 而骨架近 8.5 单位内没有可见、带 `stargate` 且 `IsWaitingForStalker()` 的远古大门。[服务端入口](../../../raw/current/scripts/actions.lua#L2304-L2329) · [骨架校验](../../../raw/current/scripts/prefabs/fossil_mound.lua#L19-L43) · [区域标签读取](../../../raw/current/scripts/components/areaaware.lua#L85-L91) · [查找与可见性](../../../raw/current/scripts/simutil.lua#L31-L42)
- **登记与大门的边界。** 骨魔工厂推 `ms_registerstalker` 登记，世界的 `stalkermanager` 在实例 `onremove` 清引用。死亡但尚未移除的已登记实体，以及已登记的 NPC 都能挡住献心。大门等待谓词要求门当前处于 ON 类状态，且仪式进度尚未到 ACTIVE。[世界挂载](../../../raw/current/scripts/prefabs/world.lua#L594-L598) · [骨魔登记](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1508) · [清引用](../../../raw/current/scripts/components/stalkermanager.lua#L33-L44) · [存在判断](../../../raw/current/scripts/components/stalkermanager.lua#L59-L65) · [门状态与等待谓词](../../../raw/current/scripts/prefabs/atrium_gate.lua#L530-L547)

### 交易结果

| 心房与位置 | 新建实体及行为差异 |
|---|---|
| 普通暗影心房，非洞穴 | `stalker_forest`。本体用 `stalker` 显示名覆盖，简中名“复活的骨架”。 |
| 普通暗影心房，洞穴且献心人不在中庭 | `stalker`，洞穴战斗形态。 |
| 普通暗影心房，洞穴且献心人在中庭 | 接收回调重新找等待的大门，命中时生成 `stalker_atrium` 远古织影者，并让门和织影者互相记录。查门失败时回退到 `stalker`。这条回退没有放宽交易前置的找门门禁。 |
| 附身暗影心房，洞穴 | `stalker_npc`，也叫“远古织影者”。若献心人被判在中庭，交易前置仍要求大门等待，NPC 生成分支本身不另登记大门。 |

分支依据见[献心回调](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L69)、[四个注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799)、[地表显示名覆盖](../../../raw/current/scripts/prefabs/stalker.lua#L1598-L1600)与[简中译名](../../../raw/current/scripts/languages/chinese_s.po#L352800-L352817)。中庭门追踪后会登记死亡与移除监听、限制取钥匙、切换动画和光效。[大门追踪](../../../raw/current/scripts/prefabs/atrium_gate.lua#L475-L515)

交易默认消耗一枚心房，之后才调用 `OnAccept`。生成返回实体时，骨架取自己的坐标和朝向后移除，将新实体放在原位并进 `SGstalker.resurrect`，对献心人发出 `-40` 的理智变化请求。若没有生成实体，回调不会走换体和扣理智段。状态图入场无敌，播完入场动画后中庭形态转 `taunt`，其余转 `idle`，退出解除无敌。NPC 分支自身另有首次唤起记录和台词。[消耗顺序](../../../raw/current/scripts/components/trader.lua#L129-L157) · [换体与理智请求](../../../raw/current/scripts/prefabs/fossil_mound.lua#L71-L81) · [调值](../../../raw/current/scripts/tuning.lua#L2186) · [复活进态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L285-L304) · [NPC 首次分支](../../../raw/current/scripts/stategraphs/SGstalker.lua#L362-L373) · [转态及退出](../../../raw/current/scripts/stategraphs/SGstalker.lua#L391-L409)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | Wiki／源码入口 |
|---|---|---|
| 组件 `inspectable` | 主模拟读取完成或错形的普通检查状态。 | [[reference/components/inspectable|玩家检视]] · [回调](../../../raw/current/scripts/prefabs/fossil_mound.lua#L143-L146) |
| 组件 `repairable` 与 `workable` | 以化石材质实现逐件拼装，锤击工作回调拆解。 | [[reference/components/repairable|修复]] · [[reference/components/workable|工作]] · [接线](../../../raw/current/scripts/prefabs/fossil_mound.lua#L200-L210) |
| 组件 `trader` 与 `lootdropper` | 前者按组装计数启停并消费心房，后者用固定列表退回碎片。 | [[reference/components/trader|交易]] · [[reference/components/lootdropper|掉落]] · [接线](../../../raw/current/scripts/prefabs/fossil_mound.lua#L197-L214) |
| helper `MakeHauntableWork` | 挂 `hauntable` 并设回调。空回调返回 false，不推进工作。 | [[reference/components/hauntable|作祟组件]] · [挂载](../../../raw/current/scripts/prefabs/fossil_mound.lua#L216) · [实际 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `fossil_piece` 家族与 `collapse_small` | 碎片是部署者、拼装材料和拆除产物，预览沿物品。崩塌表现由拆解回调生成并设岩石材质。 | [[reference/prefabs/fossil-piece|化石碎片与预览]] · [[reference/prefabs/collapse_big|倒塌特效]] · [拆除](../../../raw/current/scripts/prefabs/fossil_mound.lua#L120-L136) |
| 两种心房与远古大门 | 两种物品供献心，门提供中庭资格并追踪中庭战斗形态。 | [[reference/prefabs/shadowhearts|暗影心房]] · [[reference/prefabs/atrium-key|远古大门的钥匙接口]] · [待命谓词](../../../raw/current/scripts/prefabs/atrium_gate.lua#L540-L547) |
| 四种 `stalker` | 独立实体按献心表生成。附身心房生成的 NPC 可读取同组的远古遗骸。 | 四种召唤结果及各自主体行为见 [[reference/prefabs/stalker#注册与构造|复活的骨架与远古织影者]]。中庭形态的活体召唤见 [[reference/prefabs/stalker-minions#召唤靠近和吞食|编织暗影]]。[活体召唤](../../../raw/current/scripts/prefabs/stalker.lua#L743-L765) · [四个注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799) · [[reference/prefabs/ancient_husk#织影者如何检视|远古遗骸的 NPC 台词]] |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 2026-11-21 源码审阅，Steam build 26474873。核实包装注册、简中名、碎片部署、五枚抽形、八枚交易、一次工作拆解、存档、世界与大门门禁、四个生成分支及复活状态图。
- 游戏未运行。未实测引擎实体计数对容器层级的覆盖、动作同步竞争、大门切换的场景时序或生成后的完整战斗及 NPC 行为。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
