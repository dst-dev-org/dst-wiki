---
title: "mightygym"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "沃尔夫冈健身器（mighty_gym）的器械逻辑：双槽配重装载与换片、入/出健身房的状态交换与动画同步，把配重换算成体格收益。"
aliases: ["mightygym", "健身器", "mighty gym", "举重台", "健身房"]
tags: [component, building, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["components/mightygym.lua", "prefabs/mighty_gym.lua", "components/mightiness.lua", "components/strongman.lua", "tuning.lua", "stategraphs/SGwilson_gymstates.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# mightygym

## 快速判断

- 职责与适用：[[reference/prefabs/mighty_gym|强大健身房]]的主模拟组件，宿主用 2 槽 inventory 收纳 heavy 标签配重。`CanWorkout` 校验后让 strongman 玩家进入健身会话，隐藏设施，由玩家承载器械动画。玩家状态图在成功或完美举重状态调 `CalculateMightiness`，再以 `DoDelta(fromgym)` 发放体格收益。[安装](../../../raw/current/scripts/prefabs/mighty_gym.lua#L116)、[收益发放](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L134-L137)
- 优先使用：放配重走 heavyobstacleusetarget 的 OnUseHeavy → `LoadWeight(weight, slot?)`；开始健身走动作 → `CharacterEnterGym(player)`；主动退出用 `CharacterExitGym(player)`，状态退出清理用 `CharacterExitGym(player, true)`。[器械安装](../../../raw/current/scripts/prefabs/mighty_gym.lua#L118-L119)
- 重要副作用：第一件配重入槽时给器械置 `loaded` 标签，并刷新符号和表盘。入场时隐藏器械、关其碰撞并给器械加 `fireimmune`。玩家改用障碍物理，入场及使用中换片会将 `max(0, 总重−1)` 写给 `player_classified.inmightygym`。[装载](../../../raw/current/scripts/components/mightygym.lua#L159-L201)、[入器械](../../../raw/current/scripts/components/mightygym.lua#L337-L395)
- 修改边界：只有 `strongman` 标签且有 mightiness 的玩家能健身；健身中器械免疫火（fireimmune）并记录皮肤以同步玩家外观；被打/被删即触发玩家退出。[资格](../../../raw/current/scripts/components/mightygym.lua#L231-L243) [退出监听](../../../raw/current/scripts/components/mightygym.lua#L363-L364)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `CalcWeight()` | → number | 统计器械 inventory 中 heavy 物品的 `gymweight`（缺省 2）；仅当多于 1 件时累计，单件配重按 0 算（平衡才有效）。[计算](../../../raw/current/scripts/components/mightygym.lua#L51-L69) |
| `LoadWeight(weight, slot?)` | — | 双槽满且未指定 `slot` 时丢出 `full_drop_slot`（1↔2 轮换）再入新片并播音效；按 materialid/oversized_veggie/MATERIAL_SOUNDS 选落地音；同步槽位符号、南瓜雕刻 fx 与 strongman 的力量条美术。[装载](../../../raw/current/scripts/components/mightygym.lua#L159-L201) |
| `UnloadWeight()` | — | DropEverything 清两槽，清掉符号和雕刻 FX，复位 full_drop_slot，移除 loaded。未焦时的锤击、烧尽回调与主动卸重会走此入口。普通满槽换片走 LoadWeight 内的单槽分支。[卸载](../../../raw/current/scripts/components/mightygym.lua#L210-L229)、[锤击](../../../raw/current/scripts/prefabs/mighty_gym.lua#L28-L34)、[烧尽](../../../raw/current/scripts/prefabs/mighty_gym.lua#L45-L48) |
| `CanWorkout(doer)` | → bool, reason | 校验链：strongman+mightiness → 未燃烧/阴燃 → 无人使用（strongman==nil）→ 饥饿 ≥ `CALORIES_SMALL` → 两槽都有配重（单槽为 UNBALANCED）。reason 是 ONFIRE/SMOULDER/FULL/HUNGRY/NOWEIGHT/UNBALANCED 字符串。[资格](../../../raw/current/scripts/components/mightygym.lua#L231-L260) |
| `CalculateMightiness(perfect)` | → TUNING 值 | 配重 <7：LOW（perfect 升 MED）；≥7：MED（perfect 升 HIGH）。数值取 `TUNING.GYM_RATE`，由健身房状态机（SGwilson_gymstates）按节拍结果调用并 DoDelta(fromgym=true)。[收益](../../../raw/current/scripts/components/mightygym.lua#L262-L276) [基础档位](../../../raw/current/scripts/tuning.lua#L6592-L6597) [调用点](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L134-L137) |
| `StartWorkout(doer)` | — | 绑定 strongman↔器械（player.gym、组件.strongman）、按配重档给 hunger.burnratemodifiers 加消耗、抓取玩家皮肤并 `SetSkinModeOnGym` 同步器械外观、置 hasstrongman 标签。[开始](../../../raw/current/scripts/components/mightygym.lua#L283-L307) |
| `StopWorkout()` | — | 还原器械皮肤/build、strongman 侧停会话、移除饥饿消耗来源、清 hasstrongman。[结束](../../../raw/current/scripts/components/mightygym.lua#L309-L320) |
| `CharacterEnterGym(player)` | — | 藏器械、关碰撞、玩家 ApplyAnimScale(1)、按 gym_skin 覆盖器械符号或 AddOverrideBuild("mighty_gym"/"fx_wolfgang")、传送至器械位、进 `mighty_gym_active_pre` 状态、改障碍物理、挂 onremove/attacked 退出监听，最后 StartWorkout。[进入](../../../raw/current/scripts/components/mightygym.lua#L337-L395) |
| `CharacterExitGym(player, nostate)` | `nostate` 可选 | 恢复器械显隐与物理并进入 `workout_pst`。死亡者走位移，活人先还原动画、物理与影子，冻结、昏迷或存在 `sleeper` 且未睡时也走位移。其余情形仅在 `nostate` 为假或省略时进入 `jumpout`。两种调用都会停音效、清 `inmightygym`、执行 `StopWorkout` 并清 `player.gym`。[退出](../../../raw/current/scripts/components/mightygym.lua#L411-L482) |
| `SetSkinModeOnGym(doer, skin_mode)` | — | 用 SetSkinsOnAnim 把玩家皮肤套到器械动画；mightiness 三态切换时反向调用它保持外观一致。[皮肤同步](../../../raw/current/scripts/components/mightygym.lua#L278-L281) [mightiness 消费](../../../raw/current/scripts/components/mightiness.lua#L298-L301) |

## 典型接入

### 模组化配重或健身收益

- 前提与选择：自定义配重物品需 heavy 标签 + symbolswapdata 组件（符号替换）+ 可选 gymweight 字段；玩家侧收益不经本组件——健身房状态机按节拍调 `CalculateMightiness` 后 `DoDelta(..., fromgym=true)`（可超上限），健身期间 strongman 组件还会暂停体格自然下降。[收益调用](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L134-L137) [暂停](../../../raw/current/scripts/components/strongman.lua#L7-L10)
- 生效与撤销：配重由 inventory 持久化，重建时组件的 `strongman` 为空，下一次零延时任务检查物品、恢复符号和 loaded，再重算总重并刷新表盘。卸载全部配重用 UnloadWeight。[构造和恢复任务](../../../raw/current/scripts/components/mightygym.lua#L1-L13)、[外观恢复](../../../raw/current/scripts/components/mightygym.lua#L71-L84)
- 原版依据：器械 prefab 用 heavyobstacleusetarget 接收重物放置，onbuilt 时监听重物交互；资格校验的字符串 reason 直接映射动作失败台词。[器械接线](../../../raw/current/scripts/prefabs/mighty_gym.lua#L118-L121)

```lua
-- 服务器端：查询某台健身器当前配重与是否可用（模组 HUD/任务用）
local function GetGymStatus(gym)
    local comp = gym.components.mightygym
    if comp == nil then
        return nil
    end
    return comp:CalcWeight(), comp:InUse()
end
```

- 调整与验证：`InUse()` 读 strongman 字段；改 GYM_RATE 需要理解 perfect 参数由状态机节拍判定传入，组件自身不判定完美。[使用中](../../../raw/current/scripts/components/mightygym.lua#L322-L324)

## 常见陷阱与限制

- **一件配重达不到入场条件。** 单槽先在 CanWorkout 返回 UNBALANCED。直接调用 CalcWeight 得 0，CalculateMightiness 内部取这个总重时按小于 7 的分支调档。[入场门槛与计算](../../../raw/current/scripts/components/mightygym.lua#L245-L276)、[累加条件](../../../raw/current/scripts/components/mightygym.lua#L51-L69)
- **满槽换片按槽位游标。** 调用 LoadWeight 时省略槽号，才按 full_drop_slot 的 1↔2 轮换卸一件，旧件直接掉地。指定槽号走另一分支。[换片](../../../raw/current/scripts/components/mightygym.lua#L162-L169)
- **gymweight 缺省 2、上限由物品决定：** `item.gymweight or 2`；想造超重器械必须给物品字段，组件不读 weight 数值（物理重量与健身重量是两套）。[权重来源](../../../raw/current/scripts/components/mightygym.lua#L64)
- **入健身房期间实体被藏：** Hide + Physics:SetActive(false)，期间对 gym 的 FindEntities 不可见（碰撞也没了）；依赖器械碰撞的逻辑在会话中会失效。[隐藏](../../../raw/current/scripts/components/mightygym.lua#L340-L343)
- **包装退出函数要透传 `nostate`。** 预备、循环、完美成功、成功和失败五态的 `onexit` 在未设 `dontleavegym` 且器械仍在时传 `true`，避免再次切换玩家状态。看不到器械或力量达到上限时仍可主动单参退出。传 `true` 仅跳过跳出分支及其设帧、延迟台词和位置写入，独立位移分支仍有效。[退出函数](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L13-L25)、[五态调用](../../../raw/current/scripts/stategraphs/SGwilson_gymstates.lua#L72-L259)、[位移门槛](../../../raw/current/scripts/components/mightygym.lua#L434-L476)
- **玩家和器械各有移除入口：** 器械订阅玩家的 onremove/attacked 事件，回调从玩家的 strongman 读当前器械并请求退出。器械本体移除时也由宿主回调清理当前练习者。[玩家事件源](../../../raw/current/scripts/components/mightygym.lua#L330-L364)、[器械移除](../../../raw/current/scripts/prefabs/mighty_gym.lua#L62-L65)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。健身状态的退出清理传入 nostate，跳过强制跳出，仍保留必要位移和会话清理。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取 mightygym.lua，核验配重装载/换片、资格校验链、收益换算、进出器械的实体/动画/物理交换、皮肤同步与退出路径；核对 mighty_gym prefab 安装、mightiness 的健身房联动与 tuning 常量段。strongman 状态机的节拍判定未展开。
- Steam build `26474873` 源码复核。核验 `LoadWeight` 的满槽入件与定槽替换、`UnloadWeight` 的整卸、`CanWorkout` 的双槽要求、`CalculateMightiness` 的分档、会话进出以及读档后零延时刷新配重表现。练习节拍、游戏内收益及多人异常退出未实测。
- 结构检查：本页通过 validate_page.py 与 validate_source_links.py（严格）；Lua 示例经 parser_probe 语法检查。
- 游戏运行：未运行；节拍收益与异常退出表现未实测。

相关：[[reference/components/mightiness]]、[[reference/components/strongman]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

## 相关链接

- [[reference/components/mightiness]]：体格值与三态皮肤，器械收益的落点。
- [[reference/components/strongman]]：健身会话的状态机持有者。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。
