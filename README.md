# Segmentation Client — Mall Customers

## Description du projet
Ce projet d'analyse de données et d'apprentissage non supervisé a pour objectif d'identifier des profils de clients à partir de leurs caractéristiques démographiques et comportementales. En comprenant mieux qui sont les clients et comment ils dépensent, nous pouvons formuler des recommandations marketing ciblées et optimiser le chiffre d'affaires.

## Jeu de données
Le projet utilise le dataset `mall_customers.csv`. Les principales caractéristiques analysées sont :
* **Âge** du client
* **Revenu annuel** (en k$)
* **Score de dépense** (de 1 à 100, basé sur le comportement d'achat)

## Méthodologie
Le projet suit une démarche de Data Science rigoureuse :
1. **Exploration & Analyse Descriptive** : Compréhension des distributions et des corrélations.
2. **Réduction de dimensionnalité (ACP)** : Utilisation de la matrice de Variance-Covariance et de l'Analyse en Composantes Principales pour visualiser les données.
3. **Clustering K-Means** : Algorithme principal pour regrouper les clients.
4. **Classification Hiérarchique Ascendante (CAH)** : Validation et observation de la hiérarchie des clusters.
5. **Évaluation & Validation** : Mesure de la qualité des clusters obtenus.

## Installation & Exécution
Pour exécuter ce notebook en local :

1. Clonez ce dépôt :
   ```bash
   git clone https://github.com/HassanCharaf25/segmentation-client-mall
2.Installer les dépendances nécessaires :
  ```bash
    pip install pandas numpy matplotlib seaborn scikit-learn
  ```
3. Ouvrir le fichier `projet_segmentation_client.ipynb` avec un editeur de texte :
```bash
  code projet_segmentation_client.ipynb
```
## Auteur :
* **CHARAF Hassan**
