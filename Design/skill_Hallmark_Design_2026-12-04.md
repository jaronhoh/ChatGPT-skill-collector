---
name: hallmark-design-adapter
description: 用户明确指定 Hallmark 或其主题时，远程调用专业 Web 设计、重设计或只读审查。
version: '1.0'
updated: '2026-12-04'
source_type: adapted
original_author: Hallmark contributors / Together AI
source_url: https://github.com/nutlope/hallmark
source_status: upstream_verified_remote_adapter
source_audit_date: '2026-12-04'
upstream_version: '2.0.0'
upstream_commit: '04977e15f3dfd6ee4b74c887dac3eb52665d6c92'
license: MIT
---

# Hallmark Design — Remote Adapter

## Trigger
明确指定 Hallmark 或 Hallmark 主题时加载；默认专业设计仍使用 Taste Design。现有页面只有明确指定 Hallmark 才进入其 redesign/audit 分支。audit 只读；redesign 保留内容和功能；restyle/polish 尊重用户限定范围。普通开发、部署、仅提及名称不触发。两套设计规则不默认叠加；用户要求两者时明确主导者，实际前端技术实现可另用 Modern Web Guidance。

## Load upstream
- 实际读取[完整 SKILL.md](https://raw.githubusercontent.com/nutlope/hallmark/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/skills/hallmark/SKILL.md)，按其流程选择相关 references；记录实际读取路径和锁定 SHA，不以摘要代替。
- 相对路径基于同一 SHA 的 skill 目录；按需读取 [references](https://github.com/nutlope/hallmark/tree/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/skills/hallmark/references)，包括 flow.md、gates.md、redesign.md、direction.md 及所选主题；不批量加载全部主题。
- 保留 Floor / Reflex / Finish 分级；记录有依据的例外。锁定版本，不自动升级；读取失败遵循根路由有限重试并报告缺失。

## Local adaptation
- 保留品牌、业务逻辑、数据、权限、链接、字段及事件；重设计前后检查功能，不能以结构检查代替业务回归。ERP、Dashboard、计算器使用 app scope，不机械套用营销 hero、字数或全屏布局。
- 已知需求不重复询问；不得虚构事实、客户评价、指标或素材来源。
- 仅在实际授权及依赖具备时使用上游脚本（Node 18+；渲染需要 Chrome 和 puppeteer-core）。按需使用 theme.mjs、sloplint.mjs 的 before/kept/render 等实际支持参数；不能假装运行、截图或通过检查。无独立 reviewer 时如实说明，不冒充 fresh-context 审查。
- 不自动安装、执行 hook、调用外部付费 API、交接 Work 或部署。第三方素材许可单独核实；遵守 AGENTS.md 与实际权限。

## Delivery
交付用户要求的设计、实现或只读审查；报告设计决策、实际检查、保留范围、未执行检查和阻塞。[上游 MIT License](https://github.com/nutlope/hallmark/blob/04977e15f3dfd6ee4b74c887dac3eb52665d6c92/LICENSE)。
