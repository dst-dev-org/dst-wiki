---
title: "饼干切割机行为树（cookiecutterbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查饼干切割机何时散开、逃离、回巢、登船、啃浮木及按已知家点游荡。"
aliases: ["cookiecutterbrain", "饼干切割机行为树", "饼干切割机怎么上船", "饼干切割机逃跑"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cookiecutter.lua", "brains/cookiecutterbrain.lua", "stategraphs/SGcookiecutter.lua", "behaviours/runaway.lua", "behaviours/leash.lua", "components/knownlocations.lua", "components/childspawner.lua", "components/map.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 饼干切割机行为树（cookiecutterbrain）

## 快速判断

[[reference/prefabs/cookiecutter|饼干切割机]]的根与内层都传 0.25 秒重评参数。带 `jumping` 时不评估内层，其余时候依次尝试钻孔停步、避开受惊同类、受击逃离、超距回巢、登船、浮木进食、贴近目标和游荡。木目标由本体的定时链挑选并向同类分享。跳上船后何时真的钻孔和打漏，见[[reference/stategraphs/SGcookiecutter|饼干切割机状态图]]。 [驱动](../../../../raw/current/scripts/prefabs/cookiecutter.lua#L204-L208) · [木目标来源](../../../../raw/current/scripts/prefabs/cookiecutter.lua#L52-L100) · [根顺序](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L60-L93)

## 散开、逃离与家点

- 钻孔标签先占住停步分支。之后 `RunAway` 从半径 3 的种群威胁标签 `scarytocookiecutters` 选对象，运行中距离严格大于 5 停止。只有本体带 `is_fleeing` 时，才再按 15.5／14.5 的参数避 `scarytoprey`。该次逃避重新搜威胁对象，受击者未在树上直接缓存实际攻击者。 [参数](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L13-L19) · [优先级](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L63-L76) · [运行门与结束](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L178) · [实体受击标志](../../../../raw/current/scripts/prefabs/cookiecutter.lua#L28-L41)
- 家点由巢组件写巢位置，脑初始化仅在缺记录时用当前位置补齐。距已知家点严格大于 24 时，较前的回巢分支发 `gohome` 并在树中等候。它请求图的退场动画，由本体回收或移除。无家点无法通过超距门，最后的游荡使用已知家点、范围 12；游荡方向从当前朝向加上随机值的立方偏角。 [家点初始化](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L95-L97) · [保留已有点](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) · [巢写位置](../../../../raw/current/scripts/components/childspawner.lua#L457-L475) · [中心与距离](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L37-L49) · [范围](../../../../raw/current/scripts/tuning.lua#L4108-L4116) · [行为分支](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L72-L89) · [图端处理](../../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L59-L67)

## 上船与啃浮木

- 当前非 busy、木目标有效且带 `boat`，到它的距离严格小于 6 时尝试登船。动作再查木目标取得位置，直接切 `jump_pre`，序列后面挂 5 秒等待节点。该等待属于行为树序列，不是跳跃结果的时钟。 [范围和切态](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L51-L58) · [等待参数](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L11) · [序列](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L78-L82) · [严格距离](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)
- 吃浮木要求木目标此刻有效、距自身严格小于 2、带 `edible_WOOD` 且未带 `INLIMBO`，不能燃烧或闷烧，坐标还须通过不允许平台的海洋门。缓冲随后以跳跃交给状态图，脚下没有平台的落水分支才尝试执行。牵引是后备，它仅取有效木目标的位置，参数为 0.1／0.1，通过范围与站位判断后接近。 [浮木候选](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L22-L35) · [平台与海洋](../../../../raw/current/scripts/components/map.lua#L105-L109) · [跳跃回水提交](../../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L476-L487) · [牵引参数](../../../../raw/current/scripts/brains/cookiecutterbrain.lua#L84-L89) · [通用牵引](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)

## 验证记录

- Steam build 26474873 静态核对实际树、逃遁阈值、坐标回巢与船木候选。未运行游戏，未验证多船争抢和路径落点。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物行为树]]。
