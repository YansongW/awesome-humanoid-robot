---
$id: ent_paper_kim_keep_in_touch_kit_preserving_t_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video'
  zh: 'Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video'
  ko: 'Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated Human Video'
summary:
  en: Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate
    one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated
    contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents
    when and where the body ...
  zh: Keep-In-Touch (KIT) 由 Hojune Kim、Vishal Subbiah、Kota Kondo、Evonne Johnson、Timothy Chen 与 Mac Schwager 提出，用于解决从生成式人类视频学习人形机器人全身移动操作时接触信息丢失的问题。该方法在生成的演示中显式表示身体与物体、地面接触的时机与位置，并用同一套接触信息同时指导三维人体重建、向带灵巧手的人形机器人重定向以及基于可微世界模型的策略学习。在三个多物体任务上，KIT
    取得 83.8%–92.5% 的成功率，且每个策略平均仅需 2.7 GPU 小时。
  ko: Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate
    one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated
    contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents
    when and where the body ...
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
- contact_aware_retargeting
- video_generation
- differentiable_world_model
- dexterous_hands
- imitation_learning
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.37691);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.37691 Keep-In-Touch (KIT): Preserving Task-Critical Contact in Humanoid Loco-Manipulation Using Generated
    Human Video'
  url: https://arxiv.org/abs/2612.37691
  date: '2026-12-22'
  accessed_at: '2026-12-28'
---

## 概述

为每个新的人形机器人移动操作任务录制人类演示代价高昂，而用视频模型从一张图像和一条指令生成演示又会在三维重建与重定向环节引入误差，使手部偏离演示中的接触位置，迫使策略重新摸索如何抓取物体。KIT 的核心思路是在生成的演示中记录身体何时、何处与物体及地面接触，并让这些接触信息贯穿三维人体重建、向带灵巧手的人形机器人重定向，以及借助机器人与多个物体的可微世界模型进行的策略学习。作者在三个多物体任务上评估该方法，每个任务仅从一段生成视频学习，包括将箱子装载到带轮载具上并握住把手推动载具等。结果显示，重定向后的手部在超过 99% 的评估手部帧中满足参考的接近度与穿透判据，而仅看交付成功率会掩盖抓取保真度的巨大差异。作者还在真实的 Unitree G1 人形机器人上演示了全部三个任务。

## 核心内容

### 问题背景
- 为每个新的人形机器人移动操作（loco-manipulation）任务录制人类演示成本高。
- 视频模型可从一张图像和一条指令生成演示，但三维重建与重定向误差会使手部偏离演示中的接触位置，导致策略必须重新学习如何抓取每个物体。

### 方法
- KIT 在生成的演示中表示身体与物体、地面接触的**时机与位置**。
- 同一套接触信息被用于三个环节：
  - 指导三维人体重建；
  - 指导向带灵巧手的人形机器人重定向；
  - 通过机器人与多个物体的可微世界模型进行策略学习。
- 训练中若移除接触监督，三个任务的成功率均下降。

### 实验设置
- 评估三个多物体任务，每个任务仅从一段生成视频学习。
- 任务示例：人形机器人将箱子装载到带轮载具上，并握住把手移动载具。
- 对比基线包括 OmniRetarget 参考与 PPO。
- 在真实 Unitree G1 人形机器人上演示全部三个任务。

### 关键结果
- 重定向后的手部在超过 99% 的评估手部帧中满足参考的接近度与穿透判据。
- 仅看交付成功率会掩盖抓取保真度差异：在行李箱任务上，基于 KIT 与 OmniRetarget 参考训练的策略交付成功率均为 98.1%，但同时复现演示抓取的比例分别为 92.5% 与 17.2%。
- 三个任务上 KIT 的成功率为 83.8%–92.5%。
- 移除训练中的接触监督会使三个任务的成功率全部下降。
- KIT 每个策略平均耗时 2.7 GPU 小时。
- 在相同模拟器步数下，PPO 在测试中未完成任何交付；在修改设置的延长运行中，PPO 需 10–18 倍的步数才在验证中首次交付两个物体。

### 结论
在生成式人类视频演示中保留任务关键接触信息，可同时提升重定向的接触保真度与策略学习效率，并在真实人形机器人上验证了可行性。

## Overview

Recording human demonstrations for every new humanoid loco-manipulation task is costly. A video model can instead generate one from an image and an instruction. Errors in 3D reconstruction and retargeting can shift the hands away from the demonstrated contacts, leaving the policy to rediscover how to grasp each object. We present Keep-In-Touch (KIT), which represents when and where the body contacts objects and the floor in a generated demonstration. The same contacts guide 3D human reconstruction, retargeting to a humanoid with dexterous hands, and policy learning through a differentiable world model of the robot and multiple objects. We evaluate KIT on three multi-object tasks, each learned from one generated video. The humanoid loads a box onto a wheeled carrier and moves the carrier by its handle. The retargeted hands meet the reference proximity and penetration criteria in over 99% of evaluated hand-frames. Successful delivery alone can conceal substantial differences in grasp fidelity. On the suitcase task, policies trained on KIT and OmniRetarget references both deliver the load in 98.1% of trials, yet only 92.5% and 17.2%, respectively, also reproduce the demonstrated grasps. Across all three tasks, KIT achieves 83.8-92.5% success. Removing contact supervision during training lowers success on all three tasks. KIT averages 2.7 GPU hours per policy. With the same number of simulator steps, PPO completes no deliveries in testing. In extended runs with modified settings, PPO first delivers both objects in validation after 10-18 times as many steps. We demonstrate all three tasks on a real Unitree G1 humanoid. Project website: https://hojjunekim.github.io/kit

## 参考
- https://arxiv.org/abs/2612.37691
