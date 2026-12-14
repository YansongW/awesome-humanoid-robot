---
$id: ent_paper_kang_mimicphys_execution_aware_vide_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model'
  zh: 'MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model'
  ko: 'MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model'
summary:
  en: Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots
    can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even
    when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from
    which the controller tracks the next ...
  zh: MimicPhys 是一个面向人形机器人的执行感知视频动作捕捉框架，由 Zejian Kang、Mingyu Ma 等人提出。它利用可微世界模型预测固定控制器执行参考动作后的实际运动，并将姿态与平衡损失经控制器和世界模型反向传播至视频生成器的输出层，从而让视频推断出的目标动作更贴合机器人可执行性。在
    AIST++ 的 451 段留出舞蹈片段上，MuJoCo Warp 测试取得 8.438 cm 的骨盆局部连杆误差，较最佳基线低 6.1%，跌倒次数并列最少；配套的即插即用适配器 RefHead 对全部八个外部生成器均降低了执行关节角与局部连杆位置误差。
  ko: Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots
    can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even
    when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from
    which the controller tracks the next ...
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
- motion_capture
- humanoid_robotics
- differentiable_world_model
- motion_retargeting
- whole_body_control
- video_generation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.12622);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.12622 MimicPhys: Execution-Aware Video Motion Capture for Humanoids with a Differentiable World Model'
  url: https://arxiv.org/abs/2612.12622
  date: '2026-12-08'
  accessed_at: '2026-12-14'
---

## 概述

单目动作捕捉能从视频中恢复三维人体运动，为人形机器人提供可模仿的全身示范，但机器人控制器跟踪由视频推断出的目标姿态序列时，即便目标与视频中的人一致，仍可能出现漏做动作或跌倒。其根源在于每个动作都会改变后续姿态跟踪所依赖的状态，后段误差可能源自更早的目标。MimicPhys 引入可微世界模型来预测固定控制器实际产生的运动，将预测姿态与同步动作捕捉数据比对，并把姿态损失与平衡损失穿过控制器和世界模型传播到视频生成器的输出层。同样的损失还用于训练 RefHead，这是一个针对各外部生成器导出的 G1 运动的即插即用适配器。在 MuJoCo Warp 中对 AIST++ 的 451 段留出舞蹈片段进行测试，MimicPhys 的骨盆局部连杆误差为 8.438 cm，比最佳基线低 6.1%，跌倒次数并列最少；RefHead 则对八个外部生成器全部降低了执行关节角误差与局部连杆位置误差。

## 核心内容

### 问题背景
单目动作捕捉可从视频恢复三维人体运动，为人形机器人提供全身示范。机器人控制器跟踪的参考动作是一串由视频推断出的目标姿态。即使这些目标与视频中的人一致，机器人仍可能漏掉某个手势或跌倒。原因在于每个动作都会改变控制器跟踪下一个姿态时所处的状态，因此后段出现的误差可能源于更早的目标。仅优化视频层面的姿态匹配，无法保证机器人实际执行时的可跟踪性与平衡。

### 方法
- **可微世界模型**：MimicPhys 使用可微世界模型预测固定控制器执行参考动作后产生的运动。
- **损失传播**：将预测姿态与同步动作捕捉数据进行比较，并把姿态损失与平衡损失穿过控制器和世界模型反向传播至视频生成器的输出层，使生成的目标动作在执行层面更可行。
- **RefHead 适配器**：使用同样的损失训练 RefHead，这是一个即插即用的适配器，作用于各外部生成器导出的 G1 运动。

### 实验设置
在 MuJoCo Warp 中对来自 AIST++ 的 451 段留出舞蹈片段进行测试。

### 关键结果
- MimicPhys 的骨盆局部连杆误差为 8.438 cm，比最佳基线低 6.1%。
- 跌倒次数与最佳基线并列最少。
- RefHead 对全部八个外部生成器均降低了执行关节角误差与局部连杆位置误差。

### 结论
通过将执行层面的姿态与平衡损失经控制器和可微世界模型传播到视频生成器输出层，MimicPhys 使视频推断出的动作目标更贴合人形机器人的实际执行能力；RefHead 则作为即插即用适配器，可普遍改善外部生成器导出运动的执行精度。

## Overview

Monocular motion capture recovers 3D human movement from video, providing whole-body demonstrations that humanoid robots can imitate. The robot's controller tracks a reference motion, a sequence of target poses inferred from the video. Even when the targets match the person in the video, the robot can miss a gesture or fall. Each action changes the state from which the controller tracks the next pose, so a later error can originate in an earlier target. MimicPhys uses a differentiable world model to predict the motion produced by a fixed controller. We compare predicted poses with synchronized motion capture and propagate pose and balance losses through the controller and world model to the video generator's output layer. The same losses train RefHead, a plug-and-play adapter for each external generator's exported G1 motion. In MuJoCo Warp tests on 451 held-out dance clips from AIST++, MimicPhys achieves 8.438,cm pelvis-local link error, 6.1% below the best baseline, and ties for the fewest falls. RefHead reduces executed joint-angle and local link-position errors for all eight external generators.

## 参考
- https://arxiv.org/abs/2612.12622
