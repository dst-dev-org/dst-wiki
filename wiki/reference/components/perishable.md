---
title: "perishable"
created: "2026-10-11"
updated: "2026-12-20"
type: "component"
summary: "配置随时间腐败、暂停和变质替换，保留新鲜度比例并处理持有者倍率。"
aliases: ["保质期", "腐败时间", "新鲜度", "变成腐烂食物", "perishable"]
tags: ["component", "item", "food", "lifecycle", "callback"]
dst_build: "steam-buildid:27519578"
sources: ["components/perishable.lua", "modutil.lua", "prefabs/umbrella.lua", "prefabs/veggies.lua", "components/heater.lua", "prefabs/amulet.lua", "prefabs/hats.lua", "tuning.lua"]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# perishable

## 快速判断

- 职责与适用：物品随时间变化的剩余保质期；不要求可食用，原版草伞也使用。按使用次数消耗见 [[reference/components/finiteuses]]。[prefabs/umbrella.lua:139](../../../raw/current/scripts/prefabs/umbrella.lua#L139)
- 优先使用：初始化 SetPerishTime + StartPerishing；改已有最大时间保留比例用 SetNewMaxPerishTime。[components/perishable.lua:247](../../../raw/current/scripts/components/perishable.lua#L247) [components/perishable.lua:263](../../../raw/current/scripts/components/perishable.lua#L263)
- **变质顺序。** `Perish` 先取消任务并执行回调。原实体仍有效才发 `perished`，发送后再检查有效性及替换名。新物品生成成功才复制可用的堆叠，调用 `onreplacedfn`，按直接持有者的物品栏或容器尝试回填原槽位。[顺序与替换](../../../raw/current/scripts/components/perishable.lua#L336-L379)
- **修改边界。** 服务端按直接持有者、湿度、温度及全局倍率倒计时。口袋容器使用世界温度。调整个别食物先考虑 `SetLocalMultiplier`，容器配置见 [[reference/components/preserver]]。[持有者与温度](../../../raw/current/scripts/components/perishable.lua#L157-L177)

## 关键接口

| 接口／字段 | 约定 | 作用与证据 |
|---|---|---|
| `SetPerishTime(seconds)` | 正数秒推荐域 | 同时补满剩余时间；若已在更新则重排任务。[components/perishable.lua:247](../../../raw/current/scripts/components/perishable.lua#L247) |
| `SetNewMaxPerishTime(seconds)` | 正数秒 | 保存原 GetPercent 后按新最大量应用；不同于旧存档比例迁移。[components/perishable.lua:263](../../../raw/current/scripts/components/perishable.lua#L263) |
| `StartPerishing()`／`StopPerishing()` | 开始／取消任务 | 添加组件不会自动启动；周期约 10 秒加随机量，非逐帧精确倒计时。[components/perishable.lua:321](../../../raw/current/scripts/components/perishable.lua#L321) [components/perishable.lua:381](../../../raw/current/scripts/components/perishable.lua#L381) |
| `SetPercent(pct)`／`GetPercent()` | 写入时夹至 0～1 | 有总时长时写入并发 `perishchange`，有任务则重排。读时只限制上界，缺少有效总时长等情况返回 0。写入 0 本身不会立即调用 `Perish`。[比例读写](../../../raw/current/scripts/components/perishable.lua#L274-L292)、[更新时检查](../../../raw/current/scripts/components/perishable.lua#L209-L211) |
| `SetLocalMultiplier(mult)` | 数值 | 属性实际拼写为 localPerishMultiplyer，使用方法避免拼错；与环境倍率共同作用。[components/perishable.lua:255](../../../raw/current/scripts/components/perishable.lua#L255) [components/perishable.lua:154-177](../../../raw/current/scripts/components/perishable.lua#L154-L177) |
| `SetOnPerishFn(fn)`／`onperishreplacement` | `(inst)`／替换 Prefab 名称 | 回调可移除原实体；无回调删除且无有效替换时，不保证原物品消失。[components/perishable.lua:336](../../../raw/current/scripts/components/perishable.lua#L336) |
| `CalcModifier()` | 返回当前倍率 | 先取 `inventoryitem.owner`，其次是 `occupier:GetOwner()`。只算倍率，不扣时间。[独立查询](../../../raw/current/scripts/components/perishable.lua#L157-L164) |

### 27519578 的保鲜与装备热量

- **查询与扣时。** 周期任务和有活动任务的 `LongUpdate` 直接经 `Update` 调用 `CalcModifier_Internal(owner, ambient_temperature)`。只包装 `CalcModifier()` 会漏掉这两条扣时路径。滑冰帽有剩余新鲜度且 `frozen` 参数为真时才显式查询倍率，低于 1 还会重映射。[调用分流](../../../raw/current/scripts/components/perishable.lua#L157-L178)、[长更新和周期](../../../raw/current/scripts/components/perishable.lua#L310-L330)、[滑冰消耗](../../../raw/current/scripts/prefabs/hats.lua#L6751-L6764)
- **先看直接持有者。** 有 `preserver` 时先取其倍率或 1。倍率不高于冷藏值，且持有者自身有吸热的 `heater`，才先算冷藏。若尚未冷藏且倍率为正、持有者热源放热，就跳过装备。没有 `preserver` 且带 `fridge` 标签则直接冷藏并跳过装备。[持有者分支](../../../raw/current/scripts/components/perishable.lua#L60-L89)
- **再看装备。** 仅检查允许遍历时的直接持有者装备槽，排除物品自身。热源须开启 `equippedheataffectsinventory`。用 `GetEquippedHeat()` 返回的热量和携带倍率相乘。放热且乘积为正时取消冷藏并中止遍历，已取的保鲜倍率仍保留。非放热、吸热且乘积不高于零时可开启冷藏。原版例见[蓝色护符](../../../raw/current/scripts/prefabs/amulet.lua#L469-L484)、[热源取值](../../../raw/current/scripts/components/heater.lua#L65-L71)、[装备遍历](../../../raw/current/scripts/components/perishable.lua#L91-L107)。
- **合并倍率。** 冷藏取当前倍率和 0.5 的较小值。物品有 `frozen` 且持有者无 `nocool`、`lowcool` 时改与 0 取小。无保鲜组件且无冷藏标签才另查 `foodpreserver` 或笼中小动物。之后再算地面、潮湿、环境温度、本地和全局修正。热食的 `AddChill` 仍另查标签，装备制冷不会自动赋予 `fridge`。[倍率顺序](../../../raw/current/scripts/components/perishable.lua#L109-L155)、[默认常量](../../../raw/current/scripts/tuning.lua#L2087-L2098)、[热食](../../../raw/current/scripts/components/perishable.lua#L198-L206)
- **额外扣时。** 无持有者、正在下酸雨、没有 `rainimmunity`、物品实际三维位置允许酸雨且总时长为正时，另按总时长、雨量率、酸雨系数和 `dt` 的乘积扣时。即使倍率为零也要考虑此项。[酸雨与变化事件](../../../raw/current/scripts/components/perishable.lua#L177-L196)
## 典型接入

### 调整原版胡萝卜最大保质期，保留初始化时比例

目标模组 `modmain.lua`；复用 carrot 资源和 spoiled_food 替换，保持原版计时任务。原版先 SetPerishTime、StartPerishing，再由 postinit 扩展。[蔬菜构造](../../../raw/current/scripts/prefabs/veggies.lua#L602-L609) [modutil.lua:593](../../../raw/current/scripts/modutil.lua#L593)

```lua
AddPrefabPostInit("carrot", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    if inst.components.perishable ~= nil then
        inst.components.perishable:SetNewMaxPerishTime(8 * GLOBAL.TUNING.TOTAL_DAY_TIME)
    end
end)
```

8 个游戏日对应的基础秒数；环境仍影响实际腐败速度。OnLoad 恢复保存的绝对 time 后比例可能不同，本例不迁移旧存档。停用后新实例恢复原最大时间。腐败后的替换物不因停用自动变回胡萝卜。[保存与重载](../../../raw/current/scripts/components/perishable.lua#L388-L408)

## 常见陷阱与限制

- **新加组件不开始腐败**：需要初始化时间并 StartPerishing，不能只设替换名。[components/perishable.lua:321](../../../raw/current/scripts/components/perishable.lua#L321)
- **重设总时长会补满。** `SetPerishTime` 同时覆盖 `perishremainingtime`。保留现有比例用 `SetNewMaxPerishTime`。[重设](../../../raw/current/scripts/components/perishable.lua#L247-L253)、[保留比例](../../../raw/current/scripts/components/perishable.lua#L263-L267)
- **移除组件前先停任务。** `OnRemoveFromEntity` 只移除标签，调用 `StopPerishing` 的是 `OnRemoveEntity`。直接拆组件时先显式停表。[清理回调](../../../raw/current/scripts/components/perishable.lua#L50-L58)、[取消任务](../../../raw/current/scripts/components/perishable.lua#L381-L386)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。区分倍率查询、周期扣时与酸雨附加量。直接持有者、带标志的装备和热食降温各有条件，读档依然恢复绝对时间。仅静态核对，未实机测试。
- 版本增量复核 26148036（2026-10-25）：锚点重定位 8 处（SetPerishTime／SetLocalMultiplier／SetNewMaxPerishTime／SetPercent／StartPerishing／Perish／StopPerishing／OnSave 各 -2，显示标签同步）；本页结论未命中本版两处变化（Update 酸雨分支 :98 追加 `CanPointHaveAcidRain` 位置门控——无酸雨区不再加速腐烂；AddTime 移除 updatetask 门控即未启动也可加时，C-15 修复类），逐访问条件保留。依据：组内共享 perishable diff＋变更清单命中 components/perishable.lua（umbrella／veggies／modutil 未变）。
- 源码依据复核：2026-10-17，Steam buildid 25643519；核对范围：重设时间与保留比例、Perish 回调／替换顺序、绝对时间读档与胡萝卜保质期示例，依据见上文对应锚点；未交付旧存档比例迁移或所有环境倍率组合。
- 历次结构／语法检查：元数据、源码路径／行号、链接／章节、标签、大小和导航登记检查通过；本页 Lua 代码经 Full Moon 3.0.0／Lua 5.1 语法及原字节往返检查。
- 游戏运行：未运行；案例的多人交互、存档重载和其他模组兼容仍需游戏验证。

- 版本沿用：2026-10-28 原始哈希等价批量沿用-70（26148036→26230496，本页 sources 所列文件原始字节全部未变），页内未决项零标记、符号反查无命中、严格链接通过；批次依据见 [[updates/build-26230496/index#wiki-沿用记录]]。
相关：[[reference/components/edible]]；[[reference/components/preserver]]；[[reference/components/stackable#拆分与自定义状态]]。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
