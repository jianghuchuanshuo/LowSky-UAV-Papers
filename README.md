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

### 2025：
[1] Yuan C, Zhou Y H, Guo C H, et al. Seeing with Words: Interpretable Language-Guided Drone Geo-localization via LLM-Enriched Semantic Attribute Alignment[J]. IEEE Transactions on Multimedia, 2025, 28: 2132-2144. DOI: ...
Seeing with Words：基于大模型增强语义属性对齐的可解释语言引导无人机地理定位
> 摘要
<details><summary>摘要</summary>
Natural language-guided drone geo-localization (DGL) provides an intuitive and scalable mode of human-drone interaction for tasks such as search, rescue, and surveillance. Recent Vision-Language Models (VLMs) can learn semantic correspondences between text and images during fine-tuning. However, their performance in DGL tasks remains constrained, as complex instructions and cluttered scenes often cause semantic dilution and granularity mismatch, leading to weak cross-modal alignment. Consequently, the models struggle with ambiguous queries and fail to accurately ground objects. To address these challenges, we propose SAA-DGL, a framework for interpretable language-guided Drone Geo-Localization that enriches Semantic Attribute Alignment (SAA) with large language models (LLMs). It introduces two parameter-free cross-modal fusion modules: (1) the LLM-driven Cross-modal Semantic Attribute Enrichment (LCSAE), which extracts fine-grained attributes (e.g., color, shape, position) from text and embeds them into visual features as explicit semantic anchors, producing semantically enriched cross-modal representations; and (2) the Bidirectional Feature Alignment (BFA), which fuses visual and textual features via fusion relationships between visual and textual features via similarity-driven mechanisms, enabling effective integration of enriched visual and textual information. This design improves cross-modal consistency and interpretability while preserving pretrained alignment priors and enhancing training efficiency. Experiments on the GeoText-1652 benchmark show that SAA-DGL achieves state-of-the-art performance and strong robustness under complex visual and linguistic disturbances, validating its effectiveness for challenging geo-localization scenarios.
</details>
[论文pdf](./assets/Yuan 等 - Seeing with Words Interpretable Language-Guided Drone Geo-localization via LLM-Enriched Semantic At.pdf)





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

### 2026

### [1] SUN J W, ZHANG W Y, QI Z K, et al. VLA-JEPA: Enhancing vision-language-action model with latent world model[C]//Proceedings of the European Conference on Computer Vision (ECCV). Lecture Notes in Computer Science, Vol. 17064. Cham: Springer, 2026: 478-497.
VLA-JEPA：以潜在世界模型增强视觉-语言-动作模型

<details>
<summary>摘要</summary>

在互联网规模视频上预训练视觉-语言-动作（VLA）策略具有吸引力，但当前的潜在动作目标往往学到错误的东西：它们仍然锚定于像素变化，而非与动作相关的状态转移，因而容易受到外观偏差、无关运动和信息泄漏的影响。我们提出 VLA-JEPA，一种 JEPA 风格的预训练框架，通过设计规避这些陷阱。其核心思想是无泄漏状态预测：目标编码器从未来帧产生潜在表示，而学生通路只看到当前观测——未来信息仅作为监督目标使用，绝不作为输入。通过在潜在空间而非像素空间进行预测，VLA-JEPA 学习到对相机运动和无关背景变化鲁棒的动力学抽象。这形成了一个简单的两阶段配方——JEPA 预训练后接动作头微调——避免了先前潜在动作流程的多阶段复杂性。在 LIBERO、LIBERO-Plus、SimplerEnv 和真实世界操作任务上的实验表明，VLA-JEPA 在泛化性和鲁棒性上相较现有方法取得一致提升。

<img src="assets/framework-VLA-JEPA.png" alt="VLA-JEPA framework" style="width:88%;" />

框架概述：VLA-JEPA 支持在人类视频和机器人数据上进行跨域训练。其中，人类视频在潜在世界建模目标下使用对齐损失进行训练；机器人数据则使用由对齐损失和机器人动作预测损失组成的联合目标进行训练。

</details>

### [2] ZHANG W C, TERVER B, RABBAT M, et al. H-JEPA: End-to-End learning of hierarchical world models for visual planning[PP/OL]. arXiv preprint arXiv:2610.06805, 2026.
H-JEPA：面向视觉规划的层级世界模型端到端学习

<details>
<summary>摘要</summary>

