---
title: "恶液（gelblob）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查洞穴恶液的生成标记、出现与回收、接触减速与困住角色、受伤抛块和装瓶阻断复原，以及装备和噩梦燃料的掉落。"
aliases: [gelblob, gelblobspawningground, 恶液, 暗影裂隙恶液, 软泥怪, 恶液装瓶, 恶液回吸, 恶液洞穴布点]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gelblob.lua, prefabs/cave.lua, components/gelblobspawner.lua, components/riftspawner.lua, components/shadowparasitemanager.lua, stategraphs/SGgelblob.lua, stategraphs/commonstates.lua, stategraphs/SGwilson.lua, stategraphs/SGwx78_possessedbody.lua, prefabs/messagebottle.lua, prefabs/slingshotammo.lua, components/health.lua, components/inventory.lua, components/lootdropper.lua, tuning.lua, worldsettings_overrides.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 恶液（gelblob）

## 快速判断

- 洞穴中的恶液由[[reference/components/gelblobspawner|恶液生成器]]在暗影裂隙开启后放出。600 点生命，大体型能困住角色。普通接触经[[reference/prefabs/gelblob_attach_fx|附着黏液]]减速。主模拟装配 [[reference/stategraphs/SGgelblob|SGgelblob]]，接触扫描、吞吐和回吸由任务及回调执行。工厂没有 Brain 或移动组件，保敌回调恒假。 [注册](../../../raw/current/scripts/prefabs/gelblob.lua#L966-L970) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L345895-L345897) · [装配](../../../raw/current/scripts/prefabs/gelblob.lua#L548-L611) · [保敌回调](../../../raw/current/scripts/prefabs/gelblob.lua#L362-L364) · [生命调谐](../../../raw/current/scripts/tuning.lua#L8403-L8405)
- 受伤降级会抛小黏块。把能装瓶的小块收走便切断该块的回吸机会。装备暂存在恶液身上，可随主体死亡掉落。恶液罐的投掷见[[reference/prefabs/utility-and-throwables|瓶类和投掷物]]，用罐制作的保鲜设施见[[reference/prefabs/gelblob-storage|恶液储存箱]]。 [抛块与吸收](../../../raw/current/scripts/prefabs/gelblob.lua#L395-L434) · [装瓶消耗](../../../raw/current/scripts/prefabs/messagebottle.lua#L212-L228) · [死亡](../../../raw/current/scripts/prefabs/gelblob.lua#L310-L327)

## 生成与主体归属

| 入口 | 实际装配与边界 |
|---|---|
| `gelblob` | 联网本体有物理半径覆盖值 1、部署半径 1.5 和 `shadow_aligned`、`stronggrip`、`equipmentmodel` 标签。主模拟生成背层，安装 health、combat、planarentity、planardamage、inventory、lootdropper、sanityaura 和状态图。库存普通槽为 0，仍可装备物品。 [工厂](../../../raw/current/scripts/prefabs/gelblob.lua#L513-L592) |
| `gelblobspawningground` | 恶液洞穴布点，非联网，无状态图、Brain 或专用存读回调。构造时加同名标签、`NOBLOCK` 与 `NOCLICK`，并向世界发 `ms_registergelblobspawningground`。两版简中 `NAMES` 均未收录该精确键，表中用职责称呼。 [标记工厂](../../../raw/current/scripts/prefabs/gelblob.lua#L949-L961) · [注册](../../../raw/current/scripts/prefabs/gelblob.lua#L970) |
| 小块与表现 | `gelblob_small_fx` 是可回吸或装瓶的[[reference/prefabs/eye_charge#黏着块gelblobsmallfx|小黏块]]。`gelblob_back_fx` 是宿主背层，随本体播放体型动画，见[[reference/prefabs/gestalt_trail|背层表现]]。`gelblob_item_fx` 挂在尚未落地的掉出物上，落地收尾，入库直接移除，见[[reference/prefabs/grasspartfx|掉落表现]]。 [同厂注册](../../../raw/current/scripts/prefabs/gelblob.lua#L966-L970) · [背层挂载](../../../raw/current/scripts/prefabs/gelblob.lua#L560-L561) · [前后层同步](../../../raw/current/scripts/stategraphs/SGgelblob.lua#L17-L27) · [掉出物表现](../../../raw/current/scripts/prefabs/gelblob.lua#L494-L504) |

- **布点与退册。** 洞穴主模拟挂组件后以零延时调用 `AddCaveGelSpawns`。世界已有任意同注册标记就跳过整轮，否则按不可通行边缘筛穴道，排除拓扑 ID 含 `Archive`、`Labyrinth`、`Atrium`、`Vault` 的候选，再聚合并滤掉过近点。组件构造时就监听登记事件，收到后去重登记，标记移除只从点表退册，已有恶液名册另随恶液移除更新。实际生成搜索按标记标签取附近实体。 [洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L557-L558) · [防重复](../../../raw/current/scripts/prefabs/cave.lua#L355-L363) · [地形筛选](../../../raw/current/scripts/prefabs/cave.lua#L369-L417) · [聚合与出点](../../../raw/current/scripts/prefabs/cave.lua#L420-L483) · [登记及清理](../../../raw/current/scripts/components/gelblobspawner.lua#L27-L60) · [恶液名册](../../../raw/current/scripts/components/gelblobspawner.lua#L68-L87) · [搜索](../../../raw/current/scripts/components/gelblobspawner.lua#L197-L210)
- 世界组件始终监听裂隙进出池事件，按暗影门户状态启停调度。关闭恶液仍可尝试寄生。每次调度先看当前在册数，已达上限（默认 100） 就跳过本轮查点与寄生尝试。低于上限 才从活体且非鬼魂的洞穴玩家附近查标记。单点空闲且冷却完毕时，先让寄生管理器尝试接管。接管成功后启动该点冷却并结束本次尝试。寄生分支另需暗影裂隙、非空宿主池、开启替代波、剩余波次及运气判定；详见[[reference/prefabs/shadowthrall-parasite-centipede#游离面具与宿主切换|虚空面具与寄生宿主]]。 [裂隙监听](../../../raw/current/scripts/components/gelblobspawner.lua#L27-L41) · [暗影归属](../../../raw/current/scripts/components/riftspawner.lua#L316-L323) · [玩家和标记](../../../raw/current/scripts/components/gelblobspawner.lua#L197-L210) · [外层数量门](../../../raw/current/scripts/components/gelblobspawner.lua#L217-L222) · [接管先后](../../../raw/current/scripts/components/gelblobspawner.lua#L111-L134) · [替代门](../../../raw/current/scripts/components/shadowparasitemanager.lua#L357-L379)
- 寄生未接管且 `SPAWN_GELBLOBS` 开启才预抽数量，默认每点 5–10 只。当前在册数加整批超过配置上限时，跳过这个点的恶液落点搜索。例如默认设置下当前有 99 只，符合单点条件仍可尝试寄生，恶液整批则放不下。整批通过数量门后逐只找落点，可只成功一部分。以标记附近为起点，找通行且部署无遮挡的位置，并尝试混入玩家附近偏移；本批已选落点默认间距至少 3。实际创建才入名册并进 `spawndelay`，随机延时为 0.25 秒至小于 1.25 秒。 [点与批量调谐](../../../raw/current/scripts/tuning.lua#L8394-L8402) · [落点和追踪](../../../raw/current/scripts/components/gelblobspawner.lua#L131-L194) · [数量、距离和冷却配置](../../../raw/current/scripts/worldsettings_overrides.lua#L1456-L1496)

## 接触与困住角色

- 唤醒时若尚无任务且可持久化，启动周期 0.5 秒的扫描，首次延时 0 至小于 0.1 秒。扫描时先筛含 `locomotor` 的对象，排掉飞行、幽灵、指定暗影与 `nogelblob` 等标签。主恶液新接触、已附着的距离门分别是目标物理半径加 1.2、1.35，严格小于门槛才保留，且排除已经 `suspended` 的角色。仅落在当前接触范围外、仍严格小于目标物理半径加 3 的候选可令扫描切到 0.1 秒。首次黏上目标才申请抖动，离圈解除附着。出场期间扫描先清理旧附着并返回。 [标签与扫描](../../../raw/current/scripts/prefabs/gelblob.lua#L106-L184) · [抖动入口](../../../raw/current/scripts/prefabs/gelblob.lua#L193-L197) · [唤醒任务](../../../raw/current/scripts/prefabs/gelblob.lua#L338-L342) · [半径](../../../raw/current/scripts/prefabs/gelblob.lua#L548-L558)
- 大体型尚无悬浮对象时，在严格小于 0.5 的距离内，向有状态图、当前未悬浮、未骑乘且无 `wereplayer` 的玩家或 `possessedbody` 发 `suspended`。角色状态图另检查存活和有效宿主，入态记宿主并回送 `playersuspended`，此后每次更新跟随宿主位置。主恶液验证角色状态及其中记录的宿主、自身活着后，先丢已有装备、释放旧对象，再记录新对象和计时。 [主恶液近距检查](../../../raw/current/scripts/prefabs/gelblob.lua#L130-L144) · [归属与接受](../../../raw/current/scripts/prefabs/gelblob.lua#L245-L251) · [建立悬浮](../../../raw/current/scripts/prefabs/gelblob.lua#L288-L300) · [玩家事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2070-L2078) · [玩家入态与跟随](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15005-L15059) · [附身躯体事件](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L665-L672) · [附身躯体入态](../../../raw/current/scripts/stategraphs/SGwx78_possessedbody.lua#L4152-L4179)
- 第一次更新延后 1 秒，之后每 0.5 秒。正常走前三次消化，第四次发 `abouttospit` 并切 `spit`，另开 38 帧的单次任务，届时再尝试消化、偷装备并吐出。消化要求仍处于该恶液的悬浮状态，按 combat 结算，调谐为普通 20、位面 20。处于带 `electrocute` 标签的电击循环或后摇时，周期更新只发准备吐出的事件，暂不推进计数。 [消化及任务](../../../raw/current/scripts/prefabs/gelblob.lua#L253-L300) · [伤害调谐](../../../raw/current/scripts/tuning.lua#L8403-L8405) · [电击标签](../../../raw/current/scripts/stategraphs/commonstates.lua#L1509-L1514) · [电击后摇标签](../../../raw/current/scripts/stategraphs/commonstates.lua#L1570-L1572)
- 偷装备从可卸、允许恶液装备、无 `nosteal` 的槽位随机选一件，`stronggrip` 护住角色手槽，随后依次尝试卸下和装备。大变中会先偷再释，小体型转换路径直接释，悬浮角色死亡也会偷再释。正常完成消化和悬浮角色死亡会请求爆出，清理任务与引用后，在角色仍有效时触发吐出，并暂撤每击上限、请求对自身扣去固定调谐值 `0.5 × GELBLOB_HEALTH`（默认 300），随后把每击上限设回工厂公式 `GELBLOB_HEALTH / NUM_SIZES`（默认 200）。 [装备筛选](../../../raw/current/scripts/prefabs/gelblob.lua#L199-L221) · [吐出与自损](../../../raw/current/scripts/prefabs/gelblob.lua#L223-L243) · [角色死亡](../../../raw/current/scripts/prefabs/gelblob.lua#L303-L308) · [缩体分支](../../../raw/current/scripts/prefabs/gelblob.lua#L371-L393)

## 缩体抛块、装瓶和回吸

- 工厂初始满血 600，单击上限 200。负生命变化先用新百分比计算最多 6 个生命段，再加上将段数除以 2 向上取整的值，初始 9 级。降至 1–3 级进小体，4–6 级为中体，7–9 级为大体；从大体一次跨到小体走直接释人分支。抛块数是新旧等级差，降到零再加 1 块，每块追踪原本体。启用回收标记后，醒着的本体最多抛 3 块，休眠为 0 块。 [级数常量](../../../raw/current/scripts/prefabs/gelblob.lua#L100-L104) · [降级与抛块](../../../raw/current/scripts/prefabs/gelblob.lua#L366-L414) · [每击上限](../../../raw/current/scripts/prefabs/gelblob.lua#L565-L569)
- 小块抛出 16 帧后落地，醒着时每 0.2 秒查原主。活主在水平距离严格小于 1 时优先吸收，活主较远才看是否有人登记长动作，登记期间停下等收集。每吸一块增加一级、最多九级，跨体型门时转成长动画，按至少 `600/9` 的量请求治疗。失去活主的小块，有 `lifespan` 计时就原地停留，无该计时走消退。 [回吸与收集优先序](../../../raw/current/scripts/prefabs/gelblob.lua#L658-L702) · [抛落](../../../raw/current/scripts/prefabs/gelblob.lua#L770-L797) · [收集登记及离态清除](../../../raw/current/scripts/prefabs/gelblob.lua#L827-L832) · [收集回调](../../../raw/current/scripts/prefabs/gelblob.lua#L879-L888) · [吸收回血](../../../raw/current/scripts/prefabs/gelblob.lua#L416-L435)
- 空瓶装的是实际注册 `gelblob_small_fx`，成功时删原块，产出恶液罐。把恶液罐掷到可视陆地或平台会放出新小块并开一天寿命，开阔水面走漂浮消失。弹弓命中处可通行时也能放出小块，随后取消可装瓶标签。放出的块不继承受伤本体的 `mainblob` 追踪。 [装瓶结算](../../../raw/current/scripts/prefabs/messagebottle.lua#L212-L228) · [掷罐结算](../../../raw/current/scripts/prefabs/messagebottle.lua#L388-L403) · [弹弓落点](../../../raw/current/scripts/prefabs/slingshotammo.lua#L665-L676) · [弹药释放](../../../raw/current/scripts/prefabs/gelblob.lua#L815-L825)

## 死亡、回收与存读

- 主体死亡时立刻释放悬浮者、停止接触任务、解除附着、丢掉装备并执行掉落。正常池为噩梦燃料固定 4 份，另以 0.8、0.6 基础概率各检一份，走通用运气修正。休眠死亡直接移除，醒着则去点击和存档资格，动画退场见 [[reference/stategraphs/SGgelblob#电击和退场|死亡状态]]。活体单纯休眠只停接触并直接移除附着层。 [掉落池](../../../raw/current/scripts/prefabs/gelblob.lua#L14-L22) · [概率结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L226) · [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) · [死亡与休眠](../../../raw/current/scripts/prefabs/gelblob.lua#L310-L353)
- 暗影裂隙关闭后，调度每次逻辑检查从名册取当前一项调用 `DoDespawn`，移除后才出册。回收先清概率掉落表再调用 `Kill`；仍用死亡回调丢装备。出场无敌可暂挡 `Kill`，回收标记与清表已先执行。某点最后一只在册恶液移除或寄生接管成功时，开始点冷却，默认 `5 × total_day_time`，即 5 个整日共 2400 秒。关闭状态清空整册后清掉冷却并停更。 [回收调度](../../../raw/current/scripts/components/gelblobspawner.lua#L212-L243) · [移除退册](../../../raw/current/scripts/components/gelblobspawner.lua#L68-L87) · [接管冷却](../../../raw/current/scripts/components/gelblobspawner.lua#L119-L124) · [冷却](../../../raw/current/scripts/tuning.lua#L8402) · [整日时长](../../../raw/current/scripts/tuning.lua#L19-L29) · [回收调用](../../../raw/current/scripts/prefabs/gelblob.lua#L330-L335) · [无敌检查](../../../raw/current/scripts/components/health.lua#L486-L490) · [Kill](../../../raw/current/scripts/components/health.lua#L529-L536) · [生命门](../../../raw/current/scripts/components/health.lua#L614-L639)
- 主体字段保存非满级等级与左右外观组合，读档按等级计算体型。仅当所算体型与当前体型不同且状态图带 `idle` 标签时，才重入空闲并随机动画帧。生命与可存档装备由各组件另存，悬浮对象、消化计数和接触任务留在运行期。世界调度另存本体与标记的 GUID 及点冷却，按存下的剩余秒数恢复可找到的点。找回本体却找不到旧标记时用该本体作为名册中的标记键。 [主体存读](../../../raw/current/scripts/prefabs/gelblob.lua#L437-L461) · [悬浮与任务初值](../../../raw/current/scripts/prefabs/gelblob.lua#L548-L558) · [生命](../../../raw/current/scripts/components/health.lua#L155-L183) · [保存装备](../../../raw/current/scripts/components/inventory.lua#L208-L217) · [恢复装备](../../../raw/current/scripts/components/inventory.lua#L306-L314) · [调度器存读](../../../raw/current/scripts/components/gelblobspawner.lua#L250-L301)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。关闭恶液仍可能先触发寄生。单点尝试数、全图上限和间距可调，默认点冷却五整日，存档保留剩余秒数。仅静态核对，未实机测试。
- 2026-11-22，按 Steam buildid 26474873 静态追踪主体注册、洞穴调度、接触与角色事件、减血与回吸、装瓶、死亡及存读。动画资源、网络表现和实机触发留待运行验证。
- Steam build 26797476 复核恶液洞穴布点、标签搜索、移除及读档关系，未运行新旧地图验证布点数量。

返回 [[index/reference/prefabs/special-encounters-index|拟态与特殊遭遇]]。
