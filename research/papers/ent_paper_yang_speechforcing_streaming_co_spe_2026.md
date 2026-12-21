---
$id: ent_paper_yang_speechforcing_streaming_co_spe_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots'
  zh: 'SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots'
  ko: 'SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots'
summary:
  en: Generating expressive humanoid motion from speech is essential for natural human-robot interaction. While recent methods
    have begun to generate motion directly for robot embodiments, achieving coherent and responsive motion during continuous
    speech remains challenging. Existing approaches typically rely on window-based generation, which is fundamentally ill-suited
    for causal streaming. To bridge ...
  zh: SpeechForcing 是一个面向人形机器人的因果式语音驱动动作生成框架，由 Chengqun Yang、Fulong Liu、Liang Xu 等人提出。该方法直接在目标机器人空间中对可执行动作建模，通过将人类伴随语音的动作转换为机器人关节轨迹来学习机器人动作分布，并引入一种新的人形动作表示。其核心是基于
    forcing 的因果生成序列，联合建模输入音频、动作历史与未来轨迹，从而支持任意长度的连贯流式合成。
  ko: Generating expressive humanoid motion from speech is essential for natural human-robot interaction. While recent methods
    have begun to generate motion directly for robot embodiments, achieving coherent and responsive motion during continuous
    speech remains challenging. Existing approaches typically rely on window-based generation, which is fundamentally ill-suited
    for causal streaming. To bridge ...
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
- co_speech_motion_generation
- humanoid_robots
- streaming_generation
- causal_modeling
- speech_to_motion
- human_robot_interaction
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.21790);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.21790 SpeechForcing: Streaming Co-Speech Motion Generation for Humanoid Robots'
  url: https://arxiv.org/abs/2612.21790
  date: '2026-12-14'
  accessed_at: '2026-12-21'
---

## 概述

从语音生成富有表现力的人形动作，是实现自然人机交互的关键能力。现有方法多依赖窗口式生成，本质上不适合因果流式场景，难以在连续语音下保持动作的连贯性与响应性。SpeechForcing 将人类伴随语音的动作转换为机器人关节轨迹，直接在机器人动作分布上学习，并提出一种新的人形动作表示以支持机器人空间的序列建模。在语音条件方面，该方法提取紧凑的语义-声学 token，并在因果生成序列中联合建模输入音频、动作历史与未来轨迹；其核心的 forcing 式建模以前序生成动作为条件逐步预测未来状态，从而无需重新生成历史帧即可实现任意长度的连贯合成。实验表明该方法在动作质量与语音-动作同步性上具有竞争力，并在时间连续性与生成效率上有所提升，真实机器人实验进一步验证了其在实体人形机器人上的连续执行能力。

## 核心内容

### 问题背景

从语音生成富有表现力的人形动作，对于自然人机交互至关重要。近期已有方法开始直接面向机器人本体生成动作，但在连续语音过程中实现连贯且响应及时的动作仍然具有挑战性。现有方法通常依赖窗口式生成，这种范式从根本上不适合因果流式场景。

### 方法

SpeechForcing 是一个因果式语音到人形动作生成框架，直接在目标机器人空间中建模可执行动作。

- **机器人空间学习**：首先将人类伴随语音的动作转换为机器人关节轨迹，从而直接在由此得到的机器人动作分布上学习。
- **动作表示**：为便于机器人空间的序列建模，提出一种新的人形动作表示。
- **流式语音条件**：提取紧凑的语义-声学 token，并在因果生成序列中联合建模输入音频、动作历史与未来轨迹。
- **forcing 式建模**：核心是一个基于 forcing 的建模方式，以前序生成动作为条件逐步预测未来状态，从而在无需重新生成历史帧的计算开销下实现连贯的任意长度合成。

### 实验与结果

大量实验表明，该方法在动作质量与语音-动作同步性方面具有竞争力，同时在时间连续性与生成效率上有所提升。真实世界实验进一步验证了该框架在实体人形机器人上的连续执行能力。

### 结论

SpeechForcing 通过因果流式建模与机器人空间动作表示，弥合了窗口式生成与因果流式需求之间的差距，为人形机器人在连续语音下的自然交互提供了可行路径。

## Overview

Generating expressive humanoid motion from speech is essential for natural human-robot interaction. While recent methods have begun to generate motion directly for robot embodiments, achieving coherent and responsive motion during continuous speech remains challenging. Existing approaches typically rely on window-based generation, which is fundamentally ill-suited for causal streaming. To bridge this gap, we present SpeechForcing, a causal speech-to-humanoid motion generation framework that models executable motion directly in the target robot space. We first convert human co-speech motion into humanoid joint trajectories to learn directly from the resulting robot motion distribution. To facilitate robot-space sequence modeling, we introduce a novel representation of humanoid motion. For streaming speech conditioning, SpeechForcing extracts compact semantic-acoustic tokens and jointly models the incoming audio, motion history, and future trajectories within a causal generative sequence. At its core, a forcing-based formulation progressively predicts future states conditioned on previously generated motion. This enables coherent, arbitrary-length synthesis without the computational overhead of regenerating past frames. Extensive experiments demonstrate competitive motion quality and speech-motion synchronization, alongside improvements in temporal continuity and generation efficiency. Real-world experiments further validate the continuous execution of this framework on physical humanoid robots.

## 参考
- https://arxiv.org/abs/2612.21790
