---
title: "圣殿华灯、谜之火焰与辉光插槽"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "宝库里的落地圣殿华灯用作障碍。谜之火焰通过开关参与灯阵，锁定和损坏各有独立行为。辉光插槽受钥石试炼请求后，在附近查无可见的大型候选时开槽，供滚动的辉光象鼻虫占位。"
aliases: ["vault_chandelier_broken", "vault_torch", "vault_crawler_socket", "圣殿华灯", "谜之火焰", "辉光插槽", "落地圣殿华灯", "谜之火焰怎么开关", "宝库点灯谜题", "辉光插槽怎么打开", "辉光象鼻虫怎么进插槽", "vault_chandelier_decor"]
tags: [prefab, mechanism, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_chandelier.lua", "map/static_layouts/vault_lobby.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_torch.lua", "prefabs/lightsout_trial.lua", "prefabs/vault_key_trial.lua", "prefabs/vault_crawler.lua", "prefabs/archive_chandelier.lua", "components/machine.lua", "components/vaulttorchgrid.lua", "stategraphs/SGvault_crawler.lua", "stategraphs/SGvault_pillar_guard.lua", "componentactions.lua", "actions.lua", "simutil.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿华灯、谜之火焰与辉光插槽

## 快速判断

- 落地的圣殿华灯是布景障碍。灯阵里可切换的火炬叫「谜之火焰」。损坏的火炬通常没有右键开关，仍能受灯阵联动影响。[落地灯工厂](../../../raw/current/scripts/prefabs/vault_chandelier.lua#L11-L33) [火炬三态](../../../raw/current/scripts/prefabs/vault_torch.lua#L178-L247) [联动](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L304-L315)
- 辉光插槽收到试炼开槽请求后，在附近查无可见 `epic` 实体时才开槽。开槽后，滚动的辉光象鼻虫靠近会入槽并计入进度。[开槽判定](../../../raw/current/scripts/prefabs/vault_crawler.lua#L381-L427) [滚动检测](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L565-L587) [进度计算](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L115-L125)

## 落地的圣殿华灯

`vault_chandelier_broken` 实显「圣殿华灯」。落地工厂从开始就播 `fallen`，两端都建半径 0.75 的障碍，主模拟只挂检查组件。宝库大厅 `Vault_Lobby` 的静态布局固定放一盏落地灯和两段链饰。宝库内层 `hall1`–`hall3` 的安保内厅与 `hall5`–`hall7` 的普通内厅使用另一套三档选型。抽到第三档才在各厅中心附近摆落地灯，并在中心另放链饰。普通内厅偏移半径为 1 到不足 2，安保内厅用 2。宝库 `lore1` 在国王雕像一侧固定布一盏落地灯，以雕像位置为基准随机取偏移方向，偏移半径 2.5。链饰 `vault_chandelier_decor` 在同文件另行注册，切换链动画并保存非默认编号。其注册没有独立的简中名键。[注册及工厂](../../../raw/current/scripts/prefabs/vault_chandelier.lua#L11-L33) [注册表](../../../raw/current/scripts/prefabs/vault_chandelier.lua#L87-L89) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L353990-L353992) [大厅固定落地灯](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L155-L162) [两处链饰](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L243-L250) [第二处链号](../../../raw/current/scripts/map/static_layouts/vault_lobby.lua#L267-L275) [内厅对应布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L409-L428) [内厅选型](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L350-L358) [内厅布灯](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L378-L386) [国王雕像一侧](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L467-L476) [链饰构造和存读](../../../raw/current/scripts/prefabs/vault_chandelier.lua#L37-L82)

悬挂的正常吊灯与钥石试炼会放出象鼻虫的吊灯见 [[reference/prefabs/archive_chandelier|档案馆与宝库吊灯]]。放出象鼻虫时，试炼吊灯在坠落动画结束生成虫，原吊灯随后收尾或移除。落地华灯由上述房间生成，放虫路径不生成它。[坠落和清理](../../../raw/current/scripts/prefabs/archive_chandelier.lua#L477-L515)

## 谜之火焰

`vault_torch` 实显「谜之火焰」。本体主模拟挂 `machine`。普通火炬开关冷却为 0.5 秒。右键候选检查已启用且无冷却等标记，通用动作函数本身只按组件和当前开关状态调用。普通火炬清醒时通常在开关动画开始后 0.2 秒生成或收掉火焰，休眠或填充世界时立即处理。灯光来自随本体父挂的 [[reference/prefabs/vault_compass_visual|宝库冷火表现]]，正常为第 2 档，损坏为第 1 档，锁定点亮为第 3 档。[注册](../../../raw/current/scripts/prefabs/vault_torch.lua#L376-L377) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L354125-L354127) [本体和冷却](../../../raw/current/scripts/prefabs/vault_torch.lua#L293-L331) [动作候选](../../../raw/current/scripts/componentactions.lua#L535-L552) [动作执行](../../../raw/current/scripts/actions.lua#L3286-L3305) [亮灯与延时](../../../raw/current/scripts/prefabs/vault_torch.lua#L22-L51) [熄火](../../../raw/current/scripts/prefabs/vault_torch.lua#L70-L111)

- 锁定火炬保留交互候选，冷却改为 0.25 秒。试切时组件先发开关事件，锁定回调再恢复原开关状态，清醒时可播卡住动画。损坏火炬禁用普通交互候选，组件内部仍可直接开关，并走损坏表现。火炬单独保存时，`machine` 组件写入亮灭。宿主 `OnSave` 把锁定和损坏放入返回表，实体保存代码把该返回值当作引用收集，`OnLoad` 所读的实体数据没有这两个字段。单体读档依组件重放开关，锁定和损坏标志无法由此恢复。[组件切换](../../../raw/current/scripts/components/machine.lua#L86-L115) [锁定回调和三态](../../../raw/current/scripts/prefabs/vault_torch.lua#L130-L247) [亮灭存读](../../../raw/current/scripts/components/machine.lua#L50-L61) [宿主存读](../../../raw/current/scripts/prefabs/vault_torch.lua#L271-L291) [实体收集保存返回值](../../../raw/current/scripts/entityscript.lua#L1957-L1968) [宿主读取数据](../../../raw/current/scripts/entityscript.lua#L2000-L2021)
- 点灯试炼布 3×3 的网格，间距 6，一盏锁在亮态，另一盏损坏。正常火炬切换会联动横竖相邻格，联动中有防递归标记。损坏火炬仍可作为相邻格被切换。试炼以所有格都亮作为解开条件。网格里的火炬不单独持久化，试炼组件按行列、间距与逐灯状态位重建或恢复。[试炼设置](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L24-L80) [相邻格](../../../raw/current/scripts/components/vaulttorchgrid.lua#L86-L110) [切换邻灯](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L304-L315) [事件联动](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L483-L510) [逐灯检查](../../../raw/current/scripts/prefabs/lightsout_trial.lua#L377-L382) [网格生成](../../../raw/current/scripts/components/vaulttorchgrid.lua#L45-L67) [状态位](../../../raw/current/scripts/components/vaulttorchgrid.lua#L132-L136) [恢复](../../../raw/current/scripts/components/vaulttorchgrid.lua#L166-L231)

## 辉光插槽

`vault_crawler_socket` 实显「辉光插槽」。钥石试炼在四根休眠戍卫柱的位置各建一个，试炼处理对应柱时调用 `TryOpenSocket`。插槽必须仍播关闭待机且尚无开槽任务，才排每秒一次的检查。半径 2.6 内找不到可见的 `epic` 候选才打开。通常开启动画结束后加上可入槽标签，填充世界时检测一次且可直接进入开槽动画后的状态。[注册](../../../raw/current/scripts/prefabs/vault_crawler.lua#L596-L597) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L354010-L354012) [四位置](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L301-L320) [试炼调用](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L218) [开槽和提交](../../../raw/current/scripts/prefabs/vault_crawler.lua#L381-L427) [搜索可见性](../../../raw/current/scripts/simutil.lua#L31-L42)

- 本体碰撞初始关闭，开槽或直接置为占位时启用，并把角色碰撞子体的同步半径设为 1。实体初次醒来建立角色碰撞子体，若不在平台上另登记寻路墙。主模拟处理辉光象鼻虫的滚动碰撞：朝向差小于 90 度时，空槽的角色碰撞半径可按方向暂时减小，以同步字段应用到各端，后续恢复为 1。已经占位时缩减量为 0。戍卫塔跳跃选落点也会查空槽的标签。宿主移除清除寻路墙和碰撞子体。[开槽物理](../../../raw/current/scripts/prefabs/vault_crawler.lua#L389-L407) [占位可启用碰撞](../../../raw/current/scripts/prefabs/vault_crawler.lua#L443-L463) [缩放与碰撞](../../../raw/current/scripts/prefabs/vault_crawler.lua#L299-L339) [半径接线](../../../raw/current/scripts/prefabs/vault_crawler.lua#L341-L379) [唤醒和移除](../../../raw/current/scripts/prefabs/vault_crawler.lua#L478-L511) [同步字段](../../../raw/current/scripts/prefabs/vault_crawler.lua#L543-L576) [戍卫塔跳跃](../../../raw/current/scripts/stategraphs/SGvault_pillar_guard.lua#L823-L852)
- 滚动中的[[reference/prefabs/vault_crawler|辉光象鼻虫]]在 `hide_roll` 中每次更新查半径 0.7 内带可入槽标签的可见插槽。切入入槽状态先清理此前的滚动。随后撤状态图、停行为树、加不可索敌和无敌并清敌，再关虫的物理、挪到插槽中心。插槽置位后撤掉可入槽标签并通知试炼。虫卸下或被移除时，有效插槽会撤销该标记，恢复空槽标签。进度消费见 [[reference/prefabs/vault_refiner_pedestal#脉冲基座与杠杆|脉冲基座与杠杆]]。[滚动和状态切换](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L565-L617) [查槽与入槽](../../../raw/current/scripts/prefabs/vault_crawler.lua#L100-L157) [占位事件与退回空槽](../../../raw/current/scripts/prefabs/vault_crawler.lua#L443-L475) [进度计算](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L115-L125) [试炼监听](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L479-L482) [虫的简中名](../../../raw/current/scripts/languages/chinese_s.po#L354000-L354002)
- 插槽自身只保存已占位标志。保存了占位的插槽读档时直接开槽，跳过开槽等待判定。回接阶段若仍未置位，插槽按半径 0.2 查找虫。保存了占位的虫也会在回接时按同半径找带开槽标签的插槽。两端都用附近实体重接。单独的空槽打开态与等待任务不写入插槽存档。[虫端存读](../../../raw/current/scripts/prefabs/vault_crawler.lua#L159-L170) [插槽端存读](../../../raw/current/scripts/prefabs/vault_crawler.lua#L513-L533)

## 验证记录

- 以 Steam build 26474873 核对三主体的实显及链饰注册、虚室生成、火炬候选和三态、灯阵接线，以及插槽的开闭、碰撞、占位和存读档。
- 未穷举灯阵解法、宝库虚室布局和辉光象鼻虫战斗阶段。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
