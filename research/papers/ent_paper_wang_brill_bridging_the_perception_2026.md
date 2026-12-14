---
$id: ent_paper_wang_brill_bridging_the_perception_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion'
  zh: 'BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion'
  ko: 'BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion'
summary:
  en: Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms,
    and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud
    noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement
    accuracy and locomotion stability. To ...
  zh: BriLL 是面向人形机器人感知运动（perceptive locomotion）的框架，由 Yiwen Wang、Sicen Li、Xikun Liu、Ruiqi Yu、Linqiang Zheng、Chao Li、Jun Wu、Qiuguo
    Zhu 提出，旨在弥合 LiDAR 高度图在仿真与真实世界之间的感知差距。其核心包括高度参考不变的地形表征（通过减去地图均值消除统一垂直偏移，并由编码器融合高度图与本体感知历史）以及机载建图流程（多帧点云融合、踏面结构引导补全与高频位姿对齐）。仿真中五类地形的平均成功率接近理想地图参考，单一策略在全尺寸人形机器人上零样本部署，可稳定穿越多种地形，并在水洼、夜间低光等挑战条件下可靠行走。
  ko: Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms,
    and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud
    noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement
    accuracy and locomotion stability. To ...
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
- humanoid_locomotion
- lidar_height_map
- terrain_perception
- sim_to_real
- onboard_mapping
- perceptive_locomotion
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.16671);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.16671 BriLL: Bridging the Perception Gap in LiDAR Height Maps for Humanoid Locomotion'
  url: https://arxiv.org/abs/2612.16671
  date: '2026-12-10'
  accessed_at: '2026-12-14'
---

## 概述

人形机器人在楼梯、高台和间隙等复杂地形上行走时依赖可靠的地形感知，而 LiDAR 高度图虽能提供结构化地形信息，却因点云噪声、遮挡与里程计漂移而在真实世界中偏离仿真输入，进而降低落脚精度与运动稳定性。为此，作者提出 BriLL 感知运动框架，将高度参考不变的地形表征与机载建图相结合：通过减去地图均值去除统一垂直偏移，由编码器融合高度图与本体感知观测历史生成供策略使用的地形表征，并在训练阶段用解码器从该表征重建无噪声高度图。机载建图流程融合多帧点云，结合踏面结构引导的补全与高频位姿对齐来提升高度图的几何质量。仿真结果显示，五类地形的平均成功率接近理想地图参考；单一策略在全尺寸人形机器人上实现零样本部署，能够稳定穿越多样地形，并在水洼与夜间低光等挑战条件下保持可靠运动。

## 核心内容

### 问题背景
人形机器人在楼梯、高台、间隙等复杂地形上行走时需要可靠的地形感知。LiDAR 高度图可提供结构化地形信息，但真实场景中的点云噪声、遮挡和里程计漂移会使高度图偏离仿真输入，导致落脚精度下降、运动稳定性变差。

### 方法
- **高度参考不变的地形表征**：对高度图减去地图均值，以消除统一的垂直偏移；编码器将处理后的高度图与本体感知观测历史融合，输出供策略使用的地形表征。
- **训练期重建约束**：训练时使用解码器从该地形表征重建无噪声高度图。
- **机载建图流程**：融合多帧点云，结合踏面结构引导的补全与高频位姿对齐，提升高度图的几何质量。

### 实验与结果
- 仿真中，五类地形的平均成功率接近理想地图参考。
- 单一策略在全尺寸人形机器人上零样本部署，实现多种地形的稳定穿越。
- 在水洼、夜间低光等挑战条件下仍能保持可靠运动。

### 结论
BriLL 通过高度参考不变表征与机载建图，缩小了 LiDAR 高度图在仿真与真实世界之间的感知差距，使单一策略可零样本迁移至全尺寸人形机器人并稳定应对复杂地形与不利环境条件。

## Overview

Humanoid robots require reliable terrain perception when traversing complex terrains such as stairs, high platforms, and gaps. Light detection and ranging (LiDAR) height maps can provide structured terrain information, but point cloud noise, occlusion, and odometry drift cause real-world height maps to deviate from simulation inputs, degrading foot-placement accuracy and locomotion stability. To this end, we propose BriLL, a perceptive locomotion framework for humanoids that combines a Height-Reference-Invariant Terrain Representation with onboard mapping. We subtract the map mean to remove uniform vertical offsets. An encoder fuses the resulting height map with proprioceptive observation history to produce a terrain representation for the policy. During training, a decoder reconstructs the noise-free height map from this representation. The onboard mapping pipeline fuses point clouds from multiple frames, combining tread-structure-guided completion with high-frequency pose alignment to improve the geometric quality of the height map. In simulation, the average success rate across the five terrain classes approaches that of the ideal-map reference. We deploy a single policy zero-shot on a full-size humanoid robot, achieving stable traversal of diverse terrains as well as reliable locomotion under challenging conditions such as water puddles and low light at night.

## 参考
- https://arxiv.org/abs/2612.16671
