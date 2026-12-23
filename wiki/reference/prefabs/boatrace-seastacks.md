---
title: "龙舟竞赛的黄金浮标、荆棘浮标与套装"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "黄金浮标套装与荆棘浮标套装投掷后按实际落点复核，分别生成两种海面障碍。黄金浮标打破后退回套装，荆棘浮标随生成套装的竞渡猴移除。"
aliases: ["boatrace_seastack", "boatrace_seastack_monkey", "boatrace_seastack_throwable_deploykit", "boatrace_seastack_monkey_throwable_deploykit", "boatrace_seastack_throwable_deploykit_placer", "boatrace_seastack_monkey_throwable_deploykit_placer", "黄金浮标", "荆棘浮标", "黄金浮标套装", "荆棘浮标套装", "竞渡浮标", "龙舟竞赛浮标", "浮标套装投掷", "竞渡海上障碍"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/boatrace_seastack.lua", "prefabs/boatrace_common.lua", "prefabutil.lua", "languages/chinese_s.po", "entityscript.lua", "recipes.lua", "prefabs/yotd_dragonshrine.lua", "tuning.lua", "componentactions.lua", "components/inventoryitem_replica.lua", "components/playercontroller.lua", "components/placer.lua", "components/deployable.lua", "components/map.lua", "constants.lua", "actions.lua", "components/complexprojectile.lua", "simutil.lua", "componentutil.lua", "ocean_util.lua", "prefabs/boatrace_primemate.lua", "brains/boatrace_primematebrain.lua", "prefabs/boatrace_start.lua", "prefabs/yotd_boats.lua", "components/boatphysics.lua", "components/walkableplatform.lua", "components/aura.lua", "components/combat.lua", "components/workable.lua", "standardcomponents.lua", "components/thief.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙舟竞赛的黄金浮标、荆棘浮标与套装

## 快速判断

- **职责与适用**　黄金浮标和荆棘浮标是有碰撞体的海面障碍，分别由黄金浮标套装、荆棘浮标套装投掷建成。两种套装落在开阔水面时仍需通过邻近实体检查。[黄金参数](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L254-L266) [荆棘参数](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L268-L295) [落地复核](../../../raw/current/scripts/prefabs/boatrace_common.lua#L237-L274)
- **优先使用**　黄金浮标套装可用 2 个幸运金块供奉取得。竞渡时查理的选手可生成荆棘浮标套装，也能投掷拾到的黄金浮标套装。两者的玩家交互走 `DEPLOY`，选手的行为树直接发 `TOSS`。[配方](../../../raw/current/scripts/recipes.lua#L1114) [交互候选](../../../raw/current/scripts/componentactions.lua#L2079-L2110) [选手生成](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L93-L113) [选手投掷](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L10-L54)
- **重要副作用**　黄金浮标被打破会掉回套装。荆棘浮标被打破时播放爆裂特效并移除，生成者移除则走解包特效退场。生成者已在套装飞行中移除时，落成的浮标会立即退场。[破坏流程](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L19-L49) [黄金掉落](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L134-L150) [荆棘退场](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L273-L292)
- **修改边界**　比赛到点计分见 [[reference/prefabs/boatrace-common#组织比赛计分与奖品]]。塔自动生成的起跑环标记是 [[reference/prefabs/boatrace_start_flag#起跑环浮标生成预览与玩法作用|起跑环浮标]]，由塔自身负责生成与维护。

## 注册与构造

`prefablist.lua` 的加载项是 `boatrace_seastack`，六项均由 `prefabs/boatrace_seastack.lua` 返回。套装与预览由 `boatrace_common.MakeThrowableBoatRaceKitPrefabs` 包装生成，名称分别用产物名加 `_throwable_deploykit`、套装名加 `_placer`。通用的 `MakeDeployableKitItem` 和 `MakePlacer` 定义在 `prefabutil.lua`。[加载清单](../../../raw/current/scripts/prefablist.lua#L160-L166) [页面注册族返回](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L295-L303) [拼名](../../../raw/current/scripts/prefabs/boatrace_common.lua#L209-L213) [包装布局](../../../raw/current/scripts/prefabs/boatrace_common.lua#L289-L350) [通用预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L19) [通用套装构造](../../../raw/current/scripts/prefabutil.lua#L76-L118)

| 原候选注册名 | 工厂与初始化分界 | 专属差异与证据 |
|---|---|---|
| `boatrace_seastack`（黄金浮标） | `fn` 在 `SetPristine` 前构建网络实体的碰撞圆柱、水面弹性、地图图标与漂浮外观，主模拟再挂船只物理、战斗、工作和掉落组件 | 初始保留默认持久化，工作完成掉一件黄金浮标套装。[工厂与回调](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L73-L164) [实体持久化默认](../../../raw/current/scripts/entityscript.lua#L217-L223) |
| `boatrace_seastack_monkey`（荆棘浮标） | `monkeyfn` 使用与黄金浮标相同的网络、漂浮和物理结构，build 为 `boatrace_seastack_monkey` | 主模拟直接设 `persists=false`，未挂 `lootdropper`。[工厂与回调](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L166-L250) |
| `boatrace_seastack_throwable_deploykit`（黄金浮标套装） | `THROWABLE_KIT_DATA` 生成网络库存物品，分界前设可漂浮和抛射标签，主模拟装部署与抛射组件。落地通过检查后生成 `boatrace_seastack` | 显式给出额外水面测试。有效瓦片上普通落点失败保留重生的套装。[套装参数](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L254-L266) [通用落地](../../../raw/current/scripts/prefabs/boatrace_common.lua#L237-L274) |
| `boatrace_seastack_monkey_throwable_deploykit`（荆棘浮标套装） | `MONKEY_KIT_DATA` 调同一套装工厂。落地通过检查后先生成 `boatrace_seastack_monkey`，再用 `product_fn` 处理生成者 | 带 `nosteal`，未传 `extradeploytest`，有效瓦片上部署失败时用 `deployfailed_fn` 清掉刚重生的套装。[套装参数](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L268-L295) |

| 附带注册名 | 本地预览入口与差异 |
|---|---|
| `boatrace_seastack_throwable_deploykit_placer` | 本地 `placer` 使用黄金浮标的 build 和 `placer` 动画。通用预览先跑原 `testfn`，通过后追加黄金浮标的水面测试。[预览测试](../../../raw/current/scripts/prefabs/boatrace_common.lua#L318-L350) [黄金测试](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L254-L266) |
| `boatrace_seastack_monkey_throwable_deploykit_placer` | 本地 `placer` 使用荆棘浮标的 build 和 `placer` 动画，未传自定义测试，保留通用 `testfn`。[荆棘参数](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L268-L295) [预览测试](../../../raw/current/scripts/prefabs/boatrace_common.lua#L318-L350) [调用顺序](../../../raw/current/scripts/components/placer.lua#L231-L236) |

四个主体的官方简中名取自同版 `STRINGS.NAMES`。预览是本地 `NOCLICK` 实体，给部署光标用，精确的两个预览名均未匹配到简中 `STRINGS.NAMES` 键。[译文](../../../raw/current/scripts/languages/chinese_s.po#L342385-L342402) [Prefab 默认名称来源](../../../raw/current/scripts/entityscript.lua#L840-L844) [预览对象](../../../raw/current/scripts/prefabutil.lua#L1-L19)

## 投掷目标与实际落点

1. **取得套装。** 黄金套装为 `TECH.DRAGONOFFERING_THREE`、`nounlock=true` 的供奉配方，花 2 个幸运金块。龙蝇神龛接纳木炭后装 `DRAGONSHRINE` 制作树。荆棘套装走下文选手生成路径。[配方](../../../raw/current/scripts/recipes.lua#L1114) [供奉与制作树挂载](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L15-L24) [供奉对象](../../../raw/current/scripts/prefabs/yotd_dragonshrine.lua#L42-L68) [制作等级](../../../raw/current/scripts/tuning.lua#L1364-L1367) [幸运金块译名](../../../raw/current/scripts/languages/chinese_s.po#L347615-L347617)
2. **选目标与发射。** 玩家常规候选和放置预览使用 `CanDeploy` 的 `WATER` 模式，检查瓦片有效、船体安全距离、部署净空与周围水格。`LESS` 对应间距参数 0.75，水面模式额外传入船与陆地各 0.2。黄金套装同时把 `IsOceanAtPoint(..., false)` 接到常规动作候选的 `CanTossInWorld` 和预览复核，拒绝视觉陆地覆盖和有平台的目标。主模拟执行 `DEPLOY` 时重新查通用 `CanDeploy`，把套装从库存掉出并 `Launch`。选手直接构造 `TOSS`，其执行函数检查库存和抛射组件，掉出后即发射。[玩家候选](../../../raw/current/scripts/componentactions.lua#L2088-L2110) [客户端部署参数](../../../raw/current/scripts/components/inventoryitem_replica.lua#L327-L346) [主模拟部署参数](../../../raw/current/scripts/components/deployable.lua#L104-L122) [间距](../../../raw/current/scripts/constants.lua#L2253-L2261) [水上地图检查](../../../raw/current/scripts/components/map.lua#L377-L400) [海面定义](../../../raw/current/scripts/components/map.lua#L105-L114) [部署执行](../../../raw/current/scripts/actions.lua#L1608-L1624) [直接投掷](../../../raw/current/scripts/actions.lua#L3954-L4000)
3. **飞行。** 发射速度配置为 20，重力为 −35。有抛射者时发射点沿朝向前移 0.25、高度加 1。组件会将抛射者所在平台的水平速度叠到抛射速度上。飞行套装播 `kit_throw`，带 `NOCLICK` 且不存档，碰撞掩码只留 `GROUND`。下行且高度不高于 0.05 时触发落地回调，读取当时的坐标。[发射配置](../../../raw/current/scripts/prefabs/boatrace_common.lua#L276-L282) [调值](../../../raw/current/scripts/tuning.lua#L8179-L8182) [起抛状态与偏移](../../../raw/current/scripts/prefabs/boatrace_common.lua#L164-L181) [抛射与平台速度](../../../raw/current/scripts/components/complexprojectile.lua#L134-L179) [命中回调](../../../raw/current/scripts/components/complexprojectile.lua#L191-L209)
4. **判定落点。** 无效瓦片先走 `SinkEntity`，两件原版套装都会被移除，绕过重生和专属失败回调。有效瓦片还要满足海面判定（海洋瓦片、无视觉陆地覆盖、无平台），半径 0.5 内无其他通过过滤且可见的实体，并通过有配置的额外测试。过滤项为 `DECOR`、`FX`、`INLIMBO`、`NOBLOCK` 和 `player`。黄金的额外测试与此处海面条件等价。[落地早退与条件](../../../raw/current/scripts/prefabs/boatrace_common.lua#L237-L251) [实体过滤](../../../raw/current/scripts/prefabs/boatrace_common.lua#L180-L181) [默认半径](../../../raw/current/scripts/prefabs/boatrace_common.lua#L209-L213) [搜索](../../../raw/current/scripts/simutil.lua#L31-L42) [沉没处理](../../../raw/current/scripts/ocean_util.lua#L210-L254)
5. **兑现结果。** 通过时在实际落点放 `splash_green` 和对应浮标，向浮标发 `onbuilt` 后执行可选的产物回调。有效瓦片上没通过时重生同名套装并设为已落地，黄金版留此重生件，荆棘版的失败回调立刻删它并在该处生成 `redpouch_yotd_unwrap`。共享回调最后移除原飞行件。[落地分支](../../../raw/current/scripts/prefabs/boatrace_common.lua#L253-L274) [荆棘回调](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L273-L294)

## 破坏、回收与存档

- 浮标建成时播放出水与循环待机动画。两种浮标初始均有 3 点锤击工作量。`combat` 进入未被拦截的命中回调时，用 `max(1, floor(damage / BOATRACE_SEASTACK_DAMAGE_TO_WORK))` 传给 `WorkedBy`。这里使用 `combat` 传入的 `damage`，标尺为 `wilson_attack`，与 `health` 吸收后的血量变化分开。浮标自身的 `on_collide` 回调只播音效。[建成与受击](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L34-L59) [工作量](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L146-L157) [荆棘接线](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L211-L248) [伤害回调顺序](../../../raw/current/scripts/components/combat.lua#L675-L720) [调值](../../../raw/current/scripts/tuning.lua#L8190-L8191)
- 工作量耗尽时先清物理半径覆盖，有 `lootdropper` 才结算掉落，然后在原位放 `balloon_pop_body` 并移除浮标。黄金掉一件黄金浮标套装，已有的工作进度由 `workable.savestate` 保存与恢复。荆棘不掉套装，浮标工厂直接取消持久化。[结束分支](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L19-L39) [黄金掉落与组件存档](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L134-L150) [荆棘工厂末段](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L227-L250) [工作组件的存读档](../../../raw/current/scripts/components/workable.lua#L106-L120)

## 竞渡猴投掷与退场

- 比赛需要影船补位且放置成功时，影船在船件生成任务中建立查理的选手（`boatrace_primemate`）。选手留在队伍船上并取得指示器后，若指示器的当前目标存在且与队伍目标不同，便进入目标更新分支。选手有库存组件时，此分支以默认 35% 概率生成荆棘浮标套装放入库存，同时设 `persists=false`、记自己为 `_spawner` 并监听自身移除以清空套装的引用。[影船加入](../../../raw/current/scripts/prefabs/boatrace_start.lua#L398-L431) [安排生成任务](../../../raw/current/scripts/prefabs/yotd_boats.lua#L603-L611) [影船生成选手](../../../raw/current/scripts/prefabs/yotd_boats.lua#L559-L575) [竞渡猴译名](../../../raw/current/scripts/languages/chinese_s.po#L342380-L342382) [选手条件与套装生成](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L64-L115) [生成概率](../../../raw/current/scripts/tuning.lua#L8188)
- 选手的库存中找到任一种浮标套装，且 `try_throw_buoy` 计时器不存在时，才会找投掷目标。行为树从可见、未死亡且非鬼魂的玩家中选最近者，距离须严格小于搜索半径（默认 17 个世界单位）。找到后，沿该玩家方向计算投掷点，启动 5 秒计时器并返回 `TOSS` 动作。库存中没有套装时，选手会尝试拾取本船平台上仍可持久化的套装。拾到的黄金浮标套装也可发射，并沿用黄金版的落地结果。选手的信标与航向更新见 [[reference/prefabs/boatrace-participants#查理的选手]]。[投掷与补充库存](../../../raw/current/scripts/brains/boatrace_primematebrain.lua#L10-L54) [搜索半径基础值](../../../raw/current/scripts/tuning.lua#L8174-L8182) [最近玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L80) [死亡与鬼魂判定](../../../raw/current/scripts/componentutil.lua#L7-L20)
- 荆棘浮标成功落成后复制飞行件的 `_spawner`。若引用仍在，浮标监听生成者的 `onremove`，届时自删并在原位生成 `redpouch_yotd_unwrap`。若引用已被清空，例如选手在飞行期间移除，则浮标在产物回调立即退场。`product_fn` 读取的是原套装记录的生成者，`onbuilt` 的 `builder` 由抛射者提供。[引用清理与套装生成](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L104-L113) [建成事件顺序](../../../raw/current/scripts/prefabs/boatrace_common.lua#L253-L261) [产物退场](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L273-L292) [实体移除事件](../../../raw/current/scripts/entityscript.lua#L1738-L1754)
- 竞赛结算向影船上的参赛信标推 `boatrace_finish`，影船监听信标事件并安排延迟清理。清理函数显式移除仍在船上且带 `monkey` 和 `racer` 标签的选手，进而触发其荆棘浮标的移除回调。黄金浮标无此生成者绑定，比赛流程见 [[reference/prefabs/boatrace-common#组织比赛计分与奖品]]。[结算发事件](../../../raw/current/scripts/prefabs/boatrace_start.lua#L140-L157) [影船监听](../../../raw/current/scripts/prefabs/boatrace_start.lua#L410-L425) [移除在船选手](../../../raw/current/scripts/prefabs/boatrace_start.lua#L332-L346)

## 关联机制导航

| 类型与对象 | 本族接入 | Wiki 与源码入口 |
|---|---|---|
| 组件 `waterphysics`、`boatphysics` | 两种浮标在分界前设置弹性 `1 + 0.5 = 1.5`，主模拟按物理唤醒和休眠启停 `boatphysics` 更新。碰撞脚本读取对方的弹性决定反推速度。 | [[reference/components/waterphysics#原版取值]]、[[reference/components/boatphysics#关键流程]]。[浮标物理](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L61-L101) [组件和接线](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L112-L123) [唤醒与休眠](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L160-L161) [调值](../../../raw/current/scripts/tuning.lua#L8190-L8191) [反推读取](../../../raw/current/scripts/components/boatphysics.lua#L116-L134) |
| 组件 `floater` | 两种浮标在分界前用 `MakeInventoryFloatable` 加中号漂浮外观，取消浮动摆幅，延迟调用落地处理。两种套装用同一 helper，参数为小号、纵向偏移 0.1、缩放 0.8。 | [[reference/components/floater#关键接口]]。[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1580) [浮标初始化](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L103-L115) [套装配置](../../../raw/current/scripts/prefabs/boatrace_common.lua#L207-L213) [包装调用](../../../raw/current/scripts/prefabutil.lua#L88-L94) |
| 组件 `combat`、`health`、`workable`、`lootdropper` | 两种浮标的主模拟受击换算工作量，生命上限与吸收均设为 1，火焰伤害倍率设为 0。锤击与受击共用工作回调，黄金浮标安装显式掉落表。 | [[reference/components/combat#伤害与事件顺序]]、[[reference/components/health#关键接口]]、[[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]。[黄金接线](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L121-L150) [荆棘接线](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L211-L234) |
| 组件 `inspectable`、`hauntable` | 浮标与套装主模拟均可检查。浮标使用 `MakeHauntableWork`，不推进工作，空回调返回 `false`。套装使用 `MakeHauntableLaunch`，它调用普通 `Launch` 辅助函数。 | [[reference/components/inspectable#关键接口]]、[[reference/components/hauntable#关键接口]]。[黄金挂载](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L134-L156) [荆棘挂载](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L227-L240) [套装作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) [浮标作祟回调](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) [套装挂载](../../../raw/current/scripts/prefabutil.lua#L125-L127) [作祟初始化](../../../raw/current/scripts/prefabutil.lua#L154-L167) |
| 组件 `inventoryitem`、`deployable`、`complexprojectile` | 套装主模拟库存、WATER 部署与真正的抛射链，`stack_size` 未传，包装工厂不加 `stackable`。 | [[reference/components/inventoryitem#关键接口]]、[[reference/components/deployable#关键接口]]、[[reference/components/complexprojectile#关键接口]]。[包装挂载](../../../raw/current/scripts/prefabutil.lua#L125-L152) [抛射接线与包装参数](../../../raw/current/scripts/prefabs/boatrace_common.lua#L276-L301) |
| 组件 `burnable`、`propagator`、`fuel` | 套装主模拟使用小型可燃和扩散 helper，燃料值取 `TUNING.MED_FUEL`。 | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[[reference/components/fuel#关键接口]]。[参数](../../../raw/current/scripts/prefabs/boatrace_common.lua#L207-L208) [可燃挂载](../../../raw/current/scripts/prefabutil.lua#L120-L123) [燃料挂载](../../../raw/current/scripts/prefabutil.lua#L154-L157) [可燃 helper](../../../raw/current/scripts/standardcomponents.lua#L166-L176) [扩散 helper](../../../raw/current/scripts/standardcomponents.lua#L202-L207) |
| 组件 `placer` 与库存 replica | 本地 `playercontroller` 按套装的 `_placer` 键生成预览并接标准部署 `testfn`。共用初始化按产物键触发部署辅助，两个浮标参数均未开启额外预览环。 | [[reference/components/placer#关键接口]]。[预览命名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369) [创建预览与测试](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2929) [本地组件](../../../raw/current/scripts/prefabutil.lua#L31-L43) [部署辅助](../../../raw/current/scripts/prefabs/boatrace_common.lua#L313-L350) |
| 标签 `ignorewalkableplatforms`、`noauradamage`、`nosteal` | 浮标在船平台的实体扫描中被过滤，也被默认光环目标过滤排除。荆棘套装在 `thief` 的默认可偷取测试中被排除。 | [浮标标签](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L98-L101) [平台扫描](../../../raw/current/scripts/components/walkableplatform.lua#L77-L94) [光环默认过滤](../../../raw/current/scripts/components/aura.lua#L1-L14) [荆棘套装标签](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L268-L273) [偷取默认测试](../../../raw/current/scripts/components/thief.lua#L11-L21) |
| 关联 Prefab 与动画 | `splash_green` 用于成功落水，`balloon_pop_body` 用于浮标打破，`redpouch_yotd_unwrap` 用于荆棘版失败和生成者清理。两个浮标共用 `boatrace_seastack` 动画 bank 和地图图标，各自换 build，库存与预览由同一变体参数选择 build。 | [[reference/prefabs/balloon_pop_body#关联机制导航]]、[[reference/prefabs/bundle_unwrap#关联机制导航]]。[成功溅水](../../../raw/current/scripts/prefabs/boatrace_common.lua#L253-L258) [爆裂](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L19-L32) [解包特效](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L274-L293) [动画资源声明](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L3-L14) [荆棘地图图标与 build](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L166-L203) |

## 常见陷阱与限制

- **选点与落点用不同门禁。** `DEPLOY` 的抛射分支在 `Launch` 后返回成功，此时还未建成。直接调用通用 `deployable:Deploy` 会走 `prefabutil.lua` 的默认 `ondeploy`，需要飞行和落点复核时应沿实际 `DEPLOY` 动作或 `TOSS` 入口验证。[动作分支](../../../raw/current/scripts/actions.lua#L1608-L1638) [通用组件调用](../../../raw/current/scripts/components/deployable.lua#L132-L146) [默认部署实现](../../../raw/current/scripts/prefabutil.lua#L67-L74) [落地实现](../../../raw/current/scripts/prefabs/boatrace_common.lua#L237-L274)
- **荆棘的临时状态分两处设。** 荆棘浮标本体的工厂设 `persists=false`。库存荆棘套装由选手生成后另设该字段，任何发射出手的套装也由共享抛射回调设为不存档。复用荆棘套装时要给原套装设置仍有效的生成者引用，并接同样的移除清理，才能在成功落地后保留浮标。[选手设置](../../../raw/current/scripts/prefabs/boatrace_primemate.lua#L104-L113) [发射设置](../../../raw/current/scripts/prefabs/boatrace_common.lua#L164-L177) [工厂与产物回调](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L244-L250) [监听及即时清理](../../../raw/current/scripts/prefabs/boatrace_seastack.lua#L274-L287)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。浮标的 Work 回调返回假，不推进工作。套装仍走普通抛飞回调。仅静态核对，未实机测试。
- 源码审阅基于 Steam build 26474873，覆盖四个原候选、两个本地预览及其名称来源，核对了供奉、碰撞与破坏、两路投掷的实际落点、选手接入和清理时序。
- 未覆盖引擎层碰撞实测、动画资源内容、网络延迟下的预览表现，以及选手离船等额外竞赛分支。
- 游戏未运行。

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]
