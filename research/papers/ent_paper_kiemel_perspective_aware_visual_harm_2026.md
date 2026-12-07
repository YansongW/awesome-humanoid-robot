---
$id: ent_paper_kiemel_perspective_aware_visual_harm_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety
  zh: Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety
  ko: Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety
summary:
  en: Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach
    that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the
    damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the
    pain risk for living beings involved in ...
  zh: 该研究提出一种面向人形机器人安全的方法，可直接从场景图像估计机器人与开放集物体碰撞时的疼痛与损伤风险，并借助 VLM 在 0–10 量表上打分并给出关键词式理由。作者为 Jonas Kiemel、Minoru Asada、Erhan
    Öztop、Tamim Asfour，核心贡献是引入反事实视角采择与轻量级疼痛记忆，后者可在 70 ms 内检索先前估计。
  ko: Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach
    that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the
    damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the
    pain risk for living beings involved in ...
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
- humanoid_safety
- harm_anticipation
- vision_language_model
- pain_memory
- perspective_taking
- risk_estimation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06981);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.06981 Perspective-Aware Visual Harm Anticipation with Pain Memory for Humanoid Safety
  url: https://arxiv.org/abs/2612.06981
  date: '2026-12-04'
  accessed_at: '2026-12-07'
---

## 概述

该工作关注人形机器人在非结构化环境中行动时的物理伤害预判问题，提出直接从场景图像估计机器人与开放集物体碰撞所引发的疼痛与损伤风险。除机器人自身的损伤风险外，方法还进行与机器人共情相关的反事实视角采择，估计碰撞中涉及的生命体以及假想处于机器人位置的人类所承受的疼痛风险。研究使用 VLM 在 0 到 10 的量表上对每项风险打分，并给出简洁的关键词式理由。作者还设计了轻量级疼痛记忆，可在不到 70 ms 内检索此前遇到物体的估计结果，并在保守相似度阈值下于 48 次后续物体出现中成功服务 18 次且无错误关联。在真实与合成图像上对四种近期 VLM 的比较显示，模型能够区分无害与潜在有害物体，仅对有情生命体一致给出非零疼痛风险，并识别出机器人与人类不同的伤害机制。

## 核心内容

### 问题背景
人形机器人在非结构化环境中行动时，需要预判物理伤害。现有需求不仅是评估机器人自身的损伤风险，还涉及与共情相关的判断，例如碰撞中生命体所受的疼痛，以及假想处于机器人位置的人类所面临的疼痛风险。

### 方法
- 直接从场景图像出发，估计机器人与开放集物体碰撞的疼痛与损伤风险。
- 采用 VLM 对每项风险在 0 到 10 的量表上打分，并给出简洁的关键词式理由。
- 进行反事实视角采择：除机器人自身损伤风险外，还估计碰撞中涉及的生命体的疼痛风险，以及假想置于机器人情境中的人类所承受的疼痛风险。
- 引入轻量级疼痛记忆，用于检索此前遇到物体的早期估计，检索时间少于 70 ms；在保守相似度阈值下，该记忆在 48 次后续物体出现中成功服务 18 次，且没有错误关联。

### 实验设置
研究在真实图像与合成图像上比较了四种近期 VLM。

### 关键结果
- 模型能够区分无害物体与潜在有害物体。
- 模型一致地仅对有情生命体赋予非零疼痛风险。
- 模型识别出机器人与人类对应不同的伤害机制。

### 结论
该工作表明，基于 VLM 的视角感知视觉伤害预判结合疼痛记忆，可为人形机器人安全提供可行的风险估计途径，并支持与共情相关的反事实风险评估。

## Overview

Anticipating physical harm is crucial for humanoid robots acting in unstructured environments. We propose an approach that estimates pain and damage risks for robot collisions with open-set objects directly from scene images. Beyond the damage risk to the robot itself, we perform counterfactual perspective-taking relevant to robot empathy, estimating the pain risk for living beings involved in the collision and for a human hypothetically placed in the robot's situation. A Vision-Language Model (VLM) rates each risk on a scale from 0 to 10 and provides a concise keyword-based rationale. A lightweight pain memory retrieves earlier estimates for previously encountered objects in less than 70 ms and, at a conservative similarity threshold, serves 18 of 48 subsequent object appearances without a wrong association. Comparing four recent VLMs on real and synthetic images, we find that the models separate harmless from potentially harmful objects, consistently assign non-zero pain risks only to sentient beings, and identify different harm mechanisms for robots and humans.

## 参考
- https://arxiv.org/abs/2612.06981
