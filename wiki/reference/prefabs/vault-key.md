---
title: "钥石（vault_key）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "圣殿钥匙试炼的终局任务物：从圣匣（Reliquary）上采下，生成即点亮 VAULT_KEY_FOUND 世界状态（标签为真时试炼重跑只开锻台分支，锻台显现且出口在册才开出口裂口）；自带持久小地图图标随持有状态切换；最终嵌进远古大门成为基石，终局仪式清位后重跑试炼可按同链重取。"
aliases: ["vault_key", "钥石", "Keystone", "宝库钥匙", "圣殿钥匙", "vault_key_icon"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_key.lua", "prefabs/vault_key_activator.lua", "prefabs/vault_key_trial.lua", "prefabs/atrium_gate.lua", "prefabs/charlie_hand.lua", "prefabs/vaultroom_defs.lua", "components/pickable.lua", "components/inventoryitem.lua", "components/container.lua", "components/stalkerinspectable.lua", "components/maprevealable.lua", "components/inventory.lua", "containers.lua", "ocean_util.lua", "prefabs/player_common.lua", "prefabs/teleportato.lua", "recipes.lua", "brains/stalkerbrain.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 钥石（vault_key）

## 快速判断

- 职责与适用：`prefabs/vault_key.lua` 一次注册 `vault_key`（钥匙物品本体）与 `vault_key_icon`（小地图图标）两个 Prefab；本页主注册 `vault_key`，类别是 item：可持有任务钥匙，无堆叠、无耐久，角色是圣殿（Vault，Rifts6/7）钥匙试炼的通关物与远古大门的基石。[注册](../../../raw/current/scripts/prefabs/vault_key.lua#L151-L152)、[工厂](../../../raw/current/scripts/prefabs/vault_key.lua#L65-L120)
- 优先使用：查"钥匙怎么拿"→[生成链](#生成链从圣匣上采下)；查"拿到钥匙后世界发生什么"→[世界状态标签](#世界状态标签-vaultkeyfound)；查"钥匙怎么嵌进大门"→[大门嵌石与查理之手](#大门嵌石与查理之手)；查"图标为何跟人走"→[图标与持有状态](#图标与持有状态)。
- 重要副作用：本体构造即 `WORLDSTATETAGS.SetTagEnabled("VAULT_KEY_FOUND", true)`；本体删除时连带删图标；持有期间图标改挂持有者并停探测。[L92](../../../raw/current/scripts/prefabs/vault_key.lua#L92)、[OnRemoveEntity](../../../raw/current/scripts/prefabs/vault_key.lua#L61-L63)
- 修改边界：钥匙试炼谜题、圣殿房间装配与大门仪式全链不在本页（只记钥匙侧接线）；客户端早退，玩法组件只在主模拟。[端分界](../../../raw/current/scripts/prefabs/vault_key.lua#L84-L88)
- 名称：简中 `STRINGS.NAMES.VAULT_KEY`＝"Keystone"／"钥石"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354025-L354027)）。工作名"宝库钥匙"不是显示名，只作检索别名；同家族各有官方名——脉冲基座（[VAULT_KEY_ACTIVATOR](../../../raw/current/scripts/languages/chinese_s.po#L354030-L354032)）、圣匣（[VAULT_KEY_PEDESTAL](../../../raw/current/scripts/languages/chinese_s.po#L354040-L354042)）、圣殿锻台（[VAULT_REFINER_PEDESTAL](../../../raw/current/scripts/languages/chinese_s.po#L354100-L354102)）。

## 注册与构造

`vault_key.lua` 一次返回 2 注册，首个实参 `vault_key` 为本页主注册，同文件 `vault_key_icon` 为其图标伴生注册：[注册区](../../../raw/current/scripts/prefabs/vault_key.lua#L151-L152)。

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `vault_key` | `fn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank/build `vault_key` 播 `idle` → 标签 `irreplaceable`＋`nonpotatable` → `MakeInventoryFloatable("med", .15, 0.7)` → `SetPristine` → 客户端早退 → 主模拟：`scrapbook_adddeps={atrium_gate}`、置世界状态标签 → `inventoryitem`／`inspectable`／`tradable`／`stalkerinspectable` → `MakeHauntableLaunch` → 生成 `vault_key_icon` 子实体并接 `onputininventory`／`ondropped` → `OnRemoveEntity` 删图标 | 钥匙本体：无 `stackable`；漂浮参数 med／.15／0.7；作祟只弹飞；采集册条目 deps 引 `atrium_gate`（[scrapbookdata](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1659)、[adddeps](../../../raw/current/scripts/prefabs/vault_key.lua#L90)） |
| `vault_key_icon` | `iconfn`：Transform／MiniMapEntity／Network → 图标 `vault_key.png`、优先级 15、`SetDrawOverFogOfWar(true)` → 标签 `CLASSIFIED` → `SetPristine` → 客户端早退 → 主模拟 `maprevealable`（`AddRevealSource(inst, "nightmaretracker")`＋图标优先级 15）、`persists = false` | 图标由本体生成并 `SetParent`，`OnRemoveEntity` 同删；读档由本体重建，不独立存档（[iconfn](../../../raw/current/scripts/prefabs/vault_key.lua#L122-L149)、[生成](../../../raw/current/scripts/prefabs/vault_key.lua#L112-L115)） |

## 生成链：从圣匣上采下

| 环节 | 机制 | 证据 |
|---|---|---|
| 唯一世界生成点 | 试炼谜题进度 8/8 才走 `RevealKey`：托盘上没有站在位的站点（`pedestal.activator == nil`）才读世界标签——`VAULT_KEY_FOUND` 未点亮 → `OpenPlate("vault_key_pedestal")` 弹出圣匣，已点亮 → 开锻台；非装载期有 1 秒常规延时（`DoTaskInTime`），装载期（POPULATING）立即执行 | [RevealKey](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L41)、[进度与延时](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L53-L71) |
| 圣匣与钥石采收 | 圣匣 `pickable:SetUp("vault_key", 1000000)`，随后显式 `Pause`。采下时产钥石本体，因为组件仍在暂停状态，采收不会安排重生计时。`stalkerinspectable` 用 `vault_key` 作为远古织影者 NPC 的检视键 | [圣匣接线](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L309-L315)、[采收与计时条件](../../../raw/current/scripts/components/pickable.lua#L551-L568) |
| 采集瞬间生成 | `Pickable:Pick` → `SpawnProductLoot` → `SpawnPrefab(self.product)` 构造钥匙并**尝试**入袋：采集方带 `inventory` 组件走 `GiveItem`（有空位入包，满格可占主动物品栏、占不了则 `DropItem` 落在玩家附近），无 `inventory` 则落在采收点——落地两种走不到 `onputininventory`；钥匙实体在采集时才构造，构造即点亮世界状态标签 | [SpawnProductLoot](../../../raw/current/scripts/components/pickable.lua#L450-L518)、[入袋与落地分支](../../../raw/current/scripts/components/pickable.lua#L504-L512)、[满格落地](../../../raw/current/scripts/components/inventory.lua#L1175-L1212)、[Pick](../../../raw/current/scripts/components/pickable.lua#L535-L551) |
| 采后基座转[[reference/prefabs/vault_refiner_pedestal#圣匣与锻台的更换|圣殿锻台]] | `pedestal_OnKeyTaken`（`onpickedfn`）停拾取并播基座消失动画，动画结束 `OpenPlate("vault_refiner_pedestal")`；试炼侧 `CheckChasm` 须托盘当前开板是锻台**且**出口实体在册才 `Open` 出口 `vault_key_exit`——监听锻台显现事件触发，读档后处理也补检一次 | [OnKeyTaken](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L217-L240)、[CheckChasm](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L43-L51)、[触发与读档补检](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L377-L379) |

## 世界状态标签 VAULT_KEY_FOUND

`WORLDSTATETAGS.DeclareTag("VAULT_KEY_FOUND")`（[声明](../../../raw/current/scripts/mainfunctions.lua#L2416)）。写点三处：钥匙构造（[L92](../../../raw/current/scripts/prefabs/vault_key.lua#L92)）、大门嵌石 `SocketVaultKey`（[L243](../../../raw/current/scripts/prefabs/atrium_gate.lua#L243)）、大门终局仪式销毁嵌石 `DestroyVaultKey` 置回 false（[L269-L276](../../../raw/current/scripts/prefabs/atrium_gate.lua#L269-L276)、[调用点](../../../raw/current/scripts/prefabs/atrium_gate.lua#L822)）。读点一处：试炼 `RevealKey` 的托盘分支（[L35](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L35)）。该标签还作为世界进度过滤项暴露到服务器列表 UI（[strings](../../../raw/current/scripts/strings.lua#L12860) "The Keystone is found."）。

## 大门嵌石与查理之手

| 环节 | 机制 | 证据 |
|---|---|---|
| 交易拒绝 | 大门 `ItemTradeTest`：`vault_key` → `CANTSOCKETVAULTKEY`，只有 `atrium_key` 能直接交给大门 | [ItemTradeTest](../../../raw/current/scripts/prefabs/atrium_gate.lua#L177-L186) |
| 就近基石 | `FindKeyStone` 在门旁 `KEYSTONE_RADIUS` 内找带 `irreplaceable` 的 `vault_key` 实体；门已修好、未嵌钥石且未失稳时召出/维持 `charlie_hand_keystone`，钥匙消失则查理之手离开 | [半径与查找](../../../raw/current/scripts/prefabs/atrium_gate.lua#L632-L645)、[维持](../../../raw/current/scripts/prefabs/atrium_gate.lua#L647-L666) |
| 施工配方 | `charlie_hand_keystone` 的 `CONSTRUCTION_PLANS` 运行期改写：门通电（atrium key 已嵌）后只需 `vault_key`×1，否则 `atrium_key`＋`vault_key` 各 1 | [计划改写](../../../raw/current/scripts/prefabs/charlie_hand.lua#L301-L306)、[默认配方](../../../raw/current/scripts/recipes.lua#L1562) |
| 嵌入 | 仪式 `StartSocketingGateWithDelay` 延时调 `SocketVaultKey`：`vault_key_socketed=true`、门显示 KEY、再置 `VAULT_KEY_FOUND` | [延迟嵌石](../../../raw/current/scripts/components/charliecutscene.lua#L448-L451)、[SocketVaultKey](../../../raw/current/scripts/prefabs/atrium_gate.lua#L242-L267) |

## 图标与持有状态

本体经图标转发的 `onputininventory`→`topocket`、`ondropped`→`toground` 切换（[接线](../../../raw/current/scripts/prefabs/vault_key.lua#L114-L115)）：

- `topocket`：必要时监听容器实体的 `onputininventory`／`ondropped`／`onremove`（跨容器跟随），把 `GrandOwner` 记入 `_owner`，图标改挂持有者、`MiniMapEntity:SetRestriction("nightmaretracker")`、`maprevealable:Stop()`（[topocket](../../../raw/current/scripts/prefabs/vault_key.lua#L39-L51)）。
- `toground`：解除容器监听、清 `_owner`，图标挂回本体、限制清空、`maprevealable:Start()`（[toground](../../../raw/current/scripts/prefabs/vault_key.lua#L53-L59)）。

`Start`／`Stop` 是 `maprevealable` 公开方法（[组件](../../../raw/current/scripts/components/maprevealable.lua#L247-L262)）；restriction 的可见性判定在引擎侧 MiniMapEntity，脚本内只见传参，本页未展开。

## 典型接入

### 给拾取钥石的玩家发提示

- 前提与选择：服务端 `AddPrefabPostInit("vault_key")` 复用本体已有的 `onputininventory` 事件，不改工厂结构。该事件在钥匙**直接进入**某个容器时触发——进玩家背包、满格占主动物品栏、放进箱子都算；装着钥匙的箱子/背包自己被拾取或转手时**不**触发（此时内容物收到的是 `onownerputininventory`，原版图标的嵌套跟随靠本体对容器实体的额外监听，见[图标与持有状态](#图标与持有状态)）。
- 生效与撤销：钥匙直接入袋才触发；满格被 `DropItem` 落地、无 `inventory` 的采集者把它留在采收点这两种走落地路径，不触发本事件。实体删除随监听清理，无额外注销。

```lua
-- modmain.lua（服务端）
AddPrefabPostInit("vault_key", function(inst)
    if GLOBAL.TheWorld.ismastersim then
        inst:ListenForEvent("onputininventory", function(inst, owner)
            local player = owner ~= nil
                and owner.components.inventoryitem ~= nil
                and owner.components.inventoryitem:GetGrandOwner()
                or owner
            if player ~= nil and player:HasTag("player") and player.components.talker ~= nil then
                player.components.talker:Say("拿到钥石了。")
            end
        end)
    end
end)
```

- 调整与验证：`owner` 是直接容器（可能是背包外的箱子），要"最终持有者"需再取 `GetGrandOwner()`（同 `topocket` 取法）；`HasTag("player")` 显式把提示限到玩家（`talker` 组件本身不是玩家判据）。要追踪容器转手需像 `topocket` 那样对容器实体另挂 `onputininventory`／`ondropped` 监听（[storeincontainer](../../../raw/current/scripts/prefabs/vault_key.lua#L21-L49)）；示例只做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **名称。** 钥石、圣匣、脉冲基座和[[reference/prefabs/vault_refiner_pedestal|圣殿锻台]]各有简中名。圣匣的玩家检视接 `inspectable`；远古织影者 NPC 从 `stalkerinspectable` 取 `vault_key` 作为对话键。[圣匣的两套组件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L305-L317) · [NPC 对话消费者](../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509)
- **边界：`irreplaceable` 是"点式"保护。** 已核验消费端：多数生物不偷不拾（CANT_TAGS）、打包容器拒绝（[containers](../../../raw/current/scripts/containers.lua#L475)）、玩家 despawn 改为丢弃（[player_common](../../../raw/current/scripts/prefabs/player_common.lua#L1463)）、落水豁免（[ocean_util](../../../raw/current/scripts/ocean_util.lua#L236-L237)）；不阻止主动删除，也不覆盖未列出的新消费端。
- **边界：`nonpotatable` 的"烧毁"消费未闭合，另有一处容器门禁。** 烧毁消费端 `Inventory:BurnNonpotatableInContainer`（[inventory](../../../raw/current/scripts/components/inventory.lua#L1968-L1978)）在本版无调用方；本 build 实际读取该标签的是 `teleportato_base` 容器的入格测试（[containers](../../../raw/current/scripts/containers.lua#L1133-L1135)、[注册](../../../raw/current/scripts/prefabs/teleportato.lua#L288)，DS 遗留内容），锅的拒绝走 `cooking.IsCookingIngredient` 不经本标签（[cookpot](../../../raw/current/scripts/containers.lua#L373-L374)）——不能据标签断言"入锅必烧"。
- **边界：世界状态标签基本不可逆。** 钥匙构造即置 `VAULT_KEY_FOUND=true`，此后试炼房托盘直接开锻台分支；删钥匙实体不撤标签，只有终局仪式 `DestroyVaultKey` 回写 false。
- **边界：没有静默补发，重取须凑齐三个条件。** 本版 `SpawnPrefab("vault_key")` 字面全域 0 命中，世界生成入口只有圣匣 pickable 产品链（对比 atrium_key 有 Destabilize 补发）。①持有物单纯丢失或被销毁而 `VAULT_KEY_FOUND` 仍为真：试炼重跑只会开锻台分支，不出钥匙；②标签由终局仪式清位——仪式回调销毁嵌石并回写 false（[仪式回调](../../../raw/current/scripts/prefabs/atrium_gate.lua#L808-L826)、[DestroyVaultKey](../../../raw/current/scripts/prefabs/atrium_gate.lua#L269-L276)）——之后 key1 房间每次装配都新生成试炼宿主，谜题重做到 8/8 才重跑揭示（[key1 布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213)）；③托盘恰为空时按假标签重新开圣匣，钥匙走同一圣匣产品链再生成——装载期立即执行、普通路径 1 秒延时，不是清位后自动发物。
- **边界：`stalkerinspectable` 是给"复活的骨架"看的。** stalker 挑选带该组件且未"看过"的对象驻足吐槽（[stalkerbrain](../../../raw/current/scripts/brains/stalkerbrain.lua#L371-L375)），对钥匙玩法无影响。

## 验证记录

- 源码审阅：2026-11-17，Steam buildid 26474873；2026-11-19 复检补验试炼重跑链（`vault_key_trial.lua` 的 RevealKey 托盘分支、POPULATING／1 秒延时与 CheckChasm 触发点、`vaultroom_defs.lua` key1 布局重装试炼宿主、`atrium_gate.lua` 仪式回调清位）与采集入袋／落地分支（`pickable.lua` SpawnProductLoot、`inventory.lua` GiveItem 满格落地、`inventoryitem.lua`／`container.lua` 入格事件语义）。`vault_key.lua` 153 行全文；`vault_key_trial.lua`（RevealKey／CheckChasm／进度）、`vault_key_activator.lua`（圣匣 pickable 与 OnKeyTaken）、`atrium_gate.lua`（交易校验／嵌石／基石查找／仪式销毁）、`charlie_hand.lua`（施工计划改写）、`pickable.lua`（产品生成时点）、`maprevealable.lua`／`stalkerinspectable.lua`／`stalkerbrain.lua`（组件与消费端）、`irreplaceable`／`nonpotatable` 消费端（containers／player_common／ocean_util／inventory／teleportato）、配方与简中译名检索已核验。`SpawnPrefab("vault_key")` 字面全域 0 命中——产品名经 `pickable:SetUp("vault_key", ...)` 动态传入，世界生成入口唯一（圣匣产品链）。未覆盖：钥匙试炼谜题全链、大门仪式全流程、restriction 的引擎侧语义。
- 定向源码审阅（2026-11-21，Steam build `26474873`）。核对圣匣暂停再生、玩家与远古织影者的检视入口、取钥后换台与裂口接线。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 圣殿任务物：[[reference/prefabs/vault-teleporter]]（圣殿路标——断链修复与未精炼宝珠链）、[[reference/prefabs/vault-relics]]（圣殿遗物与戍卫塔零件）、[[reference/prefabs/vault-orb]]（未精炼宝珠）、[[reference/prefabs/atrium-key]]（同构图标机制的远古钥匙）
- 组件：[[reference/components/maprevealable]]
- 圣殿锻台配方参见 [[reference/prefabs/vault-pillar-guard#从套装到休眠塔|戍卫塔套装与施工流程]]。

返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
