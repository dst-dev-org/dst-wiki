---
title: "传送焦点（telebase）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "传送焦点建造时布置三座宝石底座。法杖优先选择三紫宝石焦点，坐标可由被传送对象覆盖，结算仍可打碎焦点中的紫宝石。三传送宝珠碎片另开地图目的地，地图传送扣手中的碎片。"
aliases: ["telebase", "传送焦点", "传送焦点宝石", "传送焦点消耗", "传送焦点紫宝石", "传送焦点宝珠碎片", "telebase_placer", "gemsocket_chess", "gemsocket_crystal", "gemsocket_hallowpylon", "gemsocket_mystical", "telebase_chess", "telebase_crystal", "telebase_hallowpylon", "telebase_mystical"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/telebase.lua", "prefabs/telebase_gemsocket.lua", "prefabs/staff_common.lua", "prefabs/vault_orb_refined.lua", "prefabs/alterguardian_phase1.lua", "components/teleportedoverride.lua", "components/objectspawner.lua", "components/vaultorbteleporter.lua", "components/vaultorbteleportdestination.lua", "componentutil.lua", "recipes.lua", "constants.lua", "languages/chinese_s.po", "prefabutil.lua", "components/playercontroller.lua", "components/placer.lua", "components/walkableplatform.lua", "components/walkableplatformmanager.lua", "entityscript.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 传送焦点（telebase）

## 快速判断

- 正常建成的焦点有三座底座，插满同种材料后可被法杖选为目的地，其中三紫宝石焦点优先。普通路径落在焦点处，覆盖坐标可改变落点而保留焦点结算。同装三个传送宝珠碎片还会开放地图选点，已装碎片会留在座里。[底座与状态](../../../raw/current/scripts/prefabs/telebase.lua#L34-L76) [查找](../../../raw/current/scripts/prefabs/telebase.lua#L84-L112) [坐标选择](../../../raw/current/scripts/prefabs/staff_common.lua#L352-L361) [结算对象](../../../raw/current/scripts/prefabs/staff_common.lua#L283-L286) [碎片防碎](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L56-L68)

## 注册与布置

`telebase` 的简中名为「传送焦点」。魔法科技 3 级配方用噩梦燃料 4、活木 4、金块 8。本地控制器从配方生成贴地的 `telebase_placer`，该预览无独立显示名键。它以 90° 相机偏移初始化，构造时把三个非联网空座装饰设为预览实体的子级，并以 `LinkEntity` 同步显隐和合法性颜色。[注册](../../../raw/current/scripts/prefabs/telebase.lua#L294-L295) [译名](../../../raw/current/scripts/languages/chinese_s.po#L353080-L353082) [配方](../../../raw/current/scripts/recipes.lua#L678) [魔法等级](../../../raw/current/scripts/constants.lua#L1250) [控制器](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568) [贴地工厂](../../../raw/current/scripts/prefabutil.lua#L34-L59) [本地装饰](../../../raw/current/scripts/prefabs/telebase.lua#L199-L228) [相机偏移](../../../raw/current/scripts/components/placer.lua#L508-L516) [显隐与颜色](../../../raw/current/scripts/components/placer.lua#L537-L574)

配方检查把三个偏移点按放置朝向转到世界位置，逐点核验可通行且平台与中心一致。主体在主模拟收到 `onbuilt` 后才经 `objectspawner` 生成三座联网的 `gemsocket`，并用同一组偏移摆放。在船上，实体实际随平台移动走主模拟的通用平台扫描和绑定；配方比对平台及预览子级接线各在自己的阶段执行。[配方检查](../../../raw/current/scripts/recipes.lua#L66-L85) [三处位置](../../../raw/current/scripts/prefabs/telebase.lua#L120-L126) [建成生成](../../../raw/current/scripts/prefabs/telebase.lua#L183-L197) [事件](../../../raw/current/scripts/prefabs/telebase.lua#L279-L289) [联网宝石座](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L97-L129) [平台更新](../../../raw/current/scripts/components/walkableplatformmanager.lua#L56-L64) [平台扫描](../../../raw/current/scripts/components/walkableplatform.lua#L153-L183) [绑定](../../../raw/current/scripts/entityscript.lua#L953-L970)

### 焦点与宝石座皮肤

Steam build `26797476` 的四组皮肤分列于 `PREFAB_SKINS.telebase` 与 `PREFAB_SKINS.gemsocket`。这里的 `gemsocket` 是 `telebase_gemsocket.lua` 注册的联网宝石座。四个座的简中键均为 `n/a`，各用同组焦点的 build。[焦点注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12688-L12729) [焦点清单](../../../raw/current/scripts/prefabskins.lua#L1937-L1943) [焦点简中键](../../../raw/current/scripts/languages/chinese_s.po#L411220-L411237) [宝石座实体](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L144) [座皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6078-L6123) [座清单](../../../raw/current/scripts/prefabskins.lua#L917-L923) [座简中键](../../../raw/current/scripts/languages/chinese_s.po#L400855-L400872)

| 焦点皮肤 | 简中名 | 宝石座皮肤 |
|---|---|---|
| `telebase_chess` | 皇家定位仪 | `gemsocket_chess` |
| `telebase_crystal` | 巫师魔环 | `gemsocket_crystal` |
| `telebase_hallowpylon` | 神圣晶塔 | `gemsocket_hallowpylon` |
| `telebase_mystical` | 神秘路标 | `gemsocket_mystical` |

预览初始化给焦点及三个本地装饰套用焦点 build。主模拟下，焦点的换皮回调把 build 名的 `telebase` 换成 `gemsocket` 存为 `linked_skinname`。建成时把该键与 `skin_id` 传给三个座的生成调用，座回调在主模拟套用共用 build。焦点本体的应用和清除回调只更新焦点的 build 和后续生成用键。宝石座的应用和清除使用单独回调。[换皮分路](../../../raw/current/scripts/prefabskin.lua#L3797-L3826) [建成生成](../../../raw/current/scripts/prefabs/telebase.lua#L183-L197) [传参](../../../raw/current/scripts/components/objectspawner.lua#L37-L43)

## 填宝石与落点资格

- 空座收紫宝石或 [[reference/prefabs/vault-orb|传送宝珠碎片]]，放入后关闭交易、开放取出。焦点监听座的 `trade` 和 `picked`，取已装材料的种类向所有座设置同种要求。交另一种会被拒绝；取走最后一颗后可换种。普通建成状态下，三座都可取料才显示 `VALID` 并亮起，任一空座时显示 `GEMS`。资格函数只遍历已登记底座，直接生成未建造的空主体时不能用这个返回值推断底座齐全。[收取与归还](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L6-L45) [校验和亮起](../../../raw/current/scripts/prefabs/telebase.lua#L34-L68) [检视状态](../../../raw/current/scripts/prefabs/telebase.lua#L116-L118) [事件接线](../../../raw/current/scripts/prefabs/telebase.lua#L165-L175) [登记列表](../../../raw/current/scripts/components/objectspawner.lua#L1-L5)
- 通过此资格检查且填的是碎片时，焦点增加 `vaultorbteleportdestination` 及对应地图图标，座变为空后移除。紫宝石仅提供法杖焦点用途。地图选点激活时核目标组件，之后执行碎片带来的位移，扣执行者手中的一份碎片。装在三座里的碎片不走扣除路径。[挂接与撤除](../../../raw/current/scripts/prefabs/telebase.lua#L22-L31) [碎片型门禁](../../../raw/current/scripts/prefabs/telebase.lua#L55-L68) [图标组件](../../../raw/current/scripts/components/vaultorbteleportdestination.lua#L1-L28) [地图激活](../../../raw/current/scripts/components/vaultorbteleporter.lua#L67-L80) [位移和扣手持碎片](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L9-L46)

## 法杖落点与消耗

1. [[reference/prefabs/staffs|法杖]]先选目的实体。被传送对象可以传送且非水栖时，如果小游戏、`GetDestTarget()`、套索都未提供目的实体，才按该对象的位置查激活焦点。焦点须通过点到点传送许可，匹配紫宝石的焦点在其他类型前选，同组内才比距离。调用的下限 1 可取，上限无穷。[查找门禁](../../../raw/current/scripts/prefabs/staff_common.lua#L431-L448) [优先级与边界](../../../raw/current/scripts/prefabs/telebase.lua#L84-L112) [点到点许可](../../../raw/current/scripts/componentutil.lua#L1390-L1408)
2. 实际落点优先取被传送对象的 `GetDestPosition()`。它和 `GetDestTarget()` 分属两个回调。例如天体英雄第一阶段只接坐标覆盖。因此已选的焦点可继续参与结算，而对象移动到覆盖坐标。无坐标覆盖时，已有目的实体取其传送点或自身位置，未选目的实体时另走随机落点分支。[两个回调](../../../raw/current/scripts/components/teleportedoverride.lua#L7-L21) [天体英雄的接线](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L473-L474) [坐标计算](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L150-L156) [名称](../../../raw/current/scripts/languages/chinese_s.po#L341265-L341267) [选定坐标](../../../raw/current/scripts/prefabs/staff_common.lua#L352-L365) [随机位置](../../../raw/current/scripts/prefabs/staff_common.lua#L252-L280)
3. 选定位置后，法杖在开始阶段先扣自身次数或进入再充能。普通雷击法杖在洞穴转为小地震并提前返回，焦点不结算。传送实际移动后，非玩家立即走结算，玩家再等 1 秒。届时所选的目的实体仍有效且有 `onteleto` 就调用，焦点端未再次检查填满。焦点逐座调用碎裂函数，满配紫宝石可消耗三颗，已装碎片直接留在座里。[法杖起传扣费与洞穴](../../../raw/current/scripts/prefabs/staff_common.lua#L368-L378) [玩家延时](../../../raw/current/scripts/prefabs/staff_common.lua#L422-L427) [移动与结算](../../../raw/current/scripts/prefabs/staff_common.lua#L335-L349) [实际回调](../../../raw/current/scripts/prefabs/staff_common.lua#L283-L286) [逐座执行](../../../raw/current/scripts/prefabs/telebase.lua#L70-L77) [宝石防碎](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L56-L68)

## 回收与读档

可以从满座取回材料。主体需要 4 点锤击工作量，锤尽先掉座上可拾取的宝石，再结算主体掉落和删除；拆解事件也走退宝石回调。移除主体清理座与目的地登记。存档记录底座 GUID 与各座原料，读档后用实体表重新接回底座，恢复交易或取出状态并重算焦点状态。[取回回调](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L40-L46) [拆除与掉落](../../../raw/current/scripts/prefabs/telebase.lua#L128-L151) [动作与事件](../../../raw/current/scripts/prefabs/telebase.lua#L269-L289) [所有权存读](../../../raw/current/scripts/components/objectspawner.lua#L7-L34) [各座存读](../../../raw/current/scripts/prefabs/telebase_gemsocket.lua#L71-L82) [重算](../../../raw/current/scripts/prefabs/telebase.lua#L165-L175)

## 验证记录

- Steam build 26474873 源码核对焦点注册、布置和存档、两种填料、法杖与地图到达消费。
- Steam build 26797476 复核预览入口和子件、焦点与宝石座的八个皮肤注册、简中键和分路、三点判定、实际宝石座生成、通用平台绑定及简中名称。原有关键 Lua 沿用。
- 未运行游戏，未实测平台边缘、传送中途拆座或多角色同时到达的实机表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
