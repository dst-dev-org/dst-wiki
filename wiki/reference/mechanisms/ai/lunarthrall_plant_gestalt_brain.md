---
title: "入侵型虚影行为树（lunarthrall_plant_gestalt_brain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查入侵型虚影优先附身备用机体、如何选替代植株、远近接近门槛与屏外迁移。"
aliases: ["lunarthrall_plant_gestalt_brain", "入侵型虚影行为树", "入侵型虚影怎么找植物", "入侵型虚影屏外移动"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunarthrall_plant_gestalt.lua", "brains/lunarthrall_plant_gestalt_brain.lua", "brains/braincommon.lua", "behaviours/doaction.lua", "stategraphs/SGlunarthrall_plant_gestalt.lua", "stategraphs/commonstates.lua", "components/lunarthrall_plantspawner.lua", "constants.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 入侵型虚影行为树（lunarthrall_plant_gestalt_brain）

## 快速判断

[[reference/prefabs/lunarthrall-plant|入侵型虚影]]装配 `lunarthrall_plant_gestalt_brain`，优先节点参数 0.25 秒。只有图上有 `idle` 时执行根分枝，先尝试附身备用机体，再给普通植物找路。附身与捕获帧点在[[reference/stategraphs/SGlunarthrall_plant_gestalt|状态图]]。 [装配](../../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L85-L92) · [根分支](../../../../raw/current/scripts/brains/lunarthrall_plant_gestalt_brain.lua#L105-L117)

## 候选、步进和屏外迁移

- 共用机体节点在距离 10 内找 `possessable_chassis`、排 `NOCLICK`，带 `linkeditem` 的机体要有绑定主人。先向复核仍有效且有标签的机体牵引，处理距离参数 0.5／0.4；附身分枝再验证并立即发 `possess_chassis`。 [候选和节点](../../../../raw/current/scripts/brains/braincommon.lua#L620-L656) · [状态接入](../../../../raw/current/scripts/stategraphs/commonstates.lua#L2958-L2973)
- 植株目标失效，或世界缺 `lunarthrall_plantspawner`，清目标。若原目标已有亮茄占用，在登记植物群中随机找一个未占用成员，只接纳与虚影相距严格 `<40` 的替代候选；没有候选或挑中的太远就清空目标。这次替换只看挑中的一个。 [目标清理](../../../../raw/current/scripts/brains/lunarthrall_plant_gestalt_brain.lua#L8-L32) · [调度器候选](../../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L325-L331) [随机取一](../../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L397-L412) · [屏距](../../../../raw/current/scripts/constants.lua#L26-L27)
- 目标在 1 单位内（含端点）就将虚影放到目标坐标，直接进 `infest`；在 8 内（含端点）则把目标坐标给移动动作。更远时通常在朝目标方向的 ±0.45π 内挑路点，步长取 `[4,12)` 的随机值并受余距 75% 限制。刚从裂隙出来且仍有 `justspawned`，若目标严格超出屏距，转入游离分支。具体位置先装成目标为空、到点参数 0.2 的 `WALKTO`。`DoAction` 的 `run=true` 提交奔跑请求，图的 `OnLocomote(false, true)` 实际选步行状态。 [距离和路点](../../../../raw/current/scripts/brains/lunarthrall_plant_gestalt_brain.lua#L34-L61) · [缓冲和树](../../../../raw/current/scripts/brains/lunarthrall_plant_gestalt_brain.lua#L96-L117) · [任务请求](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L41) · [移动图门](../../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L25-L28) [共用派发](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405)
- 没有进行朝植株移动时，虚影在有玩家可见的范围内会记住一个随机主方向，以该方向散抛路点。离屏后调度器若仍有有效植株就尝试迁移到它附近且避开玩家观察范围；没目标则移除。没有调度器也会在离屏分支移除。 [游离条件与选点](../../../../raw/current/scripts/brains/lunarthrall_plant_gestalt_brain.lua#L64-L98) · [迁移与回收](../../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L253-L282)

## 验证记录

Steam 26474873 静态回源。覆盖实际挂载的植株虚影行为树和备用机体节点入口，步行逐帧与地形通行未实机演练。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/lunar-creatures-index|月灵与裂隙生物行为树]]。
