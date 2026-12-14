---
$id: ent_paper_yuan_listen_speak_and_move_controll_2026
$schema: ../../data/schema/v1/entry_schema.json
$version: 1
type: paper
names:
  en: 'Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids'
  zh: 'Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids'
  ko: 'Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids'
summary:
  en: Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent
    should move. Voice largely sets when to move, yet what kind of behavior to produce depends on whether the agent is speaking
    or listening, and how much to move varies between people. We present LISMO, which gives a frozen voice language model
    a controllable whole body, on avatars ...
  zh: LISMO 是一个面向虚拟形象与人形机器人的全身对话交互框架，由 David D. Yuan、Juze Zhang、Heng Yu 等人提出。它让冻结的语音语言模型获得可控的全身运动能力：按角色将双方语音送入语音模型，再由面部、上身、手部和下身四个运动专家通过单向共享注意力读取该信息，并借助无标注的活动水平控制各部位的运动幅度。在留出对话数据上，LISMO
    将上身速度 Fréchet 距离降至 6.0（对比模型为 14.0），且是唯一实现说话动作与自身语音同步的模型。
  ko: Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent
    should move. Voice largely sets when to move, yet what kind of behavior to produce depends on whether the agent is speaking
    or listening, and how much to move varies between people. We present LISMO, which gives a frozen voice language model
    a controllable whole body, on avatars ...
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
- whole_body_control
- conversational_motion_generation
- humanoid_robots
- speech_language_models
- motion_retargeting
- rectified_flow
verification:
  status: unverified
  reviewed_by: ai
  reviewed_at: '2026-12-14'
  confidence: medium
  notes: Weekly auto-discovery by scripts/weekly_discovery.py (2026-12-14). Bibliographic metadata from arXiv API (2612.12202);
    zh content drafted by DeepSeek (deepseek-chat) from the abstract. Unverified until human review of the weekly discovery
    PR.
sources:
- id: src_001
  type: paper
  title: 'arXiv:2612.12202 Listen, Speak, and Move: Controllable Whole-Body Conversational Interaction from Avatars to Humanoids'
  url: https://arxiv.org/abs/2612.12202
  date: '2026-12-07'
  accessed_at: '2026-12-14'
- id: src_002
  type: website
  title: Project page
  url: https://listen-speak-move.github.io
  accessed_at: '2026-12-14'
---

## 概述

现有语音语言模型已能流畅对话，但语音本身并不决定具身智能体该如何运动：语音主要决定何时动，而动作类型取决于智能体是在说话还是倾听，运动幅度则因人而异。LISMO 为冻结的语音语言模型接上可控的全身，同时适用于虚拟形象和人形机器人。智能体与对话伙伴的语音按角色路由进入语音模型，面部、上身、手部和下身四个运动专家通过单向共享注意力关注该信息，语音模型本身保持不变，其处理的指令无需独立文本编码器即可传递到身体。运动以 4 秒分块、块因果潜变量配合 rectified flow 生成，发出后不再修改，以满足机器人执行需求。实验显示，LISMO 在留出对话上的上身速度 Fréchet 距离优于三个已发布对话模型，说话动作与自身语音同步，并能遵循给定的人体活动水平；同一运动可重定向到三台人形机器人，其中两台完成跟踪且活动控制得以保留。

## 核心内容

### 问题背景
语音语言模型已能进行流畅的口语对话，但仅凭语音无法确定具身智能体应当如何运动。语音在很大程度上决定“何时动”，而“产生何种行为”取决于智能体处于说话还是倾听角色，运动幅度则存在个体差异。现有方法缺少对全身运动的可控生成，也难以直接部署到机器人上。

### 方法
- **语音路由**：智能体与对话伙伴的语音按角色分别路由进入冻结的语音语言模型。
- **运动专家**：设置面部、上身、手部、下身四个运动专家，通过单向共享注意力关注语音模型的信息；语音模型保持不变，其处理的指令无需独立文本编码器即可到达身体。
- **活动水平控制**：从运动本身计算无标注的活动水平，用于控制每个角色下各身体区域的运动幅度。
- **运动生成**：以 4 秒分块、块因果潜变量配合 rectified flow 生成运动，发出后不再修订，符合机器人执行要求。

### 实验设置与关键结果
- 在留出对话数据上，LISMO 的上身速度 Fréchet 距离为 6.0，而三个已发布对话模型中最接近者为 14.0，降幅超过一半。
- LISMO 是唯一使说话动作与自身语音保持同步的模型。
- 给定人体活动水平时，LISMO 能遵循该水平，$R^2$ 为 0.51–0.78；不提供时最高仅为 0.28。
- 同一运动被重定向到三台人形机器人，其中两台完成跟踪，且活动控制得以保留。

### 结论
LISMO 在不改动语音语言模型的前提下，为其赋予可控的全身运动能力，兼顾虚拟形象与人形机器人部署，并在运动自然度、语音同步性和活动水平可控性上取得优势。

## Overview

Speech language models now hold fluent spoken conversations, but speech alone does not determine how an embodied agent should move. Voice largely sets when to move, yet what kind of behavior to produce depends on whether the agent is speaking or listening, and how much to move varies between people. We present LISMO, which gives a frozen voice language model a controllable whole body, on avatars and humanoid robots alike. The agent's and its partner's speech are routed by role into the voice model, and four motion experts for the face, upper body, hands, and lower body attend to it through one-way shared attention; the voice model is unchanged, and instructions it processes reach the body without a separate text encoder. An annotation-free activity level, computed from motion, controls how much each region moves in each role. Motion is generated in 4 s chunks of block-causal latents with rectified flow and is never revised once emitted, as required for execution on a robot. On held-out conversations, LISMO more than halves the upper-body velocity Fréchet distance of the closest of three released conversational models (6.0 vs. 14.0), is the only one whose speaking motion is synchronized with its own speech, and follows a person's activity level when given it ($R^2$ 0.51-0.78 vs. at most 0.28 without it). The same motion is retargeted to three humanoid robots and tracked on two, with its activity control preserved.

## 参考
- https://arxiv.org/abs/2612.12202
- https://listen-speak-move.github.io
