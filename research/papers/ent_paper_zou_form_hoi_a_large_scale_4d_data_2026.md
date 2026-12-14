---
$id: ent_paper_zou_form_hoi_a_large_scale_4d_data_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions'
  zh: 'FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions'
  ko: 'FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions'
summary:
  en: Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both
    the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable
    sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable
    sensors, with 43.6 hours of multiview ...
  zh: FORM-HOI 是一个大规模 4D 人-物交互（HOI）数据集，由 Daniel Zou、Shalin Jain、Xianghui Xie 等人构建，无需标记点或可穿戴传感器即可采集。数据集包含 50 名受试者与 96 种日常物体交互的
    43.6 小时多视角立体视频，并配套一条自动标注流水线，将视觉基础模型的逐视角预测融合为全身运动与度量级 6-DoF 物体轨迹。标注精度达到厘米级，且可用于人形机器人重定向与物理仿真中的移动操作策略学习。
  ko: Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both
    the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable
    sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable
    sensors, with 43.6 hours of multiview ...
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
- human_object_interaction
- 4d_dataset
- markerless_motion_capture
- humanoid_robot
- motion_forecasting
- loco_manipulation
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.15683);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.15683 FORM-HOI: A Large-Scale 4D Dataset and Markerless Pipeline for Human-Object Interactions'
  url: https://arxiv.org/abs/2612.15683
  date: '2026-12-09'
  accessed_at: '2026-12-14'
---

## 概述

学习重建、预测与模仿人-物交互需要同时记录人与物体运动的 4D 数据，但现有 4D HOI 数据集因依赖标记点、可穿戴传感器或人工标注而规模有限。FORM-HOI 通过无标记、无可穿戴传感器的采集方式，提供了 43.6 小时的多视角立体视频，覆盖 50 名受试者与 96 种日常物体的交互。其自动流水线融合视觉基础模型的逐视角预测，生成全身运动与度量级 6-DoF 物体轨迹，并通过自动检查与轻量人工复核标记失败片段而不修改任何姿态。与基于标记点的动作捕捉相比，标注达到厘米级精度。作者进一步将交互重定向到人形机器人并在物理仿真中学习移动操作策略，同时验证了该数据集能提升 4D HOI 重建与运动预测方法的跨域泛化能力。

## 核心内容

### 问题背景
重建、预测和模仿人-物交互（HOI）需要 4D 数据，即同时记录人体与物体如何运动。现有 4D HOI 数据集规模仍然较小，原因在于它们依赖标记点、可穿戴传感器或人工标注。

### 数据集
FORM-HOI 是一个大规模 4D HOI 数据集，采集过程不使用标记点或可穿戴传感器。数据包含 43.6 小时的多视角立体视频，涉及 50 名受试者与 96 种日常物体的交互。

### 标注流水线
- 自动流水线将视觉基础模型的逐视角预测融合为全身运动与度量级 6-DoF 物体轨迹。
- 随后通过自动检查与轻量人工复核标记失败片段，且不修改任何姿态。
- 与基于标记点的动作捕捉对比，标注达到厘米级精度。

### 应用与实验
- 将交互重定向到人形机器人，并在物理仿真中学习移动操作（loco-manipulation）策略，对每种物体都得到了成功的策略轨迹。
- 使用 FORM-HOI 训练可提升 4D HOI 重建与运动预测方法的跨域泛化能力。
- 该数据集还使人形机器人策略学习显著更可靠。

### 结论
FORM-HOI 以无标记采集与自动标注流水线，提供了大规模、厘米级精度的 4D 人-物交互数据，并在重建、预测与人形机器人策略学习等下游任务上展现出价值。项目页面：https://nvidia-isaac.github.io/FORM-HOI/

## Overview

Learning to reconstruct, forecast, and imitate human-object interactions (HOI) requires 4D data that records how both the person and the object move. Existing 4D HOI datasets, however, remain small, because they rely on markers, wearable sensors, or manual annotation. We introduce FORM-HOI, a large-scale 4D HOI dataset captured without markers or wearable sensors, with 43.6 hours of multiview stereo video of 50 subjects interacting with 96 everyday objects. An automatic pipeline annotates the recordings by fusing per-view predictions of vision foundation models into whole-body motion and metric 6-DoF object trajectories. Automated checks and a lightweight human review then flag failure segments without changing any pose. Against marker-based motion capture, the annotations reach centimeter-level accuracy. We further retarget the interactions onto a humanoid robot and learn loco-manipulation policies in physics simulation, yielding successful policy trajectories for every object. Training with FORM-HOI improves the cross-domain generalization of 4D HOI reconstruction and motion forecasting methods. It also makes humanoid policy learning substantially more reliable. Project page: https://nvidia-isaac.github.io/FORM-HOI/

## 参考
- https://arxiv.org/abs/2612.15683
