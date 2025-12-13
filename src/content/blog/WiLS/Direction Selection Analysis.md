---
title: "Choosing My Path: Pure Theory, AI Algorithms, or Wireless Localization?"
description: "Pre-research Work: Reading Foundational Literature and Defining the Research Focus Before Joining Prof. Zhao Yubin’s Lab."
image: ../cover/cover_13.png
publishDate: 2025-12-13
tags:
  - SCIE
  - PR
---
### Pure Theory

### AI Algorithms

### Wireless Localization

#### 基于延迟匹配的 WiFi 多普勒速度估计与感知

>[!note]  Paper Details
>- **Publication Venue:** 第十九届全国电波传播年会
>- **Authors:**​ Yubin Zhao (Sun Yat-sen University), Zhuolong Chen (Sun Yat-sen University), Xiaofan Li (Jinan University, Corresponding Author)
>- **Received:**​ August 31, 2025

利用 WiFi 信号（CSI），不通过摄像头，实现对他人的**被动定位**、**轨迹追踪** 以及 **动作识别 (跌倒、走路、跳跃等)**

**Abstract**：无线感知能够实现对人体姿态、动作和位置的非接触式追踪，在智慧养老、智慧医疗和虚拟现实等领域具有广泛应用 。然而，该技术目前面临环境泛化能力有限、缺乏可解释性以及无法进行多任务识别等问题 。本项目从无线感知的基本物理原理入手，通过开发一种基于模型的信号**延迟匹配（Latency Matching）** 处理方法来估计多普勒速度，从而实现对室内空间活动人体的速度估计和轨迹追踪，进而完成对人体行为的多任务感知 。本文所提出的方法具有环境适应性强、可解释性好以及轻量化的特点 。经过实验验证，我们实现了**位置误差在1米以内的被动定位**，该方法不受环境变化和噪声的影响，能够有效地追踪目标 。

##### Method Motivation

在物联网（IoT）和6G**通信感知一体化**的背景下 ，作者希望利用无处不在的WiFi信号（特别是CSI，信道状态信息）来实现一种**低成本**、**非接触**、且能同时**兼顾“定位追踪”与“行为识别”** 的多任务感知系统。

作者试图找到一种既能像传统信号处理那样具备物理可解释性，又能像现代AI方法那样处理复杂任务的中间路线

###### Limitations of Existing Methods

| 对比维度      | 基于模型的方法（传统信号处理）                        | 基于深度学习的方法                            |
| :-------- | :------------------------------------- | :----------------------------------- |
| 核心原理      | 从无线感知的物理原理（如多普勒效应）出发，采用传统信号处理技术进行参量估计。 | 利用深度神经网络从海量数据中自动学习特征与模式。             |
| 鲁棒性/泛化能力  | 容易受到环境噪声和多径效应的干扰，环境适应性有限。              | 需要海量数据训练，对环境变化敏感，泛化性能不佳。             |
| 智能化与多任务能力 | 难以实现复杂的多任务感知（如同时进行定位和动作分类）。            | 能够处理复杂模式，具备实现多任务识别的潜力。               |
| 可解释性      | 基于明确的物理模型，处理过程清晰，可解释性强                 | 难以理解模型具体学习到的特征，决策过程不透明。              |
| 计算与数据依赖   | 计算可能存在冗余                               | 模型性能严重依赖训练数据的规模和质量。                  |

###### Research Insight

人体运动产生的动态分量在复平面上的旋转效应，会导致CSI的幅度和相位极值发生变化，且这种变化与多普勒速度之间存在明确的“延迟关系”。

- **延迟匹配**：
