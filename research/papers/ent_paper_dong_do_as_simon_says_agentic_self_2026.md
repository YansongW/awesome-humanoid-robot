---
$id: ent_paper_dong_do_as_simon_says_agentic_self_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots'
  zh: 'Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots'
  ko: 'Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots'
summary:
  en: 'We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents'' reasoning,
    tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced
    by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and
    (3) language-only recursive ...'
  zh: SIMON 是一个面向人形机器人的智能体式自改进运动合成框架，由 Runpei Dong、Xialin He、Saurabh Gupta 与 C. Karen Liu 提出。它以可编辑代码生成 50 Hz 全身运动程序，通过物理验证器
    HERO-S 执行并诊断失败，再以纯语言递归自改进将经验蒸馏为可迁移上下文，无需更新权重。在 1,856 个仿真场景中单次会话解决率达 98.4%，八次会话达 100.0%。
  ko: 'We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents'' reasoning,
    tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced
    by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and
    (3) language-only recursive ...'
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
- humanoid_robots
- motion_synthesis
- agentic_learning
- self_improvement
- sim_to_real
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.35514);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.35514 Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots'
  url: https://arxiv.org/abs/2612.35514
  date: '2026-12-21'
  accessed_at: '2026-12-28'
- id: src_002
  type: website
  title: Project page
  url: https://simon-agentic-humanoid.github.io/
  accessed_at: '2026-12-28'
---

## 概述

该工作探索通过自改进运动合成实现智能体式人形机器人学习，核心依托编码智能体的推理、工具使用与持续学习能力。其方法建立在三点认识之上：高自由度全身运动可由可编辑代码生成；将运动学参考与物理执行对比可暴露运动学—动力学失配；纯语言递归自改进能把经验证实的反思、工具与技能蒸馏为可迁移上下文，而无需权重更新。SIMON 据此编写 50 Hz 全身运动程序，经里程计感知的全局跟踪器 HERO-S 执行验证，诊断失败并蒸馏技能。从零开始、仅凭语言规格且无运动先验或行走策略，SIMON 在 1,856 个仿真场景中单次会话/组解决 98.4%，八次会话达 100.0%，优于学习型行走智能体（76.5%）与局部跟踪器（56.6%）。迁移上下文将首次尝试操作成功率从 34.7% 提升至 77.3%（孤立条件下为 20.7%）。

## 核心内容

### 问题背景
人形机器人全身运动学习通常依赖运动先验或预训练行走策略。本文研究智能体式人形机器人学习，利用编码智能体的推理、工具使用与持续学习能力，通过自改进运动合成来解决问题。

### 核心思路
方法基于三点洞察：
- 高自由度全身运动可由可编辑代码生成；
- 将运动学参考与物理执行进行对比，可揭示运动学—动力学失配；
- 纯语言递归自改进可将经验证实的反思、工具与技能蒸馏为可迁移上下文，且无需权重更新。

### 方法：SIMON
SIMON 以代码作为自改进运动合成的载体：编写 50 Hz 全身运动程序，通过物理验证器（里程计感知的全局跟踪器 HERO-S）执行，诊断失败并蒸馏技能。

### 实验设置与关键结果
- **从零开始的仿真场景**：仅凭语言规格、无运动先验与行走策略，SIMON 在 1,856 个仿真场景中单次会话/组解决 98.4%，八次会话达 100.0%；对比学习型行走智能体为 76.5%，局部跟踪器为 56.6%。
- **上下文迁移**：迁移上下文将首次尝试操作成功率从 34.7% 提升至 77.3%，孤立条件下为 20.7%。
- **公开基准（机载视觉、零示范、零权重更新）**：在 SIMPLE 布局上，SIMON 经 HERO-S 无智能体解决 89/90（在线为 90/90），对比 ATLAS 为 87/90，最佳 100 示范策略为 84/90；在 40 任务的 HumanoidDojo 上，在公开的低层控制条件下达到 48.3%（最佳 50 示范策略为 30.8%；默认起点下为 48.8%，GPT-6-Astra 为 4.8%）。

### 仿真之外的应用
- 将技能编译为无智能体生成器，产出约 600K 回合用于智能体式 sim-to-real，真实试验 53/60 成功；
- 在硬件上无需仿真运行，实现测试时 RGB-D 学习，覆盖六个两阶段任务（每任务 10 次试验达 60.0%；五个无任务先验的未见任务达 54.0%）；
- 回合修订使智能体式运动重定向提升 +2.1% 至 +4.8%。

### 结论
SIMON 表明，以代码为媒介、结合物理验证与语言递归自改进，可在不更新权重的前提下实现人形机器人全身运动合成与技能迁移，并延伸至 sim-to-real、硬件测试时学习与运动重定向等应用。

## Overview

We study agentic humanoid robot learning through self-improving motion synthesis, leveraging coding agents' reasoning, tool use, and continual learning. Our approach rests on three insights: (1) high-DoF whole-body motion can be produced by editable code, (2) comparing kinematic references with physical execution reveals kinematic-dynamic mismatches, and (3) language-only recursive self-improvement distills verified reflections, tools, and skills into transferable context without weight updates. We present SIMON, built on code as self-improving motion synthesis: it writes 50 Hz whole-body motion programs, executes them via a physical verifier (our odometry-aware global tracker HERO-S), diagnoses failures, and distills skills. From scratch, with language specifications and no motion priors or walking policy, SIMON solves 98.4% of 1,856 simulated scenes in one session/group (100.0% across eight), beating a learned-walking agent (76.5%) and a local tracker (56.6%). Transferred context lifts first-attempt manipulation success from 34.7% to 77.3% (vs. 20.7% isolated). On public benchmarks with onboard vision, zero demos, and zero weight updates, SIMON solves 89/90 SIMPLE layouts agent-free over HERO-S (90/90 online, vs. 87/90 ATLAS, 84/90 best 100-demo policy) and reaches 48.3% on 40-task HumanoidDojo under disclosed low-level control (vs. 30.8% best 50-demo policy; 48.8% vs. 4.8% GPT-6-Astra on default starts). Beyond simulation, SIMON enables three applications: compiling skills into an agent-free generator yields ~600K episodes for agentic sim-to-real (53/60 real trials); running on hardware without simulation enables test-time RGB-D learning across six two-stage tasks (60.0% over 10 trials/task; 54.0% on five unseen tasks without task priors); and rollout revision improves agentic motion retargeting by +2.1% to +4.8%.

## 参考
- https://arxiv.org/abs/2612.35514
- https://simon-agentic-humanoid.github.io/
