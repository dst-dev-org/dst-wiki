---
title: "playeractionpicker"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "玩家动作拾取器：把鼠标/准星输入翻译成按优先级排序的 BufferedAction 候选，经动作过滤栈与左右键覆盖点实现角色定制交互。"
aliases: ["动作拾取", "左键右键动作", "playeractionpicker 组件"]
tags: [component, callback]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/playeractionpicker.lua", "prefabs/player_common.lua", "components/playercontroller.lua", "actions.lua", "componentactions.lua", "components/container.lua", "widgets/containerwidget.lua", "modutil.lua", "prefabs/wolfgang.lua", "prefabs/woodie.lua", "prefabs/iceskater_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# playeractionpicker

## 快速判断

- 职责与适用：`inst == ThePlayer 或 TheWorld.ismastersim` 时随 playercontroller 一起挂载（prefabs/player_common.lua:1019-1027）；只产出候选动作，执行权在 playercontroller。
- 优先使用：改默认点击行为 → `leftclickoverride`/`rightclickoverride`（:19-20，wolfgang.lua:549、woodie.lua:385 用例）；临时屏蔽某类动作 → `PushActionFilter`/`PopActionFilter`（:102-120）。滑冰等场景需要压过普通栈时，用 `PushBlockAllActionsFilter`，按来源和原因配对释放。
- 带 `buttoninfo` 的容器通常在打开时登记。默认右键命中登记项时，先处理容器，再考虑点位后备，详情见下表。未阻断时，库存候选的 `CONTROL_FORCE_TRADE` 强制丢弃受槽位与堆叠条件限制。[容器分流](../../../raw/current/scripts/components/playeractionpicker.lua#L516-L537) [库存候选](../../../raw/current/scripts/components/playeractionpicker.lua#L360-L375)
- 原版动作对象和 `priority` 在 `actions.lua` 定义。`componentactions.lua` 的 `CollectActions` 按交互类型和组件派发候选收集器。拾取器决定使用哪路收集，常规路径随后对候选排序、过滤、包装为 `BufferedAction` 并选择首项。[动作构造与默认值](../../../raw/current/scripts/actions.lua#L294-L319) [原版优先级](../../../raw/current/scripts/actions.lua#L363-L386) [候选收集](../../../raw/current/scripts/componentactions.lua#L3245-L3272) [排序、过滤与包装](../../../raw/current/scripts/components/playeractionpicker.lua#L151-L180) [鼠标取首项](../../../raw/current/scripts/components/playeractionpicker.lua#L658-L659)

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `DoGetMouseActions` | `(position?, target?, spellbook?) -> lmb, rmb` | 总入口（playercontroller.lua:2842/:4979-4982/:5169）。`position` 为 `nil` 时，先查鼠标下是否有 HUD 实体。有则直接结束，调用方拿不到左右键候选。否则取本地位置并检查可见性。传入非 `nil` 的 `position` 时跳过这里的 HUD 与可见性检查。本地检查判为不可见时，AOE 瞄准返回两个 `nil`，其他情况的左键仅保留 `DROP`（距离小于 4）、`SET_HEADING`、`BOAT_CANNON_SHOOT`，右键仅保留 `STOP_STEERING_BOAT`、`BOAT_CANNON_STOP_AIMING`。常规路径取两键首项，同一动作对象且 `invobject` 相同才清除右键重复项。用物等于该动作的 `doer` 时按 `nil` 比较。右键首项为指向自己的 `CLOSESPELLBOOK` 时也会清除。这两种清除都不会递补右键次项。[本地 HUD 与可见性门禁](../../../raw/current/scripts/components/playeractionpicker.lua#L598-L656) [取首项、法术书与去重](../../../raw/current/scripts/components/playeractionpicker.lua#L658-L679) |
| `GetLeftClickActions`/`GetRightClickActions` | `(position, target, …) -> table` | 覆盖→掌舵/炮击/高尔夫意图→持有物/装备/场景/点动作分支（:401-486、:488-596）。右键对场景目标使用装备时，若装备有 `aoetargeting` 且正在瞄准，仅空表或首项为 `CASTAOE` 的列表原样返回，其他列表整个清空（:539-549）。 |
| `SortActionList` | `(actions, target, useitem?) -> BufferedAction[]` | 按 `action.priority` 降序，逐个过 `actionfilter`，target 为实体/Vector3 分别组装 BufferedAction，`CASTAOE` 在用物带 `aoetargeting` 时读取范围（:157-180）。 |
| `PushActionFilter` / `PopActionFilter` | `(filterfn, priority?)` / `(filterfn?)` | 普通栈仅最高优先级生效，同级取最新项。省略优先级用 0。弹栈按函数从尾端移除一项，省略函数则移除末项，空栈无操作。`ACTION_FILTER_PRIORITIES`（:1-9）有 paused 999/ghost 99/mounted 20/floaterheld 15/heavylifting 10/default -99。玩家默认过滤在 player_common.lua:1027。[选取规则](../../../raw/current/scripts/components/playeractionpicker.lua#L61-L78) [普通栈](../../../raw/current/scripts/components/playeractionpicker.lua#L102-L120) |
| `PushBlockAllActionsFilter` / `PopBlockAllActionsFilter` | `(source?, reason?)` | 独立阻断栈非空时，`actionfilter` 固定拒绝，普通栈保留。来源默认玩家自身，外部来源移除时自动弹出。手动弹出从尾端移除一项来源和原因都匹配的记录，最后一项释放后重新选普通过滤器。[阻断函数](../../../raw/current/scripts/components/playeractionpicker.lua#L11-L13) [压入与释放](../../../raw/current/scripts/components/playeractionpicker.lua#L122-L149) |
| `IsBlockingAllActions` | `() -> boolean` | 查询当前是否使用阻断过滤器。切入时若有 HUD，先关已开的法术轮、禁制作、取消范围瞄准和放置。切出时若有 HUD 则解禁制作。切换后由玩家派 `blockallactions`，数据依次为 `true`、`false`。移除组件时解绑容器和外部来源监听，若仍阻断则直接派 `false`，此处未调用 HUD 解禁。[切换顺序](../../../raw/current/scripts/components/playeractionpicker.lua#L80-L99) [组件移除](../../../raw/current/scripts/components/playeractionpicker.lua#L27-L39) |
| `GetInventoryActions` | `(useitem, right?) -> table` | **阻断时**先查容器副本。无副本、带 `portablestorage`、服务器暂停或 `hand_inv` 未装备都返回空表。否则只取 `INVENTORY` 实际收集到的一项 `RUMMAGE`，设 `options.instant = true`，未收集到则返回空表。阻断分支跳过常规排序和强制丢弃。[阻断例外](../../../raw/current/scripts/components/playeractionpicker.lua#L330-L358) **未阻断时**按住 `CONTROL_FORCE_TRADE`，若物品未被锁在槽内（包括缺少 `inventoryitem` replica），直接追加 `DROP`。锁槽时还需按住 `CONTROL_FORCE_STACK`，且 `stackable:IsStack()` 为真，才走强制丢弃。其余情况走 `CollectActions("INVENTORY")`。未按 `CONTROL_FORCE_STACK` 时，排序及过滤后若仍有 `DROP`，给第一条设置 `options.wholestack = true`。[强制丢弃与整叠选项](../../../raw/current/scripts/components/playeractionpicker.lua#L360-L388) |
| `GetPointActions`/`GetPointSpecialActions`/`GetDoubleClickActions` | `(pos, …) -> table` | POINT 场景 + `pointspecialactionsfn`（:298-307，支持准星点位 pos2 返回）与 `doubleclickactionsfn`（:313-320）。 |
| `RegisterContainer` / `UnregisterContainer` | `(container) -> nil` | 普通开关链在打开时登记、关闭时注销，实体移除时还会经 `onremove` 注销。本地 `ContainerWidget:Open` 要求 `widget.buttoninfo`、操作者和拾取器均存在。主模拟的 `Container:Open` 在操作者没有 HUD 时直接登记，仍需有 `widget.buttoninfo` 和拾取器。HUD 与无 HUD 两路分别在界面关闭和该操作者的容器关闭时注销。[登记表与实体移除](../../../raw/current/scripts/components/playeractionpicker.lua#L41-L55) [主模拟打开](../../../raw/current/scripts/components/container.lua#L636-L654) [主模拟关闭](../../../raw/current/scripts/components/container.lua#L682-L705) [界面打开](../../../raw/current/scripts/widgets/containerwidget.lua#L54-L59) [界面关闭](../../../raw/current/scripts/widgets/containerwidget.lua#L299-L309) |
| `HasContainerWidgetAction` | `() -> boolean` | 登记表至少有一个容器时返回 `true`。[登记表查询](../../../raw/current/scripts/components/playeractionpicker.lua#L57-L59) |

## 关键流程：一次左键点击的决策链

1. `leftclickoverride` 先行：返回非空即用，`usedefault` 为假值也短路（:402-407）。
2. 意图类短路：掌舵（SET_HEADING）、船炮瞄准、高尔夫瞄准（:415-429）。
3. 持有有效的活动物品时，点自己先走 `GetInventoryActions`，按上表分流。原版 `INVENTORY.container` 要求该物品不在活动格，手持容器点自己不能靠这个收集器取得阻断期的 `RUMMAGE`。[容器物品候选](../../../raw/current/scripts/componentactions.lua#L2615-L2629) 点普通实体收集 `USEITEM`，空地、可走平台或带 `ignoremouseover` 标签的目标走 `POINT`。目标带 `walkableperipheral` 且 `USEITEM` 候选为空时也回退到 `POINT`。没有活动物品时，点其他实体按 `CONTROL_FORCE_INSPECT` → `LOOKAT`、敌方或 `CONTROL_FORCE_ATTACK` → `ATTACK`、装备 → `EQUIPPED` 的顺序处理，候选为空时回退 `SCENE`。[左键活动物品与场景目标](../../../raw/current/scripts/components/playeractionpicker.lua#L431-L463)
4. 此时 `actions` 和目标均为 `nil`，且点击点可通行，才尝试装备的 `POINT` 动作并移除首个 `DROP`（:466-479）。仍无候选再试 `GetPointSpecialActions`（:480-483）。

排查空格与鼠标左键为何选到不同目标，可用[[reference/components/playercontroller#空格与鼠标左键拾取地面的普通斧头|普通斧头的拾取案例]]对照目标选取、远端请求和最终收纳。

## 典型接入

### 给角色自定义左键（wolfgang 模式复现）

- 在角色已挂载拾取器的作用域中使用下面的片段。`inst` 是角色，`ACTIONS` 是游戏动作表（模组环境可用 `GLOBAL.ACTIONS`），将 `MY_ACTION` 和 `my_tag` 换成已注册的动作和目标标签。标签匹配时片段接管左键，过滤后即使没有候选，也会截断默认链。`return nil, true` 则继续默认选择。[拾取器挂载](../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [覆盖返回值](../../../raw/current/scripts/components/playeractionpicker.lua#L401-L407)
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

- 过滤栈成对 Push/Pop，骑乘用 `mounted` 档。`AddAction` 按参数创建新 `Action` 时，构造器会把未指定的 `priority` 设为 0。两个候选进入同一列表且都通过过滤时，要靠优先级确保一项排在另一项前面，其 `priority` 须严格更高。比较器同值时无额外排序规则。[骑乘过滤用例](../../../raw/current/scripts/components/playercontroller.lua#L5575-L5582) [新动作登记入口](../../../raw/current/scripts/modutil.lua#L442-L454) [动作默认值](../../../raw/current/scripts/actions.lua#L294-L310) [候选比较与排序](../../../raw/current/scripts/components/playeractionpicker.lua#L151-L168)

## 常见陷阱与限制

- 阻断栈压过 `paused` 等所有普通档。原版 `iceskater_fx` 用特效实例和 `"iceskating"` 配对压入、弹出。嵌套时只在切换阻断状态时通知，不能靠事件计数还原栈深。[开始滑冰](../../../raw/current/scripts/prefabs/iceskater_fx.lua#L42-L48) [停止滑冰](../../../raw/current/scripts/prefabs/iceskater_fx.lua#L78-L82)
- 覆盖回调直接返回自建动作列表时不会自动调用 `SortActionList`。上例显式经过过滤，阻断时返回空表。若本地左键没有已选动作，读取缓存也为空，左键兜底 `WALKTO` 也须通过当前过滤器。[左键兜底](../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854)
- 左键覆盖未提前返回时，`GetLeftClickActions` 会读 `replica.inventory` 并将 `disable_right_click` 清为 `false`。掌舵分支的两处置真语句在原版组件中均为注释。若模组设置此字段，它在 `GetRightClickActions` 入口仍为真值时才会拦截右键及覆盖回调。[左键清标记](../../../raw/current/scripts/components/playeractionpicker.lua#L401-L419) [右键门禁与掌舵](../../../raw/current/scripts/components/playeractionpicker.lua#L488-L504)
- 黑暗中候选大削：不可见时只放行个别动作（:630-655），依赖"看得见"的 mod 逻辑在此分支拿不到常规候选。
- 默认右键优先处理仍在登记表中的容器目标，普通带按钮的容器按上表的打开与关闭时机登记或注销。只读容器在此分支将候选列表设为空，其余先走 `SCENE`，两种情况都跳过活动物品的 `USEITEM`。此时若列表为空、容器带 `walkableplatform` 或 `walkableperipheral` 标签，且点击点可通行，仍会调用 `GetPointSpecialActions`。该方法将活动物品传给已设置的 `pointspecialactionsfn`，返回排序及过滤后的候选，未设置回调时返回空列表。若右键未被 `disable_right_click` 禁用，可用先于默认分支调用的 `rightclickoverride` 接管。覆盖函数返回非空列表，或让第二返回值 `usedefault` 为假值，都会截断默认选择。[右键关停与覆盖](../../../raw/current/scripts/components/playeractionpicker.lua#L488-L498) [容器与活动物品分支](../../../raw/current/scripts/components/playeractionpicker.lua#L516-L537) [点位后备条件](../../../raw/current/scripts/components/playeractionpicker.lua#L591-L595) [点位后备回调](../../../raw/current/scripts/components/playeractionpicker.lua#L298-L307)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。阻断栈压过普通栈，按来源和原因释放。阻断期库存仅保留实际收集到的即时 RUMMAGE，原版容器收集器排除活动物品。仅静态核对，未实机测试。
- 原整页核验基线为 Steam build `26335394`。Steam build `26797476` 的源码核验覆盖动作优先级、左右键候选与去重、库存候选、容器登记和右键后备、覆盖回退及示例的接入条件。[整页基线沿用依据](../../updates/build-26335394/index.md#wiki-沿用记录)
- 未覆盖手柄路径、上述示例以外的特殊角色覆盖及多个模组候选叠加的结果。
- 未运行游戏。

## 相关链接

- [[reference/components/aoetargeting]]
