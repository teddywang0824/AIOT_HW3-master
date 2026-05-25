# Social Anxiety Prediction: A Multiple Linear Regression Approach

> 透過數據探索生活型態與生理特徵對「社交焦慮」的潛在影響。本專案為大學資料科學作業 (HW3)，基於 CRISP-DM 方法論，完整實作資料清洗、特徵工程與多元線性回歸建模。

## 專案概述 (Project Overview)

現代社會中，社交焦慮已成為不可忽視的心理健康議題。本專案旨在探討**個人生活習慣**（如睡眠、運動、飲食）、**生理數據**（如心率、呼吸頻率）以及**壓力狀態**，是否能有效預測個體的「焦慮程度 (Anxiety Level)」。

透過建立 **多元線性回歸 (Multiple Linear Regression)** 模型，我們不僅期望達成高準確度的預測，更重要的是透過模型的高「可解釋性」，找出加劇或緩解焦慮的核心因素，為心理健康領域的初步篩檢提供量化依據。

- **主程式**：[`4112064230_hw3.ipynb`](4112064230_hw3.ipynb)
- **完整分析報告**：請見 [`report_and_chatlog/4112064230_hw3_report.md`](report_and_chatlog/4112064230_hw3_report.md)

---

## 資料集介紹 (Dataset)

本專案使用來自 Kaggle 的 [Social Anxiety Dataset](https://www.kaggle.com/datasets/natezhang123/social-anxiety-dataset)，資料品質優良且無缺失值。

- **資料規模**：11,000 筆樣本
- **特徵數量**：19 個自變數 (包含數值型與類別型變數)
- **預測目標 (Target)**：`Anxiety Level (1-10)` (連續型數值，1 代表極低焦慮，10 代表極高焦慮)
- **核心特徵**：年齡、性別、睡眠時數、運動時數、咖啡因與酒精攝取量、壓力等級、心率、心理治療頻率等。

---

## 方法論與特徵工程 (Methodology & Feature Engineering)

本專案嚴格遵循 **CRISP-DM** 六大階段。在資料準備階段，我們特別設計了以下衍生變數以提升模型解釋力：

1. **睡眠運動綜合指標 (`Sleep_Activity_Score`)**：`睡眠時數 × 運動時數`
2. **刺激物攝取指數 (`Stimulant_Index`)**：`咖啡因攝取 + (酒精攝取 × 10)`
3. **飲食與刺激物平衡指標 (`Diet_Stimulant_Balance`)**：`飲食品質 - (Stimulant_Index / 100)`

模型方面，我們循序漸進地驗證了三個版本的線性回歸模型：
- **Model 1 (Baseline)**：包含所有經過標準化與 One-Hot Encoding 的變數。
- **Model 2 (Feature Selection)**：精煉模型，僅挑選對目標變數影響力最大的前 10 個核心特徵。
- **Model 3 (Interaction Terms)**：引入特徵交互作用（如 `壓力 × 睡眠`、`壓力 × 咖啡因`），捕捉變數間的非線性化學反應。

---

## 核心發現與模型表現 (Key Findings & Results)

實驗結果顯示，**Model 3 (加入交互作用項)** 取得了最佳的預測表現：

| 模型版本 | R² (解釋力) | MAE (平均絕對誤差) | RMSE (均方根誤差) |
| :--- | :---: | :---: | :---: |
| Baseline | 0.7340 | 0.8810 | 1.1101 |
| Feature Selection | 0.7276 | 0.8934 | 1.1236 |
| **Interaction Terms** | **0.7448** | **0.8706** | **1.0875** |

**洞察結論**：
模型揭示了**壓力等級**與**心率**是推升焦慮的最強正向因子，而**充足的睡眠**與**定期的心理治療**則能顯著降低焦慮風險。結合交互作用項的設計，更進一步證實了良好的作息能作為壓力的緩衝劑。

---

## 視覺化成果 (Visualizations)

在 `outputs/` 資料夾中包含了完整的 EDA 與模型評估圖表。以下為幾項關鍵視覺化成果：

### 模型預測力與信賴區間 (Prediction Plot with 95% CI)
透過實際值與預測值的散佈圖疊加 95% 信賴區間，展現模型的穩定性與預測精準度。
![Prediction Plot with 95% Confidence Interval](outputs/prediction_plot_with_ci.png)

### 焦慮分數分佈 (Anxiety Level Distribution)
![Anxiety Level Distribution](outputs/anxiety_level_distribution.png)

### 特徵相關性熱力圖 (Numeric Correlation Heatmap)
![Numeric Correlation Heatmap](outputs/numeric_correlation_heatmap.png)

*(更多圖表如殘差分析圖、特徵散佈圖等，請參閱 [outputs/](outputs/) 目錄)*

---

## 環境建置與執行方式 (How to Run)

本專案使用 `uv` 進行依賴套件管理，確保環境乾淨且具備高度重現性。

1. **安裝依賴套件**：
   ```bash
   uv sync
   ```

2. **啟動 Jupyter Notebook**：
   ```bash
   uv run jupyter notebook 4112064230_hw3.ipynb
   ```
   *(亦可使用 VS Code 或 Jupyter Lab 直接開啟 `.ipynb` 檔案並執行全部儲存格)*

---

## 專案結構 (Repository Structure)

```text
.
├── .gitignore
├── 4112064230_hw3.ipynb                 # 主程式 (Data Prep, Modeling, Evaluation)
├── README.md                            # 專案說明文件
├── enhanced_anxiety_dataset.csv         # Kaggle 原始資料集
├── pyproject.toml / uv.lock             # 套件與環境配置
├── outputs/                             # 視覺化圖表與模型評估數據輸出
│   ├── actual_vs_predicted.png
│   ├── actual_vs_predicted_improved.png
│   ├── anxiety_level_distribution.png
│   ├── important_feature_scatterplots.png
│   ├── model_evaluation_comparison.png
│   ├── model_evaluation_metrics.csv
│   ├── numeric_correlation_heatmap.png
│   ├── prediction_confidence_interval_summary.csv
│   ├── prediction_interval.png
│   ├── prediction_plot_with_ci.png
│   └── residual_plot.png
└── report_and_chatlog/                  # 報告與 AI 輔助紀錄
    ├── 4112064230_hw3_report.md         # 完整分析報告
    ├── CHAT_LOG.md                      # ChatGPT 對話紀錄
    └── NotebookLM Conversation.pdf      # NotebookLM 摘要研究
```
