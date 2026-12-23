---
title: "穴居猴桶与月亮码头地标"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴的穴居猴桶放出并补充穴居猴。月亮码头的猴子柱照明，非自然传送门吐物，损坏的机器可锤拆。新世界的码头支线由岛中心、方向和安全范围三种布局标记引导。"
aliases: ["monkeybarrel", "monkeypillar", "monkeyisland_portal", "monkeyisland_portal_debris", "穴居猴桶", "猴子柱", "非自然传送门", "损坏的机器", "月亮码头地标", "猴岛传送门", "猴岛传送门吐什么", "向非自然传送门交月熠", "猴岛废料怎么获得", "穴居猴桶怎么拆", "monkeybarrel_ruinsrespawner_inst", "monkeybarrel_spawner", "monkeyisland_center", "monkeyisland_direction", "monkeyisland_dockgen_safeareacenter", "月亮码头生成标记"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/monkeybarrel.lua", "prefabs/monkeypillar.lua", "prefabs/monkeyisland_portal.lua", "prefabs/monkeyisland_portal_debris.lua", "prefabs/ruinsrespawner.lua", "components/childspawner.lua", "components/workable.lua", "components/lootdropper.lua", "components/trader.lua", "components/timer.lua", "components/hermitcrab_relocation_manager.lua", "components/wagpunk_arena_manager.lua", "map/rooms/cave/ruins.lua", "map/static_layouts/monkeyisland_01.lua", "worldsettings_overrides.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/monkeyisland_center.lua", "prefabs/forest.lua", "map/forest_map.lua", "map/layouts.lua", "map/monkeyisland_worldgen.lua", "map/static_layouts/monkeyisland_01_small.lua", "gamelogic.lua", "map/retrofit_savedata.lua", "map/ocean_retrofit_island.lua", "map/static_layouts/monkeyisland_retrofitsmall_01.lua", "prefabs/dock_kit.lua", "savefileupgrades.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 穴居猴桶与月亮码头地标

## 快速判断

- 穴居猴桶在洞穴布点，受击尝试放猴，锤尽结算桶内掉落。月亮码头的猴子柱负责照明，损坏的机器是可独立锤拆的布景。[洞穴布点](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L58-L73) [锤桶](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L44-L64) [柱光源](../../../raw/current/scripts/prefabs/monkeypillar.lua#L74-L87) [机器锤拆](../../../raw/current/scripts/prefabs/monkeyisland_portal_debris.lua#L77-L81)
- 非自然传送门在岛上朝外吐物。平时受计数上限限制。另可由日周期或交月熠尝试触发一批事件吐物，触发时要求传送门已启用且附近有人。[周期吐物](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L184-L203) [事件清单](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L220-L253) [触发条件](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L255-L307)

## 穴居猴桶

`monkeybarrel` 实显「穴居猴桶」，部分洞穴房间布置 `monkeybarrel_spawner`，它生成时改用 `monkeybarrel_ruinsrespawner_inst` 的注册名并排定初建桶体。该刷新器响应遗迹重置时，只有记录中没有桶体才补建。构造为[[reference/prefabs/monkey|穴居猴]]设置住客上限，默认每桶随机 3–4 只，放猴与补充周期的默认基准分别为 30 秒和 120 秒，可由洞穴世界设置调整。设为从不时工厂将内池置空，并停用这两条世界设置计时器。[注册](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L258-L259) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348330-L348332) [废墟生成工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L103) [空位补建](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L15-L34) [重置接线](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L68-L71) [住客组件](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L180-L199) [基准](../../../raw/current/scripts/tuning.lua#L6071-L6074) [每段长度](../../../raw/current/scripts/tuning.lua#L19-L20) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2134-L2165)

地震预警或危险事件暂停日常出巢，通知在外穴居猴回家，并排 60–120 秒后重查安全。酸雨状态变化后排延时复查，仍有酸雨时才触发危险。安全检查若仍有酸雨就再排，条件解除才重新开启日常出巢。猴子实际进桶时，回巢回调令其尝试丢出库存。锤击和点燃另走尝试放猴的路径，仍受有住客、实体清醒等组件门禁。作祟还需通过概率判定，并在 25 范围找到符合标签的目标，才复用受击回调。[危险和回巢](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L66-L123) [危险接线](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L210-L234) [放出和作祟](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L56-L64) [作祟门禁](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L125-L150) [住客门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727) [尝试放出](../../../raw/current/scripts/components/childspawner.lua#L758-L778)

桶初始有 4 点锤击工作量。末击也先走受击，再结算掉落，播木质碎裂并移除。固定掉两份粪肥和两个香蕉，两种奇珍杂件各独立有 1% 基础机会。附加概率可经有效作业者的运气修正。[工作量与回调](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L201-L208) [到末击顺序](../../../raw/current/scripts/components/workable.lua#L145-L166) [碎裂和表](../../../raw/current/scripts/prefabs/monkeybarrel.lua#L21-L54) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [分条结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)

## 猴子柱

`monkeypillar` 实显「猴子柱」。岛上布局可指定造型编号，非地图填充的普通构造会在 1–4 号中随机选取，存读档保留该编号。柱有半径 0.6 的障碍碰撞和半径 2.5 的光源。主模拟每隔 15 秒再加不足 10 秒设置一次动作标记，下次动画结束才消费标记，睡眠取消排程，唤醒再排。工厂只接检查、覆雪与表现，没有采掘或锤拆组件。[注册](../../../raw/current/scripts/prefabs/monkeypillar.lua#L120) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348350-L348352) [布景编号例](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L579-L587) [动画与保存](../../../raw/current/scripts/prefabs/monkeypillar.lua#L10-L61) [光、组件与初始化](../../../raw/current/scripts/prefabs/monkeypillar.lua#L74-L117)

## 非自然传送门

`monkeyisland_portal` 实显「非自然传送门」，由月亮码头静态布景摆放。主模拟挂探测、交易和吐物计时，提供投贡与吐物流程。原厂没有玩家跳入或跨分片迁移接线。它还会上报世界注册事件，供隐士蟹迁居和瓦格斯塔夫场地的管理器取坐标，与[[reference/prefabs/monkeyqueen#岛上女王与收礼门禁|月亮码头女王]]共同确定布局方向。[注册](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L453-L454) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348340-L348342) [岛上布点](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L557-L564) [工厂接线及上报](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L404-L450) [迁居定位](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L163-L179) [场地定位](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L369-L390)

### 周期吐物

默认每 15 秒结算一次后重排。启用时传送门睡眠暂停这张表的计时，醒来接着走。每次先清掉失效、进 Limbo 或距离达到 80 的旧记录，清记录不会移除实体。记录少于 10 才掷加权表。默认权重合计 43，采下的草、香蕉丛移栽件、猴尾草移栽件、棕榈松果树芽、石头、树枝各 5，发光蟹 2，[[reference/prefabs/powder-monkeys#火药猴的猴屋与礼物|火药猴]] 1，假掉落 10。该表选中的假掉落也会登记。记录满额或加权生成失败时走另一条假掉落路径，备用 FX 不登记。世界设置可停用周期与事件启动，或调整频率和部分权重。[表](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L35-L46) [清理](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L105-L115) [80 的严格边界](../../../raw/current/scripts/entityscript.lua#L1433-L1441) [抽取和记录](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L140-L165) [上限分流](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L184-L194) [睡醒与重排](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L338-L364) [默认值](../../../raw/current/scripts/tuning.lua#L6705-L6713) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2860-L2881) [五项可调权重](../../../raw/current/scripts/worldsettings_overrides.lua#L2883-L2995) [发光蟹译名](../../../raw/current/scripts/languages/chinese_s.po#L347485-L347487) [棕榈松果树芽译名](../../../raw/current/scripts/languages/chinese_s.po#L349515-L349517)

### 月熠与日周期事件

日周期开关打开时，若没有等待表，世界周期变更会排半日后的事件尝试。进入近距 10 会把已有且剩余多于 3 秒的等待缩到 3 秒，探测的远距为 15。未忙时可以交带 `moonstorm_spark` 标签的[[reference/prefabs/moonstorm-spark|月熠]]直接尝试启动。交易先按组件规则收走物品，事件函数才检查世界开关及是否有任一玩家严格小于 20。因此交付成功仍可能不触发事件。启动后置忙、取消等待表并排 3 秒预热。[日周期](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L198-L203) [触发和交易门禁](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L255-L307) [接线](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L416-L437) [默认收走](../../../raw/current/scripts/components/trader.lua#L25-L38) [交易顺序](../../../raw/current/scripts/components/trader.lua#L129-L157)

预热结束先放入采下的草、石头、树枝各两件。香蕉丛移栽件、猴尾草移栽件、火药猴各一件和棕榈松果树芽两件，分别仅在对应权重大于零时加入。事件只看权重是否为正，默认共 11 件，打乱后逐件排程。这些产物不加入周期吐物计数，全部安排完后另排解除忙态。两条吐物路径均可为产物挂[[reference/prefabs/king_cane_fx|跟随光]]。加权结果里能出现的[[reference/prefabs/monkeyisland_portal_fxloot|假掉落]]没有列入事件清单。[抛出与跟随光](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L118-L138) [挂光和周期](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L168-L194) [事件生成与解除忙态](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L205-L253) [棕榈松果树芽译名](../../../raw/current/scripts/languages/chinese_s.po#L349515-L349517)

存档登记有效且持久的周期产物 GUID，读档只重接能找回的对象。计时组件会保留未到期的计时与暂停态。忙标志由构造置为假，事件已经开始逐件排程后，那些单独的延时任务不随存档恢复。[产物引用](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L311-L334) [计时存读](../../../raw/current/scripts/components/timer.lua#L122-L142) [忙态初始化](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L399-L408) [待发任务](../../../raw/current/scripts/prefabs/monkeyisland_portal.lua#L220-L253)

## 损坏的机器

`monkeyisland_portal_debris` 实显「损坏的机器」，由岛上布景独立摆放，有三种造型。布局可单独指定编号，普通构造随机选取并可存档。初始有 3 点锤击工作量，敲尽结算后移除。[[reference/prefabs/wagpunk-bits|废料]]、[[reference/prefabs/clockwork-parts#获得链|齿轮]]和杂件 `trinket_6` 分别掷 85%、25%、25% 的基础机会，实际机会取决于有效作业者运气。造型编号会保存，未锤尽的工作量按组件默认规则不保存。[注册](../../../raw/current/scripts/prefabs/monkeyisland_portal_debris.lua#L96) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L348345-L348347) [岛上布景例](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L966-L974) [掉落与移除](../../../raw/current/scripts/prefabs/monkeyisland_portal_debris.lua#L14-L42) [存读与工作量](../../../raw/current/scripts/prefabs/monkeyisland_portal_debris.lua#L45-L51) [工厂](../../../raw/current/scripts/prefabs/monkeyisland_portal_debris.lua#L73-L91) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [工作量存档](../../../raw/current/scripts/components/workable.lua#L27-L39) [恢复方式](../../../raw/current/scripts/components/workable.lua#L106-L120)

## 月亮码头的生成标记

大、小两种新世界静态布局都写入岛中心和方向点，并把 `monkeyisland_docksafearea` 安全矩形转换为带中心坐标、宽、高的实体记录。地表生成在海洋布景落定后调用 `MonkeyIsland_GenerateDocks`，按中心记录的序号取同序号的方向及安全范围。方向点决定岛的朝向，中心用于找出海起点，安全矩形的严格内边界用于后续码头分支延伸。起始格另按邻接已有码头的检查放置。生成的码头瓦片另写 `dock_tile_registrator` 记录，供进世界后补登记。[大布局两点](../../../raw/current/scripts/map/static_layouts/monkeyisland_01.lua#L86-L104) [小布局两点](../../../raw/current/scripts/map/static_layouts/monkeyisland_01_small.lua#L77-L95) [安全区域转换](../../../raw/current/scripts/map/layouts.lua#L100-L124) [新世界入口](../../../raw/current/scripts/map/forest_map.lua#L884-L897) [名称与记录读取](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L257-L283) [注册名配置](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L356-L372) [定向与起点](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L160-L219) [支线范围](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L52-L55) [支线造瓦片](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L95-L112)

| 注册 | 记录用途与实体构造 | 证据 |
|---|---|---|
| `monkeyisland_center` | 岛中心坐标。与方向点共用仅带 Transform 的工厂，主模拟标为不持久化并安排零延迟移除。 | [共用工厂](../../../raw/current/scripts/prefabs/monkeyisland_center.lua#L1-L16) [中心登记](../../../raw/current/scripts/prefabs/monkeyisland_center.lua#L48) |
| `monkeyisland_direction` | 方向点的坐标与同序号中心比较，用于推算布局朝向。 | [方向登记](../../../raw/current/scripts/prefabs/monkeyisland_center.lua#L49) [朝向判定](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L160-L169) |
| `monkeyisland_dockgen_safeareacenter` | 安全矩形。主模拟构造将 `width`／`height` 初设为 0，`OnLoad` 读入对应字段，也设为不持久化并安排零延迟移除。原版支线生成直接读实体记录中的 `data`。 | [配置读入](../../../raw/current/scripts/prefabs/monkeyisland_center.lua#L20-L45) [安全矩形登记](../../../raw/current/scripts/prefabs/monkeyisland_center.lua#L50) [世界生成读取](../../../raw/current/scripts/map/monkeyisland_worldgen.lua#L269-L279) |

三个注册由地表世界声明，进世界时可按实体记录短暂构造并移除。运行中的隐士蟹迁居和场地定位沿用[非自然传送门](#非自然传送门)一节的女王与传送门注册事件。月亮码头的存档升级项为 `5.12`，先前存档版本未记录或小于 `5.12` 时设置迁移标志。迁移尝试布置 `monkeyisland_retrofitlarge_01`、`monkeyisland_retrofitlarge_02`、`monkeyisland_retrofitsmall_01`、`monkeyisland_retrofitsmall_02` 中的预制布局，先随机选同一编号，再按海域从大到小回退。四套布局自带 `dock_tile_registrator`，此次直接布置预制布局。瓦片的加载登记及下层瓦片恢复见 [[reference/prefabs/dock-kits|码头套装与码头桩]]。[地表加载依赖](../../../raw/current/scripts/prefabs/forest.lua#L436-L438) [从记录实例化](../../../raw/current/scripts/gamelogic.lua#L613-L621) [升级版本判定](../../../raw/current/scripts/gamelogic.lua#L1023-L1028) [迁移项](../../../raw/current/scripts/savefileupgrades.lua#L1240-L1243) [旧档入口](../../../raw/current/scripts/map/retrofit_savedata.lua#L226-L230) [旧档选布局](../../../raw/current/scripts/map/ocean_retrofit_island.lua#L539-L564) [旧档注册点例](../../../raw/current/scripts/map/static_layouts/monkeyisland_retrofitsmall_01.lua#L371-L381) [瓦片登记回调](../../../raw/current/scripts/prefabs/dock_kit.lua#L100-L131)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。非自然传送门突发事件固定六件，香蕉丛、猴尾草、棕榈松果树芽和火药猴分别按权重是否为正追加。仅静态核对，未实机测试。
- 以 Steam build 26474873 核对四个主要注册与简中名、两种猴桶刷新器的注册与接线、洞穴及岛上生成入口、桶的放出和回巢、柱的动画和保存、传送门两条出物链与残骸锤拆。
- `月亮码头的生成标记` 按 Steam build 26797476 局部核对三个注册、大小布局、世界生成、短暂实体构造和旧档迁移。简中名称表未命中三条精确名称键。未实测地图种子与迁移结果。
- 未穷举岛屿布局、穴居猴和火药猴的后续行为、迁居和场地旋转的所有入口。未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
