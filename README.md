# ⚡ WATTWISE — Smart Insights. Smarter Energy.

### Household Electricity Consumption Forecasting using Machine Learning

WATTWISE is a machine learning project that predicts upcoming **hourly average household active power consumption** using historical electricity consumption data.

The project explores data preprocessing, feature engineering, model development, evaluation and prediction using a real-world household electricity dataset.

## 🎯 Project Objective

To build a machine learning workflow that uses historical electricity consumption patterns to forecast the next hour's average active power consumption.

## 📊 Dataset

**UCI Individual Household Electric Power Consumption Dataset**

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
- Original frequency: One-minute measurements
- Time period: December 2006 – November 2010
- Target variable: `Global_active_power`
- Unit: Kilowatts (kW)

The minute-level readings were aggregated into hourly intervals to create a manageable forecasting problem.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Google Colab

## ⚙️ Project Workflow

1. Data loading and initial inspection
2. Data cleaning and missing-value handling
3. Timestamp creation and chronological checks
4. Hourly resampling and coverage analysis
5. Feature engineering using lag and time-based features
6. Chronological train-test splitting
7. Model development and comparison
8. Model evaluation using MAE and RMSE
9. Feature importance and residual analysis
10. Model saving, reloading and inference

## 🤖 Models Compared

Three approaches were evaluated:

- **Baseline Model** — reference performance
- **Linear Regression** — traditional regression approach
- **Random Forest** — ensemble learning approach

## 📈 Model Results

| Model | MAE | RMSE |
|---|---:|---:|
| Baseline | 0.3971 | 0.6030 |
| Linear Regression | 0.3977 | 0.5480 |
| Random Forest | **0.3437** | **0.4917** |

Random Forest achieved the lowest MAE and RMSE among the three tested approaches.

*Lower MAE and RMSE indicate smaller prediction errors.*

## 💾 Model Saving

The trained Random Forest model is saved as wattwise_random_forest.pkl when the notebook is executed. The saved model was reloaded, and its predictions were verified against those of the original model.

## 💾 Trained Model

The trained Random Forest model can be accessed here:

[Download WATTWISE Model](https://drive.google.com/file/d/1zxV7xwjbt5XAaFepcaHipfmoqYdddbLf/view?usp=sharing)
## 🔍 Key Learnings

Through WATTWISE, I gained practical experience in:

- Preparing and analysing real-world datasets.
- Handling missing values and time-series data.
- Creating meaningful features for machine learning.
- Training and comparing regression models.
- Evaluating predictions using error metrics.
- Analysing residuals and model limitations.
- Saving and reusing trained machine learning models.

## ⚠️ Limitations

- The dataset represents one household.
- Historical patterns may not capture sudden consumption changes.
- Model performance varies across months.
- Results may not generalise to other households.

## 🚀 Future Improvements

- Experiment with additional machine learning models.
- Explore hyperparameter tuning.
- Investigate more advanced time-series forecasting approaches.
- Evaluate performance on data from multiple households.

## 📁 Project Files

- `WATTWISE.ipynb` — Main project notebook.
- `WATTWISE_Technical_Reference.pdf` — Detailed project documentation.

## 👨‍💻 Project Note

WATTWISE was developed as a hands-on machine learning project to understand and apply the end-to-end ML workflow, from raw data preparation to model evaluation and inference.
