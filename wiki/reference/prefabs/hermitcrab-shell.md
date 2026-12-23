---
title: "搬运海螺（hermitcrab_shell）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "有 10 点耐久的号角型海螺：吹奏传送到珍珠婆婆屋旁（六档搜不到空位则直接落在房体位置；找不到房屋或起点禁传只定失败旗——是否零耗取决于听众里有没有命中照料组件的植物，失败播报还需玩家加 talker），排上传送或命中照料组件时按使用倍率扣耐久，基础消耗 1。在盐晶组合机二级档用盐晶等合成。"
aliases: ["hermitcrab_shell", "搬运海螺", "寄居蟹号角", "隐士海螺", "吹螺回城"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermitcrab_shell.lua", "components/instrument.lua", "components/finiteuses.lua", "bufferedaction.lua", "components/hermitcrab_relocation_manager.lua", "componentutil.lua", "components/moisture.lua", "stategraphs/SGwilson.lua", "prefabs/shellweaver.lua", "recipes.lua", "actions.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 搬运海螺（hermitcrab_shell）

## 快速判断

- 职责与适用：单一注册的 `horn` 类吹奏道具——`instrument` 吹奏回珍珠婆婆屋旁、顺带照料范围内的农场植物；`finiteuses` 10 次、只有"有效吹奏"才扣耐久。适合抄"乐器组件 + 定向传送 + 按结果扣耐久"的组装。[注册](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L209)
- 优先使用：查吹奏结算与扣耐久规则看[吹奏结算](#吹奏结算)；查传送时序与落点搜索看[传送流程](#传送流程)；查获取途径看[获取](#获取)。
- 重要副作用：传送落位时加湿——`TUNING.HERMITCRAB_SHELL_ADD_WETNESS`＝15 是**基础值**，走通用 helper `DoDeltaMoistureToEntity` 且未传 `skipwaterproof`：有 `moisture` 组件的玩家按 15×(1−防水率) 作为**传入增量**送进 `Moisture:DoDelta`，实际入账还会被截断——强制干燥期直接不涨、结果钳到湿度上限，零防水、未强制干燥且距湿度上限至少 15 时，才会实增 15；无 `moisture` 的目标按 `inventoryitem` 或直接跳过。到达后丢下正在扛的重物；两端各生成一枚 `hermitcrab_fx_med` 特效。[湿度](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L53)、[加湿结算](../../../raw/current/scripts/componentutil.lua#L2399-L2408)、[DoDelta 截断](../../../raw/current/scripts/components/moisture.lua#L132-L147)、[丢重物](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L20-L26)
- 修改边界：婆婆屋的定位走世界级 `hermitcrab_relocation_manager`，本页不展开搬家流程；玩家 `forcetele`／`play_horn` 状态只核到接线。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermitcrab_shell` | `fn`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics`、标签 `horn`＋`tool`（pristine 优化）、bank/build `hermitcrab_shell` 动画 `idle`、浮水 small → 主模拟 `inspectable`＋`instrument`＋`tool`＋`finiteuses`＋`inventoryitem`＋`MakeHauntableLaunch` | 无变体、无皮肤分支；客户端在 `SetPristine` 之后返回。[工厂](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L159-L207)、[端分界](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L179-L183) |

`instrument` 接线：`SetRange(TUNING.HERMTICRAB_SHELL_RANGE)`＝12（TUNING 键名拼写就是 `HERMTICRAB`，少一个 I，引用时别"纠正"）、`SetOnPlayedFn(OnPlayed)`、`SetOnHeardFn(OnHeard)`、`SetAssetOverrides("hermitcrab_shell", "hermitcrab_shell01", "hookline_2/hermitcrab_shell_teleport/use")`。[接线](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L186-L190)、[数值](../../../raw/current/scripts/tuning.lua#L9166-L9168)

## 吹奏结算

结算顺序：玩家 `PLAY` 动作进入 `SGwilson` 的 `play_horn` 状态，**状态第 21 帧** `PerformBufferedAction` 执行 `ACTIONS.PLAY.fn → instrument:Play`（先 `onplayed` 再逐个 `onheard`），动作成功返回后才由 `BufferedAction:Do` 调 `invobject:OnUsedAsItem` 走 `finiteuses` 消耗——**先定旗子、后扣耐久，同一次动作内完成**。busy 标签的移除分两支：失败分支（`action_failed`）在状态第 34 帧、成功分支在第 43 帧。[play_horn 时间轴](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9342-L9375)、[PLAY fn](../../../raw/current/scripts/actions.lua#L2858-L2862)、[先 fn 后扣](../../../raw/current/scripts/bufferedaction.lua#L22-L32)、[instrument:Play](../../../raw/current/scripts/components/instrument.lua#L34-L51)

- **OnPlayed（传送判定）**：先置 `hermitcrab_shell_shouldfiniteuses_use = true`；取世界级管理器的 `GetPearlsHouse()`（遍历登记的珍珠实体，返回第一座 `hermithouse2`／`hermithouse`／`hermithouse_construction1~3`）。**只有两种情况定失败旗**：找不到房屋、或吹奏者带 `noteleport` 标签／起点在瓦格斯塔夫竞技场（屏障升起时）／保险库房间／查理 boss 竞技场（`IsTeleportLinkingPermittedFromPoint`）——此时置 `shouldfiniteuses_use = false`＋`hermitcrab_shell_badteleportpoint = true`，不排传送。**有房屋但六档都搜不到空位不算失败**：落点保持房体坐标原值，传送照常排队、消耗旗保持 `true`，无播报。[OnPlayed](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L101-L123)、[GetPearlsHouse](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L358-L365)、[禁传点](../../../raw/current/scripts/componentutil.lua#L1450-L1466)
- **OnHeard（照料植物）**：`instrument:Play` 会对音乐家周围 12 格内每个非本体的实体回调 `OnHeard`；听众带 `farmplanttendable` 组件（农场植物）就把海螺的 `shouldfiniteuses_use` 置 `true` 并尝试 `TendTo(musician)`——**命中组件即计一次有效使用**，与 `TendTo` 是否成功无关（植物已照料过、无回调时 `TendTo` 不返回 true，旗照样置上），所以已照料植物在场时传送失败的那次吹奏也扣 1 耐久。[OnHeard](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L125-L130)、[TendTo 可不成功](../../../raw/current/scripts/components/farmplanttendable.lua#L21-L26)、[Play 的听众分发](../../../raw/current/scripts/components/instrument.lua#L38-L46)
- **扣耐久（UseModifier）**：`finiteuses` 的 PLAY 基础消耗为 1，`SetModifyUseConsumption` 钩子里：有 `badteleportpoint` 旗则清旗并安排 2~2.25 秒后播报 `ANNOUNCE_HERMITCRAB_SHELL_BADTELEPORTPOINT`（**播报还要求 doer 带 `player` 标签且有 `talker` 组件**，非玩家失败静默）；有 `shouldfiniteuses_use` 旗则清旗并返回已乘倍率的消耗量，**否则返回 0**。`efficientuser` 倍率先于钩子生效。耐久用尽 `SetOnFinished(inst.Remove)` 直接移除海螺。两条旗互相独立——**消耗轴**只看 `shouldfiniteuses_use`（传送排上了、或 OnHeard 命中照料组件都为真），**播报轴**只看 `badteleportpoint`＋玩家加 talker，禁传/无房与命中组件可以同时成立（照常扣耗、照常播报）。四例回扫：无房/禁传且未命中照料组件＝0 耗，玩家加 talker 才播报；有房无空位＝照常扣耗、落在房体、无失败播报；禁传/无房但命中照料组件＝照常扣耗（含倍率），播报仍只看玩家加 talker；非玩家不走这条失败播报。只要排上传送或命中照料组件，仍按使用倍率扣耗。[UseModifier](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L139-L157)、[钩子语义](../../../raw/current/scripts/components/finiteuses.lua#L101-L116)、[耐久配置](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L195-L200)

## 传送流程

时序常量与各自起算点：`TELEPORT_START_DELAY = 33` 帧，**从 `OnPlayed`（`play_horn` 状态第 21 帧的 PLAY 结算）起算**——结算后 33 帧（状态第 54 帧）启动传送；`TELEPORT_TIME_FX_SYNC = 12` 帧**不从结算起算**，它是玩家侧两段间隔的长度——启动（`StartTeleport`）→落位（`ContinueTeleport`）12 帧、落位→到达（`EndTeleport`）再 12 帧。`play_horn` 帧节点沿用状态机：第 21 帧结算 PLAY、失败分支第 34 帧、成功分支第 43 帧摘 busy。源码注释写"比 `SGWilson` 的 `play_horn` busy 移除早 1 帧"，按当前状态机传送启动晚于两个摘除点，注释与实际不符——按帧数引用，别沿用"早 1 帧"结论。[常量](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L10-L11)、[play_horn 帧节点](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9355-L9375)

1. **落点搜索（OnPlayed 内同步完成）**：以婆婆屋为圆心，`r` 从 6 递减到 1 逐档 `FindWalkableOffset`（半径 r＋本体物理半径＋2＋随机值，8 次尝试），候选点须 `NoEnts`——搜索半径是 `MAX_PHYSICS_RADIUS`（＝4，boats 是当前最大的物理体；**不是** 12 格，12 是 `instrument` 的听众分发半径），圈内没有物理半径压住点的实体（排除 INLIMBO/NOCLICK/FX）才算空。六档全空则保留房体坐标直接当落点。[落点搜索](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L107-L116)、[NoEnts](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L84-L95)、[MAX_PHYSICS_RADIUS=4](../../../raw/current/scripts/constants.lua#L1508)、[听众半径 12](../../../raw/current/scripts/tuning.lua#L9166)
2. **延时启动**：结算后 21 帧（状态第 42 帧）在原地放 `hermitcrab_fx_med`，结算后 33 帧（状态第 54 帧）执行 `StartTeleport`——玩家走 `sg:GoToState("forcetele")` 并挂 `statemem.teleport_task`，**实际位移还要再等 12 帧**；非玩家实体改为无敌＋隐藏＋影子关闭后在启动分支内**直接**续传落位。[延时安排](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L117-L118)、[StartTeleport](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L64-L82)
3. **落位**：`ContinueTeleport`（玩家在启动后 12 帧，非玩家当场）——目的地放 `hermitcrab_fx_med`、有 `Physics` 走 `Physics:Teleport`（无 Physics 退回 `Transform:SetPosition`）、推 `teleport_move` 事件、`DoDeltaMoistureToEntity` 加湿（基础值与防水折算、截断口径见[快速判断](#快速判断)）；玩家再 `SnapCamera`＋`ScreenFade` 并再等 12 帧。[ContinueTeleport](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L44-L62)
4. **到达**：`EndTeleport`——正在扛重物的玩家先卸下 BODY 槽重物并丢在地上，再回 `wakeup`（幽灵则 `appear`）状态，1.5~1.75 秒后播报 `ANNOUNCE_HERMITCRAB_SHELL_ARRIVE`；非玩家实体恢复显示、影子、可伤并推 `teleported`。[EndTeleport](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L19-L42)

## 获取

盐晶组合机（`shellweaver`）配方 `shellweaver_hermitcrab_shell`：盐晶 3＋沙之石 1＋蜗牛龟壳片 3，产物 `hermitcrab_shell`，挂在 `TECH.SHELLWEAVER_THREE`＝组合机二级档（机器在有效装饰区内且装饰分过二级阈值才升 L2，L1 档做不了）。[配方](../../../raw/current/scripts/recipes.lua#L989)、[二级档判定](../../../raw/current/scripts/prefabs/shellweaver.lua#L128-L141)、[TECH 定义](../../../raw/current/scripts/constants.lua#L1298-L1299)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`instrument` | 吹奏入口：`SetRange(12)`、`onplayed` 传送判定、`onheard` 照料分发、`SetAssetOverrides` 换声 | 主模拟；`Play` 先 onplayed 后逐听众 onheard | [[reference/components/instrument]]；[接线](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L186-L190) |
| 组件：`tool` | `SetAction(ACTIONS.PLAY)` 提供吹奏动作 | 主模拟 | tool 页 Wiki 待建；[挂载](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L192-L193) |
| 组件：`finiteuses` | 10 次上限、PLAY 扣 1、`SetModifyUseConsumption` 按结果放行 | 失败且未命中照料组件才 0 消耗；用尽 `Remove` | [[reference/components/finiteuses]]；[配置](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L195-L200)、[钩子](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L139-L157) |
| 组件：`inventoryitem`／`floater`／`hauntable` | 可拾取、浮水 small、作祟弹开 | 两端构造（浮水 pristine 前） | [[reference/components/inventoryitem]]、[[reference/components/floater]]、[[reference/components/hauntable]]；[构造](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L159-L206) |
| 关联组件：`hermitcrab_relocation_manager`（世界级） | `GetPearlsHouse()` 提供传送目的地 | 仅地表主机；搬家期间不影响吹奏目的地查询 | [[reference/components/hermitcrab_relocation_manager]]；[查询](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L358-L365) |
| 关联 Prefab：`hermithouse*` 五形态 | 传送目的地实体（任一形态均可） | 房体注册与升级链归房体页 | 房体页 Wiki 待建；[[reference/prefabs/hermithouse-laundry|洗衣装饰口径]]、[[reference/prefabs/hermithouse-ornament|风铃页]] |
| SG：`play_horn`／`forcetele`（玩家） | 吹奏动作宿主状态；第 21 帧结算 PLAY、34／43 帧摘 busy，传送启动（结算＋33 帧）晚于两者 | 玩家端；幽灵走 `appear` | [play_horn](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9342-L9375)、[forcetele](../../../raw/current/scripts/stategraphs/SGwilson.lua#L17433-L17438) |
| 资源：`anim/hermitcrab_shell.zip`＋音效 `hookline_2/hermitcrab_shell_teleport/use` | 本体动画与吹奏声经 `SetAssetOverrides` 注入 | 非皮肤 build，固定资源 | [声明](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L1-L4)、[注入](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L190) |

## 典型接入

### 给号角类物品接"按结果扣耐久"

- 前提与选择：模组吹奏道具想要"无效使用不扣耐久"，复用本件的三件套——`instrument` 回调里置旗、`finiteuses:SetModifyUseConsumption` 读旗、`ACTIONS.PLAY` 走标准动作（保证 `BufferedAction:Do` 先 fn 后扣的顺序）。
- 生效与撤销：旗子是物品实例字段（不持久化）；若把道具改成非 PLAY 动作，`OnUsedAsItem` 只对 `consumption[action]` 有配置的动作触发。
- 原版依据：[UseModifier](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L139-L157)、[消耗顺序](../../../raw/current/scripts/bufferedaction.lua#L22-L32)

```lua
-- 服务端物品构造内（主模拟段）
local inst = CreateEntity()
-- …实体接线省略…
inst:AddComponent("finiteuses")
inst.components.finiteuses:SetMaxUses(10)
inst.components.finiteuses:SetConsumption(ACTIONS.PLAY, 1)
inst.components.finiteuses:SetModifyUseConsumption(function(uses, action, doer, target, item)
    if item.my_custom_success then
        item.my_custom_success = nil
        return uses -- 有效使用：按原倍率扣
    end
    return 0 -- 无效使用：不扣
end)
```

- 调整与验证：`SetModifyUseConsumption` 的 `uses` 参数已含 `efficientuser` 倍率（[实现](../../../raw/current/scripts/components/finiteuses.lua#L101-L116)）；示例按主模拟环境编写，未运行游戏。注意示例的"自定义成功旗"与原版口径不同——本件原版是"听众命中照料组件即置旗"（OnHeard 无条件置旗，与 `TendTo` 结果无关，[原版](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L125-L130)），复用三件套时按自己的成功定义置旗即可，两者不冲突。

## 常见陷阱与限制

- **传送是"结算时预检、结算＋33 帧启动（玩家再＋12 帧位移）"**：`OnPlayed` 在 PLAY 结算当场完成落点搜索与资格判定，失败当场定旗；真正的位移对玩家还要再过 12 帧（非玩家在启动分支当场落位）——若模组在这窗口内移动／禁用玩家，需自行处理 `teleport_task` 状态。别把"吹了"直接当"已经到了"写断言，也别用"是否早于 busy 解除"描述启动时点（实际晚于两个 busy 摘除点）。[时序](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L117-L118)
- **TUNING 键名拼写是 `HERMTICRAB_SHELL_RANGE`**：源码即如此（少了 I），修改配置时按实际键名查。[数值](../../../raw/current/scripts/tuning.lua#L9166-L9168)
- **失败播报依赖下一次读取旗子**：`badteleportpoint` 在失败吹奏的同一动作内被 `UseModifier` 清掉并安排播报；若模组改写消耗流程绕过 `OnUsedAsItem`，播报链路也会断。[UseModifier](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L139-L157)
- **非玩家也能吹**：`OnPlayed` 对无 `noteleport` 标签的任意实体生效，非玩家走"无敌＋隐藏＋瞬移＋恢复"分支（无 SG 依赖）；给生物接这把海螺时按该分支测。[StartTeleport](../../../raw/current/scripts/prefabs/hermitcrab_shell.lua#L64-L82)
- **名称实显为"搬运海螺"**：`STRINGS.NAMES.HERMITCRAB_SHELL`＝"搬运海螺"，不是"寄居蟹壳"（那是 `hermitcrab_shell` 的 bank/build 名，两件物品不同）。[po](../../../raw/current/scripts/languages/chinese_s.po#L346604-L346607)

## 验证记录

- 源码审阅：2026-11-19 二轮复检修订，Steam buildid 26474873。实读 `hermitcrab_shell.lua` 全文、`instrument.lua`／`finiteuses.lua`／`farmplanttendable.lua` 全文、`bufferedaction.lua` 的 Do 顺序、`hermitcrab_relocation_manager.lua` 的 GetPearlsHouse、`componentutil.lua` 禁传点与 `DoDeltaMoistureToEntity` 与 `components/map.lua` 保险库房间判定、`moisture.lua` 的 `DoDelta` 截断段、`SGwilson.lua` play_horn 时间轴（21/34/43 帧节点）与 forcetele 状态名、`constants.lua` 的 MAX_PHYSICS_RADIUS、`shellweaver.lua` 二级档判定、配方与 tuning、po 名称键（含材料名）。未覆盖：`SGwilson` forcetele 状态内部表现、`DoDeltaMoistureToEntity` 的分片细节、盐晶组合机装饰分全链。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
