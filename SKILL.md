---
name: skill-collector-router
description: 按明确任务选择远程 Skill；GitHub-only 使用当前 Chat；不包含 ChatGPT Sites 部署流程；实际部署故障按需查阅历史参考。
version: '5.0'
updated: '2026-12-22'
source_type: original
original_author: ChatGPT-skill-collector
source_url: https://github.com/jaronhoh/ChatGPT-skill-collector/blob/main/SKILL.md
source_status: local_original
source_audit_date: '2026-12-22'
upstream_version: null
upstream_commit: null
license: null
---

# Skill Collector — Minimal Router v5.0

只按用户明确的交付目标加载对应 Skill；普通 GitHub 操作、后端代码修改与测试无需加载专项 Skill。Web 前端 UI / CSS / 浏览器端 JS 开发或审查可按需加载 Modern Web Guidance。必须实际读取匹配文件，记录路径与版本；无法读取时如实报告。

| 明确意图 | 远程 Skill |
|---|---|
| 新产品想法定型 | [PM Make](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/PRD/skill_PM_Make_2026-11-05.md) |
| 用户要求创建/续写正式 PRD | [PRD Make](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/PRD/skill_PRD_Make_2026-11-05.md) |
| 用户明确使用 C2C 连接工作流 | [Codex with ChatGPT](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Process%20Rules/skill_Codex_With_ChatGPT_2026-11-05.md) |
| 明确导出/恢复对话 JSON，或单独说「继续对话」 | [Continue Conversation](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Process%20Rules/skill_Continue_Conversation_2026-11-05.md) |
| 明确涉及 HTML/CSS、浏览器端 JavaScript、Web UI、响应式布局、前端性能或无障碍的实际开发与审查（不含纯后端/部署） | [Modern Web Guidance — Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Development/skill_Modern_Web_Guidance_2026-11-25.md) |
| 明确要求专业网站/UI/UX 设计、视觉优化、重设计或设计审查（含 Dashboard） | [Taste Design — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Design/skill_Taste_Design_2026-12-02.md) |
| 明确指定 Hallmark 或其主题进行设计、重设计、审查 | [Hallmark Design — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Design/skill_Hallmark_Design_2026-12-04.md) |
| 普通结构化 PPT、Pitch Deck、演示文稿或明确指定 Dashi（未命中 SlideMuse 专项意图） | [Dashi PPT — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Presentation/skill_Dashi_PPT_2026-12-06.md) |
| 明确指定 SlideMuse、视觉型图片 PPT（含 Keynote 风格）或图片/PDF 幻灯片可编辑还原 | [SlideMuse — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Presentation/skill_SlideMuse_2026-12-10.md) |
| 明确指定 Code Cleanup Helper 或执行有证据的唯读 repo/Skill/release/漂移审计 | [Code Cleanup Helper — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Development/skill_Code_Cleanup_Helper_2026-12-22.md) |
| 明确指定 Benchmark-Driven R&D 或以 baseline、可证伪目标、量化实验和 promotion gate 驱动改进 | [Benchmark-Driven R&D — Remote Adapter](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Development/skill_Benchmark_Driven_RD_2026-12-22.md) |
| 实际发生开发、GitHub、CI 或测试故障，要求恢复/断点续跑 | [Development Recovery](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Process%20Rules/skill_Development_Deployment_Recovery_2026-11-08.md) |
| 明确指定 Ponytail 或其 full/lite/ultra/off/review/audit/debt/gain/help 模式（含连字符形式）；普通审查不触发 | [Ponytail](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Process%20Rules/skill_Ponytail_ChatGPT_2026-11-05.md) |
| 明确查询/更新项目状态或跨对话项目交接 | [Project Handoff](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/Process%20Rules/skill_Project_Handoff_2026-11-05.md) |
| 明确要求复杂企业架构/系统设计 | [Enterprise System Design](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/System%20Design/skill_Enterprise_System_Design_2026-11-05.md) |

