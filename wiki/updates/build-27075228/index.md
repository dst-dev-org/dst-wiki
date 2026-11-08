---
title: "源码更新影响说明（26797476 → 27075228）"
dst_build: "steam-buildid:27075228"
updated: "2026-12-12"
---

# 源码更新影响说明（26797476 → 27075228）

| 快照 | 实际路径 | 核对的 BUILD |
|---|---|---|
| 旧版 | `raw/archive/build-26797476/scripts` | [26797476](../../../raw/archive/build-26797476/BUILD.txt) |
| 新版 | `raw/current/scripts` | [27075228](../../../raw/current/BUILD.txt) |

[全量文件清单](changed-files.txt)共 **46 改、3 增、1 删**。逐文件对账见[机器附件](check-report.json)，缺漏 0。附件另存本轮验收前的来源哈希统计，最终结果查[核验结果与限制](#核验结果与限制)。

先按下表判断自己的接入方式，再点编号查两版源码和排除条件。使用旧皮肤数字编号时，直接查[宿主与序号表](detail-prefabs.md#皮肤与旧序号)。本报告记录静态证据，不代替游戏运行或账号验证。

## 本轮主题

- **万圣夜退出默认配置。** 主活动初值为 `none`，仍需区分新进程默认值、存档覆盖、额外活动和首次加载时已经算出的数据。[script-1](detail-scripts.md#script-1)、[script-3](detail-scripts.md#script-3)、[script-23](detail-scripts.md#script-23)
- **皮肤数组头插。** 30 项新定义覆盖 28 个宿主。已有 24 组的数字序号改变，另有 4 个宿主首次取得皮肤列表。[script-7](detail-scripts.md#script-7)、[script-8](detail-scripts.md#script-8)
- **外观回调有实际行为。** 刷子发装备事件，制图桌管理光晕，营火改写火焰数据，留声机改基础 build，特定唱片皮肤提供新曲目。[prefab-1](detail-prefabs.md#prefab-1)、[prefab-4](detail-prefabs.md#prefab-4)、[script-13](detail-scripts.md#script-13)、[prefab-5](detail-prefabs.md#prefab-5)、[prefab-11](detail-prefabs.md#prefab-11)

## 适配检查清单

| 接入条件 | 判断与动作 |
|---|---|
| 假定新世界默认开启万圣夜 | **必须适配**。查询实际活动，区分表初始化、世界覆盖和读档差集。[script-1](detail-scripts.md#script-1)、[3](detail-scripts.md#script-3)、[23](detail-scripts.md#script-23) |
| 绑定万圣夜依赖、加载图或收藏标签 | **建议调整**。分开处理前端默认与后端活动集合，允许无标签。[script-2](detail-scripts.md#script-2)、[24](detail-scripts.md#script-24) |
| 缓存、硬编码或跨版转发受影响数组的旧序号 | **必须适配**。按稳定皮肤键重算并保证两端映射一致。[script-7](detail-scripts.md#script-7) |
| 按宿主是否有皮肤、库存分组、关联项、收藏或资源白名单筛选 | **建议调整**。分开处理注册、显示与拥有权，按 build 去重。[script-5](detail-scripts.md#script-5)、[8](detail-scripts.md#script-8)、[15](detail-scripts.md#script-15)、[18](detail-scripts.md#script-18)、[prefab-13](detail-prefabs.md#prefab-13) 至 [15](detail-prefabs.md#prefab-15) |
| 只包装普通符号覆盖来控制全部刷子，或另行补发穿脱事件 | **必须适配**只拦普通覆盖的代码。**建议调整**补发逻辑防止重复，区分皮肤名与 build。[prefab-1](detail-prefabs.md#prefab-1)、[2](detail-prefabs.md#prefab-2)、[script-10](detail-scripts.md#script-10) |
| 覆盖制图桌受击、燃尽或换肤 | **建议调整**。同步子动画并处理有效引用及清理，单独检查反复换肤。[prefab-3](detail-prefabs.md#prefab-3)、[4](detail-prefabs.md#prefab-4)、[script-11](detail-scripts.md#script-11) |
| 静态加载 FX、同步兔屋起始帧、控制冰箱收尾或火炬跟随 | **建议调整**。按注册名与主客端分支处理，允许延迟移除。[script-6](detail-scripts.md#script-6)、[prefab-6](detail-prefabs.md#prefab-6) 至 [10](detail-prefabs.md#prefab-10) |
| 硬编码留声机旧资源包或默认 build | **必须适配**。同步更新基础和回退路径。仅读唱片原曲目的接入**建议调整**。[prefab-5](detail-prefabs.md#prefab-5)、[script-9](detail-scripts.md#script-9)、[prefab-11](detail-prefabs.md#prefab-11) |
| 直接调用闪亮鞍具、战争鞍具皮肤回调 | **建议调整**。保证 saddler 存在并配对恢复交换符号。[script-12](detail-scripts.md#script-12) |
| 只在营火首个子对象上截获位移，或依赖首项坐标跨清肤保留 | **必须适配**旧位移拦截。**建议调整**首项恢复，区分营火与火坑。[script-13](detail-scripts.md#script-13)、[14](detail-scripts.md#script-14)、[prefab-12](detail-prefabs.md#prefab-12) |
| 调试命令默认复现旧组或包含胡须 | **建议调整**。显式指定组并核对跳过表。[script-4](detail-scripts.md#script-4)、[22](detail-scripts.md#script-22) |
| 等值匹配旧显示版本、库存签名或改动的英文文案 | **必须适配**。更新预期或改按键判断。[script-17](detail-scripts.md#script-17)、[20](detail-scripts.md#script-20)、[21](detail-scripts.md#script-21)、[27](detail-strings.md#script-27) |
| 整表覆盖 UI、皮肤字典、角色检查台词或翻译 | **建议调整**。补新键，核对占位符并处理空译文。[script-16](detail-scripts.md#script-16)、[25](detail-strings.md#script-25)、[26](detail-strings.md#script-26)、[角色台词](detail-strings.md#角色检查台词) |

## 分类导航

| 明细 | 文件数 | 建议检索词 |
|---|---:|---|
| [根脚本与皮肤回调](detail-scripts.md) | 11 | `WORLD_SPECIAL_EVENT`、`PREFAB_SKINS_IDS`、`FixFX`、`ValidateWithSignature`、`CURRENTVERSION` |
| [预制物与特效](detail-prefabs.md) | 8 | `brush`、`cartographydesk`、`phonograph`、`glow_fx`、`advent` |
| [台词、界面与翻译](detail-strings.md) | 18 Lua ＋ 12 资源 | `RECORD_ADVENT`、`GAMESHARE`、`msgctxt` |
| 旧归档杂项 | 1 | `nul` |

## 资源、新增与删除

- **资源。** 27 对动态动画声明、30 套皮肤名与描述及 17 份角色台词见上述明细。11 份 PO 与 1 份 POT 已比较全部上下文、原文和译文字段，详见[本地化清单](detail-strings.md#本地化清单)。未逐句审译。
- **新增。** 三个新文件由皮肤定义直接引用，已计入预制物明细。独立 FX 页待建，现有宿主入口为[制图桌](../../reference/prefabs/cartographydesk.md)、[冰箱](../../reference/prefabs/icebox.md)、[火炬火焰变体](../../reference/prefabs/torchfire-variants.md)。
- **删除。** `raw/archive/build-26797476/scripts/nul` 为 0 字节旧归档杂项。旧 Lua 未见模块或组件按该名加载，无 Lua 删除或注册迁移。仅比较整个目录的工具会见到此删除。

## 审校范围

37 个 Lua 文件共 59 条静态核验，按脚本和注册数据走查旧序号解码、事件载荷、清肤、专服粒子分支及旧调用。未验证账号发放、平台服务、跨版本互联或实际显示。知识页迁移和独立检视另见[核验结果与限制](#核验结果与限制)。

## Wiki 沿用记录

### U27075228（2026-12-12）

沿用范围为[逐页清单](page-review.tsv)中 1,117 页行号平移与 128 页零平移，共 1,245 页。以本报告两份快照为准，`raw/archive/build-26797476/scripts` → `raw/current/scripts`（BUILD 26797476 → 27075228）。以迁移前的知识页为准，逐一配对 86,507 个 current 引用区间，6,270 个落在变化文件，5,370 个平移，内容不符 0。745 页的部分旧来源还需回查 `raw/archive/build-26474873/scripts`，842 条记录命中该档，2,080 处相关引文可定位。

- **共享依据。** 仅移动坐标或沿用同一位置的引文结合文件差异与消费方式判断。旧皮肤按名读取和旧序号解码分开查 [script-7](detail-scripts.md#script-7)，活动初值与实际覆盖分开查 [script-1](detail-scripts.md#script-1)，其他文案查[本地化清单](detail-strings.md#本地化清单)。同一文件有变动时不作整文件哈希等价处理。
- **筛查与复核。** 页内验证记录及未决标记初筛后，152 个精确信号反查命中 58 页，另列 54 页风险候选及 7 处上下文区间供定向复核，计数可重叠。1,245 页原有源码链接严格检查无错无警，转精审的 4 页终稿也已通过。人工排除、补查结果和其余验收范围查[核验结果与限制](#核验结果与限制)。
- **版本边界。** 265 页仅批量升版号，另 2 页随冰箱和火炬特效补写升版。926 页保留较早版本，52 页保留同号非标准写法。旧审阅与运行记录保留原版本，未将机械复核扩大为整页实机验证。

## 核验结果与限制

2026-12-12 完成定向复验。初检发现的两项 P2 和一项 P3 均已通过复验。以下统计仅适用于本次版本区间。

- **增量范围**　共核验 1,285 页。[沿用清单](page-review.tsv)列出其中 1,245 页，另有 36 页命中差异块、4 页存在历史漂移。后两组与平移组抽取的 4 页合计 44 页，见[定向复核依据](wiki-review.md)。
- **依赖判断**　152 个变化符号中有 13 个命中 58 页。合并筛查信号后定向复核 119 页。活动条件仍适用，刷子穿脱事件不改变其他装备的发送链，新增皮肤与特效没有覆盖示例使用的旧键。静态反查未穷尽动态依赖。
- **终稿校验**　1,285 篇知识页、15 份叶索引及 5 份更新文档共 90,479 处源码引用，严格检查无错误或警告。全库来源哈希 32,925 项一致。当前快照 4,098 个 Lua 文件均有来源登记，30 个新增皮肤均有对应正文和别名。
- **历史缺档**　全库严格检查另有 6 页的 184 处旧引文无法读取，其中 183 处需要 26148036，1 处需要 26335394。涉及 `childspawner`、`oldager`、`hideout`、`health`、`batspawner` 和 `pearldecorationscore`。保留原证据位置，未用新版替代。未运行游戏。
