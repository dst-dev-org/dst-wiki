---
title: "蟹王伴随表现特效族（crab_king_bubble1）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "fx.lua 通用表 7 注册：蟹王气泡三变体（施法喷泉与炮击海堆冒泡）、水面喷泉（阶段收尾与四种投射物落水共用）、镶嵌宝石闪光、施法结束地面圆环与无活跃生成点的冰晶。喷泉发生器扣船血、击飞可钓实体并请求船端处理漏点，本族负责表现。"
aliases: ["crab_king_bubble1", "crab_king_bubble2", "crab_king_bubble3", "crab_king_waterspout", "crab_king_shine", "crab_king_icefx", "crabking_ring_fx", "蟹王气泡", "蟹王水柱", "水面喷泉特效", "镶嵌宝石闪光", "施法圆环"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/crabking.lua", "stategraphs/SGcrabking.lua", "prefabs/boat.lua", "prefabs/cannonballs.lua", "prefabs/mortarball.lua", "prefabs/trident.lua", "prefabs/winona_catapult_projectile.lua", "prefabs/deer_fx.lua", "tuning.lua", "languages/chinese_s.po", "mathutil.lua", "entityscript.lua", "scheduler.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蟹王伴随表现特效族（crab_king_bubble1）

## 快速判断

- 职责与适用：`fx.lua` 通用表 7 注册——蟹王战各阶段的伴随动画表现：`crab_king_bubble1/2/3` 气泡（施法喷泉与炮击阶段海堆冒泡，生成方随机拼名）、`crab_king_waterspout` 水柱（喷泉收尾、海堆销毁与船炮／迫击炮／三叉戟／投石机落水共用）、`crab_king_shine` 镶嵌宝石闪光、`crabking_ring_fx` 施法结束地面圆环、`crab_king_icefx` 冰晶（当前快照无活跃生成点）。全部纯表现，无玩法组件；协议见 [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂·关键流程]]。[条目组](../../../raw/current/scripts/fx.lua#L1810-L1860)
- 优先使用：查"蟹王战某表现何时出／能否借用气泡水柱"读本页；投射物落水复用与命中结算分工见 [[reference/prefabs/cannonball_used|船炮与迫击炮弹命中表现]]；本体战流程与实体接线见 [[reference/prefabs/crabking|帝王蟹]]。
- 重要副作用：`crab_king_waterspout` 是本族自带音效的条目，由本地表现实体自播。喷泉发生器扣船血、击飞可钓实体并发送漏点请求，海堆由生成水柱的宿主回调销毁。漏点事件由[[reference/prefabs/boat|船端]]按各自的监听器结算。[音效挂接](../../../raw/current/scripts/prefabs/fx.lua#L116-L126) [喷泉玩法](../../../raw/current/scripts/prefabs/crabking.lua#L1789-L1857) [海堆销毁](../../../raw/current/scripts/prefabs/crabking.lua#L1096-L1102) [船端处理](../../../raw/current/scripts/prefabs/boat.lua#L188-L233)
- 修改边界：主模拟取用代理，各非专服端延迟启动本地表现，`animover` 时回池；气泡有海洋判定（不在海面不出；施法喷泉在船上只震屏，炮击海堆冒泡直接不出）；`crab_king_icefx` 未见活跃生成点，见陷阱。[回收](../../../raw/current/scripts/prefabs/fx.lua#L159)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `crab_king_bubble1` | 通用表字面量条目 → 代理＋本地表现（公共协议，落点式不父挂） | bank `Bubble_fx`，build `crab_king_bubble_fx`，anim `bubbles_1`，无声，fn=FinalOffset1（抬显示层）。[条目](../../../raw/current/scripts/fx.lua#L1810-L1815)、[fn](../../../raw/current/scripts/fx.lua#L22) |
| `crab_king_bubble2` | 同上协议 | 同 bank/build，anim `bubbles_2`；与 1/3 仅动画不同，生成方随机三选一。[条目](../../../raw/current/scripts/fx.lua#L1817-L1822) |
| `crab_king_bubble3` | 同上协议 | 同 bank/build，anim `bubbles_3`。[条目](../../../raw/current/scripts/fx.lua#L1824-L1829) |
| `crab_king_waterspout` | 同上协议 | 同 bank/build，anim `waterspout`；**唯一带 sound**：`hookline_2/creatures/boss/crabking/waterspout`（未设 `sounddelay`，本地启动即播）。[条目](../../../raw/current/scripts/fx.lua#L1831-L1837) |
| `crab_king_shine` | 代理绑定宝石符号 | bank/build `crab_king_shine`，anim `shine`，无声，`bloom = true`，`fn = fns.FinalOffset1`。[条目](../../../raw/current/scripts/fx.lua#L1839-L1845)、[泛光](../../../raw/current/scripts/prefabs/fx.lua#L153-L157) |
| `crab_king_icefx` | 同上协议 | 借用无眼鹿资源 bank/build `deer_ice_flakes`，anim `idle`，`bloom = true`，`fn = fns.FinalOffset1`；当前无活跃生成点。[条目](../../../raw/current/scripts/fx.lua#L1847-L1853) |
| `crabking_ring_fx` | 同上协议 | bank/build `crabking_ring_fx`，anim `idle`，无声，`fn = fns.GroundOrientation`（`OnGround` 朝向＋`LAYER_BACKGROUND` 贴地层）。[条目](../../../raw/current/scripts/fx.lua#L1855-L1860)、[fn](../../../raw/current/scripts/fx.lua#L29-L32) |

`languages/chinese_s.po` 定向检索无这 7 个注册名的显示名键（命中仅为 `STRINGS.NAMES.CRABKING*` 本体／炮塔／小怪与皮肤条目）；标题中文为已核验效果描述，非官方译名。七条目均未设 tint／transform／animqueue／父挂标记，代理按默认四朝向（[朝向分支](../../../raw/current/scripts/prefabs/fx.lua#L189-L199)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 主模拟代理约 1 秒后回池，非专服端用零延时任务启动本地实体 | 本组本地表现未添加 `Follower`，按动画结束回池 | [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂·关键流程]]、[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[计时](../../../raw/current/scripts/prefabs/fx.lua#L178-L203) |
| 气泡生成者 A：炮击阶段海堆冒泡 | 本体激活 → `SpawnCannons` 找 30 内海堆，每堆两条任务链：冒泡任务挂在**海堆实体**上（0.3~0.4s 后执行一次）、1~3s 后销毁海堆 | 服务端；`"crab_king_bubble"..math.random(1,3)` 随机拼名，**海堆**周围半径≤2 且 `IsOceanAtPoint` 才出；初次调度取蟹王导出的 `BubbleSeaStack`，重排却从海堆取该方法。原版海堆未导出，调度器跳过空回调，每堆至多出初排的一枚 | [BubbleSeaStack](../../../raw/current/scripts/prefabs/crabking.lua#L1073-L1086)、[导出](../../../raw/current/scripts/prefabs/crabking.lua#L1659)、[传参](../../../raw/current/scripts/entityscript.lua#L1555-L1562)、[执行检查](../../../raw/current/scripts/scheduler.lua#L184-L189)、[任务链](../../../raw/current/scripts/prefabs/crabking.lua#L1116-L1118)、[SpawnCannons](../../../raw/current/scripts/prefabs/crabking.lua#L1105-L1131) |
| 气泡生成者 B：施法喷泉冒泡 | SG `cast_pre` 的 `cast_blue_pre` 动画结束时在本体周围半径 8 放 6 个 `crabking_geyserspawner`（[[reference/prefabs/crabking#喷泉发生器|隐形喷泉发生器]]）。按各自年龄线性映射等待，0 秒对应 0.2 秒，8 秒对应 0.01 秒，超过区间继续外推 | 服务端。半径≤6，海面出泡，船上震屏。[8 秒映射端点](../../../raw/current/scripts/tuning.lua#L5437) | [冒泡调度](../../../raw/current/scripts/prefabs/crabking.lua#L1749-L1778)、[线性映射](../../../raw/current/scripts/mathutil.lua#L18-L21)、[放发生器](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L456-L474)、[geyserfn](../../../raw/current/scripts/prefabs/crabking.lua#L1862-L1913) |
| waterspout 生成者 A：喷泉收尾 | 每个发生器 8 秒超时后 `endgeyser`：每轮排 8 次采点（[CRABKING_DEADLY_GEYSERS](../../../raw/current/scripts/tuning.lua#L5369)）在半径≤4.5 内、`IsOceanAtPoint` 才出柱；每枚出柱后把 2 内挂 `oceanfishable` 组件的实体转为投射物击飞（含可钓浮渣，不限鱼类） | 服务端；`endgeyser` 每 2s 自重排直到发生器被移除；击飞与扣船血在生成者，非 FX | [endgeyser](../../../raw/current/scripts/prefabs/crabking.lua#L1781-L1860)、[自重排](../../../raw/current/scripts/prefabs/crabking.lua#L1859) |
| waterspout 生成者 B：海堆销毁 | 炮击阶段每堆 1~3s 后 `DoDestroySeaStack`：**无海洋判定**直接在堆位出柱，随后 `workable:Destroy` 销毁海堆 | 服务端；销毁结算与柱并列 | [DoDestroySeaStack](../../../raw/current/scripts/prefabs/crabking.lua#L1088-L1102) |
| waterspout 生成者 C：投射物落水共用 | 船炮石弹与迫击炮弹 OnHit 真落海分支、三叉戟 `create_water_explosion` 四方向（海瓦片且无船，有船改漏水＋推力）、温娜投石机 `OnHit` 落水分支 `DoOceanFishing` | 服务端；落水判据与船甲板语义见 [[reference/prefabs/cannonball_used#关联机制导航|cannonball_used 页导航]] | [cannonballs](../../../raw/current/scripts/prefabs/cannonballs.lua#L127-L139)、[mortarball](../../../raw/current/scripts/prefabs/mortarball.lua#L145-L163)、[trident](../../../raw/current/scripts/prefabs/trident.lua#L184-L191)、[投石机分支](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L401-L403)、[DoOceanFishing 生成](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L237-L258) |
| shine 生成者：宝石闪光 | `ShineSocketInSlot` 给生成的代理加 `Follower` 并绑定 `gem..slot`，未调用 SetParent；入口四处：镶嵌时（加载路径不重放）、施法收尾紫／蓝、炮击阶段红／黄、施法循环每≥1.5s 蓝色节流重放 | 服务端生成代理；本地动画启动时从代理取变换，源码未证明它持续跟随符号 | [ShineSocketInSlot](../../../raw/current/scripts/prefabs/crabking.lua#L281-L285)、[本地动画](../../../raw/current/scripts/prefabs/fx.lua#L105-L110)、[按色错峰](../../../raw/current/scripts/prefabs/crabking.lua#L287-L300)、[镶嵌](../../../raw/current/scripts/prefabs/crabking.lua#L226-L233)、[收尾紫蓝](../../../raw/current/scripts/prefabs/crabking.lua#L973-L978)、[炮击红黄](../../../raw/current/scripts/prefabs/crabking.lua#L1129-L1130)、[施法节流](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L42-L46) |
| ring_fx 生成者：施法结束 | `EndCastSpell` 在本体位置出环（先移除全部喷泉发生器，再排冰环／冰墙／小怪任务） | 服务端；SG `cast_pst` 进出法收尾时调用（[SGcrabking](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L574-L583)） | [EndCastSpell](../../../raw/current/scripts/prefabs/crabking.lua#L946-L958) |
| 触发窗口与清理 | 施法收尾移除在册发生器。死亡与非惰性休眠调用 `CleanUpArena`，也清掉在册发生器。本体被冰冻时按半径 25 和 `crabking_spellgenerator` 标签移除。发生器在 `onremove` 取消冒泡和声音参数任务、停止循环声 | 服务端 | [施法收尾](../../../raw/current/scripts/prefabs/crabking.lua#L948-L954)、[场地清理与休眠](../../../raw/current/scripts/prefabs/crabking.lua#L490-L520)、[死亡回调](../../../raw/current/scripts/prefabs/crabking.lua#L1560-L1562)、[冻结移除](../../../raw/current/scripts/prefabs/crabking.lua#L1133-L1143)、[发生器移除](../../../raw/current/scripts/prefabs/crabking.lua#L1894-L1904) |
| 资源 | `crab_king_bubble_fx`（三气泡＋水柱共用）、`crab_king_shine`、`crabking_ring_fx` 各一 zip；`deer_ice_flakes` 与无眼鹿同名 FX 共用动画资源（[[reference/prefabs/deer_ice_circle|无眼鹿冰火法阵]]） | 音效仅 waterspout 条目自带；anim 内容与时长未核验 | [条目组](../../../raw/current/scripts/fx.lua#L1810-L1860)、[deer_fx 同名 FX](../../../raw/current/scripts/prefabs/deer_fx.lua#L515-L515) |

## 典型接入

### 借用气泡族做海面冒泡表现

- 前提与选择：服务端 `SpawnPrefab` 落点式生成；仿原版用随机拼名＋海洋判定，避免在陆地／船上出泡（船上表现可自选震屏替代，见 burble）。
- 生效与撤销：一次性动画，`animover` 时本地表现回池，宿主无需清理；三个注册仅动画不同，按名选用或随机。
- 原版依据：[BubbleSeaStack](../../../raw/current/scripts/prefabs/crabking.lua#L1073-L1086)。

```lua
local prefab = "crab_king_bubble"..math.random(1, 3)
if TheWorld.Map:IsOceanAtPoint(x, 0, z) then
    SpawnPrefab(prefab).Transform:SetPosition(x, 0, z)
end
```

- 调整与验证：水柱落水复用与投射物结算分工已在 [[reference/prefabs/cannonball_used#典型接入|cannonball_used 页典型接入]] 维护一份，不在此重复；注册名需经依赖声明或世界预载保证可生成（[[reference/mechanisms/generic-fx-factory#典型接入|工厂页·新增通用特效]]）。

## 常见陷阱与限制

- **误区：waterspout 出柱即有伤害**。发生器在海面分支把符合搜索条件且有 `oceanfishable` 的实体转成投射物，包含可钓浮渣。在平台分支，发生器扣 10 船血，移走找到的近处修补件并以该处为落点，接着发小漏点事件。普通船的监听器生成动态 `boat_leak`；草筏使用另一监听器，按漏点尺寸扣血，并在草材质时播放碎屑和水花。海堆由宿主回调在出柱后销毁。`endgeyser`、`DoDestroySeaStack` 与三叉戟水柱都在未判空时取所生成实体的 `Transform`，缺注册会中断各自出柱分支后续的击飞、海堆销毁或三叉戟耐久消耗。[喷泉击飞和平台分支](../../../raw/current/scripts/prefabs/crabking.lua#L1789-L1857) [发生器扣血值](../../../raw/current/scripts/tuning.lua#L5370) [船端两处理器](../../../raw/current/scripts/prefabs/boat.lua#L188-L233) [普通船接线](../../../raw/current/scripts/prefabs/boat.lua#L777-L780) [草筏接线](../../../raw/current/scripts/prefabs/boat.lua#L836-L838) [海堆销毁](../../../raw/current/scripts/prefabs/crabking.lua#L1096-L1102) [三叉戟](../../../raw/current/scripts/prefabs/trident.lua#L187-L201)
- **边界：crab_king_icefx 当前无活跃生成点**：唯一生成逻辑 `freezefx` 只被已停用的 `crabking_feeze` 实体使用——其 `Prefab` 注册整行被注释，`freezeprefabs` 依赖块亦注释；检索范围见验证记录。它与 [[reference/components/freezefx|freezefx 组件]]（通用冰冻碎裂表现）无关，同名仅为蟹王文件内局部函数。[冰晶生成](../../../raw/current/scripts/prefabs/crabking.lua#L1956-L1966)、[注册注释](../../../raw/current/scripts/prefabs/crabking.lua#L2140-L2145)、[停用声明](../../../raw/current/scripts/prefabs/crabking.lua#L74-L78)
- **边界：气泡与 deadly 喷泉的落点判定不同**：冒泡与收尾水柱都要求 `IsOceanAtPoint`，非海面不出（burble 在船上只 `ShakeAllCameras`）；海堆销毁的水柱无判定，堆在哪柱在哪。[船分支](../../../raw/current/scripts/prefabs/crabking.lua#L1771-L1775)
- **不能再从 `inst.shinefx` 取闪光。** [ShineSocketInSlot](../../../raw/current/scripts/prefabs/crabking.lua#L281-L285) 只保留局部 `fx`，不返回代理。[加载镶嵌记录](../../../raw/current/scripts/prefabs/crabking.lua#L217-L234)时仍跳过闪光。`Follower` 装在代理上，不触发[本地表现直接删除](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)。代理和表现可分别复用，旧引用不能代表最近一次播放。[[reference/mechanisms/generic-fx-factory#关键流程|工厂生命周期]]
- **边界：七条目表现形态分三类**：气泡／水柱只抬显示层（FinalOffset1），shine／icefx 加泛光 shader，ring_fx 贴地背景层——借用时按需选名，不要指望同一注册换形态。[偏移与朝向](../../../raw/current/scripts/fx.lua#L20-L33)、[泛光字段](../../../raw/current/scripts/fx.lua#L1839-L1853)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。宝石闪光代理仅存局部变量，代理跟随不触发本地表现直接删除。冰晶与闪光用 bloom。卷轴掉落、冰船沉没、三叉戟击飞改动均未改变水柱落点。仅静态核对，未实机测试。
- 源码审阅：2026-11-01，Steam buildid 26335394。7 条目逐字段比对（fx.lua L2156-2204）与三个 fn helper；生成点反查：7 注册名在本快照 `raw/current/scripts` 全域（根级＋prefabs／components／stategraphs）检索，命中仅注册表与上述消费者；动态拼名核对 `"crab_king_bubble"..math.random(1,3)` 两处，另审计 `"crab_king_`／`"crabking_` 前缀拼接（scrapbookdata 数据表与 crabking_claw 的 build 字符串，均非 SpawnPrefab）。触发链逐点核验：SG `activate`／cast 状态链、`SpawnCannons`／`EndIceStage` 两条炮击入口、`OnFreeze` 清场、`endgeyser` 自重排、shine 四入口；独立复核发现炮击冒泡的周期重排为死链（重排任务把仅蟹王导出的 `BubbleSeaStack` 挂到海堆上调，海堆上为 nil，scheduler 静默跳过——每堆实际只出初排一枚），已记入导航行。简中 .po 定向检索 7 名无显示名键。第 4 轮复核补正：`endgeyser` 击飞门禁是 `oceanfishable` 组件而非鱼类标签（含可钓浮渣）；`endgeyser`／`DoDestroySeaStack`／三叉戟在未判空时取 `SpawnPrefab(...).Transform`，只删注册会中断后续击飞／销毁／扣耐久。未覆盖：动画内容／时长／循环性（二进制资源）、其余战斗数值未逐项展开、专服与暂停表现未实测。
- 源码审阅（2026-11-23，Steam buildid 26474873）。核对发生器按自身年龄映射冒泡等待，0.01 秒是 8 秒时的映射值。发生器生成后 8 秒启动首轮喷发，之后每隔 2 秒排下一轮。每轮排 8 次采点，海面才出柱并处理带 `oceanfishable` 的实体，非海面且查到平台时走扣 10 船血和漏点请求。另核对施法收尾、死亡、非惰性休眠和本体受冻的清理入口。[冒泡等待](../../../raw/current/scripts/prefabs/crabking.lua#L1749-L1757) [首轮排程](../../../raw/current/scripts/prefabs/crabking.lua#L1906-L1908) [循环、采点与分流](../../../raw/current/scripts/prefabs/crabking.lua#L1781-L1860) [8 秒配置](../../../raw/current/scripts/tuning.lua#L5437) [次数与船伤](../../../raw/current/scripts/tuning.lua#L5369-L5370)
- 游戏运行：未运行。
- 结构检查：validate_page.py 与 validate_source_links.py --strict 通过（standard 档内）；Lua 示例经 parser_probe 语法检查。

相关：[[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]、[[index/reference/prefabs/fx-table-index|通用表 FX 索引]]、[[reference/prefabs/cannonball_used|船炮与迫击炮弹命中表现]]、[[reference/prefabs/deer_ice_circle|无眼鹿冰火法阵]]。

返回 [[index/reference/prefabs/fx-creature-index|生物、Boss 与遭遇演出]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-06）。
