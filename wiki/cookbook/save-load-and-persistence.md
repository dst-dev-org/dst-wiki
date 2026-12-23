---
title: 存档读写、实体引用恢复与玩家跨分片迁移
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用世界组件在读档后找回本分片最后建造的箱子，用玩家组件保存随会话迁移的建造次数，区分缺失引用、旧档和换角。
aliases: [世界组件存档, GUID 引用恢复, OnLoadPostPass, 玩家数据进洞, 换角保留数据, 存档缺省值, save-load-and-persistence]
tags: [cookbook, modding, component, lifecycle, event, data, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - modutil.lua
  - modindex.lua
  - main.lua
  - class.lua
  - mainfunctions.lua
  - entityscript.lua
  - gamelogic.lua
  - networking.lua
  - recipe.lua
  - recipes.lua
  - components/builder.lua
  - components/worldmigrator.lua
  - components/playerspawner.lua
  - components/seamlessplayerswapper.lua
  - prefabs/world.lua
  - prefabs/forest.lua
  - prefabs/cave.lua
  - prefabs/treasurechest.lua
  - prefabs/player_common.lua
  - prefabs/multiplayer_portal.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 存档读写、实体引用恢复与玩家跨分片迁移

## 适用条件

在普通生存世界，玩家每建一个箱子（`treasurechest`），希望重启后仍能找到它，并能在进洞后接着累计自己的建造次数。先按**谁应该带走数据**拆成两份。示例只在主模拟写入和打印，客户端没有显示面板。[箱子译名](../../raw/current/scripts/languages/chinese_s.po#L353365-L353367) [服务器存档入口](../../raw/current/scripts/mainfunctions.lua#L1098-L1107)

| 数据 | 放在哪里 | 测试时应看到什么 |
|---|---|---|
| 本分片所有玩家最近一次建箱事件的目标 | 世界组件，随 `save.map.persistdata` 存目标旧 ID，并交出引用列表 | 地表与洞穴各记一个。后建的替换前一个，目标被移除即清空，不回退找更早的箱子。[世界数据](../../raw/current/scripts/mainfunctions.lua#L1147-L1167) |
| 单个玩家累计触发的建箱次数 | 玩家组件，只存数字 | 目标分片恢复同一玩家会话时可接续。换角另有数据通道，本例不接。拆箱不减次数。[会话序列化](../../raw/current/scripts/networking.lua#L303-L318) [恢复入口](../../raw/current/scripts/mainfunctions.lua#L2120-L2125) |

## 最小 demo

### 挂载两个组件

沿用 [[cookbook/mod-starter#最小-demo|模组起步文件]]，在已有 `modinfo.lua` 中保留其他元信息，设 `client_only_mod = false`、`all_clients_require_mod = true`，让参与端装同一份代码；各分片都启用。无需额外 Prefab 或美术资源。发布前统一替换 `my_mod_` 前缀，组件文件名、挂载名和访问键须一致，发版后改名还要迁移旧存档键。[标志](../../raw/current/scripts/modindex.lua#L684-L685) [远端启用](../../raw/current/scripts/networking.lua#L347-L355) [组件按键保存](../../raw/current/scripts/entityscript.lua#L1939-L1945)

在 `modmain.lua` 顶层登记。地表和洞穴都经 `MakeWorld` 将实例的预制体名（`inst.prefab`）设为 `world`。`SpawnPrefabFromSim` 先用 `inst.prefab or name` 查找按名回调，若 `inst.prefab` 与请求名 `name` 不同，再按 `name` 查一次。显示名字段 `inst.name` 不参与查表。用 `ismastersim` 覆盖各分片主模拟，若再要求 `ismastershard` 就会漏掉次分片。玩家回调按 `player` 标签筛选，等回调执行时再读世界。[地表](../../raw/current/scripts/prefabs/forest.lua#L748) [洞穴](../../raw/current/scripts/prefabs/cave.lua#L584) [世界标志](../../raw/current/scripts/prefabs/world.lua#L426-L431) [设名](../../raw/current/scripts/prefabs/world.lua#L555) [预制体名与显示名](../../raw/current/scripts/entityscript.lua#L840-L844) [请求名](../../raw/current/scripts/mainfunctions.lua#L373-L377) [登记](../../raw/current/scripts/modutil.lua#L586-L599) [派发](../../raw/current/scripts/mainfunctions.lua#L387-L411) [玩家标签](../../raw/current/scripts/prefabs/player_common.lua#L2453)

```lua
AddPrefabPostInit("world", function(inst)
    if inst.ismastersim and inst.components.my_mod_lastchest == nil then
        inst:AddComponent("my_mod_lastchest")
    end
end)

AddPlayerPostInit(function(inst)
    if GLOBAL.TheWorld.ismastersim and inst.components.my_mod_chestcount == nil then
        inst:AddComponent("my_mod_chestcount")
    end
end)
```

以下两个文件各返回一个类。`AddComponent` 按 `components/名称` 加载模块并把宿主传给构造器。组件文件直接用游戏全局 `Class`、`TheWorld`；入口里的 `GLOBAL` 属于模组环境。[入口与搜索路径](../../raw/current/scripts/mods.lua#L526-L545) [环境](../../raw/current/scripts/mods.lua#L289-L298) [模块加载](../../raw/current/scripts/main.lua#L129-L145) [组件加载](../../raw/current/scripts/entityscript.lua#L52-L59) [实例化](../../raw/current/scripts/entityscript.lua#L648-L656) [类构造](../../raw/current/scripts/class.lua#L181-L197)

### 世界记录最后一个箱子

新建 `scripts/components/my_mod_lastchest.lua`。运行时持有实体，保存时才取当前 GUID。换目标先解绑旧来源；同一轮事件派发会复制回调列表，所以移除回调还要确认来源仍是当前目标。[监听与解绑](../../raw/current/scripts/entityscript.lua#L1214-L1256) [派发参数](../../raw/current/scripts/entityscript.lua#L1312-L1326) [移除事件](../../raw/current/scripts/entityscript.lua#L1738-L1754)

```lua
local LastChest = Class(function(self, inst)
    self.inst = inst
    self.target = nil
    self.onremoved = function(source)
        if self.target == source then
            self:SetTarget(nil)
            print("my_mod_lastchest cleared")
        end
    end
end)

local function eligible(inst)
    return inst ~= nil and inst:IsValid() and inst.prefab == "treasurechest"
        and inst.persists and inst.Transform ~= nil and inst.entity:GetParent() == nil
end

function LastChest:SetTarget(inst)
    if self.target ~= nil then
        self.inst:RemoveEventCallback("onremove", self.onremoved, self.target)
    end
    self.target = nil
    if eligible(inst) then
        self.target = inst
        self.inst:ListenForEvent("onremove", self.onremoved, inst)
    end
end

function LastChest:OnSave()
    if eligible(self.target) then
        local id = self.target.GUID
        return { chest = id }, { id }
    end
end

function LastChest:OnLoad(data)
    self:SetTarget(nil)
end

function LastChest:LoadPostPass(newents, data)
    local id = type(data) == "table" and data.chest or nil
    local entry = type(id) == "number" and newents and newents[id] or nil
    self:SetTarget(entry and entry.entity)
    print("my_mod_lastchest restored", id, self.target and self.target.GUID)
end

function LastChest:OnRemoveFromEntity()
    self:SetTarget(nil)
end

return LastChest
```

**两个返回值各有用途。** 第一项告诉组件要找哪个旧 ID，第二项 `refs` 让世界保存逻辑为目标记录补 `id`。只给 `refs` 不会把目标塞进存档。原版遍历有效、允许持久化、有 Prefab 与 Transform、无实体父节点的对象；找不到对应记录时只打印 `Missing reference`。只存第一项又可能偶然成功，因为别处也可能为同一目标登记引用。[GUID 来源](../../raw/current/scripts/entityscript.lua#L219-L222) [有效性](../../raw/current/scripts/entityscript.lua#L1807-L1808) [世界实体筛选及引用收集](../../raw/current/scripts/mainfunctions.lua#L1117-L1129) [补 ID](../../raw/current/scripts/mainfunctions.lua#L1211-L1216)

**分两次恢复。** 世界先收到 `SetPersistData`，这时箱子可能还没生成。随后 `SpawnSaveRecord` 为成功生成的记录登记 `newents[旧 ID] = { entity = 新实体, data = 记录数据 }`，无 ID 时用新实体本身作键。普通实体后处理结束才到世界后处理。用旧 ID 查这次读档的映射，取 `.entity` 后重新监听；下次保存取它现在的 GUID。[世界加载前段](../../raw/current/scripts/gamelogic.lua#L579-L580) [登记映射](../../raw/current/scripts/mainfunctions.lua#L464-L503) [后处理顺序](../../raw/current/scripts/gamelogic.lua#L613-L629)

### 玩家记录建箱次数

新建 `scripts/components/my_mod_chestcount.lua`。只听玩家本人收到的 `buildstructure`。原版配方按名称生成箱子，建造者在放好建筑后发事件，数据的 `item` 是产物。不要又在原型机上累计同一事件。计数按事件次数计算，不扫描已有箱子。[玩家建造组件](../../raw/current/scripts/prefabs/player_common.lua#L2776) [配方](../../raw/current/scripts/recipes.lua#L560) [产品参数](../../raw/current/scripts/recipe.lua#L229-L231) [默认产品](../../raw/current/scripts/recipe.lua#L98) [生成分支](../../raw/current/scripts/components/builder.lua#L723-L728) [事件](../../raw/current/scripts/components/builder.lua#L817-L825) [箱子工厂](../../raw/current/scripts/prefabs/treasurechest.lua#L180-L191) [注册](../../raw/current/scripts/prefabs/treasurechest.lua#L766)

```lua
local ChestCount = Class(function(self, inst)
    self.inst = inst
    self.count = 0
    self.onbuild = function(player, data)
        local chest = data and data.item
        if chest and chest:IsValid() and chest.prefab == "treasurechest" then
            self.count = self.count + 1
            local tracker = TheWorld.components.my_mod_lastchest
            if tracker then
                tracker:SetTarget(chest)
            end
            print("my_mod_chestcount built", player.GUID, self.count, chest.GUID)
        end
    end
    inst:ListenForEvent("buildstructure", self.onbuild)
end)

function ChestCount:OnSave()
    return { count = self.count }
end

function ChestCount:OnLoad(data)
    local n = type(data) == "table" and data.count or nil
    self.count = 0
    if type(n) == "number" and n >= 0 and n % 1 == 0 then
        self.count = n
    end
    print("my_mod_chestcount loaded", self.inst.GUID, self.count)
end

function ChestCount:OnRemoveFromEntity()
    self.inst:RemoveEventCallback("buildstructure", self.onbuild)
end

return ChestCount
```

**旧档分两种。** 完全没有组件键时，加载循环不会为它调 `OnLoad` 或 `LoadPostPass`，所以构造时就设零或空目标。已有条目但缺字段时，本例仍回到默认值。只接受非负整数，写回时保留零。若以后加布尔选项，单独检测 `nil`，保留明确的 `false`。组件返回的空数据表不会写入，不能靠它保证加载回调。[保存筛选](../../raw/current/scripts/entityscript.lua#L1936-L1954) [按存档键派发](../../raw/current/scripts/entityscript.lua#L1972-L1983) [加载分派](../../raw/current/scripts/entityscript.lua#L1996-L2021)

## 按需求扩展

### 改为自己 Prefab 的存档钩子

| 阶段 | 组件方法 | 实体字段回调 |
|---|---|---|
| 保存 | `component:OnSave()` 返回数据表、可选引用列表 | `inst.OnSave(inst, data)` 在组件之后写入整份表的独有键，返回引用列表。不要把组件的双返回值原样交给实体。[保存顺序](../../raw/current/scripts/entityscript.lua#L1936-L1969) |
| 加载 | `component:OnLoad(value, newents)` 接收自己那一项 | `inst.OnLoad(inst, data, newents)` 在组件之后接收整表，允许缺数据；实体预加载更早。此时映射可能不全或未传。[加载顺序](../../raw/current/scripts/entityscript.lua#L1987-L2021) |
| 关系恢复 | `component:LoadPostPass(newents, value)` | `inst.OnLoadPostPass(inst, newents, data)` 在组件后执行。只在调用方实际安排后处理时使用。[分派](../../raw/current/scripts/entityscript.lua#L1972-L1984) |

给已有对象加功能优先用独立组件。若必须接管回调，保留原回调和旧引用列表，参见 [[cookbook/postinit-and-mod-hooks#最小-demo|方法包装与清理]]。需要普通实体之间的实例，见 [[reference/mechanisms/network-state/saved-entity-reference-rebind#世界载入分两步恢复对象和关系|两个地面实体的重绑]]。

### 区分进洞与换角

1. **离开来源分片。** 玩家有目标分片且未在退场时，门户向世界发 `ms_playerdespawnandmigrate`。退场回调走保留会话分支，执行 `OnDespawn`，填写 `migration`，再序列化、移除并请求 `StartMigration`。玩家本体不按普通世界实体保存；会话取 `GetSaveRecord` 的第一返回值，忽略引用列表。[激活](../../raw/current/scripts/components/worldmigrator.lua#L198-L210) [监听](../../raw/current/scripts/components/playerspawner.lua#L211-L213) [退场](../../raw/current/scripts/components/playerspawner.lua#L134-L157) [移除顺序](../../raw/current/scripts/components/playerspawner.lua#L81-L102) [玩家标志](../../raw/current/scripts/prefabs/player_common.lua#L2623) [保存迁移字段](../../raw/current/scripts/prefabs/player_common.lua#L1213-L1217) [记录与引用](../../raw/current/scripts/entityscript.lua#L312-L315) [会话取值](../../raw/current/scripts/networking.lua#L303-L318)
2. **恢复目标会话。** 若引擎在目标服务器调用 `ResumeExistingUserSession` 且能找到玩家，先交给 `SetPersistData(data.data or {})`，再处理落点。此入口未传世界的 `newents`。来源与当前分片不同才走迁移落点分支，处理后清掉临时字段。因此只让数字随人走。若要跨分片共享世界进度，另定权威分片、业务键和更新协议，不能用旧 GUID 远程寻址。[恢复](../../raw/current/scripts/mainfunctions.lua#L2120-L2139) [玩家预加载](../../raw/current/scripts/prefabs/player_common.lua#L1255-L1258) [落点与清理](../../raw/current/scripts/components/playerspawner.lua#L238-L262) 随身物品另见 [[reference/mechanisms/network-state/axe-durability-shard-migration#洞穴主模拟用收到的记录重建斧头|洞穴重建主栏记录]]。
3. **重选角色。** `SaveForReroll` 选取年龄、建造等指定数据，还会移除遍历到的诅咒物品，不要拿来预览存档。门户按用户存表，非洞穴分支监听新玩家生成并按条件调 `LoadForReroll`。本例计数不在原版名单内。若要继承，成对扩展两端回调，给旧返回表追加独有键、在新角色组件就绪后还原，并考虑无缝换角也调用这对方法。[玩家挂接](../../raw/current/scripts/prefabs/player_common.lua#L2952-L2954) [重选保存](../../raw/current/scripts/prefabs/player_common.lua#L1837-L1862) [重选恢复](../../raw/current/scripts/prefabs/player_common.lua#L1865-L1890) [门户交接](../../raw/current/scripts/prefabs/multiplayer_portal.lua#L387-L419) [无缝换角](../../raw/current/scripts/components/seamlessplayerswapper.lua#L58-L65)

## 边界与验证

- **验证重绑。** 在测试世界同一玩家依次建 A、B 两个普通箱子，查主模拟 `built` 日志中的次数和箱子 ID。拆 A 不应清空 B。保存重启，查 `restored` 的旧 ID 是否对应 B，随后拆 B 应打印 `cleared`。重启前后数字恰好相同也不能据此推断 GUID 稳定。清空后再存读，缺世界组件数据时不会打印该组件的恢复日志。[普通箱子拆除](../../raw/current/scripts/prefabs/treasurechest.lua#L49-L60) [拆除挂接](../../raw/current/scripts/prefabs/treasurechest.lua#L159-L165)
- **验证迁移。** 用另一份存档保留地表箱子，进洞后核对同一玩家的 `loaded` 和下一次 `built`。洞穴建箱应接续次数，地表目标应保持不变。另以第二名玩家、无组件的旧存档及换角分别检查起始值。
- **撤销。** 单独移除组件时由 `OnRemoveFromEntity` 解绑；整实体移除会清理其事件监听。彻底停用需撤下登记并重启各分片，先备份世界和玩家会话。本例不设自动补组件标志，停用后重存不能指望恢复旧键。[单独移除](../../raw/current/scripts/entityscript.lua#L670-L684) [实体移除](../../raw/current/scripts/entityscript.lua#L1747-L1759) [条件补挂](../../raw/current/scripts/entityscript.lua#L1987-L2014)

核验范围为 Steam buildid `26797476` 的组件加载、建造事件、世界保存与重绑、玩家会话及换角 Lua 分支。未覆盖引擎内部的分片传输、失败重试和多模组改写，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
