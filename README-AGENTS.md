# 海外求职APP - 多 Agent 协作系统

## 系统概览

本项目采用多 Agent 协作架构，基于 Anthropic《Effective harnesses for long-running agents》文章设计。

```
用户 → CTO Agent → 产品Agent → 前端Agent + 后端Agent（并行）→ QA Agent → 上线
```

## 前置要求

- Node.js >= 18
- Claude Code 订阅（claude.ai/code）
- Git

## 安装 Claude Code

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

## 启动方式

### 方式1：启动 CTO Agent（推荐）

```bash
cd D:\A-code\employment-app

claude "你是这个海外求职APP项目的CTO Agent。
请先读取 CLAUDE.md 了解全局规则，
然后读取 .agents/cto-prompt.md 了解你的职责，
再读取 shared/progress.txt 了解当前状态。
然后开始编排：派发产品Agent先完成需求分析。
严格遵守 keep-working skill 的所有规范。"
```

### 方式2：直接启动单个 Agent（调试用）

```bash
# 只启动产品 Agent
claude "请读取 .agents/product-prompt.md 和 CLAUDE.md，然后开始工作"

# 只启动前端 Agent
claude "请读取 .agents/frontend-prompt.md 和 CLAUDE.md，然后开始工作"

# 只启动后端 Agent
claude "请读取 .agents/backend-prompt.md 和 CLAUDE.md，然后开始工作"

# 只启动 QA Agent
claude "请读取 .agents/qa-prompt.md 和 CLAUDE.md，然后开始工作"
```

## 项目文件结构

```
D:\A-code\employment-app\
├── CLAUDE.md                    ← 全局规则（所有 Agent 必须读）
├── README-AGENTS.md             ← 本文件
│
├── .agents/                     ← Agent 角色提示词
│   ├── cto-prompt.md            ← CTO 编排者
│   ├── product-prompt.md        ← 产品经理
│   ├── frontend-prompt.md       ← 前端开发
│   ├── backend-prompt.md        ← 后端开发
│   └── qa-prompt.md             ← 测试工程师
│
├── shared/                      ← Agent 间通信文件（共享状态）
│   ├── progress.txt             ← 跨 Agent 进度日志
│   ├── feature_list.json        ← 功能列表（验收标准）
│   ├── api_spec.json            ← 前后端接口契约
│   └── bugs.json                ← Bug 追踪列表
│
├── frontend/                    ← React Native 代码（前端 Agent 产出）
├── backend/                     ← Node.js 代码（后端 Agent 产出）
└── docs/
    ├── PRD.md                   ← 产品需求文档（产品 Agent 产出）
    └── effective-harnesses-for-long-running-agents.pdf ← 参考文章

```

## 工作流程图

```
阶段0: 初始化
  └─ CTO Agent 读取 progress.txt → 判断处于阶段0

阶段1: 需求分析  
  └─ CTO 派发 → Product Agent
     输出: PRD.md, feature_list.json, api_spec.json

阶段2: 并行开发（循环，每次一个功能）
  ├─ CTO 并行派发 → Frontend Agent（实现一个前端功能）
  └─ CTO 并行派发 → Backend Agent（实现一个后端功能）

阶段3: 测试验收
  └─ CTO 派发 → QA Agent
     输出: 更新 feature_list.json passes 字段，写入 bugs.json

阶段4: Bug 修复（循环）
  └─ CTO 读取 bugs.json → 分配给 Frontend/Backend Agent 修复

阶段5: 打包上线
  └─ CTO 触发 eas build --platform all
```

## 进度查看

```bash
# 查看整体进度
cat shared/progress.txt

# 查看功能完成情况
cat shared/feature_list.json | jq '[.[] | select(.passes == true)] | length'

# 查看未完成功能
cat shared/feature_list.json | jq '[.[] | select(.passes == false)] | length'

# 查看 Bug 列表
cat shared/bugs.json | jq '.[] | select(.status == "open")'
```

## 参考资料

- Anthropic 文章: docs/effective-harnesses-for-long-running-agents.pdf
- Keep-Working Skill: skills/keep-working/SKILL.md
- Claude Code 文档: https://platform.claude.com/docs/en/agent-sdk/overview
