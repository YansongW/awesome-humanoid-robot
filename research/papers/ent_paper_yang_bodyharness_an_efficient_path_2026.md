---
$id: ent_paper_yang_bodyharness_an_efficient_path_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy'
  zh: 'BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy'
  ko: 'BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy'
summary:
  en: Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control
    hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments.
    Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness,
    a simple, unified two-level framework ...
  zh: BodyHarness 是一个面向人形机器人全身自主性的两级统一框架，由 Zhen Yang 等人提出。它把预训练视觉语言模型（VLM）与高效训练的电机专家相结合：VLM 负责识别任务相关物体、将任务分解为子目标并调用相应专家，专家则共享预训练生成式控制器骨干，通过轻量级任务专用适配器学习技能。在仿真基准和真实世界任务上分别取得
    96.7% 和 85% 的成功率，训练电机专家仅需 100 A800 GPU-hours。
  ko: Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control
    hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments.
    Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness,
    a simple, unified two-level framework ...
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
- humanoid_autonomy
- vision_language_model
- whole_body_control
- motor_experts
- world_model
- task_decomposition
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.16041);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.16041 BodyHarness: An Efficient Path Toward General-Purpose Humanoid Autonomy'
  url: https://arxiv.org/abs/2612.16041
  date: '2026-12-10'
  accessed_at: '2026-12-14'
---

## 概述

让人形机器人自主完成多样化的真实世界任务，通常需要精心设计的控制层级和大规模模型训练，导致在新本体上部署这些能力的成本很高。BodyHarness 基于预训练视觉语言模型的感知与规划能力，构建了一个简洁统一的两级框架：上层 VLM 根据指令和当前观测识别任务相关物体、把任务分解为子目标，并以场景中的具体参数调用下层电机专家。这些专家共享一个预训练生成式控制器骨干，通过轻量级任务专用适配器获得各自技能，并借助可微世界模型中的 rollout 高效训练。对于需要精确执行的子任务，框架还会用同一世界模型预览专家提出的动作，使 VLM 能在机器人实际执行前修正选定的电机 token。该工作在仿真基准和真实任务上分别达到 96.7% 与 85% 的成功率，且电机专家训练仅消耗 100 A800 GPU-hours。

## 核心内容

### 问题背景
人形机器人要在真实世界中自主执行多样化任务，往往依赖精细设计的控制层级与大规模模型训练，这使得将相关能力迁移到新的机器人本体上代价高昂。作者希望利用预训练视觉语言模型（VLM）已有的感知与规划能力，降低全身任务自主性的部署门槛。

### 方法
BodyHarness 采用两级统一架构：
- **上层规划（VLM）**：给定指令与当前观测，VLM 识别任务相关物体，将任务分解为子目标，并为每个子目标调用对应的电机专家，调用参数以场景内容为依据。
- **下层执行（电机专家）**：各专家共享一个预训练生成式控制器骨干，通过轻量级任务专用适配器学习不同技能；适配器在可微世界模型中利用 rollout 进行高效训练。
- **执行前修正**：对于需要精确执行的子任务，框架使用同一世界模型预览专家提出的动作，使 VLM 能在机器人行动前修改选定的电机 token。

### 实验与结果
- 在仿真基准上成功率为 96.7%。
- 在真实世界任务上成功率为 85%。
- 训练电机专家仅需 100 A800 GPU-hours。

### 结论
BodyHarness 以简洁的两级结构把 VLM 的规划能力与高效训练的电机专家结合起来，为在新人形机器人本体上实现全身自主性提供了一条实用路径。

## Overview

Enabling humanoid robots to perform diverse real-world tasks autonomously often requires carefully designed control hierarchies and large-scale model training, making it costly to deploy these capabilities on new humanoid embodiments. Building on the perception and planning capabilities of pretrained vision-language models (VLMs), we introduce BodyHarness, a simple, unified two-level framework that pairs a pretrained VLM with efficiently trained motor experts for diverse whole-body tasks. Given an instruction and the current observation, the VLM identifies task-relevant objects, decomposes the task into subgoals, and invokes a motor expert for each subgoal with arguments grounded in the scene. These experts share a pretrained generative controller backbone and learn their skills through lightweight task-specific adapters, which are efficiently trained using rollouts in a differentiable world model. For subtasks that require precise execution, BodyHarness uses the same world model to preview the expert's proposed motion, allowing the VLM to revise selected motor tokens before the robot acts. Our BodyHarness achieves success rates of 96.7% and 85% on simulation benchmarks and real-world tasks, respectively. With only 100 A800 GPU-hours to train its motor experts, BodyHarness offers a practical path to whole-body autonomy on new humanoid embodiments.

## 参考
- https://arxiv.org/abs/2612.16041
