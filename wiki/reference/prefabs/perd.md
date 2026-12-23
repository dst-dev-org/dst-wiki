---
title: "火鸡（perd）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查火鸡从浆果丛或火鸡神龛附近出现的条件、黄昏归巢，以及火鸡年地面投食和死亡的红包门禁。"
aliases: ["perd", "火鸡", "火鸡出没", "火鸡红包", "火鸡回家", "火鸡贡品"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/perd.lua", "prefabs/berrybush.lua", "prefabs/perdshrine.lua", "prefabs/bundle.lua", "stategraphs/SGperd.lua", "components/homeseeker.lua", "components/lootdropper.lua", "components/inventoryitem.lua", "entityscript.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po", "simutil.lua", "brains/perdbrain.lua", "components/eater.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火鸡（perd）

## 快速判断

- 从[[reference/prefabs/berry-bushes|浆果丛]]采摘后可延迟刷出火鸡。火鸡年另有神龛通过附近浆果丛产火鸡。投食后的红包在吃完动画时结算，详见[[reference/stategraphs/SGperd|火鸡状态图]]。
- 安全地面食物、夜间归巢、神龛徘徊和避人有各自优先级，见[[reference/mechanisms/ai/perdbrain|火鸡行为树]]。鸡腿用途见[[reference/prefabs/drumstick|鸡腿]]，红包内容见[[reference/prefabs/bundle|打包与红包]]。

## 注册与构造

| 注册名 | 工厂与分端 | 主模拟装配 |
|---|---|---|
| `perd` 火鸡 | `fn` 先建立四向动画、物理和网络，预置 `character`、`berrythief`，火鸡年另加 `perd`。客户端在 `SetPristine` 后返回。 | `SGperd`、`perdbrain`，挂家园、物品栏、食物、睡眠、生命、战斗与掉落。可吃蔬菜和 `RAW` 类食物，生命 50、基础伤害 20、默认攻击间隔 3，世界选项可覆盖间隔。 [工厂](../../../raw/current/scripts/prefabs/perd.lua#L94-L125) · [装配](../../../raw/current/scripts/prefabs/perd.lua#L129-L167) · [注册](../../../raw/current/scripts/prefabs/perd.lua#L184) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L349590-L349592) · [调参](../../../raw/current/scripts/tuning.lua#L546-L551) · [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1628-L1655) |

## 生成和归巢

- 浆果丛的采摘回调排除带 `berrythief` 的采摘者及带 `_noperd` 标记的丛，再掷幸运检定。普通世界默认用 0.1 基值，火鸡年改用自己的 0.3 基值。通过后安排约 3～6 秒，届时浆果丛仍有效才在边上刷火鸡、播 `appear` 并记丛为家。火鸡自己采浆果因 `berrythief` 不触发这条刷怪分支。 [概率与生成](../../../raw/current/scripts/prefabs/berrybush.lua#L75-L108) · [普通概率](../../../raw/current/scripts/tuning.lua#L546) · [活动概率](../../../raw/current/scripts/tuning.lua#L3667) · [采摘者标签](../../../raw/current/scripts/prefabs/perd.lua#L115-L119)
- 火鸡年有原型台的火鸡神龛在白天开始后等 3～5 秒再检查。届时仍须是白天，神龛未烧毁、燃烧或阴燃，附近 16 距内没有可见且带 `perd` 的火鸡。神龛从 8 距内带 `bush` 和 `pickable`、排除 `fire`、`smolder`、`diseased`、且注册名前缀为 `berrybush` 的候选中随机取一个，向它发 `spawnperd`。浆果丛收到事件就调用生成回调，跳过采摘路径的 `_noperd`、幸运检定和 3～6 秒倒计时。 [安装监视](../../../raw/current/scripts/prefabs/perdshrine.lua#L94-L106) · [神龛选丛](../../../raw/current/scripts/prefabs/perdshrine.lua#L43-L69) · [可见火鸡筛选](../../../raw/current/scripts/simutil.lua#L31-L42) · [浆果丛事件](../../../raw/current/scripts/prefabs/berrybush.lua#L326-L328) · [直接生成与采摘门禁](../../../raw/current/scripts/prefabs/berrybush.lua#L75-L108)
- 火鸡保存原家园 GUID，载入后能解析引用才复绑。原家园被移除时，`homeseeker` 可清家园并移除自己的组件。行为树在非白天会重新选归巢动作的目标，可以选另一处浆果丛，选择动作本身未调用 `SetHome`。 [存读档](../../../raw/current/scripts/prefabs/perd.lua#L28-L42) · [失去家园](../../../raw/current/scripts/components/homeseeker.lua#L1-L12) · [选丛与动作](../../../raw/current/scripts/brains/perdbrain.lua#L23-L51)

## 火鸡年红包

- 活动期生成时已设寻神龛标记。受击会清周围 14 距内仍在找神龛的火鸡标记，并让被清标记的近邻递归检查各自周围。回调移除的是当前执行者的受击监听。若近邻递归时未再找到尚有标记的火鸡，该近邻可能仍保留监听。吃食组件成功接受食物时，在食物自己的 `OnEaten` 与移除之前调用火鸡的 `OnEat`。食物须有 `inventoryitem` 且此时未被持有，火鸡又无 `offeringcooldown`，才设置待投红包标记，并可重启寻神龛。 [活动装配](../../../raw/current/scripts/prefabs/perd.lua#L169-L179) · [受击传递与监听](../../../raw/current/scripts/prefabs/perd.lua#L48-L64) · [吃食回调次序](../../../raw/current/scripts/components/eater.lua#L270-L276) · [吃食门禁](../../../raw/current/scripts/prefabs/perd.lua#L66-L77) · [是否持有](../../../raw/current/scripts/components/inventoryitem.lua#L462-L464)
- 吃食动画结束后才调用投红包函数。此时若没有同名冷却，先启动一游戏日冷却，再生成红包并投出。优先向最近存活玩家投，找不到时改找最近玩家。普通死亡的固定掉落表是 2 鸡腿。活动期生成死亡掉落时，若没有该冷却，额外加入 `redpouch` 的 0.1 基础概率项。若走成尸，生成的死亡掉落可留给尸体结算。 [投红包及额外掉落](../../../raw/current/scripts/prefabs/perd.lua#L79-L90) · [固定表](../../../raw/current/scripts/prefabs/perd.lua#L17-L21) · [掉落生成](../../../raw/current/scripts/components/lootdropper.lua#L186-L211) · [吃完帧](../../../raw/current/scripts/stategraphs/SGperd.lua#L137-L156) · [死亡掉落分流](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [红包内容](../../../raw/current/scripts/prefabs/bundle.lua#L684)

## 验证记录

- 以 Steam build 26474873 核对注册、浆果丛及神龛两条入口、存读档、活动红包和死亡掉落。神龛配方、完整活动物品和客户端动画资源未展开。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
