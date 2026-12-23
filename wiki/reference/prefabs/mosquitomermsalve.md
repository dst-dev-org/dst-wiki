---
title: "蚊血注射液（mosquitomermsalve）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "沃特蚊子技能线专属治疗品（2 蚊子血囊，wurt_mosquito_craft_2）：healer 组件治疗量置 0、回血全在回调，CanHealFn 只放行带 merm 标签且非鱼人伪装的目标——即时回血按目标分流（带 player 标签 +16、鱼人 NPC +100，无技能的沃特自用即 +16）；使用者激活 wurt_mosquito_craft_3、有效活体目标允许 debuff 时附加 10 秒再生 buff（鱼人 5/秒、玩家 1/秒；两类目标名义均至多 10 跳，满打 50／10 点，末跳可能落空）。堆叠 40、无新鲜度、不可燃。"
aliases: ["mosquitomermsalve", "merm_healthregenbuff", "蚊血注射液", "Blood Shot", "鱼人药膏", "鱼人再生"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mosquitomermsalve.lua", "prefabs/merm_healthregenbuff.lua", "components/healer.lua", "components/stackable.lua", "components/builder.lua", "components/debuffable.lua", "components/timer.lua", "entityscript.lua", "scheduler.lua", "prefabs/wurt.lua", "prefabs/player_common.lua", "prefabs/hats.lua", "prefabs/skilltree_wurt.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蚊血注射液（mosquitomermsalve）

## 快速判断

- 职责与适用：可拾取治疗物品（inventoryitem），专为鱼人阵营设计：`healer` 治疗量置 0，`SetCanHealFn` 只接受带 `merm` 标签且不带 `mermdisguise` 的目标，实际回血与再生 buff 都在 `SetOnHealFn` 回调里手动结算。[接线 L70-L73](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L70-L73)
- 优先使用：查"蚊血注射液／治疗鱼人／鱼人药膏"到本页；healer 组件的通用结算与门禁读 [[reference/components/healer]]；沃特蚊子技能组结构见 [[reference/prefabs/mosquitomusk]]「获得」节。随从的攻防增益见 [[reference/prefabs/merm-buffs|鱼人之王贡品增益]]。
- 重要副作用：对满足通用候选条件的非鱼人目标（未伪装普通玩家、蜘蛛等）：HEAL 动作仍会出现，点下后被 CanHealFn 拒绝——不治疗、不消耗；被通用条件挡住的目标连动作都没有（如 `cannotheal` 的 Wanda、场景路径的骑乘目标——施用者未骑乘时骑乘目标无候选、施用者骑乘时仅当目标是其携带物品才有候选；自用路径不查骑乘）；只有鱼人（含沃特）结算回血与消耗；鱼人帽伪装玩家同样被拒绝；堆叠 40。
- 修改边界：本页覆盖注射液与再生载体的作用对象及生命周期。通用状态管理见 [[reference/components/debuffable]]，治疗对象的 NPC 本体见 [[reference/prefabs/merm|鱼人与鱼人守卫]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mosquitomermsalve` | `fn` 单工厂：网络段（`MakeInventoryPhysics`；bank/build 均 `mosquitomermsalve`、播 `idle`；`MakeInventoryFloatable("small", 0.2, 0.95)`）→ `SetPristine` → 客户端返回 → master 段（`inspectable`／`inventoryitem`／`stackable`（上限取 `TUNING.STACK_SIZE_SMALLITEM`，40）／`healer`（0＋OnHeal＋CanHeal）；`MakeHauntableLaunch`） | 无变体。prefabs 依赖 `merm_healthregenbuff`。**没有 burnable／propagator——不可燃、不传火**，与血囊、小痒痒不同。[构造全文](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L43-L78) |

- 名称键 `STRINGS.NAMES.MOSQUITOMERMSALVE`＝蚊血注射液（英文 Blood Shot）。[po L348725-L348727](../../../raw/current/scripts/languages/chinese_s.po#L348725-L348727)
- `stackable` 构造默认取 `TUNING.STACK_SIZE_MEDITEM`（20），注射液工厂添加组件后选 `TUNING.STACK_SIZE_SMALLITEM`（40）。[组件默认值](../../../raw/current/scripts/components/stackable.lua#L23-L28)、[物品赋值](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L67-L68)、[档位数值](../../../raw/current/scripts/tuning.lua#L82-L83)

## 获得：沃特蚊子技能配方

- 配方：`mosquitosack`（蚊子血囊）2，`TECH.NONE`，`builder_skill="wurt_mosquito_craft_2"`（[recipes L116](../../../raw/current/scripts/recipes.lua#L116)）。
- 技能链：`wurt_mosquito_craft_1`（swampmaster 组根技能）→ `_2`（激活即解锁蚊子炸弹、嗡嗡肥料与本品三条配方）→ `_3`；技能门禁由 `skilltreeupdater:IsActivated` 在制作端判定（[skilltree_wurt L179-L215](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L179-L215)、[builder 技能门禁](../../../raw/current/scripts/components/builder.lua#L954-L966)）。组结构与 `_1`/`_2` 细节见 [[reference/prefabs/mosquitomusk]]「获得」节。
- 血囊来源（蚊子死亡掉落表基础概率 50%、谋杀逐只掷定、气球堆消失换 2 个）见 [[reference/prefabs/mosquitosack]]「获得」节。

## 治疗结算：门禁与实际回血来源

通用 healer 链（HEAL 动作候选 → `Heal`：canhealfn → 基础量×efficientuser → `health.canheal` 才 DoDelta → onhealfn → 消耗）复用 [[reference/components/healer]]。本品的例外都在两个回调上（[CanHeal L13-L19](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L13-L19)、[OnHeal L21-L39](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L21-L39)）：

1. **门禁（CanHealFn）**：`target` 须带 `merm` 标签且**不带** `mermdisguise`，否则返回 `false, "NOT_MERM"`，不治疗、不执行 onheal、不消耗（healer 先查 canhealfn 再继续）。
   - 沃特本体带 `merm`（连同 `playermerm`/`mermguard` 等基础标签，[wurt.lua L403-L410](../../../raw/current/scripts/prefabs/wurt.lua#L403-L410)）→ 可以给自己用药；
   - 鱼人 NPC 带 `merm` → 有效；
   - 穿鱼人帽的伪装玩家：帽子给 `merm`＋`mermdisguise` 双标签（[hats.lua L2945-L2953](../../../raw/current/scripts/prefabs/hats.lua#L2945-L2953)）→ **被拒绝**。
2. **回血来源（OnHealFn）**：`SetHealthAmount(0)` 使组件自身 delta 为 0（0×efficientuser 乘数仍 0），真实回血全部在回调里直连 `health:DoDelta`——目标带 `player` 标签回 `HEALING_MEDSMALL×2`＝16，否则（鱼人 NPC）回 `HEALING_SUPERHUGE`＝100（[L26](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L26)、[tuning L2033/L2040](../../../raw/current/scripts/tuning.lua#L2032-L2040)）。手动分支不乘 efficientuser。
3. **canheal 双保险**：回调里 `DoDelta` 前先查 `target.components.health.canheal`（防 `healerbuffs` 标签把 Heal 引到不可治疗对象上，[L28-L31](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L28-L31)、[healer.lua L38](../../../raw/current/scripts/components/healer.lua#L38)）；本品自身**没有** `healerbuffs` 标签，不会给不可常规治疗的目标冒出 HEAL 候选。
4. **再生 buff（技能加成）**：正常 `HEAL` 动作先拒绝已死亡目标或玩家鬼魂，此时不进入 `healer:Heal`，也不消耗注射液。有效活体经治疗门禁进入回调后，若使用者激活 `wurt_mosquito_craft_3`，便用 `merm_healthregenbuff` 作为状态键和 Prefab 名向目标请求挂接。`AddDebuff` 再确认目标活体且启用了 debuff。目标仍存活但禁用 debuff 时没有再生，回调不读取挂接结果，`healer:Heal` 仍消耗注射液。`_3` 节点的效果在用药者回调侧执行。[动作门禁](../../../raw/current/scripts/actions.lua#L3218-L3226)、[治疗与消耗](../../../raw/current/scripts/components/healer.lua#L21-L50)、[挂接请求](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L33-L38)、[二次门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[技能定义](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L211-L215)

### 再生 buff 结算（merm_healthregenbuff）

- `merm_healthregenbuff` 独立注册，简中 `STRINGS.NAMES` 未找到同名键。「鱼人再生」是效果描述。主模拟构造隐藏的 `CLASSIFIED`、`debuff` 与 `timer`，客户端实例在零秒任务中自删。[注册](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L69)、[构造](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L37-L67)
- 周期 1 秒一跳、持续 `MERM_HEALTHREGEN_DURATION`＝10 秒：玩家目标每跳 1 点、其他（鱼人）每跳 5 点；两类目标名义均至多 10 跳（满打 10／50 点）；目标死亡或计时结束即停止（[OnTick L1-L13](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L1-L13)、[OnAttached L15-L22](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L15-L22)、[tuning L8327-L8331](../../../raw/current/scripts/tuning.lua#L8327-L8331)）。
- 计时与跳的节拍：10 秒计时器在 buff 实体工厂创建即启动（[fn L62-L64](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L62-L64)），1 秒周期在挂接（`OnAttached`）时才开始；刷新（同名 buff 重复挂接走 `OnExtended`）先重开 10 秒计时、再取消并重建周期任务（[OnExtended L30-L35](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L30-L35)）。到期与第 10 跳可能落在同一 tick（调度表按 `pairs` 遍历、无固定先后，[scheduler L179-L200](../../../raw/current/scripts/scheduler.lua#L179-L200)），末跳不保证执行——上文「至多」即此含义；本 buff 无额外帧余量（对照犁地草膏的 1 帧设计）。
- 玩家移除前的 `OnDespawn` 会调用 `debuffable:RemoveOnDespawn()`。再生载体设 `keepondespawn=true`，该步保留状态。目标死亡事件仍会停止再生。[载体配置](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L56-L60)、[移除前清理](../../../raw/current/scripts/prefabs/player_common.lua#L1434)、[标记消费](../../../raw/current/scripts/components/debuffable.lua#L39-L49)、[死亡监听](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L15-L22)
- 存读档：buff 实体自身 `persists = false`（[L52](../../../raw/current/scripts/prefabs/merm_healthregenbuff.lua#L52)），不入常规存档，由宿主 `debuffable` 的 OnSave／OnLoad 嵌套存取整体还原（[debuffable.lua L126-L150](../../../raw/current/scripts/components/debuffable.lua#L126-L150)），到期剩余时间随实体 timer 的 timeleft 恢复（[timer.lua L135-L142](../../../raw/current/scripts/components/timer.lua#L135-L142)），读档后经 `RegisterDebuff` 重走挂接、重起 1 秒周期（[debuffable L72-L93](../../../raw/current/scripts/components/debuffable.lua#L72-L93)）。

## 常见陷阱与限制

- **边界：只认 `merm` 标签**：对满足通用候选条件的非鱼人目标（韦伯、其他未伪装玩家等）使用 → 动作候选仍会出现（HEAL 候选只看通用条件：场景路径另查骑乘、自用路径只查 `CanHeal()`，均不看本品 CanHealFn），点下去才知道无效——且被拒绝时不消耗；被通用条件挡住的目标（如 `cannotheal` 的 Wanda）连候选都没有。[healer.lua L28-L34](../../../raw/current/scripts/components/healer.lua#L28-L34)、[componentactions L1355-L1371](../../../raw/current/scripts/componentactions.lua#L1355-L1371)、[componentactions L2746-L2750](../../../raw/current/scripts/componentactions.lua#L2746-L2750)
- **边界：鱼人帽是反例**：伪装玩家有 `merm` 标签但被 `mermdisguise` 排除；给伪装玩家用药是无效消耗前的拒绝（不消耗）。[hats.lua L2945-L2953](../../../raw/current/scripts/prefabs/hats.lua#L2945-L2953)
- **误区：改 `SetHealthAmount` 只会"无效"**：`Heal` 先按组件基础量（`self.health`×efficientuser 乘数）`DoDelta`，**再**调 `OnHeal`（[healer.lua L36-L44](../../../raw/current/scripts/components/healer.lua#L36-L44)）——把 `SetHealthAmount` 改成正数不是无效也不是替换，而是在原回调（+16／+100）之外**叠加**一份基础回血；要改实际回血数值须覆写 `OnHeal`（见下节示例）。[L70-L73](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L70-L73)
- **边界：再生技能看使用者，即时数值按目标分档**。无 `_3` 的沃特自用即时回复 16 点、给鱼人 NPC 即时回复 100 点，两者均无再生。使用者有 `_3` 且通过目标的状态门禁时，治疗目标（含沃特自己）才获得追加再生。[治疗回调](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L26-L38)、[状态门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)
- **边界：不可燃**：无 `burnable`／`propagator`，作祟 `MakeHauntableLaunch` 只弹飞（[L75](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L75)）；**无新鲜度**（全文无 `perishable`，逐文件复核）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`healer` | 0 治疗量＋CanHealFn 门禁＋OnHealFn 手动结算 | 服务端 | [[reference/components/healer]]；[L70-L73](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L70-L73) |
| 组件：`stackable` | 上限取 `TUNING.STACK_SIZE_SMALLITEM`（40） | 服务端 | [[reference/components/stackable]]；[L67-L68](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L67-L68) |
| 标签：`merm`／`mermdisguise` | 目标门禁的选择键与排除键 | 服务端判定 | [L14-L16](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L14-L16) |
| 数据：`builder_skill` | `wurt_mosquito_craft_2` 制作门禁 | 制作端主端＋客户端各查一次 | [recipes L116](../../../raw/current/scripts/recipes.lua#L116)、[[reference/prefabs/mosquitomusk]] |
| 关联 Prefab：`mosquitosack` | 配方材料（×2） | 本体页已有 | [[reference/prefabs/mosquitosack]] |
| 关联 Prefab：`merm_healthregenbuff` | `_3` 技能下的目标再生 | 服务端隐藏实体 | [[reference/components/debuff]]；[挂载](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L33-L38) |
| 关联 Prefab：`wurt`／鱼人 NPC | 治疗对象（`merm` 标签持有者） | 沃特本体页 Wiki 待建 | [wurt.lua L403-L410](../../../raw/current/scripts/prefabs/wurt.lua#L403-L410) · [[reference/prefabs/merm|鱼人与鱼人守卫]] |
| 资源：`anim/mosquitomermsalve.zip` | bank/build 同名，`idle` | assets 声明 | [L1-L4](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L1-L4)、[L52-L54](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L52-L54) |

## 常见接入：模组放大鱼人治疗量

- 前提与选择：调整实际回血数值须覆写 `OnHeal`；`SetHealthAmount` 只改组件基础量，正数会在回调之外叠加一份基础回血（见「常见陷阱」），不能用来"改"回血数值。注意原回调同时承担即时数值（+16／+100）、`canheal` 双保险与 `_3` 技能的再生挂接三件事——覆写时要么完整重实现（下例），要么明确声明只保留哪些效果。
- 生效与撤销：每次实例初始化生效；`canhealfn` 门禁未动，仍只认非伪装鱼人；停用模组回原值。

```lua
-- 完整覆写 OnHeal：新即时数值（32／200）＋原版 canheal 双保险＋原版 _3 技能门禁
AddPrefabPostInit("mosquitomermsalve", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    inst.components.healer:SetOnHealFn(function(inst, target, doer)
        if target.components.health == nil then
            return
        end
        local delta = target:HasTag("player") and 32 or 200
        if target.components.health.canheal then
            target.components.health:DoDelta(delta, false, inst.prefab)
        end
        if doer ~= nil and
            doer.components.skilltreeupdater ~= nil and
            doer.components.skilltreeupdater:IsActivated("wurt_mosquito_craft_3")
        then
            target:AddDebuff("merm_healthregenbuff", "merm_healthregenbuff")
        end
    end)
end)
```

- 调整与验证（示例按四条路径回源走查，[healer.lua L36-L44](../../../raw/current/scripts/components/healer.lua#L36-L44)、[原回调 L21-L39](../../../raw/current/scripts/prefabs/mosquitomermsalve.lua#L21-L39)）：
  1. **玩家目标**（含无 `_3` 的沃特自用）：即时 +32，无再生——`player` 标签分支。
  2. **鱼人 NPC 目标**：即时 +200，无再生——非 `player` 分支。
  3. **使用者有 `_3`**：新回调通过 `AddDebuff` 请求给目标挂 `merm_healthregenbuff`。目标存活、未变成玩家鬼魂且允许 debuff 时，再生才会生效，每跳回复玩家 1 点或鱼人 NPC 5 点。[挂接门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)
  4. **伪装鱼人（鱼人帽）**：`canhealfn` 未动，`NOT_MERM` 拒绝发生在回调之前——不治疗、不消耗，示例代码不执行。
- 反例（不要这样写）：新回调里算完 32／200 后再"补调"保存的原回调——原回调自带 +16／+100，两份即时治疗都会执行；或只替换 delta 计算而删掉 `_3` 分支——技能再生静默丢失。

## 验证记录

- 源码审阅：2026-11-11，Steam build `26474873`，覆盖注射液工厂、HEAL 候选与结算、鱼人标签、技能与配方、再生载体和物品译名。2026-11-29 定向核对 Steam build `26797476` 的再生注册、HEAL 与状态挂接的两级门禁、刷新、玩家移除前的状态清理、堆叠档位与精确简中名称键。
- 逐文件复核：`mosquitomermsalve.lua` 无 `perishable`／`burnable`／`propagator`／`healerbuffs` 挂载。
- 游戏运行：未运行；再生节奏按定义值推导，非实测。
- 外部复检修订（2026-11-14，R02/R06/R14/R17）：即时数值按目标分流的表述统一并补自用 +16；改量示例重写为完整覆写（新即时数值＋`canheal` 双保险＋`_3` 门禁）并按玩家／NPC／有无 `_3`／伪装拒绝四路径走查；`SetHealthAmount` 正数叠加基础回血的表述修正；共享门禁补骑乘目标挡候选与 `AddDebuff` 返回不读（活体已进入治疗回调但禁用 debuff 时仍消耗）；血囊来源 50% 改为掉落表基础概率口径；再生 buff 补计时器工厂启动、刷新先重开计时再重建周期、末跳同 tick 不保证与读档恢复剩余时间后重起周期。
- 二轮定向复验修订（2026-11-14，R06/R17）：「非鱼人候选必现」改为分层写法——满足通用候选条件的非鱼人动作可出、点下被拒；`cannotheal`（Wanda）与场景路径骑乘目标连候选都没有，自用路径不查骑乘；再生跳数单位纠偏——两类目标名义均至多 10 跳，50／10 是点数。
- 机械校验（页面、导航、严格链接、索引一致性）：2026-11-14 外部复检修订，随报告回执执行（见修订回执）。

相关：[[reference/components/healer]]、[[reference/prefabs/mosquitomusk]]、[[reference/prefabs/mosquitosack]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/remedies-index|药剂与修补]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
