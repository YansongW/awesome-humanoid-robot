---
$id: ent_paper_jing_01_a_steerable_humanoid_vla_m_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: '$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation'
  zh: '$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation'
  ko: '$Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation'
summary:
  en: Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when
    facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid
    loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid
    foundation model with unprecedented ...
  zh: $Ψ_{0.1}$ 是一种具备高度可引导性的人形机器人混合基础模型，由 Hongyi Jing、Jionghao Wang、Songlin Wei 等研究者提出。该模型将时间条件图像世界模型作为预测器，与以未来图像为条件的 VLA
    模型相结合，实现长时程全身移动操作，可在真实任务中自主执行长达五分钟。在七个真实世界任务上，其在新场景与新物体布局下的成功率比最强基线高 25%，跨任务切换时的任务进度高 43%。
  ko: Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when
    facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid
    loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid
    foundation model with unprecedented ...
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
- humanoid_loco_manipulation
- vision_language_action
- world_model
- whole_body_control
- long_horizon_tasks
- steerable_policy
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06431);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.06431 $Ψ_{0.1}$: A Steerable Humanoid VLA Model for Long-Horizon Loco-Manipulation'
  url: https://arxiv.org/abs/2612.06431
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

现有 VLA 模型虽能高效预测动作块，但在域外任务中容易盲目跟随训练轨迹；世界模型泛化更稳健，却因推理时间较长而难以满足人形移动操作的实时性需求。$Ψ_{0.1}$ 将两者结合：先训练一个时间条件图像世界模型作为预测器，生成未来图像以引导任务执行；再改造现有 VLA 模型，使其在当前观测之外同时以未来图像为条件，在动作空间中充当规划器，把人形机器人从当前状态引向目标未来图像。研究团队还实现了将动作流式传输至全身控制器的实时执行管线，从而支持踢腿、弯腰等解耦控制器难以完成的多样动作。为获得可引导性，模型借助现有图像生成模型的先验，并进一步以时间跨度与语言指令为条件；同时采用变长动作块预测对 VLA 模型进行预训练，以更好理解当前观测与未来图像之间的动态关系。

## 核心内容

### 问题背景

视觉-语言-动作（VLA）模型能够高效预测动作块，但面对域外任务时往往盲目跟随训练轨迹，泛化能力有限。世界模型虽然泛化更稳健，却因推理时间较长，难以满足人形机器人移动操作对实时执行的要求。如何在保持实时性的同时获得更强的泛化与可引导性，是该研究要解决的核心问题。

### 方法

- **预测器**：训练一个时间条件图像世界模型，用于预测未来图像，从而引导任务执行。
- **VLA 规划器**：改造现有 VLA 模型，使其不再仅依赖当前观测预测动作，还同时以未来图像为条件，在动作空间中充当规划器，将人形机器人从当前观测引向未来图像。
- **实时执行管线**：将动作流式传输至全身控制器，支持踢腿、弯腰等对解耦控制器而言较为困难的动作。
- **可引导性来源**：借鉴现有图像生成模型的先验，并进一步以时间跨度与语言指令为条件。
- **预训练策略**：采用变长动作块预测对 VLA 模型进行预训练，使其更好理解当前观测与未来图像之间的动态关系。

### 实验设置

在七个真实世界任务上进行评估，涵盖长时程、全身移动操作场景，包括新场景、未见过的物体与布局，以及跨任务切换情形。

### 关键结果

- 与基线相比，$Ψ_{0.1}$ 泛化更好、更可靠地遵循语言指令，并在长时程任务上取得更高成功率。
- 在七个真实世界任务上取得最高整体性能。
- 在新场景、未见物体与布局下，成功率比最强基线高 25%。
- 在跨任务切换时，任务进度比最强基线高 43%。
- 支持持续长达五分钟的全身移动操作任务。

### 结论

$Ψ_{0.1}$ 通过结合世界模型的泛化性与 VLA 模型的执行效率，实现了具备高度可引导性的长时程人形机器人全身移动操作，并在真实任务中全面优于基线。

## Overview

Vision-language-action models predict action chunks efficiently but tend to blindly follow training trajectories when facing out-of-domain tasks. While world models generalize more robustly, their longer inference times hinder humanoid loco-manipulation, which demands real-time execution. Combining the best of both, we present $Ψ_{0.1}$, a hybrid humanoid foundation model with unprecedented steerability that enables up to five minutes of autonomous execution on long-horizon, whole-body loco-manipulation tasks. Specifically, we first train a predictor: a time-conditioned image world model that predicts a future image to steer task execution. We then re-purpose an existing VLA model, which predicts actions from only the current observation, to also condition on a future image. It acts as a planner in action space, steering the humanoid from the current observation toward the future image. Finally, we implement a real-time execution pipeline that streams actions to a whole-body controller, enabling more diverse motions, such as kicking and bending, that are challenging for a decoupled controller. To obtain steerability, we draw on priors from the existing image generation model and further condition it on the time horizon and language instruction. In addition, we pretrain the VLA model with variable-length action chunk prediction, allowing it to better understand the dynamics between the current observation and future image. Compared with baselines, $Ψ_{0.1}$ generalizes better, follows language instructions more reliably, and succeeds more often on long-horizon tasks. Across seven real-world tasks, our model achieves the highest overall performance, outperforming the strongest baseline by 25% in success rate in novel scenes with unseen objects and layouts, and by 43% in task progress on cross-task transitions, supporting whole-body loco-manipulation tasks lasting up to five minutes.

## 参考
- https://arxiv.org/abs/2612.06431
