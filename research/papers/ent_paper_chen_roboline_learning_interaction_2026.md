---
$id: ent_paper_chen_roboline_learning_interaction_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos'
  zh: 'RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos'
  ko: 'RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos'
summary:
  en: For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they
    must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task.
    While existing works study social navigation or conversational interaction in isolation, we address both together and
    formulate this fundamental capability as ...
  zh: RoboLINE 是首个面向“交互感知导航”任务的多模态学习框架，由 Mingfei Chen、Yashraj Narang 等人提出。该任务要求机器人在前往目的地的同时，在自然反应窗口内朝向正在说话的人，即使说话者与目的地无关。RoboLINE
    通过将 3D 实体感知视觉与空间音频结合来预测朝向活跃说话者的注视，并以带时序的 Look 控制解耦说话者朝向与导航，再借助 real-to-sim 强化学习与重定向把人类运动转化为安全的人形机器人动作。
  ko: For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they
    must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task.
    While existing works study social navigation or conversational interaction in isolation, we address both together and
    formulate this fundamental capability as ...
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
- interaction_aware_navigation
- humanoid_robotics
- egocentric_video_learning
- gaze_forecasting
- real_to_sim_rl
- multimodal_perception
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06297);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.06297 RoboLINE: Learning Interaction-Aware Navigation from Egocentric Human Videos'
  url: https://arxiv.org/abs/2612.06297
  date: '2026-12-03'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://research.nvidia.com/labs/amri/projects/RoboLINE
  accessed_at: '2026-12-07'
---

## 概述

现有研究通常将社交导航与对话交互分开处理，而 RoboLINE 将二者统一为“交互感知导航”：机器人既要安全穿行于动态多人环境，又要在任务进行中朝向活跃说话者。该工作利用第一视角多人视频学习这一能力，以规避多人视听动态难以仿真的问题。方法上，RoboLINE 用空间音频锚定 3D 实体感知视觉，预测朝向活跃说话者的注视并作为带时序的 Look 控制，从而把说话者朝向从导航中解耦；随后通过 real-to-sim 强化学习与重定向，将学得的人类运动适配为满足物理与安全约束的人形机器人动作。在未见场景与零样本场景中，该框架在无碰撞到达、路径效率与及时朝向活跃说话者方面取得最优表现，并在单 GPU 上实现 10 FPS 感知流、低于 100 ms 的注视预测以及每 2 秒动作块 0.45 秒的推理。

## 核心内容

### 问题背景
通用机器人与 humanoid 机器人要在家庭、诊所、办公室等以人为中心的环境中发挥作用，必须能在动态多人场景中安全导航，并在执行任务过程中与人交互。已有工作往往孤立地研究社交导航或对话交互，本文则将两者合并，提出“交互感知导航”（interaction-aware navigation）这一基础能力：机器人在奔向目的地的同时，需在自然反应窗口内朝向现场说话者，即便说话者与目的地无关。

### 方法
RoboLINE 是首个学习该任务的多模态框架，针对三项挑战给出对应设计：
- **数据来源**：多人视听动态难以仿真，因此从第一视角多人视频中学习。
- **朝向解耦**：原始人类演示中，导航引起的朝向变化与自发转头纠缠在一起；RoboLINE 将朝向活跃说话者的注视预测为带时序的 Look 控制，从而把说话者朝向与导航解耦。
- **动作适配**：人与机器人在物理与安全约束上存在差异，无法直接重定向；方法通过 real-to-sim 强化学习与重定向，将学得的人类运动转化为安全的人形机器人动作。
- **感知基础**：以 3D 实体感知视觉为基础，并结合空间音频进行注视预测。

### 实验设置与关键结果
评估覆盖未见场景与零样本场景。RoboLINE 在无碰撞到达、路径效率以及及时朝向活跃说话者方面均达到 state-of-the-art。系统在单 GPU 上以 10 FPS 流式运行感知，注视预测延迟低于 100 ms，每 2 秒动作块耗时 0.45 秒。

### 结论
将社交导航与对话交互统一建模为交互感知导航，并借助第一视角人类视频、视听融合的注视预测与 real-to-sim 强化学习重定向，可使人形机器人在多人动态环境中兼顾安全到达与及时的人际朝向。

## Overview

For general-purpose and humanoid robots to be useful in human-centric worlds (e.g., homes, clinics, and offices), they must be able to navigate safely in dynamic, multi-person environments and interact with people during an ongoing task. While existing works study social navigation or conversational interaction in isolation, we address both together and formulate this fundamental capability as interaction-aware navigation, pursuing a destination while orienting toward live speakers within a natural reaction window even when the speaker is independent of the destination. We present RoboLINE, the first multimodal framework for learning this task. Learning this capability presents three key challenges: (1) multi-person audiovisual dynamics are hard to simulate, motivating learning from egocentric multi-human videos; (2) raw human demonstrations entangle orientation changes due to navigation with spontaneous head turns; and (3) human-robot differences in physical and safety constraints prevent naive retargeting from humans to robots. RoboLINE addresses these challenges by grounding 3D entity-aware visual perception with spatial audio to forecast gaze toward active speakers as timed Look controls, decoupling speaker orientation from navigation, and adapting learned human motion into safe humanoid actions via real-to-sim reinforcement learning and retargeting. Across unseen and zero-shot scenes, RoboLINE achieves state-of-the-art collision-free arrival, path efficiency, and timely orientation toward active speakers, streaming 10 FPS perception with <100 ms gaze forecasting and 0.45 s per 2 s action chunk on a single GPU.

## 参考
- https://arxiv.org/abs/2612.06297
- https://research.nvidia.com/labs/amri/projects/RoboLINE
