---
title: "波浪·琼斯（waveyjones）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查夜间船上如何出现波浪·琼斯，区分标记、手臂、操作手和手部表现，并追踪船具动作、再刷和驱散。"
aliases: ["waveyjones", "waveyjones_arm", "waveyjones_hand", "waveyjones_hand_art", "waveyjones_marker", "波浪·琼斯", "波浪琼斯", "海浪之手", "海上影手", "波浪琼斯怎么驱散"]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/waveyjones.lua, prefabs/queen_torch.lua, components/shadowhandspawner.lua, components/playerprox.lua, components/fueled.lua, components/timer.lua, stategraphs/SGwaveyjoneshand.lua, stategraphs/SGwaveyjoneshand_art.lua, brains/waveyjoneshandbrain.lua, actions.lua, simutil.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 波浪·琼斯（waveyjones）

## 快速判断

- `waveyjones` 是「波浪·琼斯」，在船边提供负理智光环并生成两条手臂。本体由更新、计时和动画回调驱动，未挂状态图或 Brain。操作船上设施的是附属的手，走[[reference/stategraphs/SGwaveyjoneshand|手部状态图]]及[[reference/mechanisms/ai/waveyjoneshandbrain|手部行为树]]。 [本体装配](../../../raw/current/scripts/prefabs/waveyjones.lua#L118-L167) · [注册](../../../raw/current/scripts/prefabs/waveyjones.lua#L522-L526) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L354700-L354702) · [手部装配](../../../raw/current/scripts/prefabs/waveyjones.lua#L239-L283)
- [[reference/components/shadowhandspawner|世界生成器]]也会在陆地火源边调度 `shadowhand`。符合船只分支时，生成器放的是船只标记 `waveyjones_marker`，标记随后才尝试造琼斯本体。 [船上入口](../../../raw/current/scripts/components/shadowhandspawner.lua#L129-L171) · [陆上实体生成](../../../raw/current/scripts/components/shadowhandspawner.lua#L179-L193) · [标记放置](../../../raw/current/scripts/components/shadowhandspawner.lua#L304-L310) · [标记计时](../../../raw/current/scripts/prefabs/waveyjones.lua#L460-L472)

## 生成、计时和站位

### waveyjones_marker

- `waveyjones_marker` 是世界调度放在船心的计时与声音代理。船只分支取玩家当前带 `boat` 标签的平台。船体半径内扫描带修补贴片或结构标签的设施，看其中是否有贴片、桅杆、船锚或可特殊熄灭的燃料组件。通过玩家自己的夜间任务门禁且船未被 `_boats` 登记时，才放标记并用 `entitytracker` 记船。这个资格检查宽于真正动手时的状态和理智门。 [船资格](../../../raw/current/scripts/components/shadowhandspawner.lua#L80-L101) · [玩家与船门](../../../raw/current/scripts/components/shadowhandspawner.lua#L129-L161) · [位置与跟踪](../../../raw/current/scripts/components/shadowhandspawner.lua#L304-L310) · [工厂与注册](../../../raw/current/scripts/prefabs/waveyjones.lua#L481-L526)
- 标记首轮排 10 秒，爬行音用计时余量调强度。到期若仍有船引用，则以船心找可见活玩家。找到才放本体，查不到就再等 1 秒。缺船引用时该分支不会排下一轮。选入场方向时另以标记的当前坐标找可见活玩家。两次均要求水平距离平方严格小于船体半径平方，均不查玩家是否在同一艘船。选角时有一人就取其对侧，有多人就取最大角隙的中间，无人则用随机角。本体沿该方向直接放在距船心「船体半径减 0.5」处，不再校验落点，最后记录船引用。 [标记时钟](../../../raw/current/scripts/prefabs/waveyjones.lua#L460-L479) · [首次装配](../../../raw/current/scripts/prefabs/waveyjones.lua#L496-L517) · [站位选择](../../../raw/current/scripts/prefabs/waveyjones.lua#L403-L442) · [可见与范围](../../../raw/current/scripts/simutil.lua#L64-L90) · [选角玩家](../../../raw/current/scripts/simutil.lua#L143-L157) · [水平距离](../../../raw/current/scripts/entityscript.lua#L1443-L1450) · [计时量](../../../raw/current/scripts/tuning.lua#L5582)
- 世界组件与实体各用跟踪器或表字段关联。标记和本体出场函数直接设世界坐标并登记船引用。 [标记直接放点](../../../raw/current/scripts/components/shadowhandspawner.lua#L304-L310) · [本体定位](../../../raw/current/scripts/prefabs/waveyjones.lua#L435-L444)

## 手臂、手和手部表现

### waveyjones_arm

- `waveyjones_arm` 是左右手的联网出发点和回位点。琼斯跟踪到船后延时 0.5／0.7 秒各造一臂，实际生成前再次检查船引用有效。臂距船心为船体半径减 0.5，按本体方位左右偏移 0.5 弧度并朝向船心。臂随后延时零秒造一只手，传给手自己的位置、朝向与左右信息，以 `arm`／`hand` 字段互引，收到 `onscared` 即移除。 [放臂](../../../raw/current/scripts/prefabs/waveyjones.lua#L76-L102) · [臂工厂与生成手](../../../raw/current/scripts/prefabs/waveyjones.lua#L366-L399) · [注册](../../../raw/current/scripts/prefabs/waveyjones.lua#L525)

### waveyjones_hand

- `waveyjones_hand` 移动、选择并执行船具动作。主模拟走速参数为 1，实际挂手部状态图和行为树。玩家接近 0.8／远离 1.2 的回调分别送 `trapped`／`released`；默认检测可见玩家，未限定活体。陷入受困时清缓冲动作，短动作提交后、起锚态离态或手被移除时清当时记录的设施预留。 [手工厂和回调](../../../raw/current/scripts/prefabs/waveyjones.lua#L214-L283) · [预留清除](../../../raw/current/scripts/prefabs/waveyjones.lua#L170-L175) · [检测范围](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [模式默认](../../../raw/current/scripts/components/playerprox.lua#L127-L143) · [提交与受困](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L98-L187) · [速度](../../../raw/current/scripts/tuning.lua#L5578-L5582) · [注册](../../../raw/current/scripts/prefabs/waveyjones.lua#L523)
- 行为树按手当前所在船体扫描，并先预留最近的合格设施，再判断动作门禁。揭补丁要求附近可见活玩家最低理智 ≤0.25，可能恢复小漏并回扣船体生命，见[[reference/prefabs/boat-patches#unpatch拆除补丁原版无玩家入口|船体补丁的拆除结算]]。特殊燃料分支要求可特殊熄灭、燃料比例大于 0 且最低理智 ≤0.5；带 `fire` 标签的候选可绕过该理智门。执行熄灭时重新检查燃烧状态和燃料，进入扣燃料分支时按 `ChangeSection(-1)` 扣 `maxfuel / sections + 1` 的燃料量（余量下限取零），燃烧而无可扣燃料时直接调用熄灭。仅凭特殊燃料分支扣除时没有显式成功返回。 [选目标、理智与动作](../../../raw/current/scripts/brains/waveyjoneshandbrain.lua#L34-L125) · [揭补丁执行](../../../raw/current/scripts/actions.lua#L5384-L5422) · [熄灭执行](../../../raw/current/scripts/actions.lua#L2880-L2891) · [档位计算](../../../raw/current/scripts/components/fueled.lua#L181-L183) · [余量边界](../../../raw/current/scripts/components/fueled.lua#L305-L322)

### waveyjones_hand_art

- `waveyjones_hand_art` 是联网手部动画，操作手延时零秒造出表现，以 Lua 字段互引并在壁钟更新中同步位置。表现图第 18 帧发回短动作提交事件，执行缓冲动作的是操作手；起锚由手进入专门状态后立即提交。表现每两秒另排随机延迟生成[[reference/prefabs/waterplant_destroy|影手特效 `shadowhand_fx`]]。 [位置同步与生成](../../../raw/current/scripts/prefabs/waveyjones.lua#L193-L237) · [表现工厂和事件](../../../raw/current/scripts/prefabs/waveyjones.lua#L301-L363) · [第 18 帧](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L99-L126) · [操作手提交](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand.lua#L98-L143) · [注册](../../../raw/current/scripts/prefabs/waveyjones.lua#L524)
- 短动作、起锚收尾和受困超时的表现回执先排队，然后调用手的 `resetposition`。有臂引用时，手当即回臂、进 `in` 并启动 2 秒反应计时，旧状态的局部回执会被跳过。同名计时器已在运行则沿用。无臂引用时，手留在原状态处理回执。 [复位](../../../raw/current/scripts/prefabs/waveyjones.lua#L177-L192) · [回执](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L118-L153) · [受困回执](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L214-L232) · [同名计时](../../../raw/current/scripts/components/timer.lua#L36-L49) · [[reference/stategraphs/SGwaveyjoneshand|手部状态图]]

## 驱散和再出现

- 更新时查离本体水平距离严格小于 0.5 的可见玩家，该调用未传存活筛选。也可由已登记的[[reference/prefabs/queen-torch|女王火炬作用光]]在配置范围内触发。`scareaway` 给各臂的表现、手和臂依次送 `onscared`，本体播 `scared`，收到动画结束且仍在该动画时才移除。手、臂收到事件立即移除，表现由自己的图播吓退动画。本体的 `onremove` 也登记同一驱散函数，在实体仍有效时向附属传播。 [靠近与吓退](../../../raw/current/scripts/prefabs/waveyjones.lua#L33-L74) · [玩家筛选](../../../raw/current/scripts/simutil.lua#L143-L157) · [水平距离](../../../raw/current/scripts/entityscript.lua#L1443-L1450) · [火炬光域](../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) · [手和臂监听](../../../raw/current/scripts/prefabs/waveyjones.lua#L269-L280) · [臂移除](../../../raw/current/scripts/prefabs/waveyjones.lua#L387-L399) · [表现退场](../../../raw/current/scripts/stategraphs/SGwaveyjoneshand_art.lua#L158-L178) · [本体移除监听](../../../raw/current/scripts/prefabs/waveyjones.lua#L150-L166)
- 标记监听本体移除，会清本体引用、排 10 秒再刷并累加移除次数。第三次同时移除标记，结束这一轮。如果世界阶段变成非夜间，标记先给仍记录的本体调用驱散，再停声音并移除自己。本体、手、臂、手部表现都各自设置不独立存档。 [再刷及三次上限](../../../raw/current/scripts/prefabs/waveyjones.lua#L444-L458) · [离夜清理](../../../raw/current/scripts/prefabs/waveyjones.lua#L500-L512) · [本体和手存档边界](../../../raw/current/scripts/prefabs/waveyjones.lua#L145-L166) · [手](../../../raw/current/scripts/prefabs/waveyjones.lua#L250-L259) · [表现与臂](../../../raw/current/scripts/prefabs/waveyjones.lua#L338-L360) · [臂](../../../raw/current/scripts/prefabs/waveyjones.lua#L387-L399)

## 验证记录

- Steam build 26797476 静态核对世界调度、标记与三种手部实体的出场分工、船具动作提交、耗油和退场。其余已核验 Lua 来源与 26474873 一致，译名引用逐条复核。
- 未运行游戏，未核移动船上的引擎平台跟随及载入交错。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
