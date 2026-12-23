---
title: 接近、定距与明暗移动节点
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 对照 Approach 与 RunToDist 的到达判据、FindLight 与 AvoidLight 的选点和状态返回，区分模块加载与实际使用。
aliases: [Approach, RunToDist, FindLight, AvoidLight, 行为树接近目标, 附身底盘拉开距离, 猪人找光, 避光行为]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [behaviours/approach.lua, behaviours/runtodist.lua, behaviours/findlight.lua, behaviours/avoidlight.lua, brains/smallghostbrain.lua, brains/carnival_hostbrain.lua, brains/spiderbrain.lua, brains/caveventmitebrain.lua, brains/spider_waterbrain.lua, brains/wx78_possessedbodybrain.lua, brains/pigbrain.lua, prefabs/pigman.lua, prefabs/wx78_possessedbody.lua, components/locomotor.lua, entityscript.lua, behaviourtree.lua, simutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 接近、定距与明暗移动节点

## 快速判断

- **选型**。接近一个实体用 `Approach` 的单边距离判据，围绕目标调整间距参看 `RunToDist`。找带标签的光源和按光照方向行走分别看 `FindLight`、`AvoidLight`。[接近](../../../../raw/current/scripts/behaviours/approach.lua#L53-L75) · [定距](../../../../raw/current/scripts/behaviours/runtodist.lua#L96-L124) · [光源](../../../../raw/current/scripts/behaviours/findlight.lua#L46-L49) · [光照角](../../../../raw/current/scripts/behaviours/avoidlight.lua#L64-L74)
- **运行边界**。节点设置 `status`，优先级树重评时首个普通运行或成功项获选。`Sleep` 写下次更新时间。节点重置回 `READY` 与移动组件 `Stop` 清目的地是不同操作，不能凭节点结束判断实体停步。[重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L630) · [休眠](../../../../raw/current/scripts/behaviourtree.lua#L97-L104) · [重置](../../../../raw/current/scripts/behaviourtree.lua#L161-L180) · [设目的地](../../../../raw/current/scripts/components/locomotor.lua#L1160-L1169) · [停步](../../../../raw/current/scripts/components/locomotor.lua#L1211-L1233)

## 关键流程

### Approach

`Approach(inst, target, dist, canrun)` 接受实体或取目标函数，距离也能传函数，只有显式 `false` 禁用跑步请求。`READY` 重取有效目标，和缓存目标不同才重新求函数距离。运行中继续用缓存实体。距离含高度，只有移动组件允许跳平台才比较平台。[构造与取值](../../../../raw/current/scripts/behaviours/approach.lua#L1-L25) · [测距](../../../../raw/current/scripts/behaviours/approach.lua#L36-L50)

- `READY` 无有效目标返回 `FAILED`。未判为跨平台且距离小于或等于阈值，直接 `SUCCESS`。其他情况进入 `RUNNING`，才检查目标死亡，失效或死亡时失败并停步。[起步](../../../../raw/current/scripts/behaviours/approach.lua#L57-L86)
- `RUNNING` 要未判为跨平台且距离**严格小于**阈值才成功，等距仍走移动分支。两条成功路径均未显式停步。允许跑步时，跨平台、距离超过阈值或 SG 已有 `running` 三者中任一成立就请求跑步，移动后 `Sleep(.25)`。[续行](../../../../raw/current/scripts/behaviours/approach.lua#L89-L106)

### RunToDist

[[reference/prefabs/runtime-wx-bodies|附身底盘]]主模拟装 `wx78_possessedbodybrain`，另见[[reference/mechanisms/ai/wx78-possessedbodybrain-no-package|同名简化模块的边界]]。实际树外层要求未带 `jumping` 或有 `prespin`、`spinning` 之一。前面的交互、救援、攻击及升级等分支让位后，若 `ShouldMoveAnyways` 为真或领队未攻击且在移动，再查 `LeaderInRangeOfTarget`。领队和目标都有且相距超过 14 时，这一步清底盘战斗目标并返回假，缺其一则放行。[加载](../../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L19) · [安装](../../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L634-L635) · [外层](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L716-L740) · [分支](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L767-L780) · [清目标](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L567-L579)

1. `READY` 用参数表的 `getfn(inst)` 取参照实体，可由 `fn(hunter, inst)` 否决。底盘传 `GetTarget`、动态距离 `GetRunDist`，末参 `allow_boats` 为真。无参照则失败，运行时参照失效或死亡还会停步。[参数](../../../../raw/current/scripts/behaviours/runtodist.lua#L3-L13) · [获取与检查](../../../../raw/current/scripts/behaviours/runtodist.lua#L78-L99) · [底盘目标](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L538-L565) · [期望间距](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L624-L643)
2. 以自己位置为搜索起点，沿背离参照实体方向试偏移，先避墙再放宽，必要时可选 `fix_overhang` 补查。发生偏转后不足 1 秒可重用偏移。最终目的地却是**参照位置加偏移**，偏移搜索通过不能保证最终点可达。[计算与缓存](../../../../raw/current/scripts/behaviours/runtodist.lua#L20-L73) · [偏移检测](../../../../raw/current/scripts/simutil.lua#L330-L359) · [相加](../../../../raw/current/scripts/behaviours/runtodist.lua#L96-L104)
3. 目的地距自己不超过 0.4 时直接失败并停步返回。否则有点请求跑步（`walk_instead` 可改步行），无点先失败并停步。这两条仍继续检查**实际距离平方与期望距离平方之差的绝对值**，小于 0.75 就改判成功并停步，包括刚才无点的情况。末尾 `Sleep(.125)`。[判定顺序](../../../../raw/current/scripts/behaviours/runtodist.lua#L101-L127)

### FindLight

普通[[reference/mechanisms/ai/pigbrain|猪人]]的非白天分支先试逃跑、取食、回屋和光下游荡等，再找光，之后才是该分支末尾的恐慌。传入搜索范围 20。`SafeLightDist` 对 `player`、`playerlight` 或通过 `target.inventoryitem` 查到玩家总持有者的对象取 4，其余取光照计算半径的三分之一。[加载](../../../../raw/current/scripts/prefabs/pigman.lua#L281) · [安装](../../../../raw/current/scripts/prefabs/pigman.lua#L341) · [分支](../../../../raw/current/scripts/brains/pigbrain.lua#L366-L388) · [范围](../../../../raw/current/scripts/brains/pigbrain.lua#L27) · [安全距离](../../../../raw/current/scripts/brains/pigbrain.lua#L198-L203)

- `READY` 立即按 `lightsource` 选目标并转运行。运行中上次选取距今超过 5 秒才重选，另用独立时间戳判断距上次跟随检查是否超过 1 秒。缺目标要到跟随检查时才失败。[两只时钟](../../../../raw/current/scripts/behaviours/findlight.lua#L1-L11) · [重选与检查](../../../../raw/current/scripts/behaviours/findlight.lua#L18-L49) · [实体查询](../../../../raw/current/scripts/simutil.lua#L233-L236)
- 目标有效且仍带标签时，求 `safe_dist(inst, target)` 或取传入值，空值回退到 5。距离严格小于安全距离才成功并停步，否则请求跑到从目标朝自身方向、安全距离 0.98 倍处。[移动](../../../../raw/current/scripts/behaviours/findlight.lua#L31-L40) · [邻接点](../../../../raw/current/scripts/entityscript.lua#L1409-L1418) · [近距](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)

### AvoidLight

`READY` 转 `RUNNING` 后在等待和走动间切换。时间超过 `phasechangetime` 或等待中照到光便切换。进入等待会停步，写入的是 `0.2 + 随机数 × 0.25`，未加当前时间。走动阶段才用当前时间加 1 至 4 秒的随机时长。正常路径自身没有成功或失败出口。[初始化](../../../../raw/current/scripts/behaviours/avoidlight.lua#L1-L12) · [阶段](../../../../raw/current/scripts/behaviours/avoidlight.lua#L39-L60)

开始走动时从网格检测通过的四向候选选角再偏转。行走时若取到光照角，另用光照角加 180° 再随机偏转至多 30°，调用 `WalkInDirection` 后请求休眠 0.1 秒。移动组件会清缓冲动作和目的地，存在 SG 时还需 `canrotate` 才设置方向。[选角](../../../../raw/current/scripts/behaviours/avoidlight.lua#L16-L36) · [行走](../../../../raw/current/scripts/behaviours/avoidlight.lua#L64-L74) · [消费](../../../../raw/current/scripts/components/locomotor.lua#L1236-L1248)

## 常见陷阱与限制

按模块名及类名检索本版 scripts 的 Lua，`Approach` 在小惊吓和良羽鸦树里有加载，`AvoidLight` 在三份树里有加载，但未找到这两类的直接构造调用。不能只凭 `require` 推断有对应行为。[接近加载一](../../../../raw/current/scripts/brains/smallghostbrain.lua#L1) · [加载二](../../../../raw/current/scripts/brains/carnival_hostbrain.lua#L4) · [避光加载一](../../../../raw/current/scripts/brains/spiderbrain.lua#L5) · [加载二](../../../../raw/current/scripts/brains/spider_waterbrain.lua#L5) · [加载三](../../../../raw/current/scripts/brains/caveventmitebrain.lua#L5)

## 验证记录

- 已核对四节点状态、时间与位移请求，追查猪人和附身底盘的接入分支。
- 未覆盖模组动态构造、引擎寻路结果或网格无可选方向时的运行表现。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/behaviours-index|移动与追击行为节点]]。
