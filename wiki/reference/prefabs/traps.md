---
title: "陷阱与捕鸟陷阱（trap、birdtrap）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "两个靠 trap 组件捕捉小动物的物品：trap（陷阱／兔子陷阱，targettag=canbetrapped、8 次）抓带该标签且 trappable 的目标，birdtrap（捕鸟陷阱，targettag=bird、8 次）另做鸟类 build 符号切换、trappedbuild 存读与离屏补捕；触发不扣次数，手动检取与饥饿到期共用 onharvest 各扣 1 次，捕捉产物与饥饿产物分两套记录，丢弃即布防、拾起即撤防，都不走部署包。"
aliases: ["trap", "birdtrap", "陷阱", "捕鸟陷阱", "兔子陷阱", "捕兽陷阱", "抓兔子", "捕鸟器", "trap_basket", "trap_metal", "birdtrap_an", "篮子陷阱", "不锈钢陷阱", "新捕鸟陷阱", "birdtrap_insect", "鱼饵捕鸟陷阱"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap.lua", "prefabs/birdtrap.lua", "components/trap.lua", "components/finiteuses.lua", "components/inventoryitem.lua", "components/lootdropper.lua", "components/birdspawner.lua", "components/hauntable.lua", "stategraphs/SGtrap.lua", "prefabs/birds.lua", "prefabs/birds_mutant.lua", "prefabs/birds_mutant_rift.lua", "prefabs/charlie_stage.lua", "prefabs/hedgehound_bush.lua", "prefabs/hound.lua", "prefabs/rabbitking.lua", "prefabs/mole.lua", "prefabs/rabbit.lua", "prefabs/spider.lua", "map/boons.lua", "map/pointsofinterest.lua", "map/static_layouts/skeleton_trapper.lua", "recipes.lua", "actions.lua", "componentactions.lua", "prefabskins.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/builder.lua", "components/timer.lua", "standardcomponents.lua", "components/perishable.lua", "prefabs/quagmire.lua", "skin_gifts.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 陷阱与捕鸟陷阱（trap、birdtrap）

## 快速判断

- 职责与适用：两个注册都是**可入栏的捕捉陷阱**，共用一个 `trap` 组件做"搜索→通知 SG→结算产物→收获"，耐久都是 8 次。`trap` 只认 `canbetrapped` 标签（兔、蛙、蜘蛛、鼹鼠等），`birdtrap` 把 `targettag` 换成 `bird` 并额外维护被捕鸟的 build 符号。[两宿主](../../../raw/current/scripts/prefabs/trap.lua#L78-L81) [鸟类宿主](../../../raw/current/scripts/prefabs/birdtrap.lua#L140-L144)
- 优先使用：搜索半径、触发与产物语义改 [[reference/components/trap]]；耐久扣减与耗尽语义改 [[reference/components/finiteuses]]；本页只写两个宿主各自多出来的部分（离屏补捕、鸟类符号、两条耗尽清理路径、放置方式）。
- 重要副作用：**丢弃就布防、拾起就撤防**（`ondropped`→`Set()`，`onpickup`→`Reset()`），捕获瞬间猎物被 `Remove` 并换成记录在陷阱上的产物名单，手动检取或饥饿到期时才 `Spawn`／结算；**触发和 `DoSpring` 都不扣次数，扣 1 次发生在检取 `Harvest` 与饥饿 `OnTrappedStarve` 共用的 `onharvest`**，弹空后手动检取同样会扣，手动检取末次若实例已被耗尽回调删除则跳过重新布防。[监听与回调](../../../raw/current/scripts/components/trap.lua#L25-L31) [扣次](../../../raw/current/scripts/prefabs/trap.lua#L15-L19) [换产物](../../../raw/current/scripts/components/trap.lua#L270-L305)
- 修改边界：两宿主都没有 `deployable`，放置走 `DROP` 动作文案 `SETTRAP`，不经过部署包与 `MakePlacer` 预览（部署三件套见本批 farm-plow 的部署小节）。同属"陷阱"但走 mine 组件的 [[reference/prefabs/starfish-trap|海星陷阱]]、走温度系统的 [[reference/prefabs/fumarole-trap|煤炭（trap_fumarole）]] 各自维护，不在此重复。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap` | `fn()`：实体 → Transform／AnimState／SoundEmitter／MiniMap／Network → `MakeInventoryPhysics` → 图标 `rabbittrap.png` → bank=build `trap`、播 `idle` → 标签 `trap` → `MakeInventoryFloatable("med", 0.05, {0.8,0.5,0.8}, …, swap_data{bank="trap",anim="side"})` → `SetPristine()` → 主模拟：`inventoryitem`／`inspectable`／`finiteuses`（`TUNING.TRAP_USES`＝8）／`trap` 组件 → 浮水事件 → `MakeHauntableLaunch` → `SetStateGraph("SGtrap")` | 唯一注册；水下/漂浮切 `side` 动画。Gorge（`quagmire`）模式**不挂** `finiteuses`。[工厂](../../../raw/current/scripts/prefabs/trap.lua#L37-L91) [次数](../../../raw/current/scripts/tuning.lua#L171) |
| `birdtrap` | `fn()`：同上前半（图标 `birdtrap.png`、bank=build `birdtrap`、`MakeInventoryFloatable("large", nil, 0.75)`）→ 主模拟：`inspectable`／`inventoryitem`／`finiteuses`（`SetOnFinished(inst.Remove)`）／`trap`（`targettag="bird"`、`SetOnSpringFn(OnSpring)`）→ `inst.OnEntitySleep/Wake` → `SetStateGraph("SGtrap")` → `inst.OnSave/OnLoad` | 额外依赖 `crow`／`robin`／`robin_winter`／`canary`／`bird_mutant`／`bird_mutant_spitter`／`mutatedbird` 七个鸟类 Prefab（符号来源）。[工厂](../../../raw/current/scripts/prefabs/birdtrap.lua#L99-L157) [依赖声明](../../../raw/current/scripts/prefabs/birdtrap.lua#L18-L28) |

- **名称核验**：`STRINGS.NAMES.TRAP`＝**陷阱**、`STRINGS.NAMES.BIRDTRAP`＝**捕鸟陷阱**，都是简中实显名（检视走 `inspectable` 默认名称键，两工厂都无 `SetPrefabNameOverride`）。[trap 键](../../../raw/current/scripts/languages/chinese_s.po#L353334-L353337) [birdtrap 键](../../../raw/current/scripts/languages/chinese_s.po#L342194-L342197)
- **名称易混点**：`trap` 的小地图图标与资源名仍是 `rabbittrap`（存档/社区常叫"兔子陷阱"），注册名只有 `trap`。[图标](../../../raw/current/scripts/prefabs/trap.lua#L48) [资源](../../../raw/current/scripts/prefabs/trap.lua#L5)
- **皮肤**：`trap_basket`（篮子陷阱）、`trap_metal`（不锈钢陷阱）的基础宿主是 `trap`，`birdtrap_an`（新捕鸟陷阱）、`birdtrap_insect`（鱼饵捕鸟陷阱）的基础宿主是 `birdtrap`。新增的鱼饵捕鸟陷阱标为 `Loyal`，[礼物分类](../../../raw/current/scripts/skin_gifts.lua#L22)为 `TWITCH_DROP`。主模拟的制作链把所选皮肤传给配方产物。各自的初始化钩子应用皮肤 build，有库存组件时也改图标。[注册：陷阱](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13325-L13345) · [注册：捕鸟陷阱](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2437-L2456) · [陷阱列表](../../../raw/current/scripts/prefabskins.lua#L2018-L2022) · [捕鸟陷阱列表](../../../raw/current/scripts/prefabskins.lua#L318-L322) · [陷阱译名](../../../raw/current/scripts/languages/chinese_s.po#L411495-L411502) · [捕鸟陷阱译名](../../../raw/current/scripts/languages/chinese_s.po#L395340-L395347) · [配方](../../../raw/current/scripts/recipes.lua#L451-L452) · [制作产物](../../../raw/current/scripts/components/builder.lua#L723-L727) · [初始化](../../../raw/current/scripts/prefabskin.lua#L1663-L1667) · [通用皮肤钩子](../../../raw/current/scripts/prefabskin.lua#L106-L134)
- 丢下和捡起仍由 `trap` 组件在原实体上布防与重置。捕鸟时，捕鸟陷阱依据目标提供的 `trappedbuild` 单独覆盖 `trapped` 符号，该值也单独保存和恢复。[布防监听](../../../raw/current/scripts/components/trap.lua#L25-L52) · [被捕符号](../../../raw/current/scripts/prefabs/birdtrap.lua#L76-L96)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`trap` | 主协议：`targettag`／`SetOnHarvestFn`／`SetOnSpringFn`／`baitsortorder`；自身带 `timer` 组件做饥饿计时 | 主模拟；`isset` 才搜索 | [[reference/components/trap]]；[trap 配置](../../../raw/current/scripts/prefabs/trap.lua#L78-L81)、[鸟类配置](../../../raw/current/scripts/prefabs/birdtrap.lua#L140-L144) |
| 组件：`finiteuses` | 8 次，收获回调里 `Use(1)`；耗尽行为**两宿主不同**（见下） | 主模拟；Gorge 模式不挂 | [[reference/components/finiteuses]]；[trap 耗尽](../../../raw/current/scripts/prefabs/trap.lua#L29-L35)、[birdtrap 耗尽](../../../raw/current/scripts/prefabs/birdtrap.lua#L137) |
| 组件：`inventoryitem` | 提供 `ondropped`／`onpickup` 事件。猎物的 `trappable` 字段在目标通过标签搜索后才用于触发判断 | 主模拟 | [[reference/components/inventoryitem]]；[丢出](../../../raw/current/scripts/components/inventoryitem.lua#L386-L392)、[拾起](../../../raw/current/scripts/components/inventoryitem.lua#L458)、[标签筛选与触发](../../../raw/current/scripts/components/trap.lua#L184-L211) |
| 组件：`hauntable` | `MakeHauntableLaunch(inst)` 用共享回调弹飞，已落地时重置落地状态，返回 true | 主模拟，仅 `trap` | [[reference/components/hauntable]]；[挂载](../../../raw/current/scripts/prefabs/trap.lua#L86)、[回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[接线](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096) |
| SG：`SGtrap` | 四个状态：`idle`→`sprung`（播 `trap_pre`、禁拾取）→`DoSpring`→`full`／`empty` | 服务端驱动、客户端表现 | [状态表](../../../raw/current/scripts/stategraphs/SGtrap.lua#L10-L55) [触发分支](../../../raw/current/scripts/stategraphs/SGtrap.lua#L18-L27) |
| API／数据：`TUNING.TRAP_USES`＝8 | 两宿主共用 | 编译期常量 | [tuning](../../../raw/current/scripts/tuning.lua#L171) |
| 关联 Prefab：鸟类七注册 | 被捕鸟的 build 符号来源（`trapped` 符号）；注册分布在三个文件：`birds.lua` 四注册、`birds_mutant.lua` 两注册、`birds_mutant_rift.lua` 一注册 | 仅 `birdtrap` | [crow/robin/robin_winter/canary](../../../raw/current/scripts/prefabs/birds.lua#L436-L439) [变异鸟两注册](../../../raw/current/scripts/prefabs/birds_mutant.lua#L284-L285) [mutatedbird](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L266) |
| 关联 Prefab：`birdspawner`（世界组件） | 离屏补捕时借它 `SpawnBird`；自然刷鸟另有一条落点分支，只要求陷阱已布防、未弹起且标签匹配，**不查 `bait`**（详见流程与限制） | 仅 `birdtrap` | [[reference/components/birdspawner]]；[离屏](../../../raw/current/scripts/prefabs/birdtrap.lua#L31-L61)、[落点选陷阱](../../../raw/current/scripts/components/birdspawner.lua#L534-L560) |
| 资源：`anim/trap.zip`／`anim/birdtrap.zip` | 本体动画；鸟类用各自 `*_build.zip` 提供 `trapped` 符号 | 原版资源，不随页分发 | [trap 资产](../../../raw/current/scripts/prefabs/trap.lua#L1-L7)、[鸟类资产](../../../raw/current/scripts/prefabs/birdtrap.lua#L1-L16) |

## 关键流程：从触发到收获

```text
布防  inventoryitem 丢出 → PushEvent("ondropped") → trap:Set()
      Set() = Reset() + isset=true + 0.75 秒周期搜索（首次延迟 0.5~1 个周期）
触发  OnUpdate: FindEntity(半径 1.5, test=CheckTrappable（无 health 或未死）,
                            must=targettag, cant={INLIMBO,untrappable})
      → DoTriggerOn: 记录 target（仅当 trappable）→ PushEvent("springtrap")
        ├ 可捕捉 → target:PushEvent("trapped")
        └ 不可捕捉 → target:PushEvent("safelydisarmedtrap")  例：鼹鼠、幸运兔王
      触发本身不扣 finiteuses，也不删除陷阱实例；只有 DoSpring 记录到产物时才 Remove 猎物
结算  醒着：SGtrap 播 trap_pre → animover → trap:DoSpring()
      睡着：SGtrap 直接 DoSpring()
      DoSpring: 目标有效且未进 Limbo、未死 → 先调 onspring
                产物记录：inventoryitem.trappable → {自身 prefab} + settrapdata
                          lootdropper.trappable   → GenerateLoot()
                          两者都不成立             → lootprefabs=nil（弹空）
                开始 foodspoil 计时：目标 perishable 的 perishremainingtime，否则 2 天
                饿死产物：目标有 lootdropper → GenerateLoot()；否则 {spoiled_food}
                仅 lootprefabs 非 nil 才 target:Remove()（空表也算非 nil）
检取  CHECKTRAP → Harvest(doer)：仅 issprung 时进入（空弹也算）
      先缓存 pos 与 timer:GetTimeElapsed("foodspoil")（无计时取 0）
      → 发 harvesttrap → onharvest（扣 1 次，末次可能在此 Remove 实例）
      → 按 lootprefabs SpawnPrefab（可 restoredatafromtrap）
      → 有 doer.inventory 就 GiveItem，否则按缓存 pos 落地
      → 产物按手动检取的已过时间 LongUpdate，不是按剩余鲜度
      → 只有此处末段查 IsValid：实例仍有效才判断
        无 finiteuses 或剩余次数>0 → Set()；否则 Reset()
饥饿  foodspoil 到期 → OnTrappedStarve：同样发 harvesttrap 并 onharvest（扣 1 次，末次可能在此 Remove 实例）
      → 不回查 IsValid；饿死产物直接生成在陷阱位置（不入包）
      → 饿死产物的 LongUpdate 取 GetTimeElapsed("foodspoil") or 2 天
      → 有 starvednumsouls/numsouls 则发世界事件 → Reset(true) → SG 切 empty
```

- 时间基准分两路：手动检取取 `timer:GetTimeElapsed("foodspoil")`，无计时取 0；饥饿到期回调通常因 `timer` 已先删条目而取不到已过时间，回退 `TOTAL_DAY_TIME * 2`（两游戏日）。可腐烂产物只有已启动更新任务才会按传入时长推进，倍率取决于产物当时的持有者与环境。[LongUpdate](../../../raw/current/scripts/components/perishable.lua#L310-L319) [更新取参](../../../raw/current/scripts/components/perishable.lua#L166-L196) [timer](../../../raw/current/scripts/components/timer.lua#L31-L34) [检取](../../../raw/current/scripts/components/trap.lua#L350-L380) [饥饿](../../../raw/current/scripts/components/trap.lua#L213-L230)
- `DoSpring` 先查 `inventoryitem.trappable`，满足就把猎物自身的注册名记入 `lootprefabs`，有 `settrapdata` 时一并取值。[[reference/prefabs/spider-creatures|蜘蛛]]安装 `inventoryitem` 后沿用 `trappable=true`，检取时按捕到的种类重建。首个条件不成立时才检查 `lootdropper.trappable`，满足则把 `GenerateLoot()` 的结果记入 `lootprefabs`。`StartStarvation` 另存一份 `starvedlootprefabs`，按目标有无 `lootdropper` 预取 `GenerateLoot()` 或 `{spoiled_food}`，供计时耗尽时落到地面。[捕捉产物](../../../raw/current/scripts/components/trap.lua#L276-L297) [蜘蛛组件](../../../raw/current/scripts/prefabs/spider.lua#L704-L708) [默认字段](../../../raw/current/scripts/components/inventoryitem.lua#L61-L75) [检取](../../../raw/current/scripts/components/trap.lua#L363-L379) [饥饿产物](../../../raw/current/scripts/components/trap.lua#L245-L257) [饥饿到期](../../../raw/current/scripts/components/trap.lua#L222-L233)
- 鸟类外观不是实体：捕捉只 `OverrideSymbol("trapped", build, "trapped")`，鸟本体已 `Remove`。符号交接走宿主自己的 `onspring`——`OnSpring(inst, target)` 读 `target.trappedbuild` 再调 `SetTrappedSymbols`，而 `trappedbuild` 是鸟类工厂在主模拟里按 `name.."_build"` 预设的字段；之后随 `OnSave/OnLoad` 保存恢复。[符号与回调](../../../raw/current/scripts/prefabs/birdtrap.lua#L76-L97) [鸟侧字段](../../../raw/current/scripts/prefabs/birds.lua#L305) [onspring 先于 ontrapped](../../../raw/current/scripts/components/trap.lua#L276-L305)
- **鸟的 `ontrapped` 回调在本版是空转的**：`birds.lua` 的处理函数只调 `data.trapper.settrapsymbols(...)`，而 `trapper` 是陷阱实体、全源码没有给它赋过 `settrapsymbols` 方法，所以该分支永远不成立；外观实际由 `onspring` 那条路径完成。[鸟侧回调](../../../raw/current/scripts/prefabs/birds.lua#L35-L39) [检索范围](#验证记录)
- 离屏补捕只属于 `birdtrap`：睡着时排 1 秒任务，`IsBaited()` 要求**已布防、未弹起且有饵**，再叠不在 Limbo 与 50%；借世界 `birdspawner:SpawnBird` 生成鸟，成功才塞进 `trap.target` 并直接 `DoSpring`（不再走周期搜索），醒来会取消尚未执行的 1 秒任务。[离屏](../../../raw/current/scripts/prefabs/birdtrap.lua#L31-L61) [IsBaited](../../../raw/current/scripts/components/trap.lua#L118-L120)

## 典型接入

### 在保留原版扣次的前提下追加"检取／饿死记录"

- 前提与选择：`trap` 组件的 `onharvest` 是**单槽回调**，宿主已用它扣耐久；它在手动检取 `Harvest` 与饥饿到期 `OnTrappedStarve` 都会执行，`AddPrefabPostInit` 里包一层即可在保留原行为的同时插入自己的逻辑，不必替换组件。
- 生效与撤销：只影响新生成／新读档的实例；停用后恢复原回调。原回调内部可能把最后一次耐久耗尽并 `Remove` 实体，包裹函数之后不要再访问 `inst`。
- 原版依据：`SetOnHarvestFn` 只赋值 `onharvest`，宿主传的是 `onharvested`（内部 `finiteuses:Use(1)`）。[设置](../../../raw/current/scripts/components/trap.lua#L71-L73) [原回调](../../../raw/current/scripts/prefabs/trap.lua#L15-L19)

```lua
AddPrefabPostInit("trap", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local trap = inst.components.trap
    if trap == nil then
        return
    end
    local oldharvest = trap.onharvest
    trap:SetOnHarvestFn(function(t)
        if t.components.trap ~= nil and t.components.trap.lootprefabs ~= nil then
            -- 自有记录：此时产物名单还在，实体即将由原回调决定是否删除
            print("trap harvested", #t.components.trap.lootprefabs)
        end
        if oldharvest ~= nil then
            oldharvest(t)
        end
    end)
end)
```

- 调整与验证：`lootprefabs` 是 `trap` 组件的运行时字段（收获时未清），只在 `Reset` 时置空；示例只做语法检查，未在游戏内执行。[清空点](../../../raw/current/scripts/components/trap.lua#L126-L137)

## 常见陷阱与限制

- **误区：捕鸟陷阱只能等自然刷鸟，且自然刷鸟必须有饵。** 这整段落点搜索只在 `bird.components.eater` 存在且未被 `ignorebait` 跳过时执行；同一次遍历里先按可食饵判定：命中就给鸟 `EAT` 缓冲动作并把落点移到饵（要求 `eater:CanEat`、饵存在、未被持有、附近无危险、可通行）；遍历到陷阱时只要求陷阱已布防、未弹起、`targettag` 匹配（或陷阱未设 `targettag`）、`TUNING.BIRD_TRAP_CHANCE`（0.025）通过且附近无危险，**不检查 `bait`**，命中后只把落点改到陷阱处，鸟仍由陷阱的周期搜索捕获。[落点分支](../../../raw/current/scripts/components/birdspawner.lua#L534-L560) [常量](../../../raw/current/scripts/tuning.lua#L1800)
- **误区：有 targettag 就一定能抓。** 触发只决定"弹簧响没响"；能否留存猎物看 `inventoryitem.trappable` 或 `lootdropper.trappable`。鼹鼠、幸运兔王都带 `canbetrapped` 却把 `trappable` 置 false，结果是触发后走 `safelydisarmedtrap`，幸运兔王还会借该事件变身。[门禁](../../../raw/current/scripts/components/trap.lua#L184-L201) [鼹鼠](../../../raw/current/scripts/prefabs/mole.lua#L181) [兔王取值](../../../raw/current/scripts/prefabs/rabbitking.lua#L587-L601)
- **边界：两条耗尽清理路径不同。** `trap` 的 `on_usedup` 先 `RemoveFromOwner()` 再 `Remove()`（源码注释说明这是容器内的临时修法）；`birdtrap` 直接 `SetOnFinished(inst.Remove)`。[trap 清理](../../../raw/current/scripts/prefabs/trap.lua#L29-L35) [鸟清理](../../../raw/current/scripts/prefabs/birdtrap.lua#L137)
- **边界：捕获瞬间不扣次数，扣次只发生在检取与饿死两路。** 触发与 `DoSpring` 都不碰 `finiteuses`；扣 1 次来自 `onharvest`，手动 `CHECKTRAP` 的 `Harvest`（只要 `issprung`，空弹陷阱也算）与 `foodspoil` 到期的 `OnTrappedStarve` 共用它。手动检取的末次扣完后原版 `on_usedup`／`SetOnFinished(inst.Remove)` 可能已删除实例，`Harvest` 随后先查 `IsValid` 并跳过 Set/Reset；Gorge 没挂 `finiteuses`，扣次回调空转后仍走 `Set()`。[检取扣次](../../../raw/current/scripts/components/trap.lua#L350-L396) [饥饿扣次](../../../raw/current/scripts/components/trap.lua#L213-L241) [trap 耗尽](../../../raw/current/scripts/prefabs/trap.lua#L29-L35) [鸟耗尽](../../../raw/current/scripts/prefabs/birdtrap.lua#L137)
- **边界：睡着的陷阱仍在工作，只是变慢。** 组件把周期改成 10 倍，`birdtrap` 另有 1 秒离屏补捕任务；"离屏不抓"不成立。[组件睡眠](../../../raw/current/scripts/components/trap.lua#L165-L178) [宿主离屏](../../../raw/current/scripts/prefabs/birdtrap.lua#L49-L61)
- **边界：Gorge 模式没有耐久。** 两工厂都按 `TheNet:GetServerGameMode() ~= "quagmire"` 决定是否挂 `finiteuses`，该模式下陷阱不会用坏。[trap 分支](../../../raw/current/scripts/prefabs/trap.lua#L71-L76) [鸟类分支](../../../raw/current/scripts/prefabs/birdtrap.lua#L133-L138)
- **边界：放置不是部署。** 两宿主都无 `deployable`；`DROP` 的动作文案按 `trap` 标签显示 `SETTRAP`（"Set Trap"），布防状态由 `ondropped` 事件驱动，与 `MakePlacer` 预览无关。[文案分支](../../../raw/current/scripts/actions.lua#L1193-L1198) [部署例外](../../../raw/current/scripts/actions.lua#L1608-L1627)

## 验证记录

- 原整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对三条陷阱皮肤的注册、简中键、制作和换肤入口，以及与捕捉符号的分工。

- 源码审阅：2026-11-14，steam-buildid:26474873。完整读取 `prefabs/trap.lua`（93 行）、`prefabs/birdtrap.lua`（157 行）、`components/trap.lua`（492 行）、`stategraphs/SGtrap.lua`（83 行）；按需读取 `components/inventoryitem.lua` 的 `ondropped`／`onpickup` 段、`components/lootdropper.lua` 的 `GenerateLoot`、`components/birdspawner.lua` 的 `SpawnBird`（含 bait／trap 落点分支）、`prefabs/birds.lua` 的标签与 `OnTrapped`、`prefabs/rabbitking.lua` 的 `trappable` 与 `safelydisarmedtrap`、`prefabs/mole.lua` 的两处 `trappable = false`、`map/boons.lua`、`map/static_layouts/skeleton_trapper.lua`、`recipes.lua` 两条配方、`actions.lua` 的 `DROP.strfn`／`DEPLOY.fn`、`componentactions.lua` 的 `trap` 候选、`tuning.lua` 的 `TRAP_USES` 与 `BIRD_TRAP_CHANCE`、`prefabskins.lua` 皮肤表、`languages/chinese_s.po` 名称键。
- 入口反查（不是"配方唯一入口"）：在 `raw/current/scripts` 全量检索字面量 `"trap"` 与 `"birdtrap"`——生成／摆放入口为 `map/boons.lua#L50`、`#L134`（`small_boon` 的 `item_area` 与 `Level2GrassBoon` 随机给 `torch`／`trap`）、`map/static_layouts/skeleton_trapper.lua#L72`、`#L94`（`type = "trap"`）与 `#L105`、`#L116`（`type = "birdtrap"`，该布局在 `map/pointsofinterest.lua#L18` 注册到森林兴趣点表，注册不等于必然抽中）；合成入口 `recipes.lua#L451`（树枝 2＋干草 6）、`#L452`（树枝 3＋蛛丝 4）；Gorge 的[交易配方](../../../raw/current/scripts/prefabs/quagmire.lua#L213-L220)另有四条：`trap` 4 币（#L213）、`birdtrap` 5 币（#L214）、`trap_cs` 3 币（#L219）、`birdtrap_cs` 4 币（#L220）——注意 `trap_cs`／`birdtrap_cs` 是独立的配方键，产出仍指向同一注册。**另有舞台表演奖励链**：`prefabs/charlie_stage.lua#L154-L162` 的 `REWARDPOOL` 里 `{name="hunter", "spear", "armorgrass", "trap"}` 是一套演出奖励；`OnPlayPerformed` 只在表演正常完成（`not data.next and not data.error`）且未 `skip_hound_spawn` 时抽一套奖励，再逐项 `DoTaskInTime(1 + random*2, spawnhound, reward, theta)`（#L172-L181），`spawnhound` 生成 `hedgehound_bush` 并 `SetReward(reward)`（#L141-L151）；`hedgehound_bush` 把奖励物品做成 `persists = false` 的跟随 FX 挂在 `swap_object` 符号上（[hedgehound_bush.lua#L106-L117](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L106-L117)），破土成 `hedgehound` 后把 `hedgeitem` 交给它（[hedgehound_bush.lua#L60-L69](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L60-L69)），死亡时 `OnHedgeKilled` 才 `SpawnPrefab(inst.hedgeitem)` 掉出真物品（[hound.lua#L863-L869](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)，[死亡监听](../../../raw/current/scripts/prefabs/hound.lua#L917)）。即：**该入口最终确实会产出一个真 `trap` 物品**，只是要经过"表演完成→灌木→对应树篱猎犬→击杀"四步，且该奖励套本身是七选一的随机结果；抽中 `hunter` 套后击杀被分配该奖励的树篱猎犬才会掉出。Lua 中字面量 `"trap"` 共命中 30 个文件 59 行，其余命中包括：`debugcommands.lua` 的调试给物／分类、`emoji_items.lua` 与 `skins_defs_data.lua` 的 Emoji、`scrapbook*` 图鉴、`prefabskin.lua`／`skinprefabs.lua` 的皮肤 `base_prefab`、`wx78_scanner.lua` 的扫描白名单、`charlie_boss_trial.lua` 的内部模式名、`prefablist.lua`／`recipes_filter.lua` 的清单与分类、以及其余陷阱宿主自己的 `AddTag("trap")` 与 `PlayAnimation("trap")`；另有 `misc_items.lua` 的竞技者箱展示位——**该文件没有独立的 `"trap"` 字面量**，只有 `birdtrap_an`／`trap_metal`／`trap_teeth_tiger`／`beemine_jamjar` 这类皮肤件名，应归入皮肤／展示位一类。在上述 `raw/current/scripts` 全量字面量检索范围内**未发现**直接 `SpawnPrefab("trap")` 或 `SpawnPrefab("birdtrap")`；检索含 `.lua` 全目录并已检查动态拼名，但未覆盖引擎侧或运行期拼接的字符串。另检索 `settrapsymbols`（6 处命中）与 `trapper`：前者只出现在 `birds.lua`／`birds_mutant.lua`／`birds_mutant_rift.lua` 的读取侧，三处都是"若 `data.trapper.settrapsymbols` 存在则调用"，注释与工厂均无赋值点——据此判定该回调空转；后者除 `components/trap.lua#L302` 派发外无同名赋值。舞台链的 `inst._rewardpool = REWARDPOOL` 在 `charlie_stage.lua#L632`（注释写明是给 mod 改动的入口），因此 mod 可以替换整套奖励池，本条结论以原版表为准。
- 名称核验：`chinese_s.po` 的 `STRINGS.NAMES.TRAP`（msgid "Trap"）＝陷阱、`STRINGS.NAMES.BIRDTRAP`（msgid "Bird Trap"）＝捕鸟陷阱，证据见"注册与构造"。
- 未覆盖：鸟类生成器的完整调度与 `PickBird` 权重、各猎物 `trappable` 的全量清单、`wortox_soul_common` 的魂结算（归 [[reference/prefabs/wortox-soul|沃拓克斯之魂]]）、Gorge 交易链。
- 是否运行游戏：未运行；原记录对应 `26474873` 快照的源码静态审阅，行为未在游戏内复现。

- 2026-12-20 按 Steam buildid 27519578 核对。普通陷阱与捕鸟陷阱各有两款。鱼饵捕鸟陷阱只追加在 birdtrap 组，捕获符号仍取猎物。仅普通陷阱挂作祟抛射。按产物持有者与环境推进腐烂。仅静态核对，未实机测试。

## 相关链接

- 组件主章节：[[reference/components/trap]]、[[reference/components/finiteuses]]、[[reference/components/inventoryitem]]、[[reference/components/lootdropper]]、[[reference/components/timer]]、[[reference/components/birdspawner]]、[[reference/components/hauntable]]
- 同族陷阱：[[reference/prefabs/starfish-trap|海星陷阱]]（mine 组件＋挖起再部署）、[[reference/prefabs/fumarole-trap|煤炭（trap_fumarole）]]（温度系统）
- 猎物与产物：[[reference/prefabs/silk|蛛丝]]（捕鸟陷阱配方材料）、[[reference/prefabs/wortox-soul|沃拓克斯之魂]]（捕获时的魂结算）
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
