---
title: "熔岩坑与喷发火光（rock_light、lavalight）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "熔岩坑工厂提供随采矿进度变化的岩体和定时喷发，生成带独立光源、热源和熄灭清理的火光。洞穴依赖表收录熔岩坑，地图与场景 Lua 以注册名检索无放置命中。"
aliases: ["rock_light", "lavalight", "熔岩坑", "熔岩坑喷发火光", "熔岩坑采矿", "喷发热源"]
tags: [prefab, fx, aura]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rock_light.lua", "prefabs/lavalight.lua", "prefabs/cave.lua", "prefabs/nightmarelight.lua", "prefablist.lua", "scrapbook_prefabs.lua", "screens/redux/scrapbookdata.lua", "components/workable.lua", "components/fueled.lua", "components/burnable.lua", "components/sanityaura.lua", "components/sanity.lua", "components/firefx.lua", "components/heater.lua", "components/temperature.lua", "actions.lua", "util.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熔岩坑与喷发火光（rock_light、lavalight）

## 快速判断

- `rock_light` 的简中名是「熔岩坑」。已实例化的主模拟岩体根据剩余采掘工作量切换岩石外观和燃料档位。定时检查达到喷发门槛时生成 `lavalight` 和爆炸表现。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L351550-L351552) · [采掘与喷发](../../../raw/current/scripts/prefabs/rock_light.lua#L13-L55) · [喷发调用](../../../raw/current/scripts/prefabs/rock_light.lua#L80-L102)
- `lavalight` 是喷发时另生成的火光与热源，主模拟创建后约 3 秒开始播放退场动画。退出期间实体仍有效时，热函数仍返回 100，灯仍以半径 4 为基准闪烁。池边地貌与火伤见 [[reference/prefabs/lava-pond-hazards|岩浆池与岩浆池岩石]]，同动画库的相位灯见 [[reference/prefabs/nightmare-landmarks#梦魇灯座|梦魇灯座]]。[热与灯档位](../../../raw/current/scripts/prefabs/lavalight.lua#L12-L22) · [熄灭与移除](../../../raw/current/scripts/prefabs/lavalight.lua#L25-L31) · [初始档与计时](../../../raw/current/scripts/prefabs/lavalight.lua#L62-L69) · [组件熄灭](../../../raw/current/scripts/components/firefx.lua#L139-L155) · [灯光更新](../../../raw/current/scripts/components/firefx.lua#L51-L57)

## 注册与构造

| 注册 | 工厂与端分界 | 变体及名称 |
|---|---|---|
| `rock_light` | `fn` 建联网静态岩体，`rock_light` bank/build 播 `full`，设置障碍物理；主模拟添加 `sanityaura`、`burnable`、`workable`、`fueled` 与 `inspectable`。 | 可采掘世界实体。可检视状态从燃料第 0／1／2 档返回 `OUT`／`LOW`／`NORMAL`，与 `inst.state` 的岩体动画档分开。[工厂与注册](../../../raw/current/scripts/prefabs/rock_light.lua#L143-L226) |
| `lavalight` | `fn` 建联网动画／声音，使用 `fire_large_character`，纵向缩放 4，公共构造带 `NOCLICK` 与 `HASHEATER`；主模拟装 `firefx` 与 `heater`。 | 喷发火光是效果描述，简中表无 `STRINGS.NAMES.LAVALIGHT`，工厂无检视组件。[工厂与注册](../../../raw/current/scripts/prefabs/lavalight.lua#L33-L74) · [简中译文表](../../../raw/current/scripts/languages/chinese_s.po) |

## 采矿、燃料与定时喷发

- 岩体初始 6 工作量，动作是 `MINE`。命中及耗尽的两个回调均播放敲石声并调用 `SetWorkLevel`，岩体分档采用 6、4、2；回调可由燃料档变化反向调整工作量和外观。燃料上限 30、初始 0、两段且不接受添料。由满态落到 `workleft <= 4` 时切中态并开始消耗；燃料归零会熄火并安排 2 秒后重置工作量至 6。完成回调本身只调用 `SetWorkLevel(0)`，不移除岩体也没有战利品结算。[工作量分支](../../../raw/current/scripts/prefabs/rock_light.lua#L13-L62) · [燃料档回调](../../../raw/current/scripts/prefabs/rock_light.lua#L108-L141) · [采矿及燃料接线](../../../raw/current/scripts/prefabs/rock_light.lua#L193-L214) · [命中与完工调用次序](../../../raw/current/scripts/components/workable.lua#L130-L166)
- 构造安排约 60–180 秒后检查。检查时剩余工作量低于 6，就以同一随机分布重排任务。达到门槛时设置 `exploding`，在岩体世界坐标上方 2 单位生成 `lavalight` 和 `explode_small`，播 `low`、调用镜头摇晃，再安排 5 秒后清 `exploding` 并恢复工作量。岩体分档回调在 `exploding` 时提早返回。此成功分支和 `SealUp` 本身没有再安排下一次喷发。[初始任务](../../../raw/current/scripts/prefabs/rock_light.lua#L218-L226) · [随机公式](../../../raw/current/scripts/util.lua#L547-L549) · [成功及重试](../../../raw/current/scripts/prefabs/rock_light.lua#L75-L102) · [动画档门禁](../../../raw/current/scripts/prefabs/rock_light.lua#L17-L27)

## 关联机制导航

| 类型／对象 | 用途及实际消费 | 证据 |
|---|---|---|
| 组件 [[reference/components/workable|workable]]、[[reference/components/fueled|fueled]]、[[reference/components/inspectable|inspectable]] | 主模拟的采矿、燃料段与检视状态。`MINE` 走工具工作入口，检视状态读取 `GetCurrentSection()`。 | [动作入口](../../../raw/current/scripts/actions.lua#L1768-L1779) · [组件接线和检视状态](../../../raw/current/scripts/prefabs/rock_light.lua#L143-L150) · [工作与燃料配置](../../../raw/current/scripts/prefabs/rock_light.lua#L193-L214) |
| 组件 [[reference/components/burnable|burnable]]、[[reference/components/sanityaura|sanityaura]] | 主模拟登记 `character_fire` 烧火特效，段变化更新已有火焰的档位，其段回调里的 `Ignite` 处于注释。熄灭事件清燃料。理智组件将 `CalcSanityAura` 用于计算；正光环要求已有燃烧特效的最大光半径大于 0，且距离平方小于半径的一半。 | [理智公式](../../../raw/current/scripts/prefabs/rock_light.lua#L58-L73) · [档位与清空](../../../raw/current/scripts/prefabs/rock_light.lua#L115-L141) · [火焰登记](../../../raw/current/scripts/prefabs/rock_light.lua#L183-L191) · [火焰更新](../../../raw/current/scripts/components/burnable.lua#L176-L198) · [理智组件读取](../../../raw/current/scripts/components/sanityaura.lua#L26) · [玩家消费](../../../raw/current/scripts/components/sanity.lua#L567-L572) · [[reference/prefabs/fire#注册与构造|火焰表现]] |
| 组件 [[reference/components/firefx|firefx]]、[[reference/components/heater|heater]] | `lavalight` 主模拟初始化为完整的第 3 档。三档基准光半径 2／3／4，热函数按档给 50／65／100，未匹配档位回 40。`firefx` 生成并父挂独立灯 `firefx_light`，组件每次更新时在基准半径上叠加闪烁。周边温度组件扫描 `HASHEATER` 后读取热值。 | [档位和挂载](../../../raw/current/scripts/prefabs/lavalight.lua#L12-L22) · [初始档](../../../raw/current/scripts/prefabs/lavalight.lua#L62-L69) · [独立光源](../../../raw/current/scripts/components/firefx.lua#L18-L31) · [基准半径](../../../raw/current/scripts/components/firefx.lua#L65-L85) · [档位写灯](../../../raw/current/scripts/components/firefx.lua#L88-L115) · [闪烁更新](../../../raw/current/scripts/components/firefx.lua#L51-L57) · [热函数](../../../raw/current/scripts/components/heater.lua#L54-L57) · [温度消费](../../../raw/current/scripts/components/temperature.lua#L427-L449) |
| 表现实体 [[reference/prefabs/explode_small#注册与构造|explode_small]]、`lavalight` | 喷发分支把两个实体放到同一位置。火光约 3 秒后调用 `firefx:Extinguish()`，结束循环声并播放 `post_large`。此时保留第 3 档、光源与 `heater`。宿主在 `animover` 时移除，也按当前动画长度安排备用移除。组件随宿主清理时移除独立灯。 | [实际生成](../../../raw/current/scripts/prefabs/rock_light.lua#L86-L102) · [熄灭任务](../../../raw/current/scripts/prefabs/lavalight.lua#L25-L31) · [任务启动](../../../raw/current/scripts/prefabs/lavalight.lua#L62-L69) · [退出动画](../../../raw/current/scripts/components/firefx.lua#L139-L155) · [灯清理](../../../raw/current/scripts/components/firefx.lua#L27-L31) |

## 常见陷阱与限制

- `PREFABFILES` 收录两个工厂，`cave.lua` 也列出 `rock_light` 依赖。Steam build 26797476 的 `scripts/map/` 和 `scripts/scenarios/` 下，按完整词 `rock_light` 检索 Lua 得 0 命中，范围含关卡、任务、房间、布局与旧档补建脚本。全 `scripts/` 的其余 Lua 命中是熔岩坑自身工厂、图鉴注释，以及梦魇灯座和图鉴使用的动画 bank／build。由这些引用能确认工厂加载与资源复用。可定位的 `SpawnPrefab` 调用是岩体生成 `lavalight`。检索覆盖字面注册名，运行期拼名、引擎侧生成及模组入口超出范围。[洞穴依赖](../../../raw/current/scripts/prefabs/cave.lua#L36) · [文件清单](../../../raw/current/scripts/prefablist.lua#L669) · [岩体文件项](../../../raw/current/scripts/prefablist.lua#L1065) · [梦魇灯座资源](../../../raw/current/scripts/prefabs/nightmarelight.lua#L234-L235) · [图鉴记录](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1020) · [图鉴注释](../../../raw/current/scripts/scrapbook_prefabs.lua#L1439) · [火光调用](../../../raw/current/scripts/prefabs/rock_light.lua#L97)
- 镜头调用直接访问 `TheCamera`，且先于 5 秒封口任务。专用服务器上的可用性及该调用失败时的表现待运行验证。[调用与顺序](../../../raw/current/scripts/prefabs/rock_light.lua#L75-L102)

## 验证记录

- 源码审阅 2026-11-28，Steam build 26797476。核对两工厂、精确简中键、放置入口检索边界、矿态与燃料回调、喷发门槛，以及退场期间的光热读取与移除清理。未实测专用服务器、游戏内动画与光热观感、读档复现。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
