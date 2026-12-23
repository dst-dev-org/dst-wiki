---
title: "荆棘陷阱（trap_bramble）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "沃姆伍德专属的可部署地雷：mine 组件按玩家阵营搜索、触发后播 trap 动画；只有陷阱实体在 11 帧后仍存在时才在触发点生成 bramblefx_trap 穿刺环结算 40 点伤害，自身不直接扣血；同时挂 finiteuses（10 次）在每次触发时扣 1，耗尽后只卸组件并另排 3 秒残骸自删；部署走 deployable，无锤拆路径。"
aliases: ["trap_bramble", "trap_bramble_placer", "荆棘陷阱", "沃姆伍德陷阱", "荆棘地雷"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_bramble.lua", "prefabs/bramblefx.lua", "prefabs/wormwood.lua", "prefabs/skilltree_wormwood.lua", "entityscript.lua", "components/mine.lua", "components/finiteuses.lua", "components/deployable.lua", "components/inventoryitem.lua", "components/hauntable.lua", "recipes.lua", "actions.lua", "componentactions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 荆棘陷阱（trap_bramble）

## 快速判断

- 职责与适用：`trap_bramble` 是**沃姆伍德专属**的可部署地雷（配方 `builder_tag = "plantkin"`）。触发由 `mine` 组件负责（半径 `TUNING.TRAP_BRAMBLE_RADIUS`＝2.5、对齐 `player`），但**伤害不由本实体结算**——陷阱实体仍在时，它在 11 帧后于触发点生成 FX 实体 `bramblefx_trap`，由那个穿刺环按 `TUNING.TRAP_BRAMBLE_DAMAGE`＝40 打伤害。[工厂](../../../raw/current/scripts/prefabs/trap_bramble.lua#L101-L159) [数值](../../../raw/current/scripts/tuning.lua#L4585-L4587) [配方](../../../raw/current/scripts/recipes.lua#L340)
- 优先使用：搜索半径／对齐／复位语义改 [[reference/components/mine]]；耐久与耗尽回调改 [[reference/components/finiteuses]]；穿刺环的扩环、结算与免疫链归 [[reference/prefabs/bramblefx_armor|荆棘尖刺与陷阱穿刺（bramblefx）]]；"可入栏物＋MakePlacer 预览＋deployable"三件套的通用流程归 [[reference/prefabs/farm-plow#部署三件套共享规则主章节|耕地机页的部署三件套主章节]]。
- 重要副作用：`last_reset` 在 `OnReset` 时写入（**每一次 Reset 都写，含首次布防**；`OnExplode` 不写，见下条边界）；沃姆伍德的 `wormwood_blooming_trapbramble` 技能在盛开期用"当前时间 − `last_reset` > 3 秒"的冷却帮附近已触发的荆棘陷阱自动 `Reset`。[记录](../../../raw/current/scripts/prefabs/trap_bramble.lua#L41-L42) [自动复位](../../../raw/current/scripts/prefabs/wormwood.lua#L317-L347) [冷却常量](../../../raw/current/scripts/tuning.lua#L7882)
- 修改边界：本页不重写 `mine` 的搜索／睡眠／存读，也不展开 `bramblefx_trap` 的扩环帧序与免疫细节。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_bramble` | `fn()`：实体／`MakeInventoryPhysics`／`SetDeploySmartRadius(DEPLOYSPACING_RADIUS[LESS]/2)`／小地图 `trap_bramble.png`／bank=build `trap_bramble`、播 `idle` → `scrapbook_damage = TUNING.TRAP_BRAMBLE_DAMAGE` → 标签 `trap`＋`trap_bramble` → `MakeInventoryFloatable("small", nil, {1.2,0.8,1.2})` → `SetPristine` → 主模拟：`inspectable`／`inventoryitem`（`SetOnDroppedFn(OnDropped)`）／`mine`／`finiteuses`（10 次）／`deployable`／`hauntable` → `mine:Reset()` | 唯一注册；`prefabs` 依赖表只有 `bramblefx_trap`。[工厂](../../../raw/current/scripts/prefabs/trap_bramble.lua#L101-L159) [依赖](../../../raw/current/scripts/prefabs/trap_bramble.lua#L9-L12) |
| `trap_bramble_placer` | `MakePlacer("trap_bramble_placer", "trap_bramble", "trap_bramble", "idle")` | 放置预览，仅客户端。[注册](../../../raw/current/scripts/prefabs/trap_bramble.lua#L162) |

- **名称核验**：`STRINGS.NAMES.TRAP_BRAMBLE`（msgid "Bramble Trap"）＝**荆棘陷阱**，简中实显名；工厂无 `SetPrefabNameOverride`。[po 键](../../../raw/current/scripts/languages/chinese_s.po#L353339-L353342)
- **无皮肤、无世界生成**：`prefabskins.lua` 的皮肤表里没有 `trap_bramble` 条目；`raw/current/scripts/map` 全量检索 `trap_bramble` 零命中，即不存在房间／布局摆放。获取途径只有配方（见下）。
- **两个标签分工**：`trap` 参与部署动作文案的 `TURRET` 分支（带 `deployable` 时 `DROP.strfn` 不生效，见下条限制）；`trap_bramble` 是沃姆伍德技能 AOE 的筛选键。[标签](../../../raw/current/scripts/prefabs/trap_bramble.lua#L121-L122) [部署文案](../../../raw/current/scripts/actions.lua#L1644-L1661) [技能筛选表](../../../raw/current/scripts/prefabs/wormwood.lua#L317)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`mine` | `SetRadius(2.5)`／`SetAlignment("player")`／`SetOnExplodeFn`／`SetOnResetFn`／`SetOnSprungFn`／`SetOnDeactivateFn`；未调 `SetReusable(false)`，故保留右键复位 | 主模拟；构造尾 `Reset()` | [[reference/components/mine]]；[配置](../../../raw/current/scripts/prefabs/trap_bramble.lua#L136-L142) |
| 组件：`finiteuses` | 10 次，`OnExplode` 里 `Use(1)`；耗尽走 `onfinished_normal`（卸 inventoryitem／mine → 播 used → 3 秒 Remove） | 主模拟；无 Gorge 分支 | [[reference/components/finiteuses]]；[配置](../../../raw/current/scripts/prefabs/trap_bramble.lua#L144-L147) [耗尽](../../../raw/current/scripts/prefabs/trap_bramble.lua#L14-L22) |
| 组件：`deployable` | `ondeploy = ondeploy`（`mine:Reset()`＋`Physics:Teleport`）、`SetDeploySpacing(DEPLOYSPACING.LESS)` | 主模拟 | [[reference/components/deployable]]；[ondeploy](../../../raw/current/scripts/prefabs/trap_bramble.lua#L80-L84) [配置](../../../raw/current/scripts/prefabs/trap_bramble.lua#L149-L151) |
| 组件：`inventoryitem` | `SetOnDroppedFn(OnDropped)` → 丢出即 `mine:Deactivate()`（落地先失效，部署才生效） | 主模拟 | [[reference/components/inventoryitem]]；[挂载](../../../raw/current/scripts/prefabs/trap_bramble.lua#L134) |
| 组件：`hauntable` | `OnHaunt`：未布防→弹飞；未触发→false；已触发→按 `HAUNT_CHANCE_OFTEN` 复位 | 主模拟 | [[reference/components/hauntable]]；[OnHaunt](../../../raw/current/scripts/prefabs/trap_bramble.lua#L86-L99) |
| API／数据：`DoThorns(inst, pos)` | 生成 `bramblefx_trap`、定位、`canhitplayers = TheNet:GetPVPEnabled()`；**其它一概不设**（不调 `SetFXOwner`） | 主模拟 | [[reference/prefabs/bramblefx_armor|bramblefx 三注册]]；[生成点](../../../raw/current/scripts/prefabs/trap_bramble.lua#L24-L28) |
| API／数据：`last_reset` | `OnReset` 里写 `GetTime()`，供沃姆伍德技能做 3 秒冷却判定 | 主模拟 | [写入](../../../raw/current/scripts/prefabs/trap_bramble.lua#L41-L42) [读取](../../../raw/current/scripts/prefabs/wormwood.lua#L342-L346) |
| 关联 Prefab：`bramblefx_trap` | 真正结算 40 点伤害的穿刺环（`_combat` 筛选、扩环到 3.0、每目标一次）；由陷阱的 11 帧任务在快照点生成，任务挂在陷阱实例上 | 主模拟；`persists = false` 自删 | [注册](../../../raw/current/scripts/prefabs/bramblefx.lua#L125) |
| API／动作：`RESETMINE` | 触发后带 `minesprung` 且无 `mine_not_reusable` → 右键可复位，扣过的耐久不返还 | 客户端候选 | [[reference/components/mine]]；[候选](../../../raw/current/scripts/componentactions.lua#L627-L631) [执行](../../../raw/current/scripts/actions.lua#L3089-L3094) |
| 资源：`anim/trap_bramble.zip`、`MINIMAP_IMAGE trap_bramble` | 本体动画与小地图图；音效借 `trap_teeth_reset` 与沃姆伍德专属 `bramble_trap/*` | 原版资源 | [资产](../../../raw/current/scripts/prefabs/trap_bramble.lua#L3-L7) [音效](../../../raw/current/scripts/prefabs/trap_bramble.lua#L32) |

## 关键流程

```text
布防  部署动作 → deployable:ondeploy → mine:Reset() + 传送
      Reset 内会写 last_reset = GetTime()（无论手动、自动还是首次布防）
      （丢地上不布防：inventoryitem 的 ondrop 回调先 mine:Deactivate()）
检测  mine 每 1~2 秒 MineTest：FindEntity(半径 2.5,
      must={_combat}, oneof={monster,character,animal},
      默认 test=存活 ∧ combat:CanBeAttacked,
      cant={notraptrigger,flying,ghost,playerghost,spawnprotection}
           + alignment 标签（player 时另排 player 与 possessedbody）
      → 命中即 Explode(target)
触发  OnExplode(target 被忽略)：播 trap 动画 + bramble_trap/trigger 音效
      → 以触发当刻 inst:GetPosition() 为快照，排 11 帧任务 DoThorns（挂在陷阱实例上）
      → finiteuses:Use(1)
穿刺  DoThorns：仅当陷阱实例仍存在、任务未被取消 → SpawnPrefab("bramblefx_trap")
      → 定位到快照点 → canhitplayers = TheNet:GetPVPEnabled()
      → FX 自己扩环到 3.0，最终距离加目标物理半径，每目标结算一次 40 点、播完自删
复位  右键 RESETMINE / 作祟 / 沃姆伍德盛开技能 → mine:Reset()
      → last_reset 刷新；耐久不返还
耗尽  第 10 次 Use → onfinished_normal：卸组件 → persists=false →
      物理关 → 播 used + destroy_wood → 3 秒后 Remove（不产生掉落）
```

- **伤害判定点与陷阱位置解耦，但任务随陷阱实例取消**：`DoThorns` 收到的是**触发当刻**的位置快照（`inst:GetPosition()` 在 `DoTaskInTime` 调用时求值），11 帧内把陷阱传送走，穿刺环仍在原处生成；但如果在 11 帧内 `Remove()` 陷阱，`EntityScript:Remove` 的 `CancelAllPendingTasks` 会取消这个 `DoTaskInTime`，穿刺环不会生成。原版末次耗尽只卸 `inventoryitem`／`mine`、关物理并另排 3 秒删除，实体仍在 11 帧，所以最后一击的穿刺环照常生成。[延迟生成](../../../raw/current/scripts/prefabs/trap_bramble.lua#L24-L39) [任务取消](../../../raw/current/scripts/entityscript.lua#L1502-L1508) [任务登记](../../../raw/current/scripts/entityscript.lua#L1555-L1562) [Remove](../../../raw/current/scripts/entityscript.lua#L1747-L1754) [耗尽](../../../raw/current/scripts/prefabs/trap_bramble.lua#L14-L22)
- **`OnExplode` 的参数被注释掉**：函数签名是 `OnExplode(inst)`，不使用 `mine` 传进来的 target，因此"谁踩响"不影响穿刺环的位置与筛选。[签名](../../../raw/current/scripts/prefabs/trap_bramble.lua#L30)

## 典型接入

### 让穿刺环跟随沃姆伍德的技能自动复位

- 前提与选择：原版自动复位挂在**玩家侧**（`prefabs/wormwood.lua` 的 `DoAOEeffect`），按实体标签搜附近陷阱，而不是陷阱自己轮询；复刻时同样应尊重 `last_reset` 冷却，否则会每秒重置一次。
- 生效与撤销：只在沃姆伍德盛开且技能 `wormwood_blooming_trapbramble` 激活时生效；`Reset` 不返还耐久，因此该技能延长的是"可用次数用尽前的复用次数"，不是无限续航。
- 原版依据：筛选表 `AOE_EFFECTS_ONEOF_TAGS = { "tendable_farmplant", "trap_bramble" }`、冷却 `TUNING.WORMWOOD_TRAP_BRAMBLE_AUTO_RESET_COOLDOWN`＝3 秒，条件含 `v:HasTag("minesprung")`。[AOE 循环](../../../raw/current/scripts/prefabs/wormwood.lua#L317-L347) [常量](../../../raw/current/scripts/tuning.lua#L7882)

```lua
local function ResetNearbyBrambleTraps(inst)
    local x, y, z = inst.Transform:GetWorldPosition()
    local ents = TheSim:FindEntities(x, y, z, 8, nil, { "INLIMBO", "FX" }, { "trap_bramble" })
    for _, v in ipairs(ents) do
        if v.components.mine ~= nil and v:HasTag("minesprung")
            and (v.last_reset == nil
                or v.last_reset + TUNING.WORMWOOD_TRAP_BRAMBLE_AUTO_RESET_COOLDOWN < GetTime()) then
            v.components.mine:Reset()
        end
    end
end
```

- 调整与验证：`8` 是搜索半径（原版用 `TUNING.WORMWOOD_BLOOM_FARM_PLANT_INTERACT_RANGE` 乘技能倍率）；`last_reset` 由陷阱自己的 `OnReset` 维护。示例只做语法检查，未在游戏内执行。

## 获取途径

| 途径 | 内容 | 证据 |
|---|---|---|
| 合成 | `livinglog` 1＋`stinger` 1，`TECH.NONE`，`builder_tag = "plantkin"`——只有沃姆伍德能做 | [配方](../../../raw/current/scripts/recipes.lua#L340) |
| 世界生成 | 无：`raw/current/scripts/map` 全量检索 `trap_bramble` 零命中，既无房间 `distributeprefabs` 也无 `static_layouts` 摆放 | 见"验证记录"的检索范围 |

- 配方入口之外没有第二条获取路径；`recipes_filter.lua` 的两处 `trap_bramble` 只控制制作菜单分类，不产生实体。

## 常见陷阱与限制

- **误区：荆棘陷阱自己打伤害。** `OnExplode` 里没有任何 `GetAttacked`；40 点伤害由 `bramblefx_trap` 这个独立 FX 实体按 `_combat` 筛选结算，攻击者记在 FX 自身名下。[OnExplode](../../../raw/current/scripts/prefabs/trap_bramble.lua#L30-L39) [FX 注册](../../../raw/current/scripts/prefabs/bramblefx.lua#L125) [伤害归属](../../../raw/current/scripts/prefabs/bramblefx.lua#L38-L54)
- **误区：荆棘陷阱能锤拆回收。** 工厂没有 `workable`，也没有 `lootdropper`——它不能被锤子敲，也没有任何掉落；唯一终结方式是耐久耗尽后自删。[组件清单](../../../raw/current/scripts/prefabs/trap_bramble.lua#L132-L154)
- **边界：丢在地上不是布防。** `inventoryitem` 的丢弃回调是 `mine:Deactivate()`，必须走部署动作（`deployable:ondeploy`）才会 `Reset()` 生效。[丢弃](../../../raw/current/scripts/prefabs/trap_bramble.lua#L76-L78) [部署](../../../raw/current/scripts/prefabs/trap_bramble.lua#L80-L84)
- **边界：`last_reset` 在每次 Reset 都刷新，包括首次布防。** 所以刚落地的陷阱在 3 秒内不会被沃姆伍德技能再次"重置"——该值既是技能冷却基准，也不是"上次触发时间"。[写入点](../../../raw/current/scripts/prefabs/trap_bramble.lua#L41-L42) [技能条件](../../../raw/current/scripts/prefabs/wormwood.lua#L342-L346)
- **边界：重置不返还耐久。** `RESETMINE` 与技能自动复位都只调 `mine:Reset()`；`finiteuses` 的当前值不变，10 次用完后一律进入残骸并自删。[动作](../../../raw/current/scripts/actions.lua#L3089-L3094) [耗尽](../../../raw/current/scripts/prefabs/trap_bramble.lua#L14-L22)
- **边界：PVP 只影响穿刺环，不影响 `mine` 触发，也不是简单的"非 PVP 不打玩家侧"。** `DoThorns` 用 `TheNet:GetPVPEnabled()` 覆写 FX 的 `canhitplayers`；非 PVP 时 FX 排除表额外含 `player`／`companion`，并对玩家 leader 的跟随者做例外——跟随者若正在攻击玩家（`combat.target` 带 `player` 标签）仍会被刺。PVP 时 FX 不额外排 `player`／`companion`，玩家和随从都可被命中。`mine` 的触发筛选始终排 `player` 与 `possessedbody`（alignment=`player`），并另要求 `_combat`、`monster/character/animal` 三选一、存活且 `combat:CanBeAttacked`；FX 侧也要求 `_combat`、`combat:CanBeAttacked` 并跳过装备 `bramble_resistant` 的目标。[覆写](../../../raw/current/scripts/prefabs/trap_bramble.lua#L24-L28) [FX 排除表](../../../raw/current/scripts/prefabs/bramblefx.lua#L7-L10) [跟随者例外](../../../raw/current/scripts/prefabs/bramblefx.lua#L38-L53) [触发筛选](../../../raw/current/scripts/components/mine.lua#L1-L32)

## 验证记录

- 源码审阅：2026-11-14，steam-buildid:26474873。完整读取 `prefabs/trap_bramble.lua`（162 行）、`components/mine.lua`（230 行）、`components/finiteuses.lua`（132 行）；按需读取 `entityscript.lua` 的 `CancelAllPendingTasks`／`Remove`、`prefabs/bramblefx.lua` 的 `MakeFX`／`OnUpdateThorns`／`SetFXOwner`、`prefabs/wormwood.lua` 的 `DoAOEeffect` 段、`prefabs/skilltree_wormwood.lua` 的技能节点、`components/deployable.lua` 的 `Deploy`、`components/inventoryitem.lua` 丢弃事件、`components/hauntable.lua` 回调段、`recipes.lua#L340`、`recipes_filter.lua` 两处、`actions.lua` 的 `RESETMINE`／`DROP.strfn`／`DEPLOY.strfn`、`componentactions.lua#L618-L622`、`tuning.lua` 的 `TRAP_BRAMBLE_*` 与 `WORMWOOD_TRAP_BRAMBLE_AUTO_RESET_COOLDOWN`、`languages/chinese_s.po` 名称键。
- 入口反查：`raw/current/scripts` 全量检索 `trap_bramble`——注册在本文件（`#L161`、`#L162`）；其余命中为 `prefablist.lua`、`recipes.lua#L340`、`recipes_filter.lua#L297`／`#L1050`、`scrapbook_prefabs.lua`、`scrapbookdata.lua#L1534`、`skins_defs_data.lua`（图鉴键）、`prefabs/wormwood.lua#L317`（技能筛选标签）与 `prefabs/bramblefx.lua#L125` 的伤害注释。`map` 目录零命中，确认无世界生成摆放、无动态拼名工厂。
- 名称核验：`STRINGS.NAMES.TRAP_BRAMBLE`（msgid "Bramble Trap"）＝荆棘陷阱，证据见"注册与构造"。
- 未覆盖：`bramblefx_trap` 的扩环帧序与平面伤害通道（归既有 bramblefx 页）、沃姆伍德技能树全貌与盛开条件、动画包观感。
- 是否运行游戏：未运行；以上均为 `26474873` 快照的源码静态审阅，行为未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件主章节：[[reference/components/mine]]、[[reference/components/finiteuses]]、[[reference/components/deployable]]、[[reference/components/inventoryitem]]、[[reference/components/hauntable]]
- 伤害归属：[[reference/prefabs/bramblefx_armor|荆棘尖刺与陷阱穿刺（bramblefx_trap 等 3 注册）]]
- 同批地雷：[[reference/prefabs/trap-teeth|犬牙陷阱]]、[[reference/prefabs/beemine|蜜蜂地雷]]
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
