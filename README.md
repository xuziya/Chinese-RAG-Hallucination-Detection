# Chinese-RAG-Hallucination-Detection
基于ReDeEP的国产中文大模型RAG场景幻觉检测预实验研究

## 项目简介
本项目针对国产中文大模型的RAG场景，复现并验证了顶会论文ReDeEP的核心理论，探索了中文场景下大模型幻觉的可解释性检测方法。

## 核心实验结论
1.  **ECS分数差异显著**：真实回答组平均ECS分数为0.0155，幻觉回答组平均ECS分数为0.0089，真实组是幻觉组的1.74倍，完美符合ReDeEP的核心假设；
2.  **注意力分布差异明显**：真实回答的注意力高度集中在上下文的关键实体上，幻觉回答的注意力完全脱离给定的上下文内容；
3.  **中文场景有效性验证**：成功验证了ReDeEP核心理论在国产中文大模型（Qwen2-0.5B-Instruct）上的有效性。

## 仓库结构Chinese-RAG-Hallucination-Detection/
├── code/ # 实验代码（Jupyter Notebook，完整可复现）
├── data/ # 原始实验数据（Excel 表格，包含 20 个样本的完整结果）
├── figures/ # 实验结果可视化图表（ECS/PKS 对比图、注意力分布图）
└── report/ # 预实验汇报报告（后续补充）

## 环境依赖
- Python 3.10+
- PyTorch 2.0+
- Transformers
- ModelScope
- Pandas
- Matplotlib
- openpyxl

## 参考文献
- ReDeEP: Rethinking the Role of Pre-trained Knowledge in Retrieval-Augmented Generation
