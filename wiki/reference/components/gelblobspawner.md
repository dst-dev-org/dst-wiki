---
title: "gelblobspawner：暗影裂隙恶液生成管理"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "洞穴世界组件：暗影裂隙激活时在标记点尝试生成恶液，管理名册、上限、点冷却及关闭后的回收。"
aliases: [gelblobspawner, 恶液生成器, 裂隙恶液生成, 软泥怪生成器, 软泥怪管理, 裂隙软泥怪]
tags: [component, lifecycle, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/gelblobspawner.lua", "prefabs/cave.lua", "prefabs/gelblob.lua", "tuning.lua", "components/shadowparasitemanager.lua", "componentutil.lua", "languages/chinese_s.po", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# gelblobspawner（暗影裂隙恶液生成管理）

## 快速判断

- 职责与适用：洞穴世界的主模拟组件，调度[[reference/prefabs/gelblob|恶液]]（旧称软泥怪）。挂载后另排零延时任务 `AddCaveGelSpawns` 补 `gelblobspawningground` 标记，标记构造时发送 `ms_registergelblobspawningground` 供组件登记。暗影门户激活时启用调度，关闭时转入回收。 [正式译名](../../../raw/current/scripts/languages/chinese_s.po#L345895-L345897) · [洞穴挂载及排程](../../../raw/current/scripts/prefabs/cave.lua#L557-L558) · [创建标记](../../../raw/current/scripts/prefabs/cave.lua#L478-L483) · [标记事件](../../../raw/current/scripts/prefabs/gelblob.lua#L949-L961) · [裂隙联动](../../../raw/current/scripts/components/gelblobspawner.lua#L27-L41)
- 优先使用：默认每点尝试 5–10 只，落点逐只筛选，全图名册上限 100。默认点冷却为 `5 × total_day_time`，每整日 480 秒，合 2400 秒。模组可用 `TryToRegisterSpawningPoint(spawnpoint)` 为带扫描标签的标记去重登记。 [世界调谐](../../../raw/current/scripts/tuning.lua#L8394-L8402) · [整日时长](../../../raw/current/scripts/tuning.lua#L19-L29) · [登记](../../../raw/current/scripts/components/gelblobspawner.lua#L47-L60)
- 重要副作用：空闲且未冷却的点先调 `shadowparasitemanager:OverrideBlobSpawn`（若有该组件）。寄生替代成功时不生成恶液，但写入点冷却（[劫持](../../../raw/current/scripts/components/gelblobspawner.lua#L119-L124)）。
- 修改边界：`TUNING.SPAWN_GELBLOBS` 仅在寄生未接管时检查。关闭恶液仍监听标记登记和裂隙进出事件，仍可触发寄生。[事件](../../../raw/current/scripts/components/gelblobspawner.lua#L27-L41) [恶液开关](../../../raw/current/scripts/components/gelblobspawner.lua#L114-L129)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `TryToRegisterSpawningPoint(spawnpoint)` | 实体 → 布尔 | 去重后 `RegisterGelBlobSpawningPoint` 入表并监听其移除（[实现](../../../raw/current/scripts/components/gelblobspawner.lua#L53-L60)）。 |
| `StartGelBlobs()`／`StopGelBlobs()` | 无参 | 按暗影门户状态启停调度。开始设置 `enabled` 并启动更新。停止只置其为假，更新负责退场，空册后才停更。 [开关](../../../raw/current/scripts/components/gelblobspawner.lua#L90-L101) · [清场结束](../../../raw/current/scripts/components/gelblobspawner.lua#L217-L233) |
| `SpawnGelBlobFromSpawner(spawner, player)` | 标记实体、建议传玩家实体 → 布尔 | 点未占用且未冷却才试寄生替代，随后才查恶液开关、批量上限与落点。成功替代或实际生成至少一只均为真。以标记周围搜通行偏移，尝试混合玩家偏移，本批落点默认间距至少 3。绕过替代分支后才以标记兜底空玩家。若传 nil 且寄生分支通过运气判定，会在写入玩家目标表时报错。 [生成入口](../../../raw/current/scripts/components/gelblobspawner.lua#L111-L136) · [落点](../../../raw/current/scripts/components/gelblobspawner.lua#L138-L195) · [替代分支](../../../raw/current/scripts/components/shadowparasitemanager.lua#L357-L379) · [空对象运气判定](../../../raw/current/scripts/componentutil.lua#L2237-L2250) |
| `IsGelBlobbed(spawner)`／`IsCooldowned(spawner)` | 实体 → 布尔 | 查占用/冷却表（[查询](../../../raw/current/scripts/components/gelblobspawner.lua#L103-L109)）。 |
| `TryRemovingGelBlobs()` | 无参 | 取名册当前一项调 `DoDespawn`。已死仍未移除者可能在册，调用时只对未死实体处理。 [回收](../../../raw/current/scripts/components/gelblobspawner.lua#L212-L215) · [移除退册](../../../raw/current/scripts/components/gelblobspawner.lua#L68-L87) · [主体门](../../../raw/current/scripts/prefabs/gelblob.lua#L330-L335) |
| `OnUpdate(dt)` | 组件更新 | 递减点冷却。累积时间严格超过 1 秒时清零并调用 `CheckGelBlobs`。`LongUpdate` 同实现。 [阈值](../../../raw/current/scripts/components/gelblobspawner.lua#L24-L25) · [更新](../../../raw/current/scripts/components/gelblobspawner.lua#L235-L246) |
| `OnSave/LoadPostPass` | 存读钩子 | 保存恶液与标记的 GUID 对以及点冷却。读回有恶液但缺标记时，用恶液本体作名册的标记键。仅对找回的标记恢复存下的剩余秒数，不按新冷却换算。 [存读](../../../raw/current/scripts/components/gelblobspawner.lua#L250-L301) |

`CheckGelBlobs` 在启用且未满编时，于每个存活且非鬼魂的玩家附近默认 12 单位内按标签找标记，首次尝试返回真即结束此玩家本轮搜索。调用 StopGelBlobs 后，每次逻辑检查尝试回收当前一项，等名册为空才清冷却表并停止更新。 [搜索和回收](../../../raw/current/scripts/components/gelblobspawner.lua#L197-L233) · [范围](../../../raw/current/scripts/tuning.lua#L8399)

组件构造时缓存数量、距离和冷却。`gelblobs` 设为 `rare/often/always` 时，每点分别尝试 3–5、8–15、10–20 只，名册上限为 75、125、175，点冷却为 7.5、3.75、2.5 整日，批内最小间距为 4、2、1.75。后两档搜索半径增至 16、20。[构造缓存](../../../raw/current/scripts/components/gelblobspawner.lua#L15-L22) · [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1456-L1496)

## 典型接入

### 模组注入自定义生成点

- 前提与选择：服务端洞穴世界。标记需有 Transform，按玩家位置自动搜索时还要有 `gelblobspawningground` 标签。直接登记只入表并挂移除监听。 [搜索标签](../../../raw/current/scripts/components/gelblobspawner.lua#L197-L209) · [登记](../../../raw/current/scripts/components/gelblobspawner.lua#L47-L60)
- 生效与撤销：注册即登记，标记被移除时自动出表。自动扫描仍要求标记带 `gelblobspawningground` 标签。 [出表](../../../raw/current/scripts/components/gelblobspawner.lua#L43-L51) · [扫描标签](../../../raw/current/scripts/components/gelblobspawner.lua#L197-L210)

```lua
-- 服务端，洞穴世界可用后
local ground = SpawnPrefab("gelblobspawningground")  -- 自带注册事件
ground.Transform:SetPosition(x, 0, z)
-- 或为另一个已有 Transform 的标记设置搜索标签，再直接登记。
-- custom_ground:AddTag("gelblobspawningground")
-- TheWorld.components.gelblobspawner:TryToRegisterSpawningPoint(custom_ground)
```

- 调整与验证：恶液创建后先定位再进 `spawndelay`，延时 0.25 秒至小于 1.25 秒。暗影门户关闭后各次逻辑检查尝试退场，实际移除才从名册扣除。 [定位与入态](../../../raw/current/scripts/components/gelblobspawner.lua#L181-L188) · [调谐](../../../raw/current/scripts/tuning.lua#L8400-L8401) · [逻辑检查](../../../raw/current/scripts/components/gelblobspawner.lua#L217-L244) · [移除](../../../raw/current/scripts/components/gelblobspawner.lua#L68-L87)

## 常见陷阱与限制

- **只在洞穴世界工作**：挂载点在 cave prefab；地表世界没有该组件（[挂载](../../../raw/current/scripts/prefabs/cave.lua#L557)）。
- **玩家存活判定**：`TrySpawningGelBlobs` 跳过死亡与鬼魂玩家（[筛选](../../../raw/current/scripts/components/gelblobspawner.lua#L199-L209)），无活人时不生成。
- **冷却入口**：最后一只在册恶液移除或该点成功走寄生替代时写入点冷却。点占用与冷却均会阻止生成尝试。 [移除入冷却](../../../raw/current/scripts/components/gelblobspawner.lua#L72-L87) · [替代入冷却](../../../raw/current/scripts/components/gelblobspawner.lua#L114-L124)
- **批量上限**：先抽取本批尝试数，再用整批数量检查名册上限。超过上限就结束此次恶液生成，落点筛选未开始。 [抽数和上限](../../../raw/current/scripts/components/gelblobspawner.lua#L131-L134)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。关闭恶液仍登记标记并先试寄生。数量、间距及冷却按世界设置缓存，默认点冷却为五整日，旧档按剩余秒数恢复。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496（steam-buildid:26230496）；覆盖 `components/gelblobspawner.lua` 全部 320 行、cave 挂载与 AddCaveGelSpawns 撒点段、gelblob.lua 的 gelblobspawningground 注册、tuning GELBLOB 块。未覆盖：gelblob prefab 行为、shadowparasitemanager.OverrideBlobSpawn 内部。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 通过；lua 示例通过 parser_probe 语法检查。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 2 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-08）。
