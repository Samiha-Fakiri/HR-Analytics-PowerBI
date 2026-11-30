# HR Analytics Dashboard | Power BI

## 1. Présentation du projet

Ce projet consiste à concevoir un tableau de bord interactif de ressources humaines avec **Microsoft Power BI**.

L'objectif est d'explorer les données RH, de suivre les principaux indicateurs liés aux employés et d'analyser la répartition des effectifs, les salaires, les recrutements et les évaluations de performance.

Le projet couvre plusieurs étapes : préparation des données, modélisation, création de mesures DAX et conception d'un tableau de bord interactif.

## 2. Objectifs

- Analyser la structure et la répartition des effectifs.
- Suivre les tendances de recrutement.
- Comparer les salaires moyens entre les départements.
- Examiner la répartition des employés par genre et par ville.
- Suivre les indicateurs moyens d'âge et de performance.
- Contrôler certains problèmes de qualité des données RH.

## 3. Source et description des données

Le projet utilise un jeu de données RH synthétique au format CSV, provenant du dépôt suivant :

[HR Data Cleaning – GitHub](https://github.com/Pulak-PSR/hr-data-cleaning)

Le fichier source utilisé est `hr_data_raw.csv`.

**Dataset initial :**
- 5 000 lignes.
- 12 colonnes.
- Informations sur les employés, les départements, les salaires, les dates de recrutement et les évaluations de performance.

**Principales colonnes :**
`employee_id`, `first_name`, `last_name`, `gender`, `age`, `department`, `job_title`, `salary`, `hire_date`, `email`, `city`, `performance_rating`.

Le nettoyage décrit dans ce projet a été réalisé dans Power Query pour les besoins de cette analyse Power BI.

## 4. Préparation et nettoyage des données

La préparation des données a été effectuée dans **Power Query Editor**.

Les principales opérations réalisées sont :

- Séparation des données brutes et des données préparées avec les tables `RH_Brut` et `RH_Final`.
- Suppression des lignes entièrement dupliquées.
- Vérification des identifiants employés répétés.
- Nettoyage des espaces superflus et harmonisation des valeurs textuelles.
- Vérification et standardisation des catégories.
- Conversion des salaires en type numérique.
- Conversion des dates de recrutement en type Date.
- Contrôle des valeurs manquantes, des erreurs et des salaires négatifs.
- Remplacement des départements manquants par `NOT SPECIFIED`.
- Conservation des dates de recrutement manquantes sans inventer de dates.

**Résultat après préparation :**
- 4 850 lignes dans `RH_Final`.
- 12 colonnes.
- 4 700 identifiants employés distincts.

Les identifiants répétés qui correspondent à des enregistrements différents ont été conservés pour éviter de supprimer des informations sans règle métier validée.

## 5. Modélisation des données

Le modèle de données utilise deux tables :

- `RH_Final` : table principale contenant les données RH préparées.
- `DimDate` : dimension calendrier utilisée pour l'analyse temporelle.

Une relation active **One-to-Many (1:*)** relie `DimDate` à `RH_Final`, avec un sens de filtrage simple (*Single direction*).

Cette modélisation permet notamment d'analyser les recrutements selon les périodes.

## 6. Mesures DAX

Plusieurs mesures DAX ont été créées et organisées selon leur utilisation.

### Indicateurs RH

- `Total Employees`
- `Total Hires`
- `Average Salary`
- `Average Age`
- `Average Performance`

### Indicateurs statistiques

- `Total Records`
- `Maximum Age`
- `Minimum Age`

### Contrôles de qualité des données

- `Missing Hire Date`
- `Negative Salary`
- `Missing Department`

La mesure `Total Hires` correspond au nombre d'identifiants employés distincts disposant d'une date de recrutement renseignée.

## 7. Conception du tableau de bord – HR Overview

Le tableau de bord comprend quatre indicateurs clés (KPI Cards).

### KPI Cards

- **Total Employees**
- **Average Salary**
- **Average Age**
- **Average Performance**

### Visualisations

- **Employee Count by Gender** : répartition des employés selon le genre.
- **Total Employees by Month** : évolution mensuelle des recrutements.
- **Employee Count by Department** : répartition des effectifs par département.
- **Average Salary by Department** : comparaison des salaires moyens entre les départements.
- **Total Employees by City** : répartition géographique des employés.

### Filtres interactifs (Slicers)

- Hire Year
- Department
- Gender
- City

Les filtres permettent d'explorer les données et d'actualiser dynamiquement les indicateurs et les visualisations.

## 8. Principaux constats

L'analyse a notamment permis d'observer :

- Le département Sales présente le plus grand effectif, avec 453 employés.
- Le département Legal présente le salaire moyen le plus élevé, avec environ 123,95 K.
- La répartition des employés par genre est relativement équilibrée.
- La note de performance 3 est la plus représentée dans le dataset.

Une catégorie nommée `Customer Segment` apparaît également dans la colonne `department`. Son interprétation comme département doit être validée avant toute conclusion métier.

## 9. Outils et technologies

- **Power BI Desktop** : création du tableau de bord et visualisation des données.
- **Power Query** : nettoyage et transformation des données.
- **DAX** : création des mesures et des indicateurs.
- **CSV** : format du fichier source.

## 10. Aperçu du tableau de bord

![HR Analytics Dashboard](RH.PNG)

## Fichier Power BI
[ Télécharger le fichier Power BI (.pbix) ](HR_Analytics.pbix)

## 11. Limites du projet 

- Le jeu de données est synthétique et ne représente pas les données réelles d'une entreprise.
- Plusieurs enregistrements peuvent partager le même identifiant employé ; une validation métier est nécessaire avant toute consolidation.
- Certaines dates de recrutement sont manquantes.
- Le tableau de bord présente une vue descriptive des données RH ; il ne constitue pas une analyse du turnover ou de l'attrition.

## 12. Conclusion

Ce projet m'a permis de mettre en pratique les étapes essentielles d'un processus d'analyse de données avec Power BI : préparation des données, modélisation, création de mesures DAX et conception d'un tableau de bord interactif.

Il démontre l'utilisation de Power BI pour transformer des données RH brutes en indicateurs et visualisations facilitant leur exploration et leur compréhension.