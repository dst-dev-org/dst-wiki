---
title: "阿比盖尔（abigail）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查阿比盖尔的召唤与收回标志、防御与激怒的索敌条件、月灵切换、四种技能指令的完成与中断，以及随花皮肤选用的幽灵外观。"
aliases: ["abigail", "阿比盖尔", "温蒂的幽灵", "阿比盖尔怎么召回", "阿比盖尔指令", "abigail_ancient", "abigail_creepy", "abigail_dessert", "abigail_formal", "abigail_funeral", "abigail_gladiator", "abigail_handmedown", "abigail_ice", "abigail_lunar", "abigail_lureplant", "abigail_magma", "abigail_masquerade", "abigail_nature", "abigail_pirate", "abigail_rose", "abigail_shadow", "abigail_survivor", "abigail_victorian", "abigail_yule"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/abigail.lua", "prefabs/ghostcommand_defs.lua", "prefabs/wendy.lua", "components/ghostlybond.lua", "components/aura.lua", "stategraphs/SGabigail.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po", "components/hauntable.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔（abigail）

## 快速判断

- 花和法术栏入口见[[reference/prefabs/abigail-flower|阿比盖尔之花]]。召唤或收回标志见[与温蒂绑定](#与温蒂绑定)，攻击或作祟何时结算见[[reference/stategraphs/SGabigail|阿比盖尔状态图]]。
- 模式决定普通索敌和光环门禁。作祟、技能撤离和已有战斗目标时的月灵战斗冷却会改变当次优先级，见[[reference/mechanisms/ai/abigailbrain|阿比盖尔行为树]]。
- 召唤时可按本次使用的花为已有幽灵换肤。名称、注册和主题标签见[阿比盖尔皮肤](#阿比盖尔皮肤)。

## 注册与构造

| 注册名 | 工厂与分端 | 差异与证据 |
|---|---|---|
| `abigail` | 同名工厂创建幽灵物理、动画、灯光和同步淡入淡出值，再划分客户端与主模拟。主模拟添光环、战斗、生命、跟随、药剂和计时等组件，挂载 `SGabigail` 与 `abigailbrain`。 | 脚本还注册专用减益和特效。独立反击实体见[[reference/prefabs/abigail_retaliation|阿比盖尔的反击实体]]。[构造与分端](../../../raw/current/scripts/prefabs/abigail.lua#L783-L837) · [组件与光环](../../../raw/current/scripts/prefabs/abigail.lua#L866-L950) · [挂载及启动入口](../../../raw/current/scripts/prefabs/abigail.lua#L952-L959) · [工厂注册](../../../raw/current/scripts/prefabs/abigail.lua#L1295) · [中文名](../../../raw/current/scripts/languages/chinese_s.po#L341195-L341197) |

### 阿比盖尔皮肤

下表 19 项都在 `PREFAB_SKINS.abigail` 中，注册的 `base_prefab` 为 `abigail`。`CreatePrefabSkin` 建的是实体工厂为 `nil`、`is_skin = true` 的注册。幽灵侧各项均为 `item`、`Distinguished`、`Woven`，有 `ABIGAIL`、`CRAFTABLE` 和表中主题标签。各项的 `granted_items` 指向同后缀的花皮肤，逐套对应见 [[reference/prefabs/abigail-flower#花皮肤|花皮肤]]。 [宿主清单](../../../raw/current/scripts/prefabskins.lua#L4-L25) · [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4096) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L394030-L394217)

| 幽灵皮肤注册 | 简中名 | 主题标签 |
|---|---|---|
| [`abigail_ancient`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5-L15) | 古代 | `ANCIENT` |
| [`abigail_creepy`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17-L27) | 超自然 | `HALLOWED` |
| [`abigail_dessert`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L29-L39) | 甜点 | `DESSERT` |
| [`abigail_formal`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L269-L279) | 鬼宾 | `FORMAL` |
| [`abigail_funeral`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L281-L291) | 悼殇 | `THEATER` |
| [`abigail_gladiator`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L293-L303) | 角斗士 | `LAVA` |
| [`abigail_handmedown`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L305-L315) | 怀旧 | `HANDMEDOWN` |
| [`abigail_ice`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L317-L327) | 下雪 | `ICE` |
| [`abigail_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L329-L339) | 前往月亮 | `LUNAR` |
| [`abigail_lureplant`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L341-L351) | 眼球草服饰 | `COSTUME` |
| [`abigail_magma`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L353-L363) | 岩浆 | `LAVA` |
| [`abigail_masquerade`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L365-L375) | 假面舞会 | `MASQUERADE` |
| [`abigail_nature`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L377-L387) | 绿色系 | `VARG` |
| [`abigail_pirate`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L389-L399) | 江洋大盗 | `PIRATE` |
| [`abigail_rose`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L401-L411) | 玫瑰 | `ROSE` |
| [`abigail_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L413-L423) | 凯旋 | `SHADOW` |
| [`abigail_survivor`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L425-L435) | 垂死坚持 | `SURVIVOR` |
| [`abigail_victorian`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L437-L447) | 维多利亚 | `VICTORIAN` |
| [`abigail_yule`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L449-L459) | 假日灵魂 | `YULE` |

- `CASTSUMMON` 把花交给 `GhostlyBond:Summon`。已有绑定幽灵且 `notsummoned` 为真时，纽带让同一实体返回场景，按花的 `linked_skinname` 和 `skin_id` 请求 `TheSim:ReskinEntity`，并把 `linked_skinname` 交给温蒂的宠物血条。幽灵侧初始化只覆盖 `ghost_Hat` 符号，清除回调撤销这个覆盖。 [动作入口](../../../raw/current/scripts/actions.lua#L3688-L3692) · [召唤换肤](../../../raw/current/scripts/components/ghostlybond.lua#L167-L189) · [皮肤回调](../../../raw/current/scripts/prefabskin.lua#L2290-L2298) · [清除回调接线](../../../raw/current/scripts/prefabskin.lua#L4157-L4161)
- `abigail_lunar` 和 `abigail_shadow` 走同一个皮肤回调。实际月灵形态由 `SetToGestalt` 调整标签、光环和战斗参数，暗影谋杀增益另设置 `ghost_abigail_shadow_build` 并增加位面防御。 [月灵形态](../../../raw/current/scripts/prefabs/abigail.lua#L662-L680) · [谋杀增益](../../../raw/current/scripts/prefabs/abigail.lua#L1223-L1242)

## 与温蒂绑定

- [[reference/components/ghostlybond|幽灵纽带]]先创建并连接幽灵，再把它置入温蒂体内。连接设为跟随者并接入宠物界面，默认防御，实体由纽带保存。纽带等级刷新生命上限和灯光，存活时按原生命比例更新。 [连接函数](../../../raw/current/scripts/prefabs/abigail.lua#L407-L459) · [生命与等级](../../../raw/current/scripts/prefabs/abigail.lua#L61-L100) · [创建](../../../raw/current/scripts/components/ghostlybond.lua#L147-L165)
- 召唤可取出纽带中处于 `notsummoned` 的实体，解除亲子、移到指定点并返回场景。`appear` 的离态处理在仍有温蒂链接时调用 `SummonComplete`，设置 `summoned`。受迁移标记抑制的温蒂理智变化在召唤回调处决定。 [召唤与完成](../../../raw/current/scripts/components/ghostlybond.lua#L167-L200) · [出现状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L320-L347) · [理智回调](../../../raw/current/scripts/prefabs/wendy.lua#L210-L214)
- 普通收回需已有幽灵且 `summoned` 为真，还会检查温蒂自己的状态标签 `dissipate`。先清 `summoned`，温蒂回调发现 `_undo_transparency_task` 时，先调用 `UndoTransparency(true)`，取消任务并清空句柄，再通知幽灵进入消散。[主模拟方法](../../../raw/current/scripts/prefabs/abigail.lua#L952-L959) 消散动画结束后，有链接和纽带的幽灵进入 `dissipated`，从场景移出并重新挂到温蒂身上。若已死，该状态在收回完成后把当前生命设为 1。失去所需链接时，消散状态会移除实体。 [收回与收回完成](../../../raw/current/scripts/components/ghostlybond.lua#L202-L233) · [温蒂回调](../../../raw/current/scripts/prefabs/wendy.lua#L216-L233) · [消散状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L380-L424)

## 伤害与形态

- 普通形态的光环半径 4、每秒结算。它会跳过温蒂、小游戏、不可攻击玩家、幽灵及禁光环目标，并结合盟友、模式和交战关系筛选。普通光环的防御模式检查阿比盖尔与温蒂之间的距离，冲锋使用另一套门禁。基础伤害随世界时段更新，普通夜影药剂可改变时段计算。命中可施加普通或暗影易伤，强化配方和药剂效果见[[reference/prefabs/ghost-remedies|幽灵药剂]]。 [光环配置](../../../raw/current/scripts/prefabs/abigail.lua#L866-L870) · [筛选与伤害](../../../raw/current/scripts/prefabs/abigail.lua#L240-L313) · [命中减益](../../../raw/current/scripts/prefabs/abigail.lua#L382-L405) · [光环结算](../../../raw/current/scripts/components/aura.lua#L25-L64)
- 转为月灵沿用同一实体，切换外观、`gestalt` 标签、光环和战斗参数，使用月灵攻击。转回普通形态时撤销该组参数并恢复光环。受击和格挡分别处理当前目标、护盾/反击与温蒂召回。死亡停光环并清护盾。 [受击与死亡](../../../raw/current/scripts/prefabs/abigail.lua#L189-L233) · [双形态配置](../../../raw/current/scripts/prefabs/abigail.lua#L662-L702) · [切换入口](../../../raw/current/scripts/prefabs/abigail.lua#L727-L736)

## 技能指令

法术入口要求纽带中的幽灵存在且存活。温蒂有 `spellbookcooldowns` 时才检查公共及对应指令冷却，派发后才设置公共冷却。此入口未查 `summoned` 或 `nocommand`。四种指令的实体效果回调都会被 `nocommand` 或死亡拦截。撤离、冲锋和作祟由法术派事件，恐吓的事件则在 `scare` 第 15 帧发出。法术返回成功并开始公共冷却只表示完成派发。 [法术派发](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L124-L168) · [撤离入口](../../../raw/current/scripts/prefabs/abigail.lua#L468-L486) · [恐吓时序](../../../raw/current/scripts/stategraphs/SGabigail.lua#L809-L835) · [恐吓实体门](../../../raw/current/scripts/prefabs/abigail.lua#L506-L525) · [冲锋与作祟入口](../../../raw/current/scripts/prefabs/abigail.lua#L529-L576)

| 指令 | 实际效果与失效条件 |
|---|---|
| 撤离 | 暂停光环，进入透明及不可被选中状态，提速并清战斗目标。撤离结束会撤销透明、`notarget` 与提速。仅在存活且非召回时，普通形态先恢复光环，月灵形态跳过这一步，随后两种形态都进入 `escape_end`。 [撤离](../../../raw/current/scripts/prefabs/abigail.lua#L468-L486) · [撤销](../../../raw/current/scripts/prefabs/abigail.lua#L45-L59) · [撤离收尾](../../../raw/current/scripts/stategraphs/SGabigail.lua#L781-L803) · [时间参数](../../../raw/current/scripts/tuning.lua#L8634) |
| 冲锋 | 搜索指定点半径 2 内的目标，首个符合条件的候选尝试设为战斗目标，并暂时阻止重选。无候选时清目标，仍向指定点冲锋。战斗丢失目标时清重选锁。开始月灵冲锋时另刷新温蒂的冲锋指令冷却。 [冲锋与解锁](../../../raw/current/scripts/prefabs/abigail.lua#L529-L560) · [丢目标回调](../../../raw/current/scripts/prefabs/abigail.lua#L578-L582) |
| 恐吓 | 直接进入 `scare`，第 15 帧发出 `do_ghost_scare`。实体回调遇到 `nocommand` 或死亡会退出，随后才按敌我、组件和猎物条件筛附近的恐吓对象。 [恐吓结算](../../../raw/current/scripts/prefabs/abigail.lua#L488-L527) · [恐吓时序](../../../raw/current/scripts/stategraphs/SGabigail.lua#L809-L835) |
| 作祟 | 在指定点附近按标签排除后记录首个候选。候选在 `haunt_pre` 第 15 帧才由动作层验证，包括 `hauntable` 组件、是否被持有和阻碍标签。动作自身通过检查并调用 `DoHaunt` 后即返回成功，目标作祟回调的结果没有上报给动作。目标移除或缓冲动作的成功、失败回调会清候选。 [选目标](../../../raw/current/scripts/prefabs/abigail.lua#L563-L576) · [提交帧](../../../raw/current/scripts/stategraphs/SGabigail.lua#L1135-L1157) · [动作门禁](../../../raw/current/scripts/actions.lua#L3154-L3165) · [目标组件](../../../raw/current/scripts/components/hauntable.lua#L82-L115) · [清目标](../../../raw/current/scripts/prefabs/abigail.lua#L849-L854) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。阿比盖尔新增“甜点”，共 19 项。撤离中召回不重开光环。存活且非召回时普通形态先恢复光环，随后两种形态都进 escape_end。仅静态核对，未实机测试。
- 源码审阅：整页基线为 Steam build 26474873（2026-11-22），静态核对 `abigail` 注册、主模拟装配、温蒂的召唤与收回、四种指令的派发和结算门。2026-11-29 用 Steam build 26797476 定向核对「阿比盖尔皮肤」的 18 个注册、简中名、花皮肤关联、召唤换肤及同名形态边界。
- 未覆盖：皮肤动画资源、引擎换肤的最终呈现与跨分片运行表现。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
