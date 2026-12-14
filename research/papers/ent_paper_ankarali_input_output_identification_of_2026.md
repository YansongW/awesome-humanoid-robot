---
$id: ent_paper_ankarali_input_output_identification_of_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer Functions and Lifting
  zh: Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer Functions and Lifting
  ko: Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer Functions and Lifting
summary:
  en: Legged locomotion and other rhythmic behaviours are well described as hybrid dynamical systems with stable limit cycles.
    Near such a cycle, the response to small inputs is governed by a linear time-periodic system whose state dimension may
    change along the cycle, for example between flight and stance. This report shows how to identify that system from input-output
    data in the frequency domain. ...
  zh: 该报告由 M. Mert Ankarali 撰写，研究如何从输入输出数据出发，在频域中辨识具有稳定极限环的节律性混合动力系统（如足式运动）在极限环附近的线性时周期响应。核心贡献是推导出谐波传递函数与提升后的周期到周期模型之间的精确联系，并据此构建包含激励设计、非参数估计与状态空间模型辨识的完整流程，同时分析
    Poincaré 截面相位误差的影响。
  ko: Legged locomotion and other rhythmic behaviours are well described as hybrid dynamical systems with stable limit cycles.
    Near such a cycle, the response to small inputs is governed by a linear time-periodic system whose state dimension may
    change along the cycle, for example between flight and stance. This report shows how to identify that system from input-output
    data in the frequency domain. ...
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
- hybrid_dynamical_systems
- harmonic_transfer_functions
- system_identification
- legged_locomotion
- floquet_multipliers
- limit_cycle
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.11291);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: arXiv:2612.11291 Input-Output Identification of Rhythmic Hybrid Dynamical Systems via Discrete-Time Harmonic Transfer
    Functions and Lifting
  url: https://arxiv.org/abs/2612.11291
  date: '2026-12-07'
  accessed_at: '2026-12-14'
---

## 概述

足式运动等节律行为可建模为具有稳定极限环的混合动力系统，在极限环附近，系统对小输入的响应由线性时周期系统支配，且其状态维数可能沿周期变化（例如飞行相与支撑相之间）。该报告提出在频域中从输入输出数据辨识这一系统：通过在若干 Poincaré 截面上对运动采样，得到离散时间周期系统，并给出两种等价描述——可直接用多正弦实验测量的谐波传递函数，以及特征值为 Floquet 乘子的提升周期到周期模型。报告推导了两者之间的精确联系，并据此建立完整辨识流程，涵盖激励设计、谐波传递函数与极限环本身的非参数估计，以及特征值为乘子的状态空间模型辨识，还考察了用于放置截面的相位误差对结果的影响。全文自包含、从第一性原理展开，并用手算小例子逐步演示，最后在两个仿真足式系统（hopper 与带柔性腿的无轮缘轮）上验证方法。

## 核心内容

### 问题背景
足式运动及其他节律行为通常被描述为具有稳定极限环的混合动力系统。在极限环附近，系统对小输入的响应由线性时周期系统支配，而该系统的状态维数可能沿周期发生变化，例如在飞行相与支撑相之间切换。报告的目标是在频域中从输入输出数据辨识这一线性时周期系统。

### 方法
- 在若干 Poincaré 截面上对运动采样，将连续系统转化为离散时间周期系统。
- 给出该系统的两种等价描述：其一是谐波传递函数，可通过多正弦（multisine）实验直接测量；其二是提升后的周期到周期模型，其特征值即 Floquet 乘子。
- 推导谐波传递函数与提升模型之间的精确联系，并以此为基础构建完整辨识流程。

### 辨识流程
- 激励设计。
- 谐波传递函数与极限环本身的非参数估计。
- 辨识特征值为 Floquet 乘子的状态空间模型。
- 分析用于放置截面的相位误差对辨识结果的影响。

### 实验与示例
报告以自包含方式撰写，背景从第一性原理展开，并用手算小例子逐步演示每个环节。在两个仿真足式系统上展示方法：hopper 与带柔性腿的无轮缘轮（rimless wheel with compliant legs）。

### 结论
报告建立了谐波传递函数与提升周期到周期模型之间的精确联系，并据此形成从激励设计到状态空间模型辨识的完整频域辨识流程，同时量化了截面相位误差的影响；该方法适用于具有稳定极限环的节律性混合动力系统。

## Overview

Legged locomotion and other rhythmic behaviours are well described as hybrid dynamical systems with stable limit cycles. Near such a cycle, the response to small inputs is governed by a linear time-periodic system whose state dimension may change along the cycle, for example between flight and stance. This report shows how to identify that system from input-output data in the frequency domain. Sampling the motion on a set of Poincaré sections gives a discrete-time periodic system, which is described in two equivalent ways: by its harmonic transfer functions, which can be measured directly with multisine experiments, and by its lifted cycle-to-cycle model, whose eigenvalues are the Floquet multipliers. The report derives the exact link between the two and uses it to build a complete procedure: excitation design, nonparametric estimation of the harmonic transfer functions and of the limit cycle itself, and identification of a state-space model whose eigenvalues are the multipliers. It also examines how errors in the phase used to place the sections affect the result. The report is written to be self-contained and to serve as teaching material: the background is developed from first principles, and a small example is worked out by hand through every step. Two simulated legged systems, a hopper and a rimless wheel with compliant legs, show the method at work.

## 参考
- https://arxiv.org/abs/2612.11291