利用潜在世界模型进行长时程规划，需要在不同时间尺度与抽象层级上进行推理。现有任务无关的 JEPA 世界模型在单一潜在空间、通常在单一时间尺度上进行预测与规划。我们提出 H-JEPA，一种端到端训练分层动作条件 JEPA 的方法，其中每一层都在自身学到的潜在空间中向更远的未来进行预测。规划自上而下进行：顶层优化朝向目标的进展，每一层的预测成为其下方规划器的子目标。当数据中的因素在分离的时间尺度上演化时，较高层丢弃快速、不可预测的细节，保留较慢的任务相关状态。在四个仿真导航与操作环境中，分层规划优于扁平 JEPA；在 Visual AntMaze 上，三级分层将成功率从 18% 提升至 73%，且规划器计算量更少。消融实验将增益归因于时间分解与高层目标表示两方面。借助逆动力学监督，该方法可扩展到 DROID 中的多样化真实机器人视频，分层在更低规划器计算量下提升了离线规划保真度。

<img src="assets/H-JEPA-train.png" alt="H-JEPA training across temporal scales" style="width:88%;" />

框架概述（训练）：H-JEPA 跨时间尺度训练。(a) 当 w2=1、s2=2 时，第 2 层对每隔一个的第 1 层状态点进行逐点编码，并聚合中间的动作嵌入；淡化列在第 1 层保留但在第 2 层跳过。(b) 每一层在给定前序潜在状态和动作的条件下预测下一潜在状态，SIGReg 对状态进行正则化以防止坍缩。所有层级端到端训练，上层目标的梯度通过下层编码器传播。

<img src="assets/H-JEPA-plan.png" alt="H-JEPA hierarchical planning" style="width:88%;" />

框架概述（规划）：规划沿层级自上而下运行，下层由上层预测的子目标引导。图为 L=2 的两级实例：当前观测与目标观测自底向上编码为初始状态和目标状态；第 2 层通过展开上层动力学模型优化宏动作，并将其最终预测匹配到高层目标；其预测状态成为第 1 层的子目标，第 1 层优化原始动作，并将预测通过编码器提升到第 2 层潜在空间进行比较。

</details>

### 2025

### [1] ZHANG J Z, WANG K Y, LI M H, et al. Uni-NaVid: A video-based vision-language-action model for unifying embodied navigation tasks[C]//Proceedings of Robotics: Science and Systems (RSS). Los Angeles: Robotics: Science and Systems Foundation, 2025.
Uni-NaVid：一种基于视频的视觉-语言-动作模型，用于统一具身导航任务

<details>
<summary>摘要</summary>

具身导航是智能机器人的一项基础能力，要求机器人遵循人类指令并在物理环境中自主移动。尽管已取得显著进展，大多数现有导航方法仍针对特定导航任务定制，例如指令跟随、目标搜索、问题回答、人员跟踪等。然而，对高级具身导航日益增长的需求带来了挑战：如何设计一个实用的导航智能体，使其能够自然地整合多种导航任务，并从这些任务之间的协同中受益。为此，我们提出 Uni-NaVid，一种基于视频的视觉-语言-动作（VLA）模型，用于统一不同范式的导航任务，并通过促进不同导航子任务之间的协同来提升导航性能。该 VLA 模型可以直接以自然语言指令和 RGB 视频流为输入，并以端到端方式输出低层机器人动作。为了高效处理大量 RGB 视频流，我们提出一种在线 token 合并策略，在空间和时间上整合相似的视觉信息，将推理速度提升至 5 Hz。为训练 Uni-NaVid，我们收集了跨不同导航任务的 360 万条导航数据样本。在多个导航基准上的大量实验表明，Uni-NaVid 仅使用以自我为中心的 RGB 视频作为输入，就在统一框架内达到了最先进性能。此外，真实世界实验证实了该模型的有效性和效率，显示出其强大的泛化能力。

<img src="assets/framework-Uni-NaVid.png" alt="Uni-NaVid framework" style="width:88%;" />

框架概述：Uni-NaVid 的流程。该方法仅以单视角 RGB 帧和自然语言指令作为输入。对于每一帧，使用视觉编码器提取 64 个视觉 token，然后通过在线 token 合并加速模型，同时保留紧凑的视觉信息。合并后的 token 与指令 token 一起送入大语言模型，以获得导航动作或具身问答的答案。

</details>

### 2024

### [1] ZHANG J Z, WANG K Y, LI R, et al. NaVid: Video-based VLM plans the next step for vision-and-language navigation[C]//Proceedings of Robotics: Science and Systems (RSS). Delft: Robotics: Science and Systems Foundation, 2024.
NaVid：基于视频的视觉语言模型为视觉与语言导航规划下一步

