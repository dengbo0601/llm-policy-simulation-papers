# LLM Policy Simulation Papers

面向 **LLM-based computational sociology / policy simulation** 的论文与项目清单。重点收录近年和最新方向：LLM agents、agent-based modeling、社会数字孪生、大规模人口仿真、政策干预评估、城市/公共健康/经济政策，以及仿真有效性验证。

> 更新日期：2026-06-09  
> 使用方式：GitHub 仓库首页直接浏览本表；如需网页版，启用 GitHub Pages 指向 `docs/` 目录。

## 重点结论

- 政策仿真的主线正在从“LLM agent 角色扮演”转向“真实人群校准 + 干预变量 + 反事实实验 + 外部指标验证”。
- 当前最贴政策场景的方向是平台治理、公共健康、应急管理、城市行为、税收与劳动供给。
- 方法论论文很重要：很多看似“社会涌现”的结果可能来自 prompt 控制、agent 知情、交互协议或记忆机制偏差。

## 快速入口

| 类别 | 优先阅读 |
|---|---|
| 政策仿真核心 | PolicySim; Social Digital Twins; LLM Economist; What Makes LLM Agent Simulations Useful for Policy Practice |
| 大规模平台 | AgentSociety; GenSim; SocioVerse; CitySim; AgentTorch / Large Population Models |
| 方法论与有效性 | PIMMUR; AI Agents Alone Are Not Yet Sufficient; SLALOM; LLM Social Simulations Are a Promising Research Method |
| 高校项目 | Stanford HAI/GSB/MAST; MIT AgentTorch/LPM; CMU PoliSim; Princeton/Chicago machine behavior and social simulation work |

## Curated List

