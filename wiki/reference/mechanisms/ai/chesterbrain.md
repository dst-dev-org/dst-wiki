---
title: 切斯特与哈奇行为树
created: 2026-12-12
updated: 2026-12-20
type: mechanism
size_class: simple
summary: 解释切斯特与哈奇何时追上领袖、停步转向或改为游荡。
aliases: [chesterbrain, 切斯特跟随, 哈奇跟随]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [brains/chesterbrain.lua, prefabs/chester.lua, prefabs/hutch.lua, components/follower.lua, brains/braincommon.lua, behaviours/follow.lua, behaviours/faceentity.lua, behaviours/wander.lua, stategraphs/SGchester.lua, entityscript.lua, brain.lua, behaviourtree.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 切斯特与哈奇行为树

## 快速判断

- **宿主**。[[reference/prefabs/chester-hutch|切斯特与哈奇]]均在主模拟配 `SGchester` 与 `chesterbrain`。休眠、等待休眠判定或处于场景外时可先存构造函数，启动后才建树。[切斯特加载](../../../../raw/current/scripts/prefabs/chester.lua#L39) · [主模拟](../../../../raw/current/scripts/prefabs/chester.lua#L646-L649) · [安装](../../../../raw/current/scripts/prefabs/chester.lua#L696-L698) · [哈奇加载](../../../../raw/current/scripts/prefabs/hutch.lua#L34) · [主模拟](../../../../raw/current/scripts/prefabs/hutch.lua#L397-L398) · [安装](../../../../raw/current/scripts/prefabs/hutch.lua#L453-L456) · [门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218)
- **跟随入口**。两种伙伴用 `follower:GetLeader()`，先取 `itemowner` 再取 `leader`。查移动节奏要另看状态图，例如步行动画第 1 帧会调 `RunForward`。被吞状态有配对的停脑与重启调用。[读领袖](../../../../raw/current/scripts/brains/chesterbrain.lua#L12-L21) · [取值顺序](../../../../raw/current/scripts/components/follower.lua#L59-L61) · [移动帧](../../../../raw/current/scripts/stategraphs/SGchester.lua#L489-L497) · [停脑](../../../../raw/current/scripts/stategraphs/SGchester.lua#L409) · [重启](../../../../raw/current/scripts/stategraphs/SGchester.lua#L477)

## 关键流程

### chesterbrain

根优先级周期参数为 0.25 秒。重评先检查火伤、月火标志或作祟恐慌，再查电栏恐慌字段，之后依次尝试跟随、面向、游荡。首个运行或成功的节点获选，重评之间可续访当前运行项。[顺序和距离](../../../../raw/current/scripts/brains/chesterbrain.lua#L6-L39) · [公共门禁](../../../../raw/current/scripts/brains/braincommon.lua#L87-L106) · [调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L630)

| 阶段 | 判据与结果 |
|---|---|
| 何时跟随 | `Follow` 每次访问重取目标。`READY` 或换目标时，目标有效且三维距离严格大于 12 才从同平台开始接近。允许跳平台且两者平台不同也触发接近。最小距离为 0，不触发后退。其余情况返回 `FAILED`，原先正在跟随会停步。[距离与平台](../../../../raw/current/scripts/behaviours/follow.lua#L65-L79) · [进入](../../../../raw/current/scripts/behaviours/follow.lua#L82-L117) |
| 何时追到 | 接近中若失效或目标有生命组件且已死亡，失败并停步。平台判定不再有差异且距离严格小于 6，直接 `SUCCESS`，这条返回没有显式停步。其余时候请求前往目标位置。[运行检查](../../../../raw/current/scripts/behaviours/follow.lua#L120-L156) |
| 跟随让位后 | `FaceEntity` 取得领袖时会请求停步，目标仍有效且仍是同一个领袖时维持 `RUNNING`，有 `canrotate` 才请求转向。失去目标或领袖更换会失败。末项 `Wander` 读 `knownlocations:GetLocation("home")` 对应坐标，存在时才用 3 作离家距离参数，空值不会触发回点。[面向](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54) · [回调](../../../../raw/current/scripts/brains/chesterbrain.lua#L15-L21) · [游荡中心](../../../../raw/current/scripts/behaviours/wander.lua#L86-L101) · [回点](../../../../raw/current/scripts/behaviours/wander.lua#L110-L119) |

## 验证记录

- 已核对双宿主、跟随距离、面向和游荡回退，以及吞入与移动状态交界。
- 未覆盖离屏传送、容器变身或睡眠测试细节。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
