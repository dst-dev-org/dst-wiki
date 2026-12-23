---
title: "致命亮茄与入侵型虚影"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查月亮裂隙投放入侵型虚影、普通植物附身与解除、钻地藤蔓末端的生成与范围攻击，以及配额、捕获和掉落。"
aliases: ["lunarthrall_plant", "lunarthrall_plant_gestalt", "lunarthrall_plant_vine_end", "致命亮茄", "入侵型虚影", "致命亮茄寄生", "入侵型虚影捕获", "钻地藤蔓"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunarthrall_plant.lua", "prefabs/lunarthrall_plant_gestalt.lua", "languages/chinese_s.po", "components/lunarthrall_plantspawner.lua", "components/entitytracker.lua", "components/combat.lua", "components/gestaltcage.lua", "prefabs/berrybush.lua", "prefabs/grass.lua", "prefabs/sapling.lua", "prefabs/lunarrift_portal.lua", "prefabs/lunar_grazer.lua", "constants.lua", "simutil.lua", "tuning.lua", "stategraphs/SGlunarthrall_plant_vine.lua", "components/health.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 致命亮茄与入侵型虚影

## 快速判断

入侵型虚影 `lunarthrall_plant_gestalt` 负责接近和附身，致命亮茄 `lunarthrall_plant` 是附着在原植株上的战斗实体。裂隙在无人观看目标时也可直接生成致命亮茄。亮茄死亡时清宿主占用并投放战利品，实际移除时才解除原植株的采摘与生长限制。 [精准注册与简中](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L867-L870) · [虚影注册](../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L95) · [两个名称](../../../raw/current/scripts/languages/chinese_s.po#L347669-L347677) · [分派](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L414-L424) · [死亡与移除](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L196-L222)

## 裂隙调度、游离与附身

- [[reference/prefabs/rift-portals|月亮裂隙]]达到最大尺寸后，[[reference/components/lunarthrall_plantspawner|植物潮调度器]]只在 `currentrift` 缺席时登记该裂隙，只在剩余波次字段缺席时抽取波数。默认 4–6 波，`lunarthrall_plants` 的 `rare` 档 2–3 波，`often` 和 `always` 档均为 8–12 波。预告后等 4 秒，当时仍有剩余才扣一次。若这次耗尽波次，先停周期任务，有当前裂隙才启动 10 秒关门计时，随后才判断是否选点。`never` 档跳过选株和释放，仍可扣波并触发关门。优先从植物群选，找不到群才查带 `plant`、`lunarplant_target` 的野生补丁。默认最多选 3 个目标，两两间距 2.5–8，每株周围 30 内无已生成亮茄。`often` 档间距 2–10；`always` 档最多选 6 株、间距 1–14，群评分和逐株选择均不再排斥邻近亮茄。选中后按 GUID 占位，再给每株各排 0 到不足 2 秒的释放任务。常见宿主见[[reference/prefabs/berry-bushes|浆果丛]]和[[reference/prefabs/grass-saplings|草与树苗]]。 [默认值](../../../raw/current/scripts/tuning.lua#L7690-L7698) · [世界选项](../../../raw/current/scripts/worldsettings_overrides.lua#L1527-L1579) · [波次扣减](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L31-L61) · [候选与间距](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L60-L141) · [满尺寸与事件](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L147-L177) · [野生补丁](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L333-L346) · [群评分](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L365-L395) · [排斥半径](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L4) · [各宿主标签](../../../raw/current/scripts/prefabs/berrybush.lua#L257) [草](../../../raw/current/scripts/prefabs/grass.lua#L228) [树苗](../../../raw/current/scripts/prefabs/sapling.lua#L125)
- 每株释放时先取当前仍有效的裂隙。在 `AllPlayers` 中找到距裂隙严格小于 40 的玩家，即在裂隙处生一个虚影并调用 `Spawn()`，启动 15 秒 `justspawned`。这条分支不查玩家可见或存活，也不先复核目标有效。没有近门玩家才走 `InvadeTarget`，先查目标有效。若目标在至少一名可见玩家的屏距内，就从玩家屏外放出虚影；否则直接造亮茄并播放出场。目标屏距检查同样未筛玩家生死。附身事件清对应 GUID 占位，捕获虚影和虚影无目标移除不经该事件。 [释放门禁](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L30) · [屏距常量](../../../raw/current/scripts/constants.lua#L26-L27) · [虚影两路](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L284-L323) · [目标屏距](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L414-L424) [可见玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L168) · [计时](../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L8-L14) · [清位](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L213-L218) · [捕获移除](../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L80-L90) · [无目标移除](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L253-L261)
- 入侵型虚影有中等理智光环、二级捕获和位面标记，捕获回调直接移除它。[[reference/prefabs/gestalt-cage|幻灵捕获机]]在有效、近身且捕获开关开启时收取，生成二级已装填捕获机并传入位面标记。虚影的[[reference/mechanisms/ai/lunarthrall_plant_gestalt_brain|行为树]]负责找植株，[[reference/stategraphs/SGlunarthrall_plant_gestalt|附身状态图]]具体处理停捕、造亮茄和回收。 [光环与捕获配置](../../../raw/current/scripts/prefabs/lunarthrall_plant_gestalt.lua#L68-L90) · [捕获处理](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37)
- `SpawnPlant` 造独立亮茄再调用 `infest`。原植株禁采、按专用键暂停现有成长组件并加 `NOCLICK`，自身保留；亮茄追踪它并写回占用字段，按原植株视觉包围盒高度 `<2`、`<4`、其余选矮、中、高动画。原植株先被移除时，追踪器自动注销引用，亮茄不会因此退场，之后也无该宿主可恢复。读档通过 `entitytracker` 的宿主 GUID 重建追踪，主体 PostPass 有追踪目标才重做附身。 [造本体](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L319-L323) · [附着与限制](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L125-L167) · [宿主移除监听](../../../raw/current/scripts/components/entitytracker.lua#L20-L25) · [主体注册的监听](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L487-L510) · [主体读档](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L173-L178) · [保存追踪](../../../raw/current/scripts/components/entitytracker.lua#L39-L63)
- 同一裂隙直接在初始化和升级时生成[[reference/prefabs/lunar_grazer|牧者]]，牧者跟踪门户并在门户移除时退场。植物潮由满尺寸事件排波，门户移除停止后续调度，已经附着的亮茄留给自身的死亡和移除流程。 [生成牧者与满尺寸事件](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L306-L317) · [门户初始化](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L349-L358) · [牧者监听](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L355-L360) [移除响应](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L492-L498) · [植物潮撤派](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L195-L211) · [亮茄清理](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L196-L222)

## 护株、索敌和藤蔓

- 亮茄为 1000 生命，本体基础伤害 100 加 30 位面伤害。战斗组件以 1 秒为重选周期，且本体未设 `no_targeting` 才在半径 12 内搜有战斗组件的 `character`。候选还过标签门和疲惫门。以当前亮茄为中心数半径 15 内已锁同一候选的其他亮茄，达到 3 个就拒绝该候选。选中后仍需有藤蔓配额（默认 1）、未冻结，并通过距本体 2 的单个随机陆地落点，才生成藤蔓末端、扣配额并交候选给战斗组件。战斗组件对该候选仍有换敌门。受击另走尝试设敌，检查攻击者实体是否挂弹体组件；已有不同敌人时要求换敌计时空闲，开 20 秒。留敌严格 `<22`，仍需有效、在场、有战斗与存活生命组件且可被攻击。 [本体配置](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L475-L505) · [战斗常量](../../../raw/current/scripts/tuning.lua#L7671-L7686) · [候选与造藤](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L311-L388) · [组件重选](../../../raw/current/scripts/components/combat.lua#L248-L283) · [受击换敌](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L286-L299) · [外层留敌](../../../raw/current/scripts/components/combat.lua#L315-L341)

### 钻地藤蔓末端

- `lunarthrall_plant_vine_end` 由同文件的 `vineendfn` 注册，简中名为「钻地藤蔓」。公共端使用同族藤蔓动画、六朝向和 1.2 倍动画缩放。主模拟装配可受击的战斗实体，有 200 生命、基础伤害 65 加 10 位面伤害，使用 `SGlunarthrall_plant_vine`，不随存档保存。本体生成时设置 `parentplant`，接入加色、冷量转发及藤蔓名册，并把首次 `ChooseAction` 排到零延时任务。末端前进会在原位留下独立的 [[reference/prefabs/mushtree_tall_webbed_burntfx|藤节]] `lunarthrall_plant_vine`，它借用末端的显示名。[注册](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L867-L870) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347680-L347682) · [工厂](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L771-L824) · [生成和接线](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L344-L373) · [留节](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L57-L95) · [名称覆盖](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L599-L606) · [常量](../../../raw/current/scripts/tuning.lua#L7671-L7686)
- 末端读取本体的目标，有有效活目标、在攻击模式且距目标严格小于 3、冷却空闲时发出攻击事件。状态图要求存活且没有 `busy` 状态标签，已出土才可直接入攻击。第 10 帧播攻击声，第 17 帧才在末端当前位置按半径参数 4 搜战斗实体，排除本体、藤蔓、不可攻击等标签，逐个交 `combat:DoAttack` 复核受击与距离门。推进、破土和电击帧点见[[reference/stategraphs/SGlunarthrall_plant|亮茄与藤蔓状态图]]。[决策](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L633-L699) · [入态门禁](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L129-L143) · [扫描标签](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L99-L100) · [攻击帧](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L277-L306) · [最终命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1096)
- 弱藤节承接生命变化时转给仍有效的末端。末端和弱节受击可解冻仍处于冻结的本体。末端失去有效活目标或进入撤退模式后回缩，退尽藤节移除，在名册内的未死亡末端会返还配额。死亡先从名册删去且不返还配额，播放死亡动画并由生命组件安排淡出。死亡和移除都会安排剩余藤节由远及近清除，已有清理任务的藤节跳过。配额耗尽且名册空时进入疲惫，经过 5 到不足 6 秒等待和 4 秒唤醒后恢复配额并反击。冻结取消两段任务，已有疲惫或唤醒标记才重置配额。[回缩终点](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L39-L54) · [藤节转伤](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L526-L575) · [退场与清尾](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L739-L757) [回调](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L825-L853) · [死亡动画](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_vine.lua#L342-L366) [淡出](../../../raw/current/scripts/components/health.lua#L587-L603) · [配额与醒来](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L224-L275) · [冻结重置](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L180-L194)

## 死亡、直接移除和物品

- 死亡立即请求杀藤、清原植株的 `lunarthrall_plant` 占用字段、取消疲惫任务并结算掉落。基础名单为 2 个[[reference/prefabs/lunarplant-husk|亮茄外壳]]及 2 块植物肉，烧死的换名见外壳页。死亡动画事件核对当前动画后移除本体。直接移除也请求杀藤，并把可采标志设回真、恢复指定成长暂停键和撤 `NOCLICK`，这条回调没有掉落或清占用字段。若宿主仍在，读该字段的找宿主逻辑可能继续跳过它。 [基础掉落](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L25-L30) · [掉落装配](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L487-L499) · [死亡与移除](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L196-L222) · [恢复原植株](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L156-L167) · [占用门禁](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L325-L346)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。裂隙波数及目标限制随世界设置变化。关闭选株仍能扣波，最高档可在已有亮茄附近选株。仅静态核对，未实机测试。
Steam build 26797476 静态核对三项主注册，重点查钻地藤蔓末端的生成、命中、撤退与死亡回收。旧来源仅简中 PO 整文件变化，原有译名锚点和内容一致。背层、藤节和宿主仍由相关页面承接。

未运行游戏，未实测跑波、过季、战利品火烧或藤蔓的实际动画表现与联机时序。

返回 [[index/reference/prefabs/lunar-creatures-index|月灵与裂隙生物]]。