<details>
<summary>摘要</summary>

视觉与语言导航（VLN）是具身智能的一个关键研究问题，旨在使智能体能够遵循语言指令在未见环境中导航。在该领域，泛化是一个长期存在的挑战，无论是面向分布外场景，还是从仿真到现实（Sim2Real）。本文提出 NaVid，一种基于视频的大型视觉语言模型（VLM），以缓解这种泛化差距。NaVid 首次尝试展示 VLM 在无需任何地图、里程计或深度输入的情况下，达到最先进水平导航性能的能力。遵循人类指令，NaVid 仅需机器人搭载的单目 RGB 相机提供的实时视频流，即可输出下一步动作。我们的形式化方法模仿人类如何导航，并自然摆脱了里程计噪声带来的问题，以及来自地图或深度输入的 Sim2Real 差距。此外，我们基于视频的方法能够有效编码机器人的历史观测，作为用于决策和指令跟随的时空上下文。我们使用从连续环境中收集的 510k 导航样本训练 NaVid，包括动作规划样本和指令推理样本，以及 763k 大规模网络数据。大量实验表明，NaVid 在仿真环境和真实世界中均达到最先进性能，展现出优越的跨数据集迁移和 Sim2Real 迁移能力。因此，我们相信我们提出的 VLM 方法不仅为导航智能体，也为该研究领域规划了下一步。

<img src="assets/framework-NaVid.png" alt="NaVid framework" style="width:88%;" />

框架概述：NaVid 的输入由在线视频观测中的 RGB 帧与人类指令组成。对于每一帧，观测编码器结合指令提取视觉信息，得到指令查询 token 和指令无关 token；在当前步骤，历史帧与当前帧分别使用 4 个和 64 个指令无关 token。文本编码器获得语言 token。由特殊 token `[HIS]`、`[OBS]`、`[NAV]` 分隔，将观测 token 与语言 token 拼接后送入 Vicuna-7B，输出下一步动作。

</details>


## 多模态hash检索

### 2026

### [1] SUN H, HUO Y D, QIN Q B, et al. Intra-class Distribution-guided Generative Hashing with Neighbor Refinement for Cross-modal Retrieval[C]//Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR). Denver: IEEE, 2026: 2671-2681.
基于类内分布引导与近邻精化的生成式跨模态哈希检索
<details>
<summary>摘要</summary>
近年来跨模态哈希常通过合成训练样本来增强学习，但现有做法存在两点不足：基于插值的生成是确定性的且与类别无关，合成样本紧贴原样本，类内多样性有限，削弱了哈希码的判别能力；依赖生成网络的方法则引入复杂的生成模型，显著增加模型复杂度。为此，该文提出类内分布引导的生成式哈希框架 IDGH，直接从估计出的类内分布中生成合成样本：类内分布估计（IDE）模块刻画每个类别的特征分布，为自适应生成提供依据；近邻引导分布精化（NDR）模块借助相邻类别的分布信息修正估计不准的类分布；分布感知自适应生成（DAG）模块在精化后的分布指导下沿多样方向平移特征，生成信息丰富、语义多样的训练样本。该方法即插即用，可与多种目标函数结合以提升相似性学习效果，在多个基准数据集上优于现有方法。代码：https://github.com/QinLab-WFU/IDGH<br>
<img src="assets/framework-IDGH.png" alt="IDGH framework" style="width:88%;" /><br>
主要框架概述：<br>
“估计—精化—生成”三阶段数据增强式哈希框架。图像/文本编码器提取特征后，IDE 统计各类别的类内分布；NDR 利用近邻类别的分布校正估计偏差较大的类别；DAG 按精化后的分布对特征做多方向偏移，生成语义多样的合成样本，与真实样本一同送入哈希层，配合任意相似性保持损失联合训练哈希函数。
</details>

