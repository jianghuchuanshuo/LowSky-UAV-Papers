# LowSky-UAV-Papers
A curated reading list for low-altitude UAV control, recognition, navigation, localization, and multimodal information processing.

## 开放词汇-无人机-导航/航迹预测/航迹规划
### 2026：（按年份细分类）
### [1] 1Rao P, Zhang W, Balestriero R, et al. Skyjepa: Learning long-horizon world models for zero-shot sim-to-real control of quadrotors[J]. arXiv preprint arXiv:2606.23444, 2026.（GB/T引用格式）
SkyJEPA：面向四旋翼无人机零样本 sim-to-real 控制的长时程世界模型学习 （中文标题）
<details>
<summary>摘要</summary>
精确的动力学模型对于机器人系统的知情决策至关重要，特别是对于在不确定条件下运行的敏捷飞行器而言。神经网络动力学模型对于捕获复杂的非线性效应具有吸引力，但现有的预测方法难以进行长时预测，因为它们的自回归滚动机制放大了误差随时间的变化。联合嵌入预测结构( Joint Embedding Predictive Architectures，JEPA )通过在潜在空间中建模动态提供了一种令人信服的替代方案，但先前JEPA风格的机器人导航方法主要是针对运动学级规划进行研究的，在高频控制方面的研究有限。在这项工作中，我们介绍了用于实时四旋翼控制的JEPA风格模型。 该方法将潜在动力学模型与一种新颖的物理启发探测器相结合，将冻结的潜在状态映射到可解释的状态，从而实现基于物理的长视距预测。此外，我们将学习到的模型与基于采样的最优控制解决方案相结合，以利用其在嵌入式硬件上实时控制的预测能力。最后，为了减少对昂贵和不安全的真实世界数据收集的依赖，我们开发了用于自动生成数据集的结构化管道。大量的开环和室外闭环实验证明了准确的预测，鲁棒的零样本实时传输，以及在不同操作条件下的强泛化能力。
<img width="1761" height="510" alt="image" src="https://github.com/user-attachments/assets/a4aa11e3-9604-4bbc-85f9-b45ced7e27d6" /> （框架图）
对提出的框架进行概述:我们学习了一个JEPA风格的潜在动力学模型，并通过一个物理启发的探测器将抽象的嵌入映射到物理上有意义的状态，从而实现了稳定的长视距四旋翼飞行器预测。该模型完全基于领域随机化的仿真数据进行训练，并部署在基于采样的控制器中，在室外飞行实验中得到了验证，实现了实时执行和鲁棒的零样本近真实传输。（框架图描述）
</details>




## 开放词汇-低空-感知/识别/检测/定位


## 低空-多模态信息

### 2026 射频+视觉
### [1] WAN Y Y, LIANG H T, WU G Y, et al. **Precise RF-Vision Fusion UAV Positioning and Identification for 6G Spectrum Security**[J]. IEEE Journal on Selected Areas in Communications, 2026, 44(10): 3949-3964. DOI:10.1109/JSAC.2026.3671229
面向6G频谱安全的精准射频-视觉融合无人机定位与识别
<details>
<summary>摘要</summary>
    在未来智能网络中，对未经授权的无人驾驶航空器（UAV）进行精确定位与识别，对于频谱安全和隐私保护至关重要。尽管已经研究了各种单模态方法，但其性能在传感器特定噪声下会退化，导致性能和鲁棒性欠佳。为应对这些安全挑战，我们提出了一种多层射频（RF）-视觉融合框架，该框架协同利用UAV RF信号的时间-频谱特征与空间-视觉信息，以实现精确且鲁棒的UAV定位与识别。此外，设计了相应的统一RF-视觉融合网络（RFViNet），以利用RF-视觉跨模态互补性和语义协同。具体而言，通过利用新颖的RF信息引导候选生成、RF增强特征调制和RF引导语义查询模块，RFViNet有效利用了RF和视觉模态的互补优势。此外，开发了一个实用的RF-视觉平台，以在各种挑战性条件下评估我们方法的性能。在真实世界数据集上的实验结果表明，所提方法取得了具有竞争力的85.8%平均精度AP50，凸显了其在未来智能无线网络中增强频谱安全的潜力。
    <img src="assets/image-20261125110441350.png" alt="image-20261125110441350" style="width:88%;" /><br>
    主要框架概述：<br>
    针对单射频或视觉模态易受噪声干扰、鲁棒性不足的缺陷，提出多层 RF-Vision 融合框架 RFViNet，同步提取无人机射频信号的时频特征与图像的空间视觉特征，依靠射频引导候选框生成、射频增强特征调制、射频引导语义查询三大核心模块挖掘跨模态互补性与语义协同性，实现多模态信息深度融合，配套搭建实测平台在复杂场景下开展验证，在真实数据集上达到 85.8% 的 AP₅₀精度，可稳定完成无人机定位与识别任务，提升 6G 无线网络频谱安全防护能力。
