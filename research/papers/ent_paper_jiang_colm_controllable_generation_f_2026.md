---
$id: ent_paper_jiang_colm_controllable_generation_f_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation'
  zh: 'CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation'
  ko: 'CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation'
summary:
  en: Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent,
    spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion
    capture is costly, while existing generative approaches do not model or control the manipulated object. To this end, we
    present CoLM, a framework for generating ...
  zh: CoLM 是一个面向人形机器人全身移动操作（loco-manipulation）的可控生成框架，由 Han Jiang、Siheng Zhao、Ting-Hsuan Chen 与 Yue Wang 提出。它根据文本描述、物体几何以及人形机器人与物体的初始状态，联合生成人形与物体的运动，并支持从目标物体位姿到完整轨迹的物体级空间约束控制。作者还构建了通过接触引导精修将现有的人-物交互数据重定向到人形机器人的大规模数据集，并提出“交互场”（interaction
    field）作为生成与执行共享的交互目标表示。
  ko: Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent,
    spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion
    capture is costly, while existing generative approaches do not model or control the manipulated object. To this end, we
    present CoLM, a framework for generating ...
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
- humanoid_loco_manipulation
- text_driven_motion_generation
- whole_body_control
- object_spatial_control
- interaction_field
- motion_retargeting
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-28'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-28). Bibliographic metadata from arXiv API (2612.35354);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.35354 CoLM: Controllable Generation for Text-Driven Humanoid Loco-Manipulation'
  url: https://arxiv.org/abs/2612.35354
  date: '2026-12-21'
  accessed_at: '2026-12-28'
---

## 概述

人形机器人的移动操作需要语义对齐、接触一致、空间可控且物理可执行的全身协调运动，但遥操作或动作捕捉采集此类数据成本高昂，而现有生成方法既不建模也不控制被操作物体。为此，作者提出 CoLM 框架，输入文本描述、物体几何以及人形与物体的初始状态，联合生成人形与物体运动，并支持目标物体位姿乃至完整轨迹级别的空间控制。为获得规模化训练数据，作者将现有人-物交互数据经接触引导精修重定向到人形机器人，构建了移动操作数据集。框架进一步引入交互场这一人形-物体空间关系的稠密表示，作为生成与执行共享的交互目标。实验表明 CoLM 在运动质量、语义保真度、接触保持与动态可执行性上优于现有基线，并在不牺牲接触质量的前提下满足指定的物体级空间约束；作者还在 Unitree G1 人形机器人上成功执行了多样化的移动操作任务。

## 核心内容

### 问题背景
人形机器人的移动操作（loco-manipulation）要求全身运动同时满足语义对齐、接触一致、空间可控与物理可执行。通过遥操作或动作捕捉采集这类运动数据代价高昂；而现有生成式方法未对被操作物体进行建模与控制，难以保证人-物交互的合理性。

### 方法
- **联合生成**：CoLM 以文本描述、物体几何、人形与物体的初始状态为输入，联合生成人形与物体的运动。
- **空间控制**：支持物体级空间约束，控制粒度可从单一目标物体位姿扩展到完整轨迹。
- **交互场（interaction field）**：提出一种人形-物体空间关系的稠密表示，作为生成与执行阶段共享的交互目标。
- **数据构建**：将现有的人-物交互数据通过接触引导精修（contact-guided refinement）重定向到人形机器人，构建大规模人形移动操作数据集。

### 实验与结果
实验显示，CoLM 在运动质量、语义保真度、接触保持和动态可执行性方面优于现有基线，并能在不牺牲接触质量的情况下满足指定的物体级空间约束。作者进一步在 Unitree G1 人形机器人上执行了多样化的移动操作任务，验证了真实场景适用性。更多结果见 https://colm-humanoid.github.io/ 。

### 结论
CoLM 通过联合建模人形与物体运动、引入交互场共享目标以及构建重定向数据集，实现了文本驱动且具备物体级空间可控性的人形移动操作生成与执行。

## Overview

Humanoid loco-manipulation requires coordinated whole-body motion that is semantically aligned, contact-consistent, spatially controllable, and physically executable. However, collecting such motion data through teleoperation or motion capture is costly, while existing generative approaches do not model or control the manipulated object. To this end, we present CoLM, a framework for generating and executing humanoid loco-manipulation from language and explicit object-level spatial constraints. Given a text description, object geometry, and the initial humanoid and object states, CoLM jointly generates humanoid and object motion while supporting spatial control ranging from a target object pose to a full trajectory. To provide training data at scale, we construct a humanoid loco-manipulation dataset by retargeting existing human-object interaction data to humanoid with contact-guided refinement. We further introduce the interaction field, a dense representation of humanoid-object spatial relations that serves as a shared interaction objective across generation and execution. Experiments show that CoLM outperforms existing baselines in motion quality, semantic fidelity, contact preservation, and dynamic executability, while satisfying specified object-level spatial constraints without sacrificing contact quality. We further demonstrate the real-world applicability of CoLM through successful execution of diverse loco-manipulation tasks on a Unitree G1 humanoid. Additional results are available at https://colm-humanoid.github.io/

## 参考
- https://arxiv.org/abs/2612.35354
