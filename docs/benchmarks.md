# 建筑能耗数据与评测口径

数据规模、可用输入与测试对象共同决定结论适用范围。下表用于选择任务，不把不同目标的误差列成同一排行榜。

| 资源 | 数据及目标 | 可支持的比较 | 使用边界 |
| --- | --- | --- | --- |
| [UCI Energy Efficiency / 原论文2012](https://archive.ics.uci.edu/dataset/242/energy+efficiency) | 12基础形体的768个模拟参数组合，8个静态特征，HL/CL | 小型静态设计负荷回归及算法入门比较 | 非768栋实测楼，无独立气候轴；[数据DOI](https://doi.org/10.24432/C51307)，CC BY4.0 |
| [BDG2，Scientific Data 2020](https://doi.org/10.1038/s41597-020-00712-x) | 非住宅多表计、逐时实测；配天气及元数据 | 整楼能耗预测、数据清洗、异常分析 | 多个表计可属于同一建筑；水量等通道不能直接按能耗相加；竞赛子集与全库范围分开 |
| [BuildingsBench，NeurIPS 2023 D&B](https://papers.nips.cc/paper_files/paper/2023/hash/3f17bf868966df01ca125e5bbc9ee24e-Abstract-Datasets_and_Benchmarks.html) | Buildings-900K模拟预训练，真实建筑零样本/微调评测 | 仿真预训练能否迁移至真实负荷序列 | 预训练和评测集合分开，住宅与商业楼分别报告；[OEDI数据入口](https://data.openei.org/submissions/5859) |
| [RESCAST-100K，NeurIPS 2026 E&D](https://arxiv.org/html/2606.02852v1) | 住宅模拟与真实数据源；总负荷、HVAC负荷、室温 | 特定领域留出、缺失输入与sim-to-real | 既有实验分别实例化三个目标，不把多目标数据误写为已验证联合预测器 |
| [Smart Buildings Control Suite，NeurIPS 2026 E&D](https://arxiv.org/html/2410.03756v3) | 商业楼运行数据、校准模拟器、交互控制 | 回放预测保真度与模拟闭环策略 | 校准温度误差与部署节能分开；辅助控制基准 |

## 设计与校准实验补充

| 研究 | 主要可计算量 | 额外验证需要说明 |
| --- | --- | --- |
| [MOBO-Envelope，2026](https://doi.org/10.1016/j.buildenv.2026.115340) | 搜索层围护U值等目标；高保真层整楼EUI等量 | 代理随机测试与优化后候选测试分开；按高保真目标重判Pareto前沿 |
| [模式校准，2016](https://doi.org/10.1016/j.apenergy.2015.12.026) | 月电力及燃气模拟与账单偏差 | 月量一致不足以单独证明逐时负荷、峰值、室温响应或参数唯一性 |
| [Image2Sim/GAXGBoost，2025](https://doi.org/10.1016/j.autcon.2025.106556) | 图像到模拟几何与房间性能反馈 | 先分离几何转换失败、模拟失败和代理误差；连接平面与能耗建模 |

## 建议随结果共同公布的最小信息

- **对象划分**：公开building_id/site_id与时间区间；说明同一建筑的表计是否跨集合、是否共享气候或运行制度。
- **输入可得性**：区分实测未来天气、天气预报与事先约定时程；说明测试时是否使用实际不可提前获得的信号。
- **学习预算**：分别报告零样本、少量目标域适配和全部目标域训练；固定训练时长、调参预算与早停来源。
- **误差含义**：注明单位、归一化分母、每楼平均还是按体量加权；峰值/极端工况与年度累计量分别报告。
- **数据处理**：记录原始/清洗版本、缺失和异常处理；先划分，再仅由训练集合拟合处理参数。

这些比较按任务差异组织研究设计。[AEI 2026流程研究](https://doi.org/10.1016/j.aei.2026.104579)提供直接相关的标准化研究入口；按研究的数据准备、训练与评价三阶段组织对照。

## UCI基准的三种泛化问题

| 问题 | 建议划分 | 可支持的结论 |
| --- | --- | --- |
| 同一参数化设计空间的插值 | 随机行留出，公开种子与预处理 | 固定模拟分布内的预测能力 |
| 未见基础形体 | 根据原形体ID或公开的几何分组规则留出 | 固定模拟条件下的形体迁移 |
| 未见气候或实际占用行为 | 原表不足以直接构造，需要新增数据 | 有独立测试域后才能评价气候/行为迁移 |

以上为实验设计建议，不是原论文已完成这些全部对照的声明。

## 新增四刊中的三种评价边界

| 研究 | 对象与协议 | 应保留的区别 |
| --- | --- | --- |
| [BEPP，JBE2026](https://doi.org/10.1016/j.jobe.2026.117046) | 15栋训练、异站点5栋测试；24–336小时；受控异常/缺失 | 原始真实故障与注入实验、MSE与RMSE、清洗与骨干收益分别记录；数值比较需统一缩放和单位 |
| [热航测/EPC，SCS2026](https://doi.org/10.1016/j.scs.2026.107589) | EPC派生EUI的筛选集回归及未过滤尾部诊断 | EPC标签与表计实测、常规回归与异常分诊、无泄漏特征与含能耗代理的上界分开 |
| [Hypercube，Applied Energy2026](https://doi.org/10.1016/j.apenergy.2026.128467) | 自适应代表单元/物理模拟，巴黎及旧金山验证 | 城区总量与逐栋误差、代表性压缩与新城市泛化、局部计算和端到端时间分别检验 |

[可检验对照设计](evidence.md)给出进一步验证方式。

## 组合、空间转换与文献统计的评价单位

| 来源 | 评价单位 | 易混淆之处 |
| --- | --- | --- |
| [CBML2018](https://doi.org/10.1016/j.apenergy.2018.07.011) | 组件训练及结构变化后的组合测试 | 熟悉构件的新组合不等于新构件/新气候；组件验证与整楼验证分开 |
| [MCGAN楼群2026](https://doi.org/10.1016/j.scs.2026.108004) | 五气候区5466模型；武汉1211候选/161 Pareto解 | 参数、生成几何和重新模拟指标分开；等权TOPSIS不是全部目标全面改善 |
| [Cities2019](https://doi.org/10.1016/j.cities.2019.102467) | 三维城市模型、多层存量模板与动态模拟 | 基础物理建模不是AI；逐时输出不等于逐栋实测验证 |
| [UBEM综述2026](https://doi.org/10.1016/j.scs.2026.107665) | 103研究、18项同时报告精度/效率 | 文献跨研究相关不是统一模型对照，纳入文献截至2024 |
| [ML综述2025](https://doi.org/10.1016/j.jobe.2025.112295) | 431文献，2012–2023 | 计量聚类不是预测任务性能排名，不覆盖后续两三年的模型 |

## 建模接口与可控模拟中的验证层次

| 来源 | 验证对象 | 需单列的口径 |
| --- | --- | --- |
| [HVAC富集2026](https://doi.org/10.1016/j.apenergy.2025.127171) | 不同拓扑完整度的模拟模型、单楼账单比较 | 拓扑完整与参数/运行真实性，规则检查与能耗验证 |
| [IFC几何检测2026](https://doi.org/10.1016/j.jobe.2026.115667) | 三类仿真关键几何错误/住宅模型 | 检出与修复、协作导出与能耗精度分别评价 |
| [因果图Seq2Seq2026](https://doi.org/10.1016/j.apenergy.2026.127998) | BOPTEST v0.9.0模拟工况与OOD预测 | 观测关系、受控干预、跨案例/实楼迁移及代码开放分别核实 |
| [AutoBEM2026](https://doi.org/10.1016/j.scs.2026.107700) | 全国生成模型与改造/气候场景 | 模型覆盖不等于实测覆盖；MAv1/MAv2、楼型/城区/逐栋结果分开 |

## 跨楼适应与零样本预测分开

| 方法 | 目标域信息 | 比较时应固定 |
| --- | --- | --- |
| [CNN–Transformer迁移，JBE2026](https://doi.org/10.1016/j.jobe.2025.114695) | 比较源/目标数据量，案例12月源/2月目标较优，五种迁移策略 | 目标标签预算、覆盖季节、冻结/微调范围；0.670为最高迁移改善率口径 |
| [CFTR，ENB2026](https://doi.org/10.1016/j.enbuild.2026.117530) | 五楼校园逐楼留出，3%–10%目标时间前缀用于校准 | 前缀连续性、残差/归一化只在允许数据拟合，独立测试与源楼隔离 |

二者均不按零目标标签方法记数；百分比和月数需转为相同时间/工况预算后再比较，且同校园测试不替代跨城市验证。

## SENSE：生成与增强的两种评价协议

| 项目 | 口径 | 比较边界 |
| --- | --- | --- |
| [MUSE论文数据](https://arxiv.org/html/2605.18101v1) | 四城2788个2km×2km瓦片，年度能耗类别图 | 瓦片不是独立建筑；四城覆盖不自动等于整城留出 |
| 类别与区域能耗 | 四类能耗含背景；NMBE/CVRMSE评价瓦片总量 | mIoU、逐栋连续值和小时峰值分别报告；不等物理守恒保证 |
| 原文4.3与4.4 | 前者全训练样本评价生成，后者20%真实训练预算评价增强 | 两种协议分开，不把全数据生成器混入少标签结论；分箱/预处理也须训练内拟合 |
| [当前MUSE资源](https://huggingface.co/datasets/skl24/MUSE) | 扩展资源含五城市文件及Carbon_labels | 扩展资源包含五城文件及碳标签；论文四城实验范围见对应数据版本 |

## DySENSE：空间单位、月度配对与改善分母

| 项目 | 原文/资源口径 | 阅读边界 |
| --- | --- | --- |
| [MUSE2论文](https://arxiv.org/html/2611.17878v1) | 四城2565个初筛瓦片；城市平衡后23880月度配对，12个月 | 初筛地块、平衡样本和独立建筑数分别计；100m标签再栅格化不等512像素独立实测 |
| 标签/划分 | 十类含背景；固定20%测试按瓦片隔离 | 月份配对不是独立地块；瓦片隔离与未见城/年分别评价 |
| 25%训练示例 | mIoU .3687→.4555，CVRMSE 33.58%→15.31% | mIoU增加.0868；CVRMSE下降18.27个百分点，不是18.3%节能 |
| [当前HF数据页](https://huggingface.co/datasets/skl24/MUSE2) | 资源显示25875行；论文样本配对数按其数据版本组织 | viewer行数不替代论文23880配对数 |


## 结构化研究协议

[JSON](../data/study-protocols.json) · [CSV](../data/study-protocols.csv)

按任务、输入输出、原始数量单位、来源标注、划分、泛化、泄漏、指标、基线、预算、版本、入口与许可组织。原文结果与建议比较分列；建筑、表计、时间点、滑窗及模拟抽样分别计量。


## 源域、目标域与决策协议

建筑、热区、表计、日期、模拟与模型组合分别计量；静态属性、发布天气、回顾观测和目标标签按可用性组织。

| 研究 | 输入与参照 | 规模单位 | 指标 |
| --- | --- | --- | --- |
| [A Model-Agnostic Correction Framework for Short-Term Building Load Forecasting](https://arxiv.org/abs/2610.31959) | 历史负荷、协变量与天气摘要; 9模拟AlphaBuilding/12ASU/10UCF | 31 building_cases; 3 source_datasets; 8 backbones; 4 horizons | MSE; MAE; R²; retrieval cost |
| [An End-to-end Building Load Forecasting Framework with Patch-based Information Fusion Network and Error-weighted Adaptive Loss](https://arxiv.org/abs/2604.13714) | 历史负荷及环境特征; 两组建筑负荷数据 | 2 datasets | MSE; MAE; RMSE; MAPE; R²; IA |
| [Thermal-GEMs: Generalized Models for Building Thermal Dynamics](https://doi.org/10.1145/3744256.3812565) | 多建筑历史与目标少量数据; 合成与实测 | 4 multisource_architectures; 16 source_count_regime_lower; 32 source_count_regime_upper; 1 source_history_years | MAE; source-count sensitivity; fine-tuning cost |
| [BuilDyn: Excitation-Driven Data Generation for Building Thermal Dynamics Modeling and Control](https://doi.org/10.1145/3765611.3815432) | FMU与激励配置; BuilDa/FMUs | 1 demonstration_buildings | State-space coverage; model forecasting; control performance |
| [A Physics-Informed Neural Operator for Thermal Ranking of Low-Cost Wall Materials in Hot-Dry Climates](https://arxiv.org/abs/2607.25668) | 材料及边界条件九参数; Crank–Nicolson周期日参考 | 5 materials; 9 parameters; 1500 periodic_day_solutions; 150 small_data_PINO_samples; 300 comparison_FNO_samples | Relative L2; peak inner-surface MAE(K); time lag(h); decrement factor; ranking |
| [BEMEval-Doc2Schema: Benchmarking Large Language Models for Structured Data Extraction in Building Energy Modeling](https://arxiv.org/abs/2602.16926) | 建筑文档与模式; HERSL100/NRELiUnit/NISTNZERTF | 3 source_collections; 2 LLM_variants | KVOR; schema depth; prompt regime |
| [Neural Parameter Estimation of RC Thermal Building Models for Model Predictive Control](https://arxiv.org/abs/2604.05904) | 源楼预训练和目标热记录; 模拟与真实楼宇 | 8 simulated_buildings; 3 measured_buildings; 2 RC_configurations | Prediction error; parameter estimation; MPC cost; compute |
| [Uncertainty-Aware Transfer Learning for Cross-Building Energy Forecasting: Toward Robust and Scalable District-Level Energy Management](https://arxiv.org/abs/2605.29733) | 源目标分项负荷; Aalborg教育楼/EMPA NEST | 1 source_buildings; 1 target_buildings; 4 freezing_strategies; 455 probe_trainable_parameters | TRI; PICP; interval width; error; target data budget |
| [Very Exciting: Zero-Shot Model Predictive Control of Buildings via Excitation-Based Generalized Transfer Learning Models](https://arxiv.org/abs/2609.12853) | 激励源运行轨迹; 模拟建筑 | 32 simulated_targets | MPC cost; violations; prediction error |
| [Toward a foundational thermal model for residential buildings](https://arxiv.org/abs/2605.01364) | 静态属性与动态输入; EnergyPlus/RESSTOCK CityLearn模拟 | 247 homes; 100 Texas_homes; 100 California_homes; 47 Vermont_homes; 3 climates; 5 control_modes | RMSE(°C); MAPE; control-mode transfer |
| [Machine Learning and Time-Series Foundation Models for Day-Ahead Electricity Forecasting in a University Building](https://arxiv.org/abs/2610.12638) | 历史小时电量、日历与回顾天气; 大学建筑小时计量 | 1 buildings; 57 test_days; 1368 test_hours | MAE(kWh); RMSE(kWh); MAPE; paired daily bootstrap; fitting/inference time |
| [Physics-Informed Global Model Development via Federated Learning for Indoor Temperature Prediction Toward Advanced Building Control](https://doi.org/10.1007/s44515-026-00031-z) | 本地热区数据与RC约束; 热区与留出客户端 | 4 target_zones | RMSE(°C); MAE(°C); one/multi-step error |


## 模拟、生成与迁移的评价单位

以下比较将研究单位与可用目标信息对齐，分别记录校准比例、样本数量、布局候选和预测时域。比较列描述可开展的研究设计。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [Hypercube: A hybrid physics-learning framework for rapid, robust urban building energy modeling](https://doi.org/10.1016/j.apenergy.2026.128467) | GIS轮廓、高度、用途与环境属性 → 逐栋及城区能耗、热特征与计算成本 | 3071 Paris buildings; 2161 San Francisco buildings | Building/district energy error; runtime | 评价同时记录逐栋误差、城区总量与计算时间；28倍加速对应论文的比较流程。迁移比较可逐项改变气候、街区形态和代表单元数量。 |
| [Multi-objective optimisation of building envelopes: A surrogate-assisted three-tier verification framework](https://doi.org/10.1016/j.buildenv.2026.115340) | 围护结构变量、材料、朝向及气候条件 → 多目标候选及分层物理评价 | 3 climate cases; 789 Pareto designs | Effective U-value; EUI; daylight; feasibility; hypervolume | 搜索层的等效U值、整楼EUI和采光指标分层报告。代理排序、可行性、超体积与外部模拟结果可共同刻画方案从搜索到物理校验的变化。 |
| [From optimization to generation: A machine learning and morphology-constrained GAN framework for improving energy and thermal performance in residential clusters](https://doi.org/10.1016/j.scs.2026.108004) | 楼群形态参数及气候条件 → 空间布局与四项性能评价 | 5466 cluster samples; 5 climate zones; 1211 Wuhan candidate layouts; 161 Wuhan Pareto solutions | EUI; SEGI; NEUI; OTCA; surrogate R2; TOPSIS | 研究单位为住宅楼群。EUI、太阳能发电强度、净能耗强度与室外热舒适自治率分别评价；代理精度、生成后的重新模拟和决策排序组成三个比较层。 |
| [Large language model-enhanced multimodal fusion for building energy consumption forecasting](https://doi.org/10.1016/j.engappai.2026.115920) | 能耗时序及文本元数据 → 建筑能耗预测 | 1 office buildings | MSE | 评价以单栋办公楼为单位。比较可固定基础预测器，分别改变元数据、文本编码器和路由模块，并用逐楼留出设置延展语义迁移分析。 |
| [Automated urban energy assessment: From thermal flyover to AI-driven retrofit prioritization for sustainable cities](https://doi.org/10.1016/j.scs.2026.107589) | 单次热航测、建筑空间特征和EPC属性 → EUI评价与热影像—EPC差异筛查 | 1190 filtered regression samples | EUI regression error; anomaly-ranking AUC | 主回归与异常筛查分开评价。剔除高EUI记录后的1190个样本用于主分析；异常尾部的AUC属于诊断排序，年度EUI回归与现场表计核验各自报告。 |
| [A cross-building few-shot energy load forecasting framework via transferable temporal learning and residual correction](https://doi.org/10.1016/j.enbuild.2026.117530) | 源楼负荷、物理运行特征及目标楼连续校准前缀 → 目标楼负荷预测及残差修正 | 5 campus buildings | RMSE; target calibration fraction | 目标校准比例为3%–10%。比较可固定同一连续前缀与源楼集合，分解基础迁移、小时—季节残差及集成权重的贡献，并分别测试新校园和新气候。 |
| [Rethinking keys in data-driven short-term building energy predictions: Towards standardized methods for data preparation, model training and evaluation](https://doi.org/10.1016/j.aei.2026.104579) | 32栋建筑实测时序及数据处理配置 → 24小时超前预测与流程比较 | 32 measured buildings; 8 research questions; 24 forecast horizon hours | Forecast error; ranking stability | 比较单位包括建筑、预测时域与完整分析流程。可固定建筑留出与测试日期，再逐项改变填补、归一化、训练规模和误差汇总方式，观察方法排序的稳定性。 |
| [Physics vs structure: A systematic benchmark of learning strategies for multi-zone building thermal dynamics](https://doi.org/10.1016/j.enbuild.2026.117472) | 多热区商业建筑仿真轨迹及数据预算 → 短期与长期热动态预测 | 5 model families | Short/long-horizon prediction error; runtime; physical consistency | 该建筑类型的多数测试中，解耦非线性模型取得较好的预测与分布外结果。比较可把物理一致性、耦合强度、数据预算和开发成本并列，形成场景化模型选择。 |
| [Warming up cold starts for building energy forecasting: Federated training with Bayesian regularization and expectation-maximization](https://doi.org/10.1016/j.eswa.2026.131658) | 分布式建筑负荷时序与客户端划分 → 参与及新客户端的负荷预测 |  | Per-building forecast error; communication; local training cost | 比较可明确目标楼的输入信息、标签预算和客户端划分，同时记录逐楼误差、通信与本地训练成本；数据访问规则与隐私机制分别描述。 |
| [Cross-building energy consumption forecasting with deep transfer learning](https://doi.org/10.1016/j.jobe.2025.114695) | 源楼时序及带标签的目标适应数据 → 适应后的目标楼能耗预测 | 5 transfer strategies; 12 source data months; 2 target data months | Forecast error; transfer improvement; adaptation budget | 案例包含12个月源数据与2个月目标数据。比较可联合报告目标标签量、可训练参数和逐楼误差；最高迁移改善率对应案例中的预测指标。 |


## 输入输出与独立比较单位

以下协议整理输入输出与评价设计。比较先固定数据、运行和计算预算，再改变具体机制。指标列给出评价量，比较列描述可开展的实验。

| 研究 | 输入→输出 | 规模与单位 | 指标 | 比较设计 |
| --- | --- | --- | --- | --- |
| [A graph-based Seq2Seq framework for causal discovery and out-of-distribution forecasting in building energy systems](https://doi.org/10.1016/j.apenergy.2026.127998) | 多变量运行时序、可控变量及BOPTEST工况 → 多步能耗轨迹及反事实情景 |  | Forecast error; regime-shift error; graph-learning runtime | 在BOPTEST v0.9.0生成的工况中固定历史长度与预测时域，分别改变图结构、编码器和控制分布。对照记录分布内误差、工况迁移误差与图学习计算成本。 |
| [AI-empowered prediction of office building energy use from single-view conceptual images for early-stage design](https://doi.org/10.1016/j.apenergy.2025.127289) | 办公建筑单视概念图及恢复的三维体素 → 早期办公建筑能耗预测 |  | Reconstruction error; energy prediction error; design ranking | 固定构造、HVAC与运行时程，分别评价三维恢复和能耗回归。按建筑形体及视角留出，比较体素表示、掩码预训练和对比学习的贡献，并记录概念图到性能排序的误差传播。 |
| [RCBldGH: Integrating enhanced RC thermal networks to parametric modeling and design for rapid building energy simulation and optimization](https://doi.org/10.1016/j.eswa.2026.131969) | Grasshopper几何、热区参数、逐时太阳辐射与遮挡 → 7R1C热网络负荷与形体优化评价 |  | Load correlation; load bias; design ranking; single-thread runtime | 在相同气候、热区和运行条件下对照RC计算与EnergyPlus。相关性、负荷偏差和方案排序共同报告；时间步长与单线程计算时间随结果列出，连接快速筛选和精细复算。 |
| [A Transferable and Interpretable CNN-Based Multimodal Framework Integrating Floor-Plan Images and Energy-Efficiency Features for Early-Stage Building Energy Modeling](https://doi.org/10.1016/j.aei.2026.105015) | 住宅平面图像与数值能效特征 → 建筑能耗回归与特征解释 |  | Energy prediction error; cross-city transfer; feature attribution | 按建筑和城市划分测试集，固定目标标签预算，比较图像、数值特征及两者融合。迁移精度与显著区域分析分别报告，设计变量变化再通过同条件模拟检查。 |
| [Semi-automated reconstruction and editing of building energy models from vector floor plans](https://doi.org/10.1016/j.autcon.2026.106882) | 矢量平面、人工竖向尺寸及语言编辑指令 → 空间拓扑、可编辑gbXML及模拟结果 |  | Geometry/topology accuracy; runnable-model rate; energy agreement; editing effort | 沿墙线识别、空间闭合、拓扑重建、gbXML运行和能耗比较逐层评价。编辑测试保持原始几何与运行属性的对应关系，同时记录人工输入数量、成功转换比例和错误修复成本。 |
| [Bench2X: A two-stage explainable AI framework for building end-use energy benchmarking](https://doi.org/10.1016/j.aei.2026.104529) | 建筑属性、天气及终端用能信息 → 分组后的终端用能基准 |  | End-use prediction error; group stability; benchmark ranking | 在训练分区内完成聚类和特征处理，再于独立建筑评价终端用能。对照分组粒度、集成预测与任务依赖结构，分别报告各终端误差、分组稳定性和对标排序。 |
| [Operational day-ahead load forecasting using graph-based data-driven urban building energy modeling](https://doi.org/10.1016/j.buildenv.2026.114384) | 校园多楼历史负荷及建筑关系图 → 逐楼次日负荷轨迹 |  | Building forecast error; district peak error; missing-data robustness | 共享时序骨干和训练预算，对照GCN、GAT、GraphSAGE及不同邻接。按单楼、多楼、连续缺失和极端天气分组，联合比较逐楼误差、城区峰值和缺失条件下的稳定性。 |
| [Component-wise similarity analysis and component-level transfer learning for building energy consumption prediction](https://doi.org/10.1016/j.enbuild.2026.118177) | 源楼及目标楼负荷、VMD频带与可用目标样本 → 分量迁移后的目标负荷预测 |  | Band-wise and total-load error; peak timing; adaptation budget | 将分量加权DTW源选择、长短时预测分支与微调策略逐项对照。固定目标标签时段及参数预算，分别记录各频带、完整负荷和峰值时刻的误差，观察源选择随季节的变化。 |
| [A simulation-informed data-driven thermal zoning automation framework for urban building energy modeling with applications to community-scale and archetype-based modeling](https://doi.org/10.1016/j.enbuild.2026.117630) | 空间固有室温模拟与建筑构造、运行条件 → 热响应分区及城市建筑能耗 |  | Zone count; building/district energy error; preprocessing and simulation runtime | 在相同构造和时程下比较K-medoids、层次聚类与几何分区。把预处理模拟计入预算，联合记录热区数量、逐楼计量误差、区域汇总误差和运行时间。 |
| [Urban-scale estimation of window-to-wall ratio from street view imagery via computer vision for improved building energy modeling](https://doi.org/10.1016/j.apenergy.2026.127549) | 街景立面图像及人工窗墙比标注 → 逐立面窗墙比与更新后的城市能耗 |  | Window-to-wall-ratio error; building energy error; retrofit ranking | 图像评价按遮挡、眩光和低对比分层，能耗评价同时保留全体建筑与改善子集。以相同原型和天气比较默认窗墙比、视觉估计及人工参考，并检查改造候选排序。 |
| [Machine learning-enhanced hybrid modeling approach for better identification of a building thermal network model and improved prediction](https://doi.org/10.1016/j.enbuild.2026.117285) | 实测校准模型生成的状态、输入和扰动序列 → 热网络辨识、扰动估计与温度预测 |  | Identification error; disturbance error; temperature error; rollout stability | 对模型结构、扰动预测器和选模检验做配对消融。记录已知模拟参数、温度残差和多步稳定性，并以独立运行时段检查扰动估计对预测及控制的贡献。 |
| [A scalable and efficient framework for city-scale building energy modeling with microclimate considerations](https://doi.org/10.1016/j.scs.2026.107187) | 街区形态、TMY、UWG修正天气与邻楼遮挡 → 街区及城市建筑能耗 |  | Weather-boundary change; block/city energy; runtime | 采用天气修正×邻楼遮挡的组合对照，并固定原型与运行参数。分别量化天气边界变化、街区负荷差异、城市汇总和计算成本，连接局地气候处理与城市建模选择。 |
| [CUBE: An open-source calculator for urban building energy enabling city-scale modeling and batch simulation](https://doi.org/10.1016/j.enbuild.2026.117969) | 多源城市存量、几何和空间属性 → 修复后的建筑模型、批量模拟与空间结果 |  | Runnable-model fraction; per-building time; throughput; meter agreement | 在数据融合、拓扑修复、模型生成与并行计算各阶段保留样本分母。模型运行比例、每栋处理时间、城市吞吐量与计量误差组成流程评价，按城市和输入完整度比较。 |
| [Physics-informed neural ordinary differential equations for multi-zone residential thermal modeling](https://doi.org/10.1016/j.enbuild.2025.116623) | 住宅恒温器观测、不等间隔时间戳及局地热输入 → 多区连续时间温度与输入归因 |  | Temperature prediction error; sampling robustness; rollout stability; response direction | 固定住宅与观测时长，对照采样间隔、物理掩码和局地输入。联合报告单步误差、多步稳定性及采暖和太阳得热的响应方向，再在共享控制器下比较动作结果。 |
| [Preventing parasitic learning in online identification of building RC thermal models: A stochastic-volatility Rao–Blackwellized particle filter](https://doi.org/10.1016/j.enbuild.2026.117997) | 半合成及实楼输入输出、RC状态和未测热增益 → 在线RC参数、状态与预测区间 |  | Parameter drift; input-output prediction error; interval score | 半合成五状态案例提供参数参考，实楼四状态案例提供输入输出检验。固定粒子数和观测预算，对照随机波动开关，比较参数漂移、预测误差及区间评分随热增益变化的响应。 |
| [TSDAM: A time-series domain adaptation model for building energy prediction under data scarcity](https://doi.org/10.1016/j.enbuild.2026.117017) | 源楼时序、天气及分档目标标签 → 目标建筑负荷预测 |  | Building-wise forecast error; target-label budget; adaptation cost | 按轻度、重度和极端少样本分别报告目标标签量。共享源楼划分，逐项对照多尺度时序、天气注意力与随机域适配器，以逐楼误差和适应成本绘制标签预算曲线。 |
| [DemAEndGAN: Cross-modal hourly building energy demand prediction with autoencoders and generative adversarial networks](https://doi.org/10.1016/j.enbuild.2026.117334) | 建筑轴测图像及城市语境 → 逐时随机需求与潜空间设计变化 |  | Hourly distribution agreement; peak demand; design ranking | 固定图像所对应的材料、系统和运行假设，对照几何VAE与条件生成模块。用独立模拟或计量评价逐时分布、峰值和设计排序，并按形体与城市语境留出。 |
| [Surrogate model evaluation and building energy benchmarking for commercial buildings](https://doi.org/10.1016/j.enbuild.2026.117033) | OpenStudio/EnergyPlus效率参数样本与气候 → 小型办公及条形商业建筑能耗基准 |  | Electricity/natural-gas prediction error; efficiency ranking | 按建筑类型、六种HVAC及电气/天然气终端分别评价。共享模拟样本和测试分区，比较交互项、变换、分段与正则化，联合考察代理误差和效率排序。 |
| [Understanding and improving building energy prediction via data characteristic analysis and adaptive training data reconstruction](https://doi.org/10.1016/j.enbuild.2026.117913) | 四类公共建筑负荷及训练期模式特征 → 重构训练集后的能耗预测及解释 |  | Forecast error by regime; training-set size; selection cost | 训练分区内拟合相似性、特征和算法选择，再按连续时段评价。分别报告过渡期及稳定运行期，比较固定训练集、相似性重构和自动选择的误差与样本成本。 |
| [Uncertainty-aware hybrid modeling for spatial thermal forecasting in historic buildings with incomplete structural information](https://doi.org/10.1016/j.jobe.2026.115231) | 历史建筑稀疏室温、空间关系与环境输入 → 空间多步温度预测与不确定性 |  | Temperature error; interval coverage and width; room-wise transfer | 以房间和连续时间留出比较图注意力、Bayesian LSTM及组合模型。按监测密度记录温度误差、区间宽度与覆盖率，并将主房间、扩展房间和新建筑作为逐级泛化测试。 |
| [Machine learning-based forecasting of campus building energy consumption under climate change scenarios: Toward sustainable energy management](https://doi.org/10.1016/j.engappai.2026.114240) | 单栋校园建筑历史负荷与SSP5-8.5天气情景 → 历史用电预测及2028–2048情景投影 |  | Historical forecast error; scenario sensitivity; peak change | 历史测试共享TPE调参预算，比较RF、MLP和LSTM。未来投影分别改变天气、运行时程与占用假设，联合报告基线拟合、情景敏感性和峰值变化，保持年份与情景标签。 |
| [Quantifying urban building shading effect for data-driven building energy modeling](https://doi.org/10.1016/j.buildenv.2025.114011) | 建筑属性、天气及按朝向和时间聚合的遮挡特征 → 建筑月度能耗预测 |  | Monthly energy error; shading-feature cost; density-wise transfer | 共享建筑、天气和模型，比较年均、朝向及细时间遮挡描述。按类型和密度留出，连接特征计算成本、月度误差和高密度街区收益，并对模拟与计量参考分别记录。 |
| [Temporal graph convolutional networks with morphological adjacency matrix: microclimate prediction for building energy modeling](https://doi.org/10.1016/j.enbuild.2026.118051) | 多站点天气、空间坐标及城市形态邻接 → 微气候时间序列与能耗边界条件 |  | Weather forecast error; extreme-period error; downstream load error | 以站点和连续时段隔离滑窗，比较单站GRU、多站GRU与形态图。分别评价天气误差、极端时段和下游建筑负荷，改变邻接构造以定位空间信息的贡献。 |
| [Building energy prediction under future climate scenarios: A Hybrid multi-scale graph–temporal framework with physics-based corrections](https://doi.org/10.1016/j.enbuild.2026.118271) | 历史负荷、特征关系图与未来天气及运行假设 → 分量负荷与物理修正后的未来能耗 |  | Historical load error; scenario range; peak ranking | 历史阶段按峰值和过渡期比较多尺度分解、特征图与BiLSTM。未来阶段逐项加入经验天气关系、热力和运行修正，记录不同假设下的能耗范围及峰值排序。 |
| [An AI-augmented urban building energy Modeling framework integrating physics-based simulation, machine learning, and computer vision: The CityEnerTwin UBEM module](https://doi.org/10.1016/j.enbuild.2026.117984) | 立面视觉语义、城市存量和本地原型 → 物理模拟、预测代理及城市情景结果 |  | Attribute accuracy; building/city energy error; module coverage; runtime | 沿视觉属性、原型映射、物理模拟和代理预测保留逐级误差。按城市和输入覆盖率比较模块组合，同时固定隐藏构造、系统及运行假设，报告逐栋与城市汇总结果。 |
| [Physics-informed neural networks with continuous-time thermal modelling for model predictive control of building energy systems in demand response](https://doi.org/10.1016/j.enbuild.2025.116864) | BOPTEST热泵系统观测、连续时间热方程与控制约束 → 温度预测与热泵MPC动作 |  | Temperature error; MPC cost; comfort violations | 交叉比较训练数据量和物理损失权重，统一MPC目标、约束与天气。分别记录单步/多步温度误差、典型/峰值时段费用和舒适违约，连接预测品质与闭环决策。 |
| [A nonparametric least squares method for flexible modeling and benchmarking of energy performance in school buildings](https://doi.org/10.1016/j.enbuild.2026.118185) | 学校建筑属性、运行条件及能耗 → 凹凸组合响应函数与能效基准 |  | Benchmark prediction error; extrapolation stability; ranking | 在共享学校分区下比较NLS-cave、NLS-vex和常规回归。固定正则选择预算，按样本量和属性范围评价误差、外推稳定性及对标排序，观察混合曲率的收益。 |
| [Diagnosing peer-group misfit in registry-based urban building energy benchmarks](https://doi.org/10.1016/j.scs.2026.107903) | 登记用途、年度能耗及月度负荷形状 → 同用途分组内的异质性诊断 |  | Within-group dispersion; year-to-year stability; benchmark ranking | 并列年度结构、持续负荷组成和季节响应三个视角，在独立年份检查重复出现的偏离。比较原用途分组与细化分组的稳定性、组内离散和对标排序，记录各组规模。 |
| [A data-driven iterative digital twin framework for dynamic building energy performance: Integrating virtual sensing and anomaly diagnosis](https://doi.org/10.1016/j.enbuild.2026.117763) | 房间、设备、墙体与传感节点的时空异构图 → 虚拟感知、异常诊断和迭代性能更新 |  | Sensing error; diagnosis performance; update cost; missing-data robustness | 分别评价感知、诊断、优化及更新环节，迭代过程按时间记录可用输入。GEP III三栋办公与实楼案例分列，人工缺失和真实传感故障分层比较，并记录误差与更新成本。 |
| [From physics to machine learning in forecasting thermal load of a district-heated residential building: Assessment of different methods and influence of input data](https://doi.org/10.1016/j.enbuild.2026.117435) | 区域供热住宅的天气、控制方式和热负荷 → 供热负荷预测与控制方式下的模型表现 |  | Heating-load forecast error; bias; control-regime transfer | 将2018–2021天气控制与2021–2024预测控制时段分列，比较校准EnergyPlus、NARX和等效温度模型。按时域、偏差及工况变化评价，并共享可用天气和调参预算。 |
| [A dynamic time warping-enhanced transfer learning framework for cooling load prediction in data-scarce buildings: a multi-building case study](https://doi.org/10.1016/j.enbuild.2026.117148) | 多楼冷负荷、运行特征及可用目标历史 → 源楼选择与目标冷负荷预测 |  | Cooling-load forecast error; source-selection stability; target-label budget | 在相同目标历史窗口内比较多维DTW源选择，固定微调标签和模型预算。LSTM与LightGBM分别设置同楼训练、迁移和源选择对照，报告逐楼误差及季节稳定性。 |
