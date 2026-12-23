---
title: "蜡封树木、大理石灌木与树苗"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "15 个防腐喷雾生成的地面树木与幼苗，保存树高、叶色、石形或海树芽态的外观。树体多为砍伐，大理石灌木走采掘，幼苗与带桩态配置标记的树桩走挖掘。蜡封疙瘩树桩仍需砍伐。工作完成后淡出，没有对应可回收蜡封移栽件。"
aliases: ["pinecone_sapling_waxed","被吓得一动不动 常青树苗","lumpy_sapling_waxed","被吓得一动不动 臃肿树苗","acorn_sapling_waxed","被吓得一动不动 桦栗树树苗","twiggy_nut_sapling_waxed","被吓得一动不动 多枝树苗","marblebean_sapling_waxed","被吓得一动不动 大理石芽","moonbutterfly_sapling_waxed","被吓得一动不动 月树苗","palmcone_sapling_waxed","被吓得一动不动 棕榈松果树苗","evergreen_waxed","被吓得一动不动 常青树","evergreen_sparse_waxed","被吓得一动不动 臃肿常青树","twiggytree_waxed","被吓得一动不动 多枝树","deciduoustree_waxed","被吓得一动不动 桦栗树","moon_tree_waxed","被吓得一动不动 月树","palmconetree_waxed","被吓得一动不动 棕榈松果树","marbleshrub_waxed","被吓得一动不动 大理石灌木","oceantree_waxed","被吓得一动不动 疙瘩树","蜡封树木","蜡封幼苗","打蜡树桩","蜡封疙瘩树","蜡封树苗能挖回吗","防腐喷雾树木","蜡封大理石灌木"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waxed_plants.lua", "prefabs/waxed_plant_common.lua", "prefabs/planted_tree.lua", "prefabs/evergreens.lua", "prefabs/deciduoustrees.lua", "prefabs/moontree.lua", "prefabs/palmconetree.lua", "prefabs/marbleshrub.lua", "prefabs/oceantree.lua", "standardcomponents.lua", "entityscript.lua", "mainfunctions.lua", "dlcsupport_strings.lua", "components/map.lua", "components/workable.lua", "actions.lua", "constants.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜡封树木、大理石灌木与树苗

## 快速判断

- 防腐喷雾把原树或原幼苗换成同名加 `_waxed` 的地面实体，按各工厂的取样函数配置当前形态。7 种树苗共用一个 DIG 工厂，其余 8 种由各自的参数组定义。[树苗工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L275-L293)、[拼名注册](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L380)、[原物替换](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)
- 常青、臃肿常青、多枝、桦栗、月树、棕榈松果树、疙瘩树初始动作是 CHOP。带 `stump=true` 配置标记的桩态切成 DIG，蜡封疙瘩树桩沿用 CHOP。大理石灌木为 MINE，七种幼苗为 DIG，各需 1 工作点。[工作与回收](#工作回收与部署)
- 这 15 个注册的默认回收名在原版同版运行清单均无对应实体。有效工作结算进入淡出移除，取景位置需要通过原树、原苗的生成或种植入口获得。可回收的十种蜡封移栽件另见 [[reference/prefabs/waxed-plant-transplants]]。
- 这里只覆盖蜡封地面形态。普通活树的成长、掉落与种子关系见 [[reference/prefabs/tree-seeds]]、[[reference/prefabs/evergreen-trees]]、[[reference/prefabs/deciduous-trees]]、[[reference/prefabs/moontree]]。

## 注册与构造

地面对象在公共构造建立动画、小地图、网络、`waxedplant` 标签和各宿主的可选碰撞。主模拟挂载配置、检视、掉落、工作与存读档回调。表中是基础简中名。通常显示「被吓得一动不动 ＋ 基础名」，中间一个空格，检视台词使用 `waxed_plant`。同版的桦栗、常青、海树等原版尺寸注册经原工厂统一实体标识，再由 `WaxPlant` 取 `plant.prefab` 拼接目标名。[地面公共构造](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L279-L330)、[基础名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L180-L182)、[检视与工作](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L342-L357)、[显示名修饰](../../../raw/current/scripts/entityscript.lua#L687-L711)、[拼接](../../../raw/current/scripts/dlcsupport_strings.lua#L77-L102)、[前缀译文](../../../raw/current/scripts/languages/chinese_s.po#L449840-L449842)、[刷实体名](../../../raw/current/scripts/mainfunctions.lua#L387-L406)

### 七种树苗

| 注册 | 基础简中名 | bank／build 与动画 | 原苗对应及间距差异 | 证据 |
|---|---|---|---|---|
| `pinecone_sapling_waxed` | 常青树苗 | `pinecone`，`idle_planted` | 通常长成常青树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L693)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349755-L349757) |
| `lumpy_sapling_waxed` | 臃肿树苗 | `pinecone`，`idle_planted2` | 通常长成臃肿常青树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L694)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347625-L347627) |
| `acorn_sapling_waxed` | 桦栗树树苗 | `acorn`，`idle_planted` | 通常长成桦栗树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L695)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341235-L341237) |
| `twiggy_nut_sapling_waxed` | 多枝树苗 | `twiggy_nut`，`idle_planted` | 通常长成多枝树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L696)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353925-L353927) |
| `marblebean_sapling_waxed` | 大理石芽 | `marblebean`，`idle_planted` | 通常长成大理石灌木 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L697)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347820-L347822) |
| `moonbutterfly_sapling_waxed` | 月树苗 | `baby_moon_tree`，`idle` | 通常长成月树，智能半径 1.6 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L698)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348410-L348412) |
| `palmcone_sapling_waxed` | 棕榈松果树苗 | `palmcone_seed`，`idle_planted` | 通常长成棕榈松果树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L699)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349505-L349507) |

