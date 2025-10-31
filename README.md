# Objectif
Ce projet vise à développer un agent d'Intelligence Artificielle capable de fournir des explications claires et en langage naturel pour les décisions prises par des modèles de Machine Learning. L'objectif est de démocratiser l'interprétabilité des modèles et de renforcer la confiance des utilisateurs.


# Package Installation

L'utilisation de ce code nécessite l'installation des bibliothèques Python indispensables, en particulier celles liées à Pysat : https://pysathq.github.io/docs/html/index.html        

## Structure du Projet

Le dépôt est organisé autour des fichiers et dossiers suivants :

**dtree.py, encoder.py, gen_dt.py et utils.py** : Ces modules sont utilisés pour générer l'encodage SAT (problème de satisfiabilité booléenne).

**gen_dt.py** est le script principal qui génère un fichier texte à partir d'un arbre de décision entraîné via la librairie scikit-learn (DecisionTreeClassifier).

**dtree.py** et utils.py contiennent diverses fonctions d'aide utilisées par gen_dt.py.

**encoder.py** est utilisé pour générer l'architecture du modèle sous forme CNF (forme normale conjonctive), étant donné l'arbre et une instance, ainsi que les paramètres k et ϵ.

**my_tree.py** : Ce fichier est utilisé pour calculer les DNF orthogonales (forme normale disjonctive) représentant l'arbre de décision et sa négation. Il est également utilisé pour générer des explications de chemin (path-explanations).

**UAI_Functions.py** : Contient le code des algorithmes GA (Algorithme Glouton) et GD (Descente de Gradient), la méthode de recherche binaire, ainsi que des fonctions d'aide nécessaires à l'évaluation formelle.

**UAI_2023_example (.html et .py)** : Il s'agit simplement d'un exemple illustrant comment utiliser à la fois les algorithmes gloutons et la méthode SAT.

Note : Dans le cadre de l'utilisation de pysat, la fonction solve_limited() est utilisée pour pouvoir interrompre l'exécution du solveur après un certain temps.

**preprocessing_dataset.ipynb** : Notebook pour la première étape de prétraitement des données. Il nettoie, transforme et structure les datasets bruts (raw) pour les stocker dans le dossier dataset. Ces données sont ainsi prêtes pour l'expérimentation.

**llm_calling.py** : Contient la classe responsable de l'interface avec les APIs des Grands Modèles de Langage (LLMs) utilisés. Chaque LLM dispose de sa propre fonction d'appel pour soumettre les prompts.

**.env** : Fichier confidentiel qui stocke les clés d'API des différents LLMs.

**datasets_description.yaml** : Fournit des informations descriptives sur chaque dataset utilisé (taille, nombre d'instances et de colonnes, type de classification : binaire ou multi-classe).

**dataset_configuration.yaml** : Fichier de configuration centralisé qui permet d'automatiser les expérimentations. Pour chaque dataset, il stocke :

    Le nom et le chemin de chargement.

    La variable cible.

    Un exemple d'explication textuelle et les règles logiques correspondantes extraites manuellement. Ces exemples sont cruciaux pour le module d'extraction des règles basé sur le Few-Shot Learning.

**notebook_experimentation.ipynb** : Le notebook principal qui contient la logique complète de l'approche (le cœur de la solution).

## Déroulement de l'Expérimentation (notebook_experimentation.ipynb)

Le notebook suit plusieurs étapes structurées :

**1. Chargement et Préparation des Données**

    Chargement : Les données sont chargées et explorées.

    Automatisation : En spécifiant simplement le nom du dataset dans la configuration, l'ensemble du processus de prétraitement s'applique automatiquement pour préparer le jeu de données pour l'entraînement.

**2. Construction et Sélection du Modèle**

    Entraînement : Un modèle de classification est construit et entraîné.

    Optimisation : Une stratégie de Grid Search est utilisée pour tester différentes configurations de paramètres et sélectionner le modèle le plus performant.

**3. Extraction et Interprétation Classique**

    Extraction d'Architecture : Le programme SAT (Satisfiability) est utilisé pour obtenir une représentation binaire de l'architecture du modèle (notamment un arbre de décision).

    Interprétation XAI Classique : Les techniques d'interprétation locales classiques sont calculées pour comparaison (SHAP, LIME, Anchors, Contrefactuels).

**4. Cœur de la Solution : Génération et Évaluation des Explications**

Cette partie est divisée en trois modules pour générer l'explication en langage naturel et en évaluer la fiabilité.

**a) Le Générateur d'Explications (The Explainer)**

    Mécanisme : Un LLM est sollicité via un prompt détaillé (template).

    Prompt Engineering : Le prompt définit clairement le rôle du LLM (expliquer le comportement du modèle), lui fournit le contexte (prédiction, instance, interprétation locale classique) et spécifie le format de réponse ainsi que les contraintes attendues pour générer une explication en langage naturel.

    Déploiement : L'appel est géré par les fonctions définies dans llm_calling.py.

**b) Le Parser (Module d'Extraction de Règles)**

    Objectif : Extraire les règles logiques contenues dans les explications textuelles générées.

    Technique : Utilisation d'un LLM avec la méthode de Few-Shot Learning. Les exemples de règles stockés dans dataset_configuration.yaml sont fournis au LLM pour qu'il apprenne à extraire les règles pour une nouvelle explication automatiquement.

    Sortie : Une liste de règles logiques structurées.

**c) L'Évaluation de la Fiabilité**

    L'objectif est de quantifier le degré de cohérence entre l'explication textuelle (les règles extraites) et le comportement réel du modèle.

   **Évaluation Non Formelle (LLM-Based)** :

    Un second LLM est utilisé pour la vérification.

    Le prompt inclut l'architecture du modèle (en CNF) et la liste des règles extraites.

    Le LLM est invité à vérifier la cohérence logique de chaque règle avec l'architecture.

    Le Score de Fiabilité est calculé comme le rapport entre le nombre de règles cohérentes et le nombre total de règles extraites.

    **Évaluation Formelle (Mathématique)** :

    Utilisation d'une fonction d'erreur (nommée W_f dans le code) pour effectuer une vérification mathématiquement rigoureuse entre la DNF du modèle (arbre de décision) et la liste des règles extraites.

    Le score de fiabilité est obtenu par la formule : Score = 1 − Taux d’Erreur.

    Préparation des données : La fonction bina_term_transform convertit la liste de règles extraites par le Parser en une représentation binaire compatible avec la fonction d'erreur et filtre les règles hors domaine.