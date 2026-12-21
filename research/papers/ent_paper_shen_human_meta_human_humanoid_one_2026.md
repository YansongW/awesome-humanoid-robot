---
$id: ent_paper_shen_human_meta_human_humanoid_one_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos'
  zh: 'Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos'
  ko: 'Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from Third-Person Videos'
summary:
  en: Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person
    camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects.
    What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present
    Human, Meta-Human, Humanoid, a ...
  zh: 该论文提出 Human, Meta-Human, Humanoid 三阶段框架，旨在将单目第三人称视频中的日常操作活动转化为可物理执行的人形机器人全身演示数据。框架依次包含 Agent-Guided 4D Reconstruction
    (A4R)、Contact-Guided Whole-Body Retargeting (CWBR) 与 Differentiable World-Model Control (DWMC) 三个模块。在 18 段 InterCap 视频上，A4R
    的宏平均接触 F1 达到 0.941，显著高于 CARI4D-Wild 的 0.690。
  ko: Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person
    camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects.
    What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present
    Human, Meta-Human, Humanoid, a ...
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
- whole_body_manipulation
- monocular_video
- motion_retargeting
- contact_estimation
- differentiable_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.23185);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.23185 Human, Meta-Human, Humanoid: One Small Step Toward Scaling Whole-Body Dexterous Humanoid Data from
    Third-Person Videos'
  url: https://arxiv.org/abs/2612.23185
  date: '2026-12-14'
  accessed_at: '2026-12-21'
---

## 概述

日常活动为机器人提供了丰富的全身操作示范来源，而单目第三人称相机即可记录人类在操作物体时的手部协调、重心转移与避障行为。作者提出 Human, Meta-Human, Humanoid 三阶段框架：先由 A4R 借助多模态智能体识别的接触区间拟合人与物体运动，再利用 CWBR 将接触区域映射为机器人手腕目标并优化姿态与落脚点，最后通过 DWMC 训练残差策略以在负载下跟踪。在 18 段 InterCap 视频上，A4R 的宏平均接触 F1 为 0.941，对比方法 CARI4D-Wild 为 0.690；在六个任务中，125 段视频里有 85 段生成了全身参考，10,880 次随机化 MuJoCo 试验的跟踪成功率为 76.7%。

## 核心内容

### 问题背景
日常活动蕴含大量全身操作示范，单目第三人称相机能够捕捉人在操作物体时手部协调、重心转移和避障的过程。核心问题在于：如何把这些日常观测转化为可物理执行的人形机器人演示数据。

### 方法
框架分为三个阶段：

- **Agent-Guided 4D Reconstruction (A4R)**：利用多模态智能体识别出的接触区间来拟合人与物体的运动。在每个稳定持握区间内，采用共享的物体相对手腕位姿，使清晰帧能够约束模糊或被遮挡的帧。
- **Contact-Guided Whole-Body Retargeting (CWBR)**：将接触区域映射为机器人手腕目标，并优化姿态与落脚点，以兼顾平衡与避障间隙。
- **Differentiable World-Model Control (DWMC)**：通过对预测的物体运动与接触进行可微求导，训练残差策略，实现负载下的跟踪。

### 实验设置与关键结果
- 在 18 段 InterCap 视频上，A4R 的宏平均接触 F1 为 0.941，对比方法 CARI4D-Wild 为 0.690。
- 在六个任务中，125 段视频里有 85 段成功生成全身参考。
- 在 10,880 次随机化 MuJoCo 试验中（不进行回合中物体重置），跟踪成功率为 76.7%。

### 结论
该三阶段框架展示了从单目第三人称视频扩展人形机器人全身灵巧操作数据的可行性，在接触识别与全身跟踪两方面均取得了可量化的结果。

## Overview

Everyday activities offer a rich source of whole-body manipulation demonstrations for humanoid robots. A single third-person camera can capture how people coordinate their hands, shift their weight, and navigate obstacles as they manipulate objects. What would it take to turn these everyday observations into physically executable humanoid demonstrations? We present Human, Meta-Human, Humanoid, a three-stage framework for monocular video. First, Agent-Guided 4D Reconstruction (A4R) fits human and object motion using contact intervals identified by multimodal agents. Within each stable hold, a shared object-relative wrist pose lets clear frames constrain blurred or occluded ones. Second, Contact-Guided Whole-Body Retargeting (CWBR) maps contact regions to robot wrist targets and optimizes posture and foot placement for balance and clearance. Finally, Differentiable World-Model Control (DWMC) trains residual policies for tracking under load by differentiating through predicted object motion and contact. On 18 InterCap clips, A4R achieves a macro contact F1 of 0.941 versus 0.690 for CARI4D-Wild. Across six tasks, 85 of 125 videos yielded whole-body references. Tracking succeeded in 76.7% of 10,880 randomized MuJoCo trials without mid-episode object resets. Project updates will be posted at https://swjthedad.github.io/hmh/.

## 参考
- https://arxiv.org/abs/2612.23185
