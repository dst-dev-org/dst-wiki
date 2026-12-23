---
title: "眼骨与星空：切斯特与哈奇（chester_eyebone、hutch_fishbowl）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "眼骨与星空召唤切斯特与哈奇，涉及 30 格内生成、创建或入包时排定的 1 秒标签检查、死亡后 1 天重生和存档。普通切斯特与地面眼骨一同从世界档恢复时，旧 ID 命中可在后置加载阶段重新登记随从。切斯特满月变身为暗影 12 格共享容器或雪 9 格冷藏，哈奇有普通、音乐与河豚三形态。切斯特／眼骨四套皮肤、哈奇／星空两套皮肤各有独立注册，新生成伙伴时传入召唤物关联的皮肤。"
aliases: ["chester_eyebone", "hutch_fishbowl", "chester", "hutch", "眼骨", "星空", "切斯特", "哈奇", "暗影切斯特", "雪切斯特", "音乐哈奇", "河豚哈奇", "chester_horn", "chester_lamb", "chester_mystical", "chester_walrus", "chester_eyebone_horn", "chester_eyebone_lamb", "chester_eyebone_mystical", "chester_eyebone_walrus", "hutch_fantasy", "hutch_swamp", "hutch_fishbowl_fantasy", "hutch_fishbowl_swamp", "扭曲切斯特", "羊毛切斯特", "水晶切斯特", "一角海象切斯特", "扭曲眼骨", "羊毛眼骨", "水晶眼骨", "一角海象眼骨", "青蛙王子哈奇", "空洞凝视哈奇", "蝌蚪王子星空", "斗鱼蛮力星空"]
tags: [prefab, item, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/chester_eyebone.lua", "prefabs/hutch_fishbowl.lua", "prefabs/chester.lua", "prefabs/hutch.lua", "stategraphs/SGchester.lua", "components/container.lua", "components/follower.lua", "components/leader.lua", "components/amorphous.lua", "components/perishable.lua", "components/health.lua", "containers.lua", "prefabs/pocketdimensioncontainers.lua", "prefabs/pocketdimensioncontainer_defs.lua", "prefabs/corpses_defs.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "skins_defs_data.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 眼骨与星空：切斯特与哈奇（chester_eyebone、hutch_fishbowl）

本页覆盖两件物品注册 `chester_eyebone`、`hutch_fishbowl`，以及两份伙伴本体 `chester`、`hutch` 的最小必要行为。物品↔生物的通用绑定模型在 [[reference/prefabs/beef-bell#绑定总则]]，本页只写这两条链自己的触发条件、容器与变身；皮肤与附属光效只列注册归属。

## 快速判断

- 职责与适用：眼骨是切斯特的 `leader` 兼存档／重生计时宿主，星空是哈奇的同构版本；伙伴本体是可开的容器生物（普通 9 格、暗影 12 格），不是宠物物品。[眼骨工厂](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L218-L281)、[星空工厂](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L174-L230)
- 优先使用：查生成／重生看[召唤与重生](#召唤与重生)；查格数、保鲜、共享容器看[伙伴容器总则](#伙伴容器总则)；查切斯特变身看[切斯特的三形态](#切斯特的三形态)；查哈奇看[哈奇的三形态](#哈奇的三形态)。
- 重要副作用：普通／雪切斯特与三种哈奇死亡时本地容器 `DropEverything`；暗影切斯特没有本地容器，物品留在世界共享口袋容器；召唤物保留并进入 1 天冷却（图标闭眼／鱼翻肚）；切斯特变身会对每格各消耗一件：单件满格清空，叠放时每格剩的栈继续处理（暗影搬进本世界共享口袋容器、雪保留本地 9 格容器）；雪切斯特另给容器加冷藏倍率。[死亡掉落](../../../raw/current/scripts/stategraphs/SGchester.lua#L138-L151)、[变身门槛](../../../raw/current/scripts/prefabs/chester.lua#L498-L553)
- 修改边界：容器接口语义见 [[reference/components/container]]；脑与动画（`chesterbrain`／`SGchester`）不展开；皮肤细节只写 `linked_skinname` 传递；两件物品的世界生成点不在本页范围；`chesterlight`、`chester_transform_fx`、`hutch_music_light_fx`、`hutch_move_fx`、`shadow_chester_swirl_fx` 归各自 FX／光源页。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `chester_eyebone` | `fn()`：Transform／AnimState／MiniMap／Network → `MakeInventoryPhysics` → 小地图图标优先级 7 → tag `chester_eyebone`／`irreplaceable`／`nonpotatable` → bank `eyebone`、build `chester_eyebone_build`、播 `dead` → `SetPristine`；主模拟 `EyeboneState="NORMAL"`、`inventoryitem`（`SetSinks(true)`、拾取回调）、`inspectable`（`getstatus`）、`leader`，`DoTaskInTime(1, FixChester)`。[L218-L281](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L218-L281) | 物品；`irreplaceable` 阻止进暗影口袋容器；`OnSave` 存形态与剩余重生时间，`OnLoad` 按形态换图标浮动物。 |
| `hutch_fishbowl` | `fn()`：同上骨架，小地图图标 `hutch_fishbowl.png`、tag `hutch_fishbowl`／`irreplaceable`／`nonpotatable`、bank `fishbowl`／build `hutch_fishbowl`、播 `idle_loop`；主模拟设 `fishAlive`／`fishDead` 图标、`inventoryitem`（`SetSinks(true)`、拾取回调）、`inspectable`（`getstatus`）、`leader`，`DoTaskInTime(1, FixHutch)`。[L174-L230](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L174-L230) | 物品；用「鱼活／鱼死」两张物品图表示冷却；只存剩余重生时间，没有形态字段。 |
| `chester` | `create_chester()`：pristine tag `companion`／`character`／`scarytoprey`／`chester`／`notraptrigger`／`noauradamage`／`devourable`／`NOBLOCK`／`nolifedrainable`；`container_proxy` 在 `SetPristine` 前挂好；主模拟依次挂 `maprevealable`、`combat`、`health`（3×Wilson 血量＋再生）、`inspectable`、`locomotor`（走 3／跑 7）、`embarker`／`drownable`、`follower`、`knownlocations`、小可燃体、`container`（`WidgetSetup("chester")`）、`sleeper`、`SGchester`、`chesterbrain`。[L604-L730](../../../raw/current/scripts/prefabs/chester.lua#L604-L730) | 生物；监听 `isfullmoon` 与 `onclose` 检查变身；`OnSave` 存 `ChesterState`。 |
| `hutch` | `create_hutch()`：同一 SG／Brain，多一个 `Light`、`acidinfusible`，`container` 用 `WidgetSetup("hutch")`，主模拟末尾加 `amorphous` 并注册三形态。[L346-L470](../../../raw/current/scripts/prefabs/hutch.lua#L346-L469) | 生物；只有哈奇有 `amorphous` 形态组件；`SGchester` 的 death 状态两者共用。 |

**名称核验**：`chester_eyebone`＝**眼骨**、`hutch_fishbowl`＝**星空**、`chester`＝**切斯特**、`hutch`＝**哈奇**，四个 `NAMES` 键各命中一次。[眼骨](../../../raw/current/scripts/languages/chinese_s.po#L344295-L344297)、[切斯特](../../../raw/current/scripts/languages/chinese_s.po#L344290-L344292)、[星空](../../../raw/current/scripts/languages/chinese_s.po#L346805-L346807)、[哈奇](../../../raw/current/scripts/languages/chinese_s.po#L346800-L346802)

## 关键流程

两条链共用「物品 leader + 伙伴 follower + 容器」骨架，差别在召唤／重生与变身。

### 召唤与重生

- **首次生成**：`SpawnChester`／`SpawnHutch` 在物品位置 30 格内找可行走落点（12 次尝试；哈奇额外排除洞口），生成本体并把 `linked_skinname`／`skin_id` 传给伙伴，使其套用召唤物的皮肤。[切斯特生成](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L107-L127)、[哈奇生成](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L51-L75)
- **按标签找伙伴**：召唤物创建时（含读档重建）安排 `FixChester`／`FixHutch` 在 1 秒后检查，入包时若没有待执行的 `fixtask` 也会安排一次。找到带 `chester`／`hutch` 标签的伙伴时，刷新活体图标、登记死亡监听，并在需要时更新 follower 的 leader。[眼骨补绑](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L151)、[拾起](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L180-L184)、[眼骨创建](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L270-L273)、[星空补绑](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L91-L102)、[星空拾起](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L142-L146)、[星空创建](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L220-L225)
- **死亡与冷却**：物品在绑定时给伙伴登记 `death` 监听，死亡即 `StartRespawn(inst, TUNING.CHESTER_RESPAWN_TIME／HUTCH_RESPAWN_TIME)`；两者都是 1 个总日（480 秒）。冷却期间眼骨闭眼、星空显示死鱼，`inspectable.getstatus` 返回 `WAITING`。[切斯特冷却](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L158-L165)、[哈奇冷却](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L109-L118)、[常量](../../../raw/current/scripts/tuning.lua#L1260-L1268)
- **标签检查未找到伙伴时**：眼骨闭眼，任务运行时有 `inventoryitem.owner` 才按剩余冷却安排重生。星空有 owner 时也按剩余冷却安排重生。星空无 owner 且剩余冷却大于 0 时切成死鱼图，并安排 `fishalivetask` 恢复图标。[眼骨检查](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L167-L178)、[星空检查](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L120-L140)
- **存读档**：物品自己的 `OnSave` 只存 `respawntimeremaining`（切斯特另存 `EyeboneState`）；`OnLoad` 恢复到 `GetTime()+remaining`；有剩余计时时读档不立即开眼。伙伴本体的 `chester`／`hutch` 实体由容器组件与自身存档负责；召唤物不保存伙伴的完整记录，但 `leader` 组件会按通用行为另存 follower 的 GUID。[眼骨存读](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L186-L212)、[星空存读](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L148-L168)
- **到点生成**：已排定的 `respawntask` 触发 `RespawnChester`／`RespawnHutch`，先复用世界里同 tag 的伙伴，找不到才在物品当前位置 30 格内生成——所以把眼骨／星空带走会改变下次出现的位置，物品丢在地上也会在它附近生成。[RespawnChester](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L153-L156)、[RespawnHutch](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L104-L107)

### 伙伴容器总则

这是本批「伙伴容器」的共享主章节；容器组件本身的接口、槽位检查与存档语义只在 [[reference/components/container#关键接口]] 维护，本节只列两份伙伴的配置差异。

| 形态 | 槽数 | 保鲜／腐坏 | 过滤与实现 | 证据 |
|---|---:|---|---|---|
| 普通切斯特 | 9（3×3） | 无额外倍率 | `container` 组件 + `WidgetSetup("chester")`；默认 `itemtestfn` 为空；仍受 `inventoryitem` 的 `cangoincontainer`／`canonlygoinpocket` 等基础标记限制 | [参数](../../../raw/current/scripts/containers.lua#L72-L89)、[挂载](../../../raw/current/scripts/prefabs/chester.lua#L386-L394) |
| 雪切斯特 | 9（3×3） | `fridge`：`PERISH_FRIDGE_MULT=0.5` | 仍是普通 `container`，由宿主 tag 影响内部 `perishable` 的 owner 判定 | [形态](../../../raw/current/scripts/prefabs/chester.lua#L458-L476)、[倍率](../../../raw/current/scripts/components/perishable.lua#L109-L116) |
| 暗影切斯特 | 12（3×4） | 物品 owner 变成 `shadow_container`，其定义带 `spoiler`：再乘 `PERISH_GROUND_MULT=1.5` | 不用本地 `container`，改 `container_proxy` 指向本世界共享的 `shadow_container`；该容器 `itemtestfn` 拒绝 `irreplaceable` | [形态](../../../raw/current/scripts/prefabs/chester.lua#L433-L456)、[口袋容器](../../../raw/current/scripts/prefabs/chester.lua#L382-L431)、[容器定义](../../../raw/current/scripts/containers.lua#L97-L123)、[口袋定义](../../../raw/current/scripts/prefabs/pocketdimensioncontainer_defs.lua#L3-L7) |
| 哈奇（普通／河豚／音乐） | 9（3×3） | 无额外倍率 | 三种形态共用同一个 `container`，`WidgetSetup("hutch")` 直接复用 `params.chester` | [参数](../../../raw/current/scripts/containers.lua#L134-L137)、[挂载](../../../raw/current/scripts/prefabs/hutch.lua#L428-L433) |

- **开关与死亡**：`onopenfn`／`onclosefn` 把容器开合转成 `SGchester` 的 `open`／`close`；变身、受击与死亡期间 `canbeopened=false`。死亡状态先禁用开箱，并对本地 `container` 执行 `DropEverything`；暗影切斯特没有本地 `container`，其物品留在共享口袋容器，不随死亡掉出。[开合接线](../../../raw/current/scripts/stategraphs/SGchester.lua#L52-L66)、[死亡掉落](../../../raw/current/scripts/stategraphs/SGchester.lua#L138-L151)、[口袋容器工厂](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L25-L69)
- **共享口袋容器与代理两端**：切斯特的 `container_proxy` 在 `SetPristine` 前创建，两端都有。主模拟在 `MorphShadowChester`／`OnLoadPostPass` 里绑定 `shadow_container`，客户端通过 `AttachOpener` 取得 opener。换一只暗影切斯特仍能看到同一分片的物品。主实体的注册、储物和同步见 [[reference/prefabs/magician_chest#暗影共享储藏|暗影共享储藏]]。[绑定](../../../raw/current/scripts/prefabs/chester.lua#L382-L384)
- **搬家顺序**：`MorphChester` 先逐格 `RemoveItem(GetItemInSlot(i)):Remove()`（未传 `wholestack`，每格只消耗一件），再 `MorphShadowChester` 切代理；代理逐格 `RemoveItemBySlot` 再 `GiveItem` 到口袋容器，搬不进的（例如 `irreplaceable`）掉在脚下，最后移除本地 `container`。单件满格变身后无剩余；叠放满格只剩的栈由代理搬入；雪形态不换代理，剩余栈留在本地 9 格容器。反向没有搬运代码：形态判定只从 `NORMAL` 出发，暗影／雪不会再变回或互换。[搬移](../../../raw/current/scripts/prefabs/chester.lua#L401-L431)
- **保鲜口径**：`perishable` 读取物品的 owner（容器宿主）tag：雪切斯特的物品 owner 是切斯特本体（`fridge`，0.5）；暗影切斯特的物品 owner 是 `shadow_container`，其定义带 `spoiler`（再乘 1.5）；普通切斯特与哈奇的容器 owner 两者都不带，保持 1.0。不要写成「切斯特会保鲜」或「暗影切斯特同样冷藏」。[保鲜判定](../../../raw/current/scripts/components/perishable.lua#L63-L89)、[常量](../../../raw/current/scripts/tuning.lua#L2087-L2093)

### 切斯特的三形态

变身是**满月 + 容器关闭 + 每格都满 + 全同类**四道门同时成立，缺一不变：`_chesterstate` 必须是 `NORMAL`、`TheWorld.state.isfullmoon` 为真、`container:IsOpen()` 为假；逐个槽位不得为空，且全部 `nightmarefuel` 才 `canShadow`，全部 `bluegem` 才 `canSnow`。[CanMorph](../../../raw/current/scripts/prefabs/chester.lua#L498-L526)

触发点是 `WatchWorldState("isfullmoon", CheckForMorph)` 与容器 `onclose`；条件满足后进 `transition`，第 56 帧放 `chester_transform_fx` 烟、第 60 帧执行 `MorphChester`。`MorphChester` 再次检查门后逐格 `RemoveItem(GetItemInSlot(i)):Remove()`：未传 `wholestack` 时每格只消耗一件，单件满格即清空，叠放满格则只减少每格 1 件；随后按 `canShadow`／`canSnow` 二选一（9 格容器下两者不会同时为真）。暗影形态把剩余栈交给代理搬入口袋容器，雪形态保留本地 9 格容器。[状态接线](../../../raw/current/scripts/prefabs/chester.lua#L528-L553)、[transition 帧位](../../../raw/current/scripts/stategraphs/SGchester.lua#L280-L329)

| 形态 | 结果 | 图标／状态同步 |
|---|---|---|
| 普通 | 9 格容器；无 `fridge`／`spoiler`／`shadow_aligned` | `chester.png`；`_chesterstate=NORMAL` |
| 雪 | 9 格容器 + `fridge`；开启霜息（`frostbreath`）；保留普通容器 | `chestersnow.png`；给眼骨 `MorphSnowEyebone`，物品图切雪版 |
| 暗影 | 移除 `fridge`、加 `spoiler`＋`shadow_aligned`；改用 12 格共享口袋容器；`tophat_fx` 覆盖层 | `chestershadow.png`；给眼骨 `MorphShadowEyebone`；开箱时生成 `shadow_chester_swirl_fx` 旋涡 |

- 变身是单向的：`CanMorph` 只看 `NORMAL`，所以雪／暗影不会再被满月流程改变；只有 `DebugMorph`（`BRANCH == "dev"`）或旧档 `OnPreLoad` 会直接把形态设为雪／暗影。[单向](../../../raw/current/scripts/prefabs/chester.lua#L535-L575)、[读档](../../../raw/current/scripts/prefabs/chester.lua#L569-L582)
- 存档／旧档：切斯特存 `ChesterState` 字符串，`OnPreLoad` 直接重跑对应 `DoMorph`；旧档暗影形态在 `POPULATING` 时先用本地容器 `WidgetSetup("shadowchester")` 读，`OnLoadPostPass` 再切代理并搬入现存物品。眼骨另存 `EyeboneState`，读档时按保存的形态恢复图标。已关联的普通切斯特和地面眼骨分别从世界记录恢复时，若旧 ID 命中带 `follower` 的新切斯特，眼骨的 `leader` 在 `LoadPostPass` 阶段重建随从关系。眼骨构造时仍会安排 `FixChester`，找到伙伴后登记冷却所用的死亡监听。[切斯特存读](../../../raw/current/scripts/prefabs/chester.lua#L565-L584)、[眼骨形态](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L186-L212)、[随从登记](../../../raw/current/scripts/components/leader.lua#L291-L303)、[眼骨死亡监听](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L151)。完整链路见 [[reference/mechanisms/network-state/saved-entity-reference-rebind#世界载入分两步恢复对象和关系|世界载入的引用重绑]]。

### 哈奇的三形态

哈奇用 `amorphous` 按容器内容选形态，优先级是 `FUGU`（河豚）→ `MUSIC`（音乐盒）→ `NORMAL`；每个形态声明的 `itemtags` 都要能在容器里找到至少一件带该 tag 的物品，全部命中才选它。`FUGU` 要求 `lightbattery`＋`pointy`，`MUSIC` 要求 `lightbattery`＋`band`，`NORMAL` 无标签、作为兜底。[形态表](../../../raw/current/scripts/prefabs/hutch.lua#L286-L323)、[选择逻辑](../../../raw/current/scripts/components/amorphous.lua#L84-L109)

- **触发时机**：`itemget`／`itemlose` 只在容器关闭时检查，`onclose` 再检查一次；容器开着或哈奇已死时不切。切换走 `morph` 状态（36 帧烟）。[检查](../../../raw/current/scripts/components/amorphous.lua#L11-L15)、[SG morph](../../../raw/current/scripts/stategraphs/SGchester.lua#L332-L384)
- **河豚形态**：build `hutch_pufferfish_build`，暗光（半径 2.1）；若 `pointy` 物品带 `finiteuses`，受到攻击时反弹 `HUTCH_PRICKLY_DAMAGE=30`，并按该物品的 `weapon.attackwear`（缺省 1）消耗耐久。[伤害反弹](../../../raw/current/scripts/prefabs/hutch.lua#L138-L168)、[常量](../../../raw/current/scripts/tuning.lua#L3247-L3249)
- **音乐形态**：build `hutch_musicbox_build`，蓝光；需要 `lightbattery` 与 `band`（`one_man_band`）同时存在才启用音乐电池：加 `sanityaura`（`SANITYAURA_MED`）、循环 `one_man_band` 音效并生成 3 个 `hutch_music_light_fx` 地面辉光；`band` 的 `fueled` 在容器内持续消耗，失效即移除光环与辉光。[电池分支](../../../raw/current/scripts/prefabs/hutch.lua#L191-L259)、[辉光生成](../../../raw/current/scripts/prefabs/hutch.lua#L173-L189)
- **普通形态**：`hutch_build`；有 `lightbattery` 时开 Light（半径 2.5、强度 .8），没有则关灯。形态与容器槽数无关，三种都还是 9 格。[灯光](../../../raw/current/scripts/prefabs/hutch.lua#L95-L130)
- **形态存档**：`amorphous:OnSave` 只保存非兜底形态；读档 `OnLoad` 找回同名 form，`OnLoadPostPass` 再补一次 `CheckBattery`，所以读档后的灯光／音乐按当时的容器内容恢复。[存读](../../../raw/current/scripts/components/amorphous.lua#L30-L47)、[重查电池](../../../raw/current/scripts/prefabs/hutch.lua#L338-L344)

### 死亡、皮肤与存读档

- **死亡**：切斯特与哈奇共用 `SGchester`；`death` 状态禁用开箱，且只对本地 `container` 执行 `DropEverything`（暗影切斯特无本地 container，不清共享口袋容器），再播死亡动画；默认不入尸，尸体在 `health` 的淡出计时（2 秒）后侵蚀，只有通用成尸门（如变种秃鹫留存）才可能转成 `chestercorpse`。[death](../../../raw/current/scripts/stategraphs/SGchester.lua#L137-L155)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1327-L1336)
- **冷却与物品**：伙伴死亡时，召唤物的 death 监听把剩余时间写进 `respawntime`；眼骨立刻闭眼、星空立刻切死鱼图，物品本身不会被消耗或转交。[冷却](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L165)、[星空](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L91-L118)
- **存读档**：容器内容由 `container:OnSave` 存在伙伴实体上。眼骨／星空存剩余冷却时间，眼骨还存形态，哈奇的 `amorphous` 另存形态名。召唤物的 `leader` 组件另存已登记普通随从的 GUID。地面眼骨与普通切斯特的后置登记条件见[切斯特的三形态](#切斯特的三形态)中的存档说明。`FixChester`／`FixHutch` 各自按标签独立检查。[容器存档](../../../raw/current/scripts/components/container.lua#L1278-L1308)、[眼骨存读](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L186-L212)、[随从列表](../../../raw/current/scripts/components/leader.lua#L276-L289)

#### 皮肤配对与形态外观

| 伙伴皮肤（base 为 `chester` 或 `hutch`） | 召唤物皮肤（base 为 `chester_eyebone` 或 `hutch_fishbowl`） |
|---|---|
| 扭曲切斯特 `chester_horn` | 扭曲眼骨 `chester_eyebone_horn` |
| 羊毛切斯特 `chester_lamb` | 羊毛眼骨 `chester_eyebone_lamb` |
| 水晶切斯特 `chester_mystical` | 水晶眼骨 `chester_eyebone_mystical` |
| 一角海象切斯特 `chester_walrus` | 一角海象眼骨 `chester_eyebone_walrus` |
| 青蛙王子哈奇 `hutch_fantasy` | 蝌蚪王子星空 `hutch_fishbowl_fantasy` |
| 空洞凝视哈奇 `hutch_swamp` | 斗鱼蛮力星空 `hutch_fishbowl_swamp` |

每行的伙伴皮肤用 `granted_items` 登记配发对应的召唤物皮肤，后者以伙伴皮肤名为 `build_name_override`。库存关联也按表登记。[切斯特注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3305-L3399)、[哈奇注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7169-L7215)、[眼骨库存关联](../../../raw/current/scripts/skins_defs_data.lua#L4791-L4794)、[星空库存关联](../../../raw/current/scripts/skins_defs_data.lua#L4883-L4884)、[简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L398390-L398427)、[哈奇与星空皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L402335-L402352)

- 应用召唤物皮肤时刷新物品外观，并将共享 build 名写入 `linked_skinname`。清除时恢复外观并清空该字段。眼骨沿用当前开眼／闭眼及暗影／雪形态图标后缀，星空沿用活鱼／死鱼图标后缀。[应用与清除](../../../raw/current/scripts/prefabskin.lua#L2159-L2212)、[眼骨图标](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L17-L43)、[眼骨形态图标](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L72-L98)、[星空图标](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L10-L42)
- 重生时先尝试绑定现成伙伴，走新生成分支时才把 `linked_skinname` 和召唤物的 `skin_id` 交给 `SpawnPrefab`。本体的 `SetBuild` 依当前形态覆盖动画符号（切斯特 `_shadow`／`_snow`，哈奇 `_puffer`／`_music`，普通型用无后缀符号）。清除皮肤后恢复当前形态的默认 build。[切斯特生成](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L113-L128)、[切斯特重生与补绑](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L156)、[哈奇生成](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L60-L75)、[哈奇重生与补绑](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L91-L107)、[切斯特外观](../../../raw/current/scripts/prefabs/chester.lua#L104-L124)、[哈奇外观](../../../raw/current/scripts/prefabs/hutch.lua#L261-L291)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：leader（眼骨／星空） | 物品作为伙伴的 leader；死亡监听用于启动重生计时 | 仅主模拟；物品被拾取／移除不主动杀伙伴，伙伴死亡解绑后由计时重绑 | [[reference/components/leader#关键接口]]；[接线](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L261-L261) |
| 组件：follower（切斯特／哈奇） | `SetLeader(眼骨／星空)`；带 `inventoryitem` 的 leader 自动 leashing | 仅主模拟；`startfollowing`／`stopfollowing` 控制 `companion` tag | [[reference/components/follower#生命周期与实际跟随]]；[接线](../../../raw/current/scripts/prefabs/chester.lua#L666-L669) |
| 组件：container（切斯特／哈奇） | 9 格本地容器，开合驱动 SG；普通／雪切斯特与三种哈奇死亡时本地容器 `DropEverything`，暗影形态已无本地 container | 仅主模拟；雪切斯特靠宿主 `fridge` tag 改腐坏倍率 | [[reference/components/container#关键接口]]；[接线](../../../raw/current/scripts/prefabs/chester.lua#L386-L394) |
| 组件：container_proxy（暗影切斯特） | 指向本世界 `shadow_container`（主容器 12 格、拒收 irreplaceable） | 两端在 pristine 前创建；主模拟 `SetMaster` 绑定主容器，客户端走 `AttachOpener`；变暗影时搬运并移除本地 container | [[reference/components/container-proxy#关键接口]]；[接线](../../../raw/current/scripts/prefabs/chester.lua#L382-L384) |
| 组件：amorphous（哈奇） | 按容器内 `lightbattery`／`pointy`／`band` 选形态 | 仅主模拟；容器关闭且未死亡才检查 | [选择逻辑](../../../raw/current/scripts/components/amorphous.lua#L84-L109) |
| 组件：damagereflect（河豚哈奇） | `pointy` 物品在场时反弹 30，并消耗物品耐久 | 仅主模拟；随形态进出增减组件 | [[reference/components/damagereflect#关键接口]]；[接线](../../../raw/current/scripts/prefabs/hutch.lua#L213-L224) |
| SG／Brain：`SGchester`／`chesterbrain` | 开合、变身、死亡、跟随与睡眠 | 两种伙伴共用；哈奇另用 `morph` 状态 | [SG](../../../raw/current/scripts/stategraphs/SGchester.lua#L280-L384) |
| FX：`chesterlight`／`chester_transform_fx`／`shadow_chester_swirl_fx`／`hutch_music_light_fx`／`hutch_move_fx` | 变身光柱、切换烟、暗影开箱旋涡、音乐地光、哈奇移动尘土 | 均由 SG 或 `CheckBattery` 生成，不是物品模型 | [[reference/prefabs/cavelight_small]]、[[reference/prefabs/werebeaver_transform_fx]]、[[reference/prefabs/gestalt_trail]]、[[reference/prefabs/wormlight]]、[[reference/prefabs/lavae_move_fx]] |
| 关联 Prefab：`chestercorpse` | 通用成尸门通过时替换死亡实体 | 默认不生成 | [定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1327-L1336) |

## 典型接入

### 给自定义容器伙伴复用切斯特的满月变身门

- 前提与选择：只借鉴 `CanMorph` 的四道门与「每格消耗一件」的 `RemoveItem(...)` 顺序；不要直接调用切斯特的 `MorphChester`，它绑定 `_chesterstate`、眼骨、口袋容器等原版字段。单件满格会清空；叠放满格时每格只消耗一件，余栈留在槽里，后续按自定义形态决定搬移或保留。**示例只做门检查，不消费物品、不切换形态**；实际一次转形应在确认条件后进入自己的 transition／DoMorph，摘除 `isfullmoon` 与 `onclose` 监听并写入新形态，否则同一满月反复关箱会重复扣材料。
- 生效与撤销：示例同时挂 `onclose` 与 `isfullmoon` 两个触发，但只返回门检查结果，不执行消耗；条件成立后由调用方一次性完成形态切换与清理。示例只在服务端跑，构造上 `container_proxy` 两端都有、master 只在主模拟设置；若宿主用代理，必须沿 `GetMaster().components.container` 取真实容器，proxy 本体没有 `GetNumSlots`。`GetItemInSlot` 在容器打开时也能读，但原版要求关闭才变，避免玩家正在操作时物品被消耗。
- 原版依据：见[切斯特的三形态](#切斯特的三形态)；`CanMorph` 的四道门与逐格判定在 [chester.lua](../../../raw/current/scripts/prefabs/chester.lua#L498-L526)。

```lua
-- modmain.lua：自定义容器伙伴的满月变身门（仅服务端，只检查、不消费）
local function GetContainer(inst)
    local container = inst.components.container
    if container ~= nil then
        return container
    end
    local proxy = inst.components.container_proxy
    local master = proxy ~= nil and proxy:GetMaster() or nil
    return master ~= nil and master.components.container or nil
end

local function CanMorphLikeChester(inst, myform, itemprefab)
    if inst._myform ~= myform or not GLOBAL.TheWorld.state.isfullmoon then
        return false
    end

    local container = GetContainer(inst)
    if container == nil or container:IsOpen() then
        return false
    end

    for i = 1, container:GetNumSlots() do
        local item = container:GetItemInSlot(i)
        if item == nil or item.prefab ~= itemprefab then
            return false
        end
    end

    return true
end

AddPrefabPostInit("my_pet", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst._myform = "NORMAL"

    local function Check()
        if CanMorphLikeChester(inst, "NORMAL", "nightmarefuel") then
            -- 只报告门成立；这里不要 Remove 材料。
            -- 实际实现应进入一次 transition/DoMorph，摘除 isfullmoon 与 onclose 监听，
            -- 写入新形态后，再按原版每格 RemoveItem(...) 一件的顺序消费。
        end
    end

    inst:ListenForEvent("onclose", Check)
    inst:WatchWorldState("isfullmoon", Check)
end)
```

- 调整与验证：示例的 `GetContainer` 先取本地 `container`，没有再沿 `container_proxy:GetMaster()` 找主容器；槽数从该容器读（普通 9、口袋主容器 12），不要对 proxy 本体直接调 `GetNumSlots`。自定义形态若也换容器，搬移失败必须像原版一样把物品掉在脚下。示例只覆盖 `onclose` 与 `isfullmoon` 两个**检查**触发点：它不消费、不切形态，也不覆盖旧档 `OnLoadPostPass` 的搬迁；实际转形必须自己补 `DoMorph` 式的一次性收尾。示例未运行游戏。

## 常见陷阱与限制

- **误区：眼骨／星空是「把伙伴装进去」的物品。** 伙伴是独立实体，物品只保存冷却时间与 leader 关系；普通／雪切斯特与三种哈奇死亡后本地容器掉光，暗影切斯特的物品留在共享口袋容器，不会随死亡掉出、也不会跟着复活回来。[死亡](../../../raw/current/scripts/stategraphs/SGchester.lua#L138-L151)
- **边界：切斯特变身单向且消耗内容物。** 雪／暗影不会再被满月改变，也不会互相转换；变身会每格消耗一件：单件满格清空，叠放只减少每格 1 件、余栈留在槽里，不是「全部清空并扩容」。[单向](../../../raw/current/scripts/prefabs/chester.lua#L535-L553)
- **边界：暗影切斯特不是「12 格随身箱」。** 物品进入本世界共享的 `shadow_container`，离开暗影形态也不会自动搬回；该容器拒收 `irreplaceable`，搬不进的掉在脚下。[共享容器](../../../raw/current/scripts/prefabs/pocketdimensioncontainers.lua#L25-L69)
- **边界：腐坏方向相反。** 雪切斯特 0.5 倍（冷藏），暗影切斯特 1.5 倍（`spoiler`），普通切斯特与哈奇 1.0；不要把「暗影」当成高级冷藏。[倍率](../../../raw/current/scripts/components/perishable.lua#L63-L89)
- **边界：哈奇形态看的是标签，不是具体物品名。** `lightbattery`／`pointy`／`band` 三类 tag 缺一不成立；同一 tag 可由多种物品提供，源码没有白名单。[形态表](../../../raw/current/scripts/prefabs/hutch.lua#L318-L323)
- **边界：地面眼骨的标签检查与重生排程。** 读档后，若地面眼骨的 `FixChester` 找不到现成切斯特，`owner == nil` 时只闭眼。`getstatus` 仅在 `respawntask` 存在时返回 `WAITING`。有 owner 时可按剩余冷却排入重生任务。已经排定的重生任务到点会先找现成伙伴，再尝试生成，召唤物在地上也会执行。星空在地上且冷却未结束时可安排图标恢复。[眼骨标签检查](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L167-L178)、[等待条件](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L214-L216)、[眼骨到点处理](../../../raw/current/scripts/prefabs/chester_eyebone.lua#L153-L165)、[星空到点处理](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L104-L118)、[星空标签检查](../../../raw/current/scripts/prefabs/hutch_fishbowl.lua#L125-L140)

## 验证记录

- 整页源码核验基线为 Steam build `26474873`（2026-11-17），覆盖两件召唤物、两位伙伴各自的行为与三种形态、绑定与重生、容器及腐坏倍率、存档和皮肤接线。2026-11-29 在 Steam build `26797476` 定向核验[皮肤配对与形态外观](#皮肤配对与形态外观)的注册、译名、应用／清除及召唤入口，2026-12-01 回查同版注册与调用。2026-12-05 定向核验同版地面眼骨与普通切斯特的世界读档重绑、召唤物的标签检查与重生排程。
- 未覆盖多人同时开箱与变身的时序、死亡时本地容器物品掉落的逐件顺序、口袋容器在其他世界的可见性、哈奇音乐电池在燃料耗尽边界上的表现、皮肤在专服下的同步。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 绑定总则与牛铃：[[reference/prefabs/beef-bell#绑定总则]]
- 容器接口：[[reference/components/container]]
- 绑定组件：[[reference/components/follower]]、[[reference/components/leader]]
- 世界存档关联：[[reference/mechanisms/network-state/saved-entity-reference-rebind|两个实体读档后怎样恢复关联]]
- 附属表现：[[reference/prefabs/cavelight_small]]、[[reference/prefabs/werebeaver_transform_fx]]、[[reference/prefabs/gestalt_trail]]、[[reference/prefabs/wormlight]]、[[reference/prefabs/lavae_move_fx]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
