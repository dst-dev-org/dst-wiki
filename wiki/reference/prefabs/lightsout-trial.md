---
title: "熄灯试炼（lightsout_trial）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "宝库灯阵的主模拟宿主。切换正常火炬会联动横竖相邻格，九灯全亮时补齐三向石柱桥，失解时撤桥。离房后再次进入，按保存的灯态恢复并重算桥。"
aliases: ["lightsout_trial", "熄灯试炼", "圣殿点灯试炼", "宝库灯阵怎么联动", "宝库灯阵怎么架桥", "宝库灯阵暗影之手"]
tags: [prefab, mechanism, lifecycle, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lightsout_trial.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "components/virtualroomset.lua", "components/vaulttorchgrid.lua", "components/machine.lua", "components/abysspillargroup.lua", "entityscript.lua", "prefabs/vault_torch.lua", "prefabs/abysspillar.lua", "prefabs/shadowhand.lua", "componentactions.lua", "actions.lua", "componentutil.lua", "components/wisecracker.lua", "gamelogic.lua", "mainfunctions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熄灯试炼（lightsout_trial）

## 快速判断

- `lightsout_trial` 是宝库 `puzzle2` 的灯阵宿主。初次布置生成 3×3 谜之火焰，其中一盏锁定点亮，另一盏损坏。正常开关联动横竖相邻格，解题目标是九盏全亮。[布置](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L277-L298) [选题](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L14-L82) [开关和完成门槛](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L483-L506)
- 南侧自带通路。全亮时宿主补齐北、东、西三向的深渊石柱，灯阵失解时撤柱，之后还能重新解题。暗影之手是损坏灯亮起后可能出现的干预。[房间地面](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L277-L285) [三向柱位](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L84-L97) [补桥与撤桥](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L342-L373) [暗影之手](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L242-L273)

## 注册与构造

| 注册名 | 工厂与运行端 | 职责 |
|---|---|---|
| `lightsout_trial` | 文件末尾以 `fn` 注册，只建立 Transform，带 `FX`／`NOCLICK` 标签，未添加 Network。原版由主模拟的宝库中心虚室布置生成 | 网格 `vaulttorchgrid` 生成和保存各盏火炬。柱群 `abysspillargroup` 追踪出柱点和实体。宿主负责灯态联动、暗影之手及柱群刷新接线。[工厂](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L474-L543) [主模拟房间表](../../../raw/current/scripts/prefabs/vault_markers.lua#L270-L299) |

## 入场与首次布置

宝库中心标记将房间表交给 `virtualroomset`。没有房间记录时，`puzzle2.CreateRoomEntities` 先布路标和提示用月符石，再在房间原点造宿主并调用 `SetupPuzzle`。南侧保留陆路，路标连接 `playbill1`。房间表的北、东、西逻辑方向分别连 `fountain1`、`lore1`、`lore2`，三侧路标使用洗牌后的布置方向。灯阵桥让玩家靠近这些路标，供电和传送仍走[[reference/prefabs/vault-teleporter#供电门禁|圣殿路标]]的规则。[房间表](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) [首次布置](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1167) [地面与提示](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L277-L298) [房间连接](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1344-L1357) [路标布置方向](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L161-L188)

`SetupPuzzle` 在 `busytoggling` 下以间距 6 建 3×3 网格。原版先从六种锁灯／坏灯配对随机取一对，再对两灯坐标共享一次横翻和一次旋转抽样，最后分别调用 `MakeStuckOn` 与 `MakeBroken`。每盏灯入网格时绑定 `machineturnedon` 和 `machineturnedoff`。首次布置只登记六个出柱点，北、东、西各两点。[监听与选题](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L9-L97) [网格实际造灯](../../../raw/current/scripts/components/vaulttorchgrid.lua#L45-L67)

## 首次开关与灯阵进度

1. **玩家开关。** 右键候选读取火炬启用与冷却等标签，再给出 `TURNON` 或 `TURNOFF`。动作调用 `machine` 写亮灭并发事件。锁亮火炬可尝试开关，其自身回调把状态恢复成亮。损坏火炬禁用普通玩家开关候选，仍接受相邻灯直接调用切换。[动作候选](../../../raw/current/scripts/componentactions.lua#L535-L552) [动作执行](../../../raw/current/scripts/actions.lua#L3286-L3305) [组件事件](../../../raw/current/scripts/components/machine.lua#L86-L115) [锁亮恢复与损坏态](../../../raw/current/scripts/prefabs/vault_torch.lua#L160-L198) [损坏态配置](../../../raw/current/scripts/prefabs/vault_torch.lua#L221-L233)
2. **联动。** 普通灯事件的宿主回调在 `busytoggling` 下对横竖相邻灯调用 `ToggleOnOff`。锁亮灯收到切换后由本体恢复亮态，其开关事件被宿主的锁定分支过滤。联动期间的嵌套事件也由宿主拦下。火炬本体三态与显隐动画见 [[reference/prefabs/vault-fixtures-and-socket#谜之火焰|谜之火焰]]。[相邻位置](../../../raw/current/scripts/components/vaulttorchgrid.lua#L86-L110) [单灯切换](../../../raw/current/scripts/prefabs/vault_torch.lua#L249-L265) [锁亮恢复](../../../raw/current/scripts/prefabs/vault_torch.lua#L160-L198) [宿主事件分支](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L483-L507)
3. **解题。** 本次操作的正常灯转亮时，宿主先置 `solved`，遍历中见到一盏未亮就撤回。正常灯转灭时直接失解。损坏灯的非联动事件会标记 `helped`，该事件若是关灯也会令试炼失解并刷新柱群。[逐灯判定](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L377-L382) [事件处理顺序](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L483-L507)

### 损坏火炬与暗影之手

相邻切换使损坏灯亮起时，若宿主清醒、未记 `helped` 且暂无活动手，会等 1.5 至不足 2 秒检查玩家是否在附近。触发范围和方向按宿主原点逐轴取差，要求两轴绝对距离都小于 12，且玩家活着、可见。附近没人则每 3 秒重试。出现合格玩家时，变化中的灯态仍要满足损坏灯为亮，宿主才找生成点并创建暗影之手。[相邻坏灯与初始排程](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L304-L315) [玩家筛查与重试](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L221-L227) [复核灯与生成](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L242-L302)

手把该灯设为目标并覆盖为 `ACTIONS.TURNOFF`，接近并执行缓冲动作后实际关灯。它从生成时记录的附近玩家中逐个复核，向仍在附近的人发 `see_lightsout_shadowhand`，`wisecracker` 据此播放带间隔的台词。手被移除时，在宿主清醒且未记 `helped` 的情况下，安排 6 至不足 8 秒后再检查；宿主休眠会取消等待并移除手，醒来可能重新安排。全亮后 `ValidateHandHelp` 设置 `helped`、撤任务并驱散现有手。[目标及通知](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L229-L273) [手执行缓冲动作](../../../raw/current/scripts/prefabs/shadowhand.lua#L50-L102) [台词消费者](../../../raw/current/scripts/components/wisecracker.lua#L443-L450) [移除后的等待](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L518-L524) [休眠、唤醒与完成时清理](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L384-L439)

## 架桥、撤桥与离房

全亮经 `RefreshPillars` 从柱群的空位列表逐个补柱。原版调用 `RespawnAllPillars` 时省略 `instant`，先尝试造出成形特效；特效若一开始就休眠则被移除，直接造实体柱。特效成形完成后把追踪转给实体柱。实际柱入组后调用 `MakeNonCollapsible`，作为窄桥落脚点。柱身碰撞、寻路和坍塌详见 [[reference/prefabs/abysspillar-trial#深渊石柱|深渊石柱]]。[原版刷新和出柱](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L319-L367) [空位列表](../../../raw/current/scripts/components/abysspillargroup.lua#L75-L89) [实际柱接替](../../../raw/current/scripts/prefabs/abysspillar.lua#L749-L775) [固定柱接口](../../../raw/current/scripts/prefabs/abysspillar.lua#L419-L430)

失解时宿主给已具有 `walkableplatform` 的实体柱安排 0 至不足 0.3 秒后坍塌。若坍塌任务到期前复解，刷新只取消宿主自己的 `refreshpillarstask`，并补柱群中已登记的空位。此前排在柱实体上的 `CollapsePillar` 仍可到期执行。等实体柱实际移除，柱群才把坐标归还空位列表，此时若仍已解，宿主会排零延时刷新补缺。[坍塌与刷新各自的任务](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L342-L358) [补位与撤柱调度](../../../raw/current/scripts/components/abysspillargroup.lua#L86-L98) [柱显式坍塌](../../../raw/current/scripts/prefabs/abysspillar.lua#L419-L421) [实体移除](../../../raw/current/scripts/prefabs/abysspillar.lua#L307-L310) [空位回收](../../../raw/current/scripts/components/abysspillargroup.lua#L26-L32) [移除后再刷新](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L369-L373)

成形特效会继续成形。它把追踪转给实体柱后，若试炼仍失解，入组回调会另排零延时刷新撤柱。过桥后继续走对应路标，或经南边通路回 `playbill1`。[成形后交接](../../../raw/current/scripts/prefabs/abysspillar.lua#L763-L775) [实体柱过滤](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L342-L346) [入组再检查](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L360-L367) [路标连线](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1344-L1357)

## 离房与读档恢复

- 虚室切换保存符合条件的房内实体。有房间记录时，从实体存档恢复宿主，沿用存档题目。只有无记录分支才重新跑房间的 `SetupPuzzle`。这两条路径共用[[reference/prefabs/vault-layout-and-passage#虚室的首次布置复进与读档|宝库虚室的布置和复进流程]]。网格最初创建的九盏火炬标为 `persists = false`，由宿主网格组件保存行列、间距及每盏的亮灭／锁定／损坏位；活动暗影之手也不单独持久化。[切房](../../../raw/current/scripts/components/virtualroomset.lua#L669-L713) [筛选并保存](../../../raw/current/scripts/components/virtualroomset.lua#L1045-L1077) [两种加载路径](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1195) [网格生成](../../../raw/current/scripts/components/vaulttorchgrid.lua#L45-L67) [网格型态与保存](../../../raw/current/scripts/components/vaulttorchgrid.lua#L132-L136) [按位复建](../../../raw/current/scripts/components/vaulttorchgrid.lua#L166-L231) [手的不持久化](../../../raw/current/scripts/prefabs/shadowhand.lua#L327-L328)
- 宿主只额外保存 `helped`。`OnPreLoad` 在恢复组件前锁住联动并暂时清掉柱群增删回调。火炬网格按状态位恢复后，主体 `OnLoad` 恢复监听接线，重算 `solved`，需要时重排损坏灯干预，并排零延时刷新柱群。柱群另存空位和在册 GUID，post-pass 恢复引用，保存中的成形特效也有自己的实际柱恢复路径。[组件加载与宿主时序](../../../raw/current/scripts/entityscript.lua#L1987-L2021) [宿主存读和重算](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L411-L472) [柱群记录及回接](../../../raw/current/scripts/components/abysspillargroup.lua#L118-L145) [成形特效读档](../../../raw/current/scripts/prefabs/abysspillar.lua#L778-L802)
- 房间复进和世界读档都对 `newents` 用 `pairs` 执行 post-pass，成形中的持久化特效可能先于试炼宿主回接。若特效先执行，它会尝试停止自身追踪、登记新造的实体柱，再移除自己。柱群此时尚未登记旧特效，`StopTrackingPillar` 无项可移除。随后柱群从 `newents` 按 GUID 回接，查到旧记录就登记，可能把已经移除的特效也纳入追踪。实际读档顺序与桥面表现待实测。[可保存的成形状态](../../../raw/current/scripts/prefabs/abysspillar.lua#L702-L732) [房间回接](../../../raw/current/scripts/components/virtualroomset.lua#L1183-L1195) [世界回接](../../../raw/current/scripts/gamelogic.lua#L613-L629) [存档引用表](../../../raw/current/scripts/mainfunctions.lua#L485-L492) [特效换柱](../../../raw/current/scripts/prefabs/abysspillar.lua#L785-L802) [移除及退场](../../../raw/current/scripts/entityscript.lua#L1747-L1754) [退场实体](../../../raw/current/scripts/entityscript.lua#L1800-L1809) [柱群追踪的条件](../../../raw/current/scripts/components/abysspillargroup.lua#L51-L73) [按 GUID 回接](../../../raw/current/scripts/components/abysspillargroup.lua#L136-L145)

## 关联机制导航

| 对象 | 宿主接线 | 继续查看 |
|---|---|---|
| `vaulttorchgrid` 与火炬 `machine` | 宿主在入网格时监听每盏灯的两种开关事件，读取实际亮灭判定，通过网格组件遍历横竖邻格 | [[reference/components/vaulttorchgrid#关键接口|网格组件]] · [[reference/components/machine#关键接口|火炬开关]] · [[reference/prefabs/vault-fixtures-and-socket#谜之火焰|谜之火焰]] |
| `abysspillargroup` | 宿主配置生成、显式坍塌、入组与移除回调。组件维护空位和追踪引用 | [安装回调](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L512-L516) · [[reference/components/abysspillargroup#关键接口|柱群]] · [[reference/prefabs/abysspillar-trial#深渊石柱|深渊石柱]] |
| `shadowhand` | 损坏灯亮起时按条件生成并令手使用关机动作，独自处理追火和退场 | [实际生成](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L242-L273) · [[reference/prefabs/shadow-hands-and-tentacle#追火赶走与熄灯|暗影之手]] |

## 常见陷阱与限制

- 直接在房间外复用时，暗影之手评分依赖虚室玩家集合。取不到该集合时，帮助回调的邻近判定和 `GetNearestPlayerDistSq` 都回退到 `AllPlayers`，后者用实际遍历到的玩家 `v.Transform` 取位置。评分传入候选点的局部坐标，生成时才叠加试炼原点，复用时须核对坐标系。[虚室集合查询](../../../raw/current/scripts/componentutil.lua#L2443-L2453) [距离与评分](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L168-L217) [实际世界坐标](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L242-L250) [附近玩家回退](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L275-L302)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。熄灯试炼缺少虚室玩家集合时按全体玩家实例取位置，评分仍接收候选点局部坐标。仅静态核对，未实机测试。
- 2026-11-28，Steam build 26797476。核验房间布置、工厂、开关联动、暗影之手触发与清理、柱群刷新、离房与存读档。简中译名表精确查找 `STRINGS.NAMES.LIGHTSOUT_TRIAL` 无记录，「熄灯试炼」为描述名。阵内火炬实显「谜之火焰」。[火炬译文](../../../raw/current/scripts/languages/chinese_s.po#L354125-L354127)
- 待核验不同题型的最短解、原版交互能否在坍塌任务到期前再次解开灯阵、坏灯开关与过桥同刻发生的表现，以及暗影之手在非原版虚室条件下的实测。未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
