---
$id: ent_paper_ghorbani_plausible_is_not_executable_wh_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot'
  zh: 'Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot'
  ko: 'Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot'
summary:
  en: Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and
    their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree
    G1 can execute. We send 7,920 motions from four generators through one retargeting pipeline to two independently trained
    tracking controllers, which agree on ...
  zh: 该研究检验了文本到动作生成领域常用的运动学指标（如脚部滑移、地面穿透与悬浮）能否预测生成动作在仿真 Unitree G1 人形机器人上的可执行性。作者将来自四个生成器的 7,920 条动作经同一重定向流程送入两个独立训练的跟踪控制器，发现执行成功率主要由动作强度（尤其是腾空高度）决定，而非这些指标。在固定强度后，运动学指标对预测执行几乎无额外贡献，剩余差异主要来自姿态有效性（如左右骨骼互换）。
  ko: Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and
    their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree
    G1 can execute. We send 7,920 motions from four generators through one retargeting pipeline to two independently trained
    tracking controllers, which agree on ...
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
- text_to_motion
- humanoid_robot
- motion_retargeting
- motion_tracking
- evaluation_metrics
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.00551);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.00551 Plausible Is Not Executable: What Text-to-Motion Metrics Miss on a Simulated Humanoid Robot'
  url: https://arxiv.org/abs/2612.00551
  date: '2026-11-30'
  accessed_at: '2026-12-07'
---

## 概述

文本到动作生成器通常以脚部滑移、地面穿透和悬浮等运动学指标来评判，而这些输出如今被用于驱动机器人。本文作者 Saeed Ghorbani 将四个生成器产生的 7,920 条动作通过同一重定向流程送入两个独立训练的跟踪控制器，检验这些指标能否预测仿真 Unitree G1 的可执行性。两个控制器在多数判定上一致（总体 Cohen's kappa 为 0.82），结果显示执行与否主要取决于动作强度，尤其是腾空高度：腾空低于 0.2 秒时成功率为 87% 至 91%，而腾空 0.4 秒及以上时降至 23% 至 26%。在固定强度后，各运动学指标对预测能力的提升很小，剩余差异主要来自姿态有效性，例如脚相对躯干朝后的动作失败率高达 84% 与 95%，其中多数是左右互换的骨架。作者据此建议按强度分档报告成功率，并指出结论仅适用于所研究的仿真机器人、控制器、流程与判定标准。

## 核心内容

### 问题背景
文本到动作生成器目前主要以运动学指标（脚部滑移、地面穿透、悬浮等）来评价，而这些生成的动作已被用于驱动机器人。本文要检验的问题是：这些指标能否预测哪些生成动作可以被仿真 Unitree G1 实际执行。

### 方法
- 数据：来自四个生成器的 7,920 条动作。
- 流程：所有动作经同一个重定向流程处理，送入两个独立训练的跟踪控制器。
- 判定：控制器采用基于高度的规则判定动作是否可执行。
- 一致性检验：两个控制器在多数判定上一致，总体 Cohen's kappa 为 0.82，在按腾空长度分档时为 0.62 至 0.78。

### 关键结果
- 执行与否主要取决于动作强度，尤其是腾空高度：腾空低于 0.2 秒时成功率为 87% 至 91%，腾空 0.4 秒及以上时降至 23% 至 26%。
- 两个控制器在长时间、高腾空的动作上均不离地，因此这部分结果描述的是控制器而非机器人本身。
- 固定强度后，运动学指标增益很小：在关节上计算时，没有任何指标能把四个强度描述子的 AUROC 提升超过 0.013。
- 若改以机器人对其所执行动作的跟随程度来评判，滑移与加加速度（jerk）略有增益，秩相关最多提升 0.03。
- 剩余差异主要来自姿态有效性：脚相对躯干朝后的动作失败率为 84% 与 95%，其他动作为 30%；其中几乎都是左右互换的骨架，把标签纠正后其执行率与同类动作相当（63% 与 65%）。
- 平衡指标在此类检查之外增益很小。
- 由于失败与强度相关，best-of-N 选择大多保留对机器人要求最低的样本，生成器之间的部分差异来自其动作对机器人的要求程度。

### 结论
作者建议按强度分档报告成功率。上述发现仅适用于本文所研究的仿真机器人、控制器、流程与判定标准。

## Overview

Text-to-motion generators are judged by kinematic metrics such as foot skating, ground penetration and floating, and their output now drives humanoid robots. We test whether these metrics predict which generated motions a simulated Unitree G1 can execute. We send 7,920 motions from four generators through one retargeting pipeline to two independently trained tracking controllers, which agree on most verdicts (Cohen's kappa 0.82 overall, 0.62 to 0.78 within bands of flight length). Under these controllers and their height-based rule, execution depends mostly on how intense a motion is, above all how high it rises: the success rate falls from 87 to 91% for flights under 0.2 s to 23 to 26% for flights of 0.4 s or more. Neither controller leaves the ground on long, high flights, so this part describes the controllers rather than the robot. Once intensity is held fixed, the metrics add little: computed on joints, none raises the AUROC of four intensity descriptors by more than 0.013. Judged instead by how closely the robot follows the motions it executes, skating and jerk add a little (at most 0.03 in rank correlation). Most of what remains is pose validity. Motions whose feet point backwards relative to the trunk fail 84% and 95% of the time, against 30% for the others. Nearly all are skeletons with left and right swapped; with the labels put back, they execute as often as comparable motions (63% and 65%). A balance metric adds little beyond such a check. Because failure follows intensity, best-of-N selection mostly keeps the sample that asks least of the robot, and part of the differences between generators comes from how much their motions ask. We recommend reporting success per intensity band. The findings hold for the simulated robot, controllers, pipeline and criterion studied here.

## 参考
- https://arxiv.org/abs/2612.00551
