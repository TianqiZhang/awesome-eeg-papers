# Awesome EEG Papers

面向 EEG 基础模型、脑电表征学习和相关评测方法的公开文献清单。涵盖自监督、多模态、通用模型迁移、评测与数据资源。各条目链接到原始论文或作者公开页面；简介只概括公开工作，不构成模型排名。部分工作为预印本，按原文版本及各自评测协议理解。

**更新：2027-01-02 · 117 条文献**

## 目录

- [EEG 与神经信号基础模型](#eeg-与神经信号基础模型)
- [潜空间预测与自监督](#潜空间预测与自监督)
- [多模态与语言语义](#多模态与语言语义)
- [基准评测与规模扩展](#基准评测与规模扩展)
- [表征分析与模型诊断](#表征分析与模型诊断)
- [下游适配与应用](#下游适配与应用)
- [数据集、质量控制与基线](#数据集质量控制与基线)
- [通用视觉与时序模型迁移](#通用视觉与时序模型迁移)

## EEG 与神经信号基础模型

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [BENDR](https://arxiv.org/abs/2101.12037) | 2021 | 对比式自监督与 Transformer；观察跨数据集迁移。 |  |
| [Neuro-GPT](https://arxiv.org/abs/2311.03764v4) | 2023/24 | 因果潜 token 预测；区分 Encoder 与全模型适配。 | [代码](https://github.com/wenhui0206/NeuroGPT) |
| [BIOT](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f6b30f3e2dd9cb53bbf2024402d02295-Abstract.html) | 2023 | 异构生理信号统一建模；跨数据集训练。 |  |
| [LaBraM](https://arxiv.org/abs/2405.18765) | 2024 | 离散神经频谱 tokenizer 提供掩码预测目标；下游直接接收波形片段。 | [代码](https://github.com/935963004/LaBraM) |
| [NeuroRVQ](https://arxiv.org/abs/2510.13068) | 2025/26 | 多尺度 RVQ、相位损失及同数据重训对照；独立模态模型。 | [代码](https://github.com/KonstantinosBarmpas/NeuroRVQ) |
| [NeurIPT](https://doi.org/10.52202/085713-5043) | 2025 | 单点编码、振幅分位遮挡、渐进专家与脑叶池化。 | [项目](https://zzzitaofang.github.io/projects/NeurIPT/) |
| [CodeBrain](https://arxiv.org/abs/2506.09110) | 2025/26 | 时频双词表与多尺度状态空间骨干。 |  |
| [EEGPT](https://proceedings.neurips.cc/paper_files/paper/2024/hash/4540d267eeec4e5dbd9dae9448f0b739-Abstract-Conference.html) | 2024 | 掩码潜表征对齐与波形重建；冻结读出含任务适配。 |  |
| [BrainGPT（旧名 EEGPT）](https://arxiv.org/abs/2410.19779) | 2024/25 | 单电极自回归预训练与监督共享图；区别于 NeurIPS 的 EEGPT。 |  |
| [EEG2Rep](https://arxiv.org/abs/2402.17772v2) | 2024 | 保留连续可见片段的掩码策略与潜空间预测。 | [代码](https://github.com/Navidfoumani/EEG2Rep) |
| [CBraMod](https://arxiv.org/abs/2412.07236) | 2025 | 交叉时空注意力；清洗、从头、冻结和全量微调对照。 | [代码](https://github.com/wjq-learning/CBraMod) |
| [DIVER-0](https://arxiv.org/abs/2507.14141) | 2025 | 通道置换等变编码器；全时空注意力并非所有任务领先。 |  |
| [DIVER-1 v1](https://arxiv.org/abs/2512.19097v1) / [v3](https://arxiv.org/abs/2512.19097v3) | 2025/26 | v1 含头皮 EEG、训练长度与时空 register；v3 聚焦 iEEG，分版本引用。 |  |
| [SingLEM](https://arxiv.org/abs/2509.17920v3) | 2025/26 | 逐导联预训练、下游拼接；区分 68 来源评测与 71 来源通用权重。 |  |
| [REVE](https://arxiv.org/abs/2510.21585) | 2025 | 连续空间和时间位置编码，异构布局。 | [项目](https://brain-bzh.github.io/reve/) |
| [EPI-250K / EPI-300K](https://arxiv.org/abs/2612.38557v1) | 2026 | 单中心临床预训练；分区均值训练、逐导联冻结适配，比较合成事件与真实过采样。 | [代码](https://github.com/Swiss-Epilepsy-Center/epi-300k) |
| [BioSerenity-H1](https://arxiv.org/abs/2612.37439v1) | 2026 | EEG 频谱重建与嵌入熵聚类、有效秩正则对照。 |  |
| [HEAR](https://arxiv.org/html/2510.12515v1) | 2025 | 电极字典与坐标引导注意力；跨布局零样本（任务微调后）。 |  |
| [ZUNA](https://arxiv.org/abs/2602.18478) | 2026 | 坐标条件扩散自编码器；跨布局通道插补不是实测信号。 |  |
| [LUNA](https://arxiv.org/abs/2510.22257v1) | 2025 | 学习查询聚合不同导联，时间主干与导联数解耦。 | [代码](https://github.com/pulp-bio/biofoundation) |
| [Uni-NTFM](https://arxiv.org/abs/2509.24222v2) | 2025/26 | 时频表征、拓扑编码与混合专家模型。 | [ICLR 2026](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b16e55ac49f93d33a4b87747d5121b64-Abstract-Conference.html) |
| [DeeperBrain](https://arxiv.org/abs/2601.06134) | 2026 | 体积传导先验与振荡/指数时基；其 NSP 指神经动力学统计预测，与 Neural State Prediction 不同。 |  |
| [EEG-X v2](https://arxiv.org/abs/2511.08861v2) / [v1](https://arxiv.org/abs/2511.08861v1) | 2025/26 | v2 rASR 清洗目标、DiCT 多尺度特征损失与位置编码。 | [代码](https://github.com/Emotiv/EEG-X) |
| [CSBrain](https://arxiv.org/abs/2506.23075) | 2025 | 跨尺度时空 token 化和稀疏注意力。 |  |
| [FoME](https://arxiv.org/abs/2409.12454) | 2024/26 | 混合头皮与颅内 EEG 预训练；分类及预测评测不等于隔离了联训净收益。 |  |
| [BrainWave v8](https://arxiv.org/abs/2402.10251v8) / [Brant-2 v1](https://arxiv.org/abs/2402.10251v1) | 2024/26 | 联合侵入与非侵入电信号；总时长不等于头皮 EEG 时长。 |  |
| [Universal Brain Model (UBM)](https://arxiv.org/abs/2612.34411v1) | 2026 | 五种神经信号共享骨干、直接 RVQ 目标；MEG/iEEG 联合增益显著，EEG 不显著。 | [代码](https://github.com/facebookresearch/universal-brain) |
| [BrainOmni](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3aef4a18c2646b9d11d9ab4d9bec72c8-Abstract-Conference.html) | 2025 | EEG/MEG 传感器感知的统一 token 化。 |  |

## 潜空间预测与自监督

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [EEG-JEPA](https://arxiv.org/abs/2608.00114) | 2026 | 结构化潜目标、掩码与监督深度；同骨干同训练时长消融。 | [代码](https://github.com/SWF-hao/EEG-JEPA-official) |
| [NSP](https://arxiv.org/abs/2609.31167v1) | 2026 | 残差化预测目标与拓扑隔离；定可见预算的机制对照。 |  |
| [Laya](https://arxiv.org/abs/2603.16281) | 2026 | LeJEPA 风格潜变量预测。 |  |
| [PATCHCODE](https://proceedings.mlr.press/v306/yu26aa.html) | 2026 | 离散潜变量预测。 |  |
| [SPERA](https://arxiv.org/abs/2610.10571) | 2026 | 球面电极先验、频谱相似性正则；区别于逐窗频带功率预测。 |  |
| [INCEPT](https://arxiv.org/abs/2608.24597) | 2026 | 同一记录的跨视图对齐与掩码建模，提供联合目标的消融实验。 |  |
| [EEG-World](https://arxiv.org/html/2611.32825v1) | 2026 | 历史条件的频带动力学预测与个体校准，包含线性基线。 |  |
| [ODEBrain](https://proceedings.iclr.cc/paper_files/paper/2026/hash/aebec8058f23a445353c83ede0e1ec48-Abstract-Conference.html) | 2026 | 连续时间动态 EEG 图；从状态表示到状态演化。 |  |

## 多模态与语言语义

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [NeuroLM](https://arxiv.org/abs/2409.00101) | 2025 | EEG 量化与语言/多任务训练；区分编码器与语言解码器价值。 |  |
| [EEG-Video-R1](https://arxiv.org/html/2611.38342v1) | 2026 | 多帧脑电可视化、视频语言模型任务监督与整记录定位。 |  |
| [GVG](https://arxiv.org/abs/2605.18172v2) | 2026 | EEG 映射到原生视觉词表；区分真实刺激图、生成代理和分类证据。 |  |
| [TRACE](https://arxiv.org/abs/2612.39051v1) | 2026 | EEG–图像检索与生成；时间粒度、对齐目标及条件路由对照。 | [代码](https://github.com/xmed-lab/TRACE) |
| [CerebraGloss](https://openreview.net/pdf?id=Xi1jkajWi9) | 2026 | 临床 EEG 波形图进入 VLM；复用视觉先验，不等同于原始信号基模。 |  |
| [EEG-CLIP](https://pmc.ncbi.nlm.nih.gov/articles/PMC12417489/) | 2025 | EEG 与临床文本对比学习；零样本语义对齐。 |  |
| [LEAF](https://arxiv.org/abs/2509.24302v3) | 2025/26 | 指令条件化与文本类别原型；区分原型推理和专属头微调。 | [项目](https://leaf-bci.github.io/) |
| [EEG-PRIME](https://arxiv.org/abs/2608.13072v1) | 2026 | 任务与数据集条件、文本原型及留出数据集推理。 |  |
| [BLPM](https://arxiv.org/abs/2608.11656v1) | 2026 | EEG 潜预测与连续语义答案预测；不逐词生成。 |  |
| [USEA](https://doi.org/10.1016/j.neunet.2026.109544) | 2026/27 | 同一骨干联合有标签语义对齐与无标签信号建模。 |  |
| [LEGEND](https://papers.miccai.org/miccai-2026/0579-Paper3568.html) | 2026 | 语言指令对齐及潜变量流匹配去噪。 |  |
| [CLEF](https://arxiv.org/abs/2605.10817v2) | 2026 | 整记录频谱重建、临床语义对齐；核对无 EEG 元数据基线及概念留出。 |  |
| [Brant-X](https://arxiv.org/abs/2409.00122v1) | 2024 | EEG 与同步 EOG、ECG、EMG 的片段和序列对比对齐。 | [代码](https://github.com/zjunet/Brant-X/) |
| [PhysioOmni](https://arxiv.org/abs/2504.19596v3) | 2025/26 | 多种生理信号的共享与私有码本、缺模态适配。 | [代码](https://github.com/935963004/PhysioOmni) |
| [M2S](https://doi.org/10.1609/AAAI.V39I2.32134) | 2025 | 配对无标签预训练与跨模态分类器迁移；被试内影片情绪实验。 |  |
| [CMCRD](https://arxiv.org/abs/2504.09221) | 2025/26 | 有标签跨模态蒸馏、单模态推理与决策融合对照。 |  |
| [GRACD](https://doi.org/10.1007/s44443-026-01477-w) | 2026 | EEG 教师蒸馏、分组眼动单独推理；消融拆分分组、蒸馏和门控。 |  |
| [侧向提示下的 EEG–眼动融合](https://doi.org/10.3390/jemr19060137) | 2026 | 同批试次中 EEG 与眼动信号的融合，以及单独水平视线的分类对照。 |  |
| [ECO-FET](https://doi.org/10.1109/ICASSP48485.2024.10446937) | 2024 | 无标签配对预训练，比较 EEG 参考条件和纯眼动适配。 |  |
| [MORGOTH](https://doi.org/10.1016/j.landig.2026.101039) | 2026 | 多中心临床 EEG 解读，不能外推为消费场景性能。 |  |

## 基准评测与规模扩展

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [EEG-Arena](https://arxiv.org/abs/2609.32743) | 2026 | 广泛评测；同架构预训练/随机初始化与标注预算对照。 |  |
| [OmniEEG-Bench](https://arxiv.org/abs/2606.00815) | 2026 | 54 数据集、六任务族、10 个基模；模型规模和语料多样性与排名相关，非受控因果实验。 |  |
| [EEG-FM-Compass](https://doi.org/10.1093/nsr/nwag466) | 2026 | 综述、LOSO、少样本适配、计算开销及专用模型比较。 |  |
| [ERP-Benchmark](https://doi.org/10.1109/TBME.2026.3686229) | 2026 | 12个 ERP 数据集的传统特征、监督网络与基础模型比较。 | [代码](https://github.com/DL4mHealth/ERP-Benchmark) |
| [Large-Scale EEG FMs on EEG-FM-Compass (v5)](https://arxiv.org/abs/2612.20103v5) | 2026 | UBM、MIND-EEG、OmniEEG、DenoLEM 的跨被试与少样本评测；冻结、全量微调及专用模型对照。 | [代码](https://github.com/Dingkun0817/EEG-FM-Benchmark) |
| [EEG-FM-Bench](https://proceedings.mlr.press/v306/xiong26f.html) | 2026 | 系统评测与诊断；读出与训练协议。 |  |
| [NeuralBench](https://arxiv.org/abs/2605.08495) | 2026 | 跨神经数据任务统一评测；模型比较依赖协议。 |  |
| [LaBraM at Scale](https://arxiv.org/abs/2611.03165) | 2026 | 扩展模型和数据；数据组成、下游收益饱和及冻结/微调差异。 |  |
| [MIND-EEG](https://arxiv.org/abs/2612.24072) | 2026 | 双极导联几何与物理时间编码；约 80 万小时配方与 56K 对照同时改变训练预算和数据。 | [代码](https://github.com/OrangeP0P/mind-eeg) |
| [EEG foundation models: a critical review of current progress and future directions](https://doi.org/10.1088/1741-2552/ae4455) | 2025/26 | 评测异质性与通用性证据边界。 |  |
| [NeuroAtlas](https://arxiv.org/html/2605.14698) | 2026 | 冻结 EEG、通用时序编码器与专用模型的临床/BCI 比较及混杂控制。 |  |

## 表征分析与模型诊断

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [Promises & Perils of EEG Foundation Models: On the Role of Pretraining](https://arxiv.org/html/2611.37346v1) | 2026 | 对照随机权重、经典特征、频谱替代信号及监督目标；诊断预训练目标与下游任务错配。 |  |
| [Beyond Scaling (Chiku)](https://arxiv.org/abs/2612.42653v1) | 2026 | EEG 编码器的目标、训练日程、时空读出、压缩及受控对照。 |  |
| [An Empirical Comparison of Pretraining Objectives](https://arxiv.org/html/2612.04233v1) | 2026 | 共享 VQ 与骨干的预训练目标实证比较，包含等算力与中间层分析。 |  |
| [What masking geometry works best for EEG foundation models?](https://arxiv.org/abs/2609.33487v1) | 2026 | 对比 MAE 与 JEPA 的 58 个时空掩码组合；冻结评测揭示几何与比例交互及位置偏置。 | [项目](https://pierregtch.github.io/eeg-fm-masking/) |
| [SpecBraM](https://arxiv.org/html/2610.07484v1) | 2026 | 固定窄带功率 vs 同架构波形重建；睡眠少标签收益和警觉回归反例。 |  |
| [Controlled Evaluation of EEG Foundation Models](https://arxiv.org/abs/2610.32067) | 2026 | 随机初始化、频带功率及验证集选择的 probe。 |  |
| [What Do EEG Foundation Models Capture from Human Brain Signals?](https://arxiv.org/abs/2605.11410) | 2026 | 比较手工特征可读性、线性擦除后的下游变化和随机编码器对照；擦除不是生理因果。 |  |
| [Probing Spatial and Spectral Grounding in EEG Foundation Models](https://arxiv.org/abs/2610.29367) | 2026 | 空间与频谱干预；分类实验的线性读出限制。 |  |
| [EEG-ness η](https://arxiv.org/abs/2612.16910v1) | 2026 | 冻结表征的被试内距离结构；随机孪生对照、IED 干预、池化消融，不是跨人分类。 |  |
| [Beyond Accuracy](https://arxiv.org/abs/2605.17562v2) | 2026 | 冻结线性头的汇聚消融与下游测试时遮挡；比较零填和移除通道。 |  |
| [The Identity Trap](https://arxiv.org/abs/2606.06647) | 2026 | 被试方差、线性擦除与谱干预；区分全目标窗适配及归纳评测。 |  |
| [Aperiodic and Low-Frequency Spectral Bias](https://arxiv.org/abs/2605.26434) | 2026 | 合成扫参与已知人身份/任务读出；睡眠反例。 |  |
| [Subject Identity as a Shortcut](https://arxiv.org/abs/2612.32939v1) | 2026 | 冻结身份/任务增量、MAE 与 MoCo 预训练端干预；减少身份不保证任务增益。 | [代码](https://github.com/XDUzhangzy/EEG-FM-Audit) |
| [Negative-Control Protocol](https://arxiv.org/abs/2607.24519) | 2026 | 数据集身份、随机初始化与外部队列压力测试。 |  |
| [NERVE-ML](https://doi.org/10.1088/1741-2552/adbfbd) | 2025 | 神经数据机器学习验证方法，包含被试、会话、试次分组和随机标签负对照。 |  |
| [运动想象的被试间与被试内变异](https://doi.org/10.3389/fnins.2023.1122661) | 2023 | 比较跨人、同人跨日的训练样本选择；区分前向评测与离线回看。 |  |
| [EEG-FM-Audit](https://arxiv.org/abs/2605.26910) | 2026 | 公平调参、范式消融及生理探针。 |  |

## 下游适配与应用

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [EEG Decoding in Context](https://arxiv.org/html/2611.31171v1) | 2026 | 冻结通用表格预测器、支持集路由；平均 BA 与排名、标签预算须分开。 |  |
| [ERP-FM](https://arxiv.org/abs/2609.32796v1) | 2026 | 面向 ERP 的掩码波形预训练；单试次/平均输入、patch 长度与语料对照。 | [代码](https://github.com/DL4mHealth/ERP-FM) |
| [From four electrodes to minutes-ahead forecasts](https://arxiv.org/html/2612.09130v1) | 2026 | 入睡预测竞赛、返回者个体适配和外部数据使用条件。 |  |
| [LEAD](https://arxiv.org/html/2502.01678v5) | 2025/26 | AD 专用预训练；同架构从头、冻结与微调，被试级评测。 |  |
| [Visual-evoked BCI / Zhou et al.](https://doi.org/10.34133/cbsystems.0746) | 2026 | 视觉刺激诱发的脑机接口研究。 |  |
| [ICU burst-suppression detection](https://arxiv.org/abs/2606.20074) | 2026 | 临床爆发抑制事件检测，比较全量微调与冻结模型。 |  |

## 数据集、质量控制与基线

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [ERP CORE](https://doi.org/10.1016/j.neuroimage.2020.117465) | 2020/21 | 六范式、七种 ERP；可核对刺激身份、任务规则与响应的混杂。 |  |
| [NeuralEcho MACS](https://arxiv.org/abs/2612.40432v1) | 2026 | 想象和执行发声/书写的高密度 EEG，分层事件码及三种预处理。 | [数据](https://www.nemar.org/dataset/on008465) |
| [EEG-DLite](https://arxiv.org/abs/2512.12210) | 2025/26 | 在同一候选池逐来源筛选代表窗口；与随机抽样的差异因任务和指标而变。 |  |
| [EEGDash](https://arxiv.org/abs/2606.16041) | 2026 | 公开神经生理数据平台；数据来源、标准化与可追溯性。 |  |
| [Evaluating portable EEG](https://doi.org/10.7717/peerj.20416) | 2026 | 19 人分次使用三种设备采集，NEMAR nm001302；设备比较。 |  |
| [HumanCOIN](https://arxiv.org/abs/2611.26434) | 2026 | 12,500h 是多层整库；作者报告 L3 含 500h 头皮 EEG，不把跨层比较视为同条件验证。 |  |
| [The Temple University Hospital EEG Data Corpus](https://doi.org/10.3389/fnins.2016.00196) | 2016 | 原始数据报告 v0.6.0；患者/会话/文件分层，29.1 年为通道累计而非独立记录时长。 |  |
| [PREP pipeline](https://doi.org/10.3389/fninf.2015.00016) | 2015 | 稳健参考与坏道判定；阈值依赖多导联及实际实现，不是设备验收。 |  |
| [Managing EEG studies](https://doi.org/10.1111/psyp.14365) | 2023 | 多站点采集组织及分阶段 QC；数据质量相对于目标测量定义。 |  |
| [Consumer-grade EEG device evaluation](https://doi.org/10.1038/s41598-026-39056-8) | 2026 | 五款干电极设备同人分次比较，区分伪迹检出、alpha 响应与运动前后频谱；剔除/重录需计入。 |  |
| [In-ear vs forehead EEG](https://doi.org/10.3390/s22041568) | 2022 | 特定幅值阈值、重叠窗和睁闭眼下有效数据差异；非硬件丢包率。 |  |
| [Comparing line-noise removal algorithms](https://doi.org/10.1016/j.cortex.2026.11.005) | 2026/27 | 七种工频算法比较瞬态保真、残余干扰、局部谱误差及耗时；非基模预训练消融。 | [代码](https://github.com/MakotoMiyakoshi/lineNoiseRemovalPaper) |
| [xDAWN](https://doi.org/10.1109/TBME.2009.2012869) | 2009 | 刺激锁定响应、重叠去卷积与空间滤波；区分拼写准确率和单试次解码。 |  |
| [High-pass filtering artifacts](https://doi.org/10.1016/j.jneumeth.2021.109080) | 2021 | 零相位高通及去趋势造成时间泛化伪迹；遮当前事件拟合是离线对照。 | [数据/代码](https://osf.io/t9rkz/) |
| [FBCSP](https://doi.org/10.3389/fnins.2012.00039) | 2012 | 频段滤波、监督 CSP、互信息筛选；同人跨会话经典 MI 基线。 |  |
| [FBCCA](https://doi.org/10.1088/1741-2560/12/4/046008) | 2015 | SSVEP 的已知频率参考与谐波子带组合。 |  |
| [TRCA](https://doi.org/10.1109/TBME.2017.2694818) | 2017/18 | 重复试次协方差优化与目标模板；个体有标签 SSVEP 适配。 | [代码](https://github.com/mnakanishi/TRCA-SSVEP) |
| [Multiclass BCI by Riemannian Geometry](https://doi.org/10.1109/TBME.2011.2172210) | 2012 | 协方差黎曼距离和切空间分类；运动想象专用基线。 |  |
| [Environment and Electrode Configuration in P300 Speller](https://doi.org/10.1109/EMBC53108.2024.10782158) | 2024 | 同人实采四种电极配置；跨地点、工频与拼写结果需区分。 | [数据](https://zenodo.org/records/13870023) |
| [EEGNet](https://pubmed.ncbi.nlm.nih.gov/29932424/) | 2018 | 轻量专用监督基线。 |  |
| [Euclidean Alignment](https://arxiv.org/abs/1808.05464) | 2019/20 | 协方差对齐，跨被试迁移；注意测试域统计的使用边界。 |  |
| [EEG Conformer](https://doi.org/10.1109/TNSRE.2022.3230250) | 2023 | 卷积与注意力监督基线。 |  |
| [Unified EEG data registry](https://onlinelibrary.wiley.com/doi/10.1002/brx2.70046) | 2026 | 数据发现与元数据审核，不等于已取得数据。 |  |
| [The More, the Better?](https://doi.org/10.1109/TNSRE.2025.3547616) | 2025 | 系统比较下游 EEG 预处理；不能直接归因于预训练。 |  |

## 通用视觉与时序模型迁移

| 论文 / 工作 | 年份 | 简介 | 资源 |
|---|---|---|---|
| [SeeEEG](https://arxiv.org/abs/2611.17031) | 2026 | 冻结 DINOv3 + 可训练显示前端和分类头；检验视觉特征竞争力。 |  |
| [Strong EEG Decoding without EEG-Specific Pretraining (Temporal folding)](https://arxiv.org/html/2612.03068v1) | 2026 | 可逆时序重排与视觉模型全量微调，包含布局和随机初始化对照。 |  |
| [Leveraging Generic Time Series Foundation Models for EEG Classification (Mantis)](https://arxiv.org/html/2510.27522) | 2025 | 比较通用时序、合成数据预训练与 EEG 专用模型的全量适配。 |  |