</details>


### [2]  A Distance-Aware Vision-RF Multimodal Fusion Framework for Low-Altitude UAV Individual Identification[C]//2026 IEEE International Conference on Pattern Recognition, Machine Vision and Artificial Intelligence (PRMVAI). IEEE, 2026.

一种面向低空无人机个体识别的距离感知视觉-射频多模态融合框架

<details>
<summary>摘要</summary>
    单模态无人机识别易受成像退化、电磁干扰、信道变化影响，识别精度与鲁棒性受限。该文面向复杂低空环境，提出距离感知的视觉 - RF 多模态融合无人机个体识别框架，针对不同识别距离设计两套融合网络：针对中远距（目标尺度小、纹理不足）提出 RDDF-Net；针对中距（多模态细粒度信息充足）提出 MTFF-Net。实验表明 RDDF-Net 中远距识别精度 96.40%，MTFF-Net 中距识别精度 96.92%，优于单模态与主流基线方法。<br>
   <img src="assets/image-20261126212639569.png" alt="image-20261126212639569" style="width:60%;" /><br>
    主要框架概述：<br>
    整体为距离感知双分支架构，按距离分流；①RDDF-Net（中远距双模态）：视觉分支提取外观特征、RF 分支提取 I/Q 时域波形特征，采用动态权重机制对分类结果做决策层融合；②MTFF-Net（中距三模态）：输入图像、I/Q 时域信号、STFT 频谱图，通过跨模态特征对齐 + 模态门控注意力完成特征层融合，联合判别。
</details>



### [3] DUAN Y S, ZHANG J N, XUE L, et al. RF-IRSynNet: cross-modal radio frequency-infrared fusion for robust UAV recognition[J]. Journal of Systems Engineering and Electronics, 2026, 37(3):.

RF-IRSynNet：用于鲁棒无人机识别的跨模态射频-红外融合

<details>
<summary>摘要</summary>
    无人机广泛应用带来空域安全风险，远距离、视觉退化场景下单红外或射频识别存在固有缺陷；现有工作较少联合红外图像与射频信号开展无人机类型识别，两类模态特征异构性强，联合表征困难。该文提出 RF-IRSynNet，融合红外图像与无人机射频发射信号实现分类。红外支路基于 YOLOv11 检测候选目标并提取语义特征；射频支路使用储备池计算编码时频动态特征；采用自适应置信度加权软投票策略融合双模态输出。该框架远距离识别鲁棒性强，小训练样本下仍可保持高识别精度，适用于真实低空监测场景。<br>
   <img src="assets/image-20261126213049244.png" alt="image-20261126213049244" style="width:67%;" /><br>
    主要框架概述：<br>
    双模态独立编码 + 决策层融合架构。红外分支：YOLOv11 检测 + 语义特征提取；RF 分支：储备池计算（Reservoir Computing）建模时频序列；融合模块：自适应置信度软投票，根据模态可靠性动态分配权重输出最终识别结果。
