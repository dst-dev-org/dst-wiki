---
title: "鸦年华礼炮（carnivalcannon_confetti／_sparkle／_streamer）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "鸦年华三色礼炮设施：9 个注册（三色本体＋三色部署包＋三个 placer）；玩家激活与投入 1 枚鸦年华代币两路开炮，10 帧后喷本色 confetti／sparkle／streamer 特效、4 秒冷却不可续时；投币路径另按每跳 0.3～0.4 秒向 4 格内待发礼炮逐跳连锁，每跳只按当刻 `inactive` 标签筛（源炮睡着或找不到待发邻居即断，已开的炮仅在 4 秒冷却期内不会被回选）；装饰计值 18 参与广场树等级；拆除两条路径都返还套件——锤 1 下掉 1 个同色套件（ceil(1×0.5)），拆解杖 100% 返还 1 个。"
aliases: ["carnivalcannon_confetti", "carnivalcannon_sparkle", "carnivalcannon_streamer", "carnivalcannon_confetti_kit", "carnivalcannon_sparkle_kit", "carnivalcannon_streamer_kit", "carnivalcannon_confetti_kit_placer", "carnivalcannon_sparkle_kit_placer", "carnivalcannon_streamer_kit_placer", "彩纸大炮", "亮片大炮", "彩带大炮", "彩纸大炮套装", "亮片大炮套装", "彩带大炮套装", "礼炮", "鸦年华礼炮"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carnival_cannons.lua", "prefabs/carnivalgame_common.lua", "brains/carnival_crowkidbrain.lua", "components/activatable.lua", "components/trader.lua", "components/lootdropper.lua", "components/carnivaldecor.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "components/deployable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸦年华礼炮（carnivalcannon_confetti／_sparkle／_streamer）

## 快速判断

- 职责与适用：`prefabs/carnival_cannons.lua` 用一张 `defs` 表循环出三种礼炮——彩纸／亮片／彩带，本体是 `structure`＋可敲设施，喷的是同名 FX；适合查「礼炮怎么开火、冷却多久、谁能让它开火、算几件装饰」。[defs 与循环](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L2-L18)
- 优先使用：开火条件与时序看[开炮流程与时序](#开炮流程与时序)；部署包口径（三件套、堆叠与销毁）本组用例见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|广场组差异]]，工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]；彩纸／闪光／彩带特效本体、音效与生成协议归 [[reference/prefabs/carnival_confetti_fx]]。
- 重要副作用：**投币路径**会在调用 `FireCannon` 后 0.3～0.4 秒（不是等 10 帧 FX 生成之后）让源炮在 4 格内找第一台「待发」邻居、替它开一炮；邻居若也走了连锁语义就再传下去，**逐跳一台、各自计时**，不是整条链只出一发。到点时源炮必须仍清醒（`entity:IsAwake()`）且确实找到待发邻居，否则这一跳就断。玩家激活路径不连锁；锤 1 下即拆，掉 1 个同色套件（拆解杖另按 100% 返还 1 个）；本体可点燃并传播火。
- 修改边界：三支 FX 的条目、活动宿主与商店、小游戏玩法均不展开；本页未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carnivalcannon_confetti`（彩纸大炮） | `make_cannon(prefabname, data)` → `Prefab(prefabname, fn, assets, prefabs)`，`fn` 只是 `common_fn(data)` 的闭包；资产＝`anim/<bank>.zip`＋`anim/<build>.zip`，`prefabs` 只声明 `data.fx` | bank `carnival_cannon`／build `carnival_cannon`，fx `carnival_confetti_fx`。[条目](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L4-L7)、[工厂](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L164-L178) |
| `carnivalcannon_sparkle`（亮片大炮） | 同上一条工厂，三色共用 | bank 同为 `carnival_cannon`，build `carnival_cannon_sparkle`，fx `carnival_sparkle_fx`。[条目](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L9-L12) |
| `carnivalcannon_streamer`（彩带大炮） | 同上 | bank 同为 `carnival_cannon`，build `carnival_cannon_streamer`，fx `carnival_streamer_fx`。[条目](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L14-L17) |

三色本体共用 `common_fn`：公共端 Transform／AnimState／SoundEmitter／Network＋`idle` 动画，标签 `carnivaldecor`＋`carnivalcannon`＋`structure`＋`cattoy`，`SetDeploySmartRadius(DEPLOYSPACING_RADIUS[DEPLOYSPACING.LESS] / 2)`、`SetPhysicsRadiusOverride(0.5)`；主模拟才 `inst.def = data` 并挂 `inspectable`（`getstatus`＋`nameoverride = "carnivalcannon"`，只影响 examine 键，显示名仍按各自 prefab 取）、`lootdropper`、`carnivaldecor(value = 18)`、`trader`、`workable`（HAMMER，1 下）、`activatable`（`quickaction = true`）、`MakeSmallBurnable(TUNING.SMALL_BURNTIME)`／`MakeSmallPropagator`，并暴露 `inst.FireCannon`。[构造](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L97-L162)、[标签与半径](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L105-L115)

文件名不等于注册名：文件是复数 `carnival_cannons.lua`，三个注册名全部单数且带变体后缀；另由同一循环产出 `carnivalcannon_<变体>_kit` 与 `carnivalcannon_<变体>_kit_placer`，全组共 9 个名字，无第四种本体。

### 部署包与本体组装

奖品摊位以 18 张奖票出售每色套装。部署模式按各套装名生成 `carnivalcannon_confetti_kit_placer`、`carnivalcannon_sparkle_kit_placer` 或 `carnivalcannon_streamer_kit_placer`，在本地播放 `idle`。预览和主模拟落点复核使用套装的默认 `CanDeployAtPoint` 分支，套装的间距档为 `LESS`。玩家侧名称路由及预览测试见 [[reference/prefabs/carnival-plaza#部署包与部署产物本组差异|部署包与部署产物]]。[配方](../../../raw/current/scripts/recipes.lua#L1206-L1208) [三色定义](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L2-L18) [套装与预览](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L184-L195) [默认部署模式](../../../raw/current/scripts/components/deployable.lua#L31-L45) [默认检查](../../../raw/current/scripts/components/deployable.lua#L104-L118)

循环对每个变体调 `MakeDeployableKitItem` 与 `MakePlacer`，参数按本次实际传入值记账：包体动画 `kit_item`、bank／build 与本体同、漂浮档 `{size = "small", scale = 1.1}`、可作燃料 `{fuelvalue = TUNING.SMALL_FUEL}`（`seg_time * 0.5`）、部署间距 `DEPLOYSPACING.LESS`、**堆叠上限 `TUNING.STACK_SIZE_LARGEITEM`＝10**；包体 `master_postinit` 把 examine 键改成 `carnivalcannon_kit`。[包体参数](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L188-L193)、[套件 examine](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L180-L182)、[常量](../../../raw/current/scripts/tuning.lua#L81-L81)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1684)、[间距常量](../../../raw/current/scripts/constants.lua#L2253-L2258)

部署产物：`deployablekititem_ondeploy` 生成本体、落位后向本体推 `onbuilt`（本体 `OnBuilt` 播 `place`→`idle` 并放 `summerevent/cannon/place`），随后包体自删。placer 的 `postinit_fn` 只把 `deployhelper_key` 设为 `"carnival_plaza_decor"`，因此摆礼炮时会点亮附近广场树的部署辅助环（见 [[reference/prefabs/carnival-plaza#广场树的装饰等级]]）。[部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L73)、[落位动画](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L86-L90)、[placer](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L184-L186)

销毁有两条，都会返还套件：①**锤击**——`workable`（HAMMER，1 下）→ `onhammered` 在炮位放 `collapse_small`（材质 wood）、`DropLoot()`、`Remove()`；本体虽未设 `loot`／`lootsetupfn`，但 `lootdropper` 构造即 `droprecipeloot = true`，`GenerateLoot` 在 `self.loot` 为空时仍读 `AllRecipes[self.inst.prefab]`，而 `DeconstructRecipe("carnivalcannon_confetti", {Ingredient("carnivalcannon_confetti_kit", 1)})` 正注册在三色 prefab 名下，按 `math.ceil(1 × TUNING.HAMMER_LOOT_PERCENT 0.5)`＝1 掉 1 个同色套件；②**拆解杖**——`destroystructure` 按配方 `math.max(1, ceil(amount × 1/numtogive))` 全额返还 1 个同色套件。冷却不入存档：本页工厂没有 `OnSave`／`OnLoad`，读档后按 `activatable` 默认的待发状态重建。[拆除](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L20-L27)、[默认返还配方](../../../raw/current/scripts/components/lootdropper.lua#L14-L14)、[配方回读](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1595-L1597)、[锤击比例](../../../raw/current/scripts/tuning.lua#L155-L155)、[拆解杖](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L680)

### 开炮流程与时序

`FireCannon(inst, chain)` 是全库唯一开火入口，同时挂在 `inst.FireCannon` 上供外部（小游戏得分、连锁）调用：先 `activatable.inactive = false`（同时摘掉 `inactive` 标签），播 `shoot`→`cooldown`（循环），`10 * FRAMES`（约 0.33 秒）后在炮位生成 `inst.def.fx`，`4` 秒后 `Enable` 播回 `idle` 并把 `inactive` 置回 true；`chain` 为真时再排 0.3＋`math.random() * 0.1` 秒的 `ChainActivate`——这个计时**从调用 `FireCannon` 当刻起算**，与前面 10 帧 FX 是两条独立任务，不是特效出完才计时——并把 `_lastchaintime` 记为当前时间。[FireCannon](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L50-L63)、[Enable](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L34-L37)、[SpawnFx](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L29-L32)

两条触发路径的差别在 `chain` 实参，不在「投币」这件事本身。四条入口各守各的门禁，别把玩家动作层的检查套给另外三路：

| 入口 | 门禁 | 结果 | 证据 |
|---|---|---|---|
| 玩家右键（`ACTIONS.ACTIVATE`） | 动作层先要求目标有 `activatable`，且 `burnable` 不存在或**既没在冒烟也没在烧**；再过 `activatable:CanActivate`（`inactive` 为真） | `OnActivate → FireCannon(inst, false)`，单发不连锁 | [动作](../../../raw/current/scripts/actions.lua#L3096-L3108)、[影子标签](../../../raw/current/scripts/components/activatable.lua#L1-L3) |
| 猫扑（`ACTIONS.CATPLAYGROUND`） | 礼炮只加 `cattoy` 标签、**没有** `cattoyairborne`，所以浣猫与小浣猫的 `PlayAction` 都给它派**地面**动作 `CATPLAYGROUND`（不是 `CATPLAYAIR`，也不碰玩家的燃烧检查）：动作 `fn` 依次试 `cattoy` 组件／`poppable`／攻击／拾取，礼炮都没有这些，最后落到 `activatable ~= nil and CanActivate(doer)` 再掷 `TUNING.CATCOON_ACTIVATE_CONNECT_CHANCE`＝0.25 | 命中才 `DoActivate → OnActivate → FireCannon(inst, false)`，单发不连锁；未命中这一帧什么也不发生 | [猫动作](../../../raw/current/scripts/actions.lua#L3883-L3906)、[浣猫挑选](../../../raw/current/scripts/brains/catcoonbrain.lua#L39-L59)、[小浣猫挑选](../../../raw/current/scripts/brains/kitcoonbrain.lua#L206-L229)、[概率](../../../raw/current/scripts/tuning.lua#L2997) |
| 投 1 枚 `carnival_gametoken` | `trader.AbleToAcceptTest`：非 `inactive` 直接 `false`（无 message），再要求 `item.prefab == "carnival_gametoken"`；**不经 `ACTIONS.ACTIVATE.fn`**，所以不查烧着／冒烟 | `OnAcceptItem → FireCannon(inst, true)`，连锁；代币被 `deleteitemonaccept` 直接删除 | [收币](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L75-L84)、[接受与删除](../../../raw/current/scripts/components/trader.lua#L129-L155) |
| 小游戏／外部 `FireCannon` | 无门禁：`FireCannon` 自己不校验冷却、不校验燃烧，调用方各自先按 `{carnivalcannon, inactive}` 筛 | 直接开火；`chain` 省略即不连锁 | [外部接口](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L50-L63)、[调用方](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L192) |

`ChainActivate` 由**源炮自己**执行：先判 `inst.entity:IsAwake()`（睡眠的源炮这一跳不发生），再在源炮位置 4 格内 `FindEntities(..., 4, {"carnivalcannon", "inactive"})` 取第一台（结果按距离升序），直接调它的 `trader.onaccept(chain, true)`——等于替这台跑 `OnAcceptItem → FireCannon(inst, true)`，它再排自己的 0.3～0.4 秒任务。所以连锁是「每跳一台、各自计时」的递推：**筛选只看当刻的 `inactive` 标签，没有 visited 集合**；开火即摘标签，因此同一台炮在 4 秒冷却期内不会被回选，但 4 秒后 `Enable` 把 `inactive` 置回 true、标签恢复，闭环链若还在跑就能回到先开过的那台。静态反例（不是地图布局实测）：14 台礼炮按邻接闭环摆放、每台相邻都在 4 格内且没有更近候选、全程保持清醒，按每跳最短 0.3 秒计，第 14 跳（≥4.2 秒）可再次选中首炮——此时首炮已过冷却。它既不是「整条链只出一发」，也不是「投币必然连到底」；每跳都不经 `AbleToAcceptTest`，所以不吃邻居的代币、也不看邻居是否在烧；`FireCannon` 自身不校验冷却，因此也不能断言外部直接调用不会在冷却期重入。[连锁](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L39-L62)、[冷却恢复](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L34-L37)

冷却的实际门禁读的是**实体标签**而不是 `activatable.inactive` 字段：`AbleToAcceptTest` 先 `if not inst:HasTag("inactive") then return false end`（该分支只回 `false`、不带 message；`CARNIVALGAME_INVALID_ITEM` 是下一段物品不对分支的串），再比对 `item.prefab == "carnival_gametoken"`；`activatable` 的 `inactive` 属性 watcher 负责维护该标签，所以 4 秒冷却期内投币被拒、激活与猫扑也都在 `CanActivate` 处被拦。**4 秒不可续时**：冷却期内再投币不会像夜灯那样覆盖重排计时，而是直接被拒（同蛋骑「运转中不收币」的类型，对比 [[reference/prefabs/carnivaldecor-eggride#开启方式与时长]] 与 [[reference/prefabs/carnivaldecor-lamp#开启方式与时长]]）；外部调用方虽然都能直接调 `FireCannon`，但小游戏侧那几处都先按 `{carnivalcannon, inactive}` 筛，实际同样被这 4 秒挡住。[收币门禁](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L75-L84)、[标签 watcher](../../../raw/current/scripts/components/activatable.lua#L1-L3)、[小游戏调用方](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L192)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`trader` | 只收 `carnival_gametoken`，收下即开炮并连锁；`onaccept` 被 `ChainActivate` 复用为「远程开炮」入口 | 主模拟；`SetAbleToAcceptTest` 在端分界后设置 | [[reference/components/trader]]；[收币](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L138-L140) |
| 组件：`activatable` | `OnActivate` 开炮（不连锁）；`inactive` 同时是冷却门禁与「可被选中」条件；`quickaction = true` 让右键直接激活 | 主模拟构造；`inactive` 默认 true → 带 `inactive` 标签 | [[reference/components/activatable]]；[构造](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L147-L149) |
| 组件：`workable` | HAMMER 1 下拆除，回调放 `collapse_small` 后 `Remove` | 主模拟 | [[reference/components/workable]]；[拆除](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L142-L145) |
| 组件：`carnivaldecor` | 登记装饰值 18，向 `CARNIVAL_DECOR_RANK_RANGE`＝8 内的广场树计分；组件构造时自加 `carnivaldecor` 标签（本体 pristine 也手工补了同名标签） | 主模拟；`POPULATING` 期不加计数器 | [[reference/prefabs/carnival-plaza#广场树的装饰等级]]；[计值](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L135-L136)、[组件](../../../raw/current/scripts/components/carnivaldecor.lua#L4-L30) |
| 组件：`lootdropper` | 仅被 `onhammered` 调用；未设 `loot` 表，但默认 `droprecipeloot` 会读本名下拆解配方 → 掉 1 个同色套件 | 主模拟 | [[reference/components/lootdropper]]；[调用](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L25-L25) |
| API：`inst.FireCannon` | 外部开火接口（参数 `chain` 省略即不连锁） | 仅主模拟存在；调用方需先自行按标签筛选 | [赋值](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L154-L154) |
| API：`ACTIVATE` 动词 | 无 `GetActivateVerb`，走默认激活动词；`inspectable.getstatus` 在冷却期返回 `"COOLDOWN"`（对应 `DESCRIBE.CARNIVALCANNON.COOLDOWN`） | 主模拟挂载；examine 按该状态串取键 | [状态](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L92-L95) |
| 消费者：`carnivalgame_common.ActivateRandomCannon` | 站台在 12 格内找 `{carnivalcannon, inactive}`，随机挑一台调 `:FireCannon()`（**不带 chain**）；`ScorePoints` 每次得分调一次，另有 6 个游戏在自结算处调 `inst:ActivateRandomCannon()`（feedchicks :224、herding :185、memory :186、puckdrop :133、shooting :352、wheelspin :186） | 主模拟；小游戏站台侧（`B32` 另页承接） | [helper](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L185-L192)、[ScorePoints](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L194-L198)、[导出](../../../raw/current/scripts/prefabs/carnivalgame_common.lua#L236-L236) |
| 消费者：高尔夫 tee／hole 的同构副本 | 两文件各写一份相同的 `ActivateRandomCannon`（12 格＋双标签＋随机＋不带 chain）：tee 挂到 `inst` 并在 `spawnticket`／`spawntoken` 调用；hole 的同构副本只导出、仓内无调用点 | 主模拟；不与上面那份共用 | [tee helper](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L63-L70)、[tee 调用](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L186-L199)、[tee 导出](../../../raw/current/scripts/prefabs/carnivalgame_golf_tee.lua#L450-L450)、[hole helper](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L6-L13)、[hole 导出](../../../raw/current/scripts/prefabs/carnivalgame_golf_hole.lua#L212-L212) |
| 消费者：`carnival_crowkidbrain.ActivateDecor`（间接） | 小乌鸦在 4 格内找带 `inactive` 和 `carnivaldecor` 的目标，装饰须无连锁记录或距上次连锁超过 60 秒。首次检查及选中目标后设置 15～30 秒等待，低燃料营火另走 `ADDFUEL`。选中礼炮时派发 `ACTIONS.ACTIVATE`，经 `CanActivate` → `DoActivate` → `OnActivate` 调用 `FireCannon(inst, false)`，仅开本炮 | 主模拟；有 `minigame_spectator` 时跳过选目标 | [[reference/prefabs/carnival-crows#关联机制导航|小乌鸦的装饰互动]] [选目标](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L82-L120) [动作](../../../raw/current/scripts/actions.lua#L3096-L3108) [等待与过滤](../../../raw/current/scripts/tuning.lua#L6001-L6003) |
| 关联 Prefab：`carnival_confetti_fx`／`carnival_sparkle_fx`／`carnival_streamer_fx` | 三色各自 `prefabs` 声明并在开火 10 帧后落点生成；本体只持 fx 名，无其他特效 | 主模拟生成，非专服才出画面 | [[reference/prefabs/carnival_confetti_fx#注册与构造]]；[生成](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L29-L32) |
| 关联 Prefab：`carnival_gametoken` | 唯一投币消耗品（1 枚 1 发），流向主章节见代币页 | 投币时由 `trader` 删除 | [[reference/prefabs/carnival-tokens#货币流向]]；[门禁](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L80-L82) |
| 关联 Prefab：`collapse_small` | 拆除时落点生成并 `SetMaterial("wood")` | 主模拟 | [调用](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L21-L23) |
| 资源 | 本体 assets＝`anim/carnival_cannon.zip`＋各变体 build zip；包体 assets 传 `nil`（复用本体 bank／build）；落位音效 `summerevent/cannon/place`、FX 自带炮声 | 包内容未解包 | [资产](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L165-L169) |
| 名称 | `STRINGS.NAMES.CARNIVALCANNON_CONFETTI`＝彩纸大炮、`_SPARKLE`＝亮片大炮、`_STREAMER`＝彩带大炮，`_kit` 三键为「…大炮套装」 | 显示名按 prefab 名取；`nameoverride = "carnivalcannon"` 只用于 examine 键 | [三色名](../../../raw/current/scripts/languages/chinese_s.po#L342849-L342877) |

## 常见陷阱与限制

- **误区：投币与直接激活等价**。两条路径都开炮，但只有投币（`OnAcceptItem`）传 `chain = true`，玩家自己点炮不会带动旁边的炮；反过来，`ChainActivate` 复用 `trader.onaccept` 直接给邻居开火，**不经** `AbleToAcceptTest`，所以连锁不消耗邻居的代币、也不要求它有库存。[两路](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L65-L73)、[连锁](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L39-L48)
- **误区：冷却期投币会给出「冷却中」提示**。`AbleToAcceptTest` 在非 `inactive` 时只返回 `false`，没有 message；`CARNIVALGAME_INVALID_ITEM` 那条串是「物品不对」分支的失败串，别把它当冷却提示。[门禁分支](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L75-L84)
- **边界：连锁不读 `_lastchaintime`**。这个字段只由 `FireCannon(chain = true)` 写入，唯一消费者是乌鸦 brain 的挑选过滤（60 秒）；礼炮自身的连锁与外部 `FireCannon` 调用都不看它。[写入](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L59-L62)、[唯一消费者](../../../raw/current/scripts/brains/carnival_crowkidbrain.lua#L102-L110)
- **边界：拆除返还的是 1 个套件，不是纯损失**。锤击按 `ceil(1 × 0.5)` 掉 1 个同色套件，拆解杖按 100% 返还 1 个；两条路径都不额外掉材料。套件也能在奖品摊位按 18 张奖票补买（见 [[reference/prefabs/carnival-prizebooth#奖品货架与分价]]），但原地重摆不必再买。[拆除](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L20-L27)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1595-L1597)、[购买行](../../../raw/current/scripts/recipes.lua#L1206-L1208)
- **边界：礼炮不检查活动事件，活动后照旧能开炮**。本体构造里没有 `IsSpecialEventActive`，开火、投币、连锁都不看活动；活动门禁落在**商家**的构造期，而且只决定「这一台宿主这次要不要存在」：活动外构造的宿主在构造末尾排一个 0 延迟 `Remove`，所以「活动外新造的宿主不营业」成立；但**活动结束后已在世界里的宿主不会被这条删掉，也不因此即时停售**——它的 `prototyper` 树和宿主货架配方都不带活动过滤。礼炮套件的货源更不是宿主，而是奖品摊位的 18 张奖票配方（`carnivalcannon_*_kit`，无 `require_special_event`），摊位本体同样不检查活动。所以「活动外新造宿主不营业」「活动外不能开炮」是两件事，不能合成一条「活动外新买入口全断」的通则：只要摊位与奖票还在，套件就能补买；**投币只认代币**——`trader` 的 `AbleToAcceptTest` 只接受 `carnival_gametoken`，奖票不能投，且该炮必须处于待发（带 `inactive` 标签）才收，冷却期内的投币直接被拒；奖票的用途是去摊位按 18 张换套件，代币的用途才是礼炮投币与连锁，两者别混。奖品摊位的 21 条货架配方都没有 `require_special_event`（[[reference/prefabs/carnival-prizebooth#奖品货架与分价]]），小乌鸦的投喂奖励回调 `DropRewards` 同样没有活动门禁，只要那只小乌鸦还在，投喂零食仍给 3–8 张奖票＋1 枚代币。反例：活动期买下未用的代币，活动后在已摆好且待发的礼炮上照样能投、能连锁。所以本页不承诺「活动外一定没代币／没奖票／一定不能开炮」。[构造](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L97-L162)、[宿主构造期自毁](../../../raw/current/scripts/prefabs/carnival_host.lua#L212-L214)、[套件配方](../../../raw/current/scripts/recipes.lua#L1206-L1208)、[奖励回调](../../../raw/current/scripts/stategraphs/SGcarnival_crowkid.lua#L16-L38)、[无活动过滤](../../../raw/current/scripts/recipes.lua#L1197-L1217)
- **边界：三色差异只有 build 与 fx 名**。bank 与 `idle`／`shoot`／`cooldown` 动画同名，`assets` 里 `bank` 与 `build` 相同时会声明两个同路径 zip。[条目](../../../raw/current/scripts/prefabs/carnival_cannons.lua#L4-L17)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行实读 carnival_cannons.lua 全文，核验 3 个本体／3 个包体／3 个 placer 的注册来源、两路触发、连锁与冷却时序、拆除与掉落、装饰计值、FX 与名称键；跨文件核验 `trader.deleteitemonaccept` 默认删除、`activatable` 的 `inactive` 标签 watcher、`lootdropper` 的 `droprecipeloot` 默认值与空 `loot` 表下回读拆解配方的分支、`destroystructure` 的 100% 返还公式、`MakeDeployableKitItem`／`MakePlacer` 的形参位置；全库反查 `carnivalcannon` 标签只在 carnival_cannons.lua 添加；`FireCannon` 的外部调用点共 3 处 `:FireCannon()`（`carnivalgame_common.lua` :190、`carnivalgame_golf_tee.lua` :68、`carnivalgame_golf_hole.lua` :11，均是 12 格随机挑一台、不带 chain），小乌鸦 brain 不直接调用而走 `ACTIONS.ACTIVATE`→`OnActivate` 的间接路径。外部复检补核：`ChainActivate` 的源炮清醒判定与「每跳一台、各自计时」的递推、0.3～0.4 秒的计时起点（调用 `FireCannon` 当刻）、四条入口的门禁差异（玩家动作层的燃烧守卫、猫走地面 `CATPLAYGROUND` 的 activatable＋0.25 概率分支、投币走 `trader`、外部 `FireCannon` 无门禁），以及连锁只按当刻 `inactive` 筛、无 visited 集合（冷却期外可被回选）与活动后仍存在的奖票来源（摊位货架无 `require_special_event`、小乌鸦投喂奖励回调无活动门禁）。未覆盖：动画时长与外观、FX 在活动布局中的实际密度、连锁在多台礼炮间的完整时序（只核到单跳实现与递推条件）。
- Steam buildid 26797476 定向核验三色 placer 的精确注册、套装货源、预览消费及默认部署分支。
- 游戏运行：未运行游戏；validation 保持 source-reviewed。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]、[[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]。
