---
title: "halloweenpotionmoon"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "万圣节月之药水的使用执行：对带 halloweenmoonmutable 的目标触发变异，回调宿主效果并无条件消耗药水。"
aliases: ["halloweenpotionmoon", "月之药水", "万圣节变形药水"]
tags: [component, item, actions]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["components/halloweenpotionmoon.lua", "prefabs/halloweenpotion_moon.lua", "actions.lua", "componentactions.lua", "components/halloweenmoonmutable.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# halloweenpotionmoon

## 快速判断

- 职责与适用：挂在月之药水物品上；HALLOWEENMOONMUTATE 动作执行时调 `Use(doer, target)`，对带 `halloweenmoonmutable` 组件的目标做变异，把结果交给 onusefn 回调。[Use](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L30)
- 优先使用：想让物品"对目标施放变异"就走现成动作路由——componentactions 的 USEITEM（持物品对目标使用）候选只要求目标没有 `DECOR` 标签，动作层再排除燃烧／冻结目标。[候选](../../../raw/current/scripts/componentactions.lua#L1349-L1352)
- 重要副作用：`Use` 结束时无条件消耗药水（stackable 取一件删除，否则整瓶 Remove），与目标是否真的发生变异无关。[消耗](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L25-L29)
- 修改边界：组件不做变异本身（在 halloweenmoonmutable），也不判断目标合法性（动作层已做）；变异结果与失败提示都在 onusefn。[变异侧](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L35)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `SetOnUseFn(fn)` | `fn(inst, doer, target, success, transformed_inst, container)` | 宿主效果回调；`transformed_inst` 是 `Mutate` 的返回值：普通替换为**新实体**（按旧目标坐标放置，原容器 `GiveItem`，无容器且默认 `push_attacked_on_new_inst=true` 时向其推零伤害 `attacked`），`conversionoverridefn` 路径为覆写函数的返回值——可为**修改后的原实例**（如树苗 `moonconversionoverridefn` 改 bank/build/prefab 后 `return inst, nil`）；目标死亡时 `Mutate` 提前返回 nil。`container` 为目标所在容器（可能为 nil）。[定义](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L7-L9) [回调实参](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L21-L23) [Mutate](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L82) [树苗覆写](../../../raw/current/scripts/prefabs/sapling.lua#L82-L91) |
| `Use(doer, target)` | `-> 无` | 目标有 halloweenmoonmutable 才调 `Mutate()` 并置 success；随后调 onusefn，最后无条件消耗自身。[实现](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L30) |

## 典型接入

### 月之药水的原版效果装配

- 前提与选择：prefab 在 mastersim 分支挂组件并设 onusefn；原版回调负责生成 `halloween_moonpuff` 特效，失败时向使用者推 `on_halloweenmoonpotion_failed`、向目标推零伤害 `attacked`。[装配](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L63-L64) [原版回调](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L13-L26)
- 生效与撤销：动作层（actions.lua）先拒绝无目标／燃烧／阴燃／冻结的目标，随后才调 Use；药水一旦进入 Use 必被消耗。[动作](../../../raw/current/scripts/actions.lua#L4609-L4619)

```lua
-- 服务端：仿 halloweenpotion_moon 的装配
inst:AddComponent("halloweenpotionmoon")
inst.components.halloweenpotionmoon:SetOnUseFn(function(inst, doer, target, success, transformed_inst, container)
    -- success=true 仅表示已调用 Mutate（返回 nil 也算），目标不可变异时才为 false
    -- transformed_inst：普通替换为新实体；覆写路径为修改后的原实例；无 prefab／死亡目标时为 nil
end)
```

- 调整与验证：目标侧需要 `halloweenmoonmutable` 组件（原版宿主包括鸟、蝴蝶、兔子、蔬菜、花等）；变异细节（转换表／覆写）在该组件配置。[变异侧](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L35)
- 烟落点顺序：原容器宿主 → `transformed_inst` → `target` → `doer`（[取点](../../../raw/current/scripts/prefabs/halloweenpotion_moon.lua#L16-L16)）。

- 调整与验证：目标侧需要 `halloweenmoonmutable` 组件（原版宿主包括鸟、蝴蝶、兔子、蔬菜、花等）；变异细节（转换表／覆写）在该组件配置。[变异侧](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L35)

## 常见陷阱与限制

- **以为无效使用不消耗：** 对没有 halloweenmoonmutable 的目标用 `Use` 也会走完 onusefn 并删药水；想省材料要在动作候选层拦截，而不是改 Use。[消耗](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L25-L29)
- **在 stackable 物品上直接 Remove：** Use 已处理整组药水只删一件（`stackable:Get():Remove()`），宿主回调里不要再删 inst，否则整组消失。[分支](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L25-L29)

## 验证记录

- 复核：2026-11-15，Steam buildid 26474873。随 B16 外部检视 R15 修订：`transformed_inst` 改三分口径（新实体／覆写返回的原实例／nil，halloweenmoonmutable.lua L28-L82、sapling.lua L82-L91）、示例注释补 success 语义与烟落点顺序（halloweenpotion_moon.lua L13-L26）；同事实扫描无「覆写归入 nil」旧口径残留。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取组件（32 行），核对 halloweenpotion_moon 装配与回调、HALLOWEENMOONMUTATE 动作与候选、halloweenmoonmutable:Mutate 的返回语义。未逐项审阅各可变异目标的转换表。
- 结构检查：2026-10-28 validate_page.py 通过；validate_source_links.py --strict 锚点通过（见批级记录）。
- 游戏运行：未运行；变异结果未实测。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/halloweenmoonmutable]]：月突变目标端：原地换实体与迁血量。
