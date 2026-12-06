---
name: dashi-ppt-adapter
description: 明确制作演示文稿或指定 Dashi 时按需调用原版 PPT 工作流。
version: '1.0'
updated: '2026-12-06'
source_type: adapted
original_author: chuspeeism
source_url: https://github.com/chuspeeism/dashi-ppt-skill
source_status: upstream_verified_remote_adapter
source_audit_date: '2026-12-06'
upstream_version: '0.4.14'
upstream_commit: 'd2b75389ca056a3a8fb5b997b79a098acce0c189'
license: 'AGPL-3.0; export engine proprietary'
---

# Dashi PPT — Remote Adapter

## Trigger
明确制作 PPT、Pitch Deck、演示文稿或指定 Dashi 时加载。仅规划 Storyline/Storyboard、普通文案修改不启动生成器；尊重已确认的逐页内容及制作阶段。非网页设计任务不自动加载 Taste、Hallmark 或 Modern Web Guidance。

## Load upstream
- 实际读取[完整原版 SKILL.md](https://raw.githubusercontent.com/chuspeeism/dashi-ppt-skill/d2b75389ca056a3a8fb5b997b79a098acce0c189/skills/dashi-ppt/SKILL.md)，按需读取同一 SHA 的 [references](https://github.com/chuspeeism/dashi-ppt-skill/tree/d2b75389ca056a3a8fb5b997b79a098acce0c189/skills/dashi-ppt/references) 与 schema。记录路径及版本，不以摘要代替。
- 锁定审阅版本；不自动升级或执行静默版本检查。读取失败按根路由有限重试并报告。
- 原版 SKILL.md 与 options.md 存在选页唯一性、scaffold 和 props 回填规则差异；以当前主 SKILL.md、实际 schema 和生成器契约核实，不混用旧流程。

## Execution
- 先确认受众、叙事、页数、主题、媒体及交付格式；已确认项不重复询问。用户要求先确认 storyboard 时不得提前生成。
- 原版执行需要完整合法取得的 Skill、Node.js 20+、npm；导出需要 Chrome/Chromium/Edge。仅在实际环境、授权及依赖具备时执行；不自动安装或使用 latest。
- 保留 PageContentPack 单一事实源、schema v2、3 template + 1 bespoke、实际 layout 查询及校验。不得虚构数据、素材或验证结果。
- 最终交付尊重用户格式；普通 PPT 文件请求默认 PPTX，网页 PPT 才默认 HTML。最终成品按选定方案输出 N 页（selected-only），仅明确比较时输出 4N 页。不得将远程环境 localhost 当作用户可访问链接。
- 原版无法运行时，可用实际可用的演示文稿工具完成用户目标，明确说明未使用 Dashi 生成器、模板库或导出引擎；不得假称原版执行。遵守实际工具权限与交付要求。
- 验收实际文件、页数、内容、素材、可编辑性及可执行的视觉检查；原版执行须按其校验流程，未执行项如实报告。

## License and boundaries
主项目 [AGPL-3.0](https://github.com/chuspeeism/dashi-ppt-skill/blob/d2b75389ca056a3a8fb5b997b79a098acce0c189/LICENSE)；[导出引擎专有许可](https://github.com/chuspeeism/dashi-ppt-skill/blob/d2b75389ca056a3a8fb5b997b79a098acce0c189/skills/dashi-ppt/project/packages/html-deck-to-pptx/LICENSE) 仅允许作为原版 Skill 组成部分使用。不得单独提取、复制、修改或再分发引擎；不复制上游项目到 Collector。网络服务或分发须另行核实许可义务。不得自动部署、开放预览服务给外部网络或上传用户内容。
