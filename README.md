# Projet Exploration des Données

Bienvenue dans le projet **Exploration des Données**. Ce projet académique présente une analyse complète de bout en bout, allant du nettoyage des données à l'interprétation des modèles de Machine Learning. 

## Structure du Projet

Le projet est divisé en 5 grandes parties, chacune documentée dans un Jupyter Notebook dédié :

1. **[01_Exploration_et_Nettoyage.ipynb]** : Analyse exploratoire des données (EDA), gestion des valeurs manquantes et première analyse descriptive.
2. **[02_Pipelines_et_Feature_Engineering.ipynb]** : Conception d'une chaîne de traitement robuste via `scikit-learn` pour imputer les valeurs et encoder les variables.
3. **[03_Modelisation_et_Visualisations.ipynb]** : Entraînement des modèles (notamment `HistGradientBoostingClassifier`) et évaluation via la nouvelle API de visualisation (Courbes ROC, Matrices de confusion, etc.).
4. **[04_Inspection_et_Interpretation.ipynb]** : Interprétation approfondie des résultats à l'aide de techniques telles que la *Permutation Importance*, les graphes de dépendance partielle (PDP) et ICE.
5. **[05_Rapport_Final.ipynb]** : Synthèse des résultats et recommandations.

Un fichier consolidé **`Projet_Complet_Fusionne.ipynb`** regroupe l'intégralité du code et de l'analyse en un seul document.

## Fichiers Inclus

- **Code source interactif** : Notebooks Jupyter à la racine du projet contenant le code Python interactif avec leurs exécutions.
- **Résultats et exécutions statiques** : Le dossier `Rendu_Projet_DataMining_Amine` contient les notebooks ainsi que des exports au format HTML et PDF. Cela garantit un accès direct aux graphiques, courbes et logs d'exécution sans nécessiter de relancer le code dans un environnement Python.

## Installation et Exécution

Pour exécuter les notebooks localement :

1. Clonez ce dépôt :
   ```bash
   git clone https://github.com/elkhaldymohamed16-alt/Projet_Exploration_des_Donnees.git
   ```
2. Installez les dépendances requises :
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```
3. Lancez Jupyter Notebook :
   ```bash
   jupyter notebook
   ```

*(Projet réalisé dans un cadre académique.)*
