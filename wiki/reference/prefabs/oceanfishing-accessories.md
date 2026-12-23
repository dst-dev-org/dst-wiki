---
title: "海钓浮标与假饵（oceanfishingbobber.lua／oceanfishinglure.lua 注册族）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "海钓竿附属饵具两注册族：浮标系（树枝/橡胶塞/木球/椭圆/六种羽毛浮标）经 oceanfishingtackle 提供抛投数值与投射物，落水生成浮漂承载 charm 引力；假饵系（匙型/旋转亮片/隐者四款）提供 lure_data 调制引力；覆盖注册清单、三形态生命周期、装填消耗与获取途径。"
aliases: ["oceanfishingbobber_ball", "oceanfishingbobber_oval", "oceanfishingbobber_crow", "oceanfishingbobber_robin", "oceanfishingbobber_robin_winter", "oceanfishingbobber_canary", "oceanfishingbobber_goose", "oceanfishingbobber_malbatross", "oceanfishingbobber_ball_projectile", "oceanfishingbobber_oval_projectile", "oceanfishingbobber_crow_projectile", "oceanfishingbobber_robin_projectile", "oceanfishingbobber_robin_winter_projectile", "oceanfishingbobber_canary_projectile", "oceanfishingbobber_goose_projectile", "oceanfishingbobber_malbatross_projectile", "oceanfishingbobber_none_projectile", "oceanfishingbobber_twig_projectile", "oceanfishingbobber_plug_projectile", "oceanfishingbobber_ball_floater", "oceanfishingbobber_oval_floater", "oceanfishingbobber_crow_floater", "oceanfishingbobber_robin_floater", "oceanfishingbobber_robin_winter_floater", "oceanfishingbobber_canary_floater", "oceanfishingbobber_goose_floater", "oceanfishingbobber_malbatross_floater", "oceanfishingbobber_none_floater", "oceanfishingbobber_twig_floater", "oceanfishingbobber_plug_floater", "oceanfishinglure_spoon_red", "oceanfishinglure_spoon_green", "oceanfishinglure_spoon_blue", "oceanfishinglure_spinner_red", "oceanfishinglure_spinner_green", "oceanfishinglure_spinner_blue", "oceanfishinglure_hermit_rain", "oceanfishinglure_hermit_snow", "oceanfishinglure_hermit_drowsy", "oceanfishinglure_hermit_heavy", "oceanfishinglure_spoon_brown", "oceanfishinglure_spoon_yellow", "oceanfishinglure_spoon_silver", "oceanfishinglure_spinner_orange", "oceanfishinglure_spinner_yellow", "oceanfishinglure_spinner_white", "木球浮漂", "硬物浮漂", "黑羽浮漂", "红羽浮漂", "蔚蓝羽浮漂", "黄羽浮漂", "鹅羽浮漂", "邪天翁羽浮漂", "日出匙型假饵", "黄昏匙型假饵", "夜间匙型假饵", "日出旋转亮片", "黄昏旋转亮片", "夜间旋转亮片", "雨天鱼饵", "雪天鱼饵", "麻醉鱼饵", "重量级鱼饵", "浮标", "浮漂", "假饵", "鱼饵", "海钓配件", "海钓饵具"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanfishingbobber.lua", "prefabs/oceanfishinglure.lua", "prefabs/oceanfishingrod.lua", "components/oceanfishingrod.lua", "components/oceanfishingtackle.lua", "components/oceanfishinghook.lua", "components/oceanfishable.lua", "brains/oceanfishbrain.lua", "components/inventoryitemmoisture.lua", "prefabs/catcoon.lua", "brains/catcoonbrain.lua", "brains/kitcoonbrain.lua", "prefabs/twigs.lua", "prefabs/trinkets.lua", "prefabs/tacklesketch.lua", "prefabs/oceanfishableflotsam.lua", "messagebottletreasures.lua", "map/boons.lua", "prefabs/charlie_stage.lua", "prefabs/world.lua", "mods.lua", "util.lua", "containers.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 海钓浮标与假饵（oceanfishingbobber.lua／oceanfishinglure.lua 注册族）

## 快速判断

- 职责与适用：海钓竿（[[reference/prefabs/fishing-tools|fishing-tools 页]]的 `oceanfishingrod`）的附属饵具，两文件共 47 个注册（浮标系 31＋假饵系 16）。浮标决定抛投数值与落点投射物，落水后生成 `*_floater` 浮漂实体承载鱼的引力（charm）结算；假饵提供 `lure_data`（风格/时段/天气/引力）调制鱼的咬钩意愿。装备侧不重写：装填槽位、断线销毁、湿化等见 [[reference/prefabs/fishing-tools#海钓竿海洋钓鱼链|fishing-tools 海钓竿节]]，鱼偏好与咬钩 AI 见 [[reference/prefabs/ocean-fish]]。[浮标循环注册](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L316-L355)、[假饵循环注册](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L106-L120)
- 优先使用：给物品接"可当浮标/鱼饵"查 [oceanfishingtackle 接入](#典型接入)；调抛投手感查 casting_data 数值表；调引力查 lure_data 表与 [charm 公式](#引力结算与偏好)；查"哪个能拿到"看[来源](#来源)。
- 重要副作用：浮漂落水/被食会生成水花（归 [[reference/prefabs/ocean_splash_med1|海面水花族]]）；抛到陆地/虚空按 badcast 结算；装备断线时容器内浮标与假饵一起销毁。[落点分支](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L78)、[断线销毁（装备侧）](../../../raw/current/scripts/prefabs/oceanfishingrod.lua#L108-L116)
- 修改边界：本页覆盖两文件全部注册与物品侧增量；竿本体、鱼本体、鱼群 AI 的既有结论只链接不展开；`oceanfishinghook_ripple` 非网络 FX 一并登记，未展开其渲染细节。

## 注册与构造

两文件均 `return unpack(ret)` 循环注册；工厂按 `BOBBERS`／`LURES` 定义表生成（[浮标表](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L2-L16)、[假饵表](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L9-L37)）。注册名→初始化命中方式：浮标文件对每个定义注册 `<名>_projectile`／`<名>_floater` 两个非物品形态（同一 `BOBBERS` 条目数据分别经 `projectile_fn`／`floater_fn` 初始化，[展开循环](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L321-L355)），`make_inv_item` 的 8 款再注册同名物品；`oceanfishinghook_ripple` 的主归属归 [[reference/prefabs/ice_puddle|贴地与泼水 FX 族]]（本页登记关系）；假饵文件循环只注册物品本体（[假饵循环](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L106-L118)），WIP 六款同链注册、仅 `lure_data` 换 WIP 表（[WIP 定义](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L24-L31)）。

| 注册名（物品形态） | 简中名（po 核验） | casting_data / lure_data | 物品侧差异与证据 |
|---|---|---|---|
| `oceanfishingbobber_ball` | 木球浮漂 | BOBBER_BALL：抛距＋4、精度 ±0.10、角度 −20 | 三件套浮标（item＋projectile＋floater）；bank 同 `oceanfishing_bobber_ball`。 [ball 数值](../../../raw/current/scripts/tuning.lua#L271)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349035-L349037) |
| `oceanfishingbobber_oval` | 硬物浮漂 | BOBBER_OVAL：＋6、±0.10、−20 | 同上，抛距最远的可合成球类。[oval 数值](../../../raw/current/scripts/tuning.lua#L272)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349065-L349067) |
| `oceanfishingbobber_crow`／`_robin`／`_robin_winter`／`_canary` | 黑羽／红羽／蔚蓝羽／黄羽浮漂 | 各 BOBBER_CROW/ROBIN/ROBIN_WINTER/CANARY：＋4、精度 ±0.15、角度 −25 | 鸟羽浮标四款，数值全同；水花前缀 ripple、落水音同淡水钓竿。[数值](../../../raw/current/scripts/tuning.lua#L276-L279)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349040-L349077) |
| `oceanfishingbobber_goose`／`_malbatross` | 鹅羽／邪天翁羽浮漂 | BOBBER_GOOSE/MALBATROSS：＋8、精度 ±0.25、角度 −35 | 抛距最远档；水花前缀 small。[数值](../../../raw/current/scripts/tuning.lua#L280-L281)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349050-L349057) |
| `oceanfishinglure_spoon_red`／`_green`／`_blue` | 日出／黄昏／夜间匙型假饵 | SPOON_DAY/DUSK/NIGHT：charm 0.2、reel_charm 0.3、半径 4、style `spoon`、抛距＋1；时段乘数**对应档 1.0、另两档 0.3**（红＝昼 1.0／昏 0.3／夜 0.3，绿＝0.3／1.0／0.3，蓝＝0.3／0.3／1.0），非"专用时段开关" | 同 build 换 symbol 着色；scrapbook 提示按色分档。[lure 表](../../../raw/current/scripts/tuning.lua#L302-L304)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349130-L349147) |
| `oceanfishinglure_spinner_red`／`_green`／`_blue` | 日出／黄昏／夜间旋转亮片 | SPINNERBAIT_DAY/DUSK/NIGHT：charm 0.4、reel_charm 0.4、半径 5、style `spinnerbait`、抛距＋2；时段乘数同匙型三色（对应档 1.0、另两档 0.3） | 同上，引力更集中。[lure 表](../../../raw/current/scripts/tuning.lua#L307-L309)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349100-L349117) |
| `oceanfishinglure_hermit_rain`／`_snow` | 雨天／雪天鱼饵 | SPECIAL_RAIN/SNOW：charm 0.3、reel_charm 0.5、半径 5、style `special`、抛距＋1、weather 表仅目标天气 1.0，其余天气（含默认）0——非目标天气完全无引力 | 0.5 的默认乘数只作用于**无 weather 字段**的饵（默认表 OCEANFISHING_LURE_WEATHER_DEFAULT）。[lure 表](../../../raw/current/scripts/tuning.lua#L311-L312)、[默认表](../../../raw/current/scripts/tuning.lua#L320)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349080-L349097) |
| `oceanfishinglure_hermit_drowsy` | 麻醉鱼饵 | SPECIAL_DROWSY：charm 0.1、reel_charm 0.3、半径 3、`stamina_drain 1.0` | `stamina_drain` 经竿的 `GetExtraStaminaDrain` 加进鱼的体力消耗。[lure 表](../../../raw/current/scripts/tuning.lua#L313)、[消费](../../../raw/current/scripts/components/oceanfishingrod.lua#L381-L383) |
| `oceanfishinglure_hermit_heavy` | 重量级鱼饵 | SPECIAL_HEAVY：charm 0.5、reel_charm 0、半径 5、抛距＋1；唯一带 `fns.charm_mod_fn` | `heavy_charmfish`：鱼重百分比 ≥0.8 给 1，否则 0——只吸引"重鱼"。[lure 表](../../../raw/current/scripts/tuning.lua#L314)、[函数](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L4-L7)、[阈值](../../../raw/current/scripts/tuning.lua#L337) |
| `oceanfishinglure_spoon_brown/_yellow/_silver`、`oceanfishinglure_spinner_orange/_yellow/_white` | "未使用"（WIP） | SPOON_WIP／SPINNERBAIT_WIP：timeofday 三档全 0 | 同样注册本体但无配方、无生成点；时段乘数恒 0 引力恒 0。[WIP](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L24-L31)、[WIP 数值](../../../raw/current/scripts/tuning.lua#L316-L317)、[名](../../../raw/current/scripts/languages/chinese_s.po#L349110-L349155) |

无物品形态的浮标三款（`make_inv_item=false`，仅 projectile＋floater）：`oceanfishingbobber_none` 是竿的默认裸钩（无 casting_data，[默认注入](../../../raw/current/scripts/prefabs/oceanfishingrod.lua#L180)）；`_twig`／`_plug` 的物品态分别是**树枝本体**与**杂件 trinket_8（硬化橡胶塞）**——由各自工厂注入 `oceanfishingtackle`（[twigs.lua#L70-L71](../../../raw/current/scripts/prefabs/twigs.lua#L70-L71)、[trinkets.lua#L169-L171](../../../raw/current/scripts/prefabs/trinkets.lua#L169-L171)），树枝抛距＋2 精度 ±0.10 角度 −10（[BOBBER_TWIG](../../../raw/current/scripts/tuning.lua#L270)），橡胶塞＋8（[BOBBER_PLUG](../../../raw/current/scripts/tuning.lua#L273)）；trinket_17（弯曲的叉子）注入 `SPOON_SPORK` 全时段勺饵（[trinkets.lua#L75-L78](../../../raw/current/scripts/prefabs/trinkets.lua#L75-L78)）。浮标文件另注册 `oceanfishinghook_ripple`（浮漂脚下无声涟漪，非网络、`LAYER_BELOW_GROUND`，[工厂](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L289-L312)；假饵文件无 FX 注册）。

物品共同初始化：实体＋`MakeInventoryPhysics` → bank/build → `MakeInventoryFloatable("small", nil, 0.5)` → 打 `oceanfishing_bobber`（+`cattoy`）或 `oceanfishing_lure` 标签 → SetPristine → 主模拟：inspectable → oceanfishingtackle（`SetCastingData`／`SetupLure`）→ inventoryitem → stackable（40）→ `MakeHauntableLaunch`（[item_fn](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L244-L284)、[lure item_fn](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L41-L101)）。名称核验：全部 24 个物品注册的简中名经 .po `msgctxt` 定向读取核对（键见上表锚点）；WIP 六款 `msgstr` 为"未使用"；浮标/浮漂/投射物显示名经 `SetPrefabNameOverride` 统一取基础名（[投射物](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L125)、[浮漂](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L209)）。

## 关联机制导航

### 物品→投射物→浮漂：一次抛投的形态链

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：complexprojectile`（projectile） | 竿的 `Cast` 选 `oceanfishingtackle.projectile_prefab` 生成投射物（速度/重力随距离插值），挂 `projectile`／`complexprojectile`／`NOCLICK` 标签；竿皮肤经 `ApplyBobberSkin` 覆盖 symbol | 主模拟装组件；`persists=false` | [抛投](../../../raw/current/scripts/components/oceanfishingrod.lua#L77-L93)、[组件挂载](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L137-L138)、[皮肤](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L24-L32) |
| `组件：oceanfishable`（projectile＋floater） | 落水后 `SetRod(rod)` 与竿互指；`onsetrodfn` 在 rod 为 nil（停止钓鱼）时自删浮漂；浮漂 `catch_distance=2.5`、`overrideunreelratefn` 只在超出线长 3 以上才放线 | 主模拟；鱼咬钩后 `WasEatenByA` 走 `OnEaten`（水花＋音效＋Remove） | [落点接线](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L52-L55)、[OnSetRod](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L80-L84)、[OnEaten](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L86-L92)、[放线覆写](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L149-L153) |
| `组件：oceanfishinghook`（floater） | 落点把竿的 `lure_data`/`lure_fns` 存入钩子；`onwallupdate` 按线距收放浮漂物理（收线动画/张力调速） | 主模拟；`fishinghook` 标签供鱼脑寻食 | [SetLureData 调用](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L53-L55)、[收放物理](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L155-L189)、[标签](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L207) |
| `关联 Prefab：oceanfish*`（鱼） | 鱼脑以 `fishinghook` 标签找到浮漂，`TestInterest`（`lure_data.radius`）＋`UpdateInterestForFishable` 积累 charm；走近后按轮掷骰决定 EAT：首轮需 interest ≥0.2（>0.85 直接选 EAT），第 2–4 轮低于 0.2 仍按 interest 掷骰，`num_nibbles>=5` 先把兴趣标为丧失退出 | 上钩即咬走浮漂；鱼侧全部结论见 [[reference/prefabs/ocean-fish]] | [咬钩判定](../../../raw/current/scripts/brains/oceanfishbrain.lua#L118-L145)、[EAT 移交](../../../raw/current/scripts/actions.lua#L799-L807) |
| `API／数据：落点结算` | 判定顺序三条路径：入海（真实海洋格，或 `FindVirtualOceanEntity` 虚拟海洋如龙虾池）生成 floater＋SetRod＋`SetLureData`＋水花，`startfishinginvirtualocean` **只在存在虚拟海洋实体时推送**（普通海面不推）；陆地（`IsPassableAtPoint`）`StopFishing("badcast")`，生成无组件浮漂 1 秒后消蚀；虚空（其余）同样先 `StopFishing("badcast")` 再只生成 `splash_ocean` | 两端都先停竿结算，差别只在浮漂生成 | [分支](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L77)、[[reference/prefabs/splash|落水水花]] |

### 引力结算与偏好

`oceanfishinghook:_ClacCharm(fish)`＝`(charm + reel_charm×reel_mod) × 新鲜度 × 时段 × 鱼偏好 × 天气 × charm_mod_fn`：`reel_mod` 在浮漂被拖动时置 1、静止后每次更新 `Lerp(reel_mod, 0, dt/2)` 逐步衰减（按帧渐进，不是"2 秒整段截断"）；新鲜度项读浮漂自身 perishable（浮漂未挂该组件，恒为 1）；时段取 `timeofday[当前档]`；鱼偏好按 style 查 `TUNING.OCEANFISH_LURE_PREFERENCE`（无偏好表则 1，有表而 style 不符则 0）；天气项在饵带 `weather` 字段时取当前天气键（隐者雨/雪饵非目标天气为 0，完全无引力），不带时回落默认表 `OCEANFISHING_LURE_WEATHER_DEFAULT`（默认 1.0、雨/雪 0.5）；`charm_mod_fn` 仅重量级鱼饵携带。兴趣值首次进入半径**直接赋值** interest＝charm（时段／偏好等乘数已折算在内），此后每次更新累加 charm×0.2，≤0 失去兴趣；`OCEANFISH_MIN_INTEREST_TO_BITE`＝0.2 **只约束首轮**：首轮 interest ≥0.2 才按 interest 掷骰（>0.85 直接选 EAT），第 2–4 轮低于 0.2 仍可按 interest 掷骰，第 5 次（`num_nibbles>=5`）先把兴趣标为丧失退出。按偏好举例：亮片饵 charm 0.4 对 `spinnerbait` 偏好 1.0 的鱼首轮 0.4 直接进掷骰；裸钩 charm 0.1 是 TUNING 基础值，各鱼 `hook` 偏好 0.25 再折算——首轮仅 0.025、每轮累加 0.005，过不了首轮线；勺饵 charm 0.2 在匹配时段（乘数 1.0）、晴天且 reel_mod=0 时：对偏好 1.0 的鱼首轮恰 0.2 过线进掷骰，对偏好 0.5 的鱼只有 0.1、首轮进不了掷骰，对偏好 0 的鱼恒无兴趣。鱼侧偏好数值与全鱼种对照见 [[reference/prefabs/ocean-fish]]，此处只列物品侧字段来源。[公式](../../../raw/current/scripts/components/oceanfishinghook.lua#L31-L46)、[兴趣积累](../../../raw/current/scripts/components/oceanfishinghook.lua#L60-L71)、[reel_mod](../../../raw/current/scripts/components/oceanfishinghook.lua#L73-L81)、[半径判定](../../../raw/current/scripts/components/oceanfishinghook.lua#L83-L86)、[咬钩判定](../../../raw/current/scripts/brains/oceanfishbrain.lua#L118-L145)、[裸钩基础值](../../../raw/current/scripts/tuning.lua#L294)、[偏好表](../../../raw/current/scripts/tuning.lua#L322-L334)、[默认天气表](../../../raw/current/scripts/tuning.lua#L320)、[兴趣线常量](../../../raw/current/scripts/tuning.lua#L334)

### 装填与数据流（与竿的交接）

- **槽位与动作**：竿容器槽 1 收 `oceanfishing_bobber` 标签、槽 2 收 `oceanfishing_lure` 标签，不接受堆叠；装备开容器后对饵具给 `CHANGE_TACKLE`（右键装入，已在槽内则卸下）——候选取组件 `oceanfishingtackle`＋竿的 `accepts_oceanfishingtackle` 标签。[容器与 itemtestfn](../../../raw/current/scripts/containers.lua#L1318-L1346)、[候选](../../../raw/current/scripts/componentactions.lua#L2833-L2840)、[动作定义](../../../raw/current/scripts/actions.lua#L423)、[动作执行](../../../raw/current/scripts/actions.lua#L1451-L1476)
- **数值合成**：竿 `Cast` 时 `_CacheTackleData` 把 casting_base＋浮标 casting_data＋lure_data.dist_max 逐键相加为本次抛投数据，并取浮标的 `projectile_prefab`；lure 缺省时用裸钩 HOOK。抛距等数值含义见 [[reference/prefabs/fishing-tools#注册与构造|fishing-tools 数值区]]。[合成](../../../raw/current/scripts/components/oceanfishingrod.lua#L139-L151)、[取投射物](../../../raw/current/scripts/components/oceanfishingrod.lua#L147)、[落点计算](../../../raw/current/scripts/components/oceanfishingrod.lua#L153-L166)、[裸钩默认](../../../raw/current/scripts/tuning.lua#L294)
- **消耗**：浮标与四款隐者假饵均**非一次性**（`single_use` 未设），成功收线保留；一次性语义只用于食物饵（seeds/浆果/蔬菜/变质食物，在各自文件注入）；断线/超距/中鱼被打断时容器内容整体销毁（装备侧结论，[[reference/prefabs/fishing-tools#常见陷阱与限制|fishing-tools 陷阱]]）；钩到浮漂且浮漂处于海洋格（`Map:IsOceanAtPoint`）时，槽内饵具 `MakeMoistureAtLeast` 湿化至 75（下限：已有更高湿度不降）（[OnHookedSomething](../../../raw/current/scripts/prefabs/oceanfishingrod.lua#L118-L135)、[写入语义](../../../raw/current/scripts/components/inventoryitemmoisture.lua#L133-L141)、[单次消耗判定](../../../raw/current/scripts/components/oceanfishingtackle.lua#L29-L31)）
- **假饵外观**：落水浮漂的饵头 symbol 由 `lure_setup.build/symbol` 覆盖（[Cast](../../../raw/current/scripts/components/oceanfishingrod.lua#L177-L179)）。

## 来源

- **配方**（[recipes.lua#L645-L664](../../../raw/current/scripts/recipes.lua#L645-L664)）：球/椭圆浮标与六款勺/亮片饵为 `TECH.FISHING_ONE`——在钓具容器（tacklestation，官方名"钓具容器"）原型即可制作（其 prototyper 树给 `FISHING=1`，[树](../../../raw/current/scripts/tuning.lua#L1399-L1401)、[科技常量](../../../raw/current/scripts/constants.lua#L1290)）；四款隐者饵为 `TECH.LOST`（饼干切割壳 1＋对应材料 1），通用蓝图池排除该级配方。材料：球浮标 log 1、椭圆浮木 1、鸟羽浮标对应羽毛 1、勺饵燧石 2＋对应蘑菇 1、亮片饵燧石 1＋蘑菇 1＋牛毛 1。
- **广告图（tacklesketch）**：tacklesketch 文件注册 12 种具名"广告"（8 款浮标＋4 款隐者饵，[SKETCHES 表](../../../raw/current/scripts/prefabs/tacklesketch.lua#L7-L21)），读取即经 teacher 组件解锁配方。生成点分三类：漂浮物给乌鸦羽广告图（权重 1.0，[flotsam 权重表](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L38-L49)）；四款隐者饵广告图由隐士蟹重鱼委托奖励发放（见下）；其余 5 款鸟类广告图本版无生成点（[world.lua 标注 deprecated](../../../raw/current/scripts/prefabs/world.lua#L241-L247)，仅旧档兼容）。广告的机制与纸类消耗对照见 [[reference/prefabs/sketches|雕塑草图与钓具广告]]。
- **隐士蟹商店**：黑/红/蔚蓝/黄羽浮标在商店 3 级、四款隐者饵 5 级、鹅羽/邪天翁羽浮标 7 级，均以空瓶换实物（[hermitshop 配方](../../../raw/current/scripts/recipes.lua#L936-L946)）。
- **隐士蟹重鱼委托**：上交四条指定重鱼（`oceanfish_small_6_inv`/`_7_inv`/`_8_inv`、`oceanfish_medium_8_inv`）且鱼重百分比 ≥0.70（`TUNING.HERMITCRAB.HEAVY_FISH_THRESHHOLD`）时，经 `dospecialfish` 记入额外奖励，对应隐者饵广告图（麻醉/雨天/重量级/雪天）由 `extrarewardcheck` 实发给委托人。[门槛与登记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L263-L281)、[实发](../../../raw/current/scripts/prefabs/hermitcrab.lua#L805-L813)、[阈值](../../../raw/current/scripts/tuning.lua#L5531)
- **漂浮物**：球/椭圆浮标权重 1、勺/亮片饵各 1/3（[flotsam 权重表](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L38-L49)）；杂件权重表含橡胶塞（trinket_8）与叉勺（trinket_17）各 0.20（[同表](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L28-L36)）。
- **漂流瓶宝藏（fisher 型）**：保底海钓竿＋蔚蓝羽浮标 2–5＋黄昏匙型饵 1–4＋重量级鱼饵 0–2（[messagebottletreasures.lua#L85-L101](../../../raw/current/scripts/messagebottletreasures.lua#L85-L101)）。
- **地图祝福（FishingBoon）**：小祝福布局给竿＋随机勺/亮片饵＋随机（橡胶塞/球/椭圆/黑羽/红羽）（[boons.lua#L92-L100](../../../raw/current/scripts/map/boons.lua#L92-L100)）。
- **剧场奖励池**：查理舞台"渔夫"剧目与树篱猎犬死亡奖励同池：竿＋球浮标＋日出勺饵（[charlie_stage.lua#L157](../../../raw/current/scripts/prefabs/charlie_stage.lua#L157)、[hound.lua#L885](../../../raw/current/scripts/prefabs/hound.lua#L885)）。
- **B15 复查**：获取入口除配方外有漂浮物/宝藏/祝福/商店/剧场五类（另有广告图类配方入口：漂浮物给 crow 广告图、隐士重鱼委托发四款隐者饵广告图），"配方是唯一入口"在本族不成立；WIP 六款假饵确无任何入口。

## 典型接入

### 给已有物品接海钓浮标能力

- 前提与选择：`modmain.lua`；给已有物品加浮标能力时选 postinit——与树枝/橡胶塞同模式：打标签（进槽判定）＋挂 `oceanfishingtackle`（数值与投射物）。
- 生效与撤销：随实体构造常驻；标签打在 pristine 前后均可（客户端槽位判定读标签），组件仅主模拟；不生成 floater/prefab 时也可引用现成投射物注册名。
- 原版依据：槽位判定按标签（[itemtestfn](../../../raw/current/scripts/containers.lua#L1342-L1346)）；casting_data 逐键叠加进抛投计算（[合成](../../../raw/current/scripts/components/oceanfishingrod.lua#L139-L151)）；mod env 不直供 `TheWorld`（直供 `TUNING`／`WORLD_TILES`，经 `GLOBAL` 暴露 `_G`），示例从 `GLOBAL.TheWorld` 取当前世界（[mod env](../../../raw/current/scripts/mods.lua#L258-L292)、[setfenv](../../../raw/current/scripts/util.lua#L788-L795)）。

```lua
-- modmain.lua：给痒痒挠（trinket_20）接浮标能力，数值同硬化橡胶塞
AddPrefabPostInit("trinket_20", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        inst:AddTag("oceanfishing_bobber")
        return
    end
    inst:AddTag("oceanfishing_bobber")
    inst:AddComponent("oceanfishingtackle")
    inst.components.oceanfishingtackle:SetCastingData(
        TUNING.OCEANFISHING_TACKLE.BOBBER_PLUG,   -- 抛距 +8、精度 ±0.10、角度 -10
        "oceanfishingbobber_plug_projectile"       -- 复用原版投射物形态
    )
end)
```

- 调整与验证：`SetCastingData(data, projectile_prefab)` 两参缺一不可，投射物名必须是已注册 prefab；客户端最大抛距读 replica 缓存，itemget/itemlose 时自动刷新（[UpdateClientMaxCastDistance](../../../raw/current/scripts/components/oceanfishingrod.lua#L129-L137)）；想要独立外观需自建 `<名>_projectile`／`<名>_floater` 三件套（工厂形态见[注册与构造](#注册与构造)）；运行验证未做（本页 validation=source-reviewed）。

## 常见陷阱与限制

- **`oceanfishingbobber_none`／`_twig`／`_plug` 没有物品形态**：`make_inv_item=false`，"树枝浮标"和"橡胶塞浮标"是树枝/杂件本体经 oceanfishingtackle 注入的**能力**，不是独立物品；复刻时别找 `oceanfishingbobber_twig` 实物。[BOBBERS 表](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L2-L16)
- **浮漂不是持久实体**：floater `persists=false`、随竿停即删、被鱼咬即删、断线随容器销毁；存档恢复只靠重新抛投。[OnSetRod](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L80-L84)
- **投到陆地会"消蚀"而非回收**：badcast 分支生成的浮漂移除组件后 1 秒 `ErodeAway`；竿侧不销毁容器内容（`StopFishing("badcast")` 未传 lost_tackle），浮标假饵仍在竿上。[分支](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L61-L70)
- **WIP 六款假饵是"零引力"注册**：timeofday 全 0 使 `_ClacCharm` 乘数恒 0，即便代码生成也钓不到鱼；`msgstr` 为"未使用"，页面与索引不应把它们当可用饵。[WIP 数值](../../../raw/current/scripts/tuning.lua#L316-L317)、[公式](../../../raw/current/scripts/components/oceanfishinghook.lua#L39)
- **隐者饵的天气/重鱼门禁在公式侧**：雨天/雪天饵在非目标天气乘数为 0（weather.default=0.0），完全无引力；无 weather 字段的饵吃默认表：晴 1.0、雨/雪 0.5；重量级鱼饵对体重百分比 <0.8 的鱼 charm_mod_fn 返回 0，完全无效。判定"哪个饵对哪条鱼有用"要同时看鱼偏好表（[[reference/prefabs/ocean-fish]]）。[公式](../../../raw/current/scripts/components/oceanfishinghook.lua#L34-L42)、[heavy 函数](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L4-L7)
- **边界**：假饵与浮标物品均**无 burnable／fuel**，不可点燃也不作燃料，仅可作祟（[浮标组件区](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L271-L281)、[假饵组件区](../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L88-L98)）；浮标 `cattoy` 标签的猫类消费三路：递给大浣猫按收礼处理（狸猫无收礼路径，[收礼判定与消耗](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L301)）；放在可通行地面则成为猫的玩耍候选——大浣猫按 `CATCOON_TARGET_DIST`＝25 找 `IsOnPassablePoint` 的可见候选（`cattoy` 等标签、自身非 busy）走 `CATPLAYGROUND`，玩耍即暂移匹配标签、30 秒后恢复（[catcoonbrain 地面玩耍](../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L60)）；狸猫同样按 `cattoy` 标签接纳浮标——4 单位内、处于可通行点、满足猫窝距离与状态条件的候选（原版木球浮漂可作反例）排入 `CATPLAYGROUND`，先暂移标签并排 30 秒恢复（[kitcoonbrain 地面查找与排程](../../../raw/current/scripts/brains/kitcoonbrain.lua#L196-L230)、[浮标标签](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L244-L269)，黑旗页同口径）；这三条之外无其余消费链；`scrapbook_specialinfo`（FLOAT／LURERAIN 等）只是采集册提示文案入口，不改变机制。

## 验证记录

- 源码审阅：2026-11-11，steam-buildid:26474873。逐行实读 `oceanfishingbobber.lua`（356 行）与 `oceanfishinglure.lua`（121 行）全文件，注册清单按循环实读枚举（浮标系 31＝11×2＋8 物品＋1 FX，假饵系 16）；定向核验 oceanfishingrod（prefab＋component）交接函数、oceanfishingtackle/hook/fishable 组件、containers.lua 槽位、componentactions CHANGE_TACKLE 候选、actions.lua 动作、twigs/trinkets/tacklesketch 注入点、flotsam/bottle/boon/剧场/商店五类来源、tuning 全部相关表；.po 24 个名称键经 msgctxt 定向读取核对。竿装备侧、鱼偏好全表、鱼群 AI 未展开（链接既有页）；未运行游戏。
- complex 选档理由：两类变体族（11 浮标定义×三形态＋16 假饵）与"数值合成→投射物→浮漂→鱼咬"多阶段生命周期需整体对照表才可读，非因篇幅超限升档。
- 游戏运行：未运行。
- 结构检查：未执行（交付时由主代理按需运行）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[reference/prefabs/fishing-tools|钓鱼与水上工具族]]、[[reference/prefabs/ocean-fish|海鱼]]、[[index/reference/prefabs/index|Prefab 索引]]。
