---
$id: ent_paper_adrian_dynamic_whole_body_optimizatio_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting'
  zh: 'Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting'
  ko: 'Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting'
summary:
  en: Dynamic manipulation of heavy payloads presents a significant challenge for humanoid robots. The large inertia of the
    object can substantially affect the robot's dynamics and makes it difficult to ensure stability while simultaneously satisfying
    physical constraints. Using a whole-body model rather than a reduced model during motion planning can greatly improve
    the solution, but this is difficult ...
  zh: 本文提出一种面向人形机器人重载动态操作的载荷感知全身模型预测控制（MPC）框架，将操作对象显式建模为耦合的第二刚体，而非将其并入机器人质量或视为外部扰动。作者在 Dash 人形机器人上实现了相当于机器人自身质量 29% 的杠铃动态举升，求解时间满足实时控制需求，且相比近似载荷模型每次求解仅增加
    20% 计算量。该框架还可作为动态运动重定向器，从含载荷的人类演示生成全身运动。
  ko: Dynamic manipulation of heavy payloads presents a significant challenge for humanoid robots. The large inertia of the
    object can substantially affect the robot's dynamics and makes it difficult to ensure stability while simultaneously satisfying
    physical constraints. Using a whole-body model rather than a reduced model during motion planning can greatly improve
    the solution, but this is difficult ...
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
- whole_body_mpc
- payload_aware_control
- humanoid_heavy_lifting
- dynamic_retargeting
- model_predictive_control
- coupled_dynamics
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.18778);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.18778 Dynamic Whole-Body Optimization for Humanoid Heavy Lifting: Real-Time Control and Dynamic Retargeting'
  url: https://arxiv.org/abs/2612.18778
  date: '2026-12-11'
  accessed_at: '2026-12-14'
---

## 概述

重载物体的动态操作对人形机器人构成显著挑战：物体的大惯量会明显改变机器人动力学，使稳定性与物理约束的同时满足变得困难。作者指出，在运动规划中使用全身模型而非简化模型能大幅改善求解质量，但全身模型的高计算需求是主要障碍。为此，本文在全身 MPC 流程上做了载荷感知扩展，把被操作物体显式表示为与机器人耦合的第二刚体，而不是把载荷当作附加质量或外部扰动处理。实验在 Dash 人形机器人上完成，动态举升了相当于机器人质量 29% 的杠铃，计算时间适合实时控制；显式载荷建模是举升成功与失败的分界，而每次求解仅比近似载荷模型多 20% 的计算量。作者还展示了同一载荷感知表述可作为动态运动重定向器，从含载荷的人类演示生成全身运动，其可行性优于以往仅基于运动学的表述。

## 核心内容

### 问题背景
人形机器人动态操作重载物体时，物体的大惯量会显著影响机器人自身动力学，在满足物理约束的同时保证稳定性十分困难。运动规划中采用全身模型而非简化模型可明显提升解的质量，但全身模型计算开销大，难以用于实时控制。常见做法是将载荷并入机器人作为附加质量，或将其视为外部扰动，这两种近似都会损失载荷与机器人之间的耦合动力学信息。

### 方法
作者在全身模型预测控制（MPC）流程上提出载荷感知扩展，将被操作物体显式建模为与机器人耦合的第二刚体，从而在规划中保留载荷惯量对全身动力学的影响。该表述同时被用作动态运动重定向器：给定包含载荷的人类演示，可生成满足动力学可行性的全身运动，相比以往仅基于运动学的重定向表述具有可行性优势。

### 实验设置与关键结果
- 平台：Dash 人形机器人。
- 任务：动态举升杠铃，杠铃质量相当于机器人自身质量的 29%。
- 计算性能：求解时间适合实时控制；显式载荷建模相比近似载荷模型，每次求解计算量仅增加 20%。
- 对比结论：显式载荷建模是区分举升成功与失败的关键因素。
- 重定向：同一载荷感知表述可从含载荷的人类演示生成全身运动，可行性优于以往仅运动学表述。

### 结论
将载荷显式建模为耦合第二刚体，可在可接受的计算增量下显著提升重载动态操作的规划质量，并兼具动态运动重定向能力。

## Overview

Dynamic manipulation of heavy payloads presents a significant challenge for humanoid robots. The large inertia of the object can substantially affect the robot's dynamics and makes it difficult to ensure stability while simultaneously satisfying physical constraints. Using a whole-body model rather than a reduced model during motion planning can greatly improve the solution, but this is difficult because of its high computational demands. In this work, we present a payload-aware extension to a whole-body model predictive control (MPC) pipeline that represents the manipulated object explicitly as a coupled second body rather than lumping the payload into the robot as added mass or treating it as an external disturbance. We demonstrate the Dash humanoid dynamically lifting a barbell equivalent to 29% of the robot's mass using this framework at computation times suitable for real-time control. Explicit payload modeling separates a successful lift from failure while increasing per-solve computation by only 20% relative to an approximate payload model. We show the flexibility of the approach by demonstrating that the same payload-aware formulation can serve as a dynamic motion retargeter, producing whole-body motion from human demonstrations that involve a payload, with feasibility benefits beyond previous kinematics-only formulations.

## 参考
- https://arxiv.org/abs/2612.18778
