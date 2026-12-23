---
title: "冬季盛宴树与盛宴树盆"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "四种冬季盛宴树由盛宴树盆接受不同树种后生成，长成开放八格挂饰和长袜并监听入夜。排程还可从读档、唤醒或重试进入，执行时需附近玩家全睡且看不见树，按范围内首位玩家判礼物好坏，并按同一档次填充树上的空袜。"
aliases: ["winter_tree", "winter_twiggytree", "winter_deciduoustree", "winter_palmconetree", "winter_treestand", "winter_treestand_placer", "冬季盛宴树", "冬之树", "盛宴树盆", "冬季盛宴树挂饰", "冬季盛宴树送礼", "盛宴树盆放置预览"]
tags: [prefab, building, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/winter_tree.lua", "prefabs/winter_treestand.lua", "prefabs/pinecone.lua", "prefabs/acorn.lua", "prefabs/forest.lua", "prefabs/player_common.lua", "components/playercontroller.lua", "components/growable.lua", "components/lootdropper.lua", "components/winter_treeseed.lua", "components/wintertreegiftable.lua", "components/wintersurprisespawner.lua", "components/workable.lua", "components/worldstate.lua", "scenarios/gift_surprise.lua", "actions.lua", "componentactions.lua", "constants.lua", "containers.lua", "entityreplica.lua", "entityscript.lua", "languages/chinese_s.po", "prefabutil.lua", "recipes.lua", "simutil.lua", "standardcomponents.lua", "tuning.lua", "prefabs/wintersfeaststocking.lua", "prefabs/wintersfeastbug_ornament.lua", "prefabs/wintersfeastfood.lua", "components/unwrappable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季盛宴树与盛宴树盆

## 快速判断

- 盛宴树盆可栽四类树种，种下后用对应的冬季盛宴树替换盆。四种树在最高生长阶段开放同一套八格装饰槽。[栽植](../../../raw/current/scripts/prefabs/winter_treestand.lua#L22-L30) [成熟阶段](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L668) [格位](../../../raw/current/scripts/containers.lua#L759-L784)
- 普通树长满后监听入夜，也可在读档、唤醒或重试时进入排程。冬季盛宴已启用、夜间且已有装饰才排任务。执行要求半径 25 内至少一位玩家且人人入睡、看不见树点，按 `AllPlayers` 中范围内首位玩家判礼物好坏。[满阶监听](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L668) [读档与唤醒](../../../raw/current/scripts/prefabs/winter_tree.lua#L810-L833) [排程与复查](../../../raw/current/scripts/prefabs/winter_tree.lua#L488-L553) [分流](../../../raw/current/scripts/prefabs/winter_tree.lua#L411-L441)
- 地表世界的冬季惊喜可另行生成满饰的常青变体及一圈礼物。拆开其中的礼物可触发有 `is_leif` 标记的树变成树精。普通栽植与惊喜生成是两条入口。[惊喜配置](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L104) [拆包场景](../../../raw/current/scripts/scenarios/gift_surprise.lua#L4-L33)

## 注册与构造

四种树由 `AddWinterTree` 把数据行的 `treetype.name` 传给 `Prefab`。共同工厂在 pristine 前设置网络、动画、小地图、光源、障碍及 `winter_tree`、`decoratable`、`structure`、`event_trigger` 标签，主模拟再装组件和变体回调。四种树显示名均经 `SetPrefabNameOverride("winter_tree")` 取“冬季盛宴树”。[动态注册](../../../raw/current/scripts/prefabs/winter_tree.lua#L1188-L1196) [双端初始化](../../../raw/current/scripts/prefabs/winter_tree.lua#L1083-L1126) [取名](../../../raw/current/scripts/entityscript.lua#L682-L691) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355155-L355157)

| 注册名 | 工厂与树种 | 差异与证据 |
|---|---|---|
| `winter_tree` | `AddWinterTree`，松果 `pinecone` | 常青外观，长成后挂树精转换入口。砍击产生松针特效，可遮蔽。[数据行](../../../raw/current/scripts/prefabs/winter_tree.lua#L1193-L1214) [工厂接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L667) [砍击](../../../raw/current/scripts/prefabs/winter_tree.lua#L1001-L1004) |
| `winter_twiggytree` | `AddWinterTree`，多枝树种 `twiggy_nut` | 多枝树外观和装饰深度，数据行无 `shelter`。[数据行](../../../raw/current/scripts/prefabs/winter_tree.lua#L1217-L1228) |
| `winter_deciduoustree` | `AddWinterTree`，桦栗果 `acorn` | 主模拟按季节切叶。秋天随机红／橙／黄，非秋冬用绿叶，冬季落叶并去除遮蔽。起火停监听，未烧毁而熄火时恢复监听。存档记录彩叶编号。[数据行](../../../raw/current/scripts/prefabs/winter_tree.lua#L1231-L1268) [叶色与遮蔽](../../../raw/current/scripts/prefabs/winter_tree.lua#L879-L931) [监听与恢复](../../../raw/current/scripts/prefabs/winter_tree.lua#L943-L974) |
| `winter_palmconetree` | `AddWinterTree`，棕榈松果树芽 `palmcone_seed` | 棕榈松果树外观，种子掉落上限 1，可遮蔽，三档长成外观各有砍击叶屑。[数据行](../../../raw/current/scripts/prefabs/winter_tree.lua#L1271-L1291) [砍击](../../../raw/current/scripts/prefabs/winter_tree.lua#L1008-L1014) |
| `winter_treestand` | 独立 `fn` 注册，简中名“盛宴树盆” | 有网络的结构，主模拟监听建成和栽种。配方粪肥 ×2、木板 ×1，指定树盆预览和 2 格最小间距。[工厂与注册](../../../raw/current/scripts/prefabs/winter_treestand.lua#L50-L101) [配方](../../../raw/current/scripts/recipes.lua#L1430) [译名](../../../raw/current/scripts/languages/chinese_s.po#L355160-L355162) |
| `winter_treestand_placer` | `MakePlacer`，沿用树盆的 `wintertree` bank、`wintertree_build` build 和 `idle` | 放置模式由玩家控制器按 `recipe.placer` 生成并设置 builder 与测点函数。该预览无网络、不存档。[注册](../../../raw/current/scripts/prefabs/winter_treestand.lua#L101) [本地构造](../../../raw/current/scripts/prefabutil.lua#L1-L19) [放置消费](../../../raw/current/scripts/components/playercontroller.lua#L1552-L1571) |

## 栽种、挂饰与砍伐

- **配方与活动。** 盛宴树盆配方使用 `TECH.WINTERS_FEAST`。原始档为 SCIENCE 10，应用冬季盛宴主项或额外项都把它设为 0。本快照主项初始为 `SPECIAL_EVENTS.WINTERS_FEAST`，额外表为空。世界设置可改写主项，选了其他主项时也可把额外项 `winters_feast` 设为 `enabled`。既有树盆的栽种和树的生长、装饰走各自的实体逻辑。世界配置见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。[配方](../../../raw/current/scripts/recipes.lua#L1430) [初始主项](../../../raw/current/scripts/constants.lua#L843-L859) [科技档](../../../raw/current/scripts/constants.lua#L1312) [应用逻辑](../../../raw/current/scripts/simutil.lua#L624-L659)
- **栽种。** 树种工厂的 `winter_treeseed` 持有对应树名。动作收集检查目标标记并排除着火、阴燃、烧毁的树盆。主模拟 `PLANT` 先取一件种子，检查树盆仍有 burnable 且未着火、阴燃，通过后发送 `plantwintertreeseed`，拒绝分支返还种子。树盆回调在原点移除盆、生成树、启动生长、移除种子，再向世界发送 `itemplanted`。[种子接线](../../../raw/current/scripts/prefabs/pinecone.lua#L119-L123) [目标三种](../../../raw/current/scripts/prefabs/pinecone.lua#L135-L137) [桦栗果](../../../raw/current/scripts/prefabs/acorn.lua#L127-L128) [动作候选](../../../raw/current/scripts/componentactions.lua#L2028-L2032) [动作执行](../../../raw/current/scripts/actions.lua#L2633-L2650) [树盆回调](../../../raw/current/scripts/prefabs/winter_treestand.lua#L22-L30)
- **生长。** 初始阶段为 `empty`，启动生长后按 `sapling → short → normal → tall` 依次推进。工作行为由树苗的 HAMMER 转为三档 CHOP，工作量为 5／10／15。最高阶段停止生长、开放容器、监听 `isnight`。`growable` 读档恢复阶段与剩余生长计时。树的 postpass 再处理烧毁或恢复摇摆动画并尝试排礼物任务。[阶段与工作量](../../../raw/current/scripts/prefabs/winter_tree.lua#L6-L113) [成长参数](../../../raw/current/scripts/tuning.lua#L3596-L3606) [阶段回调](../../../raw/current/scripts/prefabs/winter_tree.lua#L633-L668) [生长读档](../../../raw/current/scripts/components/growable.lua#L249-L269) [树的 postpass](../../../raw/current/scripts/prefabs/winter_tree.lua#L810-L821)
- **挂饰。** 容器八格、禁止堆叠，未烧毁时收带 `winter_ornament`、`hermithouse_ornament` 或 `winter_stocking` 任一标签的物品。先按 `hermithouse_ornament` 调 `CloneAsFx` 跟随 `plainN`，移出时清理。叮丁铃铛兼有前两种标签，也走此分支。其他物品有 `winter_ornamentid` 才换符号。若 `ornamentlighton ~= nil`，灯饰按亮灭追加 `_on` 或 `_off`。换符号优先用 `GetSkinBuild()` 取得的皮肤和 `OverrideSkinSymbol`，无皮肤再用 `OverrideSymbol`。带 `lightbattery` 且已经点亮的饰件参与合成树光，颜色由其颜色向量叠加并归一化。[容器参数](../../../raw/current/scripts/containers.lua#L759-L784) [插拔、附挂和换符号](../../../raw/current/scripts/prefabs/winter_tree.lua#L224-L312) [灯色与开关](../../../raw/current/scripts/prefabs/winter_tree.lua#L156-L202) [叮丁铃铛（Wiki 待建）](../../../raw/current/scripts/prefabs/wintersfeastbug_ornament.lua#L11-L37)
- **刷新。** 操作者打开普通冬树容器后，`RUMMAGE.strfn` 对该装饰目标返回 `STOPDECORATE`。长袜装满、倒空时会请求直接持有者 `RefreshDecor(item)`，无需移出再放回。找不到槽位即返回。珍珠屋饰件要求 `ornamentfx` 已建立，原槽有 FX 才重建。其余按普通饰件或灯饰重画。[动作文案](../../../raw/current/scripts/actions.lua#L1139-L1166) [长袜切换（Wiki 待建）](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L79-L118) [槽位刷新](../../../raw/current/scripts/prefabs/winter_tree.lua#L289-L312)
- **拆除与烧毁。** 盛宴树盆锤 1 下走 `DropLoot`，一般由配方返还 1 粪肥、1 木板，烧毁的通用掉落链另有 0.4 概率加木炭。树本体先按阶段与 `burnt` 取表。初始 `empty` 阶段的普通基础表为该树种子、木板、粪肥各 1，烧毁基础表为木板、粪肥各 1。此阶段的工具工作动作是 `nil`，工作量回落为组件默认 10，CHOP 或 HAMMER 进不了对应工具分支。栽种回调立即启动生长，`empty` 的成长等待值为 0。未烧毁的树苗给木板、粪肥和 1 种子，short／normal／tall 固定木头 1／2／3，均有木板和粪肥，后两阶段另给种子（normal 1、tall 通常 2，棕榈变体为 1）。烧毁流程先撒挂饰并移除容器，再停生长。有可用拆除动作的阶段结算时走烧毁表。[盆锤拆](../../../raw/current/scripts/prefabs/winter_treestand.lua#L14-L20) [返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L161) [掉落结算](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) [锤拆系数](../../../raw/current/scripts/tuning.lua#L155-L156) [树掉落表](../../../raw/current/scripts/prefabs/winter_tree.lua#L6-L113) [工作动作与工作量](../../../raw/current/scripts/prefabs/winter_tree.lua#L638-L643) [工作量回落](../../../raw/current/scripts/components/workable.lua#L83-L86) [工具动作匹配](../../../raw/current/scripts/actions.lua#L1694-L1699) [启动生长](../../../raw/current/scripts/prefabs/winter_treestand.lua#L22-L30) [阶段时长](../../../raw/current/scripts/prefabs/winter_tree.lua#L682-L687) [任务推进](../../../raw/current/scripts/components/growable.lua#L28-L39) [树拆除](../../../raw/current/scripts/prefabs/winter_tree.lua#L711-L782) [容器清理](../../../raw/current/scripts/standardcomponents.lua#L52-L84) [烧毁回调](../../../raw/current/scripts/prefabs/winter_tree.lua#L792-L806)

## 送礼与惊喜

1. `queuegifting` 有四条入口。满阶登记的 `isnight` 监听在值变化时调用，非烧毁分支的读档 postpass 直接调用，实体唤醒先取消旧任务再调用，执行检查还在夜间且容器非空但未送出时也可回到排程。休眠会取消已有任务。四条入口都经同一组条件检查冬季盛宴、夜间、容器非空和无待执行任务，通过后排 2 秒后的 `trygifting`。[满阶登记](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L668) [监听接线](../../../raw/current/scripts/entityscript.lua#L1290-L1293) [监听登记](../../../raw/current/scripts/components/worldstate.lua#L281-L295) [变值才通知](../../../raw/current/scripts/components/worldstate.lua#L24-L35) [读档、唤醒与休眠](../../../raw/current/scripts/prefabs/winter_tree.lua#L810-L841) [重排与门禁](../../../raw/current/scripts/prefabs/winter_tree.lua#L521-L553)

   `trygifting` 再检查夜间、容器和装饰，并要求距树平方距离小于 `25²` 的玩家至少一位且全带 `sleeping`。`CanEntitySeePoint` 检查树点的光照或夜视，还含墨汁和风暴可见性条件。若树点仍可见且容器有灯饰电池，暂时强制关闭树光，直接排 0.2 秒后的 `trygifting`。[执行检查](../../../raw/current/scripts/prefabs/winter_tree.lua#L488-L534) [可见性](../../../raw/current/scripts/simutil.lua#L541-L550)
2. `dogifting` 再查夜间。范围内首位玩家若有 `wintertreegiftable` 且当前世界周期与上次记入的周期之差至少 4，先更新周期，再选好礼物。其余情况选坏礼物。好礼物有一种冬宴小食 ×1–3（挂满八格另加 3 份）、饰件、第一档随机物，以及满饰的第二档随机物或未满饰的小玩具。第一表蜂蜡权重 1，总权重 7.7。满饰时再抽的第二表蜂蜡权重 0.2，总权重 1.6，可两次命中。坏礼物有一种冬宴小食 ×1–3 和木炭。两档都先处理长袜，再生成地面包。生成的物品由 `gift` 打包，优先找不可见的有效落点，找不到就由 `lootdropper` 抛出。首位处理完即返回，循环后续玩家不会进入这次的结算。[两张权重表](../../../raw/current/scripts/prefabs/winter_tree.lua#L317-L357) [礼物内容](../../../raw/current/scripts/prefabs/winter_tree.lua#L360-L385) [在场人与冷却](../../../raw/current/scripts/prefabs/winter_tree.lua#L411-L441) [打包、落点和返回](../../../raw/current/scripts/prefabs/winter_tree.lua#L443-L485) [周期存档](../../../raw/current/scripts/components/wintertreegiftable.lua#L3-L27) [玩家挂组件](../../../raw/current/scripts/prefabs/player_common.lua#L2751-L2753)

   每件带 `winter_stocking` 且具有对应方法的物品都按首位玩家的档次调用 `MakeNiceLoot(容器是否已满)` 或 `MakeNaughtyLoot()`。原版长袜已有 `itemdata` 就跳过。好袜有随机小食，未满饰 2～3 份、满饰 3～4 份，另有一半机会给一件杂件，另一半给两份烤桦栗果，满饰时后者还有 60% 机会加 `trailmix`。坏袜给木炭，另有 70% 机会加一份低鲜度蔬菜，否则给水果蛋糕。读档有非空物品记录会重走装包回调。单独调用全局好坏礼物函数只取得地面包清单。[逐袜处理](../../../raw/current/scripts/prefabs/winter_tree.lua#L422-L441) [长袜两档](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L24-L77) [标签与接线](../../../raw/current/scripts/prefabs/wintersfeaststocking.lua#L152-L180) [存读](../../../raw/current/scripts/components/unwrappable.lua#L178-L195)
3. 地表主模拟启用冬季盛宴时装 `wintersurprisespawner`。惊喜生成器创建 `winter_tree`，标记 `is_leif`、直接设第 5 阶段、放入装饰，再给周围礼物装 `gift_surprise` 场景。该场景在拆包或拾起未抖动的包裹时，延迟检查附近 15 格内带转换入口和标记的树。`TransformIntoLeif` 先撒挂饰，睡眠中的树直接移除，醒着的树转入过渡动画并清理，再在原位生成 `leif` 并进 `spawn_from_wintertree` 状态。惊喜包裹的细节见 [[reference/prefabs/giftsurprise#冬季事件如何生成礼物|礼物惊喜]]。[世界安装](../../../raw/current/scripts/prefabs/forest.lua#L687-L690) [构造惊喜](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L104) [生成树](../../../raw/current/scripts/components/wintersurprisespawner.lua#L207-L212) [装入场景](../../../raw/current/scripts/components/wintersurprisespawner.lua#L152-L170) [触发](../../../raw/current/scripts/scenarios/gift_surprise.lua#L1-L33) [变形](../../../raw/current/scripts/prefabs/winter_tree.lua#L563-L630)

## 关联机制导航

| 类型／对象 | 如何使用 | 适用范围 | Wiki／证据 |
|---|---|---|---|
| `growable`、`simplemagicgrower`、`timer` | 设生长阶段与魔法生长上限。另挂 timer，送礼实际用 `DoTaskInTime` | 四种树，主模拟 | [[reference/components/growable]]、[[reference/components/simplemagicgrower]]、[[reference/components/timer]]。[组件接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1133-L1158) [送礼定时](#送礼与惊喜) |
| `inspectable`、`lootdropper`、`workable` | 树检视状态按成长、火与烧毁分支，按阶段清算。盆锤拆后移除 | 两类结构，主模拟 | [[reference/components/inspectable]]、[[reference/components/lootdropper]]、[[reference/components/workable]]。[树状态](../../../raw/current/scripts/prefabs/winter_tree.lua#L785-L790) [树接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1140-L1149) [盆接线](../../../raw/current/scripts/prefabs/winter_treestand.lua#L75-L82) |
| `container` 与 replica | 挂饰接收、槽位和动画，`itemget`／`itemlose`／`updatelight` 更新显示 | 树的主模拟装组件，容器有 replica 注册 | [[reference/components/container]]。[组件接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1151-L1153) [事件接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1173-L1176) [replica 注册](../../../raw/current/scripts/entityreplica.lua#L3-L12) |
| `burnable`、`propagator`、`hauntable`、`lunarhailbuildup` | 树及盆共用中型燃烧和传播、积雪和闹鬼 helper。树按阶段设冰雹覆层大小，盆固定为小。`MakeHauntableWork(inst)` 设小冷却，注册的 `_hauntempty` 返回 false | 主模拟。树专门覆盖烧毁回调 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]、[[reference/components/lunarhailbuildup]]。[树接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1161-L1165) [阶段更新](../../../raw/current/scripts/prefabs/winter_tree.lua#L642-L656) [盆接线](../../../raw/current/scripts/prefabs/winter_treestand.lua#L84-L89) [积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L843-L861) [_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[MakeHauntableWork](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |
| `winter_treeseed`、`placer` | 四种种子指向各自树种。树盆的预览只挂放置组件及显示资源 | 栽种与放置是各自的动作入口 | [[reference/components/winter_treeseed]]、[[reference/components/placer]]、[[reference/prefabs/tree-seeds]]、[[reference/prefabs/acorn]]。[树名字段](../../../raw/current/scripts/components/winter_treeseed.lua#L1-L8) [预览组件](../../../raw/current/scripts/prefabutil.lua#L31-L43) |
| 挂饰和礼物 Prefab | 冬宴小食第 1～5 和第 10 种兼作树饰。礼物包装消费战利品表，转换分支生成树精 | 主模拟 | [[reference/prefabs/winter-ornaments]]、[[reference/prefabs/hermithouse-ornament]]、[[reference/prefabs/wintersfeast-consumables]]、[[reference/components/unwrappable]]、[[reference/prefabs/leif#生成入口|树精生成]]。[小食标记](../../../raw/current/scripts/prefabs/wintersfeastfood.lua#L6-L18) [挂饰资格](../../../raw/current/scripts/containers.lua#L778-L784) [树精落点和状态](../../../raw/current/scripts/prefabs/winter_tree.lua#L621-L629) |

## 常见陷阱与限制

- 已经入夜时才长满，新增监听要等 `isnight` 变化才触发。入夜后增减挂饰本身不排送礼任务。已有的任务执行时会按当时的装饰槽检查。礼物好坏只按范围内首位玩家的组件与冷却判定。[满阶监听](../../../raw/current/scripts/prefabs/winter_tree.lua#L659-L668) [监听登记](../../../raw/current/scripts/components/worldstate.lua#L281-L295) [挂饰回调](../../../raw/current/scripts/prefabs/winter_tree.lua#L224-L287) [挂饰接线](../../../raw/current/scripts/prefabs/winter_tree.lua#L1173-L1176) [执行检查](../../../raw/current/scripts/prefabs/winter_tree.lua#L488-L519) [分流与返回](../../../raw/current/scripts/prefabs/winter_tree.lua#L423-L483)
- 冬季盛宴门禁位于普通礼物的排程处。已经排好的回调复核夜间、挂饰和附近玩家，但这一步不会直接再次检查活动。[两层条件](../../../raw/current/scripts/prefabs/winter_tree.lua#L488-L553)

## 验证记录

- Steam build 27075228 复核树与树盆译名、初始活动、配方科技、送礼排程与惊喜生成的活动条件，其他来源字节未变。
- Steam build 26797476。静态核对四种树、树盆和预览构造、译名覆盖、种子和配方消费、挂饰、惊喜变形，以及空阶段掉落表与工具工作入口、普通礼物排程与执行。
- 未覆盖客户端放置和装饰动画实显、所有地形的惊喜选点、动态改活动全局后的时序。未运行游戏。

返回 [[index/reference/prefabs/winter-feast-index|冬季盛宴]]。

- 2026-12-20 按 Steam buildid 27519578 核对。四树共用三类标签，叮丁铃铛先克隆。入夜、读档等入口排礼，首位近树玩家决定地面包与全部长袜档次，已有物品记录的袜子跳过。仅静态核对，未实机测试。
