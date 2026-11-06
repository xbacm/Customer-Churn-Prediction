{
 "cells": [
  {
   "cell_type": "markdown",
   "id": "386bb2c9-8d70-4635-b348-2cb7734d4300",
   "metadata": {},
   "source": [
    "# 电信客户流失预测 (Customer Churn Prediction)\n",
    "\n",
    "## 1. 项目背景\n",
    "基于 7043 条电信客户行为数据，使用 Python 机器学习算法（随机森林）预测客户是否会流失，并挖掘导致流失的核心业务特征。\n",
    "\n",
    "## 2. 数据与技术栈\n",
    "- 数据来源：Kaggle Telco Customer Churn 数据集\n",
    "- 工具：Python (Pandas, Scikit-learn, Seaborn)\n",
    "- 核心算法：Random Forest Classifier\n",
    "\n",
    "## 3. 项目实施流程\n",
    "1. **数据清洗**：处理 `TotalCharges` 隐藏空格，剔除无意义 ID，独热编码转换分类变量。\n",
    "2. **模型构建**：切分 80% 训练集与 20% 测试集，使用随机森林进行训练。\n",
    "3. **样本均衡**：针对流失样本不平衡问题，引入 `class_weight='balanced'` 参数，将流失客户的召回率（Recall）从 0.46 提升至 0.66。\n",
    "4. **特征工程**：提取 Top 10 特征重要性并可视化。\n",
    "\n",
    "## 4. 核心业务洞察\n",
    "- **在网时长与月费**：新客户且月费较高群体，流失风险最大。\n",
    "- **合同期限**：按月付费客户流失率极高，两年期合同是最强护城河。\n",
    "- **增值服务**：未购买“在线安全”和“技术支持”的客户更易流失。\n",
    "\n",
    "**业务建议**：建议对入网前 3 个月的高月费新客定向推送“首月/首季优惠”；将高价值增值服务作为低价附属品捆绑，提升客户转换成本。\n",
    "\n",
    "## 5. 模型效果\n",
    "- 整体准确率 (Accuracy)：**79%**\n",
    "- 流失客户召回率 (Recall)：**66%** (优先保证不漏掉潜在流失客户)"
   ]
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.12.16"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
