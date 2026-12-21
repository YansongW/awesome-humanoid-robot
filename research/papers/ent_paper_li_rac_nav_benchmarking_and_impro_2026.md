---
$id: ent_paper_li_rac_nav_benchmarking_and_impro_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments'
  zh: 'RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments'
  ko: 'RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments'
summary:
  en: Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates
    capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench)
    with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012
    m$^2$), 269 routes (15.8 km), and 1,614 ...
  zh: RAC-Nav 由 Mengyang Li、Shengmin Song、Youquan Liu 等人提出，是一个面向动态人群环境的社交机器人导航评测与改进框架，包含闭环基准 RAC-NavBench 与实时安全组件 RAC-Harness。该基准覆盖
    32 个室内外及过渡场景（1,701,012 m²）、269 条路线（15.8 km）和 1,614 个 PointGoal 与 VLN 任务片段，并在三种嵌套人群负载下评测了 25 个专用策略、两个开源视觉语言模型、四个前沿 LLM
    以及人类遥操作。核心结论是：高到达率并不等于安全到达，需在实时条件下同时评估到达、避让与合规，并在决策之间对局部运动进行监督。
  ko: Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates
    capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench)
    with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012
    m$^2$), 269 routes (15.8 km), and 1,614 ...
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
- social_robot_navigation
- benchmark
- humanoid_robot
- vision_language_navigation
- safety
- large_language_models
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.28726);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.28726 RAC-Nav: Benchmarking and Improving Social Robot Navigation in Dynamic Human Environments'
  url: https://arxiv.org/abs/2612.28726
  date: '2026-12-17'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://rac-nav.github.io/
  accessed_at: '2026-12-21'
---

## 概述

在人群中导航需要同时满足到达目标、避让行人和遵守空间规则，但传统到达率指标只反映第一项。RAC-Nav 将闭环基准 RAC-NavBench 与实时安全组件 RAC-Harness 结合，前者提供 32 个场景、269 条路线与 1,614 个 PointGoal/VLN 任务片段，并在三种嵌套人群负载下评测专用策略、开源视觉语言模型、前沿 LLM 与人类遥操作。评测显示，前沿 LLM 在中等人群中 PointGoal 与 VLN 到达率分别达 78.1% 和 61.7%，但无机器人主动接触的安全到达率（SafeSR）仅为 21.1% 和 12.5%，低于人类 VLN 的 28.1%。RAC-Harness 通过异步缓冲与 10 Hz 预测性守护机制，在不重新训练的情况下将实时汇总 SafeSR 提升 5.2 倍至 32.8%，并已在四足与人形机器人上直接部署。

## 核心内容

### 问题背景
在有人群的环境中导航，机器人需要同时完成三件事：到达目标、避让行人、遵守空间规则。然而现有评测通常只以到达率衡量成功，无法反映避让与合规方面的失败。作者据此提出 RAC-Nav（Reach, Avoid, Comply），把闭环基准与实时安全组件配对使用。

### 基准构成：RAC-NavBench
- 场景：32 个室内、室外及过渡场景，总面积 1,701,012 m²。
- 路线：269 条，总长 15.8 km。
- 任务片段：1,614 个，涵盖 PointGoal 与 vision-and-language navigation（VLN）。
- 人群负载：三种嵌套设置。
- 评测对象：25 个专用策略、两个开源视觉语言模型、四个前沿 LLM，以及人类遥操作。

### 关键发现（配对子集）
- **人群使安全到达率大幅下降**：在中等人群中，配合局部规划器时，前沿 LLM 平均 PointGoal 到达率为 78.1%、VLN 到达率为 61.7%，但无机器人主动接触的安全到达率（SafeSR）分别只有 21.1% 和 12.5%，低于人类 VLN 的 28.1%。
- **委托式控制降低成本但损害安全**：与离散控制相比，委托式控制最多可降低 62% 的 API 成本，但在四个模型上均降低了 PointGoal SafeSR；而 10 Hz 预测性守护机制无需调用 LLM 即可提升 SafeSR。
- **阻塞式执行影响实时安全**：在阻塞执行条件下，汇总的 GPT-6.2 Astra SafeSR 从推理期间暂停仿真的 17.2% 降至实时条件下的 6.3%。

### 方法：RAC-Harness
RAC-Harness 将异步缓冲与上述 10 Hz 预测性守护机制结合，无需重新训练即可部署。其效果为：
- 实时汇总 SafeSR 提升 5.2 倍至 32.8%（VLN 为 28.1%，与观察到的人类 SafeSR 相当）；
- 暂停条件下提升 2.7 倍至 46.9%；
- 实时 RAC-SR@80 从 4.7% 提升至 25.0%。

### 部署与结论
RAC-Harness 可直接部署于四足机器人与 humanoid 机器人，能够在云端调用期间持续运动并避让行人。作者据此指出，安全的社交导航需要在实时条件下同时评估到达、避让与合规，并在两次决策之间对局部运动进行监督。

## Overview

Navigating among people requires reaching goals, avoiding pedestrians, and obeying spatial rules, yet arrival rates capture only the first. We introduce RAC-Nav (Reach, Avoid, Comply), combining a closed-loop benchmark (RAC-NavBench) with a real-time safety harness (RAC-Harness). RAC-NavBench spans 32 indoor, outdoor, and transitional scenes (1,701,012 m$^2$), 269 routes (15.8 km), and 1,614 PointGoal and vision-and-language navigation (VLN) episodes across three nested crowd loads. Evaluating 25 specialized policies, two open-source vision-language models, four frontier large language models (LLMs), and human teleoperation yields three findings on the paired subset. (I) Crowds collapse safe arrivals despite high compliance: with a local planner, frontier LLMs average 78.1% PointGoal and 61.7% VLN arrival in moderate crowds, yet only 21.1% and 12.5% arrive without robot-initiated contact (SafeSR), trailing human VLN (28.1%). (II) Delegation cuts API costs by up to 62% compared with discrete control yet lowers PointGoal SafeSR across all four models, whereas a 10 Hz predictive guard raises SafeSR without LLM calls. (III) Under blocking execution, pooled GPT-6.2 Astra SafeSR falls from 17.2% with simulation paused during inference to 6.3% in real time. Accordingly, RAC-Harness pairs asynchronous buffering with this guard without retraining, raising pooled SafeSR $5.2\times$ to 32.8% in real time (28.1% VLN, matching observed human SafeSR), $2.7\times$ to 46.9% paused, and real-time RAC-SR@80 from 4.7% to 25.0%. On quadruped and humanoid robots, it deploys directly, avoids pedestrians, and keeps moving during cloud calls. Safe social navigation thus requires evaluating arrival, avoidance, and compliance in real time while supervising local motion between decisions.

## 参考
- https://arxiv.org/abs/2612.28726
- https://rac-nav.github.io/
