# Handoff：品牌设计工坊（Brand Design Workshop）新包重封装

**交接日期：** 2026-12-15  
**执行方：** 本地 Agent  
**项目仓库：** https://github.com/shynloc/workbuddy-designbuddy  
**当前仓库默认分支：** `claude/gifted-einstein-7bl0yg`  
**目标产品名：** 品牌设计工坊  
**英文展示名：** Brand Design Workshop  
**历史名称：** DesignBuddy（仅用于历史追溯、兼容说明和审计记录）

---

## 0. 任务定义

将现有 DesignBuddy 项目重新包装为一个**全新的 WorkBuddy 市场产品包**，统一使用「品牌设计工坊」名称。此次按新包处理，重新检查元数据、包身份、构建产物、版本号、测试和发布证据。

这不是简单替换 README 中的字符串，也不是直接覆盖旧包。目标是形成一个可独立识别、可重复构建、可验收的新安装包。

**本地 Agent 的任务是检查、修改、构建和验证；未经负责人明确批准，不要上传市场、发布新版本、删除旧资产或覆盖旧安装包。**

## 1. 已确认事实

1. WorkBuddy 运营通知：2026-12-04 14:12:51，原技能「DesignBuddy 品牌设计系统」因名称不得含 buddy / workbuddy 相关词汇而被运营侧强制下架。
2. 通知说明：下架后市场无法搜索；不影响正在使用的用户。
3. 新展示名称已确定为：**品牌设计工坊**。
4. 英文展示名采用：**Brand Design Workshop**。
5. 历史资料确认 v1.0.0 是原商业版正式基线。
6. 存在 v1.0.1 审计与修复交接资料，但目前没有充分证据证明 v1.0.1 已正式发布。
7. 因此，新包版本不得直接宣称为原 v1.0.1 的正式发行版。新包版本号应结合实际代码、构建和测试结果确定，并在发布说明中明确它是新名称下的独立封装版本。

下架通知链接：
https://open.workbuddy.cn/skill/all?targetPartyId=psn_3mx2vfbp

## 2. 新产品命名规范

| 项目 | 目标值 |
|---|---|
| 中文展示名 | 品牌设计工坊 |
| 英文展示名 | Brand Design Workshop |
| 简短描述 | AI 驱动的品牌系统构建与设计规范编译工具 |
| 建议包文件名 | brand-design-workshop-<version>.zip |
| 建议新包内部 slug | brand-design-workshop |
| GitHub 仓库 | 当前暂为 shynloc/workbuddy-designbuddy，仓库 slug 尚未改名 |

### 命名要求

- WorkBuddy 市场中用户可见的名称、简介、Skill 标题、封面文字、示例、帮助文案和提交材料不得包含被禁用的 buddy / workbuddy 命名。
- 对外产品文案统一使用「品牌设计工坊」；需要英文时使用「Brand Design Workshop」。
- 技术文档可在历史迁移说明中提及旧名称，但不得将旧名称继续用作新产品展示名。
- 不要仅凭全局字符串替换就改动所有代码标识。先区分用户可见文案、包身份、内部模块名、历史记录、兼容层和测试夹具。

## 3. 必须执行的全仓审计

先在仓库根目录执行全量扫描，输出审计报告。至少覆盖：

- README、PRD、架构文档、CHANGELOG、发布清单、QA 文档；
- Skill 元数据、manifest、配置文件、入口说明；
- 包名、插件 ID、Skill ID、命令名、目录名、ZIP 文件名；
- 构建脚本、测试脚本、fixture、golden files、快照；
- 市场展示名称、简介、封面图、截图、示例输出；
- 安装、升级、卸载、激活、付费保护和自检逻辑；
- 所有引用旧仓库地址或旧包路径的地方。

建议检索词：
```bash
rg -n -i 'designbuddy|workbuddy|buddy' .
```

审计结果按以下四类标记，不要机械替换：

1. **MUST_RENAME**：新包对用户可见的展示名称、描述、资源文案、市场元数据。
2. **MUST_REKEY**：新包身份相关字段，例如 package slug、manifest ID、artifact 名称、安装包标识。必须先确认平台 ID 约束与安装兼容策略。
3. **KEEP_HISTORICAL**：旧版本发布记录、历史审计、旧通知、迁移说明、旧测试证据。
4. **REVIEW_COMPATIBILITY**：内部路径、命令、配置键、状态目录、数据目录、升级/卸载逻辑。不得未经分析直接改名。

完成后生成 `REBRAND_AUDIT.md`，逐项记录文件、旧值、新值、分类、修改状态和验证方法。

## 4. 新包身份与兼容性

此次按新包封装，但必须先厘清以下边界：

