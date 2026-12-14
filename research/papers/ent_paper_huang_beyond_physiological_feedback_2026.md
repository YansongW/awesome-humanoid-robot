---
$id: ent_paper_huang_beyond_physiological_feedback_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation'
  zh: 'Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation'
  ko: 'Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise Regulation'
summary:
  en: Heart-rate (HR) feedback is widely used to regulate running intensity, yet runners may still exceed prescribed intensity
    during low-intensity training. Conventional wearables present physiological and pacing information but leave runners to
    interpret it and execute pace changes, creating an experience-dependent feedback-to-action gap. We present a closed-loop,
    HR-adaptive humanoid pacing system ...
  zh: 该研究由 Jinghao Huang、Haozhe Li、Mary Lin、Jiyao Wang 和 Dengbo He 提出一种闭环、心率自适应的人形机器人配速系统，将生理反馈转化为跑者可直接跟随的物理配速参考。系统通过 ECG
    测量心率并与个体化目标区间比较，利用模型引导的 PI 控制器调节 Unitree G1 的速度。在 16 名参与者的被试内现场实验中，机器人介导调节（R-HR）相比手机自我调节（self-HR）使目标心率区间停留时间提升 23.1 个百分点，目标区间
    RMSE 降低 4.89 bpm。
  ko: Heart-rate (HR) feedback is widely used to regulate running intensity, yet runners may still exceed prescribed intensity
    during low-intensity training. Conventional wearables present physiological and pacing information but leave runners to
    interpret it and execute pace changes, creating an experience-dependent feedback-to-action gap. We present a closed-loop,
    HR-adaptive humanoid pacing system ...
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
- heart_rate_regulation
- closed_loop_control
- physical_pacing
- human_robot_interaction
- exercise_regulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.14487);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.14487 Beyond Physiological Feedback: A Closed-Loop Heart-Rate-Adaptive Humanoid Robot Pacer for Exercise
    Regulation'
  url: https://arxiv.org/abs/2612.14487
  date: '2026-12-09'
  accessed_at: '2026-12-14'
---

## 概述

心率反馈虽被广泛用于调节跑步强度，但跑者仍需自行解读信息并执行配速调整，形成依赖经验的“反馈—行动”鸿沟。作者构建了一套闭环心率自适应人形机器人配速系统：采集 ECG、估计心率相对个体化目标区间的位置，并用模型引导的 PI 控制器调整 Unitree G1 的行进速度，使跑者跟随机器人即可闭合生理回路。研究在 16 名参与者中开展被试内现场实验，两种条件均提供相同的视觉心率反馈与听觉配速提示，R-HR 额外提供移动的物理配速参考。结果显示 R-HR 提高了目标区间停留时间并降低了跟踪误差与认知负荷，而沉浸感与系统接受度无显著差异。

## 核心内容

### 问题背景
心率（HR）反馈常用于调节跑步强度，但在低强度训练中跑者仍可能超出规定强度。传统可穿戴设备只呈现生理与配速信息，解读信息并执行配速变化仍由跑者完成，由此产生依赖经验的“反馈—行动”鸿沟。

### 方法
- 系统采集 ECG 信号，估计心率并判断其相对个体化目标区间的位置。
- 采用模型引导的 PI 控制器，据此调节 Unitree G1 的行进速度。
- 跑者跟随机器人跑步，形成闭环：心率驱动机器人配速，跑者的生理响应再反馈给控制器。

### 实验设置
- 采用被试内现场研究，共 16 名参与者。
- 两种条件均提供相同的视觉心率反馈与听觉配速提示。
- 机器人介导调节（R-HR）额外提供移动的物理配速参考；对照条件为基于智能手机的自我调节（self-HR）。
- 评估指标包括目标区间跟踪、认知负荷、沉浸感与系统接受度。

### 关键结果
- 与 self-HR 相比，R-HR 使目标心率区间停留时间增加 23.1 个百分点。
- 目标区间 RMSE 降低 4.89 bpm。
- R-HR 进入目标区间更慢，但降低了心率超调，并改善了进入后的跟踪表现。
- 认知负荷在七点量表上降低 1.69 分。
- 沉浸感与系统接受度在两种条件间无显著差异。

### 结论
在数字引导之外增加物理机器人配速参考，可改善目标心率调节，并减少将反馈转化为跑步动作所需的努力。

## Overview

Heart-rate (HR) feedback is widely used to regulate running intensity, yet runners may still exceed prescribed intensity during low-intensity training. Conventional wearables present physiological and pacing information but leave runners to interpret it and execute pace changes, creating an experience-dependent feedback-to-action gap. We present a closed-loop, HR-adaptive humanoid pacing system that converts physiological feedback into a physical pace reference that runners can directly follow. The system measures ECG, estimates HR relative to an individualized target zone, and uses a model-informed PI controller to adjust the speed of a Unitree G1. By following the robot, the runner closes a physiological loop in which HR drives robot pacing and the resulting response is fed back to the controller. We evaluated the system in a within-subject field study with 16 participants. Both conditions provided the same visual HR feedback and auditory pacing cues; robot-mediated regulation (R-HR) additionally provided a moving physical pace reference, compared with smartphone-based self-regulation (self-HR). Outcomes included target-zone tracking, cognitive load, immersion, and system acceptance. Compared with self-HR, R-HR increased time in the target HR zone by 23.1 percentage points and reduced target-zone RMSE by 4.89 bpm. R-HR reached the target zone more slowly but reduced HR overshoot and improved post-entry tracking. It also reduced cognitive load by 1.69 points on a seven-point scale, while immersion and system acceptance did not differ significantly. These findings suggest that adding a physical robotic pace reference to digital guidance can improve target-HR regulation and reduce the effort required to translate feedback into running actions.

## 参考
- https://arxiv.org/abs/2612.14487
