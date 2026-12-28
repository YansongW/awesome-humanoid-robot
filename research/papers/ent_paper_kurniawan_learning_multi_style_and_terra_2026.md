---
$id: ent_paper_kurniawan_learning_multi_style_and_terra_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives
  zh: Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives
  ko: Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives
summary:
  en: Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement
    learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data
    across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP),
    a single-stage framework that trains one ...
  zh: 本文提出 Adaptive Imitated Motion Primitives（AI-MP），一个单阶段框架，仅用每段 0.9-8.4 s 的平地单速动作片段即可训练出覆盖 12 种风格的人形机器人运动策略。该策略通过调整片段播放速率并叠加关节角残差来适应速度指令与地形。仿真中平均达到各风格标称速度的
    1.89 倍（DeepMimic 为 1.42），楼梯成功率达 99.8%，并在 Unitree G1 上零样本完成 42 次户外楼梯穿越中的 41 次。
  ko: Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement
    learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data
    across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP),
    a single-stage framework that trains one ...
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
- humanoid_locomotion
- motion_imitation
- reinforcement_learning
- terrain_adaptation
- motion_primitives
- sim_to_real
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.39146);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.39146 Learning Multi-Style and Terrain-Aware Humanoid Locomotion via Adaptive Imitated Motion Primitives
  url: https://arxiv.org/abs/2612.39146
  date: '2026-12-23'
  accessed_at: '2026-12-28'
- id: src_002
  type: website
  title: Project page
  url: https://tohoku-neurobotics.github.io/aimp
  accessed_at: '2026-12-28'
---

## 概述

多样化的运动风格有助于人形机器人表达意图并获得社会接受，但用深度强化学习让每种风格既可控又能适应地形，通常需要专门的奖励设计、跨速度与跨地形的动作数据，或额外的网络与训练阶段。作者提出 AI-MP，一种单阶段框架：每种风格只需一段平地、单一速度的动作片段（时长 0.9-8.4 s），即可训练出统一策略，共覆盖 12 种风格。策略通过调节片段播放速率并叠加关节角残差，使动作适应速度指令与地形变化。仿真结果显示，AI-MP 平均达到各风格标称速度的 1.89 倍，楼梯成功率 99.8%，且模仿误差更低；在未显式规定播放速率的奖励下，策略自发学会提高播放速率以加速并形成适合楼梯踏面的短快步态。其能量特性接近人类，匹配速度下的运输成本在平地低 42-50%、楼梯低 18-33%。部署到 Unitree G1 后，AI-MP 在七种风格下零样本完成 42 次户外楼梯穿越中的 41 次，并保持风格可区分。

## 核心内容

### 问题背景
人形机器人的多样化运动风格能够传达意图、提升社会接受度。然而在深度强化学习（DRL）框架下，要让每种风格同时具备可控性与地形适应性，往往依赖针对性的奖励函数、覆盖多速度与多地形的动作数据，或额外的网络结构与多阶段训练流程，成本较高。

### 方法：AI-MP
- **数据需求极低**：每种风格仅需一段平地、单一速度的动作片段，片段时长为 0.9-8.4 s，共覆盖 12 种风格。
- **单阶段训练**：用一个策略统一学习全部风格，无需分阶段训练或额外网络。
- **自适应机制**：策略通过调整动作片段的播放速率（playback rate），并叠加关节角残差（joint-angle residuals），使模仿动作适配速度指令与地形。
- **无显式速率奖励**：奖励中并未规定播放速率，策略自行学会提高播放速率，既用于加速，也用于生成适合楼梯踏面的短而快的步态。

### 实验设置与关键结果
- **仿真速度能力**：平均达到各风格标称速度的 1.89 倍，对比方法 DeepMimic 为 1.42 倍，且模仿误差更低。
- **楼梯能力**：楼梯成功率达 99.8%，模仿误差同样低于对比方法。
- **能量特性**：表现出类人的能量学特征，匹配速度下的运输成本（cost of transport）在平地比端到端 DRL 低 42-50%，在楼梯低 18-33%。
- **实机部署**：零样本部署于 Unitree G1，在七种风格下完成 42 次户外楼梯穿越中的 41 次，同时保持各风格之间的可区分性。

### 结论
AI-MP 以极简的动作数据与单阶段训练，实现了多风格、速度可控且地形自适应的人形机器人运动，在速度、楼梯成功率、模仿精度与能量效率上均优于对比方法，并具备良好的实机零样本迁移能力。

## Overview

Diverse locomotion styles help humanoid robots communicate intent and gain social acceptance. With deep reinforcement learning (DRL), making each style controllable and terrain-adaptive typically requires dedicated rewards, motion data across speeds and terrains, or extra networks and training stages. We present Adaptive Imitated Motion Primitives (AI-MP), a single-stage framework that trains one policy for 12 styles from one flat-ground, single-speed clip each (0.9-8.4 s). The policy adapts each clip to velocity commands and terrain by adjusting its playback rate and adding joint-angle residuals. In simulation, AI-MP reaches 1.89 times each style's nominal speed on average (vs. DeepMimic's 1.42) and 99.8% stair success, with lower imitation error in both cases. Without a reward prescribing the playback rate, the policy learns to raise it both to speed up and to take short, quick steps that fit stair treads. AI-MP shows humanlike energetics, with matched-speed cost of transport 42-50% (flat) and 18-33% (stairs) below end-to-end DRL. Deployed zero-shot on a Unitree G1, AI-MP completes 41 of 42 outdoor stair crossings across seven styles while keeping them distinct.

## 参考
- https://arxiv.org/abs/2612.39146
- https://tohoku-neurobotics.github.io/aimp
