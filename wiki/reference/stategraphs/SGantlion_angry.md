---
title: "蚁狮战斗状态图（SGantlion_angry）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "蚁狮战斗图按围墙冷却选招，围墙第 14 帧布点，沙刺第 3 帧按缓存位置布点。另查受击、吃石回血和退战请求。死亡第 42 帧仍可存档时提交战利品，符合留尸资格时可能因休眠提前切尸。"
aliases: ["SGantlion_angry", "蚁狮战斗状态图", "蚁狮围墙帧", "蚁狮沙刺落点", "蚁狮吃石回血", "蚁狮死亡掉落帧", "蚁狮休眠留尸"]
tags: [state-machine, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGantlion_angry.lua", "prefabs/antlion.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "stategraphs/commonstates.lua", "components/health.lua", "entityscript.lua", "componentutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蚁狮战斗状态图（SGantlion_angry）

## 快速判断

- [[reference/prefabs/antlion|蚁狮]]转战斗时由主模拟安装此图，图定义名为 `antlion_angry`。通用 `init` 给活体进 `idle`，尸体工厂复用该图，从 `init` 进 `corpse_idle`。 [战斗安装](../../../raw/current/scripts/prefabs/antlion.lua#L296-L314) · [尸体指定图](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1314-L1323) · [尸体安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) · [图定义](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L548-L554) · [初态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919)
- [[reference/mechanisms/ai/antlionbrain|行为树]]请求攻击、回血或退战。此图决定围墙／沙刺的施法与布点，生成物按各自出土时间线实施判伤。死亡第 42 帧仍可存档时提交战利品，初判符合留尸资格时才可能因休眠提前切尸。 [选招](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L19-L30) · [接收请求](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L122-L154) · [死亡提交](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L236-L263) · [休眠早切](../../../raw/current/scripts/components/health.lua#L561-L564)

## 关键流程

### 沙堡与沙刺

`doattack` 通常须不忙且未死，`ChooseAttack` 再检查当前目标仍在默认 15 单位施法范围内。`wall_cd` 存在则进 `summonspikes`，否则进 `summonwall`。`hit` 可先记录攻击请求，第 14 帧或动作结束再尝试，要求尚活且无待退战标记。 [攻击门禁](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L19-L30) · [事件入口](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L115-L138) · [硬直重查](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L192-L233) · [默认范围](../../../raw/current/scripts/tuning.lua#L3285-L3294)

| 状态 | 取点与提交 | 执行边界 |
|---|---|---|
| `summonwall` | 入态播放围墙动画，普通攻击冷却在该状态未启动。从入态起第 14 帧取蚁狮当前位置，在周围尝试 19 个落点，并启动默认 20 秒 `wall_cd`。 | 多数合格点另外延迟至多 0.5 秒生成沙堡。第 9 帧加防睡、防冻标签，第 56 帧进入公共允许睡眠的收尾窗口。 [布点](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L89-L111) · [提交与防护](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L410-L444) · [冷却配置](../../../raw/current/scripts/tuning.lua#L3285-L3294) |
| `summonspikes` | 入态缩短攻击间隔并调用 `StartAttack`，缓存有效目标及其地面位置。更新时目标距蚁狮小于 20 单位才刷新位置，失效或距离至少 30 单位会清目标引用并保留最后缓存。第 3 帧若有位置，冻结该位置并尝试布置 6～7 根。 | 第 6 帧加防睡、防冻。之后进 `summonspikes_pst`，该状态起第 10 帧检查睡眠和解除忙碌等限制。 [施法与缓存](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L327-L384) · [收势](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L387-L408) · [阈值](../../../raw/current/scripts/tuning.lua#L3285-L3294) |

两招均可能因通行及间距条件少于传入的布点数。沙刺先在目标缓存点由高到低尝试，余点往周围寻找。判伤在生成之后由各自实体执行，详见 [[reference/prefabs/antlion-terrain-hazards#沙堡与沙刺|沙堡与沙刺的出土和结算]]。 [间距、布点和生成](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L42-L111)

### 受击、吃石与退战

- `attacked` 清掉待吃标记，先尝试受击电击。活着、可打断且过硬直间隔才进 `hit`。`eatrocks` 对仍伤且活着的实体立即进 `eat`，忙时记入 `wantstoeat`。回 `idle` 时先查已积压的退战，再查吃石并重验仍伤。 [受击与请求](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L127-L154) · [空闲优先级](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L162-L179)
- `eat` 入态清待吃标记并灭火，带 `busy`／`caninterrupt`。第 38、59 帧各在仍活着时请求恢复 200 生命，并把攻击间隔各增加 0.4 秒至最多 4 秒。动画结束时，若重新收到吃石请求且仍伤则续吃，否则清标记回 `idle`。 [吃石](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L474-L516) · [配置](../../../raw/current/scripts/tuning.lua#L3285-L3295)
- `antlionstopfighting` 在不忙且未死时立即调宿主 `StopCombat`，其余情况只记待退战，之后返回 `idle` 时才消费。实体休眠回血和退战另走宿主任务。 [事件与排队消费](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L148-L175) · [实体休眠](../../../raw/current/scripts/prefabs/antlion.lua#L260-L282) · [[reference/stategraphs/SGantlion#贡品动作与排队|退战后恢复的上贡图]]

### 死亡动作与留尸

1. 生命归零时健康组件先判留尸并发死亡事件，再保存 `is_corpsing`。地表原版资格取决于秃鹫留尸规则，并受燃烧和尸体容量门禁限制。具体条件见 [[reference/prefabs/antlion#死亡清单与留尸|蚁狮的留尸资格]]。新死亡常规进入 `death`，加 `NOCLICK`。若是档案加载致死、图支持 `corpse` 且已有死亡掉落层级，通用处理直接进 `corpse`。 [健康死亡](../../../raw/current/scripts/components/health.lua#L584-L609) · [死亡状态入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [蚁狮死亡入态](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L236-L248)
2. `death` 起第 42 帧归零理智光环。仍可存档时先关闭存档，再调用 `DropDeathLoot`。若已标记留尸，这里生成并暂存清单，初判无留尸资格则调用 `DropLoot` 落地。死亡动画结束且 `is_corpsing` 成立才切 `corpse`，留在 `death` 的实例还有入态后 5 秒的侵蚀。 [本体时间线](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L250-L269) · [清单生成分流](../../../raw/current/scripts/entityscript.lua#L2172-L2206) · [动画结束门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)
3. 仅在死亡时的留尸判定成立、实体已休眠或随后休眠时，健康组件直接切 `corpse` 并立即发 `forcecorpsereplace`。发生在第 42 帧前且没有已有清单时，替换可取得 nil，后续尸体不会补算该常规清单。通常进 `corpse` 后第 1 帧也会尝试替换。两种替换入口都调用 `CanEntityBecomeCorpse` 复判，满足条件才生成 `antlioncorpse` 并交接旧清单。复判不通过时关闭持久化和碰撞，按通用状态侵蚀。 [立即切尸](../../../raw/current/scripts/components/health.lua#L561-L564) · [登记与监听](../../../raw/current/scripts/components/health.lua#L601-L609) · [两种替换入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585) · [复判与取清单](../../../raw/current/scripts/componentutil.lua#L1546-L1585) · [尸体只结算已有清单](../../../raw/current/scripts/prefabs/corpses.lua#L489-L495)

## 验证记录

- 源码审阅（2026-11-22，Steam buildid 26474873）覆盖两类宿主、招式门禁和坐标快照、吃石与退战、死亡提交及早眠复判。
- 未覆盖公共睡眠、冻结、电击状态的全部时间线和节庆掉落的最终表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
