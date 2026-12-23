---
title: "信号弹（miniflare，附属地图标 miniflare_minimap）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版信号弹 miniflare：丢弃地上、用火把等 lighter 点燃或被火焰引燃后播放 fire 动画，动画结束即引爆——偏移点逐玩家条件播报（30 秒冷却与 megaflare 共享）、生成 1 个 15 秒地图标、向世界广播 miniflare_detonated（启用的秃鹫刷新点与绕飞变异秃鹫共享至多 1 个命中名额，可能为零）；自身 heatoutput=0 不传播火焰、不造成燃烧伤害。TECH.NONE 基础配方（树枝＋采下的草＋硝石），也是敌对信号弹 megaflare 的材料件。"
aliases: ["miniflare", "信号弹", "Flare", "小型信号弹", "miniflare_minimap", "miniflare_placer"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/miniflare.lua", "prefabs/megaflare.lua", "components/burnable.lua", "components/propagator.lua", "components/lighter.lua", "standardcomponents.lua", "componentactions.lua", "simutil.lua", "components/childspawner.lua", "prefabs/buzzardspawner.lua", "components/mutatedbuzzardcircler.lua", "map/layouts.lua", "map/static_layouts/abandonedwarf.lua", "widgets/flareover.lua", "recipes.lua", "recipes_filter.lua", "tuning.lua", "languages/chinese_s.po", "prefabutil.lua", "prefabs/globalmapicon.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 信号弹（miniflare，附属地图标 miniflare_minimap）

## 快速判断

- 职责与适用：`prefabs/miniflare.lua` 同文件注册三件——物品本体 `miniflare`、地图标实体 `miniflare_minimap`、放置预览 `miniflare_placer`（注册但脚本内无使用点）。定位是入门级信号弹：TECH.NONE 即可合成，引爆后主要用来引秃鹫响应（启用的刷新点与绕飞变异秃鹫共享至多 1 个名额、可能为零），也是 [[reference/prefabs/megaflare|敌对信号弹 megaflare]] 的材料件；两者工厂结构、点燃/引爆链与 HUD 表现同构（各自文件各有一份 local 工厂，非共享实现），共用 `TUNING.MINIFLARE` 表。[注册](../../../raw/current/scripts/prefabs/miniflare.lua#L219-L221)
- 优先使用：改点燃/引爆读[点燃与引爆](#点燃与引爆)；查引爆响应读[引爆效果与消费者](#引爆效果与消费者)；改 HUD/音效读[HUD 与音效](#hud-与音效)；与 megaflare 的差异对照读[与 megaflare 的差异](#与-megaflare-的差异)。
- 重要副作用：点燃即 `persists=false` 不再存档并停止休眠；引爆向 TheWorld 广播 `miniflare_detonated`（data 含 sourcept／pt／igniter），本体随即 Remove——一次性消耗品。[on_ignite](../../../raw/current/scripts/prefabs/miniflare.lua#L155-L167)、[引爆](../../../raw/current/scripts/prefabs/miniflare.lua#L119-L153)
- 修改边界：标签与 floater 在 `SetPristine` 前设置，物品组件、引爆广播与全局地图代理由主模拟处理。地图标在公共构造阶段安排 HUD 和音效，接收端有本地 `ThePlayer` 才执行表现。[地图标分界](../../../raw/current/scripts/prefabs/miniflare.lua#L86-L117)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `miniflare` | `flare_fn()` 直接构造 | 物品：bank/build `flare`；`MakeInventoryFloatable(inst, "large", nil, {0.65, 0.4, 0.65})`——scale 为第四参（缩放向量）；标签 `donotautopick`；主模拟挂 tradable／inspectable／inventoryitem／burnable（SetOnIgniteFn）＋`MakeSmallPropagator` 后 `heatoutput=0`、`damages=false`＋`MakeHauntableLaunch`；[工厂](../../../raw/current/scripts/prefabs/miniflare.lua#L174-L217) |
| `miniflare_minimap` | `flare_minimap()` 建网络、地图图标和声源；公共端零延时运行 HUD 回调，主模拟另排地图代理任务且不存档 | 初始为雾上 `flare.png`，优先级 21、不缓存、不休眠；近处地图实体和公开 `globalmapicon` 每 0.35 秒一道换图，代理随跟踪标记移除。[构造](../../../raw/current/scripts/prefabs/miniflare.lua#L86-L117) [代理与轮换](../../../raw/current/scripts/prefabs/miniflare.lua#L64-L84) [[reference/prefabs/runtime-global-map-icons#基础图标绑定与查询|地图代理]] [跟踪与清理](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29) |
| `miniflare_placer` | `MakePlacer("miniflare_placer", "flare", "flare", "idle")` → `Prefab(name, fn)` | 非联网、不存档，挂 `placer` 组件并循环播放 idle。[命名调用](../../../raw/current/scripts/prefabs/miniflare.lua#L220) [工厂](../../../raw/current/scripts/prefabutil.lua#L1-L64) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.MINIFLARE`＝信号弹（Flare）。[名称](../../../raw/current/scripts/languages/chinese_s.po#L348245-L348247)
地图标的名称覆盖键为 `MINIFLARE`，显示名来源为「信号弹」。附属注册没有各自的简中 `STRINGS.NAMES` 键。[地图标构造](../../../raw/current/scripts/prefabs/miniflare.lua#L86-L117) [覆盖键译文](../../../raw/current/scripts/languages/chinese_s.po#L348245-L348247)

数值（[TUNING.MINIFLARE 表](../../../raw/current/scripts/tuning.lua#L4068-L4081)，与 megaflare 共用；各键含义见 [[reference/prefabs/megaflare#注册与构造|megaflare 数值表]]）：TIME=15、HUD_INDICATOR_TIME=8、ANIM_SWAP_TIME=0.35、OFFSHOOT_RADIUS=30、SPEECH_MIN_DISTANCE_SQ=30²、CHANCE_TO_NOTICE=0.25（逐玩家掷 `math.random()>0.25`，约 75% 播报）、NEXT_NOTICE_DELAY=30（每玩家冷却，仅实际播报才排；字段与 megaflare 共用）、HUD_MAX_DISTANCE_SQ=35²、FAR_AUDIO_GATE_DISTANCE_SQ=200²、BASE_VOLUME=0.3。

## 获取途径

| 途径 | 证据 |
|---|---|
| 配方：twigs 1＋cutgrass 1＋nitre 1，`TECH.NONE`，归 TOOLS 制作过滤器 | [配方](../../../raw/current/scripts/recipes.lua#L405)、[TOOLS 过滤器](../../../raw/current/scripts/recipes_filter.lua#L892)、[条目](../../../raw/current/scripts/recipes_filter.lua#L928) |
| 海洋布景：AbandonedWarf1/2/3 静态布局（Ocean 组）对象含 `type="miniflare"`，经 map/layouts.lua 注册；脚本内无 `SpawnPrefab("miniflare")` 生成点，布局按关卡数据引用 | [布局注册](../../../raw/current/scripts/map/layouts.lua#L1056-L1071)、[对象示例](../../../raw/current/scripts/map/static_layouts/abandonedwarf.lua#L62-L68) |

## 点燃与引爆

点燃途径（都走 `Burnable:Ignite`）：① 持火把/打火机右键——burnable 组件添加时经 Class watcher 自动加 `canlight` 标签（未燃烧时），componentactions 据此收集 LIGHT，`Lighter:Light` 调 `burnable:Ignite(nil, lighter, doer)`；② 火焰热传播——`MakeSmallPropagator` 的 `acceptsheat=true`、flashpoint 5–10；本 prefab 把 `heatoutput` 置 0、`damages` 置 false，**燃烧的信号弹不会引燃周围、不造成燃烧伤害**；③ 其余通用点燃源同样经 Ignite 入口。[canlight watcher](../../../raw/current/scripts/components/burnable.lua#L8-L17)、[右键收集](../../../raw/current/scripts/componentactions.lua#L2395-L2399)、[Lighter:Light](../../../raw/current/scripts/components/lighter.lua#L18-L26)、[propagator 配置](../../../raw/current/scripts/standardcomponents.lua#L202-L215)、[置零](../../../raw/current/scripts/prefabs/miniflare.lua#L206-L208)

引爆链（[on_ignite](../../../raw/current/scripts/prefabs/miniflare.lua#L155-L167) → [on_ignite_over](../../../raw/current/scripts/prefabs/miniflare.lua#L119-L153)）：

1. 点燃瞬间：`persists=false`、`SetCanSleep(false)`、记录 `flare_igniter`（doer 优先）、播 `fire` 动画（火焰视觉即本体动画，无 burnable FX）、播 launch 音效、监听 animover。burnable 无 burntime，不会自行烧毁。
2. fire 动画播完：以信号弹原位置为中心随机取偏移点作为 `pt`——半径在 −30..30 均匀取值再乘均匀方向角（负半径等效镜像方向），即径向距离均匀 0–30、角度均匀，落点分布中心更密，不是面积均匀圆盘。
3. 逐玩家条件播报：对每名玩家依次判定——无播报冷却（`_miniflareannouncedelay`）→ `math.random()>0.25`（约 75%）→ 距偏移点距离平方 >30²（严格大于）；三者都过才说 `ANNOUNCE_FLARE_SEEN` 并排 30 秒冷却，未播报（含距离不足或未掷中）不排冷却。冷却字段与 megaflare 共用，30 秒跨两弹共享。
4. 地标：在偏移点 `pt` 生成 1 个 `miniflare_minimap`，15 秒后 Remove——仅 1 个实体，爆响无需去重冷却。
5. 广播 `miniflare_detonated`（`sourcept`=信号弹位置、`pt`=偏移点、`igniter`=点燃者若仍有效）后本体 Remove；`data.hit_num_buzzards` 计数随 data 表在 buzzardspawner 与变异秃鹫监听者间共享，合计**至多 1 个名额、可能为零**——刷新点启用且 `SpawnChild` 真正产出秃鹫才记数（门禁不过即停），变异监听则收到事件即占名额、延时任务里才复查自家秃鹫是否仍在。

## 引爆效果与消费者

本表"爆点"均指 `sourcept`（信号弹原位置）；偏移点 `pt` 仅用于播报、地标与 HUD。

| 消费者（监听 `miniflare_detonated`） | 触发条件与效果 | 证据 |
|---|---|---|
| buzzardspawner（秃鹫刷新点） | 先把缺失的共享计数补为 0。`TUNING.BUZZARDSPAWNER_ENABLED` 开启、有 `sourcept`、距该原点不超过 25 且共享计数 <1 → 反复 `childspawner:SpawnChild(igniter)` 直至拿到 1 只或失败；SpawnChild 有门禁（igniter 无敌即拒；刷新点实体须有效、childreninside>0、未休眠或允许离屏生成、未死亡、canspawnfn 通过）——**只有真正生成出 child 才记数**，门禁不过或无可用额度时一只都落不了（生成后竖直偏移 ±7.5）；仅刷新点实体唤醒时监听 | [监听工厂](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L163-L184)、[注册/唤醒](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L186-L210)、[SpawnChild 门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[CanSpawn](../../../raw/current/scripts/components/childspawner.lua#L721-L727)、[距离](../../../raw/current/scripts/tuning.lua#L9111) |
| mutatedbuzzardcircler（绕飞变异秃鹫） | 每只绕飞秃鹫（circler 实体）独立监听：距 `sourcept` 不超过 25 且共享计数未满 → **先占名额**（收到事件即计数 +1），0.2–1 秒延时任务里才复查自家 `inst.buzzard` 仍在才传送俯冲（到爆点与自身中点、高度 30±7.5、进 `fall`）——若期间秃鹫已失效，名额已占、无秃鹫落下；计数与 buzzardspawner 共享 | [监听](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L28-L57)、[注册](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L85-L89) |

本事件无 deerclops／pirates／walrus／mutatedbuzzardmanager 监听（检索 `miniflare_detonated` 仅上述两处，检索范围 raw/current/scripts）——引大型事件需升级到 [[reference/prefabs/megaflare|敌对信号弹]]。

## HUD 与音效

有本地 ThePlayer 的端（含有本地玩家的主机，由 `miniflare_minimap` 实体生成时触发。覆盖层与指示器分支还要求 `ThePlayer.HUD` 非空——无 HUD 的端两者都不出显示，爆响只要 ThePlayer 存在就照播）：

- 距地标实体（在偏移点 pt）距离平方**严格 <35²**（等于 35² 走指示器分支）：`PushEvent("startflareoverlay")`（无染色数据）——FlareOver 显示全屏覆盖图：未传 data 时不调 `SetTint`，**不重置已有 tint**（此前 megaflare 覆盖层留下的染色会保留），仅把内部 alpha 重置为 1 重新进入衰减；内部 alpha 每帧乘 `(1−0.5×dt)`（乘法衰减——0.5 是衰减系数，不是每秒线性减 0.5）：内部 >0.5 期间显示 fade alpha 恒为 1（全强度），内部 ≤0.5 后显示值＝内部/0.5（随内部衰减从 1 线性映射到 0），内部 ≤0.01 隐藏并停止更新。乘法衰减下两段时长不等（连续近似下内部 1→0.5 约 1.4 秒、0.5→0.01 约 7.8 秒，推导自 α(t)=e^(−0.5t)）。[show_flare_hud](../../../raw/current/scripts/prefabs/miniflare.lua#L37-L62)、[HUD 门](../../../raw/current/scripts/prefabs/miniflare.lua#L40-L51)、[StartFlare](../../../raw/current/scripts/widgets/flareover.lua#L27-L35)、[OnUpdate 衰减](../../../raw/current/scripts/widgets/flareover.lua#L37-L51)
- ≥35²：目标指示器 `avatar_miniflare.tex`，8 秒或实体移除时撤下。[SetupHudIndicator](../../../raw/current/scripts/prefabs/miniflare.lua#L31-L35)
- 爆响 `turnoftides/common/together/miniflare/explode`：音量按 ThePlayer 到地标实体的距离平方取值——>200² 固定 0.3；35²–200² 间按距离平方在 [35², 200²] 区间线性插值（35² 处 1.0 → 200² 处 0.3）；≤35² 固定 1.0。与 megaflare 同表不同点：无 `_megaflarecooldown`——单地标实体本就只触发一次。[音量门](../../../raw/current/scripts/prefabs/miniflare.lua#L53-L60)

## 与 megaflare 的差异

| 维度 | miniflare | megaflare |
|---|---|---|
| 配方 | twigs＋cutgrass＋nitre（TECH.NONE） | miniflare×3＋glommerfuel（[recipes.lua#L406](../../../raw/current/scripts/recipes.lua#L406)） |
| 动画资产 | bank/build `flare`；另声明 `flare_water.zip`（脚本内无引用点，浮水由本体 "float" 动画与 floater FX 承担） | bank/build `flare_large`（[声明](../../../raw/current/scripts/prefabs/megaflare.lua#L1-L5)） |
| 引爆地图标 | 1 个，位置在偏移点 pt | 3 个，在偏移点 pt 周围 (+10,0)/(0,+10)/(−5,−5)（[megaflare.lua#L147-L168](../../../raw/current/scripts/prefabs/megaflare.lua#L147-L168)） |
| 覆盖层染色 | 无 data——flareover 不调 SetTint，保留已有 tint | `{r=1,g=0.6,b=0.6}`，每次触发 SetTint 重置（[megaflare.lua#L50](../../../raw/current/scripts/prefabs/megaflare.lua#L50)、[flareover.lua#L32-L34](../../../raw/current/scripts/widgets/flareover.lua#L32-L34)） |
| 爆响 | `turnoftides/common/together/miniflare/explode`，无冷却 | `wickerbottom_rework/megaflare/explode`＋0.1 秒每玩家冷却 |
| 播报文案 | `ANNOUNCE_FLARE_SEEN` | `ANNOUNCE_MEGA_FLARE_SEEN` |
| 秃鹫上限 | 两系统合计至多 1 个名额（可能为零） | 两系统合计至多 5 个名额（可能为零）（[buzzardspawner.lua#L184](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L184)） |
| 大型事件监听 | 无 | 独眼鹿／海盗／海象狩猎队／变异秃鹫迁移 |

## 常见陷阱与限制

- **边界：偏移点与消费者判定点不同**：偏移半径 30 内的随机偏移点 `pt` 只用于播报、地标与 HUD；秃鹫类消费者（刷新点与绕飞个体）以自身到信号弹原位置 `sourcept` 的距离平方作 25² 判定（刷新点还须开启 `TUNING.BUZZARDSPAWNER_ENABLED`），判定圈中心即信号弹本身——贴着信号弹落点恰在圈内，偏移点处反而可能出圈（最远偏 30）；预测秃鹫响应要看信号弹落点周围 25 距离内启用的刷新点及独立监听的绕飞个体，而非偏移点。[偏移](../../../raw/current/scripts/prefabs/miniflare.lua#L122-L126)、[刷新点判定](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L166-L167)、[绕飞个体判定](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L31)
- **边界：点燃后无法挽回**：`persists=false` 即刻生效，读档丢失已点燃未爆的信号弹。[on_ignite](../../../raw/current/scripts/prefabs/miniflare.lua#L155-L167)
- **边界：信号弹不是火源**：`heatoutput=0`、`damages=false`；`donotautopick` 让自动拾取过滤器跳过，需手动捡。[propagator 置零](../../../raw/current/scripts/prefabs/miniflare.lua#L206-L208)、[拾取过滤](../../../raw/current/scripts/simutil.lua#L406-L418)
- **放置预览的创建条件**：两弹的原版配方没有提供 placer，物品工厂未挂 deployable；全脚本 Lua 对本预览注册名的精确检索只命中命名调用。[配方](../../../raw/current/scripts/recipes.lua#L405-L406) [物品工厂](../../../raw/current/scripts/prefabs/miniflare.lua#L174-L217) [注册](../../../raw/current/scripts/prefabs/miniflare.lua#L220)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。信号弹引爆后仅启用的普通秃鹫刷新点尝试放出，与变异绕飞个体共享至多 1 个名额。仅静态核对，未实机测试。
- 源码审阅：2026-11-18，Steam buildid 26474873。核验 miniflare.lua 全文（三注册、工厂分界、点燃/引爆/HUD/地图标全链）；burnable canlight watcher、lighter、propagator 配置、componentactions LIGHT 收集、simutil 拾取过滤、flareover 组件；两类消费者（buzzardspawner、mutatedbuzzardcircler）；`miniflare_detonated` 全域监听检索（仅两处）；tuning MINIFLARE 表与 BUZZARDSPAWNER_FLARE_HIT_DIST_SQ；recipes/recipes_filter 获取链与 AbandonedWarf 布局注册；po 名称。megaflare 差异列引用同版已核验 megaflare.lua 区段。
- 游戏运行：未运行。未覆盖：fire 动画时长与引爆间隔、播报概率实际观感、AbandonedWarf 布局在关卡数据中的实际投放位置、读档丢失已点燃信号弹的实测——均为源码推导。
- 元数据中的 `dst_build` 记录整页审阅基线 Steam build 26474873。Steam build 26797476 定向核验了附属地图标与预览的注册、接收范围、生成和清理。
- 修订补核（外部检视 R21–R23，2026-11-18）：秃鹫响应回源——`CreateFlareDetonatedListener` 只在 `SpawnChild` 真正产出 child 时记数（buzzardspawner.lua），SpawnChild 门禁（igniter 无敌即拒、CanSpawn：有效＋childreninside>0＋未休眠或允许离屏＋未死亡＋canspawnfn，childspawner.lua）；变异监听收到事件即占共享名额、延时任务里才复查 `inst.buzzard`（mutatedbuzzardcircler.lua）——两系统合计至多 1 个名额、可能为零。播报逐玩家回源——先查 `_miniflareannouncedelay` 冷却与 `math.random()>0.25`、再查距偏移点距离平方 >30²，只有实际播报才排 30 秒冷却（miniflare.lua 与 megaflare.lua 同字段共享）。HUD 回源——覆盖层/指示器分支为距离平方严格 `<35²`（等于走指示器）、音量按距离平方在 [35²,200²] 线性插值、flareover 未传 data 不调 SetTint 且 alpha 每帧乘 `(1−0.5×dt)`；差异表地标坐标改为 pt 与 pt 周围三偏移。
- 修订补核（第二轮外部检视 R22，2026-11-19）：HUD 淡出语义回源——flareover 的 OnUpdate 每帧 `_alpha = (1−0.5·dt)·_alpha`，显示值按内部 alpha 阈值 0.5 切换：内部 >0.5 恒显 1、内部 ≤0.5 显示 `内部/0.5`、内部 ≤0.01 隐藏并停止更新（flareover.lua#L37-L51）——"前半程／后半程"是 alpha 值阈值切换而非时间对半，乘法衰减下两段时长不等；覆盖层／指示器分支在 `ThePlayer.HUD` 非空门内（miniflare.lua#L40-L51），爆响只要 ThePlayer 存在就播。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；升级件见 [[reference/prefabs/megaflare|敌对信号弹]]；点燃组件详见 [[reference/components/burnable]]／[[reference/components/propagator]]。
