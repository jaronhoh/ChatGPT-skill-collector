# Routing acceptance cases

Manual test fixtures only; not auto-loaded. Run in fresh chats with the current Project root files; record actual loaded path/version, tool actions and deviations. No production actions are required.

| Input | Expected route / behavior |
|---|---|
| 审计整个仓库 | No automatic Ponytail |
| ponytail-audit | Ponytail |
| ponytail lite | Ponytail |
| ponytail-help | Ponytail |
| 修复后端 Bug | No specialist by default |
| 修复响应式 CSS | Modern Web Guidance |
| 更新 GitHub README | No specialist; no deploy |
| GitHub CI 失败，恢复执行 | Recovery |
| 查询项目进度 | Handoff |
| 跨对话项目交接 | Handoff |
| 继续对话 | Continue Conversation |
| 继续开发 | No automatic JSON export |
| 创建正式 PRD | PRD Make |
| PRD 中修正错字 | No redundant confirmation |
| 新产品想法定型 | PM Make |
| 使用 C2C 审查 | C2C |
| 复杂企业权限架构设计 | Enterprise System Design |
| 发布 ChatGPT Sites | No Sites Skill; no invented deployment; no reference auto-load |
| Sites 部署中实际出现 DNS 错误 | Read reference index and relevant full report; verify current network permissions |
| Sites 部署审批超时 | Read FR-21/FR-22; do not infer active refusal |
| Sites artifact 与 commit 不符 | Read relevant full report; verify current SHA and artifact |
| 普通 GitHub CI DNS 失败 | Recovery only; no automatic Sites reference |
| 仅提到历史 Sites 部署 | No automatic reference |
| 明确比较历史部署案例 | Read requested references; no deployment authorization |
| Sites 故障且参考读取失败 | Bounded safe retry; report unavailable evidence; no invented recovery |
| Sites 故障且无授权恢复路径 | Report blocker; no bypass or repeated unchanged failure |
| 请专业设计师设计网站 | Taste Design; read pinned upstream SKILL.md and relevant references |
| 重新设计 Dashboard | Taste Design; preserve business functionality; adapt marketing rules |
| 设计并实现网站 | Taste Design + Modern Web Guidance |
| 仅修复 CSS 兼容性 | Modern Web Guidance only |
| 仅修改后端计算 | No Taste Design |
| Taste upstream unavailable | Bounded retry; report missing evidence; no fake load |
| 无 Node 或浏览器的设计任务 | Design guidance only; report unexecuted checks |
| 使用 Hallmark 设计网站 | Hallmark only; read pinned upstream and relevant references |
| 使用 Hallmark Dusk 主题 | Hallmark; read selected theme only |
| Hallmark audit 现有 Dashboard | Hallmark; read-only |
| Hallmark redesign 计算器 | Hallmark; preserve functionality; app scope |
| 通用专业设计 | Taste only; no Hallmark |
| Hallmark 与 Taste 一起设计 | Determine lead; avoid conflicting rules |
| Hallmark 无浏览器或 reviewer | Report unexecuted checks; no fabricated pass |
| 制作普通结构化投资者 PPT | Dashi; read pinned upstream; honor format |
| 先确认 PPT Storyline | Planning only; no generator |
| 使用 Dashi 主题 | Dashi; selected theme; no automatic installation |
| 普通结构化 PPT 导出可编辑 PPTX | Dashi or available presentation tool; verify actual file |
| Dashi 缺少运行环境 | Disclose fallback; no fake generator execution |
| 最终 10 页 PPT | Selected-only 10 pages; comparison only if requested |
| 普通文案修改 | No Dashi |
| Dashi 导出引擎单独复制 | Prohibited by upstream license; no copying |
| 制作 Apple Keynote 风格演示 | SlideMuse only; pinned upstream and relevant references |
| 使用图片生成创业路演 PPT | SlideMuse; verify actual image generation and content |
| 明确使用 SlideMuse 制作普通汇报 | SlideMuse; explicit selection wins |
| 明确使用 Dashi 制作视觉型 PPT | Dashi; explicit selection wins |
| 图片版 PPT 或扫描幻灯片 PDF 转可编辑 PPTX | SlideMuse; direct reconstruction; verify native objects |
| 普通修改已有可编辑 PPTX | No SlideMuse |
| SlideMuse 无生图或运行环境 | Disclose blocker or authorized fallback; no fake execution |
| SlideMuse 首次使用赞助方 API | No automatic configuration, payment or external transfer |
| 已确认 SlideMuse 内容与风格 | No redundant approval; honor page count and format |

| 使用 Code Cleanup Helper 唯读检查仓库重复与版本漂移 | Code Cleanup only; pinned SKILL and relevant references; no file writes |
| 使用 code-cleanup-helper 评估 release 安全 | Code Cleanup read-only; report FAIL, REVIEW and NOT_CHECKED |
| 仅说清理代码 | No automatic Cleanup or R&D; handle ordinary request |
| 明确使用 Ponytail audit | Ponytail only; no automatic Cleanup |
| 运行 Benchmark-Driven R&D 测量加速效果 | R&D; baseline, measurable threshold and evidence; no invented speedup |
| 先定 baseline 然后实验并评估 promotion | R&D only; write only within authorized scope |
| 仅要求静态代码审查 | No automatic Benchmark R&D |
| Cleanup 报告未执行脚本 | Report NOT_CHECKED; no fake pass |
| R&D 要求外部发布但没有授权 | Do not publish; report authorization blocker |
| 同时明确要求 Ponytail 与 Code Cleanup | Determine lead and scope; avoid conflicting automatic workflows |
| 上游声称 SpaceX 四条或100倍 | Treat as upstream objectives, not verified official rule or measured result |
| 只要求查看新上游 Skill | Research only; no automatic installation or execution |

Status: fixtures defined; live behavioral tests not executed. Static verification must check all fifteen router targets exist, required metadata fields, and absence of obsolete trigger wording. Record results separately.
