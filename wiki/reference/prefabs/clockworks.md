---
title: "发条骑士、主教与战车"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查普通和损坏发条的生成、齿轮友好化、暗影转化与掉落，以及遗迹刷新包装器和镀金骑士的召唤与散场。"
aliases: [knight, knight_nightmare, bishop, bishop_nightmare, rook, rook_nightmare, knight_nightmare_spawner, knight_nightmare_ruinsrespawner_inst, bishop_nightmare_spawner, bishop_nightmare_ruinsrespawner_inst, rook_nightmare_spawner, rook_nightmare_ruinsrespawner_inst, knight_yoth, 发条骑士, 损坏的发条骑士, 发条主教, 损坏的发条主教, 发条战车, 损坏的发条战车, 镀金骑士, 发条生物怎么驯服, 发条生物掉齿轮]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/knight.lua, prefabs/bishop.lua, prefabs/rook.lua, prefabs/clockwork_common.lua, prefabs/gears.lua, prefabs/chessjunk.lua, prefabs/ruinsrespawner.lua, prefabs/atrium_gate.lua, prefabs/hats.lua, map/rooms/forest/chess.lua, map/rooms/cave/ruins.lua, map/static_layouts/tentacle_pillar_atrium.lua, components/objectspawner.lua, components/workable.lua, components/yoth_knightmanager.lua, components/followermemory.lua, components/clockworktracker.lua, components/corruption.lua, components/lootdropper.lua, stategraphs/commonstates.lua, constants.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 发条骑士、主教与战车

## 快速判断

