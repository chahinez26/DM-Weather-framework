# Analyse des expériences de clustering — DM-Weather

> **Objectif du document :** fournir une lecture structurée du notebook `06_Unsupervised_Learning.ipynb`, expliquer le rôle de chacune de ses parties, puis interpréter les vérifications, les métriques, la répartition des observations et les visualisations produites.  
> Les interprétations ci-dessous sont fondées sur les sorties enregistrées dans le notebook. Elles constituent une base de vérification avant leur intégration éventuelle dans le rapport.

---

# Partie I — Explication du notebook

## 1. Stratégie expérimentale

Cette partie présente les choix de l'expérience :
- les années **2015** et **2025** sont retenues pour représenter respectivement le début et une année récente de la période étudiée ;
- deux méthodes sont comparées : **K-Means** et **AGNES** ;
- K-Means est testé dans deux configurations : sur les 34 variables initiales, puis après réduction de dimension par PCA ;
- le nombre de clusters est fixé provisoirement à **3** pour toutes les expériences.

Le but est de comparer les partitions obtenues par les méthodes et d'observer si la réduction de dimension modifie les résultats.

**Point important :** le choix de trois clusters est un paramètre expérimental. Le fait que les algorithmes produisent trois clusters ne démontre pas, à lui seul, que trois est le nombre optimal.

## 2. Métriques d'évaluation

Cette partie décrit les cinq critères utilisés :

- **WCSS (Within-Cluster Sum of Squares)** : mesure la dispersion des observations autour du centroïde de leur cluster. Une valeur plus faible indique des clusters plus compacts.
- **Silhouette Score** : mesure à la fois la cohésion interne et la séparation entre clusters. Il varie de -1 à 1 ; une valeur élevée est préférable.
- **Davies–Bouldin Index (DBI)** : mesure la similarité entre les clusters en tenant compte de leur dispersion et de leur séparation. Une valeur faible est préférable.
- **Calinski–Harabasz Index (CH)** : compare la dispersion entre clusters à la dispersion à l'intérieur des clusters. Une valeur élevée est généralement préférable.
- **Dunn Index** : rapporte la plus petite distance entre deux clusters à la plus grande distance interne observée dans un cluster. Une valeur élevée indique une meilleure séparation relative.

Ces métriques sont des **métriques internes** : elles évaluent la géométrie des clusters sans disposer d'étiquettes de référence connues.

## 3. Chargement des bibliothèques et configuration

Cette partie importe les bibliothèques nécessaires (notamment NumPy, Pandas, scikit-learn, SciPy et Matplotlib), définit le chemin du dataset et fixe les paramètres de l'expérience.

Elle centralise notamment :
- les années étudiées ;
- le nombre de clusters ;
- la graine aléatoire ;
- le seuil de variance conservée par PCA ;
- la taille maximale de l'échantillon utilisé pour le calcul de la silhouette.

## 4. Chargement et identification des variables

Le dataset est chargé depuis le fichier Parquet. Les variables sont séparées en deux groupes :
- **34 variables de clustering**, utilisées par les algorithmes ;
- les métadonnées `latitude`, `longitude` et `year`, conservées pour identifier les observations et interpréter les résultats.

Les coordonnées et l'année ne sont donc pas directement utilisées comme variables de distance dans le clustering.

## 5. Vérifications générales du dataset

Cette partie vérifie la qualité numérique des variables :
- valeurs manquantes ;
- valeurs infinies ;
- colonnes non numériques ;
- moyenne et écart-type des variables standardisées.

Elle permet de vérifier que les données sont utilisables par les algorithmes et que les variables numériques ont été mises à une échelle comparable.

## 6. Vérification par année

Cette partie vérifie le nombre d'observations disponibles pour chaque année. Elle contrôle également, pour 2015 et 2025, l'absence de valeurs manquantes dans les variables de clustering et de coordonnées dupliquées.

Ces contrôles permettent de vérifier que les deux années comparées possèdent une couverture spatiale de même taille.

## 7. Variance : variables constantes ou presque constantes

Une variable constante ou presque constante apporte très peu d'information pour distinguer les observations. Cette partie recherche donc les variables dont l'écart-type est nul ou extrêmement faible.

## 8. Corrélations et redondance

