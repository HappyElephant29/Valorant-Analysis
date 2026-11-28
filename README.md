# Valorant-Analysis
This project is a Python-based esports analytics suite that uses raw professional Valorant match data to do some basic data analysis about team aggression and factors determining winrates. 

<img width="2369" height="1770" alt="image" src="https://github.com/user-attachments/assets/60ab89f2-8b2d-43a6-81d1-98de62d9d67c" />

Win-Condition Correlation Heatmap (`vlr_win_correlation_only.png`): Measures the direct linear relationship between individual stats and winning. Core combat efficiency—led by **DeltaK/D (0.84)**, **ACS (0.72)**, **KAST (0.70)**, and **ADR (0.70)**—alongside **Fullbuys Won (0.69)** are the strongest linear drivers of victory, whereas **Headshot % (0.09)** and **EcosWon (0.06)** show almost no direct correlation.

<img width="2369" height="1770" alt="image" src="https://github.com/user-attachments/assets/059afab4-8b93-4720-b846-a9693564f73e" />

Random Forest Feature Importance (`vlr_random_forest_importance.png`): Evaluates which metrics carry the most decision weight in a non-linear tree-based model. **Rating (~34%)**, **DeltaK/D (~27%)**, and **ACS (~18%)** dominate the model's predictions, while **Pistols**, **EcosWon**, and **HS** contribute virtually nothing.

<img width="4152" height="2970" alt="image" src="https://github.com/user-attachments/assets/1009a81c-2ee0-4589-b31d-239eccf0a8f2" />

Playstyle Clustering — Firepower vs. Aggression: Uses K-Means clustering and 2D PCA to group the top 40 teams into three distinct archetypes across *Overall Firepower* (X-axis) and *Aggression vs. Passivity* (Y-axis). It cleanly separates established tier-1 rosters (e.g., Gen.G, Sentinels, Cloud9, T1) on the left from high-firepower/aggressive squads (e.g., Paper Rex, Version1, Team Falcons) in the upper right and more passive teams (e.g., CGN Esports, True Rippers) at the bottom.

<img width="3570" height="1770" alt="image" src="https://github.com/user-attachments/assets/731dcc9a-99af-4aa8-abcf-1ea48ad55aec" />

Team Aggression Timeline (`vlr_aggression_timeline.jpg`): Tracks the 5-match rolling average of **Delta First Kills / First Deaths (FK/FD)** from mid-2020 through mid-2024 across 10 teams. It highlights high match-to-match volatility as rosters and metas evolve, with most top teams oscillating between roughly **-5 and +5** around the zero baseline.

Across the win-prediction charts, the most interesting takeaway is the contrast between linear and non-linear models: **Rating** has a relatively modest linear correlation (0.27) yet ranks #1 in Random Forest importance (~34%), suggesting a non-linear relationship with winning that tree-based models capture much better. Meanwhile, both models agree that **Headshot %** and **Eco round wins** are poor standalone predictors of match outcomes.
