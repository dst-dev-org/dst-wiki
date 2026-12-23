---
title: "研究笔记（scrapbook_notes：wagstaff_*_note 六注册）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "月风暴研究者瓦格斯塔夫的六张「研究笔记」纸品：同一工厂按 NOTES 表生成 6 个 <name>_note 注册，全部用 scrapbook_note 标签＋scrapbookable 走图鉴的 Note 分支——读（TEACH，文案「研读」）经客户端**先尝试**把该 prefab 的图鉴条目标记为「本人已检视」、再尝试打开图鉴选中它——标记只看条目是否已登记与角色键是否匹配（**不需要 HUD**），HUD 只决定要不要打开界面、有没有界面才决定能不能选中；`TryToTeachScrapbookData_Note` 无论如何恒返回 true，所以「回执 true」既不代表「记到了」，也不代表「界面打开了」；服务端回转只清 10 秒预留，物品不消耗、可反复读；本 build 有两类生成点：`wagstaff_mutations_note` 由月风暴机械旁的 `WagpunkManager:SpawnNote` 生成，其余 5 个由竞技场瓦格斯塔夫在装填 `wagdrone_spot_marker` 后按已放置无人机数逐台发放（第 6 台起不发）。"
aliases: ["scrapbook_notes", "wagstaff_mutations_note", "wagstaff_materials_note", "wagstaff_energy_note", "wagstaff_containment_note", "wagstaff_thermal_note", "wagstaff_electricity_note", "研究笔记", "Research Notes"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/scrapbook_notes.lua", "prefabs/scrapbook_page.lua", "prefabs/wagstaff_npc.lua", "prefabs/wagstaff_machinery.lua", "prefabs/forest.lua", "components/wagpunk_manager.lua", "components/scrapbookable.lua", "components/erasablepaper.lua", "scrapbookpartitions.lua", "scrapbook_prefabs.lua", "screens/redux/scrapbookdata.lua", "screens/redux/scrapbookscreen.lua", "skins_defs_data.lua", "networkclientrpc.lua", "actions.lua", "componentactions.lua", "strings.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 研究笔记（scrapbook_notes：wagstaff_*_note 六注册）

## 快速判断

- 职责与适用：`prefabs/scrapbook_notes.lua` 用 `NOTES` 表＋一个工厂生成 6 个 `<name>_note` 注册，全部是"读→打开图鉴并对准某条目"的教学纸；与 [[reference/prefabs/scrapbook-page|丢失的图鉴页面]] 同走 `scrapbookable`，但教学分支不同（Note vs Random/Special）。查"读完扣不扣"看[关键流程](#关键流程读一次笔记会发生什么)。
- 优先使用：要给自定义物品接"读后在图鉴里标记/展示某条目"，复用 `scrapbookable`＋`SetOnTeachFn`，并让物品带 `scrapbook_note` 标签；想教随机未见条目则用 `scrapbook_page` 那一支。
- 重要副作用：读一次**不销毁物品**（`OnScrapbookDataTaught` 只清 `reserved_userid` 与远端定时器）。标记是**先执行**的一步：客户端 `SetInspectedByCharacter(inst.prefab, ThePlayer.prefab)` 把"该 prefab 条目被这个角色检视过"写进账号数据，条目未登记或角色位不合法时直接早退；之后才看 `HUD`——有 HUD 才 `OpenScrapbookScreen()`，界面存在才 `SelectEntry`。所以"没弹图鉴"不等于"没标记"，反之亦然；同一人重复读只在数据无变化时短路。
- 修改边界：六条笔记的图鉴正文（`SCRAPBOOK.SPECIALINFO` 文案）与图鉴界面行为只点到为止；月风暴事件的机械布置、`wagpunk_arena_manager` 状态机不在本页；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagstaff_mutations_note` | `MakeScrapbookNote(data)`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics`、bank/build 取 `data.build`（默认 `blueprint_tackle`）、浮水、加 `scrapbook_note` 标签＋`data.tags`（本条另有 `mutationsnote`）、`SetPrefabNameOverride("wagstaff_mutations_note")`、拾取音 `paper` → 主模拟加 `inspectable`／`inventoryitem`（图标固定 `wagstaff_mutations_note`）／`erasablepaper`／`fuel`(15)／`scrapbookable`（`SetOnTeachFn(OnTeach)`）＋`hauntable` | 唯一表项带 `tags` 的注册；生成点走月风暴机械旁 `WagpunkManager:SpawnNote`（竞技场那 5 个见下表）；**不挂** `named`（显示名靠 `nameoverride`）、无 `stackable`、无 `MakeSmallBurnable`／`MakeSmallPropagator`。[工厂](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L92-L147)、[表项](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L10-L16) |
| `wagstaff_materials_note`／`wagstaff_energy_note`／`wagstaff_containment_note`／`wagstaff_thermal_note`／`wagstaff_electricity_note` | 同一工厂、同一段初始化；`tags` 为 nil（除非后续补），`build` 均 `wagstaff_notes` | 五个注册形状完全相同，连 `SetPrefabNameOverride` 与图标都指向 `wagstaff_mutations_note`——所以它们**在背包与检视里都显示"研究笔记"**，只有图鉴条目的正文不同。[表](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L18-L40)、[注册循环](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L150-L154) |

**名称核验**：6 个注册共用同一个名称键 `STRINGS.NAMES.WAGSTAFF_MUTATIONS_NOTE`＝"Research Notes"／"研究笔记"；因为 `nameoverride` 在 `GetBasicDisplayName` 里先于 `name` 被查，六件物品都显示"研究笔记"，注册清单里 6 行同名。图鉴侧是 **6 条**条目（每条一个 `prefab` 键），但每条都写成 `name="wagstaff_mutations_note"`、`tex="wagstaff_mutations_note.tex"`——即 6 条共用同一显示名与贴图，各自的区别只在 `SCRAPBOOK.SPECIALINFO.<PREFAB>` 正文。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L354314-L354317)、[显示顺序](../../../raw/current/scripts/entityscript.lua#L687-L692)、[图鉴条目](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1700-L1708)

## 关键流程：读一次笔记会发生什么

1. **动作**：物品带 `scrapbookable`，`componentactions.scrapbookable` 无条件挂 `ACTIONS.TEACH`；因为带 `scrapbook_note` 标签，`ACTIONS.TEACH.strfn` 把文案切成 `"NOTES"`＝`STRINGS.ACTIONS.TEACH.NOTES`＝"Study"／"研读"（不是蓝图的"学习"）。[挂动作](../../../raw/current/scripts/componentactions.lua#L2889-L2891)、[strfn](../../../raw/current/scripts/actions.lua#L3250-L3259)、[文案](../../../raw/current/scripts/languages/chinese_s.po#L2119-L2121)
2. **服务端互斥与四条分支**（顺序即源码顺序）：`inst.reserved_userid` 已占用 → 对读的人说 `ACTIONFAIL.STORE.INUSE`、返回 true、不覆盖预约；`doer.userid` 为 nil → 不预约也不发 RPC，直接返回 true；专用服务器或 `doer ~= ThePlayer` → 预约后走 RPC 并开 10 秒 `CancelReservation`；本地主机 → 预约后当场调 `TryToTeachScrapbookData(true, inst)` 并立即 `OnScrapbookDataTaught` 收尾。[互斥与分流](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L67-L90)、[组件](../../../raw/current/scripts/components/scrapbookable.lua#L9-L15)
3. **Note 分支**：`TryToTeachScrapbookData` 先看 `_id`（>0 走特殊页），再看 `scrapbook_note` 标签 → `TryToTeachScrapbookData_Note(inst.prefab)`：先 `SetInspectedByCharacter(entry, ThePlayer.prefab)`（**条目未登记或角色不在白名单时直接早退**），再**仅当** `ThePlayer.HUD ~= nil` 才 `OpenScrapbookScreen()`、且 `scrapbookscreen ~= nil` 才 `SelectEntry(entry)`；函数无论如何 `return true`。[分支](../../../raw/current/scripts/scrapbookpartitions.lua#L388-L405)、[Note 实现](../../../raw/current/scripts/scrapbookpartitions.lua#L374-L386)、[早退](../../../raw/current/scripts/scrapbookpartitions.lua#L262-L281)
5. **回转**：客户端把结果经 `RPC.OnScrapbookDataTaught` 送回服务端，处理器调用 `inst:OnScrapbookDataTaught(player, response)`；笔记版的实现只清 `reserved_userid` 与定时器，**不 `Remove`**——这点与 `scrapbook_page`（按 `diduse` 抽堆叠移除）相反。[RPC](../../../raw/current/scripts/networkclientrpc.lua#L1228-L1236)、[回收预留](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L57-L65)
6. **端边界**：`SetInspectedByCharacter` 是**客户端账号数据**（`ScrapbookPartitions` 在客户端创建并载入），服务端只做互斥与预留；换角色读会按新角色位标记写不同位。[写入](../../../raw/current/scripts/scrapbookpartitions.lua#L262-L291)

## 可达性（先回源确认）

| 注册名 | 生成点 | 结论 |
|---|---|---|
| `wagstaff_mutations_note` | `WagpunkManager:SpawnNote(machinepos)` 在机械旁 `FindWalkableOffset` 落点 `SpawnPrefab("wagstaff_mutations_note")`；调用点是 `SpawnMachines`——只有当世界里还没有带 `mutationsnote` 标签的笔记时才生成 | 可达（月风暴机械布景旁，事件管理器驱动） |
| `wagstaff_materials_note` 等 5 个 | **竞技场装配**：`prefabs/wagstaff_npc.lua` 的 `DropNotesForDroneCount_Arena(inst, dronecount)` 以已放置无人机数索引 `WAGSTAFF_NOTES_ARENA`（1 materials／2 energy／3 containment／4 thermal／5 electricity）后 `SpawnPrefab`＋`inventory:GiveItem`＋入 `itemstotoss`，索引无值的第 6 台起不生成。调用点是竞技场瓦格斯塔夫（`wagstaff_npc_wagpunk_arena`）brain 的 `OnFinishExperiment_gestaltcage`，主体分工要说清：**玩家只做交付**——把 `gestalt_cage_filled1`／`filled2` 交给该 NPC，`trader` 的接受回调对三档 filled 笼子只回一句台词、注明「交给 brain 处理」（[接手](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1242-L1250)），因 `deleteitemonaccept = false`，笼子按 `GiveItem` 进 NPC 库存（[trader 配置](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1265-L1275)、[入库存](../../../raw/current/scripts/components/trader.lua#L143-L148)）；**持笼与执行都在 NPC**——brain 从自己的库存取带 `gestalt_cage_filled` 标签的笼，走到 `GetArenaSocketingInstFor` 选中的 `wagdrone_spot_marker` 旁调 `DoExperiment`（[取笼与调用](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L196-L209)），完成回调另有 `IsHeldBy(inst)` 守卫，随后把 marker `ReplacePrefab` 换成 `wagdrone_rolling`／`flying` 并 `TrackWagdrone`，再以 `GetTotalDronePlacementCount()`（只数这两类）取号，笔记经 `tossitem` 抛给玩家（[完成回调](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L144)）。另仍在 `forest.lua` 的 prefab 声明、`scrapbook_prefabs.lua` 的图鉴登记、`screens/redux/scrapbookdata.lua` 的图鉴条目与 `skins_defs_data.lua` 的图鉴键里出现 | 可达（Wagpunk 竞技场逐台装配；第 6 台及以后不发）。注意 wagboss 被击败后 filled cage 改走 `deployable` 直放（`gestalt_cage.lua:347-358`），那一路只生成无人机、不给笔记 |

证据：[生成](../../../raw/current/scripts/components/wagpunk_manager.lua#L464-L475)、[触发条件](../../../raw/current/scripts/components/wagpunk_manager.lua#L506-L528)、[五注册声明](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1173-L1182)、[图鉴登记](../../../raw/current/scripts/scrapbook_prefabs.lua#L1916-L1920)、[竞技场装配](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1297-L1307)、[取号与调用](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L121-L144)、[无人机计数](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1832-L1840)

## 典型接入

### 给自定义纸品接"图鉴笔记"分支

- 前提与选择：物品要能入栏（`inventoryitem`）。当 `_id` 未设置或不大于 0 时，带 `scrapbook_note` 标签的物品进入 Note 分支。客户端有对应图鉴条目，才有数据可供标记和选中；缺条目时，有 HUD 仍会打开图鉴，Note 分支照常返回 true。
- 生效与撤销：效果是"客户端账号数据＋尝试打开图鉴"。预约只在**远端分支**带 10 秒兜底定时器；本地主机分支当场教学并立即回调、不留定时器。`OnScrapbookDataTaught` 不是"可有可无"的装饰：**远端**回执走 `RPC.OnScrapbookDataTaught`，处理器先判 `inst.OnScrapbookDataTaught` 是否存在、缺失就跳过（那笔预约只能等 10 秒超时解除）；**本地主机**分支在 `TryToTeachScrapbookData` 之后**直接调用** `inst:OnScrapbookDataTaught(doer, diduse)`，省略这个方法会在读笔记时报错（missing method）。而且**清理顺序不能反**：`CancelReservation` 会把 `cancelreservationtask` 置 nil，若先调它再判 `if cancelreservationtask then … :Cancel()` 就永远不会执行，旧定时器留到超时会把下一个预约者的预约清掉。
- 原版依据：笔记的 `OnTeach`／`OnScrapbookDataTaught` 与 `ScrapbookPartitions` 的 Note 分支。[笔记实现](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L57-L90)、[分支](../../../raw/current/scripts/scrapbookpartitions.lua#L388-L405)

```lua
-- modmain.lua（两端各执行一次）：预约／回执四分支照原版写法
local function CancelReservation(item)
    item.reserved_userid = nil
    item.cancelreservationtask = nil
end

AddPrefabPostInit("my_research_note", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:AddTag("scrapbook_note") -- 决定走 Note 分支
    inst:AddComponent("scrapbookable")
    inst.components.scrapbookable:SetOnTeachFn(function(item, doer)
        if item.reserved_userid then
            return true -- ① 已被预约：不覆盖、不排队
        end
        if not doer.userid then
            return true -- ② 无 userid：不预约、不发 RPC（原版同样跳过）
        end
        item.reserved_userid = doer.userid
        if GLOBAL.TheNet:IsDedicated() or doer ~= GLOBAL.ThePlayer then
            -- ③ 远端：让客户端自己学，10 秒内没回执就解约
            item.cancelreservationtask = item:DoTaskInTime(10, function()
                CancelReservation(item)
            end)
            GLOBAL.SendRPCToClient(GLOBAL.CLIENT_RPC.TryToTeachScrapbookData, doer.userid, item)
        else
            -- ④ 本地主机：当场教并立即回转
            local diduse = GLOBAL.TheScrapbookPartitions:TryToTeachScrapbookData(true, item)
            item:OnScrapbookDataTaught(doer, diduse)
        end
        return true
    end)
    inst.OnScrapbookDataTaught = function(item, doer)
        if doer ~= nil and doer.userid == item.reserved_userid then -- 只有预约者能解约
            item.reserved_userid = nil
            if item.cancelreservationtask ~= nil then -- 先 Cancel 再丢句柄
                item.cancelreservationtask:Cancel()
                item.cancelreservationtask = nil
            end
        end
    end
end)
```

- 调整与验证：客户端实际读取的是 `screens/redux/scrapbookdata.lua` 产出的 `SCRAPBOOK_DATA_SET` 条目表（`scrapbookpartitions.lua` L77 建索引、L262-L281 用 `RedirectThing`＋`SCRAPBOOK_DATA_SET[thing]` 查表），所以除了 `scrapbook_prefabs.lua` 与 `skins_defs_data.lua` 的图鉴键，**还要有该 prefab 的图鉴数据条目**。缺条目时**不是整个 Note 流程早退**：`SetInspectedByCharacter` 只是自己不写标记；`TryToTeachScrapbookData_Note` 仍会在有 HUD 时打开图鉴并调 `SelectEntry(entry)`，而 `ScrapbookScreen:SelectEntry` 用 `self:GetData(entry) ~= nil` 挡住切换——界面开了、但停在该条目之前，函数照常返回 true。即：缺条目＝不写标记＋图鉴可能打开但不换页，回执仍为 true；这是示例前提，不是原版缺陷。回执里若带的是非预约者，按原版语义直接忽略，不能借此清掉别人的预约。
- 顺序自检（A 回执 → B 预约 → A 旧任务到期）：按上面写法，A 回执时先清 `reserved_userid`、再就地 `:Cancel()` 自己的定时器，B 之后才可能预约，A 的旧任务不再存在；若先调 `CancelReservation` 再判任务，B 的预约会在 A 的 10 秒到点时被清空——这正是原版把 `:Cancel()` 放在丢弃句柄之前的原因。[原版顺序](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L52-L65)、[预约与超时](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L76-L87)

## 常见陷阱与限制

- **六件同名不是写错**：全部 `SetPrefabNameOverride("wagstaff_mutations_note")` 且图标固定，`GetBasicDisplayName` 优先取 `nameoverride`，所以都显示"研究笔记"；要区分只能靠图鉴正文（`SCRAPBOOK.SPECIALINFO.<PREFAB>`）。写索引时不要按名字分辨，按注册名。[显示](../../../raw/current/scripts/entityscript.lua#L687-L692)、[正文键](../../../raw/current/scripts/languages/chinese_s.po#L366289-L366302)
- **`SetPrefabNameOverride` 不是 `SetPrefabName`**：前者只改显示用 `nameoverride`，`inst.prefab` 仍是 `wagstaff_thermal_note` 等真实名——Note 分支正是靠 `inst.prefab` 定位图鉴条目，若误用 `SetPrefabName` 会把六条全指向 mutations。[差别](../../../raw/current/scripts/entityscript.lua#L840-L850)、[消费](../../../raw/current/scripts/scrapbookpartitions.lua#L394-L395)
- **读笔记不消耗，读图鉴页可能消耗**：笔记的 `OnScrapbookDataTaught` 只清预留；`scrapbook_page` 的同名方法按 `diduse` 扣堆叠。跨页引用时不要合并成一句"图鉴类纸都会扣"。[对照](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L57-L65)、[图鉴页](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L11-L32)
- **不可燃、不可堆叠**：本文件的 `fn` 没有 `MakeSmallBurnable`／`MakeSmallPropagator`，也没有 `stackable`；只有 `fuel`＝15（可投入火堆当燃料但自身不着火）与 `erasablepaper`（制图桌擦成 1 张莎纸）。否定断言检索范围：`prefabs/scrapbook_notes.lua` 全部 `AddComponent`／`Make*` 调用。[组件段](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L125-L141)
- **预留可能卡住 10 秒**：客户端 doer 读时若 RPC 回来前物品被另一人拿走，预留靠 `DoTaskInTime(10, CancelReservation)` 自动解除；期间别人读只会听到 `INUSE`，笔记本身不受影响。[预留](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L76-L87)
- **五个注册的入口在竞技场，不在月风暴**：`wagstaff_materials_note` 等由竞技场瓦格斯塔夫在装填 `wagdrone_spot_marker` 后按已放置无人机数发放（第 6 台起不发），不要写成"某任务奖励"，也别与月风暴机械旁的 `wagstaff_mutations_note` 混成一路。本条已按 `scripts` 全域检索确认：五名唯一定名生成点是 `DropNotesForDroneCount_Arena`，写法是两步——先 `local prefab = WAGSTAFF_NOTES_ARENA[dronecount]`（L1298），`if prefab` 成立后再 `local note = SpawnPrefab(prefab)`（L1300）；源码没有「一条 `SpawnPrefab` 直接索引该表」的写法。另有人在 `forest.lua` 声明与三处图鉴数据里出现；动态拼名只有本文件的 `data.name.."_note"`（不产出这五个）。[检索依据](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L146-L146)、[装配点](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1297-L1307)

## 验证记录

- 2026-11-29，Steam build `26797476` 定向复核并改正"五个注册无生成点"的结论：回源 `prefabs/wagstaff_npc.lua` 的 `WAGSTAFF_NOTES_ARENA`（L1173-1179）、`DropNotesForDroneCount_Arena`（L1297-1307）与 `inst.DropNotesForDroneCount` 的赋值（L1412，仅竞技场版）、`brains/wagstaff_npcbrain.lua` 的 `OnFinishExperiment_gestaltcage`（L121-144）、`components/wagpunk_arena_manager.lua` 的 `GetTotalDronePlacementCount`（L1832-1840）与 `TrackWagdrone`（L442-445），并重跑五名的 `scripts` 全域检索。本页其余结论仍为 2026-11-16 的 26474873 审阅结果。
- 源码审阅：2026-11-16，Steam buildid 26474873。逐行实读 `scrapbook_notes.lua` 全文，`scrapbookable`／`erasablepaper` 全文，`scrapbook_page` 的对应方法、`scrapbookpartitions` 的三分支与 `SetInspectedByCharacter`、`networkclientrpc` 的 `OnScrapbookDataTaught`、`entityscript` 的 `SetPrefabName`／`SetPrefabNameOverride`／`GetBasicDisplayName`、`wagpunk_manager` 的 `SpawnNote`／`SpawnMachines`、`scrapbookdata` 的 6 条条目与 `chinese_s.po` 的名称／`SPECIALINFO` 键；可达性用 `scripts` 全域检索确认（`_note"` 全部命中逐条核对）。
- 未覆盖项：图鉴账号数据的同步/离线行为；`SCRAPBOOK_DATA_SET` 的完整构建流程；月风暴事件在非活动期是否仍会调用 `SpawnMachines`；`scrapbook_notes` 在图鉴界面里的排序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 图鉴页面族主章节：[[reference/prefabs/scrapbook-page|丢失的图鉴页面（scrapbook_page）]]
- 共用组件：[[reference/components/scrapbookable]]、[[reference/components/erasablepaper]]、[[reference/components/trader]]
- 同批同伴页：[[reference/prefabs/blueprints]]、[[reference/prefabs/sketches]]、[[reference/prefabs/mapscroll]]、[[reference/prefabs/cookbook-and-recipe-cards]]
- 关联世界机制：[[reference/prefabs/boss-parts]]

- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
