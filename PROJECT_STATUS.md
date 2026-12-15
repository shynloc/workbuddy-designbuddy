# 品牌设计工坊｜项目状态

更新时间：2026-12-15

## 产品身份
- 当前对外名称：品牌设计工坊
- 英文展示名：Brand Design Workshop
- 历史名称：DesignBuddy
- GitHub 仓库暂沿用：shynloc/workbuddy-designbuddy（仓库 slug 未改）

## WorkBuddy 市场状态
- 2026-12-04 14:12:51：运营侧强制下架“DesignBuddy 品牌设计系统”。
- 通知原因：市场名称不得含 buddy / workbuddy 相关词汇，要求修改后重新提交。
- 下架影响：市场不可搜索；运营通知说明不影响已安装、正在使用的用户。
- 当前处理：确定新展示名称“品牌设计工坊”；已创建独立新包重封装交接，待本地 Agent 审计、修改、构建和验证。

## 版本状态
- v1.0.0：历史正式商业版本基线。
- v1.0.1：存在审计与修复交接记录；尚无证据证明已正式发布。
- 禁止将 v1.0.1 标记为正式发行版，直至找到正式包、发布记录及回归证据。

## 重新上架前检查
1. 检查市场名称、简介、封面、Skill 展示名称及其他用户可见文案，不出现 buddy / workbuddy 相关词汇。
2. 新包按独立产品包评估身份字段；先核实平台规则与旧用户兼容性，再决定是否使用新 Skill ID / package ID。禁止未经评估直接覆盖旧包或迁移旧用户数据。
3. 核实 v1.0.1 修复状态、构建产物、哈希与回归测试。
4. 完成 WorkBuddy 平台真实安装、激活、调用及付费用户路径验证。
5. 重新提交市场审核，并记录审核结果与正式上架版本。

## 资产与证据
- 历史仓库： https://github.com/shynloc/workbuddy-designbuddy
- 市场下架通知： https://open.workbuddy.cn/skill/all?targetPartyId=psn_3mx2vfbp
- 历史版本及审计材料保存在项目历史资料中；本文件不代表已核实所有 ZIP 或源码备份均完整。


## 新包重封装
- 交接文件：[HANDOFF_REBRAND.md](HANDOFF_REBRAND.md)
- 目标名称：品牌设计工坊（Brand Design Workshop）
- 目标包名建议：brand-design-workshop-<version>.zip
- 目标状态：先完成本地审计、独立构建和测试；未经负责人确认，不提交市场。
- GitHub 仓库 slug 当前仍为 workbuddy-designbuddy；本次已更新文档，尚未执行仓库重命名。
