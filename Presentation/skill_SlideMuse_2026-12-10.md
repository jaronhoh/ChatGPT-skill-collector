---
name: slidemuse-adapter
description: 明确指定 SlideMuse、视觉型图片 PPT 或图片/PDF 幻灯片可编辑还原时按需调用原版工作流。
version: '1.0'
updated: '2026-12-10'
source_type: adapted
original_author: 风清云影 (helloo1568)
source_url: https://github.com/helloo1568/slidemuse
source_status: upstream_verified_remote_adapter
source_audit_date: '2026-12-10'
upstream_version: '2.33.0'
upstream_commit: '93e3f0ec424329b1caca1f9c5f6078af24d445b8'
license: MIT
---

# SlideMuse — Remote Adapter

## Trigger
明确指定 SlideMuse、强调插画/完整视觉构图的 PPT（含 Keynote 风格），或要求将已有幻灯片图片、扫描 PDF、图片版 PPTX 还原为可编辑 PPTX 时加载。普通结构化 PPT 默认 Dashi；明确指定工具优先，不默认叠加两套生成流程。仅规划 Storyline/Storyboard 不启动生成器；普通修改已有可编辑 PPTX 不触发。

## Load upstream
- 实际读取[完整 SKILL.md](https://raw.githubusercontent.com/helloo1568/slidemuse/93e3f0ec424329b1caca1f9c5f6078af24d445b8/SKILL.md)，按任务读取同一 SHA 的 [references](https://github.com/helloo1568/slidemuse/tree/93e3f0ec424329b1caca1f9c5f6078af24d445b8/references)，包括 prompts、content-outline、style-options、page-spec、reconstruction、scene-format、editable-backend、pipeline 等适用原文。记录实际读取路径和版本，不以摘要代替。
- 锁定版本，不自动升级；读取失败遵循根路由有限重试并报告。无需复制整个仓库。

## Execution
- 先读取材料，确认受众、逐页内容、风格和交付格式；已确认或授权代定的事项不重复询问。用户要求先确认 Storyline 时不得提前生图。默认四套同代表页的六宫格风格预览，用户锁定风格或授权跳过时直接继续。目录页计入页数预算。
- 新材料按内容提炼、图片生成、逐页核对、图片版 PPTX、按需可编辑还原执行。已有图片/PDF 还原直接进入重建。保留 Page Spec、Scene 或 Manifest 对应事实源、真实数据及素材来源；不虚构生图记录、模型名或验收。
- 原版需要合法取得的完整 Skill、Python 3.10+、相应隔离依赖；新视觉页面需要实际授权的生图能力；真实渲染需要 PowerPoint 或 LibreOffice + Poppler 等适用环境。仅在实际授权及能力具备时运行 doctor、validate、produce、build、rebuild、audit、render 等对应流程，不自动安装或执行 hook。
- 本地适配不强制展示赞助广告或创建宿主 onboarding 标记。优先使用实际可用且已授权的宿主能力；外部生图/OCR/API、付费服务、材料外传或凭证配置须单独授权，不自动切换服务。
- 尊重用户要求的交付格式及可编辑程度；普通 PPT 文件默认 PPTX，明确要求可编辑时不能只交图片版。文字、简单形状、表格和可靠数据图表尽量原生化；复杂插画/照片可保留独立图片层，不能宣称全部元素可编辑。
- 核对逐页事实、数字、图表、页数、视觉一致性、实际渲染及编辑对象；保留已批准页面和有效检查，局部修改只返修受影响范围。无原版运行环境时可用实际可用的演示工具完成目标，明确未运行 SlideMuse 及未完成的检查；不得伪造原版生成或还原结果。

## License and boundaries
[MIT License](https://github.com/helloo1568/slidemuse/blob/93e3f0ec424329b1caca1f9c5f6078af24d445b8/LICENSE)；第三方素材及集成组件许可分别核实。不自动部署、不复制上游项目、不擅自上传材料。遵守实际工具权限与 AGENTS.md。
