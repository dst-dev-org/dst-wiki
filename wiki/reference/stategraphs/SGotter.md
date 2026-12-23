---
title: "水獭掠夺者状态图（SGotter）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查水獭的拾取、偷窃、进食、回窝、咬击与甩鱼时点，以及跨平台跳跃门禁。"
aliases: ["SGotter", "水獭状态图", "水獭偷窃帧", "水獭甩鱼帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/otter.lua", "stategraphs/SGotter.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/childspawner.lua", "components/amphibiouscreature.lua", "brains/otterbrain.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 水獭掠夺者状态图（SGotter）

## 快速判断

[[reference/prefabs/otter|水獭掠夺者]]挂 `SGotter`，图内名是 `otter`，从 `init` 接待机。六个动作映射先拒绝带 `jumping` 的状态。[[reference/mechanisms/ai/otterbrain|行为树]]决定何时发出请求，状态图决定提交点。 [实装](../../../raw/current/scripts/prefabs/otter.lua#L263-L264) · [动作表](../../../raw/current/scripts/stategraphs/SGotter.lua#L3-L14) · [图名](../../../raw/current/scripts/stategraphs/SGotter.lua#L248-L259)

## 缓冲动作和攻击帧

| 动作 | 执行 |
|---|---|
| 拾取、采摘、放下 | `PICK` 与 `PICKUP` 共用忙碌拾取态，第 10 帧提交。`DROP` 第 40 帧提交。 [动作映射](../../../raw/current/scripts/stategraphs/SGotter.lua#L8-L13) · [两处时间线](../../../raw/current/scripts/stategraphs/SGotter.lua#L147-L159) |
| 偷窃 | `steal` 本身没有 busy 标签，第 10 帧执行，正常动画完成进入 `taunt`，离态清动作缓冲。执行还要过距离、对象有效和持有者相关门禁。 [时间线和离态](../../../raw/current/scripts/stategraphs/SGotter.lua#L162-L173) · [偷窃动作](../../../raw/current/scripts/actions.lua#L812-L829) |
| 进食 | 前导完毕进 `eat`。入态取不到带目标的缓冲就进失败态，第 1 帧尝试执行，执行失败也切失败态。 [前导和失败](../../../raw/current/scripts/stategraphs/SGotter.lua#L137-L140) · [读取与执行](../../../raw/current/scripts/stategraphs/SGotter.lua#L39-L72) |
| 回巢 | 进 `gohome` 在第 23 帧尝试提交。目标是窝点时要由 `childspawner` 查在册关系，接纳才转存、移除并恢复名额。 [状态](../../../raw/current/scripts/stategraphs/SGotter.lua#L160) · [通用提交](../../../raw/current/scripts/stategraphs/commonstates.lua#L493-L523) · [动作归巢](../../../raw/current/scripts/actions.lua#L2957-L2972) · [在册检查](../../../raw/current/scripts/components/childspawner.lua#L668-L715) |
| 咬击 | 通用 `doattack` 允许存活的不忙对象，或带 `hit` 且无 `electrocute` 的受击态。进攻击态启动攻击时钟，第 15 帧无参 `DoAttack`，读取当时的战斗目标并尝试命中。 [通用门](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [前摇](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1436) · [攻击帧](../../../raw/current/scripts/stategraphs/SGotter.lua#L175-L199) · [结算](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |

## 甩鱼与跨平台

- 到达一个仍在海上的鱼标签对象可直接进忙碌的 `toss_fish`，保存事件目标。第 6 帧要求入态对象仍有效、仍在海上，再由本体检查鱼标签和产物表，成功才替换为产物。无论转鱼成功与否，该帧都会播放声音。 [到达事件](../../../raw/current/scripts/brains/otterbrain.lua#L253-L259) · [保存与重查](../../../raw/current/scripts/stategraphs/SGotter.lua#L74-L102) · [产物门](../../../raw/current/scripts/prefabs/otter.lua#L24-L46)
- 两栖跳跃态在入态记录是否游泳。非游泳起跳入态就暂时撤掉边界碰撞，游泳起跳到第 9 帧才撤，离态恢复。泳态起跳第 0 帧溅水，落入游泳时后段第 4 帧停步并溅水，非游泳时第 6 帧停移动。 [跳跃配置](../../../raw/current/scripts/stategraphs/SGotter.lua#L215-L243) · [碰撞时点](../../../raw/current/scripts/stategraphs/commonstates.lua#L1021-L1042) · [离态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1105-L1114)
- 死亡图借用通用掉落和尸体流程。死亡入态在水中排水面死亡循环，通用尸体动画回调也可按当前两栖组件的水中标志选择该循环。 [死亡处理](../../../raw/current/scripts/stategraphs/SGotter.lua#L184-L199) · [通用掉落](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1466) · [尸体动画](../../../raw/current/scripts/stategraphs/SGotter.lua#L249-L257)

## 验证记录

- Steam build 26474873 静态核对动作图分派、帧和水陆衔接。未运行游戏，未逐帧展开通用睡眠、电击、成尸或所有跳跃落点。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
