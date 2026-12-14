---
$id: ent_paper_peng_rpgnav_reference_route_progres_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation'
  zh: 'RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation'
  ko: 'RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation'
summary:
  en: Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory,
    yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions,
    such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable
    cues about the relative stages of ...
  zh: RPGNav 是面向在线拓扑视觉语言导航（VLN）的参考路线进度引导框架，由 Jiankun Peng 等人提出。该方法通过 RP-DAgger 将参考轨迹中的路线顺序转化为在线探索节点的辅助标签，并借助 RP-Planner 学习指令条件表征，使规划器在推理时无需参考轨迹即可内化路线顺序线索。在
    R2R-CE 与 RxR-CE 上，导航成功率与参考路线保真度均获得一致提升，并在 Unitree G1 人形机器人上完成真实部署验证。
  ko: Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory,
    yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions,
    such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable
    cues about the relative stages of ...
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
- vision_language_navigation
- topological_navigation
- route_progress_guidance
- humanoid_robot
- imitation_learning
- long_horizon_planning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.18229);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.18229 RPGNav: Reference-Route Progress Guidance for Online Topological Vision-Language Navigation'
  url: https://arxiv.org/abs/2612.18229
  date: '2026-12-11'
  accessed_at: '2026-12-14'
---

## 概述

在线拓扑视觉语言导航依靠结构化空间记忆实现长时程规划，但其训练长期依赖逐步的专家动作监督，未能充分利用参考轨迹中蕴含的序列结构信息。RPGNav 提出以节点级路线阶段监督来增强在线拓扑规划：RP-DAgger 把参考路线的顺序关系迁移为在线探索中新发现节点的辅助标签，与传统专家动作模仿形成互补；RP-Planner 则学习由辅助路线阶段预测与门控残差动作打分共享的指令条件表征，从而在推理阶段不依赖参考轨迹也能做出更明智的航点选择。在 R2R-CE 和 RxR-CE 上的实验显示，该方法在导航成功与参考路线保真度两方面均有稳定收益，说明路线阶段监督能促进忠实跟随路线而非仅仅抵达目标。此外，在 Unitree G1 人形机器人上的真实部署验证了 RPGNav 在顺序地标导航任务中的有效性，而基线方法在该场景下失败。

## 核心内容

### 问题背景

在线拓扑视觉语言导航（Online Topological VLN）通过结构化空间记忆支持长时程规划，但其训练主要依赖逐步的专家动作监督。这种监督虽能有效学习导航决策，却未能充分利用参考轨迹中丰富的序列结构——即路线上不同位置所处的相对阶段信息。

### 方法

RPGNav 是一个参考路线进度引导框架，核心由两部分组成：

- **RP-DAgger**：将参考路线的顺序关系转化为在线探索过程中新发现节点的辅助标签，作为传统专家动作模仿的补充监督信号。
- **RP-Planner**：在上述监督基础上，学习指令条件表征，该表征由辅助路线阶段预测与门控残差动作打分共享，使规划器内化路线顺序线索，从而做出更有依据的航点选择；推理阶段无需参考轨迹。

### 实验设置与结果

- 在 R2R-CE 与 RxR-CE 两个基准上进行大量实验，导航成功率与参考路线保真度均取得一致提升。
- 结果表明，路线阶段监督不仅有助于抵达目标，还能促进对参考路线的忠实跟随。
- 在 Unitree G1 人形机器人上进行真实世界部署，验证了 RPGNav 在顺序地标导航中的有效性，而基线方法在该场景下失败。

### 结论

将参考轨迹的路线阶段信息作为节点级辅助监督，可有效增强在线拓扑规划的路线跟随能力，并在仿真基准与真实人形机器人平台上均得到验证。

## Overview

Online topological Vision-Language Navigation (VLN) enables long-horizon planning through structured spatial memory, yet its training largely relies on step-wise expert-action supervision. While effective for learning navigation decisions, such supervision underutilizes the rich sequential structure embedded in reference trajectories, which provides valuable cues about the relative stages of different locations along a route. To better exploit this information, we propose RPGNav, a reference-route progress-guided framework that enriches online topological planning with node-level route-stage supervision. Specifically, RP-DAgger transfers reference-route ordering into auxiliary labels for nodes discovered during online exploration, complementing conventional expert-action imitation. Building upon this supervision, RP-Planner learns instruction-conditioned representations shared by auxiliary route-stage prediction and gated residual action scoring, enabling the planner to internalize route-ordering cues for more informed waypoint selection without requiring reference trajectories at inference. Extensive experiments on R2R-CE and RxR-CE demonstrate consistent gains in both navigation success and reference-route fidelity, showing that route-stage supervision promotes faithful route following beyond mere goal reaching. Furthermore, real-world deployment on a Unitree G1 humanoid robot validates RPGNav's effectiveness in sequential landmark navigation where the baseline fails.

## 参考
- https://arxiv.org/abs/2612.18229
