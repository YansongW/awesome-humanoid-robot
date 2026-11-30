---
$id: ent_paper_hidaka_learning_a_whole_body_pivot_wa_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid
  zh: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid
  ko: Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid
summary:
  en: Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied
    on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest
    between successive rotations. However, few studies have developed a single learned controller for humanoid pivot walking.
    In this paper, we propose a single ...
  zh: 本文提出一种用于人形机器人搬运过重箱体的全身枢轴行走步态学习方法。由 Rikuto Hidaka、Tsung-Yuan Chen 与 Kento Kawaharazuka 完成，核心是单一强化学习策略，联合协调迈步、平衡控制与物体操作，并借助交替枢轴运动奖励和随物体位移推进的相位参考进行训练。仿真中验证了人形机器人可枢轴转动箱体，部署时微调为不依赖物体状态的周期时钟版本，实机上五次试验均将箱体向前搬运超过
    1 m。
  ko: Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied
    on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest
    between successive rotations. However, few studies have developed a single learned controller for humanoid pivot walking.
    In this paper, we propose a single ...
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
- pivot_walking
- reinforcement_learning
- object_transport
- sim_to_real
- whole_body_control
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.33828);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2611.33828 Learning a Whole-Body Pivot-Walking Gait for Heavy-Box Transport with a Humanoid
  url: https://arxiv.org/abs/2611.33828
  date: '2026-11-25'
  accessed_at: '2026-11-30'
- id: src_002
  type: website
  title: Project page
  url: https://uni963.github.io/pivot-walking/
  accessed_at: '2026-11-30'
- id: src_003
  type: website
  title: Project page
  url: https://youtu.be/8lKDYrlzyZ4
  accessed_at: '2026-11-30'
---

## 概述

枢轴行走使人能够搬运无法抬起的重物，但以往人形机器人研究多依赖将操作与迈步分开规划、每次旋转之间让物体静止的序列方案，鲜有单一学习控制器实现枢轴行走。本文提出一个统一的强化学习策略，同时协调迈步、平衡与物体操作，训练中采用鼓励交替枢轴运动的奖励，并以随物体位移推进的相位参考作为引导。仿真实验确认人形机器人能够枢轴转动箱体；为便于部署，作者将策略微调为不感知物体、改用周期时钟的版本。在真实机器人上，该策略在全部五次试验中均将箱体向前搬运超过 1 m，每次试验均以基座倾斜安全停止告终，表明协调的人形枢轴行走可通过强化学习习得，并能在无直接物体状态感知的情况下迁移到实体人形机器人。

## 核心内容

### 问题背景
人类可通过枢轴行走搬运过重而无法抬起的物体。现有人形机器人研究多采用分阶段规划序列：物体操作与迈步分别执行，且在相邻两次旋转之间让物体静止。针对人形枢轴行走的单一学习控制器研究仍然较少。

### 方法
- 提出单一强化学习策略，联合协调迈步、平衡控制与物体操作。
- 训练奖励鼓励交替枢轴运动。
- 使用随物体位移推进的相位参考作为引导信号。
- 为部署需要，将策略微调为不感知物体的版本，改用周期时钟替代进度参考。

### 实验设置与结果
- 仿真：确认人形机器人能够枢轴转动箱体。
- 实机：部署的策略在全部五次试验中均将箱体向前搬运超过 1 m。
- 每次试验均以基座倾斜安全停止结束。

### 结论
结果表明，协调的人形枢轴行走可通过强化学习习得，并可在无直接物体状态感知的条件下迁移到实体人形机器人。

## Overview

Through pivot walking, humans can transport objects that are too heavy to lift. Previous humanoid studies have relied on planned sequences in which object manipulation and stepping are executed separately and the object is brought to rest between successive rotations. However, few studies have developed a single learned controller for humanoid pivot walking. In this paper, we propose a single reinforcement-learning policy that jointly coordinates stepping, balance control, and object manipulation. The policy is trained using rewards that promote alternating pivot motions and a phase reference that progresses according to the displacement of the object. In simulation, we confirmed that the humanoid can pivot a box. For deployment, we fine-tuned the policy into an object-blind version that follows a periodic clock instead of the progress reference. On the real robot, the deployed policy transported the box forward by more than 1 m in all five trials; each trial ended at a base-tilt safety stop. These results demonstrate that coordinated humanoid pivot walking can be learned with reinforcement learning and transferred to a physical humanoid robot without direct object-state sensing.

## 参考
- https://arxiv.org/abs/2611.33828
- https://uni963.github.io/pivot-walking/
- https://youtu.be/8lKDYrlzyZ4
