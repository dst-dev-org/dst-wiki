---
title: "天灯（floatinglantern）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版放飞天灯 floatinglantern：落地动画结束后自动点火升空、随风漂移的 MAGIC 燃料一次性照明物；3 档燃料分段驱动 4 档目标高度与火光级别；正常自动放飞链自点火升空起耗料，落地待飞阶段也可被火把类外部点燃提前耗料（燃烧中不可拾回，未燃待飞拾回入包才停耗并取消放飞）；耗尽泄气坠落、落水沉没或落地动画结束后 4 秒启动侵蚀风化（约 1 秒淡出后才移除）；常规上升的高度门会禁拾取；天灯不可补燃料；同文件另注册影子、独立文件包装注册火光 FX，两附属注册的主归属在河灯影层页与火焰特效族页，本页保留宿主视角展开并互链。"
aliases: ["floatinglantern", "天灯", "Sky Lantern", "放飞天灯", "漂浮天灯", "马年天灯"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/floatinglantern.lua", "prefabs/floatinglanternfire.lua", "components/fueled.lua", "components/burnable.lua", "components/firefx.lua", "components/camerafade.lua", "components/floater.lua", "components/worldwind.lua", "standardcomponents.lua", "components/lighter.lua", "componentactions.lua", "simutil.lua", "recipes.lua", "recipes_filter.lua", "tuning.lua", "constants.lua", "prefabs/perdshrine.lua", "prefabs/kitcoonden.lua", "prefabs/goldnugget.lua", "main.lua", "brains/catcoonbrain.lua", "widgets/itemtile.lua", "languages/chinese_s.po", "actions.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天灯（floatinglantern）

## 快速判断

- 职责与适用：`prefabs/floatinglantern.lua` 注册本体 `floatinglantern`（可拾取物品）与空中影子 `floatinglantern_shadow`（纯 FX）；火光 FX `floatinglanternfire` 在 `prefabs/floatinglanternfire.lua` 经 `MakeFire` 包装工厂注册（注册名≠调用处字面，按字面搜会漏，见下表）。定位是"放下即放飞、随风漂走"的一次性照明与氛围物，属 Year of the X（马年 2026）活动配方链（yoth_2026 音频库＋幸运金块供品）。影子与火光两个附属注册的主归属分别在 [[reference/prefabs/lunarrift_terraformer_visual|裂隙地皮改造视觉层与河灯影层]] 与 [[reference/prefabs/fire|火焰、火光与烟雾特效族]]，本页从宿主视角保留正文展开并互链。[注册](../../../raw/current/scripts/prefabs/floatinglantern.lua#L496-L497)、[MakeFire](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L34-L71)
- 优先使用：复刻"落地自动启动＋风漂移＋耗尽坠落"读[放飞与熄火生命周期](#放飞与熄火生命周期)；改续航／高度／耗速查[数值表](#数值)；改火光与影子 FX 读[火光与影子](#火光与影子)；获取链见[获取途径](#获取途径)。
- 重要副作用：常规飞行更新中高度门逐级生效——y≥0.1 停浮、y≥1 摘碰撞＋`canbepickedup=false`（一次性不复位）、y≥8 加 `NOCLICK`＋镜头渐隐，读档续飞开局直接拿 NOCLICK 不等高度门；耗料两条起点——正常自动放飞链自 flyoff 的 `StartConsuming` 起，落地待飞被火把／打火机外部点燃（canlight 未禁）也经 `Burnable:Ignite` 即刻耗料并显示 glow 与火光 FX（雨／月雹同受无 rainimmunity 门控、出界 +100 独立）；已点燃天灯带 `fire` 标签且无 lighter／`torch`，PICKUP 双层拦截不可拾回，「拾起停耗」只在未燃入包后（OnPickup 入包回调）；耗尽泄气坠落、落水沉没，落地动画结束后 4 秒启动 ErodeAway（约 1 秒侵蚀后才移除）。[高度门禁](../../../raw/current/scripts/prefabs/floatinglantern.lua#L106-L114)、[耗尽](../../../raw/current/scripts/prefabs/floatinglantern.lua#L329-L336)、[Ignite 内耗料](../../../raw/current/scripts/components/burnable.lua#L380-L382)
- 修改边界：net_bool `enablecamerafade` 与标签在 `SetPristine` 前两端一致；camerafade 组件按需挂载（写值端即时挂、客户端经 dirty 事件挂）；`TUNING.FLOATINGLANTERN_LEVELS` 在 prefab 文件载入时捕获为 local；fire／shadow 实体仅主模拟生成、`persists=false` 不入存档。[netvar](../../../raw/current/scripts/prefabs/floatinglantern.lua#L404-L411)、[捕获](../../../raw/current/scripts/prefabs/floatinglantern.lua#L77-L80)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `floatinglantern` | 无包装工厂：`fn()` 直接构造，无 postinit | 可拾取物品＋自主飞行实体；标签 `cattoyairborne`（猫熊玩耍）＋`hide_percentage`（库存格隐藏燃料百分比）；[注册](../../../raw/current/scripts/prefabs/floatinglantern.lua#L496)、[fn](../../../raw/current/scripts/prefabs/floatinglantern.lua#L378-L455) |
| `floatinglantern_shadow` | 同文件第 2 注册，`fn_shadow()` 直接构造 | 纯 FX：背景层影子，`persists=false`；客户端 `OnEntityReplicated` 自挂到本体的 `highlightchildren`；主归属与完整展开见 [[reference/prefabs/lunarrift_terraformer_visual|裂隙地皮改造视觉层与河灯影层]]；[构造](../../../raw/current/scripts/prefabs/floatinglantern.lua#L467-L494)、[客户端挂接](../../../raw/current/scripts/prefabs/floatinglantern.lua#L459-L465) |
| `floatinglanternfire` | 跨文件包装工厂：`MakeFire(name, fxlevels, fxlight_offset)` 内部 `Prefab(name, fn, assets, prefabs)`，注册名在文件末尾以字面实参传入 | 火光 FX：bank/build `campfire_fire`、bloom、`SetFinalOffset(3)`、`FX` 标签；主模拟挂 `firefx` 4 级火；非专用端挂 updatelooper 同步本体渐隐透明度；主归属与完整展开见 [[reference/prefabs/fire|火焰、火光与烟雾特效族]]；[MakeFire](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L34-L71)、[注册实参](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L79) |

本体共同初始化（[fn](../../../raw/current/scripts/prefabs/floatinglantern.lua#L378-L455)）：`MakeInventoryPhysics(inst, 1, 1)`＋`SetDontRemoveOnSleep(true)` → `MakeInventoryFloatable(inst, "med", 0.075)`（细节见下表 floater 行）→ MiniMapEntity `floatinglantern.png`、不用缓存、绘制于战争迷雾上 → bank/build `floatinglantern`、`idle_ground`、`swap_lantern` 覆盖为 `lantern_level1` → 公共端标签 → net_bool `enablecamerafade`（事件 `enablecamerafadedirty`）→ `SetPristine`（客户端监听 dirty 后返回）→ 主模拟：生成影子并挂同步动画方法（见下表）→ inspectable（getstatus）→ inventoryitem（回调接线见下表）→ fueled（配置见下表 fueled 行）→ updatelooper → burnable（AddBurnFX 实参见下表）→ onignite/onextinguish 监听 → `lantern_level=1` → `OnDropped(inst, true)` → `MakeHauntableLaunch` → OnSave/OnLoad。[helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1584)

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.FLOATINGLANTERN`＝天灯（Sky Lantern）；检视语 `DEFLATED`＝"确认泄气了！"、`GENERIC`＝"这不就亮了！"、`HELD`＝"诀窍就是要放手。"。[名称](../../../raw/current/scripts/languages/chinese_s.po#L345645-L345647)、[检视语](../../../raw/current/scripts/languages/chinese_s.po#L12794-L12807)

### 数值

| 项 | 键／来源 | 实际值 |
|---|---|---|
| 燃料总量 | `TUNING.FLOATINGLANTERN_DURATION`＝`total_day_time*2` | 960 燃料单位；rate 基础 1／秒 → 960 秒＝2 昼夜（[tuning.lua#L9343](../../../raw/current/scripts/tuning.lua#L9343)、[rate](../../../raw/current/scripts/prefabs/floatinglantern.lua#L338-L344)） |
| 目标高度 | `TUNING.FLOATINGLANTERN_LEVELS`＝`{12, 9, 6, 2}` | 满→空 4 档；文件载入捕获为 `lantern_levels`（[tuning.lua#L9342](../../../raw/current/scripts/tuning.lua#L9342)、[捕获](../../../raw/current/scripts/prefabs/floatinglantern.lua#L77-L80)） |
| 燃料分段 | `SetSections(#lantern_levels-1)`＝3 | section 3→0 ↔ 灯档 level 1→4（`level = 4 - section`，[换算](../../../raw/current/scripts/prefabs/floatinglantern.lua#L335)） |
| 雨天加速 | `TUNING.FLOATINGLANTERN_RAIN_RATE`＝1.5 | rate += 1.5×precipitationrate（与月雹共用 `no_rain_immunity` 门：rainimmunity 组件为 nil 才生效，[rate](../../../raw/current/scripts/prefabs/floatinglantern.lua#L338-L344)、[tuning.lua#L9357](../../../raw/current/scripts/tuning.lua#L9357)） |
| 月雹加速 | `TUNING.FLOATINGLANTERN_LUNARHAIL_RATE`＝35 | rate += 35×lunarhailrate（同受 `no_rain_immunity` 门控；本灯未挂 rainimmunity 组件，实际生效；源码注释 "Shred that paper!"，[tuning.lua#L9358](../../../raw/current/scripts/tuning.lua#L9358)） |
| 出界加速 | `TUNING.FLOATINGLANTERN_OUT_OF_BOUNDS_RATE`＝100 | 不在地图边界内时直接加 100（[tuning.lua#L9359](../../../raw/current/scripts/tuning.lua#L9359)） |
| 火光级别 | firelevels 4 级硬编码 | radius 1→2、intensity 0.8、falloff 0.4、colour (255,255,192)、音量 0.1→1（[firelevels](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L16-L22)） |
| 燃烧 FX 挂接 | `AddBurnFX` 实参 | prefab `floatinglanternfire`、offset (0,-10,0)、跟随 `flames_wide` 符号、followaschild、followlayered（[挂接](../../../raw/current/scripts/prefabs/floatinglantern.lua#L441)、[AddBurnFX 签名](../../../raw/current/scripts/components/burnable.lua#L135-L137)） |
| 火光光源偏移 | `MakeFire` 第三参 | Vector3(0, -6, 0)：补偿灯笼高空导致的 firefx_light 剔除（源码注释自述 guessed height，[实参](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L79)、[注释](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L73-L78)） |
| 镜头渐隐 | camerafade 参数 | `SetUp(10, 5)`＋center "glow"（150²→350²、min 0.1）＋`SetLerpToHeight(4)`（[常量](../../../raw/current/scripts/prefabs/floatinglantern.lua#L25-L27)、[设置](../../../raw/current/scripts/prefabs/floatinglantern.lua#L29-L42)） |

### 获取途径

| 途径 | 证据 |
|---|---|
| 配方：幸运金块 `lucky_goldnugget`×4，`TECH.PERDOFFERING_ONE`＝`{PERDOFFERING=1}`，`nounlock=true`、`actionstr="PERDOFFERING"`。供奉使用已启用原型台的年节神龛，各神龛的供品与科技见 [[reference/prefabs/year-shrines-offerings#活动建造与供奉科技|活动建造与供奉科技]]。 | [配方](../../../raw/current/scripts/recipes.lua#L1102)、[科技](../../../raw/current/scripts/constants.lua#L1272-L1273)、[站科技定义](../../../raw/current/scripts/constants.lua#L1550) |
| 幸运金块来源：Kitcoon 窝红封包 `GiveRedPouch` 生成；注册于 goldnugget.lua（lucky 变体），Year of the X 配方分组货币 | [kitcoonden](../../../raw/current/scripts/prefabs/kitcoonden.lua#L119-L122)、[注册](../../../raw/current/scripts/prefabs/goldnugget.lua#L168)、[分组](../../../raw/current/scripts/recipes_filter.lua#L792-L798) |
| 无自然生成／掉落：全域检索含 "floatinglantern" 的 .lua 仅 prefablist、recipes(_filter) 与本文件两份（floatinglanternfire.lua 命中的是音效路径字符串），无 `SpawnPrefab("floatinglantern")` | 检索范围 raw/current/scripts，2026-11-18 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fueled | `fueltype=FUELTYPE.MAGIC`；`accepting` 保持默认 false（不可补燃料）；`InitializeFuelLevel(DURATION)`、3 分段、section 回调泄气降档、updatefn 动态改 rate；`StartConsuming` 正常由 flyoff 调用，外部点燃经 `Burnable:Ignite` 亦会调用（幂等）；入包回调 OnPickup 才 `StopConsuming`（未燃拾回才实际触发，见[常见陷阱](#常见陷阱与限制)） | 主模拟 | [[reference/components/fueled#关键接口]]；[配置](../../../raw/current/scripts/prefabs/floatinglantern.lua#L431-L436)、[accepting 默认](../../../raw/current/scripts/components/fueled.lua#L93)、[StartConsuming](../../../raw/current/scripts/components/fueled.lua#L269-L280)、[Ignite 内调用](../../../raw/current/scripts/components/burnable.lua#L380-L382) |
| 组件：burnable | 不设 burntime／onburnt（无自燃烧毁任务）；`AddBurnFX` 挂火光；Ignite 由 flyoff 与外部点燃（火把类 LIGHT → `Lighter:Light`）驱动、Extinguish 由耗尽回调驱动；onignite/onextinguish 切 "glow" 符号 | 主模拟 | [[reference/components/burnable#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/floatinglantern.lua#L440-L443)、[显隐](../../../raw/current/scripts/prefabs/floatinglantern.lua#L351-L357)、[Ignite 入口](../../../raw/current/scripts/components/burnable.lua#L352-L390) |
| 组件：firefx（火光实体上） | levels=firelevels、`SetLevel(1)`、光源子实体 `firefx_light` 偏移 (0,-6,0)；宿主 `SetFXLevel(section, percent)` 驱动半径与强度插值 | 主模拟生成、联网实体 | [[reference/components/firefx#关键接口]]；[配置](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L62-L65)、[光源生成](../../../raw/current/scripts/components/firefx.lua#L18)、[挂接](../../../raw/current/scripts/components/firefx.lua#L33-L54)、[SetFXLevel](../../../raw/current/scripts/components/burnable.lua#L176-L184) |
| 组件：inventoryitem | `SetOnDroppedFn(OnDropped)`／`SetOnPutInInventoryFn(OnPickup)`、`nobounce`、`use_physics_radius_for_extra_drop_dist` | 主模拟回调 | [[reference/components/inventoryitem#关键接口]]；[接线](../../../raw/current/scripts/prefabs/floatinglantern.lua#L426-L429) |
| 组件：floater | "med"/0.075，未传 scale（第四参）；起飞时 `SetLanded(false,false)` 停浮 | 公共端挂载、服务端结算落水湿度 | [[reference/components/floater#关键接口]]；[挂载](../../../raw/current/scripts/prefabs/floatinglantern.lua#L390)、[停浮](../../../raw/current/scripts/prefabs/floatinglantern.lua#L99-L104) |
| 组件：camerafade | EnableCameraFade 开关；参数见[数值表](#数值)；渐隐本体与（客户端）火光的透明度 | 按需双端挂载 | [[reference/components/camerafade#关键接口]]；[dirty 处理](../../../raw/current/scripts/prefabs/floatinglantern.lua#L29-L42)、[组件语义](../../../raw/current/scripts/components/camerafade.lua#L44-L139) |
| 组件：updatelooper | 本体：飞行 OnUpdateMotorVel／坠落 OnUpdateFalling（主模拟）；fire 实体：非专用端 PostUpdate 同步渐隐 | 两实体各自挂载 | [[reference/components/updatelooper#关键接口]]；[本体](../../../raw/current/scripts/prefabs/floatinglantern.lua#L438)、[fire](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L51-L54) |
| 组件：inspectable | getstatus：空料返 "DEFLATED"，否则 nil | 主模拟 | [[reference/components/inspectable#关键接口]]；[getstatus](../../../raw/current/scripts/prefabs/floatinglantern.lua#L359-L363) |
| 组件：hauntable | `MakeHauntableLaunch` 作祟弹飞 | 主模拟 | [[reference/components/hauntable#按效果选工厂]]；[调用](../../../raw/current/scripts/prefabs/floatinglantern.lua#L449) |
| Replica／同步：net_bool enablecamerafade | 写值触发 `enablecamerafadedirty`；写值端即时本地应用，客户端监听后挂 camerafade | 公共端创建、双端消费 | [netvar](../../../raw/current/scripts/prefabs/floatinglantern.lua#L404)、[客户端监听](../../../raw/current/scripts/prefabs/floatinglantern.lua#L408-L411) |
| API／事件：windchange（TheWorld） | flyoff 监听、StopFlying 移除；DoDirectionChange 按风角 ±15° 方差重设漂移方向 | 主模拟、仅飞行中 | [worldwind 推送](../../../raw/current/scripts/components/worldwind.lua#L50)、[监听](../../../raw/current/scripts/prefabs/floatinglantern.lua#L172-L176)、[方差](../../../raw/current/scripts/prefabs/floatinglantern.lua#L137-L143) |
| API／事件：entitysleep | StopFlying 后挂 `inst.Remove`：坠落中的实体休眠即删 | 主模拟、仅坠落阶段 | [挂监听](../../../raw/current/scripts/prefabs/floatinglantern.lua#L230) |
| API／数据：cattoyairborne／hide_percentage 标签 | 猫熊 PLAY_TAGS 含 cattoyairborne 会拍打玩耍；itemtile 按标签隐藏耐久百分比 | 两端可读 | [catcoonbrain](../../../raw/current/scripts/brains/catcoonbrain.lua#L24)、[itemtile](../../../raw/current/scripts/widgets/itemtile.lua#L587) |
| 关联 Prefab：globalmapicon | flyoff 生成并 TrackEntity、priority 21；分段变化落到灯档 ≥3 时移除已有图标（阈值硬编码 3；读档续飞例外见[常见陷阱](#常见陷阱与限制)） | 主模拟；地图标全员可见 | [生成](../../../raw/current/scripts/prefabs/floatinglantern.lua#L179-L181)、[移除](../../../raw/current/scripts/prefabs/floatinglantern.lua#L309-L314) |
| 关联 Prefab：floatinglanternfire | burnable 点燃时生成、随燃料分段 SetFXLevel、耗尽 Extinguish 一并移除 | 详见[火光与影子](#火光与影子) | [AddBurnFX](../../../raw/current/scripts/prefabs/floatinglantern.lua#L441) |
| 关联 Prefab：floatinglantern_shadow | 主模拟生成并父挂本体；动画由 PlaySyncedAnimation 按影子动画表同步 | 仅主模拟生成、两端渲染；`persists=false` | [生成](../../../raw/current/scripts/prefabs/floatinglantern.lua#L415-L417)、[同步](../../../raw/current/scripts/prefabs/floatinglantern.lua#L53-L75) |
| 资源：anim／音频／图标 | `floatinglantern.zip`（bank/build＋影子动画）、`yoth_2026.fsb`（inflate/deflate/place/land/floating_LP）、`floatinglantern.png` | 静态声明＋使用点 | [本体 assets](../../../raw/current/scripts/prefabs/floatinglantern.lua#L3-L7)、[fire assets](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L1-L5) |

## 放飞与熄火生命周期

1. **落地待飞**：OnDropped（丢弃）播 place＋idle_ground、构造 init 只播 idle_ground；animover（当前动画为 idle_ground 或 place）→ StartFlying → 燃料非空则 0.2 秒后 flyoff（`flyawaytask`）。未燃待飞拾回（入包成功）经 OnPickup 取消任务并停耗；待飞也可被火把类外部点燃提前耗料，点燃后燃烧期间不可再拾回（见[常见陷阱](#常见陷阱与限制)）。[OnDropped](../../../raw/current/scripts/prefabs/floatinglantern.lua#L272-L282)、[StartFlying](../../../raw/current/scripts/prefabs/floatinglantern.lua#L251-L262)、[OnPickup](../../../raw/current/scripts/prefabs/floatinglantern.lua#L284-L292)
2. **点火升空（flyoff）**：清碰撞掩码 → `StartConsuming` → `burnable:Ignite()`（生成火光 FX、show "glow"；Ignite 内部对 fueled 再次 StartConsuming，幂等；若待飞期已被外部点燃，此处 Ignite 因已 burning 直接返回、不重复副作用）→ 播 inflate＋idle_air（读档则 idle_air 随机帧、直接加 NOCLICK 不等高度门、跳过 ease-in）→ `flying=true` → updatelooper 挂 OnUpdateMotorVel → 监听 windchange → 生成 globalmapicon。[flyoff](../../../raw/current/scripts/prefabs/floatinglantern.lua#L145-L185)、[Ignite 内部](../../../raw/current/scripts/components/burnable.lua#L352-L390)
3. **飞行**：目标高度＝LEVELS[lantern_level]；水平速度向风向累积（×0.5×dt、模长封顶 1），前 4 秒 ease-in，垂直叠加正弦摆动＋perlin 抖动；高度门禁在常规飞行更新中逐级生效（见[快速判断](#快速判断)）。[OnUpdateMotorVel](../../../raw/current/scripts/prefabs/floatinglantern.lua#L106-L135)
4. **泄气降档**：fuel 分段变化 → `SetHeliumLevel(4−section)`（截断 1..4）；level≥3 移除地图标；非 POPULATING 且非 limbo 时播 deflate 动画，并在"当前动画长度 − 5 帧"的时刻才 UpdateLanternLevel（非精确动画尾）。[SetHeliumLevel](../../../raw/current/scripts/prefabs/floatinglantern.lua#L306-L327)
5. **熄火**：section≤0 → `Extinguish`（hide "glow"、移除火光）＋`persists=false`；level=4 → StopFlying：已休眠直接 Remove；否则移除 windchange 监听、挂 entitysleep→Remove、`persists=false`、播 fall_pre/fall_loop、切 OnUpdateFalling、删地图标、镜头渐隐关。[onfuelsectionchange](../../../raw/current/scripts/prefabs/floatinglantern.lua#L329-L336)、[StopFlying](../../../raw/current/scripts/prefabs/floatinglantern.lua#L223-L249)
6. **坠落与离场**：y>1 匀速 −3 下降；y≤1 → 应沉则 SinkEntity，否则 fall_pst＋落地音，动画结束后摘 NOCLICK、3 秒后重新加回、4 秒后对本体与影子各自启动 ErodeAway——默认 1 秒侵蚀渐隐完成后才实际 Remove，总离场时刻晚于该 4 秒。[OnUpdateFalling](../../../raw/current/scripts/prefabs/floatinglantern.lua#L206-L221)、[OnAnimOverFall](../../../raw/current/scripts/prefabs/floatinglantern.lua#L198-L204)、[ErodeAway](../../../raw/current/scripts/simutil.lua#L575-L597)
7. **存读档**：只存 `flying`；OnLoad 检测到 flying=true 直接 flyoff(isload=true)（start_flyoff_time 取 −4~−12，ease-in 已视为完成）；灯档位不入存档（组件 OnLoad 先恢复燃料跑分段回调、尚无地图标可删，随后续飞才生成图标）。[OnSave/OnLoad](../../../raw/current/scripts/prefabs/floatinglantern.lua#L365-L376)、[isload 分支](../../../raw/current/scripts/prefabs/floatinglantern.lua#L152-L160)

## 火光与影子

**floatinglanternfire**（伴随火 FX，独立文件承载；主归属与等级表全表见 [[reference/prefabs/fire|火焰、火光与烟雾特效族]]）：4 级火表硬编码（数值与音量见[数值表](#数值)）；实体本体无 Light 组件，光由 firefx 组件生成的子实体 `firefx_light` 承担（(0,-6,0) 偏移防高空剔除，见[数值表](#数值)）；`SetFinalOffset(3)`＋bloom 保证高空可见；`SetLevel(1)` 初始，之后由宿主 `Burnable:SetFXLevel(section, percent)` 驱动级内插值。非专用端（含客户机）挂 updatelooper PostUpdate：每帧读父级（天灯）camerafade 的当前 alpha 并 OverrideMultColour，使火光与灯体同步渐隐——专用服务器无此逻辑。[firelevels](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L16-L22)、[OnPostUpdate](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L26-L32)、[firefx 光源](../../../raw/current/scripts/components/firefx.lua#L33-L54)、[SetFXLevel](../../../raw/current/scripts/components/burnable.lua#L176-L184)

**floatinglantern_shadow**（主归属与成对动画全表见 [[reference/prefabs/lunarrift_terraformer_visual|裂隙地皮改造视觉层与河灯影层]]）：背景层（LAYER_BACKGROUND、sort 3）影子，与本体同 bank/build；`PlaySyncedAnimation`／`PushSyncedAnimation` 对影子动画表（idle_ground／inflate／fall_pst／place）播放同名 `_shadow` 动画，表外动画（如飞行 idle_air、deflate）一律 Hide——灯在空中时影子不显示，落地 fall_pst 才重新出现。客户端经 `OnEntityReplicated` 登记 `highlightchildren`（见上表影子行）。[影子动画表](../../../raw/current/scripts/prefabs/floatinglantern.lua#L16-L22)、[同步函数](../../../raw/current/scripts/prefabs/floatinglantern.lua#L53-L75)、[客户端登记](../../../raw/current/scripts/prefabs/floatinglantern.lua#L459-L465)

## 典型接入

### 调整续航与目标高度（modmain 顶层改 TUNING）

- 前提与选择：modmain.lua 顶层赋值 TUNING（mod 环境直挂 `TUNING`，其余全局走 `GLOBAL.`）；`ModManager:LoadMods()` 先于 prefab 文件载入，`lantern_levels` 在 floatinglantern.lua 载入时捕获 TUNING.FLOATINGLANTERN_LEVELS，因此顶层改值对之后所有生成实例生效。[载入顺序](../../../raw/current/scripts/main.lua#L399-L410)、[捕获点](../../../raw/current/scripts/prefabs/floatinglantern.lua#L77-L80)
- 生效与撤销：影响后续生成的全部实例（含读档重建）；示例为 4 档，替换元素值（保持 4 个）时燃料分段数与 `4−section` 换算自动跟随，无需另改。改档数（元素个数）时有两处**固定参数不联动**，需自查：地图标移除阈值硬编码 `lantern_level >= 3`（[SetHeliumLevel](../../../raw/current/scripts/prefabs/floatinglantern.lua#L309-L314)），火光 `firelevels` 固定 4 条（[floatinglanternfire.lua#L16-L22](../../../raw/current/scripts/prefabs/floatinglanternfire.lua#L16-L22)）——扩减档数需同步改这两处（或接受地图标时机与火光级别和档位错位）。

```lua
-- modmain.lua
TUNING.FLOATINGLANTERN_DURATION = TUNING.TOTAL_DAY_TIME * 4 -- 续航 2 昼夜 → 4 昼夜（TOTAL_DAY_TIME 默认 480，480×4＝1920）
TUNING.FLOATINGLANTERN_LEVELS = { 12, 9, 6, 2 }             -- 各档目标高度；档数-1 即燃料分段数
TUNING.FLOATINGLANTERN_LUNARHAIL_RATE = 17.5                -- 月雹加速减半（原 35）
```

- 调整与验证：`updatefuelrate` 每次结算读取 TUNING（无需重建实例即对新值生效）；`InitializeFuelLevel` 在实例构造时读取 DURATION。[updatefuelrate](../../../raw/current/scripts/prefabs/floatinglantern.lua#L338-L344)、[读取时机](../../../raw/current/scripts/prefabs/floatinglantern.lua#L433)

## 常见陷阱与限制

- **误区：天灯可以补燃料**：fueled.accepting 保持构造默认 false，本文件从未开启；捡起也不恢复已耗部分。MAGIC 燃料链路在此无效。[accepting 默认](../../../raw/current/scripts/components/fueled.lua#L93)、[挂载处无开启](../../../raw/current/scripts/prefabs/floatinglantern.lua#L431-L436)
- **边界：正常自动放飞链之外，落地待飞的天灯可被外部点燃提前耗料，且点燃后无法拾回**：burnable.canlight 保持默认 true（本 prefab 未禁），未燃烧（燃烧态下 canlight 标签已被摘）、已落地（非 INLIMBO）、燃料未空（无 `fueldepleted` 标签）的天灯对持火把／打火机玩家给出 LIGHT——`Lighter:Light` → `Burnable:Ignite` 即刻 `StartConsuming`（与 flyoff 同入口、幂等），耗料可能早于自动放飞。点燃后原版无"手动收回"入口：燃烧态带 `fire` 标签又无 lighter 组件／`torch` 标签，PICKUP 收集与执行双层拦截；OnPickup 是 `SetOnPutInInventoryFn` 的**入包回调**，未燃拾回入包才执行（停耗＋取消 flyawaytask——未燃时耗料本未开始，实际效果是取消放飞任务）；持有（INLIMBO）不耗料；丢弃后动画播完的 0.2 秒窗口内拾回仍可取消放飞。[canlight watcher](../../../raw/current/scripts/components/burnable.lua#L6-L10)、[fire 标签随燃烧态同步](../../../raw/current/scripts/components/burnable.lua#L12-L15)、[PICKUP 收集拦截](../../../raw/current/scripts/componentactions.lua#L479-L489)、[PICKUP 执行拒绝](../../../raw/current/scripts/actions.lua#L894-L905)、[Lighter:Light](../../../raw/current/scripts/components/lighter.lua#L18-L26)、[OnPickup 入包回调](../../../raw/current/scripts/prefabs/floatinglantern.lua#L284-L292)
- **边界：常规上升的高度门分开控制拾取和点选，读档续飞开局直接加 NOCLICK**：三档高度门是 OnUpdateMotorVel 的 if/elseif 链（每帧单选一支）：0.1 ≤ y < 1 时停浮、1 ≤ y < 8 时一次性 DeactivateLantern（摘碰撞保留 ITEMS 层＋`canbepickedup=false`）、y≥8 一次性 DeactivateClickLantern（`NOCLICK`＋镜头渐隐）；`canbepickedup=false` 不复位，`NOCLICK` 在落地动画结束后短暂解除；读档续飞（flyoff(isload)）开局直接拿 NOCLICK 不等高度门，`canbepickedup=false` 由后续满足 `1 ≤ y < 8` 的更新设置。这条禁的是 inventoryitem 拾取资格，与上一条"燃烧中 PICKUP 被拒"独立。已设置禁拾标志的天灯落地后只有 3 秒检视窗口；也无法用火把点燃——燃尽自动加 `fueldepleted` 标签，LIGHT 收集与 `Lighter:Light` 均拦（无 `burnableignorefuel` 时），火把交互只收集 LIGHT 无灭火分支，且耗尽时 burnable 已自行 Extinguish，无"灭火"入口。[高度门与 Deactivate 系列](../../../raw/current/scripts/prefabs/floatinglantern.lua#L82-L114)、[读档直接 NOCLICK](../../../raw/current/scripts/prefabs/floatinglantern.lua#L152-L160)、[fueldepleted 标签](../../../raw/current/scripts/components/fueled.lua#L74-L81)、[LIGHT 收集拦截](../../../raw/current/scripts/componentactions.lua#L2393-L2397)、[自行 Extinguish](../../../raw/current/scripts/prefabs/floatinglantern.lua#L329-L336)、[落地窗口](../../../raw/current/scripts/prefabs/floatinglantern.lua#L198-L204)
- **边界：月雹是主要威胁**：月雹 rate 加成 35×lunarhailrate（雨天仅 1.5×，两者同受无 rainimmunity 门控），出界再加 100——**满料 960、月雹满强度（lunarhailrate=1）、无雨且不出界**时 960÷(1+35×1)≈26.7 秒烧完（约 27 秒量级）；强度更低或叠加其他加成时按 updatefuelrate 的加法式另算。"Shred that paper!" 是官方注释。[updatefuelrate](../../../raw/current/scripts/prefabs/floatinglantern.lua#L338-L344)、[tuning](../../../raw/current/scripts/tuning.lua#L9357-L9359)
- **边界：耗尽不是烧毁而是泄气风化**：无 burntime／onburnt：燃料空泄气坠落，落水沉没或落地动画结束后 4 秒启动 ErodeAway（约 1 秒侵蚀渐隐后才 Remove，影子同步启动）；全程 `persists=false`，读档不会有半空灯。[DoErodeAway](../../../raw/current/scripts/prefabs/floatinglantern.lua#L191-L196)
- **边界：分段降到灯档 ≥3 时移除已有地图标；读档续飞是例外**：SetHeliumLevel 在 `lantern_level >= 3` 时移除**已有** globalmapicon（阈值硬编码 3、不随 LEVELS 档数缩放），触发点是燃料分段变化回调——正常放飞第一次进 3 档（默认四档中对应燃料分段 1，余量低于 1/3）就摘标，找空灯不能依赖小地图。读档路径相反：载入时组件 OnLoad 先于本体 OnLoad 恢复存档燃料、分段回调先跑一遍而 flyoff 未执行，**无图标可删**；随后 flyoff(isload) 对非空燃料**重新生成图标**——刚读档的 3 档飞行天灯会带标，正常继续耗尽进 4 档时摘除。[移除条件](../../../raw/current/scripts/prefabs/floatinglantern.lua#L309-L314)、[组件先于本体 OnLoad](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[fueled OnLoad 恢复燃料](../../../raw/current/scripts/components/fueled.lua#L139-L143)
- **边界：镜头渐隐是表现组件**：camerafade 双端按需挂载，master 无玩家 30 距离内直接 alpha=1；它不改玩法数值，只影响本体与火光透明度及镜头高度 lerp。[OnWallUpdate](../../../raw/current/scripts/components/camerafade.lua#L82-L139)

## 验证记录

- 源码审阅：Steam buildid 26474873。核验工厂注册、放飞／外部点燃、拾取门禁、燃料与气象、坠落与侵蚀、组件与本体读档顺序、地图标恢复、火光与影子同步、模组调参与简中名称。
- 游戏运行：未运行。未覆盖：飞行姿态／镜头渐隐／泄气与坠落动画的实际观感，雨/月雹/出界加速的实测耗时，读档续飞表现——均为源码推导。
- 修订补核：2026-11-18。`total_day_time` 在 tuning.lua 仅 local、公开键为 `TUNING.TOTAL_DAY_TIME`；mod 环境直挂 `TUNING`（mods.lua）；`fueldepleted` 标签链（fueled 燃尽加签 → componentactions LIGHT 收集拦截 → `Lighter:Light` 拦截）；`DeactivateLantern` 摘碰撞后保留 ITEMS 层（`CollidesWith(COLLISION.ITEMS)`）；`updatefuelrate` 为加法结构（1 ＋1.5×precipitationrate ＋35×lunarhailrate ＋出界 100）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；同族照明对照 [[reference/prefabs/lantern|提灯]]／[[reference/prefabs/redlantern|红灯笼]]／[[reference/prefabs/mini-boat-lantern|漂浮灯笼]]；燃料机制详见 [[reference/components/fueled]]。