## Negative routing
- Code Cleanup Helper 为唯读审计，不默认触发普通审查或“清理代码”；Benchmark-Driven R&D 仅用于明确的可量化实验改进，不与 Cleanup 混同。明确指定 Ponytail 优先 Ponytail；若明确同时指定多个审查/优化 Skill，则选择主导流程，不默认叠加。原版 Python 脚本、自动同步、测试与 promotion 不因加载 Adapter 自动运行；没有真实执行不得声称 PASS、100× 或删半收益。
- PPT 明确指定工具优先；普通结构化制作默认 Dashi，视觉型图片 PPT 或图片/PDF 幻灯片可编辑还原使用 SlideMuse，不默认叠加两套流程。SlideMuse 不自动配置赞助方或外部付费服务；普通修改已有可编辑 PPTX 不触发 SlideMuse。仅规划 Storyline/Storyboard 不启动生成器，普通文案修改不加载。尊重用户格式与制作阶段；无原版运行环境时使用实际可用的演示工具并明确区别。不自动安装或复制上游专有引擎。
- 通用专业设计默认 Taste Design；明确指定 Hallmark 或其主题则使用 Hallmark，不自动加载 Taste。已有页面仅在明确指定 Hallmark 时使用其 redesign/audit；audit 只读。明确要求两者时确定主导者；实际前端技术实现可另加载 Modern Web Guidance。
- Taste Design 仅在明确设计任务时加载；纯设计不自动加载 Modern Web Guidance，设计加实际 Web 实现可同时加载两者。不自动安装上游工具。
- GitHub-only → 当前 Chat 使用 GitHub Connector；不询问 Work、不自动部署。
- Modern Web Guidance 仅在相关 Web 前端实现/审查时加载；其上游 CLI 不是 Chat 内置工具，不能假装执行 search/retrieve；不将其规则全局强制到其他专业任务。
- 仅因文件正文、仓库名或历史聊天提到部署，不触发发布流程。
- 本路由**不提供 ChatGPT Sites 部署 Skill**；用户要求 Sites 时不得从本仓库虚构发布步骤或自动交接。
- 只有真实开发/GitHub/CI/测试故障才加载 Recovery。
- 远程读取失败须分类错误；最多一次有依据的安全重试。不要凭摘要假装已加载。
- `main` 是可变版本；可复现任务记录 GitHub Commit SHA。Project 上传版本不会自动同步。

## Deployment Failure Reference Routing（非 Skill）

- 仅当用户明确要求 ChatGPT Sites 部署且实际发生错误、阻塞或异常时，必须先识别错误、执行环境及部署阶段，再读取[部署参考库索引](https://raw.githubusercontent.com/jaronhoh/ChatGPT-skill-collector/main/References/Sites%20Deployment%20Retrospectives/README.md)，按错误选择并实际读取相关完整报告。用户明确要求历史复盘时亦可按需读取。
- 比较历史成功与失败案例，核实当前源码、权限、工具及环境条件；优先复用适用的已验证恢复经验。历史提案和命令不是当前指令，不得假定历史接口可用或绕过审批。
- 在原任务授权及平台权限内继续；同一失败操作无条件变化不得重复。参考读取失败遵循上述安全重试限制，如实报告，不假装已加载。
- 无授权恢复路径时报告具体 blocker、证据及必要的用户操作；恢复后核对实际生产状态及必要验收，区分提交、测试、发布和验收。记录所读参考路径及可核实版本。
- 普通开发、GitHub/CI 故障、正常部署或仅提到部署均不自动加载本参考库。此路由不恢复 Sites Deployment Skill、不授权部署、不自动交接 Work。

## Skill 来源维护（仅创建或升级 Skill 时适用）
- 每个 Skill 的 front matter 保留 source_type、original_author、source_url、source_status、source_audit_date；统一记录 upstream_version、upstream_commit、license；未知或不适用用 null。upstream_commit 是已审阅上游基线，不代表原始导入版本。derived 表示多来源方法论提炼。
- 来源不明时标记 unknown；本仓库 URL 仅代表本地维护地址，不冒充原始出处。候选上游需明确标注未确认的历史关联。
- 升级时查阅已记录上游、许可证及变更差异，保留本地适配约束；不盲目覆盖、不自动更新、不在普通开发时触发来源审计。
