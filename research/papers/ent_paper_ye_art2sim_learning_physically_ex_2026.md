---
$id: ent_paper_ye_art2sim_learning_physically_ex_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors'
  zh: 'Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors'
  ko: 'Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects from Video Priors'
summary:
  en: Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered
    from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where
    a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint.
    We present Art2Sim, a complete ...
  zh: Art2Sim 是一个从单目交互视频与铰接物体资产出发、生成人形机器人可物理执行全身技能的视频到物理完整流程，由 Hang Ye、Yuan Xu、Baiting Zhan、Jinlu Zhang、Tianshu Wu、Qin Xu、Hao
    Dong、Yizhou Wang 完成。其核心由两部分组成：Contact-Aware Articulated Reconstruction 在轨迹层面跟踪铰接运动，并借助视觉语言接触线索与连杆表面抓取先验对齐手臂与手部；Articulation-Guided
    Physics Refinement 在冻结的预训练全身跟踪器之上学习残差策略。在真实视频上，执行成功率由最强物理基线方法的 38.6% 提升至 68.1%。
  ko: Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered
    from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where
    a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint.
    We present Art2Sim, a complete ...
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
- humanoid_robot
- articulated_object_interaction
- video_to_physics
- whole_body_control
- contact_aware_reconstruction
- residual_policy
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2611.41803);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.41803 Art2Sim: Learning Physically Executable Full-Body Humanoid Interaction with Articulated Objects
    from Video Priors'
  url: https://arxiv.org/abs/2611.41803
  date: '2026-11-30'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://alvinyh.github.io/Art2Sim/
  accessed_at: '2026-12-07'
---

## 概述

视频可为全身人机物交互提供可扩展的数据来源，但从视频中恢复的视觉连贯轨迹并不能保证物理执行成功，对铰接物体尤为困难：人形机器人必须持续接触正确的运动连杆，并协调全身去驱动被动关节。为此，作者提出 Art2Sim，一条完整的视频到物理流程，将单目交互视频与铰接资产转化为可物理执行的人形技能。方法上先用 Contact-Aware Articulated Reconstruction 在轨迹层面跟踪铰接运动，利用视觉语言接触线索与连杆表面抓取先验将手臂和手部对齐到运动连杆；再用 Articulation-Guided Physics Refinement 在冻结的预训练全身跟踪器之上学习残差策略，并以细粒度接触奖励与相位进度奖励约束手指与被动关节。真实视频实验中执行成功率从最强物理基线的 38.6% 提升到 68.1%，在生成视频与动捕参考上也领先，且在同一物理精修器下其重建结果稳定优于最强重建基线。

## 核心内容

### 问题背景
视频是全身人机物交互的可扩展数据来源，但从中恢复的视觉连贯轨迹并不保证物理上可执行。对铰接物体而言，这一差距尤其突出：人形机器人需要持续接触正确的运动连杆，并协调全身去驱动被动关节。

### 方法
Art2Sim 是一条完整的视频到物理流程，输入为单目交互视频与铰接物体资产，输出为可物理执行的人形技能，包含两个阶段：

- **Contact-Aware Articulated Reconstruction**：在轨迹层面跟踪铰接运动，利用视觉语言接触线索与连杆表面抓取先验，将手臂与手部对齐到运动连杆。相比先前的铰接人机物交互重建方法，它能恢复更准确的手—连杆接触与更平滑的运动，同时在生成视频上优化速度接近 10 倍。
- **Articulation-Guided Physics Refinement**：在冻结的预训练全身跟踪器之上学习残差策略，使每个资产对应的策略专注于该物体多样轨迹下的接触与驱动。细粒度接触奖励与相位进度奖励共同作用，使手指保持在运动连杆上，并让被动关节按参考节奏推进。

### 实验设置与关键结果
- 真实视频：执行成功率由最强物理人机物交互基线的 38.6% 提升至 68.1%。
- 在生成视频与动捕参考数据上同样领先。
- 在相同物理精修器下，Art2Sim 的重建结果一致优于最强重建基线。
- 初步的策略蒸馏与人形机器人重定向实验显示其在下游具身应用上的潜力。

### 结论
Art2Sim 通过接触感知的铰接重建与铰接引导的物理精修，将视频先验转化为物理可执行的人形全身交互技能，并在真实视频、生成视频与动捕参考上均取得优于基线的表现。

## Overview

Videos offer a scalable source of whole-body human-object interactions, yet visually coherent trajectories recovered from them do not guarantee successful physical execution. This gap is especially acute for articulated objects, where a humanoid must sustain contact with the correct moving link and coordinate its whole body to drive the passive joint. We present Art2Sim, a complete video-to-physics pipeline that turns monocular interaction videos paired with articulated assets into physically executable humanoid skills. Contact-Aware Articulated Reconstruction tracks the articulation at the trajectory level and aligns the arm and hand with the moving link using vision-language contact cues and a grasp prior on the link surface. It recovers more accurate hand-link contact and smoother motion than prior articulated HOI reconstruction methods, while optimizing nearly 10 times faster on generated videos. Articulation-Guided Physics Refinement then learns a residual policy on top of a frozen pretrained whole-body tracker, allowing each per-asset policy to focus on contact and actuation across diverse trajectories of that object. Fine-grained contact and phase-grounded progress rewards keep the fingers on the moving link and pace the passive joint along the reference. On real videos, Art2Sim improves execution success from 38.6% for the strongest physics-based HOI baseline to 68.1%, while also leading on generated videos and motion-captured references. Moreover, under the same physics refiner, our reconstructions consistently outperform those of the strongest reconstruction baseline. Preliminary experiments on policy distillation and humanoid-robot retargeting suggest potential for downstream embodied applications.

## 参考
- https://arxiv.org/abs/2611.41803
- https://alvinyh.github.io/Art2Sim/