原苗共用 `planted_tree.lua` 的主模拟接线，造出即用生长计时并挂 `MakeWaxablePlant`。喷蜡后取原苗的注册名作为动画键，七种各只有一项配置。蜡封版共用地面构造并省去原苗的生长计时、燃烧与原挖掘掉落，原苗成长目标可由注册行追到。[原苗计时与工作](../../../raw/current/scripts/prefabs/planted_tree.lua#L146-L175)、[原苗参数](../../../raw/current/scripts/prefabs/planted_tree.lua#L183-L189)、[蜡封苗取样和参数](../../../raw/current/scripts/prefabs/waxed_plants.lua#L275-L293)、[主模拟组件](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L332-L377)

### 常青、多枝与桦栗树

| 注册 | 基础简中名 | 默认 bank／build | 配置后的地图图标 | 证据 |
|---|---|---|---|---|
| `evergreen_waxed` | 常青树 | `evergreen_short`／`evergreen_new` | 常态 `evergreen.png`，桩／焦为 `evergreen_stump.png`／`evergreen_burnt.png` | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L686)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L345240-L345242) |
| `evergreen_sparse_waxed` | 臃肿常青树 | `evergreen_short`／`evergreen_new_2` | 常态 `evergreen_lumpy.png`，桩／焦同常青树 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L687)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L345245-L345247) |
| `twiggytree_waxed` | 多枝树 | `twiggy`／`twiggy_build` | 常态 `twiggy.png`，桩／焦为 `twiggy_stump.png`／`twiggy_burnt.png` | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L688)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353915-L353917) |
| `deciduoustree_waxed` | 桦栗树 | `tree_leaf`／`tree_leaf_trunk_build` | 常态 `tree_leaf.png`，桩／焦使用 `tree_leaf_stump.png`／`tree_leaf_burnt.png` | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L784-L796)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L344755-L344757) |

