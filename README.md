# Awesome AI 建筑能耗模拟

**Papers · Code · Datasets · Metrics · Research Insights**

物理与混合热模型、负荷迁移、设计代理、城市存量、合成数据、校准及控制基准。

[专题综述](docs/research-brief.md) · [研究比较](docs/evidence.md) · [数据与指标](docs/benchmarks.md) · [逐篇分析](docs/papers.md) · [代码与数据](docs/software.md) · [JSON](data/papers.json) · [CSV](data/papers.csv)

[![静态城市与动态能耗的联合生成](assets/figures/dysense-framework-fig01.png)](assets/figures/dysense-framework-fig01.png)

**静态城市与动态能耗的联合生成。** DySENSE把静态形态与月度气候条件分别编码，通过联合去噪生成卫星影像和对应能耗图。

图1 · Kailai Sun et al. · [Paper](https://arxiv.org/html/2611.17878v1) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**研究资源：** [数据与指标](docs/benchmarks.md) · [作者代码与实现](docs/software.md) · [来源索引](docs/by-source.md)

## Contents · 目录

- [News](#news)
- [Research Insights](#research-insights)
- [Papers](#papers)
  - [综述](#综述)
  - [物理与混合模型](#物理与混合模型)
  - [负荷预测与迁移](#负荷预测与迁移)
  - [设计代理与优化](#设计代理与优化)
  - [城市建模与生成](#城市建模与生成)
  - [数据与模拟工具](#数据与模拟工具)

## 数据与指标

[数据与指标](docs/benchmarks.md) · [JSON](data/study-protocols.json) · [CSV](data/study-protocols.csv)

[![理解建筑与表计的组成](assets/figures/building-data-genome-2-2020-fig-01.jpg)](assets/figures/building-data-genome-2-2020-fig-01.jpg)

**理解建筑与表计的组成。** Building Data Genome 2的元数据分布展示建筑用途、面积、时区和表计类型，为划分与泛化评价提供背景。

图1 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)



## 代码与数据

[代码与数据](docs/software.md) · [来源索引](docs/by-source.md)


## News


- **2026-12-13：** 增补3张有来源及许可标注的论文原图，连接方法、结果与评价解读。

- **2026-12-11 · 评价协议：** 补充31项研究比较，覆盖图预测、图像到能耗、热模型辨识、城市模型生产和迁移；逐项连接建筑、热区、站点与情景的输入输出及评价设计。

- **2026-12-11 · 评价尺度：** 补充立面分段模拟、围护结构校验、楼群生成与跨楼适应的比较；逐项列出建筑数量、生成候选、校准标签与预测时域。

- **2026-12-10：** 新增十二项研究，连接激励源数据、热动态基础模型、神经RC辨识、历史检索修正与发布时信息；补充源目标预算、物理响应和闭环结果比较。

- **2026-12-10 · 物理结构与决策尺度：** 串联[扰动滤波](https://doi.org/10.1016/j.enbuild.2026.117997)、[季节记忆](https://doi.org/10.1016/j.enbuild.2025.116868)和[风险路由](https://doi.org/10.1016/j.enbuild.2026.118170)，围绕参数稳定、未来时段适应及自动化覆盖组织比较，保留目标标签与独立测量预算。

## Research Insights

### 1. 校准与物理：保留参数和预测区间的含义

- **扰动与在线校准。** [随机波动RBPF](https://doi.org/10.1016/j.enbuild.2026.117997)针对未测热增益引起的寄生学习显式建模扰动；灰箱选模结合统计检验与物理解释，NeuralBES进一步评价HVAC输入变化后的响应。这些工作把校准对象从输出数值扩展到参数与动态过程。

  在相同激励和扰动下，联合记录预测误差、参数漂移、输入输出响应和区间覆盖，可以观察模型怎样分配可解释动力学与随机变化。将天气变化和设备操作分别作为测试轴，还能帮助选择适合控制或诊断的模型。


[![以天气分布组织校准与扰动测试](assets/figures/building-data-genome-2-2020-fig-02.jpg)](assets/figures/building-data-genome-2-2020-fig-02.jpg)

**以天气分布组织校准与扰动测试。** 云量、温度、露点、降水、气压、风速和风向的完整面板保留各自单位。按这些分布划分校准段与天气留出段，可明确模型接触到的环境范围。

图2 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **参数集合与区间输出。** 误差域生成研究评价参数集合与实测匹配，[五类概率混合模型](https://doi.org/10.1016/j.enbuild.2025.116838)比较共形校准下的覆盖与区间宽度，Model Universe则把参数分布用于控制训练。三类工作分别连接模型识别、预测风险与策略鲁棒性。

  可以围绕同一组观测先构造参数集合，再生成预测区间和训练环境，逐层记录观测覆盖、区间宽度以及策略在留出动力学上的表现。这样能够分析校准信息怎样沿模型、预测和控制接口传递。


[![在原负荷单位中检查概率变换](assets/figures/buildingsbench-2023-fig-05.png)](assets/figures/buildingsbench-2023-fig-05.png)

**在原负荷单位中检查概率变换。** 三面板并列逆Box-Cox得到的分布和Gaussian近似，横轴以kWh计。较宽分布中的右偏差异提示应联合核对概率尾部、RPS计算与区间覆盖。

图5 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **结构、场与决策。** [RC神经参数估计](https://arxiv.org/abs/2604.05904)保留参数化热网络，[墙体PINO](https://arxiv.org/abs/2607.25668)学习温度场与材料排序，[联邦PINN](https://doi.org/10.1007/s44515-026-00031-z)把RC约束放进共享模型。物理信息由此具有可观察的中间输出。

  对同一扰动分别评价参数可辨识性、热响应方向、长滚动稳定性及方案排序，再连接共同控制器。通过物理约束消融和高保真抽查，比较哪些先验改善数据效率、哪些约束帮助保持可用的决策响应。


[![沿月份观察表计与室外温度的联系](assets/figures/building-data-genome-2-2020-fig-05.jpg)](assets/figures/building-data-genome-2-2020-fig-05.jpg)

**沿月份观察表计与室外温度的联系。** 完整热图按表计类型保留逐月Spearman秩相关。电能和水量沿用各自计量单位；可据季节关联分层选择校准样本，再在共同激励下核对模型响应。

图5 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 2. 迁移与适应：明确源楼和部署信息预算

- **源楼规模与更新模块。** [TFT分层迁移](https://doi.org/10.1016/j.enbuild.2025.116935)分别调整变量选择、循环和注意力模块；商场多源迁移引入分项计量，季节记忆利用跨年历史。迁移结果因而同时受到源楼选择、输入信息和可更新模块的影响。

  固定目标标签量、分表可得性和更新次数，分别改变源选择与微调模块，可以定位表征迁移、计量信息和适应计算的增益。以整栋建筑和连续时段留出，再报告每栋楼的收益分布，能进一步刻画迁移策略的适用条件。

  [Thermal-GEMs](https://doi.org/10.1145/3744256.3812565)用源建筑数与历史长度比较多源模型和通用时序模型，[跨楼TFT](https://arxiv.org/abs/2605.29733)比较冻结策略，[住宅物理Transformer](https://arxiv.org/abs/2605.01364)将静态建筑属性加入条件。三者揭示源数据、目标标签和结构信息的互补作用。

  可以建立源楼数量×历史长度×目标天数的预算矩阵，再加入静态属性和控制模式留出。记录误差、区间、微调参数量和计算成本，绘出不同资源条件下的选择边界；按真实建筑和模拟住宅分别报告。


[![把源楼规模和参数规模分别展开](assets/figures/buildingsbench-2023-fig-03.png)](assets/figures/buildingsbench-2023-fig-03.png)

**把源楼规模和参数规模分别展开。** 商业建筑四面板分别改变预训练楼数和模型参数量，报告NRMSE与RPS。中位数的95%分层bootstrap区间保留，可与目标楼微调预算联合阅读。

图3 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **历史检索与部署信息。** [WeL-RAC](https://arxiv.org/abs/2610.31959)保持基础模型，通过天气和负荷案例修正预测；既有持续学习研究则更新热动态表示。两条路径分别使用历史证据和参数变化，适合在共同漂移事件上比较。

  可以固定检索库、训练历史与发布时天气，比较仅检索、仅微调及两者结合。逐次记录来源案例、修正方向、拒绝阈值与更新成本，按稀有工况和有害检索单列结果，使快速适应的来源可回溯。

  [大学建筑基准](https://arxiv.org/abs/2610.12638)明确使用回顾天气，并在57日上做配对比较；[WeL-RAC](https://arxiv.org/abs/2610.31959)需要按时域对齐检索天气。[BEMEval](https://arxiv.org/abs/2602.16926)则将文档字段来源加入建模链。

  可为每个输入保存生成时刻、有效时刻、单位及来源，分别测试实测回顾、已发布预测、重建字段和缺失输入。把预处理拟合限制在训练段，使用同一测试日和分建筑统计，联合呈现误差、覆盖和信息准备成本。

[![比较预训练与目标建筑微调](assets/figures/buildingsbench-2023-fig-04.svg)](assets/figures/buildingsbench-2023-fig-04.svg)

**比较预训练与目标建筑微调。** BuildingsBench按模型规模比较预训练与微调后的迁移表现，并以分层bootstrap区间表达中位数的不确定性。

图4 · Patrick Emami et al. · [Paper](https://arxiv.org/html/2307.00142v3) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 3. 几何与城市：按输出尺度评价覆盖和排序

- **时变形态与气候响应。** [SENSE](https://doi.org/10.1145/3770855.3819041)联合生成建筑高度与年度能耗表征，[DySENSE](https://arxiv.org/abs/2611.17878)把月份和气候条件加入动态合成。生成对象由年度空间分布延伸为随时间变化的能耗场。

  固定城市形态、交换气候条件，再测试跨年极端天气，可以观察时间条件怎样影响生成结果。区域总量、逐栋计量和小时峰值分别提供空间、对象与时间尺度的评价；将三者连接起来，有助于确定合成结果适合支持的规划与运行任务。


[![把固定城市形态与逐月能耗场对齐](assets/figures/dysense-monthly-energy-2026-fig-02.png)](assets/figures/dysense-monthly-energy-2026-fig-02.png)

**把固定城市形态与逐月能耗场对齐。** 原图并列参考与生成的城市影像、月度能耗类别和相对年度最小值的变化。以完整月份序列检验时间条件，并按区域与逐栋尺度分别汇总。

图2 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **几何简化与计算预算。** 热响应聚类依据热行为组织分区，像素分区利用空间几何；[详细与简化几何对照](https://doi.org/10.1016/j.enbuild.2026.117839)展示了整楼与分区负荷的不同敏感性。几何简化的价值因此与最终关注的输出尺度相联系。

  固定构造和运行条件，在相同计算预算下同时比较整楼能耗、分区峰值、日光控制和改造排序，可以为不同任务选择几何细节。将窗侧、核心区和复杂交界区域单独统计，还能把建模资源分配到影响输出最大的部位。


[![逐城检查月度均值与峰值月份](assets/figures/dysense-monthly-energy-2026-fig-05.png)](assets/figures/dysense-monthly-energy-2026-fig-05.png)

**逐城检查月度均值与峰值月份。** 釜山、纽约和华盛顿分别并列参考与生成曲线，纵轴沿用原图月度平均能耗单位。保留峰值月份、幅度和整段季节走势，可与空间地图共同评价动态合成。

图5 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **城市总量与逐栋排序。** [城市误差平衡研究](https://doi.org/10.1016/j.buildenv.2025.113886)区分误差抵消、批次稳定和逐楼精度；DELFT-UBEM按原型及邮编验证，窗墙比前序研究观察改造名单随输入改变。区域汇总与单体决策因而对应不同的评价对象。

  在相近总量误差下比较逐楼误差分布、区域划分敏感性与改造排序，可以识别适合城市核算和适合逐楼筛选的模型配置。进一步按建筑类型、年代和数据覆盖分层，可把验证结果转化为更具体的应用选择。


[![跨城市联读形态与季节能耗](assets/figures/dysense-monthly-energy-2026-fig-03.png)](assets/figures/dysense-monthly-energy-2026-fig-03.png)

**跨城市联读形态与季节能耗。** 纽约、华盛顿、釜山和诺福克的完整面板保留影像、能耗类别、季节样例和变化色标。比较时同时记录城市身份、气候条件与空间留出单位。

图3 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. 数据与激励：让训练来源对应真实运行

- **合成数据与独立计量。** 月度计量校准后可以生成逐时数据；图城市原型报告的2.77%误差采用全分辨率模拟作参照，[DemAEndGAN](https://doi.org/10.1016/j.enbuild.2026.117334)进一步生成随机逐时需求。合成流程中的目标、校准信息和参考模型共同定义了这些结果。

  另留真实表计或独立高保真情景，分别比较峰值、分布尾部和设计排序，可以检验合成数据向实际任务的迁移。按季节和负荷事件分层，再固定训练样本量测试下游模型，能进一步定位数据增强的收益来源。


[![在固定真实测试集上比较生成增强](assets/figures/dysense-monthly-energy-2026-fig-04.png)](assets/figures/dysense-monthly-energy-2026-fig-04.png)

**在固定真实测试集上比较生成增强。** 四面板共同展示Real、Static Mix与Dynamic Mix随训练比例变化的表现，并保留mIoU、NMBE和CVRMSE的原始口径。原图左上面板以percentage points标示变化；测试瓦片与真实数据预算共同定义比较条件。

图4 · Kailai Sun et al. · [Paper](https://arxiv.org/abs/2611.17878) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **激励覆盖与预测控制。** [BuilDyn](https://doi.org/10.1145/3765611.3815432)把激励变成可配置的数据生成策略，[零样本MPC研究](https://arxiv.org/abs/2609.12853)进一步在32个模拟目标上比较控制成本。源建筑数量之外，控制输入探索了哪些状态也成为迁移条件。

  可固定建筑和总模拟时长，依次比较自然运行、随机激励、任务导向激励，并共享模型与MPC。将状态覆盖、长滚动误差、越界与目标成本放在同一面板，按气候和设备能力观察数据生成策略的收益。

[![从热图观察时间与表计差异](assets/figures/building-data-genome-2-2020-fig-03.jpg)](assets/figures/building-data-genome-2-2020-fig-03.jpg)

**从热图观察时间与表计差异。** 不同表计类型的逐日用量分别归一化，适合观察季节性、缺测与时序变化；颜色按各图的缩放口径读取。

图3 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 5. 评价与风险：把复核资源接到具体收益

- **可靠性路由与复核。** [选择性共形路由](https://doi.org/10.1016/j.enbuild.2026.118170)把高风险建筑时段交给回退模型或人工复核，从而改变自动化系统实际处理的样本分布。保留覆盖、预测误差和回退成本共同描述这一运行机制。

  绘制自动化比例、覆盖率与总成本的联动曲线，并加入随机分流和仅尺度门控对照，可以量化风险评分提供的增量。进一步按新建筑和季节变化观察路由比例，有助于安排复核预算与模型更新时机。


[![让预测样本覆盖不同楼型的负荷形态](assets/figures/buildingsbench-2023-fig-02.png)](assets/figures/buildingsbench-2023-fig-02.png)

**让预测样本覆盖不同楼型的负荷形态。** 商业与住宅四面板均保留参考曲线和10条预测分布样本。稳定日型、住宅突发峰与样本扩散可分别检查，再联合报告误差、概率质量及回退成本。

图2 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **总体误差与任务收益。** [PIF-Net](https://arxiv.org/abs/2604.13714)通过分块与误差权重处理波动，[大学建筑基准](https://arxiv.org/abs/2610.12638)按日期类型拆分协变量收益，[墙体PINO](https://arxiv.org/abs/2607.25668)直接检验材料排序。不同任务分别关心峰值、节假日或方案选择。

  可以在固定预算下并列报告整体MAE、尾部误差、峰值时刻、区间校准和决策排序，再按日型与工况分层。用日级或建筑级配对区间表达波动，让局部改善与总体收益同时支持模型选择。

## Papers

### 综述

- **[2026-11-01] [Systematic review and empirical assessment of submodels of physical processes in low-order gray box energy models of commercial buildings](https://doi.org/10.1016/j.buildenv.2026.115174)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115174)

  梳理低阶灰箱子过程，并用66栋建筑比较占用、内部得热、通风渗透、对流和潜热建模的影响及交互。

- **[2026-11-01] [A state-of-the-art review of urban building energy model calibration: methods, applications, performance and perspectives](https://doi.org/10.1016/j.enbuild.2026.118130)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118130)

  比较UBEM校准方法、应用表现和加速路线，按时间、空间及数据条件讨论可用范围。

- **[2026-10] [A systematic review of machine learning based methods for applications in urban building energy modelling](https://doi.org/10.1016/j.enbuild.2026.118045)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118045)

  围绕城市存量信息不足和物理模拟成本，梳理ML对UBEM的补充作用以及工作流中的辅助方法。

- **[2026-09-15] [Navigating the accuracy-efficiency trade-off in urban building energy modelling: A systematic review](https://doi.org/10.1016/j.scs.2026.107665)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107665)

  检索截至2024-12-31的103项研究，分析精度与效率报告及模型策略，以目标、数据和资源三个维度组织适应性框架。

- **[2026-05] [A review of explainable data-driven building energy benchmarking at multiple time scales](https://doi.org/10.1016/j.enbuild.2026.117240)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117240)

  按解释性区分白箱、灰箱与黑箱，整理跨时间粒度的能耗对标、XAI与数据使用问题。

- **[2026-01-01] [Progress of resistance-capacitance modeling in urban climate and building energy simulation](https://doi.org/10.1016/j.buildenv.2025.113768)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113768)

  梳理城市与室内热过程的RC表示，比较耦合目标、变量交换、几何表达及可靠性，并讨论几何与湿迁移扩展。

- **[2026-01] [Review of HVAC forecasting and control strategies for improved building performance](https://doi.org/10.1016/j.buildenv.2025.113797)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113797)

  将HVAC预测与控制分成两个运行阶段，按室内环境、能源效率和智能方法组织研究，讨论数据质量、不确定性及sim-real验证。

- **[2025-06-15] [Machine learning application in building energy consumption prediction: A comprehensive review](https://doi.org/10.1016/j.jobe.2025.112295)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.112295)

  结合431项2012–2023文献的计量与内容分析，按建筑类型、能源和时间粒度梳理应用，提出多源数据、跨楼迁移、标准化与隐私等方向。

- **[2025-03-01] [A review of physics-informed machine learning for building energy modeling](https://doi.org/10.1016/j.apenergy.2024.125169)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2024.125169)

  将建筑能耗PIML分为物理信息输入、损失函数、网络架构与集成模型四类，梳理物理先验纳入及方法评价的挑战。

- **[2023-07-05] [Energy modelling and control of building heating and cooling systems with data-driven and hybrid models—A review](https://doi.org/10.1016/j.rser.2023.113496)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2023.113496)

  按控制导向热模型、MPC/RL与数据需求组织HVAC建模，强调人员预测、模型验证及实际可实施性。

- **[2022-06-01] [Data acquisition for urban building energy modeling: A review](https://doi.org/10.1016/j.buildenv.2022.109056)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2022.109056)

  梳理四类输入的数据获取、性能、可用性与成本，连接建筑科学及地理、交通和计算机方法。

- **[2022-04] [On the accuracy of Urban Building Energy Modelling](https://doi.org/10.1016/j.rser.2021.111976)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2021.111976)

  以应用、尺度、输入、计算方法、校准和验证的统一分类分析实测验证研究，强调动态和逐栋误差分布。

- **[2021-03-01] [A review of machine learning in building load prediction](https://doi.org/10.1016/j.apenergy.2021.116452)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2021.116452)

  以任务T、性能P与经验E组织建筑负荷学习文献，将预测应用、算法及传感/数据预处理/特征工程放在同一审视框架中，识别研究缺口。

- **[2020-12-01] [From concept to application: A review of use cases in urban building energy modeling](https://doi.org/10.1016/j.apenergy.2020.115738)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2020.115738)

  按四类应用组织UBEM数据和流程，提出minimum viable UBEM，使模型要求与最终用途对应。

- **[2020-11] [Urban building energy modeling (UBEM) tools: A state-of-the-art review of bottom-up physics-based approaches](https://doi.org/10.1016/j.scs.2020.102408)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2020.102408)

  按输入、输出、工作流、适用性与用户五类特征比较物理UBEM工具，讨论标准化数据、城市模型和测试案例。

- **[2020-01-15] [Ten questions on urban building energy modeling](https://doi.org/10.1016/j.buildenv.2019.106508)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2019.106508)

  以十个问题梳理UBEM定义、需求、数据、工具、校准和跨城市系统耦合，将模型连接到不同决策尺度。

- **[2020] [All you need to know about model predictive control for buildings](https://doi.org/10.1016/j.arcontrol.2020.09.001)** · *Annual Reviews in Control*

  [Paper](https://doi.org/10.1016/j.arcontrol.2020.09.001)

  建立面向实楼实施的MPC框架，分类建模、协同仿真、优化、求解器和实施步骤。

- **[2019-07] [Modeling and forecasting building energy consumption: A review of data-driven techniques](https://doi.org/10.1016/j.scs.2019.101533)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2019.101533)

  按输入数据/预处理、建筑类型、用能终端、预测跨度和评价方式梳理数据驱动模型，讨论单一与组合模型及人员行为信息的作用。

- **[2019-01] [Data analytics to improve building performance: A critical review](https://doi.org/10.1016/j.autcon.2018.10.020)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2018.10.020)

  结合文献与两天利益相关方研讨，分析建筑运维数据获取、处理和应用障碍，提出语义模型及开放数据对算法验证的需求。

- **[2016-02-15] [Urban building energy modeling – A review of a nascent field](https://doi.org/10.1016/j.buildenv.2015.12.001)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2015.12.001)

  把输入组织、热模型生成执行和结果验证串联，梳理单楼模拟与区域存量模型汇合的城市尺度路线。

- **[2014-09] [A review of methods to match building energy simulation models to measured data](https://doi.org/10.1016/j.rser.2014.05.007)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2014.05.007)

  系统比较模型发展、人工与自动校准及统计工具，强调多输入少观测造成的非唯一解。

- **[2013-07] [State of the art in building modelling and energy performances prediction: A review](https://doi.org/10.1016/j.rser.2013.03.004)** · *Renewable and Sustainable Energy Reviews*

  [Paper](https://doi.org/10.1016/j.rser.2013.03.004)

  梳理建筑物理方程与统计、机器学习预测路线，讨论模型所需信息和适用问题。

### 物理与混合模型

- **[2026-11-01] [Physics-informed RC–MLP modelling for building thermal prediction](https://doi.org/10.1016/j.enbuild.2026.118134)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118134)

  先按精度和参数合理性选择4R3C，再固定RC参数以分跨度MLP校正有结构的残差，测试季节变化和少数据条件。

- **[2026-10-28] [Physics-Informed Global Model Development via Federated Learning for Indoor Temperature Prediction Toward Advanced Building Control](https://doi.org/10.1007/s44515-026-00031-z)** · *Architectural Research*

  [Paper](https://doi.org/10.1007/s44515-026-00031-z)

  全局RC模型作为神经损失中的物理约束，联邦聚合共享动态表示；用新热区检验共享模型泛化。

- **[2026-10-01] [Physics-guided multimodal deep learning for thermal performance prediction of green building envelopes](https://doi.org/10.1016/j.buildenv.2026.115079)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115079)

  融合红外、RGB和气象，借助传热及蒸散机制约束学习，把植被光学和基质热参数作为可学习量。

- **[2026-10] [Preventing parasitic learning in online identification of building RC thermal models: A stochastic-volatility Rao–Blackwellized particle filter](https://doi.org/10.1016/j.enbuild.2026.117997)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117997) · [Code](https://github.com/mramadane/Research_code)

  在Rao–Blackwellized粒子滤波中以随机波动状态调节过程协方差，抑制未测热增益被吸收到RC参数中的寄生学习。

- **[2026-09-15] [A deep-learning framework for predicting building heat load with hyperparameter optimisation and physics-constrained post-processing](https://doi.org/10.1016/j.enbuild.2026.117783)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117783)

  统一调参比较五类模型，以锅炉启停状态约束后处理：锅炉关闭时把预测设为零。

- **[2026-09-11] [Very Exciting: Zero-Shot Model Predictive Control of Buildings via Excitation-Based Generalized Transfer Learning Models](https://arxiv.org/abs/2609.12853)** · *arXiv*

  [Paper](https://arxiv.org/abs/2609.12853) · [PDF](https://arxiv.org/pdf/2609.12853)

  用探索性源控制数据预训练通用热模型，在目标建筑直接进入MPC；对比常规运行源数据，以控制任务检验可迁移性。

- **[2026-08-05] [A physics-guided multi-task framework for joint forecasting of heating load and return temperatures at building-side district heating substations](https://doi.org/10.1016/j.buildenv.2026.115090)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115090)

  构造对数平均温差与换热有效度，以物理感知通道注意力、ModernTCN和物理损失进行多任务预测。

- **[2026-06-15] [From physics to machine learning in forecasting thermal load of a district-heated residential building: Assessment of different methods and influence of input data](https://doi.org/10.1016/j.enbuild.2026.117435)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117435)

  比较校准EnergyPlus、NARX与经验等效温度方法，区分天气控制和预测控制阶段的数据条件。

- **[2026-05-15] [Machine learning-enhanced hybrid modeling approach for better identification of a building thermal network model and improved prediction](https://doi.org/10.1016/j.enbuild.2026.117285)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117285)

  结合灰箱模型与未测扰动神经预测器，以统计检验设计输入输出结构和选模流程，研究辨识误差与扰动估计的相互影响。

- **[2026-05-02] [Toward a foundational thermal model for residential buildings](https://arxiv.org/abs/2605.01364)** · *arXiv*

  [Paper](https://arxiv.org/abs/2605.01364) · [PDF](https://arxiv.org/pdf/2605.01364)

  解码器Transformer结合导数增强、Euler积分及RoPE，使用从IDF提取的静态属性学习跨建筑温度动态。

- **[2026-04-07] [Thermal-GEMs: Generalized Models for Building Thermal Dynamics](https://doi.org/10.1145/3744256.3812565)** · *BuildSys 2026*

  [Paper](https://doi.org/10.1145/3744256.3812565) · [PDF](https://arxiv.org/pdf/2604.16443)

  比较四类多源迁移结构和预训练时序模型，以源建筑数量、数据时长及季节微调组织热动态建模。

- **[2026-04-07] [Neural Parameter Estimation of RC Thermal Building Models for Model Predictive Control](https://arxiv.org/abs/2604.05904)** · *arXiv*

  [Paper](https://arxiv.org/abs/2604.05904) · [PDF](https://arxiv.org/pdf/2604.05904)

  神经参数估计把RC方程嵌入训练，先从零辨识，再用多源预训练改善初始化与数据效率；与遗传算法RC和黑箱网络比较。

- **[2026-04] [A data informativeness evaluation method for grey-box modeling of building thermal dynamics](https://doi.org/10.1016/j.enbuild.2026.117103)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117103)

  以运行模式相似性与数据变化范围评价训练信息量，用加权欧氏距离比较训练与预测输入的分布。

- **[2026-03-15] [Impact of stochastic modelling of windows operation on residential building energy simulation and rating](https://doi.org/10.1016/j.enbuild.2026.117009)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117009)

  将七类数据驱动随机开窗模型接入住宅评级仿真，比较本地与跨气候训练及软件默认规则。

- **[2026-02-15] [A monthly-adaptive sky temperature model for the Mediterranean area based on symbolic regression: development, validation and impact on building energy simulations](https://doi.org/10.1016/j.enbuild.2025.116910)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116910)

  以符号回归纳入月份，拟合长波辐射推导的天空温度，并用其他年份数据及两原型模拟检验边界影响。

- **[2026-02-01] [Partially stochastic deep learning with uncertainty quantification for building thermal modeling](https://doi.org/10.1016/j.buildenv.2025.114118)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114118)

  LSTM与贝叶斯神经网络结合，在100栋实楼数据上比较温度预测及不确定性，支持模型适用性评估。

- **[2026-02-01] [Physics-informed neural networks with continuous-time thermal modelling for model predictive control of building energy systems in demand response](https://doi.org/10.1016/j.enbuild.2025.116864)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116864)

  在一阶连续时间ODE下学习温度动态，用PINN模型优化热泵调制，并比较物理知识权重和训练数据量。

- **[2026-02] [Uncertainty-aware hybrid modeling for spatial thermal forecasting in historic buildings with incomplete structural information](https://doi.org/10.1016/j.jobe.2026.115231)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115231)

  结合图注意力与Bayesian LSTM学习空间依赖和多步温度不确定性，在受保护建筑的稀疏监测条件下验证。

- **[2026-01-01] [AI-enabled building energy model generation and domain randomization for control policy learning](https://doi.org/10.1016/j.buildenv.2025.113815)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113815)

  由有限建筑信息构造Model Universe概率模型集合，采样不同环境训练控制策略，以对照单一确定模型。

- **[2026-01-01] [Physics-informed neural ordinary differential equations for multi-zone residential thermal modeling](https://doi.org/10.1016/j.enbuild.2025.116623)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116623)

  以带物理先验的掩码Neural ODE学习恒温器数据，兼顾不等间隔采样和局部采暖、太阳得热的归因。

- **[2026-01] [Enrichment of building energy models using error domain constrained generative machine learning](https://doi.org/10.1016/j.aei.2025.104018)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2025.104018)

  用历史能耗约束生成参数集合，并加入系统模型误差域，与模型反演和无误差域生成方法对照。

- **[2026-01] [Toward high-fidelity nearly-zero energy building models: a multi-stage calibration framework using optimization algorithm and sub-hourly field data](https://doi.org/10.1016/j.enbuild.2025.116717)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116717)

  按室内状态、热负荷、能耗的物理链逐步校准，利用多物理协同模拟和高时间分辨观测减小参数补偿。

- **[2026] [NeuralBES: A Differentiable, Control-Aware Emulator for Scalable Building Energy Modeling](https://neurips.cc/virtual/2026/poster/154743)** · *NeurIPS 2026*

  [Paper](https://neurips.cc/virtual/2026/poster/154743)

  由建筑元数据的共享编码器预测受物理范围约束的RC参数，以并行扫描和预测—校正机制进行可微的全年热过程模拟。

- **[2025-08-01] [Combining physics-based and data-driven modeling for building energy systems](https://doi.org/10.1016/j.apenergy.2025.125853)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.125853) · [Code](https://github.com/Leo-VK/hybrid_bem)

  比较残差、辅助输入、物理代理和代理微调等混合方式，在不同信息与少数据情景下检查差异。

- **[2025-07-23] [Integrating physics-based and data-driven approaches for probabilistic building energy modeling](https://doi.org/10.1016/j.enbuild.2025.116838)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116838) · [PDF](https://arxiv.org/pdf/2507.17526)

  在相同实楼案例比较五类物理—数据混合方式，并用Conformalized Quantile Regression校准分位数与区间。

- **[2025-06] [Autonomous in-situ modeling for virtual building models in digital twins](https://doi.org/10.1016/j.eswa.2025.127289)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2025.127289)

  AIM针对缺少目标观测的虚拟模型自动建模并校准既有模型，在真实蒸发器入口温度及供热二次侧供水压力任务中验证。

- **[2022-05] [Physics informed neural networks for control oriented thermal modeling of buildings](https://doi.org/10.1016/j.apenergy.2022.118852)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2022.118852) · [PDF](https://arxiv.org/pdf/2111.12066) · [Code](https://github.com/GargyaGokhale/PhysNet_Thermal_Models) · [Dataset](https://github.com/GargyaGokhale/PhysNet_Thermal_Models)

  将RC热模型先验引入神经架构，研究模拟和实测数据下的多步预测与样本效率。

- **[2021-12-06] [Physically Consistent Neural Networks for building thermal modeling: Theory and analysis](https://doi.org/10.1016/j.apenergy.2022.119806)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2022.119806) · [PDF](https://arxiv.org/pdf/2112.03212) · [Code](https://github.com/Cemempamoi/pcnn)

  物理线性模块与神经网络并行，针对控制输入及外部/邻区温度的响应方向给出物理一致性证明。

- **[2016-03] [A pattern-based automated approach to building energy model calibration](https://doi.org/10.1016/j.apenergy.2015.12.026)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2015.12.026) · [Project](https://eta-publications.lbl.gov/sites/default/files/tianzhen_hong_-_a_pattern-based_automated_approach_to_building_energy_model_calibration.pdf)

  识别模拟与实测月能耗的通用/季节偏差，按规则选择和调整参数，将建模经验纳入自动校准流程。

- **[2014-04-01] [Handling model uncertainty in model predictive control for energy efficient buildings](https://doi.org/10.1016/j.enbuild.2014.03.057)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2014.03.057)

  以无迹Kalman滤波在线估计状态和参数，并研究模型不确定性对MPC、鲁棒MPC与规则控制的影响。

- **[2013-01] [Building modeling as a crucial part for building predictive control](https://doi.org/10.1016/j.enbuild.2012.10.024)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2012.10.024)

  梳理预测控制所需建筑模型，并提出结合能耗模拟工具与统计辨识的建模流程。

- **[2011-07] [Identifying suitable models for the heat dynamics of buildings](https://doi.org/10.1016/j.enbuild.2011.02.005)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2011.02.005)

  从物理知识构造逐步复杂的灰箱模型，以似然比检验、残差和物理解释共同选择模型。

- **[1995-03] [Estimation of continuous-time models for the heat dynamics of a building](https://doi.org/10.1016/0378-7788(94)00904-x)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/0378-7788(94)00904-x)

  用离散观测估计连续时间模型，以Kalman滤波计算最大似然；用伪随机二值采暖输入演示辨识。

### 负荷预测与迁移

- **[2026-12-15] [Uncertainty-aware explainable multi-horizon building load forecasting with reservoir computing](https://doi.org/10.1016/j.enbuild.2026.118389)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118389)

  将储备池计算、Monte Carlo dropout和OOD检测结合，在多跨度预测中给出区间及局部解释。

- **[2026-12-01] [Building energy prediction under future climate scenarios: A Hybrid multi-scale graph–temporal framework with physics-based corrections](https://doi.org/10.1016/j.enbuild.2026.118271)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118271)

  以多尺度分解、特征图和BiLSTM拟合负荷分量，再结合经验能耗天气关系、简化热力与运行策略修正作未来投影。

- **[2026-11-15] [Component-wise similarity analysis and component-level transfer learning for building energy consumption prediction](https://doi.org/10.1016/j.enbuild.2026.118177)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118177)

  以VMD、置换重要性与分量加权DTW选择源域，结合Informer/BiLSTM分析长短时模式的迁移贡献。

- **[2026-11-15] [Building energy forecast routing for grid-responsive BEMS: Selective conformal screening under operational uncertainty](https://doi.org/10.1016/j.enbuild.2026.118170)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118170)

  在LightGBM残差骨干上构建共形区间及校准期固定的风险门，将低风险时段用于自动化，高风险时段送往回退或复核。

- **[2026-10-25] [Intra-hour interval forecasting combined with concept drift adaptation for electric energy demand at residential level](https://doi.org/10.1016/j.knosys.2026.116956)** · *Knowledge-Based Systems*

  [Paper](https://doi.org/10.1016/j.knosys.2026.116956)

  将Hoeffding树、ADWIN与共形区间结合，对5至50户聚合住宅负荷进行独立多跨度预测。

- **[2026-10-22] [A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting](https://arxiv.org/abs/2610.31959)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.31959) · [PDF](https://arxiv.org/pdf/2610.31959)

  WeL-RAC以近期负荷状态和预测时域对齐的天气摘要检索历史案例，将其后续负荷轨迹与基础预测加权融合，保持原预测器参数。

- **[2026-10-15] [Understanding and improving building energy prediction via data characteristic analysis and adaptive training data reconstruction](https://doi.org/10.1016/j.enbuild.2026.117913)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117913)

  从模式、离散度与周期性描述能耗数据，通过相似性重构任务训练集，再自动选特征/算法并用SHAP解释。

- **[2026-10-08] [Machine Learning and Time-Series Foundation Models for Day-Ahead Electricity Forecasting in a University Building](https://arxiv.org/abs/2610.12638)** · *arXiv*

  [Paper](https://arxiv.org/abs/2610.12638) · [PDF](https://arxiv.org/pdf/2610.12638)

  按时间验证统计模型、XGBoost、LSTM和TimesFM，分工作日、周末、节假日比较误差、拟合与预测成本；天气协变量采用回顾性观测。

- **[2026-10] [Large language model-enhanced multimodal fusion for building energy consumption forecasting](https://doi.org/10.1016/j.engappai.2026.115920)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.115920)

  RECAP通过两阶段交叉注意力融合时序与文本元数据，并以稀疏词汇路由选取领域语义。在一栋超低能耗办公楼的评价中，论文报告MSE改善约7%。

- **[2026-10] [Scheduled adaptive recalibration for sustainable and accurate demand forecasting in urban building energy management](https://doi.org/10.1016/j.scs.2026.107783)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107783)

  以warm-start WGAN-GP、PSO超参数调整和验证集校准的GBM混合，按日或周重新训练与校准。

- **[2026-08-15] [A graph-based Seq2Seq framework for causal discovery and out-of-distribution forecasting in building energy systems](https://doi.org/10.1016/j.apenergy.2026.127998)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127998) · [Dataset](https://ibpsa.github.io/project1-boptest/)

  PCMCI从多变量时序发现时滞图，以GAT编码并接Seq2Seq生成模型，研究工况分布变化下的建筑能源系统预测与反事实分析。

- **[2026-07-15] [A cross-building few-shot energy load forecasting framework via transferable temporal learning and residual correction](https://doi.org/10.1016/j.enbuild.2026.117530)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117530)

  CFTR把可迁移时序学习与目标楼残差校正连接，结合物理和运行特征及逆RMSE加权树模型。校园五栋楼采用逐楼留出，目标楼连续前缀数据承担少样本校准。

- **[2026-07-15] [Robust multi-horizon building energy forecasting under anomalous and missing BEMS data via a lightweight and interpretable patch-based predictor](https://doi.org/10.1016/j.jobe.2026.117046)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.117046)

  BEPP以Isolation Forest预处理与确定性缓解分离数据鲁棒性，用通道独立patch表示、深度可分离卷积及双头结构学习长期趋势和短期波动。

- **[2026-07] [Rethinking keys in data-driven short-term building energy predictions: Towards standardized methods for data preparation, model training and evaluation](https://doi.org/10.1016/j.aei.2026.104579)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104579)

  利用32栋建筑的实测数据研究24小时超前预测，围绕数据准备、模型训练和性能评价三个阶段设置8个问题，将预处理与评价选择纳入方法比较。

- **[2026-06-05] [Warming up cold starts for building energy forecasting: Federated training with Bayesian regularization and expectation-maximization](https://doi.org/10.1016/j.eswa.2026.131658)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131658)

  将域泛化接入联邦训练，通过变分贝叶斯正则对齐表示并结合期望最大化，面向新建筑冷启动预测，使训练客户端与新客户端的评价分别展开。

- **[2026-06] [Privacy-preserving transfer learning framework for building energy forecasting with fully anonymized data](https://doi.org/10.1016/j.apenergy.2026.127600)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127600) · [Code](https://github.com/bet-lab/PPTL) · [Dataset](https://github.com/EECi/Cambridge-Estates-Building-Energy-Archive)

  用对比时序表征学习源目标相似性，以相近源楼预训练TiDE，再用有限目标楼数据微调。

- **[2026-05-28] [Uncertainty-Aware Transfer Learning for Cross-Building Energy Forecasting: Toward Robust and Scalable District-Level Energy Management](https://arxiv.org/abs/2605.29733)** · *arXiv*

  [Paper](https://arxiv.org/abs/2605.29733) · [PDF](https://arxiv.org/pdf/2605.29733)

  TFT比较四种冻结策略，并用Monte Carlo Dropout输出区间；Transfer Robustness Index组织跨域表现。

- **[2026-05-15] [High-resolution weather-guided surrogate modeling for data-efficient cross-location building energy prediction](https://doi.org/10.1016/j.enbuild.2026.117251)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117251)

  联合编码168小时天气序列与设计变量，比较TCN、Transformer等天气表征以及单/双地点训练的跨气候泛化。

- **[2026-04-15] [Operational day-ahead load forecasting using graph-based data-driven urban building energy modeling](https://doi.org/10.1016/j.buildenv.2026.114384)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114384)

  将建筑作为节点，组合GCN/GAT/GraphSAGE与时序网络，比较图邻接、注意力和残差对预测及缺失数据稳健性的作用。

- **[2026-04-15] [Machine learning-based forecasting of campus building energy consumption under climate change scenarios: Toward sustainable energy management](https://doi.org/10.1016/j.engappai.2026.114240)** · *Engineering Applications of Artificial Intelligence*

  [Paper](https://doi.org/10.1016/j.engappai.2026.114240)

  以TPE调参的RF、MLP与LSTM预测用电，并结合SHAP及SSP气候情景分析长期变化。

- **[2026-04-15] [An End-to-end Building Load Forecasting Framework with Patch-based Information Fusion Network and Error-weighted Adaptive Loss](https://arxiv.org/abs/2604.13714)** · *arXiv*

  [Paper](https://arxiv.org/abs/2604.13714) · [PDF](https://arxiv.org/pdf/2604.13714)

  LOF清理与SVM-SHAP筛选先组织输入，分块共享GRU和门控融合编码时间模式；EWAL随预测误差调整惩罚权重。

- **[2026-04] [A dynamic time warping-enhanced transfer learning framework for cooling load prediction in data-scarce buildings: a multi-building case study](https://doi.org/10.1016/j.enbuild.2026.117148)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117148) · [Code](https://github.com/liujiakai-111/transfer-learning-building-energy)

  以增强多维DTW刻画运行相似性，筛选可迁移源楼，并比较LSTM/LightGBM的微调与对照。

- **[2026-03-15] [TSDAM: A time-series domain adaptation model for building energy prediction under data scarcity](https://doi.org/10.1016/j.enbuild.2026.117017)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117017)

  多尺度时序与天气注意力提取表征，以Gaussian stochastic domain adapter和对抗训练学习跨建筑特征。

- **[2026-03-01] [Transfer learning techniques on temporal fusion transformers for short-term building load forecasting under limited data conditions](https://doi.org/10.1016/j.enbuild.2025.116935)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116935)

  比较全量与分层微调，分别调整TFT变量选择、循环及注意力模块，分析源目标相似性和少数据适应。

- **[2026-02] [Enhancing short-term building energy consumption prediction through multi-source transfer learning with similarity measurement and sub-metering](https://doi.org/10.1016/j.jobe.2025.115133)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.115133)

  组合相似性度量、两阶段源域筛选、多源迁移和分项负荷，区分新建楼少历史与旧楼分表缺失情景。

- **[2026-01-01] [Cross-building energy consumption forecasting with deep transfer learning](https://doi.org/10.1016/j.jobe.2025.114695)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2025.114695)

  以CNN–Transformer提取跨楼时空特征，系统改变源楼与目标楼数据量并比较五种迁移策略。案例中冻结Transformer、微调CNN和全连接层形成有效的适应配置。

- **[2025-08-29] [Adapting to change: A comparison of continual and transfer learning for modeling building thermal dynamics under concept drifts](https://doi.org/10.1016/j.enbuild.2025.116868)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116868) · [PDF](https://arxiv.org/pdf/2508.21615) · [Code](https://github.com/fabianraisch/Adapting_to_Change)

  对照持续学习、反复迁移与从头训练，提出Seasonal Memory Learning，把新数据与上一年相同季节数据共同用于更新。

- **[2012-03-09] [Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools](https://doi.org/10.1016/j.enbuild.2012.03.003)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2012.03.003) · [Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)

  以Ecotect模拟样本，用8个形体/窗/朝向特征预测供热和制冷负荷，比较线性回归与随机森林，形成常用小型代理基准。

- **[1995-10] [A prototype expert system for large scale energy auditing in buildings](https://doi.org/10.1016/0031-3203(94)00151-B)** · *Pattern Recognition*

  [Paper](https://doi.org/10.1016/0031-3203(94)00151-B)

  BEAMES将专家系统与神经网络结合，从既有能耗审计经验学习，为大规模建筑改造前审计提供早期知识辅助。

### 设计代理与优化

- **[2026-11-01] [A BIM-based adaptive surrogate framework for efficient uncertainty quantification in building energy simulation](https://doi.org/10.1016/j.enbuild.2026.118098)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118098)

  把BIM到BEM转换与自适应稀疏多项式混沌展开结合，分阶段加入围护、运行行为和窗墙比等不确定变量。

- **[2026-11] [A Transferable and Interpretable CNN-Based Multimodal Framework Integrating Floor-Plan Images and Energy-Efficiency Features for Early-Stage Building Energy Modeling](https://doi.org/10.1016/j.aei.2026.105015)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.105015)

  CNN提取平面空间特征，MLP处理数值能效参数，融合用于早期住宅能耗预测和可解释诊断。

- **[2026-10-01] [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.115340)

  以NSGA-III与高斯过程代理搜索围护结构方案，连接解析计算、标准模型和EnergyPlus/Radiance三层校验；三个气候案例的789个Pareto方案进入外部模拟比较。

- **[2026-09-23] [Generative Residential Floor Plan Design Integrating Energy Performance Evaluation and Spatial-Functional Constraints](https://doi.org/10.59717/ipj.energy-use.2026.100068)** · *Energy Use*

  [Paper](https://doi.org/10.59717/ipj.energy-use.2026.100068)

  以DesignFD、PDE、GreenPD与GreenFlow连接能耗标签、快速评价和约束生成，使性能反馈进入住宅布局探索。

- **[2026-09] [Hierarchical graph representation and interpretable operational carbon emission assessment of residential spatial layouts using Graph Residual Fusion Network: An automated design support framework](https://doi.org/10.1016/j.aei.2026.104723)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104723)

  以层次空间图与Graph Residual Fusion Network表达住宅布局，提供运行碳预测和早期可解释设计支持。

- **[2026-07-28] [A Physics-Informed Neural Operator for Thermal Ranking of Low-Cost Wall Materials in Hot-Dry Climates](https://arxiv.org/abs/2607.25668)** · *arXiv*

  [Paper](https://arxiv.org/abs/2607.25668) · [PDF](https://arxiv.org/pdf/2607.25668)

  Crank–Nicolson有限差分生成参考，FNO骨干的PINO学习参数到温度场映射，并用热方程损失约束算子。

- **[2026-06-15] [Predict the element instead of the sequence: ResNet surrogate method for very accurate predictions of hourly building energy](https://doi.org/10.1016/j.apenergy.2026.127739)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127739) · [Code](https://github.com/Florent-H/predict-element-instead-of-sequence)

  将近8小时天气、设计参数和时程小片段用于单小时预测，比较单天气及112天气训练、30未见天气测试。

- **[2026-06-01] [DemAEndGAN: Cross-modal hourly building energy demand prediction with autoencoders and generative adversarial networks](https://doi.org/10.1016/j.enbuild.2026.117334)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117334) · [Code](https://github.com/bnutr/demAEndGAN)

  几何VAE与条件GAN把含城市语境的轴测图像映射为逐时随机需求，并支持视觉属性潜空间探索。

- **[2026-06] [RCBldGH: Integrating enhanced RC thermal networks to parametric modeling and design for rapid building energy simulation and optimization](https://doi.org/10.1016/j.eswa.2026.131969)** · *Expert Systems with Applications*

  [Paper](https://doi.org/10.1016/j.eswa.2026.131969) · [Project](https://github.com/andersonspy/RCBldRH)

  将7R1C热网络、逐时太阳辐射和遮挡计算接入Grasshopper几何、热区参数映射及形体优化。

- **[2026-04] [A scalable probabilistic meta-model framework for accelerating Monte Carlo-based thermal performance analysis of small-to-medium-sized commercial buildings in six European regions under climate uncertainty](https://doi.org/10.1016/j.jobe.2026.115881)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115881)

  结合拉丁超立方、贝叶斯优化和树集成，以700个MC基准样本支持大规模代理抽样及分位数收敛分析。

- **[2026-03-15] [Surrogate model evaluation and building energy benchmarking for commercial buildings](https://doi.org/10.1016/j.enbuild.2026.117033)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117033)

  以OpenStudio/EnergyPlus生成效率参数样本，用含交互项的多项式Ridge与过滤、变换及分段点改善代理。

- **[2026-03] [AI-empowered prediction of office building energy use from single-view conceptual images for early-stage design](https://doi.org/10.1016/j.apenergy.2025.127289)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127289)

  ArchEnergy先从概念图恢复三维表示，再用体素3D-CNN结合掩码自编码和对比学习预测能耗。

- **[2026-02-01] [A graph neural network-enhanced surrogate model for rapid optimization of carbon-efficient building thermal insulation systems](https://doi.org/10.1016/j.jobe.2026.115234)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115234)

  把房间及保温材料组织为图，学习快速代理，在保温系统优化中同时考虑运行与材料碳代价。

- **[2025-12] [AI-empowered rapid energy feedback in early design: Impacts on performance, aesthetics, and knowledge development](https://doi.org/10.1016/j.enbuild.2025.116572)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116572)

  48名建筑研究生先无工具、再使用MOOSAS完成设计；摘要报告平均EUI降低11.1%，美学评分降低约3%。

- **[2023] [How real-time energy feedback influences energy-efficiency and aesthetics of architecture design and judgement of architects: two design experiments](https://doi.org/10.26868/25222708.2023.1352)** · *Building Simulation 2023 · IBPSA*

  [Paper](https://doi.org/10.26868/25222708.2023.1352)

  用MOOSAS比较提供能耗反馈前后的设计过程、结果及相互评分，展示快速性能反馈的设计价值和权衡。

- **[2021-12] [Multi-objective building design optimization considering the effects of long-term climate change](https://doi.org/10.1016/j.jobe.2021.102904)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2021.102904)

  以morphing生成未来天气，结合模拟数据库、代理模型与多目标优化，比较RCP4.5和8.5下的设计。

- **[2018-07-13] [Component-based machine learning for performance prediction in building design](https://doi.org/10.1016/j.apenergy.2018.07.011)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2018.07.011)

  将整楼拆为墙窗楼板屋顶等构件或热区，用参数化物理模拟训练组件代理，再组合到结构变化的设计中，研究相对整楼单模型的复用能力。

### 城市建模与生成

- **[2026-12] [Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling](https://doi.org/10.1016/j.apenergy.2026.128467)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.128467) · [Code](https://github.com/City-Syntax/hypercube)

  将GIS轮廓、高度与用途转为立面分段，按几何、环境和功能特征选取代表性模拟单元，以物理模拟支撑城市存量能耗分析。巴黎3071栋与旧金山2161栋构成两种城市肌理的评价。

- **[2026-11-13] [DySENSE: Dynamic Spatiotemporal ENergy Synthesis and Emulation with Satellite Imagery](https://arxiv.org/abs/2611.17878)** · *arXiv*

  [Paper](https://arxiv.org/abs/2611.17878) · [PDF](https://arxiv.org/pdf/2611.17878) · [Project](https://huggingface.co/skl24/DySENSE) · [Code](https://github.com/kailaisun/DySENSE) · [Dataset](https://huggingface.co/datasets/skl24/MUSE2)

  用独立Energy VAE与U-ViT联合去噪影像/能耗，固定影像潜变量并改变月度/气候提示生成动态类别图，扩展年度SENSE路线。

- **[2026-11-01] [Development of the automatic thermal zoning methods to support urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.118143)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118143)

  像素算法处理含内部孔洞的建筑轮廓并移除过窄核心区，分别对照日光控制和楼层倍率。

- **[2026-10-15] [Temporal graph convolutional networks with morphological adjacency matrix: microclimate prediction for building energy modeling](https://doi.org/10.1016/j.enbuild.2026.118051)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118051)

  将空间坐标和城市形态组成邻接矩阵，用时序图卷积组织跨站点微气候信息，并对照单站/多站GRU。

- **[2026-10-15] [An AI-augmented urban building energy Modeling framework integrating physics-based simulation, machine learning, and computer vision: The CityEnerTwin UBEM module](https://doi.org/10.1016/j.enbuild.2026.117984)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117984)

  CityEnerTwin以模块化流程连接视觉立面语义、本地原型、物理模拟与预测代理，面向城市情景分析。

- **[2026-10-11] [From optimization to generation: A machine learning and morphology-constrained GAN framework for improving energy and thermal performance in residential clusters](https://doi.org/10.1016/j.scs.2026.108004)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.108004)

  以五种气候区的5466个楼群样本训练性能代理并作SHAP分析，经NSGA-II与形态约束MCGAN把优化参数转为空间方案。武汉案例生成1211个候选、识别161个Pareto方案，并作重新模拟与等权TOPSIS评价。

- **[2026-10-01] [AutoBEM: A scalable framework for nationwide building energy simulation and retrofit evaluation in the United States](https://doi.org/10.1016/j.scs.2026.107700)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107700) · [Dataset](https://doi.org/10.15485/2283980)

  AutoBEM结合GIS几何、原型假设、OpenStudio/EnergyPlus及HPC生成全国建筑分辨率模型，论文报告122.9M栋/97.8%存量，并支持151项节能措施及TMY/fTMY情景评估。

- **[2026-10-01] [Implications of geometry simplification in dynamic building energy modeling: Comparative analysis of detailed and simplified geometries](https://doi.org/10.1016/j.enbuild.2026.117839)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117839)

  比较详细几何与简化几何的动态模拟，分别定位热区负荷和整楼能耗的偏差。

- **[2026-09-15] [Automated urban energy assessment: From thermal flyover to AI-driven retrofit prioritization for sustainable cities](https://doi.org/10.1016/j.scs.2026.107589)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107589)

  Thermal-SAM从中波红外航测提取建筑块与环带特征，结合EPC数据组织城市改造筛查；将热影像与EPC的高差异尾部作为诊断对象，衔接后续现场审计。

- **[2026-08-01] [A simulation-informed data-driven thermal zoning automation framework for urban building energy modeling with applications to community-scale and archetype-based modeling](https://doi.org/10.1016/j.enbuild.2026.117630)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117630)

  以模拟的固有室温时序进行K-medoids和层次聚类，识别热行为相近空间，再用实测能耗评价UBEM。

- **[2026-08-01] [Microclimate-integrated urban building energy modeling (MUBEM): Spatiotemporal analysis of climate-driven energy use in Shanghai and Singapore](https://doi.org/10.1016/j.buildenv.2026.114749)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114749)

  融合建筑模拟、多源地理数据和WRF邻里天气下尺度，比较双城局部气候引起的用能差异。

- **[2026-07-15] [High-resolution spatiotemporal urban building energy modeling for sustainable cities: An LCZ-scale clustering-based archetype bottom-up approach](https://doi.org/10.1016/j.buildenv.2026.114716)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2026.114716)

  在每个LCZ尺度街区重复聚类，扩展原型多样性，结合UWG本地气候和邻楼遮挡，并以面积加权聚合。

- **[2026-07-01] [Automated urban archetypes: Integrating urban morphology and topology for scalable urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117504)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117504)

  以建筑节点、几何/类型元数据和空间关系图学习城市原型，将4170街区归为4组以减少模拟调用。

- **[2026-07] [A scalable, automatic, and evolutionary algorithm for calibrating urban building energy models](https://doi.org/10.1016/j.scs.2026.107428)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107428)

  以CMA-ES/HDE在CitySim中校准单楼及聚合建筑组，再用逐楼参数范围引导组合尺度的校准。

- **[2026-05-18] [SENSE: Satellite-based ENergy Synthesis for Sustainable Environment](https://doi.org/10.1145/3770855.3819041)** · *KDD 2026 — AI for Sciences*

  [Paper](https://doi.org/10.1145/3770855.3819041) · [PDF](https://arxiv.org/pdf/2605.18101) · [Project](https://huggingface.co/skl24/SENSE) · [Code](https://github.com/kailaisun/GenAI4Urban-Energy) · [Dataset](https://huggingface.co/datasets/skl24/MUSE)

  以道路/密度条件扩散生成卫星图，利用潜特征解码高度和年度能耗类别；MUSE四城对齐数据支持少标签合成增强。

- **[2026-05-01] [Urban-scale estimation of window-to-wall ratio from street view imagery via computer vision for improved building energy modeling](https://doi.org/10.1016/j.apenergy.2026.127549)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2026.127549)

  从街景图像自动估计窗墙比并输入UBEM，以小规模人工标注和能耗模型变化共同评价。

- **[2026-04] [Overcoming data scarcity by a probabilistic approach to consider future retrofit rates in urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117168)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117168)

  以概率原型方法把未来改造比例分配到具体建筑，形成可用于自底向上UBEM的存量变化情景。

- **[2026-04] [Voxel Shader – An efficient shadow calculation approach for urban building energy modeling](https://doi.org/10.1016/j.enbuild.2026.117135)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117135)

  以分层体素和并行光线步进处理多种城市几何输入，减少均匀网格内存及逐三角体素化成本。

- **[2026-03-15] [Calibration of urban building energy model using smart meter data for district peak load prediction](https://doi.org/10.1016/j.apenergy.2025.127348)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127348)

  整合输入信息并以逐小时AMI模式校准CityBES，使用另一年数据验证夏季峰值与需求灵活性分析。

- **[2026-03-01] [A scalable and efficient framework for city-scale building energy modeling with microclimate considerations](https://doi.org/10.1016/j.scs.2026.107187)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107187)

  以街区为组织单元将UWG微气候、邻楼遮挡与城市能耗模拟结合，对照原TMY及修正天气。

- **[2026-02-15] [Incorporating localized weather station data for microclimate-integrated urban building energy modeling: A campus-scale decarbonization study](https://doi.org/10.1016/j.buildenv.2025.114150)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114150)

  把高分辨率气象站观测融入校园UBEM，对照TMY、距离加权及考虑高度和密度的天气分配。

- **[2026-02-01] [Quantifying urban building shading effect for data-driven building energy modeling](https://doi.org/10.1016/j.buildenv.2025.114011)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.114011)

  比较朝向和时间聚合的建筑遮挡指标，检验其在仅建筑属性与天气输入下的预测贡献。

- **[2026-01-15] [Synthetic data generation and energy consumption prediction in district building energy modeling](https://doi.org/10.1016/j.enbuild.2025.116716)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116716)

  用月度计量校准动态区域模型，再以生成的逐时序列、建筑属性和当地天气训练统计预测模型。

- **[2026-01-15] [Diverse occupant behaviour and urban building heterogeneity to enhance urban building energy modelling](https://doi.org/10.1016/j.enbuild.2025.116721)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2025.116721)

  DOB-HUBS在不同建筑群中纳入行为多样性，研究开窗等行为的季节效应与未来容量电价下的响应情景。

- **[2026-01] [Balancing effects of uncertain parameters on the accuracy and stability of urban building energy modeling](https://doi.org/10.1016/j.buildenv.2025.113886)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2025.113886)

  由EPC、人口调查和位置服务构造围护、HVAC效率、占用及照明的概率输入，比较联合不确定性对城市和逐楼误差的影响。

- **[2022-01] [A method for using street view imagery to auto-extract window-to-wall ratios and its relevance for urban-level daylighting and energy simulations](https://doi.org/10.1016/j.buildenv.2021.108108)** · *Building and Environment*

  [Paper](https://doi.org/10.1016/j.buildenv.2021.108108)

  从街景提取立面开口，并比较逐楼窗墙比和统一40%假设对城市能耗、采光与改造排序的影响。

- **[2019-12] [A multi-layer approach for estimating the energy use intensity on an urban scale](https://doi.org/10.1016/j.cities.2019.102467)** · *Cities*

  [Paper](https://doi.org/10.1016/j.cities.2019.102467)

  用三维城市模型、功能/年代/运行时程多层模板及动态热模拟构建自下而上的城市EUI与总能耗映射，支持改造和规划场景分析。

### 数据与模拟工具

- **[2026-12-01] [Prototype building energy modeling method with customized geometry and hierarchical parameter configuration](https://doi.org/10.1016/j.enbuild.2026.118240)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118240)

  AutoBPS-Custom从CAD或简化平面提取闭合空间，按建筑—楼层—空间继承参数，允许空间类型覆盖高层设定。

- **[2026-11-15] [A nonparametric least squares method for flexible modeling and benchmarking of energy performance in school buildings](https://doi.org/10.1016/j.enbuild.2026.118185)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118185)

  以凹凸函数之和表示非单调及混合曲率关系，给出有限维二次规划与两种正则NLS形式。

- **[2026-10-15] [Diagnosing peer-group misfit in registry-based urban building energy benchmarks](https://doi.org/10.1016/j.scs.2026.107903)** · *Sustainable Cities and Society*

  [Paper](https://doi.org/10.1016/j.scs.2026.107903)

  将年度基准结构、持续负荷组成和季节响应时间作为不同诊断视角，识别用途标签内反复出现的异质性。

- **[2026-10-05] [DELFT-UBEM: An automated database-driven pipeline for district-scale building energy modeling, demonstrated on Dutch district retrofit](https://doi.org/10.1016/j.enbuild.2026.118345)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.118345) · [Project](https://delftaubem.com/)

  以查找表把楼龄、用途和能效标签映射为物理参数，串联登记数据、几何、IDF生产、模拟及情景分析。

- **[2026-10] [CUBE: An open-source calculator for urban building energy enabling city-scale modeling and batch simulation](https://doi.org/10.1016/j.enbuild.2026.117969)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117969) · [Code](https://zenodo.org/records/20426697)

  六项集成工具连接数据融合、几何简化与拓扑修复、物理模型生成、并行模拟和空间可视化。

- **[2026-09] [A data-driven iterative digital twin framework for dynamic building energy performance: Integrating virtual sensing and anomaly diagnosis](https://doi.org/10.1016/j.enbuild.2026.117763)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117763)

  STAR以房间、设备、墙体和传感节点构成时空异构图，将感知、诊断、优化与数据更新连成迭代流程。

- **[2026-08-07] [ArchEGraph: A Large-Scale Graph Dataset for Geometry-Topology-Physics Aligned Building Energy Modeling](https://arxiv.org/abs/2608.06772)** · *arXiv*

  [Paper](https://arxiv.org/abs/2608.06772) · [PDF](https://arxiv.org/pdf/2608.06772)

  以异构图对齐几何、拓扑、天气与热区负荷，含5481栋办公建筑和49326个建筑—天气模拟案例，定义M2G和G2E任务。

- **[2026-08] [Automating the interpretation of building energy simulations: A visual analytics workflow with BEPVis](https://doi.org/10.1016/j.enbuild.2026.117624)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117624) · [Code](https://github.com/Vera-Piazzini/BEPVisTool)

  BEPVis自动读取模拟输出并组织热平衡、能耗与舒适图表，以控制案例和专家比较评价分析支持。

- **[2026-07] [Bench2X: A two-stage explainable AI framework for building end-use energy benchmarking](https://doi.org/10.1016/j.aei.2026.104529)** · *Advanced Engineering Informatics*

  [Paper](https://doi.org/10.1016/j.aei.2026.104529)

  先结合天气等信息聚类建筑，再以集成模型预测各终端用能，比较分组方法和任务依赖结构。

- **[2026-06-01] [RESCAST-100K: A Comprehensive Dataset for Cross-Domain Residential Load and Indoor Temperature Forecasting](https://neurips.cc/virtual/2026/poster/139420)** · *NeurIPS 2026 Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139420) · [PDF](https://arxiv.org/pdf/2606.02852) · [Code](https://github.com/jdhruva03/RESCAST-100K) · [Dataset](https://github.com/jdhruva03/RESCAST-100K)

  用约10万美国住宅的15分钟模拟序列与五个真实数据源，比较总负荷、HVAC负荷、室温的领域迁移及缺失协变量问题。

- **[2026-06] [Physics vs structure: A systematic benchmark of learning strategies for multi-zone building thermal dynamics](https://doi.org/10.1016/j.enbuild.2026.117472)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/j.enbuild.2026.117472)

  在高保真多热区商业建筑仿真器上比较线性状态空间、MLP、神经状态空间、神经ODE和PCNN；交叉改变数据量与热区耦合，评价短期、长期预测和计算成本。

- **[2026-05-28] [BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control](https://doi.org/10.1145/3765611.3815432)** · *ACM Sustainability Week 2026*

  [Paper](https://doi.org/10.1145/3765611.3815432) · [PDF](https://arxiv.org/pdf/2605.29849) · [Code](https://github.com/felixmkoch/buildyn)

  以FMU包装器和BuilDyn类组织建筑采样、控制输入与可配置激励，walker策略在指定间隔探索状态—动作空间。

- **[2026-05] [Semi-automated reconstruction and editing of building energy models from vector floor plans](https://doi.org/10.1016/j.autcon.2026.106882)** · *Automation in Construction*

  [Paper](https://doi.org/10.1016/j.autcon.2026.106882)

  通过墙线延伸、空间闭合和结构化拓扑中间层重建gbXML，并以语言指令编辑几何和运行属性。

- **[2026-04] [Satellite and digital image processing (SDIP) framework for enhancing community building energy model (CBEM) inputs](https://doi.org/10.1016/j.jobe.2026.115830)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115830)

  结合卫星影像、数字照片处理与机器学习，获取社区能耗模型所需的建筑轮廓、窗墙比和制冷空间比例。

- **[2026-03-15] [BIM geometric error detection for building energy model generation](https://doi.org/10.1016/j.jobe.2026.115667)** · *Journal of Building Engineering*

  [Paper](https://doi.org/10.1016/j.jobe.2026.115667)

  以计算实体几何形式化三类仿真关键错误，设计对应检测算法，并将问题导出到行业协作格式，减少BEM生成中无关几何问题的修正负担。

- **[2026-02-18] [BEMEval-Doc2Schema: Benchmarking Large Language Models for Structured Data Extraction in Building Energy Modeling](https://arxiv.org/abs/2602.16926)** · *arXiv*

  [Paper](https://arxiv.org/abs/2602.16926) · [PDF](https://arxiv.org/pdf/2602.16926)

  以KVOR衡量结构字段与参考键值的重合，比较零样本、少样本提示及EPC/HPXML两种复杂度的模式。

- **[2025-12-03] [Automating HVAC enrichment in building energy models from imperfect BIM data through topology completeness validation](https://doi.org/10.1016/j.apenergy.2025.127171)** · *Applied Energy*

  [Paper](https://doi.org/10.1016/j.apenergy.2025.127171)

  以本体/知识图表示设备与连接，利用Terminal-Zone、Air Loops、Water Loops分层规则验证完整性，再以查询映射生成Ideal Load、Partial Match与Perfect Match三档模型。

- **[2024-10-02] [The Smart Buildings Control Suite: A Diverse Open Source Benchmark to Evaluate and Scale HVAC Control Policies for Sustainability](https://neurips.cc/virtual/2026/poster/139484)** · *NeurIPS 2026 Evaluations and Datasets*

  [Paper](https://neurips.cc/virtual/2026/poster/139484) · [PDF](https://arxiv.org/pdf/2410.03756) · [Project](https://smart-buildings-control-suite.github.io/) · [Code](https://github.com/google/sbsim) · [Dataset](https://www.tensorflow.org/datasets/catalog/smart_buildings)

  将11栋商业建筑六年的运行数据、轻量模拟器与模块化物理引导神经模型组成可交互HVAC基准。

- **[2023-06-30] [BuildingsBench: A Large-Scale Dataset of 900K Buildings and Benchmark for Short-Term Load Forecasting](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html)** · *NeurIPS 2023 Datasets and Benchmarks*

  [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [PDF](https://arxiv.org/pdf/2307.00142) · [Project](https://natlabrockies.github.io/BuildingsBench/) · [Code](https://github.com/NatLabRockies/BuildingsBench) · [Dataset](https://data.openei.org/submissions/5859)

  以90万模拟建筑进行预训练，并用7个开放数据源、超过1900栋真实建筑评价零样本负荷预测和微调迁移。


[![为住宅建筑保留独立的规模曲线](assets/figures/buildingsbench-2023-fig-07.png)](assets/figures/buildingsbench-2023-fig-07.png)

**为住宅建筑保留独立的规模曲线。** 住宅四面板沿用源楼规模、参数规模、NRMSE与RPS，并保留中位数的95%分层bootstrap区间。与商业结果联合解读时，分别报告楼型、测试建筑和负荷波动。

图7 · Patrick Emami et al. · [Paper](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2023-01-23] [Utilizing domain knowledge: Robust machine learning for building energy performance prediction with small, inconsistent datasets](https://doi.org/10.1016/j.knosys.2024.111774)** · *Knowledge-Based Systems*

  [Paper](https://doi.org/10.1016/j.knosys.2024.111774) · [PDF](https://arxiv.org/pdf/2302.10784) · [Code](https://github.com/chenxiachan/Component_based_Machine_Learning) · [Dataset](https://data.mendeley.com/datasets/fctghwx3r9/2)

  把建筑构件和热区语义嵌入组合式模型组织，在稀疏/不一致输入下复用子模型；作者以盒状训练和多类形状测试比较整楼模型。

- **[2021] [Building optimization testing framework (BOPTEST) for simulation-based benchmarking of control strategies in buildings](https://doi.org/10.1080/19401493.2021.1986574)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2021.1986574) · [Code](https://github.com/ibpsa/project1-boptest)

  以标准模型、边界条件、控制API和KPI组织建筑控制策略的可比较测试。

- **[2020-06-03] [The Building Data Genome Project 2, energy meter data from the ASHRAE Great Energy Predictor III competition](https://doi.org/10.1038/s41597-020-00712-x)** · *Scientific Data*

  [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [PDF](https://arxiv.org/pdf/2006.02273) · [Code](https://github.com/buds-lab/building-data-genome-project-2) · [Dataset](https://github.com/buds-lab/building-data-genome-project-2/tree/master/data)

  提供1636栋非住宅、3053个表计的2016–2017逐时实测数据，并配建筑元数据、天气和清洗说明。


[![按表计类型保留数据质量标记](assets/figures/building-data-genome-2-2020-fig-04.jpg)](assets/figures/building-data-genome-2-2020-fig-04.jpg)

**按表计类型保留数据质量标记。** 各类表计分别展示缺测、零值、异常和有效数据，色标表示质量类别。保留清理规则与清理前后覆盖，可以把训练输入和实际运行资料对应起来。

图4 · Clayton Miller et al. · [Paper](https://doi.org/10.1038/s41597-020-00712-x) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2013-03-13] [Modelica Buildings library](https://doi.org/10.1080/19401493.2013.765506)** · *Journal of Building Performance Simulation*

  [Paper](https://doi.org/10.1080/19401493.2013.765506) · [Code](https://github.com/lbl-srg/modelica-buildings)

  提供基于方程的开源Modelica组件库，连接HVAC、多热区传热、气流、协同仿真和实时交换。

- **[2001-04] [EnergyPlus: creating a new-generation building energy simulation program](https://doi.org/10.1016/s0378-7788(00)00114-6)** · *Energy and Buildings*

  [Paper](https://doi.org/10.1016/s0378-7788(00)00114-6) · [Code](https://github.com/NatLabRockies/EnergyPlus)

  以热质平衡热区模拟和模块化系统建立EnergyPlus，为学习模型提供物理计算和数据标签基础。