</details>




## VLA



## 多模态hash检索



## 多模态信息融合

### 综述性论文

### 2026

### [1] DUFUMIER B, CASTILLO NAVARRO J, TUIA D, et al. What to align in multimodal contrastive learning?[C]//International Conference on Learning Representations. Vienna: ICLR, 2025.
多模态对比学习中应对齐什么？
<details>
<summary>摘要</summary>
    人类通过多感官整合感知世界，融合不同模态的信息以调整自身行为。基于对比学习的对齐是多模态自监督学习的有效方案：该方案将每种模态视作同一实体的不同视图，在共享表征空间中对齐跨模态特征。但该方法存在固有局限 —— 它仅能学习模态间共享冗余信息，而多模态交互还存在其他形式。本文提出 CoMM（Contrastive Multimodal）对比多模态学习策略，支持各模态在统一多模态空间内交互。该方法不再施加跨模态 / 模态内约束，而是通过最大化多模态特征增强版本之间的互信息完成表征对齐。理论分析表明，该范式可以自然解耦出**共享信息、协同信息、独有信息，能够刻画冗余之外的多模态交互。实验分为受控环境与真实场景：受控实验证明 CoMM 可有效捕获冗余、独有、协同三类信息；真实场景实验证明 CoMM 能够学习复杂多模态交互，在 7 项多模态基准任务上取得 SOTA 效果。
    <img src="assets/image-20261125105657500.png" alt="image-20261125105657500" style="width:88%;" /><br>
框架概述：本文提出 CoMM 这一对比多模态学习框架，摒弃传统多模态对比学习对单模态特征施加显式跨模态或模态内对齐约束、仅挖掘模态间冗余共享信息的固有范式，先利用独立编码器提取各模态特征，再将特征融合得到统一的多模态联合表征，通过对该联合表征实施两组不同的数据增强，以 InfoNCE 损失最大化增强后联合表征之间的互信息，依托偏信息分解理论，该优化目标可自然解耦并捕获模态共享信息、模态独有信息以及模态协同增益信息，突破仅学习冗余信息的局限，在受控实验中验证了其对三类信息的建模能力，并在七项真实多模态下游任务上学习复杂多模态交互，取得了当前最优性能。
</details>




### [2] LI S T, TANG H. Multimodal Alignment and Fusion: A Survey [J]. arXiv preprint arXiv:2411.17040v2, 2025. Multimodal Alignment and Fusion：多模态对齐与融合综述

<details> <summary>摘要</summary> 随着文本、图像、音频、视频等多模态数据规模与多样性不断增长，多模态对齐与融合成为机器学习领域的重要研究方向。现有综述大多聚焦特定模态或者有限融合策略，该综述采用以结构为中心、方法驱动的通用分析框架，调研260余篇相关文献，从数据级、特征级、输出级融合的结构视角，以及统计、核方法、图模型、生成式、对比学习、注意力机制、大语言模型方法的技术范式，系统梳理多模态对齐与融合关键技术。同时总结跨模态不对齐、计算瓶颈、数据质量、模态鸿沟等关键挑战，介绍其在社交媒体分析、医学影像、情感识别、具身智能等领域实际应用，为后续多模态学习系统在可扩展性、鲁棒性、泛化能力方向的研究提供参考。<img src="assets/image-20261204215634077.png" alt="image-20261204215634077" style="zoom:67%;" /> <br> 主要框架概述：<br> 该综述采用双维度分类体系。结构维度分为数据级、特征级、输出级三类融合；方法维度涵盖统计方法、核方法、图模型方法、生成式方法、对比学习方法、注意力方法、基于大语言模型的方法；梳理Two‑Tower、Two‑Leg、One‑Tower三类主流多模态模型架构，剖析模态鸿沟、计算效率、数据集质量、伦理偏见等现存挑战并给出未来研究方向。 </details>



## 锂电池分类

