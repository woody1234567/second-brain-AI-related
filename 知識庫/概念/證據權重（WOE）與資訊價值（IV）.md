---
title: 證據權重（WOE）與資訊價值（IV）
created: 2026-11-23
updated: 2026-11-23
type: concept
domain: 模型與架構
aliases:
  - WOE
  - Weight of Evidence
  - IV
  - Information Value
  - 證據權重
  - 資訊價值
tags:
  - concept
  - feature-engineering
  - credit-scorecard
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> 證據權重（WOE）衡量單一特徵分箱相對於整體樣本的相對風險對數比，用於將特徵轉換至統一的 Log-Odds 尺度；資訊價值（IV）則彙總所有分箱的 WOE 表現，量化該特徵整體的區辨與預測能力。

## 核心機制與特徵
- **WOE 計算公式**（以信用評分卡常見之好／壞比例定義）：
  $$\text{WOE}_i = \ln\left(\frac{\% \text{Good}_i}{\% \text{Bad}_i}\right) = \ln\left(\frac{\text{Good}_i / \text{Total Goods}}{\text{Bad}_i / \text{Total Bads}}\right)$$
  - $\text{WOE}_i > 0$：該分箱好客戶佔比高於壞客戶（風險低於平均）。
  - $\text{WOE}_i < 0$：該分箱壞客戶佔比高於好客戶（風險高於平均）。
- **IV 計算公式**：
  $$\text{IV} = \sum_{i} \left( \% \text{Good}_i - \% \text{Bad}_i \right) \times \text{WOE}_i$$
- **IV 變數篩選經驗法則**：
  - $\text{IV} < 0.02$：幾乎無預測力（通常剔除）
  - $0.02 \le \text{IV} < 0.1$：弱預測力
  - $0.1 \le \text{IV} < 0.3$：中等預測力
  - $0.3 \le \text{IV} < 0.5$：強預測力
  - $\text{IV} \ge 0.5$：極強（須高度警覺是否存在資料洩漏 Data Leakage 或過擬合）

## 常見對比與誤區
- **與相近概念差異**：
  - **Target Encoding（目標編碼）**：直接以分箱內的目標平均值（如壞帳率）取代類別；WOE 則計算好／壞分佈比例的對數差，天然與 [[邏輯式回歸（Logistic Regression）]] 的 Log-Odds 線性假設對齊。
- **常見誤區**：
  1. **未做目標編碼洩漏防護**：WOE 與 IV 皆使用目標變數 $Y$ 計算，必須嚴格在訓練集（Train Set）上計算並映射至驗證／測試集，不可使用全量資料計算。
  2. **分母為零風險**：若某分箱完全沒有好客戶或壞客戶，$\ln$ 會無法定義，實務上須透過合併分箱或加入平滑項（Laplace Smoothing）處理。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：特徵工程（Feature Engineering）、監督式編碼（Supervised Encoding）
- **下層／相關技術（包含／延伸）**：[[分箱（Binning）與 WOE 轉換]]、[[邏輯式回歸（Logistic Regression）]]

## 參考來源
- 原始資料：`原始資料/分箱（Binning）+ WOE 轉換.md`
- Credit Risk Scorecard Literature (WOE & IV Standard Formulations)
