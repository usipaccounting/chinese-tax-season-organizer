# 中文税季资料整理助手 | Chinese Tax Season Organizer

面向美国小企业和自雇人士的中文优先 AI Skill：整理季度估税资料、年末 1099/W-9 候选记录和中英双语会计师交接清单。帮助发现缺失资料与待确认事项，让 CPA/EA 更容易复核。

A Chinese-first agent skill for small-business tax-season organization: quarterly estimated-tax preparation, 1099/W-9 candidate records, and a bilingual accountant handoff.

## 能做什么
- 按税年、期间和业务类型整理收入、费用、已缴税款及资料来源；区分已确认、暂定和缺失。
- 整理供应商付款、W-9 状态、付款方式及可能重复记录，列出需要会计师确认的问题。
- 生成中文优先、可附英文说明的交接清单、待办和变更记录。

## 使用示例
在支持 Agent Skills 的工具中，按该工具的说明加载`skills/chinese-tax-season-organizer/` 下的 `SKILL.md`。也可手动将文件内容提供给助手，再提出任务。不同工具的发现和安装方式不同；本原型尚未经过实际平台安装测试。

示例提示：请帮我整理 2026 年季度估税资料，收入和费用尚未结账，联邦已缴税款有记录，州税款未知。列出缺失信息，并准备给会计师的中英交接清单。金额请用虚构数据测试。

## 边界与隐私
本 Skill 只整理资料，不提供税务意见，不判断申报资格或计算应缴税额，也不自动读取账户、申报、付款或发送。结果需要 CPA/EA 和用户复核。不要在提示中输入完整 SSN、EIN、银行账号或身份资料；使用代号及安全渠道与专业人士交换敏感文件。

## 状态与反馈
这是早期原型。已用虚构案例进行一次手动模拟，但安装兼容性、税务准确性及实际用户需求仍待验证。欢迎提出缺失信息、误判或使用体验方面的反馈；请不要提交真实敏感资料。

## 来源与许可
本作品改编自 Anthropic knowledge-work-plugins 的 tax-season-organizer：https://github.com/anthropics/knowledge-work-plugins/blob/main/small-business/skills/tax-season-organizer/SKILL.md
原项目采用 Apache License 2.0，本目录附有许可证。此版本改为中文优先，增加中英交接、隐私及缺失信息提示，并调整工作流程；不代表 Anthropic 认可本版本。

相关搜索：中文税务资料整理、美国小企业税季、季度估税资料、1099、W-9、CPA 交接、Chinese tax organizer、small business tax preparation、estimated tax、accountant handoff。