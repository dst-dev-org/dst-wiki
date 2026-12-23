---
title: "孢子帽与悲惨的孢子帽（mushroomsprout、mushroomsprout_dark）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "毒菌蟾蜍引导时尝试生成两种孢子帽，首领按登记链接数计级。砍倒会解除已有链接，仍可保存的孢子帽焚尽时生成孢子云。"
aliases: ["mushroomsprout", "mushroomsprout_dark", "孢子帽", "悲惨的孢子帽", "毒菌蟾蜍孢子帽", "蘑菇芽", "孢子帽怎么砍", "孢子帽烧毁产物"]
tags: [prefab, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mushroomsprout.lua", "prefabs/toadstool.lua", "brains/toadstoolbrain.lua", "stategraphs/SGtoadstool.lua", "stategraphs/commonstates.lua", "components/timer.lua", "simutil.lua", "components/map.lua", "components/workable.lua", "components/inspectable.lua", "components/entitytracker.lua", "standardcomponents.lua", "stringutil.lua", "entityscript.lua", "gamelogic.lua", "mainfunctions.lua", "screens/redux/scrapbookdata.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 孢子帽与悲惨的孢子帽（mushroomsprout、mushroomsprout_dark）

## 快速判断

- 职责与适用：毒菌蟾蜍引导时生成孢子帽，悲惨的毒菌蟾蜍生成悲惨的孢子帽。两者都是战斗中出现的可砍伐世界实体，成功链接后参加首领的强化计数。[生成接线](../../../raw/current/scripts/prefabs/toadstool.lua#L405-L407)、[普通所选注册](../../../raw/current/scripts/prefabs/toadstool.lua#L1011-L1012)、[悲惨所选注册](../../../raw/current/scripts/prefabs/toadstool.lua#L1038-L1039)、[链接计数](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L478)
- 优先使用：解除已登记链接的入口是砍倒与焚尽。普通型初始工作量 10，悲惨型 14。砍倒解除链接并在倒下动画结束时移除，原版砍伐回调没有掉落物。仍可保存的孢子帽焚尽时会生成 `sporecloud`。[工作量](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L319-L335)、[常量](../../../raw/current/scripts/tuning.lua#L2537-L2549)、[砍倒](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L120-L154)、[焚尽](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L79-L112)
- 重要副作用：首领按登记链接数 0、1–4、5–7、8 个及以上分为 0、1、2、3 级。冰冻或解冻期间仍广播新等级供孢子帽换形，首领本身的战斗属性需等离开这两种状态后重算。[首领计级与属性](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L478)、[孢子帽接收](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L196-L210)、[离开冰冻或解冻后重算](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L955-L977)
- 修改边界：生成、链接和销毁都在主模拟。孢子帽的光照淡变有网络同步，彩色／月亮孢子及其树侧喷发另见 [[reference/prefabs/mushtree-spores|蘑菇树孢子与月亮孢子]]。[构造端分界](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L292-L345)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mushroomsprout` | `MakeSprout("mushroomsprout")`。共用 bank `mushroomsprout`，build 为 `mushroomsprout_upg_build`。 | 默认显示名「孢子帽」。主模拟 `CHOP` 初始工作量 10。[工厂及装配](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L292-L335)、[普通导出](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L353)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L348800-L348802)、[常量](../../../raw/current/scripts/tuning.lua#L2537-L2549) |
| `mushroomsprout_dark` | `MakeSprout("mushroomsprout_dark")`。同 bank，build 为 `mushroomsprout_dark_upg_build`。 | 默认显示名「悲惨的孢子帽」，主模拟 `CHOP` 初始工作量 14。`inspectable.nameoverride = "mushroomsprout"` 复用普通型的检视台词键，图鉴仍以独立名字及素材登记。[悲惨导出](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L354)、[差异装配](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L327-L335)、[台词键读取](../../../raw/current/scripts/stringutil.lua#L364-L382)、[图鉴数据](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L995-L996)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L348805-L348807) |

默认显示名来自注册名对应的 `STRINGS.NAMES`。检视台词与默认显示名分别由 `GetDescription` 和 `GetBasicDisplayName` 读取。[注册命名](../../../raw/current/scripts/entityscript.lua#L840-L844)、[基本显示名](../../../raw/current/scripts/entityscript.lua#L687-L692)、[检视入口](../../../raw/current/scripts/components/inspectable.lua#L77-L81)

共用工厂在两端先配置动画、光源、声音和网络。物理使用质量 0、半径 0.25 高 2 的胶囊，碰撞掩码含物品和角色。客户端在 `SetPristine` 后只补 `fadedirty` 监听并返回，服务器继续挂工作、检视、实体追踪、作祟与热传播组件及回调。[两端物理及标签](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L255-L290)、[构造分界和组件](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L292-L345)

## 生成与强化阶段

1. 行为树在已有 `channel` 计时（暂停时也算存在），或已交战、当前等级未满 3 且孢子帽技能无冷却时进入引导分支，先尝试回出生点再发 `startchanneling`。首领存活且未带 `busy` 时立即进入引导前摇。若未立即进入且当前未带 `channeling`，则记下 `wantstochannel`。进入 `idle` 时在等待中的吼叫、钻地和睡眠之后检查该请求，进入前摇后清掉它。[行为树](../../../raw/current/scripts/brains/toadstoolbrain.lua#L14-L48)、[计时是否存在](../../../raw/current/scripts/components/timer.lua#L27-L29)、[暂停保留计时](../../../raw/current/scripts/components/timer.lua#L72-L82)、[请求事件](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L187-L193)、[空闲分支](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L208-L225)、[前摇](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L520-L528)
2. 进入 `channel` 后，新引导建立 15 秒计时，立即尝试一次，此后每 2 秒一轮。共有 8 个环向角度。角度池未空时，每轮抽走一个，落点失败也会用掉这个角度。角度表不存在或已耗尽时，`DoMushroomSprout` 直接返回，本轮跳过找点。引导循环中触发受击硬直或吼叫时，转到对应的引导子状态并跳过结束清理，首领存活时子状态继续处理 `channeltick`。走结束清理时，若总计时仍存在就暂停总计时与节拍，重新进入 `channel` 后恢复。若总计时已结束，则停止节拍并启动技能冷却，初始配置为 45 秒。睡眠、冰冻与解冻会暂停技能冷却。[角度分配](../../../raw/current/scripts/prefabs/toadstool.lua#L323-L333)、[抽取](../../../raw/current/scripts/prefabs/toadstool.lua#L361-L370)、[引导计时](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L115-L151)、[引导切换](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L579-L606)、[受击子状态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L648-L679)、[吼叫子状态](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L723-L745)、[冷却暂停](../../../raw/current/scripts/prefabs/toadstool.lua#L575-L581)、[冷却初值](../../../raw/current/scripts/prefabs/toadstool.lua#L949-L959)、[常量](../../../raw/current/scripts/tuning.lua#L2537-L2543)
3. 首次选点从首领位置按抽到的角度搜索，搜索半径取 6–10 世界单位。后续以当前试探点为基点，可按 2.5 世界单位重新找偏移。可走偏移要求满足陆地地块、传送与路径检测，并排除地图判定的近孔。选中的点若在部署间距内已有孢子帽或池塘就继续找点。确认落地才按标签处理附近可工作对象、土堆与花，并生成与当前首领相符的一株，向其发送 `linktoadstool`。是否生成由实际落点决定。[落点阻挡及处理](../../../raw/current/scripts/prefabs/toadstool.lua#L352-L407)、[距离常量](../../../raw/current/scripts/tuning.lua#L2537-L2539)、[可走偏移](../../../raw/current/scripts/simutil.lua#L330-L348)、[地块判定](../../../raw/current/scripts/components/map.lua#L69-L72)、[近孔检查](../../../raw/current/scripts/prefabs/toadstool.lua#L247-L249)、[近孔语义](../../../raw/current/scripts/components/map.lua#L214-L225)
4. 孢子帽追踪首领并反发 `linkmushroomsprout`。首领按实体在链接表去重，登记或解绑后重算等级并广播 `toadstoollevel`。孢子帽在 `animover` 处理新外观，换形后安排 15 帧更新树干贴图。世界填充期间收到等级则直接更新树干。首领的等级字段、移速、吸收率、基础攻击力、攻击间隔等赋值只在未带 `frozen` 和 `thawing` 时生效。离开冰冻或解冻状态时，清除外观的回调会预约延迟 0 的 `UpdateLevel`。该任务执行时重新检查状态标签，若仍有任一标签，只广播计算等级。重新进入冰冻或解冻时，覆形回调会取消待执行的重算任务。[双向接线](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L196-L241)、[首领更新和去重](../../../raw/current/scripts/prefabs/toadstool.lua#L426-L478)、[换形和延迟](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L49-L76)、[冰冻和解冻状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1343-L1385)、[覆形、清除与重算任务](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L955-L977)、[重算方法接线](../../../raw/current/scripts/prefabs/toadstool.lua#L986)

## 砍伐、焚尽与恢复

| 入口 | 实际结果 | 证据 |
|---|---|---|
| 砍倒 | 工作量清零时停用 `workable` 并解除首领的链接，播放 `fall`，开始淡出光源，变为不可点击、不再保存，等动画结束移除。砍倒时若仍燃烧会预约 28 帧后尝试熄灭。砍倒回调没有物品掉落。 | [工作结算](../../../raw/current/scripts/components/workable.lua#L130-L166)、[砍倒与熄灭](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L114-L154) |
| 焚尽 | 燃烧时长使用 `TREE_BURN_TIME`（45 秒）。仍可保存的孢子帽焚尽时，移除可燃、传热和作祟组件，关闭工作与碰撞，在自己位置生成孢子云后解除链接，待 `burnt_chop` 动画结束移除。砍倒或进入首领死亡／移除后的待清理状态会先取消保存，余火即使触发 `OnBurnt` 也直接返回。 | [燃烧装配](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L315-L317)、[时长](../../../raw/current/scripts/tuning.lua#L1693-L1697)、[焚尽回调](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L79-L112)、[碰撞清除](../../../raw/current/scripts/standardcomponents.lua#L818-L828)、[砍倒取消保存](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L146-L154)、[随首领清理](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L212-L222) |
| 首领死亡或移除 | 孢子帽先断开首领引用，仍可保存时设为待销毁并停止保存。下次 `Sway` 走 `workable:Destroy`，由砍倒回调的 `_destroy` 分支继续清理。 | [首领清理通知](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L212-L225)、[动画回调](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L61-L76)、[销毁](../../../raw/current/scripts/components/workable.lua#L73-L77)、[砍倒分支](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L120-L154) |
| 读档 | 持续保存的孢子帽会记录保存当刻是否正在燃烧，记录为真时读档直接走焚尽，生成孢子云。其他孢子帽从亮度完整的摇摆态恢复。默认工作组件未开启保存工作量，砍了一半的工作量随重建回到初值。 | [存读档分支](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L175-L194)、[初值](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L319-L335)、[组件默认](../../../raw/current/scripts/components/workable.lua#L27-L35)、[工作量存档](../../../raw/current/scripts/components/workable.lua#L106-L121) |

链接通过 `entitytracker` 保存首领 GUID，后置加载先由组件恢复引用，再由孢子帽 `OnLoadPostPass` 重挂。即使读档已进入焚尽动画，只要 `_link` 为空且原首领随档读取成功，后置加载也可暂时重挂，随后由首领监听孢子帽的 `onremove` 扣回链接数。[保存与后置加载](../../../raw/current/scripts/components/entitytracker.lua#L39-L64)、[主加载与后置加载顺序](../../../raw/current/scripts/gamelogic.lua#L613-L629)、[读档数据接入](../../../raw/current/scripts/mainfunctions.lua#L494-L503)、[实体的后置加载分派](../../../raw/current/scripts/entityscript.lua#L1972-L1984)、[孢子帽恢复链接](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L227-L241)、[首领移除监听](../../../raw/current/scripts/prefabs/toadstool.lua#L462-L478)

## 关联机制导航

| 类型／对象 | 孢子帽如何使用 | 生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `workable`、`inspectable` | 挂载砍伐及完成回调。燃烧时用 `BURNING` 检视状态 | 主模拟。悲惨型复用普通型台词键 | [[reference/components/workable#关键接口]]、[[reference/components/inspectable#关键接口]]、[接线](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L319-L335)、[检视状态](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L168-L173) |
| `burnable`、`propagator`、`hauntable` | 中型可燃和小型传火 helper，替换焚尽回调。作祟 helper 注册返回 false 的空回调，不推进工作也不点燃 | 主模拟。焚尽回调在 `persists` 为真时移除这三项组件 | [[reference/components/burnable#关键接口]]、[[reference/components/propagator#关键接口]]、[[reference/components/hauntable#关键接口]]、[装配](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L309-L339)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1110-L1114)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)、[焚尽移除](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L79-L90) |
| `entitytracker`、`toadstool`／`toadstool_dark` | 追踪生成它的首领。用 `linktoadstool`、`linkmushroomsprout`、`unlinkmushroomsprout` 和 `toadstoollevel` 传递链接与等级 | 主模拟。首领的引导状态负责生成，孢子帽按自己的回调处理换形和移除 | [[reference/components/entitytracker#关键接口]]、[生成与链接事件](../../../raw/current/scripts/prefabs/toadstool.lua#L405-L407)、[孢子帽追踪](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L196-L241) |
| `_fade`、`fadedirty`、光源 | 用 `net_smallbyte` 通知淡出，两端按帧调强度、半径和衰减，主模拟控制光源启用 | 构造或移除时。绘制使用自身光源 | [淡变](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L6-L47)、[建光源与通知](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L280-L307) |
| `sporecloud` | 两种孢子帽焚尽时共用的孢子云产物，生成在原位置 | 主模拟。`OnBurnt` 要求 `persists` 为真，读档触发的焚尽同样走此回调 | [[reference/prefabs/sleepcloud|睡眠云与孢子云]]、[产物](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L79-L94)、[读档](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L175-L194) |
| `spore_small`、`spore_medium`、`spore_tall`、`spore_moon` | 这些注册由蘑菇树等途径产生。孢子帽工厂的产物见上方 `sporecloud` 一行 | 采集或种植彩色孢子时查看对应孢子与农场页面 | [[reference/prefabs/mushtree-spores|蘑菇树孢子与月亮孢子]]、[[reference/prefabs/mushroom_farm#种植与采收|蘑菇农场栽培]]、[工厂关联声明](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L1-L4) |

## 常见陷阱与限制

- 砍伐的 10／14 是初始工作量，完成还取决于单次实际扣掉的工作量。已砍倒的实体会在倒下动画期间继续存在，首领计数在砍倒回调内已经减少。[工作量](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L330-L335)、[扣减](../../../raw/current/scripts/components/workable.lua#L130-L166)、[解绑顺序](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L142-L154)
- 首领的引导有存活、状态与落点门槛，八个角是尝试预算。树干视觉分级只跟随首领广播，孢子帽工厂没有单独生长计时器。[引导事件](../../../raw/current/scripts/stategraphs/SGtoadstool.lua#L187-L192)、[角度与落点](../../../raw/current/scripts/prefabs/toadstool.lua#L361-L407)、[换形](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L196-L210)、[组件装配](../../../raw/current/scripts/prefabs/mushroomsprout.lua#L309-L345)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWorkAndIgnite 注册返回假的空回调，不推进工作也不点火。仅静态核对，未实机测试。
- 核验范围为 Steam build `26474873` 的注册与显名、引导生成、强化等级、砍伐焚尽及保存与恢复。
- 未覆盖首领其他招式、孢子云内部伤害和腐坏、多人竞争、断线重连和资源表现。
- 游戏运行未验证。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
