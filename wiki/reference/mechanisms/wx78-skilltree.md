---
title: "WX-78 技能树"
created: "2026-12-01"
updated: "2026-12-20"
type: mechanism
summary: "按电路、底盘、无人机和亲和查 WX-78 技能门槛及实际消费者，涵盖撤槽、普通死亡有效满电且有空位时尝试备份、三级寄居械在底盘作祟复活回调中补满生命，以及地图换身。"
aliases: ["skilltree_wx78", "WX-78 技能树", "改装权", "瓦特提升", "差一错误", "WX-78 冷备", "WX-78 寄居械", "WX-78 温备", "WX-78 远程传输", "WX-78 信号放大器", "月能载体", "暗影仆从"]
tags: [mechanism, energy, data]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/skilltree_defs.lua", "prefabs/skilltree_wx78.lua", "components/skilltreeupdater.lua", "skilltreedata.lua", "prefabs/wx78.lua", "prefabs/wx78_backupbody.lua", "prefabs/wx78_possessedbody.lua", "prefabs/wx78_classified.lua", "prefabs/wx78_common.lua", "prefabs/player_common_extensions.lua", "prefabs/wx78_modules.lua", "prefabs/wx78_scanner.lua", "prefabs/wx78_drone_scout.lua", "prefabs/wx78_drone_delivery.lua", "prefabs/wx78_drone_zap.lua", "prefabs/wx78_shadowdrone_debuffer.lua", "components/upgrademoduleowner.lua", "components/activatable.lua", "components/builder.lua", "components/playercontroller.lua", "components/socket_shadow_harvester.lua", "widgets/upgrademodulesdisplay_inspecting.lua", "widgets/redux/skilltreebuilder.lua", "networkclientrpc.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwx78_common.lua", "wx78_moduledefs.lua", "actions.lua", "simutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# WX-78 技能树

## 快速判断

