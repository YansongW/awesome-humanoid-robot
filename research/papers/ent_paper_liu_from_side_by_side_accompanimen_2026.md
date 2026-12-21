---
$id: ent_paper_liu_from_side_by_side_accompanimen_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids'
  zh: 'From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids'
  ko: 'From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment of Assistive Humanoids'
summary:
  en: 'Humanoid robots are increasingly considered for older-adult care, but their value depends on how they support everyday
    activities without compromising safety, personal choice, or human relationships. This study uses a focused critical literature
    review and two constructed scenarios to examine mobility assistance: non-contact indoor accompaniment for an older adult
    who walks independently ...'
  zh: 本文由 Yuan Liu、Hongyan Chang、Haohan Li、Shiyu Chen、Brian Baetz 与 Zhen Gao 完成，采用聚焦式批判性文献综述与两个构造场景，评估辅助人形机器人在老年人移动辅助中的风险与自主性。场景
    A 为对可独立行走老年人的非接触式室内陪伴，场景 B 为人形机器人沿室内至室外路线推动载人轮椅；两者通过六个共享维度进行比较，结论是室内陪伴仅在完成跟踪、中断处理、停止行为与人员可及性测试后才可能支持受限的受监督研究，而轮椅推动因耦合的物理动力学与制动约束，现有证据尚不足以确立安全的无人监督户外运行。
  ko: 'Humanoid robots are increasingly considered for older-adult care, but their value depends on how they support everyday
    activities without compromising safety, personal choice, or human relationships. This study uses a focused critical literature
    review and two constructed scenarios to examine mobility assistance: non-contact indoor accompaniment for an older adult
    who walks independently ...'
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
- assistive_humanoid
- elderly_care
- risk_assessment
- autonomy_assessment
- wheelchair_pushing
- human_robot_interaction
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.29852);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.29852 From Side-by-Side Accompaniment to Wheelchair Pushing: A Cross-Domain Risk and Autonomy Assessment
    of Assistive Humanoids'
  url: https://arxiv.org/abs/2612.29852
  date: '2026-12-18'
  accessed_at: '2026-12-21'
---

## 概述

该研究关注人形机器人在老年人照护中的实际价值，强调其支持日常活动时不能牺牲安全、个人选择与人际关系。作者以批判性文献综述结合两个构造场景的方式，对移动辅助任务进行跨领域风险与自主性评估：一是面向可独立行走老年人的非接触式室内陪伴，二是人形机器人推动载有乘员的轮椅并沿室内到室外路线行进。评估围绕六个共享维度展开，涵盖照护需求与移动控制权、安全与失效模式及人工干预、自主性与同意及尊严、隐私与公平及社会影响、照护者工作量与成本、技术成熟度与证据强度。比较显示两类任务的风险与就绪程度不同：室内陪伴在完成跟踪、中断处理、停止行为与工作人员可及性测试后，或可支持受限的受监督研究；轮椅推动则引入耦合的物理动力学与制动约束，失控后果可能严重，所综述证据未能确立安全的无人监督户外运行。作者据此建议采用分阶段评估，以安全恢复、参与度、用户选择、员工工作量与总服务成本等指标衡量，而非仅看任务完成率。

## 核心内容

### 问题背景
人形机器人正越来越多地被考虑用于老年人照护，但其价值取决于能否在不损害安全、个人选择与人际关系的前提下支持日常活动。本研究聚焦移动辅助这一具体任务，考察机器人介入后带来的风险与自主性边界。

### 方法
研究采用聚焦式批判性文献综述，并构造两个场景进行跨领域比较：
- **场景 A**：对可独立行走的老年人提供非接触式室内陪伴。
- **场景 B**：人形机器人推动载有乘员的轮椅，沿室内至室外路线行进。

两个场景均通过六个共享维度进行评估：
- 照护需求与对移动的控制权；
- 安全、失效模式与人工干预；
- 自主性、同意与尊严；
- 隐私、公平与社会影响；
- 照护者工作量与成本；
- 技术成熟度与证据强度。

### 关键发现
- 两个场景的风险水平与就绪程度不同。
- 室内陪伴仅在完成跟踪、中断处理、停止行为以及工作人员可及性等测试之后，才可能支持一项受限的、受监督的研究。
- 轮椅推动额外引入耦合的物理动力学与制动约束，一旦失去控制可能造成严重后果；所综述的证据尚不足以确立安全的无人监督户外运行。
- 在两个场景中，成功的辅助都依赖实用的用户控制、可接受的替代方案、可靠的恢复程序以及清晰的机构问责。

### 结论与建议
作者建议采用分阶段评估，衡量指标应包括安全恢复、参与度、用户选择、员工工作量与总服务成本，而不应仅以任务完成情况作为评判依据。

## Overview

Humanoid robots are increasingly considered for older-adult care, but their value depends on how they support everyday activities without compromising safety, personal choice, or human relationships. This study uses a focused critical literature review and two constructed scenarios to examine mobility assistance: non-contact indoor accompaniment for an older adult who walks independently (Scenario A), and a humanoid robot pushing an occupied wheelchair, along an indoor to outdoor route (Scenario B). Both are assessed through six shared dimensions: care needs and control over movement; safety, failure modes and human intervention; autonomy, consent and dignity; privacy, equity and social impact; caregiver workload and cost; and technical maturity and strength of evidence. The comparison identifies different levels of risk and readiness. Indoor accompaniment may justify a restricted, supervised study only after tracking, interruption handling, stopping behavior and access to staff have been tested. Wheelchair pushing adds coupled physical dynamics, braking constraints and potentially severe consequences if control is lost; the evidence reviewed does not establish safe unsupervised outdoor operation. Across both scenarios, successful assistance requires practical user control, acceptable alternatives, dependable recovery procedures and clear institutional accountability. We therefore recommend staged evaluation using measures of safe recovery, participation, user choice, staff workload and total service cost rather than task completion alone.

## 参考
- https://arxiv.org/abs/2612.29852