Cette partie calcule les corrélations entre les 34 variables et identifie les paires dont la corrélation absolue est supérieure ou égale à 0,90. Une matrice de corrélation est également visualisée.

L'objectif est de repérer les variables qui peuvent apporter une information proche. Une forte corrélation n'impose pas automatiquement la suppression d'une variable, mais elle doit être prise en compte dans l'interprétation des méthodes fondées sur les distances.

## 9. Préparation des jeux de données annuels

Les données sont séparées en deux sous-ensembles :
- les observations de 2015 ;
- les observations de 2025.

Pour chaque année, les 34 variables sont placées dans la matrice `X`, tandis que les coordonnées et l'année restent dans `metadata`. Chaque matrice de clustering possède ainsi 5 425 lignes et 34 colonnes.

## 10. Fonctions d'évaluation

La fonction d'évaluation reçoit une matrice de données et les étiquettes de clusters prédites. Elle calcule :
- le nombre de clusters ;
- le nombre de points de bruit (label `-1`, s'il y en a) ;
- le WCSS ;
- la silhouette ;
- le DBI ;
- l'indice CH ;
- l'indice de Dunn ;
- la taille et le pourcentage de chaque cluster.

La silhouette est calculée sur un échantillon d'au plus 2 000 observations afin de limiter le temps de calcul. Les autres indices sont calculés sur les observations valides disponibles. Pour K-Means et AGNES, aucun point de bruit n'est attendu.

## 11. Expériences K-Means : sans PCA et avec PCA

Pour chacune des deux années, K-Means est exécuté de deux façons :

1. **Sans PCA :** sur les 34 variables standardisées.
2. **Avec PCA :** après réduction du nombre de dimensions, en conservant au moins 95 % de la variance expliquée.

Les étiquettes obtenues, les métriques et les distributions de clusters sont enregistrées pour chaque configuration.

## 12. Expériences AGNES (Agglomerative Clustering)

AGNES est appliqué séparément à 2015 et 2025, sur les 34 variables, avec la méthode de liaison de Ward et trois clusters demandés.

La méthode construit une hiérarchie de groupes et produit finalement une partition en trois clusters.

## 13. Tableau comparatif des métriques

Cette partie rassemble les six expériences dans un même tableau :
- AGNES-Ward sur 2015 ;
- K-Means sans PCA sur 2015 ;
- K-Means avec PCA sur 2015 ;
- les trois expériences équivalentes sur 2025.

Le tableau permet de comparer les indices, le nombre de clusters, le nombre de variables utilisées et, pour PCA, la variance expliquée.

## 14. Répartition des observations par cluster

Cette partie compte les observations affectées à chaque cluster et calcule leur pourcentage dans l'année correspondante.

Elle complète les métriques globales : deux méthodes peuvent obtenir des scores proches tout en produisant des partitions dont les tailles sont très différentes.

## 15. Visualisation géographique des clusters

Les étiquettes de clusters sont associées aux coordonnées géographiques et représentées sur des cartes. Ces cartes servent à examiner la distribution spatiale des groupes et à repérer d'éventuelles zones géographiques cohérentes.

Les numéros des clusters sont des identifiants techniques : ils ne représentent pas, en eux-mêmes, un type climatique ou un ordre de sévérité.

## 16. Sauvegarde des résultats

Cette partie exporte les résultats calculés, notamment le tableau des métriques et les étiquettes de clusters, dans le dossier `results_clustering`.

Cela permet de réutiliser les résultats sans devoir relancer systématiquement toutes les expériences.

## 17. Bilan et points à discuter

La dernière partie sert de guide pour examiner les résultats : qualité des clusters, différences entre les méthodes, influence de PCA, équilibre des groupes et cohérence géographique.

---

# Partie II — Résultats observés et interprétation

## 1. Qualité générale des données

Le dataset utilisé contient **59 675 observations et 37 colonnes** :
- 34 variables de clustering ;
- 3 métadonnées : latitude, longitude et année.

Les années disponibles vont de 2015 à 2025. Les vérifications donnent :
- **0 valeur manquante** dans les variables de clustering ;
- **0 valeur infinie** ;
- **aucune colonne non numérique** parmi les variables utilisées ;
- une moyenne proche de 0 et un écart-type égal à 1 pour chaque variable, conformément à la standardisation globale ;
- aucune variable constante ou quasi constante selon le seuil testé.

Chaque année contient exactement **5 425 observations**. Pour 2015 et 2025, aucune coordonnée dupliquée et aucune valeur manquante dans les variables de clustering n'ont été détectées.

### Interprétation

Les contrôles indiquent que les données sont correctement préparées pour les expériences réalisées. La standardisation permet de limiter la domination d'une variable simplement parce qu'elle possède une échelle numérique plus grande qu'une autre.

Le nombre identique d'observations par année facilite la comparaison des distributions de clusters entre 2015 et 2025. Il ne garantit toutefois pas, à lui seul, que les clusters obtenus correspondent aux mêmes catégories climatiques d'une année à l'autre.

## 2. Corrélations entre les variables

Le notebook détecte **43 paires de variables** dont la corrélation absolue est supérieure ou égale à 0,90. Parmi les corrélations les plus fortes :
- `t2m_month_07` et `t2m_max` : **0,9917** ;
- `t2m_month_01` et `t2m_min` : **0,9881** ;
- `str_month_12` et `str_max` : **0,9713** ;
- `t2m_month_10` et `t2m_mean` : **0,9570**.

### Interprétation

Ces corrélations sont cohérentes avec la construction des variables : les statistiques annuelles (`mean`, `std`, `min`, `max`, `amplitude`) sont dérivées des valeurs mensuelles. Elles contiennent donc en partie une information déjà présente dans les 24 variables mensuelles.

Pour des algorithmes fondés sur les distances comme K-Means et Ward, cette redondance peut donner davantage de poids à certains aspects de l'information climatique. Par exemple, une caractéristique représentée par plusieurs variables fortement corrélées peut influencer davantage les distances.

Cela ne signifie pas que le dataset est inutilisable ni que les variables doivent être supprimées automatiquement. Pour cette première expérience, les 34 variables ont été conservées afin d'établir une référence. Une expérience complémentaire avec les seules 24 variables mensuelles pourrait ensuite mesurer l'effet de cette redondance.

## 3. Réduction de dimension par PCA

La PCA conserve :
- **2015 : 4 composantes**, représentant **97,60 %** de la variance ;
- **2025 : 3 composantes**, représentant **95,93 %** de la variance.

### Interprétation

La réduction de dimension est importante : 34 variables sont résumées par seulement 4 composantes en 2015 et 3 en 2025, tout en conservant plus de 95 % de la variance totale.

Cela indique que les variables présentent une structure de dépendance permettant une représentation de dimension réduite. C'est cohérent avec les corrélations élevées observées précédemment.

La PCA facilite donc la représentation des données et peut réduire le bruit ou la redondance. Cependant, conserver 95 % de variance ne garantit pas que les composantes préservent exactement les structures de clusters les plus utiles : la PCA maximise la variance expliquée, pas directement la qualité du clustering.

## 4. Tableau comparatif des métriques

### 4.1 Résultats complets

| Année | Méthode | PCA | Nombre de variables | WCSS | Silhouette | DBI | CH | Dunn |
|---:|---|:---:|---:|---:|---:|---:|---:|---:|
| 2015 | AGNES-Ward | Non | 34 | 58 197,4106 | 0,3821 | **0,8478** | 5 197,9359 | **0,0113** |
| 2015 | K-Means | Non | 34 | 55 338,2783 | 0,3749 | 0,9499 | 5 606,5626 | 0,0063 |
| 2015 | K-Means | Oui | 4 | 51 464,0968* | **0,3899** | 0,9114 | **6 017,7251** | 0,0048 |
| 2025 | AGNES-Ward | Non | 34 | 63 314,3438 | 0,3458 | 0,8864 | 4 485,3171 | **0,0153** |
| 2025 | K-Means | Non | 34 | 58 554,3210 | 0,3723 | 0,9465 | 5 070,3232 | 0,0067 |
| 2025 | K-Means | Oui | 3 | 52 103,5479* | **0,3981** | **0,8830** | **5 678,1227** | 0,0044 |

\* Le WCSS de ces lignes est calculé dans l'espace PCA réduit. Il ne doit donc pas être comparé directement au WCSS des méthodes calculées dans l'espace initial à 34 dimensions.

### 4.2 Comment lire les résultats

Les critères ne vont pas tous dans le même sens :

| Métrique | Sens favorable | Ce qu'elle renseigne |
|---|---|---|
| WCSS | Plus faible | Compacité autour des centroïdes |
| Silhouette | Plus élevée | Cohésion et séparation |
| DBI | Plus faible | Dispersion et proximité entre clusters |
| CH | Plus élevé | Séparation inter-clusters par rapport à la dispersion interne |
| Dunn | Plus élevé | Séparation minimale par rapport au diamètre maximal des clusters |

Il ne faut donc pas sélectionner une méthode à partir d'une seule métrique. Il est préférable de rechercher une tendance cohérente entre plusieurs critères et de vérifier ensuite la taille et la localisation des groupes.

### 4.3 Interprétation pour 2015

Pour 2015 :
- **K-Means avec PCA** obtient la meilleure silhouette (**0,3899**) et le meilleur indice CH (**6 017,7251**). Selon ces deux critères, cette configuration produit une partition globalement bien structurée.
- **AGNES-Ward** obtient le meilleur DBI (**0,8478**) et le meilleur Dunn (**0,0113**). Ces deux indices lui sont donc favorables pour la séparation et la compacité selon leurs définitions.
- **K-Means sans PCA** possède un WCSS de **55 338,2783**, inférieur à celui d'AGNES (**58 197,4106**) dans l'espace initial à 34 dimensions. C'est cohérent avec l'objectif de K-Means, qui optimise directement la somme des carrés intra-clusters.

Le résultat de 2015 ne désigne donc pas un gagnant absolu : K-Means avec PCA est favorisé par la silhouette et CH, tandis qu'AGNES est favorisé par DBI et Dunn.

### 4.4 Interprétation pour 2025

Pour 2025 :
- **K-Means avec PCA** obtient la meilleure silhouette (**0,3981**), le meilleur DBI (**0,8830**) et le meilleur CH (**5 678,1227**).
- **AGNES-Ward** obtient le meilleur Dunn (**0,0153**).
- **K-Means sans PCA** a un WCSS de **58 554,3210**, inférieur à celui d'AGNES (**63 314,3438**) dans l'espace initial à 34 dimensions.

Pour 2025, K-Means avec PCA est donc favorisé par trois des quatre indices de qualité autres que WCSS, tandis qu'AGNES conserve le meilleur indice de Dunn.

### 4.5 Comparaison générale des méthodes

Sur les deux années, K-Means avec PCA obtient systématiquement la meilleure silhouette et le meilleur indice CH. Il obtient également le meilleur DBI en 2025 et un DBI proche de celui d'AGNES en 2015.

AGNES obtient le meilleur indice de Dunn pour les deux années, ainsi que le meilleur DBI en 2015. Il semble donc mieux se comporter selon le critère de séparation minimale rapportée au diamètre maximal des groupes.

K-Means sans PCA présente un WCSS inférieur à celui d'AGNES dans l'espace initial pour les deux années. Cela n'est pas surprenant puisque K-Means cherche explicitement à minimiser ce critère, contrairement à AGNES.

**Bilan provisoire :** K-Means avec PCA apparaît comme la configuration la plus favorable selon plusieurs indices globaux, mais AGNES présente aussi des qualités selon DBI et Dunn. Les métriques ne permettent pas de conclure qu'une méthode est meilleure dans tous les aspects.

### 4.6 Précaution importante sur la comparaison PCA / sans PCA

Dans les expériences actuelles, les métriques d'une configuration sont calculées dans l'espace qui a servi à produire ses clusters :
- K-Means sans PCA et AGNES : espace initial à 34 dimensions ;
- K-Means avec PCA : espace réduit à 4 dimensions en 2015 ou 3 dimensions en 2025.

Les distances ne sont donc pas calculées dans exactement le même espace. Les comparaisons entre PCA et sans PCA doivent être interprétées avec prudence, en particulier pour WCSS et Dunn.

Pour une comparaison strictement homogène, on peut conserver les étiquettes produites par chaque expérience, puis recalculer toutes les métriques sur les mêmes données originales à 34 dimensions. Les résultats actuels restent utiles pour évaluer chaque partition dans son espace de modélisation, mais cette différence doit être explicitée dans le rapport.

## 5. Répartition des observations par cluster

Chaque année contient 5 425 observations. Les tableaux ci-dessous indiquent le nombre de points et leur pourcentage dans chaque cluster.

### 5.1 K-Means sans PCA

| Année | Cluster 0 | Cluster 1 | Cluster 2 |
|---:|---:|---:|---:|
| 2015 | 666 (12,28 %) | 2 669 (49,20 %) | 2 090 (38,53 %) |
| 2025 | 2 136 (39,37 %) | 661 (12,18 %) | 2 628 (48,44 %) |

**Interprétation :** les trois groupes sont représentés dans les deux années, mais leur taille relative change fortement. En 2015, le cluster 1 est le plus important (49,20 %), alors qu'en 2025, le cluster 2 est le plus important (48,44 %). Le groupe minoritaire représente environ 12 % dans les deux années, mais son numéro change.

Cette évolution des pourcentages ne signifie pas automatiquement qu'une catégorie climatique précise a progressé ou régressé : les numéros de clusters sont attribués indépendamment lors de chaque exécution et ne sont pas directement comparables entre années.

### 5.2 K-Means avec PCA

| Année | Cluster 0 | Cluster 1 | Cluster 2 |
|---:|---:|---:|---:|
| 2015 | 2 072 (38,19 %) | 666 (12,28 %) | 2 687 (49,53 %) |
| 2025 | 2 587 (47,69 %) | 2 176 (40,11 %) | 662 (12,20 %) |

**Interprétation :** en 2015, le cluster 2 représente presque la moitié des observations (49,53 %), tandis que le cluster 1 est minoritaire (12,28 %). En 2025, le cluster 0 devient le plus grand groupe (47,69 %), suivi du cluster 1 (40,11 %), et le cluster 2 représente environ 12 %.

La répartition reste donc assez déséquilibrée, avec un petit groupe et deux groupes plus importants. Le changement de numéro du groupe minoritaire ne permet cependant pas d'identifier une évolution climatique sans comparer les profils des clusters.

### 5.3 AGNES

| Année | Cluster 0 | Cluster 1 | Cluster 2 |
|---:|---:|---:|---:|
| 2015 | 3 573 (65,86 %) | 610 (11,24 %) | 1 242 (22,89 %) |
| 2025 | 3 562 (65,66 %) | 723 (13,33 %) | 1 140 (21,01 %) |

**Interprétation :** AGNES produit une répartition très similaire en 2015 et en 2025. Le cluster 0 regroupe environ 66 % des observations dans les deux années. Le cluster 1 augmente légèrement, de 11,24 % à 13,33 %, tandis que le cluster 2 diminue de 22,89 % à 21,01 %.

Cette stabilité concerne les proportions numériques des clusters. Elle ne prouve pas que les mêmes lieux ou les mêmes profils climatiques se trouvent dans chaque cluster en 2015 et en 2025. Pour cela, il faut comparer les caractéristiques des groupes et leurs localisations.

### 5.4 Comparaison des répartitions

AGNES produit la distribution la plus dominée par un cluster principal : environ deux tiers des observations appartiennent au cluster 0 dans les deux années. K-Means, avec ou sans PCA, répartit davantage les observations entre deux grands groupes et un groupe minoritaire.

La répartition des tailles renseigne sur l'équilibre des partitions, mais **un cluster plus grand n'est pas nécessairement meilleur**, et un cluster plus petit n'est pas nécessairement une anomalie. Il peut représenter une zone géographique ou un profil climatique moins répandu.

Pour donner un sens climatique aux groupes, il faut examiner les moyennes des variables (notamment les profils mensuels de `t2m` et `str`) dans chaque cluster.

## 6. Interprétation des cartes géographiques

Le notebook génère six cartes, correspondant aux trois configurations pour chacune des deux années.

Ces cartes doivent être examinées pour répondre à trois questions :
1. Les observations d'un même cluster forment-elles des zones géographiques relativement continues ?
2. Les clusters sont-ils mélangés spatialement ou correspondent-ils à des régions distinctes ?
3. Les motifs géographiques semblent-ils similaires entre 2015 et 2025 pour une même méthode, après avoir aligné les clusters par leurs profils ?

Une partition spatialement cohérente peut renforcer l'interprétabilité géographique des résultats. À l'inverse, une forte alternance de couleurs peut indiquer que les groupes sont définis par des combinaisons de variables climatiques qui ne correspondent pas à des régions contiguës.

**Limite de l'interprétation actuelle :** les cartes montrent les numéros de clusters, mais ces numéros ne donnent pas directement leur signification climatique. Il faut les associer aux profils moyens des variables pour pouvoir nommer les groupes.

## 7. Points méthodologiques à garder à l'esprit

### 7.1 Les numéros de clusters ne sont pas des catégories fixes

Le cluster 0 d'une méthode en 2015 n'est pas automatiquement équivalent au cluster 0 de la même méthode en 2025. Les algorithmes peuvent attribuer les numéros de façon arbitraire. Une comparaison temporelle fiable nécessite d'aligner les groupes à partir de leurs profils de variables ou de leurs centroïdes.

### 7.2 Le nombre de clusters est fixé à trois

Toutes les expériences demandent trois clusters. Les résultats permettent donc de comparer les méthodes sous cette contrainte, mais pas de démontrer que trois est le nombre optimal. Une analyse complémentaire (par exemple courbe du coude et silhouette pour plusieurs valeurs de K) serait nécessaire pour étudier ce choix.

### 7.3 Les métriques ne suffisent pas seules

Les indices internes évaluent différentes propriétés géométriques et peuvent donner des classements différents. Il faut les compléter par :
- les tailles des groupes ;
- les cartes géographiques ;
- les profils climatiques moyens des clusters ;
- éventuellement une analyse de sensibilité au nombre de clusters et aux variables utilisées.

### 7.4 Le Dunn Index

Les valeurs de Dunn obtenues (entre 0,0044 et 0,0153) sont faibles en valeur absolue, mais il n'existe pas de seuil universel permettant de déclarer automatiquement un clustering bon ou mauvais. Cet indice est fondé sur la distance inter-clusters minimale et le diamètre intra-cluster maximal ; il peut donc être sensible à des points extrêmes ou à des groupes très étendus.

Dans ces résultats, AGNES obtient le Dunn le plus élevé pour les deux années. Cela signifie qu'il est favorisé par ce critère précis, et non qu'il est nécessairement le meilleur selon tous les critères.

---

# Partie III — Conclusion provisoire

Les données sont complètes, standardisées et équilibrées en nombre d'observations entre les années étudiées. Les vérifications ne révèlent ni valeurs manquantes, ni valeurs infinies, ni variables constantes. Les corrélations élevées observées sont en grande partie explicables par la présence de statistiques annuelles dérivées des valeurs mensuelles.

Sur le plan des métriques, **K-Means avec PCA** obtient les meilleurs résultats de silhouette et de Calinski–Harabasz pour 2015 et 2025. Il obtient également le meilleur DBI en 2025. **AGNES-Ward** est favorisé par l'indice de Dunn pour les deux années et par le DBI en 2015. K-Means sans PCA obtient un WCSS plus faible qu'AGNES dans l'espace initial à 34 dimensions.

Les distributions montrent qu'AGNES conserve une répartition très stable entre les deux années, avec environ 66 % des observations dans son cluster principal. Les partitions de K-Means présentent des proportions différentes entre les années. Ces changements doivent être interprétés avec prudence, car les numéros de clusters ne sont pas des étiquettes climatiques fixes.

**Conclusion :** K-Means avec PCA est le meilleur candidat selon plusieurs métriques internes dans les expériences actuelles, mais il n'existe pas de vainqueur absolu. La validation doit être complétée par l'analyse des cartes et, surtout, par la comparaison des profils climatiques moyens des clusters. Il faudra également préciser dans le rapport que les métriques ont été calculées dans l'espace propre à chaque configuration ; un recalcul dans l'espace original à 34 dimensions rendrait la comparaison PCA / sans PCA plus homogène.

---

# Vérifications complémentaires recommandées avant la rédaction finale

1. **Comparer les profils climatiques des clusters** : calculer, pour chaque année et chaque méthode, les moyennes des 24 variables mensuelles et des statistiques annuelles.
2. **Aligner les clusters entre 2015 et 2025** : comparer leurs centroïdes ou profils moyens plutôt que leurs numéros.
3. **Évaluer toutes les partitions dans l'espace original à 34 dimensions** : cela permettra une comparaison plus équitable des configurations avec et sans PCA.
4. **Tester plusieurs valeurs de K** : vérifier si trois clusters constituent un choix raisonnable.
5. **Examiner les cartes** : décrire la cohérence géographique observée sans attribuer de signification climatique avant l'étude des profils.
