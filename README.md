# DM Weather Framework

Projet de prévision de la classe de température à deux mètres du mois suivant
à partir de données météorologiques ERA5-Land.

## Installation

Depuis la racine du projet, créer un environnement Python et installer
`pip install -r requirements.txt`. Utiliser cet environnement comme noyau Jupyter.

## Exécution

Les notebooks sont dans `notebooks/`. Pour la dernière partie supervisée, suivre
l’ordre ci-dessous.

1. `04_Feature_Engineering.ipynb` prépare les quatre jeux de variables et
   l’échantillon stratifié de 60 000 lignes.
2. `05_Supervised_Learning_final.ipynb` compare les quatre jeux avec RF,
   puis règle KNN et SVM sur le jeu retenu et ajuste RF sur le train complet.
3. `05b_Supervised_Learning_Sampling_final.ipynb` compare les stratégies de sampling.
   Cette étude est facultative pour lancer 05c et 05d.
4. `05c_Ensemble_Learning_final.ipynb` produit les votes hard et soft et AdaBoost.
5. `05d_Comparaison_Modeles_final.ipynb` produit les tableaux et figures du rapport.

Si les données prétraitées doivent être reconstruites, lancer d’abord
`03_Preprocessing.ipynb`. Les notebooks 01 et 02 concernent l’acquisition et
l’exploration des données. Le notebook 06 traite l’apprentissage non supervisé.
L’entraînement SVM et les recherches répétées peuvent être longs.

## Organisation

- Les fonctions de calcul et les paramètres sont visibles dans les cellules des notebooks 05 à 05d.
- `data/processed/transformed/supervised/` contient les données préparées.
- `results/supervised_models/` et `results/ensemble_models/` reçoivent les modèles
  et les prédictions.
- `results/tables/comparaison/` et `results/figures/comparaison/` reçoivent
  les sorties de 05d.
- `report/chapitre3_apprentissage_supervise.md` contient le chapitre à compléter
  avec les résultats de la dernière exécution.

Les anciens tableaux, figures et documents de rapport peuvent contenir des
résultats historiques. Utiliser les sorties de 05d pour le rendu final.
