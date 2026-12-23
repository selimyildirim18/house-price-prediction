# House Price Prediction

Predicts apartment sale prices in Üsküdar, Istanbul from scraped listings.

## Dataset
300 listings scraped from Emlakjet. The site may have changed, so results can differ on re-run.

## Results
| Model | R² (test) |
|---|---|
| Ridge | 0.65 |
| Random Forest | 0.61 |
| Neural network | -0.23 |

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook house_price_prediction.ipynb
```
