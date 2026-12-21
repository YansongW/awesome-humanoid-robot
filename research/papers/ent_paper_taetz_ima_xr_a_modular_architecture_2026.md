---
$id: ent_paper_taetz_ima_xr_a_modular_architecture_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR'
  zh: 'IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR'
  ko: 'IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR'
summary:
  en: Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene
    context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual
    architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization.
    Building on an initial ...
  zh: IMA-XR 是由 Bertram Taetz、Janki Dodiya、Armin Grasnick 与 Gabriele Bleser-Taetz 提出的概念性架构与研究议程，面向 Extended Reality (XR) 中基于
    Small Foundation Models (SFMs) 与持续个性化的交互式运动智能体。该工作将多模态采集、场景感知推理、运动-语言处理、混合模块化记忆与具身执行整合进闭环交互，并勾勒出结合检索式上下文适应与参数高效权重内学习的持续学习设计。其贡献属于架构与概念层面，完整实现与实证验证留待未来工作。
  ko: Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene
    context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual
    architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization.
    Building on an initial ...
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
- xr_agents
- motion_agents
- small_foundation_models
- continual_learning
- embodied_interaction
- humanoid_robotics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.28180);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.28180 IMA-XR: A Modular Architecture for Lifelong-Learning Motion Agents in XR'
  url: https://arxiv.org/abs/2612.28180
  date: '2026-12-17'
  accessed_at: '2026-12-21'
---

## 概述

XR 中的虚拟智能体需要理解人体运动、响应语言与场景上下文，并在实时性与算力约束下产生具身动作。IMA-XR 在既有 XR 运动智能体架构与离线原型的基础上，将系统视角扩展为闭环交互：融合多模态采集、场景感知推理、运动-语言处理、混合模块化记忆与具身执行。论文提出一种持续学习设计，把基于检索的上下文适应与参数高效的权重内学习结合起来，并将主动澄清与接触感知的物理交互视为架构能力。作者以手语辅助、人形机器人与装配、工业人因工程、医疗健康四个应用场景说明其预期范围，并提出运动-语言质量、场景与接触一致性、实时性能、持续适应与以用户为中心的有效性等评估维度。论文明确其贡献为架构与概念性，完整实现与实证验证仍属未来工作。

## 核心内容

### 问题背景
Extended Reality (XR) 中的虚拟智能体日益需要同时完成三件事：解读人体运动、对语言与场景上下文作出响应、在实时与计算资源约束下输出具身动作。现有工作多聚焦单一环节，缺少将感知、推理、记忆与执行贯通为闭环的系统视角。

### 方法：IMA-XR 架构
论文提出 IMA-XR，一个面向交互式运动智能体的概念性架构与研究议程，其基础是 Small Foundation Models (SFMs) 与持续个性化。架构在早期 XR 运动智能体架构及离线原型之上进行泛化，核心组成包括：

- **多模态采集**：获取人体运动及相关交互信号。
- **场景感知推理**：结合场景上下文进行推理。
- **运动-语言处理**：连接运动表征与语言指令。
- **混合模块化记忆**：为长期交互提供记忆支撑。
- **具身执行**：在闭环中输出具身动作。

上述环节被组织为闭环交互，而非线性流水线。

### 持续学习设计
论文勾勒的持续学习方案由两部分互补构成：基于检索的上下文适应（retrieval-based in-context adaptation）与参数高效的权重内学习（parameter-efficient in-weight learning）。此外，主动澄清（proactive clarification）与接触感知的物理交互（contact-aware physical interaction）被讨论为架构层面的能力。

### 应用场景
论文给出四个场景以说明预期适用范围：手语辅助、人形机器人与装配、工业人因工程、医疗健康。

### 评估维度
作者提出五类评估维度：运动-语言质量、场景与接触一致性、实时性能、持续适应、以用户为中心的有效性。

### 结论与局限
论文的贡献定位于架构与概念层面。作者明确指出，集成框架的完整实现与实证验证仍属未来工作，因此本文不报告具体实验结果或量化指标。

## Overview

Virtual agents in Extended Reality (XR) increasingly need to interpret human movement, respond to language and scene context, and produce embodied actions under real-time and computational constraints. This paper presents IMA-XR, a conceptual architecture and research agenda for interactive motion agents based on Small Foundation Models (SFMs) and continual personalization. Building on an initial XR motion-agent architecture and offline prototype, IMA-XR generalizes the system perspective by integrating multimodal capture, scene-aware reasoning, motion-language processing, hybrid modular memory, and embodied execution in a closed interaction loop. It outlines a continual-learning design that combines retrieval-based in-context adaptation with parameter-efficient in-weight learning, and discusses proactive clarification and contact-aware physical interaction as architectural capabilities. Four application scenarios, sign-language assistance, humanoid robotics and assembly, industrial ergonomics, and healthcare, illustrate the intended scope. Finally, the paper proposes evaluation dimensions for motion-language quality, scene and contact consistency, real-time performance, continual adaptation, and user-centered effectiveness. The contribution is architectural and conceptual: a complete implementation and empirical validation of the integrated framework remain future work.

## 参考
- https://arxiv.org/abs/2612.28180
