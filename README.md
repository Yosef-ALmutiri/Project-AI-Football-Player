# AI-Driven Football Player Valuation (Scouting Tool) ⚽

A Machine Learning project that estimates the **fair market value** of football players from their skills and stats, then uses the model to find **undervalued players** (potential bargains for scouts).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Yosef-ALmutiri/Project-AI-Football-Player/blob/main/Project_AI_Football_Player.ipynb)

## The Idea
Transfer fees are often inflated by hype rather than actual performance. This project trains a **Random Forest Regressor** to learn the non-linear relationship between a player's attributes (overall rating, potential, age, pace, shooting, ...) and their market value. When the model's estimate is higher than the real price, the player may be undervalued.

## Dataset
- **Source:** EA Sports player data (FC 24 edition).
- **File:** `data/male_players_fc24.csv` — 18,350 players, 109 columns.
- **Why one edition only?** The full dataset covers 10 editions (FIFA 15 → FC 24), so the same player appears up to 10 times and prices from different years are mixed. Using a single edition keeps every player unique and every price in the same market year.

## Results

| Model | R² score (test set) | Mean Absolute Error |
| :--- | :---: | :---: |
| Linear Regression (baseline) | 0.541 | €2.3M |
| **Random Forest** | **0.988** | **€119K** |

> R² measures how much of the price variation the model explains (1.0 = perfect). MAE is the average error in euros. The median player value in the test set is €1.0M.

**What drives the price?** `overall` and `potential` dominate, followed by `age`:

![Feature Importance](images/feature_importance.png)

**Age factor test:** the same striker profile (Overall 82) is valued at **€29.9M at age 24** and **€12.3M at age 34** — 59% lower, as expected in the real market.

## Notebook Structure
1. **Load & clean the data** — keep players with a market value, extract the main position.
2. **Encode positions** — convert positions (ST, CB, GK, ...) to numbers with `LabelEncoder`.
3. **Train the model** — Random Forest on 80% of the players, test on the other 20%.
4. **Evaluate** — compare with Linear Regression and plot feature importance.
5. **Find undervalued players** — players whose predicted value is above their market price.
6. **Age simulation** — check that the model penalizes age correctly.

## How to Run

**Option 1 — Google Colab (no installation):** click the *Open in Colab* badge above and run all cells. The notebook reads the dataset directly from this repository.

**Option 2 — Locally:**
```bash
git clone https://github.com/Yosef-ALmutiri/Project-AI-Football-Player.git
cd Project-AI-Football-Player
pip install -r requirements.txt
jupyter notebook Project_AI_Football_Player.ipynb
```

## Tools
Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter / Google Colab

## Author
**Yosef Almutiri** — [GitHub](https://github.com/Yosef-ALmutiri)
