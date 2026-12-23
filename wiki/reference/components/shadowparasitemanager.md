---
title: "shadowparasitemanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "洞穴世界暗影裂隙的寄生体波次管理器：暗影裂隙入池增加波次、出池清零，按权重宿主生成寄生体小队，拦截凝胶blob玩家并孵化被寄生玩家替身。"
aliases: ["shadowparasitemanager", "寄生体", "shadow parasite", "暗影寄生波次", "parasite mask"]
tags: [component, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/shadowparasitemanager.lua", "prefabs/cave.lua", "components/gelblobspawner.lua", "stategraphs/SGwilson.lua", "stategraphs/SGspider.lua", "tuning.lua", "worldsettings_overrides.lua", "components/riftspawner.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# shadowparasitemanager

## 快速判断

- 职责与适用：洞穴世界组件（断言 mastersim），围绕暗影裂隙（riftspawner 的 SHADOW 亲和裂隙）调度寄生体（shadowthrall_parasite）与被寄生宿主小队；被寄生宿主由凝胶 blob 生成拦截（OverrideBlobSpawn）等路径触发。[安装](../../../raw/current/scripts/prefabs/cave.lua#L527) [断言](../../../raw/current/scripts/components/shadowparasitemanager.lua#L70)
- 优先使用：模组想改宿主池改 `_WEIGHTED_HOSTS_TABLE`／`_HOST_CAN_SPAWN_TEST`（构造时显式暴露给 mods）；波次触发走 `BeginParasiteWave`，定点放寄生体用 `SpawnFloater(pos)`。[模组暴露](../../../raw/current/scripts/components/shadowparasitemanager.lua#L83-L84) [放浮体](../../../raw/current/scripts/components/shadowparasitemanager.lua#L303-L320)
- 重要副作用：波次默认对每名目标玩家做 6～8 次宿主落点尝试，成功的[[reference/prefabs/shadowthrall-parasite-centipede|寄生宿主]]走发帽、装备和提议仇恨。玩家的寄生死亡动画可生成继承 `userid`、皮肤与骷髅 Prefab 字段的 `player_hosted` 替身。[面具](../../../raw/current/scripts/components/shadowparasitemanager.lua#L141-L148) [尝试次数](../../../raw/current/scripts/components/shadowparasitemanager.lua#L186-L213) [玩家替身](../../../raw/current/scripts/components/shadowparasitemanager.lua#L381-L399)
- 修改边界：一切波次要求暗影裂隙存在（`GetShadowRift()`）；宿主池在构造时按世界设置裁剪（兔子屋/蜘蛛巢/石蛤密度开关）；本组件只保存正数波次与非空的目标玩家 ID 名单。[裁剪](../../../raw/current/scripts/components/shadowparasitemanager.lua#L102-L108) [存读](../../../raw/current/scripts/components/shadowparasitemanager.lua#L428-L466)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `_WEIGHTED_HOSTS_TABLE` | {prefab=权重} | 宿主概率：bunnyman 0.40、rocky 0.20、spider 0.20、spider_dropper 0.12、spider_warrior 0.08；构造时按 `HOST_CAN_SPAWN_TEST` 的世界设置（RABBITHOUSE_ENABLED 等）剔除不可用宿主。[权重表](../../../raw/current/scripts/components/shadowparasitemanager.lua#L7-L22) [裁剪](../../../raw/current/scripts/components/shadowparasitemanager.lua#L102-L108) |
| `OverrideBlobSpawn(player)` | true／false／nil | 生成点先试寄生再查恶液开关。无暗影裂隙、宿主池为空或 `SHADOWTHRALL_PARASITE_WAVE_ENABLED` 关闭时返回 false。波次不足或运气未命中（`SHADOWTHRALL_PARASITE_BLOBOVERRIDE` 默认 0.2）时隐式返回 nil。命中返回 true 并登记玩家，仅在没有在册浮体时启动新波。[默认值](../../../raw/current/scripts/tuning.lua#L8578-L8590) [拦截](../../../raw/current/scripts/components/shadowparasitemanager.lua#L357-L379) [blob 侧](../../../raw/current/scripts/components/gelblobspawner.lua#L119-L124)、[恶液开关](../../../raw/current/scripts/components/gelblobspawner.lua#L126-L129) |
| `OnRiftAddedToPool(data)`／`OnRiftRemovedFromPool(data)` | 内部 | 两个事件均用 `data.rift` 查暗影归属。仅非 POPULATING 时的暗影裂隙入池会给 num_waves 加 `SHADOWTHRALL_PARASITE_WAVES_PER_RIFT`（默认 1）。任一暗影裂隙出池即清零，不检查其他裂隙。[事件](../../../raw/current/scripts/components/shadowparasitemanager.lua#L94-L97) [入池与出池](../../../raw/current/scripts/components/shadowparasitemanager.lua#L215-L233) |
| `BeginParasiteWave()` | 内部 | 确认有暗影裂隙后直接扣一波，不复查替代开关或余额。仅当 `AllPlayers` 中有玩家满足 `v.entity:IsVisible()` 且到裂隙坐标 `(x, 0, z)` 的距离严格小于 `PLAYER_REVEAL_RADIUS` 时，才按 `WAVE_MIN + math.random(WAVE_VAR)` 安排浮体任务，默认 7～12 次，各延迟 0 至不足 5 秒；落点成功的游离体才入册，实际在册最后一只移除时触发目标玩家的小队尝试。此入口若全失败就无移除回调。没有符合条件的玩家时，直接为目标玩家尝试生成小队。[波次](../../../raw/current/scripts/components/shadowparasitemanager.lua#L332-L353) [玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172) [入册与回收](../../../raw/current/scripts/components/shadowparasitemanager.lua#L295-L320) [常量](../../../raw/current/scripts/tuning.lua#L8585-L8586) |
| `SpawnParasiteWaveForPlayer(player, joining?)` | 内部 | 绕玩家以 `PLAYER_CAMERA_SEE_DISTANCE` 加 0 至不足 12 作寻点距离，尝试次数为 `SHADOWTHRALL_PARASITE_WAVE_CREATURE_MIN` 加 `math.random(TUNING.SHADOWTHRALL_PARASITE_WAVE_CREATURE_VAR)`，默认 6～8 次。落点和宿主构造都成功才有实体，再对仍有效且未带豁免面具标签的玩家调用 `SuggestTarget`。 `joining=true` 时延迟 3 秒，否则立即尝试提议。[小队与提议门](../../../raw/current/scripts/components/shadowparasitemanager.lua#L180-L213) |
| `SpawnHostCreature()`／`AddParasiteToHost(host)` | 内部 | 按权重抽宿主并调用 `SpawnPrefab`，成功后发帽并尝试装备，有淡入组件才调用淡入。`AddParasiteToHost` 返回宿主与帽具供模组使用。[创建与装备](../../../raw/current/scripts/components/shadowparasitemanager.lua#L141-L172) |
| `SpawnHostedPlayer(inst)`／`ReviveHosted(inst)` | 内部 | 玩家寄生死亡演出结束后，`SGwilson` 的普通死亡态在 `hosted` 分支略过普通骷髅生成并调 `SpawnHostedPlayer`。替身接收皮肤、`userid` 和原骷髅 Prefab 字段，再发 `intro`。NPC 消费者在死亡动画阶段调 `ReviveHosted`，清标志、退战斗和跟随、禁群居并创建复活演出。[管理器两支](../../../raw/current/scripts/components/shadowparasitemanager.lua#L381-L424) [玩家死亡动画](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3859-L3867) [NPC 消费示例](../../../raw/current/scripts/stategraphs/SGspider.lua#L142-L146) |
| `StartTrackingParasite(parasite)`／`StopTrackingParasite(parasite)` | — | 登记寄生体并启动 5 秒一次的群体吟唱任务（SHADOWTHRALL_PARASITE_CHANT 随机台词）；全部移除后停任务。[追踪](../../../raw/current/scripts/components/shadowparasitemanager.lua#L270-L291) |
| `OnPlayerJoined/Left(player)` | 内部 | 加入：若 userid 在目标名单（离开时仍被标记）立即对其生成小队；离开：目标态转 userid 记录。跨会话由存档 targetuserids 恢复。[进出](../../../raw/current/scripts/components/shadowparasitemanager.lua#L112-L137) |
| `OnSave()`／`OnLoad(data)` | num_waves + targetuserids | 仅正数波次和非空目标名单入档，按已有字段恢复；本组件不保存 `_parasites` 和 `_floaters` 两张名册。[名册](../../../raw/current/scripts/components/shadowparasitemanager.lua#L78-L79) [存读](../../../raw/current/scripts/components/shadowparasitemanager.lua#L428-L466) |

## 典型接入

### 自定义宿主或强制触发寄生波次

- 前提与选择：需在洞穴世界且暗影裂隙已存在；自定义宿主要能装备物品（inventory 组件）并接受面具。模组在裂隙入池前后修改 `_WEIGHTED_HOSTS_TABLE` 即可改变宿主分布（构造裁剪只跑一次，之后新增键不会被世界设置剔除）。[权重暴露](../../../raw/current/scripts/components/shadowparasitemanager.lua#L83-L84)
- 生效与撤销：`BeginParasiteWave` 消耗一个 num_waves；直接调用前应检查余额并登记目标玩家，否则可能扣成负数或没有小队目标。撤销只能移除生成的实体，目标集/吟唱任务随追踪清理。[预算](../../../raw/current/scripts/components/shadowparasitemanager.lua#L324-L353)
- 原版依据：[[reference/components/gelblobspawner]] 在玩家附近查到可用标记时尝试寄生替代。riftspawner 用 `ms_riftaddedtopool` 和 `ms_riftremovedfrompool` 传递裂隙。[blob 入口](../../../raw/current/scripts/components/gelblobspawner.lua#L199-L207) [出池通知](../../../raw/current/scripts/components/riftspawner.lua#L64-L68)、[入池通知](../../../raw/current/scripts/components/riftspawner.lua#L80-L87)

```lua
-- 服务器端：把自定义生物加入宿主池（无世界设置剔除路径）
AddPrefabPostInit("cave", function(inst)
    if not TheWorld.ismastersim then
        return
    end
    inst:DoTaskInTime(0, function()
        local mgr = inst.components.shadowparasitemanager
        if mgr ~= nil then
            mgr._WEIGHTED_HOSTS_TABLE.myhost = 0.3
        end
    end)
end)
```

- 调整与验证：宿主必须真的存在（SpawnPrefab 失败静默跳过该只）；GetDebugString 显示波次/寄生体/浮体/目标计数。[调试串](../../../raw/current/scripts/components/shadowparasitemanager.lua#L484-L492)

## 常见陷阱与限制

- **构造期裁剪之后新增的宿主不会被剔除：** `ApplyWorldSettings` 只在构造跑一次；运行时往 `_WEIGHTED_HOSTS_TABLE` 加键会绕过世界设置开关，自行保证宿主可用性。[裁剪时机](../../../raw/current/scripts/components/shadowparasitemanager.lua#L102-L108)
- **替代开关与波次余额分开判断。** `shadowthrall_parasites` 设为 `never` 会关闭恶液替代，入池与出池仍记账。`often`、`always` 每条暗影裂隙分别增加 2、4 波。宿主尝试和浮体任务也各有配置，例如 `often` 分别为 9～13 和 10～18 次。[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1373-L1418) [加载豁免](../../../raw/current/scripts/components/shadowparasitemanager.lua#L216-L218)、[入池与出池](../../../raw/current/scripts/components/shadowparasitemanager.lua#L215-L233)
- **浮体（floater）是中间态：** `BeginParasiteWave` 按玩家实体的可见性和到裂隙的距离分流，调用 `IsAnyPlayerInRange` 时未传 `isalive`，不筛选生死状态。`OnFloaterRemoved` 检查的是当前名册，尚未执行的延时任务不计在内。[分流](../../../raw/current/scripts/components/shadowparasitemanager.lua#L344-L352) [玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172) [浮体协议](../../../raw/current/scripts/components/shadowparasitemanager.lua#L295-L301)
- **目标玩家记录跨会话但玩家可能不再回来：** targetuserids 永久保留到该玩家再次加入并结算；模组清场需同时清 `_targetplayers` 与 `_targetuserids`。[存档字段](../../../raw/current/scripts/components/shadowparasitemanager.lua#L435-L447)
- **ReviveHosted 不清攻击者目标：** 源码 FIXME 注明周围敌人不会失去目标，宿主间可能互殴；依赖该行为的逻辑要自行处理。[FIXME](../../../raw/current/scripts/components/shadowparasitemanager.lua#L416)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。仅暗影裂隙在非加载期入池时增加配置波数，出池清零。替代开关单独判断，宿主与浮体分别抽数。裂隙附近的浮体任务要求范围内有可见玩家，本组件不保存两张追踪名册。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取 shadowparasitemanager.lua，核验宿主池与裁剪、blob 拦截、波次预算与两路生成、玩家替身/复活协议、吟唱任务与存读；核对 cave 安装、gelblobspawner 消费、SGwilson/各宿主 SG 消费与 tuning 常量。面具本体（shadow_thrall_parasitehat）的寄生计时未展开。
- 结构检查：本页通过 validate_page.py 与 validate_source_links.py（严格）；Lua 示例经 parser_probe 语法检查。
- 游戏运行：未运行；波次节奏、宿主分布与替身孵化未实测。

相关：[[reference/components/riftspawner]]、[[reference/components/gelblobspawner]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

## 相关链接

- [[reference/components/riftspawner]]：暗影裂隙的生成与入池事件源。
- [[reference/components/gelblobspawner]]：blob 生成拦截的调用方。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-09-rest）。
