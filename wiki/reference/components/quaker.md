---
title: "quaker"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "洞穴地震组件：主端按 等待→警告→震动的状态机给每名玩家投落重物/小动物，管理碎片落点伤害与碎裂规则，双端经 netvar 同步震动音强。"
aliases: ["地震", "落石", "quaker"]
tags: [component, state-machine]
dst_build: "steam-buildid:27519578"
sources: ["components/quaker.lua", "prefabs/cave_network.lua", "components/caveins.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# quaker

## 快速判断

- 职责与适用：装在洞穴网络世界（[cave_network](../../../raw/current/scripts/prefabs/cave_network.lua#L9-L10)），双端存在：主端跑地震状态机与碎片模拟，客户端只消费 `quaker._quakesoundintensity`/`_miniquakesoundintensity` 两个 netvar 播声（[L81-L82](../../../raw/current/scripts/components/quaker.lua#L81-L82)、[L737-L743](../../../raw/current/scripts/components/quaker.lua#L737-L743)）。
- 优先使用：外部触发走世界事件——`ms_miniquake`（局部震动，caveins/minotaur/传送杖在用）、`ms_forcequake`（月书等）、`explosion`（提前下一场地震）（[L750-L753](../../../raw/current/scripts/components/quaker.lua#L750-L753)、[消费例](../../../raw/current/scripts/components/caveins.lua#L73)）。
- 重要副作用：碎片实体自 y=35 落下并带 `warningshadow` 预警影；重碎片落地砸碎可破坏物/攻击命中筛选的生物/弹起物品；地震结束给全程玩家 `survive_earthquake` 成就（[L491-L499](../../../raw/current/scripts/components/quaker.lua#L491-L499)、[落下与预警](../../../raw/current/scripts/components/quaker.lua#L348-L373)、[L199-L244](../../../raw/current/scripts/components/quaker.lua#L199-L244)）。
- 修改边界：碎片分配依赖节点 tags（`_tagdebris`），默认表与配置在构造末尾硬编码（[L760-L818](../../../raw/current/scripts/components/quaker.lua#L760-L818)）；`SetQuakeData`/`SetDebris`/`SetTagDebris` 均主端专用。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `SetQuakeData(data)` | `{warningtime, quaketime, debrispersecond, nextquake, mammals}`（可为函数） | 配置并启动下一场倒计时；`nextquake` 除以 `TUNING.QUAKE_FREQUENCY_MULTIPLIER`；默认 警告 7s、震动 10~15s、5~6 块/秒、间隔 1~3 日、小动物配额 1 只（[L705-L714](../../../raw/current/scripts/components/quaker.lua#L705-L714)、[默认配置](../../../raw/current/scripts/components/quaker.lua#L812-L818)）。 |
| `SetDebris(data)` / `SetTagDebris(tag, data)` | `{weight, loot[]}` 数组 | 全局碎片表；按节点 tags 覆盖（空表＝无碎片），缺省回退全局表；原版给 `lunacyarea` 换月岛碎片、`nocavein` 置空禁落（[L716-L726](../../../raw/current/scripts/components/quaker.lua#L716-L726)、[L99-L120](../../../raw/current/scripts/components/quaker.lua#L99-L120)、[L787-L810](../../../raw/current/scripts/components/quaker.lua#L787-L810)）。 |
| `IsQuaking()` | → bool | 大震音强 >1 或 mini 震动 netvar 为真（[L728-L730](../../../raw/current/scripts/components/quaker.lua#L728-L730)）。 |
| `ms_miniquake` 事件字段 | `{pos/target, rad, minrad, num, duration, debrisfn?}` | 不进状态机：分片计时逐个落点 `SpawnDebris`、镜头震动、置 mini 音强 netvar，结束自动复位（[L618-L647](../../../raw/current/scripts/components/quaker.lua#L618-L647)）。 |
| `ms_forcequake` 事件 | 可带 `SetQuakeData` 同构 data | 震动中忽略；否则立即 `StartQuake`（[L661-L665](../../../raw/current/scripts/components/quaker.lua#L661-L665)、[消费](../../../raw/current/scripts/prefabs/books.lua#L764)）。 |
| `pausequakes`/`unpausequakes` 事件 | `{source, reason}` | SourceModifierList 暂停源：警告阶段被暂停时重新排下一场（[L531-L535](../../../raw/current/scripts/components/quaker.lua#L531-L535)、[L689-L699](../../../raw/current/scripts/components/quaker.lua#L689-L699)）。 |
| 落点保护 | `quake_blocker` 标签 | 选点排除 `TUNING.QUAKE_BLOCKER_RANGE` 内的防震物；玩家位置 `CanPointHaveQuaker` 为否不参与（[L384-L407](../../../raw/current/scripts/components/quaker.lua#L384-L407)、[L88-L91](../../../raw/current/scripts/components/quaker.lua#L88-L91)）。 |
| OnSave/OnLoad | time/state/debrispersecond/mammalsremaining | 按状态恢复对应阶段剩余时间（[L824-L845](../../../raw/current/scripts/components/quaker.lua#L824-L845)）。 |

## 关键流程

### 地震生命周期

1. 等待：`SetNextQuake` 排 `nextquake` 定时；`explosion` 事件可把等待中的剩余时间减 `data.damage` 提前（[L649-L657](../../../raw/current/scripts/components/quaker.lua#L649-L657)）。
2. 警告：7 秒警告（音强 1、全员镜头震动＋随机 ANNOUNCE_QUAKE 语音），结束转 `StartQuake`（[L522-L544](../../../raw/current/scripts/components/quaker.lua#L522-L544)）。
3. 震动：音强 2，给每位可震动玩家按 `1/_debrispersecond` 周期循环排落点任务；`quaketime` 到点 `EndQuake(continue=true)` 回到等待（[L501-L520](../../../raw/current/scripts/components/quaker.lua#L501-L520)、[L481-L499](../../../raw/current/scripts/components/quaker.lua#L481-L499)）。
4. 碎片生成 `SpawnDebris`：`GetDebris` 按落点节点 tags 加权选一组，复制该组 loot 后再抽单项。若 `MOLE_ENABLED` 或 `RABBIT_ENABLED` 明确为 false，就剔除抽到的对应鼹鼠或兔子并在同组重抽。配额 `_mammalsremaining == 0` 时，鼹鼠、兔子和 `carrat` 都须剔除重抽。候选耗尽返回 nil，此时连覆盖 prefab 也不会生成。抽取成功后才应用覆盖，最终是兔子时按运气尝试由 [[reference/components/rabbitkingmanager]] 创建幸运兔子王。小动物生成且有 sg 才扣配额并进 `fall`（[对应开关](../../../raw/current/scripts/components/quaker.lua#L41-L45)、[抽取](../../../raw/current/scripts/components/quaker.lua#L99-L155)、[鼹鼠设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1903-L1910)、[兔子设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1959-L1966)、[L329-L376](../../../raw/current/scripts/components/quaker.lua#L329-L376)、[L336-L347](../../../raw/current/scripts/components/quaker.lua#L336-L347)）。
5. 落地判定 `_GroundDetectionUpdate`（每帧）：无效地面/洞口直接移除或碎裂；重碎片砸工作台/攻击/弹物，普通碎片仅攻击与碎裂；有效且不靠洞口的落点，密度半径非正或对象为 `mole`、`rabbit`、`rabbitking_lucky`、`carrat` 时直接保留。其余须随机值 ≥ 0.75 且以实际落点 `(x, 0, z)` 调 `CountEntities` 的结果 ≤ 1 才保留，恢复先前禁用的拾取并推 `stopfalling`。未保留且存活不足 1.5 秒时若 softbounce 为真则延迟 0.4 秒碎裂，否则延迟 0.6 秒，达到 1.5 秒则立即碎裂（[L180-L321](../../../raw/current/scripts/components/quaker.lua#L180-L321)）。
6. 影裂加成：影裂激活时按运气把该玩家的落点换成 `cavein_boulder`（半径与密度覆盖，[L409-L428](../../../raw/current/scripts/components/quaker.lua#L409-L428)）。

## 常见陷阱与限制

- **Charlie 竞技场静音**：客户端玩家在该区域时跳过震动音（`CanHearQuaker`），但主端模拟照常（[L563-L573](../../../raw/current/scripts/components/quaker.lua#L563-L573)）。
- **mini 震动不改状态机**：`ms_miniquake` 与大震互不感知（源码 FIXME 承认音效会被覆盖），并行调用只叠落点（[L645-L647](../../../raw/current/scripts/components/quaker.lua#L645-L647)）。
- **玩家中途加入**：震动中进服的玩家也会被排落点任务，离服则取消（[L667-L687](../../../raw/current/scripts/components/quaker.lua#L667-L687)）。
- **deactivate 期碎片不保留**：`persists=false` 的碎片在落地保留或超时仍处于 limbo 的兜底分支才转持久；读档不会恢复下落中的碎片（[L350-L351](../../../raw/current/scripts/components/quaker.lua#L350-L351)、[超时保留](../../../raw/current/scripts/components/quaker.lua#L298-L312)、[L276-L284](../../../raw/current/scripts/components/quaker.lua#L276-L284)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。关闭兔或鼹鼠会从已选组剔除相应候选重抽。普通碎片仅在随机值至少 0.75 且实际落点计数不超过 1 时保留，另有动物和非正半径豁免。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496。覆盖组件全文、cave_network 装配、caveins/books/minotaur/staff_common 触发点、rabbitkingmanager 联动段；未覆盖 cavein_boulder 与 warningshadow prefab 细节。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、Lua 语法探测通过（见批级记录）。

相关：[[reference/components/rabbitkingmanager]]、[[reference/components/caveweather]]（同装配于 cave_network）。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
