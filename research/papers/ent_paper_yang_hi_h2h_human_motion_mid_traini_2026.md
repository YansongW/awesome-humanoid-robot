---
$id: ent_paper_yang_hi_h2h_human_motion_mid_traini_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning'
  zh: 'Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning'
  ko: 'Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning'
summary:
  en: Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly
    to collect through humanoid teleoperation. While internet data offer a scalable alternative, effective transfer requires
    both visual and motion alignment with target tasks. We propose Hi-H2H, a framework that introduces task-oriented human
    data as an intermediate training stage ...
  zh: Hi-H2H 是一个面向人形机器人学习的数据高效框架，由 Ming Yang、Lulu Tang 等人提出，在策略预训练与真机后训练之间引入以任务为导向的人类数据作为中间训练阶段。团队构建了一套可穿戴采集系统，无需实体机器人即可同步记录第一视角视频、全身运动与手部运动，并比较了三种运动监督接口。在两种策略骨干与五个长时程任务上，该方法配合
    GR00T 达到 84% 成功率、配合 FasterWAM 达到 76%，在匹配纯机器人训练效果的同时将真机示教时间最多减少 66.7%。
  ko: Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly
    to collect through humanoid teleoperation. While internet data offer a scalable alternative, effective transfer requires
    both visual and motion alignment with target tasks. We propose Hi-H2H, a framework that introduces task-oriented human
    data as an intermediate training stage ...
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
- human_motion_pretraining
- data_efficient_learning
- wearable_motion_capture
- motion_supervision
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.40758);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.40758 Hi-H2H: Human Motion Mid-Training for Data-Efficient Humanoid Learning'
  url: https://arxiv.org/abs/2612.40758
  date: '2026-12-24'
  accessed_at: '2026-12-28'
---

## 概述

长时程全身移动操作的学习依赖多样且时序连贯的示教数据，而通过人形机器人遥操作采集这类数据成本高昂。Hi-H2H 提出将任务导向的人类数据作为策略预训练与真机后训练之间的中间训练阶段，以缓解数据瓶颈。为此作者搭建了一套可穿戴系统，在任务执行过程中同步采集第一视角视频、全身运动与手部运动，全程无需实体机器人参与。研究进一步考察了三种运动监督接口：人类空间位姿、机器人空间关节目标以及基于仿真的控制器跟踪，结果显示机器人空间关节监督在运动预测上优于人类空间位姿。在两种策略骨干和五个长时程任务上的实验表明，Hi-H2H 配合 GR00T 取得 84% 成功率、配合 FasterWAM 取得 76%，与纯机器人训练相当，同时将真机示教时间最多降低 66.7%。

## 核心内容

### 问题背景
长时程全身移动操作（loco-manipulation）策略的学习需要大量多样且时序连贯的示教数据，而通过人形机器人遥操作采集这些数据代价高昂。互联网数据虽然具备可扩展性，但要有效迁移到目标任务，需要在视觉与运动两个层面都与目标任务对齐。

### 方法
Hi-H2H 的核心思路是在策略预训练与真机后训练之间插入一个以任务为导向的人类数据中间训练阶段。

- **可穿戴采集系统**：在任务执行过程中同步捕获第一视角视频、全身运动与手部运动，不依赖实体机器人即可完成数据采集。
- **三种运动监督接口**：作者对比了人类空间位姿、机器人空间关节目标，以及基于仿真的控制器跟踪三种监督形式。
- **关键发现**：机器人空间关节监督在运动预测上优于人类空间位姿监督。

### 实验设置
实验覆盖两种策略骨干（GR00T 与 FasterWAM）以及五个长时程任务。

### 关键结果
- 配合 GR00T 的成功率为 84%。
- 配合 FasterWAM 的成功率为 76%。
- 上述表现与纯机器人训练相当，同时真机示教时间最多减少 66.7%。

### 结论
将任务导向的人类数据作为中间训练阶段，能够在保持与纯机器人训练相当成功率的前提下显著降低真机示教成本，为数据高效的人形机器人全身移动操作学习提供了一条可行路径。

## Overview

Learning long-horizon whole-body loco-manipulation requires diverse, temporally coherent demonstrations that are costly to collect through humanoid teleoperation. While internet data offer a scalable alternative, effective transfer requires both visual and motion alignment with target tasks. We propose Hi-H2H, a framework that introduces task-oriented human data as an intermediate training stage between policy pretraining and real-robot post-training. We build a wearable system to synchronously capture egocentric video, whole-body motion, and hand motion during task execution, without requiring a physical robot. We further investigate three motion-supervision interfaces: human-space poses, robot-space joint targets, and simulation-based controller tracking. Our results show that robot-space joint supervision improves motion prediction over human-space poses. Across two policy backbones and five long-horizon tasks, Hi-H2H achieves success rates of \textbf{84\%} with GR00T and 76\% with FasterWAM, matching robot-only training while reducing real-robot demonstration time by up to 66.7\%.

## 参考
- https://arxiv.org/abs/2612.40758