- 常青两种及多枝树由 `evergreens.lua` 统一基础标识并装入喷蜡回调。蜡封取样依次检查 `burnt` 或正在燃烧、`stump`、当前是否在第二套摇曳动画。动画键带类型与矮／中／高后缀，老树另有 `idle_old` 和 `stump_old`，老树原动画表的焦态走 `burnt_tall`。摇曳、焦态或桩态按键选择小地图图标。[原树名字](../../../raw/current/scripts/prefabs/evergreens.lua#L855)、[回调接线](../../../raw/current/scripts/prefabs/evergreens.lua#L942)、[老树动画](../../../raw/current/scripts/prefabs/evergreens.lua#L122-L135)、[类型与取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L297-L388)
- 桦栗树先取焦态或桩态，其余用原树当前叶色 `inst.build` 配合摇曳键。在绿色、黄、红、橙与无叶形态间选择，带叶条目覆盖 `swap_leaves`，蜡封厂隐藏 `mouseover`。原树进入怪物状态时移除 `waxable`，加载怪物状态也执行这一限制。焦态与桩态有独立动画和图标，常规站立形态沿用 CHOP。[叶色和取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L393-L451)、[怪物切换](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L305-L347)、[读档能力](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L1149-L1155)、[原树统一名](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L1317)、[原树接线](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L1405)

### 月树、棕榈松果树、大理石灌木与海树

| 注册 | 基础简中名 | 默认 bank／build | 动作、图标与间距差异 | 证据 |
|---|---|---|---|---|
| `moon_tree_waxed` | 月树 | `moon_tree`／`moon_tree` | 基础动作 CHOP，图标 `moon_tree.png`，焦态和桩态各覆写；智能半径 1.6 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L798-L812)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348660-L348662) |
| `palmconetree_waxed` | 棕榈松果树 | `palmTree`／`palmcone_build` | 基础动作 CHOP，图标 `palmcone_tree.png`，桩态及焦态各覆写 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L814-L827)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349500-L349502) |
| `marbleshrub_waxed` | 大理石灌木 | `marbleshrub`／`marbleshrub` | MINE，构造 `idle_tall` 和 `marbleshrub1.png`，配置后按阶段和外形。原株见 [[reference/prefabs/marble-plants#大理石灌木的成长与采掘|大理石灌木的成长与采掘]] | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L742-L755)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347830-L347832) |
| `oceantree_waxed` | 疙瘩树 | `oceantree_tall`／`oceantree_tall` | 树身、桩态与焦态都为 CHOP，常态图标 `oceantree_tall.png`，桩／焦各覆写 | [工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L829-L843)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349355-L349357) |

- 月树和棕榈松果树原工厂都把矮／中／高形态归到同一基础实体名，并设置防腐喷雾回调。蜡封取样先看正在燃烧或已焦，再看桩标签，其他按原树的 `size` 选择两种摇曳之一。桩态和焦态各有图标，站立默认动画为 `sway1_loop_tall`，配置会应用取样阶段对应的动画。[月树统一名](../../../raw/current/scripts/prefabs/moontree.lua#L577)、[月树接线](../../../raw/current/scripts/prefabs/moontree.lua#L649)、[棕榈松果树名](../../../raw/current/scripts/prefabs/palmconetree.lua#L571)、[棕榈松果树接线](../../../raw/current/scripts/prefabs/palmconetree.lua#L643)、[动画映射与选择](../../../raw/current/scripts/prefabs/waxed_plants.lua#L455-L495)
- 大理石灌木按原株 `statedata.name` 和 `shapenumber` 拼键，缺阶段则取 `tall1`。短、中、高三档分别配三种顶部外形。第一种用基础图标，第二、三种覆写顶部符号并各换对应编号图标。原株各阶段的采掘量由 `statedata` 给出，蜡封后固定 1 点 MINE。[原株阶段和采掘](../../../raw/current/scripts/prefabs/marbleshrub.lua#L59-L69)、[外形](../../../raw/current/scripts/prefabs/marbleshrub.lua#L91-L96)、[原株接线](../../../raw/current/scripts/prefabs/marbleshrub.lua#L212)、[蜡封取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L231-L253)、[蜡封灌木参数](../../../raw/current/scripts/prefabs/waxed_plants.lua#L742-L755)
- 疙瘩树原工厂将尺寸注册统一到 `oceantree`，再装防腐喷雾回调。蜡封工厂用 `MakeWaterObstaclePhysics(0.80, 2, 0.75)`，设置 `ignorewalkableplatforms` 和另设的物理半径查询值 2.35。取样时先判焦态和桩态。一般摇曳在原树已用芽位 `buds_used` 非空时选带芽动画条目，条目只决定是否隐藏整组 `tree_bud0–7`，原树具体芽位清单留在原树内部。常态沿用工厂默认的高树图标，焦态和桩态使用各自图标。[原树名字段](../../../raw/current/scripts/prefabs/oceantree.lua#L45)、[应用统一名](../../../raw/current/scripts/prefabs/oceantree.lua#L639)、[接线](../../../raw/current/scripts/prefabs/oceantree.lua#L725)、[原树芽位使用](../../../raw/current/scripts/prefabs/oceantree.lua#L413-L432)、[蜡封配置](../../../raw/current/scripts/prefabs/waxed_plants.lua#L503-L542)、[工厂物理参数](../../../raw/current/scripts/prefabs/waxed_plants.lua#L829-L843)、[水上物理](../../../raw/current/scripts/standardcomponents.lua#L672-L689)
- 疙瘩树配置完动画和 build 后执行宿主回调，移除 build 名的 `oceantree_` 与 `_jammed_build` 字段，用所得尺寸后缀分别生成挂在本体上的根影和波纹。例如 `oceantree_tall_jammed_build` 仍接 `_tall` 两项。读档重新 `Configure` 时也执行这个回调。根影和波纹各有独立注册及非持久化标记。[[reference/prefabs/oceantree_ripples_short]]、[挤压外观](../../../raw/current/scripts/prefabs/oceantree.lua#L399-L400)、[子实体回调](../../../raw/current/scripts/prefabs/waxed_plants.lua#L544-L549)、[SpawnChild](../../../raw/current/scripts/entityscript.lua#L896-L911)、[表现工厂](../../../raw/current/scripts/prefabs/oceantree.lua#L780-L841)、[表现注册](../../../raw/current/scripts/prefabs/oceantree.lua#L934-L939)

## 工作、回收与部署

- 喷蜡接线、外观快照和失败清理沿用[[reference/prefabs/waxed-plant-transplants#蜡封挖起与重新部署的共用规则|蜡封挖起与重新部署的共用规则]]。取样时命中焦态的条目保留 CHOP，命中带 `stump=true` 的条目才移碰撞并换 DIG。焦态判断优先于桩态，两个条件同时为真时会取焦态。疙瘩树的 `stump` 动画条目只设置动画、图标和隐藏芽符号，缺少 `stump=true`，因而保留水上碰撞和 1 点 CHOP。工作仍由当前动作的通用门槛结算。[配置树桩](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L69)、[常青取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L342-L354)、[桦栗取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L433-L445)、[月树及棕榈树取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L479-L491)、[海树桩条目和取样](../../../raw/current/scripts/prefabs/waxed_plants.lua#L509-L525)、[海树动作和物理](../../../raw/current/scripts/prefabs/waxed_plants.lua#L829-L843)、[工具门槛](../../../raw/current/scripts/actions.lua#L1694-L1739)
- 剩余工作量为 1 时，结算到 `workable` 的工作量大于 0 就会使其归零，再执行完成回调。这些宿主均用默认 `dug_<原株>_waxed` 求值。本版未登记这 15 个回收名，因此主模拟在完成 CHOP、MINE 或 DIG 后走约 2 秒淡出，先关碰撞、置非持久化，再删本体，子动画同步淡出。砍蜡封海树也走这个回调，水面位置及水上碰撞设定不会把它接回活树的倒树行为。[工作量与完成回调](../../../raw/current/scripts/components/workable.lua#L130-L164)、[默认名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L332-L357)、[结算分流](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[淡出时长](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L3-L4)、[移除与子动画](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L102-L159)
- 智能部署半径影响周围依赖该距离的放置检查。月树、月树苗取 `DEPLOYSPACING.PLACER_DEFAULT` 的一半，为 1.6，其余 13 项默认取 2 的一半，为 1。它是地面实体参与邻近放置判定的占位值。这一组地面实体由喷蜡原位生成，易混的 `sapling_moon_waxed` 与 `dug_sapling_moon_waxed` 另走库存移栽链。[[reference/prefabs/waxed-plant-transplants]]、[距离表](../../../raw/current/scripts/constants.lua#L2253-L2260)、[地面工厂设值](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L294-L301)、[注册智能半径](../../../raw/current/scripts/entityscript.lua#L861-L870)、[邻近判定](../../../raw/current/scripts/components/map.lua#L242-L253)
- 读档按 `savedata` 重新配置有效动画键及外观覆写。带桩态标记的条目恢复 DIG 与去碰撞，蜡封疙瘩树桩读档仍为 CHOP。叶色和石形图标由动画键恢复，海树根影与波纹随宿主回调重新生成。喷蜡即时的帧号和颜色由当次快照应用，通用存档没有逐项保存，重载使用动画随机帧与工厂色调。[配置、保存字段和帧](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L8-L84)、[保存与读取](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L227-L237)、[海树桩条目](../../../raw/current/scripts/prefabs/waxed_plants.lua#L509-L516)、[色调与地图优先级](../../../raw/current/scripts/prefabs/waxed_plants.lua#L32-L38)

## 验证记录

- 2026-11-21，Steam build 26474873。复核蜡封灌木工厂，补原株成长与开采入口。

- 源码审阅于 2026-11-21 按 Steam build `26474873` 核对 15 个登记、简中名、形态取样、宿主交互及读档分支。四个远古树蜡封注册见 [[reference/prefabs/ancient-trees#蜡封变体]]。
- 未覆盖非原版 prefab 注册、引擎运行中的海上接近和碰撞场景、贴图资源的实机表现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/plants-and-transplants-index|植株、树木与移植件]]。
