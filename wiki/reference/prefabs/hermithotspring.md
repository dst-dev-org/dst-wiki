---
title: "珍珠的温泉（hermithotspring）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "满好感且装饰计分启用后，分数达到 60 可解锁温泉工地。完工后在珍珠装饰区蓄水，投沐浴球才开泡澡，玩家和珍珠通过各自的状态图进入。"
aliases: ["hermithotspring", "hermithotspring_constr", "hermithotspring_constr_placer", "珍珠的温泉", "温泉工地", "干涸的温泉", "珍珠温泉解锁", "温泉蓄水", "温泉沐浴球", "温泉回血回理智", "hermithotspring_yule", "hermithotspring_constr_yule", "珍珠温泉泡澡"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermithotspring.lua", "languages/chinese_s.po", "prefabs/hermithouse.lua", "recipes.lua", "components/constructionsite.lua", "standardcomponents.lua", "components/pearldecorationscore.lua", "components/watersource.lua", "components/bathbombable.lua", "components/bathingpool.lua", "components/health.lua", "components/sanity.lua", "components/lootdropper.lua", "prefabs/staff_common.lua", "prefabs/hermitcrab.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "componentactions.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 珍珠的温泉（hermithotspring）

## 快速判断

- 建好四级房后，珍珠好感满级且装饰计分启用时，装饰分到 60 分可从珍珠商店解锁温泉工地，已解锁时跌破 50 分才收回。配方先放工地，再交材料完成温泉，位置还要通过装饰区测试。详见 [[reference/prefabs/hermithouse#装饰区与解锁|隐士之家解锁分档]]。[解锁](../../../raw/current/scripts/prefabs/hermithouse.lua#L18-L24)、[启用条件](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L265)、[放置配方](../../../raw/current/scripts/recipes.lua#L954-L976)
- 完工的温泉在有效装饰区可蓄水，区外会排空。普通蓄水时可以取水和取暖，投入 [[reference/prefabs/bathbomb|沐浴球]] 激活后才可执行泡澡。入池结算跟随占用者状态，可回血并改变理智速率。[区域响应](../../../raw/current/scripts/prefabs/hermithotspring.lua#L576-L587)、[蓄水](../../../raw/current/scripts/prefabs/hermithotspring.lua#L429-L444)、[开泡澡池](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L512)、[占用者结算](../../../raw/current/scripts/prefabs/hermithotspring.lua#L335-L398)

## 注册与构造

| 实际注册 | 工厂／端分界 | 用途与实显 |
|---|---|---|
| `hermithotspring` | `fn` 公共端建池形物理、网络、灯和地图图标。主模拟安装水源、热源、沐浴球回调、计时及锤拆 | 成品常态「珍珠的温泉」，无 `watersource` 标签时改名「干涸的温泉」。[构造](../../../raw/current/scripts/prefabs/hermithotspring.lua#L613-L707)、[名称与检视分支](../../../raw/current/scripts/prefabs/hermithotspring.lua#L601-L609) |
| `hermithotspring_constr` | `constrfn` 公共端有施工外观和同步字段。主模拟挂四锤工地、施工容器和完工回调 | 中途工地，简中「温泉」。完工替换为成品，锤拆工地退已交材料。[工地](../../../raw/current/scripts/prefabs/hermithotspring.lua#L946-L1003)、[替换](../../../raw/current/scripts/prefabs/hermithotspring.lua#L894-L916)、[锤拆](../../../raw/current/scripts/prefabs/hermithotspring.lua#L527-L539) |
| `hermithotspring_constr_placer` | `MakePlacer` 使用同一动画资源与 `placer_postinit` | 放置工地的预览；附带预览石圈描画。[预览与三项注册](../../../raw/current/scripts/prefabs/hermithotspring.lua#L1010-L1025) |

三种名称来自 `HERMITHOTSPRING`、`HERMITHOTSPRING_ABANDONED`、`HERMITHOTSPRING_CONSTR` 翻译键。水源组件的 `available` 会同步增删 `watersource`，供动态名字使用。[简中](../../../raw/current/scripts/languages/chinese_s.po#L346619-L346632)、[标签同步](../../../raw/current/scripts/components/watersource.lua#L1-L25)

## 工地、蓄水与区域

空材料配方只放出施工点，科技为 `TECH.LOST`，配方走珍珠站内临时解锁。部署间距为 5.3，设施中心与半径 2.4 的八个采样点须通过同一装饰区。随后交石头 20、饼干切割机壳 10、藤壶 10、铲子 1。全部齐料后清醒的工地锁施工与锤拆，播完揭幕动画或转入睡眠时生成成品并移除工地。若回调发生于加载或已睡眠，则直接替换；读档 post pass 也重查齐料。当成品代替工地时继承位置和传入的皮肤参数。[配方和落点](../../../raw/current/scripts/recipes.lua#L958-L976)、[同房屋抽样](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)、[交料](../../../raw/current/scripts/recipes.lua#L1540)、[完成判据](../../../raw/current/scripts/components/constructionsite.lua#L195-L210)、[完成替换及读档](../../../raw/current/scripts/prefabs/hermithotspring.lua#L894-L916)、[读档回调](../../../raw/current/scripts/prefabs/hermithotspring.lua#L942-L944)

完工事件的清醒分支先播空池落地，约 0.5 秒后再按所在区域决定补水。之后区域监听会响应建造、珍珠装饰区地块或启停更新，使用迁居管理器返回的当前珍珠房屋及其计分组件判断实体位置。房体计分禁用时区域检测返回假。入区可补水，出区会排水、关闭取水、撤销沐浴球计时和泡澡组件。补水时要等到完成回调才开放取水；已睡眠或场景加载时可直接完成。运行区域测试与放置工地的九点抽样分开。[区域监听](../../../raw/current/scripts/standardcomponents.lua#L1768-L1799)、[当前区域判定](../../../raw/current/scripts/components/pearldecorationscore.lua#L430-L469)、[开工后蓄水与监听回调](../../../raw/current/scripts/prefabs/hermithotspring.lua#L542-L587)、[排空与补水时序](../../../raw/current/scripts/prefabs/hermithotspring.lua#L401-L471)

## 沐浴球与入池结果

| 成品状态 | 玩家可用功能 | 转换依据 |
|---|---|---|
| 干涸 | 不可取水、投球或泡澡，热源关闭 | [排空](../../../raw/current/scripts/prefabs/hermithotspring.lua#L401-L426)、[热源分支](../../../raw/current/scripts/prefabs/hermithotspring.lua#L505-L512) |
| 普通蓄水 | 可取水、投球。热源配置值 45 | 补水结束恢复 `bathbombable` 的投球门禁；无泡澡组件。[补水](../../../raw/current/scripts/prefabs/hermithotspring.lua#L429-L444)、[热源配置](../../../raw/current/scripts/tuning.lua#L3810-L3814) |
| 沐浴球激活 | 可取水和泡澡，热源配置值 90；本次激活期间不能再次投球 | `BATHBOMB` 动作复核两边组件与 `can_be_bathbombed`，先回调温泉后消耗沐浴球。宿主开灯、启用半径 2 的池并开启一个游戏日计时。[动作](../../../raw/current/scripts/actions.lua#L4826-L4833)、[组件状态](../../../raw/current/scripts/components/bathbombable.lua#L30-L46)、[宿主激活](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L512)、[周期数值](../../../raw/current/scripts/tuning.lua#L9267-L9270) |

激活计时到点进入 `MakeFilled`。清醒态的收尾动画分支经过 20 帧才重置投球门禁及拆泡澡组件，睡眠／加载分支直接完成。存档仅在激活标记仍在且对应计时存在时保存激活，读取用 `OnBathBombed` 恢复表现和泡澡功能，回调看到计时已存在便不重开。[计时结束](../../../raw/current/scripts/prefabs/hermithotspring.lua#L446-L477)、[存读档](../../../raw/current/scripts/prefabs/hermithotspring.lua#L591-L599)、[计时重用](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L502)

- **玩家入池。** `bathingpool` 动作表提供 `SOAKIN`；服务端玩家状态图预备动作完成后，动作函数才向组件请求入池。组件按池半径和玩家物理半径取点，避开已有占用者。落点成功时发 `ms_enterbathingpool`，只有接收方状态记下相同池才正式登记占用者。跳入状态会把手部和身体槽装备掉在原处，并停止搬重物。离开、打断或功能关闭后从池中撤销占用。[动作提供](../../../raw/current/scripts/componentactions.lua#L175-L177)、[动作实现](../../../raw/current/scripts/actions.lua#L6662-L6666)、[SG 动作及跳入](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27208-L27266)、[入池检查](../../../raw/current/scripts/components/bathingpool.lua#L121-L188)、[占位持续检查](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27357-L27377)
- **占用者结算。** 开始占用就设置理智速率修改项，首名占用者启动任务，最后一名退出时取消。池每 1 秒给有生命组件的占用者请求加 2 生命，理智基础修改量为每秒 +2。在启蒙区且没有 `possessedbody` 标签时改为 −2。温泉只提供这项修改，玩家还受其他理智因素和倍率影响。移除组件时清占位并撤销理智修改，清醒成品受锤也会请求池里的人离开。[结算与清理](../../../raw/current/scripts/prefabs/hermithotspring.lua#L335-L399)、[生命变化结算](../../../raw/current/scripts/components/health.lua#L614-L643)、[实际数值](../../../raw/current/scripts/tuning.lua#L9267-L9270)、[速率合成](../../../raw/current/scripts/components/sanity.lua#L587-L598)、[组件移除](../../../raw/current/scripts/components/bathingpool.lua#L15-L26)、[受锤](../../../raw/current/scripts/prefabs/hermithotspring.lua#L514-L525)
- **珍珠入池。** NPC 自己的 Brain 在能够空闲行动的日间行为树中尝试泡澡，需未泡澡且无 `soaked_in_hotspring` 冷却。搜索 20 世界单位内有 `hermithotspring` 标签、无 `bathbombable` 标签且带池组件的成品，对应沐浴球激活期间的温泉。参见 [[reference/prefabs/bathbomb#投弹结算与温泉侧效果|沐浴球的温泉侧效果]]。对带计时组件的候选，首次遇到无激活计时或余量不足 30 秒即结束本次选择。接着经 `SGhermitcrab` 的 `soakin_pre` 执行动作。在实际跳入时写 0.7 游戏日的珍珠专属冷却，并根据家中计分启用且低于 90 与否，把 `soaktime` 设为 30 或 60 秒。入池还受其他行为、槽位和状态限制。[投弹激活](../../../raw/current/scripts/prefabs/hermithotspring.lua#L479-L491)、[Brain 选择](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L492-L509)、[行为优先级](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L733-L747)、[SG 跳入](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4770-L4792)、[NPC 计时](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4838-L4842)、[阈值](../../../raw/current/scripts/tuning.lua#L9262-L9276)

## 关联机制导航

| 类型／对象 | 用途 | 条件与证据 |
|---|---|---|
| 组件 `constructionsite`、`workable`、`inspectable`、`hauntable` | 工地交料并由受锤中断当前施工；工地的 `MakeHauntableWork` 只装返回 false 的 `_hauntempty`，作祟不推进工作。成品有锤拆和供检视的空／激活态，作祟只设极小作祟值 | 主模拟。两种实体锤击次数均为 4。[工地受击](../../../raw/current/scripts/prefabs/hermithotspring.lua#L928-L933)、[工地挂载](../../../raw/current/scripts/prefabs/hermithotspring.lua#L985-L1003)、[成品挂载](../../../raw/current/scripts/prefabs/hermithotspring.lua#L673-L698)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |
| 组件 `watersource`、`heater`、`bathbombable`、`timer`、`bathingpool` | 取水和投球动作入口、分态热源、恢复计时和占用玩法分工 | 主模拟，占用组件只在激活期挂载。池的通用接口见 [[reference/components/bathingpool]]。[常驻组件](../../../raw/current/scripts/prefabs/hermithotspring.lua#L678-L692)、[动态挂卸](../../../raw/current/scripts/prefabs/hermithotspring.lua#L390-L411) |
| 状态图 `SGwilson`／`SGwilson_client`、`SGhermitcrab` 与 Brain | 两套泡澡状态图均接动作，玩家另有客户端入口；珍珠的 Brain 先选池 | 玩家和 NPC 通过动作进入登记链，组件检查双方状态。[客户端动作](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L996)、[玩家动作](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1761)、[珍珠动作](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L334)、[珍珠的 SG 与 Brain 安装](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2034-L2040) |
| 组件 `lootdropper`、`constructionsite` | 成品锤拆走拆解表折半取整，返石头 10、饼干切割机壳 5、藤壶 5；绿杖走全量表。工地锤拆用 `DropAllMaterials` 退出已交的材料 | 成品拆解表不含施工交的铲子。[锤拆](../../../raw/current/scripts/prefabs/hermithotspring.lua#L527-L539)、[拆解表](../../../raw/current/scripts/recipes.lua#L1574)、[折半公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[锤拆倍率](../../../raw/current/scripts/tuning.lua#L155-L156)、[绿杖](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L674)、[工地退料](../../../raw/current/scripts/components/constructionsite.lua#L169-L193) |
| 皮肤、资源与同步 | `hermithotspring_yule` 和 `hermithotspring_constr_yule` 用专门回调。成品、预览通过岩石子实体换图，工地通过标桩换图；石圈和标桩为本地无网实体，靠宿主网络字段及事件协作 | 非专服宿主醒来创建环件。成品外观用 `rockripples` 同步涟漪，预览把石圈链接至自身 placer。[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6947-L6967)、[换图入口](../../../raw/current/scripts/prefabskin.lua#L4004-L4014)、[成品石圈](../../../raw/current/scripts/prefabs/hermithotspring.lua#L216-L330)、[同步字段](../../../raw/current/scripts/prefabs/hermithotspring.lua#L653-L657)、[工地换图](../../../raw/current/scripts/prefabs/hermithotspring.lua#L828-L890)、[预览链接](../../../raw/current/scripts/prefabs/hermithotspring.lua#L1010-L1018) |

## 常见陷阱与限制

- **装饰计分。** 有效区内可计入首座成品温泉 10 分，同类温泉只给一次基础分。之后是否还能再摆一座工地仍按商店当前开方状态与实际落点判断。[单类计分门禁](../../../raw/current/scripts/components/pearldecorationscore.lua#L64-L72)、[当前区筛选](../../../raw/current/scripts/components/pearldecorationscore.lua#L501-L525)、[唯一基础分表](../../../raw/current/scripts/tuning.lua#L9202-L9208)

- 已放工地与商店配方的权限由不同对象处理。商店回收规则判断当前分数，工地回调继续按已交材料判完成；建成后能否用水则另按有效区域。珍珠搬家导致旧地脱离计分区时，旧泉可失去水源和泡澡功能。[商店配方开关](../../../raw/current/scripts/prefabs/hermithouse.lua#L224-L266)、[工地完成回调](../../../raw/current/scripts/prefabs/hermithotspring.lua#L902-L916)、[运行时区域](../../../raw/current/scripts/prefabs/hermithotspring.lua#L576-L587)
- 月岛的温泉 `hotspring` 有另一条月相交互。珍珠泉的沐浴球回调以计时、活化和回到蓄水为主。两者共享沐浴球动作入口，物品和另一宿主效果见 [[reference/prefabs/bathbomb#投弹结算与温泉侧效果|沐浴球投泉]]。[本泉激活与结束](../../../raw/current/scripts/prefabs/hermithotspring.lua#L446-L502)

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。核成品、工地、预览及两皮肤注册，简中动态显示、装饰区接线、建成／干涸／蓄水／投球变迁、玩家与珍珠动作及效果、锤拆与读档关键分支。
- 未覆盖：全角色特殊入池限制、多人预测和断线表现、皮肤资源内容及未覆盖的地图边缘情形。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents hunk 复核，工地所挂 `MakeHauntableWork` 已为返回 false 的空回调，改正作祟工作表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
