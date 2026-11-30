---
$id: ent_paper_li_bare_body_aware_reflexive_evas_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'BARE: Body-Aware Reflexive Evasion for Humanoid Robots'
  zh: 'BARE: Body-Aware Reflexive Evasion for Humanoid Robots'
  ko: 'BARE: Body-Aware Reflexive Evasion for Humanoid Robots'
summary:
  en: Dynamic obstacle avoidance is essential for safely deploying humanoid robots in real-world environments, where rapidly
    approaching objects require immediate evasive responses. Recent advances in reflexive evasion have focused primarily on
    quadrupeds, which typically rely on large-scale whole-body maneuvers. In contrast, humanoids can exploit their rich body
    articulation to evade through small, ...
  zh: BARE（Body-Aware Reflexive Evasion）是一个面向人形机器人的反射式躲避框架，由 Zihao Li、Tong Chen、Hua Song、Zitong Ding、Zihao Xu、Ce Hao、Weibang
    Bai 提出。该方法以人类运动先验为引导，通过风险引导的运动适配器从重定向人类躲避动作库中选取参考动作，并结合强化学习策略协调局部身体调整与全身稳定，实现快速局部躲避。仿真与真实实验验证了其在保持全身稳定的同时完成针对性局部躲避的能力。
  ko: Dynamic obstacle avoidance is essential for safely deploying humanoid robots in real-world environments, where rapidly
    approaching objects require immediate evasive responses. Recent advances in reflexive evasion have focused primarily on
    quadrupeds, which typically rely on large-scale whole-body maneuvers. In contrast, humanoids can exploit their rich body
    articulation to evade through small, ...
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
- humanoid_robotics
- dynamic_obstacle_avoidance
- reflexive_evasion
- reinforcement_learning
- motion_retargeting
- whole_body_stability
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.32642);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.32642 BARE: Body-Aware Reflexive Evasion for Humanoid Robots'
  url: https://arxiv.org/abs/2611.32642
  date: '2026-11-24'
  accessed_at: '2026-11-30'
---

## 概述

人形机器人在真实环境中面对快速逼近的物体时，需要即时做出躲避反应。与四足机器人依赖大幅度全身机动不同，人形机器人可利用丰富的身体关节，仅对受威胁的身体区域做小幅局部调整，从而缩短执行时间并减少对周围自由空间的需求。但局部调整会改变质量分布与支撑条件，使快速躲避与全身稳定难以兼顾。为此，作者提出 BARE 框架，借助人类躲避运动先验，先由风险引导的运动适配器依据受威胁部位选择参考动作并按碰撞紧迫程度调整时间相位，再由强化学习训练得到的反射式躲避策略在参考动作与连杆级碰撞风险条件下协调局部调整与全身稳定。仿真和真实世界实验均验证了该框架的有效性。

## 核心内容

### 问题背景

人形机器人在真实环境中部署时，动态障碍物避让是安全性的关键环节，尤其是快速逼近的物体要求机器人立即做出躲避反应。已有反射式躲避研究多集中于四足机器人，通常依赖大规模全身机动。人形机器人则具备丰富的身体关节，可通过小幅、局部的身体调整完成躲避：只移动受威胁的身体区域而无需整体 repositioning，这类反应可能执行时间更短、所需周围自由空间更少。然而，局部调整会改变质量分布或支撑条件，因此如何在保持全身稳定的同时实现快速躲避成为难点。

### 方法

作者提出 BARE（Body-Aware Reflexive Evasion），一个由人类运动先验引导的人形机器人反射式躲避框架，包含两个核心组件：

- **风险引导的运动适配器**：根据受威胁的身体区域，从重定向（retargeted）的人类躲避动作库中选取参考动作，并依据碰撞紧迫程度调整这些动作的时间相位，使机器人能够在潜在接触发生之前到达躲避姿态。
- **反射式躲避策略**：以适配后的参考动作和连杆级（link-level）碰撞风险为条件，通过强化学习学习协调局部身体调整与全身稳定。

### 实验设置

作者在仿真和真实世界实验中验证了 BARE。摘要未披露具体仿真平台、硬件型号、基线方法或定量指标。

### 关键结果

实验表明 BARE 能够执行针对性的局部躲避，同时保持全身稳定。

### 结论

BARE 通过结合人类躲避运动先验、风险引导的运动适配与强化学习策略，为人形机器人提供了一种兼顾快速局部躲避与全身稳定的反射式躲避方案，并在仿真与真实实验中得到了验证。

## Overview

Dynamic obstacle avoidance is essential for safely deploying humanoid robots in real-world environments, where rapidly approaching objects require immediate evasive responses. Recent advances in reflexive evasion have focused primarily on quadrupeds, which typically rely on large-scale whole-body maneuvers. In contrast, humanoids can exploit their rich body articulation to evade through small, localized body adjustments. By moving threatened body regions without repositioning the entire body, these responses may require less execution time and less surrounding free space. However, local adjustments can alter mass distribution or support conditions, making it challenging to achieve rapid evasion while maintaining whole-body stability. To this end, we propose BARE (Body-Aware Reflexive Evasion), a humanoid reflexive evasion framework guided by human motion priors that enables rapid local evasion while maintaining whole-body stability. A risk-guided motion adapter is designed to select reference motions from a retargeted human evasive motion library based on the threatened body region and to adjust their temporal phases based on collision urgency, allowing the robot to reach evasive postures before potential contact. Conditioned on the adapted reference and link-level collision risk, a reflexive evasion policy learns through reinforcement learning to coordinate local body adjustments with whole-body stabilization. We validate BARE in simulation and real-world experiments, demonstrating its ability to perform targeted local evasion while maintaining whole-body stability.

## 参考
- https://arxiv.org/abs/2611.32642
