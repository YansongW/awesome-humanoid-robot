---
$id: ent_paper_he_muscleman_safe_humanoid_whole_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects'
  zh: 'MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects'
  ko: 'MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects'
summary:
  en: 'Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously
    manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in
    two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut
    down mid-task. To enable humanoids to ...'
  zh: MuscleMan 是一个面向人形机器人全身灵巧移动操作重物的通用约束感知框架，由 Haoyang He、Jay Karhade、Karan Khanna、Jinyao Zhou、Abhishek Iyer、Ali-akbar Agha-mohammadi、Sebastian
    Scherer、Xue Bin Peng 等人提出。该框架将分别预训练的全身先验与灵巧手先验融合进双流策略架构，并在自动精修的约束感知参考运动上联合微调，同时通过逐步骤控制屏障滤波器或对期望热代价的拉格朗日约束来处理各身体与手指电机的温度。在未改装的
    Unitree G1 人形机器人（配 Dex3-1 手）上，MuscleMan 完成了 20.4 kg 杠铃的挺举、14.2 kg 梯子的搬运、19.5 kg 手推车的运输以及 315 kg 托盘车的推动，所举起与搬运的质量均远超厂商额定负载。
  ko: 'Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously
    manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in
    two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut
    down mid-task. To enable humanoids to ...'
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
- whole_body_control
- dexterous_manipulation
- constraint_aware_control
- thermal_limits
- heavy_object_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.10181);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.10181 MuscleMan: Safe Humanoid Whole-Body Dexterous Loco-Manipulation of Heavy Objects'
  url: https://arxiv.org/abs/2612.10181
  date: '2026-12-07'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人全身控制虽已能复现多样的人类动作，但灵巧操作重物仍是一大难题：重载会从两方面逼近硬件极限，一是关节力矩可能超限，二是即便力矩未超限，持续负载也会使电机升温直至任务中途关机。为此，作者提出 MuscleMan，一个可应用于力矩与热限制的通用约束感知全身灵巧移动操作框架。它在双流策略架构中融合分别预训练的全身先验与灵巧手先验，并在约束感知参考运动上联合微调，这些参考运动经自动精修以保证负载下任何关节都不超过力矩与估计热限制。微调阶段还借助逐步骤控制屏障滤波器或对期望热代价的拉格朗日约束，将每个身体与手指电机的温度纳入考量。在未改装的 Unitree G1 人形机器人（配 Dex3-1 手）上，该框架完成了 20.4 kg 杠铃挺举、14.2 kg 梯子搬运、19.5 kg 手推车运输和 315 kg 托盘车推动，所举起与搬运的质量均远超厂商额定负载。

## 核心内容

### 问题背景
人形机器人全身控制的最新进展使机器人能够复现多样的人类动作，但灵巧操作重物依然困难。重载从两个层面逼近人形机器人的硬件极限：关节力矩可能超出上限；即便力矩未超限，持续负载也会使电机发热，直至任务中途关机。

### 方法
- **框架定位**：MuscleMan 是一个通用的约束感知全身灵巧移动操作框架，本文将其应用于力矩限制与热限制。
- **双流策略架构**：将分别预训练的全身先验与灵巧手先验融合到双流策略架构中。
- **约束感知参考运动**：模型在约束感知参考运动上联合微调，这些参考运动经自动精修，使负载下任何关节都不超过其力矩限制与估计热限制。
- **温度建模**：微调过程中进一步考虑每个身体电机与手指电机的温度，采用逐步骤控制屏障滤波器，或对期望热代价施加拉格朗日约束。

### 实验设置
实验在未改装的 Unitree G1 人形机器人上进行，配备 Dex3-1 手。

### 关键结果
- 完成 20.4 kg 杠铃的挺举（clean and jerk）；
- 搬运 14.2 kg 梯子；
- 运输 19.5 kg 手推车；
- 推动 315 kg 托盘车。
所举起与搬运的质量均远超厂商额定负载。

### 结论
MuscleMan 通过融合全身与灵巧手先验、精修约束感知参考运动并显式考虑电机温度，使未改装的人形机器人能够在力矩与热限制下安全地完成重物灵巧移动操作。

## Overview

Recent advances in humanoid whole-body control have enabled robots to reproduce diverse human motions, yet dexterously manipulating heavy objects remains a significant challenge. Heavy loads push a humanoid against its hardware limits in two ways: joint torques can exceed their limits, and even below them, sustained load heats the motors until they shut down mid-task. To enable humanoids to manipulate heavy objects, we present MuscleMan, a general constraint-aware framework for whole-body dexterous loco-manipulation, which we apply to torque and thermal limits. MuscleMan fuses separately pre-trained whole-body and dexterous-hand priors in a dual-stream policy architecture. The model is fine-tuned jointly on constraint-aware reference motions, which are automatically refined so that no joint exceeds its torque and estimated thermal limits under load. During fine-tuning, MuscleMan further accounts for the temperature of every body and finger motor using either a per-step control barrier filter or a Lagrangian bound on the expected thermal cost. On an unmodified Unitree G1 humanoid with Dex3-1 hands, MuscleMan performs a clean and jerk with a 20.4 kg barbell, carries a 14.2 kg ladder, transports a 19.5 kg dolly, and pushes a 315 kg pallet truck. The lifted and carried masses all far exceed the manufacturer's payload rating. Project website: https://muscleman-robot.github.io

## 参考
- https://arxiv.org/abs/2612.10181
