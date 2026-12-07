---
$id: ent_paper_heyrman_terrain_grounded_imagination_a_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model'
  zh: 'Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model'
  ko: 'Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World Model'
summary:
  en: Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to
    calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires
    fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such
    a model would also have to predict ...
  zh: 该论文提出 terrain-grounded imagination（TGI），一种利用世界模型训练感知型足式机器人运动的框架。作者为 Matthias Heyrman 与 Marco Hutter。核心思路是让世界模型只学习机器人对预生成地形的响应，而奖励、终止与感知输入均由地形几何的可微查询计算，从而避免世界模型预测地形本身。相比
    PPO，TGI 在成功率上持平或更优，人形机器人在 2.5D 地形上训练时间减少 6.1 倍，接触密集型四足运动减少 4.9 倍。
  ko: Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to
    calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires
    fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such
    a model would also have to predict ...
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
- world_model
- legged_locomotion
- model_based_reinforcement_learning
- terrain_awareness
- contact_force
- differentiable_simulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2611.41771);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.41771 Terrain-Grounded Imagination: A Recipe for Training Perceptive Legged Locomotion through a World
    Model'
  url: https://arxiv.org/abs/2611.41771
  date: '2026-11-30'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://github.com/leggedrobotics/terrain-grounded-imagination
  accessed_at: '2026-12-07'
---

## 概述

无模型强化学习训练感知型足式运动时，需要在每个时间步向仿真器查询状态转移，累计可达数十亿次，采集成本高昂。世界模型作为可学习的可微转移函数，能够减少所需仿真步数，但通常还需预测机器人所处地形及由此产生的感知输入。由于地形在训练前已生成、在仿真中已知，TGI 让世界模型仅学习机器人对预生成地形的响应，奖励、终止与机器人感知则通过对地形几何的可微查询获得；地形或感知发生变化时只需改变查询，而无需重新学习世界模型。作者在需要接触密集型攀爬的 3D 地形上训练策略，并展示利用 3D 感知通过悬垂结构。世界模型额外预测机器人各身体的接触力，使接触力奖励可在想象中计算，同时在地形边缘截断梯度可减少摔倒。与 PPO 相比，TGI 策略成功率持平或更高，但人形机器人摔倒次数更多。

## 核心内容

### 问题背景
无模型强化学习（如 PPO）训练感知型足式运动策略时，每个时间步都要查询仿真器计算状态转移，累计查询次数可达数十亿次，导致训练时间长、采集成本高。基于模型的强化学习借助世界模型（可学习的可微转移函数）减少仿真器交互，但通常世界模型还需预测地形以及策略的感知输入。

### 方法
- 提出 terrain-grounded imagination（TGI）：地形在训练前已生成且在仿真中已知，因此世界模型只学习机器人如何响应预生成地形，不负责预测地形本身。
- 奖励、终止条件与机器人感知均由对地形几何的可微查询计算；当地形或感知发生变化时，只需改变查询，而无需改变世界模型所学内容。
- 世界模型预测机器人每个身体的接触力，使接触力相关奖励可在想象中计算。
- 在地形边缘处截断梯度，以减少摔倒。

### 实验设置
- 策略在需要接触密集型运动才能攀爬的 3D 地形上训练。
- 展示利用 3D 感知从悬垂结构下方通过。
- 与使用默认设置的 PPO 仿真训练进行对比。

### 关键结果
- TGI 策略的成功率与 PPO 持平或更高；但人形机器人的摔倒次数更多。
- 相同迭代次数下，人形机器人在 2.5D 地形上的运动训练时间减少 6.1 倍。
- 接触密集型四足运动训练时间减少 4.9 倍。

### 结论
TGI 通过将地形作为已知的可微查询来源、让世界模型专注于机器人响应，在保持或提升成功率的同时显著缩短训练时间，并支持接触力奖励与 3D 感知行为。

## Overview

Model-free reinforcement learning for perceptive legged locomotion queries the simulator up to billions of times to calculate state transitions at every time step. A world model is a learned, differentiable transition function that requires fewer simulator steps to learn, and model-based reinforcement learning uses it to reduce collection time. Typically, such a model would also have to predict the environment that the robot walks on and the resulting perceptive inputs for the policy. However, the terrain is generated before training and is therefore already known in simulation. We present terrain-grounded imagination (TGI), in which the world model only learns how the robot responds to a pre-generated terrain, and rewards, terminations, and robot perception are computed from differentiable queries of the terrain geometry. New terrain or perception changes the query rather than what the world model learns. Policies are trained on 3D terrains that require contact-rich locomotion for climbing, and we demonstrate using 3D perception to pass under overhangs. A world model that predicts the contact force on every body of the robot also makes rewards on contact forces available in imagination, and cutting the gradient at terrain edges reduces falls. Compared to training in simulation with proximal policy optimization (PPO), TGI policies match or exceed its success rate, with more falls for the humanoid. Training for the same number of iterations takes 6.1x less time for humanoid locomotion on 2.5D terrain and 4.9x less time for contact-rich quadruped locomotion, for which PPO uses default settings.

## 参考
- https://arxiv.org/abs/2611.41771
- https://github.com/leggedrobotics/terrain-grounded-imagination