- 技能表提供电路（`circuitry`）、底盘（`chassis`）、无人机（`drones`）和亲和（`allegiance`）四组。`BuildAllData` 按 `wx78` 加载 `skilltree_wx78`，登记节点和面板顺序。界面按分组名的大写键取简中面板标题。角色属性和电路通电、提取的基本链见 [[reference/prefabs/wx78|WX-78 本体]]。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L296-L310) [分组](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L36-L48) [界面取名](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L522-L526) [面板简中](../../../raw/current/scripts/languages/chinese_s.po#L369310-L369327) [亲和简中](../../../raw/current/scripts/languages/chinese_s.po#L369275-L369277)
- 查前置条件用 `root`、`connects`、`locks`。普通入边生成 `must_have_one_of`，校验时任一前驱成立即可。技能回调及 `onactivateskill_server`／`ondeactivateskill_server` 事件由更新组件触发；模块、配方、动作还可各自读取已激活技能，在实际使用时检查宿主状态。[入边与锁登记](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L85) [前置校验](../../../raw/current/scripts/skilltreedata.lua#L392-L443) [激活事件](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L83) [撤销事件](../../../raw/current/scripts/components/skilltreeupdater.lua#L120-L129)

## 关键接口

### 电路

多个模块用 `Circuit_SetUpSkillCb` 在通电时读取技能，并监听玩家或随从领队的技能变更事件。该辅助函数还随领队变更重绑监听；模块停用时 `Circuit_DestroySkillCb` 撤销已登记的效果并移除监听。要改数值、触发或清理，按具体模块追到该模块的回调；模块注册和扫描配方映射见 [[reference/prefabs/wx78-modules|电路模块]]。[安装监听](../../../raw/current/scripts/wx78_moduledefs.lua#L54-L126) [撤销监听](../../../raw/current/scripts/wx78_moduledefs.lua#L129-L145)

| 节点 | 实际作用与执行条件 |
|---|---|
| 改装权 `wx78_circuitry_betterunplug` | 独立根节点。放宽本体提取末位限制，模块剩余使用次数的消耗由 1 变为 0.5。按 Net ID 显示的原版检视界面会把索引推进到同一连续同类段的末件；远端 RPC 校验本体节点。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L103-L114) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372610-L372612) [UI 索引改写](../../../raw/current/scripts/widgets/upgrademodulesdisplay_inspecting.lua#L1276-L1297) [RPC](../../../raw/current/scripts/networkclientrpc.lua#L1356-L1373) [耐久](../../../raw/current/scripts/prefabs/wx78_modules.lua#L10-L20) [技能常量](../../../raw/current/scripts/tuning.lua#L7487-L7492) |
| 瓦特提升 `wx78_circuitry_bettercharge` | 独立根节点。回充间隔除以 2.5，即基础 90 秒变 36 秒。正常激活／撤销会按同一倍率缩短／还原正在运行的剩余时间，读档回调跳过这一调整。卸下已通电模块时，占槽电费减 1，最低仍扣 1 格。[节点与计时回调](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L116-L145) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372600-L372602) [周期读取](../../../raw/current/scripts/prefabs/wx78.lua#L129-L135) [基础间隔](../../../raw/current/scripts/tuning.lua#L6602-L6607) [每段秒数](../../../raw/current/scripts/tuning.lua#L19-L20) [提取扣电](../../../raw/current/scripts/prefabs/wx78.lua#L408-L420) [倍率及节省量](../../../raw/current/scripts/tuning.lua#L7487-L7492) |
| `wx78_circuitry_alphabuffs_1…2` | `maxhunger*` 的燃耗修正取已激活最高档；`maxsanity*` 在相应节点下改变负理智光环与正装备理智收益。第二档由通电的生命电路叠加所受伤害修正，并让蜂类电路登记被动护盾充能源。[生命电路](../../../raw/current/scripts/wx78_moduledefs.lua#L152-L207) [理智电路](../../../raw/current/scripts/wx78_moduledefs.lua#L224-L269) [饥饿电路](../../../raw/current/scripts/wx78_moduledefs.lua#L834-L870) [蜂类电路](../../../raw/current/scripts/wx78_moduledefs.lua#L1092-L1133) |
| `wx78_circuitry_betabuffs_1…2` | 第一档由通电的 `heat`／`cold` 改冻结耐受或火焰伤害，也让 `music` 改用领队点名照料，让 `radar` 刷新扫描仪和无人机的距离。第二档以通电加速电路缓和移速惩罚，使 `taser` 接入电击积蓄，并让通电的 `light` 接入照明光柱。[热电路](../../../raw/current/scripts/wx78_moduledefs.lua#L439-L488) [冷电路](../../../raw/current/scripts/wx78_moduledefs.lua#L583-L606) [音乐照料](../../../raw/current/scripts/wx78_moduledefs.lua#L980-L1006) [雷达刷新](../../../raw/current/scripts/wx78_moduledefs.lua#L1242-L1257) [抵消移速惩罚](../../../raw/current/scripts/prefabs/wx78_common.lua#L1146-L1157) [电击积蓄](../../../raw/current/scripts/wx78_moduledefs.lua#L690-L728) [照明光柱](../../../raw/current/scripts/wx78_moduledefs.lua#L793-L820) |
| `wx78_circuitry_gammabuffs_1…2` | 第一档由 `digestion` 开启处理一般腐坏食物的额外标志，由 `chess` 加 `chessbff`，尖啸状态也省去默认的随机持续上限。第二档让旋转状态选用快循环，并使正在主动防御时的对应击退分支进入 `wx_shield_hit`。[食物处理](../../../raw/current/scripts/wx78_moduledefs.lua#L1463-L1480) [发条友好标签](../../../raw/current/scripts/wx78_moduledefs.lua#L1600-L1616) [尖啸状态](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L1015-L1030) [旋转循环](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L285-L298) [防御受击分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2013-L2018) |
| 差一错误 `wx78_circuitry_slot_1` | 任一颜色二级可作为直接前驱。激活把角色上限从 6 改为 7，再刷新已关联的 `wx78_backupbody` 与 `wx78_possessedbody`。撤销恢复各条 6 槽，`SetMaxCharge` 按各条安装顺序移除超限模块并走单件弹出链。`SetMaxCharge` 本身只写容量与处理超限模块。撤槽时，若没有触发扣电，原来 7 格的实际电量仍可能暂留到下一次电量写入。[三条连线](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L164-L231) [扩槽与撤槽](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L233-L254) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372630-L372632) [常量](../../../raw/current/scripts/tuning.lua#L9443-L9444) [超额弹出](../../../raw/current/scripts/components/upgrademoduleowner.lua#L296-L346) [备份底盘容量](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L112-L116) [附身底盘容量](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L30-L35) |

### 底盘

- **冷备与远程传输。** `wx78_extrabody_1…3` 各计一个备份底盘名额。一级冷备开放配方，配方显示和制造名额按上限减去已追踪底盘计算，最低为 0；取消冷备节点按 `wx78_maxbody` 数量解除超额底盘的所有者链接。前置路径为一级冷备 → 一级寄居械 → 二级冷备 → 三级冷备 → 远程传输。换身的地图动作另行验证目标，见下节。[节点与标签](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L260-L289) [后续连线](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L308-L346) [名称](../../../raw/current/scripts/languages/chinese_s.po#L372660-L372682) [远程传输名称](../../../raw/current/scripts/languages/chinese_s.po#L372755-L372757) [制造配方](../../../raw/current/scripts/recipes.lua#L784) [名额计算](../../../raw/current/scripts/prefabs/wx78_classified.lua#L107-L127) [主模拟制造拦截](../../../raw/current/scripts/components/builder.lua#L926-L928) [撤销回调](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L89-L94) [解除超额链接](../../../raw/current/scripts/prefabs/wx78_classified.lua#L64-L84)
- **温备。** `wx78_bodycircuits` 从一级寄居械分出。回调遍历玩家已关联的备份底盘，在其方法存在时直接激活或停用已装的 BETA 模块。普通备份底盘关闭自动激活；换身交换模块后再按操作者技能刷新 BETA 状态。附身底盘与备份底盘临时开箱的形态流程见 [[reference/prefabs/runtime-wx-bodies|备份与附身底盘]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L347-L364) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372620-L372622) [手动激活／停用](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L90-L110) [交换后刷新](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L487-L502) [备份自动激活设置](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L957-L964)

### 无人机

| 路线 | 实际入口与条件 |
|---|---|
| 野外勘测 `wx78_scoutdrone_1` | 开放测绘无人机配方和地图选择动作。制作还要求名额有空且起点可飞行；配置上限 2 架。角色撤销节点或初始化后发现没有该技能，会释放已追踪的无人机。无人机的移动与寿命见 [[reference/prefabs/wx78-scout-and-shadow-drones|测绘与暗影无人机]]。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L368-L380) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372765-L372767) [配方](../../../raw/current/scripts/recipes.lua#L785) [名额](../../../raw/current/scripts/prefabs/wx78_classified.lua#L129-L135) [常量](../../../raw/current/scripts/tuning.lua#L7545-L7548) [地图动作](../../../raw/current/scripts/prefabs/wx78.lua#L623-L635) [释放](../../../raw/current/scripts/prefabs/wx78.lua#L572-L584) |
| 信号放大器 `wx78_extradronerange` | 独立根节点。扫描仪将该信号折算为 3 份雷达加成，测绘无人机在基础 200 上加 300。两者各自检查其所有者的 BETA 一级技能，再计入实际雷达。放电无人机把范围基值由 15 换成 30。操作者或其领队还需激活 BETA 一级，才会按操作者机体当前电量覆盖的雷达数量加成，每件加 5，最终上限 40。已学信号放大器且 BETA 一级未激活时，放电范围为 30。暗影收割与减益无人机各自读取该节点，通过搜物或扫描范围生效。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L381-L394) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372690-L372692) [扫描仪换算](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L34-L48) [扫描仪读取](../../../raw/current/scripts/prefabs/wx78_scanner.lua#L184-L199) [测绘范围](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L336-L351) [放电范围](../../../raw/current/scripts/prefabs/wx78_common.lua#L1024-L1043) [雷达计数](../../../raw/current/scripts/components/upgrademoduleowner.lua#L114-L131) [暗影收割](../../../raw/current/scripts/components/socket_shadow_harvester.lua#L99-L116) [暗影减益](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L150-L164) [配置](../../../raw/current/scripts/tuning.lua#L7545-L7566) |
| `wx78_deliverydrone_1…2` | 一级运输开放小型运输无人机，二级运输换用大型配方，小型配方以 `no_builder_skill` 排除已点二级的角色。库存套件与放置检查见 [[reference/prefabs/wx78-delivery-drone|运输无人机]]。[连线](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L395-L414) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372640-L372652) [配方门槛](../../../raw/current/scripts/recipes.lua#L786-L787) [制造查询](../../../raw/current/scripts/components/builder.lua#L869-L886) [两种套件](../../../raw/current/scripts/prefabs/wx78_drone_delivery.lua#L649-L671) |
| `wx78_zapdrone_1…2` | 一级遥控机械爱好者给玩家 `drone_zap_user`，并刷新已关联附身底盘的该标签；配方也要求一级。二级由遥控器在 `ms_drone_zap_fired` 时读取操作者或其领队的技能，每次开火从扣 2 次耐久改为扣 1 次。部署核验仍要求当前位置允许飞行。[节点与标签](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L415-L449) [译名](../../../raw/current/scripts/languages/chinese_s.po#L372780-L372792) [附身底盘刷新](../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L37-L43) [遥控器配方](../../../raw/current/scripts/recipes.lua#L788) [开火与耐久](../../../raw/current/scripts/prefabs/wx78_drone_zap.lua#L259-L283) [消耗常量](../../../raw/current/scripts/tuning.lua#L7564-L7568) |

### 亲和

月能载体 `wx78_allegiance_lunar` 与暗影仆从 `wx78_allegiance_shadow` 的锁先要求至少一个 `wx78_maxbody`，再排除另一方的亲和标签。通过这两步以后，只读请求返回 `"question"`；实际开锁分别读取 `celestialchampion_killed` 或 `fuelweaver_killed` 为 `"1"`。双方激活时各自登记玩家阵营标签、对同阵营来源的 `damagetyperesist` 和对另一阵营目标的 `damagetypebonus`，撤销时按同一来源清除。月能载体开启已关联备份底盘的 `GESTALTTRAPPER` 插槽并给捕获装置配方，撤销还会让带 `possessedbody` 且实现 `DoSanityDeath` 的随从执行该方法。暗影仆从开启本体及已关联备份底盘的 `SHADOW` 插槽，暗影无人机配方另查制造者标签和 `petleash` 名额。[月亮锁及回调](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L454-L521) [暗影锁及回调](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L525-L586) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L372540-L372552) [配方条件](../../../raw/current/scripts/recipes.lua#L789-L791)

## 关键流程

### 死亡、作祟与换身

| 入口 | 生效顺序与边界 |
|---|---|
| 一级寄居械 `wx78_ghostrevive_1` | 备份底盘 `OnHaunt` 先用 `CanActivate` 检查机器人及底盘归属，无主时还要能认领。角色点了该节点才登记复活与移除监听并返回成功。收到角色的 `ms_respawnedfromghost` 时先撤监听，再确认底盘仍可激活，清零底盘电量、执行激活并移除底盘。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L276-L299) [归属门禁](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L221-L245) [作祟与复活监听](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L760-L795) [激活组件分派](../../../raw/current/scripts/components/activatable.lua#L48-L69) |
| 二级寄居械 `wx78_ghostrevive_2` | 公共死亡入口在未走可复活尸体分支且 `IsChargeMaxed()` 成立时置备份标记，判的是有效电量。死亡状态实际尝试生成时还要有空闲底盘名额。无空位会执行常规清电与弹出，死亡状态也回退普通掉物。通过名额检查后先将新底盘和玩家的实际电量都设为 0，再验证并执行换身；这两次清电早于可能返回失败的激活检查。成功时底盘先移出场景，死亡产物入口再把它放回场景。角色仍走死亡状态，是否变鬼由公共流程决定。[公共死亡标记](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L192-L221) [有效电量](../../../raw/current/scripts/components/upgrademoduleowner.lua#L349-L363) [生成门禁、清电与暂存](../../../raw/current/scripts/prefabs/wx78.lua#L589-L619) [死亡状态与失败路径](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3748-L3762) [变鬼分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3915-L3934) [底盘进场](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L104-L114) |
| 三级寄居械 `wx78_ghostrevive_3` | 仅在底盘记录的作祟复活回调通过第二次 `CanActivate` 检查、清电并调用底盘激活后，额外调用 `health:SetPercent(1)`。普通复活入口未登记该底盘回调时走角色原有复活链。[节点](../../../raw/current/scripts/prefabs/skilltree_wx78.lua#L289-L306) [底盘复活结算](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L767-L794) [角色复活回调](../../../raw/current/scripts/prefabs/wx78.lua#L336-L348) |
| 远程传输 `wx78_remotebodyswap` | 地图查询内建右键动作时向 `GetPointSpecialActions(position, nil, true)` 传入空的使用物品参数。角色学到该节点可提供 `SWAPBODIES_MAP`，手槽持有装备时也可提供。动作先查技能及地图点击点，再从通过归属和可见性检查的图标中选与点击点平面距离严格小于 20 的最近者。瓦格斯塔夫竞技场屏障升起时，操作者和目标必须位于同侧。执行时再检查实际底盘存在且有效，随后走底盘激活门禁与交换回调。[地图右键查询](../../../raw/current/scripts/components/playercontroller.lua#L5233-L5245) [动作提供](../../../raw/current/scripts/prefabs/wx78.lua#L623-L635) [图标筛选与平面距离](../../../raw/current/scripts/simutil.lua#L896-L941) [半径](../../../raw/current/scripts/tuning.lua#L7542-L7544) [地图判定与执行](../../../raw/current/scripts/actions.lua#L6902-L6953) [实体交换细节](../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L487-L518) |

寄居械三级名称分别为「一级寄居械」「二级寄居械」「三级寄居械」。配方建造、角色与底盘如何交换电路和当前三维，以及月亮附身后的退回，由 [[reference/prefabs/runtime-wx-bodies|备份与附身底盘]] 展开。[同版译名](../../../raw/current/scripts/languages/chinese_s.po#L372720-L372742)

## 验证记录

依据 Steam build `26797476` 静态核对四组技能定义、选中的模块与无人机消费者、底盘名额、死亡备份／作祟复活和地图换身门禁。
未覆盖全部模块组合、所有配方的逐项校验、跨分片行为及重复登录时的客户端预测细节。
未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制]]。
