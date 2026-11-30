---
$id: ent_paper_hao_beyond_decoupled_control_rethi_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots'
  zh: 'Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots'
  ko: 'Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots'
summary:
  en: 'Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit
    decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they
    underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing
    this potential requires rethinking ...'
  zh: 该论文重新审视人形机器人全身导航问题，指出传统解耦式设计未能充分利用人形机器人感知、运动与物理交互紧密耦合的优势。作者提出 HumiAct 统一框架，将高层推理规划器与共享的视觉-语言-动作策略及全身控制器耦合，并引入 latent
    action guidance 从跨具身轨迹中蒸馏动作条件运动先验。基于 GR00T 构建的单一共享策略在直接导航、规划器引导导航、操作及导航与交互结合任务上均优于微调基线与单独训练专家，并在真实人形机器人上完成验证。
  ko: 'Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit
    decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they
    underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing
    this potential requires rethinking ...'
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
- humanoid_navigation
- whole_body_control
- vision_language_action
- latent_action_guidance
- cross_embodiment
- embodied_intelligence
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.37799);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.37799 Beyond Decoupled Control: Rethinking Whole-Body Navigation for Humanoid Robots'
  url: https://arxiv.org/abs/2611.37799
  date: '2026-11-27'
  accessed_at: '2026-11-30'
---

## 概述

人形机器人被视为通用具身智能的重要载体，但其导航系统大多沿用轮式与四足平台的解耦范式，模块化设计虽便于扩展优化，却未能发挥人形机器人感知、运动与物理交互紧耦合的独特优势。为此，作者重新审视全身人形导航，提出 HumiAct 统一框架，把高层推理规划器、共享视觉-语言-动作策略与全身控制器耦合起来，实现规划、运动与操作的协同。研究建立了覆盖异构数据集与物理仿真的训练评估生态，并采用配对路线协议；配对实验揭示出视觉依赖困境：相机反馈有助于保持路线，但仅改变图像外观就会因依赖场景特定线索而降低性能。作者引入 latent action guidance，从跨具身导航与操作轨迹中蒸馏动作条件运动先验到共享策略中，在不增加推理开销的前提下降低外观敏感性。基于 GR00T 的单一共享策略在直接导航、规划器引导导航、操作以及导航与物理交互结合的任务上均优于微调基线与单独训练的专家，并在真实人形机器人上通过导航与交互任务验证。

## 核心内容

### 问题背景

人形机器人有望成为通用具身智能的载体，但其导航系统在很大程度上继承了轮式与四足平台的解耦范式。这类模块化设计虽然支持可扩展的优化，却没有充分利用人形机器人的关键优势，即感知、运动与物理交互之间的紧密耦合。要释放这一潜力，需要重新思考导航与操作之间的传统分离。

### 方法

作者重新审视全身人形导航，提出 HumiAct 统一框架，其核心组成包括：

- 高层推理规划器；
- 共享的视觉-语言-动作策略；
- 全身控制器。

三者耦合以实现规划、运动与操作的协同。框架基于 GR00T 构建，采用单一共享策略而非分离的专用模块。

针对视觉依赖问题，作者引入 latent action guidance，从跨具身导航与操作轨迹中蒸馏动作条件运动先验并注入共享策略，从而降低对外观变化的敏感性，且不带来推理开销。

### 实验设置

作者建立了覆盖异构数据集与基于物理的仿真的训练与评估生态，并采用配对路线协议（paired-route protocols），即在相同路线上进行配对运行以对比分析。

### 关键结果

- 配对运行揭示出视觉依赖困境：相机反馈有助于人形机器人保持在路线上，但仅改变图像外观就会导致性能下降，原因是策略依赖场景特定线索。
- 基于 GR00T 的 HumiAct 单一共享策略在直接导航、规划器引导导航、操作以及导航与物理交互结合的任务上，均优于微调基线与单独训练的专家策略。
- 系统进一步在真实人形机器人上针对导航与交互任务完成验证。

### 结论

HumiAct 及其从数据到机器人的生态共同推动人形导航走向统一的全身智能。

## Overview

Humanoid robots hold promise for general-purpose embodied intelligence, yet their navigation systems largely inherit decoupled paradigms from wheeled and quadrupedal platforms. While such modular designs enable scalable optimization, they underexploit a key advantage of humanoids: the tight coupling of perception, locomotion, and physical interaction. Realizing this potential requires rethinking the conventional separation between navigation and manipulation. In this work, we revisit whole-body humanoid navigation and present HumiAct, a unified framework that couples a high-level reasoning planner with a shared vision-language-action policy and whole-body controller for coordinated planning, locomotion, and manipulation. We establish a training and evaluation ecosystem spanning heterogeneous datasets and physics-based simulation with paired-route protocols. Paired runs on the same routes reveal a vision dependence dilemma. Camera feedback helps the humanoid stay on course, yet changing image appearance alone degrades performance due to reliance on scene-specific cues. We introduce latent action guidance to distill action-conditioned motion priors from cross-embodiment navigation and manipulation trajectories into the shared policy, reducing appearance sensitivity without inference overhead. Built on GR00T, HumiAct's single shared policy outperforms fine-tuned baselines and separately trained specialists on direct navigation, planner-guided navigation, manipulation, and tasks that combine navigation with physical interaction. We further validate the system on a real humanoid across navigation and interaction tasks. Together, HumiAct and its data-to-robot ecosystem advance humanoid navigation toward unified whole-body intelligence.

## 参考
- https://arxiv.org/abs/2611.37799