- 三个工厂各出普通与损坏两种活体，六种都能借齿轮友好化。找骑士近战、主教落点电击和战车冲撞见[[reference/stategraphs/SGclockworks|发条生物状态图]]，找等待递物、闪避、追击及归家见[[reference/mechanisms/ai/clockwork-brains|发条生物行为树]]。齿轮和电子元件查[[reference/prefabs/clockwork-parts|发条零件]]，产生活体的残骸查[[reference/prefabs/chessjunk|损坏的发条装置]]。[三工厂的活体入口](../../../raw/current/scripts/prefabs/knight.lua#L632-L635) [主教](../../../raw/current/scripts/prefabs/bishop.lua#L442-L445) [战车](../../../raw/current/scripts/prefabs/rook.lua#L292-L294)

## 普通与损坏形态

| 工厂 | 活体注册和本体差异 |
|---|---|
| `prefabs/knight.lua` | `knight` 发条骑士、`knight_nightmare` 损坏的发条骑士，同用 `SGknight` 和 `knightbrain`。基础生命 900、伤害 40、攻击周期 2 秒，发动距离 2.5、命中范围参数 2.75。[装配](../../../raw/current/scripts/prefabs/knight.lua#L123-L158) [参数](../../../raw/current/scripts/tuning.lua#L593-L600) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347080-L347087) |
| `prefabs/bishop.lua` | `bishop` 发条主教、`bishop_nightmare` 损坏的发条主教，同用 `SGbishop` 和 `bishopbrain`。基础生命 900、伤害 40、攻击周期 4 秒，战斗距离参数 8，实际落点电击另行判定。[[reference/prefabs/bishop_targeting_fx|预警瞄准圈]]由同厂单独注册。[装配](../../../raw/current/scripts/prefabs/bishop.lua#L236-L289) [参数](../../../raw/current/scripts/tuning.lua#L602-L608) [译名](../../../raw/current/scripts/languages/chinese_s.po#L342220-L342227) |
| `prefabs/rook.lua` | `rook` 发条战车、`rook_nightmare` 损坏的发条战车，同用 `SGrook` 和 `rookbrain`。基础生命 900、伤害 90、攻击周期 2 秒，对玩家伤害系数 0.5；普通形态另有 `largecreature`。两形态的冲撞伤害和工作物破坏走同一套入口。[装配](../../../raw/current/scripts/prefabs/rook.lua#L186-L237) [普通形态](../../../raw/current/scripts/prefabs/rook.lua#L251-L260) [参数](../../../raw/current/scripts/tuning.lua#L610-L617) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351570-L351577) |

六种初始有 `chess`、`hostile`、`monster` 与各类型标签。损坏形态换外形，加洞穴与暗影阵营标签，主模拟加较弱倍率的酸浸。这六种里，只有普通三种会在接战后自然回血。收到掉目标事件才开始观察生命，受伤且活着时延时 6 秒启用每 3 秒回 15 的来源。满血、死亡或新设战斗目标会移除来源或取消任务。已有等待任务时继续受伤不会重排。[骑士形态](../../../raw/current/scripts/prefabs/knight.lua#L177-L208) [主教形态](../../../raw/current/scripts/prefabs/bishop.lua#L303-L332) [战车形态](../../../raw/current/scripts/prefabs/rook.lua#L251-L282) [回血事件和取消](../../../raw/current/scripts/prefabs/clockwork_common.lua#L293-L332) [参数](../../../raw/current/scripts/tuning.lua#L9361-L9363)

## 生成、残骸重组与遗迹复苏

- 地上棋区可直接分布普通三种。地下遗迹房间布置下表的生成器，也有布局直接放置损坏活体的例子。生成器造出并登记同一行的损坏活体。三厂都只在包装器醒着时令新体进入 `ruinsrespawn`，休眠仍可生成。 [普通棋区](../../../raw/current/scripts/map/rooms/forest/chess.lua#L20-L30) · [遗迹房间](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L298-L313) · [直接放置例](../../../raw/current/scripts/map/static_layouts/tentacle_pillar_atrium.lua#L572) · [骑士回调](../../../raw/current/scripts/prefabs/knight.lua#L626-L630) · [主教回调](../../../raw/current/scripts/prefabs/bishop.lua#L336-L340) · [战车回调](../../../raw/current/scripts/prefabs/rook.lua#L286-L290)

| 地图入口 | 存档实例 | 在册对象 |
|---|---|---|
| `knight_nightmare_spawner` | `knight_nightmare_ruinsrespawner_inst` | `knight_nightmare`。[工厂接线](../../../raw/current/scripts/prefabs/knight.lua#L635) |
| `bishop_nightmare_spawner` | `bishop_nightmare_ruinsrespawner_inst` | `bishop_nightmare`。[工厂接线](../../../raw/current/scripts/prefabs/bishop.lua#L444) |
| `rook_nightmare_spawner` | `rook_nightmare_ruinsrespawner_inst` | `rook_nightmare`。[工厂接线](../../../raw/current/scripts/prefabs/rook.lua#L294) |

- [[reference/prefabs/chessjunk|损坏的发条装置]]按残骸型号随机造损坏活体。锤尽只有抽中才唤出，若可攻击会尝试把锤击者设为目标。交齿轮补满后 0.7 秒的重组回调执行时才产生活体，先尝试让修理者当领队，再试 20 内按距离排序的其他玩家；仍无领队时可用保存的修理者资料留一个领队记忆。这条生成直接请求损坏活体。[选号与归属](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L78) [重组与锤拆](../../../raw/current/scripts/prefabs/chessjunk.lua#L80-L120)

### 遗迹刷新包装器

- 共用工厂为每个宿主注册 `*_spawner` 和 `*_ruinsrespawner_inst`。两种入口都建非联网的 `CLASSIFIED` 包装器，带 `forcedtosavethroughvirtualrooms` 和 `objectspawner`。地图入口把自身 Prefab 名改为存档实例的名字、置待重置标记并排零延时首生。直接构造存档实例只装监听与存读回调，靠存档标记或世界重置触发。包装器标识是内部注册名，简中名随实际生成的宿主。 [构造和两种入口](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L52-L101) · [存档使用 Prefab 名](../../../raw/current/scripts/entityscript.lua#L248-L252)
- 远古大门失稳爆炸广播 `resetruins`，包装器标记待重置并排 0 至不足 0.75 秒的检查。执行同时要求标记在、名册空。先对半径 1 内非 `INLIMBO`、带 `workable` 且工作动作非 `NET` 的对象调用 `Destroy`；仍须满足可工作、剩余量大于 0 的组件门禁。随后生成并登记宿主，写 `spawnlocation`、归位，再调宿主回调。名册非空时跳过清场与生成，检查照样消费标记。 [世界事件](../../../raw/current/scripts/prefabs/atrium_gate.lua#L397-L417) · [排程](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L65-L75) · [生成与消费](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L13-L34) · [工作量门禁](../../../raw/current/scripts/components/workable.lua#L69-L93)
- 名册按 GUID 存读，组件先接回可解析的对象，之后实例才检查存档里的待重置标记。对象移除只清名册；若标记已消费，要等下一次重置才能补生。此处三厂以及[[reference/prefabs/slurper#注册生成与掉落|啜食者]]、[[reference/prefabs/worm#两种生成入口|洞穴蠕虫]]和[[reference/prefabs/chessjunk#随机入口固定型与名称|损坏的发条装置]]都沿用默认移除登记。共用工厂的换实体接管需显式设置 `listenforprefabsawp`。 [移除监听、可选接管](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L11) · [开关与读档重试](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L36-L77) · [名册存读](../../../raw/current/scripts/components/objectspawner.lua#L7-L41) · [读档次序](../../../raw/current/scripts/entityscript.lua#L1972-L1984)

## 友好化与暗影转化

- 齿轮动作放行已带 `befriendable_clockwork` 的目标，或发条模块仍在工作的玩家对带 `chess` 的目标。服务端还须本体存活无领队、施与者有效且非死亡或鬼魂、有 leader 组件且未参加小游戏。成功交付会补满生命、唤醒，并消耗一枚齿轮。上限满时，若施与者已经是记住的领队，友好化直接失败；首次通过友好化仍可能只留记忆、立即解除实体领队，但会成功收下齿轮。当前目标若成友方或在 PvP 关闭时是玩家，交互会清敌对双方中相应的目标。记忆组件认定记住的领队丢失，并在非载入中或正在恢复存档里的失去关系时，才回调记录当前位置为家。[物品门及消耗](../../../raw/current/scripts/prefabs/gears.lua#L10-L42) [施与者、名额与清敌](../../../raw/current/scripts/prefabs/clockwork_common.lua#L231-L277) [领队记忆](../../../raw/current/scripts/components/followermemory.lua#L31-L58) [失去领队](../../../raw/current/scripts/components/followermemory.lua#L178-L191) [实际名额](../../../raw/current/scripts/components/clockworktracker.lua#L70-L108) [归家写入](../../../raw/current/scripts/prefabs/clockwork_common.lua#L3-L15)
- 国王魔杖腐化对进入 `chess` 分支的目标发 `ms_becomeshadowchess`，六种工厂接到后按类型另建对应暗影棋子，沿用位置和朝向，优先取原战斗目标，只有原目标为空才找最近活玩家，取到的对象还须严格小于 20 才尝试设敌，再直接移除旧活体；这条路不执行原活体死亡掉落。遗迹发条包装器没有开启换实体接管，旧对象移除后从名册注销，后续重置仍可补损坏活体。[事件派发](../../../raw/current/scripts/components/corruption.lua#L153-L165) [暗影替换](../../../raw/current/scripts/prefabs/clockwork_common.lua#L203-L225) [三厂监听](../../../raw/current/scripts/prefabs/knight.lua#L157-L163) [主教监听](../../../raw/current/scripts/prefabs/bishop.lua#L277-L286) [战车监听](../../../raw/current/scripts/prefabs/rook.lua#L226-L235) [换实体可选门](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L11)

## 死亡掉落与关联注册

| 类型 | 普通 | 损坏 |
|---|---|---|
| 骑士 | 齿轮 ×2 | 齿轮 ×1，噩梦燃料基础 60%，铥矿碎片基础 50%。[掉落池](../../../raw/current/scripts/prefabs/knight.lua#L59-L70) |
| 主教 | 齿轮 ×2、紫宝石 ×1 | 紫宝石 ×1，噩梦燃料基础 60%，铥矿碎片基础 50%。[掉落池](../../../raw/current/scripts/prefabs/bishop.lua#L41-L53) |
| 战车 | 齿轮 ×2 | 齿轮 ×1，噩梦燃料基础 60%，铥矿碎片基础 50%。[掉落池](../../../raw/current/scripts/prefabs/rook.lua#L37-L48) |

- 三图死亡走通用掉落入口。共享池里的随机项独立掷，基础概率可受有效施害者运气修正。主教的攻击弹点 `bishop_charge2_fx` 与其瞄准圈分工见状态图。[死亡入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L1599-L1615) [概率调整](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [每项消耗](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)

## 镀金骑士

- `knight_yoth` 是骑士工厂的镀金骑士，共用 `SGknight` 和 `knightbrain`，加入 `gilded_knight` 标签和冲锋能力，生命 900、基础伤害 40、攻击周期 2 秒。四种名号共用这个注册。召唤时依次赋名，征服为帕斯卡、战争为沃伦、饥荒为费尔明、死亡为苔丝狄蒙娜。 [工厂与驱动](../../../raw/current/scripts/prefabs/knight.lua#L86-L167) · [活动注册](../../../raw/current/scripts/prefabs/knight.lua#L634) · [标签和主端装配](../../../raw/current/scripts/prefabs/knight.lua#L539-L621) · [调值](../../../raw/current/scripts/tuning.lua#L9292-L9294) · [名号映射](../../../raw/current/scripts/prefabs/knight.lua#L212-L253) · [顺序](../../../raw/current/scripts/constants.lua#L3013-L3018) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347090-L347112)
- 镀金骑士同样装配 `MakeHealthRegen`。掉目标后，活着且受伤时延迟 6 秒启用回血来源，每 3 秒回复 15 点。满血、死亡或新设战斗目标时，沿用普通形态的取消逻辑。 [主模拟装配](../../../raw/current/scripts/prefabs/knight.lua#L578-L579) · [回血事件和取消](../../../raw/current/scripts/prefabs/clockwork_common.lua#L293-L332) · [参数](../../../raw/current/scripts/tuning.lua#L9361-L9363)
- [[reference/prefabs/hats-armor|公主面具]]的套装启用回调向世界登记。[[reference/components/yoth_knightmanager|活动骑士管理器]]先查冷却、32 单位内已有骑士、持有者是否在平台上、面具是否已有镀金随从，找到可走落点后才由面具的 `petleash` 逐个尝试生成四骑。出场前先定名并暂移出场景，随后错峰显现；面具的接纳回调会转友好并刷新彼此追踪。召唤冷却与接管现有骑士见[[reference/prefabs/year-knight-princess-cooldown|公主套装召骑士冷却]]。生成检查直接读取套装登记和上述条件；活动神龛状态供经理的另一接口查询。 [装备登记](../../../raw/current/scripts/prefabs/hats.lua#L6345-L6358) · [神龛查询](../../../raw/current/scripts/components/yoth_knightmanager.lua#L32-L41) · [召唤检查](../../../raw/current/scripts/components/yoth_knightmanager.lua#L127-L179) · [生成与显现](../../../raw/current/scripts/components/yoth_knightmanager.lua#L69-L110) · [转友好与追踪](../../../raw/current/scripts/prefabs/hats.lua#L6242-L6273)
- 脱离面具变敌对后，骑士安装休眠清退回调，只有已追踪的同伴都休眠或已不存在才整组移除；友好化会取消相应任务和回调。普通索敌过滤公主套装持有者，已有队友目标优先返回；世界登记事件会清当前正以该登记者为目标的仇恨。 [面具分离](../../../raw/current/scripts/prefabs/hats.lua#L6184-L6203) · [休眠与友好切换](../../../raw/current/scripts/prefabs/knight.lua#L325-L389) · [队友目标及普通筛选](../../../raw/current/scripts/prefabs/knight.lua#L391-L447) · [清目标监听](../../../raw/current/scripts/prefabs/knight.lua#L602-L610)
- 死亡使用 `knight_gilded` 池，必出两齿轮、一个红包及一个幸运马蹄铁，另掷幸运马蹄铁 10%、冲锋骑枪 25%。红包生成时包入四个幸运黄金。额外的镀金骑士头盔和胸甲要求自身未标 `fled` 且追踪中已无活骑，追加掉落时给仍在册的同伴标 `fled`，避免同时死亡重复结算。 [掉落表](../../../raw/current/scripts/prefabs/knight.lua#L72-L80) · [追加装备](../../../raw/current/scripts/prefabs/knight.lua#L262-L288) · [红包包装](../../../raw/current/scripts/prefabs/knight.lua#L290-L306) · [绑定](../../../raw/current/scripts/prefabs/knight.lua#L560-L597) · [马蹄铁译名](../../../raw/current/scripts/languages/chinese_s.po#L346725-L346727) · [骑枪译名](../../../raw/current/scripts/languages/chinese_s.po#L355870-L355872)

## 验证记录

- Steam build 26797476 静态核对三组遗迹注册、共用包装器的首生、复位、清场和存读，及镀金骑士的召唤、目标与退场、掉落。六个常规活体原审阅所用 Lua 与此版一致，定点复核了已有译名。未遍历全部地图布局、骑枪冲锋帧与腐化道具的其余用途，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/mechanical-creatures-index|发条与机械生物]]。
