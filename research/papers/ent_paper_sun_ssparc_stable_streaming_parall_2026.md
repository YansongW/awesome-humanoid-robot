---
$id: ent_paper_sun_ssparc_stable_streaming_parall_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller'
  zh: 'SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller'
  ko: 'SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller'
summary:
  en: 'Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands
    more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently
    coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key
    limitations: kinematic motion generators ...'
  zh: SSPARC 是一个统一框架，可将在线多轨自然语言时间线直接转换为物理可执行的人形机器人全身运动。该工作由 Jinyi Sun、Zuxing Lu、Yangsong Zhang、Han Zhou、Kangjie Ye、Ivan Laptev
    与 Xingxing Zuo 完成。其生成器在人形运动空间中原生运行，结合部件感知因果自编码器与区间感知 rectified-flow 去噪器，并通过根平滑微调抑制 token 边界不连续；控制器则借助可微世界模型训练统一全身策略，并集成隐藏参考跌倒恢复与跌倒状态课程。在
    HumanML3D-G1 上，生成器文本对齐接近真值（R@3 为 0.866 对 0.876），FID 相比最强机器人原生基线降低超过 40 倍（0.015 对 0.621）；物理仿真中在 HumanML3D-G1 与 BABEL-G1
    上分别达到 97.1% 与 95.2% 的执行成功率，并零样本迁移至实体 Unitree G1。
  ko: 'Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands
    more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently
    coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key
    limitations: kinematic motion generators ...'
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
- humanoid_control
- whole_body_control
- streaming_generation
- fall_recovery
- rectified_flow
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.39819);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.39819 SSPARC: Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller'
  url: https://arxiv.org/abs/2612.39819
  date: '2026-12-23'
  accessed_at: '2026-12-28'
- id: src_002
  type: website
  title: Project page
  url: https://rcl-robotics.github.io/ssparc-project/
  accessed_at: '2026-12-28'
---

## 概述

自然语言为人形机器人控制提供了直观接口，但真实交互要求机器人能够即时纳入新到达的指令，同时协调身体各部位的独立动作。现有生成器—跟踪器方法存在两方面局限：运动学生成器难以在机器人空间中直接同时支持流式与多轨组合而不产生重定向伪影，而全身控制器在陌生的生成组合上性能下降且缺乏自主跌倒恢复能力。SSPARC 通过在人形运动空间中原生运行的部件感知因果自编码器与区间感知 rectified-flow 去噪器生成参考运动，并以根平滑微调抑制 token 边界不连续。为弥合生成参考与物理控制之间的分布差距，该方法用冻结生成器的输出流扩充控制器运动库，并通过可微世界模型训练单一统一全身策略，同时整合隐藏参考跌倒恢复与跌倒状态课程。实验显示其在 HumanML3D-G1 上的文本对齐接近真值、FID 大幅优于机器人原生基线，并在仿真与实体 Unitree G1 上验证了流式多轨控制、自主跌倒恢复与运动恢复能力。

## 核心内容

### 问题背景
自然语言是控制人形机器人的直观接口，但真实场景中的交互并非执行孤立提示：机器人需要边运行边纳入新到达的指令，并同时协调身体不同部位的独立动作。现有生成器—跟踪器范式存在两个关键短板：
- 运动学运动生成器难以在机器人空间中直接联合支持流式生成与多轨组合，且容易引入重定向伪影；
- 全身控制器在未见过的生成组合上性能退化，并且缺少自主跌倒恢复能力。

### 方法
SSPARC 是一个统一框架，将在线多轨语言时间线直接翻译为物理可执行的全身人形运动。

**生成器**
- 在人形运动空间中原生运行，采用部件感知因果自编码器（part-aware causal autoencoder）；
- 使用区间感知 rectified-flow 去噪器（interval-aware rectified-flow denoiser）；
- 通过根平滑微调（root-smoothness fine-tuning）抑制 token 边界处的不连续。

**控制器**
- 为缩小生成参考与物理控制之间的分布差距，用冻结生成器产生的运动流扩充控制器的运动库；
- 通过可微世界模型（differentiable world model）训练单一统一的全身策略；
- 集成隐藏参考跌倒恢复（hidden-reference fall recovery）与跌倒状态课程（fall-state curriculum）。

### 实验设置与关键结果
**生成质量（HumanML3D-G1）**
- 文本对齐接近真值：R@3 为 0.866，真值为 0.876；
- FID 为 0.015，相比最强机器人原生基线的 0.621 降低超过 40 倍。

**物理仿真**
- HumanML3D-G1 执行成功率 97.1%；
- BABEL-G1 执行成功率 95.2%；
- 根相对 MPJPE 最低，分别为 16.8 mm 与 18.0 mm。

**实体迁移**
- 零样本迁移至实体 Unitree G1；
- 实现实时流式多轨控制、自主跌倒恢复与运动恢复。

### 结论
SSPARC 将流式多轨语言生成与全身物理控制统一在同一框架内，在生成质量、仿真执行成功率与实体机器人零样本迁移方面均取得验证结果，并具备自主跌倒恢复与运动恢复能力。

## Overview

Natural language offers an intuitive interface for controlling humanoid robots, yet real-world interaction demands more than executing isolated prompts: a robot must incorporate newly arriving instructions on the fly while concurrently coordinating independent actions across body parts. However, existing generator-tracker approaches still face two key limitations: kinematic motion generators struggle to jointly support streaming and multi-track composition directly in robot space without retargeting artifacts, while whole-body controllers often degrade on unfamiliar generated compositions and lack autonomous recovery from falls. We present Stable Streaming Parallel Text-to-Motion Humanoid Robot Controller (SSPARC), a unified framework that translates online multi-track language timelines directly into physically executable whole-body humanoid motion. Our generator operates natively in humanoid motion space via a part-aware causal autoencoder and an interval-aware rectified-flow denoiser, refined with root-smoothness fine-tuning to suppress token-boundary discontinuities. To close the distribution gap between generated references and physical control, we augment the controller's motion library with streams from the frozen generator and train a single unified whole-body policy through a differentiable world model, integrating hidden-reference fall recovery with a fall-state curriculum. On HumanML3D-G1, our generator approaches ground-truth text alignment (R@3 of 0.866 vs. 0.876) and reduces FID by over $40\times$ relative to the strongest robot-native baseline (0.015 vs. 0.621). In physics simulation, SSPARC achieves 97.1% and 95.2% execution success on HumanML3D-G1 and BABEL-G1 with the lowest root-relative MPJPE (16.8 and 18.0 mm), and transfers zero-shot to a physical Unitree G1 for live streaming multi-track control, autonomous fall recovery, and motion resumption.

## 参考
- https://arxiv.org/abs/2612.39819
- https://rcl-robotics.github.io/ssparc-project/
