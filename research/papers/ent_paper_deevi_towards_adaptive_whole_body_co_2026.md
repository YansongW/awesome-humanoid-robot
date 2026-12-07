---
$id: ent_paper_deevi_towards_adaptive_whole_body_co_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads
  zh: Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads
  ko: Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads
summary:
  en: Humanoids sent to disaster sites, remote facilities, or space habitats will need to move equipment and clear paths.
    This can mean walking while pushing or pulling an object such as a cart, a trolley, or a chair. A common design pairs
    a learned locomotion policy with a separate upper-body controller, which is convenient as long as the hands carry nothing.
    Once the hands close on such an object, ...
  zh: 该论文研究人形机器人在抓握并拖拽轮式负载行走时的全身控制耦合问题，作者为 Sri Aditya Deevi、Guillem Casadesus Vila 和 Grace X. Gao。研究在仿真中以 Fauna Sprout 人形机器人倒退行走拉动轮式框架为场景，逐项改变条件，发现抓握姿态会使原本表现良好的速度策略失效，而针对抓握姿态微调、拖拽负载训练以及速度指令反馈回路可不同程度恢复速度与航向。
  ko: Humanoids sent to disaster sites, remote facilities, or space habitats will need to move equipment and clear paths.
    This can mean walking while pushing or pulling an object such as a cart, a trolley, or a chair. A common design pairs
    a learned locomotion policy with a separate upper-body controller, which is convenient as long as the hands carry nothing.
    Once the hands close on such an object, ...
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
- learned_locomotion_policy
- load_coupling
- sim_to_real_transfer
- velocity_feedback_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.00188);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.00188 Towards Adaptive Whole-Body Control for Humanoid Loco-Manipulation of Coupled Loads
  url: https://arxiv.org/abs/2612.00188
  date: '2026-11-30'
  accessed_at: '2026-12-07'
---

## 概述

论文关注人形机器人在灾害现场、偏远设施或太空栖息地中搬运设备、清障时“边走边推拉物体”的需求。常见设计将学习到的行走策略与独立的上肢控制器结合，但一旦双手抓握物体，手臂姿态可能超出行走策略的训练分布，且物体会根据机器人运动产生反作用力，形成耦合。作者在仿真中使用 Fauna Sprout 人形机器人拉动轮式框架并倒退行走，保持机器人、策略族与框架几何不变，逐一改变单一因素进行受控实验。结果显示抓握姿态本身即可使速度策略丧失倒退行走能力，而针对抓握姿态微调、引入拖拽负载训练以及加入速度指令反馈回路，能分别在不同负载条件下恢复速度与航向，但效果依赖于抓握建模方式与训练时是否接触负载。

## 核心内容

### 问题背景
被派往灾害现场、偏远设施或太空栖息地的人形机器人需要搬运设备、清理通道，典型任务是边走边推拉小车、推车或椅子等物体。常见方案是把学习到的行走策略与独立的上肢控制器组合，这在双手空置时很方便；但一旦双手抓握物体，手臂会保持行走策略可能从未见过的姿态，同时物体会依据机器人运动方式产生反作用力，形成运动与受力的耦合。

### 方法
作者在仿真中研究这种耦合，平台为 Fauna Sprout 人形机器人，任务是倒退行走并拉动一个轮式框架。实验保持机器人、策略族与框架几何固定，每次只改变一个因素，包括：手臂是否被固定在抓握姿态、是否针对抓握姿态微调、负载质量（2.5 kg、5 kg、10 kg）、外力方向（与手部运动方向相反 vs. 随机方向）、抓握建模方式（刚性抓握等），以及是否在速度指令上加入反馈回路。

### 实验设置与关键结果
- 手臂自由时能良好跟踪倒退速度指令的速度策略，在手臂被固定在抓握姿态后停止倒退行走。
- 针对抓握姿态微调后，可恢复 87% 的指令速度。
- 拉动 2.5 kg 框架使该比例降至 75%；在同一地面上，10 kg 框架使机器人停滞。
- 与手部运动方向相反的力（如框架产生的阻力）会使机器人减速直至停滞，而随机方向的力不会造成减速。
- 使用此类拖拽负载训练后，刚性抓握 5 kg 框架时的速度从指令的 51% 提升到 85%，但增益取决于抓握的建模方式。
- 在速度指令上加入反馈回路后，对轻框架而言，所有策略都能恢复速度与航向。
- 在曾使机器人停滞的刚性抓握 10 kg 框架上，该反馈回路使经过手部负载训练的策略达到指令速度，而未经过负载训练的策略仅达到 41%。

### 结论
人形机器人抓握并拖拽负载时，上肢姿态与负载反作用力会显著影响行走策略的表现，简单的“行走策略 + 上肢控制器”组合在抓握后不再可靠。针对抓握姿态的微调、拖拽负载训练与速度指令反馈回路是有效的补偿手段，但其效果受负载质量、抓握建模方式和训练时是否接触负载影响。

## Overview

Humanoids sent to disaster sites, remote facilities, or space habitats will need to move equipment and clear paths. This can mean walking while pushing or pulling an object such as a cart, a trolley, or a chair. A common design pairs a learned locomotion policy with a separate upper-body controller, which is convenient as long as the hands carry nothing. Once the hands close on such an object, the arms stay in a posture the locomotion policy may never have seen, and the object pushes back with forces that depend on how the robot moves. We study this coupling in simulation on the Fauna Sprout humanoid, which pulls a wheeled frame while walking backward. We keep the robot, the policy family, and the frame's geometry fixed and change one ingredient at a time. A velocity policy that tracks backward commands well with its arms free stops walking backward when its arms are held in the grasp pose. Fine-tuning it for the grasp posture recovers 87% of the commanded speed. Pulling a 2.5 kg frame lowers this to 75%, and a 10 kg frame on the same floor stalls the robot. Forces that oppose the hands' motion slow the robot toward a stall, as the frame does, while randomly directed forces do not slow it. Training with such drag loads raises the speed with a rigidly grasped 5 kg frame from 51% to 85% of the command, although the gain depends on how the grasp is modeled. A feedback loop on the velocity command then restores speed and heading on light frames for every policy. On the rigidly grasped 10 kg frame that stalled the robot, the loop brings the policies trained with hand loads to the commanded speed, but the one trained without loads to only 41% of it.

## 参考
- https://arxiv.org/abs/2612.00188
