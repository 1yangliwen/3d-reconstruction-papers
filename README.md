# 三维重建论文收藏

三维重建论文收藏

## 论文分类大纲

按研究方向分类索引，快速定位感兴趣的论文。

### 🔷 一、前馈式 3D Gaussian Splatting（Feed-Forward 3DGS）

研究如何用前馈网络直接预测高斯基元，无需逐场景优化，追求泛化能力与推理速度。

- **AnchorSplat**（2026-04-13）— 以三维几何先验（稀疏点云/体素）为锚点生成高斯基元，打破像素对齐范式 · [CVPR 2026](https://arxiv.org/abs/2604.07053)
- **SparseSplat**（2026-04-14）— 基于熵的自适应高斯密度采样，仅用 22% 高斯基元达 SOTA 渲染质量 · [CVPR 2026](https://arxiv.org/abs/2604.03069)
- **UniSplat**（2026-04-15）— 从无位姿稀疏多视图图像学习统一三维表示，支持场景理解与具身 AI · [CVPR 2026](https://arxiv.org/abs/2604.10573)
- **IDESplat**（2026-04-17）— 迭代深度概率估计精准预测高斯球中心，以 10.7% 参数量超越 DepthSplat · [CVPR 2026](https://arxiv.org/abs/2601.03824)
- **C3G**（2026-04-21）— 仅用 2K 个紧凑高斯完成无位姿场景重建与三维开放词汇分割 · [CVPR 2026](https://arxiv.org/abs/2512.04021)
- **Uni3R**（2026-04-29）— 前馈框架统一三维重建与开放词汇语义理解，0.15 秒完成场景重建，RE10K PSNR 25.07 · [CVPR 2026 Highlight](https://arxiv.org/abs/2508.03643)
- **TokenSplat**（2026-08-19）— Token 级语义对齐在特征空间中实现跨视图融合，非对称双流解码器显式解耦位姿线索与场景语义，RE10K PSNR 26.15 · [CVPR 2026](https://arxiv.org/abs/2603.00697)
- **SPFSplat**（2026-08-21）— 首个完全无位姿监督的自监督 3DGS 框架，训练与推理均不需要真值位姿，重投影损失自监督几何约束 · [ICCV 2025 Highlight](https://arxiv.org/abs/2508.01171)
- **SR3R**（2026-08-28）— 将 3D 超分辨率重新定义为前馈映射，自主学习 3D 特有高频先验，仅两张 LR 图 1.7 秒预测 HR 3DGS · [CVPR 2026](https://arxiv.org/abs/2602.24020)
- **DepthSplat**（2026-11-27）— 预训练单目深度先验（Depth Anything）与多视图代价体积早期融合，攻克遮挡/弱纹理失效区域，深度估计与前馈 3DGS 新视角合成双任务 SOTA，并反将 3DGS 用作深度模型的无监督预训练目标，ETH Zürich · [CVPR 2025](https://arxiv.org/abs/2410.13862)

### 🔶 二、3DGS 渲染加速与结构优化

研究如何提升 3DGS 的渲染效率，通过遮挡剔除、结构化表示等手段降低冗余计算。

- **Proxy-GS**（2026-04-22）— 代理网格引入统一遮挡先验，推理加速 2.5×，获 CVPR 2026 Oral · [CVPR 2026 Oral](https://arxiv.org/abs/2509.24421)
- **Stochastic Ray Tracing for 3DGS**（2026-05-06）— 首个无排序可微随机光线追踪框架，支持可重光照与非针孔相机 · [CVPR 2026](https://arxiv.org/abs/2603.23637)
- **FastGS**（2026-05-15）— 基于多视角一致性的稠密化与剪枝策略，100 秒完成单场景训练，相比原始 3DGS 加速 15.45×，通用即插即用加速框架 · [CVPR 2026 Highlight](https://arxiv.org/abs/2511.04283)
- **SSS（3D Student Splatting and Scooping）**（2026-06-02）— Student's t 分布替代高斯基元 + 负密度"舀取"机制，组件数减少 82% 仍保持可比质量 · [CVPR 2025 Oral](https://arxiv.org/abs/2503.10148)
- **Vol3DGS**（2026-06-18）— 解析体积积分替代 EWA splatting 近似，物理精确 alpha 计算，SSIM/LPIPS 超越 3DGS，天然支持 CT 断层扫描重建 · [CVPR 2025 Highlight](https://arxiv.org/abs/2412.03378)
- **3DGS-MCMC**（2026-06-26）— 将3DGS优化重构为MCMC采样，消除启发式增密剪枝，对初始化鲁棒 · [NeurIPS 2024](https://arxiv.org/abs/2404.09591)
- **Neural Gabor Splatting**（2026-07-06）— 轻量 MLP 赋予单个高斯基元丰富色彩变化能力，频率感知稠密化精准控制基元数量，高频表面重建新范式 · [CVPR 2026](https://arxiv.org/abs/2604.15941)
- **Eulerian Gaussian Splatting**（2026-07-24）— 欧拉视角概率密度优化替代启发式增密/剪枝，哈希概率金字塔实现可学习密度场，质量与效率双赢 · [CVPR 2026](https://arxiv.org/abs/2605.29136)
- **Mip-Splatting**（2026-08-11）— 3D 平滑 + 2D Mip 双滤波器从根源消除 3DGS 混叠伪影，单尺度训练泛化至多尺度且保持实时渲染 · [CVPR 2024 Best Student Paper](https://arxiv.org/abs/2311.16493)
- **Scaffold-GS**（2026-08-13）— 锚点驱动分层高斯表示 + 视图自适应属性预测，减少冗余基元提升鲁棒性，结构化场景表示新范式 · [CVPR 2024 Highlight](https://arxiv.org/abs/2312.00109)
- **SpeeDe3DGS**（2026-09-01）— 时序剪枝 + SE(3) 运动蒸馏，动态 3DGS 渲染从 20 FPS 提升至 276 FPS（13.71× 加速） · [CVPR 2026](https://arxiv.org/abs/2506.07917)
- **3DGS-DR**（2026-09-08）— 延迟着色框架实现 3DGS 镜面反射高效渲染，每像素反射梯度桥接相邻高斯优化，法线估计自传播覆盖全部反射表面，实时帧率 · [SIGGRAPH 2024](https://arxiv.org/abs/2404.18454)
- **Taming 3DGS**（2026-09-14）— 预算约束下确定性高斯致密化（纯构建、无剪枝、无峰值）+ 逐 splat 并行反向传播加速，模型大小与训练时间减少 4-5× · [SIGGRAPH Asia 2024](https://arxiv.org/abs/2406.15643)
- **LightGaussian**（2026-09-23）— 全局显著性剪枝 + SH 蒸馏 + VecTree 量化三步压缩管线，平均 15× 存储缩减、139→215 FPS 加速且质量几乎无损 · [NeurIPS 2024 Spotlight](https://arxiv.org/abs/2311.17245)
- **HAC**（2026-10-21）— 哈希网格辅助上下文建模 + 自适应量化 + 高斯熵编码，3DGS 存储压缩超 75×、较 Scaffold-GS 再降 11× 且保真度更高 · [ECCV 2024](https://arxiv.org/abs/2403.14530)
- **BG-Triangle**（2026-11-06）— 贝塞尔三角形矢量曲面 × 高斯概率模型的混合三维表示，不连续感知渲染保留锐利边界，极少基元数量达到 3DGS 可比质量，KU Leuven × 上海科技大学 · [CVPR 2025](https://arxiv.org/abs/2503.13961)
- **Hierarchical 3DGS**（2026-11-16）— 原版 3DGS 原班人马把高斯泼溅推向城市级场景：分治 chunk 训练 + 层次合并 + LOD 实时渲染，数万张图像、数公里轨迹的采集首次实时漫游，显存预算自适应细节粒度 · [SIGGRAPH 2024 / ACM TOG](https://arxiv.org/abs/2406.12080)
- **GaussianPro**（2026-12-01）— 将 MVS 渐进传播引入 3DGS 致密化：patch 重建充分性评估 + 单应性先验传播 + 匹配式深度搜索，使新高斯出生即带有准确位置与朝向，摆脱 SfM 初始化依赖，大规模弱纹理场景（Waymo +1.15dB）显著超越原始 3DGS，中国科学技术大学 · [ICML 2024](https://arxiv.org/abs/2402.14650)

### 🌧️ 三、3DGS 场景鲁棒性（恶劣条件重建）

研究在恶劣天气、动态城市等复杂条件下保持高质量三维重建的方法。

- **NimbusGS**（2026-04-23）— 统一框架处理雾/雨/雪混合天气退化，双分量分解 + 几何引导梯度缩放 · [CVPR 2026](https://arxiv.org/abs/2603.27228)
- **VAD-GS**（2026-04-24）— 可见性感知致密化修复动态城市场景几何空洞，在 Waymo/nuScenes 超越 SOTA · [CVPR 2026](https://arxiv.org/abs/2510.09364)
- **DroneSplat**（2026-07-29）— 自适应局部-全局掩膜消除野外动态干扰物，MVS 几何感知点采样 + 体素引导优化解决有限视角重建，CVPR 2025 · [CVPR 2025](https://arxiv.org/abs/2503.16964)
- **DualSplat**（2026-09-03）— 将第一遍重建失败转化为伪掩码先验，打破瞬态检测与干净重建的循环依赖，在瞬态密集场景中鲁棒重建静态场景 · [CVPR 2026](https://arxiv.org/abs/2604.21631)

### 🧠 四、大规模三维重建基础模型（LRM）

研究具备长上下文处理能力的大规模三维重建模型，探索测试时训练、自回归重建等新范式。

- **tttLRM**（2026-04-16）— 将测试时训练（TTT）层引入三维重建，线性复杂度支持任意数量视角输入 · [CVPR 2026](https://arxiv.org/abs/2602.20160)
- **Scal3R**（2026-08-06）— 神经全局上下文 + 测试时训练突破前馈模型长序列记忆瓶颈，公里级场景位姿与重建精度双 SOTA，CVPR 2026 Highlight · [CVPR 2026 Highlight](https://arxiv.org/abs/2604.08542)
- **LRM**（2026-10-26）— 首个大规模单图到 3D 重建模型：5 亿参数 Transformer 直接回归 Tri-plane NeRF，Objaverse+MVImgNet 约 100 万物体端到端训练，5 秒完成重建 · [ICLR 2024 Oral](https://arxiv.org/abs/2311.04400)

### 🔬 五、视觉几何基础模型（Visual Geometry Foundation Models）

研究端到端几何预测架构，无需迭代优化即可从任意数量视图直接推理相机参数、深度图、点云等全部三维属性。

- **VGGT**（2026-04-27）— CVPR 2025 最佳论文，纯前馈 Transformer 从任意视图直接推理全部三维属性，无需几何后处理 · [CVPR 2025 Best Paper](https://arxiv.org/abs/2503.11651)
- **MoRE**（2026-05-07）— MoE 架构驱动的稠密三维视觉基础模型，动态路由特征至任务专家，置信度深度精炼 + 语义融合，多基准 SOTA · [CVPR 2026](https://arxiv.org/abs/2510.27234)
- **Fast3R**（2026-05-13）— DUSt3R 多视图扩展，单次前向传播并行处理 1000+ 张无序无位姿图像，推理速度较 DUSt3R 提升 320 倍 · [CVPR 2025](https://arxiv.org/abs/2501.13928)
- **MUSt3R**（2026-05-12）— DUSt3R 架构对称化扩展至多视图，多层工作记忆机制将复杂度从 O(N²) 降至 O(N)，支持千帧级实时重建与在线 SLAM · [CVPR 2025](https://arxiv.org/abs/2503.01661)
- **CUT3R**（2026-05-28）— 具有持久状态记忆的循环 Transformer，在线流式逐帧处理生成度量尺度点云，支持静态与动态场景统一感知，UC Berkeley · [CVPR 2025](https://arxiv.org/abs/2501.12387)
- **MVGD**（2026-06-05）— 射线图条件化赋予扩散模型几何感知，零样本多视角 RGB 与深度联合生成，免中间三维表示，Toyota Research Institute · [CVPR 2025](https://arxiv.org/abs/2501.18804)
- **OmniVGGT**（2026-06-15）— 全模态驱动视觉几何基础模型，GeoAdapter 渐进注入深度/相机几何先验，随机多模态融合训练支持任意辅助输入，港科大 × 南洋理工 · [CVPR 2026 Highlight](https://arxiv.org/abs/2511.10560)
- **FoundationStereo**（2026-06-23）— CVPR 2025 Best Paper Candidate，首个具备强零样本泛化能力的立体深度估计基础模型，百万级合成数据 + 自筛选 + Side-Tuning Adapter 融合单目先验 · [CVPR 2025 Best Paper Candidate](https://arxiv.org/abs/2501.09898)
- **Online3R**（2026-07-01）— CVPR 2026，基于几何基础模型的序列重建在线学习框架，参数高效视觉提示 + 自监督局部/全局一致性约束，实时适应新场景 · [CVPR 2026](https://arxiv.org/abs/2604.09480)
- **DUSt3R**（2026-07-14）— 开创性端到端几何三维视觉范式，点图回归统一单目/双目重建，无需标定或位姿先验，催生 MASt3R/Fast3R/MUSt3R 等系列工作，CVPR 2024 奠基之作 · [CVPR 2024](https://arxiv.org/abs/2312.14132)
- **VGGT-Ω**（2026-07-20）— 首次揭示前馈三维重建 Scaling Law，10B 参数 + 寄存器注意力支持 15× 数据量，Sintel 相机估计精度提升 77%，CVPR 2026 Oral / Best Paper Finalist · [CVPR 2026 Oral / Best Paper Finalist](https://arxiv.org/abs/2605.15195)
- **Speed3R**（2026-07-27）— 稀疏注意力机制的前馈三维重建模型，1000视图序列推理加速12.4倍，与VGGT/π³等骨干即插即用，CVPR 2026 Findings · [CVPR 2026 Findings](https://arxiv.org/abs/2603.08055)
- **D4RT**（2026-08-03）— 前馈 Transformer 统一五元组按需查询 4D 重建，单模型端到端输出点云/深度/相机参数，CVPR 2026 Best Paper，Google DeepMind · [CVPR 2026 Best Paper](https://arxiv.org/abs/2512.08924)
- **MASt3R**（2026-08-18）— 将图像匹配奠基在3D空间：在DUSt3R点图回归上追加匹配头预测稠密2D-2D对应，Fast Reciprocal Matching加速互惠匹配提取，零样本多基准SOTA，NAVER LABS Europe · [ECCV 2024](https://arxiv.org/abs/2406.09756)
- **Spann3R**（2026-08-26）— 外部空间记忆机制实现增量式全局一致重建，直接从有序/无序图像集合回归全局点图，无需全局优化对齐，65 FPS 实时重建，UCL · [3DV 2025 Award Candidate](https://arxiv.org/abs/2408.16061)
- **GGPT**（2026-08-31）— 改进 SfM 管线 + 3D Point Transformer 为前馈重建引入稀疏几何引导，跨架构增强 VGGT 等多种前馈模型，ETH Zurich · [CVPR 2026](https://arxiv.org/abs/2603.11174)
- **MonST3R**（2026-09-04）— 几何优先的动态场景方法，为每个时间步直接回归点图，将 DUSt3R 从静态扩展到动态，视频深度/相机位姿 SOTA，前馈 4D 重建，UC Berkeley × Google DeepMind · [ICLR 2025](https://arxiv.org/abs/2410.03825)
- **π³**（2026-09-10）— 首个完全置换等变的前馈视觉几何模型，彻底消除固定参考视图依赖，预测仿射不变相机位姿 + 尺度不变局部点图，对输入顺序零敏感，多基准 SOTA，上海交大 × 上海AI实验室 · [ICLR 2026](https://arxiv.org/abs/2507.13347)
- **MoGe-2**（2026-09-16）— 在 MoGe 仿射不变点图上解耦全局尺度因子预测，首次同时实现相对几何精度、度量尺度与清晰细节三重最优，统一数据精炼管线突破真实数据噪声导致的细节退化，单图 60ms 级推理，中科大 × 微软研究院 · [NeurIPS 2025](https://arxiv.org/abs/2507.02546)
- **FLARE**（2026-10-28）— 从未标定稀疏视图（2-8 张）前馈推断相机位姿与三维几何，级联学习范式以位姿为桥梁条件化几何与外观学习，几何重建与新视角合成联合优化，推理低于 0.5 秒，浙大 × 蚂蚁集团 × 牛津 × 斯坦福 · [CVPR 2025](https://arxiv.org/abs/2502.12138)
- **SpatialTracker**（2026-11-02）— 把像素跟踪从 2D 图像空间搬到 3D 空间：单目深度先验抬升 + triplane 场景表征 + Transformer 迭代更新 3D 轨迹，ARAP 刚性约束 + 自监督刚性嵌入聚类刚性部件，TAP-Vid/BADJA/PointOdyssey SOTA，浙大 × 蚂蚁集团 × UC Berkeley · [CVPR 2024 Highlight](https://arxiv.org/abs/2404.04319)
- **VGGSfM**（2026-11-13）— 首个全可微端到端深度 SfM 管线，深度点跟踪取代成对匹配链、一次性回归全部相机、可微 BA 层端到端训练，CO3D / IMC Phototourism / ETH3D 三基准 SOTA，Meta AI × 牛津 VGG · [CVPR 2024](https://arxiv.org/abs/2312.04563)
- **MapAnything**（2026-11-20）— 统一 Transformer 前馈模型：图像 + 任意可选几何输入（内参/位姿/深度/部分重建）一次前向回归度量尺度三维场景与相机，因子化表示（深度图 + 局部光线图 + 位姿 + 全局尺度因子）单模型覆盖 12+ 三维视觉任务，2~100 视图稠密重建 SOTA，Meta Reality Labs × CMU · [3DV 2026](https://arxiv.org/abs/2509.13414)

### 🎬 六、4D 动态场景重建（4D Dynamic Scene Reconstruction）

研究将三维高斯表示扩展到时间维度，实现动态场景的连续时间重建与任意时刻渲染，解决时间混叠、鬼影等核心挑战。

- **RetimeGS**（2026-04-28）— 连续时间 4DGS 表示，光流引导初始化 + 三重渲染监督，任意时刻无鬼影重建 · [CVPR 2026 Oral](https://arxiv.org/abs/2603.13783)
- **L4DRotorGS**（2026-05-08）— 分层 4D 旋转体高斯泼溅，22.3× 压缩率支持长时动态场景（>10s），RTX 3090 实现 500+ FPS · [CVPR 2026](https://cvpr.thecvf.com/virtual/2026/poster/36256)
- **IGS（Instant Gaussian Stream）**（2026-06-03）— 首个可泛化流式 4D 高斯重建，时序锚点机制维持跨帧一致性，2.67s/帧重建 + 204 FPS 渲染，CVPR 2025 Highlight · [CVPR 2025 Highlight](https://arxiv.org/abs/2503.16979)
- **MoVieS**（2026-08-10）— 前馈式 4D 动态场景重建，1 秒内从单目视频联合建模外观/几何/运动，支持新视角合成、3D 点跟踪与零样本场景流估计 · [CVPR 2026](https://arxiv.org/abs/2507.10065)
- **L4GM**（2026-09-17）— 首个 4D 大型重建模型，单次前馈约 1 秒从单目视频生成可动画的逐帧 3D 高斯资产，自建 1200 万视频 / 3 亿帧训练数据，NVIDIA × 多伦多大学 × MIT · [NeurIPS 2024](https://arxiv.org/abs/2406.10324)
- **MoSca**（2026-10-13）— 4D 运动脚手架：无位姿单目日常视频的全自动 4D 重建系统，稀疏 6-DoF 轨迹图编码形变 + 高斯全局融合，动态渲染基准 SOTA，宾夕法尼亚大学 × 斯坦福大学 · [CVPR 2025](https://arxiv.org/abs/2405.17421)
- **SC-GS**（2026-11-12）— 稀疏控制点驱动动态高斯运动场：约 512 个控制点学习紧凑 6-DoF 变换基，ARAP 正则保证局部刚性，动态视角合成 SOTA 且支持外观保持的运动编辑，香港大学 × VAST × 浙江大学 · [CVPR 2024](https://arxiv.org/abs/2312.14937)
- **OmniRe**（2026-11-24）— 驾驶场景全要素动态重建：动态场景图为车辆/行人（SMPL 关节高斯）/骑行者分配局部规范空间表征，Waymo 大幅超越 SOTA，支持 60 Hz 可编辑实时仿真，配套 DriveStudio 开源基线库，上海交大 × NVIDIA · [ICLR 2025 Spotlight](https://arxiv.org/abs/2408.16760)

### 📡 七、SLAM / 实时三维重建（SLAM / Real-Time 3D Reconstruction）

研究实时同步定位与建图系统，探索在动态真实场景中鲁棒跟踪与高质量稠密重建的方法。

- **Immediate GS Reconstruction**（2026-07-16）— 首个无序输入即时 3DGS 重建，视觉地点识别 + 簇基回环检测提供全局一致性，INRIA · [SIGGRAPH 2026](https://arxiv.org/abs/2607.14481)
- **DROID-W**（2026-04-30）— 基于动态不确定性感知可微 BA 的 RGB SLAM，无需类别先验即可鲁棒处理真实动态场景，ETH Zürich + 微软 · [CVPR 2026](https://arxiv.org/abs/2603.19076)
- **SLAM3R**（2026-05-14）— 端到端实时稠密重建，无需显式位姿估计，滑动窗口 + 全局配准网络，20+ FPS 达 SOTA，CVPR 2025 Highlight · [CVPR 2025 Highlight](https://arxiv.org/abs/2412.09401)
- **MASt3R-SLAM**（2026-05-20）— 首个以 MASt3R 三维重建先验为基础的实时单目稠密 SLAM，无需相机标定，15 FPS 实时性能，多基准 SOTA · [CVPR 2025](https://arxiv.org/abs/2412.12392)
- **WildGS-SLAM**（2026-05-29）— 首个基于 3DGS 的动态环境单目 SLAM，DINOv2 驱动不确定性预测去除动态干扰，室内外场景均超越 SOTA，斯坦福 × ETH Zürich · [CVPR 2025](https://arxiv.org/abs/2504.03886)
- **MAGiC-SLAM**（2026-06-08）— 首个多智能体 3DGS SLAM 系统，DINOv2 回环检测 + 子地图协同融合，24× 加速，TU Wien × ETH Zürich · [CVPR 2025](https://arxiv.org/abs/2411.16785)
- **SEGS-SLAM**（2026-06-16）— 结构增强 3DGS SLAM，结构化点云初始化高斯基元 + 运动外观嵌入消除渲染不一致，单目/双目/RGB-D 均达 SOTA，南开大学 · [ICCV 2025](https://arxiv.org/abs/2501.05242)
- **SDGS**（2026-07-02）— 基于稀疏边缘描述子的在线 3DGS 系统，"先勾轮廓再上色"两阶段范式，极端高速运动下唯一不崩溃的 GS-SLAM，ATE 仅 3.91cm · [CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Tian_SDGS_Spatial_Difference_Guided_Gaussian_Splatting_for_Simultaneous_Localization_and_CVPR_2026_paper.html)
- **SplaTAM**（2026-07-13）— 首个将 3D Gaussian Splatting 引入 SLAM，轮廓掩码捕捉场景密度，位姿/地图/渲染均达 2× SOTA，CMU · [CVPR 2024](https://arxiv.org/abs/2312.02126)
- **Pi³MOS-SLAM**（2026-07-22）— 前馈重建模型作为通用三维先验过滤动态区域，几何BA + 前馈模型互补融合，CVPR 2026，波恩大学PRBonn实验室 · [CVPR 2026](https://arxiv.org/abs/2512.06868)
- **MonoGS**（2026-07-31）— 首个将 3D Gaussian Splatting 引入单目 SLAM，直接优化高斯实现相机跟踪，统一跟踪/建图/渲染，CVPR 2024 Highlight & Best Demo Award · [CVPR 2024 Highlight](https://arxiv.org/abs/2312.06741)
- **Photo-SLAM**（2026-08-20）— 首个"超基元地图"框架统一定位与照片级真实感建图，高斯金字塔渐进式训练，嵌入式平台实时运行 · [CVPR 2024](https://arxiv.org/abs/2311.16728)
- **RTG-SLAM**（2026-09-07）— 大规模 RGB-D 实时 3DGS 重建系统，不透明/近透明二态紧凑高斯 + 稳定/不稳定分级在线优化，速度约 2×、内存约减半，浙江大学 × UTS · [SIGGRAPH 2024](https://arxiv.org/abs/2404.19706)
- **RGBD GS-ICP SLAM**（2026-09-21）— G-ICP 与 3DGS 共享单一高斯地图的耦合式稠密 SLAM，协方差双向交换 + 尺度对齐，整体系统最高 107 FPS，成均馆大学 · [ECCV 2024](https://arxiv.org/abs/2403.12550)

### 🎨 八、三维生成（3D Generation）

研究从文本、图像等条件生成高质量三维资产的方法，涵盖原生三维表示学习、扩散/流匹配生成模型、PBR 材质建模等核心技术。

- **TRELLIS.2**（2026-05-01）— 原生紧凑结构化隐空间 + 40亿参数流匹配模型，数秒内生成高分辨率 PBR 材质三维资产，微软研究院 · [CVPR 2026 Oral](https://arxiv.org/abs/2512.14692)
- **CraftsMan3D**（2026-05-22）— 原生三维扩散 + 法线增强几何细化两阶段生成，30 秒内生成工业级高保真网格，支持交互式编辑，CVPR 2025 满分 · [CVPR 2025](https://arxiv.org/abs/2405.14979)
- **TRELLIS**（2026-06-01）— 统一结构化隐空间（SLAT）+ 20亿参数整流流 Transformer，支持多格式输出与局部三维编辑，微软亚洲研究院 · [CVPR 2025 Highlight](https://arxiv.org/abs/2412.01506)
- **Prometheus**（2026-06-04）— 视图条件多平面表示将 LDM 扩展为三维感知生成器，秒级 Text-to-3D，告别 SDS 逐步优化伪影 · [CVPR 2025](https://arxiv.org/abs/2412.21117)
- **Turbo3D**（2026-06-09）— 双教师蒸馏 + Latent GS-LRM 全潜空间流水线，0.35 秒完成 Text-to-3D，CMU × Adobe × MIT · [CVPR 2025](https://arxiv.org/abs/2412.04470)
- **WorldGen**（2026-06-17）— 首个从文本生成可漫游交互式三维世界的端到端框架，导航网格约束 + 组合式拆解增强，输出直接兼容游戏引擎，Meta × Oxford · [CVPR 2026](https://arxiv.org/abs/2511.16825)
- **CAT3D**（2026-06-25）— 多视图扩散模型模拟真实捕捉流程，单张图像一分钟内创建完整三维场景 · [NeurIPS 2024](https://arxiv.org/abs/2405.10314)
- **Realiz3D**（2026-07-03）— 领域感知学习框架将"域身份"与"3D 控制信号"解耦，实现强 3D 一致性与显著更高的真实感，Meta AI × Technion · [CVPR 2026](https://arxiv.org/abs/2605.13852)
- **LGM**（2026-07-08）— 多视角高斯特征 + 非对称 U-Net，5 秒从文本/单图生成 512 分辨率高保真 3D 资产，ECCV 2024 Oral · [ECCV 2024 Oral](https://arxiv.org/abs/2402.05054)
- **DreamGaussian**（2026-07-16）— 首个将 3DGS 引入 3D 生成，逐步稠密化 + 网格提取精化，单图生成 3D 仅需 2 分钟，加速 10×，ICLR 2024 Oral · [ICLR 2024 Oral](https://arxiv.org/abs/2309.16653)
- **DiffusionGS**（2026-07-28）— 将高斯泼溅嵌入扩散去噪器的单阶段三维扩散模型，像素对齐高斯基元预测保证视图一致性，场景-物体混合训练，ICCV 2025 · [ICCV 2025](https://arxiv.org/abs/2411.14384)
- **OctGPT**（2026-07-30）— 基于八叉树的多尺度自回归三维形状生成，训练加速 13 倍、生成加速 69 倍，性能匹敌 SOTA 扩散模型，SIGGRAPH 2025 · [SIGGRAPH 2025](https://arxiv.org/abs/2504.09975)
- **AR3D-R1**（2026-08-05）— 首次系统性研究 RL 在 3D 生成中的应用，Hi-GRPO 分层 RL 训练范式，首个 RL 增强 Text-to-3D 模型，CVPR 2026 · [CVPR 2026](https://arxiv.org/abs/2512.10949)
- **Unique3D**（2026-08-12）— RGB+法线联合多视图生成 + ISOMER 即时网格重建，30 秒从单图生成高保真网格，清华大学 · [NeurIPS 2024](https://arxiv.org/abs/2405.20343)
- **Nabla-R2D3**（2026-08-25）— 首个用 2D 奖励对齐 3D 原生扩散模型的 RL 框架，Nabla-GFlowNet 梯度匹配避免奖励作弊与先验遗忘，NeurIPS 2025 · [NeurIPS 2025](https://arxiv.org/abs/2506.15684)
- **ForgeDreamer**（2026-08-27）— 多专家 LoRA 师生蒸馏解决工业语义适配 + 跨视角超图几何增强，工业文本到三维生成超越现有方法，CVPR 2026 Findings · [CVPR 2026 Findings](https://arxiv.org/abs/2603.09266)
- **Dehallu3D**（2026-09-09）— 相邻视图一致性约束消除单图三维生成中的幻觉离群点，即插即用优化模块 + ORM 离群风险度量，CVPR 2026 · [CVPR 2026](https://arxiv.org/abs/2603.01601)
- **Direct3D-S2**（2026-09-11）— 基于空间稀疏注意力的超大规模三维生成框架，仅 8 卡即可训练 1024³ 分辨率模型，前向 3.9×/反向 9.6× 加速，NeurIPS 2025 · [NeurIPS 2025](https://arxiv.org/abs/2505.17412)
- **PartCrafter**（2026-09-22）— 首个单图端到端联合生成多个语义可分解三维网格部件的结构化生成模型，组合式隐空间 + 层级注意力，北大 × CMU × ByteDance · [NeurIPS 2025](https://arxiv.org/abs/2506.05573)
- **CLAY**（2026-10-22）— 3D 原生 1.5B 参数隐空间扩散 Transformer 大模型，多分辨率 VAE 编码神经场几何 + 多视角材质扩散生成 2K PBR 纹理，SIGGRAPH 2024 最佳论文提名 · [SIGGRAPH 2024](https://arxiv.org/abs/2406.13897)
- **Wonder3D**（2026-11-11）— 跨域扩散模型联合生成几何纹理一致的多视图 RGB 与法线图 + 法线融合引导 SDF 重建，2~3 分钟从单图生成高保真带纹理网格，香港大学 × 清华大学 × 马普所 · [CVPR 2024](https://arxiv.org/abs/2310.15008)
- **OmniPart**（2026-11-19）— 部件感知 3D 生成新范式：自回归包围盒结构规划 + 空间条件整流流并行合成全部可编辑部件，语义解耦与结构内聚兼得，香港大学 × VAST · [SIGGRAPH Asia 2025](https://arxiv.org/abs/2507.06165)
- **Era3D**（2026-11-30）— 首个扩散式相机参数（焦距/仰角）预测模块根治输入相机先验失配畸变 + 行注意力以极线先验替代稠密多视图注意力（复杂度降 12 倍），512×512 高分辨率六视图生成成为单图到 3D 管线被广泛复用的组件，香港科技大学等 · [NeurIPS 2024](https://arxiv.org/abs/2405.11616)

### 🪟 九、3DGS 透明表面建模（Transparent Surface Modeling）

研究如何在 3D Gaussian Splatting 框架中建模玻璃、水面等透明/半透明界面，通过辐射传输分解实现物理一致的反射与透射渲染。

- **GLINT**（2026-05-04）— 分解高斯辐射传输建模场景级透明表面，无需显式分割 mask 即可自动定位透明区域，NAVER LABS · [CVPR 2026 Oral](https://arxiv.org/abs/2603.26181)

### 🔍 十、多视图稠密匹配与三维重建（MVS / Dense Matching）

研究从多张图像建立稠密、一致的像素级对应关系，为 SfM 和三维重建提供高精度轨迹，突破成对匹配范式，追求全局几何一致性。

- **MV-RoMa**（2026-05-05）— 首个多视图稠密匹配模型，Track-Guided 多视图编码器 + 像素对齐精炼器，SfM 全面超越稀疏/稠密匹配基线 · [CVPR 2026](https://arxiv.org/abs/2603.27542)
- **MVSAnywhere**（2026-05-27）— 首个零样本通用 MVS 模型，成本体积块化 + 单/多目线索自适应融合，任意场景任意深度范围跨域 SOTA，Niantic Labs · [CVPR 2025](https://arxiv.org/abs/2503.22430)
- **MV-DUSt3R+**（2026-06-12）— 单阶段前馈多视图重建，跨参考视图注意力消除单参考依赖，2 秒完成无需标定，Meta Reality Labs × UIUC · [CVPR 2025 Oral](https://arxiv.org/abs/2412.06974)
- **Murre**（2026-06-22）— SfM 稀疏点云引导扩散模型单目深度估计，绕过传统多视图匹配，室内/街景/航拍多场景超越 SOTA MVS，浙江大学 · [CVPR 2025](https://arxiv.org/abs/2503.14483)
- **HAMSt3R**（2026-06-30）— 将 MASt3R 扩展为联合重建人体与场景的前馈网络，DUNE 蒸馏编码器融合场景几何与人体结构先验，人体中心基准 SOTA，NAVER LABS Europe · [ICCV 2025](https://arxiv.org/abs/2508.16433)
- **MonoMVSNet**（2026-07-07）— 单目基础模型先验引导的 MVS 网络，跨视图位置编码深度融合单目特征与多视图几何，Tanks-and-Temples 双基准第一 · [ICCV 2025](https://arxiv.org/abs/2507.11333)
- **DriveMVS**（2026-07-23）— LiDAR 提示的时空多视图立体网络，三线索融合器协同单目/度量/几何线索，时空解码器保障跨帧一致性，自动驾驶 MVS SOTA · [CVPR 2026](https://arxiv.org/abs/2603.03765)
- **AMB3R**（2026-08-07）— 体积后端范式升级点图回归，免训练扩展至 VO/SfM，前馈模型首次系统性超越优化型 SLAM/SfM，CVPR 2026 Highlight · [CVPR 2026 Highlight](https://arxiv.org/abs/2511.20343)
- **MVSFormer++**（2026-08-14）— DINOv2 侧视图注意力跨视图注入，揭示 Transformer 在 MVS 中的关键设计细节，DTU/Tanks-and-Temples SOTA · [ICLR 2024](https://arxiv.org/abs/2401.11673)
- **SPE-MVS**（2026-09-02）— 空间位置编码 + 单目深度先验增强代价体匹配，在弱纹理/非朗伯面等光度匹配失效区域显著提升 MVS 重建质量，DTU/T&T 双基准 SOTA · [CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_SPE-MVS_Spatial_Position_Encoding_Enhanced_Multi-View_Stereo_with_Monocular_Depth_CVPR_2026_paper.html)
- **MVSplat**（2026-09-15）— 平面扫描代价体积精准定位高斯中心，从稀疏多视图高效前馈重建三维高斯，仅约 10% 参数、2× 推理速度超越 pixelSplat · [ECCV 2024](https://arxiv.org/abs/2403.14627)
- **GoMVS**（2026-10-16）— 表面法线驱动的几何一致代价聚合（GCP 模块），在深度假设空间建立相邻-参考对应后传播代价，DTU/T&T/ETH3D 三基准 SOTA，T&T Advanced 榜单第一 · [CVPR 2024](https://arxiv.org/abs/2404.07992)
- **MVSGaussian**（2026-11-10）— MVS 深度估计直接解码几何感知高斯表示，混合高斯渲染兼顾泛化质量与实时速度，多视图几何一致聚合支撑 10 秒级逐场景微调，华中科技大学 × NTU · [ECCV 2024](https://arxiv.org/abs/2405.12218)
- **BridgeMVS**（2026-12-04）— 首个把 MVS 与单目深度的融合从单向注入升级为双向动态互惠（mono-to-cost 精化代价体 + cost-to-mono 校准尺度一致性），BDF 即插即用嵌入级联 MVS 框架，DTU/T&T/ETH3D 全面 SOTA、T&T Intermediate 与 Advanced 双榜第一，北京科技大学 · [NeurIPS 2026](https://arxiv.org/abs/2611.30787)

### 🌐 十一、NeRF / 逆向渲染（NeRF / Inverse Rendering）

研究基于神经辐射场的场景表示与逆向渲染方法，联合估计场景几何、材质与光照，实现物理一致的新视角合成与重光照。

- **PBR-NeRF**（2026-05-11）— 基于物理渲染理论的 NeRF 逆向渲染，两个新颖物理先验约束材质估计，ETH Zürich · [CVPR 2025](https://arxiv.org/abs/2412.09680)
- **DiffusionRenderer**（2026-05-18）— 视频扩散模型驱动的神经逆向与正向渲染统一框架，G-buffer 估计 + 重光照，NVIDIA Research，CVPR 2025 Oral · [CVPR 2025 Oral](https://arxiv.org/abs/2501.18590)
- **Neural Inverse Rendering from Propagating Light**（2026-05-26）— 首个物理驱动的瞬态神经逆向渲染，时间分辨辐射缓存建模多次弹射间接光，CVPR 2025 最佳学生论文，多伦多大学 × CMU · [CVPR 2025 Best Student Paper](https://arxiv.org/abs/2506.05347)
- **LIRM**（2026-06-11）— 推理时逆向渲染学习，每场景 20 min 自标定从零恢复几何 + 材质 + HDR 光照，Meta Reality Labs · [CVPR 2025 Oral](https://arxiv.org/abs/2504.20026)
- **SVG-IR**（2026-06-19）— 空间变化高斯表示允许每高斯拥有变化材质与法线，物理间接光照模型，重光照 PSNR 超 NeRF 2.5 dB，南京大学 · [CVPR 2025](https://arxiv.org/abs/2504.06815)
- **NeRF Emitter**（2026-06-29）— NeRF 作为非远距离环境发射器建模空间变化光照，物理逆向渲染精准重建几何与材质，清华大学 × UC Irvine · [SIGGRAPH 2024](https://arxiv.org/abs/2402.04829)
- **GaussianShader**（2026-07-09）— 简化着色函数赋予 3D 高斯反射表面建模能力，最短轴法线估计 + 球谐着色，PSNR 超 3DGS 1.57 dB，优化快 Ref-NeRF 40 倍 · [CVPR 2024](https://arxiv.org/abs/2311.17977)
- **Relightable 3D Gaussians**（2026-10-20）— 给 3D 高斯外挂法线/BRDF/入射光属性，BVH 点基光线追踪预计算可见性，真实阴影 + 0.9 小时快速训练，南京大学 · [ECCV 2024](https://arxiv.org/abs/2311.16043)

### 🏷️ 十二、3DGS 场景理解与语义编码（3DGS Scene Understanding）

研究将语义信息、开放词汇特征嵌入 3D Gaussian 表示，实现开放词汇分割、场景编辑等高层理解任务。

- **Chorus**（2026-06-10）— 首个多教师预训练 3DGS 场景编码器，SigLIP2+DINOv3+PE-Spatial 三教师蒸馏统一语义/实例/空间感知，ETH Zürich · [CVPR 2026 Oral](https://arxiv.org/abs/2512.17817)
- **SceneSplat**（2026-07-10）— 首个原生 3DGS 场景理解大规模预训练框架，视觉语言预训练 + 自监督学习，构建 SceneSplat-7K 数据集（7916 场景），ETH Zürich · [ICCV 2025 Oral](https://arxiv.org/abs/2503.18052)
- **LangSplat**（2026-10-19）— 首个将开放词汇 3D 语言场从 NeRF 搬到 3DGS，SAM 层级语义 + 场景专属语言自编码器，1440×1080 下查询比 LERF 快 199 倍，清华大学 × 哈佛大学 · [CVPR 2024 Highlight](https://arxiv.org/abs/2312.16084)

### 📐 十三、3DGS 表面重建（3DGS Surface Reconstruction）

研究如何从 3D Gaussian Splatting 表示中提取高质量、几何精确的表面与网格，通过折叠高斯、正则化约束等手段弥合辐射场渲染与几何重建之间的鸿沟。

- **2DGS**（2026-07-15）— 将 3D 高斯折叠为 2D 定向圆盘，深度畸变 + 法线一致性正则化，同时实现 SOTA 渲染与表面重建，SIGGRAPH 2024 · [SIGGRAPH 2024](https://arxiv.org/abs/2403.17888)
- **GSPrior**（2026-07-21）— 自约束 TSDF 先验引导高斯贴合表面，带宽渐进收缩实现高保真表面重建，CVPR 2026 · [CVPR 2026](https://arxiv.org/abs/2603.19682)
- **GOF**（2026-09-18）— 基于 ray-tracing 体渲染的 Gaussian Opacity Fields 直接识别 level set 提取表面，无需 Poisson/TSDF 融合，Marching Tetrahedra 自适应网格提取，SIGGRAPH Asia 2024 · [SIGGRAPH Asia 2024](https://arxiv.org/abs/2404.10772)
- **RaDe-GS**（2026-10-15）— 光栅化求解通用 3D 高斯的深度/法线图，不改基元实现 DTU 0.69mm Chamfer 媲美 NeuraLangelo，保持 3DGS 原生效率，ACM TOG · [ACM TOG](https://arxiv.org/abs/2406.01467)

### ⚡ 十四、3DGS 物理仿真与交互（Physics Simulation & Interaction）

研究将物理仿真（脆性断裂、碰撞检测等）嵌入 3D Gaussian Splatting 表示，实现具有物理真实感的动态三维场景模拟。

- **GaussianFluent**（2026-08-04）— 首次将脆性断裂物理仿真引入 3DGS，生成模型补全体积内部 + CD-MPM 高速断裂仿真，CVPR 2026 Award Candidate · [CVPR 2026 Award Candidate](https://arxiv.org/abs/2601.09265)
- **PhysDreamer**（2026-10-23）— 首次将视频扩散模型动力学先验蒸馏进 MPM 物理仿真，优化空间材质场赋予静态 3DGS 物体交互动力学，用户研究真实性超 PhysGaussian，MIT × 斯坦福 · [ECCV 2024 Oral](https://arxiv.org/abs/2404.13026)

### 🤖 十五、机器人（Robotics）

研究机器人操作、视觉-语言-动作（VLA）模型、具身智能与仿真到真机迁移等机器人学习方法，探索通用机器人策略新范式。

- **OpenVLA**（2026-10-09）— 首个开源通才视觉-语言-动作模型，7B 参数在 970k 真机演示上训练，29 项任务成功率超 RT-2-X (55B) 16.5%，支持消费级 GPU LoRA 微调，斯坦福 × UC Berkeley × Google DeepMind · [CoRL 2024](https://arxiv.org/abs/2406.09246)
- **UMI**（2026-10-14）— 手持式夹爪的人类演示采集框架，免机器人本体免标定，采集速度达人类手速 48%、比遥操作快 3 倍，相对轨迹动作表示实现策略跨本体零样本部署，斯坦福 × 哥伦比亚大学 × 丰田研究院 · [RSS 2024](https://arxiv.org/abs/2402.10329)
- **RDT-1B**（2026-10-29）— 全球最大双臂操作扩散基础模型（1.2B 参数），物理可解释统一动作空间统一异构机器人动作表示，可扩展 Transformer 捕捉机器人动作数据的高频非线性，1~5 条演示即可学会新技能，清华 TSAIL · [ICLR 2025](https://arxiv.org/abs/2410.07864)
- **3D Diffuser Actor**（2026-11-03）— 首个统一扩散策略与 3D 场景表征的操作策略：噪声末端轨迹被 token 化进 3D 场景，用 3D 相对位置注意力与视觉/语言 token 联合推理，RLBench 多视图绝对 +18.1%、单视图 +13.1%，CALVIN +9%，CMU · [CoRL 2024](https://arxiv.org/abs/2402.10885)
- **HumanPlus**（2026-11-09）— 人形机器人全栈系统：仿真 RL 低层策略 sim-to-real 后仅用单 RGB 相机实时跟随人体全身与手部运动（shadowing），以 shadowing 为遥操作接口采集全身真机数据，≤40 条演示自主完成穿鞋、叠衣、货架取物等任务（成功率 60-100%），斯坦福 · [CoRL 2024](https://arxiv.org/abs/2406.10454)
- **RoboCasa**（2026-11-17）— 大规模厨房场景通用机器人仿真框架：120 厨房场景 + 2500+ 物体资产由文生 3D/文生图模型增强多样性，GPT-4 指导生成 100 个复合任务，人类演示 + MimicGen 式自动轨迹生成放大数据规模并验证合成数据 Scaling Law，UT Austin × NVIDIA · [RSS 2024](https://arxiv.org/abs/2406.02523)
- **Mobile ALOHA**（2026-11-23）— 低成本全身遥操作系统：ALOHA 双臂 + Tracer 移动底盘 + "车随人走"位姿映射接口，约 3.2 万美元实现单人同步采集底盘+双臂演示数据，每任务 50 条演示 + 静态数据 co-training 自主完成炒虾装盘、乘电梯等长视距移动操作任务，斯坦福 · [CoRL 2024](https://arxiv.org/abs/2401.02117)
- **ReKep**（2026-12-02）— 把操作任务表示为可优化的关系关键点约束序列（子目标 + 路径约束），DINOv2+SAM 自动提取关键点、GPT-4o 直接生成约束代码，分层优化 10Hz 实时闭环带来原生反应式行为，双真机平台零任务数据完成多阶段双臂操作，斯坦福等 · [CoRL 2024](https://arxiv.org/abs/2409.01652)

### 🌊 十六、Flow Matching 生成（Flow Matching）

研究以流匹配（Flow Matching / Rectified Flow）为核心的生成建模范式，涵盖图像、视频、3D 资产及机器人连续控制策略等任务的高效训练、采样与优化。

- **ReinFlow**（2026-10-12）— 首个能稳定微调一系列流匹配策略的在线 RL 框架，向确定性流注入可学习噪声转为离散马尔可夫过程实现精确似然计算，足式运动奖励平均净增 135.4%、较 DPPO 省 82.6% 墙钟时间，CMU × 清华 × NUS · [NeurIPS 2025](https://arxiv.org/abs/2505.22094)
- **MeshFlow**（2026-10-30）— MeshVAE 将连续顶点与离散拓扑压缩进无量化连续隐空间（token 向量数较朴素 tokenizer 少 72 倍），Rectified Flow DiT 并行生成全部顶点与连接，较最快自回归网格生成器提速 18 倍，Meta AI × 港科大 · [CVPR 2026 Highlight](https://arxiv.org/abs/2606.04621)
- **Self Forcing**（2026-11-04）— 训练时以 KV cache 自回归 rollout 模拟推理、用整段视频分布匹配损失弥合自回归视频扩散的训练-测试鸿沟，单张 H100 实现 17 FPS、0.69 秒首帧延迟的实时流式生成，Adobe Research × UT Austin · [NeurIPS 2025 Spotlight](https://arxiv.org/abs/2506.08009)
- **MeanFlow**（2026-11-18）— 用平均速度场取代流匹配的瞬时速度场，由平均-瞬时速度恒等式从头训练单步生成模型，ImageNet 256×256 上 1-NFE FID 3.43（较此前最佳提升近 70%），无需预训练/蒸馏/课程学习，MIT × CMU（何恺明团队）· [NeurIPS 2025 Oral](https://arxiv.org/abs/2505.13447)
- **SANA**（2026-12-03）— 32× 深度压缩自编码器 DC-AE + 线性注意力 DiT + decoder-only LLM 文本编码器 + Flow-DPM-Solver 四件套，0.6B 参数对标 Flux-12B（小 20 倍、吞吐快 100+ 倍），16GB 笔记本 GPU 上 1 秒生成 1024² 图像、支持 4096² 分辨率，NVIDIA × MIT × 清华大学 · [ICLR 2025 Oral](https://arxiv.org/abs/2410.10629)

---

## 说明

本文档由 CatDesk 自动维护，收录每日三维重建方向顶会/顶刊论文推荐（来源：CVPR、ICCV、ECCV、SIGGRAPH、NeurIPS、TPAMI、IJCV 等）。

重点子方向：3D Gaussian Splatting、多视图立体重建（MVS）、SLAM / 实时三维重建。

---

## 论文列表

### 2026-04-13

**AnchorSplat: Feed-Forward 3D Gaussian Splatting with 3D Geometric Priors**
**基于三维几何先验的前馈式三维高斯泼溅**

![AnchorSplat 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/231899831392?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Xiaoxue Zhang, Xiaoxu Zheng, Yixuan Yin, Tiao Zhao, Kaihua Tang, Michael Bi Mi, Zhan Xu, Dave Zhenyu Chen
- **链接**：https://arxiv.org/abs/2604.07053

**核心内容**：提出 AnchorSplat，一种前馈式 3DGS 框架，以三维几何先验（稀疏点云/体素/RGB-D 点云）为锚点，直接在 3D 空间中生成高斯基元，打破了传统像素对齐范式。引入 Gaussian Refiner 模块进行轻量级精细化，在 ScanNet++ v2 NVS 基准上达到 SOTA。

**亮点**：

1. 锚点对齐高斯表示，不依赖图像分辨率和视角数量，视角一致性显著提升
2. 大幅减少高斯基元数量，兼顾计算效率与重建保真度
3. Gaussian Refiner 仅需少量前向传播即可精细化，部署灵活

### 2026-04-14

**SparseSplat: Towards Applicable Feed-Forward 3D Gaussian Splatting with Pixel-Unaligned Prediction**
**面向实用的前馈式三维高斯泼溅：像素非对齐预测**

![SparseSplat 方法概览图](https://km.sankuai.com/api/file/cdn/2756902383/232104776489?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Zicheng Zhang, Xiangting Meng, Ke Wu, Wenchao Ding
- **链接**：https://arxiv.org/abs/2604.03069

**核心内容**：提出 SparseSplat，首个能根据场景结构和局部区域信息丰富度自适应调整高斯密度的前馈式 3DGS 模型。通过基于熵的概率采样策略，在纹理稀少区域生成大而稀疏的高斯基元，在信息丰富区域分配小而密集的高斯基元，生成高度紧凑的 3DGS 地图。同时设计了专用点云网络，高效编码局部上下文并解码为 3DGS 属性，解决了通用优化流程与前馈模型之间的感受野不匹配问题。实验表明，SparseSplat 仅用 22% 的高斯基元即可达到 SOTA 渲染质量，仅用 1.5% 的高斯基元仍能保持合理渲染质量。

**亮点**：

1. 首创基于熵的自适应高斯密度采样，打破像素对齐范式，仅用 22% 高斯基元即达 SOTA 渲染质量，极大降低存储与计算开销
2. 专用点云网络解决感受野不匹配问题，局部上下文编码更精准，属性回归更高效，适合 AR/VR 和机器人等下游任务
3. 极致压缩潜力突出：仅保留 1.5% 高斯基元仍可维持合理渲染质量，为实时三维重建在资源受限设备上的部署提供新思路

### 2026-04-15

**UniSplat: Learning 3D Representations for Spatial Intelligence from Unposed Multi-View Images**
**UniSplat：从无位姿多视图图像学习空间智能三维表示**

![UniSplat 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/232347315434?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Bo Zhou, Qiuxia Lai, Zeren Sun, Xiangbo Shu, Yazhou Yao, Wenguan Wang
- **链接**：https://arxiv.org/abs/2604.10573

**核心内容**：提出 UniSplat，一种前馈式框架，旨在从无位姿（unposed）稀疏多视图图像中学习统一的三维表示，为空间智能（场景理解、具身 AI）提供感知基础。框架包含三大核心组件：① 双重掩码策略（dual-masking），同时对编码器和解码器 token 进行掩码，并将解码器掩码集中于几何丰富区域，迫使模型从不完整视觉线索中推断结构信息，从而在无位姿输入下也能获得几何感知表示；② 由粗到细的高斯泼溅策略（coarse-to-fine Gaussian splatting），通过逐步精细化辐射场来减少外观与语义之间的不一致；③ 位姿条件重校准机制（pose-conditioned recalibration），将预测的三维点云和语义图重投影到图像平面，与 RGB 和语义预测对齐，确保几何-语义跨任务一致性。

**亮点**：

1. 无位姿输入下的几何感知学习：双重掩码策略强制模型从不完整视觉线索中推断三维结构，无需相机位姿即可获得高质量几何感知表示，大幅降低数据采集门槛
2. 几何-语义跨任务一致性保障：位姿条件重校准机制通过重投影对齐，解决了多任务头之间的几何-语义不匹配问题，实现外观、几何、语义的统一三维表示
3. 空间智能基础模型潜力：UniSplat 生成的统一三维表示在稀疏视图、无位姿等挑战性条件下具有强泛化能力，可直接服务于场景理解和具身 AI 等下游任务

### 2026-04-16

**tttLRM: Test-Time Training for Long Context and Autoregressive 3D Reconstruction**
**tttLRM：面向长上下文自回归三维重建的测试时训练**

![tttLRM 论文框架图](https://km.sankuai.com/api/file/cdn/2756902383/232765023254?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Chen Wang, Hao Tan, Wang Yifan, Zhiqin Chen, Yuheng Liu, Kalyan Sunkavalli, Sai Bi, Lingjie Liu, Yiwei Hu（University of Pennsylvania / Adobe Research / UCI）
- **链接**：https://arxiv.org/abs/2602.20160

**核心内容**：提出 tttLRM，一种新型大规模三维重建模型，将测试时训练（Test-Time Training, TTT）层引入三维重建任务，实现具有线性计算复杂度的长上下文自回归三维重建。其核心思想是将多幅图像观测压缩到 TTT 层的"快速权重"（fast weights）中，形成隐空间中的隐式三维表示，可解码为高斯泼溅（Gaussian Splats）等显式格式用于下游应用。在线学习变体支持从流式观测中进行渐进式三维重建与精细化。实验表明，在新视角合成任务上预训练可有效迁移到显式三维建模，在前馈三维高斯重建上超越现有最优方法，同时兼顾物体级和场景级重建。

**亮点**：

1. TTT 层赋能长上下文重建：将多视图观测压缩为快速权重隐式表示，以线性复杂度支持任意数量视角输入，突破以往前馈重建模型视角数量受限的瓶颈
2. 在线渐进式重建能力：在线学习变体支持从流式观测中逐步积累和精细化三维场景，天然适配 SLAM 和机器人实时感知等在线应用场景
3. 跨任务预训练迁移：在新视角合成任务上预训练后有效迁移到显式三维重建（高斯泼溅），在物体级与场景级重建基准上均超越现有 SOTA，验证了预训练策略的通用性

### 2026-04-17

**IDESplat: Iterative Depth Probability Estimation for Generalizable 3D Gaussian Splatting**
**IDESplat：面向可泛化三维高斯泼溅的迭代深度概率估计**

![IDESplat 方法示意图](https://km.sankuai.com/api/file/cdn/2756902383/232810435812?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Wei Long, Haifeng Wu, Shiyin Jiang, Jinhua Zhang, Xinchun Ji, Shuhang Gu
- **链接**：https://arxiv.org/abs/2601.03824

**核心内容**：提出 IDESplat，一种可泛化前馈式 3DGS 框架，通过迭代深度概率估计来精准预测高斯球中心（Gaussian means）。现有方法通常仅用单次 warp 操作估计深度概率，难以充分利用跨视角几何线索，导致深度图不稳定且粗糙。IDESplat 引入深度概率增强单元（DPBU），通过级联 warp 操作生成极线注意力图并以乘法方式融合，消除单次 warp 的固有不稳定性；再通过堆叠多个 DPBU 构建迭代深度估计流程，逐步筛选高置信度深度候选，最终得到精确的深度图和高斯球中心。在 RealEstate10K、ACID 和 DL3DV 数据集上，IDESplat 以实时效率达到 SOTA 重建质量：在 RE10K 上以仅 10.7% 的参数量和 70% 的显存，PSNR 超越 DepthSplat 0.33 dB；在跨数据集 DTU 实验中 PSNR 提升 2.95 dB，展现出强泛化能力。

**亮点**：

1. 迭代深度概率增强（DPBU）：通过级联 warp 操作的极线注意力图乘法融合，彻底消除单次 warp 的不稳定性，逐步精炼深度候选，使高斯球中心预测更精准，在 RE10K 上仅用 10.7% 参数量即超越 DepthSplat
2. 极强跨数据集泛化能力：在 DTU 跨数据集实验中 PSNR 提升 2.95 dB，证明迭代深度估计策略能有效捕获跨视角几何一致性，泛化到未见场景
3. 轻量高效实时推理：以 70% 显存占用实现实时渲染效率，兼顾重建质量与计算资源，适合在资源受限设备上部署可泛化三维重建系统

### 2026-04-21

**C3G: Learning Compact 3D Representations with 2K Gaussians**
**C3G：基于 2K 高斯的紧凑三维表示学习**

![C3G 论文框架图](https://km.sankuai.com/api/file/cdn/2756902383/233511837691?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Honggyu An, Jaewoo Jung, Mungyeom Kim, Sunghwan Hong, Chaehyun Kim, Kazumi Fukuda, Minkyeong Jeon, Jisang Han, Takuya Narihira, Hyuna Ko, Junsu Kim, Yuki Mitsufuji, Seungryong Kim（KAIST / Sony AI）
- **链接**：https://arxiv.org/abs/2512.04021

**核心内容**：提出 C3G，一种新型前馈式三维重建框架，通过仅在关键空间位置估计约 2K 个紧凑高斯（3D Gaussians）来完成无位姿稀疏视图的三维场景重建与理解。其核心创新在于引入可学习 token，通过自注意力机制聚合多视图特征，指导高斯基元的空间分配，确保每个高斯基元都整合了跨视角的相关视觉特征；同时利用所学习的注意力模式高效完成特征上升（feature lifting）。相比以往按像素生成大量冗余高斯基元的方法，C3G 在显著降低显存开销的同时，提升了多视图特征聚合质量，在无位姿新视角合成、三维开放词汇分割和视角不变特征聚合等任务上均达到 SOTA。

**亮点**：

1. 极致紧凑的高斯表示：仅用 2K 个高斯基元完成场景重建，打破了以往前馈重建方法按像素密集分配高斯导致冗余爆炸的范式，在大幅降低内存开销的同时保持高质量重建效果
2. 可学习 token 驱动的特征聚合：通过自注意力机制让每个高斯 token 自适应地整合多视角特征，解决了稀疏视图下多视图特征聚合次优的问题，同时注意力模式可直接复用于 feature lifting，无需额外模块
3. 重建与理解统一框架：同一紧凑表示同时支持新视角合成（重建）和三维开放词汇分割（理解），在两类任务上均超越现有方法，验证了紧凑几何表示作为通用三维特征载体的潜力

### 2026-04-22

**Proxy-GS: Unified Occlusion Priors for Training and Inference in Structured 3D Gaussian Splatting**
**Proxy-GS：面向结构化三维高斯泼溅训练与推理的统一遮挡先验**

![Proxy-GS teaser](https://km.sankuai.com/api/file/cdn/2756902383/233640437357?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Oral（满分论文）
- **作者**：Yuanyuan Gao, Yuning Gong, Yifei Liu, Li Jingfeng, Dingwen Zhang, Yanci Zhang, Dan Xu, Xiao Sun, Zhihang Zhong（上海交通大学 / 上海人工智能实验室 / 西北工业大学 / 四川大学 / 香港科技大学）
- **链接**：https://arxiv.org/abs/2509.24421

**核心内容**：现有基于 MLP 的结构化 3DGS 方法（如 Scaffold-GS、Octree-GS）通过神经解码器动态生成高斯属性，提升了视角相关细节的建模能力，但在遮挡密集场景中仍存在大量冗余高斯基元，导致渲染效率低下。Proxy-GS 提出利用轻量级代理网格（proxy mesh）引入统一的遮挡先验，在推理阶段通过代理系统以不到 1ms 的速度生成 1000×1000 分辨率的精确遮挡深度图，用于剔除被遮挡的锚点和高斯基元以加速渲染；在训练阶段引导高斯增密沿代理表面生长，避免遮挡区域的无效增密，并通过偏移使高斯基元更好地贴合代理几何，从而提升渲染质量。在 MatrixCity Streets 等遮挡密集数据集上，Proxy-GS 相比 Octree-GS 实现了超过 2.5 倍的渲染加速，同时显著提升渲染质量。

**亮点**：

1. 统一遮挡先验框架：首次将代理网格引入结构化 3DGS 的训练与推理两个阶段，用同一套遮挡深度图同时指导推理时的高斯剔除（加速渲染）和训练时的增密策略（提升质量），实现了训练-推理一致的遮挡感知优化
2. 极速代理系统：核心代理系统可在 1ms 内生成 1000×1000 分辨率的精确遮挡深度图，计算开销极低，在遮挡密集的大规模城市场景（MatrixCity Streets）中实现超过 2.5 倍渲染加速，为 3DGS 在 AR/VR 等实时应用场景的落地提供了新方案
3. 即插即用的通用性：Proxy-GS 作为插件式模块可与多种 MLP-based 3DGS 渲染器（Scaffold-GS、Octree-GS 等）无缝集成，无需修改底层渲染架构，具有良好的通用性和可扩展性，且获得 CVPR 2026 满分 Oral 认可

### 2026-04-23

**NimbusGS: Unified 3D Scene Reconstruction under Hybrid Weather**
**恶劣混合天气下的统一三维场景重建**

![NimbusGS框架图](https://km.sankuai.com/api/file/cdn/2756902383/233857555703?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Yanying Li, Jinyang Li, Shengfeng He, Yangyang Xu, Junyu Dong, Yong Du（中国海洋大学 / 华南理工大学）
- **链接**：https://arxiv.org/abs/2603.27228

**核心内容**：NimbusGS 提出了一个统一框架，用于从多视图退化图像（雾、雨、雪及其混合天气）中重建高质量三维场景。现有方法通常针对单一天气类型设计，泛化能力有限。NimbusGS 将天气退化分解为两类：一是跨视图一致的连续介质（如大气散射、光线衰减），用全局传输场（global transmission field）建模；二是每帧独立的动态粒子（如雨滴、雪花），用逐视图粒子残差（per-view particulate residuals）建模。在此基础上，NimbusGS 还引入了几何引导的梯度缩放机制（geometry-guided gradient scaling），缓解严重能见度退化时三维高斯表示自监督优化过程中的梯度失衡问题，从而在多种天气条件下稳定学习准确几何。实验表明，NimbusGS 在多样且高难度天气场景下的几何重建质量均超越了各类天气专用方法。

**亮点**：

1. 双分量天气退化分解：首次将复杂的混合天气退化系统地分解为全局传输场（静态大气效应，跨视图一致）和逐视图粒子残差（动态瞬态扰动，每帧独立）两部分，物理建模清晰，可同时处理雾、雨、雪及任意组合天气，突破了现有单一天气专用方法的局限
2. 几何引导梯度缩放：针对强退化（低能见度）场景下三维高斯自监督优化中梯度失衡导致几何学习不稳定的痛点，提出几何引导的梯度缩放机制，有效稳定训练过程并显著提升几何重建精度，使 NimbusGS 在所有天气类型上均超越任务专用方法
3. 统一框架泛化能力强：NimbusGS 无需为每种天气单独训练或调参，单一模型即可处理多种及混合天气输入，在实际部署中更具实用价值，为自动驾驶、机器人导航等恶劣天气下的三维感知重建提供了全新解决方案

### 2026-09-03｜DualSplat: Robust 3D Gaussian Splatting via Pseudo-Mask Bootstrapping from Reconstruction Failures（DualSplat：基于重建失败伪掩码自举的鲁棒三维高斯泼溅）

**DualSplat: Robust 3D Gaussian Splatting via Pseudo-Mask Bootstrapping from Reconstruction Failures**
**DualSplat：基于重建失败伪掩码自举的鲁棒三维高斯泼溅**

**方向**：3DGS 场景鲁棒性（恶劣条件重建）　**来源**：CVPR 2026　**机构**：Beihang University（北京航空航天大学）· Peking University（北京大学）

- **作者**：Xu Wang, Zhiru Wang, Shiyun Xie, Chengwei Pan, Yisong Chen
- **链接**：[https://arxiv.org/abs/2604.21631](https://arxiv.org/abs/2604.21631) | 项目页：[lans1ot.github.io/DualSplat](https://lans1ot.github.io/DualSplat/) | 代码：[github.com/Lans1ot/DualSplat](https://github.com/Lans1ot/DualSplat) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_DualSplat_Robust_3D_Gaussian_Splatting_via_Pseudo-Mask_Bootstrapping_from_Reconstruction_CVPR_2026_paper.html)

**核心内容**：3D 高斯泼溅（3DGS）在新视角合成方面取得了显著成功，但当训练图像中包含瞬态物体（如行人、车辆等动态对象）时，其性能会严重下降。现有方法面临一个循环依赖问题：准确的瞬态检测需要良好的静态场景重建，而干净的重建又依赖于可靠的瞬态掩码。DualSplat 提出了一种"失败→先验"（Failure-to-Prior）范式来解决这一难题。该方法通过两阶段流程实现：首先进行保守的第一遍 3DGS 重建，利用不完整重建区域（即"失败"）来定位瞬态物体；然后将这些失败区域转化为物体级伪掩码（pseudo-masks），结合光度残差、特征匹配差异和 SAM2 实例边界来构建；最后利用这些伪掩码引导第二遍干净的 3DGS 优化，同时通过轻量 MLP 在线微调伪掩码，逐步从先验监督过渡到自一致性。在 RobustNeRF 和 NeRF On-the-go 数据集上的实验表明，DualSplat 在瞬态密集场景中显著超越现有基线方法。

**亮点**：

1. **"失败→先验"范式打破瞬态检测与干净重建的循环依赖**：现有方法陷入"瞬态检测需要良好重建→良好重建需要可靠瞬态掩码"的死循环。DualSplat 巧妙地将第一遍保守重建中的不完整碎片（失败区域）转化为定位瞬态物体的线索，将"失败"变成"先验"，用物体级伪掩码打破循环依赖。这一范式转变无需额外标注或预训练瞬态检测模型，仅依靠 3DGS 自身的重建失败信号即可启动整个流程，为瞬态鲁棒重建开辟了全新思路
2. **多线索融合的伪掩码构建 + MLP 在线微调，实现从先验到自一致性的平滑过渡**：DualSplat 结合三种互补线索（光度残差、特征不匹配、SAM2 实例边界）构建物体级伪掩码，有效定位瞬态区域。更重要的是，引入轻量 MLP 对伪掩码进行在线微调——训练初期依赖伪掩码先验监督，随着重建质量提升，逐渐过渡到自一致性监督，让第二遍重建逐步"忘记"可能不完美的先验、依赖自身几何一致性，从而避免伪掩码误差累积导致的次优解
3. **在瞬态密集场景中展现显著优势，为动态环境三维重建提供实用方案**：在 RobustNeRF 和 NeRF On-the-go 等具有挑战性的数据集上，DualSplat 在瞬态密集区域和整体重建质量上均显著超越现有基线方法。尤其在瞬态物体占比高的场景中，其优势更为明显——这是因为伪掩码能够精准定位并排除瞬态干扰，使第二遍重建专注于静态场景几何，从根本上解决了瞬态物体导致的伪影和几何退化问题

### 2026-04-24

**VAD-GS: Visibility-Aware Densification for 3D Gaussian Splatting in Dynamic Urban Scenes**
**动态城市场景中3D高斯泼溅的可见性感知致密化**

![VAD-GS：动态城市场景的可见性感知高斯致密化框架](https://km.sankuai.com/api/file/cdn/2756902383/234074110437?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Yikang Zhang, Rui Fan（同济大学）
- **链接**：https://arxiv.org/abs/2510.09364

**核心内容**：VAD-GS 针对动态、无界城市场景中 3D 高斯泼溅（3DGS）几何重建质量不足的问题，提出了一种可见性感知的致密化框架。在自动驾驶等城市场景中，相机视锥覆盖往往不均匀，导致初始点云存在大量空洞，标准的 3DGS 克隆/分裂致密化策略无法在无初始点的区域生成新高斯基元，从而引发畸变和伪影。VAD-GS 通过基于体素的可见性推理识别不可靠几何结构，利用多样性感知视图选择挑选最具信息量的支撑视图，再以块匹配多视图立体（patch matching MVS）重建缺失结构，为无初始点区域生成基于可靠几何先验的新高斯基元。在 Waymo 和 nuScenes 数据集上的实验表明，VAD-GS 在渲染质量和几何重建精度上均超越当前最优 3DGS 方法。

**亮点**：

1. 可见性感知的几何修复：首次将基于体素的可见性分析引入 3DGS 致密化流程，精准定位因视锥不重叠而缺失的几何区域，并通过多视图立体重建（patch matching MVS）主动填补空洞，彻底突破传统克隆/分裂策略仅能在已有点附近扩展的局限，实现对城市场景中任意缺失结构的主动修复
2. 多样性感知视图选择：设计了专门的多样性感知视图选择策略，为每个缺失区域自动筛选覆盖最全面、信息最丰富的支撑视图组合，有效保证后续 MVS 重建的精度，避免视图冗余导致的重建退化
3. 动态与静态对象几何双提升：VAD-GS 在 Waymo 和 nuScenes 上全面优于现有 3DGS 方法，不仅静态背景几何更完整准确，动态前景对象（如车辆、行人）的深度图和法线图质量也显著提升，对自动驾驶感知系统具有重要实用价值

### 2026-04-27

**VGGT: Visual Geometry Grounded Transformer**
**视觉几何基础 Transformer**

![VGGT：视觉几何基础Transformer架构示意图](https://km.sankuai.com/api/file/cdn/2756902383/234376404253?contentType=0&isNewContent=false)

- **来源**：CVPR 2025 Best Paper Award（最佳论文）
- **作者**：Jianyuan Wang, Minghao Chen, Nikita Karaev, Andrea Vedaldi, Christian Rupprecht, David Novotny（牛津大学 & Meta AI）
- **链接**：https://arxiv.org/abs/2503.11651

**核心内容**：VGGT 是一个纯前馈神经网络，能够直接从一张、几张乃至数百张输入视图中推理出场景的所有关键三维属性，包括相机参数、点图（point maps）、深度图以及三维点轨迹（3D point tracks）。传统三维重建方法依赖捆绑调整（Bundle Adjustment）等迭代优化手段，而 VGGT 完全摒弃了几何后处理步骤，实现了真正意义上的端到端三维几何推理。单张图像重建仅需不到 1 秒，却在相机参数估计、多视图深度估计、稠密点云重建和三维点跟踪等多个任务上超越了需要几何优化的竞争方法。此外，预训练的 VGGT 作为特征骨干网络，还能显著提升非刚性点跟踪和前馈式新视角合成等下游任务的性能，展示了其作为通用三维视觉基础模型的巨大潜力。

**亮点**：

1. 端到端统一三维推理：VGGT 首次以单一前馈网络统一处理相机估计、深度预测、点云重建和三维点跟踪四大核心任务，彻底消除了对 Bundle Adjustment 等迭代几何优化的依赖，推理速度极快（<1秒/帧），同时在所有任务上均达到或超越 SOTA，打破了"专用模型才能取得最优性能"的传统认知
2. 视图数量无关的泛化能力：模型设计上对输入视图数量无约束，从单视图到数百视图均可直接处理，且单视图重建性能出色（尽管训练时并未专门针对单视图场景优化），体现了 Transformer 架构在多视图几何理解上的强大泛化能力
3. 强大的下游迁移能力：预训练 VGGT 作为特征骨干可显著提升非刚性点跟踪（non-rigid point tracking）和前馈式新视角合成（feed-forward novel view synthesis）等下游任务，证明其学到的几何表征具有高度通用性，是迈向"通用三维视觉基础模型"的重要里程碑，荣获 CVPR 2025 最佳论文奖

### 2026-04-28

**RetimeGS: Continuous-Time Reconstruction of 4D Gaussian Splatting**
**RetimeGS：4D 高斯泼溅的连续时间重建**

![RetimeGS：4D高斯泼溅连续时间重建框架示意图](https://km.sankuai.com/api/file/cdn/2756902383/234625856776?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Oral
- **作者**：Xuezhen Wang, Li Ma, Yulin Shen, Zeyu Wang, Pedro V. Sander（香港科技大学广州）
- **链接**：https://arxiv.org/abs/2603.13783

**核心内容**：时间重定时（temporal retiming）——即在任意时间戳重建和渲染动态场景——对慢动作回放、时间编辑和后期制作等应用至关重要。然而，现有 4D 高斯泼溅（4DGS）方法在离散帧索引处过拟合，难以表示连续时间帧，在时间戳插值时产生鬼影伪影。RetimeGS 将这一局限性定义为"时间混叠"（temporal aliasing），并提出了一种简洁有效的 4DGS 表示，显式定义三维高斯的时间行为以缓解时间混叠。为实现平滑一致的插值，RetimeGS 引入了光流引导的初始化与监督（optical flow-guided initialization and supervision）、三重渲染监督（triple-rendering supervision）以及其他针对性策略。这些组件共同作用，即使在大运动场景下也能实现无鬼影、时间连贯的渲染。在包含快速运动、非刚性形变和严重遮挡的数据集上，RetimeGS 在质量和连贯性方面均超越了当前最优方法。

**亮点**：

1. 时间混叠问题的首次系统性解决：RetimeGS 首次将 4DGS 在时间插值时产生鬼影的根本原因定义为"时间混叠"，并通过显式建模高斯基元的时间行为（而非仅在离散帧索引处优化）从根本上解决这一问题，为连续时间动态场景重建提供了全新理论框架
2. 光流引导 + 三重渲染监督的协同设计：光流引导初始化为高斯基元提供了准确的运动先验，三重渲染监督（在当前帧、前后插值帧三处同时施加渲染约束）强制模型学习时间连续的运动轨迹，两者协同作用使 RetimeGS 在大运动、非刚性形变和严重遮挡等极端场景下仍能保持无鬼影的高质量渲染
3. 广泛的应用价值与 CVPR 2026 Oral 认可：RetimeGS 直接赋能慢动作视频生成、时间编辑和影视后期制作等高价值应用场景，在 PSNR、SSIM、LPIPS 等指标上全面超越现有 4DGS SOTA 方法，获得 CVPR 2026 Oral 认可，是 4D 动态场景重建领域的重要里程碑

### 2026-04-29

**Uni3R: Unified 3D Reconstruction and Semantic Understanding via Generalizable Gaussian Splatting from Unposed Multi-View Images**
**Uni3R：从无位姿多视图图像统一三维重建与语义理解**

![Uni3R teaser图：从无位姿多视图图像统一重建3D场景](https://km.sankuai.com/api/file/cdn/2756902383/234831782389?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Highlight
- **作者**：Xiangyu Sun, Haoran Jiang, Liyi Liu, Seokhun Nam, Gyeongrok Kang, Xin Wang, Wenbo Sui, Zhizhong Su, Wenyu Liu, Xinggang Wang（地平线机器人 & 华中科技大学）
- **链接**：https://arxiv.org/abs/2508.03643

**核心内容**：Uni3R 提出了一个新颖的前馈框架，能够直接从无位姿（unposed）的多视图图像中联合重建统一的三维场景表示，并同时赋予其开放词汇语义理解能力。方法的核心是跨视图 Transformer（Cross-View Transformer），它能够鲁棒地整合来自任意数量多视图输入的信息，然后回归一组携带语义特征场的三维高斯基元（3D Gaussian primitives with semantic feature fields）。这种统一表示在单次前馈传递中同时支持三大任务：高保真新视角合成、开放词汇三维语义分割和深度预测。在 RE10K 数据集上达到 25.07 PSNR，在 ScanNet 上达到 55.84 mIoU，在多个基准上建立了新的 SOTA。整个场景重建仅需约 0.15 秒，展示了前馈式统一三维场景重建与理解的全新范式。

**亮点**：

1. 重建与语义理解的首次统一：Uni3R 首次在单一前馈框架内同时完成三维重建（新视角合成 + 深度预测）和开放词汇语义分割三大任务，无需任何位姿先验，彻底打破了"重建"与"理解"两个任务需要分别建模的传统范式，为具身智能、机器人导航等下游应用提供了一站式三维感知基础
2. 跨视图 Transformer 实现无位姿泛化：通过跨视图注意力机制鲁棒整合任意数量无位姿多视图输入，无需相机标定或 SfM 预处理，直接回归带语义特征场的三维高斯基元，在 RE10K（PSNR 25.07）和 ScanNet（mIoU 55.84）等多个基准上全面超越现有方法，0.15 秒完成整个场景重建
3. 开放词汇语义场的创新设计：将语义特征场直接嵌入三维高斯基元，支持任意文本查询的开放词汇三维语义分割，无需针对特定类别重新训练，极大提升了模型的通用性和实用价值，获得 CVPR 2026 Highlight 认可，是 3DGS 走向"感知-重建一体化"的重要里程碑

### 2026-07-16｜Immediate 3D Gaussian Splat Reconstruction of Unordered Input with Global Consistency（即时三维高斯泼溅重建：无序输入的全局一致性方法）

**Immediate 3D Gaussian Splat Reconstruction of Unordered Input with Global Consistency**
**即时三维高斯泼溅重建：无序输入的全局一致性方法**

**方向**：SLAM / 实时三维重建　**来源**：SIGGRAPH Conference Papers 2026　**机构**：INRIA（法国国家信息与自动化研究所）

- **作者**：Andreas Meuleman, Linus Franke, Boris Zhestiankin, Camille Montemagni, George Drettakis
- **链接**：[https://arxiv.org/abs/2607.14481](https://arxiv.org/abs/2607.14481) | ACM DL：[10.1145/3799902.3811167](https://doi.org/10.1145/3799902.3811167)

![Immediate GS Reconstruction teaser](https://km.sankuai.com/api/file/cdn/2756902383/246877687534?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）已成为场景捕捉和实时渲染的首选方法。然而，为了获得良好的视觉质量，通常需要将连续图像序列与无序拍摄相结合以获得更好的场景覆盖。传统的运动恢复结构（SfM）方法虽然可以重建这些捕捉，但只有在所有图像都可用后才能进行，且计算成本很高。增量重建方法（通常源自SLAM解决方案）能够提供即时反馈，但无法处理无序捕捉场景。本文提供了第一个用于此类辐射场捕捉的即时反馈解决方案，能够在提供全局一致性保证的同时实现即时重建。该方法的核心创新包括：首先，通过重新利用视觉地点识别模型和共视图，实现了无序序列的快速匹配，并提供了一种高效方法来寻找高度连接的关键帧，即使对有序序列也能提升质量；其次，结合GPU优化和精心的高斯基元放置策略，实现了快速局部重建；然后，引入了一种新颖的簇基方法，再次利用共视图进行高效回环检测，无需顺序输入；最后，为了处理大规模场景，引入了渐进层次结构，使方法能够在不牺牲效率的情况下扩展到大型环境。实验结果表明，该方法在包含数千张输入图像的多个数据集上实现了具有良好视觉质量的即时反馈3DGS重建。

**亮点**：

1. **首个针对辐射场捕捉的即时反馈全局一致性方案**：传统 3DGS 重建依赖离线 SfM 预先计算相机位姿，引入显著的"感知-重建"延迟，且需要等待所有图像拍摄完成。本工作首次实现了无序输入的即时反馈 3DGS 重建，通过视觉地点识别模型和共视图实现快速无序序列匹配，结合簇基回环检测提供全局一致性，使重建过程无需等待全部图像即可开始，且能保持全局几何一致性
2. **簇基回环检测与渐进层次结构处理大规模场景**：提出了新颖的簇基方法，利用共视图进行高效回环检测，无需顺序输入即可实现全局一致性优化。同时引入渐进层次结构，使方法能够扩展到包含数千张输入图像的大规模场景，在保持高效计算的同时确保重建质量
3. **GPU 优化与精心的高斯基元放置策略**：通过精细的 GPU 优化和精心的高斯基元放置策略，实现了快速局部重建。这种"先局部重建后全局优化"的两阶段设计思路，为实时三维重建在大规模场景中的应用提供了实用的解决方案，对实际场景捕捉具有重要的实用价值

### 2026-04-30

**DROID-SLAM in the Wild**
**野外动态场景下的 DROID-SLAM**

![DROID-W teaser: 给定任意动态视频，DROID-W能估计准确相机轨迹、动态点云和不确定性](https://km.sankuai.com/api/file/cdn/2756902383/235015610975?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Moyang Li, Zihan Zhu, Marc Pollefeys, Daniel Barath（苏黎世联邦理工学院 ETH Zürich & 微软）
- **链接**：https://arxiv.org/abs/2603.19076

**核心内容**：DROID-W 提出了一套面向真实野外动态场景的鲁棒实时 RGB SLAM 系统。传统 SLAM 方法普遍依赖静态场景假设，在行人、车辆、反光等动态因素存在时会发生严重的跟踪漂移。现有动态 SLAM 方案或依赖预定义动态类别先验（语义分割 mask），或依赖高质量静态场景建图（如 WildGS-SLAM），两者在真实开放场景中均受到严重限制。DROID-W 的核心创新是将动态不确定性（dynamic uncertainty）显式建模为逐像素连续值，通过多视角 DINO 特征一致性来检测视觉不一致区域，并将其无缝嵌入可微 Bundle Adjustment（BA）优化框架：不确定性高的区域残差被连续软抑制（soft suppression），而非硬性 mask 丢弃，从而保留场景中局部可靠信息。系统采用位姿/深度优化与不确定性估计的交替迭代策略，兼顾计算效率与优化质量，在 RTX 5090 上可达约 30 FPS 实时性能。作者还提出了 DROID-W 数据集（7 段室外高动态序列 + RTK 真值轨迹），在该数据集上平均轨迹误差仅 23cm，而原始 DROID-SLAM 误差高达 1.46m，提升显著。

**亮点**：

1. 无类别先验的动态感知：DROID-W 彻底摆脱对语义分割等预定义动态类别先验的依赖，利用 DINO 特征的跨视角一致性自动发现任意未知动态干扰，采用连续逐像素不确定性表达替代二值化 mask，支持"软抑制"策略，在局部运动、非刚体变形、强反光等复杂场景中展现出更强鲁棒性，真正实现面向真实世界"随手拍"视频的通用动态 SLAM
2. 不确定性与可微 BA 深度融合：将动态不确定性直接嵌入 DROID-SLAM 可微 Bundle Adjustment 核心优化框架，通过交替迭代优化位姿/深度与不确定性估计，避免大规模联合 Gauss-Newton 优化的高计算成本，保持实时性能（约 30 FPS @ RTX 5090），该不确定性感知模块具备即插即用特性，可推广到多种现有 SLAM 框架提升动态环境性能
3. 高难度真实场景基准贡献：提出 DROID-W 数据集，包含 7 段室外城市高动态场景序列，涵盖过曝、镜面反射、太阳光晕等极端拍摄条件，配备 RTK 支持的厘米级精度真值轨迹，并在 YouTube 真实动态视频上验证通用性，为动态 SLAM 领域提供了更贴近真实部署环境的严格评测基准

### 2026-05-01

**TRELLIS.2: Native and Compact Structured Latents for 3D Generation**
**原生紧凑结构化隐空间三维生成（TRELLIS.2）**

![TRELLIS.2 方法概览图：O-Voxel 表示、SC-VAE 压缩与流匹配生成模型完整流程](https://km.sankuai.com/api/file/cdn/2756902383/235129017695?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Oral
- **作者**：Jianfeng Xiang, Xiaoxue Chen, Sicheng Xu, Ruicheng Wang, Zelong Lv, Yu Deng, Hongyuan Zhu, Yue Dong, Hao Zhao, Nicholas Jing Yuan, Jiaolong Yang（清华大学 & 微软研究院 & 中国科学技术大学）
- **链接**：https://arxiv.org/abs/2512.14692 | 项目页：https://microsoft.github.io/TRELLIS.2/

**核心内容**：TRELLIS.2 是微软研究院提出的新一代三维生成框架，针对现有方法在复杂拓扑结构和材质细节建模上的根本局限，提出了一套从原生三维数据出发的结构化隐空间学习方案。其核心创新是 O-Voxel（Omni-Voxel，全能体素）——一种新型稀疏体素结构，通过灵活的对偶网格（Flexible Dual Grids）同时编码几何与外观信息，能够鲁棒处理任意拓扑（开放曲面、非流形几何、封闭内部结构），并支持完整的 PBR 材质属性（基础色、金属度、粗糙度、透明度）。基于 O-Voxel，作者设计了稀疏压缩变分自编码器（SC-VAE），实现 16 倍空间下采样，将 1024³ 分辨率的全纹理资产压缩至约 9.6K 隐变量而无明显质量损失。在此紧凑隐空间上，作者训练了 40 亿参数的流匹配（Flow Matching）生成模型，可在 3 秒（512³）至 60 秒（1536³）内高效生成高分辨率 PBR 材质三维资产，质量远超现有方法。O-Voxel 还支持无需优化或渲染的即时双向转换（网格→O-Voxel < 10 秒 CPU，O-Voxel→网格 < 100ms CUDA），极大简化了训练与推理的数据处理流程。

**亮点**：

1. 原生三维表示突破拓扑瓶颈：O-Voxel 彻底摆脱等值面（iso-surface）场的拓扑约束，通过稀疏体素 + 灵活对偶网格统一编码几何与 PBR 材质，支持开放曲面（如薄片、布料）、非流形几何（如相交网格）和封闭内部结构（如空心物体），是首个在单一表示中同时解决任意拓扑与丰富材质建模的三维生成框架，为高保真三维资产生成奠定了坚实的表示基础
2. 极致压缩与高效生成的完美平衡：SC-VAE 实现 16 倍空间下采样，将百万级体素压缩至约 9.6K 隐变量，压缩率远超现有三维 VAE 方案，同时保持可忽略的感知质量损失；在此超紧凑隐空间上训练的 40 亿参数流匹配模型，推理效率极高（512³ 仅需 3 秒），在重建保真度与隐变量紧凑性的权衡曲线上全面超越 TRELLIS、CraftsMan、Hunyuan3D 等现有 SOTA 方法
3. 即插即用的极简数据处理流程：O-Voxel 支持与标准纹理网格的即时双向无损转换（CPU 单核 < 10 秒完成网格→O-Voxel，CUDA 加速 < 100ms 完成 O-Voxel→网格），无需任何优化迭代或可微渲染，彻底消除了三维生成训练与推理中的数据处理瓶颈，使大规模三维资产数据集的高效利用成为可能，为三维生成领域的工程化落地提供了重要参考

### 2026-05-04

**GLINT: Modeling Scene-Scale Transparency via Gaussian Radiance Transport**
**通过高斯辐射传输建模场景级透明表面（GLINT）**

![GLINT 框架概览：通过分解高斯辐射传输建模场景级透明表面](https://km.sankuai.com/api/file/cdn/2756902383/235208604935?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Oral
- **作者**：Youngju Na, Jaeseong Yun, Soohyun Ryu, Hyunsu Kim, Sung-Eui Yoon, Suyong Yeon（KAIST & NAVER LABS）
- **链接**：https://arxiv.org/abs/2603.26181 | 项目页：https://youngju-na.github.io/GLINT/ | 代码：https://github.com/youngju-na/GLINT

**核心内容**：GLINT 是首个在 3D Gaussian Splatting 框架下系统解决场景级透明表面建模问题的方法，获 CVPR 2026 Oral。现有 3DGS 方法在遇到玻璃幕墙、展示柜等透明界面时会发生严重的几何错误和渲染伪影，根本原因在于透明界面的出射辐射是反射分量与透射分量的混合叠加，传统单一高斯表示无法将二者解耦。GLINT 提出了分解高斯辐射传输（Decomposed Gaussian Radiance Transport）框架：将场景中的透明界面显式建模为独立的界面高斯层，并将出射辐射分解为界面自身辐射、反射辐射和透射辐射三个物理分量，通过混合渲染管线（光栅化处理界面层 + 光线追踪处理反射/透射路径）实现物理一致的辐射传输。在优化阶段，GLINT 利用几何分离线索（geometry separation cues）自举透明区域定位，结合预训练视频重光照模型提供的几何与材质先验，无需任何显式分割 mask 监督即可自动发现并精确建模透明区域。在合成与真实透明场景数据集上，GLINT 在重建质量指标（PSNR/SSIM/LPIPS）上全面超越 PGSR、EnvGS、TSGS 等现有方法。

**亮点**：

1. 物理驱动的辐射传输分解：GLINT 将透明界面的出射辐射显式分解为界面辐射、反射辐射和透射辐射三个物理分量，通过混合渲染管线（光栅化 + 光线追踪）实现物理一致的高斯辐射传输，从根本上解决了 3DGS 在透明表面上几何错误与渲染伪影并存的核心难题，是 3DGS 框架向物理真实渲染迈进的重要一步
2. 无监督透明区域自举定位：GLINT 利用分解表示中自然涌现的几何分离线索（geometry separation cues），结合预训练视频重光照模型的几何与材质先验，在无需任何显式透明区域分割 mask 的情况下自动完成透明界面定位与解耦，彻底摆脱了对昂贵标注数据的依赖，大幅降低了透明场景重建的数据准备门槛
3. 场景级透明建模能力：GLINT 支持玻璃幕墙、展示柜、落地窗等大尺度场景级透明结构的高质量重建，而非仅限于单个孤立透明物体，在合成与真实数据集上均达到 SOTA 性能，为室内场景重建、AR/VR 内容制作、自动驾驶感知等需要精确处理透明界面的下游应用提供了坚实的技术基础

### 2026-05-05

**MV-RoMa: From Pairwise Matching into Multi-View Track Reconstruction**
**从成对匹配到多视图轨迹重建（MV-RoMa）**

![MV-RoMa Teaser](https://km.sankuai.com/api/file/cdn/2756902383/235238178742?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：JongMin Lee, Seungyeop Kang, Sungjoo Yoo（首尔大学）
- **链接**：https://arxiv.org/abs/2603.27542 | 项目页：https://icetea-cv.github.io/mv-roma/

**核心内容**：MV-RoMa 是首个多视图稠密匹配模型，解决了现有方法在成对匹配范式下链式传播时产生碎片化、几何不一致轨迹的核心问题。传统稠密匹配（如 RoMa、DKM）对图像对独立运行，多视图拼接时无法保证跨视图几何一致性，导致 SfM 下游任务性能下降。MV-RoMa 提出从源图像到多个共视目标图同时联合估计稠密对应关系的新范式：（1）多视图编码器以成对匹配结果为几何先验，通过高效的多视图特征交互（避免全注意力的高计算开销）建立全局一致的特征表示；（2）像素对齐多视图精炼器利用像素级注意力精细化对应关系，产生高度一致的跨视图匹配轨迹；（3）后处理策略将模型输出的多视图一致对应关系作为高质量轨迹直接馈入 SfM 管线。在 HPatches、ETH3D、IMC Photo Tourism 等多个挑战性基准上，MV-RoMa 产生比现有稀疏和稠密匹配方法更可靠的对应关系，三维重建精度和稠密度均大幅提升。

**亮点**：

1. 首个多视图稠密匹配范式：MV-RoMa 打破了"成对匹配后拼接"的传统范式，首次实现了从一张源图像到多个共视目标图的联合稠密对应估计，通过多视图编码器引入成对匹配几何先验，在不依赖全交叉注意力的情况下高效建模多视图特征交互，从根本上消除了逐对处理带来的几何不一致性问题，使匹配轨迹在全局视图中保持物理一致
2. 端到端高质量 SfM 轨迹生成：MV-RoMa 的后处理策略将多视图一致对应关系直接作为高质量轨迹注入 SfM 管线，无需额外的轨迹筛选或几何校验步骤，在 ETH3D、IMC Photo Tourism 等标准三维重建基准上，三维重建的轨迹稠密度和精度均大幅超越现有最优的稀疏（SuperGlue、LightGlue）和稠密（RoMa、DKM）匹配方法
3. 高效多视图架构设计：针对多视图场景下全注意力机制的计算代价随视图数呈二次方增长的瓶颈，MV-RoMa 设计了层次化的多视图编码-精炼架构：编码阶段利用成对匹配结果作为轻量级几何先验代替全交叉注意力；精炼阶段仅在像素级局部窗口内运行注意力计算，使整体计算复杂度接近线性，在保证多视图一致性的同时具备良好的可扩展性，为大规模 SfM 场景的实用化部署奠定基础

### 2026-05-06

**Stochastic Ray Tracing for the Reconstruction of 3D Gaussian Splatting**
**用于三维高斯泼溅重建的随机光线追踪**

![Stochastic Ray Tracing for 3DGS — Teaser](https://km.sankuai.com/api/file/cdn/2756902383/235293216164?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Peiyu Xu, Xin Sun, Krishna Mullia, Raymond Fei, Iliyan Georgiev, Shuang Zhao（UC Irvine & Adobe Research & NVIDIA）
- **链接**：https://arxiv.org/abs/2603.23637 | 项目页：https://xupaya.github.io/stoch3DGS/

**核心内容**：现有基于光线追踪的 3DGS 方法（如 3DGRT）虽然克服了光栅化的针孔相机局限，能够自然支持阴影、反射和折射，但由于需要对每条光线沿途所有相交高斯进行排序，计算开销远高于光栅化方法。此外，现有可重光照（relightable）的光线追踪 3DGS 方法仍依赖阴影贴图（shadow mapping）等光栅化近似，削弱了光线追踪的通用性优势。本文提出首个面向标准与可重光照 3DGS 的无排序可微随机光线追踪框架。核心贡献是基于无偏蒙特卡洛估计器的像素颜色梯度计算——每条光线仅对随机采样的少量高斯子集求值，完全规避排序需求。对于标准 3DGS 重建，该方法在重建质量和速度上与基于光栅化的 3DGS 持平，同时大幅超越基于排序的光线追踪方法。对于可重光照 3DGS，同一随机估计器驱动逐高斯着色与全光线追踪阴影光线计算，重建保真度显著超越现有方法，实现了真正意义上的物理一致光线追踪 3DGS 重建与渲染统一框架。

**亮点**：

1. 首个无排序可微随机光线追踪框架：通过无偏蒙特卡洛估计器对像素颜色梯度进行随机近似，每条光线仅评估少量随机子集高斯，彻底绕过 3D Gaussian 光线追踪中成本最高的全局排序操作，同时保持梯度估计的无偏性，在标准场景重建上实现与光栅化 3DGS 相当的质量与速度，大幅超越现有排序式光线追踪方案
2. 重建与渲染的统一物理一致框架：对于可重光照场景，同一随机估计器同时驱动逐高斯 PBR 着色与全光线追踪阴影光线（shadow rays），完全抛弃了现有方法依赖的阴影贴图近似，首次在 3DGS 框架内实现了重建阶段与渲染阶段的全光线追踪统一，在光照变换下的重建保真度显著优于依赖近似方法的现有可重光照 3DGS 方案
3. 支持非针孔相机与复杂光学效应：光线追踪框架天然支持鱼眼、全景等非针孔相机模型及反射、折射等复杂光学传输效应，而不受光栅化的视锥体与 alpha 合成约束，为自动驾驶、医疗成像等依赖特种相机的场景重建提供了更通用的 3DGS 方案，打破了传统 3DGS 对标准透视投影的强依赖

### 2026-05-07

**MoRE: 3D Visual Geometry Reconstruction Meets Mixture-of-Experts**
**MoRE：三维视觉几何重建遇见混合专家模型**

![MoRE — Teaser](https://km.sankuai.com/api/file/cdn/2756902383/235479786787?contentType=0&isNewContent=false)

- **来源**：CVPR 2026
- **作者**：Jingnan Gao, Zhe Wang, Xianze Fang, Xingyu Ren, Zhuo Chen, Shengqi Liu, Yuhao Cheng, Jiangjing Lyu, Xiaokang Yang, Yichao Yan（上海交通大学 & 阿里巴巴集团）
- **链接**：https://arxiv.org/abs/2510.27234 | 项目页：https://g-1nonly.github.io/MoRE_Website/ | 代码：https://github.com/alibaba/Taobao3D

**核心内容**：语言和视觉领域的研究已证明，扩大模型容量能持续提升多样化任务的性能。在三维视觉几何重建领域，大规模训练同样被证明有助于学习通用表示。然而，由于几何监督的复杂性和三维数据的多样性，三维模型的进一步扩展面临挑战。为此，本文提出 MoRE——一种基于混合专家（MoE）架构的稠密三维视觉基础模型。MoRE 将特征动态路由至任务专属专家，使各专家专注于互补的数据特征，从而同时提升模型的可扩展性与适应性。为增强真实场景下的鲁棒性，MoRE 引入了基于置信度的深度精炼模块，稳定并优化几何估计结果。此外，模型将稠密语义特征与全局对齐的三维骨干表示相融合，实现高保真表面法线预测。MoRE 还针对多任务几何学习设计了定制化损失函数，确保鲁棒学习。大量实验表明，MoRE 在多个基准测试上达到最先进性能，并在无需额外计算的情况下支持有效的下游应用。

**亮点**：

1. 首个将混合专家（MoE）架构引入三维视觉几何基础模型：MoRE 通过动态路由机制将特征分配给任务专属专家（深度估计、表面法线预测、点图估计等），使各专家专注于互补的数据特征，突破了单一密集网络在多任务几何学习中的容量瓶颈，在保持推理效率的同时实现了模型容量的高效扩展，为三维几何基础模型的 Scaling Law 探索提供了新路径
2. 置信度引导的深度精炼模块：针对真实场景中深度估计不稳定的问题，MoRE 设计了基于置信度的深度精炼模块，通过预测每个像素的置信度权重来动态调整深度估计，有效过滤低置信度区域的噪声预测，在保留高置信度区域精度的同时提升了整体几何估计的鲁棒性，尤其在纹理缺失、遮挡边界等困难区域表现突出
3. 语义与几何的深度融合：MoRE 将稠密语义特征与全局对齐的三维骨干表示相结合，用于高保真表面法线预测，实现了语义理解与几何重建的协同增强；配合针对多任务几何学习设计的定制化损失函数，模型在深度估计、表面法线预测、多视图三维重建等多个基准上均达到最先进水平，且无需针对下游任务进行额外计算开销

### 2026-05-08

**Layered 4D-Rotor Gaussian Splatting: A Compressed Representation for Long Dynamic Scenes**
**分层四维旋转体高斯泼溅：长时动态场景的压缩表示**

- **来源**：CVPR 2026
- **作者**：Hanjie Xu*, Yuanxing Duan*, Qiyu Dai*, Ge Li†, Baoquan Chen†, He Wang†（北京大学前沿计算研究中心）
- **链接**：https://cvpr.thecvf.com/virtual/2026/poster/36256 | 项目页：https://m1sak1-mei.github.io/layered-4d-rotor/

**核心内容**：当前的 4D Gaussian Splatting 方法（包括基于变形场的和基于 4D 基元的方法）虽然在短时动态场景中取得了令人印象深刻的视觉质量，但在面对长时动态场景（>10秒）时存在三大核心瓶颈：持续时间受限（<10秒）、存储开销巨大（>500MB）以及 GPU 显存消耗高。本文提出 L4DRotorGS（Layered 4D-Rotor Gaussian Splatting），一种专为长时动态场景设计的统一压缩表示框架。核心设计是将 4D 高斯按**时间跨度**组织成分层结构，再将每层划分为离散的**时间桶**（temporal buckets），实现对必要子集的按需访问与渲染，大幅降低 GPU 显存需求。在压缩方面，结合三种互补技术：因式协方差量化（Factorized Covariance Quantization）、分层压缩（Layered Compression）和残差码本量化（Residual Codebook Quantization），实现高达 22.3× 的压缩比，同时保持高视觉保真度。作者还设计了高度优化的 C++/CUDA 框架，实现了超过 500 FPS 的实时渲染速度（RTX 3090）。在真实世界长时动态场景上的大量实验表明，L4DRotorGS 在存储效率、视觉质量和渲染速度三个维度上均持续优于现有方法。

**亮点**：

1. **首个专为长时动态场景设计的压缩 4DGS 框架**：L4DRotorGS 突破了现有 4DGS 方法局限于短时（<10秒）场景的瓶颈，通过分层时间组织结构（按时间跨度分层 + 离散时间桶划分），实现对长时动态场景的高效编码与按需渲染；分层结构不仅使 GPU 显存消耗与场景时长解耦，还为后续基于时间局部性的压缩和渲染优化提供了天然的结构基础，为大规模动态场景重建（如体育赛事、长视频 AR/VR）的实用化奠定了基础
2. **三重量化压缩协同实现 22.3× 极致压缩**：通过因式协方差量化（分解高斯协方差矩阵降低参数冗余）、分层压缩（跨层共享基础表示减少层间冗余）和残差码本量化（对高斯属性的残差量化降低编码比特数）三种技术的有机结合，在极大压缩存储占用的同时保持高视觉保真度；相比现有 4DGS 方法，存储占用减少超过 20 倍，使移动端或边缘设备部署长时动态场景渲染成为可能
3. **高度优化的 C++/CUDA 实现支持 500+ FPS 实时渲染**：区别于仅关注重建质量的学术工作，L4DRotorGS 还设计了高度工程化的 C++/CUDA 训练-压缩-渲染一体化框架，在 RTX 3090 上实现超过 500 FPS 的实时渲染速度，远超现有 4DGS 方法；同时通过高效的时间桶选择机制，实现了训练过程中对子集 4D 高斯的高效梯度计算，大幅缩短了长时场景的训练时间，展示了在学术研究向工业应用落地方向的扎实工程贡献

### 2026-05-11

**PBR-NeRF: Inverse Rendering with Physics-Based Neural Fields**
**PBR-NeRF：基于物理渲染的神经场逆向渲染**

![PBR-NeRF — Teaser](https://km.sankuai.com/api/file/cdn/2756902383/236118714833?contentType=0&isNewContent=false)

- **来源**：CVPR 2025
- **作者**：Sean Wu, Shamik Basu, Tim Broedermann, Luc Van Gool, Christos Sakaridis（ETH Zürich）
- **链接**：https://arxiv.org/abs/2412.09680 | 代码：https://github.com/s3anwu/pbrnerf

**核心内容**：逆向渲染（Inverse Rendering）是三维重建中的经典难题——在未知光照条件下，从多视角图像中同时估计场景几何、表面材质和环境光照。现有大多数 NeRF 和 3D Gaussian Splatting 方法仅估计视角相关的外观（view-dependent appearance），无法分解材质与光照，限制了重光照、材质编辑等下游应用。本文提出 PBR-NeRF，将物理渲染（PBR）理论与神经辐射场相结合，构建了一个能够联合估计场景几何、材质（基色、粗糙度、金属度）和环境光照的逆向渲染模型。核心创新在于引入两个新颖的物理先验损失项：一是基于物理一致性的材质正则化，约束材质估计在物理合理范围内；二是基于渲染方程的光照一致性先验，减少材质与光照之间的歧义性。这两个先验以直觉清晰的损失函数形式实现，在不牺牲新视角合成质量的前提下，显著提升了材质估计的精度，达到当时最先进水平。该方法具有良好的通用性，可方便地集成到其他需要材质估计的逆向渲染和三维重建框架中。

**亮点**：

1. **两个新颖物理先验显著提升材质估计精度**：PBR-NeRF 的核心贡献是将物理渲染理论转化为可微分的损失约束——材质物理一致性先验限制材质参数在物理合理范围内（如金属度与粗糙度的耦合关系），光照一致性先验通过渲染方程约束减少材质-光照歧义性；两个先验协同作用，在 NeRF-Synthetic、DTU 等标准逆向渲染基准上实现最先进的材质估计性能，同时保持高质量新视角合成，证明了物理约束在神经渲染中的有效性
2. **填补 NeRF 逆向渲染的关键空白**：当前主流 NeRF 和 3DGS 方法普遍只建模视角相关外观，无法分解材质与光照，导致无法支持重光照、材质替换等实用编辑操作；PBR-NeRF 在保持 NeRF 高质量几何重建优势的同时，引入完整的 PBR 材质模型（基于 Cook-Torrance BRDF），实现了几何、材质、光照的联合估计，为 NeRF 框架下的可编辑三维重建提供了坚实基础
3. **高度模块化设计，易于集成到其他框架**：PBR-NeRF 的物理先验损失项设计为独立模块，可方便地插入到其他基于 NeRF 或 3DGS 的逆向渲染框架中，无需大幅修改原有架构；代码已开源（https://github.com/s3anwu/pbrnerf），为后续研究提供了可复用的物理约束基础设施，对推动神经渲染与物理渲染的深度融合具有重要参考价值

### 2026-05-12

**MUSt3R: Multi-view Network for Stereo 3D Reconstruction**
**MUSt3R：多视图立体三维重建网络**

![MUSt3R teaser](https://km.sankuai.com/api/file/cdn/2756902383/236369190911?contentType=0&isNewContent=false)

- **来源**：CVPR 2025
- **作者**：Yohann Cabon, Lucas Stoffl, Leonid Antsfeld, Gabriela Csurka, Boris Chidlovskii, Jerome Revaud, Vincent Leroy（NAVER LABS Europe）
- **链接**：https://arxiv.org/abs/2503.01661 | 代码：https://github.com/naver/must3r

**核心内容**：DUSt3R 在几何计算机视觉领域开创了全新范式，能够在无需相机标定与视点姿态先验的条件下，实现任意图像集合的密集无约束立体三维重建。然而，DUSt3R 底层仍基于图像对处理，其局部三维重建结果需在全局坐标系中对齐，且图像对数量随规模呈二次方增长，在大规模图像集合的鲁棒快速优化中尤为突出。本文提出 MUSt3R（Multi-view Network for Stereo 3D Reconstruction），将 DUSt3R 从图像对扩展至多视图，从根本上解决上述问题。MUSt3R 通过两项关键改进扩展 DUSt3R 架构：一是将架构对称化，使网络能够直接在统一坐标系中预测所有视图的三维结构，无需后处理对齐；二是引入多层工作记忆机制（multi-layer memory mechanism），将计算复杂度从二次方降至线性，支持以高帧率推断数千帧的三维点图，同时仅增加有限的额外复杂度。该框架同时支持离线和在线三维重建，可无缝应用于 SfM（运动恢复结构）和视觉 SLAM 场景，在未校准视觉里程计、相对相机位姿估计、尺度与焦距估计、三维重建以及多视图深度估计等多项下游任务上均达到最先进性能。

**亮点**：

1. **从图像对到多视图的根本性扩展**：DUSt3R 的核心局限在于其成对处理机制——N 张图像需要 O(N²) 对图像对，且局部重建结果需要全局对齐优化，在大规模场景下计算开销极大。MUSt3R 通过对称化架构设计，使网络能够直接在统一全局坐标系中预测所有视图的三维点图，彻底消除了后处理对齐步骤；这一改进不仅大幅降低了计算复杂度，还提升了多视图一致性，为大规模无标定三维重建（如城市级 SfM、长视频 SLAM）的实用化奠定了基础
2. **多层工作记忆机制实现千帧级实时重建**：MUSt3R 引入的多层记忆机制是其扩展性的核心——通过维护一个紧凑的工作记忆（working memory）来压缩历史帧信息，使网络在处理新帧时无需重新处理所有历史帧，将计算复杂度从 O(N²) 降至 O(N)；这一设计使 MUSt3R 能够以高帧率（实时）处理视频流，支持在线视觉里程计（VO）和 SLAM 应用，同时在离线 SfM 场景下也能高效处理数千张图像的大规模重建任务，精度相比 DUSt3R 提升约 50%
3. **统一框架覆盖多项几何视觉下游任务**：MUSt3R 不仅是一个三维重建模型，更是一个通用的几何视觉基础框架——单一模型可同时支持未校准视觉里程计、相对相机位姿估计、焦距与尺度估计、密集三维重建和多视图深度估计等多项任务，且在各任务上均达到最先进性能；这种"一模型多任务"的设计理念延续了 DUSt3R/MASt3R 系列的技术路线，进一步巩固了 NAVER LABS Europe 在端到端几何视觉基础模型领域的领先地位，代码已开源（https://github.com/naver/must3r）

### 2026-05-13

**Fast3R: Towards 3D Reconstruction of 1000+ Images in One Forward Pass**
**Fast3R：单次前向传播重建 1000+ 图像的三维重建方法**

![Fast3R：单次前向传播重建1000+图像的框架示意图](https://km.sankuai.com/api/file/cdn/2756902383/236597040890?contentType=0&isNewContent=false)

- **来源**：CVPR 2025
- **作者**：Jianing Yang, Alexander Sax, Kevin J. Liang, Mikael Henaff, Hao Tang, Ang Cao, Joyce Chai, Franziska Meier, Matt Feiszli（Meta FAIR & University of Michigan）
- **链接**：https://arxiv.org/abs/2501.13928 | 代码：https://github.com/facebookresearch/fast3r

**核心内容**：多视图三维重建是计算机视觉的核心挑战。以 DUSt3R 为代表的当前领先方法采用成对图像处理模式——对每对图像分别推断点图，再通过代价高昂的全局对齐优化融合多视图结果。这一流程存在两大根本瓶颈：一是随着图像数量 N 增加，图像对数量以 O(N²) 增长；二是迭代全局对齐本身是串行的，难以并行加速，且误差会随视图数增多而累积。Fast3R（Fast 3D Reconstruction）提出了对 DUSt3R 的多视图泛化方案：基于 Transformer 架构，在单次前向传播中并行处理 N 张图像，彻底消除了成对处理与迭代对齐的需求。网络直接回归所有图像在统一全局坐标系下的稠密三维点图与置信度图，通过并行化相机位姿估计（多线程 CPU 后处理），可在数秒内完成数百张图像的重建，推理速度较 DUSt3R 提升约 320 倍（251 FPS vs 0.78 FPS）。在相机位姿估计和三维重建基准（CO3D、ScanNet、DTU 等）上，Fast3R 达到最先进性能，同时大幅降低了误差随视图数增多而累积的问题。此外，Fast3R 无需修改网络结构即可微调用于视频三维重建，展现了其强大的泛化能力。

**亮点**：

1. **突破成对处理范式，实现真正的多视图并行重建**：DUSt3R 及其变体（MASt3R、MUSt3R）均依赖图像对作为基本处理单元，N 张图像需处理 O(N²) 对，在大规模场景下计算开销极大；Fast3R 通过设计专门的多视图 Transformer 架构，在单次前向传播中联合处理所有 N 张图像，直接输出所有视图的全局一致点图，将图像对处理彻底替换为全并行处理，使计算复杂度从 O(N²) 降至 O(N)，为千张图像级别的快速三维重建奠定了基础
2. **推理速度提升 320 倍，同时保持甚至超越重建精度**：Fast3R 在 A100 GPU 上处理 1000 张图像的推理速度达到 251 FPS，而 DUSt3R 仅为 0.78 FPS（Spann3R 为 65 FPS）；更重要的是，速度的大幅提升并未以牺牲精度为代价——在 CO3D 相机位姿估计基准上，Fast3R 的旋转精度（RRA@5）和平移精度（RTA@5）均超过 DUSt3R 和 MASt3R，且随着输入视图数量增加，Fast3R 的精度持续提升，而 DUSt3R 因误差累积呈现性能瓶颈
3. **无需架构修改即可扩展至视频重建，展现强泛化能力**：Fast3R 的设计天然支持无序、无位姿图像输入，只需调整训练数据分布即可将其迁移到视频三维重建任务（利用视频帧的时序相关性），无需修改网络结构或损失函数；这一特性表明 Fast3R 学到了具有强泛化能力的几何特征，其发布的代码与预训练权重（基于 Meta FAIR 开源基础设施）也使社区能够便捷地将其作为通用多视图重建基础模型进行二次开发

### 2026-05-14

**SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos**
**SLAM3R：单目 RGB 视频实时稠密场景重建**

![SLAM3R 实时稠密三维重建演示](https://km.sankuai.com/api/file/cdn/2756902383/236814339569?contentType=0&isNewContent=false)

- **来源**：CVPR 2025 Highlight（中国三维视觉大会 China3DV 2025 最佳论文 TOP1）
- **作者**：Yuzheng Liu*, Siyan Dong*, Shuzhe Wang, Yingda Yin, Yanchao Yang, Qingnan Fan, Baoquan Chen（北京大学 VCL 实验室 & 香港大学）
- **链接**：https://arxiv.org/abs/2412.09401 | 代码：https://github.com/PKU-VCL-3DV/SLAM3R

**核心内容**：稠密三维重建是 SLAM 领域的核心挑战，传统方法依赖显式相机位姿优化，导致流程复杂且难以实时运行。本文提出 SLAM3R，一套全新的端到端实时稠密三维重建系统，以单目 RGB 视频为输入，通过前馈神经网络直接回归三维点图，无需显式估计任何相机参数。系统的核心思路是采用滑动窗口机制将视频流切分为相互重叠的短片段，在每个窗口内直接从 RGB 图像回归局部三维点图，再通过一个全局坐标配准网络将各局部点图逐步对齐、融合，形成全局一致的稠密场景重建。与传统基于迭代位姿优化的 SLAM 系统不同，SLAM3R 完全抛弃了显式位姿估计这一中间步骤，实现了从原始视频帧到全局稠密点云的完整端到端映射。在多个标准数据集（Replica、ScanNet 等）上的实验表明，SLAM3R 在保持 20+ FPS 实时性能的同时，重建精度和完整度均达到当前最先进水平，可使用消费级显卡（RTX 4090D）运行。该工作被 CVPR 2025 评选为 Highlight 论文，并荣获第四届中国三维视觉大会（China3DV 2025）年度最佳论文 TOP1。

**亮点**：

1. **彻底抛弃显式位姿估计，实现真正的端到端 SLAM**：传统 SLAM 系统（无论是经典几何方法还是 NeRF/3DGS SLAM）都将相机位姿估计作为必要的中间步骤，SLAM3R 则另辟蹊径——通过局部重建网络直接在窗口内建立图像与三维点图的映射，再由全局配准网络在统一坐标系中对齐各局部点图，整个流程无需任何形式的位姿优化；这一设计不仅简化了系统架构，还从根本上避免了位姿估计误差对下游重建质量的影响，是继 DUSt3R 系列之后，神经辐射式场景重建向实时 SLAM 场景延伸的重要突破
2. **20+ FPS 实时性能，重建精度与完整度双达 SOTA**：在 Replica 数据集上，SLAM3R 的重建精度（Accuracy）和完整度（Completeness）均超越此前的 SOTA 方法（包括 Point-SLAM、SplaTAM、MonoGS 等），同时在消费级显卡（RTX 4090D）上实现 20+ FPS 的实时运行；相比之下，质量相当的离线重建方法通常需要数分钟甚至数小时处理一个场景，SLAM3R 以"实时精度"打破了速度与质量之间的传统权衡，为机器人导航、AR/VR 等对实时性要求极高的下游应用提供了实用化基础
3. **滑动窗口机制与渐进式全局对齐，支持无限长视频流处理**：SLAM3R 采用固定大小的滑动窗口作为局部处理单元，结合增量式全局坐标配准策略，使系统的内存占用和计算开销不随视频长度增长，从理论上支持对任意长度视频流的在线实时处理；这与基于全局优化的方法（如 NeSF、NICE-SLAM 等在视频变长后性能大幅下降）形成鲜明对比，也与 Fast3R 等"全图并行"方案互补——SLAM3R 更适合无限长在线 SLAM 场景，而 Fast3R 更擅长离线有界图像集合的高速批量重建

### 2026-05-15

**FastGS: Training 3D Gaussian Splatting in 100 Seconds**
**FastGS：100 秒内完成 3D Gaussian Splatting 训练的通用加速框架**

![FastGS Teaser](https://km.sankuai.com/api/file/cdn/2756902383/237032429228?contentType=0&isNewContent=false)

- **来源**：CVPR 2026 Highlight（SIGGRAPH Asia 2025 3DGS 快速重建挑战赛冠军方案核心组件）
- **作者**：Shiwei Ren, Tianci Wen, Yongchun Fang, Biao Lu（南开大学）
- **链接**：https://arxiv.org/abs/2511.04283 | 项目主页：https://fastgs.github.io/ | 代码：https://github.com/fastgs/FastGS

**核心内容**：3D Gaussian Splatting（3DGS）自提出以来已成为三维重建与新视角合成的主流范式，但其训练速度仍是实际应用的主要瓶颈——原始 3DGS 在标准场景上需要约 30 分钟训练，即便是当前最快的加速方法（如 DashGaussian）也需要数分钟。现有加速方法的核心问题在于：它们未能有效调控训练过程中高斯基元的数量，导致大量冗余高斯参与计算，造成不必要的时间开销。本文提出 FastGS，一个新颖、简洁且通用的 3DGS 训练加速框架，核心思路是基于多视角一致性（multi-view consistency）来评估每个高斯基元的重要性，从而设计出一套无需预算机制（budgeting mechanism）的稠密化与剪枝策略。具体而言，FastGS 通过采样训练视角并构建逐像素 L1 损失图，评估每个高斯基元在多个视角下的贡献度，重要性低的高斯被及时剪枝，重要性高的区域则触发稠密化，使高斯数量始终保持在高效范围内。在 Mip-NeRF 360、Tanks & Temples 和 Deep Blending 等标准数据集上，FastGS 相比 DashGaussian 实现 3.32× 训练加速，相比原始 3DGS 实现 15.45× 加速，同时保持相当的渲染质量（PSNR/SSIM/LPIPS 指标持平或略优）。更重要的是，FastGS 展现出强大的通用性，在动态场景重建、表面重建、稀疏视角重建、大尺度重建和 SLAM 等多种任务上均可实现 2–7× 的训练加速，是一个真正意义上的"即插即用"加速模块。该工作被 CVPR 2026 评选为 Highlight 论文，并被 SIGGRAPH Asia 2025 3DGS 快速重建挑战赛冠军方案采用为核心组件。

**亮点**：

1. **基于多视角一致性的稠密化与剪枝策略，从根本上解决高斯数量冗余问题**：现有 3DGS 加速方法（如 DashGaussian、Mini-Splatting 等）通常依赖预算机制（budgeting）来限制高斯数量，但这类方法本质上是在"事后控制"，无法在训练早期避免冗余高斯的产生；FastGS 另辟蹊径，通过构建多视角 L1 损失图来主动评估每个高斯的跨视角贡献度，使稠密化和剪枝决策具有明确的几何意义——只有在多个视角下均有显著贡献的高斯才会被保留和增殖，从而在训练全程维持高效的高斯数量，在 Mip-NeRF 360 数据集上相比 DashGaussian 实现 3.32× 加速，在 Deep Blending 数据集上相比原始 3DGS 实现 15.45× 加速
2. **真正的"即插即用"通用加速模块，覆盖 3DGS 全任务生态**：FastGS 的设计目标不是针对特定场景类型的专用优化，而是作为通用加速框架适配整个 3DGS 生态——实验证明，FastGS 在静态场景重建（Mip-NeRF 360、T&T、Deep Blending）、动态场景重建（4D-GS）、表面重建（2DGS）、稀疏视角重建（DNGaussian）、大尺度重建（CityGaussian）和 SLAM（MonoGS）等六类任务上均实现 2–7× 训练加速，且渲染质量不降；这种跨任务通用性使 FastGS 成为 3DGS 社区的基础加速基础设施，被 SIGGRAPH Asia 2025 3DGS 快速重建挑战赛冠军方案（3DV-CASIA 团队）采用为核心组件
3. **100 秒完成单场景训练，推动 3DGS 走向实时重建应用**：FastGS 在 Tanks & Temples 的 train 场景上可在约 100 秒内完成训练（原始 3DGS 约需 30 分钟），将 3DGS 的训练时间从"分钟级"压缩至"秒级"；这一突破对于需要快速建模的实际应用场景（如机器人实时建图、AR/VR 内容快速生成、工业质检等）具有重要意义，也为 3DGS 与在线 SLAM 系统的深度融合提供了可行性基础；代码已开源（https://github.com/fastgs/FastGS），CVPR 2026 Highlight 的认可进一步证明了该工作在学术界的影响力

### 2026-05-18

**DiffusionRenderer: Neural Inverse and Forward Rendering with Video Diffusion Models**
**DiffusionRenderer：基于视频扩散模型的神经逆向与正向渲染统一框架**

![DiffusionRenderer teaser图](https://km.sankuai.com/api/file/cdn/2756902383/237347564759?contentType=0&isNewContent=false)

- **来源**：CVPR 2025 Oral（NVIDIA Research × 多伦多大学 × 矢量研究所 × 伊利诺伊大学香槟分校）
- **作者**：Ruofan Liang, Zan Gojcic, Huan Ling, Jacob Munkberg, Jon Hasselgren, Zian Wang, Wenzheng Chen, Sanja Fidler, Nandita Vijaykumar
- **链接**：https://arxiv.org/abs/2501.18590 | 项目主页：https://research.nvidia.com/labs/toronto-ai/DiffusionRenderer/ | 代码：https://github.com/nv-tlabs/diffusion-renderer

**核心内容**：理解和建模光照效果是计算机视觉与图形学的基础任务。经典的基于物理的渲染（PBR）能精确模拟光线传输，但依赖于难以从真实场景中获取的精确场景表示——包括显式三维几何、高质量材质属性和光照条件。逆向渲染（Inverse Rendering）旨在从图像中反推这些场景属性，但长期以来面临严重的病态性（ill-posed）问题：材质、几何与光照之间存在高度耦合，难以准确分解。本文提出 DiffusionRenderer，首次将神经逆向渲染与正向渲染统一在一个框架中。逆向渲染模块利用强大的视频扩散模型先验，从真实世界视频中准确估计 G-buffer（包含法线、深度、漫反射反照率、粗糙度、金属度等材质属性），为图像编辑任务提供接口；正向渲染模块则无需显式光线传输模拟，直接基于 G-buffer 和指定光照条件生成逼真图像。两个模块相互促进：逆向渲染模块为正向渲染模块提供训练数据，正向渲染模块则验证逆向渲染结果的物理一致性。实验表明，DiffusionRenderer 在逆向渲染和正向渲染两个任务上均超越当前最先进方法，并从单段视频输入实现重新打光（relighting）、材质编辑和真实感物体插入等实用应用。该工作被 CVPR 2025 评选为 Oral 论文，是 NVIDIA 在神经渲染领域的重要突破，已在创意行业（广告、电影、游戏）和物理 AI 开发（机器人、自动驾驶合成数据增强）中展现出广泛应用前景。

**亮点**：

1. **首次将逆向渲染与正向渲染统一在单一神经框架中，突破传统两阶段分离范式**：传统逆向渲染方法（如 NeRF-based IR、GS-based IR）通常将材质/几何估计与重新渲染作为独立步骤处理，DiffusionRenderer 则通过共享视频扩散模型骨干网络，让逆向渲染模块（G-buffer 估计）和正向渲染模块（基于 G-buffer 的图像合成）在统一框架内协同训练——逆向模块产生的 G-buffer 直接作为正向模块的训练数据，正向模块的渲染质量反过来约束逆向模块的估计精度，形成自洽的闭环；这一设计不仅提升了两个任务的性能，还使系统能够从单段真实视频中端到端地完成场景理解与重新渲染
2. **利用视频扩散模型强大先验解决逆向渲染的病态性问题**：逆向渲染的核心难点在于材质-光照-几何的分解歧义（如漫反射与高光的混淆、法线与材质的耦合），传统方法依赖手工设计的物理约束或大量正则化项来缓解这一问题，效果有限；DiffusionRenderer 另辟蹊径，将预训练视频扩散模型（基于大规模真实视频数据学习的强大生成先验）迁移到 G-buffer 估计任务，使模型能够利用视频中的时序一致性和场景统计先验来约束分解结果；实验表明，这一策略在法线估计、材质分解等子任务上均显著优于此前的专用方法，尤其在复杂光照和高反射材质场景下优势明显
3. **从单段视频实现实用级重新打光与材质编辑，推动物理 AI 数据增强**：DiffusionRenderer 的最终应用价值体现在两个维度：一是创意内容生成——用户只需提供一段普通视频，即可在任意光照条件下重新渲染场景（如将白天场景转为夜景、将阳光明媚转为阴天），或替换物体材质（如将金属表面改为木质纹理），为广告、电影和游戏开发提供强大的后期制作工具；二是物理 AI 数据增强——通过在不同光照条件下重新渲染合成数据集，可以低成本生成大量多样化训练数据，显著提升机器人感知和自动驾驶模型在不同光照环境下的鲁棒性；CVPR 2025 Oral 的认可和 NVIDIA 的工程化推进（代码已开源）表明该工作具有重要的学术价值和产业影响力

### 2026-05-19

**MUSt3R: Multi-view Network for Stereo 3D Reconstruction**
**MUSt3R：面向大规模图像集合的多视图三维重建网络**

![MUSt3R 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/237597672075?contentType=0&isNewContent=false)

- **来源**：CVPR 2025（NAVER Labs Europe）
- **作者**：Yohann Cabon, Lucas Stoffl, Leonid Antsfeld, Gabriela Csurka, Boris Chidlovskii, Jerome Revaud, Vincent Leroy（NAVER Labs Europe）
- **链接**：https://arxiv.org/abs/2503.01661 | 代码：https://github.com/naver/must3r

**核心内容**：DUSt3R 开创了无需相机标定和位姿先验的稠密三维重建新范式，但其底层仍以图像对为基本处理单元——N 张图像需处理 O(N²) 对，再通过代价高昂的全局对齐优化融合结果，在大规模图像集合场景下存在严重的计算瓶颈。本文提出 MUSt3R（Multi-view Network for Stereo 3D Reconstruction），对 DUSt3R 架构进行了系统性扩展：首先将网络改造为对称结构，使其能够直接在统一全局坐标系下预测所有视图的三维结构，彻底消除了成对处理后的全局对齐步骤；其次引入多层记忆机制（multi-layer memory mechanism），使模型能够在处理新帧时高效利用历史帧的特征信息，将计算复杂度从 O(N²) 降至近线性，支持以高帧率推理数千张图像。MUSt3R 同时支持离线批处理和在线流式处理两种模式，可无缝应用于 SfM（运动恢复结构）和视觉 SLAM 场景。在多项三维下游任务上——包括无标定视觉里程计（VO）、相对相机位姿估计、尺度与焦距估计、三维重建和多视图深度估计——MUSt3R 均达到当前最先进性能，同时大幅降低了随视图数增多而累积的误差。

**亮点**：

1. **从成对处理到真正的多视图联合推理，消除 O(N²) 计算瓶颈**：DUSt3R 及其直接后继 MASt3R 的核心局限在于以图像对为基本处理单元，N 张图像需处理 N(N-1)/2 对，随后还需运行代价高昂的全局对齐优化（Bundle Adjustment 风格的迭代优化）；MUSt3R 通过将网络改造为对称多视图架构，使模型能够在单次前向传播中联合处理多张图像，直接在统一全局坐标系下输出所有视图的三维点图，彻底跳过全局对齐步骤；配合多层记忆机制，MUSt3R 在处理大规模图像集合时的计算复杂度接近线性，在 1000 张图像规模下相比 DUSt3R 实现数量级的速度提升，同时误差累积问题也得到根本性改善。
2. **多层记忆机制实现高效在线推理，支持无限长视频流的实时三维重建**：MUSt3R 引入的多层记忆机制是其区别于 Fast3R 等"全图并行"方案的关键设计——记忆模块以紧凑的特征向量形式存储历史帧的几何信息，新帧到来时通过注意力机制与记忆交互，无需重新处理所有历史帧；这一设计使 MUSt3R 的内存占用和单帧处理时间不随视频长度增长，从而支持在线流式处理任意长度的视频序列；在无标定视觉里程计（VO）任务上，MUSt3R 在 EuRoC、TUM-RGBD 等标准 SLAM 数据集上超越此前所有无标定方法，展现了其在实时 SLAM 场景中的实用价值。
3. **统一框架覆盖 SfM 与 SLAM 全场景，多项三维任务达到 SOTA**：MUSt3R 的设计目标是成为通用的多视图三维理解基础模型——在离线模式下，它可以作为 SfM 流程的核心组件，直接从无序图像集合中恢复稠密三维结构和相机参数；在在线模式下，它可以作为视觉 SLAM 的前端，实时处理视频流并维护全局一致的三维地图；实验表明，MUSt3R 在相对位姿估计（RRA@5/RTA@5）、多视图深度估计（AbsRel/δ1）、三维重建（Chamfer Distance）等多项指标上均超越 DUSt3R、MASt3R 和 Fast3R，是 DUSt3R 系列架构演进的重要里程碑，也为后续视觉几何基础模型的发展提供了重要参考。

### 2026-05-20

**MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors**
**MASt3R-SLAM：基于三维重建先验的实时稠密 SLAM**

![MASt3R-SLAM 系统架构示意图](https://km.sankuai.com/api/file/cdn/2756902383/237809969733?contentType=0&isNewContent=false)

- **来源**：CVPR 2025（Imperial College London）
- **作者**：Riku Murai*, Eric Dexheimer*, Andrew J. Davison（* 同等贡献，帝国理工学院）
- **链接**：https://arxiv.org/abs/2412.12392 | 代码：https://github.com/rmurai0610/MASt3R-SLAM | 项目页：https://edexheim.github.io/mast3r-slam/

**核心内容**：MASt3R-SLAM 是首个以双视图三维重建先验（MASt3R）为基础自底向上构建的实时单目稠密 SLAM 系统。传统 SLAM 系统通常依赖手工设计的特征点匹配和几何约束，难以在无相机标定信息的情况下实现稠密重建。MASt3R-SLAM 的核心思路是将 MASt3R 强大的三维重建先验直接嵌入 SLAM 框架的各个模块：通过点图匹配（pointmap matching）实现大规模并行相机跟踪，利用光线角度误差最小化进行局部融合，构建关键帧图并执行回环检测，最终通过二阶全局优化（second-order global optimisation）获得全局一致的位姿和稠密几何。系统除唯一相机中心外不对相机模型做任何假设，在野外视频序列上表现鲁棒，在标准 GPU 上可达 15 FPS 实时性能。在已知相机标定的情况下，对系统进行简单修改即可在多个基准测试上达到最先进性能，涵盖 EuRoC、TUM-RGBD、ScanNet 等主流 SLAM 数据集。

**亮点**：

1. **首次将视觉几何基础模型（MASt3R）直接嵌入实时 SLAM 框架，实现无标定稠密重建**：MASt3R-SLAM 不是将 MASt3R 作为离线预处理工具，而是将其三维重建先验深度集成到 SLAM 的跟踪、建图、回环检测和全局优化各个核心模块中；系统利用 MASt3R 输出的点图（pointmap）进行大规模并行相机跟踪，通过最小化光线角度误差（ray angular error）实现高效局部融合，无需依赖传统 SLAM 中的特征点提取与匹配流程；这一设计使系统在无需任何相机内参先验的情况下，仍能在野外视频序列上实现鲁棒的实时稠密建图，是视觉几何基础模型从离线重建走向在线 SLAM 的重要里程碑
2. **即插即用的单目 SLAM 系统，15 FPS 实时性能，多基准 SOTA**：MASt3R-SLAM 在标准 GPU 上实现 15 FPS 的实时稠密重建，在 EuRoC MAV、TUM-RGBD、ScanNet 等主流 SLAM 基准上达到最先进性能；系统设计为即插即用（plug-and-play）模式，可直接处理单目 RGB 视频而无需深度传感器或 IMU；在已知相机标定的情况下，通过简单修改即可进一步提升精度，展现了系统的灵活性和实用性；代码已开源，为后续基于视觉几何基础模型的 SLAM 研究提供了重要的基础设施
3. **二阶全局优化保证全局一致性，回环检测解决长序列漂移问题**：MASt3R-SLAM 引入了高效的关键帧图构建机制和回环检测模块，通过检索相似历史帧并建立约束来消除长序列中的累积漂移；在全局优化阶段，系统采用二阶优化方法（second-order global optimisation）对所有关键帧位姿和三维点图进行联合优化，相比一阶方法收敛更快、精度更高；这一设计使 MASt3R-SLAM 在长走廊、大规模室内场景等传统 SLAM 系统容易失败的场景中仍能保持全局一致的轨迹和稠密地图，为机器人导航和 AR/VR 应用提供了可靠的三维感知基础

### 2026-05-21｜SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos（单目 RGB 视频实时稠密三维重建）

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2025 Highlight　**机构**：北京大学 × 香港大学

- **作者**：刘宇政、董思言（共同一作）、王书哲、尹英达、杨言超、樊庆楠、陈宝权（北京大学 × 香港大学）
- **链接**：https://arxiv.org/abs/2412.09401 | 代码：https://github.com/PKU-VCL-3DV/SLAM3R | CVPR 页面：https://openaccess.thecvf.com/content/CVPR2025/html/Liu_SLAM3R_Real-Time_Dense_Scene_Reconstruction_from_Monocular_RGB_Videos_CVPR_2025_paper.html

![SLAM3R 系统架构与重建效果展示](https://km.sankuai.com/api/file/cdn/2756902383/238016955121?contentType=0&isNewContent=false)

**核心内容**：SLAM3R 是北京大学陈宝权团队联合香港大学等机构推出的实时稠密三维重建系统，首次实现从单目 RGB 长视频中实时且高质量地重建场景稠密点云，被 CVPR 2025 评为 Highlight 论文，并荣获第四届中国三维视觉大会（China3DV 2025）年度最佳论文（TOP1）。SLAM3R 的核心创新在于通过前馈神经网络将局部三维重建（Image-to-Pointmap，I2P）与全局坐标配准（Local-to-World，L2W）无缝集成为端到端系统，无需显式估计相机参数。I2P 网络基于 DUSt3R 架构，以滑动窗口方式处理视频帧，直接从多视图 RGB 图像回归局部三维点图；L2W 网络则以增量方式将局部点图逐步注册到全局坐标系，通过置信度图过滤噪声点，最终构建完整场景的稠密点云。系统使用消费级显卡（如 RTX 4090D）即可达到 20+ FPS 的实时性能，在 ScanNet、7-Scenes、ETH3D 等多个基准数据集上的重建准确度和完整度均达到当前最先进水平，同时兼顾了运行效率与重建质量。

**亮点**：

1. **无需相机参数的端到端实时稠密重建，突破传统 SLAM 三角困境**：SLAM3R 彻底摒弃了传统 SLAM 系统中显式相机位姿估计和三角化的流程，直接通过前馈神经网络从 RGB 视频帧回归三维点图；系统采用双层架构——I2P 网络处理局部多视图窗口生成局部点图，L2W 网络负责增量式全局坐标配准——两个网络均基于 DUSt3R 架构并以其权重初始化，实现了从局部到全局的无缝三维重建；这一设计使 SLAM3R 在无需任何相机内参、外参先验的情况下，仍能从普通手机拍摄的 RGB 视频中实时生成高质量稠密点云，极大降低了三维重建的使用门槛
2. **20+ FPS 实时性能，准确度与完整度双 SOTA，消费级 GPU 可用**：SLAM3R 在 RTX 4090D 等消费级显卡上实现 20+ FPS 的实时稠密重建，在 ScanNet、7-Scenes、ETH3D 等主流三维重建基准上同时达到重建准确度（Accuracy）和完整度（Completeness）的最先进水平；相比依赖离线优化的传统多阶段方法（如 COLMAP + MVS），SLAM3R 在保持相当重建质量的同时将处理速度提升了数个数量级；系统代码已完全开源，支持在线重建与可视化，为学术研究和工业应用提供了即用型的实时三维重建基础设施
3. **置信度感知的增量式全局配准，有效抑制长序列漂移**：SLAM3R 的 L2W 网络采用增量式处理策略，每次将新的局部点图注册到已有全局坐标系时，利用 I2P 网络输出的置信度图对点图进行自适应过滤，优先保留高置信度的三维点参与全局配准；这一机制有效抑制了长视频序列中因噪声点积累导致的漂移问题，使系统在大规模室内场景（如长走廊、多房间连通空间）中仍能保持全局一致的稠密地图；结合 CVPR 2025 Highlight 和 China3DV 2025 年度最佳论文的双重认可，SLAM3R 代表了当前单目实时稠密三维重建领域的最高水平

### 2026-05-29｜WildGS-SLAM: Monocular Gaussian Splatting SLAM in Dynamic Environments（动态环境中的单目高斯泼溅 SLAM）

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2025　**机构**：Stanford University × ETH Zürich × Microsoft

- **作者**：Jianhao Zheng, Zihan Zhu, Valentin Bieri, Marc Pollefeys, Songyou Peng, Iro Armeni（斯坦福大学 × ETH Zürich × 微软）
- **链接**：https://arxiv.org/abs/2504.03886 | 代码：https://github.com/GradientSpaces/WildGS-SLAM | 项目页：https://wildgs-slam.github.io/

![WildGS-SLAM 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/239336324405?contentType=0&isNewContent=false)

**核心内容**：WildGS-SLAM 是斯坦福大学与 ETH Zürich 联合提出的首个面向动态环境的单目 RGB Gaussian Splatting SLAM 系统，被 CVPR 2025 收录。传统 SLAM 系统普遍假设场景静态，在行人、车辆等动态物体存在时会发生严重的跟踪漂移和建图污染。WildGS-SLAM 的核心创新是引入不确定性感知几何建图（uncertainty-aware geometric mapping）机制：系统利用预训练的 DINOv2 特征训练一个轻量级多层感知机（MLP），在线预测每个像素的不确定性图（uncertainty map），无需任何语义标签或深度传感器即可自动识别动态区域。该不确定性图被无缝嵌入稠密 Bundle Adjustment（BA）优化和 3D Gaussian 地图优化两个核心模块，通过软抑制（soft suppression）策略降低动态区域的梯度权重，从而在跟踪和建图过程中自动过滤动态干扰物。系统以 3D Gaussian Splatting 作为场景表示，支持高质量新视角合成，在多个动态场景数据集上实现无伪影渲染，在室内和室外场景中均超越现有动态 SLAM 方法。

**亮点**：

1. **无需语义标签的动态感知，DINOv2 特征驱动在线不确定性预测**：WildGS-SLAM 彻底摆脱对预定义动态类别语义分割的依赖，利用 DINOv2 的强大视觉特征训练轻量级 MLP 在线预测逐像素不确定性；这一设计使系统能够自动发现任意未知动态物体（包括非刚体、局部运动等），无需人工标注或类别先验，在真实"野外"场景中展现出更强的泛化能力；不确定性图以连续值形式表达，通过软抑制策略而非硬性 mask 参与优化，保留了场景中局部可靠信息，避免了二值化 mask 带来的信息损失
2. **3DGS 场景表示实现高质量无伪影新视角合成**：WildGS-SLAM 以 3D Gaussian Splatting 作为场景表示，将不确定性感知机制深度集成到 Gaussian 地图优化中，在动态物体存在的情况下仍能构建干净的静态场景 Gaussian 地图；系统在多个动态场景数据集（包含室内和室外场景）上实现无伪影的高保真新视角合成，渲染质量显著优于基于 NeRF 或点云的动态 SLAM 方法；这一能力使 WildGS-SLAM 不仅适用于机器人导航等定位任务，还能为 AR/VR 等需要高质量场景渲染的应用提供支持
3. **室内外场景全面超越 SOTA，单目 RGB 输入无需深度传感器**：WildGS-SLAM 仅使用单目 RGB 视频作为输入，无需深度传感器或 IMU，在多个动态场景基准数据集上的跟踪精度、建图质量和渲染效果均超越现有动态 SLAM 方法（包括 DynaSLAM、MonoGS、Splat-SLAM 等）；系统在室内（博物馆、办公室等）和室外（街道、广场等）场景中均展现出强鲁棒性，验证了不确定性感知机制的通用性；代码已开源，为动态环境 SLAM 领域的后续研究提供了重要的基础设施

### 2026-05-22｜CraftsMan3D: High-fidelity Mesh Generation with 3D Native Diffusion and Interactive Geometry Refiner（基于原生三维扩散与交互式几何细化的高保真网格生成）

**方向**：三维生成（3D Generation）　**来源**：CVPR 2025（评审满分）　**机构**：香港科技大学 × Adobe Research × 光影焕像

- **作者**：李威宇、刘嘉瑞、阎鸿禹（共同一作）、陈锐、梁奕勋、陈学林、谭平、龙晓晓（香港科技大学 × Adobe Research × 光影焕像）
- **链接**：https://arxiv.org/abs/2405.14979 | 代码：https://github.com/HKUST-SAIL/CraftsMan3D | 项目页：https://craftsman3d.github.io/ | CVPR 页面：https://openaccess.thecvf.com/content/CVPR2025/papers/Li_CraftsMan3D_High-fidelity_Mesh_Generation_with_3D_Native_Diffusion_and_Interactive_CVPR_2025_paper.pdf

![CraftsMan3D 系统架构与生成效果展示](https://km.sankuai.com/api/file/cdn/2756902383/238223018765?contentType=0&isNewContent=false)

**核心内容**：CraftsMan3D 是香港科技大学谭平教授团队联合 Adobe Research 和光影焕像推出的高保真三维网格生成系统，在 CVPR 2025 获得三位评审一致满分评价，并被 Roblox、腾讯混元 Hunyuan3D-2、XR-3DGen 等多家知名企业引用。该系统借鉴传统艺术家建模工作流，将三维生成分为两个阶段：第一阶段由原生三维扩散模型（3D Native Diffusion）直接在三维空间中生成具有平滑几何形状的粗糙网格（约 5 秒），无需依赖多视图图像的中间表示；第二阶段通过法线增强的几何细化器（Normal-based Geometry Refiner）对粗糙网格进行高频细节补全（约 20 秒），利用 2D 法线扩散模型生成多视图法线图并将其转化为精细几何细节。系统支持文本和图像两种输入条件，生成的网格具有规则的拓扑结构（regular mesh topology）和丰富的表面细节，可直接用于游戏、影视等工业级三维内容创作场景。此外，系统还支持类似 ZBrush 的交互式几何编辑，用户可在生成结果基础上进行局部修改，实现人机协同的三维创作流程。

**亮点**：

1. **原生三维扩散模型，彻底摆脱多视图中间表示的几何歧义**：CraftsMan3D 的第一阶段采用在三维空间中直接运行的扩散模型（3D Native Diffusion），以隐式神经表示（如 TriPlane 或 SDF）为生成目标，无需先生成多视图图像再进行三维重建；这一设计从根本上避免了现有 text/image-to-3D 方法中因多视图不一致导致的几何歧义和过度平滑问题；原生三维扩散模型能够直接学习三维形状的分布，生成具有多样化形状和规则网格拓扑的粗糙几何，为后续细化提供高质量的几何基础；该方法在形状多样性和几何准确性上均显著优于基于 Score Distillation Sampling（SDS）的优化方法和基于多视图重建的前馈方法
2. **法线增强的两阶段生成流程，30 秒内实现工业级高保真网格**：CraftsMan3D 的第二阶段引入法线增强几何细化器，利用 2D 法线扩散模型从粗糙网格渲染多视图法线图，再通过法线引导的几何优化将高频表面细节（如皱纹、纹理凹凸、锐利边缘）精确转化为网格几何；整个两阶段流程仅需约 30 秒即可完成，生成的网格具有规则拓扑结构，可直接导入 Blender、Maya 等主流三维软件进行后续编辑；相比需要数分钟甚至数小时的优化方法，CraftsMan3D 在保持高保真度的同时实现了工业级的生成效率，已被 Roblox、腾讯混元 Hunyuan3D-2 等头部平台采用
3. **支持交互式几何编辑，实现人机协同的三维创作闭环**：CraftsMan3D 不仅是一个自动生成系统，还支持类似 ZBrush 的交互式几何细化操作——用户可以在系统生成的粗糙网格基础上，通过笔刷绘制、局部变形等方式提供编辑指令，系统将用户的编辑意图与法线细化器结合，实时生成符合用户意图的精细几何；这一人机协同设计使 CraftsMan3D 既能作为全自动的三维内容生成工具，也能作为辅助设计师的智能建模助手，大幅降低了高质量三维资产的创作门槛；代码和预训练权重已完全开源，为三维生成领域的后续研究提供了重要的基础设施

### 2026-05-25｜RetimeGS: Continuous-Time Reconstruction of 4D Gaussian Splatting（4D 高斯泼溅的连续时间重建）

**方向**：3D Gaussian Splatting（动态场景 4DGS）　**来源**：CVPR 2026 Oral　**机构**：香港科技大学（HKUST）

- **作者**：Xuezhen Wang、Li Ma、Yulin Shen、Zeyu Wang、Pedro V. Sander（香港科技大学）
- **链接**：https://arxiv.org/abs/2603.13783 | 项目页：https://william-wang2.github.io/RetimeGS/ | CVPR 页面：https://cvpr.thecvf.com/virtual/2026/poster/40312

![RetimeGS teaser图](https://km.sankuai.com/api/file/cdn/2756902383/238498627759?contentType=0&isNewContent=false)

**核心内容**：RetimeGS 是香港科技大学 Pedro V. Sander 团队提出的 4D Gaussian Splatting 新方法，被 CVPR 2026 评为 Oral 论文。现有 4DGS 方法通常在离散帧索引上过拟合，在帧间插值时会产生严重的"鬼影"（ghosting）伪影，本质上是一种时间混叠（temporal aliasing）问题。RetimeGS 通过显式建模每个 3D 高斯基元的时间行为来解决这一问题：引入正则化时间不透明度（双 Sigmoid 短尾分布）约束高斯基元的时间存在范围，并使用 Catmull-Rom 样条轨迹对高斯基元的连续运动进行建模，从而实现任意时间戳的平滑渲染。此外，RetimeGS 还结合了光流引导的初始化与监督、三重渲染监督（triple-rendering supervision）以及动态拉伸策略，共同保证大运动场景下的时间一致性。在包含快速运动、非刚性形变和严重遮挡的数据集上，RetimeGS 在 Stage-Capture 数据集上达到 30.08 dB PSNR，超越先前 SOTA 1.29 dB，实现了无鬼影、时间连贯的动态场景重建。

**亮点**：

1. **首次将时间混叠问题引入 4DGS 领域，提出正则化时间不透明度解决鬼影伪影**：RetimeGS 将现有 4DGS 方法在帧间插值时出现的鬼影问题明确定义为"时间混叠"，并针对性地引入双 Sigmoid 短尾分布对每个高斯基元的时间不透明度进行正则化，强制高斯基元在时间维度上具有有限的存在窗口；这一设计从根本上防止了高斯基元在不应出现的时间戳上"泄漏"，消除了插值时的鬼影现象；相比现有方法依赖隐式时间编码或简单线性插值，RetimeGS 的显式时间建模更具可解释性，也更易于控制时间行为
2. **Catmull-Rom 样条轨迹建模连续运动，支持任意时间戳的高质量渲染**：RetimeGS 使用 Catmull-Rom 样条曲线对每个高斯基元的运动轨迹进行参数化，相比线性插值或低阶多项式，样条轨迹能够更准确地捕捉非线性、大幅度的物体运动；结合光流引导的初始化（利用双向光流为高斯基元提供运动先验）和三重渲染监督（在当前帧、前一帧和后一帧同时施加渲染约束），系统能够在大运动、非刚性形变和严重遮挡等极端条件下保持时间连贯性；这使得 RetimeGS 不仅适用于慢动作回放，还能支持任意时间戳的高质量新视角合成，为视频后期制作和时间编辑提供了强大工具
3. **CVPR 2026 Oral 认可，在 Stage-Capture 数据集上超越 SOTA 1.29 dB PSNR**：RetimeGS 在包含快速运动、非刚性形变和严重遮挡的 Stage-Capture 数据集上达到 30.08 dB PSNR，超越先前最优方法 1.29 dB，并在视觉质量上显著消除了鬼影伪影；该工作被 CVPR 2026 评为 Oral 论文（接收率约 3%），代表了动态场景 4DGS 重建领域的最新进展；RetimeGS 的方法简洁有效，核心组件（时间不透明度正则化 + 样条轨迹）可作为即插即用模块集成到现有 4DGS 框架中，具有较强的通用性和实用价值

### 2026-05-26｜Neural Inverse Rendering from Propagating Light（从传播光中进行神经逆向渲染）

**方向**：NeRF / 逆向渲染　**来源**：CVPR 2025 最佳学生论文（Best Student Paper Award）　**机构**：多伦多大学 × 卡内基梅隆大学

- **作者**：Anagh Malik、Benjamin Attal、Andrew Xie、Matthew O'Toole、David B. Lindell（多伦多大学 × 卡内基梅隆大学）
- **链接**：https://arxiv.org/abs/2506.05347 | 项目页：https://anaghmalik.com/InvProp/ | CVF 页面：https://openaccess.thecvf.com/content/CVPR2025/papers/Malik_Neural_Inverse_Rendering_from_Propagating_Light_CVPR_2025_paper.pdf

![Neural Inverse Rendering from Propagating Light - Teaser](https://km.sankuai.com/api/file/cdn/2756902383/238735735074?contentType=0&isNewContent=false)

**核心内容**：本文提出了首个基于物理模型的神经逆向渲染系统，能够从多视点、时间分辨的闪光激光雷达（Flash LiDAR）测量数据中重建场景几何与材质，并生成新视角下的光传播视频。传统 LiDAR 仅利用"第一束光"的返程时间（即直接光），而丢弃了大量因多次散射产生的间接光信息；在强间接光场景（如室内角落、遮挡区域）中，这会导致几何重建误差高达 72%。本文的核心创新是"时间分辨辐射缓存"（Time-Resolved Radiance Cache）：将场景划分为哈希编码体素网格，预先存储任意位置、任意方向的无限次弹射辐射能量图谱，将直接光（解析计算）与间接光（神经网络预测）分离处理，并通过可微渲染方程对光脉冲的完整传播过程进行建模与优化。系统在仿真和真实数据集上均优于现有方法（PSNR 30.99 dB，法向误差 8.45°），并解锁了多项新能力：瞬态重光照（Transient Relighting）、材质分解（Material Decomposition）以及非视域成像（Non-Line-of-Sight Reconstruction，精度达 89%）。该工作荣获 CVPR 2025 最佳学生论文奖，是逆向渲染与瞬态成像交叉领域的里程碑成果。

**亮点**：

1. **首个物理驱动的瞬态神经逆向渲染系统，将间接光纳入几何重建**：现有逆向渲染方法（包括 NeRF-based IR）通常假设稳态光照，忽略光在场景中的传播时序；本文首次将时间分辨（picosecond 级）的光传播测量引入神经逆向渲染框架，通过显式建模直接光与多次弹射间接光的时间分布，在强间接光场景中将几何重建误差降低 72%；这一突破使得 LiDAR 不再只是"测距仪"，而成为能够感知完整光传输物理过程的三维重建传感器
2. **时间分辨辐射缓存技术，将无限次弹射间接光计算效率提升 23 倍**：本文提出的时间分辨辐射缓存（Time-Resolved Radiance Cache）是对传统辐射缓存技术的时间维度扩展，通过哈希编码体素网格存储场景中任意点、任意方向的辐射能量随时间的分布；该缓存将原本需要递归追踪的无限次弹射间接光转化为单次神经网络查询，在保持物理精度的同时将计算效率提升 23 倍；结合可微渲染方程，系统能够端到端优化几何（SDF）、材质（BRDF）和光源参数，实现真正意义上的物理一致性逆向渲染
3. **CVPR 2025 最佳学生论文，解锁瞬态重光照与非视域成像等新能力**：本文荣获 CVPR 2025 最佳学生论文奖（Best Student Paper Award），是该届大会最高荣誉之一；系统在完成逆向渲染后，不仅能够实现多视角时间分辨重光照（在新光源条件下渲染光传播视频），还能自动将测量数据分解为直接光和间接光分量，并利用间接光信息实现非视域成像（Non-Line-of-Sight Reconstruction），在遮挡物后方目标的重建精度达到 89%；这些新能力展示了瞬态神经逆向渲染在自动驾驶感知、医学成像和安防探测等领域的广阔应用前景

### 2026-05-27｜MVSAnywhere: Zero-Shot Multi-View Stereo（零样本多视图立体重建）

**方向**：多视图立体重建（MVS）　**来源**：CVPR 2025　**机构**：Niantic Labs × 爱丁堡大学 × 萨拉戈萨大学

- **作者**：Sergio Izquierdo、Mohamed Sayed、Michael Firman、Guillermo Garcia-Hernando、Daniyar Turmukhambetov、Javier Civera、Oisin Mac Aodha、Gabriel Brostow、Jamie Watson（Niantic Labs）
- **链接**：https://arxiv.org/abs/2503.22430 | 项目页：https://nianticlabs.github.io/mvsanywhere/ | CVF 页面：https://openaccess.thecvf.com/content/CVPR2025/html/Izquierdo_MVSAnywhere_Zero-Shot_Multi-View_Stereo_CVPR_2025_paper.html

![MVSAnywhere - Teaser](https://km.sankuai.com/api/file/cdn/2756902383/238936890893?contentType=0&isNewContent=false)

**核心内容**：从多张图像中精确计算深度（多视图立体重建，MVS）是计算机视觉的基础难题，但现有方法往往只在特定领域（室内/室外、固定深度范围）表现良好，难以跨场景泛化。本文来自 Niantic Labs，提出了 MVSA（Multi-View Stereo Anywhere），一个能够在任意场景、任意深度范围下工作的零样本通用 MVS 架构。MVSA 的核心创新在于三个方面：① 成本体积块化器（Cost Volume Patchifier）：将传统成本体积以 Patch 方式 Token 化，在保留深度细节的同时融入单目 ViT 特征，统一处理多视图匹配信息；② 单/多目线索融合模块（Mono/Multi Cue Combiner）：自适应地结合单目深度线索（ViT 提取的全局语义信息）与多视图立体匹配线索，解决场景遮挡和纹理缺失区域的深度估计问题；③ 视角数量无关与尺度无关的自适应成本体积：通过引入几何元数据（已知相机位姿和焦距），在可变数量输入视图下构建尺度自适应成本体积，自动估计场景有效深度范围，无需先验假设。在涵盖室内（ScanNet）、室外（Tanks and Temples）、无人机视角、文化遗产（ETH3D）等五个多样化数据集组成的 Robust Multi-View Depth Benchmark（RMVDB）上，MVSA 以零样本方式超越了所有现有 MVS 方法和单目深度基线，成为当前多视图深度估计的 SOTA 通用模型。

**亮点**：

1. **首个真正意义上的"通用 MVS"模型，零样本跨域泛化能力达到 SOTA**：以往的 MVS 方法（如 MVSNet、TransMVSNet、GeoMVSNet 等）在各自训练数据分布内表现出色，但换到不同场景类型（如从室内换到无人机视角）或不同深度范围（如从米级场景到公里级场景）后性能大幅下滑；MVSA 通过在大规模多域数据上联合训练，并配合尺度无关的自适应成本体积设计，在从未见过的 5 个测试域上均达到最优零样本深度估计结果，为 MVS 领域向基础模型（Foundation Model）演进树立了重要基准
2. **单目与多视图线索自适应融合，突破传统 MVS 在纹理缺失区域的瓶颈**：传统基于成本体积的 MVS 方法在无纹理区域（天花板、白墙、玻璃等）容易产生深度空洞，因为缺乏纹理意味着无法通过多视图匹配找到可靠对应点；MVSA 引入预训练 ViT 作为单目先验，通过 Mono/Multi Cue Combiner 模块动态权衡何时相信多视图匹配结果、何时回退到单目语义估计，在保留多视图几何一致性的同时补全了传统 MVS 的"盲区"，实现了深度图的完整、平滑输出
3. **与基础模型架构趋势高度契合，对图像匹配与三维重建全流程具有重要参考价值**：MVSA 与同期出现的 DUSt3R、MASt3R、VGGT 等端到端几何基础模型在设计哲学上一脉相承——用 Transformer 统一建模几何先验与匹配信息，追求跨场景泛化；与 DUSt3R/VGGT 端到端直接回归点云不同，MVSA 保留了经典成本体积的可解释性和对大场景的扩展性，通过 ViT 特征增强而非完全替换成本体积，提供了一种兼顾精度、效率与可扩展性的 MVS 现代化路径，对稠密三维重建、SLAM 深度估计等下游任务均有直接借鉴意义

### 2026-05-28｜CUT3R: Continuous 3D Perception Model with Persistent State（具有持久状态的连续三维感知模型）

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2025　**机构**：UC Berkeley

- **作者**：Qianqian Wang、Yifei Zhang、Aleksander Holynski、Alexei A. Efros、Angjoo Kanazawa（UC Berkeley）
- **链接**：https://arxiv.org/abs/2501.12387 | 项目页：https://cut3r.github.io/ | CVF 页面：https://openaccess.thecvf.com/content/CVPR2025/html/Wang_Continuous_3D_Perception_Model_with_Persistent_State_CVPR_2025_paper.html

![CUT3R: 连续3D感知模型框架图](https://km.sankuai.com/api/file/cdn/2756902383/239126151945?contentType=0&isNewContent=false)

**核心内容**：CUT3R（Continuous Updating Transformer for 3D Reconstruction）是来自 UC Berkeley 的 CVPR 2025 论文，提出了一个具有持久状态的连续三维感知框架。与 DUSt3R/MASt3R 等需要一次性输入所有图像的方法不同，CUT3R 引入了一个带状态记忆的循环 Transformer 模型，能够以在线流式方式逐帧处理图像序列：每接收一帧新图像，模型就更新其内部状态，并生成当前帧的度量尺度点云（metric-scale pointmaps）——即每像素对应一个具有真实物理尺度的三维点。所有帧的点云共享同一坐标系，可随时间累积为连贯、稠密的场景重建。更进一步，CUT3R 的内部状态不仅记录了已观测区域的几何，还能通过"探针未观测的虚拟视角"来推断未曾看到过的场景区域，体现出强大的场景先验感知能力。该框架天然支持视频流（顺序帧）和无序照片集两种输入方式，能同时处理静态背景与动态物体，在多视角深度估计、相机位姿估计、视频深度估计、4D 动态场景重建等多项任务上达到 SOTA 性能，同时保持极低的推理延迟。

**亮点**：

1. **首个具有持久状态记忆的在线三维感知基础模型**：DUSt3R/MASt3R/VGGT 等前馈几何模型均假设所有图像同时可用（离线批处理），无法处理实时流式输入；CUT3R 通过引入循环状态（recurrent state），将历史所有帧的几何信息压缩并保持在模型状态中，每到达新帧只需一次前向传播即可完成增量式三维重建，实现了真正意义上的在线（online）连续三维感知，为机器人导航、SLAM 等实时应用提供了强大的 Transformer 基础模型方案。
2. **跨静态与动态内容的统一三维感知框架**：现有 3D 重建方法通常专为静态场景设计，遇到运动物体时往往产生伪影或失效；CUT3R 在设计上不区分静态背景和动态目标，在同一框架内统一建模，在 Sintel、Bonn、KITTI 等包含动态目标的数据集上仍能精准估计每帧深度和相机轨迹，4D 时序场景重建能力尤为突出。
3. **从状态推断未观测区域，体现世界模型（World Model）特质**：CUT3R 不仅能感知已观测区域，还能通过向模型"查询"任意虚拟未观测视角来补全场景几何，说明模型的内部状态已隐式编码了场景的完整三维结构先验；这一特性使 CUT3R 超越了"特征提取骨干"的定位，迈向能理解和预测三维世界的感知模型，对 Embodied AI（具身智能）和交互式三维重建具有重要意义。

### 2026-06-01｜TRELLIS: Structured 3D Latents for Scalable and Versatile 3D Generation（可扩展多功能三维生成的结构化三维隐空间）

**方向**：三维生成（3D Generation）　**来源**：CVPR 2025 Highlight　**机构**：清华大学 × 中国科学技术大学 × 微软亚洲研究院

- **作者**：Jianfeng Xiang、Zelong Lv、Sicheng Xu、Yu Deng、Ruicheng Wang、Bowen Zhang、Dong Chen、Xin Tong、Jiaolong Yang（清华大学 / 中国科学技术大学 / 微软亚洲研究院）
- **链接**：https://arxiv.org/abs/2412.01506 | 项目页：https://microsoft.github.io/TRELLIS/ | 代码：https://github.com/Microsoft/TRELLIS | CVF 页面：https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html

![TRELLIS 方法概览图：SLAT 统一结构化隐空间表示与整流流 Transformer 生成模型](https://km.sankuai.com/api/file/cdn/2756902383/239587510589?contentType=0&isNewContent=false)

**核心内容**：TRELLIS 是来自清华大学、中国科学技术大学与微软亚洲研究院的 CVPR 2025 Highlight 论文，提出了一种用于高质量、多功能三维资产生成的新型方法。其核心是统一的结构化隐空间表示（Structured LATent，SLAT）——将稀疏填充的三维网格与从强大视觉基础模型（DINOv2）提取的稠密多视图视觉特征相融合，同时捕获结构（几何）和纹理（外观）信息，并在解码时保持灵活性，可解码为辐射场（Radiance Fields）、3D 高斯（3D Gaussians）和网格（Meshes）等多种输出格式。基于 SLAT，作者设计了专为稀疏结构定制的整流流 Transformer（Rectified Flow Transformers）作为生成骨干，在包含 50 万个多样化三维资产的大规模数据集上训练了最高 20 亿参数的模型。TRELLIS 支持文本和图像两种条件输入，生成质量显著超越现有方法（包括同等规模的方法），并首次展示了灵活的输出格式选择和局部三维编辑能力。整个生成过程约 10 秒完成，代码、模型和数据已完全开源。

**亮点**：

1. **统一多格式输出的结构化隐空间（SLAT）**：TRELLIS 的核心创新在于 SLAT 表示——将稀疏三维网格结构与 DINOv2 提取的稠密多视图视觉特征融合，在单一隐空间中同时编码几何结构和外观纹理。不同于以往方法只能输出单一格式（如仅 NeRF 或仅网格），SLAT 通过为不同格式设计专用解码器，实现了从同一隐变量灵活解码为辐射场、3D 高斯或网格的能力，满足下游应用（渲染、物理仿真、游戏引擎）的多样化需求，是三维生成领域首个真正意义上的"格式无关"统一表示。
2. **大规模整流流 Transformer，生成质量全面超越 SOTA**：TRELLIS 采用专为稀疏 SLAT 结构定制的整流流 Transformer（Rectified Flow Transformers）作为生成模型，在 50 万个精心筛选的三维资产上训练了最高 20 亿参数的模型。在文本/图像到三维生成的多项基准上，TRELLIS 显著超越了 Shap-E、One-2-3-45、Zero123++、InstantMesh 等现有方法，尤其在几何细节保真度和纹理真实感上优势明显；整流流的直线轨迹特性使采样效率更高，约 10 秒即可完成高质量三维资产生成。
3. **首次实现局部三维编辑能力，开创三维生成新范式**：TRELLIS 不仅是一个生成模型，还首次展示了对已生成三维资产进行局部编辑的能力——用户可以指定三维资产的某个局部区域，通过文本或图像提示对该区域进行修改（如替换材质、改变形状、添加细节），而保持其余部分不变。这一能力在以往的三维生成方法中从未实现，为三维内容创作引入了类似 2D 图像编辑的交互式工作流，对游戏、影视、虚拟现实等三维内容产业具有重要的实用价值。

### 2026-06-02｜3D Student Splatting and Scooping（三维学生泼溅与舀取）

**方向**：3D Gaussian Splatting　**来源**：CVPR 2025 Oral　**机构**：University College London × University of Leeds × Central South University

- **作者**：Jialin Zhu、Jiangbei Yue、Feixiang He、He Wang（University College London / University of Leeds / Central South University）
- **链接**：https://arxiv.org/abs/2503.10148 | 项目页：https://drhewang.com/pages/SSS.html | 代码：https://github.com/realcrane/3D-student-splatting-and-scooping | CVF 页面：https://cvpr.thecvf.com/virtual/2025/oral/35367

![3D Student Splatting and Scooping：Student's t 分布与正负密度混合模型示意图](https://km.sankuai.com/api/file/cdn/2756902383/239814343209?contentType=0&isNewContent=false)

**核心内容**：3D Student Splatting and Scooping（SSS）是来自 UCL、利兹大学和中南大学的 CVPR 2025 Oral 论文，从根本上重新审视并改进了 3D Gaussian Splatting（3DGS）的基本范式。作者指出，3DGS 作为一种非归一化混合模型，其核心假设——必须使用高斯分布、必须采用"泼溅"（splatting）方式——并非必要约束。为此，他们提出用更灵活的 Student's t 分布替代高斯分布，并引入"舀取"（scooping）机制，即允许混合模型中存在负密度分量。正密度分量（splatting）负责描述场景中的实体结构，而负密度分量（scooping）则用于精细雕刻边界、消除伪影，两者协同工作，使模型具备更强的表达能力。为解决 Student's t 分布带来的优化挑战，作者还提出了一种新的原则性采样方法。在多个数据集、多种设置和多项指标的全面评估中，SSS 在质量和参数效率上均优于现有方法：在相同组件数量下达到更好或相当的质量，或在减少多达 82% 组件数量的情况下仍能获得可比结果。

**亮点**：

1. **突破 3DGS 基本范式，引入 Student's t 分布替代高斯**：3DGS 自提出以来，几乎所有后续工作都在高斯分布的框架内进行改进（如调整密度控制策略、引入外观模型等），而 SSS 从更根本的层面出发，论证了高斯分布并非最优选择。Student's t 分布具有更重的尾部（heavy tail），可通过自由度参数 ν 灵活控制尾部厚度，从而更精准地拟合场景中的细节纹理和尖锐边界，在相同组件数量下实现更高的渲染质量，为 3DGS 的基础表示研究开辟了新方向。
2. **首次引入负密度"舀取"机制，实现更精细的场景雕刻**：传统 3DGS 仅使用正密度分量叠加来构建场景，难以精确表达物体边界和细薄结构。SSS 创新性地允许混合模型中存在负密度分量（scooping），这些负分量可以"挖去"正分量叠加产生的多余密度，类似于雕塑中的减法操作，从而在不增加总组件数的前提下大幅提升几何精度和边界清晰度，是三维表示领域的一次重要概念创新。
3. **极高的参数效率，组件数减少 82% 仍保持可比质量**：SSS 在参数效率上表现突出——在多个基准数据集上，SSS 可以用比 3DGS 少 82% 的组件数量（即高斯/Student 分布的数量）达到相当的渲染质量，这意味着更小的模型体积、更快的渲染速度和更低的内存占用，对实时渲染、移动端部署等资源受限场景具有重要的实用价值。

### 2026-06-03｜Instant Gaussian Stream: Fast and Generalizable Streaming of Dynamic 3D Gaussians（即时高斯流：快速可泛化的动态三维高斯流式重建）

**方向**：动态三维重建 / 4D 场景表示　**来源**：CVPR 2025 Highlight　**机构**：香港大学 × 港科大 × 腾讯 PCG

- **作者**：Jinbo Yan、Rui Pan、Zhiwei Xu、Mulin Yu、Jiayi Liu、Xiaoxiao Long、Wei Yin（The University of Hong Kong / Hong Kong University of Science and Technology / Tencent PCG）
- **链接**：https://arxiv.org/abs/2503.16979 | 项目页：https://hustruan.github.io/IGS/

![IGS teaser](https://km.sankuai.com/api/file/cdn/2756902383/240534659341?contentType=0&isNewContent=false)

**核心内容**：IGS 提出了首个可泛化的动态 3D Gaussian Splatting 流式重建框架，能够从单目视频实时重建 4D 动态场景。核心贡献有三：（1）Generalizable Streaming 4D Gaussian Reconstruction——基于帧间光流对齐先验，以流式（online）方式逐帧生成 3D 高斯，无需离线优化，2.67 秒/帧可在 NVIDIA 4090 上完成单帧重建；（2）Temporal Anchor Mechanism——引入时序锚点缓存关键帧高斯，利用帧间运动连续性约束减少时域抖动，存储开销仅 7.9 MB/帧；（3）High-Fidelity Rendering——在 Neu3D、HyperNeRF、DyCheck 等动态场景基准上以 204 FPS 实时渲染，PSNR 34.15 dB，在质量与速度上均超越 3DGStream、Spacetime-GS（CVPR 2024）等强基线。该论文获 CVPR 2025 Highlight 认可，展示了将逐帧高斯重建推向工业实时应用的可行路径。

**亮点**：

1. **首个可泛化流式 4D 高斯重建，2.67 秒/帧极速重建动态场景**：不同于现有方法需对每段视频离线优化数小时，IGS 通过光流对齐先验与前馈网络直接预测每帧 3D 高斯属性，实现在线流式推理。每帧重建仅需 2.67 秒（对比 3DGStream 约 10–15 秒/帧），在动态场景重建速度上树立了新标杆，并以 CVPR 2025 Highlight 的成绩得到学界认可。
2. **时序锚点机制，以极低存储开销维持跨帧时域一致性**：IGS 引入时序锚点（Temporal Anchor）缓存关键帧的高斯表示，在生成新帧时利用帧间运动先验对锚点高斯进行轻量变形，从而避免逐帧独立生成导致的时域闪烁和不连贯问题。每帧存储开销仅 7.9 MB，远低于基于体素网格或隐式场方法，为流式部署和在线传输提供了实用保障。
3. **204 FPS 实时渲染，质量与速度双优于 CVPR 2024 强基线**：重建完成后，IGS 的高斯场景表示可以 204 FPS 的速率在标准 GPU 上实时渲染新视角，PSNR 达到 34.15 dB。在 Neu3D、HyperNeRF 等多个动态场景基准上，IGS 在 Per-frame Train Time vs. PSNR 的权衡图中显著优于 3DGStream（CVPR 2024）、Spacetime-GS（CVPR 2024）、4DGS（CVPR 2024）等同期工作，验证了可泛化流式框架的综合优势。

### 2026-06-04｜Prometheus: 3D-Aware Latent Diffusion Text-to-3D Generation by View-Conditioned Multiplane Representation（多视图条件多平面表示的三维感知隐式扩散文本转三维生成）

**方向**：Text-to-3D 生成 / 隐式扩散模型　**来源**：CVPR 2025　**机构**：Seoul National University × NAVER Labs

- **作者**：Yuning Zhang、Joo Chan Lee、Jaeseong Lee、Jong Chul Ye（Seoul National University / NAVER Labs）
- **链接**：https://arxiv.org/abs/2412.21117 | 项目页：https://prometheusgen.github.io/

![Prometheus teaser](https://km.sankuai.com/api/file/cdn/2756902383/240539590551?contentType=0&isNewContent=false)

**核心内容**：Prometheus 提出了一种全新的 Text-to-3D 生成框架，通过"视图条件多平面表示"（View-Conditioned Multiplane Representation）将 3D 几何感知直接嵌入潜在扩散模型，在秒级时间内从文本描述生成高质量三维场景。核心创新在于：（1）将三维场景编码为一组多平面特征图（Multiplane Feature Maps），每张平面对应特定深度层，与视图方向条件共同约束空间一致性；（2）将 2D 潜在扩散模型（Latent Diffusion Model）的生成能力直接迁移到三维域，无需 Score Distillation Sampling（SDS）的逐步优化，从而消除了 SDS 固有的模糊、饱和等伪影；（3）一次前向推理即可生成多视角一致的图像与对应深度图，支持直接导出新视角合成（Novel View Synthesis）结果。在多个 text-to-3D 基准上，Prometheus 以显著更短的生成时间（秒级 vs. 分钟级）达到与 DreamFusion、Magic3D、ProlificDreamer 等方法相当乃至更优的视觉质量，为实用化 Text-to-3D 生成提供了新范式。

**亮点**：

1. **秒级 Text-to-3D，彻底告别 SDS 逐步优化的伪影**：现有 SDS-based 方法（DreamFusion、Magic3D 等）需要对每个文本提示进行数十分钟的迭代优化，且生成结果容易出现过饱和、过平滑等特有缺陷。Prometheus 通过将 LDM 直接扩展为三维感知生成器，在一次前向推理中完成 Text-to-3D 生成，将单样本生成时间压缩到秒级，彻底规避了 SDS 的收敛不稳定和质量下限问题，是 Text-to-3D 生成效率的重要突破。
2. **视图条件多平面表示，原生保证多视角三维一致性**：传统 2D 扩散模型生成的多视角图像之间缺乏三维几何约束，常出现视角不一致的"幻觉"问题。Prometheus 的多平面表示将场景分层编码为深度-平面特征，扩散过程在此三维结构上进行，确保生成的每个视角都与同一底层三维表示对齐。视图方向作为条件信号显式注入，进一步增强了任意视角的生成一致性，为下游 Novel View Synthesis 和三维资产导出提供了可靠保障。
3. **兼容主流 LDM 架构，生成质量媲美甚至超越 ProlificDreamer**：Prometheus 的设计高度兼容 Stable Diffusion 等主流 2D LDM 架构，通过对视图条件注意力层的轻量改造即可接入，无需从头训练大型扩散模型。在 T3Bench 和用户研究中，Prometheus 在视觉质量和三维一致性两项指标上均优于 SJC、Latent-NeRF，并与 ProlificDreamer 相当，同时生成速度快出约两个数量级，展示了基于多平面表示的 LDM 在 Text-to-3D 领域的巨大潜力。

### 2026-06-05｜MVGD: Zero-Shot Novel View and Depth Synthesis with Multi-View Geometric Diffusion（多视图几何扩散零样本新视角与深度合成）

**方向**：视觉几何基础模型 / 新视角合成　**来源**：CVPR 2025　**机构**：Toyota Research Institute

- **作者**：Vitor Guizilini、Muhammad Zubair Irshad、Dian Chen、Greg Shakhnarovich、Rares Ambrus（Toyota Research Institute）
- **链接**：https://arxiv.org/abs/2501.18804 | 项目页：https://mvgd.github.io | CVF 页面：https://cvpr.thecvf.com/virtual/2025/poster/33838

![MVGD - Multi-View Geometric Diffusion Teaser](https://km.sankuai.com/api/file/cdn/2756902383/240535827123?contentType=0&isNewContent=false)

**核心内容**：本文提出 MVGD（Multi-View Geometric Diffusion），一种基于扩散模型的端到端架构，能够在零样本条件下直接生成任意新视角的 RGB 图像与深度图，无需任何中间三维表示（如 NeRF、3D 高斯或体素网格）。MVGD 的关键创新在于"射线图条件化"（Raymap Conditioning）机制：通过将每个像素的空间射线信息编码为条件输入，让扩散模型同时感知多视角的空间位置关系，从而在生成过程中隐式建模多视角几何一致性。此外，模型采用多任务生成策略，通过可学习的任务嵌入（Task Embeddings）引导扩散过程分别生成 RGB 图像与深度图，在单一模型中同时完成新视角合成和深度估计两项任务。系统在超过 6000 万个多视角样本上训练，并提出增量微调策略（逐步从小模型到大模型），展现出优异的扩展性。在多个新视角合成基准、多视图立体重建和视频深度估计任务上均达到最先进水平。

**亮点**：

1. **免中间三维表示的端到端多视角生成，射线图条件化赋予扩散模型几何感知能力**：传统新视角合成需要先重建显式三维结构（NeRF、3DGS 等），再从该结构渲染新视角，推理链条长且误差累积。MVGD 通过射线图条件化机制，直接将输入视角的像素级几何信息（每个像素对应的三维射线方向和相机参数）编码为扩散模型的条件输入，让模型在去噪过程中天然具备跨视角的空间对应感知，从而省去显式三维重建环节，实现端到端的像素级新视角生成，在速度与精度上均优于需要测试时优化的方法。
2. **RGB 与深度联合多任务扩散，可学习任务嵌入统一新视角合成与深度估计**：MVGD 在同一扩散网络中同时生成新视角 RGB 图像和对应深度图，通过可学习的任务嵌入向量引导扩散过程区分两种生成模态，无需为每个任务训练独立网络。这种多任务设计不仅提升了计算效率，还使两个任务之间形成互补：深度信息为 RGB 生成提供几何约束，RGB 特征为深度估计提供语义线索。在 ScanNet、RealEstate10K 等标准基准上，MVGD 同时超越了专门的新视角合成模型和深度估计模型，验证了多任务协同学习的优越性。
3. **6000 万样本训练与增量扩展策略，展现强大的数据扩展性**：MVGD 在来自多个公开数据集（包括室内、室外、合成等多种场景）的超过 6000 万多视角样本上训练，并提出增量微调策略——先在小模型上充分训练，再将其作为大模型的初始化点逐步扩展，大幅降低大模型训练的计算成本。实验表明模型性能随数据量和模型规模持续提升，显示出与大语言模型类似的扩展规律，为视觉几何基础模型的规模化训练提供了重要参考。

### 2026-06-08｜MAGiC-SLAM: Multi-Agent Gaussian Globally Consistent SLAM（多智能体高斯全局一致 SLAM）

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2025　**机构**：TU Wien × ETH Zürich × 苏黎世大学

- **作者**：Vladimir Yugay、Theo Gevers、Martin R. Oswald（TU Wien / ETH Zürich / University of Amsterdam）
- **链接**：[https://arxiv.org/abs/2411.16785](https://arxiv.org/abs/2411.16785) | 代码：[https://github.com/VladimirYugay/MAGiC-SLAM](https://github.com/VladimirYugay/MAGiC-SLAM) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Yugay_MAGiC-SLAM_Multi-Agent_Gaussian_Globally_Consistent__SLAM_CVPR_2025_paper.html)

![MAGiC-SLAM 多智能体高斯 SLAM 系统架构图](https://km.sankuai.com/api/file/cdn/2756902383/240726244925?contentType=0&isNewContent=false)

**核心内容**：MAGiC-SLAM 是来自 TU Wien、ETH Zürich 和阿姆斯特丹大学的 CVPR 2025 论文，提出了首个基于 3D Gaussian Splatting 的多智能体 SLAM 系统，能够同时处理多个 RGB-D 相机流，构建全局一致的高保真三维高斯地图并支持新视角合成。现有具备新视角合成能力的 SLAM 系统（如 MonoGS、Gaussian-SLAM 等）均局限于单智能体操作，在大规模场景中存在轨迹漂移和地图不一致问题。MAGiC-SLAM 的核心创新体现在三个方面：（1）刚性可变形 3D 高斯场景表示——将场景分割为多个子地图（submap），每个子地图由一组支持刚体变换的 3D 高斯基元构成，可高效地进行子地图对齐与合并；（2）基于 DINOv2 视觉基础模型的回环检测模块——利用 DINOv2 提取的语义特征进行跨智能体、跨时间的场景识别，在未见过的环境中展现出强泛化能力，触发回环后通过子地图间的高斯配准计算精确的相对位姿约束；（3）灵活的多智能体跟踪与地图融合机制——各智能体独立维护局部子地图，服务器端异步合并子地图并执行全局位姿图优化，系统可无缝扩展到任意数量的智能体。在 Replica 和 ScanNet 等合成与真实数据集上，MAGiC-SLAM 比当时最先进的多智能体 SLAM 方法 CP-SLAM 快 24 倍，GPU 占用降低 7 倍，同时实现更精确的轨迹估计（ATE RMSE 降低约 30%）和更高保真的新视角渲染（PSNR 提升约 2 dB）。

**亮点**：

1. **首个多智能体 3DGS SLAM 系统，24× 速度提升与 7× GPU 节省**：现有基于 3D Gaussian Splatting 的 SLAM 方法（MonoGS、Gaussian-SLAM、GS-SLAM 等）均为单智能体设计，无法利用多相机协同观测的优势；而现有多智能体 SLAM 方法（CP-SLAM 等）虽支持多智能体，但速度慢、GPU 占用高，且不支持高质量新视角合成。MAGiC-SLAM 通过刚性可变形子地图设计，将多智能体协同建图的计算复杂度从 O(N²) 降至近线性，在 Replica 数据集上比 CP-SLAM 快 24 倍、GPU 占用降低 7 倍，同时保持更高的轨迹精度和渲染质量，为多机器人协同建图提供了实用的 3DGS 基础设施。
2. **DINOv2 驱动的跨智能体回环检测，泛化到未见过的真实环境**：传统 SLAM 回环检测依赖手工特征（如 BoW、NetVLAD）或场景特定训练，在新环境中泛化能力有限。MAGiC-SLAM 利用 DINOv2 预训练的强大视觉语义特征构建场景描述符，无需针对特定场景微调即可在 Replica（合成）和 ScanNet（真实）数据集上实现高精度回环检测；检测到回环后，系统直接在 3D 高斯子地图之间进行配准，计算精确的相对位姿约束，并通过位姿图优化消除全局漂移，实现厘米级的轨迹精度，展示了视觉基础模型在 SLAM 回环检测中的强大潜力。
3. **可扩展的多智能体架构，支持任意数量智能体的异步协同建图**：MAGiC-SLAM 采用服务器-客户端架构，各智能体（客户端）独立运行局部跟踪与建图，异步向服务器提交子地图；服务器负责子地图合并、回环检测和全局优化，整个流程无需智能体间的实时同步，天然支持网络延迟和智能体数量动态变化。系统在 2 至 4 个智能体的实验中均展现出稳定的性能提升，随智能体数量增加，场景覆盖率和重建完整性显著提高，而单智能体的计算负担保持不变，为大规模室内测绘、仓储机器人和 AR 协同应用提供了可扩展的三维重建解决方案。

### 2026-06-09｜Turbo3D: Ultra-fast Text-to-3D Generation（超快速文本到三维生成）

**方向**：三维生成（3D Generation）/ Text-to-3D　**来源**：CVPR 2025　**机构**：CMU × Adobe Research × MIT

- **作者**：Hanzhe Hu、Tianwei Yin、Fujun Luan、Yiwei Hu、Hao Tan、Zexiang Xu、Sai Bi、Shubham Tulsiani、Kai Zhang（CMU / Adobe Research / MIT）
- **链接**：[https://arxiv.org/abs/2412.04470](https://arxiv.org/abs/2412.04470) | 项目页：[https://turbo-3d.github.io/](https://turbo-3d.github.io/) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Hu_Turbo3D_Ultra-fast_Text-to-3D_Generation_CVPR_2025_paper.html)

![Turbo3D 论文 teaser 图：Latent 4-step 4-view Diffusion 与 Latent GS-LRM 流程示意](https://km.sankuai.com/api/file/cdn/2756902383/240965369958?contentType=0&isNewContent=false)

**核心内容**：Turbo3D 是来自 CMU、Adobe Research 和 MIT 的 CVPR 2025 论文，提出了一套超快速的 Text-to-3D 生成系统，能够在单张 A100 GPU 上于 **0.35 秒内**从文本提示生成高质量的 3D Gaussian Splatting 资产。系统由两个核心组件构成：（1）**Latent 4-step 4-view Diffusion**——一个在潜空间中运行的 4 步、4 视角多视图扩散生成器，通过创新的**双教师蒸馏（Dual-Teacher Distillation）**方法训练：多视图教师（MV Teacher）通过联合计算所有视角的 DMD 损失教授学生模型多视角一致性，单视图教师（SV Teacher）在大规模高质量真实图像上训练，通过逐视角 DMD 损失将生成质量拉向自然图像分布，从而同时保证多视角一致性和照片真实感；（2）**Latent GS-LRM**——一个在潜空间中直接运行的单步前馈高斯重建器，省去了传统方法中耗时的 VAE 解码步骤，将重建时间压缩至 0.03 秒。相比 DreamFusion、Magic3D、ProlificDreamer 等基于 SDS 优化的方法（需数分钟至数小时），以及 MVDiffusion、One-2-3-45 等前馈方法，Turbo3D 在保持竞争性生成质量的同时，速度提升至少一个数量级。

**亮点**：

1. **双教师蒸馏（Dual-Teacher Distillation）彻底解决多视图扩散蒸馏的模态坍缩问题**：现有多视图扩散模型蒸馏方法（如 DMD）仅使用多视图教师，由于多视图训练数据以合成渲染图为主，蒸馏后的学生模型容易出现照片真实感退化（模态坍缩）。Turbo3D 引入额外的单视图教师——一个在大规模高质量真实图像上训练的 2D 扩散模型，通过逐视角 DMD 损失将每个视角的生成质量拉向自然图像分布，与多视图教师的一致性约束形成互补。双教师协同训练使 4 步生成器在多视角一致性和照片真实感两个维度上均达到与完整步数多视图扩散模型相当的质量，是 Text-to-3D 蒸馏加速领域的重要突破。
2. **Latent GS-LRM 将重建时间压缩至 0.03 秒，全流程 0.35 秒完成 Text-to-3D**：传统前馈 3D 重建方法（如 LRM、GS-LRM）在像素空间中运行，需要先将多视图潜变量解码为 RGB 图像，再输入重建网络，VAE 解码本身就占据大量推理时间。Turbo3D 提出 Latent GS-LRM，直接在潜空间中接收多视图扩散生成器的输出（无需 VAE 解码），通过 Transformer 架构直接预测 3D 高斯基元的属性，将重建时间从数秒压缩至 0.03 秒。结合 4 步多视图扩散生成器（0.32 秒），整个 Text-to-3D 流程仅需 0.35 秒，比 SDS-based 方法快 3-4 个数量级，比现有前馈方法快至少一个数量级。
3. **全潜空间流水线设计，为实时三维内容生成奠定基础**：Turbo3D 的两个核心组件（多视图扩散生成器和 GS-LRM 重建器）均在潜空间中运行，形成端到端的全潜空间流水线，避免了中间像素空间转换带来的信息损失和计算开销。这一设计不仅大幅提升了推理速度，还使两个组件可以联合优化，潜空间中的几何信息可以更直接地传递给重建器。在 GSO（Google Scanned Objects）等标准 3D 生成基准上，Turbo3D 在 CLIP 相似度、FID 等指标上与 MVDiffusion+GS-LRM 等方法相当，同时速度提升超过 10 倍，为游戏、AR/VR 等需要实时三维内容生成的应用场景提供了全新的技术路径。

#### 2026-06-10｜Chorus: Multi-Teacher Pretraining for Holistic 3D Gaussian Scene Encoding（多教师预训练的整体性三维高斯场景编码）

**方向**：3D Gaussian Splatting（场景理解与语义编码）　**来源**：CVPR 2026 Oral　**机构**：苏黎世联邦理工学院（ETH Zürich）× 阿姆斯特丹大学 × 特伦托大学

- **作者**：Yue Li、Qi Ma、Runyi Yang、Mengjiao Ma、Bin Ren、Nikola Popovic、Nicu Sebe、Theo Gevers、Luc Van Gool、Danda Pani Paudel、Martin R. Oswald（ETH Zürich / University of Amsterdam / University of Trento）
- **链接**：[https://arxiv.org/abs/2512.17817](https://arxiv.org/abs/2512.17817) | 项目页：[https://gaussianworld.github.io/Chorus/](https://gaussianworld.github.io/Chorus/) | 代码：[https://github.com/GaussianWorld/Chorus](https://github.com/GaussianWorld/Chorus) | CVPR 页面：[CVPR 2026 Oral](https://cvpr.thecvf.com/virtual/2026/oral/40395)

![Chorus 多教师预训练 3DGS 场景编码器框架图](https://km.sankuai.com/api/file/cdn/2756902383/241169603852?contentType=0&isNewContent=false)

**核心内容**：Chorus 是来自 ETH Zürich、阿姆斯特丹大学和特伦托大学的 CVPR 2026 Oral 论文，提出了首个面向 3D Gaussian Splatting 的多教师预训练框架，旨在学习一个通用的前馈式 3DGS 场景编码器。现有 3DGS 方法在新视角合成方面表现出色，但如何从高斯基元中直接提取丰富的通用语义特征仍是未被充分探索的问题。Chorus 通过引入多个互补的 2D 基础模型作为教师（包括语言对齐的 SigLIP2、通用视觉特征的 DINOv3 和目标感知的 PE-Spatial），利用共享的 3D 编码器和各教师专属的轻量投影头，将三类互补信号蒸馏到统一的共享嵌入空间中，使该空间同时捕获从高层语义到细粒度结构的多维信息。Chorus 在多项下游任务上进行了全面评估，包括开放词汇语义分割、实例分割、线性探测与解码器探测、数据高效监督以及基于 LLM 的三维场景问答（3D Scene Q&A）。此外，Chorus 还提出了"渲染-蒸馏自适应"（render-and-distill adaptation）机制，支持对域外数据的高效微调。值得注意的是，仅使用高斯中心、颜色和估计法线训练的点云变体，在仅使用 1/39.9 训练场景的情况下，仍能超越专门的点云基线方法，展示了 Chorus 框架的强大数据效率。

**亮点**：

1. **首个多教师 3DGS 场景编码器，统一语义、实例与空间感知于单一嵌入空间**：现有 3DGS 场景理解方法通常针对单一任务（如语义分割或实例分割）设计，需要为不同任务分别训练模型，缺乏通用性。Chorus 通过同时蒸馏三类互补的 2D 基础模型信号——SigLIP2 提供语言对齐的语义特征、DINOv3 提供通用视觉特征、PE-Spatial 提供目标感知的空间特征——在单一共享嵌入空间中同时编码高层语义、细粒度结构和目标边界信息。这一设计使 Chorus 编码器无需任务特定预训练，即可直接迁移到开放词汇语义分割、实例分割和三维场景问答等多项任务，是 3DGS 场景理解走向基础模型范式的重要一步。
2. **渲染-蒸馏自适应机制，以极高数据效率实现域外泛化**：Chorus 提出的 render-and-distill adaptation 机制允许在新域数据上高效微调预训练编码器：对于新场景，先通过 3DGS 优化得到高斯表示，再从渲染图像中提取 2D 教师特征，以此为监督信号对编码器进行轻量微调，无需大量标注数据。实验表明，仅使用高斯中心、颜色和估计法线（不含完整高斯属性）训练的点云变体，在仅使用 1/39.9 训练场景的情况下仍能超越专门的点云基线，充分验证了 Chorus 框架的数据高效性和跨表示泛化能力，为 3DGS 在数据稀缺场景下的应用提供了重要支撑。
3. **CVPR 2026 Oral 认可，开创 3DGS 与大语言模型结合的三维场景问答新范式**：Chorus 被 CVPR 2026 评为 Oral 论文（接收率约 3%），代表了 3DGS 场景理解领域的最新进展。该工作首次展示了将 3DGS 编码器与 LLM 结合进行三维场景问答（3D Scene Q&A）的能力——通过将 Chorus 编码的场景特征作为 LLM 的视觉输入，模型能够回答关于三维场景内容、空间关系和目标属性的自然语言问题，无需额外的三维标注数据。这一能力对具身智能（Embodied AI）、机器人场景理解和 AR/VR 交互等应用具有重要意义，也为 3DGS 从纯渲染工具向通用三维感知基础设施的演进提供了关键技术路径。

### 2026-06-11｜LIRM: Large Inverse Rendering Model for Progressive Reconstruction of Shape, Materials and View-Dependent Radiance Fields（大规模逆向渲染模型：渐进式重建形状、材质与视角相关辐射场）

**方向**：NeRF / 逆向渲染（Inverse Rendering）　**来源**：CVPR 2025　**机构**：Meta Reality Labs × University of Maryland × UC Merced

- **作者**：Zhengqin Li、Dilin Wang、Ka Chen、Zhaoyang Lv、Thu Nguyen-Phuoc、Milim Lee、Jia-Bin Huang、Lei Xiao、Cheng Zhang、Yufeng Zhu、Carl S. Marshall、Yufeng Ren、Richard Newcombe、Zhao Dong（Meta Reality Labs / University of Maryland / UC Merced）
- **链接**：[https://arxiv.org/abs/2504.20026](https://arxiv.org/abs/2504.20026) | 项目页：[https://lzqsd.github.io/LIRM.github.io/](https://lzqsd.github.io/LIRM.github.io/) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Li_LIRM_Large_Inverse_Rendering_Model_for_Progressive_Reconstruction_of_Shape_CVPR_2025_paper.html)

![LIRM 论文 teaser 图：前馈 Transformer 逆向渲染框架示意](https://km.sankuai.com/api/file/cdn/2756902383/241371430791?contentType=0&isNewContent=false)

**核心内容**：LIRM（Large Inverse Rendering Model）是来自 Meta Reality Labs 等机构的 CVPR 2025 论文，提出了首个前馈式 Transformer 逆向渲染模型，能够在不到 1 秒的时间内从少量输入视图（4–8 张）联合重建高质量三维形状、材质参数和视角相关辐射场。现有 Large Reconstruction Models（LRMs）虽在稀疏视图重建上取得显著进展，但普遍存在三个关键缺陷：无法准确重建未观测区域、无法恢复光泽（glossy）外观、无法生成可被标准图形引擎消费的重光照三维内容。LIRM 通过三项核心技术突破解决上述问题：（1）**渐进式更新模型**——允许逐步增加输入视图数量，持续优化重建结果，充分利用多视角信息；（2）**Hexa-Plane 神经 SDF 表示**——将场景几何编码为六平面特征场，在保持计算效率的同时精细恢复纹理细节、几何结构和材质参数；（3）**神经方向嵌入机制**——通过新颖的方向编码策略显式建模视角相关效应（如镜面反射），使辐射场能够准确表达光泽材质。LIRM 在大规模形状与材质数据集上采用由粗到精的训练策略进行训练，在几何精度与重光照准确性上均优于基于优化的稠密视图逆向渲染方法，而推理时间仅为后者的极小部分。

**亮点**：

1. **首个前馈式大规模逆向渲染模型，1 秒内完成几何+材质+辐射场联合重建**：传统逆向渲染方法（如 NeILF、NeRO、PBR-NeRF 等）需要对每个场景进行数小时至数天的逐场景优化，无法适应实时应用需求。LIRM 首次将逆向渲染任务转化为前馈 Transformer 推理问题，从 4–8 张输入图像直接预测 SDF 几何、BRDF 材质（基色、粗糙度、金属度）和视角相关辐射场，整个推理过程在不到 1 秒内完成，速度比优化类方法快数个数量级，为逆向渲染从学术研究走向工业应用（如 AR/VR 内容创作、数字孪生）提供了关键基础设施
2. **Hexa-Plane 神经 SDF 与神经方向嵌入，精准表达光泽材质与精细几何**：LIRM 提出 Hexa-Plane 神经 SDF 表示，将三维场景分解为六个正交平面的特征场，在保持 O(N²) 计算复杂度的同时实现高质量几何与材质重建；配合神经方向嵌入机制，模型能够显式编码视角方向信息，准确恢复镜面高光、各向异性反射等复杂光学现象。实验表明，LIRM 在几何精度（Chamfer Distance）和重光照准确性（PSNR/SSIM）上均优于需要稠密视图的优化基线，打破了"前馈模型精度不如优化方法"的传统认知
3. **渐进式多视图更新与标准图形引擎兼容，打通三维重建到实时渲染的完整链路**：LIRM 的渐进式更新机制允许用户从少量视图开始重建，随新视图加入持续优化结果，无需从头重新计算，极大提升了交互式重建的灵活性。更重要的是，LIRM 输出的材质参数（Disney BRDF）和几何（SDF/网格）可直接导入标准图形引擎（如 Unreal Engine、Unity）进行实时重光照和渲染，填补了"神经渲染好看但无法落地到游戏/影视管线"的长期空白，对数字内容创作产业具有直接实用价值

### 2026-06-12｜MV-DUSt3R+: Single-Stage Scene Reconstruction from Sparse Views In 2 Seconds（单阶段稀疏视图场景重建：2秒完成）

**方向**：多视图立体重建（MVS）　**来源**：CVPR 2025 Oral　**机构**：Meta Reality Labs × UIUC

- **作者**：Zhenggang Tang、Yuchen Fan、Dilin Wang、Hongyu Xu、Rakesh Ranjan、Alexander Schwing、Zhicheng Yan（Meta Reality Labs / University of Illinois Urbana-Champaign）
- **链接**：[https://arxiv.org/abs/2412.06974](https://arxiv.org/abs/2412.06974) | 项目页：[https://mv-dust3rp.github.io/](https://mv-dust3rp.github.io/) | GitHub：[facebookresearch/mvdust3r](https://github.com/facebookresearch/mvdust3r) | CVF 页面：[CVPR 2025 Oral](https://openaccess.thecvf.com/content/CVPR2025/html/Tang_MV-DUSt3R_Single-Stage_Scene_Reconstruction_from_Sparse_Views_In_2_Seconds_CVPR_2025_paper.html)

![MV-DUSt3R+ Teaser - 单阶段多视图三维重建](https://km.sankuai.com/api/file/cdn/2756902383/241568722563?contentType=0&isNewContent=false)

**核心内容**：MV-DUSt3R+ 是来自 Meta Reality Labs 与 UIUC 的 CVPR 2025 Oral 论文，提出了首个单阶段前馈多视图三维场景重建网络，可在无需相机内参或位姿的条件下，仅用约 2 秒从多张稀疏 RGB 视图重建完整三维场景。现有方法如 DUSt3R 和 MASt3R 虽已实现无需标定的双视图重建，但它们仅处理两个视图，需要通过全局优化逐步融合多视图信息，导致推理缓慢且误差逐级累积。MV-DUSt3R+ 的核心创新是设计了多视图解码器块（Multi-View Decoder Blocks），在 Transformer 解码器层中让任意数量的视图之间直接交换信息，同时以一个参考视图为中心进行跨视图注意力计算，从而在单次前向传播中联合预测所有输入视图的三维点图（pointmaps）。为增强对参考视图选择的鲁棒性，MV-DUSt3R+ 进一步提出跨参考视图块（Cross-Reference-View Blocks），将不同参考视图选择下的特征进行融合，消除了重建结果对参考视图选择的敏感性。此外，模型还通过联合训练 Gaussian Splatting 头，扩展支持新视角合成任务。MV-DUSt3R+ 相比 DUSt3R 推理速度提升 48–78 倍，Chamfer Distance 降低 1.6–3.2 倍，显著超越了此前的多视图重建方法。

**亮点**：

1. **单阶段多视图前馈重建，彻底消除全局优化与误差累积**：DUSt3R/MASt3R 采用双视图逐步融合+全局优化的策略处理多视图，推理耗时长（数十秒至分钟级）且每一步的重建误差会随视图数量增加而累积。MV-DUSt3R+ 首次提出多视图解码器块，在 Transformer 解码器中直接实现任意数量视图间的信息交换，单次前向传播即可输出所有视图的点图，无需任何后处理全局优化。这一设计将多视图重建从"串行融合"范式推进到"并行联合推理"范式，推理速度提升 48–78 倍，同时重建精度因消除了误差累积反而大幅提高，在 ScanNet7、DTU 等基准上 Chamfer Distance 降低 1.6–3.2 倍
2. **跨参考视图注意力融合，消除重建对参考视图选择的敏感性**：DUSt3R 的双视图重建以一个参考视图为基准，重建结果严重依赖参考视图的选择质量。MV-DUSt3R+ 提出跨参考视图块（Cross-Reference-View Blocks），对多个不同参考视图选择下生成的特征进行注意力融合，使模型不再依赖单一参考视图，任何视图组合都能产生稳定一致的重建结果。这一设计对于实际应用中随机拍摄顺序的场景重建至关重要
3. **联合 Gaussian Splatting 训练，打通三维重建到新视角合成的完整链路**：MV-DUSt3R+ 不仅输出三维点图（几何重建），还通过联合训练 Gaussian Splatting 头，从点图直接预测 3D 高斯属性（位置、颜色、不透明度、协方差），实现高质量新视角合成。这使得模型在单一前向传播中同时完成几何重建和新视角合成两项任务，无需先重建再优化的两步流程，为 AR/VR 中的实时三维重建和渲染提供了端到端的高效解决方案

### 2026-06-15｜OmniVGGT: Omni-Modality Driven Visual Geometry Grounded Transformer（全模态驱动视觉几何基础模型）

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2026 Highlight　**机构**：港科大（HKUST）× 南洋理工（NTU）× 中山大学（SYSU）

- **作者**：Haosong Peng、Hao Li、Yalun Dai、Yushi Lan、Yihang Luo、Tianyu Qi、Zhengshen Zhang、Yufeng Zhan、Junfei Zhang、Wenchao Xu、Ziwei Liu（HKUST / NTU / SYSU / BIT）
- **链接**：[https://arxiv.org/abs/2511.10560](https://arxiv.org/abs/2511.10560) | 项目页：[GitHub](https://github.com/Livioni/OmniVGGT-official) | CVF 页面：[CVPR 2026 Highlight](https://openaccess.thecvf.com/content/CVPR2026/html/Peng_OmniVGGT_Omni-Modality_Driven_Visual_Geometry_Grounded_Transformer_CVPR_2026_paper.html)

![OmniVGGT 方法概览图](https://km.sankuai.com/api/file/cdn/2756902383/241836321755?contentType=0&isNewContent=false)

**核心内容**：OmniVGGT 是来自港科大（HKUST）、南洋理工（NTU）和中山大学（SYSU）的 CVPR 2026 Highlight 论文，提出了全模态驱动的视觉几何基础模型，在 VGGT（CVPR 2025 最佳论文）的基础上突破了仅支持 RGB 输入的限制，使模型能够灵活利用任意数量和类型的辅助几何模态（深度图、相机内参、相机位姿）来显著提升三维几何推理质量。现有通用三维基础模型（如 VGGT、DUSt3R）普遍假设仅有 RGB 输入，忽略了实际场景中往往可获取的几何先验信息。OmniVGGT 的核心创新包括：（1）**GeoAdapter**——通过零初始化卷积将深度图和相机参数渐进注入空间基础模型，在不破坏预训练表示空间的前提下融入几何先验，推理速度与原始 VGGT 相当；（2）**随机多模态融合训练策略**——训练时对每个样本随机采样不同模态子集，使模型在推理时能够接受任意数量和组合的辅助输入，而非依赖完整的辅助信息，同时避免模型过度依赖辅助线索而退化为浅层捷径学习。在单目/多视图深度估计、多视图立体重建和相机位姿估计等广泛基准测试中，OmniVGGT 在使用辅助输入时超越所有先前方法，仅使用 RGB 输入时也达到最先进水平。此外，OmniVGGT 被集成到视觉-语言-动作（VLA）模型中，增强后的 VLA 模型不仅在主流机器人操作基准上超越基于点云的基线方法，还能有效利用可获取的辅助输入实现一致的性能提升。

**亮点**：

1. **GeoAdapter 零初始化渐进注入，无损融合几何先验**：现有视觉几何基础模型（VGGT 等）仅接受 RGB 输入，无法利用实际场景中经常可获取的深度图或相机参数等几何先验。OmniVGGT 提出的 GeoAdapter 采用零初始化卷积策略，在训练初期几何信息通道输出接近零，随着训练推进逐渐增大贡献，确保几何先验的注入不会破坏预训练模型的表示空间。这一设计使模型在添加多种辅助输入后推理速度仍与原始 VGGT 相当，额外计算开销可忽略，为现有基础模型的高效增强提供了通用范式
2. **随机多模态融合训练，灵活应对任意辅助输入组合**：实际应用中，辅助几何信息的可用性因场景而异——某些场景有深度图但无位姿，某些有内参但无深度。OmniVGGT 创新性地提出随机多模态融合训练策略：每个训练样本随机采样不同模态子集作为输入，使模型学会在任意辅助输入组合下都能稳健工作，而非仅在所有辅助信息完整时才表现良好。这种训练策略还自然防止模型过度依赖辅助线索而忽略 RGB 中的几何信息，确保仅 RGB 输入时仍能保持最先进性能
3. **VLA 集成验证实际应用价值，机器人操作任务一致性提升**：OmniVGGT 不仅是三维几何推理工具，更通过集成到视觉-语言-动作（VLA）模型中展示了其实际应用潜力。增强后的 VLA 模型在主流机器人操作基准上超越基于点云的基线方法，并且能有效利用可获取的辅助输入（如腕部相机深度）实现一致性增益。这验证了全模态几何基础模型从学术基准到具身智能落地的完整链路，为机器人在复杂三维环境中的精准操作提供了新的技术路径

### 2026-06-16｜SEGS-SLAM: Structure-enhanced 3D Gaussian Splatting SLAM with Appearance Embedding（结构增强的三维高斯泼溅 SLAM）

**方向**：SLAM / 实时三维重建　**来源**：ICCV 2025　**机构**：南开大学（Nankai University）

- **作者**：Tianci Wen、Zhiang Liu、Yongchun Fang（南开大学机器人研究所）
- **链接**：[https://arxiv.org/abs/2501.05242](https://arxiv.org/abs/2501.05242) | 项目页：[segs-slam.github.io](https://segs-slam.github.io/)

![SEGS-SLAM 方法概览图](https://km.sankuai.com/api/file/cdn/2756902383/242075491322?contentType=0&isNewContent=false)

**核心内容**：SEGS-SLAM 是来自南开大学机器人研究所的 ICCV 2025 论文，提出了一种结构增强的三维高斯泼溅 SLAM 系统，旨在解决现有 3DGS-SLAM 方法在建图质量上的两大核心痛点：（1）大多数方法无法充分捕捉场景的潜在几何结构，导致高斯基元初始化不规则、结构不一致；（2）现有方法难以处理相机运动引起的外观突变，造成渲染质量不连贯。SEGS-SLAM 的核心创新包括：**结构增强照片级真实感建图（SEPM）框架**——首次利用高度结构化的点云（如 LiDAR 或深度传感器生成的稠密点云）来初始化结构化 3D 高斯基元，使高斯基元的空间分布与场景几何结构高度对齐，从根本上提升建图的结构一致性和渲染质量；**运动外观嵌入（AfME）**——将外观变化编码到相机位姿空间，使 3D 高斯能够更好地建模不同相机位姿下的图像外观变化，有效消除因相机运动导致的渲染不一致问题。在单目、双目和 RGB-D 多种传感器配置下，SEGS-SLAM 在 TUM RGB-D、Replica、EuRoC 和 ScanNet 等主流基准上均显著超越现有 SOTA 方法，例如在单目 TUM RGB-D 数据集上 PSNR 相比 MonoGS 提升 19.86%。

**亮点**：

1. **结构化点云初始化高斯基元，从根本上解决结构不一致问题**：现有 3DGS-SLAM 方法通常从随机或稀疏点云初始化高斯基元，导致高斯分布与场景几何结构脱节，建图质量受限。SEGS-SLAM 提出的 SEPM 框架首次将高度结构化的稠密点云引入高斯初始化流程，使每个高斯基元的位置、方向和尺度都与真实场景几何高度对齐。这一设计不仅显著提升了渲染质量（PSNR 大幅提升），还增强了建图的几何一致性，为后续的相机跟踪和回环检测提供了更可靠的地图表示。
2. **运动外观嵌入（AfME）消除相机运动引起的渲染不一致**：在真实 SLAM 场景中，相机的快速运动会导致同一场景在不同帧中呈现出显著不同的外观（如运动模糊、曝光变化、光照变化），这是 3DGS-SLAM 渲染质量下降的重要原因。SEGS-SLAM 创新性地提出将外观变化编码到相机位姿空间的 AfME 机制，使 3D 高斯能够根据当前相机位姿动态调整外观属性，从而在不同运动状态下都能保持高质量渲染。这一机制在 EuRoC 等高动态场景数据集上效果尤为突出。
3. **多传感器配置全面验证，单目/双目/RGB-D 均达 SOTA**：SEGS-SLAM 在四个主流 SLAM 基准（TUM RGB-D、Replica、EuRoC、ScanNet）上进行了全面评估，覆盖单目、双目和 RGB-D 三种传感器配置，在所有设置下均超越现有最先进方法。这种跨传感器的泛化能力表明 SEGS-SLAM 的结构增强策略具有普适性，不依赖特定传感器类型，为实际机器人和 AR/VR 应用中的高质量实时建图提供了可靠的技术方案。

### 2026-06-17｜WorldGen: From Text to Traversable and Interactive 3D Worlds（从文本到可漫游交互式三维世界）

**方向**：三维生成（3D Generation）/ Text-to-3D Scene　**来源**：CVPR 2026　**机构**：Meta Reality Labs × University of Oxford

- **作者**：Dilin Wang、Hyunyoung Jung、Tom Monnier、Kihyuk Sohn、Chuhang Zou、Xiaoyu Xiang、Yu-Ying Yeh、Di Liu、Zixuan Huang、Thu Nguyen-Phuoc、Yuchen Fan、Sergiu Oprea、Ziyan Wang、Roman Shapovalov、Nikolaos Sarafianos、Thibault Groueix、Antoine Toisoul、Prithviraj Dhar、Xiao Chu、Minghao Chen、Geon Yeong Park、Mahima Gupta、Yassir Azziz、Rakesh Ranjan、Andrea Vedaldi（Meta Reality Labs / University of Oxford）
- **链接**：[https://arxiv.org/abs/2511.16825](https://arxiv.org/abs/2511.16825) | 项目页：[worldgen.github.io](https://worldgen.github.io/) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html)

![WorldGen 生成的三维场景快照](https://km.sankuai.com/api/file/cdn/2756902383/242278044719?contentType=0&isNewContent=false)

**核心内容**：WorldGen 是来自 Meta Reality Labs 和 University of Oxford 的 CVPR 2026 论文，提出了首个从单条文本提示生成完整、大型、可漫游交互式三维场景的端到端框架。现有三维场景生成方法在场景多样性、完整性与几何合理性之间存在取舍，且大多仅能生成单个物体或无法保证场景可正常漫游。WorldGen 通过四阶段流水线系统解决上述问题：（1）**场景规划**——借助 LLM 驱动的程序化生成器搭建场景基础空间结构与可漫游区域（导航网格），再通过深度图约束的图像生成器定义场景主题、风格与细节内容；（2）**场景重建**——基于 VecSet 三维隐空间扩散模型，将导航网格作为结构约束通过交叉注意力机制注入，即使在参考图像遮挡区域也能保证场景结构连贯、可正常漫游，导航网格对齐精度（倒角距离）相比基线降低 40%–50%；（3）**场景拆解**——对加速优化的 AutoPartGen 进行场景级微调，按部件连通度优先提取核心支点部件，将整体网格拆分为具备语义属性的独立物体，推理速度从十分钟缩短至一分钟；（4）**场景增强**——利用 LLM-VLM 保持全局风格一致性，对每个独立物体分别生成高分辨率图像、优化几何形态并生成最终纹理。最终输出的大型场景被拆解为可独立编辑的高质量三维网格模型，可直接部署至主流游戏引擎，支持碰撞检测与角色漫游。

**亮点**：

1. **导航网格约束的整体重建，首次保障三维生成场景的可漫游功能**：现有三维场景生成方法普遍忽视场景的功能性——生成的场景可能视觉上合理但角色无法正常行走或存在穿模问题。WorldGen 创新性地将程序化生成器输出的导航网格作为结构约束，通过编码器（稠密+稀疏点集交叉注意力）注入三维隐空间扩散模型，使生成的场景网格严格贴合可通行区域。实验表明，该约束使导航网格对齐精度提升 40%–50%，且支持通过编辑导航网格实现三维空间层面的场景布局修改，即使导航网格与参考图像存在偏差，场景结构与视觉风格依旧保持统一
2. **组合式优化框架：整体重建→拆解→逐物体增强，兼顾全局一致性与局部细节**：传统方法要么整体重建（分辨率不足、不可编辑），要么逐物体重建（缺乏上下文、物体间无法合理衔接）。WorldGen 提出先整体后拆解的组合策略：整体三维扩散重建确保物体间的空间关系和遮挡合理性；加速优化的 AutoPartGen 按连通度优先级将整体网格拆解为独立物体；最终对每个物体用 LLM-VLM 引导的高分辨率图像和网格优化器做几何与纹理增强。这一设计既保留了场景全局一致性，又使每个物体达到工程落地标准
3. **全流程模块化设计，输出直接兼容游戏引擎**：WorldGen 的四阶段流水线完全模块化，支持对布局、规模和风格的细粒度控制。最终输出的每个物体均为带完整纹理的三维网格模型，原生支持碰撞检测与角色漫游交互，可直接导入 Unreal Engine、Unity 等主流游戏引擎进行实时渲染和编辑。这是三维生成从学术演示走向游戏、仿真等实际应用的关键一步，将 Text-to-3D 的能力从单体物体生成推进到完整功能化世界构建

### 2026-06-18｜Volumetrically Consistent 3D Gaussian Rasterization（体积一致性三维高斯光栅化）

**方向**：3D Gaussian Splatting（渲染物理精度）　**来源**：CVPR 2025 Highlight　**机构**：University of California, San Diego（加州大学圣地亚哥分校）

- **作者**：Chinmay Talegaonkar、Yash Belhe、Ravi Ramamoorthi、Nicholas Antipa（加州大学圣地亚哥分校）
- **链接**：[https://arxiv.org/abs/2412.03378](https://arxiv.org/abs/2412.03378) | 项目页：[chinmay0301.github.io/vol3dgs](https://chinmay0301.github.io/vol3dgs/) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Talegaonkar_Volumetrically_Consistent_3D_Gaussian_Rasterization_CVPR_2025_paper.html)

![Vol3DGS 体积一致性 3D 高斯光栅化论文主图](https://km.sankuai.com/api/file/cdn/2756902383/242491281039?contentType=0&isNewContent=false)

**核心内容**：Vol3DGS 是来自加州大学圣地亚哥分校的 CVPR 2025 Highlight 论文，从根本上重新审视了 3D Gaussian Splatting（3DGS）渲染模型的物理准确性问题。原始 3DGS 采用基于 EWA（Elliptical Weighted Average）的 splatting 渲染方式，对体积渲染方程做了两个关键近似：（1）将指数透射率线性化；（2）假设高斯基元之间不存在自遮挡。这两个近似虽然加速了渲染，但导致 alpha 值计算不准确，使得不透明表面的表示精度下降。Vol3DGS 证明了这些近似在光栅化框架内是完全不必要的——通过对 3D 高斯进行直接体积积分，可以解析计算透射率，从而推导出比 3DGS 更物理精确的 alpha 值，且可直接嵌入 3DGS 的渲染框架中使用。该方法在保持光栅化速度优势的同时，更接近体积渲染方程（类似光线追踪的物理精度）。实验表明，Vol3DGS 能以更少的高斯基元更精确地表示不透明表面，在 SSIM 和 LPIPS 指标上超越原始 3DGS。此外，体积一致性还使该方法天然适用于 CT 断层扫描重建（tomography），以更少的点匹配了当前最先进的 3DGS 断层扫描方法。

**亮点**：

1. **从数学根源修正 3DGS 渲染方程，消除两大物理近似**：原始 3DGS 的 splatting 渲染对指数透射率做线性化近似并忽略高斯间自遮挡，这两个近似在高斯基元密集重叠时会导致明显的渲染误差（如表面过度透明、边缘模糊）。Vol3DGS 通过解析积分直接计算每个高斯基元的体积透射率，推导出精确的 alpha 值，从根本上消除了这两个近似。这一修正不改变 3DGS 的整体框架，仅替换 alpha 计算模块，即可无缝集成到现有 3DGS 流水线中，为后续基于 3DGS 的方法提供了更可靠的物理基础。
2. **更少高斯基元实现更高渲染质量，SSIM 和 LPIPS 双指标超越 3DGS**：由于 alpha 值计算更精确，Vol3DGS 能够用更少的高斯基元精确表示不透明表面，避免了原始 3DGS 为补偿渲染误差而过度密集化高斯基元的问题。在标准新视角合成基准（Tanks and Temples、Deep Blending 等）上，Vol3DGS 在 SSIM 和 LPIPS 两个感知质量指标上均超越原始 3DGS，同时模型更紧凑。这表明物理精确的渲染方程不仅提升了视觉质量，还带来了更高效的场景表示。
3. **体积一致性天然支持 CT 断层扫描重建，跨领域应用潜力显著**：Vol3DGS 的体积一致性渲染使其不仅适用于视觉新视角合成，还能直接应用于医学 CT 断层扫描重建（tomography）——这是原始 3DGS 无法直接支持的任务。实验表明，Vol3DGS 以更少的高斯基元匹配了当前最先进的 3DGS 断层扫描方法（R2-Gaussian），无需任何针对断层扫描的特殊设计。这一跨领域能力表明，物理精确的体积渲染方程是连接计算机视觉与医学影像的重要桥梁，Vol3DGS 为 3DGS 在科学计算领域的应用开辟了新方向。

### 2026-06-19｜SVG-IR: Spatially-Varying Gaussian Splatting for Inverse Rendering（空间变化高斯泼溅逆向渲染）

**方向**：NeRF / 逆向渲染（3DGS 逆向渲染与重光照）　**来源**：CVPR 2025　**机构**：南京大学（Nanjing University）

- **作者**：Hanxiao Sun、YuPeng Gao、Jin Xie、Jian Yang、Beibei Wang（南京大学）
- **链接**：[https://arxiv.org/abs/2504.06815](https://arxiv.org/abs/2504.06815) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Sun_SVG-IR_Spatially-Varying_Gaussian_Splatting_for_Inverse_Rendering_CVPR_2025_paper.html)

![SVG-IR 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/242656380510?contentType=0&isNewContent=false)

**核心内容**：SVG-IR 是来自南京大学的 CVPR 2025 论文，针对现有 3D Gaussian Splatting（3DGS）逆向渲染方法的核心缺陷提出了系统性改进。现有 3DGS 逆向渲染方法将每个高斯基元的材质参数（BRDF）和法线视为常量，导致在重光照任务中出现明显伪影和不自然的间接光照效果。SVG-IR 提出了"空间变化高斯"（Spatially-Varying Gaussian，SVG）这一新型表示，允许每个高斯基元拥有空间变化的材质参数和法线，类似于传统图形管线中的顶点/片元着色机制（vertex/fragment shading）。在此基础上，SVG-IR 设计了配套的 SVG splatting 渲染方案，并集成了基于物理的间接光照模型，使重光照结果更加真实。实验表明，SVG-IR 在重光照任务上的 PSNR 比最先进的 NeRF 方法高出 2.5 dB，比现有高斯方法高出 3.5 dB，同时保持实时渲染速度。

**亮点**：

1. **空间变化高斯（SVG）表示突破常量材质限制**：传统 3DGS 逆向渲染将每个高斯基元的 BRDF 参数和法线视为常量，无法捕捉单个高斯覆盖区域内的材质变化，导致重光照时出现块状伪影。SVG-IR 引入空间变化高斯表示，允许每个高斯基元在其覆盖的空间范围内拥有连续变化的材质参数和法线，类比传统图形管线中的片元着色器（fragment shader）。这一设计使高斯基元能够更精细地建模表面材质的空间变化，从根本上提升了逆向渲染的分解精度。
2. **物理间接光照模型显著改善重光照真实感**：现有 3DGS 逆向渲染方法通常忽略或简化间接光照（如环境光遮蔽、互反射），导致重光照结果缺乏真实感。SVG-IR 集成了基于物理的间接光照模型，能够准确建模光线在场景中的多次弹射效果，使重光照结果在阴影、高光和环境光遮蔽等方面更加自然。这一改进在重光照 PSNR 上带来了显著提升：比 NeRF 方法高 2.5 dB，比现有高斯方法高 3.5 dB。
3. **兼顾新视角合成与重光照质量，保持实时渲染速度**：SVG-IR 在提升重光照质量的同时，并未牺牲新视角合成（NVS）的渲染质量，在两个任务上均达到 SOTA 水平。更重要的是，SVG splatting 方案继承了 3DGS 的光栅化渲染优势，保持了实时渲染速度，使 SVG-IR 在实际应用（如 AR/VR 场景重光照、数字孪生）中具有直接部署价值，而不仅仅是学术演示。

### 2026-06-22｜Murre: Multi-view Reconstruction via SfM-guided Monocular Depth Estimation（基于 SfM 引导单目深度估计的多视图重建）

**方向**：多视图立体重建（MVS / 多视图重建）　**来源**：CVPR 2025　**机构**：浙江大学（Zhejiang University）× 北京师范大学

- **作者**：Haoyu Guo、He Zhu、Sida Peng、Haotong Lin、Yunzhi Yan、Tao Xie、Wenguan Wang、Xiaowei Zhou、Hujun Bao（浙江大学 × 北京师范大学）
- **链接**：[https://arxiv.org/abs/2503.14483](https://arxiv.org/abs/2503.14483) | 项目页：[zju3dv.github.io/murre](https://zju3dv.github.io/murre/) | GitHub：[zju3dv/Murre](https://github.com/zju3dv/Murre) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Guo_Multi-view_Reconstruction_via_SfM-guided_Monocular_Depth_Estimation_CVPR_2025_paper.html)

![Murre 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/242777503352?contentType=0&isNewContent=false)

**核心内容**：Murre 是来自浙江大学 zju3dv 实验室的 CVPR 2025 论文，提出了一种全新的多视图三维重建范式——通过 SfM 引导的单目深度估计替代传统 MVS 的多视图匹配步骤。近年来，大规模视觉模型在单目深度估计任务上展现出卓越的泛化能力，但单目深度估计本质上存在尺度模糊性，估计的深度值精度不足，难以直接用于多视图几何重建。Murre 的核心创新在于将 SfM 恢复的稀疏点云作为强多视图先验注入条件扩散模型，引导深度估计过程：首先对输入多视图图像运行 SfM 获取稀疏点云（捕捉全局场景结构），然后将 SfM 点云作为条件信号注入预训练的单目深度扩散模型，引导其生成具有度量尺度的精确深度图，最后通过 TSDF 融合将多张深度图整合为完整的三维重建结果。这一设计巧妙地绕过了传统 MVS 中计算代价高昂的多视图代价体构建和匹配步骤，同时利用 SfM 的全局几何先验约束单目深度估计的尺度，实现了精度与效率的兼顾。实验表明，Murre 在公开真实数据集上的深度估计质量显著优于此前的单目深度方法，在室内、街景和航拍等多种场景类型下的重建质量超越了当前最先进的 MVS 方法。

**亮点**：

1. **SfM 先验注入扩散模型，突破单目深度尺度模糊瓶颈**：单目深度估计的致命弱点是尺度模糊性——无法从单张图像恢复真实物理尺度，导致多视图深度图无法直接融合。Murre 首次将 SfM 稀疏点云作为几何条件注入深度扩散模型，让模型在生成深度时"看到"全局三维结构，从而输出具有一致度量尺度的深度图。这一设计既保留了单目深度估计的跨场景泛化能力（继承预训练视觉大模型的先验），又通过 SfM 先验弥补了尺度信息的缺失，为"用单目深度做 MVS"这一长期构想提供了可行路径
2. **绕过传统多视图匹配，重建流程极简且高效**：传统 MVS 需要构建多视图代价体、进行像素级匹配和深度回归，计算量大且对纹理缺失区域敏感。Murre 完全绕过了多视图匹配步骤——每张图像独立进行 SfM 引导的深度估计，再通过 TSDF 融合即可获得完整重建。这种"先估计后融合"的解耦设计大幅降低了 GPU 显存需求，避免了代价体内存的二次增长问题，同时利用预训练扩散模型的强大先验自然处理无纹理区域和重复纹理区域，在多种场景类型上展现出优异的鲁棒性
3. **多场景泛化超越 SOTA MVS，为 MVS 基础模型化提供新范式**：Murre 在室内（ScanNet、Replica）、街景（KITTI）和航拍（BundleFusion）等差异极大的场景上均超越了当前最先进的 MVS 方法，展现了强大的跨域泛化能力。与 MVSAnywhere 等专用 MVS 模型需要在大规模多域数据上联合训练不同，Murre 借助预训练深度扩散模型的泛化能力，仅需 SfM 提供几何锚点即可适配任意场景。这一"预训练视觉模型 + SfM 几何先验"的范式为 MVS 向基础模型演进提供了新的思路，与传统代价体方法（如 MVSAnywhere 的 Cost Volume Patchifier）形成了互补的技术路线

### 2026-06-23｜FoundationStereo: Zero-Shot Stereo Matching（零样本立体深度估计基础模型）

**FoundationStereo：零样本立体深度估计基础模型**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2025 Best Paper Candidate　**机构**：NVIDIA

- **作者**：Bowen Wen、Matthew Trepte、Joseph Aribido、Jan Kautz、Orazio Gallo、Stan Birchfield（NVIDIA）
- **链接**：[https://arxiv.org/abs/2501.09898](https://arxiv.org/abs/2501.09898) | 项目页：[nvlabs.github.io/FoundationStereo](https://nvlabs.github.io/FoundationStereo/) | GitHub：[NVlabs/FoundationStereo](https://github.com/NVlabs/FoundationStereo) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Wen_FoundationStereo_Zero-Shot_Stereo_Matching_CVPR_2025_paper.html)

![FoundationStereo 论文 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/242996178350?contentType=0&isNewContent=false)

**核心内容**：FoundationStereo 是 NVIDIA 提出的 CVPR 2025 Best Paper Candidate 论文（满分评审），首次为立体深度估计领域构建了具备强零样本泛化能力的基础模型。传统立体匹配方法虽然在特定基准数据集上通过逐域微调取得了巨大进展，但跨域零样本泛化能力一直是该领域的核心瓶颈——这与图像分类、目标检测等其他视觉任务中基础模型所展现出的强大泛化能力形成了鲜明对比。FoundationStereo 通过三大关键设计突破这一瓶颈：（1）**大规模高保真合成数据集（FSD）**——利用 NVIDIA Omniverse 构建包含 100 万对立体图像的合成数据集，涵盖结构化室内/室外场景及高多样性随机化场景（飞行物体、复杂光照、多变相机参数），并通过域随机化策略最大化数据多样性；（2）**迭代自筛选（Iterative Self-Curation）**——自动检测并移除模糊样本（如严重纹理重复、 ubiquitous 反射、纯色区域等），通过交替训练与筛选迭代优化数据质量；（3）**Side-Tuning Adapter（STA）**——将 DepthAnythingV2 等视觉基础模型的丰富单目深度先验通过侧调适配器融入立体匹配网络，有效缓解合成到真实域的 gap，同时保留多尺度 CNN 提取的高频细节特征。此外，网络还设计了 Attentive Hybrid Cost Filtering（AHCF）模块，结合 Axial-Planar Convolution 与 Disparity Transformer 实现 4D 混合代价体在空间与视差维度上的长程上下文推理。实验表明，FoundationStereo 在 Middlebury、ETH3D 等排行榜上位列第一，无需任何目标域微调即可在多样化真实场景（室内/室外、无纹理/反光/透明/薄结构物体、复杂光照）上实现鲁棒且精确的立体深度估计。

**亮点**：

1. **百万级合成数据 + 自筛选，首次实现立体匹配的真正零样本泛化**：立体匹配领域长期受困于"在训练域表现优异、跨域即崩溃"的困境，现有方法几乎都需要在目标域上进行微调才能达到可用精度。FoundationStereo 通过 NVIDIA Omniverse 构建的百万级高保真合成数据集（FSD）结合迭代自筛选机制，首次让立体匹配模型具备了类似 CLIP、SAM 等基础模型的零样本跨域泛化能力——在从未见过的真实场景上直接推理即可达到 SOTA 精度，无需任何目标域微调。这一突破为立体匹配从"专用模型"走向"基础模型"奠定了数据与方法论基础
2. **Side-Tuning Adapter 融合单目基础模型先验，巧妙缓解 sim-to-real gap**：合成数据训练的网络往往在面对真实图像时因域差异而性能骤降。FoundationStereo 创新性地通过 Side-Tuning Adapter 将 DepthAnythingV2 的视觉基础模型特征作为几何先验融入立体匹配流程——不是直接使用具有尺度模糊性的单目深度预测值，而是利用其深层 latent 特征来引导代价体过滤，使网络在纹理缺失、反光、透明等传统立体匹配难以处理的区域也能获得可靠的几何线索。这一设计既保留了立体匹配在度量精度上的优势，又借助单目基础模型的强大泛化能力弥补了合成数据的域 gap
3. **Attentive Hybrid Cost Filtering 实现长程上下文推理，架构设计兼顾效率与精度**：传统代价体过滤方法（如 3D 卷积）难以有效聚合长程空间与视差维度的上下文信息。FoundationStereo 提出的 AHCF 模块将 Axial-Planar Convolution（沿空间轴与视差平面的可分离卷积）与 Disparity Transformer（在视差维度上执行自注意力）相结合，在保持计算效率的同时实现了 4D 混合代价体的长程特征聚合。配合 GRU 迭代精化机制，网络能够从粗到细地逐步优化视差估计，在 Middlebury 和 ETH3D 等权威排行榜上均取得第一名的成绩，同时推理速度满足实时应用需求

#### 2026-06-24｜SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos（单目RGB视频实时密集三维重建）

**SLAM3R：单目RGB视频实时密集三维重建**

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2025 Highlight　**机构**：北京大学（PKU）× 香港大学（HKU）

- **作者**：Yuzheng Liu、Siyan Dong、Shuzhe Wang、Yingda Yin、Yanchao Yang、Qingnan Fan、Baoquan Chen（北京大学 / 香港大学）
- **链接**：[https://arxiv.org/abs/2412.09401](https://arxiv.org/abs/2412.09401) | GitHub：[PKU-VCL-3DV/SLAM3R](https://github.com/PKU-VCL-3DV/SLAM3R) | CVF 页面：[CVPR 2025 Highlight](https://openaccess.thecvf.com/content/CVPR2025/html/Liu_SLAM3R_Real-Time_Dense_Scene_Reconstruction_from_Monocular_RGB_Videos_CVPR_2025_paper.html)

![SLAM3R 论文 teaser 图：实时密集三维重建系统框架](https://km.sankuai.com/api/file/cdn/2756902383/243182048014?contentType=0&isNewContent=false)

**核心内容**：SLAM3R 是来自北京大学陈宝权团队联合香港大学等机构的 CVPR 2025 Highlight 论文，同时荣获第四届中国三维视觉大会（China3DV 2025）年度最佳论文（TOP1）。SLAM3R 首次实现从单目 RGB 长视频中实时且高质量地重建场景稠密点云，使用消费级显卡（如 RTX 4090D）即可达到 20+ FPS 的重建性能。现有密集三维重建方法普遍依赖离线处理流程，无法满足实时应用需求；而现有实时 SLAM 方法又往往牺牲重建质量。SLAM3R 通过两层级前馈神经网络架构突破这一困境：（1）**Image-to-Points（I2P）网络**——以滑动窗口方式处理连续视频帧，直接从局部视频片段回归三维点图（pointmaps），无需显式估计相机参数；（2）**Local-to-World（L2W）网络**——将 I2P 输出的局部点图渐进式对齐到统一全局坐标系，通过迭代更新机制实现全局一致的稠密重建。整个系统端到端可微，无需任何相机标定或位姿初始化，直接从原始 RGB 视频输出全局一致的稠密点云。在 ScanNet、7-Scenes 等主流基准上，SLAM3R 的重建精度和完整度均达到当前最先进水平，同时实现了实时运行速度，兼顾了效率与质量。

**亮点**：

1. **无需相机参数的端到端前馈重建，彻底摆脱传统 SLAM 的显式位姿估计依赖**：传统 SLAM 系统（如 ORB-SLAM、NICE-SLAM）需要显式估计相机位姿作为中间表示，再基于位姿进行建图，这种两阶段设计导致位姿误差会直接传播到建图质量中。SLAM3R 创新性地完全绕过相机位姿估计——I2P 网络直接从视频帧回归三维点图，L2W 网络直接在点图空间中进行全局对齐，整个流程无需任何相机内参或外参。这一设计不仅简化了系统架构，还消除了位姿估计误差的传播链，使重建质量不再受限于位姿精度，为"无标定实时重建"提供了全新的技术路径
2. **两层级滑动窗口架构，实现局部精度与全局一致性的统一**：SLAM3R 的 I2P 网络以滑动窗口处理局部视频片段，在窗口内通过跨帧注意力机制精确回归局部三维结构，保证了局部重建的高精度；L2W 网络则通过迭代更新机制将新到来的局部点图渐进式融合到全局坐标系，维护全局一致性。这种"局部精确 + 全局一致"的两层级设计使 SLAM3R 能够处理任意长度的视频序列而不产生漂移，在长序列重建（如 ScanNet 场景）上表现尤为突出，解决了前馈方法在长视频上全局一致性难以保证的核心挑战
3. **消费级 GPU 实现 20+ FPS 实时重建，CVPR 2025 Highlight + China3DV 年度最佳论文双重认可**：SLAM3R 在 RTX 4090D 等消费级显卡上实现了 20+ FPS 的实时密集重建，重建点云的准确度（Accuracy）和完整度（Completeness）均达到当前最先进水平，在 ScanNet 和 7-Scenes 等主流基准上超越了包括 MonST3R、DROID-SLAM 等在内的现有方法。该工作被 CVPR 2025 评为 Highlight 论文（约占所有接收论文的 10%），并在第四届中国三维视觉大会上荣获年度最佳论文（TOP1），充分体现了其在学术界的高度认可。SLAM3R 的开源代码已在 GitHub 发布，为实时三维重建领域的后续研究提供了强大的基础设施

### 2026-06-25｜CAT3D: Create Anything in 3D with Multi-View Diffusion Models（多视图扩散模型驱动的任意三维内容创建）

**CAT3D：多视图扩散模型驱动的任意三维内容创建**

**方向**：三维生成（3D Generation）/ 多视图扩散生成　**来源**：NeurIPS 2024　**机构**：Google DeepMind

- **作者**：Ruiqi Gao、Aleksander Holynski、Philipp Henzler、Arthur Brussee、Ricardo Martin-Brualla、Pratul Srinivasan、Jonathan T. Barron、Ben Poole（Google DeepMind）
- **链接**：[https://arxiv.org/abs/2405.10314](https://arxiv.org/abs/2405.10314) | 项目页：[cat3d.github.io](https://cat3d.github.io/) | NeurIPS 页面：[NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/89e4433fec4b99f1d859db57af1e0a0f-Abstract-Conference.html)

![CAT3D teaser figure](https://km.sankuai.com/api/file/cdn/2756902383/243371657635?contentType=0&isNewContent=false)

**核心内容**：CAT3D 是 Google DeepMind 发表在 NeurIPS 2024 上的三维生成方法，提出通过多视图扩散模型模拟真实世界的三维捕捉过程，从而实现"Create Anything in 3D"的愿景。现有高质量三维重建需要用户采集数百至数千张图像，耗时且复杂。CAT3D 创新性地将多视图扩散模型与鲁棒三维重建相结合：给定任意数量的输入图像（甚至仅单张图像）和一组目标新视角，多视图扩散模型能够生成高度一致的新视角图像，然后将这些生成的密集新视图作为输入送入稳健的三维重建流水线，最终生成可实时渲染的三维表示（3DGS/NeRF）。整个流程可在短短一分钟内完成从单张图像到完整三维场景的创建，在单图像和稀疏视图三维场景创建任务上显著优于 Zero123、ReconFusion 等现有方法。CAT3D 的独特优势在于其高度灵活性——支持文本提示、单张图像、稀疏多视图等多种输入条件，且生成的视角数量可任意指定，密度越高重建质量越好，推理时可自由权衡速度与质量。

**亮点**：

1. **模拟现实世界捕捉流程的生成式重建范式，单张图像一分钟内创建完整三维场景**：传统三维重建需要人工拍摄大量多视角照片，而传统 Text-to-3D 方法（如 DreamFusion）依赖耗时的 Score Distillation Sampling（SDS）优化，速度慢且容易产生饱和、模糊等伪影。CAT3D 提出了一种全新的思路——无需优化，直接让多视图扩散模型模拟"摄影师围绕物体拍摄"的过程，生成任意数量、高度一致的新视角图像，再通过成熟的 3D 重建技术将其转化为三维表示。这一范式将"三维生成"与"三维重建"两个领域无缝桥接，既利用了扩散模型强大的生成能力，又借助了重建技术的几何精度，在生成质量和效率之间找到了优雅的平衡点。整个流程在 NeRF 和 3DGS 两种表示下均可工作，单场景创建仅需一分钟
2. **高度灵活的多条件输入与密度可调生成，单图/文本/多图均可用**：CAT3D 不限制输入类型——既可以从单一图像出发，也可以通过文本提示生成参考图像后扩展为三维场景，还可以直接接收多张稀疏视角图像进行补全式重建。更重要的是，用户可自由指定生成的新视角数量（从数十到数百张），生成的视角越多、覆盖越密集，最终三维重建质量越高，实现了"推理算力换重建质量"的灵活权衡。这种高度通用的输入接口使 CAT3D 在单图像三维创建、稀疏视图三维补全、文本到三维等多种任务上均展现出领先性能，显著优于 Zero123、SyncDreamer、ReconFusion 等专用方法
3. **多视角一致性的联合去噪生成，从"逐视角独立生成"到"全局一致生成"的飞跃**：早期基于扩散模型的三维生成方法（如 Zero123）对每个新视角独立生成，导致多视角之间出现明显的不一致（纹理漂移、几何冲突）。CAT3D 的多视图扩散模型通过联合去噪策略，在所有目标视角之间建立全局一致性约束，确保生成的视角集合在颜色、纹理和几何上高度统一。此外，生成的新视角不仅包括 RGB 图像，还支持深度图估计，进一步增强重建的几何约束。这一多视角一致性生成能力使 CAT3D 在生成质量上建立了新的 SOTA，尤其在需要高度几何一致的场景重建任务中优势突出

### 2026-06-26｜3D Gaussian Splatting as Markov Chain Monte Carlo（将3D高斯泼溅重构为马尔可夫链蒙特卡洛采样）

**3D Gaussian Splatting as Markov Chain Monte Carlo：将3D高斯泼溅重构为马尔可夫链蒙特卡洛采样**

**方向**：3D Gaussian Splatting（3DGS 基础理论与优化）　**来源**：NeurIPS 2024　**机构**：英属哥伦比亚大学（UBC）× Google Research × Google DeepMind × Simon Fraser University × 多伦多大学

- **作者**：Shakiba Kheradmand、Daniel Rebain、Gopal Sharma、Weiwei Sun、Yang-Che Tseng、Hossam Isack、Abhishek Kar、Andrea Tagliasacchi、Kwang Moo Yi（UBC / Google Research / Google DeepMind / Simon Fraser University / University of Toronto）
- **链接**：[https://arxiv.org/abs/2404.09591](https://arxiv.org/abs/2404.09591) | 项目页：[ubc-vision.github.io/3dgs-mcmc](https://ubc-vision.github.io/3dgs-mcmc/) | NeurIPS 页面：[NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/93be245fce00a9bb2333c17ceae4b732-Abstract-Conference.html)

![3DGS-MCMC 论文主结果对比图](https://km.sankuai.com/api/file/cdn/2756902383/243564913447?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting as Markov Chain Monte Carlo（3DGS-MCMC）是英属哥伦比亚大学联合 Google Research、DeepMind 等机构发表在 NeurIPS 2024 上的重要工作，从概率统计的视角重新诠释了 3DGS 的核心优化机制。现有 3DGS 方法依赖精心设计的克隆（cloning）和分裂（splitting）启发式策略来放置高斯基元，这些策略不仅导致渲染质量不稳定，还对初始化质量高度敏感。本文提出将 3D 高斯集合视为从描述场景物理表示的底层概率分布中抽取的随机样本——即马尔可夫链蒙特卡洛（MCMC）样本。在这一视角下，作者证明了 3D 高斯的参数更新可以通过引入噪声转换为随机梯度朗之万动力学（SGLD）更新。进而，原有的增密（densification）和剪枝（pruning）启发式策略被重写为 MCMC 样本的确定性状态转移，彻底移除了这些手工设计的启发式规则。具体而言，作者将高斯"克隆"操作重新设计为一种"重定位"（relocalization）方案，使其近似保持样本概率不变；同时引入正则化项促进未使用高斯的自动移除。实验表明，该方法在多个标准评估场景上提供了更优的渲染质量，能够轻松控制高斯数量，并对初始化具有更强的鲁棒性。

**亮点**：

1. **从概率统计视角重构3DGS优化框架，将启发式增密剪枝转化为MCMC状态转移**：传统3DGS的克隆、分裂、剪枝等操作是手工设计的启发式规则，缺乏理论保证，且对初始化敏感。本文首次将3D高斯视为从场景概率分布中抽取的MCMC样本，证明参数更新等价于SGLD更新，并将增密和剪枝重写为保持分布不变的确定性状态转移。这一理论重构不仅消除了对精心调参的启发式策略的依赖，还为3DGS的收敛性和稳定性提供了概率框架下的理论支撑，是从"工程经验"走向"理论根基"的关键一步
2. **重定位方案替代克隆操作，保持样本概率不变，解决分布偏移问题**：现有3DGS的克隆操作会显著改变选中高斯的空间覆盖范围，导致MCMC采样中的分布不变性被严重破坏。作者提出了一种重定位（relocalization）方案，通过将高斯参数重新分配到新的空间位置来近似保持样本概率，避免了传统克隆操作对分布的扭曲。这一设计使增密过程成为MCMC框架下的合法"跳跃移动"（jump move），确保了采样过程不会崩溃，从而在理论上保证了优化过程的稳定性
3. **正则化项促进高斯高效利用，对初始化鲁棒且渲染质量提升显著**：作者引入了一个简单的正则化项，鼓励移除未使用的高斯（低透明度或不贡献渲染），使高斯基元数量能够根据场景复杂度自适应调整。实验表明，该方法在标准Mip-NeRF 360数据集上不仅渲染质量优于原始3DGS，而且对随机初始化（Random init）同样鲁棒——原始3DGS在随机初始化下性能显著下降，而MCMC版本在各种初始化条件下均保持稳定性能。这一鲁棒性突破降低了对高质量SfM初始化的依赖，为3DGS在缺乏精确相机标定的场景中的应用打开了新可能

### 2026-06-29｜NeRF as Non-Distant Environment Emitter in Physics-based Inverse Rendering（NeRF 作为非远距离环境发射器的物理逆向渲染）

**NeRF as Non-Distant Environment Emitter in Physics-based Inverse Rendering**
**NeRF 作为非远距离环境发射器的物理逆向渲染**

**方向**：NeRF / 逆向渲染　**来源**：SIGGRAPH 2024 (ACM Transactions on Graphics)　**机构**：清华大学 × 西藏大学 × University of California, Irvine

- **作者**：Jingwang Ling、Ruihan Yu、Feng Xu†（通讯作者）、Chun Du、Shuang Zhao（清华大学 / 西藏大学 / UC Irvine）
- **链接**：[https://arxiv.org/abs/2402.04829](https://arxiv.org/abs/2402.04829) | 项目页：[nerfemitterpbir.github.io](https://nerfemitterpbir.github.io/) | 代码：[github.com/gerwang/nerf-emitter](https://github.com/gerwang/nerf-emitter)

![NeRF Emitter — Teaser](https://km.sankuai.com/api/file/cdn/2756902383/243821205235?contentType=0&isNewContent=false)

**核心内容**：物理逆向渲染旨在从捕获的二维图像中联合优化场景的几何形状、表面材质和环境光照，是实现重光照、场景编辑等应用的基础技术。在逆向渲染中，光照模型的选择至关重要——传统方法普遍采用环境贴图（Environment Map）来近似场景照明，但环境贴图基于"远距离光照"假设，即所有光源都位于无限远处，导致光照分布在空间上恒定不变。然而在真实场景中，光源往往位于有限距离内，此时远距离假设失效：物体表面不同位置接收到的光照存在显著差异（即"非远距离光照效应"），空间恒定的光照模型成为劣质近似。本文首次提出使用 NeRF 作为空间变化的环境光照模型，替代传统的环境贴图。具体而言，作者用 HDR NeRF 建模物体周围的非边界场景环境，使其能够合成三维一致的、任意空间位置的入射辐射分布；同时将目标物体表示为带材质的几何表面，构建"表面+NeRF"混合渲染方程。为将 NeRF 光照有效融入物理逆向渲染流水线，作者设计了面向 NeRF 的发射器重要性采样（Emitter Importance Sampling）技术，大幅降低蒙特卡洛渲染方差。在真实和合成数据集上的实验表明，当光源非远距离时，环境贴图会导致重光照和几何重建出现明显伪影，而 NeRF 发射器能够精准建模非远距离光照，实现高质量的逆向渲染。

**亮点**：

1. **首次将 NeRF 用作环境光照模型，突破环境贴图的远距离光照假设**：传统逆向渲染方法普遍采用环境贴图（Environment Map）近似场景照明，其"远距离光照"假设导致光照在空间上恒定不变。本文首次提出使用 HDR NeRF 建模非远距离环境光照——NeRF 作为三维辐射场天然具有空间变化能力，能够为物体表面任意着色点合成三维一致的入射辐射分布，精准捕捉光源视差效应。这一创新从根本上解决了环境贴图在非远距离光照场景下的建模缺陷，为物理逆向渲染提供了更准确的照明模型
2. **面向 NeRF 的发射器重要性采样技术，降低蒙特卡洛渲染方差**：将 NeRF 作为发光体融入物理渲染流水线的核心挑战在于：NeRF 表示的辐射场是体积型的，传统的环境贴图重要性采样方法无法直接适用。作者专门设计了面向 NeRF 的发射器重要性采样（Emitter Importance Sampling）策略——通过构建 NeRF 辐射场的重要性分布，在蒙特卡洛路径采样中优先采样高辐射区域，大幅降低渲染方差。这一技术使 NeRF 光照能够被高效地融入可微渲染管线，保证了逆向渲染中梯度计算的稳定性和效率
3. **"表面+NeRF"混合场景表示与分阶段优化策略，实现几何、材质、光照的联合重建**：作者将场景建模为混合表示——目标物体用带 BRDF 材质的显式几何表面表示，周围环境用 HDR NeRF 表示——并推导了统一二者的混合渲染方程。在优化策略上，采用分阶段方案：先训练 HDR NeRF 获取环境光照初值，再联合优化几何、材质和 NeRF 光照。实验在真实和合成非远距离光照数据集上验证，相比环境贴图方案，NeRF 发射器在重光照质量和几何重建精度上均有显著提升，尤其在光源近距离的场景中优势突出。此外作者还搭建了专用非远距离光照数据采集系统，为该方向研究提供了基准数据

### 2026-06-30｜HAMSt3R: Human-Aware Multi-view Stereo 3D Reconstruction（人体感知多视图立体三维重建）

**HAMSt3R: Human-Aware Multi-view Stereo 3D Reconstruction**
**HAMSt3R：人体感知多视图立体三维重建**

**方向**：多视图立体重建（MVS）　**来源**：ICCV 2025　**机构**：NAVER LABS Europe

- **作者**：Sara Rojas、Matthieu Armando、Bernard Ghanem、Philippe Weinzaepfel、Vincent Leroy、Grégory Rogez（NAVER LABS Europe）
- **链接**：[https://arxiv.org/abs/2508.16433](https://arxiv.org/abs/2508.16433) | 项目页：[europe.naverlabs.com/research/hamst3r/](https://europe.naverlabs.com/research/hamst3r/)

![HAMSt3R teaser](https://km.sankuai.com/api/file/cdn/2756902383/244028134799?contentType=0&isNewContent=false)

**核心内容**：从稀疏、未标定的多视图图像中恢复场景三维几何是计算机视觉的经典难题。近期基于学习的方法如 DUSt3R 和 MASt3R 通过直接预测稠密场景几何取得了令人瞩目的成果，但它们主要在静态户外场景上训练，在人体中心场景（human-centric scenarios）中表现不佳。本文提出 HAMSt3R，将 MASt3R 扩展为能够联合重建人体与场景的前馈网络。HAMSt3R 首先利用 DUNE——一个通过蒸馏 MASt3R 编码器与最先进人体网格恢复模型 multi-HMR 编码器得到的强图像编码器，以同时理解场景几何与人体结构。随后，网络引入额外的预测头：人体分割头、基于 DensePose 的稠密对应估计头，以及人体中心环境下的深度估计头。通过这些多任务头的输出，HAMSt3R 生成一个富含人体语义信息的稠密三维点图。与依赖复杂优化流水线的现有方法不同，HAMSt3R 完全前馈且高效，适用于实际应用。在 EgoHumans 和 EgoExo4D 两个人体中心基准数据集上的评估表明，HAMSt3R 能够有效重建人体，同时在传统多视图立体和多视图姿态回归任务上保持强劲性能，弥合了人体理解与场景三维重建之间的鸿沟。

**亮点**：

1. **首次将人体感知能力融入端到端多视图立体重建框架，突破 MASt3R 在动态人体场景中的局限**：DUSt3R/MASt3R 系列模型在静态场景上表现优异，但在包含人体的场景中面临严重挑战——人体姿态变化、遮挡和自遮挡导致传统多视图匹配失效，且人体与场景的尺度差异巨大。HAMSt3R 通过引入人体分割和 DensePose 稠密对应估计头，使网络能够显式感知人体存在并建立人体表面上的稠密对应关系，从而在无需任何优化后处理的情况下，直接从稀疏未标定图像中恢复带人体语义标注的稠密三维点图。这一设计将"人体理解"与"三维重建"统一在单一前馈网络中，是端到端几何基础模型向通用场景理解演进的重要一步
2. **DUNE 蒸馏编码器融合场景几何与人体结构先验，实现跨域特征统一**：HAMSt3R 的核心技术之一是 DUNE 编码器——通过知识蒸馏将 MASt3R 的几何感知编码器与 multi-HMR 的人体结构编码器融合为一个统一表征。DUNE 同时保留了场景几何理解能力和人体姿态/形状先验，使网络在处理包含人体的场景时能够自然区分人体与背景，并为后续的人体分割、DensePose 估计和深度预测提供高质量共享特征。这种"几何+人体"双先验融合策略为视觉基础模型的多任务联合训练提供了有价值的参考
3. **完全前馈的高效推理，在人体中心基准上达到 SOTA 同时保持通用场景重建能力**：与依赖复杂优化管线（如 SMPLify、PIFu 等）的传统人体重建方法不同，HAMSt3R 完全前馈，单张图像前向传播即可完成人体分割、DensePose 估计、深度预测和点图生成，推理速度远超优化类方法。实验表明，HAMSt3R 在 EgoHumans 和 EgoExo4D 两个人体中心数据集上显著超越现有方法，同时在传统多视图立体和姿态回归任务上保持了与 MASt3R 相当的性能，证明了人体感知增强不会牺牲通用场景重建能力。这一"人体感知+通用重建"的双赢特性使 HAMSt3R 在 AR/VR 人体交互、运动分析等实际应用中具有直接价值

### 2026-07-01｜Online3R: Online Learning for Consistent Sequential Reconstruction Based on Geometry Foundation Model（基于几何基础模型的序列重建在线学习）

**Online3R: Online Learning for Consistent Sequential Reconstruction Based on Geometry Foundation Model**
**Online3R：基于几何基础模型的序列重建在线学习**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2026　**机构**：北京大学（查红彬团队）

- **作者**：Shunkai Zhou、Zike Yan、Fei Xue、Dong Wu、Yuchen Deng、Hongbin Zha（北京大学）
- **链接**：[https://arxiv.org/abs/2604.09480](https://arxiv.org/abs/2604.09480) | 项目页：[shunkaizhou.github.io/online3r-1.0](https://shunkaizhou.github.io/online3r-1.0/)

![Online3R teaser](https://km.sankuai.com/api/file/cdn/2756902383/244220319391?contentType=0&isNewContent=false)

**核心内容**：近年来以 DUSt3R、MASt3R、VGGT 为代表的几何基础模型（Geometry Foundation Models）在大规模数据集预训练后展现出强大的零样本三维重建能力，但这些模型在部署时通常保持"冻结"状态——一旦遇到训练分布外的新场景，其重建结果往往存在显著的不一致性、长程漂移和累积误差。Online3R 提出了一种全新的解决方案：无需重新训练模型，而是通过在线学习（Online Learning）在测试时动态适应新场景。具体而言，Online3R 在冻结的 MASt3R 编码器上插入一组参数极少的可学习视觉提示（Visual Prompts），在序列重建过程中通过局部融合伪真值与全局参考帧不变性两个自监督约束，实时在线更新这些提示，使前馈重建网络能够"边重建边适应"新场景。实验表明，在视频序列重建中，Online3R 显著提升了相机位姿估计的精度和稠密几何的一致性，同时保持了实时处理速度，无需任何手动标注或离线训练。

**亮点**：

1. **首次为冻结几何基础模型引入在线学习机制，实现"边重建边适应"**：DUSt3R/MASt3R/VGGT 等几何基础模型依赖大规模预训练，一旦部署后参数冻结，无法适应新场景。Online3R 开创性地在测试时通过在线学习动态更新视觉提示，使模型无需重训练即可适应不同场景的几何特性，从根本上解决了"预训练分布"与"真实场景分布"不匹配导致的重建不一致问题。这一"冻结模型+在线适配"的范式为视觉几何基础模型的实际部署提供了重要路径，极大降低了在新场景下获得高质量重建的门槛
2. **参数高效的视觉提示 + 双重自监督约束，无需标注数据即可实时优化**：Online3R 仅引入少量可学习参数（视觉提示），相比全模型微调或重训练具有极高的参数效率。同时设计了两种自监督信号驱动在线更新：局部融合伪真值约束通过相邻帧的几何一致性生成伪监督信号，全局参考帧不变性约束则维护全局坐标系下关键帧的几何稳定性。两种约束均无需人工标注，完全依赖几何一致性本身，在保持实时处理速度的同时显著降低了长程漂移和累积误差
3. **基于 MASt3R 架构即插即用，保持实时速度同时显著改善位姿与几何一致性**：Online3R 以 MASt3R 为基线几何基础模型，无需改动其网络架构或权重，仅通过插入视觉提示即可适配。实验在视频序列重建基准上验证了显著的性能提升——相机位姿估计精度提高，稠密几何的一致性和完整性显著改善，同时推理速度保持实时级别。这一轻量即插即用的特性使 Online3R 能够直接集成到现有的 SLAM、SfM 或视频三维重建管线中，作为几何基础模型在序列重建场景中的增强层，为机器人导航、AR/VR 实时建图等应用提供了更鲁棒的技术基础

### 2026-07-02｜SDGS: Spatial Difference Guided Gaussian Splatting for Simultaneous Localization and 3D Reconstruction（空间差分引导高斯泼溅同步定位与三维重建）

**SDGS: Spatial Difference Guided Gaussian Splatting for Simultaneous Localization and 3D Reconstruction**
**SDGS：空间差分引导高斯泼溅同步定位与三维重建**

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2026

- **作者**：Yijian Tian、Mingtao Ou、Zijian Pan、Xinglong Ji
- **链接**：[https://openaccess.thecvf.com/content/CVPR2026/html/Tian_SDGS_Spatial_Difference_Guided_Gaussian_Splatting_for_Simultaneous_Localization_and_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Tian_SDGS_Spatial_Difference_Guided_Gaussian_Splatting_for_Simultaneous_Localization_and_CVPR_2026_paper.html)

![SDGS Poster Teaser](https://km.sankuai.com/api/file/cdn/2756902383/244412974994?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）虽然能以显式表示实现照片级实时三维重建，但原始 3DGS 依赖离线 SfM 预先计算相机位姿，引入了"感知—重建"之间的延迟，难以应对高速运动等非理想条件。本文提出 SDGS——一种基于稀疏边缘描述子的在线 3DGS 系统，可在无位姿先验的情况下同时完成 6-DoF 相机定位和稠密三维重建。SDGS 的核心创新在于利用新型混合像素传感器（如天眸 Tianmouc）的双通道特性——高帧率空间差分（SD）边缘信号与低帧率 RGB 信号精确同步——采用"先勾轮廓再上色"的两阶段范式：前端用细长各向异性高斯表示稀疏 3D 边缘，通过距离变换（DT）将稀疏边缘变为连续势场实现敏捷鲁棒的位姿跟踪；后端在位姿稳定后促升 RGB 关键帧，通过 SD 引导的互斥监督（边缘区由 SD 约束、色彩区由 RGB 光度约束）消除运动模糊，重建清晰稠密场景。实验表明，SDGS 每次跟踪迭代仅需约 2k 高斯，在极端高速运动场景下是唯一不崩溃的方法（ATE 仅 3.91cm），同时显著优于传统纯 3DGS-SLAM 和混合框架。

**亮点**：

1. **"先勾线后上色"两阶段范式实现软硬协同，极端运动下唯一不崩的在线 GS-SLAM**：SDGS 创造性地利用混合像素传感器的互补特性——差分快通道做敏捷跟踪、RGB 慢通道做稠密上色——首次在高速/极端运动模糊场景下实现鲁棒的在线 3DGS 跟踪与重建。相比传统稠密光度跟踪对模糊敏感且计算昂贵（MonoGS 在 extreme 场景完全崩溃），SDGS 的稀疏边缘 DT 对齐策略使系统在极端速度下仍保持 3.91cm ATE 精度。这种"几何骨架先行、外观纹理后补"的设计思路为实时 SLAM 在恶劣条件下的鲁棒性提升开辟了新路径
2. **距离变换（DT）将稀疏边缘变成连续势场，破解稀疏描述子位姿优化的收敛难题**：稀疏边缘描述子天然比稠密像素高效，但直接做对应匹配极难收敛。SDGS 的关键突破在于引入距离变换——将二值稀疏边缘图转化为连续"势场"，每个渲染像素按其到最近观测边缘的欧氏距离受罚，无需显式对应即可在 SE(3) 上通过解析雅可比稳定优化位姿。这种 DT 形式使每次迭代比现有方法快约 2 倍，且对未重建区域比光度法更加鲁棒，是稀疏描述子能胜任实时位姿估计的核心原因
3. **SD 引导互斥监督消除模糊 RGB 与锐利梯度的监督歧义，可迁移性强**：低帧率 RGB 常带运动模糊，若直接用其监督稠密重建会导致边缘模糊。SDGS 提出互斥监督——用 SD 信号将像素分为互斥的两组：强梯度区由锐利的 SD 信号约束（保证结构清晰），互补区由 RGB 光度约束（传播色彩），干净地消除了"用哪个信号监督哪个像素"的歧义。这一思想可迁移至任何拥有辅助锐利信号（事件相机、闪光灯等）的去模糊重建任务中，具有较强的通用性

### 2026-07-03｜Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning（基于领域感知学习的照片级真实三维生成）

**Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning**
**Realiz3D：基于领域感知学习的照片级真实三维生成**

**方向**：三维生成（3D Generation）/ 可控三维生成　**来源**：CVPR 2026　**机构**：Meta AI × Technion（以色列理工学院）

- **作者**：Ido Sobol、Kihyuk Sohn、Yoav Blum、Egor Zakharov、Max Bluvstein、Andrea Vedaldi、Or Litany（Meta AI × Technion）
- **链接**：[https://arxiv.org/abs/2605.13852](https://arxiv.org/abs/2605.13852) | 项目页：[https://idosobol.github.io/realiz3d/](https://idosobol.github.io/realiz3d/) | CVF 页面：[https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html)

![Realiz3D teaser](https://km.sankuai.com/api/file/cdn/2756902383/244615510034?contentType=0&isNewContent=false)

**核心内容**：要让图像扩散模型支持精确的几何、材质、视角控制（如多视图生成、法向图、相机位姿等），主流做法是先在大规模真实图像上预训练，再用带 3D 标注的合成渲染图微调。然而合成渲染图与真实照片之间存在严重的域间隙（domain gap），直接在合成数据上微调会灾难性遗忘真实图像的外观，导致"可控性"与"真实感"之间出现难以摆脱的权衡。Realiz3D 识别出真实感下降的关键根因——模型在微调时把"控制信号的存在"与"合成外观"绑定在一起，即**控制信号泄漏了域身份**（domain leakage）。为解决这一问题，Realiz3D 提出了一套轻量的领域感知学习框架：首先通过**Domain Shifter**（低秩残差适配器）把"域身份（真实/合成）"从"3D 控制信号"里解耦出来，使域概念被独立于控制学到；然后在微调阶段通过**层级感知训练**（Layer-Aware Training）和**域重指派**（Domain Reassignment）把只在合成数据上学到的控制力迁移到真实域。实验表明，Realiz3D 在多视图纹理生成和文本到多视图生成任务上同时实现了强 3D 一致性与显著更高的真实感——FID_I 从纯合成基线的 218.29 降至 200.24，KID_I 从 0.0431 降至 0.0291，同时 PSNR 仅小幅下降。

**亮点**：

1. **把"真实感丢失"重新诊断为"控制信号泄漏域身份"，从根源上解耦域与控制**：传统方法将真实感下降归因于合成数据本身质量差，但 Realiz3D 指出问题的本质在于模型隐式学到了"一旦给控制信号，就该画成合成样子"的关联。通过引入轻量 Domain Shifter（低秩残差适配器），将域身份（real/synthetic）作为独立协变量编码，阻断控制信号与合成外观的纠缠，为"可控三维生成保真实感"提供了全新的诊断视角和解决范式
2. **两阶段解耦训练 + 层级感知域迁移，仅用标准扩散损失即可实现真实感与可控性兼得**：Stage 1 独立训练 Domain Shifter 学习域身份（控制置空），Stage 2 冻结 Domain Shifter 微调骨干学习控制。同时利用扩散模型"早层域无关管结构、深层域相关管外观"的层级分工，通过 Layer-Aware Training（真实样本只更新深层）和 Domain Reassignment（把真实样本早层重指派为合成模式）将控制力从合成域迁移到真实域。整个框架仅使用标准扩散去噪损失，无需额外对齐或判别损失，轻量且易于部署
3. **推理时静态域重指派自由平衡真实感与可控性，无需额外训练**：Realiz3D 在推理阶段支持将预先选定的早期扩散块和早期 timestep 设为合成模式（增强控制），深层和晚期 timestep 保持真实模式（保真实感）。这种混合配置只需全局调一次，即可在测试时自由重新平衡真实感与可控性，无需针对每个样本重新训练或优化。作为即插即用的增强模块，Realiz3D 在 5 个 text-to-3D 和 2 个 image-to-3D baseline 上均稳定涨点，展示了极强的通用性和实用价值

### 2026-07-06｜Neural Gabor Splatting: Enhanced Gaussian Splatting with Neural Gabor for High-frequency Surface Reconstruction（神经 Gabor 泼溅：增强高频表面重建的高斯泼溅）

**Neural Gabor Splatting: Enhanced Gaussian Splatting with Neural Gabor for High-frequency Surface Reconstruction**
**神经 Gabor 泼溅：增强高频表面重建的高斯泼溅**

**方向**：3DGS 渲染加速与结构优化　**来源**：CVPR 2026　**机构**：The University of Tokyo（东京大学）

- **作者**：Haato Watanabe、Nobuyuki Umetani（The University of Tokyo）
- **链接**：[https://arxiv.org/abs/2604.15941](https://arxiv.org/abs/2604.15941)

![Neural Gabor Splatting 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/244882532034?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）以显式高斯基元表示实现了快速训练和实时渲染，但存在一个关键缺陷：每个高斯基元只能表示单一颜色，当场景包含高频外观细节（如棋盘格纹理、锐利色彩边界等）时，需要大量基元来逼近每一次颜色跳变，导致基元数量急剧膨胀。本文提出 Neural Gabor Splatting，在每个高斯基元上附加一个轻量多层感知机（MLP），使单个基元即可建模丰富的色彩变化，从根本上减少高频表面所需的基元数量。此外，作者引入频率感知稠密化策略（Frequency-Aware Densification），基于频率能量选择性地对不匹配基元进行剪枝和克隆，精准控制基元增长。该方法在 Mip-NeRF360 标准基准和高频数据集（如棋盘格图案）上均实现了精确的高频表面重建，并通过充分的消融实验验证了各模块的有效性。

**亮点**：

1. **轻量 MLP 赋予单个高斯基元丰富的色彩表达能力，突破"一基元一颜色"瓶颈**：传统 3DGS 中每个高斯基元仅能表示单一颜色，高频纹理区域需要成倍增加基元来逼近颜色跳变。Neural Gabor Splatting 在每个基元上附加轻量 MLP，使单个基元即可在空间上建模连续的颜色变化，大幅减少了高频场景所需的基元数量，从根源上缓解了基元膨胀问题
2. **频率感知稠密化策略精准控制基元增长，选择性剪枝与克隆提升效率**：不同于传统 3DGS 基于梯度阈值的均匀稠密化，本文提出基于频率能量的选择性策略——对高频区域的基元进行克隆以增强细节，对低频冗余基元进行剪枝以控制数量。这种频率引导的精细化策略使基元分配更加合理，在保证高频细节重建质量的同时有效控制了模型规模
3. **在高频纹理场景（棋盘格等）上显著优于标准 3DGS，验证了方法在极端高频条件下的有效性**：标准 3DGS 在棋盘格等强高频纹理场景中基元数量爆炸且重建质量下降，而 Neural Gabor Splatting 在 Mip-NeRF360 和专门设计的高频数据集上均实现了精确重建，充分证明了 Gabor 增强表示在处理高频外观细节方面的优越性和实用价值

### 2026-07-07｜MonoMVSNet: Monocular Priors Guided Multi-View Stereo Network（单目先验引导的多视图立体网络）

**MonoMVSNet: Monocular Priors Guided Multi-View Stereo Network**
**MonoMVSNet：单目先验引导的多视图立体网络**

**方向**：多视图立体重建（MVS）　**来源**：ICCV 2025

- **作者**：Jianfei Jiang, Qiankun Liu, Haochen Yu, Hongyuan Liu, Liyong Wang, Jiansheng Chen, Huimin Ma
- **链接**：[https://arxiv.org/abs/2507.11333](https://arxiv.org/abs/2507.11333) | 代码：[github.com/JianfeiJ/MonoMVSNet](https://github.com/JianfeiJ/MonoMVSNet)

![MonoMVSNet qualitative comparison](https://km.sankuai.com/api/file/cdn/2756902383/245139934431?contentType=0&isNewContent=false)

**核心内容**：基于学习的多视图立体（MVS）方法旨在通过已标定多视图图像恢复稠密点云，但现有方法在无纹理区域、反光表面等特征匹配失效的困难区域表现不佳。相比之下，单目深度估计本质上不需要特征匹配，能够在这些区域实现鲁棒的相对深度估计。MonoMVSNet 首次将单目基础模型（monocular foundation model）的强大先验系统性地融入多视图几何框架：首先，通过注意力机制与新设计的跨视图位置编码（cross-view position encoding），将参考视图的单目特征集成到源视图特征中，实现单目语义与多视图几何的深度协同；其次，将参考视图的单目深度进行对齐，在采样过程中动态更新边缘区域的深度候选值，提升边界区域深度估计精度；最后，基于单目深度设计了相对一致性损失（relative consistency loss），监督深度预测的整体一致性。MonoMVSNet 在 DTU 和 Tanks-and-Temples 数据集上均达到 SOTA，并在 Tanks-and-Temples 中级（Intermediate）和高级（Advanced）基准上双双排名第一，代码已开源。

**亮点**：

1. **首次将单目基础模型先验系统融入多视图几何，通过跨视图位置编码实现单目特征与多视图特征的深度协同，在弱纹理/反光区域显著突破传统 MVS 瓶颈**：传统 MVS 方法严重依赖跨视图光度一致性，在无纹理、反光、半透明等特征匹配失效区域束手无策。MonoMVSNet 开创性地引入单目基础模型（如 Depth Anything）的稠密特征与深度先验，通过跨视图位置编码将参考视图的单目特征注入到所有源视图的特征表示中，使网络在特征匹配困难区域仍能利用单目先验进行鲁棒的深度推断。这一"单目先验+多视图几何"的融合范式，为 MVS 在真实复杂场景中的鲁棒性提升提供了全新思路
2. **单目深度引导的动态采样策略，在边缘区域自适应更新深度候选，显著提升深度图边界质量**：传统 MVS 在深度采样阶段对所有区域采用固定深度假设，导致物体边缘处深度估计模糊。MonoMVSNet 利用单目深度先验为边缘区域动态调整深度候选范围，使边缘像素的深度采样更加聚焦于真实深度附近，显著改善了物体轮廓和深度不连续区域的重建精度。这一动态采样策略具有良好的通用性，可迁移到任何基于代价体的 MVS 框架中
3. **Tanks-and-Temples 中级/高级基准双第一，兼顾传统室内 MVS 基准 SOTA，验证方法的通用性与领先性**：MonoMVSNet 在 Tanks-and-Temples 这一最具挑战性的室外大规模场景 MVS 基准上，同时取得 Intermediate 和 Advanced 两个子集的第一名，F-score 大幅超越现有方法；同时在经典室内 MVS 基准 DTU 上也达到 SOTA 性能。这种"室内+室外"、"中级+高级"全面领先的实验结果，充分证明了单目先验引导的 MVS 策略不仅能在困难区域发挥作用，在常规场景下同样优于传统纯多视图方法，具有广泛的适用性和实用价值

### 2026-07-08｜LGM: Large Multi-View Gaussian Model for High-Resolution 3D Content Creation（大型多视角高斯模型：高分辨率三维内容创作）

**LGM: Large Multi-View Gaussian Model for High-Resolution 3D Content Creation**
**LGM：大型多视角高斯模型——高分辨率三维内容创作**

**方向**：三维生成（3D Generation）　**来源**：ECCV 2024 Oral

- **作者**：Jiaxiang Tang, Zhaoxi Chen, Xiaokang Chen, Tengfei Wang, Gang Zeng, Ziwei Liu
- **链接**：[https://arxiv.org/abs/2402.05054](https://arxiv.org/abs/2402.05054) | 项目页：[me.kiui.moe/lgm/](https://me.kiui.moe/lgm/) | 代码：[github.com/3DTopia/LGM](https://github.com/3DTopia/LGM)

![LGM method overview](https://km.sankuai.com/api/file/cdn/2756902383/245364596612?contentType=0&isNewContent=false)

**核心内容**：3D 内容创作品质与速度均取得显著进步，但当前前馈模型虽可在数秒内生成 3D 物体，其分辨率受限于训练期间的密集计算需求。LGM 提出了一种全新框架，可从文本提示或单视角图像生成高分辨率 3D 模型，其核心思路有两点：一是 3D 表示——以多视角高斯特征（multi-view Gaussian features）作为高效且强大的中间表示，可融合后进行可微分渲染；二是 3D 骨干网络——设计非对称 U-Net 作为高吞吐量骨干，处理由多视角扩散模型从文本或单图生成的多视角图像。LGM 在保持 5 秒内生成 3D 物体速度的同时，将训练分辨率提升至 512，实现了高分辨率 3D 内容生成。实验充分验证了该方法的高保真度与高效率，在 GSO 和 Objaverse 数据集上的生成质量显著优于同期前馈方法，且代码完全开源。

**亮点**：

1. **多视角高斯特征作为高效 3D 表示，取代 NeRF/Triplane 实现高分辨率可微分渲染**：以往前馈 3D 生成方法普遍采用 Triplane-NeRF 作为 3D 表示，其渲染速度慢且显存开销大，训练分辨率被限制在 128-256。LGM 创新性地以多视角高斯特征为中间表示——每个视角生成一组带位置的 3D 高斯基元，多视角高斯融合后直接进行可微分光栅化渲染。3DGS 的显存效率远高于 NeRF 体渲染，使训练分辨率一举提升至 512，生成的 3D 资产细节大幅提升。这一设计也使推理阶段无需任何优化即可在 5 秒内输出可交互的高分辨率 3D 模型
2. **非对称 U-Net 骨干网络实现高吞吐量多视角处理**：传统 LRM 方法使用 Transformer 处理多视角图像，显存消耗随视角数二次增长。LGM 提出以非对称 U-Net 替代 Transformer 作为 3D 骨干——U-Net 的卷积特性使其在处理高分辨率多视角图像时显存占用更低且吞吐量更高，非对称设计（编码器处理高分辨率、解码器逐步恢复）进一步优化了效率。配合精心设计的数据增强策略（随机背景、随机视角扰动）弥合训练数据与推理时多视角扩散模型输出的域差异，使模型在实际使用中表现鲁棒
3. **5 秒内从文本/单图生成 512 分辨率 3D 资产，速度与质量同时领先**：LGM 在当时实现了速度与分辨率的双重突破——前馈生成仅 5 秒（不含多视角扩散），输出分辨率达 512×512，生成的 3D 高斯数量达 65536，可直接导出为网格。在 GSO 数据集上的定量评估中，LGM 在 PSNR、SSIM、LPIPS 指标上均优于 ImageDream、Wonder3D 等同期方法。该工作确立了"多视角扩散 + 前馈高斯重建"这一两阶段范式的有效性，后续大量工作（如 Turbo3D、TRELLIS 等）沿此范式继续发展，对 3D 生成领域产生了深远影响

### 2026-07-09｜GaussianShader: 3D Gaussian Splatting with Shading Functions for Reflective Surfaces（面向反射表面的着色函数增强三维高斯泼溅）

**GaussianShader: 3D Gaussian Splatting with Shading Functions for Reflective Surfaces**
**GaussianShader：面向反射表面的着色函数增强三维高斯泼溅**

**方向**：NeRF / 逆向渲染（3DGS 反射表面渲染）　**来源**：CVPR 2024

- **作者**：Yingwenqi Jiang, Jiadong Tu, Yuan Liu, Xifeng Gao, Xiaoxiao Long, Wenping Wang, Yuexin Ma
- **链接**：[https://arxiv.org/abs/2311.17977](https://arxiv.org/abs/2311.17977) | 项目页：[asparagus15.github.io/GaussianShader](https://asparagus15.github.io/GaussianShader.github.io/) | 代码：[github.com/Asparagus15/GaussianShader](https://github.com/Asparagus15/GaussianShader)

![GaussianShader teaser](https://km.sankuai.com/api/file/cdn/2756902383/245577292063?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）以其显式、离散的高斯表示实现了高质量实时渲染，但在包含反射表面的场景中表现不佳——这是因为原始 3DGS 仅使用球谐函数（SH）建模视角相关外观，无法正确表达镜面反射等复杂光照效应。GaussianShader 提出在每个 3D 高斯基元上附加一个简化的着色函数（shading function），使其能够建模反射表面的渲染物理过程，同时保持 3DGS 的训练与渲染效率。该方法的核心挑战在于离散高斯椭球体上法线的准确估计——作者提出基于高斯最短轴方向（shortest axis）的法线估计框架，配合精心设计的一致性损失函数，使法线方向与高斯椭球的几何形状保持一致。在镜面反射物体数据集上，GaussianShader 的 PSNR 超越原始 3DGS 1.57 dB，与处理反射表面的先前方法（如 Ref-NeRF）相比，优化时间从 23 小时缩短至 0.58 小时，实现了效率与质量的双重提升。

**亮点**：

1. **首次将着色函数嵌入 3D 高斯基元，突破 3DGS 在反射表面场景中的渲染瓶颈**：原始 3DGS 依赖球谐函数建模视角相关颜色，无法表达镜面反射、金属光泽等复杂光照效应，在包含玻璃、金属、镜面等反射物体的场景中出现严重伪影。GaussianShader 创新性地为每个高斯基元引入简化的可微分着色函数，将入射光、表面法线和视角方向纳入物理着色模型，使 3DGS 具备了物理一致的反射渲染能力。这一设计仅需极少的额外计算开销，保持了 3DGS 实时渲染的核心优势
2. **基于最短轴方向的法线估计框架，解决离散高斯椭球法线估计难题**：在离散 3D 高斯上准确估计表面法线是将着色函数引入 3DGS 的核心挑战。GaussianShader 提出利用高斯椭球的最短轴方向作为法线先验——最短轴对应高斯分布衰减最快的方向，在几何上最接近表面切平面的法线方向。配合设计的一致性损失函数，约束法线方向与高斯椭球几何形状保持一致，避免了法线估计的随机性。这一框架简洁有效，为后续 3DGS 逆向渲染工作（如 SVG-IR、GS-IR 等）提供了重要的法线估计基础
3. **效率与质量的双重突破，优化速度较 Ref-NeRF 加速 40 倍**：GaussianShader 在镜面反射物体基准上 PSNR 超 3DGS 1.57 dB，视觉质量显著改善——镜面反射、高光、金属光泽等效果得到准确再现。与当时处理反射表面的代表性方法 Ref-NeRF 相比，优化时间从 23 小时缩短至仅 0.58 小时（加速约 40 倍），同时保持实时渲染速度。这一效率优势使高质量反射表面渲染从离线走向近实时应用，为 3DGS 在复杂材质场景重建中的实际部署奠定了基础

### 2026-07-10｜SceneSplat: Gaussian Splatting-based Scene Understanding with Vision-Language Pretraining（基于高斯泼溅的视觉语言预训练场景理解）

**SceneSplat: Gaussian Splatting-based Scene Understanding with Vision-Language Pretraining**
**SceneSplat：基于高斯泼溅的视觉语言预训练场景理解**

**方向**：3DGS 场景理解与语义编码　**来源**：ICCV 2025 Oral

- **作者**：Yue Li, Qi Ma, Runyi Yang, Huapeng Li, Mengjiao Ma, Bin Ren, Nikola Popovic, Nicu Sebe, Ender Konukoglu, Theo Gevers, Luc Van Gool, Martin R. Oswald, Danda Pani Paudel（ETH Zürich & University of Amsterdam & University of Trento）
- **链接**：[https://arxiv.org/abs/2503.18052](https://arxiv.org/abs/2503.18052) | 项目页：[unique1i.github.io/SceneSplat_webpage](https://unique1i.github.io/SceneSplat_webpage/) | 代码：[github.com/unique1i/SceneSplat](https://github.com/unique1i/SceneSplat)

![SceneSplat 框架概览图](https://km.sankuai.com/api/file/cdn/2756902383/245772476744?contentType=0&isNewContent=false)

**核心内容**：识别任意或未见过的物体类别是全面实现真实世界三维场景理解的关键能力。然而，现有所有三维语义理解方法在训练或推理时都依赖于二维或文本模态，尚未出现能够仅从三维数据端到端学习语义的模型，也缺乏支撑此类模型训练的大规模数据集。SceneSplat 针对这一空白，提出了首个原生操作于 3D Gaussian Splatting 的大规模室内场景理解框架。该方法的核心包含两大创新：一是视觉语言预训练方案——将 2D 视觉语言模型的知识蒸馏到 3DGS 编码器中，使其在单次前向传播中即可为百万级三维高斯基元预测开放词汇语言特征，无需在推理时依赖任何 2D 或文本输入；二是自监督学习方案——利用未标注场景中的几何一致性，通过自监督方式解锁从无标签场景中学习丰富三维特征的能力。为支撑训练与评估，作者构建了 SceneSplat-7K 数据集——首个大规模 3DGS 室内场景数据集，包含从 ScanNet、Matterport3D 等 7 个已有数据集衍生的 7916 个场景，生成过程消耗约 150 个 L4 GPU 日。在 SceneSplat-7K 上的全面实验验证了所提方法相比现有基线的显著优势，为 3DGS 原生场景理解建立了标准化基准。

**亮点**：

1. **首个原生操作于 3DGS 的大规模场景理解框架，实现纯三维端到端语义推理**：现有 3DGS 语义理解方法无一例外需要在训练或推理时依赖 2D 图像或文本模态作为桥梁，存在明显的模态依赖瓶颈。SceneSplat 首次构建了直接以 3DGS 为输入的通用场景编码器，通过视觉语言预训练将 2D 语义知识蒸馏到 3DGS 原生表示中，推理阶段仅需 3DGS 数据即可完成开放词汇语义分割等任务，彻底消除了对 2D 推理的依赖，是迈向"三维原生语义理解"的重要突破
2. **自监督学习解锁无标签场景的三维特征学习**：SceneSplat 提出自监督学习方案，利用未标注场景中固有的几何一致性信号，通过设计的自监督代理任务学习丰富的三维特征表示。这一方案突破了三维语义理解领域对大规模标注数据的强依赖——在无需任何语义标签的情况下即可学习到具有判别力的三维特征，大幅降低了数据准备成本，为三维场景理解的规模化部署提供了新路径
3. **构建 SceneSplat-7K 数据集，建立 3DGS 场景理解标准化基准**：作者构建了首个大规模 3DGS 室内场景数据集 SceneSplat-7K，涵盖 ScanNet、Matterport3D、ARKitScenes 等 7 个来源共 7916 个场景，生成过程消耗约 150 个 L4 GPU 日。该数据集填补了 3DGS 场景理解领域缺乏标准化评测基准的空白，为后续研究提供了统一的训练与评估平台，获 ICCV 2025 Oral 认可

### 2026-07-13｜SplaTAM: Splat, Track & Map 3D Gaussians for Dense RGB-D SLAM（基于三维高斯泼溅的稠密 RGB-D SLAM 跟踪与建图）

**SplaTAM: Splat, Track & Map 3D Gaussians for Dense RGB-D SLAM**
**SplaTAM：基于三维高斯泼溅的稠密 RGB-D SLAM 跟踪与建图**

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2024　**机构**：Carnegie Mellon University（CMU）等

- **作者**：Nikhil Keetha, Jay Karhade, Krishna Murthy Jatavallabhula, Gengshan Yang, Sebastian Scherer, Deva Ramanan, Jonathon Luiten
- **链接**：[https://arxiv.org/abs/2312.02126](https://arxiv.org/abs/2312.02126) | 项目页：[spla-tam.github.io](https://spla-tam.github.io/)

![SplaTAM 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/246055680453?contentType=0&isNewContent=false)

**核心内容**：稠密同步定位与建图（SLAM）是机器人与增强现实应用的核心技术。然而，现有方法常受限于场景的非体积化或隐式表示方式。本文首次提出 SplaTAM，将显式体积化表示——3D 高斯泼溅（3D Gaussian Splatting）引入 SLAM，实现从未标定的单个 RGB-D 相机进行高保真重建，性能超越现有方法。SplaTAM 采用专为高斯表示量身定制的简单在线跟踪与建图系统，利用轮廓掩码（silhouette mask）优雅地捕捉场景密度。这一组合带来了诸多优势：快速渲染与稠密优化、快速判断区域是否已建图、以及通过添加更多高斯实现结构化地图扩展。大量实验表明，SplaTAM 在相机位姿估计、地图构建和新视角合成方面达到现有方法约 2 倍的性能提升，为更沉浸式的高保真 SLAM 应用铺平了道路。

**亮点**：

1. **首次将 3D Gaussian Splatting 引入 SLAM，开创高斯泼溅实时建图新范式**：SplaTAM 是首个利用 3D 高斯泼溅作为显式场景表示的 SLAM 系统，打破了传统 SLAM 依赖点云、 surfel 或隐式场表示的范式。通过将高斯椭球作为基本地图元素，SplaTAM 同时获得了显式表示的可解释性和体积化表示的渲染能力，为后续大量 3DGS-SLAM 工作（如 MonoGS、Gaussian-SLAM 等）奠定了重要基础
2. **轮廓掩码优雅捕捉场景密度，实现快速渲染、稠密优化与结构化地图扩展**：SplaTAM 利用 silhouette mask 判断场景空间中高斯基元的存在性，使系统能够以极快的速度完成渲染和优化循环。同时，基于高斯表示的在线稠密化策略允许系统以结构化方式扩展地图——只需在未观测区域添加新的高斯基元，而不需要全局重新优化。这种"增量式高斯扩展"机制使 SplaTAM 能够高效处理大规模场景的在线建图
3. **相机位姿估计、地图构建与新视角合成性能均达 2 倍 SOTA 提升，效率与质量兼得**：在 Replica 等标准 SLAM 基准上，SplaTAM 在相机轨迹精度（ATE）、地图重建质量（Accuracy / Completeness）和新视角合成（PSNR）三个核心指标上均达到或超越此前最优方法约 2 倍的性能。更重要的是，3DGS 的光栅化渲染速度使 SplaTAM 在消费级 GPU 上实现了实时跟踪与建图，为机器人导航、AR/VR 等延迟敏感应用提供了实用化的稠密 SLAM 解决方案

### 2026-07-14｜DUSt3R: Geometric 3D Vision Made Easy（让几何三维视觉变得简单）

**DUSt3R: Geometric 3D Vision Made Easy**
**DUSt3R：让几何三维视觉变得简单**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2024　**机构**：NAVER LABS Europe

- **作者**：Shuzhe Wang, Vincent Leroy, Yohann Cabon, Boris Chidlovskii, Jérôme Revaud（NAVER LABS Europe）
- **链接**：[https://arxiv.org/abs/2312.14132](https://arxiv.org/abs/2312.14132) | 项目页：[europe.naverlabs.com/research/publications/dust3r](https://europe.naverlabs.com/research/publications/dust3r-geometric-3d-vision-made-easy/) | CVF 页面：[CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/html/Wang_DUSt3R_Geometric_3D_Vision_Made_Easy_CVPR_2024_paper.html)

![DUSt3R teaser: 从无标定图像集合进行密集三维重建](https://km.sankuai.com/api/file/cdn/2756902383/246299993267?contentType=0&isNewContent=false)

**核心内容**：DUSt3R 提出了一种全新的端到端几何三维视觉范式，无需任何相机标定或视点姿态先验信息，即可对任意图像集合进行密集、无约束的立体三维重建。该方法将成对重建问题转化为点图（pointmap）回归，放宽了传统透视相机模型的硬约束，统一了单目和双目重建场景。对于多于两张图像的情况，提出简单但有效的全局对齐策略，将所有成对点图表达在统一参考框架中。基于标准 Transformer 编码器-解码器架构，利用强大的预训练视觉模型。方法直接提供场景的 3D 模型和深度信息，并能从中无缝恢复像素匹配、焦距、相对和绝对相机参数。在单目和多视图深度估计以及相对姿态估计等方面的广泛实验展示了 DUSt3R 如何有效地统一各种 3D 视觉任务，创造新的性能记录。

**亮点**：

1. **颠覆性端到端范式：首次以单一前馈网络统一处理无标定、无位姿图像集合的三维重建**：DUSt3R 将成对重建问题转化为点图回归，彻底消除了传统 SfM/MVS 繁琐的相机标定、特征匹配、Bundle Adjustment 等流程，开创了几何三维视觉的全新范式。网络无需任何关于相机校准或视点姿态的先验信息，即可处理任意图像集合，大幅降低了三维重建的使用门槛
2. **点图回归统一单目与双目重建，全局对齐策略保障多视图一致性**：传统三维重建中，单目与双目重建被划分为两个独立问题，分别需要不同的相机模型假设和优化流程。DUSt3R 将成对图像重建视为点图回归，放宽了传统投影相机模型的硬约束，统一了单目和双目重建场景。在提供多于两张图像时，通过简单有效的全局对齐策略将所有成对点图表达在共同参考框架中，使网络输出具有全局一致性，且对齐过程计算开销极低
3. **多任务通用性与强大下游影响：在深度估计、姿态估计、相机标定等任务上全面刷新 SOTA**：DUSt3R 在单目深度估计、多视图深度估计、相对姿态估计、相机内参估计等任务上均刷新性能记录，并且能从中无缝恢复像素匹配、焦距、相对和绝对相机参数。DUSt3R 开创的视觉几何基础模型范式直接催生了 MASt3R、Fast3R、MUSt3R、CUT3R 等大量后续工作，为三维视觉领域从"专用模型"走向"通用基础模型"奠定了重要基石，具有深远的学术与工程影响

### 2026-07-15｜2D Gaussian Splatting for Geometrically Accurate Radiance Fields（2D 高斯泼溅：面向几何精确的辐射场）

**2D Gaussian Splatting for Geometrically Accurate Radiance Fields**
**2D 高斯泼溅：面向几何精确的辐射场**

**方向**：3D Gaussian Splatting 表面重建　**来源**：SIGGRAPH 2024（ACM Transactions on Graphics, Vol. 43, No. 4）　**机构**：香港中文大学 × 图宾根大学 × 上海科技大学

- **作者**：Binbin Huang, Zehao Yu, Angela Dai, Xiaojuan Qi, Andreas Geiger, Shenghua Gao
- **链接**：[https://arxiv.org/abs/2403.17888](https://arxiv.org/abs/2403.17888) | 项目页：[surh.github.io/2DGS](https://surh.github.io/2DGS/) | 代码：[github.com/hbb1/2d-gaussian-splatting](https://github.com/hbb1/2d-gaussian-splatting)

![2D Gaussian Splatting teaser: 几何精确的辐射场与表面重建](https://km.sankuai.com/api/file/cdn/2756902383/246496585427?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）虽然在新视角合成方面取得了突破性进展，但由于使用 3D 高斯椭球体作为场景表示，在表面重建方面存在根本性局限——3D 高斯沿射线方向的体积积分使得几何形状模糊，难以精确恢复场景表面。本文提出 2D Gaussian Splatting（2DGS），将 3D 高斯折叠（collapse）为 2D 定向圆盘（oriented disks），从根本上消除了沿射线方向的模糊，使每个高斯基元精确贴合场景表面。在渲染方面，2DGS 利用基于射线-面片交集的精确光栅化方法，将 2D 高斯投影到图像平面并沿射线进行面积积分，实现高质量的 alpha 混合。为解决高斯表示在表面重建中固有的精度问题，作者引入两个关键正则化项：深度畸变损失（depth distortion loss）通过惩罚光线穿过高斯前后距离的差异，使高斯紧密集中在表面附近；法线一致性损失（normal consistency loss）强制相邻高斯基元的法线方向一致，确保表面平滑连续。在 DTU 和 Tanks & Temples 数据集上的实验表明，2DGS 同时实现了 SOTA 级别的新视角合成质量和表面重建精度，在 Chamfer 距离和 F-score 等几何指标上大幅超越 3DGS，并媲美甚至超越专门设计的神经隐式表面重建方法（如 NeuS、VolSDF），同时保持了 3DGS 的高效训练和实时渲染优势。

**亮点**：

1. **将 3D 高斯折叠为 2D 定向圆盘，从表示层面消除表面重建的根本性模糊**：3DGS 的核心局限在于 3D 高斯椭球沿射线方向存在体积扩展，导致表面位置无法精确确定。2DGS 创造性地将 3D 高斯折叠为 2D 定向圆盘，从根本上消除了沿射线方向的模糊，使每个高斯基元精确贴合场景表面。这一表示层面的变革使得 2DGS 能够直接从高斯场中提取高质量网格，无需额外的隐式表面转换，大幅简化了表面重建流程
2. **深度畸变与法线一致性双正则化，弥合辐射场渲染与几何重建的鸿沟**：2DGS 引入两个关键正则化项——深度畸变损失迫使光线穿过的高斯在深度上集中分布，消除表面附近的"厚度"模糊；法线一致性损失强制相邻高斯基元的法线方向一致，确保重建表面的平滑性和连续性。这两个正则化项巧妙地将渲染优化目标与几何约束对齐，使模型在追求视觉质量的同时自然产生几何精确的表面表示，解决了辐射场方法"渲染好但几何差"的长期痛点
3. **同时实现 SOTA 渲染与表面重建，超越神经隐式方法且保持高效优势**：在 DTU 和 Tanks & Temples 基准上，2DGS 在新视角合成（PSNR/SSIM/LPIPS）和表面重建（Chamfer 距离/F-score）两方面均达到 SOTA 水平，几何精度大幅超越 3DGS 并媲美甚至超越 NeuS、VolSDF 等专门设计的神经隐式表面重建方法，同时保持了 3DGS 的高效训练和实时渲染优势。2DGS 开创的"2D 高斯表面重建"范式直接催生了 GOF、SuGaR、PGSR 等大量后续工作，成为 3DGS 表面重建领域的奠基性方法

### 2026-07-16｜DreamGaussian: Generative Gaussian Splatting for Efficient 3D Content Creation（生成式高斯泼溅：高效三维内容创作）

**DreamGaussian: Generative Gaussian Splatting for Efficient 3D Content Creation**
**DreamGaussian：生成式高斯泼溅：高效三维内容创作**

**方向**：三维生成（3D Generation）　**来源**：ICLR 2024（Oral）　**机构**：北京大学 × 南洋理工大学 S-Lab × 百度

- **作者**：Jiaxiang Tang, Jiawei Ren, Hang Zhou, Ziwei Liu, Gang Zeng
- **链接**：[https://arxiv.org/abs/2309.16653](https://arxiv.org/abs/2309.16653) | 项目页：[dreamgaussian.github.io](https://dreamgaussian.github.io/) | 代码：[github.com/dreamgaussian/dreamgaussian](https://github.com/dreamgaussian/dreamgaussian)

![DreamGaussian teaser: 生成式高斯泼溅高效三维内容生成](https://km.sankuai.com/api/file/cdn/2756902383/246691120234?contentType=0&isNewContent=false)

**核心内容**：3D 内容生成领域近年来取得了显著进展，但大多数方法基于优化策略（如 Score Distillation Sampling, SDS），每样本优化耗时数十分钟甚至数小时，严重限制了实际应用。DreamGaussian 提出了一种全新的生成式高斯泼溅框架，将 3D Gaussian Splatting 与 SDS 相结合，实现了高效且高质量的 3D 内容生成。其核心设计是将 3D 高斯作为生成表示，通过逐步稠密化（progressive densification）而非 NeRF 中的占用剪枝（occupancy pruning）来加速收敛——实验表明 3DGS 的逐步稠密化在生成任务中收敛速度显著更快。为了进一步提升纹理质量并支持下游应用，作者设计了高效的网格提取与纹理精化算法，将 3D 高斯转换为带纹理的网格，并在 UV 空间中进行精化微调。实验证明，DreamGaussian 仅需约 2 分钟即可从单张图像生成高质量纹理网格，相比现有方法加速约 10 倍。

**亮点**：

1. **首次将 3D Gaussian Splatting 引入 3D 生成领域，实现 10 倍级加速**：DreamGaussian 是首个将 3DGS 作为生成表示的 3D 内容生成框架，通过 3D 高斯逐步稠密化替代 NeRF 的占用剪枝，在生成任务中收敛速度显著提升。相比基于 NeRF 的 SDS 方法（如 DreamFusion），DreamGaussian 将单图像到 3D 的生成时间从数小时压缩至约 2 分钟，加速约 10 倍，同时保持竞争性生成质量，为 3D 内容生成的实用化奠定了重要基础
2. **生成式高斯表示与网格提取精化流水线，兼顾效率与下游可用性**：DreamGaussian 不仅是"快速生成"，更提供了完整的 3D 资产生产流水线——从生成式 3D 高斯表示到带纹理网格的转换与 UV 空间精化。相比 NeRF 隐式表示难以直接导出，3DGS 的显式表示天然支持高效的网格提取，配合 UV 空间纹理精化算法，生成的 3D 资产可直接用于游戏、AR/VR 等下游应用，解决了"生成快但不可用"的痛点
3. **ICLR 2024 Oral 认可，开创 3DGS 生成范式并催生大量后续工作**：DreamGaussian 获得 ICLR 2024 Oral 认可，是 3D 生成领域的重要里程碑。其开创的"生成式高斯泼溅"范式直接启发了后续大量工作（如 GaussianDreamer、LGM、TRELLIS、Turbo3D 等），将 3DGS 从静态场景重建拓展到动态内容生成领域，对"3D 生成"方向产生了深远影响

### 2026-07-20｜VGGT-Ω: Visual Geometry Grounded Transformer Omega（VGGT-Ω：视觉几何基础大模型）

**VGGT-Ω: Visual Geometry Grounded Transformer Omega**
**VGGT-Ω：视觉几何基础大模型**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2026（Oral / Best Paper Finalist）　**机构**：Visual Geometry Group, University of Oxford × Meta AI

- **作者**：Jianyuan Wang, Minghao Chen, Shangzhan Zhang, Nikita Karaev, Johannes Schönberger, Patrick Labatut, Piotr Bojanowski, David Novotny, Andrea Vedaldi, Christian Rupprecht
- **链接**：[https://arxiv.org/abs/2605.15195](https://arxiv.org/abs/2605.15195) | 项目页：[vggt-omega.github.io](https://vggt-omega.github.io/) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_VGGT-ohm_CVPR_2026_paper.html)

![VGGT-Ω teaser](https://km.sankuai.com/api/file/cdn/2756902383/247164494149?contentType=0&isNewContent=false)

**核心内容**：近期前馈重建模型（如 VGGT）已证明可与传统基于优化的重建方法竞争，同时为其他任务提供几何感知特征。本文证明这些模型的质量随模型规模与数据规模可预测地增长——首次揭示前馈三维重建领域存在类似大语言模型的 Scaling Law。为此，作者引入 VGGT-Ω，在静态与动态场景重建的准确性、效率和通用性上实现了大幅提升。为支持前所未有的训练规模，论文引入了三大创新：一是架构改进——通过使用单头多任务监督的密集预测头替代多头架构，移除昂贵的高分辨率卷积层，将训练显存降低至前作 VGGT 的约 30%；二是寄存器注意力机制（Register Attention）——将场景信息聚合到紧凑的寄存器表示中，并限制帧间信息交换仅通过寄存器进行，部分替代全局注意力，从而支持 15 倍于先前工作的监督数据量；三是自监督学习协议与动态场景数据流水线——构建高质量动态场景标注流水线，并采用 DINO 式自监督蒸馏充分利用大规模无标注视频数据。VGGT-Ω 将模型从 0.2B 参数扩展至 10B 参数，在静态和动态场景重建的六大基准上全面刷新 SOTA，例如在 Sintel 相机估计精度上较前作最佳提升了 77%（AUC@3° 从 22.5 提升至 40.0）。此外，论文还展示了学习到的寄存器表示能够增强视觉语言动作（VLA）模型，并支持与语言的对齐，表明三维重建可作为空间理解的强大且可扩展的代理任务。

**亮点**：

1. **首次证明前馈三维重建模型存在类似大语言模型的 Scaling Law，模型与数据规模可预测地提升重建精度**：VGGT-Ω 是首个系统性地将前馈三维重建模型"做大做强"的工作。实验表明，当模型规模从 0.5B 增长至 10B、数据规模从 2K 增长至 2M 序列时，3D 点云误差持续下降（图 1），呈现出清晰的幂律缩放关系。这一发现为三维视觉基础模型的未来发展指明了方向——与 LLM 领域类似，更大的模型和更多的数据将带来持续且可预测的精度提升，前馈重建从此具备与 SfM 等传统方法一较高下的数据驱动扩展能力
2. **通过寄存器注意力与架构简化将训练显存降低至前作的约 30%，支持 15 倍数据量与 10B 参数模型训练**：VGGT-Ω 对 VGGT 架构进行了系统性精简——使用单头多任务监督的密集预测头替代多头架构，移除高分辨率卷积层；引入寄存器注意力机制（Register Attention）将帧间信息交换限制在紧凑的寄存器表示中，部分替代昂贵的全局注意力。这些改进使训练显存降至前作的约 30%，从而支持 15 倍于先前工作的监督数据量和 10B 参数模型的训练。这是前馈重建领域首次实现如此大规模的数据与模型扩展
3. **将前馈重建从静态场景扩展到动态场景，Sintel 相机估计精度提升 77%，并展示重建特征对 VLA 和语言对齐的增强能力**：VGGT-Ω 构建了支持动态场景的高质量数据标注流水线，使前馈重建首次在动态场景上取得强结果。在 Sintel 相机估计基准上，AUC@3° 从 VGGT 的 22.5 大幅提升至 40.0（提升 77%）。论文进一步展示了学习到的寄存器表示能够有效增强视觉语言动作（VLA）模型，并支持与语言的对齐，表明三维重建不仅是计算机视觉的核心任务，更是通往空间理解通用智能的重要代理任务。该论文入选 CVPR 2026 Oral 并获最佳论文候选

### 2026-07-21｜GSPrior: 3D Gaussian Splatting with Self-Constrained Priors for High Fidelity Surface Reconstruction（基于自约束先验的高保真表面三维高斯泼溅重建）

**3D Gaussian Splatting with Self-Constrained Priors for High Fidelity Surface Reconstruction**
**基于自约束先验的高保真表面三维高斯泼溅重建**

**方向**：3D Gaussian Splatting 表面重建　**来源**：CVPR 2026　**机构**：清华大学 × 韦恩州立大学

- **作者**：Takeshi Noda, Yu-Shen Liu, Zhizhong Han
- **链接**：[https://arxiv.org/abs/2603.19682](https://arxiv.org/abs/2603.19682) | 项目页：[takeshie.github.io/GSPrior](https://takeshie.github.io/GSPrior/) | 代码：[github.com/takeshie/GSPrior](https://github.com/takeshie/GSPrior)

![GSPrior 方法概览图](https://km.sankuai.com/api/file/cdn/2756902383/247397319747?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）虽然在渲染质量和速度上优于 NeRF，但在恢复高保真表面方面仍有提升空间。本文提出自约束先验（Self-Constrained Prior）来约束 3D 高斯的学习，以实现更精确的深度渲染。该先验源自一个 TSDF 网格，通过融合当前 3D 高斯渲染的深度图获得。先验度量估计表面周围的距离场，提供一个以表面为中心的"带"（band），对 3D 高斯施加更具体的约束：移除带外高斯、将高斯移近表面、以及以几何感知方式鼓励更大或更小的不透明度。更重要的是，该先验可定期由最新的深度图像更新（通常更准确和完整），并逐步缩窄带宽以收紧约束。在 NeRF-Synthetic、DTU、Tanks & Temples 和 MIP-NeRF 360 等广泛使用的基准上，该方法在表面重建质量上全面超越了现有 SOTA 方法。

**亮点**：

1. **自约束 TSDF 先验实现无外部监督的几何约束**：首次利用 3D 高斯自身渲染的深度图融合构建 TSDF 距离场作为自约束先验，无需任何外部几何监督信号。通过"带"约束机制（移除带外高斯、向表面移动高斯、几何感知不透明度调节）系统性地引导高斯基元贴合真实表面，将辐射场优化与几何重建目标自然对齐
2. **渐进式带宽收缩与定期更新保证稳定收敛**：先验随训练进程定期更新（基于不断精化的深度渲染结果），并渐进缩窄带宽，使几何约束从粗到细逐步收紧。这一设计避免了过早强约束导致的优化停滞，实现了从粗略几何到高保真表面的稳定、渐进式收敛
3. **多个主流基准上全面达到 SOTA 表面重建质量**：在 NeRF-Synthetic、DTU、Tanks & Temples 和 MIP-NeRF 360 四大基准上，GSPrior 在 Chamfer 距离、F-score 等几何指标上全面超越现有 3DGS 表面重建方法，同时保持竞争力的新视角合成质量，代码已开源

### 2026-07-22｜Dynamic Visual SLAM using a General 3D Prior（使用通用三维先验的动态视觉SLAM / Pi3MOS-SLAM）

**Dynamic Visual SLAM using a General 3D Prior**
**使用通用三维先验的动态视觉SLAM / Pi****^3^****MOS-SLAM**

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2026　**机构**：University of Bonn（波恩大学，Photogrammetry & Robotics Lab）

- **作者**：Xingguang Zhong, Liren Jin, Marija Popović, Jens Behley, Cyrill Stachniss
- **链接**：[https://arxiv.org/abs/2512.06868](https://arxiv.org/abs/2512.06868) | 代码：[github.com/PRBonn/Pi3MOS-SLAM](https://github.com/PRBonn/Pi3MOS-SLAM) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhong_Dynamic_Visual_SLAM_using_a_General_3D_Prior_CVPR_2026_paper.html)

**核心内容**：可靠的增量式相机位姿估计与三维重建是机器人、交互式可视化和增强现实等应用的关键技术基础。然而在动态自然环境中，场景动态会严重损害相机位姿估计的准确性，使在线 SLAM 面临极大挑战。本文提出一种新颖的单目视觉 SLAM 系统 Pi³MOS-SLAM，能够在动态场景中鲁棒地估计相机位姿。其核心创新在于利用两类方法的互补优势：基于几何面片（patch-based）的在线束调整（Bundle Adjustment）的鲁棒局部优化能力，以及近期前馈重建模型（feed-forward reconstruction models，如 DUSt3R/MASt3R 等视觉几何基础模型）隐含的场景理解与 3D 感知能力。具体而言，作者提出利用前馈重建模型精确过滤动态区域——模型在预测稠密深度时天然对动态物体敏感，通过将其深度预测与 BA 估计的面片进行尺度对齐，即可在不依赖任何类别先验或语义分割网络的情况下鲁棒识别和去除动态干扰。同时，前馈模型的深度预测还被用于增强面片视觉 SLAM 的鲁棒性。在多个任务上的广泛实验表明，该方法在动态场景中的位姿估计与三维重建性能显著超越了现有 SOTA 方法。

**亮点**：

1. **前馈重建模型作为通用三维先验：首次在 SLAM 中系统性利用几何基础模型的"暗知识"处理动态场景**：传统动态 SLAM 依赖语义分割网络或运动分割器识别动态物体，需要额外的类别标注和训练数据。Pi³MOS-SLAM 独辟蹊径——直接利用前馈重建模型（DUSt3R/MASt3R 等）在预测稠密深度时天然对动态物体的敏感性，通过将深度预测与 BA 面片进行尺度对齐，无需任何类别先验即可精确过滤动态区域。这一设计揭示了一个重要启示：大规模预训练的前馈重建模型已经隐式编码了对场景运动的理解，可作为强大的通用三维先验直接赋能 SLAM 系统
2. **几何 BA 与前馈重建的互补融合：在线优化与预训练模型的协同增效**：论文巧妙地将两类方法互补结合——基于面片的在线 BA 提供局部几何一致性和实时位姿估计，前馈重建模型则提供全局稠密深度预测和动态区域识别能力。两者的连接点是"尺度对齐"：BA 面片估计的深度虽然稀疏但尺度一致，前馈模型的深度虽然稠密但存在跨帧尺度模糊；通过最小化两者的尺度差异，系统同时获得了稠密深度和尺度一致性。这种互补融合范式为 SLAM 领域提供了一种新的方法论框架
3. **CVPR 2026 录用，PRBonn 团队出品，代码完全开源**：该工作来自 SLAM 领域顶级研究组——波恩大学摄影测量与机器人实验室（Cyrill Stachniss 组），被 CVPR 2026 正式录用，代码已在 GitHub 完全开源（基于 MASt3R 和 DROID-SLAM 构建）。在多个动态场景基准上的实验表明，该方法在相机位姿估计精度和三维重建质量方面均显著超越现有单目 SLAM SOTA，特别在动态物体占比高的场景中优势更为突出

### 2026-07-23｜LiDAR Prompted Spatio-Temporal Multi-View Stereo for Autonomous Driving（激光雷达提示的时空多视图立体网络 / DriveMVS）

**LiDAR Prompted Spatio-Temporal Multi-View Stereo for Autonomous Driving**
**激光雷达提示的时空多视图立体网络 / DriveMVS**

**方向**：多视图立体重建（MVS）　**来源**：CVPR 2026　**机构**：CaiNiao Inc.（菜鸟网络）× Alibaba Group（阿里巴巴集团）× Harbin Institute of Technology（哈尔滨工业大学）

- **作者**：Qihao Sun, Jiarun Liu, Ziqian Ni, Jianyun Xu, Tao Xie, Lijun Zhao, Ruifeng Li, Sheng Yang
- **链接**：[https://arxiv.org/abs/2603.03765](https://arxiv.org/abs/2603.03765) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_LiDAR_Prompted_Spatio-Temporal_Multi-View_Stereo_for_Autonomous_Driving_CVPR_2026_paper.html)

![DriveMVS 方法概览图：LiDAR 提示的时空多视图立体网络架构](https://km.sankuai.com/api/file/cdn/2756902383/247796825939?contentType=0&isNewContent=false)

**核心内容**：精确的度量级深度估计对于自动驾驶感知与仿真至关重要，但现有方法在度量精度、多视图一致性、时序稳定性和跨域泛化能力之间难以取得平衡。本文提出 DriveMVS，一种新颖的多视图立体（MVS）框架，通过两项关键洞察调和这些相互竞争的目标：（1）稀疏但度量精确的激光雷达（LiDAR）观测可作为几何提示，以绝对尺度锚定深度估计；（2）多种线索的深度融合对于消歧和增强鲁棒性至关重要，同时时空解码器确保跨帧一致性。基于这些原则，DriveMVS 以两种方式嵌入 LiDAR 提示：一是作为硬几何先验锚定代价体积（cost volume）的绝对尺度；二是作为软特征指导，通过三线索融合器（Triple-Cue Combiner）与单目线索和几何线索深度融合。在时序一致性方面，DriveMVS 采用时空解码器，联合利用来自 MVS 代价体积的几何线索和来自相邻帧的时间上下文。实验表明，DriveMVS 在多个基准上达到 SOTA 性能，在度量精度、时序稳定性和零样本跨域迁移方面均表现卓越，展示了其在可扩展、可靠的自动驾驶系统中的实用价值。

**亮点**：

1. **LiDAR 作为几何提示双重嵌入：以绝对尺度锚定深度估计，突破传统 MVS 尺度模糊瓶颈**：现有 MVS 方法依赖多视图光度一致性进行深度估计，但无法恢复绝对尺度；单目深度估计虽能处理弱纹理区域，却存在尺度不一致问题。DriveMVS 创新性地将稀疏但度量精确的 LiDAR 观测以两种方式嵌入 MVS 流程——作为硬几何先验直接锚定代价体积的绝对尺度，作为软特征指导通过三线索融合器与单目/几何线索深度融合。这一设计使 DriveMVS 在保持 MVS 几何精度的同时获得了绝对尺度感知能力，在自动驾驶等对度量精度要求极高的场景中具有重要价值
2. **三线索融合器实现单目、度量与几何线索的深度协同，系统性地提升困难区域重建质量**：DriveMVS 提出 Triple-Cue Combiner，通过 Mask Transformer 架构将单目线索（来自 DINOv2）、度量线索（来自 LiDAR 提示编码器）和代价体积线索（来自 MVS cost volume）进行跨线索融合。单目线索提供丰富的语义和纹理信息，度量线索提供稀疏但精确的绝对尺度锚点，几何线索提供多视图一致性的稠密约束——三者的协同使模型在弱纹理、重复纹理、远距离区域等传统 MVS 失效场景中仍能稳健估计深度，显著提升了重建的完整性和鲁棒性
3. **时空解码器保障跨帧时序一致性，零样本跨域泛化能力突出**：DriveMVS 的时空解码器联合利用当前帧 MVS 代价体积的几何线索与相邻帧的时间上下文，通过显式建模时序依赖关系消除深度估计的帧间闪烁，确保输出深度图在时序上平滑一致。实验表明，DriveMVS 不仅在域内基准上达到 SOTA，更在零样本跨域迁移设置下（如从 KITTI 迁移到 nuScenes）显著优于现有方法，展示了其作为可扩展自动驾驶深度感知系统的实用潜力

### 2026-07-24｜Eulerian Gaussian Splatting using Hashed Probability Pyramids（基于哈希概率金字塔的欧拉高斯泼溅）

**Eulerian Gaussian Splatting using Hashed Probability Pyramids**
**基于哈希概率金字塔的欧拉高斯泼溅**

**方向**：3DGS 渲染加速与结构优化　**来源**：CVPR 2026　**机构**：Brown University / MIT

- **作者**：Mia Gaia Polansky, George Kopanas, Stephan Garbin, Todd Zickler, Dor Verbin
- **链接**：[https://arxiv.org/abs/2605.29136](https://arxiv.org/abs/2605.29136)

![Eulerian GS 概率密度优化框架图](https://km.sankuai.com/api/file/cdn/2756902383/247991914585?contentType=0&isNewContent=false)

**核心内容**：提出 Eulerian Gaussian Splatting (EGS)，一种基于概率的 splat 辐射场框架，保留 3D Gaussian Splatting 的快速光栅化和测试时效率，同时将启发式高斯基元操作（如手动调整的增密/剪枝）替换为基于梯度的体积概率密度优化。核心创新在于将高斯基元位置重新诠释为从可学习的持续密度场中采样的随机变量，而非直接操作离散基元。使用一种新颖的内存高效多尺度分层网格（Hashed Probability Pyramids）来实现该可学习密度场，支持端到端的梯度优化。推导出基于控制变量（control variates）的无偏梯度估计器以显著降低方差，使基于密度的优化稳定可行。通过允许概率质量自动流向损失函数需求的位置，该框架消除了脆弱先验并自然地探索体积空间，在 mip-NeRF 360 上实现 SOTA 重建质量，同时保持 3DGS 级别的渲染速度。

**亮点**：

1. **欧拉视角的概率密度优化范式：**颠覆传统 3DGS 对离散高斯基元的直接操作，将基元位置重新诠释为从可学习密度场中采样的随机变量，用连续梯度优化彻底替代启发式增密/剪枝策略，消除脆弱先验，开创了 3DGS 优化的新范式
2. **控制变量梯度估计器与哈希概率金字塔：**推导出无偏且低方差的梯度估计器使基于密度的优化稳定可行；提出内存高效的多尺度分层网格（Hashed Probability Pyramids）实现可学习密度场，支持端到端优化
3. **质量与效率双赢：**在 mip-NeRF 360 上实现 SOTA 重建质量，同时保持 3DGS 级别的实时渲染速度，证明概率密度优化路线在质量和效率上的双重优势

### 2026-07-27｜Speed3R: Sparse Feed-forward 3D Reconstruction Models（稀疏前馈三维重建模型）

**Speed3R: Sparse Feed-forward 3D Reconstruction Models**
**稀疏前馈三维重建模型**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2026 Findings　**机构**：The University of Hong Kong（香港大学）

- **作者**：Weining Ren, Xiao Tan, Kai Han
- **链接**：[https://arxiv.org/abs/2603.08055](https://arxiv.org/abs/2603.08055) | 项目页：[visual-ai.github.io/speed3r](https://visual-ai.github.io/speed3r/) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026F/papers/Ren_Speed3R_Sparse_Feed-forward_3D_Reconstruction_Models_CVPRF_2026_paper.html)

![Speed3R teaser figure](https://km.sankuai.com/api/file/cdn/2756902383/248266407241?contentType=0&isNewContent=false)

**核心内容**：近期前馈三维重建模型（如 VGGT、Fast3R 等）通过单次前向传播联合推断稠密几何与相机位姿，显著加速了三维重建流程。然而，这些模型依赖稠密注意力机制，其二次复杂度在视图数量增加时造成严重的计算瓶颈，极大限制了大规模场景（如千视图序列）的推理速度。本文提出 Speed3R，一种受经典 Structure-from-Motion 核心思想启发的端到端可训练稀疏前馈重建模型。Speed3R 的核心创新在于双分支注意力机制：压缩分支（Compression Branch）通过空间下采样构建粗略的全局上下文先验，选择分支（Selection Branch）则基于 Top-k 机制仅对最具信息量的图像 token 执行精细注意力计算。这种"先粗筛后细选"的策略模拟了传统关键点匹配的效率，将1000视图序列的推理速度提升12.4倍，同时以可控的精度 trade-off 保持高质量几何重建。Speed3R 具有极强的通用性，可直接作为即插即用模块替换 VGGT、π³ 等主流前馈重建骨干中的全局注意力层，在标准基准上验证了其在大幅降低计算成本的同时维持高重建质量的能力。

**亮点**：

1. **双分支稀疏注意力机制模拟经典 SfM 效率，1000视图推理加速12.4倍**：Speed3R 首次将"稀疏关键点足以支撑鲁棒位姿估计"的经典 SfM 思想引入前馈 Transformer。通过压缩分支构建粗略上下文、选择分支基于 Top-k 对关键 token 精细计算，将全局注意力的二次复杂度大幅削减。在1000视图序列上实现12.4倍推理加速，且几何精度损失极小，为大尺度场景实时重建开辟了可行路径
2. **即插即用适配主流前馈重建骨干（VGGT/π³等），通用性强无需重新训练**：Speed3R 的稀疏注意力模块可直接替换现有前馈模型中的全局注意力层，无需修改骨干网络架构或重新训练整个模型。作者在 VGGT 和 π³ 两大主流前馈重建骨干上验证了这一点，均实现了显著加速与相近精度，证明该稀疏化策略具有广泛的适用性和实用价值
3. **端到端可训练，无需后处理优化，保持前馈模型的核心优势**：与部分需要测试时优化或迭代 refine 的方法不同，Speed3R 完全保持前馈（feed-forward）特性——单次前向传播即可完成相机参数与稠密深度的联合预测。这使得它在继承前馈模型速度优势的同时，通过稀疏化进一步突破了计算瓶颈，是向"高效通用三维视觉模型"迈进的重要一步

### 2026-07-28｜DiffusionGS: Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction（将高斯泼溅嵌入扩散去噪器：快速可扩展的单阶段图像到三维生成与重建）

**Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction**
**将高斯泼溅嵌入扩散去噪器：快速可扩展的单阶段图像到三维生成与重建**

**方向**：三维生成（3D Generation）　**来源**：ICCV 2025　**机构**：Johns Hopkins University × Adobe Research × HKUST × Shanghai Jiao Tong University

- **作者**：Yuanhao Cai, He Zhang, Kai Zhang, Yixun Liang, Mengwei Ren, Fujun Luan, Qing Liu, Soo Ye Kim, Jianming Zhang, Zhifei Zhang, Yuqian Zhou, Yulun Zhang, Xiaokang Yang, Zhe Lin, Alan Yuille
- **链接**：[https://arxiv.org/abs/2411.14384](https://arxiv.org/abs/2411.14384) | 项目页：[caiyuanhao1998.github.io/project/DiffusionGS](https://caiyuanhao1998.github.io/project/DiffusionGS/) | CVF 页面：[ICCV 2025](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)

![DiffusionGS 单视图物体生成与场景重建结果](https://km.sankuai.com/api/file/cdn/2756902383/248495632119?contentType=0&isNewContent=false)

**核心内容**：现有前馈式图像到三维（Image-to-3D）方法主要依赖二维多视图扩散模型，无法保证三维一致性，在改变提示视图方向时容易崩溃，且主要局限于物体级生成。本文提出 DiffusionGS，一种新型单阶段三维扩散模型，用于从单视图图像进行物体生成与场景重建。DiffusionGS 在扩散过程的每个时间步直接输出三维高斯点云，通过像素对齐的高斯基元预测强制视图一致性，使模型能够鲁棒处理任意方向的提示视图，突破了物体级生成的局限。此外，为提升模型的泛化能力，作者设计了场景-物体混合训练策略，通过控制选中视图分布、相机条件、高斯点云和成像深度域的差异，从物体和场景数据中联合学习通用先验。作者还提出参考点普吕克坐标（Reference-Point Plücker Coordinates, RPPC），编码每条射线上最接近世界坐标系原点的点，帮助模型更好地感知相对深度和三维几何。实验表明，DiffusionGS 在物体和场景生成上分别以 2.20 dB/23.25 和 1.34 dB/19.16 的 PSNR/FID 提升 SOTA，无需深度估计器，且在 A100 GPU 上仅需约 6 秒推理，速度提升 5 倍以上。

**亮点**：

1. **单阶段三维扩散模型直接输出高斯点云，从根本保证视图一致性**：现有 Image-to-3D 方法普遍采用两阶段流程（二维多视图扩散 → 三维重建），无法在扩散过程中约束三维一致性，在提示视图方向变化时容易生成崩溃。DiffusionGS 创新性地将三维高斯泼溅嵌入扩散去噪器，在每个时间步直接预测多视图像素对齐的高斯基元，天然保证生成内容的视角一致性，同时支持任意方向的提示视图输入，突破了以往方法仅能处理物体中心视角的局限
2. **场景-物体混合训练策略与 RPPC 相机条件，突破物体级生成瓶颈**：现有方法主要使用物体中心数据集训练，泛化能力有限，场景级生成能力不足。DiffusionGS 通过混合训练策略控制视图分布、相机条件、高斯点云和成像深度的域差异，从物体和场景数据中联合学习通用几何与纹理先验。配合新设计的参考点普吕克坐标（RPPC）编码每条射线上最接近世界坐标系原点的点，帮助模型更好地感知深度和三维几何，实现了从物体到场景的统一泛化
3. **SOTA 性能与 5 倍以上速度提升，物体与场景双基准全面领先**：DiffusionGS 在物体生成上 PSNR/FID 分别提升 2.20 dB/23.25，在场景重建上提升 1.34 dB/19.16，全面超越现有 SOTA 方法，且无需使用二维扩散先验或深度估计器。在 A100 GPU 上仅需约 6 秒推理，速度提升 5 倍以上。该方法同时支持物体级生成和场景级重建，为 Image-to-3D 领域提供了一种统一的单阶段解决方案

### 2026-07-29｜DroneSplat: 3D Gaussian Splatting for Robust 3D Reconstruction from In-the-Wild Drone Imagery（野外无人机影像的鲁棒三维高斯泼溅重建）

**DroneSplat: 3D Gaussian Splatting for Robust 3D Reconstruction from In-the-Wild Drone Imagery**
**野外无人机影像的鲁棒三维高斯泼溅重建**

**方向**：3D Gaussian Splatting（场景鲁棒性）　**来源**：CVPR 2025　**机构**：Beijing Institute of Technology × Hangzhou Dianzi University

- **作者**：Jiadong Tang, Yu Gao, Dianyi Yang, Liqi Yan, Yufeng Yue, Yi Yang
- **链接**：[https://arxiv.org/abs/2503.16964](https://arxiv.org/abs/2503.16964) | 项目页：[bityia.github.io/DroneSplat](https://bityia.github.io/DroneSplat/) | 代码：[github.com/BITyia/DroneSplat](https://github.com/BITyia/DroneSplat) | CVF 页面：[CVPR 2025](https://openaccess.thecvf.com/content/CVPR2025/html/Tang_DroneSplat_3D_Gaussian_Splatting_for_Robust_3D_Reconstruction_from_In-the-Wild_CVPR_2025_paper.html)

![DroneSplat 野外无人机影像鲁棒三维重建框架](https://km.sankuai.com/api/file/cdn/2756902383/248681999626?contentType=0&isNewContent=false)

**核心内容**：无人机凭借出色的机动性已成为野外场景三维重建的重要工具。然而，野外环境中的动态干扰物（如行人、车辆、植被晃动）挑战了辐射场方法的静态场景假设，而有限的视角覆盖则阻碍了对场景底层几何的精确捕捉。本文提出 DroneSplat，一个专为野外无人机影像设计的鲁棒三维高斯泼溅重建框架。DroneSplat 通过两方面的创新应对上述挑战：首先，在动态干扰物消除方面，提出自适应局部-全局掩膜策略，将局部-全局分割启发式方法（基于 SAM2 的实例分割）与统计方法（基于像素方差的异常检测）相结合，自适应调整掩膜阈值，精确识别并消除静态场景中的动态干扰物；其次，在有限视角重建方面，通过多视图立体（MVS）预测进行几何感知点采样，并引入体素引导优化策略增强三维高斯泼溅，在有限视角约束下实现高质量渲染。为全面评估，作者提供了包含动态和静态场景的无人机三维重建数据集，涵盖 24 个场景。大量实验表明，DroneSplat 在处理野外无人机影像方面优于 3DGS 和 NeRF 基线方法。

**亮点**：

1. **自适应局部-全局掩膜策略，精确消除野外动态干扰物**：野外无人机影像中常包含行人、车辆、植被晃动等动态元素，这些干扰物违反了辐射场方法的静态场景假设，导致重建出现伪影和浮点。DroneSplat 创新性地将局部-全局分割启发式（基于 SAM2 的实例分割）与统计方法（基于像素方差的异常检测）相结合，自适应调整掩膜阈值——局部方法精确识别已知类别的动态对象，全局统计方法捕获未知类型的异常像素，两者互补实现全面的动态干扰物消除，显著提升了静态场景重建的纯净度
2. **MVS 几何感知点采样 + 体素引导优化，突破有限视角重建瓶颈**：无人机航拍通常面临视角稀疏和覆盖不均匀的问题，标准 3DGS 在有限视角下容易出现无约束优化，导致几何模糊和渲染退化。DroneSplat 通过多视图立体的深度预测进行几何感知的点云初始化，为高斯基元提供可靠的几何先验；同时引入体素引导优化策略，利用体素化的场景结构约束高斯基元的分布和增长方向，避免在视角缺失区域产生冗余或错误的基元。这一"几何先验引导 + 体素约束优化"的双重策略有效提升了有限视角下的重建质量
3. **提供 24 场景无人机三维重建数据集，全面超越 3DGS 与 NeRF 基线**：为弥补野外无人机三维重建评估数据的不足，作者构建了涵盖动态和静态场景的 24 场景数据集，包含多种飞行高度、视角和场景类型。在自建数据集及 NeRF On-the-go、UrbanScene3D 等公开基准上，DroneSplat 在渲染质量和几何重建精度上均优于 3DGS 和 NeRF 基线方法，验证了其在野外复杂条件下重建的有效性和鲁棒性。代码和数据集已开源，为无人机三维重建研究提供了重要的评测基础

### 2026-07-30｜OctGPT: Octree-based Multiscale Autoregressive Models for 3D Shape Generation（基于八叉树的多尺度自回归三维形状生成模型）

**OctGPT: Octree-based Multiscale Autoregressive Models for 3D Shape Generation**
**基于八叉树的多尺度自回归三维形状生成模型**

**方向**：三维生成（3D Generation）　**来源**：SIGGRAPH 2025　**机构**：Peking University（北京大学）· CFCS, School of Intelligence Science and Technology

- **作者**：Si-Tong Wei, Rui-Huan Wang, Chuan-Zhi Zhou, Baoquan Chen, Peng-Shuai Wang
- **链接**：[https://arxiv.org/abs/2504.09975](https://arxiv.org/abs/2504.09975) | 代码：[github.com/octree-nn/octgpt](https://github.com/octree-nn/octgpt) | ACM：[SIGGRAPH 2025](https://dl.acm.org/doi/abs/10.1145/3721238.3730601)

![OctGPT 多尺度八叉树自回归三维形状生成框架概览](https://km.sankuai.com/api/file/cdn/2756902383/248863006233?contentType=0&isNewContent=false)

**核心内容**：自回归模型在语言和图像等领域取得了巨大成功，但在三维形状生成领域，现有自回归方法的性能显著落后于扩散模型。本文提出 OctGPT，一种基于八叉树的多尺度自回归三维形状生成模型，大幅提升了自回归方法的效率与生成质量，性能媲美甚至超越 SOTA 扩散模型。OctGPT 的核心思想是将三维形状编码为序列化八叉树的紧凑多尺度二进制序列：粗糙几何结构由八叉树结构编码，精细几何细节由 VQVAE 生成的二进制 Token 表示，将三维形状变成适合自回归预测的层次化序列。为了高效处理长序列带来的计算挑战，作者设计了融合三维旋转位置编码（3D Rotary Positional Encoding）、尺度特定嵌入（Scale-Specific Embeddings）和 Token 并行生成策略的八叉树 Transformer 架构。这些创新使训练时间缩减 13 倍、生成速度提升 69 倍，仅需 4 张 NVIDIA 4090 GPU 即可在数天内训练 1024³ 分辨率的三维形状。OctGPT 支持文本、草图、图像等多种条件输入，可进行单物体生成和包含多物体的场景级合成，在无条件生成、类别条件生成及多条件生成任务上全面超越同类自回归方法，与 SOTA 扩散模型匹敌或更优。

**亮点**：

1. **八叉树序列化 + VQVAE 构建多尺度二进制序列，自回归三维生成首次超越扩散模型**：自回归模型在三维生成中长期落后于扩散模型，OctGPT 通过层次化八叉树编码实现了根本性突破：粗粒度的八叉树结构编码全局几何布局，细粒度的 VQVAE 二进制 Token 表示局部细节，将三维形状压缩为高度结构化的多尺度二进制序列。这一设计使自回归模型能够有效捕捉三维形状的层次化本质，在各项生成指标上首次实现自回归方法超越或匹敌扩散模型，为三维生成开辟了自回归新范式
2. **三维旋转位置编码 + Token 并行生成，13 倍训练加速与 69 倍生成加速**：面对八叉树序列化带来的长序列计算瓶颈（1024³ 分辨率对应数百万 Token），OctGPT 专门设计了三维旋转位置编码（3D RoPE）和尺度特定嵌入来增强 Transformer 对三维空间结构的学习能力，同时引入 Token 并行生成策略大幅减少自回归步数。这些架构创新使训练时间缩减 13 倍、生成速度提升 69 倍，仅需 4 张消费级 4090 GPU 即可在数天内训练高分辨率三维形状，大幅降低了三维生成模型的计算门槛
3. **多模态条件统一生成：文本/草图/图像输入，支持单物体与场景级合成**：OctGPT 展现了极强的通用性，在统一的八叉树自回归框架下同时支持文本描述、手绘草图和单张图像作为条件输入，生成高质量的三维形状。此外，通过八叉树的灵活组合，模型还能进行场景级多物体合成，突破了大多数三维生成方法仅支持单物体生成的限制。这种"一模型多任务"的泛化能力使 OctGPT 在实际应用中具有极高的灵活性和实用价值

### 2026-07-31｜Gaussian Splatting SLAM（单目高斯泼溅 SLAM）

**Gaussian Splatting SLAM**
**单目高斯泼溅 SLAM**

**方向**：SLAM / 实时三维重建　**来源**：CVPR 2024 Highlight & Best Demo Award　**机构**：Imperial College London（帝国理工学院）

- **作者**：Hidenobu Matsuki, Riku Murai, Paul H.J. Kelly, Andrew J. Davison
- **链接**：[https://arxiv.org/abs/2312.06741](https://arxiv.org/abs/2312.06741) | 代码：[github.com/muskie82/MonoGS](https://github.com/muskie82/MonoGS) | 项目页：[rmurai.co.uk/projects/GaussianSplattingSLAM](https://rmurai.co.uk/projects/GaussianSplattingSLAM/) | CVF 页面：[CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/html/Matsuki_Gaussian_Splatting_SLAM_CVPR_2024_paper.html)

![Gaussian Splatting SLAM 高斯重建可视化](https://km.sankuai.com/api/file/cdn/2756902383/249043654078?contentType=0&isNewContent=false)

**核心内容**：本文首次将 3D Gaussian Splatting 应用于单目 SLAM，提出了 Gaussian Splatting SLAM（又称 MonoGS），荣获 CVPR 2024 Highlight & Best Demo Award。该系统以 3D Gaussian 作为唯一场景表示，统一了跟踪、建图和高质量渲染。为突破原始 3DGS 依赖离线 SfM 精确位姿的局限，论文通过对 3D Gaussians 的直接优化来制定相机跟踪，实现了快速而稳健的跟踪，并具有广泛的收敛范围。利用 Gaussians 的显式性质，引入几何验证和正则化来处理增量三维密集重建中出现的模糊性。系统实时运行在 3fps，不仅在新视角合成和轨迹估计方面达到 SOTA，还能重建微小甚至透明的物体，为后续大量 3DGS-SLAM 工作奠定了重要基础。

**亮点**：

1. **首次将 3D Gaussian Splatting 引入单目 SLAM，以高斯作为唯一 3D 表示统一跟踪、建图与渲染**：Gaussian Splatting SLAM 是首个完全基于 3D Gaussian Splatting 的单目 SLAM 系统，打破了传统 SLAM 依赖点云、surfel 或隐式场表示的范式。通过将高斯椭球作为基本地图元素，系统同时获得了显式表示的可解释性和体积化表示的渲染能力，以同一组 3D Gaussians 统一支持相机跟踪、局部建图和高质量新视角合成，为后续 MonoGS、Gaussian-SLAM、SplaTAM 等大量 3DGS-SLAM 工作奠定了重要基础
2. **直接对 3D Gaussians 优化实现相机跟踪，无需离线 SfM 位姿，具有广泛的收敛 basin**：原始 3DGS 算法依赖离线 Structure from Motion 提供的精确相机位姿，无法直接用于在线 SLAM。本文创新性地将相机跟踪重新表述为针对 3D Gaussians 的直接优化问题，通过可微高斯光栅化计算位姿梯度，实现了快速而稳健的在线相机跟踪，收敛 basin 显著宽于传统特征匹配方法。该设计使系统能够在没有先验位姿的情况下，从单目视频流实时增量式重建三维场景
3. **利用显式高斯性质引入几何验证与正则化，能重建微小甚至透明物体，获 CVPR 2024 Highlight & Best Demo Award**：利用 3D Gaussians 的显式几何特性，论文引入了针对增量稠密重建的专用几何验证和正则化机制，有效处理在线建图过程中出现的深度模糊和几何不一致问题。得益于此，系统不仅能在大尺度场景上实现高质量重建，还能精确恢复微小物体（如眼镜框）甚至透明物体（如玻璃瓶）的几何结构，在 Replica、TUM RGB-D 等基准上的新视角合成和轨迹估计均达到 SOTA，并荣获 CVPR 2024 Highlight 与最佳演示奖

### 2026-08-03｜D4RT: Dynamic 4D Reconstruction and Tracking（动态4D重建与追踪）

**D4RT: Dynamic 4D Reconstruction and Tracking**
**动态4D重建与追踪（D4RT）**

**方向**：动态场景重建 / 视觉几何基础模型　**来源**：CVPR 2026 Best Paper　**机构**：Google DeepMind · UCL · Oxford

- **作者**：Chuhan Zhang, Guillaume Le Moing, Skanda Koppula, Ignacio Rocco, Liliane Momeni, Junyu Xie, Shuyang Sun, Rahul Sukthankar, Joëlle K. Barral, Raia Hadsell, Zoubin Ghahramani, Andrew Zisserman, Junlin Zhang, Mehdi S. M. Sajjadi
- **链接**：[https://arxiv.org/abs/2512.08924](https://arxiv.org/abs/2512.08924) | 项目页：[d4rt-paper.github.io](https://d4rt-paper.github.io/) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_Efficiently_Reconstructing_Dynamic_Scenes_One_D4RT_at_a_Time_CVPR_2026_paper.html)

![D4RT 动态4D重建统一查询框架示意图](https://km.sankuai.com/api/file/cdn/2756902383/249310188517?contentType=0&isNewContent=false)

**核心内容**：D4RT 是 Google DeepMind、UCL 和牛津大学联合团队提出的 CVPR 2026 最佳论文，一个简单却极具扩展性的前馈 Transformer 模型，专为视频动态 4D 场景重建与追踪而设计。传统 4D 重建方案要么依赖 COLMAP/SfM/MVS 等传统多视图几何方法（仅适用于静态场景），要么采用 DUSt3R、VGGT 等深度学习模型但存在架构碎片化、动态效果差、计算冗余等问题。D4RT 的核心创新是一种新颖的五元组按需查询机制：模型将视频编码为紧凑的隐式场景表征，解码接口允许独立且灵活地查询任意像素在任意时刻、任意参考相机坐标系下的 3D 位置。这种"查询即服务"的设计彻底摆脱了对密集逐帧解码和多个任务专属解码器的依赖，使模型在单一统一架构中同时输出点云、像素轨迹、深度图和内外参相机参数。D4RT 训练与推理均极为高效轻量，在广泛的 4D 重建任务上全面超越先前方法，为动态场景理解、自动驾驶和实时三维感知开辟了全新路径。

**亮点**：

1. **统一查询接口替代碎片化多任务解码器，单一前馈网络端到端解决 4D 重建全链路**：D4RT 摒弃了传统 4D 重建中"为每个任务配备专属解码器"的碎片化架构，创新性地提出五元组按需查询机制（query = {帧ID, 像素坐标, 目标时刻, 目标相机, 输出类型}）。通过将视频编码为统一的隐式场景表征，解码器可以独立查询任意点在任意时空位置的几何信息，无需密集逐帧解码。这种设计使 D4RT 能以单一模型、单一接口同时输出点云、点轨迹、深度图和相机参数，架构极其简洁优雅，推理效率显著提升，在多个 4D 重建基准上全面刷新 SOTA
2. **轻量高效，训练与推理成本远低于同类方法，具备良好的可扩展性**：得益于查询机制避免了全帧密集解码的计算浪费，D4RT 在模型设计和计算效率上实现了双重突破。论文表明，D4RT 在训练数据和模型规模上的扩展性显著优于现有方法，能够以更少的计算资源达到更高的重建精度。这种高效性使 D4RT 不仅适用于学术研究，更具备在自动驾驶、机器人感知和实时三维理解等实际场景中部署的潜力
3. **从静态多视图迈向动态视频，连续两年 CVPR 最佳论文延续"端到端几何推理"主线**：CVPR 2025 最佳论文 VGGT 证明了静态场景可通过单一前馈网络完成端到端三维推理；D4RT 在此基础上更进一步，将问题域从静态多视图扩展到动态视频序列，证明了统一的前馈 Transformer 同样能够高效处理时变几何与运动。这一延续性标志着视觉几何基础模型从"静态重建"向"动态理解"的关键跃迁，是三维计算机视觉迈向通用空间智能的重要里程碑

### 2026-08-04｜GaussianFluent: Gaussian Simulation for Dynamic Scenes with Mixed Materials（混合材质动态场景的高斯物理仿真）

**GaussianFluent: Gaussian Simulation for Dynamic Scenes with Mixed Materials**
**混合材质动态场景的高斯物理仿真（GaussianFluent）**

**方向**：3D Gaussian Splatting（物理仿真与交互）　**来源**：CVPR 2026 Award Candidate　**机构**：北京大学

- **作者**：Bei Huang, Yixin Chen, Ruijie Lu, Gang Zeng, Hongbin Zha, Yuru Pei, Siyuan Huang
- **链接**：[https://arxiv.org/abs/2601.09265](https://arxiv.org/abs/2601.09265) | 项目页：[hb-pencil-zero.github.io/GaussianFluent](https://hb-pencil-zero.github.io/GaussianFluent/) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_GaussianFluent_Gaussian_Simulation_for_Dynamic_Scenes_with_Mixed_Materials_CVPR_2026_paper.html)

![GaussianFluent 混合材质物理仿真 teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/249532301434?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）已成为高保真实时渲染的主流三维表示，但现有 3DGS 场景大多是"静态可看"的——它们可以被渲染，却难以像真实世界物体一样发生碰撞、变形或物理交互。GaussianFluent 是北京大学团队提出的 CVPR 2026 Award Candidate 论文，首次将脆性断裂物理仿真系统性地引入 3DGS 框架，突破了此前仅支持软体材料（如橡胶、雪）仿真的局限。论文识别出两个核心障碍：3DGS 表示缺乏具有连贯纹理的体积内部结构，以及不存在面向高斯的断裂感知仿真方法。为此，GaussianFluent 构建了统一的物理仿真与渲染框架：首先利用生成模型引导内部高斯密集化，为仅含表面的 3DGS 补全真实感的体积内部；其次集成优化后的连续损伤物质点法（CD-MPM），在保持极高仿真速度的同时实现脆性断裂。该方法可处理混合材质物体和多阶段断裂传播等复杂场景（如子弹穿透果冻、西瓜碎裂、菠萝切片），实现了此前方法无法达到的逼真动态效果，并支持断裂后新暴露表面的实时重光照渲染，在 VR 和机器人等下游应用具有巨大潜力。

**亮点**：

1. **首次将脆性断裂物理仿真引入 3DGS，突破软体材料局限，实现混合材质真实破碎效果**：此前 PhysGaussian 等物理-高斯耦合工作主要针对橡胶、布料、雪等柔软可变形材料，对西瓜碎裂、玻璃破碎、子弹穿透等脆性断裂场景束手无策。GaussianFluent 创新性地将优化后的连续损伤物质点法（CD-MPM）嵌入 3DGS 表示，使高斯基元具备物理意义的速度、形变和应力属性，并按照连续介质力学演化。该方法不仅能模拟单材质脆性断裂，更能处理果冻、西瓜、菠萝等混合材质物体的多阶段断裂传播，在照片级真实感渲染与物理正确性之间实现了前所未有的统一
2. **生成模型引导的内部高斯密集化，为表面-only 的 3DGS 补全具有连贯纹理的体积内部结构**：3DGS 作为一种表面主导的三维表示，天然缺乏物体内部信息，而物理断裂仿真必须依赖完整的体积结构。GaussianFluent 提出利用生成模型（生成式内部填充）为 3DGS 补全真实感的内部高斯分布，并通过不透明度优化使内部与表面自然融合。这一设计使断裂后的截面能呈现与外观一致的内部纹理（如西瓜的红色果肉、菠萝的黄色果肉），而非空洞或不真实的填充，显著提升了断裂场景的沉浸感和真实度
3. **优化后的 CD-MPM 实现高速断裂仿真，支持多阶段断裂传播与实时照片级渲染**：论文对标准 CD-MPM 进行了针对性的并行化和稳定性优化，使其能够在高斯表示上高效运行，仿真速度显著提升。同时，断裂产生的新暴露表面会触发实时重光照计算，确保断裂后场景的光照一致性。系统在多种复杂场景下均实现了照片级真实感的实时渲染，在 VR 沉浸式体验、机器人抓取与操作仿真、影视特效制作等下游应用中展现出广阔前景

### 2026-08-05｜Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation（RL赋能文本到三维生成的系统性研究）

**Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation**
**RL赋能文本到三维生成：一项渐进式系统研究**

**方向**：三维生成（3D Generation）　**来源**：CVPR 2026　**机构**：西北工业大学 × 上海人工智能实验室 × 北京大学 × 香港中文大学 × 香港科技大学

- **作者**：Yiwen Tang, Zoey Guo, Kaixin Zhu, Ray Zhang, Qizhi Chen, Dongzhi Jiang, Junli Liu, Bohan Zeng, Haoming Song, Delin Qu, Tianyi Bai, Dan Xu, Wentao Zhang, Bin Zhao
- **链接**：[https://arxiv.org/abs/2512.10949](https://arxiv.org/abs/2512.10949) | 代码：[GitHub](https://github.com/Ivan-Tang-3D/3DGen-R1) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)

**核心内容**：强化学习（RL）在大语言模型与多模态模型中的成功已得到广泛验证，但将其应用于三维生成领域仍是一片空白。本文首次对 RL 在文本到三维自回归生成中的应用进行了系统性研究，从奖励设计、RL 算法、评测基准和 RL 范式四个维度展开渐进式探索。研究首先揭示了 3D 生成比 2D 图像生成更难对齐的核心原因——三维对象需要全局一致的几何结构与精细的局部纹理，使生成结果对奖励函数设计和 RL 算法选择极为敏感。基于此，作者评估了多种奖励维度与模型选择，发现与人类偏好对齐的奖励信号至关重要，而通用多模态模型能为三维属性提供鲁棒的监督信号。进一步地，论文提出 Hi-GRPO——一种分层 coarse-to-fine 的 RL 训练范式，先训练模型生成粗糙几何形状，再逐步细化纹理细节，避免了一次性优化全维度三维属性导致的训练不稳定问题。最终，作者开发出 AR3D-R1，首个经 RL 增强的文本到三维生成模型，并设计了 MME-3DR 基准测试集，包含 249 个精心设计的复杂三维对象，从多视角几何一致性、语义细节对齐和纹理真实感三个层次全面评测三维生成模型的推理能力。

**亮点**：

1. **首次系统揭示 RL 在 3D 生成中的核心挑战与有效范式，为领域提供方法论基础**：不同于 2D 图像生成，三维对象具有更高的空间复杂度，需要同时满足全局几何一致性和局部纹理精细度，这使得 3D 生成对奖励设计和 RL 算法的选择极为敏感。本文通过大量消融实验系统回答了四个关键问题——什么奖励模型有效、哪种 GRPO 变体适合 3D、现有基准能否评出 3D 推理能力、能否设计更贴合 3D 分层本质的 RL 范式，为后续研究者提供了坚实的经验基础和方法论指导
2. **提出 Hi-GRPO 分层训练策略并开发 AR3D-R1，首个 RL 增强的 Text-to-3D 模型**：作者创新性地提出 coarse-to-fine 的分层 RL 训练范式 Hi-GRPO，先利用 RL 优化模型的粗糙几何生成能力，再在此基础上逐步细化纹理和细节。这种分层策略避免了同时优化几何与纹理带来的训练不稳定问题，使 AR3D-R1 在 Toys4K 等基准上显著超越未经 RL 增强的基线模型。AR3D-R1 的成功证明了 RL 不仅能够提升三维生成的质量，还能赋予模型类似大语言模型的"推理能力"
3. **构建 MME-3DR 评测基准，首次区分三维生成的"生成能力"与"推理能力"**：现有三维生成基准往往只能评估生成质量，无法区分模型是依靠记忆训练集分布还是真正具备空间推理能力。MME-3DR 包含 249 个复杂三维对象，从多视角几何一致性、语义细节对齐和纹理真实感三个层次进行评测，其设计确保仅靠记忆训练分布的模型无法取得高分。该基准为三维生成领域的 RL 研究提供了可靠的评测工具，也为评估三维基础模型的真正推理能力设立了新标准

### 2026-08-06｜Scal3R: Scalable Test-Time Training for Large-Scale 3D Reconstruction（面向大规模三维重建的可扩展测试时训练）

**Scal3R: Scalable Test-Time Training for Large-Scale 3D Reconstruction**
**Scal3R：面向大规模三维重建的可扩展测试时训练**

**方向**：大规模三维重建 / 长视频序列重建　**来源**：CVPR 2026 Highlight　**机构**：浙江大学 × 地平线机器人 × 之江实验室

- **作者**：Tao Xie, Peishan Yang, Yudong Jin, Yingfeng Cai, Wei Yin, Weiqiang Ren, Qian Zhang, Wei Hua, Sida Peng, Xiaoyang Guo, Xiaowei Zhou
- **链接**：[https://arxiv.org/abs/2604.08542](https://arxiv.org/abs/2604.08542) | 代码：[GitHub](https://github.com/zju3dv/Scal3R) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Xie_Scal3R_Scalable_Test-Time_Training_for_Large-Scale_3D_Reconstruction_CVPR_2026_paper.html)

![Scal3R teaser](https://km.sankuai.com/api/file/cdn/2756902383/249927075882?contentType=0&isNewContent=false)

**核心内容**：本文针对从长视频序列进行大规模三维场景重建这一任务，提出了 Scal3R——一种基于可扩展测试时训练（Test-Time Training, TTT）的大规模三维重建框架。近期前馈式重建模型通过直接从 RGB 图像回归三维几何而取得了 promising 的进展，但这些方法由于记忆容量有限且难以有效捕获全局上下文线索，在长序列上的重建精度与一致性往往显著下降。受人类能够自然利用场景全局理解来指导局部感知的启发，Scal3R 提出了一种新颖的神经全局上下文表示，该表示能够高效压缩并保留长程场景信息，使模型能够利用广泛的上下文线索来增强重建精度与一致性。这一上下文表示通过一组轻量级神经子网络实现，这些子网络在测试阶段通过自监督目标进行快速自适应，从而在不增加显著计算开销的前提下大幅扩展记忆容量。在 KITTI Odometry 和 Oxford Spires 等多个大规模基准数据集上的实验表明，Scal3R 在处理超大规模场景（公里级）时具有出色的有效性，在保持高效性的同时实现了领先的位姿精度和最先进的重建精度。

**亮点**：

1. **首创神经全局上下文表示 + 测试时训练机制，突破前馈模型长序列记忆瓶颈**：前馈式重建模型（如 DUSt3R 系列、VGGT 等）通常以固定上下文窗口处理输入，难以利用超出窗口范围的长程场景信息，导致长视频序列上的重建误差随时间累积。Scal3R 创新性地引入神经全局上下文表示，通过轻量级子网络在测试阶段以自监督方式快速自适应，将长程场景信息压缩为紧凑的上下文编码，在不增加推理阶段显著计算开销的前提下，使模型具备"记忆"整个场景的能力，从根本上解决了前馈模型在长序列上的记忆瓶颈问题
2. **公里级超大规模场景重建，位姿与重建精度双 SOTA**：在 KITTI Odometry（自动驾驶长序列）和 Oxford Spires（城市级大规模场景）等基准上，Scal3R 实现了领先的相机位姿估计精度和最先进的重建精度，成功处理了传统方法难以应对的公里级超大规模场景；相比现有前馈方法在长序列上性能快速退化的问题，Scal3R 通过全局上下文表示保持了贯穿整个序列的高精度重建，为自动驾驶高精地图构建、大规模城市三维建模等应用提供了可行的技术路径
3. **测试时训练机制兼顾精度与效率，为前馈三维重建模型提供通用增强范式**：Scal3R 的测试时训练（TTT）机制具有良好的通用性——它无需修改底层重建网络架构，即可作为即插即用模块增强任意前馈重建模型；轻量级子网络的自适应过程计算开销极低，却能为模型带来显著的性能提升。这一设计为前馈式三维重建模型在长序列、大规模场景下的应用提供了通用的增强范式，也为其他需要长程上下文感知的视觉任务（如视频理解、长序列 SLAM）提供了有价值的参考

### 2026-08-07｜AMB3R: Accurate Feed-forward Metric-scale 3D Reconstruction with Backend（精确前馈度量尺度三维重建与后端）

**AMB3R: Accurate Feed-forward Metric-scale 3D Reconstruction with Backend**
**AMB3R：精确前馈度量尺度三维重建与后端**

**方向**：多视图立体重建（MVS） / 前馈三维重建　**来源**：CVPR 2026 Highlight　**机构**：University College London (UCL)

- **作者**：Hengyi Wang, Lourdes Agapito
- **链接**：[https://arxiv.org/abs/2511.20343](https://arxiv.org/abs/2511.20343) | 项目页：[AMB3R](https://hengyiwang.github.io/projects/amber) | 代码：[GitHub](https://github.com/HengyiWang/amb3r) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_AMB3R_Accurate_Feed-forward_Metric-scale_3D_Reconstruction_with_Backend_CVPR_2026_paper.html)

![AMB3R 方法概览图](https://km.sankuai.com/api/file/cdn/2756902383/250117505181?contentType=0&isNewContent=false)

**核心内容**：本文提出 AMB3R，一种面向度量尺度稠密三维重建的多视图前馈模型，出自 UCL 计算机视觉教授 Lourdes Agapito 课题组。该工作的核心创新在于将三维重建问题从传统"点图回归"范式升级为"体积后端"范式——采用稀疏但结构紧凑的体积素场景表示作为后端（backend），使模型能够在紧凑的空间中进行几何推理，同时避免了点图表示中的冗余和尺度不一致问题。尽管 AMB3R 仅针对多视图重建任务训练，论文证明它无需任何任务特定的微调或测试时优化，即可无缝扩展至未标定视觉里程计（AMB3R-VO，在线运行）和大规模运动恢复结构（AMB3R-SfM，离线处理）——两者均依赖同一套"关键帧即记忆 + 混合内存"设计，将多视图 Transformer 扩展到任意帧数。在相机位姿估计、深度估计、度量尺度估计和三维重建等 7 项任务、13 个数据集上，AMB3R 全面达到最先进性能，甚至超越了带有稠密重建先验的基于优化的传统 SLAM 和 SfM 方法。这一结果标志着前馈式三维重建模型首次在精度上系统性超越经典优化范式，是三维计算机视觉领域的重要里程碑。

**亮点**：

1. **首创体积后端范式，从前馈"点图回归"跃迁至"体积几何推理"，系统性超越优化型 SLAM/SfM**：此前的前馈三维重建模型（如 DUSt3R、VGGT 等）均以点图（pointmap）为核心表示，在尺度一致性、空间紧凑性和几何完备性方面存在固有限制。AMB3R 创新性地引入稀疏体积素场景表示作为后端，使模型能够隐式编码多视图几何一致性约束，从根本上解决了点图表征中不同视图点云重叠区域的冗余和不一致问题。这一体积后端设计使 AMB3R 能够输出度量尺度的稠密深度图和三维重建结果，且尺度在跨视图间天然一致。在常见基准上，AMB3R 的相机位姿和深度估计精度不仅超越所有前馈基线，更首次系统性超越了 MASt3R-SLAM、DROID-SLAM 等经典优化型 SLAM 和 SfM 方法，证明了前馈路线的实用化潜力
2. **免训练扩展管线（AMB3R-VO / AMB3R-SfM），一套模型统一覆盖在线里程计与离线大规模重建**：AMB3R 的另一大亮点是其出色的通用性和扩展性。论文提出了两条完全免训练（training-free）且模型无关（model-agnostic）的扩展管线——AMB3R-VO 用于在线视觉里程计、AMB3R-SfM 用于无序图像集的大规模重建。两者共享"关键帧记忆 + 混合内存"的核心设计，将多视图 Transformer 自然地扩展到任意数量帧，无需任何微调或测试时优化步骤。这意味着同一个 AMB3R 模型可以同时胜任实时 SLAM、离线 SfM 和稠密 MVS 等多种任务，展现了作为通用三维感知基础模型的潜力
3. **7 项任务 13 个数据集全面 SOTA，前馈模型首次全面超越经典优化范式，CVPR 2026 Highlight 实至名归**：论文在极为广泛的评测设置下验证了 AMB3R 的性能优势——涵盖相机位姿估计、深度估计、度量尺度估计、三维重建、视觉里程计和多视图立体匹配等 7 项任务，横跨室内、室外、驾驶、目标物体等 13 个数据集。在所有任务和数据集上，AMB3R 均达到或超越最先进水平，且计算效率显著优于需要逐场景迭代优化的传统方法。这一全面领先验证了体积后端范式的有效性和通用性，为三维重建领域的"前馈 vs 优化"之争提供了强有力的实证支持

### 2026-08-10｜MoVieS: Motion-Aware 4D Dynamic View Synthesis in One Second（运动感知四维动态视图一秒合成）

**MoVieS: Motion-Aware 4D Dynamic View Synthesis in One Second**
**MoVieS：运动感知四维动态视图一秒合成**

**方向**：4D 动态场景重建 / 前馈三维重建　**来源**：CVPR 2026　**机构**：北京大学 × 字节跳动 × 卡内基梅隆大学

- **作者**：Chenguo Lin, Yuchen Lin, Panwang Pan, Yifan Yu, Honglei Yan, Katerina Fragkiadaki, Yadong Mu
- **链接**：[https://arxiv.org/abs/2507.10065](https://arxiv.org/abs/2507.10065) | 项目页：[MoVieS](https://chenguolin.github.io/projects/MoVieS/) | 代码：[GitHub](https://github.com/chenguolin/MoVieS) | CVF 页面：[CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MoVieS_Motion-Aware_4D_Dynamic_View_Synthesis_in_One_Second_CVPR_2026_paper.html)

![MoVieS 框架概览图](https://km.sankuai.com/api/file/cdn/2756902383/250389158769?contentType=0&isNewContent=false)

**核心内容**：本文提出 MoVieS，一种前馈式模型，能够在约一秒内从单目视频中合成 4D 动态新视角。MoVieS 使用像素对齐的高斯基元网格表示动态三维场景，并显式监督其时变运动，首次在统一框架中同时建模外观、几何和运动，使新视角合成、三维重建和 3D 点跟踪能够在单一学习框架内完成。模型架构包含三个核心组件：共享图像编码器、基于注意力的特征主干网络，以及同时预测外观、几何和运动的三个预测头。通过将新视角合成与动态几何重建桥接，MoVieS 能够在多样化数据集上进行大规模训练，且对任务特定监督的依赖最小化。该模型还自然支持广泛的零样本应用，包括场景流估计和运动物体分割。大量实验验证了 MoVieS 在多个任务上的有效性和效率，在提供数个数量级加速的同时达到有竞争力的性能。

**亮点**：

1. **首次在统一前馈框架中同时建模外观、几何和运动，三大任务一模型解决**：MoVieS 创新性地将新视角合成、三维重建和 3D 点跟踪统一在单一学习框架内，通过像素对齐的高斯基元网格（Dynamic Splatter Pixel）显式监督时变运动，打破了以往需要为每个任务单独训练模型或在优化框架中逐场景拟合的范式。这一统一建模不仅简化了训练流程，还使各任务之间形成互补监督信号——外观和几何监督增强运动估计，运动监督反过来提升几何一致性——实现了真正的协同学习
2. **1 秒内完成 4D 动态场景重建，数个数量级加速**：相比基于优化的传统 4D 重建方法（如动态 3DGS 的逐场景优化，通常需要数分钟至数十分钟），MoVieS 作为前馈模型在约 1 秒内即可从单目视频完成 4D 场景的完整重建，在保持有竞争力性能的同时实现了数个数量级的速度提升。这一效率突破使实时 4D 动态场景感知成为可能，为增强现实、机器人视觉和视频编辑等对延迟敏感的应用提供了可行的技术路径
3. **大规模跨数据集训练 + 零样本泛化能力，展现基础模型潜力**：通过将新视角合成与动态几何重建桥接，MoVieS 能够利用多样化数据集进行大规模训练，减少对任务特定监督的依赖。模型不仅在新视角合成和 3D 点跟踪上达到有竞争力的性能，还自然支持场景流估计和运动物体分割等零样本应用——这些任务无需专门训练即可完成，展现了 MoVieS 作为 4D 动态场景理解基础模型的潜力

### 2026-08-11｜Mip-Splatting: Alias-free 3D Gaussian Splatting（无混叠三维高斯泼溅）

**Mip-Splatting: Alias-free 3D Gaussian Splatting**
**Mip-Splatting：无混叠三维高斯泼溅**

**方向**：3D Gaussian Splatting 渲染质量改进 / 抗锯齿　**来源**：CVPR 2024 Best Student Paper　**机构**：University of Tübingen（图宾根大学）× Max Planck Institute for Intelligent Systems

- **作者**：Zehao Yu, Torsten Sattler, Andreas Geiger
- **链接**：[https://arxiv.org/abs/2311.16493](https://arxiv.org/abs/2311.16493) | 项目页：[Mip-Splatting](https://niujinshuchong.github.io/mip-splatting/) | 代码：[GitHub](https://github.com/autonomousvision/mip-splatting) | CVF 页面：[CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/html/Yu_Mip-Splatting_Alias-free_3D_Gaussian_Splatting_CVPR_2024_paper.html)

![Mip-Splatting teaser](https://km.sankuai.com/api/file/cdn/2756902383/250607779022?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）以其显式高斯表示和高效光栅化实现了高质量实时新视角合成，但在视角变化或缩放时会出现严重的混叠（aliasing）伪影和高频 artifacts。这是因为原始 3DGS 使用 2D 膨胀滤波器（2D dilation filter）进行投影，无法正确处理不同采样频率下的信号重建问题。Mip-Splatting 提出了一种简洁而有效的双滤波器方案：首先在三维空间中引入 3D 平滑滤波器（3D smoothing filter），根据输入视图诱导的最大采样频率约束 3D 高斯基元的大小，从根本上消除放大时的高频伪影；其次在二维投影阶段用 2D Mip 滤波器替代原有的膨胀滤波器，该滤波器近似物理成像过程中的盒式滤波（box filter），有效缓解投影阶段的混叠和膨胀问题。这两个滤波器均为轻量级设计，仅需对原始 3DGS 代码进行少量修改即可集成。实验表明，Mip-Splatting 在单尺度图像上训练、多尺度图像上测试的场景中，显著消除了混叠效应和伪影，大幅提升了多视角合成的保真度和视觉质量，同时保持了 3DGS 的实时渲染速度。

**亮点**：

1. **3D 平滑滤波器 + 2D Mip 滤波器的双滤波器方案，从根源上消除 3DGS 混叠伪影**：原始 3DGS 的 2D 膨胀滤波器在高频区域会产生严重的混叠和膨胀伪影，特别是在视角拉远或缩放时。Mip-Splatting 的创新在于从信号处理的角度重新审视问题——3D 平滑滤波器在三维空间中根据采样定理约束高斯基元的最大频率，确保任何视角下都不会出现欠采样；2D Mip 滤波器则在投影阶段模拟物理成像的积分过程，用盒式滤波替代点采样。两者协同工作，实现了真正的无混叠渲染，且滤波器设计极为简洁，仅需少量代码修改即可集成到现有 3DGS 管线中
2. **CVPR 2024 最佳学生论文，从想法到成稿仅用一个月**：Mip-Splatting 荣获 CVPR 2024 Best Student Paper 奖项。据导师 Andreas Geiger 透露，第一作者 Zehao Yu 在接触高斯泼溅技术仅一个月后便完成了从想法到成稿的全过程。这一快速迭代得益于问题定义的清晰性——作者从信号处理的基本原理出发，直接定位了 3DGS 混叠问题的根源，并给出了优雅的理论解决方案。该论文不仅解决了 3DGS 的核心渲染质量问题，其设计思想还深刻影响了后续 3DGS 的改进工作（如 3DGS 官方后续集成的抗锯齿特性）
3. **训练于单尺度、泛化至多尺度，保持实时渲染速度**：Mip-Splatting 在仅在单尺度图像上训练的情况下，即能在多尺度测试场景中实现无混叠渲染，无需为不同分辨率训练单独的模型。更重要的是，两个滤波器的计算开销极低，完全保留了 3DGS 实时渲染（>100 FPS）的核心优势。这一特性使 Mip-Splatting 成为 3DGS 渲染质量改进的基准方法，为后续研究者在抗锯齿、多尺度渲染等方向提供了重要的技术参考

### 2026-08-12｜Unique3D: High-Quality and Efficient 3D Mesh Generation from a Single Image（Unique3D：从单张图像高效生成高质量三维网格）

**Unique3D: High-Quality and Efficient 3D Mesh Generation from a Single Image**
**Unique3D：从单张图像高效生成高质量三维网格**

**方向**：三维生成（3D Generation）　**来源**：NeurIPS 2024　**机构**：Tsinghua University（清华大学）

- **作者**：Kailu Wu, Fangfu Liu, Zhihan Cai, Runjie Yan, Haoqian Wang, Yixiao Zhou, Yue Wang, Yebin Liu
- **链接**：[https://arxiv.org/abs/2405.20343](https://arxiv.org/abs/2405.20343) | 代码：[GitHub](https://github.com/AiuniAI/Unique3D) | 项目页：[Unique3D](https://wukailu.github.io/Unique3D/) | NeurIPS 页面：[NeurIPS 2024](https://proceedings.neurips.cc/paper_files/paper/2024/hash/e25198b6a75f74277ee3a2bd4165d9ef-Abstract-Conference.html)

![Unique3D teaser figure](https://km.sankuai.com/api/file/cdn/2756902383/250800823744?contentType=0&isNewContent=false)

**核心内容**：Unique3D 是清华大学刘烨斌教授团队在 NeurIPS 2024 上发表的图像到三维网格生成框架，能够在约 30 秒内从单张 RGB 图像生成高保真度、带纹理的三维网格模型。该工作解决了此前图像到三维生成的两大核心难题——多视角一致性和高分辨率纹理生成。传统基于 Score Distillation Sampling（SDS）的方法（如 DreamFusion）虽然能利用 2D 扩散模型的知识生成多样化三维结果，但每个样本需要数十分钟的迭代优化，且常伴有过饱和、模糊和多视角不一致问题；而基于微调多视图扩散模型的方法（如 Zero123++）虽然在速度上有所改善，却在复杂几何和精细纹理的重建上仍显不足。Unique3D 通过三个关键技术创新系统性地解决了这些瓶颈：（1）在 Stable Diffusion 基础上微调的多视图扩散模型，同时生成四张正交视角的高分辨率 RGB 图像及其对应的法线图，通过共享注意力层确保多视图间的几何与纹理一致性；（2）多级超分辨率策略，将生成图像的分辨率从 256 逐步提升至 2048，使后续网格重建能捕捉亚像素级的表面细节；（3）ISOMER（即时流网格重建）算法，直接从前述多视图 RGB 和法线图中重建高质量流形网格，无需耗时的逐场景神经隐式优化。在 Google Scanned Objects（GSO）等标准三维生成基准上，Unique3D 在保真度、一致性和泛化能力上均达到或超越同期 SOTA 方法，生成速度比 SDS 方法快两个数量级。论文开源了完整代码和模型权重，已被 Roblox、腾讯混元 Hunyuan3D-2 等工业界头部平台采用，是当前单图到三维生成领域影响力最大的工作之一。

**亮点**：

1. **RGB+法线联合多视图生成 + ISOMER 即时网格重建，30 秒完成高保真网格输出**：Unique3D 的核心创新在于将多视图 RGB 生成与法线图生成紧密结合——共享注意力层的多视图扩散模型同时输出颜色与几何先验，ISOMER 算法利用法线图提供的强几何约束，在数秒内直接重建出具有精细表面细节的流形网格。相比 DreamFusion 等 SDS 方法需数十分钟优化且仅输出 NeRF/3DGS 隐式表示，Unique3D 首次实现了端到端的"单图 → 高保真网格"快速生成，输出可直接导入 Blender、Maya 等三维软件使用，极大降低了三维内容创作的门槛
2. **多级超分辨率管线（256→512→2048），兼顾效率与极致纹理细节**：此前方法普遍受限于生成分辨率（通常 256×256），导致重建网格纹理模糊、缺乏细节。Unique3D 设计了两阶段超分辨率策略：第一阶段将 256 分辨率图像上采样至 512，第二阶段进一步提升至 2048，并通过法线扩散模型同步生成对应分辨率的法线图。这一多级渐进式超分策略使 Unique3D 在保持计算效率的同时，能捕捉到物体表面的凹凸纹理、锐利边缘和复杂几何结构，为高保真三维资产生成树立了新的质量标准
3. **开源生态与工业落地双赢，NeurIPS 2024 最具影响力的图像到三维生成工作之一**：Unique3D 的论文、代码和模型权重均已全面开源（GitHub 已获超 4K+ Stars），训练数据源自 Objaverse 大规模三维数据集，具有良好的泛化能力和鲁棒性。该工作被 Roblox、腾讯混元 Hunyuan3D-2、XR-3DGen 等多家国际头部企业引用和集成，证明了其从学术研究到工业落地的强大转化能力。Unique3D 的成功也推动了"多视图扩散 + 网格重建"范式的普及，与 CraftsMan3D、TRELLIS 等工作共同构成了当前单图到三维生成的技术主线

### 2026-08-13｜Scaffold-GS: Structured 3D Gaussians for View-Adaptive Rendering（Scaffold-GS：面向视图自适应渲染的结构化三维高斯）

**Scaffold-GS: Structured 3D Gaussians for View-Adaptive Rendering**
**Scaffold-GS：面向视图自适应渲染的结构化三维高斯**

**方向**：3D Gaussian Splatting　**来源**：CVPR 2024 Highlight　**机构**：Nanjing University（南京大学）/ City University of Hong Kong（香港城市大学）/ CUHK（香港中文大学）/ Shanghai AI Lab

- **作者**：Tao Lu, Mulin Yu, Linning Xu, Yuanbo Xiangli, Limin Wang, Dahua Lin, Bo Dai
- **链接**：[https://arxiv.org/abs/2312.00109](https://arxiv.org/abs/2312.00109) | 代码：[GitHub](https://github.com/city-super/Scaffold-GS) | 项目页：[Scaffold-GS](https://city-super.github.io/scaffold-gs/) | CVF 页面：[CVPR 2024](https://openaccess.thecvf.com/content/CVPR2024/html/Lu_Scaffold-GS_Structured_3D_Gaussians_for_View-Adaptive_Rendering_CVPR_2024_paper.html)

![Scaffold-GS 框架图：锚点驱动的分层三维高斯表示](https://km.sankuai.com/api/file/cdn/2756902383/250995377617?contentType=0&isNewContent=false)

**核心内容**：Scaffold-GS 是 CVPR 2024 Highlight 论文，针对原始 3D Gaussian Splatting（3DGS）的一个关键缺陷——3DGS 在优化过程中倾向于生长大量冗余高斯基元来独立拟合每个训练视图，而忽视底层场景几何结构，导致模型在面临显著视角变化、无纹理区域和光照效果时鲁棒性不足。Scaffold-GS 引入"锚点"（anchor points）概念，从 SfM 稀疏点云初始化一组锚点网格，每个锚点负责在其局部区域内生成一组"神经高斯"（neural Gaussians）。这些神经高斯的属性（位置偏移、不透明度、缩放、旋转、颜色）并非在训练时直接优化，而是由一个小型 MLP 根据观察方向和距离实时预测，使表示能够动态适应不同视角和细节层级（LOD）。论文还提出了基于神经高斯重要性的锚点生长与修剪策略，可靠地提升场景覆盖率。实验表明，Scaffold-GS 有效减少了冗余高斯基元，同时提供高质量渲染，收敛速度更快，使用更少的基元达到更好的视觉质量，在大规模户外场景和复杂室内环境中展现出更强的鲁棒性，尤其在透明、镜面反射、无纹理区域和细节丰富区域的挑战性观察视角下表现突出。该方法为后续 3DGS 结构化改进工作（如 Octree-GS、Mip-Splatting 等）提供了重要的方法论基础。

**亮点**：

1. **锚点驱动的分层三维高斯表示，以场景结构先验约束冗余基元生长**：从 SfM 点云初始化锚点网格，每个锚点负责生成局部神经高斯，形成层次化和区域感知的场景表示。相比原始 3DGS 中每个高斯独立优化的"扁平"结构，Scaffold-GS 的分层设计有效利用场景结构先验约束高斯分布，减少冗余基元的同时提升了渲染质量，收敛速度更快且使用更少基元即超越原始 3DGS 的视觉质量
2. **视图自适应属性预测，天然支持多细节层级与视角依赖外观**：神经高斯的属性（不透明度、颜色等）根据观察方向和距离由 MLP 在线预测，而非训练时固定。这使得 Scaffold-GS 在显著视角变化下保持鲁棒性，无需为不同视角训练不同模型，同时保持了与 3DGS 相当的实时渲染速度。该设计灵感来源于神经辐射场的视角依赖建模思想，但将其融入显式高斯表示中，兼顾了效率与质量
3. **锚点生长与修剪策略 + 方法学影响力**：基于神经高斯重要性分数的锚点动态生长与修剪机制，可靠地提升场景覆盖率——生长策略在欠覆盖区域添加新锚点，修剪策略移除贡献度低的冗余锚点，两者协同确保表示的紧凑性和完整性。Scaffold-GS 的结构化思想深刻影响了后续 3DGS 改进工作，Octree-GS 在此基础上引入八叉树结构实现 LOD 渲染，Mip-Splatting 的抗混叠滤波器与 Scaffold-GS 的锚点约束互补，共同推动了 3DGS 从"逐基元优化"向"结构化场景表示"的范式转变

### 2026-08-14｜MVSFormer++: Revealing the Devil in Transformer's Details for Multi-View Stereo（揭示Transformer细节玄机：多视图立体视觉的精进之路）

**MVSFormer++: Revealing the Devil in Transformer's Details for Multi-View Stereo**
**MVSFormer++：揭示Transformer细节玄机——多视图立体视觉的精进之路**

**方向**：多视图立体重建（MVS）　**来源**：ICLR 2024　**机构**：Fudan University（复旦大学）

- **作者**：Chenjie Cao, Xinlin Ren, Yanwei Fu
- **链接**：[https://arxiv.org/abs/2401.11673](https://arxiv.org/abs/2401.11673) | 代码：[GitHub](https://github.com/maybeLx/MVSFormerPlusPlus) | ICLR 页面：[ICLR 2024](https://proceedings.iclr.cc/paper_files/paper/2024/hash/adad08c70863498b3c1d9d7882700cec-Abstract-Conference.html)

![MVSFormer++ Teaser](https://km.sankuai.com/api/file/cdn/2756902383/251189994903?contentType=0&isNewContent=false)

**核心内容**：近年来，基于学习的多视图立体视觉（Multi-View Stereo, MVS）方法取得了显著进展，尤其是以Transformer为核心的注意力机制模型。然而，现有研究并未充分探究Transformer对MVS不同模块的深远影响，导致深度估计能力受限。MVSFormer++ 作为 ICLR 2024 的亮点工作，首次系统性地挖掘了Transformer注意力机制的内在特性，并将其审慎地应用于MVS流水线的各个环节。具体而言，论文提出将跨视图信息注入预训练的DINOv2视觉基础模型，通过精心设计的侧视图注意力（Side View Attention, SVA）模块逐步增强其跨视图学习能力，使单目预训练特征能够有效适应多视图几何任务。此外，MVSFormer++ 针对特征编码器和代价体积正则化分别采用了不同的注意力机制——特征编码器侧重点关注特征聚合，代价体积正则化侧重点关注空间聚合，二者各司其职、协同增效。论文还揭示了若干对MVS中Transformer模块性能有显著影响的设计细节，包括归一化的三维位置编码、自适应注意力缩放因子以及层归一化的放置位置。在DTU、Tanks-and-Temples、BlendedMVS和ETH3D四大MVS基准数据集上的全面实验验证了该方法的有效性，MVSFormer++ 在极具挑战性的DTU和Tanks-and-Temples基准上均达到最先进性能。

**亮点**：

1. **将DINOv2单目特征改造为多视图特征，侧视图注意力（SVA）模块实现跨视图信息注入**：DINOv2作为当前最强大的单目视觉基础模型之一，其预训练特征蕴含丰富的语义与纹理先验，但缺乏多视图几何一致性。MVSFormer++ 提出的SVA模块以侧调谐（side-tuning）方式逐步向冻结的DINOv2特征中注入跨视图注意力，无需端到端微调即可显著提升其多视图推理能力。SVA采用线性注意力机制降低计算开销，使N张图像的特征编码复杂度保持可控。这一设计为视觉基础模型在三维几何任务中的高效迁移提供了重要范例，也为后续MVS方法如何利用预训练大模型指明了方向
2. **针对特征编码与代价体积正则化分别定制注意力机制，实现特征聚合与空间聚合的协同优化**：MVSFormer++ 深刻洞察到MVS流水线中不同模块对注意力的需求存在本质差异——特征编码器需要聚合跨视图的全局上下文信息以建立鲁棒的像素对应关系，而代价体积正则化则需要沿深度维度进行空间聚合以抑制噪声并传播深度一致性。论文为二者分别设计了定制化的注意力变体：特征侧采用全局注意力捕获长距离依赖，代价体积侧采用自适应注意力缩放实现深度方向的有效正则。这种"分而治之"的注意力设计策略，使各模块性能均得到最大化发挥
3. **揭示Transformer在MVS中的关键设计细节，为后续研究提供系统性设计指南**：MVSFormer++ 的另一重要贡献在于通过大量消融实验，揭示了若干此前被忽视但对性能影响显著的设计细节，包括：(1) 归一化的三维位置编码对代价体积正则化的稳定性至关重要；(2) 自适应注意力缩放因子能有效平衡不同深度层级上的梯度分布；(3) 层归一化在Transformer块中的放置位置（Pre-LN vs Post-LN）对MVS收敛速度和最终精度有显著影响。这些发现不仅帮助MVSFormer++ 在DTU和Tanks-and-Temples上达到SOTA，也为其他基于Transformer的密集预测任务（如深度估计、光流、立体匹配）提供了可迁移的设计原则

### 2026-08-18｜MASt3R: Grounding Image Matching in 3D with MASt3R（将图像匹配奠基在三维空间中：MASt3R）

**Grounding Image Matching in 3D with MASt3R**
**MASt3R：将图像匹配奠基在三维空间中**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：ECCV 2024　**机构**：NAVER LABS Europe

- **作者**：Vincent Leroy, Yohann Cabon, Jerome Revaud
- **链接**：[https://arxiv.org/abs/2406.09756](https://arxiv.org/abs/2406.09756) | 代码：[GitHub](https://github.com/naver/mast3r) | 项目页：[NAVER LABS](https://europe.naverlabs.com/research/publications/grounding-image-matching-in-3d-with-mast3r/)

![MASt3R teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/251699590549?contentType=0&isNewContent=false)

**核心内容**：MASt3R 是 NAVER LABS Europe 在 ECCV 2024 发表的论文，开创性地将“图像匹配”这一三维视觉的基础任务从传统的二维像素对应问题重新定义为三维几何问题。图像匹配是 SfM、SLAM、视觉定位等几乎所有三维视觉算法的核心组件，但长期以来被当作 2D 特征匹配问题处理，在面对极端视角变化、尺度差异、重复纹理、昼夜光照变化等场景时容易失效。MASt3R 的核心思路建立在 DUSt3R 之上：DUSt3R 的点图回归范式能够直接从图像对中预测每个像素对应的三维点（pointmap），无需相机标定或位姿先验。MASt3R 在 DUSt3R 的 Transformer 解码器上追加一个轻量级匹配头（matching head），将两幅图像对齐到同一三维坐标系后，直接从点图之间的几何关联中预测稠密的 2D-2D 像素对应关系，从而将匹配任务“奠基”（ground）在三维几何之上。此外，MASt3R 还提出了无需额外训练的快速互惠匹配（Fast Reciprocal Matching, FRM）算法，通过“采样—近邻往返映射”高效提取互惠匹配，显著降低稠密匹配的计算开销。实验表明，MASt3R 在相对位姿估计、视觉定位等多个基准上刷新 SOTA，尤其在极具挑战性的 Map-free 视觉定位基准上，VCRE AUC 相比最佳已发表方法取得了 30% 的绝对提升。作为 DUSt3R 系列的里程碑之作，MASt3R 直接催生了 MASt3R-SLAM、HAMSt3R、MV-DUSt3R+、Online3R 等大量后续工作。

**亮点**：

1. **将图像匹配从 2D 问题重新定义为 3D 问题，基于 DUSt3R 点图回归奠基匹配**：传统图像匹配将两视图视为 2D 特征对应问题，在极端视角、尺度、光照变化下极易失效。MASt3R 的核心创新在于“3D grounding”——在 DUSt3R 预测的三维点图之上追加轻量匹配头，先将两视图对齐到统一坐标系，再从三维几何关联中推导稠密 2D-2D 对应。这一设计使匹配天然受益于 DUSt3R 强大的几何先验，显著提升相机位姿估计与视觉定位的鲁棒性，尤其解决了“面对面拍摄、基线极大”等传统方法难以处理的场景。
2. **Fast Reciprocal Matching（FRM）快速互惠匹配算法，无需训练即可大幅加速稠密匹配**：MASt3R 提出的 FRM 算法通过“采样—近邻往返映射”迭代提取互惠匹配，利用收敛盆地（convergence basin）的结构特性，仅需对少量种子像素进行近邻查询即可覆盖大部分有效匹配，将稠密匹配计算复杂度大幅降低，同时保持甚至提升匹配质量。该算法无需额外训练或微调、即插即用，为多视图匹配与大规模三维重建的效率优化提供了重要参考。
3. **零样本多基准 SOTA，成为 DUSt3R 系列演进的关键枢纽**：MASt3R 在相对位姿估计、视觉定位等多项基准上以零样本方式达到或逼近 SOTA，尤其在 Map-free 定位基准上 VCRE AUC 较最佳方法绝对提升 30%。更重要的是，MASt3R 的“点图回归 + 匹配头”架构成为后续大量工作的基石——MASt3R-SLAM（实时稠密 SLAM）、HAMSt3R（人体场景联合重建）、MV-DUSt3R+（单阶段多视图重建）、Online3R（在线适配）等均在其基础上扩展，确立了 NAVER LABS Europe 在端到端几何视觉基础模型领域的引领地位，代码已开源（github.com/naver/mast3r）。

### 2026-08-19｜TokenSplat: Token-aligned 3D Gaussian Splatting for Feed-forward Pose-free Reconstruction（Token 对齐的三维高斯泼溅用于前馈式无位姿重建）

**TokenSplat: Token-aligned 3D Gaussian Splatting for Feed-forward Pose-free Reconstruction**
**TokenSplat：Token 对齐的三维高斯泼溅用于前馈式无位姿重建**

**方向**：前馈式 3D Gaussian Splatting（Feed-Forward 3DGS）　**来源**：CVPR 2026　**机构**：北京航空航天大学

- **作者**：Yihui Li, Chengxin Lv, Zichen Tang, Hongyu Yang, Di Huang
- **链接**：[https://arxiv.org/abs/2603.00697](https://arxiv.org/abs/2603.00697) | 项目页：[Project Page](https://kidleyh.github.io/tokensplat/)

![TokenSplat teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/251908662609?contentType=0&isNewContent=false)

**核心内容**：现有的前馈式 3D 高斯泼溅（Feed-Forward 3DGS）方法大多依赖已知的相机位姿进行像素对齐，在无位姿（pose-free）设定下重建质量显著下降。TokenSplat 提出了一种全新的前馈框架，能够从任意数量的无位姿多视图图像中一次性联合预测稠密 3D 高斯场景和相机位姿。其核心创新在于：（1）Token-aligned Gaussian Prediction 模块，直接在特征空间（而非像素空间或 3D 空间）中进行 token 级的跨视图语义对齐融合，使不同视图的语义对应信息能够在 Transformer 特征空间中精确匹配；（2）Asymmetric Dual-Flow Decoder（ADF-Decoder，非对称双流解码器），通过方向受限的通信机制将相机位姿线索与场景语义特征解耦，利用可学习的相机 token 显式建模视角信息，避免位姿线索污染场景几何表征；（3）Canonical Scene Decoder 处理参考视图以建立规范场景表示。实验表明，TokenSplat 在无位姿设定下取得了显著优于现有方法的重建保真度和新视角合成质量，在 RE10K（8视图 PSNR 26.15）和 ScanNet 等基准上超越依赖位姿的方法如 FreeSplat 达 0.95 dB，同时位姿估计精度也大幅提升。该工作为真正的野外无位姿多视图三维重建提供了高效、高质量的解决方案。

**亮点**：

1. **Token 级语义对齐在特征空间中实现跨视图融合，突破像素/3D 空间对齐的局限**：传统前馈 3DGS 方法在像素空间或 3D 空间进行跨视图特征匹配，容易受到纹理缺失、遮挡、重复纹理等因素干扰。TokenSplat 将对齐操作提升到 Transformer 的特征空间，利用 ViT token 的高层语义抽象能力建立跨视图对应关系，通过 Token-aligned Gaussian Prediction 模块直接在语义特征空间中聚合多视图信息生成高斯基元，使重建对表观变化和几何退化更加鲁棒，显著提升无位姿设定下的重建保真度
2. **非对称双流解码器（ADF-Decoder）显式解耦位姿线索与场景语义**：TokenSplat 首次在前馈 3DGS 中引入方向受限的通信机制处理非参考视图——通过可学习的 camera token 与 image token 之间的非对称信息流动（camera token 可接收 image token 信息，但 image token 不接收 camera token 信息），将位姿估计与场景重建的表征学习彻底分离。这一设计有效避免了"位姿线索污染场景特征"的问题，使位姿估计更准确、场景重建更纯净，在 RE10K 和 ScanNet 上均取得位姿与重建双 SOTA
3. **超越位姿依赖方法，在密集视图无位姿设定下实现 26.15 PSNR**：TokenSplat 的核心价值在于"无需位姿即可实现高质量重建"，真正打破了前馈 3DGS 对预先计算相机位姿的依赖。在 RE10K 8 视图设定下，TokenSplat 以 26.15 PSNR 超越了需要真实位姿输入的 FreeSplat（25.20），提升达 0.95 dB。这一结果挑战了"位姿是前馈 3D 重建必要条件"的传统认知，为实际应用（如手机随意拍摄、无人机航拍等无精确位姿场景）提供了可直接部署的高性能方案

### 2026-08-20｜Photo-SLAM: Real-time Simultaneous Localization and Photorealistic Mapping for Monocular, Stereo, and RGB-D Cameras（Photo-SLAM：面向单目、双目与 RGB-D 相机的实时同步定位与照片级真实感建图）

**Photo-SLAM: Real-time Simultaneous Localization and Photorealistic Mapping for Monocular, Stereo, and RGB-D Cameras**
**Photo-SLAM：面向单目、双目与 RGB-D 相机的实时同步定位与照片级真实感建图**

**方向**：SLAM / 实时三维重建（SLAM / Real-Time 3D Reconstruction）　**来源**：CVPR 2024　**机构**：香港科技大学（HKUST）× 中山大学

- **作者**：Huajian Huang, Longwei Li, Hui Cheng, Sai-Kit Yeung
- **链接**：[https://arxiv.org/abs/2311.16728](https://arxiv.org/abs/2311.16728) | 项目页：[Project Page](https://huajianup.github.io/research/Photo-SLAM/)

![Photo-SLAM teaser 图](https://km.sankuai.com/api/file/cdn/2756902383/252103573348?contentType=0&isNewContent=false)

**核心内容**：Photo-SLAM 提出了首个基于"超基元地图"（hyper primitives map）的实时同步定位与照片级真实感建图框架。其核心思想是：同时利用显式几何特征（ORB 角点等）进行相机定位，并学习隐式光度特征（3D Gaussian 表示）来刻画观测环境的纹理信息，从而在保持精确定位的同时实现照片级真实感的在线稠密重建。具体地，Photo-SLAM 在 ORB-SLAM3 的跟踪/局部建图基础上，构建了同时包含"定位超基元"（几何点特征）与"高斯超基元"（光度特征）的统一地图表示；并引入基于高斯金字塔（Gaussian-Pyramid）的渐进式训练方法，逐步学习多级特征以提升渲染保真度。整个系统完全用 C++ 与 CUDA 实现，支持单目、双目与 RGB-D 三种相机模式。在单目/双目/RGB-D 数据集上的大量实验表明，Photo-SLAM 在在线照片级真实感建图方面显著优于现有 SOTA 系统——例如在 Replica 数据集上 PSNR 提升 30%、渲染速度快数百倍；并且能在 Jetson AGX Orin 等嵌入式平台上实时运行，展示了机器人导航、AR/VR 等应用场景的巨大潜力。

**亮点**：

1. **首个"超基元地图"框架统一定位与照片级真实感建图**：Photo-SLAM 将显式几何特征（用于精确定位）与隐式光度特征（3D Gaussian，用于逼真渲染）融合进同一个"超基元"地图表示，解决了传统 SLAM 仅有稀疏几何、或纯神经渲染方法难以实时/嵌入式运行的问题，是 3D Gaussian Splatting 时代首个同时做到实时、精确、照片级的 SLAM 框架，为后续 Photo-SLAM 系列工作奠定了范式基础
2. **高斯金字塔渐进式训练显著提升渲染保真度**：提出基于高斯金字塔的学习方法，逐步学习多尺度/多级特征，在保持实时性的同时大幅提升照片级真实感渲染质量；在 Replica 数据集上 PSNR 提升约 30%，渲染速度比同类神经渲染 SLAM 方法快数百倍，实现"精度与效率双赢"
3. **全 C++/CUDA 实现，嵌入式平台实时运行**：系统完全用 C++ 和 CUDA 编写，支持单目、双目、RGB-D 三种输入模式，并能在 Jetson AGX Orin 等嵌入式设备上实时运行，兼顾学术精度与工业落地，为机器人导航、增强现实（AR）、虚拟现实（VR）等真实场景提供了工程可用的完整方案

### 2026-08-21｜SPFSplat: No Pose at All: Self-Supervised Pose-Free 3D Gaussian Splatting from Sparse Views（SPFSplat：无位姿自监督稀疏视图三维高斯泼溅重建）

**SPFSplat: No Pose at All: Self-Supervised Pose-Free 3D Gaussian Splatting from Sparse Views**
**SPFSplat：无位姿自监督稀疏视图三维高斯泼溅重建**

**方向**：前馈式 3D Gaussian Splatting / 无位姿三维重建　**来源**：ICCV 2025 Highlight　**机构**：Imperial College London（帝国理工学院）

- **作者**：Ranran Huang, Jing He, Cheng Liu, Wenyu Li, Shuai Chen, Ying Chen, Gangshan Wu
- **链接**：[https://arxiv.org/abs/2508.01171](https://arxiv.org/abs/2508.01171) | 代码：[GitHub](https://github.com/ranrhuang/SPFSplat) | 项目页：[Project Page](https://ranrhuang.github.io/spfsplat/)

![SPFSplat 框架图](https://km.sankuai.com/api/file/cdn/2756902383/252304579651?contentType=0&isNewContent=false)

**核心内容**：现有的稀疏视图三维高斯泼溅（3DGS）方法按相机位姿依赖可分为三类：（1）需要已知位姿的方法（如 pixelSplat、MVSplat）依赖 SfM 提供位姿，但在稀疏视图下 SfM 往往不可靠甚至失败；（2）需要位姿监督的无位姿方法（如 NoPoSplat、Splatt3R）在训练时仍需地面真值位姿进行监督，泛化能力受限；（3）完全无位姿方法受限于优化效率或重建质量。SPFSplat 是首个在训练和推理时均不需要任何真值位姿信息的自监督 3DGS 框架，通过共享 ViT 骨干网络在单次前馈步骤中同时预测 3D 高斯基元和相机位姿。具体而言，SPFSplat 设计了紧凑的高斯 token 表示和基于掩码注意力的解码器，通过重投影损失（reprojection loss）提供自监督几何约束，强制学习像素对齐的高斯基元。系统在未使用任何外部位姿监督的情况下，新视角合成性能达到 SOTA 水平，在视角变化显著且图像重叠有限的场景下仍能保持高质量重建，并超越了依赖几何先验训练的方法。该工作被 ICCV 2025 收录为 Highlight 论文，标志着无位姿三维重建在实际应用中的重要突破。

**亮点**：

1. **首个完全无位姿监督的自监督 3DGS 框架，训练与推理均不需要真值位姿**：现有方法要么依赖 SfM 提供位姿（稀疏视图下不可靠），要么在训练时需要真值位姿作为监督信号。SPFSplat 首次实现了端到端的无位姿训练范式——仅通过自监督重投影损失即可同时学习高斯基元和相机位姿，无需任何外部位姿信息。这一突破使 SPFSplat 真正适用于无位姿的实际场景（如互联网图片、手机随意拍摄等），大幅降低了三维重建的输入门槛
2. **共享 ViT 骨干 + 紧凑高斯 token，单次前馈同时预测高斯与位姿**：SPFSplat 采用共享的 ViT 特征提取骨干网络，通过一组可学习的紧凑高斯 token 在统一的 Transformer 解码器中同时预测 3D 高斯基元属性和相机位姿。基于掩码注意力的解码器设计有效处理了稀疏视图输入下的跨视图特征聚合，使模型能够在单次前向传播中完成从图像到 3D 场景和相机参数的联合推理，推理高效且输出质量高
3. **极端视角变化下超越位姿依赖方法，获 ICCV 2025 Highlight 认可**：尽管没有使用任何位姿监督，SPFSplat 在新视角合成方面仍达到了最先进的性能，在视角变化显著且图像重叠有限的极具挑战性场景下超越了依赖几何先验训练的方法，在相对姿态估计方面表现出色。该工作被 ICCV 2025 收录为 Highlight 论文（前 10%），其衍生版本 SPFSplatV2 进一步扩展了与 VGGT 的集成应用，证明了该范式的强大生命力和实际部署价值

### 2026-08-25｜Nabla-R2D3: Effective and Efficient 3D Diffusion Alignment with 2D Rewards（基于二维奖励的高效三维扩散对齐）

**Nabla-R2D3: Effective and Efficient 3D Diffusion Alignment with 2D Rewards**
**Nabla-R2D3：基于二维奖励的高效三维扩散对齐**

**方向**：三维生成（3D Generation）/ 3D 扩散对齐　**来源**：NeurIPS 2025　**机构**：香港中文大学（深圳）× Microsoft

- **作者**：Qingming Liu, Zhen Liu, Dinghuai Zhang, Kui Jia
- **链接**：[https://arxiv.org/abs/2506.15684](https://arxiv.org/abs/2506.15684) | 项目页：[nabla-r2d3.github.io](https://nabla-r2d3.github.io/) | 代码：[GitHub](https://github.com/MobiusLqm/Nabla-R2D3) | NeurIPS 页面：[NeurIPS 2025](https://neurips.cc/virtual/2025/poster/119200)

![Nabla-R2D3 框架概览图](https://km.sankuai.com/api/file/cdn/2756902383/252814837164?contentType=0&isNewContent=false)

**核心内容**：生成高质量、符合人类偏好的 3D 资产是三维视觉与计算机图形学领域的长期挑战。尽管 3D 原生扩散模型（如 DiffSplat、GaussianCube）在直接生成三维内容方面展现出前景，但生成的资产在视觉保真度、几何精度和指令遵循方面常达不到人类预期——典型问题包括"雅努斯问题"（Janus Problem，即多面神问题）、浑浊纹理和奇怪的几何形状。根本原因在于 3D 训练数据集优先追求数量而非美学质量与物理合理性。在 2D 图像生成领域，基于人类反馈的强化学习（RLHF）已成功解决对齐问题，但将其迁移到 3D 面临关键瓶颈：高质量的 3D 偏好数据极其稀缺，无法训练稳健的 3D 奖励模型。本文提出 Nabla-R2D3（Reward from 2D for Diffusion Alignment in 3D via Nabla-GFlowNet），首个利用 2D 奖励信号对齐 3D 原生扩散模型的强化学习框架。该方法基于一个关键观察：2D 信号可以有效指导 3D 生成——通过将 3D 奖励定义为多视图 2D 奖励的数学期望，将任何可微的 2D 奖励模型的梯度回传至 3D 空间。Nabla-R2D3 建立在最近提出的 Nabla-GFlowNet 方法之上，以原则性的方式将扩散模型的得分函数与奖励梯度对齐，而非使用传统策略梯度（如 DDPO）或直接反向传播（如 ReFL、DRaFT），从而有效避免了奖励作弊（reward hacking）和先验遗忘（prior forgetting）两大顽疾。在奖励设计方面，论文融合了两类 2D 奖励：基于外观的奖励（美学评分 LAION-Aesthetic、人类偏好分数 HPSv2）用于提升视觉质量和文本-图像对齐；基于几何的奖励包括新颖的法线估计器奖励（StableNormal 预测法线与渲染法线的一致性）和深度-法线一致性（DNC）自洽奖励（从渲染深度图计算伪法线并与渲染法线对齐，无需任何外部网络）。在 DiffSplat 和 GaussianCube 两个 3D 原生扩散模型上的广泛实验表明，Nabla-R2D3 在少量微调步骤内始终实现更高奖励与更低先验遗忘：美学评分从基础模型的 4.72 提升至 6.44，超越 ReFL（5.82）和 DRaFT（5.51）；360 度可视化确认其有效解决雅努斯问题，而基线方法存在严重的多视角不一致性。该工作为 3D 生成模型与人类偏好对齐开辟了新范式，在游戏、影视、机器人仿真和电商等领域具有广泛应用前景。

**亮点**：

1. **首个用 2D 奖励对齐 3D 原生扩散模型的 RL 框架，巧妙解决 3D RLHF 数据稀缺瓶颈**：3D 偏好数据极其稀缺，无法训练稳健的 3D 奖励模型，这是 3D RLHF 的核心瓶颈。Nabla-R2D3 的突破在于将 3D 奖励定义为多视图 2D 奖励的数学期望，使任何现成的 2D 奖励模型（美学评分、HPSv2 等）的梯度都能通过渲染过程回传至 3D 空间。这一设计巧妙绕过了 3D 偏好数据缺乏的问题，首次实现了"3D 原生模型 + 2D 奖励"的对齐范式——兼得 3D 原生模型的空间一致性（解决雅努斯问题）和 2D 人类偏好模型的美学表现力
2. **Nabla-GFlowNet 梯度匹配避免奖励作弊与先验遗忘，少量步骤即可高效收敛**：传统 RL 微调扩散模型面临两大顽疾——奖励作弊（模型找到欺骗奖励系统的方式，输出高分但视觉糟糕）和先验遗忘（模型忘记如何生成多样化对象，陷入崩溃状态）。Nabla-R2D3 基于 Nabla-GFlowNet 框架，将扩散去噪过程视为概率在有向无环图中的流动，通过梯度匹配目标使模型的得分函数与奖励梯度对齐。与 DDPO（策略梯度，效率极低）和 ReFL/DRaFT（直接反向传播，易奖励作弊）不同，Nabla-R2D3 利用奖励模型的梯度信息而非稀疏标量奖励值，训练更快更稳健，在少量微调步骤内美学评分从 4.72 提升至 6.44，同时保持更低的 FID（更好先验保留）和更高 CLIP 相似度（更好文本对齐）
3. **首创法线估计器奖励与 DNC 自洽几何奖励，从根本上改善 3D 几何质量**：仅用外观奖励微调 3D 模型可能导致"画上去"的扁平细节而非真正的 3D 几何深度。论文引入两类几何奖励：法线估计器奖励利用 2D 法线估计器（StableNormal）评估渲染法线与 AI 预测法线的一致性，惩罚"纹理有深度但几何扁平"的情况；深度-法线一致性（DNC）奖励从渲染深度图计算伪法线并与渲染法线对齐，在 3D 空间中强制数学自洽，无需任何外部神经网络。DNC 是一种纯自一致性奖励，不依赖外部 3D 监督或可能不可靠的 2D 估计器，为无标注条件下改善 3D 几何质量提供了创新思路。实验证实几何奖励有效解决了雅努斯问题——Nabla-R2D3 生成的物体在 360 度旋转下保持几何一致性，而 DRaFT 等基线方法存在严重的多面神问题

### 2026-08-26｜Spann3R: 3D Reconstruction with Spatial Memory（Spann3R：基于空间记忆的三维重建）

**Spann3R: 3D Reconstruction with Spatial Memory**
**Spann3R：基于空间记忆的三维重建**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：3DV 2025 Award Candidate　**机构**：University College London (UCL)

- **作者**：Hengyi Wang, Lourdes Agapito
- **链接**：[https://arxiv.org/abs/2408.16061](https://arxiv.org/abs/2408.16061) | 项目页：[Project Page](https://hengyiwang.github.io/projects/spanner) | 代码：[GitHub](https://github.com/HengyiWang/spann3r)

**核心内容**：Spann3R 是 UCL 团队在 3DV 2025（Award Candidate）发表的论文，基于 DUSt3R 范式提出了一种从有序或无序图像集合进行密集三维重建的新方法。与 DUSt3R 仅处理双视图、多视图场景下需要基于优化的全局对齐不同，Spann3R 通过引入外部空间记忆（spatial memory）机制，学习跟踪所有先前相关的三维信息，并查询该空间记忆来预测下一帧的三维结构，从而在单次前向传播中直接预测每个图像在全局坐标系中的点图（pointmaps），无需相机参数或场景先验。Spann3R 采用 Transformer 架构，在 NVIDIA RTX 4090 上达到 65.49 FPS，相比 DUSt3R 提速约 40 倍。该方法在包含 ScanNet、Co3D、Aria、ARKitScenes、Waymo 等 15 个数据集上展示了良好的零样本泛化能力，并在 7Scenes 等基准上保持了有竞争力的重建质量。Spann3R 将增量式三维重建与外部空间记忆相结合，打破了传统方法对全局优化对齐的依赖，为实时、大规模、在线三维重建提供了新的范式。

**亮点**：

1. **外部空间记忆机制实现增量式全局一致重建，消除全局对齐需求**：传统 DUSt3R 方法仅处理双视图，多视图场景下需要基于优化的全局对齐，推理缓慢且误差逐级累积。Spann3R 创新性地引入外部空间记忆，学习跟踪所有先前相关的三维信息，并在 Transformer 解码器中查询该记忆来预测下一帧的全局点图。这一设计使 Spann3R 能够从有序或无序图像集合中直接输出全局一致的点图，彻底消除了耗时的全局优化对齐步骤，同时保证了重建结果的全局几何一致性
2. **实时性能（65 FPS），相比 DUSt3R 提速约 40 倍，支持在线流式重建**：Spann3R 在 NVIDIA RTX 4090 上实现了 65.49 FPS 的推理速度，相比 DUSt3R 的 0.78 FPS 提速约 40 倍，使 DUSt3R 系列方法从离线走向在线实时部署成为可能。这一实时性能使 Spann3R 能够支持在线流式三维重建应用——如机器人导航、AR/VR 实时建图等，为端到端几何基础模型的实时化奠定了关键基础
3. **跨 15 个数据集的零样本泛化能力，获 3DV 2025 Award Candidate 认可**：Spann3R 在包含 ScanNet、ScanNet++、WildRGBD、Co3D、Aria、ARKitScenes、BlendMVS、Waymo、TartanAir、OmniObject3D、MegaDepth、VKITTI2、Unreal、Spring、PointOdyssey 等 15 个数据集上进行了大规模训练，并在多个未见过的测试数据集上展示了良好的零样本泛化能力。该工作被 3DV 2025 收录并提名 Award Candidate，其空间记忆机制为后续在线三维重建工作（如 AMB3R 等）提供了重要的方法论参考，推动了端到端几何视觉基础模型向实时在线方向演进

### 2026-08-27｜ForgeDreamer: Industrial Text-to-3D Generation with Multi-Expert LoRA and Cross-View Hypergraph（ForgeDreamer：基于多专家 LoRA 与跨视角超图的工业文本到三维生成）

**ForgeDreamer: Industrial Text-to-3D Generation with Multi-Expert LoRA and Cross-View Hypergraph**
**ForgeDreamer：基于多专家 LoRA 与跨视角超图的工业文本到三维生成**

**方向**：三维生成（3D Generation）　**来源**：CVPR 2026 Findings　**机构**：东北大学 × 深圳大学

- **作者**：Junhao Cai, Deyu Zeng, Junhao Pang, Lini Li, Zongze Wu, Xiaopin Zhong
- **链接**：[https://arxiv.org/abs/2603.09266](https://arxiv.org/abs/2603.09266) | 项目页：[forgedreamer.github.io](https://forgedreamer.github.io/) | 代码：[GitHub](https://github.com/Junhaocai27/ForgeDreamer)

**核心内容**：现有文本到三维生成方法（如 DreamFusion、ProlificDreamer）在自然场景上取得了显著进展，但在工业应用中面临两个关键瓶颈：一是领域适配困难，传统 LoRA 融合在跨类别场景下产生知识干扰（knowledge interference），导致模型在不同工业零件类别之间泛化能力不足；二是几何推理缺陷，现有方法依赖成对一致性约束（pairwise consistency constraints），无法捕捉精密制造所需的高阶结构依赖关系。本文提出 ForgeDreamer 框架，通过两大创新解决上述问题：首先，引入多专家 LoRA 集成（Multi-Expert LoRA Ensemble）机制，将多个类别特定的 LoRA 模型通过师生蒸馏整合为统一表示，在消除知识干扰的同时实现跨类别泛化；其次，在增强语义理解的基础上，提出跨视角超图几何增强（Cross-View Hypergraph Geometric Enhancement）方法，同时捕捉跨越多个视角的结构依赖关系，确保制造级几何一致性。实验在定制的工业数据集上表明，ForgeDreamer 在语义泛化和几何保真度上均超越现有 SOTA 方法，为工业领域高精度三维零件生成提供了实用解决方案。

**亮点**：

1. **多专家 LoRA 师生蒸馏消除知识干扰，实现跨类别泛化**：传统 LoRA 微调在融合多个类别特定适配器时会产生知识干扰——不同类别的 LoRA 参数相互冲突，导致生成质量下降。ForgeDreamer 创新性地引入多专家 LoRA 集成机制，通过师生蒸馏将多个类别专家的 LoRA 知识整合进统一表示，每个专家保留其类别特异性的同时消除相互干扰，在工业零件跨类别泛化能力上显著超越现有方法，为工业领域多品类三维生成提供了高效的参数高效微调方案
2. **跨视角超图几何增强捕获高阶结构依赖，保障制造级精度**：工业零件对几何精度和拓扑正确性要求极高，传统成对一致性约束仅能捕捉两两视角间的关系，无法建模多视角联合的高阶结构依赖。ForgeDreamer 提出跨视角超图几何增强方法，将多个视角的几何信息建模为超图结构，通过超边同时连接多个视角节点，捕获跨越多个视点的高阶几何约束，确保生成结果在严格拓扑和精确物理属性上达到制造级标准
3. **面向工业落地的实用框架，CVPR 2026 Findings 认可**：不同于仅关注自然场景的现有方法，ForgeDreamer 直接面向工业应用中的实际瓶颈（领域适配和几何精度），设计了完整可行的技术路线。在定制的工业数据集上的大量实验验证了方法的有效性和实用性——在语义泛化能力和几何保真度两个维度上均超越现有 SOTA 方法，获得 CVPR 2026 Findings 认可，为三维生成技术在精密制造、工业设计等领域的真正落地提供了重要的技术参考

### 2026-08-28｜SR3R: Rethinking Super-Resolution 3D Reconstruction With Feed-Forward Gaussian Splatting（SR3R：重新思考基于前馈高斯泼溅的超分辨率三维重建）

**SR3R: Rethinking Super-Resolution 3D Reconstruction With Feed-Forward Gaussian Splatting**
**SR3R：重新思考基于前馈高斯泼溅的超分辨率三维重建**

**方向**：3D Gaussian Splatting / 前馈三维超分辨率重建　**来源**：CVPR 2026　**机构**：武汉大学 × 武汉工程大学 × 山东大学

- **作者**：Xiang Feng, Xiangbo Wang, Tieshi Zhong, Chengkai Wang, Yiting Zhao, Tianxiang Xu, Zhenzhong Kuang, Feiwei Qin, Xuefei Yin, Yanming Zhu
- **链接**：[https://arxiv.org/abs/2602.24020](https://arxiv.org/abs/2602.24020) | 项目页：[xiangfeng66.github.io/SR3R](https://xiangfeng66.github.io/SR3R/) | 代码：[GitHub](https://github.com/xiangfeng66/SR3R)

![SR3R Teaser](https://km.sankuai.com/api/file/cdn/2756902383/253383252129?contentType=0&isNewContent=false)

**核心内容**：三维超分辨率（3DSR）旨在从低分辨率多视图图像重建高分辨率三维场景。现有方法依赖密集低分辨率输入和逐场景优化，其高频先验完全继承自预训练的二维超分模型，严重限制了重建保真度、跨场景泛化能力和实时可用性。本文提出将 3DSR 重新定义为从稀疏低分辨率视图到高分辨率 3DGS 表示的直接前馈映射，使模型能够从大规模多场景数据中自主学习三维特有的高频几何与外观先验，从根本上改变了 3DSR 获取高频知识的方式，实现了对未见场景的强泛化。具体而言，SR3R 提出前馈框架通过学习的映射网络直接从稀疏 LR 视图预测 HR 3DGS 表示；引入高斯偏移学习（Gaussian offset learning）和特征精炼（feature refinement）稳定重建并锐化高频细节。SR3R 具有即插即用特性，可与任意前馈 3DGS 重建骨干网络搭配使用——骨干网络提供 LR 3DGS 支架，SR3R 将其上采样为 HR 3DGS。在三大基准上的大量实验表明，SR3R 超越现有 SOTA 3DSR 方法，甚至在某些未见场景上超越了 SOTA 逐场景优化方法。

**亮点**：

1. **重新定义 3DSR 为前馈映射，摆脱对 2D 超分模型的依赖**：传统 3DSR 方法的高频先验完全来自预训练的 2D 超分模型，这种间接迁移导致三维特有的高频几何信息无法被有效利用。SR3R 将 3DSR 重新定义为从稀疏 LR 视图到 HR 3DGS 的直接前馈映射，使模型能够从大规模多场景数据中自主学习 3D 特有的高频几何与外观先验，从根本上解决了跨场景泛化不足的问题，即使仅有两张低分辨率照片也能在 1.7 秒内直接预测出精细的高分辨率三维高斯场景
2. **高斯偏移学习与特征精炼，即插即用增强任意前馈 3DGS 骨干**：SR3R 提出的高斯偏移学习和特征精炼模块能够有效稳定重建过程并锐化高频细节，且具备出色的通用性——无需修改底层重建网络架构，即可作为即插即用模块与任意前馈 3DGS 重建骨干（如 pixelSplat、VGGT 等）搭配使用，为其提供从 LR 到 HR 的上采样能力，为前馈式三维重建模型提供了通用的超分辨率增强范式
3. **零样本泛化能力卓越，超越 SOTA 逐场景优化方法**：SR3R 在三个基准上的大量实验中展现出强大的零样本泛化能力——不仅在已知场景上超越现有 SOTA 3DSR 方法，更在部分未见场景上超越了专门设计的 SOTA 逐场景优化方法，证明了前馈学习范式在三维超分辨率任务上的巨大潜力，为实际应用中的实时高分辨率三维重建提供了可行的技术路径

### 2026-08-31｜GGPT: Geometry Grounded Point Transformer（GGPT：几何引导的点 Transformer）

**GGPT: Geometry Grounded Point Transformer**
**GGPT：几何引导的点 Transformer**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：CVPR 2026　**机构**：ETH Zurich

- **作者**：Yutong Chen, Yiming Wang, Xucong Zhang, Sergey Prokudin, Siyu Tang
- **链接**：[https://arxiv.org/abs/2603.11174](https://arxiv.org/abs/2603.11174) | 项目页：[Project Page](https://chenyutongthu.github.io/research/ggpt) | 代码：[GitHub](https://github.com/ChenYutongTHU/GGPT)

![GGPT Teaser](https://km.sankuai.com/api/file/cdn/2756902383/253635713373?contentType=0&isNewContent=false)

**核心内容**：近期前馈网络通过直接从 RGB 图像预测稠密点图，在稀疏视图三维重建中取得了显著进展。然而，由于缺乏显式的多视图几何约束，这些方法往往存在几何不一致性和细粒度精度不足的问题。本文提出 Geometry-Grounded Point Transformer (GGPT)，一种通过可靠的稀疏几何引导来增强前馈重建的框架。首先，论文提出基于密集特征匹配和轻量级几何优化的改进 Structure-from-Motion 管线，从稀疏输入视图中高效估计准确的相机位姿和局部三维点云；在此基础上，提出几何引导的三维点 Transformer，利用优化的引导编码在显式稀疏几何监督下精炼稠密点图。广泛的实验表明，该方法提供了一种将几何先验与前馈稠密预测相融合的原则性机制，生成的重建结果既几何一致又空间完整，能够恢复精细结构并填充纹理缺失区域的空白。仅在 ScanNet++ 上以 VGGT 预测进行训练，GGGPT 即可跨架构和数据集泛化，在域内和域外设置下均显著超越现有 SOTA 前馈三维重建模型。

**亮点**：

1. **改进 SfM 管线 + 3D Point Transformer，为前馈重建引入可靠的稀疏几何引导**：GGGPT 提出了一种改进的轻量 SfM 管线（密集匹配 + 稀疏 BA + DLT 三角化）来获取几何一致的稀疏点云，然后利用 3D Point Transformer 在三维空间中直接融合稀疏几何引导与前馈稠密预测进行残差精炼。这种显式的多视图几何约束有效解决了前馈模型固有的几何不一致性问题，使模型能够恢复精细结构并在纹理缺失区域完成几何填充，为前馈重建与经典几何方法的融合提供了新的范式
2. **仅在 ScanNet++ 上训练即可跨架构泛化，显著提升 VGGT 等多种前馈模型的重建精度**：GGGPT 的独特优势在于其极强的跨架构泛化能力——仅在 ScanNet++ 数据集上以 VGGT 预测进行训练，即可直接应用于增强 VGGT、π³、Fast3R 等多种不同架构的前馈重建模型，在域内和域外数据集上均实现显著精度提升。这种"一次训练、多处受益"的特性使 GGPT 成为前馈三维重建领域的通用增强模块，为工业级部署提供了高效且经济的解决方案
3. **优化的引导编码机制，将稀疏几何先验与前馈稠密预测深度融合**：GGGPT 设计了优化的引导编码（optimised guidance encoding）机制，将稀疏 SfM 点云的信息有效注入到稠密点图精炼过程中。这种编码方式能够精确表达局部几何结构的置信度和空间分布，使 Transformer 在精炼过程中能够自适应地信任高置信度的稀疏几何区域、同时修正低置信度的稠密预测区域，实现稀疏几何与稠密预测的最优融合，在恢复场景精细结构和保证全局几何一致性之间取得了出色的平衡

### 2026-09-01｜SpeeDe3DGS: Speedy Deformable 3D Gaussian Splatting with Temporal Pruning and Motion Grouping（SpeeDe3DGS：基于时序剪枝与运动分组的快速可变形三维高斯泼溅）

**SpeeDe3DGS: Speedy Deformable 3D Gaussian Splatting with Temporal Pruning and Motion Grouping**
**SpeeDe3DGS：基于时序剪枝与运动分组的快速可变形三维高斯泼溅**

**方向**：3D Gaussian Splatting / 动态场景重建　**来源**：CVPR 2026　**机构**：University of Maryland, College Park

- **作者**：Allen Tu, Haiyang Ying, Alex Hanson, Yonghan Lee, Tom Goldstein, Matthias Zwicker
- **链接**：[https://arxiv.org/abs/2506.07917](https://arxiv.org/abs/2506.07917) | 项目页：[speede3dgs.github.io](https://speede3dgs.github.io/)

![SpeeDe3DGS Teaser](https://km.sankuai.com/api/file/cdn/2756902383/253835666640?contentType=0&isNewContent=false)

**核心内容**：动态三维高斯泼溅（3DGS）扩展通过神经运动场实现了高质量的四维场景重建，但每个高斯基元都需要进行神经推理，导致计算成本极高——典型动态 3DGS 模型的渲染速度仅约 20 FPS，严重制约了其在实时应用中的部署。本文提出 SpeeDe3DGS，一个通用的动态 3DGS/4DGS 加速管线，通过三个互补模块大幅减少冗余神经推理：时序敏感性剪枝（Temporal Sensitivity Pruning, TSP）通过时间聚合的敏感性分析去除对渲染贡献低的高斯基元；时序敏感性采样（Temporal Sensitivity Sampling, TSS）通过扰动时间戳来抑制漂浮物伪影；运动分组（Motion Grouping）通过 SE(3) 蒸馏将多个高斯的形变推理共享为组级推理，大幅降低单个高斯的形变计算成本。实验表明，SpeeDe3DGS 在 DeformableGS 基础上将渲染速度从 20 FPS 提升至 276 FPS（13.71× 加速），同时保持与原始模型相当的渲染质量，使动态 3DGS 的实时渲染成为现实。

**亮点**：

1. **三模块协同实现 13.71× 渲染加速，将动态 3DGS 从 20 FPS 提升至 276 FPS**：SpeeDe3DGS 通过时序敏感性剪枝（TSP）、时序敏感性采样（TSS）和运动分组（Motion Grouping）三个互补模块的协同作用，在 DeformableGS 基础上实现了 13.71× 的渲染加速——从约 20 FPS 提升至 276 FPS，同时保持与原始动态 3DGS 模型相当的渲染质量。这一突破性性能使动态 3DGS 首次具备了实时渲染能力，为动态场景的实时交互式应用（如 VR/AR、机器人导航、自动驾驶仿真等）奠定了关键基础
2. **时序敏感性剪枝与采样机制，有效解决动态场景特有的过参数化与漂浮物问题**：动态 3DGS 模型存在严重的过参数化问题——大量高斯基元在时间维度上冗余，且静态场景的敏感度剪枝方法无法处理动态场景中"在观测帧表现正常、外推到未见时刻就漂移"的问题。SpeeDe3DGS 提出时间聚合的敏感性分析机制，通过在时间维度上累积梯度来准确评估每个高斯对渲染质量的贡献，并通过时间戳扰动来检测和抑制漂浮物伪影，有效解决了动态场景特有的冗余和伪影问题
3. **SE(3) 运动蒸馏实现组级形变推理，大幅降低单个高斯的形变计算成本**：动态 3DGS 中每个高斯都需要独立进行神经形变推理，这是计算瓶颈的主要来源。SpeeDe3DGS 提出运动分组机制，通过 SE(3) 蒸馏将多个空间相邻且运动模式相似的高斯分组，共享组级形变推理结果，大幅降低了单个高斯的形变计算成本。这种组级推理策略在保持形变精度的同时显著提升了计算效率，为动态场景的高效表示和渲染提供了新的技术路径

### 2026-09-02｜SPE-MVS: Spatial Position Encoding Enhanced Multi-View Stereo with Monocular Depth Priors（SPE-MVS：基于单目深度先验的空间位置编码增强多视图立体）

**SPE-MVS: Spatial Position Encoding Enhanced Multi-View Stereo with Monocular Depth Priors**
**SPE-MVS：基于单目深度先验的空间位置编码增强多视图立体**

**方向**：多视图立体重建（MVS / Dense Matching）　**来源**：CVPR 2026　**机构**：匿名（双盲评审中）

- **作者**：Wang 等（CVPR 2026 双盲评审）
- **链接**：[CVPR 2026 Open Access](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_SPE-MVS_Spatial_Position_Encoding_Enhanced_Multi-View_Stereo_with_Monocular_Depth_CVPR_2026_paper.html) | 代码：[GitHub](https://github.com/bdwsq1996/SPE-MVS)

**核心内容**：学习型多视图立体（MVS）方法过度依赖视图间的光度相似度来表征匹配相似度，在弱纹理区域和非朗伯表面上表现不佳。SPE-MVS 提出了一种通过空间位置编码（SPE）增强的 MVS 框架，利用度量单目深度先验为每个视角的每个像素构造统一坐标系下的"空间位置编码"，将其和图像一起输入特征提取与代价体构建流程。核心创新包括四大模块：（1）空间位置编码（SPE）：利用 COLMAP 稀疏深度配合 Prior Depth Anything（PDA）单目深度模型生成度量单目深度图，将各视角像素反投影到参考视坐标系下并归一化为逐像素 3D 坐标；（2）光度-空间混合特征提取器（PSHF）：双分支融合 FPN 结构，分别对图像和 SPE 进行特征提取与聚合，生成多尺度混合特征；（3）SPE 增强代价体构建（SPEC）：在传统的特征相似度代价体基础上，新增基于 SPE 平方差的空间位置相似度代价体，二者融合后形成增强代价体；（4）单目深度引导增强（MDGE）：通过单目特征增强（MFE）和单目深度增强（MDE）两阶段串行细化概率图，将单目先验的"表面平滑"特性注入 MVS。实验表明，SPE-MVS 在 DTU 数据集上取得 Overall 0.272mm、Completeness 0.220mm 的 SOTA 成绩，在 Tanks & Temples Intermediate 和 Advanced 集上的 Mean F1 分别达到 69.13 和 44.72，全面超越现有方法。

**亮点**：

1. **首创"空间位置相似度"作为与光度互补的新匹配信号，从根源缓解对光度一致性的依赖**：MVS 几十年来几乎将匹配信号完全押注在光度相似度上，在弱纹理/非朗伯面等光度一致性假设失效的区域表现差。SPE-MVS 用归一化 3D 位置的平方差构造出一路与光度正交的相似度信号，在光度失效处依然可判别——位置对得上的像素，平方差自然小。这是一条可直接嫁接到任意 MVS 代价体框架的通用增量模块，思路简洁但效果显著
2. **"全视角 + 全像素"充分利用单目深度先验，将单目线索榨干到每个视角、每个像素**：相比 MonoMVSNet 仅在参考视图使用单目线索来优化深度搜索范围，SPE-MVS 为所有视角都构建逐像素 SPE，既进入特征提取又进入代价体构建，将单目先验用得更彻底。消融实验证实：PSHF 和 SPEC 两个与 SPE 直接相关的模块主要拉动 Completeness（从 0.254 降至 0.220/0.236），验证了"空间位置信息专治困难区的重建残缺"
3. **概率图层面的两阶段细化（MFE→MDE），从"特征"和"深度"两个角度分步注入单目先验**：MDGE 模块设计了串行两步细化——先利用高层单目特征增强概率图（MFE），再利用单目深度进一步强调几何一致性（MDE）。这种分阶段、分模态的细化设计避免了一股脑拼进去的粗糙融合，从特征和深度两个互补角度逐步将单目先验的"表面平滑"特性灌进 MVS。实验表明 MFE 贡献更大（Overall 从 0.279 优化到 0.274），整体管线在 DTU + T&T 双基准上全面 SOTA

### 2026-09-04｜MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion（MonST3R：在运动场景中估计几何的简单方法）

**MonST3R: A Simple Approach for Estimating Geometry in the Presence of Motion**
**MonST3R：在运动场景中估计几何的简单方法**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）／动态场景几何　**来源**：ICLR 2025　**机构**：UC Berkeley × Google DeepMind × UC San Diego

- **作者**：Junyi Zhang, Charles Herrmann, Junhwa Hur, Varun Jampani, Trevor Darrell, Forrester Cole, Deqing Sun, Ming-Hsuan Yang
- **链接**：[https://arxiv.org/abs/2410.03825](https://arxiv.org/abs/2410.03825) | 项目页：[monst3r-project.github.io](https://monst3r-project.github.io/) | 代码：[GitHub](https://github.com/Junyi42/monst3r)

![MonST3R Teaser](https://km.sankuai.com/api/file/cdn/2756902383/254409041409?contentType=0&isNewContent=false)

**核心内容**：提出 MonST3R（Motion DUSt3R），一种“几何优先”（geometry-first）的动态场景几何估计方法，将 DUSt3R 的点图（pointmap）回归表示从静态场景直接扩展到动态场景。核心洞察在于：只需为每个时间步直接估计点图，即可将 DUSt3R 的静态表示自然适配到动态场景，从而以预前馈方式同时输出时变动态点云、逐帧相机位姿与内参。与依赖多阶段流水线（将问题分解为深度、光流等子任务再拼接）或全局优化的传统方法不同，MonST3R 无需显式建模任何运动表示（如光流、轨迹），而是将动态几何估计视为在有限动态数据上的微调任务，识别并策略性利用多个带深度标签的动态视频数据集进行训练。MonST3R 在视频深度估计、相机位姿估计等下游任务上展现出强大的鲁棒性与效率，全面超越现有方法，并首次展示前馈 4D 动态重建的可行性，为动态场景几何基础模型开辟了新方向。

**亮点**：

1. **几何优先范式，统一处理动态场景**：直接为每个时间步估计点图，避免传统“深度+光流分解再拼接”多阶段流水线的误差累积，方法简洁且端到端可训练，将 DUSt3R 的静态点图表示自然推广到动态场景，是该系列从静态走向动态的关键一步
2. **无需显式运动表示，建模大幅简化**：仅通过点图回归就将 DUSt3R 从静态扩展到动态，无需光流、轨迹等显式运动先验，也无需多任务分解，极大简化了动态场景几何估计的建模复杂度，在有限的动态深度数据上通过微调即可取得显著效果
3. **下游任务 SOTA + 前馈 4D 重建，奠定动态几何基础模型**：在视频深度估计、相机位姿估计等下游任务上全面超越现有方法（鲁棒性与效率兼得），并首次展示前馈 4D 动态重建的可行性，为动态场景几何基础模型开辟了新方向

### 2026-09-07｜RTG-SLAM: Real-time 3D Reconstruction at Scale using Gaussian Splatting（基于高斯溅射的大规模实时三维重建）

**RTG-SLAM: Real-time 3D Reconstruction at Scale using Gaussian Splatting**
**RTG-SLAM：基于高斯溅射的大规模实时三维重建**

**方向**：SLAM / 实时三维重建（大规模 RGB-D 实时稠密重建）　**来源**：SIGGRAPH 2024（ACM TOG）　**机构**：浙江大学 CAD&CG 全国重点实验室 × 悉尼科技大学（UTS） × 百度

- **作者**：Zhexi Peng, Tianjia Shao, Yong Liu, Jingke Zhou, Yin Yang, Jingdong Wang, Kun Zhou
- **链接**：[https://arxiv.org/abs/2404.19706](https://arxiv.org/abs/2404.19706) | ACM DL：[10.1145/3658233](https://dl.acm.org/doi/10.1145/3658233) | 代码：[GitHub](https://github.com/MisEty/RTG-SLAM)

![RTG-SLAM teaser](https://km.sankuai.com/api/file/cdn/2756902383/254668883011?contentType=0&isNewContent=false)

**核心内容**：提出 RTG-SLAM（Real-time Gaussian SLAM），一套面向大规模环境、以 RGB-D 相机为输入、以 3D Gaussian Splatting 为核心地图与渲染表示的实时三维重建系统。系统包含两大核心设计：其一是紧凑高斯表示——强制每个高斯“要么不透明、要么近乎透明”，不透明高斯负责拟合表面与主颜色，近透明高斯负责修补残差颜色；同时以与颜色渲染不同的方式渲染深度，使单个不透明高斯即可很好地拟合一块局部表面区域，无需多个高斯重叠堆叠，大幅削减地图内存与计算开销。其二是高效的即时（on-the-fly）高斯优化——每帧仅面向三类像素显式添加高斯（新观测像素、颜色误差大的像素、深度误差大的像素），并将全部高斯划分为稳定/不稳定两类：能稳定拟合历史 RGBD 观测的为稳定高斯，其余为不稳定；系统仅优化不稳定高斯、仅渲染不稳定高斯占据的像素，使待优化高斯数量与待渲染像素数均大幅下降，从而在单卡上实现大规模场景的实时优化。实验表明，与当时最先进的 NeRF-based RGB-D SLAM 相比，RTG-SLAM 在取得相当高质量重建的同时速度约 2 倍、内存占用约一半，且在新视角合成真实感与相机跟踪精度上表现更优。

**亮点**：

1. **“不透明/近透明”二态高斯 + 深度渲染解耦，用单个高斯拟合局部表面**：打破 3DGS 用多个半透明高斯重叠堆叠拟合同一表面的惯性做法，强制每个高斯承担明确职责——不透明者贴合表面与主颜色，近透明者修补残差颜色；再通过与颜色渲染相解耦的深度渲染方式，让单个不透明高斯即可覆盖一整块局部表面区域，高斯数量、显存与计算量同步大幅下降，是 3DGS 走向大规模实时重建的关键表示创新
2. **稳定/不稳定高斯分级 + 三类像素增量添加，实现真正的 on-the-fly 实时优化**：将全部高斯按“能否稳定拟合历史观测”分为两级，每帧仅优化不稳定高斯、仅渲染其占据的像素，配合面向“新观测/大颜色误差/大深度误差”三类像素的定向增点策略，把待优化变量与待渲染像素都压缩到最小集合，使大规模场景下的高斯优化稳定运行于实时帧率，算法设计与工程实现高度统一
3. **大规模 RGB-D SLAM 综合性能新标杆：速度约 2×、内存约 1/2、渲染与跟踪精度更优**：在与 SOTA NeRF-based RGB-D SLAM 的对比中，RTG-SLAM 在重建质量相当的前提下速度翻倍、内存减半，同时在新视角合成真实感与相机跟踪精度上反超，验证了紧凑高斯表示在大场景实时重建中的实用价值；系统完成多个大规模场景（含 ScanNet++ 等数据集）的实时重建并开源代码，是 SIGGRAPH 2024 上 3DGS-SLAM 方向的代表性工作

### 2026-09-08｜3D Gaussian Splatting with Deferred Reflection（基于延迟着色的三维高斯反射渲染）

**3D Gaussian Splatting with Deferred Reflection**
**基于延迟着色的三维高斯反射渲染**

**方向**：3D Gaussian Splatting（反射表面 Deferred Shading）　**来源**：SIGGRAPH 2024　**机构**：浙江大学

- **作者**：Keyang Ye, Qiming Hou, Kun Zhou
- **链接**：[https://arxiv.org/abs/2404.18454](https://arxiv.org/abs/2404.18454) | ACM DL：[10.1145/3641519.3657456](https://dl.acm.org/doi/10.1145/3641519.3657456) | 项目页：[gapszju.github.io/3DGS-DR](https://gapszju.github.io/3DGS-DR/)

![3DGS-DR teaser](https://km.sankuai.com/api/file/cdn/2756902383/254890659209?contentType=0&isNewContent=false)

**核心内容**：提出一种基于延迟着色（deferred shading）的三维高斯泼溅反射渲染方法，有效解决 3D Gaussian Splatting（3DGS）在镜面反射场景中的渲染瓶颈。核心挑战来自环境光反射模型：它要求准确的表面法线，但其不连续的梯度又会反过来制约法线估计的精度，导致优化陷入局部最优。作者利用延迟着色生成的每像素反射梯度，桥接相邻高斯的优化过程，使局部近乎正确的法线估计能够像涟漪般逐渐传播，最终覆盖全部反射物体表面。具体而言，方法将渲染管线解耦为前向 splatting（生成法线、反射强度和基础颜色图）与屏幕空间延迟反射计算两个阶段，在屏幕空间获得连续且密集的反射梯度；同时引入颜色破坏（color sabotage）策略，在训练初期抑制基础颜色对反射区域的过度拟合，迫使优化器依赖反射梯度修正法线。实验表明，该方法在合成与真实场景的镜面反射对象上均显著超越现有技术与同期工作，峰值信噪比（PSNR）一致提升，且渲染帧率与原始 3DGS 几乎持平（约 80 FPS），实现了反射质量与实时性能的双重突破。

**亮点**：

1. **延迟着色框架将反射渲染与基础颜色解耦，每像素反射梯度桥接相邻高斯优化**：原始 3DGS 的前向渲染管线难以稳定拟合高频镜面反射，因为环境光反射模型对法线的梯度不连续，导致优化停滞在局部极小值。3DGS-DR 引入延迟着色管线，先通过高斯 splatting 得到法线、反射强度和基础颜色图，再在屏幕空间计算环境光反射，从而获得连续、密集的每像素反射梯度。这些梯度能够有效桥接相邻高斯的优化过程，使局部正确的法线估计像"涟漪"一样逐渐传播到整个反射表面，是对 3DGS 渲染管线的根本性扩展
2. **无需显式法线真值监督，法线估计自传播覆盖全部反射物体**：方法无需任何显式法线真值或预训练法线估计器，仅通过图像损失驱动的反射梯度，就能让法线从初始的随机/粗糙状态逐步精炼并传播至所有反射区域。配合精心设计的颜色破坏策略（在训练初期抑制基础颜色对反射区域的过度拟合），系统被迫依赖反射梯度修正法线，最终在所有反射物体上获得平滑、准确的表面法线。这种自传播机制使得方法对复杂反射物体（如汽车漆面、金属雕像、玻璃器皿）均能有效建模
3. **反射质量显著超越 SOTA 且保持实时渲染速度**：在多个合成和真实场景基准上，方法相比原始 3DGS 和同期反射建模工作（如 Ref-NeRF、ENVIDR、GaussianShader）实现了 PSNR 的一致提升，镜面反射更清晰、高光位置更准确、金属质感更真实。同时由于延迟着色管线的高效 GPU 实现，渲染帧率与原始 3DGS 几乎相同（约 80 FPS），在提升反射质量的同时未牺牲 3DGS 最核心的实时性优势，为高质量反射表面重建的实际应用奠定了基础

### 2026-09-09｜Dehallu3D: Hallucination-Mitigated 3D Generation from Single Image via Cyclic View Consistency Refinement（Dehallu3D：基于循环视图一致性细化的单图三维生成幻觉消除）

**Dehallu3D: Hallucination-Mitigated 3D Generation from Single Image via Cyclic View Consistency Refinement**
**Dehallu3D：基于循环视图一致性细化的单图三维生成幻觉消除**

**方向**：三维生成（3D Generation）　**来源**：CVPR 2026　**机构**：匿名（双盲评审中）

- **作者**：Xiwen Wang, Shichao Zhang, Hailun Zhang, Ruowei Wang, Mao Li, Chenyu Zhou, Qijun Zhao, Ji-Zhe Zhou
- **链接**：[https://arxiv.org/abs/2603.01601](https://arxiv.org/abs/2603.01601) | [CVPR 2026 Open Access](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_Dehallu3D_Hallucination-Mitigated_3D_Generation_from_a_Single_Image_via_Cyclic_CVPR_2026_paper.html)

![Dehallu3D teaser](https://km.sankuai.com/api/file/cdn/2756902383/255079059321?contentType=0&isNewContent=false)

**核心内容**：大规模三维重建模型（如 LRM、InstantMesh、One-2-3-45 等）虽然彻底改变了三维内容生成领域，但与其他大模型一样，同样存在幻觉问题——生成结果中会出现偏离输入数据的结构性离群点（如奇怪的孔洞或突起），导致 3D 打印物体畸形或虚拟场景沉浸感不足。这些幻觉主要源于现有方法从稀疏生成的多视图图像重建三维内容时，存在大视角间隙和不连续性。Dehallu3D 提出了一种即插即用的优化模块，通过两个关键约束来消除离群点：（1）**相邻一致性约束**（adjacent consistency）确保跨视图的几何连续性；（2）**自适应平滑约束**（adaptive smoothness）保留精细几何特征，避免过度平滑。此外，论文还提出了 Outlier Risk Measure（ORM）指标，从离群点角度量化三维生成的几何保真度。大量实验表明，Dehallu3D 在有效去除幻觉离群点的同时保留结构细节，实现了高保真三维生成。

**亮点**：

1. **首次系统关注并量化三维生成模型的幻觉问题，提出即插即用优化模块消除结构性离群点**：三维生成中的幻觉（孔洞、突起等结构性缺陷）长期以来被忽视，因为传统评估指标（如 PSNR、LPIPS）无法捕捉这类几何层面的不一致。Dehallu3D 首次将三维生成幻觉作为核心问题进行研究，提出的即插即用优化模块无需重新训练模型，可直接应用于现有 LRM 管线，通过相邻视图一致性约束和自适应平滑约束在几何层面消除离群点。这为三维生成模型的实际部署（尤其是 3D 打印、VR/AR 等对几何质量要求严格的应用）提供了关键的质量保障
2. **相邻一致性 + 自适应平滑双约束机制，在去除幻觉的同时保留精细几何特征**：简单的全局平滑会抹杀锐利边缘和精细结构。Dehallu3D 的核心设计在于平衡——相邻一致性约束强制跨视图几何连续，消除不合理的几何突变；自适应平滑约束则在平坦区域施加强平滑、在边缘/细节区域自动减弱平滑力度，从而在去除幻觉离群点和保持结构细节之间取得最优平衡。这种自适应机制使方法对复杂几何形状（如薄结构、锐利边缘）同样有效
3. **提出 Outlier Risk Measure（ORM）指标，填补三维生成幻觉量化评估的空白**：现有三维生成评估指标侧重于图像质量或几何精度，无法直接度量"幻觉"程度。ORM 从离群点角度量化几何保真度，为三维生成模型提供了一种新的评估维度，有助于社区更系统地研究和改进三维生成模型的几何质量，推动三维生成技术向更高可靠性和实用性的方向发展

### 2026-09-10｜π³: Permutation-Equivariant Visual Geometry Learning（π³：置换等变视觉几何学习）

**π³: Permutation-Equivariant Visual Geometry Learning**
**π³：置换等变视觉几何学习**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：ICLR 2026　**机构**：上海交通大学 × 上海人工智能实验室 × 浙江大学 × 中国科学技术大学 × 复旦大学

- **作者**：Yifan Wang, Jianjun Zhou, Haoyi Zhu, Wenzheng Chang, Yang Zhou, Zizun Li, Junyi Chen, Jiangmiao Pang, Chunhua Shen, Tong He
- **链接**：[https://arxiv.org/abs/2507.13347](https://arxiv.org/abs/2507.13347) | 项目页：[https://yyfz.github.io/pi3/](https://yyfz.github.io/pi3/) | 代码：[https://github.com/yyfz/Pi3](https://github.com/yyfz/Pi3)

![π³ teaser](https://km.sankuai.com/api/file/cdn/2756902383/255271904517?contentType=0&isNewContent=false)

**核心内容**：以 DUSt3R、VGGT 为代表的前馈视觉几何模型已经能够从任意数量视图直接推理相机参数与三维点图，但这类方法普遍将整个重建锚定在一个固定的参考视图上——网络通过参考帧将各视图的结果对齐到统一坐标系。这种归纳偏置在参考视图选择欠佳时会导致训练与推理的不稳定，甚至在参考帧失效时造成整个重建失败。π³ 提出了一种全新的思路：构建完全置换等变（permutation-equivariant）的前馈神经网络，网络中不指定任何参考帧，直接预测仿射不变的相机位姿和尺度不变的局部点图，从而在架构层面彻底消除参考视图偏置。其架构采用帧间/帧内交替注意力机制，不引入特殊相机 token 或位姿先验，仅在与相机位姿回归相关的输出端打破等变性，绝大部分计算均在等变空间中进行。这一"无偏置"设计带来三重收益：模型对输入顺序天然鲁棒（多次推理结果方差趋近于零）、训练更稳定、精度更高。π³ 在相机位姿估计、单目/视频深度估计、稠密点图重建等多项任务上全面达到 SOTA（如 Sintel、NRGBD 等基准），且无需任务专属设计。代码与模型权重已开源，GitHub 星标超 2.2k，已被 Speed3R 等后续工作作为骨干网络采用。

**亮点**：

1. **首个彻底消除固定参考视图的置换等变视觉几何基础模型**：DUSt3R/VGGT 系列均依赖参考帧作为坐标系锚点，参考视图选择欠佳时会导致不稳定甚至重建失败。π³ 通过完全置换等变架构——帧间/帧内交替注意力且不设参考帧——从架构层面消除这一归纳偏置，直接预测仿射不变相机位姿与尺度不变局部点图。这种设计与 Transformer 中"相对位置编码取代绝对位置编码"的思路异曲同工，为视觉几何基础模型的架构设计提供了全新范式
2. **对输入顺序零敏感，鲁棒性从根本上得到保障**：由于网络对输入视图的任意排列保持等变，同一组图像无论以何种顺序输入，重建结果几乎完全一致（多次推理方差趋近于零）。这与 DUSt3R/VGGT 等方法对参考帧敏感、输入顺序变化会导致结果波动的现象形成鲜明对比，使其在视频流、无序图像集合等输入顺序不可控的真实场景中具有天然的工程优势
3. **极简设计哲学 + 多任务全面 SOTA，成为后续工作的通用骨干**：π³ 不依赖特殊相机 token、位姿先验或任务专属模块，仅靠架构对称性即可在相机位姿估计、单目/视频深度估计、稠密点图重建等任务上全面超越 SOTA，证明了"少即是多"的设计价值。其开源代码与权重已被 Speed3R 等后续工作作为骨干网络即插即用，正在成为视觉几何基础模型生态中的重要基础设施

### 2026-09-11｜Direct3D-S2: Gigascale 3D Generation Made Easy with Spatial Sparse Attention（Direct3D-S2：基于空间稀疏注意力的超大规模三维生成）

**Direct3D-S2: Gigascale 3D Generation Made Easy with Spatial Sparse Attention**
**Direct3D-S2：基于空间稀疏注意力的超大规模三维生成**

**方向**：三维生成（3D Generation）　**来源**：NeurIPS 2025　**机构**：南京大学 × DreamTech × 复旦大学 × 牛津大学

- **作者**：Shuang Wu, Youtian Lin, Feihu Zhang, Yifei Zeng, Yikang Yang, Yajie Bao, Jiachen Qian, Siyu Zhu, Xun Cao, Philip Torr, Yao Yao
- **链接**：[arXiv:2505.17412](https://arxiv.org/abs/2505.17412) | 项目页：[neural4d.com](https://www.neural4d.com/research/direct3d-s2) | 代码：[GitHub](https://github.com/DreamTechAI/Direct3D-S2)

![Direct3D-S2 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/255461232125?contentType=0&isNewContent=false)

**核心内容**：使用体素表示（如符号距离函数 SDF）生成高分辨率三维形状面临巨大的计算与内存挑战。Direct3D-S2 提出了一种基于稀疏体素的可扩展三维生成框架，核心创新是空间稀疏注意力（Spatial Sparse Attention, SSA）机制——受 DeepSeek 原生稀疏注意力（NSA）启发，但针对非结构化的稀疏三维数据重新设计了块划分策略与压缩/选择/窗口模块，使 DiT 能高效处理稀疏体素内的大量 token，前向传递速度提升 3.9 倍，后向传递速度提升 9.6 倍（相比 FlashAttention-2 在 1024³ 分辨率下）。框架还提出端到端稀疏 SDF 变分自编码器（SS-VAE），在输入、潜空间和输出三个阶段保持一致的稀疏体素格式，消除了以往 3D VAE 中点云输入/1D 向量潜空间/稠密体素输出的异构表示转换开销。Direct3D-S2 仅用 8 张 GPU 即可在公开数据集上训练 1024³ 分辨率的三维生成模型——而此前 SOTA 方法训练 256³ 分辨率通常需要 32 张或更多 GPU——使超大规模三维生成真正实用且易于获取。

**亮点**：

1. **空间稀疏注意力（SSA）机制：将 NSA 从一维序列推广至非结构化稀疏三维体素，实现数量级效率提升**：现有扩散 Transformer 在稀疏体素上的全注意力计算随 token 数呈二次增长，严重制约了分辨率扩展。SSA 通过块级划分保持三维空间相干性，设计压缩、选择和窗口三个核心模块识别空间相关 token，仅对重要 token 对执行精确注意力计算。配合定制 Triton GPU 内核，在 1024³ 分辨率下实现前向 3.9× 加速和反向 9.6× 加速，使高分辨率体素级扩散训练在计算上首次可行
2. **端到端稀疏 SDF VAE（SS-VAE）：统一稀疏体素格式消除异构表示转换开销**：以往 3D VAE 采用异构表示（点云输入→1D 向量潜空间→稠密体素输出），跨模态转换引入计算瓶颈和几何近似误差。SS-VAE 采用对称编码器-解码器网络，在输入、潜空间和输出三个阶段均保持一致的稀疏体素格式，无需跨模态翻译，显著提升了训练效率、稳定性和几何保真度，为三维生成 VAE 的设计提供了新范式
3. **8 张 GPU 训练 1024³ 超大规模三维生成模型，算力门槛降低 4 倍以上**：Direct3D-S2 的 SSA + SS-VAE 组合使训练算力需求大幅降低——仅用 8 张 GPU 即可训练 1024³ 分辨率模型，而此前 SOTA 方法训练 256³ 分辨率通常需要 32+ GPU。这一突破性效率使超大规模三维生成从只有少数大型实验室能进行的研究变为广泛可及，有力推动了三维生成民主化。实验表明 Direct3D-S2 在生成质量和效率上全面超越现有方法

### 2026-09-14｜Taming 3DGS: High-Quality Radiance Fields with Limited Resources（Taming 3DGS：资源受限条件下的高质量辐射场）

**Taming 3DGS: High-Quality Radiance Fields with Limited Resources**
**Taming 3DGS：资源受限条件下的高质量辐射场**

**方向**：3DGS 渲染加速与结构优化　**来源**：SIGGRAPH Asia 2024　**机构**：Carnegie Mellon University × TU Graz

- **作者**：Saswat Subhajyoti Mallick, Rahul Goel, Bernhard Kerbl, Francisco Vicente Carrasco, Markus Steinberger, Fernando De La Torre（Bernhard Kerbl 为 3DGS 原始论文作者之一）
- **链接**：[arXiv:2406.15643](https://arxiv.org/abs/2406.15643) | ACM DL：[10.1145/3680528.3687694](https://dl.acm.org/doi/10.1145/3680528.3687694) | 项目页：[humansensinglab.github.io](https://humansensinglab.github.io/taming-3dgs/) | 代码：[GitHub](https://github.com/humansensinglab/taming-3dgs)

![Taming 3DGS 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/255730298625?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting 以快速、可解释、高保真的渲染革新了新视角合成，但其资源需求限制了可用性：在受限设备上训练性能迅速退化甚至因内存耗尽而无法完成；原始方法收敛时高斯数量不定且大量冗余，使渲染不必要地缓慢，也无法服务于期望固定大小输入的下游任务（如移动端部署）。Taming 3DGS 系统性地解决“预算约束下训练与渲染 3DGS”的挑战：一是在致密化过程中引入严格管制，采用引导式、纯构建性（purely constructive）的致密化策略，利用训练时先验（像素损失、梯度等贡献度量）计算每个高斯的重要性得分，将致密化导向能真正提升重建质量的高斯，模型大小沿受控增长曲线精确逼近用户指定的预算，全程无需大规模剪枝、消除内存峰值；二是对原 3DGS 训练流水线进行仔细分析，推导出数值等价（numerically equivalent）的梯度计算与属性更新快速方案，包括全新的一次“逐 splat”并行反向传播（per-splat backpropagation）替代原像素级并行从而消除访存冲突，并以质量保持的近似进一步压缩训练时间。实验表明：在预算设定下其质量指标与原版 3DGS 相当，而模型大小与训练时间均减少 4-5×；预算宽松时质量反超原版 3DGS，为移动设备等受限环境的新视角合成打开大门。

**亮点**：

1. **预算约束的确定性致密化：用户指定模型大小，精确收敛到目标高斯数量**：与依赖事后预算控制或剪枝的现有加速方法不同，本文设计纯构建式致密化过程——沿二次递减增长曲线持续新增高斯直至精确达到预设预算，确定性训练调度使最终高斯数量可控且可预期，全程无剪枝、无冗余高斯堆积、无训练内存峰值，天然适配期望固定大小输入的下游任务与部署场景
2. **多维度分数引导：让每一个高斯都物尽其用**：融合像素损失、几何梯度、高斯属性变化与显著性信息综合评估每个高斯的重建贡献，致密化始终定向发生在高价值区域，支持感兴趣区域优先级加权；在极低高斯预算下仍能保障渲染质量，并可与 Mip-Splatting 等正交改进自由组合
3. **数值等价的训练流水线加速：逐 splat 并行反向传播消除访存冲突**：对原 3DGS 反向传播的像素级并行方式进行深入分析，提出替代的 per-splat 并行化及其他数值等价的梯度/属性更新方案，在结果完全一致的前提下显著降低训练时间，配合质量保持的近似优化进一步提效，最终实现模型大小与训练时间的 4-5× 同步缩减，把 3DGS 训练带入消费级/移动级资源区间

### 2026-09-15｜MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-View Images（MVSplat：从稀疏多视图图像高效重建三维高斯泼溅）

**MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-View Images**
**MVSplat：从稀疏多视图图像高效重建三维高斯泼溅**

**方向**：多视图稠密匹配与三维重建（MVS / Dense Matching）　**来源**：ECCV 2024　**机构**：Monash University × ETH Zürich × University of Oxford × University of Tübingen × NTU

- **作者**：Yuedong Chen, Haofei Xu, Chuanxia Zheng, Bohan Zhuang, Marc Pollefeys, Andreas Geiger, Tat-Jen Cham, Jianfei Cai
- **链接**：[arXiv:2403.14627](https://arxiv.org/abs/2403.14627) | ECCV 2024：[10.1007/978-3-031-72664-4_21](https://doi.org/10.1007/978-3-031-72664-4_21) | 项目页：[donydchen.github.io](https://donydchen.github.io/mvsplat/) | 代码：[GitHub](https://github.com/donydchen/mvsplat)

![MVSplat 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/255967037623?contentType=0&isNewContent=false)

**核心内容**：MVSplat 提出一种高效的前馈式三维重建模型：输入稀疏多视图图像，直接预测“干净”的 3D 高斯（feed-forward 3DGS），无需逐场景优化。其核心在于用代价体积（cost volume）精准定位高斯中心——通过平面扫描（plane sweeping）沿多条深度假设构建跨视角特征相似性代价体积，将其中蕴含的几何线索用于深度估计，再由估计出的深度图反投影得到 3D 高斯中心，同时联合学习不透明度、协方差与颜色等其余高斯参数，全程仅依赖光度监督。与同期 SOTA 方法 pixelSplat 采用的“逐视图深度回归 + 双视角单目深度拼接”范式不同，MVSplat 的代价体积显式建模跨视角对应关系，几何定位更准确、高斯更干净。在 RealEstate10K 与 ACID 基准上，MVSplat 以最快的前馈推理速度（22 fps）达到 SOTA 重建质量；相比 pixelSplat，参数量减少 10×、推理速度快 2 倍以上，同时外观与几何质量更高、跨数据集泛化更强。该工作以“代价体积 + 高斯泼溅”的简洁结合成为稀疏视图前馈重建的经典基线，并被 MVSplat360、DepthSplat、MVSGaussian 等大量后续工作沿用扩展。

**亮点**：

1. **平面扫描代价体积精准定位高斯中心，将 MVS 的几何强先验引入前馈 3DGS**：与 pixelSplat 逐视图回归深度再拼接的单目范式不同，MVSplat 在参考视角上沿深度假设构建跨视图特征相似性代价体积，显式编码多视图对应关系，深度估计更准、3D 高斯中心更干净，仅靠光度监督即可端到端学习全部高斯参数
2. **极致高效：参数量仅为 pixelSplat 约 1/10，推理速度 2 倍以上（22 fps）**：轻量代价体积与高斯头设计大幅降低计算与存储开销，在 RealEstate10K/ACID 上以最快前馈速度达到 SOTA，让秒级稀疏视图重建成为现实，为实时与移动端部署奠定基础
3. **强跨数据集泛化，成为 feed-forward 3DGS 的事实标准基线**：在跨域数据上外观与几何质量均优于 pixelSplat，其“代价体积 + 高斯泼溅”范式被 MVSplat360、DepthSplat、MVSGaussian 等大量后续工作沿用扩展，深刻影响了稀疏视图重建与可泛化 3DGS 方向的发展

### 2026-09-16｜MoGe-2: Accurate Monocular Geometry with Metric Scale and Sharp Details（MoGe-2：具有度量尺度与清晰细节的精确单目几何估计）

**MoGe-2: Accurate Monocular Geometry with Metric Scale and Sharp Details**
**MoGe-2：具有度量尺度与清晰细节的精确单目几何估计**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models）　**来源**：NeurIPS 2025　**机构**：中国科学技术大学 × 微软研究院（Microsoft Research）× 清华大学

- **作者**：Ruicheng Wang, Sicheng Xu, Yue Dong, Yu Deng, Jianfeng Xiang, Zelong Lv, Guangzhong Sun, Xin Tong, Jiaolong Yang
- **链接**：[arXiv:2507.02546](https://arxiv.org/abs/2507.02546) | 项目页：[wangrc.site/MoGe2Page](https://wangrc.site/MoGe2Page/) | 代码：[GitHub (microsoft/MoGe)](https://github.com/microsoft/MoGe)

![MoGe-2 论文主图：综合评估排名对比](https://km.sankuai.com/api/file/cdn/2756902383/256161663829?contentType=0&isNewContent=false)

**核心内容**：MoGe-2 是一个先进的开放域单目几何估计模型，能够从单张图像直接恢复具有度量尺度（metric scale）的三维点图。方法建立在其前身 MoGe（CVPR 2025 Oral）的仿射不变点图（affine-invariant point map）表示之上，重点解决两大问题：其一，如何在保留仿射不变表示所提供的相对几何精度的同时，将其扩展为度量几何预测——MoGe-2 将度量尺度与仿射不变点图解耦，仅额外回归一个全局尺度因子即可获得真实物理尺度的点云，有效缓解了单目几何中固有的焦距-距离模糊性问题；其二，作者发现真实训练数据（如 LiDAR 扫描）中的噪声与误差会显著削弱预测几何的细节粒度，为此提出了统一的数据精炼（data refinement）方法，利用合成数据的锐利标注对来自不同源的真实数据进行过滤与补全，在保持整体精度的同时显著增强重建几何的边界锐度与细节层次。模型在大规模混合数据集上训练，在 10 个评估数据集的相对几何误差、7 个数据集的度量精度以及边界锐度（F1 分数）上全面超越 Depth Pro、UniDepth V2 等主流方法，首次同时实现精确相对几何、精准度量尺度与细粒度细节恢复三项能力，且推理延迟仅约 60ms（A100, FP16, ViT-L），模型与代码已全面开源。

**亮点**：

1. **解耦式度量尺度扩展，兼得相对精度与真实尺度**：不在仿射不变表示与度量预测之间做取舍——保留 MoGe 仿射不变点图的强泛化与高相对精度，仅解耦地预测单一全局尺度因子即可获得度量点云，缓解焦距-距离模糊性问题，为 SLAM、自动驾驶、具身智能等需要真实物理尺度的应用提供可靠输入
2. **统一数据精炼管线，突破真实数据噪声导致的细节退化**：首次系统性指出并解决“真实标注噪声削弱预测几何细节粒度”的问题——用合成数据训练的保边补全模型对多源真实数据（LiDAR、SfM 点云等）进行噪声过滤与缺失区域补全，使模型学得发丝级、细线级的锐利几何细节，该数据策略对其他几何基础模型训练同样具有借鉴意义
3. **首次同时实现相对几何、度量尺度、细节锐度三重最优，兼顾实用效率**：在 10 个数据集的相对几何、7 个数据集的度量精度及边界 F1 分数上全面领先 Depth Pro、UniDepth V2 等 SOTA 方法，同时保持约 60ms 的单图推理速度与 326M 参数的轻量规模，MoGe 系列已成为单目几何基础模型的重要开源标杆

### 2026-09-17｜L4GM: Large 4D Gaussian Reconstruction Model（L4GM：大型四维高斯重建模型）

**L4GM: Large 4D Gaussian Reconstruction Model**
**L4GM：大型四维高斯重建模型**

**方向**：4D 动态场景重建 / 4D 生成（4D Dynamic Scene Reconstruction & 4D Generation）　**来源**：NeurIPS 2024（poster）　**机构**：NVIDIA（Toronto AI Lab）× 多伦多大学 × UT Austin × CMU × MIT × 南洋理工大学（NTU S-Lab）

- **作者**：Jiawei Ren, Kevin Xie, Ashkan Mirzaei, Hanxue Liang, Xiaohui Zeng, Karsten Kreis, Ziwei Liu, Antonio Torralba, Sanja Fidler, Seung Wook Kim, Huan Ling
- **链接**：[arXiv:2406.10324](https://arxiv.org/abs/2406.10324) | OpenReview：[openreview.net/forum?id=PSPtj26Lbp](https://openreview.net/forum?id=PSPtj26Lbp)

![L4GM 论文主图：单目视频单次前馈生成可动画 4D 高斯资产](https://km.sankuai.com/api/file/cdn/2756902383/256345209100?contentType=0&isNewContent=false)

**核心内容**：L4GM 是首个 4D 大型重建模型（4D Large Reconstruction Model），能够从单目视频输入出发，在单次前向传播中约 1 秒生成可动画的 4D 物体（逐帧 3D 高斯表示）。方法直接构建在预训练 3D 大型重建模型 LGM（ECCV 2024 Oral）之上：在 LGM 骨干中插入时序自注意力（temporal self-attention）层，从低帧率采样的视频帧逐帧预测 3DGS 表示，并通过逐时间步的多视图渲染损失训练保证跨时间一致性；最后训练一个插值模型在相邻帧的 3DGS 表示之间生成中间帧，将表示上采样到更高帧率以获得时间平滑的动画。训练方面，作者从 Objaverse 精选渲染构建了大规模 4D 多视图视频数据集：覆盖 44K 多样化物体、110K 个动画、48 个视角，共 1200 万视频、3 亿帧，为前馈式 4D 重建奠定了关键的数据基础。仅用合成数据训练的 L4GM 在真实野外视频上展现出很强的泛化能力，可生成高质量动画 3D 资产。

**亮点**：

1. **首个 4D 大型重建模型，秒级前馈生成动画资产**：将 LGM 的前馈 3D 重建范式扩展到时间维度，单次前向传播约 1 秒即可从单目视频生成可渲染动画的逐帧 3D 高斯表示，相比依赖逐场景 SDS 优化、动辄数十分钟到数小时的 4D 生成方法加速两到三个数量级
2. **大规模 4D 多视图视频数据集，填补前馈 4D 重建的数据空白**：从 Objaverse 精选 44K 物体与 110K 动画，以 48 视角渲染出 1200 万视频、3 亿帧规模的训练数据，为后续前馈式 4D / 动态重建研究提供了可复用的数据基础
3. **时序自注意力 + 插值上采样保证时间平滑，合成数据训练真实场景可用**：在 LGM 骨干中加入时序自注意力学习跨时间一致性，配合逐时间步多视图渲染监督，再训练插值模型对 3DGS 表示进行帧率上采样；仅在合成数据上训练即可较好泛化到真实野外视频，验证了前馈 4D 重建路线的可行性

### 2026-09-18｜GOF: Gaussian Opacity Fields — Efficient Adaptive Surface Reconstruction in Unbounded Scenes（GOF：无界场景中高效自适应的表面重建）

**Gaussian Opacity Fields: Efficient Adaptive Surface Reconstruction in Unbounded Scenes**
**GOF：无界场景中高效自适应的表面重建**

**方向**：3DGS 表面重建（3DGS Surface Reconstruction）　**来源**：SIGGRAPH Asia 2024（Journal Track，ACM TOG）　**机构**：图宾根大学（University of Tübingen）× 图宾根 AI 中心（Tübingen AI Center）

- **作者**：Zehao Yu, Torsten Sattler, Andreas Geiger
- **链接**：[arXiv:2404.10772](https://arxiv.org/abs/2404.10772) | 项目页：[niujinshuchong.github.io/gaussian-opacity-fields](https://niujinshuchong.github.io/gaussian-opacity-fields/) | 代码：[github.com/autonomousvision/gaussian-opacity-fields](https://github.com/autonomousvision/gaussian-opacity-fields)

![GOF 论文主图：Gaussian Opacity Fields 直接从 3DGS 识别 level set 提取高质量表面](https://km.sankuai.com/api/file/cdn/2756902383/256521871232?contentType=0&isNewContent=false)

**核心内容**：GOF（Gaussian Opacity Fields）面向无界场景的高效、高质量、自适应表面重建。3D 高斯显式且相互独立的特性使其难以直接用于表面重建，此前工作（如 SuGaR、2DGS）大多依赖 Poisson 重建或 TSDF 融合间接提取网格。GOF 从基于光线追踪（ray-tracing）的 3DGS 体渲染出发，推导出沿光线的 Gaussian Opacity Field（不透明度场），从而能够直接从 3D 高斯中识别其 level set 来提取几何，无需任何后处理融合步骤；同时将高斯的表面法线近似为光线-高斯相交平面（唯一确定的平面）的法线，并据此施加正则化约束，显著提升几何质量。在网格提取方面，GOF 利用 3D 高斯自身诱导四面体网格（通过对高斯中心投影进行 2D Delaunay 三角化再提升），使网格分辨率自适应场景复杂度，再用 Marching Tetrahedra 从不透明度场中高效提取紧凑网格。GOF 在表面重建与新视角合成上全面超越已有 3DGS 系方法（DTU、Tanks and Temples、Mip-NeRF 360 等基准），并在质量与速度上达到甚至超越 NeuS2、Neuralangelo 等神经隐式方法。

**亮点**：

1. **首个直接从 3DGS 识别 level set 的表面提取方法，摆脱 Poisson/TSDF 后处理**：基于 ray-tracing 式体渲染推导不透明度场，发现沿光线不透明度从 0 到 1 的突变位置即为几何表面，可直接从 3D 高斯中提取 level set，是 3DGS 表面重建范式的重要转变
2. **光线-高斯相交平面法线近似 + 有效正则化，大幅提升几何质量**：提出用唯一确定的光线-高斯交平面法线近似高斯表面法线，配合深度法线一致性等正则化约束，在无界场景上显著改善法线与深度质量，且无需改变 3DGS 的高效光栅化训练
3. **高斯诱导的自适应 Marching Tetrahedra，网格紧凑且高效**：四面体网格由 3D 高斯自身诱导生成，分辨率随场景复杂度自适应，避免固定分辨率网格的冗余；最终网格提取质量与速度均达到或超越神经隐式 SOTA（如 NeuS2、Neuralangelo），兼顾实时渲染与高质量表面

### 2026-09-21｜RGBD GS-ICP SLAM（RGBD GS-ICP SLAM：G-ICP 与 3DGS 共享单一高斯地图的高效稠密视觉 SLAM）

**RGBD GS-ICP SLAM**
**RGBD GS-ICP SLAM：基于广义迭代最近点与三维高斯泼溅融合的高效稠密视觉 SLAM**

**方向**：SLAM / 实时三维重建（SLAM / Real-Time 3D Reconstruction）　**来源**：ECCV 2024　**机构**：成均馆大学（Sungkyunkwan University）

- **作者**：Seongbo Ha, Jiung Yeon, Hyeonwoo Yu
- **链接**：[arXiv:2403.12550](https://arxiv.org/abs/2403.12550) | 代码：[github.com/Lab-of-AI-and-Robotics/GS_ICP_SLAM](https://github.com/Lab-of-AI-and-Robotics/GS_ICP_SLAM)

![RGBD GS-ICP SLAM 论文主图：整体系统 PSNR-FPS 对比，跟踪速度与渲染质量双 SOTA](https://km.sankuai.com/api/file/cdn/2756902383/256900701694?contentType=0&isNewContent=false)

**核心内容**：RGBD GS-ICP SLAM 针对 3DGS 系 SLAM 的一个根本问题：现有方法虽然利用了 3DGS 的高速光栅化渲染，但相机跟踪仍通过最小化渲染图像与观测图像之间的 2D 光度误差间接进行，无法直接利用三维显式表示。本文将三维扫描匹配领域的广义迭代最近点（Generalized Iterative Closest Point, G-ICP）与 3DGS 融合，提出跟踪与建图共享同一张高斯地图的耦合式稠密 SLAM 框架：G-ICP 跟踪过程中为当前帧各点计算的高斯协方差，经尺度对齐（scale alignment）后直接作为 3DGS 建图基元的初始状态；反过来，3DGS 地图中的高斯中心与协方差又直接充当 G-ICP 配准所需的 3D 点及其分布，双方互惠互利，消除冗余计算并加速高斯基元收敛。系统还通过关键帧选择方法进一步提升跟踪精度与建图质量。在 Replica 等 RGB-D 基准上，整体系统（跟踪+建图+渲染）速度最高达 107 FPS，地图渲染质量（PSNR）同时达到 SOTA，相对 GS-SLAM、SplaTAM、MonoGS 等 3DGS 系 SLAM 实现了数量级的速度提升且不牺牲质量，代码已开源。

**亮点**：

1. **首个将 G-ICP 与 3DGS 融合、共享单一高斯地图的耦合式稠密 SLAM**：跟踪不再依赖 2D 光度误差的间接优化，而是直接用 G-ICP 在 3D 显式高斯表示上做扫描匹配，同时保持了类似解耦式方法的快速跟踪速度，无需额外的独立地图或特征存储，实现了跟踪与建图的真正互惠
2. **协方差双向交换 + 尺度对齐，消除冗余计算并加速收敛**：洞察到 G-ICP 所需的点协方差与 3DGS 高斯的协方差本质上是同一信息，让两过程共享"同一个高斯世界"——跟踪算出的协方差直接喂给建图做初始化，地图高斯直接供跟踪复用，显著降低计算开销并促进 3DGS 基元快速收敛
3. **整体系统最高 107 FPS，速度与质量双 SOTA**：在 Replica 8 个场景上，全系统帧率达 107 FPS，比 GS-SLAM、SplaTAM、MonoGS 等 3DGS 系 SLAM 快一个数量级，同时 PSNR 等渲染质量指标仍达 SOTA 水平，为机器人、VR/AR 等高实时性应用提供了实用化基础

### 2026-09-22｜PartCrafter: Structured 3D Mesh Generation via Compositional Latent Diffusion Transformers（PartCrafter：基于组合式隐空间扩散 Transformer 的结构化三维网格生成）

**PartCrafter: Structured 3D Mesh Generation via Compositional Latent Diffusion Transformers**
**PartCrafter：基于组合式隐空间扩散 Transformer 的结构化三维网格生成**

**方向**：三维生成（3D Generation）　**来源**：NeurIPS 2025　**机构**：北京大学 × 卡耐基梅隆大学 × ByteDance

- **作者**：Yuchen Lin, Chenguo Lin, Panwang Pan, Honglei Yan, Yiqiang Feng, Yadong Mu, Katerina Fragkiadaki
- **链接**：[arXiv:2506.05573](https://arxiv.org/abs/2506.05573) | 项目页：[wgsxm.github.io](https://wgsxm.github.io/projects/partcrafter/) | 代码：[GitHub](https://github.com/wgsxm/PartCrafter)

![PartCrafter 论文主图](https://km.sankuai.com/api/file/cdn/2756902383/257110712094?contentType=0&isNewContent=false)

**核心内容**：现有三维生成方法大多输出一个不可拆分的整体网格，或者采用"先图像分割、再逐段重建"的两阶段流水线——前者无法满足下游对结构化、可编辑三维资产的需求，后者则严重依赖预分割质量且各部件独立重建、缺乏全局一致性。PartCrafter 是首个端到端的结构化三维生成模型：仅以单张 RGB 图像为条件，无需任何预分割输入，即可同时去噪生成多个语义明确、几何独立的三维网格部件，既能处理单个物体（如椅子拆分为椅背、椅腿、座面），也能处理包含多个物体的复杂场景。方法在一个预训练的整物体三维网格扩散 Transformer（DiT）基础上构建，继承其预训练权重、编码器与解码器，并引入两大关键设计：（1）组合式隐空间（compositional latent space）——每个三维部件由一组相互解耦的隐 token 表示，部件数量可在推理时灵活指定；（2）层级注意力机制（hierarchical attention）——在部件内部与跨部件两个层级上组织信息流动，既保证生成结果的全局协调一致，又保留部件级几何细节。为支撑部件级监督，作者还从大规模三维物体数据集中挖掘部件级标注构建了新的训练数据集。实验表明，PartCrafter 在可分解三维网格生成上超越现有方法，甚至能合理补全输入图像中不可见的部件，展示了部件感知生成先验对三维理解与合成的价值，代码与训练数据已开源。

**亮点**：

1. **首个端到端的部件级结构化三维生成框架**：摆脱"整体生成"与"分割-重建"两阶段范式的束缚，单图输入即可联合生成多个语义可分解的三维网格部件，无需预分割 mask，生成的资产天然具备可编辑、可重组的结构化属性，直接对接游戏、仿真等下游工业管线
2. **组合式隐空间 + 层级注意力，兼顾全局一致与局部细节**：每个部件用一组解耦隐 token 表示，层级注意力在部件内与跨部件两个尺度上组织信息流，使各部件在保持自身几何细节的同时与整体结构协调统一；该设计还使模型具备外推能力，可生成训练时未见过的部件数量，并能合理想象输入图像中不可见的隐藏部件
3. **继承整物体三维 DiT 预训练先验 + 新部件级数据集，高效实现能力迁移**：巧妙地在预训练整物体网格 DiT 基础上微调，继承其权重、编码器与解码器，以较低成本将"整物体生成"能力升级为"结构化生成"能力；同时从大规模三维数据集中系统挖掘部件级标注构建新训练集，为结构化三维生成研究提供了数据与模型双重基础设施

### 2026-09-23｜LightGaussian: Unbounded 3D Gaussian Compression with 15x Reduction and 200+ FPS（LightGaussian：无界三维高斯压缩——15 倍存储缩减与 200+ FPS 实时渲染）

**LightGaussian: Unbounded 3D Gaussian Compression with 15x Reduction and 200+ FPS**
**LightGaussian：无界三维高斯压缩——15 倍存储缩减与 200+ FPS 实时渲染**

**方向**：3DGS 渲染加速与结构优化　**来源**：NeurIPS 2024 Spotlight　**机构**：德克萨斯大学奥斯汀分校（UT Austin, VITA Group）× 厦门大学

- **作者**：Zhiwen Fan, Kevin Wang（共同一作）, Kairun Wen, Zehao Zhu, Dejia Xu, Zhangyang Wang
- **链接**：[arXiv:2311.17245](https://arxiv.org/abs/2311.17245) | 项目页：[lightgaussian.github.io](https://lightgaussian.github.io/) | 代码：[GitHub](https://github.com/VITA-Group/LightGaussian)

![LightGaussian 论文主图：压缩率与渲染速度](https://km.sankuai.com/api/file/cdn/2756902383/257288045692?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting（3DGS）虽实现了实时照片级渲染，但其将 SfM 稀疏点云膨胀为数百万个带属性的三维高斯，单个无界场景常需 GB 级存储（如 Mip-NeRF 360 的 Bicycle 场景达 1.4GB），高斯数量与高阶球谐（SH）系数造成的过参数化严重制约了 3DGS 的规模化部署、传输与渲染效率。LightGaussian 提出一套三步压缩管线，将训练好的 3DGS 转换为高效紧凑格式：（1）高斯剪枝与恢复——借鉴网络剪枝思想，基于训练观测为每个高斯计算全局显著性分数（综合不透明度及其在各训练视点上的贡献），识别并剪除对场景重建贡献微小的高斯（如 Bicycle 场景从 149 万减至 57.5 万），再经短暂的恢复微调保持视觉质量；（2）SH 蒸馏与伪视图增广——高阶 SH 系数是存储大头，直接砍阶会严重损伤视角相关的镜面反射效果，LightGaussian 通过知识蒸馏将高阶 SH 建模的视角依赖外观迁移至低阶表示，并合成伪视图进行增广训练，保证未观测视角下的外观一致性；（3）VecTree 量化——混合量化方案，对高斯属性按全局显著性自适应分配码本进行向量量化（有损），对位置等采用八叉树量化（无损），将全部属性压缩至极低位宽。最终在 Mip-NeRF 360、Tanks & Temples 数据集上平均实现超过 15× 的存储压缩（如 727MB 降至 42MB），渲染帧率从 139 FPS 提升至 215 FPS，而 SSIM 仅下降 0.013，视觉质量几乎无损，代码已开源。

**亮点**：

1. **首个系统性的 3DGS 压缩框架，实现 15× 存储缩减与渲染加速双收益**：不同于针对单一环节的优化，LightGaussian 覆盖"高斯数量—SH 系数—属性位宽"3DGS 存储构成的三大来源，形成端到端压缩管线；平均 15× 压缩率（727MB→42MB）的同时 FPS 从 139 提升至 215，SSIM 仅降 0.013，让 GB 级无界场景表示首次具备了在 Web 端、移动端等存储/带宽受限环境部署的可行性
2. **全局显著性剪枝 + SH 蒸馏，精准消除过参数化冗余而不损外观**：提出基于训练观测的全局显著性度量，量化每个高斯对最终渲染的真实贡献，使剪枝决策有明确依据；针对 SH 系数"直接降阶即损伤镜面反射"的难题，用蒸馏配合伪视图增广将高阶外观知识无损迁移到低阶表示，在大幅压缩的同时保留了视角依赖的精细光照效果
3. **VecTree 混合量化，以极小码本开销实现全属性低位宽表示**：将向量量化（码本）与八叉树量化结合，码本大小根据各属性全局显著性自适应分配，对贡献大的高斯属性保留更精细的量化粒度；该设计以可忽略的精度损失换取位宽大幅下降，且无需训练额外的压缩网络，可直接作用于任意已训练的 3DGS 模型，即插即用

### 2026-10-09｜OpenVLA: An Open-Source Vision-Language-Action Model（OpenVLA：开源视觉-语言-动作模型）

**OpenVLA: An Open-Source Vision-Language-Action Model**
**OpenVLA：开源视觉-语言-动作模型**

**方向**：机器人（Robotics / 具身智能）　**来源**：CoRL 2024　**机构**：斯坦福大学 × UC Berkeley × 丰田研究院 × Google DeepMind × Physical Intelligence × MIT

- **作者**：Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti（共同一作）, Ted Xiao, Ashwin Balakrishna, Suraj Nair, Rafael Rafailov, Ethan Foster, Grace Lam, Pannag Sanketi, Quan Vuong, Thomas Kollar, Benjamin Burchfiel, Russ Tedrake, Dorsa Sadigh, Sergey Levine, Percy Liang, Chelsea Finn
- **链接**：[arXiv:2406.09246](https://arxiv.org/abs/2406.09246) | 项目页：[openvla.github.io](https://openvla.github.io/) | 代码：[GitHub](https://github.com/openvla/openvla)

![OpenVLA 论文主图：7B 开源 VLA 总览](https://km.sankuai.com/api/file/cdn/2756902383/258455193617?contentType=0&isNewContent=false)

**核心内容**：视觉-语言-动作（VLA）模型通过直接微调视觉-语言基础模型来生成机器人控制动作，已被证明是构建通才机器人策略的有效路径，但此前的 VLA（如 Google 的 RT-2-X）均为闭源，且缺乏面向新机器人、新任务的高效微调方案，严重制约了 VLA 在机器人社区的普及。OpenVLA 是首个开源的通才 VLA 模型：以 7B 参数规模，在 Open X-Embodiment 数据集的 97 万条真实机器人操作演示上训练。模型以 Prismatic-7B VLM 为骨干——视觉侧融合 DINOv2（低层空间细节）与 SigLIP（高层语义）双预训练编码器特征，语言侧基于 Llama 2 7B，将机器人动作离散化为 token 直接纳入语言模型的词表进行预测。在 WidowX 与 Google Robot 两类本体、29 个操作任务上，OpenVLA 以 7 倍更少的参数量在绝对成功率上超越 55B 的闭源 RT-2-X 达 16.5%。论文还系统研究了 VLA 的高效微调策略：在 7 个多样化操作任务上，微调后的 OpenVLA 显著优于 Octo 等通才策略，并在多目标、强语言对齐任务上超越从零训练的 Diffusion Policy 达 20.4%；首次验证了 LoRA 参数高效微调与量化推理可让 OpenVLA 在消费级 GPU 上完成适配与部署而不损失下游成功率。模型权重、微调笔记与训练代码全部开源，成为后续 VLA 研究（如 π0、RDT、OpenVLA-OFT 等大量工作）的事实基座。

**亮点**：

1. **首个开源通才 VLA，7B 参数以一敌众超越闭源 55B 巨型模型**：以 Llama 2 7B + DINOv2/SigLIP 双视觉编码器的简洁"patch-as-token"架构，在 97 万条跨本体真机演示上端到端训练，在 WidowX 与 Google Robot 共 29 个任务上以 7 倍更少参数将绝对成功率较 RT-2-X (55B) 提升 16.5%，证明"开源 VLM 骨干 + 多样化机器人数据"的缩放路线可以胜过纯堆参数的闭源方案
2. **首次系统建立 VLA 高效微调方法学，打通"预训练→领域适配"全链路**：此前工作从不研究 VLA 如何适配新机器人与新任务，OpenVLA 首次给出系统结论——LoRA 参数高效微调在多目标与语言对齐任务上比从零训练的 Diffusion Policy 高出 20.4%，配合 4-bit 量化推理，消费级 GPU 即可完成微调与部署且不损失成功率，极大降低了 VLA 的使用门槛
3. **完全开源生态，成为具身智能研究的"Llama 时刻"**：模型权重、训练管线、微调与部署笔记全部开源并支持在 Open X-Embodiment 数据集上规模化训练 VLA；开源属性使社区可以透明研究架构、数据配比与训练目标，直接催生了 OpenVLA-OFT、HybridVLA 等大量后续工作，成为 VLA 领域事实上的标准基线与基座模型

### 2026-10-12｜ReinFlow: Fine-tuning Flow Matching Policy with Online Reinforcement Learning（ReinFlow：基于在线强化学习的流匹配策略微调）

**ReinFlow: Fine-tuning Flow Matching Policy with Online Reinforcement Learning**
**ReinFlow：基于在线强化学习的流匹配策略微调**

**方向**：Flow Matching 生成（流匹配策略 × 机器人 RL）　**来源**：NeurIPS 2025　**机构**：卡内基梅隆大学 × 清华大学 × 北京中关村学院 × 新加坡国立大学

- **作者**：Tonghe Zhang, Chao Yu（通讯）, Sichang Su, Yu Wang
- **链接**：[arXiv:2505.22094](https://arxiv.org/abs/2505.22094) | 项目页：[reinflow.github.io](https://reinflow.github.io/) | 代码：[GitHub](https://github.com/ReinFlow/ReinFlow)

![ReinFlow 架构图：噪声注入网络与速度头](https://km.sankuai.com/api/file/cdn/2756902383/258714986019?contentType=0&isNewContent=false)

**核心内容**：流匹配（Flow Matching）策略凭借建模多峰动作分布的表达能力与简洁的训练目标，正迅速取代扩散策略成为机器人学习的主流生成式策略骨干（π0、GR00T 等先进 VLA 均采用），但这类策略完全由行为克隆训练，探索能力不足、性能受制于专家数据的质与量，训练结束后难以继续提升。用在线强化学习微调流策略面临根本障碍：流匹配通过 ODE 积分生成动作，每步转移都是确定性映射（狄拉克分布），动作的边缘似然无法计算，策略梯度无从下手。ReinFlow 给出了简洁而理论严格的解法：向流策略的确定性路径中注入可学习噪声（对 Rectified Flow 用可学习的连续噪声方差、对 Shortcut Models 用离散噪声），把确定性流转换为离散时间马尔可夫过程，使每个中间动作都拥有精确的边缘分布，从而可通过链式法则进行精确且数值稳定的对数似然计算，直接套用 PPO 类策略梯度端到端优化整条流匹配链。实验覆盖足式运动与操作两大类任务（含视觉输入与稀疏奖励的长程规划）：足式运动任务上 Rectified Flow 策略奖励平均净增 135.36%，同时相比扩散 RL 微调 SOTA 方法 DPPO 节省 82.63% 墙钟时间；状态与视觉操作任务上 Shortcut Model 策略成功率平均净增 40.34%，在 4 步甚至 1 步去噪下即可达到与微调 DDIM 策略相当的性能，平均节省 23.20% 计算时间。代码、模型权重、数据与 W&B 训练记录全部开源，并提供 SimplerEnv 大规模并行仿真微调的完整复现教程。

**亮点**：

1. **噪声注入打通"确定性 ODE 策略 → 可精确策略梯度"的理论上堵点**：流匹配 ODE 的每步转移是狄拉克分布、似然不可计算，ReinFlow 通过注入可学习噪声将流转换为离散时间马尔可夫过程，实现精确、数值稳定的对数似然估计，是首个能稳定微调 Rectified Flow、Shortcut Models 等一系列流匹配策略的在线 RL 框架，且在极少步甚至单步去噪下依然训练稳定
2. **性能与效率双丰收，大幅超越扩散 RL 微调 SOTA**：足式运动任务上策略奖励平均净增 135.36%，较 DPPO 节省 82.63% 墙钟时间；操作任务上成功率平均净增 40.34%（4 步乃至 1 步去噪即可与微调 DDIM 策略持平），平均节省 23.20% 计算时间，"少步流策略 + 在线 RL"展现出显著的效率优势
3. **打通"行为克隆预训练 → 在线 RL 进化"的流匹配策略全链路，直指主流 VLA 的策略形态**：方法与 π0、GR00T 等流匹配 VLA 的策略骨干直接兼容，为跳出专家数据分布、持续提升通用机器人策略提供了一条可复现路径；完整开源训练教程、代码、权重与 W&B 记录，支持 SimplerEnv 规模化并行仿真微调

### 2026-10-13｜MoSca: Dynamic Gaussian Fusion from Casual Videos via 4D Motion Scaffolds（MoSca：基于4D运动脚手架的日常单目视频动态高斯重建）

**MoSca: Dynamic Gaussian Fusion from Casual Videos via 4D Motion Scaffolds**
**MoSca：基于4D运动脚手架的日常单目视频动态高斯重建**

**方向**：4D 动态场景重建　**来源**：CVPR 2025　**机构**：宾夕法尼亚大学（GRASP Lab）× 斯坦福大学 × Google DeepMind

- **作者**：Jiahui Lei（雷嘉晖）, Yijia Weng, Adam W. Harley, Leonidas Guibas, Kostas Daniilidis
- **链接**：[arXiv:2405.17421](https://arxiv.org/abs/2405.17421) | 项目页：[jiahuilei.com/projects/mosca](https://www.jiahuilei.com/projects/mosca) | 代码：[GitHub](https://github.com/JiahuiLei/MoSca) | 作者 Camera-Ready PDF：[CVPR 2025](https://www.jiahuilei.com/projects/mosca/pub/mosca_v2.pdf)

![MoSca 论文主图：从单目日常视频重建可渲染动态场景](https://km.sankuai.com/api/file/cdn/2756902383/258922626735?contentType=0&isNewContent=false)

**核心内容**：本文提出 MoSca（4D Motion Scaffolds），一个面向"日常随手拍摄（in-the-wild）单目视频"的全自动 4D 重建系统——输入一段相机位姿、内参均未知的单目视频，即可重建可渲染的动态场景，这是该领域最具挑战性的病态反问题设定。方法基于两个核心洞察：其一，利用预训练 2D 视觉基础模型为逆问题提供强先验——UniDepth 有尺度单目深度、CoTracker 长程 2D 点轨迹、RAFT 光流导出的对极误差图（指示动态前景）、DINOv2 语义特征；其二，真实场景外观几何可以复杂高频，但驱动它们的底层形变是低秩、平滑的，且近似局部刚体（as-rigid-as-possible）。据此提出 Motion Scaffold 表示：一组稀疏的 6-DoF（SE(3)）轨迹图节点（数量约为场景点数的 1/100），以轨迹曲线距离的 KNN 建立拓扑（能正确处理开门等拓扑变化），经径向基函数插值出稠密 SE(3) 形变场，并以 ARAP 等物理启发正则进行几何优化。场景几何与外观由 3D 高斯承载：每个时刻观测到的高斯都被形变场"拖拽"到任意查询时刻，实现跨全时段的全局观测融合，再用 Gaussian Splatting 光度优化。相机焦距与位姿通过 tracklet bundle adjustment 结合光度优化联合求解，无需 COLMAP 等外部位姿估计工具。系统在 DyCheck（iPhone 实拍单目）与 Neu3D 等动态渲染基准上取得 SOTA 性能，并能处理 SORA 生成视频、影视片段等真实野外素材。

**亮点**：

1. **首个"无位姿单目日常视频 → 可渲染 4D 场景"的全栈自动系统**：不依赖任何外部位姿估计器，相机焦距与位姿由 tracklet bundle adjustment + 光度优化自求解；从 iPhone 实拍、互联网视频到 SORA 生成内容均可端到端重建，把动态重建的输入门槛降到"随手拍一段视频"
2. **衔接经典 Embedded Deformation Graph 与 2D 基础模型先验的 Motion Scaffold 形变表示**：稀疏 6-DoF 轨迹节点（约为场景点数的 1/100）+ 曲线距离拓扑 + RBF 插值 + ARAP 物理正则，把运动与几何/外观解耦；相比全局运动基底方法（如 Shape of Motion）表达力更强，相比逐高斯形变方法自由度更低更不易过拟合，成为后续单目动态重建工作的标准强基线
3. **高斯锚定形变场实现跨时刻全局观测融合**：所有时刻观测到的高斯均可被形变场变换到任意查询时刻并统一渲染，突破了以往方法仅在小时间窗内融合信息的限制，有效补全遮挡区域、提升时序一致性，在动态渲染基准上取得 SOTA

### 2026-10-14｜UMI: Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots（UMI：通用操作接口——无需野外机器人的野外机器人教学）

**UMI: Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots**
**UMI：通用操作接口——无需野外机器人的野外机器人教学**

**方向**：机器人（Robotics / 具身智能·数据采集与策略学习）　**来源**：RSS 2024（Best Systems Paper Award Finalist）　**机构**：斯坦福大学 × 哥伦比亚大学 × 丰田研究院（TRI）

- **作者**：Cheng Chi, Zhenjia Xu（共同一作）, Chuer Pan, Eric Cousineau, Benjamin Burchfiel, Siyuan Feng, Russ Tedrake, Shuran Song
- **链接**：[arXiv:2402.10329](https://arxiv.org/abs/2402.10329) | 项目页：[umi-gripper.github.io](https://umi-gripper.github.io/) | 代码：[GitHub](https://github.com/real-stanford/universal_manipulation_interface) | RSS 页面：[RSS 2024](https://umi-gripper.github.io/umi.pdf)

![UMI 论文主图：手持夹爪人类演示直传机器人策略](https://km.sankuai.com/api/file/cdn/2756902383/259113083881?contentType=0&isNewContent=false)

**核心内容**：机器人操作策略的学习效果高度依赖大规模、高质量的演示数据，但传统遥操作采集成本高昂（专业遥操作每小时仅能采集约 35 条演示），且数据与特定机器人硬件、标定深度绑定，难以规模化。UMI（Universal Manipulation Interface）提出了一套"数据采集接口 + 策略学习接口"的完整框架，实现从野外人类演示到可部署机器人策略的直接技能迁移。数据采集侧，UMI 设计了一个 3D 打印的手持式平行爪夹爪，腕部搭载 GoPro 广角相机与 IMU，人手持夹爪即可在任何真实场景中演示操作，系统离线利用 ORB-SLAM3 结合夹爪表面的 ArUco 标记与视觉-惯性融合，从腕部相机视频反向恢复出每一帧高精度的 6-DoF 夹爪轨迹、夹爪开合度与相机焦距，采集速率达每条演示约 30 秒、相当于人类手速的 48%，比空间鼠标遥操作快 3 倍以上。策略学习侧，UMI 以 Diffusion Policy 为策略骨干，并引入两项关键设计：（1）相对轨迹动作表示——动作预测以腕部相机为参考系（预测相对于相机光心的 SE(3) 相对位姿轨迹），使策略完全免除机器人本体标定，机器人底座移动甚至更换机器人平台都无需重新适配；（2）推理时延迟匹配——在推理时对观测与动作施加与真实控制链路一致的时延对齐，消除策略推理延迟导致的动作-观测错位与抖动。由此训练出的策略与硬件无关，可零改动部署到 UR5e、Franka 等任意平行爪平台。实验展示了动态抛掷分拣、双手叠衣、7 步长程洗碗等高难度任务，且仅更换训练数据（不同家庭、餐厅野外采集的杯子操作数据）即可零样本泛化到全新环境与物体，甚至在饮水机上放置浓缩咖啡杯。

**亮点**：

1. **手持夹爪重新定义机器人演示数据采集，突破"数据必须来自机器人本体"的范式**：免机器人、免标定、开箱即用，2 分钟内可在任意家庭/餐厅开始采集（30 秒/演示，达人类手速 48%，较遥操作快 3 倍以上）；GoPro 腕部相机 + IMU + ArUco + ORB-SLAM3 的离线视觉惯性融合反解出高精度 6-DoF 轨迹与焦距，把"野外人类演示"变成了可规模化、信息丰富的策略训练数据源
2. **相对轨迹动作表示 + 推理时延迟匹配，实现 100% 免标定的硬件无关策略**：以腕部相机为中心的相对 SE(3) 动作表示使策略天然免疫机器人底座移动与平台更换，同一策略可零样本部署到 UR5e 与 Franka 等任意平行爪（行程大于 85mm）机器人；延迟匹配从系统层面消除了生成式策略推理时延带来的观测-动作错位，显著降低动态任务的动作抖动
3. **零样本泛化的动态、双手、长程操作，验证野外人类数据规模化的有效性**：动态抛掷分拣、双手叠衣、7 步依赖动作的洗碗等任务全面成功；仅靠野外多环境人类演示训练，策略即可零样本泛化到训练中从未见过的环境与物体（含在饮水机上放浓缩咖啡杯的极端 OOD 场景），证明了"人类演示规模化 + 接口解耦"路线的巨大潜力，直接催生了五指灵巧手 UMI 等大量后续数据采集方案，成为具身智能数据采集的事实标准之一

### 2026-10-15｜RaDe-GS: Rasterizing Depth in Gaussian Splatting（RaDe-GS：高斯泼溅中的深度光栅化）

**RaDe-GS: Rasterizing Depth in Gaussian Splatting**
**RaDe-GS：高斯泼溅中的深度光栅化**

**方向**：3DGS 表面重建（3DGS Surface Reconstruction）　**来源**：ACM Transactions on Graphics (TOG，图形学顶刊)　**机构**：香港科技大学（HKUST-SAIL）× 西蒙弗雷泽大学

- **作者**：Baowen Zhang, Chuan Fang, Rakesh Shrestha, Yixun Liang, Xiaoxiao Long, Ping Tan
- **链接**：[arXiv:2406.01467](https://arxiv.org/abs/2406.01467) | 项目页：[baowenz.github.io/radegs](https://baowenz.github.io/radegs/) | 代码：[GitHub](https://github.com/HKUST-SAIL/RaDe-GS) | TOG 录用说明：[官方仓库 News](https://github.com/HKUST-SAIL/RaDe-GS#news)

![RaDe-GS 论文主图：光栅化深度/法线渲染实现高质量表面重建](https://km.sankuai.com/api/file/cdn/2756902383/259310260698?contentType=0&isNewContent=false)

**核心内容**：RaDe-GS 面向"表面重建精度与训练/渲染效率难以兼得"这一 3DGS 生态的核心矛盾。已有路线各有代价：2DGS 等方法将高斯基元重铸为 2D 圆盘，降低了表示维度，复杂场景（如草丛、树桩等细结构）优化困难且牺牲新视角合成质量；GOF 采用光线追踪计算不透明度场以提取高质量表面，但计算开销显著（DTU 单场景约 1 小时，而标准 3DGS 仅约 5.2 分钟）。RaDe-GS 的关键洞察是：无需改动 3D 高斯基元与渲染主干，只需为通用 3D 高斯"外挂"一套可光栅化的深度/法线渲染管线。作者推导出光线与高斯泼溅交点的闭式解——沿每条相机光线评估高斯函数，取高斯值最大处作为交点；在近似仿射投影下，单个高斯与一束光线的交点共面，因此每个高斯在图像平面上的投影深度可按导出的平面方程直接光栅化；最终深度图按不透明度加权取各高斯投影深度的中值，法线图同理光栅化得到。该方法在 DTU 上仅训练约 5 分钟即达 0.69mm Chamfer 距离，媲美需数小时隐式优化的 NeuraLangelo（0.61mm），超越 GOF（0.74mm）与 2DGS（0.80mm），同时保持与原版 3DGS 相当的训练与渲染效率；网格提取采用 Marching Tetrahedra。论文已被 ACM Transactions on Graphics 正式录用，最新代码进一步吸收 PGSR 多视图正则、GOF 致密化等改进，可直接集成到现有 GS 管线。

**亮点**：

1. **不改基元的"外挂式"深度/法线光栅化，几何精度与渲染效率彻底解耦**：保持通用 3D 高斯与渲染主干不变，通过光线-高斯交点闭式解 + 仿射近似下的共面性证明，把深度与法线渲染变成与颜色渲染同等高效的光栅化操作，可即插即用集成到任意现有 GS 方法中
2. **5 分钟训练媲美 NeuraLangelo 的表面精度，同时超越 2DGS 与 GOF**：DTU 上 0.69mm Chamfer（NeuraLangelo 0.61mm、GOF 0.74mm、2DGS 0.80mm），训练开销与原版 3DGS 相当（GOF 约需 1 小时），且不改动基元避免了 2DGS 类方法的表示退化，渲染质量明显优于改基元的表面重建方案
3. **顶刊正式录用 + 工程化打磨，成为 3DGS 表面重建主力基线之一**：被 ACM Transactions on Graphics 正式录用；代码吸收 PGSR 多视图正则、GOF 致密化策略与 Mip-Splatting 滤波，配套 DTU / Tanks & Temples / Objaverse 完整评测链路，与 2DGS、GOF 共同构成后续 3DGS 表面重建工作的"三驾马车"基线

### 2026-10-16｜GoMVS: Geometrically Consistent Cost Aggregation for Multi-View Stereo（GoMVS：几何一致代价聚合的多视图立体网络）

**GoMVS: Geometrically Consistent Cost Aggregation for Multi-View Stereo**
**GoMVS：几何一致代价聚合的多视图立体网络**

**方向**：多视图立体重建（MVS）　**来源**：CVPR 2024　**机构**：西北工业大学（NWPU）× ETH Zürich × 图宾根大学 Tübingen AI Center

- **作者**：Jiang Wu, Rui Li, Haofei Xu, Wenxun Zhao, Yu Zhu, Jinqiu Sun, Yanning Zhang
- **链接**：[arXiv:2404.07992](https://arxiv.org/abs/2404.07992) | 项目页：[wuuu3511.github.io/gomvs](https://wuuu3511.github.io/gomvs) | 代码：[GitHub](https://github.com/Wuuu3511/GoMVS)

![GoMVS 论文主图：Tanks & Temples 重建结果对比](https://km.sankuai.com/api/file/cdn/2756902383/259494770162?contentType=0&isNewContent=false)

**核心内容**：匹配代价聚合（cost aggregation）是学习型多视图立体网络的基础环节，但直接聚合相邻像素的代价会因局部几何不一致而引入次优结果——当表面朝向变化时，相邻像素各自的深度假设平面并不指向同一物理表面位置。已有改进路线要么做"选择性聚合"（跳过可疑代价），要么在聚合完成后的 2D 深度图空间做精化，均无法在代价体内部有效处理几何不一致。GoMVS 提出"几何一致代价聚合"：利用局部几何平滑假设结合表面法线，显式计算相邻像素深度假设空间到参考像素深度假设空间之间的对应关系（将深度假设反投影到三维空间、由法线确定局部平面朝向），再将相邻代价按该对应关系传播到参考几何上，最后经卷积聚合——即几何一致传播（Geometric Consistent Propagation, GCP）模块。表面法线由现成的单目法线估计模型提供，作者对比了多种法线来源后发现，恰当使用单目法线模型即可在跨数据集上获得平滑稳健的聚合效果，无需联合训练法线分支。GoMVS 在 DTU、Tanks & Temples、ETH3D 三个基准上均取得当时新的 SOTA，并在 Tanks & Temples Advanced 高难度榜单排名第一。

**亮点**：

1. **把代价聚合从 2D 图像空间搬进深度假设空间，从源头消除局部几何不一致**：传统代价聚合（3D 卷积/注意力）默认相邻像素代价可直接叠加，但表面朝向变化时相邻深度假设并不对应相同物理表面；GoMVS 首次显式建立"相邻深度假设空间 ↔ 参考深度假设空间"的几何对应后再聚合，为代价体正则化提供了全新范式，也打通了几何先验注入代价体构建的通路
2. **表面法线先验驱动深度域代价传播，即插即用且跨域稳健**：法线由现成单目法线模型离线提供、零额外训练成本，配合局部几何平滑假设即可完成代价传播；消融实验系统对比了不同法线来源（几何计算 vs 单目模型），证明单目法线模型在跨数据集聚合稳定性上最优，展示了"单目几何先验 + 多视图匹配几何"互补思路在弱纹理/非朗伯面场景的价值
3. **DTU / T&T / ETH3D 三大基准新 SOTA，T&T Advanced 高难榜第一**：仅在 DTU 训练、BlendedMVS 微调即可在最具挑战的大规模室外高级榜单登顶，验证了几何一致聚合对弱纹理大场景的鲁棒性；代码与项目页齐全，已成为 MVS 几何先验方向的代表性基线之一

### 2026-10-19｜LangSplat: 3D Language Gaussian Splatting（LangSplat：三维语言高斯泼溅）

**LangSplat: 3D Language Gaussian Splatting**
**LangSplat：三维语言高斯泼溅**

**方向**：3DGS 场景理解与语义编码（3DGS Scene Understanding）　**来源**：CVPR 2024 Highlight　**机构**：清华大学 × 哈佛大学

- **作者**：Minghan Qin, Wanhua Li, Jiawei Zhou, Haoqian Wang, Hanspeter Pfister
- **链接**：[arXiv:2312.16084](https://arxiv.org/abs/2312.16084) | 项目页：[langsplat.github.io](https://langsplat.github.io/) | 代码：[GitHub](https://github.com/minghanqin/LangSplat) | CVPR 页面：[IEEE Xplore (DOI: 10.1109/CVPR52733.2024.01895)](https://ieeexplore.ieee.org/document/10655933/)

![LangSplat 论文主图：SAM 层级语义 + 场景专属语言自编码器 + 3D 语言高斯泼溅完整流程](https://km.sankuai.com/api/file/cdn/2756902383/259789536173?contentType=0&isNewContent=false)

**核心内容**：让用户在三维场景中用自然语言直接查询（"找出桌子上的马克杯"）是 3D 视觉与语言交叉的核心任务。此前的 SOTA 方法 LERF 将 CLIP/DINO 语言特征蒸馏进 NeRF，但存在两大痛点：一是体渲染代价高昂，每次查询需沿光线逐点采样并跨大量尺度反复查询，无法实时；二是语言场边界模糊，物体轮廓不清晰，且需要 DINO 特征正则化缓解。LangSplat 的关键动作是把 3D 语言场从 NeRF 整体迁移到 3D Gaussian Splatting：每个 3D 高斯除了外观属性外额外编码从 CLIP 蒸馏的语言特征，利用与原版 3DGS 相同的 tile-based splatting 直接渲染语言特征图，彻底绕开 NeRF 的昂贵体渲染，在 1440×1080 分辨率下查询速度比 LERF 快 199 倍。针对显式建模高维 CLIP 特征（512 维）带来的显存爆炸，作者先为每个场景训练一个场景专属的语言自编码器，将 CLIP 特征压缩到低维场景特定隐空间（512 维 → 3 维），再在该隐空间上学习高斯语言特征，内存开销降低约 35 倍。针对语言场边界模糊问题，作者利用 Segment Anything Model（SAM）对场景多视角图像生成物体/部件/整体三个粒度层级的掩码，进行分层语义蒸馏，查询时按粗到细的三级策略检索，摆脱了 LERF 对多尺度查询枚举与 DINO 正则化的依赖，获得边界清晰、定位精准的 3D 语言场。LangSplat 在开放词汇物体定位与语义分割基准上大幅超越 LERF，是"3DGS + 2D 基础模型蒸馏"范式的代表作，被 CVPR 2024 选为 Highlight 论文。

**亮点**：

1. **首个把开放词汇 3D 语言场从 NeRF 搬进 3DGS，查询提速 199 倍**：语言特征直接编码在 3D 高斯上，用与原版 3DGS 完全相同的 tile-based splatting 光栅化渲染语言特征图，免去 NeRF 逐光线体采样与跨尺度反复查询；1440×1080 分辨率下比 LERF 快 199 倍，首次让 3D 语言查询进入实时可交互范畴，确立了"基础模型特征蒸馏 + 3DGS 显式表示"的场景理解新范式
2. **场景专属语言自编码器解决显式建模的显存爆炸**：不直接在高斯上优化 512 维 CLIP 嵌入，而是先逐场景训练一个语言自编码器将 CLIP 特征压缩到 3 维场景特定隐空间，再在低维隐空间上学习高斯特征，推理时仅按需解码回 CLIP 空间做相似度匹配；内存开销降低约 35 倍，使大规模场景的语言场建模从"训不动"变为可行
3. **SAM 层级语义蒸馏消除语言场边界模糊**：针对此前方法语言场"糊成一片、物体边界不清"的通病，利用 SAM 生成物体/部件/整体三级粒度掩码做分层语义学习，查询时执行粗到细三级检索；相比 LERF 需枚举数十个尺度查询并依赖 DINO 正则，LangSplat 的语言场边界清晰、定位精准，在开放词汇定位与 3D 语义分割上均大幅领先

### 2026-10-20｜Relightable 3D Gaussians: Realistic Point Cloud Relighting with BRDF Decomposition and Ray Tracing（可重光照 3D 高斯：基于 BRDF 分解与光线追踪的真实感点云重光照）

**Relightable 3D Gaussians: Realistic Point Cloud Relighting with BRDF Decomposition and Ray Tracing**
**可重光照 3D 高斯：基于 BRDF 分解与光线追踪的真实感点云重光照**

**方向**：NeRF / 逆向渲染（Inverse Rendering / Relighting）　**来源**：ECCV 2024　**机构**：南京大学 × 复旦大学 × 华为诺亚方舟实验室

- **作者**：Jian Gao, Chun Gu（共同一作）, Youtian Lin, Zhihao Li, Hao Zhu, Xun Cao, Li Zhang, Yao Yao
- **链接**：[arXiv:2311.16043](https://arxiv.org/abs/2311.16043) | 项目页：[nju-3dv.github.io/projects/Relightable3DGaussian](https://nju-3dv.github.io/projects/Relightable3DGaussian/) | 代码：[GitHub](https://github.com/NJU-3DV/Relightable3DGaussian) | ECCV 收录：[Springer (DOI: 10.1007/978-3-031-72995-9_5)](https://link.springer.com/chapter/10.1007/978-3-031-72995-9_5)

![Relightable 3D Gaussians 论文主图：3D 高斯点云的法线/环境光遮蔽/点光源重光照渲染结果](https://km.sankuai.com/api/file/cdn/2756902383/260009963794?contentType=0&isNewContent=false)

**核心内容**：3DGS 以实时渲染和高质量新视角合成著称，但原版 3DGS 学到的是"烤死"在视角与光照上的外观，无法分解材质与光照，更无法改变光照重新渲染。已有的可重光照方法中，基于 NeRF 的方案（PhySG、NeILF++、InvRender、TensorIR 等）训练动辄十几到几十小时，且隐式表示难以精确捕捉遮挡阴影；基于 mesh 的方案（Nvdiffrec）依赖可微光栅化与 Marching Cubes 提取，拓扑复杂场景容易失败。本文（论文中简称 R3DG）提出首个把物理逆向渲染完整搬进 3DGS 点基管线的框架：给每个 3D 高斯在颜色属性之外外挂法线、BRDF 参数（base color + roughness）与入射光（球谐系数），并把入射光拆分为全局环境光照贴图与间接入射光场两部分，通过基于物理的渲染方程（BRDF × 入射光 × 可见性积分）做可微渲染，从多视图图像联合优化几何、材质与光照。核心创新是点基光线追踪：利用为高斯点云构建的 BVH（层次包围盒）预计算每个高斯在多个入射方向上的可见性，高效获得准确的遮挡与阴影信息，预计算完成后重光照可实时渲染，且天然支持多物体组合场景中复杂遮挡关系的阴影传播。在 Synthetic4Relight 基准上，R3DG 的新视角合成 PSNR 36.80、重光照 PSNR 31.00 均为最优（对比 InvRender 28.67、TensorIR 29.69、Nvdiffrec-MC 24.22），训练仅 0.9 小时（InvRender 14.3 小时、NerFactor 超 48 小时）；在 NeRF synthetic 可重光照设定下 PSNR 31.22，大幅超越 NeILF++（26.37）与 Nvdiffrec（29.05）。该工作展示了以"点"取代 mesh 的完整图形管线雏形——编辑、光线追踪与重光照都直接在点云基元上完成。

**亮点**：

1. **首个把物理逆向渲染完整搬进 3DGS 点基管线，渲染方程直接建在高斯基元上**：为每个 3D 高斯外挂法线、BRDF（base color + roughness）与球谐入射光属性，入射光进一步拆分为全局环境贴图 + 间接入射光场，通过基于物理的可微渲染方程联合优化几何、材质与光照，使"实时显式表示"第一次具备了材质-光照分解与重光照能力
2. **BVH 点基光线追踪预计算可见性，真实阴影 + 实时重光照兼得**：针对高斯点云（无 mesh 连通性）难以计算遮挡的问题，为点云构建层次包围盒 BVH 并预计算每个高斯在各入射方向上的可见性，既得到了此前 3DGS 逆渲染方法缺失的物理正确阴影（含多物体组合场景的级联遮挡），又保证预计算后重光照实时渲染，兼顾质量与效率
3. **速度与质量双优，确立点基图形管线的可行性**：Synthetic4Relight 上 NVS PSNR 36.80、重光照 PSNR 31.00 全面领先 InvRender/TensorIR/Nvdiffrec-MC，训练时间仅 0.9 小时（快 InvRender 16 倍、NerFactor 50 倍以上），证明不需要 mesh 提取、不牺牲实时性也能做物理级重光照，为"点云取代 mesh 成为下一代表示"的图形管线（编辑、追踪、重光照一体）提供了早期范本

### 2026-10-21｜HAC: Hash-grid Assisted Context for 3D Gaussian Splatting Compression（HAC：哈希网格辅助上下文的 3D 高斯泼溅压缩）

**HAC: Hash-grid Assisted Context for 3D Gaussian Splatting Compression**
**HAC：哈希网格辅助上下文的 3D 高斯泼溅压缩**

**方向**：3DGS 压缩（Storage Compression）　**来源**：ECCV 2024　**机构**：上海交通大学 × 莫纳什大学

- **作者**：Yihang Chen, Qianyi Wu, Weiyao Lin, Mehrtash Harandi, Jianfei Cai
- **链接**：[arXiv:2403.14530](https://arxiv.org/abs/2403.14530) | 代码：[GitHub](https://github.com/YihangChen-ee/HAC) | 录用核实：arXiv Journal reference 字段标注 ECCV 2024

![HAC 论文主图：哈希网格辅助上下文使 3DGS 模型体积缩小 72 倍以上](https://km.sankuai.com/api/file/cdn/2756902383/260229554024?contentType=0&isNewContent=false)

**核心内容**：3DGS 虽以实时渲染与高保真著称，但数百万高斯及其属性（位置、协方差、球谐系数、不透明度）造成严重过参数化，单个无界场景常需数百 MB 存储，制约部署与传输。已有压缩工作大多依赖剪枝或量化等孤立手段，忽视了高斯锚点（anchor）之间的空间组织结构。本文提出首个面向 3DGS 的上下文压缩框架 HAC：观察到非结构化的锚点点云与结构化的二值哈希网格（binary hash grid）之间存在强互信息——哈希网格以极低成本编码空间占用信息，可为每个锚点的属性预测提供可靠的空间连续性先验。具体而言，HAC 基于结构化锚点表示 Scaffold-GS，设计上下文模型从哈希网格特征中挖掘锚点的空间关系并预测其属性分布；在熵编码阶段用高斯似然精确建模每个量化属性的概率分布，并引入自适应量化模块为每个属性估计精确的量化步长，以高精度量化换取解码端保真度恢复；同时结合自适应掩码（adaptive masking）策略在训练中剔除无效高斯与锚点。上述熵约束在优化过程中端到端联合学习，压缩率与保真度可显式权衡，无需额外后处理。在 Mip-NeRF 360、Tanks & Temples、Deep Blending 数据集上，HAC 相比原版 3DGS 实现超过 75× 的体积缩减且渲染保真度不降反升；相比当时最优的结构化表示 Scaffold-GS 再压缩 11× 以上，同时 PSNR/SSIM 更高。该工作开创了"基于上下文的 3DGS 压缩"研究方向，后续 HAC++、ContextGS 等工作沿此脉络持续发展。

**亮点**：

1. **首个基于上下文建模的 3DGS 压缩框架，用"互信息"替代孤立剪枝/量化**：创新性地利用非结构化锚点点云与结构化二值哈希网格之间的互补关系做上下文建模——哈希网格以几乎零成本提供空间连续性先验，上下文模型据此预测锚点属性的概率分布，为熵编码提供精准的率失真支撑，开辟了 3DGS 上下文压缩新范式
2. **自适应量化 + 高斯熵模型 + 自适应掩码三位一体**：为每个量化属性自适应估计量化步长（高精度量化换取解码保真），以高斯似然精确建模属性概率用于算术熵编码，并以自适应掩码剔除无效高斯与锚点；熵约束在优化中端到端联合学习，无需后处理即可同时获得高压缩率与高保真度
3. **压缩 75×+ 且质量更高，率失真性能大幅领先**：相比原版 3DGS 体积缩减超 75 倍、较 SOTA 结构化表示 Scaffold-GS 再降 11 倍以上，同时 PSNR/SSIM 不降反升；该框架确立了"结构先验 + 上下文熵模型"作为 3DGS 压缩的主流技术路线，对后续 HAC++、ContextGS 等系列工作产生了深远影响

### 2026-10-22｜CLAY: A Controllable Large-scale Generative Model for Creating High-quality 3D Assets（CLAY：可控高质量三维资产大规模生成模型）

**CLAY: A Controllable Large-scale Generative Model for Creating High-quality 3D Assets**
**CLAY：可控高质量三维资产大规模生成模型**

**方向**：三维生成（3D Generation）　**来源**：SIGGRAPH 2024（最佳论文提名 / Honorable Mention）　**机构**：上海科技大学 × 影眸科技（Deemos）

- **作者**：Longwen Zhang, Ziyu Wang, Qixuan Zhang, Qiwei Qiu, Anqi Pang, Haoran Jiang, Wei Yang, Lan Xu, Jingyi Yu
- **链接**：[arXiv:2406.13897](https://arxiv.org/abs/2406.13897) | 项目页：[clay3d.github.io](https://clay3d.github.io/) | 录用核实：SIGGRAPH 2024 收录并获最佳论文提名（Honorable Mention），收录于 ACM TOG

![CLAY 论文主图：文本/图像/3D 控制基元到高保真几何与 PBR 材质的生成结果](https://km.sankuai.com/api/file/cdn/2756902383/260436743452?contentType=0&isNewContent=false)

**核心内容**：当时主流的单图/文本到三维生成走"2D 升维"路线——先用 2D 扩散模型生成图像或多视角图像，再经重建算法升维为三维，几何细节与多视角一致性受限于 2D 先验。CLAY 选择 3D 原生路线：直接从大规模三维模型数据集中学习 3D 先验。几何侧，它用神经场（neural fields）表示连续、完整的三维表面，设计多分辨率 VAE 将其压缩为分层隐空间；生成骨干采用极简的隐空间 Diffusion Transformer（DiT，纯 Transformer 块，1.5B 参数），并通过渐进式训练方案（从低分辨率到高分辨率逐级训练）在经过精心数据处理管线筛选的超大规模 3D 数据集上稳定收敛。条件侧，CLAY 除文本与图像外还支持多种 3D-aware 控制基元——多视角图像、体素、包围盒、点云、隐式表示等，可从草图级概念设计一路生成到生产级精细资产。外观侧，通过多视角材质扩散模型（DETAIL）生成 2K 分辨率的 PBR 纹理（含 diffuse、roughness、metallic 三个通道），输出直接可用于游戏与影视渲染管线。CLAY 是 3D 原生生成大模型的代表性工作，其产业版本即影眸科技的 Rodin 引擎，后续 Rodin Gen-1、腾讯 Hunyuan3D 等工业级 3D 生成模型均沿此技术脉络发展。

**亮点**：

1. **3D 原生大模型路线的奠基之作，摆脱 2D 升维范式**：以多分辨率 VAE 编码神经场几何 + 1.5B 参数隐空间 DiT 直接从三维数据学习先验，配合渐进式训练（低分辨率到高分辨率逐级扩展）在大规模 3D 数据集上稳定收敛；相比 2D 升维路线，生成的几何细节保真度与多视角一致性显著更高，验证了"3D 数据规模化 + 原生扩散大模型"路线的可行性，直接影响了 TRELLIS、Hunyuan3D 等后续工作
2. **全谱段可控生成 + 2K PBR 材质输出，直通生产管线**：支持文本、图像以及多视角图像、体素、包围盒、点云、隐式表示等 3D-aware 控制基元，覆盖从草图概念到生产级资产的全流程；外观侧的多视角材质扩散模型（DETAIL）生成 2K 分辨率 diffuse/roughness/metallic 三通道 PBR 纹理，生成结果可直接接入游戏引擎与影视渲染管线，而非停留在学术演示级别
3. **学术与产业双重影响力，孵化 Rodin 商业引擎**：获 SIGGRAPH 2024 最佳论文提名（Honorable Mention）并收录于 ACM TOG；其产业版本 Rodin 引擎由影眸科技上线运营，后续 Rodin Gen-1 持续迭代，是国内 3D AIGC 从学术研究走向商业落地的标志性案例，也使 CLAY 成为评测 3D 生成模型时被广泛引用的代表性基线

### 2026-10-23｜PhysDreamer: Physics-Based Interaction with 3D Objects via Video Generation（基于视频生成的物理交互式3D物体动力学）

**PhysDreamer: Physics-Based Interaction with 3D Objects via Video Generation**
**PhysDreamer：基于视频生成的物理交互式3D物体动力学**

**方向**：3D Gaussian Splatting（物理仿真与交互）　**来源**：ECCV 2024 Oral　**机构**：MIT × 斯坦福大学 × 哥伦比亚大学 × 康奈尔大学

- **作者**：Tianyuan Zhang, Hong-Xing Yu, Rundi Wu, Brandon Y. Feng, Changxi Zheng, Noah Snavely, Jiajun Wu, William T. Freeman
- **链接**：[https://arxiv.org/abs/2404.13026](https://arxiv.org/abs/2404.13026) | 项目页：[physdreamer.github.io](https://physdreamer.github.io/) | 录用核实：ECCV 2024 Oral Presentation（Springer LNCS 章节 DOI 10.1007/978-3-031-72627-9_22）

![PhysDreamer：物理仿真+视频扩散先验的交互式3D动力学框架示意图](https://km.sankuai.com/api/file/cdn/2756902383/260662924098?contentType=0&isNewContent=false)

**核心内容**：让静态 3D 物体"动起来且动得合理"是沉浸式虚拟体验的核心需求。与无条件生成或文本条件动态生成不同，动作条件（action-conditioned）的动态合成要求模型感知物体的物理材质属性（如刚度），并将运动预测建立在这些属性之上——但真实物体的材质真值极难测量，缺乏监督数据，材质属性估计一直是开放难题。PhysDreamer 由 MIT、斯坦福、哥伦比亚与康奈尔团队提出（ECCV 2024 Oral），核心思路是：复用视频生成模型从海量真实视频中隐式学到的物体动力学先验，将其蒸馏进物理仿真。具体流程：以 3D Gaussian Splatting 表示静态物体，通过可微物质点法（MPM）仿真器为高斯基元注入物理属性；优化一个空间连续的材质场（如杨氏模量），使给定外力/智能体操纵下仿真的形变渲染成视频后，与视频扩散模型（Stable Video Diffusion）生成的运动保持一致，从而把"视频生成模型知道的物体该怎么动"蒸馏为显式物理参数。训练完成后，材质场与仿真器即可对任意新交互（推、戳、挤压）实时合成物理合理的 3D 动力学响应。论文在花卉、电话、帽子等多种弹性物体上展示结果，用户研究表明其合成互动视频的真实感显著优于 PhysGaussian 等基线方法。

**亮点**：

1. **首次将视频生成模型的动力学先验蒸馏进物理仿真，破解材质真值缺失难题**：真实物体刚度等材质属性缺乏可用的真值数据，监督学习无从下手；PhysDreamer 用 Stable Video Diffusion 的生成结果作为动力学监督信号，通过可微 MPM 反向优化物理材质场，把"数据驱动先验的真实感"与"物理仿真的交互可控性"统一起来——用户施加任意新外力时，仿真器（而非扩散模型）负责生成响应，交互自由度与物理一致性兼得
2. **空间连续材质场建模力学异质性，仿真与渲染共享同一 3DGS 表示**：不同于给物体赋予单一全局刚度的简化做法，PhysDreamer 优化逐点连续的杨氏模量场，使同一物体内不同部位（如花瓣与花茎）呈现不同的力学响应；由于 MPM 仿真与 3DGS 渲染使用同一组高斯基元作为离散载体，外观与物理状态天然对齐，无需网格划分、cage 包裹等几何嵌入处理，延续了 PhysGaussian"所见即所模拟"的路线并把它推进到交互式场景
3. **用户研究严格验证真实感，为具身交互与仿真数据合成提供新范式**：论文设计了系统的人体感知实验，将合成视频与真实拍摄、PhysGaussian、DreamGaussian4D 基线并排对比，结果显示 PhysDreamer 的交互视频真实性显著优于基线、接近真实视频；这一"视频扩散先验 + 可微物理仿真"的框架为 VR/AR 实时交互、数字孪生，以及机器人和具身智能所需的交互式仿真数据合成提供了可扩展的技术路径

### 2026-10-26｜LRM: Large Reconstruction Model for Single Image to 3D（LRM：从单张图像到三维的大规模重建模型）

**LRM: Large Reconstruction Model for Single Image to 3D**
**LRM：从单张图像到三维的大规模重建模型**

**方向**：大规模三维重建基础模型（单图到 3D）　**来源**：ICLR 2024 Oral　**机构**：Adobe Research × 澳大利亚国立大学（ANU）

- **作者**：Yicong Hong, Kai Zhang, Jiuxiang Gu, Sai Bi, Yang Zhou, Difan Liu, Feng Liu, Kalyan Sunkavalli, Trung Bui, Hao Tan
- **链接**：[https://arxiv.org/abs/2311.04400](https://arxiv.org/abs/2311.04400) | 项目页：[yiconghong.me/LRM](https://yiconghong.me/LRM/) | 录用核实：ICLR 2024 Oral Presentation（ICLR 2024 Oral 3D Vision 总结收录论文）

![LRM 论文框架图：Image-to-NeRF 的 Transformer 编码器-解码器架构](https://km.sankuai.com/api/file/cdn/2756902383/260982712881?contentType=0&isNewContent=false)

**核心内容**：LRM 是首个大规模三维重建模型（Large Reconstruction Model），由 Adobe Research 与澳大利亚国立大学合作完成（ICLR 2024 Oral）。它回答了一个基础问题：当 3D 数据与模型容量足够大时，能否像大语言模型一样学到通用的 3D 先验，从单张图像直接前馈重建物体三维？与以往在 ShapeNet 等小规模类别数据集上训练的类别特定方法不同，LRM 采用高度可扩展的 Transformer 架构（5 亿可学习参数），直接从输入图像预测神经辐射场：用自蒸馏预训练的 DINO 模型编码输入图像，图像特征经交叉注意力由大型 Transformer 解码器投影到可学习的三平面（tri-plane）隐式表示，再由 MLP 预测体渲染的颜色与密度；整个网络仅用简单的图像重建损失，在约 100 万物体的大规模多视角数据（Objaverse 合成渲染 + MVImgNet 真实拍摄）上端到端训练。推理时 LRM 约 5 秒即可从单图生成高质量 3D 模型，对真实拍摄、ImageNet 图像、生成模型输出等分布外输入均能产生高质量重建。LRM 开创了"大规模重建基础模型"研究方向，直接催生 GS-LRM、InstantMesh、LGM、TripoSR 等一系列后续工作，本文档收录的 tttLRM、Scal3R 亦属此技术谱系。

**亮点**：

1. **首个 5 亿参数大规模重建模型，验证"3D 大模型 + 大数据"路线**：将单图重建从 ShapeNet 式类别特定范式转向大规模通用 3D 先验学习，Objaverse 合成数据与 MVImgNet 真实数据混合训练赋予模型强泛化能力；论文证明了高容量 Transformer 与海量多视角数据结合可以学到可迁移的 3D 先验，开创了 Large Reconstruction Model 这一研究方向，其"Transformer 直接回归 3D 表示"的范式成为后续 GS-LRM、InstantMesh、TripoSR 等一大批工作的模板
2. **DINO 编码器 + 交叉注意力 Image-to-Triplane 解码器的精巧设计**：特征选择上有意采用自蒸馏 DINO 而非语义导向的 CLIP/ResNet，因其保留重建所需的精细结构与纹理信息；解码器将图像特征经交叉注意力投射到可学习的三平面空间位置编码上，兼顾 NeRF 式连续隐式表示的表示能力与三平面分解带来的计算效率；全程可微、端到端、纯重建损失训练（无 GAN、无扩散先验），架构简洁且高度可扩展
3. **5 秒级前馈推理 + 强分布外泛化**：无需逐形状优化，也不依赖 2D 生成模型的 SDS 蒸馏，单次前向传播约 5 秒即输出 NeRF（可导出 mesh）；在真实照片、ImageNet 图像、生成模型输出等多种 wild 输入上均稳健工作，展示了大规模训练数据带来的泛化红利，为后续在速度（TripoSR 数秒级 CPU 推理）、表示（GS-LRM 转向 3DGS）与长上下文（tttLRM、Scal3R）上的持续演进奠定了基础

### 2026-10-28｜FLARE: Feed-forward Geometry, Appearance and Camera Estimation from Uncalibrated Sparse Views（FLARE：从未标定稀疏视图前馈估计几何、外观与相机）

**FLARE: Feed-forward Geometry, Appearance and Camera Estimation from Uncalibrated Sparse Views**
**FLARE：从未标定稀疏视图前馈估计几何、外观与相机**

**方向**：视觉几何基础模型（前馈式稀疏视图重建）　**来源**：CVPR 2025　**机构**：浙江大学 × 蚂蚁集团 × 牛津大学 × 斯坦福大学

- **作者**：Shangzhan Zhang, Jianyuan Wang, Yinghao Xu, Nan Xue, Christian Rupprecht, Xiaowei Zhou, Yujun Shen, Gordon Wetzstein
- **链接**：[https://arxiv.org/abs/2502.12138](https://arxiv.org/abs/2502.12138) | 项目页：[zhanghe3z.github.io/FLARE](https://zhanghe3z.github.io/FLARE/) | 代码：[github.com/ant-research/FLARE](https://github.com/ant-research/FLARE) | 录用核实：CVPR 2025（IEEE Xplore 收录，DOI: 10.1109/CVPR52734.2025）

![FLARE teaser 图：从未标定稀疏视图前馈推断位姿、几何与外观](https://km.sankuai.com/api/file/cdn/2756902383/261429459447?contentType=0&isNewContent=false)

**核心内容**：FLARE 面向真实应用中极具挑战又非常实用的设定——从未标定的稀疏视角图像（少至 2-8 张输入）中推断高质量的相机位姿与三维几何。传统 SfM+MVS 管线在稀疏视角下特征匹配严重退化，而 DUSt3R/MASt3R 虽引入数据驱动先验，却依赖耗时的全局配准后处理。FLARE 提出前馈式、完全可微的端到端方案，核心是"以相机位姿为桥梁的级联学习范式"：先由位姿估计模块从无标定图像回归点图并通过解析对齐解出相机位姿，再将位姿作为条件注入后续的几何结构与外观学习模块（基于 3D 高斯泼溅表示），通过几何重建与新视角合成两类目标联合优化。模型在多个大规模公共数据集上训练，在位姿估计、几何重建和新视角合成三项任务上同时达到 SOTA，同时保持极高的推理效率——单次前向传播不到 0.5 秒即可输出完整的相机参数、点云与可渲染的 3DGS 场景，为稀疏视图重建提供了兼顾可扩展性、精度与效率的统一解决方案。

**亮点**：

1. **以相机位姿为桥梁的级联学习范式，化解"位姿-几何"联合估计的耦合难题**：不同于把位姿和几何放在同一网络里端到端硬学（训练不稳定、精度互相拖累），FLARE 先独立估计相机位姿，再把位姿作为条件引导几何与外观学习，认识到位姿在"3D 结构映射到 2D 图像平面"中的桥梁作用；位姿估计通过点图回归加解析式对齐（Umeyama 求解）实现，无需 RANSAC 匹配，训练时进一步用预测位姿逐步替代真值位姿做课程式过渡，缓解训练与推理的曝光偏差
2. **几何重建与新视角合成双目标联合优化，3DGS 表示贯通几何与渲染**：几何模块以 3D 高斯为载体，使几何监督（点云/深度损失）与渲染监督（NVS 损失）作用于同一组基元，外观估计从"附属任务"变为驱动几何精度的正则信号；相比 DUSt3R/MASt3R 依赖耗时的全局配准后处理，FLARE 全程前馈可微、无需 BA，在位姿、几何、NVS 三项任务上同时 SOTA，且推理时间低于 0.5 秒
3. **未标定稀疏输入下的强实用性，打通"重建-渲染"一体化交付**：无需相机内参、无需位姿先验，2-8 张随意拍摄的图像即可在 0.5 秒内得到相机参数、稠密几何与可实时渲染的 3DGS 场景；项目页提供在线 demo，代码开源（ant-research/FLARE），为稀疏视图数字化、AR 内容采集等真实落地场景提供了可直接部署的基础模型方案

### 2026-10-29｜RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation（RDT-1B：面向双臂操作的扩散基础模型）

**RDT-1B: a Diffusion Foundation Model for Bimanual Manipulation**
**RDT-1B：面向双臂操作的扩散基础模型**

**方向**：机器人（Robotics / 具身智能·机器人操作基础模型）　**来源**：ICLR 2025　**机构**：清华大学（TSAIL，清华-博世联合机器学习中心）

- **作者**：Songming Liu*, Lingxuan Wu*, Bangguo Li, Hengkai Tan, Huayu Chen, Zhengyi Wang, Ke Xu, Hang Su, Jun Zhu
- **链接**：[https://arxiv.org/abs/2410.07864](https://arxiv.org/abs/2410.07864) | 项目页：[rdt-robotics.github.io/rdt-robotics](https://rdt-robotics.github.io/rdt-robotics) | 代码：[github.com/thu-ml/RoboticsDiffusionTransformer](https://github.com/thu-ml/RoboticsDiffusionTransformer) | 录用核实：ICLR 2025（论文 PDF 首页标注 published as a conference paper at ICLR 2025）

![RDT-1B teaser 图：双臂机器人扩散基础模型](https://km.sankuai.com/api/file/cdn/2756902383/261657254026?contentType=0&isNewContent=false)

**核心内容**：双臂操作（bimanual manipulation）是机器人领域的关键能力，但构建操作基础模型面临两大难题：双臂协同导致动作分布高度多模态，且高质量双臂数据极度稀缺。RDT（Robotics Diffusion Transformer）是首个面向双臂操作的扩散基础模型：以扩散模型天然表达多模态动作分布，并提出可扩展的 Transformer 骨干（Scaler），通过 MLP 输入/输出编码器统一处理图像、语言、本体感觉与动作等异构多模态输入，同时捕捉机器人动作数据的非线性与高频特性。为解决数据稀缺，论文设计了物理可解释的统一动作空间——以 128 维统一表示对齐不同机器人的原始动作（位置/速度/关节/末端等），在保留物理含义的前提下实现跨本体的物理知识迁移。RDT 在迄今最大规模的多机器人数据集上预训练，参数量达 1.2B，是目前最大的机器人操作扩散基础模型；再在自建 6k+ 条双臂操作数据上微调。真机实验中，RDT 显著超越 OpenVLA、Octo、Diffusion Policy 等现有方法，可零样本泛化到未见物体与场景、理解并执行语言指令，仅凭 1~5 条演示即可学会新技能，并能完成调酒、整理桌面等复杂灵巧任务。代码、模型权重与数据全部开源。

**亮点**：

1. **物理可解释的统一动作空间，破解跨本体动作表示难题**：不同于简单拼接向量或离散化 token 的做法，RDT 设计 128 维统一动作空间，通过"以物理量通道对齐+原动作可逆映射"的方式统一异构机器人的动作表示——既能融合多本体数据预训练，又保留原始动作的物理意义，使预训练学到的物理知识可迁移到具体本体；这是扩散范式机器人大模型实现跨本体知识迁移的关键设计
2. **面向机器人数据特性的可扩展扩散 Transformer（Scaler）**：针对机器人动作数据低维高频、多模态异构的特点，RDT 在 Transformer 上做系统性改造——MLP 输入/输出编码器统一编码图像、语言、本体感觉与动作序列，结合注意力层规范化（QK-Norm、RMSNorm）与旋转位置编码，配合扩散模型刻画多模态动作分布；验证了操作基础模型同样服从缩放定律，1.2B 参数成为当时最大的机器人操作扩散基座
3. **大规模预训练 + 少样本微调的强泛化能力**：在最大规模多机器人数据集上预训练后，仅用 6k+ 条自采双臂 ALOHA 数据微调，即在 7 项真实双臂任务上大幅超越 OpenVLA、Diffusion Policy 等基线；具备零样本泛化（未见物体/场景）、语言指令跟随、1~5 条演示学新技能等能力，代码、权重与数据集全部开源（登顶 HuggingFace 机器人模型热度榜），成为后续双臂/具身操作研究的重要基座

### 2026-10-30｜MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer（MeshFlow：基于 MeshVAE 与流式扩散 Transformer 的高效艺术级网格生成）

**MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer**
**MeshFlow：基于 MeshVAE 与流式扩散 Transformer 的高效艺术级网格生成**

**方向**：Flow Matching 生成（流式扩散 / Rectified Flow × 三维生成）　**来源**：CVPR 2026 Highlight　**机构**：Meta AI × 香港科技大学

- **作者**：Weiyu Li, Antoine Toisoul, Tom Monnier, Roman Shapovalov, Rakesh Ranjan, Ping Tan, Andrea Vedaldi
- **链接**：[https://arxiv.org/abs/2606.04621](https://arxiv.org/abs/2606.04621) | 项目页：[mesh-flow.github.io](https://mesh-flow.github.io/) | 代码：[github.com/facebookresearch/meshflow](https://github.com/facebookresearch/meshflow) | 录用核实：CVPR 2026 Highlight（arXiv 页面标注 CVPR2026 Highlight）

![MeshFlow teaser 图：非自回归并行生成高质量艺术级网格，约 1 秒完成](https://km.sankuai.com/api/file/cdn/2756902383/261889833908?contentType=0&isNewContent=false)

**核心内容**：三维网格是 AR/VR、游戏与影视特效的标准资产表示，但现有网格生成器大多借鉴 LLM 采用自回归（AR）next-token 预测——推理代价随网格规模二次增长，且必须将顶点坐标离散量化（通常仅 128 级），带来顶点坍缩、面片重叠等量化误差。MeshFlow 走出一条完全不同的路径：借鉴图像/视频潜空间扩散的成功经验，将「连续顶点 × 离散拓扑」的网格压缩进一个紧凑、连续的隐空间，再用流匹配并行生成。核心组件 MeshVAE 为每个顶点学习一个由位置、法向与边嵌入组成的连续隐向量——两顶点间是否存在边，由二者隐向量距离是否低于阈值判定（对比学习监督），顶点法向则编码绕顶点的边序从而确定面片拓扑；编码器将网格信息打包进 1/4 顶点子集实现下采样，token 向量数比朴素 tokenizer 少 72 倍、比最高效的现有 tokenizer 少 16 倍，且全程无离散化。在此隐空间上，作者训练 Rectified Flow Diffusion Transformer，一次前向并行生成全部顶点与连接关系，可从点云或图像条件生成网格，推理约 1 秒、比最快的自回归网格生成器快 18 倍，同时在标准艺术级网格生成基准上取得 SOTA 精度。

**亮点**：

1. **MeshVAE：把「离散拓扑」连续化，网格首次进入无量化、可扩散的隐空间**：为每个顶点学习「位置+法向+边嵌入」三元连续隐向量，边连接用特征距离阈值判定并由对比学习监督，顶点法向自然承载边序（winding order）信息，省去复杂的边序编码机制；仅用 1/4 顶点即可高保真重建，token 向量数比朴素方案少 72 倍、比最先进 tokenizer 少 16 倍，且不量化顶点坐标，从根源上规避了 AR 范式的坐标量化误差与顶点坍缩问题
2. **Rectified Flow 并行生成，18 倍加速、推理代价随网格规模线性增长**：在 MeshVAE 隐空间上训练 DiT 骨干的整流流匹配生成器，所有顶点与连接一次性并行生成，打破 AR next-token 范式「网格越大推理越慢」的二次复杂度瓶颈；生成耗时约 1 秒，比最快的自回归网格生成器快 18 倍，同时在标准艺术级网格基准上达到 SOTA 准确率，验证了「图像式 latent diffusion」路线在网格模态上的可行性与优越性
3. **为「艺术家级」网格资产生成提供新范式，支持点云/图像多条件扩展**：相比从 SDF 提取的网格（面片过多、棱角被抹平、难以编辑），MeshFlow 直接生成的网格结构规整、顶点数适中、贴合艺术家创作与实时渲染需求；支持点云条件与图像条件生成，代码开源（facebookresearch/meshflow），为游戏、影视、VFX 的生产级网格内容生成提供了可落地的技术底座

### 2026-11-02｜SpatialTracker: Tracking Any 2D Pixels in 3D Space（SpatialTracker：在三维空间中追踪任意 2D 像素）

**SpatialTracker: Tracking Any 2D Pixels in 3D Space**
**SpatialTracker：在三维空间中追踪任意 2D 像素**

**方向**：视觉几何基础模型（视频 3D 点轨迹追踪）　**来源**：CVPR 2024 Highlight　**机构**：浙江大学（CAD&CG 国家重点实验室）× 蚂蚁集团 × UC Berkeley

- **作者**：Yuxi Xiao, Qianqian Wang, Shangzhan Zhang, Nan Xue, Sida Peng, Yujun Shen, Xiaowei Zhou
- **链接**：[https://arxiv.org/abs/2404.04319](https://arxiv.org/abs/2404.04319) | 项目页：[henry123-boy.github.io/SpaTracker](https://henry123-boy.github.io/SpaTracker/) | 代码：[github.com/henry123-boy/SpaTracker](https://github.com/henry123-boy/SpaTracker) | 录用核实：CVPR 2024 Highlight（IEEE Xplore 收录，DOI: 10.1109/CVPR52733.2024.01929）

![SpatialTracker teaser 图：将 2D 像素抬升至 3D 空间进行跟踪](https://km.sankuai.com/api/file/cdn/2756902383/262199927553?contentType=0&isNewContent=false)

**核心内容**：从视频中恢复密集且长距离的像素运动是一个困难问题——3D 到 2D 的投影过程导致 2D 运动域中出现遮挡与不连续，而 2D 特征相关性在遮挡边界附近容易混入无关上下文。SpatialTracker 的核心主张是：底层 3D 运动往往简单且低维（旋转在 3D 中仅需 3 个参数，遮挡可用 z-buffer 自然表达），因此应在 3D 空间中估计点轨迹。方法上，先用现成单目深度估计器将 2D 像素抬升至 3D，每帧用 triplane 表示（特征点云正交投影平均 splat 到三个平面再卷积补全）紧凑编码 3D 外观与几何特征，随后以滑动窗口方式用 Transformer 在 3D 空间中迭代更新查询像素的 3D 轨迹；训练时施加 ARAP（尽可能刚性）约束，并通过自监督学习的刚性嵌入将像素软聚类为不同刚性部件，被遮挡像素的运动可借助同刚体组内可见邻域推断。模型在 TAP-Vid、BADJA、PointOdyssey 等公开跟踪基准上达到 SOTA，尤其擅长面外旋转、快速复杂形变与长时遮挡等挑战场景。

**亮点**：

1. **把点跟踪从 2D 图像空间搬到 3D 空间，用几何表达力化解投影歧义**：区别于 CoTracker/TAPIR 等在 2D 空间做特征相关性的主流路线，SpatialTracker 利用单目深度先验把像素抬升至 3D 后再执行 3D 特征相关性——3D 上下文更有空间意义（遮挡即深度排序、旋转即低维刚体变换），显著改善面外旋转与自遮挡等 2D 表征天然失效的场景；3D 轨迹可通过任意深度估计器反投影回 2D，兼容既有 2D 跟踪评测协议
2. **Triplane 表示高效编码逐帧 3D 特征，兼顾稠密覆盖与计算代价**：将抬升后的特征点云（2.5D、非规则无序）正交投影并平均 splat 到三个相互垂直的平面上，再以 2D 卷积补全特征——相比体素化 + 3D 卷积省去大量显存与计算，表示紧凑且规则，任意 3D 点的特征可通过三平面双线性插值直接查询，为逐帧全量 3D 特征编码提供了轻量方案
3. **ARAP 刚性约束 + 自监督刚性嵌入，用 3D 运动先验补全遮挡区域**：对刚性嵌入相似的点对施加「3D 距离随时间保持不变」的软约束，刚性嵌入本身无需部件标注、由一致性损失自监督学习，训练后还能免费产出逐像素刚性部件分割；遮挡或歧义像素的轨迹可由同刚体组内明确可见的邻域点推断，是 3D 跟踪相对 2D 跟踪独有的结构化先验

### 2026-11-03｜3D Diffuser Actor: Policy Diffusion with 3D Scene Representations（3D Diffuser Actor：基于三维场景表征的策略扩散）

**3D Diffuser Actor: Policy Diffusion with 3D Scene Representations**
**3D Diffuser Actor：基于三维场景表征的策略扩散模型**

**方向**：机器人（机器人操作 / 3D 策略学习）　**来源**：CoRL 2024　**机构**：卡内基梅隆大学（CMU）

- **作者**：Tsung-Wei Ke*, Nikolaos Gkanatsios*, Katerina Fragkiadaki（*共同一作）
- **链接**：[https://arxiv.org/abs/2402.10885](https://arxiv.org/abs/2402.10885) | 项目页：[3d-diffuser-actor.github.io](https://3d-diffuser-actor.github.io/) | 代码：[github.com/nickgkan/3d_diffuser_actor](https://github.com/nickgkan/3d_diffuser_actor) | 录用核实：CoRL 2024（项目页与 GitHub 官方实现均标注 CoRL 2024）

![3D Diffuser Actor 在 RLBench 与 CALVIN 上的 SOTA 对比图](https://km.sankuai.com/api/file/cdn/2756902383/262461858627?contentType=0&isNewContent=false)

**核心内容**：从人类演示中学习机器人操作策略，面临两大互补难题：动作分布天然多模态——同一时刻存在多种等价动作，需要生成式建模而非确定性回归；同时 2D 图像策略对新相机视角泛化差，而基于感知深度把单/多相机特征提升到 3D 工作空间的 3D 策略已展现出跨视角泛化优势。3D Diffuser Actor 首次统一这两条路线：给定语言指令，模型构建视觉场景的 3D 表征，并以之为条件用条件扩散模型迭代去噪机器人末端执行器的 3D 位姿轨迹。其核心是一个新颖的 3D 去噪 Transformer——在每一去噪迭代中，把噪声末端轨迹中的每个姿态估计也 token 化为 3D 场景 token，通过 3D 相对位置注意力（3D relative attention）与 3D 视觉 token、语言 token 及本体感觉（动作历史）联合交互，为每个噪声姿态预测 3D 平移与旋转误差，实现场景与动作在同一 3D 空间中的统一推理。该模型在 RLBench 18 任务多视图设定下取得绝对 +18.1%、单视图 +13.1% 的大幅 SOTA 提升；在 CALVIN 零样本未见场景泛化设定上相对提升 9%；真机上用 Franka 机械臂、单相机每任务仅 15 条演示即可学会 12 个多模态操作任务。彻底的消融实验证明：3D 表征、3D 相对位置注意力、token 化场景表征等设计选择显著优于 2D 表征、回归/分类动作目标、绝对位置注意力与整体非 token 化 3D 场景嵌入。

**亮点**：

1. **首个把扩散策略与 3D 场景表征统一进单一架构的操作策略**：用扩散目标建模动作分布的多模态——不同演示给出的多种等价抓取方式都能被表达；同时把视觉、语言、本体感觉与噪声动作全部 token 化进 3D 机器人工作空间联合推理，视觉 token 与动作 token 在公共 3D 空间直接交互，无需网络隐式学习 2D→3D 映射，跨相机视角泛化显著强于 2D 策略
2. **3D 相对位置注意力是性能与泛化的关键设计**：每个去噪迭代中噪声末端位姿被显式表示为 3D token，通过相对位置注意力与场景/语言 token 交互并逐姿态预测平移与旋转误差；消融显示该设计显著优于绝对位置注意力（绝对注意力使模型记忆固定视角下的空间布局）、整体非 token 化 3D 嵌入及 2D 表征 + 回归/分类目标
3. **RLBench / CALVIN 双基准大幅 SOTA，真机少样本可用**：RLBench 18 任务多视图绝对 +18.1%、单视图 +13.1%（arXiv v3 摘要口径）；CALVIN 零样本未见场景泛化相对 +9%；真机 Franka 单相机每任务 15 条演示控制 12 个任务，且能显式捕获等价行为的多个模式（如"捡葡萄"3 种、"插销入孔"2 种），代码与模型权重全部开源

### 2026-11-04｜Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion（Self Forcing：弥合自回归视频扩散的训练-测试鸿沟）

**Self Forcing: Bridging the Train-Test Gap in Autoregressive Video Diffusion**
**Self Forcing：弥合自回归视频扩散的训练-测试鸿沟**

**方向**：Flow Matching 生成（流匹配视频扩散 × 自回归实时生成）　**来源**：NeurIPS 2025 Spotlight　**机构**：Adobe Research × 德克萨斯大学奥斯汀分校（UT Austin）

- **作者**：Xun Huang, Zhengqi Li, Guande He, Mingyuan Zhou, Eli Shechtman
- **链接**：[https://arxiv.org/abs/2506.08009](https://arxiv.org/abs/2506.08009) | 项目页：[self-forcing.github.io](http://self-forcing.github.io/) | 代码：[github.com/guandeh17/Self-Forcing](https://github.com/guandeh17/Self-Forcing) | 录用核实：NeurIPS 2025 Spotlight（官方 GitHub 仓库标注，arXiv v2 2025-11-10）

![Self Forcing overview：训练时自回归 rollout 模拟推理、整段分布匹配监督，实现实时流式视频生成](https://km.sankuai.com/api/file/cdn/2756902383/262701269279?contentType=0&isNewContent=false)

**核心内容**：视频扩散模型正沿「双向多步 → 因果少步自回归」演进以支持实时流式生成，但自回归训练长期受暴露偏差（exposure bias）困扰：teacher forcing 类范式在训练时基于真实干净上下文帧去噪下一帧，推理时却必须以自身不完美的生成结果为条件，训练-测试分布错位导致误差逐帧滚雪球。此前的 CausVid（Diffusion Forcing + 分布匹配蒸馏）虽实现了少步自回归生成，但其训练时的输出分布与推理时不一致——蒸馏匹配的是"错误的分布"。Self Forcing 的解法直截了当：训练时就完整模拟推理过程，以 KV cache 为自身生成的历史帧执行自回归 rollout 逐帧去噪下一段，使训练输入分布与推理完全一致；再对 rollout 得到的整段输出视频施加分布匹配损失（DMD 类），以「整段生成视频 vs 真实视频」的分布对齐为监督目标，而非逐帧损失。为控制训练开销，采用少步扩散模型配合随机梯度截断（stochastic gradient truncation）策略。以 Wan2.1 1.3B 流匹配视频扩散模型为基座，在单张 H100 上实现 17 FPS、0.69 秒首帧延迟的实时流式生成（81 帧 832×480），VBench 总分 84.31 匹配甚至超越慢 20 余倍的非因果教师模型 Wan2.1（84.26 分、0.78 FPS、103 秒延迟），并在人类偏好研究中超越全部基线；滚动 KV cache（rolling KV cache）配合局部注意力训练可稳定外推超出训练长度的长视频，为实时交互式内容创作与世界模型式逐帧生成铺平道路。

**亮点**：

1. **训练即推理：自回归 rollout + KV cache 从根源消除暴露偏差**：与 teacher forcing / Diffusion Forcing 在训练时依赖真实干净上下文不同，Self Forcing 在训练阶段就以自身生成历史（KV cache 缓存）为条件执行完整自回归 rollout，训练输入分布与推理完全对齐；并精准指出 CausVid 的关键缺陷——其训练输出（DF 方案生成）不属于推理时模型自身产出的分布，导致 DMD 蒸馏匹配错误分布，Self Forcing 修复了这一根本性问题
2. **整段视频级分布匹配损失，让模型学会"自我纠错"**：不再用逐帧损失孤立监督每一帧，而是对 rollout 产生的完整视频施加 DMD 类分布匹配损失，直接评估整段生成序列的质量——早期帧的微小误差会传播到后续帧并被整体损失感知，模型由此学会在推理分布下生成并抑制误差累积；配合少步扩散 + 随机梯度截断，rollout 训练的计算开销被控制在可行范围
3. **单卡实时流式生成，质量匹敌非因果教师**：基于 Wan2.1 1.3B 实现单张 H100 上 17 FPS、0.69 秒首帧延迟的流式生成（教师 Wan2.1 为 0.78 FPS、103 秒延迟），VBench 总分 84.31 超过教师 84.26、语义维度 81.28 vs 80.09，人类偏好研究胜过 CausVid、SkyReels-V2 等全部基线；滚动 KV cache 配合局部注意力训练规避朴素方案的长视频伪影，支持超出训练长度的高质量长视频外推，代码、权重与在线 Demo 全部开源

### 2026-11-06｜BG-Triangle: Bézier Gaussian Triangle for 3D Vectorization and Rendering（BG-Triangle：面向三维矢量化与渲染的贝塞尔高斯三角形）

**BG-Triangle: Bézier Gaussian Triangle for 3D Vectorization and Rendering**
**BG-Triangle：面向三维矢量化与渲染的贝塞尔高斯三角形**

**方向**：3DGS 结构优化（矢量图形 × 高斯概率模型的混合三维表示与可微渲染）　**来源**：CVPR 2025　**机构**：KU Leuven × 上海科技大学

- **作者**：Minye Wu（吴旻烨）*, Haizhao Dai（戴海钊）*, Kaixin Yao（姚凯欣）, Tinne Tuytelaars, Jingyi Yu（虞晶怡）（* 共同一作）
- **链接**：[arXiv:2503.13961](https://arxiv.org/abs/2503.13961) | 项目主页：[wuminye.github.io/projects/BGTriangle](https://wuminye.github.io/projects/BGTriangle/) | 录用核实：CVF 官网收录（CVPR 2025, pp. 16197-16207）

![BG-Triangle teaser：从多视角图像重建矢量化三维场景，新视角渲染边界锐利](https://km.sankuai.com/api/file/cdn/2756902383/263170347231?contentType=0&isNewContent=false)

**核心内容**：可微渲染允许梯度穿过渲染过程、对三维表示端到端优化，是 3D 重建、逆向渲染与神经场景表示学习的基石。但现有方案（NeRF 体渲染、3DGS 等）为确保可微性，都以平滑概率代理（体密度、高斯基元）近似或重构传统渲染操作，缺乏显式边界定义——高斯核的软性分布天然把细节"糊"掉，且不确定性在视角远离训练视角（如近距离特写）时随遮挡边界累积放大。本文在「确定性 mesh ↔ 概率体渲染」表示谱系上提出新的混合表示 BG-Triangle：形状级用贝塞尔三角形（Bézier triangle）矢量曲面作为图元，一组控制点参数化场景局部曲面区域并编码颜色等属性，可细分为三角网格、直接接入光栅化管线并生成属性缓冲；像素级由属性缓冲生成像素对齐的高斯基元作为渲染代理，实现分辨率无关渲染。针对概率代理无法表达不连续边界的问题，提出不连续感知（discontinuity-aware）渲染：splatting 后利用贝塞尔图元的轮廓边界对边界带内每个像素的高斯混合权重重新计算，抑制图元外部区域的概率不确定性，边界宽度可精确控制锐利程度，并配合 tile 化边界感知渲染在 CUDA 中实现实时性能。训练时从粗糙点云初始化，采用自适应分裂与剪枝（类比自适应细分曲面）适配场景复杂度、可靠处理 LoD 变化——信息量少的区域仅需极少量大图元即可表达。实验显示 BG-Triangle 以远少于 3DGS/Mip-Splatting/Mini-Splatting/Scaffold-GS 的基元数量达到可比渲染质量，边界保真与 LPIPS 感知质量显著更优，支持放大观察精细几何细节；矢量线段可组成三维线条描述场景几何特征。CUDA 实现实时渲染，单张 RTX 3090 约半小时完成单场景重建。

**亮点**：

1. **矢量图形与概率模型的首个三维混合表示**：贝塞尔三角形承担形状级确定性建模（显式轮廓、控制点可编辑、参数高效），高斯承担像素级可微渲染代理，两全其美；在表示谱系上比 3DGS 更靠近确定性端，弥合经典矢量图形与现代可微三维表示之间的鸿沟，为表示设计指出新方向
2. **不连续感知渲染，从表示层面解决边界模糊**：与边界正则化、采样策略等"补丁式"手段不同，BG-Triangle 利用图元自身的矢量轮廓对高斯权重做重计算，直接抑制概率不确定性对边界区域的污染；分辨率无关渲染支持近距离特写下仍保持锐利边缘，这是 NeRF/3DGS 靠调参难以企及的表示级优势
3. **参数效率与矢量化输出**：自适应分裂/剪枝 + LoD 多粒度表达，极少基元数量即达 3DGS 可比质量（LPIPS 感知质量显著更优）；图元矢量线段可直接提取为三维线条表达场景几何特征，为下游几何分析、编辑与压缩打开新空间，实时渲染 + 单卡 3090 半小时重建具备落地可用性

### 2026-11-09｜HumanPlus: Humanoid Shadowing and Imitation from Humans（HumanPlus：人形机器人的影子跟随与人类模仿）

**HumanPlus: Humanoid Shadowing and Imitation from Humans**
**HumanPlus：人形机器人的影子跟随与人类模仿**

**方向**：机器人（Robotics / 具身智能·人形机器人全栈系统与人类模仿学习）　**来源**：CoRL 2024（Outstanding Paper Award 提名）　**机构**：斯坦福大学

- **作者**：Zipeng Fu*, Qingqing Zhao*, Qi Wu*（* 共同项目负责人）, Gordon Wetzstein, Chelsea Finn
- **链接**：[arXiv:2406.10454](https://arxiv.org/abs/2406.10454) | 项目主页：[humanoid-ai.github.io](https://humanoid-ai.github.io/) | 代码：[github.com/MarkFzp/humanplus](https://github.com/MarkFzp/humanplus) | 录用核实：一作 Zipeng Fu 个人主页标注 CoRL 2024，多家媒体报道其获 CoRL 2024 杰出论文提名

![HumanPlus teaser：人形机器人通过单 RGB 相机实时跟随人类操作员动作（shadowing），并自主完成穿鞋、叠衣等任务](https://km.sankuai.com/api/file/cdn/2756902383/263517948845?contentType=0&isNewContent=false)

**核心内容**：人形机器人与人类形态一致，理论上可以直接利用海量的人类数据（动作捕捉、视频、演示）来学习，但实践中一直困难重重：人形感知与控制复杂、人机之间在形体与驱动上存在物理差距、更缺乏一条让机器人从第一人称视觉学习自主技能的数据管线。HumanPlus 提出了一套完整的人形机器人全栈系统，把"用人类数据训练人形机器人"落到实处。系统分三层：① 低层跟随策略（Humanoid Shadowing Transformer, HST）——在现有 40 小时人类动捕数据上用强化学习在仿真中训练全身跟随与轨迹跟踪策略，经 sim-to-real 迁移后，真实机器人仅凭一台普通 RGB 相机即可实时估计人体与手部姿态、并将其重定向为自身的全身控制指令，即"影子跟随"（shadowing）；② 以 shadowing 充当遥操作接口——人类操作员无需动捕服、外骨骼或专用遥操作设备，直接以身示范，机器人实时跟随其动作，从而低成本地采集高质量全身真机操作数据；③ 高层技能策略（Humanoid Imitation Transformer, HIT）——用采集到的数据，以第一人称 RGB 观测进行监督行为克隆训练，让机器人脱离人类自主执行任务。论文在自研定制的 33 自由度、180cm 高的人形机器人上验证整套系统：机器人可以实时跟随操作员完成拳击、打乒乓球等快节奏全身运动，并能仅用最多 40 条演示就自主完成穿鞋后站起行走、从货架卸货、折叠卫衣、整理物品、打字、与另一台机器人打招呼等长时程任务，成功率 60%~100%。硬件设计、仿真环境、低层与高层策略的代码全部开源。

**亮点**：

1. **单 RGB 相机实时全身动捕，把"人形用人类数据"从口号变为工程现实**：HST 低层策略在 40 小时人类动捕数据上仿真 RL 训练后直接 sim-to-real，零真机微调即可让机器人仅凭一台普通相机实时跟随人体全身 + 手部运动，彻底摆脱动捕服、外骨骼与专用遥操作设备，破解了"人形机器人理论上能用人类数据、实际上用不上"的僵局
2. **Shadowing 即遥操作，重构真机数据采集管线**：把"跟随人类"本身变成数据接口——操作员以身示范、机器人实时跟随，天然绕开了动捕/VR 遥操作的高成本与低自然度，为全身遥操作数据规模化采集提供了极简方案，与 UMI（手持夹爪）、ALOHA（双臂遥操）形成互补的第三条数据采集路线
3. **全栈系统级验证 + 彻底开源，树立人形模仿学习标杆**：33-DoF、180cm 定制人形真机上，第一人称 BC 高层策略（HIT）以 ≤40 条演示、60-100% 成功率完成穿鞋起身、货架取物、叠衣、打字等多样长时程任务，覆盖"数据采集 → 低层跟随 → 高层模仿"完整闭环；硬件、仿真、HST/HIT 代码全面开源，成为后续人形机器人模仿学习与遥操作研究（如大量 H1/G1 生态工作）的事实参照系统

### 2026-11-10｜MVSGaussian: Fast Generalizable Gaussian Splatting Reconstruction from Multi-View Stereo（MVSGaussian：基于多视图立体的快速可泛化高斯泼溅重建）

**MVSGaussian: Fast Generalizable Gaussian Splatting Reconstruction from Multi-View Stereo**
**MVSGaussian：基于多视图立体的快速可泛化高斯泼溅重建**

**方向**：多视图立体重建（MVS / 可泛化 3DGS 重建）　**来源**：ECCV 2024　**机构**：华中科技大学（HUST）× 南洋理工大学 S-Lab（NTU）

- **作者**：Tianqi Liu, Guangcong Wang, Shoukang Hu, Liao Shen, Xinyi Ye, Yuhang Zang, Zhiguo Cao, Wei Li, Ziwei Liu
- **链接**：[arXiv:2405.12218](https://arxiv.org/abs/2405.12218) | GitHub：[github.com/TQTQliu/MVSGaussian](https://github.com/TQTQliu/MVSGaussian) | 录用核实：官方 GitHub 仓库标题明确标注 [ECCV 2024]（arXiv 页面 Comments 为空，故以作者官方仓库为准）

![MVSGaussian pipeline：MVS 深度估计编码几何感知高斯表示，解码为高斯参数，混合高斯渲染支持实时新视角合成与快速逐场景微调](https://km.sankuai.com/api/file/cdn/2756902383/263764271014?contentType=0&isNewContent=false)

**核心内容**：MVSGaussian 是一篇把传统 MVS（多视图立体）管线与可泛化 3D Gaussian Splatting 系统性结合的工作，核心目标是让高斯泼溅像 MVS 一样具备跨场景泛化能力，同时保留其实时渲染优势。此前 3DGS 逐场景优化需要数分钟训练，而可泛化 NeRF 方法虽然能泛化到未见场景，却需要分钟级微调和秒级渲染，两头都不快。MVSGaussian 的方案分三步：① 几何感知高斯编码——以 MVSNet 框架的平面扫描代价体积深度估计为骨架，将估计的深度图反投影为像素对齐的 3D 点，并在其上编码几何感知的高斯表示，再直接解码出高斯的全部参数（位置、协方差、不透明度、颜色，其中颜色以 RGB 直接替代球谐函数以适配稀疏视图泛化设定）；② 混合高斯渲染——在高斯光栅化中集成高效体渲染设计，兼顾光栅化速度与体渲染质量，提升新视角合成的真实感；③ 多视图几何一致聚合——对可泛化模型输出的多视图点云做几何一致的聚合，作为逐场景微调的优质初始化，使单个新场景仅需约 10 秒微调即可获得更高质量且可实时渲染的表示。在 DTU、Real Forward-facing、NeRF Synthetic 和 Tanks and Temples 四个数据集上，MVSGaussian 在泛化质量、实时渲染速度和逐场景优化效率三方面均达到当时最优水平。

**亮点**：

1. **用 MVS 代价体积深度估计为 3DGS 提供几何先验，打通"泛化重建"路径**：不同于 pixelSplat 等依赖双视图单目特征拼接的方案，MVSGaussian 直接复用 MVSNet 成熟的平面扫描多视图匹配框架估计深度，将经典 MVS 数十年积累的几何先验转化为像素对齐高斯的初始化信号，单次前向传播即可重建未见场景，几何定位更准、高斯更干净，是"MVS 管线 → 可泛化 3DGS"路线的代表工作
2. **混合高斯渲染兼顾质量与速度**：纯光栅化 3DGS 在稀疏视图泛化设定下容易出现渲染伪影，MVSGaussian 在高斯光栅化管线中融合高效体渲染设计，以极小的额外开销显著提升新视角合成的真实感，实现"比可泛化 NeRF 快几个数量级、比 vanilla 3D-GS 训练成本更低且质量更好"的双重优势
3. **多视图几何一致聚合 + 10 秒级逐场景微调**：提出多视图几何一致聚合策略，把前馈模型输出的多视图点云聚合成高质量的逐场景初始化，使每个新场景仅需约 10 秒微调即可达到更优渲染质量并保持实时渲染——相比可泛化 NeRF 方法的分钟级微调 + 秒级渲染，整条管线效率提升约一个数量级，为 3DGS 走向大规模实际部署提供了工程可行的范式

### 2026-11-11｜Wonder3D: Single Image to 3D using Cross-Domain Diffusion（Wonder3D：基于跨域扩散的单图到三维生成）

**Wonder3D: Single Image to 3D using Cross-Domain Diffusion**
**Wonder3D：基于跨域扩散的单图到三维生成**

**方向**：三维生成（3D Generation / Image-to-3D）　**来源**：CVPR 2024　**机构**：香港大学（HKU）× 清华大学 × 马普信息学研究所（MPI-INF）

- **作者**：Xiaoxiao Long, Yuan-Chen Guo, Cheng Lin, Yuan Liu, Zhiyang Dou, Lingjie Liu, Yuexin Ma, Song-Hai Zhang, Marc Habermann, Christian Theobalt, Wenping Wang
- **链接**：[arXiv:2310.15008](https://arxiv.org/abs/2310.15008) | 项目主页：[www.xxlong.site/Wonder3D](https://www.xxlong.site/Wonder3D/) | 代码：[github.com/xxlong0/Wonder3D](https://github.com/xxlong0/Wonder3D) | 录用核实：CVF Open Access 官方收录（CVPR 2024, pp. 9970-9980）

![Wonder3D teaser：输入单张图像，跨域扩散联合生成多视图法线图与彩色图，重建带纹理三维网格](https://km.sankuai.com/api/file/cdn/2756902383/263991954733?contentType=0&isNewContent=false)

**核心内容**：Wonder3D 是单图到三维生成方向的里程碑工作之一。此前图像到 3D 主要有两条路线：SDS 蒸馏路线（DreamFusion、Magic3D 等）借助 2D 扩散先验可生成多样结果，但每个样本需要数十分钟到数小时的逐场景优化，且常伴随 Janus 多面脸、过饱和与多视角不一致问题；前馈重建路线速度快，但几何精度与纹理质量受限。Wonder3D 的核心观察是：多视角间的几何一致性应当显式地编码在生成过程中，而不是交给重建阶段兜底。为此它设计了一个跨域扩散模型（Cross-Domain Diffusion Model）：在多视图扩散模型（基于 Zero123 微调）基础上引入跨域注意力层，使 RGB 色彩域与法线域在去噪过程中互相交换信息，一次性联合生成 6 个视角的颜色图及对应法线图——法线域显式携带几何信号，从而保证多视角之间几何与纹理的一致性。随后提出法线融合（Normal Fusion）方法：将多视图法线图融合为一张面向输入视角的屏幕空间法线图，作为可靠的单目几何先验引导 NeuS 式 SDF 优化，实现快速且高质量的三维重建。整个流程仅需 2~3 分钟即可从单张图像生成高保真带纹理网格，速度比 SDS 方法快约一个数量级。论文开源后 GitHub 获 4.5K+ Stars，被广泛作为单图 3D 生成的代表性基线，其"多视图跨域扩散 + 几何引导重建"范式深刻影响了后续工作。

**亮点**：

1. **跨域注意力让 RGB 与法线两个模态在扩散去噪中互相导引，一次前向生成几何纹理一致的多视图**：不同于只在颜色域内做一致性约束的此前多视图扩散方法，Wonder3D 引入跨域注意力使色彩域与法线域在每个去噪层交换信息，让模型在生成颜色时"看得见"几何、生成法线时"看得见"纹理，用显式的法线域把 2D 扩散先验升级为几何感知先验，从生成源头保证多视角一致
2. **法线融合 + 单目法线引导 SDF 优化，2****~3 分钟完成高保真重建**：提出法线融合方法将多视图法线图融合为屏幕空间单目法线先验，替代不可靠的预测深度/法线直接监督，引导 NeuS 式 SDF 优化快速收敛；相比 SDS 方法数十分钟到数小时的逐场景优化，全流程加速约一个数量级，同时显著缓解 Janus 问题与多视角不一致伪影，确立了"多视图跨域扩散生成 + 几何引导神经表面重建"的两阶段范式
3. **单图 3D 生成领域影响力最大的开源基线之一**：代码、模型权重全面开源（GitHub 4.5K+ Stars），覆盖卡通角色、真实物体等多种输入类型的稳健效果，使其成为学界与工业界广泛对比的基线；后续 CraftsMan3D、Unique3D、Era3D 等一批高保真图像到三维工作均沿"多视图 RGB+法线联合生成 → 快速网格重建"的思路演进，本文档已收录的多篇生成类工作亦受其范式影响

### 2026-11-12｜SC-GS: Sparse-Controlled Gaussian Splatting for Editable Dynamic Scenes（SC-GS：面向可编辑动态场景的稀疏控制高斯泼溅）

**SC-GS: Sparse-Controlled Gaussian Splatting for Editable Dynamic Scenes**
**SC-GS：面向可编辑动态场景的稀疏控制高斯泼溅**

**方向**：4D 动态场景重建（4D Dynamic Scene Reconstruction / 动态高斯泼溅）　**来源**：CVPR 2024　**机构**：香港大学（HKU）× VAST × 浙江大学

- **作者**：Yi-Hua Huang*, Yang-Tian Sun*, Ziyi Yang, Xiaoyang Lyu, Yan-Pei Cao, Xiaojuan Qi（*共同一作，Equal Contribution）
- **链接**：[arXiv:2312.14937](https://arxiv.org/abs/2312.14937) | 项目主页：[yihua7.github.io/SC-GS-web](https://yihua7.github.io/SC-GS-web/) | 代码：[github.com/CVMI-Lab/SC-GS](https://github.com/CVMI-Lab/SC-GS) | 录用核实：IEEE Xplore 收录 CVPR 2024 proceedings（doc 10657650）

![SC-GS teaser：单目动态视频驱动稀疏控制点，实现高保真动态视角合成与外观保持的运动编辑](https://km.sankuai.com/api/file/cdn/2756902383/264217972797?contentType=0&isNewContent=false)

**核心内容**：将 3DGS 扩展到动态场景的主流做法（Deformable 3DGS、4DGS 等）为每个高斯独立配置形变场查询（逐高斯 MLP 偏移或 4D 特征体），自由度极高且逐点独立，导致训练缓慢、运动轨迹噪声大、新视角下泛化差。SC-GS 的出发点是对真实世界运动的观察：**运动是稀疏的、空间连续的、局部刚性的**。基于此它将动态场景的运动与外观显式分解为两个表示：（1）外观由规范空间（canonical space）中的稠密 3D 高斯表达；（2）运动由数量远少于高斯（约 512 个 vs 约 10 万个高斯）的**稀疏控制点**学习紧凑的 6-DoF 变换基——变形 MLP 以控制点位置和时间为条件，预测每个控制点随时间变化的旋转（四元数）与平移；稠密高斯的运动场则通过 KNN 找邻近控制点、以高斯核径向基函数（RBF）权重做局部插值（类 Linear Blend Skinning）得到。训练中引入自适应策略动态调整控制点的位置与数量以匹配不同区域的运动复杂度，并设计 ARAP（as-rigid-as-possible）损失鼓励学到的运动保持空间连续与局部刚性，缓解单目视频重建的病态性。在 D-NeRF 等基准上取得动态视角合成 SOTA 并保持高渲染速度。更重要的是，由于运动-外观显式分解与稀疏控制图的存在，SC-GS 首次支持**保持外观的交互式运动编辑**——用户拖拽控制点即可改变重建场景的运动或形状，为动态数字资产制作提供了全新接口。该工作是本文档 2026-10-13 收录的 MoSca 等"稀疏轨迹/运动基底"路线的直接先驱。

**亮点**：

1. **以约 0.5% 数量的稀疏控制点学习紧凑 6-DoF 运动基，替代逐高斯形变场**：观察到真实运动稀疏、连续、局部刚性后，用约 512 个控制点（vs 约 10 万个高斯）+ 变形 MLP 学习紧凑变换基，经 KNN+RBF 局部插值驱动稠密高斯运动——把高自由度的逐点形变建模降维为低维运动子空间学习，训练更快、轨迹更平滑、新视角泛化更好，直接启发了后续 MoSca（运动脚手架）等稀疏轨迹路线
2. **自适应控制点管理 + ARAP 局部刚性正则，从优化层面驯服单目动态重建的病态性**：训练中自适应增删和移动控制点以匹配不同区域的运动复杂度，ARAP 损失强制运动空间连续与局部刚性；两者共同保证从单目视频中同时学出高质量的外观、几何与运动，D-NeRF 等基准上动态视角合成定量与定性均超既有方法且保持实时渲染
3. **首个支持外观保持交互式运动编辑的动态高斯框架**：运动与外观显式分解 + 显式控制点图，使用户通过拖拽控制点即可实时编辑重建场景的运动或形状，外观保持高保真——此前 NeRF/3DGS 动态方法均不具备该能力，为动态数字资产创作与 AIGC 场景编辑提供了高效直观的新接口

### 2026-11-13｜VGGSfM: Visual Geometry Grounded Deep Structure From Motion（VGGSfM：视觉几何奠基的深度运动恢复结构）

**VGGSfM: Visual Geometry Grounded Deep Structure From Motion**
**VGGSfM：视觉几何奠基的深度运动恢复结构**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models / 端到端 SfM）　**来源**：CVPR 2024　**机构**：Meta AI Research（GenAI）× 牛津大学 VGG

- **作者**：Jianyuan Wang, Nikita Karaev, Christian Rupprecht, David Novotny
- **链接**：[arXiv:2312.04563](https://arxiv.org/abs/2312.04563) | 项目主页：[vggsfm.github.io](https://vggsfm.github.io/) | 代码：[github.com/facebookresearch/vggsfm](https://github.com/facebookresearch/vggsfm) | 录用核实：官方仓库 bibtex 标注 Proceedings of the IEEE/CVF CVPR 2024（pp. 21686–21697）

![VGGSfM teaser：输入无约束图像集合，全可微 SfM 管线同时恢复相机位姿与三维点云](https://km.sankuai.com/api/file/cdn/2756902383/264427260811?contentType=0&isNewContent=false)

**核心内容**：经典 SfM（以 COLMAP 为代表）是一条高度非可微的多阶段手工流水线——关键点检测与匹配、两视图几何、增量式图像注册、三角化、捆绑调整（BA）环环相扣，上游误差逐级传播，在图像重叠不足、纹理弱、运动过小时极易失败。VGGSfM（Meta AI × 牛津 VGG）提出**首个每个组件都完全可微、可以端到端训练的深度 SfM 管线**，对流水线的三个核心环节做了重构：（1）以深度 2D 点跟踪（基于 CoTracker 微调的 track predictor）直接从图像序列提取像素级精确的跨视图轨迹，取代"成对匹配 → 轨迹拼接"的链式流程，从源头消除两两匹配的误差累积；（2）摒弃增量式逐一注册图像的做法，由相机 Transformer 基于图像与轨迹特征**一次性同时回归所有相机位姿**，并利用两视图对极几何（本质矩阵分解）提供可微的位姿初始化；（3）将 BA 本身实现为**可微捆绑调整层**（基于 Levenberg–Marquardt 的可微求解器），与相机和 3D 点三角化联合端到端优化。方法在 CO3D、IMC Phototourism、ETH3D 三个主流基准上取得 SOTA，并在 CVPR 2024 IMC Challenge 相机位姿估计赛道排名第一；开源 v2.0 版本支持滑窗处理 1000+ 帧序列、动态物体过滤、稠密深度导出，并可直接对接 Gaussian Splatting 训练。VGGSfM 是同组后续 VGGT（本文档 2026-04-27 收录）的直接前身——第一作者 Jianyuan Wang 先以本工作证明"可微几何组件 + 深度网络"可以完整替代手工 SfM 流水线，随后在 VGGT 中把整条管线进一步压缩为单个前馈 Transformer，构成了前馈视觉几何路线的关键演进链条。

**亮点**：

1. **首个全可微端到端深度 SfM 管线，用可学习组件替代整条手工流水线**：跟踪、相机回归、三角化、BA 全部可微，整条管线端到端训练——不同于此前"深度模块增强个别环节、整体管线仍不可微"的路线（如 VGGSfM 之前的主流做法），梯度可以跨越全部阶段传播，摆脱多阶段流水线的误差级联与脆弱性
2. **深度点跟踪取代"成对匹配 → 轨迹拼接"，从源头消除链式匹配误差**：直接输出像素级精确的多视图一致轨迹（基于 CoTracker 微调），无需在图像对之间链式拼接对应关系；同时相机位姿由 Transformer 一次性全局回归（配本质矩阵分解的可微初始化），不再依赖增量式注册的先后顺序
3. **三基准 SOTA + IMC Challenge 第一名，是前馈视觉几何路线承前启后的关键一环**：CO3D / IMC Phototourism / ETH3D 全部达到 SOTA，CVPR 2024 IMC Challenge 相机位姿赛道排名第一；作为 VGGT 的直接前身（同一第一作者），它验证了"几何求解可微化"的可行性，为后续单模型前馈推理（VGGT、π³ 等本文档已收录工作）铺平了道路

### 2026-11-16｜A Hierarchical 3D Gaussian Representation for Real-Time Rendering of Very Large Datasets（Hierarchical 3DGS：超大规模数据集实时渲染的层次化三维高斯表示）

**A Hierarchical 3D Gaussian Representation for Real-Time Rendering of Very Large Datasets**
**层次化三维高斯表示：超大规模数据集的实时渲染**

**方向**：3DGS 渲染加速与结构优化（大规模场景 / Level-of-Detail）　**来源**：ACM Transactions on Graphics 43(4)（SIGGRAPH 2024）　**机构**：Inria（FUNGRAPH）× 维也纳工业大学

- **作者**：Bernhard Kerbl*（原版 3DGS 第一作者）, Andreas Meuleman*（* 同等贡献）, Georgios Kopanas, Michael Wimmer, Alexandre Lanvin, George Drettakis
- **链接**：[arXiv:2406.12080](https://arxiv.org/abs/2406.12080) | 项目主页：[repo-sam.inria.fr/fungraph/hierarchical-3d-gaussians](https://repo-sam.inria.fr/fungraph/hierarchical-3d-gaussians/) | 代码：[github.com/graphdeco-inria/hierarchical-3d-gaussians](https://github.com/graphdeco-inria/hierarchical-3d-gaussians) | 录用核实：官方仓库 bibtex 标注 ACM Transactions on Graphics, vol. 43, no. 4, July 2024（SIGGRAPH 2024 期刊版）

![Hierarchical 3DGS teaser：数公里轨迹的大规模采集数据经层次化 LOD 表示实现实时渲染，显存预算内自适应选择细节层级](https://km.sankuai.com/api/file/cdn/2756902383/264744779983?contentType=0&isNewContent=false)

**核心内容**：3D Gaussian Splatting 的显存占用随场景规模线性增长，原版方法只能处理单卡可容纳的小型场景——面对数万张图像、轨迹绵延数公里的城市级采集数据，训练和实时渲染都会崩溃。本文由 3DGS 原作者团队（Inria FUNGRAPH，Kerbl 等）提出层次化 3D 高斯表示，给 3DGS 补上图形学经典的 Level-of-Detail（LOD）机制：（1）**分治训练**——用 COLMAP hierarchical mapper 把超大规模采集切分为若干独立 chunk，每个 chunk 单独训练 3DGS 并可多机并行，针对大规模采集覆盖稀疏的问题调整训练流程并引入单目深度正则（DPT / Depth Anything V2）稳定优化；（2）**层次构建与合并优化**——先训练一个全局粗粒度"脚手架"（scaffold）场景作为远景层级，再把各 chunk 的高斯自底向上合并为层次树，叶节点为 chunk 内原始高斯，中间节点存放合并产生的粗粒度高斯，并对中间节点做进一步优化提升视觉质量；（3）**LOD 实时渲染**——渲染时按视点距离与显存预算自动选择加载的层级，层级间平滑过渡避免跳变，细节粒度参数 tau 与 VRAM 预算联动：预算不足时自动调粗粒度而非崩溃。整套方案在轨迹达数公里、持续 1 小时、数万张图像的真实采集上实现了实时漫游，且采集只需普通低成本设备。配套开源了完整训练/渲染管线（含 COLMAP 层级建图、chunk 并行训练脚本、SIBR 层次查看器）与 SmallCity 大规模数据集，是 3DGS 走向城市级数字资产与实景漫游的关键工作。

**亮点**：

1. **原版 3DGS 原班人马把高斯泼溅推向城市级场景，首次实现数公里轨迹的实时漫游**：分治 chunk 训练突破单卡显存对场景规模的硬限制，层次合并 + 中间节点高斯优化让粗层级也有合格视觉质量——数万张图像、1 小时采集的数据从此可以像游戏场景一样实时漫游，且保持高视觉保真度
2. **为 3DGS 补全经典图形学的 LOD 机制：层级选择 + 平滑过渡 + 显存预算自适应**：渲染时按视点距离自动在"叶节点原始高斯 ↔ 中间节点合并高斯 ↔ 脚手架远景"之间切换，层级间平滑过渡消除 LOD 跳变；细节粒度 tau 与 VRAM 预算联动自动调节，同一模型可适配从高端 GPU 到低配设备的算力差异，这是 3DGS 相比传统网格管线长期缺失的一环
3. **TOG/SIGGRAPH 2024 正式录用 + 工程完整度极高的开源标杆**：完整开源从 COLMAP 层级建图、chunk 并行训练、层次合并到实时查看器的全流程，并附带大规模真实采集数据集；与 Octree-GS 等结构化 LOD 工作共同确立了 3DGS 大场景方向的技术基线，其"分治 + 层次 + LOD"框架已成为城市级 3DGS 数字资产管线的事实参照

### 2026-11-17｜RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots（RoboCasa：面向通用机器人的大规模日常任务仿真）

**RoboCasa: Large-Scale Simulation of Everyday Tasks for Generalist Robots**
**RoboCasa：面向通用机器人的大规模日常任务仿真**

**方向**：机器人（机器人学习仿真平台 / 通才机器人策略）　**来源**：Robotics: Science and Systems（RSS 2024）　**机构**：UT Austin × NVIDIA

- **作者**：Soroush Nasiriany, Abhiram Maddukuri, Lance Zhang, Adeet Parikh, Aaron Lo, Abhishek Joshi, Ajay Mandlekar, Yuke Zhu
- **链接**：[arXiv:2406.02523](https://arxiv.org/abs/2406.02523) | 项目主页：[robocasa.ai](https://robocasa.ai/) | 代码：[github.com/robocasa/robocasa](https://github.com/robocasa/robocasa) | 录用核实：官方项目页 bibtex 标注 Robotics: Science and Systems (RSS), 2024

![RoboCasa teaser：大规模厨房场景仿真框架，支持移动操作平台与人形机器人等多构型执行日常任务](https://km.sankuai.com/api/file/cdn/2756902383/265030964099?contentType=0&isNewContent=false)

**核心内容**：机器人学习的 Scaling Law 一直受限于真机数据稀缺——遥操作采集成本高昂，机器人数据集规模比 NLP / 视觉语料小了几个数量级。UT Austin 与 NVIDIA 的 RoboCasa 主张用高保真物理仿真来规模化机器人学习的环境、任务与数据，框架由四大支柱构成：（1）**多样资产**——120 个厨房场景、2500+ 物体（150+ 类别，来源含 Objaverse、LightWheel 与 Luma AI 文生 3D 模型），并用 MidJourney 文生图模型生成墙面/地面/台面/柜面共 400 种纹理做视觉域随机化；（2）**交互式家具与电器**——微波炉门、灶台旋钮等铰接对象支持真实状态变化，机器人可执行开合与扭转等交互；（3）**跨本体支持**——兼容单臂移动平台、人形机器人、带臂四足等多种构型；（4）**任务体系**——围绕 pick&place、开关门/抽屉、旋钮、按钮、插入、导航等 10 项基础技能设计原子任务，并用 GPT-4 指导生成长时程复合任务（备餐、冲咖啡、补货等），共 100 个系统化评测任务。数据方面提供高质量人类演示，并集成 MimicGen 式自动轨迹生成以极低人力成本放大演示规模。实验证明：用合成数据做大规模模仿学习呈现清晰的 scaling 趋势（Diffusion Policy 随合成数据量增长性能单调提升），且仿真训练的策略展现出真机迁移潜力。RoboCasa 已完整开源，成为通才机器人操作研究的主流评测平台之一；其后续版本 RoboCasa365（ICLR 2026）进一步扩展到 365 任务、2500 厨房场景与 2200+ 小时演示数据，持续作为通才机器人策略训练与评测的基座。

**亮点**：

1. **生成式 AI × 机器人仿真的代表之作：用 text-to-3D / text-to-image / LLM 系统性放大环境与任务多样性**——物体资产来自文生 3D 模型（Luma AI）、场景纹理来自文生图模型（MidJourney）、复合任务由 GPT-4 生成，把"造仿真环境"从手工建模变成生成式流水线，120 场景 + 2500 物体 + 100 任务的规模在同期操作仿真框架中领先
2. **人类演示 + MimicGen 式自动轨迹生成，验证仿真数据 Scaling Law**——少量人类演示经自动轨迹生成大幅放大后训练 Diffusion Policy，性能随合成数据量单调提升，并展示真机迁移潜力，为"机器人数据从哪来"这一瓶颈问题提供了可规模化的答案
3. **RSS 2024 正式发表 + 开源生态标杆**——完整开源框架、资产与数据，已成为通用机器人操作 / VLA 训练的主流 benchmark 之一；后续 RoboCasa365（ICLR 2026）扩展至 365 任务、2500 场景、2200+ 小时演示数据并上线公开 leaderboard，持续作为通才机器人策略评测的社区基座

### 2026-11-18｜Mean Flows for One-step Generative Modeling（MeanFlow：面向单步生成建模的平均流）

**Mean Flows for One-step Generative Modeling**
**MeanFlow：面向单步生成建模的平均流**

**方向**：Flow Matching 生成（单步生成 / 流匹配基础理论）　**来源**：NeurIPS 2025 Oral　**机构**：MIT × CMU（何恺明团队）

- **作者**：Zhengyang Geng, Mingyang Deng, Xingjian Bai, J. Zico Kolter, Kaiming He
- **链接**：[arXiv:2505.13447](https://arxiv.org/abs/2505.13447) | 代码：[github.com/Gsunshine/meanflow](https://github.com/Gsunshine/meanflow) | 录用核实：OpenReview 收录记录标注 NeurIPS 2025 oral

![MeanFlow teaser：MeanFlow 1-NFE 模型在 ImageNet 256×256 上的类条件生成样本](https://km.sankuai.com/api/file/cdn/2756902383/265248544006?contentType=0&isNewContent=false)

![MeanFlow 概念图：左侧为逐样本瞬时速度场（轨迹弯曲），右侧为全局一致的平均速度场（轨迹近似直线、可一步直达）](https://km.sankuai.com/api/file/cdn/2756902383/265247426741?contentType=0&isNewContent=false)

**核心内容**：流匹配（Flow Matching）已成为图像、视频与 3D 生成的主流建模范式，但它建模的是**瞬时速度**——生成必须沿 ODE 数值积分多步求解，速度与质量的矛盾长期存在。何恺明团队（MIT × CMU）的 MeanFlow 从根上换了一个视角：不用瞬时速度刻画流场，而是改用**平均速度**——时间区间 [r,t] 上位移与间隔之比，它本身就是把 z_r 一步带到 z_t 的映射。作者推导出一个简洁的 **MeanFlow 恒等式**：平均速度 u(z_t, r, t) 与瞬时速度 v 之间满足 u = v − (t−r)·du/dt（对 t 求导、r 视为常量，由微积分基本定理得到），这条恒等式把"可积分但难显式计算"的平均速度转化为"瞬时速度 + 一阶时间导数"的可监督目标，从而训练神经网络直接回归平均速度场。一旦 u 学好，采样就是**一次前向**：z_1 = u(z_0, 0, 1)，无需任何迭代积分。整个框架完全自包含——无需预训练教师、无需知识蒸馏、无需课程学习，从随机初始化端到端训练；作者还证明无分类器引导（CFG）可以自然融入平均速度场的定义，引导采样不增加任何额外 NFE。实验上，MeanFlow 在 ImageNet 256×256 类条件生成上以 1-NFE 取得 FID 3.43，较此前单步扩散/流模型最佳纪录（Shortcut-XL 的 10.60）相对提升近 70%，大幅缩小了一步模型与多步模型的差距。该工作确立了"平均速度场"这一新的生成建模基础原语，后续 Improved MeanFlow（iMF）进一步将 1-NFE FID 推进到 1.72。

**亮点**：

1. **范式级创新：用"平均速度"取代"瞬时速度"重新定义流匹配的训练目标**——一条简洁的 MeanFlow 恒等式（u = v − (t−r)·du/dt）把不可显式计算的平均速度变成可监督目标，让网络直接学习"一步走完流"的映射；这是继 DDPM、Consistency Model 之后对单步生成基础理论的一次重写，公式极简却带来系统性的性能跃迁
2. **完全自包含的单步 SOTA：1-NFE FID 3.43，较此前最佳提升近 70%**——无需预训练教师、蒸馏或课程学习，从零端到端训练即超越所有依赖预训练/蒸馏的单步方法；CFG 被内建进平均速度场定义，引导采样不付出额外前向开销，"少步/单步 + 高质量 + 可引导"三者兼得
3. **影响深远的基础原语 + 顶会 Oral 认可**——NeurIPS 2025 Oral 收录，代码开源；"平均速度场"已被后续工作快速继承（Improved MeanFlow 将 1-NFE FID 推至 1.72、被流匹配机器人策略与视频生成等多个方向借鉴），是近两年流匹配基础理论方向引用与讨论度最高的工作之一

### 2026-11-19｜OmniPart: Part-Aware 3D Generation with Semantic Decoupling and Structural Cohesion（OmniPart：语义解耦与结构内聚的部件感知三维生成）

**OmniPart: Part-Aware 3D Generation with Semantic Decoupling and Structural Cohesion**
**OmniPart：语义解耦与结构内聚的部件感知三维生成**

**方向**：三维生成（3D Generation / 部件级结构化生成）　**来源**：SIGGRAPH Asia 2025　**机构**：香港大学 × VAST × 哈尔滨工业大学 × 浙江大学

- **作者**：Yunhan Yang（杨运涵，港大博士生）, Yufan Zhou, Yuan-Chen Guo, Zi-Xin Zou, Yukun Huang, Ying-Tian Liu, Hao Xu, Ding Liang, Yan-Pei Cao, Xihui Liu（通讯：港大刘希慧教授 × VAST 首席科学家曹炎培博士）
- **链接**：[arXiv:2507.06165](https://arxiv.org/abs/2507.06165) | 项目页：[omnipart.github.io](https://omnipart.github.io/) | 代码：[HKU-MMLab/OmniPart](https://github.com/HKU-MMLab/OmniPart) | 录用核实：VAST 官宣 SIGGRAPH Asia 2025 六篇满贯录用，OmniPart 为其中备受瞩目之作

![OmniPart teaser：从单张 2D 图像与部件掩码出发，先规划部件包围盒结构，再同步生成全部高质量带纹理的独立部件，无缝融合为结构协调的完整对象](https://km.sankuai.com/api/file/cdn/2756902383/265452806988?contentType=0&isNewContent=false)

![OmniPart 两阶段模型设计概览：阶段一自回归结构规划（2D 图像 + 掩码 → 3D 部件包围盒序列），阶段二空间条件整流流在规划布局内并行合成全部部件的几何与纹理](https://km.sankuai.com/api/file/cdn/2756902383/265458992477?contentType=0&isNewContent=false)

**核心内容**：游戏制作、动画、3D 打印等下游应用真正需要的是"部件可分"的三维资产（汽车拆成车身与可滚动车轮、椅子拆成椅腿椅背），但现有 3D 生成模型几乎都输出一体化（monolithic）网格，内部结构完全不可见、不可编辑。OmniPart 把部件级生成解耦为两个协同阶段：**阶段一「可控结构规划」**——一个基于 Transformer 的自回归模型从单张 2D 图像出发，生成可变长度的 3D 部件包围盒（bounding box）序列，完成对物体高级空间布局的解构与规划；关键设计是用户可以用任意粒度的 2D 部件掩码（part masks）引导部件分解——掩码不要求与部件一一对应、无需任何语义标注，即可直观控制"拆到多细"。**阶段二「空间条件部件合成」**——将一个大规模预训练的整体 3D 生成器（整流流 rectified flow 模型）适配为空间条件版本：以规划好的包围盒布局为条件，在整体形状的稀疏体素内并行去噪所有部件的几何与纹理，一次前向同步生成全部部件；并配合体素丢弃（voxel discarding）机制清空部件边界之外的空间，确保部件间边界干净、互不粘连。最终每个部件在语义上独立可寻址、可单独编辑（局部重生成、材质分配、动画绑定），几何上又能无缝组装成结构稳定的完整对象，实现了"语义解耦（semantic decoupling）与结构内聚（structural cohesion）"的精妙平衡。

**亮点**：

1. **把部件级生成解耦为"先规划、后生成"两阶段，首次实现免标注的部件粒度控制**——自回归 Transformer 先产出可编辑的 3D 部件包围盒蓝图，再由生成器填充内容；用户仅需提供任意粒度的 2D 掩码即可决定部件分解方式，掩码无需与部件一一对应、不需要任何语义标注，相比端到端联合生成路线多出显式、可干预的结构层
2. **大模型复用式的高效适配：预训练整体生成器改造为空间条件整流流，全部部件并行同步合成**——不从头训练部件生成器，而是继承大规模整体 3D 生成先验并以包围盒布局做空间引导；voxel discarding 机制清空部件边界外体素，保证并行合成下部件边界依然干净，避免逐部件串行生成的误差累积与多倍前向开销
3. **与 PartCrafter 形成部件级生成两条技术路线的对照，工业落地信号明确**——本文档 9 月收录的 PartCrafter（NeurIPS 2025）走端到端联合生成多部件路线，OmniPart 则引入显式结构规划层（自回归包围盒蓝图），用户可在生成前干预部件分解粒度与布局，工程可控性更强；VAST（Tripo 底层团队）六篇论文满贯入选 SIGGRAPH Asia 2025，部件级 3D 生成正快速走向游戏与动画资产管线的生产实践

### 2026-11-20｜MapAnything: Universal Feed-Forward Metric 3D Reconstruction（MapAnything：通用前馈度量三维重建）

**MapAnything: Universal Feed-Forward Metric 3D Reconstruction**
**MapAnything：通用前馈度量三维重建**

**方向**：视觉几何基础模型（Visual Geometry Foundation Models / 前馈度量重建）　**来源**：3DV 2026（IEEE International Conference on 3D Vision）　**机构**：Meta Reality Labs × 卡内基梅隆大学（CMU）

- **作者**：Nikhil Keetha（CMU，一作）, Norman Müller, Johannes L. Schönberger, Lorenzo Porzi, Yuchen Zhang, Tobias Fischer, Arno Knapitsch, Duncan Zauss, Ethan Weber, Nelson Antunes, Jonathon Luiten, Manuel Lopez-Antequera, Samuel Rota Bulò, Christian Richardt, Deva Ramanan, Sebastian Scherer, Peter Kontschieder
- **链接**：[arXiv:2509.13414](https://arxiv.org/abs/2509.13414) | 项目页：[map-anything.github.io](https://map-anything.github.io/) | 代码：[facebookresearch/map-anything](https://github.com/facebookresearch/map-anything) | 录用核实：arXiv 页 comment 与项目页 BibTeX 均标注 3DV 2026

![MapAnything teaser：统一前馈 Transformer 接收一张或多张图像与任意可选几何输入（相机位姿、内参、深度图），一次前向直接回归带相机信息的度量尺度三维重建，支持超过 12 种三维重建任务](https://km.sankuai.com/api/file/cdn/2756902383/265669872016?contentType=0&isNewContent=false)

![MapAnything 架构总览：图像与因子化几何输入（射线图、深度）编码进统一隐空间，patch 特征与广播全局特征经帧/全局交替注意力 Transformer 处理，多任务预测头输出射线图、深度、相机位姿与度量尺度因子](https://km.sankuai.com/api/file/cdn/2756902383/265668828466?contentType=0&isNewContent=false)

**核心内容**：三维视觉长期由"一任务一模型"的专家前馈模型主导——为无约束 SfM 设计的模型无法直接用于需要内参的 MVS，单目深度模型做不了相机定位，异构数据集（有的只有深度真值、有的只有位姿真值）也难以被单一模型统一消化。Meta Reality Labs × CMU 的 MapAnything 以"通用三维重建骨干网络"为目标：一个统一 Transformer 前馈模型，接收 1 到数百张图像，并可选接受相机内参（射线方向）、相机位姿、深度乃至部分重建结果等任意几何输入子集，一次前向直接回归**度量尺度（metric）**的三维场景几何与相机参数。核心设计是**因子化场景表示**——把多视图场景几何分解为深度图 + 局部光线图 + 相机位姿 + 一个全局尺度因子：前三者描述各视图的局部几何与相对对齐，最后的尺度因子把局部重建统一升级为全局一致的度量坐标系，将"局部几何回归"与"全局对齐"解耦。训练侧统一了多数据集的监督接口，并配合输入模态随机丢弃（modality dropout）增强，单一模型即可覆盖未标定 SfM、标定 MVS、单目深度估计、相机标定/定位、深度补全等 12+ 三维视觉任务（理论支持 2^6=64 种输入组合）。实验上，MapAnything 在 2~100 视图的稠密多视图重建上取得 SOTA；消融显示通用联合训练不仅不牺牲精度，还比分别训练专家模型更高效；与 VGGT、π³、DA3 等最新前馈模型对比，速度与显存曲线俱佳且训练数据量更少。模型权重（含 Apache 开源版）、代码与多数据集训练配置全部开放。

**亮点**：

1. **因子化场景表示：把"局部几何回归"与"全局对齐"解耦，度量尺度一个因子搞定**——深度图 + 局部光线图 + 相机位姿 + 全局尺度因子的表示让各视图预测保持局部独立，再由单一 scale factor 升级为全局一致的度量坐标系；消融证实该设计优于直接回归全局点图的方案，兼顾精度、显存与百视图扩展性
2. **输入端任意组合 + modality dropout，单模型通吃 12+ 任务**——内参、位姿、深度、部分重建均可选输入也可完全缺席，模态丢弃训练让一个模型学会在"什么都有"与"只有图像"之间任意切换（64 种输入组合），覆盖未标定 SfM、标定 MVS、单目深度、相机定位、深度补全等任务，以一顶多替代整队专家模型
3. **"3D 领域通用骨干网络"的实证与开源**——与为单一任务特训的专家模型逐一对比，通用模型性能持平或更优且联合训练效率更高；2~100 视图稠密重建 SOTA，对比 VGGT/π³/DA3 等最新前馈模型在速度与显存上占优且训练数据更少；权重、代码、训练配置全部开源（含 Apache 许可版），为三维重建的"ViT 时刻"铺路

### 2026-11-23｜Mobile ALOHA: Learning Bimanual Mobile Manipulation using Low-Cost Whole-Body Teleoperation（Mobile ALOHA：基于低成本全身遥操作的双臂移动操控学习）

**Mobile ALOHA: Learning Bimanual Mobile Manipulation using Low-Cost Whole-Body Teleoperation**
**Mobile ALOHA：基于低成本全身遥操作的双臂移动操控学习**

**方向**：机器人（Robotics / 移动操作与具身智能）　**来源**：CoRL 2024（PMLR 270）　**机构**：斯坦福大学

- **作者**：Zipeng Fu（一作）, Tony Z. Zhao（共同项目负责人）, Chelsea Finn（导师）
- **链接**：[arXiv:2401.02117](https://arxiv.org/abs/2401.02117) | 项目页：[mobile-aloha.github.io](https://mobile-aloha.github.io/) | 代码：[MarkFzp/mobile-aloha](https://github.com/MarkFzp/mobile-aloha) | 录用核实：CoRL 2024 正式论文集收录（PMLR 270:4066-4083）

![Mobile ALOHA teaser：在 ALOHA 双臂遥操作平台基础上加装 Tracer 移动底盘，操作员背负主端双臂支架随机器人行走，通过"车随人走"的位姿映射同时控制底盘与双臂，低成本实现全身遥操作数据采集](https://km.sankuai.com/api/file/cdn/2756902383/265963788172?contentType=0&isNewContent=false)

![Mobile ALOHA 任务展示：炒虾装盘、打开双门墙柜收纳重锅、呼叫并乘坐电梯、水槽冲洗用过的锅等长视距双臂移动操作真机任务，每任务仅 50 条演示](https://km.sankuai.com/api/file/cdn/2756902383/265967154492?contentType=0&isNewContent=false)

**核心内容**：模仿学习（行为克隆）已在桌面级操作上取得令人瞩目的成果，但真正有用的日常任务往往要求机器人同时具备移动性、双臂灵巧性与全身协调——把重锅放进吊柜、呼叫并乘坐电梯，这类"移动操作（mobile manipulation）"任务长期缺乏低成本的数据采集与学习方案：传统移动操作平台（如 PR2、TIAGo）造价超 20 万美元，VR/动捕/外骨骼等遥操作方案或昂贵、或难以同步控制底盘与双臂。斯坦福 Zipeng Fu、Tony Z. Zhao 与 Chelsea Finn 提出的 Mobile ALOHA 从硬件与学习两侧同时入手。硬件侧，在 ALOHA 双臂主从遥操作平台（约 2 万美元级）上加装 Tracer 移动底盘：操作员将装有主端双臂的支架背负在身上、跟随机器人行走，主从臂映射控制双臂灵巧操作，同时主臂支架相对底盘的位姿被映射为底盘的速度与转向（类似驾车转向），形成一套直觉的"车随人走"全身遥操作接口，单人即可同步采集底盘+双臂的全身演示数据，整套系统成本约 3.2 万美元。学习侧，使用 ACT（Action Chunking with Transformers）行为克隆，并发现与已有的静态 ALOHA 桌面数据 co-training（联合训练）是移动任务成功的关键：每任务仅 50 条演示，co-training 可将成功率最多提升约 90%，使机器人能自主完成炒虾并装盘、打开双门墙柜收纳重锅、呼叫并乘坐电梯、在水槽下冲洗用过的锅等长视距双臂移动任务。硬件图纸、代码与全部演示数据开源，Mobile ALOHA 成为移动操作与具身智能研究引用最广的低成本平台之一。

**亮点**：

1. **低成本全身遥操作：移动操作数据采集的"平权"时刻**——ALOHA 双臂 + Tracer 底盘 + "车随人走"位姿映射接口，约 3.2 万美元即可复制的整套系统替代 20 万美元级传统平台，操作员步行跟随即可同步采集底盘与双臂的全身演示数据，把全身遥操作从昂贵专用设备变成"攒得起的"开源硬件
2. **Co-training 是移动任务成功的关键**——每任务仅 50 条演示，静态桌面 ALOHA 数据与移动数据联合训练将成功率最多提升约 90%，仅用移动演示训练则成功率显著更低；揭示了小数据模仿学习中"跨场景数据协同"的价值，也为后续 VLA 时代的 co-training 数据配方提供了早期实证
3. **系统与数据全面开源，成为具身智能领域的事实标准平台之一**——硬件 BOM、软件栈与全部演示数据开源，炒虾、乘电梯等任务视频全网爆红，直接带动 ALOHA 系列硬件生态与大量后续移动操作/VLA 研究，是低成本机器人学习平台的标志性工作

### 2026-11-24｜OmniRe: Omni Urban Scene Reconstruction（OmniRe：全要素动态城市场景重建）

**OmniRe: Omni Urban Scene Reconstruction**
**OmniRe：全要素动态城市场景重建**

**方向**：3D Gaussian Splatting（动态城市场景重建 / 自动驾驶仿真）　**来源**：ICLR 2025 Spotlight　**机构**：上海交通大学、南加州大学、NVIDIA Research、多伦多大学、斯坦福大学、Technion

- **作者**：Ziyu Chen（一作）, Jiawei Yang, Jiahui Huang, Riccardo de Lutio, Janick Martinez Esturo, Boris Ivanovic, Or Litany, Zan Gojcic, Sanja Fidler, Marco Pavone, Li Song, Yue Wang
- **链接**：[arXiv:2408.16760](https://arxiv.org/abs/2408.16760) | 项目页：[ziyc.github.io/omnire](https://ziyc.github.io/omnire/) | 代码：[ziyc/drivestudio（DriveStudio）](https://github.com/ziyc/drivestudio) | 录用核实：OpenReview venue 标注 ICLR 2025 Spotlight

![OmniRe teaser：从车载日志重建包含车辆、行人、骑行者等全部动态参与者的高保真城市场景数字孪生，支持行人行为仿真与人车交互等下游模拟](https://km.sankuai.com/api/file/cdn/2756902383/266210921523?contentType=0&isNewContent=false)

**核心内容**：随着自动驾驶向端到端范式演进，从车载日志高效重建无域差、可交互的高保真仿真环境成为核心需求。已有的 NeRF / 3DGS 动态场景重建方法几乎都只关注车辆，长期忽视行人、骑行者等非车辆动态参与者，无法支撑行人行为仿真、人车交互等完整下游闭环。上海交大与 NVIDIA 等提出的 OmniRe 是一个面向驾驶场景的全要素 3DGS 重建框架：它基于高斯表示构建动态神经场景图（dynamic scene graph），为不同类型的动态 actor 在各自的局部规范空间（local canonical space）中分配合适的高斯表征——刚性物体（车辆）用刚体变换逐帧优化位姿，行人用 SMPL 关节模型驱动的高斯实现关节级控制，骑行者等半刚体与一般非刚性物体也有对应的规范建模，并针对行人提出了新的姿态估计流程，再与静态背景、天空节点共同组成完整的场景图。重建完成后的场景可编辑、可复用，支持约 60 Hz 实时仿真，能完整重演并改写"行人穿行、车辆避让"等有人参与的交互场景。在 Waymo 数据集上 OmniRe 定量、定性均大幅超越此前 SOTA（社区报告 PSNR 领先 Street Gaussians 约 4 dB），并额外在 nuScenes、Argoverse 2、KITTI、PandaSet、Zod 等 5 个主流驾驶数据集上验证了泛化性。配套代码框架 DriveStudio 开源，成为自动驾驶场景重建领域使用最广的基线库之一。

**亮点**：

1. **动态神经场景图 + 多局部规范空间：首个全要素动态城市场景 3DGS 框架**——按 actor 类型分配最优高斯表征（车辆=刚体变换、行人=SMPL 关节高斯、骑行者/非刚体=专用规范空间），首次把车辆之外的行人、骑行者等完整纳入重建管线，填补驾驶重建"只见车、不见人"的关键空白
2. **Waymo 上大幅刷新 SOTA，并跨 6 个驾驶数据集验证泛化**——定量、定性全面领先此前方法（PSNR 领先 Street Gaussians 约 4 dB），且在 nuScenes、Argoverse 2、KITTI、PandaSet、Zod 等 5 个额外数据集上保持稳定优势，证明了"按 actor 分类建模"范式的通用性
3. **重建即仿真：60 Hz 实时数字孪生 + DriveStudio 开源生态**——重建后的场景图支持编辑与关节级控制，可直接开展行人行为仿真、人车交互等下游任务；代码框架 DriveStudio 开源，已成为自动驾驶动态重建与仿真研究的事实基线平台

### 2026-11-27｜DepthSplat: Connecting Gaussian Splatting and Depth（DepthSplat：连接高斯泼溅与深度估计）

**DepthSplat: Connecting Gaussian Splatting and Depth**
**DepthSplat：连接高斯泼溅与深度估计**

**方向**：多视图立体重建（多视图深度估计 × 前馈 3DGS）　**来源**：CVPR 2025　**机构**：ETH Zürich、图宾根大学（Tübingen AI Center）、Microsoft

- **作者**：Haofei Xu（一作）, Songyou Peng, Fangjinhua Wang, Hermann Blum, Daniel Barath, Andreas Geiger, Marc Pollefeys
- **链接**：[arXiv:2410.13862](https://arxiv.org/abs/2410.13862) | 项目页：[haofeixu.github.io/depthsplat](https://haofeixu.github.io/depthsplat/) | 代码：[cvg/depthsplat](https://github.com/cvg/depthsplat) | 录用核实：arXiv comment 标注 CVPR 2025

![DepthSplat teaser：左图显示更好的深度估计带来更高保真的高斯泼溅重建，右图显示以高斯泼溅为无监督预训练目标可显著降低深度预测误差](https://km.sankuai.com/api/file/cdn/2756902383/266876795355?contentType=0&isNewContent=false)

**核心内容**：高斯泼溅（3DGS）与深度估计通常被当作两个独立课题研究：基于特征匹配的多视图深度方法（如 MVSplat 用代价体积定位高斯中心）在遮挡、弱纹理和反射表面等光度一致性失效区域容易失败，而单目深度模型虽然在真实数据上鲁棒，却存在跨视图尺度不一致、难以直接用于三维重建的问题。ETH Zürich 的 DepthSplat（MVSplat 同作者团队的后续工作）系统地研究了两个任务的相互作用：一方面，将预训练单目深度模型（Depth Anything）的特征与多视图特征匹配分支的代价体积在早期直接拼接，用 2D U-Net 联合回归多视图一致深度，既保留多视图几何一致性，又借助单目先验在难以匹配的区域给出鲁棒预测；预测的多视图深度反投影为高斯中心，附加轻量网络预测其余高斯参数，实现高质量前馈 3DGS 新视角合成。另一方面，由于整个泼溅模块完全可微、仅需光度监督，3DGS 反过来可以作为大规模多视图位姿数据集上深度模型的无监督预训练目标——无需真值深度即可预训练，再微调到具体深度任务上取得超越从头训练的效果。DepthSplat 在 ScanNet、RealEstate10K、DL3DV 的深度估计与新视角合成上均达到 SOTA，支持 12 视图 512×960 输入 0.6 秒完成前馈重建，且仅需 4 卡 GPU 训练 2 天（对比 GS-LRM 64 卡 A100）。

**亮点**：

1. **单目先验与代价体积早期融合，攻克匹配式多视图深度的失效区域**——不同于 TranSplat 等先用粗深度再精化的级联设计（存在误差传播），DepthSplat 把预训练单目深度模型（Depth Anything）特征与多视图匹配代价体积直接拼接后统一回归，以极简架构同时保住多视图一致性与遮挡/弱纹理/反射区域的鲁棒性，在 ScanNet、RE10K、DL3DV 的深度与 NVS 双任务上全面 SOTA
2. **3DGS 反哺深度：首次将可微高斯泼溅作为多视图深度模型的无监督预训练目标**——渲染损失仅需光度监督，使模型可在大规模有位姿多视图数据上免真值深度预训练，再微调即超越从头训练，为深度基础模型提供了不依赖 GT 几何的大规模训练新范式
3. **训练效率与实用性双高，成为可泛化 3DGS 与多视图深度的新基线**——12 视图 512×960 前馈重建仅 0.6 秒，训练仅需 4 卡 GPU × 2 天（GS-LRM 需 64 卡 A100 × 2 天）；代码开源（cvg/depthsplat），已被后续前馈 3DGS 工作广泛作为对比基线

### 2026-11-30｜Era3D: High-Resolution Multiview Diffusion using Efficient Row-wise Attention（Era3D：基于高效行注意力的高分辨率多视图扩散）

**Era3D: High-Resolution Multiview Diffusion using Efficient Row-wise Attention**
**Era3D：基于高效行注意力的高分辨率多视图扩散**

**方向**：三维生成（单图到多视图扩散 → 三维重建）　**来源**：NeurIPS 2024　**机构**：香港科技大学（HKUST）、南京大学、德克萨斯农工大学、北京大学、新加坡国立大学

- **作者**：Peng Li（一作）, Yuan Liu, Xiaoxiao Long, Feihu Zhang, Cheng Lin, Mengfei Li, Xingqun Qi, Shanghang Zhang, Wenhan Luo, Ping Tan, Wenping Wang, Qifeng Liu, Yike Guo
- **链接**：[arXiv:2405.11616](https://arxiv.org/abs/2405.11616) | 项目页：[penghtyx.github.io/Era3D](https://penghtyx.github.io/Era3D/) | 代码：[pengHTYX/Era3D](https://github.com/pengHTYX/Era3D) | 录用核实：官方 GitHub 仓库标注 NeurIPS 2024

![Era3D teaser：单视图输入经相机参数预测模块估计焦距与仰角后，由行注意力多视图扩散生成 512×512 高分辨率多视图图像，进而重建高质量三维网格](https://km.sankuai.com/api/file/cdn/2756902383/267210098188?contentType=0&isNewContent=false)

**核心内容**：单图到三维生成的主流范式是"先由多视图扩散模型从单张输入生成一组固定相机的多视图图像，再做多视图重建"，但已有方法存在两大痛点：其一，它们假设输入必须符合预定义的相机类型（如固定焦距的透视相机），一旦用户的输入图来自不同焦距或俯仰角，生成的多视图之间就会产生系统性几何畸变，重建出扭曲的 3D 形状；其二，全图 / 稠密多视图注意力随分辨率与视图数增长计算复杂度爆炸，导致训练成本高昂且生成分辨率普遍只有 256×256。Era3D（香港科技大学 Peng Li 等）针对性地给出两个关键设计：一是首次提出**基于扩散的相机参数预测模块**——训练一个扩散模型对输入图像的焦距与仰角进行估计，作为条件传入多视图扩散，使模型不再强制假设输入相机，从根源上消除形状畸变；二是提出**行注意力（row-wise attention）**层——仅在多视图图像对应的同一极线行之间做跨视图注意力，用极线先验替代稠密全图注意力，把跨视图信息交互的复杂度大幅压低（约 12 倍），从而把多视图扩散生成推到 **512×512 高分辨率**。生成的多视图图像经后续重建（如 NeuS/网格提取）即可得到高质量、细节丰富的 3D 网格，在多样化单视图输入上显著优于 Zero123++、MVDream 等基线多视图扩散方法。Era3D 权重与代码全面开源，成为单图到 3D 管线中广泛使用的高分辨率多视图生成组件。

**亮点**：

1. **首次用扩散模型预测输入相机参数，根治多视图生成中的形状畸变**——此前方法强制输入符合固定焦距/固定仰角的预定义相机，输入不匹配即产生系统性畸变；Era3D 训练扩散式焦距与仰角估计模块，把"相机先验失配"从数据约束问题转化为可学习的估计问题，使任意单图输入都能得到几何一致的多视图结果
2. **行注意力以极线先验替代稠密多视图注意力，复杂度降低 12 倍、分辨率翻倍**——多视图图像中同高度行的像素恰好处在对应极线上，只在行间做跨视图注意力即可完成跨视图信息融合；这一极简设计让 512×512 六视图联合生成成为可能，是"利用几何先验压缩注意力计算"在生成模型中的代表性应用
3. **高分辨率多视图生成成为单图到 3D 的开源新基线组件**——512×512 多视图图像直接提升下游 NeuS/网格重建的细节上限，显著优于 Zero123++、MVDream 等基线；权重与代码全开源，Wonder3D 之后的 CraftsMan、Unique3D、InstantMesh 等图像到三维工作大量采用其多视图生成结果与训练配方，是 2024 年单图到 3D 管线中被引用与复用最多的多视图扩散工作之一

### 2026-12-01｜GaussianPro: 3D Gaussian Splatting with Progressive Propagation（GaussianPro：基于渐进传播的三维高斯泼溅）

**GaussianPro: 3D Gaussian Splatting with Progressive Propagation**
**GaussianPro：基于渐进传播的三维高斯泼溅**

**方向**：3D Gaussian Splatting（高斯致密化 × 大规模/弱纹理场景）　**来源**：ICML 2024　**机构**：中国科学技术大学、香港大学、南京大学、阿德莱德大学、上海科技大学、德克萨斯农工大学

- **作者**：Kai Cheng（一作）, Xiaoxiao Long, Kaizhi Yang, Yao Yao, Wei Yin, Yuexin Ma, Wenping Wang, Xuejin Chen
- **链接**：[arXiv:2402.14650](https://arxiv.org/abs/2402.14650) | 项目页：[kcheng1021.github.io/gaussianpro.github.io](https://kcheng1021.github.io/gaussianpro.github.io/) | 代码：[kcheng1021/GaussianPro](https://github.com/kcheng1021/GaussianPro) | 录用核实：官方 GitHub 仓库标注 ICML2024

![GaussianPro teaser：上排为原始 3DGS 的致密化结果——split/clone 策略在弱纹理表面（道路、墙面）产生大量位置与朝向错误的高斯，重建失败；下排为 GaussianPro 的渐进传播策略，借助已重建几何先验与 patch 匹配生成位置、朝向准确的新高斯](https://km.sankuai.com/api/file/cdn/2756902383/267452237585?contentType=0&isNewContent=false)

**核心内容**：3DGS 的渲染质量与训练稳定性高度依赖 SfM 产生的初始点云，但 SfM 基于特征点匹配，在大规模场景不可避免的弱纹理表面（道路、墙面、天空过渡带）上无法产生足够点云，导致 3DGS 在这些区域初始化差、优化困难、渲染质量低；而 3DGS 原生的致密化策略——按位置梯度对既有高斯做简单 split（分裂）与 clone（克隆）——既无法感知"哪些区域尚未重建充分"，生成的新高斯也不具有合理的位置与朝向，错误会在后续优化中不断累积。中科大 Kai Cheng 等提出的 GaussianPro 受经典 MVS 方法（ACMM/PatchMatch 系）启发，将"渐进传播"思想引入可微高斯渲染框架：把图像划分为 patch 并评估每个 patch 的重建充分性，在成熟 patch 与未充分重建 patch 之间，通过单应性变换（homography warping）将已重建几何先验传播到新 patch，再经 patch 匹配式深度搜索精确定位新高斯的位置与朝向，最后用新视角的可微渲染进行验证筛选。这样，致密化从"盲目分裂克隆"升级为"由已重建几何引导的、有明确几何意义的扩散生长"，弱纹理区域不再依赖 SfM 初始化质量。实验上，GaussianPro 在 Mip-NeRF 360 等小规模场景与 Waymo 大规模驾驶场景上均显著超越原始 3DGS，其中 Waymo 上 PSNR 提升 1.15dB。代码开源，成为 3DGS 致密化与大规模场景重建方向被广泛对比的基线工作。

**亮点**：

1. **致密化范式升级：从"盲目 split/clone"到"几何先验引导的渐进传播"**——指出了 3DGS 原生致密化的根本缺陷（不感知欠重建区域、新高斯无合理位姿、错误累积），并把经典 MVS 的 patch 传播 + 单应先验引入可微高斯渲染框架，使新高斯"出生即带有"准确的位置与朝向，是"用传统几何方法修补神经渲染短板"的代表性设计
2. **正面攻克大规模弱纹理场景的 SfM 初始化依赖**——弱纹理表面是 SfM 失效区，也是大规模场景（自动驾驶等）的常态；GaussianPro 借成熟 patch 的几何先验向欠重建区域传播，摆脱对 SfM 点云密度的依赖，在 Waymo 数据集上 PSNR 超出原始 3DGS 1.15dB，小规模场景同样稳定提升，展现对初始化质量的强鲁棒性
3. **开源且成为致密化研究的重要基线**——官方代码（kcheng1021/GaussianPro）开源并提供 docker 环境与 CUDA 加速；其"几何引导致密化"的问题定义被后续大量 3DGS 改进工作（各类 densification / 大规模 3DGS）继承与对比，是 ICML 2024 中 3DGS 方向引用度最高的工作之一

### 2026-12-02｜ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation（ReKep：面向机器人操作的关系关键点时空推理约束）

**ReKep: Spatio-Temporal Reasoning of Relational Keypoint Constraints for Robotic Manipulation**
**ReKep：面向机器人操作的关系关键点时空推理约束**

**方向**：机器人（机器人操作 × VLM 空间推理）　**来源**：CoRL 2024（另获 CoRL 2024 LEAP 研讨会最佳论文奖）　**机构**：斯坦福大学、哥伦比亚大学

- **作者**：Wenlong Huang（一作）, Chen Wang, Yunzhu Li, Ruohan Zhang, Li Fei-Fei
- **链接**：[arXiv:2409.01652](https://arxiv.org/abs/2409.01652) | 项目页：[rekep-robot.github.io](https://rekep-robot.github.io/) | 代码：[huangwl18/ReKep](https://github.com/huangwl18/ReKep) | 录用核实：CoRL 2024 主会收录，并获 CoRL 2024 LEAP 研讨会最佳论文奖

![ReKep teaser：以倒茶任务为例展示 ReKep 框架——从 RGB-D 观测与语言指令出发，DINOv2/SAM 自动提取场景关键点，GPT-4o 生成关系关键点约束（子目标约束 + 路径约束），分层优化器实时求解 SE(3) 末端位姿序列，机器人无需任务专属数据即可完成抓取、对齐、倾倒多阶段操作](https://km.sankuai.com/api/file/cdn/2756902383/267685357309?contentType=0&isNewContent=false)

**核心内容**：如何为机器人操作任务表示"约束"，使其同时满足广泛适用、免人工标注、可被现成求解器实时优化，是该领域长期悬而未决的问题——刚性变换表示无法刻画几何细节且依赖物体模型，数据驱动策略又受制于训练数据的收集成本。斯坦福李飞飞团队的 ReKep 给出了一种极简而通用的答案：把约束写成 Python 函数，将一组具有任务语义的环境 3D 关键点映射为一个数值代价。一个操作任务被分解为多阶段，每个阶段配两类约束——子目标约束（该阶段结束时应满足的关键点关系，如"壶嘴位于杯口正上方"）与路径约束（过渡过程中须持续满足的关系，如"运输中保持茶壶直立"）；对约束序列做分层优化（先求解离散子目标序列，再在线求解以 SE(3) 末端位姿为变量的轨迹优化），即可在实时感知-动作闭环中生成机器人动作。更关键的是约束本身无需人工编写：DINOv2 + SAM 从 RGB-D 观测自动生成关键点候选，GPT-4o 根据自由语言指令与关键点标注图直接生成约束函数代码。系统在轮式单臂（Hello Robot Stretch）与固定双臂（ALOHA）两个真机平台上完成了倒茶、双臂叠衣、打包鞋子、开放环境放置书籍等多阶段、野外、双臂与反应式任务，全程不依赖任务专属训练数据或环境模型。

**亮点**：

1. **任务表示范式创新：操作任务 = 可优化的关系关键点约束序列**——用"3D 关键点上的 Python 函数"这一极简中间表示统一了任务语义与数学可优化性：既比刚性变换/位姿约束更能刻画细节关系并支持可变形物体，又比端到端模仿学习少一个数量级的数据需求，一个表示同时覆盖子目标与路径两类约束
2. **基础模型驱动的全自动约束生成**——DINOv2（自监督特征）+ SAM（分割）+ 聚类自动产出语义关键点候选，GPT-4o 从自由语言指令与标注图像直接生成约束代码，实现"说一句话即可布置新任务"的零标注接口，是 VLM 从"感知前端"走向"任务规约生成器"的代表性用法
3. **实时闭环带来原生反应式行为 + 双真机平台全面验证**——分层优化以约 10Hz 频率在线重解约束优化，环境被扰动（如人拿走目标杯子）后自动重新对准，无需额外设计即可获得反应式操作；轮式单臂与固定双臂平台在真实厨房/办公室场景完成多阶段、双臂、野外任务，全部零任务数据、零环境模型，获 CoRL 2024 LEAP 研讨会最佳论文奖

### 2026-12-03｜SANA: Efficient High-Resolution Image Synthesis with Linear Diffusion Transformers（SANA：基于线性扩散 Transformer 的高效高分辨率图像合成）

**SANA: Efficient High-Resolution Image Synthesis with Linear Diffusion Transformers**
**SANA：基于线性扩散 Transformer 的高效高分辨率图像合成**

**方向**：Flow Matching 生成（文本到图像 × 高效架构）　**来源**：ICLR 2025 Oral　**机构**：NVIDIA、MIT（韩松团队）、清华大学

- **作者**：Enze Xie（一作）, Junsong Chen, Junyu Chen, Han Cai, Haotian Tang, Yujun Lin, Zhekai Zhang, Muyang Li, Ligeng Zhu, Yao Lu, Song Han（通讯）
- **链接**：[arXiv:2410.10629](https://arxiv.org/abs/2410.10629) | 项目页：[nvlabs.github.io/Sana](https://nvlabs.github.io/Sana/) | 代码：[NVlabs/Sana](https://github.com/NVlabs/Sana) | 录用核实：GitHub 官方 README 标注「Sana is accepted as Oral by ICLR-2025」，OpenReview forum N8Oj1XhtYZ

![SANA teaser：展示 SANA 框架——深度压缩自编码器将图像压缩 32 倍，线性注意力 DiT 以线性复杂度处理高分辨率潜空间 token，decoder-only 小型 LLM 作为文本编码器，Flow-DPM-Solver 加速流匹配采样，支持 4096×4096 分辨率图像生成并可在笔记本 GPU 上部署](https://km.sankuai.com/api/file/cdn/2756902383/267906734122?contentType=0&isNewContent=false)

**核心内容**：以流匹配（Flow Matching）为训练目标的高分辨率文生图模型，随分辨率提升面临两大瓶颈——潜空间 token 数量爆炸、注意力计算二次方复杂度。NVIDIA 联合 MIT 韩松团队与清华的 SANA 用四项设计系统性地解决这两个问题：(1) 深度压缩自编码器 DC-AE，将图像压缩率从传统 AE 的 8× 提升到 32×，从源头砍掉潜空间 token 数量；(2) 线性注意力 DiT（Linear DiT），把 DiT 中所有 vanilla attention 替换为线性注意力，使计算量随分辨率线性增长而不损失质量；(3) 用现代 decoder-only 小型 LLM 取代 T5 作为文本编码器，并通过 in-context learning 设计复杂人类指令，显著增强图文对齐；(4) 提出 Flow-DPM-Solver 在流匹配框架下减少采样步数，配合高效 caption 标注与选择加速训练收敛。最终 SANA-0.6B 与 Flux-12B 这类巨型扩散模型生成质量相当，但参数小 20 倍、实测吞吐量快 100+ 倍，可部署在 16GB 笔记本 GPU 上，1 秒内生成 1024×1024 图像，并支持高达 4096×4096 分辨率生成。

**亮点**：

1. **32× 深度压缩自编码器 DC-AE 从架构层面根治高分辨率 token 爆炸**——将压缩率从业界通行的 8× 提升到 32×，潜空间 token 数量减少 16 倍，使 4K 级分辨率生成在计算上变得可行，该组件已独立成为被广泛复用的高效 tokenizer
2. **线性注意力 DiT + decoder-only LLM 文本编码器的高效组合**——线性注意力使高分辨率下注意力计算量随分辨率线性增长；小型 decoder-only LLM 以 in-context learning 复杂指令理解取代 T5，图文对齐更强、推理更轻，为流匹配生成模型的高效骨干设计提供了完整范式
3. **0.6B 参数对标 Flux-12B + 笔记本 GPU 级部署**——以小 20 倍的参数量、100+ 倍的吞吐量做到与巨型模型相当的质量，配合 Flow-DPM-Solver 降低采样步数，16GB 笔记本 GPU 上 1 秒生成 1K 图像，把高质量文生图的部署门槛从 A100 级拉到消费级，获 ICLR 2025 Oral

### 2026-12-04｜BridgeMVS: Bridging Multi-View Stereo and Monodepth via Bidirectional Dynamic Fusion（BridgeMVS：通过双向动态融合桥接多视图立体与单目深度估计）

**BridgeMVS: Bridging Multi-View Stereo and Monodepth via Bidirectional Dynamic Fusion**
**BridgeMVS：通过双向动态融合桥接多视图立体与单目深度估计**

**方向**：多视图立体重建（MVS × 单目深度先验双向融合）　**来源**：NeurIPS 2026　**机构**：北京科技大学（USTB）

- **作者**：Jianfei Jiang（一作）, Haochen Yu, Qiankun Liu, Rui Yang, Hongyuan Liu, Xianglong Meng, Jiansheng Chen, Huimin Ma（通讯）
- **链接**：[arXiv:2611.30787](https://arxiv.org/abs/2611.30787) | 代码：[JianfeiJ/BridgeMVS](https://github.com/JianfeiJ/BridgeMVS) | OpenReview：[Z1iGG61Tr4](https://openreview.net/pdf?id=Z1iGG61Tr4) | 录用核实：GitHub 官方 README 标注「BridgeMVS (NeurIPS 2026)」并附 NeurIPS 2026 Poster 链接，arXiv comment「Accepted by NeurIPS 2026」，训练/测试代码与预训练权重已于 2026-11-28 开源

![BridgeMVS teaser：展示双向动态融合（BDF）框架——单目深度结构特征自顶向下引导多视图代价体精化，多视图几何证据自底向上校准单目表征的度量尺度一致性，粗到细级联传播最终输出高质量深度图](https://km.sankuai.com/api/file/cdn/2756902383/268130521217?contentType=0&isNewContent=false)

**核心内容**：多视图立体（MVS）与单目深度估计（MDE）是稠密三维重建的两条互补路线——MVS 借助跨视图显式几何约束能恢复度量深度，但在弱纹理、遮挡等匹配不可靠区域表现差；MDE 提供鲁棒的结构先验却存在尺度歧义。既有混合方法（MonoMVSNet、MVSFormer++、Murre 等单目先验融合路线）大多只做单向的「单目→MVS」注入，两个分支的相互增强未被充分挖掘。北京科技大学团队提出的 BridgeMVS 用双向动态融合（Bidirectional Dynamic Fusion, BDF）模块在级联多阶段框架中架起双向桥梁：每一阶段同时执行 mono-to-cost 与 cost-to-mono 两个方向的动态更新——单目结构特征引导代价体精化以提升 MVS 深度鲁棒性，多视图几何证据反向校准单目表征以改善其度量尺度一致性；融合后的两路表征从粗到细逐阶段传播，并分别受阶段级相对尺度 MDE 监督与度量尺度 MVS 监督约束。BDF 还被设计为即插即用模块，可直接嵌入现有级联 MVS 框架。实验上 BridgeMVS 在 DTU、Tanks-and-Temples、ETH3D 三大基准全部达到 SOTA，在 T&T Intermediate 与 Advanced 两个榜单均排名第一，同时反哺提升单目深度估计精度。

**亮点**：

1. **首个把 MVS 与 MDE 的融合从单向注入升级为双向动态互惠**——BDF 每阶段同时执行 mono-to-cost（结构先验精化代价体）与 cost-to-mono（几何证据校准尺度一致性）双向更新，将「单目先验补救 MVS」的传统范式扩展为两分支相互增强的统一框架
2. **双尺度监督 + 粗到细跨阶段传播保证融合表征逐级有效**——MDE 分支用阶段级相对尺度监督、MVS 分支用度量尺度监督，融合表征逐阶段向上传播并反哺高分辨率深度估计，且 BDF 可即插即用嵌入现有级联 MVS 框架，工程价值明确
3. **T&T Intermediate 与 Advanced 双榜第一 + 三大基准全面 SOTA**——DTU/T&T/ETH3D 均刷新纪录，单目深度精度同时被反哺提升，训练与测试代码及预训练权重已开源，获 NeurIPS 2026 录用
