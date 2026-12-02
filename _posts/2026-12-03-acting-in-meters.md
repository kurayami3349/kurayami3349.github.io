---
layout: "post"
title: "Acting in Meters｜未来几何怎样约束真正要执行的动作"
date: "2026-12-03 00:00:00 +0800"
published: true
categories: ["论文笔记"]
tags: ["VLA", "几何表示"]
description: "ICT 为每个动作时刻预测物体坐标系中的未来末端位姿。MAIF 再让当前动作估计查询以米计量的场景点云，并直接修正动作的去噪速度。真机 π₀.₅ 保留 H50E50，五项任务均值从 69.4% 提高到 77.0%。"
math: true
toc: true
paper:
  title: "Acting in Meters: Learning Metric Interactions for Precise Robotic Manipulation"
  authors: "Lijie Wang, Zheng Lu, Yiming Wang, Heyang Yu, Kenghou Hoi, Bowen Hu, Di Cui, Tianyu Xin, Haoran Liao, Wanqi Zhong, Xingjie Fan, Yizhao Xu, Ziliang Wang, Fei Gao, Yiming Li"
  venue: "arXiv 预印本 · 2609.18243v2"
  url: "https://arxiv.org/abs/2609.18243v2"
  pdf: "https://arxiv.org/pdf/2609.18243v2"
  code: ""
  project: ""
  subjects: ["cs.RO", "cs.LG"]
  takeaway: "ICT 为每个动作时刻预测物体坐标系中的未来末端位姿。MAIF 再让当前动作估计查询以米计量的场景点云，并直接修正动作的去噪速度。真机 π₀.₅ 保留 H50E50，五项任务均值从 69.4% 提高到 77.0%。"
  abstract: "Vision-Language-Action models and World-Action Models have advanced language-conditioned robotic manipulation, yet often leave metric relations among actions, objects, and scene geometry implicit. Human manipulation combines semantic understanding of task-relevant objects with spatial feedback that guides hand motion relative to objects and their surroundings. Inspired by this, we introduce a metric interaction framework that models object-level and scene-level interactions in physical Cartesian space at a shared metric scale. At the object level, Interaction-Centric Tokens (ICTs) explicitly represent end-effector pose trajectories relative to manipulated objects and are jointly denoised with actions, providing physically grounded interaction supervision. At the scene level, the Metric Action Interaction Field (MAIF) uses action and ICT queries to attend to metric scene point-cloud features and learns geometry-conditioned action corrections. Through two-stage adaptation, our framework improves diverse VLA and WAM baselines with a small number of additional parameters and training steps. Experiments demonstrate average success-rate gains of 0.80 and 3.59 percentage points on LIBERO and RoboTwin 2.0, respectively, alongside gains of 6.80 percentage points on real-world tasks and 7.45 percentage points on their out-of-distribution variants."
---

{% include paper_note_style.html %}
{% include pdf_embed.html file=page.paper.pdf %}

<div class="paper-note-container" markdown="1">

{% include paper_note_header.html %}

