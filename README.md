# Hvor afgjort er et League of Legends-spil efter 10 minutter?

Eksamensprojekt i machine learning. Projektet undersøger, hvor godt udfaldet af
rankede LoL-spil (Diamond I–Master) kan forudsiges ud fra spillets tilstand ved 10 minutter.

**Resultat:** ca. 72 % test-accuracy (ROC-AUC ≈ 0,81). Et dybt neuralt netværk
klarer sig ikke bedre end reglen "holdet med mest guld vinder", logistisk regression
eller XGBoost – loftet ligger i dataene, ikke i modellen.

- **Data:** [League of Legends Diamond Ranked Games (10 min)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min) (Kaggle, 9.879 spil)
- **Metoder:** baselines, logistisk regression, DNN (Keras), XGBoost
- **Evaluering:** test-accuracy, ROC-AUC, confusion matrix, kalibrering, permutation importance, fejlanalyse

## Kør projektet
Åbn `LoL_10min_win_prediction_DA.ipynb` i Google Colab og kør alle celler.
Datasættet hentes automatisk med `kagglehub`.
