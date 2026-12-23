---
title: "犬牙陷阱（trap_teeth、trap_teeth_maxwell）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "mine 组件驱动的伤害地雷：普通犬牙陷阱（可入栏、10 次、60 点、半径 1.5、按玩家阵营过滤）经部署包布防，两版都在构造末尾 mine:Reset()，触发即打一次伤害并扣 1 次耐久，耗尽立刻卸 mine 并原地留残骸（普通版 3 秒）；麦斯威尔的犬牙陷阱（trap_teeth_maxwell）不可入栏、1 次、无玩家部署入口，残骸约 4.25 秒（先等 1.25 秒再播 used、再等 3 秒删），只做世界布景。"
aliases: ["trap_teeth", "trap_teeth_maxwell", "犬牙陷阱", "尖牙陷阱", "麦斯威尔的犬牙陷阱", "trap_teeth_placer", "地雷陷阱", "trap_teeth_rose", "trap_teeth_tiger", "玫瑰尖刺陷阱", "虎牙陷阱"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_teeth.lua", "components/mine.lua", "components/finiteuses.lua", "components/deployable.lua", "components/hauntable.lua", "components/inventoryitem.lua", "components/combat.lua", "components/map.lua", "map/rooms/forest/blockers.lua", "map/rooms/test.lua", "map/terrain.lua", "map/tasks/forest.lua", "map/tasks/maxwell.lua", "map/tasksets.lua", "map/tasksets/forest.lua", "prefabs/forest.lua", "prefabs/skilltree_wormwood.lua", "recipes.lua", "actions.lua", "componentactions.lua", "prefabskins.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 犬牙陷阱（trap_teeth、trap_teeth_maxwell）

## 快速判断

- 职责与适用：两个注册共用 `common_fn`，都挂 `mine` 组件做"搜索→触发→伤害→扣次"，伤害 `TUNING.TRAP_TEETH_DAMAGE`＝**60**、半径 `TRAP_TEETH_RADIUS`＝**1.5**。普通版可入栏、10 次、可按右键复位，靠 `deployable` 布防；Maxwell 版不可入栏、**1 次**、对齐值换成 `nobody`，只由世界生成摆放。两版构造末尾都 `mine:Reset()`；只有普通版带 `inventoryitem`，玩家部署入口只在这里；耗尽后 `mine` 立即卸载，右键复位对两版都不再成立。[工厂](../../../raw/current/scripts/prefabs/trap_teeth.lua#L115-L176) [注册](../../../raw/current/scripts/prefabs/trap_teeth.lua#L210-L212) [数值](../../../raw/current/scripts/tuning.lua#L2025-L2027)
- 优先使用：搜索半径／阵营／复位语义改 [[reference/components/mine]]；耐久与耗尽回调改 [[reference/components/finiteuses]]；"可入栏物＋MakePlacer 预览＋deployable"三件套的通用流程归 [[reference/prefabs/farm-plow#部署三件套共享规则主章节|耕地机页的部署三件套主章节]]，本页只写这两个宿主多出来的东西。
- 重要副作用：触发一次只打**被选中的那一个目标**（由 `mine` 的 default 筛选给出），不是范围爆炸；扣次发生在同一次回调里，最后一次触发会立即进入耗尽清理，`onfinished_*` 先 `RemoveComponent("mine")`，`minesprung` 标签随组件移除，之后的右键复位候选和动作都不成立。两版残骸时序不同：**普通版播 `used` 后留 3 秒**，**Maxwell 版先停在 trap 帧 1.25 秒（无 used 表现）再播 `used` 并留 3 秒，合计约 4.25 秒**。[伤害](../../../raw/current/scripts/prefabs/trap_teeth.lua#L37-L46) [普通残骸](../../../raw/current/scripts/prefabs/trap_teeth.lua#L14-L22) [Maxwell 残骸](../../../raw/current/scripts/prefabs/trap_teeth.lua#L24-L35)
- 修改边界：本页不重写 `mine` 的搜索/睡眠/存读细节，也不展开 `bramblefx` 一类外挂伤害源；Maxwell 版的世界布点只写到"哪个房间摆多少"。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_teeth` | `MakeTeethTrapNormal` → `common_fn("trap_teeth", "trap_teeth", true)`：实体／物理／`SetDeploySmartRadius`／小地图／bank=build `trap_teeth` → 标签 `trap` → `MakeInventoryFloatable(nil, nil, nil, nil, nil, {bank,anim="inactive"})` → `SetPristine` → 主模拟：`inspectable`／`inventoryitem`（`SetOnDroppedFn(OnDropped)`）／`mine`／`finiteuses`／`deployable`／`hauntable` → 末尾 `mine:Reset()` 直接布防 | 10 次、伤害 60、半径 1.5、`SetAlignment("player")`。[普通工厂](../../../raw/current/scripts/prefabs/trap_teeth.lua#L178-L190) [公共配置](../../../raw/current/scripts/prefabs/trap_teeth.lua#L155-L173) |
| `trap_teeth_maxwell` | `MakeTeethTrapMaxwell` → `common_fn("trap_teeth_maxwell", "trap_teeth_maxwell")`（第三参省略 → **不挂** `inventoryitem`、不做漂浮 swap）→ 主模拟覆盖：`SetMaxUses(1)`／`SetOnFinished(onfinished_maxwell)`／`SetAlignment("nobody")`／`SetOnResetFn(OnResetMax)` → `Reset()` | `assets_maxwell` 含 `MINIMAP_IMAGE trap_teeth`（两版共用同名图标）；`common_fn` 仍挂了 `deployable`／`hauntable`，但无 `inventoryitem`，玩家没有部署入口。`OnResetMax` 只播 `idle`，不走普通版的 `reset` 动画。**残骸时序与普通版不同**：`onfinished_maxwell` 只卸 `mine`、关物理并排 `DoTaskInTime(1.25, onused_maxwell)`，这 1.25 秒仍停在 `trap` 帧且没有 `used` 表现；`onused_maxwell` 才播 `used`＋音效并排 3 秒删除 ⇒ 约 4.25 秒；普通版是直接播 `used` 并 3 秒删除。[Maxwell 工厂](../../../raw/current/scripts/prefabs/trap_teeth.lua#L192-L208) [Maxwell 复位](../../../raw/current/scripts/prefabs/trap_teeth.lua#L62-L70) [Maxwell 残骸](../../../raw/current/scripts/prefabs/trap_teeth.lua#L24-L35) [资产](../../../raw/current/scripts/prefabs/trap_teeth.lua#L8-L12) |
| `trap_teeth_placer` | `MakePlacer("trap_teeth_placer", "trap_teeth", "trap_teeth", "idle")` | 只服务普通版的放置预览，自身不是可放置物。[注册](../../../raw/current/scripts/prefabs/trap_teeth.lua#L211) |

- **名称核验**：`STRINGS.NAMES.TRAP_TEETH`＝**犬牙陷阱**、`STRINGS.NAMES.TRAP_TEETH_MAXWELL`＝**麦斯威尔的犬牙陷阱**，都是简中实显名（无 `SetPrefabNameOverride`）。[犬牙键](../../../raw/current/scripts/languages/chinese_s.po#L353354-L353357) [Maxwell 键](../../../raw/current/scripts/languages/chinese_s.po#L353359-L353362)
- **皮肤**：`trap_teeth_rose`（玫瑰尖刺陷阱）、`trap_teeth_tiger`（虎牙陷阱）的 `base_prefab` 均为普通 `trap_teeth`。制作把所选皮肤交给配方产物，初始化经 `trap_teeth_init_fn` 应用各自 build，有库存组件时也改图标。部署复用原陷阱，重设 `mine` 并移位。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13347-L13366) · [宿主列表](../../../raw/current/scripts/prefabskins.lua#L2023-L2027) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L411505-L411512) · [配方](../../../raw/current/scripts/recipes.lua#L510) · [制作产物](../../../raw/current/scripts/components/builder.lua#L723-L727) · [初始化](../../../raw/current/scripts/prefabskin.lua#L1660-L1661) · [通用皮肤钩子](../../../raw/current/scripts/prefabskin.lua#L106-L134) · [部署](../../../raw/current/scripts/prefabs/trap_teeth.lua#L94-L98)
- **两版都挂 `deployable`**，但只有普通版带 `inventoryitem`：Maxwell 版既不能入栏也没有放置物品的入口，其 `deployable` 实际不会被玩家走到。[公共段](../../../raw/current/scripts/prefabs/trap_teeth.lua#L168-L170) [可选段](../../../raw/current/scripts/prefabs/trap_teeth.lua#L150-L153)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`mine` | `SetRadius(1.5)`／`SetAlignment("player"｜"nobody")`／`SetOnExplodeFn`／`SetOnResetFn`／`SetOnSprungFn`／`SetOnDeactivateFn`；未调 `SetReusable(false)`，故无 `mine_not_reusable` 标签 | 主模拟；构造尾 `Reset()` | [[reference/components/mine]]；[配置](../../../raw/current/scripts/prefabs/trap_teeth.lua#L155-L161) |
| 组件：`finiteuses` | 普通版 10、Maxwell 版 1；`OnExplode` 里 `Use(1)` | 主模拟 | [[reference/components/finiteuses]]；[普通](../../../raw/current/scripts/prefabs/trap_teeth.lua#L163-L166) [Maxwell](../../../raw/current/scripts/prefabs/trap_teeth.lua#L199-L201) |
| 组件：`deployable` | `ondeploy = ondeploy`（`mine:Reset()`＋`Physics:Teleport`）、`SetDeploySpacing(DEPLOYSPACING.LESS)`；另有 `SetDeploySmartRadius(DEPLOYSPACING_RADIUS[LESS]/2 = 0.375)` | 主模拟；普通版可用 | [[reference/components/deployable]]；[ondeploy](../../../raw/current/scripts/prefabs/trap_teeth.lua#L94-L98) [智能半径](../../../raw/current/scripts/prefabs/trap_teeth.lua#L125) |
| 组件：`inventoryitem` | 只普通版有；`SetOnDroppedFn(OnDropped)` 让"丢出"立刻 `mine:Deactivate()`——落地先失效，必须走部署动作才布防 | 主模拟 | [[reference/components/inventoryitem]]；[挂载](../../../raw/current/scripts/prefabs/trap_teeth.lua#L150-L153) |
| 组件：`hauntable` | 自定义 `OnHaunt`：未布防→弹飞；未触发→返回 false；已触发→按 `HAUNT_CHANCE_OFTEN` 复位 | 主模拟 | [[reference/components/hauntable]]；[OnHaunt](../../../raw/current/scripts/prefabs/trap_teeth.lua#L100-L113) |
| API／数据：`TUNING.TRAP_TEETH_*` | 次数 10／伤害 60／半径 1.5 | 编译期常量 | [tuning](../../../raw/current/scripts/tuning.lua#L2025-L2027) |
| API／动作：`RESETMINE` | 触发后带 `minesprung` 标签 → 右键出 `RESETMINE`；带 `trap` 标签但**不挂 `trap` 组件**，故 `CHECKTRAP` 候选不会被收集（详见下文边界） | 客户端候选；分派按组件名进行 | [[reference/components/mine]]；[mine 候选](../../../raw/current/scripts/componentactions.lua#L627-L631) [执行](../../../raw/current/scripts/actions.lua#L3089-L3094) [trap 候选要求](../../../raw/current/scripts/componentactions.lua#L899-L903) |
| 关联 Prefab：`trap_teeth_maxwell` | 世界布景专用（不进 `prefablist`，由 `prefabs/forest.lua` 的依赖表加载） | 仅世界生成 | [依赖表](../../../raw/current/scripts/prefabs/forest.lua#L274) |
| 关联 Prefab：bramble-trap | 同族 mine 地雷：finiteuses 10 次＋原地 bramblefx_trap 穿刺环，无锤拆 | —| [[reference/prefabs/bramble-trap]] |
| 资源：`anim/trap_teeth.zip`／`anim/trap_teeth_maxwell.zip` | 两版各自动画包；两版 `SetIcon("trap_teeth.png")` 同名，但资产表显式 `MINIMAP_IMAGE trap_teeth` 的是 Maxwell 版 `assets_maxwell`，普通版 `assets` 无此条 | 原版资源 | [资产](../../../raw/current/scripts/prefabs/trap_teeth.lua#L3-L12) [图标](../../../raw/current/scripts/prefabs/trap_teeth.lua#L127) |
| 关联 Prefab：beemine／bramble-trap | 同族 mine 地雷：蜜蜂地雷触发生成蜂群、荆棘陷阱生成穿刺环；本页普通版与荆棘陷阱都是 10 次、3 秒残骸；触发结算不同：本页直接 60 点单体伤害，荆棘陷阱 11 帧后生成穿刺环；本页另有 Maxwell 版 1 次、约 4.25 秒 | 主模拟 | [[reference/prefabs/beemine]]、[[reference/prefabs/bramble-trap]] |

## 关键流程：一次触发到残骸

```text
布防  部署动作 → deployable:Deploy → ondeploy: mine:Reset() + 传送到落点
      （丢在地上不会布防：inventoryitem 的 ondrop 回调先调 mine:Deactivate()）
检测  mine 每 1~2 秒（首次延迟 0.9~1.0 秒）MineTest：
      FindEntity(1.5, 默认 test = 存活 ∧ combat:CanBeAttacked,
                 must={_combat}, oneof={monster,character,animal},
                 cant={notraptrigger,flying,ghost,playerghost,spawnprotection}
                      + alignment 标签；alignment=="player" 时另加 possessedbody)
触发  mine:Explode(target) → OnExplode:
      播 "trap" 动画 → 有 target 则播 trap_teeth_trigger 并
      target.components.combat:GetAttacked(inst, 60) → finiteuses:Use(1)
耗尽  普通版 第 10 次 Use 后 current=0 → onfinished_normal：
        RemoveComponent inventoryitem/mine → persists=false → 物理关 →
        播 "used" → 播 destroy_wood → 3 秒后 Remove（合计 3 秒）
      Maxwell 版 第 1 次 Use 后 → onfinished_maxwell：
        RemoveComponent mine → persists=false → 物理关 →
        等 1.25 秒（此间仍停在 trap 帧、无 used）→ onused_maxwell：
        播 "used" → 播 destroy_wood → 3 秒后 Remove（合计约 4.25 秒）
复位  未耗尽时：右键 RESETMINE / 作祟命中 / 普通版重新部署 → mine:Reset()
      普通版 OnReset 播 reset→idle；Maxwell 版 OnResetMax 直接播 idle
      触发耗尽后 mine 已被卸载：右键候选失效，作祟只走组件缺失的 Launch 分支，均不再复位；复位不补耐久
```

- 伤害归属是**陷阱实体本身**（`GetAttacked(inst, …)` 把陷阱当攻击者），命中只发生一次；`mine` 不提供 AOE。[伤害](../../../raw/current/scripts/prefabs/trap_teeth.lua#L37-L46) [单目标搜索](../../../raw/current/scripts/components/mine.lua#L11-L32)
- 残骸期间陷阱已无 `mine`（普通版还没有 `inventoryitem`），不可拾取也不可复位；`persists = false` 表示这段残骸期内存档不会保留它——普通版窗口 3 秒，Maxwell 版约 4.25 秒。[普通耗尽](../../../raw/current/scripts/prefabs/trap_teeth.lua#L14-L22) [Maxwell 耗尽](../../../raw/current/scripts/prefabs/trap_teeth.lua#L24-L35)

## 世界生成（仅 Maxwell 版）

| 房间／任务 | 摆放 | 证据 |
|---|---|---|
| `Trapfield` | `distributepercent = .4`，`trap_teeth_maxwell = 1`（同级还有 `houndbone = 1`、`homesign = 2`） | [房间](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L150-L164) |
| `TrappedForest` | `distributepercent = 1.0`，`trap_teeth_maxwell = 1` 与 `evergreen_sparse = 1` | [房间](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L165-L179) |
| `MaxPuzzle2`（测试房间） | `distributeprefabs.trap_teeth_maxwell = 20` | [房间](../../../raw/current/scripts/map/rooms/test.lua#L24-L40) |
| 任务挂接 | `Trapfield` 被 `Trapped Befriend the pigs`（entrance_room）、`Mine Forest`（4 个）、`Battlefield`（entrance＋1）、`Trapped Forest hunters`（entrance）、沼泽任务（1~3 个）与沙盒 `One of everything` 引用；`MaxPuzzle2` 只有 `map/tasks/maxwell.lua` 的任务定义，当前 `map/tasksets` 未引用，见下条 | [任务](../../../raw/current/scripts/map/tasks/forest.lua#L183-L187)、[数量](../../../raw/current/scripts/map/tasks/forest.lua#L531-L537)、[沼泽任务](../../../raw/current/scripts/map/tasks/forest.lua#L670-L681)、[MaxPuzzle2 任务定义](../../../raw/current/scripts/map/tasks/maxwell.lua#L12-L22) |

- **`MaxPuzzle2` 分三层看，不能直接当实际生成入口。** ①测试房间：`map/rooms/test.lua#L24-L40` 的 `MaxPuzzle2` 摆 20 个 `trap_teeth_maxwell`；②任务定义：`map/tasks/maxwell.lua#L12-L22` 的 `AddTask("MaxPuzzle2")`，`map/tasks.lua#L127` 只是 `require("map/tasks/maxwell")` 加载定义；③实际可达：本快照 `map/tasksets` 全量检索 `MaxPuzzle2` 零命中，现有任务集不会选中它。因此不能把它写成冒险模式实际生成的入口；要证明可达，需补任务集或调试选择端的证据。[任务定义](../../../raw/current/scripts/map/tasks/maxwell.lua#L12-L22) [测试房间](../../../raw/current/scripts/map/rooms/test.lua#L24-L40) [任务集加载](../../../raw/current/scripts/map/tasksets.lua#L77-L80) [默认任务集](../../../raw/current/scripts/map/tasksets/forest.lua#L2-L23)
- **瓦片门禁只登记了普通版**：`map/terrain.lua` 的 `TERRAIN_FILTER` 里键名是 `trap_teeth`（禁止生成在 ROAD／WOODFLOOR／SCALE／CARPET／CHECKER，另全局追加 ARCHIVE／VAULT 系列），查表按 Prefab 名进行，因此摆的是 `trap_teeth_maxwell` 时取不到该条目。上述两房间的 `value` 分别是 `DIRT` 与 `FOREST`，本就不在禁止表内。[过滤表](../../../raw/current/scripts/map/terrain.lua#L91) [查表键](../../../raw/current/scripts/components/map.lua#L613-L616) [全局追加](../../../raw/current/scripts/map/terrain.lua#L149-L154)

## 典型接入

### 把普通犬牙陷阱改成可复用的 5 次陷阱

- 前提与选择：只要改"总量＋当前量＋耗尽回调"，`mine` 的触发逻辑不动；普通版已有 `inventoryitem`，耗尽回调里若想保留实体就不能照抄原版 `RemoveComponent` 那套。
- 生效与撤销：只影响新生成／新读档实例；原版 `finiteuses:OnLoad` 会覆盖读档次数，旧存档按存档值恢复。停用后恢复原厂 10 次。
- 原版依据：`SetMaxUses`／`SetUses` 分两步，`SetOnFinished` 只存一个回调；耗尽清理由宿主自己写。[配置](../../../raw/current/scripts/prefabs/trap_teeth.lua#L163-L166) [清理](../../../raw/current/scripts/prefabs/trap_teeth.lua#L14-L22)

```lua
AddPrefabPostInit("trap_teeth", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local uses = inst.components.finiteuses
    if uses == nil then
        return
    end
    uses:SetMaxUses(5)
    uses:SetUses(5)
    uses:SetOnFinished(function(t)
        t:RemoveComponent("inventoryitem")
        t:RemoveComponent("mine")
        t.persists = false
        t.Physics:SetActive(false)
        t.AnimState:PushAnimation("used", false)
        t:DoTaskInTime(3, t.Remove)
    end)
end)
```

- 调整与验证：`5` 是总次数；示例照抄普通版"播 `used` 后 3 秒删除"的表现（Maxwell 版那套 1.25＋3 秒的时序不适用本例），去掉 `SoundEmitter` 调用以免资源缺失时报错；只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：犬牙陷阱是范围伤害。** `mine` 的默认搜索只 `FindEntity` 出**一个**目标再 `Explode`，伤害也只打这一个；想做成 AOE 要自己另写 `FindEntities` 循环。[搜索](../../../raw/current/scripts/components/mine.lua#L11-L32) [宿主伤害](../../../raw/current/scripts/prefabs/trap_teeth.lua#L37-L46)
- **误区：丢在地上就是布防。** 普通版的 `inventoryitem` 丢弃回调是 `mine:Deactivate()`，必须走部署动作才会 `Reset()` 生效；`DROP.strfn` 也确实把它算作 `deployable` 物品走了另一条文案分支。[丢弃](../../../raw/current/scripts/prefabs/trap_teeth.lua#L90-L92) [文案](../../../raw/current/scripts/actions.lua#L1193-L1198) [部署例外](../../../raw/current/scripts/actions.lua#L1608-L1627)
- **边界：Maxwell 版对齐值是 `nobody`，不是"对谁都触发"。** `mine` 的 `alignment` 是"要排除的标签"，全源码没有任何实体被打上 `nobody` 标签，所以该值等价于"除公共排除表外不额外排除任何一方"，玩家、怪物、动物都会触发；真正的过滤仍由 `_combat` 与 `monster/character/animal` 三选一保证。[过滤实现](../../../raw/current/scripts/components/mine.lua#L11-L27) [赋值](../../../raw/current/scripts/prefabs/trap_teeth.lua#L203)
- **边界：复位只在耗尽前有效，且不返还耐久。** `RESETMINE` 只调 `mine:Reset()`，`finiteuses` 的当前值不变；触发耗尽时 `onfinished_*` 已 `RemoveComponent("mine")`，`minesprung` 标签随之移除，右键候选与动作都拿不到组件，残骸只能等删除。[候选](../../../raw/current/scripts/componentactions.lua#L627-L631) [动作](../../../raw/current/scripts/actions.lua#L3089-L3094) [普通耗尽](../../../raw/current/scripts/prefabs/trap_teeth.lua#L14-L22) [Maxwell 耗尽](../../../raw/current/scripts/prefabs/trap_teeth.lua#L30-L35)
- **边界：`trap` 标签不等于走 `trap` 组件。** 组件动作按**组件名**分派（`COMPONENT_ACTIONS[actiontype]` 用 `actioncomponents` 里的名字查表），本宿主有 `trap` 标签但没有 `trap` 组件，所以 `trap` 那条 `CHECKTRAP` 候选根本不会收集；实际交互只有 `mine` 收集出的 `RESETMINE`。[分派](../../../raw/current/scripts/componentactions.lua#L3245-L3256) [trap 候选](../../../raw/current/scripts/componentactions.lua#L899-L903) [标签](../../../raw/current/scripts/prefabs/trap_teeth.lua#L135)
- **边界：两版都不提供战利品。** 工厂没有 `lootdropper`，锤子也不作用于它（无 `workable`）；拆不掉、砸不出材料，只能等耐久耗尽。[组件清单](../../../raw/current/scripts/prefabs/trap_teeth.lua#L148-L173)

## 验证记录

- 整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对两条犬牙陷阱皮肤的注册、简中键、初始化及制作和部署入口。

- 源码审阅：2026-11-14，steam-buildid:26474873。完整读取 `prefabs/trap_teeth.lua`（212 行）、`components/mine.lua`（230 行）、`components/finiteuses.lua`（132 行）；按需读取 `components/deployable.lua` 的 `Deploy`／`CanDeploy`、`components/hauntable.lua` 回调设置段、`components/inventoryitem.lua` 丢弃段、`components/combat.lua` 的 `CanBeAttacked` 委派、`map/rooms/forest/blockers.lua`、`map/rooms/test.lua`、`map/terrain.lua`（过滤表与全局追加）、`components/map.lua` 过滤查表、`map/tasks/forest.lua` 与 `map/tasks/maxwell.lua` 任务、`map/tasksets.lua`／`map/tasksets/forest.lua` 的任务集加载与默认列表、`prefabs/forest.lua` 依赖表、`recipes.lua#L510`、`actions.lua` 的 `RESETMINE`／`CHECKTRAP`／`DROP.strfn`／`DEPLOY.fn`、`componentactions.lua#L618-L622`、`tuning.lua#L2015-L2017`、`screens/redux/scrapbookdata.lua#L1537`、`prefabskins.lua` 皮肤表、`languages/chinese_s.po` 名称键。
- 注册名与配方口径：与 [[reference/prefabs/houndstooth|犬牙（houndstooth）]] 页"尖牙陷阱 `trap_teeth`＝木头 1＋绳索 1＋犬牙 1，`TECH.SCIENCE_TWO`"一致（[配方](../../../raw/current/scripts/recipes.lua#L510)）；`trap_teeth_maxwell` 无任何配方条目（`recipes.lua` 全文检索仅命中 `trap_teeth`），只能世界生成。
- 入口反查：`raw/current/scripts` 全量检索 `trap_teeth`——注册在本文件；其余命中为 `prefablist.lua`（只有 `trap_teeth`）、`prefabs/forest.lua`（`trap_teeth_maxwell` 依赖）、`map/terrain.lua`、两个房间、`recipes.lua`、`recipes_filter.lua`、`scrapbook_prefabs.lua`／`scrapbookdata.lua`、`prefabskins.lua`／`prefabskin.lua`／`skinprefabs.lua`／`skin_strings.lua`／`skins_defs_data.lua`／`skin_assets.lua`、`misc_items.lua` 的竞技者箱展示位。未发现 `SpawnPrefab("trap_teeth")` 字面调用；`trap_teeth_maxwell` 只作为房间 `distributeprefabs` 键与依赖出现，无循环工厂拼名。
- 未覆盖：`mine` 的睡眠降频与存读全分支（归组件页）、`trap_teeth_maxwell` 在各房间里 actual 落点与分布密度、皮肤动画观感。
- 是否运行游戏：未运行；以上均为 `26474873` 快照的源码静态审阅，行为未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件主章节：[[reference/components/mine]]、[[reference/components/finiteuses]]、[[reference/components/deployable]]、[[reference/components/hauntable]]、[[reference/components/inventoryitem]]
- 同批部署三件套：[[reference/prefabs/farm-plow#部署三件套共享规则主章节|耕地机页的部署三件套主章节]]
- 材料与同族：[[reference/prefabs/houndstooth|犬牙（houndstooth）]]（配方材料）、[[reference/prefabs/starfish-trap|海星陷阱]]（同为 `mine` 宿主但不可复用）
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
