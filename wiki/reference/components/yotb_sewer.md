---
title: "yotb_sewer"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "牛年缝纫机组件：按容器内服装配方缝制新服装，拒绝配方会退料。有效配方的未完成任务可随存档续缝；提供 StopSewing 火中投放已定产物的接口（reason 为 fire），但原版缝纫机设施未接线——宿主烧毁不取消缝制任务，正常配方任务到点仍抛出产物（随后写已被移除的容器报错）、拒绝任务在 DropEverything 访问缺失容器报错。"
aliases: ["缝纫机", "yotb_sewer", "服装缝制", "缝纫配方"]
tags: [component]
dst_build: "steam-buildid:27519578"
sources: ["components/yotb_sewer.lua", "components/container.lua", "prefabs/yotb_sewingmachine.lua", "actions.lua", "yotb_sewing.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# yotb_sewer

## 快速判断

- 职责与适用：挂在带 `container` 的缝纫机实体上：容器装满且关闭时打 `readytosew` 标签，执行 YOTB_SEW 动作后按 `yotb_sewing.lua` 配方结算产物（[监听](../../../raw/current/scripts/components/yotb_sewer.lua#L26-L30)、[配方](../../../raw/current/scripts/yotb_sewing.lua#L51-L63)）。
- 优先使用：动作层用 `CanSew`/`IsSewing`/`StartSewing`（[动作](../../../raw/current/scripts/actions.lua#L5588-L5604)）；宿主 prefab 只需注册四个表现回调（[注册](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L179-L183)）。
- 重要副作用：有效配方开缝时用 `DestroyContents()` 消耗原料，拒绝流程保留原料等任务退回。两条路径开缝时都关闭容器并暂时禁止打开。正常缝完时产物带随机速度弹出。[启动两分支](../../../raw/current/scripts/components/yotb_sewer.lua#L90-L122)、[产物](../../../raw/current/scripts/components/yotb_sewer.lua#L38-L58)、[拒绝](../../../raw/current/scripts/components/yotb_sewer.lua#L60-L72)
- 修改边界：配方无效时进入 `TUNING.REJECTION_SEWING_TIME` 拒绝流程并把原料全部丢出（[拒绝](../../../raw/current/scripts/components/yotb_sewer.lua#L116-L117)、[doreject](../../../raw/current/scripts/components/yotb_sewer.lua#L60-L72)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `CanSew()` | → `bool` | 容器存在且已满（[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L86-L88)）。 |
| `IsSewing()` / `IsDone()` / `GetTimeToSew()` | → `bool`/`number` | 基于 targettime 与 done 字段（[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L74-L84)）。 |
| `StartSewing(doer)` | → `nil` | 记录 ingredient_prefabs，配方有效则定时出产物，否则定时拒绝；期间容器不可开（[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L90-L124)）。 |
| `StopSewing(reason)` | reason: "fire" 等 | 取消任务；reason=="fire" 时把产物原样投放（[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L130-L147)）。 |
| `onstartsewing` / `oncontinuesewing` / `oncontinuedone` / `ondonesewing` | fn(inst) 字段 | 宿主表现回调，分别在开始/续缝/续完成/完成时调用（[消费](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L180-L183)）。 |
| `OnSave()` / `OnLoad(data)` / `LongUpdate(dt)` | 组件存档钩子 | 存产物/剩余时间/原料表；LongUpdate 推进或直接结算（[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L149-L237)）。 |

## 典型接入

### 给自定义容器接入缝纫

- 前提与选择：以下是 Prefab 构造片段。公共构造在 `SetPristine` 前加 `sewingmachine` 标签，进入主模拟后先装配 `container`、widget 与原料筛选，并准备片段所用的两个表现回调。需要和原版一样提供容器按钮时，也要在 widget 里接入 `YOTB_SEW`。[原版构造](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L157-L183)
- 生效与撤销：`itemget`/`onclose` 与 `itemlose`/`onopen` 自动维护 `readytosew` 标签（[标签维护](../../../raw/current/scripts/components/yotb_sewer.lua#L3-L13)）；完成后 `canbeopened` 恢复 true。
- 原版依据：缝纫机唯一挂载点并注册回调（[挂载](../../../raw/current/scripts/prefabs/yotb_sewingmachine.lua#L179-L183)）；产物以物理速度向上弹出（[dosew](../../../raw/current/scripts/components/yotb_sewer.lua#L46-L52)）。

```lua
inst:AddComponent("yotb_sewer")
inst.components.yotb_sewer.onstartsewing = OnStartSewing
inst.components.yotb_sewer.ondonesewing = OnDoneSewing
-- 主模拟构造片段。动作由场景候选或容器按钮发起。
```

- 调整与验证：缝制时长来自配方的 `time`（缺省 1 秒，[配方](../../../raw/current/scripts/yotb_sewing.lua#L62)）；动作入口要求目标带 `sewingmachine` 标签（[动作](../../../raw/current/scripts/actions.lua#L5589)）。

## 常见陷阱与限制

- `StartSewing` 前提是 `targettime == nil`：缝纫中重复触发动作会被 `IsSewing` 短路（[动作](../../../raw/current/scripts/actions.lua#L5590-L5593)），但直接调用组件会跳过该守卫的前提判断（组件内只查 targettime，[实现](../../../raw/current/scripts/components/yotb_sewer.lua#L91)）。
- 存读档按 `data.product` 分流。保存了产物且仍处于缝制时，组件可按剩余时间重排任务并锁住容器。普通拒绝流程的产物为空，读档跳过整个恢复分支，包括 `canbeopened=false`。在未烧毁的缝纫机上，尚未退回的原料随容器存读，容器恢复为初始可打开状态。[组件存读](../../../raw/current/scripts/components/yotb_sewer.lua#L149-L198)、[容器初始状态](../../../raw/current/scripts/components/container.lua#L28-L31)、[原料存读](../../../raw/current/scripts/components/container.lua#L979-L1005)

## 验证记录

- 源码审阅：2026-10-28，steam-buildid:26230496，覆盖组件全文与 yotb_sewingmachine 挂载、actions YOTB_SEW、yotb_sewing 配方结算；未运行游戏。
- 结构检查：validate_page.py、validate_source_links.py 与 Lua 语法探针通过。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
