---
title: "wintersurprisespawner：冬日盛宴惊喜树生成"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "冬日盛宴活动专属世界组件：冬季内在鹿群刷新点附近放置装满装饰与礼物的 winter_tree 惊喜树，按季限制尝试次数并受世界设置计时器约束。"
aliases: [惊喜树生成器, 冬日盛宴惊喜, wintersurprisespawner, 惊喜圣诞树]
tags: [component, lifecycle, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/wintersurprisespawner.lua", "prefabs/forest.lua", "prefabs/deerspawningground.lua", "components/klaussackspawner.lua", "tuning.lua", "components/worldsettingstimer.lua", "components/deerherdspawner.lua", "prefabs/world.lua", "prefabs/winter_tree.lua", "simutil.lua", "modutil.lua", "mainfunctions.lua", "gamelogic.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# wintersurprisespawner（冬日盛宴惊喜树生成）

## 快速判断

- 职责与适用：仅冬日盛宴（Winters Feast）活动开启时挂载（[forest.lua:687-690](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)）的服务端世界组件。监听 `ms_registerdeerspawningground`（由 [deerspawningground.lua:12](../../../raw/current/scripts/prefabs/deerspawningground.lua#L12) 推送）收集候选点，冬季内经 [[reference/components/worldsettingstimer]] 计时在远离玩家的候选点旁生成 `winter_tree` 并填满礼物（[放置](../../../raw/current/scripts/components/wintersurprisespawner.lua#L188-L214)）。
- 优先使用：调数量与间隔 → 调谐 `WINTERSURPRISE_SPAWN_DELAY` 与 `WINTERSURPRISE_SPAWN_DELAY_VARIANCE`（默认 2 天加不足 1 天随机量）、`WINTERSURPRISE_MAX_SPAWNS`（每冬最多尝试 3 次）（[tuning.lua:9280-9283](../../../raw/current/scripts/tuning.lua#L9280-L9283)）；组件无公开强制生成接口。
- 重要副作用：与克劳斯袋子联动——有袋子时，候选点地块中心与袋子的 `task_id` 都存在却不相同，或两者相距不超过 10，都会被排除（[克袋避让](../../../raw/current/scripts/components/wintersurprisespawner.lua#L50-L64)）；`hounded` 的世界升级档决定机关包数量，生物名另取 `GetSpawnPrefab(false)`，缺省为 `hound`（[数量](../../../raw/current/scripts/components/wintersurprisespawner.lua#L101-L104)、[选名](../../../raw/current/scripts/components/wintersurprisespawner.lua#L143-L145)）。
- 修改边界：冬季结束停表并清空当季计数（[季节切换](../../../raw/current/scripts/components/wintersurprisespawner.lua#L266-L275)）；地表主模拟构造时未开启活动则不挂此组件。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `OnPostInit()` | 载入后调用 | 先向 `worldsettingstimer` 登记 `wintersurprise_spawntimer` 的上限、开关与回调，再 `WatchWorldState("iswinter")` 并立即按当前季态执行一次（[实现](../../../raw/current/scripts/components/wintersurprisespawner.lua#L288-L292)）。 |
| `OnSave/OnLoad` | 存读钩子 | 只存 `spawnsthiswinter` 计数；计时本体在 worldsettingstimer（[存读](../../../raw/current/scripts/components/wintersurprisespawner.lua#L298-L309)）。 |
| `GetDebugString()` | debug 文本 | 输出当季计数（[debug](../../../raw/current/scripts/components/wintersurprisespawner.lua#L315-L317)）。 |

选点与放置链（均核验自组件内部）：

1. 候选登记：`ms_registerdeerspawningground` 去重入 `_spawners`，监听移除（[登记](../../../raw/current/scripts/components/wintersurprisespawner.lua#L255-L264)）。
2. 计时。`AddTimer` 先按上限换算缓存的存档余量。冬季尚有配额且没有带 `timeleft` 的计时器才用 `SPAWN_DELAY + math.random() × VARIANCE` 启动。禁用或暂停时不排任务。到点先尝试生成，再加 1，即使没有合格点也计数，有余量才续表。[登记与读档](../../../raw/current/scripts/components/worldsettingstimer.lua#L7-L27) [活跃与启动](../../../raw/current/scripts/components/worldsettingstimer.lua#L49-L79) [暂停](../../../raw/current/scripts/components/worldsettingstimer.lua#L98-L100) [季态](../../../raw/current/scripts/components/wintersurprisespawner.lua#L266-L275) [计时](../../../raw/current/scripts/components/wintersurprisespawner.lua#L220-L240)
3. 选点。洗牌后按克劳斯袋条件筛查候选点，要求地块中心 12 范围内无 `is_leif` 冬树且周围 3×3 地块可通行。原刷新点距离 35 内无可见玩家才找 5～10 的偏移，偏移点检查半径 0.75（忽略 `INLIMBO`）、阻挡半径 2 和 5 内的 `structure` 或 `klaussacklock`。最终落点再对齐地块中心。[有效性](../../../raw/current/scripts/components/wintersurprisespawner.lua#L47-L84) [玩家](../../../raw/current/scripts/simutil.lua#L159-L172) [偏移和落地](../../../raw/current/scripts/components/wintersurprisespawner.lua#L174-L214)
4. 配置。`growable:SetStage(5)` 后逐格放装饰，每格 10% 精美，否则普通。先算机关包数 `n`（缺省 3，限制在 2～8），另加 `ceil(n × 0.25)` 个真礼，共 3～10 包。真礼用 `GetNiceWinterTreeGiftLoot(true)`，两张随机表都可出蜂蜡。机关包用坏礼表再加 [[reference/prefabs/giftsurprise|惊喜载体]] 和垫项。所有包都运行 `gift_surprise`。[配置](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L172) [好坏礼物表](../../../raw/current/scripts/prefabs/winter_tree.lua#L317-L385)

## 典型接入

### 模组在非活动期启用惊喜树

- 在 `modmain.lua` 注册地表回调。原版按活动开关挂载，手工补挂只在主模拟且组件缺席时执行。世界实体使用 `world` 名，但 `SpawnPrefabFromSim` 还会调用原注册名 `forest` 的回调。此时世界已有 `worldsettingstimer`，稍后 `TheWorld:PostInit()` 会调用组件的 `OnPostInit`。[模组入口](../../../raw/current/scripts/modutil.lua#L592-L599) [原名分派](../../../raw/current/scripts/mainfunctions.lua#L387-L407) [主模拟标记](../../../raw/current/scripts/prefabs/world.lua#L426-L431) [世界名与计时器](../../../raw/current/scripts/prefabs/world.lua#L555-L580) [初始化](../../../raw/current/scripts/gamelogic.lua#L958-L959) [组件回调](../../../raw/current/scripts/prefabs/world.lua#L335-L346)
- 组件依赖冬树、挂饰和礼物工厂及相关全局函数可用。还要在鹿点登记前接入，冬季定时到点且选址通过才出树。撤掉这段注册不会回收已有实体。非活动环境的资源加载未实测。

```lua
-- modmain.lua
AddPrefabPostInit("forest", function(inst)
    if not inst.ismastersim then return end
    if inst.components.wintersurprisespawner == nil then
        inst:AddComponent("wintersurprisespawner")
    end
end)
```

- 验证时分别检查载入冬季存档是否保留剩余计时、无有效落点是否仍消耗一次尝试，并按机关包数核对额外真礼包数（[配额](../../../raw/current/scripts/components/wintersurprisespawner.lua#L43-L45)、[数量](../../../raw/current/scripts/components/wintersurprisespawner.lua#L101-L114)）。

## 常见陷阱与限制

- **依赖克劳斯袋子组件存在与否**：`klaussackspawner` 不在或没有当前袋子时跳过分区校验与袋子距离限制（[判空](../../../raw/current/scripts/components/wintersurprisespawner.lua#L39-L41)、[分区与距离](../../../raw/current/scripts/components/wintersurprisespawner.lua#L50-L64)），选点条件随之放宽。
- **候选点复用鹿刷新点**：`deerspawningground` 数量决定可放置范围（[事件来源](../../../raw/current/scripts/prefabs/deerspawningground.lua#L12)），[deerherdspawner](../../../raw/current/scripts/components/deerherdspawner.lua#L82) 和 [klaussackspawner](../../../raw/current/scripts/components/klaussackspawner.lua#L194) 共用同一事件。
- **非冬季的初始化也会重置。** `OnIsWinter(false)` 会停表并清零当季计数，初次检查和季态改变都可触发。[重置与初始化](../../../raw/current/scripts/components/wintersurprisespawner.lua#L266-L292)
- **树饰与礼包分开。** 树饰直接进树容器，礼物内容在生成时由 `unwrappable` 保存，原始物品随后移除。[树饰](../../../raw/current/scripts/components/wintersurprisespawner.lua#L94-L99) [打包](../../../raw/current/scripts/components/wintersurprisespawner.lua#L154-L156)、[移除原物品](../../../raw/current/scripts/components/wintersurprisespawner.lua#L162-L164)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。先注册世界计时器再检查冬季，未找到落点也占尝试次数。每批 2～8 个机关包另加向上取整的四分之一真礼包，两类均挂场景。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496（steam-buildid:26230496）；覆盖 `components/wintersurprisespawner.lua` 全部 324 行、forest.lua 挂载条件、deerspawningground 事件、klaussackspawner 共用事件确认、tuning WINTERSURPRISE 块。未覆盖：`winter_tree` prefab 与 `gift_surprise` 场景脚本内容、ornament 随机表。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 通过；lua 示例通过 parser_probe 语法检查。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-10）。