### [2] HAN S, QIN Q B, XIE K Z, et al. Polysemic Semantic Instance Network for Cross-Modal Hashing[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Singapore: AAAI Press, 2026, 40(6): 4592-4600. DOI:10.1609/aaai.v40i6.42459
面向跨模态哈希的多义语义实例网络
<details>
<summary>摘要</summary>
哈希技术凭借高效、低存储被广泛用于大规模跨模态检索，但多义词、多目标图像、语义描述缺失等语义歧义会显著降低对齐精度与检索性能。现有方法大多采用一对一映射，只保留全局平均语义，难以刻画单个样本内部固有的多义结构。该文提出深度多义语义实例哈希 DPSIH，设计多样语义实例嵌入（DSIE）模块，通过多头自注意力与残差学习融合局部与全局特征，为每个样本生成多个不同的嵌入，以捕获细粒度、多义的语义结构；进一步设计多嵌入语义相关约束，放宽严格对齐限制以提升部分对齐情形下的鲁棒性，并引入最大均值差异（MMD）正则缓解跨模态分布偏移；同时提出嵌入多样性机制，防止各嵌入塌缩为中心化或平均化表示。在四个基准数据集上显著优于现有方法。代码：https://github.com/QinLab-WFU/DPSIH<br>
<img src="assets/framework-DPSIH.png" alt="DPSIH framework" style="width:88%;" /><br>
主要框架概述：<br>
图像、文本双分支一对多嵌入架构。DSIE 将全局特征与经多头自注意力加权的局部特征通过残差相加，为每个样本输出多个实例嵌入并映射为多组哈希表示；训练时联合多嵌入语义相关约束（松弛的多对多跨模态对齐）、MMD 分布对齐正则与嵌入多样性正则，使哈希码既能表达多义语义又保持跨模态一致。
</details>

### [3] PENG L K, SU C, WU W Y, et al. Semantic-Consistent Bidirectional Contrastive Hashing for Noisy Multi-Label Cross-Modal Retrieval[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Singapore: AAAI Press, 2026, 40(29): 24811-24819. DOI:10.1609/aaai.v40i29.39667
面向噪声多标签跨模态检索的语义一致双向对比哈希
<details>
<summary>摘要</summary>
跨模态哈希将图像、文本等数据编码为紧凑二值码以实现高效检索，但现有方法高度依赖完整、准确标注的数据集，获取成本高昂。现实中的多标签数据普遍存在标签噪声，会严重降低检索性能；同时现有方法往往忽略多标签样本之间固有的“部分语义重叠”，限制了鲁棒性与泛化能力。为此，该文提出语义一致双向对比哈希 SCBCH，包含两个互补模块：跨模态语义一致分类（CSCC）利用跨模态语义一致性估计样本可靠性，削弱噪声标签的影响；双向软对比哈希（BSCH）依据多标签语义重叠程度动态构造软对比样本对，在两个模态之间对语义相近与相异的样本进行自适应对比学习。在四个常用跨模态检索基准上，噪声多标签条件下稳定优于现有方法。<br>
<img src="assets/framework-SCBCH.png" alt="SCBCH framework" style="width:88%;" /><br>
主要框架概述：<br>
图文编码器 + 哈希层 + 两个鲁棒学习模块。CSCC 对两个模态中的每个锚点样本在特征空间选取最相似的近邻，依据近邻的语义共识对全部样本自适应重加权（而非硬性过滤）；BSCH 以标签重叠度生成软正/负样本对，进行图像→文本、文本→图像的双向软对比学习，从而在噪声多标签监督下学习可靠的哈希码。
</details>

### [4] FU H, YAO Z B, TAN C C, et al. ENHash: Error Notebook-Guided Fine-Grained Learning for Unsupervised Cross-Modal Hashing[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Singapore: AAAI Press, 2026, 40(25): 21136-21144. DOI:10.1609/aaai.v40i25.39257
ENHash：错题本引导的无监督跨模态哈希细粒度学习
<details>
<summary>摘要</summary>
无监督跨模态哈希（UCMH）旨在不依赖人工标注的条件下实现跨模态数据的高效聚类与检索。作者指出现有方法一方面对样本间关系的挖掘不够充分，另一方面其知识挖掘策略与多层感知机（MLP）结构并不匹配。受人类通过总结、分析错误而能从少量数据和经验中快速学习的启发，该文提出 ENHash：经验整合——逐批处理数据并逐步构建全局聚类表示，模拟经验的积累与总结；错题本——基于全局总结识别并记录预测错误的哈希码；错误引导学习——利用从错题中提炼的知识引导哈希函数学习更细粒度的模式。作者称这是首个将认知启发机制引入细粒度无监督跨模态哈希的工作，在三个常用数据集和一个细粒度跨模态数据集上，与八种先进方法相比均取得明显提升。<br>
<img src="assets/framework-ENHash.png" alt="ENHash framework" style="width:88%;" /><br>
主要框架概述：<br>
以 MLP 哈希网络为主干的“学习—纠错—再学习”闭环。图文特征经哈希网络生成哈希码；经验整合模块按批次累积形成全局聚类表示；错题本对照全局聚类结果找出并存档预测错误的哈希码；错误引导学习模块从错题中提取细粒度知识，反向约束哈希函数的训练。
</details>

