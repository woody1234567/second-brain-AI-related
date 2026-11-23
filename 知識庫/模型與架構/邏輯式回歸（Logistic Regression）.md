---
title: 邏輯式回歸（Logistic Regression）
created: 2026-11-23
updated: 2026-11-23
type: knowledge
domain: 模型與架構
source: 原始資料/邏輯式回歸（Logistic Regression）.md
status: processed
verification: verified
confidence: high
tags:
  - machine-learning
  - classification
  - glm
  - logistic-regression
  - binary-classification
aliases:
  - Logistic Regression
  - 羅吉斯迴歸
---

> [!abstract] 核心摘要
> 邏輯式回歸（Logistic Regression）是一種以 Logit 連結函數為基礎的廣義線性模型（GLM），主要用於二元分類任務。它透過 Sigmoid 函數將特徵的線性組合映射為 $(0, 1)$ 區間的事件發生機率，並以二元交叉熵（Log-Loss）作為凸損失函數進行參數估計，兼具高可解釋性、低計算成本與機率校準輸出等優勢。

## 關鍵重點
- **本質為分類而非回歸**：透過 [[Sigmoid 函數]] 將線性輸出 $z = w^T x + b$ 壓縮至 $(0, 1)$，輸出事件發生的條件機率 $P(y=1 \mid x)$。
- **對數勝算的線性假設**：模型的線性部分直接對應目標的對數勝算（Log-Odds），權重 $w_i$ 可直接換算為勝算比（Odds Ratio, $e^{w_i}$），可解釋性極高。
- **凸優化目標函數**：採用基於最大概似估計（MLE）推導的 [[二元交叉熵（Binary Cross-Entropy）]]，確保在無完全分離的情況下能收斂至全域最佳解。
- **線性邊界與共線性限制**：無法直接捕捉複雜的非線性交互作用，實務上常需搭配多項式特徵或 [[分箱（Binning）與 WOE 轉換]] 等特徵工程，並透過 L1/L2 正則化緩解過擬合與共線性。

## 詳細內容

### 1. 核心數學原理：從線性組合到 Sigmoid
線性回歸的預測值範圍為 $(-\infty, +\infty)$，無法直接表示機率。邏輯式回歸透過兩階段轉換完成機率估計：

1. **線性組合（Linear Combination）**：
   $$z = w^T x + b = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$
2. **Sigmoid 轉換**：
   $$P(y=1 \mid x) = \sigma(z) = \frac{1}{1 + e^{-z}}$$
   - 當 $z \to +\infty$ 時，輸出趨近於 $1$；
   - 當 $z \to -\infty$ 時，輸出趨近於 $0$；
   - 當 $z = 0$ 時，輸出恰好為 $0.5$（預設決策邊界）。
3. **勝算與對數勝算（Odds & Log-Odds / Logit）**：
   將 Sigmoid 函數反推，可得到線性組合 $z$ 的統計意義——**對數勝算（Log-Odds）**：
   $$\ln\left(\frac{p}{1 - p}\right) = w^T x + b$$
   其中 $\frac{p}{1-p}$ 為**勝算（Odds）**。當特徵 $x_i$ 增加 $1$ 個單位（其餘特徵不變）時，對數勝算線性增加 $w_i$，勝算則乘以**勝算比（Odds Ratio）** $e^{w_i}$。

### 2. 損失函數與參數優化
邏輯式回歸不使用均方誤差（MSE），因為 MSE 搭配 Sigmoid 會形成非凸函數（Non-convex），容易陷入局部最小值。它採用基於最大概似估計（MLE）的**二元交叉熵（Binary Cross-Entropy / Log-Loss）**：

$$J(w, b) = -\frac{1}{m} \sum_{i=1}^{m} \left[ y^{(i)} \ln(\hat{y}^{(i)}) + (1 - y^{(i)}) \ln(1 - \hat{y}^{(i)}) \right]$$

