---
$id: ent_paper_gui_motionrelay_real_time_generati_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions'
  zh: 'MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions'
  ko: 'MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions'
summary:
  en: Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive
    motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion
    onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with
    tracking reduces startup latency, ...
  zh: MotionRelay 是一个面向人形机器人的在线运动生成与全身跟踪框架，由 Yuwei Gui、Shuai Yuan、Siyuan Meng、Wenhao Cui、Ruibing Hou、Bingpeng Ma、Shiguang
    Shan 提出，旨在解决"先生成完整参考轨迹再执行"带来的启动延迟与无法中途响应新指令的问题。其核心包括 Execution-Aligned Relay 机制、variable-prefix 训练与四步 flow distillation，在仿真中显著降低分段边界不连续，并在
    Unitree G1 实体机器人上实现实时文本指令下的平滑过渡与分钟级音乐驱动表演的连续跟踪。
  ko: Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive
    motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion
    onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with
    tracking reduces startup latency, ...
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
- humanoid_motion_generation
- whole_body_control
- online_generation
- motion_tracking
- flow_distillation
- unitree_g1
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-07'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-07). Bibliographic metadata from arXiv API (2612.05191);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.05191 MotionRelay: Real-Time Generation and Continuous Execution of Long-Horizon Humanoid Motions'
  url: https://arxiv.org/abs/2612.05191
  date: '2026-12-03'
  accessed_at: '2026-12-07'
---

## 概述

MotionRelay 针对的是多模态运动生成与全身控制结合后出现的一个执行层面的矛盾：若先完整生成参考轨迹再执行，运动起始会被延迟，机器人也无法在运动过程中响应新指令；若边生成边跟踪，则每个分段必须在执行缓冲耗尽前到达，并且要与已提交的帧平滑衔接。该工作提出一个在线框架，在分段边界与指令切换处协调并发的运动生成与全身跟踪。其 Execution-Aligned Relay 将新生成的分段与推进中的执行时间线对齐，同时保留已提交帧；variable-prefix 训练用于促进连贯续接，四步 flow distillation 则实现低延迟合成。仿真结果显示该方法在保持运动质量与跟踪稳定性的同时大幅降低分段边界的不连续；在 Unitree G1 实体人形机器人上，它支持依据实时文本指令完成平滑运动过渡，并能不间断跟踪长达数分钟的音乐驱动表演。

## 核心内容

### 问题背景

多模态运动生成与全身控制的进展，使人形机器人能够依据文本或音乐执行富有表现力的动作。但现有流程存在两类问题：

- 先完整生成整条参考轨迹再执行，会推迟运动起始时间，且机器人在运动过程中无法响应新指令。
- 改为在跟踪的同时并发生成参考分段，虽可降低启动延迟，但每个分段必须在执行缓冲耗尽之前到达，并且必须从已提交的帧继续平滑衔接。

### 方法

MotionRelay 是一个在线框架，在分段边界与指令切换处协调并发的运动生成与全身跟踪。关键组成包括：

- **Execution-Aligned Relay**：将新生成的分段与推进中的执行时间线同步，同时保留已提交的帧。
- **Variable-prefix 训练**：促进连贯的续接生成。
- **四步 flow distillation**：实现低延迟的运动合成。

### 实验设置与关键结果

- **仿真**：MotionRelay 在分段边界处大幅降低不连续性，同时保持运动质量与跟踪稳定性。
- **实体机器人**：在 Unitree G1 人形机器人上，MotionRelay 能够依据实时文本指令实现平滑的运动过渡，并实现对分钟级音乐驱动表演的不间断跟踪。

### 结论

MotionRelay 通过在执行时间线上对齐新生成分段、保留已提交帧，并结合 variable-prefix 训练与四步 flow distillation，实现了低延迟的在线人形运动生成与连续执行，兼顾了分段衔接的平滑性与跟踪的稳定性。

## Overview

Recent advances in multimodal motion generation and whole-body control have enabled humanoid robots to perform expressive motions conditioned on text or music. However, generating an entire reference trajectory before execution delays motion onset and prevents the robot from responding to new commands mid-motion. Generating reference segments concurrently with tracking reduces startup latency, but each segment must arrive before the execution buffer runs out and continue smoothly from already committed frames. We present MotionRelay, an online framework that coordinates concurrent motion generation and whole-body tracking across segment boundaries and command switches. Its Execution-Aligned Relay synchronizes newly generated segments with the advancing execution timeline while preserving committed frames. Variable-prefix training promotes coherent continuation, and four-step flow distillation enables low-latency synthesis. In simulation, MotionRelay substantially reduces boundary discontinuities at segment boundaries while maintaining motion quality and tracking stability. On a physical Unitree G1 humanoid, MotionRelay enables smooth motion transitions in response to real-time text commands and uninterrupted tracking of minute-long music-driven performance.

## 参考
- https://arxiv.org/abs/2612.05191
