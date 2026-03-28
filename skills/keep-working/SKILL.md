---
name: keep-working
description: 长运行 Agent 持续工作规范。当用户要求"继续工作"、"keep going"、"持续推进"，或开始需要多轮完成的复杂项目时，必须激活此 skill，严格按照文中规程约束自身行为。
---

# Keep-Working Skill

> 基于 Anthropic 官方工程博客:
> **Effective harnesses for long-running agents**
> https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
> 文章已保存: `docs/effective-harnesses-for-long-running-agents.pdf`

---

## 核心问题

长运行 Agent 的根本挑战：每个新 session 开始时对之前发生的事情没有任何记忆。
Anthropic 识别出两种典型失败模式：

1. **过度一次性完成（One-shotting）**：试图一口气完成整个任务，导致 context 耗尽时留下半成品，下一个 session 需要猜测发生了什么。
2. **过早宣布完成**：看到部分进展就误以为任务完成。

---

## 两阶段执行框架

### 阶段一：初始化（首次 session 必须执行）

1. 建立环境脚手架
   - 创建 init.sh（一键启动开发服务器 + 基础测试脚本）
   - 创建 progress.txt 作为跨 session 进度日志
   - 执行初始 git commit 记录基线状态

2. 制定完整功能列表（使用 JSON，不用 Markdown）
   - 将高级需求拆解为具体可验证的功能点
   - 每个功能初始状态标注为 "passes": false

### 阶段二：持续工作（每个后续 session 严格按序执行）

#### Step 1 — 快速定位（Get Bearings）
- pwd：确认工作目录
- cat progress.txt：了解最近进展
- cat feature_list.json：查看功能列表
- git log --oneline -20：查看提交历史

#### Step 2 — 验证环境健康
- 运行 init.sh 启动开发服务器
- 执行基础端到端测试（模拟真实用户操作）
- 发现 bug 立即修复，不带 bug 开始新功能

#### Step 3 — 选择下一个功能
- 从 feature_list.json 选择最高优先级的未完成功能
- 每次只做一个功能

#### Step 4 — 增量实现 + 端到端测试
- 实现功能
- 用浏览器自动化等工具像真实用户一样测试（不只是 unit test / curl）

#### Step 5 — 清洁收尾（Clean Hand-off）
每个 session 结束前确认：
- 代码无重大 bug，可合并到主分支
- git commit 并附描述性 message
- 更新 progress.txt（写入本次摘要 + 下一步建议）
- 更新已完成功能状态：passes: true

---

## 核心约束（必须严格遵守）

1. 禁止一次性完成：任何复杂任务必须拆分为增量步骤
2. 先初始化：复杂项目开始前必须建立进度文件、功能列表和 git 基线
3. 持续记录：每个 session 必须在进度文件中留下清晰记录
4. 先检查再推进：开始新功能前必须验证现有功能正常
5. 端到端测试：用真实用户方式测试，不只做单元测试
6. 干净交接：每个 session 结束时必须处于可合并状态
7. 功能列表不可删减：只能将 passes 字段改为 true，禁止删除或修改功能定义
8. 频繁 commit：每完成一个功能点即 commit，附描述性 message

---

## 进度文件格式（progress.txt）

=== Session [日期时间] ===
目标：[本次 session 计划完成什么]

完成的工作：
- [工作项 1]
- [工作项 2]

当前状态：
- 功能 X：已完成并测试通过
- 功能 Y：进行中，完成了 [具体步骤]

下一个 session 建议从这里开始：
1. [具体下一步]

本次 Git commits：
- [hash] [message]

---

## 触发条件

此 skill 在以下情况自动激活：
- 用户说"继续"、"keep going"、"接着做"、"持续推进"
- 开始需要跨多个 context window 的复杂项目
- 在已有进度的项目上继续工作

---

## 参考资源

- 原文：https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- 快速入门：https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding
- Claude 4 提示指南：https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices
