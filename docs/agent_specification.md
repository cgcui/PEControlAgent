# PEControlAgent Agent Specification | 智能体规范

> Detailed specification of the five specialized agents, their roles, functional descriptions, and interaction protocols within the CDOP-driven workflow.
>
> 五个专业化智能体的详细规范，包括角色、功能描述与 CDOP 驱动工作流中的交互协议。

---

## Table of Contents | 目录

1. [Agent Overview | 智能体概述](#1-agent-overview--智能体概述)
2. [Manager Agent ($A_{\text{Man}}$) | 管理智能体](#2-manager-agent-a_man--管理智能体)
3. [Objective Agent ($A_{\text{Obj}}$) | 目标智能体](#3-objective-agent-a_obj--目标智能体)
4. [Model Agent ($A_{\text{Mod}}$) | 模型智能体](#4-model-agent-a_mod--模型智能体)
5. [Algorithm Agent ($A_{\text{Alg}}$) | 算法智能体](#5-algorithm-agent-a_alg--算法智能体)
6. [Verification Agent ($A_{\text{Ver}}$) | 验证智能体](#6-verification-agent-a_ver--验证智能体)
7. [CDOP Execution Protocol | CDOP 执行协议](#7-cdop-execution-protocol--cdop-执行协议)
8. [Message Flow & Tool Integration | 消息流与工具集成](#8-message-flow--tool-integration--消息流与工具集成)

---

## 1. Agent Overview | 智能体概述

PEControlAgent employs five specialized agents coordinated by the CDOP:

PEControlAgent 采用由 CDOP 协调的五个专业化智能体：

```
┌─────────────────────────────────────────────────────────────────┐
│                    CDOP Coordination Layer                       │
│                    CDOP 协调层                                    │
│                                                                   │
│    ┌──────────┐                                                  │
│    │  A_Man   │ ◀── Scheduling & Process Control ──────────┐    │
│    │ Manager  │                                           │    │
│    └────┬─────┘                                           │    │
│         │                                                 │    │
│    ┌────▼─────┐     ┌──────────┐     ┌──────────┐        │    │
│    │  A_Obj   │────▶│  A_Mod   │────▶│  A_Alg   │        │    │
│    │ Objective│     │  Model   │     │ Algorithm │        │    │
│    └──────────┘     └──────────┘     └─────┬────┘        │    │
│                                            │              │    │
│                                       ┌────▼────┐        │    │
│                                       │  A_Ver  │────────┘    │
│                                       │Verification│          │
│                                       └─────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

| Agent | Symbol | Type | LLM Role | 实现类型 | LLM 角色 |
|-------|--------|------|----------|---------|---------|
| Manager | $A_{\text{Man}}$ | Script + LLM | Task scheduling, process orchestration | 脚本+LLM | 任务调度、流程编排 |
| Objective | $A_{\text{Obj}}$ | LLM-driven | Natural language → formal specification | LLM 驱动 | 自然语言→形式化规范 |
| Model | $A_{\text{Mod}}$ | Script + LLM | Topology matching, parameter extraction | 脚本+LLM | 拓扑匹配、参数提取 |
| Algorithm | $A_{\text{Alg}}$ | LLM-driven | Structure exploration, parameter tuning | LLM 驱动 | 结构探索、参数调节 |
| Verification | $A_{\text{Ver}}$ | Script | Simulation execution, constraint checking | 脚本 | 仿真执行、约束检查 |

---

## 2. Manager Agent ($A_{\text{Man}}$) | 管理智能体

### Role | 角色

The Manager Agent serves as the **central coordinator** of the entire CDOP workflow. It schedules tasks, manages the execution pipeline, and handles feedback routing.

管理智能体是整个 CDOP 工作流的**中央协调器**。它调度任务、管理执行流水线并处理反馈路由。

### Responsibilities | 职责

| Responsibility | Description | 描述 |
|----------------|-------------|------|
| Task Scheduling | Receives user input and initiates the CDOP pipeline | 接收用户输入并启动 CDOP 流水线 |
| Agent Coordination | Routes tasks to appropriate agents in sequence | 按序将任务路由到相应智能体 |
| Feedback Management | Processes verification results and triggers corrections | 处理验证结果并触发校正 |
| Termination Decision | Determines when synthesis converges or max iterations reached | 判定合成收敛或达到最大迭代次数 |

### Input/Output | 输入/输出

| Direction | Data | Description |
|-----------|------|-------------|
| **Input** | User prompt (natural language) | Engineering design specification |
| **Input** | Verification feedback from $A_{\text{Ver}}$ | Cost $J(p)$, constraint status |
| **Output** | Task delegation to agents | Structured commands to $A_{\text{Obj}}$, $A_{\text{Mod}}$, $A_{\text{Alg}}$ |
| **Output** | Synthesized controller $p_{\mathrm{opt}}$ | Final result to user |

### Decision Logic | 决策逻辑

```
RECEIVE user_prompt
  → DELEGATE to A_Obj for requirement parsing
  → DELEGATE to A_Mod for model construction
  → LOOP (max_iterations):
      → DELEGATE to A_Alg for controller update
      → DELEGATE to A_Ver for verification
      → IF all constraints satisfied AND cost converged:
          → BREAK (synthesis complete)
      → ELSE IF constraint violated:
          → TRIGGER correction via A_Alg
  → RETURN synthesized controller + design trace
```

---

## 3. Objective Agent ($A_{\text{Obj}}$) | 目标智能体

### Role | 角色

The Objective Agent **translates natural language engineering specifications** into the formal requirement set $G = \{r, \mathcal{B}, \mathcal{S}\}$.

目标智能体将自然语言工程规范**翻译**为形式化需求集 $G = \{r, \mathcal{B}, \mathcal{S}\}$。

### Responsibilities | 职责

| Responsibility | Description | 描述 |
|----------------|-------------|------|
| Reference Extraction | Parse reference targets from text (e.g., "100 V") | 从文本解析参考目标（如"100 V"） |
| Performance Bound Identification | Extract overshoot, error, and IAE limits | 提取超调、误差与 IAE 限制 |
| Safety Constraint Derivation | Infer hardware safety constraints from specifications | 从规范推导硬件安全约束 |
| Weight Initialization | Set initial weights $w_i$ for performance indices | 设定性能指标的初始权重 $w_i$ |

### Example Transformation | 变换示例

**Input (Natural Language)**:
```
Design a DC-DC boost converter controller for voltage regulation with:
- Input voltage = 50 V; reference voltage = 100 V
- Overshoot < 2%, steady-state error < 0.2 V, IAE < 0.5
- Power load step: 200 W → 300 W at t=0.3 s
```

**Output (Formal Specification)**:

| Element | Symbol | Extracted Value |
|---------|--------|-----------------|
| Reference target | $r$ | 100 V |
| Overshoot limit | $M_p \in \mathcal{B}$ | < 2% |
| Steady-state error limit | $e_{ss} \in \mathcal{B}$ | < 0.2 V |
| IAE limit | $I_{\text{ae}} \in \mathcal{B}$ | < 0.5 |
| Max current (derived) | $\in \mathcal{S}$ | From power specification |
| Duty ratio range | $\in \mathcal{S}$ | [0, 1] (physical saturation) |

---

## 4. Model Agent ($A_{\text{Mod}}$) | 模型智能体

### Role | 角色

The Model Agent **constructs executable Modelica simulation models** from natural language specifications by matching converter topology templates and configuring parameters.

模型智能体通过匹配变换器拓扑模板和配置参数，从自然语言规范**构建可执行的 Modelica 仿真模型**。

### Responsibilities | 职责

| Responsibility | Description | 描述 |
|----------------|-------------|------|
| Topology Identification | Identify converter type from engineering query | 从工程查询识别变换器类型 |
| Template Matching | Select appropriate Modelica base model $M_{\text{base}}$ | 选择合适的 Modelica 基础模型 $M_{\text{base}}$ |
| Parameter Extraction | Extract explicit parameter values from user query | 从用户查询提取显式参数值 |
| Default Assignment | Assign default values $d_i$ for unspecified parameters | 为未指定参数分配默认值 $d_i$ |
| Model Validation | Verify parameter consistency and physical plausibility | 验证参数一致性与物理合理性 |

### Parameter Template Set | 参数模板集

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

For the DC-DC Boost Converter template:

DC-DC 升压变换器模板：

| Variable $v_i$ | Name $\eta_i$ | Description $\xi_i$ | Default $d_i$ | Unit $u_i$ | Range $[l_i, h_i]$ |
|:-:|:-:|:-:|:-:|:-:|:-:|
| $v_1$ | `L` | Inductance | 1.0 | mH | [0.1, 10] mH |
| $v_2$ | `C` | Capacitance | 400.0 | μF | [50, 2000] μF |
| $v_3$ | `f_sw` | Switching frequency | 20.0 | kHz | [5, 100] kHz |
| $v_4$ | `V_in` | Input voltage | 48.0 | V | [10, 100] V |
| $v_5$ | `V_ref` | Reference voltage | 100.0 | V | [20, 400] V |

---

## 5. Algorithm Agent ($A_{\text{Alg}}$) | 算法智能体

### Role | 角色

The Algorithm Agent performs **dual-layer optimization** — jointly optimizing discrete controller structures (outer layer) and continuous parameters (inner layer).

算法智能体执行**双层优化**——联合优化离散控制器结构（外层）与连续参数（内层）。

### Responsibilities | 职责

| Responsibility | Layer | Description | 描述 |
|----------------|-------|-------------|------|
| Structure Proposal | Outer | Propose candidate control topology $T$ | 提出候选控制拓扑 $T$ |
| Architecture Modification | Outer | Suggest structural enhancements (anti-windup, clamping) | 建议结构增强（抗饱和、钳位） |
| Initial Parameter Assignment | Outer | Assign starting parameters for new structure | 为新结构分配初始参数 |
| Parameter Update | Inner | Refine continuous parameters $\theta$ based on feedback | 基于反馈优化连续参数 $\theta$ |
| Weight Adaptation | Inner | Dynamically adjust objective weights $w_i$ | 动态调整目标权重 $w_i$ |

### Controller Structure Library | 控制器结构库

| Structure ID | Topology | Parameters | Description | 描述 |
|:-:|:-:|:-:|:-:|:-:|
| `single_pi` | Single-loop PI | $K_p, K_i$ | Basic proportional-integral | 基本比例-积分 |
| `dual_loop_pi` | Dual-loop PI | $K_{p,v}, K_{i,v}, K_{p,i}, K_{i,i}$ | Voltage-current cascaded | 电压-电流级联 |
| `dual_loop_pi_aw` | Dual-loop PI + Anti-windup | $K_{p,v}, K_{i,v}, K_{p,i}, K_{i,i}, K_{aw}$ | With anti-windup | 含抗饱和 |
| `dual_loop_pi_aw_ic` | Dual-loop PI + AW + Integral Clamping | $K_{p,v}, K_{i,v}, K_{p,i}, K_{i,i}, K_{aw}, K_{ic}$ | Full enhancement | 完整增强 |

### Weight Adaptation Strategy | 权重自适应策略

The dynamic weight adaptation follows these rules:

动态权重自适应遵循以下规则：

| Condition | Action | 动作 |
|-----------|--------|------|
| $\Phi_i$ violates target | **Increase** weight $w_i$ | **增大** 权重 $w_i$ |
| $\Phi_i$ satisfies target | **Maintain** weight $w_i$ | **保持** 权重 $w_i$ 不变 |

This prevents over-optimization of already-satisfied objectives and focuses computational effort on unmet specifications.

这防止了对已满足目标的过度优化，将计算精力集中在未满足的规范上。

---

## 6. Verification Agent ($A_{\text{Ver}}$) | 验证智能体

### Role | 角色

The Verification Agent **executes time-domain simulation and evaluates** controller candidates against performance indices and strict physical constraints.

验证智能体**执行时域仿真并评估**候选控制器的性能指标与严格物理约束。

### Responsibilities | 职责

| Responsibility | Description | 描述 |
|----------------|-------------|------|
| Simulation Execution | Run FMU-based time-domain simulation | 运行基于 FMU 的时域仿真 |
| Performance Computation | Calculate $J(p)$ with overshoot, IAE, steady-state error | 计算含超调、IAE、稳态误差的 $J(p)$ |
| Constraint Checking | Verify $g_j(p;s) \le 0$ for all constraints | 验证所有约束 $g_j(p;s) \le 0$ |
| Result Formatting | Package verification results for feedback | 打包验证结果用于反馈 |

### Performance Metrics | 性能指标

| Metric | Symbol | Formula | Description |
|--------|--------|---------|-------------|
| Overshoot | $M_p$ | $\frac{y_{\max} - r}{r} \times 100\%$ | Maximum percentage deviation above reference |
| Steady-state Error | $e_{ss}$ | $|y(t_f) - r|$ | Absolute error at final time |
| Integral Absolute Error | $I_{\text{ae}}$ | $\int_0^{t_f} |e(t)| \, dt$ | Cumulative absolute tracking error |

### Verification Output | 验证输出

| Field | Description | 描述 |
|-------|-------------|------|
| Total cost $J(p)$ | Weighted sum of all performance indices | 所有性能指标的加权和 |
| Individual metrics $\Phi_i$ | Overshoot, IAE, steady-state error values | 超调、IAE、稳态误差值 |
| Constraint status $g_j$ | Pass/fail for each physical constraint | 每个物理约束的通过/违反状态 |
| Feasibility flag | Whether all constraints are satisfied | 是否所有约束均满足 |
| Time-series data | Simulation waveforms for feedback | 仿真波形用于反馈 |

---

## 7. CDOP Execution Protocol | CDOP 执行协议

### 7.1 Initialization Phase | 初始化阶段

```
1. A_Man receives user_prompt
2. A_Man delegates to A_Obj:
   - Input: user_prompt (natural language)
   - Output: requirement_set G
3. A_Man delegates to A_Mod:
   - Input: G + engineering_query Q
   - Output: executable_model M
4. A_Alg initializes:
   - Selects initial structure T_0 from library
   - Assigns initial parameters θ_0
   - Forms initial candidate p_0 = (T_0, θ_0)
```

### 7.2 Iterative Optimization Phase | 迭代优化阶段

```
FOR iteration k = 1, 2, ..., max_iterations:

    ┌─ Outer Layer (if triggered) ─────────────────┐
    │ A_Alg proposes structure update T_k           │
    │ based on accumulated performance history       │
    │ and LLM reasoning                             │
    │ Assigns initial θ_k for new structure          │
    └───────────────────────────────────────────────┘

    ┌─ Inner Layer ─────────────────────────────────┐
    │ WHILE not converged:                          │
    │   A_Alg updates parameters θ_k                │
    │   A_Ver simulates and evaluates J(p_k)        │
    │   A_Alg adapts weights w_i                    │
    │   IF J(p_k) converged: BREAK                  │
    └───────────────────────────────────────────────┘

    ┌─ Verification ────────────────────────────────┐
    │ A_Ver checks constraints g_j(p_k; s) ≤ 0     │
    │ IF constraint violated:                       │
    │   Trigger correction via A_Alg                │
    │   Continue inner-layer refinement             │
    └───────────────────────────────────────────────┘

    ┌─ Feedback ────────────────────────────────────┐
    │ A_Ver returns J(p_k) to A_Man                 │
    │ A_Man decides: continue or terminate           │
    │ IF converged: RETURN p_opt = p_k              │
    └───────────────────────────────────────────────┘
```

### 7.3 Termination Conditions | 终止条件

| Condition | Type | Description |
|-----------|------|-------------|
| Cost Convergence | Normal | $|J(p_k) - J(p_{k-1})| < \epsilon$ for consecutive iterations |
| All Constraints Met | Normal | $g_j(p_k;s) \le 0$ for all $j$ and all $s \in \mathcal{W}$ |
| Maximum Iterations | Fallback | $k \ge k_{\max}$ |
| Infeasible Design | Abort | No feasible candidate found after exhaustive search |

---

## 8. Message Flow & Tool Integration | 消息流与工具集成

### 8.1 Agent Message Flow | 智能体消息流

```
A_Man ──[task:parse]──────▶ A_Obj
A_Obj ──[result:G]───────▶ A_Man
A_Man ──[task:build]──────▶ A_Mod
A_Mod ──[result:M]───────▶ A_Man
A_Man ──[task:optimize]──▶ A_Alg
A_Alg ──[candidate:p]────▶ A_Ver
A_Ver ──[result:J(p)]───▶ A_Man
A_Man ──[feedback]───────▶ A_Alg  (if correction needed)
A_Man ──[result:p_opt]──▶ User   (if converged)
```

### 8.2 Tool Integration | 工具集成

| Tool | Accessible By | Purpose | 用途 |
|------|:-------------|---------|------|
| Modelica Model Library | A_Mod | Parameterized converter templates | 参数化变换器模板 |
| Control Algorithm Library | A_Alg | Reusable controller structures | 可重用控制器结构 |
| FMU Simulation Backend | A_Ver | Time-domain simulation execution | 时域仿真执行 |
| RAG Knowledge Module | A_Obj, A_Alg | External technical context | 外部技术上下文 |
| dSPACE Interface | A_Ver | Hardware-in-the-loop execution | 硬件在环执行 |

---

> **Related**: [Framework Overview](framework_overview.md) | [Experimental Results](experimental_results.md)
