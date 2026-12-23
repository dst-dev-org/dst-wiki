---
title: "蜂蜡与蜡纸（beeswax／waxpaper）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "打包链上游材料：蜂蜡由蜜脾兑换、遇火熔毁消失，可直接蜡封巨型作物与无面南瓜（植物与雪人则需蜂蜡喷雾）；蜡纸由蜂蜡＋莎纸合成，是捆绑包装（bundlewrap）的直接材料，并随捆绑物资拆包返还。两件都不是防潮道具。"
aliases: ["beeswax", "waxpaper", "蜂蜡", "蜡纸", "蜜蜡", "蜡", "打包装材料", "蜡封"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beeswax.lua", "prefabs/waxpaper.lua", "components/wax.lua", "components/waxable.lua", "components/tradable.lua", "components/trader.lua", "components/teleporter.lua", "prefabs/waxed_plant_common.lua", "components/propagator.lua", "prefabs/hats.lua", "prefabs/veggies.lua", "prefabs/snowman.lua", "prefabs/pigking.lua", "prefabs/wormhole.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜂蜡与蜡纸（beeswax／waxpaper）

## 快速判断

- 职责与适用：两件打包链上游材料——蜂蜡（蜜脾 1 → 蜂蜡 1）合成蜡纸（莎纸 1＋蜂蜡 1），蜡纸再配绳成捆绑包装；成品链主章节在 [[reference/prefabs/bundle]]，本页写材料侧构造、熔毁与涂蜡能力。蜂蜡的涂蜡消费端分两类：裸蜂蜡直接生效的巨型作物与无面南瓜（不需喷雾），以及需蜂蜡喷雾的植物与雪人。
- 优先使用：改材料数值走 [[reference/prefabs/bundle|打包链]] 与配方表；让蜂蜡能涂自定义目标挂 `waxable`（见[典型接入](#让蜂蜡可涂自定义目标)）。
- 重要副作用：蜂蜡不可点燃也不传火（无 `burnable`／`propagator`，亦无燃料组件），收到 `firemelt` 后 10 秒熔毁消失（不转物；期间可被取消事件打断，见[蜂蜡熔毁](#蜂蜡熔毁)）；蜡纸可燃可引燃（`SMALL_BURNTIME`）、可作燃料（15），挂 `tradable` 组件——猪王拒收，但可经通用 GIVE 交给 `alltrader` 目标（普通虫洞满足一般赠礼门禁时会接收并对物品尝试传送，能否传送取决于虫洞是否已激活配对）。[熔毁监听](../../../raw/current/scripts/prefabs/beeswax.lua#L69-L71)、[蜡纸燃烧](../../../raw/current/scripts/prefabs/waxpaper.lua#L41-L44)
- 修改边界：服务端配置＋事件监听；`wax`／`waxable` 均不在引擎同步白名单，交互由标签（`meltable`／`waxable`／`needswaxspray`／`waxspray`）两端配合。本页不展开植物蜡封后的装饰变体细节。

## 注册与构造

| 注册名 | 中文名 | 构造要点 | 差异与证据 |
|---|---|---|---|
| `beeswax` | 蜂蜡 | `inspectable`＋`wax`＋`inventoryitem`（`SetSinks(true)` 落水沉）＋`stackable` 40；pristine 加 `meltable` 标签 | 监听 `firemelt`／`stopfiremelt`／`onputininventory` 三事件实现熔毁互锁；作祟仅弹飞（`MakeHauntableLaunch`）。[fn](../../../raw/current/scripts/prefabs/beeswax.lua#L38-L76) |
| `waxpaper` | 蜡纸 | `inspectable`＋`inventoryitem`＋`stackable` 40＋`fuel`（`SMALL_FUEL`＝15）＋`tradable` | `MakeInventoryFloatable("med")` 浮水（未设 sinks）；`MakeSmallBurnable(SMALL_BURNTIME)`＋引燃器（闪点 10–15）；拾取声 `paper`；作祟只弹飞、不点燃。[fn](../../../raw/current/scripts/prefabs/waxpaper.lua#L6-L47) |

名称核验：蜂蜡 [po:342095-342097](../../../raw/current/scripts/languages/chinese_s.po#L342095-L342097)、蜡纸 [po:354705-354707](../../../raw/current/scripts/languages/chinese_s.po#L354705-L354707)。

配方与来源：蜂蜡＝蜜脾 1（科学 2 档，[recipes.lua L464](../../../raw/current/scripts/recipes.lua#L464-L464)）；蜡纸＝莎纸 1＋蜂蜡 1（科学 2 档，[L463](../../../raw/current/scripts/recipes.lua#L463-L463)）。除配方外，蜂蜡另在 `pumpkin_carving` 静态布局布点（[L95](../../../raw/current/scripts/map/static_layouts/pumpkin_carving.lua#L95-L95)）；蜡纸的生成点＝配方＋捆绑物资拆包返还（`bundle` loot 表每包 1 张，[注册](../../../raw/current/scripts/prefabs/bundle.lua#L678-L678)、[生成](../../../raw/current/scripts/prefabs/bundle.lua#L279-L281)，主章节见 [[reference/prefabs/bundle]]）——SpawnPrefab／map／scenarios 反查未命中，数据驱动的 loot 表已逐条核对。蜂蜡的其他消费：战斗号子罐（Battle Call Canister，beeswax 2，[L195](../../../raw/current/scripts/recipes.lua#L195-L195)，[po:341865-341867](../../../raw/current/scripts/languages/chinese_s.po#L341865-L341867)）与蜂蜡喷雾（beeswax 3，[L872](../../../raw/current/scripts/recipes.lua#L872-L872)）。

## 蜂蜡熔毁

`propagator` 在热源**传播期间**把 `firemelt` 事件推给其传播范围内带 `frozen` 或 `meltable` 标签的实体（吸热冷源不推；传播停止或热源移除时，对当时范围内的实体改推 `stopfiremelt`，[propagator.lua L183-L217](../../../raw/current/scripts/components/propagator.lua#L183-L217)、[停止段](../../../raw/current/scripts/components/propagator.lua#L238-L243)、[移除段](../../../raw/current/scripts/components/propagator.lua#L47-L61)）；蜂蜡**首次**收到 `firemelt` 启动单个 10 秒任务，后续同事件**不续时**（[beeswax.lua L32-L35](../../../raw/current/scripts/prefabs/beeswax.lua#L32-L35)），任务到期 `_OnFireMelt`：

- 已睡着（`IsAsleep`，无人观看）→ 直接 `Remove`；
- 否则进入熔化表现：`persists=false`（熔化中不存档）、不可拾取、`NOCLICK`，播放 `melt` 动画后在 `animover`／`entitysleep` 时移除；
- 任务触发前收到 `stopfiremelt` 或放入背包（`onputininventory`）→ 取消任务恢复原状；触发时熔毁监听已拆除，此后事件不再影响。[实现](../../../raw/current/scripts/prefabs/beeswax.lua#L6-L36)

## wax 组件与蜡封链

`wax` 组件本身只带 `is_spray` 开关（[wax.lua](../../../raw/current/scripts/components/wax.lua#L1-L27)）；涂蜡有两层门槛——**动作候选层**：目标须有 `waxable` 标签且 `needswaxspray` 与蜡品 `waxspray` 标签**相等**才出 `WAX` 候选（[componentactions.lua L1941-L1944](../../../raw/current/scripts/componentactions.lua#L1941-L1944)）；**组件结算层**：`Waxable:Wax` 只有单向防护——目标要喷雾而蜡品非喷雾时直接失败（[waxable.lua L38-L41](../../../raw/current/scripts/components/waxable.lua#L38-L41)），反向（不需喷雾目标×喷雾蜡品）不受组件层拦截，只有绕过动作直接调组件才会通过。

原版 `waxable` 宿主分三类（动作层只要求目标 `needswaxspray` 与蜡品 `waxspray` 标签相等，[componentactions.lua L1941-L1943](../../../raw/current/scripts/componentactions.lua#L1941-L1943)）：

- **植物全需喷雾**：浆果丛、草、树枝、农田作物、树类等经 `MakeWaxablePlant` 挂组件并 `SetNeedsSpray()`（[standardcomponents.lua L1681-L1685](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685)）；**雪人在可蜡封状态**（`CheckWaxable`：已堆叠或非 small 且未蜡封时才挂 `waxable` 并 `SetNeedsSpray(true)`，[snowman.lua L366-L384](../../../raw/current/scripts/prefabs/snowman.lua#L366-L384)）需喷雾——`Waxable:Wax` 对非喷雾蜡品直接失败，蜂蜡不消耗；
- **巨型作物直接涂裸蜂蜡**：`SetWaxfn(dowaxfn)` 未设喷雾，蜡封生成 `<名>_oversized_waxed` 装饰变体（含雕刻部件转移，[veggies.lua L897-L898](../../../raw/current/scripts/prefabs/veggies.lua#L897-L898)、[dowaxfn](../../../raw/current/scripts/prefabs/veggies.lua#L290-L304)）；
- **无面南瓜（pumpkinhat）直接涂裸蜂蜡**：`SetWaxfn(pumpkin_onwax)` 蜡封后移除 `perishable`／`waxable` 组件、停止腐烂（[hats.lua L6167-L6168](../../../raw/current/scripts/prefabs/hats.lua#L6167-L6168)、[回调](../../../raw/current/scripts/prefabs/hats.lua#L6078-L6084)）。

**蜡封植物与雪人的材料是蜂蜡喷雾**（`beeswax_spray`，暗影锻造 2 档：梦魇燃料 5＋蜂蜡 3＋蚊囊 2，[recipes.lua L872](../../../raw/current/scripts/recipes.lua#L872-L872)），其 `wax` 组件 `SetIsSpray()` 后带 `waxspray` 标签（[beeswax_spray.lua L131](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L131-L131)）。蜡封成功 = `WaxPlant` 把植株替换成对应 `_waxed` 装饰变体（保留皮肤与动画帧），蜡品按 `finiteuses`→`stackable`→整件顺序扣减（[waxed_plant_common.lua L543-L585](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)、[waxable.lua L43-L59](../../../raw/current/scripts/components/waxable.lua#L43-L59)）。

**防潮口径**：蜂蜡没有 `moistureimmunity` 类机制，本体 `SetSinks(true)` 落水沉；蜡纸也无防潮字段（浮水但会被水淋湿）。两件物品与"给物品防水"无关——防水属于装备／容器机制（B08 冰页的水汽口径同样不涉及本页）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`wax` | 蜂蜡标记为蜡品；喷雾版加 `waxspray` | 服务端 | [[reference/components/wax]] |
| 组件：`waxable` | 涂蜡目标侧：waxfn 回调＋喷雾匹配门槛 | 原版宿主＝植物／雪人（需喷雾）与巨型作物／无面南瓜（直接涂） | [[reference/components/waxable]] |
| 组件：`stackable`／`inventoryitem` | 双件 40 叠；蜂蜡沉、蜡纸浮 | 服务端配置 | [蜂蜡](../../../raw/current/scripts/prefabs/beeswax.lua#L63-L67)、[蜡纸](../../../raw/current/scripts/prefabs/waxpaper.lua#L21-L21) |
| 组件：`fuel`／`burnable`／`propagator` | 蜂蜡无 fuel（只有 wax）；蜡纸 15 燃料＋可燃 | 服务端 | [蜡纸](../../../raw/current/scripts/prefabs/waxpaper.lua#L36-L44) |
| 组件：`tradable` | 蜡纸挂 `tradable` 但 `goldvalue` 默认 0——猪王 `AcceptTest` 只收正换金值／万圣有效糖果／`pig_token`，蜡纸三项皆不满足被拒收；通用 GIVE 仍可交给 `alltrader` 目标——普通虫洞（pristine 即带 `trader`＋`alltrader`，`acceptnontradable=true` 且无专属接受测试）会接收并对物品尝试传送，不依赖换金价值 | 仅蜡纸 | [挂载](../../../raw/current/scripts/prefabs/waxpaper.lua#L39-L39)、[默认值](../../../raw/current/scripts/components/tradable.lua#L1-L7)、[猪王验收](../../../raw/current/scripts/prefabs/pigking.lua#L598-L606)、[alltrader 出列](../../../raw/current/scripts/componentactions.lua#L1438-L1447)、[虫洞标签](../../../raw/current/scripts/prefabs/wormhole.lua#L138-L140)、[虫洞接线](../../../raw/current/scripts/prefabs/wormhole.lua#L170-L175)、[接收落地并激活](../../../raw/current/scripts/prefabs/wormhole.lua#L73-L75)、[激活门禁](../../../raw/current/scripts/components/teleporter.lua#L43-L44) |
| API／数据：`WAX` 动作 | 涂蜡结算与扣料 | 目标 waxable；两端标签配合 | [WAX.fn](../../../raw/current/scripts/actions.lua#L5555-L5561) |
| 关联 Prefab：`beeswax_spray` | 唯一能涂需喷雾宿主（植物／雪人）的蜡品 | 暗影锻造产物 | [喷雾标签](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L131-L131) |
| 关联 Prefab：`waxpaper`→`bundlewrap` | 蜡纸进打包链 | 配方 TECH.LOST：蜂后／Klaus 袋蓝图教学与成品扫描并行可达（详见 [[reference/prefabs/bundle]]） | [[reference/prefabs/bundle]] |
| 关联 Prefab：`honeycomb`（蜜脾） | 蜂蜡唯一配方材料 | 蜂箱产出 | [[reference/prefabs/honeycomb]] |
| 资源：`anim/beeswax.zip`／`anim/wax_paper.zip` | 各自独立 build；蜡纸另有浮水 swap | 蜂蜡 melt 动画在熔毁时使用 | [fn](../../../raw/current/scripts/prefabs/waxpaper.lua#L15-L17) |

## 典型接入

### 让蜂蜡可涂自定义目标

- 前提与选择：给自定义实体挂 `waxable` 且**不调** `SetNeedsSpray`（默认 false），裸蜂蜡即成为合规蜡品（原版同型：巨型作物与无面南瓜）。
- 生效与撤销：`WAX` 动作命中后调用 waxfn，返回 true 才扣料（按 `finiteuses` → `stackable` → 整件顺序），失败不消耗。

```lua
-- 服务端（AddPrefabPostInit 内）：自定义可涂蜡实体
AddPrefabPostInit("mything", function(inst)
    if not TheWorld.ismastersim then
        return inst
    end
    local waxable = inst:AddComponent("waxable")
    waxable:SetWaxfn(function(inst, doer, waxitem) -- (目标, 玩家, 蜡品)
        inst.waxed = true
        -- 在此完成蜡封表现／状态切换；返回 true 后 waxable 自动扣除一张蜂蜡
        return true
    end)
end)
```

- 调整与验证：不设 `SetNeedsSpray` 时 `needswaxspray` 标签不出现——**原版动作候选只枚举裸蜂蜡**（候选要求两标签相等），蜂蜡喷雾对默认目标无候选；直接调 `Waxable:Wax` 时组件层只有单向防护，喷雾可经自定义调用通过。四组合：裸蜡×默认目标＝有候选且成功；喷雾×默认目标＝无候选（直接调组件可过）；裸蜡×需喷雾目标＝无候选且 `Wax` 拦截；喷雾×需喷雾目标＝有候选且成功。要限制只吃蜂蜡就在 waxfn 里判 `waxitem.prefab`。原版消费逻辑见 [waxable.lua L38-L59](../../../raw/current/scripts/components/waxable.lua#L38-L59)。本示例按源码协议编写、未实际运行验证。

## 常见陷阱与限制

- **误区：蜂蜡防潮／给物品防水**：蜂蜡与蜡纸均无防潮组件或字段；蜂蜡本体落水沉、靠近火会熔毁消失。"蜂蜡防水"没有源码依据。[本体 sinks](../../../raw/current/scripts/prefabs/beeswax.lua#L64-L64)
- **边界：裸蜂蜡涂不了植物与雪人**：这两类宿主全部要求喷雾，`Waxable:Wax` 对非喷雾蜡品直接 false；裸蜂蜡能涂的是不需喷雾的巨型作物与无面南瓜。[门槛](../../../raw/current/scripts/components/waxable.lua#L38-L41)
- **边界：熔毁是消失不是转换**：`_OnFireMelt` 只播动画后 Remove，不掉任何物品；熔化中 `persists=false`，跨过存档点不保留熔化进度。[熔毁](../../../raw/current/scripts/prefabs/beeswax.lua#L10-L23)
- **边界：蜜脾不是本页注册**：蜂蜡配方材料 `honeycomb` 属蜂箱产出链（[[reference/prefabs/honeycomb]]）；本页只认领 beeswax／waxpaper 两注册。
- **边界：蜡纸不可涂蜡**：蜡纸无 `wax` 组件，不进 `WAX` 动作；它在打包链中的角色是 `bundlewrap` 配方材料。[配方](../../../raw/current/scripts/recipes.lua#L514-L514)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。蜂蜡和蜡纸的抛飞回调相同，均返回真，不点火。仅静态核对，未实机测试。
- 源码审阅：2026-11-12／2026-11-15 复核，Steam buildid 26474873。beeswax.lua／waxpaper.lua 全文、wax.lua／waxable.lua 全文、WAX 动作与候选、propagator 的 firemelt 推送段、waxable 全宿主反查三类（MakeWaxablePlant 植物／veggies 巨型作物＋hats 无面南瓜／snowman，B17 反例：已排除依赖表声明与注册清单命中的误判）、WaxPlant 替换流程、bundle loot 返还蜡纸、配方 5 行、po 三键（蜂蜡／蜡纸／战斗号子罐）、生成点反查（含 map／scenarios 布点与 loot 表）；熔毁单任务不续时与 propagator 事件口径、waxable 候选四组合、猪王 AcceptTest 拒收蜡纸与 alltrader／虫洞通用交物（2026-11-15 复核）。未覆盖：beeswax_spray 本体工厂细节（暗影锻造链）、蜡封装饰变体的完整生命周期。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[reference/prefabs/bundle]]、[[reference/prefabs/honeycomb]]、[[index/reference/prefabs/index|Prefab 索引]]。
