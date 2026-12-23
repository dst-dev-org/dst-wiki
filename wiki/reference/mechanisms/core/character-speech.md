---
title: 角色台词表结构与加载边界
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按角色键定位 15 份台词，区分普通发言、检查描述和动作失败各自何时回退到通用表。
aliases: [STRINGS.CHARACTERS, speech_wilson, GetString, GetDescription, GetActionFailString, 角色台词回退]
tags: [mechanism, data, actions]
dst_build: "steam-buildid:27519578"
sources:
  - main.lua
  - strings.lua
  - speech_wilson.lua
  - speech_wx78.lua
  - stringutil.lua
  - speech_walter.lua
  - speech_waxwell.lua
  - speech_wolfgang.lua
  - speech_willow.lua
  - speech_wendy.lua
  - speech_woodie.lua
  - speech_wickerbottom.lua
  - speech_wathgrithr.lua
  - speech_webber.lua
  - speech_winona.lua
  - speech_wortox.lua
  - speech_wormwood.lua
  - speech_warly.lua
  - speech_wurt.lua
  - speech_wanda.lua
  - actions.lua
  - entityscript.lua
  - stategraphs/SGwilson.lua
  - components/inspectable.lua
  - prefabs/player_common.lua
reliability: verified
validation: source-reviewed
status: active
---

# 角色台词表结构与加载边界


## 快速判断

