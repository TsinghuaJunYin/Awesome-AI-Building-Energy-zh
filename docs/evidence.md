# 方法、设置与研究比较

把原文方法与研究设置同具体后续比较配对。比较列描述可开展的实验设计。

## Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling

[Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · 发表／会期: 2026-12

Hypercube把GIS建筑轮廓、高度和用途转换为立面分段，以几何、用途及环境参数自适应聚类，与物理模拟结合，降低城市建筑逐一求解的成本。

**研究设置：** 两种城市肌理的验证不等于任意气候和建筑存量适用；28倍为论文指定方法比较，不能当所有城市端到端通用加速。

**比较设计：** 同时统计预处理、聚类、代表模拟及全流程耗时，配对城市总量与逐楼误差分位数。

## DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery

[Paper](https://arxiv.org/abs/2611.17878) · 首稿: 2026-11-13

用独立Energy VAE与U-ViT联合去噪影像/能耗，固定影像潜变量并改变月度/气候提示生成动态类别图，扩展年度SENSE路线。

**研究设置：** 月度100m能耗标签分十类含背景；按瓦片留出不等未见年/城预测，月峰不等小时峰或实测需求响应。分布/趋势相似不保证逐栋或干预正确。

**比较设计：** 在瓦片留出之外增加整年、整城留出，类别分箱仅用训练数据拟合。

## From optimization to generation: A machine learning and morphology-constrained GAN framework for improving energy and thermal performance in residential clusters

[Paper](https://doi.org/10.1016/j.scs.2026.108004) · 首次上线: 2026-10-11 · 发表／会期: 2026-11

以5466个住宅楼群模型训练性能代理并用SHAP分析，连接NSGA-II与形态约束MCGAN，把优化形态参数转换为空间方案，再对武汉候选做重新模拟与TOPSIS评价。

**研究设置：** 楼群形态生成不是室内功能平面；代理R²不替代生成几何重新模拟，等权TOPSIS改善不表示所有目标均改善或偏好稳健。

**比较设计：** 对生成几何独立复算，在同搜索预算下改变目标权重。

## AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States

[Paper](https://doi.org/10.1016/j.scs.2026.107700) · 发表／会期: 2026-10-01

AutoBEM结合GIS几何、原型假设、OpenStudio/EnergyPlus及HPC生成全国建筑分辨率模型，论文报告122.9M栋/97.8%存量，并支持151项节能措施及TMY/fTMY情景评估。

**研究设置：** 模型覆盖率不是逐栋实测验证率；原型假设与未来天气情景不等于运营数字孪生，Phoenix部分楼型的模拟回收期不作普遍投资收益。

**比较设计：** 按楼型区分生成覆盖、可运行模型、实测验证及情景结果。

## Automated urban energy assessment: From thermal flyover to AI-driven retrofit prioritization for sustainable cities

[Paper](https://doi.org/10.1016/j.scs.2026.107589) · 发表／会期: 2026-09-15

以Thermal-SAM提取中波红外航测建筑块及环带/环境特征，区分无泄漏EPC协变量的EUI回归与热影像对异常记录的筛查。

**研究设置：** 筛除EUI>1000记录后主回归样本1190；热特征异常信号在筛除后消失，不证明单次热航测可直接准确预测全年真实表计能耗。

**比较设计：** 以可得表计参照比较无泄漏协变量、热特征及异常尾部分诊。

## SENSE: Satellite-based ENergy Synthesis for Sustainable Environment

[Paper](https://doi.org/10.1145/3770855.3819041) · 首稿: 2026-05-18 · 首次上线: 2026-08-08 · 发表／会期: 2026-08-08

以道路/密度条件扩散生成卫星图，利用潜特征解码高度和年度能耗类别；MUSE四城对齐数据支持少标签合成增强。

**研究设置：** 能耗为背景加低/中/高四类，NMBE/CVRMSE按2km瓦片年度总量评价；并非逐栋逐时物理仿真，四城采样不等留城外推。

**比较设计：** 分开全数据生成与20%真实数据增强协议，并增加独立城市测试。

## A cross-building few-shot energy load forecasting framework via transferable temporal learning and residual correction

[Paper](https://doi.org/10.1016/j.enbuild.2026.117530) · 发表／会期: 2026-07-15

CFTR结合物理/运行特征、逆RMSE加权树模型及小时—季节残差校正，采用逐楼留出的五楼校园评测，分离可迁移时序规律与目标楼系统偏差。

**研究设置：** 目标楼3%–10%连续前缀用于校准，非零样本；同校园五楼不证明跨气候/机构泛化，“物理信息特征”不等于PDE损失或物理响应保证。

**比较设计：** 先对齐目标前缀时长与季节覆盖，再比较残差修正及源楼选择。

## Robust multi-horizon building energy forecasting under anomalous and missing BEMS data via a lightweight and interpretable patch-based predictor

[Paper](https://doi.org/10.1016/j.jobe.2026.117046) · 发表／会期: 2026-07-15

BEPP以Isolation Forest预处理与确定性缓解分离数据鲁棒性，用通道独立patch表示、深度可分离卷积及双头结构学习长期趋势和短期波动。

**研究设置：** 训练15栋、另一站点测试5栋，异常和缺失为受控注入；MAE/RMSE应连同缩放方式与单位解释，特征归因与因果验证分别评价。

**比较设计：** 在同异常注入、缩放及楼与时间划分下交叉比较预处理与预测器。

## RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting

[Paper](https://neurips.cc/virtual/2026/poster/139420) · 首稿: 2026-06-01

用约10万美国住宅的15分钟模拟序列与五个真实数据源，比较总负荷、HVAC负荷、室温的领域迁移及缺失协变量问题。

**研究设置：** 模拟住宅不等于真实居民逐户监测；人员行为与设备随机性、实测协变量缺失造成sim-to-real差距；当前基准不等于下游控制已验证。

**比较设计：** 固定住宅划分与目标标签预算，交叉域迁移和协变量缺失。

## Cross-building energy consumption forecasting with deep transfer learning

[Paper](https://doi.org/10.1016/j.jobe.2025.114695) · 发表／会期: 2026-01-01

CNN–Transformer提取共享时空特征，系统改变源/目标数据量并比较五种迁移策略；所测条件下冻结Transformer、微调CNN及全连接层取得较好迁移结果。

**研究设置：** 使用目标楼标签进行适应，非零样本；12月源数据/2月目标数据及最高0.670迁移改善率是案例口径，不能当通用最优预算或67%节能。

**比较设计：** 对齐目标标签、季节、可训练参数及早停来源，比较适应策略。

## The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability

[Paper](https://neurips.cc/virtual/2026/poster/139484) · 首稿: 2024-10-02

将11栋商业建筑六年的运行数据、轻量模拟器与模块化物理引导神经模型组成可交互HVAC基准。

**研究设置：** 数据驱动/校准模拟器中的策略改善不等于实楼部署节能；热舒适、能耗和碳排权重及跨建筑协议应分别核对。

**比较设计：** 留出控制动作范围及季节，将闭环约束与回放拟合分别评价。

## BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting

[Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · 首稿: 2023-06-30

以90万模拟建筑进行预训练，并用7个开放数据源、超过1900栋真实建筑评价零样本负荷预测和微调迁移。

**研究设置：** 模拟训练集与真实评测集不同；住宅行为的随机性扩大sim-to-real差距，不能将商业楼泛化收益直接用于住宅或热区温度。

**比较设计：** 固定模拟样本量并改变行为多样性，按完整实测建筑重采样。

## The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition

[Paper](https://doi.org/10.1038/s41597-020-00712-x) · 首稿: 2020-06-03 · 首次上线: 2020-10-27 · 发表／会期: 2020-10-27

提供1636栋非住宅、3053个表计的2016–2017逐时实测数据，并配建筑元数据、天气和清洗说明。

**研究设置：** 表计数不等于建筑数；GEPIII竞赛子集为1449栋/2380表计，与完整BDG2范围不同；整楼表计不足以独立识别全部热区物理参数。

**比较设计：** 先核对表计层级、单位、时区与建筑身份，再进行训练测试划分。

## Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools

[Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · 首次上线: 2012-03-09 · 发表／会期: 2012-06

以Ecotect模拟样本，用8个形体/窗/朝向特征预测供热和制冷负荷，比较线性回归与随机森林，形成常用小型代理基准。

**研究设置：** 768样本由12种基础形体及参数组合生成，非768栋实测楼；随机行划分不自动证明新形体/气候迁移，HL/CL不能改称真实全年账单。

**比较设计：** 在同预处理与模拟条件下比较随机组合划分及基础形体留出。

## Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings

[Paper](https://doi.org/10.1080/19401493.2021.1986574) · 发表／会期: 2021

以标准模型、边界条件、控制API和KPI组织建筑控制策略的可比较测试。

**研究设置：** 基准环境是模拟建筑；实楼部署的传感误差、执行器限制和占用变化需在相应条件下验证。

**比较设计：** 固定模拟器版本、天气、占用及动作约束后比较控制模型。

## Enrichment of building energy models using error domain constrained generative machine learning

[Paper](https://doi.org/10.1016/j.aei.2025.104018) · 发表／会期: 2026-01

用历史能耗约束生成参数集合，并加入系统模型误差域，与模型反演和无误差域生成方法对照。

**研究设置：** 生成分布更集中时仍可能偏离实测；保守误差域与点估计精度需共同评价。

**比较设计：** 把参数集中度与独立预测精度、误差域敏感性配对比较。

## Partially stochastic deep learning with uncertainty quantification for building thermal modeling

[Paper](https://doi.org/10.1016/j.buildenv.2025.114118) · 发表／会期: 2026-02-01

LSTM与贝叶斯神经网络结合，在100栋实楼数据上比较温度预测及不确定性，支持模型适用性评估。

**研究设置：** 100栋实楼数据用于温度及不确定性建模；预测误差、区间质量、闭环控制与能耗分别评价。

**比较设计：** 固定校准预算，比较区间宽度、经验覆盖、跨度与整楼留出。

## Systematic review and empirical assessment of submodels of physical processes in low-order gray box energy models of commercial buildings

[Paper](https://doi.org/10.1016/j.buildenv.2026.115174) · 发表／会期: 2026-11-01

梳理低阶灰箱子过程，并用66栋建筑比较占用、内部得热、通风渗透、对流和潜热建模的影响及交互。

**研究设置：** 实证为同一校园2022年4至10月冷水数据；该情景下某子模型不显著不代表所有建筑和采暖工况都可省略。

**比较设计：** 交叉子过程及其相互作用，再增加采暖季或外部校园测试。

## Physics-informed RC–MLP modelling for building thermal prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.118134) · 发表／会期: 2026-11-01

先按精度和参数合理性选择4R3C，再固定RC参数以分跨度MLP校正有结构的残差，测试季节变化和少数据条件。

**研究设置：** 只改善点误差不足以选择RC结构；残差校准期不匹配时可能退化，推理计时不含MPC优化。

**比较设计：** 固定RC参数，分别改变残差校准季节与预测跨度。

## High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction

[Paper](https://doi.org/10.1016/j.enbuild.2026.117251) · 发表／会期: 2026-05-15

联合编码168小时天气序列与设计变量，比较TCN、Transformer等天气表征以及单/双地点训练的跨气候泛化。

**研究设置：** 周级能耗标签与逐小时负荷预测不同；新地点迁移应保留建筑设计和未见天气的划分条件。

**比较设计：** 在同天气可见性及周级输出定义下，交叉地点和设计留出。

## Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data

[Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · 发表／会期: 2026-06

用对比时序表征学习源目标相似性，以相近源楼预训练TiDE，再用有限目标楼数据微调。

**研究设置：** 目标楼仍提供两个月数据；匿名集中训练与原始数据留在客户端的联邦训练具有不同的数据流和隐私条件。

**比较设计：** 对齐匿名数据及标签访问，分开源选择与微调的贡献。

## A scalable, automatic, and evolutionary algorithm for calibrating urban building energy models

[Paper](https://doi.org/10.1016/j.scs.2026.107428) · 发表／会期: 2026-07

以CMA-ES/HDE在CitySim中校准单楼及聚合建筑组，再用逐楼参数范围引导组合尺度的校准。

**研究设置：** CVRMSE低于25%的阈值下，逐楼校准成功率为43%；聚合拟合和单楼可信度需分别报告。

**比较设计：** 将逐楼成功率和误差分布同聚合拟合、参数合理性一起报告。

## NeuralBES: A Differentiable, Control-Aware Emulator for Scalable Building Energy Modeling

[Paper](https://neurips.cc/virtual/2026/poster/154743) · 发表／会期: 2026

由建筑元数据的共享编码器预测受物理范围约束的RC参数，以并行扫描和预测—校正机制进行可微的全年热过程模拟。

**研究设置：** ResStock与三个气候区的会议研究，分别评价点误差、HVAC占空比和物理响应；采用正式NeurIPS版本。

**比较设计：** 固定训练与控制输入，分别改变元数据、物理边界及扫描实现。

## AI-enabled building energy model generation and domain randomization for control policy learning

[Paper](https://doi.org/10.1016/j.buildenv.2025.113815) · 发表／会期: 2026-01-01

由有限建筑信息构造Model Universe概率模型集合，采样不同环境训练控制策略，以对照单一确定模型。

**研究设置：** 两案例中的模型覆盖和奖励稳健性与普遍实楼节能不同；17%描述RL奖励95%置信区间长度的变化。

**比较设计：** 固定策略交互预算，以留出模型集合比较确定模型与领域随机化。

## Integrating physics-based and data-driven approaches for probabilistic building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2025.116838) · 首稿: 2025-07-23 · 发表／会期: 2026-02-15

在相同实楼案例比较五类物理—数据混合方式，并用Conformalized Quantile Regression校准分位数与区间。

**研究设置：** 实验来自同一居住单元的五个房间；跨楼与季节变化的区间覆盖、校准预算和交换性假设需分别评价。

**比较设计：** 对齐共形校准量，分别评价房间、季节及整楼迁移。

## Calibration of urban building energy model using smart meter data for district peak load prediction

[Paper](https://doi.org/10.1016/j.apenergy.2025.127348) · 发表／会期: 2026-03-15

整合输入信息并以逐小时AMI模式校准CityBES，使用另一年数据验证夏季峰值与需求灵活性分析。

**研究设置：** 区域峰值、逐楼误差、验证年份和夏冬工况分别组织；用另一年逐时AMI评价独立峰值表现。

**比较设计：** 在另一年留出及极端天气分层中，同时保留区域和逐楼指标。

## Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy

[Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · 发表／会期: 2026-06-15

将近8小时天气、设计参数和时程小片段用于单小时预测，比较单天气及112天气训练、30未见天气测试。

**研究设置：** 模拟代理与在线实测预测不同；最大误差集中在温控设定切换时段，未见天气不等于跨建筑原型验证。

**比较设计：** 在同未见天气与原型划分下，单列温控切换及峰值时刻。

## A scalable probabilistic meta-model framework for accelerating Monte Carlo-based thermal performance analysis of small-to-medium-sized commercial buildings in six European regions under climate uncertainty

[Paper](https://doi.org/10.1016/j.jobe.2026.115881) · 发表／会期: 2026-04

结合拉丁超立方、贝叶斯优化和树集成，以700个MC基准样本支持大规模代理抽样及分位数收敛分析。

**研究设置：** 60余万代理样本不等于独立高保真模拟；抽样收敛、代理偏差和尾部分位数误差需分别评价。

**比较设计：** 分别统计高保真调用、代理抽样、尾部误差及抽样收敛。

## A data informativeness evaluation method for grey-box modeling of building thermal dynamics

[Paper](https://doi.org/10.1016/j.enbuild.2026.117103) · 发表／会期: 2026-04

以运行模式相似性与数据变化范围评价训练信息量，用加权欧氏距离比较训练与预测输入的分布。

**研究设置：** 预测时段的输入可用而目标未知；评价的是相对预测工况的信息量，样本选择须符合部署时的输入可得性。

**比较设计：** 固定训练时长，依据部署可见输入改变激励及运行模式覆盖。

## Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts

[Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · 首稿: 2025-08-29 · 发表／会期: 2026-03-01

对照持续学习、反复迁移与从头训练，提出Seasonal Memory Learning，把新数据与上一年相同季节数据共同用于更新。

**研究设置：** 5–7年数据由仿真生成；季节记忆需要跨年历史，已知改造事件和自动检测漂移也有不同信息预算。

**比较设计：** 交叉已知与检测变点、记忆选择，并统计更新和存储成本。

## A BIM-based adaptive surrogate framework for efficient uncertainty quantification in building energy simulation

[Paper](https://doi.org/10.1016/j.enbuild.2026.118098) · 发表／会期: 2026-11-01

把BIM到BEM转换与自适应稀疏多项式混沌展开结合，分阶段加入围护、运行行为和窗墙比等不确定变量。

**研究设置：** 敏感性排序取决于气候、原型和输入分布；模拟留出精度与实测不确定性校准分别评价。

**比较设计：** 逐气候、原型及输入分布重算敏感性，并用留出物理模拟测试。

## Automated urban archetypes: Integrating urban morphology and topology for scalable urban building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2026.117504) · 发表／会期: 2026-07-01

以建筑节点、几何/类型元数据和空间关系图学习城市原型，将4170街区归为4组以减少模拟调用。

**研究设置：** 2.77%是相对全分辨率模拟的城市能耗误差，街区R²为0.622；总量和空间结构保持不等于逐栋实测准确。

**比较设计：** 以全分辨率模拟及可得实测，分别比较总量、街区结构与逐楼排序。

## Implications of geometry simplification in dynamic building energy modeling: Comparative analysis of detailed and simplified geometries

[Paper](https://doi.org/10.1016/j.enbuild.2026.117839) · 发表／会期: 2026-10-01

比较详细几何与简化几何的动态模拟，分别定位热区负荷和整楼能耗的偏差。

**研究设置：** 三案例的整楼CVRMSE≤6.5%不能当作所有几何的通用误差界；局部负荷、设备容量和舒适需另行检查。

**比较设计：** 固定系统，按局部负荷、设备峰值及整楼能耗分配几何细节。

## Impact of stochastic modelling of windows operation on residential building energy simulation and rating

[Paper](https://doi.org/10.1016/j.enbuild.2026.117009) · 发表／会期: 2026-03-15

将七类数据驱动随机开窗模型接入住宅评级仿真，比较本地与跨气候训练及软件默认规则。

**研究设置：** 评级变化相对默认行为假设，不能解释为实施控制后的实测节能；跨气候行为泛化需独立评估。

**比较设计：** 固定住宅物理模型及默认规则，交叉本地与跨气候行为模型。

## Synthetic data generation and energy consumption prediction in district building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2025.116716) · 发表／会期: 2026-01-15

用月度计量校准动态区域模型，再以生成的逐时序列、建筑属性和当地天气训练统计预测模型。

**研究设置：** 月度实测验证与逐时合成目标拟合是两层证据；逐时1.5% CVRMSE不能当作独立逐时表计验证。

**比较设计：** 以独立逐时表计区分月度一致、合成时程及预测器拟合。

## Intra-hour interval forecasting combined with concept drift adaptation for electric energy demand at residential level

[Paper](https://doi.org/10.1016/j.knosys.2026.116956) · 发表／会期: 2026-10-25

将Hoeffding树、ADWIN与共形区间结合，对5至50户聚合住宅负荷进行独立多跨度预测。

**研究设置：** 目标是低压节点聚合需求；检测漂移没有物理事件真值，不能据此认定单楼改造、故障或占用变化。

**比较设计：** 交叉聚合户数与跨度，在可得事件日志上单独评价漂移检测。

## Balancing effects of uncertain parameters on the accuracy and stability of urban building energy modeling

[Paper](https://doi.org/10.1016/j.buildenv.2025.113886) · 发表／会期: 2026-01

由EPC、人口调查和位置服务构造围护、HVAC效率、占用及照明的概率输入，比较联合不确定性对城市和逐楼误差的影响。

**研究设置：** 聚合正负误差抵消及批次收敛不代表逐楼准确；输入分布与测量来源需保留。

**比较设计：** 保留输入分布与依赖结构，量化正负抵消及逐楼排序。

## DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit

[Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · 首次上线: 2026-10-05 · 发表／会期: 2026-12-15

以查找表把楼龄、用途和能效标签映射为物理参数，串联登记数据、几何、IDF生产、模拟及情景分析。

**研究设置：** 原型与63邮编约3000栋的聚合验证不是逐栋标定；跨国复用仍需规范、数据和天气适配。

**比较设计：** 留出地区与年份，分开登记映射、原型假设与计量聚合。

## Transfer learning techniques on temporal fusion transformers for short-term building load forecasting under limited data conditions

[Paper](https://doi.org/10.1016/j.enbuild.2025.116935) · 发表／会期: 2026-03-01

比较全量与分层微调，分别调整TFT变量选择、循环及注意力模块，分析源目标相似性和少数据适应。

**研究设置：** 目标域含标签；不同层的可训练参数与数据量应对齐，整体平均收益不消除个别基线的负迁移。

**比较设计：** 在同目标标签、季节及可训练参数量下比较模块更新，并报告负迁移。

## Enhancing short-term building energy consumption prediction through multi-source transfer learning with similarity measurement and sub-metering

[Paper](https://doi.org/10.1016/j.jobe.2025.115133) · 发表／会期: 2026-02

组合相似性度量、两阶段源域筛选、多源迁移和分项负荷，区分新建楼少历史与旧楼分表缺失情景。

**研究设置：** 分项计量是额外信息与部署成本；应在同类输入预算下比较源选择、迁移和分表贡献。

**比较设计：** 固定目标标签预算，交叉源选择与分表可得性。

## Uncertainty-aware explainable multi-horizon building load forecasting with reservoir computing

[Paper](https://doi.org/10.1016/j.enbuild.2026.118389) · 发表／会期: 2026-12-15

将储备池计算、Monte Carlo dropout和OOD检测结合，在多跨度预测中给出区间及局部解释。

**研究设置：** 区间宽度、经验覆盖、分布外检测与局部解释分别评价；首次上线和2026-12-15卷期日期保留各自字段。

**比较设计：** 评价分布外变化后的实际覆盖，将局部解释与干预测试分别组织。

## Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis

[Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · 发表／会期: 2026-08

BEPVis自动读取模拟输出并组织热平衡、能耗与舒适图表，以控制案例和专家比较评价分析支持。

**研究设置：** 这是后处理与可视化工具；10名专家的可用性结果不能作为预测精度或实际节能证据。

**比较设计：** 在同模型输出上比较专家决策，并独立核对计算和图表正确性。

## Toward high-fidelity nearly-zero energy building models: a multi-stage calibration framework using optimization algorithm and sub-hourly field data

[Paper](https://doi.org/10.1016/j.enbuild.2025.116717) · 发表／会期: 2026-01

按室内状态、热负荷、能耗的物理链逐步校准，利用多物理协同模拟和高时间分辨观测减小参数补偿。

**研究设置：** 不同物理层的观测与验证预算应保留；高分辨率拟合不能单独证明参数唯一或跨季节外推。

**比较设计：** 在同测量及优化预算下，比较逐阶段校准与仅总表拟合。

## High-resolution spatiotemporal urban building energy modeling for sustainable cities: An LCZ-scale clustering-based archetype bottom-up approach

[Paper](https://doi.org/10.1016/j.buildenv.2026.114716) · 发表／会期: 2026-07-15

在每个LCZ尺度街区重复聚类，扩展原型多样性，结合UWG本地气候和邻楼遮挡，并以面积加权聚合。

**研究设置：** 局地气候分区、原型数和遮挡都改变结果，需分别消融；高空间分辨率不自动代表逐楼准确。

**比较设计：** 分别改变LCZ分组、原型数、遮挡与UWG边界。

## A physics-guided multi-task framework for joint forecasting of heating load and return temperatures at building-side district heating substations

[Paper](https://doi.org/10.1016/j.buildenv.2026.115090) · 首次上线: 2026-08-05 · 发表／会期: 2026-10

构造对数平均温差与换热有效度，以物理感知通道注意力、ModernTCN和物理损失进行多任务预测。

**研究设置：** 物理引导损失和严格守恒保证不同；三站预测收益不能直接换算为热网控制节能。

**比较设计：** 在同运行测试时段，分别比较物理特征、注意力及物理损失。

## Voxel Shader – An efficient shadow calculation approach for urban building energy modeling

[Paper](https://doi.org/10.1016/j.enbuild.2026.117135) · 发表／会期: 2026-04

以分层体素和并行光线步进处理多种城市几何输入，减少均匀网格内存及逐三角体素化成本。

**研究设置：** 遮挡计算属于模拟边界工具；分辨率、预处理与硬件须共同报告，并另测对能耗的误差传播。

**比较设计：** 将预处理、体素分辨率、硬件与能耗误差传播纳入比较。

## Building energy forecast routing for grid-responsive BEMS: Selective conformal screening under operational uncertainty

[Paper](https://doi.org/10.1016/j.enbuild.2026.118170) · 发表／会期: 2026-11-15

在LightGBM残差骨干上构建共形区间及校准期固定的风险门，将低风险时段用于自动化，高风险时段送往回退或复核。

**研究设置：** 保留子集误差降低不代表全量点预测改善；选择后覆盖是经验量，不继承标准边际保证，楼/站点低覆盖仍存在。

**比较设计：** 同时报告保留及路由时段，比较仅残差门控与完整风险评分。

## A monthly-adaptive sky temperature model for the Mediterranean area based on symbolic regression: development, validation and impact on building energy simulations

[Paper](https://doi.org/10.1016/j.enbuild.2025.116910) · 发表／会期: 2026-02-15

以符号回归纳入月份，拟合长波辐射推导的天空温度，并用其他年份数据及两原型模拟检验边界影响。

**研究设置：** 九站地中海气候的时间外表现与跨气候适用性不同；替代边界引起的负荷差异不是已实测能耗误差。

**比较设计：** 先留出整年与外部气候，再评价边界修正引起的负荷变化。

## Scheduled adaptive recalibration for sustainable and accurate demand forecasting in urban building energy management

[Paper](https://doi.org/10.1016/j.scs.2026.107783) · 发表／会期: 2026-10

以warm-start WGAN-GP、PSO超参数调整和验证集校准的GBM混合，按日或周重新训练与校准。

**研究设置：** PSO调整少量超参数而非连续优化全部网络权重；主要相对误差改善来自校准混合，再校准提供较小增量。

**比较设计：** 在同标签及调参时间下，比较原模型、验证混合及完整定期更新。

## A deep-learning framework for predicting building heat load with hyperparameter optimisation and physics-constrained post-processing

[Paper](https://doi.org/10.1016/j.enbuild.2026.117783) · 发表／会期: 2026-09-15

统一调参比较五类模型，以锅炉启停状态约束后处理：锅炉关闭时把预测设为零。

**研究设置：** 物理修正在输出端使用锅炉状态，不是方程损失PINN；未来状态可得性、零负荷占比及单公寓模拟范围需明确。

**比较设计：** 比较同预测器有无状态修正，明列未来状态可见性及零负荷比例。


## 源信息、物理结构与部署

| 研究 | 表征与机制 | 可开展的控制比较 |
| --- | --- | --- |
| [A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting](https://arxiv.org/abs/2610.31959) | WeL-RAC以近期负荷状态和预测时域对齐的天气摘要检索历史案例，将其后续负荷轨迹与基础预测加权融合，保持原预测器参数。 | 固定基础预测器，对比负荷检索、天气检索及融合；按预测发布时刻限制检索库和天气来源，分别报告常态、极端与失败案例。 |
| [An End-to-end Building Load Forecasting Framework with Patch-based Information Fusion Network and Error-weighted Adaptive Loss](https://arxiv.org/abs/2604.13714) | LOF清理与SVM-SHAP筛选先组织输入，分块共享GRU和门控融合编码时间模式；EWAL随预测误差调整惩罚权重。 | 在训练段拟合清理和筛选，固定搜索预算，分别替换分块、门控和损失；报告峰值、爬坡及各负荷区间误差。 |
| [Thermal-GEMs: Generalized Models for Building Thermal Dynamics](https://doi.org/10.1145/3744256.3812565) | 比较四类多源迁移结构和预训练时序模型，以源建筑数量、数据时长及季节微调组织热动态建模。 | 建立源建筑数×历史长度×目标标签预算矩阵，固定模型容量和微调预算，按季节与建筑类型评价误差、计算和控制代价。 |
| [BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control](https://doi.org/10.1145/3765611.3815432) | 以FMU包装器和BuilDyn类组织建筑采样、控制输入与可配置激励，walker策略在指定间隔探索状态—动作空间。 | 固定总模拟时长和建筑参数，对比自然运行、随机激励及任务导向激励；用相同预测器与MPC检验状态覆盖和控制收益。 |
| [A Physics-Informed Neural Operator for Thermal Ranking of Low-Cost Wall Materials in Hot-Dry Climates](https://arxiv.org/abs/2607.25668) | Crank–Nicolson有限差分生成参考，FNO骨干的PINO学习参数到温度场映射，并用热方程损失约束算子。 | 固定高保真样本与训练预算，分别评价温度场、峰值、热滞后和材料排序；跨气候保留求解器抽查，并把墙体层结果连接到整楼热模型。 |
| [BEMEval-Doc2Schema: Benchmarking Large Language Models for Structured Data Extraction in Building Energy Modeling](https://arxiv.org/abs/2602.16926) | 以KVOR衡量结构字段与参考键值的重合，比较零样本、少样本提示及EPC/HPXML两种复杂度的模式。 | 按整文档与源项目划分，保留字段单位、缺失及约束；将KVOR、结构校验、模拟可执行性和物理结果偏差分层报告。 |
| [Neural Parameter Estimation of RC Thermal Building Models for Model Predictive Control](https://arxiv.org/abs/2604.05904) | 神经参数估计把RC方程嵌入训练，先从零辨识，再用多源预训练改善初始化与数据效率；与遗传算法RC和黑箱网络比较。 | 固定数据天数和参数边界，比较随机初始化、预训练和遗传算法；分别记录参数可辨识性、长滚动误差、求解时间与闭环成本。 |
| [Uncertainty-Aware Transfer Learning for Cross-Building Energy Forecasting: Toward Robust and Scalable District-Level Energy Management](https://arxiv.org/abs/2605.29733) | TFT比较四种冻结策略，并用Monte Carlo Dropout输出区间；Transfer Robustness Index组织跨域表现。 | 按目标可用天数绘制误差、覆盖率、宽度及训练成本曲线，再增加建筑配对和气候留出；在同一测试时段比较冻结与全量微调。 |
| [Very Exciting: Zero-Shot Model Predictive Control of Buildings via Excitation-Based Generalized Transfer Learning Models](https://arxiv.org/abs/2609.12853) | 用探索性源控制数据预训练通用热模型，在目标建筑直接进入MPC；对比常规运行源数据，以控制任务检验可迁移性。 | 固定源模拟预算和MPC设置，比较预测误差排序与闭环成本排序；按状态覆盖、越界、能源项和舒适项定位激励的作用。 |
| [Toward a foundational thermal model for residential buildings](https://arxiv.org/abs/2605.01364) | 解码器Transformer结合导数增强、Euler积分及RoPE，使用从IDF提取的静态属性学习跨建筑温度动态。 | 分别留建筑、气候、控制模式，固定源楼子集和数据时长；同时评价一步、长滚动与控制，核对静态属性来源和部署可用性。 |
| [Machine Learning and Time-Series Foundation Models for Day-Ahead Electricity Forecasting in a University Building](https://arxiv.org/abs/2610.12638) | 按时间验证统计模型、XGBoost、LSTM和TimesFM，分工作日、周末、节假日比较误差、拟合与预测成本；天气协变量采用回顾性观测。 | 在同一日期比较目标序列、回顾天气和真实发布天气，按节假日报告误差及准备成本；再扩大建筑样本，保留日级配对不确定性。 |
| [Physics-Informed Global Model Development via Federated Learning for Indoor Temperature Prediction Toward Advanced Building Control](https://doi.org/10.1007/s44515-026-00031-z) | 全局RC模型作为神经损失中的物理约束，联邦聚合共享动态表示；用新热区检验共享模型泛化。 | 固定本地数据、网络与聚合轮次，消融RC损失并留出完整热区；再测试跨楼迁移，分别报告模型共享、隐私机制及控制目标。 |
