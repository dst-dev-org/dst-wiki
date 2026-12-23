---
title: "珍珠的珍珠（hermit_pearl）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "隐士婆婆的谢礼珍珠：好感满级＋修好三级房后随礼袋赠送一次，可在蟹王宝石槽入槽（收礼路径固定第 5 槽、按六色各 +3 计数）。帝王蟹死亡态走到第 26 帧时，所有入槽完好珍珠换成一颗开裂珍珠 hermit_cracked_pearl；蟹王睡眠重置时原样抛回。交回开裂珍珠后，隐士蟹在自己的站内登记盐晶组合机建造配方。"
aliases: ["hermit_pearl", "hermit_cracked_pearl", "珍珠的珍珠", "开裂珍珠", "隐士珍珠", "寄居蟹珍珠"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermit_pearl.lua", "prefabs/hermitcrab.lua", "prefabs/crabking.lua", "stategraphs/SGcrabking.lua", "components/lootdropper.lua", "mainfunctions.lua", "debugcommands.lua", "strings.lua", "screens/redux/serverlistingscreen.lua", "components/retrofitforestmap_anr.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 珍珠的珍珠（hermit_pearl）

## 快速判断

- 职责与适用：`prefabs/hermit_pearl.lua` 注册完好的 `hermit_pearl`（隐士婆婆的谢礼，可入蟹王宝石槽）与开裂形态 `hermit_cracked_pearl`（蟹王死亡时由入槽珍珠开裂而来）。交回开裂珍珠后，隐士蟹在自己的站内登记盐晶组合机建造配方。适合查"不可毁重物 → 老板掉落物"转换链与"生成即点亮全局进度标签"的写法。[注册](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L64-L66)、[配方登记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331)
- 优先使用：查赠礼条件与交回奖励看[获取与回交链](#获取与回交链)；查入槽计点与开裂条件看[蟹王入槽与开裂](#蟹王入槽与开裂)；查全局标签看[世界进度标签](#世界进度标签)。
- 重要副作用：任一形态的珍珠实体在主模拟生成时即 `WORLDSTATETAGS.SetTagEnabled("CRABBY_HERMIT_HAPPY", true)`，点亮全局"隐士已送礼"进度位且本文件没有反向关闭；入槽蟹王时会摘掉 `irreplaceable` 标签。[SetTagEnabled](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L41)、[入槽摘标签](../../../raw/current/scripts/prefabs/crabking.lua#L261-L262)
- 修改边界：婆婆好感系统（friendlevels）与蟹王战斗本体只在本页转换链的判定处点到为止；珍珠无 perishable／burnable，不可堆叠，但本身会落地（持有者丢弃、蟹王抛出槽内宝石都是正常掉落路径，见[蟹王入槽与开裂](#蟹王入槽与开裂)）。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermit_pearl` | `fn` → `commonfn("idle", "hermit_pearl")`：公共端 Transform/AnimState/SoundEmitter＋MiniMapEntity、`MakeInventoryPhysics`、标签 `irreplaceable`＋`hermitpearl`、bank/build `hermit_pearl` 动画 `idle`、浮水 med、小地图图标 `hermit_pearl.png`（优先级 7）→ 主模拟 `inspectable`＋`inventoryitem`＋`tradable`＋`MakeHauntableLaunch` | 完好形态；另加 `gem` 标签（本体 fn 内）。[公共构造](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L6-L50)、[本体差异](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L52-L58) |
| `hermit_cracked_pearl` | `crackedfn` → `commonfn("cracked", nil)`：同一公共构造，动画换 `cracked`，不传小地图图标（无 MiniMapEntity） | 开裂形态；无 `gem` 标签、无小地图图标，其余组件与标签完全相同。[开裂构造](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L60-L62) |

两件都没有 `perishable`、`stackable`、`burnable`、`finiteuses`；`irreplaceable` 标签是"不可随意丢弃／销毁"的标记，分别在两个消费端被主动摘除（见下文）。

## 获取与回交链

- **赠送（hermit_pearl 的首次常规获得点）**：隐士婆婆发好友等级奖励时，若 `friendlevels.level >= 10` 且未送过（`inst.pearlgiven`）且 `FIX_HOUSE_3` 任务完成，则置 `pearlgiven = true` 并把 `SpawnPrefab("hermit_pearl")` 追加进本次奖励袋（`hermit_bundle`），同时播 `HERMITCRAB_GIVE_PEARL` 台词。入槽后可经蟹王睡眠重置重新取得完好件，读档恢复槽位则走临时实体重放（见[蟹王入槽与开裂](#蟹王入槽与开裂)）。[赠礼判定](../../../raw/current/scripts/prefabs/hermitcrab.lua#L832-L838)、[依赖声明](../../../raw/current/scripts/prefabs/hermitcrab.lua#L31)
- **持久化**：`pearlgiven`／`gotcrackedpearl` 都写进婆婆的存档并在读档恢复；`pearlgiven` 还会让婆婆商店学会 `winter_ornament_boss_pearl`（冬日盛宴 boss 挂饰，非本件）。[存档](../../../raw/current/scripts/prefabs/hermitcrab.lua#L404-L405)、[读档](../../../raw/current/scripts/prefabs/hermitcrab.lua#L446-L450)、[商店项](../../../raw/current/scripts/prefabs/hermitcrab.lua#L499-L500)
- **交回婆婆（hermit_cracked_pearl 的消费端）**：婆婆 `ShouldAcceptItem` 的**珍珠分支**只收 `hermit_cracked_pearl`（完好珍珠不在任何接受分支）；同一收礼函数还接收海鱼、花沙拉、雨天的伞、雪天的外套与有效地图卷等，别把"收礼"整体读成只认珍珠。`OnAcceptItem` 里置 `gotcrackedpearl = true`，用 `craftingstation:LearnItem("shellweaver", "shellweaver")` 将组合机建造配方登记到隐士蟹的制作站，摘掉物品的 `irreplaceable` 标签后 `Remove()`——开裂珍珠本身不返还。[收礼判定](../../../raw/current/scripts/prefabs/hermitcrab.lua#L178-L181)、[其余收礼分支](../../../raw/current/scripts/prefabs/hermitcrab.lua#L184-L214)、[回交结算](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331)

## 蟹王入槽与开裂

- **入槽规则**：给蟹王（`crabking`）上宝石时，`hermit_pearl` 无视空槽抽取、**走收礼路径固定进第 5 号槽**——`SocketItem` 不传 `socketnum` 时命中 `item.prefab == "hermit_pearl"` 分支直接取 5；显式传 `socketnum` 的调用不在此默认内。入槽即摘 `irreplaceable` 标签并移除物品本体。读档时 `OnLoadPostPass` 也会按存档的 prefab 名生成临时物品，并带着记录的槽号交给 `SocketItem`。临时物品走同一入槽移除流程，恢复的是槽位记录，不会返还物品。[固定槽位](../../../raw/current/scripts/prefabs/crabking.lua#L245-L257)、[收礼入口](../../../raw/current/scripts/prefabs/crabking.lua#L326-L332)、[读档按存档槽位](../../../raw/current/scripts/prefabs/crabking.lua#L611-L617)、[摘标签](../../../raw/current/scripts/prefabs/crabking.lua#L261-L262)
- **计点**：`UpdateGemCount` 对 `hermit_pearl` 按**六色各 +3、pearl 计数 +1** 结算（普通宝石只算自己一色），所以珍珠是"全色增益件"；装饰符号用 `DECOR_SYMBOL_LOOKUP` 的 `hermit_pearl`。冬日盛宴蟹王的 boss 挂饰按 `GetWintersFeastOrnaments` 的"pearled"判定：`gemcount.pearl > 0`、**或 `opal >= 3` 且婆婆已送礼（`hermit.pearlgiven`，经理瓶管理器取婆婆实体）**，两者任一成立该函数都返回 `winter_ornament_boss_crabkingpearl` 配置——但**实际发放**要等蟹王死亡掉落结算（`LootDropper:DropLoot`）且冬日盛宴活动开启（`IsSpecialEventActive(SPECIAL_EVENTS.WINTERS_FEAST)`），判定函数本身只产出配置、不生成实体。[计点](../../../raw/current/scripts/prefabs/crabking.lua#L1382-L1390)、[符号](../../../raw/current/scripts/prefabs/crabking.lua#L171)、[挂饰判定](../../../raw/current/scripts/prefabs/crabking.lua#L1499-L1508)、[发放门禁](../../../raw/current/scripts/components/lootdropper.lua#L447-L456)
- **开裂与重置是两条路径**：帝王蟹**死亡态实际走到第 26 帧**，且 `gemcount.pearl > 0` 时，`RemoveGem("hermit_pearl")` 移除所有完好珍珠记录，`AddGem("hermit_cracked_pearl")` 追加一颗开裂珍珠。该帧随后调用 `DropSocketedGems` 按处理后的槽记录抛出入槽物。**非 inert 睡眠重置**（`OnEntitySleep`）则直接 `DropSocketedGems`，按每条槽位记录的 `itemprefab` 原样 `SpawnPrefab` 并抛出——完好珍珠原样掉回地面，不换名。两种结果取决于战斗结局，不是同一时间轴的先后步骤。[死亡开裂](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L845-L876)、[睡眠重置](../../../raw/current/scripts/prefabs/crabking.lua#L507-L535)、[按槽位 prefab 原样抛出](../../../raw/current/scripts/prefabs/crabking.lua#L1320-L1330)、[批量替换](../../../raw/current/scripts/prefabs/crabking.lua#L1332-L1346)、[重置挂接](../../../raw/current/scripts/prefabs/crabking.lua#L1739)、[掉落表含贝壳三件](../../../raw/current/scripts/prefabs/crabking.lua#L101-L112)

## 世界进度标签

- `commonfn` 主模拟段调用 `WORLDSTATETAGS.SetTagEnabled("CRABBY_HERMIT_HAPPY", true)`——这是 `mainfunctions.lua` 里 `CreateWorldStateTag("WS:", …)` 声明的全局位域标签（源码注释说明放在珍珠身上而不是婆婆身上，"this is the key for game logic"）。标签写入 `TAGS` 位域并经 `UpdateServerTagsString` 写入服务器标签串（主分片侧把编码位域并入标签串，供世界进度过滤读取），非主分片再经 shard RPC 同步；本文件只在生成时置 `true`，**没有相反的置 `false` 调用**，常规玩法里只要本会话生成过任一形态的珍珠，该位就保持点亮（开裂形态同样触发，见[公共构造](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L37-L41)）。位域系统另有批量接口 `DecodeTags`／`ClearAllTags`，调试命令 `d_testworldstatetags` 可以整体改写或清空标签——那是调试路径，不改变常规玩法口径。跨重启的位域恢复属引擎侧行为，Lua 侧没有读档恢复调用。[声明与注释](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L41)、[SetTagEnabled 语义](../../../raw/current/scripts/mainfunctions.lua#L2325-L2337)、[标签声明](../../../raw/current/scripts/mainfunctions.lua#L2407-L2410)、[服务器标签串并入](../../../raw/current/scripts/mainfunctions.lua#L2465-L2470)、[批量解码／清空](../../../raw/current/scripts/mainfunctions.lua#L2303-L2343)、[调试命令](../../../raw/current/scripts/debugcommands.lua#L3813-L3826)
- 该标签的脚本内消费端是"世界进度过滤"界面文案（`STRINGS.UI.WORLDPROGRESSION_TAGS.WS` 的 MUST／CANT／ANY 三态描述，如 "The Crabby Hermit gave a shiny gift."），供玩家筛选存档进度——服务器列表界面按 `server.tags` 解码位域并按三态过滤（[过滤应用](../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1611-L1625)）；脚本侧没有其他 `GetTagEnabled("CRABBY_HERMIT_HAPPY")` 的游戏逻辑分支（全库 grep 仅命中声明、设置与该 UI 链）。[过滤文案](../../../raw/current/scripts/strings.lua#L12856)
- 旧世界改造（ANR retrofit）会扫描场上是否已有 `hermit_pearl`／`hermit_cracked_pearl` 实体再决定流程，但只读实体不重置标签。[retrofit 扫描](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1765-L1771)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventoryitem`／`inspectable`／`tradable` | 公共构造主模拟段挂载；可拾取可检视，无耐久堆叠 | 两形态一致；交易链通用（金价未核，不在本页断言） | [[reference/components/inventoryitem]]、[[reference/components/tradable]]、[[reference/components/inspectable]]；[挂载](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L43-L47) |
| 组件：`floater`／`hauntable` | `MakeInventoryFloatable(inst, "med", .15, 0.7)` 浮水；`MakeHauntableLaunch` 作祟弹开 | 公共构造（浮水在 pristine 前） | [[reference/components/floater]]、[[reference/components/hauntable]]；[调用](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L33-L47) |
| 组件：负面清单 | 珍珠无 `finiteuses`／`upgrader`／`perishable`／`stackable`，本体无游戏逻辑，全部行为在消费端 | 两形态一致 | 反向断言见[注册与构造](#注册与构造) |
| 关联 Prefab：`hermitcrab`（婆婆） | 唯一赠礼者与开裂珍珠收礼者 | 好感 ≥10＋`FIX_HOUSE_3`；收礼即销 | NPC 页 Wiki 待建；[赠礼](../../../raw/current/scripts/prefabs/hermitcrab.lua#L832-L838)、[收礼](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331) |
| 关联 Prefab：`crabking` | 收礼时默认进第 5 宝石槽。死亡态走到第 26 帧且有完好珍珠时，所有入槽完好珍珠换成一颗开裂珍珠后返还。睡眠重置按槽位 prefab 原样抛回 | 宝石槽满才激活战斗；`gemcount.pearl` 计数 | [[reference/prefabs/crabking#入槽与宝石效果|帝王蟹入槽]]、[[reference/prefabs/crabking#死亡掉落与休眠返还|死亡与休眠返还]]；[入槽](../../../raw/current/scripts/prefabs/crabking.lua#L245-L262)、[开裂](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L845-L876)、[批量替换](../../../raw/current/scripts/prefabs/crabking.lua#L1332-L1346)、[睡眠重置](../../../raw/current/scripts/prefabs/crabking.lua#L507-L535) |
| 关联 Prefab：`shellweaver`（盐晶组合机） | 交回开裂珍珠后，隐士蟹记录该建造配方 | 组合机本体有独立的落点和高档门禁 | [[reference/prefabs/shellweaver#建造和科技分档|盐晶组合机的建造和科技分档]]、[建造配方登记](../../../raw/current/scripts/prefabs/hermitcrab.lua#L326-L331) |
| API／数据：`WORLDSTATETAGS`（`"WS:"` 命名空间） | 生成即点亮 `CRABBY_HERMIT_HAPPY` 进度位 | 全局位域；跨分片同步 | [定义](../../../raw/current/scripts/mainfunctions.lua#L2325-L2340)、[声明](../../../raw/current/scripts/mainfunctions.lua#L2407-L2410) |
| 资源：`anim/hermit_pearl.zip` | 两形态共用 bank/build，按动画名区分 | `idle`／`cracked` | [资产](../../../raw/current/scripts/prefabs/hermit_pearl.lua#L1-L4) |

## 典型接入

### 读取／自建世界进度标签

- 前提与选择：想在模组里标记"某关键事件已发生"并让玩家在世界进度过滤器里看到，参照本件的写法——生成关键实体时（主模拟段）调用 `SetTagEnabled`。**`"WS:"` 命名空间是原版保留位**，模组自建标签须用 `CreateWorldStateTag` 开自己的命名空间（见 mainfunctions.lua 注释）。
- 生效与撤销：标签是全局位域，写入服务器标签串（会话内粘滞；跨重启恢复属引擎侧）；置 `true` 后不会随实体删除回退，模组如需"可撤销"语义要自行管理反向调用。
- 原版依据：[SetTagEnabled 语义](../../../raw/current/scripts/mainfunctions.lua#L2325-L2337)、[命名空间保留注释](../../../raw/current/scripts/mainfunctions.lua#L2401-L2405)

```lua
-- 读取原版标签（服务端；客户端可经服务器标签串看到）
local hermit_gifted = WORLDSTATETAGS.GetTagEnabled("CRABBY_HERMIT_HAPPY")

-- 模组自建标签：用自己的命名空间，不要写进 "WS:"
local MYTAGS = CreateWorldStateTag("MYMOD:", nil)
MYTAGS.DeclareTag("MY_EVENT_DONE")
MYTAGS.Lock()
MYTAGS.SetTagEnabled("MY_EVENT_DONE", true)
```

- 调整与验证：`GetTagEnabled`／`SetTagEnabled` 均在 `mainfunctions.lua` 定义（[定义](../../../raw/current/scripts/mainfunctions.lua#L2325-L2340)）；`CreateWorldStateTag` 要求命名空间含 `:` 且未注册过（[约束](../../../raw/current/scripts/mainfunctions.lua#L2257-L2260)）。示例按主模拟环境编写；未运行游戏。

## 常见陷阱与限制

- **"隐士珍珠"是工作名，实显为"珍珠的珍珠"**：派发单主题"隐士珍珠"，`STRINGS.NAMES.HERMIT_PEARL` 实显"珍珠的珍珠"；开裂件实显"开裂珍珠"（`HERMIT_CRACKED_PEARL`）。"隐士珍珠"留作检索别名。[po](../../../raw/current/scripts/languages/chinese_s.po#L346674-L346682)
- **完好珍珠可由蟹王睡眠重置返还**：婆婆赠礼可首次获得完好珍珠。帝王蟹死亡态走到第 26 帧时将入槽完好珍珠换成一颗开裂珍珠再抛出，非 inert 睡眠重置则按槽位记录重新生成并抛回完好件。读档重放槽位时，生成的临时物品会被 `SocketItem` 移除。开裂件没有修回完好件的入口。[死亡时间轴](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L845-L876)、[睡眠重置](../../../raw/current/scripts/prefabs/crabking.lua#L507-L535)
- **进度标签是"生成即点亮"而不是"持有才点亮"**：`SetTagEnabled` 在 `commonfn` 主模拟段执行且无反向调用；把珍珠喂蟹王、交回婆婆（两处都 `Remove()`）都不会关掉 `CRABBY_HERMIT_HAPPY`。别把它当"身上有珍珠"的实时判定用。
- **两个消费端都会摘 `irreplaceable`**：入槽蟹王（[crabking](../../../raw/current/scripts/prefabs/crabking.lua#L261-L262)）与交回婆婆（[hermitcrab](../../../raw/current/scripts/prefabs/hermitcrab.lua#L330)）都先 `RemoveTag("irreplaceable")` 再移除物品；模组里给珍珠加自定义保护逻辑时要意识到这个标签不保证存活到物品销毁。
- **开裂件没有小地图图标与 `gem` 标签**：两者是 `commonfn` 按 `minimapicon`／`fn` 参数区分的形态差异，不是皮肤；按注册名对表，别按"同一物品"合并处理。

## 验证记录

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `hermit_pearl.lua` 全文（双注册）、`hermitcrab.lua` 赠礼/收礼/存档段、`crabking.lua` 入槽与计点段＋睡眠重置（`OnEntitySleep`）与 `DropSocketedGems` 段＋读档重放段、`SGcrabking.lua` 死亡时间轴段、`lootdropper.lua` 冬日盛宴发放段、`mainfunctions.lua` 世界进度标签系统＋批量解码/清空接口与服务器标签串并入段、`debugcommands.lua` 位域调试命令、`strings.lua` 过滤文案、`serverlistingscreen.lua` 过滤应用段、`retrofitforestmap_anr.lua` 扫描段、po 名称键。完好珍珠的直接赠礼、睡眠重置返还和读档临时生成均已回查。位域消费及读档恢复按脚本内 `GetTagEnabled("CRABBY_HERMIT_HAPPY")`、`DecodeTags` 和调试接口反查。未覆盖：蟹王战斗全程、`hermit_bundle` 打包链、服务器标签串的网络编码细节与引擎侧位域读档。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