- 职责与适用：查某个角色为什么说了通用台词，先定位调用的是哪种取词函数。`main.lua` 加载 `strings`、翻译表、再加载 `stringutil`。[main.lua:195-204](../../../../raw/current/scripts/main.lua#L195-L204)
- 优先使用：`STRINGS.CHARACTERS` 以大写角色键挂入各模块的返回表。`speech_wilson` 挂在 `GENERIC`，`speech_wx78` 挂在 `WX78`。这一处没有 `WILSON` 键。[strings.lua:16423-16441](../../../../raw/current/scripts/strings.lua#L16423-L16441) [speech_wilson.lua:12-17](../../../../raw/current/scripts/speech_wilson.lua#L12-L17) [speech_wx78.lua:2-7](../../../../raw/current/scripts/speech_wx78.lua#L2-L7)
- 重要副作用：改 `GENERIC` 会影响查到这一层的其他角色。直接索引角色表不执行取词函数的跨表回退。[stringutil.lua:293-297](../../../../raw/current/scripts/stringutil.lua#L293-L297)
- 修改边界：特殊身份可能在读表前直接返回。检查和普通发言可受 `talker.speechproxy` 影响，动作失败走自己的选角逻辑。[stringutil.lua:265-295](../../../../raw/current/scripts/stringutil.lua#L265-L295) [stringutil.lua:364-397](../../../../raw/current/scripts/stringutil.lua#L364-L397) [stringutil.lua:434-459](../../../../raw/current/scripts/stringutil.lua#L434-L459)

## 关键接口

### 从角色键找检查语

15 个模块都直接返回表。以 `WALTER` 为例，动作失败分组在 `ACTIONFAIL`，通用失败句在顶层 `ACTIONFAIL_GENERIC`，普通提示既有 `ANNOUNCE_COLD` 这样的单句，也有 `ANNOUNCE_EAT.YUCKY` 这样的子键。[speech_walter.lua:2-7](../../../../raw/current/scripts/speech_walter.lua#L2-L7) [speech_walter.lua:540](../../../../raw/current/scripts/speech_walter.lua#L540) [speech_walter.lua:577](../../../../raw/current/scripts/speech_walter.lua#L577) [speech_walter.lua:617-624](../../../../raw/current/scripts/speech_walter.lua#L617-L624)

下表逐一对照加载键和同一检查对象。`DESCRIBE.FLINT` 是字符串，命中后直接返回。若换成状态表，须再走修饰键选择。通用表的同名对照见 [speech_wilson.lua:1313](../../../../raw/current/scripts/speech_wilson.lua#L1313) 和 [speech_wilson.lua:2501](../../../../raw/current/scripts/speech_wilson.lua#L2501)。

| 角色键 | 加载行 | `DESCRIBE` 表头 | `FLINT` 叶子 |
|---|---|---|---|
| `WAXWELL` | [strings.lua:16426](../../../../raw/current/scripts/strings.lua#L16426) | [speech_waxwell.lua:1303](../../../../raw/current/scripts/speech_waxwell.lua#L1303) | [speech_waxwell.lua:2491](../../../../raw/current/scripts/speech_waxwell.lua#L2491) |
| `WOLFGANG` | [strings.lua:16427](../../../../raw/current/scripts/strings.lua#L16427) | [speech_wolfgang.lua:1304](../../../../raw/current/scripts/speech_wolfgang.lua#L1304) | [speech_wolfgang.lua:2492](../../../../raw/current/scripts/speech_wolfgang.lua#L2492) |
| `WILLOW` | [strings.lua:16429](../../../../raw/current/scripts/strings.lua#L16429) | [speech_willow.lua:1310](../../../../raw/current/scripts/speech_willow.lua#L1310) | [speech_willow.lua:2498](../../../../raw/current/scripts/speech_willow.lua#L2498) |
| `WENDY` | [strings.lua:16430](../../../../raw/current/scripts/strings.lua#L16430) | [speech_wendy.lua:1307](../../../../raw/current/scripts/speech_wendy.lua#L1307) | [speech_wendy.lua:2495](../../../../raw/current/scripts/speech_wendy.lua#L2495) |
| `WOODIE` | [strings.lua:16431](../../../../raw/current/scripts/strings.lua#L16431) | [speech_woodie.lua:1304](../../../../raw/current/scripts/speech_woodie.lua#L1304) | [speech_woodie.lua:2492](../../../../raw/current/scripts/speech_woodie.lua#L2492) |
| `WICKERBOTTOM` | [strings.lua:16432](../../../../raw/current/scripts/strings.lua#L16432) | [speech_wickerbottom.lua:1303](../../../../raw/current/scripts/speech_wickerbottom.lua#L1303) | [speech_wickerbottom.lua:2491](../../../../raw/current/scripts/speech_wickerbottom.lua#L2491) |
| `WATHGRITHR` | [strings.lua:16433](../../../../raw/current/scripts/strings.lua#L16433) | [speech_wathgrithr.lua:1303](../../../../raw/current/scripts/speech_wathgrithr.lua#L1303) | [speech_wathgrithr.lua:2491](../../../../raw/current/scripts/speech_wathgrithr.lua#L2491) |
| `WEBBER` | [strings.lua:16434](../../../../raw/current/scripts/strings.lua#L16434) | [speech_webber.lua:1303](../../../../raw/current/scripts/speech_webber.lua#L1303) | [speech_webber.lua:2491](../../../../raw/current/scripts/speech_webber.lua#L2491) |
| `WINONA` | [strings.lua:16435](../../../../raw/current/scripts/strings.lua#L16435) | [speech_winona.lua:1309](../../../../raw/current/scripts/speech_winona.lua#L1309) | [speech_winona.lua:2497](../../../../raw/current/scripts/speech_winona.lua#L2497) |
| `WORTOX` | [strings.lua:16436](../../../../raw/current/scripts/strings.lua#L16436) | [speech_wortox.lua:1322](../../../../raw/current/scripts/speech_wortox.lua#L1322) | [speech_wortox.lua:2511](../../../../raw/current/scripts/speech_wortox.lua#L2511) |
| `WORMWOOD` | [strings.lua:16437](../../../../raw/current/scripts/strings.lua#L16437) | [speech_wormwood.lua:1307](../../../../raw/current/scripts/speech_wormwood.lua#L1307) | [speech_wormwood.lua:2495](../../../../raw/current/scripts/speech_wormwood.lua#L2495) |
| `WARLY` | [strings.lua:16438](../../../../raw/current/scripts/strings.lua#L16438) | [speech_warly.lua:1303](../../../../raw/current/scripts/speech_warly.lua#L1303) | [speech_warly.lua:2491](../../../../raw/current/scripts/speech_warly.lua#L2491) |
| `WURT` | [strings.lua:16439](../../../../raw/current/scripts/strings.lua#L16439) | [speech_wurt.lua:1303](../../../../raw/current/scripts/speech_wurt.lua#L1303) | [speech_wurt.lua:2491](../../../../raw/current/scripts/speech_wurt.lua#L2491) |
| `WALTER` | [strings.lua:16440](../../../../raw/current/scripts/strings.lua#L16440) | [speech_walter.lua:1345](../../../../raw/current/scripts/speech_walter.lua#L1345) | [speech_walter.lua:2533](../../../../raw/current/scripts/speech_walter.lua#L2533) |
| `WANDA` | [strings.lua:16441](../../../../raw/current/scripts/strings.lua#L16441) | [speech_wanda.lua:1303](../../../../raw/current/scripts/speech_wanda.lua#L1303) | [speech_wanda.lua:2491](../../../../raw/current/scripts/speech_wanda.lua#L2491) |

### 一个表内如何选句

`getcharacterstring(tab, item, modifier)` 先读 `tab[item]`。缺表、缺键或值既非字符串也非表时，此层无结果。字符串直接用，表交给 `getmodifiedstring`。[stringutil.lua:25-48](../../../../raw/current/scripts/stringutil.lua#L25-L48)

- 单个字符串修饰键转大写。命中非空数组则随机取一项，否则先取命中值。未命中或未传修饰键时，先试当前话题的 `GENERIC`，再试话题本身的数组项。此处的 `GENERIC` 仍属于当前角色。[stringutil.lua:11-21](../../../../raw/current/scripts/stringutil.lua#L11-L21)
- 数组形式的修饰键走逐级下标，顺序沿用 `ipairs`。循环里的 `v = string.upper(v)` 没写回数组，传入时就应与表键大小写一致。这条路径不补话题内的 `GENERIC`，也不随机抽末端数组。[stringutil.lua:1-10](../../../../raw/current/scripts/stringutil.lua#L1-L10) [stringutil.lua:40-48](../../../../raw/current/scripts/stringutil.lua#L40-L48)

## 关键流程

### 普通提示

`GetString` 用实例的 prefab 或传入的角色名，实例有发言代理时改用代理。角色键、话题键转大写。实例先判 `mime`、再判 `playerghost`，仅传 prefab 字符串会丢失标签信息。特殊字符串分支还处理 `wonkey`、`wilton`，其中 `mime` 返回的空串在 Lua 中仍算命中。[stringutil.lua:224-235](../../../../raw/current/scripts/stringutil.lua#L224-L235) [stringutil.lua:265-293](../../../../raw/current/scripts/stringutil.lua#L265-L293)

普通查找依次尝试角色表、通用表。两边均缺时，`nil_missing` 为真才静默返回 `nil`，常规字符串参数下默认拼出 `UNKNOWN STRING`。缺键且修饰键为表时，诊断拼接直接使用该表，不应依赖它生成安全的提示文本。[stringutil.lua:293-297](../../../../raw/current/scripts/stringutil.lua#L293-L297)

### 检查描述

1. `LOOKAT` 进入目标的 [[reference/components/inspectable|inspectable]] 分支，取得描述后有 `talker` 才交给 `Say`。检查自身、不可见且不符合已打开口袋容器例外等情况会提前退出或另取提示。[actions.lua:1269-1278](../../../../raw/current/scripts/actions.lua#L1269-L1278) [components/inspectable.lua:53-64](../../../../raw/current/scripts/components/inspectable.lua#L53-L64)
2. 特殊描述回调、动态描述回调、固定描述三选一。结果为 `nil` 或查看者有幽灵／默剧标签才走全局 `GetDescription`，传入 `GetStatus` 的结果。已有自定义描述且不走全局分支时，闷烧还可改用另一条提示。[components/inspectable.lua:36-50](../../../../raw/current/scripts/components/inspectable.lua#L36-L50) [components/inspectable.lua:67-84](../../../../raw/current/scripts/components/inspectable.lua#L67-L84)
3. 全局入口按目标的 `nameoverride`、`components.inspectable.nameoverride`、`prefab` 取首个有效值并转大写。特殊发言先返回，否则试角色的 `DESCRIBE`，再试通用 `DESCRIBE`。每次查表后还尝试追加暗影等级、食物记忆或可修理提示，追加文字可使本来缺失的描述成为非空结果，阻止继续回退。[stringutil.lua:338-360](../../../../raw/current/scripts/stringutil.lua#L338-L360) [stringutil.lua:374-409](../../../../raw/current/scripts/stringutil.lua#L374-L409)
4. 最后才取 `GENERIC.DESCRIBE_GENERIC`。例如 `WALTER` 自有顶层 `DESCRIBE_GENERIC`，这个函数的最终分支并不读它。[stringutil.lua:413](../../../../raw/current/scripts/stringutil.lua#L413) [speech_walter.lua:6489](../../../../raw/current/scripts/speech_walter.lua#L6489) [speech_wilson.lua:6457](../../../../raw/current/scripts/speech_wilson.lua#L6457)

### 动作失败

玩家公共构造在非主模拟提前返回。主模拟安装 `SGwilson`，通过 `RegisterMasterEventListeners` 监听 `actionfailed` 和 `wonteatfood`。例如缓冲动作的 `TestForStart` 未通过时，实体会带动作和原因发出 `actionfailed`。[prefabs/player_common.lua:2614-2615](../../../../raw/current/scripts/prefabs/player_common.lua#L2614-L2615) [prefabs/player_common.lua:2883-2886](../../../../raw/current/scripts/prefabs/player_common.lua#L2883-L2886) [prefabs/player_common.lua:665-676](../../../../raw/current/scripts/prefabs/player_common.lua#L665-L676) [entityscript.lua:1657-1660](../../../../raw/current/scripts/entityscript.lua#L1657-L1660)

失败监听要求有发言组件且动作未设 `silent_fail`。有原因时可继续。没有原因时还要求未设 `silent_generic_fail`，并且没有自动装备或活动物品槽为空。通过后才把动作 ID 和原因传给 `GetActionFailString` 并尝试发言。[prefabs/player_common.lua:518-530](../../../../raw/current/scripts/prefabs/player_common.lua#L518-L530) [prefabs/player_common.lua:675](../../../../raw/current/scripts/prefabs/player_common.lua#L675)

- 原因为 `ITEMMIMIC` 时先将动作归到 `GENERIC`。特殊身份先判幽灵后判默剧，普通角色用 prefab 或传入名转大写，不在此读代理。[stringutil.lua:434-457](../../../../raw/current/scripts/stringutil.lua#L434-L457)
- 先在该角色内按 `ACTIONFAIL[动作]`、`ACTIONFAIL.GENERIC` 两个话题查原因，再取顶层 `ACTIONFAIL_GENERIC`。这三步都无结果才去通用角色表重试相同顺序。以 `WALTER` 为例，即便通用表有更具体的原因句，角色自己的顶层失败句也可先截住。[stringutil.lua:458-465](../../../../raw/current/scripts/stringutil.lua#L458-L465) [speech_walter.lua:540](../../../../raw/current/scripts/speech_walter.lua#L540) [speech_wilson.lua:550](../../../../raw/current/scripts/speech_wilson.lua#L550)

## 典型接入

以 `SGwilson` 的 `EAT` 分支为例，角色不忙，目标或操作物有 `edible` 组件且 `PrefersToEat` 不通过时，状态图发出 `wonteatfood` 并返回。[stategraphs/SGwilson.lua:1233-1244](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1233-L1244)

玩家的 `wonteatfood` 回调有 `talker` 时请求 `GetString` 的 `ANNOUNCE_EAT` 和 `YUCKY`，因此在普通 `WALTER` 身份下应核对这两个层级。改 `ACTIONFAIL.EAT` 不改变这条回调的取词。[prefabs/player_common.lua:534-536](../../../../raw/current/scripts/prefabs/player_common.lua#L534-L536) [prefabs/player_common.lua:676](../../../../raw/current/scripts/prefabs/player_common.lua#L676) [speech_walter.lua:617-624](../../../../raw/current/scripts/speech_walter.lua#L617-L624)

## 验证记录

- 2026-12-12，Steam buildid 26797476。逐文件核对返回表、加载键、代表叶子，回查普通提示、检查和失败的取词与调用条件。
- 未逐句核对译文、全部状态组合或模组覆盖后的表形状。
- 未运行游戏。

查译文路径见 [[reference/mechanisms/core/localization-fonts|翻译与字体加载]]。发言与显示见 [[reference/components/talker|talker]]，玩家输入另见 [[reference/mechanisms/core/chat-text|聊天文本过滤与补全]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
