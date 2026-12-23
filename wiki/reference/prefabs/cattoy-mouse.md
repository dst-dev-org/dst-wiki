---
title: "发条鼠玩具（cattoy_mouse）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "浣猫献礼换来的猫玩具：被猫狸／小猫狸逗玩后开始无规则乱窜约两秒并播放叫声音效，小猫狸还会短时跟着它走；可作小火堆燃料、可点燃传播、落水沉底。"
aliases: ["cattoy_mouse", "发条鼠玩具", "发条老鼠", "发条鼠", "猫玩具老鼠", "浣猫玩具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cattoy_mouse.lua", "stategraphs/SGcattoy_mouse.lua", "components/cattoy.lua", "components/inventoryitem.lua", "components/locomotor.lua", "brains/kitcoonbrain.lua", "prefabs/kitcoon.lua", "stategraphs/commonstates.lua", "simutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 发条鼠玩具（cattoy_mouse）

## 快速判断

- 职责与适用：单一注册 `cattoy_mouse`（[注册](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L92)），浣猫献礼商店里的猫玩具。核心玩法只有一条：被猫狸／小猫狸逗玩后原地乱窜约 2 秒并叫一声；它另带 `kitcoonfollowtoy` 标签，让小猫狸在逗玩后短时跟着它走（[逗玩回调](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L19-L26)）。
- 名称：`STRINGS.NAMES.CATTOY_MOUSE`＝发条鼠玩具（msgid `Wind-up Mouse Toy`，[po](../../../raw/current/scripts/languages/chinese_s.po#L343440-L343442)）。
- 优先使用：查"猫玩具回调的签名与门禁"读 [[reference/components/cattoy]]；查"猫脑怎么挑玩具、怎么预留"读猫脑侧（本页只写它命中的分支）；查"气球／别的可逗玩物"见对应物品页。
- 重要副作用：逗玩后会自行奔跑（`runspeed` 7），期间不受玩家操控；燃料值 `SMALL_FUEL` 可丢进火堆；可点燃并传播火；落水按 `SetSinks(true)` 沉底。
- 修改边界：猫脑的检索、预留与动作分发，以及浣猫献礼站的兑换机制都不在本页；本页只覆盖物品自己的工厂、状态图与"被逗玩后跑动"这一段。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cattoy_mouse` | 单工厂 `fn`（无变体）：网络段（Transform／AnimState／SoundEmitter／DynamicShadow／Network；`MakeInventoryPhysics(inst, 0.5, 0.2)`；`SetSixFaced`；`SetScale(0.8)`；bank／build `cattoy_mouse`、`idle` 循环；影子 1.0×0.75；标签 `cattoy`／`kitcoonfollowtoy`／`donotautopick`）→ `SetPristine` → 客户端返回 → 主模拟补 `locomotor`／`inspectable`／`inventoryitem`／`cattoy`／`fuel`，再补 `hauntable`、可燃与传播，最后 `SetStateGraph("SGcattoy_mouse")` | 物品；六朝向、0.8 缩放的"小物件"。**没有** `cattoyairborne` 标签，所以猫脑只会给它地面逗玩动作（[工厂](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L28-L90)） |

- 主模拟组件顺序（[工厂](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L57-L87)）：`locomotor`（关地面速度倍率、`SetTriggersCreep(false)`、`runspeed = 7`，L58-L61）→ `inspectable`（L64）→ `inventoryitem`（`nobounce = true`、`SetSinks(true)`，L67-L69）→ `cattoy`（`SetOnPlay` 接 `on_cattoy_playedwith`，L72-L73）→ `fuel`（`SMALL_FUEL`，L76-L77）→ `MakeHauntable`、`MakeSmallBurnable`、`MakeSmallPropagator`（L80-L84）→ 状态图（L87）。
- 资源只声明 `anim/cattoy_mouse.zip`；叫声音效走游戏内置音效名（`summerevent/carnival_games/herding_station/chicks/*`），不额外声明 SOUND 资源（[assets](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L1-L4)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`cattoy` | 唯一玩法入口：`SetOnPlay` 绑定回调，被逗玩时取消旧的方向更新任务、重排乱窜与停止任务、播放叫声 | 主模拟；回调参数为 `(inst, doer, is_airborne)`，本物品恒为地面逗玩 | [[reference/components/cattoy]]、[组件](../../../raw/current/scripts/components/cattoy.lua#L22-L27)、[回调](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L19-L26) |
| 组件：`locomotor` | 乱窜的执行器：每周期性任务调 `RunInDirection(角度)`，停止时 `Stop()` | 主模拟；只在奔跑状态生效 | [乱窜](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L6-L17) |
| 组件：`inventoryitem` | `nobounce` 掉落不反弹；`SetSinks(true)` 落水沉底（与漂浮物品相反） | 主模拟设置，跨端拾取判定走 replica | [设置](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L67-L69)、[沉底计算](../../../raw/current/scripts/components/inventoryitem.lua#L538-L549) |
| 组件：`fuel` | `fuelvalue = TUNING.SMALL_FUEL`（`seg_time×0.5`＝15）——可当作火堆／营火的少量燃料 | 主模拟 | [燃料](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L76-L77)、[调值](../../../raw/current/scripts/tuning.lua#L1684)、[基准](../../../raw/current/scripts/tuning.lua#L19-L20) |
| 组件：`burnable`／传播／`hauntable` | `MakeSmallBurnable`＋`MakeSmallPropagator` 可点燃并传火；`MakeHauntable` 可被作祟 | 主模拟 | [L80-L84](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L80-L84) |
| 标签：`cattoy`／`cattoyairborne`／`catfood`（检索表） | 猫脑的 `PLAY_TAGS` 三选一；命中 `cattoy` 走 `CATPLAYGROUND`，命中 `cattoyairborne` 走 `CATPLAYAIR` | 双端（标签在 pristine 前加） | [检索表](../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L208)、[二选一](../../../raw/current/scripts/brains/kitcoonbrain.lua#L210-L223) |
| 标签：`kitcoonfollowtoy` | 小猫狸逗玩成功（`on_played_with`）后把玩具本身设为 2 秒的跟随目标 | 主模拟；目标失效或进 limbo 即被忽略 | [跟随](../../../raw/current/scripts/prefabs/kitcoon.lua#L176-L185)、[消费](../../../raw/current/scripts/brains/kitcoonbrain.lua#L233-L237) |
| 标签：`donotautopick` | 列在自动拾取搜索的排除表 `PICKUP_CANT_TAGS` 里，自动拾取类逻辑会跳过它 | 双端 | [排除表](../../../raw/current/scripts/simutil.lua#L407-L418) |
| SG：`SGcattoy_mouse` | 只有 `idle` 与公共奔跑状态：跑动开始播 `chicks/LP` 循环音（key `active_loop`），结束时杀音；`startrun` 用 `run_pre2` | 主模拟安装 | [状态图](../../../raw/current/scripts/stategraphs/SGcattoy_mouse.lua#L1-L23) |
| API／数据：`TUNING.KITCOON_PLAY_DELAY` | 猫脑侧的逗玩冷却，本物品不参与计算 | 只作协作边界 | [猫脑](../../../raw/current/scripts/brains/kitcoonbrain.lua#L221) |
| 关联 Prefab：`cattoy_mouse`（自身） | 唯一生成入口是浣猫献礼配方：`lucky_goldnugget` 6 个，`TECH.CATCOONOFFERING_THREE`、`nounlock`、`actionstr="PERDOFFERING"` | 献礼站与献礼科技不在本页 | [配方](../../../raw/current/scripts/recipes.lua#L1152) |
| 资源：`cattoy_mouse.zip` | bank／build／`idle` 循环与六朝向移动 | 原版复用；动画内容未解包核验 | [工厂](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L42-L44) |

## 交互流程

### 被逗玩：乱窜两秒

1. 猫脑从 `PLAY_TAGS` 里选目标并**先摘掉命中的那个标签**、30 秒后恢复，防止两只会同时抢同一件玩具（[预留](../../../raw/current/scripts/brains/kitcoonbrain.lua#L217-L219)）。
2. 动作侧对带 `cattoy` 组件的目标调 `Play(doer, is_airborne)`，本物品跳 `on_cattoy_playedwith`：先 `panic_cancel` 停止并取消方向更新任务（旧的停止任务不在此取消），再排 `10×FRAMES` 周期的方向更新（首拍 0 秒）与 `61×FRAMES` 后的停止任务，播放 `chicks/talk` 叫声（[回调](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L19-L26)）。
3. 每次方向更新把新角度算成 `-当前朝向 + GetRandomMinMax(-100, 100)`，即"反着朝向来、再加 ±100° 随机偏转"，随后 `RunInDirection`；`61` 帧（约 2 秒）后 `Stop()` 并清任务（[更新与停止](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L6-L17)）。
4. 奔跑期间状态图播 `run_pre2` 并起 `chicks/LP` 循环音，停下时杀音（[状态图](../../../raw/current/scripts/stategraphs/SGcattoy_mouse.lua#L10-L21)）。

### 小猫狸跟随

- 逗玩动作成功时会推 `on_played_with`（携带玩具）；小猫狸的该事件处理只在玩具带 `kitcoonfollowtoy` 时把玩具记为 `_toy_follow_target`，并排 2 秒后清除（[推事件](../../../raw/current/scripts/brains/kitcoonbrain.lua#L223-L229)、[接收](../../../raw/current/scripts/prefabs/kitcoon.lua#L176-L185)）。
- 跟随是"小猫狸走向玩具"的短时行为，玩具自身不移动、也不需要状态图配合；目标是玩具实体，失效或进 limbo 时跟随节点返回空（[判定](../../../raw/current/scripts/brains/kitcoonbrain.lua#L233-L237)）。

## 典型接入

### 复刻"被逗玩后自己乱跑一会儿"

- 前提与选择：缺一不可的五件事——`AnimState`（跑动动画）、`Physics`（`MakeInventoryPhysics`）、`SoundEmitter`、`locomotor`、以及**响应 `locomote` 事件并进入 run 状态的状态图**（如 `CommonStates.AddRunStates`）。只挂 `locomotor` + `cattoy` 不够：`RunInDirection` 只是改朝向并推 `locomote`，未开 `directdrive` 时位移由状态图的 run 状态在 `onenter` 调 `RunForward` 驱动（[指令](../../../raw/current/scripts/components/locomotor.lua#L1261-L1266)、[事件与直驱](../../../raw/current/scripts/components/locomotor.lua#L1236-L1258)）；原版宿主正是把五件事都备齐（[网络段与物理](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L28-L52)、[组件与状态图](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L63-L87)、[run 状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L578-L631)）。标签在 pristine 前加；若玩具要空中逗玩，改用 `cattoyairborne` 标签，回调里的 `is_airborne` 才会为真。
- 生效与撤销：位移链是"周期回调 → `RunInDirection` → `locomote` → run 状态 `RunForward`"，断在任何一环都只会原地转向而不移动；任务都挂在玩具实体上，实体移除时随之失效，被放进背包时不会自动取消（原版没有为此加停止钩子）。重复逗玩只取消方向更新任务并重排；上一轮的停止任务仍在原定 61 帧处触发，会提前打断新一轮。
- 原版依据：见上文"被逗玩：乱窜两秒"；宿主侧五件套与状态图见 [cattoy_mouse](../../../raw/current/scripts/prefabs/cattoy_mouse.lua#L63-L87)；组件签名与门禁见 [[reference/components/cattoy]]、[SGcattoy_mouse](../../../raw/current/scripts/stategraphs/SGcattoy_mouse.lua#L1-L23)。

```lua
-- 服务端：照原版写法的"被逗玩后乱跑一会儿"
-- 前提：宿主已有 AnimState／Physics／SoundEmitter，并装了响应 "locomote" 的移动状态图（如 CommonStates.AddRunStates）；
-- 否则 RunInDirection 只推事件、不产生位移
local function panic_cancel(inst)
    inst.components.locomotor:Stop()
    if inst._panic ~= nil then
        inst._panic:Cancel()
        inst._panic = nil
    end
end

inst:AddTag("cattoy")
inst:AddComponent("locomotor")
inst.components.locomotor.runspeed = 7

inst:AddComponent("cattoy")
inst.components.cattoy:SetOnPlay(function(inst, doer, is_airborne)
    panic_cancel(inst)
    inst._panic = inst:DoPeriodicTask(10 * FRAMES, function(inst)
        inst.components.locomotor:RunInDirection(-inst.Transform:GetRotation() + math.random(-100, 100))
    end, 0)
    -- 原版不取消上一轮的停止任务：它在原定 61 帧处调用 panic_cancel，会打断这一轮
    inst._panicstop = inst:DoTaskInTime(61 * FRAMES, panic_cancel)
    return true
end)
```

- 调整与验证：替换点是周期（`10 * FRAMES`）与总时长（`61 * FRAMES`，30 帧/秒约 2 秒）。示例保留原版的缺陷；若要在重复逗玩时不被打断，需自己保存 `_panicstop` 并在新一轮开始时取消它——这是修正版，不是原版行为。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：被"抛到空中逗玩"也会触发。** 本物品没有 `cattoyairborne` 标签，猫脑只会选 `CATPLAYGROUND`，回调里的 `is_airborne` 恒为假；要空中玩法得另加标签并由 `cattoyairborne` 分支选中（[二选一](../../../raw/current/scripts/brains/kitcoonbrain.lua#L210-L223)）。
- **边界：乱窜方向是相对当前朝向算的。** 每次更新都基于"此刻的旋转"取反再随机偏转，所以它会原地打圈或折返，不是沿固定方向逃开；`runspeed` 由工厂写死 7。
- **边界：标签会被临时摘掉。** 猫脑选目标后立刻 `RemoveTag` 并在 30 秒后恢复；这 30 秒内其他猫选不到它——不是"玩具坏了"（[预留](../../../raw/current/scripts/brains/kitcoonbrain.lua#L217-L219)）。
- **边界：落水会沉。** `SetSinks(true)` 与漂浮物品相反；把它丢进海里会下沉消失，不像气球堆那样浮着（[沉底](../../../raw/current/scripts/components/inventoryitem.lua#L538-L549)）。
- **边界：它是燃料也是可燃物。** `fuelvalue` 只有 `SMALL_FUEL`（15），丢进火堆只顶很短时间；同时 `MakeSmallPropagator` 让它会把火传给旁边的东西。

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873。核验单一注册 `cattoy_mouse` 的工厂分段、组件与标签、乱窜与停止时序、状态图音效、猫脑检索与预留、小猫狸跟随、燃料／可燃／沉底、浣猫献礼配方；名称核验 `STRINGS.NAMES.CATTOY_MOUSE`＝发条鼠玩具。
- 未覆盖：`cattoy_mouse.zip` 动画内容、逗玩动作（`CATPLAYGROUND`）在 `actions.lua` 的完整分发、浣猫献礼站与 `PERDOFFERING` 科技、`donotautopick` 的其他消费端。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/cattoy]]：猫玩具组件的回调签名、标签配合与冷却豁免。
- 猫狸与小猫狸本体：本批未建页，源码入口 `brains/kitcoonbrain.lua` 与 `prefabs/kitcoon.lua`。
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
