# AI Agent Evaluation Platform

> Portfolio demo · AI Agent 评测平台：指标、Trace 分析、质量报告（独立 Demo）

## 展示目标

- 评测数据集与 Golden 用例管理
- Agent 运行 Trace / 步骤可观测
- 多维度指标（任务成功率、工具调用、延迟、成本等）
- 可读的质量报告（JSON + Markdown 摘要）

## 技术栈（规划）

| 类别 | 选型 |
|------|------|
| 语言 | Python 3.11+ |
| 执行 | pytest / 自定义 runner |
| 报告 | JSON schema + Markdown 复盘 |
| 可选 | LLM-as-Judge 插件位（Demo 可用规则 Mock） |

## 目录结构

```text
ai-agent-evaluation-platform/
├── datasets/           # 评测集（场景、输入、期望）
├── evaluators/         # 指标与 Judge 实现
├── runners/            # 执行 Agent / Mock Agent
├── reports/            # 运行结果（生成物）
├── schemas/            # 报告与 Trace JSON Schema
├── docs/               # 架构与指标说明
└── pyproject.toml
```

## 快速开始（Demo 开发完成后）

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -e ".[dev]"
python -m runners.smoke
```

## 路线图

- [ ] 定义最小 Trace 与 Summary JSON Schema
- [ ] 1 个 Mock Agent + 3 条 Golden 场景
- [ ] 输出示例报告与 `docs/metrics.md`
- [ ] README 嵌入报告截图

## License

MIT