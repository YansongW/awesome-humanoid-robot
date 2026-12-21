---
$id: ent_paper_patel_comet_growing_full_body_motion_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Comet: Growing Full-Body Motion from Egocentric Observations'
  zh: 'Comet: Growing Full-Body Motion from Egocentric Observations'
  ko: 'Comet: Growing Full-Body Motion from Egocentric Observations'
summary:
  en: 'Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available,
    but the wearer''s hands and body are observed only intermittently. Image-based detections introduce additional uncertainty,
    as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates
    egocentric full-body ...'
  zh: Comet 是一个运动扩散模型，将第一人称视角下的全身运动重建表述为生成式运动修补问题。作者来自 Chaitanya Patel、Mathis Petrovich、Davis Rempe、Yufei Ye、Kevin Xie、Ehsan
    Adeli、Umar Iqbal、Jiefeng Li 等人。其核心在于以相机为根的运动表示与噪声感知条件机制，使模型能够融合稀疏、间歇且带噪声的观测，并在运动精度与质量上超越既有方法。
  ko: 'Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available,
    but the wearer''s hands and body are observed only intermittently. Image-based detections introduce additional uncertainty,
    as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates
    egocentric full-body ...'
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
- egocentric_motion
- motion_diffusion
- motion_inpainting
- full_body_reconstruction
- noise_aware_conditioning
- humanoid_robot
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-21'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-21). Bibliographic metadata from arXiv API (2612.25656);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.25656 Comet: Growing Full-Body Motion from Egocentric Observations'
  url: https://arxiv.org/abs/2612.25656
  date: '2026-12-16'
  accessed_at: '2026-12-21'
- id: src_002
  type: website
  title: Project page
  url: https://research.nvidia.com/labs/dair/comet/
  accessed_at: '2026-12-21'
---

## 概述

从头部佩戴传感器恢复全身运动是一个严重欠约束的问题：相机轨迹已知，但佩戴者的手部与身体仅被间歇性观测到，而基于图像的检测还会引入抖动等误差并传播到重建结果中。Comet 将这一问题重新表述为生成式运动修补，采用以相机为根的运动表示，其中包含关节射线-深度特征，使异构观测能够在生成过程中直接覆写运动特征的子集。相机轨迹确定根运动，3D 手腕观测同时提供射线与深度，2D 身体关键点只约束关节射线而深度未知，模型通过掩码条件学习补全其余运动。为应对不可靠检测，作者引入噪声感知条件，为每个观测配对一个反映其预期误差的扩散噪声水平，从而在贴近干净观测的同时借助学习到的运动先验修正噪声观测。实验表明 Comet 在运动精度与质量上均优于先前方法，并可用于为人类与人形机器人骨架的第一人称视频补充全身运动标注。

## 核心内容

### 问题背景

从头部佩戴的传感器恢复全身运动面临严重的欠约束性：相机轨迹是可获得的，但佩戴者的手部和身体只在部分时刻被观测到。此外，基于图像的检测会带来额外的不确定性，例如抖动等误差会传播进重建出的运动。因此需要一种方法，能够在观测稀疏、间歇且含噪的条件下生成合理的全身运动。

### 方法

Comet 是一个运动扩散模型，把第一人称全身重建建模为生成式运动修补（generative motion inpainting）。

- **以相机为根的运动表示**：表示中包含关节射线-深度特征（joint ray-depth features），使异构观测能够在生成过程中直接覆写运动特征的子集。
- **异构观测的对应关系**：相机轨迹指定根运动；3D 手腕观测同时提供射线与深度；2D 身体关键点约束关节射线，而深度保持未知。
- **掩码条件补全**：模型通过掩码条件（masked conditioning）学习补全剩余运动，从而适应稀疏与间歇观测的不同组合。
- **噪声感知条件**：为处理不可靠检测，每个观测都配对一个扩散噪声水平，用以反映其预期误差。这使 Comet 能够紧密跟随干净观测，同时通过学习到的运动先验对噪声观测进行修正。

### 实验设置与结果

作者在两类基准上评估 Comet：一类是使用模拟干净观测的运动捕捉基准，另一类是使用含噪检测的真实世界基准。结果显示，Comet 在运动精度与质量两方面均优于先前方法。

### 应用与结论

作者展示了 Comet 的一项应用：为第一人称视频补充全身运动标注，且同时支持人类骨架与人形机器人骨架。整体而言，Comet 通过生成式修补与噪声感知条件，将欠约束、含噪的第一人称观测转化为完整且合理的全身运动。

## Overview

Recovering full-body motion from head-mounted sensors is severely underconstrained: the camera trajectory is available, but the wearer's hands and body are observed only intermittently. Image-based detections introduce additional uncertainty, as errors like jitter can propagate into the reconstructed motion. We present Comet, a motion diffusion model that formulates egocentric full-body reconstruction as generative motion inpainting. Our camera-rooted motion representation includes joint ray-depth features, allowing heterogeneous observations to directly overwrite subsets of the motion features during generation. The camera trajectory specifies root motion, 3D wrist observations provide both ray and depth, and 2D body keypoints constrain joint rays while leaving depth unknown. Comet learns to complete the remaining motion through masked conditioning, accommodating varying combinations of sparse and intermittent observations. To handle unreliable detections, we introduce noise-aware conditioning that pairs each observation with a diffusion noise level reflecting its expected error. This allows Comet to follow clean observations closely while refining noisy ones through the learned motion prior. Comet outperforms prior methods in motion accuracy and quality, both on motion-capture benchmarks with simulated clean observations and on real-world benchmarks with noisy detections. We demonstrate its use in augmenting egocentric videos with full-body motion annotations for both human and humanoid robot skeletons.

## 参考
- https://arxiv.org/abs/2612.25656
- https://research.nvidia.com/labs/dair/comet/
