---
title: "浮木、疙瘩树、棕榈松果树与大树根"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "定位四类沿岸树木和水中根障碍的生成、成长、砍伐和船撞结算，按实际形态查产物。"
aliases: ["driftwood_small1", "driftwood_small2", "driftwood_tall", "oceantree", "oceantree_short", "oceantree_normal", "oceantree_tall", "oceantree_burnt", "oceantree_stump", "palmconetree", "palmconetree_short", "palmconetree_normal", "palmconetree_tall", "watertree_root", "浮木", "漂流木树", "疙瘩树", "棕榈松果树", "大树根", "海树砍伐", "船撞树根"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/driftwood_trees.lua", "prefabs/oceantree.lua", "prefabs/palmconetree.lua", "prefabs/watertree_root.lua", "prefabs/oceantreenut.lua", "prefabs/watertree_pillar.lua", "prefabs/planted_tree.lua", "components/growable.lua", "components/workable.lua", "components/lootdropper.lua", "components/treegrowthsolution.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "mainfunctions.lua", "tuning.lua", "map/layouts.lua", "map/rooms/forest/terrain_moonisland.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 浮木、疙瘩树、棕榈松果树与大树根

## 快速判断

- 找浮木桩，砍活的浮木或清除大树根。大浮木给 4 个浮木桩，挖桩再给 1 个。小浮木给 2 个，倒下后移除。大树根给 1 个浮木桩，额外浮木桩和树枝各走一次基础 30% 抽取。[浮木掉落和砍倒](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L26-L41)、[浮木树桩与倒伏](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L53-L104)、[大树根掉落表](../../../raw/current/scripts/prefabs/watertree_root.lua#L12-L18)
- 找棕榈松果树芽或鳞片，砍处于大型阶段的活棕榈松果树。疙瘩树砍倒按矮、中、高给 1／2／3 个木头，找疙瘩树果可从大树干的投放分支追查。[棕榈大型掉落](../../../raw/current/scripts/prefabs/palmconetree.lua#L63-L71)、[疙瘩树掉落表](../../../raw/current/scripts/prefabs/oceantree.lua#L43-L55)、[大树干候选生成](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L174-L185)
- 修改船撞拆除时分别查疙瘩树与大树根的 `on_collide`。两者用同式量化撞击强度，分别换算成 10 与 5 点工作量。疙瘩树桩另走直接清除分支。[疙瘩树碰撞](../../../raw/current/scripts/prefabs/oceantree.lua#L380-L397)、[大树根碰撞](../../../raw/current/scripts/prefabs/watertree_root.lua#L54-L61)、[TUNING](../../../raw/current/scripts/tuning.lua#L6371-L6382)、[常青树工作量基准](../../../raw/current/scripts/tuning.lua#L809-L811)

## 注册与构造

| 注册名／变体 | 初始形态 | 工厂与证据 |
|---|---|---|
| `driftwood_small1`、`driftwood_small2` | 两个小浮木，动画资源各选自身后缀，使用同一个小型掉落表和工时。 | [小型入口与注册](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L259-L273)、[动画与共享组件](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L189-L235) |
| `driftwood_tall` | 大浮木，使用大型掉落表，砍倒进入桩体分支。 | [大形态入口](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L259-L273)、[工作量与掉落表接线](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L218-L235) |
| `oceantree`、`oceantree_short`、`oceantree_normal`、`oceantree_tall` | 工厂参数 0／1／2／3 分别取随机、矮、中、高初始阶段；存活成长时阶段循环。 | [初始阶段与组装](../../../raw/current/scripts/prefabs/oceantree.lua#L639-L665)、[成长接线](../../../raw/current/scripts/prefabs/oceantree.lua#L695-L704)、[注册](../../../raw/current/scripts/prefabs/oceantree.lua#L926-L929) |
| `oceantree_burnt`、`oceantree_stump` | 同一树工厂的预置焦树和预置树桩。焦树调用焦化入口。预置桩去掉工作、成长、定时器与遮蔽，由零延时任务移除碰撞器。 | [分支](../../../raw/current/scripts/prefabs/oceantree.lua#L729-L762)、[注册](../../../raw/current/scripts/prefabs/oceantree.lua#L926-L932) |
| `palmconetree`、`palmconetree_short`、`palmconetree_normal`、`palmconetree_tall` | 工厂参数 0／1／2／3 分别取随机、小、中、大初始阶段；存活成长时阶段循环。 | [成长接线](../../../raw/current/scripts/prefabs/palmconetree.lua#L609-L634)、[注册](../../../raw/current/scripts/prefabs/palmconetree.lua#L663-L666) |
| `watertree_root` | 水中根障碍；主模拟的外观编号支持保存和恢复，workable 也启用存档。 | [外观与水阻碍构造](../../../raw/current/scripts/prefabs/watertree_root.lua#L63-L97)、[主模拟接线与注册](../../../raw/current/scripts/prefabs/watertree_root.lua#L99-L131) |

浮木用 `SetPrefabNameOverride("DRIFTWOOD_TREE")` 覆盖显示，三注册同显「浮木」。疙瘩树和棕榈松果树分别通过 `SetPrefabName` 统一在实例上使用 `oceantree` 和 `palmconetree`，对应「疙瘩树」「棕榈松果树」。`WATERTREE_ROOT` 直接译为「大树根」。变体注册参数描述初始构造。排查疙瘩树的当前形态时，先看焦化和树桩标签 `burnt`、`stump`，再查普通成长的 `growable.stage` 或高树用药后的催长进度 `supertall_growth_progress`。棕榈松果树当前大小可查 `size`。两个树工厂均在网络实体初始化后分流主模拟，浮木和大树根的工作回调也在主模拟挂载。[显示名回退](../../../raw/current/scripts/entityscript.lua#L687-L692)、[统一名写入](../../../raw/current/scripts/entityscript.lua#L840-L849)、[浮木](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L200-L235)、[海树](../../../raw/current/scripts/prefabs/oceantree.lua#L639-L665)、[焦树与桩的检查状态](../../../raw/current/scripts/prefabs/oceantree.lua#L258-L262)、[普通成长](../../../raw/current/scripts/prefabs/oceantree.lua#L695-L704)、[催长进度](../../../raw/current/scripts/prefabs/oceantree.lua#L475-L486)、[棕榈](../../../raw/current/scripts/prefabs/palmconetree.lua#L565-L593)、[大树根](../../../raw/current/scripts/prefabs/watertree_root.lua#L88-L117)、[浮木译文](../../../raw/current/scripts/languages/chinese_s.po#L345030-L345032)、[疙瘩树译文](../../../raw/current/scripts/languages/chinese_s.po#L349355-L349357)、[棕榈松果树译文](../../../raw/current/scripts/languages/chinese_s.po#L349500-L349502)、[大树根译文](../../../raw/current/scripts/languages/chinese_s.po#L354670-L354672)

## 关联机制导航

### 浮木

- 月岛碎岛布局可铺两个小形态，月岛海滩布局还会选到大浮木。工厂给活动木体挂 `CHOP`，小／大分别需要 6／12 点工作。砍倒活小浮木给 1 树枝和 2 浮木桩，动画结束移除。砍倒活大浮木给 2 树枝和 4 浮木桩，掉落朝砍伐者反侧的镜头方向偏移，留下可挖桩体。对活桩做 1 点 `DIG` 得 1 浮木桩并移除。[月岛碎岛](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L12-L20)、[海滩](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L39-L48)、[工作量](../../../raw/current/scripts/tuning.lua#L3794-L3795)、[掉落表](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L26-L41)、[砍倒与挖桩](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L53-L104)
- 完成焦化的浮木用 1 点 `CHOP` 清除。焦化入口撤去原概率表并改成 1 木炭，带 `burnt` 的 `DropLoot` 再以 40% 概率多给 1 木炭，焦体砍完等动画结束自删。[焦化与砍焦体](../../../raw/current/scripts/prefabs/driftwood_trees.lua#L107-L138)、[追加木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L256)

### 疙瘩树

- 水中木布局的树区用随机初始阶段的 `oceantree`。疙瘩树果沉水时启用 1.2–2.7 个世界日的生长计时，已有计时则恢复。到期检查水下容器的位置须在海上，半径 2 内无带 `tree` 标签的阻挡实体，八点船只检查全为空。通过时在容器坐标生成 `oceantree_short`、播放出芽并删除原果，失败则安排每 60 秒重试，打捞取消计时和重试。树的 `growable` 从矮到中到高后回矮，阶段设置刷新砍伐工作量 5／10／15 并更新波纹与根影。[水中树区](../../../raw/current/scripts/map/layouts.lua#L19-L27)、[果实生长门禁与替换](../../../raw/current/scripts/prefabs/oceantreenut.lua#L47-L87)、[沉水、打捞与到期](../../../raw/current/scripts/prefabs/oceantreenut.lua#L90-L120)、[生长时长](../../../raw/current/scripts/tuning.lua#L6379-L6380)、[空间与重试常量](../../../raw/current/scripts/prefabs/oceantreenut.lua#L22-L27)、[三段](../../../raw/current/scripts/prefabs/oceantree.lua#L180-L249)、[循环接线](../../../raw/current/scripts/prefabs/oceantree.lua#L695-L704)、[循环结算](../../../raw/current/scripts/components/growable.lua#L93-L101)、[砍伐基准](../../../raw/current/scripts/tuning.lua#L809-L811)
- 健康高树砍倒的基础表只有 3 木头。`drop_oceantreenut_chance` 在三个阶段写入，在当前 Lua 快照中只有这三处命中，结算直接读木头掉落表。船撞完成 `CHOP` 时额外掉 1 木头并直接移除树。普通砍伐留下桩，桩体移除 `workable`，水上的运行时桩保留碰撞器，船撞的量化值达到 0.75 才掉 1 木头、生成小崩解并清除桩。疙瘩树果的撞落条件和库存回补见 [[reference/prefabs/ocean-tree-pillar#船撞与树果|大树干（watertree_pillar）]]。[掉落表](../../../raw/current/scripts/prefabs/oceantree.lua#L43-L55)、[高阶段](../../../raw/current/scripts/prefabs/oceantree.lua#L232-L249)、[制桩与砍倒结算](../../../raw/current/scripts/prefabs/oceantree.lua#L307-L374)、[船撞](../../../raw/current/scripts/prefabs/oceantree.lua#L380-L397)
- 树果酱对前两阶段推进一次普通成长。高阶段开始累计催长进度，移除普通 `growable` 并以 `no_force_grow` 和冷却拦下重复使用。前三次冷却结束时恢复用药资格并显露芽。第四次冷却结束时，休眠的树当场替换成 `oceantree_pillar`，醒着的树先播动画再替换。灌注成功会消耗树果酱。生成物是高出平均值的树干，两种树干的注册与来源见 [[reference/prefabs/ocean-tree-pillar#注册与构造|树干注册与构造]]。[动作门禁](../../../raw/current/scripts/componentactions.lua#L1879-L1890)、[动作接入](../../../raw/current/scripts/actions.lua#L5687-L5693)、[结果与扣料](../../../raw/current/scripts/components/treegrowthsolution.lua#L6-L31)、[灌注和替换](../../../raw/current/scripts/prefabs/oceantree.lua#L399-L486)、[四次阈值](../../../raw/current/scripts/tuning.lua#L6371-L6375)、[树干译文](../../../raw/current/scripts/languages/chinese_s.po#L349365-L349367)
- 催长中的疙瘩树会保存进度。读档时，站立且未焦化的树在 `OnLoadPostPass` 检查 `enriched_cooldown`。冷却计时仍在时恢复催长状态和用药门禁。冷却计时已不存在且进度达到四次时，当场补生成树干，覆盖第四次冷却结束后仍在等待动画的存档。[冷却判定](../../../raw/current/scripts/prefabs/oceantree.lua#L96-L98)、[催长状态](../../../raw/current/scripts/prefabs/oceantree.lua#L399-L411)、[进度保存](../../../raw/current/scripts/prefabs/oceantree.lua#L488-L508)、[进度恢复与补生成](../../../raw/current/scripts/prefabs/oceantree.lua#L529-L563)、[存读档接线](../../../raw/current/scripts/prefabs/oceantree.lua#L719-L721)
- 焦化回调处理完毕后，清空原木头表并改成 1 点工作。砍焦树直接生 1 木炭，再走带 `burnt` 的 40% 附加条目。焦树与健康树的清除都可用船撞推动，但各自结算产物依当前工作回调。[焦化、砍除](../../../raw/current/scripts/prefabs/oceantree.lua#L109-L162)、[船撞调用](../../../raw/current/scripts/prefabs/oceantree.lua#L380-L397)、[额外木炭](../../../raw/current/scripts/components/lootdropper.lua#L252-L256)

### 棕榈松果树

- 猴岛布局抽取小／中／大形态并追加一个中型。棕榈松果树芽部署出的 `palmcone_sapling` 走苗木定时器，成功生成小树后调用 `growfromseed`、删除树苗。运行时小、中、大循环。每次切阶段同步刷新 5／10／15 点砍伐工作量和对应掉落表。[猴岛布置](../../../raw/current/scripts/map/layouts.lua#L72-L86)、[树苗到树](../../../raw/current/scripts/prefabs/planted_tree.lua#L72-L98)、[树苗登记](../../../raw/current/scripts/prefabs/planted_tree.lua#L187-L189)、[阶段接线](../../../raw/current/scripts/prefabs/palmconetree.lua#L399-L430)、[循环](../../../raw/current/scripts/prefabs/palmconetree.lua#L618-L625)、[工作量](../../../raw/current/scripts/tuning.lua#L6752-L6754)
- 健康小／中型砍倒给 2／3 木头，健康大型给 3 木头、2 棕榈松果树鳞片、1 棕榈松果树芽。倒伏后留下的桩可用 1 点 `DIG` 清除。小桩返 1 木头，中／大桩返 2 木头。焦化处理完成的树改用 1 点 `CHOP`，固定掉 1 木炭并可能走带 `burnt` 的 40% 加掉。未及时清除的树桩或焦树可进入 `decay` 计时，回调在半径 6 内遍历所有木头和木炭，保留第一个命中项、清除其余再移除本体。[掉落表与焦木](../../../raw/current/scripts/prefabs/palmconetree.lua#L50-L133)、[挖桩](../../../raw/current/scripts/prefabs/palmconetree.lua#L165-L215)、[砍倒](../../../raw/current/scripts/prefabs/palmconetree.lua#L218-L249)、[衰败回调](../../../raw/current/scripts/prefabs/palmconetree.lua#L433-L456)、[额外木炭](../../../raw/current/scripts/components/lootdropper.lua#L252-L256)

### 大树根

- 水中木布局树区有三次尝试，每次小于 0.3 时添加一个大树根候选。根用 `CHOP` 的 3 点工作量，归零在同点生成小崩解，按共享表抛出战利品后移除。1 个浮木桩是固定项，第二个浮木桩与 1 树枝各自以基础 30% 判定，可受有效最后工作者的幸运修正。[布局](../../../raw/current/scripts/map/layouts.lua#L37-L41)、[布局接入示例](../../../raw/current/scripts/map/layouts.lua#L1288-L1295)、[共享表](../../../raw/current/scripts/prefabs/watertree_root.lua#L12-L18)、[工作结算](../../../raw/current/scripts/prefabs/watertree_root.lua#L28-L51)、[工作接线](../../../raw/current/scripts/prefabs/watertree_root.lua#L99-L117)、[基准](../../../raw/current/scripts/tuning.lua#L6382)、[掷点实现](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[逐条抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)
- 与疙瘩树一样，只在碰撞对方有 `boatphysics` 时取 `floor(abs(船速 × 碰撞方向因子) × 0.5 / 最大船速 + 0.5)`。大树根把结果乘 5 交给 `WorkedBy`，因此默认完整根在量化值为 1 时已经归零，量化值为 0 时不扣点但仍经过工作事件与受击回调。疙瘩树活体乘 10，砍倒是否直接清除则取决于最后工作者上的 `boatphysics`。[大树根碰撞](../../../raw/current/scripts/prefabs/watertree_root.lua#L54-L61)、[工作事件与扣点](../../../raw/current/scripts/components/workable.lua#L123-L153)、[倍率变量](../../../raw/current/scripts/tuning.lua#L809-L811)、[疙瘩树结算](../../../raw/current/scripts/prefabs/oceantree.lua#L367-L397)、[疙瘩树倍率](../../../raw/current/scripts/tuning.lua#L6373)

## 常见陷阱与限制

- 以实际阶段与当前 `workable` 判断产物。疙瘩树工厂虽声明 `dig_up_stump`，制桩和预置桩分支都移除工作组件，通常的水中制桩清理由船撞接手。给实例注册初始化回调时，共用名与原注册名不同时，生成器先查共用名、再查原注册名，两个回调都可能执行。[挖桩函数](../../../raw/current/scripts/prefabs/oceantree.lua#L96-L103)、[运行时制桩](../../../raw/current/scripts/prefabs/oceantree.lua#L307-L332)、[预置桩](../../../raw/current/scripts/prefabs/oceantree.lua#L729-L747)、[两路初始化](../../../raw/current/scripts/mainfunctions.lua#L373-L407)

## 验证记录

- 源码审阅覆盖 Steam build `26474873` 的四族注册、主模拟初始化、成长、活体与焦体掉落、树桩、树果酱催长冷却与读档补生成，以及两种船撞回调。掉落数量按树体自身与常规组件结算，节庆增量从通用掉落入口另查。
- 未走遍地图生成布局、其他休眠与存档组合、植物蜡封链或全部掉落后的落水表现。未运行游戏。

- 掉落物入口见 [[reference/prefabs/driftwood-livinglog|浮木桩与活木头]]、[[reference/prefabs/basic-gathered-materials|基础采集材料]]、[[reference/prefabs/tree-seeds|树种]]、[[reference/prefabs/heavy-items|疙瘩树果]] 与 [[reference/prefabs/ashes-and-charcoal|灰烬与木炭]]。
- 海树外观与随阶段更新的子实体见 [[reference/prefabs/oceantree_ripples_short|波纹、根须、倒伏与落叶表现]]。树果酱的动作和其他用途见 [[reference/prefabs/treegrowthsolution|树果酱]]。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
