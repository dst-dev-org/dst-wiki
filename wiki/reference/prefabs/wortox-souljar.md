---
title: "灵魂罐（wortox_souljar）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "沃拓克斯的单格灵魂容器：只收带 soul 且无 nosouljar 标签的灵魂，容量按内容堆叠上限求和并借 finiteuses 只做百分比显示；被无技能者携带或丢在地上会按 30 秒节奏漏魂，只有带 wortox_souljar_1 技能的持有者能开罐且不漏。"
aliases: ["wortox_souljar", "灵魂罐", "魂罐", "灵魂瓶", "装灵魂的罐子", "灵魂容器"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wortox_souljar.lua", "containers.lua", "components/container.lua", "components/waterproofer.lua", "components/inventory.lua", "actions.lua", "prefabs/wortox.lua", "prefabs/wortox_nabbag.lua", "prefabs/skilltree_wortox.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 灵魂罐（wortox_souljar）

## 快速判断

- 职责与适用：单一注册 `wortox_souljar`（[注册](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L238)），沃拓克斯存放灵魂的单格容器。收纳范围由共享容器配置的 `itemtestfn` 决定：**带 `soul` 标签且不带 `nosouljar` 标签**（[收纳测试](../../../raw/current/scripts/containers.lua#L2011-L2013)）。
- 名称：`STRINGS.NAMES.WORTOX_SOULJAR`＝灵魂罐（msgid `Soul Jar`，[po](../../../raw/current/scripts/languages/chinese_s.po#L355360-L355362)）。
- 优先使用：查灵魂物品本身、灵魂跳与治疗链读 [[reference/prefabs/wortox-soul]]；查食魂／灵魂标记读 [[reference/components/soul]]、[[reference/components/souleater]]；查纳袋如何读取罐内灵魂数读 [[reference/prefabs/wortox-nabbag]]；本页只写罐的容量、泄漏、开合、破坏与技能门禁。
- 重要副作用：**丢在地上就会漏魂**——泄漏判据里"有主人且主人带 `wortox_souljar_1` 技能"只是免除条件之一，无主人时照漏；罐被打开时暂停泄漏，关闭后重新计时。
- 修改边界：`wortox_soul` 是**另一条注册**（投掷投射物、地面治疗），与本罐不合并；沃拓克斯侧的携带超载口径、超载基数 20 与每罐 +5 的加算在角色侧（本库暂无人物页，源码入口 `prefabs/wortox.lua`），本页只记接口字段 `soulcount`。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wortox_souljar` | 单工厂 `fn`（无变体）：网络段（Transform／AnimState／SoundEmitter／Network；bank／build `wortox_souljar`、`idle`；pristine 加 `waterproofer` 标签；`MakeInventoryPhysics`；`MakeInventoryFloatable("small", 0.05, 1, nil, nil, {bank="wortox_souljar", anim="idle"})`；标签 `portablestorage`／`souljar`）→ `SetPristine` → 客户端返回 → 主模拟补 `inspectable`／`inventoryitem`（`canonlygoinpocket`）／`waterproofer`（效果 0）／`container`／`finiteuses`（只作显示）／`workable`／`lootdropper`，并接事件与首帧初始化 | 物品；不能装备、不可堆叠、只有 1 个格子。`finiteuses` 被明写为"内容填充度显示"，不是耐久（[工厂](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L168-L236)） |

- 容器装配：`WidgetSetup("wortox_souljar")`、`onopenfn`／`onclosefn`、`droponopen = true`（[容器](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L202-L206)）；界面参数来自共享表（单格坐标、`soul_slot.tex` 底图、`ui_wortox_souljar_1x1`、开关音、`type = "chest"`，[容器参数](../../../raw/current/scripts/containers.lua#L1991-L2009)）。
- 实例字段：`UpdatePercent`／`LeakSouls` 挂在实体上供技能与外部调用；`soulcount` 是当前枚数、`souljar_needsinit` 保证构造当帧不排泄漏任务（[暴露](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L220-L233)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`container` | 单格储物；`itemtestfn` 决定能收什么，开放状态影响泄漏与图像 | 双端（widget 经 `widgetsetup` 复制到客户端 container replica） | [收纳测试](../../../raw/current/scripts/containers.lua#L2011-L2013) |
| 组件：`inventoryitem` | `canonlygoinpocket = true`：不能进背包溢出栏，只进口袋格 | 主模拟设置；溢出校验读该字段 | [设置](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L196-L197)、[溢出校验](../../../raw/current/scripts/components/inventory.lua#L801-L810) |
| 组件：`waterproofer` | pristine 加标签、主模拟挂组件并把效果设为 0：罐自身不积湿，也不给携带者贡献防水 | 双端标签；效果 0 见库存防水求和 | [实现](../../../raw/current/scripts/components/waterproofer.lua#L1-L28)、[求和](../../../raw/current/scripts/components/inventory.lua#L2740-L2764) |
| 组件：`finiteuses` | `SetUses(0)`＋`SetDoesNotStartFull(true)`，仅把"内容占比"画成耐久条 | 主模拟；被 `UpdatePercent` 写百分比 | [装配](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L208-L210)、[写入](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L61-L67) |
| 组件：`workable` | 锤子 3 下：每下漏 4–6 枚并播受击动画；最后一下掉落内容物、生成 `collapse_small` 并移除罐 | 主模拟 | [工作](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L144-L153)、[收尾](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L130-L142) |
| 组件：`lootdropper` | 破坏收尾时先 `DropLoot`（罐本身没有战利品表），再把容器内容全部掉出 | 主模拟 | [收尾](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L130-L142) |
| 标签：`souljar`／`portablestorage` | `souljar` 是开罐技能门禁的唯一判据；`portablestorage` 让它在背包里被打开时**不会先掉到地上** | 双端（pristine 前） | [开罐门禁](../../../raw/current/scripts/actions.lua#L1024-L1033)、[droponopen 例外](../../../raw/current/scripts/actions.lua#L1103-L1124) |
| 事件：`itemget`／`itemlose`、`stacksizechange` | 进出物品时重算占比；同时监听每个内容的堆叠变化 | 主模拟 | [接线](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L89-L101) |
| 事件：`ms_souljar_count_changed` | 枚数变化时推给**主人**（`GetGrandOwner`），携带 `item`／`old`／`count` | 主模拟；纳袋监听它刷新外观与伤害 | [推事件](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L83-L85)、[纳袋监听](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L137) |
| API／数据：`soulcount` | 罐内枚数接口；沃拓克斯把它加进携带总数、纳袋把它算进"持有灵魂数" | 主模拟写、角色／纳袋读 | [角色计数](../../../raw/current/scripts/prefabs/wortox.lua#L356-L366)、[纳袋计数](../../../raw/current/scripts/prefabs/wortox_nabbag.lua#L78-L96) |
| SG／Brain：无 | 罐没有状态机与行为树，动画只有 `idle`／`lidoff`／`lidon`／`rattle`／`hit` 等工厂内演出 | — | [动画调用](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L103-L153) |
| 关联 Prefab：`collapse_small` | 锤碎时在罐位置生成，材质设为金属 | 主模拟 | [收尾](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L138-L141) |
| 关联 Prefab：`wortox_soul` | 原版唯一收纳物；**泄漏只认这个名字**（`IsSoul` 按 `item.prefab == "wortox_soul"` 判定），漏出时调它的 `MakeSmallVisual` 让小形态播放后消失 | 见灵魂页，本页只记调用 | [[reference/prefabs/wortox-soul]]、[判定与漏出](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L14-L39) |
| 资源：`wortox_souljar.zip`／`ui_wortox_souljar_1x1.zip`／两张 INV_IMAGE | bank／build、界面动画与"开／关"背包图 | 原版复用；动画内容未解包核验 | [assets](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L2-L7) |

## 容量与显示

- 枚数与上限都从内容求和：可堆叠物品累加 `StackSize()`，上限累加 `maxsize`（超叠时用 `originalmaxsize`），不可堆叠的各算 1；占比 `min(count / maxcount, 1)`，上限为 0 时占比 0（[UpdatePercent](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L49-L63)）。
- 占比写进 `finiteuses` 的百分比，UI 因此显示成"耐久条"；锤碎前又把百分比强行设为 1，源码注释直接称其为 hack（[写入](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L61-L67)、[hack](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L130-L135)）。
- 枚数变化时给主人推 `ms_souljar_count_changed`；但只在 `owner` 存在且枚数**确实变了**时推（[条件](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L61-L85)）。
- 角色侧据此把罐内灵魂计入携带总数（`count = count + item.soulcount`，物品格与手持各算一次）；`wortox_souljar_2` 技能按"物品格里的罐 + 手持罐"每只 +5 抬高上限基数（[计数](../../../raw/current/scripts/prefabs/wortox.lua#L356-L366)、[技能加算](../../../raw/current/scripts/prefabs/wortox.lua#L313-L327)）。

## 泄漏

| 判定 | 结论 | 证据 |
|---|---|---|
| 什么时候漏 | 罐内有魂、且"无主人／主人没有技能树组件／主人未激活 `wortox_souljar_1`"三者任一成立，并且罐**没被打开** | [判据](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L69-L81) |
| 漏的节奏 | `DoPeriodicTask(TUNING.SKILLS.WORTOX.SOULJAR_LEAK_TIME, LeakSouls, 首次延迟)`；周期 30 秒，首次延迟是 15–30 秒随机（`(0.5~1.0)×30`） | [排程](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L71-L75)、[调值](../../../raw/current/scripts/tuning.lua#L7460-L7461) |
| 漏多少 | 每次 `LeakSouls` 从容器里找第一叠满足 `IsSoul` 的物品，按数量逐枚取出（`DropItemAt` 内部非整叠取出），每次 1 枚；`IsSoul` 只看 `prefab == "wortox_soul"`，所以别的 `soul` 标签物品能被收纳、能被计数，却永远漏不出来 | [漏出](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L14-L39)、[取单枚](../../../raw/current/scripts/components/container.lua#L1009-L1053)、[丢出](../../../raw/current/scripts/components/container.lua#L247-L267) |
| 漏出表现 | 非锤击路径下给小形态（`MakeSmallVisual`）；若罐无主人且没打开，再播 `rattle` 动画与漏气音 | [表现](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L24-L38) |
| 什么时候停 | 罐被打开、被清空、或主人带技能时取消任务并记录当前占比；实体移除时置 `leaksoulstaskstopper` 阻止当帧重建 | [停止](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L71-L81)、[移除](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L155-L161) |

## 开合与灵魂跳结算

- 打开：背包图换成 `wortox_souljar_open`；不在手上时播 `lidoff`→`lidoff_idle`、播开盖音并重算占比，在手上时只切 `lidoff_idle`（[Open](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L103-L116)）。关闭对称：换回默认图、`lidon`→`idle`、关盖音，再重算（[Close](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L118-L128)）。
- 开罐门禁：目标带 `souljar` 标签时，打开者必须激活 `wortox_souljar_1`，否则返回 `NOTSOULJARHANDLER`（[门禁](../../../raw/current/scripts/actions.lua#L1024-L1033)）。
- 灵魂跳结算（尝试）：打开罐子时若打开者身上还有未结算的免费跳计时（`finishportalhoptask` 存在），立即调用 `TryToPortalHop(1, true)` **尝试**结算这一跳；往罐里放灵魂的同一分支也要求背包内同种灵魂**超过 1 枚**才尝试。该分支顺序是——先过容器限制（`RESTRICTED`）、角色权限（如 `NOTSOULJARHANDLER`）与 `INUSE` 等前置门禁，**再尝试**结算未完成的灵魂跳，之后才做入槽校验与实际 `GiveItem`。调用方忽略返回值：`TryToPortalHop` 会复查原版 `wortox_soul` 数量，少于 1 即返回 false、不执行 `FinishPortalHop`，这一跳并未结清（放入带 `soul` 标签的自定义物品时，同类数量门槛与原版魂余量检查可能得出不同结果）；结算成功后的入槽失败（`NOTALLOWED`）或 `GiveItem` 失败不会回滚（[开罐结算](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L113-L115)、[放入顺序](../../../raw/current/scripts/actions.lua#L2513-L2588)、[复查与完成](../../../raw/current/scripts/prefabs/wortox.lua#L170-L172)）。
- 技能开关时：激活 `wortox_souljar_1` 会对背包内每只罐调 `UpdatePercent`（停漏）；撤销时先把罐关掉再重算（[技能回调](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L657-L676)、[helper](../../../raw/current/scripts/prefabs/skilltree_wortox.lua#L51-L64)）。

## 破坏

- 每锤一下（`workable` 共 3 下）：按开合状态播 `lidoff_hit` 或 `hit`，并 `LeakSouls(math.random(4, 6), true)`——锤击路径不播小形态与漏气音（[OnWorked](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L144-L153)）。
- 最后一下：把 `finiteuses` 强行设满 → `lootdropper:DropLoot()`（无战利品表）→ `container:DropEverything()` → 在罐位置生成 `collapse_small` 并设金属材质 → `Remove`。**罐本身不会作为物品掉回**，锤碎即失去容器（[OnFinishWork](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L130-L142)）。
- 拆解配方另写 `decon_ignores_finiteuses = true`（拆解不计 `finiteuses` 折算，与本罐拿它当显示条一致）（[配方](../../../raw/current/scripts/recipes.lua#L356)）。

## 典型接入

### 读取与刷新罐内枚数

- 前提与选择：`UpdatePercent` 是实体字段（主模拟），改内容后可直接调用；`soulcount` 在下一帧 `OnInit` 后才有意义。
- 生效与撤销：`UpdatePercent` 会同时决定泄漏任务是否重建，所以"只改字段不刷新"会让泄漏节奏与显示都停在上一次结果。
- 原版依据：字段暴露与首帧初始化见上文"注册与构造"；收纳范围由共享容器配置决定，改收纳条件要改 `containers.lua` 的 `itemtestfn`。

```lua
AddPrefabPostInit("wortox_souljar", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return inst
    end
    -- 手动改过内容后必须重算：同步占比、soulcount、泄漏任务
    inst:DoTaskInTime(0, function(inst)
        if inst.UpdatePercent ~= nil then
            inst:UpdatePercent()
        end
    end)
end)
```

- 调整与验证：替换点是调用时机（内容变更后立即调）；示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：有技能就不漏。** 免除条件要求 `inventoryitem:GetGrandOwner()` 有技能树且激活技能；罐被丢在地上时 owner 为空，照样按 30 秒漏（[判据](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L69-L81)）。注意"放进箱子"不能当反例：罐带 `canonlygoinpocket`，普通箱子同样拒收（[箱内校验](../../../raw/current/scripts/components/container.lua#L269-L277)、[GiveItem 入口](../../../raw/current/scripts/components/container.lua#L447-L450)），正常流程根本放不进去。
- **误区：开着罐子也漏。** 打开状态先取消任务再重算，关闭后才重新计时；这也是"打开整理内容不会掉魂"的原因（[停止](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L71-L81)）。
- **边界：`finiteuses` 是显示条。** 它没有消耗路径，锤击前被强设为 1；把百分比当耐久值读会误判（[hack](../../../raw/current/scripts/prefabs/wortox_souljar.lua#L130-L135)）。
- **边界：只有一格，且只收灵魂。** `nosouljar` 标签的灵魂（灵魂跳免费窗口内被放空的那类）进不了罐；收纳判定双端都会跑，但最终收纳由主模拟复核（[[reference/prefabs/wortox-soul]]）。
- **边界：罐不能进背包溢出栏。** `canonlygoinpocket` 让它在背包满时不会被塞进溢出容器，只能放口袋格（[溢出校验](../../../raw/current/scripts/components/inventory.lua#L801-L810)）。
- **边界：锤碎不返还罐。** 内容物掉在原地、罐自身消失；想保住就要开罐取出后再拆或别锤。

## 验证记录

- 源码审阅：2026-11-16，Steam buildid 26474873。核验单一注册 `wortox_souljar` 的工厂分段、容器参数与收纳测试、容量求和与显示、泄漏判据／节奏／落点、开合与灵魂跳结算、锤击三段、技能 1/2 的回调接线、纳袋与角色的 `soulcount` 消费；名称核验 `STRINGS.NAMES.WORTOX_SOULJAR`＝灵魂罐。
- 未覆盖：`wortox_souljar_3` 的魂矛伤害链、沃拓克斯超载结算全链、`ui_wortox_souljar_1x1` 界面动画内容、客户端 container replica 的收纳提示时序。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/wortox-soul]]：灵魂物品、投放、治疗与灵魂跳消耗。
- [[reference/prefabs/wortox-nabbag]]：纳袋如何读取罐内枚数并据此调整伤害。
- [[reference/components/soul]]、[[reference/components/souleater]]：灵魂标记与食魂。
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
