---
title: 二元交叉熵（Binary Cross-Entropy）
created: 2026-11-23
updated: 2026-11-23
type: concept
domain: 模型與架構
aliases:
  - Binary Cross-Entropy
  - BCE
  - Log-Loss
  - 對數損失
tags:
  - concept
  - loss-function
  - classification
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> 二元交叉熵（Binary Cross-Entropy，又稱 Log-Loss）是基於白努利分佈最大概似估計（MLE）推導出的二元分類損失函數，用以衡量模型預測機率分佈與真實標籤之間的差異。

## 核心機制與特徵
- **數學定義**：
  $$J = -\frac{1}{m} \sum_{i=1}^{m} \left[ y^{(i)} \ln(\hat{y}^{(i)}) + (1 - y^{(i)}) \ln(1 - \hat{y}^{(i)}) \right]$$
  其中 $y^{(i)} \in \{0, 1\}$ 為真實標籤，$\hat{y}^{(i)} \in (0, 1)$ 為模型預測的正類機率。
- **非對稱懲罰機制**：當真實值為 $1$ 而預測值 $\hat{y} \to 0$ 時，$-\ln(\hat{y}) \to +\infty$，對「高信心但預測錯誤」的樣本施加極重懲罰。
- **凸性優勢**：搭配線性預測子與 [[Sigmoid 函數]] 時，整體目標函數為凸函數（Convex），確保梯度下降或擬牛頓法能收斂至全域最佳解。

## 常見對比與誤區
- **與相近概念差異**：
  - **均方誤差（MSE）**：MSE 假設誤差服從常態分佈，用於迴歸任務；若將 MSE 搭配 Sigmoid 用於分類，目標函數會變成非凸函數且在飽和區梯度過小，收斂困難。
  - **類別交叉熵（Categorical Cross-Entropy）**：二元交叉熵為類別數 $K=2$ 時的特例。
- **常見誤區**：Log-Loss 衡量的是「機率校準品質」而非單純的分類準確率（Accuracy）；即使分類正確，只要預測機率不夠篤定（例如預測 $0.55$ 而非 $0.99$），仍會產生較高的 Log-Loss。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：損失函數（Loss Function）、最大概似估計（MLE）
- **下層／相關技術（包含／延伸）**：[[邏輯式回歸（Logistic Regression）]]、[[Sigmoid 函數]]

## 參考來源
- 原始資料：`原始資料/邏輯式回歸（Logistic Regression）.md`
- scikit-learn `log_loss` & `LogisticRegression` Documentation
