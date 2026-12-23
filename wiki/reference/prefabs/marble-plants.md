---
title: "大理石树与大理石灌木（marbletree、marbleshrub）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "大理石树是可采掘的世界地标，大理石灌木由大理石芽长成并在三个阶段循环。采掘灌木时按当前阶段结算大理石与大理石豌豆，成长会重设剩余工作量。"
aliases: ["marbletree", "marbleshrub", "marbletree_1", "marbletree_2", "marbletree_3", "marbletree_4", "marbleshrub_short", "marbleshrub_normal", "marbleshrub_tall", "大理石树", "大理石灌木", "大理石灌木掉落", "种大理石", "大理石灌木生长", "挖大理石豌豆"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/marbletree.lua", "prefabs/marbleshrub.lua", "prefabs/marblebean.lua", "prefabs/planted_tree.lua", "map/layouts.lua", "components/growable.lua", "components/workable.lua", "components/lootdropper.lua", "standardcomponents.lua", "componentutil.lua", "entityscript.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 大理石树与大理石灌木（marbletree、marbleshrub）

## 快速判断

- **世界生成的矿点**可用大理石树作为参照。它接入 `MINE`，耗尽 8 点工作量后结算大理石并移除。布局样例 `marblegarden_area` 的可选对象包括大理石树和邪恶花。 [采掘接线](../../../raw/current/scripts/prefabs/marbletree.lua#L85-L99) · [工作量](../../../raw/current/scripts/tuning.lua#L861-L862) · [布局填充](../../../raw/current/scripts/map/layouts.lua#L621-L625)
- **种大理石**走大理石豌豆 → 大理石芽 → 矮灌木。灌木在矮、中、高三阶段间循环，阶段改变会重设采掘工作量。 [种下豌豆](../../../raw/current/scripts/prefabs/marblebean.lua#L13-L19) · [苗株生成](../../../raw/current/scripts/prefabs/planted_tree.lua#L72-L79) · [苗株目标](../../../raw/current/scripts/prefabs/planted_tree.lua#L183-L187) · [灌木阶段接线](../../../raw/current/scripts/prefabs/marbleshrub.lua#L189-L196)
- **挖大理石豌豆**看灌木挖完时的阶段。中档和高档的抽签均在失败分支给豌豆，高档成功分支则给第二块大理石。 [掉落分支](../../../raw/current/scripts/prefabs/marbleshrub.lua#L29-L54)

## 注册与构造

| 注册与名称 | 构造与进入世界时的差异 |
|---|---|
| 大理石树 `marbletree`，固定外观 `marbletree_1`、`marbletree_2`、`marbletree_3`、`marbletree_4` | `makeMarbleTree` 循环导出 0 至 4 号工厂。基名在主模拟从 1 至 4 抽造型，带编号的工厂固定造型。工厂设置共同名称键 `MARBLETREE`。 [造型数](../../../raw/current/scripts/prefabs/marbletree.lua#L1-L5) · [命名](../../../raw/current/scripts/prefabs/marbletree.lua#L46-L51) · [显示键与初始化](../../../raw/current/scripts/prefabs/marbletree.lua#L75-L93) · [导出](../../../raw/current/scripts/prefabs/marbletree.lua#L110-L118) · [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L347835-L347837) |
| 大理石灌木 `marbleshrub`、`marbleshrub_short`、`marbleshrub_normal`、`marbleshrub_tall` | `MakeShrub` 生成同一类矿点。基名和 `_short` 起始于第一阶段，`_normal`／`_tall` 分别从第二／第三阶段开始。四个工厂的显示键均为 `MARBLESHRUB`。 [默认阶段与显示键](../../../raw/current/scripts/prefabs/marbleshrub.lua#L155-L160) · [初始阶段启动](../../../raw/current/scripts/prefabs/marbleshrub.lua#L220-L226) · [导出](../../../raw/current/scripts/prefabs/marbleshrub.lua#L229-L232) · [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L347830-L347832) |

两族均在 `SetPristine` 前构造网络实体、障碍碰撞和小地图图标。在 `TheWorld.ismastersim` 通过后才挂载采掘、检视与掉落组件。上表表示生成用的注册键，`SetPrefabName` 会设置实例的 `prefab` 字段，并通过该键读名称。 [树的构造与端分界](../../../raw/current/scripts/prefabs/marbletree.lua#L53-L86) · [灌木的构造与端分界](../../../raw/current/scripts/prefabs/marbleshrub.lua#L158-L184) · [灌木组件接线](../../../raw/current/scripts/prefabs/marbleshrub.lua#L194-L212) · [实体名称实现](../../../raw/current/scripts/entityscript.lua#L840-L844)

## 大理石树的采掘

未挖尽时，命中回调按剩余工作量切换外观，低于满值的三分之一用 `low`，其余低于三分之二用 `med`，两处比较均为严格小于。工作耗尽时，回调在树址生成 `rock_break_fx`，结算共享表 `marble_tree` 后立即移除树。该表有一块必掉的大理石，以及基础概率 0.5 的第二块，后者可受有效掉落归因对象的运气修正。 [外观与完工](../../../raw/current/scripts/prefabs/marbletree.lua#L31-L44) · [掉落表](../../../raw/current/scripts/prefabs/marbletree.lua#L14-L18) · [掉落归因和修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [共享表实际结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)

## 大理石灌木的成长与采掘

[[reference/prefabs/tree-seeds#树苗与成树|大理石芽]]计时到期时生成 `marbleshrub_short` 并调用 `growfromseed`。该方法选取三个顶部外形之一、设定灰度、将灌木设为第一阶段并播放萌发动画。直接生成任一灌木注册时，构造先用一号外形并在初始阶段启动成长。三个阶段的基础计时均为 2700 秒，叠加 ±300 秒的随机偏移，取值范围为 2400–3000 秒。这里的计算基数 `day_time` 为默认白天段的 300 秒。计时结束后进入下一阶段，高档之后回到矮档。进入新阶段时 `SetGrowth` 用该档的完整工作量覆盖剩余工作量。 [苗株替换](../../../raw/current/scripts/prefabs/planted_tree.lua#L72-L79) · [三个外形与阶段](../../../raw/current/scripts/prefabs/marbleshrub.lua#L17-L20) · [阶段与苗株起始](../../../raw/current/scripts/prefabs/marbleshrub.lua#L58-L109) · [构造起表](../../../raw/current/scripts/prefabs/marbleshrub.lua#L214-L223) · [白天段基数](../../../raw/current/scripts/tuning.lua#L19-L29) · [随机时长](../../../raw/current/scripts/tuning.lua#L845-L853) · [偏移函数](../../../raw/current/scripts/util.lua#L547-L549) · [成长循环](../../../raw/current/scripts/components/growable.lua#L93-L101) · [完成与再次起表](../../../raw/current/scripts/components/growable.lua#L121-L147)

| 挖尽时的阶段 | 满工作量 | 掉落 |
|---|---:|---|
| 矮 `short` | 6 | 1 块大理石 |
| 中 `normal` | 8 | 1 块大理石。额外豌豆来自基础成功率 0.75 的抽签失败 |
| 高 `tall` | 10 | 1 块大理石固定。另一份在基础成功率 0.5 的抽签成功时为大理石，失败时为大理石豌豆 |

表中是原厂的基础工作量和基础概率。结算时 `LootDropper` 先执行灌木的 `lootsetfn`，按当前阶段设置掉落，`TryLuckRoll` 使用有效的末次工作者作运气归因，无有效归因时使用基础概率。工作耗尽的回调播放破碎动画、生成岩石破碎特效并立即掉落，随后撤碰撞、设为不可点与不保存，动画结束时移除。 [阶段表](../../../raw/current/scripts/prefabs/marbleshrub.lua#L20-L56) · [工作量](../../../raw/current/scripts/tuning.lua#L845-L847) · [概率常量](../../../raw/current/scripts/tuning.lua#L9414-L9415) · [末次工作者登记](../../../raw/current/scripts/components/workable.lua#L145-L156) · [掉落准备](../../../raw/current/scripts/components/lootdropper.lua#L163-L191) · [运气抽签](../../../raw/current/scripts/componentutil.lua#L2237-L2251) · [灌木完工](../../../raw/current/scripts/prefabs/marbleshrub.lua#L111-L131)

## 关联机制导航

| 对象 | 实际接线 |
|---|---|
| [[reference/components/workable#工作顺序与原版完成位置|workable]]、[[reference/components/lootdropper#关键接口|lootdropper]]、`inspectable` | 两族在主模拟挂载。树以共享表结算，灌木调用阶段掉落回调。 [树](../../../raw/current/scripts/prefabs/marbletree.lua#L85-L99) · [灌木](../../../raw/current/scripts/prefabs/marbleshrub.lua#L198-L206) |
| [[reference/components/growable#生命周期|growable]] | 灌木挂载并开启阶段循环。组件保存阶段及当前成长剩余量，读档后使用阶段回调还原外观和完整采掘工作量。Prefab 自身的存读档另存造型和灰度。 [灌木存读档](../../../raw/current/scripts/prefabs/marbleshrub.lua#L134-L153) · [阶段回调](../../../raw/current/scripts/prefabs/marbleshrub.lua#L58-L64) · [组件存读档](../../../raw/current/scripts/components/growable.lua#L227-L268) |
| `hauntable`、[[reference/components/lunarhailbuildup#关键接口|lunarhailbuildup]] | 两族都通过 helper 挂载作祟与月雹组件。当前 `MakeHauntableWork` 的作祟回调直接返回 false。灌木另设小档月雹堆积。 [树的 helper 调用](../../../raw/current/scripts/prefabs/marbletree.lua#L101-L106) · [灌木的 helper 调用](../../../raw/current/scripts/prefabs/marbleshrub.lua#L208-L212) · [雪与月雹挂载](../../../raw/current/scripts/standardcomponents.lua#L850-L862) · [月雹配置](../../../raw/current/scripts/standardcomponents.lua#L895-L913) · [作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| `waxable` | 灌木通过 `MakeWaxablePlant` 挂载接收喷雾的上蜡回调，蜡封形态另见 [[reference/prefabs/waxed-trees-and-saplings#月树棕榈松果树大理石灌木与海树|蜡封树木与幼苗]]。 [灌木接线](../../../raw/current/scripts/prefabs/marbleshrub.lua#L208-L212) · [上蜡 helper](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685) |
| [[reference/prefabs/rock_break_fx|rock_break_fx]]、[[reference/prefabs/basic-mineral-materials#获取途径与入栏路径|大理石]]、[[reference/prefabs/tree-seeds#种植门禁与落点|大理石豌豆]] | 岩石破碎特效由两族的采掘完成路径生成。大理石和豌豆是在地上结算的物品，豌豆可部署出芽。 [树的结算](../../../raw/current/scripts/prefabs/marbletree.lua#L31-L36) · [灌木阶段表](../../../raw/current/scripts/prefabs/marbleshrub.lua#L20-L56) · [灌木完工](../../../raw/current/scripts/prefabs/marbleshrub.lua#L117-L131) · [豌豆部署](../../../raw/current/scripts/prefabs/marblebean.lua#L13-L19) |

## 常见陷阱与限制

- **等成熟再继续挖时重新估算工作量。** `_short`、`_normal`、`_tall` 只决定初始阶段，成长和读档的阶段设置会重新写入工作量。大理石树保留造型编号，但其原版 `workable.savestate` 保持默认关闭，树的读档回调只恢复编号并播完整外观。 [灌木阶段与循环](../../../raw/current/scripts/prefabs/marbleshrub.lua#L58-L64) · [读档阶段](../../../raw/current/scripts/components/growable.lua#L249-L268) · [树的读档](../../../raw/current/scripts/prefabs/marbletree.lua#L20-L29) · [工作量保存开关](../../../raw/current/scripts/components/workable.lua#L28-L36) · [组件存档](../../../raw/current/scripts/components/workable.lua#L106-L118)

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：两族构造与显示名、布局样例、豌豆到灌木的成长、阶段工作量、掉落归因、存读档及 helper 接线。
- 未覆盖：完整布局清单、巨型生物碰撞触发和月雹结算。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
