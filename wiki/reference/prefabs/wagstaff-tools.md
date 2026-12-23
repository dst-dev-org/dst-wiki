---
title: "瓦格斯塔夫工具（wagstaff_tool_1～5）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "月风暴实验专用道具：同工厂五注册、不存档（persists=false）、发微光的名字把戏（非 Winona 玩家看 LAYMAN 怪名）；由 moonstormmanager 在瓦格斯塔夫实验期间撒落（两侧首轮 10 秒、后续每 8 秒一次），玩家把工具交回瓦格斯塔夫 NPC（按点名收件）或无瓦实验体（要工具时收任意一件）推进实验。"
aliases: ["wagstaff_tool_1", "wagstaff_tool_2", "wagstaff_tool_3", "wagstaff_tool_4", "wagstaff_tool_5", "wagstaff_tools", "网状缓冲器", "装置除垢器", "垫圈开槽器", "概念刷洗器", "校准观察机", "怪异工具", "古怪工具", "奇异工具", "离奇工具", "诡异工具", "Reticulating Buffer", "Widget Deflubber", "Grommet Scriber", "Conceptual Scrubber", "Calibrated Perceiver"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagstaff_tools.lua", "components/moonstormmanager.lua", "prefabs/wagstaff_npc.lua", "prefabs/moonstorm_static.lua", "screens/redux/scrapbookdata.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 瓦格斯塔夫工具（wagstaff_tool_1～5）

## 快速判断

- 职责与适用：`prefabs/wagstaff_tools.lua` 用 `maketool` 工厂注册五件实验道具（1～5），全部是"实验期间撒落、点名上交"的任务消耗件，无配方、不可装备、不可燃。适合查"任务道具不存档＋到期清场"的组装（`persists=false`＋实验结束定向移除）与按观察者切换显示名的写法。[注册](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L135-L139)
- 优先使用：要查生成节奏与清场看下文[生成与回收](#生成与回收moonstormmanager-生命周期)；要查"谁收工具"看导航里的 `wagstaff_npc`／`moonstorm_static` 条目。
- 重要副作用：落地发微光（Light 模块）、放进物品栏熄灭；`irreplaceable`＋`wagstafftool` 标签；存档排除（`persists=false`），实验停止时按状态移除或淡出后移除。[灯与标签](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L93-L100)、[清场](../../../raw/current/scripts/components/moonstormmanager.lua#L439-L451)
- 修改边界：瓦格斯塔夫 NPC 本体、月风暴袭击触发、实验完成奖励与 wagboss 前置不展开（NPC 页 B24 待建）；本页只写工具的生成、上交与清理。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagstaff_tool_1`～`wagstaff_tool_5` | `maketool(name, …)` 单工厂：公共段（Transform/AnimState/Light/Network＋`MakeInventoryPhysics`、bank `wagstaff_tools_all`、build `wagstaff_tools`、各自动画、`SetErosionParams` 初值、Light 暖粉色参数、`irreplaceable`＋`wagstafftool` 标签、浮水、`displaynamefn`、`scrapbook_specialinfo="WAGSTAFF_TOOL"`）→ 主模拟 `persists=false`＋`inventoryitem`（掉落亮灯/拾起灭灯）＋`stackable`（40）＋`inspectable`＋`tradable`，最后 `erode(2, true)` 淡入 | 五件只差动画与侵蚀参数：1 听诊器/−0.20、2 扳手/−0.172、3 书/−0.175、4 多工具/−0.136、5 收音机/−0.3；无 SG/Brain。`displaynamefn`：非 Winona 玩家看 `*_LAYMAN` 名称键。[工厂](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L75-L133)、[注册表](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L135-L139)、[命名](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L14-L20) |

`erode` 是本文件的通用淡入/淡出线程：按侵蚀参数渐变材质、随机闪烁 `shadow`/Light，`removewhendone=true` 时淡出结束自毁——生成时 `erode(2, true)`（2 秒淡入），清场时 `erode(2, nil, true)`（2 秒淡出后 Remove）。[erode](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L22-L73)、[调用](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L126-L128)

## 生成与回收（moonstormmanager 生命周期）

世界组件 `moonstormmanager` 维护一个工具池：实验开始（含无瓦实验）时把五个注册名装进 `wagstaff_tools_original`，每件在场上最多一份（[无瓦侧池初始化](../../../raw/current/scripts/components/moonstormmanager.lua#L550-L558)、[有瓦侧池初始化](../../../raw/current/scripts/components/moonstormmanager.lua#L653-L667)）。

- **有瓦实验**（`beginWagstaffHunt` 生成 `wagstaff_npc`）：实验开始 **10 秒后首次撒落**（[计时](../../../raw/current/scripts/components/moonstormmanager.lua#L665)），此后 `spawnTool` **每 8 秒**一次（[续排](../../../raw/current/scripts/components/moonstormmanager.lua#L785)）：从池中随机抽一件未生成注册，在瓦格斯塔夫 NPC 周围找 6~10 距离可走点——`FindWalkableOffset` 失败落到零偏移，即**回退宿主原位**（[落点](../../../raw/current/scripts/components/moonstormmanager.lua#L779-L782)）；工具监听 `onremove`，被移除（含上交）时注册名回池。[spawnTool](../../../raw/current/scripts/components/moonstormmanager.lua#L756-L786)
- **无瓦实验**（wagboss 被击败后触发）：`beginNoWagstaffExperiment` 先生成 `moonstorm_static_roamer`（[生成](../../../raw/current/scripts/components/moonstormmanager.lua#L528-L535)），玩家捕获事件（[捕获](../../../raw/current/scripts/components/moonstormmanager.lua#L537-L546)）后才落实验体 `moonstorm_static_nowag`（注册于同文件，plain `moonstorm_static` 是另一注册） 并 `beginNoWagstaffDefence`；`spawnWaglessTool` 同节奏撒落——同样**首轮 10 秒**（[计时](../../../raw/current/scripts/components/moonstormmanager.lua#L558)）、**后续每 8 秒**（[续排](../../../raw/current/scripts/components/moonstormmanager.lua#L819)）、6~10 距离寻路失败回退实验体原位（[落点](../../../raw/current/scripts/components/moonstormmanager.lua#L812-L817)、[触发](../../../raw/current/scripts/components/moonstormmanager.lua#L822-L840)）。
- **上交**：瓦格斯塔夫 NPC 的 `WaitForTool` 随机点名 `wagstaff_tool_N` 并每 5 秒催促，`trader` 只收点名工具，收下即 `moonstormmanager:foundTool()` 恢复实验计时并 `item:Remove()`（[点名](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L133-L143)、[收下](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L100-L113)）；无瓦侧 `moonstorm_static` 在 `_needs_tool` 时收五件中任意一件（[验收](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L121-L148)）。
- **回收**：`StopExperiment`（实验停止/失败）把场上的工具清掉——在 limbo（无人拾取区）直接 `Remove`，否则摘掉 `inventoryitem` 并 `erode(2, nil, true)` 淡出自毁；因 `persists=false`，存读档本身也会让它们消失。[StopExperiment](../../../raw/current/scripts/components/moonstormmanager.lua#L439-L451)、[实验计时 90 秒](../../../raw/current/scripts/tuning.lua#L6238)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventoryitem`／`stackable`／`inspectable`／`tradable` | 可拾取 40 叠；掉落亮灯、拾起灭灯回调；交易值未设默认 0 | 仅主模拟；无 `equippable`，不是武器/工具装备 | [[reference/components/inventoryitem]]；[回调](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L6-L12)、[组件段](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L116-L125) |
| API／数据：`irreplaceable` 标签 | 防丢失系统豁免位（溺水不沉、地震不砸、海盗收编不移除等按标签放行） | 构造即挂；消费方在各自系统 | 无独立 Wiki 页；[drownable](../../../raw/current/scripts/components/drownable.lua#L278)、[quaker](../../../raw/current/scripts/components/quaker.lua#L26) |
| API／数据：`wagstafftool` 标签 | 消费方目前只有调试生成子类目；上交判定走 `tool_wanted` 的 prefab 精确比对，不认标签 | 构造即挂 | [调试](../../../raw/current/scripts/debugcommands.lua#L2256)、[上交](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L100-L104) |
| 关联 Prefab：`wagstaff_npc` | 有瓦实验的工具接收方（trader 点名） | 月风暴实验期间生成；NPC/实验流程归 B24 | Wiki 待建（B24）；[WaitForTool](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L133-L143) |
| 关联 Prefab：`moonstorm_static_nowag` | 无瓦实验体（plain `moonstorm_static` 是另一注册，有瓦侧用）；`_needs_tool` 时收任意工具 | wagboss 被击败后启用 | Wiki 待建；[trader](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L232-L235) |
| 关联 Prefab：`wagpunk_bits` 系 | 无直接引用；同属瓦格斯塔夫主题但机制独立（B13 页归属） | — | [[reference/prefabs/wagpunk-bits]] |
| 数据：`scrapbookdata.lua` 条目 | 五件各有图鉴条目（`subcat="wagstafftool"`、`specialinfo="WAGSTAFF_TOOL"`） | 客户端 UI 数据 | [条目](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1709-L1713) |
| 资源：`anim/wagstaff_tools.zip` | bank `wagstaff_tools_all`／build `wagstaff_tools`，五件各一个动画状态 | 五注册共用 | [声明](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L1-L4)、[设置](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L86-L88) |

## 常见陷阱与限制

- **不要按文件名找注册名**：文件与 `PREFABFILES` 里记的名字是 `wagstaff_tools`，实际注册名是 `wagstaff_tool_1`～`5`（工厂拼装），按 `wagstaff_tools` 去查注册/生成会全部落空。[注册](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L135-L139)
- **两套上交判定不同**：有瓦侧只收**当前点名**的那一件（给错名被拒），无瓦侧在要工具时收**任意**一件；写"交给实验体任意工具都行"只在无瓦侧成立。[点名](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L100-L104)、[无瓦验收](../../../raw/current/scripts/prefabs/moonstorm_static.lua#L125-L136)
- **不存档**：`persists=false`，读档即消失、也不会被保存进世界；不要把工具当持久奖励或库存组件。[设置](../../../raw/current/scripts/prefabs/wagstaff_tools.lua#L114)
- **无配方且不可获取于实验之外**：`recipes.lua` 无该五名（全表 0 命中），生成入口只有 `moonstormmanager` 两处撒落；实验外世界里的这五件只能来自调试命令。[生成](../../../raw/current/scripts/components/moonstormmanager.lua#L756-L786)
- **官方名**：五件真名（Winona 视角）网状缓冲器／装置除垢器／垫圈开槽器／概念刷洗器／校准观察机，其余角色看 LAYMAN 名怪异工具／古怪工具／奇异工具／离奇工具／诡异工具（`WAGSTAFF_TOOL_N`／`WAGSTAFF_TOOL_N_LAYMAN` 键）。[po](../../../raw/current/scripts/languages/chinese_s.po#L354350-L354397)

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `wagstaff_tools.lua` 全文（工厂、erode 线程、五注册）；`moonstormmanager.lua` 的池初始化、spawnTool/spawnWaglessTool、foundTool/foundWaglessTool、StopExperiment、DoTestForWagstaff 段；`wagstaff_npc.lua` 的验收/收下/点名段；`moonstorm_static.lua` 的 WAG_TOOLS/trader 段；图鉴条目与两套 po 名称键；配方缺席按全表检索确认。未覆盖：实验完成奖励流程、月风暴袭击调度、`erode` 逐帧视觉参数的实际效果。
- 2026-11-14 内部检视（RV3）修订：R9 池初始化两引用标签对调——`moonstormmanager.lua#L550-L556` 在 `beginNoWagstaffDefence`（无瓦侧）、`#L656-L666` 在 `beginWagstaffDefence`（有瓦侧），原页把后者标成"无瓦侧"；R10 无瓦实验括注补中间步骤（先生成 `moonstorm_static_roamer`，玩家捕获事件后才落实验体 `moonstorm_static_nowag`（注册于同文件，plain `moonstorm_static` 是另一注册） 并进入防守）；R11 "教学存档排除"改"存档排除"。
- 游戏运行：未运行。
- 结构检查：未执行（待主代理验收时按需运行）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
