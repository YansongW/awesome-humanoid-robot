---
$id: ent_paper_vrbanic_autonomous_archery_with_a_huma_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Autonomous Archery with a Humanoid Robot
  zh: Autonomous Archery with a Humanoid Robot
  ko: Autonomous Archery with a Humanoid Robot
summary:
  en: This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose
    of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated
    biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates
    key components of humanoid robotics, ...
  zh: 本文介绍了一个面向人形机器人的自主射箭系统，由 Brooke Zita Vrbanic 与 MengCheng Lau 开发，旨在检验人形机器人执行高精度体育任务的能力。机器人 Polaris 在 ROS1 环境下使用 Dynamixel
    执行器与自制弓箭装置，结合 YOLOv9 实时目标检测、关节运动序列与基于时间的放箭同步逻辑，在受控室内环境中完成实体实验。结果表明其在中等目标转速下能稳定命中，性能随目标转速升高而下降。
  ko: This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose
    of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated
    biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates
    key components of humanoid robotics, ...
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
- autonomous_archery
- yolo_v9
- ros1
- perception_and_control
- precision_sports_task
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.06032);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.06032 Autonomous Archery with a Humanoid Robot
  url: https://arxiv.org/abs/2612.06032
  date: '2026-12-03'
  accessed_at: '2026-12-07'
- id: src_002
  type: website
  title: Project page
  url: https://events.avisengine.com/conferences/summit26
  accessed_at: '2026-12-07'
---

## 概述

该工作构建并评估了一套人形机器人自主射箭系统，选择射箭是因为它把运动学、平衡、视觉与时机控制集成在一个可重复的活动之中。系统运行于 ROS1，采用 Dynamixel 执行器与定制的弓箭硬件，并通过 YOLOv9 视觉系统实时检测目标位置。控制逻辑将感知、对准规划、预定义关节运动序列以及基于时间的放箭同步结合起来。全部实验均在受控室内环境中以实体方式完成，机器人 Polaris 在不同目标旋转速度下多次测试，并以准确率、可重复性、延迟与整体稳定性作为评价指标。结果显示 Polaris 在中等转速下能持续命中，转速提高后性能下降；系统实现了感知与运动控制的可靠集成，但也存在执行器扭矩偶发不足、长时间运行后视觉延迟以及运动过程中对电池电压敏感等局限。

## 核心内容

### 问题背景
人形机器人要完成精密体育任务，需要协调的生物力学、可靠的感知与一致的自主决策能力。作者选择射箭作为评测载体，因为它在一个可重复的动作中同时涉及运动学、平衡、视觉与时机控制等多个关键能力，便于对系统整体表现进行量化评估。

### 方法
- 平台与硬件：机器人 Polaris 运行于 ROS1，采用 Dynamixel 执行器，并配备定制的弓与箭装置。
- 感知：部署 YOLOv9 视觉系统，实时检测目标并给出准确位置。
- 控制逻辑：将感知结果、规划好的对准动作、预定义的关节运动序列，以及基于时间的放箭同步机制组合在一起，形成完整的自主射箭流程。

### 实验设置
所有实验均在受控的室内环境中以实体方式开展，未使用仿真替代。机器人 Polaris 在多种不同的目标旋转速度下被多次测试，评价指标包括准确率、可重复性、延迟以及系统的整体稳定性。

### 关键结果
- Polaris 在中等目标旋转速度下能够稳定命中目标。
- 随着目标转速提高，命中表现随之下降。
- 系统展现出感知与运动控制之间的可靠集成，并成功实现了命中。
- 主要局限包括：执行器扭矩偶发问题、长时间运行后出现的视觉延迟，以及运动过程中对电池电压的敏感性。

### 结论
尽管存在上述约束，项目仍达成了主要目标：证明人形机器人可以借助轻量化的控制方法与实时视觉反馈，自主完成射箭任务并达到可测量的准确度。

## Overview

This paper presents the development and evaluation of an autonomous archery system for humanoid robots. The purpose of the project was to evaluate how effectively a humanoid robot can perform a precision sports task that requires coordinated biomechanics, reliable perception, and consistent autonomous decision-making. Archery was selected because it integrates key components of humanoid robotics, such as kinematics, balance, vision, and timing, within a single repeatable activity. The robot operated in ROS1 using Dynamixel actuators and a custom bow and arrow setup. A YOLOv9 vision system was implemented to detect the target in real time and provide accurate positions. The logic combined perception, planned alignment, predefined joint motion sequences, and time-based synchronisation for arrow release. All experiments were carried out physically in a controlled indoor environment. The robot, Polaris, was tested multiple times at varying target rotation speeds, and performance was evaluated through accuracy, repeatability, latency, and overall stability of the system. The results showed that Polaris could consistently hit the target at moderate rotation speeds, with performance decreasing as the target speed increased. The system demonstrated reliable integration of perception and motion control, with successful hits achieved. Key limitations included occasional actuator torque issues, vision latency after extended operation, and sensitivity to battery voltage during movement. Despite these constraints, the project achieved its primary objective of demonstrating that a humanoid robot can autonomously perform archery with measurable accuracy using lightweight control methods and real-time visual feedback.

## 参考
- https://arxiv.org/abs/2612.06032
- https://events.avisengine.com/conferences/summit26
