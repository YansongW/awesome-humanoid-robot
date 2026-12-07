---
$id: ent_paper_wang_somawam_learning_how_the_body_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SomaWAM: Learning How the Body Meets the World'
  zh: 'SomaWAM: Learning How the Body Meets the World'
  ko: 'SomaWAM: Learning How the Body Meets the World'
summary:
  en: Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment.
    Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet
    their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit.
    We introduce SomaWAM, a body-grounded ...
  zh: SomaWAM 是一种“身体接地”的世界动作模型（WAM），由 Yinxi Wang、Yiming Zhang、Jiaming Liu 等人提出，用于人形机器人的全身移动操作。它在联合预测未来视频与动作的基础上，引入对机器人自身驱动状态的感知，从而显式建模身体与环境的物理交互以指导动作生成。在
    SIMPLE 基准上平均成功率达 96.7%，在 Unitree G1 人形机器人的六项真实任务中平均进度分超过最强基线 21.3 分。
  ko: Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment.
    Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet
    their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit.
    We introduce SomaWAM, a body-grounded ...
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
- world_action_model
- humanoid_loco_manipulation
- whole_body_control
- skeletal_representation
- mixture_of_transformers
- relation_code
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.04358);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.04358 SomaWAM: Learning How the Body Meets the World'
  url: https://arxiv.org/abs/2612.04358
  date: '2026-12-02'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://wang-yinxi.github.io/SomaWAM/
  accessed_at: '2026-12-07'
---

## 概述

人形机器人的移动操作需要同时理解全身运动以及与环境的物理接触，而现有世界动作模型仅依赖自我中心视角的表征，难以完整刻画全身动力学，身体与环境之间的关系也保持隐式。SomaWAM 通过多视角 2D 骨骼图增强视频预测，用颜色编码关节力矩，从而把自我中心视角下被遮蔽的身体动力学与接触相关驱动线索显式暴露出来。在此基础上，一个编码专家将身体各部分的动力学抽象为结构化、可解释的关系码，描述参与交互的身体部位与环境实体、交互类型及其随时间演化。视频、身体表征、关系码与动作被统一整合进 Mixture-of-Transformers 架构，以支持协调的全身移动操作。实验显示该方法在 SIMPLE 基准和真实机器人任务上均显著优于强基线。

## 核心内容

### 问题背景
人形机器人的移动操作（loco-manipulation）要求机器人同时掌握全身运动与和环境的物理交互。近期的 World Action Models（WAMs）通过联合预测未来视频与动作展现出潜力，但其自我中心（egocentric）表征只能部分捕捉全身动力学，身体与环境之间的关系仍是隐式的，难以直接指导动作生成。

### 方法
- **多视角 2D 骨骼图增强视频预测**：在视频预测中加入多视角 2D 骨骼图，用于捕捉全身运动，并通过颜色编码关节力矩。这类表征紧凑且与视频兼容，能够暴露自我中心视角下被遮蔽的身体动力学与接触相关的驱动线索。
- **关系码编码专家**：将身体各部位的动力学抽象为结构化、可解释的关系码（relation code），其中明确指定参与交互的身体部位与环境实体、交互类型，以及这些交互如何随时间演化。
- **统一架构**：将视频、身体表征、关系码与动作整合进统一的 Mixture-of-Transformers 架构，支持协调的全身移动操作。

### 实验设置与关键结果
- 在 SIMPLE 基准上，SomaWAM 取得 96.7% 的平均成功率，分别超过最强学习基线 21.5 个百分点、超过可访问示教的 GPT-6 Astra 12.1 个百分点。
- 在 Unitree G1 人形机器人上开展六项真实世界任务，SomaWAM 的平均进度分超过最强基线 21.3 分，展现出稳健的控制能力。
- 在 Carry Box 任务上，进一步展示了在背景与物体变化下的泛化能力。

### 结论
通过将身体驱动感知与显式的关系码引入视频-动作联合预测，SomaWAM 使身体与环境的交互从隐式变为可解释的结构化表征，在仿真基准与真实人形机器人任务上均取得显著优于基线的表现。

## Overview

Humanoid loco-manipulation requires understanding whole-body motion and physical interactions with the environment. Recent World Action Models (WAMs) have shown promise in this domain by jointly predicting future video and action, yet their egocentric representations only partially capture whole-body dynamics and leave body-environment relationships implicit. We introduce SomaWAM, a body-grounded WAM that extends joint video-action prediction with awareness of the robot's own actuation, enabling it to explicitly model its physical interactions with the environment to guide action generation. Specifically, we first augment video prediction with multi-view 2D skeletal maps that capture whole-body motion and encode joint torques through color. These compact, video-compatible representations expose body dynamics and contact-related actuation cues that are otherwise obscured from the egocentric view. Building on these representations, a coding expert abstracts body-part dynamics into structured, interpretable relation code. This code specifies the interacting body parts and environmental entities, their interaction types, and how these interactions evolve over time. We integrate these video, body representations, relation code, and actions within a unified Mixture-of-Transformers architecture to support coordinated whole-body loco-manipulation. SomaWAM achieves a 96.7% average success rate on SIMPLE benchmark, surpassing the strongest learned baseline and GPT-6 Astra with access to demonstrations by 21.5 and 12.1 percentage points, respectively. Across six real-world tasks on a Unitree G1 humanoid robot, SomaWAM outperforms the strongest baseline by 21.3 points in average progress score, demonstrating robust control. On the Carry Box task, it further demonstrates generalization across background and objects variations.

## 参考
- https://arxiv.org/abs/2612.04358
- https://wang-yinxi.github.io/SomaWAM/
