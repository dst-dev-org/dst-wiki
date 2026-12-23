---
title: "敌对信号弹（megaflare，附属地图标 megaflare_minimap）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "原版敌对信号弹 megaflare：丢弃地上、用火把等 lighter 点燃或被火焰引燃后播放 fire 动画，动画结束即引爆——偏移点逐玩家条件播报（30 秒冷却跨两弹共享）、生成 3 个 15 秒地图标、向世界广播 megaflare_detonated（陆上按运气各自独立召唤独眼鹿（延时后重查范围取单目标）与海象狩猎队（延时后多条件复核）——两方各掷各的点、无互斥，同次引爆可能同时触发；海上按运气召海盗船、启用的秃鹫刷新点与绕飞变异秃鹫共享至多 5 个名额（可能为零）、变异秃鹫迁移 1 天）；自身 heatoutput=0 不传播火焰、不造成燃烧伤害。配方为 3 信号弹＋格罗姆的黏液。"
aliases: ["megaflare", "敌对信号弹", "Hostile Flare", "大型信号弹", "巨信号弹", "megaflare_minimap", "megaflare_placer"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/megaflare.lua", "components/burnable.lua", "components/propagator.lua", "components/lighter.lua", "standardcomponents.lua", "componentactions.lua", "simutil.lua", "components/childspawner.lua", "prefabs/buzzardspawner.lua", "components/mutatedbuzzardcircler.lua", "components/mutatedbuzzardmanager.lua", "components/deerclopsspawner.lua", "components/piratespawner.lua", "prefabs/walrus_camp.lua", "widgets/flareover.lua", "recipes.lua", "recipes_filter.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/walrus.lua", "componentutil.lua", "components/combat.lua", "prefabutil.lua", "prefabs/globalmapicon.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 敌对信号弹（megaflare，附属地图标 megaflare_minimap）

## 快速判断

- 职责与适用：`prefabs/megaflare.lua` 同文件注册三件——物品本体 `megaflare`（可拾取、可点燃、可交易）、地图标实体 `megaflare_minimap`（引爆后覆盖近距离小地图）、放置预览 `megaflare_placer`（已注册但脚本内无使用点：本体无 deployable 组件，也无 placer 引用）。定位是"主动呼叫敌对事件"的信号弹：点燃后按引爆点海陆差异触发不同世界事件。[注册](../../../raw/current/scripts/prefabs/megaflare.lua#L241-L243)
- 优先使用：改点燃/引爆流程读[点燃与引爆](#点燃与引爆)；查引爆后谁响应读[引爆效果与消费者](#引爆效果与消费者)；改 HUD/音效读 [HUD 与音效](#hud-与音效)；小信号弹（材料）见 [[reference/prefabs/miniflare|信号弹 miniflare]]，两者共用 `TUNING.MINIFLARE` 表。
- 重要副作用：点燃即 `persists=false` 不再存档并停止休眠；引爆向 TheWorld 广播 `megaflare_detonated`（data 含 sourcept／pt／igniter），多个系统按运气概率在 5–25 秒延时后各自复核条件响应；本体引爆后 Remove——信号弹是一次性消耗品。[on_ignite](../../../raw/current/scripts/prefabs/megaflare.lua#L177-L189)、[引爆](../../../raw/current/scripts/prefabs/megaflare.lua#L125-L175)
- 修改边界：标签与 floater 在 `SetPristine` 前设置，物品组件、引爆广播与全局地图代理由主模拟处理。地图标在公共构造阶段安排 HUD 和音效，接收端有本地 `ThePlayer` 才执行表现。[地图标分界](../../../raw/current/scripts/prefabs/megaflare.lua#L92-L123)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `megaflare` | `flare_fn()` 直接构造（与 miniflare.lua 各有一份同名 local 工厂，非共享实现） | 物品：bank/build `flare_large`；`MakeInventoryFloatable(inst, "large", nil, {0.65, 0.4, 0.65})`——scale 为第四参（缩放向量）；标签 `donotautopick`；主模拟挂 tradable／inspectable／inventoryitem／burnable（SetOnIgniteFn）＋`MakeSmallPropagator` 后 `heatoutput=0`、`damages=false`＋`MakeHauntableLaunch`；[工厂](../../../raw/current/scripts/prefabs/megaflare.lua#L196-L239) |
| `megaflare_minimap` | `flare_minimap()` 建网络、地图图标和声源；公共端零延时运行 HUD 回调，主模拟另排地图代理任务且不存档 | 初始为雾上 `flare.png`，优先级 21、不缓存、不休眠；近处地图实体和公开 `globalmapicon` 每 0.35 秒一道换图，代理随跟踪标记移除。[构造](../../../raw/current/scripts/prefabs/megaflare.lua#L92-L123) [代理与轮换](../../../raw/current/scripts/prefabs/megaflare.lua#L70-L90) [[reference/prefabs/runtime-global-map-icons#基础图标绑定与查询|地图代理]] [跟踪与清理](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29) |
| `megaflare_placer` | `MakePlacer("megaflare_placer", "flare", "flare", "idle")` → `Prefab(name, fn)` | 非联网、不存档，挂 `placer` 组件并循环播放 idle。[命名调用](../../../raw/current/scripts/prefabs/megaflare.lua#L242) [工厂](../../../raw/current/scripts/prefabutil.lua#L1-L64) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.MEGAFLARE`＝敌对信号弹（Hostile Flare）；`STRINGS.NAMES.GLOMMERFUEL`＝格罗姆的黏液。[megaflare](../../../raw/current/scripts/languages/chinese_s.po#L348080-L348082)、[glommerfuel](../../../raw/current/scripts/languages/chinese_s.po#L346070-L346072)
地图标的名称覆盖键为 `MINIFLARE`，显示名来源为「信号弹」。附属注册没有各自的简中 `STRINGS.NAMES` 键。[地图标构造](../../../raw/current/scripts/prefabs/megaflare.lua#L92-L123) [覆盖键译文](../../../raw/current/scripts/languages/chinese_s.po#L348245-L348247)

数值（[TUNING.MINIFLARE 表](../../../raw/current/scripts/tuning.lua#L4068-L4081)，与 [[reference/prefabs/miniflare|信号弹]] 共用）：

| 项 | 键 | 实际值 |
|---|---|---|
| 地图标存留 | `MINIFLARE.TIME` | 15 秒后自删 |
| HUD 指示器存留 | `MINIFLARE.HUD_INDICATOR_TIME` | 8 秒 |
| 地标图标切换周期 | `MINIFLARE.ANIM_SWAP_TIME` | 0.35 秒 |
| 爆点随机偏移半径 | `MINIFLARE.OFFSHOOT_RADIUS` | 30（以信号弹原位置为中心：径向距离均匀 0–30、角度均匀，落点分布中心更密，非面积均匀圆盘） |
| 播报最小距离 | `MINIFLARE.SPEECH_MIN_DISTANCE_SQ` | 30²（玩家距偏移点距离平方严格 >30² 才可播报） |
| 播报概率 | `MINIFLARE.CHANCE_TO_NOTICE` | 0.25（逐玩家掷 `math.random() > 0.25` → 约 75% 播报） |
| 每玩家播报冷却 | `MINIFLARE.NEXT_NOTICE_DELAY` | 30 秒（仅实际播报的玩家才排；字段 `_miniflareannouncedelay` 与 miniflare 共用——冷却跨两弹共享） |
| 覆盖层触发距离 | `MINIFLARE.HUD_MAX_DISTANCE_SQ` | 35²（距离平方严格 <35² 出全屏覆盖层，≥35² 出指示器） |
| 远距音量门 | `MINIFLARE.FAR_AUDIO_GATE_DISTANCE_SQ`／`BASE_VOLUME` | 200²／0.3 |

## 获取途径

| 途径 | 证据 |
|---|---|
| 配方：miniflare×3＋glommerfuel（格罗姆的黏液），`TECH.NONE`，归 TOOLS 制作过滤器 | [配方](../../../raw/current/scripts/recipes.lua#L406)、[TOOLS 过滤器](../../../raw/current/scripts/recipes_filter.lua#L892)、[条目](../../../raw/current/scripts/recipes_filter.lua#L928-L929) |
| 无自然生成／掉落：全域检索含 "megaflare" 的 .lua 共 13 个文件——prefablist、recipes、recipes_filter、scrapbook_prefabs、scrapbookdata（screens/redux）、skins_defs_data、六个消费者文件（buzzardspawner／mutatedbuzzardcircler／mutatedbuzzardmanager／deerclopsspawner／piratespawner／walrus_camp）与 megaflare.lua 本身（均非生成点），无 `SpawnPrefab("megaflare")` | 检索范围 raw/current/scripts，2026-11-18 |

## 点燃与引爆

点燃途径（都走 `Burnable:Ignite`）：① 持火把/打火机对地面信号弹右键——burnable 组件添加时经 Class watcher 自动加 `canlight` 标签（未燃烧时），componentactions 据此收集 LIGHT，`Lighter:Light` 调 `burnable:Ignite(nil, lighter, doer)`；② 火焰热传播——`MakeSmallPropagator` 的 `acceptsheat=true`、flashpoint 5–10，达到后 DefaultIgniteFn 点燃；但本 prefab 把 `heatoutput` 置 0、`damages` 置 false，**燃烧的信号弹不会引燃周围、不造成燃烧伤害**；③ 其余通用点燃源（如 Willow 受控燃烧等）同样经 Ignite 入口， controlled_burner 会附加受控燃烧参数。[canlight watcher](../../../raw/current/scripts/components/burnable.lua#L8-L17)、[默认 true](../../../raw/current/scripts/components/burnable.lua#L50)、[右键收集](../../../raw/current/scripts/componentactions.lua#L2395-L2399)、[Lighter:Light](../../../raw/current/scripts/components/lighter.lua#L18-L26)、[propagator 配置](../../../raw/current/scripts/standardcomponents.lua#L202-L215)、[置零](../../../raw/current/scripts/prefabs/megaflare.lua#L228-L230)

引爆链（[on_ignite](../../../raw/current/scripts/prefabs/megaflare.lua#L177-L189) → [on_ignite_over](../../../raw/current/scripts/prefabs/megaflare.lua#L125-L175)）：

1. 点燃瞬间：`persists=false`、`SetCanSleep(false)`、记录 `flare_igniter`（doer 优先，否则 source）、播 `fire` 动画（无 burnable FX——火焰视觉就是本体动画）、播 launch 音效、监听 animover。burnable 无 burntime，不会自行烧毁。
2. fire 动画播完（animover）：以信号弹原位置为中心随机取偏移点作为 `pt`——半径在 −30..30 均匀取值再乘均匀方向角（负半径等效镜像方向），即径向距离均匀 0–30、角度均匀，落点分布中心更密，不是面积均匀圆盘。
3. 逐玩家条件播报：对每名玩家依次判定——无播报冷却（`_miniflareannouncedelay`）→ `math.random()>0.25`（约 75%）→ 距偏移点距离平方 >30²（严格大于）；三者都过才说 `ANNOUNCE_MEGA_FLARE_SEEN` 并排 30 秒冷却，未播报（含距离不足或未掷中）不排冷却。冷却字段与 miniflare 共用，30 秒跨两弹共享。
4. 地标：在偏移点 pt 周围 (x+10, z)、(x, z+10)、(x−5, z−5)（x、z 为 pt 坐标）生成 3 个 `megaflare_minimap`，各自 15 秒后移除。三个实体各自运行 `show_flare_hud`，爆响靠每玩家 0.1 秒 `_megaflarecooldown` 去重。只有第一个实例写入 `color_r/g/b`（1／0.6／0.6），本版 Lua 按这三个字段名反查只命中写入。HUD 覆盖层的颜色由事件参数单独提供。[生成与字段](../../../raw/current/scripts/prefabs/megaflare.lua#L149-L168) [HUD 回调](../../../raw/current/scripts/prefabs/megaflare.lua#L40-L66)
5. 广播 `megaflare_detonated`（`sourcept`=信号弹原位置、`pt`=偏移点、`igniter`=点燃者若仍有效）后本体 Remove；`data.hit_num_buzzards` 计数随 data 表在 buzzardspawner 与各变异秃鹫监听者之间共享，两系统合计**至多 5 个名额、可能为零**——刷新点启用且 `SpawnChild` 真正产出秃鹫才记数（门禁不过即停），变异监听收到事件即占名额、延时任务里才复查自家秃鹫是否仍在。

## 引爆效果与消费者

本表"爆点"均指 `sourcept`（信号弹原位置）；偏移点 `pt` 仅用于播报、地标与 HUD。独眼鹿与海象狩猎队是**两条并列且相互独立**的监听链——各自掷点、各自排程、无共享名额或互斥标志（deerclopsspawner 监听 [deerclopsspawner.lua#L455](../../../raw/current/scripts/components/deerclopsspawner.lua#L455)，walrus_camp 监听 [walrus_camp.lua#L481](../../../raw/current/scripts/prefabs/walrus_camp.lua#L481)），同一次引爆两方可各自通过、可能同时来鹿和海象狩猎队。

| 消费者（监听 `megaflare_detonated`） | 触发条件与效果 | 证据 |
|---|---|---|
| buzzardspawner（秃鹫刷新点） | 先把缺失的共享计数补为 0。`TUNING.BUZZARDSPAWNER_ENABLED` 开启、有 `sourcept`、距该原点不超过 25 且共享计数 <5 → 反复 `childspawner:SpawnChild(igniter)` 直至凑满 5 或失败；SpawnChild 有门禁（igniter 无敌即拒；刷新点实体须有效、childreninside>0、未休眠或允许离屏生成、未死亡、canspawnfn 通过）——**只有真正生成出 child 才记数**，可能 0–5 只（生成后竖直偏移 ±7.5）；仅刷新点实体唤醒时监听，休眠即注销 | [监听工厂](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L163-L184)、[注册/唤醒](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L186-L210)、[SpawnChild 门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[CanSpawn](../../../raw/current/scripts/components/childspawner.lua#L721-L727) |
| mutatedbuzzardcircler（绕飞变异秃鹫） | 每只绕飞秃鹫（circler 实体）独立监听：距 `sourcept` 不超过 25 且共享计数未满 → **先占名额**（收到事件即计数 +1）→ 0.2–1 秒延时任务里才复查自家 `inst.buzzard` 仍在才传送俯冲（到爆点与自身中点、高度 30±7.5、进 `fall`）——若期间秃鹫已失效，名额已占、无秃鹫落下；与 buzzardspawner 共享命中计数 | [监听](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L28-L57)、[注册](../../../raw/current/scripts/components/mutatedbuzzardcircler.lua#L85-L89) |
| deerclopsspawner（独眼鹿袭扰） | 事件即时判定：爆点在可视地面、无激活 hassler、AllowedToAttack({skipcycles=true})、以**当时**爆点 35 内玩家掷运气（基础 `DEERCLOPS_MEGAFLARE_SPAWN_CHANCE`=0.6 过 LuckFormulas.MegaFlareEvent）→ 5–25 秒延时后**重查**爆点 35 内玩家，非空才取第一名 `players[1]` 释放独眼鹿 hassler（**单目标**；延时后无人则不释放）——两次玩家检索：掷点用事件时名单、释放用延时后名单 | [OnMegaFlare](../../../raw/current/scripts/components/deerclopsspawner.lua#L261-L277)、[监听](../../../raw/current/scripts/components/deerclopsspawner.lua#L455)、[数值](../../../raw/current/scripts/tuning.lua#L9381) |
| piratespawner（海盗突袭） | 爆点**不在**可视地面（海上）、35 内有玩家、运气掷点（`PIRATERAID_MEGAFLARE_SPAWN_CHANCE`=0.6）→ 5–25 秒后确认爆点 40 内无带 boatcrew 的船，为 35 内**第一个**在船平台上的玩家 `SpawnPiratesForPlayer(player, true)`（命中即 break，一次引爆至多一人生成；nodelivery=true，不触发运宝船交付分支） | [onmegaflaredetonation](../../../raw/current/scripts/components/piratespawner.lua#L435-L465)、[签名](../../../raw/current/scripts/components/piratespawner.lua#L396)、[监听](../../../raw/current/scripts/components/piratespawner.lua#L467)、[数值](../../../raw/current/scripts/tuning.lua#L9382) |
| walrus_camp（海象狩猎队） | 全部判定都在 5–25 秒延时之后：爆点在可视地面；狩猎队在场（任一成员有效）且未交战——**成员 35 内有玩家也算 engaged**（成员有战斗目标同样算）；爆点 35 内有玩家；从爆点以**固定半径 40** 扇形展开、最多试 32 个角度找落点（候选须 `IsAboveGroundAtPoint` 且落点 35 内无玩家）；爆点 70 内无**任何**带 walrus 标签的实体——海象与小海象（`little_walrus`）都带该标签（两者经同一工厂函数加签）、冰猎犬与营地实体不带，即含本狩猎队自己的海象与小海象：本队任一带签成员被 70 半径查询命中就会取消本营地的迁移（70 过滤用 y=0 的 sourcept 为中心）；最后以**落点 40 内**玩家掷运气（`WALRUS_INVESTIGATE_MEGAFLARE_CHANCE`=0.6 过 MegaFlareEvent）——**名单允许为空**：空名单按 0 好运回用基础概率 0.6，掷中照样整队传送至落点并加 `flare_summoned`，只是 `SuggestTarget(nil)` 不设置战斗目标。两次玩家检索：资格与交战查成员／爆点 35 内，运气与目标查落点 40 内；此链与独眼鹿监听相互独立（见上），各自掷点排程、同一次引爆可能同时触发两方 | [OnMegaFlare](../../../raw/current/scripts/prefabs/walrus_camp.lua#L346-L416)、[监听](../../../raw/current/scripts/prefabs/walrus_camp.lua#L481)、[70 单位过滤](../../../raw/current/scripts/prefabs/walrus_camp.lua#L395-L401)、[walrus 标签双注册共用](../../../raw/current/scripts/prefabs/walrus.lua#L139-L144)、[小海象译名](../../../raw/current/scripts/languages/chinese_s.po#L347520-L347522)、[空名单回基础概率](../../../raw/current/scripts/componentutil.lua#L2216-L2222)、[SuggestTarget 对 nil 不设目标](../../../raw/current/scripts/components/combat.lua#L232-L238)、[定半径扫点](../../../raw/current/scripts/simutil.lua#L294-L325)、[数值](../../../raw/current/scripts/tuning.lua#L9426) |
| mutatedbuzzardmanager（变异秃鹫迁移） | 爆点落在某迁移节点 → 该节点标入 `megaflare_nodes[node]`，时限 `MUTATEDBUZZARD_MEGAFLARE_TIME`＝1 个总昼夜，吸引变异秃鹫迁来 | [OnMegaFlareDetonated](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L230-L241)、[监听](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L299)、[数值](../../../raw/current/scripts/tuning.lua#L9102) |

## HUD 与音效

有本地 ThePlayer 的端（含有本地玩家的主机，由每个 `megaflare_minimap` 实体生成时触发；三个地标实体分别位于偏移点 pt+(+10,0)、pt+(0,+10)、pt+(−5,−5)，各自独立跑一遍下述判定。覆盖层与指示器分支还要求 `ThePlayer.HUD` 非空——无 HUD 的端两者都不出显示，爆响不依赖 HUD，仍受 0.1 秒冷却限制）：

- 距任一地标实体距离平方**严格 <35²**（等于 35² 走指示器分支）：`PushEvent("startflareoverlay", {r=1, g=0.6, b=0.6})`——FlareOver 监听后显示全屏覆盖图并按 data `SetTint` 染色（每次触发都重置颜色）；内部 alpha 从 1 起每帧乘 `(1−0.5×dt)` 衰减（乘法衰减——0.5 是衰减系数，不是每秒线性减 0.5）：内部 alpha >0.5 期间显示 fade alpha 恒为 1（全强度），内部 ≤0.5 后显示值＝内部/0.5（随内部衰减从 1 线性映射到 0），内部 ≤0.01 隐藏并停止更新。乘法衰减下两段时长不等（连续近似下内部 1→0.5 约 1.4 秒、0.5→0.01 约 7.8 秒，推导自 α(t)=e^(−0.5t)）。[show_flare_hud](../../../raw/current/scripts/prefabs/megaflare.lua#L40-L68)、[HUD 门](../../../raw/current/scripts/prefabs/megaflare.lua#L43-L54)、[StartFlare](../../../raw/current/scripts/widgets/flareover.lua#L27-L35)、[OnUpdate 衰减](../../../raw/current/scripts/widgets/flareover.lua#L37-L51)
- ≥35²：对地标实体挂目标指示器（`avatar_megaflare.tex`），8 秒或实体移除时撤下。[SetupHudIndicator](../../../raw/current/scripts/prefabs/megaflare.lua#L24-L34)
- 爆响 `wickerbottom_rework/megaflare/explode`：音量按 ThePlayer 到所选地标实体的距离平方取值——>200² 固定 0.3；35²–200² 间按距离平方在 [35², 200²] 区间线性插值（35² 处 1.0 → 200² 处 0.3）；≤35² 固定 1.0；`ThePlayer._megaflarecooldown`（0.1 秒任务）**只用于爆响去重**——同帧 3 个地标实体会各触发一次，首个播响后 0.1 秒内的其余丢弃，覆盖层与指示器不受它影响。[音量门](../../../raw/current/scripts/prefabs/megaflare.lua#L56-L66)

## 常见陷阱与限制

- **误区：海陆效果二选一是"开关"**：陆/海差异按爆点 `IsVisualGroundAtPoint` 判定且各自还要过运气掷点——海上引爆也可能同时有秃鹫/变异秃鹫响应，陆上也可能不触发独眼鹿；两分支互不互斥。[deerclops 地面门](../../../raw/current/scripts/components/deerclopsspawner.lua#L262)、[pirates 海面门](../../../raw/current/scripts/components/piratespawner.lua#L436)
- **边界：点燃后无法挽回**：`persists=false` 即刻生效，引爆链没有取消路径；读档会丢失已点燃未爆的信号弹。[on_ignite](../../../raw/current/scripts/prefabs/megaflare.lua#L177-L189)
- **边界：信号弹不是火源也不是火情**：`heatoutput=0`、`damages=false`，燃烧中不传播、不伤人；自动拾取系统靠 simutil 的 `PICKUP_CANT_TAGS` 过滤器跳过它——燃烧态命中的是 `fire` 标签，未燃烧态命中的才是 `donotautopick`，都需要手动捡。[propagator 置零](../../../raw/current/scripts/prefabs/megaflare.lua#L228-L230)、[拾取过滤](../../../raw/current/scripts/simutil.lua#L406-L418)
- **放置预览的创建条件**：两弹的原版配方没有提供 placer，物品工厂未挂 deployable；全脚本 Lua 对本预览注册名的精确检索只命中命名调用。[配方](../../../raw/current/scripts/recipes.lua#L405-L406) [物品工厂](../../../raw/current/scripts/prefabs/megaflare.lua#L196-L239) [注册](../../../raw/current/scripts/prefabs/megaflare.lua#L242)
- **边界：`TUNING.MINIFLARE` 表与 miniflare 共用**：改表同时影响两种信号弹的计时、距离与音量；本页未列 miniflare 侧差异（其引爆仅 1 个地标、无爆响冷却、覆盖层无染色数据）。[共用表](../../../raw/current/scripts/tuning.lua#L4068-L4081)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。敌对信号弹引爆后仅启用的普通秃鹫刷新点尝试放出，与变异绕飞个体共享至多 5 个名额。仅静态核对，未实机测试。
- 源码审阅：2026-11-18，Steam buildid 26474873。核验 megaflare.lua 全文（三注册、工厂分界、点燃/引爆/HUD/地图标全链）；burnable（canlight watcher、Ignite）、lighter、propagator 配置、componentactions LIGHT 收集、simutil 拾取过滤、flareover 组件；六类消费者（buzzardspawner、mutatedbuzzardcircler、mutatedbuzzardmanager、deerclopsspawner、piratespawner、walrus_camp）的处理函数与监听注册；tuning MINIFLARE 表与四个运气/距离键；recipes/recipes_filter 获取链；po 名称。
- 游戏运行：未运行。未覆盖：fire 动画时长与引爆间隔、播报概率与音量衰减的实际观感、各消费者运气公式的实际命中率（LuckFormulas.MegaFlareEvent 未展开）、读档丢失已点燃信号弹的实测——均为源码推导。
- 元数据中的 `dst_build` 记录整页审阅基线 Steam build 26474873。Steam build 26797476 定向核验了附属地图标与预览的注册、接收范围、生成、清理及首个标记的颜色字段。引擎是否读取颜色字段待核验。
- 修订补核（外部检视 R21–R24，2026-11-18）：秃鹫响应回源——`CreateFlareDetonatedListener` 只在 `SpawnChild` 真正产出 child 时记数（buzzardspawner.lua），SpawnChild 门禁（igniter 无敌即拒、CanSpawn：有效＋childreninside>0＋未休眠或允许离屏＋未死亡＋canspawnfn，childspawner.lua）；变异监听收到事件即占共享名额、延时任务里才复查 `inst.buzzard`（mutatedbuzzardcircler.lua）——两系统合计至多 5 个名额、可能为零。播报逐玩家回源——先查 `_miniflareannouncedelay` 冷却与 `math.random()>0.25`、再查距偏移点距离平方 >30²，只有实际播报才排 30 秒冷却（与 miniflare 同字段共享）。独眼鹿回源——事件即时掷点用当时 35 内玩家、延时后重查 35 内并取 `players[1]` 单目标（deerclopsspawner.lua）。海象回源——判定全部在延时后，engaged 含成员 35 内有玩家；`FindValidPositionByFan` 固定半径 40 扫 32 角度、落点须陆面且 35 内无人；运气与 SuggestTarget 用落点 40 内玩家（walrus_camp.lua、simutil.lua）。HUD 回源——覆盖层为距离平方严格 `<35²`、音量按距离平方在 [35²,200²] 线性插值、0.1 秒冷却只去重爆响、flareover alpha 每帧乘 `(1−0.5×dt)`；三地标坐标改写为 pt+(+10,0)/(0,+10)/(−5,−5)。
- 另核 FlareOver 的内部衰减与显示阈值、HUD 端门禁、海象筛选标签与小海象的简中名称、空玩家列表的基础概率与战斗目标处理，以及陆地两监听链的独立排程。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；材料件与同构工厂见 [[reference/prefabs/miniflare|信号弹 miniflare]]；点燃组件详见 [[reference/components/burnable]]／[[reference/components/propagator]]。
