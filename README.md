# House Price Prediction using Linear SVR

Linear Support Vector Regression implemented from scratch with NumPy, comparing five optimizers.

## Dataset
King County House Sales (Kaggle: harlfoxem/housesalesprediction), 21,613 rows and 21 columns. Target: price.

## Preprocessing
- Dropped id, date and zipcode
- Removed bedroom outlier (33 bedrooms)
- Log-transformed the price
- 80/20 train/test split
- Standardized features and target

## Results
| Optimizer | R2 | MAE | RMSE |
|---|---|---|---|
| GD | 0.7087 | 112,544 | 188,013 |
| SGD | 0.7065 | 112,719 | 188,733 |
| Mini-batch GD | 0.7058 | 113,237 | 188,963 |
| RMSProp | 0.7086 | 112,752 | 188,060 |
| Adam | 0.7031 | 113,294 | 189,821 |

## Conclusion
All five optimizers reached very similar performance. GD and RMSProp scored slightly higher, but the differences are very small.
