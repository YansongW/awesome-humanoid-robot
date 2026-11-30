---
$id: ent_paper_wei_dexhlm_an_egocentric_dexterous_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction'
  zh: 'DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction'
  ko: 'DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction'
summary:
  en: Humanoid whole-body loco-manipulation requires scalable and physically reliable demonstrations, yet existing human-object
    interaction (HOI) datasets lack direct contact supervision and egocentric observability, often resulting in physically
    inconsistent interactions. We present DexHLM, a multimodal egocentric HOI benchmark for humanoid whole-body dexterous
    manipulation, featuring synchronized ...
  zh: DexHLM 是一个面向人形机器人全身灵巧操作的多模态第一人称人机物交互基准数据集，由 Zhenyu Wei、Haoyang Luo 等研究者提出。该数据集同步采集触觉传感、第一人称 RGB-D、身体运动、物体轨迹与手部运动数据，覆盖多样空间布局与长时程活动。作者还提出触觉引导的精细化流程与第一人称触觉预测模型，以提升交互的物理一致性。
  ko: Humanoid whole-body loco-manipulation requires scalable and physically reliable demonstrations, yet existing human-object
    interaction (HOI) datasets lack direct contact supervision and egocentric observability, often resulting in physically
    inconsistent interactions. We present DexHLM, a multimodal egocentric HOI benchmark for humanoid whole-body dexterous
    manipulation, featuring synchronized ...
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
- dexterous_manipulation
- humanoid_loco_manipulation
- egocentric_dataset
- tactile_sensing
- human_object_interaction
- tactile_prediction
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.35954);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.35954 DexHLM: An Egocentric Dexterous Human Loco-Manipulation Dataset for Humanoids with Tactile Prediction'
  url: https://arxiv.org/abs/2611.35954
  date: '2026-11-26'
  accessed_at: '2026-11-30'
---

## 概述

现有的人机物交互数据集缺乏直接接触监督与第一人称可观测性，导致交互在物理上往往不一致，难以支撑人形机器人全身移动操作的学习。DexHLM 针对这一问题构建了多模态第一人称基准，将触觉传感与 RGB-D、身体运动、物体轨迹、手部运动同步记录，并覆盖多种空间布局和长时程活动。为提升物理一致性，作者设计了触觉引导的精细化流程，利用实测压力修正手物交互，同时保持全局运动保真度。此外，研究还建立了第一人称人机物交互恢复方法，并配套一个第一人称触觉预测模型，在恢复阶段提供接触证据。整体工作为学习人形机器人全身灵巧交互提供了可扩展且物理可靠的基础。

## 核心内容

### 问题背景
人形机器人全身移动操作需要可扩展且物理可靠的演示数据。然而现有人机物交互（HOI）数据集缺少直接的接触监督，也缺乏第一人称可观测性，导致交互数据在物理上常常不一致，难以直接用于学习。

### 方法
- **DexHLM 数据集**：一个多模态第一人称 HOI 基准，面向人形机器人全身灵巧操作，同步包含触觉传感、第一人称 RGB-D、身体运动、物体轨迹与手部运动，覆盖多样空间布局与长时程活动。
- **触觉引导精细化流程**：利用实测压力修正手物交互，同时保持全局运动保真度，以提升物理一致性。
- **第一人称 HOI 恢复方法**：面向触觉引导的重建，从第一人称观测中恢复交互。
- **第一人称触觉预测模型**：在恢复阶段提供接触证据。

### 实验设置与关键结果
摘要未给出具体实验设置、对比基线或量化结果。

### 结论
该工作为人形机器人全身灵巧交互学习提供了可扩展且物理可靠的基础，并指向面向具身智能的低成本第一人称数据采集路径。

## Overview

Humanoid whole-body loco-manipulation requires scalable and physically reliable demonstrations, yet existing human-object interaction (HOI) datasets lack direct contact supervision and egocentric observability, often resulting in physically inconsistent interactions. We present DexHLM, a multimodal egocentric HOI benchmark for humanoid whole-body dexterous manipulation, featuring synchronized tactile sensing, egocentric RGB-D, body motion, object trajectories, and hand motion across diverse spatial layouts and long-horizon activities. To improve physical consistency, we introduce a tactile-guided refinement pipeline that leverages measured pressure to correct hand-object interactions while preserving global motion fidelity. We further establish an Egocentric HOI Recovery method for tactile-guided reconstruction from first-person observations, along with an egocentric tactile prediction model that supplies contact evidence at recovery time. Together, our work provides a scalable and physically grounded foundation for learning humanoid whole-body dexterous interaction, pointing toward low-cost egocentric data collection for embodied intelligence.

## 参考
- https://arxiv.org/abs/2611.35954
