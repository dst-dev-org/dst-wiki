---
title: "舔盐块与美味舔盐块"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "普通舔盐块有 240 点，耐久更高的美味舔盐块有 480 点。动物靠近后进入舔盐计时，计时结束才扣耐久。耗尽后本体留置，美味舔盐块可用盐晶恢复吸引。"
aliases: ["saltlick", "舔盐块", "saltlick_improved", "美味舔盐块", "盐舔块", "舔盐块驯化", "舔盐块用多久", "美味舔盐块修复", "saltlick_placer", "saltlick_improved_placer"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/saltlick.lua", "prefabs/saltrock.lua", "prefabs/beefalo.lua", "prefabs/koalefant.lua", "prefabs/lightninggoat.lua", "prefabs/deer.lua", "prefabs/grassgator.lua", "components/saltlicker.lua", "components/finiteuses.lua", "components/repairable.lua", "components/builder.lua", "standardcomponents.lua", "entityscript.lua", "recipes.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "prefabutil.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 舔盐块与美味舔盐块

## 快速判断

- 皮弗娄牛、考拉象、伏特羊、无眼鹿和草鳄鱼各按自己的扣费值使用舔盐块。组件在范围内登记目标，60 秒计时结束才向仍有效的目标扣耐久。[查找与扣费](../../../raw/current/scripts/components/saltlicker.lua#L7-L30) [到点](../../../raw/current/scripts/components/saltlicker.lua#L50-L68) [数值](../../../raw/current/scripts/tuning.lua#L3275-L3283)
- 两款耗尽都会撤 `saltlick` 标签并保留本体。美味款用盐晶修复可重新挂标签，普通款另可烧坏。[耗尽](../../../raw/current/scripts/prefabs/saltlick.lua#L63-L69) [复用](../../../raw/current/scripts/prefabs/saltlick.lua#L119-L126) [普通款](../../../raw/current/scripts/prefabs/saltlick.lua#L189-L206)

## 注册与构造

| 设施 | 配方与耐久 |
|---|---|
| `saltlick`，舔盐块 | 科学 2，木板 2、硝石 4。上限 240 点，普通款可燃，烧毁后归零并撤舔盐标签。[注册](../../../raw/current/scripts/prefabs/saltlick.lua#L227) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351715-L351717) [配方](../../../raw/current/scripts/recipes.lua#L584) [上限](../../../raw/current/scripts/tuning.lua#L3278) [烧毁](../../../raw/current/scripts/prefabs/saltlick.lua#L99-L114) |
| `saltlick_improved`，美味舔盐块 | 科学 2，木板 2、盐晶 6。上限 480 点，挂盐材修复组件。[注册](../../../raw/current/scripts/prefabs/saltlick.lua#L228) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351720-L351722) [配方](../../../raw/current/scripts/recipes.lua#L585) [配置](../../../raw/current/scripts/prefabs/saltlick.lua#L209-L224) [上限](../../../raw/current/scripts/tuning.lua#L8301) |

两种配方指定 `saltlick_placer` 和 `saltlick_improved_placer`，本地控制器按配方生成预览。两者沿用 `salt_lick` bank 和 `idle1` 动画，美味款改用 `salt_lick_improved_build`。两预览均无独立显示名键。[科技](../../../raw/current/scripts/constants.lua#L1246) [配方](../../../raw/current/scripts/recipes.lua#L584-L585) [预览](../../../raw/current/scripts/prefabs/saltlick.lua#L230-L231) [非联网工厂](../../../raw/current/scripts/prefabutil.lua#L1-L31) [控制器入口](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568)

确认放置后，主模拟生成配方产物。设施的 `OnBuiltFn` 向 20 范围内带 `saltlicker` 且未进 limbo 的对象发 `saltlick_placed`。[实际产物](../../../raw/current/scripts/components/builder.lua#L723-L727) [建造回调入口](../../../raw/current/scripts/components/builder.lua#L833) [回调接线](../../../raw/current/scripts/prefabs/saltlick.lua#L160-L163) [回调分派](../../../raw/current/scripts/entityscript.lua#L1726-L1736) [通知](../../../raw/current/scripts/prefabs/saltlick.lua#L16-L30) [完工回调](../../../raw/current/scripts/prefabs/saltlick.lua#L54-L61)

## 动物怎么用

- **登记。** `saltlicker` 扫描 20 范围内带 `saltlick` 的对象，过滤 `INLIMBO`、`fire`、`burnt`。获得目标后立刻置舔盐状态，排默认 60 秒计时。监听放置事件的动物还可按该事件立即登记。启用寻盐轮询后每 7.5 秒找一次，首次带随机偏移。[筛选与通知](../../../raw/current/scripts/components/saltlicker.lua#L7-L30) [周期](../../../raw/current/scripts/components/saltlicker.lua#L40-L48) [单位和配置](../../../raw/current/scripts/tuning.lua#L19-L20) [常量](../../../raw/current/scripts/tuning.lua#L3275-L3283)
- **到期扣点。** 计时结束只检查原引用是否仍有效且有 `finiteuses`，通过便扣该次点数。每次皮弗娄牛扣 2，考拉象或草鳄鱼扣 4，伏特羊或无眼鹿扣 1。随后清旧引用，清醒且未冻结、未离场才可重新找。动物进入睡眠、冻结或 limbo 会取消当前舔盐计时和寻盐，保留现有 `salted` 状态。恢复时若附近没有合格盐块，只重开寻盐。皮弗娄牛依当前 `salted` 或睡眠状态决定是否暂停驯化值衰减。[扣费与重查](../../../raw/current/scripts/components/saltlicker.lua#L50-L68) [暂停与恢复](../../../raw/current/scripts/components/saltlicker.lua#L89-L104) [事件接线](../../../raw/current/scripts/components/saltlicker.lua#L110-L123) [状态变更通知](../../../raw/current/scripts/components/saltlicker.lua#L149-L153) [各扣点定义](../../../raw/current/scripts/tuning.lua#L3279-L3283) [皮弗娄牛](../../../raw/current/scripts/prefabs/beefalo.lua#L1231-L1233) [考拉象](../../../raw/current/scripts/prefabs/koalefant.lua#L132-L133) [草鳄鱼](../../../raw/current/scripts/prefabs/grassgator.lua#L212-L213) [伏特羊](../../../raw/current/scripts/prefabs/lightninggoat.lua#L275-L276) [无眼鹿](../../../raw/current/scripts/prefabs/deer.lua#L588-L589) [驯化衰减](../../../raw/current/scripts/prefabs/beefalo.lua#L922-L924)
- **估算寿命。** 一头皮弗娄牛全程每 60 秒扣 2 点时，普通款可完成 120 次扣费（15 世界日），美味款可完成 240 次（30 世界日）。实际持续时间随使用动物的种类、数量和休眠中断变化。[时间单位](../../../raw/current/scripts/tuning.lua#L19-L20) [普通容量与用量](../../../raw/current/scripts/tuning.lua#L3277-L3283) [美味容量](../../../raw/current/scripts/tuning.lua#L8301) [动作门禁](../../../raw/current/scripts/components/saltlicker.lua#L50-L68)

## 耗尽、修复与拆除

- **耗尽。** 正数耐久降到 0 后，处理耗尽动画并撤舔盐标签。两款均以耐久比例更新判档，读档时恢复有限次数。普通块烧尽亦撤标签并设为 0，保存时若正在烧或已烧则按烧焦还原。[外观与耗尽](../../../raw/current/scripts/prefabs/saltlick.lua#L32-L52) [撤标签](../../../raw/current/scripts/prefabs/saltlick.lua#L63-L69) [次数读写](../../../raw/current/scripts/components/finiteuses.lua#L48-L79) [普通款火态](../../../raw/current/scripts/prefabs/saltlick.lua#L99-L115) [烧尽事件](../../../raw/current/scripts/standardcomponents.lua#L52-L58)
- **修复与锤拆。** 美味款未满时使用 [[reference/prefabs/saltrock#配方缓存与修复口径|盐晶]]，原版每枚 +80 点并夹到 480。修复回调恢复 `saltlick` 标签和外观。两款共用 3 点锤击工作量，锤尽走掉落及移除，正在燃烧的普通款先灭火。[修复分支](../../../raw/current/scripts/prefabs/saltlick.lua#L216-L221) [修复回调](../../../raw/current/scripts/prefabs/saltlick.lua#L119-L126) [满点判断](../../../raw/current/scripts/components/repairable.lua#L135-L142) [修复上限](../../../raw/current/scripts/components/finiteuses.lua#L128-L130) [工作量](../../../raw/current/scripts/prefabs/saltlick.lua#L173-L177) [拆除](../../../raw/current/scripts/prefabs/saltlick.lua#L71-L83)

## 验证记录

- 源码核验两注册、配方、五类使用者、扣点与驯化、耗尽读档、普通烧坏和美味款修复。
- Steam build 26797476 复核两套预览的配方入口、预览外观、实际设施的完工通知及简中名称。原有关键 Lua 沿用。
- 未展开各动物的寻路表现、联机动画和全类修复协议。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
