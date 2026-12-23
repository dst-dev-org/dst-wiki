---
title: "lunarthrall_plantspawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "月裂隙植物潮世界组件：月裂隙长成后周期投放 gestalt 寄生普通植物，目标取自植物群组或野生补丁，boss 占尸会削减波次。"
aliases: ["月裂隙植物潮", "月缚蔓藤寄生", "lunarthrall_plantspawner 组件"]
tags: [component, ai]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/lunarthrall_plantspawner.lua", "prefabs/forest.lua", "prefabs/lunarrift_portal.lua", "prefabs/corpses.lua", "tuning.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# lunarthrall_plantspawner

## 快速判断

- 职责与适用：forest 主模拟组件（prefabs/forest.lua:709）。收到 `ms_lunarrift_maxsize` 时，若尚未记录剩余波数则按配置抽取，默认 4–6 波，每波最多选 3 株。关闭亮茄投放仍会扣波并安排裂隙退场。[排程](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L147-L177) · [扣波与开关](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L44-L62) · [默认值](../../../raw/current/scripts/tuning.lua#L7690-L7698)
- 优先使用：给可种植目标接群组 → `setHerdsOnPlantable(plantable)`（:517-521，berrybush.lua:222-223、grass.lua:201-202、sapling.lua:100-101、plantables.lua:32-33 已用）；调试强植 → `SpawnPlant(target)`（debugcommands.lua:1964）。
- 重要副作用：寄生目标登记在 `targetedplants`（:131），被寄生后由 `lunarthrallplant_infested` 清除（lunarthrall_plant.lua:152 推事件，:213-218 消费）。
- 修改边界：地表设置 `lunarthrall_plants` 可改波数、周期和随机延迟。默认周期为 2 整日，每轮另按 8 个时段的 0.5 至不足 1.5 倍延迟启动。[设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1527-L1579) 当前裂隙被移除时，事件处理器取消 `_spawntask` 与 `_nextspawn`，清当前裂隙和剩余波次。已排的 4 秒扣波闭包与每株释放任务仍按执行当时的波次或裂隙状态判定。 [撤除两项任务](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L195-L211) · [闭包复查](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L31-L61) · [每株任务](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L137-L141) [释放复查](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L30)

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `SpawnGestalt` | `(target, rift?) -> nil` | 有 rift 时从裂隙喷出 `lunarthrall_plant_gestalt`（:284-291）；否则找玩家视野外落点（`IsAnyPlayerInRangeSq` 循环外推，:294-316）。 |
| `InvadeTarget` | `(target) -> nil` | 目标可见时生成 gestalt，不可见直接 `SpawnPlant` 寄生（:414-425）。 |
| `SpawnPlant` | `(target) -> nil` | 生成 `lunarthrall_plant` 并 `infest(target)`（:319-323）。 |
| `FindHerd`／`FindWildPatch` | `() -> herd\|table` | 群组按可寄生成员数排序取前 5 随机（:365-395）；野生补丁在随机陆地 20 半径找 `plant`+`lunarplant_target` 标签实体，10 次取最优（:333-363）。 |
| `RemoveWave` | `() -> nil` | 削减一波；归零后 10s 计时关闭裂隙（:493-515）；`ms_gestalt_possession`（epiccorpse/wargcorpse，corpses.lua:245 推）触发。:230-235 |
| `OnSave`/`OnLoad`/`LoadPostPass` | 常规存取 | 存波次、两任务剩余时间与裂隙 GUID（:427-466）；`LongUpdate` 平移两任务（:477-491）。 |

## 关键流程：一波寄生的选点约束

1. 触发：裂隙达最大尺寸或按满级读档（lunarrift_portal.lua:316/:566 推 `ms_lunarrift_maxsize`），缺当前裂隙才记 `currentrift`。波数取基数加从 1 起算的随机增量，立即调用 `setTimeForPoralRelease` 排本轮延迟及下次调度。`rare/often/always` 分别为 2–3、8–12、8–12 波，周期 4、1、1 整日，延迟基数 12、6、4 个时段（:147-177，worldsettings_overrides.lua:1527-1579）。
2. 扣波：预告 4 秒后撤当前 `_nextspawn`，仍有余量才扣一波。耗尽时取消周期任务，若有当前裂隙则启动 10 秒 `endrift`。随后才检查 `LUNARTHRALL_PLANT_WAVES_ENABLED`，世界设置 `lunarthrall_plants` 为 `never` 时该开关为 false，跳过选株和释放。[扣波与门禁](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L31-L62)
3. 选点与释放：先查 `plantherds`（`plantherdspawned` 由 domesticplantherd.lua:11 发出，:189-193 登记），无合格群组再找野生补丁。默认群组评分和逐株选择都排除半径 30 内已有亮茄的点。同波目标不能已被标记，两两间距须在 2.5–8 之间（含端点）。`often` 放宽到 2–10，`always` 放宽到 1–14、上限 6 株，且跳过上述邻株检查，仍查标记及间距。每株延迟 0 至不足 2 秒执行，当前裂隙有效且有玩家在其视距内才从门口放虚影，有效但无人靠近则走 `InvadeTarget`，裂隙失效就跳过。[群组评分](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L365-L395) · [候选与间距](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L62-L141) · [释放](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L30)
4. 收尾：`endrift` 到期以 `finish_rift` 请求门户退场。门户休眠时立即移除，清醒时播放消失动画，监听 `animover` 并另设 10 秒移除兜底。 [到期请求](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L220-L227) · [门户退场](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L435-L449)

## 典型接入

### 让新可种植植物成为寄生目标

- 前提与选择：植物须有 `lunarplant_target` 标签或加入 `domesticplantherd` 群组；组件按 `herd.components.herd.members` 枚举（:76-81、:375-383）。
- 生效与撤销：`setHerdsOnPlantable` 会给实体加 `knownlocations` 与 `herdmember` 组件并指定群组 prefab（:517-521），重复调用会重复加组件，只调一次。
- 原版依据：berrybush.lua:222-223、plantables.lua:32-33。

```lua
AddPrefabPostInit("my_plant", function(inst)
    if TheWorld.ismastersim and TheWorld.components.lunarthrall_plantspawner then
        TheWorld.components.lunarthrall_plantspawner:setHerdsOnPlantable(inst)
    end
end)
```

- 调整与验证：组件存在性必须判 nil（原版同款写法）；寄生表现由 `lunarthrall_plant` prefab 决定，本组件只负责选点与投放。

## 常见陷阱与限制

- 强依赖裂隙实体：有剩余波次时，`SpawnThralls` 直接访问 `self.currentrift.SoundEmitter`。当前裂隙提前移除时，处理器未停掉已开的 `endrift`；旧计时到点直接读取当时的 `self.currentrift` 并发事件，若字段仍空会访问空值，若已换成后来登记的裂隙则事件会发给它。 [预告和扣波](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L31-L61) · [门户登记](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L165-L172) · [移除与到期消费者](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L195-L227)
- 群组来自 `domesticplantherd`：`plantherdspawned` 只认该事件，自建群组需自行推同名世界事件（domesticplantherd.lua:11）。
- 群组评分排除 `member.lunarthrall_plant` 为真或枯萎的成员，但抽中群组后整群进入候选表。野生补丁则在收集时排除已寄生者（:333-347、:375-387、:77-82）。
- `OnSave` 引用 `refs` 返回 currentrift GUID（:429-439），LoadPostPass 靠 `newents` 还原（:448-451）；裂隙实体必须同存档保存。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。波数、周期、延迟和同波目标限制改读配置。关闭选株仍扣波并安排末波退场，最高档只放宽邻株和间距等限制。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 535 行；挂载 forest.lua:706、事件源 lunarrift_portal.lua:316/:566、lunarthrall_plant.lua:152、corpses.lua:245、domesticplantherd.lua:11，种植目标接线 berrybush/grass/sapling/plantables 逐行核对。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
