# 📊 2026年科技裁员与招聘趋势分析

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

## 📖 项目简介

本项目对 2024-2026 年科技行业的裁员与招聘趋势进行了全面的数据分析。通过分析 12,000 条记录，深入探讨了 AI 自动化对劳动力市场的影响、全球裁员趋势、招聘模式变化以及员工情绪等关键指标。

## 📁 项目结构

```
.
├── data/
│   └── tech_layoffs_hiring_trends_elite_v2.csv  # 原始数据集
├── tech_layoffs_analysis.ipynb                  # 完整分析代码
└── README.md                                     # 项目说明
```

## 📊 数据集

- **来源**: [Kaggle - Tech Layoffs and Hiring Trends 2026](https://www.kaggle.com/datasets/amaymishra11/tech-layoffs-and-hiring-trends-2026)
- **记录数**: 12,000 条
- **时间跨度**: 2024 - 2026 年
- **特征数**: 23 个

### 主要字段

| 字段 | 说明 |
|------|------|
| `company_name` | 公司名称 |
| `industry` | 所属行业 |
| `country` | 国家/地区 |
| `company_size` | 公司规模 (Startup/Mid-size/Big Tech/Enterprise) |
| `layoffs_count` | 裁员人数 |
| `layoff_percentage` | 裁员比例 |
| `reason_for_layoffs` | 裁员原因 |
| `ai_automation_impact` | AI 自动化影响评分 |
| `ai_replacement_risk` | AI 替代风险评分 |
| `open_roles` | 开放职位数 |
| `hiring_trend` | 招聘趋势 |
| `remote_jobs_percentage` | 远程工作占比 |
| `employee_sentiment` | 员工情绪评分 |
| `job_security_score` | 工作安全感评分 |
| `market_condition` | 市场状况 |

## 🔍 分析内容

### 1. 数据预处理与特征工程
- 时间特征提取（月份、年份）
- 派生特征计算（裁员严重程度分类、收入健康度等）
- 数据清洗与标准化

### 2. 全球裁员趋势分析
- 按行业、国家、公司规模的裁员分布
- 时间序列趋势分析
- 裁员原因分析

### 3. AI 对劳动力稳定性影响分析
- AI 自动化影响与裁员比例的关系
- AI 驱动裁员的趋势变化
- 不同行业的 AI 替代风险对比

### 4. 招聘模式与劳动力市场分析
- 招聘趋势分布
- 远程工作占比分析
- 热门招聘岗位分析

### 5. 员工情绪与工作安全感分析
- 员工情绪与工作安全感的相关性
- 不同市场状况下的情绪变化
- 年度趋势对比

### 6. 市场状况深度分析
- 牛市、稳定期、衰退期的对比分析
- 市场状况对各指标的影响

### 7. 预测建模
使用机器学习模型预测招聘冻结与裁员风险：
- **逻辑回归** (Logistic Regression)
- **随机森林** (Random Forest)
- **梯度提升** (Gradient Boosting)

模型性能：
| 模型 | 准确率 | AUC |
|------|--------|-----|
| Logistic Regression | 85.83% | 0.9481 |
| Random Forest | 84.75% | 0.9392 |
| Gradient Boosting | 85.58% | 0.9445 |

## 📈 关键发现

1. **AI 正在重塑劳动力格局**
   - AI 自动化影响与裁员比例呈正相关
   - AI 驱动裁员占比逐年上升
   - 高 AI 采纳度行业面临更高裁员风险

2. **市场状况深刻影响招聘策略**
   - 经济衰退期招聘冻结/缩减比例大幅上升
   - 牛市期间积极招聘与适度招聘占主导

3. **区域与行业差异显著**
   - 不同国家/行业面临差异化的裁员压力
   - 远程工作占比在各行业间差异明显

4. **员工情绪是先导指标**
   - 员工情绪与裁员比例显著负相关
   - 可作为早期预警指标使用

## 💡 建议

- **企业**: 关注 AI 采纳对劳动力的影响，建立再培训机制
- **投资者**: 结合营收增长与招聘趋势判断公司健康度
- **求职者**: 关注高需求岗位 (ML Engineer, Data Scientist) 和远程工作机会
- **政策制定者**: 关注 AI 替代风险高的行业，提前制定就业转型政策

## 🛠️ 技术栈

- **Python 3.8+**
- **数据处理**: pandas, numpy
- **可视化**: matplotlib, seaborn
- **机器学习**: scikit-learn

## 📦 安装与运行

### 1. 克隆仓库

```bash
git clone https://github.com/Escanor-J/tech-layoffs-analysis-2026.git
cd tech-layoffs-analysis-2026
```

### 2. 安装依赖

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. 运行分析

```bash
jupyter notebook tech_layoffs_analysis.ipynb
```

## 📄 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- 数据集来源: [Kaggle - Amay Mishra](https://www.kaggle.com/datasets/amaymishra11/tech-layoffs-and-hiring-trends-2026)
- 分析灵感: 科技行业裁员趋势研究

## 📧 联系方式

如有问题或建议，请通过 GitHub Issues 提交。

---

*最后更新: 2026-06-19*