## 1. 问题与背景
{: #problem }

从同一个基座坐标向前伸手 5 cm，可以是在向开口靠拢，也可以是越过了开口。前者取决于手与目标的相对关系，后者还取决于沿途场景。论文把物体局部坐标与整幅场景尺度作为两种互补的几何信息。ICT 与动作共同生成，MAIF 利用场景点云修正动作的去噪方向。

## 2. 核心贡献
{: #contributions }

第一阶段让动作与物体相对轨迹共享去噪过程。第二阶段固定该策略，引入以当前场景为依据的动作修正。分阶段训练留下了一个可检验的问题：加入可以预测的几何变量以后，实际动作还能从三维场景中获得多少额外改善？

## 3. 方法
{: #method }

### ICT · 一个动作时刻对应一个相对位姿

在未来时刻 h，将世界系中的末端位姿左乘物体位姿的逆，即得物体系中的末端位姿。简单写作 $$T_{OE}=T_{WO}^{-1}T_{WE}$$，其中 $$T_{AB}$$ 把 B 系坐标变到 A 系，W、O、E 分别指世界、物体和末端。每臂每步 3 维平移（米）加旋转矩阵前两列的 6 维旋转表示。左右臂合计可用 18 维，缺失臂和填充掩码处理。物体身份与位姿来自仿真状态或真机标注，用于生成训练标签。

动作流和 ICT 流有独立输入投影和速度头，共享动作块、步位置和噪声水平，噪声样本独立。时刻 h 的两个 token 可互相注意。相对轨迹接受 flow 损失，并在低噪声区解码干净姿态，另算平移和旋转的物理空间误差。这样，“预测对了归一化数值”和“末端相对物体的位置、朝向对了”各有训练信号。原文 §3.1。

### MAIF · 把点云证据送进动作更新

先从冻结专家的当前去噪结果估计干净动作，经反归一化和运动学得到基座系中的预测末端位置。每臂、每时刻以预测位移构造 query，读取标定深度反投影得到的场景点云特征；ICT 分支的 query 还带对应物体系位姿。点坐标保留米制尺度。真机用 8,192 点及表面法向，冻结 Sonata 编码器和策略，训练约 200M 参数的 MAIF。时间注意连接同一只手的不同步，双臂注意连接同一步的两只手。

零初始化输出头从干净空间修正量导出去噪速度修正，高噪声阶段以 (1−σ)² 抑制修正。训练在速度空间和解码后的物理空间都计算损失。**推理只调用 MAIF 的动作分支**；冻结专家内的动作与 ICT 仍持续交换信息。原有 scheduler 接收修正过的动作速度，机器人最终执行动作块。原文 §3.2、附录真机设置。

<figure><a href="/img/arxiv-2609.18243/original-fig2.png"><img loading="lazy" src="/img/arxiv-2609.18243/original-fig2.png" alt="物体相对轨迹与场景修正分支"></a><figcaption>原文图 2 · 物体相对轨迹与场景修正分支。来源 2609.18243v2，点击查看大图。</figcaption></figure>

<figure class="reading-figure"><a href="/img/arxiv-2609.18243/reading.svg"><img loading="lazy" src="/img/arxiv-2609.18243/reading.svg" alt="把物体和末端轨迹一起平移、旋转，基座系中的轨迹改变，物体系中的相对轨迹相同。按刚体变换绘制，两图同尺度。"></a><figcaption>阅读重构 · 把物体和末端轨迹一起平移、旋转，基座系中的轨迹改变，物体系中的相对轨迹相同。按刚体变换绘制，两图同尺度。</figcaption></figure>

## 4. 实验与证据
{: #evidence }

RoboTwin 2.0、LIBERO 和五项真机实验回答不同问题。表 3 中，π₀.₅ 在 RoboTwin 随机化条件下，加 ICT 从 **46.00% 到 48.98%**，再加 MAIF 到 **51.18%**。平均 clean/random 依次为 58.34%、59.95%、61.22%。后一步同时增加点云、适配器和训练，在动作结果上测到了增量。

表 3 中打乱坐标对齐、改变尺度、只用 flow 监督的细分对照主要在 **Fast-WAM** 上完成。例如只给速度监督的平均成功率为 40.36%，完整方法为 45.78%；另训 5k 步的基础模型为 40.63%。这些对照支持几何一致性在该主干上的作用；π₀.₅ 各个子项的独立贡献仍待测。

表 4 与附录真机协议中，π₀.₅ 每任务每法 100 次，均预测并执行 50 步，去噪 10 次。五项均值 69.4% → 77.0%，换场景或灯光后平均 50.0% → 57.4%。这提供了保持原执行节奏、改善动作生成的实例。成功率与毫米位姿误差属于不同指标。

## 5. 相关工作
{: #related-work }

与 ActGaze 比，ICT 引入有方向和尺度的监督，MAIF 还在部署时增加标定深度；两篇的成本与实验设置不同。

## 6. Insights · 思考与启示
{: #takeaways }

**ICT 编码期望的未来相对运动。** 它和“此刻手在孔左侧 3 mm，所以本步向右修”的伺服律之间还有两个环节：模型要从当前观测推断位姿，再学出相应动作。MAIF 的价值在于给第二个环节接入可度量的场景信息和可训练的速度修正路径。真机总增益包含额外传感、容量和训练，不能全归在某个 token 上。

**怎样验证动作确实用到了几何预测？** 先锁定双 RGB、H50E50、训练帧数和动作损失，给相同模型相同相对轨迹标签，比较“只做辅助预测”和“允许动作读取预测”。在对称位姿扰动下同时记录几何预测误差、首段位移沿纠错方向的投影和首次接合率。若只提升了预测准确度，优先追查几何到动作的通路；若动作方向已对但幅度失真，再比较稀疏与逐步几何或加入有量纲的姿态损失。最后单独评估深度的增量。

## 参考与补充
{: #references }

核读位置：§3.1–3.2，表 1、3–5、14–15，真机执行协议。

[论文版本](https://arxiv.org/abs/2609.18243v2) · [原文与图表](https://arxiv.org/html/2609.18243v2)

</div>
