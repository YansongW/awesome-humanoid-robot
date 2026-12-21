---
$id: ent_paper_li_targeted_reinforcement_learnin_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Targeted Reinforcement Learning via Agentic Programmatic Exploration
  zh: Targeted Reinforcement Learning via Agentic Programmatic Exploration
  ko: Targeted Reinforcement Learning via Agentic Programmatic Exploration
summary:
  en: Long-horizon robot tasks demand diverse skills. Equipping LLM-based coding agents with deep reinforcement learning (RL)
    could enable hybrid skill libraries that combine modular programs with end-to-end learned policies. However, we observe
    that agents can overestimate the effectiveness and necessity of RL, invoking it prematurely for overly difficult or trivial
    tasks, resulting in prolonged ...
  zh: EdgeRunner 是一个面向长时程机器人任务的智能体系统，由 Bowen Li、Ziyong Ma、Matteo Merler、Yichao Liang、Yifan Lin、Qianwei Wang、Sebastian Scherer、Ruwan
    Wickramarachchi 等人提出。它通过程序化探索来指导任务分解与强化学习（RL）的分配，避免 LLM 编码智能体过早调用 RL。系统先在预算内构建候选子 MDP 图，若未得到完整解，则对未解决的缺口排序并生成 RL 训练环境以学习端到端桥接策略，最终组合技能完成整个任务。
  ko: Long-horizon robot tasks demand diverse skills. Equipping LLM-based coding agents with deep reinforcement learning (RL)
    could enable hybrid skill libraries that combine modular programs with end-to-end learned policies. However, we observe
    that agents can overestimate the effectiveness and necessity of RL, invoking it prematurely for overly difficult or trivial
    tasks, resulting in prolonged ...
domains:
- 07_ai_models_algorithms
layers:
- intelligence
functional_roles:
- knowledge
- intelligence
theoretical_depth:
- system
tags:
- agentic_system
- reinforcement_learning
- programmatic_exploration
- humanoid_robot
- loco_manipulation
- sim_to_real
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.29497);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.29497 Targeted Reinforcement Learning via Agentic Programmatic Exploration
  url: https://arxiv.org/abs/2612.29497
  date: '2026-12-17'
  accessed_at: '2026-12-21'
---

## 概述

长时程机器人任务需要多样化的技能，将深度强化学习与基于 LLM 的编码智能体结合，有望构建由模块化程序与端到端学习策略组成的混合技能库。但作者观察到，智能体常常高估 RL 的有效性与必要性，在过于困难或过于简单的任务上过早调用 RL，导致训练时间被拉长。为此提出的 EdgeRunner 利用程序化探索来揭示任务结构，帮助智能体在决定使用 RL 之前修正初始判断。系统首先通过程序化探索构建候选子 MDP 图；若在预算内未出现完整解，智能体便对未解决的缺口进行排序，并生成 RL 训练环境来学习端到端桥接策略，最后组合所得技能执行完整任务。作者在桌面机械臂与 Unitree G1 人形机器人上的两个仿真任务中评估了该系统，其表现与人类专家相当或更优，并进一步展示了所学技能在长时程全身移动操作任务中的 sim-to-real 迁移。

## 核心内容

### 问题背景

长时程机器人任务要求智能体具备多样化的技能。一种有前景的思路是为基于 LLM 的编码智能体配备深度强化学习能力，从而构建混合技能库：既包含模块化的程序化技能，也包含端到端学习得到的策略。

然而作者观察到，这类智能体往往会高估 RL 的有效性与必要性：面对过于困难或过于简单的任务时过早调用 RL，造成训练时间显著延长。核心问题在于，智能体在投入 RL 之前缺乏对任务结构的充分认识。

### 方法：EdgeRunner

EdgeRunner 是一个智能体系统，其关键洞察是：合成并测试程序化技能能够揭示任务结构，从而帮助智能体在承诺使用 RL 之前修正最初的判断。

流程如下：

- **程序化探索构建子 MDP 图**：系统首先通过程序化探索构造候选子 MDP 的图结构。
- **缺口排序与 RL 分配**：如果在给定预算内没有出现完整解，智能体对尚未解决的缺口进行排序，并针对这些缺口生成 RL 训练环境，用于学习端到端的桥接策略。
- **技能组合执行**：将程序化技能与学习得到的桥接策略组合起来，执行完整任务。

### 实验设置

作者在两个仿真任务上评估 EdgeRunner，分别对应：

- 桌面机械臂（tabletop arm）
- Unitree G1 人形机器人

### 关键结果

- 在两个仿真任务上，EdgeRunner 达到与人类专家相当或更优的性能。
- 实验表明，程序化探索能够引导智能体聚焦于有针对性的 RL 子问题。
- 作者进一步展示了所学技能在长时程全身移动操作（whole-body loco-manipulation）任务中的 sim-to-real 迁移。

### 结论

程序化探索可作为 RL 分配的前置引导机制，帮助智能体识别任务结构、避免过早或过度使用 RL，从而在长时程机器人任务中以更聚焦的方式学习端到端桥接策略，并实现向真实世界的迁移。

## Overview

Long-horizon robot tasks demand diverse skills. Equipping LLM-based coding agents with deep reinforcement learning (RL) could enable hybrid skill libraries that combine modular programs with end-to-end learned policies. However, we observe that agents can overestimate the effectiveness and necessity of RL, invoking it prematurely for overly difficult or trivial tasks, resulting in prolonged training. We present EdgeRunner, an agentic system that uses programmatic exploration to inform task decomposition and RL allocation. Our key insight is that synthesizing and testing programmatic skills reveals task structure that helps agents revise their initial judgments before committing to RL. EdgeRunner first constructs a graph of candidate sub-MDPs through programmatic exploration. If no complete solution emerges within budget, the agent ranks unresolved gaps and generates RL training environments to learn end-to-end bridge policies. The resulting skills are composed to execute the full task. We evaluate EdgeRunner on two simulated tasks across a tabletop arm and a Unitree G1 humanoid, where it achieves performance comparable to or better than that achieved by a human expert. Our experiments show that programmatic exploration guides agents toward targeted RL subproblems. We further demonstrate sim-to-real transfer of the learned skills in a long-horizon whole-body loco-manipulation task.

## 参考
- https://arxiv.org/abs/2612.29497
