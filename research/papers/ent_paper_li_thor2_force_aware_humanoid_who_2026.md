---
$id: ent_paper_li_thor2_force_aware_humanoid_who_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors'
  zh: 'Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors'
  ko: 'Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors'
summary:
  en: Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external
    loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas
    heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded
    tracking fidelity. We present ...
  zh: Thor2 是一个面向人形机器人的力感知全身控制框架，由 Gangyang Li、Weitao Zhang、Hongwu Wang 等研究者提出，通过学习同步的运动—力示教数据来实现接触丰富任务下的运动跟踪与全身平衡。作者搭建了融合
    VR 动作捕捉与双手三轴力传感的便携采集系统，记录时空对齐的全身位姿与手部力，并采用四阶段渐进训练与有界特征空间残差分支来缓解负载适应中的表征干扰。在 Unitree G1 上，Thor2 在保持空载跟踪精度的同时将仿真负载跟踪成功率提升至
    85.3%，并实现从仿真到真机的零样本迁移。
  ko: Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external
    loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas
    heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded
    tracking fidelity. We present ...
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
- humanoid_whole_body_control
- force_aware_control
- motion_force_priors
- imitation_learning
- sim_to_real_transfer
- vision_language_action
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.05666);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.05666 Thor2: Force-Aware Humanoid Whole-Body Control from Aligned Motion-Force Priors'
  url: https://arxiv.org/abs/2612.05666
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

人形机器人在执行接触丰富任务时，需要在外部负载下同时维持运动跟踪精度与全身平衡，但仅含运动学的示教数据缺乏同步力信息，而仿真中启发式合成的力又难以还原真实的运动—力相位耦合，甚至会损害空载跟踪表现。针对这一问题，作者提出 Thor2——一个从同步运动—力示教中学习的力感知全身控制框架。其便携采集系统将 VR 动作捕捉与双手三轴力传感结合，记录时空对齐的全身位姿与手部力，经动力学可行缩放后与大规模开源动作在随机手部扰动下混合。训练采用四阶段渐进范式，引入有界特征空间残差分支以缓解负载适应中的表征干扰，并配合状态估计器在部署时无需手部力传感器即可从观测历史中隐式推断力感知潜变量。在 Unitree G1 上，Thor2 保持空载跟踪保真度，将仿真负载跟踪成功率提升至 85.3%，并零样本迁移至真机完成多种施力任务；在高层 VLA 策略之下，还将仿真动态推拉小车的闭环自主操作成功率最多提升 50 个百分点。

## 核心内容

### 问题背景
人形机器人在接触丰富任务中必须在外载条件下兼顾运动跟踪精度与全身平衡。现有做法存在两方面局限：传统模仿学习依赖纯运动学示教，缺少同步的力信息；而在仿真中启发式合成力，难以刻画真实的运动—力相位耦合，且常常降低空载状态下的跟踪保真度。

### 方法
- **数据采集**：作者构建了一套便携式采集系统，将 VR 动作捕捉与双手三轴力传感相结合，记录在时空上对齐的全身位姿与手部力。
- **数据处理**：采集到的运动—力数据经过动力学可行缩放，并与大规模开源动作数据在随机手部扰动条件下混合。
- **训练范式**：采用四阶段渐进训练流程，并引入有界特征空间残差分支，以缓解负载适应过程中的表征干扰。
- **部署估计**：配套的状态估计器从观测历史中隐式推断力感知潜变量，使部署阶段无需手部力传感器。

### 实验设置
实验在 Unitree G1 人形机器人平台上开展，评估涵盖空载跟踪保真度、仿真负载跟踪成功率，以及从仿真到真机的零样本迁移；此外还在高层视觉—语言—动作（VLA）策略之下测试闭环自主操作表现。

### 关键结果
- 在保持空载跟踪保真度的同时，Thor2 将仿真负载跟踪成功率提升至 85.3%，比最强基线高出 7.2 个百分点。
- 实现从仿真到真机的零样本迁移，可完成多种施力任务。
- 在高层 VLA 策略之下，Thor2 使仿真中动态推拉小车的闭环自主操作成功率最多提升 50 个百分点。

### 结论
Thor2 表明，基于同步运动—力示教的力感知全身控制能够在不过度牺牲空载跟踪性能的前提下显著改善负载条件下的跟踪与平衡表现，并具备向真机与高层自主操作策略迁移的能力。

## Overview

Humanoid robots performing contact-rich tasks must maintain motion tracking accuracy and whole-body balance under external loads. However, conventional imitation learning relies on kinematic-only demonstrations lacking synchronized forces, whereas heuristic synthetic forces in simulation fail to capture realistic motion-force phase coupling and often degrade unloaded tracking fidelity. We present Thor2, a force-aware whole-body control framework learned from synchronized motion-force demonstrations. Our portable acquisition system integrates VR motion capture with bimanual 3-axis force sensing to record spatiotemporally aligned whole-body poses and hand forces, which undergo dynamics-feasible scaling and are mixed with large-scale open-source motions under random hand perturbations. Through a four-stage progressive training paradigm, Thor2 introduces a bounded feature-space residual branch to mitigate representational interference during load adaptation, paired with a state estimator that implicitly infers force-aware latents from observation history without hand force sensors at deployment. On the Unitree G1, Thor2 preserves unloaded tracking fidelity while raising simulated loaded tracking success to 85.3% (7.2 percentage points above the strongest baseline), and transfers zero-shot from simulation to the real robot for diverse forceful tasks. Beneath high-level vision-language-action (VLA) policies, Thor2 further boosts closed-loop autonomous manipulation success in simulated dynamic cart pushing and pulling by up to 50 percentage points.

## 参考
- https://arxiv.org/abs/2612.05666
