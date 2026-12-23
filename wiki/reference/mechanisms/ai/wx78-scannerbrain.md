---
title: 生物扫描分析仪行为树
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 解释 WX-78 扫描仪为何找到目标却返回失败、如何跟随，以及扫描完成后何时返航和打印数据。
aliases: [wx78_scannerbrain, 扫描仪找目标, 扫描仪返航, TryFindTarget]
tags: [mechanism, ai, actions, event]
dst_build: "steam-buildid:27519578"
sources: [brains/wx78_scannerbrain.lua, prefabs/wx78_scanner.lua, stategraphs/SGwx78_scanner.lua, behaviours/doaction.lua, behaviours/leash.lua, behaviours/faceentity.lua, behaviourtree.lua, components/locomotor.lua, entityscript.lua, brain.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 生物扫描分析仪行为树

## 快速判断

- **宿主**。[[reference/prefabs/wx78-scanner|生物扫描分析仪]]工作实体 `wx78_scanner` 在主模拟先绑定回调，再装 `SGwx78_scanner` 与 Brain。实际建树还受休眠和停脑状态影响。[模块](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L24) · [主模拟](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L913-L914) · [接线](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L974-L997) · [注册](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L1221-L1225) · [实例](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218)
- **两个完成标志**。`_donescanning` 控制返航候选，SG 标签 `scanned` 会挡住整棵工作子树。前者已置真而后者尚未出现时，仍可由 Brain 请求走回领队附近。[完成回调](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L574-L596) · [根门禁](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L100-L124)

## 关键流程

### wx78_scannerbrain

各层优先级节点均传 1 秒。重评时依次看返航、无目标搜寻、有目标限距与朝向、领队限距、站定。普通分支首个成功或运行即获选，重评间可续访当前运行项。[树](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L100-L124) · [调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L632)

### 找到目标为何仍返回失败

1. 未完成且没有 `scantarget` 时尝试 `TryFindTarget`。要求有领队且在领队范围内。满足未学配方条件的候选列表非空时优先用它，取列表首个可用对象调用 `OnTargetFound`。[前置](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L478-L497) · [候选与选择](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L503-L549) · [领队距离](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L716-L728)
2. `OnTargetFound` 先移除周围扫描更新，登记目标并监听移除，清零扫描时间，再挂上范围和扫描检查。随后 `TryFindTarget` 仍返回 `nil`。因此 `DoAction` 的状态是 `FAILED`，`LoopNode` 在这里返回，不进入后面的空缓冲等待。传入的 3 秒是动作超时参数，空动作没有启动这段计时。[登记](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L457-L474) · [空返回](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L544-L551) · [调用](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L104-L110) · [动作节点](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55) · [循环](../../../../raw/current/scripts/behaviourtree.lua#L445-L465)
3. 在同次优先级重评中，后面的有目标分支可以读到刚登记的对象。令目标物理半径为 `r`，当前扫描距离为 `s`。`Leash` 外阈值为 `min(s - 0.05, r + 2)`，返回阈值为 `r + 0.1`。初访距离严格小于外阈值时失败让位，否则先停步转运行，续访超过返回阈值才请求移动，回到阈值内含等号即成功。[跟随距离](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L66-L91) · [扫描距离](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L34-L40) · [限距](../../../../raw/current/scripts/behaviours/leash.lua#L10-L27) · [比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)
4. 限距让位后，`FaceEntity` 初访取当前目标，运行时检查缓存目标有效，维持回调只问当前是否还有扫描目标，不比较身份。更低优先级的领队限距传 3 和 1.5，无领队时取自身位置，最后才站定。[朝向与回退](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L93-L120) · [领队位置](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L14-L21) · [面向节点](../../../../raw/current/scripts/behaviours/faceentity.lua#L16-L54)

### 扫描计时、返航和打印

- 进度由宿主更新。通过有效性与数据资格检查后，距离严格小于扫描距离且目标无 SG、无 `noattack` 或另有 `canwxscan` 时才累加 `dt`。超过对应时长才调成功回调，写完成标志、记录标识并清追踪。[可扫描性](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L398-L412) · [更新](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L415-L449) · [成功](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L574-L591)
- 返航函数首次取领队为空就直接调用返回成功回调，自己不返回动作。有领队时再次取值选定目的地，尝试添加可走偏移并构造 `WALKTO`。此路径只把返回回调挂在动作成功上，失败没有同样派发。移动组件仍要做起步检查。[返航](../../../../raw/current/scripts/brains/wx78_scannerbrain.lua#L26-L61) · [移动请求](../../../../raw/current/scripts/components/locomotor.lua#L1018-L1033)
- 返回回调立即派发 `scan_success`。SG 进带 `scanned` 的成功态，第 21 帧调用 `SpawnData`。主模拟此时重新取领队。若领队有 `dataanalyzer` 且扫描仪保有 `_scanned_id`，就调用 `SpendData`。仅当返回的 `amount` 大于 0 时，才生成 1 个 `scandata` 实体，再用 `SetStackSize(amount)` 设置这一堆的物品数量。动画结束转关机，执行 `DoTurnOff` 时撤脑。[派发](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L594-L596) · [接收](../../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L15-L17) · [成功态](../../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L200-L221) · [数据条件](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L736-L755) · [关机](../../../../raw/current/scripts/stategraphs/SGwx78_scanner.lua#L90-L108) · [撤脑](../../../../raw/current/scripts/prefabs/wx78_scanner.lua#L758-L767)

## 验证记录

- 已核对候选副作用、节点返回、跟随距离、扫描计时、返航回调和数据生成门禁。
- 未覆盖全部生物配方、数据额度变化、皮肤或存读档。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
