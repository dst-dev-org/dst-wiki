---
title: "鹿角（deer_antler1／deer_antler2／deer_antler3）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "无鹿群冬季撞树掉落的鹿角道具：一个 MakeAntler 工厂在同一文件注册 4 件鹿角（基础占位 + 三种型号）和真钥匙 klaussackkey；鹿角是赃物袋的'假钥匙'（对袋使用弹骨片并被消耗，袋未登记克劳斯也未登记真键时才引出克劳斯），真钥匙由击杀解锁态克劳斯掉落、能真正开袋（场上已登记克劳斯时真键也被拒且不消耗）。"
aliases: ["deer_antler", "deer_antler1", "deer_antler2", "deer_antler3", "klaussackkey", "鹿角", "麋鹿茸", "克劳斯袋钥匙", "赃物袋钥匙"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deer_antler.lua", "components/klaussackkey.lua", "components/klaussacklock.lua", "components/klaussackspawner.lua", "prefabs/klaus_sack.lua", "stategraphs/SGklaus.lua", "stategraphs/SGdeer.lua", "prefabs/deer.lua", "components/deerherdspawner.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 鹿角（deer_antler1／deer_antler2／deer_antler3）

## 快速判断

- 职责与适用：`prefabs/deer_antler.lua` 用 `MakeAntler(antlertype, trueklaussackkey)` 工厂一次注册 5 个 prefab——鹿角道具三型号（`deer_antler1/2/3`）、基础占位（`deer_antler`）与真钥匙（`klaussackkey`）。鹿角主要用途是对赃物袋（`klaus_sack`）"用钥匙"引出克劳斯战斗；真钥匙开袋拿货。适合抄"同厂多注册 + 组件开关差异化"的模板。[注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L63-L67)
- 优先使用：查五件差异看[注册与构造](#注册与构造)；查鹿角掉落条件看[鹿角脱落链](#鹿角脱落链)；查本页材料用法看[赃物袋交互](#赃物袋交互)，袋端结算见 [[reference/prefabs/klaus_sack#用鹿角与真钥匙|用鹿角与真钥匙]]。
- 重要副作用：鹿角与真钥匙都带 `klaussackkey` 组件与同名标签（pristine 预挂）；真钥匙在 `SetTrueKey(true)` 时向世界推 `ms_restoreklaussackkey` 让赃物袋登记它。[真键登记](../../../raw/current/scripts/components/klaussackkey.lua#L18-L43)
- 修改边界：克劳斯战斗与鹿群迁移只核到掉落/登记行；`deerantler` 标签在脚本内无消费者（全库 grep 仅挂载处），仅作标记。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `deer_antler1` | `MakeAntler(1)`：bank/build `deer_antler`、动画 `idle1`、标签 `deerantler`＋`klaussackkey`（pristine）、浮水 med → 主模拟 `inspectable`＋`inventoryitem`＋`klaussackkey` 组件（`SetTrueKey(false)` 等价 nil）＋`MakeHauntableLaunch`；`SetPrefabNameOverride("deer_antler")` | 显示名共用"鹿角"；无 `irreplaceable`。[工厂](../../../raw/current/scripts/prefabs/deer_antler.lua#L12-L58)、[名称覆盖](../../../raw/current/scripts/prefabs/deer_antler.lua#L36) |
| `deer_antler2` | `MakeAntler(2)` | 同上，动画 `idle2`。[注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L65) |
| `deer_antler3` | `MakeAntler(3)` | 同上，动画 `idle3`。[注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L66) |
| `deer_antler`（基础占位） | `MakeAntler()`：antlertype 为 nil → 注册名拼出 `"deer_antler"`；**assets 为 nil**，prefabs 声明 `deer_antler1/2/3`；动画 `idle1`；`SetPrefabName("deer_antler1")`＋名称覆盖 | 依赖锚点件：鹿本体 `deer.lua` 的 prefabs 清单只声明基础名，本件的 prefabs 列表把三种型号带入依赖链；脚本内没有 `SpawnPrefab("deer_antler")` 的生成路径（全库 grep 仅 `SpawnLootPrefab("deer_antler"..tostring(...))` 动态拼名）。[占位注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L60-L63)、[鹿依赖声明](../../../raw/current/scripts/prefabs/deer.lua#L14-L22) |
| `klaussackkey`（真钥匙） | `MakeAntler(4, true)`：动画 `idle4`、加 `irreplaceable` 标签、**不走**鹿角名称覆盖（用自己的 `KLAUSSACKKEY` 名）、`klaussackkey:SetTrueKey(true)` | 真钥匙：袋未登记克劳斯时开袋成功且被消耗；场上已登记克劳斯时被拒、不扣钥匙——四结果见[赃物袋交互](#赃物袋交互)。[真键构造](../../../raw/current/scripts/prefabs/deer_antler.lua#L30-L37)、[注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L67) |

五件共用同一 `fn`，差异只来自两个工厂参数：`antlertype` 决定动画型号与注册名，`trueklaussackkey` 决定 `irreplaceable`／名称覆盖／`SetTrueKey` 三处分叉。

## 鹿角脱落链

鹿角道具**唯一**的脚本内生成点是普通鹿撞树脱落：

1. **长角**：鹿群组件在排程迁移/生成时对 herd 内每头鹿推 `queuegrowantler`；鹿收到后若没角且无同名计时器，启动 `growantler` 计时器（1~2 天，`(1 + math.random()) * TOTAL_DAY_TIME`）；计时到点 `setantlered(math.random(3), true)`——随机 1/2/3 型号并推 `growantler` 事件。[队列](../../../raw/current/scripts/components/deerherdspawner.lua#L187-L193)、[计时](../../../raw/current/scripts/prefabs/deer.lua#L127-L131)、[定角](../../../raw/current/scripts/prefabs/deer.lua#L107-L125)
2. **挂角显示**：`ShowAntler` 按 `hasantler` 显示 `swap_antler` 符号位并用 `swap_antler<型号>` 覆写；`growantler` 事件进 SG 的 `growantler` 状态，动画结束生成 `deer_growantler_fx`，`onexit` 调 `ShowAntler`。[显示](../../../raw/current/scripts/prefabs/deer.lua#L98-L105)、[SG 状态](../../../raw/current/scripts/stategraphs/SGdeer.lua#L199-L232)
3. **撞树脱落（碰撞检查与两帧后结算分两步）**：碰撞瞬间 `OnCollide` 同时查两件事——目标满足 `ValidShedAntlerTarget`（鹿有角＋目标有效、带 `tree` 非 `stump`、`workable:CanBeWorked()`）且鹿的速度平方 ≥ 60；满足就**再等 2 帧**调 `OnShedAntler`。`OnShedAntler` **重新验证同一目标条件**（两帧里目标可能已变化），成立才结算：`SpawnLootPrefab("deer_antler"..tostring(inst.hasantler))` 按角型号动态拼名落到 `deer_antler1/2/3`、鹿清角（`SetAntlered(nil, false)`）、树上放 `collapse_small` 并被 `WorkedBy(inst, 1)` 计 1 下工作。**进不进 `knockoffantler` 动画状态是独立门槛**：只有鹿当时未死且 SG 非 busy（`not (health:IsDead() or sg:HasStateTag("busy"))`）才切该状态——掉角、清角与树的工作量照常发生，不能用"有没有播脱角动画"反推"有没有掉角"。[碰撞与速度](../../../raw/current/scripts/prefabs/deer.lua#L90-L96)、[两帧后结算](../../../raw/current/scripts/prefabs/deer.lua#L77-L88)、[目标条件](../../../raw/current/scripts/prefabs/deer.lua#L68-L75)
4. **死亡不掉角**：带角普通鹿死亡的 `deathtimeline` 里只清角（`SetAntlered(nil, false)`）并掉 1~2 片 `boneshard`——鹿角道具不进死亡掉落；宝石鹿（`deer_red`/`deer_blue`）死亡掉对应宝石、无角机制。[死亡分支](../../../raw/current/scripts/stategraphs/SGdeer.lua#L627-L641)、[普通鹿掉落表](../../../raw/current/scripts/prefabs/deer.lua#L49-L53)
5. **持久化**：`hasantler` 写进鹿的存档并在读档 `setantlered` 恢复。[存档读档](../../../raw/current/scripts/prefabs/deer.lua#L403-L410)

## 赃物袋交互

- **用钥匙（四个结果）**：赃物袋带 `klaussacklock` 组件，`UseKey` 回调 `onuseklauskey`，返回值 `(success, 提示键, 是否消耗)` 三元决定结局：
  - **真键＋场上已登记克劳斯**：袋端先查 `entitytracker:GetEntity("klaus")`，存在则返回 `false, "KLAUS", false`——**拒绝且不扣钥匙**，袋子照常可再用。[真键被拒](../../../raw/current/scripts/prefabs/klaus_sack.lua#L55-L60)、[不消耗](../../../raw/current/scripts/components/klaussacklock.lua#L23-L30)
  - **真键＋未登记克劳斯**：开袋成功（按 `klaussackloot` 出货礼包）、袋子不可再点并腐蚀消失、返回 `true, nil, true`——**钥匙被消耗**。[真键成功](../../../raw/current/scripts/prefabs/klaus_sack.lua#L62-L76)
  - **假键（三种鹿角）＋袋未登记克劳斯也未登记真键**：向使用者弹出一块 `boneshard`（`LaunchAt`）、袋子抖动，并在远离玩家的位置生成锁链克劳斯（`SpawnPrefab("klaus")`）＋`SpawnDeer()`（带出 `deer_red`/`deer_blue` 宝石鹿），返回 `false, "WRONGKEY", true`——**引怪且鹿角被消耗**。[假键引怪](../../../raw/current/scripts/prefabs/klaus_sack.lua#L78-L125)
  - **假键＋已登记克劳斯或已登记真键**：只弹骨片、袋子抖动，**不生成克劳斯**，鹿角照样被消耗（同返回 `false, "WRONGKEY", true`）。[仅弹骨片分支](../../../raw/current/scripts/prefabs/klaus_sack.lua#L84-L90)
  物品没有 `klaussackkey` 组件则开局即拒（`return false`），不算以上四例。[组件门槛](../../../raw/current/scripts/prefabs/klaus_sack.lua#L53-L54)、[UseKey 消耗判定](../../../raw/current/scripts/components/klaussacklock.lua#L18-L36)
- **真键来源**：解锁态克劳斯死亡时间轴 27 帧处 `SpawnPrefab("klaussackkey")`、推 `dropkey` 事件并 `FlingItem` 抛出（注释明确"钥匙像他拿着的物品，直接掉落不进尸体"）；赃物袋监听 `dropkey` 用 entitytracker 登记真键。[真键掉落](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L321)、[袋子登记](../../../raw/current/scripts/prefabs/klaus_sack.lua#L146-L156)
- **真键找回**：`klaussackkey` 组件 `SetTrueKey(true)` 时向世界推 `ms_restoreklaussackkey`（POPULATING 期间延后一帧），`klaussackspawner` 监听后回调袋子的 `OnDropKey` 登记——但**前提是场上有一只有效的赃物袋已登记**（`_sack ~= nil and _sack:IsValid()`），没有登记袋时事件被静默忽略，读档重建／模组生成的真键不会凭空挂袋。[组件侧](../../../raw/current/scripts/components/klaussackkey.lua#L23-L43)、[有效袋前提](../../../raw/current/scripts/components/klaussackspawner.lua#L166-L170)、[事件挂接](../../../raw/current/scripts/components/klaussackspawner.lua#L193-L196)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`klaussackkey` | 真假键判定字段（`truekey`）；构造自带 `klaussackkey` 标签 | 真键 `SetTrueKey(true)` 推 `ms_restoreklaussackkey` | [[reference/components/klaussackkey]]；[挂载](../../../raw/current/scripts/prefabs/deer_antler.lua#L52-L53) |
| 组件：`inventoryitem`／`inspectable`／`hauntable` | 可拾取、可检视、作祟弹开；浮水 med | 五件一致（真键多 `irreplaceable`） | [[reference/components/inventoryitem]]、[[reference/components/hauntable]]；[构造](../../../raw/current/scripts/prefabs/deer_antler.lua#L12-L58) |
| 目标组件：`klaussacklock`（klaus_sack） | `UseKey` 按返回三元 `(success, 提示键, 消耗)` 分流：真键被拒不扣、真键成功扣、假键（引怪与否视袋登记）都扣 | 主模拟；经对袋使用的物品动作进入（旧式 `key` 组件协议与此无关） | [[reference/components/klaussacklock]]；[袋端](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L127) |
| 关联组件：`klaussackspawner` | 监听 `ms_restoreklaussackkey` 把真键登记回袋 | 世界级（klaussackspawner 组件） | [[reference/components/klaussackspawner]]；[回调](../../../raw/current/scripts/components/klaussackspawner.lua#L166-L170) |
| 关联组件：`deerherdspawner` | 鹟鹿群时推 `queuegrowantler` 长角 | herd 内每头普通鹿 | [[reference/components/deerherdspawner]]；[队列](../../../raw/current/scripts/components/deerherdspawner.lua#L187-L193) |
| 关联 Prefab：`deer`／`klaus`／`deer_red`／`deer_blue` | 脱落来源、假键引出的克劳斯与其宝石鹿 | 普通鹿掉角；宝石鹿无角机制 | [[reference/prefabs/deer#普通鹿的季节与鹿角|无眼鹿与鹿角]]及[[reference/prefabs/deer#宝石鹿的主人和法阵|宝石鹿与主人]]；克劳斯本体 Wiki 待建；[鹿](../../../raw/current/scripts/prefabs/deer.lua#L68-L96)、[克劳斯](../../../raw/current/scripts/prefabs/klaus.lua#L302-L314) |
| 关联 Prefab：`klaus_sack`／`SGklaus` | 开袋宿主与真键掉落时间轴 | 解锁态死亡 27 帧抛真键 | [开袋](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L127)、[掉键](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L321) |
| 资源：`anim/deer_antler.zip` | 五件共用 bank/build，动画 `idle1~4` | 型号只进动画与 scrapbook | [资产](../../../raw/current/scripts/prefabs/deer_antler.lua#L2-L4) |

## 典型接入

### 给自定义物品接"赃物袋钥匙"语义

- 前提与选择：想让一件物品能被赃物袋识别，最小集是挂 `klaussackkey` 组件（组件构造自带 `klaussackkey` 标签）——袋端只认组件和 `truekey` 字段，不认 prefab 名。
- 生效与撤销：`SetTrueKey(false/nil)` 只是摘字段不摘标签；组件 `OnRemoveFromEntity` 才同步摘标签并取消登记任务。假钥匙被袋消耗后不返还。
- 原版依据：[袋端判定](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L55)、[组件标签生命周期](../../../raw/current/scripts/components/klaussackkey.lua#L10-L16)

```lua
-- 服务端物品构造内（主模拟段）
inst:AddComponent("klaussackkey")
inst.components.klaussackkey:SetTrueKey(false) -- 假钥匙：弹骨片并被消耗；袋未登记克劳斯与真键时才引出克劳斯
-- SetTrueKey(true) 则为真钥匙：袋未登记克劳斯时开袋拿货并被消耗，已登记克劳斯时被拒不扣
```

- 调整与验证：`klaussackkey` 组件全文件 [components/klaussackkey.lua](../../../raw/current/scripts/components/klaussackkey.lua#L1-L45)；示例按主模拟环境编写，未运行游戏。

## 常见陷阱与限制

- **定义文件是独立的 `deer_antler.lua`**：派发单曾提示"未必有独立文件"，实测存在且 5 个注册全在本文件；`deer.lua` 只声明依赖与动态拼名生成，不注册鹿角。[注册点](../../../raw/current/scripts/prefabs/deer_antler.lua#L63-L67)
- **三型号只是外观差异**：`deer_antler1/2/3` 组件与行为完全一致（型号只进动画与 scrapbook 条目），掉落哪个型号由鹿的 `hasantler` 随机值决定；写"型号影响开袋"类结论无依据。[工厂](../../../raw/current/scripts/prefabs/deer_antler.lua#L12-L58)
- **基础名 `deer_antler` 不该直接生成**：它是依赖链锚点（无 assets），游戏脚本没有任何生成路径；模组若 `SpawnPrefab("deer_antler")` 会得到一件无资产声明、行为同 `deer_antler1` 的物品——用三型号之一才是预期用法。[占位注册](../../../raw/current/scripts/prefabs/deer_antler.lua#L1-L10)
- **撞树要"活的树"，且判定分两步**：`ValidShedAntlerTarget` 要求目标非 `stump`、`workable:CanBeWorked()`——烧成炭/已砍完的树不出角；速度阈值是碰撞瞬间的速度平方 ≥ 60（即速度约 ≥ 7.75），两帧后 `OnShedAntler` 会对**同一目标重新验证一遍**再结算。脱角动画（`knockoffantler`）另有"鹿未死且 SG 非 busy"门槛，掉角本身不需要动画——写断言时把"是否掉角"挂在两帧后的对象条件上，别挂在动画状态上。[判定](../../../raw/current/scripts/prefabs/deer.lua#L68-L96)、[结算](../../../raw/current/scripts/prefabs/deer.lua#L77-L88)
- **真键与鹿角同名组件不同权**：两者都能"用"在赃物袋上，但别简化成"`truekey` 决定开袋还是引怪"——真键在场上已登记克劳斯时被拒且不扣，假键任何时候都弹骨片并被消耗、引怪与否看袋的登记状态（完整四结果见[赃物袋交互](#赃物袋交互)）；名字覆盖方向相反——鹿角统一显示"鹿角"，真钥匙显示"麋鹿茸"且不可替换（`irreplaceable`）。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L344844-L344847)、[真键名](../../../raw/current/scripts/languages/chinese_s.po#L347069-L347072)
- **鹿角没有配方与交易设定**：全库无 `deer_antler` 配方条目（grep 核过），获取只有撞树一条路；`deerantler` 标签当前无消费者，别按标签反向找用途。

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对赃物袋接收鹿角和真钥匙的用途入口。

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `deer_antler.lua` 全文（工厂与 5 注册）、`klaussackkey.lua`／`klaussacklock.lua` 全文、`klaus_sack.lua` 开袋段（真假键四例返回与登记查询）、`klaussackspawner.lua` 真键恢复段（有效袋前提）、`SGklaus.lua` 死亡掉键时间轴、`deer.lua` 角机制段（生长/碰撞/两帧结算/脱落/存档/注册清单）、`SGdeer.lua` 死亡时间轴与 growantler 状态、`deerherdspawner.lua` 队列行、po 名称键；"无 `SpawnPrefab("deer_antler")`、无配方、`deerantler` 标签无消费者"按全库 grep 核过。未覆盖：克劳斯战斗全流程、`klaussackloot` 出货表、鹿群迁移调度全貌。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
