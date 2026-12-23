---
title: "舞台之手、多刺舞台之手与恐怖猎手行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查舞台之手为何追某类火源、多刺舞台之手的追敌和回位坐下，以及恐怖猎手避火炬、追打和游荡优先级。"
aliases: ["stagehandbrain", "stageusherbrain", "charlie_boss_runnerbrain", "舞台之手追光", "多刺舞台之手回位", "恐怖猎手怕火炬"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stagehand.lua", "prefabs/stageusher.lua", "prefabs/charlie_boss_runner.lua", "prefabs/queen_torch.lua", "brains/stagehandbrain.lua", "brains/stageusherbrain.lua", "brains/charlie_boss_runnerbrain.lua", "brains/braincommon.lua", "behaviours/findclosest.lua", "behaviours/chaseandattack.lua", "behaviours/doaction.lua", "behaviours/wander.lua", "behaviours/runaway.lua", "behaviourtree.lua", "components/knownlocations.lua", "entityscript.lua", "simutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 舞台之手、多刺舞台之手与恐怖猎手行为树

## 快速判断

[[reference/prefabs/stage-performers|三个实体]]各有已装载的同名行为树，真正起身、攻击和退场在[[reference/stategraphs/SGstage-performers|状态图]]。普通舞台之手搜索火源；引座者只在站姿执行追敌回位；猎手在跳扑期间关掉树中的行动分支。[舞台之手装配](../../../../raw/current/scripts/prefabs/stagehand.lua#L118-L125) [引座者装配](../../../../raw/current/scripts/prefabs/stageusher.lua#L275-L280) [猎手装配](../../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L159-L165)

## 舞台之手追火

- 根优先级参数 1 秒，先惊慌，再查夜晚且本体可起身，末位站定。追光节点以 50 查带 `fire` 且至少有 `campfire` 或 `lighter` 的实体，取搜索表首个非自身候选，持续时严格超过 5 秒才重选，中间检查目标有效及标签。这里的距离是节点搜索半径，普通光亮本身不会进入该候选表。[优先级与候选](../../../../raw/current/scripts/brains/stagehandbrain.lua#L5-L31) [选取与续查](../../../../raw/current/scripts/behaviours/findclosest.lua#L19-L70)
- 候选带 `player`、`playerlight`，或其最终容器属玩家时，停靠距离取 4；否则取候选当前光半径，无灯仍取 4。小于该距离时停步，否则请求走向候选边缘的 0.98 倍安全距。请求走法虽传 run，实装状态图只有步行入口。起身门允许无光，受光时只允许夜晚、非满月且严格 30 内无可见玩家；该玩家检查未传活体筛。[停距](../../../../raw/current/scripts/brains/stagehandbrain.lua#L11-L19) [移动请求](../../../../raw/current/scripts/behaviours/findclosest.lua#L51-L60) [可起身](../../../../raw/current/scripts/prefabs/stagehand.lua#L29-L32) [玩家距离](../../../../raw/current/scripts/entityscript.lua#L1452-L1455) [候选门](../../../../raw/current/scripts/simutil.lua#L159-L171)

## 多刺舞台之手追敌、回位和坐下

- Brain 初始化完成时把当时位置写入 `knownlocations.spawnpoint`。外层只在站姿进入主树，坐姿走站定。主树先响应 `minhealth` 并行放弃目标和等待 3 秒，再尝试追打。追打无额外时限，本体到目标三维距离达到 36 时放弃；Prefab 的周期留敌还另查严格水平距 24。[位置与优先级](../../../../raw/current/scripts/brains/stageusherbrain.lua#L6-L16) [位置写入](../../../../raw/current/scripts/components/knownlocations.lua#L61-L72) [主树](../../../../raw/current/scripts/brains/stageusherbrain.lua#L36-L64) [追击判定](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L65-L72) [放弃门](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L114) [本体保敌](../../../../raw/current/scripts/prefabs/stageusher.lua#L33-L36) [范围常量](../../../../raw/current/scripts/tuning.lua#L6899-L6901)
- 无战斗目标才进回位分支。非忙且有出生点时派走路 `WALKTO`，动作成功才发坐下。并行另一支等待 15 秒再原地发坐下，单项走路的超时参数为 17 秒。这个 `ParallelNodeAny` 会在任一子节点成功后结束，但其遍历仍会先按失败短路；首次动作因忙或无出生点返回空时，该次失败可以早于等待分支。没被上面的节点接管后才尝试无家锚游荡。[动作与等待](../../../../raw/current/scripts/brains/stageusherbrain.lua#L18-L55) [动作失败与超时](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56) [并行执行](../../../../raw/current/scripts/behaviourtree.lua#L661-L695)

## 恐怖猎手避火炬和寻路

- 0.25 秒优先级下，未带 `jumping` 才依次运行[[reference/prefabs/queen-torch|女王火炬]]逃离、通用追打、游荡。逃离以猎手自身处查询光表，开始须有效光源严格小于 10，持续到三维距严格大于 15 或光失效；Prefab 索敌与留敌查询的是候选处的光源，按光表 16 边界。即便猎手自身尚未触发逃离，目标仍可被火炬保护。[树优先级](../../../../raw/current/scripts/brains/charlie_boss_runnerbrain.lua#L39-L51) [光源与距离参数](../../../../raw/current/scripts/brains/braincommon.lua#L663-L674) [开始](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) [退出](../../../../raw/current/scripts/behaviours/runaway.lua#L149-L179) [目标门](../../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L26-L36) [光表判定](../../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) [光域参数](../../../../raw/current/scripts/tuning.lua#L9813)
- 末位游荡没有家锚。方向函数先探朝前 4 是否是陆地，若是则在原朝向两侧约 2° 内取偏移，否则在回头方向两侧约 11.25° 内取偏移。节点传单次步行 4 至不足 5 秒、等待 0，路径参数 `wander_dist=4` 并忽略墙。实际进场初步移动来自试炼调度，随后才由树接管。[方向与参数](../../../../raw/current/scripts/brains/charlie_boss_runnerbrain.lua#L5-L47) [无家锚](../../../../raw/current/scripts/behaviours/wander.lua#L86-L97) [方向使用](../../../../raw/current/scripts/behaviours/wander.lua#L110-L129)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核三个 Brain 的实际挂载、候选门、优先级、追击/逃离及回位分支。
- 未覆盖：其他生物的女王火炬行为、引擎路径可达性及实机轮询表现。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/special-encounters-index|拟态与特殊遭遇行为树]]。
