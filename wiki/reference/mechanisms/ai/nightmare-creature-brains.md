---
title: "理智梦魇、潜伏梦魇与恐怖利爪行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查梦魇按疯狂与暗影支配选敌、清醒后是否仍留敌，以及陆地追打、遗迹归家游荡和海上挂船攻击优先级。"
aliases: [shadowcreaturebrain, nightmarecreaturebrain, oceanshadowcreaturebrain, 梦魇索敌, 梦魇清醒后还追吗, 潜伏梦魇追击, 恐怖利爪挂船]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [brains/shadowcreaturebrain.lua, brains/nightmarecreaturebrain.lua, brains/oceanshadowcreaturebrain.lua, brains/braincommon.lua, behaviours/standandattack.lua, behaviours/runaway.lua, behaviourtree.lua, prefabs/shadowcreature.lua, prefabs/nightmarecreature.lua, prefabs/oceanshadowcreature.lua, prefabs/queen_torch.lua, components/shadowsubmissive.lua, components/combat.lua, components/shadowcreaturespawner.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 理智梦魇、潜伏梦魇与恐怖利爪行为树

## 快速判断

- [[reference/prefabs/nightmare-creatures|梦魇活体]]实装三棵行为树，三树的优先节点参数都是 0.25 秒。悬有 `_shadow_creature_panic_task` 时尝试惊慌，随后避女王火炬。陆体可追敌，海体在挂点上原地尝试攻击。查实际出手和闪避帧见[[reference/stategraphs/SGnightmare-creatures|梦魇状态图]]。[陆地装载](../../../../raw/current/scripts/prefabs/shadowcreature.lua#L340-L348) [遗迹装载](../../../../raw/current/scripts/prefabs/nightmarecreature.lua#L234-L241) [海上装载](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L431-L440) [惊慌事件门](../../../../raw/current/scripts/brains/braincommon.lua#L115-L122) [火炬避让](../../../../raw/current/scripts/brains/braincommon.lua#L663-L674)

## 何时选中，何时丢敌

- 三种工厂的战斗组件每 3 秒尝试重选，排鬼魂，要求 `CanTarget`。理智陆体和海体要求玩家处于疯狂，遗迹系不读疯狂门。三者分别记录有／无暗影支配的最近对象；若有支配者距离不大于无支配者距离或初始半范围（10）两者中的较大值，优先提议它，当前非支配目标时可以请求强制换敌。实现的起始搜索门为严格小于 20，更新某一类后将开放距离改为两类最短距离的最大值，另一类未命中时为无穷，因此 20 仅是起始门。判支配优先看装备或固有标志；真正暂停攻击改骚扰另查目标的 `shadowdominance` 标签。梦魇收到带施害者的 `attacked` 时，服从组件首次去掉施害者该标签并开 12 秒计时；已有计时则续期。[陆地筛选](../../../../raw/current/scripts/prefabs/shadowcreature.lua#L30-L95) [遗迹筛选](../../../../raw/current/scripts/prefabs/nightmarecreature.lua#L15-L44) [海上筛选](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L147-L175) [施害者标志与两个方法](../../../../raw/current/scripts/components/shadowsubmissive.lua#L16-L56) [初始距离](../../../../raw/current/scripts/tuning.lua#L1578) [组件换敌](../../../../raw/current/scripts/components/combat.lua#L248-L275)
- 陆地理智种另受宝库分支影响。候选扫描时记录最后一次更新的候选是否在 `Vault` 区域；若是，优先保当前未被同类争抢的双标签守卫，否则从近 20 的 `vault_pillar_guard`／`vault_key_trial_guardian` 双标签实体选。首个可见、可攻击且未被其他同类锁定的守卫优先，找不到合格首选时仍会向战斗组件提议列表首项。[宝库双标签、去争抢与后备](../../../../raw/current/scripts/prefabs/shadowcreature.lua#L19-L95)
- 理智陆体和海体的留敌由状态图主动查询。目标重新疯狂就清计时；若由图首次观察清醒，则建等待。之后清醒计时未超过 2.5 秒、距 `combat.lastwasattackedbytargettime` 未超过 6 秒，或目标以本体为近期攻击对象且距其开始攻击未超过 5 秒，任一保留。6 秒读的是战斗组件记录：受击结尾当仍无目标或当前目标即施害者会更新；重选走强制或从建筑转非建筑的分支，或 `SuggestTarget` 返回真也会更新时间，即使尝试设敌未生效。陆地宝库标志可跳过这些延时判断。若已经标记消散，留敌函数可设置强制消散以保留退场演出；没有理智组件的目标一般不走清醒计时。遗迹系不安装此回调。[陆地留敌](../../../../raw/current/scripts/prefabs/shadowcreature.lua#L98-L139) [海上留敌](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L179-L220) [受击时钟](../../../../raw/current/scripts/components/combat.lua#L574-L578) [受击更新条件](../../../../raw/current/scripts/components/combat.lua#L733-L735) [重选时钟](../../../../raw/current/scripts/components/combat.lua#L248-L271) [提议返回](../../../../raw/current/scripts/components/combat.lua#L232-L238) [设敌门](../../../../raw/current/scripts/components/combat.lua#L471-L480) [遗迹装配](../../../../raw/current/scripts/prefabs/nightmarecreature.lua#L243-L264)

## 三棵树的行动顺序

| 行为树 | 依次尝试 |
|---|---|
| `shadowcreaturebrain` | 惊慌和避火之后，带 `followtosea` 且当前敌人的位置无视觉地面时发下海事件。否则尝试 `ChaseAndAttack`（参数 100）。需要服从时，在战吼冷却空闲且目标仍有效时追近或嘲讽；步速低于 5 或距离不严格小于 4 时可先走跟随。末尾可绕骚扰对象游荡；陆地备用跟随以 5／15／30 参数跟缓存玩家，再以该坐标为中心游荡。此缓存可在 `newcombattarget` 时更新、在脑重启时改回生成归属玩家，目标移除会清缓存。[缓存与骚扰](../../../../raw/current/scripts/brains/shadowcreaturebrain.lua#L14-L65) [优先级](../../../../raw/current/scripts/brains/shadowcreaturebrain.lua#L67-L110) [Prefab 更新缓存](../../../../raw/current/scripts/prefabs/shadowcreature.lua#L160-L174) [出生归属](../../../../raw/current/scripts/components/shadowcreaturespawner.lua#L53-L61) |
| `nightmarecreaturebrain` | 惊慌和避火后以参数 40 追击。需要服从时走追近／战吼及中心游荡；最后围 `war_home` 或 `home` 游荡，两个坐标都没有时交普通游荡行为。此树也挂于遗迹同厂另外两种梦魇。[行动优先级](../../../../raw/current/scripts/brains/nightmarecreaturebrain.lua#L14-L65) [同厂装配](../../../../raw/current/scripts/prefabs/nightmarecreature.lua#L234-L241) |
| `oceanshadowcreaturebrain` | 正在传送时整棵行动门关闭。先惊慌，再试火炬撤离；撤离节点同轮失败时并行立即返回，成功进入撤离分支才运行拆挂动作。接着目标位置有视觉地面即发上岸事件。已挂船则先骚扰，再判断是否站定出手，随后检查距上次记录是否至少 3 秒，先写时间再尝试 `boatteleport`，其后可站定；未挂时游荡中心只有缓存目标当前有平台才取目标坐标。挂／拆、攻击消息也会刷新这条时间记录。[海上分支](../../../../raw/current/scripts/brains/oceanshadowcreaturebrain.lua#L71-L134) [同步节点](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) [挂拆刷新](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L118-L138) [攻击刷新](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L275-L277) |

### 海上站定判距的两个门

- 船沿 Brain 的 `ShouldAttack` 实际比较 `VecUtil_LengthSq(x - tx, tz - tz)`，只用 X 差，门为 `≤4.1`。此门通过后，`StandAndAttack` 仍须验证当前目标并调用战斗组件的 `TryAttack`；随后状态图实际下手还要过通用 `DoAttack` 的命中门。找船和挪位是其他入口，不能用 Brain 的 X 差判断实际命中。女王火炬扫描取登记的 16 范围内最近光源，撤离节点使用 10／15 参数；海体须让该节点不失败，才执行并行分支的拆船动作；挂船检测也用该查找结果作为禁止条件。[海上判断](../../../../raw/current/scripts/brains/oceanshadowcreaturebrain.lua#L40-L58) [站定尝试](../../../../raw/current/scripts/behaviours/standandattack.lua#L32-L79) [通用起手](../../../../raw/current/scripts/components/combat.lua#L829-L843) [通用命中](../../../../raw/current/scripts/components/combat.lua#L1120-L1154) [海上范围](../../../../raw/current/scripts/tuning.lua#L5605-L5613) [火炬查找](../../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) [查找半径](../../../../raw/current/scripts/tuning.lua#L9813) [撤离是否失败](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L183) [挂船前检测](../../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L41-L59)

## 验证记录

- Steam build 26474873 核对三棵实际装载的行为树、战斗选择、服从门、走火炬和两侧换体事件。未在游戏中验证复杂船体路径、宝库目标竞争或网络延迟。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
