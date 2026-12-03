# 科研选题副驾（Research Topic Co-pilot）

用 Dify 搭建的一个科研选题工作流练习，尝试按“意图对齐 → 信息检索 → 生成提案”的步骤，结合用户的预算和硬件条件，把比较模糊的研究想法整理成可评估的开题提案。

[查看详细 PRD](./prd.md) · [Dify 工作流 DSL 文件](./workflow/research-topic-copilot.yml) · [MIT License](./LICENSE)

![科研选题工作流架构](./workflow_architecture.png)

## 设计思路

详细背景、用户旅程与评估指标写在 [prd.md](./prd.md) 里，核心做了三件事：

- **三步漏斗**：分为意图对齐（Gatekeeper）、情报侦察（Scout）和收敛输出（Convergence），把“发散调研”和“收敛定题”拆开。
- **资源约束过滤**：要求输入 `available_resources`（如预算上限、可用硬件），尽量提前拦掉脱离实际条件的方向。
- **状态码控制路由**：用 Python 节点解析模型输出的状态码并清洗 JSON，控制下一步走向，避免纯靠自然语言跑偏：
  - `INSUFFICIENT`：想法太泛，继续追问补充边界；
  - `CONFLICT`：和现有资源冲突，给出平替建议；
  - `READY`：意图和约束明确，进入 Tavily 检索补充文献信息；
  - `CONVERGE`：结合对话记忆识别用户已选定方向（例如“我选路径 2”），生成最终提案。

## 如何在 Dify 里运行

1. 准备 [Dify](https://dify.ai/) 账号，以及 LLM API Key（OpenAI 或 DeepSeek）和 [Tavily Search](https://tavily.com/) API Key。
2. 下载 [`workflow/research-topic-copilot.yml`](./workflow/research-topic-copilot.yml)，在 Dify 控制台选择「创建应用 → 导入 DSL 文件」。
3. 在 Gatekeeper / Convergence 节点配置模型，在 Scout Agent 节点填入 Tavily API Key，保存后即可调试。

---

维护者：[tian415](https://github.com/tian415) · 许可证：[MIT License](./LICENSE)
