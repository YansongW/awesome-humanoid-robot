---
$id: ent_paper_li_autostagerl_from_human_video_t_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments'
  zh: 'AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments'
  ko: 'AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments'
summary:
  en: 'Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process
    even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide
    the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it,
    and must redo all of it for every new ...'
  zh: AutoStageRL 由 Andrew Ting Yan Li、Zhelin Yang、Quentin Rouxel、Fei Chen 提出，可将一段人类视频与机器人描述转化为任意形态机器人的长时程移动操作策略。该方法利用视觉语言模型（VLM）把长时程任务分解为阶段、从人类视频中读取任务意图并为每个阶段编写奖励，再由一个策略在机器人预训练全身控制器之上按顺序学习各阶段。针对
    VLM 首次生成的子任务奖励中约 95% 无法提供学习信号的问题，方法引入奖励检查与技能连续性约束。在四足机械臂 B1Z1、人形机器人 G1 与轮式机械臂 CURI 三类形态上，该方法在取放、开抽屉与搬运放置任务中达到 68.1-98.6%
    的成功率，而 Eureka 风格基线与专家设计的奖励均未能完成任务。
  ko: 'Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process
    even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide
    the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it,
    and must redo all of it for every new ...'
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
- loco_manipulation
- long_horizon_tasks
- reinforcement_learning
- vision_language_model
- reward_generation
- humanoid_robots
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06980);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.06980 AutoStageRL: From Human Video to Long-Horizon Loco-Manipulation Across Embodiments'
  url: https://arxiv.org/abs/2612.06980
  date: '2026-12-04'
  accessed_at: '2026-12-07'
---

## 概述

为移动操作训练强化学习策略通常依赖专家设计奖励，即使单一技能也十分耗时；长时程任务更需编写复杂奖励或拆分子任务并防止新奖励破坏已学技能，且每换一种机器人就要重做一遍。AutoStageRL 的思路是用一段人类视频加一份机器人描述自动完成这一流程：视觉语言模型将长时程任务分解为若干阶段，从视频中理解任务意图，并为每个阶段生成奖励，随后由单个策略在机器人预训练的全身控制器之上依次学习这些阶段。由于 VLM 首次尝试生成的子任务奖励中约 95% 不提供学习信号，作者加入奖励检查机制在训练前剔除不可训练的奖励，并用技能连续性约束保证早期阶段习得的技能在后续阶段仍受到奖励。实验覆盖四足机械臂 B1Z1、人形机器人 G1 和轮式机械臂 CURI 三种形态，每个任务仅用一段人类视频并由三者共享，在取放、开抽屉和搬运放置任务上取得 68.1-98.6% 的成功率，而 Eureka 风格基线与专家设计奖励均未能完成任何任务。

## 核心内容

### 问题背景
为移动操作（loco-manipulation）训练强化学习策略需要专家设计奖励，即便单一技能也十分缓慢。长时程任务难度更高：专家要么编写复杂奖励，要么将任务拆分为子任务、为每个子任务编写奖励，并确保新奖励不会破坏此前已习得的技能；而且每换一种新机器人都必须重新完成全部工作。

### 方法
AutoStageRL 以一段人类视频和一份机器人描述为输入，为任意形态的机器人产出训练好的策略：
- 视觉语言模型（VLM）将长时程任务分解为若干阶段（子任务），从人类视频中读取任务意图，并为每个阶段编写奖励。
- 单个策略在机器人预训练的全身控制器之上按顺序学习各阶段。
- 由于 VLM 首次尝试生成的子任务奖励中约 95% 不提供学习信号，方法引入两项机制使生成的奖励可用：奖励检查在任何训练开始前拒绝不可训练的奖励；技能连续性约束使早期阶段习得的技能在后续阶段仍能获得奖励。

### 实验设置
在三种机器人形态上验证：四足机械臂 B1Z1、人形机器人 G1、轮式机械臂 CURI。每个任务仅使用一段人类视频，并由三种形态共享。评估任务包括取放（pick-and-lift）、开抽屉（drawer opening）与搬运放置（carry-and-place）。

### 关键结果
AutoStageRL 在上述任务上达到 68.1-98.6% 的成功率；Eureka 风格基线与专家设计的奖励均未能完成任何任务。

### 结论
借助 AutoStageRL，不同形态的机器人仅需一段人类视频、任务观测与机器人描述即可学会新任务。

## Overview

Training a reinforcement learning (RL) policy for loco-manipulation requires an expert to shape a reward, a slow process even for a single skill. Long-horizon tasks are even harder: the expert must either write a complicated reward or divide the task into sub-tasks, write a reward for each, and keep each new reward from undoing the skills learned before it, and must redo all of it for every new robot. We present AutoStageRL, which turns one human video and a robot description into a trained policy for any type of embodiment. A vision-language model (VLM) decomposes a long-horizon task into stages (sub-tasks), reads the task's intent from the human video, and writes a reward for each stage, and one policy learns the stages in sequence on top of the robot's pretrained whole-body controller. Because 95% of the VLM's first-attempt sub-task rewards give no learning signal, two mechanisms make the generated rewards usable: reward checks reject untrainable rewards before any training, and a skill-continuity constraint keeps skills acquired in earlier stages rewarded in later stages. We show it on three types of embodiment, a quadruped manipulator (B1Z1), a humanoid (G1), and a wheeled manipulator (CURI), with one human video per task shared by all three. AutoStageRL reaches a 68.1-98.6% success rate on pick-and-lift, drawer opening, and carry-and-place, whereas Eureka-style baselines and an expert-designed reward never complete a task. With AutoStageRL, different embodiments can be taught a new task using only a human video, task observations, and a robot description.

## 参考
- https://arxiv.org/abs/2612.06980
