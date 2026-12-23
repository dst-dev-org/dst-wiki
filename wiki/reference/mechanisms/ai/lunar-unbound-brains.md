---
title: 虚影入侵与藤蔓 Brain 的挂载边界
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 说明两份未见原版挂载的月系 Brain 如何判失联、请求吐射或接近植株，并定位实际宿主使用的树。
aliases: [brightmare_gestaltinvaderbrain, lunarthrall_plant_vine_brain, 藤蔓行为树]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/brightmare_gestaltinvaderbrain.lua, brains/lunarthrall_plant_vine_brain.lua, brains/moonbeastbrain.lua, prefabs/pigman.lua, prefabs/gestalt.lua, prefabs/lunarthrall_plant.lua, prefabs/lunarthrall_plant_gestalt.lua, components/lunarthrall_plantspawner.lua, components/entitytracker.lua, components/combat.lua, behaviours/attackwall.lua, behaviours/doaction.lua, behaviourtree.lua, entityscript.lua, modutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚影入侵与藤蔓 Brain 的挂载边界

## 快速判断

- **适用范围**。本版 scripts 的 Lua 按两份文件的模块名、加载及 `SetBrain` 入口检索，未定位到指定它们的原版宿主。模组有按名拼接加载的入口。以下记录假定依赖齐备时的节点逻辑，不能直接推断游戏内哪种生物触发。[动态加载](../../../../raw/current/scripts/modutil.lua#L627-L634) · [安装条件](../../../../raw/current/scripts/entityscript.lua#L1129-L1142)
- **实际入口**。虚影用 `brightmare_gestaltbrain`。致命亮茄的藤蔓和末端接入 `SGlunarthrall_plant_vine`，入侵型虚影用另一棵 `lunarthrall_plant_gestalt_brain`。可对照[[reference/mechanisms/ai/gestalt-brains|虚影行为树]]与[[reference/mechanisms/ai/lunarthrall_plant_gestalt_brain|入侵型虚影行为树]]。[虚影加载](../../../../raw/current/scripts/prefabs/gestalt.lua#L19) · [安装](../../../../raw/current/scripts/prefabs/gestalt.lua#L209-L210) · [藤蔓](../../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L622-L628) · [末端与注册](../../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L861-L870) · [入侵型加载](../../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L14) · [安装](../../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L89-L95)

## 关键流程

两棵树的根重评周期参数均为 0.25 秒。重评时先运行或成功的分支占优。`DoAction` 在 `READY` 先调用候选函数，有动作就推给移动组件，空返回则失败，函数中已发生的操作仍然发生。[优先级](../../../../raw/current/scripts/behaviourtree.lua#L582-L630) · [提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55)

### brightmare_gestaltinvaderbrain

本模块和 `brains/moonbeastbrain` 各自声明并返回名为 `MoonBeastBrain` 的局部类。以 [[reference/prefabs/pigman|moonpig]] 为例，宿主文件加载 `brains/moonbeastbrain`，主模拟构造时安装它返回的类。以下入侵目标逻辑只描述 `brightmare_gestaltinvaderbrain`。[入侵类](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L18-L21) · [返回](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L139) · [月兽类](../../../../raw/current/scripts/brains/moonbeastbrain.lua#L17-L20) · [返回](../../../../raw/current/scripts/brains/moonbeastbrain.lua#L120) · [加载](../../../../raw/current/scripts/prefabs/pigman.lua#L984) · [安装](../../../../raw/current/scripts/prefabs/pigman.lua#L1007-L1017) · [注册](../../../../raw/current/scripts/prefabs/pigman.lua#L1049)

1. 恐慌优先。随后查 `entitytracker` 中的 `invadeTarget`。目标存在且距离严格小于 60 时清失联计时，其他情况首次检查记时，后续检查经过严格超过 5 秒才调用自身 `health:Kill()`。另定义的 `LostMoonCharge` 没有接入根树。[目标表](../../../../raw/current/scripts/components/entitytracker.lua#L35-L37) · [失联与独立函数](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L8-L51) · [距离比较](../../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [整棵树](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L103-L136)
2. 带 `gestalt_invader_spitter` 且有战斗目标时，先在没有 `spit_cooldown` 计时器时尝试 `TOSS`。前项未获选且距离不超过 4 时才尝试站定。两处用的是 `combat.target`。[吐射与等待](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L80-L100) · [优先顺序](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L112-L116)
3. 随后先找 1.25 内可锤的玩家骨架，找到就调用 `WorkedBy(inst, 1)`。无论是否找到骨架，正常返回后都试 `AttackWall`。墙节点成功才走重置冷却，`TryAttack` 在已处于攻击状态时也能返回真，不能以此判断已命中。[骨架](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L72-L77) · [序列](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L118-L122) · [序列推进](../../../../raw/current/scripts/behaviourtree.lua#L319-L335) · [墙节点](../../../../raw/current/scripts/behaviours/attackwall.lua#L12-L39) · [战斗请求](../../../../raw/current/scripts/components/combat.lua#L829-L842)
4. 入侵目标带 `wagstaff_npc` 且距上次受击超过 6 秒时，先向它限距（3、3）。限距让位后，`AttackInvadeTarget` 的事件派发已注释，包裹它的 `ActionNode` 仍返回成功，挡住同层后面的站定。根末尾依次是追击、入侵目标限距（15、6）和恐慌。[条件与空函数](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L54-L70) · [末段](../../../../raw/current/scripts/brains/brightmare_gestaltinvaderbrain.lua#L124-L134) · [动作节点结果](../../../../raw/current/scripts/behaviourtree.lua#L264-L267)

### lunarthrall_plant_vine_brain

- 仅在 SG 有 `idle` 标签时评估移动。若世界缺少 `lunarthrall_plantspawner`，先清已有 `plant_target`。已有目标带 `lunarthrall_plant` 字段为真时才重选，从合格植株中随机取一个，距离平方严格小于 `PLAYER_CAMERA_SEE_DISTANCE_SQ` 才留下。[根门禁](../../../../raw/current/scripts/brains/lunarthrall_plant_vine_brain.lua#L102-L109) · [替换](../../../../raw/current/scripts/brains/lunarthrall_plant_vine_brain.lua#L9-L29) · [候选池](../../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L397-L412)
- 到目标距离不超过 1 时直接请求 `infest`，未构造移动动作。大于 1 且不超过 8 时取植株位置，更远且未超过视距阈值则向目标偏转步进。超过视距只关闭本轮趋近标志，保留原目标。[分距](../../../../raw/current/scripts/brains/lunarthrall_plant_vine_brain.lua#L6-L9) · [分支](../../../../raw/current/scripts/brains/lunarthrall_plant_vine_brain.lua#L31-L58)
- 若不趋近，有玩家在范围内则沿缓存方向随机偏转。无玩家时交调度组件迁移，缺组件则移除自己。组件检查到目标无效也会移除，目标有效才寻找玩家视距外落点并改坐标。回调最终仅在取得位置且自身仍有效时返回 `WALKTO`。[视距外分流](../../../../raw/current/scripts/brains/lunarthrall_plant_vine_brain.lua#L61-L95) · [迁移](../../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L253-L281)

## 验证记录

- 已核对两树的门禁、副作用、动作返回与同类宿主实际安装入口。
- 未覆盖外部动态绑定、假设宿主的状态兼容性与动作最终结算。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/lunar-creatures-index|月灵与裂隙生物行为树]]。
