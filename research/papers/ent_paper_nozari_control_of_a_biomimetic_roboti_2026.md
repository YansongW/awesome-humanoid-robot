---
$id: ent_paper_nozari_control_of_a_biomimetic_roboti_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental
    Validation'
  zh: 'Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental
    Validation'
  ko: 'Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators: Simulation and Experimental
    Validation'
summary:
  en: The advancement of smart materials has contributed to their expanded role in robotics, despite their typically low operational
    frequency. Examples of these materials include SMA wires and TCPs, which are activated by heat and require cooling to
    return to their original state without external forces. This study introduces a new mechanism for the Surena-V humanoid
    robot's finger, inspired by the ...
  zh: 本研究为 Surena-V 人形机器人的手指提出了一种仿生驱动机构，采用两根 TCP（twisted and coiled polymer）执行器与肌腱以拮抗方式控制手指关节的屈伸，无需冷却或弹簧复位。作者建立了 TCP 执行器的力—电压传递函数，并采用
    PD 控制器结合电位器实时角度测量来调节关节角。实验数据表明，双拮抗执行器方案可有效控制关节角度，且无稳态误差与振荡。
  ko: The advancement of smart materials has contributed to their expanded role in robotics, despite their typically low operational
    frequency. Examples of these materials include SMA wires and TCPs, which are activated by heat and require cooling to
    return to their original state without external forces. This study introduces a new mechanism for the Surena-V humanoid
    robot's finger, inspired by the ...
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
- twisted_and_coiled_polymer_actuators
- biomimetic_robotic_finger
- antagonistic_actuation
- pd_control
- humanoid_robot
- tendon_driven
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.37099);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.37099 Control of a Biomimetic Robotic Finger Using Antagonistic Twisted and Coiled Polymer Actuators:
    Simulation and Experimental Validation'
  url: https://arxiv.org/abs/2611.37099
  date: '2026-11-27'
  accessed_at: '2026-11-30'
---

## 概述

该研究面向 Surena-V 人形机器人的手指设计，灵感来自人手的功能，提出以两根 TCP 执行器配合肌腱构成拮抗驱动，从而同时实现手指关节的屈曲与伸展。与依赖弹簧复位并借助气流或水流冷却以使执行器恢复的既有方案不同，该设计无需额外冷却或弹簧回位机构。作者建立了 TCP 执行器的力—电压传递函数，并实现 PD 控制器，通过电位器实时采集关节角度进行闭环调节。实验结果显示，采用双拮抗执行器能够有效控制关节角度，且不出现稳态误差或振荡。

## 核心内容

### 问题背景
智能材料在机器人领域的应用不断扩大，但其工作频率通常较低。SMA 丝与 TCP 等材料由热量驱动，且在没有外力作用时需要冷却才能回到初始状态。已有研究多采用弹簧复位机构，并借助气流或水流冷却以让执行器重新伸长，这带来了额外的结构与控制负担。本研究针对 Surena-V 人形机器人的手指，提出一种受人手功能启发的新机构。

### 方法
- 采用两根 TCP 执行器与肌腱，以拮抗方式控制手指关节的屈曲与伸展运动，从而避免使用冷却或弹簧复位。
- 建立 TCP 执行器的力—电压传递函数。
- 实现 PD 控制器以调节关节角度，并通过电位器实时记录角度测量值。

### 实验设置
实验在 Surena-V 人形机器人手指机构上开展，关节角度由电位器实时测量并反馈至 PD 控制器，用于闭环角度调节。

### 关键结果
所得数据表明，使用两根拮抗执行器能够有效控制关节角度，且不产生稳态误差或振荡，同时无需提供冷却或弹簧复位。

### 结论
双 TCP 拮抗驱动配合肌腱的方案可在不依赖冷却与弹簧回位的情况下实现手指关节角的稳定控制，为 Surena-V 人形机器人手指提供了一种可行的仿生驱动与闭环控制途径。

## Overview

The advancement of smart materials has contributed to their expanded role in robotics, despite their typically low operational frequency. Examples of these materials include SMA wires and TCPs, which are activated by heat and require cooling to return to their original state without external forces. This study introduces a new mechanism for the Surena-V humanoid robot's finger, inspired by the function of the human hand. The design incorporates two TCP actuators and tendons to control the flexion and extension motion of the finger joint in contrast to studies where a spring returned mechanism is cooled with air flow or water to allow the actuator to expand. The force to voltage transfer function of the TCP actuators were established. Additionally, a PD controller was implemented to regulate the joint angle, with real-time angle measurements recorded via a potentiometer. The resulting data demonstrated that utilizing two antagonistic actuators can effectively control the joint angle without steady-state error or oscillations, without the need to provide cooling or spring return.

## 参考
- https://arxiv.org/abs/2611.37099