- **懲罰機制**：當真實標籤 $y=1$ 而模型預測 $\hat{y} \to 0$ 時，$-\ln(\hat{y}) \to +\infty$，對嚴重誤判施加重罰。
- **優化方式**：Log-Loss 相對於 $(w, b)$ 為凸函數（Convex），通常使用梯度下降法或擬牛頓法（如 scikit-learn 預設的 `lbfgs`）即可收斂至全域最佳解。若資料存在完全分離（Perfect Separation），需仰賴 L1/L2 正則化防止權重發散。

### 3. 邏輯式回歸 vs. 線性回歸

| 比較維度 | 線性回歸（Linear Regression） | 邏輯式回歸（Logistic Regression） |
| --- | --- | --- |
| **任務類型** | 連續數值預測（回歸） | 離散類別預測（分類） |
| **輸出範圍** | $(-\infty, +\infty)$ | $(0, 1)$ 之間的機率值 |
| **核心函數** | 恆等函數 $y = w^T x + b$ | Sigmoid 函數 $\sigma(w^T x + b)$ |
| **損失函數** | 均方誤差（MSE） | 二元交叉熵（Log-Loss） |
| **分佈假設** | 假設誤差服從常態分佈 | 假設目標變數服從白努利分佈（Bernoulli） |

### 4. 優缺點與實務應用場景
- **核心優勢**：
  - **高度可解釋性**：權重 $w_i$ 可直接換算為勝算比 $e^{w_i}$，量化各特徵對風險或事件機率的影響方向與幅度。
  - **校準機率輸出**：在模型設定正確且配合適當正則化時，可直接輸出具統計意義的機率值，便於業務端依據風險偏好調整決策閾值（Threshold）。
  - **計算成本極低**：訓練與推論速度快，支援 L1（Lasso）或 L2（Ridge）正則化以抑制過擬合。
- **主要限制**：
  - **線性決策邊界**：無法自動捕捉特徵間的非線性關係與高階交互作用，須仰賴特徵工程（如 [[分箱（Binning）與 WOE 轉換]]、多項式特徵）。
  - **對共線性敏感**：高度相關的特徵會導致權重估計不穩定，削弱係數解釋力。
- **常見應用**：金融風控與信用評分卡（違約機率 PD 預估）、醫療疾病診斷、精準行銷點擊率（CTR）預估、客戶流失預警。

## 範例與實作細節
```python
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline

# 建立標準化 + L-BFGS 邏輯式回歸管線（scikit-learn 預設採用 L2 正則化）
clf = make_pipeline(
    StandardScaler(),
    LogisticRegression(solver="lbfgs", C=1.0, max_iter=1000)
)
# clf.fit(X_train, y_train)
# probs = clf.predict_proba(X_test)[:, 1]
```

## 查證紀錄與待確認事項
> [!info] 查證狀態：verified
> - ✅ **已確認**：Sigmoid 映射、Log-Odds 公式、二元交叉熵推導與凸性、與線性回歸之假設差異（常態 vs. 白努利分佈），以及 scikit-learn 預設使用 `lbfgs` 求解器與 L2 正則化均已核實。
> - ⚠️ **待查證 / 疑點**：無
> - 🔧 **已修正錯誤 / 版本差異**：原文將 $\ln\left(\frac{p}{1-p}\right)$ 稱為「對數勝算比」，嚴格統計術語應區分「勝算（Odds, $\frac{p}{1-p}$）」、「對數勝算（Log-Odds / Logit, $\ln\frac{p}{1-p}$）」與「勝算比（Odds Ratio, $e^{w_i}$）」，本筆記已於內文補齊精確名詞對應。

## 關聯筆記
- [[Sigmoid 函數]]
- [[二元交叉熵（Binary Cross-Entropy）]]
- [[分箱（Binning）與 WOE 轉換]]

## 參考來源
- 原始資料：`原始資料/邏輯式回歸（Logistic Regression）.md`
- [scikit-learn LogisticRegression Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
