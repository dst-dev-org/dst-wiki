---
title: "shadowthrallmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界级影牢组件：月之暗裂开启后占用梦魇裂缝，在玩家附近布置瘴气环并按裂缝类型生成三随从或巨口影怪，战斗脱战或全灭后释放裂缝进入冷却。"
aliases: ["影怪三随从管理", "梦魇裂缝控制", "shadowthrallmanager"]
tags: [component, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/shadowthrallmanager.lua", "prefabs/nightmarefissure.lua", "components/corruption.lua", "tuning.lua", "prefabs/shadowthrall_hands.lua", "prefabs/shadowthrall_horns.lua", "prefabs/shadowthrall_wings.lua", "prefabs/shadowthrall_mouth.lua", "components/lootdropper.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# shadowthrallmanager

## 快速判断

- 职责与适用：世界级组件（仅主端），装配于洞穴世界（[cave](../../../raw/current/scripts/prefabs/cave.lua#L570)）；影裂（shadow rift）加入裂缝池后，搜索开关开启且冷却结束后才尝试挑选一条梦魇裂缝"接管"为竞技场，布置瘴气与影怪，直至战斗分出结果或玩家走远（[L147-L172](../../../raw/current/scripts/components/shadowthrallmanager.lua#L147-L172)）。
- 优先使用：模组通常不直接调用；强制腐化裂缝走 [corruption（王之杖）回调 `ControlFissure`](../../../raw/current/scripts/components/corruption.lua#L142-L143)；查询状态用 `GetControlledFissure`／`GetThrallCount`／`IsRegisteredFissure`（[L207-L209](../../../raw/current/scripts/components/shadowthrallmanager.lua#L207-L209)、[L549-L555](../../../raw/current/scripts/components/shadowthrallmanager.lua#L549-L555)）。
- 重要副作用：控制中的裂缝被强制进 `controlled` 梦魇相位且不再受昼夜切换影响（[fissure 钩子](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L274-L280)）；释放时清空在场影怪的常规掉落表后将生命降至 0，同时移除瘴气（[L394-L447](../../../raw/current/scripts/components/shadowthrallmanager.lua#L394-L447)）。
- 修改边界：自动搜索要求 `riftspawner:IsShadowPortalActive()`，裂缝池事件 `ms_riftaddedtopool`／`ms_riftremovedfrompool` 驱动启停（[L147-L162](../../../raw/current/scripts/components/shadowthrallmanager.lua#L147-L162)、[L354-L355](../../../raw/current/scripts/components/shadowthrallmanager.lua#L354-L355)）；裂缝本体相位与可挖行为归 nightmarefissure prefab。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `ControlFissure(fissure)` | → bool | 无控制中裂缝才成功：推 `OnNightmarePhaseChanged("controlled", false, true)` 后持有它（[L537-L547](../../../raw/current/scripts/components/shadowthrallmanager.lua#L537-L547)）。 |
| `OnFissureAnimationsFinished(fissure)` | 由 prefab `animover` 回调 | 竞技场就绪：重置挖冷、绕裂缝半径 4 放 8 团 `miasma_cloud`、启动 1.13s 周期刷怪任务（[L502-L535](../../../raw/current/scripts/components/shadowthrallmanager.lua#L502-L535)、[prefab 回调](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L88-L96)）。 （[[reference/prefabs/miasma_cloud|瘴气云]]） |
| `OnSpawnThralls()` | 内部周期回调 | 需 14 距离内有玩家；按 `self.thralltype` 生成 TRIO（hands/horns/wings）或 MOUTH（3×`shadowthrall_mouth`），出生角背向玩家 ±50 度、延迟 0/0.6/1.2s 进 `spawndelay` 状态（[L222-L268](../../../raw/current/scripts/components/shadowthrallmanager.lua#L222-L268)）。 |
| `thralltype` | `THRALL_TYPES.SHADOW.TRIO or .MOUTH` | 来自裂缝池事件的 `riftthralltype`；王之杖强制腐化时为 nil，刷怪时随机五五开（[L164-L172](../../../raw/current/scripts/components/shadowthrallmanager.lua#L164-L172)、[L232-L235](../../../raw/current/scripts/components/shadowthrallmanager.lua#L232-L235)、[constants](../../../raw/current/scripts/constants.lua#L2801)）。 |
| `RegisterFissure(inst)` / `UnregisterFissure(inst)` / `IsRegisteredFissure(inst)` | — | 裂缝实体唤醒／睡眠时由 prefab 维护候选池（带 onremove 监听）；只有 `fissure`/`fissure_lower` prefab 参与（[L193-L209](../../../raw/current/scripts/components/shadowthrallmanager.lua#L193-L209)、[注册钩子](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L311-L325)、[允许表](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L299-L302)）。 |
| `ReleaseFissure(cooldown)` | 秒 | 释放控制：清刷怪任务、设内部冷却（下限 5s）、`OnReleasedFromControl`、清瘴气、清空残存影怪的常规掉落表后将其生命降至 0（[L409-L447](../../../raw/current/scripts/components/shadowthrallmanager.lua#L409-L447)、[KillThrall](../../../raw/current/scripts/components/shadowthrallmanager.lua#L394-L407)）。 |
| `SafeToReleaseFissure()` | → bool | 加载宽限 5s 内不许释放；任一影怪在战斗（有目标或 15s 内受过攻击，[TUNING](../../../raw/current/scripts/tuning.lua#L7802)）则不放（[L288-L310](../../../raw/current/scripts/components/shadowthrallmanager.lua#L288-L310)、[L274-L286](../../../raw/current/scripts/components/shadowthrallmanager.lua#L274-L286)）。 |
| `OnDreadstoneMineCooldown(fromload)` / `OnFissureMinedFinished(fissure)` | — | 挖恐石冷却转发给裂缝；采完后按 `FISSURE_DREADSTONE_COOLDOWN` 计时，默认 1 整日，`ink_blights` 的 `rare/often/always` 分别为 2、0.75、0.5 整日，到期转发给当时受控的裂缝（[L474-L494](../../../raw/current/scripts/components/shadowthrallmanager.lua#L474-L494)、[TUNING](../../../raw/current/scripts/tuning.lua#L7804)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1499-L1526)）。 |
| `FindGoodFissureLocation()` | → x, y, z 或 nil | 自动搜索通过开关和冷却检查后，若 `fissure ~= "never"` 则复用现有裂缝。否则调用本方法，围绕 `Nightmare` 区域的玩家按半径 30 寻找合格位置，成功后由调用方生成临时 `fissure`（[L87-L128](../../../raw/current/scripts/components/shadowthrallmanager.lua#L87-L128)、[临时选址](../../../raw/current/scripts/components/shadowthrallmanager.lua#L42-L85)）。 |

## 关键流程

### 竞技场生命周期

1. 触发：暗影裂隙入池后记录 thralltype。每 1.13 秒执行的 `TickFindingGoodFissures` 先查 `FISSURE_SHADOWTHRALLS_ENABLED`（默认开启），再查内部冷却。通过后才选已有裂缝或生成临时裂缝并调 `ControlFissure`。`ink_blights` 设为 `never` 时直接返回，该分支不会取消周期任务或清理已有影怪（[L87-L145](../../../raw/current/scripts/components/shadowthrallmanager.lua#L87-L145)、[默认开关](../../../raw/current/scripts/tuning.lua#L7805)）。
2. 展开：裂缝动画完成 → 瘴气环 + 刷怪任务；14 内找到可见活玩家时按类型尝试生成三只影怪。混合队的[[reference/prefabs/shadowthrall-hands-horns|双手、犄角]]和翼有 `entitytracker`，各自登记已生成的同伴；三只巨口的工厂未装该组件（[结伴与投放](../../../raw/current/scripts/components/shadowthrallmanager.lua#L211-L254)、[双手](../../../raw/current/scripts/prefabs/shadowthrall_hands.lua#L332-L337)、[犄角](../../../raw/current/scripts/prefabs/shadowthrall_horns.lua#L318-L325)、[翼](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L332-L342)、[巨口](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L298-L338)）。
3. 释放路径：当前裂缝实际移除时，已挂的 `onremove` 监听直接释放并取消战斗检查。走 `UnregisterFissure` 时先判是否安全，暂不安全才起轮询。两路释放时若没有待执行的刷怪任务且至少一个随从槽为空，用 `FISSURE_COOLDOWN_DEFEATED_ANY_THRALLS`（默认 3 整日，`rare/often/always` 分别为 8、1.5、0.75 整日），否则用 `FISSURE_COOLDOWN_WALKED_AWAY`（1/8 日）（[移除及冷却门](../../../raw/current/scripts/components/shadowthrallmanager.lua#L174-L197)、[注销和轮询](../../../raw/current/scripts/components/shadowthrallmanager.lua#L312-L336)、[tuning](../../../raw/current/scripts/tuning.lua#L7800-L7801)）。
4. 全灭兜底：在册影怪 `onremove` 把数量减到 0 时同样采用击败随从的冷却（[L357-L392](../../../raw/current/scripts/components/shadowthrallmanager.lua#L357-L392)）。
5. 存档：保存冷却、恐石/刷怪计时余量与裂缝／瘴气／影怪 GUID；未完成展开动画的裂缝不存（[L561-L609](../../../raw/current/scripts/components/shadowthrallmanager.lua#L561-L609)）；LoadPostPass 重绑并按需补 `CheckForNoThralls`（[L629-L663](../../../raw/current/scripts/components/shadowthrallmanager.lua#L629-L663)）。

## 常见陷阱与限制

- **候选池靠实体唤醒**：`RegisterFissure` 在 `OnEntityWake` 才发生，远处休眠裂缝不在池内；选择范围因此被玩家位置约束（[钩子](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L311-L325)）。
- **临时裂缝自生自灭**：世界设置关闭裂缝时生成的 temp fissure 由 `MakeTempFissure` 管理并在释放路径解除注册（[L115-L118](../../../raw/current/scripts/components/shadowthrallmanager.lua#L115-L118)、[DisableTempFissure](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L104-L106)）。
- **释放先清常规掉落表**：`KillThrall` 清常规掉落、概率表、随机表和准备回调后将生命设为 0，随后仍走死亡流程。若死亡期间调用 `DropLoot`，冬季盛宴装饰有另行判定（[清表与死亡入口](../../../raw/current/scripts/components/shadowthrallmanager.lua#L394-L407)、[活动掉落](../../../raw/current/scripts/components/lootdropper.lua#L447-L462)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。自动搜索先查暗影生物开关再查冷却，关闭搜索不直接清场。击败和采挖冷却各自可调，离场另计。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496。覆盖组件全文、nightmarefissure 相位/唤醒/动画钩子、corruption 王之杖段、tuning 裂缝段、cave 装配行；未覆盖影怪状态图与掉落表细节（另有 [[reference/components/shadowthrall_mimics]] 主题页）。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、Lua 语法探测通过（见批级记录）。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 3 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-09-rest）。
