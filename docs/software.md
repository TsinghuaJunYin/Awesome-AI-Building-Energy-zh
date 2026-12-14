# 代码、模型与数据

## Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling

[Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · [Code](https://github.com/City-Syntax/hypercube)

Hypercube把GIS建筑轮廓、高度和用途转换为立面分段，以几何、用途及环境参数自适应聚类，与物理模拟结合，降低城市建筑逐一求解的成本。

## DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery

[Paper](https://arxiv.org/abs/2611.17878) · [PDF](https://arxiv.org/pdf/2611.17878) · [Project](https://huggingface.co/skl24/DySENSE) · [Code](https://github.com/kailaisun/DySENSE) · [Dataset](https://huggingface.co/datasets/skl24/MUSE2)

用独立Energy VAE与U-ViT联合去噪影像/能耗，固定影像潜变量并改变月度/气候提示生成动态类别图，扩展年度SENSE路线。

## AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States

[Paper](https://doi.org/10.1016/j.scs.2026.107700) · [Dataset](https://doi.org/10.15485/2283980)

AutoBEM结合GIS几何、原型假设、OpenStudio/EnergyPlus及HPC生成全国建筑分辨率模型，论文报告122.9M栋/97.8%存量，并支持151项节能措施及TMY/fTMY情景评估。

## A graph-based Seq2Seq framework for causal discovery and out-of-distribution forecasting in building energy systems

[Paper](https://doi.org/10.1016/j.apenergy.2026.127998) · [Dataset](https://ibpsa.github.io/project1-boptest/)

PCMCI从多变量时序发现时滞图，以GAT编码并接Seq2Seq生成模型，研究工况分布变化下的建筑能源系统预测与反事实分析。

## SENSE: Satellite-based ENergy Synthesis for Sustainable Environment

[Paper](https://doi.org/10.1145/3770855.3819041) · [PDF](https://arxiv.org/pdf/2605.18101) · [Project](https://huggingface.co/skl24/SENSE) · [Code](https://github.com/kailaisun/GenAI4Urban-Energy) · [Dataset](https://huggingface.co/datasets/skl24/MUSE)

以道路/密度条件扩散生成卫星图，利用潜特征解码高度和年度能耗类别；MUSE四城对齐数据支持少标签合成增强。

## RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting

[Paper](https://neurips.cc/virtual/2026/poster/139420) · [PDF](https://arxiv.org/pdf/2606.02852) · [Code](https://github.com/jdhruva03/RESCAST-100K) · [Dataset](https://github.com/jdhruva03/RESCAST-100K)

用约10万美国住宅的15分钟模拟序列与五个真实数据源，比较总负荷、HVAC负荷、室温的领域迁移及缺失协变量问题。

## The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability

[Paper](https://neurips.cc/virtual/2026/poster/139484) · [PDF](https://arxiv.org/pdf/2410.03756) · [Project](https://smart-buildings-control-suite.github.io/) · [Code](https://github.com/google/sbsim) · [Dataset](https://www.tensorflow.org/datasets/catalog/smart_buildings)

将11栋商业建筑六年的运行数据、轻量模拟器与模块化物理引导神经模型组成可交互HVAC基准。

## Utilizing domain knowledge: Robust machine learning for building energy performance prediction with small, inconsistent datasets

[Paper](https://doi.org/10.1016/j.knosys.2024.111774) · [PDF](https://arxiv.org/pdf/2302.10784) · [Code](https://github.com/chenxiachan/Component_based_Machine_Learning) · [Dataset](https://data.mendeley.com/datasets/fctghwx3r9/2)

把建筑构件和热区语义嵌入组合式模型组织，在稀疏/不一致输入下复用子模型；作者以盒状训练和多类形状测试比较整楼模型。

## BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting

[Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://arxiv.org/pdf/2307.00142) · [Project](https://natlabrockies.github.io/BuildingsBench/) · [Code](https://github.com/NatLabRockies/BuildingsBench) · [Dataset](https://data.openei.org/submissions/5859)

以90万模拟建筑进行预训练，并用7个开放数据源、超过1900栋真实建筑评价零样本负荷预测和微调迁移。

## Physically Consistent Neural Networks for building thermal modeling: Theory and analysis

[Paper](https://doi.org/10.1016/j.apenergy.2022.119806) · [PDF](https://arxiv.org/pdf/2112.03212) · [Code](https://github.com/Cemempamoi/pcnn)

物理线性模块与神经网络并行，针对控制输入及外部/邻区温度的响应方向给出物理一致性证明。

## Physics informed neural networks for control oriented thermal modeling of buildings

[Paper](https://doi.org/10.1016/j.apenergy.2022.118852) · [PDF](https://arxiv.org/pdf/2111.12066) · [Code](https://github.com/GargyaGokhale/PhysNet_Thermal_Models) · [Dataset](https://github.com/GargyaGokhale/PhysNet_Thermal_Models)

将RC热模型先验引入神经架构，研究模拟和实测数据下的多步预测与样本效率。

## The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition

[Paper](https://doi.org/10.1038/s41597-020-00712-x) · [PDF](https://arxiv.org/pdf/2006.02273) · [Code](https://github.com/buds-lab/building-data-genome-project-2) · [Dataset](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data)

提供1636栋非住宅、3053个表计的2016–2017逐时实测数据，并配建筑元数据、天气和清洗说明。

## A pattern-based automated approach to building energy model calibration

[Paper](https://doi.org/10.1016/j.apenergy.2015.12.026) · [Project](https://eta-publications.lbl.gov/sites/default/files/tianzhen_hong_-_a_pattern-based_automated_approach_to_building_energy_model_calibration.pdf)

识别模拟与实测月能耗的通用/季节偏差，按规则选择和调整参数，将建模经验纳入自动校准流程。

## Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools

[Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · [Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)

以Ecotect模拟样本，用8个形体/窗/朝向特征预测供热和制冷负荷，比较线性回归与随机森林，形成常用小型代理基准。

## EnergyPlus: creating a new-generation building energy simulation program

[Paper](https://doi.org/10.1016/s0378-7788(00)00114-6) · [Code](https://github.com/NatLabRockies/EnergyPlus)

以热质平衡热区模拟和模块化系统建立EnergyPlus，为学习模型提供物理计算和数据标签基础。

## Modelica Buildings library

[Paper](https://doi.org/10.1080/19401493.2013.765506) · [Code](https://github.com/lbl-srg/modelica-buildings)

提供基于方程的开源Modelica组件库，连接HVAC、多热区传热、气流、协同仿真和实时交换。

## Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings

[Paper](https://doi.org/10.1080/19401493.2021.1986574) · [Code](https://github.com/ibpsa/project1-boptest)

以标准模型、边界条件、控制API和KPI组织建筑控制策略的可比较测试。

## RCBldGH: Integrating enhanced RC thermal networks to parametric modeling and design for rapid building energy simulation and optimization

[Paper](https://doi.org/10.1016/j.eswa.2026.131969) · [Project](https://github.com/andersonspy/RCBldRH)

将7R1C热网络、逐时太阳辐射和遮挡计算接入Grasshopper几何、热区参数映射及形体优化。

## Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data

[Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · [Code](https://github.com/bet-lab/PPTL) · [Dataset](https://github.com/EECi/Cambridge-Estates-Building-Energy-Archive)

用对比时序表征学习源目标相似性，以相近源楼预训练TiDE，再用有限目标楼数据微调。

## Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy

[Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · [Code](https://github.com/Florent-H/predict-element-instead-of-sequence)

将近8小时天气、设计参数和时程小片段用于单小时预测，比较单天气及112天气训练、30未见天气测试。

## CUBE: An open-source calculator for urban building energy enabling city-scale modeling and batch simulation

[Paper](https://doi.org/10.1016/j.enbuild.2026.117969) · [Code](https://zenodo.org/records/20426697)

六项集成工具连接数据融合、几何简化与拓扑修复、物理模型生成、并行模拟和空间可视化。

## Combining physics-based and data-driven modeling for building energy systems

[Paper](https://doi.org/10.1016/j.apenergy.2025.125853) · [Code](https://github.com/Leo-VK/hybrid_bem)

比较残差、辅助输入、物理代理和代理微调等混合方式，在不同信息与少数据情景下检查差异。

## Preventing parasitic learning in online identification of building RC thermal models: A stochastic-volatility Rao–Blackwellized particle filter

[Paper](https://doi.org/10.1016/j.enbuild.2026.117997) · [Code](https://github.com/mramadane/Research_code)

在Rao–Blackwellized粒子滤波中以随机波动状态调节过程协方差，抑制未测热增益被吸收到RC参数中的寄生学习。

## Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts

[Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · [PDF](https://arxiv.org/pdf/2508.21615) · [Code](https://github.com/fabianraisch/Adapting_to_Change)

对照持续学习、反复迁移与从头训练，提出Seasonal Memory Learning，把新数据与上一年相同季节数据共同用于更新。

## DemAEndGAN: Cross-modal hourly building energy demand prediction with autoencoders and generative adversarial networks

[Paper](https://doi.org/10.1016/j.enbuild.2026.117334) · [Code](https://github.com/bnutr/demAEndGAN)

几何VAE与条件GAN把含城市语境的轴测图像映射为逐时随机需求，并支持视觉属性潜空间探索。

## DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit

[Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · [Project](https://delftaubem.com/)

以查找表把楼龄、用途和能效标签映射为物理参数，串联登记数据、几何、IDF生产、模拟及情景分析。

## Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis

[Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · [Code](https://github.com/Vera-Piazzini/BEPVisTool)

BEPVis自动读取模拟输出并组织热平衡、能耗与舒适图表，以控制案例和专家比较评价分析支持。

## A dynamic time warping-enhanced transfer learning framework for cooling load prediction in data-scarce buildings: a multi-building case study

[Paper](https://doi.org/10.1016/j.enbuild.2026.117148) · [Code](https://github.com/liujiakai-111/transfer-learning-building-energy)

以增强多维DTW刻画运行相似性，筛选可迁移源楼，并比较LSTM/LightGBM的微调与对照。


## BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control

[Paper](https://doi.org/10.1145/3765611.3815432) · [PDF](https://arxiv.org/pdf/2605.29849) · [Code](https://github.com/felixmkoch/buildyn)

作者MIT仓库包含buildyn包、notebooks与tests，FMU和BuilDyn类分别组织模型仿真与采样；可围绕相同建筑、时长和激励配置构建比较数据。
