---
title: "岩石（cavein_boulder）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "洞穴落石岩石可搬运或采掘；地震落地时若有距落点小于 1 单位的可见玩家，岩石碎裂移除，否则尝试用五块合格的既有岩石成阵。"
aliases: ["cavein_boulder", "岩石", "洞穴落石岩石", "洞穴落石成阵", "洞穴落石怎么挖", "落石石阵", "cavein_boulder_kettlebell", "巨石哑铃"]
tags: [prefab, item, equipment, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cavein_boulder.lua", "components/caveins.lua", "components/quaker.lua", "components/heavyobstaclephysics.lua", "components/lootdropper.lua", "components/submersible.lua", "map/bunches.lua", "map/bunch_spawner.lua", "map/forest_map.lua", "map/caves_retrofit_land.lua", "map/static_layouts/retrofit_moonmush.lua", "tuning.lua", "languages/chinese_s.po", "simutil.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩石（cavein_boulder）

## 快速判断

- 职责与适用：洞穴里可采掘、可举上身体槽的落石。官方简中名为「岩石」。地震可投下岩石，地图生成也可放置岩石。[构造与挂载](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L568-L627)、[地震](../../../raw/current/scripts/components/quaker.lua#L409-L428)、[地图簇](../../../raw/current/scripts/map/bunches.lua#L94-L102)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L343445-L343447)
- 优先使用：找地震生成入口、落地去留与成阵条件，见[地震与石阵](#地震与石阵)。调采掘或搬运，见[采掘、搬运与存档](#采掘搬运与存档)。
- 重要副作用：落地回调命中可见且距落点严格小于 1 单位的玩家时，会出低档尘并移除落石。此时地震撞击已经结算。中心高石在石阵抬高时禁拾取和正常采掘。[撞击](../../../raw/current/scripts/components/quaker.lua#L196-L229)、[落地](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L494-L517)、[玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[拾取与采掘](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L120-L123)
- 修改边界：落尘注册归 [[reference/prefabs/cavein_dust_low]]；远古守护者的可挖块状废墟归 [[reference/prefabs/cave-rock-obstacles#块状废墟]]。改变一般洞穴碎屑或地震落点，应查地震宿主。[生成](../../../raw/current/scripts/components/quaker.lua#L329-L376)、[同厂注册](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L693-L695)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cavein_boulder` | `fn` 两端先挂 `heavy`、`boulder`、`caveindebris` 标签和重障碍物理；主模拟挂 `heavyobstaclephysics`、`workable`、`lootdropper`、`inventoryitem`、`equippable` 等并设置坠落回调 | 同一实体在散石、阵脚、被抬高的中心石和搬运之间切换，身体槽 `BODY`，禁止放入普通容器。[注册](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L693-L695)、[工厂](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L568-L629)、[形态设置](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L242-L289) |

### 巨石哑铃

`cavein_boulder_kettlebell`（巨石哑铃）是 `cavein_boulder` 的 `type = "item"` 皮肤。初始化清除原 `swap_boulder` 覆写、写入该皮肤的 `symbolswapdata`，再应用皮肤 build。举起时用 `OverrideItemSkinSymbol` 覆写持有者的 `swap_body`，回退符号取岩石当前的 `variation`。清除皮肤时强制重套当前变体。[皮肤声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3228-L3236) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L465-L468) [精确简中键](../../../raw/current/scripts/languages/chinese_s.po#L398355-L398357) [应用和清除](../../../raw/current/scripts/prefabskin.lua#L1808-L1816) [装备与变体](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L212-L239)

带皮肤的合格岩石也会入阵。成阵对每块入阵岩石调用 `SetVariation`。若归一后的变体确实改变且有值，它会用默认岩石 build `swap_cavein_boulder` 覆写地面 `swap_boulder`，并写入该变体的 `symbolswapdata`。若变体改为 `nil`，地面符号分支会清除 `swap_boulder` 覆写。成阵时 Lua 保留 `skinname`。[筛选](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L454-L469) [成阵调用](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L431-L434) [符号分支](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L222-L239)

## 地震与石阵

| 阶段 | 条件与结果 | 证据 |
|---|---|---|
| 地图放置 | 洞穴档案馆封路位置可放 `rubble2` 簇标记，簇生成器按该键查表并在合格泥土地块放置岩石；月亮蘑菇林旧图补建布局也可直接放岩石 | [封路标记](../../../raw/current/scripts/map/forest_map.lua#L768-L790)、[簇定义](../../../raw/current/scripts/map/bunches.lua#L94-L102)、[查表](../../../raw/current/scripts/map/bunch_spawner.lua#L156-L171)、[取地块并放置](../../../raw/current/scripts/map/bunch_spawner.lua#L137-L148)、[补建入口](../../../raw/current/scripts/map/caves_retrofit_land.lua#L147)、[布局实体](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L2887) |
| 地震选型 | 蚁狮洞穴袭击发 `ms_miniquake`，请求半径 4、最小半径 1.5、3.5 秒内安排 30 次尝试，回调指定此岩石。普通地震在暗影裂隙活跃且掷运命中时改选岩石。两路都要找到合法落点；`SpawnDebris` 先有区域的基础碎屑候选才套用改选 | [蚁狮请求](../../../raw/current/scripts/components/caveins.lua#L68-L82)、[小地震消费者](../../../raw/current/scripts/components/quaker.lua#L618-L647)、[改选条件](../../../raw/current/scripts/components/quaker.lua#L409-L428)、[落点门禁](../../../raw/current/scripts/components/quaker.lua#L384-L407)、[候选及替换](../../../raw/current/scripts/components/quaker.lua#L329-L335) |
| 下落与去留 | 地震从高度 35 放下岩石，加预警影并推 `startfalling`。落在合法且远离洞的地面时，`quaker` 先按重碎屑处理附近对象；本例密度值 0 走保留和 `stopfalling`。岩石回调查距离严格小于 1 的可见玩家，未传入存活筛选，可见幽灵也会命中；正好 1 或实体不可见的玩家跳过。无人命中时尝试成阵。若刚落地的岩石仍未入阵，先生成低档尘并放声。落点半径 1 内查到已成阵岩石时，只移除这块刚落地的岩石；否则把它放到原落点的地面并转为障碍物 | [生成与开落](../../../raw/current/scripts/components/quaker.lua#L348-L373)、[撞击门禁](../../../raw/current/scripts/components/quaker.lua#L180-L229)、[保留分支](../../../raw/current/scripts/components/quaker.lua#L265-L284)、[玩家分支](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L494-L501)、[距离与可见性筛选](../../../raw/current/scripts/simutil.lua#L159-L172)、[重叠半径](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L40)、[落石去留](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L503-L517)、[恢复障碍态](../../../raw/current/scripts/components/heavyobstaclephysics.lua#L149-L159) |
| 成阵与解阵 | 半径 2.5 内找到五块同注册、未成阵、未抬高、物理上非坠落中的岩石时，以其平均位置摆成一高四低。刚落地的触发者仍在物理坠落态，扫描时不会计入五块。阵脚移出场景可使中心石播放下落，阵脚通过跟踪中心石事件解阵 | [筛选与半径](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L35-L42)、[筛选](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L454-L469)、[落地回调先于物理切换](../../../raw/current/scripts/components/heavyobstaclephysics.lua#L149-L159)、[队形](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L371-L380)、[重排和跟踪](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L406-L452)、[解阵](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L521-L552) |

## 采掘、搬运与存档

- 初始需 3 点 `MINE` 工作量。共享表为石头 ×2，再分别按基础 40%／10% 加石头／燧石各一条，概率可受幸运修正。阵脚由带 `working` 状态的工人挖尽时，掉落会朝工人抛出；其余常规分支调用 `DropLoot` 后移除原石。[工作量](../../../raw/current/scripts/tuning.lua#L863)、[挂载](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L607-L623)、[掉落](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L27-L33)、[幸运](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[结算](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L100-L123)
- 主模拟的重障碍回调切到物品态时清除岩石的抬高／成阵态与相关任务。搬运用 `BODY` 及重物移速倍率。沉海交 `submersible`，仅在生成水下包装成功时由它持有，见 [[reference/components/submersible]]。[持取状态](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L474-L492)、[装备与组件](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L610-L627)、[水下包装](../../../raw/current/scripts/components/submersible.lua#L181-L195)
- 写档记录 `variation`、抬高／成阵标志和未结束的坠落目的地。预载若已有 `skinname`，直接赋 `variation`，跳过 `SetVariation` 的地面符号重写。其余岩石在预载时调用 `SetVariation`。未抬高且仍有坠落坐标的岩石定位到目标地面；阵脚在加载后阶段取回 `entitytracker` 已恢复的中心石并恢复监听。[存读档实现](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L291-L325)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 入口 |
|---|---|---|
| 组件 `heavyobstaclephysics` | 主模拟接入物品／障碍和地震坠落态，并在状态变化时刷新小地图与动作条件 | [[reference/components/heavyobstaclephysics]]。[回调挂载](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L596-L602) |
| 组件 `caveins`／`quaker` | 预警阶段落的是 `cavein_debris`，袭击阶段才由 `quaker` 生成真实岩石 | [[reference/components/caveins]]。[预警／请求](../../../raw/current/scripts/components/caveins.lua#L48-L82)、[消费者](../../../raw/current/scripts/components/quaker.lua#L618-L647) |
| 关联 Prefab `cavein_dust_low`／`cavein_dust_high` | 落地与成阵的表现，中心抬高位用高档尘 | [[reference/prefabs/cavein_dust_low]]。[成阵和散石](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L421-L439)、[落地](../../../raw/current/scripts/prefabs/cavein_boulder.lua#L494-L515) |

## 验证记录

- 同版定向核对巨石哑铃的注册、译名、举起时的覆写、成阵与预载时的地面符号处理。

- 源码审阅：Steam buildid 26797476，覆盖注册、地图放置、两路地震生成、落地、成阵与解阵、采掘、搬运及读档回调。
- 未覆盖：所有地震落点或撞击例外、小地图图标调度的边缘情况和皮肤的资源表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
