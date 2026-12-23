---
title: "蒸馏的知识（archive_lockbox）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "档案馆知识发放物品：携带一组 1~8 乱序谜题，乐师谜题解开后由乐师主机推 onteach，对 20 单位内每个可见活玩家按其 builder 与各配方已知状态分别判发、单人实得 0~3 张 TECH.LOST 蓝图；本体由知识饮水机（archive_lockbox_dispencer）在电源允许（世界无 archivemanager 或 vault 产品均放行）且自身未在播放使用动画时抛出。"
aliases: ["archive_lockbox", "蒸馏的知识", "档案保险箱", "archive_lockbox_dispencer", "知识饮水机", "archive_dispencer_sfx", "archive_lockbox_dispencer_temp", "档案知识发放箱"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_lockbox.lua", "prefabs/archive_orchestrina_main.lua", "components/archivemanager.lua", "map/archive_worldgen.lua", "mainfunctions.lua", "prefabs/blueprint.lua", "simutil.lua", "components/inventory.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蒸馏的知识（archive_lockbox）

## 快速判断

- 职责与适用：档案馆（远古档案区）的**知识发放物品**本体。玩家从知识饮水机拿到它，拿去和乐师机关比对乱序数字——1 台主机 `archive_orchestrina_main` 加周围 8 个乐师座 `archive_orchestrina_small`（带 `resonator_socket` 标签，`order` 1–8），解谜成功后本体被触发、播开场动画并对周围玩家发蓝图（[8 键数组](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L149-L149)、[座工厂](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L463-L479)）。它是 `inventoryitem`（可拾取持有，[工厂](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L115-L174)），不是世界设施。
- 优先使用：查“TECH.LOST 蓝图怎么来”→ 本页 `teach()` 发放链；查“档案馆门禁为何不响应”→ `OnActivate` 的电源判定（[L191-L198](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L191-L198)）；查“配置发哪个配方”→ `product_orchestrina` 与世界生成轮转分配。
- 重要副作用：发放时 `inst.persists = false`，本体动画结束即 `Remove()`；`teach()` 对半径严格小于 20 的可见活玩家中带 `builder` 者逐个走发放循环——先给该玩家加一个 `archive_lockbox_player_fx` 子实体，再对每条配方分别判“`not KnowsRecipe` 且蓝图 `SpawnPrefab` 非空”才 `GiveItem`；实际入包 0~3 张（满包且活动槽不可用时蓝图会落地，不保证入包），按是否至少发出一张播新/旧知识台词（[L47-L100](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L47-L100)、[查活玩家](../../../raw/current/scripts/simutil.lua#L143-L157)、[GiveItem 溢出](../../../raw/current/scripts/components/inventory.lua#L1166-L1216)）。知识饮水机的音效与掉落动画见同节详述。
- 修改边界：本页只覆盖 `archive_lockbox.lua` 的 4 个注册及必要外部触发（乐师 onteach 源、档案电源组件、世界生成分配）；乐师谜题内部、各配方本体、`archive_resonator_item` 完整链、家具/地皮产物不在本页。默认客户端早退，所有玩法组件只在主模拟添加（[L133-L137](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L133-L137)）。
- 名称：简中 `STRINGS.NAMES.ARCHIVE_LOCKBOX`＝“蒸馏的知识”（[po](../../../raw/current/scripts/languages/chinese_s.po#L341455-L341457)）；`ARCHIVE_LOCKBOX_DISPENCER`＝“知识饮水机”（[po](../../../raw/current/scripts/languages/chinese_s.po#L341460-L341462)）。`archive_dispencer_sfx`／`archive_lockbox_dispencer_temp` 在 `.po` 无 NAMES 键，标题为效果描述非官方译名。候选名“archive_lockbox”是注册名工作名，简中名以 `.po` 实显为准。

## 注册与构造

`archive_lockbox.lua` 一次返回 4 个注册，首个实参 `archive_lockbox` 为本页主注册：[注册区](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L421-L424)。

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `archive_lockbox`（主） | `fn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank/build `archive_lockbox`、`idle` → 标签 `archive_lockbox` → `MakeInventoryFloatable` → `SetPristine` → 客户端早退 → 主模拟随机化 `puzzle`＝1~8 乱序 → `tradable`＋`inspectable`＋`inventoryitem`（`SetOnPutInInventoryFn`） → `product_orchestrina = nil` → 挂 `OnSave`/`OnLoad`/`teach`，监听 `onteach` 与 `animover`。 | 物品本体：谜题序列在构造时洗牌并存盘；持有即清掉落自删标记（[谜题](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L139-L146)、[组件](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L148-L171)、[入包回调](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L111-L113)）。 |
| `archive_lockbox_dispencer` | `dispencerfn`：Network＋MiniMapEntity（图标 `archive_knowledge_dispensary`）→ `MakeObstaclePhysics(0.66)` → bank `knowledge_dispensary`／build `archive_knowledge_dispensary`、`idle`、`Hide("moss")` → 标签 `structure`＋`dustable` → `scrapbook_specialinfo = ARCHIVEDISPENCER` → `SetPristine` → 客户端早退 → 主模拟 `inspectable`／`lootdropper`／`stalkerinspectable`／`activatable`（`OnActivate`、`quickaction=true`）→ `product_orchestrina`、`SetProductOrchestrina`、`OnSave`/`OnLoad`。 | 世界设施“知识饮水机”：按产品切贴图/图标/小地图，按 OnActivate 的电源门允许激活，vaultpowered 产品或世界没有 archivemanager 时放行；激活后把 `archive_lockbox` 物品抛出（[工厂](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L285-L383)、[外观切换](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L242-L272)）。 |
| `archive_dispencer_sfx` | `archive_dispencer_sfxfn`：Transform／SoundEmitter／Network → `SetPristine` → 客户端早退 → 主模拟 `persists = false`。 | 纯移动音效载体（无 AnimState、无组件），由饮水机使用动画生成并定时移动发声，播完被宿主 `Remove()`；无 `.po` NAMES 键（[工厂](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L385-L401)、[清理](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L325-L327)）。 |
| `archive_lockbox_dispencer_temp` | `worldgenitemfn`：Transform／Network → `SetPristine` → 客户端早退 → 主模拟 `persists = false`、0 秒后 `Remove()`。 | 世界生成占位物，只用于生成阶段记录 `product_orchestrina`；运行期实体自身零延时删除，与其携带的**生成数据**（供 `archive_worldgen` 搬运）分开——后者在回填时把 `data.product_orchestrina` 搬到正式饮水机后丢弃整张 temp 表（[工厂](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L403-L419)、[回填](../../../raw/current/scripts/map/archive_worldgen.lua#L30-L54)）。 |

## 关联机制导航

### 发放链：onteach → teach → 蓝图

- 触发源是乐师主机 `archive_orchestrina_main`。它先在半径 3 内筛除被持有的锁箱，仅余恰一个时才进入谜题完成检查（[筛选](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L49-L59)、[数量门](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L128-L140)），再按 GUID 收集 10 格内 8 个带 `resonator_socket` 的乐师座，比对各座 `order` 与锁箱 `puzzle`；当 8 个座都设好序（`#order == 8`）、序列匹配且 `lockboxents[1].product_orchestrina` 存在时，延时 1/3 秒对锁箱 `PushEvent("onteach")`（[收集](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L118-L126)、[比对](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L148-L168)、[推事件](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L242-L245)）。**只有配了产品的锁箱才会被触发**；`#order == 8` 指 8 个座的序列全部对齐。
- 锁箱 `fn` 监听 `onteach` → `OnTeach`：不在 `activation` 动画才移除 `inventoryitem`、播 `activation`＋开门声、`DoTaskInTime(174/30)` 调 `teach(inst)`（[L102-L109](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L102-L109)）。
- `teach()`：设 `persists = false`，按 `product_orchestrina` 算出 `recipe`／`recipe2`／`recipe3` 三条候选。`FindPlayersInRange(pos, 20, true)` 的判定是半径严格小于 20、`entity:IsVisible()` 且（`isalive=true`）非死的活玩家（[L62-L63](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L62-L63)、[simutil](../../../raw/current/scripts/simutil.lua#L143-L157)）。对每个有 `builder` 的玩家：先尝试 `SpawnPrefab("archive_lockbox_player_fx")` 并 `AddChild`（[L66-L70](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L66-L70)），再对三条配方**各自**判 `not KnowsRecipe` 且 `SpawnPrefab(recipe.."_blueprint")` 非空，才 `GiveItem`；三条彼此独立、各自计入 `got_new_blueprint`（[L73-L93](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L73-L93)）。`GiveItem` 满包且活动槽不可用时会落地，不保证进背包（[inventory.lua](../../../raw/current/scripts/components/inventory.lua#L1166-L1216)）。因此单人实得 0~3 张；一张都没发出才播 `ANNOUNCE_ARCHIVE_OLD_KNOWLEDGE`，否则播 `ANNOUNCE_ARCHIVE_NEW_KNOWLEDGE`（[L95-L97](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L95-L97)）。
- 配方映射（[L49-L60](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L49-L60)）：`teach()` 先按 `product_orchestrina` 定主配方（`recipe`），再可叠一张 `recipe2` 和一张 `recipe3`，逐产品为——`archive_resonator`：主配方改写为 `archive_resonator_item`，无附加；`vaultrelic`：主配方改写为 `vaultrelic_bowl`，附加 `vaultrelic_vase`＋`vaultrelic_planter`（共 3 张）；`turfcraftingstation`：主配方保留原值 `turfcraftingstation`，附加 `turf_archive`（共 2 张）；`turf_vault`：主配方保留原值 `turf_vault`，附加 `turfcraftingstation`（共 2 张）；其余产品主配方按原值发一张 `<product>_blueprint`。映射单向：`turf_archive` 只作为 `turfcraftingstation` 的附加输出出现，源码无 `product_orchestrina == "turf_archive"` 的反向分支（`turf_archive` 全文仅在 L56 出现一次）。一个锁箱最多覆盖 3 条配方，出现在 `vaultrelic`。

### 产品分配与电源门禁

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `API／数据：product_orchestrina` | 饮水机与锁箱都存该字段；饮水机 `SetProductOrchestrina` 把 `archive_resonator` 归一为 `archive_resonator_item` 并切外观，锁箱 `OnLoad` 同样归一。 | 世界生成按 `{"archive_resonator_item","refined_dust","turfcraftingstation"}` 轮转分配：先给已有饮水机按序写 `data.product_orchestrina`；若正式饮水机不足 3 台，`need` 先算 `3−已有数` 随即被硬覆写为 `3`，循环最多从剩余 temp 里随机抽 3 个搬入（temp 不够则当轮跳过），因此**不是精确补足到 3 台**。`updateart` 已被标注 deprecated，外部应走 `SetProductOrchestrina`。 | [归一/切换](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L274-L283)、[存盘](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L29-L45)、[弃用注记](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L380)、[轮转分配](../../../raw/current/scripts/map/archive_worldgen.lua#L19-L28)、[need 覆写](../../../raw/current/scripts/map/archive_worldgen.lua#L30-L50) |
| `API／数据：archivemanager` | 饮水机 `OnActivate` 先判本体 `vaultpowered`→直接放行；否则取 `TheWorld.components.archivemanager`，**组件不存在也放行**（`archivemanager == nil or archivemanager:GetPowerSetting()`）；只有组件存在且 `GetPowerSetting()` 为假才拒绝：`activatable.inactive = true` 并播 `ANNOUNCE_ARCHIVE_NO_POWER`。 | 两条绕过路径：①本体 `vaultpowered`（`turf_vault`／`vaultrelic` 产品，由 `updateart` 置位）；②世界根本没有 `archivemanager` 组件。二者之外的普通产品断电才被拒。`getstatus` 断电回 `POWEROFF`（ vault 产品由 `updateart` 清掉该状态）；电源状态本身不落档，由 `archive_switch` 恢复。 | [门禁](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L191-L236)、[无组件放行](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L196-L198)、[vaultpowered](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L242-L271)、[组件](../../../raw/current/scripts/components/archivemanager.lua#L34-L48)、[无存档说明](../../../raw/current/scripts/components/archivemanager.lua#L65-L66) |
| `关联 Prefab：archive_resonator_item` | 锁箱发放的是它的**蓝图**（`archive_resonator_item_blueprint`），不直接生成探测仪；探测仪完整链见其主页面。 | 配方 `TECH.LOST`，生成蓝图后尝试 GiveItem，容量不足可落地。 | [映射](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L49-L51)、[[reference/prefabs/archive-resonator]]、[[reference/prefabs/blueprints]] |
| `资源：anim archive_lockbox / archive_knowledge_dispensary[_b~e] / archive_dispencer_sfx` | 本体用 `archive_lockbox.zip`；饮水机本体 build `archive_knowledge_dispensary`，按产品 `AddOverrideBuild` 到 `_b`（`archive_resonator_item`）／`_c`（`refined_dust`）／`_d`（**专指 `turf_vault`**，非泛指地皮）／`_e`（`vaultrelic`），小地图图标同步切换。 | 原版资源，不随页分发；`moss` 的显示／隐藏看**本体 `vaultpowered` 标志**（`turf_vault`／`vaultrelic` 为真），不是全局通电——普通产品即使通电仍 `Hide("moss")` 且保留 `getstatus`。 | [资源与覆写](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L1-L25)、[外观与 moss](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L242-L272) |

## 典型接入

### 自定配方接入知识发放

- 前提与选择：`AddPrefabPostInit("archive_lockbox_dispencer", ...)` 对该注册的**所有**饮水机实例执行，不是“某台”；要只针对特定实例，需在钩子里用可验证条件筛选（如世界生成 layout 名、坐标），不能假定只命中一台（[postinit 应用](../../../raw/current/scripts/mainfunctions.lua#L394-L407)）。配方 `my_recipe` 仅注册还不够——发放靠 `SpawnPrefab(recipe.."_blueprint")`，只有 `CanBlueprintSpecificRecipe` 通过的配方（有 `level>0`、非 `nounlock`、无 `builder_tag`）才会被注册成同名 `<recipe>_blueprint`；把自定义配方直接以 `TECH.NONE`／`nounlock` 注册是拿不到该蓝图的反例（[蓝图资格](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[逐配方注册](../../../raw/current/scripts/prefabs/blueprint.lua#L237-L243)）。
- 生效与撤销：`SetProductOrchestrina` 归一并切 build/图标（[L274-L277](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L274-L277)）。但 postinit 在实体构造期执行，读档的 `SetPersistData` 在其**之后**调用 `OnLoadDispencer`，旧档里保存的 `product_orchestrina` 会覆盖 postinit 的赋值（[读档顺序](../../../raw/current/scripts/mainfunctions.lua#L487-L503)、[OnLoad](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L279-L283)）。示例因此包装原 `OnLoad`，在其后应用并透传 `data`；不读档的新实体靠 postinit 内的首次赋值。发放后锁箱自毁，不重复发。
- 原版依据：`SetProductOrchestrina`（[L274-L277](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L274-L277)）、`teach()` 的 `KnowsRecipe` 与逐配方发放（[L73-L93](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L73-L93)）；完整造物工程见 [[cookbook/new-item]]。

```lua
-- modmain.lua 服务端：让饮水机教自定义配方（含旧档兼容）
local MY_RECIPE = "my_recipe" -- 须有 level>0、非 nounlock/builder_tag，否则无同名蓝图

AddPrefabPostInit("archive_lockbox_dispencer", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end

    -- 新实体：构造期应用（对本注册所有实例生效）
    inst:SetProductOrchestrina(MY_RECIPE)

    -- 旧档：postinit 之后才读档，需包装原 OnLoad，在其后重新应用
    local old_onload = inst.OnLoad
    inst.OnLoad = function(inst, data)
        if old_onload then old_onload(inst, data) end
        inst:SetProductOrchestrina(MY_RECIPE)
    end
end)
```

- 调整与验证：若不处理旧档，保存过的饮水机会在 `OnLoadDispencer` 里恢复旧产品；`SetProductOrchestrina` 同步切 build/图标，勿直接赋值 `inst.product_orchestrina` 或调用已弃用的 `updateart`。要仅作用于单台时，把上面的赋值放进可验证的筛选条件里。

## 常见陷阱与限制

- **“挂了 inventoryitem 就会发蓝图”是误区。** `teach()` 由乐师 `onteach` 触发，且只在 `product_orchestrina` 非空时发；发放还需玩家在严格小于 20 的范围内可见且活着、带 `builder`，每条配方分别过 `KnowsRecipe` 与蓝图 `SpawnPrefab` 两道门。没配产品、不解谜、玩家不在可见活体范围、或同名 `<recipe>_blueprint` 不存在（如配方 `TECH.NONE`／`nounlock`）都拿不到对应那张（[触发](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L242-L245)、[发放](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L62-L98)、[蓝图注册](../../../raw/current/scripts/prefabs/blueprint.lua#L237-L243)）。
- **断电时并非所有饮水机都不可用。** 拒绝只发生在“组件存在且普通产品断电”这一支：`vaultpowered`（`turf_vault`／`vaultrelic`）跳过电源检查（`getstatus` 也被清掉），世界没有 `archivemanager` 时同样放行；只有 `OnActivate` 走 else 分支才置 `inactive=true`＋台词（[L191-L198](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L191-L198)、[else 分支](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L226-L230)、[L265-L271](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L265-L271)）。
- **电源状态不在组件内存档。** `archivemanager` 明确删除了 Save/Load，电源由 `archive_switch` 在读档时恢复；只查 `GetPowerSetting()` 的当前值，别假设它跨存档自恢复（组件[L65-L66](../../../raw/current/scripts/components/archivemanager.lua#L65-L66)）。
- **读档产品名归一。** 存的是 `archive_resonator` 时读档/发放前会被改成 `archive_resonator_item`，蓝图名随之变化（[OnLoad](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L34-L45)、[teach](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L49-L54)）。
- **旧锁箱不必然被清掉。** 饮水机新抛锁箱时只清除 `removewhenspawned` 仍为真的旧锁箱（`ErodeAway`）；玩家已拾起的锁箱会把该标记清 `nil`，不会被连带删除（[清旧](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L329-L340)、[入包](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L111-L113)）。
- 本页 4 注册都**不使用**作祟 helper（无 `MakeHauntableLaunch*` 调用），不存在弹飞/点燃/砸碎附加效果（[注册区](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L421-L424)）。

## 验证记录

- 源码审阅：2026-11-17，build 26474873；核验 4 个注册名与工厂分界、谜题洗牌与存盘、onteach→teach→蓝图全链与发放循环（半径 3 单箱、严格 <20 可见活玩家、FX 先、逐配方独立判已知与 Spawn、`GiveItem` 溢出落地、0~3 张）、逐产品主/附加配方映射、饮水机电源门禁两条绕过路径（vaultpowered／无组件）、`need` 覆写为 3 的世界生成回填、`_d` 专指 `turf_vault` 与 moss 随 vaultpowered、postinit→读档顺序与同名蓝图资格、乐师主机与 8 个乐师座布局及 `#order == 8` 比对、名称 `.po` 实显。未覆盖：乐师谜题内部状态机、`archive_lockbox_player_fx` 的完整交互、游戏运行。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/vault-relics|圣殿遗物与戍卫塔零件]]（`product_orchestrina == "vaultrelic"` 所发三张蓝图的产物页）

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
