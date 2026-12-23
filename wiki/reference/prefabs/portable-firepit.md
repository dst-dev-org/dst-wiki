---
title: "便携营火（portablefirepit）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "Walter 的便携营火：建筑是 3 段燃料的火源（fueled＋cooker），不是容器；收起/锤击把燃料百分比搬进营火包，部署后 13 帧才补进新建筑，满段烧到低段再收会额外掉 1 个木炭。它没有焦架分支，燃烧中仍可右键拆解，是本组唯一允许「带火收起」的一件。"
aliases: ["portablefirepit", "portablefirepit_item", "portablefirepit_item_placer", "便携营火", "便携火坑", "便携营火包", "portable campfire"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/portablefirepit.lua", "prefabs/campfirefire.lua", "prefabs/skilltree_walter.lua", "components/fueled.lua", "components/burnable.lua", "components/portablestructure.lua", "components/rainimmunity.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 便携营火（portablefirepit）

## 快速判断

- 职责与适用：Walter 的便携营火（技能 `walter_camp_fire` 解锁配方）。建筑态是 `campfire` 类火源：`fueled` 3 段＋`cooker`（火上烤）＋`storytellingprop`，**没有容器**；物品态是「营火包」，把燃料百分比记在 `fuel` 字段里带走。[注册](../../../raw/current/scripts/prefabs/portablefirepit.lua#L288-L290)、[组件段](../../../raw/current/scripts/prefabs/portablefirepit.lua#L168-L208)
- 优先使用：改燃料上限／起步燃料／加成 → `TUNING.SKILLS.WALTER.PORTABLE_FIREPIT_*`（影响同键所有实例）；改雨天消耗 → `updatefuelrate` 看降雨状态与 `rainimmunity`（见[典型接入](#让营火在雨天照常烧)）；改「谁能放」→ `deployable.restrictedtag`；查燃料段位与加成 → [[reference/components/fueled]]；查火上烤制 → [[reference/components/cooker]]。
- 重要副作用：`ChangeToItem` 会把「当前燃料百分比＋尚未入账的部署燃料」写进物品；`queued_charcoal` 为真且燃料已到 0–1 段时，收起额外掉 1 个 `charcoal`。反向部署时新建筑先加 `NOCLICK`、13 帧后才把 `item.fuel` 补进去。[转换](../../../raw/current/scripts/prefabs/portablefirepit.lua#L18-L28)、[部署](../../../raw/current/scripts/prefabs/portablefirepit.lua#L213-L228)
- 修改边界：两注册互转、部署／收回、存读档的公共骨架见 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]；本页只写燃料、火源与它和锅／帐篷不同的分支。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `portablefirepit`（便携营火，建筑态） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → `SetDeploySmartRadius(DEPLOYSPACING.ONEPOINTFIVE/2)` → `MakeObstaclePhysics(0.25)` → 小地图 `portablefirepit.png`（priority 1）→ bank＝build `portable_firepit`、播 `idle`、藏 `mouseover` → `campfire`／`structure`／`wildfireprotected`／`portable_campfire` 标签 → `displaynamefn`（**不用** `SetPrefabNameOverride`）→ `SetPristine` → 主模拟：portablestructure→inspectable→burnable→lootdropper→workable(HAMMER×2)→fueled→cooker→storytellingprop→hauntable→OnSave/OnLoad→`DoTaskInTime(0, OnInit)` | 无 container／stewer／prototyper；[工厂](../../../raw/current/scripts/prefabs/portablefirepit.lua#L127-L209)、[名字注释](../../../raw/current/scripts/prefabs/portablefirepit.lua#L159-L160) |
| `portablefirepit_item`（便携营火，背包／部署态） | `itemfn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → bank／build 同款、播 `kit` → `portableitem` 标签 → `MakeInventoryFloatable("small", .15, FLOATABLE_SCALE)`（缩放 `{1.3, 0.9, 1.3}`）→ `SetPristine` → 主模拟：inspectable、inventoryitem、deployable（`restrictedtag="portable_campfire_user"`＋`ondeploy`＋`SetDeploySpacing(ONEPOINTFIVE)`）、hauntable、`MakeSmallBurnable(inst, 30)`＋`MakeSmallPropagator`，`inst.fuel = TUNING.SKILLS.WALTER.PORTABLE_FIREPIT_FUEL_START` | 注册在第三行；[物品工厂](../../../raw/current/scripts/prefabs/portablefirepit.lua#L240-L286)、[部署回调](../../../raw/current/scripts/prefabs/portablefirepit.lua#L213-L228) |
| `portablefirepit_item_placer` | `MakePlacer("portablefirepit_item_placer", "portable_firepit", "portable_firepit", "placer")` | 放置预览，动画是 `placer` 而不是 `idle`；[注册行](../../../raw/current/scripts/prefabs/portablefirepit.lua#L288-L290) |

名称：`STRINGS.NAMES` 里**只有 `PORTABLEFIREPIT_ITEM`＝「便携营火」这一个键，没有 `PORTABLEFIREPIT`**（[po](../../../raw/current/scripts/languages/chinese_s.po#L349989-L349992)）。所以建筑态用 `displaynamefn` 直接返回该键（[显示名](../../../raw/current/scripts/prefabs/portablefirepit.lua#L102-L104)），再用 `inspectable:SetNameOverride("firepit")` 让**检查文本**仍用火坑的词条——源码注释明确说这正是它不用 `SetPrefabNameOverride` 的原因（[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L171-L173)、[inspectable 注释](../../../raw/current/scripts/components/inspectable.lua#L7-L20)）。它没有皮肤，部署时也不传皮肤参数。

配方：`log` 3＋`rope` 1＋`rocks` 4，`TECH.NONE`，`builder_skill = "walter_camp_fire"`——解锁条件是 Walter 的技能而非角色标签（[recipes.lua](../../../raw/current/scripts/recipes.lua#L251-L251)）；部署资格用的是同一技能给的 `portable_campfire_user` 标签（[技能节点](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L393-L394)）。

## 与共用工厂的差异

- **没有任何容器或耐久**：收起时唯一要搬的是燃料百分比；`ChangeToItem` 直接 `SpawnPrefab` 后移除建筑，而组件只负责把 `Dismantle` 转给它（[转换](../../../raw/current/scripts/prefabs/portablefirepit.lua#L18-L28)、[组件](../../../raw/current/scripts/components/portablestructure.lua#L1-L16)）。
- **没有烧毁分支**：建筑的 `burnable` 是手工 `AddComponent("burnable")`，只加了 `portable_campfirefire` 火苗 FX 与 `onextinguish` 监听，**没有 `SetOnBurntFn`**；火苗由燃料段位驱动，因此不存在「焦架＋灰」状态（[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L175-L178)）。物品态则是普通的 `MakeSmallBurnable(inst, 30)`，烧完按默认物品规则留 1 个 `ash`。
- **燃烧中也能右键收回**：`ACTIONS.DISMANTLE` 对燃烧中的实体一般直接失败，但对带 `campfire` 标签的实体放行——便携营火同时带 `campfire` 与 `portable_campfire`，所以「带着火收起来」是合法路径；右键菜单另要求放置者有 `portable_campfire_user`（[服务端](../../../raw/current/scripts/actions.lua#L4577-L4580)、[发现条件](../../../raw/current/scripts/componentactions.lua#L677-L686)）。
- **锤击直接转换**：`workable:SetOnFinishCallback(ChangeToItem)`，不是锅那种先灭火再转换的 `onhammered`；`onwork` 每一下先播 `hit`，若还在部署等待期则立刻取消任务并把燃料入账（[配置](../../../raw/current/scripts/prefabs/portablefirepit.lua#L180-L185)、[打断部署](../../../raw/current/scripts/prefabs/portablefirepit.lua#L38-L45)）。
- **建筑自定义读写 `queued_charcoal`**：`OnSave`／`OnLoad` 只处理这个标记（[注册](../../../raw/current/scripts/prefabs/portablefirepit.lua#L203-L204)），已入账燃料由 `fueled` 保存、它只在当前值不等于上限时写 `fuel`（满燃料不写）；部署任务里的待补值不进存档——部署后 13 帧内保存会丢掉只在 `deploytask.fuel` 里的值，旧营火包在 `ondeploy` 时已删除，建筑存档里也没有这笔燃料（[建筑存档](../../../raw/current/scripts/prefabs/portablefirepit.lua#L119-L125)、[燃料存档](../../../raw/current/scripts/components/fueled.lua#L133-L143)、[部署](../../../raw/current/scripts/prefabs/portablefirepit.lua#L213-L228)）。

## 燃料、段位与木炭

| 项 | 取值与来源 | 行为与证据 |
|---|---|---|
| 燃料上限 | `TUNING.SKILLS.WALTER.PORTABLE_FIREPIT_FUEL_MAX = (night_time + dusk_time) * 1.5`（秒） | 构造时写入 `fueled.maxfuel`（[配置](../../../raw/current/scripts/prefabs/portablefirepit.lua#L187-L188)、[常量](../../../raw/current/scripts/tuning.lua#L7375-L7378)） |
| 段数 | `SetSections(3)`；`getstatus` 只登记 0→`OUT`、1→`EMBERS`、2→`NORMAL` 三个表项（词条复用 4 段火坑写的字符串），**第 3 段没有表项**，返回 nil 后由检查组件的其它状态分支接续 | 第 3 段仅当查看者带 `storyteller` 组件（原版由 Walter 持有，[walter](../../../raw/current/scripts/prefabs/walter.lua#L1194-L1194)）且非夜间时特判返回 `NORMAL`；其余情况（含 Walter 夜间）都返回 nil（[状态](../../../raw/current/scripts/prefabs/portablefirepit.lua#L84-L100)） |
| 加燃料加成 | `fueled.bonusmult = 2` | 玩家投入燃料时燃料值先乘该系数（[赋值](../../../raw/current/scripts/prefabs/portablefirepit.lua#L191-L191)、[消费](../../../raw/current/scripts/components/fueled.lua#L210-L210)） |
| 消耗速率 | 平时 1；下雨且 `rainimmunity == nil` 时 `1 + 2 × precipitationrate`（最高 3 倍） | `fueled` 每拍先按当前 rate 扣量、再调 `updatefn` 重算下一次的 rate，所以改动影响下一拍；`updatefuelrate` 现读 TUNING 常量与降雨状态，改常量会影响所有同键实例（[updatefuelrate](../../../raw/current/scripts/prefabs/portablefirepit.lua#L55-L57)、[扣量顺序](../../../raw/current/scripts/components/fueled.lua#L325-L337)、[常量](../../../raw/current/scripts/tuning.lua#L7375)） |
| 段位回调 | 升到满段时 `queued_charcoal = true`；降到 0 段时灭火，**只有 `queued_charcoal` 为真才掉 1 个 `charcoal`**；其余段位点燃并同步火苗等级 | `queued_charcoal` 随存档保存；新营火从 1/3 起步（段位 2），烧尽时没有这个标记（[回调](../../../raw/current/scripts/prefabs/portablefirepit.lua#L64-L82)、[段位换算](../../../raw/current/scripts/components/fueled.lua#L177-L179)） |
| 收起时的木炭 | `queued_charcoal` 为真且当前段位 ≤1 → `SpawnLootPrefab("charcoal")` | 与「烧到 0 段掉炭」是两处独立代码，但都以 `queued_charcoal`（曾到满段）为前提（[转换](../../../raw/current/scripts/prefabs/portablefirepit.lua#L24-L26)） |
| 部署补燃料 | 新建筑先 `NOCLICK`，13 帧后 `onpostdeploy` 把 `item.fuel` 加进 `fueled` 并去掉 `NOCLICK` | 在等待期中锤一下会立即入账；在等待期内存档则待补值不进存档（见差异节的丢失路径）（[部署](../../../raw/current/scripts/prefabs/portablefirepit.lua#L30-L45)、[ondeploy](../../../raw/current/scripts/prefabs/portablefirepit.lua#L213-L228)） |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fueled | `maxfuel`／`accepting`／3 段／`bonusmult`／`SetTakeFuelFn`／`SetUpdateFn`／`SetSectionCallback`；燃料百分比是唯一跨形态状态 | 主模拟；下雨修正按世界状态重算 | [[reference/components/fueled]]；[配置](../../../raw/current/scripts/prefabs/portablefirepit.lua#L187-L194) |
| 组件：burnable | 手工挂载，无 `SetOnBurntFn`；`AddBurnFX("portable_campfirefire", …)` 让火苗跟着段位；`onextinguish` 把燃料清零 | 双端表现，服务端结算 | [[reference/components/burnable]]、[[reference/prefabs/fire]]；[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L175-L178) |
| 组件：cooker | 火上烤制（`cooker`＋`cooker` 标签），复用营火逻辑 | 主模拟；`burnable:IsBurning()` 之类由燃料段位驱动 | [[reference/components/cooker]]；[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L196-L197) |
| 组件：storytellingprop | 只添加 `storytellingprop` 标签，供讲故事动作发现（带标签的实体＋带 `storyteller` 的 doer 才出 TELLSTORY）；`getstatus` 第 3 段读的是**查看者的 `storyteller` 组件**，两者不是同一机制 | 主模拟挂组件，标签双端可见 | [组件](../../../raw/current/scripts/components/storytellingprop.lua#L1-L12)、[动作发现](../../../raw/current/scripts/componentactions.lua#L872-L879)、[第 3 段状态](../../../raw/current/scripts/prefabs/portablefirepit.lua#L84-L100) |
| 组件：portablestructure | `SetOnDismantleFn(ChangeToItem)`；函数自己 `Remove` 建筑 | 主模拟 | [[reference/components/portablestructure]]；[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L168-L169) |
| 组件：deployable（物品态） | `restrictedtag="portable_campfire_user"`、间距 `ONEPOINTFIVE`、`ondeploy` 建建筑 | 主模拟；客户端靠 replica 预览 | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L268-L272) |
| 组件：hauntable | 冷却 `HAUNT_COOLDOWN_HUGE`；作祟按稀有概率加 `MED_FUEL` 并把作祟值降到 `HAUNT_SMALL` | 主模拟 | [[reference/components/hauntable]]；[作祟](../../../raw/current/scripts/prefabs/portablefirepit.lua#L106-L113) |
| 关联 Prefab：`portable_campfirefire` | 火苗 FX，由 `burnable` 的 `AddBurnFX` 跟随实体；外观只有 3 档（`level1`／`level1a`／`level2`），正好对应 3 个燃料段，热值 70／77.5／85 | 双端 FX；档位由 `SetFXLevel(段位)` 推送 | [[reference/prefabs/fire]]；[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L177-L177)、[三档与热值](../../../raw/current/scripts/prefabs/campfirefire.lua#L26-L33) |
| 关联 Prefab：`charcoal` | 「烧到 0 段」与「满段后低段收起」两条路径各可掉 1 个，**都要求 `queued_charcoal` 为真（曾烧到满段）**；1/3 起步的新营火烧尽不掉炭 | 主模拟生成 | [[reference/prefabs/ashes-and-charcoal]]；[两处生成](../../../raw/current/scripts/prefabs/portablefirepit.lua#L24-L26) |
| 资源 | `anim/portable_firepit.zip`、小地图 `portablefirepit.png` | 静态声明；压缩包内容未验证 | [资源](../../../raw/current/scripts/prefabs/portablefirepit.lua#L1-L4) |

## 典型接入

### 让营火在雨天照常烧

- 前提与选择：目标文件 `modmain.lua`。`updatefuelrate` 每次重算都现读「是否下雨、实体有没有 `rainimmunity`、`TUNING.SKILLS.WALTER.PORTABLE_FIREPIT_RAIN_RATE`」；给单个建筑补 `rainimmunity` 只影响该实例，直接改 TUNING 常量则改变所有同键营火（含已有实例），所以示例选择加组件。
- 生效与撤销：`fueled` 每拍先按当前 rate 扣量、再调 `updatefn` 重算，所以加组件后从**下一次重算**起按 1 倍消耗，正在结算的那一拍仍用此前 rate；组件不入存档，读档后按当时是否启用重新构造。停用后新构造的营火恢复雨天加成，同一次会话里已挂组件的实例仍免疫。`rainimmunity` 是通用组件（雨棚、晾肉架等也用它），给建筑挂上等于声明「该实体对雨免疫」，见[组件](../../../raw/current/scripts/components/rainimmunity.lua#L1-L18)。
- 原版依据：[雨天倍率](../../../raw/current/scripts/prefabs/portablefirepit.lua#L55-L57)、[常数](../../../raw/current/scripts/tuning.lua#L7375)。

```lua
-- modmain.lua：便携营火在雨天也按 1 倍速率消耗燃料
AddPrefabPostInit("portablefirepit", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return -- 燃料结算只在服务端
    end
    if inst.components.rainimmunity == nil then
        inst:AddComponent("rainimmunity")
    end
end)
```

- 调整与验证：示例只影响挂上组件的实例，不改变上限、加成、火苗与掉落，也不影响其它营火；`rainimmunity` 还会被湿润、酸雨等系统读取，对建筑通常无额外影响但属全局语义。示例仅做语法检查，未进游戏运行。

## 常见陷阱与限制

- **误区：便携营火和便携锅一样是「容器＋可烹饪」设备。** 它没有 container／stewer：火上烤制由 `cooker` 负责（放上去直接烤），不能囤食材，也不存在「锅里的菜」。
- **误区：烧过的营火会变成焦架或掉灰。** 建筑的 `burnable` 没设 `OnBurnt`，燃料烧完只是灭火；锤击或拆解都直接变成营火包（[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L175-L178)）。
- **边界：木炭不是「烧完必掉」。** 自然烧到 0 段时，只有 `queued_charcoal` 为真才掉 1 个；收起时同样要求这个前提且当前段位 ≤1。刚放下的营火（1/3 燃料、段位 2、从未满段）烧尽与收起都不给木炭（[回调](../../../raw/current/scripts/prefabs/portablefirepit.lua#L64-L82)、[转换](../../../raw/current/scripts/prefabs/portablefirepit.lua#L24-L26)）。
- **边界：部署后有 13 帧的「未入账」窗口。** 新建筑先带 `NOCLICK`，燃料在 `onpostdeploy` 才补进去；这段时间锤掉它会走 `onhit` 的提前结算，而不是把燃料留在物品上（[部署](../../../raw/current/scripts/prefabs/portablefirepit.lua#L30-L36)、[打断](../../../raw/current/scripts/prefabs/portablefirepit.lua#L38-L45)）。
- **边界：显示名与检查文本不同源。** 通用显示名取 `PORTABLEFIREPIT_ITEM`，检查文本用 `firepit` 的词条；只改 `STRINGS.NAMES.PORTABLEFIREPIT_ITEM` 不会改检查面板的名（[po](../../../raw/current/scripts/languages/chinese_s.po#L349989-L349992)、[名字覆写](../../../raw/current/scripts/prefabs/portablefirepit.lua#L171-L173)）。
- **待核验：** 燃烧中右键收回、雨天速率与 13 帧窗口在多人环境下的表现，未运行验证。

## 验证记录

- 源码审阅：2026-11-16，`steam-buildid:26474873`。实读 `prefabs/portablefirepit.lua` 全文，核验 fueled 配置与段位回调、`updatefuelrate` 的雨天分支与 `rainimmunity` 读取、`queued_charcoal` 的两条木炭路径、`ChangeToItem` 的燃料搬运、部署与提前结算、`displaynamefn`／`inspectable` 名称分工、DISMANTLE 的 campfire 例外、`chinese_s.po` 里缺失的本体名键。
- 未覆盖：`cooker` 的烤制结算与 `portable_campfirefire` FX 表现（归各自页／组件页）、`fueled` 段位的通用语义、多人竞态与读档中间态。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/portable-cookpot#便携结构公共工厂]]（本组部署／收回／存读档共用链）
- [[reference/components/fueled]]、[[reference/components/cooker]]、[[reference/components/burnable]]、[[reference/components/deployable]]
- [[reference/prefabs/fire]]（营火类火源与 `portable_campfirefire`）、[[reference/prefabs/ashes-and-charcoal]]（木炭与灰烬）
- [[reference/prefabs/portable-tent]]（同为 Walter 的可收放设备）、[[reference/prefabs/portable-blender]]、[[reference/prefabs/portable-spicer]]
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
