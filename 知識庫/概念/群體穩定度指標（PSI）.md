---
title: 群體穩定度指標（PSI）
created: 2026-11-23
updated: 2026-11-23
type: concept
domain: 模型與架構
aliases:
  - PSI
  - Population Stability Index
  - CSI
  - Characteristic Stability Index
  - 特徵穩定度指標
tags:
  - concept
  - model-monitoring
  - data-drift
status: evergreen
verification: verified
---

> [!summary] 一句話定義
> 群體穩定度指標（PSI）用於衡量模型上線後的輸入特徵或評分分佈相較於開發基準期（訓練集）是否發生偏移（Data Drift）；當應用於單一特徵的分箱分佈監控時，則稱為特徵穩定度指標（CSI）。

## 核心機制與特徵
- **數學定義**（與 IV 公式結構相似，但比較的是不同時間點的群體佔比）：
  $$\text{PSI} = \sum_{i} \left( \text{Actual}_i - \text{Expected}_i \right) \times \ln\left(\frac{\text{Actual}_i}{\text{Expected}_i}\right)$$
  其中 $\text{Expected}_i$ 為模型開發期第 $i$ 個分箱的樣本佔比，$\text{Actual}_i$ 為近期觀察期第 $i$ 個分箱的樣本佔比。
- **業界常用監控閾值**：
  - $\text{PSI} < 0.1$：分佈穩定，無顯著偏移。
  - $0.1 \le \text{PSI} < 0.25$：出現輕微偏移，須持續觀察並追蹤特徵層級（CSI）。
  - $\text{PSI} \ge 0.25$：發生顯著偏移，模型預測效力可能已衰退，通常須觸發模型重新校準或重訓（Retraining）。

## 常見對比與誤區
- **與相近概念差異**：
  - **PSI vs. CSI**：PSI 通常用來監控「模型最終輸出分數（Score）」的整體分佈穩定度；CSI（Characteristic Stability Index）則使用相同公式監控「單一輸入特徵」的各分箱佔比變化，藉此定位偏移來源。
  - **PSI vs. IV**：兩者數學形式相同，但 IV 比較的是同一時期「好客戶 vs. 壞客戶」的差異（衡量區辨力）；PSI 比較的是「基準期 vs. 觀察期」的佔比差異（衡量分佈穩定度）。
- **常見誤區**：PSI 僅偵測「特徵或分數分佈是否改變（Covariate Shift）」，無法直接反映「特徵與違約率之間的關係是否改變（Concept Drift）」，因此上線監控仍須搭配逾期表現（如 KS、AUC）追蹤。

## 概念關聯（知識圖譜）
- **上層概念（屬於）**：模型監控（Model Monitoring）、資料偏移（Data Drift）
- **下層／相關技術（包含／延伸）**：[[分箱（Binning）與 WOE 轉換]]、[[證據權重（WOE）與資訊價值（IV）]]

## 參考來源
- 原始資料：`原始資料/分箱（Binning）+ WOE 轉換.md`
