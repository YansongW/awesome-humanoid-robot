---
$id: ent_paper_he_shadow_steering_generalist_hum_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients'
  zh: 'SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients'
  ko: 'SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients'
summary:
  en: Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on
    flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related
    gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded
    differentiable world model ...
  zh: SHADOW 是一个面向人形机器人的通用全身控制器，由 Haitong He、Hairuo Wei 等人提出。它仅用 44 段平地参考动作，在独立采样的地形上通过以地形为锚的可微世界模型训练单一控制器，并借助地形与接触相关梯度调整落脚位置与步态时序。相比
    P-BFM，其在 LaFAN 七类地形上的根相对 MPJPE 降低 29%，并在 77,098 次跟踪试验中取得 98.1% 的成功率。
  ko: Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on
    flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related
    gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded
    differentiable world model ...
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
- humanoid_control
- whole_body_control
- differentiable_world_model
- terrain_adaptation
- motion_imitation
- contact_gradient
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.18505);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.18505 SHADOW: Steering Generalist Humanoid Control through Terrain and Contact Gradients'
  url: https://arxiv.org/abs/2612.18505
  date: '2026-12-11'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人通过模仿人类动作学习多样化的全身技能，但多数参考动作录制于平地，面对不平地形时需要调整落脚点与动作时序。作者假设地形与接触相关的梯度能够帮助机器人完成这类调整，据此提出 SHADOW：一个在独立采样地形上、以平地参考动作训练的单控制器，训练依托以地形为锚的可微世界模型。方法上，平面落脚点梯度引导双脚远离台阶边缘；每个 rollout 步通过前向运动学从预测姿态计算地形几何，从而保留接触奖励回传到早期动作的链路梯度；接触头估计每只脚承重的概率，为步态奖励提供平滑信号。训练在跌倒后继续进行，并加入稠密的起身恢复代价。实验显示，固定模型后阻断链路梯度会使 16 步内预测与仿真步态奖励变化的余弦相似度从 0.48 降至 0.12；在分别训练的高度图教师中，缺少该梯度的教师跟踪成功率最低（84.3%，其余变体为 88.0% 及以上）。控制器在 LaFAN 七类地形上相比 P-BFM 将根相对 MPJPE 降低 29%，下楼梯时跨高度变化的整脚掌支撑率从 55.2% 提升至 78.3%，LaFAN 上五秒推挤恢复率从 40.2% 提升至 66.4%（执行器随机化下领先 31.8 个百分点），并在覆盖 9,016 段留出 BONES-SEED 片段的 77,098 次跟踪试验中成功率达 98.1%。一个深度图像学生模型已在实体 Unitree G1 上运行，利用机载深度感知地形并完成行走、翻滚与翻转动作。

## 核心内容

### 问题背景
模仿人类动作是人形机器人学习多样化全身技能的重要途径，但现有参考动作大多在平地上采集。在不平地形上，机器人需要相应调整落脚位置与动作时序。作者提出假设：与地形和接触相关的梯度有助于机器人做出这些调整。

### 方法
- **整体框架**：SHADOW 是一个单一控制器，在独立采样的地形上、以平地参考动作训练，训练过程依托一个以地形为锚的可微世界模型。
- **落脚点梯度**：平面落脚点梯度引导双脚远离台阶边缘。
- **链路梯度**：在每个 rollout 步，通过前向运动学由预测姿态计算地形几何，从而保留从接触奖励回传到更早动作的链路梯度。
- **接触头**：估计每只脚承重的概率，为步态奖励提供平滑信号。
- **训练策略**：跌倒后继续训练，并引入稠密的起身恢复代价，帮助机器人重新站起。

### 实验设置与关键结果
- **梯度消融**：固定模型后，阻断链路梯度使 16 步内预测与仿真步态奖励变化的余弦相似度从 0.48 降至 0.12。
- **教师对比**：在分别训练的高度图教师中，缺少该梯度的教师跟踪成功率最低，为 84.3%，其余变体为 88.0% 及以上。
- **训练数据**：控制器使用 44 段平地参考动作片段训练。
- **跟踪精度**：在 LaFAN 的七类地形上，相比 P-BFM，根相对 MPJPE 降低 29%。
- **下楼梯支撑**：在 LaFAN 与 BONES-SEED 上，跨高度变化时台阶上的整脚掌支撑率从 55.2% 提升至 78.3%。
- **推挤恢复**：在 LaFAN 上，五秒推挤恢复率从 40.2% 提升至 66.4%；在执行器随机化条件下领先 31.8 个百分点。
- **大规模跟踪试验**：在覆盖 9,016 段留出 BONES-SEED 片段的 77,098 次跟踪试验中，成功率为 98.1%。
- **实机部署**：一个深度图像学生模型运行在实体 Unitree G1 上，利用机载深度感知地形，完成行走、翻滚与翻转动作。

### 结论
地形与接触相关梯度是让平地参考动作迁移到不平地形的关键因素；SHADOW 以单一控制器在多种地形与扰动条件下取得更高的跟踪精度、支撑稳定性与恢复能力，并已通过深度图像学生模型在实体 Unitree G1 上验证。

## Overview

Imitating human motion helps humanoid robots learn diverse whole-body skills. Most reference motions are recorded on flat ground, but uneven terrain requires adjustments to foot placement and timing. We hypothesize that terrain- and contact-related gradients help the robot make these adjustments. We present SHADOW, a single controller trained through a terrain-grounded differentiable world model using flat-ground references on independently sampled terrains. A planar foothold gradient guides the feet away from stair edges. At each rollout step, forward kinematics computes terrain geometry from the predicted pose, preserving the link gradient from contact rewards back to earlier actions. A contact head estimates the probability that each foot bears load, giving gait rewards a smooth signal. Training continues after falls, and a dense stand-up recovery cost helps the robot get back up. With the model fixed, blocking the link gradient reduced the cosine similarity between predicted and simulated changes in gait reward from 0.48 to 0.12 over 16 steps. Among separately trained height-map teachers, the teacher without this gradient had the lowest tracking success (84.3%, against 88.0% or more for the other variants). Our controller was trained using 44 flat-ground reference clips. Compared with P-BFM, it reduces root-relative MPJPE by 29% across seven terrain families on LaFAN. During stair descent, whole-sole support on steps across height changes rises from 55.2% to 78.3% across LaFAN and BONES-SEED. On LaFAN, five-second push recovery rises from 40.2% to 66.4%, with a lead of 31.8 percentage points under actuator randomization. The controller succeeds in 98.1% of 77,098 tracking trials covering 9,016 held-out BONES-SEED clips. A depth-image student runs on a physical Unitree G1, using onboard depth to sense the terrain as it walks, rolls, and flips.

## 参考
- https://arxiv.org/abs/2612.18505
