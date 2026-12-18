# GNN-Communes

## Présentation du projet

Projet méthodologique réalisé dans le cadre du Master 2 à l'ENSAI, sous l'encadrement de M. Claude Petit (Université de Rennes / IRISA).

L'objectif du projet est d'étudier l'apport des méthodes de régression sur graphes et des réseaux de neurones sur graphes (*Graph Neural Networks*, GNN) pour expliquer et prédire des indicateurs socio-économiques à l'échelle des communes françaises.

Le projet repose sur la construction et la comparaison de différentes structures de voisinage afin d'évaluer l'apport de la proximité géographique et des relations fonctionnelles entre communes dans la prédiction de ces indicateurs.

## Données

Le projet mobilise principalement les sources suivantes :

- **Contours géographiques des communes** : données géographiques de l'IGN.
- **Emploi – Population active 2022** : INSEE.
- **Flux domicile-travail 2022** : INSEE.
- **Indicateurs socio-économiques communaux** : notamment le taux de chômage, le revenu médian et la part de cadres.

Le périmètre d'étude comprend 34 788 communes de France métropolitaine.

## Méthodologie

Le projet est organisé en plusieurs étapes.

### 1. Préparation et exploration des données

- Importation et nettoyage des données géographiques et socio-économiques.
- Harmonisation des identifiants communaux.
- Construction d'un référentiel commun de communes.
- Préparation des variables explicatives et des indicateurs à prédire.

### 2. Analyse descriptive des graphes

- Étude de la connectivité et de la distribution des degrés.
- Analyse des communes isolées et des caractéristiques des réseaux.
- Comparaison des structures géographiques et fonctionnelles.
- Calcul des indices globaux de Moran pour étudier l'autocorrélation spatiale et fonctionnelle des indicateurs.
- Représentation graphique des diagrammes de dispersion de Moran.

### 3. Construction des graphes

Trois structures de voisinage sont construites afin de représenter différentes formes de relations entre communes :

- **Graphe géographique (Queen)** : graphe non orienté fondé sur la contiguïté entre communes. Deux communes sont voisines lorsque leurs polygones partagent au moins un point.
- **Graphe fonctionnel orienté** : graphe construit à partir des flux domicile-travail, orientés de la commune de résidence vers la commune de travail.
- **Graphe fonctionnel non orienté** : graphe représentant les échanges bilatéraux entre communes, sans distinction du sens des déplacements.


### 4. Modélisation et comparaison des approches

Les prochaines étapes du projet consistent à développer et comparer plusieurs approches :

- Régressions classiques sans information de voisinage.
- Régressions intégrant les caractéristiques des communes voisines.
- Réseaux de neurones sur graphes (GNN).
- Comparaison des performances prédictives selon les trois structures de voisinage.

## Organisation du dépôt

Le projet est organisé autour de notebooks Python permettant de suivre les différentes étapes de traitement :

- Préparation et exploration des données.
- Analyses descriptives et spatiales.
- Construction des graphes.

- Modélisation et évaluation des performances.

Les notebooks détaillent les traitements effectués, les choix méthodologiques et les représentations graphiques produites au cours du projet.
