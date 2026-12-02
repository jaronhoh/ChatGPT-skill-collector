---
name: taste-design-adapter
description: 专业 Web UI/UX 设计、视觉优化、重设计和设计审查时按需调用上游 Taste Skill。
version: '1.0'
updated: '2026-12-02'
source_type: adapted
original_author: Leonxlnx
source_url: https://github.com/Leonxlnx/taste-skill
source_status: upstream_verified_remote_adapter
source_audit_date: '2026-12-02'
upstream_version: '2.5.1'
upstream_commit: '952435f63acece7d2fcb4b4d3c1786c1c43603e0'
license: MIT
---

# Taste Design — Remote Adapter

## Trigger
用户明确要求专业网站/UI/UX 设计、视觉优化、重设计或设计审查（包括 Dashboard）。普通后端、纯技术 CSS 修复、GitHub 操作及部署不触发。纯设计不自动加载 Modern Web Guidance；实际前端实现或技术审查按根路由另行加载。

## Load upstream
- 必须实际读取[上游完整 SKILL.md](https://raw.githubusercontent.com/Leonxlnx/taste-skill/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md)，使用其业务分类、设计流程、验收清单及相关引用；不能仅凭本适配器或摘要声称已加载。
- 从同一 SHA 的 [references](https://github.com/Leonxlnx/taste-skill/tree/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/references) 按任务读取原文，遵循上游相关资料选择规则。无需复制整个仓库。记录实际读取路径及版本。
- 默认锁定已审阅版本；升级须核实上游变更与许可证，不自动升级。读取失败遵循根路由有限重试规则，报告缺失证据。

## Local adaptation
- 尊重用户品牌、实际内容、功能、数据、权限及现有技术栈；现有项目先了解界面和功能，不擅自删除或重写业务逻辑。
- 上游以公司营销网站为主。ERP、财务计算器、Dashboard 等业务应用优先信息密度、操作效率、可读性及无障碍；不强制全屏 section、装饰动画或营销页面结构。用户提供的真实联系资料及品牌色优先于上游演示限制。
- 仅在实际环境具备授权、Node 22+、兼容浏览器及所需上游资源时，才按原版使用 scripts/assets 与浏览器验收；不得假装安装、运行或通过检查。无执行环境时使用已读取设计规范并明确未执行的检查。上游 hooks 不会因读取 Markdown 自动生效。
- 不自动安装、不自动交接 Work、不触发部署；遵守根 AGENTS.md 及实际工具权限。素材许可单独核实，MIT 不自动覆盖第三方图片或图标。

## Delivery
按用户要求交付设计方案、审查意见或实际实现；报告设计决策、保留范围、实际验证及限制。上游原文与许可证保留在原仓库：[LICENSE](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/LICENSE)。
