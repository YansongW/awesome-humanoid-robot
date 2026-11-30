---
$id: ent_paper_zhao_locosusp_learning_virtual_susp_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'LocoSusp: Learning Virtual Suspension for Stable Wheeled-Legged Mobile Platforms'
  zh: 'LocoSusp: Learning Virtual Suspension for Stable Wheeled-Legged Mobile Platforms'
  ko: 'LocoSusp: Learning Virtual Suspension for Stable Wheeled-Legged Mobile Platforms'
summary:
  en: Wheeled-legged robots have achieved impressive terrain traversal capabilities, yet practical applications as mobile
    platforms require more than merely passing through challenging terrains. Terrain-induced vibration, impact, and body oscillation
    can significantly degrade onboard sensing and payload usability. We propose LocoSusp, a terrain-adaptive active suspension
    framework that reinterprets ...
  zh: LocoSusp 是一个面向轮腿式机器人的地形自适应主动悬挂框架，由 Yongen Zhao、Xuanli Zhao、Jinyu Gao、Wenzhi Lu、Bo Peng、Pengwei Zhang、Kailin Lyu、Hao
    Sun 等人提出。该方法利用可变腿部支撑与机身构型所提供的类悬挂自由度，将运动分解为保持稳定性的运动先验与依赖地形的悬挂自适应两部分，并通过接触驱动的地形激励表示统一条件化残差补偿与支撑高度调整。在仿真与 M20 轮腿式机器人上的实验表明，该框架在保持运动性能的同时降低了振动、提升了机身姿态稳定性与相机/载荷可用性。
  ko: Wheeled-legged robots have achieved impressive terrain traversal capabilities, yet practical applications as mobile
    platforms require more than merely passing through challenging terrains. Terrain-induced vibration, impact, and body oscillation
    can significantly degrade onboard sensing and payload usability. We propose LocoSusp, a terrain-adaptive active suspension
    framework that reinterprets ...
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
- wheeled_legged_robot
- active_suspension
- terrain_adaptive_control
- mobile_platform_stability
- locomotion_control
- contact_driven_representation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-11-30'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-11-30). Bibliographic metadata from arXiv API (2611.35623);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2611.35623 LocoSusp: Learning Virtual Suspension for Stable Wheeled-Legged Mobile Platforms'
  url: https://arxiv.org/abs/2611.35623
  date: '2026-11-26'
  accessed_at: '2026-11-30'
---

## 概述

轮腿式机器人虽已具备出色的地形通过能力，但作为移动平台实际使用时，仅能穿越复杂地形并不足够，地形引起的振动、冲击与机身振荡会明显削弱机载传感与载荷的可用性。为此，作者提出 LocoSusp，将轮腿式机器人重新定位为稳定的移动平台，并把其可变腿部支撑与机身构型视为可用的类悬挂自由度。该框架将运动控制分解为保持稳定性的运动先验和依赖地形的悬挂自适应两部分，并以接触驱动的地形激励表示作为统一悬挂策略的条件输入，用于残差补偿与支撑高度调整。仿真实验与 M20 轮腿式机器人上的实验显示，LocoSusp 在多种地形上提升了平台级稳定性，减小振动、改善机身姿态稳定性并增强相机与载荷的可用性，同时维持了运动性能。该工作为轮腿式运动提供了以悬挂为核心的新视角，使其从单纯的地形通过转向可靠的移动平台运行。

## 核心内容

### 问题背景
轮腿式机器人已展现出强大的地形通过能力，但若作为移动平台投入实际应用，仅仅“通过”复杂地形并不够。地形引发的振动、冲击以及机身振荡会显著降低机载传感与载荷的可用性，因此需要在通过地形的同时维持平台级的稳定性。

### 方法
- 提出 LocoSusp，一个地形自适应的主动悬挂框架，将轮腿式机器人重新诠释为稳定的移动平台。
- 利用可变腿部支撑与机身构型所提供的类悬挂自由度。
- 将运动分解为两部分：保持稳定性的运动先验，以及依赖地形的悬挂自适应。
- 采用接触驱动的地形激励表示，在统一的悬挂策略中条件化残差补偿与支撑高度调整。

### 实验设置
实验在仿真环境以及一台 M20 轮腿式机器人上开展，覆盖多种地形。

### 关键结果
- 在多种地形上提升了平台级稳定性。
- 降低了振动。
- 改善了机身姿态稳定性。
- 增强了相机与载荷的可用性。
- 在实现上述改进的同时保持了运动性能。

### 结论
该工作确立了以悬挂为导向的轮腿式运动视角，使轮腿式机器人从单纯的地形通过迈向可靠的移动平台运行。

## Overview

Wheeled-legged robots have achieved impressive terrain traversal capabilities, yet practical applications as mobile platforms require more than merely passing through challenging terrains. Terrain-induced vibration, impact, and body oscillation can significantly degrade onboard sensing and payload usability. We propose LocoSusp, a terrain-adaptive active suspension framework that reinterprets wheeled-legged robots as stable mobile platforms. LocoSusp exploits the suspension-like degrees of freedom provided by variable leg support and body configuration, and decomposes locomotion into a stability-preserving motion prior and terrain-dependent suspension adaptation. A contact-driven terrain excitation representation conditions residual compensation and support-height adjustment within a unified suspension policy. Experiments in simulation and on an M20 wheeled-legged robot demonstrate that LocoSusp improves platform-level stability across diverse terrains, achieving reduced vibration, improved body attitude stability, and enhanced camera/payload usability while maintaining locomotion performance. This work establishes a suspension-oriented perspective for wheeled-legged locomotion, moving beyond terrain traversal toward reliable mobile platform operation.

## 参考
- https://arxiv.org/abs/2611.35623
