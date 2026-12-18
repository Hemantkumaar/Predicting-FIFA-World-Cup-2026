# FIFA World Cup 2026 Match Outcome Prediction

Predicting international football match outcomes from 150 years of match history, using a SQLite data pipeline, Elo team-strength ratings and machine learning models in Python.

Team project by **Hemant Kumaar** and **Prithika**, built before the 2026 World Cup.

[Interactive bracket demo](https://predicting-fifa-world-cup-2026.vercel.app) · [Notebook](notebooks/fifa-5.ipynb) · [Final report](Project%20Phase%203%20Final%20Report.pdf)

## Results

The best models beat a 49% baseline (always predicting the most common outcome) by about 8 points on a held-out test set of 9,815 matches.

| Model | Accuracy | Notes |
| --- | ---: | --- |
| Logistic regression | **57.5%** | ROC-AUC 0.69 (one-vs-rest) |
| XGBoost | 57.5% | Same accuracy; slightly better on draws |
| Random forest | 51.8% | Most balanced across classes, lowest accuracy |
| Baseline | 49.0% | Always predict a home win |

**What the models learned**
- **Elo difference is the strongest signal.** Home win rate climbs from about 13% when the home side is much weaker to about 85% when it is much stronger.
- **Home and away wins are predictable; draws are not.** Per-class ROC-AUC is about 0.75 for wins and 0.57 for draws, which matches what football analytics research usually finds.

## How it works

```
Kaggle CSVs ──▶ pandas cleaning ──▶ SQLite database ──▶ Elo ratings ──▶ features ──▶ models
(results, goals,   (types, dates,     (fifa26_prediction   (K = 20, base    (elo_diff,     (logistic regression,
 World Cup DB,      team names)         .sqlite)             1500, computed   neutral venue,  random forest,
 weather)                                                    match by match)  tournament...)  XGBoost)
```

1. **Data:** 49,071 international matches (1872 to January 2026), plus goalscorers, penalty shootouts, the World Cup database and weather data.
2. **Storage:** everything is loaded into one SQLite database, so tables can be joined and queried with SQL.
3. **Elo ratings:** each team's rating is updated after every match in date order, and only the pre-match rating is used as a feature, so the model never sees the result it is predicting.
4. **Features:** Elo difference, neutral venue, tournament type and match month. Variance inflation factors were all below 2, so the features are not collinear.
5. **Models:** trained on 80% of matches and tested on the remaining 20%.

## Interactive bracket demo

The [Vercel site](https://predicting-fifa-world-cup-2026.vercel.app) walks through the 2026 tournament stage by stage and lets you vote on each match. It uses a hand-entered team-strength table for the qualified teams, not the trained models above.

## Repository layout

```
data/          raw Kaggle CSVs
database/      SQLite database built from the CSVs
notebooks/     analysis, Elo ratings and models (fifa-5.ipynb)
Simulation/    static HTML bracket demo, deployed on Vercel
*.pdf          project reports and presentation
```

## Run it

```bash
pip install pandas numpy scikit-learn xgboost statsmodels matplotlib seaborn jupyter
jupyter notebook notebooks/fifa-5.ipynb
```

## Next steps

- Feed the trained model's probabilities into a Monte Carlo simulation of the full 48-team bracket.
- Add squad-level features (player ratings, injuries, recent form), which Elo alone does not capture.
- Model goals directly with a Poisson or negative binomial model instead of predicting win/draw/loss.

## Built with

Python · pandas · NumPy · SQLite · scikit-learn · XGBoost · statsmodels · Matplotlib · Seaborn · Jupyter
