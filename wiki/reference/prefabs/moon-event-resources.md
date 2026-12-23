---
title: "充能玻璃石与裂隙晶体"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月亮风暴的雷击会生成充能玻璃石，击中已有中心时则弹出注能月亮碎片。月亮裂隙布置大型裂隙晶体，可开采纯粹辉煌。"
aliases: ["moonstorm_glass", "moonstorm_glass_nub", "lunarrift_crystal_big", "lunarrift_crystal_small", "充能玻璃石", "裂隙晶体", "月亮风暴挖玻璃石", "裂隙晶体怎么挖"]
tags: [prefab, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonstorm_glass.lua", "prefabs/moonstorm_lightning.lua", "prefabs/lunarrift_crystals.lua", "prefabs/lunarrift_portal.lua", "components/lootdropper.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 充能玻璃石与裂隙晶体

## 快速判断

- 要取注能月亮碎片，可在充能玻璃石爆裂前开采。要取纯粹辉煌，可挖月亮裂隙布置的大型晶体。[玻璃石采尽](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L63-L81) [晶体布置](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L144-L166) [大晶体产物](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L212-L225)

## 充能玻璃石

`moonstorm_glass` 的简中名为「充能玻璃石」。月亮风暴的雷击在零延时任务里找半径 4 内带 `moonstorm_glass` 标签的玻璃石中心。找到时从首个中心弹出一件 `moonglass_charged`，找不到才在落雷点生成本体并播放生成动画。[注册](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L263-L264) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348485-L348487) [雷击判定](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L58-L73) [零延时](../../../raw/current/scripts/prefabs/moonstorm_lightning.lua#L105-L113)

- 本体默认需 6 点 `MINE` 工作。采尽必出两件[[reference/prefabs/moonglass-materials|注能月亮碎片]]，第三件的基础概率为 25%，随后移除本体。最后作业者仍有效时，额外一件按其幸运值结算。[工作量](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L143-L154) [默认值](../../../raw/current/scripts/tuning.lua#L856) [掉落表](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L16-L21) [采尽](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L63-L81) [几率结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)
- 构造时启动 20 秒倒计时。计时结束开始裂开动画，动画结束才以「玻璃石」改名、播放[[reference/prefabs/moonstorm_glass_fx|破裂特效]]并移除。结算半径为 4，向仍有效、未在 limbo、具有战斗组件且未被生命组件判为死亡的其他对象发送一次基准伤害 30 的攻击。该回调不发放采尽掉落。[倒计时](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L94-L98) [初始计时](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L158-L162) [爆裂结算](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L23-L60) [爆裂时的名称](../../../raw/current/scripts/languages/chinese_s.po#L348490-L348492)

## 玻璃石中心

`moonstorm_glass_nub` 是本体在同一点生成的中心。它覆写显示名键，实显同为「充能玻璃石」，并提供雷击用于识别已有玻璃石的标签。开采中心时把工作传给本体，外观随本体的剩余工作量改变。中心独立不入档，本体移除时同步移除中心。[注册](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L263-L264) [同点生成及清理](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L188-L201) [标签与名称键](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L235-L246) [显示取名](../../../raw/current/scripts/entityscript.lua#L687-L692) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348485-L348487) [转交工作](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L216-L220) [外观同步](../../../raw/current/scripts/prefabs/moonstorm_glass.lua#L63-L81)

## 大型裂隙晶体

`lunarrift_crystal_big` 的简中名为「裂隙晶体」。月亮裂隙按阶段安排周围的晶体位置，在可行走落点周围 2.5 范围检查晶体以免重叠，再调用大型晶体并延迟显现。[注册](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L267-L268) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347650-L347652) [落点与阶段](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L120-L166)

- 等待显现的晶体处在场景外。半径 1 内有角色或建筑阻挡时，间隔 1 秒再试，连续第 31 次检查仍受阻时移除。查询排除飞行、幽灵、玩家幽灵、limbo、特效和装饰标签。若已因受阻写入尝试计数，读档恢复计数，且显现计时尚存时重新隐藏晶体。[阻挡与重试](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L19-L54) [计时回调](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L69-L75) [存读档](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L104-L121)
- 大型晶体有 20 点 `MINE` 工作量，受击后仍有剩余量且降至 10 或更少时改播半损外观。挖尽固定给一件[[reference/prefabs/purebrilliance|纯粹辉煌]]，额外一件的基础概率为 75%。裂隙为追踪到的晶体安排退场清理，清理触发时若晶体仍隐藏便直接移除，已现身则先清掉掉落表再摧毁。[矿量基准](../../../raw/current/scripts/tuning.lua#L7651) [外观与产物](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L195-L227) [退场调度](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L426-L430) [清理](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L58-L75)

## 小型裂隙晶体

`lunarrift_crystal_small` 也显示「裂隙晶体」。这是独立的 10 点 `MINE` 工厂，产物只有一项基础 75% 概率的纯粹辉煌。裂隙的依赖表列出它，但该裂隙的晶体布置调用只请求大型注册，大晶体半损也只切换自身动画。[注册](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L267-L268) [译名](../../../raw/current/scripts/languages/chinese_s.po#L347655-L347657) [小晶体工厂与掉落](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L234-L262) [裂隙依赖](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L17-L21) [实际布置](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L144-L166) [半损外观](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L211-L213)

两种晶体都在剩余工作大于该击工作量（至少按 1 比较）、工具不具备强力作业能力且作业者没有 `toughworker` 或 `explosive` 标签时，才检查反弹。按作业者保存带随机偏移的时间值，首次仅记当前时刻减去 2 秒和一个随机值，本次仍计全量。后续与该记录相差严格大于 3 秒时才反弹，仅计本次工作量的 0.1 倍，再改记当前时刻减去一个随机值。相差严格大于 10 秒的记录会先清除，回到首次判定。显现表现见[[reference/prefabs/lunarrift_crystal_spawn_fx|裂隙晶体特效]]。[反弹条件与结算](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L78-L101) [可工作组件注册](../../../raw/current/scripts/prefabs/lunarrift_crystals.lua#L165-L173)

## 验证记录

- 已按 Steam build 26474873 核对四个注册的显示名，以及落雷、采掘、爆裂、晶体布置与退场计时。
- 月亮风暴启动条件与地皮还原的主动清理路径未作完整核验。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
