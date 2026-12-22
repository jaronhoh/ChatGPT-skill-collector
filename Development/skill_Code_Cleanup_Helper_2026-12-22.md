---
name: code-cleanup-helper-adapter
description: 用户明确要求 Code Cleanup Helper 或基于证据的唯读 repository、Skill、release、规则漂移与技术债审计时，按需调用上游。
version: '1.0'
updated: '2026-12-22'
source_type: adapted
original_author: Hao0321 contributors
source_url: https://github.com/Hao0321/claude-skill-code-cleanup
source_status: upstream_verified_remote_adapter
source_audit_date: '2026-12-22'
upstream_version: '0.25.0'
upstream_commit: '3e0494689f94bea0e6b84eb39ec560405902cd1b'
license: MIT
---

# Code Cleanup Helper — Remote Adapter

## Trigger and routing
明确指定 Code Cleanup Helper、code-cleanup-helper，或明确要求含重复、命名、架构、版本/规则漂移、Skill、安全或交付物的证据式**唯读稽核**时加载。普通开发、笼统“审查代码”、只说“清理代码”、一般 GitHub 操作均不默认触发；这些任务维持原有路由。明确指定 Ponytail 走 Ponytail；明确指定 Cleanup 走本 Skill；两者都指定时先确定主导模式，不默认叠加。实际 GitHub/CI 故障恢复仍走 Recovery。

## Upstream and references
- 实际读取固定 SHA 的[完整 code-cleanup-helper/SKILL.md](https://raw.githubusercontent.com/Hao0321/claude-skill-code-cleanup/3e0494689f94bea0e6b84eb39ec560405902cd1b/code-cleanup-helper/SKILL.md)，按任务读取同 SHA 的 [references](https://github.com/Hao0321/claude-skill-code-cleanup/tree/3e0494689f94bea0e6b84eb39ec560405902cd1b/code-cleanup-helper/references)，如 mode-a、mode-b、config-and-report、security-and-release-hygiene、context-intake、topics/agent-workflow-audit 等；记录版本和实际路径。
- 其 run-benchmark-driven-rd 是**另一个 Skill**；本适配器不暗含 R&D 写入或 promotion 权限。
- 上游“SpaceX 首席工程师四条”为原作者记录的工程目标，不视为经独立核实的 SpaceX 官方政策，也不覆盖安全、用户授权、当前任务范围或系统指令。100× 性能与 50% 删除均是挑战目标，不是本项目的固定验收义务。
- 固定已审阅版本，不自动升级或加载私有规则。读取失败按根路由有限重试并报告。

## Local execution boundaries
- **唯读**：先检查范围、关键文件和配置，再输出可定位的发现与证据。严格区分 FAIL（有证据）、REVIEW（待判定）、NOT_CHECKED（未测）；不把零发现等同质量通过。
- 只有实际具备访问权限和完整运行依赖时才执行上游脚本；原版 Python 3.10+，部分检查需要 tiktoken，精确 Token 量测可能需要模型编码资料。工具在当前 Chat 中未安装不等于已经执行。不可用时依据实读源码进行有限手工审查并标出缺口。
- 不自动安装、创建或改写用户 repo、镜像文件、测试、hooks、配置、公开同步、release、发布、外部 API，也不扫描未授权工作目录。上游脚本是可选执行能力，不是 Chat 内置命令。
- 检查前记录目标、范围和版本；报告具体证据、可能的误报、未覆盖范围与必要下一步。隐私数据、凭证和本机路径不可写入公开报告。

## License
[上游 MIT License](https://github.com/Hao0321/claude-skill-code-cleanup/blob/3e0494689f94bea0e6b84eb39ec560405902cd1b/LICENSE)，不复制整个项目，遵守 AGENTS.md 和实际工具权限。
