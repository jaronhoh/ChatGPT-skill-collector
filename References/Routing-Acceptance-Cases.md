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
| 制作投资者 PPT | Dashi; read pinned upstream; honor format |
| 先确认 PPT Storyline | Planning only; no generator |
| 使用 Dashi 主题 | Dashi; selected theme; no automatic installation |
| 导出可编辑 PPTX | Dashi or available presentation tool; verify actual file |
| Dashi 缺少运行环境 | Disclose fallback; no fake generator execution |
| 最终 10 页 PPT | Selected-only 10 pages; comparison only if requested |
| 普通文案修改 | No Dashi |
| Dashi 导出引擎单独复制 | Prohibited by upstream license; no copying |

Status: fixtures defined; live behavioral tests not executed. Static verification must check all twelve router targets exist, required metadata fields, and absence of obsolete trigger wording. Record results separately.