- 新包是否需要新的 Skill ID / package ID / manifest ID：检查 WorkBuddy 平台约束和原安装机制后再决定。
- 新包应使用独立的发行文件名和版本记录。
- 不得覆盖旧版 ZIP、旧版校验和、旧版发布清单或历史测试报告。
- 不得擅自迁移、清空或覆盖旧用户数据。
- 不得让新包卸载流程误删旧包数据。
- 若平台不允许同一用户并存两个 Skill，必须在交付说明中写清楚升级/迁移步骤。
- 如果新 ID 导致旧用户无法自动升级，应明确标注为新产品安装路径，不要声称无缝升级。
- 任何数据迁移都必须有备份、回滚方案和验证记录。

建议为新包建立独立的构建产物目录，例如：
`dist/brand-design-workshop/<version>/`

建议 ZIP：
`brand-design-workshop-<version>.zip`

以上为命名建议，需结合仓库实际构建脚本和平台包格式落地。

## 5. 产品功能边界

保留原产品核心能力，不因改名削弱功能：

- 品牌资料与现有资产输入；
- 用户设计偏好与确认决策；
- 结构化 Brand IR；
- Portable Design System（DESIGN.md、Design Tokens、Brand IR）；
- Brand Skill 生成；
- Preview 样例；
- Source Report（来源、推断、许可）；
- 安装前用户确认；
- QA、自检、校验和与可复现构建。

重点复核原 v1.0.1 审计问题是否已修复，包括但不限于：

- 付费包加壳后 selftest manifest 哈希不匹配；
- 平台 Skill 内容在磁盘上的保护边界；
- 空别名显示“也称：无”；
- deliver 目标目录不存在时的处理；
- 平台自定义模型能力状态是否被正确标注为 UNKNOWN / UNVERIFIED；
- 编译器源码、模板和其他商业资产是否按预期保护；
- 发布包与源代码构建结果的一致性。

不得把未验证的平台能力写成已支持。

## 6. 构建与测试要求

本地 Agent 必须：

1. 先备份当前工作区和重要构建产物。
2. 确认当前分支、工作区状态、最近提交和未提交修改。
3. 读取现有构建脚本，确认版本来源、输出目录和包结构。
4. 完成命名审计与必要修改。
5. 更新新产品元数据和用户可见文案。
6. 按新包身份生成独立构建产物。
7. 运行单元测试、QA、构建自检、manifest 校验、哈希校验。
8. 检查 ZIP 内容结构、入口文件、文件权限和意外泄露。
9. 对新包执行安装、激活、调用、卸载/重装测试；若需要真实 WorkBuddy 环境，明确标注未验证项。
10. 生成 SHA256、构建报告、测试报告和发布清单。

原仓库 README 中记录的历史命令包括：
```bash
python3 -m unittest discover -s tests/unit
python3 designbuddy-qa/scripts/designbuddy.py run-all --out /tmp/qa
python3 tools/build_release.py
python3 tools/build_commercial.py
```

先检查这些命令在当前代码中是否仍然有效，再运行。不要假定旧脚本会自动支持新包标识。

## 7. 交付物

请至少交付以下内容：

- `REBRAND_AUDIT.md`：全仓命名审计与处置记录；
- `HANDOFF_RESULT.md`：本次实际修改、未修改和风险说明；
- `dist/brand-design-workshop/<version>/brand-design-workshop-<version>.zip`：新包；
- `BUILD_REPORT.md`：构建环境、命令、结果、产物清单；
- `TEST_REPORT.md`：测试项、结果、失败项、未验证项；
- `SHA256SUMS`：交付包校验和；
- `RELEASE_CHECKLIST.md`：重新提交市场前检查清单；
- 若涉及数据或安装身份变化，另交付 `MIGRATION_GUIDE.md` 和回滚方案。

## 8. 市场重新提交前的人工确认

本地 Agent 不得自行执行市场发布。完成封装后，负责人确认：

- 新包展示名与市场文案合规；
- 新包身份与旧包的关系清晰；
- 付费用户权益和既有用户影响已评估；
- 安装/升级/迁移说明准确；
- 测试报告与校验和完整；
- 未验证项已明确披露。

**最终状态只能标记为以下之一：**
- `PACKAGED_NOT_PLATFORM_VERIFIED`
- `PLATFORM_VERIFIED_NOT_SUBMITTED`
- `SUBMITTED_PENDING_REVIEW`
- `PUBLISHED`

未经过真实平台验证，不得标记为 `PUBLISHED`。

## 9. 本地 Agent 执行原则

- 先备份，再修改。
- 先审计，再批量替换。
- 不覆盖旧发行资产。
- 不伪造测试结果或发布状态。
- 不擅自变更付费用户数据和安装身份。
- 对不确定的平台行为标记 UNKNOWN / UNVERIFIED。
- 只在本地完成封装与报告；市场提交、收费策略调整、删除旧资产等外部动作必须等待负责人明确授权。

**任务完成标准：** 新名称已在新包所有用户可见入口统一；新包身份与旧包边界明确；构建可复现；测试证据完整；交付文件齐备；所有未验证事项如实列出。
