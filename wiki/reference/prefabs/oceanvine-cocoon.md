---
title: "海黾巢穴（oceanvine_cocoon）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "海黾巢穴可被采藤、撞树或攻击惊动，向附近派出海黾。击杀活巢掉蛛丝和树枝；烧焦壳另需打破，产灰烬与木炭。"
aliases: ["oceanvine_cocoon", "oceanvine_cocoon_burnt", "海黾巢穴", "海上蛛茧", "烧焦的海黾巢穴", "海黾巢穴刷新", "海黾巢穴掉落", "采藤惊动海黾"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanvine_cocoon.lua", "prefabs/oceanvine.lua", "prefabs/watertree_pillar.lua", "components/childspawner.lua", "components/health.lua", "components/lootdropper.lua", "map/layouts.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海黾巢穴（oceanvine_cocoon）

## 快速判断

- 采苔藓藤条、合格撞大树干或打击未死活巢可惊动海黾。活巢未冻结时，按当时巢内数量为每次触发最多安排两只调查者。[采藤](../../../raw/current/scripts/prefabs/oceanvine.lua#L156-L163)、[撞树](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L187-L195)、[碰撞门禁](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L238-L264)、[受击与排程](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L112-L129)、[受击入口](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L206-L217)
- 活巢死亡掉蛛丝、树枝并尝试通知附近大树干补巢。烧尽换同名的烧焦壳，灰烬和木炭在壳被打破时掉。[活巢死亡](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L220-L238)、[换烧焦壳](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L52-L87)、[壳死亡](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L401-L411)

## 活巢的调查与放出

`oceanvine_cocoon` 简中名为海黾巢穴，带 `spidercocoon`、`webbed`。是巨树布局的布点候选。活巢有 200 生命，巢生海黾 `spider_water` 的常规上限随机为 2–3。关闭相应世界设置时初始巢内数置零，并关闭紧急增援。[注册](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L452)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L349375-L349377)、[布局](../../../raw/current/scripts/map/layouts.lua#L56-L60)、[标签](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L313-L319)、[生命](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L378-L379)、[巢内数量与世界设置](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L362-L371)、[上限常量](../../../raw/current/scripts/tuning.lua#L6320-L6321)

- [[reference/prefabs/oceanvine|苔藓藤条]] 被采时发惊动事件并附采摘者，[[reference/prefabs/ocean-tree-pillar|大树干]] 受合格船撞也可发事件，附带空目标。排程可保存当时的目标坐标，实际掉下海黾时还需巢内有子体、巢活着且满足子体组件的生成条件。[采藤事件](../../../raw/current/scripts/prefabs/oceanvine.lua#L156-L163)、[撞树事件](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L187-L195)、[惊动侦察](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L95-L129)、[生成门禁](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[有效、清醒与存活](../../../raw/current/scripts/components/childspawner.lua#L717-L727)
- 巢另有找鱼计时。附近 10 单位内有处于海洋地块的海鱼时，会尝试派一只，以鱼的位置作调查点。蜘蛛口哨另走全放出请求，先检查活巢未冻结。[找鱼](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L150-L182)、[口哨函数](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L269-L288)、[接线](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L387-L396)

## 活巢掉落与补巢

活巢的表固定 1 蛛丝、1 树枝，另有两条各基础 30% 的蛛丝机会，分别掷骰，几率可受击杀者运气影响。死亡回调会请求放完巢内子体，子体组件检查到宿主已死会跳过生成。巢随后向范围内第一个查到的 `cocoon_home` 发送毁巢事件，大树干接到后累计待补数，按每次约 3–5 世界日、每次补一巢的逻辑排程。新巢在树干周围随机选位置。[掉落表](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L23-L29)、[掷骰](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[死亡回调](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L219-L238)、[死亡事件顺序](../../../raw/current/scripts/components/health.lua#L566-L591)、[停止放出](../../../raw/current/scripts/components/childspawner.lua#L717-L737)、[全放出实现](../../../raw/current/scripts/components/childspawner.lua#L758-L778)、[排程与坐标](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L197-L214)、[待补计数](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L266-L285)、[间隔参数](../../../raw/current/scripts/tuning.lua#L6322-L6323)

## 点火与烧焦壳

- 活巢被点着时，若已生成超过 5 秒，会尝试放出巢内子体。点火会停掉常规放出并暂停找鱼，灭火可恢复这两项。[点火](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L38-L50)、[灭火](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L89-L93)
- 活巢烧尽时，`burnable` 调用回调函数 `cocoon_burnt` 启动焦化过渡。保存活巢时，若 `burnable:IsBurning()` 为真，`OnSave` 会写入 `data.burnt`。读档若带此标记，`OnLoad` 也会直接调用 `cocoon_burnt`。该函数播放 `burnt_pre` 并监听 `animover`。动画结束后，`go_to_burnt` 在原位生成烧焦壳 `oceanvine_cocoon_burnt`，随后移除活巢。活巢的掉落和补巢通知由[击杀活巢](#活巢掉落与补巢)触发。[燃烧接线](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L335-L341)、[保存与恢复](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L252-L261)、[存读档接线](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L387-L392)、[过渡与换壳](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L52-L87)
- 烧焦壳简中也叫海黾巢穴，生命为 1，打破掉 1 灰烬和 1 木炭。[壳的掉落](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L401-L411)、[壳生命与接线](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L438-L447)、[注册](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L453)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L349380-L349382)

## 验证记录

- 以 Steam build 26474873 核对活巢与烧焦壳、燃烧中的活巢保存后读档换壳、邻域惊动、常规调查生成、掉落和树干补巢。口哨相关物品见 [[reference/prefabs/spider-items]]。
- 未覆盖海黾行为树、所有岛屿布点或同时点火与攻击的完整时序。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
