---
title: Sigmoid 函數
created: 2026-11-23
updated: 2026-11-23
type: concept
domain: 模型與架構
aliases:
  - Sigmoid
  - Logistic Function
  - 邏輯函數
tags:
  - concept
  - activation-function
  - probability
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> Sigmoid 函數（又稱邏輯函數）是一種 S 型單調遞增函數，能將任意實數 $(-\infty, +\infty)$ 平滑映射至 $(0, 1)$ 開區間，常用於將線性模型輸出轉換為機率估計。

## 核心機制與特徵
- **數學定義**：
  $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
- **關鍵性質**：
  - 當 $z = 0$ 時，$\sigma(0) = 0.5$；當 $z \to +\infty$ 時趨近於 $1$，當 $z \to -\infty$ 時趨近於 $0$。
  - **導數易於計算**：$\sigma'(z) = \sigma(z)(1 - \sigma(z))$，在梯度下降與反向傳播中計算效率高。
  - **反函數為 Logit**：$\sigma^{-1}(p) = \ln\left(\frac{p}{1-p}\right)$，連結線性預測子與對數勝算（Log-Odds）。

## 常見對比與誤區
- **與相近概念差異**：
  - **Softmax 函數**：Sigmoid 用於二元分類或多標籤分類（各類別獨立機率）；Softmax 為其在多元互斥分類上的推廣，確保所有類別機率總和為 $1$。
  - **Tanh 函數**：輸出範圍為 $(-1, 1)$ 且以 $0$ 為中心，常用於神經網路隱藏層；Sigmoid 輸出為 $(0, 1)$，更適合表示機率或門控開關（如 LSTM）。
- **常見誤區**：在深層神經網路隱藏層中大量使用 Sigmoid 容易因兩端飽和區梯度趨近於 $0$ 而導致「梯度消失（Vanishing Gradient）」，因此現代深層網路隱藏層多改用 ReLU 系列，Sigmoid 則主要保留於二元分類輸出層。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：激活函數（Activation Function）、連結函數（Link Function）
- **下層／相關技術（包含／延伸）**：[[邏輯式回歸（Logistic Regression）]]、[[二元交叉熵（Binary Cross-Entropy）]]

## 參考來源
- 原始資料：`原始資料/邏輯式回歸（Logistic Regression）.md`
