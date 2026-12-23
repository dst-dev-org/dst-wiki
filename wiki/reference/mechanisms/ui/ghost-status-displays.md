---
title: 玩家变鬼再复活时，状态面板怎样接续
created: 2026-12-07
updated: 2026-12-20
type: mechanism
summary: 查非分屏威尔逊变鬼和复活时，状态控件怎样显隐、哪些玩家事件继续监听，以及原徽章怎样重读当前值。
aliases: [变鬼后状态栏, 复活后状态栏, 复活后徽章刷新, StatusDisplays:SetGhostMode, isghostmodedirty]
tags: [mechanism, ui, lifecycle, event, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/player_common.lua, prefabs/player_common_extensions.lua, prefabs/player_classified.lua, prefabs/resurrectionstatue.lua, stategraphs/SGwilson.lua, stategraphs/SGwilsonghost.lua, components/health.lua, components/health_replica.lua, components/attuner.lua, actions.lua, tuning.lua, screens/playerhud.lua, widgets/screen.lua, widgets/controls.lua, widgets/statusdisplays.lua, widgets/widget.lua, widgets/healthbadge.lua, frontend.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 玩家变鬼再复活时，状态面板怎样接续

## 快速判断

- 普通生存、非分屏且世界允许变鬼时，威尔逊的 `PlayerHud`、`Controls`、`StatusDisplays` 及生命等徽章沿用原实例。进鬼模式立即隐藏存活徽章，鬼模式静态任务执行时撤下相应的玩家事件。复活时同一面板先对徽章调用 `Show()`，玩家模式静态任务再重装已撤下的数值监听并主动读当前值。[面板挂载](../../../../raw/current/scripts/widgets/controls.lua#L211-L215) · [显隐与任务](../../../../raw/current/scripts/widgets/statusdisplays.lua#L539-L626) · [接回数值](../../../../raw/current/scripts/widgets/statusdisplays.lua#L16-L46)
- 排查复活显示时，分别检查前端渐黑、HUD 根节点显隐、徽章自身显隐和面板的 `modetask`。原版 HUD 根节点的 `Widget:Hide()` 更新其可见状态，面板的模式任务仍由 `modetask` 管理。Lua 侧登记任务时直接交给静态调度器，回调执行时按字段决定是否重绑和补读，两个步骤均无根节点可见性门禁。[前端渐变](../../../../raw/current/scripts/prefabs/player_classified.lua#L1018-L1030) · [HUD 根节点](../../../../raw/current/scripts/screens/playerhud.lua#L68-L75)、[根节点显隐](../../../../raw/current/scripts/screens/playerhud.lua#L350-L364) · [Widget 隐藏](../../../../raw/current/scripts/widgets/widget.lua#L311-L316)、[默认 `OnHide`](../../../../raw/current/scripts/widgets/widget.lua#L427-L428) · [模式任务安排](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626)、[静态调度](../../../../raw/current/scripts/entityscript.lua#L1533-L1543) · [监听与补读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L16-L46)

## 关键流程

### 哪个对象通知面板切换

主模拟死亡状态在普通鬼魂分支向玩家发 `makeplayerghost`。`OnMakePlayerGhost` 设置玩家标记，预置复活生命并调用该玩家的 `player_classified:SetGhostMode(true)`，随后在玩家上发 `ms_becameghost`。肉块雕像复活时，`DoActualRez` 调同一 setter 写 `false`，稍后在玩家上发 `ms_respawnedfromghost`。[死亡分支](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L3918-L3933) · [玩家接线](../../../../raw/current/scripts/prefabs/player_common.lua#L2652-L2657) · [变鬼结算](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L719-L738) · [复活切换](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L349-L356) · [复活完成事件](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L422-L430)

主机的 setter 写 `isghostmode` 后直接调用 `OnGhostModeDirty`。独立客户端由该玩家的 classified 接收 `isghostmodedirty` 后进入同一处理函数，有父玩家且已有 HUD 时走 `parent:SetGhostMode(...)` → `HUD.controls:SetGhostMode(...)` → 现有 `controls.status:SetGhostMode(...)`。两条 `ms_` 事件是主模拟玩家上的通知，这条 HUD 调用链由 classified 的布尔值驱动。[字段与事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L1606-L1609) · [主机 setter](../../../../raw/current/scripts/prefabs/player_classified.lua#L1143-L1151) · [两端接线](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1294) · [远端监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1225-L1228) · [玩家与 Controls 转发](../../../../raw/current/scripts/prefabs/player_classified.lua#L815-L822)、[玩家方法](../../../../raw/current/scripts/prefabs/player_common.lua#L955-L962)、[面板方法](../../../../raw/current/scripts/widgets/controls.lua#L497-L501)

### 控件和旧监听怎样接续

| 观察点 | 进入鬼模式 | 回到玩家模式 |
|---|---|---|
| 原状态面板与子控件 | `heart`、`stomach`、`brain`、湿度计和船只表执行 `Hide()`，三项基础徽章停止警告。面板及这些子控件保留。 | 对同一组子控件调用 `Show()`，具体能否在屏幕上看见还受祖先和各控件自身显示条件影响。[子控件构造](../../../../raw/current/scripts/widgets/statusdisplays.lua#L316-L354) · [立即显隐](../../../../raw/current/scripts/widgets/statusdisplays.lua#L539-L582) · [有效可见性](../../../../raw/current/scripts/widgets/widget.lua#L101-L103) |
| 由面板实例监听的存活事件 | `OnSetGhostMode` 执行时，以 `StatusDisplays.inst` 为监听者，从同一 `owner` 撤下 `forcehealthpulse`、`healthdelta`、`hungerdelta`、`sanitydelta`、`moisturedelta` 和登离平台监听，并清空对应回调字段。 | `OnSetPlayerMode` 按空字段重挂到同一个 `owner`，随后从该玩家的 `replica.health`、`replica.hunger`、`replica.sanity` 及 `GetMoisture()` 读当前值，船只表则重查当前平台。生命徽章沿用[[reference/mechanisms/ui/health-badge-refresh#创建徽章与首次读值|创建徽章与首次读值]]里的取值入口，补读比例、上限和惩罚比例。[解绑](../../../../raw/current/scripts/widgets/statusdisplays.lua#L151-L185) · [重绑与主动读值](../../../../raw/current/scripts/widgets/statusdisplays.lua#L16-L62) · [生命徽章取值](../../../../raw/current/scripts/widgets/statusdisplays.lua#L629-L638) |
| 复活按钮及调谐监听 | `resurrectbutton` 是构造时就存在的子控件；构造期在同一玩家上的 `gotnewattunement` 与 `attunementlost` 监听继续使用，鬼模式有可用类型的调谐时显示按钮。 | 按钮留在面板，玩家模式隐藏。切换时取消未执行的按钮更新任务，并从该玩家 `attuner` 重查调谐。`attuner` 更新代理表后在玩家上发调谐事件。[按钮与监听](../../../../raw/current/scripts/widgets/statusdisplays.lua#L344-L389) · [切换重查](../../../../raw/current/scripts/widgets/statusdisplays.lua#L609-L621) · [按钮显隐](../../../../raw/current/scripts/widgets/statusdisplays.lua#L1001-L1020) · [调谐事件来源](../../../../raw/current/scripts/components/attuner.lua#L60-L78) |

同一个 `SetGhostMode` 调用中，显隐直接生效，监听的撤下和重挂由稍后执行的零延时静态任务完成。若同一面板已在存活时注册监听，且在鬼模式任务执行前切回玩家模式，`SetGhostMode(false)` 会取消旧任务，原订阅仍在。玩家模式任务看到相应字段已有回调，会跳过重复订阅和该分支的补读。徽章自己也能持有监听，例如构造时 `HealthBadge.inst` 向同一玩家订阅 `starthealthregen`，这条订阅由保留的徽章持有。[模式判断与隐藏徽章](../../../../raw/current/scripts/widgets/statusdisplays.lua#L539-L549)、[取消与安排](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626) · [补读门禁](../../../../raw/current/scripts/widgets/statusdisplays.lua#L19-L46) · [徽章自有监听](../../../../raw/current/scripts/widgets/healthbadge.lua#L93-L102)

### 实际销毁时怎样清掉面板

玩家实体执行 `EntityScript:Remove()` 时先派发 `onremove`，再清理玩家订阅的事件和以玩家为来源的订阅。此时已从面板的监听表中清掉以该玩家为来源的关系。实例自己的 `self:OnRemoveEntity()` 随后才运行。[事件与任务清理](../../../../raw/current/scripts/entityscript.lua#L1747-L1754) · [清理双方事件关系](../../../../raw/current/scripts/entityscript.lua#L1258-L1286) · [实例回调](../../../../raw/current/scripts/entityscript.lua#L1800-L1804)

该玩家仍有 HUD 且 HUD 在前端栈中时，玩家的 `OnRemoveEntity` 经 `DeactivateHUD` 弹出 HUD。`PopScreen` 调用 `PlayerHud:OnDestroy()`，它接着调用 `Screen.OnDestroy(self)` 执行 `Kill()`。`Kill()` 递归销毁子控件，面板自己的 `inst` 移除时清理届时仍在的事件关系、取消待执行任务。再次执行 `ActivateHUD` 时会新建 `PlayerHud`。[玩家退场](../../../../raw/current/scripts/prefabs/player_common.lua#L1199-L1206) · [HUD 新建与退栈](../../../../raw/current/scripts/prefabs/player_common.lua#L740-L759) · [栈中命中分支](../../../../raw/current/scripts/frontend.lua#L1105-L1119) · [HUD 销毁回调](../../../../raw/current/scripts/screens/playerhud.lua#L248-L258) · [Screen 销毁回调](../../../../raw/current/scripts/widgets/screen.lua#L20-L22) · [递归销毁](../../../../raw/current/scripts/widgets/widget.lua#L291-L297)、[Widget 方法](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) · [移除时清理](../../../../raw/current/scripts/entityscript.lua#L1747-L1754)

## 典型接入

### 用肉块雕像复活分段核对

选已调谐肉块雕像的独立客户端威尔逊，让其死亡并完成变鬼任务，保持原地等面板稳定，再按复活按钮。按钮到主模拟动作的入口见[[reference/prefabs/resurrectionstatue#调谐与远程复活|肉块雕像的调谐与远程复活]]。

- **主模拟。** 成功动作发 `respawnfromghost`，`OnRespawnFromGhost` 调用 `ShowHUD(false)`。进入 `DoActualRez` 后先调用 `player_classified:SetGhostMode(false)`，再给雕像发 `activateresurrection`，雕像收到该事件立即移除。随后切入 `rebirth`，退出时调用 `ShowHUD(true)`。[动作取源](../../../../raw/current/scripts/actions.lua#L4118-L4130) · [请求隐藏](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L569-L592) · [写模式、发事件与进状态](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L349-L376) · [雕像移除](../../../../raw/current/scripts/prefabs/resurrectionstatue.lua#L176) · [动画退出](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L3571-L3584)
- **独立客户端。** `isghostmodedirty` 将原面板切回玩家模式，再由本地的 `OnSetPlayerMode` 静态任务重订阅和补读。主模拟调用 `ShowHUD` 写入 classified 的 `ishudvisible`，远端有父玩家和 HUD 时，`playerhuddirty` 的处理函数调用 `PlayerHud:Hide()` 或 `Show()`。远程复活开始渐黑、移到来源处时请求淡入，由主模拟 `ScreenFade` 写入 `fadetime` 和 `isfadein`。远端收到 `playerfadedirty` 后，`OnPlayerFadeDirty` 同样要求父玩家和 HUD，本例调用 `TheFrontEnd:Fade`。[模式接收](../../../../raw/current/scripts/prefabs/player_classified.lua#L815-L822) · [本地任务](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626) · [HUD 写入入口](../../../../raw/current/scripts/prefabs/player_common.lua#L1555-L1559)、[写入 classified](../../../../raw/current/scripts/prefabs/player_classified.lua#L1162-L1165)、[HUD 字段与事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L1485)、[模式与 HUD 监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1226-L1228)、[HUD 显隐接收端](../../../../raw/current/scripts/prefabs/player_classified.lua#L834-L840)、[更新根节点](../../../../raw/current/scripts/screens/playerhud.lua#L350-L364) · [发起渐黑](../../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L160-L169)、[移到复活点时淡入](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L523-L535)、[渐变写入](../../../../raw/current/scripts/prefabs/player_common.lua#L1658-L1665)、[渐变字段与事件](../../../../raw/current/scripts/prefabs/player_classified.lua#L1508-L1509)、[渐变监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1259-L1262)、[前端渐变](../../../../raw/current/scripts/prefabs/player_classified.lua#L1018-L1030)

分别在鬼模式和玩家模式的任务执行后，将 `HUD.controls.status` 和 `status.heart` 的引用与变鬼前比较，仍为原来的两个对象。用数值刷新事件 `healthdelta` 验收监听接续。鬼模式任务撤下订阅并清空 `status.onhealthdelta`，玩家模式任务写入新回调，并让 `status.inst` 重新订阅 `status.owner` 的事件。实际订阅可查 `status.inst.event_listening`。增益图标监听的验收见[常见陷阱与限制](#常见陷阱与限制)。[鬼模式清理](../../../../raw/current/scripts/widgets/statusdisplays.lua#L159-L162) · [玩家模式重挂](../../../../raw/current/scripts/widgets/statusdisplays.lua#L24-L28) · [登记订阅](../../../../raw/current/scripts/entityscript.lua#L1214-L1229)、[撤下回调](../../../../raw/current/scripts/entityscript.lua#L1249-L1256)

无额外复活倍率或数值修正、上限为 150 时，主模拟在变鬼结算就预置了 50。远端副本读到同步后的 `50/150` 时，玩家模式任务会把该比例交给原生命徽章。整套 HUD 恢复后可按[[reference/mechanisms/ui/health-badge-refresh#用一次仙人掌刺伤分段验收|生命徽章的数字显示条件]]查看 `50`。[预置生命与刷新](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L724-L733) · [默认复活生命](../../../../raw/current/scripts/tuning.lua#L2373) · [触发刷新](../../../../raw/current/scripts/components/health.lua#L151-L153) · [远端比例](../../../../raw/current/scripts/components/health_replica.lua#L90-L98) · [原徽章回填](../../../../raw/current/scripts/widgets/statusdisplays.lua#L24-L28)、[应用比例](../../../../raw/current/scripts/widgets/statusdisplays.lua#L629-L638)

## 常见陷阱与限制

- `healthdelta` 与生命增益图标的 `clienthealthbuffdirty` 各有回调。若存活时已注册增益图标监听，且 `OnSetGhostMode` 静态任务已执行，任务会撤下该订阅。清理代码给 `onheartbonusdirty` 赋 `nil`，`onheartbuffdirty` 字段仍持有原回调。复活后同一面板因 `onheartbuffdirty == nil` 的条件未满足，跳过这个监听的重挂。若在鬼模式任务执行前切回玩家模式，旧任务被取消，原订阅仍在。验收生命比例时可单独查 `healthdelta` 与 `SetHealthPercent`。[增益图标注册](../../../../raw/current/scripts/widgets/statusdisplays.lua#L101-L105) · [实际撤下和字段写入](../../../../raw/current/scripts/widgets/statusdisplays.lua#L214-L218) · [反向切换取消任务](../../../../raw/current/scripts/widgets/statusdisplays.lua#L623-L626) · [生命比例补读](../../../../raw/current/scripts/widgets/statusdisplays.lua#L24-L28)

## 验证记录

- 2026-12-07 按 Steam build `26797476` 核对普通威尔逊变鬼、肉块雕像复活、HUD 通知、徽章显隐、玩家事件的拆装与补读，以及玩家退场销毁 HUD 子树。
- 未覆盖分屏、角色专属徽章、尸体复活和其他复活道具。未运行游戏，数值、显示与监听结果均为 Lua 源码预期，未测远端消息和本地任务的相对帧序，以及 HUD 根节点隐藏期间静态任务的实际执行时机。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ui/index|玩家 HUD 与界面交互]]。
