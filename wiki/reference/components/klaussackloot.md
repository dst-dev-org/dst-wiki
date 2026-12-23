---
title: "klaussackloot"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界级克劳斯袋战利品抽取器：预 roll 四组奖励与冬日盛宴追加，供开袋动作一次性取走并自动重掷。"
aliases: ["克劳斯袋战利品", "克劳斯战利品抽取", "klaussackloot"]
tags: [component, loot]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["components/klaussackloot.lua", "prefabs/klaus_sack.lua", "prefabs/world.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# klaussackloot

## 快速判断

- 职责与适用：挂在 TheWorld 上的战利品抽取器（prefabs/world.lua:576）；`klaus_sack` 被真钥匙打开时按组取走奖励（prefabs/klaus_sack.lua:66）。构造时即 roll 一次（components/klaussackloot.lua:65）。
- 优先使用：取一份成组战利品→`GetLoot()`；自定义发放复用同样走 `GetLoot()`，元素格式见下表。
- 重要副作用：`GetLoot()` 返回前重掷全部奖励表（components/klaussackloot.lua:151），重新抽取仍可能得到相同组合。
- 修改边界：纯服务器数据组件，无网络字段；两张 loot 表整体随实体存读（components/klaussackloot.lua:156-169）。

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `AddGiantLootPrefabs` | `global (prefabs: table) -> nil` | require 本组件即注入的全局函数；遍历三池，字符串原样追加，数量项只取第一位 prefab 名加入依赖列表（components/klaussackloot.lua:36-60，消费 prefabs/klaus_sack.lua:27-28）。 |
| `GetLoot` | `() -> table` | 冬日盛宴激活时先追加 `wintersfeast_loot` 两组，再附 `loot` 四组；随后重掷。components/klaussackloot.lua:139-154 |
| `RollKlausLoot` | `() -> nil` | 生成四组：`amulet+goldnugget+charcoal 补足 3-4 件`、50% amulet 变体、10% `krampus_sack` 变体、giant loot 组（首池六选一，另有 50% 概率从第二池取一，第三池八选二不重复）。components/klaussackloot.lua:1-34、76-137 |
| `loot` 元素格式 | `string \| {prefab, count}` | 字符串直接生成。第三池的 `{"goose_feather", 5}` 与冬日盛宴的 `{"winter_food1", 4}` 一样，`DropBundle` 按首项生成，再按第二项设堆叠，要求产物有 stackable（components/klaussackloot.lua:24-34、95-100，prefabs/klaus_sack.lua:34-42）。 |

新抽取的首池移除 `mandrake`，加入 `armor_rocky` 和 `bat_bosscorpsehat`。第三池移除 `tallbirdegg`，抽中羽毛的概率为 2/8，命中给一叠 5 根。读档时 `OnLoad` 用已存两表覆盖构造时的抽取结果，旧档下次开袋仍可能拿到旧池物品（components/klaussackloot.lua:1-34、127-169）。

## 典型接入

### 复用克劳斯袋战利品发放（服务器）

- 前提与选择：世界 prefab 上组件常驻，直接读 `TheWorld.components.klaussackloot`，无需自建实例。
- 生效与撤销：`GetLoot()` 每次调用重掷并返回新表；组件无清理边界。

```lua
-- modmain.lua（服务器）：把一份克劳斯袋战利品发给玩家
local function GiveKlausLoot(doer)
    local mgr = TheWorld.components.klaussackloot
    if mgr == nil or doer.components.inventory == nil then
        return
    end
    for _, items in ipairs(mgr:GetLoot()) do
        for _, entry in ipairs(items) do
            local prefab = type(entry) == "table" and entry[1] or entry
            local count = type(entry) == "table" and entry[2] or 1
            local item = SpawnPrefab(prefab)
            if item ~= nil then
                if count > 1 and item.components.stackable ~= nil then
                    item.components.stackable:SetStackSize(count)
                end
                doer.components.inventory:GiveItem(item)
            end
        end
    end
end
```

- 调整与验证：冬盛宴判定用 `IsSpecialEventActive(SPECIAL_EVENTS.WINTERS_FEAST)`（components/klaussackloot.lua:141），测试时可临时改为始终追加。

## 常见陷阱与限制

- `GetLoot()` 是"取走即重掷"语义；已返回的表不受下次重掷影响，同一实例上二次调用会取走为下一次开袋预抽的奖励。
- 钥匙判定、锁组件移除与袋子自毁流程在 klaus_sack 与 [[reference/components/klaussackkey]]、[[reference/components/klaussacklock]] 侧维护，本组件不处理钥匙逻辑。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。新抽首池六选一，第三池八选二，羽毛命中给五根。依赖表只收名称，旧档保留预抽奖励。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 158 行；核验挂载（prefabs/world.lua:576）、消费（prefabs/klaus_sack.lua:27-28、:66）与 loot 元素双格式（prefabs/klaus_sack.lua:33-38）。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。

## 相关链接

- [[reference/components/klaussackkey]]、[[reference/components/klaussacklock]]。