### [5] CHEN J L, PU R T, PENG D Z, et al. External Guidance Incomplete Cross-Modal Hashing[J]. IEEE Transactions on Image Processing, 2026, 35: 2596-2608. DOI:10.1109/TIP.2026.3671612
外部引导的不完整跨模态哈希
<details>
<summary>摘要</summary>
跨模态哈希（CMH）通过为异构模态学习紧凑的二值表示以桥接语义鸿沟，从而实现高效检索。现有大多数深度跨模态哈希方法均建立在多模态数据完整、且跨模态完美配对这一假设之上。然而该假设在现实中很难成立：由于数据采集过程中的不一致、不均衡或噪声，真实多模态数据集常常出现模态缺失。为处理这类不完整数据，现有的不完整跨模态哈希（ICMH）方法通常借助可用模态的内部信号重建缺失信息，但这些内部引导的补全策略对分布偏移高度敏感，在未见或分布外数据上会出现显著性能退化。受人类借助外部知识提升认知的学习机制启发，该文提出外部引导的不完整跨模态哈希（EGICH）框架以突破上述局限。具体而言，首先设计外部引导补全（CEG）模块，利用外部知识库中丰富的语义信息扩展语义边界，准确重建缺失样本的语义；随后引入外部引导一致性学习（CLEG）模块，以外部引导重建的特征为锚点，将样本表示与标签语义对齐，从而有效缓解跨模态偏差；最后提出语义感知对比哈希（SCH）模块，依据语义相似度细化特征分布，拉近语义相关样本、推开无关样本，实现正样本对之间的细粒度判别。据作者所知，这是首次将外部知识引入不完整跨模态哈希的尝试。大量实验表明，EGICH 在多种模态缺失场景下均一致且显著优于 11 种先进方法。代码：https://github.com/chenjiali27/EGICH<br>
<img src="assets/framework-EGICH.png" alt="EGICH framework" style="width:88%;" /><br>
主要框架概述：<br>
三模块串联的“外部知识引导—一致性对齐—语义感知哈希”框架。①外部引导补全（CEG）：以 WordNet 作为外部知识库，由标签语义检索相关词义并经 CLIP 编码为语义特征，结合标签中心完成缺失模态特征的重建；②外部引导一致性学习（CLEG）：以外部引导重建的表示作为锚点，将各模态样本特征拉向对应的重建特征，使表示与标签语义对齐、抑制跨模态偏差；③语义感知对比哈希（SCH）：按标签相似度为不同正样本对分配语义感知权重，调整特征空间中正样本的分布，最终输出统一哈希码。
</details>

### [6] LUO Z X, SHU Z Q. Retrieval-Guided Completion Hashing with Token–Patch Alignment for Incomplete Cross-Modal Retrieval[C]//Proceedings of the Thirty-Fifth International Joint Conference on Artificial Intelligence (IJCAI). 2026: 1478-1486.
面向不完整跨模态检索的检索引导补全哈希与 Token–Patch 对齐
<details>
<summary>摘要</summary>
跨模态哈希凭借高存储效率与快速检索能力，已被广泛应用于跨模态检索任务。然而在实际应用中，多模态数据常常面临模态缺失问题，导致语义不完整，并严重损害跨模态对齐与基于哈希的检索性能。为此，该文提出一种新的不完整跨模态检索框架——检索引导补全哈希与 Token–Patch 对齐（RGCH-TPA）。具体而言，该方法首先基于完整样本的特征构建动态记忆库，利用可用模态检索并定位不完整样本的相似区域，从而在可用模态条件下借助检索到的专家信号完成缺失数据的模态内重建。此外，引入 Token–Patch 级跨模态对齐机制，建模文本 token 与图像 patch 之间的交互，同时联合整合全局表示，进一步增强所学跨模态表示的可判别性与鲁棒性。在三个基准数据集上的大量实验表明，RGCH-TPA 在不同模态缺失比例下均一致优于其他先进的不完整跨模态哈希方法。代码：https://github.com/szq0816/RGCH-TPA<br>
<img src="assets/framework-RGCH-TPA.png" alt="RGCH-TPA framework" style="width:88%;" /><br>
主要框架概述：<br>
由特征提取、检索引导补全、Token–Patch 对齐增强、哈希学习四部分构成的框架。①多模态特征提取：以预训练 CLIP 的 ViT 与 GPT-2 分别作为图像、文本编码器，对缺失模态以零填充保持输入对齐；②RGC（检索引导补全）模块：基于完整样本特征维护动态记忆库，以可用模态特征为查询检索 Top-K 相似专家特征，经模态感知上下文路由器分配专家权重，再由 FFN 与求和完成缺失模态重建，并受补全损失约束；③TPAE 模块：在文本 token 与图像 patch 之间做细粒度语义交互，经 softmax 加权、交叉融合与 Fusion Layer 得到对齐的全局表示，并受 TPA 损失与重构损失约束；④哈希学习：融合表示经 Hash Layer 输出二值码，由相似性保持损失与哈希损失联合训练，形成“检索反馈持续精化补全”的闭环。
</details>

