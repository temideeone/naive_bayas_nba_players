# NBA Player Longevity Prediction – Naive Bayes Classification

##  Project Overview
This repository implements a **Gaussian Naive Bayes classifier** to translate rookie basketball performance statistics into actionable scouting forecasts. The model calculates the probability that an NBA rookie's career will extend past 5 years based on continuous performance metrics.

##  Performance & Scouting Insights
* **Precision (Avoiding Draft Busts):** `[80%]` — This means when the model flags a player as a "Veteran," it is correct 80% of the time, protecting draft capital.
* **Recall (Finding Hidden Talent):** `[55%]` — Indicates our capacity to successfully capture diamonds in the rough.

##  Scouting Department Guidelines (When to trust the model)
1. **Trust for Quick Filtering:** Naive Bayes works exceptionally well at quickly flagging extreme outliers (players whose statistical baseline makes a 5-year career highly improbable).
2. **Question the Specific Probabilities:** Because basketball stats are highly interdependent (e.g., Points depend heavily on Minutes Played), the model's confidence percentages may appear exaggerated. Use the classification label (`0` or `1`) rather than the raw probability percentage.

##  Repository Structure
* `naive_bayes_nba.ipynb` - Completed notebook with confusion matrix and scouting metrics.
* `extracted_nb_players_data.csv` - Sourced feature-engineered data.

Developed by [Temidayo Samuel Abodunrin] for the 3mtt project
