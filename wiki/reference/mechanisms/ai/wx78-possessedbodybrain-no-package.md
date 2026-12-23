---
title: 附身底盘简化行为树的挂载边界
created: 2026-12-12
updated: 2026-12-20
type: mechanism
size_class: simple
summary: 区分只站定的 wx78_possessedbodybrain_no_package 与附身底盘实际安装的常规行为树。
aliases: [wx78_possessedbodybrain_no_package, 附身底盘不动, 附身底盘行为树]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [brains/wx78_possessedbodybrain_no_package.lua, brains/wx78_possessedbodybrain.lua, prefabs/wx78_possessedbody.lua, behaviours/standstill.lua, components/locomotor.lua, behaviourtree.lua, entityscript.lua, brain.lua, modutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 附身底盘简化行为树的挂载边界

## 快速判断

- **实际入口**。[[reference/prefabs/runtime-wx-bodies|附身底盘]]在主模拟安装 `SGwx78_possessedbody` 和 `wx78_possessedbodybrain`。按 `wx78_possessedbodybrain_no_package` 完整模块名及 `brains/` 拼接入口检索本版 scripts 的 Lua，未见原版指定简化模块。模组按名加载类也不能证明已安装。[加载](../../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L19) · [主模拟](../../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L567-L573) · [安装](../../../../raw/current/scripts/prefabs/wx78_possessedbody.lua#L634-L635) · [动态入口](../../../../raw/current/scripts/modutil.lua#L627-L634)
- **排查边界**。先看 `SetBrain` 保存的构造函数与启停条件。两份模块都返回名为 `Wx78_PossessedBodyBrain` 的局部类，不能只看类名。[实例门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218) · [常规返回](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L816-L824) · [简化类](../../../../raw/current/scripts/brains/wx78_possessedbodybrain_no_package.lua#L12-L30)

## 关键流程

### wx78_possessedbodybrain_no_package

简化模块加载了多种行为，但 `OnStart` 只把不带开始、维持回调的 `StandStill` 放入根优先级节点，重评周期参数 0.5 秒，`OnStop` 为空。[加载与树](../../../../raw/current/scripts/brains/wx78_possessedbodybrain_no_package.lua#L1-L30)

若安装在具备移动组件的宿主上，站定节点从 `READY` 进入 `RUNNING` 时先调用 `Stop`，随即还会执行运行分支。之后每次运行都再停步并请求休眠 0.5 秒，缺少维持回调时不会主动失败。移动组件会清目的地和移动意图。[站定](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L28) · [停步](../../../../raw/current/scripts/components/locomotor.lua#L1211-L1233) · [续访](../../../../raw/current/scripts/behaviourtree.lua#L626-L632)

### 常规树何时也会站定

实际树重评周期参数 0.1 秒，外层要求没有 `jumping` 或处于 `prespin`、`spinning` 之一。进入后有交互、救援、战斗、升级、[[reference/mechanisms/ai/movement-nodes#runtodist|定距移动]]和协作等分支。末段还会等目标条件、尝试跟随、表情、进食、修理、面向领队，最后才是 `StandStill`。观察到停步不足以判断换了树。[根门禁](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L716-L735) · [战斗至协作](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L757-L785) · [末段](../../../../raw/current/scripts/brains/wx78_possessedbodybrain.lua#L803-L819)

## 验证记录

- 已核对简化树、站定节点和常规树的安装及回退顺序。
- 未展开常规树所有协作动作，未覆盖外部模组安装。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
