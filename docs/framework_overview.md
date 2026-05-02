# PEControlAgent Framework Overview | 框架架构详解

> This document provides a detailed description of the PEControlAgent framework architecture, mathematical formulation, and CDOP-driven workflow.
>
> 本文档提供 PEControlAgent 框架架构、数学建模与 CDOP 驱动工作流的详细描述。

---

## Table of Contents | 目录

1. [Framework Overview | 框架概述](#1-framework-overview--框架概述)
2. [Mathematical Formulation | 数学建模](#2-mathematical-formulation--数学建模)
3. [Multi-Agent Architecture | 多智能体架构](#3-multi-agent-architecture--多智能体架构)
4. [CDOP-Driven Closed-Loop Workflow | CDOP 驱动闭环工作流](#4-cdop-driven-closed-loop-workflow--cdop-驱动闭环工作流)
5. [LLM-Driven Model Instantiation | LLM 驱动模型实例化](#5-llm-driven-model-instantiation--llm-驱动模型实例化)
6. [Dual-Layer Optimization | 双层优化](#6-dual-layer-optimization--双层优化)
7. [Verification and Safety Mechanism | 验证与安全机制](#7-verification-and-safety-mechanism--验证与安全机制)

---

## 1. Framework Overview | 框架概述

PEControlAgent addresses the fundamental challenge in power electronics controller design: the **mixed-variable optimization** problem where discrete control structures and continuous parameters are tightly coupled under strict hardware safety constraints. The framework leverages Large Language Models (LLMs) as a central cognitive engine to coordinate specialized agents through a structured Controller Design Optimization Procedure (CDOP).

PEControlAgent 解决了电力电子控制器设计中的核心挑战：**混合变量优化**问题——离散控制结构与连续参数在严格硬件安全约束下紧密耦合。框架利用大语言模型（LLM）作为核心认知引擎，通过结构化的控制器设计优化流程（CDOP）协调专业化智能体。

### Design Principles | 设计原则

| Principle | Description | 描述 |
|-----------|-------------|------|
| **Semantic-Numerical Coupling** | LLM reasoning remains connected to verification-driven simulation feedback at every update step | LLM 推理在每次更新步骤中均与验证驱动的仿真反馈保持关联 |
| **Verification-Driven** | No controller candidate is accepted without passing quantitative performance and safety checks | 未通过定量性能与安全检查的候选控制器不予接受 |
| **Traceability** | Every structural update, parameter refinement, and verification result is systematically recorded | 每次结构更新、参数优化与验证结果均被系统化记录 |
| **Decoupled Optimization** | Mixed-variable problem is decomposed into outer structural layer and inner parametric layer | 混合变量问题被分解为外层结构层与内层参数层 |

---

## 2. Mathematical Formulation | 数学建模

### 2.1 Converter Dynamics | 变换器动力学

The continuous-time model of the power electronics converter:

电力电子变换器的连续时间模型：

$$\dot{x}(t) = f\big(x(t),u(t);\rho\big), \quad y(t)=h\big(x(t);\rho\big)$$

where:
- $x(t)$ — state vector (state variables: inductor current, capacitor voltage, etc.)
- $u(t)$ — control input (duty ratio)
- $y(t)$ — measured output (output voltage)
- $\rho$ — physical parameter set (component values + varying operating conditions)

其中：
- $x(t)$ — 状态向量（状态变量：电感电流、电容电压等）
- $u(t)$ — 控制输入（占空比）
- $y(t)$ — 测量输出（输出电压）
- $\rho$ — 物理参数集（元件参数 + 变化的运行工况）

### 2.2 Design Task Definition | 设计任务定义

The overall controller synthesis task is defined by the tuple:

控制器合成任务由以下元组定义：

$$\mathcal{D} = \{G, M, \mathcal{T}, \Theta, \mathcal{W}\}$$

| Element | Symbol | Description | 描述 |
|---------|--------|-------------|------|
| Requirement Set | $G = \{r, \mathcal{B}, \mathcal{S}\}$ | Reference target $r$, performance bounds $\mathcal{B}$, safety constraints $\mathcal{S}$ | 参考目标 $r$、性能边界 $\mathcal{B}$、安全约束 $\mathcal{S}$ |
| Executable Model | $M$ | Parameterized Modelica simulation model | 参数化 Modelica 仿真模型 |
| Controller Structure Set | $\mathcal{T}$ | Discrete set of candidate control topologies | 候选控制拓扑的离散集合 |
| Parameter Domain | $\Theta$ | Continuous parameter space | 连续参数空间 |
| Operating Scenario Set | $\mathcal{W}$ | Set of operating conditions for evaluation | 用于评估的运行工况集合 |

### 2.3 Candidate Controller | 候选控制器

A candidate controller $p$ is a mixed-variable tuple:

候选控制器 $p$ 是混合变量元组：

$$p = (T, \theta), \quad T \in \mathcal{T},\; \theta \in \Theta_T$$

where $\Theta_T \subseteq \Theta$ is the feasible parameter space specific to structure $T$. The control policy is:

其中 $\Theta_T \subseteq \Theta$ 是结构 $T$ 特有的可行参数空间。控制策略为：

$$u(t) = \kappa(e(t); p)$$

where $e(t) = r(t) - y(t)$ is the tracking error under candidate controller $p$.

其中 $e(t) = r(t) - y(t)$ 为候选控制器 $p$ 下的跟踪误差。

### 2.4 Objective Function | 目标函数

The weighted cost function:

加权代价函数：

$$J(p) = \sum_{i=1}^{N_{\Phi}} w_i \Phi_i(p;s), \quad w_i \ge 0$$

where $\Phi_i(p;s)$ includes:
- **Overshoot** (超调量)
- **Integral Absolute Error (IAE)** (积分绝对误差)
- **Steady-state Error** (稳态误差)

The weights $w_i$ represent the engineering trade-off among dynamic response, regulation accuracy, and switching stress.

权重 $w_i$ 表示动态响应、调节精度与开关应力之间的工程权衡。

### 2.5 Constraint Set | 约束集

Strict physical constraints:

严格物理约束：

$$g_j(p;s) \le 0, \quad j = 1, \dots, m$$

These ensure:
- Closed-loop stability (闭环稳定性)
- Current/voltage bounds (电流/电压界限)
- Duty-ratio saturation limits (占空比饱和限制)

### 2.6 Mixed-Variable Optimization Statement | 混合变量优化问题

$$p_{\mathrm{opt}} = \arg\min_{p=(T, \theta)} J(p), \quad \text{s.t.} \quad g_j(p;s) \le 0,\;\forall j$$

> **Key Insight | 核心洞察**: The control structure $T$ acts as a discrete variable dictating the topology of the control logic, while $\theta$ is a continuous variable whose dimensionality dynamically changes based on the selected $T$. The strong nonlinear coupling between discrete structural choices and continuous gains renders conventional single-loop tuning ineffective.
>
> 控制结构 $T$ 作为离散变量决定控制逻辑的拓扑，而 $\theta$ 是连续变量，其维度随所选 $T$ 动态变化。离散结构选择与连续增益之间的强非线性耦合使得传统单环调参方法失效。

---

## 3. Multi-Agent Architecture | 多智能体架构

### 3.1 Agent Set Definition | 智能体集合定义

$$\mathcal{A} = \{A_{\text{Man}}, A_{\text{Obj}}, A_{\text{Mod}}, A_{\text{Alg}}, A_{\text{Ver}}\}$$

### 3.2 CDOP-Driven Synthesis Operator | CDOP 驱动合成算子

The automated synthesis process is abstracted as:

自动化合成过程被抽象为：

$$\mathcal{S}_{\text{CDOP}}(\mathcal{D} \mid \mathcal{A}) \rightarrow p_{\mathrm{opt}}$$

This mapping represents iterative execution of analysis, generation, and verification workflows for solving the mixed-variable optimization problem. The output is the synthesized controller $p_{\mathrm{opt}}$ that satisfies strict constraints and optimizes objective performance.

该映射表示为求解混合变量优化问题而进行的分析、生成与验证工作流的迭代执行。输出为满足严格约束并优化目标性能的合成控制器 $p_{\mathrm{opt}}$。

### 3.3 Agent Interaction Protocol | 智能体交互协议

```
Step ①: User Input ──────────▶ A_Man (Manager schedules task)
Step ②: A_Man ──────────────▶ A_Obj (Objective parsing: text → G)
Step ③: A_Obj ──────────────▶ A_Mod (Model construction begins)
Step ④: A_Mod ──────────────▶ M    (Executable Modelica model built)
Step ⑤: A_Alg (Outer) ──────▶ T    (Structure selection)
Step ⑥: A_Alg (Inner) ──────▶ θ    (Parameter refinement)
Step ⑦: A_Ver ──────────────▶ J(p) (Simulation evaluation)
Step ⑧: A_Ver ──────────────▶ A_Man (Performance feedback)
         ▲                         │
         └─────────────────────────┘
              Closed-Loop Feedback (闭环反馈)
```

---

## 4. CDOP-Driven Closed-Loop Workflow | CDOP 驱动闭环工作流

### 4.1 Phase I: Requirement Analysis | 阶段一：需求分析

The **Objective Agent** ($A_{\text{Obj}}$) processes natural language engineering specifications and extracts:

**目标智能体**（$A_{\text{Obj}}$）处理自然语言工程规范并提取：

| Extracted Element | From Natural Language | Example |
|-------------------|----------------------|---------|
| Reference target $r$ | "reference voltage = 100 V" | $r = 100\,\text{V}$ |
| Performance bounds $\mathcal{B}$ | "overshoot < 2%, steady-state error < 0.2 V" | $M_p < 2\%,\; e_{ss} < 0.2\,\text{V}$ |
| Safety constraints $\mathcal{S}$ | Implicit from hardware limits | Current, voltage, duty-ratio bounds |

### 4.2 Phase II: Model Construction | 阶段二：模型构建

The **Model Agent** ($A_{\text{Mod}}$) performs:

**模型智能体**（$A_{\text{Mod}}$）执行：

1. **Topology Identification** — LLM matches converter description to model template metadata
2. **Template Selection** — Selects most appropriate Modelica base model $M_{\text{base}}$
3. **Parameter Configuration** — Fills variable template set $\mathcal{P} = \{v_1, v_2, \dots, v_q\}$

### 4.3 Phase III: Controller Synthesis | 阶段三：控制器合成

The **Algorithm Agent** ($A_{\text{Alg}}$) executes dual-layer optimization:

**算法智能体**（$A_{\text{Alg}}$）执行双层优化：

- **Outer Layer**: Proposes candidate structure updates guided by LLM reasoning and historical feedback
- **Inner Layer**: Iteratively refines continuous parameters toward local optimum

### 4.4 Phase IV: Verification | 阶段四：验证

The **Verification Agent** ($A_{\text{Ver}}$) executes:

**验证智能体**（$A_{\text{Ver}}$）执行：

1. Time-domain simulation via FMU backend
2. Performance index computation ($J(p)$)
3. Strict constraint checking ($g_j(p;s) \le 0$)
4. Automatic correction trigger on constraint violation

---

## 5. LLM-Driven Model Instantiation | LLM 驱动模型实例化

### 5.1 Model Template Matching | 模型模板匹配

Given semantic input $Q$ from the objective agent, the LLM:

给定目标智能体的语义输入 $Q$，LLM：

1. Identifies converter topology from the engineering query
2. Matches understanding against template library metadata
3. Selects the most appropriate Modelica template $M_{\text{base}}$

### 5.2 Parameter Template Set | 参数模板集

Each template variable $v_i$ is a structured specification vector:

每个模板变量 $v_i$ 是结构化规范向量：

$$v_i = (\eta_i, \xi_i, c_i, d_i, u_i, [l_i, h_i])$$

| Field | Symbol | Description | 描述 |
|-------|--------|-------------|------|
| Name | $\eta_i$ | Parameter identifier | 参数标识符 |
| Description | $\xi_i$ | Natural-language description | 自然语言描述 |
| Category | $c_i$ | Parameter classification | 参数分类 |
| Default Value | $d_i$ | Pre-defined default | 预定义默认值 |
| Unit | $u_i$ | Physical unit | 物理单位 |
| Valid Range | $[l_i, h_i]$ | Lower and upper bounds | 上下界 |

### 5.3 Parameter Extraction and Synthesis | 参数提取与合成

The LLM re-evaluates the engineering query $Q$ through the variable template set $\mathcal{P}$:

LLM 通过变量模板集 $\mathcal{P}$ 重新评估工程查询 $Q$：

- **Explicitly specified parameters** — Values extracted from $Q$ and assigned directly
- **Unspecified parameters** — Pre-defined default values $d_i$ are preserved

This hybrid approach ensures complete model configuration while respecting user-specified values.

这种混合方法确保完整的模型配置，同时尊重用户指定的值。

---

## 6. Dual-Layer Optimization | 双层优化

### 6.1 Outer Layer: LLM-Driven Topology Exploration | 外层：LLM 驱动拓扑探索

The outer layer selects the optimal control structure. Performance of candidate structure $T$ is quantified by:

外层选择最优控制结构。候选结构 $T$ 的性能通过以下方式量化：

$$J_{\text{out}}(T) = \min_{\theta \in \Theta_T} J(T, \theta)$$

Using control domain knowledge and historical feedback, the LLM proposes:
- **Structure selection** — e.g., dual-loop PI, PI with anti-windup, PI with integral clamping
- **Architecture modifications** — e.g., adding anti-windup mechanism, integral clamping design

### 6.2 Inner Layer: Continuous Parameter Optimization | 内层：连续参数优化

For the selected structure $T$, the inner layer iteratively refines $\theta$:

对于选定的结构 $T$，内层迭代优化 $\theta$：

1. At iteration $N$, performance metrics are computed and fed back to the LLM
2. The LLM proposes updated parameters based on metrics and verification results
3. Process continues until local convergence is reached and all parameters remain within the feasible set

### 6.3 Convergence Behavior | 收敛行为

Experimental results demonstrate:
- **Cost reduction**: $J(p)$ decreases from 10.148 → 0.5588 in 6 iterations (Case II)
- **Structure evolution**: Standard dual-loop PI → Enhanced dual-loop PI with integral clamping and anti-windup
- **Dynamic weight adaptation**: Weights $w_i$ are autonomously adjusted based on constraint satisfaction status

---

## 7. Verification and Safety Mechanism | 验证与安全机制

### 7.1 Performance Evaluation | 性能评估

The verification agent evaluates:

验证智能体评估：

$$J(p) = \sum_{i=1}^{N_{\Phi}} w_i \Phi_i(p;s)$$

with indices including overshoot, integral absolute error, and steady-state error.

### 7.2 Constraint Verification | 约束验证

Strict physical constraints are verified:

验证严格物理约束：

$$g_j(p;s) \le 0, \quad \forall j, \; \forall s \in \mathcal{W}$$

Any violation triggers automatic correction via LLM-guided parameter or structure update.

任何违反都会通过 LLM 引导的参数或结构更新触发自动校正。

### 7.3 Dynamic Weight Adaptation | 动态权重自适应

The framework implements an intelligent weight adaptation strategy:

框架实现了智能权重自适应策略：

| Condition | Action | 动作 |
|-----------|--------|------|
| $\Phi_i$ violates target | **Increase** $w_i$ | **增大** $w_i$ |
| $\Phi_i$ satisfies target | **Maintain** $w_i$ | **保持** $w_i$ 不变 |

This prevents over-optimization of already-satisfied objectives and focuses computational effort on unmet specifications.

这防止了对已满足目标的过度优化，将计算精力集中在未满足的规范上。

### 7.4 Closed-Loop Self-Correction | 闭环自校正

The closed-loop mechanism enables the LLM to:
- Assess efficacy of proposed structural changes by comparing $J(p)$ values
- Evaluate impact of parameter-tuning guidance within the inner loop
- Adapt strategy across iterations toward the global optimum
- Maintain physical feasibility and adherence to operational safety bounds

闭环机制使 LLM 能够：
- 通过比较 $J(p)$ 值评估所提结构变更的有效性
- 评估内层循环中参数调节指导的影响
- 在迭代中调整策略趋向全局最优
- 保持物理可行性与运行安全边界的遵循

---

## Implementation Stack | 实现技术栈

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Multi-Agent Framework | AutoGen | Agent orchestration and communication |
| LLM Backend | Qwen 3.5 | Core cognitive reasoning engine |
| Simulation Engine | Modelica + FMU | High-fidelity converter simulation |
| Knowledge Support | RAG | External technical context retrieval |
| HIL Platform | dSPACE 1202 | Real-time control execution |
| Control Libraries | Dual-loop PID, PSO, ZN | Controller structure templates |

---

> **Next**: [Agent Specification](agent_specification.md) | [Getting Started](getting_started.md) | [Experimental Results](experimental_results.md)
