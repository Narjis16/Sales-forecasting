 Sales Forecasting Project

 Overview
A machine learning project that predicts daily sales for the next 30 days using historical sales data. Built for retail inventory optimization and demand planning.

 Business Impact
- Inventory Optimization**: Reduce stockouts by 20-30%
- Staff Planning: Schedule employees based on predicted demand
- Supply Chain: Better supplier order planning

 Results
| Metric |                              | Score|

| Mean Absolute Error (MAE)|           |$14.43|
| Root Mean Squared Error (RMSE)       |$18.99|
| Mean Absolute Percentage Error (MAPE)| |9.6|

 Technical Approach

 Features Engineered
| Feature Type|     | Examples |                      | Purpose |

| Lag Features | lag_1, lag_7, lag_14, lag_28 | Capture weekly patterns |
| Rolling Statistics | 7-day mean, 14-day mean, 7-day std | Smooth noise |
| Calendar Features | day_of_week, month, weekend | Capture seasonality |

Model
- "Algorithm": Random Forest Regressor
- "Why Random Forest?" Handles non-linear relationships, robust to outliers, no scaling needed
- "Validation": Time-based split (80/20) to prevent data leakage
