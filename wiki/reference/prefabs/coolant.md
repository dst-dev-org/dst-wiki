---
title: "核化液（coolant）"
created: "2026-11-10"
updated: "2026-12-20"
type: prefab
summary: "prefabs/coolant.lua 单注册的可堆叠耗材，用于合成火花柜（security_pulse_cage）。旺普击败后，变异熊獾、独眼巨鹿和座狼生成战利品时各加入 1 个，落地仍受宿主的燃烧结算影响。waterproofer 有效度为 0，作用是物品自身不受潮。「coolant」标签在快照内无玩法消费者。"
aliases: ["coolant", "核化液", "冷却剂", "Coolant"]
tags: [prefab, item]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/coolant.lua", "components/waterproofer.lua", "components/inventoryitem.lua", "components/acidlevel.lua", "components/inventory.lua", "components/moisture.lua", "prefabs/bearger.lua", "prefabs/deerclops.lua", "prefabs/warg.lua", "components/lootdropper.lua", "stategraphs/SGwarg.lua", "screens/redux/scrapbookdata.lua", "prefablist.lua", "strings.lua", "skins_defs_data.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 核化液（coolant）

## 快速判断

- 职责与适用：`prefabs/coolant.lua` 注册 1 个可堆叠物品 `coolant`（[fn L5-L45](../../../raw/current/scripts/prefabs/coolant.lua#L5-L45)）。玩家侧定位是**合成耗材**（火花柜用料，[[reference/prefabs/security-pulse-cage]]）与变异巨兽掉落物，不是防水装备：waterproofer 组件有效度固定 0，玩家无法穿戴（无 equippable）。
- 优先使用：查掉落条件与消耗口读本页"获得路径与消耗"；想给物品做"不受潮"效果直接挂 waterproofer 组件（典型接入）。
- 重要副作用：物品永不积累潮湿——判定有两处：waterproofer 构造对已有 inventoryitem 调 `EnableMoisture(false)`（[waterproofer.lua L4-L10](../../../raw/current/scripts/components/waterproofer.lua#L4-L10)），inventoryitem 构造发现组件存在则不启用湿度（[inventoryitem.lua L87](../../../raw/current/scripts/components/inventoryitem.lua#L87)）；coolant 的挂载顺序（waterproofer 先、inventoryitem 后）走的是后一条。
- 修改边界：单注册、无 SG／Brain／Replica，纯服务端组件物品；「coolant」标签的消费者缺口见陷阱节。未覆盖：变异巨兽的生成与战斗（归巨兽页）、wagboss_tracker 组件内部。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `coolant`（核化液） | `fn()`：网络段（bank/build `coolant`、idle 循环动画、气泡高亮 `SetSymbolLightOverride`、`waterproofer`＋`coolant` 标签、浮水）→ `SetPristine` → master 段（随机起始帧、stackable SMALLITEM 40、inspectable、waterproofer `SetEffectiveness(0)`、hauntable、inventoryitem） | 防潮由双门禁兜底：waterproofer 先挂时其构造因 inventoryitem 未挂而跳过，随后 inventoryitem 构造检测到组件存在不开湿度（[coolant.lua L37-L42](../../../raw/current/scripts/prefabs/coolant.lua#L37-L42)、[inventoryitem.lua L87](../../../raw/current/scripts/components/inventoryitem.lua#L87)）；随机帧只在 master 段设置（[L30](../../../raw/current/scripts/prefabs/coolant.lua#L30)），客户端看到的帧由服务端动画同步 |

## waterproofer(0) 的实际消费者

派发要求"追到调用点"，快照内 waterproofer 组件的全部消费者只有四类，逐一核对：

| 消费者 | 调用点 | 对 coolant 的实际效果 |
|---|---|---|
| inventoryitemmoisture 开关 | waterproofer 构造函数：若有 inventoryitem 则 `EnableMoisture(false)`（[waterproofer.lua L4-L10](../../../raw/current/scripts/components/waterproofer.lua#L4-L10)）；卸载组件时恢复（[L14-L18](../../../raw/current/scripts/components/waterproofer.lua#L14-L18)）；`EnableMoisture(false)` 移除 `inventoryitemmoisture` 组件（[inventoryitem.lua L116-L125](../../../raw/current/scripts/components/inventoryitem.lua#L116-L125)，另一处同类判定 [L87](../../../raw/current/scripts/components/inventoryitem.lua#L87)） | **coolant 作为物品永不积累潮湿**（泡水／雨天拿在手里都不会变湿）——这是 waterproofer(0) 唯一实际生效的分支 |
| 酸雨腐蚀（acidlevel） | 遍历**装备槽**、只把 `effectiveness > 0` 的装备计入吸伤分摊（[acidlevel.lua L161-L169](../../../raw/current/scripts/components/acidlevel.lua#L161-L169)） | 无效：coolant 无 equippable，进不了装备槽；即使能穿，0 也被 `> 0` 过滤 |
| 装备防水合计（inventory） | `Inventory:GetWaterproofness(slot)` 有两个查询模式：**带 slot** 时查普通库存槽 `GetItemInSlot(slot)`（[inventory.lua L777-L779](../../../raw/current/scripts/components/inventory.lua#L777-L779)、[L2748-L2752](../../../raw/current/scripts/components/inventory.lua#L2748-L2752)），**不带 slot** 才遍历装备槽累加 `GetEffectiveness()`（[inventory.lua L2740-L2763](../../../raw/current/scripts/components/inventory.lua#L2740-L2763)）；两模式还受**函数入口短路**限制——宿主 `moisture:GetWaterproofInventory()`（`waterproofinventory` 或 forcedry）为真时直接返回 1、两个分支均不查（[inventory.lua L2740-L2743](../../../raw/current/scripts/components/inventory.lua#L2740-L2743)、[moisture.lua L171-L179](../../../raw/current/scripts/components/moisture.lua#L171-L179)）；玩家常规潮湿（雨速率与 `Moisture:GetWaterproofness`）走不带 slot 的装备遍历（[moisture.lua L217-L245](../../../raw/current/scripts/components/moisture.lua#L217-L245)） | coolant 无 equippable，进不了装备遍历；放进普通库存槽时可被显式带 slot 查询命中 `item.components.waterproofer`，但自身贡献仍是 0——整体返回值可因宿主短路提前返回 1，那是宿主条件、不是 coolant 的贡献 |
| 调试命令 | debugcommands 展示用 | 不构成玩法 |

结论：核化液挂 waterproofer 是"物品防潮"实现方式，**不是**防水功能——玩家常规潮湿与酸雨分摊两条链都走装备遍历，核化液进不了装备槽；即使它躺在普通库存槽里被显式带 slot 的 `GetWaterproofness` 查询命中，返回的自身贡献仍是 0（整体返回值还可能因宿主 `GetWaterproofInventory` 短路直接为 1，见上表）。`waterproofer` pristine 标签按源码注释只说**预置用于优化**（[coolant.lua L19-L21](../../../raw/current/scripts/prefabs/coolant.lua#L19-L21)），本次对 `raw/current/scripts` 的 `.lua` 检索范围内查不到 `HasTag("waterproofer")` 的实际动作消费（组件构造时还会重复加一次，[waterproofer.lua L6-L7](../../../raw/current/scripts/components/waterproofer.lua#L6-L7)）。

## 获得路径与消耗

- **掉落。** 装甲熊獾、晶体独眼巨鹿和附身座狼在生成战利品时，若世界有 `wagboss_tracker` 且 `IsWagbossDefeated()` 为真，便通过 `SetLoot` 向固定清单加入 1 个核化液。实际落地仍按各宿主的死亡和燃烧分支结算。附身座狼的死亡监听维持已有燃烧，`death` 入态先掉落、再处理火焰收尾。如果结算时仍在普通燃烧且符合 `DropLoot` 的燃烧改写条件，核化液会变成灰。同版的燃烧覆盖表和熟制产物中均无核化液对应项。[熊獾钩子](../../../raw/current/scripts/prefabs/bearger.lua#L753-L756)、[巨鹿钩子](../../../raw/current/scripts/prefabs/deerclops.lua#L650-L653)、[座狼钩子](../../../raw/current/scripts/prefabs/warg.lua#L777-L780)、[合入固定清单](../../../raw/current/scripts/components/lootdropper.lua#L236-L239)、[座狼维持燃烧](../../../raw/current/scripts/prefabs/warg.lua#L565-L577)、[座狼死亡入态](../../../raw/current/scripts/stategraphs/SGwarg.lua#L372-L388)、[落地改写](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)、[燃烧覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548)。
- **消耗**：`wagpunk_workstation_security_pulse_cage` 配方用料（铥矿×2＋约束静电×1＋核化液×1，[recipes.lua L1025](../../../raw/current/scripts/recipes.lua#L1025)；"约束静电"为 `NAMES.MOONSTORM_STATIC_ITEM` 简中实显）；产物（空柜火花柜）与捕捉机制见 [[reference/prefabs/security-pulse-cage|火花柜]]。
- **不可合成**：coolant 没有以它为产物的配方；图鉴登记为 item 类、堆叠上限 40（[scrapbookdata.lua L355](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L355)，与 `STACK_SIZE_SMALLITEM` 一致）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：waterproofer | `SetEffectiveness(0)`＋防潮开关 | 服务端；换材料无效度语义见组件页 | [[reference/components/waterproofer]]；[coolant.lua L37-L38](../../../raw/current/scripts/prefabs/coolant.lua#L37-L38) |
| 组件：stackable／inventoryitem／inspectable | 40 堆叠 | 服务端 | [coolant.lua L32-L42](../../../raw/current/scripts/prefabs/coolant.lua#L32-L42)、[tuning.lua L83](../../../raw/current/scripts/tuning.lua#L83) |
| API／数据：wagboss_tracker | 掉落门禁（boss 击败状态） | 世界级组件状态 | [bearger.lua L754](../../../raw/current/scripts/prefabs/bearger.lua#L754) |
| 关联 Prefab：`mutatedbearger`／`mutateddeerclops`／`mutatedwarg` | `LootSetupFn_mutated` 按旺普击败记录，用 `SetLoot` 向固定清单加入 1 个核化液 | 三种变异巨兽另用 `SetChanceLootTable` 配置各自的概率清单。实际落地按各宿主的死亡和燃烧分支结算 | [[reference/prefabs/mutatedwarg#死亡登记与战利品|附身座狼的核化液掉落]]。[座狼掉落钩子](../../../raw/current/scripts/prefabs/warg.lua#L777-L780)、[bearger.lua L753-L756](../../../raw/current/scripts/prefabs/bearger.lua#L753-L756)。另见 [[reference/prefabs/bearger#死亡掉落与留尸|装甲熊獾的核化液掉落]]、[[reference/prefabs/deerclops#死亡掉落与留尸边界|晶体独眼巨鹿的核化液掉落]]。 |
| 资源 | `anim/coolant.zip` | assets 声明与 bank/build 一致 | [coolant.lua L1-L3](../../../raw/current/scripts/prefabs/coolant.lua#L1-L3) |

## 典型接入

### 给自定义物品做"永不潮湿"

- 前提与选择：物品（如纸类、火药类）不希望泡水变湿时，挂 waterproofer 即可；有效度按需给 0（纯防潮）或正值（穿戴时还提供防水）。
- 生效与撤销：构造时生效；移除组件自动恢复湿度积累（[waterproofer.lua L14-L18](../../../raw/current/scripts/components/waterproofer.lua#L14-L18)）。

```lua
-- 自定义物品 fn() 的 master 段（先后顺序随意，双门禁都会关闭湿度）
inst:AddComponent("waterproofer")
inst.components.waterproofer:SetEffectiveness(0)   -- 不提供穿戴防水，仅物品自身不受潮
inst:AddComponent("inventoryitem")
```

- 调整与验证：组件构造内部也会补 `waterproofer` 标签（[waterproofer.lua L6-L7](../../../raw/current/scripts/components/waterproofer.lua#L6-L7)）；若物品可能被玩家穿戴并把有效度调为正值，acidlevel 会把它计入酸雨吸伤分摊（[acidlevel.lua L161-L169](../../../raw/current/scripts/components/acidlevel.lua#L161-L169)）。

## 常见陷阱与限制

- **边界：「coolant」标签当前无玩法消费者。** 对 `raw/current/scripts` 全部 `.lua` 检索 `coolant`（含大小写变体），**玩法消费**仅命中：注册清单 [prefablist.lua L317](../../../raw/current/scripts/prefablist.lua#L317)、配方按注册名配料（[recipes.lua L1025](../../../raw/current/scripts/recipes.lua#L1025)）、图鉴数据（scrapbook_prefabs.lua／scrapbookdata.lua）与三处巨兽掉落表；其余命中均为字符串／登记数据类——物品描述台词键（`STRINGS.CHARACTERS.*.DESCRIBE` 的 `COOLANT` 键，17 个 speech_*.lua 共 23 处，其中 6 处为 wx-78 其他台词键的文本提及）、英文名与描述（[strings.lua L4508](../../../raw/current/scripts/strings.lua#L4508)、[L19580](../../../raw/current/scripts/strings.lua#L19580)）、图鉴注册键（[skins_defs_data.lua L5758](../../../raw/current/scripts/skins_defs_data.lua#L5758)）。没有任何 `HasTag("coolant")` 分支——该标签当前只作标记，模组可自行消费但不能指望原版行为。
- **误区：核化液能当雨衣材料给玩家防水。** 组件有效度为 0 且无 equippable，玩家常规潮湿与酸雨分摊两条走装备遍历的消费链都到不了它；显式带 slot 的库存查询虽能命中普通槽里的 coolant，贡献也仍是 0（见上表）。
- **边界：旺普进度决定核化液是否入表。** 世界缺 `wagboss_tracker` 或旺普尚未击败时，掉落钩子执行 `SetLoot(nil)`。各巨兽的概率清单仍照常设置。[三种巨兽的掉落链](#获得路径与消耗)。

## 验证记录

- 源码审阅：2026-11-10，steam-buildid:26474873。`prefabs/coolant.lua` 全文；`waterproofer`／`inventoryitem`（EnableMoisture 段）全文；`acidlevel`（酸雨分摊段）与 `inventory`（防水合计段）的消费点核对；`grep coolant` 全 scripts 范围反查（标签消费者缺口结论即来自该次封闭检索）；三巨兽掉落接线段；图鉴/注册清单交叉核对；tuning 堆叠常量；配方；`chinese_s.po` `NAMES.COOLANT` 实显（核化液）。
- 源码复核（2026-11-14）：防水消费表补 `Inventory:GetWaterproofness` 的两个查询模式（带 slot 查普通库存槽／不带 slot 遍历装备槽，玩家常规潮湿走后者，补核 inventory.lua 与 moisture.lua）；记录 coolant 进普通槽可被显式查询但贡献仍 0；`waterproofer` pristine 标签预置依据改为 coolant.lua 优化注释，"无 `HasTag` 消费"等否定断言收窄为本次 `.lua` 检索范围。修订后机械校验随本批收口运行。
- 外部复检二轮修订：2026-11-14（同报告「第一轮外部定向复验」R16 残差）：两查询模式补函数入口短路——宿主 `moisture:GetWaterproofInventory()` 为真时 `GetWaterproofness` 直接返回 1、两分支均不查（inventory.lua L2714-L2717、moisture.lua L171-L179）；结论段区分「整体返回值可因宿主提前返回 1」与「coolant 自身贡献为 0」；"waterproofer" 标签用途按源码收窄为「预置用于优化」（coolant.lua L19-L21）。
- 未覆盖：`inventoryitemmoisture` 组件内部、巨兽变异条件与战斗、wagboss_tracker 的状态维护。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
