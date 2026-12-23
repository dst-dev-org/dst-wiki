---
title: "角色专属便携容器：战斗号子罐与野餐盒（battlesong_container、elixir_container）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇格弗德与温蒂的两只角色专属随身容器：8 格战斗号子罐按 battlesong 标签收号子，9 格野餐盒按 ghostlyelixir／ghostflower 标签收灵药与幽灵花；制作走 TECH.NONE＋builder_skill，开启靠 container.restrictedtag 与技能树标签绑定使用者。"
aliases: ["battlesong_container", "elixir_container", "战斗号子罐", "野餐盒", "号子罐", "灵药盒", "药剂盒", "角色专属容器"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/battlesong_container.lua", "prefabs/elixir_container.lua", "prefabs/backpack.lua", "prefabs/icepack.lua", "containers.lua", "components/container.lua", "components/inventoryitem.lua", "components/builder.lua", "entityscript.lua", "actions.lua", "stategraphs/SGwilson.lua", "recipes.lua", "prefabs/skilltree_wathgrithr.lua", "prefabs/skilltree_wendy.lua", "prefabs/battlesongs.lua", "prefabs/ghostly_elixirs.lua", "prefabs/ghostflower.lua", "languages/chinese_s.po", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 角色专属便携容器：战斗号子罐与野餐盒（battlesong_container、elixir_container）

## 快速判断

- 职责与适用：两只是**同一套模板复制出来的角色专属随身容器**——薇格弗德的战斗号子罐（8 格，只收带 `battlesong` 标签的号子）与温蒂的野餐盒（9 格，收带 `ghostlyelixir` 或 `ghostflower` 标签的灵药与幽灵花）。两者都是可拾取物品，靠 `portablestorage` 标签在库存内直接打开（动作按**顶层持有者**豁免掉落；罐在背包里时顶层持有者仍是玩家），不放置、不落地开盖。[号子罐工厂](../../../raw/current/scripts/prefabs/battlesong_container.lua#L78-L133)、[野餐盒工厂](../../../raw/current/scripts/prefabs/elixir_container.lua#L79-L134)
- 优先使用：改"能收什么"改 `containers.params` 的 `itemtestfn`（[号子罐](../../../raw/current/scripts/containers.lua#L1980-L1985)、[野餐盒](../../../raw/current/scripts/containers.lua#L2042-L2046)）；改"谁能打开"改 `container.restrictedtag` 或对应技能；容器通用行为（格子、GiveItem、开关回调）只看 [[reference/components/container]]，本页不复述。
- 重要副作用：技能取消激活时角色失去 `battlesongcontaineruser`／`elixircontaineruser` 标签，**已造出的容器对原主人也不再可开**（物品与内容都还在）；两只都可燃烧：燃尽回调先 `DropEverything`（内容**先**落在原地），再走 `DefaultBurntFn`——灰烬只在**非海洋**落点生成 1 份，本体移除在地图判断之外。[可开性判定](../../../raw/current/scripts/components/container.lua#L1644-L1653)、[燃尽](../../../raw/current/scripts/prefabs/battlesong_container.lua#L55-L58)、[灰烬分支](../../../raw/current/scripts/standardcomponents.lua#L31-L43)
- 修改边界：本页覆盖两个注册的工厂、布局参数、过滤与门禁；号子／灵药本身的数值与效果归既有页（[[reference/components/singinginspiration]]、[[reference/prefabs/ghost-remedies]]），`portablestorage` 的完整打开链归 [[reference/prefabs/beargerfur-sack#关键流程]]，不在此重复。两只在 `prefabskins.lua` 无皮肤登记（字面检索全文件）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `battlesong_container`（战斗号子罐） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → bank＝build `battlesong_container`、播 `closed` → `MakeInventoryPhysics` → `MakeInventoryFloatable("small", 0.3, {0.8,1,0.8}, nil, nil, {bank="battlesong_container", anim="closed"})` → `SetPristine` → 打 `portablestorage`（两端都执行）→ 主模拟：inspectable、lootdropper、container、inventoryitem、小燃烧＋中传播、作祟 helper | 8 格（2×4）；布局键 `battlesong_container`，`ui_backpack_2x4`、`type="chest"`；打开音 `meta3/wigfrid/battlesong_container_open`。[布局](../../../raw/current/scripts/containers.lua#L1956-L1978)、[注册](../../../raw/current/scripts/prefabs/battlesong_container.lua#L136-L136) |
| `elixir_container`（野餐盒） | 同上骨架：`fn` → bank＝build `elixir_container` → 漂浮 `("small", 0.3, {1.35,1,1.35})` → `SetPristine` → `portablestorage` → 主模拟组件段与号子罐逐行同构 | 9 格（3×3）；布局键 `elixir_container`，`ui_elixir_container_3x3`、`type="chest"`；打开音 `meta5/wendy/basket_open`。[布局](../../../raw/current/scripts/containers.lua#L2019-L2040)、[注册](../../../raw/current/scripts/prefabs/elixir_container.lua#L137-L137) |

两者的 `assets` 都声明了本体动画与 `*_open` 库存图，但**界面动画包裹与布局并不完全对应**：野餐盒声明 `ui_elixir_container_3x3`，与布局的 `animbank/animbuild` 一致（[野餐盒资源](../../../raw/current/scripts/prefabs/elixir_container.lua#L1-L6)、[布局](../../../raw/current/scripts/containers.lua#L2019-L2031)）；号子罐声明的却是 `ui_icepack_2x3`，布局实际使用 `ui_backpack_2x4`——该包由 `backpack.lua`／`icepack.lua` 声明，号子罐布局没有任何使用 `ui_icepack_2x3` 的点，属源码遗留声明，**克隆这只容器时要补 `ui_backpack_2x4` 界面包**（[号子罐资源](../../../raw/current/scripts/prefabs/battlesong_container.lua#L1-L6)、[布局](../../../raw/current/scripts/containers.lua#L1956-L1968)、[backpack 资源](../../../raw/current/scripts/prefabs/backpack.lua#L1-L6)、[icepack 资源](../../../raw/current/scripts/prefabs/icepack.lua#L1-L5)）。第 4 个实参 `prefabs` 是空表，**没有声明任何依赖 Prefab**（[号子罐](../../../raw/current/scripts/prefabs/battlesong_container.lua#L8-L11)）。

名称核验（简中 `chinese_s.po` 的 `msgctxt` 定向读取）：`STRINGS.NAMES.BATTLESONG_CONTAINER`＝"战斗号子罐"（[L341865](../../../raw/current/scripts/languages/chinese_s.po#L341865)）、`STRINGS.NAMES.ELIXIR_CONTAINER`＝"野餐盒"（[L345225](../../../raw/current/scripts/languages/chinese_s.po#L345225)）。标题中文取这两个已核验实显名。

配方：战斗号子罐＝木板 2＋金块 3＋蓝色羽毛 2＋蜂蜡 2，`TECH.NONE`、`builder_skill="wathgrithr_songs_container"`（[recipes.lua:195](../../../raw/current/scripts/recipes.lua#L195-L195)）；野餐盒＝树枝 6＋木板 1＋蛛丝 4，`TECH.NONE`、`builder_skill="wendy_potion_container"`（[recipes.lua:162](../../../raw/current/scripts/recipes.lua#L162-L162)）。`TECH.NONE` 表示不需要原型机，但 `builder_skill` 是**硬门禁**：制作者必须已激活该技能（[builder 判定](../../../raw/current/scripts/components/builder.lua#L876-L877)）；这两个技能树分别由 `wathgrithr.lua`、`wendy.lua` 声明加载（[号子技能树资源](../../../raw/current/scripts/prefabs/wathgrithr.lua#L7-L7)、[温蒂技能树资源](../../../raw/current/scripts/prefabs/wendy.lua#L21-L21)）。材料中文名按 .po 实显：`FEATHER_ROBIN_WINTER`＝"蓝色羽毛"（[L345435](../../../raw/current/scripts/languages/chinese_s.po#L345435-L345437)）。

## 关键流程

1. **技能授予使用者标签**。薇格弗德 `wathgrithr_songs_container` 技能 `onactivate` 加 `battlesongcontaineruser`、`ondeactivate` 移除（[技能定义](../../../raw/current/scripts/prefabs/skilltree_wathgrithr.lua#L395-L400)）；温蒂 `wendy_potion_container` 是 `root = true` 的主动技能，同样在激活／取消时加删 `elixircontaineruser`（[技能定义](../../../raw/current/scripts/prefabs/skilltree_wendy.lua#L110-L125)）。
2. **容器把标签变成开箱门禁**。`container.restrictedtag` 在工厂里直接赋值（[号子罐](../../../raw/current/scripts/prefabs/battlesong_container.lua#L110-L117)、[野餐盒](../../../raw/current/scripts/prefabs/elixir_container.lua#L111-L118)）；`IsRestricted` 用 `target:HasTag(restrictedtag)` 判定（[container.lua](../../../raw/current/scripts/components/container.lua#L1644-L1653)），RUMMAGE 在属性检查失败时返回 `false, "RESTRICTED"`（[actions.lua](../../../raw/current/scripts/actions.lua#L1094-L1096)）。
3. **在库存里打开**。RUMMAGE 走物品当 `invobject` 的分支，丢出与否看 `inventoryitem:GetGrandOwner()`（顶层持有者）：罐在玩家背包里时顶层是玩家，`droponopen` 的"从库存丢出再开"被 `portablestorage` 豁免，直接 `Open`；罐若被塞进世界箱子，顶层是箱子（非玩家）→ 不豁免：**只有箱子正被操作者本人打开**（`IsOpenedBy(doer)`）时才会把罐从箱子丢到地上再开，箱子没打开则静默失败（且实体不在场景，通常也选不到该目标）。视线检查还有短路：条件是 `ismount or owner == doer or CanEntitySeeTarget(...)`——背包态（`owner == doer`）与骑乘自身直接跳过关卡，黑暗里也能开；世界箱与地面态才要求看得见，否则静默失败（[actions.lua](../../../raw/current/scripts/actions.lua#L1103-L1134)、[GrandOwner](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)）。玩家侧进 `start_pocket_rummage`，靠 `keep_pocket_rummage` 维持开启；自关同样看顶层持有者，分特例与非特例：特例（顶层是开启者或其坐骑）需要该标签、关闭时推 `ms_closeportablestorage`；非特例（地面 nil、世界箱的箱子）在开启者骑着别的坐骑时**立即关**，否则按距离／视线关，且不推该事件（[状态机](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24658-L24718)、[OnUpdate](../../../raw/current/scripts/components/container.lua#L1059-L1084)）。共用链的两态对照在 [[reference/prefabs/beargerfur-sack#关键流程]]。
4. **格子数与过滤在 WidgetSetup 落地**。`WidgetSetup` 从 `containers.params` 复制 layout／`itemtestfn`／`priorityfn` 等字段后设为只读，并按 `#slotpos` 定 `numslots`（[container.lua](../../../raw/current/scripts/components/container.lua#L86-L97)、[containers.widgetsetup](../../../raw/current/scripts/containers.lua#L9-L17)）。收物判定最终落到 `itemtestfn`（[CanTakeItemInSlot](../../../raw/current/scripts/components/container.lua#L269-L296)）：号子罐要求 `HasTag("battlesong")`，野餐盒要求 `HasAnyTag("ghostlyelixir", "ghostflower")`。
5. **拾取优先只在打开时生效**。两只都把 `itemtestfn` 复用作 `priorityfn`（[号子罐](../../../raw/current/scripts/containers.lua#L1985-L1985)、[野餐盒](../../../raw/current/scripts/containers.lua#L2046-L2046)）；但"专用容器"候选要求容器已由本人打开，或满足 `not (droponopen or container.inst:HasTag("portablecontainer"))`——源码用的是 **`portablecontainer` 标签**（全 `scripts/` 只有 4 处 `HasTag` 比较、没有任何 `AddTag` 添加点），所以实际排除靠的是 `droponopen = true`；两只都带该标记，**未打开时不参与自动入栏**（[候选筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1494)、[容器侧同名判定](../../../raw/current/scripts/components/container.lua#L789-L798)）。
6. **开关表现与入库收尾**。`onopenfn` 播 `open`、把库存图切成 `*_open` 并播世界音；`skipopensnd`／`skipclosesnd` 抑制 HUD 侧默认音（[号子开关回调](../../../raw/current/scripts/prefabs/battlesong_container.lua#L23-L46)、[跳过 UI 音](../../../raw/current/scripts/components/container.lua#L639-L649)）。被收进库存时 `OnPutInInventory` 强制 `Close` 并播 `closed`（[号子罐](../../../raw/current/scripts/prefabs/battlesong_container.lua#L48-L51)）。
7. **存档**。内容物由 container 组件的 `OnSave`／`OnLoad` 保存与重建；容器自身只额外记录 `burnt`（[号子罐存读](../../../raw/current/scripts/prefabs/battlesong_container.lua#L62-L72)）。读档时 `OnLoad` 若发现 `burnt` 会再调用一次 `burnable.onburnt`，即重跑 `DropEverything`＋`DefaultBurntFn`。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：container | `WidgetSetup` 取布局与过滤，`restrictedtag` 门禁，`onopenfn`／`onclosefn` 做动作表现，`droponopen = true` 参与"落地开箱／专用容器"判定 | 仅主模拟持有；客户端用 `replica.container` 读布局 | [[reference/components/container]]；[装配](../../../raw/current/scripts/prefabs/battlesong_container.lua#L110-L117)、[复用判定](../../../raw/current/scripts/components/container.lua#L791-L800) |
| 组件：inventoryitem | 承载"可拾取、可入栏"，`SetOnPutInInventoryFn` 在入栏时强制关盖；未设 `cangoincontainer = false`（默认 true） | 主模拟挂载；默认值见 [inventoryitem](../../../raw/current/scripts/components/inventoryitem.lua#L67-L67) | [[reference/components/inventoryitem]]；[入栏回调](../../../raw/current/scripts/prefabs/elixir_container.lua#L120-L121) |
| 组件：burnable／propagator | `MakeSmallBurnable`＋`MakeMediumPropagator`；`SetOnBurntFn(OnBurnt)` 先掉内容再走 `DefaultBurntFn` | 主模拟；灰烬生成受"落点是否海洋"影响 | [[reference/components/burnable]]；[销毁链](../../../raw/current/scripts/standardcomponents.lua#L18-L35) |
| 组件：hauntable | `MakeHauntableLaunchAndDropFirstItem`——作祟只把容器弹飞，不掉出内容物 | 主模拟；回调不抽概率，工厂不改已有冷却 | [[reference/components/hauntable]]；[helper](../../../raw/current/scripts/standardcomponents.lua#L1337-L1340)、[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| API／数据：`IsRestricted` | 非玩家目标直接返回 `false`（限制只对玩家生效）；玩家目标在 `restrictedtag` 为 nil 或空串时放行，否则要求带该标签 | 服务端判定；客户端不读该字段 | [实现](../../../raw/current/scripts/components/container.lua#L1644-L1653)、[动作返回](../../../raw/current/scripts/actions.lua#L1094-L1096) |
| 标签：`battlesong`／`ghostlyelixir`／`ghostflower` | 过滤集合的实际来源：号子道具在工厂打 `battlesong`；灵药在 `potion_fn` 打 `ghostlyelixir`；幽灵花自带 `ghostflower` | 均为物品实体标签，两端可见 | [号子标签](../../../raw/current/scripts/prefabs/battlesongs.lua#L120-L120)、[灵药标签](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L417-L417)、[幽灵花标签](../../../raw/current/scripts/prefabs/ghostflower.lua#L56-L56) |
| 关联 Prefab：`ash` | 燃尽时由 `DefaultBurntFn` 生成；容器本体同时清除实体 | 主模拟；海上落点不生成 | [DefaultBurntFn](../../../raw/current/scripts/standardcomponents.lua#L31-L40) |
| 资源：动画与图标 | 本体 bank／build 与 `anim/*.zip`、HUD 槽背景 `battlesong_slot.tex`／`elixir_slot.tex`、小地图图 `battlesong_container.png`／`elixir_container.png` | 原版静态声明；只验证声明与使用点，不分发资源 | [号子资源](../../../raw/current/scripts/prefabs/battlesong_container.lua#L1-L6)、[号子槽背景](../../../raw/current/scripts/containers.lua#L1970-L1978)、[野餐盒槽背景](../../../raw/current/scripts/containers.lua#L2033-L2033) |

## 典型接入

### 让非原角色也能打开这两只容器

- 前提与选择：目标模组 `modmain.lua`；`restrictedtag` 不在 `WidgetSetup` 的只读字段表内（[只读字段](../../../raw/current/scripts/components/container.lua#L73-L97)），可在 postinit 里替换；比起复制整套容器，这是最小改动点。
- 生效与撤销：container 组件只在服务端存在（客户端持 `replica.container`），因此只需在主模拟改；卸载模组后新生成的容器恢复原门禁，已存在的旧实例在重新构造／读档重建时回到默认。
- 原版依据：门禁读的是 `inst.components.container.restrictedtag` 与目标标签（[IsRestricted](../../../raw/current/scripts/components/container.lua#L1644-L1653)），RUMMAGE 失败时给 `"RESTRICTED"`（[actions.lua](../../../raw/current/scripts/actions.lua#L1094-L1096)）。

```lua
-- modmain.lua：私人服务器放开两只容器的"谁能开"，保留各自的过滤
local function RemoveContainerRestriction(prefab)
    AddPrefabPostInit(prefab, function(inst)
        if GLOBAL.TheWorld == nil or not GLOBAL.TheWorld.ismastersim then
            return -- container 组件只在服务端
        end
        if inst.components.container ~= nil then
            inst.components.container.restrictedtag = nil
        end
    end)
end

RemoveContainerRestriction("battlesong_container")
RemoveContainerRestriction("elixir_container")
```

- 调整与验证：只放开"谁能开"，收物集合仍由各 `itemtestfn` 决定；若要连制作门禁一起放开，得另改配方属性 `builder_skill`（`recipes.lua` 是数据表，需 postinit 配方或改 `AllRecipes`），本片段不涉及。示例仅做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **误区：技能只是"能制作"的装饰**。制作与开启是两道门禁：`builder_skill` 管制作（[builder.lua](../../../raw/current/scripts/components/builder.lua#L876-L877)），`restrictedtag` 管开启（[IsRestricted](../../../raw/current/scripts/components/container.lua#L1644-L1653)）。技能被取消后，原主人对自己造出的容器也开不了，物品与内容不会掉落。
- **边界：过滤只看标签，不看物品名或类别**。号子罐只认 `battlesong`；野餐盒只认 `ghostlyelixir`／`ghostflower`。给模组新号子／灵药补同标签即可入罐，反向"把别的药水塞进野餐盒"则会被 `CanTakeItemInSlot` 拒绝。
- **边界：`priorityfn` 不等于"拾到就进罐"**。两只都带 `droponopen`（候选条件里的 `portablecontainer` 标签在原版没有添加点，排除实际由 `droponopen` 决定），专用容器候选要求"已打开"才成立；没打开时新拾取物仍先进主栏（[候选筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1494)）。
- **边界：燃尽时"内容先落、灰烬后出"是两步**。`OnBurnt` 先 `DropEverything` 把内容丢在原地，再 `DefaultBurntFn`：**仅非海洋落点**才生成 1 份灰，随后 `inst:Remove()`——移本体不在地图判断内，所以海上烧掉只掉内容、不留灰。火场里烧掉等于把内容物丢在火里，没有"内容物防烧"字段（[燃尽](../../../raw/current/scripts/prefabs/elixir_container.lua#L55-L58)、[灰烬分支](../../../raw/current/scripts/standardcomponents.lua#L31-L43)）。
- **边界：容器可被并进无过滤容器**。两者都没把 `cangoincontainer` 置 false（默认 true，[默认值](../../../raw/current/scripts/components/inventoryitem.lua#L67-L67)），所以能放进箱子／背包；但两只的 `itemtestfn` 只收标签物，**彼此装不进去**。
- **边界：烧毁存档读回时内容先重建、再被丢在容器原位**。读档顺序是组件 `OnLoad` 先于 prefab `inst.OnLoad`（[entityscript](../../../raw/current/scripts/entityscript.lua#L2013-L2021)）→ container 的 `OnLoad` 逐件 `SpawnSaveRecord`＋`GiveItem` 重建（[container.lua](../../../raw/current/scripts/components/container.lua#L996-L1005)）→ 随后 prefab `OnLoad` 因 `burnt` 调用 `burnable.onburnt`（[号子罐](../../../raw/current/scripts/prefabs/battlesong_container.lua#L68-L72)）→ `OnBurnt` 的 `DropEverything` 把刚重建的内容丢在容器位置（[OnBurnt](../../../raw/current/scripts/prefabs/battlesong_container.lua#L55-L58)、[DropEverything](../../../raw/current/scripts/components/container.lua#L182-L205)）。因此内容物不是"先被丢掉再读档丢失"：它先重建、随后被丢在原地；被 `islockedinslot` 锁定的物品会被 `DropEverything` 跳过（原版只有 WX-78 的两处置 true，进不了这两只容器）；若出现，容器内容物是宿主 child（[inventoryitem](../../../raw/current/scripts/components/inventoryitem.lua#L352-L352)），会随 `DefaultBurntFn` 的 `inst:Remove()`（[standardcomponents](../../../raw/current/scripts/standardcomponents.lua#L43-L43)）经父实体清理子实体一并删除（[entityscript](../../../raw/current/scripts/entityscript.lua#L1787-L1792)），并不存活。具体落点偏移与多件互相挤压的表现未核验。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndDropFirstItem 只抛飞容器，不丢出内容物。未设值时成功冷却默认 5 秒。仅静态核对，未实机测试。
- 源码审阅：2026-11-16，steam-buildid:26474873。实读 `prefabs/battlesong_container.lua`（136 行）、`prefabs/elixir_container.lua`（137 行）全文；核验 `containers.lua` 两段布局与 `itemtestfn`／`priorityfn`、`containers.widgetsetup` 的 numslots 推导、`container.lua` 的 WidgetSetup／CanTakeItemInSlot／IsRestricted／Open／OnUpdate、`actions.lua` 的 RUMMAGE 分支与 RESTRICTED 返回、`SGwilson` 的 pocket_rummage 状态、两棵技能树的标签授予、`builder.lua` 的 builder_skill 判定、`battlesongs.lua`／`ghostly_elixirs.lua`／`ghostflower.lua` 的标签添加点、`recipes.lua` 两条配方、`chinese_s.po` 两个名称键。
- 未覆盖：号子与灵药自身的效果／配方（归既有页）、两个容器的皮肤（`prefabskins.lua` 全文件检索无这两个键）、多人同时开关、HUD 槽位动画包内容；读档 burnt 链已按源码结案（见常见陷阱）。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

## 相关链接

- [[reference/components/container]]（格子、过滤、GiveItem 与开关回调的主章节）
- [[reference/components/inventoryitem]]、[[reference/components/burnable]]、[[reference/components/hauntable]]
- [[reference/prefabs/beargerfur-sack#关键流程]]（`portablestorage` 在库存内打开的共用链）
- [[reference/prefabs/ghost-remedies]]（幽灵灵药效果与配方）、[[reference/components/singinginspiration]]（战歌／灵感）、[[reference/prefabs/wathgrithr_spirit]]（战歌 FX 族）
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
