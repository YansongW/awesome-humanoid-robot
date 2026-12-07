---
$id: ent_paper_rojas_icub_lerobot_a_vr_teleoperatio_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation'
  zh: 'iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation'
  ko: 'iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation'
summary:
  en: The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and
    motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics
    by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo,
    Gazebo, and real-world environments, we ...
  zh: iCub-LeRobot 是一个开源框架，由 Miguel Rojas 与 Mauricio Araya 提出，旨在将 iCub 人形机器人与现代 LeRobot 生态连接起来，以推动认知发展机器人学研究。该框架提供低成本 VR 遥操作接口，可生成富含接触、动作与感知相关联的数据集，并将本体感觉、主动注视与触觉反馈直接格式化为适用于训练先进
    Vision-Language-Action (VLA) 模型的数据。作者在 MuJoCo 中通过单臂概念验证对流程进行了验证。
  ko: The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and
    motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics
    by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo,
    Gazebo, and real-world environments, we ...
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
- vr_teleoperation
- vision_language_action
- icub_humanoid
- lerobot
- multimodal_dataset
- cognitive_robotics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.00389);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.00389 iCub-LeRobot: A VR Teleoperation Framework for Scalable VLA Dataset Generation'
  url: https://arxiv.org/abs/2612.00389
  date: '2026-11-30'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://camada-utfsm.github.io/icub-lerobot/
  accessed_at: '2026-12-07'
---

## 概述

iCub-LeRobot 面向人形机器人自主技能发展中对多模态感知流与运动控制深度整合的需求，构建了一个连接 iCub 人形机器人与 LeRobot 生态的开源框架。其架构设计上支持 MuJoCo、Gazebo 以及真实环境，但作者仅通过 MuJoCo 中的单臂概念验证来验证整条流程。框架的核心是低成本 VR 遥操作接口，使系统能够生成富含接触且动作与感知相关联的数据集。系统可无缝采集本体感觉、主动注视与触觉反馈，并直接格式化为训练先进 Vision-Language-Action (VLA) 模型所需的形式。作者希望该框架成为人类教学支架与基础模型之间的桥梁，为认知机器人社区研究感觉运动学习以及未来 iCub 上复杂双臂技能的涌现提供基础工具。

## 核心内容

### 问题背景
人形机器人自主技能的出现，要求多模态感知流与运动控制实现深度整合。认知发展机器人学需要能够同时采集多种感官模态并与动作紧密关联的数据，以支撑面向基础模型的训练。作者指出，当前需要一个将 iCub 人形机器人与现代 LeRobot 生态衔接起来的开放框架。

### 方法
作者提出 iCub-LeRobot，一个开源框架，用于推进认知发展机器人学研究，其核心设计是将 iCub 人形机器人与 LeRobot 生态桥接。框架的架构在设计层面支持 MuJoCo、Gazebo 与真实世界环境三类运行环境。

框架提供低成本的 VR 遥操作接口，使系统能够生成富含接触、动作与感知相关联（action-contingent）的数据集。在数据采集方面，系统可无缝捕获三类信号：
- 本体感觉（proprioception）
- 主动注视（active gaze）
- 触觉反馈（tactile feedback）

这些多模态数据被直接格式化为训练先进 Vision-Language-Action (VLA) 模型所需的形式。

### 实验设置
作者在 MuJoCo 中通过单臂概念验证（single-arm proof-of-concept）对整条流程进行验证。摘要未披露具体的实验任务、数据规模或对比基线。

### 关键结果
摘要未给出定量结果。作者表述的贡献在于：框架能够生成富含接触且动作与感知相关联的数据集，并将本体感觉、主动注视与触觉反馈直接格式化为适用于 VLA 模型训练的数据。

### 结论
iCub-LeRobot 充当人类教学支架与基础模型之间的桥梁，为认知机器人社区提供基础工具，用于研究感觉运动学习，以及未来在 iCub 机器人上复杂双臂技能的涌现。

## Overview

The emergence of autonomous skills in humanoid robots requires a deep integration of multimodal sensory streams and motor control. We present iCub-LeRobot, an open-source framework designed to advance cognitive developmental robotics by bridging the iCub humanoid with the modern LeRobot ecosystem. While the architecture is designed to support MuJoCo, Gazebo, and real-world environments, we validate our pipeline through a single-arm proof-of-concept in MuJoCo. By providing a low-cost VR teleoperation interface, our system enables the generation of contact-rich, action-contingent datasets. The framework seamlessly captures proprioception, active gaze, and tactile feedback, formatting them directly for training state-of-the-art Vision-Language-Action (VLA) models. By acting as a bridge between human instructional scaffolding and foundation models, iCub-LeRobot provides the cognitive robotics community with the foundational tools to study sensorimotor learning and the future emergence of complex bimanual skills on the iCub robot.

## 参考
- https://arxiv.org/abs/2612.00389
- https://camada-utfsm.github.io/icub-lerobot/
