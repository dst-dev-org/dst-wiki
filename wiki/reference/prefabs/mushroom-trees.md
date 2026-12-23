---
title: "蘑菇树、月亮蘑菇树与蛛网蓝蘑菇树"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "绿、红、蓝蘑菇树分别在春、夏、冬开花喷孢子，砍倒后原地转树桩。月亮蘑菇树由未砍倒的一击启动喷发，砍倒也留桩。蛛网蓝蘑菇树砍击会触发附近蛛巢调查，砍倒掉木头与蜘蛛丝，倒地后删除。"
aliases: ["mushtree_small", "mushtree_medium", "mushtree_tall", "mushtree_moon", "mushtree_tall_webbed", "mushtree_small_stump", "mushtree_medium_stump", "mushtree_tall_stump", "mushtree_moon_stump", "蘑菇树", "绿蘑菇树", "红蘑菇树", "蓝蘑菇树", "月亮蘑菇树", "蛛网蓝蘑菇树", "蘑菇树桩", "蘑菇树开花季节", "砍月亮蘑菇树喷孢子"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mushtree.lua", "prefabs/mushtree_moon.lua", "prefabs/mushtree_webbed.lua", "prefabs/dropperweb.lua", "prefabs/spiderden.lua", "components/growable.lua", "components/periodicspawner.lua", "components/plantregrowth.lua", "components/acidinfusible.lua", "components/lootdropper.lua", "components/workable.lua", "components/timer.lua", "map/rooms/cave/fungusnoise.lua", "map/rooms/cave/bluemush.lua", "map/caves_retrofit_land.lua", "map/layouts.lua", "map/static_layouts/retrofit_moonmush.lua", "map/pointsofinterest.lua", "entityscript.lua", "mainfunctions.lua", "tuning.lua", "util.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蘑菇树、月亮蘑菇树与蛛网蓝蘑菇树

## 快速判断

- 五种树体是洞穴可砍伐的世界植物。普通三色树按对应季节开花喷孢子。月亮蘑菇树由未砍倒的一击开始喷孢子。蛛网蓝蘑菇树每次砍击通知附近蛛巢，砍倒时掉木头与蜘蛛丝。[季节](#普通三色蘑菇树)、[砍月亮蘑菇树](#月亮蘑菇树)、[蛛网与蛛巢](#蛛网蓝蘑菇树)
- 三色树和月亮树砍倒后在原实体上切换为树桩。独立注册的四个 `_stump` 可直接构造同一树桩状态。挖桩再给 1 木头。蛛网树砍倒掉落后随动画删除。[树桩与清理](#蘑菇树桩)
- 五种树体烧尽都直接产 1 灰烬，并以 50% 概率另产 1 木炭，生成对应倒塌 FX 后移除本体。树桩烧尽直接产 1 灰烬并移除。[常规树](../../../raw/current/scripts/prefabs/mushtree.lua#L11-L24)、[月亮树](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L1-L13)、[蛛网树](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L152-L159)
- 树体的交互和补生由主模拟构造。孢子落地、捉取和月亮孢子爆炸走孢子自身逻辑，蘑菇帽的食用和烹饪归产物页。[[reference/prefabs/mushtree-spores]]、[[reference/prefabs/mushrooms]]

## 注册与构造

三个工厂都先构造障碍物理、动画、灯光、地图图标、标签与网络实体，远端在 `SetPristine` 后早退。三色树和蛛网树在分端前声明酸烟同步字段，在非专用服务器环境创建跟随表现。主模拟挂载砍伐、检视、掉落、燃烧和存档分支。名称取简中 `STRINGS.NAMES`，四个桩入口沿用原树体基础显示名。[三色工厂](../../../raw/current/scripts/prefabs/mushtree.lua#L670-L748)、[月亮工厂](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L249-L326)、[蛛网工厂](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L252-L334)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L348825-L348847)

| 注册名与简中基础名 | 工厂与主要差异 | 正常砍倒 |
|---|---|---|
| `mushtree_small`，绿蘑菇树 | 共享 `maketree` 传 `small`，春季开花，`spore_small`。[数据](../../../raw/current/scripts/prefabs/mushtree.lua#L311-L323)、[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867) | 10 工作点，1 木头＋1 绿蘑菇帽，留桩。 |
| `mushtree_medium`，红蘑菇树 | 共享 `maketree` 传 `medium`，夏季开花，`spore_medium`。[数据](../../../raw/current/scripts/prefabs/mushtree.lua#L324-L336)、[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867) | 10 工作点，1 木头＋1 红蘑菇帽，留桩。 |
| `mushtree_tall`，蓝蘑菇树 | 共享 `maketree` 传 `tall`，冬季开花，`spore_tall`，带 `webbable`。[数据](../../../raw/current/scripts/prefabs/mushtree.lua#L337-L350)、[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867) | 15 工作点，2 木头＋1 蓝蘑菇帽，留桩。 |
| `mushtree_moon`，月亮蘑菇树 | 独立文件的 `maketree`，使用 `mutatedmushroom_tree_build`，砍击触发 `spore_moon`。[数据](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L76-L91)、[注册](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L360-L365) | 15 工作点，2 木头＋1 月亮蘑菇帽，留桩。 |
| `mushtree_tall_webbed`，蛛网蓝蘑菇树 | 独立 `fn`，使用 `mushroom_tree_webbed`，有 `webbed` 标签和专用共享掉落表。[构造](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L252-L334)、[注册](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L339) | 向上取整的半份高树工作量，即 8 工作点，1 木头和 1–3 蜘蛛丝；倒地删除。 |

工作量取 `MUSHTREE_CHOPS_*` 常量和各工厂的 `SetWorkLeft` 入参，蛛网树的概率丝见专节。[常量](../../../raw/current/scripts/tuning.lua#L826-L830)、[三色砍倒](../../../raw/current/scripts/prefabs/mushtree.lua#L626-L633)、[月亮砍倒](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L222-L230)、[蛛网工作量](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L320-L331)

## 普通三色蘑菇树

- 洞穴的 `FungusNoiseForest` 同时登记三种树为分布候选。每棵树自身还会在短、常、高三个缩放阶段间循环，出厂随机一档，比例分别为 0.9、1、1.1。成长先走 `growonly` 的阶段回调播动画，14 帧后若仍是树体再推进阶段。三档缩放与绿、红、蓝三个注册独立，树体种类、亮灯和砍伐配置取注册传入的表。[房间](../../../raw/current/scripts/map/rooms/cave/fungusnoise.lua#L9-L23)、[阶段](../../../raw/current/scripts/prefabs/mushtree.lua#L239-L306)、[循环接线](../../../raw/current/scripts/prefabs/mushtree.lua#L751-L757)、[调度](../../../raw/current/scripts/components/growable.lua#L121-L150)
- 出厂若在对应季节就切到开花 build。季节变化时，排 0–3 个时间段的随机延迟，再播变化动画并于 14 帧后切状态。切到开花启动对应孢子，变化动画结束还会在树活跃且仍开花时触发一次生成尝试。切回常态或变桩时停止喷发。读档先恢复已保存的 `treestate`，与当前季节不符时再排切换。[变化和启动条件](../../../raw/current/scripts/prefabs/mushtree.lua#L451-L485)、[季节监听与延时](../../../raw/current/scripts/prefabs/mushtree.lua#L526-L575)、[出厂分支](../../../raw/current/scripts/prefabs/mushtree.lua#L814-L825)、[读档分支](../../../raw/current/scripts/prefabs/mushtree.lua#L635-L657)
- 生成器通常每隔 40–100 秒尝试一次，在树周围 20 世界单位内先排除带 `INLIMBO` 标签的实体，再累计同一注册的孢子，达到 10 个时跳过本次。睡眠停表，唤醒后按原到期点决定提前调度或补一次。酸雨灌注后的异步初始化把同种密度阈值调到 15、间隔改为 30–60 秒；退出灌注后等待恢复任务才复原。普通树给可腐坏掉落设置酸雨新鲜度，感应仍需收到 `loot_prefab_spawned` 且有效暴露时间大于零。[[reference/prefabs/mushtree-spores]]、[休眠与唤醒](../../../raw/current/scripts/prefabs/mushtree.lua#L408-L449)、[灌注调节](../../../raw/current/scripts/prefabs/mushtree.lua#L111-L132)、[退出与恢复](../../../raw/current/scripts/prefabs/mushtree.lua#L134-L159)、[有效暴露时间](../../../raw/current/scripts/prefabs/mushtree.lua#L45-L55)、[易腐掉落结算](../../../raw/current/scripts/prefabs/mushtree.lua#L161-L173)、[监听](../../../raw/current/scripts/prefabs/mushtree.lua#L795-L800)、[排除标签](../../../raw/current/scripts/components/periodicspawner.lua#L126)、[密度](../../../raw/current/scripts/components/periodicspawner.lua#L150-L181)、[默认间隔](../../../raw/current/scripts/components/periodicspawner.lua#L14-L31)、[计时](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102)、[基础阈值](../../../raw/current/scripts/tuning.lua#L832-L835)
- 树体保存酸雨暴露和恢复计时。加载回调的相应分支读取工厂配置 `data` 上的字段，保存值在 `loaddata`，所以此分支未恢复已保存的酸雨时长。当前酸雨仍可在 `acidinfusible` 初始化时重新触发灌注。蛛网树在自身读档分支直接读取保存值。[保存](../../../raw/current/scripts/prefabs/mushtree.lua#L353-L361)、[普通恢复分支](../../../raw/current/scripts/prefabs/mushtree.lua#L635-L668)、[酸雨初始化](../../../raw/current/scripts/components/acidinfusible.lua#L3-L9)、[蛛网恢复分支](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L197-L220)

## 月亮蘑菇树

- 洞穴月亮蘑菇林入口把月亮蘑菇树纳入分布表。树体构造配置 `spore_moon`，随即停止生成器。一次砍击后若 `workleft > 0`，`ForceNextSpawn` 直接执行一次生成尝试，再排下一次。尝试沿用半径 20 的密度门，排除 `INLIMBO` 后同一注册的孢子达到 10 个时受阻，随后仍按默认 40–100 秒重排。再次未砍倒的工作会重新触发尝试与计时，砍倒则变桩停表。[房间配置](../../../raw/current/scripts/map/rooms/cave/bluemush.lua#L160-L174)、[构造接线](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L304-L319)、[砍击](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L155-L166)、[变桩与最后一击](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L180-L230)、[排除标签](../../../raw/current/scripts/components/periodicspawner.lua#L126)、[密度](../../../raw/current/scripts/components/periodicspawner.lua#L150-L181)、[尝试后重启](../../../raw/current/scripts/components/periodicspawner.lua#L210-L214)、[别名定义](../../../raw/current/scripts/components/periodicspawner.lua#L256-L257)
- 读档时若保存了运行中的 `periodicspawner` 剩余时间，组件先排回生成任务。随后树体回调恢复普通树外观、切回桩或执行烧尽。桩分支会停生成器。树体的冬季门槛在周围补生的 `plantregrowth`，砍击喷发并不查季节。[生成器存读档](../../../raw/current/scripts/components/periodicspawner.lua#L236-L252)、[加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[月亮树加载](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L232-L247)、[补生季节](../../../raw/current/scripts/components/plantregrowth.lua#L36-L50)

## 蛛网蓝蘑菇树

- 既有洞穴扩建的 `retrofit_moonmush` 布局有直接放置。运行中，穴居悬蛛的网巢 `dropperweb` 出厂把 `lastwebtime` 设为当前时间。每次唤醒用当前时间减此记录，严格超过一个世界日才扫描，提前返回保留原记录。半径 20 内所有带 `webbed` 标签的实体都占名额，满 6 个即停止替换。每成功将一个随机 `webbable` 候选换成蛛网树，循环就暂把记录推进一天并增加一个名额。通过时间门的唤醒最终把记录写为当前时间，名额已满或候选为空也会写入。普通蓝蘑菇树在变桩时保留 `webbable`，所以蓝菇桩可进入候选。[扩建调用](../../../raw/current/scripts/map/caves_retrofit_land.lua#L147)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L1273)、[放置对象](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L1723-L1729)、[网巢唤醒](../../../raw/current/scripts/prefabs/dropperweb.lua#L25-L57)、[网巢挂载](../../../raw/current/scripts/prefabs/dropperweb.lua#L125-L129)、[半径与上限](../../../raw/current/scripts/tuning.lua#L829-L830)、[蓝树标签](../../../raw/current/scripts/prefabs/mushtree.lua#L694-L702)、[桩转换](../../../raw/current/scripts/prefabs/mushtree.lua#L577-L624)
- 每次工作都向半径 20 内带 `spiderden` 的实体发 `creepactivate`，携带当前工作者作目标。网巢消费者按内部数量至多派两只穴居悬蛛；普通蛛巢消费者还检查存活、未冻及现有调查者。最后一击同样先发事件，再掉落并播放倒地动画，`animover` 删除实体。[砍击与通知](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L169-L195)、[网巢标签](../../../raw/current/scripts/prefabs/dropperweb.lua#L92-L95)、[网巢派出](../../../raw/current/scripts/prefabs/dropperweb.lua#L13-L23)、[普通蛛巢派出](../../../raw/current/scripts/prefabs/spiderden.lua#L398-L425)
- 共享掉落表保证 1 木头、1 蜘蛛丝，另外两个蜘蛛丝分别按 0.3 基础概率独立掷点。最后一击仍在 `workable` 的工作回调中执行掉落，组件可读有效的最后工作者来调整两次概率。依赖表列出的 `blue_cap` 没进入这张实际战利品表。该工厂使用酸雨表观两阶段与存读档，砍挖接线只有 CHOP 处置分支。[掉落表](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L7-L24)、[工作者记录](../../../raw/current/scripts/components/workable.lua#L146-L155)、[运气与概率表](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[共享表循环](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[酸雨存读档](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L197-L220)、[组件接线](../../../raw/current/scripts/prefabs/mushtree_webbed.lua#L313-L334)

## 蘑菇树桩

| 可直接生成的注册 | 基础显示名 | 工厂入口与用途 |
|---|---|---|
| `mushtree_small_stump` | 绿蘑菇树 | 共享工厂传 `stump`，绿蘑菇林的蘑菇伐木者遗骸布局可直接布置。[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867)、[布局](../../../raw/current/scripts/map/pointsofinterest.lua#L62-L67) |
| `mushtree_medium_stump` | 红蘑菇树 | 共享工厂传 `stump`，红蘑菇林遗骸布局可直接布置。[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867)、[布局](../../../raw/current/scripts/map/pointsofinterest.lua#L54-L59) |
| `mushtree_tall_stump` | 蓝蘑菇树 | 共享工厂传 `stump`，蓝蘑菇林遗骸布局可直接布置。[注册](../../../raw/current/scripts/prefabs/mushtree.lua#L859-L867)、[布局](../../../raw/current/scripts/map/pointsofinterest.lua#L46-L51) |
| `mushtree_moon_stump` | 月亮蘑菇树 | 月亮树工厂传 `stump`，主模拟直接执行变桩。[注册](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L360-L365)、[构造分支](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L323-L334) |

- 三色和月亮树砍倒的结算都在现有实体内调用 `makestump`，保留原树体注册的实例并写 `stump` 标记。直接生成桩的工厂也用 `SetPrefabName(name)` 把内部 prefab 设回树体名。生成收尾优先采用该身份，存档用内部 prefab 名和另存的桩标记，读档据标记恢复。三色树先掉落再变桩，月亮树先变桩再掉落。[三色名称](../../../raw/current/scripts/prefabs/mushtree.lua#L728-L733)、[三色砍倒与读档](../../../raw/current/scripts/prefabs/mushtree.lua#L626-L646)、[月亮树名称](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L273-L285)、[月亮树砍倒与读档](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L222-L247)、[生成后身份](../../../raw/current/scripts/mainfunctions.lua#L387-L406)、[取名称](../../../raw/current/scripts/entityscript.lua#L840-L844)、[保存身份](../../../raw/current/scripts/entityscript.lua#L248-L252)、[保存桩标记](../../../raw/current/scripts/prefabs/mushtree.lua#L353-L361)、[月亮桩存标记](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L94-L97)
- 变桩切成 1 点 DIG，挖掘出 1 木头并删除，烧完直接生成 1 灰烬并删除。变桩时若 `decay` 尚无计时，会定 30±15 世界日后移除。到期若实体休眠，会在半径 6 按名单清理地上同类物品总计只留第一个，排除入库与着火者。醒着时播小烟团再删桩。三色的清理名单含木头、三色帽和木炭，月亮的换成木头、月亮蘑菇帽和木炭。[三色变桩](../../../raw/current/scripts/prefabs/mushtree.lua#L577-L624)、[三色挖桩和烧尽](../../../raw/current/scripts/prefabs/mushtree.lua#L21-L29)、[三色到期](../../../raw/current/scripts/prefabs/mushtree.lua#L201-L236)、[月亮挖桩和烧尽](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L10-L18)、[月亮计时](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L190-L220)、[计时完成事件](../../../raw/current/scripts/components/timer.lua#L31-L49)、[月亮到期](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L42-L72)、[基准](../../../raw/current/scripts/tuning.lua#L3223-L3227)、[随机区间](../../../raw/current/scripts/util.lua#L547-L549)
- 三色和月亮树即使切为桩仍挂 `plantregrowth`，可在附近地形合格且 `mushtree` 密度不足时派生同种新树。补生基准 3 个世界日、±20% 取样，三色只在各自的开花季累计时间，月亮在冬季累计，另乘世界配置。低密合格点生成的是同种树体，原来的桩仍由挖、烧或腐朽回调清理。[三色接线](../../../raw/current/scripts/prefabs/mushtree.lua#L775-L778)、[月亮接线](../../../raw/current/scripts/prefabs/mushtree_moon.lua#L316-L319)、[季节倍率](../../../raw/current/scripts/components/plantregrowth.lua#L36-L50)、[累计与单次计时](../../../raw/current/scripts/components/plantregrowth.lua#L62-L74)、[重定时间](../../../raw/current/scripts/components/plantregrowth.lua#L151-L160)、[落点与密度](../../../raw/current/scripts/components/plantregrowth.lua#L183-L242)

## 关联机制导航

| 对象 | 在树体中的作用 | 入口 |
|---|---|---|
| `growable`、`plantregrowth`、`timer` | 管理三色树缩放阶段、三色与月亮树周边补生及树桩腐朽 | [[reference/components/growable]]、[[reference/components/plantregrowth]]、[[reference/components/timer]] |
| `periodicspawner`、`acidinfusible`、`acidsmoke_endless` | 控制孢子生成节奏，接入灌注效果与酸烟表现 | [[reference/components/periodicspawner]]、[[reference/components/acidinfusible]]、[[reference/prefabs/acidraindrop]] |
| 三色孢子、月亮孢子与蘑菇帽、蜘蛛丝 | 树体生成或掉落的独立产物 | [[reference/prefabs/mushtree-spores]]、[[reference/prefabs/mushrooms]]、[[reference/prefabs/silk]] |
| 蘑菇树焦壳与小烟团 | 宿主烧尽或醒着的桩腐朽时生成 FX | [[reference/prefabs/mushtree_tall_burntfx]]、[[reference/prefabs/mushtree_tall_webbed_burntfx]]、[[reference/prefabs/small_puff]] |

## 验证记录

- 源码审阅于 2026-11-21 按 Steam build `26474873` 核对五种树体、四个桩入口，以及出生、开花、喷发、蛛网替换、砍伐、燃烧和读档的上述分支。
- 未覆盖地图放置概率、离屏条件的引擎细节、酸雨与蛛网表现资源，以及特殊工具和模组改绑的效果。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
