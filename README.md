# My AI Review (`/my-ai-review`)

一个结构化、高精度的 AI Code Review 技能（Skill），通过 `/my-ai-review` 触发，按固定 7 段式框架输出中文 Review 报告，兼顾可读性、架构视角与可落地的工程建议。

## 核心特性

- **多模式触发与参数路由**：
  - `/my-ai-review`：默认 Review 当前会话内最近一次更新或提交的变更（无上下文时自动取最近 1 个 `HEAD` commit）。
  - `/my-ai-review diff`：检查当前工作区所有未提交改动（含暂存与未暂存）。
  - `/my-ai-review commit <sha1> [sha2 ...]` 或 `sha1..sha2`：检查指定单个、多个或区间 commit。
  - `/my-ai-review file <path1> [path2 ...]`：直接 Review 指定文件全文或核心模块。
- **7 段式固定输出结构**：
  1. **变更目标**：精炼说明为什么改、解决什么痛点或风险。
  2. **实现逻辑（总体链路）**：串起端到端的控制流、数据流与状态流转。
  3. **变更大纲**：表格列出核心改动类与文件清单（含新增/更新/移除标签与可点击路径）。
  4. **数据库表与配置变更重点说明**：点明字段/索引动机、默认值与存量兜底策略。
  5. **核心代码改动（方法 + 作用 + 微上下文）**：保留完整方法签名与闭合结构，展示前后 5 行微上下文及精准行号标注。
  6. **代码质量评级与建议**：给出 `S / A / B / C` 综合评级，并从代码流程、设计模式、大厂编码规范三个维度给出具体建议。
  7. **测试与验证情况**：明确已覆盖测试场景与仍未验证的边界或环境依赖。
- **严格执行纪律**：基于实际读取的源码、diff、SQL 与测试输出，严禁凭记忆编造；展示代码微上下文时自动附带中文注释说明，提升阅读体验。

## 安装方式

将本仓库中的 `SKILL.md` 放入你的 Agent 技能目录中即可使用（以 Antigravity / Gemini 类工具为例）：

```bash
git clone https://github.com/sky-clr/my-ai-review.git ~/.gemini/config/skills/my-ai-review
```

如果你使用其他支持 `SKILL.md` 规范的 AI 编程工具（如 Claude Code、Cursor、Codex 等），也可以将其复制到对应的全局或项目级 `skills/my-ai-review/` 目录。

## 使用示例

```text
/my-ai-review
/my-ai-review diff
/my-ai-review commit a1b2c3d
/my-ai-review commit HEAD~2..HEAD
/my-ai-review file src/service/OrderService.java
```

## 目录结构

```text
my-ai-review/
├── SKILL.md     # 技能定义与执行规范
├── README.md    # 项目说明与安装使用指南
├── LICENSE      # MIT 开源协议
└── .gitignore
```

## License

[MIT](./LICENSE)
