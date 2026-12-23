---
title: "lunarriftmutationsmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界级月裂突变任务管理器：登记三种突变 Boss 的击杀、驱动 Wagstaff NPC 出场与奖励完成态，供猎人波次和竞技场流程查询。"
aliases: ["月裂突变管理", "突变Boss击杀登记", "lunarriftmutationsmanager"]
tags: [component, lifecycle, event]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/lunarriftmutationsmanager.lua", "prefabs/forest.lua", "prefabs/warg.lua", "components/hunter.lua", "prefabs/wagstaff_npc.lua", "components/wagpunk_arena_manager.lua", "prefabs/bearger.lua", "prefabs/deerclops.lua", "componentutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# lunarriftmutationsmanager

## 快速判断

- 职责与适用：挂在 TheWorld 上的任务进度组件（仅 forest 世界，prefabs/forest.lua:715）。登记 `mutatedwarg`／`mutatedbearger`／`mutateddeerclops` 的击杀（components/lunarriftmutationsmanager.lua:5-10），安排 Wagstaff NPC（`wagstaff_npc_mutations`）出场，并给出任务完成态。管理器本身不改写 Boss 数值（文件头注记 lines 1-2）。
- 优先使用：查询突变任务进度用 `IsTaskCompleted`、`ShouldGiveReward` 或 `GetNumDefeatedMutations`。Wagstaff NPC 持有管理器引用，并按已有或新出场分支驱动对话。[击杀计数](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L41-L47)、[任务与奖励查询](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L115-L121)、[对话分支](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L947-L965)。
- 重要副作用：向 TheWorld 推送 `ms_lunarriftmutationsmanager_taskcompleted` 时不传事件数据。竞技场管理器监听并处理 SparkArk 完成。首次登记某种突变体、旺普未被登记为已击败且没有已出场的 Wagstaff 时，才把遗体的 `health.destroytime` 设为 15 秒并尝试生成 NPC。[计时常量](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L14-L17)、[击杀分流](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L92)、[当局事件](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L129)、[读档事件](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L143-L153)、[监听](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1853)。
- 修改边界：仅主模拟。任务进度随世界保存和加载，`TryMutate` 保留给旧调用。[构造](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L16-L26)、[存读档](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L132-L154)、[旧接口](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L49-L65)。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `_MUTATIONS_NAMES`／`_MUTATIONS` | `table`（顺序固定数组／反向映射） | 供模组读取；顺序不可改（lines 4-10、23-24） |
| `SetMutationDefeated(ent)` | `(ent)`，按 prefab 去重登记 | 突变 Boss 死亡时调用。旺普已被击败则走 `OnRewardGiven` 置任务完成；否则已有 NPC 时调 `TalkAboutMutatedCreature(true)`，没有已出场 NPC 时走生成分支。[座狼](../../../raw/current/scripts/prefabs/warg.lua#L575-L576)、[熊獾](../../../raw/current/scripts/prefabs/bearger.lua#L404-L405)、[独眼巨鹿](../../../raw/current/scripts/prefabs/deerclops.lua#L302-L303)、[分流](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L92) |
| `TriggerWagstaffAppearance(ent)` | `(ent)` | 从遗体位置尝试半径为 8 的可走偏移，找不到就用原地。生成 `wagstaff_npc_mutations` 并定位后，`self.wagstaff` 仍存在才面向遗体并发起首次对话。若定位期间 NPC 进入休眠、走奖励路径且三种击杀已集齐，清表会把该引用置空。[生成和二次检查](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L94-L113)、[清空引用](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L29-L35)、[奖励门禁](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L129)、[休眠回调](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L979-L987) |
| `HasDefeatedThisMutation(prefab)` | `(prefab) -> bool` | 查询某种突变体是否已登记。猎人组件查询 `mutatedwarg`，并检查月亮门户，作为选择座狼追踪的条件。[查询](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L67-L73)、[组合条件](../../../raw/current/scripts/components/hunter.lua#L46-L50)、[追踪结果](../../../raw/current/scripts/components/hunter.lua#L382-L389) |
| `ShouldGiveReward()`／`IsTaskCompleted()` | `-> bool` | 前者在已置完成或三种全部讨伐时为真，后者返回已保存的完成标记。[条件](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L115-L121)、[对话与持久化](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L947-L957) |
| `OnRewardGiven()` | 置位并发事件 | 先置 `task_completed`，再向世界推完成事件；三种已集齐时清表并清空 Wagstaff 引用。[事件与重置](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L129) |
| `GetNumDefeatedMutations()`／`HasDefeatedAllMutations()` | `-> number`／`-> bool` | 进度统计；上限 `num_mutations = 3`（lines 41-47、34） |
| `RefreshDefeatedMutationsTable()` | 清空 wagstaff 与进度 | 重开一轮任务（lines 29-35） |
| `OnSave`／`OnLoad` | 存 `defeated_mutations`、`task_completed` | 存档含击杀表时恢复该表；存档标记任务完成时重发世界事件。[存读档](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L132-L154) |
| `TryMutate(ent, corpseprefab)` | 已废弃 | 源码注记 "Not used anymore"（lines 53-65）；`_CanCorpseMutate` 走 `CanLunarRiftMutateFromCorpse`。[根脚本的实际入口](../../../raw/current/scripts/componentutil.lua#L1525) |

## 典型接入

### 查询突变任务进度（服务端模组）

- 前提与选择：组件只存在于 forest 世界的 mastersim 端；直接读 `TheWorld.components.lunarriftmutationsmanager`，配合 `_MUTATIONS_NAMES` 可枚举目标 prefab，不依赖任何客户端同步。
- 生效与撤销：查询只读。`OnRewardGiven` 每次调用都会推送 `ms_lunarriftmutationsmanager_taskcompleted`，加载带完成标记的存档也会推送。监听器须允许重复通知。[当局](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L123-L129)、[读档](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L143-L153)。
- 原版依据：查询路径同 wagstaff_npc.lua:1048、wagpunk_arena_manager.lua:1853。

```lua
local function PrintMutationProgress()
    local mgr = TheWorld.components.lunarriftmutationsmanager
    if mgr ~= nil then
        print("defeated:", mgr:GetNumDefeatedMutations(), "done:", mgr:IsTaskCompleted())
    end
end

AddPrefabPostInit("world", function(inst)
    if not inst.ismastersim then
        return
    end
    inst:ListenForEvent("ms_lunarriftmutationsmanager_taskcompleted", function()
        print("lunar mutations quest completed")
    end)
end)
```

- 调整与验证：`_MUTATIONS_NAMES` 仅供读取，改动数组顺序会破坏 `MUTATIONS` 反向映射与存档索引（lines 4-12）。

## 常见陷阱与限制

- `TryMutate` 保留但已废弃（lines 53-65），新代码不要依赖；尸体变异实际由各 Boss prefab 的死亡链路自行处理。
- 击杀登记只认三种固定 prefab 名（lines 67-73 的 `MUTATIONS[prefab]` 检查），改名的自定义突变体不会被计入。
- 组件只挂在 forest（地表）世界上；洞穴世界没有该组件，`TheWorld.components.lunarriftmutationsmanager` 在洞穴为 nil，消费方均先判空（prefabs/warg.lua:575）。
- **生成结束时 NPC 引用可能为空**。包装 `TriggerWagstaffAppearance` 时，定位前的判活不能代替定位后重新取引用。手动调用对话前还要考虑实体是否有效。[两次检查](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L104-L113)、[对话入口判活](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L947-L950)。

## 验证记录

- 2026-11-28，Steam build `26797476` 定点复核。核对 NPC 出场与休眠结算、完成事件和存读档。其余已引用的实现和示例依赖以旧页快照的原始字节对照沿用。现场休眠行为未运行。 [复查记录](../../updates/build-26797476/index.md#wiki-沿用记录)。

- 源码审阅：2026-10-28，steam-buildid:26230496。通读 components/lunarriftmutationsmanager.lua 全文；核验 forest.lua:712 挂载、warg/bearger/deerclops 死亡登记、hunter.lua:47 波次查询、wagstaff_npc.lua:1048 引用与对话分支、wagpunk_arena_manager.lua:1853 事件监听。未运行游戏。
- 结构检查：validate_page.py / validate_source_links.py 通过（见批级自验）。

相关：[[reference/components/wagboss_tracker]]、[[reference/components/moonstorms]]
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
