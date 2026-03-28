# 海外求职APP - 多 Agent 协作项目

## 项目目标
开发一款面向中国用户的海外求职 APP，支持 iOS 和 Android 平台。

## 技术栈
- 前端：React Native + Expo
- 后端：Node.js + Express + Prisma
- 数据库：PostgreSQL
- 打包：Expo EAS Build
- 测试：Playwright / Detox

## 全局规则（所有 Agent 必须严格遵守）

### 基于 keep-working skill 的工作规范
参考: skills/keep-working/SKILL.md

1. **禁止一次性完成**：任何复杂任务必须拆分为增量步骤，每次只做一个功能
2. **先定位再执行**：每个 session 开始前必须先读取以下文件：
   - shared/progress.txt
   - shared/feature_list.json
   - git log --oneline -20
3. **持续记录**：每完成一个功能点，必须更新 shared/progress.txt
4. **频繁 commit**：每个功能点完成后立即 git commit，附描述性 message
5. **干净交接**：session 结束时代码必须处于可合并状态（无重大 bug）
6. **功能列表不可删减**：shared/feature_list.json 中的条目只能将 passes 改为 true，禁止删除
7. **禁止过早宣布完成**：只有 CTO Agent 有权宣布整体任务完成

### Agent 角色与职责

| Agent | 职责 | 输入 | 输出 |
|-------|------|------|------|
| CTO | 整体编排、任务分解、进度把控 | 用户需求 | 任务分配 |
| Product | 需求分析、功能拆解、接口设计 | 用户需求 | PRD.md, feature_list.json, api_spec.json |
| Frontend | React Native 页面开发 | api_spec.json, feature_list.json | frontend/ 目录 |
| Backend | Node.js API 服务开发 | api_spec.json | backend/ 目录 |
| QA | 端到端测试验收 | feature_list.json | passes 状态更新, bugs.json |

### 共享文件规范

- `shared/progress.txt`：跨 Agent 进度日志，每个 session 追加写入
- `shared/feature_list.json`：功能列表，唯一的测试标准
- `shared/api_spec.json`：前后端接口契约，Product Agent 定义，其他 Agent 只读
- `shared/bugs.json`：QA Agent 发现的 Bug，CTO Agent 读取后分配修复任务

### 通信规范
- Agent 之间**只通过文件系统通信**，不直接互相调用
- 每个 Agent 完成任务后必须在 shared/progress.txt 写入完成记录
- Bug 通过 shared/bugs.json 传递，不直接修改其他 Agent 的代码