| 年份 | 条目 | 主题 | 出处 | 链接 |
|---|---|---|---|---|
| 2026 | PolicySim: An LLM-Based Agent Social Simulation Sandbox for Proactive Policy Optimization | 平台治理、推荐/内容干预、政策优化、contextual bandit | arXiv | [link](https://arxiv.org/abs/2603.19649) |
| 2026 | LLM Powered Social Digital Twins: A Framework for Simulating Population Behavioral Response to Policy Interventions | 社会数字孪生、人口行为响应、公共政策反事实 | arXiv | [link](https://arxiv.org/abs/2601.06111) |
| 2025 | LLM Economist: Large Population Models and Mechanism Design in Multi-Agent Generative Simulacra | 税制、劳动供给、机制设计、福利评估 | arXiv | [link](https://arxiv.org/abs/2507.15815) |
| 2025 | What Makes LLM Agent Simulations Useful for Policy Practice? An Iterative Design Study in Emergency Preparedness | 应急管理、政策实践、13,000 agent、stakeholder-in-the-loop | arXiv / CMU | [link](https://arxiv.org/abs/2509.21868) |
| 2025 | Investigating Prosocial Behavior Theory in LLM Agents under Policy-Induced Inequities | 制度不平等、亲社会行为、公平惩罚、政策诱导差异 | arXiv | [link](https://arxiv.org/abs/2505.15857) |
| 2026 | LLM-Agent-based Social Simulation for Attitude Diffusion | 态度扩散、移民政策、舆论演化、小世界网络 | arXiv | [link](https://arxiv.org/abs/2604.03898) |
| 2025 | AgentSociety: A Parallelized Framework for Simulating Large-Scale LLM Agents with Realistic Environments and Interactions | 大规模社会仿真、真实环境反馈、并行 agent | ACL Industry Track | [link](https://aclanthology.org/2025.acl-industry.94/) |
| 2025 | GenSim: A General Social Simulation Platform with Large Language Model based Agents | 通用社会仿真平台、长期仿真、10 万 agent | NAACL Demo | [link](https://aclanthology.org/2025.naacl-demo.15/) |
| 2025 | SocioVerse: A World Model for Social Simulation Powered by LLM Agents and A Pool of 10 Million Real-World Users | 真实用户池、政治/新闻/经济社会动态、world model | arXiv | [link](https://arxiv.org/abs/2504.10157) |
| 2025 | CitySim: Modeling Urban Behaviors and City Dynamics with Large-Scale LLM-Driven Agent Simulation | 城市治理、居民日程、空间行为、拥挤度/地点热度 | arXiv | [link](https://arxiv.org/abs/2506.21805) |
| 2025 | Large Population Models | 百万级人口仿真、AgentTorch、政策干预前置测试 | arXiv / MIT Media Lab ecosystem | [link](https://arxiv.org/abs/2507.09901) |
| 2025 | On the Limits of Agency in Agent-Based Models | LLM archetypes、8.4M NYC agent、规模与行为复杂度权衡 | AAMAS 2025 / arXiv | [link](https://arxiv.org/abs/2409.10568) |
| 2025/2026 | The PIMMUR Principles: Ensuring Validity in Collective Behavior of LLM Societies | 仿真有效性、agent profile、interaction、memory、control、realism | arXiv | [link](https://arxiv.org/abs/2509.18052) |
| 2026 | AI Agents Alone Are Not (Yet) Sufficient for Social Simulation | 方法论批判、社会仿真边界、agent-only 局限 | arXiv | [link](https://arxiv.org/abs/2603.00113) |
| 2026 | SLALOM: Simulation Lifecycle Analysis via Longitudinal Observation Metrics for Social Simulation | 轨迹验证、longitudinal metrics、过程有效性 | arXiv | [link](https://arxiv.org/abs/2604.11466) |
| 2025 | LLM Social Simulations Are a Promising Research Method | 研究方法论、适用边界、context-rich prompting、fine-tuning | ICML 2025 / arXiv | [link](https://arxiv.org/abs/2504.02234) |
| 2026 | Worldlines in the Mean Field: LLM Social Simulation of a Real Town | 真实城镇、长期信念更新、mean-field conditioning、政策议题 | OpenReview / ACL ARR 2026 May submission | [link](https://openreview.net/forum?id=mv3FztEKyZ) |
| 2025 | AI Metropolis: Scaling Large Language Model-based Multi-Agent Simulation with Out-of-order Execution | LLM 多 agent 仿真调度、并行执行、性能加速 | MLSys 2025 / Stanford MAST | [link](https://mast.stanford.edu/pubs/ai_metropolis_scaling_large_language_model_based_multi_agent_simulation_with_out_of_order_execution/) |
| 2024/2025 | Generative Agent Simulations of 1,000 People | 真实访谈、人格/行为复现、人类行为模拟 | Stanford HAI | [link](https://hai.stanford.edu/policy/simulating-human-behavior-with-ai-agents?sf225800334=1) |
| 2025 | Simulating and Experimenting with Social Media Mobilization Using LLM Agents / LLM-SocioPol | 社交媒体动员、政治行为、投票干预、20,000 agent | Stanford GSB | [link](https://www.gsb.stanford.edu/insights/researchers-build-virtual-world-run-experiments-over-over) |
| 2026 | PoliSim Workshop | 政策仿真 workshop、HCI/AI/政策实践交叉 | CHI 2026 workshop | [link](https://polisim.net/) |
| 2025 | AgentTorch | 大规模可微 ABM 框架、Large Population Models 工程底座 | GitHub / MIT ecosystem | [link](https://github.com/AgentTorch/AgentTorch) |

## 主题索引

### 政策仿真与干预优化

- **PolicySim**：适合平台推荐、内容过滤、舆论极化、echo chamber 干预评估。
- **Social Digital Twins**：适合公共健康、交通、经济、环境政策的个体行为响应建模。
- **Policy Practice in Emergency Preparedness**：适合真实政策部门协作、应急演练、训练与基础设施规划。

### 大规模人口与社会仿真平台

- **AgentSociety / GenSim / SocioVerse / CitySim**：分别代表并行社会仿真、通用平台、真实用户池、城市行为建模。
- **AgentTorch / Large Population Models**：适合把 LLM 行为模型接入传统 ABM，并面向百万级人口做政策反事实。

### 方法论与有效性验证

- **PIMMUR**：检查 agent profiles、interaction、memory、control、unawareness、realism。
- **SLALOM**：不要只验证终局结果，要验证长期轨迹和过程指标。
- **AI Agents Alone Are Not Yet Sufficient**：提醒不要把 agent 角色扮演直接当成社会事实。

## 高校/实验室观察

| 高校 | 相关方向 | 代表链接 |
|---|---|---|
| Stanford | 人类行为模拟、政治动员、LLM 多 agent 加速 | [HAI](https://hai.stanford.edu/policy/simulating-human-behavior-with-ai-agents?sf225800334=1), [GSB LLM-SocioPol](https://www.gsb.stanford.edu/insights/researchers-build-virtual-world-run-experiments-over-over), [MAST AI Metropolis](https://mast.stanford.edu/pubs/ai_metropolis_scaling_large_language_model_based_multi_agent_simulation_with_out_of_order_execution/) |
| MIT | Large Population Models、AgentTorch、百万级 ABM、政策前置测试 | [AgentTorch](https://github.com/AgentTorch/AgentTorch), [Large Population Models](https://arxiv.org/abs/2507.09901), [On the Limits of Agency](https://arxiv.org/abs/2409.10568) |
| CMU | 政策实践、应急管理、useful simulation design、PoliSim | [Policy Practice paper](https://arxiv.org/abs/2509.21868), [PoliSim](https://polisim.net/) |
| Princeton / Berkeley / UChicago | machine behavior、人类行为模拟、persona validity、计算社会学方法论 | [LLM Social Simulations](https://arxiv.org/abs/2504.02234), [UChicago record](https://knowledge.uchicago.edu/record/15964) |

## 维护建议

- 新增论文时优先补充：年份、主题、出处、链接、是否有真实数据校准、是否有外部指标验证。
- 不建议只收“多 agent 聊天 demo”；优先收有政策变量、社会机制、真实数据或验证协议的工作。
- 适合继续扩展的字段：`domain`, `simulation_scale`, `validation`, `data_source`, `policy_levers`, `code`.
