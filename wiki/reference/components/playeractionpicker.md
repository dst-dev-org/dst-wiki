---
title: "playeractionpicker"
created: "2026-10-28"
updated: "2026-12-04"
type: component
summary: "玩家动作拾取器：把鼠标/准星输入翻译成按优先级排序的 BufferedAction 候选，经动作过滤栈与左右键覆盖点实现角色定制交互。"
aliases: ["动作拾取", "左键右键动作", "playeractionpicker 组件"]
tags: [component, callback]
dst_build: "steam-buildid:26335394"
size_class: standard
sources: ["components/playeractionpicker.lua", "prefabs/player_common.lua", "components/playercontroller.lua", "actions.lua", "componentactions.lua", "components/container.lua", "widgets/containerwidget.lua", "modutil.lua", "prefabs/wolfgang.lua", "prefabs/woodie.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# playeractionpicker

## 快速判断

- 职责与适用：`inst == ThePlayer 或主机` 时随 playercontroller 一起挂载（prefabs/player_common.lua:1023-1026）；只产出候选动作，执行权在 playercontroller。
- 优先使用：改默认点击行为 → `leftclickoverride`/`rightclickoverride`（:15-16，wolfgang.lua:549、woodie.lua:385 用例）；临时屏蔽某类动作 → `PushActionFilter`/`PopActionFilter`（:58-76）。
- 带 `buttoninfo` 的容器通常在打开时登记。默认右键命中登记项时，先处理容器，再考虑点位后备，详情见下表。库存候选的 `CONTROL_FORCE_TRADE` 强制丢弃受槽位与堆叠条件限制。[容器分流](../../../raw/current/scripts/components/playeractionpicker.lua#L416-L437) [库存候选](../../../raw/current/scripts/components/playeractionpicker.lua#L257-L288)
- 原版动作对象和 `priority` 在 `actions.lua` 定义。`componentactions.lua` 的 `CollectActions` 按交互类型和组件派发候选收集器。拾取器决定使用哪路收集，随后对候选排序、过滤、包装为 `BufferedAction` 并选择首项。[动作构造与默认值](../../../raw/current/scripts/actions.lua#L294-L319) [原版优先级](../../../raw/current/scripts/actions.lua#L363-L386) [候选收集](../../../raw/current/scripts/componentactions.lua#L3236-L3263) [排序、过滤与包装](../../../raw/current/scripts/components/playeractionpicker.lua#L78-L107) [鼠标取首项](../../../raw/current/scripts/components/playeractionpicker.lua#L558-L559)

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `DoGetMouseActions` | `(position?, target?, spellbook?) -> lmb, rmb` | 总入口（playercontroller.lua:2830/:4913/:5103）。`position` 为 `nil` 时，先查鼠标下是否有 HUD 实体。有则直接结束，调用方拿不到左右键候选。否则取本地位置并检查可见性。传入非 `nil` 的 `position` 时跳过这里的 HUD 与可见性检查。本地检查判为不可见时，AOE 瞄准返回两个 `nil`，其他情况的左键仅保留 `DROP`（距离小于 4）、`SET_HEADING`、`BOAT_CANNON_SHOOT`，右键仅保留 `STOP_STEERING_BOAT`、`BOAT_CANNON_STOP_AIMING`。常规路径取两键首项，同一动作对象且 `invobject` 相同才清除右键重复项。用物等于该动作的 `doer` 时按 `nil` 比较。右键首项为指向自己的 `CLOSESPELLBOOK` 时也会清除。这两种清除都不会递补右键次项。[本地 HUD 与可见性门禁](../../../raw/current/scripts/components/playeractionpicker.lua#L498-L556) [取首项、法术书与去重](../../../raw/current/scripts/components/playeractionpicker.lua#L558-L579) |
| `GetLeftClickActions`/`GetRightClickActions` | `(position, target, …) -> table` | 覆盖→掌舵/炮击/高尔夫意图→持有物/装备/场景/点动作分支（:301-386、:388-496）；右键 AOE 武器在瞄准时剥离其他动作（:447-449）。 |
| `SortActionList` | `(actions, target, useitem?) -> BufferedAction[]` | 按 `action.priority` 降序，逐个过 `actionfilter`，target 为实体/Vector3 分别组装 BufferedAction，CASTAOE 附带 aoe 范围（:84-107）。 |
| `PushActionFilter`/`PopActionFilter` | `(filterfn, priority?) -> nil` | 过滤栈只取最高优先级生效（:42-56）；全局档位 `ACTION_FILTER_PRIORITIES`（:1-9：paused 999/ghost 99/mounted 20/floaterheld 15/heavylifting 10/default -99），默认过滤在 player_common.lua:1027。 |
| `GetInventoryActions` | `(useitem, right?) -> table` | 按住 `CONTROL_FORCE_TRADE` 时，若物品未被锁在槽内（包括缺少 `inventoryitem` replica），直接追加 `DROP`。锁槽时还需按住 `CONTROL_FORCE_STACK`，且 `stackable:IsStack()` 为真，才走强制丢弃。其余情况走 `CollectActions("INVENTORY")`。未按 `CONTROL_FORCE_STACK` 时，排序及过滤后若仍有 `DROP`，给第一条设置 `options.wholestack = true`。[强制丢弃与整叠选项](../../../raw/current/scripts/components/playeractionpicker.lua#L257-L288) |
| `GetPointActions`/`GetPointSpecialActions`/`GetDoubleClickActions` | `(pos, …) -> table` | POINT 场景 + `pointspecialactionsfn`（:225-234，支持准星点位 pos2 返回）与 `doubleclickactionsfn`（:240-247）。 |
| `RegisterContainer` / `UnregisterContainer` | `(container) -> nil` | 普通开关链在打开时登记、关闭时注销，实体移除时还会经 `onremove` 注销。本地 `ContainerWidget:Open` 要求 `widget.buttoninfo`、操作者和拾取器均存在。主模拟的 `Container:Open` 在操作者没有 HUD 时直接登记，仍需有 `widget.buttoninfo` 和拾取器。HUD 与无 HUD 两路分别在界面关闭和该操作者的容器关闭时注销。[登记表与实体移除](../../../raw/current/scripts/components/playeractionpicker.lua#L22-L36) [主模拟打开](../../../raw/current/scripts/components/container.lua#L636-L654) [主模拟关闭](../../../raw/current/scripts/components/container.lua#L682-L705) [界面打开](../../../raw/current/scripts/widgets/containerwidget.lua#L54-L59) [界面关闭](../../../raw/current/scripts/widgets/containerwidget.lua#L299-L309) |
| `HasContainerWidgetAction` | `() -> boolean` | 登记表至少有一个容器时返回 `true`。[登记表查询](../../../raw/current/scripts/components/playeractionpicker.lua#L38-L40) |

## 关键流程：一次左键点击的决策链

1. `leftclickoverride` 先行：返回非空即用，`usedefault=false` 同样短路（:302-307）。
2. 意图类短路：掌舵（SET_HEADING）、船炮瞄准、高尔夫瞄准（:315-329）。
3. 持有有效的活动物品时，点自己先走 `GetInventoryActions`，按上表取 `INVENTORY` 或强制 `DROP`。点普通实体收集 `USEITEM`，空地、可走平台或带 `ignoremouseover` 标签的目标走 `POINT`。目标带 `walkableperipheral` 且 `USEITEM` 候选为空时也回退到 `POINT`。没有活动物品时，点其他实体按 `CONTROL_FORCE_INSPECT` → `LOOKAT`、敌方或 `CONTROL_FORCE_ATTACK` → `ATTACK`、装备 → `EQUIPPED` 的顺序处理，候选为空时回退 `SCENE`。[左键活动物品与场景目标](../../../raw/current/scripts/components/playeractionpicker.lua#L331-L363)
4. 空地点击：装备的 POINT 动作（剥掉 DROP 防误丢，:366-379）→ pointspecialactionsfn（:380-383）。

排查空格与鼠标左键为何选到不同目标，可用[[reference/components/playercontroller#空格与鼠标左键拾取地面的普通斧头|普通斧头的拾取案例]]对照目标选取、远端请求和最终收纳。

## 典型接入

### 给角色自定义左键（wolfgang 模式复现）

- 在角色已挂载拾取器的作用域中使用下面的片段。`inst` 是角色，`ACTIONS` 是游戏动作表（模组环境可用 `GLOBAL.ACTIONS`），将 `MY_ACTION` 和 `my_tag` 换成已注册的动作和目标标签。标签匹配时片段接管左键，过滤后即使没有候选，也会截断默认链。`return nil, true` 则继续默认选择。[拾取器挂载](../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [覆盖返回值](../../../raw/current/scripts/components/playeractionpicker.lua#L301-L307)
- 若要让主模拟与远端本地玩家采用同一规则，两端都要接上覆盖。伍迪与沃尔夫冈的原版用例在模式切换时设置或清空对应字段。[伍迪](../../../raw/current/scripts/prefabs/woodie.lua#L370-L387) [沃尔夫冈](../../../raw/current/scripts/prefabs/wolfgang.lua#L545-L562)

```lua
local function MyLeftClickPicker(inst, target, position)
    if target ~= nil and target:HasTag("my_tag") then
        return inst.components.playeractionpicker:SortActionList({ ACTIONS.MY_ACTION }, target)
    end
    return nil, true -- 继续默认逻辑
end
inst.components.playeractionpicker.leftclickoverride = MyLeftClickPicker
```

- 过滤栈成对 Push/Pop，骑乘用 `mounted` 档。`AddAction` 按参数创建新 `Action` 时，构造器会把未指定的 `priority` 设为 0。两个候选进入同一列表且都通过过滤时，要靠优先级确保一项排在另一项前面，其 `priority` 须严格更高。比较器同值时无额外排序规则。[骑乘过滤用例](../../../raw/current/scripts/components/playercontroller.lua#L5509-L5516) [新动作登记入口](../../../raw/current/scripts/modutil.lua#L442-L454) [动作默认值](../../../raw/current/scripts/actions.lua#L294-L310) [候选比较与排序](../../../raw/current/scripts/components/playeractionpicker.lua#L78-L95)

## 常见陷阱与限制

- 过滤栈只看最高优先级：低优先级过滤在高位存在时完全不生效（:42-56），恢复顺序错乱会漏掉过滤。
- 左键覆盖未提前返回时，`GetLeftClickActions` 会读 `replica.inventory` 并将 `disable_right_click` 清为 `false`。掌舵分支的两处置真语句在原版组件中均为注释。若模组设置此字段，它在 `GetRightClickActions` 入口仍为真值时才会拦截右键及覆盖回调。[左键清标记](../../../raw/current/scripts/components/playeractionpicker.lua#L301-L319) [右键门禁与掌舵](../../../raw/current/scripts/components/playeractionpicker.lua#L388-L404)
- 黑暗中候选大削：不可见时只放行个别动作（:531-555），依赖"看得见"的 mod 逻辑在此分支拿不到常规候选。
- 默认右键优先处理仍在登记表中的容器目标，普通带按钮的容器按上表的打开与关闭时机登记或注销。只读容器在此分支将候选列表设为空，其余先走 `SCENE`，两种情况都跳过活动物品的 `USEITEM`。此时若列表为空、容器带 `walkableplatform` 或 `walkableperipheral` 标签，且点击点可通行，仍会调用 `GetPointSpecialActions`。该方法将活动物品传给已设置的 `pointspecialactionsfn`，返回排序及过滤后的候选，未设置回调时返回空列表。若右键未被 `disable_right_click` 禁用，可用先于默认分支调用的 `rightclickoverride` 接管。覆盖函数返回非空列表，或让第二返回值 `usedefault` 为假值，都会截断默认选择。[右键关停与覆盖](../../../raw/current/scripts/components/playeractionpicker.lua#L388-L398) [容器与活动物品分支](../../../raw/current/scripts/components/playeractionpicker.lua#L416-L437) [点位后备条件](../../../raw/current/scripts/components/playeractionpicker.lua#L491-L495) [点位后备回调](../../../raw/current/scripts/components/playeractionpicker.lua#L225-L234)

## 验证记录

- 整页核验基线为 Steam build `26335394`。Steam build `26797476` 的源码核验覆盖动作优先级、左右键候选与去重、库存候选、容器登记和右键后备、覆盖回退及示例的接入条件。[整页基线沿用依据](../../updates/build-26335394/index.md#wiki-沿用记录)
- 未覆盖手柄路径、上述示例以外的特殊角色覆盖及多个模组候选叠加的结果。
- 未运行游戏。

## 相关链接

- [[reference/components/aoetargeting]]