### [7] ZHENG C Q, LI Y F, ZHU L, et al. From Incomplete to Valuable: Partial Cross-Modal Hashing via Coarse-to-Fine Semantic Completion[J]. IEEE Transactions on Multimedia, 2026, 28: 12170-12181. DOI:10.1109/TMM.2026.3714589
从不完整到有价值：基于由粗到细语义补全的部分跨模态哈希
<details>
<summary>摘要</summary>
现有跨模态检索方法依赖各模态完整且可获取的数据来准确刻画模态间关系。然而真实世界数据集往往并不完整，即便缺失单一模态也可能破坏这些关联并显著降低检索性能。为应对该挑战，该文提出基于由粗到细语义补全的部分跨模态哈希方法（PCH-CFSC），面向具有挑战性的部分跨模态检索。具体而言，提出部分模态补全网络，先对不完整数据进行粗粒度填充，以增强数据完整性并建立基础的跨模态语义一致性；随后引入基于跨模态 Transformer 架构的近邻语义引导精化网络进一步校准数据，从而更准确地刻画多模态数据中复杂的语义关系。此外，结合关系图与对抗训练策略学习哈希函数，保证生成的哈希码在跨模态间保持高度一致并具备强判别能力。实验结果表明该方法性能强劲，验证了其在部分模态数据下的有效性与鲁棒性。代码：https://github.com/Lyf1590/PCH-CFSC<br>
<img src="assets/framework-PCH-CFSC.png" alt="PCH-CFSC framework" style="width:88%;" /><br>
主要框架概述：<br>
由粗到细补全再学习哈希的三阶段框架。①部分数据补全网络：基于模态内与模态间的近邻信息对部分模态数据做粗粒度填充，再由模态特定的 CLIP 编码器精化特征，完成“粗补全”；②近邻语义引导精化网络：以跨模态 Transformer 编码器融合多模态表示，构建聚合的多模态相似度矩阵，结合语义对比学习（S⁺/S⁻）与图像/文本分类预测对特征做“细校准”；③结构感知图哈希网络：依据标签构建关系图学习图相似性，经对抗训练与二值量化输出跨模态一致、判别性强的哈希码，最终完成查询图像到检索结果的映射。
</details>

### 2025

### [1] ZOU Q, CHENG S L, CHEN J Y. PromptHash: Affinity-Prompted Collaborative Cross-Modal Learning for Adaptive Hashing Retrieval[C]//Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR). Nashville: IEEE, 2025: 19649-19658.
PromptHash：面向自适应哈希检索的亲和提示协同跨模态学习
<details>
<summary>摘要</summary>
跨模态哈希是一种高效的数据检索与存储优化方法，但现有方法在语义保持、上下文完整性和信息冗余方面存在明显局限，制约了检索效果。该文提出 PromptHash，基于亲和提示感知的协同学习实现自适应跨模态哈希，作者称这是首个在跨模态哈希中研究亲和提示感知的工作。主要贡献包括：（1）文本亲和提示学习机制，在保持参数高效的同时保留上下文信息，缓解 CLIP 文本编码器输入长度受限导致的长文本信息丢失；（2）自适应门控选择融合（AGSF）结构，将状态空间模型（SSM）与 Transformer 结合，实现精确的跨模态特征整合并过滤冗余信息；（3）提示亲和对齐策略，通过层次化对比学习弥合模态差异。在三个多标签基准数据集上显著优于现有方法，其中在 NUS-WIDE 上图检文、文检图分别提升 18.22% 和 18.65%。代码：https://github.com/ShiShuMo/PromptHash<br>
<img src="assets/framework-PromptHash.png" alt="PromptHash framework" style="width:88%;" /><br>
主要框架概述：<br>
端到端的亲和提示协同哈希框架。以 CLIP 图像/文本编码器为骨干，为图像与文本分别设置可学习的亲和提示进行对比学习；AGSF 模块并行利用 SSM 与 Transformer，并通过门控自适应选择、融合跨模态特征；融合特征经哈希层输出哈希码，由层次化的提示亲和对比对齐损失约束跨模态一致性。
</details>

