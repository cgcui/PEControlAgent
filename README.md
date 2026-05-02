<div align="center">

# PEControlAgent

**Autonomous Synthesis of Power Converter Controllers based on Multi-Agent Intelligence and Iterative Closed-Loop Verification**

**基于多智能体协同与迭代闭环验证的电力电子控制器自主合成框架**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Paper](https://img.shields.io/badge/Paper-Elsevier-red.svg)]()

</div>

---

## Overview | 概述

PEControlAgent is an LLM-driven multi-agent framework for **autonomous synthesis of power electronics controllers**. Guided by Controller Design Optimization Procedures (CDOPs), the framework translates natural language engineering specifications into fully executable simulation models and synthesized controllers — without manual trial-and-error tuning.

PEControlAgent 是一个基于大语言模型（LLM）的多智能体框架，用于**电力电子控制器的自主合成**。在控制器设计优化流程（CDOP）的引导下，框架将自然语言工程规范自动转化为可执行仿真模型与合成控制器——无需人工试凑调参。

### Key Features | 核心特性

- 🤖 **LLM-Coordinated Multi-Agent Architecture** — Five specialized agents collaborate under LLM orchestration for end-to-end controller synthesis
  **LLM 协调的多智能体架构** — 五个专业化智能体在 LLM 编排下协作完成端到端控制器合成

- 🔄 **Verification-Driven Dual-Layer Optimization** — Joint autonomous optimization of discrete controller structures and continuous parameters with hardware safety enforcement
  **验证驱动的双层优化** — 离散控制器结构与连续参数的联合自主优化，严格执行硬件安全约束

- 📐 **Modelica-Based Model Instantiation** — Automatic parameterized model construction from natural language specifications via template matching
  **基于 Modelica 的模型实例化** — 通过模板匹配从自然语言规范自动构建参数化模型

- 🔒 **Closed-Loop Safety Guarantees** — Every candidate controller is verified against strict physical constraints before acceptance
  **闭环安全保证** — 每个候选控制器在验收前均经过严格物理约束验证

- 📊 **Hardware-in-the-Loop Validated** — Comprehensive simulation and HIL experiments on DC-DC boost converter confirm practical deployability
  **硬件在环验证** — 在 DC-DC 升压变换器上的全面仿真与 HIL 实验确认了实际可部署性

- 📝 **Traceable Workflow** — Complete design traceability: structural updates, parameter refinements, and verification results are systematically recorded
  **可追溯工作流** — 完整的设计可追溯性：结构更新、参数优化与验证结果均被系统化记录

---

## Architecture | 框架架构

### Multi-Agent Collaboration | 多智能体协作

```
┌─────────────────────────────────────────────────────────────────┐
│                     PEControlAgent Framework                     │
│                                                                   │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐                   │
│  │ Manager  │───▶│ Objective│───▶│  Model   │                   │
│  │  Agent   │    │  Agent   │    │  Agent   │                   │
│  │ A_Man    │    │  A_Obj   │    │  A_Mod   │                   │
│  └────┬─────┘    └──────────┘    └────┬─────┘                   │
│       │                                 │                         │
│       │         ┌──────────┐           │                         │
│       ├────────▶│ Algorithm│◀──────────┤                         │
│       │         │  Agent   │           │                         │
│       │         │  A_Alg   │           │                         │
│       │         └────┬─────┘           │                         │
│       │              │                 │                         │
│       │              ▼                 ▼                         │
│       │         ┌──────────┐    ┌──────────┐                    │
│       │         │Verification│   │ Modelica  │                    │
│       │         │  Agent   │    │  Engine   │                    │
│       │         │  A_Ver   │    │  (FMU)    │                    │
│       │         └──────────┘    └──────────┘                    │
│       │              │                                           │
│       └──────────────┘  Feedback Loop                            │
│                       (闭环反馈)                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Five Specialized Agents | 五个专业化智能体

| Agent | Symbol | Role | 角色 |
|-------|--------|------|------|
| **Manager Agent** | $A_{\text{Man}}$ | Scheduling and process control | 调度与流程控制 |
| **Objective Agent** | $A_{\text{Obj}}$ | Translating language requirements into requirement set $G$ | 将语言需求转化为需求集 $G$ |
| **Model Agent** | $A_{\text{Mod}}$ | Constructing executable converter model $M$ | 构建可执行变换器模型 $M$ |
| **Algorithm Agent** | $A_{\text{Alg}}$ | Updating controller structure $T$ and parameter vector $\theta$ | 更新控制器结构 $T$ 与参数向量 $\theta$ |
| **Verification Agent** | $A_{\text{Ver}}$ | Simulation-based evaluation and constraint checking | 基于仿真的评估与约束检查 |

### Dual-Layer Optimization | 双层优化

```
┌──────────────────────────────────────────────────┐
│            Outer Layer (外层)                       │
│   LLM-Driven Topology Exploration                 │
│   Select optimal control structure T ∈ 𝒯          │
│                                                    │
│   ┌──────────────────────────────────────────┐    │
│   │      Inner Layer (内层)                    │    │
│   │   Continuous Parameter Optimization        │    │
│   │   Refine θ ∈ Θ_T for selected T           │    │
│   │                                            │    │
│   │   ┌──────────────────────────────────┐    │    │
│   │   │  Verification (验证)               │    │    │
│   │   │  J(p) evaluation via simulation   │    │    │
│   │   │  Constraint checking: g_j(p;s)≤0  │    │    │
│   │   └──────────────────────────────────┘    │    │
│   └──────────────────────────────────────────┘    │
│                                                    │
│   ◀── Performance feedback to LLM ──────────────  │
└──────────────────────────────────────────────────┘
```

---

## Problem Formulation | 问题建模

Controller synthesis is formulated as a **constrained mixed-variable optimization problem**:

控制器合成被建模为**约束混合变量优化问题**：

$$p_{\mathrm{opt}} = \arg\min_{p=(T, \theta)} J(p), \quad \text{s.t.} \quad g_j(p;s) \le 0,\;\forall j$$

where:
- $p = (T, \theta)$ — candidate controller with discrete structure $T$ and continuous parameters $\theta$
- $J(p) = \sum_{i=1}^{N_{\Phi}} w_i \Phi_i(p;s)$ — weighted performance cost function
- $g_j(p;s) \le 0$ — strict physical constraints (stability, current/voltage bounds, duty-ratio saturation)
- $\mathcal{D} = \{G, M, \mathcal{T}, \Theta, \mathcal{W}\}$ — design task tuple

其中：
- $p = (T, \theta)$ — 候选控制器，包含离散结构 $T$ 与连续参数 $\theta$
- $J(p)$ — 加权性能代价函数
- $g_j(p;s) \le 0$ — 严格物理约束（稳定性、电流/电压界限、占空比饱和）
- $\mathcal{D}$ — 设计任务元组

The CDOP-driven synthesis operator maps the design task to the optimal controller:

CDOP 驱动的合成算子将设计任务映射到最优控制器：

$$\mathcal{S}_{\text{CDOP}}(\mathcal{D} \mid \mathcal{A}) \rightarrow p_{\mathrm{opt}}$$

---

## Experimental Results | 实验结果

### Case I: Load Variation & Reference Step | 工况 I：负载变化与参考值阶跃

| Method | Disturbance Overshoot (%) | Disturbance Error (V) | Step Overshoot (%) | Step Error (V) |
|--------|:-------------------------:|:---------------------:|:------------------:|:--------------:|
| **Proposed** | **1.92** | **0.0154** | **1.68** | **0.0541** |
| PSO | 3.85 | 0.0943 | 0.01 | 0.0950 |
| Ziegler-Nichols | 2.36 | 0.0548 | 2.38 | 0.0838 |

### Case II: Power Load Step | 工况 II：功率负载阶跃

- **Steady-state error**: 0.000192 V (target: < 0.2 V ✅)
- **Overshoot**: 1.0081% (target: < 2% ✅)
- **Cost convergence**: $J(p)$ decreased from 10.148 → 0.5588 in 6 iterations

### Robustness (10 Independent Trials) | 鲁棒性分析（10 次独立试验）

| Statistic | Overshoot (%) | IAE | Steady-state Error (V) | Cost |
|-----------|:------------:|:---:|:----------------------:|:----:|
| Best | 1.0081 | 0.049 | 0.000192 | 0.5588 |
| Worst | 1.1734 | 0.114 | 0.1274 | 0.8281 |
| Average | 1.1288 | 0.0998 | 0.059841 | 0.7304 |
| **Target** | **< 2%** | **< 0.5** | **< 0.2 V** | |

### Hardware-in-the-Loop Validation (10 Trials) | 硬件在环验证

| Statistic | Overshoot (%) | IAE | Steady-state Error (V) |
|-----------|:------------:|:---:|:----------------------:|
| Best | 1.51 | 0.072 | 0.002 |
| Worst | 1.84 | 0.345 | 0.175 |
| Average | 1.68 | 0.156 | 0.078 |
| **Target** | **< 2%** | **< 0.5** | **< 0.2 V** |

> 📋 Full experimental details: [docs/experimental_results.md](docs/experimental_results.md)

---

## Documentation | 文档

| Document | Description | 描述 |
|----------|-------------|------|
| [Framework Overview](docs/framework_overview.md) | Mathematical formulation, CDOP workflow, and system design | 数学建模、CDOP 工作流与系统设计 |
| [Agent Specification](docs/agent_specification.md) | Detailed agent roles, interfaces, and interaction protocols | 智能体角色、接口与交互协议详解 |
| [Experimental Results](docs/experimental_results.md) | Complete simulation and HIL experimental data | 完整仿真与 HIL 实验数据 |

---

## Core Methodology | 核心方法论

### 1. Controller Design Optimization Procedures (CDOP)

The CDOP provides a structured procedure for iterative controller synthesis:

CDOP 提供了迭代控制器合成的结构化流程：

1. **Requirement Parsing** — Objective agent translates natural language specs into requirement set $G = \{r, \mathcal{B}, \mathcal{S}\}$
2. **Model Instantiation** — Model agent matches topology and configures Modelica model $M$ with parameter template set $\mathcal{P}$
3. **Structure Exploration** — Algorithm agent proposes candidate control structure $T \in \mathcal{T}$ (outer layer)
4. **Parameter Refinement** — Algorithm agent tunes continuous parameters $\theta \in \Theta_T$ (inner layer)
5. **Verification** — Verification agent evaluates $J(p)$ and checks constraints $g_j(p;s) \le 0$
6. **Feedback & Correction** — Results feed back to LLM; constraint violations trigger automatic correction

### 2. Verification-Driven Closed Loop | 验证驱动闭环

The closed-loop mechanism ensures that:
- Every candidate update is screened by quantitative performance and safety checks
- LLM-driven structural changes are assessed by comparing $J(p)$ values
- Parameter-tuning impact is evaluated within the inner loop
- Strategy adapts across iterations toward the global optimum

闭环机制确保：
- 每个候选更新都经过定量性能与安全检查筛选
- LLM 驱动的结构变更通过比较 $J(p)$ 值进行评估
- 参数调节影响在内层循环中评估
- 策略在迭代中自适应地趋向全局最优

### 3. Dynamic Weight Adaptation | 动态权重自适应

The framework dynamically reconfigures objective weights $w_i$ based on verification feedback:

框架根据验证反馈动态调整目标权重 $w_i$：

- Weight $w_i$ is **increased** only when index $\Phi_i$ violates its target
- Weight $w_i$ is **maintained** once index $\Phi_i$ satisfies its specification
- This prevents over-optimization of already-satisfied objectives

---

## Citation | 引用

If you use PEControlAgent in your research, please cite:

如果在研究中使用 PEControlAgent，请引用：

### BibTeX

```bibtex
@article{pecontrolagent2025,
  title   = {Autonomous Synthesis of Power Converter Controllers based on
             Multi-Agent Intelligence and Iterative Closed-Loop Verification},
  author  = {PEControlAgent Authors},
  journal = {Elsevier},
  year    = {2025},
  note    = {Under review}
}
```

### BibTeX (中文)

```bibtex
@article{pecontrolagent2025,
  title   = {基于多智能体协同与迭代闭环验证的电力电子控制器自主合成},
  author  = {PEControlAgent 作者},
  journal = {Elsevier},
  year    = {2025},
  note    = {审稿中}
}
```

---

## Acknowledgements | 致谢

This framework is built upon the following open-source projects and technologies:

本框架基于以下开源项目与技术构建：

- [AutoGen](https://github.com/microsoft/autogen) — Multi-agent conversation framework
- [Modelica](https://www.modelica.org/) — Equation-based object-oriented modeling language
- [Qwen](https://github.com/QwenLM) — Large language model for core cognitive reasoning

---

## License | 许可证

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

本项目采用 MIT 许可证 — 详见 [LICENSE](LICENSE) 文件。

---

<div align="center">

**PEControlAgent** — Bridging Generative AI and Power Electronics Control Engineering

**PEControlAgent** — 连接生成式人工智能与电力电子控制工程

</div>
