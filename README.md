# 品牌设计工坊（Brand Design Workshop）

品牌设计工坊是一个专业的 **AI Brand System Builder & Compiler**。项目原名 **DesignBuddy**，因 WorkBuddy 市场运营侧于 2026-12-04 强制下架旧名称（名称不得包含 buddy / workbuddy 相关词汇），现统一使用“品牌设计工坊”作为产品展示名称。

它把品牌资料、现有资产、设计偏好和用户确认的决策编译成结构化的 **Brand IR**，再从 Brand IR 生成以下产出：

- 可在 WorkBuddy 中执行的 **Brand Skill**；
- 一套 **Portable Design System**（DESIGN.md、Design Tokens、Brand IR）；
- 用于验收的 **Preview 样例**；
- 记录来源、推断和许可的 **Source Report**。

生成的 Brand Skill 通过 WorkBuddy 原生能力安装，安装前需要用户确认。

## 当前项目状态（2026-12-15）

- **市场状态：已下架。** 2026-12-04 14:12:51，WorkBuddy 运营侧因名称规范强制下架“DesignBuddy 品牌设计系统”。下架后市场不可搜索；运营通知明确说明不影响已安装/正在使用的用户。
- **产品改名：** 对外名称调整为“品牌设计工坊”。后续重新提交前，应检查市场名称、简介、Skill 展示文案及所有可见元数据，避免残留 buddy / workbuddy 命名。
- **正式版本基线：v1.0.0。** 历史 QA 与发布资料确认该版本为当时商业版正式基线。
- **后续迭代：v1.0.1（审计/修复阶段）。** 历史资料中存在 v1.0.1 审计与修复交接记录；目前没有足够证据确认 v1.0.1 已完成正式发布，不应将其标记为正式发行版。
- **下一步：** 核查 v1.0.1 修复结果与可复现构建，完成新名称合规检查、回归测试和重新提交准备。

> 产品改名不代表内部代码、包名、Skill ID 或历史发行资产已同步改名。为兼容既有安装用户，内部标识与迁移策略应在单独验证后再调整。

## 快速开始（测试人员）

测试包与安装说明请以对应版本目录中的发布清单和 QA 指南为准。不要将历史 QA 候选包视为当前商业发行包。

## 开发者

```bash
python3 -m unittest discover -s tests/unit          # 单元测试
python3 designbuddy-qa/scripts/designbuddy.py run-all --out /tmp/qa   # 源码直接跑 QA（包结构必须保持两级：根目录/二级目录/文件）
python3 tools/build_release.py                       # QA 包：dist/v<版本>/（可复现）+ 本地证据
python3 tools/build_commercial.py                    # 商业包构建与验证（具体版本以脚本配置为准）
```

| 目录 | 内容 |
|---|---|
| `designbuddy-qa/` | Skill 本体（打包进 ZIP 的全部内容） |
| `tools/` | 构建与发布工具 |
| `tests/unit/` | 单元测试 |
| `qa/` | 测试指南、提示词、测试矩阵、实现状态、偏离说明、开放问题、变更记录、本地测试证据 |
| `dist/` | 各版本的安装包、夹具品牌包、校验和、发布说明 |
| `tests/probes/` | 第一轮平台探针（已被 QA 候选版取代，保留作参考） |

## 新包重封装

本项目已确定以「品牌设计工坊（Brand Design Workshop）」作为新产品名称，并按独立新包重新封装。执行要求、命名规范、兼容性边界、测试和交付清单见 [HANDOFF_REBRAND.md](HANDOFF_REBRAND.md)。该交接文件由本地 Agent 执行；市场提交前须经负责人确认。

## 文档

| 文档 | 内容 |
|---|---|
| [docs/DESIGNBUDDY_ARCHITECTURE_REVISION.md](docs/DESIGNBUDDY_ARCHITECTURE_REVISION.md) | 架构决策记录（R2），共 30 个主题 |
| [docs/PRD.md](docs/PRD.md) | 产品需求 |
| [docs/architecture.md](docs/architecture.md) | 技术架构与实现规格 |
| [docs/runtime-capabilities.md](docs/runtime-capabilities.md) | 平台能力台账（OFFICIAL / OBSERVED / UNVERIFIED） |
| [docs/open-questions.md](docs/open-questions.md) | 开放问题与待确认的产品决策 |
| [docs/validation-plan.md](docs/validation-plan.md) | 开发前验证用例 |
| [docs/PAID_SKILL_PROTECTION_VALIDATION.md](docs/PAID_SKILL_PROTECTION_VALIDATION.md) | 付费 Skill 保护验证 |
| [docs/runtime-validation-results.md](docs/runtime-validation-results.md) | 真机测试结果 |
| [tests/probes/PROBE_TEST_GUIDE.md](tests/probes/PROBE_TEST_GUIDE.md) | 第一轮 Probe 测试指南（含 ZIP） |

本项目沿用 [WB-OPDK](https://github.com/shynloc/workbuddy-open-platform-devkit) 的知识分级纪律。