### [2] SU C, PENG L K, SUN Y, et al. Neighbor-aware Contrastive Disambiguation for Cross-Modal Hashing with Redundant Annotations[C]//Advances in Neural Information Processing Systems 38 (NeurIPS). San Diego: Neural Information Processing Systems Foundation, 2025: 120168-120190. DOI:10.52202/085713-3620
面向冗余标注跨模态哈希的近邻感知对比消歧
<details>
<summary>摘要</summary>
现有跨模态哈希大多假设可获得完全准确的监督信息，但现实中的标注往往是“冗余”的：每个样本对应一个候选标签集合，其中既包含真实标签也包含冗余的噪声标签。若将所有标注同等看待，会带来两个问题：一是没有显式处理真实标签在标签集中稀疏分布的情况，模型容易过拟合冗余噪声标注；二是冗余噪声标签会引入虚假相似关系，扭曲跨模态语义对齐，降低哈希空间质量。作者认为有效的跨模态哈希需要显式识别并利用候选标注中的真实标签子集，据此提出近邻感知对比消歧框架 NACD：近邻感知置信度重建（NACR）聚合跨模态近邻信息来细化各候选标签的置信度，区分真实标签与冗余噪声标签；类感知鲁棒对比哈希（CRCH）依据标签置信度构建正负样本对，增强对噪声监督的鲁棒性；此外引入量化损失使表示逼近二值，降低量化误差。在三个大规模多模态基准上稳定优于现有方法。代码：https://github.com/Rose-bud/NACD<br>
<img src="assets/framework-NACD.png" alt="NACD framework" style="width:88%;" /><br>
主要框架概述：<br>
“标签消歧 + 鲁棒对比哈希”双模块架构。图文编码器与哈希层输出连续哈希表示；NACR 在跨模态近邻范围内聚合标签信息，重建每个候选标签的置信度；CRCH 以置信度为依据进行类感知的正负对构造与对比学习；量化损失约束表示接近二值码。
</details>

### [3] LIU J Y, MAO X L, CHE T Y, et al. Distribution-Consistency-Guided Multi-modal Hashing[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Philadelphia: AAAI Press, 2025, 39(11): 12174-12182. DOI:10.1609/aaai.v39i11.33326
分布一致性引导的多模态哈希
<details>
<summary>摘要</summary>
多模态哈希因检索速度快、存储需求低而受到广泛关注，其中有监督方法借助标签获得更好的性能，但几乎都隐含“训练集不含噪声标签”的假设；而现实中人工标注错误十分常见，会严重损害检索性能。作者通过实验发现了一种“分布一致性模式”：标签中各类别存在与否的 1-0 分布，与哈希码相对各类别中心的相似度高低分布相一致。据此提出分布一致性引导的多模态哈希 DCGMH：首先随机初始化若干类别中心，用于计算相似度的高低分布；然后依据该模式分别筛选出噪声标签与干净标签，降低噪声标签的影响；随后对噪声标签进行纠正——高置信度的纠正结果直接保留，低置信度的样本视为无标签数据，采用无监督方式学习。在三个常用数据集上优于现有方法。代码：https://github.com/LiuJinyu1229/DCGMH<br>
<img src="assets/framework-DCGMH.png" alt="DCGMH framework" style="width:88%;" /><br>
主要框架概述：<br>
多模态（图像 + 文本）特征融合后映射到统一汉明空间得到哈希码；哈希码与随机初始化的类别中心计算相似度分布，并与标签的 1-0 分布比对，划分干净/噪声标签；干净样本进行有监督哈希学习，噪声样本进入标签重建分支，高置信度样本以纠正后的标签继续监督，低置信度样本转入无监督学习。
</details>

