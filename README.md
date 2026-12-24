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

Note: I collected the data myself by web scraping Emlakjet, which was one goal of this project. Scraping every listing on the site was not practical, so the dataset has only 300 listings from one district. This limits the scores, especially for the neural network.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook house_price_prediction.ipynb
```
