---
title: "训练哨（wolfgang_whistle）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "沃尔夫冈技能专属的哨子：装备库外的普通物品，PLAY 动作播放一段哨声；仅当使用者带 wolfgang_coach 标签且处于普通力量形态时才切换鼓舞开关，瘦弱／强壮形态只给提示，非教练使用者只触发 TWEET 文案。"
aliases: ["wolfgang_whistle", "训练哨", "教练哨", "沃尔夫冈哨子", "沃尔夫冈的哨子", "鼓舞哨"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wolfgang_whistle.lua", "components/instrument.lua", "components/tool.lua", "components/coach.lua", "components/builder.lua", "stategraphs/SGwilson.lua", "actions.lua", "prefabs/skilltree_wolfgang.lua", "prefabs/wolfgang.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 训练哨（wolfgang_whistle）

## 快速判断

- 职责与适用：单一注册 `wolfgang_whistle`（[注册](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L87)），沃尔夫冈"训练"技能线的哨子。它本身只是一件可演奏物品：真正被使用是 `PLAY` 动作 → `instrument:Play` → 播放回调；回调在满足条件时调用 `coach` 的 `Enable`／`Disable`（[播放回调](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L12-L38)）。
- 名称：`STRINGS.NAMES.WOLFGANG_WHISTLE`＝训练哨（msgid `Coaching Whistle`，[po](../../../raw/current/scripts/languages/chinese_s.po#L355225-L355227)）。
- 优先使用：查鼓舞效果本身（半径 25、理智 +5、随从伤害 buff、10–40 秒节奏）读 [[reference/components/coach]]；查哨子物品侧的门禁、文案与动画读本页；查同族演奏物品（牛角／幸运哨子）对比读 [[reference/prefabs/horns-and-whistles]]。
- 重要副作用：普通形态下每次成功播放都会**翻转**鼓舞开关（开→关、关→开）；瘦弱／强壮形态只说话不切换；非教练使用者只有 `TWEET` 文案，播放行为照常完成。
- 修改边界：哨子不保存"鼓舞是否开启"——`coach` 组件无存读，读档后回到关闭态；鼓舞的施加、buff 时长与撤销全归 coach 页与 `wolfgang_coach_buff` 工厂，本页只写触达路径。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wolfgang_whistle` | 单工厂 `fn`（无变体）：网络段（Transform／AnimState／Network；`MakeInventoryPhysics`；bank／build `wolfgang_whistle`、`idle`；`pickupsound = "metal"`；标签 `cattoy`／`whistle`／`coach_whistle`／`tool` 全在 pristine 前加；`MakeInventoryFloatable("med", 0.05, 0.68)`）→ `SetPristine` → 客户端返回 → 主模拟补 `inventoryitem`／`inspectable`／`tradable`／`tool`（`SetAction(ACTIONS.PLAY)`）／`instrument`，最后 `MakeHauntableLaunchAndIgnite` | 物品，无耐久、不可装备、不可堆叠；`tool` 组件只为 PLAY 动作与 `PLAY_tool` 标签服务（[工厂](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L40-L85)、[tool 组件](../../../raw/current/scripts/components/tool.lua#L11-L19)） |

- 资源只声明 `anim/wolfgang_whistle.zip`；音效不在 assets 里，演奏音由 `instrument` 的资源覆盖指向 `meta2/wolfgang/whistle`（[assets](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L1-L4)、[覆盖](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L80)）。
- `instrument` 的工厂配置：`SetOnPlayedFn(OnPlayed)` 与 `SetAssetOverrides("wolfgang_whistle", "wolfgang_whistle01", "meta2/wolfgang/whistle")`；没有设 `onheard`／`onfinishedplaying`，所以演奏不会广播给周围实体（[instrument](../../../raw/current/scripts/components/instrument.lua#L1-L53)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`instrument` | 演奏入口：`Play(musician)` 先调 `onplayed`，再按 15 格范围广播 `onheard`（未设置）、最后 `onfinishedplaying`（未设置）；资源覆盖供角色状态读 | 主模拟；`Play` 恒返回 true | [[reference/prefabs/horns-and-whistles]]、[Play](../../../raw/current/scripts/components/instrument.lua#L33-L51) |
| 组件：`tool` | `SetAction(ACTIONS.PLAY)` 让物品可执行 PLAY，并补 `PLAY_tool` 标签 | 主模拟 | [tool](../../../raw/current/scripts/components/tool.lua#L41-L49)、[装配](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L75-L76) |
| 组件：`inventoryitem`／`inspectable`／`tradable` | 可携带、可查看、可交易；无 `finiteuses`，演奏不磨损 | 主模拟 | [L70-L73](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L70-L73) |
| 组件：`hauntable` | `MakeHauntableLaunchAndIgnite` 只接收 `inst`，回调直接弹起物品，不抽概率，返回 true | 主模拟；不要宣称作祟可点燃本物品 | [helper](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| 标签：`whistle`／`coach_whistle` | `whistle` 让 SGwilson 的 PLAY 分派走 `play_whistle`；`coach_whistle` 让 `ACTIONS.PLAY.strfn` 改文案（COACH_ON／COACH_OFF／TWEET） | 双端（pristine 前） | [状态分派](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1289-L1299)、[文案](../../../raw/current/scripts/actions.lua#L2847-L2856) |
| 标签：`cattoy` | 仅标签：猫狸可以把哨子当可逗玩目标，走猫脑默认分支（无 `cattoy` 组件回调） | 双端 | [[reference/components/cattoy]]、[标签](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L55-L57) |
| SG：`play_whistle` | 演奏状态：`action_uniqueitem_pre`＋`whistle` 动画，用 `HandleInstrumentAssets` 把哨子的 build／符号／音效覆盖到角色身上；20 帧执行动作，成功才播音效 | 服务端为主，客户端分派表也有同一分支 | [状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9432-L9476)、[资源覆盖](../../../raw/current/scripts/stategraphs/SGwilson.lua#L690-L704) |
| 动作：`PLAY` | `strfn` 只决定动作文案；`fn` 转调 `instrument:Play(doer)` | 服务端执行 | [strfn／fn](../../../raw/current/scripts/actions.lua#L2847-L2862) |
| API／数据：`coach:Enable`／`Disable` | 回调在普通形态下按 `coaching` 标签二选一：有则停、无则开 | 主模拟；无返回值检查 | [[reference/components/coach]]、[实现](../../../raw/current/scripts/components/coach.lua#L8-L18) |
| API／数据：`mightiness:IsNormal`／`IsWimpy`／`IsMighty` | 三态分支：普通才切换，瘦弱／强壮只取提示字符串 | 主模拟 | [分支](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L15-L27) |
| 关联页面／数据：技能 `wolfgang_normal_coach` | 该技能激活加 `wolfgang_coach` 标签、撤销移除；配方也以它为 `builder_skill` 门槛 | 客户端与服务端都按技能判定 | [技能](../../../raw/current/scripts/prefabs/skilltree_wolfgang.lua#L77-L91)、[配方门槛](../../../raw/current/scripts/components/builder.lua#L875-L880) |
| 资源：`wolfgang_whistle.zip`／`wolfgang_whistle01` 符号 | bank／build 与角色手部覆盖符号；音效 `meta2/wolfgang/whistle` | 原版复用；动画内容未解包核验 | [覆盖](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L78-L80) |

## 物品侧流程

### 获得

- 配方：`flint` 1＋`rope` 1，`TECH.NONE`，门槛是 `builder_skill="wolfgang_normal_coach"`（[配方](../../../raw/current/scripts/recipes.lua#L264)）；没点该技能时配方不成立（制作端按 `skilltreeupdater:IsActivated(builder_skill)` 判断，[门槛](../../../raw/current/scripts/components/builder.lua#L875-L880)）。
- 沃尔夫冈本体在非 lavaarena 分支挂 `mightiness`、`coach` 等组件（[装配](../../../raw/current/scripts/prefabs/wolfgang.lua#L667-L671)）；没有 coach 组件的角色拿哨子只能吹 TWEET。

### 演奏一次

1. `ACTIONS.PLAY.strfn` 看到 `coach_whistle` 标签：若使用者同时带 `wolfgang_coach` 与 `mightiness_normal`，文案是 `COACH_OFF`（正在鼓舞）或 `COACH_ON`；否则回落 `TWEET`（[strfn](../../../raw/current/scripts/actions.lua#L2847-L2856)）。
2. 状态分派按 `whistle` 标签选 `play_whistle`，状态把哨子的 build／`wolfgang_whistle01` 符号与音效覆盖到角色身上，并在 20 帧执行 `PerformBufferedAction`——**动作成功才播哨声**，失败回帧到 35 并提前解除 busy（[状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L9432-L9476)）。
3. `ACTIONS.PLAY.fn` → `instrument:Play(doer)` → `OnPlayed(inst, doer)`：要求 `coach` 与 `mightiness` 组件都存在且带 `wolfgang_coach`；普通形态按 `coaching` 标签调 `Disable`／`Enable`，瘦弱／强壮只选一句提示（[回调](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L12-L38)）。
4. 提示语经 `talker:Say` 说出；若角色此刻正在播 `whistle` 动画，则延后到"当前动画剩余时长 −5 帧"再说，保证台词落在吹完之后（[播报延迟](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L29-L36)）。

### 与鼓舞的衔接

- 开启后由 `coach` 自己按 7 秒首延迟、之后 10–40 秒的节奏扫描附近目标；哨子只在"开／关"这一刻起作用，不参与后续施加或撤销（细节见 [[reference/components/coach]]）。
- 据 [[reference/components/coach]]，力量形态变化会调 `coach:Disable`——变强壮／变瘦弱是正常的停止入口之一，而不是哨子再次播放。
- `coach` 组件没有 `OnSave`／`OnLoad`：`coaching` 标签不写入存档，读档后需要重新吹一次。

## 典型接入

### 给自定义哨子接播放回调与资源覆盖

- 前提与选择：服务端 prefab；需要 `tool`（让 PLAY 可用）与 `instrument`（播放回调）。只挂 `instrument` 而不加 `tool` 时没有 PLAY 动作入口。
- 生效与撤销：覆盖只影响"角色演奏时的手部符号与音效"，不改物品自身动画；回调返回任何值都不被消费。
- 原版依据：装配与回调见上文；PLAY 文案由 `actions.lua` 的 `strfn` 按标签决定，标签改了就改文案分类。

```lua
-- 服务端：自定义哨子
inst:AddTag("whistle")      -- SGwilson 的 PLAY 分派按此标签选 play_whistle 状态
inst:AddComponent("tool")
inst.components.tool:SetAction(ACTIONS.PLAY)

local instrument = inst:AddComponent("instrument")
instrument:SetOnPlayedFn(function(inst, doer)
    if doer.components.talker ~= nil then
        doer.components.talker:Say("...")
    end
end)
instrument:SetAssetOverrides("wolfgang_whistle", "wolfgang_whistle01", "meta2/wolfgang/whistle")
```

- 调整与验证：替换点是标签（决定状态与文案）、`SetAssetOverrides` 的三个实参（build／符号／音效）；示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：吹一次就一定开始鼓舞。** 只有"带 `wolfgang_coach` 标签 + 普通形态 + 有 coach 组件"三者同时成立才切换；瘦弱／强壮只说话，其他角色只有 TWEET（[回调](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L12-L38)）。
- **误区：作祟能让哨子着火。** `MakeHauntableLaunchAndIgnite` 注册的是抛飞回调；把它当"可点燃"的作祟路径不成立（[helper](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)）。
- **边界：鼓舞开关不存档。** `coach` 无存读钩子，读档后默认关闭；不要把"上次开着"当持久状态（[[reference/components/coach]]）。
- **边界：动作成功不等于演奏链路成功。** `instrument:Play` 恒返回 true，`ACTIONS.PLAY.fn` 也直接返回它；动作失败只会发生在状态层的 `PerformBufferedAction`，两者不是同一回事（[Play](../../../raw/current/scripts/components/instrument.lua#L33-L51)）。
- **边界：台词有延迟。** 正在播 `whistle` 动画时提示被推迟到动画尾部 −5 帧，期间再吹一次会叠加一条待播任务（[延迟](../../../raw/current/scripts/prefabs/wolfgang_whistle.lua#L29-L36)）；未做去重。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。作祟工厂只接收 inst，回调直接抛飞，不抽命中概率，返回真且不点火。仅静态核对，未实机测试。
- 源码审阅：2026-11-16，Steam buildid 26474873。核验单一注册 `wolfgang_whistle` 的工厂分段、标签、`instrument`／`tool`／`coach` 三处接线、PLAY 的文案与状态分派、20 帧结算与音效覆盖、技能与配方的双重门槛、作祟 helper 的实际分支；名称核验 `STRINGS.NAMES.WOLFGANG_WHISTLE`＝训练哨。
- 未覆盖：`wolfgang_whistle.zip` 与角色 `whistle` 动画内容、`wolfgang_coach_buff` 工厂、鼓舞在多人／随从场景的实际数值、`tradable` 的交易端、旧版作祟弹起的概率参数默认值。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

## 相关链接

- [[reference/components/coach]]：鼓舞组件的半径、节奏、理智与随从 buff。
- [[reference/prefabs/horns-and-whistles]]：牛角与幸运哨子两件演奏物品的工厂与 PLAY 差异。
- [[reference/components/cattoy]]：`cattoy` 标签与逗玩回调的分工。
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
