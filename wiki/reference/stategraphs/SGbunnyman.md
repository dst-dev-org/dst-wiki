---
title: "兔人状态图（SGbunnyman）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "核对兔人普通咬击和吸血兔扑击的出手帧与命中门禁，以及进食、回家和死亡到留尸的执行时点。"
aliases: ["SGbunnyman", "兔人攻击帧", "吸血兔扑击", "兔人回家动作"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGbunnyman.lua", "stategraphs/commonstates.lua", "prefabs/bunnyman.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "components/combat.lua", "components/spawner.lua", "components/eater.lua", "entityscript.lua", "componentutil.lua", "actions.lua", "bufferedaction.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 兔人状态图（SGbunnyman）

## 快速判断

- **职责与适用**。[[reference/prefabs/bunnyman|兔人]]的主模拟挂载名为 `SGbunnyman`，图内部名为 `bunnyman`。吸血兔切换的是 Brain 和本体配置。攻击和移动状态仍由这个图按 `inst.vampire` 分流。兔人尸体和兔王召唤兔人的尸体也将此图交给尸体工厂，但走尸体状态。[宿主挂载](../../../raw/current/scripts/prefabs/bunnyman.lua#L681-L686)、[变异](../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L436)、[图的事件与分流](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L24-L53)、[图返回](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L584-L587)、[兔人尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L846-L849)、[兔王召唤兔人尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L868-L871)、[尸体装配](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)
- **优先入口**。出手时的目标及落空条件查[攻击事件与结算帧](#攻击事件与结算帧)，到家门口仍未收入住户查[动作执行](#动作执行)，掉落去向查[死亡与留尸](#死亡与留尸)。选择追击或归巢的条件归[[reference/mechanisms/ai/bunnymanbrain|行为树]]。

## 关键流程

### 攻击事件与结算帧

| 阶段 | 门禁及作用 | 后续与证据 |
|---|---|---|
| `TryAttack` → `doattack` | 组件能攻击时推送带候选目标的事件，已有 `attack` 状态标签时也可直接报真。图收到事件后要求有生命组件且尚未死亡，还要求当前状态未带 `busy`，或有 `hit` 而没有 `electrocute`。事件处理器按 `inst.vampire` 决定进入哪个攻击状态。 | 状态收到事件时不读取事件目标。[组件尝试](../../../raw/current/scripts/components/combat.lua#L829-L843)、[事件入口](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L24-L32) |
| 常态 `attack` | 入态停止物理移动、启动攻击冷却并播 `atk`。从入态起第 13 帧调用无目标参数的 `DoAttack()`，随后清除 `attack` 和 `busy`，等动画结束回 `idle`。 | `DoAttack` 在执行时读取 `combat.target`，若前摇中换目标，第 13 帧会尝试对新目标出手。[攻击状态](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L200-L226)、[目标回取](../../../raw/current/scripts/components/combat.lua#L1120-L1132) |
| 吸血 `hn_attack` | 入态停止并清除移动和缓冲动作，启动冷却，从前摇动画第 4 帧开始播。入态目标存在且没有 `locomotor` 时，位移系数按与它的平方距离计算。其余情况取 1。第 11 帧提高位移速度，第 12 帧调用 `DoAttack()` 尝试出手。 | 第 12 帧读取当时的 `combat.target` 并检查能否命中。第 17 帧清物理覆盖并去掉 `jumping`，第 22 帧加 `caninterrupt`。提前离开且仍带 `jumping` 时，`onexit` 清物理覆盖并停止。[起步与动画](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L461-L488)、[时间线与清理](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L490-L533)、[目标回取](../../../raw/current/scripts/components/combat.lua#L1120-L1132) |
| 命中判定 | 未切走状态且跑到该帧时才发生尝试。有效、在场、可被打且满足距离及适用命中角度的目标可进入后续结算。 | 距离或角度失败时走未命中分支。普通被打需要通过硬直恢复和状态门禁才能切到 `hit`。冻结、触电等还有各自的入口，可另行切态。[命中几何](../../../raw/current/scripts/components/combat.lua#L1059-L1098)、[未命中](../../../raw/current/scripts/components/combat.lua#L1147-L1154)、[冻结](../../../raw/current/scripts/stategraphs/commonstates.lua#L51-L59)、[触电与受击](../../../raw/current/scripts/stategraphs/commonstates.lua#L282-L320) |

### 动作执行

| 动作入口 | 实际执行 | 条件与证据 |
|---|---|---|
| `EAT` → `eat` | 入态停止移动并播进食，入态第 20 帧才尝试执行缓冲动作。 | 动作执行端重新读取目标或动作物品，仍须有 `edible` 和兔人的 `eater` 才会走食物消费。组件实际消费还查 `PrefersToEat`。[路由与时间线](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L3-L10)、[进食状态](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L229-L251)、[动作](../../../raw/current/scripts/actions.lua#L799-L810)、[消费门禁](../../../raw/current/scripts/components/eater.lua#L198-L204) |
| `GOHOME` → `gohome` | 公用简单动作状态在第 4 帧尝试执行，兔屋仍有 `spawner` 时由该组件核对住户身份和是否已占用。 | 缓冲目标失效时，动作函数不会执行。进入动作函数后，若行动者的 `force_onwenthome_message` 字段为真值，先给行动者发 `onwenthome`。目标仍有 `spawner` 时，住户匹配且房屋未占用时将住户挂到房屋下并移出场景，否则在行动者上触发 `gohomefailed` 并结束这次动作。依次查找的 `spawner`、`childspawner`、`hideout` 都缺失时，向房屋目标发 `onwenthome` 并移除行动者，动作返回成功。[路由](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L3-L10)、[延迟](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L577-L582)、[helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L488-L523)、[缓冲有效性](../../../raw/current/scripts/bufferedaction.lua#L22-L46)、[动作](../../../raw/current/scripts/actions.lua#L2957-L2972)、[户籍检查](../../../raw/current/scripts/components/spawner.lua#L295-L321) |
| `PICKUP`、`EQUIP`、`ADDFUEL` → `pickup` | 共用拾取外观和第 10 帧执行点。 | 实际生效由各自缓冲动作结算。`PerformBufferedAction` 要求仍有缓冲动作，再调用其 `Do`，后者检查动作有效性。[路由](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L3-L10)、[注册](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L573-L582)、[缓冲执行](../../../raw/current/scripts/entityscript.lua#L1687-L1711)、[缓冲动作](../../../raw/current/scripts/bufferedaction.lua#L22-L49) |

### 移动与中断

- `locomote` 消费移动意图。常态的走和跑交给共同状态组，走、跑循环都在第 4 帧推进，分别在第 12、8 帧停住物理。吸血形态用 `hn_walk_*` 与 `hn_run_*`。带目标进入 `hn_walk` 时才记步行起点，走循环超时可把旧值带回新一轮循环。跑步先把速度设为步行值，跑前摇和每次跑步循环逐步逼近配置跑速。[分流](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L33-L53)、[常态脚步](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L537-L563)、[步行时钟](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L326-L350)、[加速](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L377-L434)
- 睡眠、冻结、触电、击退、跳船、溺沉与虚空坠落注册共用事件或状态组。兔人专有的普通受击状态停物理、刷新反应冷却后回 `idle`，吸血兔受击改播自己的声效并记下一次声音门禁。[事件列表](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L12-L32)、[受击](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L254-L278)、[共同状态](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L565-L585)

### 死亡与留尸

- 兔人死亡态取事件的 `afflicter` 记录为 `causeofdeath`，普通路径移除碰撞并结算死亡掉落。若有寄生死亡标志且世界的寄生管理器在，跳过本次掉落，等死亡动画结束事件时转管理器复活入口。其余在动画完成时转 `corpse`。[死亡态](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L147-L175)
- `DropDeathLoot` 依据 `health.is_corpsing` 选择缓存掉落或在当前位置放出。`corpse` 状态通过公用代码尝试按图名生成 `bunnymancorpse`，合格时复制原实体外观并接收已缓存掉落。吸血兔设 `sg.mem.nocorpse`，会被尸体资格检查拦下。生成后的尸体沿用同一图的尸体状态。[掉落](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[生成状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2590)、[资格](../../../raw/current/scripts/componentutil.lua#L1472-L1480)、[保留与传递](../../../raw/current/scripts/componentutil.lua#L1546-L1579)、[吸血标志](../../../raw/current/scripts/prefabs/bunnyman.lua#L433-L436)

## 常见陷阱与限制

- **位移系数在入态确定，攻击目标在出手时读取。** 吸血兔进扑击状态后保持当次位移系数。第 12 帧回取当前战斗目标，按执行时的位置与命中角度等条件判定，仍可能落空。[位移计算与出手帧](../../../raw/current/scripts/stategraphs/SGbunnyman.lua#L475-L512)、[目标与距离](../../../raw/current/scripts/components/combat.lua#L1120-L1132)、[命中几何](../../../raw/current/scripts/components/combat.lua#L1072-L1098)

## 验证记录

- 源码审阅覆盖主模拟挂载、普通与吸血两种攻击、移动与动作执行、死亡及留尸入口。
- 未覆盖通用异常状态的逐帧行为、全部寄生复活流程及客户端动画表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
