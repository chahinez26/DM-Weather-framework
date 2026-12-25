---
{
  "id": "file_dyo7g3ho",
  "filetype": "document",
  "filename": "README",
  "created_at": "2026-12-25T17:40:36.043Z",
  "updated_at": "2026-12-25T17:43:06.361Z",
  "meta": {
    "location": "/"
  }
}
---
# DM Weather Framework

Projet de Data Mining consacré à l’étude du climat en Algérie à partir des données mensuelles ERA5-Land. Le projet couvre la période de janvier 2015 à août 2026 et combine analyse de données, prédiction et clustering.

## Objectifs

- Prédire la classe de température à 2 m du mois suivant. La température est répartie en trois classes de largeur égale : `Low`, `Medium` et `High`.
- Comparer des modèles de classification (KNN, SVM et Random Forest), des méthodes de vote (hard et soft) et AdaBoost.
- Identifier et comparer des profils climatiques par année avec K-Means, DBSCAN, AGNES et AutoEncoder-K-Means.

## Données et démarche

Les données proviennent de la réanalyse ERA5-Land. Elles sont préparées pour l’Algérie, avec masque géographique et réduction de la résolution spatiale. Les notebooks conduisent l’analyse exploratoire, le prétraitement, la création des variables, l’apprentissage et la comparaison des résultats.

## Notebooks

Les notebooks se trouvent dans `notebooks/` :

- `01_Download_Mask&Resolution_local.ipynb` : acquisition et préparation de la grille.
- `02_EDA_local.ipynb` : analyse exploratoire.
- `03_Preprocessing.ipynb` et `04_Feature_Engineering.ipynb` : prétraitement et préparation des variables.
- `05_Supervised_Learning_final.ipynb` : compare les quatre jeux de variables avec Random Forest, puis entraîne KNN, SVM et Random Forest sur le jeu retenu.
- `05b_Supervised_Learning_Sampling_final.ipynb` : compare plusieurs stratégies de rééquilibrage des classes.
- `05c_Ensemble_Learning_final.ipynb` : construit les votes hard et soft à partir des modèles entraînés et évalue AdaBoost.
- `05d_Comparaison_Modeles_final.ipynb` : rassemble les résultats des modèles supervisés et des ensembles, puis produit les tableaux et figures de comparaison.
- `06_Unsupervised_Learning.ipynb` : clustering des profils climatiques annuels.

Les résultats générés sont enregistrés dans `results/`. Le rapport du projet et l’énoncé du travail pratique se trouvent dans `report/`.

## Installation

Depuis la racine du projet, installer les dépendances avec :

```bash
pip install -r requirements.txt
```