### [4] PU R T, SUN Y, QIN Y, et al. Robust Self-Paced Hashing for Cross-Modal Retrieval with Noisy Labels[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Philadelphia: AAAI Press, 2025, 39(19): 19969-19977. DOI:10.1609/aaai.v39i19.34199
面向噪声标签跨模态检索的鲁棒自步哈希
<details>
<summary>摘要</summary>
跨模态哈希（CMH）因存储成本低、计算效率高而广泛用于大规模跨模态检索，但多数方法默认多模态数据标注正确，而现实中不完美的标注（噪声标签）不可避免。已有少数方法引入自步学习（SPL）由易到难地训练模型，但主要用于缓解特征噪声或离群点，如何利用 SPL 抵御噪声标签对哈希模型的误导仍少有研究。该文模仿人类认知过程，提出鲁棒自步哈希 RSHNL：对比哈希学习（CHL）提升多模态一致性、缩小语义鸿沟；中心聚合学习（CAL）减小类内差异；噪声容忍自步哈希（NSH）动态估计每个样本的学习难度并据此区分噪声标签，对估计为干净的样本对再借助自步正则由易到难逐步学习哈希码。实验表明 RSHNL 明显优于现有 CMH 方法。<br>
<img src="assets/framework-RSHNL.png" alt="RSHNL framework" style="width:88%;" /><br>
主要框架概述：<br>
各模态骨干网络提取特征并输出哈希码，CHL 与 CAL 分别从跨模态一致性和类内紧致性两方面约束哈希空间；NSH 依据样本学习难度将其划分为易、难与噪声样本，噪声样本被识别并排除，干净样本按自步权重从易到难参与训练。
</details>

### [5] LI J X, JIANG L, MA Z Q, et al. Lightweight Contrastive Distilled Hashing for Online Cross-modal Retrieval[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Philadelphia: AAAI Press, 2025, 39(5): 4779-4787. DOI:10.1609/aaai.v39i5.32505
面向在线跨模态检索的轻量级对比蒸馏哈希
<details>
<summary>摘要</summary>
深度在线跨模态哈希具有存储需求低、检索效率高、跨模态自适应等优势，但仍面临三方面难题：如何提取跨模态数据中共存的语义相关性；如何在处理实时数据流时保持有竞争力的性能；如何以轻量化方式把离线训练学到的知识迁移到在线训练。为此，该文提出轻量级对比蒸馏哈希 LCDH，在知识蒸馏框架中通过相似度矩阵逼近来衔接离线与在线跨模态哈希。教师网络先用 CLIP 提取跨模态特征，融合后送入注意力模块增强表示，再经全连接层得到哈希码，用于对齐在线与离线训练中相似度矩阵的尺寸；学生网络用轻量模型提取视觉与文本特征，经全连接层生成二值码；最后通过让学生的相似度矩阵逼近教师的相似度矩阵，用从教师蒸馏出的共存语义相关性监督轻量学生网络，提升其在线哈希性能。在三个常用数据集上优于部分先进方法。<br>
<img src="assets/framework-LCDH.png" alt="LCDH framework" style="width:88%;" /><br>
主要框架概述：<br>
离线教师—在线学生的蒸馏架构。教师端：CLIP 图文编码 → 特征融合 → 注意力增强 → FC 哈希层；学生端：轻量图文编码器 → FC 二值码层；两端通过相似度矩阵逼近损失连接，将教师学到的跨模态共存语义迁移到面向流式数据的轻量学生网络。
</details>

### [6] FAN H Z, CAO Y. Vision-guided Text Mining for Unsupervised Cross-modal Hashing with Community Similarity Quantization[C]//Proceedings of the AAAI Conference on Artificial Intelligence. Philadelphia: AAAI Press, 2025, 39(3): 2843-2851. DOI:10.1609/aaai.v39i3.32290
基于视觉引导文本挖掘与社区相似度量化的无监督跨模态哈希
<details>
<summary>摘要</summary>
无监督跨模态哈希无需标签即可挖掘数据中的潜在关系并生成紧凑哈希码，检索效率高。但文本模态的表示能力弱于图像模态，难以为联合相似度矩阵的构建提供有力指导；同时多数无监督方法基于成对相似度训练，导致哈希空间中的数据分布不够聚集。该文提出 VTM-UCH：先基于 CLIP 找到每个单词与视觉内容（整幅图像或目标）的一一对应，并根据对应视觉内容的聚类结果计算文本相似度；再定义细粒度的目标级图像相似度，结合文本与图像相似度设计联合相似度矩阵；随后构建无向图，以计算得到的社区作为伪中心，调整成对相似度以改善哈希码分布。在两个常用数据集上精度优于现有方法。代码：https://github.com/louisfanhz/VTMUCH<br>
<img src="assets/framework-VTM-UCH.png" alt="VTM-UCH framework" style="width:88%;" /><br>
主要框架概述：<br>
“视觉引导文本相似度 + 社区量化”的无监督框架。CLIP 建立词—视觉对应并通过视觉聚类得到文本相似度；与目标级图像相似度融合为联合相似度矩阵；在相似度图上进行社区发现，以社区作为伪中心修正成对相似度，再以修正后的相似度监督图像、文本哈希网络训练。
</details>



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

