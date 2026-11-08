---
title: "隐士屋洗衣（hermithouse_laundry_socks／hermithouse_laundry_shorts）"
created: "2026-11-17"
updated: "2026-11-21"
type: prefab
summary: "珍珠婆婆挂在屋前的两件衣物道具（长筒袜／灯笼裤）：共用 MakeLaundry 工厂，升级到五级房时自动填入装饰槽 1/4、可被取走（一、二级房无洗衣，三、四级房只有画成灯笼裤的假装饰 FX）；带 hermithouse_ornament 标签可入任意装饰槽但不计入珍珠装饰分。"
aliases: ["hermithouse_laundry_socks", "hermithouse_laundry_shorts", "hermithouse_laundry", "长筒袜", "灯笼裤", "珍珠的洗衣", "隐士屋洗衣"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/hermithouse_laundry.lua", "prefabs/hermithouse.lua", "components/pearldecorationscore.lua", "prefablist.lua", "languages/chinese_s.po", "containers.lua", "prefabs/hermitcrab.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 隐士屋洗衣（hermithouse_laundry_socks／hermithouse_laundry_shorts）

## 快速判断

- 职责与适用：`prefabs/hermithouse_laundry.lua` 用一份 `MakeLaundry(name)` 工厂注册两件衣物——`hermithouse_laundry_socks`（长筒袜）与 `hermithouse_laundry_shorts`（灯笼裤），挂在婆婆房屋装饰槽的"洗衣位"；物件本体可拾取、可作祟弹开。适合查"按名注文件 + 名称覆盖"的装饰品注册与 CloneAsFx 复用。[注册](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L58-L59)
- 优先使用：查入槽与升级填充看[装饰槽去向](#装饰槽去向)；查 FX 挂接细节先读 [[reference/prefabs/hermithouse-ornament]]（同一条挂接链，本页只记洗衣差异）。
- 重要副作用：装饰分结算显式排除 `hermithouse_laundry` 标签的物品——洗衣物占槽但不给珍珠装饰分贡献点数。[计分排除](../../../raw/current/scripts/components/pearldecorationscore.lua#L535-L554)
- 修改边界：房屋建造升级链、`hermithouse_ornament_fx` 的注册与风摆动画归 [[reference/prefabs/hermithouse-ornament]] 与 [[reference/prefabs/hermithouse#施工与换屋|房体页]]。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermithouse_laundry_socks` | `MakeLaundry("hermithouse_laundry_socks")`：assets 按名注 `anim/<name>.zip`，公共端 Transform/AnimState/Network＋`MakeInventoryPhysics(inst, 0.1)`、标签 `hermithouse_ornament`＋`hermithouse_laundry`、bank/build＝注册名、动画 `grounded`、浮水 small → 主模拟 `inspectable`（`SetNameOverride("hermithouse_laundry")`）＋`inventoryitem`＋`MakeHauntableLaunch`＋方法 `CloneAsFx` | 动画 `grounded` 是落地姿态；被挂上房体后由 FX 另播 `idle_loop`/`wind`（见陷阱）。[工厂](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L6-L56) |
| `hermithouse_laundry_shorts` | 同一工厂，仅 `name` 不同 | 两者除了动画 build／库存图标外无任何逻辑差异；工厂内没有按 name 的分支。[注册](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L58-L59) |

- **名称覆盖**：`SetNameOverride("hermithouse_laundry")` 只改检视描述的查表键（两件共用 `DESCRIBE.HERMITHOUSE_LAUNDRY` 文案），库存名仍按各自注册名取 `STRINGS.NAMES`——显示名是"长筒袜／灯笼裤"，不存在注册名为 `hermithouse_laundry` 的 prefab（prefablist.lua 里的 "hermithouse_laundry" 是开发用清单条目，不是注册）。[名称覆盖](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L44)、[prefablist 条目](../../../raw/current/scripts/prefablist.lua#L561)
- **CloneAsFx**：生成 `hermithouse_ornament_fx` 并把 FX 的 bank/build 覆写成洗衣件自己的动画名；不像风铃那样注入皮肤 build 与 `soundpath`，所以洗衣 FX 没有专属摆放音与风声（风声只在风铃本体按皮肤注入，其余使用方为空——口径与 [[reference/prefabs/hermithouse-ornament#注册与构造|风铃页]] 一致）。[CloneAsFx](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L12-L17)

## 装饰槽去向

- **唯一生成点**：`hermithouse`（四级）经建造升级成 `hermithouse2`（五级）的换房回调里，若新房带容器：槽 4 放 `hermithouse_laundry_shorts`、槽 1 放 `hermithouse_laundry_socks`（`GiveItem` 失败即 `Remove`）；连同 2/3 槽的两枚风铃一起构成默认四槽布局。脚本内没有其他生成洗衣实体的路径（全库 grep 仅此一处 SpawnPrefab 对）。[升级填充](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L512)
- **3/4 级房的假洗衣（画的是灯笼裤）**：无容器的三级房（`hermithouse_construction3`）与四级房（`hermithouse`）的 postinit 调 `AddFakeLaundry(inst, "hermithouse_laundry_shorts", 4)`，直接生成 `hermithouse_ornament_fx` 并把 bank/build 覆写成 `hermithouse_laundry_shorts` 挂在 4 号槽符号位——不是物品实体、不占容器，无对应真品可取。**一、二级房（`hermithouse_construction1/2`）的 postinit 不挂任何洗衣**，真假都没有；五级房由换房回调填真品（见上一条）。[三级](../../../raw/current/scripts/prefabs/hermithouse.lua#L205-L208)、[四级](../../../raw/current/scripts/prefabs/hermithouse.lua#L315-L318)、[一二级无洗衣](../../../raw/current/scripts/prefabs/hermithouse.lua#L193-L201)、[AddFakeLaundry 定义](../../../raw/current/scripts/prefabs/hermithouse.lua#L88-L93)
- **槽位过滤**：五级房四槽的 `itemtestfn` 只要求 `hermithouse_ornament` 标签，洗衣件两件都带该标签，所以**可以放进任意槽**（默认只在 1/4）；yule 换皮的"默认布局"前置判定按槽 1 socks／槽 4 shorts 逐件核对（见 [[reference/prefabs/hermithouse-ornament#常见陷阱与限制|风铃页陷阱]]）。[itemtestfn](../../../raw/current/scripts/containers.lua#L724-L753)、[yule 判定](../../../raw/current/scripts/prefabs/hermithouse.lua#L155-L165)
- **不计分**：`pearldecorationscore` 周期扫描容器时，先按 `not item:HasTag("hermithouse_laundry")` 把洗衣件排除在 ORNAMENTS 计点之外（风铃 2 分/件、wagstaff 物品 8 分/件、冬日盛宴冬季皮肤 4 分/件的规则见 [[reference/prefabs/hermithouse-ornament#皮肤与计分|风铃页]]）。[排除判定](../../../raw/current/scripts/components/pearldecorationscore.lua#L535-L554)

## 获取与去向

- 获取：升级到五级房后打开 `hermithouse2` 的 2×2 容器取走（洗衣件带 `inventoryitem`）；取走后 `itemlose` 会移除房体上的对应 FX。玩家拿到的洗衣件没有任何脚本路径能放回去生成收益——计分排除、无配方、无交易值设定。[升级填充](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L512)
- 检视文案：两件共用 `DESCRIBE.HERMITHOUSE_LAUNDRY`（中文"我要不要提醒她，还是装作没看见？"），角色台词在 speech 各文件按该键书写。[文案键](../../../raw/current/scripts/languages/chinese_s.po#L13879-L13882)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343969-L343977)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventoryitem`／`inspectable`／`hauntable`／`floater` | 可拾取、`SetNameOverride` 共用检视键、作祟弹开、浮水 small | 主模拟（浮水 pristine 前）；两件一致 | [[reference/components/inventoryitem]]、[[reference/components/inspectable]]、[[reference/components/hauntable]]、[[reference/components/floater]]；[构造](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L19-L53) |
| 关联 FX：`hermithouse_ornament_fx` | `CloneAsFx` 生成房体跟随件（不注入皮肤音效） | 注册与风摆归风铃页 | [[reference/prefabs/hermithouse-ornament]]；[克隆](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L12-L17) |
| 宿主 Prefab：`hermithouse2` | 四槽容器宿主；槽 1/4 默认放洗衣件 | 仅五级房有真槽；3/4 级房只有假 FX | [[reference/prefabs/hermithouse#施工与换屋|房体页]]；[填充](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L512) |
| 关联 Prefab：`hermitcrab_shell` | 同属珍珠家园链：搬运海螺吹奏传送的目的地即本页宿主房屋（管理器 `GetPearlsHouse` 返回同一批登记实体），壳页导航已反向链接本页 | 吹奏结算与获取归壳页；五级房才有可取洗衣件 | [[reference/prefabs/hermitcrab-shell]] |
| 消费组件：`pearldecorationscore` | 计分显式排除 `hermithouse_laundry` 标签 | 主机周期扫描 | [[reference/components/pearldecorationscore]]；[排除](../../../raw/current/scripts/components/pearldecorationscore.lua#L535-L554) |
| 资源：`anim/hermithouse_laundry_socks.zip`／`_shorts.zip` | 按注册名各自注 assets；bank/build＝注册名 | 无皮肤 | [工厂](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L6-L10) |

## 常见陷阱与限制

- **没有"洗衣任务"**：派发单工作名"隐士屋洗衣任务"，但 `hermitcrab` 的 `TASKS` 表里没有洗衣相关任务，洗衣件也不参与好感任务链——它是纯装饰兼可拾取道具，工作名按此理解。[任务表](../../../raw/current/scripts/prefabs/hermitcrab.lua#L49-L69)
- **`hermithouse_laundry` 不是注册名**：逐字核对工厂返回，实际注册名只有 `hermithouse_laundry_socks`／`hermithouse_laundry_shorts`；`hermithouse_laundry` 只作为标签、检视名称覆盖键与 prefablist 清单条目存在。[注册](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L58-L59)、[标签](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L28-L29)
- **洗衣 FX 无声**：风铃 FX 的风声／摆放声由风铃本体在 `CloneAsFx` 注入皮肤 `soundpath`；洗衣件的 `CloneAsFx` 不注入，`dowind` 也无人调用——挂在屋上的洗衣物是静帧+摆动动画，没有音效层。复用该 FX 时别预期声音。[克隆差异](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L12-L17)
- **洗衣按房级分三段**：一、二级房没有任何洗衣（postinit 不调用 `AddFakeLaundry`）；三、四级房只有第 4 槽符号位的**假灯笼裤** FX（`hermithouse_laundry_shorts` 的 bank/build，不可取、不是本页两件注册物）；五级房（`hermithouse2`）才有真品——槽 1 长筒袜＋槽 4 灯笼裤，可取。"房上有洗衣"只在 3~5 级成立，"有袜子"只在五级成立，"能取下"也只在五级成立——别把假 FX 的图案当成本页物品的登场范围。四级房升五级时旧假 FX 不迁移（换房 `ReplacePrefab`，旧实体销毁，新房另填真品）。[一二级无洗衣](../../../raw/current/scripts/prefabs/hermithouse.lua#L193-L201)、[三四级假灯笼裤](../../../raw/current/scripts/prefabs/hermithouse.lua#L207)、[五级真品](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L512)

## 验证记录

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `hermithouse_laundry.lua` 全文、`hermithouse.lua` 的工厂注册/装饰槽挂接/各级 postinit（一、二级无洗衣，三、四级 `AddFakeLaundry` 短裤槽 4）/升级填充/假装饰定义段、`containers.lua` 的 hermithouse2 参数与 itemtestfn、`pearldecorationscore.lua` 计分排除块、`hermitcrab.lua` 任务表、`prefablist.lua` 条目、po 名称键与描述文案；"无其他生成点"按全库 grep（`laundry`、`SpawnPrefab("hermithouse_laundry`）核过。未覆盖：`hermithouse_ornament_fx` 内部注册（归风铃页）、容器 UI、皮肤系统对洗衣件的影响（无皮肤）。
- 游戏运行：未运行。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
